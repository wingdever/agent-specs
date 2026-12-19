# UI 树：USB 设备互联

UI 以文本树表达，不含图像模态；截图与录屏不在本协议范围。

树面向控制方（人或模型）回答三件事：

1. **结构**：界面由哪些具名部分组成（容器有名字）；
2. **当前所示**：现在在哪个页面、哪些层叠在上面、什么在屏幕外；
3. **可做之事**：每个节点允许哪些动作，以及全局动作。

## 形状

```json
{
  "screen": {
    "page": "chat-page",
    "title": "中英翻译",
    "busy": false,
    "layers": ["page", "modal:permission"],
    "actions": ["back"],
    "truncated": false
  },
  "ui": {
    "id": "root",
    "name": "root",
    "type": "container",
    "children": [
      {
        "id": "page",
        "name": "page",
        "type": "layer",
        "covered": true,
        "children": [
          {
            "id": "page/chat-page/composer/input-textarea",
            "name": "input-textarea",
            "type": "edit",
            "desc": "长按输入框录音…"
          }
        ]
      },
      {
        "id": "modal:permission",
        "name": "modal:permission",
        "type": "layer",
        "children": [
          { "id": "modal:permission/perm-allow-btn", "name": "perm-allow-btn", "type": "button", "text": "允许", "protected": true }
        ]
      }
    ]
  }
}
```

`ui` 的根为 `root`，其子节点为各个可见层，自底向上排列。

## screen 字段

| 字段 | 类型 | 含义 |
|---|---|---|
| `page` | string | 当前页面名，由被控端应用给出 |
| `title` | string | 当前页面标题，可空 |
| `busy` | bool | 应用是否处于进行中状态（如模型回复流式输出中） |
| `layers` | string[] | 可见层，自底向上；`page` 为底层，其上如 `sidebar`、`modal:<name>` |
| `actions` | string[] | 全局动作，如 `back`、`nav:<tab>`；以 `nodeId: "screen"` 调用 |
| `truncated` | bool | 为满足帧大小上限，树被裁剪过（屏外文本缩短或省略） |
| `unnamed` | array | 仅在请求 `audit: true` 时给出：可操作却未命名、因而无法被控制的控件，供开发时补标注 |

应用可在 `screen` 中附加自身状态字段（如 `agent`、`sessionId`）；控制方忽略不认识的字段。

## 节点字段

除 `id` 外均可省略；省略即取缺省值。

| 字段 | 类型 | 缺省 | 含义 |
|---|---|---|---|
| `id` | string | — | 具名路径，见「标识」 |
| `name` | string | — | 节点名，由应用标注 |
| `type` | string | `container` | `layer` / `container` / `button` / `edit` / `text` / `toggle` / `checkbox` / `list` |
| `text` | string | `""` | 可见文本；编辑框为当前值；未标注后代的文本并入此处 |
| `desc` | string | `""` | 辅助描述（aria-label / title / placeholder） |
| `actions` | string[] | `[]` | 该节点当前允许的动作；为空表示只读 |
| `state` | object | `{}` | 真实状态：`checked`、`selected`、`pressed`；`enabled` 仅为 `false` 时给出 |
| `offscreen` | bool | `false` | 在视口或滚动容器之外；可先执行 `reveal` |
| `covered` | bool | `false` | 所在层被上层覆盖，节点不接受动作 |
| `protected` | bool | `false` | 受保护节点（如工具审批），控制方可见不可操作 |
| `secret` | bool | `false` | 机密节点（如密码、API Key）：从不回传其值，`text` 为空；仍可 `setText` 写入 |
| `cut` | bool | `false` | `text` 被缩短过（单段过长，或为满足帧大小而截短）；用 `device.ui.text` 读全文 |
| `bounds` | `[x,y,w,h]` | — | 仅在请求 `bounds: true` 时给出，供可视化 |
| `children` | array | `[]` | 子节点 |

## 结构：具名容器

- 被控端应用为有意义的部分标注名字；未标注的容器被压平，其子节点上提到最近的具名祖先，其文本并入该祖先的 `text`。
- 未标注、但自身可操作的控件不给动作，只以文本出现；控制面只覆盖已标注部分。
- 手机侧：名字取 `data-ui` 属性，缺省回落为元素 `id`；空的 `data-ui=""` 表示纯包装层，即使有 `id` 也不命名。

## 标识

- `id` 为从层根到节点的名字路径，以 `/` 分隔，如 `page/chat-page/composer/send-btn`。
- 重复项以键区分：`<name>[<key>]`，键由应用给出（如 `agent-grid/agent-card[translator]`、`message-list/assistant[3]`）。无键的同名兄弟以序号区分，稳定性弱于键。
- 名字路径不随无关节点的增删而变化；同一路径在不同时刻指向同一逻辑部件。

## 动作

`device.ui.act {nodeId, action, value?, waitMs?}`：

| action | value | 含义 |
|---|---|---|
| `click` | — | 点击 |
| `setText` | 字符串 | 写入编辑框 |
| `toggle` | — | 切换开关 / 勾选 |
| `select` | 选项值 | 选择下拉项 |
| `scroll` | `up` / `down` | 滚动该容器约一屏 |
| `reveal` | — | 把屏外节点滚入视口 |
| 应用声明的动作 | 由应用定义 | 只在节点 `actions` 列出时可用 |
| `back` / `nav:<tab>` | — | 全局动作，`nodeId` 为 `screen` |

- 只接受节点 `actions` 中列出的动作；否则回失败响应并给出允许的动作集。
- `covered` 或 `protected` 节点上的任何动作都回失败。
- 动作执行后，被控端等待界面稳定（`busy` 为 `false` 且两次采样一致），上限 `waitMs`（缺省 2000，最大 60000）后回传 `{ok, settled, screen, ui}`；`settled: false` 表示到时仍未稳定。

## 大小

- 单帧上限 64 KiB。被控端优先保证 `screen` 与视口内节点完整：先缩短屏外节点文本，再省略屏外文本，并置 `screen.truncated`。
- 分片重组在两端均未实现；在实现之前，超出上限的响应回失败响应，不断开连接。

## 读全文

树里的长文本会被缩短（节点标 `cut`），文本也会压成一行。`device.ui.text {nodeId, maxChars?}` 只读，返回单个节点的完整文本：

```json
{ "nodeId": "page/chat-page/message-list/assistant[2]", "name": "assistant", "type": "container",
  "text": "第一段\n\n第二段", "length": 2257, "truncated": false }
```

- 输入框返回其值；其他节点返回其下全部文本（含并入它的未命名元素和具名子节点），块级元素之间保留换行，`pre` 内保留空白。可见性规则与树一致（折叠的 `details` 内容也算）。
- 机密节点拒绝；容器内的机密元素与其他表单值跳过，不会经由容器读出。被覆盖、受保护的节点可读。
- `maxChars` 缺省 20000，最大 100000；超出时 `truncated: true`，`length` 为全文长度。
- 节点 id 不存在时失败（"node not found … fetch the tree again"），与 `device.ui.act` 一致。

## 采集映射

- 手机侧读取本应用 H5 页面的 DOM；名字、键、层、受保护、机密与应用动作来自 `data-ui`、`data-ui-key`、`data-ui-layer`、`data-ui-protected`、`data-ui-secret`、`data-ui-actions` 属性（密码输入框自动视为机密，即使被切换为明文显示），`screen` 的应用状态来自页面提供的 `window.__uiScreen()`。无需无障碍权限，只读本应用自身界面。
- 桌面侧经 AT-SPI 采集可访问对象为本形状的扩展方向，当前环境无 AT-SPI 栈，暂不实现。

## 兼容

- 本版本取代早期「全量 DOM + `flags` + 位置路径 id」形状；`flags` 不再给出，由 `actions` 与 `state` 替代。
- 控制方应以 `actions` 判定可操作性，不以 `type` 推断。
