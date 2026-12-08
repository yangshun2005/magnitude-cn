# 测试

测试使用 [vitest](https://vitest.dev/) 和 [@effect/vitest](https://effect.website/docs/testing)，以 Effect 原生方式管理生命周期。

```bash
bunx --bun vitest run          # 运行所有测试
bunx --bun vitest              # 监听模式
```

## 结构

- **`src/test-harness/__tests__/`** — 测试工具自身的测试（验证测试工具的机制正常工作）
- **`tests/`** — Agent 集成测试，使用测试工具验证 Agent 行为

## 编写测试

测试使用 `@effect/vitest` 的 `it.live()` 和 `TestHarness` Effect 服务：

```typescript
import { describe, it, expect } from '@effect/vitest'
import { Effect } from 'effect'
import { TestHarness, TestHarnessLive } from '../src/test-harness/harness'

it.live('my test', () =>
  Effect.gen(function* () {
    const h = yield* TestHarness
    yield* h.user('hello')
    const completed = yield* h.wait.turnCompleted(null)
    expect(completed.result.success).toBe(true)
  }).pipe(Effect.provide(TestHarnessLive()))
)
```

`TestHarnessLive` 接受选项，用于自定义工具覆盖、种子文件、会话上下文等。