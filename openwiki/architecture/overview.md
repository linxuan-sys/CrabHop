---
type: architecture
title: 系统全景与模块分工
description: CrabHop 单二进制的启动三分支（无头 harness / 桌面注册 / eframe 窗口）、App 与各模块对状态和文件系统副作用的所有权边界，以及统一的「UI 线程 ← mpsc Job ← 后台线程」模式与依赖上的四条硬约束。
tags: [architecture, module-boundaries, threading, jobs, dependencies, egui]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T11:47:01.256Z
sources:
  - id: openwiki-source-4905fab56ecf9fa5e1ebbf3f
    resource: repo://.cargo/config.toml
  - id: openwiki-source-36f054f1f38f2197a6af5bca
    resource: repo://build.rs
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-c175cc717b5db11a8003edfd
    resource: repo://src/bulk.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-bce29556434e4e3c48a55c1b
    resource: repo://src/dnd.rs
  - id: openwiki-source-13020b27e7aa3323fe471818
    resource: repo://src/folder.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-b55a21a31ede1b56cd31a6a6
    resource: repo://src/main.rs
  - id: openwiki-source-499605b956b448fbc1f76ca6
    resource: repo://src/mount.rs
  - id: openwiki-source-890d8d4d74a5af008999eb5b
    resource: repo://src/open.rs
  - id: openwiki-source-34eaf5e47528ea24fc349221
    resource: repo://src/pack.rs
  - id: openwiki-source-813c7f7ed93966995d50ceaf
    resource: repo://src/paste.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-04985c59e2895f50d06bbf98
    resource: repo://src/preview/img.rs
  - id: openwiki-source-0bfc8229af0813fb36d19dce
    resource: repo://src/preview/pdf.rs
  - id: openwiki-source-4f6ffc7e4a22c3a12fec3eee
    resource: repo://src/search.rs
  - id: openwiki-source-52c086aea1c869bfb264b956
    resource: repo://src/shell.rs
  - id: openwiki-source-157c155176b5306e18725f4f
    resource: repo://src/tokens.rs
  - id: openwiki-source-65d9401d7bc1821d0fd5969b
    resource: repo://src/trash.rs
  - id: openwiki-source-8d6ab46395e43f90d75a9808
    resource: repo://src/uri_clipboard.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 系统全景与模块分工

CrabHop 是一个 crate、一个二进制（`[[bin]] name = "crabhop"`，`src/main.rs`）。它不是「一个模型 + 一层 UI」：窗口自己就是状态所有者，也自己把每一行画出来。整个 `src/` 是 32 个模块组成的扁平平铺结构，`main.rs` 只有一句 `mod` 清单加三条启动分支。

这篇页回答三个问题：**进程怎么起来**、**谁拥有什么系统**、**后台工作怎么回到 UI 线程**。状态形状与单帧顺序在 [App 状态模型与单帧循环](app-state-and-frame.md) 里；几何、令牌与排版在 [渲染与布局](rendering-and-layout.md) 里。

## 启动：main 的三条分支

`main()` 做的第一件事是 `metrics::start()`（只为 `CRABHOP_TIMING` 计时），随后只有三条互斥的分支。

```mermaid
flowchart TD
    Main["main()"] --> Timing["metrics::start()"]
    Timing --> Ask{"harness::wanted()"}
    Ask -->|"CRABHOP_HEADLESS 非 0，或存在 CRABHOP_KEYS"| Run["harness::run()"]
    Run --> Session["Session::new：egui::Context + wgpu 离屏纹理"]
    Session --> WithCtx["App::with_context(ctx, seed)"]
    Run --> Print["打印 painted N frames，返回 Ok"]
    Ask -->|"否"| Reg["desktop::register()"]
    Reg --> Vp["ViewportBuilder：标题 + inner_size + 内嵌 PNG 图标"]
    Vp --> Native["eframe::run_native"]
    Native --> New["App::new(cc)"]
    New --> WithCtx
    WithCtx --> Frame["App::frame(ui)，每帧一次"]
    Session --> FrameLoop["ctx.run_ui → App::frame(ui)"]
    FrameLoop --> Frame
```

图：`main()` 的三条分支，以及无头会话与窗口会话最终汇入同一个 `App::frame`。

三条分支的判定与后果：

- **无头 harness 优先。** `harness::wanted()` 的规则是：`CRABHOP_HEADLESS` 存在时按其字面值（`"0"` 视为否），否则只要 `CRABHOP_KEYS` 存在就为真。命中即调 `harness::run()`，画完固定帧数（`40 + 步骤数 × 24`）后打印 `crabhop: headless harness painted N frames` 并从 `main` 返回——**不会**注册桌面项，也**不会**创建窗口。
- **桌面注册不阻塞窗口。** `desktop::register()` 从 `XDG_DATA_HOME`（缺省 `~/.local/share`）推出数据目录，写 `applications/crabhop.desktop` 与三档 `icons/hicolor/{512,256,128}x.../apps/crabhop.png`，`crabhop.desktop` 已存在就整体跳过；写完再以空输出 spawn `update-desktop-database` 与 `gtk-update-icon-cache`。这两个外部命令失败无声——注册不是启动的必要条件。
- **窗口。** 视口尺寸来自 `inner_size()`（`CRABHOP_WINDOW=WxH`，夹在 320–4096 / 240–4096，缺省 1280×800），图标是 `include_bytes!` 内嵌的 256px PNG（`main.rs` 有单测证明它能解码成 RGBA）。随后 `eframe::run_native` 回调 `App::new(cc)`。

`App::new` 与 `App::with_context` 的分工是刻意的：`new` 负责**只有存在真实 `CreationContext` 时才成立**的事——读 `Tokens::theme()`、在非 `CRABHOP_FONTS=late` 时把字体与配色装进 egui、解析 `CRABHOP_KEYS` 成回放步骤、起一个 `notify` 监听 `~/.config/crabhop/theme.toml` 做热重载；`with_context(ctx, seed)` 才是真正的构造函数，它 `Config::load()`、`Keys::load()`、`preview::warm_pdf()`、`FolderCache::spawn(ctx)`、`PreviewPane::new(ctx)`。世界以外的一切都在 `with_context` 里，所以 harness 能用一个默认 `egui::Context` 直接造出**同一份** `App`。

## 谁拥有什么系统

不按目录罗列，按所有权分四层。

### 一、状态所有者

| 所有者 | 拥有什么 | 边界 |
| --- | --- | --- |
| `App`（`src/app.rs`） | 整窗状态：tabs、selection、yank、sort/hidden/columns、所有 `Option<Job>` 字段、菜单/侧栏/浮层、以及本帧的瞬态（`body`、`hover`、`idrag_target`） | 唯一实现 `eframe::App`；`App::frame` 是唯一入口 |
| `Tab` / `View`（`src/app.rs`） | 每标签页的目录栈、`view`（行序下标）、滚动、父列座位、回收站视图 | 目录视图是**标签页**的，不是全局的 |
| `FolderCache`（`src/folder.rs`） | 目录快照 `Arc<Snapshot>`、`notify` 监听的登记表、按目录的项数提示 | 唯一有权读目录内容的模块 |
| `PreviewPane`（`src/preview.rs`） | 预览列的一切：当前项、`Kind`、纹理、LRU、排版缓存、解码信号量、预加载队列 | 唯一有权解码图片/PDF/文档的模块 |
| `Keys`（`src/keys.rs`） | 解析后的和弦表、描述、帮助面板的行、`Sequence` 消歧 | 只解析，不执行 |
| `Tokens` / `Config`（`src/tokens.rs`、`src/config.rs`） | 颜色、字号、字体；三列比例 | 各自的 `OnceLock`/`Mutex` 单例与文件层叠 |

`FolderCache` 的形状决定了「文件被别的程序创建」不需要显式失效：`get(path)` 在缓存未命中时**立即**返回一个 `loading: true` 的 `Snapshot`，同时把路径塞进 `tokio::sync::mpsc` 无界通道；一个专用线程持有双 worker 的 tokio 运行时，用 `spawn_blocking` 调 `read_sync`，写回时**插入一个新的 `Arc<Snapshot>`** 并 `ctx.request_repaint()`。视图层的缓存键含快照指针，因此指针一换就等于失效（见 [App 状态模型与单帧循环](app-state-and-frame.md)）。监听侧是 `notify::recommended_watcher` 的非递归监听，事件按 200ms 去抖后重读目录，同样换新 `Arc`。

### 二、拥有文件系统副作用的模块

只有下面这些模块会写盘，其余一律是只读或纯计算：

- `paste.rs`：复制/移动（先写临时名再落位）、`move_back` 撤回；错误以 `Result<T, String>` 单条回传，出错即中止整批。
- `trash.rs`：经 `trash` crate 删除/恢复/永久删/清空，以及 `in_trash` 的路径推断。
- `pack.rs`：zip / tar / tar.zst 打包，另有 `AtomicUsize` 的进度计数。
- `bulk.rs`：批量建文件/建目录，`parse` 判 `Create/Exists/Repeat/Invalid`，`commit` 只落实 `Create`。
- `app.rs` 自己：重命名（`std::fs::rename` + `cache.forget`）、建符号/硬链接（`symlink`/`hard_link`），以及打开方式里对 `mimeapps.list` 的合并写（`desktop::write_atomic`）。
- `desktop.rs`：菜单项与图标的首次注册。
- `config.rs` / `book.rs` / `frecency.rs` / `open.rs` / `shell.rs`：各自的 TOML/JSON 状态文件落盘（`Config::ensure` 以 0700 建目录）。
- `preview/`：图片桶与 PDF 页桶（都是 `~/.cache/crabhop/preview-img` 下的 `*.rgba` 二进制，带 magic 头与尺寸校验）、freedesktop 缩略图与失败标记（`~/.cache/thumbnails/{large,normal,fail}`，PNG 并用 tEXt 记 `Thumb::URI`/mtime/size，读回时逐项核对）。全部写缓存目录，写不进就当没有。

### 三、只做纯函数的模块

这些是测试的主要落点，也是「改行为不必起窗口」的地方：

- `app.rs` 的自由函数：`ordered(entries, SortBy, reverse, hidden, seed) -> Vec<usize>`（返回下标而非拷贝条目）、`matches`（大小写无关子串）、`relative_target`、`expand_tilde`。
- `keys.rs` 的解析面：`FACTORY = include_str!("../keymap-default.toml")`、`Keys::parse`、`action_of`、`chord`、`Keys::feed`（`Sequence` 前缀消歧）。`Keys::load()` 只做一件事：读 `~/.config/crabhop/keymap.toml`，若缺失/不是 TOML/没有任何本窗口认识的绑定，就退回出厂表。
- `uri_clipboard.rs`：`uri_list`、`gnome_copied_files`、`kde_cut`、`paths_text` 全是字符串变换；唯一副作用是 `offer()` 把多份 MIME 源交给 `wl-clipboard-rs`。URI 编码本身是 `preview::file_uri` → `thumb::file_uri` 的逐字节百分号转义。
- `list.rs`（`cell_width`、`clipped`、`icon_for`、`columns_text`、`row_facts`）、`chrome.rs`（`columns`、`perm`）、`scroll.rs`（`wheel_rows`、`approach`）、`fuzzy.rs`（`filter`，nucleo 打分并截断到 200）、`desktop.rs` 的 `merge_defaults`/`exec_argv`/`parse_entry`。

### 四、外部进程边界

只有五类地方起子进程：`shell.rs`（`sh -c`，`process_group(0)` 以便 `libc::killpg` 取消整组）、`open.rs`（`xdg-open`、`sh -c "<命令> \"$1\""` 的自定义打开方式、`exec_argv` 直接 spawn）、`app.rs` 自己的终端启动（`terminal_chain()` 拼出 argv 后 spawn，失败经 `menu_note` 变成 toast）、`preview/video.rs`（有 ffmpeg 才抽首帧）、`desktop.rs` 的两个刷新命令。设备面板走的是 zbus 直连 UDisks2 的**阻塞 API**，仍然放在 worker 线程里（`Answer::Devices/At/Done` 三种回答），因此不产生子进程，也不需要 shell。

## UI 线程 ← mpsc ← 后台线程

所有耗时工作都遵守同一条模式：模块导出一个 `Job` 结构体，它**只**握着一个 `std::sync::mpsc::Receiver`（外加取消标志或进度原子量）；真正的工作由一个 `std::thread::spawn` 起的闭包完成，末尾 `tx.send(...)`。`App` 持 `Option<Job>`，每帧在 `draw` **之前** `try_recv` 一次，然后决定是保留、丢弃还是收尾。

```mermaid
flowchart LR
    Frame["App::frame（UI 线程）"] -->|"发起：paste::run / trash::list / shell::spawn / pack::compress / search::names …"| Spawn["std::thread::spawn 闭包"]
    Spawn --> Work["阻塞工作：遍历、解压、trash crate、子进程、解码"]
    Work -->|"tx.send(Result)"| Chan["std::sync::mpsc 通道"]
    Chan -->|"poll() 内的 try_recv"| Frame
    Work -.->|"ctx.request_repaint()"| Frame
    Frame -->|"Empty：保留 Job 并 request_repaint_after"| Frame
    Frame -->|"Disconnected：Job 置 None，转成一条错误 toast"| Frame
```

图：统一的 Job 通道——工作在线程，结论经 mpsc 回到帧循环，UI 线程从不 join、从不阻塞。

图中看不到的四条约束：

1. **`Disconnected` 被当成一种业务错误。** 每个 `Job::poll` 都把通道断开翻译成中文错误串（`"粘贴意外中断"`、`"垃圾桶操作意外中断"`、`"压缩意外中断"`），而不是安静地返回 `None`。后果是：worker 崩了会变成 toast，但**不会**让 UI 挂住等一个永不到来的结果。
2. **轮询节奏是各 `*_poll` 自己报的。** `shell_poll` / `device_poll` / 模糊搜索的 `finder` 要 80ms，`paste_poll` / `undo_poll` / `trash_poll` 要 60ms，`pack_poll` 与拖拽各自不同；空闲时没有任何人 `request_repaint`，窗口就停摆。这是「帧只在有事时跑」的代价与实现。
3. **顺序是硬编码的，不是事件驱动。** `frame` 依次跑 `which_expire` → `keys` → `shell_poll` / `open_poll` / `trash_poll` / `paste_poll` / `undo_poll` / `device_poll` / `pack_poll` / `dnd_poll` / `idrag_poll` → `theme_poll` / `fuzzy_tick` / `preview.poll`，然后才 `refresh_view` 与 `draw`。键处理早于 poll，意味着一个键在同一帧启动的 Job 能在同帧被推进一步。
4. **有一类工作不走 mpsc。** `FolderCache` 用 `tokio::sync::mpsc` 发**请求**、用 `Arc<RwLock<HashMap>>` 回**结果**，靠 `ctx.request_repaint()` 通知；`PreviewPane` 用 `std::sync::mpsc` 回 `Answer { generation, key, payload }`，靠 `generation` 比较丢弃过期答案，并用 `Semaphore` 与 `available_parallelism().clamp(2, 4)` 限制同时在解码的项数；`search.rs` 分批（64 条一批）推送命中。形状统一，通道的填充方式各不相同。

`harness` 只是把同一条链路搬进离屏：`Session` 自建 `egui::Context` 与 wgpu 纹理，`ctx.run_ui(raw, |ui| self.app.frame(ui))` 逐帧调用**窗口用的那个** `App::frame`，把 tessellate 出来的图元画到离屏目标再回读。所以「测试」和「运行时」走的是同一份帧循环，差别只在输入来源与输出目的地。

## 依赖上的四条硬约束

`Cargo.toml` 的依赖段几乎每一块都带注释说明「为什么是这个而不是那个」。四条最硬的：

- **不引入 GTK/Qt。** `eframe` 以 `default-features = false` 引入，只开 `wgpu`、`wayland`、`x11`、`clipboard`、`default_fonts`、`system_fonts`。整个窗口、三列、标签栏、菜单都由 `egui` 的 painter 绘制，锁文件里没有 gtk/qt 的任何 crate。这也是「能逐像素测试」的前提：帧的内容由本程序决定。
- **PDFium 静态链接。** `pdfium-render` 开 `static` + `thread_safe` + `pdfium_7763`；`build.rs` 从 `PDFIUM_STATIC_LIB_PATH` 取库目录，把 `pdfium`、`c++`、`c++abi` 三个静态库**先逐个链接、再用 `--start-group/--end-group` 包一遍**——静态归档只解析扫描到它时已经见过的符号，而其它链接参数的顺序不归本 crate 决定。库位置由仓库自己的 `.cargo/config.toml` 指向 `libs/pdfium/lib`（相对路径），由 `scripts/fetch-pdfium.sh` 按固定 sha256 下载。库缺失时 `build.rs` 只发 `cargo:warning`，运行时 `pdf::library()` 绑定失败会打印一行并回退到 `pdf-extract` 的纯文本路径——**构建不必因为没跑过抓取脚本而失败**。
- **syntect 用 `default-fancy`，禁止 onig。** 工作区的 syntect 默认走 `regex-onig`，即 Oniguruma 这套 C 库；本 crate 显式 `default-features = false` 加 `default-fancy`，后端是纯 Rust 的 `fancy-regex`。附带好处是交叉编译与打包时不需要 C 工具链。
- **Wayland 直连。** winit 0.30 不暴露 `wl_data_device`，所以拖出/拖入由 `src/dnd.rs` 在**窗口自己的 `wl_display`** 上再挂一条 `EventQueue`，用 `wayland-client` + `raw-window-handle` 拿到的句柄说话；只有管道的读写各给一个线程，peer 卡死也不会卡住一帧。X11 会话里 `Dnd::attach` 返回 `None`，`App` 打印一次 `wayland drag unavailable` 后静默降级。

## 失败与降级一览

| 失败 | 表现 |
| --- | --- |
| `keymap.toml` 缺失/坏掉/无可识别绑定 | stderr 一行说明，整张出厂表顶上 |
| `theme.toml` 坏值/未知字段/非 TOML | stderr 一行，继续用出厂颜色（热重载同理） |
| `xdg-open` 失败 | 经 `open_failed` 通道变成「没有设置打开 X 的程序」toast，UI 不等 |
| 目录读不到 | `read_sync` 返回空表，快照照常 `loading: false` |
| 图片/PDF 解码失败 | 预览列画占位与原因，主列表不受影响 |
| worker 线程通道断开 | `poll` 返回错误串，转 toast，`Job` 置 `None` |
| PDFium 未链接 | 启动打印一行，PDF 走文本抽取 |

## 相关页面

- [App 状态模型与单帧循环](app-state-and-frame.md)：`App`/`Tab`/`View` 的形状、不变量与 `frame` 的阶段顺序。
- [渲染与布局](rendering-and-layout.md)：`chrome::columns` 的三列几何、令牌与行排版。
- [列表、目录缓存与导航语义](../workflows/listing-and-navigation.md)：上面「状态所有者」里 `FolderCache` 的两条通道、`Arc<Snapshot>` 换指针即失效，以及 `ordered`/`matches` 排序过滤与 `Tab` 的目录栈、父列座位。
- [文件操作与撤回](../workflows/file-operations.md)：上面「拥有文件系统副作用的模块」里 `paste`/`trash`/`pack`/`bulk` 各自的落盘语义、共用的撤回栈与 `*_poll` 的失败收尾。
- [按键与键位表](../workflows/keys-and-keymap.md)：`Action` 如何从 TOML 表解析、`Sequence` 如何消歧。
- [预览管线](../workflows/preview-pipeline.md)：`PreviewPane` 的 `Kind` 分派、桶缓存与预加载。
- [构建与发布](../operations/build-and-release.md)：PDFium 抓取、打包与安装脚本。
