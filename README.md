# HyperModes

为 Xiaomi HyperOS 4 提供原生风格的模式与自动化。支持模式切换、系统时钟就寝联动、锁屏样式和自动化编辑。

## 安装

1. 从本仓库的 [Releases](https://github.com/Xposed-Modules-Repo/io.github.ericfl1998.hypermodes/releases) 安装 HyperModes APK。需要 HyperOS 4（Android 17+）和支持 libxposed API 101 的 LSPosed。
2. 在 LSPosed 中启用 HyperModes，并按管理器推荐的作用域勾选。重启后从 LSPosed 打开设置。

## 从 4.0.0 迁移

本仓库的应用 ID 为 `io.github.ericfl1998.hypermodes`。Android 会将其识别为独立应用。先备份需要保留的数据，并在旧模块里关闭正在运行的模式。停用旧模块后，再启用新模块并重新勾选作用域。

## 源码和反馈

[HyperModes 源码与反馈](https://github.com/EricFL1998/HyperModes) · Apache-2.0
