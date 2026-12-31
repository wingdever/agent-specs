# 设备批准签名（建议采用）

用户用自己的设备（`mobile-agent`）对主机上的一条**高危动作提议**签名批准或拒绝。签名即决定：决定可经任意渠道搬运（`agent-host`、`codebuddy`、手工粘贴），**验证与执行只在主机的执行点**（如 `sysmgr` 的 root 特权助手）发生；通道只负责运输。

## 角色与密钥

- **设备身份密钥**：与 `remote/auth.md` 的客户端密钥**同一把**——Android Keystore 中的 ECDSA P-256 密钥对，私钥不可导出。批准时用它对载荷做一次 ECDSA 签名（Android Keystore 的 `SHA256withECDSA`）。
- **授权公钥表**：主机的设备授权表（`agent` 的 `user/remote/authorized_keys`，行格式见 `remote/auth.md`）。公钥编码为 X.509 SubjectPublicKeyInfo 的 DER、base64。**不在表中的设备签名无效**。
- **设备指纹**：`SHA256:` + base64(SHA-256(SPKI DER))（无 `=` 填充），与 `remote/auth.md` 一致。

## 被批准的内容

提议的标识与不可变内容一同进入签名，避免签名被挪用到别的动作或参数：

- 提议 id（主机分配的整数）
- 动作 id（如 `services.stop`）
- 参数的规范化哈希
- 选择：`approve` 或 `reject`
- 过期时间：Unix 毫秒时间戳，超过即拒绝
- 签名设备指纹

## 参数规范化

1. 参数是一个 JSON 对象（无参数时为 `{}`）。
2. 规范化 JSON：UTF-8、无多余空白；对象键按 UTF-16 码元升序排序；数组保持原序；字符串按 RFC 8259 转义；数字取整数（不含小数点、指数）。
3. `args_hash` = 规范化 JSON 的 UTF-8 字节的 SHA-256，小写十六进制。

## 签名串

UTF-8 文本，各行以 `\n`（LF）连接，**末尾不加换行**：

```
sysmgr-approval/v1
proposal: <id>
action: <action id>
args: <args_hash>
choice: <approve|reject>
expires: <Unix 毫秒>
device: <设备指纹>
```

- `proposal` 为十进制整数，无前导零。
- 第一行是域分隔串，固定为 `sysmgr-approval/v1`。

## 签名编码与验证

- **签名**：ECDSA P-256 对签名串的 UTF-8 字节做 SHA-256 后签名，ASN.1 DER 编码，标准 base64（带 `=` 填充）。
- **验证**（在主机的执行点，不信任调用方）：
  1. 解析签名串各字段，格式非法即拒；
  2. `device` 对应公钥必须在授权公钥表中（按指纹比对）；
  3. 签名有效；
  4. `proposal` / `action` / `args_hash` 与该提议当前所存内容一致（不一致即拒，例如提议已被替代或参数被改）；
  5. 主机当前时间不超过 `expires`；
  6. **单次使用**：同一提议（以及同一签名）最多被消费一次；重复提交按重放拒绝。
- 签名可以附在任何传输里，或以文本形式粘贴；执行点只需拿到上列字段与签名即可完成验证。

## 错误码

| 错误 | 含义 |
|---|---|
| `approval_required` | 该动作必须带有效批准签名，请求里没有 |
| `approval_invalid` | 签名串格式错误或签名验证失败 |
| `approval_mismatch` | 动作 / 参数哈希 / 提议 id 与提议当前内容不一致 |
| `approval_expired` | 已过 `expires` |
| `approval_replay` | 该提议或该签名已被使用过 |
| `device_unknown` | 签名设备不在授权公钥表中 |

## 测试向量

仅供跨实现核对。**私钥只为生成此向量，绝不可用于任何真实设备。**

- 设备公钥（SPKI DER，base64）：`MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEQutaEzkEhqxSkOqwVX4duquATLshaVrZIWR3J4t3SamfqYgb71VJ/9Y6jNVEPxcMVnUKsS595oAJcNkbid42AQ==`
- 设备指纹：`SHA256:NWWKnPEINRgM+SwFDQuYOPrd0Gh5wEpo7wyeFUQRCWM`
- 私钥（PKCS#8，测试专用）：

```
-----BEGIN PRIVATE KEY-----
MIGHAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBG0wawIBAQQgAR0NiapDXFkOyl1Z
IqDv3r6MySLf5fhZhqprgU4AyVqhRANCAARC61oTOQSGrFKQ6rBVfh26q4BMuyFp
WtkhZHcni3dJqZ+piBvvVUn/1jqM1UQ/FwxWdQqxLn3mgAlw2RuJ3jYB
-----END PRIVATE KEY-----
```

- 提议 id `42`，动作 `services.stop`，参数 `{"unit":"nginx.service"}`
- 规范化参数：`{"unit":"nginx.service"}`
- `args_hash`：`8800b5d13f899797ce0d95d81aa77e04ba63c633151822427676895e0fa60066`
- `choice`：`approve`，`expires`：`1798732800000`
- 签名串：

```
sysmgr-approval/v1
proposal: 42
action: services.stop
args: 8800b5d13f899797ce0d95d81aa77e04ba63c633151822427676895e0fa60066
choice: approve
expires: 1798732800000
device: SHA256:NWWKnPEINRgM+SwFDQuYOPrd0Gh5wEpo7wyeFUQRCWM
```

- 签名（DER，base64）：`MEUCIQDIiUPwm64FDFk/T9d5EGeudX7UhXVIsF557a6NgNlPOQIgcc14iZVgBrrKeJNw9EvQWDLhSRZ8PllhlZRtYSsmx3Y=`

## 转正条件

`mobile-agent` 实现用设备密钥对批准载荷签名、主机侧执行点实现验签与单次使用记录，并在真机上对一条提议完成「提议 → 手机签名 → 主机执行」联调后，核对真实语义转入 v1 对应分册。
