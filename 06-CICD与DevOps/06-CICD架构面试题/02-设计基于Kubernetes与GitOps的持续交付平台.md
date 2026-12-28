# **02-设计基于Kubernetes与GitOps的持续交付平台**

本题属于 **End-to-End Solution Architecture（端到端解决方案架构设计）**，同时涉及现有企业交付体系的现代化改造。

按照上一份教材确定的八阶段训练框架，本题不会仅仅介绍 Kubernetes、Argo CD、Helm、GitHub Actions 等技术，而是从企业真实的交付需求出发，逐步推导出一套可实施、可验证、可审计的持续交付平台。

以下采用纯 Markdown、文字架构图及表格，不生成图片或交互式脚本。所有公司背景、业务规模和验收指标均为本题设定的虚构教学场景。

# **第一阶段：业务需求与成功标准**

## **1.1 公司背景**

你正在面试一家欧洲大型 SaaS 企业的 Solution Architect 职位。

该公司正在经历从传统应用部署模式向 Cloud Native 架构的转型。

目前的技术及组织规模如下：

| 项目       | 当前规模                   |
| -------- | ---------------------- |
| 软件工程师    | 200 人                  |
| 产品开发团队   | 20 个                   |
| 微服务      | 120 个                  |
| 主要开发语言   | Java、Python、TypeScript |
| 源代码管理    | GitHub Enterprise      |
| 云服务提供商   | AWS                    |
| 容器编排平台   | Amazon EKS             |
| 部署环境     | DEV、TEST、STAGING、PROD  |
| 生产区域     | 两个 AWS Region          |
| 每日生产部署   | 约 30 次                 |
| 目标生产部署能力 | 每日 200 次               |

公司已经使用 Kubernetes，但并没有建立统一的持续交付平台。

每个团队自行维护 CI/CD Pipeline，部分团队甚至通过本地终端执行 `kubectl` 完成生产部署。

因此，公司虽然完成了容器化，却没有真正实现标准化、自动化和可治理的软件交付。

## **1.2 当前系统存在的问题**

### **问题一：部署过程不可重复**

开发团队在不同环境中使用不同的部署方式：

- DEV 使用 CI Pipeline 自动部署。
- TEST 使用 Helm 手动部署。
- STAGING 由 DevOps 工程师负责部署。
- PROD 由获得生产权限的工程师执行部署。

同一个应用在不同环境中可能具有不同的配置、镜像版本和部署参数。

公司无法保证在 TEST 环境验证通过的应用，与最终部署到 PROD 的应用具有完全相同的构建产物。

### **问题二：Configuration Drift（配置漂移）**

生产环境出现故障时，工程师经常直接修改 Kubernetes Resource。

例如：

- 临时增加 Deployment 的副本数量。
- 修改 Container 的环境变量。
- 调整 CPU 和 Memory Limits。
- 修改 ConfigMap。
- 更换 Container Image。

这些修改没有全部同步回 Git Repository。

几个月后，Git 中记录的配置与 Kubernetes 集群中的实际配置已经存在大量差异。

公司无法准确回答：

> 当前生产环境的实际运行状态，究竟对应 Git 中的哪个版本？

### **问题三：生产环境权限过大**

目前 CI Pipeline 保存了可以访问生产 Kubernetes Cluster 的长期凭证。

部分开发人员也具有直接修改生产环境资源的权限。

这意味着一旦发生以下情况，生产环境就可能受到影响：

- GitHub Actions Workflow 被恶意修改。
- CI Runner 被入侵。
- Kubernetes Credential 泄露。
- 工程师误操作。
- 第三方 CI Dependency 存在供应链攻击。

公司希望重新设计交付系统的信任边界。

### **问题四：缺少可靠的发布与回滚机制**

目前生产部署主要采用 Kubernetes Rolling Update。

但是 Rolling Update 本身无法判断：

- 新版本是否导致业务错误率增加。
- API P99 Latency 是否恶化。
- 支付成功率是否下降。
- 新版本是否存在内存泄漏。
- 数据库 Schema 是否仍然兼容旧版本。

部分故障直到客户投诉才被发现。

即使工程师发现问题，也需要手动寻找旧版本并执行回滚。

### **问题五：缺少统一的审计能力**

公司的安全与合规部门需要回答：

- 谁提出了生产变更？
- 谁批准了变更？
- 哪个 Git Commit 对应生产镜像？
- 镜像是否通过安全扫描？
- 镜像是否来自可信构建系统？
- 什么时候部署到了生产环境？
- 部署是否成功？
- 实际运行的镜像是否与批准的镜像一致？

目前这些信息分散在 GitHub、CI Pipeline、Kubernetes Events 和不同团队的文档中，无法形成完整的审计链。

## **1.3 业务方提出的验收要求**

| 编号  | 指标      | 验收目标                                |
| --- | ------- | ----------------------------------- |
| R01 | 持续交付能力  | 每日支持 200 次生产部署                      |
| R02 | 部署并发能力  | 支持 20 个应用同时部署                       |
| R03 | 部署延迟    | 95% 的标准应用在发布批准后 10 分钟内达到健康状态        |
| R04 | 构建产物一致性 | 同一 Release 在不同环境中使用相同的 Image Digest |
| R05 | 配置漂移检测  | 95% 的受管资源漂移在 60 秒内被检测               |
| R06 | 配置漂移修复  | 可自动修复的受管资源漂移在 5 分钟内恢复               |
| R07 | 故障回滚    | 满足自动回滚条件的无状态应用在触发后 5 分钟内恢复旧版本服务能力   |
| R08 | 生产权限隔离  | 常规 CI Pipeline 不持有生产集群写权限           |
| R09 | 发布审计    | 100% 的生产发布具有可追溯的变更记录                |
| R10 | 软件供应链安全 | 未满足签名及安全策略的镜像不得进入生产环境               |
| R11 | 交付平台可用性 | 月度 99.9%                            |
| R12 | 区域灾难恢复  | 交付控制面 RPO ≤ 5 分钟，RTO ≤ 30 分钟        |
| R13 | 团队隔离    | 团队不得越权部署或修改其他团队的应用                  |
| R14 | 渐进式发布   | 支持 Canary Deployment 和自动健康分析        |
| R15 | 平台自助服务  | 标准应用能够通过模板完成交付平台接入                  |

注意，这里的部署延迟指标不包含人工审批等待时间，也不包含需要长时间观察的 Canary 发布。

## **1.4 业务流程**

公司的目标是建立如下软件交付生命周期：

```plaintext
Developer
    |
    v
Source Code Change
    |
    v
Code Review
    |
    v
Continuous Integration
    |
    v
Build / Test / Security Verification
    |
    v
Release Artifact
    |
    v
Environment Promotion
    |
    v
Deployment
    |
    v
Health Verification
    |
    +------ Healthy ------> Release Completed
    |
    +------ Unhealthy ----> Abort / Recovery
```

架构师需要决定每个阶段：

- 由哪个组件负责。
- 使用什么身份和权限。
- 输入与输出是什么。
- 如何保存状态。
- 失败后如何恢复。
- 如何证明结果满足业务要求。

# **第二阶段：需求澄清与约束分析**

## **2.1 面试者需要主动澄清的问题**

在阅读后续参考设计之前，你应该首先尝试回答：

1. Git Repository 不可用时，已经运行的生产应用是否必须继续运行？
2. 生产部署是否全部需要人工审批？
3. Kubernetes HPA 修改副本数量是否属于配置漂移？
4. 两个 Region 是 Active-Active 还是 Active-Passive？
5. 自动回滚是否包含数据库 Schema 回滚？
6. CI Pipeline 是否允许访问生产环境？
7. 200 次每日部署是平均负载还是峰值要求？
8. 不同团队是否共享 Kubernetes Cluster？
9. Secret 是否允许存储在 Git Repository？
10. 如何处理生产故障期间必须进行的紧急人工修改？
11. Canary Deployment 需要观察多长时间？
12. 如果 Git 中的期望状态本身就是错误的，GitOps 是否会自动修复故障？

这些问题将直接影响架构设计，而不仅仅影响实现细节。

## **2.2 参考需求澄清结果**

为了使本题具有确定的设计边界，假设经过与业务方、安全部门和平台团队讨论，得到以下结论。

| 需求          | 澄清结果                                  |
| ----------- | ------------------------------------- |
| 应用类型        | 主要为无状态 HTTP API，也包含部分 Worker          |
| Kubernetes  | 使用 AWS 托管 EKS                         |
| Region      | 两个生产 Region，Active-Active             |
| 非生产环境       | DEV、TEST、STAGING                      |
| 生产审批        | 必须经过授权审批                              |
| 镜像构建        | Build Once, Promote Many              |
| Secret      | 不允许明文进入 Git                           |
| 数据库         | 由独立数据库服务管理                            |
| 数据库回滚       | 不属于通用自动回滚能力                           |
| 紧急变更        | 允许受审计的 Break-glass 操作                 |
| Git 不可用     | 已运行应用应继续提供服务                          |
| 团队隔离        | Namespace、RBAC、Admission Policy 等多层隔离 |
| Canary 流量控制 | HTTP API 使用支持流量权重的入口组件                |
| 生产恢复        | 优先恢复服务，而不是强制恢复所有历史资源状态                |

## **2.3 Architecture Invariants（架构不变量）**

架构不变量是系统在正常运行、故障、重试以及恢复过程中都必须尽可能保持的约束。

本题需要建立以下不变量。

### **Invariant 1：生产版本必须可追溯**

任何运行在生产环境中的应用版本，都必须能够追溯到：

```plaintext
Source Commit
    -> CI Build
    -> Image Digest
    -> Security Attestation
    -> Approved Deployment Commit
    -> Kubernetes Workload
```

仅仅知道镜像 Tag 是 `v1.2.3` 并不充分，因为 Tag 可能被重新指向其他镜像。

### **Invariant 2：构建与部署权限分离**

CI 系统负责构建和验证软件产物。

CD 系统负责将经过批准的产物部署到目标环境。

构建系统被入侵，不应该自动意味着攻击者获得生产 Kubernetes Cluster 的直接写权限。

### **Invariant 3：环境晋级不重新构建**

```plaintext
DEV Image Digest     = sha256:abc...
TEST Image Digest    = sha256:abc...
STAGING Image Digest = sha256:abc...
PROD Image Digest    = sha256:abc...
```

允许不同环境拥有不同的配置，但同一个 Release 的应用镜像必须保持一致。

### **Invariant 4：受管资源具有明确的期望状态**

每一个由 GitOps 管理的资源，都必须具有明确的 Desired State 来源。

但这并不意味着 Kubernetes 中的所有字段都必须由 Git 管理。

例如：

- Deployment 的 Image 由 Git 管理。
- HPA 动态计算的副本数量由 HPA 管理。
- Pod Status 由 Kubernetes 管理。
- Canary 的临时流量权重由发布控制器管理。

关键是明确字段的所有权，而不是让多个 Controller 争夺同一个字段。

### **Invariant 5：安全策略不能只依赖 CI**

即使攻击者绕过 CI Pipeline，也不能直接将未经授权的镜像部署到生产环境。

因此，安全验证还必须存在于 Kubernetes Admission 阶段。

# **第三阶段：知识点与能力达标标准**

本阶段不是简单罗列技术栈，而是明确完成本题之前必须掌握的技术机制，以及达到 Solution Architect 水平需要具备的能力。

## **3.1 知识能力矩阵**

| 知识领域                  | 必须达到的能力                                                     |
| --------------------- | ----------------------------------------------------------- |
| Kubernetes Controller | 能解释声明式管理、Reconciliation Loop、最终一致性及 Controller 冲突           |
| Kubernetes Deployment | 能解释 Rolling Update、ReplicaSet、Readiness Probe 和回滚边界         |
| GitOps                | 能解释 Git 如何成为期望状态来源，以及如何检测和处理 Drift                          |
| Argo CD               | 能解释 Application、ApplicationSet、AppProject、Sync、Health 和权限模型 |
| Helm                  | 能设计可复用的 Chart，理解模板渲染、Values 和 Release 管理边界                  |
| CI/CD                 | 能区分构建、验证、制品管理、环境晋级和部署                                       |
| Container Registry    | 能解释 Image Tag、Digest、Immutable Artifact 和镜像生命周期             |
| Progressive Delivery  | 能设计 Canary、Blue-Green、流量切换和自动终止机制                           |
| Observability         | 能根据业务及技术指标判断发布是否成功                                          |
| Kubernetes Security   | 能设计 RBAC、ServiceAccount、Admission Policy 和 Namespace 隔离     |
| Supply Chain Security | 能解释 SBOM、镜像签名、Provenance 和运行时准入验证                           |
| Secret Management     | 能解释外部 Secret Store、Workload Identity 和 Secret Rotation      |
| Disaster Recovery     | 能区分应用数据、Git 状态、集群状态及交付控制面的恢复                                |
| Platform Engineering  | 能设计 Golden Path、自助服务、平台治理和团队责任边界                            |

## **3.2 Kubernetes 声明式管理的底层机制**

### **3.2.1 Imperative 与 Declarative 的区别**

传统部署通常采用 Imperative（命令式）操作。

工程师告诉系统：

> 创建三个实例，停止旧实例，然后启动新版本。

Declarative（声明式）管理则告诉系统：

> 我希望这个应用最终拥有三个健康副本，并且运行指定版本。

系统负责决定如何达到这个状态。

例如：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: registry.example.com/order-service:v1.2.0
```

这里声明的是 Desired State，而不是具体的执行步骤。

### **3.2.2 Reconciliation Loop**

Kubernetes Controller 的核心机制是不断比较期望状态和实际状态。

```plaintext
Desired State
      |
      v
  Controller <-------- Actual State
      |
      v
Corrective Action
      |
      v
Updated Actual State
      |
      +-------------> 下一轮比较
```

假设 Deployment 声明需要三个副本。

| 时间 | Desired State | Actual State | Controller 行为 |
| -- | ------------- | ------------ | ------------- |
| T0 | 3             | 3            | 无需修改          |
| T1 | 3             | 2            | 检测到一个副本消失     |
| T2 | 3             | 2            | 请求创建新副本       |
| T3 | 3             | 3            | 恢复期望状态        |

这是一种持续收敛机制，而不是执行一次命令就结束。

但必须理解：

**Controller 能够尝试让系统收敛到期望状态，不代表系统一定能够成功收敛。**

如果集群没有足够资源、镜像无法下载或者应用无法启动，实际状态可能长期无法达到期望状态。

### **3.2.3 GitOps 在 Kubernetes 之上增加了什么？**

Kubernetes 本身的 Desired State 通常来自 Kubernetes API Server 中保存的资源对象。

GitOps 则在其上增加另一层期望状态管理。

```plaintext
Git Repository
      |
      | Desired Kubernetes Configuration
      v
GitOps Controller
      |
      | Reconciliation
      v
Kubernetes API Server
      |
      | Reconciliation
      v
Kubernetes Controllers
      |
      v
Running Workloads
```

因此存在两个层次的 Reconciliation：

| 层次         | Desired State            | Actual State          |
| ---------- | ------------------------ | --------------------- |
| GitOps     | Git 中渲染后的资源配置            | Kubernetes API 中的受管资源 |
| Kubernetes | Kubernetes Resource Spec | 实际运行的 Pod 等资源         |

例如：

Git 中要求 Deployment 使用镜像 A，但工程师手动修改为镜像 B。

Kubernetes Controller 本身不会认为这是错误，因为 Kubernetes API 中的 Desired State 已经变成了 B。

GitOps Controller 则能够发现 Git 中仍然要求 A，并根据同步策略恢复 A。

这就是 GitOps 与单纯使用 Kubernetes 的根本区别。

## **3.3 GitOps 的四个核心原则**

按照 OpenGitOps 的基本理念，GitOps 系统具有以下四项核心原则。

| 原则                      | 含义               |
| ----------------------- | ---------------- |
| Declarative             | 系统期望状态采用声明式描述    |
| Versioned and Immutable | 期望状态具有版本记录和不可变历史 |
| Pulled Automatically    | 软件代理自动获取期望状态     |
| Continuously Reconciled | 持续观察实际状态并尝试收敛    |

需要注意，GitOps 并不意味着：

- 所有运行时数据都存储在 Git。
- 所有 Kubernetes Resource 都必须由同一个 Controller 管理。
- 所有变更都必须立即自动部署。
- 只要使用 Argo CD 就自然具备安全性。

GitOps 是一种交付和状态管理模型，Argo CD 只是实现该模型的工具之一。

## **3.4 Push-based CD 与 Pull-based CD**

### **Push-based CD**

```plaintext
GitHub Actions
      |
      | Kubernetes Credential
      v
Kubernetes API Server
      |
      v
Application Deployment
```

CI/CD Pipeline 主动连接 Kubernetes API Server 并执行部署。

典型问题是 Pipeline 必须具有访问目标环境的权限。

### **Pull-based CD**

```plaintext
GitHub Actions
      |
      | Update Desired State
      v
Git Repository
      ^
      | Pull / Watch
      |
Argo CD
      |
      v
Kubernetes API Server
```

CI 不直接部署应用，而是产生新的交付期望状态。

Argo CD 获取经过授权的配置并负责部署。

### **两种模式的区别**

| 维度              | Push-based          | Pull-based GitOps           |
| --------------- | ------------------- | --------------------------- |
| 部署发起方           | 外部 Pipeline         | GitOps Controller           |
| 集群凭证            | 通常由 Pipeline 持有     | 由部署控制面持有                    |
| Drift Detection | 需要额外实现              | 持续比较期望与实际状态                 |
| 审计来源            | Pipeline 日志等        | Git 历史及部署记录                 |
| 网络边界            | Pipeline 需要访问目标 API | Controller 需要访问 Git 和目标 API |
| 实现复杂度           | 初期较低                | 初期较高                        |
| 持续状态管理          | 非固有能力               | 核心能力                        |

Pull-based 并不意味着完全没有高权限组件。

Argo CD 本身具有部署权限，因此它也是重要的安全边界。

## **3.5 Image Tag 与 Image Digest**

假设两个环境分别在不同时间部署：

```plaintext
order-service:latest
```

第一次部署时：

```plaintext
latest -> Image A
```

第二次部署时：

```plaintext
latest -> Image B
```

虽然 Kubernetes YAML 完全相同，实际运行的软件却可能不同。

Image Tag 本质上是一个可变引用，除非 Registry 强制禁止覆盖。

Image Digest 则是基于镜像内容计算的标识。

```plaintext
order-service@sha256:abc123...
```

当 Kubernetes 使用 Digest 拉取镜像时，引用的是特定内容，而不是某个可能变化的名称。

因此生产环境应该优先使用 Digest。

这同时解决三个问题：

- 环境之间的构建产物一致性。
- 精确回滚。
- 镜像签名和审计对象的确定性。

但是 Digest 不保证镜像安全，它只保证引用内容的确定性。

一个包含恶意程序的镜像，同样可以具有完全合法的 Digest。

## **3.6 Build Once, Promote Many**

错误的交付模式：

```plaintext
Source Code
    |
    +--> DEV Build     --> Image A
    |
    +--> TEST Build    --> Image B
    |
    +--> PROD Build    --> Image C
```

即使使用相同 Git Commit，也可能因为以下因素产生不同的构建结果：

- Base Image 更新。
- Dependency 版本变化。
- 构建环境变化。
- 构建参数变化。
- 非确定性构建过程。

正确的设计是：

```plaintext
Source Commit
      |
      v
Single Build
      |
      v
Immutable Image
      |
      +--> DEV
      |
      +--> TEST
      |
      +--> STAGING
      |
      +--> PROD
```

环境之间晋级的是同一个 Artifact，而不是重新构建源代码。

环境配置应通过 ConfigMap、Secret、环境变量或其他外部配置机制注入。

## **3.7 Kubernetes Deployment 的发布机制**

### **3.7.1 Rolling Update**

假设一个 Deployment 当前具有 10 个 Pod。

```plaintext
Old Version: 10
New Version:  0
```

配置：

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 2
    maxUnavailable: 0
```

Kubernetes 可以创建额外的新版本 Pod，并在新 Pod Ready 后逐步缩减旧版本。

| 阶段      | 旧版本 | 新版本 | 总副本数 |
| ------- | --- | --- | ---- |
| 初始      | 10  | 0   | 10   |
| 创建新 Pod | 10  | 2   | 12   |
| 缩减旧 Pod | 8   | 2   | 10   |
| 继续更新    | 8   | 4   | 12   |
| 最终完成    | 0   | 10  | 10   |

这是一种简化的理想执行过程，实际顺序取决于 Controller 调度、Pod Readiness 和终止过程。

### **3.7.2 Rolling Update 的能力边界**

Kubernetes 可以判断 Pod 是否 Ready，但不能天然判断业务是否正常。

例如新版本：

- HTTP Health Endpoint 返回 200。
- Pod Ready。
- CPU 和 Memory 正常。
- 但是订单计算金额错误。

从 Kubernetes 的角度看，这仍然可能是一次成功部署。

因此：

**Infrastructure Health 不等于 Application Health，更不等于 Business Correctness。**

## **3.8 Progressive Delivery（渐进式交付）**

渐进式交付的目标是控制新版本的影响范围，并根据实际运行指标决定是否扩大流量。

### **Canary Deployment**

以上流量变化也可以用纯文本表示：

```plaintext
Stage 1: Stable 95% | Canary   5%
Stage 2: Stable 80% | Canary  20%
Stage 3: Stable 50% | Canary  50%
Stage 4: Stable  0% | Canary 100%
```

每一个阶段都需要判断新版本是否满足健康标准。

如果不满足，则停止晋级并将流量恢复到 Stable Version。

### **Blue-Green Deployment**

```plaintext
                  +--> Blue Environment  (Current)
Production Router |
                  +--> Green Environment (Candidate)
```

新版本部署到独立的 Green Environment，验证通过后切换生产流量。

Blue Environment 在一段时间内继续保留，以便快速切回。

| 维度     | Rolling Update | Canary | Blue-Green  |
| ------ | -------------- | ------ | ----------- |
| 实现复杂度  | 低              | 高      | 中高          |
| 逐步控制流量 | 有限             | 强      | 通常整体切换      |
| 业务指标分析 | 需要额外实现         | 可集成    | 可集成         |
| 额外资源成本 | 较低             | 取决于策略  | 通常较高        |
| 故障影响范围 | 不精确            | 可控制    | 切换后可能影响全部流量 |
| 快速流量恢复 | 有限             | 支持     | 支持          |

## **3.9 Argo CD 的核心对象**

| 对象                     | 作用                               |
| ---------------------- | -------------------------------- |
| Application            | 定义一个应用的 Git 来源、目标集群和同步策略         |
| ApplicationSet         | 根据模板批量生成 Application             |
| AppProject             | 限制 Application 可以使用的仓库、目标环境及资源类型 |
| Repository Server      | 获取仓库内容并生成 Kubernetes Manifest    |
| Application Controller | 比较期望状态与实际状态，并执行同步                |
| API Server             | 提供 API、UI、认证及相关管理能力              |

需要区分三个概念。

### **Sync Status**

表示 Git 中渲染后的资源与 Kubernetes 实际资源是否一致。

常见状态：

- Synced
- OutOfSync
- Unknown

### **Health Status**

表示资源当前的运行健康状态。

常见状态：

- Healthy
- Progressing
- Degraded
- Missing
- Unknown

### **Operation Status**

表示某次同步操作的执行结果。

例如：

- Running
- Succeeded
- Failed

一个 Application 可以同时是：

```plaintext
Sync Status:   Synced
Health Status: Degraded
```

这意味着期望配置已经成功应用，但是应用本身运行异常。

这是架构面试中非常重要的区别。

# **第四阶段：架构设计与技术选型**

## **4.1 总体架构**

采用 AWS EKS、GitHub Actions、Amazon ECR、Argo CD、Argo Rollouts、Prometheus 和 AWS Secrets Manager 构建企业级持续交付平台。

```plaintext
+-----------------------------------------------------+
|                  Development Teams                  |
+---------------------------+-------------------------+
                            |
                            v
+-----------------------------------------------------+
|               Application Source Repos              |
|           Source Code / Tests / Dockerfile           |
+---------------------------+-------------------------+
                            |
                            v
+-----------------------------------------------------+
|                GitHub Actions - CI                   |
|                                                     |
|  Build -> Test -> Scan -> SBOM -> Sign -> Publish    |
+---------------+-------------------------+-----------+
                |                         |
                v                         v
+--------------------------+  +-----------------------+
| Amazon ECR               |  | GitOps Repository     |
| Immutable Images         |  | Desired State         |
| Signatures / Metadata    |  | Promotion PRs         |
+--------------------------+  +-----------+-----------+
                                          |
                            +-------------+-------------+
                            |                           |
                            v                           v
                  +------------------+        +------------------+
                  | Argo CD          |        | Argo CD          |
                  | Region A         |        | Region B         |
                  +--------+---------+        +--------+---------+
                           |                           |
                           v                           v
                  +------------------+        +------------------+
                  | Production EKS   |        | Production EKS   |
                  | Region A         |        | Region B         |
                  |                  |        |                  |
                  | Admission Policy |        | Admission Policy |
                  | Argo Rollouts    |        | Argo Rollouts    |
                  | Applications     |        | Applications     |
                  +--------+---------+        +--------+---------+
                           |                           |
                           +-------------+-------------+
                                         |
                                         v
                          +----------------------------+
                          | Observability / Audit      |
                          | Metrics / Logs / Traces    |
                          +----------------------------+
```

非生产环境使用独立的 Argo CD 控制面管理，避免非生产权限和故障直接影响生产交付。

## **4.2 技术组件及责任划分**

| 组件                      | 技术选型                      | 主要责任                         |
| ----------------------- | ------------------------- | ---------------------------- |
| Source Control          | GitHub Enterprise         | 源代码及期望状态版本管理                 |
| Continuous Integration  | GitHub Actions            | 构建、测试、安全验证                   |
| Container Registry      | Amazon ECR                | 保存及分发容器镜像                    |
| Container Orchestration | Amazon EKS                | 应用运行和资源编排                    |
| Continuous Delivery     | Argo CD                   | Desired State Reconciliation |
| Manifest Packaging      | Helm                      | Kubernetes 配置模板化             |
| Progressive Delivery    | Argo Rollouts             | Canary、Blue-Green、发布分析       |
| Traffic Management      | Istio                     | Stable/Canary 流量权重控制         |
| Metrics                 | Prometheus                | 应用及平台指标                      |
| Visualization           | Grafana                   | 发布和运行状态监控                    |
| Policy Enforcement      | Kyverno                   | Kubernetes Admission Policy  |
| Image Signing           | Cosign                    | 镜像签名及证明                      |
| Secret Management       | AWS Secrets Manager       | Secret 生命周期管理                |
| Secret Integration      | External Secrets Operator | 将外部 Secret 同步到 Kubernetes    |
| Cloud Identity          | AWS IAM / OIDC            | 短期凭证及工作负载身份                  |

这里选择 Istio 是为了实现精确的 Canary 流量控制，而不是因为 GitOps 必须使用 Service Mesh。

如果企业已经拥有支持权重路由的 Gateway 或 Ingress Controller，可以采用更简单的方案。

## **4.3 Kubernetes Cluster 拓扑设计**

```plaintext
AWS Region A
    |
    +-- Non-production Account
    |       |
    |       +-- EKS Non-production
    |               +-- DEV Namespaces
    |               +-- TEST Namespaces
    |               +-- STAGING Namespaces
    |
    +-- Production Account
            |
            +-- EKS Production A
                    +-- Platform Namespace
                    +-- Team A Namespaces
                    +-- Team B Namespaces
                    +-- ...

AWS Region B
    |
    +-- Production Account
            |
            +-- EKS Production B
                    +-- Platform Namespace
                    +-- Team A Namespaces
                    +-- Team B Namespaces
                    +-- ...
```

设计原则：

- 生产与非生产使用不同 AWS Account。
- 两个生产 Region 具有独立的部署控制面。
- 每个生产集群跨三个 Availability Zone 部署。
- 应用团队通过 Namespace、RBAC、NetworkPolicy 和 ResourceQuota 隔离。
- 高敏感度或具有更强隔离要求的工作负载可以使用独立 Cluster。

Namespace 不是绝对安全隔离边界。

如果允许不可信团队部署特权容器或者管理集群级资源，仅仅使用 Namespace 无法提供足够的隔离。

## **4.4 Git Repository 设计**

将源代码与部署期望状态分离。

### **Application Repository**

```plaintext
order-service/
    src/
    tests/
    Dockerfile
    pom.xml
    .github/
        workflows/
            ci.yaml
```

负责：

- Application Source Code。
- Unit Test。
- Integration Test。
- Container Build。
- Application Release Artifact。

### **GitOps Repository**

```plaintext
gitops-platform/
    charts/
        standard-service/
        standard-worker/

    applications/
        order-service/
            dev/
                values.yaml
            test/
                values.yaml
            staging/
                values.yaml
            prod/
                region-a/
                    values.yaml
                region-b/
                    values.yaml

        payment-service/
            dev/
            test/
            staging/
            prod/

    clusters/
        non-production/
        production-region-a/
        production-region-b/

    policies/
        admission/
        network/
        resource-quota/

    projects/
        team-a.yaml
        team-b.yaml
```

Application Repository 回答：

> 软件是如何构建出来的？

GitOps Repository 回答：

> 哪个软件版本应该运行在哪个环境，以及采用什么配置？

### **为什么生产环境使用独立路径？**

因为不同环境可能需要不同的：

- Replica 数量。
- Resource Requests。
- Resource Limits。
- Domain Name。
- External Service Endpoint。
- Feature Flag。
- Autoscaling Policy。

同时，两个生产 Region 也可以独立晋级。

例如 Region A 已经升级到新版本，而 Region B 仍然运行旧版本。

这种短期差异是有意设计的发布策略，不属于非预期 Configuration Drift。

## **4.5 完整的 Release Lifecycle**

```plaintext
1. Developer merges source code
               |
               v
2. CI builds immutable container image
               |
               v
3. CI executes tests and security checks
               |
               v
4. Image is signed and published to ECR
               |
               v
5. DEV desired state is updated
               |
               v
6. Argo CD deploys DEV
               |
               v
7. TEST / STAGING promotion
               |
               v
8. Production promotion PR
               |
               v
9. Authorized production approval
               |
               v
10. Region A Canary deployment
               |
               v
11. Automated health analysis
               |
               v
12. Region A release completed
               |
               v
13. Region B promotion
               |
               v
14. Global release completed
```

需要注意：

GitOps Controller 的成功同步不代表整个 Release Lifecycle 已经完成。

只有当部署健康、渐进式发布完成并满足验收标准之后，才应该将 Release 标记为成功。

## **4.6 容量规划**

### **4.6.1 交付平台管理对象数量**

公司拥有 120 个微服务。

每个微服务部署到：

- DEV。
- TEST。
- STAGING。
- PROD Region A。
- PROD Region B。

因此：

\\[ 120 \times 5 = 600 \\]

平台需要管理约 600 个 Argo CD Application。

假设每个 Application 平均包含 15 个 Kubernetes Resource：

\\[ 600 \times 15 = 9,000 \\]

即约 9,000 个受管资源。

这些资源可能包括：

- Deployment 或 Rollout。
- Service。
- ConfigMap。
- HorizontalPodAutoscaler。
- PodDisruptionBudget。
- ServiceAccount。
- ExternalSecret。
- NetworkPolicy。
- VirtualService。
- AnalysisTemplate。

实际数量会随应用类型变化。

### **4.6.2 Deployment Throughput**

每日目标为 200 次生产部署。

假设主要部署集中在 8 小时工作时间：

\\[ 200 \div 8 = 25 \\]

平均每小时需要处理 25 次生产部署。

假设每次标准部署平均占用 10 分钟：

\\[ L = \lambda W \\]

根据 Little's Law：

\\[ L = 25 \times \frac{10}{60} \approx 4.17 \\]

平均约有 4.17 次部署同时进行。

但平均值不能直接作为系统容量。

公司明确要求支持 20 个应用同时部署，因此必须按至少 20 个并发发布设计和测试。

如果每个应用平均涉及两个 Region，那么还需要明确业务统计的是逻辑 Release 数量，还是单 Region Deployment 数量。

本题假设每日 200 次是逻辑 Release，最多对应每日 400 次生产区域部署。

### **4.6.3 发布期间的额外 Pod 容量**

假设：

- 每个应用正常运行 10 个 Pod。
- 每个 Pod 请求 500m CPU。
- 每个 Pod 请求 512 MiB Memory。
- Rolling Update 使用 25% `maxSurge`。
- 同一集群最多同时发布 20 个应用。

对于每个应用：

\\[ \lceil10 \times 25\\%\rceil = 3 \\]

最多需要额外创建 3 个 Pod。

20 个应用同时发布：

\\[ 20 \times 3 = 60 \\]

额外 CPU Requests：

\\[ 60 \times 0.5 = 30\ vCPU \\]

额外 Memory Requests：

\\[ 60 \times 512 = 30,720\ MiB \\]

即 30 GiB Memory。

20 个应用同时执行上述 Rolling Update 的理论资源增量

额外 Pod

# **60**

CPU Requests

# **30 vCPU**

Memory Requests

# **30 GiB**

这只是 Rolling Update 的理论额外资源，不包含：

- Pod 终止期间的资源占用。
- DaemonSet。
- System Reserved Resources。
- HPA 扩容。
- Istio Sidecar。
- Node 故障。
- Availability Zone 故障。
- 保留完整 Stable ReplicaSet 的 Canary 发布。

如果采用完整 Blue-Green Deployment，或者 Canary 策略保留全部 Stable Pod 并扩展完整 Candidate ReplicaSet，额外资源可能接近原应用容量的 100%。

因此平台不能只根据平时运行的 Pod 数量规划 Cluster。

### **4.6.4 Argo CD 控制面容量**

影响 Argo CD 性能的因素包括：

- Application 数量。
- Kubernetes Resource 数量。
- Git Repository 数量及大小。
- Helm Manifest 渲染复杂度。
- Git 更新频率。
- 同时执行的 Sync 数量。
- Kubernetes API Server Rate Limit。
- Cluster Cache 内存占用。

不能仅根据 600 个 Application 就准确推导 Argo CD 需要多少 CPU 和 Memory。

合理的做法是：

1. 建立初始资源配置。
2. 模拟 600 个 Application。
3. 模拟 9,000 个受管资源。
4. 执行 20 个并发发布。
5. 测量 Reconciliation Queue、Sync Duration 和 API Throttling。
6. 根据瓶颈调整 Repository Server 副本、Controller 分片及处理并发度。

架构师必须区分可以通过数学计算得到的容量，与必须通过 Benchmark 得到的容量。

## **4.7 Drift Detection 与自动修复**

假设 Git 中声明：

```yaml
image: order-service@sha256:aaa...
```

工程师手动将生产 Deployment 修改为：

```yaml
image: order-service@sha256:bbb...
```

执行过程：

```plaintext
T0: Git Desired State = Image A
T1: Actual State      = Image A
T2: Manual Change     = Image B
T3: Argo CD detects OutOfSync
T4: Self-heal restores Image A
T5: Kubernetes completes reconciliation
```

但 Drift Detection 需要分类。

| Drift 类型                 | 处理策略                     |
| ------------------------ | ------------------------ |
| 未授权镜像修改                  | 自动修复并告警                  |
| 未授权环境变量修改                | 自动修复并告警                  |
| HPA 修改 Replica 数量        | 不视为非预期漂移                 |
| Kubernetes Status 更新     | 不视为漂移                    |
| Canary Controller 修改流量权重 | 由发布控制器管理                 |
| Break-glass 紧急修改         | 暂停相关自动修复并进行受审计处理         |
| 未授权创建高风险资源               | Admission Policy 阻止或安全告警 |

GitOps 并不意味着所有 Drift 都应该被无条件自动覆盖。

## **4.8 多 Region 发布策略**

不建议两个生产 Region 同时进行所有高风险发布。

采用 Region-by-Region Promotion：

```plaintext
Initial State

Region A: Version 1
Region B: Version 1

Step 1

Region A: Version 2 Canary
Region B: Version 1

Step 2

Region A: Version 2
Region B: Version 1

Step 3

Region A: Version 2
Region B: Version 2 Canary

Final State

Region A: Version 2
Region B: Version 2
```

这样可以限制故障的 Blast Radius。

但要求两个版本能够在短期内共存，包括：

- API Contract 兼容。
- Database Schema 兼容。
- Event Schema 兼容。
- Cache Serialization 兼容。
- 跨 Region 通信兼容。

如果 Version 2 无法与 Version 1 共存，那么多 Region 渐进式发布就可能无法安全执行。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 为什么选择 Argo CD，而不是 GitHub Actions 直接部署？**

GitHub Actions 完全可以执行 Helm 或 Kubernetes 部署。

对于少量应用和简单环境，这种方式可能更经济。

但本题有以下需求：

- 600 个 Application。
- 多团队治理。
- 多 Region。
- 持续 Drift Detection。
- 生产权限隔离。
- 可追溯的 Desired State。
- 统一发布管理。

因此选择独立 GitOps Controller。

| 方案                  | 优点                               | 缺点              |
| ------------------- | -------------------------------- | --------------- |
| GitHub Actions 直接部署 | 简单、学习成本低                         | 生产权限管理和持续状态管理复杂 |
| Argo CD             | 声明式交付、可视化、持续同步                   | 增加控制面和运维成本      |
| Flux CD             | Kubernetes Native、Controller 模块化 | 需要结合组织需求建设管理体验  |

选择 Argo CD 并不代表 Flux CD 无法满足需求。

本题选择 Argo CD 的主要原因是企业需要统一的多应用管理、发布可视化和 AppProject 治理模型。

## **5.2 Helm 与 Kustomize**

### **Helm**

Helm 适合通过模板管理大量结构相似的应用。

例如 120 个微服务大部分具有相同的：

- Deployment。
- Service。
- HPA。
- ResourceQuota 约束。
- Observability 配置。

可以建立 Standard Service Chart。

### **Kustomize**

Kustomize 通过 Base 和 Overlay 对 Kubernetes YAML 进行组合和修改。

它适合已有 Manifest，并且不同环境之间主要存在局部配置差异的场景。

| 维度           | Helm    | Kustomize    |
| ------------ | ------- | ------------ |
| 参数化模板        | 强       | 不以模板语言为核心    |
| 环境差异         | Values  | Overlay      |
| 通用应用模板       | 适合      | 可以实现         |
| Manifest 可读性 | 渲染前可能复杂 | 通常更接近原生 YAML |
| 复杂条件逻辑       | 支持      | 相对有限         |

本题选择 Helm 作为标准应用模板机制。

需要防止 Standard Chart 演变成包含数百个参数的复杂框架。

平台应提供清晰的扩展机制，而不是要求所有应用使用完全相同的资源模型。

## **5.3 集中式与分布式 Argo CD**

### **集中式**

```plaintext
Central Argo CD
      |
      +--> DEV Cluster
      +--> TEST Cluster
      +--> PROD Region A
      +--> PROD Region B
```

优点：

- 管理简单。
- 统一 UI。
- 减少控制面数量。

缺点：

- 集中式权限风险。
- 网络依赖复杂。
- 控制面故障影响多个环境。
- 被入侵后的潜在影响范围较大。

### **分布式**

```plaintext
Non-production Argo CD --> Non-production EKS

Region A Argo CD -------> Production EKS A

Region B Argo CD -------> Production EKS B
```

优点：

- 生产与非生产信任边界分离。
- Region 之间故障隔离。
- 减少跨 Region 集群凭证依赖。

缺点：

- 更多控制面需要升级和维护。
- 配置一致性管理更复杂。
- 需要额外的全局发布状态聚合。

本题选择分布式方案，因为安全隔离和区域故障边界比统一控制面带来的管理便利更重要。

## **5.4 为什么不允许 CI 直接修改生产环境配置？**

这里必须区分：

- CI 提出生产变更。
- CI 批准生产变更。
- CI 执行生产部署。

CI 可以自动生成 Promotion Pull Request。

但是 CI 不应该能够：

- 绕过 Branch Protection。
- 批准自己的生产变更。
- 直接修改受保护的生产分支。
- 使用长期 Kubernetes Credential 执行生产部署。

否则，即使采用 Pull-based GitOps，攻击者仍然可以通过修改 Git 中的生产期望状态控制生产环境。

**GitOps 改变了攻击路径，但不会自动消除攻击路径。**

## **5.5 为什么自动回滚不能适用于所有应用？**

假设 Version 1 使用数据库字段：

```plaintext
customer_name
```

Version 2 将其删除并改为：

```plaintext
first_name
last_name
```

如果 Version 2 已经执行破坏性 Schema Migration，那么即使将应用镜像恢复到 Version 1，旧版本也可能无法正常访问数据库。

因此需要采用 Expand-Contract Migration。

```plaintext
Phase 1: Expand
增加新字段，保留旧字段。

Phase 2: Migrate
迁移历史数据，应用兼容新旧字段。

Phase 3: Switch
新版本切换到新字段。

Phase 4: Contract
确认旧版本不再需要后，删除旧字段。
```

通用自动回滚主要针对：

- 无状态应用镜像。
- 可逆配置。
- 流量路由。

数据库、外部系统副作用和业务数据需要独立的恢复设计。

# **第六阶段：详细技术实现方案**

以下配置均为教学示例，用于解释关键机制，并非完整、已经部署验证的生产配置。不包含 Shell、Python 或其他执行脚本。

## **6.1 CI Pipeline 的阶段设计**

| Stage            | 输入             | 输出                   | 失败处理    |
| ---------------- | -------------- | -------------------- | ------- |
| Checkout         | Git Commit     | Source Code          | 终止      |
| Build            | Source Code    | Application Binary   | 终止      |
| Unit Test        | Application    | Test Result          | 终止      |
| Integration Test | Application    | Test Result          | 终止      |
| Container Build  | Binary         | Container Image      | 终止      |
| Security Scan    | Image          | Vulnerability Report | 根据策略阻止  |
| SBOM Generation  | Image          | Dependency Inventory | 终止或人工处理 |
| Signing          | Image Digest   | Signature            | 终止      |
| Publish          | Verified Image | ECR Artifact         | 终止      |
| Promotion        | Image Digest   | GitOps PR            | 重试或人工处理 |

CI 完成后输出一个明确的 Release Artifact Record。

例如：

```yaml
application: order-service
releaseVersion: "1.8.0"

source:
  repository: order-service
  commit: a1b2c3d4

artifact:
  repository: registry.example.com/order-service
  digest: sha256:example-digest

verification:
  unitTests: passed
  integrationTests: passed
  securityPolicy: passed
  sbomGenerated: true
  signatureVerified: true
```

这个记录需要与实际构建证明、签名和审计记录关联，而不是单纯依赖可以任意修改的 YAML 字段。

## **6.2 Standard Helm Chart**

平台团队提供 Standard Service Chart。

```plaintext
standard-service/
    Chart.yaml
    values.yaml
    templates/
        deployment.yaml
        service.yaml
        hpa.yaml
        serviceaccount.yaml
        pdb.yaml
        networkpolicy.yaml
```

应用团队主要维护 Values。

```yaml
application:
  name: order-service

image:
  repository: registry.example.com/order-service
  digest: sha256:example-digest

replicaCount: 3

resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: "1"
    memory: 1Gi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70

service:
  port: 8080
```

Helm Template 中的镜像定义：

```yaml
image: "{{ .Values.image.repository }}@{{ .Values.image.digest }}"
```

渲染后，Kubernetes 使用具体 Digest。

标准 Chart 本身也需要版本控制和兼容性管理。

如果平台团队修改 Chart，导致 120 个应用同时发生非预期变化，那么 Standard Chart 将成为新的集中式风险来源。

因此 Chart 升级也应该分批晋级。

## **6.3 Argo CD Application**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service-prod-region-a
  namespace: argocd
spec:
  project: team-a-production

  source:
    repoURL: https://github.com/example/gitops-platform.git
    targetRevision: main
    path: charts/standard-service
    helm:
      valueFiles:
        - ../../applications/order-service/prod/region-a/values.yaml

  destination:
    server: https://kubernetes.default.svc
    namespace: team-a-prod

  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - PruneLast=true
```

### **关键字段解释**

| 字段             | 作用                     |
| -------------- | ---------------------- |
| project        | 确定 Application 的治理范围   |
| repoURL        | Desired State 的 Git 来源 |
| targetRevision | 跟踪的分支、Tag 或 Commit     |
| path           | Manifest 或 Chart 所在位置  |
| destination    | 目标集群和 Namespace        |
| automated      | 自动同步                   |
| prune          | 删除 Git 中已不存在的受管资源      |
| selfHeal       | 修复非预期资源漂移              |
| allowEmpty     | 控制是否允许同步到空资源集合         |
| PruneLast      | 将 Prune 放到同步过程的后续阶段    |

生产环境采用自动同步的前提，是生产 Git 路径已经受到严格审批保护。

也就是说，生产批准发生在 Git Promotion 阶段，而不是每次都需要工程师登录 Argo CD 点击 Sync。

### **Prune 的风险**

如果工程师误删除 Git 中的资源，自动 Prune 可能删除 Kubernetes 中对应的资源。

对于以下资源需要更严格的保护：

- Namespace。
- PersistentVolumeClaim。
- 关键 Custom Resource Definition。
- 重要平台组件。

可以采用独立生命周期管理、删除确认、Admission Policy 等机制。

## **6.4 AppProject 与团队隔离**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: team-a-production
  namespace: argocd
spec:
  sourceRepos:
    - https://github.com/example/gitops-platform.git

  destinations:
    - namespace: team-a-prod
      server: https://kubernetes.default.svc

  clusterResourceWhitelist: []

  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
    - group: ""
      kind: ConfigMap
    - group: autoscaling
      kind: HorizontalPodAutoscaler
    - group: policy
      kind: PodDisruptionBudget
    - group: argoproj.io
      kind: Rollout
    - group: argoproj.io
      kind: AnalysisTemplate
```

AppProject 可以限制：

- 允许使用哪些 Git Repository。
- 可以部署到哪些 Namespace。
- 可以创建哪些资源类型。

但是 AppProject 不能替代：

- Kubernetes RBAC。
- Git Repository 的目录审批规则。
- Admission Policy。
- NetworkPolicy。

特别是多个团队共享一个 GitOps Repository 时，`sourceRepos` 本身并不能限制团队只引用自己的目录。

因此还需要 Git 变更校验及 Application 定义管理权限。

## **6.5 ApplicationSet**

当 Application 数量达到 600 个时，手动维护 600 份 Application YAML 会产生大量重复配置。

ApplicationSet 可以根据输入数据和模板生成 Application。

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: production-services
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - application: order-service
            namespace: team-a-prod
            project: team-a-production
          - application: payment-service
            namespace: team-b-prod
            project: team-b-production

  template:
    metadata:
      name: "{{application}}-prod-region-a"

    spec:
      project: "{{project}}"

      source:
        repoURL: https://github.com/example/gitops-platform.git
        targetRevision: main
        path: charts/standard-service
        helm:
          valueFiles:
            - "../../applications/{{application}}/prod/region-a/values.yaml"

      destination:
        server: https://kubernetes.default.svc
        namespace: "{{namespace}}"

      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

ApplicationSet 解决的是 Application 生命周期管理和规模化配置问题。

但如果 Generator 的输入被恶意修改，可能批量生成错误 Application。

因此 ApplicationSet 本身应由平台团队管理，应用团队不能任意指定目标 Project 和 Cluster。

## **6.6 HPA 与 GitOps Controller 的冲突**

假设 Git 中声明：

```yaml
spec:
  replicas: 3
```

业务流量增加后，HPA 将 Replica 数量调整为 10。

如果 Argo CD 将这个变化视为 Drift 并恢复为 3，就可能形成如下循环：

```plaintext
HPA:      replicas = 10
Argo CD:  replicas = 3
HPA:      replicas = 10
Argo CD:  replicas = 3
```

这就是 Controller Ownership Conflict。

一种解决方案是在启用 HPA 时，不在 Helm Chart 中持续声明 `spec.replicas`。

另一种方案是针对该字段配置忽略差异：

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas

  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true
```

需要理解：

`ignoreDifferences` 主要影响差异比较，而 `RespectIgnoreDifferences=true` 使相关忽略规则也参与同步行为。

初次创建资源等情况仍需要单独考虑。

更通用的架构原则是：

**一个动态字段应该具有明确的控制器所有权，避免多个 Controller 持续争夺该字段。**

## **6.7 Argo Rollouts Canary Deployment**

对于需要渐进式发布的应用，使用 Rollout 替代普通 Deployment。

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: order-service
spec:
  replicas: 10

  selector:
    matchLabels:
      app: order-service

  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: registry.example.com/order-service@sha256:example
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080

  strategy:
    canary:
      stableService: order-service-stable
      canaryService: order-service-canary

      trafficRouting:
        istio:
          virtualService:
            name: order-service
            routes:
              - primary

      steps:
        - setWeight: 5
        - pause:
            duration: 5m

        - analysis:
            templates:
              - templateName: order-service-health

        - setWeight: 20
        - pause:
            duration: 5m

        - analysis:
            templates:
              - templateName: order-service-health

        - setWeight: 50
        - pause:
            duration: 10m

        - analysis:
            templates:
              - templateName: order-service-health

        - setWeight: 100
```

该示例需要配套 Stable Service、Canary Service、Istio VirtualService 以及 AnalysisTemplate。

### **Argo CD 与 Argo Rollouts 的责任划分**

```plaintext
Git
 |
 v
Argo CD
 |
 | Apply Rollout Desired State
 v
Argo Rollouts Controller
 |
 +--> Stable ReplicaSet
 |
 +--> Canary ReplicaSet
 |
 +--> Traffic Routing
 |
 +--> AnalysisRun
```

Argo CD 负责同步 Rollout Resource。

Argo Rollouts 负责执行具体的发布步骤。

不能让 Argo CD 在每次同步时覆盖 Argo Rollouts 正在动态管理的 Service Selector 或流量权重。

应针对这些字段建立精确的 Ownership 和 Diff Ignore 规则。

## **6.8 Automated Canary Analysis**

假设业务要求：

- HTTP 5xx Error Rate 不超过 1%。
- P99 Latency 不超过 300ms。
- 新版本不能显著劣于 Stable Version。
- 必须拥有足够的请求样本。
- 无监控数据不能视为成功。

### **为什么不能只检查 Error Rate？**

假设 Canary 只有 10 个请求，全部成功。

```plaintext
Error Rate = 0%
```

这并不能证明新版本稳定。

再假设 Canary 收到 10,000 个请求，其中 50 个失败：

```plaintext
Error Rate = 0.5%
```

第二种情况虽然存在失败请求，却提供了更多统计证据。

因此发布判断需要同时考虑：

- Error Rate。
- Request Volume。
- Latency。
- Stable Baseline。
- Observation Window。
- Business Metrics。

### **Prometheus 指标计算**

Canary Error Rate：

```promql
sum(
  rate(http_requests_total{
    app="order-service",
    release_track="canary",
    status=~"5.."
  }[5m])
)
/
sum(
  rate(http_requests_total{
    app="order-service",
    release_track="canary"
  }[5m])
)
```

Canary P99 Latency：

```promql
histogram_quantile(
  0.99,
  sum by (le) (
    rate(http_request_duration_seconds_bucket{
      app="order-service",
      release_track="canary"
    }[5m])
  )
)
```

这些指标名称和标签需要与实际应用或 Service Mesh 的监控数据一致。

### **发布决策示例**

| Canary 指标       | Stable 指标 | 决策         |
| --------------- | --------- | ---------- |
| Error Rate 0.2% | 0.1%      | 结合其他指标继续分析 |
| Error Rate 4%   | 0.1%      | 终止发布       |
| P99 800ms       | 180ms     | 终止发布       |
| 请求量不足           | 正常        | 延长观察       |
| Prometheus 不可用  | 未知        | 暂停晋级       |
| 业务成功率明显下降       | 正常        | 终止发布       |

这里不能把所有失败都归因于新版本。

如果 Stable 和 Canary 同时出现错误率增加，可能是数据库、外部依赖或者整个 Region 的故障。

此时应暂停发布并进入故障诊断，而不是机械地认为回滚必然有效。

## **6.9 Software Supply Chain Security**

完整的供应链安全链路：

```plaintext
Source Code
    |
    v
Trusted Build Environment
    |
    +--> Dependency Scan
    +--> Unit / Integration Test
    +--> SBOM
    +--> Build Provenance
    |
    v
Container Image Digest
    |
    v
Image Signature
    |
    v
Container Registry
    |
    v
Approved GitOps Configuration
    |
    v
Kubernetes Admission Verification
    |
    v
Running Workload
```

### **SBOM**

Software Bill of Materials 用于记录软件包含的组件和依赖。

例如：

- Java Dependency。
- Python Package。
- Operating System Package。
- Base Image Component。

SBOM 可以帮助企业在新漏洞出现时判断哪些应用受到影响。

### **Image Signature**

镜像签名用于验证：

- 镜像是否由可信身份签署。
- 签名是否对应当前 Image Digest。
- 镜像内容是否与签名对象一致。

但签名不等于安全扫描。

可信 CI 系统也可能构建出具有漏洞的镜像。

### **Build Provenance**

Provenance 用于描述：

- 镜像来自哪个源代码仓库。
- 对应哪个 Git Commit。
- 由哪个构建系统生成。
- 使用了什么构建过程。

三者的区别：

| 机制         | 回答的问题         |
| ---------- | ------------- |
| SBOM       | 镜像包含什么？       |
| Signature  | 谁签署了这个镜像？     |
| Provenance | 这个镜像是怎样构建出来的？ |

## **6.10 Kubernetes Admission Policy**

Kubernetes API 请求进入系统时，大致经过：

```plaintext
API Request
    |
    v
Authentication
    |
    v
Authorization
    |
    v
Mutating Admission
    |
    v
Validating Admission
    |
    v
Resource Persistence
```

即使某个 GitOps Controller 具有创建 Pod 的权限，Admission Policy 仍然可以拒绝不符合安全要求的资源。

本题通过 Kyverno 实现以下策略：

| Policy                        | 目标                        |
| ----------------------------- | ------------------------- |
| Allowed Registry              | 只允许可信 Registry            |
| Immutable Image               | 生产镜像必须使用 Digest           |
| Verify Image Signature        | 验证可信签名                    |
| Verify Attestation            | 验证必要的构建证明                 |
| Disallow Privileged Container | 禁止非授权特权容器                 |
| Resource Requirements         | 要求 CPU 和 Memory Requests  |
| Restricted Host Access        | 限制 HostPath、HostNetwork 等 |
| Non-root Execution            | 标准应用不得以 root 运行           |

例如，生产环境收到一个未经签名的镜像部署请求。

```plaintext
Argo CD
   |
   v
Kubernetes API
   |
   v
Kyverno Verification
   |
   +--> Signature Invalid
   |
   v
Request Rejected
```

Argo CD 随后会显示同步失败。

这不是 GitOps 平台故障，而是安全控制按照设计正常工作。

### **Admission Controller 的可用性风险**

如果 Admission Webhook 不可用：

- Fail-open 可能允许不安全资源进入集群。
- Fail-closed 可能阻止合法部署及 Pod 创建。

生产安全策略应明确选择 Failure Policy，并为关键 Webhook 提供高可用部署。

尤其需要测试 Webhook 故障是否影响已有应用的 Pod Replacement。

## **6.11 Secret Management**

不允许将以下内容以明文形式存入 Git：

- Database Password。
- API Key。
- OAuth Client Secret。
- Private Key。
- Access Token。

采用：

```plaintext
AWS Secrets Manager
        ^
        |
        | Authorized AWS Identity
        |
External Secrets Operator
        |
        v
Kubernetes Secret
        |
        v
Application Pod
```

ExternalSecret 示例：

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: order-service-database
  namespace: team-a-prod
spec:
  refreshInterval: 5m

  secretStoreRef:
    name: team-a-secret-store
    kind: SecretStore

  target:
    name: order-service-database
    creationPolicy: Owner

  data:
    - secretKey: password
      remoteRef:
        key: production/order-service/database
        property: password
```

Git 中保存的是 Secret Reference，而不是 Secret Value。

External Secrets Operator 使用受限 AWS Identity 读取对应 Secret。

需要进一步注意：

Kubernetes Secret 的 Base64 编码并不是加密。

还必须控制：

- Kubernetes Secret 读取权限。
- 静态数据加密。
- Secret Rotation。
- 应用日志中的敏感数据。
- Pod 内 Secret 暴露范围。

如果 Secret 通过环境变量注入，Secret 更新后，已经运行的进程通常不会自动获得新的环境变量。

因此 Secret Rotation 还需要设计应用重新加载或安全重启机制。

## **6.12 Break-glass 紧急操作**

假设生产环境发生严重故障，而正常 GitOps 审批流程需要 15 分钟。

SRE 必须立即修改某项配置。

如果 Argo CD 启用了 Self-heal，紧急修改可能很快被恢复。

因此需要建立明确的 Break-glass 流程：

```plaintext
Incident Declared
      |
      v
Emergency Authorization
      |
      v
Suspend Relevant Automated Reconciliation
      |
      v
Apply Emergency Change
      |
      v
Verify Service Recovery
      |
      v
Record Change in Git
      |
      v
Re-enable Reconciliation
      |
      v
Incident Review
```

关键要求：

- 临时授权。
- 明确操作范围。
- 记录操作人员及原因。
- 自动修复暂停具有时限。
- 恢复后必须重新建立 Git 与实际状态的一致性。

如果 Application 由 ApplicationSet 管理，暂停同步时还必须考虑 ApplicationSet 是否会重新覆盖 Application 的同步策略。

## **6.13 自动回滚与 Git Desired State 的一致性**

这是本题最容易被忽略的问题之一。

假设 Git 已经批准 Version 2。

```plaintext
Git Desired State: Version 2
Stable Version:    Version 1
Canary Version:    Version 2
```

Argo Rollouts 检测到 Version 2 错误率过高，终止 Canary 并将流量恢复到 Version 1。

此时：

```plaintext
Git Desired State: Version 2
Serving Traffic:   Version 1
Release Status:    Aborted
```

业务流量已经恢复，但 Git 中的期望版本仍然是 Version 2。

因此需要区分两个阶段。

### **阶段一：Operational Recovery**

Argo Rollouts 停止失败发布，将流量恢复到 Stable Version。

目标是快速恢复服务。

### **阶段二：Desired State Recovery**

由受控的 Release Management 流程：

- 创建 Revert Pull Request。
- 将失败 Release 标记为不可晋级。
- 恢复 Git 中的旧 Image Digest。
- 完成必要的审批。
- 重新验证 Git 与运行状态。

不能简单执行一次 `kubectl rollout undo`，然后假设问题已经永久解决。

如果 Git 中仍然要求失败版本，后续 Reconciliation 仍可能重新应用相应配置。

## **6.14 Disaster Recovery 设计**

交付平台恢复需要区分不同类型的数据。

| 数据或状态                             | 恢复来源                   |
| --------------------------------- | ---------------------- |
| Application Source Code           | Git Repository         |
| Deployment Desired State          | GitOps Repository      |
| Container Image                   | ECR 及跨区域镜像复制           |
| Image Signature / Attestation     | Registry 或证明存储系统       |
| Argo CD Application               | Git 中的声明式配置            |
| AppProject                        | Git 中的平台配置             |
| Secret Value                      | AWS Secrets Manager    |
| Kubernetes Cluster Infrastructure | Infrastructure as Code |
| Application Business Data         | 独立数据库备份与容灾系统           |
| Release Audit Record              | 独立审计及日志存储              |

### **GitOps 不等于 Backup**

Git 中保存的是系统期望状态。

它通常不保存：

- PostgreSQL 中的业务数据。
- PersistentVolume 中的文件。
- Kafka 中的消息。
- 当前运行时 Session。
- 所有动态生成的 Kubernetes Secret。

因此，仅凭 Git Repository 不能恢复整个业务系统。

### **Region A 故障**

```plaintext
Region A unavailable
        |
        v
Global Traffic Routing
        |
        v
Region B continues serving
        |
        v
Region A infrastructure recovery
        |
        v
Bootstrap GitOps Controller
        |
        v
Reconcile applications from Git
        |
        v
Restore dependent data and secrets
        |
        v
Verify health
        |
        v
Gradually restore traffic
```

本题的 30 分钟 RTO 针对交付控制面恢复，不代表可以保证在 30 分钟内从零重建整个 EKS Region 及全部业务数据。

如果业务要求整个 Region 在 30 分钟内完成恢复，通常需要预先准备基础设施和数据复制，而不能只依赖灾难发生后重新创建资源。

# **第七阶段：测试与可量化验收**

## **7.1 验收测试矩阵**

| 测试编号 | 验证内容                     | 对应需求        |
| ---- | ------------------------ | ----------- |
| T01  | Build Once, Promote Many | R04         |
| T02  | 20 个应用并发部署               | R01、R02、R03 |
| T03  | Configuration Drift      | R05、R06     |
| T04  | Canary 自动终止              | R07、R14     |
| T05  | CI 权限隔离                  | R08         |
| T06  | 未签名镜像阻止                  | R10         |
| T07  | 跨团队权限隔离                  | R13         |
| T08  | Git 不可用                  | R11         |
| T09  | Argo CD 故障               | R11         |
| T10  | Region 故障及恢复             | R12         |
| T11  | 发布审计追溯                   | R09         |
| T12  | 应用自助接入                   | R15         |
| T13  | HPA 与 GitOps 共存          | R05、R06     |
| T14  | Secret Rotation          | 安全约束        |
| T15  | Break-glass 恢复           | 运维约束        |

## **7.2 实验一：构建产物一致性**

### **测试目标**

证明不同环境使用的是同一个经过验证的构建产物。

### **测试步骤**

1. 提交 Order Service 的新版本。
2. 由 CI 构建并发布镜像。
3. 记录 Image Digest。
4. 晋级至 DEV。
5. 晋级至 TEST。
6. 晋级至 STAGING。
7. 晋级至两个 PROD Region。
8. 检查各环境的 Workload Spec 和实际运行镜像标识。

### **验收标准**

```plaintext
DEV             = Digest A
TEST            = Digest A
STAGING         = Digest A
PROD Region A   = Digest A
PROD Region B   = Digest A
```

同时验证整个 Promotion 过程没有重新构建镜像。

对于 Multi-platform Image，还需要正确区分 Image Index Digest 与具体平台 Manifest Digest，不能因为二者字符串不同就直接判定构建产物不一致。

## **7.3 实验二：并发部署能力**

### **测试条件**

| 参数                      | 数值      |
| ----------------------- | ------- |
| 受管 Application          | 600     |
| 受管 Kubernetes Resource  | 约 9,000 |
| 同时发布应用                  | 20      |
| 单应用正常副本                 | 10      |
| Rolling Update maxSurge | 25%     |
| 测试持续时间                  | 60 分钟   |

### **观测指标**

- Git Change Detection Latency。
- Manifest Generation Duration。
- Reconciliation Queue Length。
- Kubernetes API Request Latency。
- API Throttling。
- Pod Scheduling Latency。
- Image Pull Duration。
- Application Readiness Duration。
- Deployment End-to-End Duration。

### **验收标准**

95% 的标准应用在生产批准后 10 分钟内达到健康状态。

测试过程中不得出现：

- 持续增长的 Reconciliation Queue。
- 大量无法调度的 Pod。
- 持续性 Kubernetes API Throttling。
- 其他团队应用受到明显影响。
- 非预期资源删除。

对于 Canary 应用，应使用独立的发布耗时指标，因为其观察窗口本身可能超过 10 分钟。

## **7.4 实验三：Configuration Drift**

### **测试场景**

通过授权测试身份，将某个受管 Deployment 的 Image 修改为非期望版本。

### **预期过程**

```plaintext
T0: Drift introduced
T1: Drift detected
T2: Reconciliation initiated
T3: Desired configuration restored
T4: Application healthy
```

### **验收指标**

\\[ DetectionLatency = T1-T0 \\]

\\[ RepairLatency = T3-T0 \\]

要求：

- 95% 的受管资源漂移在 60 秒内被检测。
- 可自动修复的漂移在 5 分钟内恢复。
- Drift 事件具有审计记录。

需要测试多次，而不是只选择一次成功结果。

还应测试 Git 不可用、Kubernetes API 延迟以及 Controller 高负载情况下的表现。

默认安装 Argo CD 不代表天然满足 60 秒检测目标，需要根据 Watch、Cache、Reconciliation 和队列行为实际验证。

## **7.5 实验四：Canary 发布失败**

### **初始状态**

| 指标          | Stable Version | Canary Version |
| ----------- | -------------- | -------------- |
| 流量比例        | 95%            | 5%             |
| Error Rate  | 0.1%           | 8%             |
| P99 Latency | 180ms          | 900ms          |

假设新版本存在能够被监控指标发现的应用故障。

### **预期结果**

```plaintext
Canary Analysis
       |
       v
Health Threshold Violated
       |
       v
Rollout Aborted
       |
       v
Traffic Restored to Stable
       |
       v
Failed Release Recorded
       |
       v
Git Desired State Recovered
```

### **验收标准**

- Canary 不得继续晋级至 20% 流量。
- 自动终止条件触发后，5 分钟内恢复旧版本服务能力。
- Stable Version 能够承担恢复后的流量。
- 失败 Release 不得继续晋级到 Region B。
- Git 中的失败版本得到受控处理。
- 产生完整发布及故障审计记录。

还必须单独记录从故障开始到故障被检测的时间。

否则即使回滚只需要 1 分钟，但检测耗时 30 分钟，整体故障恢复能力仍然不足。

## **7.6 实验五：供应链安全验证**

| 测试场景              | 预期结果     |
| ----------------- | -------- |
| 使用可信镜像及合法签名       | 允许部署     |
| 使用未签名镜像           | 拒绝部署     |
| 使用非可信签名身份         | 拒绝部署     |
| 使用非授权 Registry    | 拒绝部署     |
| 使用可变 Tag          | 根据生产策略拒绝 |
| 缺少必要 Provenance   | 拒绝部署     |
| 使用具有严重漏洞且无批准例外的镜像 | 拒绝晋级或准入  |
| 使用合法镜像但要求特权容器     | 拒绝部署     |

重点是验证攻击者绕过 CI 后，Kubernetes Admission 层仍然能够阻止违规资源。

## **7.7 实验六：Git Repository 不可用**

### **故障注入**

使 Argo CD 无法访问 Git Repository。

### **预期结果**

| 功能                         | 预期行为       |
| -------------------------- | ---------- |
| 已运行应用                      | 继续运行       |
| Kubernetes Service         | 继续工作       |
| HPA                        | 继续工作       |
| Kubernetes Pod Replacement | 在依赖可用时继续工作 |
| 新版本晋级                      | 暂停或失败      |
| GitOps 状态                  | 显示错误或状态未知  |
| 依赖 Git 最新内容的同步             | 无法保证执行     |

Git 不可用不应该直接导致现有应用停止。

但如果同时发生镜像 Registry、Secret Store 或 Admission Controller 故障，Pod Replacement 仍可能受到影响。

因此必须验证组合故障，而不是只验证 Git 故障。

## **7.8 实验七：Argo CD Controller 故障**

### **故障注入**

终止负责 Application Reconciliation 的 Controller 实例。

### **验收目标**

- 已运行应用不受直接影响。
- Kubernetes 原生 Controller 继续工作。
- GitOps 控制面能够恢复。
- 未完成同步可以重新比较并继续收敛。
- 不产生非预期重复业务副作用。

需要特别测试使用 Kubernetes Job 或 Sync Hook 执行数据库迁移的应用。

Reconciliation 的重复执行并不自动保证所有外部副作用具有幂等性。

## **7.9 实验八：HPA 与 GitOps 共存**

初始状态：

```plaintext
Minimum Replicas: 3
Actual Replicas:  3
```

增加业务流量，触发 HPA 扩容至 10 个副本。

预期结果：

```plaintext
HPA Desired Replicas: 10
Actual Replicas:      10
Argo CD Sync Status:  Synced
```

随后触发一次新的 GitOps 同步。

验证 Argo CD 不会错误地将副本数量恢复为 3。

减少流量后，HPA 应按照自身策略逐步缩容。

## **7.10 实验九：跨团队权限隔离**

假设 Team A 尝试：

- 将应用部署到 Team B Namespace。
- 修改 Team B 的生产 Secret。
- 创建 ClusterRoleBinding。
- 使用未授权的 ServiceAccount。
- 修改其他团队的 GitOps 配置。

验收要求：

这些操作应分别被 Git Governance、AppProject、Kubernetes RBAC 或 Admission Policy 阻止。

测试不能只验证 UI 中没有相应按钮。

必须验证底层 API 请求也无法绕过限制。

## **7.11 实验十：发布审计**

随机选择一个生产环境中的 Pod。

要求审计人员能够追溯：

```plaintext
Running Pod
    |
    v
Workload / Rollout
    |
    v
Image Digest
    |
    v
Registry Artifact
    |
    v
Image Signature / Provenance
    |
    v
CI Build Record
    |
    v
Source Git Commit
```

同时能够找到：

```plaintext
Production Deployment
    |
    v
GitOps Commit
    |
    v
Promotion Pull Request
    |
    v
Approver Identity
    |
    v
Sync Operation
    |
    v
Canary Analysis Result
```

验收目标是所有生产 Release 都具有完整记录。

不能只证明某一个应用的某一次部署可以追溯。

## **7.12 实验十一：交付平台 Disaster Recovery**

### **测试场景**

模拟 Region A 的 GitOps 控制面完全丢失。

### **恢复步骤**

1. 恢复必要的基础设施。
2. 恢复 Argo CD。
3. 恢复 Git Repository 访问身份。
4. 从 Git 恢复 AppProject 和 ApplicationSet。
5. 恢复 Application。
6. 验证 Registry、Secret Store 和 Kubernetes API 访问。
7. 执行 Reconciliation。
8. 验证可以继续正常发布。

### **验收标准**

- 交付控制面 RTO 不超过 30 分钟。
- 必须持久化的交付状态 RPO 不超过 5 分钟。
- 已批准的生产版本能够重新确定。
- 不发生未经批准的版本晋级。
- 审计记录的恢复满足独立的数据保留要求。

## **7.13 平台运行指标与 DORA Metrics**

持续交付平台不仅需要监控 Kubernetes，还需要监控软件交付效率。

四项经典 DORA Metrics：

| 指标                              | 含义               |
| ------------------------------- | ---------------- |
| Deployment Frequency            | 生产部署频率           |
| Lead Time for Changes           | 从代码变更到生产交付的时间    |
| Change Failure Rate             | 导致生产故障或需要补救的变更比例 |
| Failed Deployment Recovery Time | 从失败部署中恢复所需的时间    |

例如：

一个团队一个月进行了 200 次生产部署，其中 10 次导致需要立即修复或回滚的生产问题。

\\[ ChangeFailureRate = \frac{10}{200}\times100\\%=5\\% \\]

但必须统一统计口径。

一次 Release 部署到两个 Region，不能在不同报表中随意统计为一次或者两次。

同时，不应该通过拆分无意义部署或者隐藏失败发布来人为改善 DORA Metrics。

# **第八阶段：架构面试答辩**

## **8.1 完整架构面试题**

现在假设你是一名 Solution Architect。

一家拥有 200 名工程师、20 个开发团队和 120 个微服务的企业，希望建立基于 Kubernetes 和 GitOps 的统一持续交付平台。

该平台需要满足：

- 每日支持 200 次生产发布。
- 支持 20 个应用并发部署。
- 两个生产 Region。
- 环境之间使用相同构建产物。
- 生产环境安全审批。
- 持续 Configuration Drift Detection。
- Canary Deployment。
- 自动故障恢复。
- 软件供应链安全。
- 多团队权限隔离。
- 完整审计。
- 交付控制面灾难恢复。

请独立完成：

1. 需求澄清。
2. 架构不变量定义。
3. 整体架构设计。
4. Git Repository 结构设计。
5. CI/CD 责任划分。
6. Kubernetes Cluster 拓扑设计。
7. 安全和权限模型。
8. Progressive Delivery 设计。
9. 容量计算。
10. 故障恢复设计。
11. 测试与验收标准。
12. 技术选型及替代方案论证。

## **8.2 面试官追问一：为什么 GitOps 比传统 CI/CD 更可靠？**

### **不充分的回答**

因为 Argo CD 可以自动部署 Kubernetes 应用。

### **达标回答**

GitOps 将部署从一次性的命令执行，转变为持续的 Desired State Reconciliation。

传统 Push-based Pipeline 即使执行成功，也不能天然保证未来的集群状态仍然与当时的部署配置一致。

GitOps 通过版本化的期望状态、持续差异检测和自动收敛，使部署状态更加可追溯和可恢复。

但是可靠性仍然取决于 Git Governance、Controller 可用性、权限管理及应用自身健康。

GitOps 不会自动解决错误配置或者业务逻辑错误。

## **8.3 面试官追问二：Argo CD 显示 Synced，为什么应用仍然无法使用？**

因为 Synced 表示受管资源配置与期望状态一致。

它不代表：

- Pod 已经 Ready。
- 数据库连接正常。
- 外部依赖可用。
- 业务逻辑正确。
- 应用性能满足 SLO。

需要结合 Kubernetes Health、Application Metrics、Business Metrics 和发布分析判断。

## **8.4 面试官追问三：如果 Git 中提交了错误配置，Self-heal 会发生什么？**

Self-heal 可能持续将系统恢复到错误的 Desired State。

因此 Self-heal 解决的是状态一致性，而不是配置正确性。

必须在 GitOps 前后建立多层保护：

- Pull Request Review。
- Manifest Validation。
- Policy Validation。
- Admission Control。
- Progressive Delivery。
- Runtime Health Analysis。

## **8.5 面试官追问四：为什么不能使用 latest Tag？**

因为 Tag 可能被重新指向不同镜像。

即使 Git 配置没有发生变化，不同时间部署的应用也可能运行不同的软件内容。

Digest 提供确定的内容引用，可以支持精确晋级、签名验证和回滚。

## **8.6 面试官追问五：Argo CD 是否应该拥有 Cluster Admin 权限？**

不应该默认赋予所有 Argo CD 组件无限制的 Cluster Admin 权限。

应根据部署范围采用 Least Privilege：

- 限制目标 Namespace。
- 限制允许管理的资源类型。
- 分离平台资源与应用资源管理权限。
- 使用 AppProject。
- 使用 Kubernetes RBAC。
- 使用 Admission Policy。

部分负责管理集群级平台组件的控制面确实需要更广泛权限，但应与普通应用交付权限分离。

## **8.7 面试官追问六：如果 Argo CD 被入侵怎么办？**

GitOps Controller 本身属于高价值攻击目标。

应通过以下架构降低 Blast Radius：

- 生产与非生产控制面分离。
- Region 控制面分离。
- 最小权限。
- 独立 Admission Policy。
- 短期身份凭证。
- 网络访问限制。
- 审计日志。
- 控制面镜像签名及升级管理。

即使攻击者获得 Argo CD 的部分部署权限，也不应该能够轻易绕过镜像签名、资源安全策略和其他信任边界。

## **8.8 面试官追问七：为什么 Canary 使用 5% 流量，不代表只需要 5% Pod？**

流量比例与 Pod 比例不是同一个概念。

如果使用支持权重路由的 Service Mesh，可以独立控制：

- Canary Pod 数量。
- Canary Traffic Weight。

例如两个 Canary Pod 可以接收 5% 流量。

如果没有独立流量控制机制，而只是通过普通 Service 将请求分发到所有 Pod，那么流量比例通常只能通过 Pod 数量近似控制。

同时还需要考虑连接复用、长连接、Session Affinity 和不同 Pod 的处理能力。

## **8.9 面试官追问八：Canary 只有 5% 流量，错误率为零，是否可以晋级？**

不能仅凭零错误率决定晋级。

需要确认：

- 请求样本数量是否足够。
- 观察窗口是否足够。
- 是否覆盖关键业务操作。
- P99 Latency 是否正常。
- 是否存在低频错误。
- 是否存在延迟出现的内存泄漏。
- Stable Version 是否正常。

低流量服务可能需要延长观察时间或增加合成测试。

## **8.10 面试官追问九：如果两个 Controller 修改同一个字段怎么办？**

首先明确字段所有权。

例如：

| 字段                    | Owner                     |
| --------------------- | ------------------------- |
| Application Image     | GitOps                    |
| HPA Replica Count     | HPA                       |
| Canary Traffic Weight | Argo Rollouts             |
| Pod Status            | Kubernetes                |
| Secret Value          | External Secrets Operator |

通过模板设计、字段管理及精确的差异忽略策略避免持续冲突。

不能简单关闭整个 Application 的 Drift Detection，因为这会丢失其他重要字段的治理能力。

## **8.11 面试官追问十：为什么不能直接回滚数据库？**

因为数据库变更可能具有不可逆副作用。

例如：

- 删除字段。
- 删除数据。
- 修改数据格式。
- 执行不可逆迁移。
- 新版本已经写入旧版本无法识别的数据。

因此应用版本回滚和数据库恢复是两个不同的问题。

应该通过 Backward Compatibility、Expand-Contract Migration 和独立数据恢复方案支持安全发布。

## **8.12 面试官追问十一：如果公司规模扩大十倍怎么办？**

新的规模：

| 指标          | 原规模   | 新规模    |
| ----------- | ----- | ------ |
| 工程师         | 200   | 2,000  |
| 微服务         | 120   | 1,200  |
| Application | 600   | 6,000  |
| 每日生产发布      | 200   | 2,000  |
| 受管资源估算      | 9,000 | 90,000 |

不能简单回答增加 Argo CD 的 CPU 和 Memory。

需要重新评估：

- Controller Sharding。
- Repository Server 并行处理能力。
- Git Repository 分片。
- ApplicationSet Generator 规模。
- Kubernetes API Server 压力。
- Cluster 和团队隔离。
- Registry Throughput。
- Admission Webhook 吞吐量。
- Observability Cardinality。
- 发布并发限制。
- 平台团队的运维责任边界。

规模扩大后，可能需要按业务域、Cluster Fleet 或组织单元拆分 GitOps 控制面。

## **8.13 面试官追问十二：如果公司要求每天部署 2,000 次，但不增加预算怎么办？**

首先判断真正的瓶颈。

可能是：

- 构建速度。
- 镜像下载。
- 审批流程。
- Manifest Rendering。
- Kubernetes API。
- Pod Scheduling。
- Canary 观察窗口。
- 人工操作。

不同瓶颈需要不同的解决方案。

例如构建瓶颈可以通过依赖缓存和并行构建改善；审批瓶颈则需要重新设计风险分级和审批流程。

如果业务目标与资源预算存在不可解决的冲突，架构师应该量化差距并提交权衡方案，而不是承诺所有指标都能够满足。

## **8.14 面试官追问十三：GitOps 平台是否可以做到零人工操作？**

标准化发布可以高度自动化。

但是以下操作仍然可能需要人工决策：

- 高风险生产变更批准。
- 数据库破坏性迁移。
- 安全策略例外。
- 复杂故障恢复。
- Break-glass 操作。
- 无法确定根因的 Canary Failure。
- 架构级配置变更。

Platform Engineering 的目标不是消除所有人工参与，而是减少重复性操作，并让必须进行的人工决策具有明确的权限、上下文和审计记录。

# **第九部分：最终学习验收**

完成本题之后，不看参考答案，你应该能够独立回答以下问题。

## **知识掌握检查**

0 / 20

解释 Kubernetes 与 GitOps 两层 Reconciliation Loop。

解释 Push-based CD 与 Pull-based CD 的信任边界。

设计 Source Repository 与 GitOps Repository。

解释 Build Once, Promote Many 和 Image Digest。

解释 Argo CD Application、ApplicationSet、AppProject。

区分 Sync Status、Health Status 和 Operation Status。

设计 Rolling Update、Canary 和 Blue-Green 发布策略。

计算并发部署期间的额外 CPU、Memory 和 Pod 容量。

设计基于 Prometheus 的自动发布分析。

解释 HPA、Argo CD 和 Argo Rollouts 的字段所有权。

设计 CI 权限、RBAC 和 Admission Policy。

解释 SBOM、Signature 和 Build Provenance。

设计 Secret Management 与 Secret Rotation。

设计自动回滚与 Git Desired State 恢复机制。

设计 Break-glass 紧急变更流程。

设计多 Region GitOps 控制面及发布策略。

区分 GitOps 恢复与业务数据灾难恢复。

制定可量化的测试验收标准。

解释技术选型、替代方案及其代价。

在规模扩大十倍后重新评估整个架构。

&#x20;复制 Markdown 清单重置

# **第十部分：本题的核心架构思想**

本题真正需要掌握的不是 Argo CD 的配置语法，而是以下架构思想之间的关系。

| 架构思想                          | 在本题中的体现                        |
| ----------------------------- | ------------------------------ |
| Separation of Concerns        | CI 与 CD 职责分离                   |
| Declarative Architecture      | 使用 Git 描述期望状态                  |
| Reconciliation                | 持续比较并修正状态                      |
| Immutable Infrastructure      | 使用不可变构建产物                      |
| Least Privilege               | 限制部署与运行权限                      |
| Defense in Depth              | CI、Git、Registry、Admission 多层验证 |
| Blast Radius Reduction        | Canary、团队隔离、Region 隔离          |
| Idempotency                   | 安全处理重复同步及恢复                    |
| Observability-driven Decision | 根据运行指标决定是否晋级                   |
| Backward Compatibility        | 支持新旧版本共存及回滚                    |
| Disaster Recovery             | 从版本化状态恢复交付控制面                  |
| Platform Engineering          | 通过 Golden Path 提供标准化自助交付       |

最终，你需要理解：

**持续交付平台本身也是一个分布式系统。**

它同样具有：

- 状态管理问题。
- 最终一致性问题。
- 并发控制问题。
- Controller Ownership 问题。
- 权限与信任边界问题。
- 故障隔离问题。
- 容量瓶颈问题。
- 可观测性问题。
- 灾难恢复问题。

Solution Architect 的职责不是简单地将 GitHub Actions、Kubernetes、Helm 和 Argo CD 连接起来，而是建立一套能够持续、安全、可预测地将软件变更交付到生产环境的完整工程体系。

**本题设计说明：** AWS EKS、Argo CD、Istio、Kyverno 等是为本教学场景选择的参考技术栈，并非唯一正确答案。容量数字属于教学推导，性能指标和恢复目标属于待验证的验收要求，并非实际 Benchmark 结果。配置示例未在真实集群中执行验证。本次仅生成学习教材，未修改 GitHub Repository。