# 上下文架构

## 概述

在 Agent 的每个回合之间，会发生许多事情：工具返回结果、用户发送消息、子 Agent 汇报活动、文件变更、工作流阶段推进。Agent 在下次发言时需要看到所有这些内容。

**收件箱（Inbox）** 是收集这些事件、将其排队并渲染到 Agent 对话历史中的系统。它是外部世界与 Agent 上下文窗口之间的主要接口。

## 流水线

收件箱以三阶段流水线运行：

```mermaid
flowchart LR
    Events["事件与信号"] --> Compose["组合"]
    Compose --> Orchestrate["编排"]
    Orchestrate --> Render["渲染"]
    Render --> LLM["Agent 上下文"]
```

**组合（Compose）** — 纯函数，将原始事件映射为类型化的中间表示（IR）条目。无副作用、无 XML、无格式化，只产出结构化数据。

**编排（Orchestrate）** — 记忆投影管理 IR 条目队列，处理排序，并将队列刷新为收件箱消息。

**渲染（Render）** — 将结构化 IR 条目转换为 Agent 看到的最终文本和图像内容。处理时间标记、注意力合成和布局。

## 两条数据通道

事件进入队列时被分为两条数据通道：

**结果通道（Result lane）** — Agent 上一回合的直接反馈：工具输出、错误、中断和空操作提醒。这些是对 Agent 自身操作的响应。

**时间线通道（Timeline lane）** — 世界中发生的其他一切：用户消息、子 Agent 活动、文件变更、工作流事件、提醒。这些是关于 Agent 未注意期间发生了什么的时间顺序上下文。

## 三个渲染区块

收件箱为 Agent 渲染时，两条数据通道产生三个输出区块：

```mermaid
flowchart TB
    subgraph Data Lanes
        RL["结果通道"]
        TL["时间线通道"]
    end
    RL --> RS["结果区块"]
    TL --> TS["时间线区块"]
    TL --> AS["注意力区块"]

    subgraph Rendered Output
        RS
        TS
        AS
    end
```

**结果区块** — 最先出现。工具输出、错误消息、中断通知。这是 Agent 最直接的上下文——其上一操作直接导致的结果。

**时间线区块** — 世界事件的时间顺序信息流，按分钟分组并带时间戳标题。包括用户消息、Agent 活动块、文件变更、工作流转换、提醒。

**注意力区块** — 从时间线中合成。当重要事件（用户消息、Agent 错误、Agent 进入空闲）被后续时间线条目淹没时，在此处高亮显示，以免 Agent 遗漏。仅在存在被淹没的高优先级条目时出现。

## 队列与刷新

所有事件都经过队列——没有旁路。队列使用双键排序方案：

- **时间戳** — 事件发生的时间
- **序列号** — 单调递增计数器，用于对相同时间戳的事件进行确定性排序

部分条目支持**合并键（coalesce key）** 用于去重。例如，同一路径的重复文件更新通知会相互替换而非累积——Agent 只需看到最新状态。

队列通过单一规范机制刷新：排序条目、按通道分区、追加收件箱消息、清空队列。刷新在每个回合开始时发生，以及在回合中事件（如观察结果）或终止错误需要立即可见时按需发生。

同一 Agent 的连续活动条目在队列中合并——多个原子（消息、状态变更）折叠为单个 Agent 块，而非作为独立条目出现。

## 上下文中的收件箱

收件箱消息是 Agent 对话历史中几种消息类型之一：

| 消息类型 | 用途 |
|---|---|
| **会话上下文** | 初始设置：项目信息、工具、系统提示 |
| **助手回合** | Agent 自身之前的响应 |
| **压缩摘要** | 压缩后替换旧消息的摘要 |
| **Fork 上下文** | 子 Agent 的生成上下文 |
| **收件箱** | 回合之间的一切（本系统） |

其他消息类型很简单——它们在创建时存储预生成的内容。收件箱是唯一在读取时从多个事件源组合内容并渲染的消息类型。

## 示例

### 简单用户消息

当用户发送消息且没有其他待处理内容时，Agent 看到：

```
<message from="user">Can you fix the login bug?</message>
```

无时间标记、无区块——渐进激活让常见情况保持简洁。

### 工具调用后伴随并发活动

Agent 运行了 shell 命令，用户发送了后续消息，一个子 Agent 进入空闲。渲染后的收件箱：

```
<shell observe=".">
<stdout>Tests passed: 41/41</stdout>
</shell>

--- 2024-03-28 16:05 ---
<message from="user">Also check the edge cases</message>
<agent id="builder-auth" role="builder" status="idle">
<idle/>
</agent>

<attention>
- user message at 16:05
- builder-auth went idle at 16:05
</attention>
```

结果区块在前（shell 输出），然后是带时间标记的时间线，最后是注意力区块，高亮被淹没的用户消息和空闲 Agent。

### 回合间的子 Agent 活动

主 Agent 思考期间，两个子 Agent 取得了进展：

```
--- 2024-03-28 16:12 ---
<agent id="builder-api" role="builder" status="working">
Implementing the REST endpoint for user authentication
<shell command="grep -r 'auth' src/"/>
</agent>
<agent id="explorer-docs" role="explorer" status="idle">
<message to="lead">Found 3 relevant documentation files</message>
<idle/>
</agent>

<attention>
- explorer-docs went idle at 16:12
</attention>
```

### 队列合并

如果 Agent 在回合中期间某文件被更新三次，队列中只保留最新通知。Agent 看到一个文件更新条目，而非三个。

## 渲染

渲染器将 IR 条目转换为 Agent 阅读的文本。关键行为：

- **时间标记** — 条目按分钟分组并带时间戳标题。首个标记显示完整日期时间，日期变更时也显示完整日期时间。同一日期的后续标记仅显示时间。
- **渐进激活** — 单条用户消息且无结果时，跳过完整时间线机制，渲染为简单的消息标签。让常见情况保持简洁。
- **注意力合成** — 如上文渲染区块所述。
- **观察透传** — 观察结果中的图像内容作为原生图像部分透传，而非转换为文本，保留多模态内容。