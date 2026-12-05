本页深入剖析 EdgeMesh 边缘 CNI 特性的实现原理。该特性由两个协作单元构成：一个由容器运行时（CRI）调用的标准 CNI 插件二进制 `edgemesh-cni`，以及运行在 `edgemesh-agent` 内部的 `EdgeCNI` 模块——后者通过在宿主机上创建 TUN 设备 `edge_tun0` 并注入内核路由，将跨子网的 PodIP 原始 IP 帧劫持进 EdgeMesh 的 LibP2P 隧道，从而在底层网络三层不可达的云边环境中打通 Pod 到 Pod 的直接通信。阅读本页要求对 Linux 路由表、netfilter 与 CNI 规范有基本了解。

## 问题域：为什么主流 CNI 无法打通跨子网 PodIP

理解该设计的起点是 CNI 的能力边界。依据设计提案的分析，主流 CNI 插件本质上只提供二层可通前提下的网络资源创建与地址管理，自身并不具备跨子网流量转发能力——当源节点与目标节点不在同一局域网时，数据包封装的节点内网地址在底层网络中不可路由，因此云上容器通过 ClusterIP 可以访问边缘服务（EdgeMesh 在 L4 拦截 Service 流量），但直接 `curl <PodIP>` 会超时失败。提案中的实验记录清晰地展示了这一现象：同一节点上通过 PodIP 访问秒通，跨子网访问则等待 129 秒后超时。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L125-L129)

第二个痛点是 EdgeMesh 原有架构的盲区。此前的 iptables 劫持机制只针对 Service 的 ClusterIP 流量生效，PodIP 级别的流量不会被 DNAT 到 EdgeMesh 的本地监听地址（`169.254.96.16`），而是直接按内核路由表转发——当目标 Pod 位于底层不可达的子网时，流量在 Netfilter 阶段就注定失败。提案据此确立了 CNI 特性的核心目标：为 PodIP 层级的流量提供与 Service 级别对等的跨子网转发能力，且不替换用户既有的 CNI 部署。

Sources: [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L141-L145)

设计立场因此明确为**协同而非替代**：云上继续使用既有 CNI 架构，边缘侧通过 EdgeMesh CNI 组件配合统一 IPAM（SpiderPool）保证集群内 PodIP 唯一，跨子网流量则由 TUN 设备与 P2P 隧道接管。这一"分域治理"的总体架构在官方指南中有系统阐述。

Sources: [cni.md](docs/guide/cni.md#L80-L94)

## 总体架构：委托型插件 + Agent 内路由引擎

整个特性由三个代码单元协作完成，理解它们的职责边界是后续所有细节的前提。下表汇总了各单元的定位：

| 组件 | 代码位置 | 运行形态 | 核心职责 |
| --- | --- | --- | --- |
| `edgemesh-cni` 插件二进制 | `cmd/edgemesh-cni` | 独立可执行文件，由 CRI 按需调用后退出 | 接收 ADD/DEL 请求，委托给底层 CNI 插件创建容器网络 |
| `EdgeCNI` 模块 | `pkg/cni` | beehive 模块，随 edgemesh-agent 常驻 | 创建 TUN 设备、注入路由与 iptables 规则、驱动 TUN→隧道转发 |
| `tunutils` 数据面库 | `pkg/util/tunutils` | 包级库，被 CNI 模块与隧道模块共用 | 封装 TUN 设备读写、IP 帧解析与 raw socket 注入 |

Sources: [cni_type.go](cmd/edgemesh-cni/cmd/cni_type.go#L10-L30), [module.go](pkg/cni/module.go#L17-L22), [tun.go](pkg/util/tunutils/tun.go#L32-L47)

下面的架构图描述了三个单元与内核、隧道模块之间的关系。读图前提：虚线框为进程边界，`edge_tun0` 是宿主机内核中的 TUN 设备，跨子网 PodIP 流量正是经由它从内核态进入用户态的 EdgeMesh：

```mermaid
flowchart TB
    subgraph CRI["容器运行时（CRI）"]
        ADD["Pod 创建事件\n（CNI ADD 调用）"]
    end

    subgraph CNIPlugin["edgemesh-cni 插件进程（短生命周期）"]
        SKEL["skel.PluginMain\nLoadNetConf"]
        DELEGATE["invoke.DelegateAdd\n默认委托 bridge + spiderpool IPAM"]
    end

    subgraph Agent["edgemesh-agent 进程（DaemonSet，privileged）"]
        subgraph EdgeCNI["EdgeCNI beehive 模块"]
            MESH["MeshAdapter\nWatchRoute / TunToTunnel"]
        end
        subgraph TUN["TunConn（tunutils）"]
            TUNDEV["TUN 设备 edge_tun0"]
            RAWSOCK["Raw Socket\n(AF_INET / SOCK_RAW)"]
        end
        TUNNEL["EdgeTunnel 模块\nGetCNIAdapterStream"]
    end

    KERNEL["Linux 内核路由表\nip route add &lt;远端CIDR&gt; dev edge_tun0"]

    subgraph REMOTE["远端节点 edgemesh-agent"]
        HANDLER["CNIAdapterStreamHandler\n握手 → DialTun"]
        RT["Raw Socket 注入\nsyscall.Sendto"]
    end

    ADD -->|stdin netconf| SKEL --> DELEGATE
    KERNEL -->|跨子网 IP 帧| TUNDEV
    TUNDEV -->|TunReceiveLoop| MESH
    MESH -->|"stream.Write(frame)"| TUNNEL
    TUNNEL <-->|libp2p stream\n/libp2p/tunnel-cni/1.0.0| HANDLER
    HANDLER --> RT -->|"Sendto(目标 PodIP)"| KERNEL2["本机 veth/容器网络"]
    MESH -.->|启动时注入| KERNEL
```

`EdgeCNI` 模块随 agent 启动注册，位于模块注册链的最后一位，与 DNS、Proxy、Tunnel 三个模块并列。它依赖 `tunnel.Agent` 这一全局单例完成跨节点建流，因此启用 CNI 的前提是 `edgeTunnel` 模块同样处于启用状态。

Sources: [server.go](cmd/edgemesh-agent/app/server.go#L128-L143), [adapter.go](pkg/cni/adapter.go#L211)

## CNI 插件二进制：一切交给委托方

`cmd/edgemesh-cni` 生成的二进制遵循 CNI 规范，入口通过 `skel.PluginMain` 注册 `Add` 与 `Del` 两个回调。值得注意的是它自身**不创建任何网络设备**：`Add` 读取 stdin 中的网络配置后，将配置序列化并调用 `invoke.DelegateAdd` 转交给真正的实现插件，最后把委托插件返回的结果透传给 CRI。`Del` 的处理方式完全对称，调用 `DelegateDel` 完成清理。

Sources: [main.go](cmd/edgemesh-cni/main.go#L14-L16), [command_add.go](cmd/edgemesh-cni/cmd/command_add.go#L28-L43), [command_del.go](cmd/edgemesh-cni/cmd/command_del.go#L28-L38)

委托目标的默认值在 `LoadNetConf` 中确定，这体现了"协同而非替代"的架构立场：

| 配置项 | 缺省时的委托值 | 代码常量 | 说明 |
| --- | --- | --- | --- |
| `delegate.type` | `bridge` | `bridge = "bridge"` | 使用标准网桥插件创建容器网络 |
| `delegate.bridge` | `edgebr0` | `defaultBrName` | 网桥设备名 |
| `delegate.ipam.type` | `spiderpool` | `ipamSpiderpool` | 集群统一 IPAM，保证云边 PodIP 全局唯一 |
| `delegate.name` / `cniVersion` | 继承外层配置 | — | 与外层 netconf 保持一致 |

Sources: [cni_type.go](cmd/edgemesh-cni/cmd/cni_type.go#L43-L68)

部署侧的安装脚本印证了这一插件形态：`init-cni.sh` 在检测到 `edgecore` 进程运行后，将二进制复制到 `/opt/cni/bin/edgemesh-cni`，并向 `/etc/cni/net.d/` 写入一份 conflist——其中 `"type": "edgemesh"` 指向本插件，`delegate` 段同样声明了 `bridge + spiderpool` 的默认组合。也就是说，CRI 眼中的"edgemesh CNI"只是一个轻量分发器，真正的组网工作由委托链完成；EdgeMesh 自身的跨子网能力与这条委托链完全解耦。

Sources: [init-cni.sh](build/cni/init-cni.sh#L7-L30)

## EdgeCNI 模块：路由面的构建与卸载

`EdgeCNI` 是一个标准的 beehive 模块，模块名为 `defaults.EdgeCNIModuleName`（`"EdgeCNI"`），是否启用完全由配置项 `edgeCNI.enable` 决定——默认值为 `false`，即不配置 CIDR 时集群内不会激活 CNI 特性。模块的 `Run` 方法极为精简：若模块启用，则启动 `MeshAdapter.Run()`（即 TUN→隧道的数据泵），然后阻塞等待 beehive 退出信号；退出时执行 `CleanupAndExit`，清理 TUN 路由与设备。

Sources: [module.go](pkg/cni/module.go#L17-L61), [edgecni.go](pkg/cni/edgecni.go#L10-L22), [default.go](pkg/apis/config/v1alpha1/default.go#L43-L47), [default.go](pkg/apis/config/defaults/default.go#L24)

初始化阶段（`NewMeshAdapter`）完成了三件关键准备工作，每一步都有明确的数据来源：

1. **解析全网 CIDR**：从配置中读取 `cloudCIDR` 与 `edgeCIDR` 两个字符串数组，并用 `net.ParseCIDR` 逐一校验格式合法性；
2. **获取本节点 PodCIDR**：从环境变量 `NODE_NAME`（由 DaemonSet 通过 downward API 注入）取得节点名，再通过 APIServer 读取 `node.Spec.PodCIDR` 作为 `HostCIDR`；
3. **创建 TUN 设备**：以 `defaults.TunDeviceName`（`edge_tun0`）为名单例创建 TUN 接口并拉起链路。

Sources: [adapter.go](pkg/cni/adapter.go#L47-L84), [daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L32-L43), [default.go](pkg/apis/config/defaults/default.go#L28)

`WatchRoute` 是路由面的核心，它对每一个配置的 CIDR 执行一次"同网段判断"：`CheckTunCIDR` 检查目标 CIDR 是否被本节点 PodCIDR 包含且掩码长度一致，若一致则跳过——因为本节点直连网段的流量应继续走既有 CNI 的直连路由；若不一致，则执行 `ip route add <cidr> dev edge_tun0`，把该远端网段整体指向 TUN 设备。这里的设计意图非常清晰：**路由表的粒度是"子网"而非"Pod"**，仅用少量 `ip route` 条目就完成了流量分流，避免了提案中警告的"iptables 规则急速增长降低转发效率"问题。

Sources: [adapter.go](pkg/cni/adapter.go#L128-L174), [tun.go](pkg/util/tunutils/tun.go#L135-L143)

除路由外，`WatchRoute` 还向 nat 表 `POSTROUTING` 链的首部插入一条 ACCEPT 规则：`-s <HostCIDR> ! -o docker0 -j ACCEPT`。其语义是：凡是来自本节点 Pod 网段、且出口不是 docker0 的报文（即经 `edge_tun0` 出站的报文），一律跳过后续的 SNAT 处理——代码注释明确说明这是为了"确保其他 CNI 不做 SNAT"。若不做此保护，源 PodIP 会被改写为宿主 IP，对端将无法按 PodIP 精确回注。

Sources: [adapter.go](pkg/cni/adapter.go#L165-L172)

## TUN 设备封装：TunConn 的双通道模型

`pkg/util/tunutils` 包（包名声明为 `cni`）是数据面的地基，其核心抽象 `TunConn` 同时实现了 `net.Conn` 接口。设备创建采用 `sync.Once` 单例模式：首次调用 `water.New` 创建 `water.TUN` 类型接口后立即执行 `ip link set dev <name> up` 拉起链路，后续调用直接复用。关键常量也在此定义：单包读取缓冲 `PacketSize = 65536`（对应 IP 报文最大长度），收发管道容量 `ReceiveSize = SendSize = 50`。

Sources: [tun.go](pkg/util/tunutils/tun.go#L16-L47), [tun.go](pkg/util/tunutils/tun.go#L49-L104)

`TunConn` 的精妙之处在于维护了**两条方向相反的数据通道**。TUN 设备本身只能被动等待内核写入，而隧道回程数据需要主动注入内核协议栈，因此构造函数额外创建了一个 raw socket（`AF_INET` + `SOCK_RAW` + `IPPROTO_RAW`）专用于发送方向。两条通道的数据流如下：

| 方向 | 内核侧入口 | 用户态管道 | 消费者 | 出口 |
| --- | --- | --- | --- | --- |
| 出站（Pod→隧道） | TUN 设备 `tun.Read` | `TunReceiveLoop` → `ReceivePipe` | `HandleReceiveFromTun` | libp2p stream |
| 入站（隧道→Pod） | libp2p stream | `DialTun` 解析 IP 帧 | `syscall.Sendto(fd, frame, dst=Target)` | raw socket 直达目标 Pod |

Sources: [tun.go](pkg/util/tunutils/tun.go#L84-L104), [tun.go](pkg/util/tunutils/tun.go#L218-L254), [tun.go](pkg/util/tunutils/tun.go#L322-L367)

`TunReceiveLoop` 扮演生产者角色：循环读取 TUN 设备，将字节流写入可回收的 `ByteBuffer` 后调用 `ParseIPFrame` 做增量解析，每解出一个完整 IP 帧就推入 `ReceivePipe`。而 `ByteBuffer` 接口提供的 `Mark`/`Recover` 语义是处理 TCP 流式粘包/半包的关键——解析器先标记读位置、窥探前 4 字节推断 IP 头部长度与总长度，若缓冲区内数据不足一个完整报文则返回 `nil` 等待下一次读取，此时 `Recover` 回滚读指针，已读字节不会被丢弃。

Sources: [tun.go](pkg/util/tunutils/tun.go#L221-L254), [bytebuffer.go](pkg/util/tunutils/bytebuffer.go#L3-L33)

`ParseIPFrame` 是对 IPv4 报文头的逐字段解码，代码中以注释形式保留了完整的 TUN-IPv4 分组位图。解析过程严格遵循协议布局：版本号与头长取自首字节高低 4 位，头长小于 5（即小于 20 字节）直接报错；分片字段、TTL、协议号、校验和、源/目标 IP 依序提取；头长大于 5 时额外解析 Option 字段；剩余部分作为 Payload。反向序列化 `ToBytes` 则负责重组报文，并在第 10-12 字节重算写入头部校验和（`toCheckSum` 实现标准的 16 位反码求和），保证经隧道中转后报文在内核看来依然合法。

Sources: [ipframe.go](pkg/util/tunutils/ipframe.go#L64-L129), [ipframe.go](pkg/util/tunutils/ipframe.go#L231-L268), [ipframe.go](pkg/util/tunutils/ipframe.go#L293-L303)

## 跨子网转发链路：从内核路由到对端 raw socket

将控制面与数据面串联起来，一次跨子网 PodIP 访问的完整生命周期如下图所示。读图前提：Pod A 位于云上子网（`cloudCIDR`），Pod B 位于边缘子网（`edgeCIDR`），两节点由 EdgeMesh 隧道互联（直连、打洞或中继由隧道模块自主决策）：

```mermaid
sequenceDiagram
    participant PA as Pod A（云）
    participant K as 内核路由表
    participant T as TUN edge_tun0
    participant M as MeshAdapter（源节点）
    participant API as Edge Kube-API
    participant L as LibP2P 隧道
    participant H as CNIAdapterStreamHandler（目标节点）
    participant RS as Raw Socket（目标节点）
    participant PB as Pod B（边缘）

    PA->>K: sendto(PodB_IP)
    K->>T: 命中路由 dev edge_tun0
    T->>M: TunReceiveLoop → ReceivePipe
    M->>API: List Pods?fieldSelector=status.podIP=<PodB_IP>
    API-->>M: nodeName（Pod B 所在节点）
    M->>L: GetCNIAdapterStream(CNIProtocol) + CONNECT 握手
    L->>H: 转发 stream（可经中继）
    H-->>L: SUCCESS
    M->>L: stream.Write(frame.ToBytes())
    L->>H: IP 帧字节流
    H->>RS: DialTun → ParseIPFrame
    RS->>PB: syscall.Sendto(目标 IP)
    PB-->>PA: 回程帧沿对称链路返回
```

Sources: [adapter.go](pkg/cni/adapter.go#L176-L226), [tunnel.go](pkg/tunnel/tunnel.go#L730-L806), [tunnel.go](pkg/tunnel/tunnel.go#L808-L861), [tun.go](pkg/util/tunutils/tun.go#L322-L367)

源节点侧的消费循环 `HandleReceiveFromTun` 揭示了一个重要的设计权衡：每收到一个 IP 帧，模块都会调用 `GetNodeNameByPodIP`，通过 APIServer 的 field selector（`status.podIP=<目标IP>`）查询目标 Pod 所在节点名。这意味着跨子网每一包都要付出一次 Pod 列表查询的元数据开销——换来的是隧道模块无需维护 IP→节点映射，复用既有元数据通道即可完成寻址。查询得到节点名后，构造 `ProxyOptions{Protocol, NodeName}` 并调用 `tunnel.Agent.GetCNIAdapterStream` 建立跨节点流，随后将 `frame.ToBytes()` 原样写入。

Sources: [adapter.go](pkg/cni/adapter.go#L182-L226), [adapter.go](pkg/cni/adapter.go#L228-L242)

隧道侧的 `GetCNIAdapterStream` 使用专属的多路复用协议 ID `defaults.CNIProtocol`（`/libp2p/tunnel-cni/1.0.0`），与 Service 代理使用的 `ProxyProtocol` 相互隔离，因此 CNI 流量与 L4 代理流量在流级别可区分、可独立治理。建流请求通过 `network.WithUseTransient` 标记为允许瞬态连接——这正是打洞失败时回落中继路径的关键；节点名到 peerID 的映射缓存在 `nodePeerMap` 中，未命中时由节点名直接推导 peer 身份并附加中继 circuit 地址。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L732-L806), [default.go](pkg/apis/config/defaults/default.go#L57-L60), [module.go](pkg/tunnel/module.go#L267-L272)

目标节点侧，`CNIAdapterStreamHandler` 作为该协议 ID 的流处理器被注册（仅 ServerClientMode 下注册）。它完成 `proxypb.Proxy` CONNECT/SUCCESS 握手后，将流包装为 `StreamConn` 交给 `cni.DialTun`。`DialTun` 在目标节点持续读取隧道字节流，解析出 IP 帧后通过 raw socket 执行 `syscall.Sendto`，目标地址取自帧头 Destination 字段——由于目标 Pod 就挂在本节点 veth 上，内核直连路由即可送达，无需再查 TUN。回程帧则走完全对称的路径：目标节点 TUN 收到 Pod B 的应答帧，经隧道回到源节点，由源节点的 raw socket 注入。

Sources: [tunnel.go](pkg/tunnel/tunnel.go#L808-L861), [tun.go](pkg/util/tunutils/tun.go#L259-L297), [byteutils.go](pkg/util/tunutils/byteutils.go#L33-L40)

## 配置模型与部署要点

配置类型 `EdgeCNIConfig` 定义了该特性的全部开关，其中默认关闭是刻意的安全默认值——官方文档明确指出，不指定 CIDR 时集群不会启用 CNI 特性，边缘节点依赖既有 CNI（如 Docker）提供连通性：

| 配置项 | 类型 | 默认值 | 语义 | 实现状态 |
| --- | --- | --- | --- | --- |
| `enable` | bool | `false` | 是否启用 EdgeCNI 模块 | 已消费 |
| `meshCIDRConfig.cloudCIDR` | []string | 必填（启用时） | 云侧容器网段，区域内二层可通 | 已消费 |
| `meshCIDRConfig.edgeCIDR` | []string | 必填（启用时） | 边侧容器网段，区域内二层可通 | 已消费 |
| `encapsulationIP` | string | — | TUN 设备封装 IP（注释标注"不允许用户手动配置"） | 预留，无消费点 |
| `tunMode` | int | — | 预留的 eBPF/快速路径模式开关 | 预留，无消费点 |

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L194-L220), [default.go](pkg/apis/config/v1alpha1/default.go#L43-L47)

Helm 部署链路中，顶层 values 里 `agent.modules.edgeCNI.enable` 默认为 `false`，configmap 模板将 `agent.cloudCIDR`/`agent.edgeCIDR`（通过 `--set` 传入）逐项渲染为 `meshCIDRConfig` 列表。启用该特性通常需要三个配套动作：部署 SpiderPool 作为统一 IPAM、按云边物理位置划分 CIDR（同区域内必须二层可通）、同时启用高可用特性以提供中继与穿透服务——官方中文指南对参数语义有逐条说明。

Sources: [values.yaml](build/helm/edgemesh/values.yaml#L36-L37), [04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L200-L214), [cni.md](docs/zh/guide/cni.md#L50-L72)

对希望从源码复现部署链的读者，以下代码考古结论值得注意（均为当前仓库可验证的现状）：其一，`Makefile` 的 `BINARIES` 与 `hack/lib/golang.sh` 的 `ALL_BINARIES_AND_TARGETS` 均只包含 `edgemesh-agent` 与 `edgemesh-gateway` 两个目标，而 `build/cni/Dockerfile` 仍以 `make WHAT=edgemesh-cni` 构建插件镜像，二者存在资产滞后；其二，该 Dockerfile 引用 `build/cni/init-cni`，而仓库中实际文件名为 `init-cni.sh`；其三，当前 agent 的 DaemonSet 模板未挂载 `/opt/cni/bin`，说明插件二进制的分发依赖独立的 `edgemesh-cni` 镜像（其 ENTRYPOINT 执行 init-cni 后退出）。复现时需自行补齐这些构建目标的缺口。

Sources: [Makefile](Makefile#L23-L30), [golang.sh](hack/lib/golang.sh#L154-L157), [Dockerfile](build/cni/Dockerfile#L9-L21), [daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L51-L64)

## 设计权衡与已知边界

从工程视角审视，这一实现做出了一系列值得权衡解读的取舍，下表给出可验证事实与对应分析：

| 维度 | 实现现状（代码事实） | 架构解读 |
| --- | --- | --- |
| 路由粒度 | 按子网注入 `ip route`，同网段 CIDR 跳过 | 规则数量与云边区域数成正比，规避逐 Pod 规则膨胀 |
| 寻址方式 | 每包经 APIServer field selector 查 Pod→Node | 无本地 IP 映射缓存；依赖边缘 Kube-API 端点可用性 |
| 协议处理 | 全部按 IP 帧透传，不解析四层 | TCP/UDP 一视同仁，无需按端口建流，但对无连接协议无会话概念 |
| SNAT 防护 | POSTROUTING 首位插入 ACCEPT，出接口排除 docker0 | 保护 TUN 出站帧的源地址不被宿主 CNI 改写 |
| 传输通道 | 独立协议 ID + Transient 中继回落 | 与 L4 代理流量隔离；隧道可靠性继承自 Tunnel 模块 |
| 设备命名 | 固定 `edge_tun0`，`CleanupAndExit` 时 flush 路由并删除设备 | 单实例假设明确（`sync.Once` 单例） |

Sources: [adapter.go](pkg/cni/adapter.go#L143-L174), [adapter.go](pkg/cni/adapter.go#L228-L242), [tunnel.go](pkg/tunnel/tunnel.go#L755), [tun.go](pkg/util/tunutils/tun.go#L244-L254)

配置类型中的 `EncapIP` 与 `TunMode` 字段目前没有实现消费点，注释表明它们分别对应"不允许手动配置的封装 IP"与"eBPF 快速路径"的演进方向——提案中亦将 eBPF 列为后续优化 iptables 转发效率的技术路线。这两个字段可以视为该特性从"可用"走向"高性能"的预留接口。

Sources: [types.go](pkg/apis/config/v1alpha1/types.go#L199-L204), [edgemesh-cni-proposal-cn.md](docs/proposal/edgemesh-cni-proposal-cn.md#L218-L233)

需要特别区分该特性与 iptables 服务劫持机制的职责边界：EdgeProxy 通过 iptables DNAT 拦截的是**Service ClusterIP** 流量（面向四层会话），而 EdgeCNI 通过内核路由拦截的是**PodIP** 流量（面向三层帧）；两者共享同一条 LibP2P 隧道底座但使用不同的流协议。理解这一分层后，可以进一步延伸阅读：

- 隧道底座的打洞、中继与节点发现机制：[P2P 隧道：基于 LibP2P 的跨子网通信](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)
- Service 层级的流量劫持实现：[流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)
- 中继节点配置与高可用联动：[高可用特性：动态中继连接与中继节点自动切换](13-gao-ke-yong-te-xing-dong-tai-zhong-ji-lian-jie-yu-zhong-ji-jie-dian-zi-dong-qie-huan)
- 部署参数全量说明：[配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)
- 该特性的完整演进提案：[设计提案：CNI、高可用、安全与可观测性演进方案](20-she-ji-ti-an-cni-gao-ke-yong-an-quan-yu-ke-guan-ce-xing-yan-jin-fang-an)