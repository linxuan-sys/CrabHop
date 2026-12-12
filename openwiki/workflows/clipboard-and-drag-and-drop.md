---
type: workflow
title: 剪贴板交换与拖拽（Wayland 双向 + 窗口内）
description: yank 如何把目标挂成 text/uri-list 与 GNOME/KDE 风味并回退纯文本、dnd.rs 如何在窗口自己的 wl_display 上挂第二个事件队列讲 wl_data_device 的出站与入站、窗口内 idrag 的弹簧目录与标签落点，以及三条入口如何汇聚到同一个 paste 作业。
tags: [clipboard, drag-and-drop, wayland, wl-data-device, uri-list, paste-job]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-bce29556434e4e3c48a55c1b
    resource: repo://src/dnd.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-813c7f7ed93966995d50ceaf
    resource: repo://src/paste.rs
  - id: openwiki-source-65d9401d7bc1821d0fd5969b
    resource: repo://src/trash.rs
  - id: openwiki-source-8d6ab46395e43f90d75a9808
    resource: repo://src/uri_clipboard.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 剪贴板交换与拖拽（Wayland 双向 + 窗口内）

CrabHop 里「把文件搬到别处」有四条入口，三条汇聚、一条分叉。键位剪贴板的 `p` / `P`、Wayland 拖入、窗口内拖放**最终都调用同一个** `paste::run(paths, dest, cut, force)`——所以进度、错误串、撤回类型只需要维护一份。唯一不同的是拖出：文件已经由接收方取走，本程序要做的是把原件清掉，于是它落在 `trash::remove`。

四条入口的技术路径也各不相同：剪贴板走 `wl-clipboard-rs`（自己的连接），拖出与拖入走 `src/dnd.rs` 在窗口自己的 `wl_display` 上说的 `wl_data_device`，窗口内拖放是纯 egui，只有指针离开窗口那一刻才交接给 `dnd.rs`。

| 文件 | 职责 | 边界 |
| --- | --- | --- |
| `src/uri_clipboard.rs` | 把路径变成 `text/uri-list`、GNOME `x-special/gnome-copied-files`、KDE `application/x-kde-cutselection`、纯文本等八种 MIME 源 | 只做字符串变换 + 交给 `wl-clipboard-rs` 挂源，不读剪贴板 |
| `src/dnd.rs` | 在窗口自己的 `wl_display` 上挂第二条 `EventQueue`，出站 `WlDataSource`、入站 `WlDataOffer`、拖影 shm 表面、3 秒看门狗 | 不复制文件、不判断目标目录合法性 |
| `src/paste.rs` | 真正落盘：复制/移动/覆盖、`move_back` 撤回、临时名 + rename 的原子落位 | 不认识 MIME、不认识剪贴板 |
| `src/app.rs` | `yank` / `paste` / `dnd_poll` / `idrag_poll`：策略层——拒绝回收站、滤掉同目录与自身子孙、补发指针释放、选撤回类型 | 不碰 Wayland 协议细节 |

## 为什么 `dnd.rs` 要自己开一条事件队列

winit 0.30 不暴露 `wl_data_device`，所以拖拽不可能从 egui 事件里拿到。`Dnd::attach(frame)` 的做法是从 `eframe::Frame` 取 `RawDisplayHandle::Wayland` / `RawWindowHandle::Wayland`，用 `Backend::from_foreign_display` 借用窗口**自己的**连接，再用 `ObjectId::from_ptr` 把窗口的 surface 指针认成 `WlSurface`，然后 `registry_queue_init` 起一条独立的 `EventQueue`——这正是 smithay-clipboard 的手法。`App` 每帧调 `dnd.poll()` 手工泵这条队列，因此不需要第二套事件循环线程。

attach 的门槛与降级都写在这里：

- 不是 Wayland（`RawDisplayHandle` 不匹配）→ 直接 `None`；
- `wl_data_device_manager` 绑不到 `3..=3` → `None`。v3 是地板，因为承载移动语义的 `action` / `dnd_finished` 事件从 3 才有；
- seat 只取第一个（`1..=5`），多 seat 机器上拖拽走第一把椅子；
- `wl_shm` / `wl_compositor` 是**可选**的：绑不到就没有拖影，拖拽本身照常；
- 最后 `queue.roundtrip` 等 seat 的 `capabilities` 到达，`WlSeat` 的 dispatch 里才 `get_pointer` 与 `get_data_device`。

`App::ui` 里有一道 `dnd_try` 闩，保证 attach 只试一次，并把结果打到 stderr：`crabhop: wayland drag attached` / `unavailable`。**降级是静默的**——X11 会话或老合成器上窗口照常工作，只是没有拖拽，也没有 toast 提醒。

## 剪贴板：`yank` 挂什么、怎么降级

`App::yank(cut, ctx)`（`y` / `x`、`Ctrl+C` / `Ctrl+X`、右键菜单的复制/剪切都到这里）先取 `targets()`：选择集非空则取整份选择并按路径排序，否则只有光标行。然后：

```rust
if !(self.uri_offers && crate::uri_clipboard::offer(&targets, cut)) {
    ctx.copy_text(text);
}
```

也就是说，**文件 MIME 挂不上时退回 egui 的纯文本复制**（每行一个绝对路径）。挂源成功时 `wl-clipboard-rs` 负责把八种 MIME 一起交出去：

| MIME | 内容 | 用途 |
| --- | --- | --- |
| `text/uri-list` | 每行一个 `file://` URI，`\r\n` 结尾 | 标准入口，Nautilus / Thunar / 浏览器都认 |
| `x-special/gnome-copied-files` | 首行 `copy` 或 `cut`，其后 `file://` 行 | GNOME 用它区分复制与剪切 |
| `application/x-kde-cutselection` | `"1"` / `"0"` | KDE 的剪切标志 |
| `text/plain;charset=utf-8`、`text/plain`、`STRING`、`UTF8_STRING`、`TEXT` | 每行一个绝对路径 | 粘进终端、编辑器、聊天框 |

`uri_list()` 的编码复用 `preview::file_uri`（逐字节百分号转义），所以空格与中文路径都能被别的程序正确解回。`Options` 上两个开关都是为了让「声明的 MIME 就是交出去的 MIME」：`omit_additional_text_mime_types(true)` 让 `wl-clipboard-rs` 不再自己追加额外的文本类型（八种由本模块逐条声明），`trim_newline(false)` 保住载荷的原始字节，`text/uri-list` 的 `\r\n` 行尾与 GNOME 风味的首行都不被改写。

`App.yank` 还记下 `Yank { paths, cut }` 这份**窗口内自己的**剪贴板，`Y` / `X` 是 `unyank`（只清状态、清选择，不碰系统剪贴板）。`p` / `P`（`Action::Paste { force }`）只读这份 `Yank`，所以**外部剪贴板里的 `text/uri-list` 目前读不进来**——README 把「剪贴板入方向」列为未完成项，拖入是已经通了的那一半。

`uri_offers` 字段的唯一用途是测试：`Session::new` 里 `set_uri_offers_for_tests(false)`，让 `yank` 走 `ctx.copy_text` 分支，`Session` 便能从 `OutputCommand::CopyText` 读到文本（`copied_for_tests()`）。没有这个开关，无头 CI 上每次 `y` 都会真的去挂 Wayland 剪贴板。

## 出站拖拽：`WlDataSource` → `Moved` → 清原件

出站有两个发起人：行上的 `drag_started()`（`drag_row`）与窗口内拖拽离开窗口时的交接（`idrag_poll`）。两者都调 `Dnd::start(paths, scale, move_ok)`。

`start` 的前置条件是硬性的：必须有 `serial`、`manager`、`device` 三样。`serial` 来自 `WlPointer` 的 `Button` 事件——**必须是我们自己 surface 上的 BTN_LEFT（`0x110`）按下**，因为合成器会核对 `start_drag` 的 serial 与这次按下是否一致。这也是为什么 `start` 必须在「左键还按着」的那一帧调用：egui 的 `drag_started()` 恰好就是那一刻。

`start` 做的事情依次是：`create_data_source` → `offer("text/uri-list")` + `offer("text/plain;charset=utf-8")` → `set_actions(drag_actions(move_ok))` → 造 shm 拖影 `Icon` → `start_drag`。注意**出站只 offer 两种 MIME**：拖拽的接收方几乎只读 `text/uri-list`，GNOME/KDE 风味是剪贴板那边的需求。

```mermaid
flowchart TD
    A["drag_row 或 idrag 拖出窗口"] --> B["dnd::start：serial 来自 BTN_LEFT 按下"]
    B --> C["WlDataSource offer text/uri-list 与 text/plain"]
    C --> D{"WlDataSource 事件"}
    D -->|"Send"| E["后台线程写 uri_list 或路径文本"]
    D -->|"Action"| F["记下协商的 action"]
    D -->|"DndDropPerformed"| G["记 dropped_at 起 3 秒看门狗"]
    D -->|"DndFinished"| H["finish(action, paths)"]
    D -->|"Cancelled"| I["Outcome::Ended"]
    G -->|"3 秒内没有 Finished"| I
    H -->|"action 含 Move"| J["Outcome::Moved(paths)"]
    H -->|"Copy 或空 action"| I
    J --> K["dnd_move → TrashJob::Purge(trash::remove)"]
    I --> L["什么都不做"]
    K --> M["补发 PointerButton release"]
    L --> M
```

图：出站拖拽从 `start` 到「原件被清掉或什么都不做」的完整分支；两条出口都必须补发指针释放。

几条决定行为的细节：

- **默认复制，`Shift` 才允许移动。** `drag_actions(move_ok)` 在 `move_ok == false` 时只给 `DndAction::Copy`，所以接收方**无法**协商出 Move；按住 `Shift` 起拖才给 `Copy | Move`。单测 `a_drag_out_offers_move_only_when_shift_was_held` 钉住这一点。理由写在注释里：有的接收方（QQ）会在 `dnd_finished` 之后很久才去读文件，默认给 Move 就等于让接收方有机会把原件删掉而副本还没读出来。
- **只有 `DndFinished` 才能让原件离开。** `finish(action, paths)` 只看**协商出来的** `action`：含 `Move` → `Outcome::Moved(paths)`，否则 `Outcome::Ended`。空 action 也算 `Ended`——「什么都没协商出来」意味着没人取走东西。单测 `a_finished_move_hands_back_the_originals` 同时断言「协商的 action 赢过 offer 的 action」。
- **写管道在独立线程。** `WlDataSource::Send` 里 `std::thread::spawn(move || write_all(fd, ...))`，`EPIPE`（接收方半路走开）被吞掉，随后合成器会发 `Cancelled`。这样接收方不读也不会卡住一帧。
- **3 秒看门狗。** `DndDropPerformed` 之后 `poll()` 检查 `dropped_at.elapsed() > 3s`；超时就地销毁 source 与 icon、给出 `Outcome::Ended`。理由很具体：一个「投递了但永不 `finish`」的接收方会把之后每一次拖拽都卡在 `state.drag.is_some()` 上（`start` 会以 `busy` 拒绝）。注释里写明 `finish` 跟随的是 uri-list 的读取而不是文件复制，所以 3 秒足够宽。
- **协议错误后停止泵。** `poll()` 开头检查 `conn.protocol_error()`，非空就直接返回空事件，不再碰这条连接。

`App::dnd_poll` 拿到 `Event::DragEnded(outcome)` 后做两件事：

1. **补发一次 `PointerButton { pressed: false }`。** 拖拽期间指针被合成器 grab，winit 收不到这次松开，egui 会一直以为左键还按着——不补发，下一次点击就被吞掉。这是整条链上最容易漏、也最难查的不变量。
2. `Outcome::Moved(paths)` 收进 `self.dnd_move`，下一次 `dnd_poll` 开头用 `TrashJob::Purge(trash::remove(paths), "已拖出移动 N 项")` 清掉原件，并从选择集里移除。**这条路径没有撤回**：注释的解释是「目标在哪是接收方的秘密，和别的文件管理器一样」。

## 入站拖拽：`Dropped` → `paste::run`

入站从 `WlDataDevice::Enter` 开始，但只有满足两个条件才被接受：offer 的 `mimes` 里**有 `text/uri-list`**，且 `source_actions & allowed(state)` 非空。不满足就 `destroy` 掉 offer、从 `offers` 表里删掉，静默拒绝——「拖进来一个链接、一张图、一段祈祷，都礼貌拒绝」。

`allowed(state)` 是自拖保护：**如果此刻我们自己在拖出（`state.drag.is_some()`），就只允许 `Copy`**，否则同一份文件「自己拖到自己身上」会让 source 半边删掉 target 半边拒绝复制的原件。`preferred(supported, shift)` 再从允许集合里挑：`Shift` 且支持 Move 就 Move，否则支持 Copy 就 Copy，再否则原样返回（只有 Move 的源就只能是 Move）。它永远落在 `supported` 之内，因为「偏好一个源没提供的 action」会被合成器当成协议错误杀掉连接。单测 `the_preferred_action_stays_inside_what_the_source_offers` 覆盖三种边界。

拖拽中途按下/松开 `Shift` 也会即时重协商：`App::dnd_poll` 每帧把 `ctx.input(|i| i.modifiers.shift)` 喂给 `Dnd::set_shift`，状态变化且当前有 `incoming` offer 时重发 `set_actions`。`Motion` 事件里也重发一次，因为指针移动会重置合成器的提示。

`Drop` 的处理是这条链上唯一碰文件描述符的地方：

1. 先把上一笔还没回读的 `reading` 关掉（`finish` + `destroy`），不留泄漏；
2. `libc::pipe` 造一对 fd，`offer.receive("text/uri-list", write_fd)` 把写端交给合成器转给源，**我们立刻 `drop(write_fd)`**，这样读端才能等到 EOF；
3. 起一个线程 `File::from(read_fd).take(MAX_LIST).read_to_end(&mut buf)`，读完经 `read_tx` 送回；
4. `state.reading = Some((offer, action))`，等下一次 `poll()` 把字节取走。

`MAX_LIST = 16 * 1024 * 1024`：注释说得很直白——比这更大的 uri-list「不是文件拖拽，是错误或攻击」。超出的部分被 `take` 截断，解析出来仍是前缀里的合法路径。

`poll()` 侧收到字节后 `decode`：按行切、去 `\r`、跳过空行与 `#` 注释、只认 `file://` 前缀（`file://localhost/...` 也认）、百分号解码（非法 `%ZZ` 整行丢弃），得到 `Vec<PathBuf>`；`cut` 取自入站 offer 的**协商结果** `action.contains(Move)`。非空才推 `Event::Dropped { paths, cut }`。

`Selection` 事件被显式忽略并销毁 offer：**剪贴板流量属于另一条连接上的 `wl-clipboard-rs`**，`dnd.rs` 只处理拖拽。这就是为什么 `dnd.rs` 只为一个 MIME 建管道——它不需要为「读剪贴板」负任何责任。

```mermaid
flowchart TD
    A["WlDataDevice::Enter"] --> B{"mimes 含 text/uri-list 且 supported 非空"}
    B -->|"否"| B1["destroy offer，静默拒绝"]
    B -->|"是"| C["accept 并 set_actions(preferred)"]
    C --> D{"下一个事件"}
    D -->|"Leave"| D1["destroy offer → Event::Left"]
    D -->|"Motion 或 Shift 变化"| D2["重发 set_actions"]
    D -->|"Drop"| E["pipe 加 receive text/uri-list"]
    E --> F["后台线程读，上限 MAX_LIST 16 MiB"]
    F --> G["decode file:// 行 → Event::Dropped 带 cut"]
    G --> H{"当前标签是回收站"}
    H -->|"是"| H1["toast 回收站不收拖入"]
    H -->|"否"| I["滤掉同目录与自身子孙"]
    I -->|"全被滤掉"| I1["toast 这些文件本来就在当前目录"]
    I --> J["dnd_drop → paste::run(paths, dest, cut, false)"]
```

图：入站拖拽从 `Enter` 的门槛到落进 `paste::run`；拒绝分支（非文件拖拽、回收站、无实际变化）都不产生任何文件系统动作。

策略层在 `App::dnd_poll` 里，三条不变量都在这里：

- **回收站不收拖入。** `in_bin()` 为真时只推一条 Warn toast「回收站不收拖入」，不启动作业。
- **落到自己目录、或把目录拖进自己的子孙，是 no-op 而不是错误。** 过滤条件是 `path.parent() != Some(dest) && !dest.starts_with(path)`；全被滤掉时推「这些文件本来就在当前目录」。第二条判断是防止「把 `a/` 拖进 `a/b/`」这种会造出无限递归的移动。
- **落地走 `paste::run(paths, dest, cut, false)`。** `force = false`，所以同名会失败并变成一条 Err toast，而不是静默覆盖；`cut` 同时写进 `self.paste_cut`，供 `paste_poll` 决定撤回类型。之所以复用粘贴作业而不是自己写一遍复制逻辑：进度、错误串、撤回（`Undo::Moved` / `Undo::Paste`）全都跟着来。

拖入/拖出进行中时 `dnd_poll` 末尾会 `ctx.request_repaint_after(16ms)`：指针被合成器 grab 之后 winit 什么都不报，egui 会自己睡过去，而队列泵是靠每帧的 `poll()` 推动的。`dnd_hover` 还会让当前列表描一圈 accent 边，作为「松手会落在这里」的提示。

## 窗口内拖拽：`idrag` 的弹簧目录与落点

窗口内拖拽完全不讲协议：`IDrag { paths, tab_hover }` 加几个瞬态字段，全部由 egui 的指针状态驱动。`drag_row` 是入口——它按「光标行是否在选择集里」决定拖的是整份 `targets()` 还是单独一行，然后推一条提示「拖动 N 项（放到目录上移动，拖出窗口即拖出）」。

```mermaid
flowchart TD
    A["行上 drag_started → drag_row"] --> B["IDrag 记下 paths 与 tab_hover"]
    B --> C{"指针状态"}
    C -->|"移出窗口"| D["dnd::start 交接成 Wayland 拖出"]
    D -->|"start 失败"| D1["toast 拖出未启动，提示 CRABHOP_DND_DEBUG"]
    C -->|"悬停父列满 1 秒"| E["leave() 回到上一级"]
    C -->|"悬停目录行满 1 秒"| F["go(target) 弹簧进入"]
    C -->|"悬停标签芯片满 600ms"| G["tab_switch 切过去"]
    C -->|"松开"| H["dest = idrag_target 或标签页路径或当前目录"]
    H --> I{"回收站标签"}
    I -->|"是"| I1["toast 回收站不收拖入"]
    I -->|"否"| J["滤掉同目录与自身子孙"]
    J -->|"全被滤掉"| J1["toast 没有可移动的项（同目录或自身内部）"]
    J --> K["dnd_drop = (paths, true) → paste::run 移动"]
```

图：窗口内拖拽的四条悬停分支与松开后的落点判定；唯一的落盘方式是「移动」，复制不在窗口内的语义里。

关键机制：

- **落点由 `draw` 写、由 `idrag_poll` 读。** `idrag_target` 是一份「本帧绘制期间重新计算」的瞬态：`frame` 在 `idrag_poll` 之后**立刻清空**它，`draw` 在画当前列与父列的行时按指针位置重新填（命中目录行时填 `path.join(name)`，父列的目录行同理）。因此改这两处的任何一处都要同步改另一处，否则会出现「悬停高亮了但松手落到别处」。
- **弹簧目录 1 秒。** 悬停一个目录行满 `1s`（`idrag_spring` 记 `(PathBuf, Instant)`，换了目标就重置）就 `go(target)` 进入，同时清掉 `idrag_target`——进入之后落点变成新目录本身。
- **父列 1 秒回上一级。** 悬停左侧父列满 `1s` 就 `leave()`。这让「中间列显示你来自的目录、松手落到父级」成立，也是唯一一处不经过目录行的上行入口。
- **标签芯片 600ms 切换。** 悬停标签满 `600ms` 且不是当前标签就 `tab_switch`，桌面习惯的「拖到标签上等它切过去」。
- **离开窗口 = 交接成桌面拖拽。** 离开判定有三条并行依据：`PointerGone` 事件、指针位置为 `None`、指针落在 `viewport_rect` 之外——「哪条平台真的发就用哪条」。命中后把 `paths` 与 `shift` 交给 `dnd.start`，成功推「拖出 N 项（松开即落到目标程序）」，失败推「拖出未启动（`CRABHOP_DND_DEBUG=1` 可看原因）」。
- **松开在窗口内 = 移动。** `dnd_drop = Some((paths, true))`，`cut` 恒为 `true`。落点优先级是 `idrag_target`（目录行/父列）→ 悬停的标签芯片路径 → 当前标签页路径。这里同样滤掉同目录与自身子孙，同样拒绝回收站标签，同样走 `paste::run`，因此**拖放移动也能 `u` 撤回**（`Undo::Moved` → `paste::move_back`）。
- **拖影。** `dnd::icon_rgba(many)` 把与 Wayland 侧同一份 `paint()` 像素转成 egui `ColorImage`（96×96，多选时画成叠页），在 `draw` 的最后一笔以 48×48 画在指针右下 12px 处——所以它盖在所有浮层之上，和 Wayland 侧 `Icon` 的「骑在指针上」是同一个视觉。

`idrag_poll` 在没有拖拽时立即返回；拖拽中则每帧 `set_cursor_icon(Grabbing)` 并 `request_repaint_after(100ms)`。

## 落盘：`paste.rs` 的语义

`paste::run(paths, dest, cut, force)` 起一个线程，逐项处理，**第一个错误即中止整批**并把错误串发回：

- 目标名取 `dest.join(path.file_name())`；没有 `file_name` 的路径（`/`、`..`）直接跳过；
- `same_file(path, to)`（直接相等，或 canonicalize 后相等）→ `Err("来源与目标是同一个")`。这条挡在 `force` 之前，所以「强制粘贴到自己身上」不会删掉原件；
- 目标已存在且 `!force` → `Err("… 已存在")`。`App::paste` 会先算一遍冲突并弹确认框，用户确认后带 `force = true` 再来一次；
- `force` 且目标是目录 → 先 `remove` 掉再写；
- `cut` 优先 `std::fs::rename`（同一文件系统上就是移动），失败退回「复制 + 删原件」；`!cut` 只复制；
- 复制一律「先写临时名 `.crabhop-paste-<name>-<seq>` 再 `rename` 落位」，失败清理临时件。所以目标位置永远不会出现半写的文件，覆盖失败也不会毁掉旧文件（单测 `a_force_paste_onto_itself_keeps_the_file_and_a_failed_one_keeps_the_old` 断言了「旧目标存活」与「不留 `.crabhop-paste-` 残件」）；
- 符号链接复制的是链接本身（`read_link` + `symlink`），目录递归复制整棵树。

`Job::poll()` 的三种结果对应三种 UI 处理：`None` 保留作业并 60ms 后再看；`Ok(Done { count, pairs })` 推「已复制/已移动 N 项」并压一条撤回（`Undo::Paste` 把副本送进回收站，`Undo::Moved` 调 `paste::move_back` 走回原处）；`Err(String)` 推一条 `粘贴失败：…` 的 Err toast。通道断开被翻译成 `"粘贴意外中断"`，而不是安静地返回 `None`。

`move_back(pairs)` 是撤回的另一半：对每个 `(from, to)`，目标不存在就跳过，`from` 已经存在就整体报错（不覆盖），否则 `rename` 或「复制 + 删」。所以撤回是**尽力而为但绝不破坏**的。

## 失败、降级与诊断

| 情形 | 表现 | 怎么查 |
| --- | --- | --- |
| X11 会话 | `Dnd::attach` 返回 `None`，`App` 打印一次 `wayland drag unavailable`，窗口内拖拽照常但拖出窗口只是 toast「拖出未启动」 | 看 stderr 那一行 |
| 合成器 `wl_data_device_manager` 低于 v3 | 同上（`bind(3..=3)` 失败） | 同上 |
| 没有 `wl_shm` / `ARGB8888` | 拖拽可用但没有拖影（`Icon::new` 返回 `None`） | 视觉判断 |
| 拖出被拒绝（无 serial / 已在拖 / 空路径） | `start` 返回 `false`，toast「拖出未启动（`CRABHOP_DND_DEBUG=1` 可看原因）」 | `CRABHOP_DND_DEBUG=1` 把 `dnd: start refused — empty=… busy=…` / `serial=… manager=… device=…` 打到 stderr |
| 接收方投递后不 `finish` | 3 秒后看门狗强制结束并给 `Outcome::Ended`（原件不动） | `dnd: watchdog — target never finished, forcing end` |
| 协议错误 | `poll()` 从此返回空事件，不再泵这条连接 | 只影响拖拽，剪贴板另走一条连接 |
| 挂 uri-list 失败 / 测试环境 | `yank` 退回 `ctx.copy_text` 纯文本 | `copied_for_tests()` 能读到 |
| 拖入的是回收站标签 | Warn toast「回收站不收拖入」，不启动作业 | — |
| 拖入/拖内落到自己目录或自身子孙 | Warn toast，不启动作业 | — |

`CRABHOP_DND_DEBUG` 存在即让 `dnd::debug()` 为真，把出站各阶段（start 的 serial 与 many、协商的 action、drop performed、finished、cancelled、看门狗、入站 enter 的 source actions、入站文件数与 action）打到 stderr；不设时整条链完全静默。

## 测试覆盖

纯函数层钉住的是「策略不能漂」：

- `dnd.rs`：`drag_actions` 默认只 Copy、`Shift` 才开 Move；`finish` 只看协商 action 且空 action 算 `Ended`；`decode` 能处理注释、空行、`file://localhost/`、中文百分号编码与非法 `%ZZ`；`preferred` 不会偏好源没提供的 action；`paint` / `icon_rgba` 的「页面不透明、角上透明」。
- `paste.rs`：复制保留原件、剪切带走原件、同名不带 `force` 被拒、`force` 覆盖成功、`move_back` 走回原处且源处有同名时拒绝、强制粘贴到自身不毁原件、失败不留临时件。
- `uri_clipboard.rs`：`uri_list` 每行一个编码 URI 且 `\r\n` 结尾（空输入是空串）、GNOME 风味的 `copy`/`cut` 首行、KDE 的 `"0"`/`"1"`、`paths_text` 一行一路径。

集成层（`src/harness.rs`）覆盖的是键位剪贴板这一路：`Session` 关掉 `uri_offers` 后，`Ctrl+C` / `Ctrl+X` / `Ctrl+V` 分别走到 `yank` 与 `paste` 的门（无 yank 时 Ctrl+V 推「先复制或剪切（y / x）」），`y` / `x` 把路径文本送进 `OutputCommand::CopyText`，选择集整份被 yank。**Wayland 的出站与入站拖拽、窗口内拖拽都没有集成测试**：CI 里没有合成器、没有第二个程序可以当拖拽对手，所以这一层靠 `dnd.rs` 的单测与 `CRABHOP_DND_DEBUG` 的人工诊断兜住。

## 相关页面

- [系统全景与模块分工](../architecture/overview.md)：`paste.rs` 在「拥有文件系统副作用的模块」里的位置、Job/mpsc 的通用模式，以及「Wayland 直连」这条依赖硬约束。
- [App 状态模型与单帧循环](../architecture/app-state-and-frame.md)：`dnd_poll` / `idrag_poll` 为什么必须早于 `draw`、`idrag_target` 为什么在 poll 之后立刻被清空、拖拽期间的 16ms 重绘节奏。
- [渲染与布局](../architecture/rendering-and-layout.md)：拖影为什么是整帧最后一笔、三列几何与 `chrome::columns` 如何决定父列矩形（父列悬停判定用的就是它）。
- [桌面集成：MIME 猜测、.desktop 扫描与 mimeapps 账本](../integrations/desktop-apps-and-mime.md)：`text/uri-list` 与 MIME 的另一处交界。
<!-- openwiki: broken internal link [../workflows/file-operations.md] file "../workflows/file-operations.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [文件操作与粘贴/撤回](../workflows/file-operations.md)：`paste::run` / `move_back` 与删除、重命名、建链接共享的撤回栈。
<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [按键与键位表](../workflows/keys-and-keymap.md)：`yank` / `yank --cut` / `unyank` / `paste` / `paste --force` 如何从 `keymap-default.toml` 解析成 `Action`。
- [无头回放测试架与测试策略](../testing/headless-harness-and-tests.md)：`set_uri_offers_for_tests` 与 `CRABHOP_DND_DEBUG` 在 seam 与环境变量表里的位置。
