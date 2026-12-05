EdgeProxy 是 `edgemesh-agent` 中承担 **Service 数据面** 的核心模块：在未运行 kube-proxy 的边缘节点上，它通过 iptables 将目标为 Service ClusterIP 的流量劫持到用户态代理进程，再依据 Service/Endpoint 信息与负载均衡策略完成向真实后端 Pod 的转发。本页剖析该模块的内部构成、iptables 劫持原理、TCP/UDP 用户态转发路径，以及可选的 SOCKS5 代理子系统。负载均衡策略细节、隧道协议原理与 DNS 解析机制分别在 [负载均衡](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)、[P2P 隧道](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian) 与 [服务发现](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi) 中展开。

Sources: [module.go](pkg/proxy/module.go#L16-L20)

## 模块定位：边缘节点上的"迷你 kube-proxy"

KubeEdge 边缘节点通常不部署 kube-proxy，Pod 访问 `svc.namespace.svc.cluster.local` 解析出的 ClusterIP 将不可达。EdgeProxy 以 beehive 模块（模块名 `EdgeProxy`）的形式内嵌于 edgemesh-agent，复制并改造自 Kubernetes v1.23.0 的 kube-proxy **userspace 模式**代码：`Server` 结构体直接复用了 `k8s.io/kubernetes/pkg/proxy/userspace` 中的 Proxier、iptables 工具与 Service/Endpoints 事件框架，同时将出站连接决策替换为 EdgeMesh 自己的负载均衡器。这意味着 EdgeProxy 是"透明代理"——业务容器无需感知代理的存在，也无需修改任何访问方式。

Sources: [server.go](pkg/proxy/server.go#L31-L44), [default.go](pkg/apis/config/defaults/default.go#L21-L24)

模块整体由两个可独立启停的子系统构成：始终创建的 `ProxyServer`（透明代理服务器），以及在配置开启时才创建的 `Socks5Proxy`（显式代理）。`newEdgeProxy` 在注册阶段解析监听接口的 IPv4 地址，随后依次构造两者；任何一步失败都会中止模块注册。

Sources: [module.go](pkg/proxy/module.go#L60-L91)

## 运行前提：edgemesh0 网桥与特权容器

EdgeProxy 的所有监听 socket 都绑定在一个名为 `edgemesh0` 的 Linux 网桥上，该网桥默认绑定链路本地地址 `169.254.96.16`。agent 启动前的 `prepareRun` 阶段会通过 netlink 幂等地创建并拉起这个网桥，然后将 `EdgeProxyConfig.ListenInterface`（以及 EdgeDNS 的同名配置）统一设置为该网桥设备名——这也是为什么该字段在配置注释中标注"不允许用户手动配置"。后续 `newProxyServer` 通过 `GetInterfaceIP` 从设备名反查出这个 IPv4 地址作为监听 IP。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L172-L178), [netif.go](pkg/util/net/netif.go#L87-L103), [default.go](pkg/apis/config/defaults/default.go#L26-L28), [net.go](pkg/util/net/net.go#L11-L31)

由于 iptables 规则写入和网桥设备创建都发生在**宿主机**网络命名空间，Helm 部署的 edgemesh-agent DaemonSet 以 `hostNetwork: true` 与 `privileged: true` 运行。这两个部署前提是劫持机制成立的必要条件，缺失时 `iptablesInit` 与 netlink 调用都会失败。

Sources: [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L19-L33)

## 总体架构：一次请求的完整数据通路

下图概括了从 Pod 发起访问到数据到达后端 Pod 的完整链路（前置步骤：业务 Pod 先经 EdgeDNS 将服务域名解析为 ClusterIP）。理解此图需要两个背景知识：**nat 表的 PREROUTING 链**处理"进入本机协议栈的外来数据包"（如容器网卡发出的包），**OUTPUT 链**处理"本机进程发出的数据包"；**DNAT/REDIRECT** 都是重写包目标地址的 nat 动作，区别在于 REDIRECT 只能改写端口（包被送往本机入接口地址），DNAT 可指定任意地址与端口。

```mermaid
flowchart TD
    subgraph NODE["边缘节点（agent 以 hostNetwork + privileged 运行）"]
        A["业务 Pod 出向流量<br/>目的地址 ClusterIP:Port"] -->|"nat PREROUTING"| B["KUBE-PORTALS-CONTAINER 链"]
        H["节点本机进程流量"] -->|"nat OUTPUT"| C["KUBE-PORTALS-HOST 链"]
        B -->|"DNAT → 169.254.96.16:proxyPort"| D["EdgeProxy 用户态监听 socket<br/>每个 Service 端口一个（临时端口）"]
        C -->|"DNAT → 169.254.96.16:proxyPort"| D
        D --> E["tcpProxySocket / udpProxySocket<br/>ProxyLoop 接受循环"]
        E --> F["LoadBalancer.TryConnectEndpoints<br/>（随机/轮询/一致性哈希策略）"]
        F -->|"endpoint 在本节点"| G["net.Dial 直连 Pod IP"]
        F -->|"endpoint 在远端节点"| I["tunnel.Agent.GetProxyStream<br/>（libp2p 隧道流）"]
        G --> J["netutil.ProxyConn<br/>双向数据拷贝"]
        I --> J
    end
```

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1015-L1092), [proxysocket.go](pkg/proxy/proxysocket.go#L72-L108), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L901-L968)

## 模块生命周期与组件构成

EdgeProxy 遵循 beehive 模块协议：`Register` 在 agent 启动时被 `registerModules` 调用（排在 EdgeDNS 之后、EdgeTunnel 之前），`Enable()` 返回配置中的开关值，`Start()` 直接进入 `Run()` 阻塞等待退出信号。值得注意的是 `Shutdown()` 的行为——它会调用 `CleanupAndExit` 清除本模块写入的全部 iptables 规则，保证 agent 异常退出后不残留"劫持黑洞"。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L128-L143), [module.go](pkg/proxy/module.go#L37-L48), [proxy.go](pkg/proxy/proxy.go#L10-L24)

| 组件 | 类型 | 职责 | 启用条件 |
| --- | --- | --- | --- |
| `ProxyServer` | 透明代理服务器 | 维护 Service→iptables 规则映射，用户态转发 TCP/UDP 流量 | `edgeProxy.enable: true` |
| `Socks5Proxy` | 显式 SOCKS5 代理 | 接受 SOCKS5 CONNECT 请求，经隧道代理到指定节点 | `socks5Proxy.enable: true` |
| `LoadBalancer`（内部依赖） | 端点选择器 | 从 Endpoint 列表中选择后端并发起出站连接 | 随 ProxyServer 创建 |

Sources: [module.go](pkg/proxy/module.go#L16-L20)

`ProxyServer.Run` 的启动序列是理解模块行为的关键：先依据服务过滤模式构造 label selector，再创建 Service 与 Endpoints 的 informer 并注册事件处理器，然后运行负载均衡器，最后启动 proxier 的 `SyncLoop`。此后 Service/Endpoint 的任何增删改都会触发 iptables 规则的异步重同步。

Sources: [server.go](pkg/proxy/server.go#L106-L159)

## iptables 劫持机制

### 链的初始化与挂载

proxier 创建时（`createProxier`）执行两个奠基操作：`iptablesInit` 确保自定义链存在并挂载到 nat/filter 表，`iptablesFlush` 清空这些链的内容——后者是为了处理 agent 重启场景，因为重启后旧的代理端口必然失效，规则会在首轮同步时重建。

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L250-L283)

`iptablesInit` 建立的链结构如下。注意挂载顺序的语义：Portal 规则以 `Prepend` 方式插入链首，NodePort 规则以 `Append` 方式挂在链尾，保证 ClusterIP 匹配优先于更宽泛的 NodePort 匹配（后者依赖 `--dst-type LOCAL` 匹配所有本地地址）。

| 自定义链 | 表 | 挂载点 | 挂载方式 | 劫持的流量 |
| --- | --- | --- | --- | --- |
| `KUBE-PORTALS-CONTAINER` | nat | PREROUTING | Prepend | 容器发往 ClusterIP/ExternalIP 的流量 |
| `KUBE-PORTALS-HOST` | nat | OUTPUT | Prepend | 宿主机进程发往 ClusterIP 的流量 |
| `KUBE-NODEPORT-CONTAINER` | nat | PREROUTING | Append | 容器发往 NodePort 的流量 |
| `KUBE-NODEPORT-HOST` | nat | OUTPUT | Append | 宿主机发往 NodePort 的流量 |
| `KUBE-NODEPORT-NON-LOCAL` | filter | INPUT | Prepend | 放行非本机 NodePort 流量 |

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1026-L1092)

### 规则匹配语义：DNAT 到网桥上的临时端口

每条劫持规则由 `iptablesCommonPortalArgs` 生成公共匹配条件——`--comment <servicePortName>`、协议匹配与 `--dport <servicePort>`——再按流量来源追加 DNAT/REDIRECT 动作。动作选择的关键分支在 `iptablesContainerPortalArgs` 中：当代理绑定 `0.0.0.0` 时使用 `REDIRECT --to-ports`；绑定具体 IP 时使用 `DNAT --to-destination`。由于 EdgeProxy 固定绑定 `edgemesh0` 的 `169.254.96.16`，**生产路径上容器与宿主机两个方向的规则实际都是 DNAT**，把包重写为发往 `169.254.96.16:<proxyPort>`，随后内核将其投递到绑定在该网桥地址上的用户态监听 socket。宿主机方向（`iptablesHostPortalArgs`）则无条件 DNAT，代码注释解释了原因：REDIRECT 作用于本机流量时回包地址异常，会破坏 DNS 等 UDP 应答的 NAT 一致性。

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1159-L1236)

### 动态代理端口：为什么每个 Service 占用一个临时端口

与"单端口多路复用"方案不同，EdgeProxy 沿用 kube-proxy userspace 模式的经典设计——**每个 Service 端口独占一个用户态监听端口**。端口分配逻辑值得注意：`NewDefaultKubeProxyConfiguration` 中 `PortRange` 为空字符串，`newPortAllocator` 据此返回 `randomAllocator`，其 `AllocateNext()` 恒返回 0；随后 `makeProxySocket`（即 `newProxySocket`）以端口 0 调用 `net.Listen`，由操作系统分配临时端口，再从 socket 地址反解出实际端口号写入 `ServiceInfo`。因此 iptables 规则中 DNAT 的目标端口是不确定的临时值，这也是 `iptablesFlush` 必须在重启时清空规则的根本原因。

Sources: [port_allocator.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/port_allocator.go#L39-L61), [proxysocket.go](pkg/proxy/proxysocket.go#L32-L59), [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L450-L486)

### 同步循环：Service 事件到规则的收敛

`mergeService` 处理单个 Service 变更：若配置未变则跳过；否则释放旧端口、从 `AllocateNext` 获取新代理端口、启动监听 socket，并以 `openPortal` 写入该 Service 所有暴露地址（ClusterIP、ExternalIPs、LoadBalancer Ingress IP、NodePort）的 iptables 规则。整个规则同步由 `BoundedFrequencyRunner` 驱动：最小同步间隔 1 秒、周期同步 30 秒、每次最多突发 2 次，参数硬编码于 `NewDefaultKubeProxyConfiguration`。`ensurePortals` 遍历 `serviceMap` 幂等地重建所有规则，作为周期性兜底。

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L498-L560), [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L741-L822), [server.go](pkg/proxy/server.go#L46-L60), [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L416-L425)

模块退出时的清理由 `CleanupLeftovers` 完成：先删除五条挂载规则，再 flush 并删除全部自定义链，任何一步失败都会聚合为错误返回。

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L285-L351), [server.go](pkg/proxy/server.go#L162-L174)

## 用户态转发引擎：ProxySocket 与数据面

iptables 只负责"把包送进进程"，真正的转发由 EdgeMesh 定制的 `ProxySocket` 实现层完成。`newProxySocket` 替换了 kube-proxy 原生实现：TCP 使用 `net.Listener` 封装为 `tcpProxySocket`，UDP 使用 `net.UDPConn` 封装为 `udpProxySocket`，SCTP 明确不支持（返回错误）。监听地址统一为 `edgemesh0` 网桥 IP，因此被 DNAT 的流量必然落入这些 socket。

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L32-L70)

### TCP 路径：接受、选路、双向拷贝

`tcpProxySocket.ProxyLoop` 是每个 Service 的常驻接受循环：阻塞在 `Accept` 上，收到连接后调用 `internalLoadBalancer.TryConnectEndpoints` 建立出站连接，最后以异步 goroutine 启动 `netutil.ProxyConn` 双向数据拷贝。`ProxyConn` 启动两个对向的 `io.Copy` goroutine，任一方向结束时关闭两端连接——这是一个无协议解析的纯字节搬运器，因此 HTTP、WebSocket、gRPC 等任意 TCP 协议都能透传。

```mermaid
sequenceDiagram
    participant Pod as 业务 Pod
    participant IPT as iptables (nat 表)
    participant L as tcpProxySocket 监听器
    participant LB as LoadBalancer
    participant EP as 后端 Endpoint

    Pod->>IPT: SYN（目的 ClusterIP:Port）
    IPT->>L: DNAT 重写为 169.254.96.16:proxyPort 后进入协议栈
    L->>LB: TryConnectEndpoints(service, srcAddr, "tcp", inConn)
    LB->>LB: 解析 endpoint "nodeName:podName:ip:port" 并按策略选择
    LB->>EP: 同节点 net.Dial / 跨节点 libp2p stream
    LB-->>L: 返回 outConn（net.Conn 或 network.Stream）
    L->>L: go netutil.ProxyConn(inConn, outConn)
    Pod->>EP: 双向字节流转发，直至任一端关闭
```

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L72-L108), [conn.go](pkg/util/net/conn.go#L29-L55)

`TryConnectEndpoints` 是 EdgeProxy 与负载均衡/隧道模块的**接力点**：它以重试循环遍历 `EndpointDialTimeouts`，每次调用策略选择函数取得形如 `nodeName:podName:ip:port` 的 endpoint（该格式由 `buildPortsToEndpointsMap` 从 Endpoints 对象展开生成），`dialEndpoint` 再做关键分叉——endpoint 为空节点名或本节点名时直接 `net.Dial` 直连；跨节点时通过 `tunnel.Agent.GetProxyStream` 建立经隧道加密的流式连接。返回值 `outConn` 的类型既可能是标准 `net.Conn` 也可能是 libp2p 的 `network.Stream`，二者都满足 `io.Copy` 所需的接口约定，这正是同一套拷贝循环能同时覆盖直连与隧道两种路径的架构原因。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L901-L968), [util.go](pkg/loadbalancer/util.go#L29-L70)

### UDP 路径：客户端缓存与会话超时

UDP 无连接语义使其转发模型与 TCP 显著不同，两者的差异如下表：

| 维度 | TCP（tcpProxySocket） | UDP（udpProxySocket） |
| --- | --- | --- |
| 接受原语 | `Accept()` 阻塞等待新连接 | `ReadFrom()` 读取数据报并携带客户端地址 |
| 出站连接复用 | 每个入连接独立建立 outConn | 以客户端地址为键缓存在 `ClientCache`，同一客户端复用同一后端连接 |
| 后端 goroutine | 拷贝循环双向对称 | 单向后端→客户端读取循环 `proxyClient`，正向数据直接同步写入 |
| 超时控制 | 无（依赖连接关闭） | `UDPIdleTimeout`（默认 250ms）刷新 `SetDeadline`，静默即断开会话 |
| 缓冲 | `io.Copy` 内部管理 | 固定 4096 字节缓冲 |

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L110-L228), [server.go](pkg/proxy/server.go#L56-L59)

UDP 会话的生命周期：首个数据报触发 `getBackendConn` 创建后端连接并登记缓存，同时启动一个专属 goroutine 循环读取后端应答写回客户端；每次双向读写都续期 deadline，超时后该 goroutine 退出并从缓存删除客户端记录，会话随之终结。Service 删除时还会通过 `conntrack` 清理相关 UDP 连接跟踪表项，避免陈旧会话干扰新规则。

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L172-L228), [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L562-L599)

## 服务过滤：与 kube-proxy 共存的边界

`Server.Run` 起始处依据 `ServiceFilterMode` 构造 informer 的 label selector：默认模式 `FilterIfLabelDoesNotExists` 下代理**所有未携带** `service.edgemesh.kubeedge.io/service-proxy-name` 标签的 Service；`FilterIfLabelExists` 模式下只代理**携带**该标签的 Service。同时两种模式都无条件排除 headless Service（其解析行为交由 DNS 侧处理）。这套机制使 EdgeProxy 能与 kube-proxy 在同一集群按服务粒度划分管辖权，具体共存策略与排障方法见 [混合代理：与 kube-proxy 共存及服务过滤机制](12-hun-he-dai-li-yu-kube-proxy-gong-cun-ji-fu-wu-guo-lu-ji-zhi)。

Sources: [server.go](pkg/proxy/server.go#L106-L124), [default.go](pkg/apis/config/defaults/default.go#L45-L46), [default.go](pkg/apis/config/defaults/default.go#L65-L66)

## SOCKS5 代理子系统

SOCKS5 子系统面向**显式代理**场景（典型用途是让远程开发者经节点代理访问其它节点上的服务，如 [SSH 代理隧道](15-ssh-dai-li-sui-dao-kua-jie-dian-yuan-cheng-deng-lu-yuan-li-yu-pei-zhi) 中所述），与透明劫持路径完全正交。协议实现精简但完整：握手阶段校验版本号 `0x05` 并要求客户端支持无认证方法 `0x00`；请求阶段解析 CONNECT 命令的地址类型（IPv4/IPv6/域名）；仅支持 `CmdConnect`，不支持 BIND/UDP ASSOCIATE。

Sources: [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L19-L54), [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L82-L177)

```mermaid
flowchart LR
    A["客户端<br/>（如 ssh ProxyCommand）"] -->|"SOCKS5 握手<br/>VER=0x05, 无认证"| B["Socks5Proxy 监听器<br/>默认端口 10800"]
    B --> C{"目标校验<br/>仅域名类型 + 非本节点名"}
    C -->|"通过"| D["getTargetIPByNodeName<br/>查询目标节点上<br/>edgemesh-agent Pod 的 PodIP"]
    D --> E["tunnel.Agent.GetProxyStream<br/>建立跨节点隧道流"]
    E --> F["回写 DefaultResponse<br/>ProxyConn 双向转发"]
    C -->|"拒绝"| G["记录警告并关闭连接"]
```

两个设计细节体现了工程权衡。其一，`HandleSocksProxy` 拒绝 IP 类型的目标地址（`AddressType != ATYPDomain`）以及目标节点名为本机的请求——前者是刻意的功能裁剪，后者避免本机回环流量误入隧道。其二，`getTargetIPByNodeName` 不直接使用节点 IP，而是查询目标节点上携带 `kubeedge=edgemesh-agent` 标签的 Pod 并取其 `PodIP` 作为隧道对端地址，代码注释说明了原因：用户可能修改 edgemesh-0 或 edgecore 的 IP 地址，直接依赖节点元数据可能失效。

Sources: [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L218-L248), [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L274-L291)

连接建立后，`proxyConnectToRemote` 组装 `tunnel.ProxyOptions`（协议固定为 tcp、目标节点名、节点 IP、端口）向隧道模块请求流，成功后先回写 10 字节的 `DefaultResponse` 完成 SOCKS5 应答（绑定地址字段填零），再进入与透明代理相同的 `ProxyConn` 双向拷贝。

Sources: [socks5_proxy.go](pkg/proxy/socks5_proxy.go#L250-L272)

## 配置参考

EdgeProxy 的全部行为由 `EdgeProxyConfig` 驱动，其中 `ListenInterface` 与 SOCKS5 的 `NodeName`/`Namespace` 属于运行时注入字段，用户无需（也不应）手动设置：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `enable` | `false` | EdgeProxy 模块总开关 |
| `listenInterface` | 运行时注入为 `edgemesh0` | 监听网口名，agent 启动时统一覆写 |
| `serviceFilterMode` | `FilterIfLabelDoesNotExists` | 服务过滤模式，控制与 kube-proxy 的管辖边界 |
| `socks5Proxy.enable` | `false` | SOCKS5 子系统开关 |
| `socks5Proxy.listenPort` | `10800` | SOCKS5 监听端口（绑定在网桥 IP 上） |
| `loadBalancer.consistentHash.*` | 见配置参考页 | 一致性哈希参数（分区数/复制因子/负载） |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L160-L192), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L94-L128)

透明代理服务器的内核级参数（iptables 同步周期 30s、最小同步间隔 1s、UDP 空闲超时 250ms、informer 重同步 15m）由 `NewDefaultKubeProxyConfiguration` 硬编码，未暴露为配置项——这符合 EdgeMesh "极轻量化、少配置" 的设计取向。

Sources: [server.go](pkg/proxy/server.go#L46-L60)

## 小结与阅读路径

EdgeProxy 的本质是一条两级流水线：**内核态 iptables 劫持**（按 Service 粒度将 ClusterIP 流量 DNAT 到网桥上的临时端口）+ **用户态转发引擎**（每 Service 独立 socket，经负载均衡器选择端点，按端点位置选择直连或隧道出站）。它复用 kube-proxy userspace 模式的成熟框架，仅在"出站连接如何建立"与"哪些服务归我管"两处做了边缘场景改造。

Sources: [server.go](pkg/proxy/server.go#L31-L44)

建议按以下路径继续深入：数据离开 EdgeProxy 后的选路策略见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)；跨节点流量的隧道建立、打洞与中继机制见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；流量进入 EdgeProxy 前的域名解析环节见 [服务发现：基于 CoreDNS 的节点级内置 DNS 服务器](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi)；完整配置项定义见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)。