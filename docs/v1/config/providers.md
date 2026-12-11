# providers

`providers.json` 定义 provider 与模型，顶层为数组。

## 对照表

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 配置形态 | 顶层数组，每项一个 provider，`name` 唯一 | 符合规范 | 规范 |
| 模型列表 | `models` 数组，每项含 `name` 与 `enabled`，仅 `enabled: true` 可选；agent 另含 `fee`、`effort`、`context_window` 等 | 按最小子集实现 | 子集（扩展字段） |
| 调用约定 | 请求 `${base_url}/chat/completions`，鉴权头 `Authorization: Bearer <api_key>`，请求体含 `model`、`messages`、`stream`，支持工具时追加 `tools` | 符合规范 | 规范 |
| 未识别字段 | 原样保留，不因字段缺失拒绝整个配置 | 符合规范 | 规范 |

差异性质定义见仓库根 `README.md`。

## 最小形状

```json
[
  {
    "name": "deepseek",
    "base_url": "https://api.deepseek.com",
    "api_key": "",
    "models": [{ "name": "deepseek-chat", "enabled": true }]
  }
]
```
