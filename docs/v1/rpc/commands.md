# RPC 命令

命令名采用 `<domain>.<verb>` 形式，参数为 JSON 对象；结果为 JSON 对象，列表读取（`session.list`、`message.list`、`session.trajectory` 等）为 JSON 数组。`sessionId` 可为整数或字符串。结果形状的通则见下文「结果形状」。

## 对照表

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `chat.send` | 严格 schema，`additionalProperties: false`，未知字段拒绝；带 `messages` 时先追加用户输入再生成，省略 `messages` 并带 `sessionId` 时复用尾巴链上的最后一条 `user` 消息；结果附 `tail_message_id` 与 `last_user_message_id`；另有 preset（`agentId`）、工具白名单、活动类型、资料注入 | 认 `messages`、`sessionId`、`model`、`effort`、`agentId`；另认 `search`、`uiCommands`（扩展，客户端先查 `control.catalog`）；绑定设备目录经 `session.create`，`chat.send` 不认 `workspacePath` | 子集（preset/白名单等能力） |
| `control.catalog` | `{domain?, withParams?}` → 命令描述数组，按名字排序；每项至少 `{name, domain}`，`withParams` 时带 `params`（JSON Schema） | 符合规范；描述只有 `name`、`domain`、`params`，`params` 只列参数名（值不限、不收其它字段）；无 actor 与 scope 过滤 | 子集 |
| `control.describe` | `{name}` → 单个命令的描述，带 `params` | 符合规范，形状同上 | 子集 |
| `session.list` | `{workspace_id?, includeDeleted?, includeDiscarded?}` → 会话行数组，按 `updated_at` 倒序；默认只列 `discarded_at` 为空且未进回收站的行；行字段见下文 | 符合规范；行另带 `model`、`workspace_path`；按目录过滤用 `workspacePath`（扩展），不认 `workspace_id` | 子集（多 workspace 能力） |
| `session.create` | `{payload: {workspace_id, name, activity?, profile_id?, …}}` → 新会话行；`workspace_id` 必填（缺则 `invalid_params`），客户端从 `workspace.list` 取；随后以新行的 `id` 调 `chat.send` | 无 workspace 实体，不认 `workspace_id`；认 `name`、`profile_id`（智能体，缺省 `main`）与 `workspace_path`（扩展，绑定设备目录）；`profile_id: auto` 拒绝（自动选择只经 `chat.send`，新 id 随 `routed` 事件给出） | 子集 |
| `session.discard` | `{session_id}` → 标记废弃的会话行；废弃尾巴不再追加消息，`session.list` 默认不列 | 符合规范 | 规范 |
| `session.branch` | `{session_id, from_message_id}` → 新会话行；新尾巴的 `tail_message_id` 指向链上指定消息，与父会话共享前缀；父会话保持原样 | 符合规范 | 规范 |
| `session.trajectory` | `{session_id}` → 按可见链分组投影：`[{id, seq, status, steps: [{id, seq, status, messages: [消息行], calls: [调用行]}]}]`；工具结果在调用行的 `result`，`messages` 里没有 `tool` 行 | 符合规范；调用行另带 `reply_id`（所属 assistant 消息），无 `description`、`status`、`error`、`category` | 子集 |
| `session.update` | `{payload: {id, name?, description?, …}}`，改会话字段 | 只认 `name` | 子集 |
| `session.delete` | `{payload: {id, hard?}}`；缺省软删除（标记 `deleted_at`，可恢复），`hard: true` 连同所有行彻底删除 | 符合规范；软删除的会话 30 天后自动清除 | 规范 |
| `session.restore` | `{payload: {id}}`，撤销软删除 | 符合规范 | 规范 |
| `agent.list` | `{main, agents}`：`main` 为缺省智能体，`agents` 为其余 profile，各项为完整 profile | `{agents}`：`main` 在首位，各项只有 `id`/`name`/`description`/`tools`；隐藏 profile 不列出 | 子集（结果形状） |
| `agent.get` | `{id}`；缺省或 `main` 返回缺省智能体，不存在返回 `null` | 不存在时报错；另返回 `builtin`/`custom`/`hidden` | 子集 |
| `agent.upsert` | `{payload: {id?, name, identity, persona, instructions, provider, model, effort, tools, …}}`；缺省 `id` 即 `main`；先校验全部文件再写入 | 只认 `id`/`name`/`description`/`instructions`/`tools`，其余字段原样保留；`description` 是扩展 | 子集 |
| `agent.delete` | `{id}`；`main` 不能删；返回 `{deleted: true}` | 删用户目录；同名内置项随之恢复，另返回 `restoredBuiltin` | 规范 |
| `message.list` | `{step_id, session_id?}` → 该 step 的消息行数组，按 `seq`；带 `session_id` 时只返回该尾巴链路上的消息，避免共享前缀步混入其它分支的回复 | 符合规范；含工具结果行（`role: tool`，带 `tool_call_id`） | 子集 |
| `models.capabilities` | 按 `model` 查询能力，返回上下文窗口、effort 等 | 符合规范 | 规范 |
| `fs.read` | 读取文件，结果含 `path`、`isDirectory`、`truncated`、`content` | 符合规范 | 规范 |
| `fs.write` / `fs.list` | 工具层提供，RPC 层不暴露 | 符合规范 | 规范 |
| `config.get` | 返回完整 settings（providers 在独立配置，不含在内） | 符合规范 | 规范 |
| `config.set` | 参数以 `payload` 包裹 | 符合规范 | 规范 |
| `config.providers.get` / `config.providers.upsert` | 读写 provider 配置，写入以 `payload` 包裹；`type` 参数（`llm`/`asr`/`t9n`，缺省 `llm`）按用途分流到对应配置文件 | 符合规范 | 规范 |
| `control.confirm` | 服务端 challenge：以 `confirmationId` 确认，决策在服务端 | 符合规范 | 规范 |

Profile 的文件与字段见 `../config/agents.md`。

差异性质定义见仓库根 `README.md`。

## 结果形状

客户端读一个会话的路径只有四步：`session.list` 列出、`session.trajectory` 打开、`session.create` 新建、`chat.send` 发送并消费事件。两端在这四步上形状一致，客户端无需按实现分支。

- **实体行用下划线字段**，与 agent 的存储一致：会话行 `{id, name, kind, workspace_id, profile_id, tail_message_id, discarded_at, deleted_at, created_at, updated_at, …}`；消息行 `{id, prev_message_id, turn_id, step_id, turn_seq, step_seq, role, content, thought, tool_call_id, created_at, …}`；调用行 `{id, reply_id, call_id, name, arguments, result, …}`。实现可加字段，不改已有字段的名字与含义；不另给别名。
- **事件与控制字段用驼峰**（`durationMs`、`isError`、`confirmationId`），见 `events.md`。
- **时间戳**为 UTC 的 `YYYY-MM-DD HH:mm:ss.fff`，不带时区后缀。
- **写命令的结果**（`session.update`、`session.delete`、`session.restore`、`agent.upsert` 等）客户端只当作成功与否，之后重新读取；结果的具体字段属实现自由（agent 返回更新后的行，mobile-agent 返回 `{ok}` 等计数）。
- **状态值**按 agent：轮次与步 `running` → `succeeded` / `failed`，被用户停止仍为 `succeeded`。

## 能力发现

客户端在用一端独有的命令或参数之前，先调 `control.catalog {withParams: true}`：命令不在列表里就不显示对应功能，参数不在该命令的 `params.properties` 里就不发送。这不是版本协商：列表只陈述"此刻有什么"，不交换版本号，也不改变任何命令的行为。各实现的 `control.catalog` 应与其清单（`fixtures/v1/impl/<impl>.json`）的 RPC 列表一致（agent 按调用方身份过滤，列出的是该调用方可见的部分）。

## 工具名与命令名

`fs.read`、`fs.write`、`fs.list` 同时是命令名与工具调用名。模型发起工具调用时使用同名 `function.name`，参数中的 `path` / `text` 与命令参数一致；工具结果以 `tool` 角色消息回灌模型，`tool_call_id` 对应调用 `id`。

## 路径语义

`path` 是相对 workspace 根的 POSIX 风格路径。实现必须拒绝绝对路径、上级目录穿越与超出 workspace 的解析结果；空字符串表示 workspace 根目录。
