# SSE 事件

## 传输

RPC 通过 `POST /api/call` 调用，请求体为 `{fn, params, callId}`。流式命令的响应为 `Content-Type: text/event-stream`，事件写成 `data: <json>\n\n`，流结束写 `data: [DONE]\n\n`；非流式命令返回 JSON。每个事件带 `callId`，用于关联请求。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 非流式响应 | 直接返回 JSON 结果 | 符合规范 | 规范 |
| `token` | `{delta}`，文本增量，按到达顺序纯追加 | 符合规范 | 规范 |
| `approval-request` | `{id,name,arguments,permission}`，工具执行前请求批准 | 符合规范 | 规范 |
| `result` | 仅流式命令以事件发送 | 符合规范 | 规范 |
| `error` | `{error}`，失败原因字符串；出现后不产生 `result` | 符合规范 | 规范 |
| `[DONE]` | 仅流式响应发送 | 符合规范 | 规范 |
| 扩展事件 | 消费方忽略未知类型，不中断流 | 消费 `reasoning`，其余未消费 | 子集 |

差异性质定义见仓库根 `README.md`。

## 消费规则

- `token` 纯追加，渲染层自行拼接。
- `result` 到达表示命令结束；`error` 到达表示命令失败。
- `[DONE]` 之后不再有事件；连接关闭前必须发送。
