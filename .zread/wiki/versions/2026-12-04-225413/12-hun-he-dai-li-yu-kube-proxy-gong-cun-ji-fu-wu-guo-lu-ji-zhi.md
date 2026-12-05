在 KubeEdge 集群中，云端节点通常已经运行着 kube-proxy，而 edgemesh-agent 又需要在每个节点上接管 Service 流量以打通云边通信。两者都会操作 iptables 的 nat 表，若无协调机制必然冲突。**混合代理**正是解决这一共存问题的机制：它让 EdgeMesh 以"链前置劫持"的方式优先于 kube-proxy 接管需要云边转发的流量，同时提供基于 Label 的**服务过滤**能力，把不需要 EdgeMesh 代理的服务交还给 kube-proxy，以规避用户态转发的性能损耗。本页从原理、代码实现、配置实践与运维排障四个层面展开剖析。

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L1-L7) [server.go](pkg/proxy/server.go#L31-L32)

## 为什么需要混合代理

理解混合代理的前提是认清两类代理各自的局限。kube-proxy 工作在内核态，通过 iptables/IPVS 对 Service ClusterIP 做 DNAT，这种方式在普通同网段集群中高效可靠；但在 KubeEdge 场景下，云端与边缘节点分属不同子网，边缘节点往往没有直连云端 Pod 网段的路由，内核态 DNAT 出去的流量根本无法到达对端。EdgeMesh 必须把这类流量劫持到**用户态**，借助内置的负载均衡器与 P2P 隧道完成跨子网转发——这意味着 EdgeMesh 的劫持规则必须排在 kube-proxy 之前，否则流量会被 kube-proxy 先行 DNAT 到一个不可达的地址上。下表概括了两者在集群中的角色分工：

| 维度 | kube-proxy | EdgeMesh（混合代理模式） |
| --- | --- | --- |
| 转发位置 | 内核态（iptables/IPVS DNAT） | 用户态（Go 用户态代理进程） |
| 覆盖范围 | 同网段/路由可达的流量 | 云边跨子网流量（经 P2P 隧道） |
| iptables 链 | `KUBE-SERVICES` 等 | `KUBE-PORTALS-CONTAINER` / `KUBE-PORTALS-HOST` |
| 优先级 | 兜底 | 链序在前，优先劫持 |
| 典型部署 | 云端节点默认存在 | agent 以 DaemonSet 全节点部署 |

由于两者共存是常态而非特例，官方文档明确指出："K8s 集群同时部署了 kube-proxy 和 edgemesh 时，通过混合代理的方式保证了两者的兼容"。

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L3-L7) [server.go](pkg/proxy/server.go#L26-L44)

从整体视角看，混合代理的数据平面拓扑如下——同云网段流量由 kube-proxy 在内核态处理，而一旦 EdgeMesh 判定该 Service 属于自己的管辖范围（未被过滤），就在 nat 表入口处以更靠前的链序把流量导入用户态代理引擎，再视端点位置选择直接拨号或走隧道：

```mermaid
flowchart TB
    subgraph CloudNode["云端节点"]
        APP1["应用 Pod"] -->|访问 ClusterIP| PREROUTING1["nat 表 PREROUTING/OUTPUT"]
    end
    subgraph EdgeNode["边缘节点"]
        APP2["边缘应用 Pod"] -->|访问 ClusterIP| PREROUTING2["nat 表 PREROUTING/OUTPUT"]
    end
    PREROUTING1 --> KP["KUBE-SERVICES<br/>(kube-proxy, 内核态 DNAT)"] --> CLOUDPOD["云端 Pod（同网段）"]
    PREROUTING2 --> KPC["KUBE-PORTALS-CONTAINER<br/>(EdgeMesh, 链序在前)"]
    PREROUTING1 --> KPC2["KUBE-PORTALS-HOST<br/>(EdgeMesh, 链序在前)"]
    KPC --> EP["EdgeProxy 用户态转发引擎"]
    KPC2 --> EP
    EP -->|"端点同节点/同网段"| DIRECT["net.Dial 直连"]
    EP -->|"端点跨子网"| TUN["EdgeTunnel P2P 流量"]
    TUN --> EDGEPOD["边缘 Pod"]
```

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L5-L22) [server.go](pkg/proxy/server.go#L62-L104)

## 共存原理：iptables 链的前置劫持

EdgeProxy 并没有从零实现一套 iptables 逻辑，而是直接复用了 Kubernetes v1.23 的 **kube-proxy userspace proxier** 代码——`pkg/proxy/server.go` 开头的注释明确标注了这一点。`newProxyServer` 通过 `userspace.NewCustomProxier` 构造代理器，唯一的关键差异在于：它把 kube-proxy 原生的 round-robin 负载均衡器替换为 EdgeMesh 自己的 `loadbalancer.LoadBalancer`（支持 Istio DestinationRule 策略与隧道拨号）。

Sources: [server.go](pkg/proxy/server.go#L31-L32) [server.go](pkg/proxy/server.go#L62-L104)

这套 userspace proxier 在初始化时（`iptablesInit`）会创建五条专属链，并通过 `iptables.Prepend`（即 `iptables -I`，插入链首）把两条 ClusterIP 劫持链挂到 nat 表的入口钩子上。**链名与挂载点如下表**：

| 链名 | 表 | 挂载钩子 | 插入方式 | 作用 |
| --- | --- | --- | --- | --- |
| `KUBE-PORTALS-CONTAINER` | nat | PREROUTING 链首 | Prepend | 劫持来自容器的 ClusterIP 流量 |
| `KUBE-PORTALS-HOST` | nat | OUTPUT 链首 | Prepend | 劫持来自宿主机进程的 ClusterIP 流量 |
| `KUBE-NODEPORT-CONTAINER` | nat | PREROUTING 链尾 | Append | NodePort 容器侧流量（链尾兜底） |
| `KUBE-NODEPORT-HOST` | nat | OUTPUT 链尾 | Append | NodePort 宿主机侧流量（链尾兜底） |
| `KUBE-NODEPORT-NON-LOCAL` | filter | INPUT 链首 | Prepend | 放行非本地的 NodePort 流量 |

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1017-L1023) [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1048-L1092)

**启动顺序决定链序**是混合代理的核心细节。kube-proxy 启动时同样会把 `KUBE-SERVICES` 的跳转规则插到 PREROUTING/OUTPUT 链首；iptables 的插入操作是"后插者在前"——因此只要 edgemesh-agent **晚于** kube-proxy 启动，`KUBE-PORTALS-CONTAINER` 就会被插到 `KUBE-SERVICES` 之前，实现优先劫持。这正是官方文档 iptables 输出示例所展示的链序：

```shell
Chain PREROUTING (policy ACCEPT)
 1  KUBE-PORTALS-CONTAINER  /* handle ClusterIPs; NOTE: this must be before the NodePort rules */
 2  KUBE-SERVICES           /* kubernetes service portals */

Chain OUTPUT (policy ACCEPT)
 1  KUBE-PORTALS-HOST       /* handle ClusterIPs; NOTE: this must be before the NodePort rules */
 2  KUBE-SERVICES           /* kubernetes service portals */
```

若顺序颠倒（agent 先于 kube-proxy 启动），`KUBE-PORTALS-CONTAINER` 会排在 `KUBE-SERVICES` 之后，流量被 kube-proxy 先行 DNAT 到边缘不可达的地址，访问 Service 时就会报 `No route to host` 错误。官方给出的解决办法是**重新部署 edgemesh**，让 agent 重启时重新执行 Prepend 重建链序。

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1050-L1061) [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L24-L26)

劫持规则本身是按 Service 粒度动态生成的：代理同步循环（`syncProxyRules`）对 serviceMap 中每个服务端口调用 `openPortal` → `openOnePortal`，为该服务的 ClusterIP:Port 精确生成匹配规则并 `EnsureRule` 追加进 `KUBE-PORTALS-*` 链。容器侧流量在代理监听 `0.0.0.0` 时使用 `REDIRECT --to-ports` 重定向到本机代理端口，否则使用 `DNAT --to-destination` 指向代理监听 IP。整条链的判定流程可用下图概括：

```mermaid
flowchart LR
    A["数据包进入 nat 表"] --> B{"PREROUTING<br/>链序遍历"}
    B -->|"匹配已代理服务<br/>ClusterIP:Port"| C["KUBE-PORTALS-CONTAINER<br/>REDIRECT/DNAT 至 EdgeProxy 监听端口"]
    B -->|"未匹配（被过滤服务）"| D["KUBE-SERVICES<br/>(kube-proxy 内核态 DNAT)"]
    C --> E["用户态 userspace proxier"]
    D --> F["同网段 Pod 后端"]
    E --> G["EdgeMesh LoadBalancer<br/>选择端点"]
```

Sources: [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L741-L822) [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1159-L1203)

模块生命周期结束时，`EdgeProxy.Shutdown` 会调用 `Server.CleanupAndExit`，最终执行 userspace proxier 的 `CleanupLeftovers`：逐条删除 PREROUTING/OUTPUT 上的跳转规则，再 flush 并删除五条自定义链，确保卸载 agent 后 iptables 无残留。这种"启动前置、退出清理"的对称设计，使混合代理可以随时无损启停。

Sources: [module.go](pkg/proxy/module.go#L39-L44) [server.go](pkg/proxy/server.go#L162-L175) [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L285-L351)

## 劫持之后的用户态转发路径

流量被劫持后进入用户态，其处理链路是：userspace proxier 接受连接 → 调用 `LoadBalancer.TryConnectEndpoints` 选择后端 → `dialEndpoint` 根据**端点归属节点**决定拨号方式。若端点未带节点名或就在本节点，直接使用标准库 `net.Dial` 走物理网络；若端点在其他节点（跨子网），则通过 `tunnel.Agent.GetProxyStream` 获取一条 libp2p 隧道流完成转发。这条用户态路径正是服务过滤机制所针对的性能损耗来源——每一个被劫持的连接都要经过进程内的缓冲与调度。

```mermaid
sequenceDiagram
    participant App as 应用 Pod
    participant IPT as iptables (KUBE-PORTALS-*)
    participant Proxier as userspace proxier (EdgeProxy)
    participant LB as EdgeMesh LoadBalancer
    participant Tunnel as EdgeTunnel (libp2p)
    participant EP as 目标端点 Pod

    App->>IPT: 访问 ClusterIP:Port
    IPT->>Proxier: REDIRECT/DNAT 劫持至代理端口
    Proxier->>LB: TryConnectEndpoints(service)
    LB->>LB: 按策略选择端点 (随机/轮询/一致性哈希)
    alt 端点在本节点或同网段
        LB->>EP: net.Dial 直连
    else 端点在远端节点 (跨子网)
        LB->>Tunnel: GetProxyStream(nodeName, ip, port)
        Tunnel->>EP: P2P 隧道流转发
    end
    EP-->>App: 响应流量原路返回
```

Sources: [proxy.go](pkg/proxy/proxy.go#L10-L25) [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L903-L936) [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L938-L968)

需要说明的是，负载均衡策略本身（Istio DestinationRule 驱动的随机/轮询/一致性哈希）属于独立主题，详见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)；隧道建立与打洞细节详见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)。本页关注点在于：**凡是被劫持的 Service 都会付出一次用户态转发成本**，这就引出了服务过滤机制。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L208-L249)

## 服务过滤：Label 与过滤模式

edgemesh-agent 默认拦截并转发**所有**通过 ClusterIP 访问的服务，但用户态转发存在性能损耗，某些服务（如仅云端互访的监控组件）并不需要 EdgeMesh 代理。为此 EdgeMesh 提供了专门的过滤标签：

```
service.edgemesh.kubeedge.io/service-proxy-name
```

其工作方式与两种 `serviceFilterMode` 配置共同构成过滤语义。**两种模式的判定逻辑**如下表（标签值无关紧要，仅判断是否存在，因此空字符串 `""` 即可生效）：

| 配置值 | 被过滤（不代理）的服务 | 被 EdgeMesh 代理的服务 | 典型场景 |
| --- | --- | --- | --- |
| `FilterIfLabelExists`（默认） | 带 `service-proxy-name` 标签的服务 | 不带该标签的所有服务 | 少数服务不想被代理 |
| `FilterIfLabelDoesNotExists` | 不带该标签的服务 | 带该标签的服务 | 只希望少数特定服务走 EdgeMesh |

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L28-L32) [default.go](pkg/apis/config/defaults/default.go#L51-L52) [default.go](pkg/apis/config/defaults/default.go#L64-L66)

实现层面，过滤并非在 iptables 规则生成时逐一剔除，而是前移到了 **informer 的列表/监听预过滤**。`Server.Run` 首先根据过滤模式确定 label requirement 的操作符：默认模式下使用 `selection.DoesNotExist`（选中"无标签"的服务），另一模式则反转为 `selection.Exists`。随后该选择器通过 `WithTweakListOptions` 注入 SharedInformerFactory，使得 Service 与 Endpoints 两个 informer 的所有 List/Watch 请求都只在过滤后的对象集上进行——被过滤的服务**永远不会进入代理器的事件流**，自然也不会生成对应的 portal 规则。

```mermaid
flowchart TB
    APISERVER["kube-apiserver<br/>Service / Endpoints 对象"] -->|"List/Watch (带 LabelSelector 预过滤)"| INF["SharedInformerFactory<br/>labelSelector 过滤"]
    INF -->|"未带过滤标签的服务事件"| SVC["ServiceConfig 事件流"]
    INF -->|"Endpoints 事件 (排除 headless)"| EPT["EndpointsConfig 事件流"]
    SVC --> PX["userspace proxier.serviceMap"]
    EPT --> PX
    PX --> SYNC["syncProxyRules → openPortal"]
    SYNC --> IPT["KUBE-PORTALS-* 链规则"]
    INF -.->|"被过滤服务: 无事件"| X["不生成任何 iptables 规则<br/>(仍由 KUBE-SERVICES 处理)"]
```

Sources: [server.go](pkg/proxy/server.go#L106-L131) [server.go](pkg/proxy/server.go#L132-L158)

除业务标签外，选择器中还固定加入了对 headless 服务的排除条件：informer 会过滤掉 Endpoints 上带有 `service.kubernetes.io/headless` 标签（`v1.IsHeadlessService` 常量）的对象。这意味着 headless 服务（`clusterIP: None`）始终不在 EdgeMesh 用户态代理的管辖范围内，此类服务的解析与直连由集群原有机制承担。

Sources: [server.go](pkg/proxy/server.go#L119-L125) [well_known_labels.go](vendor/k8s.io/api/core/v1/well_known_labels.go#L56-L60)

配置项定义在 `EdgeProxyConfig.ServiceFilterMode` 字段上，仅允许 `FilterIfLabelExists` 与 `FilterIfLabelDoesNotExists` 两个合法值，加载时由 `ValidateModuleEdgeProxy` 校验，非法值会在配置验证阶段被拒绝：

| 配置属性 | 值 |
| --- | --- |
| 配置路径 | `modules.edgeProxy.serviceFilterMode` |
| 类型 | string（枚举） |
| 默认值 | `FilterIfLabelExists` |
| 合法值 | `FilterIfLabelExists` / `FilterIfLabelDoesNotExists` |
| 校验位置 | `ValidateModuleEdgeProxy` |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L160-L176) [default.go](pkg/apis/config/v1alpha1/default.go#L124-L132) [validation.go](pkg/apis/config/v1alpha1/validation/validation.go#L41-L63)

该模式值从 agent 配置一路传递：`Register` 构造 EdgeProxy 时把 `c.ServiceFilterMode` 传给 `newProxyServer`，最终存入 `Server.serviceFilterMode` 供 `Run` 中的选择器逻辑使用。完整的配置 API 类型体系可参考 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)。

Sources: [module.go](pkg/proxy/module.go#L56-L74) [server.go](pkg/proxy/server.go#L35-L44) [server.go](pkg/proxy/server.go#L94-L104)

## 配置实践与运维要点

### 让某个服务绕过 EdgeMesh（默认模式）

以云端部署的 Prometheus 监控服务为例——它只被云端组件访问，不需要边缘侧可达，因此应交还给 kube-proxy 处理。只需在 Service 上添加空值标签：

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    service.edgemesh.kubeedge.io/service-proxy-name: ""  #<---- 添加此 label 以让 edgemesh-agent 忽略代理
    app.kubernetes.io/name: node-exporter
    app.kubernetes.io/version: v1.0.1
  name: node-exporter
  namespace: monitoring
spec:
  clusterIP: None
  ports:
  - name: https
    port: 9100
    targetPort: https
  selector:
    app.kubernetes.io/name: node-exporter
```

保存后可通过 `iptables -t nat -nvL KUBE-PORTALS-CONTAINER` 验证：该服务的规则不再出现，意味着 EdgeMesh 已不再处理它，流量由 `KUBE-SERVICES` 链按 kube-proxy 的方式转发。

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L34-L54)

### 通过 Helm 配置过滤模式

Helm Chart 支持在 values 中直接下发 `modules.edgeProxy.serviceFilterMode`，模板会将其渲染进 agent 的 ConfigMap（`edgemesh-agent.yaml`），无需手工编辑配置文件。结合 `enable` 开关的典型配置片段如下：

```yaml
agent:
  modules:
    edgeProxy:
      enable: true
      serviceFilterMode: FilterIfLabelDoesNotExists   #<---- 可选，默认 FilterIfLabelExists
```

完整的 Helm 参数与 ConfigMap 字段对照，详见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)。

Sources: [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L94-L101) [values.yaml](build/helm/edgemesh/values.yaml#L29-L40)

### 常见问题排查

混合代理相关的故障几乎都源于**链序**与**过滤语义**两类问题，下表给出症状、根因与处置办法的对照：

| 症状 | 根因 | 处置办法 |
| --- | --- | --- |
| 访问 Service 报 `No route to host` | agent 先于 kube-proxy 启动，`KUBE-PORTALS-CONTAINER` 排在 `KUBE-SERVICES` 之后，流量被 kube-proxy 抢先 DNAT | 重启/重新部署 edgemesh-agent，重建链序 |
| 服务未被 EdgeMesh 代理（走了 kube-proxy） | 该 Service 带有 `service-proxy-name` 标签，且模式为默认的 `FilterIfLabelExists` | 删除标签，或切换 `serviceFilterMode` |
| 服务已被过滤但仍见旧规则 | 配置变更后 agent 未重启，iptables 规则未同步 | 重启 agent 使 informer 预过滤与规则重建生效 |
| 卸载后 iptables 残留 | 异常退出未走清理路径 | 正常通过模块 Shutdown 触发 `CleanupLeftovers` 清理 |

Sources: [hybird-proxy.md](docs/zh/advanced/hybird-proxy.md#L24-L26) [module.go](pkg/proxy/module.go#L39-L44) [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L285-L351)

### 设计权衡小结

混合代理的本质是一次**控制权让渡协议**：iptables 链序约定（谁在前谁处理）让两个代理在同一张 nat 表上无协调地共存；而 informer 级别的标签预过滤，则把"哪些服务归谁管"的决策从数据面（规则匹配）上移到控制面（对象选择），既保证了被过滤服务零开销地留在 kube-proxy 内核态路径上，又避免为它们维护无用的用户态状态。这种模式与 Istio 生态中 `istio.io/service-proxy-name` 标签的思路同源，都是通过 Service 标签声明"由哪个代理实现该 Service"。

Sources: [server.go](pkg/proxy/server.go#L106-L131) [proxier.go](vendor/k8s.io/kubernetes/pkg/proxy/userspace/proxier.go#L1048-L1061)

## 延伸阅读

- 理解劫持后用户态引擎的完整实现，请阅读 [流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)；整体部署架构背景见 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue)。
- 跨子网转发的隧道细节见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)，负载均衡策略见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)。
- 配置落地与参数全表见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi) 与 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)。