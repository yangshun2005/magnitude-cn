# 观察者升级系统

## 概述

观察者是一个专用监控线程，评估领导者轮次是否存在挣扎、隧道视野或策略衰退的迹象。当检测到领导者出现问题时，它会为下一个根轮次排队一条需要顾问介入的通信。Worker 观察目前在 `worker.ts` 中已禁用；父通信路径保留在投影中，待重新启用时使用。

## 架构

```
                  turn_outcome (forkId=null)
                         │
                    ┌────▼────┐
                    │ Observer │  (per-fork, at most one running)
                    │   LLM   │
                    └────┬────┘
                         │
                  pass/escalate tool call
                         │
                    ┌────▼─────────────────┐
                    │  escalate=false?     │──→ observer_outcome published, done
                    │  escalate=true?     │
                    │  forkId !== null?    │──→ worker escalation (communication to parent)
                    │  forkId === null?    │──→ advisor-required root communication
                    └──────────────────────┘
```

### Worker 升级（forkId !== null）

观察者发布 `observer_outcome`，其中 `escalate=true`。TurnProjection 在父 Fork 上排队一条通信。父 Agent 在其收件箱中看到升级，可以介入（终止 Worker、重新分配、发送消息）。

Worker 观察目前已禁用，因此此路径处于休眠状态。

### 领导者升级（forkId === null）

观察者发布 `observer_outcome`，其中 `escalate=true`。

TurnProjection 处理该事件：追加一条标记为 `requiresAdvisor: true` 的根入站通信，并确保通信触发器存在。下一个根 `turn_started` 是唯一的认领点：它消费待处理的入站通信，并在该确切的活动轮次上记录 `requiresAdvisor`。TurnExecutor 读取活动轮次的 TurnProjection，仅当同一轮次认领了该要求时才要求 `message_advisor`。

观察者调度也读取 TurnProjection。当根顾问要求仍处于待处理状态时，观察者评估会被推迟，以免无关的观察者结果清除或竞争该要求。

## 事件流

```
turn_outcome ──→ ObserverWorker ──→ observeOnce()
                                        │
                                  observer LLM
                                        │
                                  observer_outcome (published)
                                        │
                                  ┌─────┴───────┐
                                  │ escalate?    │
                                  │ forkId=null? │
                                  └─────┬───────┘
                                        │ yes
                                  TurnProjection.observer_outcome handler
                                        │
                                  append requiresAdvisor communication
                                  + ensure communication trigger
                                        │
                                  TurnInitiator sees idle fork + due trigger
                                        │
                                  turn_started claims pending communication
                                        │
                                  TurnExecutor requires message_advisor
                                        │
                                  turn_outcome ──→ GOTO top
```

## 并发模型

### 按 Fork 串行化

每个 Fork 同时最多运行一个观察者评估。观察者循环（`worker.ts` 中的 `observerLoop`）按顺序处理事件：

1. 对当前事件运行 `observeOnce`
2. 检查运行期间是否到达新的 `turn_outcome` → 如果是，用最新的重新评估
3. 继续直到没有待处理事件

如果 Fork 的观察者已在运行，此时新的 `turn_outcome` 到达，该事件被存储为 `pendingEvent`（替换任何先前的待处理事件）。循环在当前评估完成后拾取它。

### 顾问要求推迟

没有单独的观察者拥有的通知门。TurnProjection 是事实来源：

- 待处理的根入站通信带有 `requiresAdvisor: true`，意味着领导者尚未看到升级。
- 根 `turn_started` 原子地认领该要求并记录在活动轮次上。
- TurnExecutor 仅对已认领的活动轮次要求 `message_advisor`。
- ObserverWorker 在 TurnProjection 仍有待处理顾问要求时推迟根评估。

```
turn_outcome arrives
      │
 ┌────▼──────────────┐
 │ Advisor required?│
 │     yes           │──→ do not start observer
 │     no            │──→ normal ObserverRun logic
 └───────────────────┘
      │
 ┌────▼─────────────┐
 │ observer running? │
 │     yes           │──→ store as pendingEvent
 │     no            │──→ start observer loop
 └──────────────────┘

observer loop iteration:
      │
 ┌────▼──────────────┐
 │ Advisor required?│
 │     yes           │──→ mark observer idle and exit
 │     no            │──→ run observeOnce()
 └───────────────────┘
```

这在结构上防止了：
- **观察者升级竞争：** 无关的轮次结果无法清除待处理的顾问要求。
- **遗漏强制选项：** 只有认领该要求的根轮次才会收到所需的 `message_advisor` 调用。
- **空闲搁浅：** 升级会排队一个通信触发器，包括根正在等待用户时。

## 理由

升级使用单个理由字符串，定义在 `justifications.ts` 中：

- `difficulty`
- `churn`
- `frustration`

`schema.ts` 中的工具 Schema 和 `justifications.ts` 中的消息模板均派生自该集合。

## 文件索引

| 文件 | 用途 |
|------|---------|
| `index.ts` | 公共导出 |
| `worker.ts` | ObserverWorker 定义 — 事件处理器、观察者循环、observeOnce、顾问要求推迟 |
| `schema.ts` | Harness 工具包 Schema（`pass` / `escalate`） |
| `justifications.ts` | 理由类型和面向领导者的升级消息模板 |
| `prompt.ts` | 观察者提示构建器 — 将 ForkWindowState 映射到观察者 LLM 提示 |
| `state.ts` | ObserverStateTag — 带按 Fork 运行状态（fiber、pendingEvent）的 Effect Ref |
| `types.ts` | 事件类型（ObserverOutcome） |
| `render.ts` | 用于收件箱 XML 的共享 observer_turn 渲染 |

## 观察者提示

观察者看到 Agent 上下文窗口的紧凑版本：

- **时间标记** 使用与主收件箱时间线相同的分钟/天边界逻辑渲染
- **用户消息** 渲染为 `<user>...</user>`，相邻的同分钟条目在 `<entry>` 子节点下合并
- **Agent 轮次** 渲染为 `<magnitude>` 块，包含思考、工具工作、可见消息文本和反馈
- **工具工作** 通用渲染为 `<tool_name><params>...</params><result|error|interrupted/></tool_name>`
- **先前的观察者轮次** 渲染为真实的工具调用历史（AssistantMessage + ToolResultMessage 对）
- **压缩的历史** 作为系统条目包含；会话和 Fork 上下文包装器从观察者转录中省略

观察者必须恰好调用一个工具：`pass` 或 `escalate`。无散文输出。

## 生命周期

观察者 Worker 在整个会话生命周期内运行。它：

1. 监听所有 Fork 上的 `turn_outcome` 事件
2. 为每个 Fork 维护单个观察者循环 fiber
3. 在 Agent 被终止或空闲时取消观察者 fiber
4. 每次评估后发布 `observer_outcome`

观察者模型通过 `AgentModelResolver.resolveObserver()` 解析 — 通常是快速/廉价的模型，因为它在每轮次后运行。