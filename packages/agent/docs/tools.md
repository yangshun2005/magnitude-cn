# 工具系统架构

## 概述

工具系统提供了一条从原始工具事件到可显示状态的类型化流水线。它围绕三个核心契约构建，具有严格的抽象边界和单一依赖方向：**事件流入，类型化状态流出。**

tools 包拥有这些契约。消费方（agent、CLI）提供实现。

---

## 包依赖图

```
┌─────────────────────┐
│   @magnitudedev/    │
│       tools         │  ← 契约包（无内部依赖）
│                     │     定义：ToolStateEvent、StateModel、
│                     │     ToolCallState、BaseState、Phase、
│                     │     StreamingInput、ToolResult
└────────┬────────────┘
         │
         │ 依赖于
         ▼
┌─────────────────────┐
│   @magnitudedev/    │
│      xml-act        │  ← 解析层
│                     │     定义：XML 绑定、SchemaAccumulator、
│                     │     流式形状推导
└────────┬────────────┘
         │
         │ 依赖于 tools + xml-act
         ▼
┌─────────────────────┐
│   @magnitudedev/    │
│       agent         │  ← 运行时层
│                     │     提供：工具实现、状态模型、
│                     │     事件规范化器、工具包注册表、
│                     │     运行时集成
└────────┬────────────┘
         │
         │ 依赖于 agent + tools
         ▼
┌─────────────────────┐
│       cli           │  ← 展示层
│                     │     提供：Display 接口、各工具
│                     │     显示实现、显示注册表
└─────────────────────┘
```

依赖严格向下流动。tools 包不了解 XML、agent 或 UI。agent 包不了解渲染。只有 CLI 知道如何渲染状态。

---

## 契约（tools 包）

tools 包提供三个核心契约和一个泛型实现。

### 1. ToolStateEvent

规范化的事件语言。一个可辨识联合，覆盖完整的工具生命周期：

- **生命周期：** `started`、`inputUpdated`、`inputReady`、`parseError`
- **审批：** `awaitingApproval`、`approvalGranted`、`approvalRejected`
- **执行：** `executionStarted`、`emission`、`completed`、`error`、`rejected`、`interrupted`

这是事件生产方与状态模型之间的通用语言。事件生产方（规范化器）将原始事件转换为此格式。状态模型只消费此格式。

泛型参数：`ToolStateEvent<TInput, TOutput, TEmission, TStreaming>` — 按各工具的特定输入/输出/发射/流式类型进行类型化。

### 2. StateModel

纯 reducer 契约。定义工具的显示状态如何随时间演变。

```
initial: TState
reduce(state: TState, event: ToolStateEvent) → TState
```

每个工具定义一个 `StateModel`。shell 模型知道在 `inputUpdated` 时应从 `event.streaming.body` 提取命令。file-read 模型知道在 `completed` 时应从输出中统计行数。

所有模型状态继承 `BaseState`，其中包含 `phase: Phase`（`streaming | executing | completed | error | rejected | interrupted`）。

### 3. ToolCallState（泛型实现）

单个工具调用的有状态管理器。给定一个 `StateModel`，它：

- 持有当前 `state: TState`（从 `model.initial` 开始）
- 持有当前 `streaming: TStreaming`（从 `inputUpdated`/`inputReady` 事件更新）
- 提供 `dispatch(event: ToolStateEvent)` — 内部调用 `model.reduce`
- 提供 `snapshot()` — 返回 `{ state, streaming }` 用于存储

这使消费方无需手动调用 `model.reduce` 和跟踪流式更新。一个方法送入事件，一个方法读取状态。

### 辅助类型

- **`BaseState` / `Phase`** — 所有模型继承的最小基础状态
- **`StreamingInput`** — 累积的流式 XML 输入形状（fields、body、children）
- **`ToolResult<TOutput>`** — 执行结果（success/error/rejected/interrupted，含 output/message）

---

## 抽象边界

**tools 包的边界止于状态。** 它提供事件语言、reducer 契约和泛型状态管理器。状态下游的一切——渲染、摘要、UI 布局——都是消费方的领域。

这意味着：
- tools 包没有 `Display` 接口、没有 `render()`、没有 `summary()`
- 消费方基于接收到的类型化状态定义自己的显示系统
- 不同消费方（TUI、Web UI、测试框架）可以不同方式渲染同一状态

---

## Agent 包（运行时层）

### 事件规范化器

`ToolEventNormalizer` 将原始 xml-act 事件转换为 `ToolStateEvent`。它为每次调用持有一个 `SchemaAccumulator` 用于流式 XML 解析。纯转换——不做状态归约，不感知模型。

```
原始 xml-act 事件 → normalize() → ToolStateEvent
```

### 模型注册表

映射 `toolKey → StateModel`。提供 `getModelForToolKey(toolKey)`，返回相应模型（未知工具返回 `defaultModel`）。

### 运行时集成

轮次运行时编排流水线。它为每个活跃工具调用维护一个 `ToolCallState`。对每个原始工具事件：

1. 通过 `ToolEventNormalizer` 规范化 → `ToolStateEvent`
2. 在 `started` 事件上创建 `ToolCallState`（使用注册表中的模型）
3. 通过 `callState.dispatch(event)` 分发规范化事件
4. 将 `callState.snapshot()` 快照到工具步骤上作为 `visualState: { state, streaming }`

UI 读取 `step.visualState` 进行渲染。

---

## CLI 包（展示层）

CLI 完全拥有自己的显示系统：

- **`Display<TState>`** 接口 — `render(props) → ReactNode` + `summary(state) → string`
- **各工具显示文件** — 每个工具有一个显示，知道如何渲染其特定状态类型
- **显示注册表** — 映射 `toolKey → Display`，回退到默认显示

Think-block 从投影中读取 `step.visualState.state`，按 `step.toolKey` 查找显示，并调用 `display.render()`。Live-activity 调用 `display.summary()` 获取标签栏文本。

---

## 事件流

```
原始 xml-act 事件
    │
    ▼
ToolEventNormalizer (agent)
    │  转换为 ToolStateEvent
    ▼
ToolCallState (tools)
    │  分发到 StateModel.reduce
    ▼
模型状态 (agent)
    │  快照到投影步骤
    ▼
Display (cli)
    │  将状态渲染到 UI
    ▼
React 元素
```

---

## 设计原则

1. **契约边界止于状态** — tools 包提供事件→状态；渲染是消费方的问题
2. **严格依赖方向** — tools → xml-act → agent → CLI，无循环
3. **编译时类型安全** — 泛型参数贯穿 tool → binding → model，在编译时捕获不匹配
4. **运行时简洁** — `ToolCallState.dispatch()` 只有一个方法；消费方无需手动管理 reducer
5. **消费方灵活性** — 任何消费方都可以为同一类型化状态定义自己的显示系统
6. **关注点分离** — 解析、状态归约和渲染可独立演进