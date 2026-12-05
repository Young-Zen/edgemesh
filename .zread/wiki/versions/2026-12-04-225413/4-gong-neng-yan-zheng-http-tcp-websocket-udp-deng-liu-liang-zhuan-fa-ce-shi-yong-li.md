完成 EdgeMesh 部署后，如何确认"边缘访问服务"这条链路真的通了？本页提供一套官方验证方案：通过 `examples/` 目录下现成的 YAML 文件，逐一部署 HTTP、HTTPS、TCP、WebSocket、UDP 应用，在测试容器中用 `curl`、`telnet`、`nc` 等基础工具发起访问，并核对返回结果。全部测试用例的对应文件都集中在仓库的 `examples` 目录中，每一步都可以复制粘贴执行 [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L1-L3)。

本页位于"快速上手"章节的末尾：前置阅读为 [快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang) 与 [边缘 Kube-API 端点：打通云边元数据通道](3-bian-yuan-kube-api-duan-dian-da-tong-yun-bian-yuan-shu-ju-tong-dao)；完成验证后，可进入 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue) 深入理解原理。

## 测试用例总览与验证原理

七组用例覆盖了 EdgeMesh 最核心的两项能力——**服务发现**（用域名而非 IP 访问服务）与**流量转发**（跨节点把流量送达边缘 Pod）。每组用例都遵循同一个模式：先 `kubectl apply` 部署应用与 Service，再进入测试容器访问 Service 域名，最后核对返回内容。

| 测试项 | 示例文件 | 访问工具 | 预期结果 |
| --- | --- | --- | --- |
| HTTP | `examples/hostname.yaml` | `curl` | 返回 Pod 主机名 |
| HTTPS | `examples/nginx-https/tools.sh` | `curl`（带证书） | 返回 nginx 欢迎页 |
| TCP | `examples/tcp-echo-service.yaml` | `telnet` | 返回 Pod/节点信息 |
| WebSocket | `examples/websocket.yaml` | 自带 `client` 程序 | 每秒收到回显时间戳 |
| UDP | `examples/hostname-udp.yaml` | `nc -u` | 返回 Pod 主机名 |
| 负载均衡 | `examples/hostname-lb-random.yaml` | 多次 `curl` | 响应随机落到不同 Pod |
| 跨边云通信 | `examples/cloudzone.yaml` + `edgezone.yaml` | `telnet`（跨命名空间） | 云边双向互通 |

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L5-L232)

理解"这一条 curl 命令到底验证了什么"有助于排查失败。测试容器内发生的完整过程是：应用先向节点级内置 DNS（EdgeDNS，默认监听 53 端口）解析 Service 域名得到 ClusterIP，随后发起的连接被 iptables 规则劫持给用户态代理引擎 EdgeProxy，由它完成负载均衡选路并经 EdgeTunnel 隧道送达目标 Pod。因此**一次成功的 curl 实际上同时验证了 DNS 解析、iptables 劫持、代理转发与隧道通信四层机制**，任何一环断裂都会导致用例失败 [pkg/proxy/server.go](pkg/proxy/server.go#L31-L44)。

```mermaid
sequenceDiagram
    participant U as 测试容器 alpine-test
    participant D as 节点级内置DNS EdgeDNS
    participant P as 用户态代理 EdgeProxy
    participant T as 隧道模块 EdgeTunnel
    participant S as 目标Pod
    U->>D: 解析 hostname-svc 域名
    D-->>U: 返回 Service ClusterIP
    U->>P: 连接 hostname-svc:12345
    P->>T: 负载均衡选路后经隧道转发
    T->>S: 流量到达目标Pod并回传响应
```

Sources: [pkg/apis/config/v1alpha1/default.go](pkg/apis/config/v1alpha1/default.go#L110-L131), [pkg/apis/config/defaults/default.go](pkg/apis/config/defaults/default.go#L26-L28)

## 准备工作

测试前需要完成两步。**步骤 1**：按照 [快速开始：部署 edgemesh-agent（Helm 与手动安装）](2-kuai-su-kai-shi-bu-shu-edgemesh-agent-helm-yu-shou-dong-an-zhuang) 完成 EdgeMesh 部署 [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L5-L9)。**步骤 2**：部署两个测试容器，它们将充当"客户端"角色：

```shell
$ kubectl apply -f examples/test-pod.yaml
pod/alpine-test created
pod/websocket-test created
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L11-L17)

`test-pod.yaml` 中有两个 Pod，作用不同：`alpine-test` 内置 curl、telnet、nc 等工具，承担绝大多数协议测试；`websocket-test` 自带 WebSocket 回显客户端程序，专门用于 WebSocket 用例。两个 Pod 都通过节点亲和性被调度到**云侧节点**（不含 edge/agent 角色标签的节点），这与后面被测应用（固定在边缘节点）形成"云访问边"的典型场景。

| 字段 | 值 | 作用 |
| --- | --- | --- |
| `image` | `poorunga/alpine-curl` / `poorunga/websocket_echo` | 预装测试工具的轻量镜像 |
| `args` | `sleep 12000` | 让容器长期存活以便 `kubectl exec` 进入 |
| `nodeAffinity`（edge/agent 标签） | `DoesNotExist` | 强制调度到云侧节点，充当访问方 |

Sources: [examples/test-pod.yaml](examples/test-pod.yaml#L1-L41)

## HTTP 流量验证

先用 `hostname.yaml` 部署一个返回自身主机名的 HTTP 服务（这是最经典的连通性探针应用）：

```shell
$ kubectl apply -f examples/hostname.yaml
deployment.apps/hostname-edge created
service/hostname-svc created
```

进入测试容器并发起访问，若返回 Pod 主机名即表示 HTTP 链路打通：

```shell
$ kubectl exec -it alpine-test -- sh
/ # curl hostname-svc:12345
hostname-edge-5c75d56dc4-rq57t
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L19-L36)

对这个 YAML 有两处值得初学者注意的设计。其一，Deployment 通过 `nodeAffinity` 中 `node-role.kubernetes.io/edge`/`node-role.kubernetes.io/agent` 标签的 `Exists` 匹配，把应用固定调度到**边缘节点**；其二，Service 暴露的端口是 12345，经 `targetPort: 9376` 映射到容器实际监听的 9376 端口——这解释了为什么 curl 用 12345 而应用内配置是 9376。

Sources: [examples/hostname.yaml](examples/hostname.yaml#L1-L45)

## HTTPS 流量验证

HTTPS 用例使用 nginx 并依赖自签证书体系，官方提供了一键脚本：

```shell
$ ./examples/nginx-https/tools.sh install
...
Getting Private key
Getting CA Private Key
secret/nginxsecret created
configmap/nginxconfigmap created
deployment.apps/nginx-https created
service/nginx-https created
create https example success!
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L38-L52)

部署完成后有两种验证方式。第一种在测试容器内通过 Service 名直接访问，`-k` 表示跳过 CA 校验，`--cert/--key` 提供客户端证书（双向 TLS）：`curl -k --cert client.crt --key client.key https://nginx-https`；第二种模拟真实域名访问 `https://my-nginx.com`，此时需用 `--cacert` 指定自签根证书完成校验。两种方式返回 nginx 欢迎页即为通过。

| curl 参数 | 含义 |
| --- | --- |
| `-k` | 跳过服务端证书校验（仅第一种方式使用） |
| `--cert` / `--key` | 客户端证书与私钥，用于双向认证 |
| `--cacert` | 指定自签根证书校验服务端（第二种方式使用） |

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L54-L73)

`tools.sh install` 幕后做了四件事，理解它们有助于失败时定位：生成自签根证书及服务器/客户端证书私钥；创建 nginx 的 Secret、ConfigMap、Deployment 和 Service；把证书复制进 `alpine-test`；向测试容器的 `/etc/hosts` 写入 IP 与域名 `my-nginx.com` 的映射。执行 `tools.sh cleanup` 可一键清理上述全部资源并还原测试容器 [examples/nginx-https/tools.sh](examples/nginx-https/tools.sh#L49-L101)。其中 nginx 应用通过挂载 Secret 证书与 ConfigMap 配置对外提供 443 端口的 HTTPS 服务 [examples/nginx-https/nginx.yaml](examples/nginx-https/nginx.yaml#L1-L53)。

## TCP 流量验证

TCP 用例使用一个回显服务，它会把所连接到的节点名、Pod 名、命名空间和 Pod IP 打印出来——这让 TCP 验证比"连接成功"多了一层信息量：

```shell
$ kubectl apply -f examples/tcp-echo-service.yaml
deployment.apps/tcp-echo-deployment created
service/tcp-echo-service created
```

```shell
$ kubectl exec -it alpine-test -- sh
/ # telnet tcp-echo-service 2701
Welcome, you are connected to node ke-edge1.
Running on Pod tcp-echo-deployment-66457b769-7zgqb.
In namespace default.
With IP address 172.17.0.2.
Service default.
```

看到 `Welcome...` 开头的多行回显即表示 TCP 长连接转发正常。回显内容之所以丰富，是因为 Deployment 通过 `fieldRef` 环境变量把 `spec.nodeName`、`metadata.name`、`status.podIP` 等运行时元数据注入了容器，这也是后续验证"流量实际落到了哪个节点"的常用技巧。

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L85-L106), [examples/tcp-echo-service.yaml](examples/tcp-echo-service.yaml#L1-L73)

## WebSocket 流量验证

WebSocket 用例验证**长连接**场景，这在边缘场景（如设备消息推送）中很常见：

```shell
$ kubectl apply -f examples/websocket.yaml
deployment.apps/ws-edge created
service/ws-svc created
```

```shell
$ kubectl exec -it websocket-test -- sh
/ # ./client --addr ws-svc:12348
connecting to ws://ws-svc.default:12348/echo
recv: 2021-12-02 03:42:20.191695384 +0000 UTC m=+1.004526202
recv: 2021-12-02 03:42:21.191724176 +0000 UTC m=+2.004554995
recv: 2021-12-02 03:42:22.191725321 +0000 UTC m=+3.004556159
```

客户端每秒收到一条回显时间戳即为通过——持续不断的 `recv` 输出证明这条 WebSocket 长连接经由代理链路保持稳定，而非一次性请求。注意本用例进入的是 `websocket-test` 容器（而非 alpine-test），Service 同样采用 12348 → `targetPort: 8080` 的端口映射。

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L108-L128), [examples/websocket.yaml](examples/websocket.yaml#L1-L45)

## UDP 流量验证

UDP 用例复用了同一个 `serve_hostname` 镜像，但通过启动参数切换协议：`--udp=true --http=false`，Service 的 `protocol` 字段也随之改为 `UDP`：

```shell
$ kubectl apply -f examples/hostname-udp.yaml
deployment.apps/hostname-edge created
service/hostname-udp-svc created
```

```shell
$ kubectl exec -it alpine-test -- sh
/ # nc -u hostname-udp-svc 12345
hostname-edge-5cd47b65d5-8zg27
```

`nc -u` 发送任意内容后收到主机名回显即为通过。UDP 是无连接协议，能否正确代理它比 TCP 更能检验代理引擎的协议覆盖度，因此官方将其列为独立用例。

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L130-L147), [examples/hostname-udp.yaml](examples/hostname-udp.yaml#L1-L49)

## 负载均衡验证

前面的用例都是单副本应用，本用例把副本数提升到 3，并通过 Istio 的 `DestinationRule` 对象声明负载均衡策略：

```shell
$ kubectl apply -f examples/hostname-lb-random.yaml
deployment.apps/hostname-lb-edge created
service/hostname-lb-svc created
destinationrule.networking.istio.io/hostname-lb-svc created
```

多次访问同一 Service 域名，若返回的主机名在多个 Pod 之间随机变化，说明 RANDOM 策略生效：

```shell
$ kubectl exec -it alpine-test -- sh
/ # curl hostname-lb-svc:12345
hostname-lb-edge-7898fff5f9-w82nw
/ # curl hostname-lb-svc:12345
hostname-lb-edge-7898fff5f9-xjp86
/ # curl hostname-lb-svc:12345
hostname-lb-edge-7898fff5f9-xjp86
/ # curl hostname-lb-svc:12345
hostname-lb-edge-7898fff5f9-iq39z
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L149-L177)

初学者最易踩的坑在命名约束上：**DestinationRule 的名字必须与对应 Service 的名字一致**，EdgeMesh 会按 Service 名在同命名空间下查找 DestinationRule，否则策略不生效 [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L160-L161)。`examples/` 目录为每种策略提供了现成文件，可替换验证：

| 示例文件 | DestinationRule 配置 | 预期现象 |
| --- | --- | --- |
| `hostname-lb-random.yaml` | `simple: RANDOM` | 每次访问随机命中任一 Pod |
| `hostname-lb-roundrobin.yaml` | `simple: ROUND_ROBIN` | 依次轮询访问 3 个副本 |
| `hostname-lb-consistenthash.yaml` | `consistentHash.httpHeaderName: User-Agent` | 相同请求头始终命中同一 Pod |

Sources: [examples/hostname-lb-random.yaml](examples/hostname-lb-random.yaml#L43-L55), [examples/hostname-lb-roundrobin.yaml](examples/hostname-lb-roundrobin.yaml#L43-L55), [examples/hostname-lb-consistenthash.yaml](examples/hostname-lb-consistenthash.yaml#L43-L56)

各策略的算法实现（随机、轮询、一致性哈希环）属于深入话题，详见 [负载均衡：基于 Istio DestinationRule 的策略体系（随机、轮询、一致性哈希）](8-fu-zai-jun-heng-ji-yu-istio-destinationrule-de-ce-lue-ti-xi-sui-ji-lun-xun-zhi-xing-ha-xi)。

## 跨边云通信验证

这是官方标记为 :star: 的重点用例：验证**跨命名空间、跨云边区域**的双向访问。它部署两个独立环境——`cloudzone` 命名空间（应用调度到云侧节点）与 `edgezone` 命名空间（应用调度到边缘节点），各含一个 tcp-echo 服务和一个 busybox 客户端。

```shell
$ kubectl apply -f examples/cloudzone.yaml
$ kubectl apply -f examples/edgezone.yaml
```

```mermaid
flowchart TB
    subgraph cloudzone["云侧命名空间 cloudzone"]
        BB1[busybox-sleep-cloud]
        APP1[tcp-echo-cloud 与 tcp-echo-cloud-svc]
    end
    subgraph edgezone["边侧命名空间 edgezone"]
        BB2[busybox-sleep-edge]
        APP2[tcp-echo-edge 与 tcp-echo-edge-svc]
    end
    BB1 -->|telnet tcp-echo-edge-svc.edgezone| APP2
    BB2 -->|telnet tcp-echo-cloud-svc.cloudzone| APP1
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L179-L199), [examples/cloudzone.yaml](examples/cloudzone.yaml#L1-L112), [examples/edgezone.yaml](examples/edgezone.yaml#L1-L112)

**云访问边**：进入云侧的 busybox 容器，用跨命名空间域名格式 `<service>.<namespace>` 访问边缘服务（`telnet tcp-echo-edge-svc.edgezone 2701`），收到 `Welcome, you are connected to node ke-edge1.` 即通过。**边访问边方向相反**：在边缘节点上通过 docker 进入 `busybox-sleep-edge` 容器，`telnet tcp-echo-cloud-svc.cloudzone 2701` 访问云上服务。双向都能收到 tcp-echo 回显，说明 EdgeMesh 的隧道打通了云边两个网络区域，且 DNS 能解析跨命名空间服务名。

```shell
# 云访问边
$ telnet tcp-echo-edge-svc.edgezone 2701
Welcome, you are connected to node ke-edge1.
...

# 边访问云（在边缘节点上执行）
$ telnet tcp-echo-cloud-svc.cloudzone 2701
Welcome, you are connected to node k8s-master.
...
```

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L201-L232)

## 自动化回归：e2e 流量测试（进阶）

手动用例之外，仓库还提供了一套 Ginkgo 编写的自动化流量测试，覆盖三个自动化断言：**服务发现**（busybox 执行 `dig` 验证解析结果等于 Service ClusterIP）、**HTTP 流量治理**（curl 断言返回状态码为 200）、**TCP 流量治理**（curl 断言回显内容等于 `edgemesh`），每个用例内置 3 次重试、间隔 5 秒的等待机制 [tests/e2e/traffic/traffic_test.go](tests/e2e/traffic/traffic_test.go#L52-L165)。测试应用由 `testsuite.go` 统一构造（hostname 应用镜像 `serve_hostname`、TCP 应用镜像 `tcp-reply-edgemesh`），并通过 `lan: edge-lan-01` 标签做节点选择 [tests/e2e/traffic/testsuite.go](tests/e2e/traffic/testsuite.go#L16-L51)。入口脚本 `fast_test.sh` 会自动探测 kind 控制平面 IP 并以 ginkgo 驱动执行，日志落盘 `/tmp/testcase.log` [tests/e2e/scripts/fast_test.sh](tests/e2e/scripts/fast_test.sh#L16-L49)。e2e 框架的完整用法属于开发者章节，详见 [端到端测试：e2e 流量测试框架与负载均衡压测](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce)。

## 常见问题排查

初学者遇到用例失败时，按下表逐项排查。多数问题的根源是环境未就绪或资源未清理，而非 EdgeMesh 本身。

| 现象 | 可能原因 | 排查建议 |
| --- | --- | --- |
| `curl` 域名解析失败 | EdgeDNS 未启动或边缘节点 clusterDNS 未指向 169.254.96.16 | 检查 agent Pod 日志；核对 edged 配置中的 clusterDNS |
| 解析成功但连接超时 | 隧道未建立或目标应用未就绪 | 检查 EdgeTunnel 日志；用 `kubectl get pod -o wide` 确认应用 Running 且已过就绪等待 |
| 负载均衡策略不生效 | DestinationRule 与 Service 名字不一致 | 确认二者 `metadata.name` 完全相同且在同一命名空间 |
| HTTPS 用例证书报错 | 未执行 `tools.sh install` 或证书未复制进测试容器 | 重新执行 install；确认 alpine-test 内存在 rootCA.crt、client.crt、client.key |
| 跨边云 telnet 不通 | 边缘节点离线或 PSK 配置不一致 | 检查云端/边缘 agent 连接状态与 PSK 配置 |
| 测试容器里找不到工具 | 用错了容器 | HTTP/TCP/UDP 进 `alpine-test`，WebSocket 进 `websocket-test` |

Sources: [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L160-L161), [examples/test-pod.yaml](examples/test-pod.yaml#L6-L11)

## 验收清单与下一步

全部通过后，你应确认以下清单：`curl hostname-svc:12345` 返回主机名（HTTP）；两种方式访问 nginx 欢迎页（HTTPS）；telnet 收到多行 Pod 信息（TCP）；每秒收到时间戳（WebSocket）；`nc -u` 收到主机名（UDP）；多次 curl 命中不同 Pod（负载均衡）；云边双向 telnet 收到 `Welcome...`（跨边云）。至此，EdgeMesh 的"服务发现 + 流量转发"核心能力已全部实测通过 [docs/zh/guide/test-case.md](docs/zh/guide/test-case.md#L1-L232)。

建议按以下路径继续阅读：理解这条链路背后的整体设计，前往 [总体架构：Agent 单点部署与极轻量化的设计哲学](5-zong-ti-jia-gou-agent-dan-dian-bu-shu-yu-ji-qing-liang-hua-de-she-ji-zhe-xue)；想深挖刚才验证过的转发机制，阅读 [流量代理：iptables 劫持与用户态转发引擎（EdgeProxy）](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy) 与 [服务发现：基于 CoreDNS 的节点级内置 DNS 服务器](7-fu-wu-fa-xian-ji-yu-coredns-de-jie-dian-ji-nei-zhi-dns-fu-wu-qi)；若需南北向流量接入与网关类用例，参考 [边缘网关：南北向流量接入与 TLS 终结（HTTP/TCP 协议处理）](10-bian-yuan-wang-guan-nan-bei-xiang-liu-liang-jie-ru-yu-tls-zhong-jie-http-tcp-xie-yi-chu-li)；跨子网通信的隧道细节见 [P2P 隧道：基于 LibP2P 的跨子网通信（打洞、中继与 mDNS/DHT 发现）](9-p2p-sui-dao-ji-yu-libp2p-de-kua-zi-wang-tong-xin-da-dong-zhong-ji-yu-mdns-dht-fa-xian)。