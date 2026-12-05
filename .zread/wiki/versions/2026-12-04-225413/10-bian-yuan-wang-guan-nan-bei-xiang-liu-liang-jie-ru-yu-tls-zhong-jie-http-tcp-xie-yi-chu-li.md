边缘网关（EdgeGateway）是 EdgeMesh 中唯一以**独立进程**形态运行的数据面组件：它驻留在指定的边缘或云端节点上，将北向（外部客户端）的 HTTP/HTTPS/TCP 流量接入集群，依据 Istio `Gateway`/`VirtualService` API 完成协议解析、TLS 终结与路由决策，最终经由统一的负载均衡器将流量送达南向的 Service Endpoint（本节点直连或跨节点 P2P 隧道）。本文面向高级开发者，从进程编排、控制面 Informer 体系、数据面连接接纳循环、TLS 终结实现、HTTP/TCP 双协议处理器五个层面完整剖析其实现，所有结论均以仓库源码为证。

## 模块定位：为何网关是独立进程

edgemesh-agent 以 DaemonSet 单点部署于每个节点（详见 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue)），承担东西向流量；而南北向入口需要对**端口资源**和**部署位置**有排他性控制——网关必须以 `hostNetwork` 直接监听宿主机端口，且部署节点由用户显式指定。因此 EdgeGateway 被拆分为独立二进制 `edgemesh-gateway`，其进程内只注册两个 beehive 模块：`EdgeGateway` 与 `EdgeTunnel`（后者以纯客户端模式运行，用于跨节点转发）。

模块注册的清单在 `registerModules` 中一目了然：仅 `gateway.Register` 与 `tunnel.Register` 两项，不存在 DNS、Proxy、CNI 等模块。模块名常量 `EdgeGatewayModuleName = "EdgeGateway"` 定义于 defaults 包。

Sources: [server.go](cmd/edgemesh-gateway/app/server.go#L124-L134), [default.go](pkg/apis/config/defaults/default.go#L20-L24)

```mermaid
flowchart TB
    subgraph ext["北向：外部客户端"]
        C1["HTTP / HTTPS Client"]
        C2["TCP Client"]
    end

    subgraph node["网关节点（hostNetwork Pod）"]
        subgraph proc["edgemesh-gateway 进程"]
            subgraph ctrl["控制面"]
                GWI["Gateway Informer"]
                VSI["VirtualService Informer"]
                SI["Secret Informer"]
                CACHE["gateway/cache<br/>sync.Map × 2"]
                GWI --> CACHE
                VSI --> CACHE
                SI --> CACHE
            end
            subgraph dp["数据面"]
                SRV["Server（每 listenIP × 每 spec.servers 一个）"]
                TLSP["TLS 终结"]
                HP["HTTP Protocol"]
                TP["TCP Protocol"]
                SRV --> TLSP --> HP
                TLSP --> TP
            end
            LB["loadbalancer.LoadBalancer<br/>Caller = GatewayCaller"]
            TP --> LB
        end
        TUN["EdgeTunnel（ClientOnly 模式）"]
        LB -.->|"跨节点"| TUN
    end

    subgraph api["K8s / Istio API（边缘节点经 MetaServer 访问）"]
        RES["Gateway / VirtualService<br/>Secret / Service / Endpoints"]
    end

    subgraph south["南向：Service Endpoint"]
        EP1["本节点 Pod（net.Dial）"]
        EP2["跨节点 Pod（libp2p stream）"]
    end

    C1 --> SRV
    C2 --> SRV
    RES -.->|watch| ctrl
    CACHE -.->|证书与 VS 查询| SRV
    LB -->|"endpoint 同节点"| EP1
    TUN --> EP2
```

## 进程启动编排与节点身份去重

`edgemesh-gateway` 的启动序列由 `cmd/edgemesh-gateway/app/server.go` 的 `Run` 函数编排为五个阶段：`prepareRun`（准备运行环境）→ `NewClients`（构建 kube/istio 客户端）→ `registerModules`（注册 beehive 模块）→ `module.Initialize`（初始化）→ `core.Run`（启动全部模块）。入口 `main` 仅负责构建 cobra 命令并执行。

`prepareRun` 中有一个对高级开发者至关重要的细节：由于网关进程与 agent 可能共置于同一节点，二者都会基于 `NODE_NAME` 构建 libp2p PeerID，为避免身份冲突，网关强制在节点名后追加 `-gateway` 后缀，并同时写入 EdgeGatewayConfig 的 LoadBalancer 与 EdgeTunnelConfig。同时，EdgeTunnel 被强制设定为 `ClientMode`（`ClientOnly`），即网关只发起隧道连接而不充当中继服务端。

此外，若用户未显式指定 `Master`/`KubeConfig` 且运行模式为边缘模式，`prepareRun` 会依据 MetaServer 安全配置自动生成临时 kubeconfig 文件（`defaults.TempKubeConfigPath`），这是边缘节点上 client-go 正常工作的前提（边缘 Kube-API 通道详见 [边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao)）。

Sources: [gateway.go](cmd/edgemesh-gateway/gateway.go#L13-L24), [server.go](cmd/edgemesh-gateway/app/server.go#L86-L122), [server.go](cmd/edgemesh-gateway/app/server.go#L136-L178)

## 控制面：三路 Informer 驱动的 Server 生命周期

`EdgeGateway.Run` 同时启动三路共享 Informer，这是整个网关的声明式控制面：

| Informer | 监听对象 | 事件去向 | 用途 |
| --- | --- | --- | --- |
| kube Secret Informer | `v1.Secret` | `secretCache`（sync.Map） | TLS 证书热更新 |
| Istio Gateway Informer | `networking.v1alpha3.Gateway` | `serversByGateway` 映射 | 监听端口的增删改 |
| Istio VirtualService Informer | `networking.v1alpha3.VirtualService` | `virtualServiceCache`（sync.Map） | 连接期路由查询 |

三路 Informer 的 resync 周期统一为 `syncPeriod = 15 * time.Minute`（该值目前硬编码，源码中留有 TODO 从配置读取）。Gateway 对象的 Add/Update/Delete 事件直接映射为 `OnGatewayAdd`/`OnGatewayUpdate`/`OnGatewayDelete` 三个 Server 生命周期方法；Secret 与 VirtualService 事件则只写入缓存包，供数据面在**连接接纳时**实时查询，从而实现证书轮换与路由变更的即时生效——数据面不持有任何配置副本的本地解析逻辑。

`EdgeGateway` 核心结构体以 `serversByGateway map[string][]*Server`（键为 `namespace.name`）管理全部活跃 Server，并配互斥锁保护；负载均衡器以 `loadbalancer.New(...)` 创建后通过 `initLoadBalancer` 存入包级单例（`sync.Once` 保护），使 Protocol 对象能以全局变量 `internalLoadBalancer` 访问之。注意 `Run` 中会将 `loadBalancer.Config.Caller` 强制覆写为 `defaults.GatewayCaller`——同一 LB 代码库同时服务 ProxyCaller（agent 侧）与 GatewayCaller（网关侧）两类调用方。

Sources: [gateway.go](pkg/gateway/gateway.go#L20-L65), [gateway.go](pkg/gateway/gateway.go#L281-L331), [module.go](pkg/gateway/module.go#L21-L32), [module.go](pkg/gateway/module.go#L75-L103), [cache.go](pkg/gateway/cache/cache.go#L11-L74), [server.go](pkg/gateway/server.go#L19-L28), [default.go](pkg/apis/config/defaults/default.go#L48-L49)

**Gateway 事件处理的关键差异**：`OnGatewayAdd` 为 `listenIPs × spec.servers` 的笛卡尔积逐一创建 `NewServer`，端口被占用时仅告警并跳过（提示"可能旧 Pod 正在删除"）；而 `OnGatewayUpdate` 采用**先停旧、后启新**的阻塞式替换策略，端口占用时直接 `os.Exit(1)` 终止进程——这一不对称设计意味着网关配置的热更新失败是致命错误，依赖 Deployment 的重启策略兜底。`OnGatewayDelete` 逐一 `Stop()` 该 Gateway 名下所有 Server 并从映射中摘除。

Sources: [gateway.go](pkg/gateway/gateway.go#L67-L108), [gateway.go](pkg/gateway/gateway.go#L110-L161), [gateway.go](pkg/gateway/gateway.go#L163-L180)

## 监听地址决策：NIC / IncludeIP / ExcludeIP 三级过滤

网关启动时通过 `GetIPsNeedListen` 计算最终监听 IP 列表，算法为三级流水线：

1. **NIC 网卡筛选**：`nic` 为空或 `*` 时枚举全部网卡 IP（`GetAllIPs`）；否则按逗号分隔的网卡名逐个解析（`GetIPsByName`），且仅保留 IPv4 地址（通过 `netutil.IPv4Mask` 掩码长度判断）。
2. **IncludeIP 白名单**：支持精确 IP 与 CIDR 网段两种形态（`getIPAndSegment` 按 `/` 拆分），空或 `*` 表示全保留。
3. **ExcludeIP 黑名单**：同样支持 IP 与网段，从白名单结果中剔除。

`GetIPsNeedListen` 的签名直接接收 `*v1alpha1.EdgeGatewayConfig`，三个配置字段 `NIC`/`IncludeIP`/`ExcludeIP` 的默认值均为 `"*"`，由 `NewDefaultEdgeMeshGatewayConfig` 统一供给。最终每个监听 IP 都会与 Gateway 的每个 server 端口组合出一个独立 TCP Listener——这意味着多 IP 节点上同一业务端口会存在多个并行 `net.TCPListener` 实例。

Sources: [util.go](pkg/gateway/util.go#L14-L65), [util.go](pkg/gateway/util.go#L67-L108), [util.go](pkg/gateway/util.go#L110-L194), [types.go](pkg/apis/config/v1alpha1/types.go#L222-L241), [default.go](pkg/apis/config/v1alpha1/default.go#L142-L164)

## 数据面入口：Server 与连接接纳循环

`Server` 是网关数据面的最小调度单元，每个实例持有一个 `net.TCPListener`、一个停止信道与 WaitGroup；`NewServer` 在完成 `net.ListenTCP` 后立即异步进入 `serve` 循环。`ServerOptions` 承载了从 Istio Gateway spec 提炼的全部路由要素：`GwName`/`Namespace`/`Hosts`/`Protocol` 为 ingress 四要素，`CredentialName`/`MinVersion`/`MaxVersion`/`CipherSuites` 为 TLS 五要素（仅当 `s.Tls.CredentialName` 非空时填充）。

`serve` 循环的结构极为紧凑，是理解整个数据面的关键：

```mermaid
flowchart TD
    A["listener.Accept()"] --> B{"CredentialName 非空?"}
    B -->|是| C["从 secretCache 读取证书<br/>tls.X509KeyPair 构建 tls.Config<br/>conn = tls.Server(conn)"]
    B -->|否| D
    C --> D["newProto(conn) 协议分发"]
    D --> E["go proto.Process()"]
    E --> A
```

任何一步失败（secret 缺失、证书解析失败、无匹配 VirtualService、协议不支持）都会直接关闭连接并继续 Accept，保证单个坏连接不影响整体服务。错误分类借助 `netutil.IsClosedError` 等后缀匹配工具函数静默正常的关闭噪音。

Sources: [server.go](pkg/gateway/server.go#L30-L70), [server.go](pkg/gateway/server.go#L72-L155), [errors.go](pkg/util/net/errors.go#L10-L24)

## TLS 终结：证书加载、mTLS 与参数映射

TLS 终结完全由 Istio Gateway 的 `tls` 配置块驱动，实现集中在三个位置：

**第一，证书来源**。`serve` 循环中按 `namespace.credentialName` 键从 `secretCache` 取出 K8s Secret，`getTLSCertAndKey` 强制校验 Secret 类型必须为 `kubernetes.io/tls`，并提取 `tls.crt`/`tls.key`；若额外存在 `ca.crt`，则启用**双向 TLS**——将 CA 池挂载到 `tls.Config.ClientCAs` 并设置 `ClientAuth = tls.RequireAndVerifyClientCert`。这意味着客户端证书校验能力由"Secret 中是否附带 ca.crt"这一数据形态隐式决定，无需额外开关。示例 `hostname-lb-random-gateway-tls.yaml` 中 `mode: MUTUAL` 即对应此路径（注意：代码并未读取 Istio 的 `mode` 字段，mTLS 与否完全取决于 ca.crt 是否存在）。

**第二，参数转换**。Istio 的 TLS 语义映射到 Go 标准库由两张查表完成：`tlsVersionMaps` 将 `TLSV1_0`~`TLSV1_3` 映射为 `tls.VersionTLSxx` 常量（未识别值回退到 TLS 1.0）；`tlsCipherSuitesMaps` 覆盖 TLS 1.0–1.2 的 22 个套件名与 TLS 1.3 的 3 个套件名，并保留两个旧式 CHACHA20 名称的向后兼容别名。未知套件名被静默丢弃而非报错。

**第三，生效时机**。证书在**每次 Accept 时**从缓存重新读取并解析——没有启动期一次性加载，也没有会话票据缓存。这保证了 `kubectl create secret tls` 或更新 Secret 后新连接立即使用新证书（Secret Informer 同步缓存），代价是每连接一次 X509 解析开销。

| Istio Gateway TLS 字段 | 处理函数 | Go `tls.Config` 落点 | 缺省/回退行为 |
| --- | --- | --- | --- |
| `credentialName` | `ServerOptions.CredentialName` | 证书来源 Secret 键 | 为空则纯 TCP 透传 |
| `minProtocolVersion` | `transformTLSVersion` | `MinVersion` | 未识别回退 TLS 1.0 |
| `maxProtocolVersion` | `transformTLSVersion` | `MaxVersion` | 未识别回退 TLS 1.0 |
| `cipherSuites[]` | `transformTLSCipherSuites` | `CipherSuites` | 未知项静默丢弃 |
| Secret 中的 `ca.crt` | `getTLSCertAndKey` | `ClientCAs` + `RequireAndVerifyClientCert` | 无 ca.crt 则单向 TLS |

Sources: [tls.go](pkg/gateway/tls.go#L11-L54), [tls.go](pkg/gateway/tls.go#L56-L93), [server.go](pkg/gateway/server.go#L90-L141), [hostname-lb-random-gateway-tls.yaml](examples/hostname-lb-random-gateway-tls.yaml#L46-L75)

## 协议分发：newProto 与 Protocol 接口

`Protocol` 是只含 `Process()` 方法的最小接口，`HTTP` 与 `TCP` 是仅有的两个实现。分发逻辑 `newProto` 遵循两条规则：

**规则一：VirtualService 绑定匹配**。遍历 `virtualServiceCache`，筛选同时满足 `vs.Spec.Gateways[0] == GwName` **且** `reflect.DeepEqual(vs.Spec.Hosts, srv.options.Hosts)` 的 VS。这里有两个对高级开发者重要的约束：其一，仅检查 Gateways 列表的**第一个**元素，VS 同时绑定多个 Gateway 时可能漏配；其二，要求 VS 的 hosts 列表与 Gateway server 的 hosts 列表**完全相等**（非子集匹配），这是Istio 原版语义的简化实现。

**规则二：协议分支**。`HTTP`/`HTTPS` 协议端口取第一个匹配 VS 构造 `HTTP` Protocol（路由延迟到每个请求动态决策）；`TCP` 协议端口则进一步要求 VS 恰好只有一条 tcp 路由且该路由只有一个 destination（`len(vs.Spec.Tcp) == 1 && len(vs.Spec.Tcp[0].Route) == 1`），在**分发期**即固定 `SvcNamespace`/`SvcName`/`SvcPort` 三元组。其余协议（如 UDP、GRPC）直接拒绝，egress 方向流量一律不支持——EdgeGateway 是纯 ingress 网关。

| 维度 | HTTP/HTTPS Server | TCP Server |
| --- | --- | --- |
| 协议字段取值 | `HTTP` / `HTTPS` | `TCP` |
| VS 匹配附加约束 | 绑定 Gateway 且 hosts 完全一致 | 同左，且 tcp 路由数 == 1、destination 数 == 1 |
| 后端服务决策时机 | **每请求**动态路由（checkHost + uriMatch） | **分发期**固定（VS 解析即确定） |
| 转发实现 | 解析后降级为 TCP passthrough | 原生双向字节拷贝 |
| 负载均衡触发粒度 | 每 HTTP 请求一次 | 每连接一次 |

Sources: [protocol.go](pkg/gateway/protocol.go#L1-L7), [server.go](pkg/gateway/server.go#L157-L200)

## HTTP 协议处理器：Host 校验、URI 路由与降级透传

`HTTP.Process` 以 `http.ReadRequest(bufio.NewReader(p.Conn))` 循环读取请求，天然支持 HTTP/1.1 keep-alive：同一连接上的多个请求逐一处理，任一读取/校验/路由错误即关闭连接退出循环。每个请求经过两道关卡：

**Host 白名单校验（checkHost）**。放行条件按序判定：VS hosts 含 `*` 通配则全放行；请求 host 去除端口后（`strings.Split(requestHost, ":")` 取首段）若为合法 IP 地址则放行（支持 IP 直连访问，这是 `curl 192.168.0.211:23333` 类用例的前提）；否则要求 host 精确命中 hosts 列表中的某一项。注意校验是**精确字符串相等**，不支持 Istio 的通配子域（如 `*.foo.com`）语义。

**URI 路由（route + uriMatch）**。遍历 VS 的全部 http 路由规则，`uriMatch` 支持 Istio `StringMatch` 的三种形态：`exact` 全等、`prefix` 前缀（双方先做左斜杠归一化，根路径 `/` 特判跳过归一化）、`regex` 正则（`regexp.Compile` 后全串匹配）。首个命中的路由即把 `Route[0].Destination.Host/Port.Number` 写入 Protocol 的 `SvcName`/`SvcNamespace`/`SvcPort`，实现 per-request 的后端切换——同一端口可依据 `/who`、`/api` 等前缀路由到不同 Service。

**降级透传**。路由决策完成后，HTTP Protocol 并不自行代理，而是构造 `TCP{UpgradeReq: req}` 并同步调用其 `Process()`。这里隐藏着一个精巧的字节级问题：`http.ReadRequest` 已经**消费**了连接中的请求字节，直接做透明双向拷贝会丢失请求报文，因此 `UpgradeReq` 携带解析后的 `*http.Request`，由负载均衡器在拨号成功后经 `HTTPRequestToBytes` 重新序列化写入后端连接（见下节）。这也解释了为何 `TCP` 结构体需要一个看似多余的 `UpgradeReq *http.Request` 字段——它是 HTTP 降级复用 TCP 通道的字节补偿机制。

Sources: [http.go](pkg/gateway/http.go#L18-L75), [http.go](pkg/gateway/http.go#L77-L106), [http.go](pkg/gateway/http.go#L108-L124), [http.go](pkg/gateway/http.go#L126-L173)

路由匹配与 Host 校验的行为由单元测试锚定：`TestUriMatch` 覆盖根路径、前缀包含、正则等用例；`TestCheckHost` 系统性验证了带端口 host、IP 直连、`*` 通配与域名不在白名单等场景。

Sources: [http_test.go](pkg/gateway/http_test.go#L10-L30), [http_test.go](pkg/gateway/http_test.go#L32-L68)

## TCP 协议处理器：与负载均衡器的转发闭环

`TCP.Process` 是所有流量的最终汇聚点（HTTP 亦降级至此），其流程为一次标准的"服务定位 → 端点拨号 → 双向泵"三段式：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant T as TCP.Process
    participant LB as LoadBalancer
    participant E as Endpoint

    C->>T: TCP 连接（可能已 TLS 终结）
    T->>LB: GetServicePortName(svcName, svcPort)
    LB-->>T: proxy.ServicePortName
    T->>LB: TryConnectEndpoints(svcPort, srcAddr, "tcp", conn, req)
    LB->>E: dialEndpoint：同节点 net.Dial / 跨节点 libp2p stream
    E-->>LB: outConn
    alt UpgradeReq 非空（HTTP 降级）
        LB->>E: HTTPRequestToBytes(req) 回写请求字节
    end
    T->>T: go netutil.ProxyConn(in, out)
    E-->>C: 响应数据经双向 io.Copy 透传
```

首先 `GetServicePortName` 在 LB 的 `serviceMap` 中按 `namespace/name + 端口号` 定位 `proxy.ServicePortName`——该映射由 LB 自身的 Service/Endpoints Informer 维护（策略体系详见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)）。随后 `TryConnectEndpoints` 按预设超时序列轮询：`nextEndpointWithConn` 执行策略选点（此时 `UpgradeReq` 参与一致性哈希的输入计算），`dialEndpoint` 执行双路拨号——端点在本节点或无节点归属时走 `net.Dial` 原生 TCP；跨节点时经 `tunnel.Agent.GetProxyStream` 建立 libp2p 代理流（隧道机制详见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)）。最终 `netutil.ProxyConn` 以两个 goroutine 对 `io.Copy` 双向泵数据，任一方向结束即关闭两端连接。

Sources: [tcp.go](pkg/gateway/tcp.go#L13-L44), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L901-L936), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L938-L968), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L1029-L1039), [conn.go](pkg/util/net/conn.go#L16-L55)

## 配置参考：EdgeGatewayConfig 全字段

网关模块自身配置面极窄，全部字段如下（默认值由 `NewDefaultEdgeMeshGatewayConfig` 提供；整网关进程级配置含 `KubeAPIConfig` 与 `EdgeTunnelConfig`，详见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi) 与 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)）：

| 字段 | 默认值 | 语义 |
| --- | --- | --- |
| `enable` | `false` | 是否启用 EdgeGateway 模块 |
| `nic` | `"*"` | 监听网卡，空或 `*` 为全部，多值逗号分隔如 `"lo,eth0"` |
| `includeIP` | `"*"` | 监听 IP 白名单，支持 CIDR 网段 |
| `excludeIP` | `"*"` | 监听 IP 黑名单，支持 CIDR 网段 |
| `loadBalancer` | RANDOM 等经 DR 配置 | LB 策略配置，`Caller` 由代码强制置为 `GatewayCaller` |

边缘模式下的自动预配置（`preConfigGateway`）仅调整一项：`ContentType` 强制为 `application/json`（protobuf 在边缘 MetaServer 通道不可用）。生产部署的 ConfigMap 中通常只需显式开启 `edgeGateway.enable` 与 `edgeTunnel.enable` 并配置 relayNodes。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L222-L254), [default.go](pkg/apis/config/v1alpha1/default.go#L142-L164), [default.go](pkg/apis/config/v1alpha1/default.go#L198-L206), [04-configmap.yaml](build/gateway/resources/04-configmap.yaml#L10-L24)

## 部署形态与流量接入验证

网关 Deployment 清单的三个硬性约束决定了其运行形态：`hostNetwork: true`（直接占用宿主机端口，配合 Gateway spec 中的端口号如 23333）、`nodeName: <your node name>`（固定调度节点，网关不是 DaemonSet 而是单副本 Deployment）、`NODE_NAME` 环境变量注入（libp2p 身份与 LB 节点名来源）。容器以 privileged 运行。

用户侧的使用完全遵循 Istio Gateway API 语义，一个最小 HTTP 网关由三件套构成：`Gateway`（声明监听端口与协议，`selector: kubeedge: edgemesh-gateway` 标识由 EdgeMesh 接管）、`DestinationRule`（声明 LB 策略）、`VirtualService`（声明 gateway 绑定、hosts 与 http 路由）。Host 校验与 URI 路由的差异化行为可通过两个示例对照观察：`hostname-lb-random-gateway.yaml` 使用 `hosts: ['*']` + `prefix: /` 接受任意 Host 的全部路径；`hostname-lb-random-gateway-route.yaml` 则要求 Host 为 `hostname.org` 且仅 `/who` 前缀命中路由。HTTPS 用例需先 `kubectl create secret tls gw-secret` 再在 Gateway 中绑定 `credentialName`，客户端以 `curl -k --cert/--key` 完成 mTLS 验证。

Sources: [05-deployment.yaml](build/gateway/resources/05-deployment.yaml#L14-L48), [hostname-lb-random-gateway.yaml](examples/hostname-lb-random-gateway.yaml#L46-L89), [hostname-lb-random-gateway-route.yaml](examples/hostname-lb-random-gateway-route.yaml#L46-L89), [edge-gateway.md](docs/guide/edge-gateway.md#L37-L99)

## 设计权衡与已知局限

从代码痕迹出发，以下权衡值得高级使用者在生产化前审慎评估：

**一致性约束**：VS 匹配仅取 `Gateways[0]` 且 hosts 要求 `DeepEqual` 完全相等（server.go L164-165），多 Gateway 绑定或 hosts 子集声明均不生效；TCP 端口强制单路由单 destination，无法做 TCP 层的多后端路由决策。

**HTTP 每请求新建后端连接**：HTTP 降级路径中每个请求独立执行 `TryConnectEndpoints`，无后端连接池——这在高 QPS 场景引入额外的握手延迟，但也换来了 per-request 负载均衡与 per-request 路由的简单正确性。

**热更新失败即进程退出**：`OnGatewayUpdate` 遇端口占用执行 `os.Exit(1)`，而 `OnGatewayAdd` 仅告警跳过，两者不对称源于"旧 Pod 删除中"场景在启动期可等待、在更新期不可等待的判断。

**无优雅关停**：`Shutdown` 方法为空实现并留有 TODO，Gateway 更新时的旧 Server `Stop()` 属阻塞式硬关断，存量连接可能被瞬时切断。

**同步Period硬编码**：三路 Informer 的 15 分钟 resync 与 LB 的 syncPeriod 均不可配置（module.go L89 留有 TODO）。

Sources: [server.go](pkg/gateway/server.go#L157-L200), [module.go](pkg/gateway/module.go#L61-L63), [module.go](pkg/gateway/module.go#L89), [gateway.go](pkg/gateway/gateway.go#L96-L99), [gateway.go](pkg/gateway/gateway.go#L148-L153)

## 下一步阅读

理解了网关的协议处理与转发闭环后，建议按以下路径继续深入：负载均衡器如何依据 DestinationRule 选点，请阅读 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)；跨节点 `dialEndpoint` 依赖的 libp2p 隧道细节，请阅读 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；网关流量的端到端验证方法，可参考 [功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li) 与官方指南 [docs/guide/edge-gateway.md](docs/guide/edge-gateway.md#L1-L100)。