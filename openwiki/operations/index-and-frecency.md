---
type: operations
title: 索引侧边栏：书签、frecency 与模糊检索
description: book.rs 的书签持久化与按路径去重、frecency.rs 的 14 天半衰期打分与 500 条上限降级、fuzzy.rs 的 nucleo 匹配与 200 命中上限，以及索引面板三区（索引/高频/最近）如何合并去重、Del 删除与 Ctrl+S 保存如何经 Undo 还原、query_enter 如何先当路径再当搜索。
tags: [index, bookmarks, frecency, fuzzy-search, nucleo, undo, xdg, persistence]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-9899bad2402a31c08258c9ac
    resource: repo://src/book.rs
  - id: openwiki-source-7f9ab943e6c13519468fa609
    resource: repo://src/frecency.rs
  - id: openwiki-source-7b2f1461841b9c26f33ee818
    resource: repo://src/fuzzy.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 索引侧边栏：书签、frecency 与模糊检索

`i` 打开的那块右侧面板背后是三个互不相干的小状态机，它们只在「拼成行列表」这一步汇合：

| 模块 | 职责 | 落在哪 |
| --- | --- | --- |
| `src/book.rs` | 用户显式保存的书签：名字 + 路径，按路径去重 | `$XDG_DATA_HOME/crabhop/bookmarks.toml` |
| `src/frecency.rs` | 自动记录的目录访问频率与时间，半衰期打分 | `$XDG_DATA_HOME/crabhop/frecency.json` |
| `src/fuzzy.rs` | 与 UI 无关的 nucleo 匹配：子序列打分 + 命中位置 | 内存（每次重算） |

三者共同的一点是**全部失败静默**：读不懂就当作空，写不进去就算了。索引面板因此永远不会因为一个坏掉的 JSON 或只读的家目录而拒绝打开——这是本页最重要的一条设计约束，改代码时不要往这条路径上加 `unwrap` / `expect` / `panic!`。

<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
路径约定本身（`Config::state` 的 XDG 解析、`Config::ensure` 的 `0700` 建目录）见[配置、主题热重载与 XDG 目录约定](configuration-and-theme.md)；键位如何从 `keymap.toml` 解析成 `Action::Index` 见[键位与键位表](../workflows/keys-and-keymap.md)。

## 一、书签：路径是索引，名字是身份

`Bookmarks` 是一个 `Vec<Bookmark { name, path }>`，三个方法各自钉住一条规则：

- **`add(path)` 按路径去重**：`entries.iter().find(|entry| entry.path == path)` 命中就原样返回已有的那条（连名字一起），不会产生第二条同路径记录。新条目的名字来自 `name_of(path)`——`file_name()`，拿不到就用整个路径（所以 `/` 的书签名是 `/`）。
- **`get(name)` / `remove(name)` 按名字查找**：书签的对外身份是名字而不是路径。`remove` 是 `position(|entry| entry.name == name)?` 再 `remove(at)`，名字不存在返回 `None`。
- **`put(bookmark)` 不去重**，直接 `push`。它只被撤销路径调用（撤销删除时把刚拿走的那条放回去），此时表里必然没有同名条目。

单测 `indexing_is_by_path_and_identity_is_the_name` 把这两条不对称的规则写在一起，正是为了提醒后来者：**加去重看路径，取/删看名字**。索引面板的 `FuzzyPayload::Index(name)` 里携带的也是名字，回车时再 `bookmarks.get(&name)` 换回路径。

持久化是 TOML，`#[serde(default)]` 让缺字段的文件仍能读出来：

```rust
pub(crate) fn save(&self) {
    let Some(path) = Config::state("bookmarks.toml") else { return };
    if let Some(dir) = path.parent() && Config::ensure(dir).is_err() { return; }
    if let Ok(text) = toml::to_string_pretty(...) { let _ = std::fs::write(path, text); }
}
```

三段 `let Some / if let Err / let _` 各自吞掉一种失败：没有基准目录、建目录失败、序列化或写入失败。任何一段失败都只是「这次没存上」，调用方拿不到信号，也不该去检查。

## 二、frecency：半衰期打分、上限降级

`Entry { path, score, last }` 是纯数据；打分发生在**读**的时候，磁盘上存的始终是「上次更新时的原始分数 + 时间戳」，因此一个长期不打开的目录分数不会因为没被访问而变脏，只在 `ranked` / `demote` 里现算。

```rust
const HALF_LIFE: f64 = 14.0 * 24.0 * 3600.0;  // 14 天，单位秒
const CAP: usize = 500;

pub(crate) fn decay(score: f64, age: u64) -> f64 {
    score * 0.5f64.powf(age as f64 / HALF_LIFE)
}
```

`decay` 满足 `decay(s, 0) == s`、`decay(s, HALF_LIFE) == s/2`、`decay(s, 2*HALF_LIFE) == s/4`（单测 `the_decay_halves_at_a_fortnight` 逐条断言）。`age` 用 `now.saturating_sub(entry.last)` 计算，时钟倒退时退化为 0 而不是负数。

### 访问一次会发生什么

`visit(path, now)` 是唯一写分数的入口：已有条目做 `score = decay(score, now - last) + 1.0` 并把 `last` 推到 `now`（于是「今天访问两次」约等于 2.0，而「两周前访问十次」衰减到 5.0 以下——单测 `visits_accumulate_and_the_ranking_decays_toward_today` 覆盖了这两端）；没有条目则 `push Entry { score: 1.0, last: now }`。

追加之后如果 `entries.len() > CAP`（500），立刻 `demote(now)`：按**衰减后的分数**升序排序，`drain(..len - CAP)` 砍掉最弱的尾巴。注意这是硬截断而不是「跳过不记」——被砍掉的路径下次访问会以 `score = 1.0` 重新进表，历史分数不保留。

谁在调用 `visit`：`App::frame` 每帧比较 `self.visited` 与当前标签页目录，不同就记一次并立刻落盘（`src/app.rs:7324`）。因此**每一个进入过的目录（包括 `go`、`reveal`、历史回退、`cd`）都会进 frecency**，用户不需要做任何事；`self.visited` 这个字段存在的唯一目的就是让同一目录在一次停留中只记一次。

```mermaid
flowchart TD
    Frame["App::frame 每帧"] --> Same{"self.visited 与当前目录相同?"}
    Same -->|"是"| Skip["不记录"]
    Same -->|"否"| Visit["frecency.visit(path, now_secs)"]
    Visit --> Found{"entries 里已有该路径?"}
    Found -->|"有"| Bump["score = decay(score, now - last) + 1.0 且 last = now"]
    Found -->|"无"| Push["push Entry { score: 1.0, last: now }"]
    Bump --> Over{"entries.len 超过 CAP 500?"}
    Push --> Over
    Over -->|"是"| Demote["demote: 按衰减分数升序排序并 drain 最弱的尾部"]
    Over -->|"否"| Save["frecency_save"]
    Demote --> Save
    Save --> HasPath{"frecency_path 可得?"}
    HasPath -->|"否"| Silent["静默返回，界面无提示"]
    HasPath -->|"是"| Write["save_at: ensure 父目录后写 JSON"]
    Write --> Ok{"写成功?"}
    Ok -->|"否"| Silent
    Ok -->|"是"| Disk["frecency.json"]
```

图：一次目录访问到 `frecency.json` 落盘的完整回路，两条失败分支都是静默的。

### 读取侧的三个视图

| 方法 | 返回 | 用途 |
| --- | --- | --- |
| `ranked(now, cap)` | `(PathBuf, f64)`，按**现算**衰减分数降序，截断到 `cap` | 索引面板「高频」区 |
| `recent(cap)` | `(PathBuf, u64)`，按 `last` 降序，截断到 `cap` | 索引面板「最近」区 |
| `remove(path)` / `put(entry)` | 删除返回被移除的 `Entry`；`put` 先 `retain` 掉同路径再 push | Del 删除与撤销 |

`ranked` 只排序不修改自身，所以反复打开面板不会累积衰减。`put` 的 `retain + push` 是撤销时恢复分数与时间戳的关键：`Undo::FrecencyDelete { path, score, last }` 会把原始 `score`（比如 9.5）和原始 `last` 一字不差地放回去，`harness.rs` 的 `the_index_panel_deletes_a_frecency_row_and_the_undo_brings_the_score_back` 断言恢复后文件里仍含 `9.5`。

路径比较全程是 `PathBuf` 的**字面相等**，没有任何 `canonicalize`：`/tmp` 与 `/tmp/`、符号链接与其目标、`~/x` 展开前后，都可能成为两条独立记录。想让它们合并得先引入规范化，而不是改 `find` 的谓词。

## 三、索引面板：三区合并与去重

`index_rows(books, ranked, recent)`（`src/app.rs:6798`）是唯一的拼装点，纯函数、不碰磁盘、被单测 `the_index_gathers_three_zones_without_repeating_itself` 直接钉住。

```rust
const ZONE: usize = 12;              // 「高频」「最近」各最多 12 行
let mut seen: HashSet<PathBuf> = HashSet::new();
```

规则按顺序执行：

1. **索引区**（`zone = "索引"`）：遍历全部书签，保持 `bookmarks.toml` 里的顺序；每条都先 `seen.insert(path)`；`text` 是 `frecency::display(path)`（`$HOME` 前缀显示成 `~`）；`payload = FuzzyPayload::Index(name)`；`broken = !path.exists()`——书签指向的路径没了，行文字用 `tokens.err` 画成红色。
2. **高频区**（`zone = "高频"`）：`ranked` 前 12 条，`seen.insert` 返回 `false` 就跳过，所以**已被书签占用的路径不会在这里重复出现**；右侧显示 `{score:.2}`。
3. **最近区**（`zone = "最近"`）：`recent` 前 12 条，同样按 `seen` 跳过；右侧留空，绘制时回退到 `hit.score / 1000.0`。

因此去重方向是单向的：书签 > 高频 > 最近。一个被书签的目录永远不会出现在另外两区；一个高频目录也不会出现在最近区。同一路径在面板上永远只有一行。

传给 `index_rows` 的两个 `cap` 都是 `fuzzy::CAP`（200），远大于区内的 12，所以截断实际由 `ZONE` 完成——200 只是给 `ranked` / `recent` 的排序规模设个上限。

面板侧还有两层上限，跟上面这些常量互不相干：`fuzzy::filter` 最多返回 `CAP = 200` 条命中；侧边栏可见行数是 `((area.height - TAB_HEIGHT - STATUS_HEIGHT - 70) / 32).floor().max(1)`，每个区标题额外占 18px。

`FuzzyMode::Index` 的入口有三个，效果完全相同：键位 `i`（`Action::Index`）、`cd --interactive` / `plugin fzf` / `plugin zoxide`（都归到 `Action::FuzzyJump`）、以及右侧竖条顶上的索引按钮。打开索引会关掉帮助（`self.help = false`），点帮助按钮会 `fuzzy_close()`——两者共用同一个侧边栏槽位，一次只开一个。

## 四、Ctrl+S 保存、Del 删除，以及 Undo 的往返

面板里只有两个「门」：`index_door(key, ctrl)` 只认 `(Key::S, true) → Save` 与 `(Key::Delete, _) → Delete`，其余一律 `None`。单测 `the_index_panels_doors_are_delete_and_save_only` 明确钉住了那些**被撤掉**的旧门：`F2` 改名没了、`a`/`A` 添加没了（`a` 现在只是一个搜索词）、裸 `s` 是打字。`fuzzy_keys` 把这两个门放在焦点判断**之前**处理并 `continue`，所以无论键盘在列表上还是在输入框里，Del 都删行、Ctrl+S 都保存，且这两个键不会被当成文字输入。

```mermaid
flowchart TD
    KeySave["Ctrl+S"] --> DoorSave["index_door 得到 IndexDoor::Save"]
    KeyDel["Del"] --> DoorDel["index_door 得到 IndexDoor::Delete"]
    DoorSave --> Save["index_save"]
    DoorDel --> Del["index_delete"]
    Save --> QE["query_enter(typed, cwd, HOME)"]
    QE -->|"Go path"| Add["bookmarks.add(path)"]
    QE -->|"Missing path"| Notice["fuzzy.notice 行内提示 2 秒后消失"]
    QE -->|"Selection"| Cwd["以当前标签页目录为 path"]
    Cwd --> Add
    Add --> SaveFile["bookmarks.save 写 bookmarks.toml"]
    SaveFile --> ToastSave["toast 携带 Undo::BookmarkSave name"]
    Del --> Which{"index_entry 看当前命中"}
    Which -->|"Bookmark name"| DelBook["bookmarks.remove(name) 并 save"]
    Which -->|"Frecency path zone"| DelFrec["frecency.remove(path) 并 frecency_save"]
    DelBook --> ToastDel["note 携带 Undo::BookmarkDelete"]
    DelFrec --> ToastDel2["note 携带 Undo::FrecencyDelete"]
    ToastSave --> Rebuild["fuzzy_rebuild"]
    ToastDel --> Rebuild
    ToastDel2 --> Rebuild
    Rebuild --> Refilter["fuzzy_refilter 重算命中"]
    UndoKey["u 或 toast 上的撤销按钮"] --> Run["run_undo"]
    Run --> Restore["remove 或 put 后写回对应状态文件"]
    Restore --> Rebuild
```

图：保存与删除两条写路径，以及它们经 `Undo` 回到同一份内存表、再由 `fuzzy_rebuild` 刷新的回路。

### `index_save`

它先把 `fuzzy.query.text` 与当前标签页目录取出来（面板没开或不是索引模式时 `typed` 为空串），然后交给 `query_enter` 判定：

- `Go(path)` → 保存那个路径。**路径可以是文件**，`go` 会 `reveal` 它；`harness.rs` 的 `the_index_saves_what_the_box_holds_and_not_its_parent` 专门断言「框里放的是 `note.txt`，存的就是 `note.txt` 而不是它的父目录」。
- `Missing(path)` → 只写一条行内提示并 `return`，**不保存、不弹 toast**。
- `Selection`（输入框里是一个纯搜索词或为空）→ 退回当前标签页目录，于是「`i` 然后 `Ctrl+S`」就是「把这个目录加为书签」的快捷方式。

落盘、弹 toast、`fuzzy_rebuild` 三步依次发生。`Bookmarks::add` 的按路径去重让重复保存同一目录变成幂等的：不会出现第二条，toast 仍然会弹（因为 `add` 返回的是已有那条），撤销时 `Undo::BookmarkSave(name)` 会把它**整个删掉**——这是有意为之的「撤销这次保存」语义，即使它原本就已经是书签。

### `index_delete`

`index_entry()` 从 `fuzzy.hits[fuzzy.at] → items[hit.at].payload` 取出当前行，分成两支：

- `FuzzyPayload::Index(name)` → `bookmarks.remove(&name)`，按**名字**删，然后 `bookmarks.save()`；`Undo::BookmarkDelete { name, path }` 记住两者，撤销时 `put(book::Bookmark { name, path })` 原样放回。
- `FuzzyPayload::Path(path)` → `frecency.remove(&path)`，然后 `frecency_save()`；`Undo::FrecencyDelete { path, score, last }` 记住三个字段，撤销时 `frecency.put(...)` 恢复原始分数。toast 文案里带 `zone`，所以「从高频删除」与「从最近删除」说得清楚。

两支都走 `self.note(...)`——它同时做两件事：把 `Undo` 推进 `App::undo` 栈（`VecDeque`，深度上限 `UNDO_DEPTH = 10`，超了从队头弹），并把同一条 `Undo` 挂到 toast 上（带撤销的 toast 停 10 秒，普通 toast 8 秒）。`u`（`Action::Undo`）与点 toast 上的「撤销」按钮都汇到 `run_undo`；点按钮那条路还会先把该 `Undo` 从栈里摘掉，避免第二次触发。

### `fuzzy_rebuild` 是唯一的刷新点

`fuzzy_rebuild` 在 `FuzzyMode::Index` 时重新跑一遍 `index_items()`（即 `index_rows` + `ranked` / `recent`）并 `fuzzy_refilter()`；其他模式直接 `return`。它被调用的地方正好是**所有会改到这三份状态的入口**：三条 `run_undo` 分支、`index_save`、`index_delete`。新开面板走的是 `fuzzy_index` → `fuzzy_open`，天然是新鲜数据。

不变量：任何改动书签或 frecency 的路径都必须接上一次 `fuzzy_rebuild`（面板开着时）或一次对应的 `save`。漏掉 `save` 只会丢一次持久化，漏掉 `fuzzy_rebuild` 则会让面板显示已被删除的行——后者在 `index_delete` 里表现为「按 Del 没反应」。

## 五、模糊匹配：nucleo 与空查询

`fuzzy::filter(query, texts, matcher)` 是纯函数（`src/fuzzy.rs`）：

- **空查询**：返回前 `CAP` 条、`score = 0.0`、`positions` 为空，**保持传入顺序**。这就是为什么刚打开索引面板时看到的是「索引 → 高频 → 最近」的原样列表。
- **非空查询**：`Pattern::parse(query, CaseMatching::Smart, Normalization::Smart)`，对每条文本调 `pattern.indices(...)`；命中则收下 nucleo 的分数与匹配字符下标（用于高亮），全部按分数降序排序后截断到 `CAP = 200`。

匹配是**子序列**语义：`lnx` 命中 `linux-kernel`、`lnks` 命中 `links`、`zzz` 什么都不命中（单测 `a_query_matches_as_a_subsequence_and_says_where` 用匹配到的字符反拼回原串来验证 `positions` 正确）。`Matcher` 实例挂在 `Fuzzy` 上复用，`items` 超过 2000 条时 `fuzzy_refilter` 会把整趟匹配丢到后台线程并用 `epoch` 丢弃过期结果——索引面板的行数上限是 12 + 12 + 书签数，正常远达不到这个阈值。

## 六、`query_enter`：先当路径，再当搜索

`query_enter(query, cwd, home)`（`src/app.rs:7050`）是 Ctrl+S 与 Enter 共用的判定，返回三种结局：

```rust
let typed = query.trim();
if typed.is_empty() || !looks_like_path(typed) { return QueryEnter::Selection; }
// looks_like_path: 含 '/' 或以 '~' 开头 或以 '.' 开头
let Some(expanded) = expand_tilde(typed, home) else { return QueryEnter::Selection };
let path = if expanded.is_absolute() { expanded } else { cwd.join(expanded) };
let path = folded(&path);                                   // 纯词法折叠 . 与 ..
if path.symlink_metadata().is_ok() { Go(path) } else { Missing(path) }
```

四条判定依次是：**看起来像路径吗** → **`~` 能展开吗** → **相对路径接 `cwd`** → **词法折叠后文件系统里存在吗**。任何一步说不，就退回 `Selection`，也就是「这只是一个搜索词，去打开高亮那一行」。

由此产生的行为差异值得记住：

- `sub` 是**搜索词**而不是路径（不含 `/`），而 `./sub`、`sub/`、`~/sub` 是路径。
- `~` 在没有 `HOME` 时退回 `Selection`；`~user/x` 无法展开时被当成相对路径拼到 `cwd` 上，因此通常落到 `Missing`。
- 折叠是纯词法的：`sub/inner/..` 变成 `sub`，不去问文件系统；`..` 越过根时原样保留。
- 存在性用 `symlink_metadata()`，所以**断掉的符号链接也算存在**（`Go`），与 `path.exists()` 不同。

### 路径不存在：行内提示，不是 toast

`Missing` 在两处产生可见反馈，两处形状相同：

```rust
let words = format!("路径不存在：{}", frecency::display(path.as_path()));
fuzzy.notice = Some((words, Instant::now()));
```

- `fuzzy_enter`（回车）里，它 `return` 掉，**不会**去打开高亮行——输入了一个不存在的路径时，回车既不跳转也不落到搜索语义上，是一次明确的失败。
- `index_save`（Ctrl+S）里，它同样 `return`，不写 `bookmarks.toml`。

这条提示画在面板页脚，占用平时放提示语的那一行，用 `tokens.err` 上色，存活 `NOTICE_ALIVE = 2` 秒（`request_repaint_after` 到点自然消失）。它**不进 toast 栈**，因此也不会进撤销栈、不会挤掉别的通知、不会在面板关掉后还挂在屏幕上。要改文案就改这两处的 `format!`，要改形状就得同时改 `draw_fuzzy` 里读 `fuzzy.notice` 的那段。

## 七、常量与它们各自的边界

| 常量 | 值 | 位置 | 边界含义 |
| --- | --- | --- | --- |
| `HALF_LIFE` | `14 * 24 * 3600` 秒 | `frecency.rs` | 分数每 14 天减半；改它等于改变「高频」的语义 |
| `CAP` | `500` | `frecency.rs` | 磁盘上条目上限，超了在 `visit` 里 `demote` 硬截断 |
| `fuzzy::CAP` | `200` | `fuzzy.rs` | 匹配结果上限；也是传给 `ranked` / `recent` 的中间上限 |
| `ZONE` | `12` | `app.rs` `index_rows` 内 | 「高频」「最近」各最多 12 行 |
| `index_width` | `380.0` 默认 | `app.rs` 字段 | 侧边栏初始宽度 |
| 宽度夹取 | `260.0 ..= max(area.width - RAIL_WIDTH - 200, 260)` | `app.rs` `draw_fuzzy` / 帮助面板 | 拖左缘 `grip` 调整；`RAIL_WIDTH = 36.0` 来自 `chrome.rs` |
| `NOTICE_ALIVE` | 2 秒 | `app.rs` | 「路径不存在」行内提示的寿命 |
| `UNDO_DEPTH` | 10 | `app.rs` | 撤销栈深度，索引的三种 `Undo` 与文件操作共用一个栈 |

`index_width` 是**索引与帮助共用的**一个字段：两面板用同一套夹取范围、同一个初始值，所以拖宽索引再打开帮助，帮助也是那个宽度。`index_width` 不进 `config.toml`，重启回到 380。

## 八、测试锚点

改动这一块时，这几条测试是「行为已经定死」的地方：

| 测试 | 钉住什么 |
| --- | --- |
| `frecency::tests::the_decay_halves_at_a_fortnight` | `decay` 在 0 / 1 / 2 个半衰期的精确值 |
| `frecency::tests::an_entry_goes_and_comes_back_whole` | `remove` 只删一次，`put` 恢复 `score` 与 `last` 且不留副本 |
| `frecency::tests::the_store_round_trips_and_paths_read_as_tildes` | JSON 往返 + `display` 的 `~` 折叠 |
| `book::tests::indexing_is_by_path_and_identity_is_the_name` | 加按路径去重、取/删按名字 |
| `fuzzy::tests::an_empty_query_lists_and_a_better_match_leads` | 空查询保持原序、非空按分数降序 |
| `app::index_tests::the_index_gathers_three_zones_without_repeating_itself` | 三区顺序、单向去重、`broken` 标记、`payload` 携带名字 |
| `app::query_tests::the_query_reads_as_a_path_before_it_reads_as_a_search` | `query_enter` 的全部三种结局与边界（`~`、`~user`、`..`、裸词） |
| `app::query_tests::the_index_panels_doors_are_delete_and_save_only` | 只有 Ctrl+S 与 Del 是门，`F2`/`a`/裸 `s` 不是 |
| `app::query_tests::the_index_footers_words_are_the_final_ones` | `INDEX_HINT` 的最终文案 |
| `harness::the_index_panel_deletes_a_frecency_row_and_the_undo_brings_the_score_back` | Del → 文件少一条、邻条还在、`u` 后分数 9.5 原样回来 |
| `harness::the_index_saves_what_the_box_holds_and_not_its_parent` | 框里是文件就存文件；是搜索词就存当前目录 |
| `harness::the_index_opens_on_its_list_and_f_steps_into_the_box` | 开面板时键盘在列表，`i` 才进输入框，Esc 逐级退出 |
| `harness::the_status_bar_opens_the_index_and_says_so` | 竖条按钮与 `i` 等价，Esc 关闭 |

## 九、改代码时的四条约束

1. **不要在这些路径上引入 panic。** `Bookmarks::load` / `Frecency::load_at` / `save` / `save_at` 全是 `ok().and_then(...).unwrap_or_default()` 与 `let _ = std::fs::write(...)`。服务可用性优先于报错：坏文件等于空索引，只读家目录等于这次没存上。加 `expect("state dir")` 会把一个本可降级的情形变成崩溃。
2. **去重规则是单向的**：书签 > 高频 > 最近。想改顺序就得同步改 `index_rows` 里 `seen` 的插入时机，否则同一路径会出现两行，而 `index_delete` 只会删掉当前那一行。
3. **`FuzzyPayload` 决定删除语义**：`Index(name)` 按名字删书签，`Path(path)` 按路径删 frecency。新增一种行类型时必须同时给出 `index_delete` 的分支与一个 `Undo` 变体，否则新行按 Del 会静默无反应。
4. **写入之后要 `fuzzy_rebuild`**，而不只是 `save`。两个动作服务的对象不同：一个给下一次启动，一个给当前这一帧。
