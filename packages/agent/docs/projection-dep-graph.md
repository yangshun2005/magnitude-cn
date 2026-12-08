# CodingAgent 投影依赖图

```mermaid
flowchart TD

    SessionContext[SessionContext]
    WorkingState([WorkingState])
    Turn[Turn]
    Fork[Fork]
    Memory([Memory])
    Display([Display])

    SessionContext --> Memory
    Fork -.->|completed| WorkingState
    Fork -.->|created| Memory
    Fork -.->|completed| Memory
    Fork -.->|completed| Display
```

## 图例

- `[Name]` - 标准投影
- `([Name])` - Fork 投影（每个 Fork 独立的状态）
- `A --> B` - B 读取 A
- `A -.->|signal| B` - B 订阅来自 A 的信号