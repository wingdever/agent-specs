# 计划账目

## 当前阶段

v1 的 RPC、事件、配置（含 agent profile）、会话模型、历史访问、前端流式渲染与设备互联约定与 agent 事实语义对齐；两端的实现清单（`fixtures/v1/impl/`）已齐，两端共有的命令与事件已用同名同形；v2 历史终点为建议目标，不启动 agent 实现。

## 任务

- 建立消费方契约测试，覆盖 RPC 命令、事件帧、配置字段的关键形状、历史访问的终点截断与 bare 透传，以及流式渲染的 delta 顺序追加、`result` 完整文本与安全渲染。
- v2 远程控制：配对与认证已写入 `docs/v2/remote/auth.md`；下一步 agent 实现远程监听、主机密钥、`authorized_keys` 与 `remote.*`，再由 mobile-agent 实现客户端；多服务器地址簿待定义。
- agent 实现历史终点参数后，把 `docs/v2/model/history.md` 条目转入 `docs/v1/model/history.md`。
- 待 mobile-agent 实现完成后，再推进 flutter-agent 的约定落地。

## 验收

- 历史访问的二维调用模型、两条投影与回放算法有对应契约测试覆盖，不依赖运行时版本协商。
- v2 历史终点只在 agent 产生事实语义且契约测试通过后转入 v1，不提前写成事实约定。
- 流式渲染只约束缓冲、追加、终态完整文本与安全渲染四步；节流阈值、Markdown 解析与分段布局不作为约定。
- 远程控制面 v2 条目不提前定义字段与形状。
- 约定按版本区分事实与建议目标，agent 与 mobile-agent 不各自维护同一约定的副本。
