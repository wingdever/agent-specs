# 会话与消息链

会话是消息链的一条尾巴；消息按 `prev_message_id` 串成链，轮次与步骤由消息上的分组字段投影得出。字段名采用下划线形式，RPC 结果里的实体行照用，不另给别名（见 `../rpc/commands.md`「结果形状」）。

## 对照表

本模型只约定对外投影的逻辑字段与关系，不约束物理表结构、索引或存储引擎。消费方可增删实现字段，但对外投影必须保持规范列的语义。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| session | `id`（整数）、`name`（标题）、`activity`（缺省 `research`）、`tail_message_id`、`discarded_at`、`deleted_at`、`created_at`、`updated_at`；另有 workspace 关联、profile 快照等内部字段 | `tail_message_id` 与 `discarded_at` 按同语义实现；无 workspace 与 profile 快照 | 子集（内部字段） |
| 尾巴废弃 | `session.discard {session_id}` 将尾巴标为 `discarded_at`；废弃尾巴不再追加消息，`session.list` 与 `session.trajectory` 默认不列 | 符合规范 | 规范 |
| 分支 | `session.branch {session_id, from_message_id}` 从链上指定消息处分出新尾巴，新会话的 `tail_message_id` 指向该消息；共享前缀只存一份 | 符合规范 | 规范 |
| message 链 | `prev_message_id` 指向前驱消息；链首为空；多个消息可指向同一前驱形成分支 | 符合规范 | 规范 |
| 分组字段 | `turn_id`、`step_id` 为消息的分组标记，`turn_seq`、`step_seq` 为组内序号；轮次与步骤由消息投影，不设独立链 | 符合规范 | 规范 |
| message 字段 | `role`（`user` / `assistant` / `tool` / `system`）、`content`、`thought`、`tool_call_id` 用于工具结果消息；正文与思考直接存文本 | 符合规范 | 规范 |
| calls | 独立表，`reply_id` 指向 assistant 消息；工具结果以 `role=tool`、`tool_call_id` 的消息挂在链上 | 符合规范 | 规范 |
| compaction | 独立压缩锚点，`covers_until_message_id` 指向摘要替代的最后一条消息；锚点按链上可达性被子分支继承 | 无压缩 | 子集 |

差异性质定义见仓库根 `README.md`。
