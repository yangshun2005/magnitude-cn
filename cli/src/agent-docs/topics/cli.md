# Magnitude CLI

不带子命令运行 `magnitude` 会打印帮助并退出。
使用 Desktop 或 `magnitude serve` 运行推理。

## 安装

桌面应用包含 CLI。从 https://magnitude.dev/download 下载，或在终端中安装：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh -s -- --desktop
```

```powershell
& ([scriptblock]::Create((irm https://magnitude.dev/install.ps1))) -Desktop
```

对于服务器，或任何没有桌面应用的机器，仅安装 CLI：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh
```

```powershell
irm https://magnitude.dev/install.ps1 | iex
```

无需 npm 包。安装后打开新的终端或 SSH 会话即可使用 `magnitude`；
Windows 脚本还会在当前 PowerShell 会话中更新 PATH。仅安装 CLI、后台运行 `magnitude serve`、更新和卸载，参见 `magnitude docs headless`。

## 命令

以下命令管理模型和 agent 连接：

```text
magnitude update [check|status|download|install|discard]
magnitude app open
magnitude serve
magnitude status
magnitude hardware
magnitude devices list
magnitude devices set <auto | device-numbers...>
magnitude models list [--all]
magnitude models recommend [--country <code>] [--limit <count>]
magnitude models search <query> [--limit <count>] [--more <cursor>]
magnitude models show <model-id | owner/repo[:QUANT] | huggingface-url>
magnitude models pull <model-id | owner/repo[:QUANT] | huggingface-url> [--drafter auto|none|<drafter>] [--force] [--only projector|drafter]
magnitude models cancel|rm <model-id>
magnitude models load <model-id>
magnitude models stop [model-id]
magnitude models drafter <model-id> <auto | none | drafter>
magnitude models hide|unhide <model-id>
magnitude models folders list
magnitude models folders add|remove <path>
magnitude models folders enable|disable <huggingface-cache | lm-studio | llama-cpp | ollama>
magnitude models families
magnitude connections list
magnitude connections connect <harness> [--set-model <model-id>] [--install-skill]
magnitude connections sync [harness]
magnitude connections remove <harness>
magnitude hf login|status|logout
magnitude docs [topic-id]
```

运行 `magnitude serve` 在前台托管推理，或打开桌面应用。`serve`
运行期间，Magnitude 应用也可在浏览器中通过 `http://127.0.0.1:10100` 访问；仅安装 CLI 时，
`magnitude app open` 会在该地址打开它。要让 `serve`
在后台持续运行，参见 `magnitude docs headless`；对于其他设备，参见
`magnitude docs remote-access`。桌面应用打开期间由它提供服务，`serve` 会等待其退出。模型、硬件和连接设置命令需要已有服务；它们不会
启动服务。`magnitude status` 报告服务和模型状态，不启动任何东西。用 Ctrl+C 停止
前台服务器。桌面应用的登录时启动和退出可在桌面应用中使用。

`update check` 检查发布版本；`download` 等待其准备完成；`status` 报告
当前更新和固定状态；`discard` 移除已准备的更新；`pin` 冻结当前
版本；`unpin` 恢复正常通道更新。这些命令都不会打开 Desktop。
`update install [version]` 安装最新发布版本，或切换到并固定特定已签名
版本（升级或降级）。在 macOS 和 Linux 上，以及 Windows 上仅安装 CLI 时，Magnitude 会在
`serve` 运行期间自我更新：下载更新，等待没有推理请求运行，然后就地安装并
重启。`autoDownloadUpdates` 设为 `false` 时，`serve` 只打印有可用更新；
运行 `update install` 安装它。在 `~/.magnitude/config.json` 中设置 `pinnedVersion`
（通过 `update pin`、`update install <version>`、安装器中的 `--version`，或直接编辑文件），
自动下载、空闲安装和更新通知会暂停，同时更新检查
在后台继续。安装失败需要显式重试。
Linux 上的桌面更新可能需要系统授权（Linux 桌面降级需要
带 `sudo` 的终端）。

每个命令只打印与该操作相关的产品信息。集合命令
在行可直接比较时使用无边框表格；详情命令使用带标签的字段。
始终打印精确的模型和 harness ID，以便其输出可用于后续命令。

每个 `hardware`、`models` 和 `hf` 命令都接受 `--json`，然后打印一份包含相同事实的 JSON 文档
而非文本，包含精确 ID、模型无法运行的结构化原因（含
引擎的开发者 `detail`）以及 drafter 判定。可选字段缺失时省略。两种模式下错误
都留在 stderr 并以非零退出；使用 `--json` 时错误是一份 JSON 文档，
`{"error": {"message": "...", "code": "..."}}`，其 `code` 是稳定的 snake_case 标识符。没有命令会提示或读取标准输入：需要
选择时，它采用应用的默认值并打印其选择。

`models` 查找、下载和运行模型。`models recommend` 列出针对本
计算机测试过的模型及其各自选定的量化，以及其量化阶梯中的每个量化；`models search` 搜索
Hugging Face，包含每个结果的基模型及其推荐量化在此处的运行情况；`models show`
显示模型的每个量化及其位宽、大小、速度、服务上下文和放置，对于
选定的量化，显示其在设备上占用的字节、主机 RAM 和从磁盘读取的字节，以及其在每个评估上下文深度下的解码
速度。`models list` 显示本计算机上的内容（推荐模型、
从 Hugging Face 或作为文件添加的模型，以及在其他应用文件夹中找到的模型）及其
评估进度，`models families` 显示 Magnitude 运行的模型家族。评估、
下载和模型加载是后台工作：观察命令返回当前状态，
从不等待其中任何一项完成。

Magnitude 扫描 Hugging Face 缓存、LM Studio、llama.cpp 缓存、Ollama 以及你添加的文件夹
中的 GGUF 模型，仅读取头部，从不更改这些文件。评估针对当前硬件评估每个
模型，包括兼容性、内存适配、服务配置、
加速和预期速度。从 Hugging
Face 或磁盘添加模型、drafter 和模型位置，参见 `magnitude docs custom-models`。

`hf login` 让 Magnitude 登录 Hugging Face，以访问受限模型、私有仓库和
更高下载限制。它打印一个页面和一个可在任何设备上输入的代码，等待登录
完成，且从不打开浏览器，因此可通过 SSH 使用。登录属于 Magnitude
服务并与桌面应用共享；Magnitude 从不要求 token。
它等待自己的尝试，当该尝试被拒绝、过期、失败或被更新的登录替换时以非零退出，
Ctrl+C 可取消。使用
`--json` 时它打印代码文档（`attemptId`、`verificationUri`、Hugging Face 返回时的 `verificationUriComplete`、`userCode`、`expiresIn`、`interval`），
然后打印账户，每行一个 JSON。`hf status` 显示账户，`hf
logout` 退出登录。

`connections connect --install-skill` 在应用连接之前，将捆绑的 Magnitude skill 安装或刷新到所选
harness 支持的用户级位置。