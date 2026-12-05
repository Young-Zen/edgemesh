本文面向希望理解乃至扩展 EdgeMesh 自动化测试体系的进阶开发者，剖析 `tests/` 目录下两套相互独立的验证子系统：基于 Ginkgo v2 的 **e2e 流量测试框架**（验证服务发现、HTTP/TCP 流量治理在边缘场景下的功能正确性）与基于原生并发的**负载均衡压测工具**（验证各 LB 策略的流量分布合理性）。全文覆盖框架分层设计、测试环境一键拉起机制、CI 集成链路以及压测程序的并发模型与结果解读。

## 测试体系全景：两套定位不同的验证子系统

从仓库顶层目录看，`tests/` 下并存三个子目录，但实际承担职责的只有两个。`tests/e2e` 是与 KubeEdge 上游测试框架同源的功能回归套件——它直接复用了 `github.com/kubeedge/kubeedge/tests/e2e` 中的 `utils`、`constants` 包（如 `TestContext`、`LoadConfig`、HTTP 常量），仅在其上构建 EdgeMesh 特有的流量验证逻辑；`tests/loadbalance` 则是一个完全独立的 `main` 程序，不依赖 Ginkgo，专用于对负载均衡策略做高频请求压测。`tests/benchmark` 目录仅包含一个 `.empty` 占位文件，属于保留目录，暂无实质内容。

Sources: [go.mod](go.mod#L17-L23), [tests/benchmark/.empty](tests/benchmark/.empty#L1-L1)

两个子系统在工程形态上有明确分野，这决定了它们的运行方式、依赖链与结果语义：

| 维度 | tests/e2e（流量功能回归） | tests/loadbalance（LB 策略压测） |
|------|--------------------------|--------------------------------|
| 测试框架 | Ginkgo v2 + Gomega（BDD 风格） | 无框架，原生 `main` + goroutine 并发 |
| 验证目标 | 功能正确性：DNS 解析、HTTP 状态码、TCP 回包 | 策略分布合理性：各副本流量占比、请求成功率 |
| 环境依赖 | kind + keadm 拉起云边集群（脚本自动搭建） | 需已部署 EdgeMesh 的现成集群 |
| 触发入口 | `make e2e` | `make lb` |
| 应用镜像 | `serve_hostname`、`tcp-reply-edgemesh` | `poorunga/serve_hostname`（5 副本） |

Sources: [Makefile](Makefile#L114-L130), [Makefile](Makefile#L151-L165), [tests/loadbalance/loadbalance.go](tests/loadbalance/loadbalance.go#L1-L30)

从分层视角看，e2e 框架内部呈「套件层 → 辅助层 → 编排层」三段式结构：Ginkgo 套件定义断言语义，`k8s` 辅助包封装集群操作与输出解析，Shell 脚本负责环境生命周期编排。理解这一分层是扩展新用例的前提。

```mermaid
flowchart TB
    subgraph 编排层["编排层：tests/e2e/scripts"]
        EXEC[execute.sh<br/>总控入口] --> COMPILE[compile.sh<br/>ginkgo build 编译]
        EXEC --> LOCALUP[hack/local-up-edgemesh.sh<br/>kind + keadm 拉起环境]
        EXEC --> FAST[fast_test.sh<br/>注入参数并运行二进制]
        FAST --> LOG[/tmp/testcase.log<br/>结果汇总解析/]
    end
    subgraph 套件层["套件层：tests/e2e/traffic"]
        SUITE[traffic_suite_test.go<br/>TestMain + BeforeSuite]
        CASES[traffic_test.go<br/>3 个 It 用例]
        TS[testsuite.go<br/>应用工厂函数]
    end
    subgraph 辅助层["辅助层：tests/e2e/k8s"]
        TOOLS[tools.go<br/>Deployment/Service 创建与清理]
        POD[pod.go<br/>Informer 等待 Pod 就绪]
        DOCKER[docker.go<br/>docker exec 与输出解析]
        SVC[service.go<br/>Service 查询]
    end
    FAST --> SUITE --> CASES --> TS --> TOOLS
    CASES --> DOCKER
    CASES --> SVC
    TOOLS --> POD
```

Sources: [tests/e2e/scripts/execute.sh](tests/e2e/scripts/execute.sh#L35-L54), [tests/e2e/traffic/traffic_suite_test.go](tests/e2e/traffic/traffic_suite_test.go#L25-L31)

## e2e 套件层：Ginkgo 用例组织与生命周期

套件入口 `traffic_suite_test.go` 完成两件事。其一是 `TestMain`：它把 KubeEdge 上游测试框架的命令行 Flags（如 `--kube-master`、`--kubeconfig`）拷贝进 Go 标准库并桥接到 pflag，使得测试二进制可以像 kubeedge 自身 e2e 一样接受 apiserver 地址与凭证参数——这也是后续 `fast_test.sh` 能通过命令行注入集群信息的基础。其二是定义 `TestEdgeMeshTraffic` 套件函数：`BeforeSuite` 中通过 `utils.LoadConfig()` 构建 `TestContext`，并预先部署一个 busybox 工具 Pod 到 `lan=edge-lan-01` 标签的边缘节点，随后从 Pod 状态中截取容器 ID（剥掉 `docker://` 前缀）供所有用例通过 `docker exec` 注入流量；`AfterSuite` 负责回收该工具 Pod。

Sources: [traffic_suite_test.go](tests/e2e/traffic/traffic_suite_test.go#L25-L31), [traffic_suite_test.go](tests/e2e/traffic/traffic_suite_test.go#L36-L49)

用例主体集中在 `traffic_test.go` 的单一 `Describe("Traffic")` 下，三个用例共享同一个 `Context("Test same lan features")`，即**当前套件只覆盖同子网（同 LAN）场景**。每个用例的 `BeforeEach` 启动独立计时器（来自 KubeEdge utils 的 `TestTimerGroup`）并休眠 5 秒做环境缓冲；`AfterEach` 则根据用例生成的随机 UID 反查 Deployment 列表并调用 `CleanupApplication` 清理本轮资源——随机 UID + 按需清理的组合保证了用例可重复执行而不残留脏资源。

Sources: [traffic_test.go](tests/e2e/traffic/traffic_test.go#L17-L53)

三个用例与被验证的 EdgeMesh 特性一一对应：

| 用例名 | 验证特性 | 部署的应用 | 流量注入方式 | 断言 |
|--------|---------|-----------|-------------|------|
| `E2E_TRAFFIC_SAME_LAN_SERVICE_DISCOVERY` | 服务发现（EdgeDNS） | `serve_hostname` | busybox 内 `dig <svc>.default.svc.cluster.local. A` | dig 解析 IP == Service ClusterIP |
| `E2E_TRAFFIC_SAME_LAN_HTTP_TRAFFIC_Governance` | HTTP 流量治理 | `serve_hostname` | busybox 内 `curl -w %{http_code} <svc>.default:12345` | HTTP 状态码 == 200 |
| `E2E_TRAFFIC_SAME_LAN_TCP_TRAFFIC_Governance` | TCP 流量转发 | `tcp-reply-edgemesh:v1.0` | busybox 内 `curl <svc>.default:12345` | TCP 回包内容 == `"edgemesh"` |

Sources: [traffic_test.go](tests/e2e/traffic/traffic_test.go#L55-L94), [traffic_test.go](tests/e2e/traffic/traffic_test.go#L96-L130), [traffic_test.go](tests/e2e/traffic/traffic_test.go#L132-L162)

值得注意的工程细节是**重试语义的设计差异**。三个用例都内置 `retryTime=3、intervalTime=5s` 的轮询循环，原因在源码注释中写明："the pod running no equals to the server ready"——Pod 进入 Running 态不代表应用端口已开始监听。服务发现用例在 `dig` 命令成功执行且解析出非空 IP 后才提前退出循环；HTTP 用例额外检查状态码必须为 200 才跳出；TCP 用例则只以命令退出码为判断依据，并在最终断言回包内容。这种「命令可执行 → 输出可解析 → 语义可断言」的递进式就绪判定，是边缘环境下测试稳定性的关键。

Sources: [traffic_test.go](tests/e2e/traffic/traffic_test.go#L109-L124), [traffic_test.go](tests/e2e/traffic/traffic_test.go#L17-L20)

用例所需的应用拓扑由 `testsuite.go` 中的两个工厂函数预定义：`CreateHostnameApplication` 固定镜像 `k8s.gcr.io/serve_hostname`（容器端口 9376，服务端口名 `http-0`），`CreateTCPReplyEdgemeshApplication` 固定镜像 `kevindavis/tcp-reply-edgemesh:v1.0`（容器端口 9001，服务端口名 `tcp-0`）。两者都接受 `nodeSelector` 参数——所有用例统一传入 `{"lan": "edge-lan-01"}`，将应用强制调度到边缘节点，这正是「同 LAN」语义的实现方式。

Sources: [testsuite.go](tests/e2e/traffic/testsuite.go#L14-L31), [testsuite.go](tests/e2e/traffic/testsuite.go#L33-L49)

## e2e 辅助层：集群操作封装与输出解析

`tests/e2e/k8s` 包是对 Kubernetes 原生 API 的轻量封装，全部通过**原始 HTTP 请求**而非 client-go 访问 apiserver（与 KubeEdge 上游测试框架保持一致）。其中 `tools.go` 是资源生命周期管理的核心：`generateApplication` 依据 `ApplicationConfig` 生成 Deployment 与 Service 对象；`createApplication` 以 5 次重试、每次等待 15 秒的节奏提交 Deployment，并用 240 秒超时的 `WaitforPodsRunning` 等待就绪——若判定为超时（通过 `errors.IsTimeout`），则清理本轮资源后整轮重试，形成「创建 → 等待 → 超时清理 → 重试」的自愈闭环。`CleanupApplication` 的删除顺序也有讲究：先查 Service 拿到 selector 对应的 Pod 列表，删除 Deployment 后用 `CheckPodDeleteState` 确认 Pod 真正消失，最后才删 Service，避免删除过程中的状态竞态。

Sources: [tools.go](tests/e2e/k8s/tools.go#L177-L235), [tools.go](tests/e2e/k8s/tools.go#L237-L279), [errors/error.go](tests/e2e/errors/error.go#L7-L29)

`WaitforPodsRunning` 的实现是辅助层中最具架构意味的部分：它没有采用轮询，而是基于 client-go 的 **ListWatch Informer** 监听全命名空间 Pod 的 Update 事件，每收到一次更新就重算目标 Pod 列表中处于 Running 态的数量，全部就绪即向 signal 通道发送信号；外层用 `select` 同时监听该信号与超时定时器，超时则返回自定义的 `TimeoutErr`（实现了 `Timeout() bool` 接口以支持上游 `errors.IsTimeout` 风格的判断）。事件驱动等待相比固定间隔轮询能更快感知就绪，同时超时兜底防止用例无限挂起。

Sources: [pod.go](tests/e2e/k8s/pod.go#L52-L134)

其余辅助函数围绕「从命令输出中提取断言依据」展开：`CallSysCommand` 通过 `/bin/sh -c` 执行宿主机命令（典型命令即 `docker exec -i <busybox容器ID> dig/curl ...`），并把 stderr 合并进错误信息便于排障；`FetchIPFromDigOutput` 对 dig 输出先去空格和 Tab，再定位 `IN A` 标记截取 IP；`FetchHostnameAndStatusCodeFromOutput` 按换行切分 `curl -w %{http_code}` 的输出（第一行为 hostname，第二行为状态码）；`FetchTCPReplyFromOutput` 仅做 TrimSpace。`GetService` 则通过 REST 路径 `/api/v1/namespaces/default/services/<name>` 读取 Service 对象，为服务发现用例提供 ClusterIP 基准值。

Sources: [docker.go](tests/e2e/k8s/docker.go#L13-L41), [docker.go](tests/e2e/k8s/docker.go#L43-L59), [service.go](tests/e2e/k8s/service.go#L13-L41)

所有对 apiserver 的写请求统一走 `handlePostRequest2K8s`：构造 `Content-Type: application/json` 的 POST，并显式配置 `InsecureSkipVerify: true` 跳过 TLS 校验（测试集群的自签证书场景），同时用 `ginkgo.GinkgoRecover()` 兜底 goroutine 内的断言失败。

Sources: [http.go](tests/e2e/k8s/http.go#L14-L39)

## 测试环境一键拉起：local-up-edgemesh.sh 的拓扑设计

e2e 套件的前提是一个真实的云边拓扑，`hack/local-up-edgemesh.sh` 负责在单机上自动化构建它。执行序列为：kind 创建名为 `test` 的集群（control-plane 容器额外映射 10000/10002 端口，供云边通信）→ `kubectl proxy` 在宿主机 8090 端口对 apiserver 做无鉴权反向代理 → keadm init 安装 CloudCore → keadm join 以 `edge-node` 名字加入边缘节点 → 修改 edgecore 配置注入 `clusterDNS: 169.254.96.16`（指向 EdgeDNS 的内置 DNS 地址）并重启 → 构建本仓库的 agent 镜像并 `kind load` 进集群 → Helm 安装 EdgeMesh → 给边缘节点打上 `lan=edge-lan-01` 标签（与用例的 nodeSelector 呼应）→ 应用 Istio CRD（DestinationRule 等策略对象的依赖）。

Sources: [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L73-L90), [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L98-L108), [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L115-L153)

```mermaid
flowchart LR
    subgraph 宿主机
        PROXY["kubectl proxy :8090<br/>（无鉴权 apiserver 反向代理）"]
        BUSYBOX["busybox 工具容器<br/>（docker exec 注入 dig/curl）"]
    end
    subgraph kind 集群 test
        CP["test-control-plane<br/>CloudCore + edgemesh-agent<br/>（relayNode）"]
        EDGE["edge-node<br/>edgecore + edgemesh-agent<br/>lan=edge-lan-01"]
        APP["hostname / tcp-reply 应用 Pod<br/>（nodeSelector 调度至此）"]
    end
    PROXY -->|"kubeAPIConfig.master"| CP
    BUSYBOX -->|"docker exec"| EDGE
    CP <-->|"libp2p 隧道 :10000"| EDGE
    EDGE -->|"EdgeDNS 169.254.96.16<br/>+ 流量转发"| APP
```

Helm 安装参数透露了测试环境的三个关键配置：`agent.kubeAPIConfig.master` 指向上一步的 8090 代理地址（边缘节点无法直连 apiserver 时经由宿主机代理访问）；`agent.modules.edgeDNS.cacheDNS.enable=true` 开启 DNS 缓存（服务发现用例的直接被测能力）；`agent.psk` 与 `relayNodes` 分别设置预共享密钥并把 control-plane 节点指定为中继节点。脚本还通过 `CLEANUP_CMDS` 数组以**逆序**回放所有清理命令（kind 删集群、keadm reset、杀 proxy 进程等），保证环境可完全复原。

Sources: [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L176-L189), [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L244-L251), [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L191-L200)

脚本的运行模式由 `ENABLE_DAEMON` 环境变量切换：默认的前台模式注册 `trap cleanup EXIT`，进程退出即拆环境，适合开发者本地调试；`ENABLE_DAEMON=true`（即 e2e 脚本的调用方式）则跳过退出陷阱、直接执行 `do_up` 后保持集群存活，把环境生命周期交给上层脚本接管——这正是为无人值守 CI 设计的形态。

Sources: [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L299-L309)

## 端到端执行链路与 CI 集成

`make e2e` 直通 `tests/e2e/scripts/execute.sh`，其完整链路为：先执行 `cleanup.sh` 清理历史产物（`/tmp` 下的 kubeedge 目录、`config.json`、所有 `.test` 二进制）→ `compile.sh` 调用 `ginkgo build -r` 编译出 `traffic.test` 可执行文件 → 以 `ENABLE_DAEMON=true` 拉起上述测试环境 → 执行 `kubectl create clusterrolebinding system:anonymous`（为 apiserver 代理的匿名访问放行）→ 调用 `fast_test.sh` 运行套件 → 从 `/tmp/testcase.log` 中 grep `SUCCESS!/FAIL!` 等标记汇总通过/失败数，失败则 `exit 1`。

Sources: [execute.sh](tests/e2e/scripts/execute.sh#L31-L54), [cleanup.sh](tests/e2e/scripts/cleanup.sh#L19-L25)

`fast_test.sh` 承担「参数注入 + 结果留痕」两个职责：它用 `docker inspect` 探测 `test-control-plane` 容器的 IP 作为 `MASTER_IP`，导出 `KUBECONFIG` 与 `CHECK_EDGECORE_ENVIRONMENT=false`（绕过 edgecore 环境检查），随后以 `ginkgo -v ./traffic/traffic.test -- --kube-master=... --kubeconfig=... --test.v` 的形式运行编译产物，输出经 `tee -a` 追加到 `/tmp/testcase.log`；测试结束后还会打印 edgemesh 容器日志，便于失败时直接定位 agent 侧问题。

Sources: [fast_test.sh](tests/e2e/scripts/fast_test.sh#L26-L38), [fast_test.sh](tests/e2e/scripts/fast_test.sh#L47-L48)

CI 侧的集成非常直接：`.github/workflows/main.yaml` 中的 `e2e_test` job 预装 Ginkgo CLI、kind v0.19.0、kubectl v1.27.7 与 keadm v1.13.3（版本由工作流级环境变量 `KUBEEDGE_VERSION` 锚定），最后一步执行 `make e2e`，即在 GitHub Actions 的 ubuntu runner 上完成「编译 → 拉环境 → 跑用例 → 汇总判定」的完整闭环。另需注意 Makefile 中 e2e 目标处保留有一行注释，说明曾因「CI 并行 PR 共用同一 master 导致失败」而临时注释过部分逻辑——这提示该套件目前假设单实例独占集群运行。

Sources: [main.yaml](.github/workflows/main.yaml#L71-L110), [Makefile](Makefile#L127-L129)

## 负载均衡压测：tests/loadbalance 的并发模型

与 e2e 套件的 BDD 风格不同，`tests/loadbalance` 是一个自包含的压测程序。其 `main` 流程为线性编排：解析命令行参数 → 同时创建 Kubernetes 与 Istio 两套 clientset → 依 YAML 文件创建 Deployment 与 Service → 若指定了 DestinationRule 文件则额外创建（这是切换 LB 策略的开关）→ 固定休眠 5 秒后轮询等待所有 Pod Running → 从 Service 对象推导测试 URL（`http://<ClusterIP>:<ports[0].port>`）→ 执行压测并打印分布 → `defer Cleanup` 逆序删除 DR、Service、Deployment。程序对请求失败的定义很严格：任何请求错误或非 200 响应都计入 `Failure`。

Sources: [loadbalance.go](tests/loadbalance/loadbalance.go#L99-L167), [kube.go](tests/loadbalance/kube.go#L26-L35)

压测核心 `Tester.Test()` 采用 **WaitGroup 驱动的全并发模型**：一次性发起 `Counter` 个 goroutine（默认 500，压测时通常设为 10000），每个 goroutine 独立 GET 测试 URL，成功响应的 body（`serve_hostname` 会返回响应 Pod 的主机名）经 TrimSpace 后作为 key 写入共享的 `AppMap` 计数表——写入时通过 `sync.Mutex` 保护，读取统计在 `wg.Wait()` 全部收敛之后，因此不存在竞态窗口。这种「一次性全并发」的模式与真实客户端的渐进压测不同，它更接近瞬时洪峰，对代理链路的并发处理能力是比策略分布更苛刻的考验；配合 2 秒的 HTTP Client 超时，任何挂起的请求都会被计入失败。

Sources: [loadbalance.go](tests/loadbalance/loadbalance.go#L22-L43), [loadbalance.go](tests/loadbalance/loadbalance.go#L45-L69), [loadbalance.go](tests/loadbalance/loadbalance.go#L71-L76)

压测资源固定为 5 副本的 hostname 应用，且 Deployment 通过 nodeAffinity 显式**排除**带 edge 角色标签的节点——即应用运行在云端 master 节点上，压测流量从集群内发起、经 EdgeMesh 转发后回落到云侧副本。两种策略的组合由三个 YAML 文件定义：

| 资源文件 | 内容 | 在压测中的角色 |
|---------|------|---------------|
| `hostname-deploy.yaml` | 5 副本 `poorunga/serve_hostname`，nodeAffinity 排除边缘节点 | 流量后端 |
| `hostname-svc.yaml` | Service 端口 12345 → targetPort 9376 | 压测入口 |
| `hostname-dr-random.yaml` | DestinationRule `trafficPolicy.loadBalancer.simple: RANDOM` | 省略即为默认轮询，指定则切换随机策略 |

Sources: [hostname-deploy.yaml](tests/loadbalance/hostname-deploy.yaml#L1-L32), [hostname-svc.yaml](tests/loadbalance/hostname-svc.yaml#L1-L13), [hostname-dr-random.yaml](tests/loadbalance/hostname-dr-random.yaml#L1-L10)

`execute.sh` 将两轮压测串联为标准验收流程：先以无 DestinationRule 配置跑 Round Robin（10000 次请求），间隔 3 秒后再附加 RANDOM 策略的 DestinationRule 跑 Random（同样 10000 次），结束后清理二进制。README 记录的参考基线显示：轮询策略下 5 个副本的占比落在 18.6%~20.6% 区间，随机策略下为 18.1%~23.1%，两轮 `Failure` 均为 0——即**判定标准是双重的：成功率必须 100%，且各副本分布应均匀收敛于 20% 理论值附近**。这两个策略恰好对应 `pkg/loadbalancer` 中 DestinationRule 驱动的策略体系，压测结果是对该模块运行时行为的直接验收。

Sources: [execute.sh](tests/loadbalance/execute.sh#L18-L30), [README.md](tests/loadbalance/README.md#L24-L53)

## 本地实操速查

在已满足 Go/Docker/kind/keadm/Helm 前提的 Linux 环境上，两条命令即可分别触发两套子系统：

| 命令 | 实际执行 | 前置条件 | 产出 |
|------|---------|---------|------|
| `make e2e` | `tests/e2e/scripts/execute.sh`（编译 + 拉环境 + 跑用例 + 清理） | 本机可运行 kind 容器，已安装 ginkgo CLI | `/tmp/testcase.log` 中的通过/失败汇总，失败时非零退出 |
| `make lb` | `tests/loadbalance/execute.sh`（编译 + RR/Random 两轮压测 + 清理） | 已部署 EdgeMesh 且 kubeconfig 可用的现成集群 | 两轮各副本流量占比统计（stdout） |
| `bash hack/local-up-edgemesh.sh` | 前台模式拉起云边环境，Ctrl-C 拆除 | 同 `make e2e` 的工具链 | 可交互调试的本地集群（kubeconfig 位于 `local-up-tmp/`） |

Sources: [Makefile](Makefile#L114-L130), [Makefile](Makefile#L151-L165), [local-up-edgemesh.sh](hack/local-up-edgemesh.sh#L287-L297)

对于需要扩展用例的开发者，标准路径是：在 `traffic_test.go` 中新增 `It` 块（沿用 `BeforeEach/AfterEach` 与重试模式）→ 若需新的应用拓扑则在 `testsuite.go` 增加工厂函数并在 `tools.go` 的 `ApplicationConfig` 框架下组装 → 输出解析器放 `k8s/docker.go`。整个过程不需要触碰脚本层，环境编排与用例语义完全解耦。

Sources: [traffic_test.go](tests/e2e/traffic/traffic_test.go#L30-L53), [tools.go](tests/e2e/k8s/tools.go#L163-L175)

## 局限与演进空间

基于上述代码事实，当前测试体系存在几个明确的边界。其一，**e2e 覆盖面局限于同 LAN 场景**：三个用例的 nodeSelector 全部指向 `edge-lan-01`，跨子网的隧道打洞、中继转发等核心能力尚无自动化回归（`lan2NodeNames` 的 map 结构已为多 LAN 扩展预留了空间）。其二，**输出解析依赖宿主机 Docker**：用例通过 `docker exec` 注入流量，这隐含要求边缘容器运行时为 Docker 且测试进程与节点同宿主机，容器化 CI 之外的环境适应性有限。其三，**压测与功能验证相互独立**：`tests/loadbalance` 只统计分布与成功率，无时延/吞吐指标，且 `tests/benchmark` 目录仍为空占位，性能基准体系尚未成形。

Sources: [traffic_suite_test.go](tests/e2e/traffic/traffic_suite_test.go#L18-L23), [traffic_test.go](tests/e2e/traffic/traffic_test.go#L60-L62), [docker.go](tests/e2e/k8s/docker.go#L13-L25), [tests/benchmark/.empty](tests/benchmark/.empty#L1-L1)

## 延伸阅读

理解本页的测试框架后，建议按以下路径深入被测对象：负载均衡压测所验证的策略实现详见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)；e2e 服务发现用例背后的 DNS 机制详见 [服务发现：基于 CoreDNS 的节点级内置 DNS 服务器](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi)；流量转发链路的内部实现详见 [流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)；环境搭建涉及的 Helm 参数细节详见 [配置项参考：Helm 参数与 ConfigMap 完整解析](16-pei-zhi-xiang-kao-helm-can-shu-yu-configmap-wan-zheng-jie-xi)；若要手工验证更多协议用例（HTTPS/WebSocket/UDP），参见 [功能验证：HTTP/TCP/WebSocket/UDP 等流量转发测试用例](4-gong-neng-yan-zheng-http-tcp-websocket-udp-deng-liu-liang-zhuan-fa-ce-shi-yong-li)。