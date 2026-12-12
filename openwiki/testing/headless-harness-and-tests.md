---
type: testing
title: 无头回放测试架与测试策略
description: CrabHop 的 src/harness.rs 如何在没有窗口的条件下用 wgpu 离屏渲染出 egui::ColorImage、Session 如何注入输入并完成截图回调、CRABHOP_* 环境变量的语义，以及仓库「纯函数单测 + 像素级集成测试 + 可注入 seam」的分层与验证命令。
tags: [testing, headless, wgpu, egui, environment-variables, test-seams]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-4905fab56ecf9fa5e1ebbf3f
    resource: repo://.cargo/config.toml
  - id: openwiki-source-36f054f1f38f2197a6af5bca
    resource: repo://build.rs
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-c909643e4ac6a14f500d178e
    resource: repo://packaging/arch/PKGBUILD
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-9cef49afbeae21ac00c1e00c
    resource: repo://src/chrome.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-bce29556434e4e3c48a55c1b
    resource: repo://src/dnd.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-b55a21a31ede1b56cd31a6a6
    resource: repo://src/main.rs
  - id: openwiki-source-9e092a3d74c24954a34de41a
    resource: repo://src/metrics.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-0bfc8229af0813fb36d19dce
    resource: repo://src/preview/pdf.rs
  - id: openwiki-source-e8698a3bb1dbaebd2f6ceb1d
    resource: repo://src/scroll.rs
  - id: openwiki-source-4e5f41e2fe467e9cce3d07c7
    resource: repo://tools/run-crabhop.sh
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 无头回放测试架与测试策略

CrabHop 的验收方式是「不开窗也能看见窗口」：`src/harness.rs` 自己建一个 `egui::Context` 和一块 wgpu 离屏纹理，把窗口每帧调用的**同一个** `App::frame` 逐帧驱动起来，再把渲染结果读回成 `egui::ColorImage`。于是三件事都不需要显示器——按键回放、像素断言、落盘截图。本页讲这套架子怎么搭、输入怎么进、像素怎么出来，以及它和仓库其余测试的分工。

<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
<!-- openwiki: broken internal link [../workflows/preview-pipeline.md] file "../workflows/preview-pipeline.md" does not exist. Fix the href or restore the target, then delete this comment. -->
> 本页偏实现与验证。`App::frame` 内部的阶段顺序见 [App 状态模型与单帧循环](../architecture/app-state-and-frame.md)；键位与和弦解析见 [按键与键位表](../workflows/keys-and-keymap.md)；预览的异步解码与上传见 [预览管线](../workflows/preview-pipeline.md)；发布 profile 与打包流程见 [构建与发布](../operations/build-and-release.md)。

## 入口：`wanted()` 决定这次运行有没有窗口

`main()` 先 `metrics::start()` 起计时，紧接着问 `harness::wanted()`，命中即走无头分支并提前返回——**不**调 `desktop::register()`，也**不**进 `eframe::run_native`：

```rust
pub(crate) fn wanted() -> bool {
	match std::env::var("CRABHOP_HEADLESS") {
		Ok(asked) => asked != "0",
		Err(_) => std::env::var_os("CRABHOP_KEYS").is_some(),
	}
}
```

规则因此是两级：`CRABHOP_HEADLESS` 存在时按它的字面值说话（`"0"` 视为否，其余任何值视为是）；不存在时退而看 `CRABHOP_KEYS` 是否存在。这条设计的后果是——**只想回放按键的人不用再设第二个变量**，而想强制无头、或不带回放地跑一次空帧的人用 `CRABHOP_HEADLESS` 覆盖。

`run()` 的整条路径：

```mermaid
flowchart TD
    Main["main()"] --> Ask{"harness::wanted()"}
    Ask -->|"否"| Window["desktop::register 与 eframe::run_native"]
    Ask -->|"是"| Device["device(): Instance, request_adapter 无 surface, request_device"]
    Device --> Ctx["egui::Context::default 与 Tokens::install"]
    Ctx --> Session["Session::new(format Rgba8Unorm, inner_size(), seed())"]
    Session --> Target["离屏纹理 RENDER_ATTACHMENT 与 COPY_SRC"]
    Session --> Readback["读回缓冲 COPY_DST 与 MAP_READ, 行宽 padded"]
    Target --> Frames{"帧数 = 40 + steps * 24"}
    Readback --> Frames
    Frames -->|"每帧"| Paint["Session::paint: run_ui(App::frame) 再 tessellate 再 render 再读回"]
    Paint --> Frames
    Frames -->|"画完"| Done["返回 session.frames, main 打印 painted N frames 后退出"]
```

图：`main()` 的三分支与 `harness::run()` 的固定帧数循环。

帧数公式是**固定的**：`40 + steps * 24`，其中 `steps` 是 `CRABHOP_KEYS` 里按 `;` 切开后非空段的个数。每帧之后 `std::thread::sleep(Duration::from_millis(16))`，所以 24 帧约 384ms。`24` 与 `App::replay` 的节奏是一对：回放每帧只肯前进一步，且要求距上一步至少 350ms（`waited < Duration::from_millis(350)` 时只 `request_repaint_after` 而不消费步骤），24 帧 × 16ms 刚好越过这个门槛还留了容错。改回放节奏时必须同步改这里的 24，否则最后几步会被截断。前导的 `40` 帧则覆盖首帧列表落地、`FolderCache` 的线程读取与预览解码这些不在一帧内完成的准备。

一个可以忽略但真实存在的细节：`steps()` 只按空串过滤、不 `trim`，而 `seed()` 会先 `trim` 再过滤空白段。纯空白的步骤会多算进帧数预算，不影响回放内容。

`run()` 用的是 `paint()` 而不是 `shoot()`：两者**都会**读回像素（`paint()` 内部同样调 `render()`），差别只在 `shoot()` 把那张 `ColorImage` 交还给调用者。所以无头运行的开销里包含每帧一次纹理读回；也正因为 `paint()` 手里有图，它才能把 `CRABHOP_SHOT` 的截图回调完成掉。

## Session 的构造：几何、纹理、读回缓冲

`Session::new` 是整套架子的物理基础，它一次性把下面几件互相牵制的事定下来：

- **画布尺寸**取自 `crate::inner_size()`，即 `CRABHOP_WINDOW`（`宽x高`，clamp 到 320–4096 / 240–4096，缺省 `1280×800`）。所以同一个变量同时决定真窗口和无头画布的大小；测试内部则固定用 `[1200.0, 800.0]`。
- **离屏目标**是 `Rgba8Unorm` 纹理，usage 为 `RENDER_ATTACHMENT | COPY_SRC`；渲染 pass 以 `LoadOp::Clear(Color::TRANSPARENT)` 开头，也就是每帧从全透明重画，不做增量。
- **读回缓冲**尺寸是 `padded * height`，usage 为 `COPY_DST | MAP_READ`，`padded` 见下一节。
- **`ctx.set_pixels_per_point(1.0)`**，同时 `ScreenDescriptor.pixels_per_point` 也是 `1.0`。这条是像素断言能成立的前提：`App::layout()` 交出的 `(body, shares)` 经 `chrome::columns` 复算出的矩形**就是像素矩形**，测试可以直接拿它去数墨量，不需要任何缩放换算。
- **`App::with_context(ctx, seed)`** 而不是 `App::new(cc)`：后者需要真实 `CreationContext`，会读 `Tokens::theme()`、起 `notify` 监听 `theme.toml`；前者才是真正的构造函数。harness 在调用前已 `Tokens::install(&ctx)` 装好出厂令牌与字体，所以离屏帧与窗口帧的配色字体一致。
- **`app.set_uri_offers_for_tests(false)`**：否则 `App::yank` 会先试 `uri_clipboard::offer`，真的向 Wayland 剪贴板挂 `text/uri-list` 等八种 MIME。关掉之后它退回 `ctx.copy_text(text)`，`Session` 便能从 `OutputCommand::CopyText` 里读到文本——这就是 `copied_for_tests()` 的来源，也是剪贴板相关测试能在无合成器的 CI 上跑的原因。
- **`texture_side`** 取 `device.limits().max_texture_dimension_2d`，作为 `RawInput.max_texture_side` 传给 egui，决定图集上限。

`device()` 每次调用都新建 `Instance`（`Backends::all()`）→ `request_adapter`（`compatible_surface: None`，**不需要窗口**）→ `request_device`，并用一个 current-thread 的 tokio runtime 做 `block_on`。两个 `expect` 的文案就是失败面：`no adapter without a surface` 与 `no device`——在没有 GPU 的机器上，无头跑依赖软件 Vulkan/GL 实现。`CRABHOP_TIMING` 打开时这里还会打一行 adapter 名、驱动与后端。

## 一帧：paint 与 shoot 几乎同一件事

`paint()` 与 `shoot()` 走的是同一条 `run_ui` → `tessellate` → `render` 路径，差别只有三处：`shoot()` 把渲染出的 `ColorImage` 返回给调用者（测试用它数像素），`paint()` 丢掉返回值；`paint()` 会收集并完成 `ViewportCommand::Screenshot` 回调（`shoot()` 不收集，请求了也没人接，所以 `CRABHOP_SHOT` 只在 `run()` 的 `paint()` 循环里真正落盘）；`paint()` 还额外记一笔 `metrics::frame(1.0 / 60.0)`。

```mermaid
sequenceDiagram
    participant T as 测试代码或 run 循环
    participant S as Session
    participant C as egui Context
    participant A as App
    participant R as egui_wgpu Renderer
    participant G as wgpu device 与 queue

    T->>S: paint() 或 shoot()
    S->>S: input_events 取 injected 事件, 再加 click_at 或 move_at 合成的指针事件
    S->>C: run_ui(raw, 闭包内调 app.frame(ui))
    C->>A: frame(ui) 读输入, poll 各 Job, 绘制, replay, shots
    A-->>C: FullOutput 里的 shapes, commands, textures_delta
    S->>C: tessellate(shapes, pixels_per_point)
    S->>R: update_buffers 后 render 到离屏纹理
    S->>G: copy_texture_to_buffer 后 map_async 后 poll(Wait)
    G-->>S: 读回字节组装成 ColorImage
    S->>A: paint 时用这张图完成 Screenshot 回调
    S->>R: update_texture 提交 textures_delta 的新纹理
    S-->>T: shoot 返回 ColorImage, frames 加一
```

图：一次 `paint()` / `shoot()` 的调用顺序；纹理上传在同一帧的读回之后，而截图回调只由 `paint()` 完成。

几个容易忽略但会咬人的顺序与语义：

- **`App::frame` 是唯一被驱动的入口。** `ctx.run_ui(raw, |ui| self.app.frame(ui))` 绕过了 `eframe::App::ui`，但走的是窗口用的那个 `frame`，所以「测试里跑的顺序」和「运行时跑的顺序」是同一份代码，不存在影子实现。
- **渲染早于纹理上传。** `textures_delta.set` 里的新纹理在本帧 `render` 之后才 `update_texture`，然后清空 delta。所以一帧里刚解码出来的图片**下一帧**才出现在像素上；写测试时必须多 `shoot()` 一两次，这也是测试里大量出现「轮询若干帧」的直接原因。
- **截图是回调，不是返回值。** `App::shots` 在 `shot_wait` 归零后调 `ctx.request_screenshot(...)`，egui 把它变成一条 `ViewportCommand::Screenshot(callback)`；harness 把这条命令收集起来，用本帧刚读回的那张 `ColorImage` 逐个 `complete`。因此 `CRABHOP_SHOT` 在无头模式下照样写出 `<prefix>-N.png`（回调里把像素转成 `RgbaImage` 存盘并打一行 `crabhop: shot …`），且写盘的时机就是同一帧。
- **`ViewportCommand::Close` 被单独记下来**（`asked_to_close`），`close_requested()` 因此能断言「点右上角 × 真的发出了关闭命令」，而不必真的关窗。
- **`ime` 与 `CopyText`** 从 `platform_output` 里摘出来存字段，分别供 `ime_for_tests()` 与 `copied_for_tests()` 使用。
- **`metrics::frame(1.0 / 60.0)`** 用固定 dt 记账，所以离屏跑滚动缓动等价于 60fps 的时间轴，与真实帧率无关。

## 读回：padded 行宽与 MAP_READ 缓冲

这是全页最非显然的一段，改渲染目标时必须一起改。

```rust
let padded = (width * 4).div_ceil(256) * 256;
let readback = device.create_buffer(&wgpu::BufferDescriptor {
	label: Some("harness-readback"),
	size: (padded * height) as u64,
	usage: wgpu::BufferUsages::COPY_DST | wgpu::BufferUsages::MAP_READ,
	mapped_at_creation: false,
});
```

要点：

1. **`bytes_per_row` 必须是 256 的倍数。** `copy_texture_to_buffer` 的 `TexelCopyBufferLayout` 传的是 `bytes_per_row: Some(self.padded)`、`rows_per_image: Some(height)`，而缓冲大小按 `padded * height` 分配。纹理宽度是 `width * 4` 字节，通常不是 256 的倍数，直接传 `width * 4` 会被 wgpu 校验拒绝。
2. **因此读回的数据每行尾部有填充**，重组像素时必须按 `i = y * padded + x * 4` 取址，而不是 `(y * width + x) * 4`。填充字节不参与 `ColorImage`。
3. **映射是异步 + 轮询**：`slice.map_async(MapMode::Read, cb)` 把结果塞进 `mpsc`，接着 `device.poll(PollType::Wait { .. })` 阻塞到完成，再从通道 `recv`。读完 `drop(data)` 并 `unmap()`，否则下一次映射会失败。
4. **格式假设是 4 字节/texel 的 RGBA。** 组装用 `egui::Color32::from_rgba_unmultiplied(data[i], data[i+1], data[i+2], data[i+3])`。把 target 换成 `Bgra8Unorm` 或半浮点格式，这里会**静默**给出错误的颜色或错误的步长——不 panic，只是断言开始以奇怪的方式失败。
5. **改渲染目标的检查清单**：`padded` 的 4 改成新的 bytes/texel；缓冲大小跟着 `padded * height` 重算；通道顺序与 `ColorImage` 的组装方式对齐；`egui_wgpu::Renderer::new(&device, format, …)` 与纹理格式必须一致；`ScreenDescriptor.size_in_pixels` 仍是 `[width, height]`。

## 输入注入的四条通道

`Session` 从不伪造窗口，只伪造 `RawInput`。四条通道分别对应四种「怎么把事做出来」：

| 通道 | 接口 | 语义与用途 |
| --- | --- | --- |
| 步骤回放 | `CRABHOP_KEYS`，或测试里 `app.rehearse(steps)` | 每帧消费一步，`App::replay` 负责把 `key j` / `type ab` / `wheel -5` / `reveal /path` / `hover x y` / `menu N` / `click N` / `scroll N` / `zoom in` / `drag l r px` / `shot` / `paste …` / `ime …` 翻译成 `egui::Event` 或直接调状态方法。`rehearse` 只重置 `seed`、`seed_next`、`seed_at`，因此可以在同一个 `Session` 上接着演下一段。 |
| 指针合成 | `click_at(pos)` / `move_at(pos)` | 存一个待发坐标，下一次 `input_events()` 展开成 `PointerMoved`（`click_at` 另加按下与抬起两个 `PointerButton`）。配合 `*_hit_for_tests()` 交出的绘制期命中矩形，测试点的是**真实画出来的几何**，不是硬编码坐标。 |
| 真实事件 | `inject(Vec<egui::Event>)` | 直接把事件塞进下一帧的 `events`。用于没有键位可走的路径：`Event::Copy` / `Cut` / `Paste` / `Text` / `Ime`。`the_clipboard_chords_are_heard_in_the_windows_own_events` 与字段相关的测试都靠它。 |
| 状态注入 | `hold_selection_for_tests` / `bin_fill_for_tests` / `note_for_tests` / `open_failed_for_tests` / `set_tokens_for_tests` | 把「要跑很久或要外部条件」的前置状态直接摆好：选中集、回收站 60 项、撤销栈一条、一条失败打开、一套令牌。 |

等待的写法是这套架子的惯例：**轮询谓词，而不是睡固定时长**。`wait_for_list(want, frames)` 最多循环 `frames` 次（每次睡 20ms 再 `shoot()`）直到 `app.listed() >= want`；测试模块内部还有 `settle`、`stands_at`、`walk` 一类小助手，同样是「最多 N 帧内检查，超时后返回最后一次判断」。原因很实在：目录读取在 `FolderCache` 的线程上、预览解码在 `PreviewPane` 的线程上、`open`/`terminal`/`paste` 各自有 Job 通道，没有任何一帧能保证它们已经落地。

## 环境变量语义表

| 变量 | 读取处 | 语义 | 缺省行为 |
| --- | --- | --- | --- |
| `CRABHOP_HEADLESS` | `harness::wanted()` | 存在时按其字面值决定走无头分支：`"0"` 为否，其余任何值为是 | 未设时由 `CRABHOP_KEYS` 是否存在决定 |
| `CRABHOP_KEYS` | `harness::wanted()` / `harness::seed()` / `Session::steps()` / `App::new` | `;` 分隔的回放步骤（步骤语法见上表）。存在即（`CRABHOP_HEADLESS` 未设时）启用 harness，并决定帧数 `40 + 步数 × 24`；窗口模式下同一变量也会被 `App::new` 读成 `seed`，因此真窗口同样能回放 | 未设：无回放，步数 0，帧数 40 |
| `CRABHOP_SHOT` | `App::with_context`（存成 `(prefix, 1)`） | 截图前缀；每次截图写 `<prefix>-N.png`，`N` 从 1 递增，由 `App::shots` 的回调把 `ColorImage` 存盘并打一行 `crabhop: shot …`。是否截图由回放决定：`shot` 步骤、滚动/缩放/菜单类步骤、以及首帧列表落地都会把 `shot_wait` 置位 | 未设：`App::shots` 在拿到前缀前就返回，**一条截图命令都不会发出** |
| `CRABHOP_WINDOW` | `main::inner_size()` | `宽x高`；宽 clamp 到 320–4096，高 clamp 到 240–4096。同时决定真窗口与无头画布尺寸 | `1280×800`；解析失败也回落到它 |
| `CRABHOP_TIMING` | `metrics::ENABLED`（`OnceLock`） | 任何取值（含空串）都开启 `Timing:` 行：首帧/首次列表/首次上色、输入到帧的延迟、adapter 信息、滚动与预览上传等 | 关闭：所有 `metrics::*` 立即返回，零开销 |
| `CRABHOP_REDUCED_MOTION` | `preview::reduced_motion()`（`OnceLock`） | 存在即禁用多帧图片的逐帧动画（GIF 只显示当前帧） | 存在动画（多帧且未设此变量时建 `Anim`） |
| `CRABHOP_FONTS` | `App::new` / `App::with_context` | 值为 `late` 时**不在构造时装**令牌与字体，而是置 `dressed = false`、`dress_at = 2`；第一帧照常画完，帧末的 `if !self.dressed` 分支才 `Tokens::install_with(&ctx, &self.tokens)` 并 `request_repaint`。用来复现「首帧字体/配色尚未装上」的路径 | 构造时就 `Tokens::install_with`，`dressed = true`、`dress_at = 1` |
| `CRABHOP_DND_DEBUG` | `dnd::debug()` | 存在即把拖出的各阶段（拒绝原因、serial、协商的 action、watchdog、取消）打到 stderr；拖出失败时的 Warn toast 也提示设它 | 静默；失败只留一条「拖出未启动」的 toast |

两点补充：`PDFIUM_STATIC_LIB_PATH` 不在这张表里但同样影响能否编译/跑测试（`build.rs` 缺库只给 warning，链接期才炸，见下文命令）；`XDG_CONFIG_HOME` / `XDG_DATA_HOME` / `XDG_CACHE_HOME` / `HOME` 决定 `Config::dir()`、`Config::state()`、`Config::cache()` 的落点，测试用 seam 覆盖前两者，缓存一路没有 seam。

## 测试分层

三层，边界清晰：能用返回值说清的绝不进像素层，需要「看得见」的才进 harness。

| 层 | 位置 | 断言什么 | 代表 |
| --- | --- | --- | --- |
| 纯函数单测 | 各模块 `#[cfg(test)] mod tests` | 返回值与不变量，不碰 UI、不建窗口 | `scroll::approach` 单调收敛、`chrome::columns` 的三列比例与下限、`keys` 的和弦最短匹配、`mime::glob_match`、`pack` 真写 zip/tar.zst、`preview/*` 用 `lopdf` 与 `zip::ZipWriter` 在测试内现造 fixture |
| 像素级集成 | `src/harness.rs` 的 `mod tests`（仓库里测试数量最多的单个模块） | 一帧的可见结果：某矩形里的墨量、某颜色是否出现、光标带落在哪一行、命中矩形是否随悬停长大 | `a_headless_frame_holds_the_columns_and_the_status_bar`、`the_cursor_row_moves_with_a_replay_step`、`a_theme_recolours_the_frame` |
| 环境回放 | `tools/run-crabhop.sh` + `CRABHOP_KEYS` / `CRABHOP_SHOT` | 人眼看图、复现与留证 | 见下方命令 |

像素断言的两个原语定义了这一层的全部语汇：

- `lit(image, rect)` 数「有墨」的像素，判据是 `p.r() > 40 || p.g() > 40 || p.b() > 60`。它断言的是「这一列应该有东西 / 这一带应该更亮」，不是具体某字符。
- `cursor_row(image, x)` 在给定列上从上往下找第一个等于 `Tokens::MOCHA.cursor_bg` 的像素行，于是「按 `j` 后光标带下移了至少 0.8 个行高」这种断言可以写出来，而不必比对整张图。

测试隔离靠 `std::env::temp_dir()` 下带进程 id 的沙箱目录：每个需要真实文件的测试自建 `crabhop-<主题>-<pid>` 目录，结尾 `remove_dir_all`。同一个测试二进制里的多个测试共享 pid，所以前缀必须各不相同。

## seam 的命名约定，以及它们为什么存在

约定只有四条，但每条都有明确动机——CI 里没有显示器、没有 Wayland 剪贴板、没有可用的终端，而且**绝不该写使用者的 `~/.config/crabhop/` 或 `~/.local/share/crabhop/`**。

| 约定 | 例子 | 作用 |
| --- | --- | --- |
| `*_for_tests()` | `cursor_for_tests`、`replay_done_for_tests`、`tab_chip_hit_for_tests`、`bin_scroll_for_tests`、`preview_badge_for_tests`、`copied_for_tests` | 把 `App` 的私有状态与绘制期记下的命中矩形读出来。少数只读访问器省了后缀（`listed`、`selected_count`、`filter_text`），但同样带 `#[cfg_attr(not(test), allow(dead_code))]` |
| `set_*_for_tests()` | `set_tokens_for_tests`、`set_terminal_dry_for_tests`、`set_open_dry_for_tests`、`set_mimeapps_for_tests`、`set_mimeapps_path_for_tests`、`set_mimeapps_system_path_for_tests`、`set_frecency_path_for_tests`、`set_uri_offers_for_tests` | 注入替身：一套令牌、一个 dry-run 开关、一段账本文本、一条路径 |
| 目录覆盖 | `config::config_dir_for_tests(dir)`、`config::state_dir_for_tests(dir)` | 前者让 `Config::dir()` 直接返回 `dir`，于是 `config.toml`、`theme.toml` 落在 `dir` 下，而 `mimeapps.list` 落在它的**父目录**下；后者把 `Config::state(name)` 的基准换成 `dir`，之后仍拼 `crabhop/<name>` |
| 属性 | `#[cfg_attr(not(test), allow(dead_code))]` | seam 在**非测试构建里照样编译**（同一 crate 的 `#[cfg(test)]` 模块要调它们），只是不报 dead_code 警告——仓库没有 `tests/` 目录，所有像素级测试都是 `src/harness.rs` 内的 `mod tests` |

其中最重要的一类副作用替身是 dry-run：`set_terminal_dry_for_tests` / `set_open_dry_for_tests` 让「起一个终端」「`xdg-open` 一个文件」变成「把 `TerminalLaunch { argv, folder }` 或 `PathBuf` 往 `mpsc` 记一条」，测试再用 `terminal_spawn_for_tests()` / `open_spawn_for_tests()` 取回并断言 argv 链。`set_mimeapps_for_tests` 把「读桌面账本」换成「读一段字符串」，于是 `mimeapps.list` 的合并逻辑可以在没有桌面环境的机器上被验证。

**一个必须记住的约束**：`CONFIG_DIR` 与 `STATE_DIR` 都是 `OnceLock`，`config_dir_for_tests` / `state_dir_for_tests` **在同一个进程里只有第一次生效**。因此同一个测试二进制里所有依赖这些缝的测试必须共用同一个临时目录（`harness.rs` 的 `session()` 就统一指向 `temp_dir()/crabhop-config-<pid>/crabhop`），而不是各自 `set` 一次。新增 seam 时优先做「可注入参数」或「dry-run 开关」，别再加一个 `OnceLock`。

## 验证命令

```sh
# 一次即可：build.rs 需要 libs/pdfium/lib 里的静态库，缺了只在链接期炸
scripts/fetch-pdfium.sh

# 第一层 + 第二层：dev profile
cargo test

# 打包时的那一条（PKGBUILD 的 check()）
cargo test --release --locked

# 只跑无头回放，并把每张 shot 落成 PNG
CRABHOP_KEYS="key j;key j;shot" CRABHOP_SHOT=/tmp/crabhop cargo run

# 带 Timing 行看首帧、首次列表与 adapter
CRABHOP_HEADLESS=1 CRABHOP_KEYS="key i;type note;key C-s" CRABHOP_TIMING=1 cargo run

# 在指定目录里回放并截图（脚本自己 export PDFIUM_STATIC_LIB_PATH，可从任意目录调用）
tools/run-crabhop.sh /some/directory /tmp/crabhop
```

`tools/run-crabhop.sh` 做三件事：把 `PDFIUM_STATIC_LIB_PATH` 默认指向仓库的 `libs/pdfium/lib`（`.cargo/config.toml` 只在仓库目录下被 cargo 读到，脚本替它兜底）、`cd` 到目标目录（窗口就站在那里）、带 `CRABHOP_SHOT` 时跑 `cargo run`。第一个参数是目录，第二个是截图前缀。

关于 profile 的两条，会直接改变「测试证明了什么」：

- `[profile.dev]` 只显式写了 `debug = "line-tables-only"`，其余是 cargo 默认值——`debug-assertions = true`、`overflow-checks = true`。所以 `cargo test`（不指定 `--release`）是唯一带这些检查的跑法；`[profile.release]` 则 `lto = true`、`codegen-units = 1`、`panic = "abort"`、`strip = true`，调试断言与溢出检查都不在。仓库目前没有 `debug_assert!`，真正的差别是整数溢出：dev 下溢出会 panic 并暴露 bug，release 下静默回绕。
- `panic = "abort"` 意味着发布版没有 unwind，`preview/pdf.rs` 里用 `catch_unwind` 包 `pdf-extract` 的那层网兜不住。而 cargo 对 test 目标会忽略 profile 里的 `panic` 设定，所以 `cargo test --release --locked`（PKGBUILD 的 `check()`）仍在 unwind 语义下跑：**那条测试通过并不代表发布版行为相同**。

## 改动时的检查清单

- **换渲染目标格式或尺寸**：`padded` 的 bytes/texel、读回缓冲大小、`Renderer::new` 的 format、`ColorImage` 的组装必须一起改（见「读回」一节）。
- **改回放节奏**：`App::replay` 的 350ms 与 `harness::run()` 的 `24` 是一对常数，改一个就要改另一个。
- **新增 `CRABHOP_*`**：读取点就近做 `OnceLock` 或每帧读，并在本页的表里补一行；若它影响目录，务必同时提供 seam，否则测试会写到使用者的真实目录。
- **新增 seam**：优先 dry-run 或可注入参数；只有真的需要改全局路径时才用 `OnceLock`，并接受「进程内一次性」的代价。
- **新增像素断言**：先用 `app.layout()` + `chrome::columns` 复算矩形，再用 `lit` / `cursor_row`；不要在测试里写死坐标——几何是纯函数正是为了这件事。

## 相关页面

- [App 状态模型与单帧循环](../architecture/app-state-and-frame.md)：被 harness 逐帧驱动的 `App::frame` 的阶段顺序与不变量。
<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [按键与键位表](../workflows/keys-and-keymap.md)：`key j` 这类回放步骤最终落到哪张表上。
<!-- openwiki: broken internal link [../workflows/preview-pipeline.md] file "../workflows/preview-pipeline.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [预览管线](../workflows/preview-pipeline.md)：为什么像素断言要多等一两帧。
- [构建与发布](../operations/build-and-release.md)：`cargo test --release --locked` 与 `panic = "abort"` 的上下文。
<!-- openwiki: broken internal link [../quickstart.md] file "../quickstart.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [快速上手](../quickstart.md)：第一次构建、取 PDFium、跑无头回放的完整起步路径。
