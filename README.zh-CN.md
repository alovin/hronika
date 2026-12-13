<p align="center">
  <img src="brand/svg/hronika-banner.svg" alt="hronika" width="100%" />
</p>

<h2 align="center">给 AI agent 的版本控制。</h2>

<p align="center"><a href="README.md">English</a> · <a href="README.ar.md">العربية</a> · 简体中文</p>

> 本文件是 [英文 README](README.md) 的简体中文译文，由 alovin 的 Fork 添加；原项目作者为 JigJoy，许可证见 [LICENSE](LICENSE)（MIT）。

Hronika 把每一次推理和每一次工具调用都保存为一个检查点（checkpoint）。当 agent 的上下文变得混乱或过长时，你可以退回到更早的检查点，而不是从头重跑。

## 目录

- [快速开始](#快速开始)
- [TypeScript SDK](#typescript-sdk)
- [Go SDK](#go-sdk)
- [API 参考](#api-参考)
- [使用边界](#使用边界)

## 安装

```bash
npm install hronika
```

需要 Node.js 20 或更新版本。

## 快速开始

在 [Hronika 平台](https://app.hronika.io) 创建一个 API key 和一个项目，把两者存进 `.env`：

```bash
HRONIKA_API_KEY=sk-your-key
HRONIKA_PROJECT_ID=your-project-id
```

两个 SDK 都会读取这个文件。第一次保存时，会在该项目下创建对应的 agent。

### TypeScript 示例

```ts
import { createHronika } from "hronika";

const hronika = createHronika();

await hronika.save({
  agentId: "super-bot",
  type: "inference_request",
  parameters: {
    model: "claude-opus-5-5",
    max_tokens: 1024,
    messages: [{ role: "user", content: "What is the capital of France?" }],
  },
});

await hronika.save({
  agentId: "super-bot",
  type: "inference_result",
  result: { content: [{ type: "text", text: "Paris." }] },
});

await hronika.undo("super-bot");
await hronika.redo("super-bot");
```

### Go 示例

```go
package main

import (
    "context"
    "log"

    hronika "github.com/jigjoy-ai/hronika/sdks/go"
)

func main() {
    client, err := hronika.New(hronika.Options{})
    if err != nil {
        log.Fatal(err)
    }
    ctx := context.Background()
    _, err = client.Save(ctx, hronika.CheckpointInput{
        AgentID: "super-bot",
        Type: hronika.InferenceRequest,
        Parameters: map[string]any{
            "model": "your-model",
            "messages": []map[string]string{
                {"role": "user", "content": "What is the capital of France?"},
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    _, err = client.Save(ctx, hronika.CheckpointInput{
        AgentID: "super-bot",
        Type: hronika.InferenceResult,
        Result: map[string]any{"text": "Paris."},
    })
    if err != nil {
        log.Fatal(err)
    }
    if _, err = client.Undo(ctx, "super-bot"); err != nil {
        log.Fatal(err)
    }
    if _, err = client.Redo(ctx, "super-bot"); err != nil {
        log.Fatal(err)
    }
}
```

## TypeScript SDK

[TypeScript SDK](sdks/typescript/README.md) · [快速入门](https://docs.hronika.io/docs/quickstart)

## Go SDK

[Go SDK](sdks/go/README.md) · 需要 Go 1.22 或更新版本，无外部依赖。

```bash
go get github.com/jigjoy-ai/hronika/sdks/go
```

## API 参考

可以用任何语言调用 HTTP API：[API 参考](https://docs.hronika.io/docs/api-reference)。

指南：[docs.hronika.io](https://docs.hronika.io/docs)

## 使用边界

- 本仓库开源的是 SDK 与 API 客户端（MIT）；检查点的存储是 Hronika 的托管服务，不在本仓库内，目前没有自托管选项。
- 每一次推理与工具调用的输入、结果都会发送到 Hronika 的托管 API。接入前请先确认这符合你的数据处理要求，尤其是涉及客户数据或受监管数据的 agent。
- API key 只放在本地 `.env` 里，不要提交进仓库。
- 当前模型是线性的检查点列表加一个可移动游标（undo/redo），不是 Git 那种可分支、可合并的版本图。

## 许可证

[MIT](LICENSE)
