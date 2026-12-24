# 会话派生与重试

## 决策

重试通过 `session.fork` 从最后一条 user 消息之前派生子会话，再以原 user 文本在子会话上 `chat.send`；原会话与旧回复完整保留。mobile 界面不呈现分支树或历史分支，只显示当前分支的回复。agent 与 mobile-agent 在 `session.fork` 与 fork 继承冻结上对齐。

## 背景与约束

- agent 已有 `session_forks` 表与 fork 感知回放，边界以 `parent_boundary_seq` 表达，父会话后续变化不影响子会话。
- 重试的语义是重做本轮，而不是把同一句 user 再发一遍；模型收到的历史应不含被重试的旧回复。
- mobile-agent 已在真实使用，历史数据不能丢失。

## 取舍

- 采用会话级派生，不采用同会话内 turn 分支：与 agent 既有的 `session_forks` 对齐，避免两套分支模型。
- 采用 `"before-last-user"` 边界，不采用删除最后 turn：保留原会话与旧回复，不做破坏性写。
- mobile 界面不采用分支切换器：保持消息区简洁，旧回复暂只在原会话中查看。

## 后果与边界

- 每次重试在会话列表新增一条分支会话，标题与原会话相同。
- 子会话继承边界冻结，父会话后续变化不影响子会话。
- 压缩 checkpoint 替换仍为子集。
