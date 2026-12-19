# tools

两端都提供给模型的工具。本页是通用约定，各组工具的对照表在同目录分册（`web.md`）。

## 工具名

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 字符集与长度 | 只用 `[a-zA-Z0-9_-]`，1–64 字符；OpenAI 与 Anthropic 的接口拒收不符合的工具名（点号即会被拒） | 符合规范 | 规范 |
| 命名形状 | snake_case；文件工具用短名（`read`、`grep`），其余带分组前缀（`web_search`） | 一律 `<分组>_<动作>`（`fs_read`、`note_create`、`app_sessions_rename`），分组取第一个 `_` 之前 | 子集（命名形状） |
| 两端共有的工具 | 同名、同参数（见各分册） | 符合规范 | 规范 |

文件工具两端不同名（agent `read`/`write`/`glob`/`grep`，mobile-agent `fs_read`/`fs_write`/`fs_list`/`fs_search` 等），按扩展处理、不改名：工具名只给模型看，不影响客户端驱动任一运行时；改名要动工具定义、profile、权限配置与已存会话的 profile 快照，收益抵不过成本。对应关系记在实现清单的 `note`。

## 工具定义

工具以数据声明，一个工具一个 JSON 文件；两端共用以下字段：

| 字段 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 位置 | `tools/<分组>/<名>/registry.json`，同目录放实现入口 | `assets/tools/<分组>/<名>.json`，实现在 Kotlin 类里 | 实现自由 |
| `name`、`description`、`parameters` | 工具名、给模型的说明（英文）、JSON Schema 参数（`type: object`） | 符合规范；另在工具与各参数的 `description` 旁加 `description_zh`，界面为中文时代替英文，发给模型前去掉 | 扩展 |
| `mode` | `read`、`write` 或 `both` | 符合规范 | 规范 |
| `group` | 分组名 | 符合规范，且等于工具名第一段 | 规范 |
| `requires` | 授权标签数组：全部持有时工具才出现 | 符合规范；唯一标签 `fs.folder`（会话绑定了设备目录） | 规范 |
| 其余字段 | `entry`、`prompt`、`timeoutMs`、`concurrencySafe` 等 | 不提供 | 子集 |

两端共有的工具，除 `description` 外的 `name`、`mode`、`group`、`requires`、`parameters`（去掉各层 `description`）必须一致（`description_zh` 也去掉），向量见 `fixtures/v1/tools/definitions.json`。

RPC 命令（`config.providers.get`、`chat.send`）不交给模型，不受本页约束，仍用点号分段，见 `../rpc/`。

差异性质定义见仓库根 `README.md`。
