# Agent 生态

本文是生态的全景导览：有哪些成员、各自负责什么、彼此靠什么连接。本文不定义约定；约束以 `docs/` 下的 v1、v2 约定为准。尚未定论的生态级议题见 [`ECOSYSTEM-OPEN.md`](ECOSYSTEM-OPEN.md)。

## 两个层次

- **广义生态**：以 `people-intelligence` 为愿景与价值观的整套协作与作品群，包括独立平台、主题实践，以及承载这些构想的 Agent 技术生态。
- **Agent 技术生态**：围绕 `agent` 的可替换实现、跨实现约定、节点互联、宿主与能力服务；回答一个 agent 能借谁的手、眼、记忆、通道和宿主。

## 广义生态

- **people-intelligence** — 愿景与价值观所在：平民智能纲领，回答为谁服务、用什么手段、成本怎么记、公共品如何产生等立场问题；各参与者自己的取舍与项目清单按作者分别记录。它是价值层面的文本，不定义技术约定。
- **coopnet** — 合作网络与网页服务平台，面向合作社 / 集体组织的协作场景（劳动工时、任务、民主议事投票、财务、群聊等）。当前与 agent 没有运行时连接，也尚未 agent+；属于广义生态的独立平台，不属于 Agent 技术生态。
- **Games/pvz（PvZ Turn-Based）** — 基于 Godot 的回合制 PvZ 风格游戏，生态「开发游戏」主题的实践项目；仓库带 AI 协作开发约定与规则真源文档。当前不与 Agent 技术生态成员发生运行时连接。

## Agent 技术生态

### 当前主线

以用户在外面也能方便地远程开发与学习为第一需求，生态成员按是否服务这条主线决定投入：

- `mobile-agent` 是随身入口与远程控制面；
- `agent` 云端节点（`host.js`）是常驻工作环境，承载持续运行的任务与工作区；
- `agent-specs` 保障手机可靠控制云端节点；
- `codebuddy-service` 在云端节点上用 CodeBuddy 免费额度执行 kb-tree 学习问答与写回、只读安全审查与自管理，并以自托管控制台/手机 runtime 暴露；
- `rag`、`kb-tree`、`skills-hub` 服务于学习与资料；
- `channel-service` 可作为任务通知与 IM 触达；
- `sysmgr` 在服务器侧提供安全事实、提议与受控执行，供 `codebuddy-service` 与 `agent-host` 消费；本机侧做运维与登记；
- 桌面节点暂作开发与本地能力节点；`coopnet` 与 `Games/pvz` 不占当前主线。

### 三节点

桌面、手机、云端三个节点各有所长，按需互联互通：

- **agent（桌面节点）** — 个人 AI Agent Harness。一套 core 驱动 Electron UI、HTTP/IPC、ACP、A2A、IM channels 多个入口；loop、工具、transport、UI、skills、providers 均可替换。强在本地文件、桌面、重型工具与本地算力；联网受宿主环境限制；暂作开发与本地能力节点。
- **agent 云端节点（`host.js`）** — 同一 `agent` core 的无界面运行形态：不启 Electron，只起本地回环 HTTP 与远程 mTLS 监听；对外由 `pnpm host` 启动。强在公网常驻、随时可达，承载持续运行的任务与远程开发/学习环境；4G 内存服务器即可运行。
- **mobile-agent（手机节点）** — Android 本地优先客户端：日常使用入口，本地运行 core 子集，远程控制云端或桌面 agent，作为 device-link 设备端，并承载用户间互通（见下节）。与 agent 按 agent-specs 对齐语义，不共用代码。

节点互联分阶段推进：当前主线只需要手机远程控制云端 server 节点（手机对桌面节点的远程控制作为已有能力保留）；以后要把全部节点跑通，包括节点间相互委托任务与分享能力。节点之间共享 agent-specs 的对外语义，外部能力经 MCP/HTTP/技能挂载；各节点各自持有会话、工作区与数据，当前不做节点间同步。

### 跨实现约定

- **agent-specs** — 本仓库。Agent 技术生态的跨实现约定真值源，只存约定、不存实现代码。约定取自 agent 的真实对外语义，agent 天然符合；mobile-agent 按约定实现，差异按「规范 / 子集 / 扩展 / 实现自由」标注。

### 身份平面

身份分成两套互不合并的密钥体系：

- **用户身份**：`mobile-agent` 的 P-256 身份密钥、名片、信赖声明与账户证明，用于用户与用户之间的认证和互通。
- **设备身份**：各节点的主机密钥与客户端证书（主机密钥、`authorized_keys`、配对关系），用于用户自己的设备之间谁可以连接谁。

两者作用不同，先不统一，也不互相替代。节点间委托任务与分享能力的授权建立在设备身份上，不借用用户身份。

设备身份还用于服务器高危动作的提议决定：手机设备密钥签「提议 id + 动作 id + 参数规范化哈希 + 选择 + 过期时间」，`sysmgr` 的 root 特权助手用 `agent` 的已授权设备公钥表验签并查单次使用记录后执行；决定可经任意渠道搬运，验签只在执行点。

### 连接与用户间互通

- **network-relay** — 网络中继，给没有公网地址的设备做端到端加密的存储转发。中继读不到内容、认不出用户、不做判断、不是中心；任何人可用一条命令运行，用户自选并随时更换。提供私密队列、公开槽、公开群组与机器人 SDK，协议约定规划写入 agent-specs v2 的 `relay/` 与 `identity/`，尚未成文。
- **用户间互通** — 先通过 `mobile-agent` 打通：身份密钥与名片、互认与信赖传递、经 `network-relay` 的跨网私聊与声明交换、公开资料、公开群组与机器人。中继机器人是首个以普通身份参与群组的 bot 形态；agent 节点正式接入用户网络留待后续。
- **channel-service** — 独立运行的 IM 通道服务。持有平台连接、消息历史（SQLite WAL）与实例锁，对外只暴露 HTTP/SSE。agent core 是另一个进程的消费者：订阅 `/messages/subscribe` 取入站消息，经 `POST /proactive` 回送，按需读 `/history`；平台凭据与历史库留在服务侧，agent 只持有实例绑定。实例清单在服务仓库的 `channels.json`，凭据不复制给 agent。

### 宿主

- **sysmgr** — 系统管理 Web 控制台，core + 插件式功能模块（包、服务、端口、进程、存储、应用、项目等）。`projects` 模块是 `~/Projects` 的运行登记册：项目登记、端口归属与应用绑定；其余模块提供宿主环境事实（服务状态、监听端口、进程、磁盘）。运行在本机（Arch）与服务器（Ubuntu，`agent` 用户）两处：本机侧做运维与登记；服务器侧另提供 `network`、`security`、`proposals` 模块，给出暴露面、防火墙、sshd 与凭据权限、更新与登录摘要等安全事实和确定性候选，流转高危动作提议，并由 root 特权助手按动作分级执行——低风险收窄动作（封单个源 IP、收紧凭据权限、重启异常服务）直接放行，高危动作（sshd / 防火墙策略、软件更新、启停公网服务、改监听或 TLS 配置、增删设备授权、批量封禁）须带设备签名的提议决定、在助手内验签后执行。服务器侧事实与提议经 HTTP API / CLI / MCP 供 `codebuddy-service` 的审查 worker 与 `agent-host` 消费；手机经 `codebuddy-service` 控制台已有的鉴权通道代理读取提议、追加意见并转交设备签名决定（`/api/sysmgr/*`）。除安全事实外，`network` 还提供实时流量、流量历史与策略护栏内的按规则抓包，`filewatch` 维护文件系统变更时间线，`memory` 提供内存检查与历史，`resources` 识别高占用/高活跃应用并交给 CodeBuddy 编写识别与处理建议文档；Web 控制台自身支持令牌登录（可选鉴权）并经 nginx 自托管。

### 执行服务

- **codebuddy-service** — CodeBuddy 外部 worker 服务。独占 CodeBuddy CLI 登录态与凭据、worker 实例配置（含 kb-answer、server-audit、codebuddy-manager 等）、ACP 会话与报告历史、每日签到与剩余积分查询，对外暴露 HTTP/SSE 与自托管控制台；agent 的路由层、桌面浏览器与 mobile-agent 都是它的消费者，Task/Assignment/Report 治理与角色接管留在 agent。

### 能力服务

- **rag** — 检索引擎。对任意路径下的文档集建向量索引，经 MCP 暴露 `search_docs`、`ask_docs`、`reindex_docs`、`rag_stats`、`list_collections`。当前文档集为 `default`（`~/Documents`）与 `kbtree`（kb-tree 的知识树）。
- **kb-tree** — 结构化知识库。离线 Markdown 知识树仓库，按 `gtrees/`、`strees/`、`tables/`、`specs/` 组织；`tools/kb-mcp` 提供读写 MCP，`tools/kb-index` 提供本地索引与评测，`skills/` 与 `tools/` 是建构方法、不进检索索引。
- **skills-hub** — 技能真值源。根目录 `index.csv` 登记技能元信息，`skills/<name>/` 放 `SKILL.md` 与 `eval.jsonl`；自带只读 MCP server（`list_skills`、`search_skills`、`get_skill`、`stats`）。`~/.agents/skills` 通过软链指向本仓库技能，供多个 agent 加载；agent 侧 `user/skills.json` 只是管理视图，不参与加载决策。
- **docindex** — 文档索引器。按元数据规范审查、规范、复用 Markdown 知识库；提供 CLI、本地 Web 界面与 MCP 服务。文件（含 front matter）是唯一真源，SQLite 只是可重建的派生缓存。
- **netseeker** — 本地 Web 应用。多源抓取正文并做跨源交叉验证，配套结构化知识库（实体、产品、类目、性状）。当前未以 MCP 接入 agent。

## 连接关系

```mermaid
flowchart LR
    subgraph 节点
        D[agent 桌面]
        S[agent 云端 host.js]
        M[mobile-agent 手机]
    end

    SP[agent-specs]
    D -.->|对外语义取自| SP
    S -.->|同一 core| SP
    M -.->|按约定实现| SP

    M <-->|remote mTLS 远程控制| D
    M <-->|remote mTLS 远程控制| S

    M <-->|身份 / 私聊 / 公开群组| NR[network-relay]
    SP -.->|v2 relay / identity 待成文| NR

    D <-->|HTTP / SSE| C[channel-service]
    S <-->|HTTP / SSE| C

    CS[codebuddy-service]
    D -->|HTTP / SSE 派工与报告| CS
    S -->|HTTP / SSE 派工与报告| CS
    CS -->|ACP| CB[CodeBuddy CLI]

    R[rag]
    K[kb-tree]
    H[skills-hub]
    DI[docindex]
    N[netseeker]

    D -->|MCP| R
    D -->|MCP| K
    D -->|MCP| H
    D -->|MCP| DI
    D -.->|规划接入| N
    S -.->|可按需挂载| R
    S -.->|可按需挂载| K
    S -.->|可按需挂载| H

    Y[sysmgr]
    Y -.->|项目 / 端口 / 服务登记| D
    S <-->|HTTP / CLI 安全事实、提议、签名决定| Y
    CS <-->|HTTP / CLI 审查事实与提议| Y
    M -.->|经同设备渠道读提议、提交意见与签名决定| Y

    R -.->|kbtree 文档集| K
    H -.->|软链装载| D
    H -.->|软链装载| M

    PI[people-intelligence] -.->|愿景与价值观| SP
    G[coopnet]
    P[Games/pvz]
```

`coopnet` 与 `Games/pvz` 属于广义生态，当前不与 Agent 技术生态成员存在运行时连接。

## 约定范围

agent-specs 当前约束 `agent`（桌面与云端同一语义）与 `mobile-agent` 两端的对外语义，覆盖 RPC 命令与事件、配置、会话逻辑模型、前端流式渲染、模型工具与桌面-Android 设备互联。v1 是事实约定；v2 是尚无事实语义能力的建议目标，转正前不构成违约。

channel-service、codebuddy-service、rag、kb-tree、skills-hub、docindex、netseeker、sysmgr 是 Agent 技术生态成员，但不属于当前约定范围；它们与 agent 的对接方式（HTTP/SSE、MCP、技能加载、HTTP/CLI）由各自仓库的文档说明。network-relay 的协议与身份约定规划进入 v2（`docs/v2/relay/`、`docs/v2/identity/`），成文前不构成本仓库的约定。coopnet 与 Games/pvz 不属于 Agent 技术生态，不与 agent-specs 发生约定关系。

## 数据分工

- **节点数据**：桌面、手机、云端节点各自持有会话、工作区与数据；当前不做节点间同步。
- **rag 与 kb-tree**：rag 是引擎，作用于文档集；kb-tree 是知识载体，其知识树作为 rag 的一个文档集。索引由 agent 显式触发更新，kb-tree 的 `index/` 是生成物、不随仓库分发。
- **skills-hub 与其他项目**：技能元信息以 skills-hub 的 `index.csv` 为唯一真值源；技能正文可留在本项目或经登记引用上游仓库，`~/.agents/skills` 只做装载。
- **docindex**：面向 Markdown 知识库做元数据审查与检索，索引库可从文件重建；知识内容仍以文件为准。
- **channel-service**：消息历史与平台凭据由通道服务独占，agent 侧不落第二份。
- **codebuddy-service**：CodeBuddy 登录态与凭据、worker 实例配置、ACP 会话、报告历史由本服务独占，agent 只持有 Task/Assignment/Report 治理事实。
- **network-relay**：只存收发端到端加密后的密文与公开资料，不持有用户身份与通讯录；身份密钥由客户端持有。
- **sysmgr**：系统状态实时查询，SQLite 只存用户自己的知识（项目、端口用途、归属、公网放行登记等）与提议、意见、决定记录；凭据文件只记路径与权限元数据，不落凭据值。

## 仓库托管

各项目主仓位于 Gitee（账号 `wingdever`），GitHub 同名仓库由 Gitee 镜像同步。

## 运行环境约束

- 个人电脑（agent 桌面宿主）只通过手机热点联网，没有独立长期在线的网络；手机离开后电脑离线，无法作为跨网远程控制的常驻目标。
- 公网服务器内存 4G，适合运行轻量常驻服务（云端 agent 节点、`network-relay`、隧道入口），不适合本地大模型与重型服务。
- 远程控制据此分层：手机与电脑在同一热点/局域网时走直连；跨网实时控制以云端常驻 agent 节点为目标，或等电脑具备独立联网条件后再启用隧道。
