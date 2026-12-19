# SSE 事件

## 传输

RPC 通过 `POST /api/call` 调用，请求体为 `{fn, params, callId}`。流式命令的响应为 `Content-Type: text/event-stream`，事件写成 `data: <json>\n\n`，流结束写 `data: [DONE]\n\n`；非流式命令返回 JSON。每个事件带 `callId`，用于关联请求。

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 非流式响应 | 直接返回 JSON 结果 | 符合规范 | 规范 |
| `token` | `{delta}`，文本增量，按到达顺序纯追加 | 符合规范 | 规范 |
| `approval-request` | `{id,name,arguments,permission}`，工具执行前请求批准 | 符合规范 | 规范 |
| `result` | 仅流式命令以事件发送 | 符合规范 | 规范 |
| `error` | `{error, code}`：`error` 为给人看的原因（可本地化），`code` 为下表之一，客户端只按 `code` 分支；出现后不产生 `result`。非流式 HTTP 调用失败时响应体同形 | 符合规范；`error` 文本按界面语言翻译 | 规范 |
| `[DONE]` | 仅流式响应发送 | 符合规范 | 规范 |
| `reasoning` | `{delta}`，思考增量，纯追加；深度思考关闭时不产生 | 符合规范 | 规范 |
| `system-prompt` | `{content}`，本轮使用的系统提示词；bare 轮次不发 | 符合规范 | 规范 |
| `step-start` | `{seq}`，模型请求的步序号，从 0 起；首步（`seq` 0）不发 | 首步也发 | 规范（消费方不得依赖首步事件） |
| `tool_call` | `{id,name,arguments}`，工具开始执行；`arguments` 为解析后的对象 | 符合规范；参数不是 JSON 时为原字符串 | 规范 |
| `tool_result` | `{id,name,content,isError,meta?}`，工具执行结束；`content` 为结果文本 | 无 `isError`、`meta` | 子集 |
| `turn-end` | `{status,reason,steps,tools,durationMs,error?}`；`status` 为 `succeeded` / `failed`；`reason` 见下 | 只发 `succeeded`；中止时无 `steps`、`tools` | 子集 |
| 扩展事件 | 消费方忽略未知类型，不中断流 | 符合规范 | 规范 |

差异性质定义见仓库根 `README.md`。

## 消费规则

- `token` 纯追加，渲染层自行拼接。
- `result` 到达表示命令结束；`error` 到达表示命令失败。
- `[DONE]` 之后不再有事件；连接关闭前必须发送。
- 一个工具调用的 `tool_call` 先于其 `tool_result`，二者以 `id` 关联；消费方不能假定之前已有批量预告（mobile-agent 的 `tool_calls` 是扩展）。
- `turn-end` 是一轮的最后一个事件，之后只可能还有 `result`；轮次被用户停止时 `status` 仍为 `succeeded`，以 `reason` 区分。

## turn-end 的 reason

| `reason` | 含义 | 出处 |
|---|---|---|
| `no-tool-calls` | 模型不再调用工具，正常结束 | 两端 |
| `interrupted` | 用户停止 | 两端 |
| `max-steps` | 达到工具步数上限 | mobile-agent |
| `model-request-error`、`empty-response`、`truncated`、`invalid-input`、`claim-failed`、`resume-failed`、`translation-error`、`bad-hook`、`node-not-found`、`unexpected-exception` | 失败（`status: failed`），`error` 给出原因 | agent |

消费方对未知 `reason` 按 `status` 处理。

各实现发出的其余事件见 `fixtures/v1/impl/` 的实现清单。

## 错误码

| `code` | 含义 |
|---|---|
| `unknown_command` | 命令不存在（或对该调用方不可见） |
| `invalid_params` | 参数不合 schema、缺必填、取值不合法 |
| `permission_denied` | 调用方没有该命令所需的权限 |
| `not_found` | 参数指向的实体不存在 |
| `cancelled` | 调用被取消 |
| `internal` | 其它；未标注的失败一律归此 |

实现可在内部用更细的原因，对外只给上表的值。轮次失败的原因另见 `turn-end.reason`，两者不混用。
