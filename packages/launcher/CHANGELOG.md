# @magnitudedev/cli

## 0.3.20

### 补丁变更

- [`f634e8a`](https://github.com/magnitudedev/magnitude/commit/f634e8a226187da6be912b7be6662da17b1337f2) 感谢 [@anerli](https://github.com/anerli)！- 新增完整的 Amazon Ergo（1.1T / 55B 激活 MoE）系列支持，以及 Magnitude 原生 `rht256` 输入基旋转，覆盖 CPU、Metal、CUDA 和 Vulkan：

  - 新增 `magnitude-family-ergo` 系列 crate 及注册表接线，支持 Ergo 的 64 层混合注意力（3:1 局部 512 窗口 SWA，交错 RoPE / 全局 NoPE）、前置稠密非门控 ReLU^2 层、带偏置的 sigmoid top-8 MoE（含逐专家和共享专家输出 RMSNorm），以及球面门控后归一化残差。
  - 新增跨后端 `gated_post_norm_residual`、`routed_expert_norm`、融合 `routed_down_norm_combine` 和流式普通扩展 `routed_up_part` 内核，支持导入时球面跳过/sigmoid 折叠及 CPU 站点 5 阶段 `NORM_COMBINE`。
  - 新增故障关闭式 `magnitude.input_basis`（`rht256`）支持，提供精确的 256 通道 SplitMix64 Sylvester FWHT 内核（`block_fwht_256` 及 BF16 和 INT8 路径上的融合 `routed_experts_up` RHT），用于高保真 2-bit 路由专家量化（`IQ2_XXS`、`IQ2_S`）。
  - 新增原生 Ergo 聊天模板解析（`parsers/ergo.cpp`）、Jinja `**kwargs` 解包、`ergo` 分词器配置，以及 Ergo 和 `Ergo-DSpark` 的 GGUF 转换（`magnitude_conversion/ergo.py`）。

- [`f634e8a`](https://github.com/magnitudedev/magnitude/commit/f634e8a226187da6be912b7be6662da17b1337f2) 感谢 [@anerli](https://github.com/anerli)！- 在引擎、服务、CLI 和 Web UI 中新增多设备（多 GPU）推理（[#354](https://github.com/magnitudedev/magnitude/issues/354)）：

  - 新增跨 GPU 拓扑链路发现、通信成本建模，以及多设备放置求解器，支持自动设备子集选择（`AutoMesh`）、张量并行/专家并行分片执行、数据并行路由，以及带分片 KV 和循环状态存储的分布式流式专家库。
  - 新增全步骤 CUDA 预填充 DAG（每 rank 1 个图）、静态流式专家并行、非舍入注意力输出和专家所有权路由内核、两阶段屏障，以及 rank 本地准入。
  - 通过服务 API、`magnitude devices` CLI 子命令及 Web UI GPU 选择器和放置视图，暴露多设备选择、实时运行时切换和网格放置预览。

- [#380](https://github.com/magnitudedev/magnitude/pull/380) [`9b26ef5`](https://github.com/magnitudedev/magnitude/commit/9b26ef58932de8a17272cedac3bfde46bc5d2a7c) 感谢 [@thrgreenwald](https://github.com/thrgreenwald)！- 在推理引擎、CLI、桌面应用和编码工具集成中新增逐模型可配置上下文窗口，并为 Codex 和 Hermes 新增实时压缩和路由修复：

  - 允许将每个本地模型固定到特定上下文窗口或保持自动（`magnitude models context <model> <auto | size>` 及桌面端模型上下文选择器），在半步上下文阶梯上提供实时逐层级内存、速度、草稿器和 MoE 驻留预览（包括低于 32K 的紧凑上下文），并在活动流上零中断重载。
  - 当模型的已服务上下文窗口或适配模型集变化时，自动重新同步所有已连接的编码工具（Claude Code、Codex、OpenCode V1/V2、Pi、Hermes、Oh My Pi、Cline、OpenClaw）。
  - 支持 Codex `0.173.0+` / `0.174.0` `responses_compaction_v2`（`compaction_trigger`、`compaction` 输出项、重放闭包、对话中途 `developer`/`system` 消息、WebSocket 历史重置，以及 Codex 代理中本地到 OpenAI 压缩的可移植性）。
  - 新增专用 `/inference/v1/proxies/hermes` 代理，以 `magnitude-local/<id>` 暴露本地模型，使 Hermes `v0.23.6+` 直接路由到 Magnitude，避免 `hf:`/`local:` 提供方别名劫持，同时保留逐模型 `context_length` 和 `reasoning_overrides`。

- [`37a7a15`](https://github.com/magnitudedev/magnitude/commit/37a7a156bad47d24123aaf07fa57b195deb6b66b) 感谢 [@thrgreenwald](https://github.com/thrgreenwald)！- 修复 Windows WDDM CUDA OOM、语法编译 OOM、长上下文流式 MoE 内存泄漏、Vulkan 准备/屏障缺陷、OpenAI/Qoder API 兼容性及 Usage 标签页布局：

  - 通过在 WDDM CUDA 上启用投影占用弹性缓存预留、使用实时 `cuMemHostRegister` 跟踪查询 `DXGI_MEMORY_SEGMENT_GROUP_NON_LOCAL` 余量、将 `begin_host_backing()` 推迟到 `measure_load()` 和 `warm_up()` 之后、对微小控制字上传使用内联 `cuMemcpyHtoD_v2`，并将 CUDA 上传 OOM 传播为类型化 `InsufficientMemory`，防止 8 GB GPU 上 Windows WDDM 独立 CUDA VRAM 和共享内存 OOM（`CUDA upload: out of memory (2)`）（[#375](https://github.com/magnitudedev/magnitude/issues/375)、[#377](https://github.com/magnitudedev/magnitude/issues/377)）。
  - 通过限制 `certify` 上下文/同时性集合、避免未剥离 `Plan::build()` 扇出归约期间燃料耗尽、使用记忆化和 `derivre` panic 防护短路零燃料 `Regexes` 查询，以及为 `CompileCache` 添加单飞去重，消除编译大型工具调用 GBNF 语法（如 OpenCode / Qwen4）时的系统 RAM OOM（[#374](https://github.com/magnitudedev/magnitude/issues/374)）。
  - 通过限制流式 MoE `pass` 宽度、按真实共存库驻留 + 补充成本计价预填充、对链式暂定 `Window` 状态 slab 计价并设界，以及在 `provision()` / `can_reserve()` / `submit_group()` 失败时无条件回滚未链式 `CommittedKind::GroupClass`，防止长上下文流式 MoE 模型（如 173K+ 上下文的 DeepSeek V4.1 Flash）上 50 GB 预填充开销尖峰和永久 `GroupClass` 泄漏（[#378](https://github.com/magnitudedev/magnitude/issues/378)）。
  - 消除永久 `PoolClass::State` `releasing`/`shed` 余量泄漏，并在上下文增长时启用同步整库收缩（修复 12 GB CUDA 上过早的 `context_exceeds_memory` 拒绝）；消除全部 9 个 `SubmitError` 容量绕过包装器，添加有界提交中容量缓解/重试，并保留稳态 Vulkan 参数上传块（修复 8 GB Vulkan 上虚假的 `device_lost` HTTP 500）。
  - 在 `Prepare` 期间预编译零参数 `tuned*` 视觉内核和链接层级 `routed_stage_host`，修复非矩阵 Vulkan 设备的 `vision.glsl` 预处理器整数后缀，移除 `DirectModule::load` 中冗余的 `vkGetPipelineCacheData` 调用，并输出 `>= 10s` 形成诊断（[#371](https://github.com/magnitudedev/magnitude/issues/371)）。
  - 将 Vulkan 流式着色器和 `routed_output.comp` 中遗留的 `memoryBarrierShared()` / `memoryBarrierBuffer()` 调用替换为显式 Vulkan 内存模型 `controlBarrier`/`memoryBarrier`（`MakeAvailable | MakeVisible`）语义（[#355](https://github.com/magnitudedev/magnitude/issues/355)）。
  - 扩展 OpenAI Chat Completions、Responses 和 Anthropic API 对 Qoder 及 Go 客户端的兼容性（可空/省略的工具 `parameters`、Go null JSON Schema 关键字、`system`/`developer`/`assistant` 内容部分数组、对话中途 `system` 投影、负 `seed`、可选 `ResponseText.format`、空 Anthropic `system`），并在 `/v1/chat/completions` 上添加 `reasoning` / `enable_thinking` 对等支持（[#376](https://github.com/magnitudedev/magnitude/issues/376)）。
  - 通过使用响应式换行列，防止桌面端设置 → Usage 标签页的 token 数字在宽窗口上重叠（[#368](https://github.com/magnitudedev/magnitude/issues/368)）。

- [`6320144`](https://github.com/magnitudedev/magnitude/commit/632014415c6ad58f4750974f465b88536486795b) 感谢 [@thrgreenwald](https://github.com/thrgreenwald)！- 修复 CUDA、Metal、Vulkan 和 CPU 上的跨后端推理稳定性、投机解码、多 GPU、内存准入及桌面/CLI 缺陷：

  - 通过在 `completed + 1` 层（`qwen4exp`）接入混合子层输入、规范化 DFlash 置信头权重形状，并修复 `P >= 2` 分片 DFlash2/MTP 词表、`head_seq` 和输出槽尺寸，恢复 Qwen4 和低秩多流模型上的 DFlash2 投机解码接受率。
  - 通过钳制步骤中 `DeviceTableMirror` 库回收并仅在 VRAM 未命中时读取实时 `tier_map`，消除独立 GPU 上流式与驻留 logit 损坏；打破 GPU 重打包暂存（`StagingPool`/`HostTier` 回收）中的 Phase B `FILE_ANSWER` 死锁和边界停靠 Vulkan 统一解码（`Parks` 可见性）死锁。
  - 修复 PCIe 和 NVLink 上的多 GPU（`P >= 2`）稳定性和放置：修复 PCIe 主机上反转的 `AutoMesh` 子集选择、在 `P = 1..N` 上单调准入流式 MoE 放置、为循环核心模型（`Inkling-2-Mini`）去重物理权重层、修复 `BatchMemOp` 拆除 `SIGSEGV`、奇数/非整除分片、`StateStore` 粒度不匹配，以及 `P = 2` rank-0 NVFP4 `NaN`。
  - 加固 CUDA 内核正确性和 8 GB GPU 内存准入：对 `> 256` 线程 CUDA 内核强制执行 `__launch_bounds__`（修复 RTX 3060 `shape_rows_select` 加载失败）、限制单行 GEMV 动态共享内存和 `form_packed_row` 寄存器路径、按 k 块加宽稠密 F16 累加 MMA 以防止 `NaN`、在 8 GB CUDA 上对齐启动目标导入和弹性预填充 VRAM 声明、修复 CUDA 700 重打包/导入非法内存访问（`SmallTransferStaging`），并在显式固定上下文覆盖耗尽 VRAM 时干净地卸载自动草稿器。
  - 修复 Windows 和 Linux Vulkan 稳定性：消除 `gemm.glsl` 和 `prefill.glsl` 中 AMD RDNA2/RDNA3 子组一致性 GPU 挂起/TDR、修复 RADV `NaN` 路由平局打破、在 Windows WDDM Vulkan 上强制执行 `bank_budget` 收缩和 VRAM 驱逐检测、修复 Pascal/独立 Vulkan `TierCopy` 重新测量和写回链路 panic，并限制 Windows 集成 UMA APU（如 Radeon 780M / Strix Halo）库准入和 2-heap Vulkan `reconcile()` `submit_reserve`（[#393](https://github.com/magnitudedev/magnitude/issues/393)）。
  - 修复 IQ2/IQ3/IQ4/Q4_0 GGUF 上的候选量化挂起、macOS 上统一内存驻留主机字节准入、`seismic-memory` 并行 mmap 竞争、CPU `causal_short_conv`/`routed` 对等性和 Gated DeltaNet 栈溢出，以及 CLI/桌面 UX 问题（`models context` 阶梯投影、实时 GPU 切换下载进度、`SwappableRuntime` 取消安全性，以及 Windows PE 资源编译器选择）。

- [#381](https://github.com/magnitudedev/magnitude/pull/381) [`ef84f0d`](https://github.com/magnitudedev/magnitude/commit/ef84f0d3ad0738361102c13539dd54e6fb1fdde0) 感谢 [@thrgreenwald](https://github.com/thrgreenwald)！- 加固 Windows 代码签名、PE 元数据和安装程序打包，消除杀毒软件误报和 Smart App Control 阻止（[#335](https://github.com/magnitudedev/magnitude/issues/335)）：

  - 在 `magnitude-cli.exe`、`magnitude-service.exe`、`magnitude-inference.exe`、`magnitude-launcher.exe`、`desktop-host.node`、`MagnitudeInstallGuard.dll`、`Magnitude.exe` 及 NSIS 安装/卸载程序中嵌入完整 Windows PE `VS_VERSION_INFO`（`CompanyName = Magnitude AI Inc.`、正确的 `InternalName`/`OriginalFilename`）、应用图标和 Windows 10/11 `asInvoker` `RT_MANIFEST`。
  - 在 Bun 编译前对嵌入的 `desktop-host.node` 和 `rg.exe` 进行 Authenticode 签名，对所有未签名的 Electron 辅助 DLL（`dxcompiler.dll`、`ffmpeg.dll`、`libEGL.dll`、`libGLESv2.dll`、`vk_swiftshader.dll`、`vulkan-1.dll`）签名，同时保留有效的 Microsoft 签名，停止将 NSIS 载荷混淆为 `000000.bin`，并在构建/验收检查中强制零未签名二进制。
  - 在安装脚本同步期间对 `install.ps1` 进行 Authenticode 签名，并添加 WinGet 1.6.0 清单生成器（`MagnitudeAI.Magnitude`）。

- [`6320144`](https://github.com/magnitudedev/magnitude/commit/632014415c6ad58f4750974f465b88536486795b) 感谢 [@anerli](https://github.com/anerli)！- 跨后端流式 MoE、CUDA、Metal、Vulkan 和 CPU 重大性能改进及 macOS UMA 内存稳定性：

  - 通过统一 MoE 飞行、直接层级 VRAM 表镜像、异步 DMA 重叠、批量 GPU `repack_weight` 绕过 CPU 重打包、预填充气泡消除，以及消除解码存储表、内存探测和跟踪主机停顿，加速独立 CUDA 上的流式 MoE 解码和预填充。
  - 通过窄 MMA k 块流水线、路由快速退出、`M = 1..8` `stream_mix` 饱和、打包 FP4 操作数、`M = 2..8` 路由 MoE 和融合设备端 DFlash2 验证、`K64` 折叠 INT32 S8 预填充 GEMM，以及全步骤 / 每 rank 1 图 CUDA 预填充 DAG，提升 CUDA 稠密、路由、注意力和投机解码吞吐量。
  - 加速 Apple Silicon Metal 4（NAX 稠密、路由和 WorkList 预填充）及 Metal 3/4 注意力预填充和路由 MoE 解码，并修复 macOS 有线 Metal 库棘轮、压缩器盲区和内存压力下的上限振荡（[#383](https://github.com/magnitudedev/magnitude/issues/383)）。
  - 通过更紧的 Vulkan 提交边界、DMA 重叠、独立 VRAM 驻留、更快的 Vulkan GEMM/路由/注意力和协作矩阵 `gated_delta_chunk` 内核、流水线 `rows8` VNNI 单行 CPU 解码，以及向量化 L1D 分块 CPU Gated DeltaNet WY 预填充，加速 Vulkan 和 CPU 后端。

- [`ad5cc9c`](https://github.com/magnitudedev/magnitude/commit/ad5cc9cca250e945bb8a5ca696207ca001bdc4b1) 感谢 [@thrgreenwald](https://github.com/thrgreenwald)！- 在安装程序、CLI、桌面 UI 和 `~/.magnitude/config.json` 中新增完整发布版本固定和回滚（[#343](https://github.com/magnitudedev/magnitude/issues/343)）：
  - 将固定版本存储在 `~/.magnitude