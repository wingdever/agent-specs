# agent-specs

agent 生态的跨实现约定仓库。只存约定，不存实现代码，不生成消费方代码。

规范取自 agent 的真实对外语义，agent 天然符合规范；mobile-agent 按规范实现。对照表用差异性质标注：

- **规范**：双方一致。改动需经 PR 评审，并以消费方契约测试保证对齐。
- **子集**：一方按能力需要实现的字段或命令子集，不需补齐。

v1 按类型分三枝：`docs/v1/rpc`（命令与事件）、`docs/v1/config`（provider 与权限）、`docs/v1/model`（会话逻辑模型）；v2 建议目标在 `docs/v2`。每枝文档均为统一对照表，列为 `条目 | 规范（agent 事实）| mobile-agent | 差异性质`。版本说明见 `docs/README.md`。
