# UI 树：USB 设备互联

UI 以文本树表达，不含图像模态；截图与录屏不在本协议范围。

## 形状

```json
{
  "ui": {
    "id": "node-12",
    "type": "button",
    "text": "确定",
    "desc": "confirm",
    "bounds": [120, 640, 180, 48],
    "flags": {
      "clickable": true,
      "focusable": true,
      "editable": false,
      "scrollable": false,
      "checked": false,
      "enabled": true,
      "selected": false
    },
    "children": []
  }
}
```

## 字段

| 字段 | 类型 | 含义 |
|---|---|---|
| `id` | string | 节点标识，由被控端生成，在一次连接内稳定；语义操作据此定位 |
| `type` | string | 控件类型，如 `button` / `text` / `edit` / `scroll` / `checkbox` / `list` / `container` |
| `text` | string | 节点可见文本，无则空串 |
| `desc` | string | 辅助描述（content-description / accessible name），无则空串 |
| `bounds` | `[x, y, w, h]` | 屏幕坐标与尺寸，单位为像素，原点左上 |
| `flags` | object | 状态标志，字段见下表 |
| `children` | array | 子节点数组，叶子为空数组 |

`flags` 字段：

| 字段 | 含义 |
|---|---|
| `clickable` | 可点击 |
| `focusable` | 可获焦点 |
| `editable` | 可编辑 |
| `scrollable` | 可滚动 |
| `checked` | 勾选 / 开关态 |
| `enabled` | 启用态 |
| `selected` | 列表项等的选择态 |

## 采集映射

- 手机侧读取本应用 H5 页面的 DOM 树，映射为本形状；`id` 取节点在 DOM 中的稳定路径。无需无障碍权限，只读本应用自身界面。
- 桌面侧经 AT-SPI 采集可访问对象为本形状的扩展方向，当前环境无 AT-SPI 栈，暂不实现。
- 两端只输出上述字段；原生框架中无法映射的字段留空串或 `false`。

## 约束

- `id` 在同一次连接内对同一节点稳定；断开后不保证延续。
- 语义操作按 `id` 定位，不按 `bounds`；`bounds` 仅用于呈现与定位参考。
- `ui` 树可能较大，由长度前缀帧分片承载，接收端收齐后解析。
