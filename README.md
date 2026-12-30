# agent-specs

agent 生态的跨实现约定仓库。只存约定，不存实现代码，不生成消费方代码。生态成员、职责与连接关系的全景导览见 [`ECOSYSTEM.md`](ECOSYSTEM.md)（非规范性说明）。

规范取自 agent 的真实对外语义，agent 天然符合规范；mobile-agent 按规范实现。对照表用差异性质标注：

- **规范**：双方一致。改动需经 PR 评审，并以消费方契约测试保证对齐。
- **子集**：一方按能力需要实现的字段或命令子集，不需补齐。
- **扩展**：只有一方有的字段、命令或工具；约定只记名字，语义留在该方仓库。
- **实现自由**：两端都有但不约束形式（如工具定义文件的位置）。

每个实现对外暴露的命令、事件与工具，以及各自属于哪一档，列在 `fixtures/v1/impl/<实现>.json`，格式见 `fixtures/README.md`。

v1 按类型分六枝：`docs/v1/rpc`（命令与事件）、`docs/v1/config`（provider、权限与 agent profile）、`docs/v1/model`（会话逻辑模型与历史访问）、`docs/v1/ui`（前端流式渲染）、`docs/v1/tools`（两端共有的模型工具）、`docs/v1/device-link`（桌面与 Android 设备互联）；历史访问的调用形态、投影与回放算法见 `docs/v1/model/history.md`，流式渲染的四步形式见 `docs/v1/ui/stream-render.md`，其余字段与命令文档为统一对照表，列为 `条目 | 规范（agent 事实）| mobile-agent | 差异性质`。v2 建议目标在 `docs/v2`，归档的旧契约版本在 `docs/archive`。版本说明见 `docs/README.md`。
