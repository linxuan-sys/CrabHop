---
type: integration
title: 设备与挂载面板（UDisks2 over zbus）
description: mount.rs 如何用 zbus 阻塞 API 在后台线程枚举 UDisks2 设备与挂载点、Device 的 badge/排序/行文本规则与过滤条件，以及 App 的 DeviceJob/Answer 通道如何把结果落成面板、挂载/卸载/重挂/跳转与上一个目录，并说明不调外部命令与远程 URI 占位行为。
tags: [udisks2, dbus, zbus, devices, mount, background-job, file-manager]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-5b4967b75f2474d3c3397d68
    resource: repo://keymap-default.toml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-bc0cbf1cc59afe57bbc415c6
    resource: repo://src/keys.rs
  - id: openwiki-source-ca2615bd557dcd882cc4c601
    resource: repo://src/list.rs
  - id: openwiki-source-499605b956b448fbc1f76ca6
    resource: repo://src/mount.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 设备与挂载面板（UDisks2 over zbus）

CrabHop 的「设备面板」不走 GVfs、不 shell 出 `gio mount`、也不维护自己的挂载表：它直接对着系统总线上的 `org.freedesktop.UDisks2` 说 D-Bus，把「哪些块设备有文件系统／挂到了哪里」读成一个 `Vec<mount::Device>`，再把这份列表塞进通用的模糊面板（`FuzzyMode::Devices`）。挂载、卸载、重挂、跳到挂载点全部是同一批 D-Bus 方法的包装。

职责分成两半，边界很清楚：

| 位置 | 职责 | 不做什么 |
| --- | --- | --- |
| `src/mount.rs` | 连总线、`GetManagedObjects` 枚举、`Raw → Device` 的过滤与标签回退、badge/行文本/排序、`Mount`/`Unmount`/`Eject` 调用、按路径反查设备 | 不知道 UI、不知道面板、不判断「用户选了哪一行」 |
| `src/app.rs` | `DeviceJob`/`Answer` 通道、`device_poll` 的落地、把设备行装成 `FuzzyItem`、面板内按键（`device_door`）、`remount`/`jump_to` 的 cwd 语义 | 不碰 D-Bus 细节，不决定过滤规则 |
| `src/keys.rs` | 把 keymap 里的 `plugin gvfs -- …` 解析成 `DeviceDo` | 不区分面板是否打开 |

<!-- openwiki: broken internal link [../workflows/keys-and-keymap.md] file "../workflows/keys-and-keymap.md" does not exist. Fix the href or restore the target, then delete this comment. -->
相关页面：[应用状态与帧循环](../architecture/app-state-and-frame.md)（`device_poll` 在 poll 序列里的位置）、[按键与键位表](../workflows/keys-and-keymap.md)（`plugin gvfs` 族的解析全貌）、[桌面集成：MIME 与打开方式](desktop-apps-and-mime.md)（另一条同样坚持「不 spawn 外部程序」的集成链）。

## 硬约束：不产生子进程

`Cargo.toml` 里对这一块的注释就是设计说明：**UDisks2 走系统总线、阻塞 API 放在 worker 线程上——没有子进程、没有 `gio mount`、没有 shell**（`zbus = { version = "5", features = [ "blocking-api" ] }`）。README 对外也是这么承诺的（「UDisks2 挂载面板（`M`）：zbus 直连，不调外部命令」）。

`src/mount.rs` 里因此连一行 `std::process::Command` 都找不到；仓库里起子进程的地方只有 `shell.rs`、`open.rs`、终端启动、`preview/video.rs` 的 ffmpeg 抽帧和 `desktop.rs` 的刷新命令，设备这条链不在其中。

代价是 zbus 的**阻塞** API 不能出现在 UI 线程上，于是 `App` 用「起线程 + mpsc 回传」这层薄封装来隔离：`devices()` 与 `device_on()` 各自 `std::thread::spawn`，把 `mount::list()` / `mount::mount()` / `mount::unmount()` 的结果包成一条 `Answer` 发回来。

## 从设备到面板：一次完整的往返

```mermaid
sequenceDiagram
    participant Keys as 面板按键或 keymap
    participant App as App::devices
    participant Worker as worker 线程
    participant Bus as UDisks2 系统总线
    participant Poll as device_poll

    Keys->>App: DeviceDo（MountPick / UnmountPick / Remount / Jump）
    App->>App: device_job = Some(DeviceJob with do_ and rx)
    App->>Worker: thread::spawn 并从 channel 取答案
    Worker->>Bus: GetManagedObjects 或 Mount 或 Unmount
    Bus-->>Worker: 结果或者 D-Bus 错误
    Worker-->>Poll: Answer::Devices 或 At 或 Done
    loop 每帧 try_recv 空则 80ms 后再来
        Poll->>Poll: job.rx.try_recv()
    end
    Poll->>App: 列表为空则 warn toast
    Poll->>App: Devices(Ok) 则 device_panel 打开模糊面板
    Poll->>App: At(Ok) 则 toast 并按 do_ 决定是否 go(at)
    Poll->>App: 任一 Err 则 err toast
```

图：`DeviceDo` 出发、worker 线程问 D-Bus、`Answer` 回到 `device_poll` 后分派成面板或跳转的时序（图中 `loop` 表示按帧轮询而非等待）。

`DeviceJob` 只有两个字段：待办的 `do_: DeviceDo` 和 `rx: Receiver<Answer>`；`Answer` 就是三种回答：

```rust
enum Answer {
	Devices(Result<Vec<mount::Device>, String>),
	At(Result<std::path::PathBuf, String>),
	Done(Result<(), String>),
}
```

`App` 上只有一个 `device_job: Option<DeviceJob>` 槽位——同一时刻只允许一个设备作业在飞，后来者直接覆盖前者（旧 job 的 `rx` 被丢弃，其结果永远不会被消费，也不会有 toast）。`frame()` 里 `device_poll` 排在 `shell_poll`/`open_poll`/`trash_poll`/`paste_poll`/`undo_poll` 之后、`pack_poll` 之前，因此它写下的面板状态在同一帧的 `draw` 里就能生效。

`device_poll` 的节奏来自自己：`try_recv` 返回 `Empty` 时 `request_repaint_after(80ms)` 并保留 job；返回 `Disconnected`（线程死了却没发消息）则静默丢弃 job——不留 toast，因为那通常是进程退出路径。

## 枚举：`mount::list()`

`list()` 建立一次系统总线连接，在 `/org/freedesktop/UDisks2` 上拿 `org.freedesktop.DBus.ObjectManager` 代理，一次 `GetManagedObjects` 拿到全部对象，然后逐对象筛：

1. 必须有 `org.freedesktop.UDisks2.Block` 接口，否则跳过；
2. `IdUsage` 必须等于 `filesystem`，**或者** `IdType` 存在（即「有文件系统类型」也算数）；
3. 通过者拼成 `Raw`。

字段映射是逐项容错的（`text`/`bytes`/`number`/`flag` 四个小助手，任一转换失败就落到 `unwrap_or_default` 的默认值，不会让整次枚举失败）：

| `Raw` 字段 | D-Bus 来源 |
| --- | --- |
| `id` | 对象路径字符串（后续 `Mount`/`Unmount` 就用它当对象路径） |
| `label` | `Block.IdLabel` |
| `node` | `Block.Device`（`ay` 字节串，按 UTF-8 有损解码） |
| `preferred` | `Block.PreferredDevice` |
| `fs` | `Block.IdType` |
| `size` | `Block.Size`（`u64`） |
| `mounts` | `Filesystem.MountPoints`（`ay` 数组 → `Vec<PathBuf>`） |
| `ejectable` | `Drive.Ejectable` |
| `removable` | `Drive.Removable` |

只有 `Block` 接口是必需的；`Filesystem` 与 `Drive` 缺失时分别退化为「没有挂载点」和「不可弹出、不可移除」，所以一块尚未格式化或尚未挂载的盘也能出现在列表里。

## 三条展示规则：过滤、badge、排序

### 过滤：什么算「一个目的地」

```mermaid
flowchart TD
    Obj["GetManagedObjects 的每个对象路径"] --> HasBlock{"有 UDisks2.Block 接口"}
    HasBlock -->|"没有"| Drop1["丢弃"]
    HasBlock -->|"有"| Usage{"IdUsage 等于 filesystem 或有 IdType"}
    Usage -->|"否"| Drop1
    Usage -->|"是"| Raw["Raw：Device 或 PreferredDevice 作为 node，MountPoints 作为 mounts"]
    Raw --> HasNode{"node 与 mounts 同时为空"}
    HasNode -->|"是"| Drop2["丢弃：连名字和位置都没有"]
    HasNode -->|"否"| Fs{"mounts 为空且 fs 为空"}
    Fs -->|"是"| Drop3["丢弃：未挂载又没有文件系统，无处可去"]
    Fs -->|"否"| Dev["Device：label 为空时取 node 的最后一段"]
```

图：`device_from` 的两道兜底过滤与 label 回退——第二道正是「未挂载但无文件系统」被过滤的条件。

`device_from` 决定性的两条判断写在 `Raw` 上而不是 `Device` 上，因为 `Device` 已经不再持有 `preferred`：

- `node` 空时用 `preferred` 顶替；若 `node` 与 `mounts` **都**空，返回 `None`；
- 若 `mounts` 空**且** `fs` 空，返回 `None`——这就是「未挂载、又没有文件系统类型」的块设备（裸盘、LVM PV、加密容器、swap 之类）被挡在面板外的条件；
- 反过来说，`fs` 非空但没挂载的设备会留下，因为它是可以挂的（见下面的 `Badge::Mountable`）。

`label` 为空时用 `node.rsplit('/').next()` 兜底，所以没有卷标的 `/dev/nvme0n1p2` 在面板里显示成 `nvme0n1p2`。

`devices_from` 收集完（`filter_map`）后立刻 `sort_by_key(Device::order)`。

### badge：三态与一句中文

`badge()` 返回 `Option<(Badge, &'static str)>`，三种 `Badge` 各配一句固定文案：

| 状态 | `Badge` | 文案 | 触发条件 |
| --- | --- | --- | --- |
| 已挂载且可弹出 | `Ejectable` | `可弹出` | `mounts` 非空 且 `ejectable` |
| 已挂载 | `Mounted` | `已挂载` | `mounts` 非空 |
| 未挂载但可挂 | `Mountable` | `未挂载` | `mounts` 空 且 `fs` 非空 |
| 都不是 | `None` | — | `mounts` 空 且 `fs` 空 |

`None` 是「这不是一个可以去的方向」的表示，和 `device_from` 的第二道过滤是同一个判断在两层上的体现（`device_from` 用它在装配期剪掉，`badge` 用它给运行时兜底）。`removable` 目前只是被读下来存着，不参与 badge、行文本或排序——它是留给「要不要显示可移动图标」这类扩展的字段。

### 行文本与排序

`row() -> (String, String)` 产出面板的左/右两栏：

- 左：`"{label}  {node}"`，例如 `root  /dev/nvme0n1p2`；
- 右：`fs`（非空时）→ 两个空格 → `crate::list::size(self.size)`（`K`/`M`/`G` 一位小数，`B` 兜底）→ 有 badge 时再加两个空格和它的文案；**只有 `Badge::Mounted`（不含 `Ejectable`）**才继续追加上第一个挂载点路径。

所以一块插着、还没挂的 U 盘右栏是 `vfat  29.8G  未挂载`，而根分区是 `ext4  46.6G  已挂载 /`。

`order() -> (u8, String)` 是「已挂载的排前面，然后按名字不区分大小写」：`Mounted` 与 `Ejectable` 同属 rank 0，`Mountable` 与 `None` 属 rank 1，第二项是 `label.to_lowercase()`。于是面板默认顺序是「挂着的设备（按名字）」然后「能挂的设备（按名字）」，测试里正是 `home, root, UDISK` 这个形状。

### 按路径反查设备：`device_of`

`device_of(&devices, path)` 用**最长挂载点前缀**匹配：先筛出有任一挂载点满足 `path.starts_with(at)` 的设备，再按「该设备最长挂载点的组件数」取最大者。因此 `/home/x/dev` 落在 `/home` 上而不是 `/`，`/media/usb` 在没有任何设备声明它时退回根设备，空列表返回 `None`。重挂和跳转都靠这一条把「当前目录」翻译成「它所在的设备」。

## 三个会写总线的操作

| 函数 | D-Bus 动作 | 注意 |
| --- | --- | --- |
| `mount::mount(id)` | `Filesystem.Mount({})`，返回挂载点字符串 | 选项字典恒为空；失败把 `zbus::Error` 格式化成 `String` |
| `mount::unmount(id, force, eject)` | `Filesystem.Unmount({force?})` | `force` 时才插入 `force: true`；`Unmount` 的错误会向上返回 |
| 同上，`eject` 分支 | 读 `Block.Drive`，非空且不是 `/` 时对 `Drive.Eject({})` | **返回的 `Result` 被 `let _ =` 丢掉**：卸载成功就报成功，弹出失败不算失败 |

`proxy()` 与 `wire()` 是两个小助手：前者统一拼 `SERVICE`/对象路径/接口，后者把 `zbus::Error` 变成 `format!("{error}")`——整条链的错误类型统一是 `String`，正好能直接进 toast。

## 面板与按键

### keymap 一侧：`plugin gvfs` 族

面板的「打开」入口来自 keymap：`keys.rs` 的 `action_of` 认 `plugin <名字>`，`Some("mount")` 直接给 `DeviceDo::MountPick`（旧名字仍然能开面板），`Some("gvfs")` 交给 `gvfs_action`。

`gvfs_action` 只看 `run` 的**第 4 个词**（`split_whitespace().nth(3)`，也就是 `plugin gvfs --` 之后那个子命令），`--force` 之类的修饰词用 `run.contains` 嗅探：

```rust
fn gvfs_action(run: &str) -> Option<Action> {
	let what = run.split_whitespace().nth(3)?;

	Some(Action::Devices(match what {
		"select-then-mount" => DeviceDo::MountPick,
		"select-then-unmount" => DeviceDo::UnmountPick { force: run.contains("--force") },
		"remount-current-cwd-device" => DeviceDo::Remount,
		"jump-to-device" => DeviceDo::Jump,
		"jump-back-prev-cwd" => DeviceDo::PrevCwd,
		"add-mount" => DeviceDo::Uri("添加"),
		"edit-mount" => DeviceDo::Uri("编辑"),
		"remove-mount" => DeviceDo::Uri("移除"),
		_ => return None,
	}))
}
```

**改键位时要同步**：`keymap-default.toml` 只把 `M` 绑到 `plugin mount`（`on = "M"` / `run = "plugin mount"` / `desc = "挂载设备面板"`）；`select-then-mount`、`select-then-unmount --eject [--force]`、`remount-current-cwd-device`、`jump-to-device`、`jump-back-prev-cwd`、`add-mount`/`edit-mount`/`remove-mount` 这些拼写在默认表里并不存在，是留给用户 keymap 的入口。它们的解析由 `keys.rs` 的 `the_device_family_reads_its_runs` 单测钉住；一旦把子命令改名，键位与解析会一起失效（`gvfs_action` 返回 `None` 时整条 binding 被当作「本窗口不认识」，连帮助面板里也不显示）。

### 面板内一侧：`device_door` 的硬编码字母

面板**打开之后**的字母走的是另一套：`fuzzy_keys` 在 `FuzzyMode::Devices{..}` 下先试 `device_door(*key, modifiers.shift)`，命中就执行并 `continue`，不再落进输入框。

| 键 | `DeviceDoor` | 实际动作 |
| --- | --- | --- |
| `p` | `Mount` | 挂载所选设备（不跳转） |
| `m` | `MountAndJump` | 挂载后 `go(at)` |
| `R`（shift+r） | `Remount` | 卸载并重挂当前 cwd 所在设备 |
| `u` | `Unmount { force: false }` | 卸载并弹出 |
| `U`（shift+u） | `Unmount { force: true }` | 强制卸载并弹出 |
| `g` | `Jump` | 跳到当前 cwd 所在设备的挂载点 |
| `a` / `e` / `r` | `Uri("添加" / "编辑" / "移除")` | 只回一条 warn toast |

注意这张表**不在 keymap 里**：它是 `app.rs` 的 `device_door(key, shift)` 函数硬编码的，只在设备面板模式生效，`p`/`m`/`g` 这些字母在普通目录视图里仍是别的动作（`device_door` 对未列出的键返回 `None`，所以 `j` 仍然是在打过滤词）。改这一层要改 `app.rs` 与它的单测，而不是 TOML。面板底部两行提示（`DEVICE_HINT` / `DEVICE_HINT_UNMOUNT` / `DEVICE_HINT_URI`）是这些键的文字对照，改键要与它们一起改。

### 从行到动作

面板本身复用模糊面板：`device_panel(devices, unmount, force)` 把每个 `Device` 变成一条 `FuzzyItem`（`text`/`right` 来自 `device.row()`，`payload` 是 `FuzzyPayload::Device(id)`），然后 `fuzzy_open(FuzzyMode::Devices { unmount, force }, items)`。设备面板是**居中浮层**（宽 720）、最多 12 行，并比别的模式多一行提示（`extra_line`），因为 `DEVICE_HINT_URI` 需要第二行位置。

`Enter`（以及双击行）走 `fuzzy_enter` → `device_on(id, unmount, force, false)`：卸载模式下发 `Answer::Done(mount::unmount(id, force, true))`，挂载模式下发 `Answer::At(mount::mount(id))`。`device_on` 会先 `fuzzy_close()`（面板立刻消失），再起线程，再用 `DeviceDo` 记住「这一趟是什么」：

```rust
let do_ = if unmount { DeviceDo::UnmountPick { force } } else if jump { DeviceDo::MountPick } else { DeviceDo::MountHere };
```

`MountHere` 只可能由这条路径产生（keymap 永远不会给出它），它的语义是「挂上就行，别跳」；`MountPick` 则同时承担「打开列表」和「挂载并跳转」两个含义——两者不靠 `do_` 区分，而是靠回来的 `Answer` 变体区分（`Devices` 开面板，`At` 跳转）。

## 结果的落地：`device_poll` 的分派表

```rust
match (devices, do_) {
	(Answer::Devices(Ok(list)), do_) if list.is_empty() => { /* warn：没有可挂载设备 */ }
	(Answer::Devices(Ok(list)), DeviceDo::MountPick) => self.device_panel(list, false, false),
	(Answer::Devices(Ok(list)), DeviceDo::UnmountPick { force }) => self.device_panel(list, true, force),
	(Answer::Devices(Err(error)), _) => { /* err：设备列表读不到 */ }
	(Answer::At(Ok(at)), DeviceDo::MountHere) => { /* ok：已挂载到 … */ }
	(Answer::At(Ok(at)), _) => { /* ok toast 后 self.go(at) */ }
	(Answer::At(Err(e)) | Answer::Done(Err(e)), _) => { /* err：设备操作失败 */ }
	(Answer::Done(Ok(())), _) => { /* ok：设备已卸载 */ }
	(Answer::Devices(Ok(_)), _) => {}
}
```

读法上有三点值得记住：

- **空列表优先于模式**：`list.is_empty()` 的守卫写在 `MountPick` 分支之前，所以「没有可挂载设备」的 warn 会盖掉「打开一个空面板」，`do_` 在那里被显式 `let _ = do_` 忽略。
- **`MountHere` 与其它 `do_` 分家**：`MountHere` 只出 toast，其余（`MountPick`/`Remount`/`Jump`）在挂载成功后一律 `go(at)`。所以面板里按 `m` 会跳，用 `Enter` 挂载不会跳（尽管面板提示词写着「Enter 挂载并跳转」）。
- 每次落地之后 `ctx.request_repaint()`，下一帧就画新状态。

`remount` 与 `jump_to` 是 `app.rs` 顶层的两个自由函数，都在 worker 线程里跑，都以当前标签页路径（`self.tab().path()`，在起线程前就克隆好）为输入：

| 动作 | 步骤 | 失败文案 |
| --- | --- | --- |
| `Remount` | `mount::list()` → `device_of(cwd)` → 有挂载点则 `unmount(id, force=true, eject=false)` → `mount(id)` | `"{cwd} 不在任何设备上"` / `"{label} 没有挂载点"` |
| `Jump` | `mount::list()` → `device_of(cwd)` → 取 `mounts.first()` | 同上 |

两者都返回 `Answer::At`，因此走 `(Answer::At(Ok(at)), _)` 分支：toast 一句「已挂载到 …」再 `go(at)`。`Jump` 在 `go` 到同一个目录时是一次空跳——它不检查 `at` 是否等于 cwd，重复按 `g` 只是重复提示。

## 两个不建 job 的入口

`devices()` 里的 `match` 有两个分支**根本不起线程**：

- `DeviceDo::PrevCwd`：记下 `before = 当前路径`，`travel(true)` 走历史，若路径没变就 warn 一句「没有上一个目录」。它借的是 `Tab` 的 `Trail`，与设备无关，只是沿用了同一个 `gvfs` 动作族的名字（`jump-back-prev-cwd`）。
- `DeviceDo::Uri(what)`：立刻推一条 **warn** toast —— `"GVfs 远程 URI 的{what}暂不支持（handoff 留记）"`。这是明确的占位：`添加`/`编辑`/`移除` 三种远程挂载编辑都只有这句话，没有对话框、没有配置文件写入、没有 D-Bus 调用，`handoff 留记` 是源码里留给后续实现的标记。想要真正支持远程 URI，需要在这里补一条新的 `Answer` 变体或新 job，而不是在 `mount.rs` 里加东西。

## 测试与验证现状

`src/mount.rs` 的 `#[cfg(test)]` 用纯数据结构把 UI 依赖剥掉，四个单测正好覆盖上文四条规则：

- `the_badges_read_the_states_a_person_cares_about`：`Mounted` → `Ejectable` → `Mountable` → `None` 的整条降级链；
- `a_raw_block_becomes_a_row_when_there_is_somewhere_to_go`：无卷标时 label 取 node 末段、裸盘（`fs` 与 `mounts` 皆空）被过滤、只有 `fs` 的盘给出 `未挂载`；
- `the_list_orders_mounted_first_and_the_row_carries_its_facts`：排序形状 `home, root, UDISK` 与右栏包含 `fs`、`list::size`、`可弹出`、`未挂载`；
- `a_path_stands_on_its_longest_mount`：最长前缀、根设备兜底、空列表。

`src/app.rs` 的 `the_device_panels_doors_read_their_keys` 把 `device_door` 的九个键与两个「不该命中」（`j`、shift+`p`）钉住；`keys.rs` 的 `the_device_family_reads_its_runs` 钉住 `gvfs` 拼写表。

没有被测试覆盖的是真正的总线交互：`mount::list` / `mount` / `unmount` 一次都没在测试里跑过（需要真实 UDisks2 与硬件），仓库里也没有 `tests/` 目录。因此这一段的安全网只有「数据结构层 + 解析层」两级，D-Bus 调用形态的回归只能靠人工在真机上验证。

## 扩展点

- **新的设备动作**：在 `keys.rs` 的 `DeviceDo` 加变体，`gvfs_action` 加一个子命令词，`app.rs` 的 `devices()` 里决定要不要起线程、发哪种 `Answer`，`device_poll` 里加落地方案。
- **新的面板内按键**：`app.rs` 的 `DeviceDoor` + `device_door()` + 对应 `DEVICE_HINT*` 文案，三处同改；它与用户 keymap 无关。
- **改展示**：`mount.rs` 的 `badge`/`row`/`order` 是唯一入口，`device_panel` 只消费它们的返回值。`removable` 字段已在 `Device` 上备用。
