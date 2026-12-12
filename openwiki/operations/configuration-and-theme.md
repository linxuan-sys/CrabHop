---
type: operations
title: 配置、主题热重载与 XDG 目录约定
description: CrabHop 的配置文件与状态文件落在哪里（XDG_CONFIG_HOME/XDG_DATA_HOME/XDG_CACHE_HOME 及 HOME 回退、测试覆盖钩子）、config.toml 的三列比例与非法值回退、theme.toml 的 [colors]/[font] 解析与错误容忍，以及 theme.toml 保存后经 notify 与 theme_poll 热重载的完整链路。
tags: [configuration, theme, xdg, hot-reload, tokens, notify, install, fallback]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-5b4967b75f2474d3c3397d68
    resource: repo://keymap-default.toml
  - id: openwiki-source-a2415a0543ea4918688d0857
    resource: repo://packaging/config.example.toml
  - id: openwiki-source-cf666774e67b8b338748d728
    resource: repo://packaging/theme.toml.example
  - id: openwiki-source-f67ccd6238b9d912c309c7c5
    resource: repo://scripts/install.sh
  - id: openwiki-source-fcf6a0518e0b7c27268e879e
    resource: repo://scripts/make-tarball.sh
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-9899bad2402a31c08258c9ac
    resource: repo://src/book.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-7f9ab943e6c13519468fa609
    resource: repo://src/frecency.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-04985c59e2895f50d06bbf98
    resource: repo://src/preview/img.rs
  - id: openwiki-source-fafea069ae3a423066804d88
    resource: repo://src/preview/thumb.rs
  - id: openwiki-source-157c155176b5306e18725f4f
    resource: repo://src/tokens.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 配置、主题热重载与 XDG 目录约定

CrabHop 的可配置面刻意做得很窄：`config.toml` 只有一段 `[columns]`（三列比例），`theme.toml` 只有 `[colors]`（25 个颜色令牌）与可选的 `[font]`，`keymap.toml` 是整张键位表。三者的读取路径、失败方式与生效时机各不相同，这一页把它们放在一起讲清楚：**路径从哪来**、**坏文件会怎样**、**保存之后窗口怎么变**。

贯穿全页的一条设计取向是「用户文件永远盖不住启动」：任何一份配置读不懂、值写坏、字段拼错，程序都只在 stderr 留一行说明，然后继续用出厂值跑下去——`src/config.rs` 的单测名把这条意图写得很直白：`a hand-edited file cannot break the window`。

## 一、三类目录：配置、状态、缓存

路径解析全部集中在 `src/config.rs`，只有四个入口：`Config::dir()` / `Config::path()`（配置）、`Config::state(name)`（状态）、`Config::cache(name)`（缓存）。每一个都先看环境变量、再回退到 `$HOME` 下的惯例位置，拿不到基准目录就返回 `None`——此时调用方既不读也不写，而不是崩掉或退到当前目录。

```mermaid
flowchart TD
    Dir["Config::dir"] --> Cfg{"CONFIG_DIR 已被测试设置?"}
    Cfg -->|"是"| Take["直接使用该路径"]
    Cfg -->|"否"| CfgEnv{"XDG_CONFIG_HOME?"}
    CfgEnv -->|"有"| CfgXdg["XDG_CONFIG_HOME/crabhop"]
    CfgEnv -->|"无"| CfgHome{"HOME?"}
    CfgHome -->|"有"| CfgDot["HOME/.config/crabhop"]
    CfgHome -->|"无"| None1["None：不读写配置"]

    State["Config::state name"] --> StEnv{"STATE_DIR 已被测试设置?"}
    StEnv -->|"是"| StTake["该路径/crabhop/name"]
    StEnv -->|"否"| StXdg{"XDG_DATA_HOME?"}
    StXdg -->|"有"| StData["XDG_DATA_HOME/crabhop/name"]
    StXdg -->|"无"| StHome["HOME/.local/share/crabhop/name"]

    Cache["Config::cache name"] --> CaEnv{"XDG_CACHE_HOME?"}
    CaEnv -->|"有"| CaXdg["XDG_CACHE_HOME/crabhop/name"]
    CaEnv -->|"无"| CaHome["HOME/.cache/crabhop/name"]
```

图：三个目录入口各自的解析顺序；只有配置与状态两路带测试覆盖钩子，缓存一路没有。

| 类别 | 函数 | 基准目录 | 里面放什么 |
| --- | --- | --- | --- |
| 配置 | `Config::dir()` / `Config::path()` | `$XDG_CONFIG_HOME/crabhop`，否则 `~/.config/crabhop` | `config.toml`、`theme.toml`、`keymap.toml`（读法见下） |
| 状态 | `Config::state(name)` | `$XDG_DATA_HOME/crabhop`，否则 `~/.local/share/crabhop` | `bookmarks.toml`、`frecency.json`、`open-history.toml`、`shell-history.toml` |
| 缓存 | `Config::cache(name)` | `$XDG_CACHE_HOME/crabhop`，否则 `~/.cache/crabhop` | `preview-text`（文本预览）、`preview-img`（图片/视频帧桶） |

另有两个相邻但不同层的落点：`Config::mimeapps()` 返回**基准目录的上一层**再加 `mimeapps.list`（即 `~/.config/mimeapps.list`），刻意与 `config.toml` 同层，因为这本账是给整个桌面共用的，不是 CrabHop 私有的；缩略图则走 `~/.cache/thumbnails/<name>`（freedesktop 缩略图目录，由 `preview/thumb.rs` 自己的 `cache_dir` 拼出），**不**在 `~/.cache/crabhop` 之下。

### `Config::state` 与 `Config::cache` 的差别

两者形状相同（都是「基准目录 + `crabhop` + 名字」），语义与运维后果不同：

1. **生命周期。** `state` 放的是用户数据：书签、访问频率、打开方式历史、命令历史。删掉等于丢数据，卸载脚本明确保留。`cache` 放的是可重建的产物：文本预览与图片桶都带内容哈希或 mtime 参与文件名，删掉整个目录只会让下一次预览慢一点。README 与 `uninstall.sh` 对这两类的态度正是这样分开写的。
2. **测试钩子。** `state` 有 `state_dir_for_tests` 写死的 `STATE_DIR`（`OnceLock`，只在测试里编译进去的入口），`dir` 有对称的 `config_dir_for_tests`；**`cache` 没有任何覆盖钩子**，代码里也不存在 `CACHE_DIR`。后果是测试里的缓存写入仍然落到真实的 `$XDG_CACHE_HOME/crabhop`。改动缓存相关代码时不能假设测试有干净沙箱，也不要顺手加一个只改一半的钩子。
3. **写入方式。** `state` 的每个写者都先 `Config::ensure(parent)` 再落盘，失败就静默返回（书签、frecency、历史、预览缓存都是这个形状）；`cache` 的写者除了 `ensure` 还会把临时文件权限压到 `0600` 再 `rename`，避免半截文件被当成有效缓存。

### 目录创建与权限

`Config::ensure(dir)` 是唯一的建目录入口：已存在直接返回，否则递归创建，并在 Unix 上把模式设为 `0700`。它同时被状态文件与预览缓存复用，所以 `~/.local/share/crabhop`、`~/.cache/crabhop/preview-img` 这类目录首次出现时的权限是统一的。

## 二、config.toml：只有三列比例

`Config` 是极小的结构：一个 `Columns { parent, current, preview }`，三层都带 `#[serde(default)]`，因此**文件里缺的字段保留出厂值**——`[columns]` 里只写 `parent = 2.0`，得到的是 `[2.0, 4.0, 3.0]`（单测 `a_partial_file_keeps_the_defaults_it_does_not_say` 钉住了这条）。

出厂值是一个常量而不是字面量散落各处：

```toml
[columns]
parent  = 1.0   # 左列（父目录）
current = 4.0   # 中列（当前目录）
preview = 3.0   # 右列（预览）
```

真正的取值走 `Columns::shares()`：把三个数收成数组后做一次校验，**任一值非有限（`NaN`/`inf`）或 ≤ 0 就整体退回 `SHARES = [1.0, 4.0, 3.0]`**。注意是「整体退回」而不是逐字段夹取——一份写坏了两个字段的文件不会得到 1:4:3 与坏值的混合布局。这一层是给手改文件兜底的；更下游的 `chrome::columns` 还会再兜一次 `sum <= 0`（见[渲染与布局](../architecture/rendering-and-layout.md)）。

读写两侧的容错不对称，值得记住：

- `Config::load()` 是 `read_to_string(...).ok()` 接 `toml::from_str(...).ok()` 再接 `unwrap_or_default()`——**文件不存在、读不动、语法坏、类型不对，全部等同于「没有配置文件」**，没有任何提示。
- `Config::save()` 先用 `toml::to_string_pretty(self)` 把整个结构序列化再整文件覆盖写。也就是说：**拖动列宽落盘会重写整个 `config.toml`，文件里的手写注释与未识别的段落不会保留**。`packaging/config.example.toml` 是带注释的示例，抄成真文件后一旦拖过分隔条，注释就没了——这是当前实现的既定行为，不是 bug 报告里的偶发。

### 什么时候落盘

| 交互 | 行为 |
| --- | --- |
| 拖拽分隔条进行中 | 每帧只改内存里的 `self.shares`，不碰磁盘 |
| 松开鼠标（`drag_stopped`） | `save_columns()`：把三个数写回 `config.columns` 再 `config.save()` |
| 双击分隔条 | 先复位到 `SHARES`，再立刻 `save_columns()` |

`save_columns()` 失败只 `eprintln!("crabhop: config not written: {e}")`，不改 UI 状态、不弹 toast——列宽是「能记住更好」的东西，不是必须成功的操作。

## 三、theme.toml：`[colors]` 与 `[font]`

主题文件不是 `serde` 反序列化出来的，而是**手写的一趟 `toml::Value` 遍历**（`Tokens::parse`）。这个选择直接决定了它的容错形态：字段可以少写、可以写错、可以拼错名字，每一处问题各自记一条 note，其余字段照常生效。

解析从 `Tokens::MOCHA` 这个常量出发（25 个字段的出厂配色），然后：

1. 整段不是合法 TOML → 记一条 `not TOML (...); the factory colours stand` 并**立刻返回出厂值**；
2. 没有 `[colors]` → 安静返回出厂值（只有字体文件是合法的）；
3. `[colors]` 不是表 → 记一条并返回；
4. 逐个键值：名字在 `slot()` 里查不到 → `no colour called "x"; ignored`；值不是字符串 → `colors.x is not a string; ignored`；不是 `#rrggbb`（必须 `#` 加 6 个十六进制位）→ `colors.x = "..." is not #rrggbb; ignored`。

因为是「逐字段覆盖常量」，**部分文件天然合法**：只写 `base` 与 `accent`，其余 23 个字段保持出厂值，notes 为空。

三个列背景有语义别名，方便按位置而不是按令牌名写：

| 写 | 落到 | 视觉位置 |
| --- | --- | --- |
| `left` / `parent` / `mantle` | `mantle` | 左列（父目录）面板底色 |
| `middle` / `current` / `base` | `base` | 中列（当前目录）与窗口底色 |
| `right` / `preview` / `crust` | `crust` | 右列（预览）与 `extreme_bg_color` |

`packaging/theme.toml.example` 里写的是 25 个令牌的完整出厂值，并且有一条单测（`the_example_is_the_whole_factory_set`）断言它就是「整个出厂集」：表长恰好 25、解析零 note、结果与 `Tokens::MOCHA` 逐字段相等。所以改任何出厂颜色都必须同时改这个示例文件，否则测试先响。

### 字体：`[font] path`

字体和颜色走两条独立的读路径：`Tokens::font_path()` 会**再读一遍 `theme.toml`**，只取 `[font] path`，并展开开头的 `~/`（用 `HOME` 拼回去）；其余路径原样使用。这带来两个可观察后果：

- `[font]` 段坏掉（不是 TOML、`path` 不是字符串、没有 `path`）不会产生任何 note，只是**静默不换字体**——`font_from` 全程 `?`，无副作用。
- 字体装不上（文件读不动）会打印一行 `crabhop: font <path>: <err>`，然后继续用内置字体。

安装时用户字体被**插到 `Monospace` 家族的最前面**，内置的 Maple（nerd 补丁版）留在它后面：这样用户字体缺字形时，图标仍能回退到 Maple 而不是变成豆腐块。`install_with` 同时重设 `Body`/`Monospace` 的 `FontId`（`FONT_SIZE = 16`）与整套 `Visuals`（面板、窗口、极端背景、选中色都从令牌取）。

`App::new` 里有一个可选的一帧延迟：设了 `CRABHOP_FONTS=late` 时跳过创建期的字体安装，改由第一帧末尾的 `if !self.dressed` 分支执行 `Tokens::install_with`——这是给「先出窗口、后打扮」留的开关，两条路径用的是同一份令牌。

## 四、保存即生效：notify → theme_poll → install_with

颜色与字体的热重载是 `App::new` 与 `App::frame` 两段代码合起来实现的：一段在后台线程里等文件事件，一段在帧循环里消费它。

```mermaid
flowchart TD
    Save["编辑器保存 theme.toml"] --> Watch["notify 监听 Config::dir，NonRecursive"]
    Watch --> Filter{"事件路径里有名为 theme.toml 的文件?"}
    Filter -->|"否"| Drop["丢弃：目录里其它文件不触发"]
    Filter -->|"是"| Deb["handler 线程 sleep 200ms 去抖"]
    Deb --> Send["mpsc send 一条空消息 + request_repaint"]
    Send --> Poll["下一帧 App::frame 调用 theme_poll"]
    Poll --> Drain["try_recv 成功后排空全部积压"]
    Drain --> Reload["Tokens::reload：重读 Config::dir 下的 theme.toml 并解析"]
    Reload --> Notes["notes 逐条 eprintln crabhop: theme"]
    Notes --> Set["self.tokens 换成新令牌"]
    Set --> Install["Tokens::install_with：字体与 Visuals 全量重设"]
    Install --> Toast["toast 主题已重载 + request_repaint"]
```

图：一次 `theme.toml` 保存从文件事件走到窗口重绘的完整链路，去抖发生在后台线程，重绘由帧循环驱动。

设计上的四处关键决定：

1. **监听目录而不是文件。** `notify::recommended_watcher` 被 `watch(&dir, RecursiveMode::NonRecursive)` 挂在配置目录上，源注释写明了理由：编辑器保存时往往「写临时文件 + rename」，直接盯文件会丢掉 inode。挂目录的代价是事件里混着 `keymap.toml`、`config.toml` 的写入，因此回调里按 `file_name() == "theme.toml"` 过滤。
2. **去抖在回调里做。** handler 拿到匹配事件后 `sleep(200ms)` 才发消息——一次保存往往产生多个事件（临时文件、rename、属性变更），200ms 的静默窗口把它们折成一次重载。监听线程随后 `park()` 在循环里，不占 CPU。
3. **消费端每帧一次、排空积压。** `theme_poll` 先 `try_recv` 判有没有消息，成功后再把队列里剩余的也 `try_recv` 干净，然后才做一次 `Tokens::reload()`。所以连续多次保存最多只重载一次，且不会出现「重载排队到下一帧」的滞后。
4. **重载是「全量重设」而不是「改几个颜色」。** `install_with` 会重新插入字体、重设 `FontDefinitions` 家族与所有 `TextStyle`、替换 `Visuals`——换字体因此和换颜色走同一条路，不需要额外的分支。代价是每次都重建字体集，这在本场景（人手动保存）里可以接受。

重载成功会推一条 `toast::Kind::Ok` 的「主题已重载」；解析产生的 notes 不进 UI，只走 stderr（`crabhop: theme: <note>`），与启动期 `Tokens::theme()` 的处理一致。

注意热重载**只覆盖 `theme.toml`**：`config.toml` 的列比例在启动时读一次（`Config::load()`），拖拽本身就在内存里，不存在「外部改 config.toml 立刻生效」的路径；`keymap.toml` 同样只在启动时 `Keys::load()`。

## 五、出厂文件与用户文件：两层覆盖

仓库里的文件是**出厂层**，`~/.config/crabhop/` 里的文件是**用户层**，后者整体覆盖前者（不存在字段级合并，除了 `config.toml`/`theme.toml` 各自的「缺省即出厂」语义）。

| 出厂文件（仓库内） | 用户层对应 | 覆盖范围 |
| --- | --- | --- |
| `keymap-default.toml` | `keymap.toml` | 整张键位表；经 `include_str!` 编进二进制作为 `Keys::FACTORY` |
| `packaging/theme.toml.example` | `theme.toml` | 颜色与字体；示例本身是完整出厂集，用户文件只需写想改的字段 |
| `packaging/config.example.toml` | `config.toml` | 三列比例；示例带注释，仅作参考 |
| `~/.config/mimeapps.list` | — | 默认打开程序，与桌面其它程序共用同一本账 |

`scripts/install.sh` 负责把出厂文件搬到用户层，规则是**只复制、不覆盖**：`config.toml` 用 heredoc 直接写（`[ -e "$conf/config.toml" ] ||`），`theme.toml.example` → `theme.toml`、`keymap-default.toml` → `keymap.toml.example` 的复制各带 `[ ! -e "$dst" ]` 守卫。也就是说升级重装不会碰用户已经改过的文件；`packaging/config.example.toml` 甚至不会被安装，它只是随包附带的参考。投递路径与五类桌面资产的同步关系见[构建与发布](build-and-release.md)。

<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
`keymap.toml` 的读取是这套约定里唯一的例外：`Keys::load()` 拼的是 `HOME/.config/crabhop/keymap.toml`，**既不读 `XDG_CONFIG_HOME`，也不走 `Config::dir()` 的测试覆盖钩子**。如果用户的配置目录不在默认位置，键位表仍然会去 `~/.config` 找。行为侧的容错则是统一的：文件缺失 → 出厂表；解析后一条可用绑定都没有 → stderr 一行 `keymap: ... the factory's own stands` 再退回出厂表。键位表的语法与优先级见[按键与键位表](../workflows/keys-and-keymap.md)。

## 六、容错策略一览

| 情形 | 表现 | 用户可观察到的 |
| --- | --- | --- |
| `config.toml` 不存在 / 语法坏 / 类型不对 | `Config::load()` 整体回退默认值，无提示 | 出厂 1:4:3 列宽 |
| `config.toml` 某个比例 ≤ 0 或非有限 | `Columns::shares()` 整体回退 `SHARES` | 出厂 1:4:3 列宽 |
| `config.toml` 写不进去 | `eprintln!` 一行 | 本次拖拽生效，下次启动丢失 |
| `theme.toml` 不是 TOML | 一条 note，返回出厂配色 | 出厂 Mocha 配色 |
| `theme.toml` 未知颜色名 / 值不是字符串 / 不是 `#rrggbb` | 每处一条 note，该字段保持出厂值 | 其余字段照常生效 |
| `theme.toml` 的 `[font]` 坏掉 | 无 note，静默不换字体 | 内置 Maple |
| `[font]` 指向的文件读不动 | `crabhop: font <path>: <err>` | 内置 Maple |
| `keymap.toml` 缺失 / 无可用绑定 | stderr 一行 | 出厂键位表 |
| 状态文件写失败（书签、frecency、历史） | 静默返回 | 本次改动不持久化，无报错 |

所有「note」都只写 stderr，永远不弹窗、不阻塞启动、不改退出码。这是刻意选择：配置错误的正确反馈渠道是终端日志，而不是拦住一个只想浏览文件的人。

## 七、测试与可注入的缝

这一层几乎没有复杂的运行时状态，所以验证方式以纯函数单测为主，只有「主题真的改变了像素」需要集成测试：

- `src/config.rs`：`shares_default_and_never_break`（含 `NaN` 与负值）、`the_file_round_trips`（`to_string_pretty` → 解析）、`a_partial_file_keeps_the_defaults_it_does_not_say`。
- `src/tokens.rs`：示例即完整出厂集、部分文件保留其余颜色、坏值/未知名/非 TOML 各自只留 note、三个别名落到正确背景、`font_from` 的四种输入（含 `[font] path = 7` 与非 TOML）。
- `src/harness.rs` 的 `a_theme_recolours_the_frame`：把解析出的令牌塞进 `App`（`set_tokens_for_tests`）后重新截图，断言新底色确实出现在帧里、旧底色消失——这是「令牌真的驱动绘制」的像素级证据，比断言 `Visuals` 字段更接近用户所见。

测试用的两条缝都在 `config.rs` 里，且都是**一次性 `OnceLock`**：`config_dir_for_tests(dir)` 让 `Config::dir()` 直接返回给定路径（harness 的 `session()` 用它把配置目录指到临时目录），`state_dir_for_tests(dir)` 让 `Config::state()` 把基准换成给定路径。因为是 `OnceLock`，同一进程里只有第一次设置有效——新增依赖这些缝的测试时必须共用同一个目录，或者干脆不依赖状态文件。缓存一路没有对应的缝（见第一节）。

## 相关页面

- [渲染与布局](../architecture/rendering-and-layout.md)：`chrome::columns` 如何把三份比例变成矩形、`tokens.rs` 的令牌怎样被绘制代码消费。
- [构建与发布](build-and-release.md)：出厂示例文件怎样进 tar.xz、`install.sh` 的复制规则与五类桌面资产的同步点。
- [索引侧边栏：书签、frecency 与模糊检索](index-and-frecency.md)：`Config::state` 下那些状态文件的格式与写入语义。
<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [按键与键位表](../workflows/keys-and-keymap.md)：`keymap.toml` 的语法、`Action` 解析与出厂表回退。
- [桌面入口、MIME 与打开方式](../integrations/desktop-apps-and-mime.md)：与 `config.toml` 同层的 `mimeapps.list` 如何被读写。
- [无头回放测试架与测试策略](../testing/headless-harness-and-tests.md)：`config_dir_for_tests` 这类注入缝在整体测试策略中的位置。
