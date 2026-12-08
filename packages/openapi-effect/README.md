# `@magnitudedev/openapi-effect`

为 Magnitude 包提供严格、Effect 原生的 OpenAPI 3.1 编译。

该包用 Effect Schema 解码 OpenAPI 文档，将其规范化为带类型的协议 IR，并生成 Effect Schema 声明、Effect `HttpApi` 声明、操作描述符和确定性的生成清单。不支持的语义通过带类型的 Effect 错误通道失败。

```ts
import { Effect } from "effect";
import {
  compileOpenApi,
  OpenApiEffectConfig,
} from "@magnitudedev/openapi-effect";

const config = new OpenApiEffectConfig({ apiName: "ExampleApi" });
const generated = await Effect.runPromise(compileOpenApi(document, config));
```

唯一无类型的边界是传给 `compileOpenApi` 的原始文档值；之后所有阶段都使用经 Schema 解码的值。编译器不执行任何文件系统写入。