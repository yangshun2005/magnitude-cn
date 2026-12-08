

> **[中文化] magnitude**
>
> 此项目是 [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) 的中文翻译版本。
> - 原项目 Stars: 12542
> - 主语言: Rust
> - 许可证: Apache-2.0
> - 翻译日期: 2026-12-08
> - 原始 README: [README_en.md](README_en.md)
>
> 说明：下方 README 正文为**原项目文档的中文翻译**，力求忠于原文；本页顶部的「中文快速上手」为**面向中文用户的补充导读**（非原文内容），目的是让你不用读完整篇 README 就能先把项目跑起来。
>
> 如有翻译不准确之处，欢迎提 Issue 或 PR。

---


## 🚀 中文快速上手（补充导读，非原文）

### 这是什么 / 解决什么问题

Magnitude 是一个开源推理引擎，把模型分散到 GPU、内存（RAM）和 SSD 上运行，让普通 Mac 和 PC 也能跑大模型。它针对你的具体芯片自动编译优化 kernel，并预测、预取即将用到的专家（experts），从而在消费级硬件上运行超出显存容量的大型稀疏 MoE 模型。它还能一键接入你已在用的 agent（如 Pi、OpenCode、Codex 等），完全本地运行、免费、Apache 2.0 许可。

### 快速上手（最短路径）

1. 下载安装包（按平台选择）：
   - macOS：[Apple silicon](https://magnitude.dev/api/installer?os=darwin&arch=arm64&package=dmg) · [Intel](https://magnitude.dev/api/installer?os=darwin&arch=x64&package=dmg)
   - Windows：[x64](https://magnitude.dev/api/installer?os=windows&arch=x64&package=windows-exe)
   - Linux x64：[.deb](https://magnitude.dev/api/installer?os=linux&arch=x64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=x64&package=rpm) · [.pkg.tar.zst](https://magnitude.dev/api/installer?os=linux&arch=x64&package=pacman)
   - Linux ARM64：[.deb](https://magnitude.dev/api/installer?os=linux&arch=arm64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=arm64&package=rpm)
2. 如果只装 CLI（例如用于服务器），执行：
   ```sh
   curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
   irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
   ```
3. 启动后，Magnitude 会先对你的机器做 profiling，并推荐适合的模型（原文说明「profiles your machine and recommends the best models before you download anything」）。
4. 下载模型后，一键连接到你的 agent（Pi、OpenCode、Hermes、Codex 等）；其他工具可通过 OpenAI 兼容 API 接入。
5. Docker 安装方式原文未给出具体命令，请参考 [Docker 文档](https://docs.magnitude.dev/installation/docker)。

### 环境要求

- **操作系统**：macOS、Linux、Windows（桌面应用、headless CLI 或 Docker 均可）。
- **硬件**：任意 Apple Silicon、NVIDIA、AMD、Intel GPU，或仅用 CPU。
- **显存**：至少能容纳模型的「活跃专家（active experts）」；VRAM 和 RAM 能缓存的专家越多，速度越快。
- **存储**：更快的 NVMe SSD（如 PCIe 5.0）能加速溢出到磁盘的部分。
- **依赖/版本**：原文未说明具体版本要求；从源码构建需要 `bun@1.4.2`（见 package.json）。
- **网络**：安装包和模型需从 magnitude.dev / Hugging Face 下载，国内网络环境可能需要更换镜像源或加速下载。

### 常见坑与注意事项

- **显存下限**：VRAM 必须至少容纳模型的活跃专家，否则无法运行；具体模型需求原文未逐一列出。
- **SSD 磨损**：原文明确说明从 SSD 流式读取模型权重是只读操作，不会造成闪存磨损，也非系统 swap。
- **模型来源**：支持 Hugging Face 上受支持家族的任意 GGUF 模型（含微调和其他人的量化版本），但「受支持家族」的具体清单原文未在 README 中列出，需查 [magnitude.dev/models](https://magnitude.dev/models)。
- **隐私与联网**：模型下载完成后无需联网、无需 API Key、无 token 费用；但首次下载模型需要网络。

---



---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/icon-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/icon-light.svg">
    <img alt="Magnitude 图标" src="assets/brand/icon-light.svg" width="120">
  </picture>
</p>

<h1 align="center">Magnitude</h1>

<p align="center"><strong>在你已有的硬件上运行强大的开源模型</strong></p>

<p align="center">
  <a href="https://magnitude.dev/download"><img src="https://img.shields.io/badge/-Download-gray?style=flat-square&labelColor=0369a1&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmZmZmIiBzdHJva2Utd2lkdGg9IjIuMjUiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHBhdGggZD0iTTEyIDN2MTIiLz48cGF0aCBkPSJtNyAxMCA1IDUgNS01Ii8%2BPHBhdGggZD0iTTQgMTd2MmEyIDIgMCAwIDAgMiAyaDEyYTIgMiAwIDAgMCAyLTJ2LTIiLz48L3N2Zz4%3D" alt="下载 Magnitude"></a>
  <a href="https://docs.magnitude.dev"><img src="https://img.shields.io/badge/%F0%9F%93%95-Docs-0369a1?style=flat-square&labelColor=0369a1&color=gray" alt="文档"></a>
  <a href="https://discord.gg/EHt48pPWdC"><img src="https://img.shields.io/badge/-Discord-gray?style=flat-square&logo=discord&logoColor=white&labelColor=5865F2" alt="Discord"></a>
  <a href="https://x.com/usemagnitude"><img src="https://img.shields.io/badge/-Twitter-gray?style=flat-square&logo=x&logoColor=white&labelColor=000000" alt="在 Twitter 上关注 Magnitude"></a>
  <a href="https://github.com/magnitudedev/magnitude/stargazers"><img src="https://img.shields.io/github/stars/magnitudedev/magnitude" alt="GitHub 仓库星标数"></a>
</p>

Magnitude 是一个开源推理引擎，将模型分散到你的 GPU、内存和 SSD 上，使其能在日常的 Mac 和 PC 上运行。它支持 Apple Silicon、NVIDIA、AMD、Intel，甚至仅用 CPU。一键即可连接你正在使用的 agent（Pi、OpenCode、Hermes、Codex 等）。

⭐ 帮助我们触达更多开发者，壮大 Magnitude 社区。请给本仓库点个 Star！

## 快速开始

下载安装程序：

- **macOS：** [Apple silicon](https://magnitude.dev/api/installer?os=darwin&arch=arm64&package=dmg) · [Intel](https://magnitude.dev/api/installer?os=darwin&arch=x64&package=dmg)
- **Windows：** [x64](https://magnitude.dev/api/installer?os=windows&arch=x64&package=windows-exe)
- **Linux x64：** [.deb](https://magnitude.dev/api/installer?os=linux&arch=x64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=x64&package=rpm) · [.pkg.tar.zst](https://magnitude.dev/api/installer?os=linux&arch=x64&package=pacman)
- **Linux ARM64：** [.deb](https://magnitude.dev/api/installer?os=linux&arch=arm64&package=deb) · [.rpm](https://magnitude.dev/api/installer?os=linux&arch=arm64&package=rpm)

要配置服务器？仅安装 CLI：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

更多信息请参阅[仅 CLI](https://docs.magnitude.dev/installation/cli-only)。Docker 容器安装请参阅 [Docker](https://docs.magnitude.dev/installation/docker)。

## 为什么选择 Magnitude？

- **用满整台机器：** 从内存和 SSD 流式加载专家，而不只是 GPU
- **针对你的芯片调优：** 在你的具体硬件上按模型编译并优化内核
- **开箱即用：** 自动为你的机器完成配置，无需参数或手动调优
- **为并发 agent 打造：** 弹性 KV 内存与共享前缀缓存
- **兼容你的 agent：** 一键连接 Pi、OpenCode、Hermes、Codex 等
- **免费、私密、开源：** 无 token 费用，数据不离开你的机器，Apache 2.0

## 如何在日常硬件上运行

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmarks/machines-dark.svg">
  <img alt="Qwen 3.8 Flash Next 和 DeepSeek V4.1 Flash 在 Mac mini M5 Pro、RTX 3090、DGX Spark 和 RTX 5090 上的解码速度" src="assets/benchmarks/machines-light.svg" width="800">
</picture>

[查看完整基准测试 →](https://magnitude.dev/benchmarks)

## 常见问题

### 如何运行大于内存的模型？

如今大多数大型开源模型都是超稀疏 MoE：它们被拆分成数百个称为专家的小部分，每个 token 仅激活约 5%。Magnitude 将模型分层分布（GPU 显存存放共享层和最常用的专家，系统内存存放下一层高频使用的专家，NVMe SSD 存放其余部分）。每个 token 处理时，Magnitude 会在 GPU 需要之前预测并预取即将用到的专家，从 SSD 逐级上移至内存再到显存。

### 为什么它比其他本地引擎更快？

其他引擎提供的是通用内核，因为为每个芯片手动调优每个模型耗时太长。Magnitude 在你下载模型时，会在你的实际芯片上自动调优内核，为每个模型搭配最佳的投机解码草稿模型，并提前从内存和 SSD 预测并预取流式加载的专家。[查看完整基准测试。](https://magnitude.dev/benchmarks)

### 需要什么硬件？

任何 Apple Silicon、NVIDIA、AMD 或 Intel GPU，或者仅用 CPU，运行于 macOS、Linux 或 Windows（桌面应用、无头 CLI 或 Docker）。显存至少需容纳模型的活跃专家；除此之外，能在显存和内存中缓存的专家越多，运行越快，更快的 NVMe SSD（如 PCIe 5.0）能加速任何溢出到磁盘的部分。Magnitude 会分析你的机器，并在下载前推荐最佳模型。

### 可以运行哪些模型？

支持来自 Hugging Face 的任意受支持系列的 GGUF 模型，包括微调版本和他人的量化版本。我们为每个最流行的开放权重系列编写了优化内核，包括从内存和 SSD 流式加载的稀疏 MoE 模型。查看系列和我们推荐的模型：[magnitude.dev/models](https://magnitude.dev/models)。

### 哪些 agent 可以配合使用？

一键连接 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi 和 Cline。其他任何工具都可通过 OpenAI 兼容 API 使用。

### 流式加载会损耗 SSD 或拖慢电脑吗？

不会。从 SSD 流式加载模型权重是严格只读的，因此不会造成任何闪存磨损。Magnitude 还使用直接非缓存读取而非操作系统磁盘交换，并在会话空闲时动态收缩 KV 内存，让电脑保持响应。

### 是否免费且私密？

是的。Magnitude 100% 免费，基于 Apache 2.0 开源。提示词、文件和模型都留在你的机器上，无 token 费用、无需 API 密钥，模型下载后无需联网。