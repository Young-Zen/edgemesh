EdgeMesh 的配置不是单一文件，而是一条贯穿"部署期 → 运行期"的**三层配置流水线**：Helm Chart 参数负责生成 Kubernetes 资源（ConfigMap、Secret、DaemonSet/Deployment），ConfigMap 中的 YAML 配置文件在进程启动时与 Go 内置默认值合并，最后由运行时逻辑根据所在环境（云/边）自动注入派生字段。本文以源码为证据，逐一拆解 `edgemesh-agent` 与 `edgemesh-gateway` 的全部配置项——包括官方参考文档中未覆盖的字段、模板渲染的隐式行为以及容易踩坑的配置陷阱，是部署排障与深度定制的权威查阅手册。

## 配置体系总览：三层配置模型

EdgeMesh 采用典型的 KubeEdge 风格配置架构：**Helm values 只决定"部署什么"，ConfigMap YAML 决定"怎么运行"，Go 默认值兜底"没写的部分"**。理解这三层的职责边界，是正确配置的前提。

```mermaid
flowchart LR
    subgraph Deploy["部署期"]
        A["Helm values.yaml<br/>顶层参数 + modules"] -->|"go template 渲染"| B["ConfigMap<br/>{release}-agent-cfg<br/>键: edgemesh-agent.yaml"]
        A -->|"psk 值"| C["ConfigMap<br/>{release}-agent-psk"]
        A -->|"metaServerSecret"| D["Secret<br/>metaServer 证书"]
    end
    subgraph Runtime["运行期"]
        B -->|"挂载 /etc/edgemesh/config"| E["edgemesh-agent 进程"]
        C -->|"挂载 /etc/edgemesh"| E
        D -->|"挂载 /etc/edgemesh/metaserver"| E
        F["Go 内置默认值<br/>NewDefaultEdgeMeshAgentConfig"] -->|"yaml.Unmarshal 覆盖合并"| E
        G["环境变量<br/>NODE_NAME / NAMESPACE / KUBERNETES_PORT"] -->|"prepareRun 注入"| E
    end
```

三层各自的职责与代码锚点如下表所示。注意一个关键设计：进程启动时先构造**满配默认值对象**，再用 `yaml.Unmarshal` 将挂载的 YAML 覆盖进去——这意味着 YAML 中**未出现的字段自动回落到 Go 默认值**，这也是手动安装场景只需写极简配置的原因。

| 层次 | 载体 | 职责 | 关键代码 |
|------|------|------|----------|
| 部署层 | Helm values.yaml | 镜像版本、调度约束、PSK、relayNodes、模块开关透传 | values.yaml 中 `agent` 段与 `modules` 段 |
| 渲染层 | Helm templates | 将 values 渲染为 ConfigMap / Secret / DaemonSet 并挂载 | `04-configmap.yaml` 的条件渲染与 `05-daemonset.yaml` 的卷挂载 |
| 运行层 | ConfigMap YAML + Go 默认值 | 默认值合并、运行模式探测、派生字段注入 | `options.Config()` 与 `prepareRun()` |

Sources: [values.yaml](build/helm/edgemesh/values.yaml#L1-L53), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L9-L10), [default.go](pkg/apis/config/v1alpha1/default.go#L102-L140), [options.go](cmd/edgemesh-agent/app/options/options.go#L57-L64), [server.go](cmd/edgemesh-agent/app/server.go#L146-L200)

## 配置流转全链路

**部署期**，伞形 Chart `edgemesh`（Helm API v2）声明了两个子 Chart：`agent`（agent 子 Chart 自身 values 为空注释，全部值从父 Chart 继承）与 `spiderpool`（后者仅在 `agent.modules.edgeCNI.enable` 条件为真时随 EdgeCNI 一起安装）。父 Chart 渲染出三个配置载体：名为 `{release}-agent-cfg` 的主配置 ConfigMap（键为 `edgemesh-agent.yaml`）、名为 `{release}-agent-psk` 的 PSK ConfigMap（键为 `psk`），以及可选的 metaServer 证书 Secret。

Sources: [Chart.yaml](build/helm/edgemesh/Chart.yaml#L26-L31), [charts/agent/values.yaml](build/helm/edgemesh/charts/agent/values.yaml#L1-L2), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L216-L227)

**挂载期**，DaemonSet 将主配置 ConfigMap 挂载到容器 `/etc/edgemesh/config`，PSK ConfigMap 挂载到 `/etc/edgemesh`（键名 `psk` 恰好使文件路径命中代码默认值 `/etc/edgemesh/psk`），metaServer Secret 条件挂载到 `/etc/edgemesh/metaserver`。三个卷在同一目录树上**分层叠加**，这是路径设计上的刻意安排。

Sources: [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L51-L64), [default.go](pkg/apis/config/defaults/default.go#L55)

**启动期**，进程按固定顺序完成配置组装：① 从 `--config-file` 旗标（默认 `/etc/edgemesh/config/edgemesh-agent.yaml`）读取文件，`yaml.Unmarshal` 到预填好默认值的结构体；② 通过 `ValidateEdgeMeshAgentConfiguration` 校验；③ `prepareRun` 执行运行时注入——探测运行模式、必要时切换 metaServer 为 https、生成临时 kubeconfig、创建 edgemesh0 网桥设备并回填 DNS/Proxy 的 `listenInterface`、从环境变量读取节点名与命名空间写入各模块。此后各模块（EdgeDNS/EdgeProxy/EdgeTunnel/EdgeCNI）接收各自配置段完成注册。

Sources: [options.go](cmd/edgemesh-agent/app/options/options.go#L22-L64), [server.go](cmd/edgemesh-agent/app/server.go#L45-L60), [server.go](cmd/edgemesh-agent/app/server.go#L89-L143)

## Helm 参数参考：edgemesh 主 Chart（Agent 部署）

主 Chart 的 values 分为两组：**部署参数**（只影响 DaemonSet/ConfigMap 资源形态）与**配置透传参数**（`kubeAPIConfig`/`commonConfig`/`modules`，其结构与其在 ConfigMap 中的含义完全一致，由模板逐字段条件渲染）。部署参数如下表，其中 `psk` 必须用 `openssl rand -base64 32` 重新生成——官方 values 中自带的默认值仅是占位符。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `agent.image` | string | `kubeedge/edgemesh-agent:v1.17.0` | agent 镜像 |
| `agent.psk` | string | 占位密钥 | 隧道 PSK 密钥，渲染为独立 ConfigMap `{release}-agent-psk` |
| `agent.relayNodes` | list | 无 | **顶层参数**，渲染进 `edgeTunnel.relayNodes`，与配置文件中的同名段等价 |
| `agent.metaServerSecret` | string | 无 | 存放 metaServer 证书的 Secret 名，设置后挂载至 `/etc/edgemesh/metaserver` |
| `agent.resources` | object | limits 1 CPU/256Mi，requests 0.5 CPU/128Mi | 容器资源配额 |
| `agent.affinity` / `agent.nodeSelector` / `agent.tolerations` | object | 空 | 原样透传给 DaemonSet 的调度字段 |

Sources: [values.yaml](build/helm/edgemesh/values.yaml#L1-L53), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L21-L29), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L216-L227)

官方推荐的安装方式通过 `--set` 注入 PSK 与中继节点，多中继节点时以索引区分。渲染配置透传段时，模板对每个字段都使用 `{{- if }}` 条件判断——**这意味着假值（false/0/空串）不会写进 ConfigMap**，详见后文陷阱章节。

```
helm install edgemesh --namespace kubeedge \
--set agent.psk=<your psk string> \
--set agent.relayNodes[0].nodeName=k8s-master,agent.relayNodes[0].advertiseAddress="{1.1.1.1}" \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh.tgz
```

Sources: [README.md](build/helm/edgemesh/README.md#L9-L35), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L11-L55)

## Helm 参数参考：edgemesh-gateway Chart

Gateway Chart 是**单层扁平结构**（无子 Chart），参数直接位于 values 顶层。它与 Agent 的核心差异在于：用 `nodeName` 通过 Pod 的 `spec.nodeName` 强制绑定网关所在节点（这是南北向流量入口的物理锚点），并且 modules 段只含 `edgeGateway` 与 `edgeTunnel` 两个模块。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `image` | string | `kubeedge/edgemesh-gateway:v1.17.0` | gateway 镜像 |
| `nodeName` | string | `"your node name"` | 部署节点名，写入 `spec.nodeName`；为空时回落到 nodeSelector/affinity |
| `psk` | string | 占位密钥 | 渲染为 ConfigMap `{release}-psk` |
| `relayNodes` | list | 无 | 顶层中继节点表 |
| `metaServerSecret` | string | 无 | metaServer 证书 Secret |
| `resources` / `affinity` / `nodeSelector` / `tolerations` | object | 同 agent | Deployment 资源与调度 |
| `modules.edgeGateway` / `modules.edgeTunnel` | object | `enable: true` | 与 ConfigMap 含义一致，逐字段条件渲染 |

Sources: [values.yaml](build/helm/edgemesh-gateway/values.yaml#L1-L36), [05-deployment.yaml](build/helm/edgemesh-gateway/templates/05-deployment.yaml#L20-L43)

Gateway 的安装命令与 Agent 同构，但额外需要 `nodeName`：

```
helm install edgemesh-gateway --namespace kubeedge \
--set nodeName=k8s-master \
--set psk=<your psk string> \
--set relayNodes[0].nodeName=k8s-master,relayNodes[0].advertiseAddress="{1.1.1.1}" \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh-gateway.tgz
```

Sources: [README.md](build/helm/edgemesh-gateway/README.md#L9-L38)

## ConfigMap 配置参考：edgemesh-agent-cfg

主配置文件的顶层结构由 `EdgeMeshAgentConfig` 类型定义：`kubeAPIConfig`（集群连接）+ `commonConfig`（全模块公共项）+ `modules`（四个模块段）。**官方完整示例**见仓库参考文档，以下按字段逐一给出语义与默认值（默认值均以 Go 代码为准，而非 YAML 示例中的取值）。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L10-L21), [config-items.md](docs/reference/config-items.md#L43-L112)

### kubeAPIConfig：集群连接与 metaServer

这是最重要的公共段：EdgeMode 下 agent 通过 EdgeCore 的 metaServer 访问云端 API（免 kubeconfig 直连），ManualMode 下直连 API Server。`mode` 字段由系统自动推导，**不允许手动配置**。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `master` | string | `""` | API Server 地址；设置后运行时强制进入 ManualMode |
| `contentType` | string | `application/vnd.kubernetes.protobuf` | 与 apiserver 的消息编码；EdgeMode 下被强制改写为 JSON（KubeEdge 元数据通道限制） |
| `qps` / `burst` | int | 100 / 200 | client-go 限流参数 |
| `kubeConfig` | string | `""` | kubeconfig 路径；EdgeMode 下运行时自动生成临时文件并回填此字段 |
| `mode` | enum | 自动检测 | `CloudMode` / `EdgeMode` / `ManualMode`，禁止手配 |
| `metaServer.server` | string | `http://127.0.0.1:10550` | EdgeCore metaServer 地址 |
| `metaServer.security.requireAuthorization` | bool | false | 开启后运行时将 server 的 `http://` 自动替换为 `https://` |
| `metaServer.security.insecureSkipTLSVerify` | bool | false | 是否跳过 TLS 校验 |
| `metaServer.security.tlsCaFile` / `tlsCertFile` / `tlsPrivateKeyFile` | string | `/etc/edgemesh/metaserver/` 下的 rootCA.crt、server.crt、server.key | TLS 三件套路径 |
| `deleteKubeConfig` | bool | false | 是否在用后删除 kubeconfig 文件以提升安全性 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L56-L113), [default.go](pkg/apis/config/v1alpha1/default.go#L14-L32), [server.go](cmd/edgemesh-agent/app/server.go#L150-L170), [default.go](pkg/apis/config/defaults/default.go#L32-L36)

### commonConfig：网桥设备与 pprof

`prepareRun` 会用这两个参数创建 edgemesh0 虚拟网桥（DNS 与 Proxy 模块的流量劫持入口），并把设备名回填为两个模块的 `listenInterface`。`pprofConfig` 在 prepareRun 最先执行，`EnableProfiling: true` 时于 `ProfilingAddress:ProfilingPort` 暴露 `/debug/pprof` 端点；nil 或 false 时完全不启动。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `bridgeDeviceName` | string | `edgemesh0` | 创建的网桥设备名 |
| `bridgeDeviceIP` | string | `169.254.96.16` | 绑定到网桥的 IP（链路本地段，避开业务网段） |
| `pprofConfig.enableProfiling` | bool | false（未配置即不启动） | 是否开启 pprof HTTP 服务 |
| `pprofConfig.profilingAddress` / `profilingPort` | string / int | 未设默认值 | pprof 监听地址与端口 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L115-L125), [types.go](pkg/apis/config/v1alpha1/types.go#L360-L367), [default.go](pkg/apis/config/defaults/default.go#L26-L27), [server.go](cmd/edgemesh-agent/app/server.go#L172-L178), [profile.go](pkg/profile/profile.go#L38-L56)

### modules.edgeDNS 与 cacheDNS：节点级 DNS

EdgeDNS 在边缘节点上替代 CoreDNS 响应边缘应用的域名解析。注意 `enable` 的实际取值受运行模式覆盖：**EdgeMode 下无论配置写什么，运行时都会强制置 true**（边缘无法直连集群 DNS），CloudMode 下强制置 false。`cacheDNS` 提供节点本地 DNS 缓存，`autoDetect: true` 时自动探测上游集群 DNS 地址，此时 `upstreamServers` 可不填。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `edgeDNS.enable` | bool | false | 模块开关（被运行模式覆盖，见上） |
| `edgeDNS.listenPort` | int | 53 | DNS 监听端口 |
| `edgeDNS.listenInterface` | string | 系统注入 | 禁止手配，运行时回填为网桥设备名 |
| `cacheDNS.enable` | bool | false | 节点本地缓存 DNS 开关 |
| `cacheDNS.autoDetect` | bool | true | 自动探测上游 ClusterDNS 地址 |
| `cacheDNS.upstreamServers` | []string | 无 | 上游 DNS 地址列表（autoDetect 关闭时手填） |
| `cacheDNS.cacheTTL` | int | 30 | 缓存条目存活时间（秒） |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L127-L158), [default.go](pkg/apis/config/v1alpha1/default.go#L115-L123), [server.go](cmd/edgemesh-agent/app/server.go#L180-L181)

### modules.edgeProxy：流量代理与负载均衡

EdgeProxy 是 iptables 劫持 + 用户态转发的引擎，包含 socks5 子代理、负载均衡策略与服务过滤模式三块。`serviceFilterMode` 决定哪些 Service 交给 EdgeMesh 代理（与 kube-proxy 共存的关键开关）：默认模式过滤**带有** `service.edgemesh.kubeedge.io/service-proxy-name` 标签的 Service，反向模式则只代理**不带**该标签的 Service。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `edgeProxy.enable` | bool | false | 模块开关 |
| `edgeProxy.listenInterface` | string | 系统注入 | 禁止手配，运行时回填为网桥设备名 |
| `socks5Proxy.enable` | bool | false | Socks5 代理服务器开关 |
| `socks5Proxy.listenPort` | int | 10800 | Socks5 监听端口 |
| `socks5Proxy.nodeName` / `namespace` | string | 系统注入 | 禁止手配，来自环境变量 |
| `loadBalancer.consistentHash.partitionCount` | int | 100 | 一致性哈希环分区数 |
| `loadBalancer.consistentHash.replicationFactor` | int | 10 | 哈希环虚拟节点复制因子 |
| `loadBalancer.consistentHash.load` | float | 1.25 | 有界负载系数 |
| `serviceFilterMode` | enum | `FilterIfLabelExists` | 可选 `FilterIfLabelDoesNotExists` |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L160-L192), [types.go](pkg/apis/config/v1alpha1/types.go#L243-L269), [default.go](pkg/apis/config/v1alpha1/default.go#L34-L41), [default.go](pkg/apis/config/defaults/default.go#L46-L48), [default.go](pkg/apis/config/defaults/default.go#L65-L66)

### modules.edgeTunnel：P2P 隧道（字段最多的一段）

EdgeTunnel 基于 LibP2P 构建跨子网隧道，配置项数量居各模块之首。特别说明两处**代码默认值与注释/示例不一致**的地方：`maxCandidates` 注释写"default 5"但代码默认 15；`tunnelLimitConfig.enable` 代码默认 true 而官方示例写 false。以代码为准。`metricConfig` 仅存在于代码定义中（Prometheus 指标端口），官方参考文档尚未收录。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enable` | bool | false | 模块开关 |
| `listenPort` | int | 20006 | P2P 隧道监听端口 |
| `transport` | string | `tcp` | 隧道传输协议 |
| `rendezvous` | string | `EDGEMESH_PLAYGOUND` | LibP2P 节点分组的唯一标识串 |
| `relayNodes[].nodeName` / `advertiseAddress` | list | 无 | 中继节点表：节点名 + 对外通告地址列表 |
| `enableIpfsLog` | bool | false | 是否输出 ipfs 日志（排障用） |
| `maxCandidates` | int | **15**（代码）/ 注释写 5 | 缓冲的中继候选节点数 |
| `heartbeatPeriod` | int | 120 | 与中继对端保活的心跳周期（秒） |
| `finderPeriod` | int | 60 | 中继查找器的执行周期（秒） |
| `psk.enable` | bool | true | LibP2P 私有网络保护器开关 |
| `psk.path` | string | `/etc/edgemesh/psk` | PSK 文件路径（与 Helm 渲染的 ConfigMap 路径吻合） |
| `tunnelLimitConfig.enable` | bool | **true**（代码） | 流数限制总开关 |
| `tunnelLimitConfig.tunnelBaseStreamIn` / `tunnelBaseStreamOut` | int | 10240 / 10240 | 全局入/出向流上限 |
| `tunnelLimitConfig.tunnelPeerBaseStreamIn` / `tunnelPeerBaseStreamOut` | int | 1024 / 1024 | 单对端入/出向流上限 |
| `listenInterfaces` | string | `*` | 隧道监听的网卡，逗号分隔如 `"lo,eth0"`；默认自动过滤 docker/edgemesh/tunl/flannel/cni/br/kube-ipvs 前缀网卡 |
| `extraFilteredInterfaces` | string | `""` | 在默认过滤清单之外追加排除的网卡 |
| `metricConfig.enable` / `port` | bool / int | false / 9999 | Prometheus 指标端点（仅代码定义） |
| `mode` / `nodeName` / `configPath` | - | 系统注入 | 禁止手配 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L271-L324), [types.go](pkg/apis/config/v1alpha1/types.go#L326-L358), [default.go](pkg/apis/config/v1alpha1/default.go#L49-L79), [defaults/default.go](pkg/apis/config/defaults/default.go#L54-L71), [types.go](pkg/apis/config/v1alpha1/types.go#L369-L375)

### modules.edgeCNI：跨子网 TUN 网络

EdgeCNI 部署时必须提供 `meshCIDRConfig`（云端与边缘 Pod 网段），用于 TUN 设备的封装路由判断；开启 Helm 安装时还会联动安装 spiderpool 子 Chart。`encapsulationIP` 与 `tunMode` 标注为禁止手配的内部字段。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enable` | bool | false | 模块开关（Helm 下同时触发 spiderpool 子 Chart） |
| `meshCIDRConfig.cloudCIDR` | []string | 无（必填） | 云端 Pod 网段，支持多网络如 `10.244.36.0/24` |
| `meshCIDRConfig.edgeCIDR` | []string | 无（必填） | 边缘 Pod 网段，支持多个如 `10.244.13.0/24,10.244.15.0/24` |
| `encapsulationIP` / `tunMode` | - | 系统管理 | 禁止手配 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L194-L220), [Chart.yaml](build/helm/edgemesh/Chart.yaml#L26-L31), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L200-L215)

## ConfigMap 配置参考：edgemesh-gateway-cfg

Gateway 主配置由 `EdgeMeshGatewayConfig` 定义：`kubeAPIConfig`（与 agent 完全同构）+ `modules.edgeGateway` + `modules.edgeTunnel`（与 agent 的 edgeTunnel 复用同一类型）+ 顶层 `pprofConfig`。`edgeGateway` 的核心是**监听范围三元组**——`nic`/`includeIP`/`excludeIP` 均支持逗号分隔列表与 `*` 通配，用于在多网卡节点上精确圈定网关监听面。

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `edgeGateway.enable` | bool | false | 网关模块开关 |
| `edgeGateway.nic` | string | `*` | 监听的网卡，空或 `*` 为全部，如 `"lo,eth0"` |
| `edgeGateway.includeIP` | string | `*` | 需要监听的主机 IP，如 `"192.168.1.56,10.3.2.1"` |
| `edgeGateway.excludeIP` | string | `*`（不排除） | 排除的 IP，如 `"10.0.0.1"` |
| `edgeGateway.loadBalancer` | object | 同 edgeProxy 的默认 | 一致性哈希参数复用同一类型 |
| `pprofConfig.*` | object | 同 agent | gateway 的 pprof 位于顶层而非 commonConfig |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L35-L54), [types.go](pkg/apis/config/v1alpha1/types.go#L222-L241), [default.go](pkg/apis/config/v1alpha1/default.go#L142-L164), [config-items.md](docs/reference/config-items.md#L114-L171)

网卡过滤的实际写法可参考仓库示例（注意示例中的 `networking` 包装层是旧格式，直接编辑 ConfigMap 时应以 `modules` 为准）：

Sources: [edgemesh.yaml](examples/nic-includ-exclude/edgemesh.yaml#L1-L6)

## 默认值与运行模式自动配置

EdgeMesh 用一个环境变量完成**云边角色自感知**：容器内存在 `KUBERNETES_PORT` 即为 CloudMode（kubelet 会注入该变量，而 KubeEdge edged 不会），否则为 EdgeMode。该结果写入 `kubeAPIConfig.mode` 并驱动两种模式的差异化初始化，用户无需（也不能）手动指定。

| 运行模式 | 触发条件 | 自动行为 |
|----------|----------|----------|
| EdgeMode | 容器无 `KUBERNETES_PORT` | `contentType` 强制改写为 `application/json`（protobuf 在元数据通道不可用）；`edgeDNS.enable` 强制置 true；运行时生成临时 kubeconfig 供 client-go 使用 |
| CloudMode | 容器有 `KUBERNETES_PORT` | `edgeDNS.enable` 强制置 false（云端可直接用 CoreDNS/kube-dns） |
| ManualMode | 配置了 `master` 或 `kubeConfig` | 跳过 metaServer 通道，直连 API Server；运行时检测到即覆盖模式判定 |

Sources: [default.go](pkg/apis/config/v1alpha1/default.go#L166-L196), [server.go](cmd/edgemesh-agent/app/server.go#L150-L170)

`prepareRun` 完成的**运行时字段注入**清单如下——这些字段在配置文件中标注"do not allow users to configure manually"，即使手写也会被覆盖：

| 注入目标 | 注入值 | 来源 |
|----------|--------|------|
| `edgeDNS.listenInterface` / `edgeProxy.listenInterface` | 网桥设备名（默认 edgemesh0） | `commonConfig` |
| `edgeDNS.kubeAPIConfig` | 顶层 kubeAPIConfig 的引用 | 配置继承 |
| `edgeProxy.loadBalancer.nodeName` / `socks5Proxy.nodeName` | 节点名 | DaemonSet downward API 注入的 `NODE_NAME` 环境变量 |
| `socks5Proxy.namespace` | 命名空间 | `NAMESPACE` 环境变量 |
| `edgeTunnel.nodeName` | 节点名 | 同上 |
| `edgeTunnel.mode` | `ServerAndClient` | 硬编码 |

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L172-L200), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L35-L43)

此外，二进制内置两个**自省旗标**，无需部署即可查看配置基线：`--min-config` 打印最小可运行配置（仅 edgeProxy/edgeTunnel 开关与占位 relayNodes），`--default-config` 打印完整默认配置。二者均由 `NewEdgeMeshAgentCommand` 注册，是排查"配置没生效"问题的第一手工具。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L40-L43), [default.go](pkg/apis/config/v1alpha1/default.go#L81-L100)

## 典型配置场景对照

**场景一：启用 Socks5 代理。** Helm 路线通过 `--set` 注入，配置文件路线直接编辑 ConfigMap 后重启 Pod。注意 ConfigMap 是 DaemonSet 卷挂载，修改后需等 kubelet 同步（约 1 分钟）并重启 agent Pod。

```yaml
# ConfigMap 路线：kubectl edit cm edgemesh-agent-cfg -n kubeedge
modules:
  edgeProxy:
    enable: true
    socks5Proxy:
      enable: true
      listenPort: 10800
```

Sources: [config-items.md](docs/reference/config-items.md#L75-L79), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L51-L53)

**场景二：配置中继节点。** Helm 路线必须使用**顶层** `relayNodes` 参数（values 注释明确其与 `edgeTunnel.relayNodes` 等价，模板从 `.Values.relayNodes` 取值渲染）；配置文件路线直接写 `modules.edgeTunnel.relayNodes` 列表，每个节点可通告多个地址。

Sources: [values.yaml](build/helm/edgemesh/values.yaml#L18-L26), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L147-L156)

**场景三：边缘 CNI 网段声明。** 开启 edgeCNI 必须同时给出云/边 Pod 网段，Helm 路线使用顶层 `cloudCIDR`/`edgeCIDR` 参数渲染进 `meshCIDRConfig`，且 spiderpool 子 Chart 会随之自动安装。

Sources: [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L200-L215), [Chart.yaml](build/helm/edgemesh/Chart.yaml#L29-L31)

## 配置陷阱与最佳实践

**陷阱一：Helm 模板的假值吞没（最高频坑）。** 渲染模板中每个字段都被 `{{- if }}` 包裹，因此 `--set` 传入的 false/0/空串会被整体跳过、不写入 ConfigMap，字段随即回落到 Go 默认值。后果是：**凡 Go 默认值为 true 的开关，无法通过 Helm 关闭**——典型如 `edgeTunnel.psk.enable`（代码默认 true）与 `tunnelLimitConfig.enable`（代码默认 true）。需要关闭它们时，唯一可靠途径是直接修改渲染后的 ConfigMap。反之，`enable: false` 的模块开关不受影响（默认本就是 false）。

Sources: [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L166-L174), [default.go](pkg/apis/config/v1alpha1/default.go#L60-L70)

**陷阱二：Gateway 的 relayNodes 渲染条件错位。** Agent 模板的判断与取值都来自顶层 `.Values.relayNodes`；而 Gateway 模板的**判断条件**检查 `.Values.modules.edgeTunnel.relayNodes`，**取值来源**却是顶层 `.Values.relayNodes`——只设顶层参数时条件不成立，中继节点不会渲染。Gateway 用户应通过 `helm template` 预览渲染结果，或将 relayNodes 直接写入 ConfigMap。

Sources: [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L147-L156), [04-configmap.yaml](build/helm/edgemesh-gateway/templates/04-configmap.yaml#L105-L114)

**陷阱三：PSK 与配置文件共用目录树的叠加挂载。** PSK ConfigMap 挂载在 `/etc/edgemesh`，主配置挂载在子路径 `/etc/edgemesh/config`，metaServer 证书挂载在 `/etc/edgemesh/metaserver`——三个卷在父目录上逐层覆盖，不要试图把自定义文件放在这些路径上，会与卷挂载冲突。

Sources: [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L51-L64)

**陷阱四：手动安装与 Helm 安装的 ConfigMap 差异。** 手动安装模板只含 `modules` 两个开关段与 PSK ConfigMap（其余全部依赖 Go 默认值），且 ConfigMap 名固定为 `edgemesh-agent-cfg`/`edgemesh-agent-psk`（Helm 版带 release 前缀）。若从 Helm 迁移到手动安装，注意名称与字段完整性的差异。

Sources: [04-configmap.yaml](build/agent/resources/04-configmap.yaml#L1-L38)

**最佳实践**：修改任何配置前，先用 `--default-config` 确认字段默认值；Helm 变更后用 `helm template` 审查实际渲染产物；涉及模式相关的隐式行为（EdgeDNS 强制开关、contentType 改写）时，先在日志中确认 `edgemesh-agent running on <Mode>` 的模式判定。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L40-L43), [server.go](cmd/edgemesh-agent/app/server.go#L98)

## 延伸阅读

配置项是所有功能模块的入口。若需理解各配置段的**运行时语义**，建议按以下路径深入：`edgeTunnel` 段的打洞与中继机制见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；`serviceFilterMode` 的共存原理见 [混合代理：与 kube-proxy 共存及服务过滤机制](12-hun-he-dai-li-yu-kube-proxy-gong-cun-ji-fu-wu-guo-lu-ji-zhi)；`psk` 的密钥生成与安全模型见 [安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)；`edgeGateway` 的流量接入原理见 [边缘网关：南北向流量接入与 TLS 终结（HTTP/TCP 协议处理）](10-bian-yuan-wang-guan-nan-bei-xiang-liu-liang-jie-ru-yu-tls-zhong-jie-http-tcp-xie-yi-chu-li)。若要追溯本文所有默认值的**类型定义源头与模块化设计**，请继续阅读下一篇 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-ku-hua-pei-zhi-she-ji)；初次部署操作步骤则回看 [快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang)。