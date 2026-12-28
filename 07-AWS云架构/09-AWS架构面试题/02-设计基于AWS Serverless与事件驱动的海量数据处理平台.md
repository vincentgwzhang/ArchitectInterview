# **02-设计基于 AWS Serverless 与事件驱动的海量数据处理平台**

本文采用完整的 **End-to-End Solution Architecture** 架构训练模式，从企业业务需求出发，逐步完成需求澄清、容量推导、技术选型、详细设计、故障恢复、测试验收及架构面试答辩。

本题的重点不是简单地掌握 Lambda、SQS、EventBridge、Kinesis 等 AWS 服务，而是理解如何将这些服务组合成一个真正能够承载海量数据、具备故障恢复能力、保证数据处理正确性，同时控制运营成本的企业级数据处理平台。

全文使用 Markdown 原生格式，架构图采用纯文本，不使用图片、交互式组件或独立运行的脚本。

# **第一阶段：业务需求与成功标准**

## **1.1 企业背景**

假设你正在面试一家欧洲大型物联网数据服务公司，职位为 Solution Architect。

该公司为多个行业提供设备数据采集、实时监控、历史数据分析及异常告警服务，包括：

- 工业设备监控。
- 智能物流与车辆追踪。
- 能源消耗监控。
- 环境传感器数据分析。

目前，公司在欧洲拥有约 100 万台注册设备。

每台设备会定期向云端发送遥测数据（Telemetry Data），包括设备状态、温度、压力、电量、地理位置及其他业务指标。

公司需要建设新一代统一数据处理平台，为不同企业客户提供多租户（Multi-tenancy）数据服务。

## **1.2 现有系统及其问题**

现有系统采用传统的同步处理架构。

```plaintext
IoT Devices
     |
     v
Load Balancer
     |
     v
Spring Boot Application
     |
     +---> Data Validation
     |
     +---> Data Transformation
     |
     +---> Business Rules
     |
     +---> PostgreSQL
     |
     +---> Notification Service
```

设备发送数据后，后端应用在同一个请求处理流程中完成数据验证、转换、数据库写入和异常检测。

随着设备数量增长，系统逐渐暴露出以下问题。

| 问题           | 业务影响          |
| ------------ | ------------- |
| 同步处理链路过长     | 数据接收延迟不断增加    |
| 数据库写入压力过大    | 高峰期出现超时       |
| 流量具有突发性      | 固定服务器容量难以匹配   |
| 下游服务故障向上传播   | 设备数据接收失败      |
| 不同业务处理逻辑相互耦合 | 新增业务需要修改核心服务  |
| 缺乏可靠的数据重放机制  | 历史数据难以重新处理    |
| 重试机制不完善      | 数据重复或遗漏       |
| 服务器长期运行      | 低流量时段产生不必要的成本 |

公司决定采用 AWS Serverless 和 Event-Driven Architecture 重建数据平台。

但公司并没有规定所有组件必须使用 Lambda。架构师需要根据实际负载和业务要求选择适当的 AWS 托管服务。

## **1.3 核心业务需求**

### **需求一：海量数据接入**

平台需要持续接收来自设备的数据。

每条数据包含：

```json
{
  "eventId": "evt-8f72a123",
  "tenantId": "tenant-001",
  "deviceId": "device-98231",
  "sequenceNumber": 102938,
  "eventType": "DeviceTelemetry",
  "schemaVersion": 1,
  "eventTime": "2026-12-28T10:30:00Z",
  "payload": {
    "temperature": 82.5,
    "pressure": 101.3,
    "battery": 76
  }
}
```

平台必须支持设备断线重连、数据重试、延迟上传及重复发送。

### **需求二：实时数据处理**

接收到数据后，平台需要完成：

1. 数据格式验证。
2. 数据标准化。
3. 租户与设备身份验证。
4. 数据质量检查。
5. 异常检测。
6. 最新设备状态更新。
7. 原始数据与标准化数据归档。
8. 异常事件通知。

不同处理模块应能够独立扩展和部署。

### **需求三：实时设备监控**

客户能够通过 Dashboard 查询：

- 设备最新状态。
- 最近一段时间的设备指标。
- 当前异常设备。
- 告警历史。
- 数据处理状态。

### **需求四：历史数据分析**

客户能够对过去的数据执行：

- 每日、每周及每月聚合分析。
- 设备运行趋势分析。
- 异常发生频率统计。
- 不同设备之间的性能比较。
- 历史数据重新处理。

### **需求五：可扩展的事件驱动架构**

未来可能新增预测性维护、机器学习推理、计费、设备健康评分等功能。

新增功能不应该要求修改核心数据接入服务，也不应该因为新增消费者而影响已有消费者。

## **1.4 非功能性需求与验收 KPI**

以下数字均为本架构训练题设定的虚构业务指标，并非 AWS 服务的官方性能承诺。

| 指标        | 验收目标                   |
| --------- | ---------------------- |
| 注册设备数量    | 100 万台                 |
| 平均数据接入速率  | 20,000 events/s        |
| 峰值数据接入速率  | 100,000 events/s       |
| 峰值持续时间    | 30 分钟                  |
| 单条事件平均大小  | 1 KB                   |
| 数据接收延迟    | P99 ≤ 200 ms           |
| 实时数据处理延迟  | 99% ≤ 5 秒              |
| 异常告警生成延迟  | 99% ≤ 10 秒             |
| 数据接入月度可用性 | 99.95%                 |
| 重复事件      | 不得产生重复业务副作用            |
| 原始数据保留    | 365 天                  |
| 在线最新设备状态  | 支持实时查询                 |
| 数据重放      | 支持指定时间范围               |
| 可用区故障     | 不丢失已持久接收的数据            |
| 区域级灾难 RPO | ≤ 5 分钟                 |
| 区域级灾难 RTO | ≤ 30 分钟                |
| 基础设施管理    | Infrastructure as Code |
| 数据安全      | 传输加密、存储加密、租户隔离         |

数据量说明：本文容量计算统一采用十进制单位，1 KB = 1,000 bytes，1 TB = 1,000 GB。AWS 服务实际配额及计费单位可能采用不同定义。

## **1.5 初步理解业务规模**

在进行任何 AWS 技术选型之前，首先计算系统需要处理的数据规模。

平均每日事件数量：

\\[ 20,000 \times 86,400 =1,728,000,000 \\]

即每天约 17.28 亿条事件。

平均每日事件数量

# **17.28 亿**

每日原始数据量

# **1.728 TB**

30 天原始数据量

# **51.84 TB**

365 天原始数据量

# **630.72 TB**

以上计算尚未包含：

- 数据副本。
- 索引。
- 事件元数据。
- 标准化后的数据。
- 中间处理结果。
- 跨区域复制。
- 压缩带来的存储节省。

这意味着本题不是普通的 Web Application Architecture，而是一个具有明显数据密集型特征的 **Large-scale Data Processing Architecture**。

如果直接将所有事件写入关系型数据库，并保留一年，架构师必须能够解释数据库如何承担数千亿条记录的写入、索引、查询、维护及归档成本。

# **第二阶段：需求澄清与约束分析**

## **2.1 架构师必须首先澄清的问题**

Solution Architect 不应该收到需求后立即决定使用 Lambda、SQS 和 DynamoDB。

首先需要确定业务语义。

| 澄清问题                | 对架构的影响             |
| ------------------- | ------------------ |
| 设备采用 MQTT 还是 HTTPS？ | 数据接入层选型            |
| 接收成功是否代表处理完成？       | 同步与异步边界            |
| 是否要求全局事件顺序？         | 分区及并行处理能力          |
| 设备是否可能重复发送数据？       | 幂等设计               |
| 设备是否会离线后补传数据？       | 迟到事件处理             |
| 是否允许短时间积压？          | 缓冲容量及消费能力          |
| 不同消费者是否需要独立重放？      | 消息系统选型             |
| 历史查询是交互式还是批处理？      | 数据存储及分析引擎          |
| 是否要求严格实时告警？         | 流处理方案              |
| 区域故障是否允许丢失最近数据？     | 跨区域复制机制            |
| 是否存在 GDPR 删除要求？     | 数据湖设计与生命周期         |
| 成本预算是多少？            | Serverless 与常驻计算选型 |

## **2.2 数据接收成功的定义**

假设设备发送一个事件，平台返回成功。

此时有三种可能的语义。

| 接收语义   | 含义                |
| ------ | ----------------- |
| 网络接收成功 | 服务已经收到数据，但可能尚未持久化 |
| 持久接收成功 | 数据已经进入可靠的持久化系统    |
| 业务处理成功 | 所有必要的业务处理已经完成     |

本题采用第二种：

**平台只有在事件进入可靠的持久化数据流之后，才确认数据已接收。**

后续数据转换、状态更新、归档和告警可以异步执行。

```plaintext
Device
   |
   | Send Event
   v
Ingestion Layer
   |
   | Durable Write
   v
Event Stream
   |
   | Write Confirmed
   v
Acknowledgement to Device
```

这样可以将接入延迟与业务处理延迟分离。

需要特别注意：MQTT QoS 1 的 PUBACK 本身不能证明下游 Kinesis 已经成功写入。如果采用 AWS IoT Core，必须明确区分协议层确认与应用层持久化确认。

## **2.3 数据顺序要求**

海量数据系统通常不应该要求全局顺序。

例如：

```plaintext
Device A: Event 1 -> Event 2 -> Event 3

Device B: Event 1 -> Event 2 -> Event 3
```

Device A 和 Device B 之间没有必要建立统一的全局顺序。

真正需要保护的是同一设备的业务状态。

例如：

```plaintext
Event 101: Temperature = 80
Event 102: Temperature = 90
```

如果 Event 102 先完成处理，而 Event 101 后完成处理，系统不能让最新设备温度从 90 错误地回退至 80。

本题采用以下约束：

- 不要求全局顺序。
- 同一设备拥有可比较的业务版本或序列号。
- 最新状态不能被旧事件覆盖。
- 历史数据允许迟到。
- 迟到事件仍然需要归档和分析。

设备重启导致序列号归零的情况，需要通过持久化设备序列号或额外的设备 generation/epoch 机制解决。

## **2.4 数据一致性要求**

不同业务模块需要不同的一致性保证。

| 业务模块   | 一致性要求     |
| ------ | --------- |
| 原始数据接收 | 持久化保证     |
| 最新设备状态 | 单设备状态单调更新 |
| 异常告警   | 业务幂等      |
| 历史数据分析 | 最终一致性     |
| 每日统计   | 允许延迟及重新计算 |
| 计费记录   | 不允许重复计费   |

架构师不能简单地说整个系统采用 Eventual Consistency 就结束讨论。

必须明确：

- 哪些数据可以延迟。
- 哪些数据允许重新计算。
- 哪些操作不能重复。
- 哪些业务不变量必须始终成立。

## **2.5 本题采用的设计假设**

为了使后续架构设计具有确定性，设定以下条件：

- 设备主要通过 MQTT 接入。
- 企业客户也可以通过 HTTPS 批量上传数据。
- 事件至少投递一次，即 At-least-once Delivery。
- 设备具备稳定的 eventId。
- 数据接收与业务处理解耦。
- 实时处理以无状态转换及简单阈值检测为主。
- 复杂时间窗口分析作为独立处理模块。
- 欧洲主区域采用多 AZ 托管服务。
- 第二欧洲区域承担灾难恢复。
- 不要求跨区域零数据丢失。
- 成本需要量化，但题目没有提供固定预算。

这些是本参考方案采用的教学假设，而不是所有 IoT 系统都必须遵循的约束。

# **第三阶段：知识点与能力达标标准**

## **3.1 必须掌握的知识体系**

| 知识点                       | 不合格的掌握          | 达标的掌握                             |
| ------------------------- | --------------- | --------------------------------- |
| Serverless                | 知道不需要管理服务器      | 能解释并发、配额、冷启动、执行时间和成本边界            |
| Event-Driven Architecture | 知道使用事件解耦        | 能定义事件契约、投递语义及故障边界                 |
| AWS IoT Core              | 知道可以接收 MQTT     | 能设计设备认证、Topic 权限、QoS 和确认机制        |
| Kinesis Data Streams      | 知道可以处理实时数据      | 能计算 Shard、吞吐量、分区及消费延迟             |
| Amazon SQS                | 知道可以实现异步处理      | 能解释 Visibility Timeout、重试、DLQ 和积压 |
| Amazon SNS                | 知道可以发布订阅        | 能设计消息扇出及订阅过滤                      |
| Amazon EventBridge        | 知道可以路由事件        | 能区分业务事件路由与海量数据流处理                 |
| AWS Lambda                | 知道自动扩展          | 能计算并发量、批处理效率及下游压力                 |
| DynamoDB                  | 知道是 NoSQL 数据库   | 能设计 Partition Key、条件写入和容量模型       |
| Amazon S3                 | 知道可以存储文件        | 能设计数据湖、分区、文件大小及生命周期               |
| Amazon Data Firehose      | 知道可以写入 S3       | 能解释缓冲、批量写入及失败处理                   |
| Apache Flink              | 知道支持流处理         | 能解释窗口、Watermark、Checkpoint 和状态恢复  |
| 幂等性                       | 知道可以去重          | 能设计跨重试、并发及故障恢复的业务幂等               |
| Backpressure              | 知道是消费速度不足       | 能计算积压增长和恢复时间                      |
| Observability             | 知道使用 CloudWatch | 能建立端到端 SLI、告警及故障定位体系              |
| Disaster Recovery         | 知道跨区域备份         | 能证明 RPO/RTO 是否满足业务要求              |

## **3.2 Serverless 的本质**

Serverless 并不意味着不存在服务器。

它意味着服务器基础设施、运行环境以及部分扩缩容责任由云服务提供商承担。

传统架构中：

```plaintext
Application
     |
Operating System
     |
Virtual Machine
     |
Physical Infrastructure
```

Serverless 架构中：

```plaintext
Business Logic
     |
Managed Execution Environment
     |
AWS Managed Infrastructure
```

开发团队仍然需要负责：

- 业务代码正确性。
- IAM 权限。
- 数据安全。
- 并发限制。
- 服务配额。
- 下游容量。
- 故障恢复。
- 成本管理。

### **Serverless 的重要误区**

**自动扩展不等于无限扩展。**

假设 Lambda 能够迅速增加到 10,000 个并发执行实例，但数据库每秒只能接受 5,000 次写入。

此时 Lambda 的自动扩展不仅不能解决问题，反而可能导致数据库过载。

因此：

> Serverless 的扩展能力必须服从整个端到端处理链路的容量约束。

## **3.3 Event-Driven Architecture 的核心机制**

传统同步调用：

```plaintext
Service A
    |
    | HTTP Request
    v
Service B
    |
    | HTTP Request
    v
Service C
```

Service C 发生故障，可能导致 Service B 和 Service A 同时失败。

事件驱动模式：

```plaintext
Producer
    |
    v
Durable Event Stream
    |
    +----> Consumer A
    |
    +----> Consumer B
    |
    +----> Consumer C
```

Producer 不需要等待所有 Consumer 完成业务处理。

但这种架构引入了新的问题：

- 事件可能重复。
- 消费者可能落后。
- 不同消费者处理进度不同。
- 事件可能乱序。
- 业务状态可能暂时不一致。
- 事件 Schema 需要兼容演进。

因此，事件驱动架构不是消除复杂性，而是将同步调用的耦合复杂性转化为分布式数据处理复杂性。

## **3.4 AWS 消息与事件服务的区别**

这是本题最重要的技术选型知识之一。

| 特性     | SQS          | SNS              | EventBridge        | Kinesis Data Streams |
| ------ | ------------ | ---------------- | ------------------ | -------------------- |
| 核心定位   | 工作队列         | 消息扇出             | 事件路由               | 持久化数据流               |
| 消费方式   | Worker 拉取    | 推送订阅者            | 规则匹配后投递            | 按流位置读取               |
| 独立消费进度 | 不同队列实现       | 不直接提供            | 不直接提供              | 支持                   |
| 历史重放   | 有限，不是日志模型    | 非主要用途            | 可配置 Archive/Replay | 保留期内支持               |
| 顺序保证   | FIFO 队列内按消息组 | FIFO Topic 有条件支持 | 不保证                | Shard 内流记录顺序         |
| 典型场景   | 后台任务         | 通知分发             | 业务事件集成             | 遥测、日志、实时数据           |

### **SQS：Work Queue**

```plaintext
Producer
    |
    v
SQS Queue
    |
    +----> Worker 1
    +----> Worker 2
    +----> Worker 3
```

多个 Worker 竞争处理队列中的任务。

适合：

- 邮件发送。
- 文件处理。
- 异步任务。
- 告警通知。
- 下游限流保护。

消息成功处理并删除后，不能将该队列当作长期可重放的事件日志。

### **SNS：Fan-out**

```plaintext
Publisher
    |
    v
SNS Topic
    |
    +----> SQS Queue A
    +----> SQS Queue B
    +----> SQS Queue C
```

每个订阅队列可以独立消费同一个消息的副本。

适合将通知或业务消息分发给多个下游系统。

### **EventBridge：Event Routing**

```plaintext
Business Events
       |
       v
EventBridge Event Bus
       |
       +-- Rule A --> Billing
       |
       +-- Rule B --> Notification
       |
       +-- Rule C --> Maintenance
```

EventBridge 根据事件内容和规则进行路由。

例如：

```json
{
  "source": "iot.monitoring",
  "detail-type": "DeviceOverheated",
  "detail": {
    "tenantId": "tenant-001",
    "deviceId": "device-001",
    "temperature": 95
  }
}
```

它非常适合业务级领域事件，但不意味着应该将每一条原始遥测数据都发送到 EventBridge。

对于每天十几亿条原始事件，需要重点评估数据流吞吐量、重放机制及按事件计费的成本。

### **Kinesis Data Streams：Durable Event Stream**

```plaintext
Producer
    |
    v
Kinesis Data Stream
    |
    +----> Consumer A (Position A)
    |
    +----> Consumer B (Position B)
    |
    +----> Consumer C (Position C)
```

每个消费者拥有独立的消费位置。

Consumer A 完成处理，不会删除 Consumer B 尚未处理的数据。

这使得 Kinesis 特别适合：

- 海量遥测数据。
- 实时日志处理。
- 多消费者数据处理。
- 流式计算。
- 保留期内的数据重放。

## **3.5 At-least-once 与 Exactly-once**

### **At-most-once**

事件最多处理一次，但可能丢失。

### **At-least-once**

事件至少处理一次，但可能重复。

### **Exactly-once**

需要明确所谓 Exactly-once 指的是哪一个层次：

- 消息投递。
- 流计算内部状态更新。
- 数据库写入。
- 外部业务副作用。

例如：

```plaintext
1. Lambda receives event.
2. Lambda writes to database.
3. Database commit succeeds.
4. Lambda crashes before reporting success.
5. Event is delivered again.
```

数据库已经写入成功，但消息系统不知道。

这不是通过简单关闭重试就能够解决的问题。

如果关闭重试，真正未完成的事件又可能丢失。

正确方向是：

**At-least-once Delivery + Idempotent Business Processing。**

对于外部支付、通知、计费等副作用，还需要相应的事务、Outbox 或下游幂等机制。

# **第四阶段：架构设计与技术选型**

## **4.1 整体参考架构**

本方案采用以下架构原则：

- 数据接入与业务处理解耦。
- 原始数据流与业务事件流分离。
- 实时处理与历史分析分离。
- 计算与存储分离。
- 不同消费者独立扩展。
- 故障隔离与数据可重放。
- 根据数据访问模式选择存储系统。

```plaintext
                       DATA PRODUCERS
                             |
              +--------------+--------------+
              |                             |
         IoT Devices                  Enterprise Clients
              |                             |
         MQTT / TLS                       HTTPS
              |                             |
        AWS IoT Core                  API Gateway
              |                             |
         IoT Rules                   Ingestion Lambda
              |                             |
              +--------------+--------------+
                             |
                             v
                  Kinesis Data Streams
                     Raw Telemetry
                             |
          +------------------+------------------+
          |                  |                  |
          v                  v                  v
    Data Firehose      Processing Lambda    Managed Flink
          |                  |                  |
          v                  |                  v
    S3 Raw Zone              |           Window Aggregation
                             |                  |
                             v                  v
                  Kinesis Data Streams     Analytics Storage
                  Validated Telemetry
                             |
          +------------------+------------------+
          |                  |                  |
          v                  v                  v
     State Lambda      Data Firehose       Rule Engine
          |                  |                  |
          v                  v                  v
      DynamoDB         S3 Curated Zone     EventBridge
          |                  |                  |
          |                  v                  v
          |             Glue Catalog           SQS
          |                  |                  |
          |                  v                  v
          |                Athena        Notification Lambda
          |                  |                  |
          +------------------+                  v
                   |                     Notification Provider
                   v
              Customer API
```

其中 Managed Flink 是复杂流式分析的独立分支。简单的单事件阈值检测不必依赖 Flink。

## **4.2 AWS 服务职责划分**

| AWS 服务                           | 架构职责               |
| -------------------------------- | ------------------ |
| AWS IoT Core                     | MQTT 连接、设备认证及消息接入  |
| API Gateway                      | 企业 HTTPS 数据接入及查询接口 |
| AWS Lambda                       | 无状态数据验证、转换和业务处理    |
| Kinesis Data Streams             | 原始数据及标准化数据的持久化事件流  |
| Amazon Data Firehose             | 批量缓冲并归档至 S3        |
| Amazon S3                        | 原始数据湖及标准化数据湖       |
| DynamoDB                         | 最新设备状态、幂等记录、业务元数据  |
| EventBridge                      | 领域事件路由             |
| SQS                              | 异步业务任务及下游故障隔离      |
| Managed Service for Apache Flink | 有状态流式计算            |
| AWS Glue Data Catalog            | 数据湖元数据管理           |
| Amazon Athena                    | 历史数据查询             |
| AWS Step Functions               | 低频复杂工作流及重放任务编排     |
| AWS IAM                          | 服务间访问控制            |
| AWS KMS                          | 加密密钥管理             |
| Amazon CloudWatch                | 指标、日志、监控及告警        |
| AWS CloudTrail                   | AWS API 操作审计       |

## **4.3 数据流与业务事件流分离**

这是整个架构的重要设计决策。

### **数据流（Data Stream）**

数据流主要包含高频、连续产生的原始遥测数据。

```plaintext
Temperature = 80
Temperature = 81
Temperature = 82
Temperature = 83
Temperature = 95
```

这些数据可能每秒产生数十万条。

适合通过 Kinesis Data Streams 传输。

### **业务事件流（Domain Event Stream）**

业务事件表示具有业务意义的状态变化。

```plaintext
DeviceOverheated
DeviceDisconnected
MaintenanceRequired
BatteryLevelCritical
```

不是每条遥测数据都会产生业务事件。

例如：

```plaintext
Temperature = 80
Temperature = 81
Temperature = 82
Temperature = 95
       |
       v
DeviceOverheated
```

业务事件可以通过 EventBridge 路由到通知、维护、计费等系统。

### **为什么要分离？**

假设只有 0.1% 的遥测数据产生业务事件。

平均原始数据流量：

\\[ 20,000\ events/s \\]

平均业务事件流量：

\\[ 20,000 \times 0.001 = 20\ events/s \\]

两者相差 1,000 倍。

如果所有遥测数据都经过业务事件路由系统，将产生大量没有必要的事件路由、规则匹配、调用及计费。

因此，Kinesis 与 EventBridge 并不是相互替代的服务，而是承担不同层次的职责。

## **4.4 数据接入层设计**

### **MQTT 接入**

```plaintext
Device
   |
   | MQTT over TLS
   v
AWS IoT Core
   |
   | IoT Rule
   v
Kinesis Data Streams
```

AWS IoT Core 负责：

- 设备连接管理。
- X.509 证书认证。
- MQTT Topic 权限。
- 消息接入。
- Rules Engine 路由。

建议的 Topic 结构：

```plaintext
tenants/{tenantId}/devices/{deviceId}/telemetry
```

例如：

```plaintext
tenants/tenant-001/devices/device-001/telemetry
```

设备只能向其被授权的 Topic 发布数据。

不能仅仅因为 Payload 中声明了 tenantId，就相信该设备属于这个租户。

必须通过设备身份、证书及服务端设备注册信息建立可信身份。

### **MQTT QoS 1 的意义**

QoS 1 提供至少一次消息交付语义，因此设备可能重复发送消息。

但 QoS 1 不能自动提供：

- 下游业务处理成功保证。
- Kinesis 持久化成功保证。
- Exactly-once 业务处理保证。

如果业务要求设备确认事件已经进入 Kinesis，需要增加应用层确认机制。

```plaintext
Device
   |
   | Telemetry Event
   v
IoT Core
   |
   v
Ingestion Processing
   |
   v
Kinesis Durable Write
   |
   v
Application Acknowledgement
   |
   v
Device ACK Topic
```

此时设备需要在本地保留尚未收到应用层确认的事件。

如果确认消息丢失，设备重新发送相同 eventId。

这一机制会增加接入成本与复杂度，但能够使数据接收成功的语义更加明确。

本题的 P99 接入延迟目标应当测量到应用层确认，而不是仅测量 MQTT PUBACK。

### **HTTPS 接入**

企业客户可以通过 HTTPS 批量上传事件。

```plaintext
Enterprise Client
       |
       v
API Gateway
       |
       v
Ingestion Lambda
       |
       v
Kinesis PutRecords
```

接口设计：

```http
POST /v1/telemetry/batch
Authorization: Bearer <access-token>
Content-Type: application/json
```

响应示例：

```json
{
  "accepted": [
    "evt-001",
    "evt-002"
  ],
  "retryable": [
    "evt-003"
  ],
  "rejected": [
    {
      "eventId": "evt-004",
      "reason": "INVALID_SCHEMA"
    }
  ]
}
```

批量写入 Kinesis 时，必须处理部分成功（Partial Success）。

不能因为 PutRecords API 返回 HTTP 200，就认为所有记录都写入成功。

客户端只需要重试可重试的失败记录，并保持原来的 eventId。

## **4.5 Kinesis Data Streams 容量设计**

### **4.5.1 Shard 的本质**

Shard 是 Kinesis Data Streams 中的吞吐量与数据分区单位。

```plaintext
Kinesis Data Stream
        |
        +---- Shard 1
        |
        +---- Shard 2
        |
        +---- Shard 3
        |
        +---- Shard N
```

对于经典 Provisioned Mode 容量模型，每个 Shard 的主要写入限制为：

- 约 1 MB/s 写入吞吐量。
- 每秒 1,000 条写入记录。

实际设计必须同时满足字节吞吐量与记录数量限制。

以下计算采用这一经典容量模型进行教学推导；实际部署时需要核实目标区域和所选容量模式的最新 AWS 配额。

### **4.5.2 平均负载计算**

平均每秒：

\\[ 20,000\ events/s \\]

每条事件：

\\[ 1\ KB \\]

平均写入吞吐量：

\\[ 20,000 \times 1\ KB = 20\ MB/s \\]

根据字节吞吐量：

\\[ N\_{bytes}=\left\lceil\frac{20}{1}\right\rceil=20 \\]

根据记录数量：

\\[ N\_{records}=\left\lceil\frac{20,000}{1,000}\right\rceil=20 \\]

因此理论最小 Shard 数量为：

\\[ N=\max(20,20)=20 \\]

但这是理论下限，并不是生产环境推荐容量。

### **4.5.3 峰值负载计算**

峰值：

\\[ 100,000\ events/s \\]

峰值写入吞吐量：

\\[ 100,000\times1\ KB=100\ MB/s \\]

理论最小容量：

\\[ N=\max(100,100)=100 \\]

如果希望峰值期间 Shard 利用率不超过 70%：

\\[ N=\left\lceil\frac{100}{0.7}\right\rceil=143 \\]

因此可以将 150 个 Shard 作为 Provisioned Mode 下的初始峰值容量规划参考。

这个数字仍然需要通过实际压测验证。

原因包括：

- 实际序列化大小可能超过 1 KB。
- Partition Key 分布可能不均匀。
- 事件可能包含额外元数据。
- 消费者读取能力可能成为新的瓶颈。
- 峰值可能超过预期。

### **4.5.4 不同事件大小对容量的影响**

| 峰值事件速率    | 单条事件大小 | 写入吞吐量      | 理论最小 Shard |
| --------- | ------ | ---------- | ---------- |
| 100,000/s | 0.5 KB | 50 MB/s    | 100        |
| 100,000/s | 1 KB   | 100 MB/s   | 100        |
| 100,000/s | 2 KB   | 200 MB/s   | 200        |
| 100,000/s | 5 KB   | 500 MB/s   | 500        |
| 100,000/s | 10 KB  | 1,000 MB/s | 1,000      |

当事件比较小时，记录数量可能成为瓶颈。

当事件比较大时，字节吞吐量可能成为瓶颈。

这就是为什么不能只根据 TPS 计算 Kinesis 容量。

### **4.5.5 Partition Key 设计**

本题采用：

```plaintext
PartitionKey = tenantId + "#" + deviceId
```

例如：

```plaintext
tenant-001#device-001
```

Kinesis 根据 Partition Key 的哈希结果将事件映射到对应 Shard。

```plaintext
Device A ---> Hash ---> Shard 1
Device B ---> Hash ---> Shard 2
Device C ---> Hash ---> Shard 3
Device A ---> Hash ---> Shard 1
```

相同 Partition Key 的事件通常进入同一当前哈希范围对应的 Shard。

这种设计具有两个优点：

- 大量设备可以分布到不同 Shard。
- 同一设备的数据可以利用流内顺序进行处理。

但是，Kinesis 中的记录顺序不等于设备真实业务事件的发生顺序。

设备重试、离线补传、批量写入部分失败，都可能导致旧事件晚于新事件进入数据流。

因此仍然需要 sequenceNumber 或业务版本号。

### **4.5.6 Hot Partition 问题**

错误的 Partition Key 设计：

```plaintext
PartitionKey = tenantId
```

假设：

```plaintext
Tenant A: 50,000 events/s
Tenant B: 10,000 events/s
Tenant C:  5,000 events/s
```

Tenant A 的所有数据可能集中进入同一个 Shard。

即使整个 Stream 拥有 150 个 Shard，也无法解决单个 Partition Key 的吞吐量瓶颈。

这就是 Hot Partition。

使用 tenantId 与 deviceId 的组合可以显著改善分布。

但如果单个设备本身产生极高流量，则仍然可能需要进一步拆分 Partition Key。

例如：

```plaintext
tenantId#deviceId#bucket
```

代价是同一设备的所有事件不再天然集中在一个 Shard 中，需要下游重新排序或采用业务版本控制。

这是吞吐量与顺序性之间的典型架构权衡。

### **4.5.7 多消费者读取容量**

假设原始数据流峰值为 100 MB/s，并且存在三个完整读取数据流的消费者：

```plaintext
Raw Archive Consumer
Validation Consumer
Real-time Analytics Consumer
```

总读取需求约为：

\\[ 100\times3=300\ MB/s \\]

经典共享读取模式下，每个 Shard 约提供 2 MB/s 的共享读取吞吐量。

150 个 Shard 的理论总共享读取能力：

\\[ 150\times2=300\ MB/s \\]

此时没有足够的容量余量。

解决方案包括：

- 增加 Shard 数量。
- 对支持的消费者采用 Enhanced Fan-out。
- 减少不必要的完整流扫描。
- 将部分消费者移动至标准化数据流。
- 使用独立的数据归档与分析路径。

Enhanced Fan-out 为注册消费者提供独立的读取吞吐量，但会引入额外成本，并且需要确认具体消费者集成方式是否支持。

### **4.5.8 Provisioned 与 On-demand**

| 维度    | Provisioned | On-demand   |
| ----- | ----------- | ----------- |
| 容量管理  | 显式管理 Shard  | AWS 管理扩缩容   |
| 可预测流量 | 适合          | 同样支持        |
| 突发流量  | 需要提前准备      | 更灵活，但仍有扩展边界 |
| 成本优化  | 可以精细规划      | 需要结合实际数据量评估 |
| 运维复杂度 | 较高          | 较低          |

本题流量平均为 20,000 events/s，峰值达到 100,000 events/s。

这是五倍的突发增长。

不能假设 On-demand Mode 一定能够在任意时间内立即承受任意倍数的增长。

需要验证：

- 当前容量模式的扩展规则。
- 历史峰值影响。
- 区域服务配额。
- 突发流量增长速度。
- Producer 重试与缓冲机制。

参考方案初期可以使用 On-demand 简化容量管理，经过真实流量观测后，再决定是否切换至 Provisioned。

## **4.6 Lambda 消费能力设计**

### **4.6.1 为什么需要 Batch Processing？**

如果每条事件触发一次 Lambda：

```plaintext
1 Event -> 1 Lambda Invocation
```

平均每天需要：

\\[ 1,728,000,000 \\]

次 Lambda 调用。

这会产生大量调用开销。

采用批处理：

```plaintext
100 Events -> 1 Lambda Invocation
```

在批次能够填满的理想情况下，每天调用次数下降至：

\\[ \frac{1,728,000,000}{100} =17,280,000 \\]

批处理不仅减少调用次数，也可以减少：

- 网络连接建立次数。
- SDK 调用次数。
- 序列化开销。
- 数据库批量操作开销。

### **4.6.2 Lambda 并发量推导**

假设：

| 参数            | 数值               |
| ------------- | ---------------- |
| 峰值事件速率        | 100,000 events/s |
| 每批事件数量        | 100              |
| 每批平均执行时间      | 200 ms           |
| Lambda Memory | 512 MB           |

每秒批次数量：

\\[ \frac{100,000}{100}=1,000 \\]

理论并发量：

\\[ Concurrency=InvocationRate\times Duration \\]

\\[ Concurrency=1,000\times0.2=200 \\]

因此理论上需要约 200 个并发执行实例。

但对于 Kinesis Event Source Mapping，并发能力还受到 Shard 数量与 Parallelization Factor 的影响。

### **4.6.3 Parallelization Factor**

假设存在 150 个 Shard。

Parallelization Factor 为 1 时，正常情况下每个 Shard 同时处理一个批次。

理论处理能力：

\\[ 150\times\frac{100}{0.2} =75,000\ events/s \\]

低于峰值要求。

如果 Parallelization Factor 设置为 2：

\\[ 150\times2\times\frac{100}{0.2} =150,000\ events/s \\]

理论上能够满足峰值需求。

```plaintext
Shard 1
   |
   +---- Batch Processing 1
   |
   +---- Batch Processing 2
```

但这只是理想上限。

实际吞吐量还取决于：

- Batch Size 是否能够填满。
- Lambda 执行时间分布。
- 事件在不同 Shard 的分布。
- 下游服务延迟。
- Lambda 并发配额。
- Event Source Mapping 的调度行为。
- 失败批次及重试。

AWS Lambda 对 Kinesis 支持 Parallelization Factor，同时提供同一 Partition Key 记录的顺序处理保证。但这不意味着外部异步副作用也自动拥有相同的顺序保证。

### **4.6.4 Batch Size 的权衡**

| Batch Size | 优点        | 缺点         |
| ---------- | --------- | ---------- |
| 1          | 单条处理简单    | 调用次数巨大     |
| 10         | 延迟较低      | 批处理收益有限    |
| 100        | 吞吐量与延迟较平衡 | 需要部分失败处理   |
| 1,000      | 调用效率较高    | 单次失败影响范围较大 |

Batch Size 并不是越大越好。

如果业务要求 99% 的事件在 5 秒内完成处理，批处理等待时间本身就需要计入延迟预算。

### **4.6.5 Lambda Reserved Concurrency**

Reserved Concurrency 可以为某个函数保留并限制并发容量。

例如：

```plaintext
Validation Lambda:    300
State Update Lambda:  300
Notification Lambda:   50
Replay Lambda:         50
```

以上只是初始容量配置示例。

这样做的目的是防止历史重放任务耗尽整个 AWS Account 的 Lambda 并发额度，从而影响实时处理。

但限制并发并不会消除负载。

如果消费者处理能力不足，事件会在 Kinesis 中积压，必须结合 IteratorAge 及数据保留期监控。

## **4.7 Backpressure 与积压恢复设计**

### **4.7.1 什么是 Backpressure？**

当 Producer 产生数据的速度大于 Consumer 处理数据的速度时，未处理事件会不断积累。

\\[ BacklogGrowth=ProducerRate-ConsumerRate \\]

假设：

```plaintext
Producer: 100,000 events/s
Consumer:  80,000 events/s
```

每秒积压：

\\[ 100,000-80,000=20,000 \\]

峰值持续 30 分钟：

\\[ 20,000\times1,800=36,000,000 \\]

即产生 3,600 万条积压事件，约 36 GB 原始数据。

### **4.7.2 积压恢复时间**

峰值结束后：

```plaintext
Producer: 20,000 events/s
Consumer: 80,000 events/s
```

可用于消除积压的净处理能力：

\\[ 80,000-20,000=60,000\ events/s \\]

恢复时间：

\\[ \frac{36,000,000}{60,000}=600s \\]

即 10 分钟。

### **4.7.3 为什么数据不丢失仍然可能意味着系统失败？**

虽然 Kinesis 可以保存这些积压事件，但本题要求：

```plaintext
99% of events processed within 5 seconds
```

如果事件等待数分钟才被处理，系统已经违反实时处理 SLA。

因此：

**Durability、Availability 和 Processing Latency 是不同的架构指标。**

数据没有丢失，并不代表实时数据处理平台满足业务要求。

### **4.7.4 Backpressure 控制策略**

不同层次应采用不同的控制方式。

| 层次          | 控制方式                          |
| ----------- | ----------------------------- |
| Producer    | 指数退避、Jitter、本地缓冲              |
| API Gateway | Throttling、租户级限流              |
| Kinesis     | 容量扩展、Partition Key 优化         |
| Lambda      | 并发限制、Batch Processing         |
| DynamoDB    | 容量规划、条件写入、退避重试                |
| SQS         | 消费速率控制、队列积压                   |
| 外部通知系统      | Rate Limiting、Circuit Breaker |

Kinesis 主要吸收流量与消费能力之间的短期差异。

它不会自动解决长期的容量不足。

## **4.8 DynamoDB 数据模型设计**

### **4.8.1 为什么不将全部遥测数据写入 DynamoDB？**

DynamoDB 可以承担高吞吐量写入，但技术上能够做到，不代表经济上合理。

本题每天产生约 17.28 亿条事件。

如果每条事件都写入 DynamoDB，并保留 365 天，将产生巨大的写入和存储成本。

历史数据主要用于分析，而不是逐条低延迟 Key-Value 查询。

因此采用不同的存储职责：

| 数据      | 存储          |
| ------- | ----------- |
| 最新设备状态  | DynamoDB    |
| 设备注册信息  | DynamoDB    |
| 告警状态    | DynamoDB    |
| 原始遥测数据  | S3          |
| 标准化遥测数据 | S3          |
| 历史分析结果  | S3 或专用分析数据库 |
| 业务幂等记录  | DynamoDB    |

这是一种 Polyglot Persistence 设计。

### **4.8.2 最新设备状态表**

表名：

```plaintext
DeviceState
```

数据模型：

| 属性             | 示例                      |
| -------------- | ----------------------- |
| PK             | TENANT#001#DEVICE#98231 |
| SK             | STATE                   |
| sequenceNumber | 102938                  |
| generation     | 5                       |
| temperature    | 82.5                    |
| pressure       | 101.3                   |
| battery        | 76                      |
| lastEventTime  | 2026-12-28T10:30:00Z    |
| updatedAt      | 2026-12-28T10:30:01Z    |

访问模式：

```plaintext
Get latest state by tenantId and deviceId
```

DynamoDB 可以直接根据主键读取，而不需要扫描历史遥测数据。

### **4.8.3 防止旧事件覆盖新状态**

假设当前数据库状态：

```plaintext
sequenceNumber = 102
temperature = 90
```

此时收到迟到事件：

```plaintext
sequenceNumber = 101
temperature = 80
```

如果直接执行 UpdateItem，旧数据可能覆盖新状态。

正确做法是使用 DynamoDB Conditional Write。

```plaintext
ConditionExpression:

attribute_not_exists(sequenceNumber)
OR sequenceNumber < :incomingSequence
```

如果 incomingSequence 为 101，而当前值为 102，条件写入失败。

如果需要支持设备重启后的 generation：

```plaintext
attribute_not_exists(generation)
OR generation < :incomingGeneration
OR (
    generation = :incomingGeneration
    AND sequenceNumber < :incomingSequence
)
```

这里的 generation 必须具有可信的单调递增语义，不能直接使用随机 Session ID 进行大小比较。

### **4.8.4 并发正确性分析**

假设两个 Lambda 同时处理事件：

```plaintext
Lambda A: sequenceNumber = 101
Lambda B: sequenceNumber = 102
```

可能出现两种执行顺序。

情况一：

```plaintext
Lambda A writes 101 successfully
Lambda B writes 102 successfully

Final state = 102
```

情况二：

```plaintext
Lambda B writes 102 successfully
Lambda A conditional write fails

Final state = 102
```

无论执行顺序如何，最终状态都不会回退。

这是数据库原子条件写入提供的正确性保证，而不是依赖 Lambda 的调度顺序。

### **4.8.5 DynamoDB 写入容量计算**

假设：

- 每条状态记录不超过 1 KB。
- 每条事件都尝试执行一次非事务状态更新。
- 暂不考虑 GSI、事务及额外幂等记录。

平均写入需求约为：

\\[ 20,000\ WCU \\]

峰值写入需求约为：

\\[ 100,000\ WCU \\]

如果状态记录大小增加到 2 KB：

\\[ 100,000\times2=200,000\ WCU \\]

事务写入、索引写入及条件检查失败等情况需要单独评估容量与费用。

DynamoDB 自动扩展或 On-demand 也不意味着可以忽略账户、表级配额、突发增长规则和 Hot Key。

### **4.8.6 是否需要每条事件都更新最新状态？**

假设某台设备一秒钟发送 100 条遥测数据，但 Dashboard 每五秒刷新一次。

此时每条事件都更新 DynamoDB 可能没有必要。

可以采用：

```plaintext
All Events ---> S3 Historical Storage

Events ---> Stream Aggregation
                    |
                    v
           Latest State per Device
                    |
                    v
                DynamoDB
```

例如每秒聚合同一设备的最新状态，只执行一次状态写入。

但这种优化会引入额外延迟及有状态处理复杂度。

是否采用，取决于实时查询 SLA 和成本要求。

## **4.9 S3 Data Lake 设计**

### **4.9.1 数据湖分层**

```plaintext
S3 Data Lake
     |
     +---- Raw Zone
     |
     +---- Curated Zone
     |
     +---- Analytics Zone
     |
     +---- Quarantine Zone
```

| 数据区域            | 职责            |
| --------------- | ------------- |
| Raw Zone        | 保存原始接入事件      |
| Curated Zone    | 保存验证及标准化后的数据  |
| Analytics Zone  | 保存聚合和分析结果     |
| Quarantine Zone | 保存无法正常处理的异常数据 |

### **Raw Zone**

原始数据是数据重放、故障调查及重新计算的重要基础。

```plaintext
s3://iot-raw-eu/
    ingestion_year=2026/
        ingestion_month=12/
            ingestion_day=28/
                ingestion_hour=10/
                    part-00001.json.gz
```

Raw Zone 优先按照接入时间组织数据。

因为设备可能在离线数天后重新上传旧事件，如果仅按照 eventTime 归档，将增加迟到数据处理复杂度。

### **Curated Zone**

标准化数据适合采用 Parquet 等列式格式。

```plaintext
s3://iot-curated-eu/
    event_date=2026-12-28/
        event_hour=10/
            tenant_bucket=07/
                part-00001.parquet
```

Curated Zone 可以根据业务事件时间组织数据，以支持分析查询。

tenant_bucket 可以通过 tenantId 哈希计算得到，用于避免大量小租户产生过多细粒度分区。

具体分区策略需要根据实际查询模式调整。

### **4.9.2 为什么采用 Parquet？**

JSON 是面向记录的格式。

```plaintext
Row 1: deviceId, temperature, pressure, battery
Row 2: deviceId, temperature, pressure, battery
Row 3: deviceId, temperature, pressure, battery
```

Parquet 是列式存储格式。

```plaintext
Column deviceId:     A, B, C
Column temperature: 80, 81, 82
Column pressure:    10, 11, 12
Column battery:     90, 91, 92
```

如果分析查询只需要 temperature 列，列式格式可以减少不必要的数据读取。

主要优势包括：

- 更高的压缩效率。
- Column Pruning。
- Predicate Pushdown。
- 更低的分析扫描成本。
- 更适合大规模聚合查询。

### **4.9.3 Small Files Problem**

如果每条 1 KB 事件都创建一个 S3 Object：

```plaintext
1 Event = 1 S3 Object
```

每天将产生约 17.28 亿个对象。

即使 S3 可以存储大量对象，这种设计仍会导致：

- PUT 请求费用巨大。
- 查询引擎需要处理大量文件。
- 元数据开销增加。
- 查询启动时间变长。
- 数据压缩效率下降。

因此采用 Data Firehose 进行缓冲和批量写入。

假设目标文件平均为 128 MB，忽略压缩及分区边界：

\\[ \frac{1,728,000\ MB}{128\ MB} =13,500 \\]

每天约 13,500 个文件，而不是十几亿个文件。

128 MB 是教学中的目标文件大小，并非 Firehose 所有配置都能保证生成固定大小文件。

实际文件大小取决于：

- Buffer Size。
- Buffer Interval。
- 数据到达速度。
- 动态分区数量。
- 压缩率。
- 目标存储配置。

必要时可以使用 Glue、Spark 或数据湖表格式的 Compaction 机制合并小文件。

### **4.9.4 数据保留策略**

参考生命周期：

| 数据年龄     | 存储策略         |
| -------- | ------------ |
| 0–30 天   | S3 Standard  |
| 31–90 天  | 根据访问模式选择低频存储 |
| 91–365 天 | 根据恢复要求选择归档存储 |
| 超过 365 天 | 按合规策略删除      |

不能仅仅因为 Glacier 存储便宜，就将全部历史数据立即归档。

必须考虑：

- 最短存储计费周期。
- 数据取回费用。
- 恢复等待时间。
- Athena 查询兼容性。
- 数据重放时限。
- GDPR 删除要求。

如果业务要求任意历史数据能够在 30 分钟内启动重放，就不能选择无法满足该恢复时间的归档策略。

## **4.10 实时流式计算设计**

### **4.10.1 Lambda 适合无状态处理**

例如：

```plaintext
temperature > 90
```

只需要当前事件即可判断。

Lambda 非常适合这种 Stateless Processing。

### **4.10.2 Flink 适合有状态处理**

假设业务规则变为：

> 某台设备最近五分钟的平均温度超过 85 度，并且最近一分钟至少出现三次异常，则生成告警。

此时仅凭当前事件无法完成计算。

系统需要维护：

- 历史事件。
- 时间窗口。
- 中间聚合状态。
- 迟到事件。
- 状态恢复信息。

```plaintext
Kinesis Data Stream
        |
        v
Apache Flink
        |
        +---- Key By Device
        |
        +---- Window
        |
        +---- Stateful Aggregation
        |
        +---- Rule Evaluation
        |
        v
Business Events
```

### **4.10.3 Event Time 与 Processing Time**

假设设备在 10:00 产生数据，但因为网络断开，10:05 才上传。

```plaintext
Event Time      = 10:00
Processing Time = 10:05
```

如果计算设备在 10:00 至 10:01 期间的平均温度，应根据 Event Time，而不是 Processing Time。

### **4.10.4 Window 类型**

| Window          | 特点        | 业务场景      |
| --------------- | --------- | --------- |
| Tumbling Window | 固定长度、不重叠  | 每分钟平均温度   |
| Sliding Window  | 固定长度、可以重叠 | 最近五分钟平均温度 |
| Session Window  | 根据活动间隔划分  | 设备运行会话    |

Tumbling Window：

```plaintext
10:00       10:05       10:10       10:15
  |-----------|-----------|-----------|
     Window 1    Window 2    Window 3
```

Sliding Window：

```plaintext
10:00 ----------- 10:05
      10:01 ----------- 10:06
            10:02 ----------- 10:07
```

Sliding Window 能够更频繁地更新统计结果，但通常需要维护更多状态及计算。

### **4.10.5 Watermark**

Watermark 用于描述流计算系统对 Event Time 处理进度的判断。

例如允许事件乱序两分钟。

```plaintext
Maximum observed Event Time = 10:10
Watermark                   = 10:08
```

系统可以据此决定哪些时间窗口可以触发计算结果。

但 Watermark 不是未来绝对不会出现更早事件的保证。

仍然可能出现迟到事件。

迟到事件的处理策略包括：

- 更新之前的聚合结果。
- 输出到 Side Output。
- 进入离线重新计算流程。
- 按业务规则忽略，但保留原始数据。

还需要处理长时间没有事件的分区，否则空闲分区可能阻碍整体 Watermark 前进。

### **4.10.6 Checkpoint**

Flink 可以定期保存：

- 算子状态。
- 聚合状态。
- 数据源读取位置。
- 其他恢复所需信息。

发生故障后：

```plaintext
Last Successful Checkpoint
             |
             v
Restore Operator State
             |
             v
Restore Source Position
             |
             v
Resume Processing
```

Checkpoint 可以帮助实现一致的流计算状态恢复。

但是：

**Flink 内部的 Exactly-once State Consistency 不自动等于外部系统的 Exactly-once Side Effects。**

如果 Flink 向不支持事务或幂等的外部通知接口发送消息，恢复后仍然可能重复通知。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 Kinesis Data Streams vs Amazon MSK**

Amazon MSK 是 AWS 提供的托管 Apache Kafka 服务。

| 维度       | Kinesis    | Amazon MSK           |
| -------- | ---------- | -------------------- |
| 技术生态     | AWS 原生     | Apache Kafka         |
| 分区单位     | Shard      | Partition            |
| 消费模型     | AWS 流消费机制  | Kafka Consumer Group |
| 数据重放     | 保留期内支持     | Offset 与 Retention   |
| AWS 服务集成 | 较直接        | 需要 Kafka 集成          |
| 跨云可移植性   | 较低         | 较高                   |
| 运维责任     | 相对较少       | 仍需管理 Kafka 相关配置      |
| 适用场景     | AWS 原生数据处理 | Kafka 生态及复杂流平台       |

本题选择 Kinesis，主要因为：

- 整体平台以 AWS 为核心。
- 与 Lambda、IoT Core、Data Firehose 集成直接。
- 希望降低消息基础设施管理复杂度。
- 不存在必须兼容 Kafka 协议的业务要求。

如果企业已经拥有成熟的 Kafka 平台、Kafka Connect、Schema Registry 及大量 Kafka 消费者，则 MSK 可能更合理。

不能因为 Kinesis 是 Serverless 风格的 AWS 服务，就认定它在所有场景下优于 Kafka。

## **5.2 Lambda vs ECS Fargate vs Managed Flink**

| 维度     | Lambda  | ECS Fargate | Managed Flink |
| ------ | ------- | ----------- | ------------- |
| 无状态短任务 | 非常适合    | 适合          | 可以但未必经济       |
| 长时间运行  | 受执行时限约束 | 适合          | 适合            |
| 有状态流计算 | 需要外部状态  | 自行实现        | 原生支持          |
| 突发负载   | 自动扩展能力强 | 依赖扩缩容       | 依赖容量及扩展机制     |
| 持续高负载  | 需要评估成本  | 可能更经济       | 适合流式分析        |
| 时间窗口   | 需要额外设计  | 自行实现        | 原生支持          |
| 运维复杂度  | 较低      | 中等          | 中等            |

Lambda 的单次执行最长时间为 15 分钟。

因此不适合直接执行可能持续数小时的历史数据重处理任务。

对于持续高吞吐量、CPU 密集型或长时间运行的消费者，ECS Fargate 可能具有更稳定的性能或更好的成本结构。

对于需要 Window、Watermark、Checkpoint 的复杂实时计算，Managed Flink 通常更自然。

**Serverless 是设计方向，不是必须使用 Lambda 的教条。**

## **5.3 为什么不使用 Step Functions 处理每条遥测数据？**

假设每条遥测数据需要执行：

```plaintext
Validate
   |
Transform
   |
Update State
   |
Archive
   |
Evaluate Rules
```

从功能角度，Step Functions 可以编排这些步骤。

但每天 17.28 亿条事件，如果每条事件都启动一个工作流，将产生巨大的工作流执行量、状态转换量及成本压力。

本题中 Step Functions 更适合：

- 历史数据重放任务。
- 数据修复工作流。
- 批处理任务编排。
- 数据质量检查。
- 灾难恢复操作。
- 人工审批流程。

而高频遥测处理应主要通过批量消费和事件流实现。

## **5.4 为什么不使用 API Gateway 直接承载所有设备连接？**

API Gateway 适合 HTTP API 等应用接口。

但 IoT 设备通常具有以下特征：

- 长时间连接。
- 网络不稳定。
- 低功耗。
- 双向通信。
- 设备证书管理。
- MQTT Topic 订阅。
- QoS 要求。

AWS IoT Core 更符合这些需求。

如果设备不支持 MQTT，或者客户主要通过 HTTP 批量上传数据，则 API Gateway 可以成为主要接入方案。

## **5.5 为什么不直接使用 Athena 提供实时 Dashboard？**

Athena 适合针对 S3 数据执行分析查询。

但它不是低延迟 Key-Value 数据库。

如果用户每隔几秒刷新一次 Dashboard，并查询大量设备最新状态，反复执行 Athena 查询可能导致：

- 查询延迟不稳定。
- 数据扫描费用增加。
- 查询并发压力。
- 最新数据尚未完成归档。

因此：

```plaintext
Latest State Queries ---> DynamoDB

Historical Analytics ---> Athena

Complex Interactive Analytics ---> Dedicated Analytics Engine
```

不同访问模式应该由不同的数据存储系统承担。

## **5.6 架构决策记录（ADR）**

| ADR     | 决策                        | 接受的代价          |
| ------- | ------------------------- | -------------- |
| ADR-001 | 使用 Kinesis 作为遥测数据流        | AWS 服务绑定       |
| ADR-002 | 使用 At-least-once Delivery | 必须实现业务幂等       |
| ADR-003 | 原始数据保存在 S3                | 不适合低延迟逐条查询     |
| ADR-004 | DynamoDB 保存最新状态           | 需要围绕访问模式建模     |
| ADR-005 | EventBridge 仅路由领域事件       | 需要区分数据与业务事件    |
| ADR-006 | Lambda 负责无状态处理            | 需要管理批次、并发和执行限制 |
| ADR-007 | Flink 负责复杂状态计算            | 增加流计算运维复杂度     |
| ADR-008 | 跨区域异步复制                   | 接受有限的区域灾难数据损失  |
| ADR-009 | 重放与实时处理隔离                 | 增加独立计算及数据流资源   |
| ADR-010 | 原始数据与标准化数据分层              | 增加存储与治理成本      |

# **第六阶段：详细技术实现方案**

## **6.1 Event Envelope 设计**

统一事件契约：

```json
{
  "eventId": "evt-001",
  "eventType": "DeviceTelemetry",
  "schemaVersion": 1,
  "tenantId": "tenant-001",
  "deviceId": "device-001",
  "generation": 5,
  "sequenceNumber": 102938,
  "eventTime": "2026-12-28T10:30:00Z",
  "ingestionTime": "2026-12-28T10:30:01Z",
  "correlationId": "corr-001",
  "payload": {
    "temperature": 82.5,
    "pressure": 101.3
  }
}
```

### **各字段的职责**

| 字段             | 职责        |
| -------------- | --------- |
| eventId        | 标识同一个业务事件 |
| eventType      | 标识事件类型    |
| schemaVersion  | 支持事件契约演进  |
| tenantId       | 租户身份及数据隔离 |
| deviceId       | 设备身份      |
| generation     | 设备序列号生命周期 |
| sequenceNumber | 设备事件顺序    |
| eventTime      | 业务事件发生时间  |
| ingestionTime  | 平台接收时间    |
| correlationId  | 跨服务关联追踪   |
| payload        | 具体业务数据    |

eventId 必须在重试时保持稳定。

错误设计：

```plaintext
First attempt  -> eventId = UUID-001
Second attempt -> eventId = UUID-002
```

正确设计：

```plaintext
First attempt  -> eventId = UUID-001
Second attempt -> eventId = UUID-001
Third attempt  -> eventId = UUID-001
```

否则下游系统无法判断多个请求是否代表同一个业务事件。

## **6.2 Schema Evolution**

初始事件：

```json
{
  "schemaVersion": 1,
  "temperature": 82.5
}
```

新增字段：

```json
{
  "schemaVersion": 2,
  "temperature": 82.5,
  "humidity": 60
}
```

如果 humidity 是可选字段，旧消费者能够忽略它，则通常属于兼容性较好的变更。

但下面这种变更可能破坏消费者：

```json
{
  "temperature": "82.5 Celsius"
}
```

temperature 从 Number 变成 String。

同样危险的变更还包括：

- 删除必需字段。
- 修改字段单位。
- 修改字段业务语义。
- 修改枚举值但未处理未知类型。
- 将原本可选字段改成必需字段。

Schema Evolution 不仅是 JSON 格式兼容问题，也是业务语义兼容问题。

例如温度从摄氏度改成华氏度，即使字段类型仍然是 Number，也可能造成错误告警。

生产系统可以采用 AWS Glue Schema Registry 等机制进行 Schema 管理，但仍然需要业务契约测试。

## **6.3 数据验证与转换流程**

```plaintext
Raw Event
    |
    v
Validate Envelope
    |
    v
Validate Trusted Identity
    |
    v
Validate Schema
    |
    v
Validate Business Constraints
    |
    v
Normalize Units
    |
    v
Publish Validated Event
```

验证包括：

- 必需字段是否存在。
- Schema Version 是否支持。
- tenantId 与认证身份是否匹配。
- deviceId 是否注册。
- 时间格式是否正确。
- 数值是否处于合理范围。
- 事件大小是否符合限制。

例如：

```plaintext
temperature = 82.5 Celsius
```

转换后统一为标准单位。

对于无法处理的数据：

```plaintext
Invalid Event
     |
     v
Quarantine Storage
     |
     +---- Original Payload
     +---- Failure Reason
     +---- Processing Timestamp
     +---- Source Metadata
```

永久性数据错误不应该被无限重试。

否则一条 Poison Message 可能阻碍整个 Shard 的消费进度。

## **6.4 Kinesis 与 Lambda 的失败处理**

假设 Lambda 收到一个包含 100 条记录的批次。

```plaintext
Record 1   -> Success
Record 2   -> Success
Record 3   -> Failure
Record 4   -> Success
...
Record 100 -> Success
```

如果整个批次被标记为失败，已经成功的记录可能再次处理。

因此所有可能产生业务副作用的处理逻辑必须支持幂等。

可以结合以下 Event Source Mapping 配置：

| 配置                             | 作用                  |
| ------------------------------ | ------------------- |
| BatchSize                      | 控制每批记录数量            |
| MaximumBatchingWindowInSeconds | 控制批处理等待时间           |
| ParallelizationFactor          | 控制每个 Shard 的并行批处理能力 |
| BisectBatchOnFunctionError     | 失败时拆分批次             |
| ReportBatchItemFailures        | 报告部分记录失败            |
| MaximumRetryAttempts           | 限制重试次数              |
| MaximumRecordAgeInSeconds      | 限制记录重试年龄            |
| OnFailure Destination          | 保存或通知最终失败批次         |

### **部分失败的特殊性**

Kinesis 的部分失败处理与 SQS 不完全相同。

对于 Kinesis，Lambda 会根据失败记录的 Sequence Number 推进或恢复 Checkpoint。

失败记录之后的部分成功记录也可能被重新处理。

因此：

**Partial Batch Response 可以减少不必要的重试，但不能替代幂等设计。**

### **Failure Destination 的选择**

对于流事件源，需要区分失败元数据和完整原始 Payload。

部分失败目的地只包含失败批次的相关元数据，不能保证在原始 Stream 保留期结束后仍然能够恢复完整事件。

对于需要长期恢复的失败记录，可以使用支持完整失败调用记录的 S3 目的地，或者在应用层显式归档原始失败事件。

实际部署时应核实所选事件源和失败目的地的支持范围。

## **6.5 幂等性设计**

### **6.5.1 典型错误方案**

```plaintext
1. Check if eventId exists.
2. If not exists, process event.
3. Save eventId as processed.
```

问题在于 Check 和 Process 之间没有原子性。

两个 Lambda 可能同时执行：

```plaintext
Lambda A: Check eventId -> Not found
Lambda B: Check eventId -> Not found

Lambda A: Process event
Lambda B: Process event
```

最终产生重复业务副作用。

### **6.5.2 使用 DynamoDB Conditional Put**

幂等表：

```plaintext
Table: ProcessedEvents
```

主键：

```plaintext
PK = consumerName#tenantId#eventId
```

例如：

```plaintext
notification#tenant-001#evt-001
```

条件：

```plaintext
ConditionExpression:
attribute_not_exists(PK)
```

只有第一个写入者能够成功创建记录。

为什么必须包含 consumerName？

因为同一个事件需要被多个不同的消费者处理。

```plaintext
state-updater#tenant-001#evt-001
alert-engine#tenant-001#evt-001
billing#tenant-001#evt-001
```

不能因为 State Consumer 已经处理，就阻止 Billing Consumer 处理。

### **6.5.3 为什么 Conditional Put 仍然不够？**

假设：

```plaintext
1. Create idempotency record.
2. Lambda crashes.
3. Business operation has not executed.
4. Event is retried.
5. Existing idempotency record is detected.
6. Event is skipped.
```

此时虽然避免了重复，却丢失了业务操作。

因此幂等记录不能简单地表示“存在即完成”。

需要区分状态：

```plaintext
IN_PROGRESS
COMPLETED
FAILED
```

例如：

| 属性         | 示例                              |
| ---------- | ------------------------------- |
| PK         | notification#tenant-001#evt-001 |
| status     | IN_PROGRESS                     |
| owner      | invocation-001                  |
| leaseUntil | 2026-12-28T10:31:00Z            |
| expiresAt  | TTL Timestamp                   |

基本流程：

```plaintext
Receive Event
      |
      v
Acquire Idempotency Record
      |
      +---- COMPLETED ---> Skip
      |
      +---- Active Lease ---> Retry Later
      |
      +---- Expired Lease ---> Attempt Takeover
      |
      v
Execute Business Operation
      |
      v
Mark COMPLETED
```

Lease Takeover 必须通过原子条件更新实现。

旧 Worker 恢复运行后，还可能与新 Worker 并发，因此需要结合 Owner Token、Fencing Token 或下游幂等保证。

### **6.5.4 原子事务与幂等**

如果业务状态和幂等记录都位于 DynamoDB，可以使用 TransactWriteItems 将以下操作放在同一事务中：

```plaintext
Transaction
    |
    +---- Put Idempotency Record
    |
    +---- Update Business State
```

结果只有两种：

```plaintext
Both committed
```

或者：

```plaintext
Neither committed
```

这样可以消除“业务写入成功但幂等记录未更新”的部分故障窗口。

但事务操作会增加容量消耗，并受到事务大小和操作数量限制。

### **6.5.5 外部副作用的幂等性**

假设 Lambda 需要发送短信：

```plaintext
1. Send SMS successfully.
2. Lambda crashes.
3. Mark COMPLETED never executes.
4. Event is retried.
5. SMS is sent again.
```

DynamoDB 无法与外部短信提供商建立普通的本地数据库事务。

可采用：

```plaintext
Business Transaction
       |
       +---- Update Alert State
       |
       +---- Write Outbox Record
```

然后：

```plaintext
Outbox
   |
   v
DynamoDB Streams / Outbox Dispatcher
   |
   v
EventBridge
   |
   v
SQS
   |
   v
Notification Worker
```

Notification Worker 使用稳定的 notificationId 调用支持幂等的通知提供商。

如果外部提供商不支持幂等键，也无法可靠查询之前操作的结果，则不能承诺绝对不会重复发送。

此时需要业务方在可能重复与可能漏发之间作出明确选择。

Outbox 可以保证业务状态与待发送事件的一致性，但不能独自保证外部副作用 Exactly-once。

## **6.6 告警状态机设计**

假设温度超过 90 度就生成告警。

如果设备每秒发送 100 条数据：

```plaintext
91
92
93
94
95
```

不能每条事件都发送一次告警。

正确设计应该关注业务状态变化。

```plaintext
NORMAL
   |
   | Temperature > 90
   v
ALERT_ACTIVE
   |
   | Temperature < 85
   v
NORMAL
```

这里使用两个阈值：

```plaintext
Trigger Threshold  = 90
Recovery Threshold = 85
```

这种机制称为 Hysteresis。

它可以避免温度在临界值附近波动时不断触发和恢复告警。

例如：

```plaintext
89.9
90.1
89.8
90.2
89.9
```

如果没有 Hysteresis，系统可能不断发送告警。

### **告警事件设计**

```json
{
  "eventId": "alert-001",
  "eventType": "DeviceOverheated",
  "tenantId": "tenant-001",
  "deviceId": "device-001",
  "alertEpisodeId": "episode-001",
  "temperature": 95,
  "threshold": 90
}
```

同一个告警周期使用稳定的 alertEpisodeId。

告警状态更新与 Outbox 记录写入可以通过 DynamoDB Transaction 原子完成。

这样即使重复处理相同遥测事件，也不会重复创建同一个告警周期。

## **6.7 EventBridge 与 SQS 集成**

```plaintext
Alert Engine
     |
     v
EventBridge
     |
     +---- Notification Queue
     |
     +---- Maintenance Queue
     |
     +---- Audit Queue
```

每个业务模块拥有独立的 SQS Queue。

如果 Notification Service 发生故障：

```plaintext
Notification Queue -> Backlog
Maintenance Queue  -> Normal
Audit Queue        -> Normal
```

通知系统的故障不会直接阻塞其他业务消费者。

### **SQS Visibility Timeout**

Worker 从 SQS 接收消息后，消息在 Visibility Timeout 内暂时不可见。

```plaintext
Receive Message
      |
      v
Message Invisible
      |
      +---- Processing Success ---> Delete Message
      |
      +---- Processing Failure ---> Visible Again
```

如果处理时间超过 Visibility Timeout，其他 Worker 可能再次收到同一条消息。

因此 Visibility Timeout 必须覆盖正常处理时间，并考虑重试及调度延迟。

对于 Lambda 消费 SQS，可以将函数超时时间的六倍加上批处理等待时间作为 AWS 常见配置指导的起点，再根据实际行为验证。

### **Dead Letter Queue**

```plaintext
Main Queue
    |
    | Repeated Failure
    v
Dead Letter Queue
```

DLQ 用于隔离多次处理失败的消息。

但 DLQ 不是自动恢复系统。

必须建立：

- DLQ 告警。
- 失败原因分类。
- 数据修复流程。
- Redrive 流程。
- 幂等验证。
- 数据保留期限。

## **6.8 数据重放机制**

### **6.8.1 为什么需要 Replay？**

可能出现以下情况：

- 数据转换逻辑存在 Bug。
- 告警规则需要重新计算。
- 新增消费者需要历史数据。
- 某个消费者长时间故障。
- 历史分析结果需要修复。

### **6.8.2 短期重放**

在 Kinesis 保留期内，可以通过新的消费位置重新读取事件。

```plaintext
Kinesis Data Stream

Position A --------------------> Current Position
     |
     +---- Replay Consumer
```

生产实时消费者的 Checkpoint 不应该被随意修改。

应使用独立的 Replay Consumer，避免影响实时处理。

### **6.8.3 长期重放**

超过 Kinesis 保留期后，从 S3 Raw Zone 读取历史数据。

```plaintext
S3 Raw Zone
     |
     v
Replay Orchestration
     |
     v
Replay Processing Workers
     |
     v
Dedicated Replay Stream
     |
     v
Replay Consumers
```

### **6.8.4 为什么不能直接将历史数据重新注入实时流？**

假设历史重放产生：

```plaintext
Replay Traffic = 200,000 events/s
Live Traffic   =  20,000 events/s
```

如果实时流容量仅为 150,000 events/s，则重放任务会影响正常业务。

因此必须隔离：

- Stream。
- Lambda Concurrency。
- 下游写入容量。
- 重放任务优先级。
- 数据输出路径。

### **6.8.5 重放的业务语义**

不是所有重放都应该触发原来的业务副作用。

| 处理模块   | 重放策略         |
| ------ | ------------ |
| 历史数据转换 | 允许重新执行       |
| 数据质量分析 | 允许重新执行       |
| 最新设备状态 | 不允许旧数据覆盖新状态  |
| 历史告警统计 | 允许重新计算       |
| 实际短信通知 | 默认禁止重复发送     |
| 计费     | 需要专门的对账与幂等策略 |

建议在重放上下文中包含：

```json
{
  "processingMode": "REPLAY",
  "replayJobId": "replay-001",
  "originalEventId": "evt-001",
  "transformationVersion": 2
}
```

原始 eventId 应当保留。

如果需要使用新的转换逻辑重新计算历史数据，可以在幂等命名空间中加入 Transformation Version，而不是为原始事件随意生成新的身份。

## **6.9 多租户架构与安全设计**

### **6.9.1 租户隔离层次**

```plaintext
Authentication
      |
      v
Tenant Authorization
      |
      v
Tenant-aware Processing
      |
      v
Tenant-aware Storage
      |
      v
Tenant-aware Query
```

不能仅在 API Gateway 层验证用户身份，就认为整个系统已经实现租户隔离。

每个数据访问路径都需要验证租户权限。

### **6.9.2 共享与独占资源**

| 模型           | 优点         | 缺点        |
| ------------ | ---------- | --------- |
| Pool Model   | 资源共享、成本低   | 隔离复杂      |
| Silo Model   | 隔离强、容易归属成本 | 资源数量及成本较高 |
| Bridge Model | 共享与独占结合    | 架构管理更复杂   |

本题可以采用 Bridge Model：

```plaintext
Small Tenants
      |
      v
Shared Stream / Shared Tables

Large or Regulated Tenants
      |
      v
Dedicated Stream / Dedicated Storage
```

大型租户或特殊合规客户可以拥有独立的数据流、S3 Bucket、KMS Key，必要时使用独立 AWS Account。

### **6.9.3 Noisy Neighbor**

假设某个租户突然产生 80% 的平台流量。

即使其他租户的行为完全正常，也可能受到影响。

控制措施包括：

- Tenant-level Rate Limit。
- Device-level Rate Limit。
- 大型租户独立 Stream。
- 租户级使用量监控。
- 公平调度。
- 独立资源配额。

API Gateway 的全局限流并不能自动解决租户之间的资源公平问题。

### **6.9.4 IAM Least Privilege**

不同 Lambda 应使用不同的 IAM Role。

```plaintext
Validation Lambda
    - Read Raw Stream
    - Write Validated Stream
    - Write Quarantine Storage

State Lambda
    - Read Validated Stream
    - Update DeviceState Table

Notification Lambda
    - Read Notification Queue
    - Access Notification Credentials
```

不能给所有 Lambda 配置 AdministratorAccess。

还需要：

- S3 Block Public Access。
- KMS 加密。
- TLS 传输。
- Secrets Manager 管理凭证。
- CloudTrail 审计。
- 对日志中的敏感 Payload 进行控制。
- 按需启用 VPC Endpoint 及私有网络访问。

Serverless 服务并不天然保证业务层安全。

### **6.9.5 GDPR 数据删除**

原始数据不可随意修改，是数据湖设计的重要原则。

但它不能凌驾于适用的数据删除义务之上。

如果设备数据能够关联自然人，可能需要处理：

- 数据主体访问请求。
- 数据删除请求。
- 数据保留限制。
- 数据跨区域复制。
- 备份中的数据生命周期。

可通过数据分类、假名化、删除索引、分区重写及适当的数据湖表格式支持相关要求。

简单地删除 DynamoDB 中的设备记录，并不代表 S3 历史数据、分析结果和跨区域副本已经被删除。

## **6.10 High Availability 与 Disaster Recovery**

### **6.10.1 多 AZ 高可用**

主区域：

```plaintext
AWS Region A
      |
      +---- Availability Zone A
      |
      +---- Availability Zone B
      |
      +---- Availability Zone C
```

本题主要使用区域级托管服务，例如：

- Kinesis Data Streams。
- Lambda。
- DynamoDB。
- SQS。
- S3 区域级存储类型。

AWS 负责这些服务底层的多 AZ 高可用机制。

应用团队不需要像 EC2 架构那样手动部署三个 Kinesis 实例。

但仍然需要确认：

- 所选服务及存储类型的实际可用性语义。
- 是否存在单 AZ 自建依赖。
- Lambda VPC 网络配置。
- NAT Gateway 等网络依赖。
- 外部服务是否具备高可用能力。

### **6.10.2 多 AZ 不等于多 Region**

```plaintext
Region A
   |
   +---- AZ 1
   +---- AZ 2
   +---- AZ 3
```

如果整个 Region A 发生故障，所有 AZ 都可能不可用。

因此需要第二个区域：

```plaintext
Primary Region
      |
      | Asynchronous Replication
      v
Disaster Recovery Region
```

### **6.10.3 DR 参考架构**

```plaintext
Primary Region
      |
      +---- IoT Core
      +---- API Gateway
      +---- Kinesis
      +---- Lambda
      +---- DynamoDB
      +---- S3
      |
      | Cross-region Replication
      v
Secondary Region
      |
      +---- IoT Core
      +---- API Gateway
      +---- Kinesis
      +---- Lambda
      +---- DynamoDB Replica
      +---- S3 Replica
```

采用 Warm Standby 作为参考方案。

备用区域提前具备：

- 数据接入基础设施。
- 设备认证配置。
- Lambda 部署包。
- Kinesis Stream。
- DynamoDB Replica。
- S3 Bucket。
- IAM 与 KMS 配置。
- 监控和告警。
- 必要的服务配额。

### **6.10.4 不同数据的复制机制**

| 数据        | 跨区域策略                       |
| --------- | --------------------------- |
| 原始遥测事件    | 独立跨区域流复制消费者                 |
| 标准化数据     | 按需要复制或重新计算                  |
| S3 历史数据   | S3 Cross-Region Replication |
| 最新设备状态    | DynamoDB Global Tables      |
| 告警及幂等状态   | Global Tables 或其他明确复制机制     |
| Lambda 代码 | CI/CD 双区域部署                 |
| 基础设施      | Infrastructure as Code      |
| 设备认证      | 提前配置备用区域身份与权限               |

需要特别注意：

Kinesis Data Streams 不会因为在第二个区域创建同名 Stream，就自动复制原始事件。

必须实现独立的数据复制路径。

同样，SQS、EventBridge 和 Lambda 配置也不能假设自动跨区域同步。

### **6.10.5 RPO 计算**

业务要求：

\\[ RPO\leq5\ minutes \\]

峰值流量下，五分钟产生的数据：

\\[ 100,000\times300 =30,000,000\ events \\]

约 30 GB 原始数据。

这意味着区域级灾难发生时，如果复制延迟为五分钟，最多可能涉及约 3,000 万条峰值期间的事件。

业务方必须明确接受这一风险。

跨区域复制需要监控：

- 复制消费延迟。
- 目标区域写入成功率。
- 连续复制 Checkpoint。
- 缺失事件。
- 数据校验结果。

如果复制延迟超过五分钟，就不能继续宣称系统满足 RPO。

### **6.10.6 S3 Replication 的限制**

S3 Cross-Region Replication 是异步复制。

即使采用 S3 Replication Time Control，其常见承诺目标也是在 15 分钟内复制绝大多数新对象，而不是提供五分钟的严格数据复制保证。

此外，数据进入 Firehose 后，还可能先经历缓冲再写入 S3。

因此不能仅依靠：

```plaintext
Kinesis -> Firehose -> S3 -> S3 CRR
```

来证明五分钟 RPO。

本题需要独立的跨区域实时流复制路径，并通过监控及故障演练验证。

### **6.10.7 RTO 分解**

业务要求：

\\[ RTO\leq30\ minutes \\]

参考时间预算：

| 恢复步骤       | 目标时间  |
| ---------- | ----- |
| 故障检测       | 2 分钟  |
| 故障确认及切换决策  | 3 分钟  |
| 入口流量切换     | 5 分钟  |
| 消费者恢复及容量调整 | 5 分钟  |
| 数据一致性检查    | 10 分钟 |
| 核心服务验证     | 5 分钟  |
| 合计         | 30 分钟 |

这只是恢复计划，不是已经证明的恢复能力。

特别是 IoT 设备可能维持长时间 MQTT 连接。

DNS 切换不能保证所有设备立即重新连接。

设备端必须具备：

- 连接失败检测。
- 备用区域 Endpoint。
- 自动重新连接。
- 本地事件缓冲。
- 指数退避与 Jitter。
- 未确认事件重传。

### **6.10.8 跨区域 Split Brain**

如果主区域发生部分故障，但仍然有一些设备连接到主区域，而其他设备连接到备用区域：

```plaintext
Region A ---> Update Device State

Region B ---> Update Device State
```

两个区域可能同时更新同一设备状态。

DynamoDB Global Tables 的常见多区域最终一致模式采用冲突解决机制，但它不会自动按照应用程序的 sequenceNumber 选择正确的业务状态。

因此本题采用逻辑上的单写入区域，并设计：

- 区域切换 Epoch。
- Writer Fencing。
- 区域角色控制。
- 切换后的状态对账。
- 告警及通知幂等。

如果要求 Active-Active 多区域写入，则需要重新设计跨区域业务一致性机制，而不是简单启用 Global Tables。

### **6.10.9 99.95% Availability 的意义**

按 30 天计算：

\\[ 30\times24\times60=43,200\ minutes \\]

允许不可用时间：

\\[ 43,200\times0.0005=21.6\ minutes \\]

即每月约 21 分 36 秒。

需要注意：

区域灾难恢复 RTO 为 30 分钟，而月度可用性错误预算只有约 21.6 分钟。

如果区域灾难导致数据接入完全中断 30 分钟，且该中断计入月度 SLO，则可能违反 99.95% 可用性目标。

架构师必须向业务方澄清：

- 区域灾难是否计入正常 SLO。
- 是否需要缩短入口切换时间。
- RTO 是否针对全部功能恢复，而非核心接入恢复。
- 设备本地缓冲是否影响可用性定义。

这说明架构指标必须相互协调，不能孤立设计。

## **6.11 Observability 设计**

### **6.11.1 端到端延迟分解**

```plaintext
Device Event Created
        |
        | Network Delay
        v
Ingestion Received
        |
        | Durable Write Delay
        v
Kinesis Accepted
        |
        | Queue / Stream Delay
        v
Consumer Started
        |
        | Processing Duration
        v
Business State Updated
        |
        | Notification Delay
        v
Notification Delivered
```

需要区分：

| 延迟                 | 定义            |
| ------------------ | ------------- |
| Ingestion Latency  | 平台接收请求至持久接收确认 |
| Stream Lag         | 数据进入流至消费者开始处理 |
| Processing Latency | 消费者开始至业务处理完成  |
| End-to-End Latency | 持久接收至指定业务结果完成 |
| Event Freshness    | 业务事件发生至结果可用   |

Event Freshness 可能受到设备离线及设备时钟偏差影响。

因此不能简单地将设备 eventTime 与服务器当前时间相减，就作为平台内部处理延迟。

### **6.11.2 核心监控指标**

| 服务                      | 指标                                                               |
| ----------------------- | ---------------------------------------------------------------- |
| IoT Core                | 连接失败、认证失败、规则执行错误                                                 |
| API Gateway             | 4XX、5XX、Latency、Throttling                                       |
| Kinesis                 | IncomingRecords、IncomingBytes、WriteProvisionedThroughputExceeded |
| Lambda                  | Errors、Duration、Throttles、ConcurrentExecutions                   |
| Kinesis Lambda Consumer | IteratorAge                                                      |
| DynamoDB                | ThrottledRequests、ConsumedCapacity、SystemErrors                  |
| SQS                     | ApproximateAgeOfOldestMessage、Visible Messages                   |
| Firehose                | Delivery Success、Data Freshness                                  |
| Flink                   | Checkpoint Duration、Checkpoint Failure、Backpressure              |
| EventBridge             | FailedInvocations、ThrottledRules                                 |
| S3 Replication          | Replication Latency、Pending Bytes                                |

### **6.11.3 IteratorAge**

IteratorAge 是诊断 Kinesis Lambda 消费积压的重要指标。

例如：

```plaintext
10:00 -> IteratorAge = 200 ms
10:05 -> IteratorAge = 2 seconds
10:10 -> IteratorAge = 20 seconds
10:15 -> IteratorAge = 120 seconds
```

持续增长说明消费者处理能力可能不足，或者某个 Shard 因失败批次而无法正常推进。

排查方向：

```plaintext
IteratorAge Increasing
        |
        +---- Lambda Throttling?
        |
        +---- Lambda Duration Increasing?
        |
        +---- Downstream DynamoDB Throttling?
        |
        +---- Poison Message?
        |
        +---- Hot Shard?
        |
        +---- Insufficient Parallelization?
```

IteratorAge 并不等于完整端到端业务延迟，但它是判断数据流消费健康状况的重要信号。

### **6.11.4 Structured Logging**

建议日志包含：

```json
{
  "level": "ERROR",
  "service": "telemetry-validator",
  "eventId": "evt-001",
  "tenantId": "tenant-001",
  "deviceId": "device-001",
  "correlationId": "corr-001",
  "errorCode": "INVALID_SCHEMA",
  "processingDurationMs": 12
}
```

但每天十几亿条事件，如果每条事件都输出多条详细日志，CloudWatch Logs 成本可能非常高。

应采用：

- 错误日志完整记录。
- 正常日志采样。
- 批次级统计。
- 结构化日志。
- 敏感字段脱敏。
- 合理的日志保留期限。

同样，不应该将每个 eventId 或 deviceId 都作为 CloudWatch 自定义指标维度，否则可能产生严重的 High Cardinality 问题。

### **6.11.5 SLI 与 SLO**

| SLI           | SLO           |
| ------------- | ------------- |
| 成功持久接收的合法请求比例 | 99.95%        |
| 数据接收延迟        | P99 ≤ 200 ms  |
| 实时状态处理延迟      | 99% ≤ 5 秒     |
| 告警生成延迟        | 99% ≤ 10 秒    |
| 业务状态回退次数      | 0             |
| 重复业务副作用次数     | 0，针对具备幂等契约的操作 |
| 跨区域复制延迟       | ≤ 5 分钟        |

对于异步处理系统，不能只监控 HTTP 5XX。

即使入口 API 始终返回成功，下游处理积压也可能导致整个业务系统失效。

## **6.12 Infrastructure as Code 与部署设计**

建议按职责划分基础设施模块。

```plaintext
infrastructure/
    networking/
    security/
    ingestion/
    streaming/
    processing/
    storage/
    analytics/
    observability/
    disaster-recovery/
```

可以采用 Terraform、AWS CDK 或 CloudFormation。

关键不是选择哪一种工具，而是所有环境能够：

- 可重复创建。
- 版本化管理。
- 自动部署。
- 审查基础设施变更。
- 检测 Configuration Drift。
- 快速恢复备用区域。

### **CI/CD Pipeline**

```plaintext
Source Commit
      |
      v
Unit Tests
      |
      v
Schema Compatibility Tests
      |
      v
Security Scanning
      |
      v
Infrastructure Validation
      |
      v
Integration Tests
      |
      v
Deploy to Test
      |
      v
Performance Verification
      |
      v
Production Deployment
      |
      v
Post-deployment Verification
```

### **Lambda Canary Deployment**

可以通过 Lambda Version、Alias 和 CodeDeploy 实现渐进式发布。

例如：

```plaintext
Version 1: 95%
Version 2:  5%
```

观察：

- 错误率。
- 执行时间。
- IteratorAge。
- 数据验证失败率。
- 下游数据库错误。

然后逐步切换流量。

但对事件消费者而言，Canary Deployment 还必须考虑新旧版本同时处理事件时的数据兼容性。

回滚 Lambda 代码不等于回滚已经写入的错误业务数据。

因此需要：

- Backward-compatible Schema。
- 版本化转换逻辑。
- 可重放原始数据。
- 数据修复机制。
- 新旧版本共享的幂等契约。

## **6.13 成本模型设计**

### **6.13.1 为什么必须计算成本？**

Serverless 经常被描述为 Pay-per-use。

但对于持续高负载系统，Pay-per-use 并不一定比常驻计算资源更便宜。

本题平均每天处理 17.28 亿条事件。

即使每条事件的处理成本非常低，乘以数十亿条事件后也可能产生巨大费用。

### **6.13.2 每月基础工作量**

按 30 天计算：

| 资源消耗                 | 每月工作量      |
| -------------------- | ---------- |
| 原始事件                 | 518.4 亿条   |
| 原始数据                 | 51.84 TB   |
| 每批 100 条的 Lambda 调用  | 5.184 亿次   |
| 每条事件一次 DynamoDB 状态写入 | 518.4 亿次   |
| 原始数据跨区域复制            | 约 51.84 TB |
| 0.1% 事件产生领域事件        | 5,184 万条   |

这里仅计算基础工作量，没有包含额外消费者、重试、峰值额外负载、索引及数据副本。

### **6.13.3 Lambda 成本推导**

假设：

```plaintext
Monthly Invocations = 518,400,000
Memory              = 0.5 GB
Average Duration    = 0.2 seconds
```

每月计算消耗：

\\[ 518,400,000\times0.5\times0.2 =51,840,000\ GB\text{-}seconds \\]

Lambda 成本模型：

\\[ Cost\_{Lambda} = N\_{requests}\times P\_{request} + GBSeconds\times P\_{compute} \\]

需要分别计算每一个 Lambda 消费者，而不是只计算入口函数。

如果有四个类似规模的处理阶段，整体计算费用可能显著增加。

### **6.13.4 DynamoDB 成本模型**

\\[ Cost\_{DynamoDB} = Cost\_{writes} + Cost\_{reads} + Cost\_{storage} + Cost\_{replication} + Cost\_{indexes} \\]

假设每条事件都更新设备状态，则每月约有 518.4 亿次状态更新尝试。

如果通过流式聚合将写入数量降低至原来的 10%，则约为：

\\[ 5,184,000,000 \\]

即减少约 466.56 亿次月度写入。

这种架构级优化可能比单纯调整 Lambda Memory 更有经济价值。

### **6.13.5 S3 与 Athena 成本**

S3 成本主要来自：

- 存储容量。
- PUT 请求。
- GET 请求。
- 生命周期转换。
- 跨区域复制。
- 数据取回。

Athena 成本主要与扫描的数据量相关。

假设原始 JSON 数据为 51.84 TB。

经过列式格式转换及压缩后，假设数据量下降至原来的 25%：

\\[ 51.84\times0.25=12.96\ TB \\]

如果某个查询只需要读取其中 10% 的相关列和分区，理论扫描量可能进一步降低。

实际收益取决于数据分布、压缩率、文件统计信息和查询条件，不能直接假设固定压缩比例。

### **6.13.6 成本优化优先级**

| 优化措施                    | 主要收益               |
| ----------------------- | ------------------ |
| Lambda Batch Processing | 降低调用及计算开销          |
| DynamoDB 状态聚合           | 降低高频数据库写入          |
| Parquet                 | 降低存储及查询扫描          |
| S3 文件合并                 | 降低请求及查询开销          |
| 数据生命周期                  | 降低长期存储成本           |
| 日志采样                    | 降低日志费用             |
| 业务事件过滤                  | 降低 EventBridge 调用量 |
| 计算服务重新选型                | 优化持续高负载计算成本        |
| 租户级成本归属                 | 支持商业定价及资源治理        |

本文不使用未经核实的 AWS 实时报价给出具体欧元账单。

生产架构评估应根据目标 AWS Region、容量模式、处理时长及实际数据量建立 AWS Pricing Calculator 成本模型。

# **第七阶段：测试与可量化验收**

## **7.1 测试策略**

本系统不能只依靠 Unit Test 和 Integration Test 证明架构正确。

必须覆盖：

| 测试类别                      | 验证目标         |
| ------------------------- | ------------ |
| Functional Testing        | 业务逻辑正确       |
| Contract Testing          | 事件 Schema 兼容 |
| Load Testing              | 正常负载处理能力     |
| Stress Testing            | 超出设计容量时的行为   |
| Spike Testing             | 突发流量处理能力     |
| Soak Testing              | 长时间运行稳定性     |
| Idempotency Testing       | 重复事件正确处理     |
| Concurrency Testing       | 并发状态更新正确性    |
| Fault Injection           | 故障隔离与恢复      |
| Replay Testing            | 历史数据重新处理     |
| Disaster Recovery Testing | RPO/RTO      |
| Security Testing          | 租户隔离与权限      |
| Cost Testing              | 单位数据处理成本     |

## **7.2 实验一：正常负载测试**

### **测试目标**

验证平台能够持续处理平均业务流量。

### **输入条件**

| 参数     | 数值              |
| ------ | --------------- |
| 事件速率   | 20,000 events/s |
| 测试时间   | 60 分钟           |
| 单条事件大小 | 1 KB            |
| 设备数量   | 100 万个模拟设备身份    |
| 租户数量   | 1,000           |

总事件数量：

\\[ 20,000\times3,600 =72,000,000 \\]

### **验收标准**

- 合法事件接收成功率达到约定 SLO。
- 数据接收 P99 不超过 200 ms。
- 99% 的实时处理在五秒内完成。
- IteratorAge 不持续增长。
- DynamoDB 无持续容量不足。
- 无无法解释的数据缺失。
- 所有事件最终能够完成对账。

不能只观察 Lambda Invocation Success。

必须对比 Producer 发送记录、持久接收记录及最终业务结果。

## **7.3 实验二：峰值与突发流量测试**

### **测试输入**

```plaintext
Phase 1: 20,000 events/s  - 10 minutes
Phase 2: 100,000 events/s - 30 minutes
Phase 3: 20,000 events/s  - 20 minutes
```

峰值阶段事件数量：

\\[ 100,000\times1,800 =180,000,000 \\]

### **观察指标**

- Kinesis Write Throttling。
- Lambda Concurrent Executions。
- Lambda Throttles。
- IteratorAge。
- DynamoDB ThrottledRequests。
- SQS Oldest Message Age。
- 实时处理 P99。
- 租户之间的性能差异。

### **验收标准**

峰值期间仍然满足约定的接入和实时处理 SLO。

如果系统能够接收全部数据，但峰值结束后需要十分钟才能消除积压，则持久化目标可能通过，但五秒实时处理目标失败。

## **7.4 实验三：重复事件测试**

### **输入**

发送 100 万个不同事件，每个事件发送三次。

```plaintext
Unique Events = 1,000,000
Total Deliveries = 3,000,000
```

### **预期结果**

```plaintext
Accepted Deliveries = 3,000,000

Unique Business Operations = 1,000,000
```

原始数据湖可以保留重复投递记录，以便审计。

但对于需要去重的业务操作，不得执行三次。

### **故障注入**

在以下位置分别模拟消费者崩溃：

```plaintext
Before business operation
After business operation
Before idempotency completion
After idempotency completion
```

### **验收标准**

- 不漏掉应完成的业务操作。
- 不重复执行具备幂等契约的业务副作用。
- 重试最终收敛。
- 过期 Lease 可以安全恢复。

## **7.5 实验四：乱序与并发状态更新测试**

初始状态：

```plaintext
sequenceNumber = 100
```

发送：

```plaintext
Event 105
Event 103
Event 101
Event 104
Event 102
```

并随机改变消费者执行顺序。

预期最终状态：

```plaintext
sequenceNumber = 105
```

进一步扩展：

```plaintext
100,000 events
Multiple concurrent consumers
Random delays
Duplicate delivery
Consumer restart
```

验收标准：

- 最新状态的业务版本始终单调递增。
- 不允许旧事件覆盖新事件。
- 历史事件仍然完整归档。
- 条件写入失败被识别为预期的旧事件或重复事件，而不是无限重试。

## **7.6 实验五：Poison Message 测试**

输入：

```plaintext
Valid Event 1
Valid Event 2
Invalid Event 3
Valid Event 4
Valid Event 5
```

Invalid Event 包含不支持的 Schema。

预期行为：

```plaintext
Invalid Event 3
      |
      v
Quarantine Storage
```

其余合法事件最终正常处理。

验收标准：

- 异常事件可追踪。
- 保存原始 Payload 与错误原因。
- 不产生无限重试。
- 不长期阻塞整个 Shard。
- 修复后可以安全重新处理。

## **7.7 实验六：下游数据库故障**

模拟 DynamoDB 写入持续失败五分钟。

数据流量：

\\[ 20,000\ events/s \\]

可能产生积压：

\\[ 20,000\times300 =6,000,000\ events \\]

数据库恢复后，假设消费能力为 100,000 events/s。

净恢复能力：

\\[ 100,000-20,000=80,000 \\]

理论恢复时间：

\\[ \frac{6,000,000}{80,000}=75s \\]

验收标准：

- 数据接入不因状态数据库故障而立即停止。
- 已持久接收的数据不丢失。
- 原始数据归档消费者继续运行。
- 消费者恢复后积压逐步下降。
- 最终设备状态正确。
- 实时处理 SLO 违约能够被监控和记录。

不能将故障期间的处理延迟从 SLO 统计中任意排除。

## **7.8 实验七：通知服务故障**

模拟外部通知提供商不可用 30 分钟。

预期：

```plaintext
Telemetry Processing -> Normal

Device State Update  -> Normal

Historical Archive   -> Normal

Notification Queue   -> Backlog
```

验收标准：

- 遥测处理不受通知服务故障影响。
- 告警业务记录仍然生成。
- 通知消息保存在 SQS 或明确的失败存储中。
- 重试具有退避机制。
- 恢复后不会对同一告警产生非预期重复通知。

这验证了 Failure Isolation，而不仅仅是消息发送功能。

## **7.9 实验八：历史数据重放**

选择过去 24 小时的数据。

预计：

```plaintext
Events = 1.728 billion
Raw Data = 1.728 TB
```

重放处理能力：

\\[ 200,000\ events/s \\]

理想处理时间：

\\[ \frac{1,728,000,000}{200,000} =8,640s \\]

即约 2.4 小时。

实际时间还需要考虑：

- S3 读取。
- 文件解压。
- 数据转换。
- 下游写入。
- 失败重试。
- 并发限制。

验收标准：

- 实时流量不受重放影响。
- 原始 eventId 保持不变。
- 重放结果可对账。
- 不重复触发实际通知。
- 不允许历史数据覆盖最新状态。
- 转换版本可追踪。

## **7.10 实验九：跨区域灾难恢复**

模拟主区域核心服务不可用。

```plaintext
Primary Region Unavailable
             |
             v
Detect Failure
             |
             v
Activate Secondary Region
             |
             v
Redirect Producers
             |
             v
Resume Consumers
             |
             v
Reconcile Data
```

### **RPO 验证**

不能仅比较两个区域最新一条事件的时间戳。

因为可能存在中间事件缺失。

需要通过：

- Event Manifest。
- Producer Sequence Number。
- Event ID 对账。
- 分区级复制 Checkpoint。
- 数据数量及校验信息。

确认已复制数据的连续性。

### **RTO 验证**

从主区域业务不可用开始计时，到备用区域恢复约定业务能力为止。

验收标准：

```plaintext
Measured RPO <= 5 minutes

Measured RTO <= 30 minutes
```

同时验证：

- 设备重新连接。
- 租户身份认证。
- 事件持久接收。
- 最新状态更新。
- 告警生成。
- 跨区域重复事件处理。
- 主区域恢复后的 Failback。

对于无法真正模拟整个 AWS Region 故障的测试环境，需要明确演练覆盖范围，不能把局部服务故障演练描述成完整区域灾难验证。

## **7.11 实验十：多租户隔离测试**

准备：

```plaintext
Tenant A
Tenant B
Tenant C
```

验证 Tenant A 尝试：

- 向 Tenant B 的 MQTT Topic 发布数据。
- 读取 Tenant B 的设备状态。
- 修改 Payload 中的 tenantId。
- 查询 Tenant B 的 S3 数据。
- 执行未授权的历史分析。

所有未授权操作必须被拒绝。

同时让 Tenant A 产生远高于正常配额的流量。

验收标准：

- Tenant A 被适当限流。
- Tenant B 与 Tenant C 的核心服务能力保持在约定范围内。
- 安全事件可以被审计。
- 不发生跨租户数据泄露。

## **7.12 实验十一：成本验收**

建立单位成本指标。

例如：

\\[ CostPerMillionEvents = \frac{TotalProcessingCost}{ProcessedEvents} \times1,000,000 \\]

分别测量：

| 成本维度   | 单位      |
| ------ | ------- |
| 数据接入   | 每百万事件   |
| 实时处理   | 每百万事件   |
| 状态更新   | 每百万写入   |
| 原始数据归档 | 每 TB    |
| 历史查询   | 每 TB 扫描 |
| 数据重放   | 每百万事件   |
| 跨区域复制  | 每 TB    |
| 日志及监控  | 每百万事件   |

测试不同 Batch Size、Memory、计算服务和状态聚合策略。

最终选择满足 SLA 前提下的合理成本方案，而不是单纯追求最高吞吐量。

## **7.13 最终验收矩阵**

| 业务要求             | 架构机制                     | 验证方式           |
| ---------------- | ------------------------ | -------------- |
| 100,000 events/s | Kinesis、并行消费者            | 峰值压测           |
| P99 接入 ≤ 200 ms  | 轻量持久化接入路径                | 接入延迟测量         |
| 99% 处理 ≤ 5 秒     | Lambda、容量规划              | 端到端延迟测试        |
| 99% 告警 ≤ 10 秒    | Rule Engine、Outbox       | 告警链路测试         |
| 不重复业务操作          | Conditional Write、事务、幂等键 | 重复及故障测试        |
| 状态不回退            | 业务版本、条件更新                | 并发乱序测试         |
| 原始数据保留一年         | S3 Lifecycle             | 生命周期验证         |
| 数据可重放            | Kinesis、S3               | Replay Testing |
| 故障隔离             | 独立消费者、SQS                | 下游故障注入         |
| 多租户隔离            | IAM、租户授权、限流              | 安全及压力测试        |
| RPO ≤ 5 分钟       | 跨区域流复制                   | 数据对账           |
| RTO ≤ 30 分钟      | Warm Standby             | DR 演练          |
| 成本可控             | Batch、Parquet、状态聚合       | 成本基准测试         |

# **第八阶段：架构面试答辩**

这一阶段应该在完成前七阶段学习之后，尝试不看参考架构，独立完成设计。

## **8.1 完整面试题**

一家欧洲物联网公司拥有 100 万台设备。

平均每秒产生 20,000 条遥测数据，峰值达到 100,000 条，峰值持续 30 分钟，每条数据平均 1 KB。

公司希望采用 AWS Serverless 与 Event-Driven Architecture 建设统一数据处理平台。

系统需要支持实时设备状态、异常告警、历史数据分析、多租户隔离、数据重放以及跨区域灾难恢复。

业务要求：

- 数据接收 P99 不超过 200 ms。
- 99% 的实时处理在五秒内完成。
- 99% 的告警在十秒内生成。
- 不允许旧事件覆盖最新设备状态。
- 不允许重复业务操作。
- 原始数据保留一年。
- RPO 不超过五分钟。
- RTO 不超过三十分钟。

请设计完整解决方案，并说明技术选型、容量推导、故障恢复、数据一致性、安全、成本及测试验收。

## **8.2 面试追问一：为什么选择 Kinesis，而不是 SQS？**

### **参考回答**

SQS 主要是 Work Queue，适合多个 Worker 竞争处理任务。

本系统需要多个独立消费者分别完成数据归档、数据验证、状态计算及实时分析。

每个消费者需要独立的消费位置，并能够在数据保留期内重新读取历史事件。

Kinesis 的持久化数据流模型更符合这些需求。

SQS 仍然会用于通知及后台任务等不需要完整事件日志语义的业务场景。

## **8.3 面试追问二：为什么不全部使用 EventBridge？**

### **参考回答**

EventBridge 更适合业务事件路由与系统集成。

本系统每天产生约 17.28 亿条原始遥测事件。

原始遥测数据需要高吞吐量、独立消费进度、批量处理及流式重放。

因此使用 Kinesis 承载原始数据流。

只有具备业务意义的事件，例如 DeviceOverheated，才进入 EventBridge。

这样能够降低路由成本，并明确数据处理与领域事件集成的职责。

## **8.4 面试追问三：Lambda 可以自动扩展，为什么还需要计算并发？**

### **参考回答**

Lambda 自动扩展受到并发配额、事件源调度、Shard 数量及 Parallelization Factor 的限制。

同时，下游 DynamoDB、外部 API 等服务也存在容量边界。

假设峰值为 100,000 events/s，每批处理 100 条事件，每批耗时 200 ms，则理论并发需求为：

\\[ \frac{100,000}{100}\times0.2=200 \\]

然后需要验证 Kinesis Event Source Mapping 是否能够提供足够并行度，并确保下游服务能够承受对应的写入压力。

自动扩展不能替代容量规划。

## **8.5 面试追问四：如何保证 Exactly-once？**

### **参考回答**

首先需要明确 Exactly-once 的业务语义。

我不会直接承诺整个分布式系统具有全局 Exactly-once Delivery。

本系统采用 At-least-once Delivery，并通过稳定的 eventId、数据库条件写入、事务及 Outbox 实现业务幂等。

对于同一数据库中的业务状态和幂等记录，可以使用原子事务。

对于外部副作用，需要依赖外部系统的幂等接口或可靠对账机制。

如果外部系统既不支持幂等，也无法查询之前的操作结果，则无法无条件保证 Exactly-once Side Effects。

## **8.6 面试追问五：如何解决 Kinesis Hot Shard？**

### **参考回答**

首先检查 Partition Key 分布。

如果直接使用 tenantId，某个大型租户可能导致单个 Shard 过载。

我会采用 tenantId 与 deviceId 的组合，使大量设备的数据分布到不同 Shard。

如果单个设备本身产生超高流量，则可能需要进一步拆分 Partition Key。

但拆分会影响单设备流内顺序，因此必须结合业务序列号、重新排序或条件状态更新。

增加 Shard 数量不能解决单个 Partition Key 的吞吐量上限。

## **8.7 面试追问六：如果 Lambda 处理速度低于数据接入速度怎么办？**

### **参考回答**

首先计算积压增长速度：

\\[ BacklogGrowth=ProducerRate-ConsumerRate \\]

然后根据 IteratorAge、Lambda Duration、Throttling、Shard 分布及下游数据库容量定位瓶颈。

如果是计算能力不足，可以增加并行度、优化批处理或调整计算服务。

如果是数据库容量不足，则不能盲目增加 Lambda 并发。

需要提升数据库容量、减少不必要写入或进行状态聚合。

同时计算积压恢复时间，并验证实时处理 SLO 是否受到影响。

## **8.8 面试追问七：为什么使用 DynamoDB，而不是 PostgreSQL？**

### **参考回答**

本题最新设备状态的主要访问模式是：

```plaintext
Get latest state by tenantId and deviceId
```

属于明确的 Key-Value 查询。

DynamoDB 适合这种高并发、可预测访问模式，并支持原子条件更新。

历史遥测数据则保存在 S3 数据湖。

如果业务存在复杂关系、跨实体事务、动态关联查询等需求，PostgreSQL 仍然可能适合相关业务模块。

我不会因为采用 Serverless Architecture 就排斥关系型数据库。

## **8.9 面试追问八：为什么需要 Flink？Lambda 不可以吗？**

### **参考回答**

对于单条事件的格式验证、转换及简单阈值检测，Lambda 足够。

但对于最近五分钟平均温度、Sliding Window、迟到事件处理及跨事件状态维护，Lambda 需要额外实现外部状态和窗口机制。

Flink 原生提供 Stateful Processing、Window、Watermark 和 Checkpoint。

因此复杂流计算使用 Managed Flink 更自然。

如果业务没有复杂窗口需求，我不会为了技术栈完整而引入 Flink。

## **8.10 面试追问九：如果系统已经使用 S3 保存原始数据，为什么还需要 Kinesis？**

### **参考回答**

S3 主要承担长期持久化存储及历史分析职责。

Kinesis 主要承担实时数据传输、缓冲、独立消费者读取及保留期内重放。

如果直接将每条事件写入 S3，会产生大量小文件，并增加实时消费和事件顺序管理的复杂度。

如果业务只需要每小时或每天批量分析，不要求实时处理，那么直接采用 S3 加批处理架构可能更简单。

本题五秒实时处理 SLA 决定了需要实时数据流。

## **8.11 面试追问十：如何证明 RPO 不超过五分钟？**

### **参考回答**

我不会仅仅因为使用了 S3 Cross-Region Replication 和 DynamoDB Global Tables，就宣称满足五分钟 RPO。

首先需要识别所有关键数据的复制路径。

原始遥测数据需要独立的跨区域流复制机制。

然后监控复制延迟、连续 Checkpoint、事件缺失及目标区域写入失败。

最后通过区域灾难演练，对比主区域已经持久接收的数据与备用区域可恢复的数据，验证实际数据损失范围。

RPO 是可测量的恢复结果，不是 AWS 服务名称。

## **8.12 面试追问十一：如果所有设备在网络恢复后同时上传历史数据怎么办？**

这是典型的 Reconnection Storm。

假设 100 万台设备，每台设备积累了 600 条未上传事件。

总积压：

\\[ 1,000,000\times600 =600,000,000 \\]

如果要求十分钟内上传完成：

\\[ \frac{600,000,000}{600} =1,000,000\ events/s \\]

再加上正常实时流量，系统将远超原来的 100,000 events/s 峰值设计。

### **参考回答**

我会将实时事件与历史补传事件区分开。

```plaintext
Live Telemetry
      |
      v
High-priority Stream

Historical Backfill
      |
      v
Rate-limited Backfill Stream
```

设备端采用指数退避和 Jitter，避免同时重新连接。

平台为历史补传设置独立配额，保护实时数据处理 SLA。

如果业务坚持十分钟内完成全部历史补传，则必须重新计算数据接入、流处理、数据库及跨区域复制容量，并评估相应成本。

## **8.13 面试追问十二：如果数据规模增长十倍怎么办？**

新的平均负载：

\\[ 200,000\ events/s \\]

新的峰值：

\\[ 1,000,000\ events/s \\]

每日数据量：

\\[ 200,000\times86,400\times1KB =17.28\ TB \\]

365 天原始数据量：

\\[ 17.28\times365 =6,307.2\ TB \\]

即约 6.31 PB。

此时不能简单地说 AWS 会自动扩展。

必须重新评估：

| 层次            | 需要重新评估的内容            |
| ------------- | -------------------- |
| IoT Core      | 连接数、消息速率、Rules 配额    |
| API Gateway   | 区域请求配额               |
| Kinesis       | Stream 容量、Shard、分区策略 |
| Lambda        | 并发、调用量、计算成本          |
| DynamoDB      | 写入容量、Hot Key、索引      |
| S3            | 文件布局、数据湖治理           |
| Athena        | 扫描量、查询成本             |
| Flink         | 状态大小、Checkpoint、并行度  |
| DR            | 跨区域带宽、复制延迟           |
| Observability | 日志量、指标基数             |

可能需要从单一共享平台演进为 Cell-based Architecture。

```plaintext
Global Tenant Routing
         |
         +---- Cell 1
         |       +-- Ingestion
         |       +-- Stream
         |       +-- Processing
         |       +-- Storage
         |
         +---- Cell 2
         |       +-- Ingestion
         |       +-- Stream
         |       +-- Processing
         |       +-- Storage
         |
         +---- Cell N
                 +-- Ingestion
                 +-- Stream
                 +-- Processing
                 +-- Storage
```

每个 Cell 拥有独立的容量和故障边界。

这样不仅能够扩展吞吐量，还能够限制单次故障的 Blast Radius。

# **第九部分：架构设计中的常见错误**

| 错误设计                           | 正确设计思路                    |
| ------------------------------ | ------------------------- |
| 每条事件调用一次 Lambda                | 根据延迟要求采用 Batch Processing |
| 每条事件创建一个 S3 文件                 | Firehose 缓冲及文件合并          |
| 所有历史数据写入 DynamoDB              | 按访问模式分离在线与历史存储            |
| 所有遥测数据进入 EventBridge           | 分离数据流与业务事件流               |
| 使用 tenantId 作为唯一 Partition Key | 考虑设备级分布与 Hot Partition    |
| 认为 Lambda 自动扩展等于无限容量           | 计算端到端容量及下游限制              |
| 认为 MQTT PUBACK 等于业务持久化成功       | 明确定义应用层确认                 |
| 认为 At-least-once 不会重复          | 设计业务幂等                    |
| 先查询再写入实现去重                     | 使用原子条件写入                  |
| 幂等记录存在就直接跳过                    | 区分处理中与已完成                 |
| 认为 Outbox 自动保证外部 Exactly-once  | 结合下游幂等与对账                 |
| 依靠事件到达顺序更新设备状态                 | 使用业务版本及条件更新               |
| 失败消息无限重试                       | 分类重试及 Quarantine          |
| 历史重放与实时流量共享全部资源                | 隔离重放资源                    |
| 认为 DLQ 会自动解决故障                 | 建立修复与 Redrive 流程          |
| 使用 S3 CRR 就宣称五分钟 RPO           | 设计并验证实时复制路径               |
| 只监控 HTTP 成功率                   | 监控完整数据处理链路                |
| 认为多 AZ 等于跨区域容灾                 | 分别设计 HA 与 DR              |
| 对每条成功事件记录详细日志                  | 日志采样与批次级指标                |
| 认为 Serverless 一定更便宜            | 根据实际工作量建立成本模型             |

# **第十部分：最终知识掌握标准**

学习完本题后，你应该能够在没有参考资料的情况下完成以下能力验证。

## **10.1 基础机制掌握**

- 解释 Serverless 的责任边界。
- 解释 Event-Driven Architecture 的收益及代价。
- 区分 SQS、SNS、EventBridge、Kinesis 和 MSK。
- 解释 Kinesis Shard 与 Partition Key。
- 解释 Lambda Batch Processing 与 Parallelization Factor。
- 解释 SQS Visibility Timeout 与 DLQ。
- 解释 At-least-once Delivery。
- 解释 Flink Window、Watermark 和 Checkpoint。

## **10.2 容量推导能力**

- 根据事件速率计算每日及年度数据量。
- 根据记录数量及字节吞吐量计算 Shard 数量。
- 根据 Batch Size 和 Duration 计算 Lambda 并发量。
- 计算多个消费者的读取吞吐量。
- 计算积压增长速度。
- 计算积压恢复时间。
- 计算 DynamoDB 写入容量。
- 计算历史数据重放时间。
- 计算跨区域 RPO 对应的数据损失规模。

## **10.3 分布式正确性**

- 设计稳定的 Event ID。
- 解释 Check-then-Act Race Condition。
- 使用 Conditional Write 实现原子状态更新。
- 设计具备恢复能力的幂等状态机。
- 解释事务与 Outbox 的职责。
- 解释外部副作用的 Exactly-once 边界。
- 处理重复、乱序及迟到事件。
- 设计 Schema Evolution。
- 设计告警状态机及 Hysteresis。

## **10.4 企业级架构能力**

- 从业务需求推导技术架构。
- 解释每个 AWS 服务存在的必要性。
- 说明哪些服务可以被替代。
- 设计实时处理与历史分析的分离。
- 设计多租户隔离。
- 设计数据重放及故障隔离。
- 设计多 AZ 高可用。
- 设计跨区域灾难恢复。
- 建立端到端 Observability。
- 建立可量化成本模型。
- 设计负载测试、故障注入及恢复演练。
- 在需求增长十倍时重新评估架构。

# **总结**

本题真正需要掌握的不是某一种固定的 AWS 技术组合，而是以下完整的架构推导过程：

```plaintext
Business Requirements
        |
        v
Measurable SLO / SLA
        |
        v
Workload and Capacity Analysis
        |
        v
Data Flow and Business Semantics
        |
        v
Technology Selection
        |
        v
Distributed Correctness
        |
        v
Failure Isolation and Recovery
        |
        v
Security and Cost Optimization
        |
        v
Testing and Verification
        |
        v
Architecture Defense
```

对于 Senior Software Engineer，需要能够理解每个组件的运行机制，独立实现关键处理逻辑，并解决并发、重复、乱序、积压及故障恢复问题。

对于 Solution Architect，则需要进一步具备以下能力：

**能够从业务需求出发，推导出系统容量、数据一致性边界、服务选型、故障模型、成本结构及验收标准，并证明这些架构决策能够共同满足业务目标。**

本题的业务背景、流量数字、容量余量、数据保留策略及 Warm Standby 方案均为教学设计假设。AWS 服务配额、区域支持范围及实际价格需要在生产实施前重新核实。文中的测试属于验收方案，并非已经执行的测试结果。