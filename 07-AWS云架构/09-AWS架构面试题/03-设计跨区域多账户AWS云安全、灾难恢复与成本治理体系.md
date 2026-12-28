# **03-设计跨区域多账户 AWS 云安全、灾难恢复与成本治理体系**

本题属于企业级 Cloud Solution Architecture 综合设计题。与前两道 AWS 架构题不同，本题不再局限于单个业务系统的架构设计，而是站在企业级架构师的角度，解决整个 AWS 云环境的安全性、业务连续性、资源隔离、合规性及成本治理问题。

按照之前确定的八阶段架构训练框架展开。所有内容采用标准 Markdown、纯文本架构图和表格，不生成图片或交互式脚本。

# **第一阶段：业务需求与成功标准**

## **1.1 公司背景**

你正在面试一家欧洲大型医疗科技企业的 Senior Solution Architect 职位。

该公司为欧洲及北美地区的医院、医疗机构和实验室提供数字化医疗服务，主要业务包括：

- 医疗数据采集与交换。
- 医疗设备数据处理。
- 医疗数据分析平台。
- 面向医疗机构的 SaaS 服务。
- 内部研发、测试和数据科学平台。

经过多年的云原生转型，公司已经将绝大部分业务迁移到 AWS。

但是，由于过去各个研发团队独立建设云基础设施，公司逐渐面临安全、合规、灾难恢复和成本失控等问题。

管理层决定建立统一的 Enterprise Cloud Governance Framework，同时保留各个研发团队独立交付业务的能力。

你被要求负责整个架构体系的设计，而不是仅仅设计某一个应用程序。

## **1.2 企业现有规模**

以下数据均为本题设定的虚构教学场景，并非 AWS 官方性能承诺或真实企业数据。

| 项目          | 当前规模         |
| ----------- | ------------ |
| AWS Account | 80 个         |
| 研发团队        | 25 个         |
| 研发人员        | 600 人        |
| 业务系统        | 120 个        |
| 核心业务系统      | 15 个         |
| AWS 月度支出    | €500,000     |
| 数据存储总量      | 500 TB       |
| 每日新增业务数据    | 2 TB         |
| 每日安全与审计日志   | 500 GB       |
| 核心数据库总量     | 20 TB        |
| 主要欧洲 Region | eu-central-1 |
| 欧洲灾备 Region | eu-west-1    |
| 北美业务 Region | us-east-1    |
| 未来三年预计账户数量  | 200 个        |

企业要求欧洲医疗数据及其备份原则上保留在经过批准的欧洲区域内。

北美业务数据独立管理。欧洲与北美不能简单地互为灾备区域。

## **1.3 当前系统存在的问题**

### **问题一：AWS Account 缺乏统一治理**

各个团队自行管理 AWS Account。

部分团队直接创建 IAM User，并为其分配长期有效的 Access Key。部分研发人员拥有生产环境 AdministratorAccess 权限。

公司无法统一回答以下问题：

- 哪些人员可以访问生产环境？
- 哪些账户允许创建公网资源？
- 哪些账户允许在未经批准的 Region 创建资源？
- 某个员工离职后，如何确保其所有 AWS 权限均已撤销？
- 如何防止研发人员关闭审计服务？

### **问题二：安全监控碎片化**

部分账户启用了 CloudTrail、GuardDuty 和 AWS Config，另一些账户没有完整配置。

安全团队不能集中查看安全事件。

如果某个生产账户发生凭证泄露，安全团队可能需要逐个登录账户调查，无法及时判断攻击影响范围。

更严重的是，如果攻击者获得生产账户的管理员权限，可能尝试删除该账户中的审计日志和备份。

### **问题三：灾难恢复缺乏可验证性**

目前大部分业务系统采用 Multi-AZ 部署。

研发团队普遍认为：

> 数据库已经使用 Multi-AZ，因此系统具备灾难恢复能力。

但公司从未进行完整的 Region-level Disaster Recovery 演练。

管理层无法确认：

- 整个 Region 不可用时，系统需要多长时间恢复？
- 最多会丢失多少业务数据？
- 数据库恢复之后，应用程序是否能够正常启动？
- KMS Key、Secrets、DNS、Container Image 是否能够在灾备区域使用？
- 如果生产账户遭到攻击，备份是否仍然可信？

### **问题四：AWS 成本持续增长**

过去一年，AWS 月度成本从 €350,000 增长至 €500,000。

但业务量只增长了约 15%。

成本增长可能来自：

- EC2、RDS 等资源配置过大。
- 开发环境全天运行。
- NAT Gateway 和跨区域数据传输。
- CloudWatch Logs 无限制保留。
- 未使用的 EBS Volume 和 Snapshot。
- 不合理的 S3 Storage Class。
- 缺乏统一的 Savings Plans 管理。
- 资源缺乏有效的成本归属标签。

公司无法准确判断每个产品、团队和环境的实际运行成本。

## **1.4 业务验收目标**

| 治理领域  | 验收目标                                     |
| ----- | ---------------------------------------- |
| 账户治理  | 100% 工作负载账户纳入统一组织治理                      |
| 账户扩展  | 支持从 80 个账户扩展至 200 个                      |
| 账户交付  | 标准账户在 60 分钟内完成自动化交付及基线验证                 |
| 身份管理  | 人员通过集中身份系统访问 AWS                         |
| 长期凭证  | 常规人员访问不使用长期 IAM Access Key               |
| 生产权限  | 高权限访问采用最小权限、限时授权和审计                      |
| 安全审计  | 所有受管账户启用统一 CloudTrail 管理事件审计             |
| 日志保护  | 工作负载账户管理员不能删除集中审计日志                      |
| 安全检测  | 已产生的高危 Finding 在 5 分钟内进入集中告警流程           |
| 安全响应  | 高危事件在 15 分钟内进入人工或自动化处置流程                 |
| 数据驻留  | 受监管数据及其副本仅进入批准的 Region                   |
| 灾难恢复  | 所有核心系统具有明确且经过验证的 RPO/RTO                 |
| 备份保护  | 关键备份与生产账户隔离，并具备不可变保护                     |
| 成本归属  | 至少 95% 的可分配成本能够归属产品或团队                   |
| 成本优化  | 在业务量和服务质量可比的条件下，六个月内降低 20% 的基准成本         |
| 治理自动化 | 账户、权限基线、安全配置通过 Infrastructure as Code 管理 |

这里需要注意，安全检测目标从安全服务产生 Finding 开始计算，而不是从攻击实际发生时开始计算。两者存在本质区别。

不能要求 GuardDuty 保证所有攻击均在五分钟内被发现。

## **1.5 业务系统灾难恢复等级**

公司根据业务影响将系统划分为四个等级。

| 等级            | 系统数量 | RPO     | RTO     |
| ------------- | ---- | ------- | ------- |
| Tier 0：关键医疗业务 | 5    | ≤ 1 分钟  | ≤ 15 分钟 |
| Tier 1：核心业务   | 10   | ≤ 5 分钟  | ≤ 30 分钟 |
| Tier 2：普通业务   | 45   | ≤ 1 小时  | ≤ 4 小时  |
| Tier 3：非关键业务  | 60   | ≤ 24 小时 | ≤ 24 小时 |

其中：

- RPO（Recovery Point Objective）：灾难发生后，业务可以接受的数据恢复点损失范围。
- RTO（Recovery Time Objective）：灾难发生后，业务可以接受的服务恢复时间。

不能对所有系统采用相同的灾备架构。

如果为了满足 Tier 0 的要求，为全部 120 个系统建设双 Region Active-Active 架构，将产生大量不必要的基础设施成本和运维复杂度。

架构师需要在业务风险、技术复杂度和成本之间建立合理的分级机制。

# **第二阶段：需求澄清与约束分析**

## **2.1 在选择 AWS 服务之前，需要澄清什么？**

在正式阅读参考架构之前，你应该首先尝试独立回答以下问题。

1. AWS Account 应该按照团队、产品、环境还是地理区域划分？
2. AWS Organizations 能否直接管理所有 AWS 用户权限？
3. 如何限制拥有 AdministratorAccess 的生产环境管理员？
4. 如果 AWS Organizations Management Account 被攻陷，现有安全边界是否仍然成立？
5. Multi-AZ 和 Multi-Region 分别解决什么问题？
6. 跨区域复制是否意味着不会丢失数据？
7. 如果数据库已经恢复，但 KMS Key 不可用，系统是否真正恢复？
8. 如果生产账户遭到勒索攻击，灾备区域的数据是否仍然可信？
9. 如何防止错误删除操作被同步复制到灾备区域？
10. 如何证明成本下降不是以牺牲系统可靠性为代价？
11. 如何防止集中治理平台成为所有研发团队的交付瓶颈？
12. 哪些安全控制必须强制执行，哪些只需要检测和告警？

这些问题将直接影响后续架构决策。

## **2.2 明确需要防御的故障类型**

企业云安全与灾难恢复必须区分不同的故障域（Failure Domain）。

| 故障域               | 示例            | 需要解决的问题 |
| ----------------- | ------------- | ------- |
| Instance          | EC2 实例故障      | 实例替换    |
| Availability Zone | 单个 AZ 不可用     | 区域内高可用  |
| Region            | 整个 Region 不可用 | 跨区域灾备   |
| AWS Account       | 管理员凭证泄露       | 账户隔离    |
| Identity          | 企业身份系统不可用     | 紧急访问    |
| Data              | 数据误删除或损坏      | 历史恢复点   |
| Deployment        | 错误版本部署        | 回滚与隔离发布 |
| Governance        | 集中管理账户被攻陷     | 治理控制面保护 |

这里有一个非常重要的架构原则：

**地理隔离、账户隔离、身份隔离和时间隔离是四种不同的保护机制。**

跨 Region 复制解决的是地理故障。

跨 Account 备份解决的是部分权限和账户故障。

不可变备份解决的是备份被删除或修改的问题。

Point-in-Time Recovery 解决的是恢复到历史正确状态的问题。

它们不能相互替代。

## **2.3 明确 RPO 和 RTO 的业务语义**

假设某个系统的 RPO 为 5 分钟。

这并不意味着业务一定能够接受最近五分钟内所有已确认交易的丢失。

例如：

- 医疗设备遥测数据可以从设备重新发送。
- 医疗分析任务可以重新执行。
- 已经确认的关键医疗操作可能不允许永久丢失。
- 已经执行的外部操作不能因为数据库回滚而重复执行。

因此，需要区分：

| 数据类型    | 恢复要求         |
| ------- | ------------ |
| 可重新生成数据 | 可以重新计算       |
| 可重新发送事件 | 通过 Replay 恢复 |
| 已确认业务交易 | 需要业务级对账与恢复   |
| 审计记录    | 必须满足独立的完整性要求 |
| 缓存数据    | 可以重建         |

如果业务要求所有已确认写入绝对不能丢失，而技术方案采用异步跨区域复制，那么两者可能存在冲突。

架构师必须明确这种冲突，而不是仅仅宣称数据库支持跨区域复制。

## **2.4 明确安全责任边界**

AWS Shared Responsibility Model 将安全责任分为两个部分。

**Security of the Cloud：** AWS 负责底层数据中心、物理硬件、网络基础设施及相关托管服务基础设施的安全。

**Security in the Cloud：** 企业负责自己的身份权限、数据、应用程序、网络配置以及相应的服务安全配置。

采用托管服务能够减少企业的部分运维责任，但不会消除企业的安全责任。

例如，使用 Amazon RDS 不代表企业不需要管理数据库访问权限、加密、备份策略和数据恢复。

## **2.5 明确治理约束**

本题采用以下设计假设：

- 企业已有集中身份提供商，支持 SAML 和 SCIM。
- 欧洲与北美采用独立的数据驻留策略。
- 不同环境之间必须存在明确的权限边界。
- 研发团队不能自行解除企业强制安全控制。
- 企业允许经过审批、具有有效期的安全例外。
- 不要求所有网络流量都经过同一个集中式网络账户。
- 不要求所有业务系统采用 Active-Active 架构。
- 成本优化不得降低已经约定的安全与可靠性标准。

这些属于本题的参考设计条件，而不是所有 AWS 企业架构都必须采用的规则。

# **第三阶段：知识点与能力达标标准**

## **3.1 必须掌握的 AWS 知识体系**

| 知识点                    | 基础掌握                        | Solution Architect 达标要求           |
| ---------------------- | --------------------------- | --------------------------------- |
| AWS Organizations      | 知道可以管理多个账户                  | 能设计组织层级、OU、账户隔离及治理边界              |
| AWS Control Tower      | 知道可以创建 Landing Zone         | 能解释账户交付、控制机制、治理漂移及限制              |
| SCP                    | 知道可以限制权限                    | 能推导多层 SCP 与 IAM 的有效权限             |
| IAM                    | 知道 User、Role、Policy         | 能分析跨账户访问、权限边界及显式拒绝                |
| IAM Identity Center    | 知道支持 SSO                    | 能设计集中身份、Permission Set 和紧急访问      |
| AWS KMS                | 知道可以加密数据                    | 能解释 Key Policy、跨账户访问和跨区域密钥        |
| CloudTrail             | 知道可以记录 API 操作               | 能设计组织级审计及防篡改日志体系                  |
| AWS Config             | 知道可以检测资源配置                  | 能区分预防性控制与检测性控制                    |
| GuardDuty              | 知道可以检测威胁                    | 能设计跨账户威胁检测和事件响应                   |
| Security Hub CSPM      | 知道可以集中安全发现                  | 能设计 Finding 聚合、分级和修复流程            |
| Amazon Macie           | 知道可以发现敏感数据                  | 能解释敏感数据发现的覆盖范围与局限                 |
| AWS Backup             | 知道可以备份资源                    | 能设计跨账户备份、不可变保护及恢复验证               |
| Transit Gateway        | 知道可以连接 VPC                  | 能设计路由隔离、集中检查及故障边界                 |
| AWS PrivateLink        | 知道可以私有访问服务                  | 能比较 PrivateLink、VPC Peering 和 TGW |
| Route 53 / ARC         | 知道支持流量切换                    | 能设计区域故障切换及防止错误切换                  |
| Aurora Global Database | 知道支持跨区域复制                   | 能解释复制延迟、Promotion 和数据一致性          |
| S3 Replication         | 知道支持跨区域复制                   | 能解释异步复制、删除行为及历史版本保护               |
| DynamoDB Global Tables | 知道支持多区域访问                   | 能分析一致性模式、冲突及区域限制                  |
| Cost Explorer          | 知道可以查看成本                    | 能解释成本趋势及优化机会                      |
| AWS Budgets            | 知道可以设置预算                    | 能区分成本告警与强制成本上限                    |
| CUR 2.0                | 知道可以导出账单                    | 能构建企业级成本分摊与 Unit Economics        |
| Savings Plans          | 知道可以获得折扣                    | 能评估承诺风险、覆盖率及利用率                   |
| Infrastructure as Code | 知道 Terraform、CloudFormation | 能设计跨账户自动化交付及治理漂移管理                |

## **3.2 必须能够独立完成的架构推导**

学习完成之后，你不仅应该能够解释上述服务，还必须具备以下能力。

### **权限推导能力**

给定一个 IAM Role、Identity Policy、Resource Policy、Permissions Boundary 和 SCP，能够判断某个 API 操作是否允许，并解释原因。

### **故障分析能力**

给定一个跨区域业务架构，能够逐一识别数据库、消息系统、身份、密钥、DNS、镜像仓库和网络依赖的故障边界。

### **容量推导能力**

根据每日数据量、复制延迟、备份保留周期及恢复吞吐量，计算灾备和备份基础设施的最低容量要求。

### **成本分析能力**

能够将 AWS 账单分解为计算、存储、网络、数据库、安全和运维成本，并判断优化方案是否真正降低单位业务成本。

### **安全治理能力**

能够区分：

- Preventive Control：预防性控制。
- Detective Control：检测性控制。
- Proactive Control：部署前的主动检查。
- Corrective Control：纠正性控制。

### **架构答辩能力**

能够解释为什么不采用单账户架构、为什么不对所有系统使用 Active-Active，以及为什么跨区域复制不能替代不可变备份。

# **第四阶段：架构设计与技术选型**

## **4.1 企业级 AWS 总体架构**

整个企业云架构可以划分为六个相互关联的治理平面（Governance Planes）。

| 治理平面               | 核心职责           | 主要 AWS 服务                                            |
| ------------------ | -------------- | ---------------------------------------------------- |
| Organization Plane | 账户组织、资源隔离、治理基线 | Organizations、Control Tower                          |
| Identity Plane     | 身份认证、权限授权、访问审计 | IAM、IAM Identity Center                              |
| Security Plane     | 安全检测、合规、事件响应   | GuardDuty、Security Hub CSPM、Config、Macie             |
| Network Plane      | 网络连接、流量隔离、安全检查 | Transit Gateway、PrivateLink、Network Firewall         |
| Resilience Plane   | 高可用、灾备、备份与恢复   | AWS Backup、Aurora Global Database、Route 53、ARC       |
| FinOps Plane       | 成本归属、预算、资源优化   | Cost Explorer、Budgets、Data Exports、Compute Optimizer |

总体逻辑架构如下：

```plaintext
Enterprise Identity Provider
             |
     IAM Identity Center
             |
     AWS Organizations
             |
     AWS Control Tower
             |
             +-- Security Governance
             |     +-- Security Tooling
             |     +-- Log Archive
             |
             +-- Infrastructure
             |     +-- Network
             |     +-- Shared Services
             |     +-- Backup
             |
             +-- EU Workloads
             |     +-- Production
             |     +-- Non-Production
             |
             +-- US Workloads
             |     +-- Production
             |     +-- Non-Production
             |
             +-- Sandbox
             |
             +-- Quarantine
```

这里最重要的设计不是使用了多少 AWS 服务，而是建立了不同职责之间的安全边界。

生产业务账户不能管理企业安全账户。

安全审计人员不应该天然拥有修改生产数据库的权限。

网络管理员不应该天然拥有解密医疗数据的权限。

成本治理人员也不需要拥有生产环境管理员权限。

这体现了 Separation of Duties（职责分离）原则。

## **4.2 AWS Organizations 与多账户架构**

### **4.2.1 为什么需要多个 AWS Account？**

初级架构设计通常使用一个 AWS Account，然后通过不同 VPC、IAM Role 和 Tag 区分不同业务。

这种方案对于小型系统可能足够。

但当企业发展到几十个团队和上百个业务系统时，单账户架构会产生严重问题。

假设生产环境、测试环境和开发环境都在同一个账户。

某个研发人员由于工作需要拥有 EC2、S3、Lambda 和 IAM 的广泛操作权限。

即使资源使用不同 Tag，如果权限策略存在遗漏，他仍可能：

- 修改生产资源。
- 删除生产数据。
- 创建具有更高权限的 IAM Role。
- 消耗其他团队共享的 Service Quota。
- 影响整个账户的安全状态。

AWS Account 提供比单纯使用 Tag 或 VPC 更强的管理、权限、配额和账单隔离边界。

但是，Account 也不是绝对安全边界。

如果存在过度授权的跨账户 Role、共享身份被攻陷或者 Organizations 管理权限被滥用，攻击仍然可能跨越账户。

### **4.2.2 Account、OU 和 Organization 的区别**

AWS Organizations 具有层级结构。

```plaintext
Organization
    |
    Root
    |
    +-- Organizational Unit A
    |       +-- Account 1
    |       +-- Account 2
    |
    +-- Organizational Unit B
            +-- Account 3
            +-- Account 4
```

| 概念                 | 职责                      |
| ------------------ | ----------------------- |
| Organization       | 企业 AWS 账户的整体管理边界        |
| Root               | Organizations 策略层级的顶层节点 |
| OU                 | 将具有相同治理需求的账户分组          |
| Account            | 实际运行 AWS 资源的账户          |
| Management Account | 管理 Organization 的特殊账户   |
| Member Account     | Organization 中的成员账户     |

需要注意，Organizations Root 与 AWS Account Root User 是完全不同的概念。

OU 本身不运行 EC2、RDS 或 Lambda，也不是一个网络边界。

OU 的主要作用是组织账户并应用治理策略。

### **4.2.3 推荐的 OU 结构**

```plaintext
Organization Root
|
+-- Security OU
|   +-- Security Tooling Account
|   +-- Log Archive Account
|
+-- Infrastructure OU
|   +-- Network Account
|   +-- Shared Services Account
|   +-- Backup Account
|
+-- Workloads EU OU
|   +-- Production OU
|   |   +-- Medical Exchange Prod
|   |   +-- Device Platform Prod
|   |
|   +-- Non-Production OU
|       +-- Medical Exchange Dev
|       +-- Device Platform Test
|
+-- Workloads US OU
|   +-- Production OU
|   +-- Non-Production OU
|
+-- Sandbox OU
|
+-- Policy Staging OU
|
+-- Quarantine OU
```

Management Account 位于 Organization Root 下，不放入业务 OU，也不部署常规业务资源。

### **4.2.4 为什么不完全按照研发团队划分 OU？**

假设 Team A 负责两个产品：

- 医疗数据交换平台。
- 内部数据分析平台。

两个产品的安全和合规要求不同。

如果仅按照 Team A 创建 OU，那么可能难以为两个产品制定不同的治理策略。

因此，本题采用以下原则：

- OU 根据治理策略和风险等级划分。
- Account 根据产品、环境、数据边界和故障隔离需求划分。
- Tag 根据成本中心、资源所有者和业务用途进行标识。

OU 不应该只是企业组织架构图在 AWS 中的复制。

### **4.2.5 Management Account 的特殊风险**

Management Account 是整个 AWS Organization 的重要控制面。

一个非常容易出现在面试中的问题是：

> 如果我在 Organization Root 上配置一个 SCP，能否限制 Management Account 中的管理员？

答案是不能。

SCP 不限制 Management Account 中的 IAM Principal。

因此，Management Account 需要额外保护：

- 不运行普通业务系统。
- 严格限制日常访问人员。
- 保护 Root User，使用 MFA。
- 不创建 Root User Access Key。
- 将日常安全服务管理委派给 Delegated Administrator。
- 对组织结构、策略和账户生命周期变更进行审计。
- 对高风险管理操作实施独立审批。

Delegated Administrator 可以减少 Management Account 的日常使用频率，但并不意味着所有 Organizations 管理权限都能够委派。

## **4.3 AWS Control Tower 与 Landing Zone**

### **4.3.1 什么是 Landing Zone？**

Landing Zone 是企业在 AWS 上建立的标准化云基础环境。

它不是一个具体的业务系统，也不是一个 VPC。

它通常包括：

- 多账户组织结构。
- 集中身份访问。
- 安全与日志账户。
- 标准安全控制。
- 账户交付流程。
- 审计与配置监控。
- 网络及基础设施基线。

可以将 Landing Zone 理解为所有业务系统进入 AWS 之前必须具备的企业级基础设施和治理环境。

### **4.3.2 AWS Control Tower 解决什么问题？**

如果不使用 Control Tower，企业仍然可以通过 Organizations、CloudFormation、IAM、Config 和其他服务自行构建 Landing Zone。

但是企业需要自行处理大量集成和生命周期管理工作。

AWS Control Tower 提供标准化的 Landing Zone 建设及账户治理能力。

| 能力                 | 作用             |
| ------------------ | -------------- |
| Landing Zone       | 建立基础治理环境       |
| Account Factory    | 标准化创建和配置账户     |
| Controls           | 应用治理控制         |
| Account Enrollment | 将符合条件的已有账户纳入治理 |
| Drift Detection    | 识别部分治理配置偏离     |

Control Tower 并不会自动完成企业所有安全治理工作。

例如，应用程序漏洞管理、医疗数据分类、业务灾难恢复和成本分摊模型，仍然需要企业自行设计。

### **4.3.3 新账户交付流程**

假设某个团队需要创建一个新的欧洲生产账户。

参考流程如下：

```plaintext
Team submits account request
             |
             v
Validate business ownership
             |
             v
Validate environment and data classification
             |
             v
Approval workflow
             |
             v
Control Tower Account Factory
             |
             v
Account baseline provisioning
             |
             +-- OU assignment
             +-- IAM permission sets
             +-- Security services
             +-- Logging configuration
             +-- Network configuration
             +-- Backup policy
             +-- Cost allocation metadata
             |
             v
Automated compliance verification
             |
             v
Account delivered to workload team
```

账户交付成功不应该仅仅表示 AWS Account 已经创建。

必须满足所有安全基线并通过自动化验证后，才能交付给研发团队。

### **4.3.4 账户交付容量分析**

当前账户数量为 80，未来预计达到 200。

三年需要增加：

\\[ 200-80=120 \\]

平均每月新增：

\\[ 120/36\approx3.33 \\]

因此，平均账户创建需求并不高。

真正的挑战是：

- 大量账户的配置一致性。
- 账户生命周期管理。
- 批量安全策略更新。
- 安全例外管理。
- Governance Drift。
- 企业收购或业务迁移时的突发账户创建需求。

所以，本题不需要建设复杂的高吞吐账户创建平台。

优先采用标准化 Account Factory，并结合 Infrastructure as Code 实现企业特定配置即可。

## **4.4 IAM、Identity Center 与权限治理**

### **4.4.1 长期凭证为什么危险？**

传统方式是为每个研发人员创建 IAM User，并分配 Access Key。

这些凭证可能被保存在：

- 开发人员电脑。
- CI/CD 配置。
- 本地 AWS Credentials 文件。
- Git Repository。
- 应用程序配置文件。

一旦泄露，凭证可能在很长时间内保持有效。

相比之下，IAM Role 配合 AWS STS 可以提供 Temporary Security Credentials。

临时凭证具有明确的过期时间，能够减少长期凭证泄露产生的持续风险。

但是临时凭证在有效期内仍然可以被滥用，因此不能替代最小权限和安全监控。

### **4.4.2 人员身份与工作负载身份**

必须区分两种身份。

| 身份类型           | 推荐机制                        |
| -------------- | --------------------------- |
| 研发人员           | IAM Identity Center         |
| 运维人员           | IAM Identity Center         |
| 安全审计人员         | IAM Identity Center         |
| EC2 应用程序       | Instance Profile / IAM Role |
| ECS 应用程序       | ECS Task Role               |
| Lambda 应用程序    | Execution Role              |
| EKS Pod        | EKS Pod Identity 或 IRSA     |
| GitHub Actions | OIDC Federation             |
| 外部 AWS Account | Cross-Account IAM Role      |

IAM Identity Center 主要解决人员访问问题。

不应该让 Lambda、EC2 或其他工作负载使用某个研发人员的 Identity Center Session 作为应用程序运行身份。

### **4.4.3 集中身份认证流程**

```plaintext
Employee
   |
   v
Enterprise Identity Provider
   |
   +-- Authentication
   +-- MFA
   +-- Group membership
   |
   v
IAM Identity Center
   |
   v
Permission Set
   |
   v
IAM Role in target AWS Account
   |
   v
Temporary AWS credentials
```

假设企业身份系统存在以下用户组：

| Group              | Permission Set     | 适用账户           |
| ------------------ | ------------------ | -------------- |
| Developers         | DeveloperAccess    | Dev            |
| Test Engineers     | TestAccess         | Test           |
| Production Support | ProductionReadOnly | Prod           |
| Security Analysts  | SecurityAudit      | 受管账户           |
| Cloud Platform     | PlatformOperations | Infrastructure |
| Finance            | BillingReadOnly    | 指定账单管理账户       |

Permission Set 定义人员进入目标账户后可以获得的权限配置。

同一个人员可以在不同账户拥有不同权限。

例如，某位 Senior Software Engineer 在开发账户拥有部署权限，但在生产账户只有日志查询权限。

### **4.4.4 IAM Policy 的不同类型**

| Policy 类型             | 作用                            |
| --------------------- | ----------------------------- |
| Identity-based Policy | 为 IAM User 或 Role 授予权限        |
| Resource-based Policy | 定义哪些 Principal 可以访问资源         |
| Permissions Boundary  | 限制 IAM 身份可以获得的最大权限            |
| Session Policy        | 进一步限制临时会话权限                   |
| SCP                   | 限制成员账户中 Principal 可获得的权限      |
| RCP                   | 限制受支持资源可被授予的最大访问权限            |
| Trust Policy          | 定义哪些 Principal 可以 Assume Role |

这些策略并不是相互独立地工作。

AWS 在授权时需要综合考虑适用策略、请求上下文、Principal 类型以及资源所在账户。

### **4.4.5 IAM 权限推导**

假设某个生产环境 IAM Role 具有以下 Identity Policy：

```plaintext
Allow: s3:*
```

但该账户所属 OU 的 SCP 包含：

```plaintext
Deny: s3:DeleteBucket
```

则结果为：

| 操作              | Identity Policy | SCP           | 最终结果 |
| --------------- | --------------- | ------------- | ---- |
| s3:GetObject    | Allow           | 未阻止           | 可能允许 |
| s3:PutObject    | Allow           | 未阻止           | 可能允许 |
| s3:DeleteBucket | Allow           | Explicit Deny | 拒绝   |

之所以前两项使用“可能允许”，是因为实际授权还可能受到 Bucket Policy、KMS Key Policy、Permissions Boundary、Session Policy 等控制。

第三项则明确拒绝，因为适用的 Explicit Deny 优先于 Allow。

### **4.4.6 SCP 不授予权限**

这是非常常见的 AWS 架构面试问题。

假设 SCP 包含：

```plaintext
Allow: ec2:RunInstances
```

而用户的 IAM Policy 没有授予任何 EC2 权限。

该用户能否创建 EC2？

不能。

SCP 定义的是权限上限，而不是权限来源。

可以用以下简化模型理解常规身份授权：

\\[ EffectivePermission = IdentityPermission \cap GovernanceBoundary \\]

其中 Governance Boundary 可能包括 SCP、Permissions Boundary 和 Session Policy。

但这不是所有 AWS 授权场景的完整数学公式。

Resource-based Policy 直接向某些 Principal 或 Role Session 授权时，评估规则存在特殊情况。跨账户访问、KMS 和其他服务也具有额外的授权要求。

面试中应该先解释简化模型，再说明其适用边界。

### **4.4.7 SCP 的继承机制**

假设组织结构如下：

```plaintext
Root
 |
 +-- Production OU
      |
      +-- Medical OU
           |
           +-- Account A
```

对于使用 Allow-list 策略的设计，某项权限必须在从 Root 到 Account 的各层有效 SCP 权限范围内。

如果任何适用层级明确 Deny 某项操作，该操作就不能通过普通成员账户身份执行。

这意味着：

在 Medical OU 增加一个 Allow，并不能覆盖 Production OU 中已有的 Explicit Deny。

同时，SCP 不限制 Service-linked Role，这也是设计组织级控制时需要考虑的边界。

### **4.4.8 跨账户访问**

假设 Security Tooling Account 需要访问 Production Account 的安全审计信息。

推荐使用 Cross-Account Role。

```plaintext
Security Tooling Account
        |
        | sts:AssumeRole
        v
Production Account
        |
        +-- SecurityAuditRole
                |
                +-- Read security configuration
                +-- Read approved audit metadata
```

典型跨账户 AssumeRole 需要满足：

1. 调用者具有相应的 `sts:AssumeRole` 权限。
2. 目标 Role 的 Trust Policy 信任调用者。
3. 调用未被适用的 SCP 或其他控制拒绝。
4. 调用满足 Trust Policy 中的条件。

AssumeRole 成功后，调用者获得的是目标 Role 的临时凭证，而不是永久继承目标账户的所有权限。

### **4.4.9 权限提升风险**

假设一个 Developer Role 没有直接访问生产数据的权限。

但是它可以：

- 创建 IAM Role。
- 为 Role 附加任意 IAM Policy。
- 使用 `iam:PassRole`。
- 创建 Lambda Function。

如果缺乏限制，该研发人员可能通过创建具有高权限的 Lambda Execution Role，间接执行自己原本无权执行的操作。

这属于 Privilege Escalation（权限提升）风险。

因此，最小权限不仅要检查用户能否直接读取数据，还必须检查其是否能够创建、修改或传递具有更高权限的身份。

关键控制包括：

- 限制 `iam:PassRole` 的目标 Role。
- 对研发人员创建的 Role 强制应用 Permissions Boundary。
- 防止修改或删除指定的 Permissions Boundary。
- 限制修改关键 Role 的 Trust Policy。
- 审计 IAM Policy 和 Role 变更。

### **4.4.10 Break-glass 紧急访问**

如果企业 Identity Provider 或 IAM Identity Center 不可用，正常的集中登录流程可能失败。

企业需要预先建立独立的紧急访问机制。

Break-glass Access 应具有以下特点：

- 与常规身份访问路径适度隔离。
- 凭证安全保管。
- 强制 MFA。
- 严格限制使用人员。
- 使用时立即告警。
- 使用后进行审计及凭证轮换。
- 定期验证其有效性。

紧急访问不能依赖发生故障的同一个身份系统。

同时，Break-glass 也不能成为研发人员绕过正常权限审批的常规方式。

## **4.5 企业级安全控制体系**

### **4.5.1 四类安全控制**

假设企业禁止未经审批的 S3 Bucket 公开访问。

可以通过不同类型的控制解决这个问题。

| 控制类型       | 实现方式                              | 特点        |
| ---------- | --------------------------------- | --------- |
| Preventive | S3 Block Public Access、适用的 SCP    | 阻止违规操作    |
| Detective  | AWS Config、Security Hub CSPM      | 发现违规状态    |
| Proactive  | 部署前的 IaC 检查、Control Tower 主动控制    | 在资源创建前验证  |
| Corrective | EventBridge、Lambda、SSM Automation | 修复已经存在的问题 |

仅仅依靠 Detective Control 并不意味着风险被消除。

假设 S3 Bucket 已经公开暴露了五分钟，AWS Config 随后才检测到问题。

即使系统自动修复了 Bucket 配置，数据仍可能在这五分钟内被访问。

因此，对于严重且可以明确禁止的风险，应优先考虑 Preventive Control。

### **4.5.2 Region Restriction**

企业要求欧洲医疗数据只存储在批准的欧洲 Region。

可以通过 SCP 和其他控制限制未经批准的区域操作。

但是，Region Restriction 并不等同于完整的数据驻留控制。

原因包括：

- 部分 AWS 服务具有 Global Endpoint。
- 某些服务的控制面与数据面位于不同区域。
- 跨区域复制需要独立配置。
- 应用程序可能主动向外部服务发送数据。
- 日志、Snapshot、Backup 和数据导出可能形成额外的数据副本。

因此，数据驻留需要结合以下层次共同实现：

| 层次           | 控制措施                                |
| ------------ | ----------------------------------- |
| Organization | Region Restriction                  |
| Network      | Egress Control                      |
| Storage      | Replication Destination Restriction |
| Backup       | Approved Backup Destination         |
| Identity     | 跨账户与跨区域权限限制                         |
| Application  | 数据分类与传输控制                           |
| Audit        | 数据流向与配置审计                           |

`aws:RequestedRegion` 主要反映请求所使用的服务 Endpoint Region，并不保证该操作的所有影响都局限在该 Region。

这是设计 Region Deny Policy 时必须理解的限制。

### **4.5.3 安全例外管理**

假设某个研发团队确实需要使用一个通常被禁止的 AWS 服务。

企业不应该直接删除整个 OU 的安全限制。

合理流程是：

```plaintext
Exception Request
       |
       v
Business Justification
       |
       v
Security Risk Assessment
       |
       v
Approval
       |
       v
Scoped Exception
       |
       v
Expiration and Review
```

例外必须明确：

- 适用账户。
- 适用资源或 Principal。
- 允许的操作。
- 生效时间。
- 到期时间。
- 补偿性安全措施。
- 责任人。

如果 SCP 本身存在 Explicit Deny，那么单纯增加 IAM Allow 并不能实现例外。

必须在适当的治理策略层级设计受控例外，而不是试图使用 IAM 绕过 SCP。

## **4.6 集中式审计与安全监控**

### **4.6.1 AWS CloudTrail**

CloudTrail 主要记录 AWS API 操作和相关活动。

例如：

- 谁创建了 IAM Role？
- 谁修改了 Security Group？
- 谁删除了某个 S3 Bucket？
- 谁调用了 KMS API？
- 谁修改了 CloudTrail 配置？

CloudTrail 与 CloudWatch Logs 不是同一种服务。

| 服务                 | 主要用途         |
| ------------------ | ------------ |
| CloudTrail         | AWS API 活动审计 |
| CloudWatch Metrics | 系统和服务指标      |
| CloudWatch Logs    | 应用程序及服务日志    |
| VPC Flow Logs      | 网络流量元数据      |
| AWS Config         | 资源配置状态及变化    |

CloudTrail Management Events 主要用于记录控制面操作。

Data Events 可以记录特定资源的数据面活动，例如 S3 Object 操作。

Data Events 可能产生非常大的日志量和额外成本，因此需要根据数据敏感程度和审计要求选择覆盖范围。

### **4.6.2 Organization Trail**

企业不应该完全依赖每个团队自行创建 CloudTrail。

应建立 Organization Trail，将成员账户的相关事件集中发送至 Log Archive Account。

```plaintext
Production Account A
Production Account B
Development Account C
Infrastructure Account D
           |
           v
Organization CloudTrail
           |
           v
Log Archive Account
           |
           +-- S3 Audit Log Bucket
           +-- Dedicated KMS Key
           +-- Retention Policy
           +-- Object Lock
```

工作负载账户管理员不应该拥有删除集中日志的权限。

### **4.6.3 日志防篡改机制**

日志保护需要多个机制共同完成。

| 机制                             | 解决的问题         |
| ------------------------------ | ------------- |
| 独立 Log Archive Account         | 隔离工作负载管理员     |
| S3 Bucket Policy               | 限制读写和删除权限     |
| S3 Versioning                  | 保留对象版本        |
| S3 Object Lock                 | 在指定保留期内保护对象版本 |
| CloudTrail Log File Validation | 检测日志文件完整性问题   |
| 独立 KMS Key                     | 隔离日志加密权限      |

S3 Object Lock 的两种主要模式：

| 模式              | 特点                              |
| --------------- | ------------------------------- |
| Governance Mode | 具有特殊权限的身份可以绕过部分保留限制             |
| Compliance Mode | 保留期内不能通过常规管理员权限删除或缩短受保护对象版本的保留期 |

对于必须满足严格保留要求的审计日志，可以根据合规政策采用 Compliance Mode。

但是，Object Lock 不能保证日志一定可以被读取。

如果加密日志的 KMS Key 被删除或长期禁用，日志对象虽然仍然存在，企业却可能无法解密。

因此，密钥保护也是日志完整性体系的一部分。

### **4.6.4 日志容量计算**

企业每日产生约 500 GB 安全与审计日志。

本题假设该数值为最终写入存储的平均数据量，暂不考虑额外压缩。

每月日志量：

\\[ 500\times30=15,000\ GB \\]

约为 15 TB。

每年日志量：

\\[ 500\times365=182,500\ GB \\]

约为 182.5 TB。

如果要求保留七年：

\\[ 182.5\times7=1,277.5\ TB \\]

即约 1.28 PB。

如果全部保存在 S3 Standard，将产生较大的长期存储成本。

参考分层策略：

| 日志年龄      | 存储方式                          | 主要用途   |
| --------- | ----------------------------- | ------ |
| 0–30 天    | S3 Standard                   | 高频安全调查 |
| 31–180 天  | S3 Standard-IA                | 低频调查   |
| 181–365 天 | S3 Glacier Flexible Retrieval | 历史审计   |
| 1–7 年     | S3 Glacier Deep Archive       | 长期合规保留 |

这只是参考方案。

真正的 Storage Class 选择必须考虑最短存储期限、对象大小、检索费用、恢复时限及实际查询频率。

不能仅仅比较每 GB 存储价格。

### **4.6.5 GuardDuty、Security Hub CSPM 与 AWS Config**

这三个服务经常被混淆。

| 服务                | 核心问题            |
| ----------------- | --------------- |
| GuardDuty         | 是否存在可疑活动或潜在威胁？  |
| Security Hub CSPM | 当前安全状态及安全发现是什么？ |
| AWS Config        | 资源配置是否符合预期？     |

例如：

某个 IAM Role 出现异常 API 调用，GuardDuty 可能产生安全 Finding。

某个 S3 Bucket 不符合安全标准，Security Hub CSPM 可能显示对应安全发现。

某个 Security Group 被修改为允许过度开放的网络访问，AWS Config 可以记录配置变化并根据规则判断合规状态。

它们解决的是相互关联但不同的问题。

### **4.6.6 Delegated Administrator**

企业可以将受支持安全服务的管理职责委派给 Security Tooling Account。

```plaintext
Organizations Management Account
                |
                | Delegation
                v
Security Tooling Account
                |
                +-- GuardDuty administration
                +-- Security Hub CSPM administration
                +-- Config aggregation
                +-- Macie administration
```

这样安全团队不需要每天进入 Management Account。

但不同安全服务具有不同的区域启用、成员账户管理和委派机制。

不能认为配置一次 Delegated Administrator，就自动覆盖所有账户、所有 Region 和所有未来创建的资源。

这些覆盖范围必须通过自动化治理和持续验证保证。

### **4.6.7 Amazon Macie**

Macie 可以帮助发现 Amazon S3 中的敏感数据，例如个人身份信息。

在医疗企业中，可以使用它识别可能包含敏感信息的 S3 对象。

但是 Macie 不是企业所有数据库的通用数据分类工具。

它不会自动扫描所有 RDS 数据库、EBS Volume、应用程序内存和外部 SaaS 系统。

因此，企业的数据分类仍然需要结合应用程序元数据、数据目录和业务分类流程。

## **4.7 安全事件响应架构**

### **4.7.1 从安全发现到事件处置**

```plaintext
GuardDuty / Config / Security Hub CSPM
                    |
                    v
               EventBridge
                    |
                    v
          Security Event Routing
                    |
                    +-- Incident Management
                    +-- Security Operations
                    +-- Evidence Preservation
                    +-- Approved Remediation
```

安全事件响应应包含以下生命周期：

| 阶段                   | 目的          |
| -------------------- | ----------- |
| Detection            | 发现潜在安全问题    |
| Triage               | 判断严重程度与影响范围 |
| Containment          | 限制事件进一步扩大   |
| Investigation        | 分析原因和影响     |
| Eradication          | 清除风险来源      |
| Recovery             | 恢复可信业务状态    |
| Post-Incident Review | 改进控制与流程     |

### **4.7.2 自动化修复的风险**

假设 GuardDuty 发现某个 EC2 实例存在可疑活动。

一种简单的自动化方案是立即终止该 EC2。

但这样可能产生两个问题。

第一，该实例可能承担关键业务，直接终止可能造成服务中断。

第二，终止实例可能破坏安全调查所需要的证据。

因此，应根据事件类型和业务影响选择不同的处置方式。

| 事件        | 参考处置           |
| --------- | -------------- |
| 非生产环境违规配置 | 自动修复           |
| 明确泄露的长期凭证 | 按预授权流程撤销       |
| 可疑生产实例    | 隔离、保存证据、评估业务影响 |
| 关键生产网络异常  | 人工审批或预定义应急流程   |
| 审计日志删除尝试  | 高优先级告警及权限调查    |

自动化的目标不是让所有安全事件都自动执行破坏性操作，而是缩短响应时间并保证处置过程可重复、可审计。

## **4.8 企业级网络架构**

### **4.8.1 VPC 不是完整的安全边界**

VPC 提供逻辑网络隔离。

但是，VPC 本身不能阻止一个拥有足够 IAM 权限的人员调用 AWS API 删除数据库、读取 S3 或修改网络配置。

因此：

- VPC 解决网络访问边界。
- IAM 解决身份与操作权限。
- Account 解决更广泛的管理与资源隔离。
- KMS 解决加密密钥访问控制。

### **4.8.2 VPC Peering 的扩展问题**

假设企业有 80 个 VPC，并且要求所有 VPC 两两直接连接。

需要的连接数量为：

\\[ Connections=\frac{N(N-1)}{2} \\]

当 N = 80：

\\[ 80\times79/2=3,160 \\]

当 N = 200：

\\[ 200\times199/2=19,900 \\]

这是一种典型的 Mesh Network 扩展问题。

实际企业并不一定需要所有 VPC 互联，但这个计算说明了大量点对点连接可能带来的路由和运维复杂度。

### **4.8.3 Transit Gateway**

Transit Gateway 提供 Hub-and-Spoke 网络连接模型。

```plaintext
                Transit Gateway
                /      |      \
               /       |       \
          Prod VPC   Dev VPC   Shared VPC
```

企业可以在 Network Account 创建 Transit Gateway，并通过 AWS RAM 向其他账户共享。

Transit Gateway Route Table 可以用于不同网络域的路由隔离。

例如：

| Route Table     | 允许的主要连接                             |
| --------------- | ----------------------------------- |
| Production      | Production、Approved Shared Services |
| Non-Production  | Dev、Test、Approved Shared Services   |
| Inspection      | 安全检查网络                              |
| Shared Services | 经批准的服务网络                            |

开发环境不应因为连接了同一个 Transit Gateway，就自动获得访问所有生产 VPC 的能力。

### **4.8.4 集中式网络检查**

对于需要统一检查的流量，可以使用独立 Inspection VPC 和 AWS Network Firewall。

```plaintext
Workload VPC
     |
     v
Transit Gateway
     |
     v
Inspection VPC
     |
     v
Network Firewall
     |
     v
Approved Destination
```

设计时必须考虑：

- 正向和返回流量的路由一致性。
- Stateful Firewall 的流量对称性。
- Transit Gateway Appliance Mode。
- 各 AZ 的防火墙部署。
- 防火墙处理容量。
- 跨 AZ 和跨 Region 数据传输成本。
- 集中网络账户的变更风险。

集中式网络检查提高了治理能力，但也可能扩大错误配置的 Blast Radius。

因此，不应将所有流量无条件集中转发。

### **4.8.5 PrivateLink、Peering 与 Transit Gateway**

| 维度         | PrivateLink    | VPC Peering | Transit Gateway  |
| ---------- | -------------- | ----------- | ---------------- |
| 主要用途       | 私有访问指定服务       | 两个 VPC 网络连接 | 大规模网络互联          |
| 是否提供通用网络互通 | 否              | 是           | 是                |
| 是否需要完整网络路由 | 通常不需要          | 需要          | 需要               |
| CIDR 重叠适应性 | 较好             | 不支持重叠       | 重叠网络存在路由限制       |
| 适合场景       | 跨账户 API 服务     | 少量 VPC 连接   | 企业级网络架构          |
| 成本因素       | Endpoint 和数据处理 | 数据传输        | Attachment 和数据处理 |

假设某个团队只需要访问另一个账户提供的内部 API。

这时 PrivateLink 可能比连接两个完整 VPC 更符合最小访问原则。

不能因为 Transit Gateway 功能更强，就认为所有跨账户服务访问都应该使用 Transit Gateway。

### **4.8.6 跨区域网络**

欧洲两个 Region 可以分别部署 Transit Gateway，并根据业务需要建立跨区域连接。

```plaintext
eu-central-1                  eu-west-1

Regional TGW  <------------>  Regional TGW
     |                            |
Primary VPC                   DR VPC
```

需要注意：

- 跨区域连接增加网络延迟。
- 跨区域数据传输产生费用。
- Transit Gateway Peering 需要适当配置路由。
- 灾备区域不能依赖故障区域中的集中 DNS Resolver、Firewall 或其他关键组件。

如果灾备区域的所有外部流量都必须经过主区域的防火墙，那么主区域故障时，灾备系统可能虽然已经启动，却仍然无法对外提供服务。

## **4.9 KMS 与企业级数据加密**

### **4.9.1 Envelope Encryption**

AWS KMS 通常采用 Envelope Encryption 的方式支持大规模数据加密。

基本过程如下：

```plaintext
Plaintext Data
      |
      | Encrypt with Data Key
      v
Encrypted Data

Data Key
      |
      | Protected by KMS Key
      v
Encrypted Data Key
```

实际业务数据使用 Data Key 加密。

Data Key 再由 KMS Key 保护。

存储系统可以保存加密数据及加密后的 Data Key，而不需要将所有大型数据对象直接交给 KMS 执行加密。

### **4.9.2 KMS 权限与 IAM 权限**

假设某个研发人员具有：

```plaintext
s3:GetObject
```

但 S3 Object 使用 SSE-KMS 加密。

该研发人员是否一定能够读取对象？

不一定。

读取加密对象通常还需要满足相关 KMS 解密授权。

因此，S3 数据访问和 KMS 密钥访问可以形成额外的安全边界。

### **4.9.3 Key Administrator 与 Key User**

| 角色                | 职责          |
| ----------------- | ----------- |
| Key Administrator | 管理密钥生命周期与配置 |
| Key User          | 使用密钥执行加密或解密 |
| Security Auditor  | 审计密钥使用和配置   |

企业应该避免让普通应用程序管理员天然拥有删除加密密钥的权限。

尤其需要注意，KMS Key Administrator 如果拥有修改 Key Policy 的广泛权限，也可能通过策略修改获得数据解密能力。

职责分离不能仅依靠角色名称，而必须通过实际授权机制保证。

### **4.9.4 KMS Multi-Region Key**

Multi-Region Key 可以在多个 AWS Region 中提供相关联的密钥材料，使符合条件的加密数据能够在不同区域使用相应的密钥进行解密。

但 Multi-Region Key 并不是一个自动复制所有配置的全局密钥。

不同 Region 的密钥仍然具有各自的：

- Key Policy。
- Grants。
- Alias。
- 启用或禁用状态。
- 区域性资源关联。

同时，具体 AWS 服务是否以及如何使用 Multi-Region Key，必须根据该服务的集成机制判断。

因此，创建 Multi-Region Key 并不意味着灾备区域已经具备完整的数据解密能力。

必须实际验证。

### **4.9.5 密钥灾难恢复**

假设企业完成了以下操作：

- 数据库已经复制到灾备 Region。
- S3 数据已经完成跨区域复制。
- 应用程序已经成功部署。

但是灾备账户中的应用程序 Role 无法使用目标 KMS Key。

最终结果仍然是业务恢复失败。

因此，KMS 可用性和解密授权必须包含在灾难恢复验收中。

## **4.10 高可用与灾难恢复架构**

### **4.10.1 High Availability 与 Disaster Recovery**

High Availability（HA）主要解决系统在常见故障下持续提供服务的问题。

Disaster Recovery（DR）主要解决发生严重灾难后，如何恢复业务的问题。

| 故障场景         | Multi-AZ | Multi-Region | 历史备份        |
| ------------ | -------- | ------------ | ----------- |
| 单实例故障        | 可以解决     | 通常不需要        | 通常不需要       |
| 单 AZ 故障      | 可以解决     | 通常不需要        | 通常不需要       |
| 整个 Region 故障 | 不足       | 可以解决         | 视恢复方案而定     |
| 数据误删除        | 不一定      | 不一定          | 可以提供恢复点     |
| 逻辑数据损坏       | 不一定      | 不一定          | 可以提供恢复点     |
| 生产账户被攻陷      | 不一定      | 不一定          | 需要额外账户及权限隔离 |

一个非常重要的结论：

**Replication 不是 Backup，Backup 也不是 High Availability。**

### **4.10.2 四种经典灾难恢复模式**

#### **Backup and Restore**

平时只维护必要的备份。

发生灾难后，在目标 Region 恢复基础设施和数据。

```plaintext
Primary Region
      |
      v
Backup Storage
      |
      | Disaster
      v
Restore in Recovery Region
```

优点是成本较低。

缺点是恢复时间通常较长，且依赖恢复期间的资源容量、数据恢复速度及部署流程。

适合 Tier 3，以及部分能够满足恢复要求的 Tier 2 系统。

#### **Pilot Light**

灾备 Region 平时运行少量关键组件，例如数据库复制或必要的基础设施。

发生灾难时，再启动完整应用程序。

```plaintext
Primary Region              Recovery Region

Application                 Minimal Infrastructure
Database   -------------->  Data Replica
```

相比 Backup and Restore，可以缩短部分数据恢复和环境准备时间。

但仍然需要扩展应用容量并验证依赖服务。

#### **Warm Standby**

灾备 Region 平时运行一套缩小规模但基本完整的业务系统。

```plaintext
Primary Region              Recovery Region

Application 100%            Application 25%
Database     --------------> Database Replica
Network                      Network
```

发生灾难后，灾备环境扩展至所需容量，并接管业务流量。

适合许多 Tier 0 和 Tier 1 系统，但是否满足目标取决于实际扩容、数据切换和验证时间。

#### **Multi-Region Active-Active**

多个 Region 同时处理业务流量。

```plaintext
               Global Traffic Routing
                   /            \
                  /              \
          Region A                Region B
          Application             Application
          Data Store <----------> Data Store
```

它可以减少部分流量切换和应用启动时间。

但会引入更复杂的问题：

- 多区域写入冲突。
- 数据一致性。
- 全局幂等。
- 跨区域网络分区。
- 数据驻留。
- 双区域运行成本。
- 更复杂的部署和故障诊断。

Active-Active 并不自动意味着 RPO = 0。

### **4.10.3 灾备策略选择**

| 系统等级   | 首选参考模式                           | 选择依据            |
| ------ | -------------------------------- | --------------- |
| Tier 0 | Warm Standby 或 Active-Active     | 极短 RTO，严格数据恢复要求 |
| Tier 1 | Warm Standby                     | 平衡恢复速度与成本       |
| Tier 2 | Pilot Light 或 Backup and Restore | 根据数据规模和恢复速度决定   |
| Tier 3 | Backup and Restore               | 允许较长恢复时间        |

这是初始技术选择，不是最终验收结果。

如果某个 Tier 2 系统拥有 50 TB 数据，而完整恢复需要十几个小时，那么即使其业务等级较低，也可能需要 Pilot Light 或其他预先复制方案。

DR 模式必须通过容量计算和恢复演练决定。

## **4.11 数据库跨区域灾备**

### **4.11.1 Aurora Global Database**

假设企业的核心医疗业务使用 Aurora PostgreSQL。

可以采用 Aurora Global Database 实现跨区域数据库复制。

```plaintext
eu-central-1                     eu-west-1

Aurora Primary Cluster
       |
       | Cross-Region Replication
       v
                                 Aurora Secondary Cluster
```

主区域承担主要写入。

灾备区域维护数据库副本，并可以根据配置承担读取工作。

发生主区域故障时，可以通过相应的 Global Database Failover 机制使灾备区域接管写入。

### **4.11.2 Switchover 与 Failover**

| 操作         | 使用场景           |
| ---------- | -------------- |
| Switchover | 计划内区域切换        |
| Failover   | 主区域发生故障时的非计划切换 |

计划内 Switchover 可以通过协调复制状态实现无数据丢失的切换目标。

非计划 Failover 则可能受到尚未复制的数据影响。

因此，不能因为计划内切换成功，就认为真实灾难场景一定能够达到 RPO。

### **4.11.3 异步复制与数据丢失**

假设主数据库在 10:00:00 成功提交一笔交易，并向客户端返回成功。

该交易尚未复制至灾备 Region。

10:00:01 主 Region 完全不可用。

灾备数据库接管后，可能不存在这笔交易。

这说明：

- 主区域事务提交成功。
- 客户端收到成功响应。
- 灾备区域仍可能缺少该事务。

三者可以同时成立。

如果业务不允许已确认交易永久丢失，就必须增加其他业务恢复机制，或者重新评估数据存储和写入确认模型。

### **4.11.4 复制延迟计算**

假设核心数据库每秒产生 20 MB 的有效复制数据。

复制延迟为 30 秒。

潜在尚未复制的数据量可以粗略估算为：

\\[ 20\times30=600\ MB \\]

如果延迟达到 5 分钟：

\\[ 20\times300=6,000\ MB \\]

约为 6 GB。

这个计算只能用于容量与风险估算。

实际业务 RPO 不能单纯通过字节数量证明，必须验证具体业务记录、事务和提交时间。

### **4.11.5 Split-brain**

假设主 Region 与灾备 Region 之间发生网络分区。

主 Region 的应用程序仍然运行。

灾备 Region 认为主 Region 已经不可用，并开始接受写入。

如果两个区域都能够独立接受相互冲突的写入，就可能出现 Split-brain。

例如，同一医疗业务记录在两个区域分别被修改。

区域恢复连接后，系统可能无法自动确定哪个结果才是正确的。

因此，单写入者灾备架构必须具有明确的 Writer Ownership 和 Fencing 机制。

仅仅修改 DNS 不足以证明旧区域已经停止写入。

应用程序、后台消费者和仍然持有旧连接的客户端，都可能继续尝试访问旧写入端。

### **4.11.6 Failback**

Failover 只是灾难恢复的一部分。

当原主区域恢复后，不能直接将流量切回。

合理流程是：

```plaintext
Original Region Recovered
           |
           v
Validate infrastructure
           |
           v
Re-establish replication
           |
           v
Reconcile business data
           |
           v
Validate recovery readiness
           |
           v
Planned switchover
```

Failback 必须避免：

- 覆盖灾备期间产生的新数据。
- 重新激活过时的消费者。
- 重新发送已经处理的业务事件。
- 在未完成数据同步前切换写入端。

## **4.12 DynamoDB 多区域架构**

DynamoDB Global Tables 可以为适用业务提供跨区域数据访问能力。

需要区分不同的一致性模式。

| 模式                                      | 核心特点                     |
| --------------------------------------- | ------------------------ |
| Multi-Region Eventual Consistency（MREC） | 跨区域异步复制，允许短暂不一致          |
| Multi-Region Strong Consistency（MRSC）   | 在受支持的区域组合及配置下提供多区域强一致性能力 |

对于 MREC，如果两个 Region 同时修改同一个 Item，需要理解其冲突解决机制，而不能假设应用程序的业务更新一定会自动合并。

例如，两个 Region 同时对同一个业务余额进行读、修改、写操作，最终结果不一定等于两个业务操作都正确执行后的结果。

MRSC 可以解决部分跨区域一致性问题，但仍需要考虑：

- 支持的 Region 组合。
- 服务功能限制。
- 写入延迟。
- 并发写入冲突。
- 应用程序事务语义。
- 数据驻留要求。

不能为了追求 RPO = 0，就在不了解业务数据模型的情况下，将所有关系型数据库迁移到 DynamoDB。

数据库选型必须从业务访问模式和一致性要求出发。

## **4.13 S3 跨区域复制与数据保护**

### **4.13.1 Cross-Region Replication**

S3 Cross-Region Replication（CRR）可以将符合复制规则的对象异步复制至另一个 Region。

```plaintext
Primary S3 Bucket
        |
        | Cross-Region Replication
        v
Recovery S3 Bucket
```

S3 Replication 可以结合跨账户目标 Bucket，实现区域与账户的双重隔离。

但需要正确配置：

- Versioning。
- Replication Role。
- Destination Bucket Policy。
- KMS 权限。
- 对象所有权。
- Replication Rule。
- 删除标记复制行为。

### **4.13.2 S3 Replication Time Control**

S3 Replication Time Control 可以为符合条件的新对象复制提供可预测的复制时间目标。

其服务承诺是 99.99% 的符合条件对象在 15 分钟内完成复制。

这并不意味着所有对象都保证在一分钟内完成复制。

因此，如果 Tier 0 系统要求 RPO 不超过一分钟，仅仅启用 S3 RTC 并不足以证明目标成立。

可能需要结合：

- 源数据重放能力。
- 应用程序级持久化确认机制。
- 业务对账。
- 实际复制延迟监控。
- 不同的数据写入架构。

### **4.13.3 删除操作与复制**

假设某个应用程序错误地删除了生产数据。

如果灾备设计只保留数据的最新状态，并且删除或覆盖行为被传播到目标环境，那么灾备副本也可能失去正确数据。

因此，关键数据需要结合：

- S3 Versioning。
- Object Lock。
- 独立备份账户。
- 适当的删除标记复制策略。
- 历史恢复点。

异步复制主要用于保持副本接近最新状态。

历史备份则用于恢复到过去的正确状态。

## **4.14 消息系统与灾难恢复**

数据库能够跨区域恢复，并不代表消息系统能够自动恢复。

假设业务使用 SQS、SNS 和 EventBridge。

这些服务中的许多资源具有区域性。

如果主 Region 完全不可用，灾备 Region 中同名的 SQS Queue 不会自动包含主区域队列中的全部消息。

### **4.14.1 可能出现的问题**

```plaintext
Database transaction committed
             |
             v
Message sent to primary SQS
             |
             v
Primary Region unavailable
```

此时，数据库事务可能已经复制，但 SQS 中尚未消费的消息可能无法在灾备区域获得。

如果业务完全依赖这些消息完成后续操作，就会出现数据已经存在、业务流程却没有继续执行的问题。

### **4.14.2 Transactional Outbox**

可以将业务数据与待发布事件保存在同一个数据库事务中。

```plaintext
Database Transaction
       |
       +-- Business Record
       +-- Outbox Event
```

Outbox Publisher 将事件发布到消息系统。

在灾难恢复时，可以根据可信的 Outbox 记录、消费状态和业务对账结果重新发布尚未完成的事件。

但重新发布可能产生重复消息。

因此，Consumer 必须具备业务级幂等能力。

需要注意，Outbox 也依赖数据库本身的恢复点。

如果业务记录和 Outbox Event 都没有复制成功，它们仍然可能同时丢失。

### **4.14.3 Event Replay**

对于可以重新生成的业务事件，企业可以建立事件归档和 Replay 机制。

例如：

```plaintext
Device Data
     |
     v
Durable Event Archive
     |
     v
Regional Processing Pipeline
```

当灾备区域恢复后，可以从最后一个可信业务检查点重新处理事件。

这能够降低对某个区域内临时消息队列的依赖。

但 Replay 必须处理：

- 重复事件。
- 事件顺序。
- 已执行的外部操作。
- Schema Version。
- 数据恢复时间范围。

## **4.15 DNS、流量切换与应用程序恢复**

### **4.15.1 Route 53 Failover Routing**

Route 53 可以根据配置和健康状态将 DNS 查询导向主区域或灾备区域。

```plaintext
                Route 53
                /      \
               /        \
      Primary Endpoint   DR Endpoint
```

但是 DNS 切换并不是瞬间完成的。

客户端和 Recursive DNS Resolver 可能缓存之前的 DNS 结果。

已经建立的 TCP 连接也不会因为 DNS 记录改变而自动迁移。

因此，DNS TTL 只是影响恢复时间的因素之一。

### **4.15.2 Health Check 不能只检查 HTTP 200**

假设灾备应用程序提供 `/health` Endpoint。

该 Endpoint 返回 HTTP 200。

但是：

- 数据库仍然处于只读状态。
- KMS 解密权限尚未配置。
- 消息消费者尚未启动。
- Secrets Manager 中缺少数据库凭证。

这时系统实际上并不具备业务接管能力。

因此，需要区分：

| 检查类型                    | 目的           |
| ----------------------- | ------------ |
| Liveness                | 进程是否存活       |
| Readiness               | 实例是否能够接受流量   |
| Dependency Health       | 关键依赖是否可用     |
| Business Synthetic Test | 关键业务流程是否能够完成 |
| DR Readiness            | 区域是否具备接管条件   |

### **4.15.3 Application Recovery Controller**

Amazon Application Recovery Controller（ARC）可以为适用架构提供更受控的流量恢复能力。

对于关键系统，可以结合 Routing Control 和 Safety Rule 等机制，降低错误切换或不符合安全条件的流量变更风险。

但 ARC 不会替代数据库 Promotion、数据对账或应用程序恢复。

它主要帮助控制流量恢复相关操作。

### **4.15.4 区域切换顺序**

对于单写入者数据库架构，参考顺序为：

```plaintext
Detect regional failure
          |
          v
Declare disaster
          |
          v
Establish writer fencing
          |
          v
Promote recovery database
          |
          v
Validate KMS and secrets
          |
          v
Scale recovery applications
          |
          v
Run business synthetic tests
          |
          v
Switch external traffic
          |
          v
Reconcile business data
```

其中部分步骤可以并行执行。

但不能为了缩短 RTO，在灾备数据库尚未具备正确写入能力时提前切换全部业务流量。

## **4.16 跨账户不可变备份体系**

### **4.16.1 为什么跨区域备份还不够？**

假设企业将生产数据库备份复制到另一个 Region。

但备份仍然由同一个生产账户管理。

如果攻击者获得该账户的广泛管理员权限，就可能同时影响：

- 主区域资源。
- 灾备区域资源。
- 备份配置。
- 加密密钥。
- 备份删除权限。

因此，Region Isolation 无法替代 Account Isolation。

### **4.16.2 独立 Backup Account**

```plaintext
Production Account
       |
       +-- Primary Region Backup
       |
       | Cross-Account Copy
       v
Backup Account
       |
       +-- Protected Backup Vault
       |
       +-- Approved Recovery Region
```

企业可以通过 AWS Backup 及受支持资源的跨账户、跨区域复制能力建立集中备份体系。

但不同资源类型对跨账户复制、跨区域复制、加密和恢复的支持存在差异。

必须逐项验证，而不是假设 AWS Backup 对所有资源提供完全相同的能力。

### **4.16.3 AWS Backup Vault Lock**

Backup Vault Lock 可以为备份保留策略提供额外保护。

| 模式              | 特点                           |
| --------------- | ---------------------------- |
| Governance Mode | 具有适当权限的身份可以管理锁定配置            |
| Compliance Mode | 配置完成并经过适用宽限期后，锁定配置不能被常规管理员解除 |

对于需要抵御生产账户管理员误操作或恶意删除的关键备份，可以采用经过验证的不可变备份策略。

还可以评估 AWS Backup Logically Air-Gapped Vault，以进一步加强受支持备份资源的隔离和恢复能力。

但无论采用哪一种方案，都必须验证恢复权限、加密机制和实际恢复流程。

### **4.16.4 备份与恢复的不同权限**

生产账户应该能够根据策略创建备份或将备份复制到指定目标。

但不应该拥有任意删除目标备份的权限。

Backup Operator 应该具有必要的备份管理权限。

Recovery Operator 应该具有受控恢复权限。

这些职责不一定由同一个 Role 承担。

### **4.16.5 恢复吞吐量计算**

假设需要恢复 20 TB 核心数据库数据。

假设有效恢复吞吐量为 500 MB/s。

采用十进制单位：

\\[ 20TB=20,000,000MB \\]

恢复时间：

\\[ 20,000,000/500=40,000s \\]

约为：

\\[ 40,000/3600\approx11.1h \\]

这还没有包括：

- 基础设施创建。
- 数据库启动。
- 日志重放。
- 索引和缓存预热。
- 应用程序部署。
- 业务验证。
- 流量切换。

如果业务 RTO 为 30 分钟，那么依赖完整恢复 20 TB 数据的 Backup and Restore 方案明显不适合这个假设场景。

如果希望在 30 分钟内完成纯数据恢复，最低平均吞吐量约为：

\\[ 20,000,000/1,800\approx11,111MB/s \\]

即约 11.1 GB/s。

这说明对于严格 RTO 和大数据量系统，预先复制数据、Warm Standby 或其他快速恢复机制通常更合理。

## **4.17 灾难恢复容量规划**

### **4.17.1 Warm Standby 应用容量**

假设某个 Tier 0 系统具有以下负载：

| 指标                 | 数值         |
| ------------------ | ---------- |
| 峰值业务流量             | 12,000 RPS |
| 单个 ECS Task 安全处理能力 | 400 RPS    |
| 主区域运行 Task 数量      | 36         |
| 灾备区域常驻 Task 数量     | 12         |
| 灾备区域目标 Task 数量     | 36         |

单纯从请求处理能力计算：

\\[ 12,000/400=30 \\]

至少需要 30 个 Task。

配置 36 个 Task，相对于最低需求提供：

\\[ (36-30)/30=20\\% \\]

的额外容量。

灾备区域需要新增：

\\[ 36-12=24 \\]

个 Task。

假设演练测得整个扩容过程需要六分钟，则扩容本身已经消耗 15 分钟 RTO 的 40%。

不能仅仅因为 ECS 支持 Auto Scaling，就认为灾备容量可以立即获得。

还必须验证：

- Fargate 或 EC2 容量。
- Service Quota。
- Subnet IP 地址。
- Container Image 拉取。
- Task 启动时间。
- Load Balancer 注册。
- Health Check。
- 数据库连接池。

### **4.17.2 RTO 时间预算**

假设 Tier 0 系统要求 RTO 不超过 15 分钟。

可以分配以下参考预算：

| 阶段        | 时间预算  |
| --------- | ----- |
| 故障检测与确认   | 2 分钟  |
| 灾难声明与写入隔离 | 1 分钟  |
| 数据库接管     | 3 分钟  |
| 应用程序扩容    | 6 分钟  |
| 业务验证      | 2 分钟  |
| 流量切换及恢复确认 | 1 分钟  |
| 总计        | 15 分钟 |

这是串行预算模型。

如果数据库接管和应用扩容可以并行执行，则实际关键路径可能更短。

架构师需要分析 Critical Path，而不是简单将所有操作时间相加。

同时，这些数字是设计目标，不是 AWS 对相关操作时间的保证。

### **4.17.3 跨区域复制带宽**

假设每日新增业务数据为 2 TB。

平均数据产生速率：

\\[ 2,000,000MB/86,400s\approx23.15MB/s \\]

转换为网络带宽：

\\[ 23.15\times8\approx185.2Mbps \\]

如果业务峰值达到平均值的五倍：

\\[ 185.2\times5\approx926Mbps \\]

再预留 30% 容量：

\\[ 926\times1.3\approx1,204Mbps \\]

约为 1.2 Gbps 的有效传输能力需求。

这属于逻辑数据复制容量估算，并不意味着企业必须购买一条 1.2 Gbps 的专线。

AWS 托管服务可能使用其内部复制机制。

真正需要验证的是：

- 复制机制的实际吞吐能力。
- 数据积压增长速度。
- 复制延迟。
- 服务配额。
- 恢复期间的追赶能力。

### **4.17.4 复制积压恢复**

假设跨区域复制暂停 30 分钟。

数据持续以 100 MB/s 产生。

积压数据：

\\[ 100\times1,800=180,000MB \\]

即 180 GB。

复制恢复后，最大复制吞吐量为 250 MB/s。

由于新数据仍以 100 MB/s 产生，因此用于消化历史积压的净吞吐量为：

\\[ 250-100=150MB/s \\]

清除积压所需时间：

\\[ 180,000/150=1,200s \\]

即 20 分钟。

这说明复制系统恢复连接，并不代表立即恢复到符合 RPO 的状态。

还需要等待积压被消化。

## **4.18 企业级 FinOps 架构**

### **4.18.1 FinOps 不只是降低 AWS 账单**

FinOps 的核心是将云成本与业务价值、工程决策和责任归属联系起来。

企业需要回答：

- 哪个产品消耗了多少云资源？
- 哪个团队负责这些资源？
- 成本增长是否来自业务增长？
- 哪些资源产生了业务价值？
- 哪些资源属于浪费？
- 成本优化是否影响可靠性？

如果业务量增长 100%，AWS 成本增长 30%，那么总成本虽然增加，但单位业务成本可能显著下降。

因此，不能只关注总账单。

### **4.18.2 成本数据架构**

```plaintext
AWS Organizations Accounts
             |
             v
Consolidated Billing
             |
             v
AWS Data Exports / CUR 2.0
             |
             v
Central S3 Billing Data
             |
             v
Glue Data Catalog
             |
             v
Amazon Athena
             |
             v
FinOps Reporting
```

企业可以使用 AWS Data Exports 导出 CUR 2.0 数据，并结合 S3、Glue、Athena 进行细粒度成本分析。

Cost Explorer 适合快速查看成本趋势。

CUR 2.0 更适合构建复杂的企业成本归属、历史分析和内部成本报表。

### **4.18.3 成本归属模型**

推荐建立以下标准资源标签。

| Tag                | 示例              |
| ------------------ | --------------- |
| Product            | MedicalExchange |
| Environment        | Production      |
| CostCenter         | CC-1042         |
| Owner              | PlatformTeam    |
| DataClassification | Restricted      |
| Criticality        | Tier1           |
| ManagedBy          | Terraform       |

但是，不能假设所有 AWS 成本都能够通过资源 Tag 直接归属。

部分费用来自共享基础设施、数据传输、支持服务或其他不适合直接使用资源标签分摊的项目。

因此，应结合：

- AWS Account。
- Cost Allocation Tag。
- Cost Categories。
- CUR 2.0。
- Shared Cost Allocation Rules。

### **4.18.4 Tag Policy 的局限**

Organizations Tag Policy 可以帮助统一标签名称和值，并对支持的资源和操作实施相关约束。

但它不是一个适用于所有 AWS 资源的强制标签创建机制。

如果要求所有新资源必须携带 CostCenter，可以结合：

- 支持请求标签条件的 IAM/SCP 控制。
- IaC 模板验证。
- CI/CD Policy Check。
- AWS Config 检测。
- 定期资源归属检查。

需要根据不同 AWS 服务的 Tag-on-Create 支持情况设计控制。

### **4.18.5 Showback 与 Chargeback**

| 模型         | 含义               |
| ---------- | ---------------- |
| Showback   | 向团队展示其产生的成本      |
| Chargeback | 将成本实际计入对应团队或产品预算 |

例如，企业 Network Account 每月产生 €30,000 的共享网络成本。

如果 Product A 使用 50% 的可计量网络资源，Product B 使用 30%，Product C 使用 20%，可以按约定规则分摊：

| 产品        | 分摊比例 | 成本      |
| --------- | ---- | ------- |
| Product A | 50%  | €15,000 |
| Product B | 30%  | €9,000  |
| Product C | 20%  | €6,000  |

但并非所有共享成本都适合按照网络流量分摊。

安全平台的固定成本可能更适合按照账户数量、产品风险等级或其他合理规则分配。

成本分摊规则必须透明、稳定并且可以解释。

## **4.19 AWS 成本优化设计**

### **4.19.1 当前成本结构**

本题假设当前每月 €500,000 的成本组成如下：

| 成本类别                    | 月度成本     | 占比   |
| ----------------------- | -------- | ---- |
| Compute                 | €160,000 | 32%  |
| Database                | €110,000 | 22%  |
| Storage                 | €80,000  | 16%  |
| Network                 | €65,000  | 13%  |
| Observability           | €40,000  | 8%   |
| Security and Governance | €25,000  | 5%   |
| Other                   | €20,000  | 4%   |
| 合计                      | €500,000 | 100% |

€0€45K€90K€135K€180KComputeDatabaseStorageNetworkObservabilitySecurityOther

### **4.19.2 成本增长分析**

过去成本为 €350,000，现在为 €500,000。

成本增长率：

\\[ (500,000-350,000)/350,000=42.86\\% \\]

业务量增长率为 15%。

假设过去业务量为 100 个标准业务单位，现在为 115。

过去单位业务成本：

\\[ 350,000/100=3,500 \\]

现在单位业务成本：

\\[ 500,000/115\approx4,347.83 \\]

单位业务成本增长：

\\[ (4,347.83-3,500)/3,500\approx24.22\\% \\]

因此，成本增长不能完全由业务增长解释。

企业需要进一步调查资源利用率、架构变化、服务价格、数据传输以及业务负载结构变化。

### **4.19.3 Right-sizing**

假设某个 EC2 实例具有：

- 16 vCPU。
- 64 GB Memory。
- 平均 CPU 利用率 8%。
- P99 CPU 利用率 20%。
- P99 Memory 利用率 30%。

它可能存在 Right-sizing 机会。

但是不能只根据平均 CPU 利用率直接缩小实例。

还需要检查：

| 指标                 | 原因            |
| ------------------ | ------------- |
| CPU Peak           | 避免峰值期间性能不足    |
| Memory Peak        | 避免 OOM        |
| Network Throughput | 小规格实例可能网络能力不足 |
| EBS Throughput     | 影响磁盘性能        |
| Connection Count   | 影响服务容量        |
| Latency            | 判断业务性能        |
| Scaling Behavior   | 判断缩容后的弹性      |

AWS Compute Optimizer 可以提供资源优化建议，但建议必须结合业务负载验证。

### **4.19.4 Savings Plans 与 Reserved Instances**

| 方式                         | 核心特点                 |
| -------------------------- | -------------------- |
| On-Demand                  | 灵活，无长期使用承诺           |
| Compute Savings Plans      | 对符合条件的计算用量提供较灵活的承诺折扣 |
| EC2 Instance Savings Plans | 对特定实例系列及区域的使用承诺      |
| Reserved Instances         | 根据服务和产品提供特定的预留折扣     |
| Spot Instances             | 利用可中断的闲置容量           |

Savings Plans 本质上是按约定期限承诺每小时一定金额的符合条件计算用量。

它不是对所有 AWS 服务统一打折。

### **4.19.5 Savings Plans 承诺风险**

假设企业购买了每小时 €100 的承诺。

实际符合条件的承诺消耗只有 €70/h。

那么仍然需要承担未使用的承诺金额。

每小时未使用金额：

\\[ 100-70=30 \\]

按照每月 730 小时估算：

\\[ 30\times730=21,900 \\]

即每月约 €21,900 的未利用承诺。

这里的金额是简化的承诺消耗模型，实际账单还取决于适用的折扣价格和用量匹配。

因此，应该先进行 Right-sizing，再根据稳定负载购买适当的长期承诺。

否则可能将原本可以消除的资源浪费锁定为长期成本。

### **4.19.6 NAT Gateway 成本**

NAT Gateway 成本通常包含运行时间和数据处理费用。

假设大量 EC2、ECS 和 Lambda 工作负载通过 NAT Gateway 访问 S3。

可以评估使用 S3 Gateway Endpoint，减少相关 NAT 数据处理。

但是，并不是所有 VPC Endpoint 都免费。

Interface Endpoint 通常具有自己的运行及数据处理成本。

因此，应比较：

\\[ NATCost = HourlyCost+DataProcessingCost \\]

与：

\\[ EndpointCost = EndpointHourlyCost+EndpointDataCost \\]

同时考虑跨 AZ 流量和网络拓扑。

### **4.19.7 跨区域数据传输成本**

假设企业每天需要复制 2 TB 数据。

每月数据量约为：

\\[ 2\times30=60TB \\]

假设教学计算使用 €0.02/GB 的跨区域传输单价：

\\[ 60,000\times0.02=1,200 \\]

即每月约 €1,200 的传输成本。

如果实际需要复制的数据包括数据库日志、对象副本、备份、应用程序日志和其他数据流量，总量可能明显增加。

真实成本必须根据 AWS 服务、源和目标 Region、计费方向及实际价格计算。

本题中的单价仅用于演示计算方法。

### **4.19.8 日志成本优化**

Observability 成本每月达到 €40,000。

可以检查以下问题：

| 问题             | 优化方式           |
| -------------- | -------------- |
| Debug 日志进入生产环境 | 调整日志等级         |
| 重复记录完整请求内容     | 减少冗余字段         |
| 无限制日志保留        | 配置合理 Retention |
| 高频自定义指标        | 控制 Cardinality |
| 全量分布式追踪        | 合理 Sampling    |
| 历史日志频繁扫描       | 分区、归档及查询优化     |

但不能为了降低成本而关闭必须保留的安全审计日志。

业务可观测性日志与合规审计日志应采用不同的保留和优化策略。

### **4.19.9 成本优化目标分解**

目标为每月节省 €100,000。

以下为待验证的教学预算方案。

| 优化项目                       | 预计月度净节省  |
| -------------------------- | -------- |
| Compute Right-sizing       | €25,000  |
| 非生产环境调度                    | €12,000  |
| Savings Plans 优化           | €20,000  |
| Database Right-sizing      | €15,000  |
| Storage Lifecycle          | €10,000  |
| Network Optimization       | €10,000  |
| Observability Optimization | €8,000   |
| 合计                         | €100,000 |

目标成本：

\\[ 500,000-100,000=400,000 \\]

年度潜在节省：

\\[ 100,000\times12=1,200,000 \\]

即 €1.2 million。

这些优化收益必须去除重复计算。

例如，EC2 Right-sizing 已经降低了计算用量，那么 Savings Plans 的收益应该基于优化后的剩余稳定负载重新计算。

另外，如果新建灾备体系增加了 €40,000 的月度成本，那么原本 €100,000 的节省只能产生 €60,000 的净下降。

因此，需要将新增安全与灾备成本纳入最终 FinOps 模型。

# **第五阶段：架构权衡、替代方案与决策**

## **5.1 ADR-001：采用多账户架构**

| 项目          | 内容                                    |
| ----------- | ------------------------------------- |
| Context     | 80 个账户、25 个团队，需要安全和环境隔离               |
| Decision    | 使用 Organizations、Control Tower 和分层 OU |
| Alternative | 单账户、多 VPC、Tag 隔离                      |
| Benefit     | 更明确的权限、配额、账单及故障边界                     |
| Trade-off   | 跨账户权限、网络和运维复杂度增加                      |
| Validation  | 验证账户间未授权访问被拒绝                         |

选择多账户架构的原因不是账户数量越多越安全，而是本题具有明确的产品、环境、地域和治理边界。

如果企业只有一个小型应用程序和三名开发人员，复杂的企业级 OU 体系可能并不合理。

## **5.2 ADR-002：集中身份管理**

| 项目          | 内容                         |
| ----------- | -------------------------- |
| Context     | 人员跨多个账户工作，长期凭证风险较高         |
| Decision    | Identity Center 与企业 IdP 集成 |
| Alternative | 每个账户独立管理 IAM User          |
| Benefit     | 集中身份生命周期、临时凭证、权限一致性        |
| Trade-off   | 对集中身份服务产生依赖                |
| Mitigation  | 独立 Break-glass 机制          |

集中身份管理减少了分散身份治理风险，但同时引入共享依赖。

因此，紧急访问必须纳入整体设计。

## **5.3 ADR-003：独立安全与日志账户**

| 项目          | 内容                                        |
| ----------- | ----------------------------------------- |
| Context     | 生产账户管理员可能删除本地审计证据                         |
| Decision    | 独立 Security Tooling 和 Log Archive Account |
| Alternative | 每个业务账户独立保存日志                              |
| Benefit     | 审计权限隔离、集中安全调查                             |
| Trade-off   | 集中日志平台成为重要安全资产                            |
| Mitigation  | 严格访问控制、区域隔离、不可变保护                         |

## **5.4 ADR-004：分级灾难恢复**

| 项目          | 内容                  |
| ----------- | ------------------- |
| Context     | 120 个系统具有不同 RPO/RTO |
| Decision    | 根据业务等级选择 DR 模式      |
| Alternative | 所有系统 Active-Active  |
| Benefit     | 避免不必要的成本和一致性复杂度     |
| Trade-off   | 需要维护多种恢复模式          |
| Validation  | 每个系统独立通过恢复演练        |

## **5.5 ADR-005：跨账户不可变备份**

| 项目          | 内容                |
| ----------- | ----------------- |
| Context     | Region 故障不是唯一灾难场景 |
| Decision    | 跨账户备份与不可变保留       |
| Alternative | 仅依赖数据库跨区域复制       |
| Benefit     | 抵御部分账户失陷及逻辑数据损坏   |
| Trade-off   | 增加存储、密钥和恢复管理成本    |
| Validation  | 模拟生产账户失陷后的独立恢复    |

## **5.6 ADR-006：集中治理与分布式执行**

企业可以采用两种极端治理模式。

| 维度    | 完全集中式     | 完全分布式    |
| ----- | --------- | -------- |
| 安全一致性 | 较容易统一     | 容易产生差异   |
| 团队自主性 | 较低        | 较高       |
| 交付速度  | 可能受中央团队限制 | 局部交付较快   |
| 运维复杂度 | 集中于平台团队   | 分散于各业务团队 |
| 安全责任  | 容易过度集中    | 容易模糊     |

本题采用 Federated Governance（联邦式治理）。

中央平台团队负责：

- 组织结构。
- 安全基线。
- 账户交付。
- 集中审计。
- 网络标准。
- 备份标准。
- 成本数据平台。

业务团队负责：

- 应用程序设计。
- 工作负载 IAM Role。
- 业务数据正确性。
- 服务 SLO。
- 应用级灾备。
- 自身资源成本优化。

中央平台定义 Guardrails，业务团队在 Guardrails 内自主交付。

# **第六阶段：详细实现方案**

## **6.1 Infrastructure as Code 管理结构**

根据本题要求，不提供可执行脚本，而使用标准 Markdown、目录结构、声明式配置模型和操作流程描述实现。

企业可以采用 Terraform、CloudFormation 或两者结合。

参考基础设施仓库：

```plaintext
enterprise-cloud-platform/
|
+-- organization/
|   +-- organizational-units/
|   +-- service-control-policies/
|   +-- account-baselines/
|
+-- identity/
|   +-- permission-sets/
|   +-- account-assignments/
|   +-- emergency-access/
|
+-- security/
|   +-- cloudtrail/
|   +-- config/
|   +-- guardduty/
|   +-- security-hub/
|   +-- log-archive/
|
+-- networking/
|   +-- transit-gateway/
|   +-- inspection-vpc/
|   +-- shared-services/
|
+-- resilience/
|   +-- backup-policies/
|   +-- backup-vaults/
|   +-- recovery-configuration/
|
+-- finops/
|   +-- cost-categories/
|   +-- budgets/
|   +-- data-exports/
|
+-- environments/
    +-- policy-staging/
    +-- production/
```

重要原则：

不应该让一个 Terraform State 同时管理整个企业的所有账户、网络、身份和业务资源。

否则一次错误的基础设施变更可能产生极大的 Blast Radius。

建议根据治理职责、账户和生命周期划分 State。

同时，State Backend 本身需要加密、权限控制、版本保护及并发变更控制。

## **6.2 账户基线定义**

| 配置项目              | 基线要求                  |
| ----------------- | --------------------- |
| OU                | 根据环境与数据驻留要求分配         |
| Identity          | 配置标准 Permission Set   |
| CloudTrail        | 纳入 Organization Trail |
| AWS Config        | 启用适用区域的资源记录           |
| GuardDuty         | 纳入集中安全管理              |
| Security Hub CSPM | 纳入安全发现管理              |
| Backup            | 应用对应业务等级策略            |
| KMS               | 创建或关联适当密钥             |
| Network           | 按网络域配置连接              |
| Cost              | 注册成本中心和产品归属           |
| Root Access       | 按企业策略保护               |
| Monitoring        | 配置安全及治理告警             |

账户交付系统必须能够检测某项基线配置是否失败。

不能在部分配置失败时仍然将账户标记为 Ready。

## **6.3 SCP 设计目录**

| 策略名称                   | 适用范围          | 目的             |
| ---------------------- | ------------- | -------------- |
| ProtectAuditServices   | 业务 OU         | 防止未经授权关闭审计     |
| RestrictRegionsEU      | EU OU         | 限制未经批准的区域操作    |
| RestrictRegionsUS      | US OU         | 实施北美区域策略       |
| ProtectSecurityRoles   | 业务 OU         | 防止修改关键治理角色     |
| RestrictRootOperations | 适用成员账户        | 限制不必要的 Root 操作 |
| ProtectBackupResources | 适用 OU         | 防止未经授权修改备份保护   |
| RestrictPublicExposure | Production OU | 限制受支持资源的违规公网配置 |
| SandboxRestrictions    | Sandbox OU    | 限制高风险和高成本操作    |

这些是策略职责定义，不是可以直接部署的完整 SCP。

实际实现必须针对 AWS API Action、Resource、Condition Key、服务例外和适用 Principal 进行验证。

## **6.4 SCP 发布流程**

SCP 的影响范围可能覆盖数十个账户。

一个错误的 Deny 可能阻止整个企业正常部署资源。

因此，SCP 应采用分阶段发布。

```plaintext
Policy Design
     |
     v
Peer Review
     |
     v
Static Validation
     |
     v
Policy Staging OU
     |
     v
Representative Workload Tests
     |
     v
Limited Production Rollout
     |
     v
Organization-wide Rollout
```

必须保留：

- 策略版本。
- 变更审批记录。
- 测试结果。
- 受影响账户列表。
- 回滚方案。
- 例外配置。

回滚机制不能依赖已经被该 SCP 阻止的普通业务账户权限。

## **6.5 生产环境限时授权**

IAM Identity Center Permission Set 的会话时长并不等于完整的 Just-in-Time Access 审批机制。

企业还需要建立授权流程。

```plaintext
Production Access Request
           |
           v
Business Justification
           |
           v
Approval
           |
           v
Temporary Assignment
           |
           v
AWS Role Session
           |
           v
Assignment Expiration
           |
           v
Audit Review
```

需要注意，撤销新的账户访问授权不一定会立即终止已经签发的所有 STS Session。

因此，应同时设计：

- 合理的 Session Duration。
- 紧急会话撤销或权限阻断机制。
- 高风险操作审计。
- 自动清理过期授权。

## **6.6 灾备依赖清单**

每个 Tier 0 和 Tier 1 系统都必须维护完整的 DR Dependency Inventory。

| 组件                    | 灾备准备方式      | 验证内容      |
| --------------------- | ----------- | --------- |
| ECS/EKS               | 预部署或 IaC 重建 | 应用可以启动    |
| Aurora                | 跨区域副本       | 可以接管写入    |
| S3                    | CRR 或备份     | 数据可以读取    |
| SQS                   | 预创建与事件重放    | 未完成业务可以恢复 |
| ECR                   | 镜像复制        | 指定镜像版本可用  |
| Secrets Manager       | 区域复制或独立配置   | 凭证有效      |
| KMS                   | 区域密钥及授权     | 数据能够解密    |
| ACM                   | 目标区域证书      | TLS 正常    |
| Route 53              | 预配置路由       | 可以切换流量    |
| VPC                   | 独立区域网络      | 网络连接正常    |
| Monitoring            | 区域监控        | 可以观察恢复状态  |
| External Dependencies | 灾备访问配置      | 外部服务可访问   |

尤其需要注意，ECR 和 Secrets Manager 的复制能力不能被简单理解为所有历史资源和全部关联配置都会自动复制。

需要验证既有镜像、指定 Digest、Secret 版本及目标区域权限。

## **6.7 Disaster Recovery Runbook**

每个关键业务系统应该拥有独立的恢复手册。

参考结构如下：

| 步骤    | 责任方                       | 完成条件        |
| ----- | ------------------------- | ----------- |
| 确认故障  | Incident Commander        | 区分区域故障与局部故障 |
| 宣布灾难  | 授权负责人                     | 启动 DR 流程    |
| 写入隔离  | Database/Application Team | 防止双写冲突      |
| 数据库切换 | Database Team             | 灾备数据库可写     |
| 应用扩容  | Platform Team             | 达到最低安全容量    |
| 安全验证  | Security Team             | 权限、密钥及网络正常  |
| 业务验证  | Application Team          | 核心业务测试通过    |
| 流量切换  | Network Team              | 流量进入灾备区域    |
| 数据对账  | Business/Data Team        | 识别丢失或重复操作   |
| 恢复确认  | Incident Commander        | 业务恢复达到约定标准  |

Runbook 不能只是 AWS Console 操作步骤。

还必须包含责任人、前置条件、超时处理、停止条件和回滚条件。

## **6.8 安全事件响应 Runbook**

假设生产账户发生疑似凭证泄露。

| 阶段        | 操作目标                    |
| --------- | ----------------------- |
| Identify  | 确认受影响 Principal、账户及时间范围 |
| Contain   | 限制凭证及相关会话继续使用           |
| Preserve  | 保存集中审计日志及必要证据           |
| Assess    | 检查 IAM、网络、数据及备份影响       |
| Remediate | 修复权限、轮换凭证、恢复可信配置        |
| Recover   | 验证业务及数据状态               |
| Review    | 修正造成事件的治理缺陷             |

如果攻击涉及生产账户管理员权限，恢复过程应该从可信的独立安全账户或恢复环境执行。

不能默认被攻陷账户中现存的所有配置仍然可信。

## **6.9 成本治理自动化流程**

```plaintext
Billing Data Export
        |
        v
Cost Classification
        |
        v
Anomaly Detection
        |
        v
Ownership Identification
        |
        v
Optimization Proposal
        |
        v
Performance and Risk Review
        |
        v
Approved Resource Change
        |
        v
Post-change Measurement
```

AWS Budgets 和 Cost Anomaly Detection 可以帮助发现成本异常。

但是 AWS Budgets 不是通用的实时硬性支出上限。

账单数据和告警存在延迟，部分资源也不会因为超过预算而自动停止。

即使使用 Budgets Actions，也必须理解其支持范围和对业务连续性的影响。

对于生产系统，不应该因为某个账户超出预算，就自动停止关键医疗业务资源。

# **第七阶段：测试与可量化验收**

## **7.1 测试体系**

企业级治理不能仅通过检查架构图完成验收。

必须通过以下测试类型证明设计有效：

| 测试类型                  | 主要目标        |
| --------------------- | ----------- |
| Governance Testing    | 验证组织治理控制    |
| Authorization Testing | 验证身份权限边界    |
| Security Testing      | 验证检测及响应能力   |
| Resilience Testing    | 验证故障恢复能力    |
| Data Recovery Testing | 验证数据完整性     |
| Performance Testing   | 验证灾备容量      |
| FinOps Testing        | 验证成本归属及优化结果 |

## **7.2 测试一：账户自动化交付**

**测试场景：** 创建一个新的欧洲生产账户。

测试内容：

- 是否进入正确的 Production OU。
- 是否应用适当的 SCP。
- 是否纳入集中身份管理。
- 是否启用审计和安全检测。
- 是否完成备份配置。
- 是否注册成本归属。
- 是否通过网络隔离检查。

验收标准：

| 指标         | 要求       |
| ---------- | -------- |
| 账户交付时间     | ≤ 60 分钟  |
| 必须基线通过率    | 100%     |
| 未完成基线的账户   | 不得交付     |
| 手工补充关键安全配置 | 不应成为常规流程 |

## **7.3 测试二：SCP 权限边界**

测试身份为受管生产账户中的测试管理员 Role。

该 Role 具有广泛的 Identity-based Allow。

尝试执行经过授权的负向测试：

| 测试操作          | 预期结果  |
| ------------- | ----- |
| 创建批准区域内的普通资源  | 按权限允许 |
| 创建禁止区域内的资源    | 拒绝    |
| 停止受保护的审计服务    | 拒绝    |
| 修改受保护的治理 Role | 拒绝    |
| 删除集中日志        | 拒绝    |
| 解除企业强制控制      | 拒绝    |

必须同时进行 Positive Test 和 Negative Test。

如果所有操作都被拒绝，虽然系统看起来非常安全，但也可能意味着 SCP 已经错误阻止正常业务交付。

## **7.4 测试三：跨账户访问隔离**

假设 Development Account 的 Developer Role 尝试访问 Production Account。

| 操作                  | 预期结果 |
| ------------------- | ---- |
| Assume 未授权生产 Role   | 拒绝   |
| 读取生产医疗数据            | 拒绝   |
| 修改生产 Security Group | 拒绝   |
| 使用生产 KMS Key 解密     | 拒绝   |
| 访问明确授权的共享 API       | 允许   |

测试需要覆盖 IAM、Resource Policy、KMS 和网络访问，而不仅仅检查账户是否不同。

## **7.5 测试四：集中日志完整性**

在受控测试环境中执行一系列已知 AWS API 操作。

验证：

- 对应 CloudTrail 事件是否产生。
- 是否成功进入 Log Archive Account。
- 是否包含正确的账户和 Principal 信息。
- 是否能够通过日志完整性验证。
- 业务账户管理员是否无法删除受保护日志。
- 安全审计人员是否能够读取和调查日志。

需要分别测量日志产生、交付和可查询时间。

不能将 CloudTrail 的交付机制假设为严格实时。

## **7.6 测试五：安全事件检测**

使用 GuardDuty Sample Findings 或其他经过授权的安全验证机制。

记录以下时间点：

| 时间点 | 含义            |
| --- | ------------- |
| T0  | 安全 Finding 产生 |
| T1  | 集中事件平台接收      |
| T2  | 告警进入事件管理系统    |
| T3  | 处置流程启动        |
| T4  | 风险得到控制        |

告警传递时间：

\\[ AlertLatency=T2-T0 \\]

响应启动时间：

\\[ ResponseLatency=T3-T0 \\]

验收标准：

\\[ AlertLatency\leq5min \\]

\\[ ResponseLatency\leq15min \\]

Sample Finding 可以验证告警传递和响应流程，但不能证明所有真实攻击都会被 GuardDuty 检测。

真实检测覆盖能力需要独立的安全测试和威胁模型验证。

## **7.7 测试六：数据驻留**

选择具有不同数据分类的测试资源。

验证：

| 测试内容                  | 预期结果       |
| --------------------- | ---------- |
| 欧洲医疗数据存储在批准 EU Region | 允许         |
| 向未经批准区域复制受监管数据        | 拒绝或被相应控制阻止 |
| 创建未授权跨区域备份            | 拒绝         |
| 向未经批准外部目标传输数据         | 按网络与应用策略阻止 |
| 合法全球服务控制面操作           | 不被错误阻断     |

不能仅仅检查资源所在 Region。

还需要检查数据副本、备份、日志和实际数据传输路径。

## **7.8 测试七：单 AZ 故障**

假设 Tier 0 应用部署在三个 AZ，每个 AZ 运行 12 个 ECS Task。

正常情况下：

\\[ 36\times400=14,400RPS \\]

损失一个 AZ 后：

\\[ 24\times400=9,600RPS \\]

业务峰值为 12,000 RPS。

因此，虽然系统仍然运行，但剩余容量无法承担完整峰值。

如果要求损失一个 AZ 后仍满足 12,000 RPS，则剩余两个 AZ 至少需要 30 个 Task。

每个 AZ 至少：

\\[ 30/2=15 \\]

三个 AZ 合计：

\\[ 15\times3=45 \\]

因此，在均匀分布和每 Task 安全处理能力为 400 RPS 的假设下，至少需要 45 个 Task，才能在不依赖故障后立即扩容的情况下承受单 AZ 故障。

这说明 Multi-AZ 部署与满足 Multi-AZ 容量目标是两回事。

## **7.9 测试八：Region-level Disaster Recovery**

在经过审批的演练环境中，模拟主 Region 对业务不可用。

AWS FIS 可以用于受支持的故障注入场景，但不能简单认为某个 FIS 实验等同于真实的整个 AWS Region 完全失效。

需要组合验证应用、网络、数据库和控制面依赖。

### **RTO 测量**

定义：

- T0：业务因灾难开始不可用的时间。
- T1：灾备系统恢复至约定业务服务能力的时间。

\\[ ActualRTO=T1-T0 \\]

假设演练结果如下：

| 阶段          | 完成时间     |
| ----------- | -------- |
| 主区域业务中断     | 10:00:00 |
| 故障确认        | 10:01:40 |
| 数据库接管       | 10:05:20 |
| 应用容量准备完成    | 10:08:30 |
| 核心业务验证通过    | 10:11:10 |
| 流量恢复并达到服务标准 | 10:13:20 |

实际 RTO：

\\[ 13min20s \\]

Tier 0 的 RTO 目标为 15 分钟，因此本次演练达到 RTO 要求。

### **RPO 测量**

假设测试系统持续写入带有业务 ID、提交时间和顺序信息的测试记录。

主区域故障时间为 10:00:00。

灾备系统最后一个经过验证的完整恢复点为 09:59:25。

则：

\\[ ActualRPO=35s \\]

本次演练满足一分钟的 RPO 目标。

但必须进一步检查是否存在：

- 恢复点之前的缺失记录。
- 重复业务操作。
- 业务数据与 Outbox 状态不一致。
- 外部操作与数据库状态不一致。

不能仅凭最新一条记录的时间戳证明所有此前数据都已正确恢复。

## **7.10 测试九：逻辑数据损坏恢复**

测试场景：

某个经过授权的测试应用错误修改了大量业务数据，错误状态已经复制到灾备 Region。

此时直接切换 Region 不会解决问题。

恢复流程：

```plaintext
Detect corruption
       |
       v
Identify last known good recovery point
       |
       v
Restore into isolated recovery environment
       |
       v
Validate data integrity
       |
       v
Reconcile valid subsequent operations
       |
       v
Controlled business recovery
```

验收内容包括：

| 指标       | 要求           |
| -------- | ------------ |
| 历史恢复点    | 可以找到并使用      |
| 数据完整性    | 通过业务一致性检查    |
| 恢复环境     | 与受损生产环境隔离    |
| 恢复后权限    | 符合安全基线       |
| 后续合法业务操作 | 按业务规则进行恢复或对账 |

需要特别注意：逻辑数据损坏可能在发生数小时后才被发现。

因此，其有效业务恢复点可能早于 Region-level DR 的 RPO。

企业应该为不同灾难类型分别定义恢复目标，而不是使用一个 RPO 覆盖所有场景。

## **7.11 测试十：生产账户失陷后的恢复**

在授权测试账户中模拟生产账户管理员权限已经不再可信。

验证：

- 生产账户不能删除独立 Backup Account 中受保护的备份。
- 生产账户不能删除集中审计日志。
- 恢复操作可以从可信账户执行。
- 目标环境能够获得必要的解密权限。
- 恢复后的应用程序可以正常处理业务。
- 原生产账户的权限和配置不会被未经检查地带入恢复环境。

这项测试验证的是 Cyber Recovery，而不仅仅是 Region-level Disaster Recovery。

## **7.12 测试十一：身份系统不可用**

模拟常规企业身份登录路径不可用。

验证：

- Break-glass Access 是否可用。
- 紧急访问是否要求 MFA。
- 紧急权限是否满足恢复需要。
- 使用过程是否产生告警和审计。
- 紧急访问结束后是否能够撤销或轮换相关凭证。

如果 Break-glass 仍然依赖同一个已经失效的身份提供商，那么设计不合格。

## **7.13 测试十二：成本归属准确性**

假设企业当月总成本为 €500,000。

其中经过定义和确认的可分配成本为 €460,000。

已成功归属产品或团队的成本为 €442,000。

成本归属覆盖率：

\\[ 442,000/460,000\times100\\%\approx96.09\\% \\]

达到 95% 的验收要求。

但剩余不可直接分配的 €40,000 仍然需要单独展示，并明确共享成本或企业公共成本的处理方式。

不能通过随意扩大“不可分配成本”的范围来人为提高覆盖率。

## **7.14 测试十三：成本优化不降低服务质量**

假设某个业务系统优化前后数据如下：

| 指标          | 优化前     | 优化后     |
| ----------- | ------- | ------- |
| 月度成本        | €50,000 | €40,000 |
| 月业务请求       | 1 亿     | 1.05 亿  |
| P99 Latency | 180ms   | 185ms   |
| Error Rate  | 0.02%   | 0.02%   |
| RTO         | 12 分钟   | 12 分钟   |
| RPO         | 30 秒    | 30 秒    |

假设业务允许 P99 不超过 200ms。

优化后的成本降低 20%，业务量增加 5%，并且相关服务指标仍然符合要求。

优化前每百万请求成本：

\\[ 50,000/100=500 \\]

优化后每百万请求成本：

\\[ 40,000/105\approx380.95 \\]

单位请求成本降低：

\\[ (500-380.95)/500\approx23.81\\% \\]

这比仅仅观察总成本降低 20% 更能够反映资源效率改善。

## **7.15 持续治理与演练周期**

以下是本题建议的初始周期，实际企业应根据监管要求和风险调整。

| 活动                    | 周期    |
| --------------------- | ----- |
| 安全基线检查                | 持续    |
| 成本异常检测                | 每日    |
| 权限例外检查                | 每周    |
| 成本优化复盘                | 每月    |
| 关键备份恢复抽样              | 每月    |
| Break-glass 验证        | 每季度   |
| Tier 0 区域灾备演练         | 每季度   |
| Tier 1 区域灾备演练         | 每半年   |
| 企业级 Cyber Recovery 演练 | 每年    |
| 重大架构变更后的 DR 验证        | 按变更触发 |

灾难恢复能力不是一次性建设成果。

应用程序、数据库、IAM Policy、网络配置和业务依赖不断变化，原本有效的恢复方案也可能逐渐失效。

# **第八阶段：架构面试答辩**

## **8.1 完整模拟面试题**

面试官向你提出以下问题：

> 我们是一家跨欧洲和北美运营的医疗科技企业，拥有 80 个 AWS Account、120 个业务系统，每月 AWS 成本约为 €500,000。
>
> 目前账户管理混乱，生产环境权限过大，安全日志分散，灾难恢复能力未经验证，AWS 成本增长速度超过业务增长速度。
>
> 我们预计未来三年账户数量增长至 200 个。
>
> 核心医疗业务要求 RPO 不超过一分钟、RTO 不超过十五分钟。
>
> 同时，我们希望在不降低安全性和业务可靠性的前提下，将单位业务成本显著降低。
>
> 请你设计一套完整的 AWS 多账户、跨区域安全治理、灾难恢复与 FinOps 架构，并解释如何验证其有效性。

建议你先独立完成一轮 45–60 分钟的架构设计答辩，然后再阅读下面的参考追问。

## **8.2 面试答辩结构**

| 时间       | 内容                             |
| -------- | ------------------------------ |
| 0–5 分钟   | 需求澄清与约束                        |
| 5–12 分钟  | Organization 与 Account 设计      |
| 12–20 分钟 | Identity 与 Security Governance |
| 20–27 分钟 | Network 与 Data Protection      |
| 27–40 分钟 | Disaster Recovery              |
| 40–47 分钟 | FinOps                         |
| 47–55 分钟 | 测试与验收                          |
| 55–60 分钟 | 风险、权衡及未来演进                     |

## **8.3 面试官追问一：为什么不使用一个 AWS Account？**

**参考回答：**

单账户可以通过 IAM、VPC 和 Tag 实现一定程度的隔离，但所有业务仍然共享较大的管理和资源边界。

在本题规模下，生产与非生产环境、不同监管区域、不同产品以及安全管理职责需要更明确的隔离。

因此，我采用多账户架构，并使用 Organizations 和 Control Tower 建立统一治理。

我不会无限制增加账户数量，而是根据产品生命周期、风险、环境和数据边界划分账户。

## **8.4 面试官追问二：AdministratorAccess 能否绕过 SCP？**

**参考回答：**

对于受 SCP 约束的成员账户 Principal，AdministratorAccess 不能覆盖适用 SCP 的 Explicit Deny。

因为 SCP 定义组织级权限上限，而不是普通 IAM 权限。

但是 Management Account 不受 SCP 限制，Service-linked Role 也具有相应例外。

因此，我不会把 SCP 视为覆盖所有 AWS 身份和所有资源访问路径的绝对安全机制。

## **8.5 面试官追问三：SCP 和 Permissions Boundary 有什么区别？**

**参考回答：**

SCP 作用于 Organizations 的账户或 OU 层级，用于定义组织治理边界。

Permissions Boundary 作用于具体 IAM User 或 Role，用于限制该身份可以通过相关身份策略获得的最大权限。

例如，我可以通过 SCP 要求研发人员创建的 Role 必须具有指定 Permissions Boundary，再通过 Boundary 限制这些 Role 的权限范围。

两者可以结合使用，但不能互相完全替代。

## **8.6 面试官追问四：为什么已经使用 Multi-AZ，还需要 Multi-Region？**

**参考回答：**

Multi-AZ 主要解决 Region 内的可用区故障。

如果整个 Region 不可用，部署在该 Region 的多个 AZ 仍然可能同时受到影响。

Multi-Region 用于降低区域级故障风险。

但是跨区域架构成本更高，也会引入数据复制、网络延迟和一致性问题。

因此，我根据业务 RPO/RTO 选择不同的 DR 模式，而不是对所有系统采用相同方案。

## **8.7 面试官追问五：Aurora Global Database 能否保证 RPO = 0？**

**参考回答：**

不能对非计划区域故障普遍作出这样的保证。

跨区域复制通常具有异步特征，主区域已经提交的事务可能尚未复制到灾备区域。

计划内 Switchover 与非计划 Failover 必须区分。

如果业务要求已确认交易绝对不能永久丢失，我需要重新评估写入确认语义、跨区域一致性模型以及业务级恢复机制。

## **8.8 面试官追问六：为什么不将所有业务设计为 Active-Active？**

**参考回答：**

Active-Active 可以减少部分故障恢复时间，但会增加运行成本、跨区域一致性、并发冲突、网络分区处理和运维复杂度。

对于 RTO 为 24 小时的普通业务，Backup and Restore 可能已经足够。

因此，我会根据业务影响和恢复要求选择最简单、能够通过验收的灾备架构。

## **8.9 面试官追问七：跨区域复制是否可以防御勒索攻击？**

**参考回答：**

不能单独依靠跨区域复制。

如果攻击导致数据被覆盖、删除或逻辑损坏，错误状态也可能传播至灾备区域。

如果攻击者拥有同一个账户的广泛管理权限，还可能影响多个 Region。

因此，需要独立账户、不可变备份、历史恢复点和独立密钥权限。

## **8.10 面试官追问八：数据库已经恢复，为什么业务仍然可能无法恢复？**

**参考回答：**

因为数据库只是业务依赖的一部分。

应用程序还依赖网络、KMS、Secrets、Container Image、DNS、消息系统、身份认证及外部服务。

如果其中任何关键依赖不可用，业务仍然可能失败。

因此，RTO 必须根据端到端业务恢复时间测量，而不是根据数据库 Promotion 完成时间测量。

## **8.11 面试官追问九：如何证明 RPO 达标？**

**参考回答：**

我会在演练期间持续生成具有唯一业务 ID、提交时间及顺序信息的测试记录。

区域故障后，检查灾备系统中实际恢复的业务记录，并确定最后一个完整且可信的恢复点。

同时验证缺失记录、重复记录、事务一致性和外部业务操作。

复制延迟指标可以作为运行监控，但不能完全替代业务数据验证。

## **8.12 面试官追问十：为什么集中安全治理不会成为研发瓶颈？**

**参考回答：**

我采用 Federated Governance。

中央平台负责强制安全基线、账户交付、审计和公共基础设施。

研发团队在这些 Guardrails 内通过标准化 IaC 和 CI/CD 自主部署。

只有超出预定义风险边界的操作才需要额外审批。

这样可以避免每次普通资源创建都依赖中央平台团队人工处理。

## **8.13 面试官追问十一：AWS Budgets 能否保证账户不会超过预算？**

**参考回答：**

不能将 AWS Budgets 理解为实时硬性成本上限。

账单数据和告警可能存在延迟。

Budgets Actions 也只支持特定的操作和控制方式。

我会结合预算告警、成本异常检测、资源配额、非生产环境调度以及高风险资源创建控制来降低成本失控风险。

对于生产系统，不会因为超出预算就无条件停止业务资源。

## **8.14 面试官追问十二：为什么先 Right-sizing，再购买 Savings Plans？**

**参考回答：**

因为 Savings Plans 是长期用量承诺。

如果企业当前资源存在大量过度配置，直接根据现有用量购买承诺，可能将资源浪费锁定为长期成本。

我会先优化资源规格和运行时间，再根据剩余稳定负载制定承诺策略。

同时监控 Coverage 和 Utilization。

## **8.15 面试官追问十三：如何降低 NAT Gateway 成本？**

**参考回答：**

首先分析 NAT Gateway 流量的实际目的地。

如果大量流量用于访问 S3 或 DynamoDB，可以评估 Gateway Endpoint。

如果访问其他支持 PrivateLink 的 AWS 服务，可以比较 Interface Endpoint 与 NAT Gateway 的总成本。

还需要检查跨 AZ 路由、集中式网络架构及流量处理费用。

我不会假设所有 VPC Endpoint 都比 NAT Gateway 便宜。

## **8.16 面试官追问十四：安全成本增加是否代表 FinOps 失败？**

**参考回答：**

不一定。

安全和灾备投资可能降低企业面临的业务中断、数据泄露和合规风险。

FinOps 的目标不是无条件降低每一项成本，而是提高单位业务价值和资源使用效率。

我会区分必要的风险控制成本与没有产生业务价值的资源浪费，并将新增安全成本纳入整体预算模型。

## **8.17 面试官追问十五：如果 Management Account 被攻陷怎么办？**

**参考回答：**

Management Account 是重要的组织控制面，不能依赖 SCP 对其进行保护。

我会尽量减少其日常使用，将支持委派的管理职责转移至专用账户，严格保护 Root User 和管理身份，并对高风险变更进行独立审计。

同时，关键备份和审计日志应具有独立的不可变保护机制。

如果企业威胁模型要求在整个 Organization 管理边界失陷后仍然具备恢复能力，还需要评估组织之外的独立恢复边界。

但这会增加治理和恢复复杂度，需要根据风险进行决策。

## **8.18 需求变更挑战一：AWS Account 增长至 1,000 个**

面试官改变需求：

> 公司收购了另外三家企业，未来 AWS Account 数量可能达到 1,000 个。

你需要重新评估：

| 领域            | 重新评估内容                     |
| ------------- | -------------------------- |
| Organizations | 账户配额、OU 层级、策略管理            |
| Control Tower | 账户注册、交付吞吐及治理规模             |
| Identity      | Permission Set 和账户授权规模     |
| Security      | Finding 聚合及区域覆盖            |
| Logging       | 日志存储和查询成本                  |
| Network       | TGW Attachment、路由及 CIDR 规划 |
| Backup        | 策略分发和恢复规模                  |
| FinOps        | 成本归属模型                     |
| Operations    | 平台团队的运维能力                  |

正确的架构演进方向不是简单地复制原来的配置 1,000 次。

而是进一步强化标准化账户模板、批量治理、分层策略、异步自动化和可观测性。

同时，需要根据实际 AWS Service Quota 和服务支持规模判断是否需要申请配额或调整组织结构。

## **8.19 需求变更挑战二：Tier 0 要求 RPO = 0**

面试官提出：

> 所有已经向客户端返回成功的关键医疗操作都不能永久丢失。

原有异步数据库复制方案不一定能够满足该要求。

需要重新分析：

- 哪些数据必须实现零丢失？
- 客户端成功响应代表什么？
- 是否允许增加写入延迟？
- 是否允许网络分区期间拒绝写入？
- 是否存在适用的多区域强一致性存储？
- 是否可以通过持久业务事件和对账恢复？
- 外部医疗操作是否支持幂等？

这里涉及一致性、可用性和网络分区之间的基本权衡。

不能在跨区域网络分区期间，同时无条件承诺所有区域继续独立写入、所有写入立即全局一致以及所有操作始终成功。

必须明确业务优先级。

## **8.20 需求变更挑战三：成本必须再降低 30%**

假设管理层在原有 20% 优化目标基础上，要求继续降低 30%。

如果已经完成资源 Right-sizing、非生产环境调度和长期承诺优化，剩余成本可能主要来自真正的业务需求。

这时需要从资源优化上升到架构优化：

| 方向            | 可能的改进                |
| ------------- | -------------------- |
| Compute       | ARM 架构、弹性计算、适用的 Spot |
| Database      | 数据访问模式、索引、查询和数据分层    |
| Storage       | 压缩、生命周期、删除无价值副本      |
| Network       | 减少不必要的跨区域数据流         |
| Application   | 减少重复计算和无效请求          |
| Observability | 控制日志及指标基数            |
| DR            | 重新验证业务分级与常驻容量        |
| Product       | 识别低价值高成本功能           |

如果进一步降低成本必然违反现有 RPO、RTO 或性能目标，架构师应该向管理层明确展示冲突。

不能通过降低安全标准、关闭必要备份或减少关键业务容量来隐性实现成本目标。

# **第九部分：综合架构师能力自测**

这一部分是八阶段训练完成后的学习检查，不引入新的架构主题。

## **Solution Architect 能力检查**

0/15

**Organization 与 OU**

能够独立设计账户结构，并解释为什么 OU 不应简单复制企业部门结构。

**IAM 权限推导**

能够根据 IAM Policy、SCP、Boundary 和 Trust Policy 判断授权结果。

**身份安全**

能够设计临时凭证、集中身份、限时授权和 Break-glass。

**安全治理**

能够区分预防、检测、主动检查和纠正性控制。

**审计体系**

能够设计跨账户集中日志及不可变保护。

**网络架构**

能够比较 Transit Gateway、PrivateLink 和 VPC Peering。

**KMS**

能够解释跨账户加密授权、密钥隔离及灾备依赖。

**灾备模式**

能够独立选择 Backup and Restore、Pilot Light、Warm Standby 或 Active-Active。

**数据一致性**

能够解释异步复制、数据丢失、Split-brain 和 Failback。

**消息恢复**

能够解释 Outbox、Replay 和业务幂等在灾备中的作用。

**容量计算**

能够计算 AZ 故障容量、复制带宽、积压恢复和数据恢复时间。

**Cyber Recovery**

能够解释为什么跨区域复制不能替代跨账户不可变备份。

**FinOps**

能够计算单位业务成本、成本归属、承诺利用率和优化收益。

**验收测试**

能够设计实际可测量的 RPO、RTO、安全和成本验收方案。

**架构答辩**

能够在需求变化时重新评估方案，而不是机械重复原来的设计。

只有在不查看参考答案的情况下，能够独立解释、推导和答辩，才算完成对应知识点。

对应的 Markdown 静态自测清单如下：

- Organization 与 OU 设计。
- IAM、SCP 与 Permissions Boundary 权限推导。
- 集中身份与紧急访问。
- 企业级安全控制分类。
- 集中审计与日志保护。
- 跨账户网络架构。
- KMS 与跨区域加密。
- 四种灾难恢复模式。
- 跨区域数据一致性。
- 消息系统恢复与幂等。
- 容量及恢复时间计算。
- Cyber Recovery 与不可变备份。
- FinOps 与单位业务成本。
- 可量化测试验收。
- 架构权衡与面试答辩。

# **第十部分：本题核心架构原则总结**

| 架构原则                      | 核心理解                     |
| ------------------------- | ------------------------ |
| Account Isolation         | 账户是重要的管理和权限隔离边界          |
| Least Privilege           | 权限应限制到实际业务需要             |
| Separation of Duties      | 不同管理职责应具有独立权限            |
| Defense in Depth          | 不依赖单一安全机制                |
| Preventive Governance     | 对明确高风险行为优先实施预防性控制        |
| Centralized Visibility    | 集中安全、日志及成本可见性            |
| Federated Execution       | 在统一治理边界内允许团队自主交付         |
| Failure Domain Isolation  | 分别处理实例、AZ、Region、账户及身份故障 |
| Replication Is Not Backup | 数据复制不能替代历史恢复点            |
| Backup Is Not Recovery    | 备份成功不能证明业务能够恢复           |
| Business-driven DR        | 根据业务影响选择灾备模式             |
| Recovery by Evidence      | 通过实际演练证明 RPO/RTO         |
| Unit Economics            | 通过单位业务成本衡量资源效率           |
| Governance as Code        | 通过版本化配置实现可重复治理           |
| Continuous Validation     | 安全、灾备及成本治理需要持续验证         |

本题最重要的思想是：

**企业级 AWS 架构不是将 Organizations、Control Tower、GuardDuty、Transit Gateway、AWS Backup 和 Cost Explorer 简单组合起来。**

真正的 Solution Architect 必须能够从企业业务风险出发，建立账户、身份、网络、数据、时间和地理区域之间的隔离边界，再通过自动化治理、灾难恢复演练和可量化成本指标证明整个体系能够长期运行。

说明：本篇使用虚构医疗科技企业作为统一 Scenario。所有容量、成本、时间预算和演练结果均为教学假设或推导示例，并非实际部署测试结果。具体 AWS 服务的最新区域支持、Service Quota、功能限制和价格需要在真实项目实施前核实。本次未修改 GitHub 仓库。