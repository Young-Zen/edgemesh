在 KubeEdge 边缘集群中，Pod 之间最常见的连通性障碍并不是路由缺失，而是**网络隔离**：云上节点与边缘节点分属不同子网、边缘节点常常位于 NAT 之后且没有公网 IP。EdgeTunnel 模块将 libp2p（IPFS 底层网络栈）完整地嵌入到 edgemesh-agent 中，把"节点发现、NAT 打洞、中继转发、加密隧道"封装成一个可以直接被流量代理、负载均衡与 CNI 复用的 Go 包。本文面向高级开发者，从模块生命周期、节点身份派生、libp2p Host 装配、双通道发现、中继体系、应用层流协议六个维度，完整还原 `pkg/tunnel` 的设计与实现。

Sources: [module.go](pkg/tunnel/module.go#L34-L48)

## 为什么需要 EdgeTunnel：把节点抽象成 libp2p Peer

EdgeTunnel 的核心命题是：**让任意两个 edgemesh-agent 无需集中式协调服务即可建立连接**。它通过三个能力组合来达成这一目标——mDNS 解决同 LAN 免配置发现、Kademlia DHT 解决跨 WAN 发现、circuit relay v2 与 hole punching 解决 NAT 后节点不可直达的问题。整个模块作为 beehive 框架中的一个标准模块（`Name()`/`Group()` 均为 `EdgeTunnel`）运行，由 `tunnel.Register(c)` 注册进 agent 或 gateway 进程。

Sources: [module.go](pkg/tunnel/module.go#L50-L82)

模块构造完成后会赋值给包级全局变量 `Agent *EdgeTunnel`（源码注释标注 TODO convert var to func），这是一个刻意的**服务定位器**设计：负载均衡、SOCKS5 代理、CNI 适配器都直接通过 `tunnel.Agent.GetProxyStream(...)` 等方法消费隧道能力，而不必感知 libp2p 的任何细节。这一耦合面将在后文"应用层流协议"一节展开。

Sources: [module.go](pkg/tunnel/module.go#L31-L32)

## 模块形态与生命周期：ServerAndClient 与 ClientOnly 两种运行模式

`EdgeTunnel` 结构体持有 libp2p Host 的全部运行时状态：`p2pHost`（libp2p host）、`nodePeerMap`（K8s 节点名 → PeerID 映射缓存）、`mdnsPeerChan`/`dhtPeerChan`（两条发现事件通道）、`relayMap`（中继节点表）、`relayService`（relayv2 服务实例）、`holepunchService`、`cfgWatcher`（fsnotify 配置监视器）以及 `stopCh`。字段划分清晰地对应了"发现 → 连接 → 中继 → 维护"四个生命周期阶段。

Sources: [module.go](pkg/tunnel/module.go#L35-L48)

模块启动后，`Run()` 并行拉起五个常驻循环：metrics HTTP 服务、mDNS 发现消费、DHT 发现消费、配置热更新监视器，以及（阻塞主循环的）心跳保活。这意味着 EdgeTunnel 是一个纯异步网络模块，beehive 的 `Start()` 只是触发 `Run()` 后立即返回。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L702-L708)

**模式差异**是理解 EdgeTunnel 部署拓扑的关键。edgemesh-agent 以 `ServerAndClient` 模式注册隧道模块：监听 `listenPort`（默认 20006），注册全部三个流协议处理器，并且当自身出现在 `relayNodes` 中时自动启动 relayv2 中继服务；而 edgemesh-gateway 以 `ClientOnly` 模式注册：监听 `listenPort+1`（默认 20007，避免与同节点 agent 抢端口），不注册任何流处理器，永远不会成为中继。

Sources: [module.go](pkg/tunnel/module.go#L277-L291)

gateway 侧还有一个与确定性 PeerID 相关的细节：由于 PeerID 完全由节点名派生（下节详述），同节点混部 agent 与 gateway 会产生 PeerID 冲突，因此 gateway 在注册前会给节点名追加 `-gateway` 后缀再传入隧道模块。

Sources: [server.go](cmd/edgemesh-gateway/app/server.go#L163-L176)

## 节点身份：NodeName → PeerID 的确定性派生

传统 P2P 网络需要密钥分发或 DHT 中的指针记录来定位对端，EdgeTunnel 用一个更轻的方案取代了这一切：**PeerID 是节点名的纯函数**。`GenerateKeyPairWithString(s)` 以 `md5(nodeName)` 的 8 字节大端整数作为随机种子，驱动 `crypto.GenerateKeyPairWithReader(Ed25519)` 生成确定性的私钥——同名节点在任何机器、任何时刻重启，得到的 PeerID 都完全相同。

Sources: [util.go](pkg/tunnel/util.go#L38-L60)

这个不变量支撑了整个模块的地址簿机制：`PeerIDFromString` 可以随时从目标节点名"凭空"推导出对端 PeerID（用于 `GetProxyStream` 时 nodePeerMap 未命中的兜底路径），`GenerateRelayMap` 则在进程启动阶段就把配置中的 `relayNodes[].nodeName` 全部转换为可拨号的 `peer.AddrInfo`。`nodePeerMap` 只是这条纯函数链之上的**写穿缓存**，发现握手成功后写入，加速后续流建立。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L256-L273)

确定性派生的安全边界由 PSK 私有网络兜底：知道节点名可以算出 PeerID，但没有 PSK 无法完成任何一次握手（详见[安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)）。单测 `TestGenerateKeyPairWithString` 用一组固定的节点名 → PeerID 向量锁死了这一行为契约，包括全角字符和带换行符的边界输入。

Sources: [util_test.go](pkg/tunnel/util_test.go#L13-L55)

## P2P Host 装配：一条 libp2p Option 流水线

`newEdgeTunnel` 的主体是一条严格的 Option 组装流水线，其顺序反映了"身份 → 监听 → 安全 → 传输 → 行为"的依赖关系。完整的装配清单如下：

| Option | 作用 | 关键实现细节 |
| --- | --- | --- |
| `Identity` | 确定性 Ed25519 节点身份 | `md5(nodeName)` 播种 |
| `ListenAddrStrings` | 按 `ListenInterfaces` 收集的 IP 逐一生成 multiaddr | 过滤 docker/cni/tunl 等前缀网卡 |
| `DefaultSecurity` | noise + mux 加密多路复用 | libp2p 默认栈 |
| `Transport` | tcp / ws / quic 三选一 | 由 `transport` 配置决定 |
| `ConnectionManager` | 连接数水位控制 | LowWater=100 / HighWater=400 |
| `NATPortMap` + `EnableNATService` | NAT 端口映射与 NAT 探测服务 | 打洞的前置条件 |
| `Routing` | dual DHT（LAN+WAN） | WAN 侧 bootstrap = 中继节点 |
| `EnableAutoRelayWithPeerSource` | 自动挑选可用中继 | 候选由 relay finder 注入 |
| `EnableHolePunching` | 打洞协议服务 | 与 relay 协同（DCuT/R 机制） |
| `PrivateNetwork(psk)` | 可选，PSK 私有网络 | 整个 swarm 流量二次加密 |
| `ResourceManager` | 流/内存/FD 资源限额 | 可按配置关闭 |

Sources: [module.go](pkg/tunnel/module.go#L94-L192)

监听地址的生成分两步。第一步 `GetIPsFromInterfaces` 解析 `listenInterfaces`（`*` 或空表示全部网卡），并按内置黑名单前缀（docker、edgemesh、tunl、flannel、cni、br、kube-ipvs）加上用户 `extraFilteredInterfaces` 过滤掉无监听意义的虚拟接口，只保留 IPv4 地址；第二步按传输协议生成 multiaddr 字符串——tcp 为 `/ip4/<ip>/tcp/<port>`、ws 为 `/ip4/<ip>/tcp/<port>/ws`、quic 为 `/ip4/<ip>/udp/<port>/quic`。

Sources: [util.go](pkg/tunnel/util.go#L271-L320)

传输协议通过 `GenerateTransportOption` 映射到对应的 libp2p transport 构造器，`GenerateMultiAddrString` 与之镜像配套，保证"监听地址"与"advertiseAddress 生成的中继地址"使用同一套 multiaddr 语法。这意味着把隧道切换到 quic 只需要改一个配置值，所有中继地址推导逻辑零改动。

Sources: [util.go](pkg/tunnel/util.go#L114-L142)

可达性判定有一段专门为云厂商场景（如 ACK + NLB 前置中继）编写的逻辑：若本节点不是中继、且中继表中没有任何公网地址（`RelayMap.ContainsPublicIP()`），或本机所有监听 IP 都是私网地址（`ShouldForceReachabilityPrivate`），则注入 `libp2p.ForceReachabilityPrivate()`，强制 libp2p 认为自己不可公网直达——否则 AutoNAT 会误判可达性，导致本应走中继的连接被错误地标记为直连可用。

Sources: [module.go](pkg/tunnel/module.go#L120-L138)

## 双通道节点发现：mDNS 与 Kademlia DHT

发现层是两个独立事件源的汇聚。mDNS 侧通过 libp2p 内置的 `mdns.NewMdnsService` 在本地链路层组播，以 `rendezvous`（默认 `EDGEMESH_PLAYGOUND`）作为服务标识，`discoveryNotifee` 实现将发现的 Peer 写入无缓冲 channel；DHT 侧则用 `RoutingDiscovery` 在 dual DHT 上以同一个 rendezvous 键 `Advertise` 自身并 `FindPeers` 订阅其他节点。两个 channel 分别由 `runMdnsDiscovery` 和 `runDhtDiscovery` 消费，汇入同一个 `discovery()` 处理函数。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L77-L112)

| 维度 | mDNS 发现 | DHT 发现 |
| --- | --- | --- |
| 作用范围 | 同一二层 LAN | 跨子网 / 跨 WAN |
| 是否需要中继节点 | 否 | 依赖 relayMap 提供 bootstrap |
| 配置成本 | 零配置，自动启用 | 需配置 relayNodes[].advertiseAddress |
| 网络自治价值 | 云边断连后 LAN 内仍可互通 | 提供全网拓扑视图与最近中继候选 |

DHT 发现路径中有一个值得注意的性能优化：当发现的是**非中继**节点时，会主动为本端构造去往该节点的 circuit 地址（`AddCircuitAddrsToPeer`）并写入 Peerstore（`PermanentAddrTTL`）。源码注释引用了 libp2p circuit-v2 规范——这是为了绕过 RESERVATION 握手的延迟，让后续的流建立可以直接复用预注入的中继路径。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L127-L148)

`discovery()` 的后半段是一次自定义的应用层握手：建立连接后以 `WithUseTransient(ctx, "relay")` 打开 `DiscoveryProtocol` 流（显式声明允许走瞬态中继连接），用 protoio 分帧读写 `Discovery` 消息完成 `CONNECT → SUCCESS` 的两步握手，交换双方 nodeName 并互写 `nodePeerMap`。对端的 `discoveryStreamHandler` 镜像处理同一协议，于是**一次发现动作让两端同时完成地址簿更新**。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L150-L199)

```mermaid
sequenceDiagram
    participant Src as 源节点
    participant Dst as 目标节点
    Note over Src,Dst: 阶段一：发现握手（/libp2p/tunnel-discovery/1.0.0）
    Src->>Dst: CONNECT{protocol: MDNS/DHT, node_name}
    Dst-->>Src: SUCCESS{node_name}
    Src->>Src: nodePeerMap[Dst.name] = Dst.peerID
    Dst->>Dst: nodePeerMap[Src.name] = Src.peerID
    Note over Src,Dst: 阶段二：代理握手（/libp2p/tunnel-proxy/1.0.0）
    Src->>Dst: CONNECT{protocol, node_name, ip, port}
    Dst->>Dst: tryDialEndpoint(ip:port)
    Dst-->>Src: SUCCESS / FAILED
    Src->>Dst: 应用数据双向拷贝（StreamConn）
```

## 中继体系：RelayMap、Bootstrap 与动态中继挑选

中继拓扑由配置驱动。`GenerateRelayMap` 把每个 `relayNodes[]` 条目转换为 `peer.AddrInfo`（PeerID 由节点名派生，地址由 `advertiseAddress` 经 `GenerateMultiAddrString` 生成），这张 `RelayMap` 同时承担三种角色：bootstrap 种子表、circuit 地址生成原料、以及本节点是否是中继的身份判定依据。

Sources: [util.go](pkg/tunnel/util.go#L156-L181)

命中中继身份的节点（`isRelay && ServerClientMode`）会做两件事：通过 `AddrsFactory` 把 `advertiseAddress` 追加到自身的 advertise 地址集中（让 DHT 中的其他节点能拿到公网地址），并启动 `relayv2.New(h, relayv2.WithLimit(nil))`——`WithLimit(nil)` 表示中继转发不受资源管理器限制，这是中继节点吞吐优先的取舍。

Sources: [module.go](pkg/tunnel/module.go#L195-L203)

`BootstrapConnect` 以 10 秒间隔轮询、总超时 1 分钟的方式并发连接所有中继节点，失败的中继被记入 badRelays 并在超时后统一告警。关键的容错语义在于：bootstrap 失败**不会**让模块启动失败——源码注释明确说明这是为了让无法访问外部网络的边缘区域仍然可以工作（此时 mDNS 本地自治兜底）。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L421-L463)

**relay finder** 是中继体系中最有设计感的一环。它周期性（`finderPeriod`，默认 60s）执行两段注入：先把 relayMap 中的所有中继推入 `peerSource` channel（保证同 LAN 节点也能向中继发起 RESERVATION），再通过 `ddht.WAN.GetClosestPeers` 拉取 DHT 距离最近的节点作为"候选中继"推入同一 channel。`peerSource` 正是 `EnableAutoRelayWithPeerSource` 注册的候选供给函数——autorelay 从中筛选并建立 RESERVATION，实现"就近中继"。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L495-L539)

候选池消费之外，finder 还会把从 DHT 学到的中继新地址回写 `relayMap`（`refreshRelayMap`，过滤私网与 p2p-circuit 地址后合并），这一"学到的中继地址沉淀回静态表"的动作是[高可用特性：动态中继连接与中继节点自动切换](13-gao-ke-yong-te-xing-dong-tai-zhong-ji-lian-jie-yu-zhong-ji-jie-dian-zi-dong-qie-huan)中中继故障自动切换的数据基础。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L541-L556)

autorelay 参数有一个防呆归一化层 `normalizeAutoRelayConfig`：`minCandidates` 强制至少为 1（否则 `numCandidates < minCandidates` 恒为假，`peerSource` 永远不会被调用，对应 issue #583 的根因）、`maxCandidates` 至少抬升到 `len(relayMap)`、单中继场景下显式 `WithNumRelays(1)`（libp2p 默认 desiredRelays=2 会让只有一个中继的集群永远等待第二个）。这些边界由 `module_test.go` 的表驱动用例逐条锁定。

Sources: [module.go](pkg/tunnel/module.go#L293-L320)

维护层由两个循环构成：心跳循环每 `heartbeatPeriod`（默认 120s）遍历 relayMap，对没有现成连接的中继做最多 3 次重连（间隔 2s），防止 NAT 映射老化导致中继链路静默失效；配置监视器基于 fsnotify 监听 ConfigMap 挂载文件，处理 K8s symlink 更新导致的 `Remove` 事件（重建 watcher 后重载），并在 `Write` 事件中执行 `doReload`——重建 relayMap、按需启停 relayv2 服务、触发一次中继重连。**这意味着运行时修改 ConfigMap 中的 `relayNodes` 即可在线增删中继节点，无需重启 agent。**

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L558-L700)

## NAT 穿透：打洞与瞬态流标记

EdgeTunnel 的打洞能力由三层配置协同提供：`NATPortMap()` 声明本节点可做端口映射、`EnableNATService()` 让节点可作为 NAT 探测服务响应他人、`EnableHolePunching()` 挂载 `holepunch.NewService(h, ids)`（依赖 identify 服务交换地址观测结果）。配合 autorelay 建立的瞬态中继连接，libp2p 会在中继链路上执行 hole-punch 协议，成功后流量透明切换到直连路径。

Sources: [module.go](pkg/tunnel/module.go#L159-L213)

应用层需要配合的是流建立时的 `network.WithUseTransient(hostCtx, "relay")` 标记：它允许流在"瞬态"（经中继、尚待升级直连）连接上打开。Discovery、Proxy、CNI 三个协议的 `NewStream` 调用全部带此标记——否则打洞升级完成前的连接会被 libp2p 拒绝建流。打洞失败时这些流将稳定地运行在中继转发上，调用方无感知。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L279-L283)

```mermaid
flowchart LR
    A["节点 A 需要连接 B"] --> R{"直连可达?"}
    R -->|是| D["TCP/QUIC 直连"]
    R -->|否| AR["autorelay 挑选中继<br/>peerSource 候选池"]
    AR --> C["经中继建立瞬态连接<br/>WithUseTransient 建流"]
    C --> HP{"hole punch 成功?"}
    HP -->|是| D
    HP -->|否| S["持续中继转发"]
    D --> S2["应用数据传输"]
    S --> S2
```

## 应用层流协议：Discovery / Proxy / CNI 三条多路复用流

EdgeTunnel 在 libp2p 流多路复用之上定义了三个自有协议（协议 ID 由 `defaults` 包集中管理），所有消息均为 proto2 定义、以 delimited framing 读写、单条消息上限 `MaxReadSize = 4096` 字节：

| 协议 ID | 消息 | 职责 |
| --- | --- | --- |
| `/libp2p/tunnel-discovery/1.0.0` | `Discovery{type, protocol, node_name}` | 节点名 ↔ PeerID 交换 |
| `/libp2p/tunnel-proxy/1.0.0` | `Proxy{type, protocol, node_name, ip, port}` | L4 代理拨号协商 |
| `/libp2p/tunnel-cni/1.0.0` | 复用 `Proxy` 消息 | L3 TUN 设备数据通道 |

Sources: [default.go](pkg/apis/config/defaults/default.go#L57-L63)

`Proxy` 协议的调用方入口是 `GetProxyStream(opts)`：解析目标 PeerID（nodePeerMap 命中或 `PeerIDFromString` 兜底）→ `AddCircuitAddrsToPeer` 预注入中继路径 → 以 `ProxyProtocol` 建流 → 发送 `CONNECT`（携带目标协议、节点名、IP、端口）→ 等待 `SUCCESS/FAILED` → 成功后将 libp2p stream 包装为 `StreamConn` 返回。`StreamConn` 是 `network.Stream` 的薄适配层，实现 Go 标准库 `net.Conn` 接口（用流协议 ID 与本地/远端 multiaddr 构造 `StreamAddr`），这正是上层代理代码可以零改动复用隧道的关键。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L243-L326)

服务端入口 `proxyStreamHandler` 收到 `CONNECT` 后调用 `tryDialEndpoint` 在**目标节点本地**向真实工作负载拨号——TCP/UDP 各有 3 次重试、每次间隔 500µs；拨号成功则回 `SUCCESS` 并启动 `ProxyConn`/`ProxyConnUDP` 双向拷贝，失败回 `FAILED` 让发起方重试其他 endpoint。这个设计的语义是：隧道只负责"跨子网这一跳"，最后一跳到 Pod 的拨号留在目标节点侧，天然规避了跨子网不可路由的 IP。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L328-L419)

三个消费者构成了隧道能力的完整出口，其决策逻辑如下图。负载均衡的 `dialEndpoint` 按 endpoint 字符串中的 nodeName 分流——`EmptyNodeName` 或本机节点名走普通 `net.Dial`，跨子网节点走 `GetProxyStream`；SOCKS5 代理（SSH 隧道的底层）把"节点名 + 目标节点 IP"翻译成 ProxyOptions；EdgeCNI 的 MeshAdapter 从 TUN 设备收到跨子网 IP 包后，用 `GetCNIAdapterStream` 把 IP 帧写入对端节点的 `edge_tun0` 设备。

```mermaid
flowchart TD
    EP["endpoint: nodeName:podName:ip:port"] --> J{"targetNode 判定"}
    J -->|"EmptyNodeName / 本机"| L["net.Dial 直连本子网"]
    J -->|"其他节点（跨子网）"| G["tunnel.Agent.GetProxyStream"]
    G --> K{"nodePeerMap 命中?"}
    K -->|是| P["Peerstore 地址 + circuit 地址"]
    K -->|否| D["PeerIDFromString 确定性派生"]
    P --> S["NewStream(WithUseTransient)"]
    D --> S
    S --> H["Proxy 握手 CONNECT→SUCCESS"]
    H --> X["StreamConn（net.Conn）返回调用方"]
```

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L938-L968)

Sources: [adapter.go](pkg/cni/adapter.go#L200-L226)

这三条路径分别通向[流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)、[边缘 CNI：TUN 设备封装与跨子网 Pod 通信](11-bian-yuan-cni-tun-she-bei-feng-zhuang-yu-kua-zi-wang-pod-tong-xin)与[SSH 代理隧道：跨节点远程登录原理与配置](15-ssh-dai-li-sui-dao-kua-jie-dian-yuan-cheng-deng-lu-yuan-li-yu-pei-zhi)——理解了 `GetProxyStream` 的握手语义，这三个上游模块的跨子网行为都可以归结为同一条隧道原语。

Sources: [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L250-L272)

## 资源限制与可观测性

libp2p 的 resource manager 在 EdgeTunnel 中承担"单节点承载面"的守门人角色。`CreateLimitOpt` 依据 `TunnelLimitConfig` 二选一：启用时为 `ProxyProtocol` 设置协议级流上限并将默认协议 peer 上限调低为配置值（`AutoScale` 按节点内存缩放）；禁用时全部置为 `math.MaxInt` 并使用零增量。默认配额为全局入/出 10240 流、单 Peer 入/出 1024 流。

Sources: [limit.go](pkg/tunnel/limit.go#L13-L71)

可观测性通过 `MetricConfig` 开关控制：启用后模块会注册 opencensus 的 Prometheus exporter（覆盖 libp2p 资源管理器的统计指标）并在 `metricConfig.port`（默认 9999）上暴露 `/metrics`。注意 metrics server 与资源管理器的 trace reporter 是同一开关的两面——前者提供 HTTP 端点，后者把统计写入 Prometheus 默认注册表。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L710-L728)

## 配置全景：EdgeTunnelConfig 与默认值

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `enable` | false | 模块总开关 |
| `mode` | ServerAndClient（代码强制） | 用户不可手工配置，agent 固定 ServerAndClient、gateway 固定 ClientOnly |
| `nodeName` | 环境变量 NODE_NAME 注入 | 决定 PeerID 派生 |
| `listenPort` | 20006 | ClientOnly 模式实际监听 +1 |
| `transport` | tcp | 可选 ws / quic |
| `rendezvous` | EDGEMESH_PLAYGOUND | mDNS 与 DHT 共用的发现命名空间 |
| `relayNodes[]` | 空 | 中继节点名 + advertiseAddress 列表 |
| `maxCandidates` | 15 | autorelay 候选池容量（会被 normalize 修正） |
| `heartbeatPeriod` | 120s | 中继连接保活周期 |
| `finderPeriod` | 60s | relay finder 执行周期 |
| `psk.enable / psk.path` | true / /etc/edgemesh/psk | 私有网络 PSK |
| `tunnelLimitConfig` | 10240/10240/1024/1024 | 流量配额四元组 |
| `listenInterfaces / extraFilteredInterfaces` | * / 空 | 监听网卡及扩展过滤 |
| `metricConfig.enable / port` | false / 9999 | Prometheus 指标 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L271-L358)

Sources: [default.go](pkg/apis/config/v1alpha1/default.go#L49-L79)

中继节点与 PSK 的 Helm 配置样例与运行时变更流程，官方文档均有专门章节：中继增删可通过编辑 `edgemesh-agent-cfg` ConfigMap 完成（配合上文 fsnotify 热加载），PSK 则经由独立的 `edgemesh-agent-psk` ConfigMap 挂载到 `/etc/edgemesh/psk`。

Sources: [ha.md](docs/guide/ha.md#L66-L91)

Sources: [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L216-L227)

## 小结：一条隧道，三种出口

EdgeTunnel 的架构可以浓缩为一个不变量与一组协议：**节点名即身份**（确定性 PeerID 消除了地址簿服务的存在必要），**发现即握手**（mDNS/DHT 事件在首条流上完成双向地址簿登记），**中继即候选池**（relayMap + DHT 最近节点共同供养 autorelay），**流即 net.Conn**（StreamConn 让任何标准库网络代码透明使用隧道）。对外则收敛为三个消费者——负载均衡的服务流量、CNI 的跨子网 IP 包、SOCKS5 的节点 SSH——这也是本文与后续几页的最佳阅读路径。

- 理解隧道能力如何被服务流量消费：[流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy) 与 [负载均衡：基于 Istio DestinationRule 的策略体系](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)
- 理解中继的故障切换设计：[高可用特性：动态中继连接与中继节点自动切换](13-gao-ke-yong-te-xing-dong-tai-zhong-ji-lian-jie-yu-zhong-ji-jie-dian-zi-dong-qie-huan)
- 理解 PSK 如何加固确定性身份：[安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)
- 查阅所有可调参数：[配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)