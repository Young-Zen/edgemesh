本页面向需要在本地编译、调试并产出多平台镜像的 EdgeMesh 开发者，完整梳理仓库根目录 [Makefile](Makefile) 的命令体系：从 `make all` 本地构建、`GOLDFLAGS`/`GOGCFLAGS` 调试参数、版本信息注入链路，到基于 Docker Buildx 的 `make docker-cross-build` 交叉编译流水线，以及 `lint`/`verify`/`clean` 质量工具链。所有结论均来自对构建脚本源码的直接核对，不包含推测性描述。

## 构建系统三层架构：Makefile、make-rules 与 hack/lib

EdgeMesh 的构建系统采用清晰的三层职责划分：根目录 Makefile 只做**命令入口与变量定义**（如 `BINARIES`、`PLATFORMS`、`IMAGE_TAG`、`GO_LDFLAGS`），真正的编排逻辑下沉到 `hack/make-rules/` 下的规则脚本，而可复用的能力函数（目标解析、版本注入、Buildx 流水线、lint 检测）集中在 `hack/lib/` 能力库中，由 [init.sh](hack/lib/init.sh#L24-L37) 统一加载并导出输出路径常量（`_output/local/bin`、`_output/local/image`）与 Go 包路径常量（`github.com/kubeedge/edgemesh` 与 `github.com/kubeedge/kubeedge`）。这一分层源自 KubeEdge 上游的构建模板，各脚本头部均注明了复制来源，例如 [build.sh](hack/make-rules/build.sh#L19-L28) 与 [cross-build.sh](hack/make-rules/cross-build.sh#L18-L25)。

Sources: [Makefile](Makefile#L15-L31), [hack/lib/init.sh](hack/lib/init.sh#L24-L37), [hack/make-rules/build.sh](hack/make-rules/build.sh#L19-L28)

```mermaid
flowchart TD
    subgraph MK["Makefile —— 命令入口层"]
        A["make all (WHAT=...)"]
        B["make docker-cross-build"]
        C["make images / push"]
        D["make lint / verify / clean"]
    end
    subgraph RS["hack/make-rules —— 规则编排层"]
        S1["build.sh"]
        S2["cross-build.sh / push.sh"]
        S3["version.sh"]
        S4["lint.sh / clean.sh"]
    end
    subgraph LIB["hack/lib —— 能力库层，由 init.sh 统一加载"]
        L1["golang.sh<br/>目标解析 · 版本注入 · go build"]
        L2["buildx.sh<br/>多平台镜像流水线"]
        L3["lint.sh / install.sh<br/>golangci-lint 检测与安装"]
    end
    subgraph TL["外部工具链"]
        T1["go build"]
        T2["docker buildx + QEMU binfmt"]
        T3["golangci-lint"]
    end
    A --> V["verify-golang.sh"]
    A --> S1
    S1 --> L1 --> T1
    S3 -.->|"GO_LDFLAGS"| C
    B --> S2 --> L2 --> T2
    C --> S2
    D --> S4 --> L3 --> T3
```

当前 Makefile 中 `BINARIES` 的权威清单是 `edgemesh-agent` 与 `edgemesh-gateway` 两个二进制，对应的组件清单 `COMPONENTS` 为 `agent` 与 `gateway`。值得注意 [docs/contribute/developer-guide.md](docs/contribute/developer-guide.md#L3-L57) 中提到的 `edgemesh-server` 与 `make release ARCH=arm64` 属于历史遗留写法，在当前 Makefile 中已不存在对应目标，请以本页命令清单为准。

Sources: [Makefile](Makefile#L23-L31), [docs/contribute/developer-guide.md](docs/contribute/developer-guide.md#L3-L57)

## 环境前置条件与版本校验

所有构建脚本均为 bash 脚本（`#!/usr/bin/env bash`），并统一启用 `errexit`/`nounset`/`pipefail` 严格模式，因此 Linux/macOS 原生环境可直接使用，Windows 平台需在 WSL 或 Git Bash 中执行。Go 版本方面存在两道门槛：`make all` 会先执行依赖目标 `verify-golang`，其底层 [verify-golang.sh](hack/verify-golang.sh#L28-L45) 校验 Go 主版本 ≥ 1 且次版本 ≥ 12；而 [go.mod](go.mod#L1-L4) 实际声明 `go 1.19`，Docker 构建镜像也基于 `golang:1.19` 基础镜像，实践中应以 1.19+ 为准。

Sources: [hack/verify-golang.sh](hack/verify-golang.sh#L28-L45), [go.mod](go.mod#L1-L4), [build/agent/Dockerfile](build/agent/Dockerfile#L1-L9)

| 前置条件 | 用途 | 约束来源 |
| --- | --- | --- |
| Go ≥ 1.19（脚本硬门槛为 ≥ 1.12） | 本地编译 | [verify-golang.sh](hack/verify-golang.sh#L37-L45)、[go.mod](go.mod#L3) |
| GOPATH 环境变量已设置 | `build_binaries` 入口检查，未设置直接退出 | [golang.sh](hack/lib/golang.sh#L136-L152) |
| Docker ≥ 19.03 且 buildx 可用（实验特性开启） | 镜像构建与交叉编译 | [buildx.sh](hack/lib/buildx.sh#L23-L28) |
| bash + GNU sed（macOS 需 `gsed`） | 所有 make-rules 脚本与 lint | [lint.sh](hack/lib/lint.sh#L27-L48) |
| golangci-lint v1.51.1 | `make lint`，缺失或版本不符时自动通过 curl 安装 | [install.sh](hack/lib/install.sh#L51-L79) |

Sources: [hack/lib/golang.sh](hack/lib/golang.sh#L136-L152), [hack/lib/buildx.sh](hack/lib/buildx.sh#L23-L28), [hack/lib/lint.sh](hack/lib/lint.sh#L27-L48), [hack/lib/install.sh](hack/lib/install.sh#L51-L79)

## 本地构建：make all 与 WHAT 参数

`make all` 是最核心的本地构建入口，它以 `verify-golang` 为依赖目标先完成版本校验，再以 `EDGEMESH_OUTPUT_SUBPATH=$(OUT_DIR)` 环境变量调用 [build.sh](hack/make-rules/build.sh#L25-L28)。Makefile 顶部的 `.EXPORT_ALL_VARIABLES` 指令（[Makefile](Makefile#L32-L34)）会把命令行传入的所有变量（如 `WHAT`、`GOLDFLAGS`、`GOGCFLAGS`、`OUT_DIR`）导出到子进程环境，这是上层参数能够穿透到 golang.sh 内部函数的关键机制。`WHAT` 未指定时构建全部二进制，指定时则通过 [golang.sh](hack/lib/golang.sh#L154-L170) 中的映射表 `ALL_BINARIES_AND_TARGETS`（`edgemesh-agent:cmd/edgemesh-agent`、`edgemesh-gateway:cmd/edgemesh-gateway`）反查 Go 包路径。

Sources: [Makefile](Makefile#L32-L62), [hack/lib/golang.sh](hack/lib/golang.sh#L154-L170), [hack/lib/golang.sh](hack/lib/golang.sh#L191-L206)

```mermaid
flowchart TD
    M["make all (WHAT=edgemesh-agent)"] --> V["verify-golang.sh<br/>校验 Go 版本门槛"]
    V --> B["hack/make-rules/build.sh<br/>WHAT 参数透传"]
    B --> I["init.sh<br/>固定输出目录 _output/local/bin<br/>加载 golang.sh / buildx.sh 等能力库"]
    I --> CHK["edgemesh::check::env<br/>校验 GOPATH 已设置"]
    CHK --> Q{"是否指定 WHAT"}
    Q -->|"是"| R1["查映射表 binary→target<br/>edgemesh-agent 映射 cmd/edgemesh-agent"]
    Q -->|"否"| R2["取全部目标：agent + gateway"]
    R1 --> LDF["edgemesh::version::ldflags<br/>注入 git commit / 版本号 / 构建时间"]
    R2 --> LDF
    LDF --> GB["go build -o _output/local/bin/组件名<br/>-gcflags 与 -ldflags 拼接"]
    GB --> OUT["产出二进制至 _output/local/bin"]
```

构建参数均可通过命令行覆盖，完整的常用命令与参数如下表所示（示例引自 Makefile 内置帮助文本，可通过 `make all HELP=y` 查看）：

| 命令 / 参数 | 作用 | 默认值 |
| --- | --- | --- |
| `make all` | 构建 agent + gateway 全部二进制 | 输出到 `_output/local/bin` |
| `make all WHAT=edgemesh-agent` | 只构建指定二进制 | 未指定则全部构建 |
| `make all OUT_DIR=_output/debug` | 自定义输出子目录 | `_output/local` |
| `GOLDFLAGS` | 链接器参数，默认 `-s -w -buildid=`（剥离符号表） | 未设置时自动补默认值 |
| `GOGCFLAGS` | 编译器参数，调试时设为 `-N -l` | 空（保留优化） |
| `make <target> HELP=y` | 打印目标帮助文本，不执行实际动作 | — |

Sources: [Makefile](Makefile#L35-L62), [hack/lib/golang.sh](hack/lib/golang.sh#L208-L225)

## 调试构建：为 Delve 保留符号与关闭优化

发布构建的默认 ldflags 为 `-s -w -buildid=`，会剥离符号表与 DWARF 信息以缩小二进制体积；这会让 delve 等调试器无法设置断点、无法观察变量。golang.sh 的实现（[golang.sh](hack/lib/golang.sh#L208-L225)）使用 `${GOLDFLAGS=-s -w -buildid=}` 形式：仅当 `GOLDFLAGS` **完全未设置**时才注入默认剥离参数，因此传入空字符串 `GOLDFLAGS=""` 即可保留符号表，同时版本注入信息（`-X` 参数）仍然保留。配合 `GOGCFLAGS="-N -l"` 关闭编译器优化与内联后，即可获得可直接调试的二进制。

| 维度 | 发布构建（默认） | 调试构建 |
| --- | --- | --- |
| 命令 | `make all WHAT=edgemesh-agent` | `make all WHAT=edgemesh-agent GOLDFLAGS="" GOGCFLAGS="-N -l"` |
| 链接参数 | `-s -w -buildid=` + 版本注入 | 仅版本注入，符号表完整保留 |
| 优化与内联 | 开启 | `-N -l` 全部关闭 |
| 二进制体积 | 更小 | 显著增大 |
| Delve 断点/变量观察 | 不可靠 | 可正常工作 |

Sources: [Makefile](Makefile#L44-L53), [hack/lib/golang.sh](hack/lib/golang.sh#L208-L225)

## 版本信息注入：从 git 元数据到 ldflags 的完整链路

版本注入存在两条等价路径：本地构建时 golang.sh 直接调用 `edgemesh::version::ldflags`（[golang.sh](hack/lib/golang.sh#L213-L214)）；镜像构建时 Makefile 在解析阶段执行 `hack/make-rules/version.sh` 生成 `GO_LDFLAGS` 变量，再通过 `--build-arg` 传入 Dockerfile（[Makefile](Makefile#L19) 与 [Makefile](Makefile#L169-L172)）。注入逻辑的核心在 [get_version_info](hack/lib/golang.sh#L31-L91)：用 `git rev-parse` 取 commit，用 `git status --porcelain` 判定 dirty 状态，用 `git describe --tags --abbrev=14` 取版本描述并通过 sed 转换为 semver 兼容格式（形如 `v1.1.0-alpha.0.6+84c76d1142ea4d`），dirty 工作树会追加 `-dirty` 后缀。

最终输出的 ldflags 采用 `-X <包路径>.<变量>=<值>` 形式，注入目标是 **KubeEdge 上游的版本包**（`KUBEEDGE_GO_PACKAGE=github.com/kubeedge/kubeedge`），由 vendor 目录中的 [version.go](vendor/github.com/kubeedge/kubeedge/pkg/version/version.go#L26-L42) 的 `Get()` 函数消费，未注入时回退到 `base.go` 默认值。各字段含义如下表：

| ldflags 变量 | 取值来源 | 语义 |
| --- | --- | --- |
| `buildDate` | 构建时刻 UTC 时间（支持 `SOURCE_DATE_EPOCH` 复现构建） | 构建时间戳 |
| `gitCommit` | `git rev-parse HEAD^{commit}` | 提交哈希 |
| `gitTreeState` | `git status --porcelain` 判定 | clean / dirty |
| `gitVersion` | `git describe` 转 semver，dirty 追加后缀 | 完整版本串 |
| `gitMajor` / `gitMinor` | 正则从 `gitVersion` 提取，非精确 tag 时 minor 追加 `+` | 主/次版本号 |

Sources: [hack/lib/golang.sh](hack/lib/golang.sh#L31-L124), [hack/make-rules/version.sh](hack/make-rules/version.sh#L25-L29), [hack/lib/init.sh](hack/lib/init.sh#L31-L32), [vendor/github.com/kubeedge/kubeedge/pkg/version/version.go](vendor/github.com/kubeedge/kubeedge/pkg/version/version.go#L26-L42)

## 容器镜像构建：make images 与两阶段 Dockerfile

`make images` 聚合 `agentimage` 与 `gatewayimage` 两个目标，利用 Make 的模式替换语法 `${@:image=}` 将目标名 `agentimage` 还原为组件名 `agent`，从而统一执行：`docker build --build-arg GO_LDFLAGS=<版本串> -t kubeedge/edgemesh-<组件>:<IMAGE_TAG> -f build/<组件>/Dockerfile .`。其中 `IMAGE_TAG` 默认取 `git describe --tags`，`IMAGE_REPO` 默认为 `kubeedge`（[Makefile](Makefile#L15-L19) 与 [Makefile](Makefile#L169-L172)）。

两个 Dockerfile 采用同构的两阶段结构：builder 阶段基于 `golang:1.19`，声明 `ARG GO_LDFLAGS` 与 BuildKit 自动注入的 `ARG TARGETARCH`，在容器内执行 `CGO_ENABLED=0 GOOS=linux GOARCH=$TARGETARCH make WHAT=...` —— 即**容器内的 Go 交叉编译**，`CGO_ENABLED=0` 保证纯静态编译不依赖目标平台 C 库；运行阶段基于 `alpine:3.11`，仅拷贝 `_output/local/bin` 下的产物。edgemesh-agent 镜像额外安装 iptables 并通过 `update-alternatives` 将 `iptables-wrapper` 以优先级 100 注册为 iptables 入口（高于 legacy/nft 的 50），实现运行时 iptables 模式自动探测，该机制的原理详见 [流量代理：iptables 劫持与用户态转发引擎](6-liu-liang-dai-li-iptables-jie-chi-yu-yong-hu-tai-zhuan-fa-yin-qing-edgeproxy)。

Sources: [Makefile](Makefile#L15-L19), [Makefile](Makefile#L169-L172), [build/agent/Dockerfile](build/agent/Dockerfile#L1-L27), [build/gateway/Dockerfile](build/gateway/Dockerfile#L1-L16)

## 交叉编译：make docker-cross-build 与 Buildx 多平台流水线

`make docker-cross-build` 是产出多架构镜像的核心入口，底层走 [cross-build.sh](hack/make-rules/cross-build.sh#L23-L25) → [buildx.sh](hack/lib/buildx.sh#L65-L91) 的 `edgemesh::buildx::build-multi-platform-images` 流水线。其架构设计有两个关键决策：其一，`prepare_env` 运行 `tonistiigi/binfmt --install all` 注册全架构 QEMU 用户态模拟，并创建名为 `edgemesh-buildx` 的 docker-container 驱动 builder（[buildx.sh](hack/lib/buildx.sh#L23-L39)）；其二，通过 `sed "/AS builder/s/FROM/FROM --platform=\$BUILDPLATFORM/g"` 动态改写 Dockerfile，把 builder 阶段固定在**宿主平台**运行（[buildx.sh](hack/lib/buildx.sh#L41-L44)）。两者配合形成"编译用原生 CPU + Go 交叉编译产出目标架构二进制 + QEMU 仅用于运行目标架构的 RUN 步骤（如 agent 镜像的 apk 安装）"的高效模式，避免整个构建过程被 QEMU 模拟拖慢。

```mermaid
flowchart TD
    M["make docker-cross-build"] --> X["cross-build.sh"]
    X --> P["prepare_env：检查 docker buildx 可用<br/>否则报错要求 Docker 19.03+ 实验特性"]
    P --> Q["tonistiigi/binfmt --install all<br/>注册全架构 QEMU 运行时"]
    Q --> N["创建或复用 builder：edgemesh-buildx<br/>docker-container 驱动"]
    N --> S["sed 改写 Dockerfile<br/>builder 阶段追加 platform=BUILDPLATFORM"]
    S --> LOOP{"遍历 COMPONENTS × PLATFORMS"}
    LOOP --> BD["docker buildx build --platform 目标架构<br/>容器内执行 CGO_ENABLED=0 GOARCH=TARGETARCH<br/>make WHAT=edgemesh-agent"]
    BD --> OUT["-o type=docker 导入本地 _output/local/image<br/>tag：kubeedge/edgemesh-agent:TAG-linux-arm64"]
```

`PLATFORMS` 默认值定义在 Makefile 顶部（[Makefile](Makefile#L26-L31)），每个平台条目经 BuildKit 转换为 `GOOS`/`GOARCH` 环境变量，同时 bash 的 `${arch////-}` 替换把平台路径中的 `/` 换成 `-` 用于镜像 tag 后缀。全部产出镜像落在 `EDGEMESH_OUTPUT_IMAGEPATH`（即 `_output/local/image`）目录。

| PLATFORMS 条目 | 容器内等价环境 | 产出镜像 tag 示例 |
| --- | --- | --- |
| `linux/amd64` | `GOOS=linux GOARCH=amd64` | `kubeedge/edgemesh-agent:v1.14.0-linux-amd64` |
| `linux/arm64` | `GOOS=linux GOARCH=arm64` | `kubeedge/edgemesh-agent:v1.14.0-linux-arm64` |
| `linux/arm/v7` | `GOOS=linux GOARCH=arm GOARM=7` | `kubeedge/edgemesh-agent:v1.14.0-linux-arm-v7` |

Sources: [Makefile](Makefile#L26-L31), [hack/make-rules/cross-build.sh](hack/make-rules/cross-build.sh#L23-L25), [hack/lib/buildx.sh](hack/lib/buildx.sh#L23-L44), [hack/lib/buildx.sh](hack/lib/buildx.sh#L65-L91), [build/agent/Dockerfile](build/agent/Dockerfile#L3-L9)

## 镜像推送：单平台 push 与多平台 manifest

推送同样分为两条路径。`make push` 先触发 `images` 构建本平台镜像，再循环 `COMPONENTS` 执行 `docker push ${IMAGE_REPO}/edgemesh-<组件>:${IMAGE_TAG}`，使用的是 Makefile 的 `push` 目标（[Makefile](Makefile#L175-L180)）。多平台推送则走 `make push-multi-platform-images`（别名 `push-all`）→ [push.sh](hack/make-rules/push.sh#L21-L24) → `edgemesh::buildx::push-multi-platform-images`：与本地交叉编译共享同一套 prepare_env 与 Dockerfile 改写逻辑，但改用 `docker buildx build --push --platform ${PLATFORMS}` 一次性产出并推送**多架构 manifest list** 到镜像仓库，不在本地落盘（[buildx.sh](hack/lib/buildx.sh#L46-L63)）。

| 目标 | 执行路径 | 产出形态 |
| --- | --- | --- |
| `make push` | images → `docker push` 循环 | 每组件 1 个本平台镜像 |
| `make push-multi-platform-images` / `push-all` | push.sh → buildx `--push` | 每组件 1 个多架构 manifest |
| `make docker-cross-build` | cross-build.sh → buildx `-o type=docker` | 本地 `_output/local/image` 下逐架构镜像 |

Sources: [Makefile](Makefile#L175-L184), [hack/make-rules/push.sh](hack/make-rules/push.sh#L21-L24), [hack/lib/buildx.sh](hack/lib/buildx.sh#L46-L63)

## 代码质量与清理：verify、lint、clean

`make verify` 聚合三项校验：`verify-golang`（Go 版本）、`verify-vendor`（vendor 目录与 go.mod 一致性）、`verify-vendor-licenses`（第三方许可证合规），三者分别对应 [hack/](hack) 下的独立脚本（[Makefile](Makefile#L73-L95)）。`make lint` 的底层实现（[lint.sh](hack/lib/lint.sh#L51-L77)）分两步：先用 `git diff --cached --diff-filter=ACRMTU master` 找出相对 master 的暂存变更文件并自动清理行尾空白（macOS 强制要求 GNU 版 `gsed`）；再以 `GOOS="linux" golangci-lint run -v --timeout=12m` 执行静态检查，启用的 linter 集合由 [.golangci.yml](.golangci.yml#L40-L58) 定义（gci、errcheck、gofmt、govet、misspell 等，跳过 vendor/fake/externalversions 目录）。`make clean` 则执行 `go clean -testcache`、`go clean -cache` 并清空 `_output/local/bin`（[clean.sh](hack/make-rules/clean.sh#L28-L39)）。

| 命令 | 作用 | 底层脚本 |
| --- | --- | --- |
| `make verify` | Go 版本 + vendor 一致性 + 许可证三合一校验 | [verify-golang.sh](hack/verify-golang.sh) 等 |
| `make lint` | 自动清理行尾空白 + golangci-lint 静态检查 | [make-rules/lint.sh](hack/make-rules/lint.sh#L23-L31) |
| `make clean` | 清理 Go 编译缓存与 `_output/local/bin` 产物 | [make-rules/clean.sh](hack/make-rules/clean.sh#L28-L39) |
| `make e2e` | 启动 KubeEdge 集群执行 e2e 流量测试 | [tests/e2e/scripts/execute.sh](tests/e2e/scripts)，详见 [端到端测试](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce) |
| `make lb` | 运行负载均衡压测 | [tests/loadbalance/execute.sh](tests/loadbalance/execute.sh)，详见 [端到端测试](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce) |

Sources: [Makefile](Makefile#L73-L166), [hack/lib/lint.sh](hack/lib/lint.sh#L51-L77), [hack/make-rules/clean.sh](hack/make-rules/clean.sh#L28-L39), [.golangci.yml](.golangci.yml#L40-L58)

## 常见问题排查

构建失败时，绝大多数错误都能在上述脚本中找到明确的检测点与提示文案。下表汇总高频问题及其脚本级根因：

| 现象 | 根因与出处 | 处理方式 |
| --- | --- | --- |
| `GOPATH environment value not set` | [golang.sh](hack/lib/golang.sh#L136-L152) 的 `edgemesh::check::env` 硬性检查 | `export GOPATH=$(go env GOPATH)` 后重试 |
| `go minor version must >= 12` | [verify-golang.sh](hack/verify-golang.sh#L42-L45) 版本门槛 | 升级 Go 至 1.19+（与 go.mod 对齐） |
| `docker buildx not available. Docker 19.03 or higher is required` | [buildx.sh](hack/lib/buildx.sh#L25-L28) 前置检查 | 升级 Docker 并开启实验特性 |
| 交叉编译时 `exec format error` | binfmt/QEMU 未注册成功（[buildx.sh](hack/lib/buildx.sh#L30-L31)） | 手动执行 `docker run --privileged --rm tonistiigi/binfmt --install all` |
| macOS lint 报 `Please install gnu-sed` | [lint.sh](hack/lib/lint.sh#L29-L31) 强制 GNU sed | `brew install gnu-sed` |
| golangci-lint 版本不符 | [install.sh](hack/lib/install.sh#L55-L72) 仅认 v1.51.1，不符即自动重装 | 等待自动安装或手动对齐版本 |
| lint 报 white noise 问题 | [lint.sh](hack/lib/lint.sh#L56-L72) 检测到行尾空白未被清理 | 按 `make lint` 修复后 `git status` 复查 |

Sources: [hack/lib/golang.sh](hack/lib/golang.sh#L136-L152), [hack/verify-golang.sh](hack/verify-golang.sh#L37-L45), [hack/lib/buildx.sh](hack/lib/buildx.sh#L23-L39), [hack/lib/lint.sh](hack/lib/lint.sh#L27-L77), [hack/lib/install.sh](hack/lib/install.sh#L51-L79)

掌握上述命令体系后，建议按以下路径继续深入：用 `make e2e` 与 `make lb` 验证构建产物，请阅读 [端到端测试：e2e 流量测试框架与负载均衡压测](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce)；准备向社区提交构建系统改动或了解代码规范，请阅读 [贡献指南：代码规范与提交流程](21-gong-xian-zhi-nan-dai-ma-gui-fan-yu-ti-jiao-liu-cheng)；若需理解构建产物中配置体系的组织方式，可回溯 [配置 API 定义：v1alpha1 类型体系与模块化配置设计](17-pei-zhi-api-ding-yi-v1alpha1-lei-xing-ti-xi-yu-mo-kuai-hua-pei-zhi-she-ji)。