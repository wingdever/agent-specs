# device-link — 设备互联

本分册定义桌面与 Android 设备间的互联协议。链路经 adb forward 的 TCP 通道承载。两端均已实现：agent 为桌面端（`core/device-link/`，`phone_*` 工具经它调用），mobile-agent 为设备端（`devicelink/`）；条目按 v1 规则维护，版本规则见 `../../README.md`。

本协议与 `v1/rpc/` 平行：设备互联命令与 ui-core RPC 是两套独立协议，不共用命令面；仅信封形状与错误语义复用 v1 约定。

## 条目

| 约定项 | 形状 | agent | mobile-agent | 差异性质 |
|---|---|---|---|---|
| 物理链路 | adb forward TCP：手机 loopback server，桌面经转发端口连入 | 桌面端 | 设备端 | 规范 |
| 分帧与并发 | 长度前缀分帧；`callId` 配对在途请求；大响应分片重组 | 桌面端 | 设备端 | 规范 |
| 连接生命周期 | 手动触发握手；拔线断开；无心跳 | 桌面端 | 设备端 | 规范 |
| 信封与错误 | 复用 `{fn,params,callId}` / `{callId,result}` / `{callId,error}` | 桌面端 | 设备端 | 规范 |
| 文件访问 | 独立命令面；设备侧 app/dedicated/managed/db 四根 + 桌面侧项目根；文本读写 + 二进制 chunk 分片 | 桌面端 | 设备端 | 规范 |
| provider 配置 | 独立命令面，复用 v1 `type` 分流与 `payload` 形状；`sync` 支持 `merge` / `replace` | 桌面端 | 设备端 | 规范 |
| UI 树回传 | 自定义 JSON 树；拉取 + 操作后自动回传新树 | 桌面端 | 设备端 | 规范 |
| 语义操作 | 按节点 id 的语义动作，无坐标操作 | 桌面端 | 设备端 | 规范 |

## 分册

- `arch.md` — 架构图：分层、连接生命周期、调用闭环、帧重组、命令面、配置路径
- `transport.md` — 物理链路、分帧、并发、连接生命周期、事件
- `envelope.md` — 信封与错误、握手消息
- `commands.md` — 命令面、语义动作、文件边界
- `ui-tree.md` — UI 树 schema 与采集映射
- `files.md` — 四根边界（app/dedicated/managed/db）、base64 二进制、分片读写、下载上传 UX

## 边界

- 设备级能力互访，不进入 agent 的会话、工具或审批体系；不复用 `chat.send` 等命令名。
- 授权模型为「连接即授权」：连接建立后控制类操作无二次确认；配对与令牌不在本协议范围。
- `api_key` 经 adb 通道明文帧传输，存于手机应用私有配置的明文 JSON；属已知敏感点。
- 不涉及图像模态；UI 以文本树表达，不含截图或录屏。
- 消费方为 agent（桌面）与 mobile-agent（Android）两端；命令名单已与两端代码核对，字段级形状以契约测试向量逐项补齐。
