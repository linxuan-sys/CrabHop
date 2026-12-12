---
type: integration
title: 桌面集成：MIME 猜测、.desktop 扫描与 mimeapps 账本
description: mime.rs 如何用 shared-mime-info 的 globs2/subclasses/aliases 猜测类型并求闭包、desktop.rs 如何扫描解析 .desktop 并排序候选、mimeapps.list 的按 mtime 读取与只改一行的合并写，以及“打开方式”双区与默认程序/注册菜单项的落地路径。
tags: [desktop-integration, mime, xdg, mimeapps, desktop-entry, open-with, registration]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T11:47:01.256Z
sources:
  - id: openwiki-source-079314681d5c162523a71f27
    resource: repo://packaging/npm/bin/desktop.js
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-110df0656f4351bfc141eb80
    resource: repo://src/desktop.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-b55a21a31ede1b56cd31a6a6
    resource: repo://src/main.rs
  - id: openwiki-source-b98122cb419692ba454b9823
    resource: repo://src/menu.rs
  - id: openwiki-source-6dcc78bd167a163ea9ef4b60
    resource: repo://src/mime.rs
  - id: openwiki-source-890d8d4d74a5af008999eb5b
    resource: repo://src/open.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 桌面集成：MIME 猜测、.desktop 扫描与 mimeapps 账本

CrabHop 不实现自己的文件类型体系，也不维护自己的「默认程序」库：它读发行版已有的 shared-mime-info 数据库、扫标准的 `.desktop` 目录、并把用户的选择写回 `mimeapps.list` 这个公共账本，因此和 Nautilus / Thunar 互相认账（`README.md` 的「桌面集成」一节就是这么承诺的）。

整条能力链由四块拼成，各有明确边界：

| 文件 | 职责 | 不做什么 |
| --- | --- | --- |
| `src/mime.rs` | 从 `/usr/share/mime`（及 XDG 数据目录）读 `globs2`/`globs`、`subclasses`、`aliases`，猜类型、求父类型闭包 | 不枚举应用、不碰账本 |
| `src/desktop.rs` | 扫 `.desktop`、解析 `[Desktop Entry]`、候选过滤与排序、`Exec` 字段码→argv、`mimeapps.list` 的读取辅助与合并写、首次启动注册菜单项 | 不 spawn 应用（除两个静默的刷新命令） |
| `src/config.rs` | 决定用户账本 `XDG_CONFIG_HOME/mimeapps.list` 与系统账本 `/usr/share/applications/mimeapps.list` 的路径，并按 mtime 缓存读到的文本 | 不解释账本内容 |
| `src/app.rs` + `src/open.rs` | 把上面三者接成一次「打开/打开方式」动作：spawn argv、或经 `xdg-open` 兜底；失败变成 toast | 不在 UI 线程上阻塞等待 |

## 一次「打开方式」的完整路径

```mermaid
flowchart TD
    Pick["选中一行／多选（menu::Target）"] --> Mime["Target::mime() 调 mime::guess(name, dir)"]
    Mime --> Dir{"是目录?"}
    Dir -->|"是"| Inode["inode/directory"]
    Dir -->|"否"| HasGlobs{"machine() 的 globs 非空?"}
    HasGlobs -->|"是"| Best["Db::guess：逐个后缀试 best()，取 weight/长度/cs 最优"]
    HasGlobs -->|"否"| Table["desktop::mime_of 扩展名表"]
    Best --> Octet{"猜成 application/octet-stream?"}
    Octet -->|"是"| Table
    Octet -->|"否"| Canon["canonical()：aliases 归一"]
    Inode --> Closure
    Table --> Closure["mime::closure：沿 subclasses 上溯到根"]
    Canon --> Closure
    Closure --> Scan["desktop::scan(app_dirs)：解析并去重 .desktop"]
    Scan --> Ledger["读 mimeapps.list 的 Default Applications 与 Added Associations"]
    Ledger --> Handlers["desktop::handlers：TryExec 过滤 + 类型/added 命中 + preferred 名次排序"]
    Handlers --> Page["打开方式双区：推荐 + 全部应用"]
    Page --> Choose{"Enter 还是 Ctrl+Enter"}
    Choose -->|"Enter"| Once["只这一次：exec_argv 把 %f/%u/%F/%U 换成路径"]
    Choose -->|"Ctrl+Enter"| Always["合并写 [Default Applications] 的目标行"]
    Always --> Once
    Once --> Term{"entry.terminal?"}
    Term -->|"是"| Wrap["launch_argv：终端链 + 程序，cwd 取文件所在目录"]
    Term -->|"否"| Spawn["open::spawn_argv 直接 spawn"]
```

图：从选中一行到「启动 argv 或写默认」的分支，每一步的判定就是下文各节的顺序。

这条链上有三个容易踩错的点，先点名：**MIME 猜测有两级兜底**（shared-mime-info 缺失或猜不出来时退回 `desktop::mime_of` 的扩展名表）；**候选列表用的是父类型闭包**，所以「能打开 `text/plain` 的编辑器」也会为 `text/markdown` 出现；**写默认只动账本里的一行**，其它段与注释原样保留。

## MIME 猜测：`mime.rs`

### 数据源与加载顺序

`Db::load(dirs)` 对每个目录读三样东西：

- `globs2`，缺失时退回旧格式 `globs`（同一目录里二者**不叠加**，有 `globs2` 就用它）；
- `subclasses`，逐行 `子类型 父类型`，多个目录的结果**累加到同一个 child 的父列表**（不是覆盖）；
- `aliases`，逐行 `别名 规范名`，用 `or_insert`，即**先读到的目录说了算**。

目录顺序由 `data_dirs(home)` 决定：`XDG_DATA_HOME`（未设置则 `$HOME/.local/share`）→ `/usr/local/share` → `/usr/share`，各自拼上 `mime`。因为所有 glob 都进同一个向量、而 `best()` 只在严格更优时才替换，用户目录里的 glob 在同一权重下靠「先读到」胜出——这就是「用户可覆盖系统 MIME 定义」的实现方式，没有单独的优先级字段。

`parse_globs2` 的容错值得记住，因为它决定「半坏的数据库不会让整条链崩掉」：空行与 `#` 注释跳过；字段不足 3 个跳过；权重解析失败跳过；`cs` 出现在第三段开头或末段都识别为大小写敏感；pattern 为空或等于 `__NOGLOBS__`（shared-mime-info 用它显式吞掉某类型）跳过。旧格式 `parse_globs` 只有 `类型:模式[:cs]`，权重固定 50。

### 打分与逐后缀尝试

`Db::guess(name, dir)`：目录无条件返回 `inode/directory`；否则**从每一个 `.` 开始**取后缀（`a.tar.gz` 先试 `.tar.gz` 再试 `.gz`），对每个后缀调 `best(name, Some(suffix))`，第一个给出结果的即返回。若所有后缀都无命中，再以 `best(name, None)` 做整名匹配（所以 `README`、`SConstruct` 这类无点名字也能命中）。全部失败返回 `application/octet-stream`。

`best()` 的过滤与排序：

1. 若给了后缀，则 glob 的 pattern 必须以该后缀结尾（`cs` 的 glob 按字节比，其它折叠大小写）；
2. pattern 必须整体匹配文件名（`glob_match`）；
3. 候选间比较元组 `(weight, pattern.len(), exact, !cs)`，字典序大者胜；`exact` 意为「该 glob 的大小写敏感匹配也成立」。等价于：**权重高的赢，同权重更长的模式赢，其次更精确、更尊重大小写的赢**。

`glob_match` 是自写的 fnmatch 子集，纯 `char` 递归：`*` 可匹配空串、`?` 恰一个字符、`[...]` 支持区间与 `!` 取反（不闭合的 `[` 当字面量）；大小写敏感与否由 glob 的 `cs` 决定。这些语义在 `mime.rs` 的单测里逐条钉住（`*.gs` 的 cs glob 不折叠、`*.[1-9]` 里的 `[1-9]` 是类而不是字面量等）。

### 闭包：`subclasses` 上溯

`Db::closure(mime)` 用显式栈做深度优先：每弹出一个类型，先把它 `resolve()` 过 `aliases`，再把它的所有父类型压栈，已访问的跳过。返回值是「自身 + 全部可达祖先」的集合，顺序由遍历决定、不保证稳定，因此调用方只应做 `contains` 判断。

这一步是候选列表正确性的关键：给 `text/markdown` 求闭包得到 `text/markdown` 与 `text/plain`，所以只声明了 `MimeType=text/plain;` 的 `nvim.desktop` 会出现在 Markdown 文件的「打开方式」里（`desktop.rs` 的单测 `the_handlers_follow_the_persons_own_order` 用 `["text/markdown","text/plain"]` 断言了同一件事）。

### 两级兜底与 `inode/directory`

`Db` 由 `machine()` 用 `OnceLock` 加载一次（进程内不会重读）。`mime::guess(name, dir)` 是唯一的对外入口，它把降级规则写死成两条：

- `db.globs.is_empty()`（这台机器根本没有 shared-mime-info）→ 直接用 `desktop::mime_of`；
- 猜测结果是 `application/octet-stream` → 再用 `desktop::mime_of` 试一次。

`desktop::mime_of` 是一张约 40 条的扩展名表（图片/音视频/压缩/文本/配置），并且**目录一律 `inode/directory`，与名字无关**。所以「猜不准」在两处都会以 `application/octet-stream` 收场，而不是空串或 panic。

## 应用注册表：扫 `.desktop`

### 目录与去重

`app_dirs(home)` 返回 `/usr/share/applications`、`/usr/local/share/applications`，最后是 `$HOME/.local/share/applications`。顺序即优先级：本地目录最后读，遇到同 id 时后读的替换先读的。

`scan(dirs)` 只收 `.desktop` 后缀、只收能读成 UTF-8 的文件，然后按 id 去重。替换规则有一个刻意的例外：

```rust
if !(entry.nodisplay && !entries[at].nodisplay) {
    entries[at] = entry;
}
```

翻译成行为是：**一个 `NoDisplay=true` 的本地副本不会遮蔽系统里可见的同名应用**。后果很实际——`~/.local/share/applications/nvim.desktop` 常被工具写成 `NoDisplay=true` 用来「藏掉」某个入口，但那样一来 nvim 会从候选与「全部应用」里双双消失；本仓库选择让可见的那份继续站着（单测 `a_hiding_local_copy_does_not_mask_the_installed_entry` 同时验证它保住了自己的 `Terminal=true` 与 `TryExec`）。最后按 id 排序返回。

### `parse_entry` 的接受与拒绝

只认 `[Desktop Entry]` 段（`[Desktop Action …]` 之类被忽略），并做如下判定：

- `Type` 必须是 `Application`；`Type=Link` 之类直接丢弃；
- `Hidden=true` → 返回 `None`（这个条目算不存在）；
- 缺 `Name` 或 `Exec` → 丢弃（没命令的入口提供不了任何东西）；
- `Name` 取第一次出现的（本地化 `Name[zh_CN]` 不参与）；
- `MimeType` 按 `;` 切、去空、去空白；
- `NoDisplay=true` 只记录到 `Entry::nodisplay`，**不**过滤——它仍可成为候选（`satty.desktop` 就是这种：功能上该出现，但不该在桌面菜单里出现）；
- `Terminal=true`、`TryExec` 原样记下。

### 候选与排序：`handlers` / `all_apps`

`handlers(entries, types, preferred, added, path_env)`：

1. 先用 `try_exec_ok` 过滤：`TryExec` 为空 → 通过；含 `/` → 直接 `stat` 该路径是否可执行文件；否则在传入的 `PATH` 字符串里找（`which_in` 自己切 `:`，**不读进程环境**，便于测试注入）。
2. 再要求命中：`added` 列表里含该 id，**或** `MimeType` 与闭包 `types` 有交集。
3. 排序键是 `(preferred.iter().position(id).unwrap_or(preferred.len()), name.to_lowercase())`——账本里的名次优先，未列出的按名字排在同名次队列里。

`all_apps` 只做 `try_exec_ok` 过滤再按名字排序，是「全部应用」区的数据源；它的存在保证了「一个 MIME 都不声明的应用也能被手工指过去」。

### `Exec` → argv

`exec_argv(exec, path, _mime)` 先把 `Exec` 词法切成词（双引号内的空格不切、引号内的 `\` 丢弃、引号本身不进 argv），再对**含 `%` 的词**逐字符替换字段码：

- `%f`/`%u`/`%F`/`%U` → 换成本次目标的绝对路径，并记下「已放置」；
- `%%` → 一个字面 `%`；
- 其它字段码（`%i` 图标、`%c` 名称、`%k` 桌面文件路径等）→ 静默删除，位置留下其余字面量（`--file=%f` 因此成立）。

**如果整条命令里没有任何占位码，路径被追加到 argv 末尾**——这是「`Exec=app` 也能打开这个文件」的保底。`mime` 参数当前未使用（留给未来 `%m` 之类）。

`command_argv(exec)` 是同一个分词器，但删除所有字段码且不追加路径，用于「拿终端程序的命令本身」（见下）。

## 账本：`mimeapps.list` 的读与写

### 两个账本，三条读取路径

| 用途 | 路径 | 读取函数 | 缓存 |
| --- | --- | --- | --- |
| 用户默认程序 | `XDG_CONFIG_HOME/mimeapps.list`（缺省 `~/.config/mimeapps.list`） | `Config::mimeapps()` → `config::mimeapps_read` | 是，按 mtime |
| 系统默认程序 | `/usr/share/applications/mimeapps.list` | `config::mimeapps_system()` → `config::mimeapps_read` | 是，按 mtime |
| 打开方式页的候选/名次 | 同用户账本 | `menu_apps` 里直接 `std::fs::read_to_string` | 否，每次开页都读 |

`config::mimeapps_read(at)` 的实现要点：用一个 `OnceLock<Mutex<HashMap<PathBuf, (Option<SystemTime>, Option<String>)>>>` 缓存「mtime + 文本」，mtime 变了才重读；文件不存在时 mtime 为 `None`、文本为 `None`，同样被缓存。因此**外部编辑器改了账本，下一次读取就看到新内容，不需要重启**——harness 的 `the_mimeapps_ledger_is_read_live_and_the_system_stands_behind_it` 用 `set_modified(now + n)` 逐次推进 mtime 来证明这一点。

`Config::mimeapps()` 与 `Config::dir()` 共享同一个基准目录：若测试装了 `CONFIG_DIR` 覆盖，账本就取该目录的父目录，从而和 `config.toml` 落在同一层。

段名上只认两个：`[Default Applications]`（`desktop::preferred_in`）与 `[Added Associations]`（`desktop::added_in`）。`[Removed Associations]` 不被本程序读取——它在合并写里只被当作「要原样保留的其它段」。

### 合并写：只改一行

`merge_defaults(text, mime, id)` 的规则可以穷举完：

1. 找到**第一个** `[Default Applications]` 段；
2. 段内扫描键等于 `mime` 的行，命中则**原地替换**为 `mime=id;`（值总是以 `;` 结尾，单值列表）；
3. 段存在但没有该行 → 在段头**下一行**插入；
4. 完全没有该段 → 若原文本非空且末尾不是空行，先补一个空行，再追加段头与新行；
5. 其它一切（注释、`[Added Associations]`、`[Removed Associations]`、别名同段它的行）逐字保留，最后统一补一个 `\n`。

单测 `the_defaults_merge_keeps_everything_else` 把 3 条插入位置与「只出现一次」都断言了。注意它**不**清理同 id 在 `[Added Associations]` 中的旧行，也不写 `[Removed Associations]`：这个函数的契约就是「最小改动」，不承担账本规范化。

落盘用 `desktop::write_atomic(at, text)`：`Config::ensure` 以 0700 建父目录 → 写同目录的 `.<name>.<pid>.tmp` → 把权限设为**原文件权限**（不存在则 0600）→ `rename`。同目录临时文件保证了 `rename` 在同一文件系统上是原子的，读侧不会看到半写的账本。

## 「打开方式」双区与默认程序

### 双区从哪来

「打开方式」页（`menu::Page::Apps`）渲染的是 `Menu::app_rows()` 合并后的两段：

- **推荐**（`ZONES[0]`）：`handlers()` 的结果——闭包命中或 `added` 命中的、`TryExec` 通过的应用；
- **全部应用**（`ZONES[1]`）：`all_apps()` 的结果。

区头只在每段第一行出现；搜索框（`Menu::query`）按 `name` 或 `id` 的小写子串过滤两段（这是纯 UI 过滤，不重新计算 MIME）。推荐区每行还带一个提示：若该 entry 是 `preferred` 的第一名则显示「默认」，否则显示「—」。尺寸常量 `MENU_APPS_ROWS = 12`、`MENU_APPS_MIN_ROWS = 6`、`MENU_APPS_MIN_W = 520` 与 `menu_apps_floor()` 由 `app.rs` 用来画面板并钉住最小高度，空态文案是「没有匹配的应用」。

### Enter 与 Ctrl+Enter 的分工

`menu_launch(always)` 是唯一的落地函数：

1. `always == true`（`Ctrl+Enter`）：`merge_defaults(preferences_text(), mime, entry.id)`，然后写。写失败只推一条 `偏好写不进去：{e}` 的 Err toast 并**直接 `return`**——连启动也不做了，避免「账本没改成还以为改了」。
2. 无论哪种，都 `exec_argv(entry.exec, path, mime)`；
3. `entry.terminal` 为真时把 argv 交给 `spawn_in_terminal`（cwd = 文件所在目录，argv 前面套终端链），否则 `open::spawn_argv(argv, None)`。

`preferences_text()` 的取值顺序本身就是一个 seam：先看 `mimeapps_for_tests`，否则读 `mimeapps_path()`（可能被 `mimeapps_path_for_tests` 覆盖）经 `mimeapps_read` 缓存读，最后兜底空串。

### 终端链

`desktop::terminal(path_env, env_terminal, xdg_default, entries)` 是四段式查找，先命中先返回：

1. `PATH` 里有 `xdg-terminal-exec` → `["xdg-terminal-exec"]`（现代约定的统一入口）；
2. `xdg-mime query default x-scheme-handler/terminal` 给出的 id 若能在扫描到的 entries 里找到 → 该 entry 的 `command_argv`（字段码全删）；
3. `$TERMINAL` 按空白拆分；
4. 依次找 `kitty`、`alacritty`、`foot`、`wezterm`。

全都没有返回 `None`，调用方（`App::spawn_in_terminal` / `open_terminal`）把「没有找到可用的终端」推成 warn toast，而不是 panic。`launch_argv(program, Some(chain))` 只做一件事：`chain ++ program`。

`App::terminal_chain()` 是这段逻辑的调用者，它负责跑 `xdg-mime`（`open::ask`）并把结果喂给 `desktop::terminal`。

### 默认程序（不经过菜单）

`↩`（`Action::Open` → `App::open_default`）走的是另一条落地路径：

1. 先问 `desktop::default_terminal(entries, 用户账本, 系统账本, mime, path)`；这个函数取**用户账本 `[Default Applications]` 里该 MIME 的第一项**，用户没有才取系统账本的同项，找到 entry 后**仅当 `Terminal=true`** 才返回 `exec_argv`，否则返回 `None`。
2. 有终端程序 → `spawn_in_terminal`，cwd 取文件父目录。
3. 否则（也是绝大多数情况）→ `open::system(path, open_failed.0.clone())`，即交给桌面环境的 `xdg-open`。

也就是说：**`mimeapps.list` 只被本程序用来「抢」终端类程序**，图形程序一律尊重系统 `xdg-open` 的判断。这条设计避免了在 `mimeapps.list` 的查找顺序（用户 → 用户 flatpak → 系统 …）上重造一套与桌面环境不一致的规则。注意 `open_default` 不区分文件与目录，所以在目录上按 `↩` 同样会把目录交给 `xdg-open`（进目录请用 `l` / `→`）。

### `xdg-open` 失败 → toast，不阻塞

`open::system(path, failed)` 起一个线程跑 `system_with("xdg-open", path)`：清空 stdin/stdout/stderr、`spawn` 后 `wait`，只有「spawn 失败」或「退出码非 0」才算失败，失败时把路径发回 `failed` 通道。

`App::open_poll`（在每帧 `frame` 里、`draw` 之前）用 `try_recv` 把失败的路径全部收走，为每条推一条 `没有设置打开 {name} 的程序` 的 Warn toast 并 `metrics::open_failed`。关键性质：**UI 线程从不 `join` 也不 `wait`**，`xdg-open` 卡住多久都只是那条 toast 晚到，窗口照常响应。harness 的 `a_failed_opening_raises_the_toast` 用 `open_failed_for_tests` 直接注入通道，断言文案与 Warn 色像素都在帧上。

## 菜单项注册与两条安装路径

`main()` 在创建窗口之前调一次 `desktop::register()`（harness 分支提前返回，因此无头运行**不会**注册）：

- 数据目录取 `XDG_DATA_HOME`，否则 `$HOME/.local/share`；
- `register_in(data)`：若 `applications/crabhop.desktop` **已存在就整体返回**，连图标也不写——「已经在那里的入口是用户自己的」（单测用 mtime 相等证明第二次调用是静默的）；
- 否则建目录、写入 `include_str!("../packaging/crabhop.desktop")`（`Exec=crabhop %F`、`MimeType=inode/directory;`），再写三档图标 `icons/hicolor/{512x512,256x256,128x128}/apps/crabhop.png`（由 `include_bytes!` 内嵌）；
- 最后 `refresh()` 以空输出 spawn `update-desktop-database applications` 与 `gtk-update-icon-cache -qtf icons`，失败无声——注册不是启动的必要条件。

这份幂等注册是两条安装路径的**兜底**，不是主路径：

- `scripts/install.sh`：把 `crabhop.desktop` 装到 `$XDG_DATA_HOME/applications`、三档 PNG 装到 `icons/hicolor/...`，再自己跑同样两个刷新命令（细节与打包契约见[构建与发布](../operations/build-and-release.md)）；
- npm：`postinstall` → `packaging/npm/bin/desktop.js install` 把随包携带的 `share/crabhop.desktop` 与三档图标复制进 `/usr/local/share`（root）或 `XDG_DATA_HOME`/`~/.local/share`（普通用户），`preuninstall` 反向清理；脚本失败只 warn，因为「首次启动的 `desktop::register()` 会补」。

因此三处维护的是**同一份资产**：`packaging/crabhop.desktop` 是唯一源，npm 的 `share/` 是 `prepare.sh` 从它复制来的副本。改 `Exec`、`MimeType` 或图标尺寸时三处必须同步，否则「谁的安装方式、谁看到的行为」会不一致。

## 测试 seam 为什么存在

`mimeapps.list` 与 `applications/` 是**真实用户环境里共享的文件**：测试若直接写 `~/.config/mimeapps.list` 或 spawn `nvim`，就会污染开发者的桌面、并在 CI 上产生不可控副作用。所以 `App` 上有一组只在测试里用的注入点：

| seam | 作用 |
| --- | --- |
| `set_mimeapps_for_tests(text)` / `mimeapps_text_for_tests()` | 用一段内存文本**完全取代**文件读写；`Ctrl+Enter` 的合并结果写回同一个 seam，测试因此能读回合并后的全文而不碰磁盘 |
| `set_mimeapps_path_for_tests(at)` | 仍走真实的 `mimeapps_read`/`write_atomic` 路径，只是把用户账本指向临时文件——`the_mimeapps_ledger_is_read_live…` 靠它验证 mtime 缓存与磁盘往返 |
| `set_mimeapps_system_path_for_tests(at)` | 同上，替换 `/usr/share/applications/mimeapps.list`，用来验证「系统账本在用户账本之后兜底」 |
| `set_terminal_dry_for_tests()` / `terminal_spawn_for_tests()` | 终端启动只记录 `TerminalLaunch { argv, folder }` 而不 spawn，测试断言 argv 顺序与 cwd |
| `set_open_dry_for_tests()` / `open_spawn_for_tests()` | `xdg-open` 分支只记录路径 |
| `open_failed_for_tests(path)` | 直接往失败通道塞一条，测 toast 而不依赖真的装坏 `xdg-open` |
| `config::config_dir_for_tests(dir)` / `state_dir_for_tests(dir)` | 让 `Config::mimeapps()` 等路径解析落到临时目录（`session()` 里每个测试都先设好） |

约定是这些方法都标 `#[cfg_attr(not(test), allow(dead_code))]`，并在 `harness.rs` 的集成测试里被使用；纯函数面（`parse_entry`、`handlers`、`exec_argv`、`merge_defaults`、`terminal`、`parse_globs2`、`glob_match`、`Db::closure`）则用普通 `#[cfg(test)]` 单测覆盖，不需要 seam。新增一条桌面集成行为时，优先把它做成「接受注入参数 + 纯函数」，而不是新增 seam——`path_env` 参数与 `data: &Path` 参数就是这个思路的产物。

## 相关页面

- [系统全景与模块分工](../architecture/overview.md)：`desktop.rs` 在「拥有文件系统副作用的模块」里的位置，以及 Job/mpsc 的通用模式（`open_failed` 属于其中「通道断开与失败转 toast」的同一族）。
- [浮层与反馈：右键菜单、帮助、信息面板与 toast](../workflows/overlays-and-feedback.md)：本页说的「打开方式」双区就是 `menu.rs` 的 `Page::Apps`——那页讲面板怎么画、`menu_keys` 怎么走键、`Ctrl+Enter` 之外的命中与滚动；本页只讲它背后的账本与候选来源。
- [构建、打包与发布](../operations/build-and-release.md)：`install.sh`、npm `postinstall`、Arch 包维护同一份 `.desktop` 与三档图标的契约。
- [命令行面板、Shell 作业与补全历史](../operations/command-line-and-shell.md)：`open.rs` 的另一半——自定义「打开方式」命令的历史与补全、`known()` 的 PATH 判定。
- [剪贴板交换与拖拽](../workflows/clipboard-and-drag-and-drop.md)：`text/uri-list` 与 MIME 的另一处交界。
- [设备与挂载面板](devices-and-mounts.md)：同样不调外部命令、用后台线程 + 通道回 UI 的对照实现。
- [按键与键位表](../workflows/keys-and-keymap.md)：`open` / `open --interactive` 如何解析成 `Action::Open` / `Action::OpenWith`。
- [无头回放测试架与测试策略](../testing/headless-harness-and-tests.md)：`*_for_tests` seam 的全局约定与回放方式。
