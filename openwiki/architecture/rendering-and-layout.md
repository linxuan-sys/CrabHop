---
type: architecture
title: 自绘管线：分栏、行、令牌与预览排版
description: CrabHop 整帧绘制的分层顺序与几何来源：chrome.rs 的三列计算与拖拽限位、tokens.rs 的颜色/字号令牌、list.rs 的图标与事实列、preview/rows.rs 的文档行模型、scroll.rs 的缓动，以及这些纯函数如何被 App::draw 组合成一帧。
tags: [rendering, layout, egui, geometry, tokens, icons, scroll, pure-functions, tests]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T11:47:01.256Z
sources:
  - id: openwiki-source-5b4967b75f2474d3c3397d68
    resource: repo://keymap-default.toml
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-9cef49afbeae21ac00c1e00c
    resource: repo://src/chrome.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-cca0ae4255aa45e5f6e36013
    resource: repo://src/icons.rs
  - id: openwiki-source-ea9b5576d4b95322ed45963c
    resource: repo://src/icons/standard.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-ca2615bd557dcd882cc4c601
    resource: repo://src/list.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-81743e82c105c5f0c5a19842
    resource: repo://src/preview/rows.rs
  - id: openwiki-source-e8698a3bb1dbaebd2f6ceb1d
    resource: repo://src/scroll.rs
  - id: openwiki-source-157c155176b5306e18725f4f
    resource: repo://src/tokens.rs
  - id: openwiki-source-e340f5befd070175facbebd1
    resource: repo://tools/gen-standard-icons.py
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 自绘管线：分栏、行、令牌与预览排版

CrabHop 没有「视图树」：`App::draw` 拿一个 `egui::Painter`，按硬编码顺序把矩形、行和文字一块块刷上去。这一页讲的是**几何从哪来**、**谁盖在谁上面**、**哪些计算被刻意抽成纯函数**。单帧的阶段顺序（输入 → poll → 视图重建 → draw）在 [App 状态模型与单帧循环](app-state-and-frame.md) 里；预览内容怎么解码、怎么缓存属于 [预览管线](../workflows/preview-pipeline.md)；`theme.toml` 的字段与热重载操作属于 [配置与主题](../operations/configuration-and-theme.md)。

一句话概括分工：`chrome.rs` 管**窗口级几何**（三列、分隔条、滚动条、骨架屏、权限串），`tokens.rs` 管**数值与颜色常量**，`list.rs` 管**一行列表**的画法与文字裁剪，`preview/rows.rs` 管**一片文档**的行模型与绘制，`scroll.rs` 管**偏移量的时间行为**，`app.rs` 的各个 `draw_*` 把它们拼成整帧。

## 绘制分层

`App::draw`（`src/app.rs`）从 `ui.max_rect()` 得到 `area`，再扣掉标签栏与状态栏得到 `body`。之后每一次调用都只往同一个 painter 上追加图元——egui 用的是画家算法，**后画的盖掉先画的**，所以调用顺序就是图层顺序。

```mermaid
flowchart TD
    Tab["tab_bar：高 36，芯片 + 加号 + 角标按钮"]
    Cols["draw_columns：parent / current / preview + 分隔条"]
    Rail["draw_rail：右侧 36 宽竖栏"]
    Spot["draw_spot：Order::Foreground 的 Area，锚在 preview 上"]
    Menu["draw_menu：右键 / 打开方式面板"]
    Status["status_bar：高 28 通栏"]
    Bars["draw_trash_hint / draw_output / draw_cmdline / draw_filter / draw_find"]
    Modals["help / openwith / fuzzy / prompt / link_pick / confirm / bulk"]
    Toast["draw_toasts"]
    Which["draw_which：和弦提示"]
    Drag["idrag 图标：最后绘制"]

    Tab --> Cols --> Rail --> Spot --> Menu --> Status --> Bars --> Modals --> Toast --> Which --> Drag
```

图：`App::draw` 的固定调用顺序，也就是整窗的自下而上图层序；箭头方向即「后画、盖在上面」。

这个顺序不是装饰性的，它有三个可观察后果。

1. **rail 压在预览列右缘之上。** rail 的矩形是 `[area.max.x - RAIL_WIDTH, area.max.x]`，而预览列一直铺到 `area.max.x`；因为 rail 后画，索引/帮助侧栏才能「骑」在预览上而不挤压三列。headless 测试在统计预览列像素时会刻意把 `RAIL_WIDTH` 那一窄条排除掉，正是承认这条覆盖关系。
2. **分隔条的命中区压过行。** 三列的行级 `ui.interact` 在 `draw_columns` 里先注册，`columns.seps` 的拖拽区（宽 `SEP_ZONE = 7`，以分界线为中心）在函数末尾才注册，于是分界线附近 7pt 的点按属于拖拽而不是点行。间隔区一旦被行抢走，窄列就会变得几乎无法调整。
3. **浮层与拖影必须最后画。** `draw_menu` 用 `chrome::shadow` 加三层半透明黑铺出投影；确认框、批量输入框先铺一层 `from_black_alpha(150)` 遮罩再画面板；toast 与和弦提示在其后；in-window 拖拽的 48×48 缩略图是整帧最后一笔，只跟指针走。任何一步提前都会让浮层被后面的通栏或提示盖掉。

`draw_spot` 是这条链上唯一的例外：它不往主 painter 上追加图元，而是开一个 `egui::Area::new(...).order(egui::Order::Foreground)` 的独立图层。也就是说信息面板的**层序由 `Order` 决定，而不是由 `draw` 里的调用位置决定**——它总会浮在主 painter 画出的三列、菜单与状态栏之上。反过来说，其余所有浮层（菜单、确认框、批量输入、toast、和弦提示、拖影）都在同一个 painter 上，只能靠调用顺序决定谁盖谁，改动时不能随意换行。

回收站标签页里 `body` 会再矮一截：`area.max.y - STATUS_HEIGHT - TRASH_HINT`（`TRASH_HINT = 24`），腾出的那条 `draw_trash_hint` 通栏画「回收站 · R 恢复 · D 永久删除 · C 清空」。三列几何因此随「当前是不是回收站」变化——`App` 每帧把算好的 `body` 存进 `self.body`，鼠标路由、滚轮归属与测试都读这一份。

## 三列几何

`chrome::columns(body, shares)` 是全部列布局的唯一来源，签名是纯函数：给一个 `Rect` 和三份比例，返回 `parent: Option<Rect>`、`current: Rect`、`preview: Option<Rect>` 与 `seps: Vec<(f32, usize, usize)>`。

```mermaid
flowchart LR
    W["body.width()"] --> P{"≥ HIDE_PARENT 760?"}
    P -->|"是"| Three["三列：parent + current + preview"]
    P -->|"否"| T{"≥ HIDE_PREVIEW 560?"}
    T -->|"是"| Two["两列：current + preview，比例在可见集合上重新归一"]
    T -->|"否"| One["只剩 current，铺满 body"]
```

图：窗口变窄时的降级阶梯——先丢父列，再丢预览列，中间列永不消失。

要点与不变量：

- **比例是相对的，不是像素。** `shares` 只对**可见**的列求和，宽度 = `share / sum * body.width()`。因此隐藏一列不会让剩下的列按旧像素留白，而是自动把空间分掉。出厂比例 `SHARES = [1.0, 4.0, 3.0]`（`src/config.rs`），1280 宽时是 160 / 640 / 480；只有 `current` 时它独占全部。
- **`seps` 与可见边界一一对应。** 每个元素是 `(x, left, right)`，只登记真实存在的边界；三列时 2 条，两列时 1 条，单列时 0 条。拖拽回调直接用这对下标去调 `resized`，不需要再判断「这个分隔条左边是谁」。
- **比例不超过零时保底。** `sum <= 0.0` 时返回「只有 current 铺满 body」且无分隔条，避免除零产生 NaN 矩形。配置层还有一道：`config.rs` 里存三份比例的 `Columns::shares()` 遇到任一非有限值或 ≤0 就整体退回 `SHARES`（注意它与 `keys::Columns` 同名但毫不相干——后者是事实列的开关）。
- **越界的 `shares` 无害。** 因为归一化，`[2,8,6]` 与 `[1,4,3]` 是同一份布局；只有比值有意义。

### 拖拽改比例与限位

`chrome::resized(shares, left, right, delta, body, visible)` 把像素位移翻译回比例，并对**被拖动的两条边各自所属的那一列**设下限：

- 中间列（下标 1）的下限是 `MIN_CURRENT = 240`；
- 父列与预览列的下限是 `MIN_COLUMN = 120`。

允许的位移区间是 `[floor(left) - left_px, right_px - floor(right)]`；如果这个区间反了（窗口太窄，两条下限加起来已经放不下），位移被强制取 0 并原样返回 `shares`——**宁可不响应，也不画出违反下限的列**。这是一条被单测钉住的语义：`body` 宽 240 时，`delta = 0` 与 `delta = ±500` 的结果完全相同。

调用侧（`App::draw_columns`）：

| 交互 | 行为 |
| --- | --- |
| 拖拽分隔条 | 每帧用 `response.drag_delta().x` 调 `resized`，只改 `self.shares`，不落盘 |
| 松开 | `save_columns()` 把三个数写进 `config.toml` 的 `[columns]`，写失败只 `eprintln!` |
| 双击分隔条 | 复位到 `SHARES` 并立刻落盘 |
| 悬停 / 拖动 | 光标变 `ResizeHorizontal`，分界线从 1pt `border` 变 2pt 半透明 `accent` |

`body` 宽高与 `visible = [parent.is_some(), true, preview.is_some()]` 都从同一份 `columns()` 结果推出，所以拖拽期间列不会因为「上一次计算的可见性」而抖动。headless 回放也走同一条路：`drag L R px` 这一步就是用当前 `body` 和当前可见集合调 `chrome::resized` 再 `save_columns`，所以像素测试和真实拖拽共享同一实现。

## 常量与阈值

所有长度都是**逻辑像素**（egui 的 `f32` 点），最终乘 `pixels_per_point` 变物理像素——预览列算离屏纹理目标尺寸时就是这么做的（`content.width() * ppp`）。因此在高 DPI 屏上这些数值不变，变的是每点多少像素。

| 常量 | 值 | 单位 | 位置 | 作用 |
| --- | --- | --- | --- | --- |
| `TAB_HEIGHT` | 36 | 逻辑像素 | `chrome.rs` | 标签栏高度，`body` 的上边界 |
| `STATUS_HEIGHT` | 28 | 逻辑像素 | `chrome.rs` | 状态栏高度，`body` 的下边界 |
| `RAIL_WIDTH` | 36 | 逻辑像素 | `chrome.rs` | 右侧竖栏宽度，压在预览列上 |
| `TRASH_HINT` | 24 | 逻辑像素 | `app.rs` | 回收站标签页额外占用的提示条 |
| `HIDE_PARENT` | 760 | 逻辑像素 | `chrome.rs` | `body.width()` 低于它就隐藏父列 |
| `HIDE_PREVIEW` | 560 | 逻辑像素 | `chrome.rs` | 低于它就再隐藏预览列 |
| `MIN_COLUMN` | 120 | 逻辑像素 | `chrome.rs` | 父列 / 预览列的拖拽下限 |
| `MIN_CURRENT` | 240 | 逻辑像素 | `chrome.rs` | 中间列的拖拽下限 |
| `SEP_ZONE` | 7 | 逻辑像素 | `chrome.rs` | 分界线的命中带宽度（居中） |
| `SCROLL_W` | 6 | 逻辑像素 | `chrome.rs` | 滚动条滑块宽度 |
| `SCROLL_MIN` | 24 | 逻辑像素 | `chrome.rs` | 滑块最小高度（保证抓得住） |
| `SCROLL_INSET` | 2 | 逻辑像素 | `chrome.rs` | 滑块与列右缘的间距 |
| `FONT_SIZE` | 16 | 字号（逻辑像素） | `tokens.rs` | 正文与 `Body`/`Monospace` 样式 |
| `LINE_HEIGHT` | 24 | 逻辑像素 | `tokens.rs` | 帮助面板、批量输入的行距 |
| `FONT_SMALL` | 13 | 字号 | `tokens.rs` | 事实列、状态栏、角标 |
| `ROW_HEIGHT` | 32 | 逻辑像素 | `tokens.rs` | 列表行高，也是滚轮「一行」的换算基准 |
| `ROW_HEIGHT_TIGHT` | 26 | 逻辑像素 | `tokens.rs` | 预留但未使用（`#[allow(dead_code)]`） |
| `ICON_BOX` | 20 | 逻辑像素 | `tokens.rs` | 行首图标的方框 |
| `SHEET_COL_MIN_W` / `SHEET_COL_MAX_W` | 48 / 320 | 逻辑像素 | `tokens.rs` | 表格表头单元格宽度的夹取区间 |
| `NAME_FLOOR` | 10 | 字符单元 | `list.rs` | 事实列最多压缩到留 10 格给文件名 |
| `advance(size)` | `size * 0.62` | 逻辑像素/格 | `preview/rows.rs` | 等宽字体单格宽度，全项目统一的文字度量 |
| `GUTTER_PAD` | 6 | 逻辑像素 | `preview/rows.rs` | 代码行号槽两侧的留白 |

`advance = size × 0.62` 是这份代码里最重要的一个近似（`preview/rows.rs::advance`）：它意味着**排版预算不依赖真实文字布局**——裁剪格数、图标偏移、行号槽宽度、Markdown 表格列宽、标签芯片与菜单最小宽度都用这个乘法算，而不是 `layout_no_wrap` 的返回值。真实布局只在少数地方出现：`App::draw` 开头就用 `layout_no_wrap("0", FontSize::Body)` 实测一格宽度，之后把这份实测值下传给标签栏与列表；状态栏右组、toast 宽度、搜索框也用量测值。两套度量并存是刻意的——需要与真实字形严格对齐的地方用实测，需要「先算格子再决定画什么」的地方用 0.62。

## 令牌：颜色与字号

`tokens.rs` 的 `Tokens` 是一个 25 槽的 `Copy` 结构体，出厂值是 `Tokens::MOCHA`（Catppuccin Mocha 的取色）。它是**进程级单例**：`static THEME: Mutex<Option<Tokens>>`，`Tokens::theme()` 首次读 `~/.config/crabhop/theme.toml`，之后命缓存；`Tokens::reload()` 覆盖它并返回加载提示。

层叠规则都写在 `parse` 里，且是「逐字段尽力」而非全有全无：

- 配置文件里没有的槽保持 `MOCHA` 的值——局部主题文件是合法的。
- 颜色名有别名：`base`/`middle`/`current` 指向 `base`，`mantle`/`left`/`parent` 指向 `mantle`，`crust`/`right`/`preview` 指向 `crust`。这让「按列取背景色」的写法读起来像 yazi 的 `left/middle/right`。
- 不认识的颜色名、非字符串的值、不是 `#rrggbb` 的字符串，都只**记一条 note 并跳过**，其余字段照常生效；但 TOML 本身坏掉时一条都不应用，保留出厂配色。
- `install_with` 装字体与 `Visuals`：MapleMono（regular 与 bold 两个 face，bold 走 `FontFamily::Name("maple-bold")`），Monospace 家族前置；`[font] path` 指向的用户字体再**插到 maple 之前**——用户字体说了算，而 maple 仍在后面兜图标字形。`ROW_HEIGHT`/`FONT_SIZE` 只通过 `TextStyle::Body`/`Monospace` 与常量进入布局，没有运行时可调的缩放因子。

热重载不是每帧读盘：`App::new` 起一个 `notify` watcher 监听配置**目录**（编辑器保存常换 inode，盯文件会丢），只对 `theme.toml` 的事件去抖 200ms 后往通道发一个信号；`theme_poll` 每帧 `try_recv`，命中就 `Tokens::reload()`、重装字体、推一条「主题已重载」toast。三列比例**不**走这条路——它来自 `Config::load()`，只在启动时读。

## 一行列表：图标、名称与事实列

中间列与父列的行都由 `App::rows` 画，几何是「整数行 + 小数偏移」：

```
rows_visible = floor(column.height() / ROW_HEIGHT).max(1)
first        = floor(offset)
fraction     = offset - first
第 i 行 top  = column.min.y + (i - fraction) * ROW_HEIGHT
```

循环跑 `rows_visible + 1` 行（多一行给滑动过程中的半行），并跳过完全在列外的行。`first`/`fraction` 的拆分意味着滚动是像素级平滑而不是逐行跳，但**行的身份**始终是整数下标 `first + i`。

每一行的绘制次序固定：选中底色 `sel_bg` → 光标底色 `cursor_bg` 加左侧 2pt `accent` 竖条（父列传 `quiet = true`，不画竖条并把颜色乘 0.7）→ 悬停半透明底色 → 图标（`CENTER_CENTER` 于 `ICON_BOX` 方框）→ 事实列（右对齐到 `column.max.x - advance`）→ 名称（`clipped` 后左对齐）。名称预算先把图标、三个字符的边距与事实列宽度扣掉，再换成格数。

### 图标查找顺序

`icons::lookup` 是三层表加一层条件兜底，顺序不可交换：

```mermaid
flowchart TD
    Q["name + dir + exec + link + orphan"] --> IsDir{"dir?"}
    IsDir -->|"是"| D1["standard::DIRS → table::DIRS，按名比较且忽略大小写"]
    IsDir -->|"否"| F1["standard::FILES → table::FILES，按名比较且忽略大小写"]
    F1 -->|"未命中"| E1["扩展名转小写后查 standard::EXTS → table::EXTS"]
    D1 -->|"未命中"| C1["standard::cond"]
    E1 -->|"未命中"| C1
    C1 -->|"命中"| Hit["glyph + 颜色"]
    C1 -->|"未命中"| Miss["lookup 返回 None"]
    Miss --> L2["list::icon_for 的扩展名分桶兜底"]
    L2 --> Hit
```

图：`icons::lookup` 的三层查找与 `list::icon_for` 的最末一级兜底。

- **standard 表在前**：这是从用户自己的 `~/.config/yazi/theme.toml` 的 `[icon]` 段生成的「本机标准层」，优先级高于内置预设。
- **yazi 衍生表在后**：`src/icons/table.rs` 是 yazi 预设的移植（见 `NOTICE`），负责长尾（`.gitignore`、`Cargo.lock`、各种语言扩展名等），两张表合计 ≥700 条规则，全部是单字符 PUA 字形，有单测守住。
- **`cond` 兜底**：`if` 的顺序就是优先级——隐藏目录 → 目录 → 孤儿链接（目标不存在）→ 有效链接 → 可执行文件 → 隐藏文件。所以可执行的面压过隐藏的面，而任何被 exts 表认领的扩展名（如 `.notes.txt`）都跑在隐藏判据**之前**，仍用自己的颜色。这些 `if` 由生成器从 yazi 的 cond 表达式翻译而来，手改同样会被覆盖。
- **`list::icon_for` 再兜一层**：`lookup` 返回 `None` 时，目录给蓝色文件夹，文件按扩展名分桶（图片/音视频/压缩包/文档/可执行）取 `Tokens` 里的颜色与通用字形，最后落到 `subtext`。

`src/icons/standard.rs` 是**生成产物**，文件头就写着「regenerate with tools/gen-standard-icons.py, do not hand-edit」。生成器读 `theme.toml` 的 `[icon]`，把 `prepend_dirs` + `dirs` + `append_dirs`（files/exts 同理）拼成一张有序表，并把 yazi 的 cond 表达式（`dir & hidden`、`!dir & exec` 这类）翻译成 `cond()` 里的 `if` 序列——未知标识符直接 `SystemExit`，所以表达式拼错会在生成时暴露而不是运行时静默。要改图标：改 `theme.toml` 再跑脚本，不要动 `.rs`。

同一类「图标是生成物」的证据还有桌面图标本身：`examples/make-icons.rs` 只依赖项目自己的 `image` crate，把 `assets/icons/crabhop.png` 按半径 `0.2 × 边长` 圆角化（一像素羽化），再以 Lanczos3 缩到 512/256/128 写进 `assets/icons/hicolor/<size>/apps/crabhop.png`；产物入库，`cargo run --release --example make-icons` 只是「怎么做的、源图变了怎么再做一次」。两处都遵循同一条规矩：改输入（`theme.toml` / 源 PNG）再跑生成器，产物不手改。

### 文字裁剪与事实列

`cell_width(c)` 把 CJK、假名、韩文、全角标点与 emoji 记 2 格，其余 1 格；`clipped(name, cells)` 沿 `char_indices` 累加，**越过预算就停在字符边界**——绝不半个字形。所有「放不下就截断」的地方（文件名、标签芯片、菜单项、帮助标题、toast）都调它。

事实列是一个**阶梯**，不是开关：`row_facts(show, columns, facts, width, advance)` 先把 `[大小, 时间?, 权限?, 所有者?]` 按开关拼起来，然后从尾部逐个 `pop`，直到「扣掉图标、边距与事实串宽度后，文件名还剩 `NAME_FLOOR = 10` 格」为止；一格都放不下就返回 `None`，整行只留名字。

`columns` 的形状来自 `keys::Columns { time, perms, owner }`，默认 `{Some(Mtime), false, false}`；出厂键位里 `m p` 切换权限、`m O` 切换所有者、`m b`/`m m` 切到创建/修改时间、`m n` 复位。`time` 是 `Option<TimeCol>` 而不是布尔——修改时间与创建时间互斥，`toggle` 时替换而非并存。

`PARENT_META = false` / `CURRENT_META = true` 两个常量把「事实列只属于中间列」写成代码：父列无论如何调开关都传 `false`，`row_facts` 第一句就返回 `None`。这条有专门的单测（`app.rs` 的 `facts_tests`）与像素测试（`m p` + `m O` 之后中间列墨量上升）双向守住。

`columns_text` 是同一批字段的**无条件**拼接（不降级、不判宽），只被改名输入框用：编辑时右侧仍要显示这一行的大小/时间/权限/所有者，输入框宽度据此让位。

## 预览排版：Doc / Row 行模型

预览列里凡是「一片文本」的东西——纯文本、代码、Markdown、目录清单、压缩包清单——都先被排版成 `Doc`，再由 `rows::draw` 一次性画到裁剪矩形里。

```rust
struct Doc { rows: Vec<Row>, starts: Vec<f32>, total: f32, gutter: bool, digits: usize }
```

- `starts` 是**前缀和**：每行先加自己的 `before`（段前距），记下起点，再加 `height.max(1.0)`。所以一行在文档坐标系里的位置是 `starts[i]`，`total` 就是整篇高度。
- `first_at(offset)` 用 `partition_point` 二分找第一行可见行；`draw` 从它 `saturating_sub(1)` 开始扫，遇到 `y > rect.max.y` 停。滚动是 `offset` 驱动，不做行级吸附。
- `gutter` 由「有没有任何一行带 `number`」推得，`digits` 取最大行号的位数。行号槽宽度 = `digits × advance(13.0)`，两侧各留 `GUTTER_PAD = 6`，并有单测保证左右间隙相等、单行号时槽宽 < 32。
- `Row` 是一堆可选装饰的并集：`text`/`size`/`colour`/`bold` 是底子，`bg` + `bg_round` 画色带，`bar` 画左侧 3pt 竖条（引用块、列表标记），`rule`/`rule_top` 画分隔线，`number` 画行号，`cells` + `col_w` 画表格，`lead` 画行首字形（目录/压缩包清单复用 `list::icon_for` 的图标），`right` 画右对齐小字，`image` 占位给 Markdown 图片（真实纹理由 `PreviewPane` 在 `draw` 之后按同一个 `starts` 定位贴上去）。
- `runs` 是行内的着色片段（语法高亮、搜索命中、强调文字），每段有自己的 `range`/`colour`/`size`/`bold`/`bg`；`draw` 用 `row.text.get(range)` 取原文切片，宽度仍用 `cell_width × advance(run.size)` 累加。

`rows::draw` 返回一个 `bool`：`cut_right`——有没有哪一行的文字因为宽度不够被截断。只有 `fade = true`（非代码的文本预览）时才在右缘画 4 条渐隐条，代码预览关掉渐隐以免高亮被吃掉；目录/压缩包清单传 `false`，因为它们不靠渐隐表达「还有更多」。表格行单独走 `cells` 分支：每格预算 `(col_w - 16) / advance(size)`，格间画 1pt 竖线。

## 滚动与缓动

`scroll.rs` 的 `Scroll` 是「当前位置 + 目标位置」的双值模型，四件事各司其职：

| 方法 | 语义 |
| --- | --- |
| `wheel(rows)` | 只加 `target`，不动 `offset`——给出惯性 |
| `jump(rows)` | 同时写 `offset` 与 `target`，`moving = false`——键盘跳转不等排队 |
| `step(dt)` | 用 `approach` 逼近目标；返回「这一帧是否需要重绘」 |
| `follow(cursor)` | 光标越过视口上下边时 `jump` 到刚好容下它的一页边界 |
| `clamp()` | 把 `target` 与 `offset` 一起夹进 `[0, len - rows]` |

`approach(current, target, dt) = current + (target - current) * (1 - exp(-dt / TAU))`，`TAU = 0.090`。指数形式让缓动与帧率解耦（两帧 16ms 与一帧 32ms 结果几乎相同，有单测），且单调不越过目标。`moving` 在差值 < 0.001 时归零并吸附到 `target`——这是「空闲时不刷新」的前提：`App::frame` 只在 `step` 返回真时 `request_repaint`。

滚轮换算是 `wheel_rows(unit, delta_y)`：`Line`/`Page` 直接当行数，`Point` 除以 `ROW_HEIGHT`，最后取负（内容向下滚 = 列表向上走）。滚轮归属由 `wheel_owner` 按矩形判定，**顺序即优先级**：菜单 → 标签栏 → 输出面板 → 父列 → 预览列 → 帮助 → 列表。也就是说滚动永远不会穿透到后面那一列。

滚动条本身也是纯函数：`chrome::bar(track, content, visible, offset)` 在 `content <= visible` 时返回 `None`（内容装得下就没有滑块），否则滑块高 = `track.height() * visible / content`，并夹到 `max(SCROLL_MIN, ...)` 保证可抓；`dragged_offset` 是它的逆映射（指针位置 → 偏移量）。`App::overlay_bar` 负责可见性：只有悬停、拖动或最近 `BAR_IDLE = 1200ms` 内动过才以 `animate_bool_with_time(..., 0.2)` 淡入，静止时完全不画——所以截图测试里滚动条常常「不存在」是预期行为。

骨架屏同样由 `chrome.rs` 决定：`skeleton_rows(hint, visible)` 取 `hint` 与可见行数的较小值（缺省 12 行），`skeleton_bar(row)` 用一次整数哈希把每行宽度散列到 `[0.40, 0.80]`——**同一行每帧同一个宽度**，所以骨架屏是静止的条形而不是闪烁噪点。

## 纯函数与测试落点

布局被拆成纯函数不是为了好看，而是为了在无窗口的情况下断言。分三档：

| 函数 | 文件 | 单测 | 断言的是什么 |
| --- | --- | --- | --- |
| `columns(body, shares)` | `chrome.rs` | 有 | 1280 宽三列按 1:4:3；700 宽丢父列后按 4:3 重归一；500 宽只剩中间列；`seps` 数量随可见边界变化 |
| `resized(...)` | `chrome.rs` | 有 | 拖动方向正确；把边界推到极限时两侧都不破 `MIN_COLUMN`/`MIN_CURRENT`；窄到放不下下限时原样返回 |
| `skeleton_rows` / `skeleton_bar` | `chrome.rs` | 有 | 缺省 12 行、不超过可见行数；宽度落在 0.40–0.80 且逐帧相同 |
| `bar` / `dragged_offset` | `chrome.rs` | 有 | 装得下无滑块；滑块高度按比例；`SCROLL_MIN` 下限；拖动位置到偏移量的换算 |
| `perm(mode)` | `chrome.rs` | 有 | `0o754` → `rwxr-xr--`；`None` → 九个连字符 |
| `fade_strips` / `unscrolled` / `shadow` | `chrome.rs` | 无 | 渐隐条几何、标签拖拽的坐标反算、三层投影——只经由像素测试间接覆盖 |
| `cell_width` / `clipped` | `list.rs` | 有 | 宽窄字符混排时只在字符边界截断（`"a陶b"` 给 3 格是 `"a陶"`，给 2 格是 `"a"`） |
| `row_facts` | `list.rs` | 有 | 装不下时从尾部逐项丢弃；名字保底 10 格；`show = false` 时任何列配置都返回 `None` |
| `Columns::toggle/show/reset` | `keys.rs` | 有 | 修改/创建时间互斥；`m p` 只动自己那一列；`m n` 复位 |
| `columns_text` | `list.rs` | 无 | 事实串的无条件拼接，只被改名输入框使用，无独立单测 |
| `icon_for` / `lookup` | `list.rs`、`icons.rs` | 有 | 三层表的优先级、扩展名大小写折叠、`cond` 分支、全部字形都是单字符 PUA 且 ≥700 条 |
| `Doc::new` / `first_at` / `gutter` | `preview/rows.rs` | 有 | `starts` 是含段前距的前缀和；二分定位第一可见行；行号槽左右间隙相等 |
| `advance(size)` | `preview/rows.rs` | 无（常量乘法） | 被所有预算计算复用，属于约定而非被测行为 |
| `wheel_rows` / `approach` | `scroll.rs` | 有 | 三种滚轮单位换算与取负；缓动单调、不越过、帧率无关、三帧收敛 |
| `Scroll::step/jump/follow/clamp` | `scroll.rs` | 有 | 键盘跳转清惯性；光标只在越界时滚动且只滚一页；末页起点是 `len - rows` |
| `clicked_row` / `hover_at` | `app.rs` | 有 | 第 k 个画出的行 = 视图下标 `first + k`；越界返回 `None`；指针在列外/列上方不产生悬停 |

第二档是**像素级集成测试**：`src/harness.rs` 里没有窗口，但它调用 `App::layout()`（返回 `(body, shares)`）再调 `chrome::columns` 复算同一份几何，然后对离屏截图按区域数墨量。这样断言的是「这一列应该有东西」，而不是「某函数返回某个数」——例如首帧断言三列与状态栏都非空、父列点击落到正确的座位、`/` 与 `find` 的高亮把 `accent` 像素变多、表格预览只在表头有墨、`m p`+`m O` 之后事实带墨量上升、图片预览下方一个字都不许有。这类测试直接依赖分栏函数是纯的：几何若带状态，测试就无法在帧外复算。

## 改动指引

- **要改列行为**：先看 `chrome::columns` 的阈值与归一化，再看 `App::draw_columns` 里的 `save_columns`/双击复位。新增一列意味着 `shares`、`Columns`、`visible`、`seps` 与 `wheel_owner` 全部要跟着改。
- **要改配色或字号**：颜色加槽必须同步 `Tokens` 结构体、`MOCHA` 常量、`slot()` 的匹配臂与 `packaging/theme.toml.example`（单测要求示例文件正好 25 个颜色且解析后等于出厂集合）。字号常量在 `tokens.rs` 顶部，没有运行时缩放。
- **要改图标**：改 `theme.toml` 的 `[icon]` 后跑 `tools/gen-standard-icons.py`；手写 `standard.rs` 会在下次生成时被覆盖，而 `table.rs` 是 yazi 的移植，改动要同步 `NOTICE`。
- **要改预览排版**：`Row` 加字段意味着 `rows::draw` 要处理它、`md.rs`/`code.rs`/`archive.rs` 里构造 `Row` 的地方要填默认值，别忘 `Doc::new` 的前缀和只认 `before` 与 `height`。
- **要改滚动手感**：`TAU` 是唯一的阻尼参数；`step` 的返回值决定是否重绘，擅自让它恒返回 `true` 会让空闲窗口持续刷新。

## 相关页面

- [App 状态模型与单帧循环](app-state-and-frame.md)：`body`、`shares`、`Scroll` 这些绘制输入的所有者，以及 `frame` 里 `draw` 之前发生了什么。
- [预览管线](../workflows/preview-pipeline.md)：`Doc` 由谁排版（`md.rs`/`code.rs`/`archive.rs`）、`PreviewPane` 的 `Kind` 分派与桶缓存——本页只讲到「排好的行怎么画」为止。
- [列表、目录缓存与导航语义](../workflows/listing-and-navigation.md)：行序来自哪个 `View`（`ordered()`/`matches()` 之后的下标表），以及图标与事实列读取的是 `Entry` 的哪些字段（`name`/`dir`/`mode`/`link`/`orphan`/`size`/`modified`/`created`/`uid`，经 `entry_facts` 与 `list::icon` 送进本页的绘制函数）。
- [浮层与反馈](../workflows/overlays-and-feedback.md)：菜单、帮助、info 面板与 toast 各是什么内容，以及它们的层序（同一 painter 的调用顺序 vs `spot` 的 `Order::Foreground` `Area`）与宽度来源。
- [无头 harness 与测试](../testing/headless-harness-and-tests.md)：`App::layout()` + `chrome::columns` 复算几何的那套像素断言怎么搭起来。
- [配置与主题](../operations/configuration-and-theme.md)：`theme.toml` 的字段、`[columns]` 的持久化与热重载操作。
- [构建与发布](../operations/build-and-release.md)：`examples/make-icons.rs` 在发版流程里的位置。
