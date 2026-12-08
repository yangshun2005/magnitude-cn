# 客户端状态模式

## 响应式状态策略

### 声明式响应 vs 命令式副作用

**声明式响应**指将输出表达为 `f(inputs)`，由框架负责同步——atom 派生、React props、query atom。关系只声明一次，传播自动完成。没有触发器、没有清理、没有竞态窗口。状态有单一事实来源，变更无需手动接线即可流经系统。

**命令式副作用**指对值的变化做出反应，然后手动执行工作——`useEffect`、ref-diff、异步 IIFE、callback ref 依赖。触发器是手动的，清理是手动的，执行时机相对于渲染是隐式的。每个实例都用手工代码复制框架的传播机制，这些代码可能出错、不完整或存在竞态。

优先使用声明式响应，因为它从构造上而非靠纪律消除了整类 bug——过期闭包、遗漏清理、竞态条件、状态不同步。

### 为何用 useAtomMount 而非 useEffect / ref-diff / callback ref

当副作用不可避免时（不存在声明式机制，且没有单一用户操作是唯一触发器），`useAtomMount` 配合 Effect 是唯一模式——不是 `useEffect`，不是 ref-diff，不是 callback ref 依赖数组。这些在语义上等价（"对值变化做出反应，执行工作"），但 `useAtomMount` 提供：

- **结构化清理**：通过 `Effect.addFinalizer`——保证在卸载或 fiber 中断时运行，而非像 `useEffect` 返回值那样尽力而为
- **Fiber 管理**——Effect 运行时可以中断、取消或超时挂起的工作
- **错误通道**——失败走 Effect 的类型化错误处理，而非被吞掉或抛入 React 错误边界
- **可组合性**——多个副作用可用 `Effect.zip`、`Effect.timeout`、`Effect.retry` 组合

Callback ref 依赖数组是伪装的 `useEffect`——它们用 React 的依赖机制在值变化时重新执行工作。用于捕获元素的普通 ref 没问题；用于副作用的依赖数组重跑不行。

### 应遵循的模式

以下直接源自上述原则——声明式优先，仅在不可避免时用命令式，且命令式时使用最安全的机制。

**1. 声明式**——atom 派生、React props、query atom。始终是首选。若适用，命令式模式即为违规。

**2. 事件源**——在用户操作处理器中调用命令式代码，当用户操作是状态变更的唯一原因时。这完全消除了响应式触发器——工作在用户操作时发生，而非状态更新时。

**3. `useAtomMount`**——Effect 作用域副作用配合 `Effect.addFinalizer`。当副作用是固有的时唯一被认可的模式：不存在声明式机制，且没有单一用户操作是唯一触发器（状态来自服务器、定时器、agent 活动或多个来源）。

此决策适用于组件拥有的 effect。由客户端服务拥有的连接生命周期或注册表生命周期资源，由该服务的 `Layer.scoped` 获取；React 不得挂载它来制造服务生命周期。

**决策：** 输出能否是 `f(inputs)` 并由平台同步？→ 声明式。用户操作是唯一触发器？→ 事件源。否则 → `useAtomMount`。

**禁止：** 带副作用的 `useEffect`、ref-diff（`prevRef !== value → doWork`）、用于服务器状态的异步 IIFE、`useState` + `useEffect` 同步、用于副作用的 callback ref 依赖数组。

## 状态归属

实现前先对状态分类：

- **服务器状态**——会话、provider/model 配置、操作进度、持久设置、daemon 状态。边界 query atom 是事实来源。绝不复制到 `useState` 或其他可写 atom。
- **共享客户端状态**——跨组件或界面使用的仅客户端状态。放入 client-common 的 Effect Atom。
- **展示状态**——本地选择、打开的面板、输入草稿或路由。组件本地值或展示 atom 是合适的，但不得复制服务器事实。

保持领域独立。一个流程可以在纯视图模型中组合多个 query atom；不要仅因一个屏幕同时使用这些领域就创建合并的服务器 RPC、快照或控制器。

## Effect Atom 生命周期

每个可写客户端 atom 必须选择正确的生命周期：

- `Atom.make(initial)`——最后一个消费者卸载后，注册表在其空闲 TTL 后删除当前值。**所有写入丢失。** 下次读取时 atom 以 `initial` 重建。仅当该重置是预期行为时使用。
- `Atom.keepAlive(Atom.make(initial))`——即使零消费者，注册表也保留当前值。**写入在**门控、路由变化和组件卸载后**存活**，直到注册表被销毁。凡状态需在这些情况下存活时使用。

`useAtomInitialValues` 只写入初始值，不保留它。绝不要为模拟持久性而根挂载 atom——用 `Atom.keepAlive` 声明。

## 客户端 ↔ ACN：查询、变更、订阅

第一方响应式交互使用 client-common 的 `AcnQueries` 中的 Effect Query `Query`、`Mutation`、`Subscription` 或流折叠 `Query` 定义。每个定义通过 Effect DI 调用共享的 `MagnitudeClient`，并从权威 RPC schema 派生载荷标识。Client-common 可用本地语义命令扩展该图。
本地操作绑定集中管理 SDK 服务查找和 schema 派生的键；它们从不生成 RPC 或选择领域缓存策略。新鲜度、变更作用域/同步和流折叠在每个领域定义处保持显式。
`createAgentClient(sdk)` 创建一个应用操作客户端；Effect Query 从不生成 RPC 契约。构造必须关闭所有内嵌的 Effect 需求。`useAgentClient()` 返回它。每个操作都是该客户端在其组名下的成员，已物化：query 成员是 `(input) => QueryAtom`（`client.Projects.InspectProject({ projectId })`），mutation 成员是其 `MutationAtom`（`client.Projects.CreateProject`），subscription 成员是 `(input) => SubscriptionAtom`（`client.Changes.StreamChanges({})`）。成员是规范 atom——相同输入返回相同 atom——因此绝不包裹在 `useMemo` 中。领域服务通过 `ClientEffectQuery` 看到相同成员。客户端代码绝不将定义传给 `client.query`/`client.mutation`/`client.subscription`，也绝不声明或检查 RPC、传输或分帧：UI/领域服务不构造另一个 SDK 客户端或并行请求缓存、响应式键注册表或按领域失效接线。

- 定义携带其缓存标识（载荷）、新鲜度，以及——对变更——其 `scope` 和 `synchronize` 后置条件。客户端代码绝不重新声明它们。
- 新鲜度由连接拥有：`StreamChanges` 只排空一次（`state/changes.ts`），并按名称使查询失效。领域代码不为被 poke 的状态写失效逻辑。
- 键控 watch（`WatchFile`、`WatchProjectFiles`）属于暴露其所保持新鲜的查询的服务，作为这些 query atom 的依赖：watch 恰在查询被观察时打开。没有组件挂载 watch，没有 hook 拥有流 fiber。

### 查询

- 通过 `useAtomValue(…)` 读取 query 成员上的服务器状态（`client.Projects.InspectProject(input)`；其值是查询状态；从 `.result` 渲染）或服务只读 atom 上的状态。
- 直接从 `Result` 渲染加载、成功和失败。
- 用纯函数、`useMemo` 或派生 atom 派生转换视图。不要将查询结果复制到可写状态。
- 查询必须是观察性的。读取或挂载它不得导致安装、下载、进程启动或其他产品变更。
- 命令式一次性读取（提及搜索、粘贴图片解析）通过运行时 action 使用 `QueryClient.fetch`；它们仍是查询。

### 变更

- 用 `useAtomSet(client.Projects.CreateProject)`（mutation 成员即 atom）从导致变更的用户事件触发变更；参数是载荷。
- 若 UI 显示变更的挂起/失败状态，用 `useAtomValue` 读取 mutation atom 的 `Result`。不要用 `busy`/`error` `useState` 或 `try/finally` 记账包裹调用。
- 优先值模式。仅当事件处理器确实需要返回的成功值用于即时一次性控制流时，才用 `{ mode: "promise" }`。promise 不是状态存储，不得用于镜像加载、错误、进度或查询数据。
- 对长时间运行的工作，变更应确认或返回操作 ID。进度和终态属于查询，不属于 mutation promise。
- 组合操作在作为通用产品能力时属于 ACN；client-common 仅在它是独立完整能力的用例特定编排时才组合它。
- 当该组合命令具有可复用的挂起、失败、作用域、重试或同步生命周期时，使用 Effect 支持的 Mutation；当仅其直接调用者需要执行结果时，使用普通 Effect。

### 服务

当领域具有连接生命周期状态、常驻资源（键控 watch）、带依赖的可复用操作或有状态客户端拥有的用例时，存在客户端服务（Tag + `Layer.scoped`）。服务暴露只读 atom 和 Effect；hook 投影它们（`client.runtime.atom(Tag)`），绝不构造它们。会话、项目、provider 认证、用量和技能无需服务：hook 直接物化其定义。

## 共享边界

可复用的 query atom、mutation action、状态派生和领域 hook 属于 client-common。CLI、web 和 desktop 应提供渲染和平台交互，而非独立的 RPC 状态系统。