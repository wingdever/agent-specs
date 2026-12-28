# 状态账目

## 当前形态

agent 生态的统一约定仓库，只存约定，不存实现代码，也不生成消费方代码。v1 覆盖 RPC 命令与事件、provider 与权限配置、agent profile、会话逻辑模型、历史访问、前端流式渲染与设备互联（device-link）；历史访问的二维调用模型、两条投影、回放算法与 `chat.send` 结果形状定义于 `docs/v1/model/history.md`，流式渲染的四步消费形式定义于 `docs/v1/ui/stream-render.md`。规范取自 agent 的真实对外语义，agent 天然符合；mobile-agent 按规范实现，能力差异按「子集」标注。会话尾巴废弃、消息链分支与压缩锚点为两端规范能力；会话树旧版本归档于 `docs/archive/session-tree.md`。

v2 收录建议目标：历史终点定义于 `docs/v2/model/history.md`；远程控制的配对与认证定义于 `docs/v2/remote/auth.md`（ssh 式公私钥、双向 TLS、二维码配对），agent（服务端与配对界面）与 mobile-agent 客户端已实现，尚未经局域网真机扫码联调；多服务器地址簿待定义。

## 未决问题

- 契约测试向量（`fixtures/`）已落地 web 工具一组，两端测试共读；其余约定（RPC 命令、事件帧、配置字段、历史终点的截断与 bare 透传）的向量覆盖待补。
- 历史终点转正前 agent 侧参数的实现与排期。
- 新增约定类型的引入边界。
- 流式渲染的契约测试覆盖：delta 顺序追加、`result` 完整文本、安全渲染。
- 实现清单（`fixtures/v1/impl/`）两端已齐，无 `pending` 项；两端核对清单的测试待补。
- device-link 已转入 v1，但字段级形状尚无契约向量。
- 客户端读会话的四步（`session.list`、`session.trajectory`、`session.create`、`chat.send`）两端形状已一致（`docs/v1/rpc/commands.md`「结果形状」）；其余共有命令的结果只约定名字与语义。
- 能力发现（`control.catalog`）与错误码（`error` 事件的 `code`）已入 v1，两端实现。agent 的 Electron IPC 只传 `Error.message`，经 IPC 的调用拿不到 `code`（HTTP 有）。
- 已用 mobile H5 的请求实测本地 agent（HTTP `/api/call`，临时库）：`control.catalog`、`session.list`、错误码一致；剩下的差距是 `session.create` 的 workspace（agent 必填，mobile 无此实体）与远程认证（已写入 `docs/v2/remote/auth.md`，待 agent 实现），这两项决定"手机当 agent 遥控器"是否成立。
