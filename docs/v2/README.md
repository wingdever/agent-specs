# v2 — 建议目标

本枝收录 agent 尚未实现、因而没有事实语义可提取的跨端约定。条目标注"建议采用"，消费方可据此实现，不视为违约。版本规则见 `../README.md`。

## 条目

| 约定项 | 目标形状 | 转正条件 | 状态 |
|---|---|---|---|
| 配对 | 见 `remote/auth.md`：二维码（主机指纹 + 一次性配对码）或电脑上确认，把客户端公钥写入 `authorized_keys`；`remote.pair` / `remote.pairing.start` / `remote.devices` / `remote.revoke` | agent 实现 `remote.*` 后转入 `v1/rpc/` | 建议采用 |
| 认证 | 见 `remote/auth.md`：ssh 式公私钥，双向 TLS；客户端证书公钥在 `authorized_keys` 即授权，客户端按主机指纹固定证书；新错误码 `unpaired` | agent 实现远程监听与密钥文件后转入 `v1/config/` | 建议采用 |
| 设备批准签名 | 见 `identity/approval.md`：设备用与远程控制同一把设备密钥对「提议 id + 动作 + 参数哈希 + 选择 + 过期时间」签名；执行点用授权公钥表验签、核对提议当前内容并记录单次使用 | mobile-agent 与主机执行点真机联调通过后转入 `v1/` | 建议采用 |
| 多服务器地址簿 | — | agent 实现多服务器切换后，按真实语义定义并转入 `config/` | 待定义 |
| 多 UI 同步 | 见 `remote/ui-sync.md`：按「同步内容」（会话列表刻度、实时会话刻度）与「通信方法」两个维度划分；通信采用增量事件流按需扇出，列表传单行变更、实时会话传增量帧并合并 token，常态不做全量拉取 | 分发命令、事件形状与交互一致性定稿并实现后转入 `v1/rpc/` | 待定义 |
| 历史终点 | 见 `model/history.md` | 消费方契约测试通过（终点截断 + bare 透传） | 建议采用 |
| web provider | 见 `config/web.md` | agent 从 `web-providers.json` 取联网服务凭证后转入 `v1/config/providers.md` | 建议采用 |

## 边界

- 目标形状写在分册。远程控制面的配对与认证已给出目标形状（`remote/auth.md`），先于 agent 实现，供两端照此实现；多服务器地址簿仍待定义。
- 不复制 v1 已有约定；v1 未覆盖的能力才进本枝。
- 远程控制面约定的消费方是 agent 服务与客户端（mobile-agent）；转正后按 v1 的 PR 评审与契约测试规则维护。
