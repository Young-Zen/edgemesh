EdgeMesh 的节点间通信建立在一条默认加密的隧道之上，而保障这条隧道"只对集群内部开放"的核心机制，就是 **PSK（Pre-Shared Key，预共享密钥）**。本页剖析 PSK 机制在 EdgeMesh 中的完整链路：从 Helm 参数如何一路传递到 libp2p 私有网络保护器，到它与节点身份派生机制的配合关系，并梳理安全设计从证书提案到 PSK 方案的演进脉络。范围上，本文聚焦 edgemesh-agent 与 edgemesh-gateway 之间的**东西向**隧道安全；Gateway 对外的南北向 TLS 终结属于另一个话题，见[边缘网关：南北向流量接入与 TLS 终结（HTTP/TCP 协议处理）](10-bian-yuan-wang-guan-nan-bei-xiang-liu-liang-jie-ru-yu-tls-zhong-jie-http-tcp-xie-yi-chu-li)。

## 安全设计总览：默认加密与 PSK 准入

官方安全指南对 EdgeMesh 的安全模型有一句准确概括：edgemesh-agent（包括 edgemesh-gateway）之间的通讯**默认是加密传输的**，同时通过 PSK 机制保障**身份认证与连接准入**——只有持有相同 "PSK 密码" 的节点才被允许加入同一个覆盖网络。这两件事在代码里对应两个独立的 libp2p 配置项：`libp2p.DefaultSecurity` 负责通道加密（库默认的 TLS/Noise 安全通道），`libp2p.PrivateNetwork(psk)` 负责准入控制，二者在构建 libp2p Host 时一并注入。PSK 默认启用（`psk.enable` 默认为 `true`），因此开箱即用即为加密集群，无需额外开关。

理解这套机制的关键是分清两个层次：**准入**回答"谁能加入网络"，**加密**回答"数据在网络上如何呈现"。PSK 解决前者——连接握手阶段双方必须证明持有相同密钥，否则连接根本无法建立；通道加密解决后者——即使某个节点持 PSK 加入了网络，它也无法在链路上窃听其他节点的明文流量。三层防御关系如下：

```mermaid
graph TD
    subgraph Defense["EdgeTunnel 连接的纵深防御"]
        L1["第一层：私有网络准入<br/>libp2p.PrivateNetwork(PSK)<br/>无相同 PSK 的节点无法完成连接握手"]
        L2["第二层：通道加密<br/>libp2p.DefaultSecurity<br/>TLS/Noise 加密会话数据"]
        L3["第三层：节点身份标识<br/>Ed25519 peer.ID<br/>由节点名确定性派生"]
    end
    L1 --> L2 --> L3
    Traffic["业务协议流<br/>Discovery / Proxy / CNI"] -.承载于.-> L1
```

需要特别说明的是，第三层"节点身份"并非传统 PKI 体系下的证书身份，而是从节点名确定性派生的 Ed25519 密钥对——后文会展开其派生算法与设计取舍。

Sources: [security.md](docs/zh/guide/security.md#L1-L41), [module.go](pkg/tunnel/module.go#L145-L170)

## PSK 的完整交付链路：从 Helm 参数到容器内文件

PSK 从用户手中的随机字符串，到真正参与 libp2p 握手的密钥材料，要经过四个阶段的传递：**生成 → 注入 values → 渲染 ConfigMap → 卷挂载**。以 edgemesh-agent 为例，官方推荐用 `openssl rand -base64 32` 生成随机密码，通过 `helm install --set agent.psk=<你的 PSK 密码>` 注入；该值先落入父 chart 的 `values.yaml`（`agent.psk` 字段），再由 agent 子 chart 的 ConfigMap 模板渲染为一个**独立的 ConfigMap**（`{release}-agent-psk`），其 data 键名恰为 `psk`。DaemonSet 将这个 ConfigMap 以卷的形式挂载到容器的 `/etc/edgemesh` 目录——由于 ConfigMap 的键名会成为文件名，容器内便自然出现了 `/etc/edgemesh/psk` 文件，这正是配置默认值 `defaults.PSKPath = BaseDir + "psk"` 指向的路径。edgemesh-gateway 的链路完全对称，只是 ConfigMap 名称为 `{release}-gateway-psk`、values 参数为顶层 `psk`。

```mermaid
flowchart LR
    A["openssl rand -base64 32<br/>生成随机 PSK"] --> B["Helm 注入<br/>--set agent.psk=xxx<br/>或 --set psk=xxx"]
    B --> C["ConfigMap 渲染<br/>{release}-agent-psk<br/>data.psk: xxx"]
    C --> D["DaemonSet 卷挂载<br/>volume: psk → /etc/edgemesh"]
    D --> E["容器内文件<br/>/etc/edgemesh/psk"]
    E --> F["GeneratePSKReader<br/>SHA-256 摘要 + pathPSKv1 头"]
    F --> G["pnet.DecodeV1PSK"]
    G --> H["libp2p.PrivateNetwork(psk)<br/>私有网络保护器生效"]
```

这条链路有一个值得注意的**命名约定耦合**：`psk.enable` 与 `psk.path` 这两个运行时配置项控制的是"读哪个文件、是否启用保护器"，而文件内容本身由独立的 psk ConfigMap 供给。也就是说，修改 PSK 密码只需更新 ConfigMap 数据并重启工作负载，无需改动 edgemesh-agent.yaml 中的任何配置；反之若将 `psk.path` 指向自定义路径，则必须同步调整挂载方式，让文件出现在新路径上。

Sources: [values.yaml](build/helm/edgemesh/values.yaml#L11-L13), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L166-L174), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L216-L227), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L59-L60), [05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L74-L76), [default.go](pkg/apis/config/defaults/default.go#L17-L55)

## 运行时机制：从文件内容到 PrivateNetwork 的代码路径

EdgeTunnel 模块初始化（`newEdgeTunnel`）是 PSK 生效的唯一入口。当 `c.PSK.Enable` 为真时，代码依次执行三步：调用 `GeneratePSKReader(c.PSK.Path)` 读取 PSK 文件并转换为 libp2p 可识别的格式；调用 `pnet.DecodeV1PSK(pskReader)` 将其解码为 libp2p 的 PSK 密钥结构；最后通过 `libp2p.PrivateNetwork(psk)` 把保护器追加进 libp2p 构建选项。任何一步失败都会直接返回错误，导致 EdgeTunnel 模块注册失败——这是一种 **fail-fast 语义**：宁可隧道不可用，也不允许节点以无保护状态接入网络。

`GeneratePSKReader` 的实现揭示了一个容易忽略的细节：**PSK 文件的原始内容并不直接作为密钥材料**。函数首先写入 libp2p 标准的 pathPSKv1 格式头（`/key/swarm/psk/1.0.0/` 与 `/base64/` 两行），然后读取文件全部字节，计算其 **SHA-256 摘要**，并以十六进制字符串的形式写入模板。真正交给 `pnet.DecodeV1PSK` 解码的，是"文件内容的 SHA-256 摘要"这一层派生值。只要所有节点上的 psk 文件字节级一致，派生出的密钥材料就必然一致——这正是"同集群必须使用相同 PSK"这一部署约束在实现层面的依据。

```go
// pkg/tunnel/module.go —— PSK 启用逻辑（节选）
if c.PSK.Enable {
    pskReader, err := GeneratePSKReader(c.PSK.Path)
    if err != nil {
        return nil, fmt.Errorf("failed to generate psk reader: %w", err)
    }
    psk, err := pnet.DecodeV1PSK(pskReader)
    if err != nil {
        return nil, fmt.Errorf("failed to decode v1 psk: %w", err)
    }
    opts = append(opts, libp2p.PrivateNetwork(psk))
}
```

值得一提的是，PSK 保护器是注入在 libp2p Host 级别的选项，而 EdgeTunnel 的所有连接行为——mDNS/DHT 对等发现、Discovery/Proxy/CNI 三种协议流、中继连接——都复用同一个 Host（`libp2p.New(opts...)` 一次性构建）。因此保护器的覆盖范围是**整个隧道的全部连接**，不存在"部分流量走了明文"的旁路。

Sources: [module.go](pkg/tunnel/module.go#L145-L161), [util.go](pkg/tunnel/util.go#L242-L266)

## 节点身份：从节点名确定性派生的 Ed25519 密钥

PSK 回答"谁能进网络"，而"进网络之后你是谁"由另一套机制决定。EdgeTunnel 初始化时调用 `GenerateKeyPairWithString(c.NodeName)` 生成节点私钥，其算法是一条确定性派生链：对节点名做 **MD5 哈希**，将哈希结果的前 8 字节按大端序读为 int64 随机种子，再以该种子驱动 `math/rand` 生成 **Ed25519** 密钥对。只要节点名相同，无论在哪个集群、哪台机器上重复执行，得到的私钥与 peer.ID 都完全一致。

这个设计是 P2P 隧道寻址体系的基石：中继节点注册表（`GenerateRelayMap`）正是通过 `PeerIDFromString(nodeName)` 预先算出中继节点的 peer.ID，使得每个 agent 无需任何中心化注册服务，仅凭 ConfigMap 中的节点名与地址列表就能定位中继。但它的安全含义同样值得清醒认识——**节点身份的保密性不依赖于私钥的秘密性**（知道节点名即可复现密钥），集群的真正安全边界是 PSK：私钥用于建立可寻址的稳定身份与 TLS 通道，而 PSK 才是把守大门的凭证。两个机制各司其职，如下表对比：

| 维度 | PSK 准入机制 | 节点身份派生机制 |
| --- | --- | --- |
| 回答的问题 | 谁有资格加入网络 | 加入后如何被寻址与识别 |
| 实现入口 | `libp2p.PrivateNetwork(psk)` | `libp2p.Identity(privKey)` |
| 密钥来源 | PSK 文件内容的 SHA-256 摘要 | MD5(节点名) 派生种子 → Ed25519 |
| 是否可预测 | 不可预测（依赖用户保守密钥） | 完全可预测（节点名即公开信息） |
| 配置项 | `psk.enable` / `psk.path` | `nodeName`（自动注入，不允许手动配置） |

Sources: [module.go](pkg/tunnel/module.go#L84-L87), [util.go](pkg/tunnel/util.go#L35-L53), [util.go](pkg/tunnel/util.go#L147-L172)

## 配置项与部署操作指南

PSK 相关的全部配置面可以归纳为两组：**运行时行为组**（是否启用保护器、从哪里读文件）与**密钥供给组**（文件里放什么值）。运行时行为组定义在 `EdgeTunnelConfig.PSK` 结构体中，配置 API 的注释明确了其语义——"PSK configures libp2p to use the given private network protector"，且默认值在配置默认化阶段即被置为启用。

| 配置项 | JSON/YAML 字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| 启用开关 | `edgeTunnel.psk.enable` | `true` | 是否启用 libp2p pnet 私有网络保护器 |
| 文件路径 | `edgeTunnel.psk.path` | `/etc/edgemesh/psk` | PSK 文件路径，对应 ConfigMap 挂载产物 |
| 密钥内容 | ConfigMap data 键 `psk` | 仓库示例值（禁止直接使用） | 建议 `openssl rand -base64 32` 生成 |

部署操作的完整对照如下：

| 部署方式 | 操作入口 | 关键动作 |
| --- | --- | --- |
| Helm 部署 EdgeMesh | `helm install edgemesh --set agent.psk=<PSK>` | 覆盖父 chart `agent.psk` 默认值 |
| Helm 部署 EdgeMesh-Gateway | `helm install edgemesh-gateway --set psk=<PSK>` | 覆盖父 chart 顶层 `psk` 默认值 |
| 手动部署 EdgeMesh | `build/agent/resources/04-configmap.yaml` | 编辑 `edgemesh-agent-psk` 中的 psk 值 |
| 手动部署 EdgeMesh-Gateway | `build/gateway/resources/04-configmap.yaml` | 编辑 `edgemesh-gateway-psk` 中的 psk 值 |

三条硬约束来自官方指南的 warning 标注，均应在生产环境严格执行：其一，仓库与 Helm values 中自带的示例值（`JugH9HP...GuQ=`）**绝不能直接用于真实集群**——它随源码公开，等同于无准入；其二，**同一集群中的 EdgeMesh 与 EdgeMesh-Gateway 必须使用相同的 PSK**，否则两组组件因密钥材料不一致而无法互通；其三，建议**定期更换 PSK** 以维持集群的高安全性。更换 PSK 时需同步更新 agent 与 gateway 两侧并滚动重启，因为密钥材料在进程启动时一次性读入。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L306-L340), [default.go](pkg/apis/config/v1alpha1/default.go#L49-L63), [security.md](docs/zh/guide/security.md#L21-L41), [04-configmap.yaml](build/agent/resources/04-configmap.yaml#L21-L38)

## 安全机制演进：证书双向认证提案与 PSK 现状

仓库中保留了一份历史安全提案 `edgemesh-security-proposal.md`，它描绘了一条与当前实现完全不同的技术路线：基于 KubeEdge 安全框架，由 CloudCore 充当 CA，EdgeMesh 组件先获取 CA 证书并校验 token 中的 CA 哈希，再提交 CSR 换取同时具备客户端与服务端用途的证书，最终通过 fork 自 go-libp2p-tls 的 CA 扩展库建立**双向证书认证的 TLS**，配置入口为 `enableSecurity: true` 与 `ACL.httpServer`。检索当前代码可以确认：`enableSecurity` 与 `ACL` 字段并未出现在任何配置类型或运行时逻辑中——该提案处于设计阶段，最终被更轻量的 PSK 方案取代。这一取舍与 EdgeMesh "极轻量化"的整体哲学一致：证书体系要求可达的 CloudCore 签发通道与证书轮换运维，而 PSK 只需要一个共享的字符串与一个文件。

| 对比维度 | 证书提案（未实现） | PSK 现行方案（已实现） |
| --- | --- | --- |
| 认证方式 | CloudCore CA 签发证书，双向 mTLS | 预共享密钥，私有网络准入 |
| 外部依赖 | 需要 CloudCore 证书签发 API 可达 | 无，仅需密钥分发到各节点 |
| 配置入口 | `tunnel.enableSecurity` + `tunnel.ACL` | `tunnel.psk.enable` + `tunnel.psk.path` |
| 密钥分发 | token/CSR 签发流程 | ConfigMap / `--set` 参数 |
| 运维成本 | 需处理证书轮换（提案中列为待办） | 定期更换 PSK 字符串并重启 |

阅读该提案时请注意区分**设计文档与代码事实**：提案描述的 sequence 图与配置片段不能作为当前行为依据，分析当前版本的安全行为应以 `pkg/tunnel` 与 `pkg/apis/config` 的实现为准。提案的完整背景与演进讨论见[设计提案：CNI、高可用、安全与可观测性演进方案](20-she-ji-ti-an-cni-gao-ke-yong-an-quan-yu-ke-guan-ce-xing-yan-jin-fang-an)。

Sources: [edgemesh-security-proposal.md](docs/proposal/edgemesh-security-proposal.md#L1-L66)

## 验证方法与故障排查

由于 PSK 读取发生在模块初始化阶段且采用 fail-fast 语义，配置问题会在启动日志中立即暴露，而密钥不一致问题则表现为运行期的连接失败。排查时可对照下表定位：

| 症状 | 日志特征 | 根因分析 | 处理方式 |
| --- | --- | --- | --- |
| EdgeTunnel 模块无法启动 | `failed to generate psk reader` | `psk.path` 指向的文件不存在，通常是 ConfigMap 未挂载或路径不匹配 | 核对挂载路径与 `psk.path` 是否一致 |
| EdgeTunnel 模块无法启动 | `failed to decode v1 psk` | 文件内容为空或格式异常，无法完成 pathPSKv1 解码 | 重新生成 `openssl rand -base64 32` 并更新 ConfigMap |
| 节点间无法发现/互连，但单节点日志正常 | 连接握手失败 | 各节点 PSK 不一致（含 agent 与 gateway 混用不同密钥） | 统一同一集群内所有组件的 PSK 并滚动重启 |
| 集群"看似正常"但存在安全风险 | 无 | 直接使用了仓库/文档中的示例 PSK | 立即更换为随机生成的新密钥 |

验证 PSK 是否真实生效的最直接方式，是启动一个持有正确 PSK 的 agent 观察其完成 DHT bootstrap 与对等发现，再用一个故意篡改 PSK 的实例对比其连接行为差异。前两类启动失败的错误字符串直接来自 `newEdgeTunnel` 的错误包装，因此日志与代码一一对应，定位成本很低。

Sources: [module.go](pkg/tunnel/module.go#L145-L154)

## 延伸阅读

PSK 机制并非孤立存在，它与隧道模块的发现体系和中继体系深度耦合：mDNS/DHT 发现与打洞、中继的细节见[P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)；Gateway 对外的 TLS 终结与证书配置见[边缘网关：南北向流量接入与 TLS 终结（HTTP/TCP 协议处理）](10-bian-yuan-wang-guan-nan-bei-xiang-liu-liang-jie-ru-yu-tls-zhong-jie-http-tcp-xie-yi-chu-li)；`psk.*` 字段在完整配置体系中的位置见[配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)与[配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)。