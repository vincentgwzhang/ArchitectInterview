# **01-设计企业级多团队 CICD 与自动化质量保障平台**

本题采用我们之前确定的八阶段架构训练框架。目标不是学习如何编写一份 GitHub Actions Workflow 或 Jenkins Pipeline，而是学习如何站在 **Solution Architect 的角度，为一家拥有多个研发团队的企业设计完整的软件交付与质量保障平台**。

整个案例将贯穿 CI/CD、Platform Engineering、DevSecOps、自动化测试、软件供应链安全、GitOps、质量治理以及生产环境发布策略。

以下企业背景、业务规模和验收指标均为本题设定的虚构教学条件，不代表某家真实企业。不生成图片、交互式组件或可执行脚本，架构图使用纯文本表示，便于直接复制到 Markdown 文件。

# **第一阶段：业务需求与成功标准**

## **1.1 企业背景**

一家欧洲大型医疗科技企业正在进行软件研发平台现代化改造。

公司拥有以下研发规模：

| 项目                  | 当前规模     |
| ------------------- | -------- |
| 研发团队                | 30 个     |
| Software Engineers  | 300 人    |
| Git repositories    | 200 个    |
| 微服务                 | 120 个    |
| 每日 Pull Requests    | 250 个    |
| 每日 CI Pipeline 执行次数 | 1,200 次  |
| 每日生产部署              | 40 次     |
| 高峰期 Pipeline 触发量    | 300 次/小时 |
| 单次 CI 平均执行时间        | 12 分钟    |
| Kubernetes 集群       | 6 个      |
| 生产区域                | 2 个      |

企业主要使用以下技术：

- Java、Spring Boot、Gradle、Maven。
- Python、FastAPI。
- TypeScript、React。
- PostgreSQL、Redis、Kafka。
- Docker、Kubernetes、Helm。
- Terraform。
- GitHub Enterprise。
- AWS。

由于不同团队拥有不同的技术背景、业务需求和历史系统，各团队自行维护 CI/CD Pipeline。

随着研发规模扩大，这种模式开始暴露出严重问题。

## **1.2 当前企业面临的问题**

### **问题一：Pipeline 重复建设**

30 个团队分别维护自己的 Pipeline。

即使两个团队都使用 Java Spring Boot，它们的构建、测试、安全扫描和 Docker Image 发布过程也可能完全不同。

当企业要求所有服务增加新的安全扫描时，平台团队需要协调大量 Repository 分别修改配置。

这造成了：

- 重复开发和维护。
- 安全策略执行不一致。
- Pipeline 版本逐渐分化。
- 新项目初始化成本过高。
- 企业无法统一升级构建工具。

### **问题二：CI 执行效率低下**

开发人员提交 Pull Request 后，经常需要等待超过 30 分钟才能获得测试结果。

实际原因可能包括：

- Runner 数量不足。
- 所有测试串行执行。
- Maven、Gradle 依赖重复下载。
- Docker Image 重复构建。
- 不同团队争抢共享计算资源。
- 大量已经过时的 Pipeline 仍在执行。

企业不能简单地通过无限增加 Runner 解决问题，因为计算资源同样存在成本约束。

### **问题三：质量标准无法强制执行**

部分团队执行完整的 Unit Test、Integration Test 和 Security Scan。

另外一些团队只执行编译和少量测试。

甚至存在以下情况：

- 测试失败后仍然允许 Merge。
- 安全扫描发现严重漏洞后仍然允许发布。
- Pull Request 中测试通过的代码与最终部署的代码不一致。
- 为了达到代码覆盖率而编写没有实际验证价值的测试。

企业需要建立统一且可执行的 Quality Gate，而不仅仅是制定质量管理文档。

### **问题四：生产发布缺乏可靠性**

当前部分团队仍然通过人工操作部署生产环境。

当发布失败时，可能出现：

- 不知道当前生产环境运行的是哪个 Git Commit。
- 无法快速定位对应的 Container Image。
- 回滚时重新构建历史版本。
- 数据库 Schema 与旧版本应用不兼容。
- 多个部署任务同时修改同一个环境。
- 人工修改 Kubernetes 配置导致环境漂移。

### **问题五：软件供应链安全风险**

企业无法统一证明：

- 生产环境中的 Artifact 来自可信源码。
- 构建过程没有被篡改。
- 第三方依赖符合安全要求。
- 部署人员具有合法授权。
- 生产 Artifact 没有在构建后被替换。
- Pipeline 使用的凭证没有泄漏。

尤其对于医疗科技企业，软件交付过程可能涉及监管审查、变更控制和长期证据保留。

### **问题六：团队自治与集中治理之间的冲突**

企业希望统一 CI/CD 标准，但不希望所有研发团队的日常发布都依赖中央平台团队审批。

如果所有 Pipeline 修改都必须提交给 Platform Team，平台团队最终会成为整个企业的交付瓶颈。

因此，企业要求平台同时支持：

**Centralized Governance + Decentralized Execution**

即集中制定不可违反的规则，同时允许各团队在规则范围内自主构建、测试和发布。

## **1.3 企业要求的最终交付能力**

作为 Solution Architect，你需要设计一个内部开发者平台（Internal Developer Platform，IDP）的软件交付子系统。

该平台必须覆盖以下完整生命周期：

**Developer / Source Code**

**Pull Request & Code Review**

**Continuous Integration**

**Automated Quality Gates**

**Artifact Registry & Provenance**

**Deployment Promotion**

**Continuous Delivery / GitOps**

**Production Verification**

**Observability & Audit**

核心目标是：开发人员提交代码后，平台能够自动完成验证、构建、质量检查、制品管理、环境部署和发布验证，并形成完整的审计证据链。

## **1.4 业务 KPI 与验收标准**

| 指标                  | 验收目标                  |
| ------------------- | --------------------- |
| PR 快速反馈时间           | P95 ≤ 5 分钟            |
| 标准完整 CI 执行时间        | P95 ≤ 15 分钟           |
| Runner 排队时间         | P95 ≤ 60 秒            |
| 峰值 Pipeline 处理能力    | 300 次/小时，持续 60 分钟     |
| Pipeline 控制平面可用性    | 每月 ≥ 99.95%           |
| 新服务 Pipeline 初始化    | ≤ 30 分钟               |
| 标准服务生产部署时间          | P95 ≤ 15 分钟           |
| 兼容性发布的应用回滚时间        | ≤ 5 分钟                |
| 强制 Quality Gate 覆盖率 | 100%                  |
| 未授权生产部署             | 0 次成功                 |
| 生产 Artifact 可追溯率    | 100%                  |
| 生产 Artifact 签名验证率   | 100%                  |
| 平台计算资源成本            | ≤ 15,000 欧元/月         |
| 单 AZ 故障             | 不丢失已持久接收的 Pipeline 请求 |
| 区域灾难恢复 RPO          | ≤ 5 分钟                |
| 区域灾难恢复 RTO          | ≤ 60 分钟               |

其中，计算资源成本只包含 CI Runner 相关计算资源，不包含 GitHub Enterprise License、Artifact Storage、生产 Kubernetes 集群等费用。

## **1.5 不可违反的系统不变量（System Invariants）**

KPI 允许在一定统计范围内出现失败，但系统不变量不同。

例如，P95 延迟允许部分请求超过目标时间，但不允许 5% 的未授权部署成功。

本系统必须保证：

1. 未通过强制 Quality Gate 的 Artifact 不得进入生产环境。
2. 生产环境部署的 Artifact 必须能够追溯至经过授权的源码版本。
3. 同一个 Artifact 在不同环境之间晋升时不得重新构建。
4. 普通研发人员不得绕过生产环境授权策略。
5. 不同团队不得未经授权访问其他团队的 Secret。
6. 已持久接收的 Pipeline 请求不得被静默丢弃。
7. 同一个服务、同一个生产环境不得发生相互冲突的并发部署。
8. 所有生产变更必须具有可审计记录。

这些不变量将成为后续架构设计的基础。

# **第二阶段：需求澄清与约束分析**

## **2.1 架构师为什么不能直接开始选型？**

如果看到以上需求后，立即决定使用：

GitHub Actions + SonarQube + Argo CD + Kubernetes + Terraform

那么你实际上只完成了技术栈选择，并没有完成架构设计。

真正的架构设计必须首先确定每一个需求的业务语义，以及不同要求之间是否存在冲突。

## **2.2 必须澄清的问题**

建议先独立思考下列问题，再阅读后面的参考结论。

| 需求                 | 必须澄清的问题                          |
| ------------------ | -------------------------------- |
| CI 15 分钟           | 是否包含 Runner 排队、依赖下载和全部 E2E Test？ |
| PR 5 分钟反馈          | 是全部测试完成，还是关键快速检查完成？              |
| 每小时 300 次 Pipeline | 每个 Pipeline 包含多少个并行 Job？         |
| 100% Quality Gate  | 是否允许紧急发布？由谁批准？                   |
| 自动化回滚              | 是否包含数据库 Schema 回滚？               |
| 多团队隔离              | 是否需要计算资源、网络、凭证和数据隔离？             |
| 99.95% 可用性         | 指 Pipeline 接收能力，还是完整构建能力？        |
| 生产审批               | 每次部署都需要人工审批吗？                    |
| 审计                 | 需要保存哪些证据？保存多久？                   |
| 区域容灾               | 是否要求灾难发生后继续执行正在运行的 Job？          |

## **2.3 参考需求澄清结论**

### **2.3.1 快速反馈与完整验证分离**

如果要求所有 Integration Test、E2E Test、Security Scan 和 Performance Test 在 5 分钟内完成，这通常不现实。

因此，本题将 CI 验证划分为不同层级。

| 验证层级                    | 主要内容                                 | 时间目标    |
| ----------------------- | ------------------------------------ | ------- |
| Fast Feedback           | 编译、Lint、关键 Unit Test                 | 5 分钟    |
| Full CI                 | 完整 Unit Test、Integration Test、必要安全扫描 | 15 分钟   |
| Release Validation      | Artifact 验证、契约测试、必要的 E2E Test        | 按服务风险等级 |
| Continuous Verification | Canary、生产指标、Synthetic Monitoring     | 部署后持续执行 |
| Scheduled Validation    | 大规模性能测试、长时间稳定性测试                     | 定期执行    |

Fast Feedback 通过不代表允许 Merge。

必须等待该 Repository 所要求的完整 Quality Gate 通过。

### **2.3.2 Build Once, Promote Many**

企业决定采用以下原则：

**同一个可发布版本只构建一次，随后将同一个不可变 Artifact 晋升到不同环境。**

错误模式：

```plaintext
Git Commit A
    |
    +-- Build for DEV  --> Image A1
    |
    +-- Build for TEST --> Image A2
    |
    +-- Build for PROD --> Image A3
```

即使三次构建使用同一个 Git Commit，也可能因为以下因素产生不同的 Artifact：

- Base Image 更新。
- 第三方依赖版本变化。
- 构建工具版本变化。
- 构建环境变化。
- 构建过程中下载的外部资源发生变化。

正确模式：

```plaintext
Authorized Source Revision
          |
      Trusted Build
          |
  Immutable Artifact
          |
          +--> DEV
          |
          +--> TEST
          |
          +--> PROD
```

环境之间的差异通过外部配置、Secret 和部署参数解决，而不是通过重新构建应用解决。

需要注意，PR 验证过程中可以产生临时构建结果。真正要求 Build Once 的是经过授权、用于环境晋升的 Release Artifact。

### **2.3.3 Quality Gate 不等于人工审批**

企业需要区分：

- 自动化技术验证。
- 自动化安全策略。
- 业务风险审批。
- 监管要求的变更审批。

并不是所有生产发布都必须经过人工批准。

对于低风险、自动化验证充分且符合组织政策的服务，可以允许自动化发布。

对于高风险或受监管的服务，可以增加职责分离和人工审批要求。

审批者不能直接绕过底层不可违反的安全不变量。

### **2.3.4 回滚的适用边界**

应用回滚与数据回滚不是同一个问题。

假设 V2 应用删除了数据库中的一个字段，而 V1 应用仍然依赖该字段。

即使 Kubernetes 能在一分钟内恢复 V1 Container Image，应用也可能无法正常运行。

因此，本题中的五分钟回滚目标只适用于满足向后兼容条件的应用发布。

数据库变更必须单独采用：

- Expand and Contract。
- 向后兼容的 Schema Migration。
- 数据迁移验证。
- 必要时的 Forward Fix。
- 独立的数据恢复方案。

不能把 Kubernetes Rollback 等同于完整业务状态恢复。

### **2.3.5 多团队资源隔离**

企业内部的研发团队属于不同的 Trust Domain。

一个团队的 PR 可能包含任意构建逻辑，因此不能默认所有 Pipeline 都是可信代码。

平台必须隔离：

- Runner 执行环境。
- AWS IAM 权限。
- Secret。
- Artifact 写入权限。
- Kubernetes Namespace。
- 构建缓存。
- 网络访问范围。

对于来自不可信分支或 Fork 的代码，必须采用更加严格的执行策略。

### **2.3.6 可用性与灾难恢复的边界**

平台的 99.95% 可用性主要针对 Pipeline 请求接收、调度及状态查询能力。

单 AZ 故障时：

- 已接收的请求不能丢失。
- 正在执行的 Job 可以失败并重新调度。
- 重试不能导致重复发布。
- 剩余计算容量应满足约定的处理能力。

区域灾难发生时，不要求恢复正在运行的进程内存，而要求恢复 Pipeline 的持久化状态、Artifact、配置和审计信息，并能够重新执行未完成任务。

外部 GitHub 服务发生故障时，也可能阻止平台提供完整能力，因此必须将外部依赖纳入端到端 SLO，而不能只统计内部 Runner 的可用性。

# **第三阶段：知识点与能力达标标准**

这一阶段不是要求你记住所有工具，而是要求你掌握构成企业级交付平台的底层机制。

## **3.1 必须掌握的知识体系**

| 知识领域                   | 达标标准                                               |
| ---------------------- | -------------------------------------------------- |
| Continuous Integration | 能解释 PR、Merge Queue、构建和状态检查之间的关系                    |
| Continuous Delivery    | 能设计 Artifact Promotion 和环境授权机制                     |
| Pipeline Orchestration | 能解释 DAG、Job Dependency、并行执行和失败传播                   |
| Runner Architecture    | 能设计弹性扩缩容、任务隔离和资源调度                                 |
| Capacity Planning      | 能从 Pipeline 到达率和 Job 执行时间推导资源需求                    |
| Quality Gate           | 能设计无法被普通研发人员绕过的质量策略                                |
| Test Architecture      | 能解释 Unit、Integration、Contract、E2E 的职责边界            |
| Artifact Management    | 能区分 Tag、Digest、Checksum、Signature                  |
| Software Supply Chain  | 能解释 SBOM、Provenance、Artifact Signing               |
| IAM                    | 能设计短期凭证、OIDC Federation 和最小权限                      |
| GitOps                 | 能解释 Desired State、Actual State、Reconciliation      |
| Kubernetes             | 能解释 Rolling Update、Readiness、Deployment Controller |
| Progressive Delivery   | 能设计 Canary、Blue-Green 和自动化回滚                       |
| Database Migration     | 能解释为什么应用回滚不等于数据库回滚                                 |
| Platform Engineering   | 能设计 Golden Path、Self-Service 和团队自治                 |
| Policy as Code         | 能将企业治理规则转换成机器可执行策略                                 |
| Observability          | 能设计 Pipeline、Runner 和部署过程的监控                       |
| Disaster Recovery      | 能定义平台状态、故障边界、RPO 和 RTO                             |
| Cost Optimization      | 能分析缓存、弹性资源和资源利用率                                   |
| DORA Metrics           | 能衡量交付效率与稳定性，而不是简单统计部署次数                            |

## **3.2 CI/CD 的本质**

### **Continuous Integration**

CI 的本质不是自动编译，而是：

**持续验证多个开发人员提交的变更能够安全地集成到共享代码基线。**

假设两个开发人员分别提交 PR A 和 PR B。

```plaintext
Main: Commit M0

PR A: M0 + Change A --> Test Passed
PR B: M0 + Change B --> Test Passed
```

两个 PR 分别通过测试，并不能证明合并后的结果正确。

例如：

- A 修改接口参数。
- B 修改该接口的调用逻辑。
- 两者分别与旧版本兼容。
- 两者合并后产生冲突。

因此需要验证实际即将合并的代码组合。

Merge Queue 的作用就是将待合并变更与最新目标分支组合，在验证成功后才允许合并。

### **Continuous Delivery**

Continuous Delivery 的核心是让每一个符合发布条件的软件版本处于可部署状态。

它允许生产发布存在人工审批。

### **Continuous Deployment**

Continuous Deployment 则进一步要求通过所有发布条件的版本自动部署到生产环境。

两者的区别不在于有没有自动化部署工具，而在于生产发布是否需要额外的人工决策。

## **3.3 Pipeline DAG**

DAG 是 Directed Acyclic Graph，即有向无环图。

Pipeline 并不是简单地从第一条命令执行到最后一条命令，而是由多个存在依赖关系的 Job 组成。

例如：

```plaintext
                Compile
                   |
       +-----------+-----------+
       |           |           |
   Unit Test   Integration    SAST
                   Test
       |           |           |
       +-----------+-----------+
                   |
              Quality Gate
                   |
              Release Build
                   |
            Artifact Publish
```

假设：

| Job              | 执行时间 |
| ---------------- | ---- |
| Compile          | 2 分钟 |
| Unit Test        | 3 分钟 |
| Integration Test | 8 分钟 |
| SAST             | 4 分钟 |
| Quality Gate     | 1 分钟 |
| Release Build    | 2 分钟 |
| Artifact Publish | 1 分钟 |

如果全部串行执行：

\\[ T=2+3+8+4+1+2+1=21 \\]

如果三个测试 Job 并行执行：

\\[ T=2+\max(3,8,4)+1+2+1=14 \\]

这就是 Critical Path（关键路径）的概念。

优化 Pipeline 时，不能只关注所有 Job 的执行时间总和，还必须关注决定最终完成时间的最长依赖路径。

与此同时，并行化降低了开发人员等待时间，却可能增加瞬时 Runner 需求。

## **3.4 Quality Gate 的本质**

Quality Gate 是一个发布资格判断机制，而不是某个特定工具。

例如 SonarQube 可以提供代码质量分析结果，但它不自动保证企业所有生产部署都遵守这些结果。

一个完整的 Quality Gate 必须包含三个部分：

| 部分                | 职责                            |
| ----------------- | ----------------------------- |
| Evidence          | 收集测试、安全扫描、代码审查等证据             |
| Policy Evaluation | 根据企业规则判断是否允许继续                |
| Enforcement       | 在 Merge 或 Deployment 边界强制执行结果 |

如果只有 Evidence，没有 Enforcement，那么团队仍然可能绕过检查。

例如：

```plaintext
Security Scan: FAILED
         |
         v
Developer manually deploys Image
         |
         v
Production
```

虽然平台发现了安全问题，但没有真正阻止发布。

因此必须在多个信任边界执行策略，而不仅仅是在 Pipeline 中增加一个扫描步骤。

## **3.5 自动化测试的职责边界**

| 测试类型             | 主要验证对象         | 典型问题          |
| ---------------- | -------------- | ------------- |
| Unit Test        | 单个函数或业务组件      | 业务计算错误        |
| Integration Test | 应用与真实依赖之间的交互   | SQL、事务、消息交互错误 |
| Contract Test    | 服务消费者与提供者之间的契约 | API 不兼容       |
| E2E Test         | 完整业务流程         | 跨服务业务流程失败     |
| Smoke Test       | 部署后的核心功能       | 服务启动但无法正常工作   |
| Performance Test | 延迟、吞吐量、资源使用    | 容量不足          |
| Security Test    | 安全边界           | 漏洞、越权、错误配置    |
| Resilience Test  | 故障条件下的行为       | 重试风暴、恢复失败     |

架构师需要理解，测试覆盖率高不代表业务正确。

例如，一个 Integration Test 即使执行了全部数据库访问代码，如果没有验证事务提交后的数据状态，也可能无法发现数据一致性问题。

因此企业应同时关注：

- 代码覆盖率。
- 关键业务场景覆盖。
- 并发正确性。
- 失败路径覆盖。
- 接口兼容性。
- 生产环境验证。

## **3.6 Artifact Tag 与 Digest**

假设一个 Docker Image 使用以下 Tag：

`payment-service:1.5.0`

Tag 本质上是一个可读的引用名称。

如果 Registry 允许覆盖 Tag，那么同一个 Tag 在不同时间可能指向不同的 Image。

Digest 则是基于内容计算的标识，例如：

`payment-service@sha256:abc123...`

生产部署应固定到经过验证的 Digest，而不是依赖可能变化的 Tag。

但是 Digest 只能证明内容标识一致，不能证明 Artifact 来自可信构建者。

因此还需要 Signature 和 Provenance。

| 机制                 | 回答的问题          |
| ------------------ | -------------- |
| Digest             | 这是哪一份内容？       |
| Signature          | 谁对这份内容进行了签名？   |
| Provenance         | 这份内容是如何构建出来的？  |
| SBOM               | 这份内容包含哪些软件组件？  |
| Vulnerability Scan | 已知组件中存在哪些安全风险？ |

这些机制相互补充，不能彼此替代。

## **3.7 GitOps 的核心机制**

GitOps 将 Git 中的声明式配置作为期望状态的重要来源。

例如：

```plaintext
Desired State in Git:
    Payment Service = Version 2

Actual State in Kubernetes:
    Payment Service = Version 1
```

GitOps Controller 持续比较两者。

发现差异后，尝试将实际状态调整为期望状态。

```plaintext
Read Desired State
        |
Read Actual State
        |
Compare
        |
Reconcile
        |
Observe Result
        |
Repeat
```

这个过程称为 Reconciliation Loop。

GitOps 的重要价值在于：

- 声明式部署。
- 版本化配置。
- 变更可追溯。
- 持续状态协调。
- 降低 CI Runner 直接持有生产集群权限的必要性。

但是 GitOps 不会自动保证业务正确，也不会自动提供完善的安全授权。

这些仍然需要额外的策略控制和生产验证。

# **第四阶段：架构设计与技术选型**

## **4.1 整体架构设计**

首先将整个平台划分为六个逻辑平面。

| 逻辑平面                       | 核心职责                |
| -------------------------- | ------------------- |
| Developer Experience Plane | 开发人员入口、自助服务、项目模板    |
| Control Plane              | Pipeline 编排、调度、状态管理 |
| Execution Plane            | 构建、测试、扫描任务执行        |
| Artifact Plane             | 制品存储、签名、版本和来源管理     |
| Delivery Plane             | 环境晋升、部署、生产验证        |
| Governance Plane           | 安全策略、权限、审计和质量治理     |

这种划分不是要求开发六个独立系统，而是为了明确职责和信任边界。

### **4.1.1 企业级整体架构图**

```plaintext
                    Development Teams
                           |
                           v
                GitHub Enterprise
              Source Code / Pull Request
                           |
                           v
                 CI/CD Control Plane
              GitHub Actions Orchestration
                           |
                           v
                Runner Scale Sets / ARC
                           |
           +---------------+---------------+
           |               |               |
      Java Runners    Python Runners    Node Runners
           |               |               |
           +---------------+---------------+
                           |
              Build / Test / Security Scan
                           |
                           v
                    Quality Gate
                           |
                           v
                   Trusted Release Build
                           |
              +------------+------------+
              |            |            |
            SBOM       Provenance    Signature
              |            |            |
              +------------+------------+
                           |
                           v
                    Artifact Registry
                         AWS ECR
                           |
                           v
                  Promotion Controller
                           |
                           v
                  GitOps Repository
                           |
                           v
                       Argo CD
                           |
           +---------------+---------------+
           |               |               |
          DEV             TEST            PROD
                                           |
                                    Argo Rollouts
                                           |
                                  Production Metrics


    Cross-cutting capabilities:

    IAM / OIDC / Secret Management
    Policy as Code / Admission Control
    Audit / Observability / Cost Management
    Developer Portal / Golden Path
```

## **4.2 技术选型**

| 组件                   | 推荐技术                             | 主要职责                        |
| -------------------- | -------------------------------- | --------------------------- |
| Source Control       | GitHub Enterprise                | 源码、PR、Branch Protection     |
| CI Orchestration     | GitHub Actions                   | Pipeline 编排                 |
| Runner Management    | Actions Runner Controller        | Kubernetes Runner 弹性管理      |
| Compute              | Amazon EKS、EC2                   | 构建计算资源                      |
| Code Quality         | SonarQube                        | 静态质量分析                      |
| Unit Test            | JUnit、pytest、Vitest              | 单元测试                        |
| Integration Test     | Testcontainers                   | 真实依赖集成验证                    |
| Contract Test        | Pact                             | 服务契约验证                      |
| E2E Test             | Playwright                       | 端到端验证                       |
| Dependency Scan      | Trivy、Dependabot                 | 依赖及镜像漏洞检查                   |
| SBOM                 | Syft                             | 软件组件清单                      |
| Artifact Signing     | Cosign                           | Artifact 签名                 |
| Artifact Registry    | Amazon ECR                       | OCI Artifact 存储             |
| Deployment           | Argo CD                          | GitOps 持续交付                 |
| Progressive Delivery | Argo Rollouts                    | Canary、Blue-Green           |
| Policy Enforcement   | Kyverno                          | Kubernetes Admission Policy |
| Infrastructure       | Terraform                        | 基础设施声明式管理                   |
| Secret Management    | AWS Secrets Manager              | Secret 生命周期管理               |
| Identity             | GitHub OIDC、AWS IAM              | 短期凭证与授权                     |
| Developer Portal     | Backstage                        | 自助服务与服务目录                   |
| Observability        | OpenTelemetry、Prometheus、Grafana | 指标、日志、追踪                    |

这些是本案例的参考技术选择，不代表所有企业都必须部署全部组件。

例如，如果企业现有 GitHub Advanced Security 已经满足部分安全扫描需求，就没有必要为了技术栈完整而重复引入功能相同的工具。

## **4.3 Control Plane 与 Execution Plane 分离**

这是本题最重要的架构决策之一。

### **Control Plane**

负责：

- 接收 Pipeline 请求。
- 维护 Job Dependency。
- 判断哪些 Job 可以运行。
- 分配任务。
- 记录执行状态。
- 处理失败与取消。
- 管理重试。

### **Execution Plane**

负责实际消耗计算资源的工作：

- Java 编译。
- Unit Test。
- Docker Image 构建。
- Integration Test。
- Security Scan。

为什么要分离？

因为两者具有完全不同的资源特征。

Control Plane 通常需要较稳定的计算资源和可靠的持久化状态，而 Execution Plane 具有明显的突发性，需要频繁创建和释放计算资源。

```plaintext
Control Plane
      |
      +--> Job A --> Runner A
      |
      +--> Job B --> Runner B
      |
      +--> Job C --> Runner C
```

Runner A 崩溃不应该导致整个 Pipeline Orchestrator 崩溃。

同时，某个团队的大量构建任务不应该耗尽控制平面的资源。

在本方案中，GitHub Actions 提供主要编排能力，Actions Runner Controller 负责 Kubernetes 中的 Runner 生命周期管理。

不需要重新开发一套完整的 Pipeline Scheduler。

## **4.4 Runner 容量规划**

### **4.4.1 为什么不能直接根据开发人员数量决定 Runner 数量？**

300 名开发人员不代表需要 300 个 Runner。

真正影响 Runner 数量的是：

- Pipeline 到达率。
- 每个 Pipeline 包含的 Job 数量。
- Job 执行时间。
- 并行程度。
- 资源需求。
- 峰值持续时间。

### **4.4.2 使用 Little's Law 计算平均并发**

Little's Law：

\\[ L=\lambda W \\]

其中：

- \\(L\\)：系统内平均任务数量。
- \\(\lambda\\)：平均任务到达率。
- \\(W\\)：任务在系统中的平均停留时间。

对于高峰期：

\\[ \lambda=\frac{300}{60}=5 \\]

即每分钟平均进入 5 个 Pipeline。

假设每个 Pipeline 的平均执行时间为 12 分钟：

\\[ L=5\times12=60 \\]

意味着平均存在约 60 个正在处理的 Pipeline。

但这不等于只需要 60 个 Runner。

因为一个 Pipeline 可以同时占用多个 Runner。

### **4.4.3 计算 Runner Workload**

根据代表性 Pipeline 的执行模型：

| Job              | 平均 Runner 占用时间    |
| ---------------- | ----------------- |
| Compile          | 2 分钟              |
| Unit Test        | 3 分钟              |
| Integration Test | 8 分钟              |
| SAST             | 4 分钟              |
| Quality Gate     | 1 分钟              |
| Release Build    | 2 分钟              |
| Publish          | 1 分钟              |
| 合计               | 21 Runner-minutes |

这里的 21 分钟表示计算资源占用总量，而不是开发人员等待时间。

高峰期每小时需要：

\\[ 300\times21=6300 \\]

即 6,300 Runner-minutes。

一个 Runner 每小时最多提供 60 Runner-minutes。

\\[ N=\frac{6300}{60}=105 \\]

因此，在理想的持续满负载情况下，至少需要 105 个 Runner Slot。

但不能让所有 Runner 长期运行在 100% 利用率。

假设目标利用率为 70%：

\\[ N=\left\lceil\frac{105}{0.7}\right\rceil=150 \\]

初步规划为 150 个并发 Runner Slot。

### **高峰期 Runner 容量推导**

理论最低容量

**105 Slots**

包含容量余量

**150 Slots**

70% 目标利用率只是初始容量规划假设，不能直接证明 P95 排队时间满足 60 秒。

### **4.4.4 为什么 150 个 Runner 仍然不能证明系统满足要求？**

因为平均到达率不能反映 Burst Traffic。

例如，300 个 Pipeline 可能均匀分布在一小时内，也可能集中在前五分钟。

两种情况的平均每小时请求数量相同，但排队延迟完全不同。

此外，还需要考虑：

- Runner Pod 启动时间。
- EC2 Node 扩容时间。
- Container Image Pull 时间。
- Job 执行时间分布。
- GitHub 并发限制。
- AWS Service Quota。
- 不同 Runner 类型之间的资源不可替代性。

因此，Little's Law 和资源占用计算只能作为容量设计的起点。

最终必须通过真实负载模型和压力测试验证。

## **4.5 多可用区容量设计**

假设正常情况下需要 150 个 Runner Slot。

企业要求失去一个 AZ 后仍然具备高峰处理能力。

如果采用三个 AZ，并且每个 AZ 分配 50 个 Slot：

```plaintext
AZ-A: 50 Slots
AZ-B: 50 Slots
AZ-C: 50 Slots
```

当 AZ-A 故障时：

```plaintext
AZ-B: 50 Slots
AZ-C: 50 Slots

Remaining Capacity = 100 Slots
```

100 个 Slot 甚至低于理论最低需求 105。

因此不能满足要求。

如果要求失去一个 AZ 后仍然保留 150 个 Slot：

\\[ N\_{\text{per AZ}}=\frac{150}{2}=75 \\]

总容量需要：

\\[ 75\times3=225 \\]

| 状态       | 可用容量      |
| -------- | --------- |
| 正常运行     | 225 Slots |
| 单 AZ 故障  | 150 Slots |
| 两个 AZ 故障 | 75 Slots  |

这里的 225 指需要保障的可用容量上限，不意味着所有 Runner 必须全天运行。

但是，如果企业要求 AZ 故障后立即获得完整容量，就必须预留足够的底层资源，不能完全依赖故障发生后才启动的 Autoscaling。

这是可靠性与成本之间的直接权衡。

## **4.6 Runner 资源规格设计**

不同 Job 不应该统一使用同一种 Runner。

| Runner 类型   | CPU    | Memory | 典型任务             |
| ----------- | ------ | ------ | ---------------- |
| Small       | 2 vCPU | 4 GiB  | Lint、轻量扫描        |
| Standard    | 4 vCPU | 8 GiB  | Java、Python 构建   |
| Large       | 8 vCPU | 16 GiB | Integration Test |
| High Memory | 8 vCPU | 32 GiB | 大型构建、内存密集测试      |

假设高峰期的 150 个 Runner Slot 按以下比例分配：

| 类型          | 数量  | 总 CPU    | 总 Memory  |
| ----------- | --- | -------- | --------- |
| Small       | 45  | 90       | 180 GiB   |
| Standard    | 75  | 300      | 600 GiB   |
| Large       | 25  | 200      | 400 GiB   |
| High Memory | 5   | 40       | 160 GiB   |
| 合计          | 150 | 630 vCPU | 1,340 GiB |

这还不包含：

- Kubernetes 系统组件。
- DaemonSet。
- Node 系统资源预留。
- Pod 调度碎片。
- Container Build Sidecar。

因此，实际 Node 容量需要高于计算出的 Pod Request 总量。

## **4.7 Runner 生命周期设计**

企业采用 Ephemeral Runner，而不是让一个长期运行的 Runner 连续执行不同团队的 Job。

```plaintext
Job Queued
     |
Create Runner Pod
     |
Register Runner
     |
Execute One Job
     |
Upload Logs / Results
     |
Terminate Runner
```

### **为什么使用 Ephemeral Runner？**

假设 Team A 的构建过程将敏感文件写入 Runner 本地磁盘。

随后 Team B 的 Job 使用同一个 Runner。

如果清理不彻底，Team B 就可能读取 Team A 遗留的数据。

Ephemeral Runner 通过一次性执行环境降低以下风险：

- 工作目录污染。
- Secret 残留。
- 进程残留。
- 工具版本污染。
- 不同任务之间的状态依赖。

但 Ephemeral Runner 并不意味着绝对安全。

如果多个 Runner Pod 共享同一个 Kubernetes Node，它们仍然共享底层 Kernel。

因此，高风险或不可信代码需要更强的隔离，例如独立 Node Pool、独立集群或虚拟机级隔离。

## **4.8 多团队公平调度**

假设企业有 150 个 Runner Slot。

Team A 因为大规模代码迁移，一次性提交了 500 个 Job。

如果所有团队共享一个没有限制的 Runner Pool，Team A 可能占用绝大多数资源。

这就是 Noisy Neighbor Problem。

参考设计：

```plaintext
Shared Execution Capacity
          |
          +--> Team A: concurrency limit
          |
          +--> Team B: concurrency limit
          |
          +--> Team C: concurrency limit
          |
          +--> Protected Release Capacity
```

平台需要支持：

- Per-team Concurrency Limit。
- Runner Group。
- Resource Quota。
- 不同 Trust Domain 的独立 Runner Pool。
- 关键发布任务的受保护容量。
- 长时间排队告警。
- 过时 Pipeline 取消。

需要特别注意：Kubernetes ResourceQuota 只能限制 Kubernetes 资源使用，并不自动提供 GitHub Actions 层面的公平队列。

GitHub Actions 原生调度也不应被假定具备完整的企业级加权公平调度能力。

如果企业确实要求严格的 Weighted Fair Queuing，需要额外设计 Admission 或 Scheduling 层，而不是声称配置 Namespace 就解决了问题。

## **4.9 构建缓存架构**

缓存主要用于减少重复工作。

例如：

- Maven Repository Cache。
- Gradle Dependency Cache。
- npm Cache。
- Python Package Cache。
- Docker Build Layer Cache。

假设一个 Java Pipeline 的依赖下载需要 3 分钟。

缓存命中后只需要 20 秒。

每天执行 1,200 次 Pipeline，缓存命中率为 80%。

每天理论节省：

\\[ 1200\times0.8\times(180-20) \\]

\\[ =153600\text{ seconds} \\]

即约 42.7 Runner-hours。

但是缓存同时会引入安全风险。

### **Cache Poisoning**

假设一个不可信 PR 修改了构建缓存。

随后可信 Release Pipeline 使用同一份缓存。

恶意内容可能进入最终 Artifact。

因此缓存必须区分：

- Repository。
- Trust Level。
- Dependency Lockfile。
- Operating System。
- Architecture。
- Toolchain Version。

缓存属于性能优化机制，而不是可信 Artifact 的来源。

可信发布构建仍然需要验证依赖完整性。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 Jenkins 与 GitHub Actions**

| 比较维度      | Jenkins  | GitHub Actions            |
| --------- | -------- | ------------------------- |
| 控制平面      | 企业自行管理为主 | GitHub 提供                 |
| 扩展能力      | 很强       | 受平台能力约束                   |
| GitHub 集成 | 需要配置     | 原生集成                      |
| 插件维护      | 较高       | 相对较低                      |
| 自定义调度     | 灵活       | 相对有限                      |
| 基础设施维护    | 较高       | Self-hosted Runner 部分仍需维护 |
| 供应商依赖     | 较低       | 较高                        |

本案例选择 GitHub Actions，因为企业已经使用 GitHub Enterprise，并且希望降低自建 CI 控制平面的维护成本。

如果企业具有严格的离线运行要求、特殊调度算法或复杂的异构执行环境，Jenkins 或其他自建编排系统可能更适合。

不能简单认为 GitHub Actions 比 Jenkins 更先进，所以必须替换 Jenkins。

## **5.2 Push-based CD 与 Pull-based CD**

### **Push-based CD**

```plaintext
CI Pipeline
     |
Production Credentials
     |
Deploy to Kubernetes
```

CI 系统直接持有生产部署权限。

优点：

- 实现简单。
- 执行流程直观。
- 部署触发与 Pipeline 紧密关联。

缺点：

- CI 凭证泄漏可能直接影响生产环境。
- CI 系统需要访问目标环境。
- 容易形成大量具有生产权限的 Pipeline。
- 环境漂移需要额外处理。

### **Pull-based CD**

```plaintext
CI Pipeline
     |
Update GitOps Repository
     |
Argo CD observes desired state
     |
Deploy to Kubernetes
```

CI 不直接操作生产 Kubernetes API。

Argo CD 在受控环境中读取期望状态并执行部署。

本案例选择 Pull-based CD。

但需要明确：GitOps Repository 本身成为关键安全边界。

如果攻击者能够未经授权修改生产环境的 GitOps 配置，仍然可能触发恶意部署。

因此 GitOps Repository 必须具备独立的访问控制、审查规则和 Artifact 验证机制。

## **5.3 Monolithic Pipeline 与 Reusable Workflow**

### **每个团队维护完整 Pipeline**

优点是灵活。

缺点是：

- 重复配置。
- 策略不一致。
- 升级困难。
- 维护成本随团队数量增长。

### **所有团队共用一个固定 Pipeline**

优点是标准化程度高。

缺点是：

- 无法满足不同技术栈。
- 特殊需求全部依赖平台团队。
- 中央 Pipeline 容易变得极其复杂。

### **本案例采用组合式 Golden Path**

```plaintext
Enterprise Pipeline Components
       |
       +--> Java Build Component
       +--> Python Build Component
       +--> Node Build Component
       +--> Security Component
       +--> Artifact Component
       +--> Promotion Component
```

团队选择经过批准的组件，并提供项目级参数。

企业级强制规则则在团队无法任意修改的信任边界执行。

这是 Standardization 与 Flexibility 之间的平衡。

## **5.4 Rolling Update、Blue-Green 与 Canary**

**Rolling Update**

逐步替换旧版本实例

资源成本相对较低，但发布过程中旧版本与新版本必须能够共存。

**Blue-Green Deployment**

同时保留两个完整环境，切换流量

流量切换和应用回退较快，但需要额外资源，并且数据库兼容性问题依然存在。

**Canary Deployment**

逐步增加新版本的生产流量

5% V2

25% V2

50% V2

100% V2

旧版本新版本

通过少量真实流量验证新版本，降低故障影响范围，但需要可靠的指标分析和流量控制。

本案例采用风险分级策略。

| 服务类型          | 默认发布策略                  |
| ------------- | ----------------------- |
| 内部低风险工具       | Rolling Update          |
| 普通业务微服务       | Rolling Update 或 Canary |
| 核心业务服务        | Canary                  |
| 需要快速流量切换的服务   | Blue-Green              |
| 数据库 Schema 变更 | 独立兼容性迁移策略               |

企业不应该强制所有 120 个微服务使用 Canary。

对于没有足够流量的服务，Canary 可能无法在合理时间内获得有统计意义的验证结果。

## **5.5 Architecture Decision Records**

关键架构决策应该形成 ADR。

| ADR     | 决策                                 | 主要理由              | 接受的代价                |
| ------- | ---------------------------------- | ----------------- | -------------------- |
| ADR-001 | GitHub Actions 作为 CI Control Plane | 降低维护成本            | GitHub 平台依赖          |
| ADR-002 | Ephemeral Runner                   | 降低任务间污染           | Runner 启动开销          |
| ADR-003 | Build Once, Promote Many           | 保证环境间 Artifact 一致 | 配置必须外部化              |
| ADR-004 | GitOps Pull-based CD               | 降低 CI 生产权限        | GitOps Controller 运维 |
| ADR-005 | Digest-based Deployment            | 防止 Tag 漂移         | 人工阅读便利性下降            |
| ADR-006 | OIDC 短期凭证                          | 降低长期 Secret 风险    | IAM Trust Policy 更复杂 |
| ADR-007 | 风险分级 Quality Gate                  | 避免过度治理            | 策略分类维护成本             |
| ADR-008 | 多层 Policy Enforcement              | 防止单点策略绕过          | 策略协调复杂度              |
| ADR-009 | Golden Path                        | 提升开发者效率           | 平台组件维护成本             |
| ADR-010 | 多 AZ Execution Plane               | 提升故障恢复能力          | 容量预留成本               |

ADR 不只是记录选择了什么，还必须记录选择时的约束、替代方案和接受的后果。

# **第六阶段：详细技术实现方案**

## **6.1 Repository 组织架构**

```plaintext
Enterprise GitHub Organization
|
+-- platform-pipeline-library
|   +-- java
|   +-- python
|   +-- node
|   +-- security
|   +-- artifact
|   +-- promotion
|
+-- platform-policy
|   +-- quality-policies
|   +-- security-policies
|   +-- admission-policies
|
+-- platform-infrastructure
|   +-- runner-clusters
|   +-- runner-pools
|   +-- iam
|   +-- observability
|
+-- platform-service-templates
|   +-- spring-boot-service
|   +-- python-service
|   +-- react-application
|
+-- gitops-environments
|   +-- dev
|   +-- test
|   +-- prod
|
+-- payment-service
+-- order-service
+-- notification-service
+-- customer-service
```

不同 Repository 对应不同职责和访问权限。

例如：

- 应用团队可以修改自己的业务源码。
- Platform Team 负责公共 Pipeline 组件。
- Security Team 负责安全策略。
- 生产环境配置需要经过对应的授权流程。
- 审计人员具有证据读取权限，但不一定拥有部署权限。

对于敏感生产环境，还可以进一步将生产 GitOps Repository 独立出来，避免目录级治理不足导致权限范围过大。

## **6.2 Golden Path 与 Self-Service**

Golden Path 是平台团队提供的一条经过验证、符合企业标准的推荐交付路径。

假设一个团队需要创建新的 Spring Boot 微服务。

传统方式：

```plaintext
Create Repository
       |
Configure Maven / Gradle
       |
Create CI Pipeline
       |
Configure Security Scan
       |
Request AWS Credentials
       |
Create ECR Repository
       |
Create Kubernetes Namespace
       |
Configure Monitoring
       |
Request Deployment Permission
```

每个团队都需要重复完成这些工作。

Golden Path 模式：

```plaintext
Developer Portal
       |
Select Spring Boot Template
       |
Provide Service Metadata
       |
Platform Provisioning
       |
Ready-to-use Repository
```

开发人员提供：

| 参数                  | 示例              |
| ------------------- | --------------- |
| Service Name        | payment-service |
| Owner               | Payment Team    |
| Language            | Java            |
| Framework           | Spring Boot     |
| Risk Classification | High            |
| Data Classification | Confidential    |
| Deployment Strategy | Canary          |
| Target Environment  | DEV、TEST、PROD   |

平台根据这些参数提供：

- Repository。
- 标准 Pipeline。
- Branch Protection。
- Artifact Registry。
- 基础 IAM 权限。
- GitOps 配置。
- 监控 Dashboard。
- Service Catalog 记录。

这里的 30 分钟初始化目标，不意味着 30 分钟内完成整个应用开发，而是指标准交付基础设施准备完成。

## **6.3 Pipeline 状态机设计**

企业级 Pipeline 不能仅使用成功或失败两个状态。

```plaintext
RECEIVED
    |
VALIDATING
    |
QUEUED
    |
RUNNING
    |
QUALITY_EVALUATION
    |
    +------> FAILED
    |
PASSED
    |
ARTIFACT_PUBLISHED
    |
COMPLETED
```

其他可能状态包括：

- CANCELLED。
- TIMED_OUT。
- RETRY_PENDING。
- SUPERSEDED。

状态机的意义是明确每个阶段允许执行哪些操作。

例如：

一个处于 `FAILED` 状态的 Pipeline 不能直接进入 `ARTIFACT_PUBLISHED`。

如果需要重试，应创建新的 Attempt，并保留原始失败记录。

在本方案中，主要运行状态由 GitHub Actions 管理。企业的审计和发布系统可以维护必要的业务状态映射，但不应该重新实现 GitHub 已经提供的全部状态机。

## **6.4 Pipeline 请求的可靠性**

假设平台接收 GitHub Webhook，用于更新审计记录和触发额外的企业级流程。

Webhook 可能出现：

- 重复投递。
- 乱序到达。
- 网络超时。
- 接收服务崩溃。
- 下游服务不可用。

因此，不能假设 Webhook 只会到达一次。

参考处理过程：

```plaintext
GitHub Webhook
       |
Verify Authenticity
       |
Persist Event
       |
Acknowledge Receipt
       |
Asynchronous Processing
       |
Idempotent State Update
```

可以使用 Amazon SQS 作为辅助事件缓冲，并通过持久化事件记录或定期与 GitHub API 对账来弥补投递缺失。

注意，SQS 本身并不保证所有业务副作用只执行一次。

### **幂等标识设计**

| 对象                      | 幂等标识                               |
| ----------------------- | ---------------------------------- |
| Webhook Event           | Provider + Delivery ID             |
| Pipeline Attempt        | Repository + Run ID + Attempt      |
| Artifact                | Registry + Digest                  |
| Promotion               | Service + Environment + Release ID |
| Deployment Verification | Deployment ID + Verification Stage |

如果一个部署事件重复到达，系统应该返回已有处理结果或继续未完成的状态，而不是再次执行一份独立部署。

这与订单系统中的 Idempotency Design 本质相同。

## **6.5 PR Validation 与 Release Build**

必须区分两种 Pipeline。

### **PR Validation Pipeline**

主要目标是验证候选代码是否可以进入共享分支。

执行内容：

- 编译。
- Lint。
- Unit Test。
- Integration Test。
- Contract Test。
- SAST。
- Dependency Scan。
- Secret Detection。
- Quality Gate。

PR Pipeline 不应该持有生产环境写入权限。

### **Trusted Release Pipeline**

主要目标是生成经过授权、可进入发布流程的 Artifact。

执行内容：

- 获取经过授权的源码版本。
- 验证对应的质量检查结果。
- 使用受控构建环境。
- 构建 Release Artifact。
- 执行 Artifact Scan。
- 生成 SBOM。
- 生成 Provenance。
- 签名。
- 发布至受控 Registry。

必须保证 Release Build 对应的实际源码版本经过验证。

如果 PR 的测试结果对应 Commit A，而最终合并结果是 Commit B，就不能直接假设 A 的全部测试结果适用于 B。

Merge Queue、合并后验证或其他等价机制需要解决这一问题。

## **6.6 企业级 Quality Gate 设计**

质量策略应分为三层。

### **Level 1：企业强制规则**

适用于所有服务：

| 规则                       | 要求                 |
| ------------------------ | ------------------ |
| Build                    | 必须成功               |
| Required Tests           | 必须通过               |
| Secret Detection         | 不允许存在未处理的有效 Secret |
| Source Authorization     | 必须来自授权源码版本         |
| Artifact Integrity       | 必须通过完整性验证          |
| Artifact Signature       | 必须来自可信签名身份         |
| Provenance               | 必须符合构建来源策略         |
| Production Authorization | 必须符合生产部署权限         |

### **Level 2：技术栈规则**

例如 Java 服务：

- Unit Test。
- Integration Test。
- Java 静态分析。
- Maven 或 Gradle 依赖检查。
- JVM 相关构建标准。

React 服务则需要不同的规则：

- TypeScript Type Checking。
- Frontend Unit Test。
- Bundle Size。
- Accessibility Test。
- 浏览器兼容性验证。

### **Level 3：业务风险规则**

例如高风险支付服务：

- 强制 Contract Test。
- 核心业务 E2E Test。
- 并发一致性验证。
- 数据库 Migration Review。
- Canary Deployment。
- 更严格的发布授权。

### **为什么不强制所有项目达到 90% Code Coverage？**

因为覆盖率只是间接质量指标。

一个项目可以通过大量无意义的测试达到 90%，却没有验证最重要的业务不变量。

更合理的策略是结合：

- New Code Coverage。
- Critical Path Coverage。
- 测试结果。
- Mutation Testing（适用时）。
- 业务风险。
- 历史缺陷数据。

覆盖率阈值可以按技术栈和服务风险等级设定，而不是企业所有 Repository 使用完全相同的数字。

## **6.7 Quality Evidence 数据模型**

每一次发布都需要关联完整证据。

| 字段                   | 说明                |
| -------------------- | ----------------- |
| Release ID           | 企业内部发布标识          |
| Repository           | 源码仓库              |
| Source Commit SHA    | 实际构建源码            |
| Pipeline Run ID      | 对应构建记录            |
| Pipeline Attempt     | 执行尝试次数            |
| Workflow Version     | 使用的 Pipeline 组件版本 |
| Policy Version       | 使用的质量策略版本         |
| Test Results         | 测试结果引用            |
| Scan Results         | 安全扫描结果引用          |
| SBOM Reference       | 软件组件清单            |
| Provenance Reference | 构建来源证明            |
| Artifact Digest      | 不可变 Artifact 标识   |
| Signature Reference  | 签名证据              |
| Approval Reference   | 必要的授权记录           |
| Deployment History   | 环境晋升记录            |
| Verification Result  | 部署后验证结果           |

这些记录必须能够相互关联。

否则，当监管人员提出以下问题时，企业无法给出完整答案：

> 当前生产环境运行的软件，来自哪个源码版本？由什么构建环境生成？经过哪些测试？依据哪个版本的安全策略批准？由谁授权发布？

## **6.8 软件供应链安全设计**

软件供应链安全不能只依赖漏洞扫描。

假设攻击者没有修改业务源码，而是修改了 Pipeline 中引用的第三方 Action。

那么即使业务源码通过 Code Review，构建过程仍然可能受到攻击。

完整的信任链应该是：

```plaintext
Authorized Source
       |
Trusted Workflow
       |
Controlled Build Environment
       |
Verified Dependencies
       |
Immutable Artifact
       |
Signed Provenance
       |
Deployment Policy Verification
       |
Production
```

### **6.8.1 SBOM**

SBOM 是 Software Bill of Materials。

它记录软件包含的组件，例如：

- Spring Framework。
- Jackson。
- Logback。
- PostgreSQL JDBC Driver。
- 操作系统软件包。
- 其他直接及传递依赖。

SBOM 的重要价值之一，是在新漏洞出现时快速识别受影响的 Artifact。

例如某个依赖今天没有已知漏洞，但一个月后公开了严重漏洞。

企业可以通过历史 SBOM 查询哪些生产服务包含受影响版本。

不需要等待所有团队重新构建应用才开始调查。

### **6.8.2 Provenance**

Provenance 用于描述 Artifact 的构建来源。

例如：

- 使用了哪个 Repository。
- 使用了哪个 Commit。
- 使用了哪个 Workflow。
- 由哪个 Builder 构建。
- 构建输出对应哪个 Digest。

但 Provenance 的存在不代表其内容一定可信。

验证方必须检查：

- 签名是否有效。
- 签名身份是否符合策略。
- Builder 是否属于可信构建环境。
- Artifact Digest 是否与证明中的 Subject 一致。
- Source Repository 是否符合预期。

### **6.8.3 Artifact Signing**

签名用于证明特定身份对特定 Artifact 或证明进行了签署。

攻击者也可以生成自己的签名。

因此不能只检查 Artifact 是否存在签名，还必须检查签名者是否是企业认可的身份。

## **6.9 OIDC 与短期凭证**

传统方式是在 CI 系统中保存长期 AWS Access Key。

```plaintext
GitHub Secret
      |
AWS Access Key
      |
Access AWS Resources
```

一旦凭证泄漏，攻击者可能在 Pipeline 外部继续使用它，直到凭证被撤销或失效。

OIDC Federation 的参考流程：

```plaintext
GitHub Actions Job
       |
Request OIDC Identity Token
       |
AWS STS
       |
Validate Token and Trust Policy
       |
Issue Temporary Credentials
       |
Access Authorized AWS Resources
       |
Credentials Expire
```

AWS IAM Trust Policy 需要限制可信身份，例如：

- GitHub Organization。
- Repository。
- Branch 或受保护 Environment。
- Token Audience。
- 可用且经过验证的其他身份条件。

不同团队应该拥有不同的 IAM Role。

例如：

| Identity                | 允许的操作          |
| ----------------------- | -------------- |
| Payment PR Runner       | 读取必要测试资源       |
| Payment Release Builder | 写入 Payment ECR |
| Order Release Builder   | 写入 Order ECR   |
| Promotion Service       | 更新授权 GitOps 配置 |
| Production Argo CD      | 操作指定生产资源       |

Payment Team 不应该因为拥有自己的 ECR 写入权限，就自动拥有 Order Team 的 ECR 写入权限。

同样，OIDC 只解决身份认证和短期凭证问题，不会自动保证 IAM Policy 符合最小权限原则。

## **6.10 GitOps 环境晋升**

假设 Payment Service 生成一个 Release Artifact：

`payment-service@sha256:abc123...`

晋升过程：

```plaintext
Release Artifact
      |
Deploy DEV
      |
DEV Verification
      |
Promote TEST
      |
Integration / Contract / E2E Verification
      |
Production Authorization
      |
Promote PROD
      |
Canary Verification
      |
Production Rollout Completed
```

每个环境使用相同的 Artifact Digest。

但是环境配置可以不同。

| 配置               | DEV        | TEST        | PROD        |
| ---------------- | ---------- | ----------- | ----------- |
| Artifact Digest  | abc123     | abc123      | abc123      |
| Replicas         | 1          | 2           | 10          |
| Database         | DEV DB     | TEST DB     | PROD DB     |
| Secret           | DEV Secret | TEST Secret | PROD Secret |
| Log Level        | DEBUG      | INFO        | INFO        |
| Release Strategy | Rolling    | Rolling     | Canary      |

这实现了 Artifact 与环境配置的分离。

## **6.11 防止并发部署冲突**

假设同一个服务有两个版本：

- Release V2。
- Release V3。

V2 尚未完成生产验证，V3 已经开始部署。

如果没有并发控制，可能出现：

```plaintext
V2 Deployment Starts
V3 Deployment Starts
V3 Deployment Succeeds
V2 Verification Fails
V2 Rollback Triggered
Production Unexpectedly Returns to V1
```

问题在于旧部署的回滚覆盖了更新的部署结果。

因此，需要为每个服务和环境建立独立的部署串行化边界。

逻辑标识：

`Service ID + Environment ID`

除了串行化，还需要版本检查或 Fencing Mechanism。

回滚前必须确认：

- 当前生产部署是否仍然属于失败的 Release。
- 是否已经存在更新的 Deployment Generation。
- 回滚目标是否仍然符合当前策略。
- 数据库状态是否兼容。

仅仅增加一个分布式锁还不够，因为锁过期后，旧执行者可能仍然继续操作。

## **6.12 Canary 自动化验证**

假设 Payment Service 当前运行 V1，新版本 V2 开始 Canary。

| 阶段      | V2 流量 | 最短观察时间 |
| ------- | ----- | ------ |
| Stage 1 | 5%    | 5 分钟   |
| Stage 2 | 25%   | 5 分钟   |
| Stage 3 | 50%   | 5 分钟   |
| Stage 4 | 100%  | 5 分钟   |

每个阶段检查：

- HTTP 5xx Error Rate。
- P95 Latency。
- CPU 和 Memory。
- Payment Success Rate。
- Downstream Dependency Error。
- 关键业务不变量。

假设：

| 指标              | V1    | V2    | 判定 |
| --------------- | ----- | ----- | -- |
| HTTP 5xx        | 0.1%  | 3.2%  | 失败 |
| P95 Latency     | 180ms | 450ms | 失败 |
| Payment Success | 99.8% | 95.1% | 失败 |

系统应该停止流量晋升，并将流量恢复至已验证的稳定版本。

但如果 V2 只接收到 3 个请求，即使全部成功，也不能认为 Canary 已经充分验证。

因此需要同时定义：

- 最短观察时间。
- 最小有效样本数量。
- 指标阈值。
- 与稳定版本的相对差异。
- 指标缺失时的处理策略。

如果无法获得足够样本，应延长观察时间或进入人工评估，而不是默认通过。

本案例的 Canary 最短完整观察时间为 20 分钟，因此它不属于前面定义的标准服务 15 分钟部署目标。高风险服务采用独立发布时限。

## **6.13 数据库 Migration 与应用发布**

假设 V1 使用字段 `customer_name`，V2 希望改用 `full_name`。

危险方案：

```plaintext
Delete customer_name
Add full_name
Deploy V2
```

如果 V2 部署失败，V1 已经无法使用原字段。

正确方向是 Expand and Contract。

| 阶段            | 数据库状态                         | 应用状态      |
| ------------- | ----------------------------- | --------- |
| Expand        | 增加 full_name，保留 customer_name | V1 仍可运行   |
| Compatibility | 同时支持新旧字段                      | 兼容版本      |
| Backfill      | 迁移历史数据                        | 验证数据完整性   |
| Switch        | 新字段成为主要读取来源                   | V2        |
| Contract      | 删除旧字段                         | 确认旧版本不再需要 |

Contract 阶段应该与前面的应用发布分离。

否则，平台声称支持自动回滚，但实际上已经失去了回滚所需要的数据兼容条件。

## **6.14 Policy as Code 与 Admission Control**

为什么在 CI 中已经执行 Quality Gate，还需要 Kubernetes Admission Control？

因为 CI 不是生产环境唯一可能的入口。

例如：

- 人工部署。
- 错误配置的 GitOps Controller。
- 其他自动化工具。
- 被盗用的部署身份。
- 未经授权的 Artifact。

参考防御层：

```plaintext
Layer 1: Repository Protection
              |
Layer 2: CI Quality Gate
              |
Layer 3: Trusted Artifact Registry
              |
Layer 4: GitOps Authorization
              |
Layer 5: Kubernetes Admission Policy
              |
Layer 6: Runtime Verification
```

生产 Admission Policy 可以要求：

- Image 必须来自批准的 Registry。
- Image 必须固定到 Digest。
- 必须具有可信签名。
- 必须具有符合要求的 Provenance。
- 不允许未经授权的 Privileged Container。
- 必须满足规定的安全上下文。

需要注意，Kubernetes Admission Policy 只能检查经过其控制边界的 API 请求。

如果攻击者拥有足够高的集群管理员权限，可以修改或禁用 Admission Policy，那么该防线仍然可能被绕过。

因此还必须保护 Policy Controller 本身，并限制 Cluster Administrator 权限。

## **6.15 Pipeline 组件版本治理**

中央 Pipeline Library 不能使用未经控制的自动升级方式。

假设 200 个 Repository 都引用中央 Pipeline 的 `main` 分支。

平台团队一次错误修改，可能导致全部 Repository 的 CI 同时失败。

参考设计：

```plaintext
Pipeline Library
      |
Release v1
      |
Release v2
      |
Pilot Teams
      |
Controlled Rollout
      |
Enterprise Adoption
```

团队使用固定版本，安全关键组件应尽可能固定到不可变 Commit。

平台维护：

- 兼容性说明。
- 支持版本范围。
- 升级期限。
- 废弃策略。
- 自动化升级 PR。
- 紧急安全升级机制。

但不能允许团队无限期使用已经存在严重安全问题的旧版本。

因此版本固定与企业强制升级策略需要同时存在。

## **6.16 Observability 设计**

平台至少需要四类监控。

| 类别         | 主要指标                                                 |
| ---------- | ---------------------------------------------------- |
| Pipeline   | 成功率、执行时间、失败阶段                                        |
| Runner     | Queue Time、Busy Slots、Startup Time                   |
| Deployment | Rollout Time、Rollback Rate、Verification              |
| Governance | Policy Denial、Unsigned Artifact、Unauthorized Attempt |

对于一个执行时间异常的 Pipeline，需要能够区分：

```plaintext
Total Pipeline Duration
    |
    +-- Queue Time
    +-- Runner Startup
    +-- Dependency Download
    +-- Build Time
    +-- Test Time
    +-- Scan Time
    +-- Artifact Upload
```

如果只监控总执行时间，就无法确定优化方向。

例如：

- Queue Time 高：容量或调度问题。
- Dependency Download 高：缓存或网络问题。
- Integration Test 高：测试架构或依赖启动问题。
- Artifact Upload 高：Registry 或网络吞吐问题。

## **6.17 DORA Metrics**

传统的四项 DORA Metrics 可以用于衡量交付能力。

| 指标                              | 含义               |
| ------------------------------- | ---------------- |
| Deployment Frequency            | 生产部署频率           |
| Lead Time for Changes           | 代码变更到生产交付的时间     |
| Change Failure Rate             | 导致生产失败或需要修复的变更比例 |
| Failed Deployment Recovery Time | 失败部署后的恢复时间       |

例如，一个团队每天部署 20 次，但有 40% 的发布需要回滚。

另一个团队每天部署 5 次，失败率只有 2%。

不能仅凭部署次数判断第一个团队更优秀。

DORA Metrics 应用于识别系统性改进机会，而不是简单地对个人开发人员进行绩效排名。

## **6.18 平台可用性与 Error Budget**

每月 99.95% 的可用性目标意味着，在一个 30 天的月份中：

\\[ 30\times24\times60=43200 \\]

允许不可用时间为：

\\[ 43200\times0.0005=21.6 \\]

即约 21 分 36 秒。

如果平台已经消耗完当月 Error Budget，就需要重新评估：

- 平台组件升级。
- 大规模 Runner 配置变更。
- 高风险基础设施变更。
- 已知可靠性问题。

但是，基于时间计算的 Error Budget 只是其中一种 SLI 模型。

对于 Pipeline 接收系统，也可以采用请求成功比例作为 SLI，例如统计合法 Pipeline 请求是否被成功持久接收。

两种模型不能不加区分地混用。

## **6.19 灾难恢复架构**

首先识别需要恢复的状态。

| 状态                        | 恢复方式                 |
| ------------------------- | -------------------- |
| Source Code               | GitHub 持久化及适用备份机制    |
| Pipeline Definition       | Git Repository       |
| GitOps Configuration      | Git Repository       |
| Infrastructure Definition | Terraform Repository |
| Release Evidence          | 跨区域复制与备份             |
| Artifact                  | ECR 跨区域复制及完整性验证      |
| Secret                    | 受控跨区域恢复或复制           |
| Runner Local Disk         | 不恢复，重新创建             |
| Running Job               | 重新调度或重新执行            |
| Monitoring Data           | 按业务重要性恢复             |

区域故障后，参考恢复流程：

```plaintext
Detect Regional Failure
         |
Fence Failed Deployment Region
         |
Activate Recovery Infrastructure
         |
Restore Required Identity / Secrets
         |
Verify Artifact Availability
         |
Restore Release Evidence
         |
Start Runner Pools
         |
Reconcile GitOps State
         |
Resume Pending Work
         |
Verify Platform Readiness
```

特别需要注意，ECR 跨区域复制并不自动证明 RPO 小于五分钟。

必须监控复制延迟，并通过灾难恢复演练验证实际恢复点。

同样，如果 GitHub 控制平面本身发生故障，仅仅恢复 AWS 区域基础设施并不能恢复全部 CI/CD 功能。

## **6.20 成本规划**

每天执行 1,200 次 Pipeline。

平均每次消耗 21 Runner-minutes。

\\[ 1200\times21\times30=756000 \\]

每月约消耗：

\\[ 756000/60=12600 \\]

即 12,600 Runner-hours。

假设平均有效 Runner-hour 成本为 0.65 欧元：

\\[ 12600\times0.65=8190 \\]

再考虑 30% 的空闲容量、启动开销及调度损耗：

\\[ 8190\times1.3=10647 \\]

初步估算约为每月 10,647 欧元。

距离 15,000 欧元的预算还剩 4,353 欧元。

| 成本项目      | 教学估算    |
| --------- | ------- |
| 有效构建计算资源  | €8,190  |
| 空闲容量及运行开销 | €2,457  |
| 预计计算资源成本  | €10,647 |
| 预算余量      | €4,353  |

这里的单价是教学假设，不是 AWS 实时报价。

真正的成本模型还需要区分：

- EC2 Instance Family。
- On-Demand 与 Spot。
- CPU 和 Memory 规格。
- Region。
- AZ 容量预留。
- Node 实际利用率。
- 构建任务被中断后的重试成本。

对于可以安全重试的 Unit Test 和普通构建任务，可以考虑 Spot Instance。

对于具有外部副作用的发布操作，应使用更加稳定的执行资源，并确保操作具有幂等性。

# **第七阶段：测试与可量化验收**

企业级平台的验收不能只是成功运行一个 Demo Pipeline。

需要验证整个架构在正常、高并发、恶意输入和基础设施故障条件下是否满足要求。

## **7.1 验收测试总表**

| ID  | 测试场景            | 验收标准                   |
| --- | --------------- | ---------------------- |
| T01 | 标准服务初始化         | 30 分钟内完成               |
| T02 | PR 快速验证         | P95 ≤ 5 分钟             |
| T03 | 完整标准 CI         | P95 ≤ 15 分钟            |
| T04 | 高峰负载            | 300 Pipeline/小时        |
| T05 | Runner 排队       | P95 ≤ 60 秒             |
| T06 | Quality Gate 失败 | 不允许进入生产                |
| T07 | Artifact 篡改     | 部署被拒绝                  |
| T08 | 跨团队权限访问         | 未授权访问全部被拒绝             |
| T09 | Runner 崩溃       | 可恢复，无重复发布              |
| T10 | 重复事件            | 不产生重复业务副作用             |
| T11 | 单 AZ 故障         | 已接收请求不丢失               |
| T12 | Canary 失败       | 停止晋升并恢复稳定流量            |
| T13 | 应用回滚            | 兼容发布 ≤ 5 分钟            |
| T14 | 区域灾难            | RPO ≤ 5 分钟，RTO ≤ 60 分钟 |
| T15 | 并发部署            | 不发生版本覆盖冲突              |
| T16 | 审计追溯            | 100% 生产 Artifact 可追溯   |
| T17 | 缓存污染            | 不可信缓存无法污染可信发布          |
| T18 | 成本验收            | Runner 月成本 ≤ €15,000   |

## **7.2 实验一：Pipeline 高峰负载测试**

### **初始条件**

- 30 个模拟研发团队。
- 200 个 Repository。
- 具有代表性的 Java、Python 和 Node Pipeline。
- 不同 Job 执行时间和资源需求。
- 同时包含缓存命中与缓存未命中的情况。

### **测试过程**

第一阶段：每小时 50 个 Pipeline。

第二阶段：每小时 150 个 Pipeline。

第三阶段：每小时 300 个 Pipeline，持续 60 分钟。

第四阶段：额外注入短时间 Burst Traffic。

### **观察指标**

- Pipeline Acceptance Rate。
- Queue Time P50、P95、P99。
- Pipeline Duration P95。
- Runner Utilization。
- Node Provisioning Time。
- Job Failure Rate。
- Per-team Queue Time。

### **验收条件**

在约定的每小时 300 个 Pipeline 到达模型下：

- 已接收请求无静默丢失。
- Runner Queue Time P95 不超过 60 秒。
- 标准 CI P95 不超过 15 分钟。
- 不存在长期饥饿的团队。

Burst Traffic 的额外承载能力需要单独记录，不能将任意规模的突发流量都视为原有 SLA 的组成部分。

## **7.3 实验二：Noisy Neighbor 测试**

Team A 在短时间内提交 500 个 Job。

其他 29 个团队继续正常工作。

没有隔离机制时，可能出现：

```plaintext
Team A consumes shared capacity
             |
Other teams wait
             |
Enterprise delivery slows down
```

验收要求：

- Team A 不得突破规定的资源和并发限制。
- 其他团队仍然获得执行机会。
- 关键生产发布保留受保护容量。
- 不得通过简单丢弃其他团队请求实现隔离。

## **7.4 实验三：Quality Gate 绕过测试**

构造以下情况：

| 场景                  | 预期结果                |
| ------------------- | ------------------- |
| Unit Test 失败        | Merge 或 Release 被阻止 |
| 强制安全检查失败            | 发布被阻止               |
| 删除 Repository 内扫描步骤 | 企业级检查仍然有效           |
| 上传未经签名的 Image       | 生产部署被拒绝             |
| 使用未批准的 Registry     | 生产部署被拒绝             |
| 未授权修改生产 GitOps 配置   | 变更被拒绝               |

测试的核心不是证明正常 Pipeline 会执行扫描，而是证明团队无法通过修改自己拥有权限的配置绕过企业强制策略。

## **7.5 实验四：Artifact 完整性测试**

初始条件：

一个经过授权的 Release Artifact 已完成构建、签名和测试。

测试场景：

- 修改 Artifact 内容。
- 使用相同 Tag 指向其他 Digest。
- 使用来自其他 Repository 的 Artifact。
- 使用非可信身份签名的 Artifact。
- 提供与 Artifact Digest 不一致的 Provenance。

预期结果：

所有不符合生产信任策略的 Artifact 均被拒绝。

同时应验证合法 Artifact 可以正常发布，避免安全策略因为过于严格而阻止全部正常业务。

## **7.6 实验五：Runner 崩溃与重复执行**

在以下阶段分别终止 Runner：

| 故障阶段                | 预期行为                  |
| ------------------- | --------------------- |
| 编译过程中               | Job 失败或重新执行           |
| Unit Test 过程中       | 重新执行测试                |
| Artifact 上传过程中      | 不允许不完整制品进入发布流程        |
| Artifact 上传成功但状态未更新 | 对账已有 Artifact，避免重复副作用 |
| Promotion 请求发出后     | 查询持久状态并安全恢复           |

最值得关注的是：

```plaintext
External Operation Succeeded
          |
Runner Crashed
          |
Local State Not Updated
```

这是典型的分布式系统不确定结果问题。

不能简单地认为本地任务失败，就代表外部操作一定没有成功。

平台需要依靠幂等标识、状态查询和对账机制解决。

## **7.7 实验六：跨团队安全隔离**

假设 Team A 的 Runner 尝试访问：

- Team B 的 Secret。
- Team B 的 ECR 写入接口。
- Production Kubernetes API。
- 平台管理 IAM Role。
- 不属于 Team A 的构建缓存。

验收要求：

所有未授权访问均被拒绝，并产生适当的安全审计记录。

还必须验证 Team A 仍然能够正常访问其自身被授权的资源。

安全测试既需要 Negative Test，也需要 Positive Test。

## **7.8 实验七：单 AZ 故障**

初始状态：

```plaintext
AZ-A: 75 Runner Slots
AZ-B: 75 Runner Slots
AZ-C: 75 Runner Slots
```

持续输入每小时 300 个 Pipeline。

模拟 AZ-A 不可用。

验证：

- 剩余 Runner 容量是否达到设计值。
- 正在执行的 Job 是否能够重新调度。
- 持久化 Pipeline 请求是否完整。
- 是否出现重复 Artifact 或重复发布。
- Queue Time 是否满足故障条件下约定的目标。
- 控制平面是否仍然可以接收新请求。

仅仅看到 Kubernetes Pod 在其他 AZ 重新启动，不代表整个 CI/CD 平台已经通过高可用验收。

## **7.9 实验八：Canary 发布失败**

初始条件：

- V1 为稳定版本。
- V2 已通过所有发布前检查。
- V2 获得 5% 生产流量。

故障注入使 V2 的错误率明显增加。

预期过程：

```plaintext
Canary V2
    |
Metrics Exceed Threshold
    |
Analysis Failed
    |
Stop Promotion
    |
Restore Stable Traffic
    |
Record Failure Evidence
```

验收条件：

- V2 不得继续晋升至更高流量比例。
- V1 恢复约定的稳定流量。
- 失败原因可以追溯。
- 不影响其他服务的独立发布。
- 不得错误覆盖已经发生的更新部署。

还需要测试监控系统不可用的情况。

如果指标缺失，默认判定 Canary 成功会产生严重风险。对于高风险服务，应暂停晋升或按照预先批准的降级策略处理。

## **7.10 实验九：区域灾难恢复**

模拟主要 AWS Region 不可用。

记录：

- 故障发生时间。
- 最近成功复制的 Artifact。
- 最近可恢复的 Release Evidence。
- 恢复基础设施所需时间。
- Runner 恢复时间。
- 第一个成功完成的恢复 Pipeline。
- 恢复后的生产部署验证结果。

例如：

| 事件             | 时间    |
| -------------- | ----- |
| Region Failure | 10:00 |
| 最新可恢复记录        | 09:57 |
| 灾难恢复完成         | 10:42 |

那么：

\\[ RPO=3\text{ minutes} \\]

\\[ RTO=42\text{ minutes} \\]

满足本题的 RPO 和 RTO 目标。

这只是验收计算示例，不是实际演练结果。

# **第八阶段：架构面试答辩**

## **8.1 完整面试题**

你正在面试一家拥有 300 名开发人员、30 个研发团队、200 个 Git Repository 和 120 个微服务的欧洲医疗科技企业。

公司希望建立统一的企业级 CI/CD 与自动化质量保障平台。

该平台需要支持：

- 每小时 300 次 Pipeline。
- 多团队资源隔离。
- 自动化质量检查。
- 软件供应链安全。
- 统一 Artifact 管理。
- 多环境自动化部署。
- Canary 和自动化回滚。
- 多 AZ 高可用。
- 区域灾难恢复。
- 完整生产审计。
- 每月 15,000 欧元 Runner 计算资源预算。

请你作为 Solution Architect，从需求澄清开始，完成整体架构设计、容量规划、安全设计、技术选型、详细交付流程以及测试验收方案。

建议在不阅读前面参考答案的情况下，独立完成一次 45 至 60 分钟的设计答辩。

## **8.2 面试官追问与参考答案**

### **Question 1：为什么不让每个团队自行管理 CI/CD？**

**参考答案：**

完全自治会造成重复建设、质量标准不一致、安全策略分散和升级困难。

但完全中央化也会使 Platform Team 成为瓶颈。

因此采用 Golden Path、Reusable Workflow 和 Self-Service 提供标准能力，并通过组织级规则、Artifact 验证及生产 Admission Policy 强制执行企业不可违反的要求。

核心原则是 Centralized Governance 与 Decentralized Execution。

### **Question 2：为什么 300 个 Pipeline/小时需要超过 100 个 Runner？**

**参考答案：**

Runner 数量取决于所有 Job 的资源占用时间，而不是 Pipeline 数量本身。

假设每个 Pipeline 消耗 21 Runner-minutes：

\\[ 300\times21/60=105 \\]

105 是持续满负载条件下的理论最低容量。

按照 70% 目标利用率，初始容量约为 150 个 Slot。

但仍需通过真实任务分布、Burst Traffic 和 Runner 启动时间验证排队 SLA。

### **Question 3：为什么不直接使用长期运行的共享 Runner？**

**参考答案：**

长期共享 Runner 容易产生跨任务状态污染、Secret 残留和构建环境不一致。

Ephemeral Runner 为每个 Job 提供一次性执行环境，降低污染风险并提高可重复性。

代价是启动时间和资源调度开销。

对于不可信代码，还需要额外的计算和网络隔离，因为一次性 Pod 本身不是完整的安全边界。

### **Question 4：为什么 PR 测试全部通过后，合并结果仍然可能失败？**

**参考答案：**

因为 PR 测试通常针对某个候选源码版本，而目标分支可能在测试期间发生变化。

两个分别通过测试的 PR 合并后，也可能产生新的交互问题。

Merge Queue 或等价的合并结果验证机制能够减少这种集成风险。

### **Question 5：为什么不能在每个环境重新构建 Docker Image？**

**参考答案：**

重新构建可能引入依赖、基础镜像、工具链和外部资源变化。

即使 Git Commit 相同，也不能保证最终 Artifact 完全一致。

Build Once, Promote Many 使用同一个经过验证的不可变 Artifact，通过外部配置适配不同环境，从而提高可追溯性和发布一致性。

### **Question 6：Artifact 已经使用 Digest，为什么还需要 Signature？**

**参考答案：**

Digest 证明内容标识，但不证明来源可信。

攻击者同样可以生成恶意 Artifact，并获得它的 Digest。

Signature 和 Provenance 用于验证构建身份及构建来源。

生产策略需要同时验证 Digest、可信签名身份和构建证明。

### **Question 7：为什么 CI 中已经执行安全扫描，还需要 Admission Controller？**

**参考答案：**

因为 CI 不是生产环境唯一入口。

其他自动化系统、人工操作或被盗用的部署身份都可能尝试绕过 CI。

Admission Controller 在 Kubernetes API 边界验证部署对象，形成独立防线。

但还必须保护 Admission Policy 本身，防止高权限身份修改或禁用策略。

### **Question 8：为什么采用 GitOps，而不是 GitHub Actions 直接部署 Kubernetes？**

**参考答案：**

GitOps 将部署执行权限集中在受控的 Controller，并通过 Git 管理期望状态。

这样可以降低 CI Runner 直接持有生产权限的必要性，同时获得版本化配置、状态协调和审计能力。

代价是 GitOps Controller 和 Repository 成为新的关键安全边界，需要独立治理。

### **Question 9：为什么不让所有微服务使用 Canary？**

**参考答案：**

Canary 需要足够的真实流量、可靠的监控指标以及新旧版本兼容性。

低流量服务可能无法获得足够样本。

对于低风险内部工具，Rolling Update 可能更简单且成本更低。

发布策略应该由业务风险和技术约束决定，而不是统一使用最复杂的方案。

### **Question 10：Kubernetes Rollback 是否能够保证业务恢复？**

**参考答案：**

不能。

Kubernetes Rollback 主要恢复应用部署配置和版本。

它不能自动撤销数据库变更、已经发送的消息、外部支付操作或其他业务副作用。

因此需要向后兼容的数据迁移、幂等机制、补偿操作及独立的数据恢复策略。

### **Question 11：如何防止旧版本的回滚覆盖新版本？**

**参考答案：**

首先对同一 Service 和 Environment 的部署进行串行化。

其次为部署引入 Generation 或 Fencing Mechanism。

回滚执行前验证当前环境仍然对应失败的 Release。

如果已经存在更新的 Deployment Generation，旧回滚操作必须停止或重新评估。

### **Question 12：如何保证 Pipeline 不会重复发布？**

**参考答案：**

不能假设消息系统或 Runner 只执行一次。

必须为发布操作建立业务幂等标识，并持久化处理状态。

当执行结果不确定时，查询外部系统和已有记录，而不是直接重新执行全部副作用。

Artifact Digest、Release ID 和 Environment ID 可以作为关键关联标识。

### **Question 13：如果 SonarQube 不可用，所有团队都不能发布了吗？**

**参考答案：**

这取决于质量策略的风险等级和故障处理规则。

对于强制安全或监管检查，应该 Fail Closed，暂停相关发布。

对于非关键分析，可以根据预先定义的策略允许有限降级。

不能在故障发生后由研发人员自行删除检查步骤。

同时应通过高可用部署、监控和恢复机制降低质量平台成为单点故障的风险。

### **Question 14：中央 Pipeline Library 出现 Bug，会不会影响全部团队？**

**参考答案：**

会，这属于共享平台的 Blast Radius 问题。

因此必须使用不可变版本引用、兼容性测试、Pilot Team、分阶段升级和版本回退机制。

不能让所有 Repository 无条件跟随中央组件的最新开发分支。

### **Question 15：如果公司从 30 个团队扩展到 100 个团队，需要重写架构吗？**

**参考答案：**

不一定。

首先重新计算任务到达率、Runner Workload、资源类型分布、控制平面限制、Registry 吞吐量和成本。

如果当前架构支持水平扩展、团队隔离和版本化治理，通常可以通过增加 Runner Pool、拆分资源域及扩展平台组件支持更大规模。

但如果 GitHub 并发限制、中央策略系统或单一共享集群成为瓶颈，就需要针对这些具体边界进行架构演进。

## **8.3 需求变更挑战**

这一部分用于训练真正的架构演进能力，而不是背诵固定答案。

### **Scenario A：企业要求成本降低 40%**

原预算为每月 15,000 欧元，现在要求降低至 9,000 欧元。

你需要分析：

- 哪些任务适合 Spot Instance？
- 哪些测试可以并行优化？
- 哪些 Pipeline 可以取消过时执行？
- 哪些依赖下载可以通过缓存减少？
- 是否存在过度分配的 CPU 和 Memory？
- 多 AZ 容量是否必须全部预热？
- 降低成本是否会违反现有 Queue Time SLA？

不能直接减少 40% Runner，因为这样可能导致排队延迟大幅增加。

### **Scenario B：企业收购另一家公司**

新增 20 个团队，但对方使用 Jenkins 和 GitLab。

你需要重新评估：

- 是否立即迁移所有 Repository。
- Quality Gate 是否可以独立于 CI 工具。
- Artifact Provenance 是否可以支持多个可信 Builder。
- GitOps 是否可以成为统一交付层。
- 身份、审计和策略如何逐步整合。

合理方向通常是先统一安全与发布契约，再逐步统一工具，而不是要求所有团队立即迁移。

### **Scenario C：监管部门要求生产发布必须具有职责分离**

原来的低风险服务支持自动发布。

现在部分服务要求开发者不能同时担任最终发布授权者。

你需要增加：

- Separation of Duties。
- 独立审批身份。
- 不可由提交者自行批准的规则。
- 审批与 Artifact Digest 的绑定。
- 审批记录长期保留。
- 紧急变更控制流程。

特别要防止批准 V2 后，系统实际部署未经批准的 V3。

### **Scenario D：第三方依赖在发布三个月后发现严重漏洞**

现有生产 Artifact 已经完成所有历史质量检查。

现在公开了新的 CVE。

你需要设计：

```plaintext
New Vulnerability Intelligence
             |
Search Historical SBOM
             |
Identify Affected Artifacts
             |
Identify Running Services
             |
Assess Exposure
             |
Prioritize Remediation
             |
Rebuild / Verify / Release
```

这说明 Quality Gate 不是一次性安全保证。

软件供应链安全需要持续监控已经发布的软件。

### **Scenario E：GitHub Actions 控制平面发生长时间故障**

AWS Runner、ECR 和 Kubernetes 均正常。

但是 GitHub 无法正常触发新的 Pipeline。

你需要判断：

- 已经运行的 Job 会发生什么？
- 已经签名的 Artifact 能否继续晋升？
- GitOps Controller 是否能够继续协调已有期望状态？
- 新源码版本是否可以安全构建？
- 是否需要备用构建控制平面？
- 备用控制平面是否值得长期维护？

不能因为 Runner 和 Kubernetes 正常，就宣称整个平台正常。

这要求架构师正确识别外部依赖形成的 Failure Domain。

## **8.4 最终能力自检**

## **Solution Architect 能力检查**

0/24

需求与架构设计

能够区分 CI、Continuous Delivery 和 Continuous Deployment

能够从业务需求推导 SLO 和系统不变量

能够独立画出完整 CI/CD 逻辑架构

能够解释 Control Plane 与 Execution Plane 的分离

容量与性能

能够使用 Little's Law 计算平均并发

能够根据 Runner-minutes 计算 Runner 容量

能够计算单 AZ 故障后的剩余容量

能够解释 DAG Critical Path、缓存和资源调度

质量与安全

能够设计不可被普通团队绕过的 Quality Gate

能够区分各种自动化测试的职责

能够解释 Digest、Signature、SBOM 和 Provenance

能够设计 OIDC 短期凭证及多团队隔离

能够解释多层 Policy Enforcement

部署与可靠性

能够解释 Build Once, Promote Many

能够设计 GitOps 环境晋升流程

能够比较 Rolling、Blue-Green 和 Canary

能够处理重复执行与并发部署冲突

能够解释数据库迁移与应用回滚的区别

能够设计 RPO、RTO 和灾难恢复实验

企业级治理

能够设计 Golden Path 和 Self-Service

能够平衡中央治理与团队自治

能够设计 Pipeline 组件版本治理

能够解释 DORA Metrics 与成本模型

能够独立制定完整的测试验收方案

# **第九部分：Solution Architect 核心思想总结**

本题真正需要掌握的，并不是 GitHub Actions、Jenkins、Argo CD 或 SonarQube 的具体操作方式，而是以下十个可以迁移到不同企业和技术平台的架构原则。

| 架构原则                       | 核心思想                  |
| -------------------------- | --------------------- |
| Separation of Concerns     | 将编排、执行、制品、部署和治理职责分离   |
| Immutable Artifact         | 保证经过验证的制品不会在晋升过程中发生变化 |
| Zero Trust                 | 不默认信任研发团队、构建代码或执行环境   |
| Defense in Depth           | 在多个独立信任边界执行安全策略       |
| Idempotency                | 重复执行不能产生错误的业务副作用      |
| Declarative Infrastructure | 使用声明式配置管理期望状态         |
| Reconciliation             | 持续协调实际状态与期望状态         |
| Elasticity                 | 根据工作负载动态调整计算资源        |
| Blast Radius Reduction     | 限制单次故障或错误变更的影响范围      |
| Governance by Design       | 将企业治理要求嵌入系统，而不是依赖人工遵守 |

企业级 CI/CD 平台本身就是一个复杂的分布式系统。

它同样需要解决：

- 并发控制。
- 任务调度。
- 消息可靠性。
- 幂等性。
- 状态一致性。
- 权限隔离。
- 容量规划。
- 故障恢复。
- 可观测性。
- 成本控制。

因此，这道题实际上将 Java 后端架构、Cloud Architecture、DevOps、Security Architecture 和 Distributed Systems 的知识整合到了同一个完整的企业级业务场景中。

**真正优秀的 CI/CD 平台，不是让企业拥有更多 Pipeline，而是让企业在不牺牲安全性、正确性和可追溯性的前提下，持续降低软件交付的成本、时间和风险。**

说明：本篇是参考架构训练教材，未实际部署或执行验收实验。容量、成本和 KPI 均需要在真实企业环境中进一步验证。本次也没有修改 GitHub 仓库中的原文件。