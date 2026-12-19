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

## 实现清单

`v1/impl/<实现>.json` 列出一个实现对外暴露的全部 RPC 命令、事件类型与模型工具，每项标出它与约定的关系。清单只是名单与分类，不描述语义，不用于生成代码；语义在 `doc` 指向的约定文档里。

```json
{
  "impl": "mobile-agent",
  "rpc":    { "chat.send": { "status": "subset", "doc": "docs/v1/rpc/commands.md" } },
  "events": { "routed":    { "status": "extension" } },
  "tools":  { "fs_read":   { "status": "extension", "note": "agent: read" } }
}
```

| `status` | 含义 | `doc` |
|---|---|---|
| `spec` | 两端同名、语义一致，约定已覆盖 | 必填 |
| `subset` | 两端同名，本实现只做约定的一部分 | 必填 |
| `pending` | 两端同名，约定尚未覆盖；待写入约定后改为 `spec` / `subset` | 无 |
| `extension` | 只有本实现有；约定不描述，语义留在本实现仓库 | 无 |

`note` 可选，写对端的对应项（如 `agent: session.update`），便于以后收敛。

各实现在单元测试里检查：

1. 本端实际注册的命令、发出的事件类型、声明的工具，与清单的名单完全一致（不多不少）。
2. 标为 `spec` / `subset` / `pending` 的项，在对端清单里也存在；对端没有清单时跳过本条。

清单取自实际代码：agent 的命令来自 RPC 注册表（`createRpc(...).list()`），工具来自 `tools/**/registry.json` 的 `name`，事件来自 `core/` 中 `emit` / `onEvent` 发出的 `type`；mobile-agent 的命令来自 `rpc/commands/` 中各 `define(...)`（`RpcRouter.commands`），工具来自 `assets/tools/`，事件来自 `RpcEvent` 的构造处。
