本页是 EdgeMesh 上手路线的第二站，目标是在一个已装好 KubeEdge（>= v1.7.0）的 Kubernetes 集群中，把 `edgemesh-agent` 部署到**每一个云侧与边缘节点**上。EdgeMesh 并不真正依赖 KubeEdge，它只与标准 Kubernetes API 交互；真正特殊的是边缘节点可能被割裂在不同网络中，因此官方借助"边缘 Kube-API 端点"功能来简化设置（该机制的展开属于下一页内容，本页只告诉你如何启用它）。官方提供 **Helm 安装**与**手动安装**两种方式，二者最终创建的资源完全等价，你可以按需二选一。

Sources: [docs/zh/README.md](docs/zh/README.md#L3-L11), [docs/zh/README.md](docs/zh/README.md#L31-L34)

## 部署前准备：三个前置步骤

无论选择哪种安装方式，都需要先完成三个前置步骤。它们分别解决三个问题：让 master 节点可以被调度代理的应用、让 EdgeMesh 不去劫持 Kubernetes API 服务本身、让边缘节点能访问到云端的元数据。

```shell
# 步骤 1：去除 K8s master 节点的污点
$ kubectl taint nodes --all node-role.kubernetes.io/master-
```

如果 master 节点上没有部署需要被代理的应用，步骤 1 可以省略。步骤 2 给 Kubernetes 默认的 `kubernetes` 服务添加过滤标签，因为正常情况下你不希望 EdgeMesh 代理这个服务本身：

```shell
# 步骤 2：给 Kubernetes API 服务添加过滤标签
$ kubectl label services kubernetes service.edgemesh.kubeedge.io/service-proxy-name=""
```

步骤 3 是启用 KubeEdge 的**边缘 Kube-API 端点**服务（Edge Kube-API Endpoint），这是让被隔离在网络孤岛中的边缘节点也能拿到 Kubernetes 元数据的关键开关。它的原理与详细配置属于独立主题，请阅读下一页：[边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao)。

| 步骤 | 命令 | 是否可省略 | 解决的问题 |
| --- | --- | --- | --- |
| 1. 去除 master 污点 | `kubectl taint nodes --all node-role.kubernetes.io/master-` | master 上没有待代理应用时可省略 | 允许应用调度到 master 节点 |
| 2. 过滤 kubernetes 服务 | `kubectl label services kubernetes service.edgemesh.kubeedge.io/service-proxy-name=""` | 不可省略 | 避免 EdgeMesh 代理 K8s API 服务自身 |
| 3. 启用边缘 Kube-API 端点 | 参见对应专页 | 不可省略 | 让网络隔离的边缘节点访问 K8s 元数据 |

Sources: [docs/zh/README.md](docs/zh/README.md#L13-L29)

## 两种安装方式如何选择

两条路径的**最终产物完全相同**：一组 ServiceAccount/RBAC 授权、两个 ConfigMap（agent 配置与 PSK 密钥）以及一个 DaemonSet 工作负载。区别只在于资源的交付方式——Helm 把这些 YAML 打包成参数化模板，通过 `--set` 注入 PSK 和中继节点；手动安装则要求你先编辑仓库里的静态 YAML 再 apply。对新手而言，Helm 的参数注入更不容易出错；手动安装的价值在于让你直接看到并修改每一份清单，便于深度定制。

```mermaid
flowchart TD
    A["前置准备完成（3 步）"] --> B{"选择安装方式"}
    B -->|"已安装 Helm 3，推荐"| C["Helm 安装"]
    B -->|"需要深度定制或学习清单结构"| D["手动安装"]
    C --> C1["openssl rand -base64 32 生成 PSK"]
    C1 --> C2["helm install + --set 注入 psk 与 relayNodes"]
    D --> D1["克隆仓库"]
    D1 --> D2["kubectl apply -f build/crds/istio/ 安装 CRD"]
    D2 --> D3["编辑 04-configmap.yaml<br/>设置 relayNodes 并替换 PSK"]
    D3 --> D4["kubectl apply -f build/agent/resources/"]
    C2 --> E["检验：kubectl get all -n kubeedge"]
    D4 --> E
    E --> F{"所有 Pod 均为 Running？"}
    F -->|"是"| G["部署完成，进入功能验证"]
    F -->|"否"| H["检查 relayNodes / PSK / 镜像"]
```

| 对比维度 | Helm 安装 | 手动安装 |
| --- | --- | --- |
| 前置工具 | Helm 3 | 仅 kubectl + 仓库代码 |
| CRD 安装 | 随 Chart 自动携带（`crds/istio/`） | 需要单独 `kubectl apply` |
| PSK 配置方式 | `--set agent.psk=<值>` 参数注入 | 手动编辑 `04-configmap.yaml` |
| relayNodes 配置方式 | `--set agent.relayNodes[0]...` 参数注入 | 手动编辑 `04-configmap.yaml` |
| 适用场景 | 标准部署、快速上手、CI/CD | 离线环境、深度定制、学习原理 |
| 卸载方式 | `helm uninstall edgemesh -n kubeedge` | 逐个删除对应资源 |

Sources: [docs/zh/README.md](docs/zh/README.md#L31-L34), [build/helm/edgemesh/README.md](build/helm/edgemesh/README.md#L35-L41)

## 方式一：Helm 安装

### 第一步：生成 PSK 并执行安装

PSK（预共享密钥，Pre-Shared Key）是所有 edgemesh-agent 之间建立加密隧道时的"身份口令"，同一个集群内必须一致。官方强烈要求**不要使用**仓库中自带的默认密钥，先用如下命令生成一个随机值：

```shell
$ openssl rand -base64 32
JugH9HP1XBouyO5pWGeZa8LtipDURrf17EJvUHcJGuQ=   # 仅作格式示例，请自行生成
```

然后执行安装。官方 Chart 直接以 GitHub 上的打包产物 `edgemesh.tgz` 为源，通过 `--set` 注入 PSK 与中继节点（relayNodes，即跨子网通信时代理转发流量的节点）信息：

```shell
$ helm install edgemesh --namespace kubeedge \
--set agent.psk=<your psk string> \
--set agent.relayNodes[0].nodeName=<your node name>,agent.relayNodes[0].advertiseAddress=<your advertise address list> \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh.tgz
```

以单个中继节点 `k8s-master` 为例；如果需要高可用，可以配置多个中继节点：

```shell
# 单个中继节点
$ helm install edgemesh --namespace kubeedge \
--set agent.psk=<your psk string> \
--set agent.relayNodes[0].nodeName=k8s-master,agent.relayNodes[0].advertiseAddress="{1.1.1.1}" \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh.tgz

# 两个中继节点
$ helm install edgemesh --namespace kubeedge \
--set agent.psk=<your psk string> \
--set agent.relayNodes[0].nodeName=k8s-master,agent.relayNodes[0].advertiseAddress="{1.1.1.1}" \
--set agent.relayNodes[1].nodeName=ke-edge1,agent.relayNodes[1].advertiseAddress="{2.2.2.2,3.3.3.3}" \
https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/helm/edgemesh.tgz
```

这里有一个对理解 Chart 很有价值的细节：父 Chart 顶层的 `agent.relayNodes` 与 agent 配置里的 `agent.modules.edgeTunnel.relayNodes` 是**同一件事**——模板渲染时会把顶层的 relayNodes 注入到 `edgeTunnel` 模块配置中，所以你只需要在 `--set` 里配置顶层参数即可。

| `--set` 参数 | 作用 | 是否必填 | 默认值 / 示例 |
| --- | --- | --- | --- |
| `agent.psk` | PSK 预共享密钥 | 强烈建议必填 | 默认值仅供格式参考，**必须重新生成** |
| `agent.relayNodes[N].nodeName` | 第 N 个中继节点的节点名 | 是 | 如 `k8s-master` |
| `agent.relayNodes[N].advertiseAddress` | 中继节点对外通告的地址列表 | 是 | `{1.1.1.1}` 或 `{2.2.2.2,3.3.3.3}` |
| `agent.image` | agent 容器镜像 | 否 | `kubeedge/edgemesh-agent:v1.17.0` |
| `agent.modules.edgeCNI.enable` | 是否启用边缘 CNI 模块 | 否 | `false`（默认仅启用 edgeProxy 与 edgeTunnel） |

Sources: [build/helm/edgemesh/README.md](build/helm/edgemesh/README.md#L7-L33), [docs/guide/security.md](docs/guide/security.md#L9-L26), [build/helm/edgemesh/values.yaml](build/helm/edgemesh/values.yaml#L13-L30), [build/helm/edgemesh/charts/agent/templates/04-configmap.yaml](build/helm/edgemesh/charts/agent/templates/04-configmap.yaml#L131-L140)

### 第二步：检验部署结果

安装完成后，先用 `helm ls -A` 确认 Release 状态为 `deployed`，再用 `kubectl get all -n kubeedge` 检查工作负载。预期看到：每个节点上都有一个 `edgemesh-agent` Pod 处于 `1/1 Running`，并且 `daemonset.apps/edgemesh-agent` 的 `DESIRED/CURRENT/READY/AVAILABLE` 四个数值相等（下面示例中均为 4，对应一个 master、一个云侧工作节点和两个边缘节点）：

```shell
$ helm ls -A
NAME            NAMESPACE       REVISION   STATUS     CHART           APP VERSION
edgemesh        kubeedge        1          deployed   edgemesh-0.1.0  latest

$ kubectl get all -n kubeedge -o wide
NAME                       READY   STATUS    RESTARTS   AGE   IP              NODE
pod/edgemesh-agent-7gf7g   1/1     Running   0          39s   192.168.0.71    k8s-node1
pod/edgemesh-agent-fwf86   1/1     Running   0          39s   192.168.0.229   k8s-master
pod/edgemesh-agent-twm6m   1/1     Running   0          39s   192.168.5.121   ke-edge2
pod/edgemesh-agent-xwxlp   1/1     Running   0          39s   192.168.5.187   ke-edge1

NAME                            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
daemonset.apps/edgemesh-agent   4         4         4       4            4
```

如需卸载，一条命令即可完成：

```shell
$ helm uninstall edgemesh -n kubeedge
```

Sources: [docs/zh/README.md](docs/zh/README.md#L43-L69), [build/helm/edgemesh/README.md](build/helm/edgemesh/README.md#L35-L41)

## 方式二：手动安装

### 第一步与第二步：获取代码并安装 CRD

手动安装的第一步是克隆仓库并进入目录；第二步是安装三个 Istio 系 CRD（Custom Resource Definition，自定义资源定义）。EdgeMesh 使用 Istio 的 `DestinationRule`、`Gateway`、`VirtualService` 三种 CR 来承载负载均衡策略、网关与路由配置，这是后续负载均衡与网关功能的基础：

```shell
$ git clone https://github.com/kubeedge/edgemesh.git
$ cd edgemesh

$ kubectl apply -f build/crds/istio/
customresourcedefinition.apiextensions.k8s.io/destinationrules.networking.istio.io created
customresourcedefinition.apiextensions.k8s.io/gateways.networking.istio.io created
customresourcedefinition.apiextensions.k8s.io/virtualservices.networking.istio.io created
```

Sources: [docs/zh/README.md](docs/zh/README.md#L73-L84)

### 第三步：部署资源清单

部署前**必须**先编辑 `build/agent/resources/04-configmap.yaml`：根据你的集群把注释掉的 `relayNodes` 打开并填入真实的中继节点名与通告地址，同时替换掉默认的 PSK 值（官方提示明确要求这么做）。完成后再一次性应用整个资源目录：

```shell
$ kubectl apply -f build/agent/resources/
serviceaccount/edgemesh-agent created
clusterrole.rbac.authorization.k8s.io/edgemesh-agent created
clusterrolebinding.rbac.authorization.k8s.io/edgemesh-agent created
configmap/edgemesh-agent-cfg created
configmap/edgemesh-agent-psk created
daemonset.apps/edgemesh-agent created
```

这 5 个 YAML 文件按编号顺序创建了 6 个资源，各司其职：

| 清单文件 | 创建的资源 | 作用 |
| --- | --- | --- |
| `01-serviceaccount.yaml` | ServiceAccount `edgemesh-agent` | agent Pod 的身份 |
| `02-clusterrole.yaml` | ClusterRole `edgemesh-agent` | 声明 agent 需要的集群级 API 权限 |
| `03-clusterrolebinding.yaml` | ClusterRoleBinding | 将角色绑定到 ServiceAccount |
| `04-configmap.yaml` | ConfigMap `edgemesh-agent-cfg` | agent 的模块化配置（含 relayNodes） |
| `04-configmap.yaml` | ConfigMap `edgemesh-agent-psk` | 存放 PSK 预共享密钥 |
| `05-daemonset.yaml` | DaemonSet `edgemesh-agent` | 保证每个节点运行一个 agent Pod |

`04-configmap.yaml` 中默认只启用了两个模块：`edgeProxy`（流量代理）与 `edgeTunnel`（P2P 隧道），`edgeCNI` 处于关闭状态；`relayNodes` 配置以注释形式给出模板。第二个 ConfigMap 则只承载一个字段——由 `openssl rand -base64 32` 生成的 `psk` 值，文件中的注释同样警告不要沿用默认密钥：

```yaml
# build/agent/resources/04-configmap.yaml（节选）
data:
  edgemesh-agent.yaml: |
    modules:
      edgeProxy:
        enable: true
      edgeTunnel:
        enable: true
        #relayNodes:
        #- nodeName: <your relay node name1>
        #  advertiseAddress:
        #  - 1.1.1.1
---
data:
  # Generated by `openssl rand -base64 32`
  # NOTE: Don't use this psk, please regenerate it!!!
  psk: JugH9HP1XBouyO5pWGeZa8LtipDURrf17EJvUHcJGuQ=
```

Sources: [docs/zh/README.md](docs/zh/README.md#L86-L100), [build/agent/resources/04-configmap.yaml](build/agent/resources/04-configmap.yaml#L1-L38)

### 第四步：检验部署结果

检验方法与 Helm 安装完全一致——手动路径与 Helm 路径创建的资源是同一套，因此最终状态也应当一致：

```shell
$ kubectl get all -n kubeedge -o wide
NAME                       READY   STATUS    RESTARTS   AGE   NODE
pod/edgemesh-agent-7gf7g   1/1     Running   0          39s   k8s-node1
pod/edgemesh-agent-fwf86   1/1     Running   0          39s   k8s-master
pod/edgemesh-agent-twm6m   1/1     Running   0          39s   ke-edge2
pod/edgemesh-agent-xwxlp   1/1     Running   0          39s   ke-edge1

NAME                            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
daemonset.apps/edgemesh-agent   4         4         4       4            4
```

Sources: [docs/zh/README.md](docs/zh/README.md#L102-L109)

## 部署产物速览：你的集群里发生了什么

无论走哪条路径，部署完成后的集群形态是相同的：一个 **DaemonSet**（守护进程集，保证每个节点上有且仅有一个 Pod 副本）在每个云侧与边缘节点上各拉起一个 edgemesh-agent Pod。从 DaemonSet 清单可以看到几个关键设计：容器以 `hostNetwork: true` 直接使用宿主机网络，以 `privileged: true` 特权模式运行（因为需要操作 iptables 劫持流量），并通过 Downward API 注入 `NODE_NAME` 与 `NAMESPACE` 两个环境变量；同时挂载了 4 个卷——配置、DNS 解析文件、宿主机时区以及 PSK 密钥。

```mermaid
flowchart LR
    subgraph K8S["KubeEdge 集群"]
        subgraph CLOUD["云侧节点"]
            P1["Pod: edgemesh-agent<br/>hostNetwork + privileged"]
        end
        subgraph EDGE["边缘节点（可能网络隔离）"]
            P2["Pod: edgemesh-agent"]
            P3["Pod: edgemesh-agent"]
        end
    end
    CFG[("ConfigMap<br/>edgemesh-agent-cfg")] -.->|"挂载 /etc/edgemesh/config"| P1
    PSK[("ConfigMap<br/>edgemesh-agent-psk")] -.->|"挂载 /etc/edgemesh"| P1
    CFG -.-> P2
    PSK -.-> P3
    P1 <-->|"PSK 加密的 P2P 隧道"| P2
    P2 <--> P3
```

部署相关的所有产物都集中在 `build/` 目录下，两条安装路径共用同一组 CRD 定义：

```
build/
├── crds/istio/              # 手动安装使用的 3 个 Istio CRD
├── agent/resources/         # 手动安装清单（5 个编号 YAML）
│   ├── 01-serviceaccount.yaml
│   ├── 02-clusterrole.yaml
│   ├── 03-clusterrolebinding.yaml
│   ├── 04-configmap.yaml    # agent 配置 + PSK（两个 ConfigMap）
│   └── 05-daemonset.yaml    # DaemonSet 工作负载
└── helm/edgemesh/           # Helm 父 Chart
    ├── charts/agent/        # agent 子 Chart（同样 5 类模板）
    ├── charts/spiderpool/   # 可选子 Chart（默认全部关闭）
    ├── crds/istio/          # Chart 自带的同一组 CRD
    ├── values.yaml          # 父 Chart 默认值
    └── edgemesh.tgz         # 打包产物（官方安装命令直接引用）
```

Sources: [build/agent/resources/05-daemonset.yaml](build/agent/resources/05-daemonset.yaml#L20-L68), [build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml](build/helm/edgemesh/charts/agent/templates/05-daemonset.yaml#L9-L41)

## 部署检查清单与常见问题

新手部署失败大多源于两个"官方反复强调"的点：**PSK 忘记重新生成**与 **relayNodes 忘记配置**。下面的清单把本页所有关键动作收敛成一张表，部署后可逐项核对：

| 检查项 | 核对方法 | 依据 |
| --- | --- | --- |
| PSK 已替换为随机新值 | `openssl rand -base64 32` 生成后，确认 `--set agent.psk` 或 `04-configmap.yaml` 中已使用新值 | 默认 PSK 被标记为不可直接使用 |
| relayNodes 已配置 | Helm：`--set agent.relayNodes[0]...` 已传入；手动：`04-configmap.yaml` 中已取消注释并填写 | 部署前提示要求按集群设置 |
| Release/资源状态正常 | `helm ls -A` 显示 `deployed`；`kubectl get all -n kubeedge` 全部 `Running` | 官方检验步骤 |
| kubernetes 服务已过滤 | `kubectl get svc kubernetes --show-labels` 含 `service.edgemesh.kubeedge.io/service-proxy-name=""` | 前置准备步骤 2 |
| 中继节点地址可达 | `advertiseAddress` 填写的是对应节点真实可路由 IP | 多中继节点示例中每个节点独立地址列表 |

Sources: [docs/zh/README.md](docs/zh/README.md#L98-L100), [docs/guide/security.md](docs/guide/security.md#L9-L32), [build/helm/edgemesh/README.md](build/helm/edgemesh/README.md#L27-L33)

## 下一步：推荐的阅读路径

部署成功只是第一步。建议按以下顺序继续：先阅读 [边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao) 补全前置准备第 3 步的原理理解；然后通过 [功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li) 用真实流量确认部署生效；若想理解 agent 内部为何采用单点 DaemonSet 架构，可回到 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue)。进阶阶段，PSK 的安全机制细节见 [安全机制：PSK 身份认证与加密传输](14-an-quan-ji-zhi-psk-shen-fen-ren-zheng-yu-jia-mi-chuan-shu)，全部 Helm 参数与 ConfigMap 字段的完整解析见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-can-kao-helm-can-shu-yu-configmap-wan-zheng-ji-xi)。