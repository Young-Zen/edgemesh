在云边网络不互通的物理约束下，任何"活在 Kubernetes 生态里"的边缘应用都面临同一个问题：拿不到元数据。EdgeMesh 的 agent 本身就是一个依赖 Service、Endpoints、DestinationRule 等元数据驱动的数据面组件，因此**边缘 Kube-API 端点**（Edge Kube-API Endpoint）是部署 EdgeMesh 前必须打通的第一条通道。本页从问题定义出发，剖析 edgemesh-agent 侧的对接实现原理，给出四步启用指南与 HTTPS 安全加固方案，并附配置项速查与排错清单。

阅读路径：上一页[快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang)介绍了安装方式，本页补齐其前置的 KubeEdge 配置；完成本页配置后，可前往[功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li)验证转发效果。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L1-L9)、[README.md](docs/guide/README.md#L9-L13)

## 为什么需要边缘 Kube-API 端点

Kubernetes 生态的可扩展性建立在 CRD 与 Controller 机制之上，而几乎所有生态内应用——从 kube-proxy、Flannel 到 EdgeMesh 自己——都通过访问 kube-apiserver 获取 Service、Pod、Job、Deployment 等基本元数据。在边缘计算场景中，边缘节点通常与云端网络不互通，无法直连云上的 kube-apiserver，导致被调度到边缘的 Kubernetes 应用因元数据缺失而无法正常工作。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L3-L9)

EdgeMesh 对元数据的依赖是代码级可验证的事实：agent 启动时会基于 `KubeAPIConfig` 同时构建 **kubernetes 客户端与 Istio 客户端**（后者用于读取 DestinationRule 等负载均衡策略），并透传 QPS/Burst/ContentType 参数——也就是说，agent 每一个模块（EdgeDNS、EdgeProxy、EdgeCNI）的运转都以元数据通道为前提。

Sources: [kube.go](pkg/clients/kube.go#L21-L40)、[server.go](cmd/edgemesh-agent/app/server.go#L128-L143)

好在 KubeEdge >= v1.7.0 提供了边缘 Kube-API 端点能力：云端由 **dynamicController** 模块负责元数据同步，边缘由 edgecore 内置的 **metaServer** 模块（默认监听 `127.0.0.1:10550`）对外提供与 kube-apiserver 语义兼容的标准 K8s API。对 client-go 而言，metaServer 就是一个"本地的 kube-apiserver"，边缘应用无需任何改造即可无感知运行。下图描述了这条云边元数据通道的全貌：云端元数据的权威来源是 kube-apiserver，dynamicController 与边缘 metaServer 之间通过云边隧道做 List/Watch 级别的元数据同步，而 agent 等边缘应用只与 localhost 上的 metaServer 通信，完全不感知云边链路的存在。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L9)、[default.go](pkg/apis/config/defaults/default.go#L32)、[README.md](docs/guide/README.md#L7-L12)

```mermaid
flowchart TB
    subgraph CLOUD["云端（控制平面）"]
        API["kube-apiserver<br/>（元数据权威来源）"]
        DC["cloudcore · dynamicController 模块"]
        API --- DC
    end
    subgraph EDGE["边缘节点（数据平面，hostNetwork）"]
        MS["edgecore · metaServer 模块（端口 10550）"]
        AGENT["edgemesh-agent<br/>kubeClient + istioClient"]
        APP["其他边缘 Kubernetes 应用"]
        AGENT --- MS
        APP -.同样可复用.- MS
    end
    DC <-- "云边隧道：List / Watch 元数据同步" --> MS
    AGENT <-- "标准 K8s API 语义" --> MS
```

> 阅读提示：图中"云边隧道"是 KubeEdge 自身的云边消息通道（cloudCore ↔ edgeCore），并非 EdgeMesh 的 P2P 隧道；后者在[P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)中单独讨论。

## Agent 侧实现原理：模式检测与临时 kubeconfig

edgemesh-agent 并不要求用户手工指定"连云还是连边"，它通过**运行模式自动检测**完成决策。检测逻辑利用了一个平台差异：真实 kubelet 会向容器注入 `KUBERNETES_PORT` 环境变量，而 KubeEdge 的轻量引擎 edged 不会注入——因此"有无该环境变量"即可区分云端节点与边缘节点。检测发生在默认配置构造阶段，并被写入 `KubeAPIConfig.Mode`。

Sources: [default.go](pkg/apis/config/v1alpha1/default.go#L166-L176)、[default.go](pkg/apis/config/defaults/default.go#L38-L40)

| 运行模式 | 判定条件 | 元数据来源 | 典型场景 |
|---|---|---|---|
| ManualMode | 用户显式配置了 `master` 或 `kubeConfig` | 用户指定的 kube-apiserver | 云端调试、显式指定 API Server |
| CloudMode | 检测到 `KUBERNETES_PORT`（kubelet 注入） | 集群内 ServiceAccount → kube-apiserver | 部署在云端节点的 agent |
| EdgeMode | 未检测到 `KUBERNETES_PORT`（edged 不注入） | edgecore metaServer `127.0.0.1:10550` | 部署在边缘节点的 agent |

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L151-L153)、[default.go](pkg/apis/config/v1alpha1/default.go#L166-L176)

确认进入 **EdgeMode** 后，`prepareRun` 阶段完成两件事。其一是**协议升级**：若 metaServer 的安全特性 `requireAuthorization` 已开启，程序自动把地址中的 `http://` 替换为 `https://`；其二是**临时 kubeconfig 生成**：调用 `GenerateKubeClientConfig` 在本地工作目录落盘一个名为 `kubeconfig` 的文件（已存在则复用），其中 cluster.server 直接指向 metaServer 地址，随后把 `KubeAPIConfig.KubeConfig` 指向该文件，供后续 client-go 构建使用。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L153-L169)、[util.go](pkg/util/util.go#L63-L86)、[default.go](pkg/apis/config/defaults/default.go#L30)

这份临时 kubeconfig 的内容因安全模式而异：未启用认证时仅含 metaServer 地址；启用后，客户端凭据取自 ServiceAccount Token（路径 `/var/run/secrets/kubernetes.io/serviceaccount/token`），TLS 校验则分两条路径——`insecureSkipTLSVerify: true` 时跳过服务端证书校验，否则挂载 CA 根证书并附带客户端证书/私钥（即双向认证）。此外，EdgeMode 下 agent 会强制将 ContentType 切换为 `application/json`，因为 metaServer 不支持 protobuf 编码（对应 KubeEdge issue #3041）；同时自动启用 EdgeDNS 模块，让边缘应用的域名解析也走本地。

Sources: [util.go](pkg/util/util.go#L21-L61)、[default.go](pkg/apis/config/v1alpha1/default.go#L182-L189)

还有一个容易被忽略的部署细节：agent 的 DaemonSet 以 `hostNetwork: true` 运行，agent 容器与宿主机上的 edgecore 共享网络命名空间——这正是 agent 能以 `127.0.0.1:10550` 访问 metaServer 的物理前提。若脱离 hostNetwork 部署，该地址将指向容器自身回环地址，元数据通道随即中断。

Sources: [05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L20)

```mermaid
flowchart TD
    S["edgemesh-agent 启动"] --> L1["加载默认配置<br/>NewDefaultEdgeMeshAgentConfig"]
    L1 --> M["DetectRunningMode<br/>检查 KUBERNETES_PORT 环境变量"]
    M --> P{"master 或 kubeConfig<br/>被显式配置？"}
    P -- "是" --> MAN["ManualMode<br/>直连用户指定的 kube-apiserver"]
    P -- "否" --> E{"运行模式？"}
    E -- "CloudMode" --> CL["集群内 ServiceAccount<br/>访问 kube-apiserver"]
    E -- "EdgeMode" --> ED{"requireAuthorization<br/>= true？"}
    ED -- "是" --> HTTPS["metaServer 地址<br/>http 替换为 https"]
    ED -- "否" --> HTTP["保持 http://127.0.0.1:10550"]
    HTTPS --> GEN["生成临时 kubeconfig（文件名 kubeconfig）<br/>server 指向 metaServer"]
    HTTP --> GEN
    GEN --> CLI["clients.NewClients<br/>构建 kubeClient 与 istioClient"]
    MAN --> CLI
    CL --> CLI
    CLI --> MOD["注册并启动 EdgeDNS / EdgeProxy /<br/>EdgeTunnel / EdgeCNI 模块"]
```

## 快速上手：四步启用元数据通道

启用过程本质上是"云端开闸、边缘立户、旁路配置、闭环验证"四步。前置依赖为 KubeEdge >= v1.7.0；官方安装前提清单中，"开启 Edge Kube-API 端点服务"正是部署 EdgeMesh 的第三个前置步骤，足见其地位。

Sources: [README.md](docs/guide/README.md#L7-L15)、[README.md](docs/guide/README.md#L32-L34)

```mermaid
flowchart LR
    A["步骤1 云端<br/>开启 dynamicController<br/>重启 cloudcore"] --> B["步骤2 边缘<br/>开启 metaServer<br/>重启 edgecore"]
    B --> C["步骤3 边缘<br/>配置 clusterDNS / clusterDomain<br/>重启 edgecore"]
    C --> D["步骤4 验证<br/>curl 127.0.0.1:10550/api/v1/services"]
    D --> E["继续部署 edgemesh-agent"]
```

**步骤 1：云端开启 dynamicController。** 在 `/etc/kubeedge/config/cloudcore.yaml` 中将 `modules.dynamicController.enable` 设为 `true`，重启 cloudcore 生效。若 cloudcore 由 keadm 安装，可在 init 命令中通过 `--set cloudCore.modules.dynamicController.enable=true` 直接启用；若由 Helm 安装，则编辑 `kubeedge` 命名空间下的 `cloudcore` ConfigMap 后重启 cloudcore Pod。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L13-L35)

**步骤 2：边缘开启 metaServer。** 在 `/etc/kubeedge/config/edgecore.yaml` 中将 `modules.metaManager.metaServer.enable` 设为 `true`，重启 edgecore。注意若 KubeEdge < v1.8.0，还需将旧版 `edgeMesh` 模块显式关闭（`edgeMesh.enable: false`），避免新旧组件端口冲突。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L37-L50)

**步骤 3：边缘配置 clusterDNS 与 clusterDomain。** 在 `edged` 模块下设置 `clusterDNS: 169.254.96.16` 与 `clusterDomain: cluster.local`（KubeEdge >= v1.12.0 时配置位置移至 `edged.tailoredKubeletConfig` 下）。官方文档特别提示：这一步与边缘 Kube-API 端点本身无关，它是为了让边缘应用的 DNS 请求能命中 agent 内置的 EdgeDNS 服务；`169.254.96.16` 恰好等于 `commonConfig.bridgeDeviceIP` 的默认值，若修改必须保持两处一致。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L52-L82)、[default.go](pkg/apis/config/defaults/default.go#L27)

**步骤 4：验证端点。** 在边缘节点执行 `curl 127.0.0.1:10550/api/v1/services`，若返回形如 `{"apiVersion":"v1","items":[...]}` 的 Service 列表 JSON，说明通道已打通。官方给出两条失败信号：返回值为空列表，或响应耗时接近 10 秒——两者都意味着 dynamicController/metaServer 配置有误或云边隧道异常，需回到前两步复查。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L84-L95)

不同 KubeEdge 版本间的行为差异汇总如下，排查环境问题时可对照：

| KubeEdge 版本 | 行为差异 |
|---|---|
| >= v1.7.0 | 具备边缘 Kube-API 端点能力（EdgeMesh 的最低依赖版本） |
| < v1.8.0 | 需同时关闭旧版 edgeMesh 模块 |
| < v1.12.0 | clusterDNS / clusterDomain 直接配置在 `edged` 下 |
| >= v1.12.0 | clusterDNS / clusterDomain 移至 `edged.tailoredKubeletConfig`；metaServer 支持 HTTPS 安全加固 |

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L37-L77)、[edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L97-L99)

## 安全加固：HTTPS 与证书认证

自 KubeEdge v1.12.0 起，边缘 Kube-API 端点支持基于 TLS 的安全访问（对应 kubeedge issue #4108）。加固分两侧：**KubeEdge 侧**负责"发证"，**EdgeMesh 侧**负责"用证"。前文模式检测代码中 `http → https` 的自动替换，正是为这一节埋下的伏笔——EdgeMesh 侧只需声明 `requireAuthorization`，无需手改地址。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L97-L99)、[server.go](cmd/edgemesh-agent/app/server.go#L157-L159)

KubeEdge 侧共三步：先在 cloudcore 与 edgecore 的 yaml 中同时开启 `featureGates.requireAuthorization: true` 并重启两端；再利用 KubeEdge 的 `certgen.sh` 脚本生成自签名证书（`CA_PATH=./ CERT_PATH=./ ./certgen.sh stream`），将产物重命名为 `rootCA.crt`、`server.crt`、`server.key` 后创建 Secret `metaserver-certs`——官方明确警告该自签名方式仅适用于测试，生产环境必须使用生产级证书；最后在 edgecore 的 `metaManager.metaServer` 段配置 `server: https://127.0.0.1:10550` 及三个证书路径，重启 edgecore。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L101-L167)

EdgeMesh 侧对接方式二选一，差异集中在"是否校验客户端证书"：

| 维度 | 方式一：单向认证 | 方式二：双向认证 |
|---|---|---|
| 服务端证书校验 | 跳过（`insecureSkipTLSVerify: true`） | 校验（挂载 CA 与客户端证书） |
| Helm 关键参数 | `requireAuthorization=true` + `insecureSkipTLSVerify=true` | `requireAuthorization=true` + `metaServerSecret=metaserver-certs` |
| 手动配置文件 | 仅 `04-configmap.yaml` | `04-configmap.yaml` + `05-daemonset.yaml`（挂载 Secret） |
| 证书落盘位置 | 不需要 | 容器内 `/etc/edgemesh/metaserver/` |

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L169-L199)、[edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L201-L243)

两种方式在代码中的落点完全对称。单向认证时，`GenerateKubeClientConfig` 只设置 `InsecureSkipTLSVerify` 与 TokenFile；双向认证时则填入 `CertificateAuthority`（CA 根证书）、`ClientCertificate` 与 `ClientKey` 三个字段，默认路径均指向 `/etc/edgemesh/metaserver/` 目录。Helm 侧的 `metaServerSecret` 是一个纯部署层开关：chart 模板检测到该值后，自动把对应 Secret 挂载到 `/etc/edgemesh/metaserver`——恰好就是代码里的默认证书目录，两者天然对齐，用户无需再手写 `tlsCaFile` 等路径。

Sources: [util.go](pkg/util/util.go#L40-L50)、[values.yaml](build/helm/edgemesh/values.yaml#L28)、[05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L61-L64)、[default.go](pkg/apis/config/defaults/default.go#L33-L36)

需要澄清一个易混淆点：本节的 TLS 加固保护的是 **agent ↔ metaServer 的元数据通道**；而 agent 节点之间的 P2P 隧道加密由独立的 PSK 机制承担，两者互为补充。PSK 的生成与配置请见[安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)。

Sources: [kube.go](pkg/clients/kube.go#L21-L40)、[edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L97-L99)

## 配置项速查

agent 的全部元数据端点配置收敛在 `kubeAPIConfig.metaServer` 一个子树下，结构上由三个类型嵌套定义：`KubeAPIConfig`（连接与限流）、`MetaServer`（地址与安全开关）、`MetaServerSecurity`（证书明细）。Helm Chart 通过模板将 `values.yaml` 中的同名路径渲染进 ConfigMap，两者键名一一对应。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L56-L113)、[04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L11-L42)

| 配置项（ConfigMap 路径） | 默认值 | 说明 | Helm 值路径 |
|---|---|---|---|
| `kubeAPIConfig.master` | `""` | 直连的 kube-apiserver 地址，设置后进入 ManualMode | `agent.kubeAPIConfig.master` |
| `kubeAPIConfig.kubeConfig` | `""` | kubeconfig 文件路径（校验要求绝对路径且文件存在） | `agent.kubeAPIConfig.kubeConfig` |
| `kubeAPIConfig.contentType` | protobuf（EdgeMode 下强制 JSON） | 与 API 端点通信的编码格式 | `agent.kubeAPIConfig.contentType` |
| `kubeAPIConfig.qps` / `burst` | 100 / 200 | client-go 限流参数 | `agent.kubeAPIConfig.qps` / `burst` |
| `metaServer.server` | `http://127.0.0.1:10550` | metaServer 地址，安全开启后自动替换为 https | `agent.kubeAPIConfig.metaServer.server` |
| `metaServer.security.requireAuthorization` | `false` | 启用 HTTPS 认证访问（KubeEdge >= 1.12.0） | `agent.kubeAPIConfig.metaServer.security.requireAuthorization` |
| `metaServer.security.insecureSkipTLSVerify` | `false` | 跳过服务端证书校验（单向认证） | `agent.kubeAPIConfig.metaServer.security.insecureSkipTLSVerify` |
| `metaServer.security.tlsCaFile` | `/etc/edgemesh/metaserver/rootCA.crt` | CA 根证书（双向认证） | `agent.kubeAPIConfig.metaServer.security.tlsCaFile` |
| `metaServer.security.tlsCertFile` | `/etc/edgemesh/metaserver/server.crt` | 客户端证书（双向认证） | `agent.kubeAPIConfig.metaServer.security.tlsCertFile` |
| `metaServer.security.tlsPrivateKeyFile` | `/etc/edgemesh/metaserver/server.key` | 客户端私钥（双向认证） | `agent.kubeAPIConfig.metaServer.security.tlsPrivateKeyFile` |
| `kubeAPIConfig.deleteKubeConfig` | `false` | 类型定义中声明"删除 kubeconfig 文件以提升安全性" | `agent.kubeAPIConfig.deleteKubeConfig` |
| `metaServerSecret`（仅 Helm） | 未启用 | 将证书 Secret 挂载到 `/etc/edgemesh/metaserver` | `agent.metaServerSecret` |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L80-L113)、[validation.go](pkg/apis/config/v1alpha1/validation/validation.go#L29-L39)、[default.go](pkg/apis/config/v1alpha1/default.go#L14-L32)、[default.go](pkg/apis/config/defaults/default.go#L21-L36)、[05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L80-L85)、[config-items.md](docs/reference/config-items.md#L44-L60)

完整的配置样例（含 `metaServer` 段的完整 YAML 形态）可在配置参考文档与 ConfigMap 模板中直接对照查阅；逐字段的权威解释以 `v1alpha1/types.go` 的注释为准。

Sources: [config-items.md](docs/reference/config-items.md#L44-L60)、[types.go](pkg/apis/config/v1alpha1/types.go#L56-L83)

## 常见问题排查

结合官方文档的告警信息与 agent 启动链路的代码路径，高频故障可归纳为下表。排查的总体思路是**先链路后配置**：先用 `curl` 验证 metaServer 端点本身，再去看 agent 日志中的 client 构建错误。

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L91-L93)、[server.go](cmd/edgemesh-agent/app/server.go#L101-L105)

| 症状 | 可能原因 | 处理建议 |
|---|---|---|
| `curl 127.0.0.1:10550/api/v1/services` 返回空列表 | dynamicController 或 metaServer 未真正启用 | 复查步骤 1/2 的 `enable` 字段并重启两端组件 |
| 响应耗时接近 10 秒 | 云端 dynamicController 未开启，云边隧道异常回退 | 核对 cloudcore 配置后重启 |
| agent 报 `failed to build config` | EdgeMode 下临时 kubeconfig 生成失败或地址不可达 | 确认以 hostNetwork 部署、metaServer 端口可达 |
| HTTPS 握手失败 | 证书 Secret 未挂载或路径与默认值不符 | 核对 `metaServerSecret` 与 `/etc/edgemesh/metaserver/` 下三个文件 |
| 边缘模式仍尝试连 protobuf | 手工在 configmap 强设了 protobuf | EdgeMode 下 ContentType 被强制为 JSON，保持默认即可 |

Sources: [edge-kube-api.md](docs/zh/guide/edge-kube-api.md#L91-L93)、[kube.go](pkg/clients/kube.go#L22-L25)、[05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L20)、[default.go](pkg/apis/config/v1alpha1/default.go#L182-L185)

若你想深入理解元数据被消费后的流量链路——iptables 如何劫持 Service ClusterIP、用户态转发引擎如何工作——请继续阅读[流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)；DNS 侧的 `clusterDNS` 配置原理则由[服务发现：基于 CoreDNS 的节点级内置 DNS 服务器](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi)展开。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L128-L143)

## 下一步

完成本页配置后，按以下顺序推进可获得最平滑的学习曲线：先通过[功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li)逐项验证云边流量转发；再进入[总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jiagou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue)理解设计取舍；运维层面若需调整本页出现过的任何配置项，[配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)提供了权威索引。