# 文件

- [构建、打包与发布流水线](build-and-release.md) - CrabHop 的构建前提（PDFium 静态链接的三方契约与链接组必需性）、release profile 的四个设定及其对错误处理的影响、make-tarball.sh 的单顶层目录布局、release.sh 的六步发版顺序，以及 install.sh / npm postinstall / Arch 包共同维护的同一份桌面资产。
- [命令行面板、Shell 作业与补全历史](command-line-and-shell.md) - CrabHop 的冒号命令行与 shell.rs 的进程组执行/取消、Outcome 到 Output 面板的映射、complete.rs 的 token 路径补全、open.rs 的打开方式历史与 PATH 候选，以及这些作业如何进入状态栏 busy 进度与 state 目录里的历史文件。
- [配置、主题热重载与 XDG 目录约定](configuration-and-theme.md) - CrabHop 的配置文件与状态文件落在哪里（XDG_CONFIG_HOME/XDG_DATA_HOME/XDG_CACHE_HOME 及 HOME 回退、测试覆盖钩子）、config.toml 的三列比例与非法值回退、theme.toml 的 [colors]/[font] 解析与错误容忍，以及 theme.toml 保存后经 notify 与 theme_poll 热重载的完整链路。
- [索引侧边栏：书签、frecency 与模糊检索](index-and-frecency.md) - book.rs 的书签持久化与按路径去重、frecency.rs 的 14 天半衰期打分与 500 条上限降级、fuzzy.rs 的 nucleo 匹配与 200 命中上限，以及索引面板三区（索引/高频/最近）如何合并去重、Del 删除与 Ctrl+S 保存如何经 Undo 还原、query_enter 如何先当路径再当搜索。
