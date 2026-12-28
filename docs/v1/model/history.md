# 会话历史

本文件定义会话历史的调用形态、投影与回放算法。实体字段见 `session-turn.md`，差异性质定义见仓库根 `README.md`。

## 1 调用形态

历史来源与持久化是两个独立维度，不绑定。

| | 服务端重建（默认） | 调用方携带历史 |
|---|---|---|
| persisted | 回放 surface 并附本轮输入；只落本轮新增消息 | `contextMessages` 注入请求，不落库 |
| bare | 不成立（无 surface 可重建） | 整包 `messages` 透传，不落库 |

普通发送时本轮输入取 `messages` 最后一条 `role=user`；省略 `messages` 并带 `sessionId` 时进入尾巴续跑，直接复用会话尾巴链上已有的最后一条 `user` 消息，不追加新消息。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| persisted + 服务端重建 | 回放 surface 并附本轮输入；只落本轮新增消息 | 符合规范 | 规范 |
| persisted + 尾巴续跑 | 省略 `messages`，复用尾巴链上最后一条 `user`；`chat.send` 结果返回 `tail_message_id` 与 `last_user_message_id` | 符合规范 | 规范 |
| persisted + 调用方携带 | `contextMessages` 注入请求，不落库 | 未实现 | 子集 |
| bare + 调用方携带 | 整包 `messages` 直接作为请求，不落库；单次模型请求 | 未实现 | 子集 |
| bare + 服务端重建 | 不成立 | 不成立 | — |

bare 形态不校验调用方历史的 `tool_call_id` 配对；消息是否落库属于实现细节。

## 2 投影

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 消息链 | `messages` 按 `prev_message_id` 从链首到尾巴串起会话的全部可见历史；共享前缀只存一份 | 符合规范 | 规范 |
| surface | 模型可见历史：从最近可达压缩锚点之后开始，按链顺序回放消息，附工具调用与工具结果配对 | 符合规范；无压缩锚点 | 子集 |
| trajectory | 按 `turn_id` / `step_id` 与组内序号投影轮次、步骤、消息和调用；工具结果在调用行的 `result` | 符合规范；调用行另带 `reply_id`，无 `description`、`status`、`error`、`category` | 子集 |
| system | 不进 surface，请求时单独前置 | 符合规范 | 规范 |

## 3 回放算法

步骤：

1. 从会话行的 `tail_message_id` 沿 `prev_message_id` 回溯至链首，再反转为从旧到新的消息序列；用已访问集合防环。
2. 在链上找到 `covers_until_message_id` 可达的最近压缩锚点，surface 从该锚点之后的第一条消息开始，并置入锚点摘要作为 checkpoint 节点。
3. 从 `calls` 按 `reply_id` 取助手消息的工具调用，附带到对应 assistant 节点；工具结果取 `role=tool` 消息的 `content`，按 `tool_call_id` 与调用成对。
4. `system` 单独前置，拼上 surface 节点与本轮 pending 输入；轮次续跑时不再追加 pending 输入。
5. 废弃尾巴保留在库中，可以通过其 `tail_message_id` 单独读取历史；新尾巴从分支点沿共享前缀回放，自动继承前缀上的压缩锚点。

## 4 不变量

- 原始消息行不改写；压缩与遮蔽只作用于 surface 投影。
- `tool_calls` 与 `tool` 结果按 `call_id` 成对，工具结果按调用顺序回灌。
- 废弃尾巴不再追加消息；`session.list` 默认只列 `discarded_at` 为空且未进回收站的行。
- 一轮只追加本轮新增消息，回放结果不回写为消息。
- 步骤对应一次模型请求；工具循环中的后续请求另起步骤。

## 5 重生成

重生成复用最后一条 `user` 消息，不新建用户消息：

1. `session.discard {session_id}` 将当前尾巴标为废弃，旧回复留在库中。
2. `session.branch {session_id, from_message_id}` 从该 `user` 消息处分出新尾巴，新会话的 `tail_message_id` 指向该消息。
3. `chat.send {session_id}` 省略 `messages`，从新尾巴指向的 `user` 消息之后生成回复。

连续多次重生成时，每次都废弃前一条尾巴并从同一条 `user` 消息分叉，会话列表只出现最新的活跃叶子。路由记录不随尾巴废弃。

## 6 chat.send 结果

结果为 assistant 消息对象；会话靠 cursor 延续，本轮 session 成为后续省略 `sessionId` 调用的默认值。

| 字段 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `role` / `content` | 固定 `assistant` / 回复文本 | 符合规范 | 规范 |
| `tool_calls` / `finish_reason` | 模型原始回复字段，存在时返回 | 最终回复无调用时不返回 | 子集 |
| `tail_message_id` / `last_user_message_id` | 持久化会话的尾巴与最后一条用户消息 id | 符合规范 | 规范 |
| `stepId` / `sessionId` / `messageId` | 不返回 | 不返回 | 规范 |
| cursor 延续 | 省略 `sessionId` 时用本轮 session | 显式携带 `sessionId` | 子集 |
