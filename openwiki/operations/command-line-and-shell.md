---
type: operations
title: 命令行面板、Shell 作业与补全历史
description: CrabHop 的冒号命令行与 shell.rs 的进程组执行/取消、Outcome 到 Output 面板的映射、complete.rs 的 token 路径补全、open.rs 的打开方式历史与 PATH 候选，以及这些作业如何进入状态栏 busy 进度与 state 目录里的历史文件。
tags: [shell, command-line, completion, subprocess, process-group, history, xdg]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-f96a1339b71d97d87d99c099
    resource: repo://src/complete.rs
  - id: openwiki-source-2a737474d86fc75cc9d9694f
    resource: repo://src/config.rs
  - id: openwiki-source-e57fdb66956b0ff0cf4a27f0
    resource: repo://src/harness.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-890d8d4d74a5af008999eb5b
    resource: repo://src/open.rs
  - id: openwiki-source-52c086aea1c869bfb264b956
    resource: repo://src/shell.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 命令行面板、Shell 作业与补全历史

这一块有三条互不相同的入口，共用同一套「输入框 + 候选列表」的零件：

1. **冒号命令行**（`:` / `;` 前缀的浮条）：输入一条 shell 命令，回车后交给 `shell::spawn` 执行，结果落到 `Output` 面板。
2. **打开方式面板**（`open --interactive`、`plugin open-with-cmd`、菜单「打开方式…」）：输入一个程序名，把当前目标交出去，用 `sh -c "<命令> \"$1\""` 起进程。
3. **补全引擎**（`complete.rs`）：一个与 UI 无关的 `token_start` + `paths`，加上 `Completions` 的「环 + 应用」模型；打开方式面板在它之上再加一层「历史 + PATH 可执行名」。

三者都不在 UI 线程上等待：命令行走 `std::sync::mpsc` 通道 + 每帧 `try_recv`，打开方式直接 `std::thread::spawn` 后不管。

## 从键位到面板：`Action::Shell`

`keys.rs` 把 `run = "shell ..."` 解析成 `Action::Shell { block, command }`：`--block` 只决定 `block` 布尔（`run.contains("--block")`），其余文本被 `shell_command()` 去掉 `--block` / `--interactive` 两个 flag、剥掉首尾单引号后作为 `command`。因此

```
shell --interactive                      → Action::Shell { block: false, command: None }
shell --block --interactive              → Action::Shell { block: true,  command: None }
shell --block 'sh $HOME/x.sh'            → Action::Shell { block: true,  command: Some("sh $HOME/x.sh") }
```

`app.rs` 的 `Action::Shell` 分支只有两种处理：带 `command` 时**立即** `shell_run(&command)`；不带时打开面板（`Cmdline { block, edit: Edit::new(String::new()), comp: None, recall: None }`）。

一个必须知道的不变量：**`block` 在当前实现里只是外观**。`draw_cmdline` 用它决定前缀字形（`block` 为真画 `:`，否则画 `;`），而两条路径的执行方式完全相同——都不阻塞、都不等待、结果都进 `Output` 面板。想做成「原地阻塞执行」需要新增机制，而不是复用这个布尔。

## 命令行的键盘模型

`cmdline_keys` 是独占式的：`App::handle` 里 `cmdline.is_some()` 会先于菜单、模糊面板等分支返回，所以面板打开期间其他键位全部让路。它只认四个键：

| 键 | 行为 |
| --- | --- |
| `Tab` | `cmdline_complete()`：有 `comp` 就 `move_by(1)` 环走，否则现算候选并立刻应用第一个 |
| `↑` / `↓` | `cmdline_recall(-1)` / `(1)`：在 `History::lines` 上按索引回放 |
| `Enter` | 取走面板，`shell_run(&edit.text)` |
| `Esc` | 关掉面板，什么也不执行 |

`comp` 与 `recall` 是**互斥的两态**：任何真实按键（包括方向键、退格）走 `_` 分支时都会把两者清空，输入文本同理。`cmdline_recall` 在 `comp` 存在时会被它「劫持」——`↑↓` 变成在候选列表里环走而不是翻历史；反过来 `recall` 只在 `comp` 为空时才起作用。

历史回放的索引语义与列表方向相反：`History::record` 把新命令**追加到尾部**，所以 `↑` 从 `len - 1`（最近一条）开始往上走，越界（`next < 0` 或 `>= len`）时清空 `recall` 并把输入框清成空串。

`cmdline_refresh` 只在 `comp` 已经存在时才重算候选（`comp.is_none()` 直接返回）。因为打字会先把 `comp` 置空，它的实际触发场景是「刚 `Tab` 完」——用新文本重建同一份列表，而不是边打边弹。

## 补全：token 起点与 cap

补全的全部状态是一个 `from`（替换起点）、一组 `items` 和一个 `at`（当前选中项）：

```rust
pub(crate) struct Completions { pub from: usize, pub items: Vec<String>, pub at: usize }
```

- `Completions::new` 在 `items` 为空时返回 `None`——**没有候选就没有列表**，面板不画空框。
- `move_by(step)` 用 `rem_euclid` 取模，`↑↓`/`Tab` 在首尾之间环绕。
- `apply` 先 `truncate(from)` 再 `push_str(item)`，然后把光标挪到末尾。它替换的**只有最后一个 token**，前面已输入的内容原样保留。

`token_start(line)` 是唯一判定「token 从哪开始」的地方：`line.rfind(char::is_whitespace).map_or(0, |at| at + 1)`。它有两个被测试钉住的边界：`"cat doc"` → `4`；`"cat "` → `4`（**空 token 也是一个 token**）。

`paths(line, cwd, cap)` 只读 token 指向的那一层目录：

1. 在 token 里找最后一个 `/`：有则 `prefix = &token[..=at]`、`dir = cwd.join(&token[..at])`、`stem = &token[at+1..]`；没有则 `prefix = ""`、`dir = cwd`、`stem = token`。
2. `read_dir(dir)` 失败就返回空 `Vec`（目录不存在不报错、不弹 toast）。
3. 名字以 `stem` 开头的条目被拼成 `format!("{prefix}{name}{}", if is_dir { "/" } else { "" })`——**已输入的路径前缀保留在每个候选里**，目录带尾斜杠。
4. `.take(cap)` 之后才 `sort()`。

第 4 步的顺序值得注意：`cap` 限制的是**目录迭代顺序上的前 cap 条**，不是排序后的前 cap 条。目录项很多时，候选集合取决于 `read_dir` 的返回顺序，然后再字母序展示。想让 cap 表示「最相关的前 N 条」需要把 `take` 挪到 `sort` 之后。

**cap 来自调用点，模块里没有默认值**：

| 调用点 | cap |
| --- | --- |
| `cmdline_complete` / `cmdline_refresh`（冒号命令行） | `64` |
| `openwith_complete` → `open::candidates(...)`（打开方式面板） | `8` |

命令行面板**只用 `complete::paths`**，不做任何「历史 / PATH」分支；它的历史体验完全靠 `↑↓` 的 `recall`。真正带分支的是下一节的 `open::candidates`。

## 打开方式面板：空格决定补什么

`open::candidates(line, history, cwd, cap)` 是那个「token 起点前是空格就补路径，否则补历史与 PATH 可执行名」的判定所在：

```rust
let from = complete::token_start(line);
if from > 0 {
    return complete::paths(line, cwd, cap);
}
```

`from > 0` 意味着 token 前面还有东西（第一个 token 前面出现了空白），也就是**当前正在输入的是参数，不是命令名**。此时唯一合理的候选是路径。反之 `from == 0`（整行还是第一个 token，或整行为空）时按顺序拼三类候选：

1. **历史**：`open_history.entries` 里以当前输入为前缀的命令，按最近使用顺序（`insert(0, ...)` 保证最新在前），去重。
2. **PATH 可执行名**：`on_path_like(stem, cap)` 遍历 `PATH` 的每个目录，收集 `starts_with(stem)` 且 `executable()` 的文件名，跨目录去重，凑够 `cap` 立即返回（这里 `cap` 是**硬截断**，且先于排序发生）。之后调用方排序。
3. 合并后 `truncate(cap)`。

`executable()` 在 unix 上看 `metadata().permissions().mode() & 0o111 != 0` 且必须是普通文件；非 unix 恒为真。

`known(command)` 是提交前的守门人：取命令的第一个空白分隔 token，含 `/` 就 `Path::is_file()` 直接判，否则在 `PATH` 各目录里找可执行文件。`openwith_submit` 因此有三条出口：

- 空命令 → 原样保留面板，什么也不说。
- `!known(command)` → toast `找不到命令：{command}`（`Kind::Err`），面板保留，让人改。
- 通过 → 先 `open_history.record` + `save`，再 `open::spawn`，最后 toast `已交给 {command}：{name}`（`Kind::Ok`）。

`open::spawn` 的执行形态是刻意的：

```rust
tokio::process::Command::new("sh")
    .arg("-c")
    .arg(format!("{command} \"$1\""))
    .arg("sh")
    .arg(&path)
```

路径作为 `$1` 位置参数传入，而不是拼进命令串——所以文件名里的引号、空格、`$` 不会被 shell 重新解释。每个目标一个进程，spawn 的错误被 `let _ =` 丢弃，因为面板已经先把「已交给」说出去了。

补全列表右侧显示历史条目的相对时间：`open::relative(at, now)` 给出 `刚刚` / `N 分钟前` / `N 小时前` / `N 天前`，`now.saturating_sub(at)` 保证时钟回拨也不 panic（回拨时显示 `刚刚`）。

## `shell::spawn`：进程组、看门狗与 Outcome

`shell::spawn(command, cwd, cancel) -> Job` 立刻返回，真正的执行在一个 worker 线程里：

- 建一个 `new_current_thread` 的 tokio runtime，`block_on` 里用 `tokio::process::Command::new("sh").arg("-c").arg(&out)` 起子进程，`current_dir(&cwd)` 固定为**调用那一刻当前标签页的目录**（`shell_run` 先 `self.tab().path().to_owned()`），stdout/stderr 都 `piped()`。
- `.process_group(0)` 让子进程自成进程组。这是取消能生效的前提：`sh -c "a | b"` 会派生出多个孙进程，只 kill 顶层 pid 会留下孤儿。
- 拿到 `child.id()` 后起第二个线程当**看门狗**：`while !cancel && !done { sleep(50ms) }`，醒来若 `cancel` 为真就 `unsafe { libc::killpg(pid, libc::SIGKILL) }`——整组一起死。
- 主线程 `child.wait_with_output().await`，拿到输出后把 `done` 置真，看门狗随即退出（不必等它 50ms 的下一跳）。
- 结果被映射成 `Outcome { code, stdout, stderr }`，经 `mpsc::channel` 送回；`tx.send(outcome).ok()` 忽略接收端已消失的情况。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as App
    participant S as shell spawn
    participant SH as sh
    participant W as 看门狗
    participant CH as mpsc 通道

    U->>A: Enter 提交冒号命令行
    A->>A: shell_run 取当前标签页目录 记历史并保存
    A->>S: spawn(command, cwd, cancel)
    S->>SH: sh -c command 且 process_group(0) 且 stdout stderr 管道
    SH-->>S: child.id 得到 pid
    S->>W: 起看门狗线程
    loop 每 50ms
        W->>W: 检查 cancel 与 done
    end
    SH-->>S: wait_with_output 完成
    S->>W: done 置真
    alt cancel 为真
        W->>SH: killpg(pid, SIGKILL) 杀整组
        S->>S: Outcome code None stderr 已取消
    else 正常退出
        S->>S: Outcome code 退出码 stdout stderr
    else spawn 或 runtime 失败
        S->>S: Outcome code None stderr 错误文本
    end
    S->>CH: send(Outcome)
    A->>CH: 每帧 shell_poll try_recv
    CH-->>A: Outcome
    A->>A: toast 退出码 并写 Output 面板
```

图：一条命令从输入到 Output 面板的完整路径，包括看门狗与 killpg 分支。

`Job` 只暴露 `command`、`started: Instant`、`poll() -> Result<Outcome, TryRecvError>`。`cancel` 字段带 `#[allow(dead_code)]`——**当前 UI 没有任何手势会把它置真**，`shell_run` 每次新建一个 `Arc<AtomicBool>(false)` 就不再碰它。取消能力完整存在于 `shell.rs` 并被单测覆盖（`a_cancelled_command_is_killed_and_says_so` 起 `sleep 5`、120ms 后置 `cancel`、断言 `code == None` 且 stderr 含 `已取消`），只是命令行面板还没接上入口（例如「Esc 打断正在运行的作业」）。

## `Outcome` → Output 面板与 toast

`Outcome::lines()` 把两条流拼成面板要的行：stdout 每行配 `false`；stderr 非空时，若前面已有 stdout 行就先插一条**空行分隔**，再把 stderr 每行配 `true`。`true` 在绘制时用 `tokens.err` 着色——所以错误永远在底部、永远自成一段。

`shell_poll`（每帧、紧跟 `keys` 之后调用）对 `poll()` 的三种回答：

| `try_recv` | 处理 |
| --- | --- |
| `Ok(outcome)` | 清 `job`；push toast `{command} → 退出码 {N}`，`code == Some(0)` 用 `Kind::Ok`，否则 `Kind::Err`；`code` 为 `None` 时文案是 `中断`；同时把 `Output { title: command, code, lines, from: 0 }` 装上 |
| `Err(Empty)` | `request_repaint_after(80ms)`——这是命令行作业唯一的轮询节奏 |
| `Err(Disconnected)` | 直接 `job = None`，**没有 toast、没有 Output**（只会在 worker 线程没来得及 send 就消失时发生） |

`Output` 面板由 `draw_output` 画，几何由 `output_rect(area, lines.len())` 决定：高度 `(34 + 行数 * 20).min(area.height() * 0.4)`，贴着状态栏上沿。表头是 `{title}  ·  退出码 N`（或 `中断`），整行颜色按 `code == Some(0)` 在 `subtext` 与 `err` 之间切换；右上角固定提示 `Esc 关闭 · 滚轮翻动`。正文行数 `((rect.height() - 34) / 20).max(1)`，超长行经 `crate::list::clipped` 按格子截断。

两条与之配套的耦合：

- **Esc 的优先级**：`App::escape()` 第一件事就是 `if self.output.take().is_some() { return; }`。只要 Output 面板在，Esc 只关它，不会去清选区或关别的浮层。
- **滚轮归属**：`wheel_owner` 在菜单、标签栏之后紧接着判 `output_rect(...).contains(pointer)`，命中则 `output.from` 按滚动量增减（`saturating_add_signed`）。`from` 写入时不夹紧，`draw_output` 用 `output.from.min(len - rows)` 兜底。

## 失败、取消与「超时」的实际映射

这张表是排障时最该先看的东西——注意它并不对称：

| 情形 | `code` | `stderr` | 面板表头 | toast |
| --- | --- | --- | --- | --- |
| 正常退出 | `Some(N)` | 子进程真实 stderr | `退出码 N` | `{cmd} → 退出码 N`，N=0 绿、否则红 |
| 被取消（`cancel` 置真） | `None` | `已取消`（stdout 被丢弃） | `中断` | `{cmd} → 退出码 中断` |
| 起不来 / runtime 建不出 | `None` | `e.to_string()`（**英文 OS 文案**） | `中断` | 同上 |
| worker 线程没 send 就没了 | — | — | 不产生面板 | 无 |

三点推论：

1. **没有超时机制。** 代码里不存在任何 deadline；长命令会一直跑，状态栏持续显示「已运行 Ns」。要加超时得在 `shell::spawn` 的 worker 里补一个与看门狗同形的计时线程，或在 `shell_poll` 里比较 `job.started.elapsed()`。
2. **「中断」是 `code == None` 的统一措辞**，把「被 SIGKILL」和「压根没跑起来」混在一起；区分二者只能看 `stderr` 里是 `已取消` 还是别的文本。
3. **失败路径不是中文的**：只有取消是自己写的中文串，`Err(e)` 直接把 `std::io::Error` 的 `to_string()` 塞进 stderr，会以英文出现在面板里。

## 历史持久化：两个 `HISTORY_CAP`

两个面板各有自己的历史类型和容量常量，形状相似但顺序相反：

| | 命令行 | 打开方式 |
| --- | --- | --- |
| 常量 | `shell.rs` 的 `HISTORY_CAP = 200` | `open.rs` 的 `HISTORY_CAP = 50` |
| 文件 | `shell-history.toml` | `open-history.toml` |
| 结构 | `lines: Vec<String>` | `entries: Vec<Entry { command, at }>` |
| 新条目落点 | 追加到**尾部**（最近的在最后，`↑` 从尾部回放） | `insert(0, ...)`（最近的在最前，`↓`/`↑` 从头部回放） |
| 去重 | `retain(|known| known != line)` 再 push | `retain(|entry| entry.command != command)` 再 insert |
| 截断 | 超出时 `drain(..len - CAP)` 砍头部 | `truncate(CAP)` 砍尾部 |

两者都只存**非空且 `trim()` 后非空**的行，重复执行同一条命令只会把它挪到「最近」位置而不会新增一行。

文件位置由 `Config::state(name)` 决定：`STATE_DIR`（测试钩子）优先，否则 `$XDG_DATA_HOME/crabhop/<name>`，再否则 `$HOME/.local/share/crabhop/<name>`。`save()` 的写法是**尽力而为**：拿不到 state 路径就返回；父目录 `Config::ensure(dir)` 失败（它会以 `0o700` 递归创建）就返回；`toml::to_string_pretty` 或 `write` 失败都被吞掉。`load()` 对称地把「读不到 / 解析不了」一律降级成 `Default`。也就是说历史文件损坏或不可写时，行为是静默地少一段历史，不会打断任何操作。

调用节奏：`shell_run` 与 `openwith_submit` 都是「记录 → 立即 `save`」，而不是退出时批量落盘——所以异常退出最多丢最后一条。

## 与状态栏 busy 进度的衔接

`App::busy() -> Option<Progress>` 是一条**有优先级的链**，命令行作业排第一：

```
job（shell）→ trash_job → pack → tasks → 目录加载骨架屏（≥ SKELETON_AFTER）
```

命中 shell 分支时返回 `Progress { title: format!("{} … 已运行 {}s", job.command, job.started.elapsed().as_secs()), fraction: None, rate: None }`。`status_bar` 的绘制因此有个可观察的细节：`fraction: None` 时进度条填 `0.45` 的固定宽度（一条静态「占位条」而非真实进度），标签取 `rate` 优先、否则取 `title`——对 shell 作业来说 `rate` 是 `None`，所以状态栏显示的就是 `命令 … 已运行 Ns`。

这意味着：只要 `self.job` 非 `None`，状态栏就一直有进度条；`shell_poll` 收到 `Ok` 或 `Disconnected` 把它清空，进度条同帧消失（`shell_poll` 在 `draw` 之前跑，见 [一帧的固定顺序](../architecture/app-state-and-frame.md)）。

## 扩展点：新增面板或补全源要同步什么

这一块的可注入性集中在四处，缺一处就会让新功能只能在真机上手测：

1. **补全引擎本身**（`complete.rs`）。新面板只要复用 `token_start` + `paths` + `Completions` 就能白拿「只替换最后一个 token」「环走」「空候选不弹框」三个行为；cap 由调用点给，别在模块里加默认值。若要新增候选来源（比如内置命令表），正确位置是像 `open::candidates` 那样**在外层拼**，而不是塞进 `paths`——`paths` 的职责是「读一层目录」。
2. **状态文件路径的 seam**。`Config::state(name)` 是所有历史的唯一入口；测试里用 `crate::config::state_dir_for_tests(dir)` 覆盖。**注意它是 `OnceLock`，进程内只能设一次**——新历史文件要在同一个测试进程里隔离，就得共用同一个临时目录（现成的例子是 `harness.rs` 里索引测试的做法），而不是各自 `set` 一次。
3. **dry-run / 记录通道**。`App` 上现成的模式是「一对 `mpsc` 通道 + 一个 `_dry` 开关 + 一个 `_for_tests` 取值方法」：`open_failed`（`open::system` 失败回传）、`open_log` + `open_dry`、`terminal_log` + `terminal_dry`、`menu_note`。新面板要真正落地到子进程时，照这个形状加一条通道，比断言「toast 文本里包含某串」可靠得多。
4. **单测锚点**。`shell.rs` 三个测试（取消、历史去重与截断、`lines()` 的分段）与 `complete.rs` 两个测试（只替换最后 token、按 token 指向读目录）都是纯函数级、不碰 UI 的，新逻辑应尽量挂到这一层；`open.rs` 的四个测试覆盖 `system_with` 的成败判定、历史顺序、`candidates` 的分支与 `known()`、`relative()` 的四个区间。UI 级联调放 `harness.rs`，用 `rehearse(["key ..."])` 逐帧重放。

一个已知的空白：**`Action::Shell` 没有任何 harness 级测试**，命令行面板（`cmdline_keys` / `cmdline_complete` / `cmdline_recall`）与 `Output` 面板的绘制只被单测的零件覆盖。改动这条链时，可参考 `the_open_with_list_carries_nvim_and_wraps_a_terminal_entry` 的写法（`set_terminal_dry_for_tests` + `rehearse` + 轮询 `replay_done_for_tests`）自建一条。

## 相关页面

- [桌面应用、MIME 与打开方式](../integrations/desktop-apps-and-mime.md)：`open.rs` 的另一半——`xdg-open` 兜底、`exec_argv`、`mimeapps.list` 偏好；本节只讲自定义命令那条路。
<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [按键与键位表](../workflows/keys-and-keymap.md)：`shell` / `open --interactive` / `plugin open-with-cmd` 这些 `run` 串如何解析成 `Action`。
- [索引与 frecency](index-and-frecency.md)：另一个落在 state 目录、同样尽力而为写入的持久化文件。
- [配置、主题热重载与 XDG 目录约定](configuration-and-theme.md)：`Config::dir` / `state` / `cache` 三套路径与 `ensure` 的 0700 约定。
<!-- openwiki: broken internal link [../workflows/file-operations.md] file "../workflows/file-operations.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [文件操作](../workflows/file-operations.md)：菜单「打开方式…」与 `T`（在终端中打开）的另一侧。
- [App 状态与一帧的顺序](../architecture/app-state-and-frame.md)：`shell_poll` 为什么必须在 `draw` 之前。
