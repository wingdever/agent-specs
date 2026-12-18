# web provider（建议采用）

联网工具（`web_search`，以及将来需要第三方服务的 `web_fetch`）所用服务的配置。作为第四类 provider 与 `llm` / `asr` / `t9n` 并列，类型名 `web`，与工具分组 `web` 同名。v1 providers 的通用约定（独立顶层数组文件、snake_case、`name` 唯一、未识别字段原样保留）对本类同样适用，见 `../../v1/config/providers.md`。

## 约定项

| 约定项 | 目标形状 | agent 现状 | mobile-agent |
|---|---|---|---|
| 类型名 | `web` | 无此 provider 类型；设置键已叫 `web`（`user/settings.json` 的 `web.*`） | 已实现 |
| 配置文件 | `web-providers.json`，顶层数组 | 无；Tavily 凭证读 `web.tavilyApiKey` / `web.tavily.apiKey`，回退环境变量 `TAVILY_API_KEY` | 已实现（`providers/web.json`，与其他三类同目录同命名） |
| 命令 | `config.providers.get` / `config.providers.upsert` / `config.providers.presets` 的 `type` 增加 `web` | 无 | 已实现 |
| 条目字段 | `name`、`base_url`、`api_key`、`model`，可选 `description` | — | 已实现 |
| `model` 的含义 | 接口种类，不是模型名：`tavily` / `bocha` / `brave` / `searxng`；缺省取 `name` | 仅 Tavily | 四种均已实现 |
| 选用规则 | 取第一个可用条目：有 `base_url`，且有 `api_key`（`searxng` 可无 key） | 固定 Tavily | 已实现 |
| 预置条目 | 至少 `tavily`（`https://api.tavily.com`）；可另加地区服务 | 无 | `bocha`、`tavily`、`brave` |

## 最小形状

```json
[
  {
    "name": "tavily",
    "base_url": "https://api.tavily.com",
    "api_key": "",
    "model": "tavily"
  }
]
```

## 调用约定（按 `model`）

| `model` | 请求 | 结果列表 |
|---|---|---|
| `tavily` | `POST ${base_url}/search`，`Authorization: Bearer <api_key>`，体含 `query`、`max_results` | `results[]`：`title`、`url`、`content`、`published_date` |
| `bocha` | `POST ${base_url}/web-search`，`Authorization: Bearer <api_key>`，体含 `query`、`count`、`summary` | `data.webPages.value[]`：`name`、`url`、`summary` / `snippet`、`datePublished` |
| `brave` | `GET ${base_url}/web/search?q=&count=`，头 `X-Subscription-Token: <api_key>` | `web.results[]`：`title`、`url`、`description`、`age` |
| `searxng` | `GET ${base_url}/search?q=&format=json`，有 key 时带 `Authorization: Bearer` | `results[]`：`title`、`url`、`content`、`publishedDate` |

结果读取容错：缺字段视为空；没有 `url` 的条目丢弃。

## 转正条件

agent 的 `providers/index.js` 加载 `providers/web/` 声明式适配器（至少 Tavily，`callConvention` 按上表），`web_search` 从 `web-providers.json` 取凭证，原 `user/settings.json` 的 `web.*` 与 `TAVILY_API_KEY` 仅作回退。核对后本页转入 `v1/config/providers.md`，成为第四类。

## 不在本页

联网工具本身的约定（工具名、参数、结果文本、`web_fetch` 的安全限制）属于工具约定，另行定义。当前两端差异：agent 为 `web_search { queries: string[1..4] }` 与 `web_fetch`，结果前置外部内容不可信提示；mobile-agent 为 `web.search { query }` 与 `web.fetch`，无该提示。
