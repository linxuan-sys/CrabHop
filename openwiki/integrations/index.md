# 文件

- [桌面集成：MIME 猜测、.desktop 扫描与 mimeapps 账本](desktop-apps-and-mime.md) - mime.rs 如何用 shared-mime-info 的 globs2/subclasses/aliases 猜测类型并求闭包、desktop.rs 如何扫描解析 .desktop 并排序候选、mimeapps.list 的按 mtime 读取与只改一行的合并写，以及“打开方式”双区与默认程序/注册菜单项的落地路径。
- [设备与挂载面板（UDisks2 over zbus）](devices-and-mounts.md) - mount.rs 如何用 zbus 阻塞 API 在后台线程枚举 UDisks2 设备与挂载点、Device 的 badge/排序/行文本规则与过滤条件，以及 App 的 DeviceJob/Answer 通道如何把结果落成面板、挂载/卸载/重挂/跳转与上一个目录，并说明不调外部命令与远程 URI 占位行为。
