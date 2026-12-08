# 自定义模型

Magnitude 可运行引擎已为其模型系列提供内核的任何 GGUF，不限于它推荐的模型：其他量化版本、微调、合并，以及去审查或未审查版本。模型来自两个地方：

- **通过 Magnitude 从 Hugging Face 获取。** `models pull owner/repo[:QUANT]` 下载到 Magnitude 自己的存储。`models rm` 删除该副本。
- **在本机发现。** 会扫描 Hugging Face 缓存、LM Studio、llama.cpp 缓存、Ollama 以及你添加的文件夹中的 GGUF。这些文件属于其应用；`models hide` 隐藏发现的模型而不改动其文件，`models rm` 对发现的模型也是如此。从 Hugging Face 添加的模型无法隐藏；`models rm` 会删除它们。

从 Hugging Face 添加或在 Hugging Face 缓存中发现的模型，其 ID 为 `hf:<owner>/<repo>/<file>`；否则为 `local:<name>-<quant>:<hash>`，例如 `local:gemma-4-12b-instruct-q8_0:41ad09c2e7f3`。只有哈希能标识 `local:` 模型；名称部分仅供阅读，可能变化。每个副本的 ID 仅来自该副本本身。

## 查找并添加模型

```text
magnitude models search "Qwen3.6 35B-A3B"
magnitude models show HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive
magnitude models pull HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive:Q4_K_P
magnitude models show <model-id>
magnitude models load <model-id>
```

`models search` 列出仓库及其派生自的基础模型（其微调、合并、适配器或量化）、推荐量化及其大小、在本机上的估计速度和放置，以及下载量。Magnitude 无法运行其架构的结果会单独列在表中，并附上架构和原因。对推荐模型执行 `models show <model-id>` 会列出其其他量化，并打印用于查找其他版本的搜索命令。

`models show` 配合 huggingface.co 链接、`owner/repo` 或 `owner/repo:QUANT` 不会改变任何内容。它会列出每个版本及其位宽、大小、估计速度、服务上下文、放置，以及引擎对本机的判定（`Fits`、`Too large` 或带原因的 `Unsupported:`），标记推荐版本和本机已有的版本，然后显示所选版本的字节去向（设备内存、主机 RAM、从磁盘读取）及其在每个评估上下文深度下的速度、草稿器选项，以及确切的下载命令。

不带量化的 `models pull` 会选择推荐版本并说明。它会固定仓库的当前提交并打印模型 ID。如果该版本已在本机，则只下载草稿器。Magnitude 无法运行的版本会被拒绝并给出原因；需要超过本机可提供内存的版本会被拒绝，除非传入 `--force`。受限仓库会说明所需条件：运行 `magnitude hf login` 登录，或在 Hugging Face 页面上接受模型条款（某些模型还需要作者批准），然后重试。推荐模型的 ID 会下载或更新该模型。自定义模型 ID 会更新该模型：已添加的模型更新到其仓库的较新提交，任何模型更新到其推荐模型草稿器的较新修订。

## 草稿器

每个可运行的模型都会获得已知可与其配合的最佳草稿器。只有 Magnitude 能担保的草稿器才会被自动选择，引擎绑定的第一个草稿器按以下顺序预选：

1. 模型自身仓库中的独立草稿器，或本地文件所在文件夹中的草稿器；
2. 为匹配的推荐模型训练的草稿器；
3. 模型内置的 MTP 头；
4. 无草稿器。

同一来源内，方法顺序为 LiLiCorr、DFlash2、DSpark、DFlash、独立 MTP 文件，然后是内置 MTP 头；并列时选择下载量较小的。Magnitude 从不在 Hugging Face 上搜索草稿器。你指定的草稿器会像其他草稿器一样被检查，但绝不会被自动选择。

`models pull` 上的 `--drafter` 和 `models drafter <model-id> <drafter>` 接受：

- `auto`：预选的草稿器（默认）；
- `none`：无草稿器；
- `built-in`：模型内部的 MTP 头；
- 推荐模型的 ID，使用该模型的草稿器；
- Hugging Face 文件（huggingface.co 链接、`owner/repo/path.gguf`、`hf:owner/repo/path.gguf` 或 `owner/repo:path.gguf`）或本地 GGUF 路径。

引擎为该模型拒绝的草稿器会被拒绝并给出原因。谱系不匹配的草稿器会被允许并标记为未测试。你可以更改或关闭任何已安装模型的草稿器，包括推荐模型（`models drafter <model-id> auto|none|<ref>`）。`models show <model-id>` 显示正在使用的草稿器以及每个选项及其标签、判定和选择它的参数。发现或添加的模型若其推荐草稿器不在本机，会显示“Faster with a drafter · Add”；`models drafter <model-id> auto` 只下载草稿器。字节已存在于任何位置（包括其他应用）的草稿器会在原处使用，绝不下载。当推荐模型的草稿器获得新修订时，`models list` 会为所有使用它的模型显示 Update；`models pull <model-id>` 会下载它。

## 上下文窗口

默认情况下，每个模型使用 `auto`：本机上至少 32K 的最大适配上下文档位（`32K, 48K, 64K, 96K, 128K, 192K, 256K, 384K, 512K, 768K, 1M`，加上模型的确切原生限制）。

你可以查看所有评估档位（包括低至 4K 的较小档位，用于紧凑量化或更快的 MoE 驻留），或为每个模型固定特定档位：

```text
magnitude models context <model-id>
magnitude models context <model-id> 48k
magnitude models context <model-id> auto
magnitude models pull <owner/repo:QUANT> --context 24k
```

`models pull --context <size>` 会在该上下文大小下评估适配性，并将其与模型一起保存，这样低于 32K 的紧凑量化无需 `--force` 即可下载。在空闲的已加载模型上更改上下文会立即卸载它，并在下次请求时按新大小加载；活动生成绝不会被中断。

## 本机内容

`models list` 列出本机上的推荐模型和每个自定义模型及其量化、大小、估计速度、服务上下文（低于模型自身时标记）、来源（Magnitude、HF 缓存、LM Studio、llama.cpp、Ollama 或文件夹）和状态，然后统计无法在 Magnitude 中运行的模型和隐藏模型，最后显示评估进度。`--all` 会列出两者：无法运行的模型及简单原因，例如“No kernels for the deepseek4 architecture”或“Uses IQ1_M weights, which Magnitude doesn't support yet”，以及标记为 `Hidden` 的隐藏模型。对无法运行的模型执行 `models show <model-id>` 会显示其位置和原因。`models unhide` 会再次显示隐藏模型。

`models folders list` 显示自动位置和你自己的文件夹，每个目录及其状态：Found、Off、Not found 或 Can't read。Magnitude 无法读取的目录后会附上操作建议，例如授予你的账户对系统 Ollama 服务文件夹的读取权限，或将 `OLLAMA_MODELS` 设置为你可读取的文件夹。`models folders add <path>` 会监视文件夹：之后添加的 GGUF 会出现，删除的会消失。`models folders remove <path>` 停止监视它。`models folders disable <location>` 停止扫描自动位置，`models folders enable <location>` 再次扫描它，其中 location 为 `huggingface-cache`、`lm-studio`、`llama-cpp` 或 `ollama`；这适用于该位置的所有目录，且绝不改动其文件。