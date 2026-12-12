---
type: operations
title: 构建、打包与发布流水线
description: CrabHop 的构建前提（PDFium 静态链接的三方契约与链接组必需性）、release profile 的四个设定及其对错误处理的影响、make-tarball.sh 的单顶层目录布局、release.sh 的六步发版顺序，以及 install.sh / npm postinstall / Arch 包共同维护的同一份桌面资产。
tags: [build, packaging, release, pdfium, static-linking, npm, arch, desktop-entry]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T09:22:58.504Z
sources:
  - id: openwiki-source-4905fab56ecf9fa5e1ebbf3f
    resource: repo://.cargo/config.toml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-36f054f1f38f2197a6af5bca
    resource: repo://build.rs
  - id: openwiki-source-651d1fb6c9e49916a916ab51
    resource: repo://Cargo.toml
  - id: openwiki-source-81d57809e39c9d9139416c9e
    resource: repo://examples/make-icons.rs
  - id: openwiki-source-5cbeb56b4ff00e665802d0ad
    resource: repo://packaging/arch-bin/PKGBUILD
  - id: openwiki-source-c909643e4ac6a14f500d178e
    resource: repo://packaging/arch/PKGBUILD
  - id: openwiki-source-edcd3cae227024b7371f837e
    resource: repo://packaging/npm/.gitignore
  - id: openwiki-source-d74ec215a4671706a7938957
    resource: repo://packaging/npm/bin/crabhop.js
  - id: openwiki-source-079314681d5c162523a71f27
    resource: repo://packaging/npm/bin/desktop.js
  - id: openwiki-source-37d4d8d3917a17bf45922fa4
    resource: repo://packaging/npm/package.json
  - id: openwiki-source-5104e4eaed52ff784a3e9f8f
    resource: repo://packaging/npm/platform-linux-x64/package.json
  - id: openwiki-source-3c37763a467a9f7e3cba8138
    resource: repo://packaging/npm/prepare.sh
  - id: openwiki-source-8ed16901c90d28c7f14f76b0
    resource: repo://scripts/fetch-pdfium.sh
  - id: openwiki-source-f67ccd6238b9d912c309c7c5
    resource: repo://scripts/install.sh
  - id: openwiki-source-fcf6a0518e0b7c27268e879e
    resource: repo://scripts/make-tarball.sh
  - id: openwiki-source-76478c25db28b99104e23105
    resource: repo://scripts/release.sh
  - id: openwiki-source-a2407c8a7cc2bb874caf2786
    resource: repo://scripts/uninstall.sh
  - id: openwiki-source-9fec9d1af408501c9c455161
    resource: repo://src/app.rs
  - id: openwiki-source-110df0656f4351bfc141eb80
    resource: repo://src/desktop.rs
  - id: openwiki-source-b55a21a31ede1b56cd31a6a6
    resource: repo://src/main.rs
  - id: openwiki-source-436681614d44c8a1244a8cb2
    resource: repo://src/preview.rs
  - id: openwiki-source-0bfc8229af0813fb36d19dce
    resource: repo://src/preview/pdf.rs
  - id: openwiki-source-fafea069ae3a423066804d88
    resource: repo://src/preview/thumb.rs
generated: { by: "openwiki/0.9.0", at: "2026-12-08T09:22:58.504Z" }
---

# 构建、打包与发布流水线

这篇只讲**当前脚本与清单的契约**：构建要满足什么前提、`cargo build --release` 的产物长什么样、一个 tar.xz 里必须有什么、发版时哪一步必须在哪一步之前。发版历史不在这里。

一句话概括三条产物的关系：`cargo build --release` 产出一个二进制；`scripts/make-tarball.sh` 把这个二进制和一堆桌面资产打成**单顶层目录**的安装包；`scripts/release.sh` 按固定顺序改 npm 版本、打 tag、上传 release、发两个 npm 包。三个安装入口（安装包、npm、Arch）装的是同一份资产，改一处必须同步其余。

## 一、构建前提：PDFium 是静态链接进来的

CrabHop 的 PDF 预览不是调用外部程序，也不是加载 `.so`——`libpdfium.a` 被**静态链接进二进制**。这带来一个硬性的构建前提：编译前，库必须已经躺在磁盘上。

### 一个位置，三处读取

库只有一个合法位置：`libs/pdfium/lib`，由 `scripts/fetch-pdfium.sh` 放进去，`.gitignore` 忽略整个 `libs/`。三处靠同一个环境变量找到它：

| 消费者 | 怎么用 |
| --- | --- |
| `.cargo/config.toml` | `[env]` 段把 `PDFIUM_STATIC_LIB_PATH` 设成 `libs/pdfium/lib`，且 `relative = true`——路径相对这个文件本身，不相对调用者的 cwd |
| `build.rs` | 读同一个变量，发 `cargo:rustc-link-search=native=`、三条 `cargo:rustc-link-lib=static=`，以及链接组 |
| `pdfium-render`（`static` feature） | `Cargo.toml` 把这条链写清了：crate 绑定的是 `build.rs` 链接进来的那份静态库，相关变量就是 `PDFIUM_STATIC_LIB_PATH`。运行期走 `Pdfium::bind_to_statically_linked_library()`——绑定进程内已有的符号，不再去找 `.so` |

也就是说这个变量同时决定了**链接期去哪个目录找归档**和**运行期绑定的到底是哪份库**，`.cargo/config.toml` 是让两者都不必额外配置的那一层。

因为 cargo 只在**crate 自己的目录**读 `.cargo/config.toml`，凡是「从别处发起构建」的调用者都得自己把变量递过去：`tools/run-crabhop.sh` 在 `cd` 之前 `export`，`packaging/arch/PKGBUILD` 的 `build()` 与 `check()` 也各自 `export` 一次。这不是冗余，是让构建「站在哪里都一样」的必要条件。

### 链接组是必需的，不是优化

`build.rs` 先按常规发三条 `rustc-link-lib=static=`（`pdfium`、`c++`、`c++abi`），然后**再发一遍**，这次包在 `-Wl,--start-group` / `-Wl,--end-group` 里：

```
cargo:rustc-link-arg=-Wl,--start-group
cargo:rustc-link-arg=-lpdfium
cargo:rustc-link-arg=-lc++
cargo:rustc-link-arg=-lc++abi
cargo:rustc-link-arg=-Wl,--end-group
```

原因写在 `build.rs` 的头注释里：静态归档只解析**扫描到它时已经见过**的符号，而其他链接参数的到达顺序不归我们承诺。`libpdfium.a` 引用 libc++ 的符号，libc++ 又可能回头引用 pdfium 侧的东西；三者不在一个组里，链接结果就取决于命令行顺序，症状是随机出现的未定义符号。改这段代码时不要「简化」掉任何一半——前半段给 cargo 记账，后半段给链接器分组。

### 变量未设：警告，不是错误

`PDFIUM_STATIC_LIB_PATH` 缺失时 `build.rs` 只发一条 `cargo:warning`（原文：PDF pages will not render），然后**直接 `return`**——它不产生任何 `rustc-link-*` 指令，也绝不 `panic!` 或让构建脚本以非零码退出。也就是说**这个脚本从不因为缺库而失败**。第二种情况更晚：变量在、但目录里没有 `libpdfium.a`，脚本只警告并提示去跑 `scripts/fetch-pdfium.sh`，**仍然照发全部链接指令**，于是问题推迟到链接器。

这是刻意的宽松：编译不该因为一个可选能力而失败。但后果必须记住——**没有库就没有 PDF 页面渲染**。运行时的表现是一条完整的回退链：

```mermaid
flowchart TD
    Warm["preview::warm_pdf() 首次调用"] --> Bind{"Pdfium::bind_to_statically_linked_library()"}
    Bind -->|"成功"| Ready["pdfium 可用：render 出页面位图"]
    Bind -->|"失败"| NoLib["stderr 一行：pdfium 不可用，PDF 回退到文本"]
    Ready -->|"render 返回 None"| Extract["Pdf::extract 抽首页文本"]
    NoLib --> Extract
    Extract -->|"也失败"| FailNote["NOTE_FAILED：PDF 已加密或损坏"]
```

图：PDF 预览的三层回退——静态库缺失时不是崩溃，而是从「渲染」降级到「抽文本」再降级到一条提示。

绑定结果存在 `OnceLock` 里，所以整个进程只尝试一次；`App::with_context` 会调一次 `preview::warm_pdf()`，让首次预览不必等绑定。**因此「构建时少了条警告」和「PDF 预览整体失效」是同一件事。**

### fetch-pdfium.sh 的固定 sha256

脚本把上游 release 资产当作唯一来源，用**写死在脚本里的 sha256** 兜住镜像风险：

- `SHA256=13908bb2…b18eb`、`REF=chromium/7809`，URL 指向 `kognitos/pdfium-static` 的 `chromium%2F7809` 资产；
- 先试 `gh-proxy.com` 镜像，失败再回源到 github.com——**镜像只是同一批字节的搬运工，哈希才是接受它的理由**；
- 下载后 `sha256sum -c` 校验，**只有校验通过才解包**；
- 幂等：`libs/pdfium/.sha256` 内容与常量相同就直接退出，不重复下载；
- 解包后把哈希写进 `.sha256`，并打印 `libs/pdfium/VERSION`（当前是 Chromium 149.0.7809.0）。

升级 PDFium 是**同时改三处**的动作：`fetch-pdfium.sh` 的 `SHA256`/`URL`/`REF`、`packaging/arch/PKGBUILD` 的 `source` 与 `sha256sums` 第二项，以及 `Cargo.toml` 里 `pdfium-render` 的版本 feature（当前是 `pdfium_7763`）。前两处必须逐字节一致，否则源码包会在 `prepare()` 阶段就撞上哈希不匹配。三处的版本标识目前并不字面统一：tarball 的 `REF` 是 `chromium/7809`、解包后的 `VERSION` 报 `149.0.7809.0`，而 crate feature 写的是 `pdfium_7763`——换库时要一并确认 `pdfium-render` 支持这份头文件，否则症状会推迟到链接期或运行时的符号解析。

## 二、release profile：四个设定，两个心智模型变化

```toml
[profile.dev]
debug = "line-tables-only"

[profile.release]
codegen-units = 1
lto           = true
panic         = "abort"
strip         = true
```

- **`codegen-units = 1` + `lto = true`**：最大化内联与跨 crate 优化的同时，把发布构建变成**分钟级**的操作。任何「先 release 跑一下看看」的调试习惯都要改成 dev 迭代；`release.sh` 的第一步就是这条命令，所以发版是慢的，这不是异常。
- **`panic = "abort"`**：发布二进制里 panic 直接终止进程，**没有 unwind**。这直接改变了错误处理的心智模型：源码里那些 `catch_unwind` 在发布版里形同虚设——`preview::pdf::Pdf::extract` 用 `std::panic::catch_unwind` 包住 `pdf-extract`，本意是「第三方解析器炸了也别带走窗口」，但 `panic = "abort"` 下这层网兜不住。**新增依赖 panic 恢复的代码之前，先确认它是否只需要在 dev/test 里成立。** 注意 cargo 对 test/bench 目标会忽略 profile 里的 `panic` 设定，所以 `cargo test --release --locked`（`packaging/arch/PKGBUILD` 的 `check()`）仍在 unwind 语义下跑，`catch_unwind` 那类测试通过并不代表发布版行为相同。
- **`strip = true`**：发布二进制不带符号表，崩溃现场既没有 unwind 也没有可符号化的回溯。线上问题的定位手段是 stderr 上的那一行 `eprintln!` 与 `CRABHOP_TIMING` 之类的运行时诊断，而不是 core dump 后 `addr2line`。
- **`[profile.dev] debug = "line-tables-only"`**：dev 构建只留行号表，回溯能指到源码行，但不保留完整 DWARF——这是开发期可调试性与编译速度之间的取舍。

## 三、打包：make-tarball.sh 的布局契约

`scripts/make-tarball.sh` 只有一个职责：把「陌生人装机需要的一切」平铺进**一个顶层目录**，再压成 tar.xz。

### 单顶层目录是硬约束

```sh
root="$stage/crabhop-$version"
...
tar -C "$stage" -cJf "$out" "crabhop-$version"
```

tar 只打包 `crabhop-$version` 这一个条目。理由是运维性的：**解包绝不能把文件撒进用户当前所在的目录**。改动这个脚本时，任何让根条目变成多个或变成 `.` 的改法都是回归。

### 内容清单（与安装脚本的隐式契约）

| 条目 | 谁需要它 |
| --- | --- |
| `crabhop` | 二进制本体 |
| `install.sh` / `uninstall.sh` | 安装包自带的装机与卸载入口 |
| `crabhop.desktop` | 菜单项源文件，`install.sh` 复制到 `applications/` |
| `icon.png` | 原始图标（`assets/icons/crabhop.png`），给不认 hicolor 的场合 |
| `hicolor/{512x512,256x256,128x128}/apps/crabhop.png` | 三档主题图标 |
| `config.example.toml`、`theme.toml.example`、`keymap-default.toml` | 用户示例配置的源；后两项由 `install.sh` 复制进 `~/.config/crabhop`，`config.example.toml` 只是随包附带的参考（`install.sh` 自己用 heredoc 写 `config.toml`） |
| `LICENSE`、`NOTICE`、`LICENSE-ICONS`、`LICENSE-MapleMono.txt` | 四份许可与署名 |

`install.sh` 的探测是分层的，但**全部相对于脚本自身所在目录**（`here=$(CDPATH= cd -- "$(dirname -- "$0")" && pwd)`）：二进制先找 `$here/crabhop`，再找 `$here/target/release/crabhop`；`icon` 先 `icon.png` 再 `assets/icons/crabhop.png`；`.desktop` 先 `crabhop.desktop` 再 `packaging/crabhop.desktop`；两份示例配置先 `$here/<name>` 再 `$here/packaging/<name>`。注意这些回退路径描述的是「脚本位于仓库根」时的布局，而脚本在仓库里住在 `scripts/` 下——所以**安装包根目录是它唯一开箱即用的位置**，在仓库里得先把脚本连同这些路径一起放到根上。四份许可更严格：只认 `$here/$name`，连回退都没有。这张表因此既是打包清单，也是安装脚本的输入契约——增删一项要同时看 `make-tarball.sh` 与 `install.sh`。

### 版本号来自环境变量，不来自 Cargo.toml

```sh
version=${CRABHOP_VERSION:-1.0.3}
```

`make-tarball.sh` 不读 `Cargo.toml` 的 `package.version`，只看 `CRABHOP_VERSION`，缺省值是脚本里写死的 `1.0.3`。这是一个**必须靠调用方兜住**的耦合点：`release.sh` 显式传 `CRABHOP_VERSION="$version"`，所以流水线里不会错；手动跑 `make-tarball.sh` 而不设变量，就会得到一个版本号与二进制内容无关的包。要发版请走 `release.sh`，不要直接调打包脚本。

### 版本号有四个账本，互不自动同步

发版流程里被脚本自动改写的只有**两个 npm 包的版本号**（第 2 步）和**安装包文件名 / tag**（同一个命令行参数）。其余两个账本要人记着：

| 账本 | 谁写 | 是否被 `release.sh` 改 |
| --- | --- | --- |
| npm `crabhop` / `crabhop-linux-x64` 的 `version` 与 `optionalDependencies` | `release.sh` 的内联 node 脚本 | 是 |
| 安装包文件名与 tag 的 `$version` | `release.sh` 的命令行参数 | 是（同一个参数） |
| `Cargo.toml` 的 `package.version` | 手工 | **否** |
| 两个 PKGBUILD 的 `pkgver` / `sha256sums` | 手工 | **否** |

`Cargo.toml` 的版本号并非无关紧要：`src/preview/thumb.rs` 用 `concat!("crabhop-", env!("CARGO_PKG_VERSION"))` 拼出 freedesktop 缩略图缓存里的子目录名，所以改它会让**旧缓存目录整体失效**（等价于清一次缓存），这是可以接受但要知道的副作用。而 `crabhop-bin` 的 `pkgver` 与 `sha256sums` 只能靠人从 `make-tarball.sh` 的 `sha256sum` 输出抄——**这是整条流水线里唯一没有自动化的同步点**，也是「release 上传完了但 AUR 包还是旧哈希」这类事故的唯一来源。

## 四、发布：release.sh 的六步顺序

`scripts/release.sh <version>` 是一条命令的完整发版流程。步骤编号直接打在输出里（`== 1/6 …`），顺序不可调换：

```mermaid
flowchart TD
    S1["1/6 cargo build --release"] --> S2["2/6 改两个 npm 包版本并跑 prepare.sh"]
    S2 --> S3["3/6 make-tarball.sh 单顶层目录 crabhop-VERSION"]
    C1["crabhop 二进制"] --> S3
    C2["install.sh 与 uninstall.sh"] --> S3
    C3["crabhop.desktop、icon.png、hicolor 三档 PNG"] --> S3
    C4["config.example.toml、theme.toml.example、keymap-default.toml"] --> S3
    C5["LICENSE、NOTICE、LICENSE-ICONS、LICENSE-MapleMono.txt"] --> S3
    S3 --> A["target/crabhop-VERSION-linux-x86_64.tar.xz"]
    A --> S4["4/6 commit、push main、tag -f v VERSION"]
    S4 --> S5["5/6 建 GitHub Release 并上传 tar.xz"]
    S5 --> S6["6/6 npm login、publish crabhop-linux-x64、publish crabhop"]
```

图：`release.sh` 的六步；左侧五组内容是第 3 步必须装进包里的东西。

各步的契约与不可调换的理由：

1. **编译**：`cargo build --release`，无 `--locked`（那是 PKGBUILD 的选择）。这一步产出 `target/release/crabhop`，后面第 2、3 步都依赖它存在。
2. **改 npm 版本号**：一个内联 node 脚本同时改 `packaging/npm/package.json` 与 `packaging/npm/platform-linux-x64/package.json` 的 `version`，并把主包的 `optionalDependencies["crabhop-linux-x64"]` 对齐到同一版本。随后跑 `sh packaging/npm/prepare.sh`。**必须在第 3、4 步之前**，因为第 4 步的 commit 要把这些改动一起带走；也要在发布 npm 之前，否则两个包的版本会互相错位。
3. **打安装包**：`CRABHOP_VERSION="$version" sh scripts/make-tarball.sh "target/crabhop-$version-linux-x86_64.tar.xz"`——显式传版本，覆盖脚本里那个 `1.0.3` 缺省值。
4. **提交并推送**：`git add -A packaging scripts README.md`（范围刻意收窄），`git commit -m "release: $version"`（没有改动时打印一行继续），`git push origin main`，然后 `git tag -f "v$version"` + `git push -f origin "v$version"`。**tag 用 `-f`**：允许在同一版本号上重发，代价是远端 tag 会被覆盖，这是脚本明示的行为而不是意外。
5. **GitHub Release**：`GITHUB_TOKEN` 缺失时先尝试 `gh auth token` 借一个，仍缺则直接报错退出。随后 `POST /releases` 建 release，再用 `curl --data-binary` 上传 `target/crabhop-$version-linux-x86_64.tar.xz`（`--http1.1 --retry 3`）。这一步是 `packaging/arch-bin/PKGBUILD` 的 `source` 所指向的 URL，**没有 release 就没有预编译包可装**。
6. **发 npm**：`npm login --registry=https://registry.npmjs.org`（会弹浏览器授权一次），然后**先发 `crabhop-linux-x64`，再发 `crabhop`**。顺序是有意义的：主包的 `optionalDependencies` 指向 platform 包的同版本，platform 包先落地才能保证安装时解析得到。两个 `npm publish` 都显式带 `--registry`，因为 `~/.npmrc` 里的镜像源发不了 npmjs 的包。

`prepare.sh`（第 2 步的一部分）把产物铺进两个 npm 包：`target/release/crabhop` → `platform-linux-x64/bin/crabhop`；`packaging/crabhop.desktop` → `share/crabhop.desktop`；三档 hicolor PNG → `share/icons/{128x128,256x256,512x512}/crabhop.png`。它写出的两个目录（`platform-linux-x64/bin/`、`share/`）都在 `packaging/npm/.gitignore` 里，**二进制与桌面资产副本都不进 git**，每次发布重新生成；`prepare.sh` 开头那句 `[ -x "$bin" ]` 检查会让「忘了先编译」直接失败。

### 两个 npm 包的分工

主包 `crabhop` 自己**不带二进制**：`bin` 映射到 `bin/crabhop.js`，这个启动器用 `require.resolve("crabhop-linux-x64/package.json")` 找到平台包里的 `bin/crabhop`，再 `spawn` 并把 stdio 继承过去，退出时把子进程的退出码（或它收到的信号）原样传给调用者。找不到平台包就报「目前只有 linux x64」并 `exit(1)`。平台包 `crabhop-linux-x64` 用 `os: ["linux"]` + `cpu: ["x64"]` 声明自己只在那个平台被选装，`files` 只有 `bin/`——这是 `optionalDependencies` 机制成立的前提：平台不匹配时 npm 跳过它，主包仍在，只是启动时明确报错而不是装出一个跑不起来的二进制。

## 五、三条安装路径，同一份资产

用户能装到 CrabHop 的路有三条，它们装的东西必须一致：

| 路径 | 谁在装 | 落到哪里 | 失败时的兜底 |
| --- | --- | --- | --- |
| 安装包 `./install.sh` | `make-tarball.sh` 随包携带 | `~/.local/bin`、`$XDG_DATA_HOME/applications`、`icons/hicolor/…`、`licenses/crabhop` | 缺图标或 `.desktop` 就**明确拒绝**并提示「这看起来是裸二进制」 |
| npm `postinstall` | `packaging/npm/bin/desktop.js install` | root → `/usr/local/share`；普通用户 → `$XDG_DATA_HOME` 或 `~/.local/share` | 任何异常只 `console.warn`，因为首次启动的 `desktop::register()` 会补注册 |
| Arch `PKGBUILD` | pacman（源码包 `crabhop` 或预编译 `crabhop-bin`） | `/usr/bin`、`/usr/share/applications`、`/usr/share/icons/hicolor/…`、`/usr/share/licenses/$pkgname` | 无兜底：pacman 记账，`-R` 时片甲不留 |

### 共享资产清单

一份源文件，五类落点。改任何一处都必须同步其余：

| 资产 | 仓库内唯一源 | 谁把它搬到哪里 |
| --- | --- | --- |
| 桌面入口 | `packaging/crabhop.desktop` | ①`make-tarball.sh` 复制成包根的 `crabhop.desktop`；②`install.sh` 装到 `$XDG_DATA_HOME/applications`；③`prepare.sh` 复制成 `packaging/npm/share/crabhop.desktop`，再由 `desktop.js` 装到 `applications/`；④两个 PKGBUILD 的 `install -Dm644`；⑤`src/desktop.rs` 的 `include_str!` |
| 三档图标 | `assets/icons/hicolor/{512x512,256x256,128x128}/apps/crabhop.png` | 同样的五处（`make-tarball.sh` 复制成 `hicolor/…`、`install.sh` 装进用户主题、`prepare.sh` → `share/icons/<size>/crabhop.png`、两个 PKGBUILD、`desktop.rs` 的三条 `include_bytes!`） |
| 原始图标 | `assets/icons/crabhop.png` | `make-tarball.sh` 复制成包根的 `icon.png`；`install.sh` 在 `icon.png` 缺失时回退到它 |
| 许可与署名 | `LICENSE`、`NOTICE`、`LICENSE-ICONS`、`assets/fonts/LICENSE-MapleMono.txt` | 安装包的根目录（Maple 那份改名为 `LICENSE-MapleMono.txt`）、两个 PKGBUILD 的 `licenses/$pkgname`。**npm 包不含许可**：主包 `files` 只列 `bin/` 与 `share/` |
| 示例配置 | `packaging/config.example.toml`、`packaging/theme.toml.example`、`keymap-default.toml` | 安装包根目录；`install.sh` 另把后两项复制成用户的 `theme.toml` 与 `keymap.toml.example`（`config.toml` 由 heredoc 直接写，见[配置与主题](configuration-and-theme.md)） |

**第五个落点最容易被忽略**：`src/desktop.rs` 用 `include_str!("../packaging/crabhop.desktop")` 和三条 `include_bytes!("../assets/icons/hicolor/…")` 把它们编进了二进制，作为「首次启动补注册」的内嵌数据源。所以改 `.desktop` 或换图标之后，**必须重新编译**，否则从源码构建的用户第一次启动写出去的仍是旧菜单项。（`src/main.rs` 还单独 `include_bytes!` 了 256px 那档作为窗口图标，并有单测断言它解出 256×256 RGBA——换图标尺寸时这个断言会先响。）

### 图标是生成物，不是手绘的三份

`examples/make-icons.rs`（`cargo run --release --example make-icons`）从 `assets/icons/crabhop.png` 生成 hicolor 三档：先在源图自身分辨率上把四角按半径 `0.2 × 边长` 清成透明（一像素羽化，避免锯齿），再用 Lanczos3 缩到 512/256/128。**产物是入库的**，这个 example 只是「怎么做的」与「源图变了怎么再做一次」。纯 Rust，用项目自己的 `image` 依赖，打包机不需要 ImageMagick。

注意它**会把圆角化后的原图写回 `assets/icons/crabhop.png`**——所以重复运行是幂等的（圆角已在外侧，再切一次无变化），但源图若被替换成一张新的方图，重跑一次就同时更新了源图与三档产物。

### Arch 的两个包

- `packaging/arch/PKGBUILD`（`crabhop`，源码编译）：`makedepends=('cargo' 'rust')`；`source` 两项——GitHub 上 `v$pkgver` 的源码 tarball 与**和 `fetch-pdfium.sh` 完全相同的 pdfium tarball（同一个 sha256）**；`prepare()` 把它解到 `libs/pdfium`，于是 `build()` 期间不需要网络；`build()` 与 `check()` 都显式 `export PDFIUM_STATIC_LIB_PATH="$PWD/libs/pdfium/lib"`，并各自带 `--locked`；`check()` 跑的是 `cargo test --release --locked`。
- `packaging/arch-bin/PKGBUILD`（`crabhop-bin`，预编译孪生）：`source` 直接是 `releases/download/v$pkgver/crabhop-$pkgver-linux-x86_64.tar.xz`，`package()` 从解开的单顶层目录里取二进制、`.desktop`、三档图标与四份许可；`provides=('crabhop')` + `conflicts=('crabhop')` 与源码包互斥。

两个包都只声明 `arch=('x86_64')`，理由写在源码包注释里：钉住的 PDFium tarball 就是 linux-x64，aarch64 需要自己的一份 fetch 和一条自己的 `sha256sums`。运行时依赖（`libx11`、`wayland`、`libglvnd`、`vulkan-icd-loader`、`vulkan-driver` 等）是 dlopen 的加载目标而非链接期依赖，两个包保持一致。

**`crabhop-bin` 的 `sha256sums` 与 `pkgver` 需要每次发版手工更新**：它引用的是第 5 步上传的那个 tar.xz，哈希只能从 `make-tarball.sh` 末尾打印的 `sha256sum` 抄。这是流水线里唯一没有自动化的同步点。

## 六、失败语义与运维要点

- **发布构建要显式验证 PDFium 确实链接进去了**：`build.rs` 缺库时只警告不失败（见第一节），所以「CI 绿了但发出去的包没有 PDF 预览」是可能发生的。发布前最快的检查是启动一次并看 stderr 有没有 `crabhop: pdfium is bound`——有这行才算链接成功。
- **`install.sh` 会删掉自己的安装现场**：装完后它扫描 `../crabhop-*-linux-*.tar.xz`，能 `gio trash` 就进回收站，否则 `rm -f`；若所在目录不是 git 仓库（即从 tarball 解出来的），还会 `rm -rf` 整个解压目录。**在源码树里跑不会触发第二段**（`[ ! -d "$here/.git" ]` 拦住）。
- **卸载只撤安装物，不碰用户状态**：`uninstall.sh` 只删 `~/.local/bin/crabhop`、`applications/crabhop.desktop`、三档图标与 `licenses/crabhop`，然后刷新缓存；`~/.config/crabhop`、`~/.local/share/crabhop`、`~/.cache/crabhop` 明确保留。npm 侧同理，`preuninstall` 会同时扫 `/usr/local/share` 与用户数据目录，**只删自己的文件**，空目录顺手收，非空不动。
- **npm 脚本永不阻断安装**：`desktop.js` 在非 Linux 上直接 `exit(0)`，整体包在 `try/catch` 里，失败只 warn——因为首次启动的 `desktop::register()` 会补。反过来，这意味着 `npm i -g` 之后菜单项缺失不是安装失败，而是「下次启动会补」。
- **配置示例只在缺失时写**：`install.sh` 生成 `config.toml`（三列比例 1:4:3），并把 `theme.toml.example` → `theme.toml`、`keymap-default.toml` → `keymap.toml.example` 复制进 `~/.config/crabhop`，**已存在一律不动**。用户文件的语义见[配置与主题](configuration-and-theme.md)。

## 相关页面

- [系统全景与模块分工](../architecture/overview.md)：`main()` 的三条启动分支，以及 `desktop::register()` 在启动顺序里的位置（它是三条安装路径的共同兜底）。
- [桌面入口、MIME 与打开方式](../integrations/desktop-apps-and-mime.md)：`.desktop` 的内容契约、`mimeapps.list` 的读法，以及 `register()` 的幂等语义。
- [配置与主题](configuration-and-theme.md)：安装脚本投放到 `~/.config/crabhop` 的三份示例如何被读取、覆盖与热重载。
- [无头回放测试架与测试策略](../testing/headless-harness-and-tests.md)：`cargo test --release --locked` 在 PKGBUILD 的 `check()` 里意味着什么，以及 `panic = "abort"` 与测试 profile 的差异。
