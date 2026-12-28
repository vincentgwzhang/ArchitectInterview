# **01-设计企业级高可用高扩展性AWS云原生架构**

本篇采用八阶段架构训练框架，以一个完整的企业级业务场景贯穿需求分析、容量推导、AWS 技术选型、架构设计、详细实现、故障恢复、测试验收和架构面试答辩。

学习目标不是记住 AWS 有哪些服务，而是掌握作为 Solution Architect，如何将业务需求转化为一套可实施、可验证、可扩展的云原生架构。

以下采用虚构的欧洲零售企业作为教学场景，所有业务数字、预算和验收指标均为教学假设，而非真实企业数据。不使用图片、交互组件或独立执行脚本，架构图采用纯文本形式。

# **第一阶段：业务需求与成功标准**

## **1.1 公司背景**

你正在面试一家欧洲大型零售企业的 Solution Architect 职位。

该企业在西班牙、德国、法国、意大利等多个国家经营线上零售业务，拥有：

- 1,000 万注册用户。
- 100 万日活跃用户。
- 200 万种商品。
- 每天约 50 万笔订单。
- Web、Mobile App 和第三方合作伙伴三个访问渠道。
- 多个国家的仓储、物流和支付合作伙伴。

公司目前使用传统数据中心部署业务系统，主要技术栈为 Java、Spring Boot、PostgreSQL 和 Redis。

随着业务增长，现有架构暴露出越来越多的问题。

| 问题         | 业务影响            |
| ---------- | --------------- |
| 应用服务器容量固定  | 促销期间无法快速扩容      |
| 数据库集中部署    | 数据库故障影响整个业务     |
| 所有业务同步调用   | 局部服务故障容易引发级联故障  |
| 手动部署       | 发布缓慢且容易出错       |
| 缺乏跨区域容灾    | 数据中心故障可能导致长时间停业 |
| 缺乏统一可观测性   | 故障定位困难          |
| 测试与生产环境不一致 | 测试通过但生产发布失败     |
| 基础设施成本固定   | 非高峰期存在大量闲置资源    |

公司决定迁移至 AWS，并希望新架构能够支撑未来五年的业务发展。

你负责整个 Solution Architecture。

## **1.2 功能需求**

系统必须支持以下核心业务：

| 业务模块                 | 功能             |
| -------------------- | -------------- |
| Identity Service     | 用户注册、登录、身份验证   |
| Product Service      | 商品信息、价格、商品查询   |
| Inventory Service    | 库存查询、预留、释放     |
| Order Service        | 创建订单、查询订单、取消订单 |
| Payment Service      | 支付授权、扣款、退款     |
| Notification Service | 邮件、短信、业务通知     |
| Search Service       | 商品搜索、过滤、排序     |
| Reporting Service    | 业务报表、销售统计      |
| Administration       | 后台商品和订单管理      |

不同业务模块具有不同的流量特征、一致性要求和故障容忍能力。

例如，商品推荐暂时不可用，可以允许用户继续购买商品；但支付和库存操作不能因为系统重试而产生重复扣款或者超卖。

## **1.3 非功能需求（Non-functional Requirements）**

业务方提出以下验收目标：

| 指标            | 目标                     |
| ------------- | ---------------------- |
| 平均 API 流量     | 5,000 RPS              |
| 峰值 API 流量     | 30,000 RPS，持续 60 分钟    |
| 短时突发流量        | 60,000 RPS，持续 60 秒     |
| 峰值订单创建        | 2,000 RPS              |
| 商品查询延迟        | P99 ≤ 200ms            |
| 订单接收延迟        | P99 ≤ 300ms            |
| 核心业务可用性       | 月度 99.99%              |
| 非核心业务可用性      | 月度 99.9%               |
| 单 AZ 故障       | 核心业务继续提供完整约定峰值容量       |
| Region 故障 RTO | ≤ 30 分钟                |
| Region 故障 RPO | ≤ 5 分钟                 |
| 年度业务增长        | 30%                    |
| 数据保护          | GDPR 合规                |
| 部署方式          | 常规应用发布不造成计划内服务中断       |
| 基础设施管理        | Infrastructure as Code |
| 月度 AWS 预算     | 100,000 欧元             |

这里的 RPS 指每秒请求数，P99 指 99% 的请求在指定时间内完成。

订单接收延迟不等于整个订单完成时间，后续需要进一步澄清。

## **1.4 业务优先级**

并非所有服务都需要相同的可用性、容灾能力和基础设施投入。

| 优先级    | 业务            | 故障处理原则        |
| ------ | ------------- | ------------- |
| Tier 0 | 身份验证、订单、支付、库存 | 优先保障核心业务      |
| Tier 1 | 商品查询、搜索       | 尽量维持服务，允许有限降级 |
| Tier 2 | 通知、推荐         | 允许延迟或暂时不可用    |
| Tier 3 | 报表、离线分析       | 允许暂停并在恢复后补处理  |

例如，当 Reporting Service 故障时，不应该导致 Order Service 无法创建订单。

这就是后续进行 Fault Isolation（故障隔离）、Bulkhead（舱壁隔离）和 Graceful Degradation（优雅降级）设计的业务依据。

# **第二阶段：需求澄清与约束分析**

Solution Architect 不能直接接受业务方提供的所有数字，然后开始选择 AWS 服务。

首先必须确定这些需求是否完整、可测量，以及是否存在相互冲突的地方。

## **2.1 如何理解 99.99% 可用性**

假设一个月有 30 天：

```plaintext
30 × 24 × 60 = 43,200 分钟

允许不可用时间：

43,200 × (1 - 0.9999)
= 4.32 分钟
```

不同可用性目标对应的时间型故障预算如下：

| 可用性     | 每月允许不可用时间  |
| ------- | ---------- |
| 99%     | 7 小时 12 分钟 |
| 99.9%   | 43 分 12 秒  |
| 99.95%  | 21 分 36 秒  |
| 99.99%  | 4 分 19 秒   |
| 99.999% | 25.92 秒    |

但时间型可用性只是其中一种测量方式。

对于 API 系统，通常还需要定义基于请求的 SLI（Service Level Indicator）：

\\[ Availability=\frac{Good\ Requests}{Eligible\ Requests} \\]

如果一个月存在 100 亿次符合统计条件的请求，99.99% 的可用性意味着最多允许 100 万次请求不满足成功标准。

需要明确：

- HTTP 500 是否算失败？
- HTTP 429 是否算失败？
- 超过延迟阈值的 HTTP 200 是否算失败？
- 正常的库存不足是否算失败？
- 第三方支付服务故障是否计入业务可用性？

本题约定：合法请求因为系统容量、内部故障或者超时而无法获得符合业务契约的结果，计入失败；正常的业务拒绝不计入系统失败。

不能通过返回 HTTP 200 掩盖业务处理失败。

## **2.2 99.99% 可用性与 RTO 30 分钟是否矛盾**

这是一个非常典型的架构面试问题。

如果 Region 故障导致整个系统不可用 30 分钟，那么当月时间型可用性为：

\\[ 1-\frac{30}{43200}\approx99.9306\\% \\]

显然低于 99.99%。

因此：

- RTO 30 分钟是区域灾难发生后的最大恢复目标。
- 99.99% 是正常统计周期内的业务可用性目标。
- 达到 RTO 并不意味着一定达到月度可用性 SLO。

本题保留两个目标，并明确区域灾难也计入可用性统计。如果实际发生长达 30 分钟的区域中断，则可能违反当月 SLO，即使灾难恢复目标已经达成。

如果业务方要求任何一次 Region 故障都不得导致 SLO 违约，就需要更严格的跨区域切换时间、更大的冗余投入以及重新评估预算。

## **2.3 RPO 5 分钟是否允许丢失已支付订单**

RPO（Recovery Point Objective）表示灾难发生时可接受的数据恢复点损失。

RTO（Recovery Time Objective）表示恢复业务所允许的时间。

```plaintext
最后可恢复的数据点       灾难发生          业务恢复
        |                  |                 |
--------+------------------+-----------------+---->
        |<------ RPO ----->|<------ RTO ----->|
```

但是不能简单地认为：

> 允许丢失最近五分钟的所有数据。

假设峰值期间每秒创建 2,000 个订单：

\\[ 2000\times300=600000 \\]

五分钟最多可能涉及 60 万次订单创建请求。

如果其中一部分已经完成支付，直接丢失这些记录将产生严重的业务问题。

因此需要按照数据类别定义恢复要求：

| 数据   | 恢复要求                  |
| ---- | --------------------- |
| 商品目录 | RPO ≤ 5 分钟            |
| 搜索索引 | 可从权威数据源重建             |
| 缓存   | 可丢失并重新生成              |
| 用户会话 | 必要时重新登录               |
| 报表   | 可重新计算                 |
| 订单记录 | RPO ≤ 5 分钟，并具备恢复与对账机制 |
| 支付操作 | 不允许无法追踪的资金损失或重复扣款     |

支付操作需要借助持久化业务标识、支付提供商记录、幂等机制和对账流程恢复。

异步跨区域数据库复制本身不能保证 RPO = 0。

## **2.4 流量增长与容量规划**

年度业务增长为 30%，五年后的峰值流量预计为：

\\[ 30000\times1.3^5\approx111388 \\]

这意味着架构必须具备支撑超过 110,000 RPS 的演进能力。

但不意味着现在就需要购买支撑五年后流量的全部计算资源。

架构设计需要区分：

- 当前实际部署容量。
- 自动扩容上限。
- AWS Service Quotas。
- 数据库长期扩展能力。
- 未来架构演进边界。

计算层可以通过增加实例或者容器扩展，但数据库写入能力、热点数据和跨服务调用放大效应可能成为真正的瓶颈。

## **2.5 明确架构约束**

经过需求澄清，本题采用以下设计约束：

| 项目      | 约束                               |
| ------- | -------------------------------- |
| 云平台     | AWS                              |
| 应用技术    | Java、Spring Boot                 |
| 主区域     | eu-west-1（Ireland）               |
| 灾备区域    | eu-central-1（Frankfurt）          |
| 主区域部署   | 3 个 Availability Zones           |
| 数据驻留    | 欧盟境内                             |
| 容器平台    | Amazon EKS                       |
| 核心事务数据库 | Aurora PostgreSQL                |
| 容灾策略    | Active-Passive Warm Standby      |
| 核心数据写入  | 单区域写入                            |
| 基础设施    | Terraform                        |
| 业务通信    | 同步与异步混合                          |
| 安全原则    | Least Privilege、Defense in Depth |

这些是本题参考方案采用的设计决策，而不是 AWS 企业级架构唯一正确的答案。后续将解释为什么选择这些方案，以及什么条件下应该改变选择。

# **第三阶段：知识点与能力达标标准**

这一阶段的目的，是在正式进入架构设计之前，明确你必须掌握哪些知识，以及掌握到什么程度才足以胜任 Solution Architect。

## **3.1 AWS 核心知识体系**

| 技术领域                   | 必须掌握的技术                                                             |
| ---------------------- | ------------------------------------------------------------------- |
| Global Infrastructure  | Region、AZ、Edge Location                                             |
| Networking             | VPC、Subnet、Route Table、IGW、NAT Gateway、VPC Endpoint、Transit Gateway |
| Traffic Management     | Route 53、CloudFront、ALB、NLB、API Gateway                             |
| Computing              | EC2、ECS、EKS、Fargate、Lambda                                          |
| Scaling                | HPA、Karpenter、Cluster Autoscaler、Auto Scaling Group                 |
| Database               | Aurora、RDS、DynamoDB                                                 |
| Caching                | ElastiCache、Redis、CloudFront Cache                                  |
| Messaging              | SQS、SNS、EventBridge、MSK                                             |
| Storage                | S3、EBS、EFS                                                          |
| Security               | IAM、KMS、WAF、Shield、Secrets Manager                                  |
| Governance             | Organizations、Control Tower、SCP                                     |
| Observability          | CloudWatch、OpenTelemetry、Prometheus、Grafana                         |
| Disaster Recovery      | AWS Backup、Aurora Global Database、S3 CRR                            |
| Infrastructure as Code | Terraform、CloudFormation                                            |
| CI/CD                  | GitHub Actions、ECR、Argo CD                                          |

但能够解释这些服务的基本功能，只能说明你具备 AWS 基础知识。

真正的达标标准如下。

## **3.2 AWS Region 与 Availability Zone**

### **核心机制**

Region 是 AWS 的地理区域。

一个 Region 包含多个相互隔离的 Availability Zones。不同 AZ 具有独立的基础设施，并通过低延迟网络互联。

AZ 是区域内部的重要故障隔离边界。

Region 则是更大的故障隔离边界。

```plaintext
AWS Global Infrastructure
│
├── Region: eu-west-1
│   ├── Availability Zone A
│   ├── Availability Zone B
│   └── Availability Zone C
│
└── Region: eu-central-1
    ├── Availability Zone A
    ├── Availability Zone B
    └── Availability Zone C
```

### **必须理解的问题**

如果在同一个 AZ 部署三个 EC2 实例：

- 可以抵御部分实例故障。
- 不能有效抵御整个 AZ 故障。

如果在三个 AZ 分别部署应用实例，但数据库仍然是单 AZ：

- 应用计算层具有 Multi-AZ 能力。
- 整个业务系统仍然可能因为数据库故障而不可用。

高可用性必须沿着完整的业务调用链进行分析，而不是只检查应用服务器的副本数量。

### **达标标准**

你必须能够独立回答：

1. Instance Failure、AZ Failure 和 Region Failure 的区别是什么？
2. 为什么 Multi-AZ 不等于 Multi-Region？
3. 为什么三个 AZ 的部署不一定能够满足单 AZ 故障后的容量要求？
4. 如何识别整个调用链中的 Single Point of Failure？
5. 为什么 Multi-Region 架构也可能发生全局故障？

第五个问题尤其重要。两个 Region 仍然可能共享错误的应用版本、错误的 IAM 配置、被破坏的数据或者同一个外部支付提供商。

地理隔离不能自动解决所有共同故障。

## **3.3 AWS Networking**

### **VPC**

VPC 是 AWS Region 内的逻辑隔离网络。

本题使用：

```plaintext
VPC CIDR: 10.0.0.0/16
```

VPC 可以覆盖多个 AZ，但每个 Subnet 只属于一个 AZ。

### **Public Subnet 与 Private Subnet**

两者的核心区别是路由配置，而不是名称。

Public Subnet 的 Route Table 通常包含：

```plaintext
0.0.0.0/0 → Internet Gateway
```

Private Subnet 如果需要主动访问互联网，可以配置：

```plaintext
0.0.0.0/0 → NAT Gateway
```

Public Subnet 中的资源也不是自动可以被互联网访问，还需要满足公网地址、Security Group、路由等条件。

### **Security Group 与 Network ACL**

| 特性         | Security Group | Network ACL |
| ---------- | -------------- | ----------- |
| 作用范围       | 网络接口或关联资源      | Subnet      |
| Stateful   | 是              | 否           |
| Allow Rule | 支持             | 支持          |
| Deny Rule  | 不支持显式 Deny     | 支持          |
| 返回流量       | 自动允许已许可连接的返回流量 | 需要相应规则      |
| 主要用途       | 工作负载访问控制       | 子网级网络控制     |

### **NAT Gateway**

NAT Gateway 允许 Private Subnet 内的资源主动访问互联网，而不需要为这些资源分配公网 IP。

例如：

```plaintext
EKS Pod
   |
Private Subnet
   |
NAT Gateway
   |
Internet Gateway
   |
External Payment Provider
```

如果三个 AZ 的 Private Subnet 全部依赖同一个 AZ 的 NAT Gateway，那么该 AZ 故障时，其他 AZ 的应用虽然仍在运行，却可能失去外部支付 API 的访问能力。

因此本题使用每个 AZ 独立的 NAT Gateway。

### **VPC Endpoint**

访问 AWS 服务不一定需要经过公网出口。

例如：

```plaintext
EKS Pod → S3 Gateway Endpoint → S3

EKS Pod → Interface Endpoint → Secrets Manager
```

VPC Endpoint 可以减少对 NAT Gateway 的依赖，并改善网络隔离。

但 Interface Endpoint 本身存在费用，不能认为所有 Endpoint 都必然比 NAT Gateway 更便宜。

### **达标标准**

你必须能够根据一次 HTTPS 请求的完整路径，解释：

- DNS 如何解析。
- 流量如何进入 VPC。
- ALB 如何转发请求。
- Pod 如何访问数据库。
- Pod 如何访问 AWS 服务。
- Pod 如何访问外部支付提供商。
- 任意一个 AZ 故障时哪些网络路径受到影响。
- 如何通过路由表、安全组、DNS 和网络日志排查连接失败。

## **3.4 Load Balancing**

AWS 中常见的流量管理组件：

| 组件                 | 核心作用                     |
| ------------------ | ------------------------ |
| Route 53           | DNS 解析与流量路由              |
| CloudFront         | CDN、边缘缓存、边缘流量入口          |
| ALB                | Layer 7 HTTP/HTTPS 负载均衡  |
| NLB                | Layer 4 TCP/UDP/TLS 负载均衡 |
| API Gateway        | API 管理、授权、限流、请求转换等       |
| Global Accelerator | 基于 AWS 全球网络的流量加速与端点切换    |

这些服务并不是互相替代的。

例如，ALB 可以根据 URL Path 进行路由：

```plaintext
/api/products/*  → Product Service
/api/orders/*    → Order Service
/api/inventory/* → Inventory Service
```

NLB 则更适合需要 TCP 层转发、静态 IP 或其他 Layer 4 特性的场景。

API Gateway 更侧重 API 产品化和 API 生命周期管理。

### **达标标准**

你必须能够解释：

- 为什么 ALB 和 API Gateway 不一定需要同时使用？
- CloudFront 缓存为什么能够降低 Origin Load？
- Health Check 为什么不能只检查进程是否存活？
- 为什么不应该把所有下游依赖都加入 ALB Health Check？
- DNS Failover 为什么不一定能够瞬间完成？

## **3.5 容器与 Kubernetes**

必须掌握以下层次之间的关系：

```plaintext
AWS Region
  └── EKS Cluster
       ├── Kubernetes Control Plane
       └── Worker Nodes
            ├── EC2 Instance
            │    ├── Pod A
            │    └── Pod B
            └── EC2 Instance
                 ├── Pod C
                 └── Pod D
```

EKS 提供托管 Kubernetes Control Plane，但并不意味着 AWS 自动解决应用层的所有高可用问题。

应用团队仍然需要管理：

- Deployment。
- Resource Requests and Limits。
- Readiness Probe。
- Liveness Probe。
- Startup Probe。
- Horizontal Pod Autoscaler。
- Pod Disruption Budget。
- Topology Spread Constraints。
- Node Provisioning。
- Application Deployment Strategy。

### **三个扩容层次**

| 层次             | 机制                             | 解决的问题       |
| -------------- | ------------------------------ | ----------- |
| Pod            | HPA                            | 应用副本数量不足    |
| Node           | Karpenter 或 Cluster Autoscaler | Pod 缺乏可调度资源 |
| Infrastructure | EC2 Provisioning               | 底层计算容量不足    |

HPA 创建新的 Pod，不代表新的 Pod 一定能够立即运行。

如果所有 Node 都没有足够的 CPU 或 Memory，新 Pod 会处于 Pending 状态，直到新的计算资源准备完成。

### **达标标准**

你必须能够解释从流量增长到新 Pod 开始处理请求的完整过程，以及每个阶段可能出现的延迟和失败。

## **3.6 数据库与缓存**

| 技术                | 必须掌握的能力                                         |
| ----------------- | ----------------------------------------------- |
| Aurora PostgreSQL | 事务、Writer、Reader、Failover、连接池                   |
| DynamoDB          | Partition Key、热点分区、条件写入、容量模型                    |
| Redis             | Cache Aside、TTL、热点 Key、缓存击穿                     |
| OpenSearch        | 搜索索引、分片、副本、最终一致性                                |
| S3                | Object Storage、Versioning、Lifecycle、Replication |

不能仅仅因为 DynamoDB 扩展能力强，就把所有关系型数据迁移至 DynamoDB。

数据库选型必须从 Access Pattern、Consistency Requirement、Transaction Boundary 和 Data Model 出发。

## **3.7 异步消息系统**

| 服务          | 主要定位                   |
| ----------- | ---------------------- |
| SQS         | 持久化任务队列                |
| SNS         | Publish/Subscribe 消息分发 |
| EventBridge | 事件路由和系统集成              |
| MSK         | Kafka 事件流平台            |

必须掌握：

- At-least-once Delivery。
- Idempotent Consumer。
- Visibility Timeout。
- Dead Letter Queue。
- Backpressure。
- Retry。
- Message Ordering。
- Transactional Outbox。
- Eventual Consistency。
- Consumer Lag。

尤其需要理解：消息系统能够吸收短期流量波动，但不能解决长期消费能力不足。

如果生产速度始终大于消费速度，消息积压将持续增长。

## **3.8 高可用与可靠性工程**

| 概念                   | 达标标准                |
| -------------------- | ------------------- |
| Redundancy           | 能够识别冗余资源是否处于独立故障域   |
| Failover             | 能够解释故障检测、切换、重连和恢复过程 |
| Fault Isolation      | 能够限制故障传播范围          |
| Circuit Breaker      | 能够解释何时停止调用故障依赖      |
| Bulkhead             | 能够隔离线程池、连接池及业务资源    |
| Backpressure         | 能够限制系统接收超过处理能力的工作   |
| Graceful Degradation | 能够定义故障期间保留和牺牲哪些功能   |
| Disaster Recovery    | 能够设计并实际验证 RTO、RPO   |

# **第四阶段：架构设计与技术选型**

## **4.1 整体 AWS 架构**

```plaintext
                        Global Users
                             |
                          Route 53
                             |
                         CloudFront
                             |
                          AWS WAF
                             |
                +------------+------------+
                |                         |
         Primary Region              DR Region
           eu-west-1                eu-central-1
                |                         |
               ALB                       ALB
                |                         |
        +-------+-------+           Warm Standby
        |       |       |               EKS
       AZ-A    AZ-B    AZ-C               |
        |       |       |                 |
        +-------+-------+                 |
                |                         |
           Amazon EKS                     |
                |                         |
   +------------+------------+            |
   |            |            |            |
 Product      Order       Payment         |
 Service      Service      Service        |
   |            |            |            |
   +------------+------------+            |
                |                         |
   +------------+------------+            |
   |            |            |            |
 Redis       Aurora         SQS           |
             Writer          |            |
                |         Consumers       |
          Aurora Readers                  |
                |                         |
                +--- Global Replication --+
                                          |
                                   Aurora Secondary
```

架构包含七个主要层次：

| 层次                   | AWS 服务                              |
| -------------------- | ----------------------------------- |
| Global Entry         | Route 53、CloudFront                 |
| Security Edge        | WAF、Shield Standard                 |
| Traffic Distribution | ALB                                 |
| Application          | EKS、EC2                             |
| Data                 | Aurora、DynamoDB、Redis、S3、OpenSearch |
| Integration          | SQS、SNS、EventBridge                 |
| Management           | IAM、CloudWatch、Terraform、Argo CD    |

灾备区域并非简单复制所有资源。每种资源都需要独立定义恢复方式、复制机制和启动容量。

## **4.2 AWS Multi-Account Architecture**

企业级架构不应该把所有资源部署在同一个 AWS Account。

本题采用 AWS Organizations 进行账户隔离。

```plaintext
AWS Organization
│
├── Management Account
│
├── Security OU
│   ├── Security Tooling Account
│   └── Log Archive Account
│
├── Infrastructure OU
│   ├── Network Account
│   └── Shared Services Account
│
├── Production OU
│   └── Retail Production Account
│
└── Non-Production OU
    ├── Development Account
    ├── Testing Account
    └── Staging Account
```

### **为什么需要多个 Account**

AWS Account 本身是重要的安全、权限和资源管理边界。

假设开发人员在 Development Account 中误删除一个 EKS Cluster。

合理的账户隔离应该确保该操作不会删除 Production Account 中的 EKS Cluster。

同时，生产环境的日志应集中保存至独立的 Log Archive Account，降低生产账户被入侵后审计日志同时遭到破坏的风险。

### **SCP 与 IAM 的区别**

Service Control Policy 定义组织成员账户中的最大可用权限边界。

IAM Policy 定义身份或资源实际被授予的权限。

SCP 不会直接授予权限。

例如：

```plaintext
SCP:
    不允许成员账户在未经批准的 Region 创建资源

IAM Policy:
    允许指定部署角色创建 EC2 实例

最终结果:
    只能在 SCP 允许的 Region 创建 EC2 实例
```

这就是企业级 Governance 与普通应用授权之间的区别。

## **4.3 VPC 与网络架构**

主 Region 使用三个 AZ。

```plaintext
VPC: 10.0.0.0/16

AZ-A
├── Public Subnet:       10.0.0.0/24
├── Application Subnet:  10.0.16.0/20
└── Database Subnet:     10.0.64.0/24

AZ-B
├── Public Subnet:       10.0.1.0/24
├── Application Subnet:  10.0.32.0/20
└── Database Subnet:     10.0.65.0/24

AZ-C
├── Public Subnet:       10.0.2.0/24
├── Application Subnet:  10.0.48.0/20
└── Database Subnet:     10.0.66.0/24
```

### **Public Subnet**

部署：

- Internet-facing ALB。
- NAT Gateway。

### **Application Subnet**

部署：

- EKS Worker Nodes。
- Kubernetes Pods。
- Internal Load Balancer。
- 部分 Interface VPC Endpoints。

应用不直接暴露公网 IP。

### **Database Subnet**

部署：

- Aurora PostgreSQL。
- ElastiCache。

数据库不配置直接互联网访问路径。

### **路由设计**

| Subnet        | Destination | Target           |
| ------------- | ----------- | ---------------- |
| Public        | 0.0.0.0/0   | Internet Gateway |
| Application A | 0.0.0.0/0   | NAT Gateway A    |
| Application B | 0.0.0.0/0   | NAT Gateway B    |
| Application C | 0.0.0.0/0   | NAT Gateway C    |
| Database      | VPC CIDR    | Local            |

同时为 S3、ECR、STS、Secrets Manager 等服务评估 VPC Endpoint。

### **为什么 Application Subnet 使用 /20**

一个 IPv4 `/20` Subnet 包含：

\\[ 2^{32-20}=4096 \\]

AWS 保留其中 5 个地址，因此通常有 4,091 个可用 IPv4 地址。

EKS 使用 Amazon VPC CNI 时，Pod 通常需要消耗 VPC IP 地址。

如果仅使用 `/24`：

\\[ 256-5=251 \\]

一个 AZ 可能很快出现 IP 地址不足。

此时即使 EC2 还有 CPU 和 Memory，也可能无法启动新的 Pod。

因此 EKS Capacity Planning 不仅需要考虑 CPU 和 Memory，还需要考虑：

- Subnet IP 地址。
- ENI 限制。
- EC2 Instance Type。
- Pod Density。
- VPC CNI 配置。
- Prefix Delegation。
- Node 数量。

## **4.4 Security Group 设计**

| Security Group | 允许的入站访问                    |
| -------------- | -------------------------- |
| ALB-SG         | 来自批准入口的 HTTPS 443          |
| Application-SG | 来自 ALB-SG 的应用端口            |
| Database-SG    | 来自授权应用安全组的 PostgreSQL 5432 |
| Redis-SG       | 来自授权应用安全组的 Redis 6379      |

如果 CloudFront 是唯一公网入口，还应限制 ALB Origin 的直接访问，避免用户绕过 CloudFront 上的 WAF。

可以结合 CloudFront Origin-facing Managed Prefix List、Origin Custom Header 验证等机制实现。

需要注意：如果所有 Pod 共用 Node Security Group，那么安全组隔离粒度可能只达到 Node 层。

要实现更细粒度的服务隔离，需要结合 Kubernetes NetworkPolicy，必要时使用 Security Groups for Pods。

## **4.5 请求处理流程**

一次商品查询的典型流程：

```plaintext
Client
  |
  | DNS Resolution
  v
Route 53
  |
  v
CloudFront
  |
  | WAF Inspection
  |
  +-- Cache Hit --> Return Response
  |
  +-- Cache Miss
         |
         v
        ALB
         |
         v
    Product Pod
         |
         v
       Redis
         |
         +-- Cache Hit --> Return
         |
         +-- Cache Miss
                |
                v
          Aurora Reader
```

需要注意：

- 公共商品内容可以使用 CDN 缓存。
- 用户个人订单、支付信息不能直接使用公共缓存策略。
- 缓存键必须考虑国家、语言、币种以及其他影响响应内容的因素。
- 价格和库存展示可以具有有限的最终一致性，但下单时必须由权威业务服务重新验证。

## **4.6 为什么选择 EKS**

AWS 提供多种计算平台。

| 平台      | 优势                   | 主要代价        |
| ------- | -------------------- | ----------- |
| EC2     | 完整控制能力               | 运维责任较大      |
| ECS     | AWS 原生、容器管理相对简单      | AWS 平台耦合较高  |
| EKS     | Kubernetes 生态、统一编排能力 | 平台复杂度较高     |
| Fargate | 无需直接管理服务器            | 成本与运行限制需要评估 |
| Lambda  | 事件驱动、按使用量扩展          | 执行模型和运行时间限制 |

本题选择 EKS，假设企业具有专门的 Platform Engineering Team，并且存在多个独立开发团队、大量微服务和 Kubernetes 标准化需求。

选择 EKS 的依据包括：

- 统一容器编排。
- Kubernetes Deployment 与 Service。
- GitOps。
- 自定义 Autoscaling。
- Kubernetes NetworkPolicy。
- 丰富的可观测性生态。
- 多团队工作负载管理。

如果企业只有几个 Spring Boot 服务，并且没有 Kubernetes 运维能力，那么 ECS 可能是更合理的选择。

**Solution Architect 的职责不是选择最复杂的技术，而是选择满足业务需求且总体成本合理的技术。**

## **4.7 计算容量推导**

假设通过基准测试得到一个 Product Service Pod 的性能数据：

| 指标             | 测试结果    |
| -------------- | ------- |
| CPU Request    | 1 vCPU  |
| Memory Request | 2 GiB   |
| 安全处理能力         | 250 RPS |
| CPU 使用率        | 约 60%   |
| P99 Latency    | 150ms   |

这里的 250 RPS 是教学假设中的安全运行容量，而不是理论最大吞吐量。

假设 Product Service 峰值实际流量为 12,000 RPS。

正常情况下需要：

\\[ N=\left\lceil\frac{12000}{250}\right\rceil=48 \\]

如果部署在三个 AZ，每个 AZ 部署 16 个 Pod。

当一个 AZ 故障：

\\[ 32\times250=8000\ RPS \\]

系统只剩下 8,000 RPS 的安全处理能力。

这不满足单 AZ 故障后仍能处理 12,000 RPS 的要求。

### **N+1 Availability Zone Capacity**

三个 AZ 中损失一个 AZ，剩余容量比例为：

\\[ \frac{2}{3} \\]

因此需要：

\\[ N=\left\lceil\frac{48}{2/3}\right\rceil=72 \\]

每个 AZ 部署 24 个 Pod。

正常部署：72 个 Pod

```plaintext
AZ-A: 24 Pods = 6,000 RPS
AZ-B: 24 Pods = 6,000 RPS
AZ-C: 24 Pods = 6,000 RPS

Total:         18,000 RPS
```

单 AZ 故障：

```plaintext
AZ-A: Unavailable
AZ-B: 24 Pods = 6,000 RPS
AZ-C: 24 Pods = 6,000 RPS

Total:         12,000 RPS
```

因此，在故障发生之前，系统必须具备足够的剩余容量，而不能完全依赖故障之后才开始扩容。

### **容量计算公式**

对于均匀部署在 \\(A\\) 个 AZ、需要容忍 \\(F\\) 个 AZ 故障的系统：

\\[ N\_{AZ}=\left\lceil\frac{R}{C(A-F)}\right\rceil \\]

\\[ N\_{total}=A\times N\_{AZ} \\]

其中：

- \\(R\\)：目标请求量。
- \\(C\\)：单 Pod 安全处理能力。
- \\(A\\)：AZ 数量。
- \\(F\\)：需要容忍的 AZ 故障数量。

## **4.8 交互流量与内部调用放大**

外部 API 流量不等于微服务内部流量。

假设一次订单创建需要：

```plaintext
Order Service
  ├── Product Service
  ├── Inventory Service
  ├── Payment Service
  └── Database
```

2,000 RPS 的订单请求可能产生：

```plaintext
Order Service:      2,000 RPS
Product Service:    2,000 RPS
Inventory Service:  2,000 RPS
Payment Service:    2,000 RPS
```

这还没有计算：

- Retry。
- 数据库 SQL。
- 缓存访问。
- 消息发布。
- 消息消费。
- 日志和监控数据。

因此，容量规划必须基于 Service Dependency Graph，而不能简单地将 30,000 RPS 平均分配给所有微服务。

## **4.9 Little's Law 与并发量**

Little's Law：

\\[ L=\lambda W \\]

其中：

- \\(L\\)：系统中平均存在的请求数量。
- \\(\lambda\\)：平均到达速率。
- \\(W\\)：平均处理时间。

假设系统每秒处理 30,000 个请求，平均处理时间为 100ms：

\\[ L=30000\times0.1=3000 \\]

平均约有 3,000 个请求同时处于系统中。

如果下游故障导致平均处理时间增加到 2 秒：

\\[ L=30000\times2=60000 \\]

并发中的请求数量增加 20 倍。

即使流量没有增长，线程池、连接池、内存和网络连接也可能被耗尽。

这就是为什么 Timeout、Circuit Breaker 和 Bulkhead 对高可用系统如此重要。

注意：Little's Law 使用平均值和稳定系统条件，不能直接使用 P99 代替平均处理时间来计算精确的平均并发量。

## **4.10 自动扩容设计**

扩容链路：

```plaintext
Traffic Increases
       |
Application Metrics Increase
       |
HPA Increases Desired Replicas
       |
New Pods Created
       |
       +-- Existing Node Capacity Available
       |          |
       |       Pod Starts
       |
       +-- Insufficient Node Capacity
                  |
              Pod Pending
                  |
              Karpenter
                  |
             EC2 Provisioned
                  |
              Node Ready
                  |
               Pod Starts
                  |
             Readiness Check
                  |
             Traffic Received
```

整个过程可能需要数十秒甚至数分钟，具体取决于实例启动、镜像下载、JVM 初始化、应用启动和健康检查。

因此自动扩容不是瞬时完成的。

### **如何处理 60 秒突发流量**

本题的短时突发流量为 60,000 RPS。

如果系统当前只准备了 30,000 RPS 的处理能力，而扩容需要 90 秒，那么不能指望 HPA 解决整个 60 秒突发事件。

需要结合：

- 提前扩容。
- 预留计算容量。
- CloudFront 缓存。
- Redis 缓存。
- 异步队列。
- Admission Control。
- Rate Limiting。
- Load Shedding。

对于无法安全接收的请求，应明确拒绝，而不是无限排队并最终拖垮整个系统。

但本题中合法请求被容量限流拒绝仍然计入可用性失败，不能通过限流掩盖容量设计不足。

## **4.11 数据库架构**

本题使用 Aurora PostgreSQL。

```plaintext
Application Services
         |
     RDS Proxy
         |
    Aurora Writer
         |
         +------ Aurora Reader B
         |
         +------ Aurora Reader C
         |
  Distributed Cluster Storage
```

Aurora 的集群存储层跨三个 AZ 保存多份数据副本。

计算实例与底层分布式存储相分离。

当 Writer 故障时，可以将符合条件的 Reader 提升为新的 Writer。

但数据库 Failover 并不是完全无感知的：

- 已建立的连接可能中断。
- 正在执行的事务可能失败。
- 应用可能需要重新建立连接。
- 客户端可能无法确定最后一次事务是否已经提交。
- Reader 可能存在复制可见性延迟。

因此数据库高可用必须与应用重试、事务幂等和连接管理一起设计。

### **Read Scaling 与 Write Scaling**

Aurora Reader 可以分担读取压力，但不能简单地通过增加 Reader 提升单 Writer 的写入吞吐量。

```plaintext
Write Requests
      |
Single Writer

Read Requests
      |
Reader Endpoint
      |
+-----+-----+
|           |
Reader A    Reader B
```

如果 Writer 已经成为瓶颈，可能需要：

- SQL 优化。
- 索引优化。
- 减少事务持续时间。
- 降低写入放大。
- Vertical Scaling。
- 按业务领域拆分数据库。
- 数据分片。

增加 Reader 不是解决所有数据库瓶颈的方法。

## **4.12 Database per Service**

企业级微服务不应该无限制地共享同一套数据库表。

```plaintext
Order Service     → Order Database
Inventory Service → Inventory Database
Payment Service   → Payment Database
Product Service   → Product Database
```

本题允许部分服务初期共享 Aurora Cluster，但使用独立的数据库、权限和 Schema Ownership。

例如：

```plaintext
Aurora Cluster
├── order_db
├── inventory_db
├── payment_db
└── product_db
```

这样可以降低初期基础设施成本，但仍然存在共享 Writer、共享存储资源和共同故障域的问题。

随着业务增长，可以将高负载或高隔离要求的数据库迁移至独立 Cluster。

禁止其他服务绕过 API，直接修改不属于自己的业务数据。

## **4.13 Database Connection Pool**

假设 Order Service 有 120 个 Pod，每个 Pod 的 HikariCP 最大连接数为 20：

\\[ 120\times20=2400 \\]

如果数据库还承载其他服务，连接数可能进一步增长。

这意味着应用扩容可能反而导致数据库连接耗尽。

本题采用以下措施：

- 限制每个 Pod 的连接池大小。
- 使用 RDS Proxy 管理和复用适合复用的数据库连接。
- 为不同服务定义数据库连接预算。
- 监控 Connection Acquisition Latency。
- 监控 Active Connections。
- 限制长事务。

RDS Proxy 不是无限连接池。事务状态和 Session Pinning 等因素仍然可能降低连接复用效率。

## **4.14 缓存架构**

系统采用两级缓存。

```plaintext
Level 1: CloudFront
    |
Level 2: ElastiCache Redis
    |
Authoritative Database
```

假设商品查询流量为 20,000 RPS。

CloudFront Cache Hit Ratio 为 70%。

进入应用层：

\\[ 20000\times(1-0.7)=6000 \\]

Redis Cache Hit Ratio 为 90%。

进入数据库：

\\[ 6000\times(1-0.9)=600 \\]

```plaintext
Original Traffic:   20,000 RPS
Application:         6,000 RPS
Database:              600 RPS
```

数据库读取压力降低 97%。

但如果 Redis 故障：

\\[ 6000/600=10 \\]

数据库读取流量可能瞬间增加 10 倍。

因此缓存不是单纯的性能优化组件，它也可能改变整个系统的故障传播方式。

### **缓存故障保护**

应采用：

- TTL Jitter。
- Request Coalescing。
- Stale Data Serving。
- Database Concurrency Limit。
- Cache Warm-up。
- 热点 Key 保护。
- Circuit Breaker。

如果数据库无法承受全部 Cache Miss 流量，Redis 故障时不能简单地让所有请求穿透至数据库。

## **4.15 异步消息架构**

订单处理采用同步接收、异步执行。

```plaintext
Client
  |
Order API
  |
Database Transaction
  |
  +-- Order Record
  |
  +-- Outbox Event
  |
HTTP 202 Accepted

Outbox Publisher
  |
Amazon SQS
  |
Order Processor
  |
  +-- Inventory Reservation
  |
  +-- Payment Authorization
  |
  +-- Order Confirmation
  |
SNS / EventBridge
  |
  +-- Notification
  +-- Reporting
  +-- Analytics
```

### **为什么使用 SQS**

本题订单处理需要：

- 持久化工作队列。
- 消费者独立扩容。
- 消息重试。
- Dead Letter Queue。
- 短期流量缓冲。
- 相对简单的运维模型。

因此 SQS 是合理的初始选择。

如果未来需要大量消费者独立回放长期事件历史、基于 Partition 的有序事件流和复杂 Stream Processing，则需要重新评估 MSK。

## **4.16 消息积压容量计算**

假设促销期间：

```plaintext
Producer Rate: 2,000 messages/s
Consumer Rate: 1,500 messages/s
Duration:      30 minutes
```

每秒积压：

\\[ 2000-1500=500 \\]

30 分钟后：

\\[ 500\times1800=900000 \\]

积压 90 万条消息。

促销结束后，假设生产速度下降到 500 messages/s，消费能力提高到 3,500 messages/s。

净消化能力：

\\[ 3500-500=3000 \\]

清理积压需要：

\\[ 900000/3000=300\ seconds \\]

即 5 分钟。

但如果业务要求订单在 30 秒内完成，那么即使队列最终能够清空，这个架构仍然没有满足业务需求。

**队列能够保护系统，但积压时间本身也是业务延迟。**

因此消费者扩容不能只监控 CPU，还应监控：

- ApproximateNumberOfMessagesVisible。
- ApproximateAgeOfOldestMessage。
- 消息到达速度。
- 消息处理速度。
- Processing Failure Rate。
- DLQ Message Count。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 Multi-AZ 与 Multi-Region**

| 特性               | Multi-AZ | Multi-Region |
| ---------------- | -------- | ------------ |
| Instance Failure | 支持       | 支持           |
| AZ Failure       | 支持       | 支持           |
| Region Failure   | 不足以应对    | 可设计应对        |
| 网络延迟             | 相对较低     | 跨区域延迟较高      |
| 数据一致性            | 相对容易     | 更复杂          |
| 运维成本             | 较低       | 较高           |
| 基础设施成本           | 较低       | 较高           |

Multi-AZ 主要解决区域内高可用问题。

Multi-Region 主要解决更大范围的灾难恢复、地理延迟和部分业务连续性问题。

二者不是互相替代的关系。

## **5.2 Disaster Recovery Strategy**

AWS 常见灾备策略：

| 策略                       | 灾备资源状态      | 成本 | 恢复速度 |
| ------------------------ | ----------- | -- | ---- |
| Backup and Restore       | 主要保留备份      | 低  | 慢    |
| Pilot Light              | 保留关键基础设施和数据 | 较低 | 较慢   |
| Warm Standby             | 保留缩小规模的运行环境 | 较高 | 较快   |
| Multi-Site Active-Active | 多区域同时提供服务   | 高  | 潜在最快 |

本题选择 Warm Standby。

主区域：

```plaintext
Production Capacity: 100%
Traffic:             100%
```

灾备区域：

```plaintext
Initial Compute Capacity: 30%
Production Traffic:        0%
Data Replication:          Enabled
```

30% 是初始教学设计值，不代表一定能够在 30 分钟内恢复完整容量。

必须通过灾备演练验证 EC2 容量、Service Quotas、应用启动、数据库提升和流量切换时间。

如果无法达到 RTO，则必须增加灾备预置容量或者调整恢复策略。

## **5.3 为什么不选择 Active-Active**

Active-Active 可以降低区域故障后的流量切换时间，但会引入复杂的数据一致性问题。

例如：

```plaintext
Region A:
    Inventory = 1

Region B:
    Inventory = 1
```

两个 Region 同时接收购买请求，如果使用缺乏全局协调的异步多写复制，就可能同时认为库存仍然可用。

类似问题还包括：

- 重复支付。
- 跨区域事务。
- 写入冲突。
- Global Lock。
- Split Brain。
- Conflict Resolution。

本题使用单区域写入，降低核心交易业务的并发一致性复杂度。

如果业务未来要求全球用户都获得低延迟写入，则需要重新设计数据所有权、区域分区、库存分配和冲突处理机制，而不是简单地增加一个 Writer。

## **5.4 为什么不全部使用 DynamoDB**

DynamoDB 适合访问模式明确、需要水平扩展的 Key-Value 或 Document 数据场景。

例如：

- 用户会话。
- 用户偏好。
- 请求幂等记录。
- 部分商品读取模型。

但核心订单和支付业务存在：

- 多记录事务。
- 复杂业务约束。
- 关系型查询。
- 审计和对账。
- 数据迁移需求。

DynamoDB 也支持事务和条件写入，但数据建模方式与 PostgreSQL 不同。

因此本题优先使用 Aurora PostgreSQL 保存核心交易数据，而不是仅仅因为 DynamoDB 扩展能力强就改变整个业务数据模型。

## **5.5 为什么不全部使用 Kafka**

如果系统只需要：

```plaintext
Producer → Queue → Worker
```

那么 SQS 通常已经能够满足需求。

Kafka 更适合：

```plaintext
Event Stream
  |
  +-- Consumer Group A
  +-- Consumer Group B
  +-- Consumer Group C
  |
Historical Replay
Stream Processing
Partition Ordering
```

Kafka 提供了不同的事件处理能力，同时引入 Partition Planning、Consumer Group、Retention、Broker Capacity 等设计问题。

本题选择 SQS、SNS 和 EventBridge，不是因为 Kafka 不好，而是因为当前业务需求不要求承担额外的事件流平台复杂度。

## **5.6 同步调用与异步调用**

| 场景     | 推荐模式  | 原因             |
| ------ | ----- | -------------- |
| 用户登录   | 同步    | 用户需要立即获得身份验证结果 |
| 商品查询   | 同步    | 用户需要立即获得商品信息   |
| 订单接收   | 同步持久化 | 必须明确请求是否已被接收   |
| 订单后续处理 | 异步    | 隔离复杂业务流程       |
| 邮件通知   | 异步    | 不应阻塞订单完成       |
| 报表计算   | 异步    | 允许延迟处理         |

异步化不意味着所有接口都应该返回 HTTP 202。

是否异步必须由业务交互语义决定。

## **5.7 高可用架构的成本**

假设三个 AZ 正常处理峰值需要 48 个 Pod，但为了容忍一个 AZ 故障，需要部署 72 个 Pod。

额外计算容量：

\\[ \frac{72-48}{48}=50\\% \\]

这 50% 的额外容量是高可用性的成本之一。

企业还需要承担：

- 多 AZ 数据库实例。
- 跨 AZ 网络流量。
- 多 NAT Gateway。
- 跨区域数据复制。
- 灾备区域计算资源。
- 日志与监控。
- 数据备份。
- 安全治理。
- 平台工程人员成本。

不能在没有明确成本模型的情况下承诺架构同时达到最高可用性、最高性能和最低成本。

## **5.8 Architecture Decision Records**

重要架构决策应记录为 ADR。

| ADR     | 决策                      | 主要代价               |
| ------- | ----------------------- | ------------------ |
| ADR-001 | 使用 Multi-Account        | 账户管理复杂度            |
| ADR-002 | 使用三个 AZ                 | 冗余及网络成本            |
| ADR-003 | 使用 EKS                  | Kubernetes 运维复杂度   |
| ADR-004 | 使用 Aurora PostgreSQL    | Writer 扩展边界        |
| ADR-005 | 使用 SQS                  | 不提供完整 Kafka 式事件流能力 |
| ADR-006 | 使用 Warm Standby         | Region 切换存在恢复时间    |
| ADR-007 | 使用单区域写入                 | 跨区域写入延迟和切换约束       |
| ADR-008 | 使用 GitOps               | 需要管理声明式部署流程        |
| ADR-009 | 使用 Terraform            | State 和模块治理        |
| ADR-010 | 使用 Transactional Outbox | 额外存储和事件发布机制        |

一份完整 ADR 应包含：

```plaintext
Title
Status
Context
Requirements
Considered Alternatives
Decision
Rationale
Consequences
Risks
Validation Criteria
Revisit Conditions
```

其中 Revisit Conditions 非常重要。

例如，当 Aurora Writer 持续接近安全吞吐上限，且 SQL 优化和纵向扩容无法解决问题时，应重新评估数据库拆分或分片方案。

架构决策不是永久不变的。

# **第六阶段：详细实现方案**

## **6.1 Kubernetes Deployment Design**

以 Order Service 为例，部署配置需要包含：

| 配置项                      | 教学设计值    |
| ------------------------ | -------- |
| Deployment Replicas      | 根据容量测试确定 |
| CPU Request              | 1 vCPU   |
| Memory Request           | 2 GiB    |
| Memory Limit             | 3 GiB    |
| HPA Minimum Replicas     | 12       |
| HPA Maximum Replicas     | 120      |
| HPA CPU Target           | 60%      |
| Availability Zones       | 3        |
| Max Unavailable          | 0        |
| Max Surge                | 25%      |
| Topology Spread Max Skew | 1        |

这里的最小 12 个副本只是非峰值运行示例，不能直接证明 Order Service 满足 2,000 RPS 峰值及单 AZ 故障要求。

必须根据 Order Service 自身的基准测试结果确定促销期间的最小副本数。

### **Resource Request**

Resource Request 主要用于 Kubernetes 调度和资源规划。

如果 Pod 声明需要 1 vCPU 和 2 GiB Memory，Scheduler 会寻找具有相应可分配资源的 Node。

### **Resource Limit**

Memory Limit 限制容器可以使用的内存。

超过限制可能导致 OOM Kill。

CPU Limit 则可能导致 CPU Throttling，因此需要根据 Java 服务的延迟敏感程度进行评估。

对于 JVM 应用，不能将 Java Heap 设置为容器 Memory Limit 的全部。

因为容器还需要容纳：

- Metaspace。
- Thread Stack。
- Direct Memory。
- Native Memory。
- JVM 自身开销。

## **6.2 Topology Spread Constraints**

假设一个 Deployment 有 12 个 Pod。

理想分布：

```plaintext
AZ-A: 4 Pods
AZ-B: 4 Pods
AZ-C: 4 Pods
```

不合理分布：

```plaintext
AZ-A: 10 Pods
AZ-B:  1 Pod
AZ-C:  1 Pod
```

后者虽然部署了 12 个副本，但一个 AZ 故障可能导致 83% 的副本丢失。

Topology Spread Constraints 可以根据 AZ 或 Node 等拓扑域控制 Pod 分布。

同时需要确保故障后调度策略允许 Pod 在剩余 AZ 恢复，避免过于严格的调度约束阻止恢复。

## **6.3 Pod Disruption Budget**

PDB 用于限制自愿性中断期间允许不可用的 Pod 数量。

例如：

```plaintext
Replicas:     12
MinAvailable: 10
```

在遵循 Eviction API 的节点维护过程中，应尽量保证至少 10 个 Pod 可用。

但 PDB 不能阻止：

- EC2 突然故障。
- AZ 故障。
- 应用进程崩溃。
- OOM Kill。
- 所有类型的主动删除操作。

因此 PDB 不是高可用性的替代方案。

Deployment Rolling Update 的可用性主要还需要通过 Deployment 自身的更新策略控制。

## **6.4 Health Check**

| Probe           | 判断内容         | 失败结果         |
| --------------- | ------------ | ------------ |
| Startup Probe   | 应用是否完成启动     | 持续失败可能导致容器重启 |
| Readiness Probe | 是否能够接收流量     | 从可用服务端点移除    |
| Liveness Probe  | 应用是否陷入不可恢复状态 | 重启容器         |

### **常见错误**

将数据库连接状态直接作为 Liveness Probe 的核心条件。

```plaintext
Database Temporarily Unavailable
           |
All Application Liveness Checks Fail
           |
All Pods Restart
           |
Connection Storm
           |
Database Recovery Becomes Harder
```

数据库暂时不可用，不代表应用进程本身已经进入不可恢复状态。

Liveness Probe 应主要判断应用自身是否健康。

Readiness Probe 可以考虑必要依赖，但也必须避免共享依赖故障导致所有实例同时被移除、无法提供任何降级能力。

## **6.5 Graceful Shutdown**

应用发布或 Node Drain 时，应按照合理顺序停止服务：

```plaintext
Pod Termination Begins
          |
Stop Accepting New Requests
          |
Remove From Traffic Routing
          |
Complete In-flight Requests
          |
Stop Message Consumption
          |
Close Database Connections
          |
Application Exits
```

必须协调：

- Kubernetes Termination Grace Period。
- ALB Deregistration Delay。
- Spring Boot Graceful Shutdown。
- 消息消费者停止机制。
- 数据库事务完成时间。

这些机制存在传播延迟，不能假设 Pod 一进入 Terminating 状态，所有上游流量就立即停止。

## **6.6 API Contract 与幂等性**

订单创建接口：

```http
POST /api/v1/orders
Authorization: Bearer <access-token>
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
Content-Type: application/json
```

请求体：

```json
{
  "customerId": "C10001",
  "items": [
    {
      "productId": "P10001",
      "quantity": 2
    }
  ],
  "currency": "EUR"
}
```

成功接收：

```json
{
  "orderId": "O202612280001",
  "status": "ACCEPTED"
}
```

HTTP Status：

```plaintext
202 Accepted
```

该响应表示：

- 请求已经被持久化接收。
- 后续处理尚未完成。
- 用户可以通过订单查询接口获取状态。

它不表示已经完成支付或者库存扣减。

同一个用户使用相同 Idempotency-Key 重试时，系统应该返回相同业务操作的结果，而不是创建第二个订单。

如果相同 Key 对应不同请求内容，则应该明确拒绝，例如返回 HTTP 409。

## **6.7 Transactional Outbox**

错误设计：

```plaintext
1. Save Order to Database
2. Publish Message to SQS
```

如果步骤 1 成功，步骤 2 失败：

```plaintext
Order exists
Message does not exist
Order never gets processed
```

反过来先发送消息，也可能出现消息存在但订单记录不存在的问题。

正确设计：

```plaintext
Single Database Transaction
│
├── Insert Order
├── Insert Idempotency Record
└── Insert Outbox Event

COMMIT
```

独立 Outbox Publisher 读取未发布事件并发送到 SQS。

```plaintext
Outbox Event
    |
Publish to SQS
    |
Mark as Published
```

如果消息发送成功后，Publisher 在标记之前崩溃，那么同一事件可能被再次发送。

因此 Transactional Outbox 解决的是数据库状态与事件持久化之间的原子性问题，并不自动提供端到端 Exactly-once Processing。

消费者仍然需要幂等。

## **6.8 SQS 消费者设计**

假设订单处理通常需要 3 秒。

可以将初始 Visibility Timeout 设置为 30 秒，并根据实际处理时间分布进行调整。

处理流程：

```plaintext
Receive Message
      |
Check Event ID
      |
Execute Business Transaction
      |
Commit Business Result
      |
Delete Message
```

如果消费者在事务提交后、删除消息之前崩溃：

```plaintext
Database Transaction: Committed
SQS Message:         Not Deleted
```

Visibility Timeout 到期后，消息可能再次被消费。

因此业务处理必须通过 Event ID、唯一约束、条件更新或其他业务幂等机制识别重复操作。

如果处理时间可能超过 Visibility Timeout，应考虑延长消息可见性时间。

超过最大接收次数的消息进入 DLQ，由运维或业务恢复流程处理。

DLQ 不应成为无人管理的永久消息存储。

## **6.9 Timeout Budget**

假设订单接收 API 的 P99 目标为 300ms。

参考延迟预算：

| 阶段    | 设计预算  |
| ----- | ----- |
| 网络及入口 | 40ms  |
| 身份验证  | 20ms  |
| 应用处理  | 40ms  |
| 数据库事务 | 100ms |
| 响应传输  | 30ms  |
| 安全余量  | 70ms  |
| 总预算   | 300ms |

这些是用于指导设计的预算，不代表各组件的 P99 可以简单相加得到精确的端到端 P99。

最终必须通过端到端负载测试测量。

内部调用的 Timeout 需要服从上层请求的剩余 Deadline。

例如，上层请求只剩 80ms 时，不应该再发起一个允许等待 5 秒的同步调用。

## **6.10 Retry 与 Retry Amplification**

假设调用链包含：

```plaintext
API Gateway
    |
Service A
    |
Service B
    |
Database
```

如果三个调用层分别允许一次初始尝试加两次重试，那么最坏情况下底层操作可能被尝试：

\\[ 3^3=27 \\]

原始 1,000 RPS 可能放大为大量额外底层调用。

因此 Retry 必须：

- 有最大尝试次数。
- 有 Exponential Backoff。
- 有 Jitter。
- 服从整体 Deadline。
- 区分可重试与不可重试错误。
- 只对具备安全重试语义的操作使用。
- 尽量避免多层独立重试。

支付请求尤其不能因为网络超时就盲目重复扣款。

## **6.11 Circuit Breaker**

Circuit Breaker 有三个典型状态：

```plaintext
CLOSED
  |
Failure Threshold Reached
  |
OPEN
  |
Recovery Waiting Period
  |
HALF_OPEN
  |
  +-- Successful Probe --> CLOSED
  |
  +-- Failed Probe ------> OPEN
```

当 Payment Provider 持续超时时，Circuit Breaker 可以阻止大量请求继续占用线程和连接。

但 Circuit Breaker 打开之后，订单业务必须具有明确状态：

```plaintext
PAYMENT_PENDING
```

不能直接返回虚假的支付成功。

Circuit Breaker 保护的是系统资源，不是自动完成业务恢复。

## **6.12 Bulkhead Isolation**

错误设计：

```plaintext
Shared Thread Pool: 200 Threads

Product Requests
Order Requests
Payment Requests
Reporting Requests
```

如果 Reporting Service 的慢查询占满 200 个线程，其他业务也可能无法执行。

改进设计：

```plaintext
Product Pool:   Independent
Order Pool:     Independent
Payment Pool:   Independent
Reporting Pool: Independent
```

在企业级 AWS 架构中，Bulkhead 可以存在于多个层次：

| 层次          | 隔离方式                        |
| ----------- | --------------------------- |
| AWS Account | Production 与 Development 隔离 |
| Kubernetes  | Namespace、Quota、Node Pool   |
| Application | Thread Pool、Semaphore       |
| Database    | Connection Pool、独立 Cluster  |
| Messaging   | 独立 Queue                    |
| Network     | VPC、Subnet、Security Group   |

需要注意：Namespace 本身不是完整的安全隔离边界，必须结合权限、网络策略和资源限制。

## **6.13 IAM 与工作负载身份**

错误做法是在 Spring Boot 配置文件中保存长期 AWS Access Key。

正确做法是通过 EKS Pod Identity 或 IRSA 为工作负载提供临时凭证。

```plaintext
Order Service Pod
       |
Kubernetes Service Account
       |
Associated IAM Role
       |
Temporary AWS Credentials
       |
Authorized SQS Queue
```

不同服务使用不同 IAM Role。

| Service              | 权限范围       |
| -------------------- | ---------- |
| Order Service        | 访问指定订单队列   |
| Notification Service | 访问指定通知服务   |
| Reporting Service    | 读取指定 S3 数据 |
| Product Service      | 读取指定商品资源   |

不应该让所有 Pod 共享一个具有管理员权限的 IAM Role。

## **6.14 Secrets Management**

数据库密码、外部 API Secret 等敏感信息存储在 AWS Secrets Manager。

应用通过受控身份获取 Secret。

```plaintext
Application Pod
      |
Workload IAM Role
      |
Secrets Manager
      |
KMS Protected Secret
```

必须考虑：

- Secret Rotation。
- 应用连接池更新。
- Secret 缓存。
- 访问审计。
- 最小权限。
- Secrets Manager 暂时不可用时的行为。

不能假设 Secret Rotation 完成后，所有正在运行的应用会自动更新已经建立的数据库连接。

## **6.15 数据加密与 GDPR**

| 数据状态                     | 保护机制                   |
| ------------------------ | ---------------------- |
| Data in Transit          | TLS                    |
| Data at Rest             | KMS 支持的加密              |
| Database Backup          | 加密备份                   |
| S3 Objects               | Server-side Encryption |
| Sensitive Logs           | 脱敏与访问控制                |
| Cross-Region Replication | 加密传输及目标区域密钥            |

GDPR 合规不仅意味着将数据部署在欧洲 Region。

还需要处理：

- 数据最小化。
- 数据保留期限。
- 用户数据访问请求。
- 删除与更正请求。
- 合法处理依据。
- 第三方数据处理。
- 跨境访问。
- 安全事件处理。
- 审计记录。

AWS 提供基础设施和安全能力，但企业仍然需要承担自身的数据保护责任。

## **6.16 Observability Architecture**

```plaintext
Spring Boot Applications
          |
    OpenTelemetry SDK
          |
 OpenTelemetry Collector
          |
          +-- Metrics --> Prometheus / CloudWatch
          |
          +-- Traces ---> Trace Backend
          |
          +-- Logs -----> Centralized Logging
                              |
                           Grafana
```

必须建立三类可观测性数据：

| 类型      | 作用       |
| ------- | -------- |
| Metrics | 判断系统整体状态 |
| Logs    | 分析具体事件   |
| Traces  | 追踪跨服务调用链 |

### **RED Method**

适合面向请求的服务：

```plaintext
Rate
Errors
Duration
```

### **USE Method**

适合基础设施资源：

```plaintext
Utilization
Saturation
Errors
```

例如：

- API Request Rate。
- HTTP 5xx Rate。
- P95/P99 Latency。
- CPU Utilization。
- JVM Heap Usage。
- GC Pause。
- Database Connection Saturation。
- SQS Message Age。
- Pod Pending Count。

### **业务指标**

不能只监控技术指标。

即使 CPU、Memory 和 HTTP 200 都正常，也可能出现：

- 大量订单停留在 PAYMENT_PENDING。
- 支付成功但订单未确认。
- 库存预留后未释放。
- 消息消费成功但业务状态未更新。

因此必须同时监控 Business KPIs。

## **6.17 CI/CD Architecture**

```plaintext
Developer
    |
GitHub Pull Request
    |
Code Review
    |
CI Pipeline
    |
    +-- Unit Test
    +-- Integration Test
    +-- Security Scan
    +-- Dependency Scan
    +-- Container Build
    +-- Image Scan
    |
Amazon ECR
    |
GitOps Configuration Update
    |
Argo CD
    |
Development
    |
Testing
    |
Staging
    |
Production
```

应采用不可变镜像标识，例如 Image Digest，而不是依赖可被覆盖的 `latest` Tag。

同一个经过验证的构建产物逐步晋升到不同环境。

不应该在每个环境重新构建一份可能不同的应用镜像。

## **6.18 Canary Deployment**

假设部署 Order Service V2。

```plaintext
Initial:
V1 = 100%
V2 =   0%

Stage 1:
V1 =  95%
V2 =   5%

Stage 2:
V1 =  75%
V2 =  25%

Stage 3:
V1 =  50%
V2 =  50%

Final:
V1 =   0%
V2 = 100%
```

每个阶段需要验证：

- Error Rate。
- P99 Latency。
- JVM Memory。
- Database Load。
- Order Completion Rate。
- Payment Failure Rate。
- Business Invariants。

如果 V2 导致错误率明显增加，应停止发布并执行回滚。

但应用版本回滚不等于数据库状态回滚。

## **6.19 Database Schema Evolution**

采用 Expand-Contract Pattern。

例如将数据库字段 `customer_name` 迁移至 `customer_full_name`。

```plaintext
Phase 1: Expand
    Add new nullable column

Phase 2: Compatibility
    New application supports both columns

Phase 3: Migration
    Backfill existing data

Phase 4: Switch
    Read from new column

Phase 5: Contract
    Remove old column after compatibility window
```

如果直接删除旧字段，仍然运行的旧版本 Pod 可能立即失败。

零停机发布要求数据库 Schema 与新旧应用版本在过渡期间保持兼容。

## **6.20 Terraform Infrastructure Design**

建议按照生命周期和权限边界组织基础设施。

```plaintext
infrastructure/
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── aurora/
│   ├── redis/
│   ├── sqs/
│   ├── iam/
│   └── observability/
│
└── environments/
    ├── development/
    ├── staging/
    ├── production/
    │   ├── primary-region/
    │   └── disaster-recovery-region/
    └── shared-services/
```

不应该把整个企业所有 AWS 资源放在同一个 Terraform State 中。

否则：

- State Lock 影响多个团队。
- 权限范围过大。
- 一次错误变更可能影响整个系统。
- Plan 和 Apply 时间增长。
- 基础设施生命周期相互耦合。

Terraform State 需要：

- Remote Storage。
- Encryption。
- Locking。
- Versioning。
- Access Control。
- Recovery Procedure。

同时需要通过 Terraform Plan、Code Review 和审批机制管理基础设施变更。

## **6.21 Region Disaster Recovery**

主区域正常运行：

```plaintext
Primary Region
├── Active EKS
├── Aurora Writer
├── Redis
├── SQS
└── Production Traffic

DR Region
├── Warm EKS
├── Aurora Secondary
├── Standby Redis
├── Standby Queues
└── Replicated Artifacts
```

不同资源的灾备方式：

| 资源         | 恢复方式                     |
| ---------- | ------------------------ |
| Aurora     | Aurora Global Database   |
| S3         | Cross-Region Replication |
| ECR        | Cross-Region Replication |
| EKS        | Terraform + GitOps       |
| Redis      | 重新构建或使用适用的跨区域复制机制        |
| Secrets    | 跨区域复制或预置                 |
| KMS        | 目标区域密钥及权限预置              |
| SQS        | 基于持久化业务事件重新发布            |
| OpenSearch | 快照恢复或重新构建索引              |

SQS 队列中的消息不会因为 Aurora Global Database 已经复制，就自动出现在灾备 Region。

这是很多 Multi-Region 架构容易遗漏的地方。

因此 Outbox 和业务状态需要支持灾备后的事件恢复。

## **6.22 Region Failover Runbook**

当主区域发生严重故障时：

```plaintext
1. Detect Regional Failure
2. Confirm Disaster Declaration
3. Prevent Old Primary From Accepting Writes
4. Assess Replication Lag
5. Promote DR Database
6. Activate DR Application Configuration
7. Scale DR Compute Capacity
8. Restore Pending Business Processing
9. Validate Critical Business Operations
10. Switch Production Traffic
11. Reconcile Data and Payments
12. Monitor Recovery
```

最重要的问题之一是防止 Split Brain。

如果主区域并没有完全停止，只是网络连接中断，而灾备区域已经开始接受写入，就可能出现两个区域同时修改核心业务数据。

因此需要设计可靠的 Writer Fencing、流量隔离和灾难切换权限机制。

不能只依靠修改 DNS 来保证旧 Writer 停止处理请求。

## **6.23 RTO 时间预算**

| 恢复阶段      | 目标时间  |
| --------- | ----- |
| 故障检测      | 2 分钟  |
| 灾难确认与写入隔离 | 3 分钟  |
| 数据库提升     | 5 分钟  |
| 应用扩容与启动   | 8 分钟  |
| 核心业务验证    | 5 分钟  |
| 流量切换      | 2 分钟  |
| 安全余量      | 5 分钟  |
| 合计        | 30 分钟 |

这是一份恢复时间预算，不是 AWS 对这些操作实际耗时的保证。

每一个阶段都需要通过演练测量。

部分步骤可以并行执行，但必须尊重数据一致性和业务恢复的依赖关系。

## **6.24 Failback**

主区域恢复后，不应该立即将流量切回。

此时灾备区域已经成为新的业务写入区域。

需要：

```plaintext
Recovered Original Region
          |
Re-establish Replication
          |
Synchronize Data
          |
Validate Infrastructure
          |
Validate Application Version
          |
Planned Switchover
          |
Resume Normal Topology
```

直接将流量切回旧数据库可能导致数据丢失。

Failback 是一次新的受控迁移，而不是简单撤销 Failover。

## **6.25 FinOps 与成本模型**

假设月度 AWS 预算为 100,000 欧元，可以先建立成本分配目标。

| 成本类别                        | 初始预算     |
| --------------------------- | -------- |
| EKS、EC2 计算资源                | €28,000  |
| Aurora、RDS Proxy            | €20,000  |
| Redis、DynamoDB、OpenSearch   | €10,000  |
| 网络、CloudFront、Load Balancer | €12,000  |
| S3、备份、存储                    | €5,000   |
| 消息服务                        | €3,000   |
| Observability               | €7,000   |
| Disaster Recovery 增量资源      | €10,000  |
| 安全及其他费用                     | €5,000   |
| 合计                          | €100,000 |

这是教学预算分配，不是实际 AWS 报价。

实际成本需要根据：

- Instance Type。
- Region。
- 每小时运行数量。
- Data Transfer。
- Request Volume。
- Storage Volume。
- IOPS。
- Log Ingestion。
- Log Retention。
- Savings Plans。
- Reserved Capacity。

进行计算。

### **单位业务成本**

如果每天处理 50 万笔订单：

\\[ 500000\times30=15000000 \\]

每月约 1,500 万笔订单。

\\[ \frac{100000}{15000000}\approx0.00667 \\]

平均每笔订单分摊的 AWS 基础设施成本约为 0.0067 欧元。

这个指标可以作为 FinOps 的业务单位成本参考，但不包括支付手续费、人员、软件许可证等全部业务成本。

# **第七阶段：测试与可量化验收**

架构图只能证明设计意图，不能证明系统已经满足需求。

真正的架构验收必须通过可重复的实验完成。

## **7.1 测试环境要求**

性能测试环境应尽量接近生产环境：

- 相同的 AWS Region 和 AZ 拓扑。
- 相同的 Instance Type。
- 相同的应用版本。
- 相同的数据库配置。
- 具有代表性的数据量和访问分布。
- 相同的缓存策略。
- 相同的 Autoscaling 策略。
- 相同的网络和安全配置。

不能使用只有几千条记录的数据库，证明具有数亿条记录的生产数据库能够满足延迟要求。

## **7.2 Baseline Performance Test**

目的：确定单个应用实例的真实安全处理能力。

| 测试条件    | 要求       |
| ------- | -------- |
| 初始流量    | 50 RPS   |
| 流量增长    | 逐步增加     |
| 每阶段持续时间 | 10 分钟    |
| 最大流量    | 直到出现性能边界 |
| 数据分布    | 模拟真实业务   |

需要记录：

- Throughput。
- P50、P95、P99。
- CPU。
- Memory。
- GC。
- Thread Pool Saturation。
- Database Connections。
- Error Rate。

假设得到以下教学结果：

| 单 Pod RPS | CPU | P99   | 错误率   |
| --------- | --- | ----- | ----- |
| 100       | 25% | 80ms  | 0%    |
| 200       | 45% | 110ms | 0%    |
| 250       | 60% | 150ms | 0%    |
| 300       | 75% | 210ms | 0.01% |
| 400       | 95% | 900ms | 2%    |

此时选择 250 RPS 作为安全运行容量，比直接使用 400 RPS 更合理。

最大吞吐量不是安全生产容量。

## **7.3 Peak Load Test**

| 项目       | 验收条件       |
| -------- | ---------- |
| 总流量      | 30,000 RPS |
| 持续时间     | 60 分钟      |
| 订单创建     | 2,000 RPS  |
| 商品查询 P99 | ≤ 200ms    |
| 订单接收 P99 | ≤ 300ms    |
| 系统成功率    | ≥ 99.99%   |
| 内存       | 无持续异常增长    |
| 消息积压     | 不持续失控      |
| 数据正确性    | 无超卖、重复扣款   |

测试期间应使用真实业务比例，而不是只调用最容易处理的 Health Check 或缓存接口。

同时应区分 Cold Cache 和 Warm Cache 测试。

## **7.4 Spike Test**

测试场景：

```plaintext
Initial Load:  30,000 RPS
Spike Load:    60,000 RPS
Duration:      60 seconds
Recovery Load: 30,000 RPS
```

验收目标：

- 系统不发生整体崩溃。
- 核心业务维持约定成功率和延迟。
- 不发生数据库连接耗尽。
- 不发生无限消息积压。
- 流量恢复后系统能够自动回到稳定状态。
- 不产生重复订单和重复支付。

如果测试只能通过大量拒绝合法请求维持稳定，则证明了故障保护机制有效，但没有证明系统满足完整突发流量要求。

## **7.5 Soak Test**

持续运行 24 至 72 小时。

目的：

- 发现 Memory Leak。
- 发现 Connection Leak。
- 发现 Thread Leak。
- 发现缓存持续增长。
- 发现长时间运行后的 GC 问题。
- 发现数据库资源累积问题。
- 发现日志存储和消息积压问题。

短时间性能测试通过，不代表系统能够长期稳定运行。

## **7.6 AZ Failure Test**

初始条件：

```plaintext
AZ-A: Healthy
AZ-B: Healthy
AZ-C: Healthy

Traffic: 30,000 RPS
```

通过受控故障注入模拟 AZ-A 工作负载及相关网络路径不可用。

预期：

```plaintext
AZ-A: Unavailable
AZ-B: Healthy
AZ-C: Healthy
```

验收标准：

| 指标       | 目标                 |
| -------- | ------------------ |
| 剩余核心业务容量 | 30,000 RPS         |
| 数据正确性    | 不受破坏               |
| ALB 路由   | 停止向故障目标发送新流量       |
| 数据库      | 保持可用或完成受控 Failover |
| 网络出口     | 剩余 AZ 正常           |
| 消息处理     | 剩余消费者继续运行          |
| 故障预算     | 不超过约定的事件级预算        |

还应分别测试：

- AZ 中的数据库 Writer 故障。
- NAT Gateway 路径不可用。
- EKS Node 大规模不可用。
- AZ 恢复后的 Pod 重新分布。

仅仅删除一个 Pod 不能证明整个 AZ 故障恢复能力。

## **7.7 Database Failover Test**

测试过程：

```plaintext
Normal Order Traffic
        |
Aurora Writer Failure
        |
Reader Promotion
        |
Application Reconnection
        |
Transaction Recovery
```

验收内容：

- 实际 Failover 时间。
- 失败事务数量。
- 客户端重试行为。
- 数据库连接恢复时间。
- 是否存在重复业务操作。
- 是否存在无法追踪的订单。
- 是否出现连接风暴。

尤其需要验证事务提交结果不确定的场景。

```plaintext
Database commits transaction
        |
Network connection breaks
        |
Client receives timeout
```

客户端不能因为收到 Timeout 就认为事务一定失败。

## **7.8 Redis Failure Test**

关闭或者隔离缓存访问路径。

观察：

- Cache Hit Ratio。
- Database Read Throughput。
- Database CPU。
- Connection Pool Saturation。
- API Latency。
- Load Shedding。
- Stale Data Serving。

验收标准不是 Redis 故障后所有请求都直接访问数据库。

验收标准是缓存故障不会导致核心数据库及交易业务整体崩溃，并且商品查询按照预先定义的降级契约运行。

## **7.9 External Dependency Failure Test**

模拟支付提供商：

| 故障类型     | 预期行为                  |
| -------- | --------------------- |
| HTTP 500 | 有限重试或进入待处理状态          |
| Timeout  | 不盲目重复扣款               |
| 高延迟      | Timeout 与 Bulkhead 生效 |
| 长时间不可用   | Circuit Breaker 打开    |
| 恢复正常     | 受控恢复处理                |
| 重复回调     | 幂等处理                  |
| 回调乱序     | 按业务状态机处理              |

最重要的验收条件：

支付提供商故障不能导致整个零售平台失去商品查询、登录和订单接收能力。

## **7.10 Message Duplicate Test**

向消费者重复投递同一个业务事件 100 次。

预期：

```plaintext
Message Deliveries:     100
Business Effect:          1
Duplicate Effects:        0
```

需要验证：

- 数据库记录。
- 库存变化。
- 支付操作。
- 订单状态。
- 消费者幂等记录。

同时在业务事务提交后、消息删除之前注入消费者崩溃。

只有在这种情况下仍然满足业务不变量，才能证明幂等设计有效。

## **7.11 Region Disaster Recovery Test**

完整演练主 Region 不可用。

| 指标               | 验收要求         |
| ---------------- | ------------ |
| RTO              | ≤ 30 分钟      |
| RPO              | ≤ 5 分钟       |
| 数据库              | 灾备区域可写       |
| EKS              | 恢复约定容量       |
| DNS/流量入口         | 正确切换         |
| IAM              | 权限正常         |
| Secrets          | 应用能够读取       |
| Container Images | 可正常获取        |
| 消息处理             | 未完成业务能够恢复    |
| 支付对账             | 不存在无法追踪的资金差异 |
| Split Brain      | 不允许发生        |

RPO 的验证不能只查看数据库 Replication Lag 指标。

应该通过已知业务记录、事件时间和恢复后的实际数据进行核对。

RTO 则从业务中断开始计时，直到约定的核心业务能力恢复，而不是数据库完成提升就停止计时。

## **7.12 Deployment Failure Test**

发布一个存在受控故障的新版本。

例如：

```plaintext
V1:
Error Rate = 0.01%

V2:
Error Rate = 5%
```

验收要求：

- Canary 阶段检测到异常。
- 自动或人工停止进一步发布。
- 恢复旧版本流量。
- 数据库 Schema 仍然兼容。
- 已经产生的业务状态能够正确处理。
- 不需要关闭整个生产环境。

## **7.13 Security Test**

| 测试                        | 验收标准        |
| ------------------------- | ----------- |
| 未授权访问数据库                  | 被拒绝         |
| 跨服务 IAM 越权                | 被拒绝         |
| Development 访问 Production | 未授权访问被拒绝    |
| ALB Origin 绕过             | 被阻止         |
| Secret 泄露扫描               | 无已知未处理的敏感信息 |
| Container Vulnerability   | 满足企业风险接受标准  |
| 数据传输                      | 使用批准的加密协议   |
| 审计日志删除尝试                  | 被权限控制阻止或检测  |
| Backup Restore            | 能够恢复且满足数据要求 |

安全测试不能只依赖漏洞扫描报告，还需要验证权限边界和实际攻击路径。

## **7.14 最终架构验收清单**

以下项目必须具有实际测试记录、监控数据或恢复演练证据，才能标记为通过。

- 30,000 RPS 持续负载测试通过。
- 60,000 RPS 突发流量测试通过。
- 商品查询 P99 ≤ 200ms。
- 订单接收 P99 ≤ 300ms。
- 单 AZ 故障后核心容量满足要求。
- Aurora Failover 验证通过。
- Redis 故障不会拖垮核心数据库。
- 消息重复投递不产生重复业务效果。
- 支付提供商故障隔离有效。
- Region RTO ≤ 30 分钟。
- Region RPO ≤ 5 分钟。
- 核心业务数据对账通过。
- Canary Deployment 与回滚通过。
- 数据库版本兼容性通过。
- IAM 与网络隔离验证通过。
- 备份恢复验证通过。
- 实际成本符合批准预算。
- 生产可观测性与告警验收通过。

# **第八阶段：架构面试答辩**

## **8.1 第一轮：独立完成架构设计**

面试官：

> 我们是一家欧洲大型零售企业，目前使用传统数据中心。每天处理 50 万笔订单，峰值达到 30,000 RPS，未来五年预计每年增长 30%。我们希望迁移至 AWS，实现 99.99% 可用性，并且能够抵御单 AZ 故障和 Region 灾难。
>
> 请你作为 Solution Architect，设计完整的企业级云原生架构。

你应该能够在没有参考答案的情况下，按照以下顺序展开：

```plaintext
1. Requirement Clarification
2. Business Criticality
3. SLI / SLO / RTO / RPO
4. Capacity Estimation
5. AWS Account Architecture
6. Network Architecture
7. Application Architecture
8. Data Architecture
9. Integration Architecture
10. High Availability
11. Disaster Recovery
12. Security
13. Observability
14. CI/CD
15. Cost Optimization
16. Validation Strategy
```

不应该一开始就回答：

> 我会使用 EKS、Aurora、Redis 和 Kafka。

因为在尚未分析业务需求之前，这些技术选型缺乏论证依据。

## **8.2 第二轮：高可用性追问**

### **Question 1**

你部署了三个 AZ，每个 AZ 有 10 个 Pod，每个 Pod 可以处理 200 RPS。

系统需要处理 6,000 RPS。

是否满足单 AZ 故障后的高可用要求？

**参考答案：**

正常容量：

\\[ 30\times200=6000 \\]

单 AZ 故障后：

\\[ 20\times200=4000 \\]

不满足。

至少需要每个 AZ 15 个 Pod，总计 45 个 Pod，才能在损失一个 AZ 后仍保留 6,000 RPS 的安全处理能力。

还需要验证 Node、数据库、网络和下游服务具有相应剩余容量。

### **Question 2**

EKS 是 AWS 托管服务，为什么还需要考虑 Multi-AZ？

**参考答案：**

AWS 托管的是 EKS Control Plane，但应用 Pod、Worker Nodes、数据库和业务依赖仍然具有各自的故障边界。

Control Plane 高可用不等于应用高可用。

### **Question 3**

为什么三个分别部署在不同 AZ 的数据库实例，也不能保证业务 100% 可用？

**参考答案：**

因为数据库仍然可能发生：

- Writer Failover。
- 事务中断。
- 连接失败。
- 软件缺陷。
- 数据错误。
- 错误 Schema Migration。
- Region Failure。

冗余降低部分故障风险，但不能消除所有故障。

## **8.3 第三轮：扩展性追问**

### **Question 4**

HPA 已经把 Pod 从 20 个扩展至 100 个，为什么系统吞吐量没有增长？

**参考答案：**

需要检查：

- 新 Pod 是否处于 Pending。
- Node 是否具有足够资源。
- Subnet IP 是否耗尽。
- 数据库 Writer 是否饱和。
- 数据库连接是否耗尽。
- Redis 是否出现热点。
- 下游服务是否达到容量上限。
- ALB 是否存在异常目标。
- 应用内部锁是否限制并发。

水平扩展只能解决适合水平扩展的瓶颈。

### **Question 5**

为什么 CPU 使用率只有 20%，系统却出现严重超时？

**参考答案：**

系统可能是 I/O Bound，而不是 CPU Bound。

例如：

```plaintext
Application Threads
       |
Waiting for Database Connection
       |
Waiting for Slow SQL
       |
Waiting for External API
```

线程大量等待时，CPU 使用率可以很低，但请求延迟很高。

因此不能只使用 CPU 判断系统负载。

### **Question 6**

为什么扩容可能使系统故障更加严重？

**参考答案：**

增加 Pod 可能同时增加：

- 数据库连接数。
- 下游调用量。
- 缓存访问量。
- 消息消费速度。
- 网络流量。

如果真正瓶颈在数据库或外部依赖，扩容应用可能进一步压垮瓶颈资源。

必须结合 Backpressure、连接预算和下游容量设计。

## **8.4 第四轮：数据库追问**

### **Question 7**

Aurora Writer CPU 已经达到 95%，增加三个 Reader 能否解决问题？

**参考答案：**

取决于 Writer 的负载来源。

如果大量读取错误地发送到 Writer，将读取迁移到 Reader 可能有效。

如果瓶颈来自写入事务、锁竞争、写入 IOPS 或索引维护，增加 Reader 通常不能直接解决问题。

需要先分析实际负载，再决定优化、纵向扩容、业务拆分或分片。

### **Question 8**

为什么使用 RDS Proxy 后仍然可能出现连接问题？

**参考答案：**

RDS Proxy 可以管理和复用适合复用的数据库连接，但数据库处理能力仍然有限。

长事务、Session Pinning、连接等待和数据库资源饱和仍然可能成为瓶颈。

RDS Proxy 不是数据库无限扩容机制。

### **Question 9**

为什么不能把所有查询都发送到 Aurora Reader？

**参考答案：**

部分业务需要 Read-after-write Consistency。

例如用户创建订单后立即查询订单状态，如果读取存在延迟的 Reader，可能暂时找不到刚刚创建的订单。

需要根据业务一致性要求选择 Writer、Reader 或其他一致性机制。

## **8.5 第五轮：灾难恢复追问**

### **Question 10**

Aurora Global Database 已经配置完成，是否意味着 Multi-Region 架构已经完成？

**参考答案：**

不是。

还需要考虑：

- 应用计算资源。
- Container Images。
- IAM。
- Secrets。
- KMS。
- 网络。
- DNS。
- SQS。
- Redis。
- 外部支付连接。
- 数据一致性。
- Writer Fencing。
- 故障恢复流程。

数据库复制只是灾难恢复的一部分。

### **Question 11**

主 Region 故障后，为什么不能立即提升灾备数据库并切换 DNS？

**参考答案：**

因为需要判断：

- 旧 Writer 是否仍然能够接受写入。
- 灾备数据库的数据恢复点。
- 是否存在未复制事务。
- 灾备应用是否准备完成。
- 消息是否需要恢复。
- 业务是否能够安全运行。

直接切换可能引发 Split Brain 或数据丢失。

### **Question 12**

如果业务方要求 RPO = 0，现有架构是否满足？

**参考答案：**

不能保证。

Aurora Global Database 的跨区域异步复制可能存在尚未复制的数据。

如果要求已确认的关键事务在 Region 灾难中零数据损失，需要重新评估跨区域同步持久化、业务确认条件、共识机制和写入延迟。

同时需要明确网络分区时，系统是否愿意牺牲写入可用性来保护一致性。

## **8.6 第六轮：成本与技术选型追问**

### **Question 13**

如果公司要求 AWS 成本降低 40%，你会怎样做？

**参考答案：**

首先分析 Cost Breakdown，而不是直接删除冗余资源。

优先评估：

- EC2 Rightsizing。
- 非生产环境定时关闭。
- Savings Plans。
- 合适工作负载使用 Spot。
- CloudFront Cache Hit Ratio。
- NAT Gateway Data Processing。
- Log Retention。
- S3 Lifecycle。
- Aurora 实例利用率。
- 不必要的跨 AZ 数据传输。
- 低价值服务的灾备等级。

如果削减成本必须降低高可用性或容灾能力，则需要由业务方明确接受风险。

### **Question 14**

为什么选择 EKS 而不是 ECS？

**参考答案：**

本题存在多个工程团队、Kubernetes 标准化需求、GitOps、自定义扩容以及专门的平台团队，因此 EKS 具有合理依据。

如果团队规模较小，工作负载主要运行在 AWS，且没有 Kubernetes 生态需求，ECS 可能降低平台复杂度和总体运维成本。

选择依据应该是需求与组织能力，而不是技术流行程度。

### **Question 15**

为什么选择 Warm Standby 而不是 Active-Active？

**参考答案：**

因为本题允许 30 分钟 RTO，同时核心交易业务需要严格控制写入冲突和资金一致性。

Warm Standby 可以在满足恢复目标的前提下，降低跨区域多写复杂度。

但必须验证恢复时间。如果实际恢复无法满足业务目标，则需要提高灾备容量或改变灾备策略。

## **8.7 第七轮：需求变更**

真正的 Solution Architect 面试不会在初始设计完成后结束。

面试官通常会改变某个关键条件，要求你重新评估整个架构。

### **Scenario A：流量增加十倍**

新需求：

```plaintext
Peak Traffic:
30,000 RPS → 300,000 RPS
```

需要重新评估：

- CloudFront Cache Hit Ratio。
- ALB Capacity。
- EKS Cluster Capacity。
- AWS Service Quotas。
- VPC IP Capacity。
- Aurora Writer。
- Redis Sharding。
- OpenSearch Sharding。
- SQS 消费能力。
- 跨服务调用放大。
- 数据库分片。
- 多 Cluster 或 Cell-based Architecture。

不能简单回答增加十倍 EC2。

### **Scenario B：区域灾难 RTO 从 30 分钟缩短到 60 秒**

现有 Warm Standby 方案可能无法满足要求。

需要考虑：

- 更高比例的灾备预置容量。
- Hot Standby。
- Active-Active Read。
- Global Traffic Management。
- 更快的数据库提升。
- 自动化灾难检测与切换。
- Writer Fencing。
- 预先建立的应用连接与配置。

如果数据库切换本身就需要超过 60 秒，那么单纯优化 DNS 没有意义。

### **Scenario C：增加美国和亚洲业务**

需要重新分析：

- 用户访问延迟。
- 数据驻留。
- 全球流量路由。
- 区域数据所有权。
- 跨区域订单和库存。
- 全球身份验证。
- 数据跨境传输。
- 多区域支付提供商。

可能演进为 Regional Cell Architecture。

```plaintext
Global Entry
     |
     +-- Europe Cell
     |     ├── Application
     |     ├── Database
     |     └── Messaging
     |
     +-- America Cell
     |     ├── Application
     |     ├── Database
     |     └── Messaging
     |
     +-- Asia Cell
           ├── Application
           ├── Database
           └── Messaging
```

每个 Cell 具有相对独立的业务处理能力和故障边界。

但是需要明确哪些数据属于区域、哪些数据属于全局，以及跨区域业务如何协调。

### **Scenario D：一个 AWS Account 被攻破**

Multi-AZ 和 Multi-Region 无法直接解决身份凭证被盗或者账户权限被滥用的问题。

需要依赖：

- Multi-Account Isolation。
- SCP。
- Least Privilege。
- 独立日志账户。
- 独立备份账户。
- Backup Vault Lock。
- 凭证撤销。
- 安全事件响应。
- 受保护的基础设施恢复流程。

这说明 Security Architecture 本身也是 Resilience Architecture 的组成部分。

# **第九部分：最终知识掌握标准**

完成本篇学习后，你应该能够独立完成以下能力验证。

| 能力                    | Senior Software Engineer | Solution Architect |
| --------------------- | ------------------------ | ------------------ |
| AWS Networking        | 能部署和排查应用网络               | 能设计企业级网络与隔离边界      |
| EKS                   | 能部署和维护应用                 | 能设计平台容量、扩展和故障恢复    |
| Database              | 能优化 SQL 和连接池             | 能选择数据架构与一致性策略      |
| Messaging             | 能实现 Producer 和 Consumer  | 能设计异步业务与恢复机制       |
| High Availability     | 能实现服务冗余                  | 能证明端到端高可用          |
| Disaster Recovery     | 能执行恢复操作                  | 能设计 RTO/RPO 并组织验证  |
| Security              | 能正确使用 IAM                | 能设计企业级权限与治理        |
| Observability         | 能定位应用问题                  | 能建立完整 SLI/SLO 体系   |
| CI/CD                 | 能维护 Pipeline             | 能设计企业级交付与回滚策略      |
| FinOps                | 能优化应用资源                  | 能平衡成本、风险和业务目标      |
| Architecture Decision | 能解释实现方案                  | 能论证替代方案与长期演进       |
| Testing               | 能编写测试                    | 能制定架构级验收标准         |

## **最终独立练习**

关闭本篇参考答案，重新面对以下题目：

> 请为一家欧洲大型零售企业设计一套 AWS 云原生架构，支持 30,000 RPS 峰值流量、99.99% 核心业务可用性、单 AZ 故障容忍、30 分钟区域灾难恢复，以及未来五年每年 30% 的业务增长。

你需要独立交付：

1. 业务需求与澄清结果。
2. 可量化的非功能需求。
3. AWS 整体架构。
4. VPC 与网络设计。
5. 计算资源容量推导。
6. 数据库和缓存架构。
7. 异步消息与一致性设计。
8. 高可用与故障隔离方案。
9. Multi-Region Disaster Recovery。
10. Security Architecture。
11. Observability Architecture。
12. CI/CD 与 Infrastructure as Code。
13. 成本估算。
14. Architecture Decision Records。
15. 完整测试与验收方案。

最终判断自己是否真正掌握本篇知识的标准，不是能够背诵多少 AWS 服务，而是能够解释：

- 为什么需要这个组件？
- 为什么选择它而不是其他方案？
- 它的容量边界在哪里？
- 它发生故障时会怎样？
- 它是否引入新的单点故障？
- 如何证明它满足业务要求？
- 当需求改变时，架构应该怎样演进？

**企业级云原生架构的本质，是在业务价值、性能、可靠性、安全性、成本和复杂度之间建立可量化、可验证、可持续演进的平衡。**

说明：本篇的性能数据、容量基准、成本分配及恢复时间均为教学假设，尚未经过真实 AWS 环境测试，也未修改 GitHub 仓库。另外，前文容量增长部分误用了一个可视化图表，不符合你要求的纯 Markdown 原则，复制时可以直接省略该图表，保留其前面的容量计算公式即可。