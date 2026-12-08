# Event Engine

`@magnitudedev/event-engine` 通过投影结算事件日志，并将其释放给 worker。
一个引擎实例持有一个日志。

它提供：

- 应用选定的事件判别器和类型化细化选择器；
- 独立的、由 Schema 支撑的根地址空间和子地址空间；
- 值相等的地址、编码后的地址文档、目标以及显式匹配；
- 单例投影和按地址分区的投影，具有确定性结算；
- 显式的单例读取、按地址读取、当前地址读取和完整条目读取；
- 未分区的 worker 和独立准入的按地址分区 worker 通道，其
  处理器可以要求 Effect 服务，在构建或打开引擎时提供；
- 每个通道内有序工作，通道间并发推进，以及按地址、
  地址匹配或 worker 中断；
- 原子事务：读取已结算状态、做出决策，并将任意数量的事件作为一个整体接受；
- 引擎族信号定义，具有显式的投影发布者能力；
- 同步投影信号级联，具有类型化载荷和来源/地址溯源；
- 信号触发的投影和 worker，包括信号路由的 worker 通道准入；
- ambient：日志之外的实时值，worker 更新它们，投影读取并折叠它们；
- 在事件或信号工作释放给 worker 和观察者之前的一个结算屏障；
- 通过存储无关的、按实例的事件存储端口进行持久化；
- Effect 原生的门面，具有能力分离的变更和查询；
- 对已结算投影状态的当前查询和响应式查询求值。

它不实现快照、卸载的投影字段、依赖追踪的查询
失效、类型化事件请求/回复、公开内省或多实例管理；
宿主负责打开和关闭实例。

## 信号

信号是短暂的派生发生，不是事件或保留状态。投影通过 `emits` 声明它可能发出的信号定义，
信号订阅者使用与事件订阅者相同的有序处理器 DSL。信号载荷只包含领域数据；运行时单独携带
实际的源投影、可选的源地址和时间戳。已接受的事件在 worker 或观察者收到任何触发之前，
结算其完整的投影信号级联。信号从不存储。

## Ambient

`Ambient.define({ name, initial })` 定义一个日志之外的值，语义与 event-core 相同。
投影处理器使用 `ambient.get(definition)` 同步读取当前值，并使用 `on.ambient(definition, handler)` 折叠
变化。worker 的 `update(definition, value)`（或 `runtime.update`）像事件一样在准入锁下结算：
ambient 处理器折叠该值，它们发出的信号级联并释放，不存储任何内容。一旦关闭已开始或处理器已失败，
`runtime.update` 会以 `EngineClosed` 拒绝；worker 的 `update` 不会，与它的 `emit` 一样。
每个实例从 `initial` 开始。

## 持久化

`EventStore<Event, E>` 是端口：`read`，按提交顺序的日志流，以及
`commit(events)`，原子地追加一次准入的事件。`EventStore.memory()` 是
内存存储。引擎只存储事件：每个投影的状态是日志重放到的状态，
在日志旁保留状态的宿主自行管理。

`definition.open({ store, recover })` 在存储之上构建实例：

1. 通过投影重放已存储的事件，worker 不活跃且不释放信号；
2. 使用读取器和提交的 emit 运行 `recover`；
3. 使用提交的 emit 激活 worker。

每个已接受的事件被结算，它经过的每个 worker 路由被解析，事件被
提交。只有然后才释放。整个步骤，包括提交，是不可中断的，因此
已提交的事件总是被释放。其释放仅在结算时 worker 已活跃且关闭尚未开始时
到达 worker：在激活之前结算的事件（例如 `recover` 发出的事件），或在关闭已开始后结算的事件，
不会到达任何 worker。结算或提交失败会恢复每个投影的状态
和 ambient 值，不释放任何内容。

`definition.build` 构建没有存储的实例，已接受的事件不保存在任何地方。其
worker 在 `runtime.activate()` 之前不活跃，该方法使用引擎自身的 emit 激活它们，
或 `runtime.activate({ emit })` 使用另一个 emit。引擎自身的 emit（已打开实例的 worker 使用）
仅在结算或存储失败时失败：它从不因关闭而被拒绝，因为关闭会等待通道。
一旦引擎结束，没有通道运行，因此只有逃逸其处理器的 fiber（作为守护进程 fork 或进入另一个作用域）可以 emit 或 update：
那是缺陷，调用会死亡，不存储或结算任何内容。

## 事务

`runtime.transact(({ read }) => Effect.succeed({ events, interrupts, result }))` 在准入锁下运行其主体。
其事件按顺序结算，在一次存储提交中提交并一起释放，
或者，如果主体、结算或提交失败，则都不发生。其 `interrupts`（地址、
地址匹配或 worker）在提交之后、释放之前应用，与提交处于同一个
不可中断步骤中，因此在提交期间中断调用者不会丢失任何一个。
它们到达事务之前存在的工作（运行中或排队中），而不是其
自身事件释放的工作，因此一个事务可以停止运行中的工作并启动新工作。
`runtime.accept(event)` 以相同方式接受一个事件。

引擎追踪哪个 fiber 持有其准入锁：在持有期间 fork 的 fiber 也持有它，
直到释放，引擎自身的通道 fiber 从不持有。这样的 fiber 直接通过
引擎的任何读取器读取；任何其他获取锁的调用（`accept`、`transact`、
`activate`、`interrupt`、`update`、`awaitIdle`、`close`、引擎自身的 emit 或 worker 的
`update`）会作为缺陷死亡，而不是等待自身。因此回调自身引擎的主体不会死锁；
等待需要锁的其他工作（例如 worker 的 emit）的主体仍然可能死锁。

## Worker 与关闭

worker 处理器的失败会以 `Failed` 关闭引擎，并附带其原因，即使它在
引擎的作用域关闭时失败。没有已准入的工作消失：
中断通道会给每个排队任务中断，它在运行时观察到，并
中断其运行中的处理器而不等待它，因此处理器的中断处理可能
emit。任务保留它收到的第一个中断，并通过 `interruption` 读取它：
`Interrupted`、`Closed` 或 `Removed`。未分区的 worker 没有地址，因此通过命名
worker 来中断它。`awaitIdle` 在没有通道持有工作时完成，
包括工作在此期间准入的工作以及仍在完成的通道。

一旦处理器已失败，接受、事务和公开更新会以
`EngineClosed` 拒绝，即使它启动的关闭尚未开始。

`runtime.close("closed" | "removed")` 启动关闭（除非已启动），并等待
`runtime.closed`。关闭会以 `EngineClosed` 拒绝进一步的接受、事务和公开更新，
以 `Closed` 或 `Removed` 中断每个通道，等待通道（它们可能
仍会 emit），结束响应式查询和信号流，并以闭包完成 `runtime.closed`。
它在其自己的 fiber 中运行一次：中断 `close` 的调用者只停止其等待，
关闭自身引擎的处理器会被关闭中断而不是被等待。关闭
实例的作用域会以 `Closed` 关闭它。

## 门面

```ts
const models = yield* ModelsFacade.Tag.pipe(
  Effect.provide(ModelsFacade.host({ runtime })),
)

yield* models.mutations.sync(modelId)
yield* models.queries.localStatus.get(modelId)
models.queries.localStatus.changes(modelId)
```

变更定义接收 `emit`（运行时的 `accept`，除非宿主提供另一个）、
`read`、运行时的 `interrupt` 和运行时的 `transact`。在事务主体内，
`read` 直接读取，其他调用作为缺陷死亡（见事务）。查询定义只接收
`read`；托管将每个查询转换为当前的 `get` Effect 和响应式 `changes` Stream。

托管的查询在一次准入锁获取下运行，因此其所有读取看到同一个已结算
状态，并且它在运行期间一直持有锁。`changes` 在订阅时和结算后读取，最新优先：
落后的订阅者最多有一个待处理的读取，从不每个结算一个。它在引擎关闭后
再读取一次，因此总是以最终状态结束，并且不会发出两个连续的 `Equal` 值。