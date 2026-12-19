# 信封与错误：USB 设备互联

本协议在 v1 `rpc/` 的通信信封上定义设备互联命令面；命令名、参数与结果独立，不复用 v1 的命令语义。

## 信封

| 方向 | 形状 |
|---|---|
| 请求 | `{fn, params, callId}` |
| 成功响应 | `{callId, result}` |
| 失败响应 | `{callId, error}` |
| 事件 | `{event, data}` |

- `fn` 为设备互联命令名，使用独立命名空间，与 ui-core RPC 不共用。
- `params`、`result` 为 JSON 对象。
- `callId` 为整数或字符串，由发起端分配，响应原样回带。
- `error` 为失败原因字符串，语义与 v1 `rpc/events.md` 的 `error` 一致；出现错误时不产生 `result`。
- JSON 载荷由长度前缀帧承载，不走 HTTP / SSE。

## 握手消息

握手以请求/响应形式完成：

| 消息 | fn | params |
|---|---|---|
| 发起 | `hello` | `{protocolVersion, capabilities}` |
| 应答 | `hello-ack` | `{protocolVersion, capabilities}` |

- `protocolVersion` 为协议版本号字符串，两端不一致时回失败响应并断开。
- `capabilities` 为能力名数组，取 `device.info`、`device.ui.tree`、`device.ui.act`、`device.fs.list`、`device.fs.read`、`device.fs.write`、`device.fs.remove`、`device.config.providers.get`、`device.config.providers.upsert`、`device.config.providers.sync`。
- 能力集取两端交集；命令不在对端能力集内时，调用方不得发起。

## 未知项

- 未知命令回失败响应，不中断连接。
- 未知参数按参数错误回失败响应。
- 未知事件类型忽略，不中断连接。
