本文档剖析 EdgeMesh 负载均衡模块的设计与实现：它如何复用 Istio `DestinationRule` CRD 作为策略声明面，如何在控制面将策略装载进内存，以及数据面在转发每一条 TCP/UDP 连接时如何完成"选端点"决策。三种策略——随机（RANDOM）、轮询（ROUND_ROBIN）、一致性哈希（CONSISTENT_HASH）的代码实现、回退语义与已知边界均以仓库源码为唯一证据来源。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L135-L157)

## 设计动机：复用 Istio DestinationRule 作为策略声明面

EdgeMesh 没有发明新的策略配置语法，而是直接订阅 Kubernetes 集群中的 `DestinationRule` 对象（`networking.istio.io/v1alpha3`）。用户在 Service 旁边声明一条 DestinationRule，EdgeMesh 内嵌的 istio client-go informer 就会感知增删改事件并动态切换策略，无需重启 Agent。为此 EdgeMesh 在启动时通过统一的 `Clients` 结构同时构建 kube client 与 istio client（istio 连接强制使用 JSON 编码），二者共享同一份 kube API 接入配置。

Sources: [kube.go](pkg/clients/kube.go#L21-L40)

这套声明面依赖两个前置条件：其一，集群中必须存在 Istio 的 CRD 定义（仓库内置了 `crd-destinationrule.yaml` 等三个 CRD 文件，并随 Helm Chart 一起分发）；其二，EdgeMesh Agent 的 ClusterRole 必须授权访问 `networking.istio.io` 组的全部资源（get/list/watch）。

Sources: [crd-destinationrule.yaml](build/crds/istio/crd-destinationrule.yaml#L1), [02-clusterrole.yaml](build/helm/edgemesh/charts/agent/templates/02-clusterrole.yaml#L12-L14)

值得注意的是，EdgeMesh 只消费 DestinationRule 中 `trafficPolicy.loadBalancer` 这一小块语义，并不解析其余的流量治理字段——它是"策略声明面"，不是完整的服务网格控制面。

Sources: [util.go](pkg/loadbalancer/util.go#L109-L132)

## 整体架构：声明链路与转发链路

理解负载均衡模块需要区分两条并行的链路：**声明链路**（控制面）负责把 DestinationRule 与 Endpoints 的变化同步进内存中的 `policyMap`；**转发链路**（数据面）在每个连接到来时查询 `policyMap` 并执行 `Pick()` 选出后端端点。两条链路通过 `policyMap`（键为 `proxy.ServicePortName`，即"命名空间/服务名:端口名"）汇合。

阅读下图前请了解：`LoadBalancer` 结构体同时被 edgemesh-agent 的 EdgeProxy 模块和 edgemesh-gateway 复用，差异通过 `Config.Caller`（`ProxyCaller`/`GatewayCaller`）区分——只有 Gateway 模式下 `LoadBalancer.Run()` 才自行启动 Service/Endpoints informer，代理模式下这些事件由 EdgeProxy 的 userspace proxier 转发进来。

```mermaid
flowchart TB
    subgraph CTRL["声明链路（控制面）"]
        DR["DestinationRule 对象"] -->|"istio informer 事件<br/>Add / Update / Delete"| LB["LoadBalancer"]
        EP["Endpoints 对象"] -->|"informer 事件<br/>(Proxy 模式经 proxier<br/>Gateway 模式自带 informer)"| LB
        LB -->|"getPolicyName() 解析<br/>setLoadBalancerPolicy()"| PM["policyMap<br/>svcPort → Policy"]
        PM --> CH["ConsistentHashPolicy"]
        CH --> HR["哈希环 hashRing<br/>buraksezer/consistent"]
        EP -->|"policy.Sync(newEndpoints)"| HR
    end
    subgraph DATA["转发链路（数据面）"]
        IPT["iptables 流量劫持"] --> PS["tcpProxySocket / udpProxySocket"]
        PS -->|"TryConnectEndpoints()"| TPE["nextEndpointWithConn"]
        TPE -->|"tryPickEndpoint()"| PM2["policy.Pick()"]
        PM2 -->|"无策略 / Pick 失败"| RR["外层轮询<br/>state.index 循环递增"]
        TPE --> DE["dialEndpoint"]
        DE -->|"端点在本节点"| NET["net.Dial 直连"]
        DE -->|"端点在远端节点"| TUN["tunnel.Agent.GetProxyStream<br/>经 libp2p 隧道建流"]
    end
    PM -.->|"查询"| PM2
```

`LoadBalancer.Run()` 始终启动 DestinationRule informer；Service 与 Endpoints informer 仅在 `Caller == GatewayCaller` 时由其内部启动。代理模块则在 `Server.Run()` 中显式将 Caller 标记为 `ProxyCaller` 后再调用 `Run()`。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L208-L249), [server.go](pkg/proxy/server.go#L149-L154), [gateway.go](pkg/gateway/gateway.go#L58-L62)

网关侧的接入方式完全一致：`EdgeGateway` 初始化时以同样的 `loadbalancer.New()` 创建实例（Caller 由 `Run()` 前置赋值为 `GatewayCaller`），HTTP 协议经 VirtualService 路由解析出目标服务后，转为 TCP 处理并复用同一个负载均衡入口。

Sources: [module.go](pkg/gateway/module.go#L87-L91), [gateway.go](pkg/gateway/gateway.go#L58-L62), [http.go](pkg/gateway/http.go#L65-L73)

## 策略装载：DestinationRule 事件如何映射到 Policy 实例

策略装载的核心是一个多态接口。所有策略都必须实现 `Policy` 接口的五个方法：`Name()`（返回策略名）、`Update()`（响应 DestinationRule 更新）、`Pick()`（执行选端点）、`Sync()`（响应端点集合变化）、`Release()`（释放资源）。

Sources: [policy.go](pkg/loadbalancer/policy.go#L27-L33)

当 DestinationRule 事件到达时，`getPolicyName()` 从 `dr.Spec.TrafficPolicy.LoadBalancer.LbPolicy` 中提取策略名：`Simple` 类型直接返回枚举字符串（如 `RANDOM`、`ROUND_ROBIN`），`ConsistentHash` 类型统一返回 `CONSISTENT_HASH`；三层 nil 检查保证残缺配置不会引发空指针，而是返回空串并记录错误日志。随后 `setLoadBalancerPolicy()` 按策略名实例化对应 Policy 写入 `policyMap`，未识别的策略名走 default 分支仅打日志、不装载。

Sources: [util.go](pkg/loadbalancer/util.go#L109-L132), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L800-L814)

匹配哪条 Service 是一个容易踩坑的细节：`isNamespacedNameEqual()` 比较的是 DestinationRule 的 **metadata（namespace + name）** 与 ServicePortName 是否相等，而不是 DR 的 `spec.host` 字段。也就是说，**DestinationRule 的 metadata.name 必须与 Service 名称完全一致**（同命名空间）才能生效。

Sources: [util.go](pkg/loadbalancer/util.go#L101-L107), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L747-L760)

端点变化通过 `Sync()` 通道传导：`OnEndpointsAdd/Update/Delete` 在更新 `balancerState.endpoints` 的同时，会对已存在的策略调用 `policy.Sync(newEndpoints)`，使一致性哈希环随 Pod 生命周期增量演化。策略切换则通过 `Release() + delete + 重建` 完成——`OnDestinationRuleUpdate` 检测到策略名变化时先释放旧策略再装载新策略，最后调用 `Update()` 传递新旧 DR 对象（一致性哈希借此更新哈希键）。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L609-L640), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L762-L780)

## 转发时的策略选择：TryConnectEndpoints 决策链

数据面的决策链是本文最重要的时序模型。每条连接经 iptables 劫持进入用户态代理 socket 后，调用 `TryConnectEndpoints()`，其内部经历"服务存在性检查 → 端点非空检查 → 策略挑选 → 失败回退 → 建连"五个阶段。下图给出了完整的分支路径：

```mermaid
flowchart TD
    A["TCP Accept / UDP 首包"] --> B["TryConnectEndpoints()"]
    B --> C{"services 中存在该 svcPort?"}
    C -->|"否"| E1["返回 ErrMissingServiceEntry"]
    C -->|"是"| D{"endpoints 非空?"}
    D -->|"否"| E2["返回 ErrMissingEndpoints"]
    D -->|"是"| E{"policyMap 中存在策略?"}
    E -->|"否"| F["回退外层轮询"]
    E -->|"是"| G{"与 sessionAffinity:<br/>ClientIP 冲突?"}
    G -->|"是, 告警并跳过"| F
    G -->|"否"| H["policy.Pick()"]
    H -->|"成功"| I["得到目标端点"]
    H -->|"失败"| F
    F --> J["endpoints[state.index]<br/>index = (index+1) % len"]
    I --> K["dialEndpoint()"]
    J --> K
    K --> L{"端点节点名为空<br/>或等于本节点?"}
    L -->|"是"| M["net.Dial 走原生网络"]
    L -->|"否"| N["经 libp2p 隧道建流<br/>GetProxyStream"]
    M --> O["双工转发 ProxyConn"]
    N --> O
```

回退语义是设计上的防御层：`tryPickEndpoint()` 在三种情况下放弃 DR 策略——`policyMap` 无该服务条目（未声明 DestinationRule）、策略与 Service 的 `sessionAffinity: ClientIP` 冲突（记录 warning）、`Pick()` 返回错误。一旦 `picked == false`，流程落入 userspace proxier 内建的轮询逻辑 `state.endpoints[state.index]`，索引取模递增。这意味着：**未声明 DestinationRule 的服务默认就是轮询**；`ROUND_ROBIN` 策略条目本质上是一个"阻止其他策略、委托外层轮询"的标记。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L816-L899), [policy.go](pkg/loadbalancer/policy.go#L49-L53)

建连阶段隐藏了 EdgeMesh 的分布式本质：`dialEndpoint()` 将端点字符串 `nodeName:podName:ip:port` 解析后，若节点名为空或等于本节点则直接 `net.Dial`；否则通过 `tunnel.Agent.GetProxyStream()` 经 P2P 隧道建立流连接（返回的 `outConn` 既可能是 golang `net.Conn` 也可能是 libp2p `network.Stream`，二者接口同构）。整条链路还带有重试语义：拨号失败会按 `EndpointDialTimeouts` 序列休眠重试，并设置 `sessionAffinityReset` 重新选点。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L901-L968)

调用方全景如下：Agent 侧 TCP 代理传入原始连接（`cliReq` 为 nil，策略可按需从连接中读取 HTTP 请求），UDP 代理则只传源地址（`netConn` 与 `cliReq` 均为 nil）；网关侧 TCP/HTTP 复用已解析的 `UpgradeReq`。

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L96), [proxysocket.go](pkg/proxy/proxysocket.go#L182), [tcp.go](pkg/gateway/tcp.go#L22-L44)

## 三种策略的实现剖析

三种策略的复杂度差异极大，下表从实现方式、数据面行为与适用场景三个维度对比：

| 策略 | DestinationRule 写法 | `Pick()` 实现 | 生效范围 | 典型场景 |
| --- | --- | --- | --- | --- |
| ROUND_ROBIN | `simple: ROUND_ROBIN` | 空实现，恒返回错误，委托外层轮询 | TCP / UDP | 均匀分发，默认兜底 |
| RANDOM | `simple: RANDOM` | `rand.Int() % len(endpoints)` | TCP / UDP | 无状态请求的随机分发 |
| CONSISTENT_HASH | `consistentHash.httpHeaderName` 或 `consistentHash.useSourceIp` | xxhash 摘要 + 有界负载哈希环 `LocateKey` | TCP（HTTP 流量）；UDP 仅源 IP | 会话保持、缓存亲和 |

Sources: [policy.go](pkg/loadbalancer/policy.go#L18-L158), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L837-L899)

### 轮询（ROUND_ROBIN）：空实现的外层委托

`RoundRobinPolicy` 的 `Pick()` 是一个刻意的空实现——直接返回 `"call RoundRobinPolicy is forbidden"` 错误。结合上文回退语义可知，这个"失败"是协议化的：策略条目占据 `policyMap` 位置以阻止 RANDOM/CONSISTENT_HASH 介入，同时触发 `picked == false`，把实际轮询交给外层 `balancerState.index` 循环。这是一种"策略即声明、行为在外层"的委托模式，避免了重复实现一套轮询状态机。

Sources: [policy.go](pkg/loadbalancer/policy.go#L35-L57)

### 随机（RANDOM）：互斥锁保护的均匀抽样

`RandomPolicy` 用一把互斥锁保护 `rand.Int() % len(endpoints)`。锁的必要性来自 Go 标准库旧版全局 rand 的非线程安全语义，代价是高并发下存在锁竞争——但对于用户态代理的连接粒度而言可忽略。注意 `rand.Int()` 对端点数取模在大端点数下存在轻微的模偏差，工程上通常不构成可观测的不均匀。

Sources: [policy.go](pkg/loadbalancer/policy.go#L59-L82)

### 一致性哈希（CONSISTENT_HASH）：哈希键驱动的定向路由

`ConsistentHashPolicy` 是三者中唯一携带运行时状态的策略：一个哈希环 `hashRing` 和一个哈希键 `hashKey`。`Pick()` 的执行路径为：根据哈希键类型提取键值 → `LocateKey` 在环上定位成员 → 返回该端点。键值的提取分两类：

- **HTTP_HEADER**：取指定 HTTP 请求头的值。若上游未传入 `cliReq`（Agent 的 TCP 代理场景），策略会自行从原始连接 `http.ReadRequest` 解析出请求对象，并在返回值中带回该 `req`——因为连接字节已被消费，`TryConnectEndpoints` 建连后必须把这个已读的请求重新写回后端连接；
- **USER_SOURCE_IP**：取客户端源地址字符串；若上游未传 `srcAddr` 则从 `netConn.RemoteAddr()` 兜底获取。

Sources: [policy.go](pkg/loadbalancer/policy.go#L84-L142), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L924-L932)

DR 更新时 `Update()` 仅刷新哈希键（例如把 `httpHeaderName` 从一个头换成另一个头），哈希环保持不动；端点变化时 `Sync()` 增量更新环；策略销毁时 `Release()` 清空环成员。

Sources: [policy.go](pkg/loadbalancer/policy.go#L103-L158)

## 一致性哈希环：有界负载与增量同步

哈希环基于 `github.com/buraksezer/consistent v0.9.0` 库实现，哈希函数为 `xxhash.Sum64`。该库的特点是实现了 Google 的"有界负载一致性哈希"（Consistent Hashing with Bounded Loads）：负载因子 `Load` 约束了任一成员相对平均负载的上限，超出时新键会路由到次优成员，避免热点。环上的成员是 `ringItem` 类型，即前述 `nodeName:podName:ip:port` 端点字符串。

Sources: [hashring.go](pkg/loadbalancer/hashring.go#L13-L44), [go.mod](go.mod#L7)

环的构造参数来自 EdgeMesh Agent 配置文件（非 DestinationRule），默认值如下：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `partitionCount` | 100 | 哈希环分区数（决定键到分区的映射粒度） |
| `replicationFactor` | 10 | 每个分区的虚拟副本因子（影响负载波动与查找成本） |
| `load` | 1.25 | 有界负载上限（成员可承载的相对平均负载倍数） |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L256-L269), [default.go](pkg/apis/config/v1alpha1/default.go#L34-L41)

端点同步是增量的：`updateHashRing()` 先取环上现成员列表，与新端点列表做集合差（`sliceCompare` 返回 added/deleted 两个集合），只对差异执行 `Add/Remove`，避免全量重建导致键的重映射抖动。一个防御性细节：当端点列表为空时不能调用 `consistent.New(members, cfg)`——空成员会触发库内除零 panic（库的已知 issue），代码显式以 `consistent.New(nil, cfg)` 规避。

Sources: [hashring.go](pkg/loadbalancer/hashring.go#L38-L65), [util.go](pkg/loadbalancer/util.go#L134-L171)

## 使用方式：DestinationRule 编写要点

三个示例文件展示了与 Service/Deployment 同址声明的完整用法，DR 的 metadata.name 与 Service 名称保持一致是生效前提。三种策略的写法对比如下：

```yaml
# 随机（examples/hostname-lb-random.yaml 摘录）
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: hostname-lb-svc        # 必须等于 Service 名称
spec:
  host: hostname-lb-edge
  trafficPolicy:
    loadBalancer:
      simple: RANDOM
```

Sources: [hostname-lb-random.yaml](examples/hostname-lb-random.yaml#L45-L55)

```yaml
# 轮询（examples/hostname-lb-roundrobin.yaml 摘录）
spec:
  host: hostname-lb-svc
  trafficPolicy:
    loadBalancer:
      simple: ROUND_ROBIN
```

Sources: [hostname-lb-roundrobin.yaml](examples/hostname-lb-roundrobin.yaml#L45-L55)

```yaml
# 一致性哈希（examples/hostname-lb-consistenthash.yaml 摘录）
spec:
  host: hostname-lb-svc
  trafficPolicy:
    loadBalancer:
      consistentHash:
        httpHeaderName: User-Agent   # 以 User-Agent 头的值作为哈希键
```

Sources: [hostname-lb-consistenthash.yaml](examples/hostname-lb-consistenthash.yaml#L45-L56)

字段层面的支持矩阵（以解析代码为准）：

| DestinationRule 字段 | EdgeMesh 解析结果 | 支持情况 |
| --- | --- | --- |
| `simple: RANDOM` | `RANDOM` 策略 | ✅ 完整支持 |
| `simple: ROUND_ROBIN` | `ROUND_ROBIN`（委托外层轮询） | ✅ 完整支持 |
| `consistentHash.httpHeaderName` | `HashKey{HTTP_HEADER, 头名}` | ✅ 完整支持 |
| `consistentHash.useSourceIp` | `HashKey{USER_SOURCE_IP}` | ✅ 完整支持 |
| `consistentHash.httpCookie` | 明确不支持，日志报错 | ❌ |
| `simple: LEAST_REQUEST` 等 | `setLoadBalancerPolicy` default 分支拒绝 | ❌ 回退轮询 |

Sources: [hashring.go](pkg/loadbalancer/hashring.go#L83-L127), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L803-L813)

## 验证：负载均衡压测工具与结果

仓库提供了独立的压测工具 `tests/loadbalance`：它按输入的 Deployment/Service/DR YAML 在集群中创建资源，随后并发发起可配置数量的 HTTP 请求，按响应中的 Pod 主机名统计分布并自动清理资源。工具内部使用 istio client 直接创建/删除 DestinationRule，与 Agent 侧的观测方式对等。

Sources: [README.md](tests/loadbalance/README.md#L1-L26), [loadbalance.go](tests/loadbalance/loadbalance.go#L45-L98)

README 记录的基线结果显示两种策略均达到工程意义上的均匀：轮询 10000 次请求在 5 个 Pod 上的分布为 18.6% ~ 20.6%；随机为 18.1% ~ 23.1%（随机策略天然存在统计涨落，轮询则严格趋近 1/N）。这些数据可作为用户在生产前验证策略生效的参考基线。

Sources: [README.md](tests/loadbalance/README.md#L28-L52)

## 边界条件与已知限制

掌握以下边界可以避免多数配置失效问题。**协议与哈希键的匹配**：UDP 转发调用 `TryConnectEndpoints` 时 `netConn` 与 `cliReq` 均为 nil，因此一致性哈希在 UDP 服务上只有 `useSourceIp` 键可用（源地址来自 `cliAddr`）；`httpHeaderName` 键需要从连接读取 HTTP 请求，UDP 流量会解析失败并回退轮询。

Sources: [proxysocket.go](pkg/proxy/proxysocket.go#L182), [policy.go](pkg/loadbalancer/policy.go#L115-L133)

**与 Kubernetes 会话亲和的互斥**：DR 负载均衡策略与 Service 的 `sessionAffinity: ClientIP` 不能同时生效，代码在冲突时记录 warning 并让位于会话亲和逻辑；如需会话保持语义，应二选一。

Sources: [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L826-L829), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L863-L896)

**命名匹配与策略识别**：DR 与 Service 的关联依据 metadata.name（而非 spec.host），错名即静默失效（仅回退轮询）；`LEAST_REQUEST` 等未支持策略同样静默回退，需依赖日志（`unsupported loadBalance policy`）排障。此外，网关模式下 DR 策略同样生效，但网关的路由目标由 VirtualService 决定，负载均衡仅在其后的端点选择阶段介入——这部分细节属于网关页面的范畴。

Sources: [util.go](pkg/loadbalancer/util.go#L101-L132), [loadbalancer.go](pkg/loadbalancer/loadbalancer.go#L810-L813)

## 延伸阅读

负载均衡并非孤岛：策略选出的端点如何到达，取决于流量从哪里来、往哪里去。理解"iptables 如何把流量送进用户态代理"请阅读 [流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)；理解跨节点端点为何能经隧道建连请阅读 [P2P 隧道：基于 LibP2P 的跨子网通信](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；网关侧南北向流量与 VirtualService 路由解析请阅读 [边缘网关：南北向流量接入与 TLS 终结](10-bian-yuan-wang-guan-nan-bei-xiang-liu-liang-jie-ru-yu-tls-zhong-jie-http-tcp-xie-yi-chu-li)；`consistentHash` 参数在 ConfigMap 中的完整写法请参考 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)；压测工具的集群化用法请参考 [端到端测试：e2e 流量测试框架与负载均衡压测](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce)。