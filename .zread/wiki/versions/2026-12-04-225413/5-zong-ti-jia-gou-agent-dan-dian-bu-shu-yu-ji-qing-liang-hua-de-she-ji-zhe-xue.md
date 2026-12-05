EdgeMesh 是 KubeEdge 集群的数据平面组件，为边缘应用提供服务发现与流量代理能力。本页从架构层面剖析 edgemesh-agent 的两个核心设计决策——**单点部署**（每节点仅一个 Agent，而非每 Pod 一个 Sidecar）与**极轻量化**（单二进制、多模块合一）——并解释这些决策如何应对边缘场景"资源受限、云边网络不稳定、网络拓扑复杂"三大约束。阅读本页后，你将理解 Agent 的部署拓扑、模块化内核、进程内流量管线以及云边自适应机制。

## 设计哲学的三大支柱

EdgeMesh 的架构决策可以从官方陈述的三层设计目标直接推导出来：**高可用**（借助 LibP2P 连接边缘节点网络，将通信划分为局域网内直连与跨局域网打洞/中继转发）、**高可靠**（元数据经 KubeEdge edgehub/cloudhub 隧道分发，无需访问云端 apiserver；内置节点级 DNS，服务发现不再依赖云端 CoreDNS）与**极轻量化**（每节点一个且仅一个 Agent，节省边缘资源）。这三者共同指向一个用户价值结论：相比 CoreDNS + Kube-Proxy + CNI 的传统组合，用户只需部署一个 Agent 即可达成目标 [README.md](README.md#L22-L38)。

这三大支柱在架构图与核心组件划分中得到落地：Agent 内部由 Proxier（配置内核 iptables 规则并劫持请求）、DNS（内置解析器，将节点 DNS 请求解析为 Service ClusterIP）、LoadBalancer（按策略将请求转发至后端实例）、Controller（获取 Service/Endpoints/Pod 等元数据）与 Tunnel（基于 LibP2P，借助自动中继、mDNS 与打洞提供跨子网通信）五个核心部件组成 [README.md](README.md#L125-L131)。下表建立了"边缘约束 → 设计支柱 → 代码落点"的映射关系：

| 边缘场景约束 | 设计支柱 | 架构落点 |
| --- | --- | --- |
| 边缘资源受限（CPU/内存小） | 极轻量化 | 单二进制 + 每节点一个 Agent + 资源配额 200m CPU / 256Mi 内存 |
| 云边网络不稳定（经常离线） | 高可靠 | 元数据走 KubeEdge metaServer 而非云端 apiserver；节点级 DNS 兜底 |
| 网络拓扑复杂（跨局域网/NAT） | 高可用 | LibP2P 隧道：mDNS 局域网发现 + DHT 跨网发现 + 打洞/中继兜底 |
| 运维能力有限（边缘无人值守） | 极简部署 | 一个 DaemonSet + 极简 ConfigMap，模块自动按运行模式配置 |

Sources: [README.md](README.md#L22-L38)

## 单点部署：每节点一个 Agent 的拓扑选择

**单点部署的第一层含义是部署形态**：edgemesh-agent 以 Kubernetes DaemonSet 方式运行，声明 `hostNetwork: true` 与 `privileged: true`——前者让 Agent 直接使用宿主机网络栈（DNS 监听 53 端口、代理监听需与节点网络同视角），后者是配置 iptables 规则与创建网桥设备所必需的 [05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L19-L26)。资源配额被刻意压到 requests 100m CPU / 128Mi、limits 200m CPU / 256Mi，体现了对边缘小内存设备的适配 [05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L36-L42)。

**单点部署的第二层含义是架构演进**：官方文档明确指出，v1.12.0 之后 edgemesh-server 的能力被合并进 edgemesh-agent 的 tunnel 模块——具备中继能力的 agent 可自动成为中继服务器，为其他节点提供打洞协助与流量中继 [README.md](README.md#L123)。代码中的对应实现是：当配置的 relayNodes 包含本节点时，直接在 Agent 进程内启动 libp2p relayv2 服务 [pkg/tunnel/module.go](pkg/tunnel/module.go#L195-L203)。这一合并消灭了独立 server 组件，使"每节点一个 Agent"从部署近似值变成了严格事实。

单点部署与 Sidecar 模式的取舍如下表所示：

| 维度 | Sidecar 模式（如 Istio） | EdgeMesh DaemonSet 单点模式 |
| --- | --- | --- |
| 每节点进程数 | 随 Pod 数量线性增长（每 Pod 至少 +1） | 恒定为 1 |
| iptables 劫持范围 | Pod 级（每容器独立网络命名空间） | 节点级（hostNetwork，一套规则管全节点） |
| 内存开销 | 与业务 Pod 数正相关 | 固定上限 256Mi |
| 边缘离线依赖 | 通常依赖 istiod 等云端控制面 | 元数据可走节点内 metaServer，支持完全离线 |
| 代价 | — | 失去 Pod 级隔离；所有模块共享单进程生命周期 |

Sources: [05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L19-L42)

## 极轻量化的三个实现手法

**手法一：单二进制静态编译，最小系统依赖。** 构建使用 `CGO_ENABLED=0` 静态链接产出单一 `edgemesh-agent` 二进制 [Dockerfile](build/agent/Dockerfile#L9)，运行镜像仅基于 alpine:3.11 且只额外安装 iptables 一个系统依赖（外加 iptables-wrapper 用于自动探测 legacy/nft 模式），ENTRYPOINT 直接指向该二进制 [Dockerfile](build/agent/Dockerfile#L12-L26)。

**手法二：fork 复用成熟实现，而非重写。** EdgeMesh 大量"拷贝并更新"自上游成熟项目，以最小代码量获得经过生产验证的行为：流量代理引擎直接复用 kube-proxy v1.23.0 的 userspace proxier（源码注释明确标注出处为 `cmd/kube-proxy/app/server.go` 与 `server_others.go`）[server.go](pkg/proxy/server.go#L31-L32)；网桥设备管理复制自 node-local-dns 的 netif 包 [netif.go](pkg/util/net/netif.go#L11)；Corefile 生成逻辑复制自 node-local-dns 的 configmap 处理代码 [corefile.go](pkg/dns/corefile.go#L23-L24)。下表汇总了复用清单：

| 复用来源 | 本仓库落点 | 获得的能力 |
| --- | --- | --- |
| kube-proxy v1.23.0 userspace proxier | [pkg/proxy/server.go](pkg/proxy/server.go#L31-L32) | iptables 劫持 + 用户态 TCP/UDP 转发 |
| node-local-dns netif.go | [pkg/util/net/netif.go](pkg/util/net/netif.go#L11-L25) | 网桥设备创建与 IP 绑定 |
| node-local-dns configmap.go | [pkg/dns/corefile.go](pkg/dns/corefile.go#L23-L24) | Corefile 模板化生成 |
| CoreDNS 本体（嵌入式链接） | [pkg/dns/dns.go](pkg/dns/dns.go#L8-L27) | 节点级 DNS 解析 |

**手法三：选择性编译，裁剪依赖体积。** DNS 模块并非以独立 CoreDNS 进程部署，而是通过 caddy 框架把 CoreDNS 以库形式链接进 Agent 二进制，且仅空导入（blank import）实际需要的插件（bind、cache、forward、kubernetes 等约 20 个，而 CoreDNS 完整插件集远多于此），未导入的插件不会进入最终二进制 [dns.go](pkg/dns/dns.go#L8-L27)。运行时按 Corefile 启动，缓存模式下以 cache DNS 形态运行，否则作为本地 DNS 运行 [dns.go](pkg/dns/dns.go#L33-L38)。

Sources: [Dockerfile](build/agent/Dockerfile#L9-L26)

## 模块化内核：beehive 框架上的四大模块

要理解 Agent 的内部结构，先要知道它构建在 KubeEdge 的 beehive 框架之上：每个功能模块实现 `core.Module` 接口（含 `Name()`、`Group()`、`Enable()`、`Start()`），通过 `core.Register` 注册进全局模块表，`core.Run()` 启动所有 `Enable()` 返回 true 的模块。EdgeMesh 在此之上增加了一层自有 module 接口（附加 `Shutdown()` 方法），提供统一的优雅退出通道：`module.Initialize` 缓存全部已注册模块，进程退出时并发调用各模块的 `Shutdown` [module.go](pkg/apis/module/module.go#L12-L41)。

Agent 入口启动序列清晰地展示了这一内核：`Run` 依次执行 prepareRun（环境准备）→ NewClients（构建元数据客户端）→ registerModules（注册四大模块）→ module.Initialize（缓存模块）→ core.Run（启动全部启用模块）[server.go](cmd/edgemesh-agent/app/server.go#L89-L125)。`registerModules` 是理解 Agent 能力边界的钥匙——它只注册 **EdgeDNS、EdgeProxy、EdgeTunnel、EdgeCNI** 四个模块 [server.go](cmd/edgemesh-agent/app/server.go#L127-L143)；边缘网关 EdgeGateway 不在其中，它属于独立的 edgemesh-gateway 二进制（配置体系也单独存在 GatewayModules，只含 EdgeGateway 与 EdgeTunnel 两模块）[default.go](pkg/apis/config/v1alpha1/default.go#L142-L164)。四个 Agent 模块的职责划分如下表：

| 模块名 | 核心职责 | 流量劫持/服务方式 | 默认启用 |
| --- | --- | --- | --- |
| EdgeDNS | 节点级 DNS 解析（替代 CoreDNS/kube-dns） | 监听网桥 IP 的 53 端口 | 边缘模式自动启用 |
| EdgeProxy | iptables 劫持 + 用户态转发 + 负载均衡 + SOCKS5 | 监听网桥 IP，Service ClusterIP 流量入口 | 生产配置手动启用 |
| EdgeTunnel | LibP2P 跨节点/跨子网通信 + 中继 + PSK | 20006 端口多协议流（发现/代理/CNI） | 生产配置手动启用 |
| EdgeCNI | 跨子网 Pod 通信（TUN 设备） | CNI 插件 + tunnel-cni 协议流 | 默认关闭（beta） |

**模块开关机制**是"极轻量化"的最后一道闸门：每个模块的 `Enable()` 直接读取配置项（如 EdgeProxy 返回 `proxy.Config.Enable`）[module.go](pkg/proxy/module.go#L32-L35)，未启用的模块在构造阶段即短路返回空壳对象，不分配任何资源 [module.go](pkg/proxy/module.go#L60-L63)。生产部署的 ConfigMap 正是这一机制的实证——官方最小配置仅开启 edgeProxy 与 edgeTunnel 两项，其余全部留空由默认值接管 [04-configmap.yaml](build/agent/resources/04-configmap.yaml#L10-L24)。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L127-L143)

## 单进程内的流量管线：劫持 → 决策 → 隧道

在单点部署的前提下，一次跨节点服务调用的完整管线全部发生在同一个 Agent 进程内。阅读下方的 Mermaid 流程图需要两个前置知识：其一，Agent 启动时会在宿主机创建名为 `edgemesh0` 的网桥设备并绑定链路本地地址 `169.254.96.16`，该地址是 DNS 与 Proxy 两个模块的统一监听入口 [default.go](pkg/apis/config/defaults/default.go#L26-L27)；其二，EdgeProxy 复用的 kube-proxy userspace proxier 会为每个 Service 的 ClusterIP 配置 iptables 规则，将流量重定向到 Agent 监听的代理端口。

```mermaid
flowchart LR
    A["Pod 内应用\n访问 svc.namespace:port"] --> B["DNS 解析\nEdgeDNS 内嵌 CoreDNS\n返回 ClusterIP"]
    B --> C["iptables PREROUTING/OUTPUT\n劫持 ClusterIP 流量"]
    C --> D["userspace proxier\nkube-proxy v1.23 fork\n按协议分发 TCP/UDP socket"]
    D --> E["LoadBalancer\n选端点策略\n随机/轮询/一致性哈希"]
    E --> F{"dialEndpoint\n判断端点 nodeName"}
    F -- "本节点或无节点名" --> G["net.Dial 直连\nPod IP:Port"]
    F -- "其他节点" --> H["tunnel.Agent.GetProxyStream\nLibP2P Stream"]
    G --> I["Pod 后端"]
    H --> I
```

这条管线的关键设计在于 **dialEndpoint 的分叉逻辑**：它先解析端点字符串，若目标节点为空或等于本节点名，则走原生 `net.Dial` 直连 Pod IP；否则构造 `tunnel.ProxyOptions` 并调用 `tunnel.Agent.GetProxyStream`，通过 LibP2P 网络向对端 Agent 发起代理流 [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L938-L968)。两个分支的返回值被统一为 `net.Conn` 抽象——源码注释特别标注 "outConn can be a net.Conn(golang) or network.Stream(libp2p)"，上层 `ProxyConn` 拷贝循环对此完全无感知 [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L901-L913)。**这套"节点名感知端点 + 连接抽象统一"的设计是整个单进程架构的接缝点**：本地加速与跨网隧道在同一次函数调用内完成分流，业务转发代码零改动地兼容两种网络路径。

支撑这一分叉的数据基础是扩展的端点四元组。EdgeMesh 将 Kubernetes Endpoints 展开为 `nodeName:podName:ip:port` 格式的字符串（四个字段通过常量索引解析）[util.go](pkg/loadbalancer/util.go#L21-L37)，其中 nodeName 与 podName 分别取自 `addr.NodeName` 与 `addr.TargetRef.Name`，缺省时填入 `EMPTY_NODE_NAME`/`EMPTY_POD_NAME` 哨兵值 [util.go](pkg/loadbalancer/util.go#L46-L70)。正是这个 kube-proxy 原生端点模型中不存在的前缀，让负载均衡器获得了"逐端点决策走直连还是走隧道"的能力。

转发入口的接线同样体现了 fork 复用的克制：userspace proxier 每接受一个 TCP 连接，就通过进程内单例 `internalLoadBalancer`（由 `sync.Once` 保证唯一）调用 `TryConnectEndpoints` 选点并建立出向连接，随后启动异步拷贝循环 [proxysocket.go](pkg/proxy/proxysocket.go#L26-L30)、[proxysocket.go](pkg/proxy/proxysocket.go#L72-L107)。而 proxier 自身通过 informer 监听被标签选择器过滤后的 Service 与 Endpoints 变更，配合 30 秒同步周期驱动规则刷新 [server.go](pkg/proxy/server.go#L106-L158)。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L938-L968)

## 云边自适应：同一镜像的两种生存姿态

单点部署要覆盖云端节点与边缘节点两类环境，而两者的元数据通道截然不同。EdgeMesh 的解法是**运行时模式探测**：`DetectRunningMode` 通过检查容器内是否存在 `KUBERNETES_PORT` 环境变量来判定云/边——kubelet 会向容器注入该变量，而 KubeEdge 的 edged 不会，据此 Agent 可无人工干预地识别自身运行位置 [default.go](pkg/apis/config/v1alpha1/default.go#L166-L176)。探测结果驱动两处差异化配置：边缘模式下 kube API 内容类型强制为 JSON（受 KubeEdge metaServer 兼容性约束）并**自动启用 EdgeDNS**（因为边缘无法可靠访问云端 CoreDNS）；云端模式则保持 DNS 关闭（云端已有 CoreDNS）[default.go](pkg/apis/config/v1alpha1/default.go#L178-L196)。

```mermaid
flowchart TB
    subgraph Cloud ["云端节点（CloudMode）"]
        A1["edgemesh-agent"] -->|"直连"| A2["云 apiserver"]
        A3["EdgeDNS: off\n（CoreDNS 已覆盖）"]
    end
    subgraph Edge ["边缘节点（EdgeMode）"]
        B1["edgemesh-agent"] -->|"127.0.0.1:10550\nmetaServer"| B2["edged\n（元数据本地缓存）"]
        B2 -.->|"edgehub/cloudhub 隧道\n（可离线）"| B3["cloudhub"]
        B4["EdgeDNS: on\n节点级解析兜底"]
    end
    B3 -.-> A2
```

边缘模式的元数据通道构建过程值得完整追踪：prepareRun 发现 `kubeAPIConfig.mode` 为 EdgeMode 且未手动指定 Master/KubeConfig 时，会动态生成一份指向 **metaServer（默认 `http://127.0.0.1:10550`）** 的 kubeclient 配置并落盘为本地 kubeconfig 文件，后续所有 client-go 客户端都基于这份文件构建 [server.go](cmd/edgemesh-agent/app/server.go#L150-L169)。kubeclient 配置的生成逻辑显示其 Server 字段直接取自 `c.MetaServer.Server`，并按需附加 metaServer 的 CA/证书/私钥 [util.go](pkg/util/util.go#L21-L50)；metaServer 默认地址与证书路径定义在常量区 [default.go](pkg/apis/config/defaults/default.go#L32-L36)。最终的客户端装配对模块透明——`NewClients` 同时产出标准 kubernetes.Interface 与 Istio clientset（用于读取 DestinationRule 负载均衡策略），模块层完全无感于背后是云端 apiserver 还是边缘 metaServer [kube.go](pkg/clients/kube.go#L21-L40)。

这套机制的架构价值在于**用单一 client-go 抽象抹平云边差异**：EdgeProxy 的 Service/Endpoints informer、EdgeDNS 的 Corefile 探测、EdgeTunnel 的 relayMap 构建，全部复用同一接口，离线可靠性由 KubeEdge 元数据本地缓存兜底，而非 EdgeMesh 自行实现同步协议。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L150-L169)

## DNS 双模设计：节点级解析的两档策略

EdgeDNS 作为"节点级 DNS 解析器"内嵌于 Agent [module.go](pkg/dns/module.go#L12-L15)，其双模策略通过生成不同的 Corefile 实现：**本地 DNS 模式**在 Corefile 中写入 CoreDNS 的 kubernetes 插件（含指向本地 kubeconfig 的 apiserver 参数），直接查询元数据解析 `cluster.local` 域名；**缓存 DNS 模式**则清空 kubernetes 插件，改为 forward 到上游集群 DNS（可自动探测 kube-system 下的 coredns/kube-dns Service ClusterIP，或使用手工指定的上游列表）[corefile.go](pkg/dns/corefile.go#L116-L176)。自动探测逻辑依次尝试 coredns、kube-dns Service 及 `k8s-app=kube-dns` 标签选择器，全部失败时提示集群未安装集群 DNS [corefile.go](pkg/dns/corefile.go#L178-L200)。下表对比两档策略：

| 维度 | 本地 DNS（kubernetes 插件） | 缓存 DNS（forward 上游） |
| --- | --- | --- |
| 解析路径 | Agent 内直接查元数据 API | 转发至集群 DNS ClusterIP |
| 离线可用性 | 依赖节点内 metaServer（可离线） | 依赖云边网络连通 |
| 典型场景 | 纯边缘、经常断云 | 云边网络较好，希望复用集群 DNS 缓存 |
| Corefile 差异 | 含 kubernetes 插件块 | kubernetes 插件置空 + forward 块 |

Sources: [corefile.go](pkg/dns/corefile.go#L116-L176)

## Tunnel 模块：单进程承载的多协议对等网络

隧道模块是单点部署哲学在通信层的延伸——原本需要独立 edgemesh-server 的能力，如今收敛为 Agent 进程内的一个 LibP2P host。其结构体聚合了完整的对等网络能力集：p2pHost、节点名到 peer.ID 的映射、mDNS/DHT 两个发现通道、relayMap 与 relayService、打洞服务以及配置热更新 watcher [module.go](pkg/tunnel/module.go#L34-L48)。构造阶段按序装配 LibP2P 选项：节点名派生私钥（确定性身份）、连接管理器（低水位 100/高水位 400）、PSK 私有网络保护、DHT 路由、带候选节点源的 AutoRelay、NAT 服务与打洞 [module.go](pkg/tunnel/module.go#L94-L178)。

值得注意的是两处**面向弱网环境的容错设计**：其一，BootstrapConnect 失败不返回错误而是降级为告警——注释明确说明这是为了让无法访问外部网络的边缘区域仍然可以工作 [module.go](pkg/tunnel/module.go#L220-L227)；其二，后台常驻 relay finder 按配置周期（默认 60 秒）寻找可用中继并喂给 AutoRelay 的候选源 [module.go](pkg/tunnel/module.go#L264-L265)。Agent 以 ServerAndClient 模式运行时注册三条协议流处理器：tunnel-discovery（节点发现）、tunnel-proxy（流量代理）、tunnel-cni（跨子网 Pod 通信），协议 ID 集中定义于 defaults 包 [module.go](pkg/tunnel/module.go#L268-L272)、[default.go](pkg/apis/config/defaults/default.go#L57-L60)。换言之，**同一个 Agent 进程同时扮演三种角色**：负载均衡器的跨网拨号出口（消费 tunnel-proxy 流）、其他节点的中继/打洞协助方（提供服务端流）、以及 CNI 的跨子网数据面（tunnel-cni 流）。

Sources: [module.go](pkg/tunnel/module.go#L195-L272)

## 架构权衡：单点合一的收益与代价

任何架构决策都是权衡的产物。单点部署 + 极轻量化在收获边缘适配性的同时，也引入了明确代价，汇总如下：

| 收益 | 代价与缓解 |
| --- | --- |
| 资源占用恒定（单进程、256Mi 上限），适配小内存边缘设备 | 模块间共享进程，单个模块 panic 可危及全节点；缓解：模块化 Shutdown 支持优雅退出与重启自愈（restartPolicy: Always） |
| 一套 iptables 规则管理全节点流量，规则数与 Pod 数解耦 | 劫持范围是节点级，无法做 Pod 粒度的流量策略；缓解：Service 过滤模式（FilterIfLabelExists/DoesNotExists）支持与 kube-proxy 共存分流 |
| 单二进制分发，升级即替换一个 DaemonSet | 功能耦合，启用任一模块都携带全量代码体积；缓解：Enable 开关控制运行期成本，选择性编译控制静态体积 |
| 云/边同一镜像，无环境差异构建 | 模式探测依赖环境变量约定（KUBERNETES_PORT）；缓解：ManualMode 兜底，用户可显式指定 Master/KubeConfig 强制进入手动模式 |
| 中继能力内嵌，无需独立 server 组件 | 中继节点与其他 Agent 同权运行，中继负载受 LibP2P 连接管理器水位约束（100/400） |

其中"与 kube-proxy 共存"的过滤器机制在 Server.Run 的标签选择逻辑中有直接实现：默认代理所有未打 `service.edgemesh.kubeedge.io/service-proxy-name` 标签的 Service，服务过滤模式可反转该语义 [server.go](pkg/proxy/server.go#L106-L121)，标签常量定义于 defaults [default.go](pkg/apis/config/defaults/default.go#L45-L46)。这一机制让单点部署可以在共享集群中与其他代理组件和平共处，是混合代理场景的架构前提。

Sources: [server.go](pkg/proxy/server.go#L106-L121)

## 架构全景与阅读路线

将上述所有机制收拢到一张全景图中：Agent 以 DaemonSet 单点驻留每个节点，prepareRun 创建 `edgemesh0` 网桥并探测云边模式，四大模块在 beehive 内核上按 Enable 开关组装；流量自 DNS 解析进入 iptables 劫持，经 userspace proxier 到达 LoadBalancer，由端点四元组中的节点名决定 `net.Dial` 直连或 LibP2P 隧道转发；元数据经云端 apiserver 或边缘 metaServer 双通道获取，隧道层的 mDNS/DHT/中继/打洞四层递进保障跨子网连通。

```mermaid
flowchart TB
    subgraph Node ["单个节点（DaemonSet hostNetwork）"]
        subgraph Agent ["edgemesh-agent 单进程"]
            DNS["EdgeDNS\n内嵌 CoreDNS"]
            PROXY["EdgeProxy\niptables 劫持 + userspace 转发"]
            LB["LoadBalancer\n随机/轮询/一致性哈希"]
            TUN["EdgeTunnel\nLibP2P host + 中继"]
            CNI["EdgeCNI（可选）"]
        end
        BR["edgemesh0 网桥\n169.254.96.16"]
    end
    META["元数据通道\n云端 apiserver / 边缘 metaServer"]
    PEER["对端 Agent\n（mDNS 发现 / DHT 发现\n打洞直连 / 中继转发）"]
    DNS --> PROXY --> LB --> TUN
    BR --- DNS & PROXY
    Agent --- META
    TUN <--> PEER
```

如果你想继续深入，建议沿以下路线阅读：理解流量如何被 iptables 劫持与用户态转发的细节，请进入 [流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)；DNS 双模策略的完整行为见 [服务发现：基于 CoreDNS 的节点级内置 DNS 服务器](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi)；隧道分叉逻辑对端的实现（打洞、中继与 DHT 发现）见 [P2P 隧道：基于 LibP2P 的跨子网通信](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；本文提及的模块化配置体系（v1alpha1 类型与 Enable 开关）的完整定义见 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)；部署实操（Helm 与手动安装）请回看 [快速开始：部署 edgemesh-agent](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang)。