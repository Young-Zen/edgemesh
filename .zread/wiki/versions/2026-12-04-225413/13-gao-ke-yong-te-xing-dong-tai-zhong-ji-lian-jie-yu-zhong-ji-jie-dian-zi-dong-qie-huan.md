EdgeMesh 的高可用（HA）特性是其区别于传统 Service Mesh 数据面的核心能力之一。它将原本集中部署的 `edgemesh-server` 中继能力下沉到每个 `edgemesh-agent` 的 **EdgeTunnel** 模块中，使任意具备条件的边缘节点都能自动成为中继节点，并通过 DHT 候选发现、心跳保活与 libp2p AutoRelay 三层机制，实现中继连接的**动态建立**与中继节点的**自动切换**。本页面向中级开发者，从设计动机、架构组件、运行时机制到配置实践，完整剖析这一特性。

## 设计动机：从集中式中继走向分布式中继

在旧版架构中，EdgeMesh 由 `edgemesh-server` 与 `edgemesh-agent` 两部分组成：所有需要中继的连接都必须经过云端唯一的 server 节点，由它协助两个 agent 交换 peer 信息以尝试打洞，打洞失败时再充当流量中继。这种集中式结构带来了三类边缘场景痛点：**其一**，连接数过大或流量过重时会产生单点故障与高负载问题；**其二**，中继服务器地理位置过远会显著增加转发延迟，例如上海的两个边缘应用通信却要绕行北京数据中心；**其三**，处于私有局域网内的 agent 无法连接外网的 server，一旦脱离中心整个集群的服务即告失效。

HA 特性的解决思路是**去中心化**：将 server 的 autorelay、autonat 能力移植进 agent，让边缘节点在需要时为其他节点提供中继与打洞服务，同时引入 mDNS 机制使私有局域网内节点具备网络自治能力。新旧架构的能力分布对比如下：

| 维度 | 旧架构（集中式） | 新架构（HA 分布式） |
| --- | --- | --- |
| 中继角色承担者 | 云端唯一 `edgemesh-server` | 用户指定的 `relayNodes` + 具备公网可达性的任意 agent |
| 单点故障风险 | server 宕机即全网连接中断 | 中继失效后经 AutoRelay 自动切换至候选中继 |
| 部署形态 | server 与 agent 分开部署 | 中继能力合并进 agent 的 EdgeTunnel 模块，无需独立部署 |
| 私网自治 | agent 必须连通云上 server | mDNS 保证同 LAN 节点在云边断连后仍可互通 |
| 中继时延 | 取决于 server 位置 | 用户可按地理分布就近指定中继，DHT 进一步发现最近候选 |

Sources: [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L1-L60), [ha.md](docs/guide/ha.md#L1-L40)

## HA 架构总览：EdgeTunnel 的核心组件

HA 特性的全部逻辑收敛在 `EdgeTunnel` 结构体中。它同时扮演两种角色：作为**客户端**，它持续寻找并维护与中继节点的连接；作为**服务端**（当本节点被配置为中继时），它启动 relayv2 服务为其他节点提供中继转发。理解这一结构的关键字段，是理解后续所有机制的前提：

```mermaid
flowchart TB
    subgraph Core["EdgeTunnel 核心状态"]
        HOST["p2pHost<br/>libp2p 主机（全部能力的执行载体）"]
        RM["relayMap<br/>中继节点地址表 RelayMap"]
        NPM["nodePeerMap<br/>K8s 节点名 → peer.ID 映射"]
        RELAY["relayService<br/>relayv2 中继服务（仅中继节点）"]
        ISRELAY["isRelay<br/>本节点是否为中继"]
    end

    subgraph Loops["三大常驻循环"]
        RF["runRelayFinder<br/>候选中继发现（DHT）"]
        HB["runHeartbeat<br/>中继连接保活"]
        CW["runConfigWatcher<br/>中继列表热更新"]
    end

    subgraph LibP2P["libp2p 内建机制"]
        AR["AutoRelay<br/>候选池管理与自动切换"]
        HP["HolePunching<br/>NAT 打洞"]
        AN["AutoNAT<br/>公网可达性探测"]
    end

    RF -- "投递候选" --> PS["peerSource 通道"] --> AR
    HB -- "断线重连" --> RM
    AR -- "选定中继后" --> HOST
    CW -- "重建 relayMap" --> RM
    RELAY -.-> HOST
```

各字段职责一览：

| 成员 | 类型 | 职责 |
| --- | --- | --- |
| `p2pHost` | `p2phost.Host` | libp2p 主机，负责执行连接、流复用等全部底层功能 |
| `relayMap` | `RelayMap`（`map[string]*peer.AddrInfo`） | 存储中继节点的 peer 信息与多地址，是切换时的候选来源 |
| `nodePeerMap` | `map[string]peer.ID` | 维护 Kubernetes 节点名与 libp2p peer ID 的映射 |
| `relayService` | `*relayv2.Relay` | 中继节点的 circuit-v2 中继服务实例 |
| `isRelay` | `bool` | 标识本节点是否承担中继角色 |
| `holepunchService` | `*holepunch.Service` | libp2p 打洞服务，中继切换失败时的直连兜底 |
| `cfgWatcher` | `*fsnotify.Watcher` | 监听配置文件变化，支撑中继列表的运行时热更新 |

Sources: [module.go](pkg/tunnel/module.go#L38-L52), [tunnel.go](pkg/tunnel/tunnel.go#L29-L36)

## 动态中继连接：四层保障机制

"动态中继连接"并非单一机制，而是由**资格判定 → 启动注册 → 持续发现 → 心跳保活**四个环节组成的闭环。每一层都对应一个独立的后台循环，任何一环失效都不会导致整体瘫痪。

### 第一层：中继资格判定与 relayv2 服务启动

节点启动时，`newEdgeTunnel` 会先用节点名通过 MD5 摘要生成确定性种子，进而派生 Ed25519 私钥与 peer ID——这意味着**节点名不变则 peer ID 永远不变**，中继地址可以被预先写死在配置中。随后代码将配置中的 `relayNodes` 转化为 `relayMap`，并检查本节点名是否出现在其中：只有**同时满足"在 relayMap 中"与"运行模式为 ServerAndClient"** 两个条件的节点，才会追加 `advertiseAddress` 地址工厂并启动 relayv2 中继服务，日志输出 `Run as a relay node`。

这一判定还伴随一个关键的可达性策略：若本节点不是中继，且 relayMap 中没有任何公网 IP、或本机所有网卡 IP 均为私网地址，则会强制调用 `libp2p.ForceReachabilityPrivate()` 将自身标记为私网不可达节点。该设计确保这类节点在 AutoRelay 体系中被稳定地视为"需要中继的客户端"，而非试图充当服务端。

Sources: [module.go](pkg/tunnel/module.go#L120-L128), [module.go](pkg/tunnel/module.go#L130-L134), [module.go](pkg/tunnel/module.go#L195-L203), [util.go](pkg/tunnel/util.go#L38-L60)

### 第二层：BootstrapConnect——启动期的中继注册

主机创建完成后，agent 会对 relayMap 中的全部中继节点发起并发 bootstrap 连接。该过程内嵌了一个最长一分钟的轮询重试：每 10 秒批量重连一次失败的节点，直至全部连通或超时。值得注意的是，bootstrap 失败**不会阻断模块启动**——代码在此处仅打印告警，明确注释是为了让"无法访问外部网络的边缘区域仍然可以工作"，这正是私网自治场景在启动路径上的体现。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L421-L463), [module.go](pkg/tunnel/module.go#L215-L227)

### 第三层：Relay Finder——DHT 驱动的候选中继持续发现

这是"动态"二字的核心。`runRelayFinder` 以 `FinderPeriod`（默认 60 秒）为周期循环执行两件事：**其一**，把 relayMap 中配置的静态中继持续投递给 `peerSource` 通道，确保同局域网内的节点也能向它们发送 RESERVE 请求；**其二**，通过 WAN DHT 调用 `GetClosestPeers` 检索与自身 peer ID 距离最近的节点，将其作为**动态候选中继**投递给 `peerSource`——这实现了中继选择的"就近原则"，无需人工干预即可发现延迟更低的中继。

对于动态发现的 peer，`refreshRelayMap` 会将其地址过滤（剔除私网地址与 `p2p-circuit` 中继地址）后合并进 relayMap，使静态配置与动态发现互相增强。依赖链路如下：`peerSource` 是一个容量为 `MaxCandidates` 的缓冲通道，AutoRelay 模块从中消费候选并逐个发起 RESERVE，成功的进入候选池。

```mermaid
sequenceDiagram
    participant RF as Relay Finder<br/>(每 60s)
    participant DHT as WAN DHT
    participant PS as peerSource 通道
    participant AR as libp2p AutoRelay
    participant R as 中继节点

    loop 每个 FinderPeriod 周期
        RF->>RF: 投递 relayMap 中静态中继
        RF->>DHT: GetClosestPeers(自身ID)
        DHT-->>RF: 返回 KAD 距离最近的节点
        RF->>PS: 投递静态 + 动态候选
        RF->>RF: refreshRelayMap 更新地址(过滤私网/circuit)
    end
    PS-->>AR: 消费候选 AddrInfo
    AR->>R: 逐个发送 RESERVE 申请
    R-->>AR: 预留成功 → 进入候选池
```

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L495-L539), [tunnel.go](pkg/tunnel/tunnel.go#L541-L556), [module.go](pkg/tunnel/module.go#L264-L265), [util.go](pkg/tunnel/util.go#L183-L191)

### 第四层：Heartbeat——中继连接的心跳保活

`runHeartbeat` 以 `HeartbeatPeriod`（默认 120 秒）为周期，并发地对 relayMap 中所有中继执行 `connectToRelay` 检查：若已存在连接则直接跳过；否则进入最多 3 次、间隔 2 秒的重连循环。`RetryTime` 与 `RetryInterval` 两个常量即定义于此。这层机制保证中继连接的抖动能在一个心跳周期内被自愈，而不需要等到流量失败时才被动发现。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L558-L569), [tunnel.go](pkg/tunnel/tunnel.go#L571-L606), [tunnel.go](pkg/tunnel/tunnel.go#L21-L27)

## 中继节点自动切换：AutoRelay 机制解析

当中继 R1 失效时，业务连接如何无感地迁移到 R2？答案在 libp2p 的 AutoRelay 模块与 EdgeMesh 的两处配合设计上。

**候选池即故障域冗余。** 初始化时通过 `libp2p.EnableAutoRelayWithPeerSource` 装配 AutoRelay：它从 `peerSource` 通道消费候选，维护一个"已预留"的中继池，并在当前中继不可用时自动从池中选取替代者重新拨号。EdgeMesh 对其参数做了两处精细化修正（`normalizeAutoRelayConfig`）：候选池上限 `maxCandidates` 至少等于 relayMap 中的中继数量，保证每个静态中继都能进入候选池；最小候选数强制 ≥1，修复了 `WithMinCandidates(0)` 导致 `peerSource` 永不触发的问题（issue #583）；单中继部署时显式设置期望中继数为 1，避免默认值 2 造成无限等待。

**circuit 地址预注入。** EdgeMesh 在两处主动为目标节点附加所有中继的 circuit 地址（形如 `/ip4/<relay-ip>/tcp/20006/p2p/<relay-id>/p2p-circuit`）：DHT 发现非中继节点时立即注入以避免 RESERVATION 延迟；`GetProxyStream` 建立业务流时再次注入并以 `PermanentAddrTTL` 写入 peerstore。配合 `network.WithUseTransient(ctx, "relay")` 打开"可容忍中继的瞬态连接"，libp2p 拨号时会在直连地址与全部 circuit 地址间依次尝试——当前中继失效时，下一次拨号自然落到下一个可用的中继上，**切换因此成为拨号重试的自然结果，而非显式的故障转移流程**。

```mermaid
sequenceDiagram
    participant A as 节点 A（客户端）
    participant R1 as 中继 R1
    participant R2 as 中继 R2
    participant B as 节点 B（对端）

    Note over A: Linkab 业务流经 R1 中继
    A->>R1: circuit 流量转发
    R1->>B: 转发至对端
    Note over R1: ✗ R1 宕机/不可达
    Note over A: ① Heartbeat 检测连接丢失<br/>② AutoRelay 从候选池选 R2<br/>③ 下次 NewStream 拨号注入 R2 circuit 地址
    A->>R2: RESERVE + circuit 拨号
    R2->>B: 转发至对端
    Note over A,B: Linkab 自动恢复，业务无感
```

三种连接路径的对比：

| 路径 | 建立方式 | 适用场景 | 失效行为 |
| --- | --- | --- | --- |
| 直连 | DHT/mDNS 发现后的直接拨号 | 同 LAN 或公网可达节点 | N/A（最优路径） |
| 中继转发 | circuit 地址经 relayMap 静态中继 | 跨 NAT 且打洞失败 | Heartbeat 重连 + AutoRelay 换候选 |
| 打洞直连 | HolePunching 服务协商 | 中继存在但追求更低时延 | 回退至中继转发 |

Sources: [module.go](pkg/tunnel/module.go#L136-L143), [module.go](pkg/tunnel/module.go#L293-L333), [tunnel.go](pkg/tunnel/tunnel.go#L133-L143), [tunnel.go](pkg/tunnel/tunnel.go#L274-L279), [util.go](pkg/tunnel/util.go#L70-L81)

## 运行时热更新：中继列表与中继角色的动态调整

HA 特性支持**不重启进程**调整中继拓扑。`runConfigWatcher` 基于 fsnotify 监听配置文件路径，并针对 Kubernetes ConfigMap 使用符号链接的特性做了专门适配——ConfigMap 更新时会触发文件删除事件（`fsnotify.Remove`），watcher 需重新挂载新文件后再触发重载。收到变更后，`doReload` 依次执行：重新读取配置生成新 `relayMap` → 检查本节点名是否出现在新列表中 → 动态启动或关闭 relayv2 服务（中继角色的晋升与降级）→ 立即对新 relayMap 执行一轮 `connectToRelays("Watcher")`。

```mermaid
flowchart LR
    A["kubectl edit configmap<br/>edgemesh-agent-cfg"] --> B["ConfigMap 更新<br/>(符号链接重建)"]
    B --> C{"fsnotify 事件"}
    C -- "Remove(符号链接场景)" --> D["重新挂载 watcher"]
    C -- "Write(普通文件)" --> E["doReload"]
    D --> E
    E --> F["重新生成 relayMap"]
    F --> G{"本节点在列表中?"}
    G -- "是且无服务" --> H["启动 relayv2<br/>isRelay = true"]
    G -- "否且有服务" --> I["关闭 relayv2<br/>isRelay = false"]
    G -- "无角色变化" --> J["跳过"]
    H --> K["connectToRelays('Watcher')<br/>立即连接新中继"]
    I --> K
    J --> K
```

需要区分的是两种"转化中继节点"路径的语义差异：修改 ConfigMap 后，**本节点之外**的 agent 会通过热更新即时感知新中继；但**被配置为目标中继的那个节点自身**，官方文档指出需要重启其 edgemesh-agent 才能完成中继角色判定（因为 relayv2 服务是否随进程初始化取决于启动时的 relayMap 快照）。实践中建议对新增中继节点执行重启以确保状态一致。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L608-L644), [tunnel.go](pkg/tunnel/tunnel.go#L652-L700), [ha.md](docs/guide/ha.md#L88-L140)

## 关键配置参数

HA 相关配置集中于 `EdgeTunnelConfig`，通过 Helm `--set` 或 ConfigMap 修改：

| 参数 | 类型 | 默认值 | 作用说明 |
| --- | --- | --- | --- |
| `relayNodes[].nodeName` | string | 无 | 中继节点名，必须与 K8s 节点名一致（peer ID 由此派生） |
| `relayNodes[].advertiseAddress` | []string | 无 | 中继对外宣告地址，若为公网 IP 建议优先填写 |
| `mode` | enum | `ServerAndClient` | `ClientOnly` 模式不启动 relayv2（监听端口变为 listenPort+1） |
| `listenPort` | int | `20006` | 中继服务监听端口 |
| `maxCandidates` | int | `15` | AutoRelay 候选池容量上限（同时是 peerSource 通道缓冲） |
| `heartbeatPeriod` | int | `120`（秒） | 中继连接心跳保活周期 |
| `finderPeriod` | int | `60`（秒） | Relay Finder 候选中继发现周期 |
| `transport` | string | `tcp` | 隧道传输协议，可选 `tcp`/`ws`/`quic` |

其中三个周期参数构成了 HA 的"时钟基准"：FinderPeriod 决定候选池的刷新频率，HeartbeatPeriod 决定断连的自愈延迟上限，二者独立运行互不阻塞。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L271-L331), [default.go](pkg/apis/config/v1alpha1/default.go#L49-L79), [module.go](pkg/tunnel/module.go#L277-L291)

## 实践指南：启用、验证与运维

**部署时启用 HA** 只需在 Helm 安装时指定中继列表：

```bash
helm install edgemesh --namespace kubeedge \
--set agent.relayNodes[0].nodeName=k8s-master,agent.relayNodes[0].advertiseAddress="{1.1.1.1}" \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh.tgz
```

**运行时添加中继**则编辑 `edgemesh-agent-cfg` ConfigMap 追加 `relayNodes` 条目，随后以 `kubeadm join`/`keadm join` 加入节点并确认其 edgemesh-agent 正常运行。

运维排查时，可依据日志前缀快速定位 HA 各机制的工作状态：

| 日志关键字 | 所属机制 | 正常表现 |
| --- | --- | --- |
| `Run as a relay node` | 中继资格判定 | 仅中继节点出现 |
| `[Bootstrap] success bootstrapped with` | 启动期注册 | 每个静态中继一条 |
| `[Finder] find a relay` | 候选发现 | 每 FinderPeriod 持续出现 |
| `[Heartbeat] Already has connection between` | 心跳保活 | 连接健康时的例行输出 |
| `[Watcher] Reload config from` / `Enable relayv2 service success` | 热更新 | 修改 ConfigMap 后出现 |
| `Configure libp2p.ForceReachabilityPrivate()` | 可达性策略 | 私网客户端节点出现 |

Sources: [ha.md](docs/guide/ha.md#L44-L86), [tunnel.go](pkg/tunnel/tunnel.go#L571-L606), [tunnel.go](pkg/tunnel/tunnel.go#L652-L700)

## 下一步阅读

HA 特性建立在 EdgeTunnel 的 P2P 隧道基础之上，建议按以下路径继续深入：

- 理解中继与打洞所在的 P2P 层基础，请阅读 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)
- 了解中继连接上的 PSK 加密与身份认证细节，请阅读 [安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)
- 查阅全部配置项的完整清单，请阅读 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)
- 回顾该特性的原始设计提案与演进路线，请阅读 [设计提案：CNI、高可用、安全与可观测性演进方案](20-she-ji-ti-an-cni-gao-ke-yong-an-quan-yu-ke-guan-ce-xing-yan-jin-fang-an)