# 会话与轮次

三个实体构成一次对话的最小逻辑模型。字段名采用下划线形式；RPC 结果可投影为别名，例如 `sessionId`、`title`、`updatedAt` 分别对应 `id`、`name`、`updated_at`。

## 对照表

本模型只约定对外投影的逻辑字段与关系，不约束物理表结构、索引或存储引擎。消费方可增删实现字段，但对外投影必须保持规范列的语义。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| session | `id`（整数）、`name`（标题）、`activity`（缺省 `research`）、`created_at`、`updated_at`；另有 workspace 关联、软删除、profile 快照等内部字段 | 按最小字段实现 | 子集（内部字段） |
| turn | `id`、`session_id`、`seq`（与 `session_id` 组成唯一约束）、`status`（`pending` / `running` / `done` / `failed`）、时间戳 | 符合规范 | 规范 |
| message 归属 | 内部经 step 分层，消息挂 `step_id` | 符合规范 | 规范 |
| message 字段 | `role`（`user` / `assistant` / `tool` / `system`）、`content`、`created_at`，`tool_call_id` 用于工具结果消息；正文与工具调用分表存储 | 按最小字段实现 | 子集（分表存储） |
| message.thought | 思考正文单独存储，`message.list` 回传；不进模型请求 | 符合规范 | 规范 |
| 派生结构 | compaction、fork、subagent 属于 agent 内部能力 | 不实现 | 子集 |

差异性质定义见仓库根 `README.md`。
