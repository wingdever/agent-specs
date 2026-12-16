# RPC 命令

命令名采用 `<domain>.<verb>` 形式，参数与结果为 JSON 对象。`sessionId` 可为整数或字符串。

## 对照表

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `chat.send` | 严格 schema，`additionalProperties: false`，未知字段拒绝；另有 preset（`agentId`）、工具白名单、活动类型、资料注入 | 符合规范 | 子集（preset/白名单等能力） |
| `session.list` | 多 workspace 与软删除，支持 workspace 过滤与包含已删除开关 | 符合规范 | 子集（多 workspace 能力） |
| `message.list` | 按 `step_id` 列出消息 | 符合规范 | 规范 |
| `models.capabilities` | 按 `model` 查询能力，返回上下文窗口、effort 等 | 符合规范 | 规范 |
| `fs.read` | 读取文件，结果含 `path`、`isDirectory`、`truncated`、`content` | 符合规范 | 规范 |
| `fs.write` / `fs.list` | 工具层提供，RPC 层不暴露 | 符合规范 | 规范 |
| `config.get` | 返回完整 settings（providers 在独立配置，不含在内） | 符合规范 | 规范 |
| `config.set` | 参数以 `payload` 包裹 | 符合规范 | 规范 |
| `config.providers.get` / `config.providers.upsert` | 读写 provider 配置，写入以 `payload` 包裹；`type` 参数（`llm`/`asr`/`t9n`，缺省 `llm`）按用途分流到对应配置文件 | 符合规范 | 规范 |
| `control.confirm` | 服务端 challenge：以 `confirmationId` 确认，决策在服务端 | 符合规范 | 规范 |

差异性质定义见仓库根 `README.md`。

## 工具名与命令名

`fs.read`、`fs.write`、`fs.list` 同时是命令名与工具调用名。模型发起工具调用时使用同名 `function.name`，参数中的 `path` / `text` 与命令参数一致；工具结果以 `tool` 角色消息回灌模型，`tool_call_id` 对应调用 `id`。

## 路径语义

`path` 是相对 workspace 根的 POSIX 风格路径。实现必须拒绝绝对路径、上级目录穿越与超出 workspace 的解析结果；空字符串表示 workspace 根目录。
