# 会话树契约（归档版本）

本文件保存消息链契约之前的会话树版本，供对照历史实现与历史数据使用，不代表当前行为。当前契约见 `../v1/model/history.md`、`../v1/model/session-turn.md` 与 `../v1/rpc/commands.md`。

## 存储结构

- `sessions`：会话主体，带 `deleted_at`、`created_at`、`updated_at`。
- `session_forks`：记录 `child_session_id`、`parent_session_id`、`parent_boundary_seq`，子会话以父会话的 `surface_seq` 边界继承历史，不复制父历史。
- `turns`：`id`、`session_id`、`seq`、`status`、`created_at`、`updated_at`；`seq` 在会话内单调。
- `steps`：`id`、`turn_id`、`seq`、`status`、`created_at`、`updated_at`；一次模型请求对应一个 step。
- `messages`：`id`、`step_id`、`seq`、`surface_seq`、`role`、`source`、`content_id`、`thought_id`、`created_at`、`updated_at`；`surface_seq` 按会话单调分配。
- `contents`：`id`、`content`、`created_at`；正文、思考与工具调用结果以内容 id 引用。
- `calls`：`id`、`reply_id`、`seq`、`call_id`、`name`、`arguments`、`description`、`status`、`result_id`、`error`、`category`；`reply_id` 指向 assistant 消息。
- `compactions`：`id`、`session_id`、`seq`、`start_seq`、`end_seq`、`summary_content_id`、`status`；按 `[start_seq, end_seq]` 区间在回放时替换为 checkpoint。
- `session_seq_counters`：按会话保存下一个 `seq`。

## RPC 契约

- `session.fork {session_id, boundary?}`：`boundary` 为父会话消息的 `surface_seq` 或 `"before-last-user"`，缺省为父会话最后一个已完成轮次的末尾；返回新会话行，并写 `session_forks`。
- `chat.send` 必须携带 `messages`；本轮输入取最后一条 `role=user`。
- `message.list {step_id}`：按 `seq` 返回该 step 的消息行，不区分分支。
- `session.trajectory {session_id}`：返回本会话 `turns` → `steps` → `messages` / `calls`，不含继承段。

## 回放与重生成

回放从本会话原始消息出发：有 `session_forks` 记录时递归回放父会话并截断到 `parent_boundary_seq`，沿祖先链防环；随后按 `seq` 顺序应用成功的压缩区间替换，`start_seq=0` 表示从整段历史头部替换。`system` 单独前置。

重生成以 `session.fork {boundary: "before-last-user"}` 从最后一条 `user` 消息之前派生子会话，再以原 `user` 文本在子会话上 `chat.send`。旧会话行与旧回复完整保留，但会话列表出现一条同标题的新会话。
