# Providers

Provider 系统横跨三个包：
- `packages/ai` — 与 Provider 无关的契约（`Provider`、`ModelCatalog`、`BoundModel`、`BaseCallOptions`）。
- `packages/providers` — 具体实现、注册表/聚合，以及 `ProviderClient` 构建。
- `packages/sdk` — 面向客户端的 RPC 边界。客户端通过 ACN 和 SDK 访问 Provider，绝不直接导入 `ai` 或 `providers`。

## Provider 契约

`Provider<TModel>`：`id`、`displayName`、`catalog`、`discoverModelProperties(request)`、`bindModel(id, options?)`、`classifyModelFamily(model)`。托管 Provider 立即返回其权威的已解析属性；运行时 Provider 可按需执行发现。扩展是独立接口：`WebSearchExtension`、`UsageExtension`。

`BaseCallOptions`：`maxTokens`、`toolChoice`、`reasoningEffort`、`generateToolCallId`。Provider 专属选项在 `bindModel` 时通过 `wrapAsBaseModel` 固化——消费者只能看到 `BoundModel<BaseCallOptions>`。

目录资格因 Provider 而异。托管目录可能排除其不支持的模型。ICN 绑定适配器由 `@magnitudedev/icn` 拥有，但它不发布产品可选的本地目录。ACN 仅从已下载产品的 `LocalModelInventory` 条目派生本地 Provider 目录条目，并可能保留带有类型化禁用原因的非可选条目。

## 模型家族分类

所有 Provider 共用家族注册表中的同一个 `classifyModelFamily` 函数。不要编写 Provider 专属分类器。

共享分类器将模型 ID 分词为原子，并使用弹性符号（`lit`、`sep`、`dot`、`num`、`ver`、`opt`）与模式定义匹配。模式在原子流中任意位置匹配，因此同一模式可匹配不同 Provider 中带不同前缀/后缀的模型 ID。

规则：
- 使用灵活符号，而非精确字符串匹配。`num`/`ver` 匹配任意数字/版本段。`opt` 匹配可选段。这样一个模式即可覆盖 `glm-5.1`、`glm-5.2`、`provider/glm-5.1-instruct` 等变体。
- 通过扩展家族注册表中的 `FAMILY_DEFINITIONS` 添加新家族，而非添加逐 Provider 逻辑。
- 家族分类用于丰富目录元数据，不是可用性门槛。本地别名、服务 ID、显示名称和文件名是任意的，不得作为家族证据。本地分类仅使用解析出的架构/分词器/基础模型元数据，否则省略 `modelFamilyId`；不要使用 `"unknown"` 哨兵值。
- 分类器不得添加 Provider 专属匹配。模式使用弹性符号，一致且足够灵活，可在不同 Provider ID 格式间匹配同一家族。

## 新增 Provider 步骤

托管 Provider 通常使用 `packages/providers/src/<name>/` 下的文件：`contract.ts`、`catalog.ts`、`models.ts`、`errors.ts`、`provider.ts`、`index.ts`。ICN 推理适配器应放在 `packages/icn/src/provider/`，与其绑定的私有清单和生命周期服务并列。

1. `contract.ts` — 由 Effect Schema 派生的可序列化模型信息、选项类型和错误形状。本地模型与传输无关；ICN 运行时事实仍由 ICN 服务拥有。
2. `catalog.ts` — `ModelCatalog<TModel>`：获取端点、用 `classifyModelFamily` 分类、过滤未分类项、TTL 缓存。跨进程缓存使用 `makeFileBackedModelCatalog`。
3. `models.ts` — OpenAI 兼容 Provider 使用 `NativeChatCompletions.model(...)`。Provider 专属选项用 `Option.define`。用 `wrapAsBaseModel` 隐藏它们。
4. `errors.ts` — `classifyRejectedResponse` 将 Provider 错误映射为 `ProviderRejection` 变体。
5. `provider.ts` — 构造 `Provider<TModel>`（以及适用的状态/扩展）。导出 `PROVIDER_ID`。本地 Provider 的绑定流必须持有其获取的运行时租约，直到响应事件流终止。
6. 在 `registry.ts` 中注册，从 `index.ts` 导出。
7. 接入 `packages/providers/src/provider-client.ts` 中的 `createProviderClient()`。

非 OpenAI 兼容 Provider：自定义协议命名空间 + 直接使用 `Model.define`。