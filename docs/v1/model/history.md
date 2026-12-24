# 会话历史

本文件定义会话历史的调用形态、投影与回放算法。实体字段见 `session-turn.md`，差异性质定义见仓库根 `README.md`。

## 1 调用形态

历史来源与持久化是两个独立维度，不绑定。

| | 服务端重建（默认） | 调用方携带历史 |
|---|---|---|
| persisted | surface + 本轮输入 | `contextMessages` 注入请求，不落库 |
| bare | 不成立（无 surface 可重建） | 整包 `messages` 透传，不落库 |

本轮输入取 `messages` 最后一条 `role=user`；服务端重建形态下其余元素不参与请求。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| persisted + 服务端重建 | 回放 surface 并附本轮输入；只落本轮新增消息 | 符合规范 | 规范 |
| persisted + 调用方携带 | `contextMessages` 注入请求，不落库 | 未实现 | 子集 |
| bare + 调用方携带 | 整包 `messages` 直接作为请求，不落库；单次模型请求 | 未实现 | 子集 |
| bare + 服务端重建 | 不成立 | 不成立 | — |

bare 形态不校验调用方历史的 `tool_call_id` 配对；消息是否落库属于实现细节。

## 2 投影

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| transcript | 原始消息 append-only；压缩与遮蔽不改原文 | 符合规范 | 规范 |
| surface | 模型可见历史：原始消息按序回放并应用遮蔽区间 | 按序回放、工具调用配对与 fork 继承截断，无压缩 | 子集 |
| system | 不进 surface，请求时单独前置 | 无 system 前缀 | 子集 |

## 3 回放算法

```mermaid
flowchart TB
    A["读本会话原始消息<br/>按 surface_seq 升序"] --> B{"有 fork 继承？"}
    B -->|是| C["递归回放父会话<br/>截断到 parent_boundary_seq<br/>祖先链防环"]
    B -->|否| D["本会话节点"]
    C --> D
    D --> E["按 seq 应用成功压缩<br/>区间替换为 checkpoint<br/>start_seq=0 吸收继承段"]
    E --> F["请求 = system + surface + pending"]
```

步骤：

1. `surface_seq` 按 session 单调分配且不复用；跨会话定位用 `(sessionId, surface_seq)`。
2. fork 子会话递归回放父会话，截断到 `parent_boundary_seq`，沿祖先链防环。
3. 按 `seq` 顺序应用成功的压缩：把 `[start_seq, end_seq]` 替换为 checkpoint；`start_seq=0` 表示从整段历史头部替换。
4. `system` 单独前置，拼上 surface 节点与本轮 pending 输入。

`session.fork` 的 `boundary` 决定继承边界：整数为父会话某条消息的 `surface_seq`（含该消息），`"before-last-user"` 为最后一条 `user` 消息之前（不含该条与其后的回复），缺省为最后一个已完成轮次的末尾。子会话的 `parent_boundary_seq` 存边界对应序号，回放时截断到该处；父会话后续新增消息不影响子会话。重试时以 `boundary: "before-last-user"` 派生子会话，再以原 `user` 文本对该子会话调 `chat.send`，模型收到的历史不含被重试的旧回复，原会话与旧回复完整保留。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| fork 继承与冻结 | 子会话继承父会话截至边界的历史；父后续变化不影响子 | 符合规范 | 规范 |
| 压缩 checkpoint 替换 | 区间替换为摘要节点，原始行保留 | 未实现 | 子集 |

## 4 不变量

- 原始消息行不改写；压缩与遮蔽只作用于 surface 投影。
- `tool_calls` 与 `tool` 结果按 `call_id` 成对，工具结果按调用顺序回灌。
- 一轮只追加本轮新增消息，回放结果不回写为消息。
- step 对应一次模型请求；工具循环中的后续请求另起 step。

## 5 chat.send 结果

结果为 assistant 消息对象；会话靠 cursor 延续，本轮 session 成为后续省略 `sessionId` 调用的默认值。

| 字段 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `role` / `content` | 固定 `assistant` / 回复文本 | 符合规范 | 规范 |
| `tool_calls` / `finish_reason` | 模型原始回复字段，存在时返回 | 最终回复无调用时不返回 | 子集 |
| `stepId` / `sessionId` / `messageId` | 不返回 | 不返回 | 规范 |
| cursor 延续 | 省略 `sessionId` 时用本轮 session | 显式携带 `sessionId` | 子集 |
