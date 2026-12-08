# Magnitude for Pi

在本地模型上运行 Pi。免费、私密、离线。

Magnitude 为你的硬件运行最佳本地模型，接入你已在使用的 agent。它会分析你的机器，推荐适配的模型，然后下载、调优并运行它们。

## 开始使用

安装 Magnitude 桌面应用。在 Discover 中下载模型，然后在 Connections 中连接 Pi。
重启 Pi，用 `/model` 选择 Magnitude 模型。普通连接会配置模型并安装 Magnitude skill；不会安装或依赖此扩展。

## 本地扩展开发

此目录包含可选的 Pi 扩展源码。该包为私有，不发布到 npm。在已配置的 Magnitude 开发检出中，运行 `bun dev:pi` 开发该扩展。下文中的扩展功能和斜杠命令适用于该开发环境。

需要 Pi 0.83.0 或更高版本。请在与 Pi 相同的图形用户会话中使用受支持的 Magnitude 桌面安装。
安装和下载模型需要联网；之后可离线工作。

## 为什么选择 Magnitude？

- **免费运行：** 无 token 费用、API 密钥或速率限制
- **私密且离线：** 本地模型请求留在你的机器上
- **推荐适配模型：** 为你的硬件推荐最佳模型，并估算 tok/s
- **端到端调优：** 为你的机器选择推理设置
- **按需加载模型：** Pi 需要时加载，空闲或内存紧张时卸载
- **实时性能统计：** 查看模型加载、提示处理和实际工作时间

每次运行完成后，摘要会显示模型、工作时间、首 token 时间和每秒 token 数。摘要保留在聊天历史中，方便回看。

## 使用你的模型

在 Pi 的 `/model` 选择器中选择已安装的 Magnitude 模型。要发现或安装更多模型，请让 agent：

```text
Use Magnitude to recommend the best local models for my hardware and help me install one.
```

使用 `/magnitude-setup` 再次打开桌面应用，或使用 `/stop-model` 卸载当前模型并释放内存。

### 已在使用 Magnitude？

将已安装的模型连接到 Pi：

```sh
magnitude connections connect pi
```

然后重启 Pi 或运行 `/reload`。

## 了解更多

- [文档](https://docs.magnitude.dev)
- [GitHub](https://github.com/magnitudedev/magnitude)
- [Discord](https://discord.gg/EHt48pPWdC)
- [报告问题](https://github.com/magnitudedev/magnitude/issues)