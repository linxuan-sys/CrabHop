# 文件

- [App 状态模型与单帧循环](app-state-and-frame.md) - CrabHop 中 App/Tab/View/Trail/ParentView/Scroll 的状态形状与不变量，以及 App::frame 固定的阶段顺序（输入→Job poll→视图重建→绘制→回放/截图）与在回收站标签页中把 Action 改道到 bin_* 的机制。
- [系统全景与模块分工](overview.md) - CrabHop 单二进制的启动三分支（无头 harness / 桌面注册 / eframe 窗口）、App 与各模块对状态和文件系统副作用的所有权边界，以及统一的「UI 线程 ← mpsc Job ← 后台线程」模式与依赖上的四条硬约束。
- [自绘管线：分栏、行、令牌与预览排版](rendering-and-layout.md) - CrabHop 整帧绘制的分层顺序与几何来源：chrome.rs 的三列计算与拖拽限位、tokens.rs 的颜色/字号令牌、list.rs 的图标与事实列、preview/rows.rs 的文档行模型、scroll.rs 的缓动，以及这些纯函数如何被 App::draw 组合成一帧。
