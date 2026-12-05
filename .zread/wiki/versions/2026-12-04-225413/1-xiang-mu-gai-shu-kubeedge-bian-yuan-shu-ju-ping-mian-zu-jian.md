本页是整个 EdgeMesh 知识库的起点，面向初次接触该项目的开发者。阅读完本页，你将建立三个层面的整体认知：**EdgeMesh 是什么、为什么存在**（定位与价值）；**它由哪些程序与模块组成**（架构与代码组织）；以及**接下来应该按什么顺序深入学习**（阅读路径）。后续所有深度章节都以本页建立的框架为锚点展开。

## EdgeMesh 是什么：KubeEdge 集群的数据面组件

EdgeMesh 是 [KubeEdge](https://github.com/kubeedge/kubeedge) 集群的**数据面组件**，为应用程序提供简单的服务发现与流量代理功能，从而屏蔽边缘场景下复杂的网络结构。用 Kubernetes 的术语来说：控制面（编排、调度、元数据管理）由 K8s/KubeEdge 负责，而"流量到底如何到达目标 Pod"这一层就由 EdgeMesh 接管——它的角色近似于云端集群中 CoreDNS + kube-proxy + CNI 的合体，但专为边缘环境重新设计。项目以 Go 语言实现（`go.mod` 声明 `go 1.19`），模块路径为 `github.com/kubeedge/edgemesh`，版本随 KubeEdge 主仓库统一发布。

Sources: [README_zh.md](README_zh.md#L10-L14), [go.mod](go.mod#L1-L3), [README_zh.md](README_zh.md#L156-L158)

值得初学者注意的一点是：尽管 EdgeMesh 属于 KubeEdge 生态，**它并不强依赖 KubeEdge，仅与标准 Kubernetes API 交互**（最低要求 KubeEdge >= v1.7.0）。这意味着它既能运行在完整的 KubeEdge 集群上，也能运行在普通 Kubernetes 集群中——只是借助 KubeEdge 的"边缘 Kube-API 端点（metaServer）"能力，边缘节点可以在离线/弱网环境下继续获取元数据。

Sources: [docs/zh/guide/README.md](docs/zh/guide/README.md#L7-L13)

## 为什么需要 EdgeMesh：边缘网络的困境与解题思路

理解 EdgeMesh 的设计动机，需要先看清边缘场景与传统云上集群的本质差异：**网络拓扑复杂，不同区域的边缘节点往往网络不互通**，应用之间的流量互通成为难题。在云端集群里，一个 Service 的跨节点访问由内核态的 kube-proxy iptables/IPVS 规则和 CNI 的 overlay 网络轻松解决；但在边缘，这套假设全部失效——节点可能位于不同局域网、没有公网 IP、边云链路时断时续。

Sources: [README_zh.md](README_zh.md#L16-L18)

EdgeMesh 给出的答案是**一个 Agent 替代一整套组件**。下表对比了两种方案的部署形态：

| 对比维度 | 传统云端方案 | EdgeMesh 方案 |
| --- | --- | --- |
| 服务发现 | 集群级 CoreDNS | 节点级内置 DNS 服务器（每节点自带） |
| 流量转发 | 内核态 kube-proxy | 用户态代理（iptables 只负责劫持） |
| 跨节点组网 | CNI overlay 网络 | LibP2P P2P 隧道（直连打洞 + 中继转发） |
| 元数据来源 | 直接访问 apiserver | KubeEdge 边云通道（离线可用） |
| 每节点部署物 | CoreDNS + kube-proxy + CNI 多组件 | **有且仅有一个 edgemesh-agent** |

对用户的实际价值可以概括为两条：一是**具备跨越不同局域网的边到边 / 边到云 / 云到边应用互访能力**；二是**无需部署 CoreDNS + Kube-Proxy + CNI 这一整套组件**，只需在每个节点部署一个 Agent 即可达成目标。

Sources: [README_zh.md](README_zh.md#L35-L38)

## 三大设计优势：高可用、高可靠、极致轻量化

EdgeMesh 针对边缘场景的三大约束（资源有限、边云网络不稳定、网络结构复杂）给出了三个对应的设计支柱。

**高可用性**：利用 LibP2P 打通边缘节点间的网络，并将节点间通信细分为两类——**局域网内直接通信；跨局域网时，打洞成功则 Agent 间建立直连隧道，失败则自动通过中继节点转发流量**。这条"能直连就直连，不能直连就走中继"的降级路径是保证任意网络环境下可达性的关键。

**高可靠性（离线场景）**：元数据通过 KubeEdge 边云通道下发，**无需访问云端 apiserver**；同时 EdgeMesh 内部集成了轻量的**节点级 DNS 服务器**，服务发现不依赖云端 CoreDNS。二者叠加，使得边缘节点在断网状态下依然能完成域名解析与流量转发。

**极致轻量化**：每个边缘节点有且仅有一个 Agent，以单进程承载 DNS、代理、隧道等全部数据面职责，最大程度节省边缘资源。

Sources: [README_zh.md](README_zh.md#L20-L33)

## 核心功能一览

EdgeMesh 当前提供的功能域及其实现度如下表所示（`✓` 表示当前版本已支持，`✓(beta)` 表示已支持但处于 beta 阶段）：

| 功能域 | 子功能 | 实现度 |
| --- | --- | --- |
| 服务发现 | 节点级 DNS 解析 | ✓ |
| 流量治理 | HTTP / TCP / WebSocket / HTTPS / UDP | ✓ |
| 负载均衡 | 随机 / 轮询 / 会话保持 | ✓ |
| 边缘网关 | 外部访问 / 多网卡监听 | ✓ |
| 跨子网通信 | 跨边云通信 / 跨局域网边边通信 | ✓ |
| 边缘 CNI | 跨子网 Pod 通信 | ✓ (beta) |

Sources: [README_zh.md](README_zh.md#L40-L110)

每个功能域在本知识库中都有专属章节深入剖析，例如负载均衡的 Istio DestinationRule 策略体系见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)，跨子网隧道的打洞与中继细节见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)。

## 架构总览：单进程 Agent 与模块协同

自 **v1.12.0 起，原 edgemesh-server 的能力被合并进 edgemesh-agent 的 tunnel 模块**：具备中继能力的 Agent 会自动成为中继服务器，为其他节点提供协助打洞与中继转发功能——这直接催生了"每节点单 Agent"的极简部署形态。edgemesh-agent 的五个核心组件为：**Proxier**（配置 iptables 规则，把请求拦截到进程内）、**DNS**（内置解析器，将服务域名解析为集群 IP）、**LoadBalancer**（按策略将请求转发到后端实例）、**Controller**（从 K8s/KubeEdge apiserver 获取 Service、Endpoints、Pod 元数据）、**Tunnel**（基于 LibP2P 的自动中继、MDNS 与打洞，提供跨子网通信）。

Sources: [README_zh.md](README_zh.md#L119-L131)

下面的 Mermaid 图展示了一个请求从 Pod 发出到跨节点到达后端的完整数据通路，以及元数据的下行通道（前置概念：每个边缘节点运行一个 edgemesh-agent，节点 B 的 Agent 因具备中继能力而自动承担中继角色）：

```mermaid
flowchart LR
    subgraph Cloud["云端"]
        KS["Kubernetes / KubeEdge CloudCore"]
    end

    subgraph EdgeA["边缘节点 A"]
        direction TB
        PodA["应用 Pod"]
        subgraph AgentA["edgemesh-agent"]
            DNSA["EdgeDNS<br/>域名解析"]
            ProxyA["EdgeProxy<br/>iptables 劫持 + 用户态转发"]
            TLA["EdgeTunnel"]
        end
    end

    subgraph EdgeB["边缘节点 B（中继节点）"]
        direction TB
        PodB["后端应用 Pod"]
        TLB["EdgeTunnel<br/>(自动中继)"]
    end

    KS -- "metaServer 元数据通道" --> AgentA
    PodA -- "1 DNS 解析出 ClusterIP" --> DNSA
    PodA -- "2 iptables 拦截流量" --> ProxyA
    ProxyA -- "3 负载均衡选路后进隧道" --> TLA
    TLA <-. "P2P 直连 或 中继转发" .-> TLB
    TLB -- "4 转发至目标后端" --> PodB
```

## 三个可执行程序：Agent、Gateway 与 CNI

`cmd/` 目录下有三个入口，对应三个可执行二进制，各自的定位与内置模块如下：

| 可执行程序 | 定位 | 运行时注册的模块 | 入口文件 |
| --- | --- | --- | --- |
| edgemesh-agent | 数据面核心组件，每节点一个 | EdgeDNS、EdgeProxy、EdgeTunnel、EdgeCNI | `cmd/edgemesh-agent/agent.go` |
| edgemesh-gateway | 南北向流量入口网关 | EdgeGateway、EdgeTunnel | `cmd/edgemesh-gateway/gateway.go` |
| edgemesh-cni | CNI 插件二进制（处理 ADD/DEL） | 不走模块注册，直接实现 CNI 插件接口 | `cmd/edgemesh-cni/main.go` |

**edgemesh-agent** 自述为"the data plane component of EdgeMesh"，其 `registerModules` 函数依次注册 `dns`、`proxy`、`tunnel`、`cni` 四个模块——这正是上表四项能力的代码出处。启动流程为：`prepareRun` 准备环境（创建网桥设备 `edgemesh0`、读取 `NODE_NAME`/`NAMESPACE` 环境变量、设置隧道为 ServerAndClient 模式）→ 构建 API 客户端 → 注册模块 → 启动。

Sources: [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L34-L43), [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L128-L143), [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L172-L198), [cmd/edgemesh-agent/agent.go](cmd/edgemesh-agent/agent.go#L13-L24)

**edgemesh-gateway** 自述为"the ingress gateway component of EdgeMesh"，只注册 `gateway` 与 `tunnel` 两个模块，且隧道模式为纯客户端（ClientOnly）。一个关键细节：为避免同一节点上 Agent 与 Gateway 在 P2P 网络中产生相同的 peer ID，Gateway 会自动在节点名后追加 `-gateway` 后缀（如 `ke-edge1-gateway`）。

Sources: [cmd/edgemesh-gateway/app/server.go](cmd/edgemesh-gateway/app/server.go#L33-L35), [cmd/edgemesh-gateway/app/server.go](cmd/edgemesh-gateway/app/server.go#L125-L134), [cmd/edgemesh-gateway/app/server.go](cmd/edgemesh-gateway/app/server.go#L163-L176)

**edgemesh-cni** 是一个符合 CNI 规范的插件二进制，通过 `skel.PluginMain(cmd.Add, nil, cmd.Del, ...)` 注册 ADD 与 DEL 两个回调，由容器运行时在创建/销毁 Pod 时调用，负责跨子网 Pod 网络的接入。

Sources: [cmd/edgemesh-cni/main.go](cmd/edgemesh-cni/main.go#L14-L16)

## 模块化插件体系：基于 Beehive 的模块框架

EdgeMesh 借用了 KubeEdge 的 **Beehive** 模块框架来实现进程内的插件化组织。`pkg/apis/module` 中定义了统一接口：每个模块需实现 Beehive 的 `core.Module`（提供 `Name()`、`Group()`、`Enable()`、`Start()`）并额外提供 `Shutdown()`；全局注册表通过 `Initialize` 缓存已注册模块，`Shutdown` 则并发关闭所有模块。这种设计的直接收益是：**同一套模块代码可以被不同二进制按需组合**（Agent 组合四个模块，Gateway 只组合两个）。

Sources: [pkg/apis/module/module.go](pkg/apis/module/module.go#L12-L41), [pkg/dns/module.go](pkg/dns/module.go#L12-L40)

五个模块的命名与职责如下表（模块名常量统一定义在 `pkg/apis/config/defaults` 中）：

| 模块名 | 所在二进制 | 职责概述 |
| --- | --- | --- |
| EdgeDNS | edgemesh-agent | 节点级 DNS 解析器，"a node-level dns resolver" |
| EdgeProxy | edgemesh-agent | "traffic proxy"，流量劫持、用户态转发与负载均衡 |
| EdgeTunnel | agent / gateway | "solving cross subset communication"，LibP2P 隧道（打洞、中继） |
| EdgeGateway | edgemesh-gateway | 南北向 HTTP/TCP/TLS 网关接入 |
| EdgeCNI | edgemesh-agent | TUN 设备封装，跨子网 Pod 通信 |

Sources: [pkg/apis/config/defaults/default.go](pkg/apis/config/defaults/default.go#L20-L24), [pkg/dns/module.go](pkg/dns/module.go#L12-L15), [pkg/proxy/module.go](pkg/proxy/module.go#L15-L20), [pkg/tunnel/module.go](pkg/tunnel/module.go#L31-L48)

从代码视角，Agent 的启动是一个清晰的五步流水线，可用下图概括（Gateway 流程同构，仅模块集合不同）：

```mermaid
flowchart TB
    A["Run(cfg)<br/>edgemesh-agent 启动"] --> B["prepareRun<br/>创建 edgemesh0 网桥<br/>读取 NODE_NAME / NAMESPACE"]
    B --> C["clients.NewClients<br/>构建 kubeClient + istioClient"]
    C --> D["registerModules<br/>dns / proxy / tunnel / cni"]
    D --> E["module.Initialize<br/>缓存已注册模块"]
    E --> F["core.Run<br/>并行启动全部模块"]
    F -. "进程退出时" .-> G["module.Shutdown<br/>并发关闭全部模块"]
```

Sources: [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L89-L125)

## 元数据从哪里来：三种运行模式

EdgeProxy、EdgeDNS 等模块需要 Service/Endpoints/Pod 元数据才能工作，而获取元数据的途径由 `KubeAPIConfig.Mode` 决定。代码中定义了三种运行模式：**EdgeMode**（部署在边缘节点，默认通过 KubeEdge EdgeCore 的 metaServer 获取元数据，地址默认 `127.0.0.1:10550`）、**CloudMode**（部署在云端节点，直接访问标准 apiserver）、**ManualMode**（用户显式配置 Master 地址或 KubeConfig 文件时自动进入）。

Sources: [pkg/apis/config/defaults/default.go](pkg/apis/config/defaults/default.go#L32-L40), [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L150-L170)

在 EdgeMode 下，Agent 会自动生成一份本地 kubeConfig 文件供 client-go 使用；随后 `clients.NewClients` 基于这份配置**同时构建两个客户端**：标准 Kubernetes 的 `kubeClient`（获取 Service/Endpoints/Pod）与 Istio 的 `istioClient`（获取 DestinationRule，用于驱动负载均衡策略）。这一步解释了为什么 `go.mod` 中会同时出现 `k8s.io/client-go` 与 `istio.io/client-go` 两组依赖。

Sources: [cmd/edgemesh-agent/app/server.go](cmd/edgemesh-agent/app/server.go#L160-L170), [pkg/clients/kube.go](pkg/clients/kube.go#L15-L48), [pkg/clients/kube.go](pkg/clients/kube.go#L31-L33)

## 关键技术依赖图谱

初学者阅读源码前，建议先对核心依赖建立"责任地图"——每个第三方库对应 EdgeMesh 的一项核心能力：

| 依赖库 | 版本 | 在项目中承担的职责 |
| --- | --- | --- |
| `github.com/kubeedge/beehive` | 随 KubeEdge 引入 | 模块化框架：模块注册、生命周期管理 |
| `github.com/libp2p/go-libp2p`（含 kad-dht） | v0.28.2 / v0.21.0 | P2P 隧道：打洞、自动中继、mDNS/DHT 节点发现 |
| `github.com/coredns/coredns` | v1.8.0 | 内置节点级 DNS 服务器的实现基础 |
| `istio.io/client-go` + `istio.io/api` | v1.12.3 | 读取 DestinationRule，驱动负载均衡策略 |
| `k8s.io/client-go` / `k8s.io/api` | v0.23.1 | 与 apiserver/metaServer 交互，获取元数据 |
| `github.com/songgao/water` | — | 创建 TUN 虚拟网络设备（EdgeCNI 使用） |
| `github.com/containernetworking/cni` | v0.8.1 | CNI 插件规范接口 |
| `github.com/vishvananda/netlink` | — | 网桥/路由等 Linux 网络配置 |

Sources: [go.mod](go.mod#L3-L40)

## 仓库结构导览

结合前文内容，源码树的骨架可以这样映射到职责（省略了文档、CI 与示例细节）：

```
edgemesh/
├── cmd/                      # 三个可执行入口
│   ├── edgemesh-agent/       # 数据面 Agent（注册 dns/proxy/tunnel/cni）
│   ├── edgemesh-gateway/     # 南北向网关（注册 gateway/tunnel）
│   └── edgemesh-cni/         # CNI 插件二进制（Add/Del 回调）
├── pkg/                      # 核心实现，按模块分包
│   ├── apis/
│   │   ├── config/v1alpha1/  # 配置类型定义与校验
│   │   ├── config/defaults/  # 模块名、默认端口/设备等常量
│   │   └── module/           # 模块注册表框架
│   ├── clients/kube.go       # kubeClient + istioClient 构建
│   ├── dns/                  # EdgeDNS：节点级 DNS
│   ├── proxy/                # EdgeProxy：劫持与用户态转发
│   ├── loadbalancer/         # 负载均衡策略（供 proxy/gateway 复用）
│   ├── tunnel/               # EdgeTunnel：LibP2P 隧道
│   ├── gateway/              # EdgeGateway：HTTP/TCP/TLS 网关
│   ├── cni/                  # EdgeCNI：TUN 封装与跨子网 Pod 通信
│   ├── profile/              # pprof 性能剖析入口
│   └── util/                 # 网络与通用工具
├── build/                    # Dockerfile、CRDs、Helm Charts
├── examples/                 # 负载均衡/网关/测试用例 YAML
├── hack/                     # 构建、交叉编译与 lint 脚本
├── docs/                     # VuePress 文档站（中英文）
└── tests/                    # e2e、负载均衡压测
```

其中 `pkg/loadbalancer` 作为独立包存在，说明负载均衡能力并非 Proxy 独占——Gateway 的 `EdgeGatewayConfig` 中同样嵌入了 `LoadBalancer` 配置，两个调用方分别以 `ProxyCaller` 与 `GatewayCaller` 身份复用同一套策略体系。

Sources: [pkg/apis/config/defaults/default.go](pkg/apis/config/defaults/default.go#L48-L49), [pkg/apis/config/v1alpha1/types.go](pkg/apis/config/v1alpha1/types.go#L48-L54)

## 推荐阅读路径

基于本页建立的认知框架，建议按"先跑起来 → 再看懂 → 后深入"的顺序推进：

1. **动手部署**：跟随 [快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang) 在测试集群中部署 Agent，直观感受"每节点单 Agent"的形态。
2. **验证功能**：用 [功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li) 逐一验证上表中的核心功能。
3. **理解元数据通道**：若在部署中遇到边缘节点访问 apiserver 的问题，阅读 [边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao) 理解 EdgeMode 下 metaServer 的作用。
4. **进入架构深水区**：从 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue) 开始，随后按需进入核心模块解析（流量代理、服务发现、负载均衡、P2P 隧道、边缘网关、边缘 CNI）与运维最佳实践各章。