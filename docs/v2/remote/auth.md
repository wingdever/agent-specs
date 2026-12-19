# 远程控制：配对与认证（建议采用）

客户端（手机上的 mobile-agent、将来的 flutter-agent）经网络控制电脑上的 agent。认证按 ssh 的公私钥模型：每台客户端持有自己的密钥对，agent 保存它信任的客户端公钥；网络上不传任何可复用的秘密。设计取舍见 `../../../ledger/decisions/remote-auth.md`。

本分册只管"谁能连、怎么连"。连上之后的命令、事件、结果形状与本地一致，按 v1。

## 角色与密钥

| 一方 | 密钥 | 保存 | 对应 ssh |
|---|---|---|---|
| agent（主机） | 主机密钥对，首次开启远程时生成 | agent 用户配置目录 `remote/host_key`（私钥，仅本机可读） | `/etc/ssh/ssh_host_*_key` |
| agent | 已授权客户端公钥表 | `remote/authorized_keys` | `~/.ssh/authorized_keys` |
| 客户端 | 客户端密钥对，安装后首次配对时生成 | 平台密钥库（Android Keystore 等），私钥不可导出 | `~/.ssh/id_*` |
| 客户端 | 已配对主机表 | 客户端本地存储，形状属实现自由 | `~/.ssh/known_hosts` |

- **算法**：ECDSA P-256 必须支持（各平台密钥库普遍有硬件实现）；Ed25519 可选。
- **公钥编码**：X.509 SubjectPublicKeyInfo 的 DER（Android `PublicKey.getEncoded()`、Node `createPublicKey({format: "der", type: "spki"})` 直接可用）。
- **指纹**：`SHA256:` + SPKI DER 的 SHA-256 的 base64（无填充）。主机与客户端同一算法；界面展示与人工核对都用它。

`authorized_keys` 每行一个客户端：

```
<base64 SPKI DER> <name> added=<YYYY-MM-DDTHH:mm:ss.fff> [seen=<YYYY-MM-DDTHH:mm:ss.fff>]
```

`#` 开头为注释；未识别的 `key=value` 原样保留。删掉一行即撤销该客户端，不影响其它客户端。

## 传输：双向 TLS

远程监听独立于本地 HTTP 端口，只收 TLS，默认关闭；开启后才绑定局域网地址。

- **主机证书**：agent 用主机密钥自签一张证书。客户端不走 CA 校验，按配对时记下的主机指纹比对证书公钥（证书固定）。指纹不符即拒绝连接，并提示"主机密钥已变"，只能重新配对——对应 ssh 的 `REMOTE HOST IDENTIFICATION HAS CHANGED`。
- **客户端证书**：客户端用自己的密钥自签一张证书，在 TLS 握手中出示（Android Keystore 生成密钥时自带自签证书）。握手本身就是"用私钥签挑战"，不另设挑战协议。
- **认证结果**：agent 取对端证书的 SPKI 算指纹，在 `authorized_keys` 中即为已授权客户端，以本机所有者身份调用（agent 中为 `ui` actor，id `remote:<指纹>`）；不在表中只能调用 `remote.pair`。每个连接独立认证，无会话令牌、无过期刷新。

握手之后与本地完全相同：`POST /api/call`、SSE 事件流、v1 的命令与错误码。

## 配对

把客户端公钥加进 `authorized_keys`，同时让客户端记下主机指纹。一次完成，之后不再询问。

### 二维码（首选）

1. 用户在电脑上打开配对（agent 界面或 `remote.pairing.start`）。agent 开一个配对窗口（默认 120 秒）并显示二维码。
2. 二维码内容（JSON）：

   ```json
   { "v": 1, "url": "https://192.168.1.5:8443", "host": "SHA256:…", "code": "482913" }
   ```

   `host` 是主机指纹：客户端扫码即得，首次连接也能校验主机，没有"首次信任"的空档。`code` 是本次窗口的一次性配对码。
3. 客户端以自己的证书连接 `url`，校验主机指纹，调用 `remote.pair {name, code}`。
4. agent 核对窗口未过期、`code` 相符，把客户端公钥写入 `authorized_keys`，窗口关闭。

### 电脑上确认（无法扫码时）

客户端手填地址并连接，界面显示主机指纹供用户与电脑上显示的比对；调用 `remote.pair {name}`（不带 `code`），请求挂起等待。agent 在电脑上提示"允许设备 `<name>`（`<客户端指纹>`）连接？"（`remote.pairing.pending` 列出、`remote.pairing.answer` 作答），用户允许后写入并返回。120 秒内未确认即视为拒绝。

## 命令

| 命令 | 参数 → 结果 | 谁能调用 |
|---|---|---|
| `remote.pair` | `{name, code?}` → `{host: {name, fingerprint}, client: {fingerprint}}` | 未授权的远程连接（唯一可调用的命令）；已授权时重复调用只更新 `name` |
| `remote.pairing.start` | `{}` → `{v, url, host, code, expires_at}`，即二维码内容；远程未开启时 `invalid_params` | 本地 |
| `remote.pairing.pending` | `{}` → `[{fingerprint, name, requested_at}]`，等待电脑上确认的请求 | 本地 |
| `remote.pairing.answer` | `{payload: {fingerprint, allow}}` → 成功与否 | 本地 |
| `remote.devices` | `{}` → `[{fingerprint, name, added_at, last_seen_at}]` | 本地与已授权客户端 |
| `remote.revoke` | `{payload: {fingerprint}}` → 成功与否 | 本地与已授权客户端（可撤销自己） |

时间戳与字段命名按 v1「结果形状」。

## 错误码

在 v1 错误码表（`../../v1/rpc/events.md`）之外增加一项：

| `code` | 含义 |
|---|---|
| `unpaired` | 远程连接的客户端未授权（不在 `authorized_keys`），或配对码错误、窗口已过期；客户端据此进入配对流程 |

## 与本地访问的关系

- 本地回环（含 USB 的 `adb reverse`）仍按 agent 现有规则：无令牌时信任非浏览器的回环调用。本分册不改本地规则。
- agent 现有的 `AGENT_API_TOKEN` / 服务令牌留给服务调用方；远程客户端只用密钥。

## 实现状态

| 一方 | 状态 |
|---|---|
| agent | 服务端已实现（`docs/runtime/remote-access.md`）：默认端口 `18766`，`user/remote/` 下的 `host_key` 与 `authorized_keys`；`authorized_keys` 的时间戳以 `T` 连接日期与时间（字段值不含空格）；设备页的「手机远程访问」提供开关、二维码、设备列表与"允许设备连接？"弹窗（为此另有本端扩展 `remote.status`、`remote.setEnabled`，不属本契约） |
| mobile-agent | 客户端已实现（mobile-agent `arch.md` §5.1）：Android Keystore 的 ECDSA P-256 密钥作客户端证书，按主机指纹固定证书，扫码或手动配对；已对 agent 服务端真机联调（USB 端口转发） |

## 转正条件

经局域网（而非 USB 端口转发）用真手机扫码联调通过后，按真实语义核对本分册，配对命令转入 `v1/rpc/`，密钥与文件格式转入 `v1/config/`。
