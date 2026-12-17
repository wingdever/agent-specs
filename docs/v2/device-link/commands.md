# 命令面：USB 设备互联

命令名采用 `<domain>.<verb>` 形式，独立于 ui-core RPC 的命名空间。参数与结果为 JSON 对象；信封形状与握手约定见 `envelope.md`。

## 命令表

| 命令 | 参数 | 结果 | 说明 |
|---|---|---|---|
| `device.info` | — | `{platform, capabilities}` | 查询对端平台与能力；握手已交换，运行时可重查 |
| `device.ui.tree` | — | `{ui}` | 拉取对端 UI 树，形状见 `ui-tree.md` |
| `device.ui.act` | `{nodeId, action, value?}` | `{ok, ui}` | 按节点语义操作；`ui` 为操作后的新树，随响应自动回传 |
| `device.fs.list` / `read` / `write` / `remove` | 见 `files.md` | 见 `files.md` | 文件读写，均带 `root` 参数 |
| `device.fs.readChunk` / `writeChunk` | 见 `files.md` | 见 `files.md` | 二进制分片传输，均带 `root` 参数 |
| `device.storage.status` | — | `{app, dedicated, managed}` | 三层目录状态：app 路径、dedicated 绑定、managed 条目与当前项 |
| `device.storage.activate` | `{id}` | `{ok}` | 切换 managed 当前目录条目 |
| `device.config.providers.get` | `{type}` | `{providers}` | 读对端该类 provider 配置，`type` 缺省 `llm` |
| `device.config.providers.upsert` | `{type, payload}` | `{ok}` | 按 `name` 写入或更新，`payload` 包裹数组 |
| `device.config.providers.sync` | `{type, providers, mode}` | `{ok, applied}` | 整份同步；`mode` 为 `merge` / `replace` |

## 语义操作

`device.ui.act` 仅接受语义动作，不接受屏幕坐标。动作与 `value`：

| action | value | 含义 |
|---|---|---|
| `click` | — | 点击目标节点 |
| `longPress` | — | 长按目标节点 |
| `setText` | 字符串 | 向可编辑节点写入文本 |
| `scroll` | `up` / `down` / `left` / `right` | 对可滚动节点滚动或翻页 |
| `toggle` | — | 勾选 / 切换开关状态 |
| `focus` | — | 将焦点移到目标节点 |
| `select` | — | 选中目标节点 |

- `nodeId` 必须来自最近一次 `ui` 树；节点不在树中、或动作与节点能力不符时回失败响应。
- 动作执行成功后，结果的 `ui` 为执行后的最新树；失败时不回传 `ui`。
- 每次成功的 `device.ui.act` 响应都携带 `ui`，调用方无需再拉一次。

## Provider 配置

三条命令复用 v1 `config.providers.*` 的形状：`type` 取 `llm` / `asr` / `t9n`，缺省 `llm`；`payload` 与 `providers` 均为该类 provider 数组，最小字段见 v1 `config/providers.md`。

- `get` 返回对端当前配置；`upsert` 按 `name` 写入或更新，不删除未提及的条目。
- `sync` 把发起端配置写到对端：`merge` 按 `name` 合并、`api_key` 为空时保留对端原值（默认）；`replace` 整份覆盖。
- `applied` 为实际写入的 `name` 数组。
- 配置属设备配置能力，不进入 agent 会话或工具系统。

## 文件边界

- 手机侧：四个根 `app` / `dedicated` / `managed` / `db`，划分与 mobile-agent 文件组织对齐；详见 `files.md`。
- 桌面侧：agent 项目根，路径为相对路径，拒绝 `..` 与越界。
- 二进制文件与分片读写的细节见 `files.md`。
