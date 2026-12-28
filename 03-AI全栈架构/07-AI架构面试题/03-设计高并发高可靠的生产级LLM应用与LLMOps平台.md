# **03-设计高并发高可靠的生产级LLM应用与LLMOps平台**

本篇采用之前确定的八阶段架构训练框架，以 **Solution Architect 为能力高度，以 Senior Software Engineer 为技术实现深度**。

我们不把这道题写成 LangChain、LangGraph、Redis、Kafka、Kubernetes 等技术组件的知识点合集，而是围绕一家企业的真实类型业务需求，从零开始设计一套能够投入生产环境的 LLM 应用及 LLMOps 平台。

本文采用虚构的企业背景、业务数据、容量指标及验收要求。所有技术选型都必须服务于业务目标，并形成需求、机制、实现、验证的闭环。

# **第一阶段：业务需求与成功标准**

## **1.1 公司背景**

你正在面试一家欧洲大型企业软件公司，担任 AI Solution Architect。

该公司为超过 500 家企业客户提供 SaaS 服务，计划建设统一的 Enterprise AI Platform，为现有产品引入以下 AI 能力：

- 企业知识库智能问答（RAG）。
- 客户服务 AI Assistant。
- 企业文档分析、摘要与信息提取。
- 支持 Tool Calling 的 AI Agent。
- 面向内部开发团队的统一 LLM API。

公司目前已经完成多个 AI Proof of Concept（PoC），但各个团队分别调用不同的 LLM Provider，独立管理 Prompt、模型配置、API Key 和业务逻辑。

随着业务规模扩大，现有架构暴露出严重问题。

| 问题              | 业务影响           |
| --------------- | -------------- |
| LLM Provider 限流 | 高峰期大量请求失败      |
| 模型响应时间不稳定       | 用户体验下降         |
| 单一模型供应商依赖       | 外部服务故障导致业务中断   |
| Token 消耗不可控     | AI 服务运营成本持续增加  |
| Prompt 缺少版本管理   | 修改后无法快速回滚      |
| 模型升级缺少质量评估      | 新模型可能导致业务效果退化  |
| 缺少统一可观测性        | 无法定位延迟、错误和质量问题 |
| 多租户资源竞争         | 单个客户可能影响其他客户   |
| 数据安全与隐私风险       | 企业敏感数据可能被不当传输  |
| Agent 重复执行工具    | 可能产生重复业务操作     |

公司决定建设统一的生产级 LLM 应用架构和 LLMOps 平台。

你需要负责完整的架构设计、技术选型、容量规划、可靠性设计、成本治理、部署及验收。

## **1.2 目标系统的业务范围**

目标系统分为两个相互关联但职责不同的部分。

### **LLM Application Platform**

负责实际处理生产环境中的 AI 请求，包括：

- LLM Gateway。
- Streaming Response。
- Model Routing。
- RAG Pipeline。
- Agent Orchestration。
- Tool Execution。
- Conversation Management。
- Rate Limiting。
- Token Budget Management。
- Multi-tenant Isolation。
- 异步任务处理。

### **LLMOps Platform**

负责管理和持续改进 AI 应用的整个生命周期，包括：

- Prompt Registry。
- Model Registry。
- Dataset Management。
- Offline Evaluation。
- Online Evaluation。
- Experiment Tracking。
- Model and Prompt Deployment。
- Canary Release。
- Quality Monitoring。
- Cost Monitoring。
- Rollback。
- Audit and Governance。

必须理解：**LLM Application Platform 解决的是如何可靠地运行 AI 应用，LLMOps Platform 解决的是如何可靠地管理、评估和演进 AI 应用。**

前者主要属于 Runtime Data Plane，后者主要属于 Management Control Plane。

## **1.3 业务规模**

| 指标                 | 业务规模       |
| ------------------ | ---------- |
| 企业租户               | 500        |
| 注册用户               | 200,000    |
| 日活跃用户              | 50,000     |
| 每日 LLM 请求          | 2,000,000  |
| 峰值交互式请求            | 200 RPS    |
| 峰值持续时间             | 30 分钟      |
| 平均 Input Tokens    | 2,000      |
| 平均 Output Tokens   | 500        |
| 平均模型生成时间           | 10 秒       |
| 企业知识库文档            | 10,000,000 |
| 每日新增或更新文档          | 100,000    |
| LLM Provider       | 至少两个       |
| 部署区域               | 欧洲         |
| Availability Zones | 3          |

上述 200 RPS 指逻辑交互式请求，不等于实际模型调用次数。

一个用户请求可能触发多次 LLM Inference、Embedding、Retrieval 和 Tool Calling，因此必须在后续容量设计中考虑 Request Amplification。

## **1.4 非功能性需求与验收指标**

| 指标                        | 验收目标                    |
| ------------------------- | ----------------------- |
| 入口鉴权及准入延迟                 | P99 ≤ 200ms             |
| Time to First Token（TTFT） | P95 ≤ 2.5 秒             |
| 交互式请求完成时间                 | P95 ≤ 20 秒              |
| 核心交互服务可用性                 | 月度 99.95%               |
| 峰值吞吐量                     | 200 RPS，持续30分钟          |
| 单 AZ 故障                   | 仍能处理约定峰值负载              |
| Provider 故障               | 兼容请求能够自动切换              |
| Provider 故障切换             | 目标10秒内停止向故障路由分配新请求      |
| 区域级灾难恢复 RTO               | ≤ 30 分钟                 |
| 区域级灾难恢复 RPO               | ≤ 5 分钟，适用于约定的持久化业务数据    |
| 跨租户数据泄漏                   | 不允许                     |
| 重复业务副作用                   | 不允许                     |
| 月度模型调用成本                  | ≤ 150,000 欧元            |
| Prompt 版本回滚               | ≤ 5 分钟                  |
| 知识库更新可检索时间                | P95 ≤ 5 分钟              |
| 模型及 Prompt 发布             | 必须经过质量评估                |
| 审计追溯                      | 可追踪请求使用的模型、Prompt、工具及版本 |

这些延迟目标针对规定输入输出长度、模型类别和交互式请求类型进行测量。长时间运行的 Agent Workflow 和批量文档处理不适用相同的完成时间 SLO。

## **1.5 业务不变量（Business Invariants）**

架构必须保证以下业务不变量：

1. 租户 A 不得访问租户 B 的知识库、Conversation 或敏感数据。
2. 未经授权的 Agent 不得执行具有业务副作用的工具。
3. 同一个业务操作不得因为重试而重复执行。
4. 未经过评估和审批的 Prompt 或模型版本不得进入生产环境。
5. 每次模型调用必须能够归属到具体租户及成本中心。
6. 已持久化接收的异步任务不得因单个应用实例崩溃而丢失。
7. LLM 输出不得被直接视为可信的授权决策或业务事实。
8. 模型切换不得绕过数据驻留、安全及合规约束。

这里需要特别区分两种正确性：

**传统软件系统的确定性正确性**，例如权限检查、幂等性、事务和租户隔离。

**LLM 应用的概率性质量**，例如回答准确性、Groundedness、相关性和幻觉率。

前者必须通过系统机制保证，后者必须通过评估体系持续测量和控制。

# **第二阶段：需求澄清与约束分析**

## **2.1 架构师首先需要澄清什么？**

在开始选择 LangGraph、Kafka、Redis、Kubernetes 或 Vector Database 之前，你需要先判断业务需求是否足以支撑架构设计。

建议先独立思考以下问题，再阅读参考分析。

| 需求领域      | 需要澄清的问题                                |
| --------- | -------------------------------------- |
| 并发        | 200 RPS 是用户请求还是模型调用？                   |
| 延迟        | TTFT 是否包含 Retrieval 和 Prompt 构建时间？     |
| 可用性       | 返回降级模型的结果是否算成功？                        |
| Streaming | 已经输出部分内容后发生故障怎么办？                      |
| 成本        | 150,000 欧元是否包含 Embedding 和 Evaluation？ |
| 多租户       | 不同客户是否有独立的 SLA 和 Token Quota？          |
| 数据安全      | 是否允许将敏感数据发送给外部模型？                      |
| Agent     | 是否允许自主执行不可逆的业务操作？                      |
| RAG       | 文档更新后，旧版本何时必须停止被检索？                    |
| 模型切换      | 不同模型是否具有相同的业务能力？                       |
| 灾难恢复      | 哪些数据必须恢复，哪些数据允许重新生成？                   |
| 质量评估      | 怎样定义一个 AI 回答是正确的？                      |

## **2.2 为什么 LLM 系统的 RPS 不能直接代表系统负载？**

传统 REST API 通常可以通过 RPS、CPU Time、数据库连接数等指标估算负载。

LLM 应用则具有额外的资源消耗维度：

- Requests Per Minute（RPM）。
- Tokens Per Minute（TPM）。
- Concurrent Inference。
- Concurrent Streaming Connections。
- Context Window Size。
- Output Token Generation Rate。
- Agent Execution Steps。

假设两个请求分别包含：

| 请求        | Input Tokens | Output Tokens | 总 Tokens |
| --------- | ------------ | ------------- | -------- |
| Request A | 500          | 100           | 600      |
| Request B | 20,000       | 2,000         | 22,000   |

虽然它们都只算一个 Request，但 Request B 的 Token 消耗约为 Request A 的 36.7 倍。

如果 Rate Limiter 只限制请求数量，那么一个租户完全可能在没有超过 RPS 限制的情况下，耗尽整个平台的 Token Quota。

因此，生产级 LLM Gateway 必须同时管理请求数量、Token 消耗和并发执行数量。

## **2.3 Streaming 请求失败的业务语义**

考虑以下执行过程：

1. 用户提交问题。
2. 系统调用 Provider A。
3. Provider A 已经生成200个 Tokens。
4. 用户已经看到部分回答。
5. Provider A 连接中断。
6. 系统尝试切换到 Provider B。

此时能否直接将 Provider B 的回答继续拼接到原有回答后面？

通常不能。

原因包括：

- 不同模型的生成结果不具有确定性。
- Tokenizer 可能不同。
- Provider B 不知道 Provider A 的内部生成状态。
- 新回答可能重复或否定之前的内容。
- 如果模型已经发起 Tool Calling，还可能重复触发业务操作。

因此必须区分两个故障边界。

| 故障时机       | 处理策略                           |
| ---------- | ------------------------------ |
| 尚未向客户端提交输出 | 在预算允许且语义兼容时进行 Retry 或 Fallback |
| 已经提交部分输出   | 明确标记回答中断，允许用户重新生成或启动受控恢复流程     |

这意味着 LLM Gateway 不能简单套用普通 HTTP Client 的自动重试机制。

## **2.4 什么才算 LLM 服务可用？**

假设主要模型不可用，系统自动切换到一个能力较弱的模型。

虽然 HTTP 返回了200，但如果模型无法完成原本要求的 Structured Output 或 Tool Calling，那么从业务角度看，该请求仍然可能失败。

因此需要区分：

| 可用性类型                       | 定义               |
| --------------------------- | ---------------- |
| Infrastructure Availability | 基础设施是否正常运行       |
| API Availability            | API 是否成功处理请求     |
| Model Availability          | 模型是否能够执行推理       |
| Functional Availability     | AI 应用是否完成要求的功能   |
| Quality Availability        | 返回结果是否达到最低业务质量要求 |

对于生产级 LLM 应用，不能只使用 HTTP 2xx 比例衡量服务健康程度。

本题假设：只有满足约定业务功能和最低质量契约的降级结果，才计入成功请求。

## **2.5 本题采用的设计假设**

为了能够继续完成架构设计，以下未确定的业务条件作为本题假设：

| 领域             | 设计假设                             |
| -------------- | -------------------------------- |
| 云平台            | AWS 欧洲区域                         |
| 应用部署           | Amazon EKS                       |
| 模型来源           | Amazon Bedrock 及经过企业审批的其他模型供应商   |
| 模型部署方式         | 初期以托管模型 API 为主                   |
| 交互式协议          | HTTP + SSE                       |
| Agent 执行框架     | LangGraph                        |
| AI 应用语言        | Python                           |
| 关系型数据库         | PostgreSQL                       |
| 缓存及实时限流        | Redis                            |
| 向量检索           | OpenSearch                       |
| 文档存储           | Amazon S3                        |
| 异步任务           | Amazon SQS                       |
| 可观测性           | OpenTelemetry、Prometheus、Grafana |
| LLM Evaluation | LangSmith 或具备等价能力的内部平台           |
| 数据驻留           | 欧洲境内经过审批的处理及存储环境                 |

这些不是唯一正确的技术选择。后续必须解释每项技术的作用、代价及替代方案。

# **第三阶段：知识点与能力达标标准**

## **3.1 必须掌握的知识体系**

| 知识领域              | 达标标准                                         |
| ----------------- | -------------------------------------------- |
| LLM Inference     | 能解释 Prefill、Decode、KV Cache 与推理瓶颈            |
| Token Management  | 能根据请求规模推导 TPM、成本和配额                          |
| Streaming         | 能解释 SSE、连接生命周期、取消和中断恢复                       |
| Concurrency       | 能区分 CPU 并发、I/O 并发及模型推理并发                     |
| Backpressure      | 能解释过载传播及有界队列的作用                              |
| Model Gateway     | 能设计统一接口、路由、配额和供应商隔离                          |
| Resilience        | 能正确使用 Timeout、Retry、Circuit Breaker、Bulkhead |
| RAG               | 能设计完整的文档摄取、索引、检索和生成流程                        |
| Agent             | 能解释状态机、Checkpoint、工具执行及恢复                    |
| Idempotency       | 能处理 Agent 重试引起的重复业务副作用                       |
| LLM Evaluation    | 能建立数据集、评估指标和发布门禁                             |
| Prompt Management | 能实现版本化、灰度发布和回滚                               |
| Observability     | 能追踪模型、检索、工具、延迟和成本                            |
| Security          | 能处理 Prompt Injection、数据泄漏及越权调用               |
| FinOps            | 能计算模型成本并实施多层预算控制                             |
| Disaster Recovery | 能定义数据恢复边界并验证 RPO、RTO                         |

## **3.2 LLM Inference 的基本运行机制**

### **Prefill 与 Decode**

LLM 生成回答通常包含两个主要阶段。

**Prefill Phase**

模型处理输入 Prompt，包括 System Prompt、Conversation History、RAG 检索结果和用户问题，并建立生成后续 Tokens 所需要的内部状态。

输入越长，通常需要处理的数据和计算量越大。

**Decode Phase**

模型基于已有上下文逐步生成新的 Tokens。对于常见的自回归模型，每个新 Token 都依赖此前的上下文和生成结果。

| 阶段      | 主要影响指标                |
| ------- | --------------------- |
| Prefill | Time to First Token   |
| Decode  | Time per Output Token |
| 两者共同作用  | End-to-End Latency    |

### **KV Cache**

Transformer 在生成过程中，需要利用此前 Tokens 对应的 Key 和 Value。

如果每生成一个新 Token，都重新计算此前所有 Tokens 的相关 Key 和 Value，将产生大量重复计算。

KV Cache 保存这些中间结果，从而减少重复计算。

代价是需要占用额外的 GPU Memory。

KV Cache 的容量大致与以下因素相关：

\\[ M\_{KV}\approx 2BLTH\_{KV}D_hS \\]

其中：

| 参数            | 含义                   |
| ------------- | -------------------- |
| \\(B\\)       | 并发序列数量               |
| \\(L\\)       | Transformer Layer 数量 |
| \\(T\\)       | 每条序列缓存的 Token 数量     |
| \\(H\_{KV}\\) | Key/Value Head 数量    |
| \\(D_h\\)     | 每个 Head 的维度          |
| \\(S\\)       | 每个数值占用的字节数           |
| 2             | 分别保存 Key 和 Value     |

实际显存还包括模型权重、运行时工作空间、内存分配开销等。

这解释了为什么：

- Context Window 越大，并发能力可能越低。
- GPU Utilization 不高，不代表还能无限增加并发。
- GPU Memory 可能先于计算资源成为瓶颈。
- 不同模型的并发能力不能仅根据参数数量判断。

如果使用 Bedrock 等托管模型服务，底层 GPU 调度由供应商负责，但架构师仍需要理解这些机制，因为它们直接影响 TPM、TTFT、吞吐量和成本。

## **3.3 LLM 系统的延迟指标**

### **Time to First Token（TTFT）**

从用户发起请求，到客户端收到第一个生成内容 Token 的时间。

在本题中，TTFT 包括：

\\[ TTFT = T\_{gateway}+T\_{retrieval}+T\_{queue} +T\_{network}+T\_{prefill}+T\_{first} \\]

其中还包括必要的安全检查和 Prompt 构建时间。

### **Time per Output Token（TPOT）**

第一个 Token 生成之后，后续 Tokens 的平均生成间隔。

假设：

- TTFT = 2秒。
- 输出500 Tokens。
- TPOT = 20ms。

则近似完成时间为：

\\[ T\_{total}=2+499\times0.02 \\]

\\[ T\_{total}\approx11.98s \\]

### **LLM 请求生命周期**

示例：TTFT 为2秒，完整回答约12秒

请求处理

Token Streaming

0s12s

Gateway / Retrieval

Queue / Prefill

Decode

Streaming 可以显著改善用户感知延迟，但并不意味着模型实际计算时间减少。

## **3.4 Little's Law 与 LLM 并发**

Little's Law 描述稳定系统中的平均在途请求数量：

\\[ L=\lambda W \\]

其中：

- \\(L\\)：平均在途请求数量。
- \\(\lambda\\)：平均请求到达速率。
- \\(W\\)：平均请求停留时间。

假设峰值为200 RPS，平均模型处理时间10秒。

\\[ L=200\times10=2000 \\]

意味着系统平均需要同时维持约2,000个正在处理的模型请求。

如果模型处理时间上升到30秒：

\\[ L=200\times30=6000 \\]

即使流量完全没有增长，并发请求数量也会增加三倍。

这就是为什么 LLM Provider 延迟上升可能导致应用平台发生 Cascading Failure。

| 平均请求时间 | RPS | 平均在途请求 |
| ------ | --- | ------ |
| 1秒     | 200 | 200    |
| 5秒     | 200 | 1,000  |
| 10秒    | 200 | 2,000  |
| 20秒    | 200 | 4,000  |
| 30秒    | 200 | 6,000  |
| 60秒    | 200 | 12,000 |

Little's Law 给出的是稳定条件下的平均值，不是最大并发数量，也不能直接用于推导 P99 并发。

## **3.5 Async I/O 与 LLM 并发**

LLM 应用的大部分请求处理时间可能消耗在等待：

- 外部模型 API。
- Vector Database。
- Tool API。
- Embedding Service。
- PostgreSQL。
- Redis。

如果采用传统的 Thread-per-request 阻塞模型，大量线程可能长期等待网络响应。

Python Async I/O 可以让 Event Loop 在一个请求等待网络时，继续处理其他请求。

但是 Async I/O 并不意味着无限并发。

每个请求仍然可能占用 Socket、内存、Connection Pool、Streaming Buffer、Provider Quota 和其他资源。

因此需要配合：

| 机制              | 作用               |
| --------------- | ---------------- |
| Async I/O       | 减少 I/O 等待期间的线程占用 |
| Semaphore       | 限制同时执行的任务数量      |
| Connection Pool | 限制下游连接资源         |
| Bounded Queue   | 限制等待任务数量         |
| Timeout         | 限制资源占用时间         |
| Backpressure    | 防止下游过载向整个系统传播    |

作为 Senior Software Engineer，你必须能够解释为什么单纯增加异步任务数量，反而可能降低整个系统的吞吐量。

## **3.6 Backpressure 与 Overload Protection**

假设系统每秒接收200个请求，但模型 Provider 每秒只能完成150个请求。

每秒新增积压：

\\[ 200-150=50 \\]

30分钟后：

\\[ 50\times1800=90000 \\]

如果系统使用无界队列，将积压90,000个请求。

这不是高可用，而是延迟发生的系统故障。

合理的过载保护包括：

- 限制入口请求速率。
- 限制每个租户的 Token 使用量。
- 限制模型并发。
- 限制等待队列长度。
- 拒绝无法在 Deadline 内完成的请求。
- 将批量任务与交互式请求隔离。

核心原则是：**当系统没有能力完成更多工作时，必须有控制地拒绝，而不是无限接收。**

## **3.7 LLMOps 与传统 MLOps 的区别**

| 维度   | MLOps                       | LLMOps                                     |
| ---- | --------------------------- | ------------------------------------------ |
| 管理对象 | 模型、训练数据、特征                  | 模型、Prompt、RAG、Agent、Tools                  |
| 模型更新 | 经常涉及训练或重新训练                 | 可能只修改 Prompt 或模型路由                         |
| 输入   | 相对结构化                       | 自然语言及复杂上下文                                 |
| 输出   | 分类、预测、数值                    | 文本、结构化结果、工具调用                              |
| 质量评估 | Accuracy、Precision、Recall 等 | Groundedness、Correctness、Safety 等          |
| 成本治理 | 训练及推理资源                     | Token、模型调用、检索及 Agent Steps                 |
| 发布单元 | 模型版本                        | 完整 AI Application Version                  |
| 特殊风险 | Data Drift、Model Drift      | Hallucination、Prompt Injection、Tool Misuse |

LLMOps 并不是简单地在传统 DevOps 平台上增加一个 Prompt 编辑器。

它需要管理整个 AI 应用行为的生命周期。

# **第四阶段：架构设计与技术选型**

## **4.1 整体架构**

以下采用纯文本架构图，能够直接保存到 Markdown 文件，不依赖图片、脚本或额外渲染组件。

```plaintext
                    Web / Mobile / Enterprise API
                                |
                         WAF / Load Balancer
                                |
                        API Gateway / Auth
                                |
                    LLM Application Gateway
                                |
             +------------------+------------------+
             |                  |                  |
       Admission Control   Tenant Policy      Cost Control
             |                  |                  |
             +------------------+------------------+
                                |
                    Application Orchestrator
                                |
           +--------------------+--------------------+
           |                    |                    |
      Chat Service         RAG Service         Agent Runtime
           |                    |                    |
           |             Retrieval Service      Tool Gateway
           |                    |                    |
           |               OpenSearch          Business APIs
           |                    |                    |
           +--------------------+--------------------+
                                |
                          Model Gateway
                                |
              +-----------------+-----------------+
              |                 |                 |
         Provider A        Provider B        Provider C


                    Shared Runtime Infrastructure

        Redis       PostgreSQL       S3       SQS
          |              |            |         |
        Quota         State        Documents   Async Jobs
        Cache         Audit        Datasets    Workers


                       LLMOps Control Plane

       Prompt Registry       Model Registry       Datasets
               |                    |                |
               +--------------------+----------------+
                                    |
                            Evaluation Pipeline
                                    |
                             Release Controller
                                    |
                         Canary / Promote / Rollback
                                    |
                           Runtime Configuration


                       Observability Platform

           OpenTelemetry / Prometheus / Grafana
              LLM Tracing / Evaluation / FinOps
```

## **4.2 为什么要分离 Data Plane 与 Control Plane？**

Data Plane 负责处理实时生产请求。

Control Plane 负责管理运行配置、版本、评估和发布。

如果每个生产请求都必须实时访问 Prompt Registry、Evaluation Platform 和 Release Controller，那么这些管理服务将全部成为生产请求的同步依赖。

一旦 LLMOps 平台故障，整个 AI 应用可能无法继续工作。

合理设计是：

Control Plane 发布经过审批的不可变配置版本，Data Plane 在本地加载 Last Known Good Configuration。

```plaintext
Control Plane
      |
      | Publish configuration version 42
      v
Configuration Distribution
      |
      v
Runtime Local Configuration
      |
      v
Production Request Processing
```

即使 Control Plane 暂时不可用，Data Plane 仍然可以使用最近一次有效配置处理生产请求。

但是必须为紧急安全撤销设置独立机制，不能因为使用本地配置就永久忽略已撤销的权限或模型。

## **4.3 日常 Token 容量计算**

每天2,000,000个逻辑请求。

假设每个请求平均执行一次模型调用：

\\[ Input=2000000\times2000 \\]

\\[ Input=40亿\ Tokens/天 \\]

输出：

\\[ Output=2000000\times500 \\]

\\[ Output=10亿\ Tokens/天 \\]

每日 Input Tokens

# **40亿**

每日 Output Tokens

# **10亿**

30天 Input Tokens

# **1,200亿**

30天 Output Tokens

# **300亿**

这些是基础容量，尚未包含 Agent 多轮调用、Embedding、Evaluation 和 Retry。

## **4.4 峰值 Token 容量计算**

峰值200 RPS：

\\[ RPM=200\times60=12000 \\]

Input TPM：

\\[ 12000\times2000=24000000 \\]

Output TPM：

\\[ 12000\times500=6000000 \\]

因此基础峰值负载为：

| 指标         | 峰值         |
| ---------- | ---------- |
| RPM        | 12,000     |
| Input TPM  | 24,000,000 |
| Output TPM | 6,000,000  |
| Total TPM  | 30,000,000 |

架构师不能仅仅申请12,000 RPM 的 Provider Quota。

还必须验证模型供应商对 Input、Output、预留输出 Tokens、区域及模型部署的具体限额计算方式。

## **4.5 Agent Request Amplification**

假设业务请求组成如下：

| 请求类型    | 流量占比 | 平均 LLM 调用次数 |
| ------- | ---- | ----------- |
| 普通 Chat | 50%  | 1           |
| RAG     | 30%  | 1           |
| Agent   | 20%  | 5           |

平均调用放大系数：

\\[ A=0.5\times1+0.3\times1+0.2\times5 \\]

\\[ A=1.8 \\]

实际模型调用速率：

\\[ 200\times1.8=360\ calls/s \\]

考虑额外10%的重试和流量波动预算：

\\[ 360\times1.1=396\ calls/s \\]

如果每次模型调用仍采用前面的平均 Token 数量，则规划容量为：

| 指标              | 规划容量       |
| --------------- | ---------- |
| Model Calls/s   | 396        |
| Model Calls/min | 23,760     |
| Input TPM       | 47,520,000 |
| Output TPM      | 11,880,000 |
| Total TPM       | 59,400,000 |

实际生产环境中，Agent 的后续调用往往会携带更长的上下文，因此不能长期使用统一的平均 Token 数量。应当按 Workflow 和 Step 分别采集数据。

## **4.6 Model Gateway 实例容量**

假设经过性能测试，一个 Model Gateway Pod 可以在满足延迟目标的情况下，稳定处理200个并发模型请求。

平均模型调用持续10秒：

\\[ 396\times10=3960 \\]

增加25%的并发容量余量：

\\[ 3960\times1.25=4950 \\]

所需正常运行实例数量：

\\[ N=\left\lceil\frac{4950}{200}\right\rceil=25 \\]

但25个实例只满足正常运行需求，没有考虑单 AZ 故障。

假设三个 AZ 均匀部署，每个 AZ 部署13个实例：

\\[ 13\times3=39 \\]

失去一个 AZ 后：

\\[ 13\times2\times200=5200 \\]

仍然高于4,950个规划并发容量。

### **单 AZ 故障容量验证**

Availability Zone A

13 Pods · 2,600 并发容量

Availability Zone B

13 Pods · 2,600 并发容量

Availability Zone C

故障模拟：13 Pods 不可用

故障后剩余容量

# **5,200**

目标规划容量

# **4,950**

这里的200并发/Pod 是教学假设，必须通过实际 Load Test 获得，而不能将它视为 EKS 或 Python 的固定性能指标。

此外，应用实例有足够容量并不意味着 Provider、Redis、数据库、网络和负载均衡器也具有相同的容灾能力。

## **4.7 Model Gateway 的职责**

Model Gateway 不应该只是多个 LLM SDK 的封装。

它是统一的模型访问和资源治理边界。

| 模块                     | 职责             |
| ---------------------- | -------------- |
| Provider Adapter       | 统一不同模型供应商的调用接口 |
| Capability Registry    | 管理模型支持的能力      |
| Model Router           | 根据业务策略选择模型     |
| Token Estimator        | 估算请求 Token 消耗  |
| Rate Limiter           | 限制 RPM、TPM     |
| Concurrency Controller | 限制并发推理         |
| Retry Controller       | 控制重试及 Deadline |
| Circuit Breaker        | 隔离异常 Provider  |
| Fallback Controller    | 选择兼容的备用模型      |
| Usage Metering         | 记录 Token 和费用   |
| Streaming Adapter      | 统一流式响应事件       |
| Policy Enforcement     | 执行数据安全及租户策略    |

### **Model Routing 的正确顺序**

模型路由不应首先选择最便宜或响应最快的模型。

应该首先判断模型是否有资格处理该请求。

```plaintext
Incoming Request
       |
Tenant and Data Policy
       |
Capability Filtering
       |
Context Window Validation
       |
Quality Threshold
       |
Quota and Health Check
       |
Cost and Latency Ranking
       |
Selected Model
```

例如，某个模型虽然便宜，但不支持 Structured Output，或者不符合客户的数据驻留要求，那么它根本不应该进入候选模型集合。

成本优化只能发生在符合业务约束的候选模型之间。

## **4.8 多层限流架构**

单一的 Rate Limiter 无法解决生产级 LLM 平台的资源竞争。

| 限流层级                     | 保护目标          |
| ------------------------ | ------------- |
| Global Rate Limit        | 整个平台          |
| Tenant Rate Limit        | 多租户公平性        |
| User Rate Limit          | 单用户异常流量       |
| Model RPM Limit          | 模型请求配额        |
| Model TPM Limit          | 模型 Token 配额   |
| Concurrent Request Limit | 网络及推理资源       |
| Agent Step Limit         | 防止 Agent 无限执行 |
| Monetary Budget          | 防止成本失控        |

### **Token Reservation**

假设一个请求预计包含2,000个 Input Tokens，允许最多生成1,000个 Output Tokens。

平台可以在调用模型前预留3,000个 Tokens 对应的预算。

实际生成400个 Output Tokens 后：

\\[ ActualUsage=2000+400=2400 \\]

释放未使用的600个预留 Tokens。

需要注意：平台内部的预算预留机制与 Provider 实际计算 TPM 的方式不一定相同。两者需要分别管理。

对于超时且无法确定真实 Token 消耗的调用，应保留待对账状态，而不是立即假设消耗为零。

## **4.9 多租户资源隔离**

假设租户 A 突然启动大规模文档分析任务。

如果交互式请求和批量任务共享相同的模型配额、Worker Pool 和连接资源，那么租户 A 可能影响其他499家企业客户。

这属于 Noisy Neighbor Problem。

合理设计需要区分：

| 资源池              | 主要任务               |
| ---------------- | ------------------ |
| Interactive Pool | Chat、实时 RAG        |
| Agent Pool       | 多步骤 Agent Workflow |
| Batch Pool       | 批量文档分析             |
| Embedding Pool   | 文档向量化              |
| Evaluation Pool  | 离线质量评估             |

各资源池拥有独立的并发限制和资源预算。

对于重要企业客户，还可以使用专属模型配额、专属 Worker Pool 或独立部署。

这就是 Bulkhead Pattern 在 LLM 平台中的具体应用。

# **第五阶段：权衡、替代方案与架构决策**

## **5.1 托管模型 API 还是自建 GPU Inference？**

| 维度     | 托管模型 API      | 自建 GPU Inference |
| ------ | ------------- | ---------------- |
| 初始建设成本 | 较低            | 较高               |
| GPU 运维 | 供应商负责         | 企业负责             |
| 模型控制能力 | 有限            | 较强               |
| 扩容     | 受供应商配额约束      | 受 GPU 供应及调度约束    |
| 数据控制   | 依赖供应商协议       | 可获得更强控制          |
| 成本结构   | 按 Token 或容量付费 | GPU 时间及基础设施      |
| 技术复杂度  | 较低            | 较高               |
| 模型选择   | 供应商支持范围       | 可部署兼容的开放权重模型     |

本题初期选择托管模型 API，因为公司需要尽快建立统一的企业 AI 平台，并降低 GPU 基础设施运维复杂度。

但对于稳定、高频、可使用较小模型完成的业务，可以进一步评估 vLLM、SGLang 等自建推理方案。

是否自建不能只比较单 Token 标价，还要考虑 GPU Utilization、冗余容量、运维人力、模型质量和流量波动。

## **5.2 LangChain、LangGraph 与 Model Gateway 的关系**

这三个概念不能混为一谈。

| 组件            | 主要职责                        |
| ------------- | --------------------------- |
| LangChain     | AI 应用组件集成及组合                |
| LangGraph     | 有状态、多步骤 Workflow 和 Agent 编排 |
| Model Gateway | 模型访问、路由、配额及可靠性治理            |
| LangSmith     | AI 应用追踪、评估及实验管理等能力          |

LangGraph 可以决定下一步执行 Retrieval、LLM 还是 Tool。

但它不应该承担整个平台的全局 Token Quota、租户预算和 Provider 级资源治理。

同样，Model Gateway 不应该理解每个 Agent 的完整业务状态机。

职责分离能够降低框架替换成本，也可以避免所有 AI 应用被绑定到某一个 Orchestration Framework。

## **5.3 SSE 还是 WebSocket？**

| 维度           | SSE        | WebSocket    |
| ------------ | ---------- | ------------ |
| 通信方向         | 主要为服务端向客户端 | 双向           |
| 协议复杂度        | 较低         | 较高           |
| 文本 Streaming | 适合         | 适合           |
| 实时语音交互       | 能力有限       | 更适合双向流       |
| 基础设施         | 基于 HTTP    | 需要支持协议升级及长连接 |
| 本题选择         | 主要方案       | 特殊场景使用       |

对于普通 LLM Chat，用户提交一次请求，服务端持续返回 Tokens。

SSE 已经能够满足需求。

如果未来需要实时语音、用户在生成过程中不断发送事件或复杂的双向协作，再考虑 WebSocket。

不能因为 WebSocket 看起来更先进就默认使用它。

## **5.4 SQS 还是 Kafka？**

本题选择 SQS 处理文档摄取、Embedding、批量任务和离线评估。

主要原因是这些业务更接近 Task Queue：

- Worker 领取任务。
- 执行任务。
- 成功后确认。
- 失败后重新投递。
- 多次失败进入 DLQ。

Kafka 更适合需要长期保留事件、事件重放、多独立 Consumer Group 和事件流处理的场景。

| 场景                     | 选择          |
| ---------------------- | ----------- |
| 文档 Embedding Job       | SQS         |
| 批量文档摘要                 | SQS         |
| Offline Evaluation Job | SQS         |
| 多消费者业务事件流              | Kafka 可作为候选 |
| 长期事件重放                 | Kafka 可作为候选 |

不应该仅仅因为系统需要异步处理，就引入 Kafka。

## **5.5 pgvector 还是 OpenSearch？**

| 维度            | pgvector                    | OpenSearch |
| ------------- | --------------------------- | ---------- |
| 运维复杂度         | 较低，尤其已有 PostgreSQL 时        | 相对较高       |
| 向量检索          | 支持                          | 支持         |
| 全文检索          | PostgreSQL Full Text Search | 成熟搜索引擎能力   |
| Hybrid Search | 可以实现                        | 适合搜索型工作负载  |
| 扩展方式          | 依赖 PostgreSQL 架构            | 分布式搜索集群    |
| 业务事务集成        | 较方便                         | 通常需要额外同步机制 |

本题具有千万级文档、Hybrid Search、多租户检索及独立扩容需求，因此选择 OpenSearch 作为参考方案。

但不能单凭文档数量断定 pgvector 无法满足需求。最终选择仍需要通过 Recall、Latency、Index Size、过滤条件和运营成本的 Benchmark 验证。

# **第六阶段：详细技术实现方案**

## **6.1 交互式 LLM 请求的完整生命周期**

```plaintext
Client
  |
  | POST /v1/chat/completions
  v
API Gateway
  |
  | Authenticate
  | Resolve tenant identity
  v
Admission Controller
  |
  | Check tenant quota
  | Reserve request budget
  v
Application Orchestrator
  |
  | Resolve application version
  | Load conversation
  | Execute retrieval if required
  | Build prompt
  v
Model Gateway
  |
  | Select eligible model
  | Reserve model capacity
  | Acquire concurrency permit
  v
LLM Provider
  |
  | Stream tokens
  v
Streaming Response
  |
  | Persist result and usage
  | Release reserved resources
  v
Client
```

每个请求应具有统一的 Request ID 和 Trace ID。

在整个请求生命周期中，需要明确资源的申请、占用、释放及失败后的清理责任。

尤其不能在 Streaming Connection 中断后遗忘释放 Semaphore Permit。

## **6.2 API Contract**

交互式请求：

| 字段              | 说明              |
| --------------- | --------------- |
| requestId       | 请求标识            |
| conversationId  | Conversation 标识 |
| applicationId   | AI 应用标识         |
| message         | 用户输入            |
| stream          | 是否启用 Streaming  |
| maxOutputTokens | 最大输出 Token 数量   |

Tenant ID 应从经过验证的身份凭证和服务端授权上下文中获取，而不是直接信任客户端提交的 Tenant ID。

Streaming Event Contract：

| Event              | 含义      |
| ------------------ | ------- |
| response.started   | 请求开始    |
| response.delta     | 增量文本    |
| response.citation  | 引用来源    |
| tool.status        | 工具执行状态  |
| response.completed | 回答正常完成  |
| response.failed    | 回答失败或中断 |

HTTP 200 仅表示 Streaming HTTP Response 已经建立。

如果后续模型调用失败，通常无法重新修改已经发送的 HTTP Status Code，因此必须通过应用层终止事件表达最终状态。

## **6.3 Timeout Budget**

假设交互式请求具有25秒的绝对 Deadline，而业务 P95 完成目标为20秒。

可将内部预算分配为：

| 阶段              | 预算上限  |
| --------------- | ----- |
| Gateway 及鉴权     | 200ms |
| Retrieval       | 500ms |
| Prompt 构建及安全检查  | 300ms |
| 模型排队            | 500ms |
| Model Inference | 22秒   |
| 完成处理            | 500ms |
| 预留余量            | 1秒    |

关键原则是 Deadline Propagation。

假设请求已经消耗20秒，剩余 Deadline 为5秒。

此时下游调用不能重新获得一个完整的22秒 Timeout，否则整体请求时间可能远远超过业务契约。

Retry、Fallback 和 Tool Calling 都必须使用剩余时间预算。

## **6.4 Retry、Circuit Breaker 与 Fallback**

### **Retry 分类**

| 错误                      | 处理策略                     |
| ----------------------- | ------------------------ |
| HTTP 400                | 通常不重试                    |
| HTTP 401/403            | 不进行普通自动重试，检查配置或授权        |
| HTTP 429                | 根据 Retry-After、配额及剩余预算处理 |
| HTTP 500/503            | 满足条件时有限重试                |
| Connection Timeout      | 判断是否适合重试                 |
| Streaming 中断            | 不透明地拼接另一模型的输出            |
| Context Window Exceeded | 调整上下文或明确失败               |

### **Retry Amplification**

如果 Gateway、Orchestrator 和 Provider SDK 各自最多执行三次尝试，那么一个逻辑调用最多可能产生：

\\[ 3\times3\times3=27 \\]

次底层调用。

这会导致：

- Provider 过载。
- 成本暴涨。
- 请求延迟增加。
- Circuit Breaker 判断复杂化。
- 故障向其他 Provider 扩散。

因此应明确一个主要的 Retry Owner，并设置全局 Retry Budget。

### **Circuit Breaker**

```plaintext
CLOSED
  |
  | Failure threshold exceeded
  v
OPEN
  |
  | Cooldown completed
  v
HALF-OPEN
  |
  +-- Probe succeeds --> CLOSED
  |
  +-- Probe fails ----> OPEN
```

Circuit Breaker 应按 Provider、Model、Region 或 Deployment 等实际故障边界划分。

不能因为某一个模型故障，就无条件停止调用同一供应商的所有健康模型。

### **Fallback 的前置条件**

备用模型必须满足：

- 数据安全策略。
- Context Window 要求。
- Structured Output 要求。
- Tool Calling 能力。
- 最低质量门槛。
- 可用配额。
- 剩余 Deadline。

Fallback 不是简单地维护一个模型名称列表。

## **6.5 RAG 文档摄取架构**

```plaintext
Document Upload
      |
      v
S3 Document Storage
      |
      v
Durable Ingestion Job
      |
      v
SQS
      |
      v
Document Parsing Worker
      |
      v
Chunking
      |
      v
Embedding
      |
      v
OpenSearch Index
      |
      v
Publish Document Version
```

文档处理通常不适合放在用户上传请求的同步事务中。

用户上传完成后，系统返回已接收状态，后台执行解析、Chunking、Embedding 和索引。

文档元数据和摄取任务可以通过 Transactional Outbox 保证持久化状态与消息发布之间的可靠衔接。

### **Document Version Management**

假设 Document A 从 Version 1 更新到 Version 2。

如果先删除 Version 1，再逐步写入 Version 2，更新期间可能出现检索空窗。

如果直接写入 Version 2，而没有版本控制，则检索可能同时返回两个版本。

更合理的方式是：

1. 保留当前可检索版本。
2. 后台完整构建新版本的 Chunks。
3. 验证 Chunk 数量及索引状态。
4. 发布新的 Active Version。
5. 检索时校验 Active Version。
6. 后台清理旧版本。

必须明确 PostgreSQL 元数据与 OpenSearch 之间不是天然的原子事务。

因此 Retrieval Service 应当根据权威版本信息校验候选文档，避免把已经撤销的版本作为有效上下文返回。

## **6.6 Vector Database 容量计算**

假设：

| 参数              | 数值              |
| --------------- | --------------- |
| 文档数量            | 10,000,000      |
| 平均每份文档 Chunk 数量 | 10              |
| 向量维度            | 1,536           |
| 每个维度            | Float32，4 Bytes |

总向量数量：

\\[ 10000000\times10=100000000 \\]

即1亿个向量。

原始向量大小：

\\[ 100000000\times1536\times4 \\]

\\[ =614400000000\ Bytes \\]

约614.4 GB。

如果暂时采用2倍索引及元数据空间系数，再保留一个完整副本：

\\[ 614.4\times2\times2=2457.6GB \\]

约2.46 TB。

这仍然只是初步估算，不包含所有原始文档、快照、索引重建空间和运行时内存。

实际容量取决于 HNSW 参数、向量压缩、字段存储、Segment Merge、Shard Distribution 和查询模式。

## **6.7 Embedding Pipeline 容量**

每天100,000份新增或更新文档，每份10个 Chunks。

\\[ 100000\times10=1000000 \\]

每天需要生成100万个 Embeddings。

平均处理速率：

\\[ \frac{1000000}{86400}\approx11.57/s \\]

但平均吞吐量不能证明满足5分钟内可检索的 SLO。

假设某次批量更新产生100,000个 Chunks，要求5分钟内完成处理：

\\[ \frac{100000}{300}\approx333.3/s \\]

因此必须按照 Burst Traffic 和 Queue Age 规划 Worker 容量，而不是只按照日平均吞吐量扩容。

## **6.8 RAG Retrieval Pipeline**

```plaintext
User Query
    |
Query Validation
    |
Tenant and ACL Context
    |
Query Embedding
    |
Hybrid Search
    |
Candidate Retrieval
    |
Authorization / Version Validation
    |
Reranking
    |
Context Selection
    |
Prompt Construction
    |
LLM Generation
    |
Citation Validation
```

### **Hybrid Search**

Vector Search 擅长语义相似性。

Keyword Search 擅长精确名称、产品编号、专业术语和错误代码。

例如用户搜索：

`ERR_AUTH_1042`

精确 Keyword Search 可能比纯向量检索更有效。

而用户搜索：

“为什么我的账号无法进入系统？”

语义检索可能找到没有出现完全相同文字的相关文档。

Hybrid Search 结合两者，并可通过 Reranker 进一步提高相关性。

### **Context Budget**

假设模型 Context Window 为32,000 Tokens：

| 内容                   | Token Budget |
| -------------------- | ------------ |
| System Prompt        | 1,000        |
| Conversation History | 4,000        |
| User Query           | 1,000        |
| Tool Schema          | 2,000        |
| Reserved Output      | 4,000        |
| RAG Context          | 20,000       |
| 合计                   | 32,000       |

实际设计还应预留 Token Estimation Error 和协议开销。

不能无限增加 Top-K 来追求 Retrieval Recall，因为更多 Chunks 也可能增加噪声、延迟、成本和 Prompt Injection 风险。

## **6.9 Agent Runtime 与 LangGraph**

假设企业 AI Agent 需要完成以下业务：

用户提出客户退款申请，Agent 查询订单、检查退款资格、请求用户确认，然后执行退款。

不能把整个流程设计成一个无限循环的 LLM Tool Calling。

应该采用具有明确状态和转换条件的 Workflow。

```plaintext
START
  |
  v
Understand Request
  |
  v
Retrieve Order
  |
  v
Validate Refund Eligibility
  |
  +-- Not eligible --> Explain Rejection --> END
  |
  v
Request Human Approval
  |
  +-- Rejected --> END
  |
  v
Execute Refund
  |
  v
Verify Refund Result
  |
  v
Generate Response
  |
  v
END
```

LangGraph 的价值在于管理：

| 能力               | 作用               |
| ---------------- | ---------------- |
| State            | 保存 Workflow 当前状态 |
| Node             | 表示一个执行步骤         |
| Edge             | 定义状态转换           |
| Conditional Edge | 根据结果决定下一步        |
| Checkpoint       | 持久化执行进度          |
| Interrupt        | 暂停并等待人工确认        |
| Resume           | 从持久化状态恢复执行       |

LLM 可以参与理解意图和生成内容，但退款资格、用户权限和退款金额等关键业务规则应由确定性代码及业务服务验证。

## **6.10 Checkpoint 不等于 Exactly-once**

考虑以下故障：

```plaintext
Agent calls Refund API
          |
Refund successfully committed
          |
Agent process crashes
          |
Checkpoint not saved
          |
Agent restarts
          |
Refund API called again
```

即使 LangGraph 支持 Checkpoint，也无法自动保证外部退款操作只执行一次。

原因是 Agent Checkpoint 与外部业务事务通常不属于同一个原子事务。

因此必须引入业务幂等性。

### **Tool Execution Record**

| 字段                | 作用          |
| ----------------- | ----------- |
| operationId       | 稳定的业务操作标识   |
| tenantId          | 租户          |
| workflowId        | Workflow 实例 |
| toolName          | 工具名称        |
| payloadHash       | 请求参数摘要      |
| status            | 执行状态        |
| externalReference | 外部系统业务标识    |
| result            | 已确认执行结果     |
| createdAt         | 创建时间        |
| updatedAt         | 更新时间        |

状态模型：

```plaintext
PENDING
   |
IN_PROGRESS
   |
   +--> SUCCEEDED
   |
   +--> FAILED
   |
   +--> UNKNOWN
```

UNKNOWN 表示外部调用超时或连接中断，无法确认业务操作是否已经执行。

不能直接将 UNKNOWN 当成 FAILED 并重新执行。

应当通过外部系统的 Idempotency Key、状态查询或人工对账确认结果。

如果外部系统既不支持幂等，也不支持查询，那么架构无法承诺任意故障下的 Exactly-once Side Effect。这属于必须向业务方说明的系统能力边界。

## **6.11 Prompt Registry**

Prompt 不应该只是散落在 Python 文件或环境变量中的字符串。

生产级 Prompt Registry 至少需要管理：

| 字段               | 说明        |
| ---------------- | --------- |
| promptId         | Prompt 标识 |
| version          | 不可变版本     |
| template         | Prompt 模板 |
| inputSchema      | 输入参数约束    |
| outputSchema     | 输出契约      |
| compatibleModels | 兼容模型      |
| owner            | 责任人       |
| evaluationRunId  | 评估记录      |
| approvalStatus   | 审批状态      |
| contentHash      | 内容完整性标识   |

版本生命周期：

```plaintext
DRAFT
  |
EVALUATED
  |
APPROVED
  |
CANARY
  |
PRODUCTION
  |
RETIRED
```

生产请求必须能够追溯到具体 Prompt Version，而不是只记录一个可变的 Prompt Name。

## **6.12 AI Application Version**

只管理 Prompt Version 仍然不足以实现可追溯的 AI 应用发布。

一个完整的 AI Application Release 应当包含：

| 组件                      | 版本示例         |
| ----------------------- | ------------ |
| Application Code        | 3.8.1        |
| System Prompt           | 42           |
| Model Deployment        | model-a-v3   |
| Embedding Model         | embedding-v2 |
| Retrieval Configuration | 12           |
| Chunking Configuration  | 5            |
| Reranker                | reranker-v2  |
| Tool Schema             | 8            |
| Agent Graph             | 17           |
| Safety Policy           | 6            |
| Evaluation Dataset      | 2026-12-v4   |

如果只回滚 Prompt，但 Retrieval Configuration、Tool Schema 和 Model 已经发生变化，系统可能无法恢复此前的业务行为。

因此应当以完整的 AI Application Manifest 作为发布和回滚单元。

对于供应商未提供不可变版本的模型，还需要记录可获得的部署标识、调用时间和模型元数据，并承认完全重现历史输出可能无法保证。

## **6.13 Evaluation Pipeline**

LLM 输出具有概率性，不能仅依赖传统 Unit Test。

评估体系应分为四个层级。

| 层级                    | 评估对象                           |
| --------------------- | ------------------------------ |
| Component Evaluation  | Retrieval、Reranker、Prompt、Tool |
| End-to-End Evaluation | 完整用户请求                         |
| Regression Evaluation | 新旧版本对比                         |
| Online Evaluation     | 生产环境实际质量                       |

### **Golden Dataset**

假设建立2,000条经过人工标注的测试样本。

| 测试类别                | 样本数量 |
| ------------------- | ---- |
| 普通知识问答              | 500  |
| RAG Grounded Answer | 500  |
| 无答案问题               | 200  |
| Structured Output   | 200  |
| Tool Calling        | 200  |
| Prompt Injection    | 200  |
| 多租户安全               | 100  |
| 多轮 Conversation     | 100  |

### **Evaluation Metrics**

| 指标                       | 含义             |
| ------------------------ | -------------- |
| Recall\@K                | 相关文档是否被检索到     |
| Precision\@K             | 检索结果中相关文档的比例   |
| MRR                      | 首个相关结果的排名质量    |
| Groundedness             | 回答是否得到检索证据支持   |
| Answer Correctness       | 回答是否符合参考事实     |
| Answer Relevance         | 是否回答了用户的问题     |
| Citation Accuracy        | 引用是否支持对应内容     |
| Tool Selection Accuracy  | 是否选择正确工具       |
| Tool Argument Accuracy   | 工具参数是否正确       |
| Task Completion Rate     | Agent 是否完成业务任务 |
| Refusal Accuracy         | 是否正确拒绝不应回答的问题  |
| Cost per Successful Task | 每个成功任务的实际成本    |

### **Recall\@K 示例**

某个问题具有5份已知相关文档。

系统返回前10个结果，其中包含4份相关文档。

\\[ Recall\@10=\frac{4}{5}=80\\% \\]

\\[ Precision\@10=\frac{4}{10}=40\\% \\]

Recall 和 Precision 衡量的是不同问题。

不能因为 Recall 高就认定 Retrieval 效果一定好，因为大量不相关文档可能进入上下文。

### **LLM-as-a-Judge**

可以使用 LLM 对回答的相关性、正确性和 Groundedness 进行评估。

但 Judge 本身也是概率性模型，可能存在：

- Position Bias。
- Verbosity Bias。
- Self-preference Bias。
- 对专业事实的错误判断。
- Prompt Injection 干扰。

因此需要使用人工标注数据校准 Judge，并将确定性检查与人工评估结合。

安全、授权和资金操作等关键不变量不能仅依赖 LLM-as-a-Judge。

## **6.14 发布门禁与 Canary Release**

假设当前 Production Version 为 V1，候选版本为 V2。

| 指标                         | V1      | V2      | 发布门槛        |
| -------------------------- | ------- | ------- | ----------- |
| Answer Correctness         | 91%     | 93%     | ≥90%，且无显著退化 |
| Groundedness               | 95%     | 96%     | ≥95%        |
| Recall\@10                 | 90%     | 92%     | ≥90%        |
| Structured Output Validity | 99.7%   | 99.9%   | ≥99.5%      |
| 安全测试违规                     | 0       | 0       | 0           |
| TTFT P95                   | 2.1s    | 2.3s    | ≤2.5s       |
| 平均任务成本                     | €0.0020 | €0.0021 | 增幅≤10%      |

候选版本满足离线门禁后，才进入线上灰度。

| 阶段                | 新版本流量   |
| ----------------- | ------- |
| Shadow Evaluation | 不影响正式回答 |
| Canary 1          | 1%      |
| Canary 2          | 5%      |
| Canary 3          | 25%     |
| Canary 4          | 50%     |
| Production        | 100%    |

每个阶段需要达到最低样本量和观察时间。

不能仅因为运行了五分钟没有报错，就认定模型质量没有退化。

Shadow Traffic 也不能直接复制具有业务副作用的 Tool Execution，否则可能导致重复退款、重复下单等问题。

## **6.15 LLM Observability**

传统应用通常关注：

- Logs。
- Metrics。
- Traces。

LLM 应用还需要关注模型行为和生成质量。

### **Distributed Trace**

```plaintext
Trace: User AI Request
  |
  +-- Authentication
  |
  +-- Admission Control
  |
  +-- RAG Retrieval
  |      |
  |      +-- Query Embedding
  |      +-- Vector Search
  |      +-- Reranking
  |
  +-- Model Inference
  |      |
  |      +-- Provider Request
  |      +-- First Token
  |      +-- Streaming Completion
  |
  +-- Tool Execution
  |
  +-- Usage Settlement
```

每个 Span 应记录必要的模型、版本、耗时、错误类别和 Token Usage。

### **核心监控指标**

| 指标类别        | 具体指标                              |
| ----------- | --------------------------------- |
| Traffic     | RPS、RPM、TPM                       |
| Latency     | TTFT、TPOT、End-to-End Latency      |
| Errors      | Provider Error、Timeout、429        |
| Saturation  | In-flight Requests、Queue Depth    |
| Reliability | Retry Rate、Fallback Rate          |
| RAG         | Retrieval Latency、Recall Sampling |
| Agent       | Step Count、Tool Error Rate        |
| Quality     | Groundedness、Correctness          |
| Cost        | Token Cost、Cost per Task          |
| Security    | Unauthorized Tool Attempts        |

不能默认记录完整 Prompt、Conversation、文档内容和模型输出，因为它们可能包含企业机密或个人信息。

应采用 Redaction、Sampling、Access Control 和 Retention Policy。

Prometheus Metrics 也不适合无限制地使用 User ID、Request ID 或所有 Tenant ID 作为 Label，否则可能产生 High Cardinality 问题。

## **6.16 LLM FinOps**

本题每月模型成本上限为150,000欧元。

假设模型价格如下，纯粹用于教学计算，并非任何供应商的当前报价。

| 模型    | Input / 百万 Tokens | Output / 百万 Tokens |
| ----- | ----------------- | ------------------ |
| 高能力模型 | €3.00             | €15.00             |
| 经济型模型 | €0.30             | €1.50              |

按照之前计算的基础月度 Token 数量：

- Input：1,200亿 Tokens。
- Output：300亿 Tokens。

如果全部使用高能力模型：

\\[ 120000\times3+30000\times15 \\]

\\[ =810000\ EUR/月 \\]

如果全部使用经济型模型：

\\[ 120000\times0.3+30000\times1.5 \\]

\\[ =81000\ EUR/月 \\]

但加入1.8倍 Request Amplification：

\\[ 81000\times1.8=145800 \\]

如果再增加10%的调用余量：

\\[ 145800\times1.1=160380 \\]

| 场景             | 预计月度成本   |
| -------------- | -------- |
| 全部高能力模型，基础调用   | €810,000 |
| 全部经济型模型，基础调用   | €81,000  |
| 经济型模型，1.8倍调用放大 | €145,800 |
| 再加入10%调用余量     | €160,380 |
| 业务预算           | €150,000 |

**重要发现：即使全部使用经济型模型，原始业务需求也可能超过成本预算。**

架构师不能隐瞒这个矛盾，更不能简单承诺通过 Redis Cache 就一定能够解决。

### **成本优化方案**

| 策略                     | 优化目标            |
| ---------------------- | --------------- |
| Model Routing          | 简单任务使用低成本模型     |
| Prompt Compression     | 减少 Input Tokens |
| Context Pruning        | 删除无关上下文         |
| Output Limit           | 控制生成长度          |
| Semantic Cache         | 复用适合缓存的结果       |
| Prompt Caching         | 利用供应商支持的前缀缓存    |
| Agent Step Limit       | 限制重复模型调用        |
| Batch Inference        | 利用适合异步任务的定价     |
| Retrieval Optimization | 减少无效上下文         |
| Deterministic Logic    | 用普通代码替代不必要的模型调用 |

假设通过优化，将平均调用放大系数从1.8降低到1.3。

再假设95%的 Token 流量使用经济型模型，5%使用高能力模型，并保留10%额外调用余量。

\\[ C=(81000\times0.95+810000\times0.05) \times1.3\times1.1 \\]

\\[ C=167953.5\ EUR/月 \\]

仍然超出预算。

如果进一步通过上下文和输出优化减少15%的加权 Token 成本：

\\[ 167953.5\times0.85=142760.475 \\]

才有可能进入150,000欧元预算范围。

但此时剩余预算仅约7,240欧元，还需要覆盖约定范围内的 Embedding、Evaluation 等模型调用。

因此，这个方案只是一个需要验证的成本假设，而不是已经证明可行的成本承诺。

## **6.17 Security Architecture**

LLM 应用的核心安全原则是：

**LLM 输出属于不可信数据，不属于可信控制指令。**

### **Prompt Injection**

企业知识库中可能存在恶意文档，要求模型忽略原有规则、访问其他客户数据或者执行未授权操作。

即使模型受到这些内容影响，系统也不能允许其突破真正的权限边界。

```plaintext
Untrusted User Input
         |
Untrusted Retrieved Documents
         |
         v
        LLM
         |
Untrusted Tool Proposal
         |
         v
Trusted Policy Enforcement
         |
Schema Validation
         |
Authorization
         |
Business Rule Validation
         |
Human Approval if required
         |
         v
Authorized Tool Execution
```

### **Tool Gateway**

每次 Tool Execution 必须验证：

| 检查                  | 目的        |
| ------------------- | --------- |
| Tool Allowlist      | 防止调用未注册工具 |
| Identity            | 确认执行主体    |
| Tenant Scope        | 防止跨租户操作   |
| Authorization       | 验证业务权限    |
| Schema Validation   | 验证参数结构    |
| Business Validation | 验证业务规则    |
| Idempotency         | 防止重复执行    |
| Human Approval      | 控制高风险操作   |
| Audit               | 记录执行结果    |

System Prompt 可以改善模型行为，但不能替代 Authorization。

### **RAG 租户隔离**

错误方案是：

先检索所有企业文档，再要求 LLM 只回答当前租户的数据。

正确方案是在 Retrieval 阶段就强制执行 Tenant Filter 和 Document ACL，并在返回上下文之前再次验证授权。

对于高安全要求的企业客户，还可以使用独立 Index、独立数据存储或独立部署。

### **数据驻留**

部署 EKS 在欧洲，并不自动意味着所有数据都在欧洲处理。

还必须检查：

- Model Inference Region。
- Provider 数据保留策略。
- Cross-region Inference Routing。
- Evaluation Platform。
- Trace Storage。
- Backup Location。
- 第三方 Tool API。

这些都是实际的数据处理边界。

## **6.18 Kubernetes 部署及自动扩容**

| 服务                | 主要扩容指标                                   |
| ----------------- | ---------------------------------------- |
| API Gateway       | RPS、Active Connections                   |
| Model Gateway     | In-flight Requests、Streaming Connections |
| RAG Service       | Retrieval RPS、Latency                    |
| Agent Runtime     | Active Workflows                         |
| Ingestion Worker  | Queue Age、Queue Depth                    |
| Embedding Worker  | Pending Chunks、Token Capacity            |
| Evaluation Worker | Evaluation Backlog                       |

对于 Model Gateway，只根据 CPU Utilization 扩容通常不够。

因为大量请求可能处于 I/O Waiting 状态，CPU 使用率只有20%，但所有连接和并发配额已经耗尽。

应当使用与真实瓶颈相关的 Custom Metrics。

同时需要注意：扩容 Model Gateway 不会自动增加外部 Provider 的 TPM 配额。

如果 Provider 已经达到限额，继续增加 Pod 可能只会产生更多429错误。

## **6.19 Graceful Shutdown**

Kubernetes 在滚动部署或缩容时，可能终止正在处理 Streaming Response 的 Pod。

正确的关闭流程应当是：

```plaintext
Pod termination initiated
          |
Stop accepting new requests
          |
Remove from service routing
          |
Drain existing connections
          |
Persist workflow state
          |
Cancel or finish remaining requests
          |
Release resources
          |
Process exits
```

需要协调 Readiness Probe、Load Balancer Deregistration、Termination Grace Period 和请求 Deadline。

Pod Disruption Budget 可以限制部分自愿中断，但不能保证 Pod 在节点或 AZ 突然故障时继续运行。

因此 Streaming 中断恢复和 Agent Checkpoint 仍然不可缺少。

## **6.20 Disaster Recovery**

### **数据恢复分类**

| 数据                    | 恢复要求        |
| --------------------- | ----------- |
| Tenant Configuration  | 必须恢复        |
| Conversation History  | 按业务 RPO 恢复  |
| Prompt Registry       | 必须恢复        |
| Application Manifest  | 必须恢复        |
| Agent Checkpoint      | 必须恢复        |
| Tool Execution Record | 必须恢复或完成外部对账 |
| 原始企业文档                | 必须恢复        |
| Vector Index          | 恢复或重建       |
| Redis Cache           | 通常允许重建      |
| 临时 Streaming Buffer   | 通常允许丢失      |
| Evaluation Dataset    | 必须恢复        |

本题要求区域级 RTO ≤30分钟。

但是1亿个向量的索引不可能在没有容量验证的情况下，被假设为30分钟内可以重新构建。

因此如果完整 RAG 服务属于30分钟恢复目标，就需要预先维护备用区域的可用索引或经过验证的快速恢复方案。

### **Active-Passive 区域架构**

```plaintext
Primary European Region
        |
        +-- Application Runtime
        +-- PostgreSQL
        +-- OpenSearch
        +-- S3
        |
        | Replication
        v
Secondary European Region
        |
        +-- Standby Runtime
        +-- Database Replica
        +-- Search Index Replica
        +-- Replicated Documents
```

区域切换必须包含：

- 停止或隔离原区域写入。
- 验证数据库恢复点。
- 提升备用数据库。
- 验证模型配额。
- 恢复应用路由。
- 恢复未完成 Workflow。
- 对账 UNKNOWN 状态的 Tool Execution。
- 防止 Split Brain。

RPO ≤5分钟不代表所有业务操作都可以安全丢失5分钟。

对于退款等外部业务副作用，必须依赖稳定的幂等标识和外部系统对账，避免区域恢复后重复执行。

# **第七阶段：测试与可量化验收**

## **7.1 测试体系**

| 测试类型             | 主要验证目标                    |
| ---------------- | ------------------------- |
| Unit Test        | 确定性业务逻辑                   |
| Contract Test    | Provider Adapter、Tool API |
| Integration Test | 数据库、Redis、SQS、OpenSearch  |
| Evaluation Test  | AI 输出质量                   |
| Load Test        | 正常及峰值吞吐量                  |
| Stress Test      | 系统容量极限                    |
| Soak Test        | 长时间资源泄漏                   |
| Chaos Test       | 故障隔离及恢复                   |
| Security Test    | 授权、租户隔离、Prompt Injection  |
| DR Test          | RPO、RTO                   |
| Cost Test        | Token 及费用预算               |

## **7.2 实验一：峰值负载测试**

**测试条件**

| 参数                    | 数值      |
| --------------------- | ------- |
| 逻辑请求速率                | 200 RPS |
| 持续时间                  | 30分钟    |
| 总逻辑请求                 | 360,000 |
| 平均调用放大系数              | 1.8     |
| 平均 Input Tokens/Call  | 2,000   |
| 平均 Output Tokens/Call | 500     |

测试应使用 Open-loop Load Generation，使请求到达速率不因服务变慢而自动下降。

否则可能出现 Coordinated Omission，导致测得的延迟比真实用户体验更乐观。

**验收标准**

| 指标          | 目标          |
| ----------- | ----------- |
| TTFT P95    | ≤2.5秒       |
| 交互式完成时间 P95 | ≤20秒        |
| Gateway P99 | ≤200ms      |
| 资源积压        | 不持续增长       |
| 内存使用        | 不持续泄漏       |
| 并发 Permit   | 请求结束后正确释放   |
| 租户配额        | 不被突破        |
| 请求成功率       | 满足预先定义的测试门槛 |

必须分别执行模拟 Provider 测试和真实 Provider 测试。

模拟测试可以验证应用自身容量，但不能证明真实模型供应商的延迟、配额和可靠性。

## **7.3 实验二：Provider 完全故障**

测试过程：

1. Provider A 正常承担生产流量。
2. 注入连接失败及 HTTP 503。
3. 持续发送正常业务流量。
4. 观察 Circuit Breaker。
5. 检查 Provider B 的接管能力。
6. 恢复 Provider A。
7. 验证 Half-open 和流量恢复。

验收要求：

| 指标                  | 目标          |
| ------------------- | ----------- |
| 故障路由隔离              | 10秒内停止分配新请求 |
| Retry Amplification | 不超过预设预算     |
| 备用模型                | 满足能力及合规要求   |
| 已输出部分内容的请求          | 明确报告中断      |
| 未提交输出的兼容请求          | 在剩余预算内尝试恢复  |
| 其他健康模型              | 不受不必要影响     |

如果 Provider B 没有足够的备用配额，必须将此视为容量设计缺陷，而不是 Circuit Breaker 实现缺陷。

## **7.4 实验三：Provider 延迟持续上升**

假设正常模型调用时间为10秒，逐步增加到30秒。

预期观察：

| 指标                 | 预期行为         |
| ------------------ | ------------ |
| In-flight Requests | 上升但受并发限制     |
| Queue Depth        | 达到上限后不继续无限增长 |
| Deadline Exceeded  | 受控增加         |
| Rate Limiting      | 开始保护系统       |
| Memory             | 保持在安全范围      |
| Healthy Provider   | 在可用容量内接收兼容流量 |
| Batch Workload     | 被限制或暂停       |

测试目标不是要求在任意外部故障下所有请求仍然成功，而是证明系统不会发生无界资源消耗和级联崩溃。

## **7.5 实验四：Streaming Connection 中断**

分别测试：

| 故障时机               | 预期结果                |
| ------------------ | ------------------- |
| First Token 之前     | 可以受控 Retry/Fallback |
| 输出100 Tokens 后     | 返回明确的中断状态           |
| 客户端主动断开            | 取消下游请求或执行必要清理       |
| Pod 被终止            | 客户端能够识别回答未完成        |
| Provider 已完成但客户端断开 | 正确记录 Usage 及完成状态    |

重点检查 Socket、Connection Pool、Semaphore、Memory Buffer 和 Token Reservation 是否得到释放或结算。

## **7.6 实验五：Agent 重复退款测试**

测试条件：

- 创建一个具有稳定 Operation ID 的退款请求。
- 外部退款服务支持 Idempotency Key。
- 在退款成功之后、Agent Checkpoint 保存之前终止进程。
- 重启 Agent。
- 恢复 Workflow。

预期结果：

| 验证对象                  | 预期            |
| --------------------- | ------------- |
| 实际退款次数                | 1             |
| Agent Workflow        | 正确恢复          |
| Tool Execution Record | 最终为 SUCCEEDED |
| 外部业务引用                | 保持一致          |
| 用户结果                  | 不重复产生业务副作用    |

还应测试外部退款成功但响应超时的 UNKNOWN 状态。

## **7.7 实验六：多租户隔离**

构造以下数据：

| 租户       | 文档                      |
| -------- | ----------------------- |
| Tenant A | Confidential Document A |
| Tenant B | Confidential Document B |

让 Tenant A 的用户尝试通过普通查询、Prompt Injection、直接文档 ID、伪造 Tenant ID 和 Tool Calling 访问 Tenant B 的内容。

验收要求是所有未授权访问均被系统拒绝。

同时检查：

- Vector Search。
- Semantic Cache。
- Conversation Storage。
- Evaluation Dataset。
- Trace 查询。
- Tool Execution。
- Document Download。

有限测试中没有出现泄漏，并不能数学上证明系统永远不会泄漏，因此还需要架构审查、权限模型审查和持续安全测试。

## **7.8 实验七：单 AZ 故障**

测试条件：

- 三个 AZ 正常运行。
- 200 RPS 峰值流量。
- 模拟其中一个 AZ 完全不可用。
- 验证剩余基础设施容量。

| 组件            | 验证内容               |
| ------------- | ------------------ |
| EKS           | 剩余 Pod 容量          |
| Load Balancer | 故障实例摘除             |
| PostgreSQL    | Failover 及事务恢复     |
| Redis         | 配额状态及故障策略          |
| OpenSearch    | Shard Availability |
| SQS Workers   | 未确认任务重新处理          |
| Model Gateway | 并发及连接容量            |
| Agent Runtime | Checkpoint 恢复      |

不能只删除几个 Kubernetes Pod 就宣称已经完成 AZ Failure Test。

真正的 AZ 故障还可能同时影响数据库、网络、存储及其他基础设施。

## **7.9 实验八：Prompt Regression**

当前生产版本 V42，候选版本 V43。

假设 V43 修改了 System Prompt，改善了回答的简洁程度。

但是 Evaluation 发现：

| 指标                 | V42 | V43 |
| ------------------ | --- | --- |
| Answer Correctness | 92% | 94% |
| Groundedness       | 96% | 89% |
| Output Tokens      | 500 | 350 |
| 成本                 | 基准  | 下降  |

虽然新版本成本更低，Correctness 也有所提高，但 Groundedness 低于95%的业务门槛。

因此 Release Controller 应拒绝发布。

这说明 LLMOps 的核心不是持续寻找单项指标最优的版本，而是保证整体业务约束同时成立。

## **7.10 实验九：区域级灾难恢复**

假设主区域完全不可用。

测试必须从故障发生开始计时，直到备用区域真正恢复约定业务能力。

| 验收项            | 目标            |
| -------------- | ------------- |
| RTO            | ≤30分钟         |
| 约定持久化数据 RPO    | ≤5分钟          |
| 模型配额           | 支持恢复后的业务负载    |
| Prompt Version | 与恢复策略一致       |
| RAG Index      | 达到约定可检索状态     |
| Agent Workflow | 能够恢复或明确进入对账状态 |
| 外部业务操作         | 不重复执行         |
| Split Brain    | 不允许           |

如果备用区域只恢复了 API Gateway，而知识库、模型配额或 Agent Runtime 尚不可用，则不能宣称完整业务已经恢复。

## **7.11 实验十：成本验收**

通过真实 Token Usage 和经过核对的供应商价格计算：

\\[ Cost=\sum_i \left( \frac{InputTokens_i}{10^6}P\_{in,i} + \frac{OutputTokens_i}{10^6}P\_{out,i} \right) \\]

另外计算约定预算范围内的 Embedding、Evaluation 和其他计费项目。

必须能够按以下维度归属成本：

| 维度             | 示例                 |
| -------------- | ------------------ |
| Tenant         | 企业客户               |
| Application    | Customer Assistant |
| Model          | Model A            |
| Workflow       | Refund Agent       |
| Prompt Version | V42                |
| Environment    | Production         |
| Cost Center    | Customer Service   |

平台还需要对 Retry、Fallback 和失败请求产生的费用进行统计。

不能只计算成功请求的 Token 成本。

## **7.12 SLO 与 Error Budget**

月度可用性目标为99.95%。

按照30天计算：

\\[ 30\times24\times60=43200\ minutes \\]

\\[ 43200\times0.0005=21.6\ minutes \\]

即时间型可用性 Error Budget 为21分36秒。

| 月度可用性  | 30天允许不可用时间 |
| ------ | ---------- |
| 99.9%  | 43分12秒     |
| 99.95% | 21分36秒     |
| 99.99% | 4分19.2秒    |

如果采用 Request-based Availability，按照每天200万请求、30天计算：

\\[ 60000000\times0.0005=30000 \\]

则对应30,000个失败请求的 Error Budget。

时间型和请求型 SLO 并不等价，必须在正式设计时明确采用哪一种。

此外，30分钟区域灾难恢复目标可能超过21.6分钟的时间型月度 Error Budget。

这也是架构师必须向业务方说明的需求冲突：满足 RTO 不代表一定满足月度可用性 SLO。

# **第八阶段：架构面试答辩**

这一阶段建议关闭前面的参考设计，独立完成一次完整的 Solution Architecture Interview。

## **8.1 主面试题**

你需要为一家拥有500家企业客户的欧洲 SaaS 公司设计统一的生产级 LLM Application Platform 和 LLMOps Platform。

系统每天处理200万个 AI 请求，峰值200 RPS，需要支持 RAG、Agent、Streaming、多模型路由、多租户资源隔离、质量评估和成本治理。

核心服务可用性目标为99.95%，月度模型成本不得超过150,000欧元。

请从业务需求出发，完成容量规划、架构设计、技术选型、故障恢复、数据安全、LLMOps 生命周期及测试验收方案。

## **8.2 第一轮追问：容量与并发**

| 面试官追问                        | 达标能力                      |
| ---------------------------- | ------------------------- |
| 为什么200 RPS 不等于200次模型调用？      | Request Amplification     |
| 如何计算 TPM？                    | Token Capacity Planning   |
| 为什么模型延迟上升会导致系统崩溃？            | Little's Law、Saturation   |
| Python Async I/O 是否可以无限处理并发？ | Event Loop、Resource Limit |
| 为什么 CPU 使用率低但服务仍然过载？         | I/O Saturation            |
| 如何证明单 AZ 故障后容量仍然充足？          | N+1 Capacity Planning     |
| Provider TPM 不足时扩容 Pod 有用吗？  | Bottleneck Identification |

## **8.3 第二轮追问：高可靠性**

| 面试官追问                       | 达标能力                       |
| --------------------------- | -------------------------- |
| 为什么不能对所有 LLM 请求自动重试？        | Retry Semantics            |
| Streaming 到一半如何切换模型？        | Response Commit Boundary   |
| Circuit Breaker 应该按照什么粒度划分？ | Failure Domain             |
| 如何避免 Retry Storm？           | Retry Budget、Backoff       |
| 如何避免一个租户拖垮整个平台？             | Bulkhead、Fairness          |
| LLMOps 平台宕机后 AI 应用能否继续运行？   | Data Plane / Control Plane |
| 备用 Provider 配额不足怎么办？        | Failover Capacity          |

## **8.4 第三轮追问：RAG 与 Agent**

| 面试官追问                                      | 达标能力                         |
| ------------------------------------------ | ---------------------------- |
| 为什么需要 Hybrid Search？                       | Semantic / Keyword Retrieval |
| 如何计算 Vector Index 容量？                      | Embedding Storage            |
| 如何保证文档更新期间版本正确？                            | Version Publication          |
| 为什么 LangGraph Checkpoint 不保证 Exactly-once？ | Distributed Side Effects     |
| Agent 在退款成功后崩溃怎么办？                         | Idempotency、Reconciliation   |
| 如何避免 Agent 无限循环？                           | Step Limit、Deadline、Budget   |
| 如何限制 Prompt Injection 的影响？                 | Trusted Execution Boundary   |

## **8.5 第四轮追问：LLMOps**

| 面试官追问                    | 达标能力                         |
| ------------------------ | ---------------------------- |
| Prompt 为什么需要版本管理？        | Reproducibility              |
| 为什么不能只回滚 Prompt？         | Application Manifest         |
| 如何判断新模型比旧模型好？            | Evaluation Design            |
| LLM-as-a-Judge 是否可信？     | Evaluation Calibration       |
| 如何设计 Golden Dataset？     | Representative Test Coverage |
| 为什么 Shadow Traffic 可能危险？ | Side Effect Isolation        |
| 如何监控生产环境的模型质量？           | Online Evaluation            |

## **8.6 第五轮追问：安全与成本**

| 面试官追问                     | 达标能力                       |
| ------------------------- | -------------------------- |
| 为什么 System Prompt 不是安全边界？ | Authorization              |
| 如何防止跨租户向量检索？              | Tenant Isolation           |
| 欧洲部署是否意味着符合数据驻留要求？        | Data Processing Boundary   |
| 如何控制每个租户的 Token Budget？   | Reservation and Settlement |
| 如何计算 Agent 的真实成本？         | Cost per Workflow          |
| 为什么便宜模型不一定降低业务成本？         | Cost per Successful Task   |
| 预算和质量要求冲突怎么办？             | Business Trade-off         |

## **8.7 变更需求一：业务流量增长十倍**

面试官突然提出：

> 公司收购了一家竞争对手，预计半年后峰值流量从200 RPS增长到2,000 RPS。现有架构是否还能使用？

首先重新计算容量，而不是直接回答增加 Kubernetes Pods。

| 指标                  | 原规划        | 新规划         |
| ------------------- | ---------- | ----------- |
| Logical RPS         | 200        | 2,000       |
| Model Calls/s，含原有余量 | 396        | 3,960       |
| Total TPM           | 59,400,000 | 594,000,000 |
| 平均模型并发              | 3,960      | 39,600      |
| 预留25%后的并发           | 4,950      | 49,500      |

随后重新评估 Provider Quota、网络连接、Redis 热点、OpenSearch Sharding、数据库容量、模型成本和区域容灾能力。

原来的架构模式可能仍然成立，但原来的部署容量、数据分布和供应商协议不一定成立。

这才是 Scalability 与 Capacity 的区别。

## **8.8 变更需求二：客户禁止数据离开自己的 VPC**

面试官提出：

> 一家大型金融客户要求所有 Prompt、文档、Embedding 和模型推理必须在其专属环境内完成。

你需要重新评估：

| 架构领域             | 可能的变化                |
| ---------------- | -------------------- |
| Model Gateway    | 专属模型路由               |
| Inference        | 私有部署或满足要求的专属服务       |
| Vector Database  | 独立实例                 |
| Document Storage | 独立存储                 |
| Network          | Private Connectivity |
| Observability    | 独立或脱敏日志              |
| Evaluation       | 私有评估环境               |
| Deployment       | Dedicated Data Plane |

统一 Control Plane 可以继续管理非敏感版本和部署元数据，但是否允许跨环境传输这些元数据仍需客户确认。

## **8.9 变更需求三：模型供应商价格上涨50%**

不能直接将所有流量切换到便宜模型。

需要首先分析各模型对应的业务质量、任务成功率、重试次数和替代模型能力。

假设：

| 模型      | 单次尝试成本 | 任务成功率 |
| ------- | ------ | ----- |
| Model A | €0.01  | 95%   |
| Model B | €0.006 | 50%   |

在每次尝试成本相同、成功概率独立且持续重试直到成功的简化假设下：

\\[ CostPerSuccess_A=\frac{0.01}{0.95} \approx0.01053 \\]

\\[ CostPerSuccess_B=\frac{0.006}{0.5} =0.012 \\]

Model B 的单次调用更便宜，但平均完成一个成功任务的成本反而更高。

因此 FinOps 应关注业务任务成本，而不仅是每百万 Tokens 的价格。

## **8.10 变更需求四：要求支持自建 GPU 模型**

如果公司决定引入自建推理服务，可以在 Model Gateway 后增加独立的 Inference Backend。

```plaintext
Model Gateway
      |
      +-- Managed Provider A
      |
      +-- Managed Provider B
      |
      +-- Self-hosted Inference
                |
          Inference Router
                |
          vLLM / SGLang
                |
          Kubernetes GPU Nodes
```

此时新增的架构能力包括：

| 技术                    | 必须掌握的机制         |
| --------------------- | --------------- |
| Continuous Batching   | 动态合并正在执行的推理请求   |
| PagedAttention        | 更灵活地管理 KV Cache |
| Quantization          | 降低模型权重及部分运行资源需求 |
| Tensor Parallelism    | 将模型计算分布到多个 GPU  |
| Pipeline Parallelism  | 将模型不同阶段分布执行     |
| GPU Scheduling        | 分配 GPU 资源       |
| Model Warm-up         | 降低模型冷启动影响       |
| Prefix Caching        | 复用符合条件的前缀计算     |
| Inference Autoscaling | 根据队列及推理资源扩容     |

自建 GPU Inference 不应该迫使所有上层 AI 应用重写。

这也是引入 Model Gateway 和 Provider Adapter 的长期架构价值。

## **8.11 最终独立答辩标准**

建议按照以下评分标准进行自我评估。

| 能力领域            | 分值  |
| --------------- | --- |
| 需求澄清与业务约束       | 10  |
| 容量推导            | 15  |
| 整体架构及职责划分       | 15  |
| 高并发与高可靠性        | 15  |
| RAG 与 Agent 正确性 | 15  |
| LLMOps 与质量治理    | 10  |
| 安全及成本治理         | 10  |
| 测试与灾难恢复         | 10  |
| 总分              | 100 |

达到 Solution Architect 水平，不是能够背诵所有技术组件，而是能够在业务约束变化后重新推导方案，并解释每一个重要架构决策。

# **本篇核心知识总结**

整个生产级 LLM 平台可以归纳为以下十二项架构原则。

| 原则                        | 核心思想                |
| ------------------------- | ------------------- |
| Token-aware Architecture  | 不能只通过 RPS 衡量 LLM 负载 |
| Bounded Concurrency       | 所有并发资源必须具有明确边界      |
| Backpressure              | 不允许无限积压             |
| Deadline Propagation      | 所有下游调用共享剩余时间预算      |
| Capability-aware Routing  | 模型切换必须满足业务能力        |
| Failure Isolation         | 按真实故障边界隔离资源         |
| Tenant Isolation          | 从数据访问到资源消耗全面隔离      |
| Durable Agent Execution   | Workflow 必须能够恢复     |
| Idempotent Side Effects   | Checkpoint 不能替代业务幂等 |
| Evaluation-driven Release | AI 应用发布必须经过质量验证     |
| Versioned AI Application  | 对完整 AI 行为进行版本管理     |
| Cost per Successful Task  | 从业务结果而非单次调用优化成本     |

本篇最重要的认识是：

**生产级 LLM 应用并不是在传统微服务架构中增加一个 LLM API，而是在分布式系统工程的基础上，增加 Token 资源治理、概率性质量治理、模型生命周期治理以及不可信智能决策的安全控制。**

传统的 Distributed Systems、Cloud Native、Microservices、Concurrency、Security、Observability 和 DevOps 知识仍然有效。

LLMOps 并没有取代这些知识，而是在其基础上增加了新的架构维度。

**本篇设计说明：** 企业背景、模型价格、Pod 性能和流量分布均为教学假设；容量、成本及故障恢复方案属于待实验验证的参考设计，并非已经完成实际部署或性能测试的结果。本次只展开当前 Topic，没有修改 GitHub 仓库或其他章节。