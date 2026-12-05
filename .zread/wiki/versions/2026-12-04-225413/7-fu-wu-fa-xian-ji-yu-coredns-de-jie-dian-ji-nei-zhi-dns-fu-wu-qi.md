本页深入剖析 EdgeMesh 的 **EdgeDNS** 模块——一个以库形态内嵌于 edgemesh-agent 的节点级 DNS 服务器。我们将回答四个核心问题：为什么边缘场景需要节点级 DNS？EdgeDNS 如何以"非独立进程"的方式复用 CoreDNS？Corefile 如何在运行时动态生成？以及一次 DNS 查询从 Pod 发出到返回 A 记录的完整路径。本页属于"深入剖析"章节的概念解释文档，默认你已了解 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue) 中的模块化框架。

## 设计动机：为什么边缘不能依赖云端 CoreDNS

标准 Kubernetes 集群中，服务发现依赖两件套：CoreDNS 负责将 `svc.namespace.svc.cluster.local` 域名解析为 Service ClusterIP，kube-proxy 负责将流量转发至后端 Pod。这套机制隐含一个前提——节点（及其上的 Pod）能够通过路由网络直达云端控制面。而在 KubeEdge 云边协同场景中，边缘节点与云上 kube-apiserver 网络不互通，边缘 Pod 对 kube-dns Service ClusterIP（如 `10.96.0.10`）的 DNS 查询会因路由不可达而失败，服务发现在边缘"断链"。

EdgeMesh 的解法是把 DNS 服务器下沉到节点内部：**EdgeMesh 内部集成轻量的节点级 DNS 服务器，服务发现不依赖云端 CoreDNS**，其 **DNS** 模块职责被官方定义为"内置的 DNS 解析器，将节点内的域名请求解析成一个服务的集群 IP"。这意味着每个运行 edgemesh-agent 的边缘节点都自带一个 DNS 解析器，配合 [流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy) 对流量的节点内闭环处理，服务发现与访问全程不需要云边路由。

Sources: [README_zh.md](README_zh.md#L31), [README_zh.md](README_zh.md#L128)

配套的流量引导机制同样发生在节点内：边缘节点上的 edgecore 需要将 kubelet 的 `clusterDNS` 配置为 `169.254.96.16`，该地址正是 agent 在宿主机上创建的 `edgemesh0` 网桥设备 IP（`commonConfig.bridgeDeviceIP` 的默认值）。此后，节点上所有 Pod 的 `/etc/resolv.conf` 中 nameserver 都会指向这个网桥 IP，DNS 查询从此在节点内被 EdgeDNS 接管。官方文档明确说明：*clusterDNS 设置的值 '169.254.96.16' 来自于 commonConfig 中 bridgeDeviceIP 的默认值，正常情况下无需修改，非得修改请保持两者一致*。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L52-L81)

## 双模式架构总览

EdgeDNS 并没有重复造轮子——它将 CoreDNS 整体编译进 agent 二进制。`pkg/dns/dns.go` 通过一组**空白导入**（blank imports）将 CoreDNS 的 bind、cache、forward、kubernetes 等插件拉入 vendor 并注册到 caddy 框架，注释直言其目的：*"blank imports to make sure the plugin code is pulled in from vendor"*。运行时，`EdgeDNS.Run()` 调用 `caddy.LoadCaddyfile("dns")` 加载配置、`caddy.Start(corefile)` 启动服务器、`instance.Wait()` 阻塞等待——这与 CoreDNS 主程序 `coremain` 的启动路径完全一致，只是调用方从独立进程变成了 agent 内的一个 beehive 模块。

Sources: [dns.go](pkg/dns/dns.go#L8-L27), [dns.go](pkg/dns/dns.go#L33-L55)

基于 Corefile 中是否启用 `kubernetes` 插件，EdgeDNS 呈现两种工作模式。启动日志能直观区分它们：*"Runs CoreDNS vX as a cache dns"* 或 *"as a local dns"*（dns.go L34-L38）。

```mermaid
flowchart LR
    Pod["边缘 Pod"] -- "nameserver = 169.254.96.16" --> Bridge["edgemesh0 网桥"]
    Bridge --> EdgeDNS["EdgeDNS（内嵌 CoreDNS，监听 :53）"]
    EdgeDNS -->|"模式一：本地 DNS"| KP["kubernetes 插件"]
    KP -- "kubeconfig / endpoint" --> API["K8s 元数据端点<br/>（EdgeMode 下为 metaserver）"]
    EdgeDNS -->|"模式二：缓存 DNS"| FWD["forward 插件"]
    FWD -->|"force_tcp"| Up["集群 CoreDNS / kube-dns<br/>（自动探测或手动指定）"]
    EdgeDNS -->|"非集群域名"| FWD2["forward . /etc/resolv.conf"]
```

| 维度 | 本地 DNS 模式（local dns） | 缓存 DNS 模式（cache dns） |
| --- | --- | --- |
| 触发条件 | `cacheDNS.enable: false`（默认） | `cacheDNS.enable: true` |
| 集群域名解析者 | 内置 `kubernetes` 插件，直查 K8s API | 无（插件被禁用，置空） |
| 数据来源 | Service/Endpoints 元数据（经元数据端点） | 上游集群 DNS 的应答 |
| 非集群域名 | `forward . /etc/resolv.conf` 透传 | `forward .` 至配置的上游服务器 |
| 云边依赖 | 需要边缘 Kube-API 端点可用 | 需要 Pod 可达集群 CoreDNS |
| 典型场景 | KubeEdge 边缘节点（网络隔离） | 边缘节点可低时延直达集群 DNS，仅需节点级缓存加速 |
| TTL | `ttl 30`（kubernetes 插件应答） | `cache 30`（`cacheTTL` 可调） |

Sources: [dns.go](pkg/dns/dns.go#L33-L55), [corefile.go](pkg/dns/corefile.go#L24-L49), [types.go](pkg/apis/config/v1alpha1/types.go#L127-L158)

两种模式并非凭空设计，而是分别对应了 Kubernetes DNS 生态的两个既有角色：本地模式让 EdgeDNS 以节点级实例的身份承担了 CoreDNS `kubernetes` 插件的职责（该插件实现了 Kubernetes DNS-Based Service Discovery 规范，可作为 kube-dns 的替代），缓存模式则等价于社区 NodeLocal DNSCache 在节点上部署缓存实例的思路——区别在于 EdgeDNS 把两者收敛进了一个随 agent 部署的单点二进制中。

Sources: [kubernetes.go](vendor/github.com/coredns/coredns/plugin/kubernetes/kubernetes.go#L9-L14), [corefile.go](pkg/dns/corefile.go#L23-L49)

## 模块生命周期：从 Agent 启动到 DNS 服务器就绪

EdgeDNS 是 edgemesh-agent 四个 beehive 模块中第一个注册的。整个生命周期可以概括为"**生成配置 → 注册模块 → 框架调度 → 启动服务器**"四步，其中最关键的工程设计在于 **Corefile 的落盘与加载路径**：

```mermaid
sequenceDiagram
    participant Agent as edgemesh-agent 启动流程
    participant DNS as dns.Register
    participant FS as 工作目录 Corefile
    participant Bee as beehive 框架
    participant Caddy as caddy/Coredns

    Agent->>Agent: prepareRun() 创建 edgemesh0 设备<br/>EdgeDNS.ListenInterface = edgemesh0
    Agent->>DNS: dns.Register(cfg, clients)
    DNS->>DNS: UpdateCorefile() 渲染模板<br/>写入 ./Corefile
    DNS->>FS: ioutil.WriteFile("Corefile")
    DNS->>Bee: core.Register(EdgeDNS)
    Agent->>Agent: module.Initialize + core.Run()
    Bee->>DNS: EdgeDNS.Start() → Run()
    DNS->>Caddy: caddy.LoadCaddyfile("dns")
    Caddy->>FS: defaultLoader 读取当前目录 Corefile
    Caddy->>Caddy: caddy.Start() 绑定 edgemesh0:53
    DNS->>Caddy: instance.Wait() 阻塞
```

这段链路中有三个值得注意的实现细节。**第一**，`prepareRun` 在注册任何模块之前就把 DNS 模块的 `ListenInterface` 设置为 `commonConfig.bridgeDeviceName`（默认 `edgemesh0`），随后 `UpdateCorefile` 通过 `netutil.GetInterfaceIP` 从该网卡提取 IPv4 地址写入 Corefile 的 `bind` 指令——这就是"监听 IP"永远等于网桥 IP 的代码保证。**第二**，Corefile 写入的路径是 `defaults.TempCorefilePath`，其值仅为相对路径字符串 `"Corefile"`（与同目录下的临时 kubeconfig `"kubeconfig"` 对应），最终落在 agent 进程的工作目录（容器内）。**第三**，`caddy.LoadCaddyfile("dns")` 之所以能找到这个文件，是因为 dns.go 对 `coremain` 的非空白导入触发了其 `init()`：它将 `caddy.DefaultConfigFile` 覆写为 `"Corefile"`，并注册了从当前工作目录读取该文件的 defaultLoader——EdgeDNS 与 CoreDNS 主程序在此共享同一条配置加载路径。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L128-L143), [server.go](cmd/edgemesh-agent/app/server.go#L172-L181), [module.go](pkg/dns/module.go#L43-L64), [net.go](pkg/util/net/net.go#L10-L31), [default.go](pkg/apis/config/defaults/default.go#L30-L31), [run.go](vendor/github.com/coredns/coredns/coremain/run.go#L18-L29), [run.go](vendor/github.com/coredns/coredns/coremain/run.go#L125-L139), [caddy.go](vendor/github.com/coredns/caddy/caddy.go#L396-L424)

进程生命周期管理方面，EdgeDNS 实现了完整的 beehive Module 接口：`Name()` 与 `Group()` 均返回常量 `EdgeDNSModuleName`（即 `"EdgeDNS"`），`Enable()` 由配置驱动，`Start()` 直接委托给 `Run()`。值得一提的是 `Shutdown()` 目前只是一个 *"TODO graceful shutdown"* 的空实现——CoreDNS 实例没有优雅退出路径，进程退出时依赖内核回收监听套接字。若 `EdgeDNSConfig.Enable` 为 false，`newEdgeDNS` 会提前返回一个"空壳"模块，不会触碰 Corefile，beehive 也因 `Enable()` 返回 false 而不会调度它。

Sources: [module.go](pkg/dns/module.go#L12-L40), [module.go](pkg/dns/module.go#L52-L64)

另一个与安全相关的收尾动作发生在 `Run()` 中：当配置了 `kubeAPIConfig.deleteKubeConfig: true` 时，CoreDNS 实例启动成功后会立即删除工作目录中的临时 kubeconfig 文件（`defaults.TempKubeConfigPath`），以缩小敏感凭据的暴露窗口。这是一个刻意安排的时序——kubernetes 插件在 `caddy.Start()` 阶段已完成基于 kubeconfig 的客户端构建，之后文件即失去存在必要。

Sources: [dns.go](pkg/dns/dns.go#L48-L52), [server.go](cmd/edgemesh-agent/app/server.go#L162-L168)

## Corefile 动态生成：插件链的组装逻辑

`pkg/dns/corefile.go` 的核心是一个 Go `text/template` 模板。其结构直接借鉴自 Kubernetes node-cache 项目（`kubernetes/dns` 的 `node-cache/app/configmap.go`，文件头注释标注了来源），渲染产物形如：

```corefile
.:53 {
    bind 169.254.96.16
    cache 30
    errors
    forward . /etc/resolv.conf {
        force_tcp
    }
    kubernetes cluster.local in-addr.arpa ip6.arpa {
        kubeconfig kubeconfig ""
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    log
    loop
    reload
}
```

这个插件链每个环节都有明确分工：`bind` 将监听收敛在网桥 IP；`cache` 在缓存模式下生效；`forward` 负责所有 `kubernetes` 插件无法处理的域名（公网域名等），`force_tcp` 强制上游走 TCP；`kubernetes` 插件声明了 `cluster.local` 正向解析区与 `in-addr.arpa`/`ip6.arpa` 反向解析区；`pods insecure` 使 `a-b-c.namespace.pod.cluster.local` 形式的 Pod IP 反查不做存在性校验；`loop` 防止转发环路；`reload` 支持热加载。`getStubDomainStr` 以域名 `"."` 为键组装这一整块，说明 EdgeDNS 在节点上是"权威 + 递归兜底"的全量解析器，而非仅服务单一 zone。

Sources: [corefile.go](pkg/dns/corefile.go#L23-L61), [corefile.go](pkg/dns/corefile.go#L99-L113), [corefile.go](pkg/dns/corefile.go#L157-L176)

kubernetes 插件块中的 API 连接指令由 `getKubernetesPluginStr` 依据 `KubeAPIConfig` 动态拼装，逻辑是二选一可叠加：

| KubeAPIConfig 字段 | 生成的 CoreDNS 指令 | 生效条件 |
| --- | --- | --- |
| `master`（直连地址） | `endpoint https://x.x.x.x:6443` | 用户显式配置了 master（ManualMode/云节点） |
| `kubeConfig`（凭据文件） | `kubeconfig <路径> ""` | 恒定生成；EdgeMode 下指向工作目录的临时 kubeconfig |

在 KubeEdge 边缘节点上，`prepareRun` 会调用 `util.GenerateKubeClientConfig` 生成一份指向 **metaServer**（默认 `http://127.0.0.1:10550`，即 KubeEdge 边缘 Kube-API 端点）的 kubeconfig 并保存为工作目录的 `kubeconfig` 文件。于是 kubernetes 插件的元数据查询路径变为：EdgeDNS → 本机 metaserver → 云边隧道 → kube-apiserver，全程不需要边缘节点具备云上路由。这是理解本模块与 [边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao) 关系的核心：**EdgeDNS 的解析能力建立在边缘元数据端点之上**，若 metaserver 不可用，本地模式的集群域名解析将随之失效。

Sources: [corefile.go](pkg/dns/corefile.go#L68-L96), [server.go](cmd/edgemesh-agent/app/server.go#L146-L170), [util.go](pkg/util/util.go#L21-L61), [types.go](pkg/apis/config/v1alpha1/types.go#L85-L93)

缓存模式的差异处理集中在 `UpdateCorefile` 的一个条件分支里：当 `cfg.CacheDNS.Enable` 为 true 时，代码显式执行 `kubernetesPlugin = ""` 将插件块置空——模板中的 `{{ .KubernetesPlugin }}` 占位符渲染为空行，服务器退化为纯缓存转发器。此时上游服务器列表的构建规则是：`autoDetect: true` 时先调用 `detectClusterDNS` 自动探测，再叠加用户在 `upstreamServers` 中手工指定的地址（逐个经过 `isValidAddress` 的 IP[:port] 合法性校验），最后 `removeDuplicate` 去重；若结果为空则直接报错 *"failed to get nodelocal dns upstream servers"* 并中止模块注册，`cacheTTL` 替换默认的 30 秒写入 `cache` 指令。

Sources: [corefile.go](pkg/dns/corefile.go#L116-L176), [corefile.go](pkg/dns/corefile.go#L204-L227)

`detectClusterDNS` 的探测逻辑覆盖了社区两种主流集群 DNS 部署形态，共三个候选来源：

```mermaid
flowchart TD
    A["detectClusterDNS(kubeClient)"] --> B["查询 kube-system/coredns"]
    A --> C["查询 kube-system/kube-dns"]
    A --> D["按标签 k8s-app=kube-dns 列出 Service"]
    B --> E{"ClusterIP 非 NONE?"}
    C --> E
    D --> E
    E -->|"是"| F["加入候选上游"]
    E -->|"否"| G["跳过"]
    F --> H["removeDuplicate 去重"]
    H --> I{"候选为空?"}
    I -->|"是"| J["报错: 集群是否安装了 coredns/kube-dns?"]
    I -->|"否"| K["返回上游列表"]
```

三路探测分别命中托管型 CoreDNS、遗留 kube-dns 以及自定义命名的 DNS 服务部署。值得注意的是探测使用的是与 agent 共享的同一个 `Clients`（其底层同样经由边缘元数据端点访问 API），因此自动探测在边缘节点上"开箱即用"，无需额外网络条件。

Sources: [corefile.go](pkg/dns/corefile.go#L178-L202)

## 一次 DNS 查询的完整解析路径（本地模式）

将前述机制串联起来，边缘 Pod 访问 `hostname-svc:12345`（官方测试用例中的服务）时的域名解析时序如下：

```mermaid
sequenceDiagram
    participant App as Pod 内应用
    participant R as Pod /etc/resolv.conf
    participant ED as EdgeDNS (edgemesh0:53)
    participant KP as kubernetes 插件
    participant MS as metaserver (127.0.0.1:10550)
    participant Cloud as 云端 kube-apiserver

    App->>R: 解析 hostname-svc
    R->>ED: nameserver 169.254.96.16 查询<br/>hostname-svc.default.svc.cluster.local (A)
    ED->>KP: 命中 cluster.local zone
    KP->>MS: 查询 default/hostname-svc 的 Service/Endpoints
    MS->>Cloud: 经云边隧道转发元数据请求
    Cloud-->>MS: Service ClusterIP 10.96.x.x
    MS-->>KP: 元数据应答
    KP-->>ED: A 10.96.x.x (ttl 30)
    ED-->>App: 应答 A 记录
    Note over App,ED: 后续流量访问 10.96.x.x 时由 EdgeProxy 劫持转发（见流量代理章节）
```

路径中的第一步依赖 edgecore 的 `clusterDNS` 配置——它决定了 kubelet 写入 Pod 的 resolv.conf 内容，这正是部署阶段的强制配置项；最后一步则交由 EdgeProxy 完成：DNS 只负责"域名 → ClusterIP"，而"ClusterIP → 后端 Pod"的流量劫持与转发属于 [流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy) 的职责范围。两个模块以 `169.254.96.16` 这个共享的网桥 IP 在节点上并存，各自监听不同端口，构成"解析 + 转发"的完整闭环。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L52-L81), [test-case.md](docs/guide/test-case.md#L29-L36), [hostname.yaml](examples/hostname.yaml#L33-L45)

值得强调的是返回值语义：kubernetes 插件返回的是 Service 的 **ClusterIP**，而非 Pod IP。这与集群 CoreDNS 的行为一致，好处是解析结果对应用稳定——后端 Pod 重建不影响已缓存的 DNS 应答；代价则是所有解析结果都必然流经 EdgeProxy 的用户态转发。这一设计取舍也是 EdgeMesh"单点 Agent 替代 CoreDNS + Kube-Proxy + CNI 组合"叙事在 DNS 层面的体现。

Sources: [kubernetes.go](vendor/github.com/coredns/coredns/plugin/kubernetes/kubernetes.go#L9-L14), [README_zh.md](README_zh.md#L38)

## 配置项速查

EdgeDNS 的全部可配置项集中在 `EdgeDNSConfig` 与 `CacheDNS` 两个结构中，Helm Chart 通过 ConfigMap 模板逐字段透传（注意模板仅渲染非零值字段）。下表汇总代码默认值与文档推荐值：

| 配置路径（edgemesh-agent.yaml） | 说明 | 代码默认值 | 约束与备注 |
| --- | --- | --- | --- |
| `modules.edgeDNS.enable` | 是否启用 EdgeDNS 模块 | `false` | 启用后需配置 edgecore `clusterDNS` |
| `modules.edgeDNS.listenPort` | DNS 监听端口 | `53` | 建议 53 以匹配 Pod 默认期望 |
| `modules.edgeDNS.listenInterface` | 监听网卡 | 运行时注入 | 由 `bridgeDeviceName` 自动覆盖，不允许手动配置 |
| `modules.edgeDNS.kubeAPIConfig` | API 连接配置 | 运行时注入 | 直接复用顶层 `kubeAPIConfig` |
| `modules.edgeDNS.cacheDNS.enable` | 启用缓存转发模式 | `false` | 与 kubernetes 插件模式互斥 |
| `modules.edgeDNS.cacheDNS.autoDetect` | 自动探测集群 DNS | `true` | 探测 kube-system 下 coredns/kube-dns |
| `modules.edgeDNS.cacheDNS.upstreamServers` | 手动指定上游 | 空 | 支持 `ip` 或 `ip:port`，自动去重 |
| `modules.edgeDNS.cacheDNS.cacheTTL` | 缓存条目 TTL | `30`（秒） | 写入 `cache` 指令 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L127-L158), [default.go](pkg/apis/config/v1alpha1/default.go#L114-L123), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L67-L93), [config-items.md](docs/reference/config-items.md#L65-L74)

部署形态上，agent 以 **DaemonSet + hostNetwork + privileged** 容器运行于节点（网桥创建、iptables 劫持均需宿主机网络与特权），容器内还挂载了宿主机 `/etc/resolv.conf`，确保 agent 自身及经其解析的请求与节点 DNS 环境一致。完整的 Helm 参数说明可在 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi) 查阅。

Sources: [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L19-L34), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L51-L73)

## 验证方法与故障排查

部署完成后可通过两条路径验证服务发现。其一是应用层验证：进入测试 Pod 执行 `curl hostname-svc:12345`，若返回后端 Pod 主机名则说明"解析 + 转发"链路通畅（参考官方测试用例章节）；其二是 DNS 层验证，在 Pod 内使用 `nslookup hostname-svc.default.svc.cluster.local 169.254.96.16` 直接向 EdgeDNS 发起查询，可将解析问题与转发问题解耦定位。

Sources: [test-case.md](docs/guide/test-case.md#L29-L36)

| 现象 | 首要检查点 | 依据 |
| --- | --- | --- |
| Pod 内域名解析失败 | edgecore 是否配置 `clusterDNS: 169.254.96.16`（KubeEdge ≥ 1.12 写在 `tailoredKubeletConfig` 下）并重启 | clusterDNS 决定 Pod resolv.conf 的 nameserver |
| 解析全部超时（约 10s） | `curl 127.0.0.1:10550/api/v1/services` 是否秒级返回空列表之外的内容——metaserver 配置可能有误 | 官方文档明确提示响应接近 10s 说明配置有误 |
| `nslookup` 直连网桥 IP 失败 | `edgemesh0` 设备是否存在、EdgeDNS 是否监听（agent 日志应出现 "Runs CoreDNS ... as a local dns"） | ListenInterface 由 bridgeDeviceName 注入 |
| 缓存模式启动即报错 | 日志中 *"Unable to automatically detect cluster dns"*——确认集群安装了 coredns 或 kube-dns，或手动配置 `upstreamServers` | detectClusterDNS 三路探测均落空时输出 |
| 集群域名可解析但外网域名失败 | 节点 `/etc/resolv.conf` 是否有效（本地模式经 `forward . /etc/resolv.conf` 透传） | 默认上游为宿主机 resolv.conf |

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L84-L93), [corefile.go](pkg/dns/corefile.go#L24-L49), [corefile.go](pkg/dns/corefile.go#L178-L202)

## 边界与延伸阅读

本页只覆盖"域名 → ClusterIP"的解析闭环。ClusterIP 之后的流量劫持、负载均衡策略与跨子网隧道属于相邻模块的职责：负载均衡策略（随机/轮询/一致性哈希）在 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi) 详解，跨子网通信在 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian) 展开。若想理解 `EdgeDNSConfig` 等 v1alpha1 配置类型的定义方式与模块化配置设计思想，请继续阅读 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)；动手部署与功能验证则推荐回到 [快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang) 与 [功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li)。