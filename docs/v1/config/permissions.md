# permissions

权限分两层：`permissions.json` 按工具名配置，`fs-policy.json` 按路径覆盖。

## 对照表

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 工具权限 | `tools` 为对象，工具名直接映射到 `allow` / `ask` / `deny`，另有 `default` | 符合规范 | 规范 |
| 缺省回落 | 配置缺失、格式错误或级别非法时回落 `ask`，不放宽权限 | 符合规范 | 规范 |
| 路径策略 | `fs-policy.json` 的 `rules` 为 glob 规则列表；命中时优先于工具级别，无匹配回落 | 符合规范 | 规范 |
| 权限事件 | `allow` 直接执行，`deny` 拒绝不询问，`ask` 发 `approval-request` 等待批准 | 符合规范 | 规范 |

差异性质定义见仓库根 `README.md`。

`fs-policy.json` 的形状：

```json
{
  "rules": [
    { "path": "docs/**", "permission": "deny" }
  ]
}
```
