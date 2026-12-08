# 自定义端点

在 `~/.magnitude/config.json` 中添加一个兼容 OpenAI 的 Chat Completions 端点。声明连接和希望 Magnitude 暴露的模型，然后保存文件。Magnitude 会自动应用有效变更。

## 示例

在 `providers` 下添加端点，保留文件中已有的其他字段。此示例配置 OpenRouter 与 GLM 5.2：

```json
{
  "providers": {
    "openrouter": {
      "displayName": "OpenRouter",
      "connection": {
        "baseUrl": "https://openrouter.ai/api/v1",
        "authentication": {
          "type": "bearer",
          "credential": {
            "type": "environment",
            "variable": "OPENROUTER_API_KEY"
          }
        }
      },
      "models": {
        "z-ai/glm-5.2": {
          "displayName": "GLM 5.2",
          "contextWindow": 1048576,
          "maxOutputTokens": 128000,
          "capabilities": {
            "reasoning": {
              "efforts": ["high", "xhigh"],
              "defaultEffort": "high"
            }
          }
        }
      }
    }
  }
}
```

启动 Magnitude 前设置引用的凭据：

```bash
export OPENROUTER_API_KEY="your-key"
```

## 配置结构

```ts
type CustomEndpointsConfig = {
  providers?: Record<string, { // 稳定的端点键
    displayName: string
    connection: {
      baseUrl: string
      authentication:
        | { type: "none" }
        | { type: "bearer"; credential: EnvironmentCredential }
        | { type: "header"; name: string; credential: EnvironmentCredential }
      headers?: Record<string, string>
    }
    models: Record<string, { // 发送到端点的精确模型 ID
      displayName: string
      contextWindow: number
      maxOutputTokens: number
      capabilities?: {
        vision?: boolean
        reasoning?: {
          efforts: string[]
          defaultEffort: string
        }
      }
    }>
  }>
}

type EnvironmentCredential = {
  type: "environment"
  variable: string
}
```

对任意端点：

- 使用其 API 根地址作为 `baseUrl`，不要包含 `/chat/completions`。
- 使用每个模型的精确 API 模型 ID 作为 `models` 下的键。
- 声明模型实际的上下文和输出限制。
- 通过环境变量引用密钥，不要存储在文件中。

保存文件后，配置的模型会出现在 Magnitude 的常规模型选择器中。移除已选端点或模型会清空该模型槽位，且不会选择替代项。恢复相同的键会使模型再次可用，但不会重新选中它。