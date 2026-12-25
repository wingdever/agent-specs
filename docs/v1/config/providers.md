# providers

Provider 配置按用途分为三类，各自是独立的顶层数组文件，字段统一采用 snake_case：

- `llm-providers.json`：大语言模型 provider（agent 侧沿用历史文件名 `providers.json`）。
- `asr-providers.json`：语音识别 provider。
- `t9n-providers.json`：翻译 provider。

三类共用 `config.providers.get` / `config.providers.upsert` 命令，以 `type` 参数（`llm` / `asr` / `t9n`，缺省 `llm`）分流；写入以 `payload` 包裹数组。

## 对照表

| 条目 | 规范（agent 事实） | mobile-agent | 差异性质 |
|---|---|---|---|
| 配置形态 | 三类各自独立数组文件，`name` 唯一；llm 文件 agent 侧名为 `providers.json` | 符合规范 | 规范 |
| LLM 模型列表 | `models` 数组，每项含 `name` 与 `enabled`，仅 `enabled: true` 可选；agent 另含 `fee`、`effort`、`context_window` 等 | 按最小子集实现 | 子集（扩展字段） |
| ASR 模型 | 单 `model` 字段（字符串），无 `models` 数组 | 符合规范 | 规范 |
| T9N 模型列表 | `models` 数组，每项含 `name` 与 `enabled`，第一个 `enabled: true` 生效 | 符合规范 | 规范 |
| ASR `language` | 可选；仅当配置时请求才携带该字段（兼容不接受 `language` 的服务） | 符合规范 | 规范 |
| 调用约定（LLM） | 请求 `${base_url}/chat/completions`，鉴权头 `Authorization: Bearer <api_key>`，请求体含 `model`、`messages`、`stream`，支持工具时追加 `tools` | 符合规范 | 规范 |
| 调用约定（ASR） | 请求 `${base_url}/audio/transcriptions`，multipart 含 `file` 与 `model`，可选 `language` | 符合规范 | 规范 |
| 调用约定（T9N） | 走 OpenAI 兼容 Chat Completions，凭证取自 t9n provider | 仅配置占位，未实现翻译调用 | 子集（翻译调用能力） |
| 未识别字段 | 原样保留，不因字段缺失拒绝整个配置 | 符合规范 | 规范 |
| 适配器目录 | agent 侧 `providers/{llm,asr,t9n}/` 按类别组织适配器，目录决定 `type` | 仅消费配置，无适配器层 | 子集（适配器在 agent 侧维护） |

差异性质定义见仓库根 `README.md`。

## 最小形状

### llm（llm-providers.json / agent 的 providers.json）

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

### asr（asr-providers.json）

```json
[
  {
    "name": "free-asr",
    "base_url": "https://api.siliconflow.cn/v1",
    "api_key": "",
    "model": "FunAudioLLM/SenseVoiceSmall"
  }
]
```

### t9n（t9n-providers.json）

```json
[
  {
    "name": "free-t9n",
    "base_url": "https://index-translate.bilibili.com/v1",
    "api_key": "",
    "models": [
      { "name": "Index-Translate-2B", "enabled": true },
      { "name": "Index-Translate-9B", "enabled": false }
    ]
  }
]
```

## 适配器

agent 侧 provider 适配器按类别放在 `providers/{llm,asr,t9n}/` 子目录，目录名决定适配器的 `type`（`llm` / `asr` / `t9n`）。runner `providers/index.js` 递归加载三个子目录，按 `type` 分流读写对应配置文件。

适配器契约按类别分两种风格：

- **LLM（发现式）**：导出 `name`、`baseUrl`、`fetch()`、`adapt(raw)`。`fetch()` 拉取 `${base_url}/models` 原始响应并落盘，`adapt()` 提取 `models[]`；runner 合并写回时保留用户手改的 `enabled`/`fee`/`effort`。可选 `reasoningParam`、`apiKeyEnv`。
- **ASR（声明式）**：导出 `name`、`baseUrl`、`model`、`defaults()`、`callConvention`、`declarative:true`。无模型发现端点，runner 仅在对应配置文件中尚无同名 provider 时写入 `defaults()` 生成的默认条目（`api_key` 留空），不覆盖用户已填字段。内置默认：`providers/asr/silicon-flow.js`。
- **T9N（声明式）**：导出 `name`、`baseUrl`、`models`、`defaults()`、`callConvention`、`declarative:true`。服务端 `/models` 列表含音频模型与推理后端不可用的模型，故适配器显式声明文本翻译候选 `models` 及默认启用项；runner 仅在对应配置文件中尚无同名 provider 时写入 `defaults()`，不覆盖用户已填字段。内置默认：`providers/t9n/bilibili.js`。

声明式适配器的调用约定以 `callConvention` 标识：`openai-audio-transcriptions`（ASR，multipart `file` + `model`，可选 `language`）、`openai-chat-completions`（T9N，OpenAI 兼容 Chat Completions）。mobile-agent 不实现适配器层，只按规范消费三类配置文件，故适配器契约在 mobile-agent 侧标为「子集」。
