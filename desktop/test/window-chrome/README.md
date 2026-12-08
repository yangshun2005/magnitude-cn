# 原生窗口验收

用 Node 运行 `acceptance.mjs`，并设置以下环境变量：

- `PLAYWRIGHT_MODULE`：Playwright `index.mjs` 的绝对路径。
- `MAGNITUDE_TEST_APP`：打包后的 Electron 可执行文件。Linux 上使用已安装的启动器，或使用保留安装租约并指向测试可执行文件的测试副本启动器。
- `CHROME_EVIDENCE`：存放截图和 JSON 结果的目录。
- Windows：`NATIVE_CHROME_SCRIPT` 指向 `windows-hit-test.ps1`，用于在当前显示缩放下验证原生标题栏和最大化命中目标。
- 可选 `CHROME_MANUAL_CHECK=1`：自动检查后保留测试窗口一分钟。

运行器在端口 11279 上使用独立的临时 Magnitude 配置。它验证导航、原生控件几何、外观、最小化/还原、最大化/还原、全屏、最小尺寸布局，以及关闭隐藏/重新打开行为。Linux 需要 X11 会话和 `xprop`；发行版检查可在带真实窗口管理器的 Xvfb 中运行。它不验证模型推理，也不声称覆盖 Wayland。渲染页面截图不含原生控件；`*-native.png` 截图包含 Windows 控件，但 Linux 窗口截图可能不含外围窗口管理器边框（通过 `_NET_FRAME_EXTENTS` 单独检查）。

使用桌面包中的常规 Electron 构建。手动构建 bundle 时，保留包的 ES 模块主入口和 `.mjs` 预加载格式。保留该平台专用的原生二进制文件和服务资源；不要将 macOS 二进制文件复制到 Windows 或 Linux 测试包中。