本页解析 `docs/proposal/` 目录下的四份核心设计提案——CNI、高可用（HA）、安全与可观测性，并逐一对照它们在当前代码库中的落地形态。对高级开发者而言，这些提案是理解 EdgeMesh "为什么长成现在这个样子"的第一手材料：每一份提案都回答了一个架构级问题，而提案与实现之间的**差异本身**（例如安全方案从 CA 双向认证改型为 PSK）往往比提案文本更有信息量。目录中的第五份提案 `edgemesh-ssh-proposal.md` 属于 SSH 隧道专题，请参阅 [SSH 代理隧道：跨节点远程登录原理与配置](15-ssh-dai-li-sui-dao-kua-jie-dian-yuan-cheng-deng-lu-yuan-li-yu-pei-zhi)。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L1-L7), [observability-support-proposal.md](docs/proposal/observability-support-proposal.md#L1-L10)

## 提案全景：四条演进主线

四份提案分别对应 EdgeMesh 的四个架构维度：网络层级（CNI 从 L4 下沉到 L3）、部署拓扑（中继从中心化走向去中心化）、信任模型（从无认证到加密组网）与运维能力（从零观测到指标体系）。它们的共同方法论是"问题场景 → 协议选型 → 结构设计 → 时间规划"，并且全部建立在 LibP2P 与 KubeEdge 云边协同这两块既有地基之上。下表给出提案与落地的总览映射：

| 提案文档 | 核心问题 | 关键技术 | 落地模块 | 落地状态 |
| --- | --- | --- | --- | --- |
| edgemesh-cni-proposal-cn.md | 主流 CNI 不支持跨子网转发；EdgeMesh 缺少 PodIP 层级转发 | 网桥/veth、IPAM、eBPF（设想）、隧道分流 | `cmd/edgemesh-cni`、`pkg/cni` | 已落地（TUN 方案，与提案的网桥设想有差异） |
| edgemesh-ha-design-proposal.md | edgemesh-server 单点故障、中继延迟、私网不可达 | LibP2P mDNS/DHT、AutoRelay、心跳 | `pkg/tunnel` | 已落地（结构体与提案草案高度一致） |
| edgemesh-security-proposal.md | server/agent 间通信无认证无加密 | CloudCore CA + CSR + mTLS（设想） | `pkg/tunnel`（PSK） | 改型落地（CA 方案改为 PSK 私有网络） |
| observability-support-proposal.md | 运维无法感知服务状态 | OpenTelemetry push + Prometheus pull（设想） | `runMetricsServer` | 部分落地（Prometheus pull 模式） |

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L506-L566), [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L187-L247), [edgemesh-security-proposal.md](docs/proposal/edgemesh-security-proposal.md#L61-L66), [observability-support-proposal.md](docs/proposal/observability-support-proposal.md#L49-L52)

下图描绘了"提案 → 落地模块"的映射关系，其中两条带标注的箭头提示了方案改型点，是后文各节的分析重点：

```mermaid
flowchart LR
    subgraph proposals["设计提案 docs/proposal"]
        P1["CNI 提案"]
        P2["HA 设计提案"]
        P3["安全提案"]
        P4["可观测性提案"]
    end
    subgraph impl["落地代码 pkg / cmd"]
        M1["cmd/edgemesh-cni + pkg/cni"]
        M2["pkg/tunnel 发现与中继"]
        M3["PSK 私有网络"]
        M4["runMetricsServer"]
    end
    P1 --> M1
    P2 --> M2
    P3 -->|"方案改型：CA→PSK"| M3
    P4 -->|"采集改型：push→pull"| M4
```

Sources: [module.go](pkg/tunnel/module.go#L146-L156), [tunnel.go](pkg/tunnel/tunnel.go#L710-L728)

## CNI 提案：把服务代理下沉到容器网络层

### 问题定义：两个"为什么不通"

CNI 提案（OSPP 项目）从两个可复现的实验现象切入。第一个现象：云上局域网通过 ClusterIP 访问边缘服务不通，而边缘局域网访问同一路径却可以通——根因是**主流 CNI 插件不具备跨子网流量转发能力**，它只提供依赖三层可达的地址分配与网络资源管理，底层网段不互通时 CNI 的 L3 服务便无能为力。第二个现象：ClusterIP 访问可以通（因为 EdgeMesh 已在 L4 拦截 Service 流量走 P2P 隧道），但直接用 PodIP 访问超时——因为 **EdgeMesh 只在 iptables 中注入了针对 Service ClusterIP 的 DNAT 规则**，PodIP 流量不会被劫持进 EdgeMesh，而其目标节点内网 IP 对跨子网底层网络不可达。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L119-L129), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L141-L151)

提案随后给出 EdgeMesh 的现状约束：它的网络路由工作一直位于 L4/L3，依赖节点上已有的 CNI（或 Docker0 网桥）提供容器地址；而边缘场景中不同子网先后部署、混合部署 CNI 还会产生网段冲突。提案的结论是 EdgeMesh 需要**独立完整的 CNI 基础能力**，而不是作为其他 CNI 之间的中间件。同时提案明确指出：为每一个 PodIP 注入 iptables 规则会导致规则规模爆炸、降低转发效率，因此 PodIP 转发需要更聪明的拦截方式（提案中提及 eBPF 方向）。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L157-L179), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L208-L222)

### 目标能力与设计要点

提案将工程目标收敛为两条：一是**集群规模的 IP 地址划分与管理**——通过接入 EdgeCore（标准 Kubernetes 规范）对 Pods 与网段资源做 List/Watch，保证集群内 Pod IP 唯一，具体由 IPAM 插件在 CNI 调用链中优先驱动，从集群数据库读取本节点可分配网段并回写同步；二是**Pod IP 层级的流量互通转发**——同子网流量走标准 CNI 二层连通，跨子网流量被识别并转发到 P2P 隧道。总体定位是"独立完整的 CNI 插件功能，同时兼容参考 Cilium、flannel、calico、kilo 等典型实现"。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L187-L206), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L225-L234), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L474-L505)

设计细节分三层展开。第一层是**基础 CNI 功能**：创建统一网桥纳管一个容器网段并充当网关，CRI 调用时为每个容器（NetNS）创建 veth 对并分配唯一 IP，为出网桥流量提供地址封装并写入节点路由；提案作者还以独立实验仓库（knetwork）验证了手写 `CmdAdd` 的最小 CNI 可行性。第二层是**IPAM 协调**：通过 List/Watch 边缘 EdgeCore ApiServer 获取集群网段，由本地 IPAM 计算合法网段并回写集群，维护一个边缘网络资源对象供全集群统一。第三层是**隧道分流**：核心思路是让 iptables 把"固定跨子网网段"的流量（插在既有路由/转发规则之后）转发到 EdgeMesh，从而复用其 P2P 通信服务，而同子网流量保持原生路径。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L241-L273), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L311-L322), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L325-L336), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L340-L353)

### PoC 验证：一条 DNAT 规则打通 PodIP

提案的价值在于它不是纸面推演——作者先手工验证了"PodIP 流量劫持进 EdgeMesh"的最小闭环：在云节点上插入一条针对边缘 PodIP 的 NAT 规则，把访问 `10.244.11.3:9376` 的流量 DNAT 到 EdgeMesh 的接入地址 `169.254.96.16:40505`，之后云上容器即可通过 PodIP 访问边缘服务（超时变为正常响应）。这条实验规则就是当前落地实现中 TUN + 路由方案的思想雏形：

```shell
sudo iptables -t nat -A PREROUTING -p tcp -d 10.244.11.3 --dport 9376 -j DNAT --to-destination 169.254.96.16:40505
```

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L419-L468)

### 落地对照：从网桥设想到 TUN 数据面

当前代码与提案存在一个关键结构差异：**`edgemesh-cni` 二进制本身只是标准 CNI 骨架**，入口通过 `skel.PluginMain` 注册 Add/Del 回调，`Add` 的实际网络资源创建委托给配置文件指定的 delegate 插件（如 bridge/ptp）；提案中设想的"EdgeMesh 自研网桥与 IPAM"并没有在二进制内实现。真正的跨子网 L3 数据面位于 agent 内：`pkg/cni` 以 beehive 模块形式注册 `EdgeCni`，由 `MeshAdapter` 承担提案第三层"隧道分流"的职责。

Sources: [main.go](cmd/edgemesh-cni/main.go#L14-L16), [command_add.go](cmd/edgemesh-cni/cmd/command_add.go#L28-L43), [module.go](pkg/cni/module.go#L54-L82)

`MeshAdapter` 的实现路径与提案的网桥方案不同，采用的是 **TUN 设备方案**：启动时从配置（`MeshCIDRConfig` 的 CloudCIDR/EdgeCIDR）与 APIServer 获取云、边网段及本节点 PodCIDR，创建 `defaults.TunDeviceName` 指定的 TUN 设备；随后 `WatchRoute` 把所有非本子网的远端 CIDR 路由指向 TUN 设备，并插入一条 `nat POSTROUTING -s <本机PodCIDR> -j ACCEPT` 规则，防止其他 CNI 对跨子网流量做 SNAT（这正是提案中"地址封装后不可达"问题的反制措施）。

Sources: [adapter.go](pkg/cni/adapter.go#L47-L84), [adapter.go](pkg/cni/adapter.go#L149-L174)

数据面流程为：目标 PodIP 的数据包经路由进入 TUN 设备，`HandleReceiveFromTun` 循环从接收管道读取原始帧，解析 IP 帧后用 `status.podIP=<目标IP>` 的字段选择器向 kube-apiserver 反查目标 Pod 所在节点名，再以 `tunnel.Agent.GetCNIAdapterStream` 建立专用协议流（`CNIProtocol`）。对端节点的 `CNIAdapterStreamHandler` 收到握手后调用 `cni.DialTun` 把流量注入本端 TUN 设备，最终送达目标 Pod。这构成了完整的 L3 跨子网代理闭环：

Sources: [adapter.go](pkg/cni/adapter.go#L176-L242), [tunnel.go](pkg/tunnel/tunnel.go#L730-L861)

阅读下图前请注意两个前提：图中"TUN 设备"是内核提供的三层虚拟网络设备，EdgeMesh 借助它把"目标为远端网段的 IP 包"从内核态交到用户态进程；图中两条流经路径分别是源侧的"帧解析 + 反查节点"与目标侧的"注入 TUN"：

```mermaid
flowchart TB
    subgraph Src["源节点（跨子网方向）"]
        Pod["应用 Pod（目标为远端 PodIP）"] -->|"远端 CIDR 路由"| TUN["TUN 设备"]
        TUN -->|"IP 帧"| MA["MeshAdapter.HandleReceiveFromTun"]
        MA -->|"podIP→NodeName 反查"| API["kube-apiserver"]
        MA -->|"CNIProtocol 流握手"| ET["EdgeTunnel.GetCNIAdapterStream"]
    end
    subgraph Dst["目标节点"]
        H["CNIAdapterStreamHandler"] -->|"cni.DialTun"| TUN2["对端 TUN 设备"]
        TUN2 --> Pod2["目标 Pod"]
    end
    ET -. "P2P 直连或中继转发" .-> H
```

Sources: [adapter.go](pkg/cni/adapter.go#L128-L146), [util.go](pkg/tunnel/util.go#L70-L81)

与提案文本对照，落地版本的取舍可归纳为下表：

| 维度 | 提案设想 | 当前实现 |
| --- | --- | --- |
| 网络资源创建 | 自研网桥 + veth + 自研 IPAM | `edgemesh-cni` 委托 delegate 插件创建 |
| 跨子网拦截 | iptables DNAT（PoC）/ eBPF（设想） | TUN 设备 + 远端 CIDR 路由 |
| 防 SNAT | 地址封装（未展开） | `nat POSTROUTING ACCEPT` 规则 |
| 目标定位 | PodIP→节点 | `status.podIP` 字段选择器反查 apiserver |
| 复用隧道 | 插入规则转发到 EdgeMesh | `CNIProtocol` 专用流 + 对端 DialTun |

Sources: [command_add.go](cmd/edgemesh-cni/cmd/command_add.go#L33-L43), [adapter.go](pkg/cni/adapter.go#L165-L174)

CNI 功能的部署形态与配置细节，请进一步阅读 [边缘 CNI：TUN 设备封装与跨子网 Pod 通信](11-bian-yuan-cni-tun-she-bei-feng-zhuang-yu-kua-zi-wang-pod-tong-xin)。

## 高可用提案：从中心化中继到去中心化 P2P

### 动机：三个失效场景

HA 提案开篇即指出旧架构的结构性风险：`edgemesh-server` 与 `edgemesh-agent` 分离、中继集中管理，server 承担"交换 peer 信息协助打洞"与"打洞失败后充当中继"两项职责，但不支持多点部署。提案归纳了三个场景：Case 1，中继连接数或流量过大导致 **server 单点故障**；Case 2，server 物理位置过远导致转发延迟显著增加（理想集群应"由大到小覆盖，距离是核心因素"）；Case 3，私有网络中的 agent 无法连接外网 server，导致整个集群服务不可用。三个场景共同指向一个结论：**把 Server 的能力下沉进边缘节点**，让节点具备感知周边拓扑并互相中继的能力。

Sources: [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L5-L38)

### 设计：Server/Agent 合一与两大动作

提案给出的方案由两个动作构成。动作一：把 LibP2P 的 autorelay/autonat 能力移植进 agent，使任意边缘节点在需要时充当其他节点的中继，或协助打洞直传数据——典型链路是节点 A 失去与中继 R1 的直连后，通过 AutoRelay 机制找到合选中继 R2，R2 启动 Tunnel Server 进程帮助 A 与 B 重建链路且对用户完全透明。动作二：实现 mDNS 发现，让节点加入集群时先知晓同局域网内的其他节点，这是打洞与中继的前置步骤。提案还明确了 Tunnel 架构的五个组成部分：新 EdgeTunnel 结构、Bootstrap 连接准备、mDNS 发现、DHT 发现（在整集群范围内寻找最近中继）与中继心跳。

Sources: [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L40-L63), [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L70-L105)

提案中的 PeerInfo 一致性设计值得注意：以 NodeName 作为加密密钥种子，使每个节点生成的 Identify 信息在逻辑上统一——这正是今天 `GenerateKeyPairWithString` 的思想源头，节点名经 MD5 派生随机种子再生成 Ed25519 密钥对，Peer ID 由此与 Kubernetes 节点名确定性绑定。

Sources: [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L92-L105), [util.go](pkg/tunnel/util.go#L38-L60)

### 落地对照：结构草案的逐字段兑现

当前 `pkg/tunnel/module.go` 中的 `EdgeTunnel` 结构体与提案 L108-L128 的草案几乎逐字段一致，只是追加了优雅退出与配置热加载两个工程化字段；配置类型 `EdgeTunnelConfig` 也完整兑现了提案 L144-L171 的草案，并扩展出资源限制、监听网卡过滤与指标配置等运维维度。下表做逐项对照：

| 字段 | 提案草案 | 当前实现 | 说明 |
| --- | --- | --- | --- |
| p2pHost / hostCtx | ✅ | ✅ `pkg/tunnel/module.go` L37-L38 | LibP2P host 及其生命周期上下文 |
| nodePeerMap | ✅ | ✅ | Kubernetes 节点名 → peer.ID 映射 |
| mdnsPeerChan / dhtPeerChan | ✅ | ✅ | 局域网发现与 DHT 路由发现的通道 |
| isRelay / relayMap / relayService | ✅ | ✅ | 中继角色、中继表与 relayv2 服务 |
| holepunchService | —（Case 讨论中） | ✅ | 显式 holepunch 服务实例 |
| stopCh / cfgWatcher | — | ✅ | 退出信号与 fsnotify 配置监听 |
| Mode/NodeName/ListenPort/Transport/Rendezvous | ✅ | ✅ `v1alpha1.EdgeTunnelConfig` | 逐字兑现 |
| RelayNodes/MaxCandidates/HeartbeatPeriod/FinderPeriod | ✅ | ✅ | 心跳默认 120s，Finder 默认 60s |
| PSK | ✅（字段预留） | ✅ | 提案中预留，落地接入了 pnet 私有网络 |
| TunnelLimitConfig/ListenInterfaces/MetricConfig 等 | — | ✅ | 后期运维化扩展 |

Sources: [module.go](pkg/tunnel/module.go#L34-L48), [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L108-L179), [types.go](pkg/apis/config/v1alpha1/types.go#L271-L324)

运行时行为同样按提案推进。`Run()` 并发启动五个循环：指标服务、mDNS 发现、DHT 发现、配置监听与中继心跳。发现逻辑统一收敛在 `discovery` 函数：mDNS/DHT 发现的 peer 经 LibP2P `Connect` 建链后走 Discovery 协议握手，成功后写入 `nodePeerMap`；DHT 发现的非中继节点还会被预注入 circuit 中继地址，以规避 circuit-v2 RESERVATION 的建链延迟。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L702-L708), [tunnel.go](pkg/tunnel/tunnel.go#L77-L106), [tunnel.go](pkg/tunnel/tunnel.go#L123-L199)

**中继查找器（Relay Finder）**与**心跳**是提案"Relay-HeartBeat Function"的落地双引擎。`runRelayFinder` 每 FinderPeriod 周期执行：先把 relayMap 中已知中继喂给 AutoRelay 的 peerSource（保证同局域网节点可向中继发送 RESERVE），再通过 WAN DHT 获取与本节点 XOR 距离最近的 peers，将其作为候选中继注入 peerSource 并经 `refreshRelayMap` 回写中继表（过滤私网地址与 circuit 地址）；`runHeartbeat` 则每 HeartbeatPeriod 对中继表全量检活，未建连的中继按 3 次重试、2 秒间隔补链。配置监听器 `runConfigWatcher` 补齐了动态性：ConfigMap 更新触发热加载，重新生成 relayMap 并即时开/关 relayv2 中继服务。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L495-L556), [tunnel.go](pkg/tunnel/tunnel.go#L558-L606), [tunnel.go](pkg/tunnel/tunnel.go#L608-L700)

工程化过程中还沉淀了对提案原始设计的修正：`normalizeAutoRelayConfig` 修复了 issue #583——`WithMinCandidates(0)` 会导致 peerSource 永不触发，因此 minCandidates 被强制至少为 1、maxCandidates 不小于中继数量，单中继部署时显式设定 `numRelays=1` 以避免默认值 2 导致的无限等待。这是提案→实现演进中"社区反馈驱动设计修正"的典型样本。

Sources: [module.go](pkg/tunnel/module.go#L293-L333)

下图对比了提案前后的连接建立路径，可作为阅读 [高可用特性：动态中继连接与中继节点自动切换](13-gao-ke-yong-te-xing-dong-tai-zhong-ji-lian-jie-yu-zhong-ji-jie-dian-zi-dong-qie-huan) 的概念底图：

```mermaid
flowchart TB
    subgraph Before["提案前：中心化中继"]
        A1["edgemesh-agent"] --> S["edgemesh-server（单点）"]
        A2["edgemesh-agent"] --> S
    end
    After["提案后：Server 能力下沉，任意节点可成为中继"] 
    Before ==>|"mDNS/DHT 发现 + AutoRelay + 心跳检活"| After
    After --> N1["agent/relay（ServerClientMode）"]
    After --> N2["agent（自动选择最近中继）"]
    N1 <-.->|"relayv2 中继 / holepunch 直连"| N2
```

Sources: [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L46-L63), [module.go](pkg/tunnel/module.go#L195-L213)

P2P 隧道的完整机制（打洞细节、传输协议选型）已在 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian) 展开，本页不再重复。

## 安全提案：从 CA 双向认证设想到 PSK 私有网络

### 提案设计：基于 KubeEdge 安全框架的证书体系

安全提案的动机极为直接：彼时 edgemesh-server 与 agent、agent 与 agent 之间的连接**没有认证、没有加密**，任何接入网络的节点都可以伪装成员并窃听隧道流量。提案目标是基于 KubeEdge 安全框架实现 EdgeMesh 服务间双向认证、安全传输，且安全选项可配置。其六步工作流完整复用了 CloudCore 的证书签发体系：EdgeMesh 先向 CloudCore 无验证地获取 CA 证书，用 token 中的 `cahash` 比对 CA 哈希确认真伪；随后生成密钥对并携带 token 提交 CSR（仅校验 CloudCore 证书）；CloudCore 验签后签发证书，之后 server/agent 之间通过 fork 自 go-libp2p-tls 的 `go-libp2p-tls-ca` 库建立带 CA 认证的 mTLS。一个关键差异点是 EdgeMesh 申请的证书扩展用途为 `{ClientAuth, ServerAuth}`，而 EdgeCore 只需 `{ClientAuth}`——因为 EdgeMesh 节点之间是对等连接。

Sources: [edgemesh-security-proposal.md](docs/proposal/edgemesh-security-proposal.md#L1-L36)

下图为提案设计的认证时序，可作为理解"为什么最终没走这条路"的参照：

```mermaid
sequenceDiagram
    participant EM as EdgeMesh（server/agent）
    participant CC as CloudCore
    Note over EM,CC: step0 前置：CloudCore 健康
    EM->>CC: step1 请求 CA 证书（互不校验）
    CC-->>EM: step2 直接返回 CA 证书
    EM->>EM: step3 Hash(CA) 对比 token 中的 cahash
    EM->>CC: step4 生成密钥对，携 token 提交 CSR
    CC->>CC: step5/6 验证 token，CA 签发并返回证书
    Note over EM: 之后以 go-libp2p-tls-ca 建立双向认证 TLS
```

Sources: [edgemesh-security-proposal.md](docs/proposal/edgemesh-security-proposal.md#L13-L36)

### 落地差异：PSK 私有网络方案

当前代码采用的是与提案不同的**预共享密钥（PSK）方案**：`EdgeTunnelConfig.PSK` 启用时，从指定路径读取 PSK 文件并经 `pnet.DecodeV1PSK` 解码，以 `libp2p.PrivateNetwork(psk)` 选项挂接 LibP2P 私有网络保护器——所有隧道流量在 LibP2P 传输层之下再套一层加密，且仅持有相同 PSK 的节点能完成握手，相当于把隧道封闭为一个加密的私有网络。方案对照如下：

| 维度 | 提案方案（CA/mTLS） | 落地方案（PSK） |
| --- | --- | --- |
| 信任根 | CloudCore CA + token cahash | 集群统一的预共享密钥 |
| 节点身份 | 独立证书（ClientAuth+ServerAuth） | 节点名派生的 LibP2P Peer ID |
| 加密层次 | LibP2P 传输安全（TLS + CA 校验） | pnet 私有网络保护器 + LibP2P 默认安全通道 |
| 运维成本 | 需 CloudCore 签发链路在线 | 只需分发一个 base64 密钥 |
| 配置入口 | `enableSecurity` + `ACL.httpServer` | `psk.enable` + `psk.path`（Helm `--set agent.psk`） |

Sources: [module.go](pkg/tunnel/module.go#L146-L156), [types.go](pkg/apis/config/v1alpha1/types.go#L333-L340), [security.md](docs/guide/security.md#L18-L34)

从工程视角评估这次改型：PSK 方案把对 CloudCore 签发链路的运行时依赖移除了，这与 HA 提案"脱离中心也能自治"的架构方向自洽；代价是密钥轮换退化为人工操作，文档因此明确要求同集群的 EdgeMesh 与 EdgeMesh-Gateway 必须使用相同 PSK 并建议定期更换。提案结尾预留的"证书轮换"课题在 PSK 语境下同样悬置，属于后续演进方向。

Sources: [docs/guide/security.md](docs/guide/security.md#L1-L16), [edgemesh-security-proposal.md](docs/proposal/edgemesh-security-proposal.md#L61-L66)

PSK 的生成方法与 Helm/手动配置操作，请参阅 [安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)。

## 可观测性提案：指标体系与采集框架

### 指标设计与框架选型

可观测性提案指出当时 EdgeMesh 在可观测性上的空白：运维人员无法感知服务状态。提案为 agent 与 server 分别定义了指标集——agent 侧包括请求时延（进入 EdgeMesh 到请求结束的时间差）、容器网卡流量、内存与 CPU 用量、流经 agent 的请求数以及**打洞成功率**，server 侧为前四项的对应版本（无打洞指标）。框架选型上提案推荐 OpenTelemetry：其同时支持 push 与 pull 两种数据上报，而 **push 模式被认为更契合边缘节点场景**（边缘节点通常位于 NAT 之后，云端 Prometheus 难以主动回连），且 OTel 为未来接入日志与链路追踪预留了统一管线。设计的数据流向为：云上部署 Prometheus 与 OTel Collector，EdgeMesh 用 OTel SDK 生成指标并 push 到 Collector，Prometheus 再从 Collector pull。

Sources: [observability-support-proposal.md](docs/proposal/observability-support-proposal.md#L1-L35), [observability-support-proposal.md](docs/proposal/observability-support-proposal.md#L37-L47)

```mermaid
flowchart LR
    EM1["edgemesh-agent（OTel SDK）"] -->|"push"| OC["OpenTelemetry Collector（云上）"]
    EM2["edgemesh-server（OTel SDK）"] -->|"push"| OC
    OC -->|"pull"| PROM["Prometheus"]
    PROM --> UI["指标查询 / 告警"]
```

### 落地现状：Prometheus pull 与 LibP2P 资源统计

当前落地与提案框架存在采集模式上的差异：实现走的是 **Prometheus pull 模式**。`EdgeTunnelConfig.MetricConfig`（默认端口 9999）启用后，`Run()` 中的 `runMetricsServer` 将 LibP2P 资源管理器的观测器注册进 Prometheus 默认注册表，经 OpenCensus 的 Prometheus exporter 在 `/metrics` 端点上暴露指标。此外当 `MetricConfig.Enable` 为真时，隧道模块还会为 LibP2P resource manager 挂载 `NewStatsTraceReporter`，把连接/流级别的资源统计纳入指标输出。因此当前指标的主体是**隧道层资源占用与网络行为统计**，而提案表格中的业务级指标（如打洞成功率、容器内 CPU/内存）在现有代码中尚未见对应实现：

```go
// pkg/tunnel/tunnel.go —— 指标服务核心逻辑（节选）
obs.MustRegisterWith(prometheus.DefaultRegisterer)
exporter, err := ocprom.NewExporter(ocprom.Options{
    Registry: prometheus.DefaultRegisterer.(*prometheus.Registry),
})
http.Handle("/metrics", exporter)
```

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L710-L728), [types.go](pkg/apis/config/v1alpha1/types.go#L369-L375), [module.go](pkg/tunnel/module.go#L180-L188)

提案结尾列出的三项未来任务——代码实现、trace 可观测、log 可观测——构成了一张清晰的差距清单：第一步的"代码实现"已以隧道模块指标形式部分完成，push 模式改造与 trace/log 管线仍属待办。对运维者而言，通过 Helm 开启 `metricConfig.enable` 并抓取 agent 的 9999 端口即可获得当前全部可观测数据。

Sources: [observability-support-proposal.md](docs/proposal/observability-support-proposal.md#L49-L52), [tunnel.go](pkg/tunnel/tunnel.go#L702-L714)

## 提案方法论小结：从提案到代码的演进规律

纵观四份提案与各自落地代码，EdgeMesh 的演进遵循一条可辨识的规律：**提案负责问题定义与协议选型，实现负责在真实约束下做方案改型**。CNI 提案的"自研网桥 + IPAM"让位于"delegate CNI + TUN + 用户态代理"，因为后者可以直接复用既有 P2P 隧道而无需重写 IPAM；安全提案的 CA/mTLS 让位于 PSK，因为边缘自治场景不应依赖云端签发链路在线；可观测性提案的 push 模式让位于 pull 模式，实现上优先兑现了成本最低的 Prometheus 端点。唯有 HA 提案被近乎逐字兑现——因为"Server 下沉"本身就是对边缘自治这一第一性原理的回归。理解这些改型决策的动因，比记住任何一处代码细节都更有长期价值。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L484-L488), [edgemesh-ha-design-proposal.md](docs/proposal/edgemesh-ha-design-proposal.md#L38-L42)

**延伸阅读建议**：若你希望把本页的提案叙事落到操作层面，推荐按以下顺序继续——先读 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue) 建立"轻量单点"的设计背景；再按 [边缘 CNI：TUN 设备封装与跨子网 Pod 通信](11-bian-yuan-cni-tun-she-bei-feng-zhuang-yu-kua-zi-wang-pod-tong-xin)、[高可用特性：动态中继连接与中继节点自动切换](13-gao-ke-yong-te-xing-dong-tai-zhong-ji-lian-jie-yu-zhong-ji-jie-dian-zi-dong-qie-huan)、[安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu) 逐模块对照实现；配置层面的完整参数解析见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)，类型体系设计见 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)。