# 文件管理：device-link

device-link 的文件能力：桌面端浏览 Android 设备上的四类目录、查看/编辑文本文件、下载与上传任意二进制文件、导出应用数据库。root 划分与 mobile-agent 自身的文件组织对齐。命令经 `device.call` 桥接转发，独立命令面，不进 agent 的 ui-core RPC。

## 边界

设备侧有四个根，与 mobile-agent 的文件组织一致，由命令的 `root` 参数选择（缺省 `app`）：

| root | 设备侧根目录 | 访问方式 | 写权限 | 对应 mobile-agent |
|---|---|---|---|---|
| `app` | 应用私有目录 `filesDir` | app 自身权限 | 可读写 | 应用内存储 |
| `dedicated` | SAF 绑定的单个目录树 | `ACTION_OPEN_DOCUMENT_TREE` 授权 + `DocumentFile` | 可读写 | 专用目录 |
| `managed` | 设备目录集合中当前项的绝对路径 | `MANAGE_EXTERNAL_STORAGE` + File API | 可读写 | 设备目录 |
| `db` | 应用数据库目录 `databases/` | app 自身权限 | **只读** | — |

- 各 root 下路径均相对其根目录；`dedicated` 未绑定目录时返回错误提示先去手机端绑定；`managed` 未设置当前项时返回错误。
- `dedicated`/`managed` 是有状态的根，可经 `device.storage.status` 查询、`device.storage.activate` 切换 managed 当前项。
- 各根均拒绝解析到本根之外；`db` 根仅 `list`/`read`/`readChunk` 可用，`write`/`writeChunk`/`remove` 返回错误。
- 桌面侧根目录为 agent 项目根（`PROJECT_ROOT`），相对路径，拒绝 `..` 与越界。

## 数据库导出

- 应用数据库 `agent.db` 采用 SQLite WAL 模式，`agent.db-wal` 可能含未合并的最新数据。
- `root=db` 直接分片导出 `agent.db` 主库；下载到电脑后可用标准 SQLite 工具打开。主库可能不含 WAL 中的最新提交，需要完整数据时应在手机端空闲（WAL 已 checkpoint）时导出。

## 目录集合管理

| 命令 | 参数 | 结果 | 说明 |
|---|---|---|---|
| `device.storage.status` | — | `{app, dedicated, managed}` | 三层状态：app 路径、dedicated 绑定名与授权态、managed 条目列表与当前项 id |
| `device.storage.activate` | `{id}` | `{ok}` | 切换 managed 的当前目录条目 |



## 命令

所有文件命令都接受可选 `root`（`app`/`dedicated`/`managed`/`db`，缺省 `app`）。

| 命令 | 参数 | 结果 | 说明 |
|---|---|---|---|
| `device.fs.list` | `{path, root?}` | `{entries}` | 列目录；条目含 `name`/`isDirectory`/`size`/`mime?` |
| `device.fs.read` | `{path, root?}` | `{content, truncated}` | 读文本文件（UTF-8，≤200KB 截断），仅供查看 |
| `device.fs.write` | `{path, content, root?}` | `{ok}` | 写文本文件；`root=db` 时拒绝 |
| `device.fs.remove` | `{path, root?}` | `{ok}` | 删除文件或空目录；`root=db` 时拒绝 |
| `device.fs.readChunk` | `{path, offset, length, root?}` | `{chunk, size, eof}` | 分片读二进制：`chunk` 为 base64，`size` 为本次字节数，`eof` 是否结束 |
| `device.fs.writeChunk` | `{path, offset, chunk, total, root?}` | `{received}` | 分片写二进制；`root=db` 时拒绝 |

- `length`/`chunk` 建议 32 KiB，上限 48 KiB。受链路单帧 64 KiB 上限约束：base64 编码使体积膨胀约 33%，48 KiB 二进制编码后约 64 KiB，正好触顶；因此分片必须小于该值。
- `readChunk` 由调用方按 `offset` 递增循环拉取直到 `eof`，自行拼接 base64 片段；`writeChunk` 由调用方按序推送，设备侧按 `offset` 写入。
- base64 使用标准字母表（含 `+` `/` `=`）。二进制文件的下载/上传只走 chunk 命令，`read`/`write` 不传二进制。

## 分片与重组

- 链路帧（4 字节长度 + JSON）只负责把一条消息可靠送达，不做业务分片。
- 业务分片在 `readChunk`/`writeChunk` 命令层：调用方控制分片大小与顺序，设备侧无状态（每次调用带 `offset`）。
- 好处：可断点续传（失败后从最后 `offset` 重试）、可校验（按 `total` 核对）、不长期占用内存。

## 下载与上传（桌面 UI）

- **下载**：选文件 → 循环 `readChunk` 拉全部片段 → base64 拼成 `Uint8Array` → 浏览器 `Blob` → `URL.createObjectURL` → `<a download>` 触发保存。
- **上传**：本地文件 input → `File.arrayBuffer()` → 切 32 KiB 片 → 每片 base64 → `writeChunk` 依序推送；完成后刷新目录。
- UI 显示进度（已传片数/总片数）与错误；取消时停止后续分片。

## 约束

- 文本文件（`read`/`write`）与二进制文件（`readChunk`/`writeChunk`）分流：图片、音视频、APK 等一律走 chunk。
- 设备侧文件访问需用户授予「所有文件访问权限」（`MANAGE_EXTERNAL_STORAGE`）；未授权时列目录返回空并提示。
- 删除为不可恢复操作，UI 需二次确认；`device.fs.remove` 不删非空目录。
