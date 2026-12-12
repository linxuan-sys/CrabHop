---
type: architecture
title: App 状态模型与单帧循环
description: CrabHop 中 App/Tab/View/Trail/ParentView/Scroll 的状态形状与不变量，以及 App::frame 固定的阶段顺序（输入→Job poll→视图重建→绘制→回放/截图）与在回收站标签页中把 Action 改道到 bin_* 的机制。
tags: [state-model, frame-loop, invariants, egui, trash-tab, hooks]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T11:47:01.256Z
sources:
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-13020b27e7aa3323fe471818
    resource: repo://src/folder.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-e8698a3bb1dbaebd2f6ceb1d
    resource: repo://src/scroll.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# App 状态模型与单帧循环

CrabHop 的窗口不是「由一个后端模型渲染出来的视图」，而是反过来：`App` 自己就是唯一的状态所有者，`App::frame` 每帧按固定顺序读输入、推进后台 Job、重建列表视图、然后把整窗画一遍。理解这一页的两件事——**状态长什么样**、**一帧里谁先谁后**——就决定了任何改动该落在哪个阶段。

> 本页只讲状态与顺序。列宽计算、行高、骨架屏几何、滚动条外观等渲染/布局细节属于 [渲染与布局](rendering-and-layout.md)；键位表与和弦解析属于 [按键与键位表](../workflows/keys-and-keymap.md)；列表排序、过滤与导航语义属于 [列表与导航](../workflows/listing-and-navigation.md)。

## 状态形状

`App` 持有窗口级状态，其中真正的「目录视图」被收进 `Tab`，而「当前目录」又被收进 `stack` 的栈顶。这条链是 `App → Tab → View`，其余结构都是围绕它派生的。

```mermaid
flowchart TD
    App["App"] --> Active["active: usize（当前标签页下标）"]
    App --> Tabs["tabs: Vec of Tab"]
    App --> Global["hidden / sort / sort_seed / columns / selection / yank"]
    App --> Jobs["Job 句柄：trash_job / paste_job / pack / undo_job / device_job / cmdline / fuzzy …"]
    App --> Frame["frame 级瞬态：body / hover / idrag_target / replay_at / shot_wait"]
    Tabs --> Tab["Tab"]
    Tab --> Stack["stack: Vec of View，末尾即当前目录"]
    Tab --> Trail["history: Trail"]
    Tab --> View["view: Vec of usize（entries 的行序）"]
    Tab --> Key["view_of: Option of ViewKey"]
    Tab --> ScrollT["scroll: Scroll"]
    Tab --> Parent["parent: ParentView"]
    Tab --> Seat["seat: 待落座的文件名"]
    Tab --> Trash["trash: Option of TrashView"]
    Stack --> One["View { path, cursor }"]
```

图：App 到 View 的状态所有权链，以及每个 Tab 上并列的几个派生结构。

### View / Trail / ParentView

- `View { path, cursor }` 是栈里的一层：`path` 是该层目录，`cursor` 是**该层在 `view` 列表中的位置**（不是 `entries` 的下标）。
- `Trail { dirs, at }` 是标签页自己的历史：`push` 在游标处截断未来再追加（同目录重复到达则不动），`travel(back)` 只移动 `at` 并返回目标路径，不修改栈——由调用方把整个 `stack` 重置成单层。
- `ParentView { seat, scroll, path }` 是左列父目录的滚动与用户点选座位；`seat` 是「用户点过的那一行」，与从栈推导出的行分开保存，只在换目录时清空。
- `TrashView { items, dirs, cursor, loading, scroll }` 挂在 `Tab` 上而非 `App` 上：回收站是**一个标签页**，因此它的滚动位置和光标随标签页一起被切换与关闭。

### 表的派生与 view_of 缓存键

`Tab::view` 是 `entries` 的下标序列（目录在前、按当前排序、隐藏项与过滤与符号链接筛选都已应用）。它不由 `draw` 每帧重算，而是由 `App::refresh_view` 按一个键决定是否重建：

```rust
type ViewKey = (usize, PathBuf, bool, (SortBy, bool), Option<String>, bool);
//              快照指针  路径   hidden      sort        filter        symlinks
```

缓存键由 **(snapshot 的 `Arc` 指针, path, hidden, sort, filter, symlinks)** 组成。两个后果要记住：

1. `FolderCache` 一有新内容就写入**新的** `Arc<Snapshot>`，指针变了 → 键变 → 视图重建。所以「文件被别的程序创建」这类变化不需要任何显式的失效调用。
2. 任何影响行序或行集的新开关**必须进这个键**，否则改了开关但视图不重建。`F5` 走的是另一条路：`self.cache.forget(path)` 直接把条目从缓存删掉，下次 `get` 变成 loading 快照。

`refresh_view` 重建时还会做两件附带的「把人留住」的事：同目录下用 `cursor_name` 把光标重新定位到同名文件；若存在 `seat`（刚从子目录退回来）则按文件名落座并 `scroll.follow`。

## 不变量

| 不变量 | 由谁保证 | 违反时的表现 |
| --- | --- | --- |
| `tabs` 至少一个，`active` 指向它 | 初始化 `tabs: vec![Tab::at(start)]`；`tab_close` 在只剩一个标签时改为发送 `ViewportCommand::Close`，而不是删掉 | 越界 panic（`self.tabs[self.active]`） |
| 标签页数量上限 10 | `TAB_LIMIT`：`tab_create` 与 `trash_view_open` 超限时只推一条提示 | 静默无动作 |
| `stack` 永不为空 | `Tab::at` 起手一层；`leave`/`travel`/`go`/`try_reveal` 只会 push、pop（pop 前先判长度）或整体替换为单层；`Tab::path()` 与 `App::cursor()` 直接 `expect("the stack is never empty")` 取栈顶 | 取栈顶处 panic |
| `cursor` 被夹在 `view.len()` 内 | `clamp()`：`cursor.min(len.saturating_sub(1))` 后立即 `scroll.follow`；每个可能改变行集的 Action（`Hidden`、`Sort`、`filter_apply`、`toggle_symlinks`）都显式 `refresh_view()` + `clamp()`；`Up`/`Down`/`Bottom`/`page` 各自夹边界 | 光标落在不存在的行上，选中为空、滚动越界 |
| 光标始终可见 | `Scroll::follow(cursor)`：光标在视口外时用 `jump` 把 `offset` 与 `target` 一起搬到能容下它的页边（不是平滑滚动，也不会把它顶到最上/最下） | 键盘移动后看不见高亮行 |
| 滚动范围是 `[0, len - rows]` | `Scroll::clamp()` 同时夹 `target` 与 `offset` | 末页之后出现空白 |
| `view_of` 与 `view` 一致 | 两者只在 `refresh_view` 里成对写入 | 视图陈旧或重复重建 |

`Scroll` 采用「目标 + 缓动」双值模型：`wheel` 只改 `target`，`jump` 同时改两者并清掉惯性，`step(dt)` 用指数逼近 `target`（`approach`，时间常数 `TAU = 0.090`）并返回「是否需要继续重绘」，`moving` 在差值小于 0.001 时归零。`App::frame` 用 `step` 的返回值决定是否 `request_repaint`，这是空闲时不刷新的关键。

## 一帧的固定顺序

`App::frame`（`src/app.rs`）的阶段顺序是硬编码的，不是按需组合的。整个程序唯一进入它的方式是 `impl eframe::App for App::ui`，它先懒挂载 Wayland 拖出通道，然后调用 `frame`；无头 harness 则直接把 `App::frame` 交给 `egui::Context::run_ui`，所以同一套顺序在测试里被逐帧重放。

```mermaid
sequenceDiagram
    participant UI as egui Ui
    participant App
    participant Keys as Keys 与 Sequence
    participant Jobs as 后台 Job 通道
    participant Cache as FolderCache
    participant Draw as draw 族
    participant Seed as 回放与截图

    UI->>App: frame(ui)
    App->>App: 由 area 扣除标签栏与状态栏得到 body 并存入 self.body
    App->>App: which_expire（和弦提示 10s 超时）
    App->>Keys: keys(ctx) 解析事件
    Keys-->>App: act(Action) 改状态，且可能就地新建 Job
    App->>Jobs: shell_poll / open_poll / trash_poll / paste_poll / undo_poll
    App->>Jobs: device_poll / pack_poll / dnd_poll / idrag_poll
    App->>App: theme_poll / fuzzy_tick / preview.poll
    App->>App: 路径变化时记 frecency
    App->>App: wheel 路由 + 记录 hover 坐标
    App->>App: scroll.step(dt)：列表或回收站，再是父列
    App->>Cache: refresh_view 读 Snapshot，按 view_of 键决定重建
    App->>Cache: watch(当前目录) 与 watch(父目录)
    App->>Draw: draw(ui, area, body)
    Draw-->>App: 写回 scroll.rows，改 cursor、菜单、拖拽目标、命中矩形
    App->>App: 首帧列表标记 / 骨架屏定时重绘
    App->>App: try_reveal 消费待揭示路径
    App->>Seed: replay 注入 CRABHOP_KEYS 的下一步
    App->>Seed: shots 在 shot_wait 归零后请求截图
    App->>App: metrics::frame 与 frame_edge
```

图：`App::frame` 一次调用的阶段顺序；`draw` 之后的所有步骤都发生在同一帧的绘制之后。

### 为什么 poll 必须早于 draw

绘制阶段不是只读的，它**直接消费 poll 刚写下的状态**，因此任意一个 poll 挪到 `draw` 之后都会造成一帧的滞后或读到半成品：

- `trash_poll` 是唯一把 `TrashView.items` / `dirs` / `loading` 填上来的地方，而 `draw_trash_list` 直接遍历这些字段。晚一帧就多一帧骨架屏。
- `preview.poll` 接收解码线程的答案并登记纹理；`draw` 里的 `self.preview.draw(...)` 画的是已被接受的那份。
- `fuzzy_tick` 合并搜索结果并重算命中；`draw_fuzzy` 画 `hits`。
- `dnd_poll` / `idrag_poll` 决定拖入/拖内的结果并把 `idrag_target` 写出来，而 `frame` 紧接着在 `idrag_poll` 之后**立刻把 `idrag_target` 清空**——它是一份「本帧绘制期间重新计算」的瞬态，`draw` 在画父列与行时重新填充。
- `keys` 早于所有 poll 的结果是：一个键在同帧启动的 Job（例如 `d` 建出的 `TrashJob::Delete`、`p` 建出的 `paste::Job`）可以在**同一帧**被其后相邻的 poll 推进一次，不必等下一帧。

### 为什么 refresh_view 在 poll 之后、draw 之前

`refresh_view` 只读 `FolderCache` 里的快照并（可能）重建 `view`，不推进任何 Job；放在 poll 之后是为了让 poll 期间产生的快照替换（`cache.forget`、watcher 重读）在同帧生效，放在 `draw` 之前是因为 `draw` 要用 `view` 决定画哪些行。紧随其后的 `cache.watch(...)` 才是把「当前目录 + 父目录」登记进 `notify` 监听——`watch` 只登记一次，重复调用是空操作。

### draw 会改状态，且用的是上一帧的行数

`draw` 里的列布局是每帧唯一知道「能画几行」的地方：它把 `(list.height() / ROW_HEIGHT)` 写回 `self.tab_mut().scroll.rows`（父列与回收站各自同理）。而 `scroll.step(dt)` 在这一帧更早的位置执行，所以它用的是**上一帧**的 `rows`；窗口刚刚改变大小时，滚动范围会晚一帧才收紧。阅读或改动滚动相关逻辑时，这是最容易被忽略的一处顺序耦合。

`draw` 还负责：写回鼠标命中矩形（`plus_hit`、`tab_close_hits`、`status_*`）、点击行引发 `set_cursor`、右键/双击引发菜单与进入、拖内拖到文件夹行的 `idrag_spring` 计时与弹簧进入（悬停 1 秒即 `go`）。因此「在哪加钩子」的判断标准不是「读起来像不像 UI」，而是「这个状态是否必须在本帧绘制前就位」。

### 帧尾：首帧度量、回放与截图

- `snapshot.loading` 且启动未满 `SKELETON_AFTER`（120ms）时，会 `request_repaint_after` 精确到骨架屏该消失的时刻；`first` 标记只置一次，并顺带安排 `shot_wait`。
- `try_reveal` 消费 `reveal` 路径：等目标目录快照不 loading，把 `stack` 重置为单层并让光标落在该文件上。
- `replay`：`CRABHOP_KEYS` 被拆成 `;` 分隔的步骤，每帧最多推进一步，且步与步之间至少隔 350ms（没到点就 `request_repaint_after`）。步骤支持 `key` / `paste` / `ime` / `type` / `click` / `scroll` / `wheel` / `zoom` / `hover` / `menu` / `reveal` / `drag` / `shot`，其中输入类步骤是合成 `egui::Event` 后直接调用 `handle`，而不是走 `keys`。因为它发生在 `draw` 之后，注入的输入要到**下一帧**的绘制才可见。
- `shots`：`shot_wait` 是一个以帧计的倒计时，归零后发一次 `request_screenshot`，写出 `{prefix}-{n}.png`。倒计时机制让回放可以「多等几帧再拍」。

## in_bin：回收站标签页如何改道 Action

回收站不是模式、不是覆盖层，而是 `Tab.trash: Option<TrashView>`。`in_bin()` 的实现只有一句 `self.tab().trash.is_some()`；一旦它为真，若干处代码从「目录列表语义」切换到「回收站语义」：

```mermaid
flowchart TD
    Key["按键 / 滚轮 / 点击"] --> Act["App::act(Action)"]
    Act --> Bin{"in_bin()?"}
    Bin -->|是| BinAct["bin_move / bin_seat / bin_page / trash_restore_standing / trash_purge_standing"]
    Bin -->|否| DirAct["set_cursor / leave / open / toggle …"]
    BinAct --> BinSeat["bin_seat：cursor 夹到 items.len()-1，scroll.follow，重取预览"]
    DirAct --> DirState["改 stack 顶层的 cursor、selection、preview"]
```

图：`act()` 中按 `in_bin()` 分发的分支，以及两条路径结束时的状态写入点。

具体改道的项：

- `Action::Up` / `Down` / `Top` / `Bottom` / `Page` 转到 `bin_move` / `bin_seat` / `bin_page`，它们改写 `TrashView.cursor` 并 `scroll.follow`，与目录列表的 `set_cursor` 完全分开（`bin_seat` 还会刷新预览列的 `look_at_trash`）。
- `Action::Rename(_)` 改义为**恢复**（`trash_restore_standing`；原位置有同名文件时改为弹确认框询问新名字），`Action::Remove(_)` 改义为**永久删除该项**（`trash_purge_standing`）。这与键位表里 `r` 的说明「重命名（回收站中为恢复）」一致。
- `Action::Enter` 在回收站里被**吞掉**（无动作），避免落到 `open()` 去打开一个不存在的路径。
- 裸 `C`（无 ctrl/alt）在 `handle` 里被单独拦截为「清空回收站」的确认，仅在 `in_bin()` 时生效。
- 滚动与滚轮：`frame` 里的 `scroll.step`、`wheel_route` 的 `WheelOwner::List` 分支、`draw` 的列表段都先判 `in_bin()`，分别改用 `bin_mut().scroll` 与 `draw_trash_list`。
- 几何：`body` 的下边界在回收站里额外扣掉 `TRASH_HINT`（24px），给底部那条回收站提示条让位。
- 离开：`arrived()` 第一件事就是 `tab_mut().trash = None`，所以任何进入目录的操作（`open` / `leave` / `go` / `travel` / `try_reveal`）都会把该标签页变回普通目录标签页，而标签页本身保留。`trash_poll` 的 `List` 分支会一次性刷新**所有**标签页里的 `TrashView`，不只是当前的。

新增一个 Action 时，如果它在回收站里有不同含义，正确做法是在 `act()` 顶部的守卫块里加一条 `if self.in_bin()` 分支（现有代码就是这么排的：先列所有 `in_bin` 守卫，再是普通分派），而不是在各个被调用的函数内部去判模式。

## 有界性与生命周期

- `UNDO_DEPTH = 10`：`undo: VecDeque<Undo>` 只保留 10 步。
- `WHICH_TIMEOUT = 10s`：和弦前缀悬挂超过 10 秒，`which_expire` 清掉 `sequence` 并补齐一次重绘；未超时时 `request_repaint_after` 精确到到期时刻。
- 慢 Job 的轮询节奏是各自声明的：`shell_poll` 与 `pack_poll`（80ms）、`paste_poll` / `undo_poll` / `trash_poll`（60ms）、`idrag_poll`（100ms）、`dnd_poll` 在拖拽中每帧（16ms）。空闲时没人会 `request_repaint`，所以整窗停摆是常态而非异常。
- `frecency` 只在 `self.tab().path()` 与 `visited` 不同时记录并立即落盘。

## 扩展点：改动该落在哪

| 想做的事 | 落点 |
| --- | --- |
| 新的后台作业 | `App` 加一个 `Option<Job>` 字段；在 `frame` 的 poll 段插入 `*_poll`（必须早于 `draw`）；poll 里用 `request_repaint_after` 自报节奏 |
| 新的行集/排序开关 | 状态加到 `Tab` 或 `App`，并**同时加进 `ViewKey`**，然后 `refresh_view()` + `clamp()` |
| 新的键位动作 | [`keys.rs`](../../src/keys.rs) 的 `Action` + `action_of`；再在 `act()` 里分派，必要时在顶部 `in_bin` 守卫块里另给一个回收站语义 |
| 新的前置校验/输入拦截 | `handle` 的文本模式短链（`bulk` → `item_rename` → `cmdline` → `openwith` → `confirm` → `menu` → `fuzzy` → `prompt` → `filter` → `find` → `link_pick` → `help` → `spot`），第一个命中即 return |
| 每帧都要推进的东西 | `frame` 的 poll 段末尾（`fuzzy_tick` / `preview.poll` 旁边），不要塞进 `draw` |
| 想做无头验证 | 用 `App::rehearse(steps)` 灌入步骤，或设 `CRABHOP_KEYS`；harness 每 `shoot()` 一次就是一次的 `App::frame` 调用 |

## 相关页面

- [系统全景与模块分工](overview.md)：`main.rs` 的三条分支与各模块职责边界。
- [渲染与布局](rendering-and-layout.md)：`body`、`shares`、`chrome::columns` 的几何细节。
- [按键与键位表](../workflows/keys-and-keymap.md)：`Action` 如何从 toml 表解析出来，`Sequence` 如何消歧。
- [列表与导航](../workflows/listing-and-navigation.md)：排序、过滤、进入/返回与光标语义。
- [文件操作与撤回](../workflows/file-operations.md)：本页 poll 段里那些 `*_poll` 的另一端——撤回栈与 Job 收尾。
- [浮层与反馈](../workflows/overlays-and-feedback.md)：`draw` 写回的命中矩形要下一帧才能被点击，是「命中矩形来自上一帧」这条的另一侧。
