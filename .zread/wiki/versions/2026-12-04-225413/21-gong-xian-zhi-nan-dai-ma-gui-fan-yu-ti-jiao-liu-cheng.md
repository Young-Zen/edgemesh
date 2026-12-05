本页面向首次参与 EdgeMesh 开发的贡献者，完整梳理从提交 Issue 到 PR 合入的全流程规范：包括社区行为准则、三类 Issue 模板的选用、Commit Message 格式约定、基于 golangci-lint 的代码静态检查、PR 提交前的三项本地验证（`make verify` / `make lint` / `make e2e`），以及 GitHub Actions CI 流水线与维护者审核机制。掌握这些规范能让你的第一次贡献顺利通过审核，避免在格式问题上反复返工。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L1-L7), [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L1-L71)

## 贡献前的准备：行为准则与官方入口

EdgeMesh 的贡献入口是仓库根目录的 `CONTRIBUTING.md`，它只有短短七行，但明确了两件大事：其一，EdgeMesh 遵循 CNCF 社区行为准则，要求贡献者在报告 Issue、提交功能建议、提交 PR 或补丁等一切社区活动中相互尊重；其二，它将详细流程指向 `docs/contribute/contributing-guide.md`——后者才是真正的工作手册，本页内容正是对该手册的系统化解读。行为准则本身则在 `CODE_OF_CONDUCT.md` 中进一步引用了 KubeEdge 社区的正式版本。

对初学者而言，建议在动手写代码前先完成三步准备：Fork [kubeedge/edgemesh](https://github.com/kubeedge/edgemesh) 仓库到个人账户、阅读部署文档完成环境搭建、再阅读开发者指南了解构建命令。这三步与官方贡献指南"Getting Started"一节完全对应。

Sources: [CONTRIBUTING.md](CONTRIBUTING.md#L1-L7), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md#L1-L3), [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L4-L7)

## 提交 Issue：三类模板的正确用法

在动手改代码之前，规范的第一站往往是通过 Issue 与社区建立沟通。官方指南明确指出，凡是关于 EdgeMesh 的疑问都可以通过 GitHub 的 NEW ISSUE 入口提交，主题涵盖项目咨询、Bug 报告、功能请求与设计提案、性能问题等。仓库通过 `.github/ISSUE_TEMPLATE/` 目录预置了三类模板，让不同性质的反馈走不同的结构化通道：

| 模板 | 适用场景 | 自动标签 | 必填核心字段 |
| --- | --- | --- | --- |
| Bug Report | 使用 EdgeMesh 时遇到的缺陷 | `kind/bug` | 发生了什么、期望行为、最小复现步骤、环境信息 |
| Enhancement Request | 功能增强建议 | `kind/feature` | 希望添加/修改什么、为什么需要 |
| Failing Test | CI 测试失败反馈 | `kind/failing-test` | 失败的 job、失败的测试、何时开始失败、失败原因 |

Sources: [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L9-L11), [.github/ISSUE_TEMPLATE/bug-report.md](.github/ISSUE_TEMPLATE/bug-report.md#L1-L40), [.github/ISSUE_TEMPLATE/enhancement.md](.github/ISSUE_TEMPLATE/enhancement.md#L1-L12), [.github/ISSUE_TEMPLATE/failing-test.md](.github/ISSUE_TEMPLATE/failing-test.md#L1-L19)

其中 Bug Report 模板对环境信息的要求最细致：除了 EdgeMesh、Kubernetes、KubeEdge 三个组件的版本号外，还要求分别展开"云节点环境"与"边节点环境"两组折叠区块，填写硬件配置（`lscpu`）、操作系统（`cat /etc/os-release`）、内核版本（`uname -a`）和 Go 版本。这是边缘场景的必然要求——EdgeMesh 的行为高度依赖云边两侧的网络拓扑，缺一侧的环境信息常常无法定位问题。另需注意，纯粹的"使用咨询"类问题不走 Issue 模板：`config.yml` 将此类问题引导至 KubeEdge 官方 Discussions 区，保持 Issue 列表聚焦于可行动的缺陷与需求。

Sources: [.github/ISSUE_TEMPLATE/bug-report.md](.github/ISSUE_TEMPLATE/bug-report.md#L17-L39), [.github/ISSUE_TEMPLATE/config.yml](.github/ISSUE_TEMPLATE/config.yml#L1-L5)

## 贡献者工作流总览：从 Fork 到合入

官方贡献指南定义了一条六步标准工作流：从 main 分支拉出开发分支、以逻辑单元提交变更、保证 Commit Message 格式正确、PR 前通过本地验证与测试、推送并发起 PR、最终获得维护者批准并通过 CI。下图将这条主线与各环节的质量关卡整合在一起，初学者可对照它规划自己的首次贡献：

```mermaid
flowchart TD
    A[Fork 官方仓库] --> B[从 main 创建开发分支]
    B --> C[以逻辑单元提交代码<br/>遵守 Commit Message 规范]
    C --> D{本地三项验证}
    D -->|make verify| D1[Go 版本 / vendor / 许可证校验]
    D -->|make lint| D2[白噪音清理 + golangci-lint]
    D -->|make e2e| D3[端到端流量测试]
    D1 --> E[Push 分支并发起 Pull Request]
    D2 --> E
    D3 --> E
    E --> F[机器人自动打结构化标签]
    F --> G{维护者审核 + CI 流水线}
    G -->|发现问题| C
    G -->|全部通过| H[PR 合入 main]
```

需要注意两点流程约定：提交应当按"逻辑单元"组织——文档变更、单元测试、e2e 测试与代码实现应作为整体一并提交，而不是拆成零散的碎片提交；同时 PR 的合入门槛是双重的，既需要 `OWNERS` 文件中列出的维护者批准，也需要 GitHub Actions 上的持续集成全部通过。

Sources: [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L13-L21), [OWNERS](OWNERS#L1-L11)

## Commit Message 规范：讲清"改了什么"与"为什么改"

EdgeMesh 对提交信息采用"主题行答 what、正文答 why"的粗粒度约定，结构固定为四段：类型前缀 + 变更摘要、一个空行、可选的变更原因说明、又一个空行、可选的页脚（如关联 Issue 编号）。硬性格式约束有三条：主题行不超过 70 字符、第二行必须为空、正文每行在 80 字符处换行——这些限制让提交信息在 GitHub 网页和各种 Git 工具中都能完整显示、易于阅读。

官方指南给出了一份真实风格的示例，值得逐字段模仿：

```
feature: support cross lan communication for edgemesh

The nodes in the edge scenario are often distributed in different lan, and communication is necessary, and cross lan communication functions are very important.

Refs #12
```

类型前缀共有九种，含义如下表所示。选择类型时遵循"最小匹配"原则：一次提交只应命中一个主类型。

| 类型 | 含义 | 典型场景 |
| --- | --- | --- |
| `feature` | 新增功能 | 实现新的负载均衡策略 |
| `fix` | 缺陷修复 | 修复隧道断连后未释放资源 |
| `test` | 补充或修正测试 | 为负载均衡模块补齐单测 |
| `chore` | 构建过程或辅助工具/类库变更 | 更新依赖生成脚本 |
| `docs` | 纯文档变更 | 更新 README、CHANGELOG、贡献文档 |
| `style` | 不影响代码含义的格式调整 | 空白符、格式化、补分号 |
| `refactor` | 既非修 Bug 也非加功能的重构 | 抽取重复的连接管理逻辑 |
| `perf` | 性能优化变更 | 优化哈希环查找效率 |
| `ci` | 修改 GitHub CI Action 的脚本或配置 | 调整 main.yaml 中的 job |

Sources: [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L23-L54)

## 代码规范：golangci-lint 静态检查的七道关卡

EdgeMesh 的 Go 代码风格不靠口头约定，而是由仓库根目录的 `.golangci.yml` 配置文件强制执行。配置采用"全禁用再按需启用"的严格策略（`disable-all: true`），最终只开启七个 linter，任何一个报错都会导致检查以退出码 1 失败。同时 `vendor`、`fake`、`externalversions` 三个目录被列入跳过名单，生成的代码不参与检查：

| Linter | 检查内容 | 对初学者的实际影响 |
| --- | --- | --- |
| `gofmt` | 标准格式化 | 代码必须经 `gofmt` 处理，缩进用 Tab |
| `gci` | import 分组 | 本地包 `github.com/kubeedge` 单独成组 |
| `errcheck` | 错误必须处理 | Go 函数返回的 error 不能被静默丢弃 |
| `govet` | 疑似代码缺陷 | 如 Printf 格式串与参数不匹配 |
| `gosimple` | 可简化的代码 | 建议用更简洁的等价写法替换 |
| `goconst` | 重复字符串常量 | 出现多次的字面量应提取为常量 |
| `misspell` | 拼写错误 | 注意配置中显式豁免了 `mosquitto` 一词 |
| `whitespace` | 多余空白行 | 函数内不要保留连续空行 |

其中 `gci` 的 `local-prefixes: github.com/kubeedge` 配置值得特别留意：它要求 import 块分成"标准库 / 第三方库 / kubeedge 本地包"三组，这也是阅读 `pkg/tunnel` 等模块源码时能观察到的实际分组方式。lint 的执行入口是 `make lint`，其底层脚本 `hack/lib/lint.sh` 做两件事：先对比 master 分支的暂存变更文件，自动清除行尾空白等"白噪音"（vendor、images 等目录除外），再以 `GOOS=linux` 运行 `golangci-lint run -v --timeout=12m`。若白噪音清理产生了实际改动，脚本会提示你运行 `make lint` 修复后重新暂存——也就是说，`make lint` 本身具有轻微的自修复能力。

Sources: [.golangci.yml](.golangci.yml#L21-L25), [.golangci.yml](.golangci.yml#L40-L58), [hack/lib/lint.sh](hack/lib/lint.sh#L51-L77), [hack/make-rules/lint.sh](hack/make-rules/lint.sh#L23-L31), [pkg/tunnel/tunnel.go](pkg/tunnel/tunnel.go#L3-L20)

## 本地验证三件套：PR 前必须通过的关卡

官方指南明确要求，发起 PR 之前必须在本地跑通三项验证，用以预判 GitHub Actions CI 的成败。这三项命令及各自背后的检查逻辑如下表：

| 命令 | 检查内容 | 底层实现 | 失败时的常见原因 |
| --- | --- | --- | --- |
| `make verify` | Go 版本、vendor 一致性、许可证合规 | 串联三个脚本 | 本地 Go < 1.12；改了依赖但未更新 `go.mod`/`go.sum`/`vendor/` |
| `make lint` | 格式与静态检查 | 白噪音清理 + golangci-lint | 格式化未做、import 未分组、error 被忽略 |
| `make e2e` | 端到端流量测试 | 执行 `tests/e2e/scripts/execute.sh` | e2e 用例断言失败或集群搭建异常 |

Sources: [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L57-L64), [Makefile](Makefile#L79-L95), [Makefile](Makefile#L105-L112), [Makefile](Makefile#L122-L130)

`make verify` 是三者中最容易被初学者忽视的一道关卡。它在 Makefile 中串联了三个子目标：`verify-golang` 检查本地 Go 工具链的主版本不低于 1、次版本不低于 12；`verify-vendor` 的策略很巧妙——它先执行 `hack/update-vendor.sh` 重新同步依赖，再检查 `go.mod`、`go.sum` 和 `vendor/` 是否产生了未提交的变更，若有则判定失败并提示你用 `git status` 查看差异；`verify-vendor-licenses` 则校验依赖的许可证合规性。换言之，只要你增删了第三方依赖，就必须连同 `vendor/` 目录的变更一起提交，否则 CI 必然红灯。

`make e2e` 则会拉起一套真实的 KubeEdge 集群来跑流量测试脚本，验证的细节框架（ginkgo 用例组织、kind 集群搭建等）在本页不展开，请移步开发者指南的姊妹篇：[端到端测试：e2e 流量测试框架与负载均衡压测](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce)。其余常用构建命令（如 `make all WHAT=edgemesh-agent`）同样属于该指南范畴，详见[构建与调试：Makefile 常用命令与交叉编译](18-gou-jian-yu-diao-shi-makefile-chang-yong-ming-ling-yu-jiao-cha-bian-yi)。

Sources: [Makefile](Makefile#L79-L95), [hack/verify-golang.sh](hack/verify-golang.sh#L28-L45), [hack/verify-vendor.sh](hack/verify-vendor.sh#L28-L43), [docs/contribute/developer-guide.md](docs/contribute/developer-guide.md#L3-L57)

## 创建 Pull Request：模板字段与 /kind 标签

EdgeMesh 遵循标准 GitHub PR 流程，但通过 `.github/PULL_REQUEST_TEMPLATE.md` 为每次 PR 预置了结构化骨架。填写时有一个容易混淆的点：Commit Message 的类型前缀与 PR 模板中的 `/kind` 标签是两套体系，需要在两处分别正确标注。PR 模板要求在"What type of PR is this?"下添加一个 `/kind` 命令注释（`bug`、`cleanup`、`documentation`、`feature`、`test`、`design` 五选一），必要时可附加 `api-change` 或 `failing-test`；而 Commit Message 则使用上一节介绍的九种类型前缀。两套体系的粒度对照如下，供初学者快速换算：

| PR `/kind` 标签 | 最贴近的 Commit 类型前缀 |
| --- | --- |
| `/kind feature` | `feature` |
| `/kind bug` | `fix` |
| `/kind test` | `test` |
| `/kind documentation` | `docs` |
| `/kind cleanup` | `style` / `refactor` / `chore` |
| `/kind design` | 通常配合 `docs`（设计提案文档） |

Sources: [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md#L8-L23), [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L45-L54)

模板的其余四个区块同样各有讲究。"What this PR does / why we need it"要求说清变更内容与动机，与 Commit Message 的 what/why 原则一脉相承；"Which issue(s) this PR fixes"填写 `Fixes #<issue编号>` 可在合并时自动关闭关联 Issue，但有一个特例——若 PR 是关于"测试失败"的，应在评论中贴出相关 Issue/测试链接而**不要**使用 `Fixes`，以免测试失败被自动关闭的 Issue 掩盖；"Special notes for your reviewer"留给审核提示；最后的 release-note 区块则声明 PR 是否引入用户可见变更：没有就写 `NONE`，有就必须撰写发布说明，若需要用户在升级时执行额外操作，还需包含 `action required` 字样。

PR 提交后并非进入静默等待：一个机器人会自动为 PR 应用结构化标签，并可能在评论中建议可用的 `/command` 命令来触发自动标注和通知，命令参考文档见 [go.k8s.io/bot-commands](https://go.k8s.io/bot-commands)。这套机制源自 Kubernetes 社区的 Prow 体系，初学者只需记住：按模板规范填写本身就是与机器人协作的一部分。

Sources: [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md#L25-L46), [docs/contribute/contributing-guide.md](docs/contribute/contributing-guide.md#L57-L70)

## CI 流水线与审核机制：合入前的最后防线

所有 PR 都会触发仓库唯一的 CI 工作流 `.github/workflows/main.yaml`（工作流名"CI"），它在 push 到 main 分支、推送 tag 以及每次 pull_request 时运行，固定使用 Go 1.19.x 工具链与 v1.13.3 版本的 KubeEdge。流水线由六个并行 job 组成，与你本地验证三件套存在明确的对应关系：

| CI Job | 执行命令 | 对应的本地验证 |
| --- | --- | --- |
| Verify vendor, licenses, do lint | `make verify` + `make lint` | `make verify`、`make lint` |
| Build binary | `make` | `make all` |
| E2e test | `make e2e` | `make e2e` |
| Docker image build | `make images` | — |
| Docker cross build images | `make docker-cross-build` | — |
| Check helm package | `hack/verify-helm-package.sh` | — |

这张对照表解释了官方指南"本地验证可预判 CI 成败"的论断：前三个 job 与本地三件套完全同构，本地绿灯基本意味着 CI 同步绿灯；后三个 job（镜像构建、交叉构建、Helm 包检查）则在 CI 侧提供了本地通常不具备的多架构与打包校验能力。审核闭环上，PR 必须同时获得 `OWNERS` 文件中列出的四位 approvers/reviewers（fisherxu、kevin-wangzefeng、khalid-jobs、Poorunga）之一的批准，并通过全部 CI job，方可合入 main。

```mermaid
flowchart LR
    subgraph CI["GitHub Actions：CI 工作流"]
        direction TB
        J1[verify-and-lint<br/>make verify + make lint]
        J2[build<br/>make]
        J3[e2e_test<br/>make e2e]
        J4[docker_build]
        J5[docker_cross_build]
        J6[check_helm_pkg]
    end
    PR[Pull Request] --> CI
    CI -->|全 job 绿灯| OWN[OWNERS 维护者批准]
    OWN --> MERGE[合入 main]
```

若你的 PR 因 CI 失败被打回，优先对照"本地验证三件套"一节的失败原因表排查；若是文档类贡献，可留意仓库中独立的 `docs.yml` 工作流负责文档站点构建。想了解 CI 中 e2e 测试的内部构造与负载均衡压测方法，请继续阅读[端到端测试：e2e 流量测试框架与负载均衡压测](19-duan-dao-duan-ce-shi-e2e-liu-liang-ce-shi-kuang-jia-yu-fu-zai-jun-heng-ya-ce)；若计划提交架构级改动，建议先研读[设计提案：CNI、高可用、安全与可观测性演进方案](20-she-ji-ti-an-cni-gao-ke-yong-an-quan-yu-ke-guan-ce-xing-yan-jin-fang-an)了解提案文档的写法范式，并回到[构建与调试：Makefile 常用命令与交叉编译](18-gou-jian-yu-diao-shi-makefile-chang-yong-ming-ling-yu-jiao-cha-bian-yi)补齐构建技能。