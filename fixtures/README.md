# 契约测试向量

两端共用的测试数据：每条用例给出一个操作的输入与期望结果，agent 与 mobile-agent 在各自的单元测试里读取同一份文件逐条执行。期望值取自 agent 的实际输出（agent 是 v1 事实来源），不手写。

本目录只放数据，不放实现或生成代码；各端把操作映射到自己的函数。

## 用例格式

每个文件是一个对象：`spec` 指向所验证的约定文档，`source` 说明期望值从 agent 哪部分产生，`cases` 是用例数组：

```json
{ "name": "说明", "op": "web.formatSearch", "input": {}, "output": "…" }
```

用例有 `output`（期望返回值，按 JSON 深比较）或 `error`（期望抛错，比较错误信息全文），二者取一。

## 定位

各端按以下顺序找本仓库：环境变量 `AGENT_SPECS_DIR`；否则与本端仓库同级的 `agent-specs/`。找不到时测试标为跳过并说明原因，不视为通过。

## 操作

### v1/tools/web.json（`docs/v1/tools/web.md`）

数据形状采用 agent 的：搜索结果 `{ content?, sources: [{ url, title?, snippet?, publishedAt? }], truncated }`，`content` 是服务给出的摘要答案。

| op | input | 结果 |
|---|---|---|
| `web.formatSearch` | 搜索结果 | `web_search` 的结果文本 |
| `web.mergeSearch` | `{ queries, results: [搜索结果], maxResults }` | 合并后的搜索结果 |
| `web.parseQueries` | `web_search` 的参数对象 | 去重后的查询数组，或报错 |
| `web.renderFetch` | `{ url, statusCode, body: { kind: "html"\|"text", content }, truncated, maxOutputChars }` | `web_fetch` 的结果文本（仅 `text` 用例：HTML 转换精度两端不同，见约定的「子集」） |
| `web.validateUrl` | URL 字符串 | `"ok"`，或报错 |
| `web.classifyContentType` | Content-Type 字符串 | `"html"`、`"text"` 或 `null` |

### v1/tools/definitions.json（`docs/v1/tools/README.md`）

| op | input | 结果 |
|---|---|---|
| `tools.definition` | 工具名 | 该工具定义的 `{ name, mode, group, requires, parameters }`，`requires` 缺省为 `[]`，`parameters` 去掉各层 `description` |
