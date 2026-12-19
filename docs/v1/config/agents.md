# Agent Profile

智能体是配置，不是运行实例：一个目录一个智能体，会话创建时冻结一份快照，之后改 profile 只影响新会话。

## 目录

`agents/<id>/`，`id` 为小写字母开头的 `[a-z0-9-]`。`main` 是普通 profile，即缺省智能体。

| 文件 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `config.json` | 必需；存在即视为一个 profile | 符合规范 | 规范 |
| `instructions.md` | 说明正文；旧名 `prompt`，也可写在 `config.instructions` | 符合规范 | 规范 |
| `tools.json` | 工具名数组 | 符合规范 | 规范 |
| `loops.json` | 循环钩子 | 不提供 | 子集 |
| 位置与覆盖 | 用户目录 `agents/<id>/` 叠加在通用基底 `agent/` 之上 | 用户目录 `filesDir/agents/<id>/` 整体替换同名内置项（`assets/agents/<id>/`） | 实现自由 |

## config.json 字段

| 字段 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| `name`、`description` | 显示名与说明；`description` 也是自动选择智能体的依据 | 符合规范 | 规范 |
| `identity`、`persona` | 系统提示词按 identity → persona → instructions 组装 | 符合规范 | 规范 |
| `provider`、`model`、`effort` | 缺省模型与思考强度；空即用全局缺省 | 符合规范 | 规范 |
| `permissions.tools` | 按工具名覆盖权限（`allow` / `ask` / `deny`），对象或 `[{name, permission}]` 数组 | 符合规范 | 规范 |
| `toolsMode` | `none` / `selected` / `all`；未声明工具时继承基底 | 无；`tools.json` 缺失即无工具 | 子集 |
| `permissions.autonomy`、`stream`、`reasoningControl`、`translate`、`hooksMode` | 运行策略 | 不提供 | 子集 |
| `hidden` | 无 | `"true"` 时不在智能体列表、不参与自动选择（如界面助手 `operator`） | 扩展 |

## 会话快照

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 冻结时机 | 会话创建时把 profile 存入会话（`profile_snapshot`） | 符合规范（`sessions.profileSnapshot`） | 规范 |
| 系统提示词 | 首轮组装并持久化 | 符合规范 | 规范 |

命令见 `../rpc/commands.md` 的 `agent.*`。

差异性质定义见仓库根 `README.md`。
