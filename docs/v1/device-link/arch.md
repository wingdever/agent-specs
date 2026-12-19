# device-link 架构

桌面与 Android 设备间的互联协议。命令面独立于 ui-core RPC，链路为 adb forward 的 TCP 字节流。

## 分层

两端对称，任一端都可作调用方；图示为单次调用方向。

```mermaid
flowchart TB
    subgraph CALL["调用方 · 任一端"]
        direction LR
        C1["命令调用"] --> C2["信封封装"]
    end
    subgraph WIRE["adb 通道"]
        direction LR
        W1["分帧分片"] --> W2["TCP 端口"]
    end
    subgraph EXEC["执行方 · 对端"]
        direction LR
        E1["能力执行"] --> E2["结果与事件"]
    end
    CALL --> WIRE --> EXEC
```

## 连接生命周期

手机应用启动即在 loopback 监听；协议握手由桌面用户显式触发，触发时先建立 adb forward；断开不自动重连。

```mermaid
stateDiagram-v2
    state "待握手" as WAIT
    state "握手中" as HANDSHAKE
    state "就绪" as READY
    state "断开" as CLOSED
    [*] --> WAIT: 应用启动监听
    WAIT --> HANDSHAKE: 本地触发连接
    HANDSHAKE --> READY: hello 版本一致
    HANDSHAKE --> CLOSED: 版本不符或拒绝
    READY --> CLOSED: 拔线或主动断开
    CLOSED --> [*]
```

## 一次界面操作的闭环

语义操作按节点 id 发起，响应自动回传新树，无需再拉一次。

```mermaid
sequenceDiagram
    participant A as 调用方
    participant B as 被控端
    A->>B: device.ui.tree
    B-->>A: ui 树
    A->>B: device.ui.act {nodeId, action}
    B->>B: 执行语义动作
    B-->>A: {ok, ui} 新树
```

## 帧与重组

JSON 载荷按长度前缀切帧；大消息分片，接收端收齐后重组再解析。

```mermaid
flowchart TB
    subgraph SEND["发送端"]
        direction LR
        S1["JSON"] --> S2["按 MTU 分片"] --> S3["长度前缀帧"]
    end
    subgraph RECV["接收端"]
        direction LR
        R1["按长度收齐"] --> R2["重组"] --> R3["JSON"]
    end
    SEND --> RECV
```

## 命令面

三组命令，均使用独立命名空间 `device.*`。

```mermaid
flowchart TB
    subgraph FS["device.fs.*"]
        direction LR
        F1["list"]
        F2["read"]
        F3["write"]
        F4["remove"]
    end
    subgraph UI["device.ui.*"]
        direction LR
        U1["tree"]
        U2["act"]
    end
    subgraph CFG["device.config.providers.*"]
        direction LR
        C1["get"]
        C2["upsert"]
        C3["sync"]
    end
```

## Provider 配置

远程编辑走 get/upsert，整份同步走 sync，两条路径并存。

```mermaid
sequenceDiagram
    participant D as 桌面
    participant P as 手机
    opt 远程编辑
        D->>P: providers.get {type}
        P-->>D: providers
        D->>P: providers.upsert {payload}
        P-->>D: ok
    end
    opt 整份同步
        D->>P: providers.sync {type, mode}
        P-->>D: {ok, applied}
    end
```

## 对称性与边界

- 手机为被动 responder、桌面为 initiator；协议层两端对称，不区分命令方向。
- 多个请求并发在途，以 `callId` 配对，响应可乱序；事件帧不带 `callId`。
- 连接即授权；`api_key` 经 adb 通道明文帧传输并存于手机应用私有配置的明文 JSON。
- 不进入 agent 会话、工具或审批体系，不含图像模态。
