# 命令面：USB 设备互联

命令名采用 `<domain>.<verb>` 形式，独立于 ui-core RPC 的命名空间。参数与结果为 JSON 对象；信封形状与握手约定见 `envelope.md`。

## 命令表

| 命令 | 参数 | 结果 | 说明 |
|---|---|---|---|
| `device.info` | — | `{platform, capabilities}` | 查询对端平台与能力；握手已交换，运行时可重查 |
| `device.ui.tree` | `{bounds?, audit?}` | `{screen, ui}` | 拉取对端 UI 树：当前所示、具名结构与可做动作，形状见 `ui-tree.md` |
| `device.ui.act` | `{nodeId, action, value?, waitMs?}` | `{ok, settled, screen, ui}` | 按节点语义操作；等待界面稳定后随响应回传新树 |
| `device.ui.text` | `{nodeId, maxChars?}` | `{nodeId, name, type, text, length, truncated}` | 只读：单个节点的完整文本（树中标 `cut` 的长文本），保留换行；见 `ui-tree.md`「读全文」 |
| `device.fs.list` / `read` / `write` / `remove` | 见 `files.md` | 见 `files.md` | 文件读写，均带 `root` 参数 |
| `device.fs.readChunk` / `writeChunk` | 见 `files.md` | 见 `files.md` | 二进制分片传输，均带 `root` 参数 |
| `device.storage.status` | — | `{app, dedicated, managed}` | 三层目录状态：app 路径、dedicated 绑定、managed 条目与当前项 |
| `device.storage.activate` | `{id}` | `{ok}` | 切换 managed 当前目录条目 |
| `device.config.providers.get` | `{type}` | `{providers}` | 读对端该类 provider 配置，`type` 缺省 `llm` |
| `device.config.providers.upsert` | `{type, payload}` | `{ok}` | 按 `name` 写入或更新，`payload` 包裹数组 |
| `device.config.providers.sync` | `{type, providers, mode}` | `{ok, applied}` | 整份同步；`mode` 为 `merge` / `replace` |
| `device.phone.notify` | `{title?, text}` | `{ok}` | 在手机上发一条通知；见「手机能力」 |
| `device.phone.clipboard.set` | `{text}` | `{ok}` | 把文字放到手机剪贴板；不提供读取 |
| `device.phone.location` | — | `{lat, lon, accuracyM?, time, provider, fresh}` | 手机位置；`fresh` 为假表示取自系统保留的上一次定位 |
| `device.phone.calendar` | `{from?, to?, limit?}` | `{from, to, events}` | 区间内的日程，早者在前 |

## 语义操作

`device.ui.act` 仅接受语义动作，不接受屏幕坐标；动作集、全局动作（`nodeId: "screen"`）、受保护节点与等待稳定的规则见 `ui-tree.md`「动作」。

- 只接受目标节点 `actions` 中列出的动作；`nodeId` 为具名路径，节点不存在或动作不在其 `actions` 中时回失败响应。
- 成功响应携带操作后的 `screen` 与 `ui`，调用方无需再拉一次。

## Provider 配置

三条命令复用 v1 `config.providers.*` 的形状：`type` 取 `llm` / `asr` / `t9n`，缺省 `llm`；`payload` 与 `providers` 均为该类 provider 数组，最小字段见 v1 `config/providers.md`。

- `get` 返回对端当前配置；`upsert` 按 `name` 写入或更新，不删除未提及的条目。
- `sync` 把发起端配置写到对端：`merge` 按 `name` 合并、`api_key` 为空时保留对端原值（默认）；`replace` 整份覆盖。
- `applied` 为实际写入的 `name` 数组。
- 配置属设备配置能力，不进入 agent 会话或工具系统。

## 手机能力

`device.phone.*` 让桌面智能体用手机本身的能力，由手机用户逐项授权：

- 每项能力（`notify`、`clipboard`、`location`、`calendar`）在手机上各有一个开关，默认关闭；开关只能由用户在手机上拨动，不经 device-link 或界面自动化。
- 开关关闭的命令不出现在 `device.info` 的 `capabilities` 里，调用时回失败响应；开关打开但系统权限未授予时同样回失败响应，错误信息说明去哪里开启。
- 参数：`text` 必填，去首尾空白后不超过 4000 字符；`title` 缺省为应用名。`from`、`to` 为毫秒时间戳，`from` 缺省为当前时刻，`to` 缺省为 `from` 之后 7 天，跨度不超过 92 天；`limit` 缺省 50，最大 200。
- 日程项：`{title, start, end, allDay, location?, calendar}`，时间为毫秒时间戳。
- 剪贴板只写不读：系统不允许后台读取，且读取会泄露用户复制过的内容。
- 位置：手机端应用在前台时取一次新定位；否则返回系统保留的最近定位（`fresh: false`），都没有时回失败响应。
- 桌面侧只把这四条命令交给工具（授权标签 `device.phone`），工具不能经此触及文件、配置或界面。

## 文件边界

- 手机侧：四个根 `app` / `dedicated` / `managed` / `db`，划分与 mobile-agent 文件组织对齐；详见 `files.md`。
- 桌面侧：agent 项目根，路径为相对路径，拒绝 `..` 与越界。
- 二进制文件与分片读写的细节见 `files.md`。
