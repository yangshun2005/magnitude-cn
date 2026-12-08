# Magnitude CLI

请先从 [magnitude.dev](https://magnitude.dev) 安装 Magnitude 桌面应用。
该应用包含无头 CLI，并负责其更新。

打开一次应用，然后打开新终端：

```sh
magnitude --help
```

桌面安装程序会提供该命令。此启动器包为私有包，不发布到 npm。

此包运行随已安装桌面应用捆绑的 CLI。它不会安装独立引擎、下载其他 CLI，也不管理应用更新。如果应用缺失，命令会提示你到哪里下载。

启动器会查找 macOS、Windows 和 Linux 的标准桌面安装位置。如需自定义位置，请将 `MAGNITUDE_DESKTOP_PATH` 设置为 macOS 上的 `.app` 包，或 Windows 和 Linux 上的桌面可执行文件。