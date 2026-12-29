# 05. Schema Registry、事件版本与兼容性管理

本章以虚构订单系统为贯穿场景，学习目标是独立推导一条历史消息如何被新旧程序解析、何时注册会被拒绝、如何设计可回滚的契约迁移。Kafka 的分区、投递与消费机制不在本章重复展开。以下具体 ID、数据、时间、容量均为教学假设。Registry 操作以 Confluent Platform 7.9 为例，Avro 以 1.12.0 规范为准，Protobuf 以 proto3 为例，JSON Schema 实例验证采用 Draft 2020-12；不同实现的兼容检查算法不应混为一谈。

## 1. 事件契约：区分事实、事件身份和编码身份

### 1.1 一个事件表示什么

订单服务接收订单 A，订单数据库提交状态 ACCEPTED 后发布集成事件 OrderAccepted。此时支付尚未成功，库存尚未确认。消费者分别是通知（告知已受理）、库存（准备预留）、分析（计入受理数）。如果发布者后来把 OrderAccepted 解释为已支付但仍使用原字段和类型，Registry 看不出区别；库存可能错过预留时间，通知提前承诺发货。

领域事件（Domain Event）通常由领域模型产生，在服务内部表达领域状态变化；集成事件（Integration Event）将对其他服务稳定可见的事实独立定义出来。直接发布 ORM 实体可能泄露敏感字段，而且内部数据库重构会导致外部接口破坏。转换为集成事件后，事务内保存事实及发布意图（如 outbox）；事务回滚则意图也回滚。异步发送失败重试，而不能在提交后仅靠内存回调且假定必达。

假设订单状态依次是 ACCEPTED v3 → PAYMENT_CONFIRMED v4。前者不是后者的“新版”，而是两个可独立订阅的事实。即使金额和订单编号完全相同也不应把它们共享一个事件 ID。

### 1.2 Envelope、Payload 与身份关系

以下是逻辑 JSON 表示，不是 Confluent 实际二进制线格式。

```json
{
  "eventId": "evt-order-42-accepted",
  "type": "commerce.order.accepted",
  "schemaVersion": 2,
  "occurredAt": "2026-12-29T10:00:00Z",
  "aggregateId": "order-42",
  "aggregateVersion": 3,
  "tenantId": "tenant-demo",
  "payload": {
    "amountMinor": 1250,
    "currency": "EUR",
    "salesChannel": null
  }
}
```

| 对象 | 本例值 | 不等于 |
| --- | --- | --- |
| eventId | evt-order-42-accepted | Kafka offset、发送尝试 ID |
| type | commerce.order.accepted | 编码版本、消息类名 |
| schemaVersion | 2 | 订单状态版本、Registry ID |
| aggregateId + tenantId | order-42 + tenant-demo | 全局唯一 eventId |
| aggregateVersion | 3 | 全局事件次序 |
| occurredAt | 10:00 UTC | Broker append timestamp |
| Subject Version（注册对象的修订号） | orders-value 第 7 版 | Schema ID |
| Schema ID（实际结构定位符） | 42 | 可跨环境固定的业务版本 |

顺序推演：发布 A 失败重试，Broker 可能留下 offset 100、101 两条相同逻辑事件。两条 eventId 不变；消费者以逻辑事件为幂等键。两次真实发生的事实（如取消后重新受理）则使用不同 eventId，否则误去重。重放批次或尝试 ID 另存。记录 B 的 tenantId 不同但 aggregateId 相同，消费者若只按 aggregateId 更新会跨租户污染数据。分区键可以用租户和订单的明确组合（避免拼接碰撞），同订单的 aggregateVersion 可发现重复和跳版本；不是跨订单排序依据。

金额契约：EUR 以分为最小单位，1250 表示 12.50 欧元，取整规则由产生方定义（例如计算税金时按业务规定取整），范围与负数是否合法也要写清。把同一个整数改为以元为单位时，旧消费者会错算 100 倍，仍能通过类型检查。其他币种未必两位小数，需绑定币种规则，不能统一除以 100。

salesChannel 的 null 表示历史未采集；空字符串是否有效应独立约束；缺失是编码/演进状态，不能直接与 WEB 等同。occurredAt 固定 UTC ISO 8601 表示及精度约定，不把它当严格时钟顺序。tenantId 来自受信任的业务上下文，但单靠消息字段不能鉴权，服务仍须验证生产者与授权范围。此类契约由领域 Owner 决定事实含义，平台提供检查工具，消费者验证自己的业务断言。

## 2. Schema Registry：定位结构而非保存业务事件

### 2.1 对象和引用关系

Registry 是存储及检查 Schema 的服务；Serializer 将应用对象编码，Deserializer 恢复对象。Kafka Broker 存储字节，不需要理解 Avro 或 Protobuf 才能保存它们。某些平台有可选的 Broker Schema ID 检查，但不能假定任意 Kafka 都自动执行，更不能把 ID 检查当作实例或金额验证。

```text
Registry（同一 context，以下 ID 假设）
  orders-value   v1 -> ID 42 -> Avro OrderAccepted schema A
                 v2 -> ID 85 -> Avro OrderAccepted schema B
  audit-value    v5 -> ID 42 -> 同一 schema A
Kafka orders partition 0
  offset 100 -> [writer ID 42][payload A]
  offset 101 -> [writer ID 85][payload B]
消费者 C -> 按 ID 找 Writer Schema -> 结合 Reader Schema 解码/解析
```

同一结构在另一 Subject 下可复用 ID，Subject Version 仍独立。不同环境/Registry 的 42 未必相同；镜像消息跨集群迁移必须保持正确 ID 映射或重新序列化，不能仅凭 subject 同名断言可读。某些格式还存在 Schema references（如 Protobuf import），引用记录包含依赖名称、Subject、Version；恢复时不能只恢复根结构。

### 2.2 从对象到 Broker，再到应用

以 Confluent 7.9 Avro Serializer 的经典 payload prefix 为例，假设 Writer Schema 字段按 orderId:string、amountMinor:long、currency:string 排列（完整定义见第 4 节）。ID=42，值 A/1250/EUR。

| 字节（十六进制） | 解读 |
| --- | --- |
| 00 | Confluent magic byte，标识该序列化格式版本 |
| 00 00 00 2a | 4 字节大端 Schema ID = 42 |
| 02 41 | Avro string：长度 1 经 ZigZag 编为 02，UTF-8 A=41 |
| c4 13 | Avro long：1250 经 ZigZag 为 2500，再变长编码 |
| 06 45 55 52 | string 长度 3 编为 06，随后 EUR |

序列化前需要定位主体与结构；缓存未命中时向 Registry 查询或注册，获取 ID，然后按 Writer Schema 编码。ID 不代表消息包含整个 schema 文本，也不是 payload 自身的业务校验和。消费者先取 5 字节前缀，根据 ID 获取 Writer Schema（缓存或 HTTP），Avro 使用 Writer/Reader 解析规则。若直接将这些字节交给 JSON parser，会因并非纯 JSON 而失败。Protobuf 还在 ID 后携带 message indexes，以定位同一个 .proto schema 中具体消息（含嵌套类型）；不能固定跳过 5 字节就当作 Protobuf 本体。较新 Confluent 版本支持在 Header 中定位 Schema 的其他模式，本章不把经典前缀推广到全部版本和产品。

客户端参数（以 Confluent Kafka Avro serdes 为例）：

| 参数 | 行为与选择 |
| --- | --- |
| schema.registry.url | Registry 地址，与 Kafka bootstrap.servers 分开 |
| auto.register.schemas=false | Writer Schema 必须能够匹配已注册的结构，不让应用自动扩展生产契约 |
| use.latest.version=false | 按当前 Writer Schema 查找已注册 ID，而非盲目拿 subject 最新版 |
| specific.avro.reader=true | 使用匹配的生成 SpecificRecord 类作为读者；默认 generic 读取不等于验证新应用 Reader Schema |
| use.latest.version=true | 在适用组合下选择最新注册结构；需检查 latest.compatibility.strict、实际客户端和对象结构是否适配；不能靠此参数自动迁移任意数据 |

例：发布者仍持有 A，但平台注册 B。关闭自动注册且不使用 latest 时，发布者查询 A 的 42 然后写 A，注册 B 本身不会改变已部署进程或 offset 100。若错误选择最新结构，必须实际验证旧对象能按 B 正确写出，尤其是新增字段；不能仅把 42 替换成 85 且保留 A 的字节。

### 2.3 Subject 命名改变的是检查范围

| Strategy | 同 Topic orders 的示例 | 后果 |
| --- | --- | --- |
| TopicNameStrategy（默认） | orders-value；key 为 orders-key | 同 Topic 同 key/value 范围约束，多个无关 record 直接注册可能不兼容 |
| RecordNameStrategy | commerce.OrderAccepted | 相同全限定 record 在不同 Topic 共享演进约束 |
| TopicRecordNameStrategy | orders-commerce.OrderAccepted | Topic 与 record 组合独立管理 |

若 orders 同时写 OrderAccepted 与 OrderCancelled，默认策略会尝试把不同记录放入同 subject 比较（也可以在适当格式中采用受控 union/引用）。换 RecordNameStrategy 可独立注册两种 record，但需消费者按实际类型分发，且另一个 Topic 上相同全限定 record 将共享兼容检查。切换命名策略并不自动迁移已有版本；同样的 Schema 换 subject 可能获得同 ID 但失去原 subject 的历史约束。应配置/测试实际 serializer，ACL 限制创建 subject，避免绕开检查。

### 2.4 实际 REST 接口与失败语义

假设隔离实验 Registry 地址 http://localhost:8081，subject=orders-value，候选为第 3 节 B（文件 Order-v2.avsc）。以下 curl/jq 命令为演练模板，本轮未连接 Registry 执行。生产需使用 TLS、认证及对应 ACL，不向真实资源运行这些写命令。

```bash
SR=http://localhost:8081
SUB=orders-value
# 查询现有结构及兼容模式
curl -fsS "$SR/subjects/$SUB/versions"
curl -fsS "$SR/subjects/$SUB/versions/1"
curl -fsS "$SR/schemas/ids/42"
curl -fsS "$SR/config"
# subject-specific config；无 override 时核对全局模式
curl -fsS "$SR/config/$SUB"
# 候选 schema 必须作为 JSON 字符串，而非嵌套对象
jq -Rs '{schemaType:"AVRO",schema:.}' Order-v2.avsc > candidate.json
# 针对明确的历史版本测试，也可以使用 latest
curl -fsS -X POST -H 'Content-Type: application/vnd.schemaregistry.v1+json' \
  --data @candidate.json "$SR/compatibility/subjects/$SUB/versions/1?verbose=true"
# 受控管理员设置 subject 兼容模式
curl -fsS -X PUT -H 'Content-Type: application/vnd.schemaregistry.v1+json' \
  -d '{"compatibility":"BACKWARD_TRANSITIVE"}' "$SR/config/$SUB"
# CI 确认历史和业务测试通过后才注册
curl -fsS -X POST -H 'Content-Type: application/vnd.schemaregistry.v1+json' \
  --data @candidate.json "$SR/subjects/$SUB/versions"
```

compatibility 接口返回 is_compatible 布尔值，可用 verbose 查看诊断；不等于注册。register 成功响应例如 {"id":85}，不兼容常为 HTTP 409，格式无效可能 422；Not Found、权限失败、5xx 应区分。即使测试通过，也可能有并发注册或配置变更导致实际注册失败；注册是最后一次实际校验。不能忽略 HTTP 状态，也不能只拿 latest 的一次测试替代所有历史版本矩阵。注册检查按实际 subject 兼容配置执行。若要显式检查每个历史版本，可列版本后逐一调用接口并执行真实读写组合测试。

缓存故障推演（依客户端实现而异）：C1 已缓存 42，C2 冷启动，Registry 网络不可达；offset 100 可能由 C1 正常解码但 C2 查不到结构；offset 101 的 85 对二者均未知，也可能失败。Writer A 若缓存已获 ID 42，仍可能发消息；新 Writer B 需要查 ID 时可能发不出。恢复 Registry 后重试 lookup；若 ID 42 被硬删除或错误映射，重试不会自动修复数据。需要恢复兼容的 Registry 备份、依赖 schema 与 ID 对应关系。监控缓存 miss、查询失败率/延迟，限流冷启动；不把热缓存成功当永久可用性保证。

## 3. Compatibility：使用 Writer/Reader 矩阵证明部署条件

令 W1 为旧写入结构，R1 为旧读者，W2/R2 为新结构。兼容不是比较两个 JSON 文本是否相似；它判定旧/新读者能否正确解析相应格式的数据（在检查器与规则的范围内）。

| 模式（Confluent 7.9） | 检查方向 | 可以据此推导的发布顺序 |
| --- | --- | --- |
| BACKWARD（默认） | R2←W1 | 先更新读者；不能保证 R1←W2 |
| FORWARD | R1←W2 | 可评估先更新写者；不能保证 R2←W1 |
| FULL | R2←W1 且 R1←W2 | 单步混合版编码更灵活 |
| *_TRANSITIVE | 相应方向与全部此前注册版本比较 | 保留历史、跨多版升级、恢复时需要 |
| NONE | 不执行兼容性约束 | 仅适合明确隔离的破坏变更等受控场景 |

例如 Avro W1 为 required orderId、amountMinor（无默认）；W2 删除 amountMinor。R2 可跳过旧字段，R1 读不到新数据里的必需 amountMinor，因而只有 backward。若改为 W2 增加必需的新字段，R1 能忽略它，R2 读旧记录无默认而失败，只有 forward。若给新增字段合理默认值，则此变化可双向解析（见下节），但业务处理仍未得到保证。

为什么历史矩阵不能只看相邻？假设版本 V1 有 x:string，V2 删除 x，V3 新增同名 x:long default=0，其他字段及 record fullname 完全相同：

| Reader ← Writer | V1（x="WEB"） | V2（无 x） | V3（x=3） |
| --- | --- | --- | --- |
| V1 | 成功 | 失败（缺 x，无默认） | 失败（long→string 不匹配） |
| V2 | 成功（忽略 x） | 成功 | 成功（忽略 x） |
| V3 | 失败（string→long 不匹配） | 成功（x=0） | 成功 |

BACKWARD 允许 V1→V2、V2→V3 的相邻更新，但 R3 无法读 V1，BACKWARD_TRANSITIVE 会阻止 V3。若 Topic 保留 90 天、V1 是 30 天前写入且有离线消费者，则 V3 上线后重放仍失败。要么选择全历史兼容约束并保留历史结构，要么明确使用不同契约和可验证转换；切换成 NONE 只会把错误推迟到运行时。表为 Avro 1.12.0 规则推演，非 Registry 实测。

<!-- WIP: 以下原文仅为待重写参考，未通过整章验收 -->
# 05. Schema Registry、事件版本与兼容性管理

## 1. Event Contract：跨团队、跨时间的承诺

事件契约（Event Contract）约定一个事实表达什么、如何编码、消费者可以依赖哪些行为，以及错误和演进怎样处理。事件发布后可能保留数年，被当前未知的消费者读取，因此它的生命周期通常长于一次 API 调用和一个应用版本。契约必须同时覆盖结构、语义、投递与运营，而不只是字段列表。

本章使用**虚构订单场景**：订单服务发布 OrderAccepted，通知、分析和库存各自读取。所有示例均为教学设计，不代表用户经历或生产验证。若 accepted 原来表示“请求已持久受理”，后来悄悄改成“库存和支付都完成”，字段一个不变也已改变语义。消费者可能据此过早发货，Schema Registry 无法仅凭类型发现这个错误。

领域事件（Domain Event）服务于领域内部协作，可能紧贴当前模型；集成事件（Integration Event）面向外部服务和团队，应隐藏内部表结构与实现细节。可以把内部订单对象转换成稳定集成契约，但转换也需要可靠发布责任，不能在数据库提交后用内存回调发送并假设不会丢。对外事件应明确“已发生事实”，不要把未知结果包装为已完成。

## 2. 信封字段与业务 Payload 怎样分工

事件信封（Envelope）提供定位、解析和追踪所需元数据，Payload 承载业务事实。下面是普通 JSON 展示示例，不宣称它就是任何厂商的注册序列化格式：

```json
{
  "eventId": "evt-order-42-accepted",
  "type": "commerce.order.accepted",
  "schemaVersion": 2,
  "occurredAt": "2026-12-09T00:00:00Z",
  "aggregateId": "order-42",
  "aggregateVersion": 3,
  "tenantId": "tenant-demo",
  "payload": {
    "amountMinor": 1250,
    "currency": "EUR",
    "salesChannel": null
  }
}
```

Event ID 标识一个逻辑事件，普通重试和历史重放应保持稳定；尝试 ID 或重放批次 ID 可另存。Type 标识事实种类，Schema Version 标识契约结构版本；Aggregate Version 表示同一订单的状态次序，两者不能互换。Occurred At 是业务事实发生时间，不等于 Broker 写入时间；跨机器时间也不能自动提供全局顺序。

Aggregate ID 应有唯一范围，例如与租户共同定位，不能默认不同租户的 order-42 是同一订单。Tenant ID 是数据归属，不代表消息本身可信，执行端仍需校验生产者身份和消费权限。金额用最小货币单位的整数并注明币种、范围和舍入规则，不能只写“amount: number”让消费者猜单位。

需要进一步说明空值、缺失、零和未知的差别。salesChannel 为 null 可以表示历史数据未采集，不应默认为“WEB”，否则会给分析制造虚假事实。Occurred At 的时区、精度和允许范围也应写进契约；日期字段改为本地时间字符串，即使仍是 string，也会破坏原有含义。

Schema Version、Registry 的 Schema ID、Subject Version 是不同概念。前者可由业务约定，ID 用于定位注册结构，Subject Version 是某个注册命名范围内的演进序号；具体映射取决于产品。不要把 Registry 数字 ID 当可跨环境稳定的业务版本或顺序标识。

## 3. Registry 在发布和读取路径中的位置

Schema Registry 集中保存 Avro、Protobuf 或 JSON Schema 等结构及版本，并按配置检查兼容。生产者使用序列化器把业务对象编码成字节，消费者使用反序列化器恢复结构。某些生态的消息格式携带 Schema ID，由客户端查询和缓存对应结构；并非所有产品、格式或原始消息都使用同一字节信封。

Subject 是兼容检查和版本管理的命名范围。按 Topic 命名可能让同一 Topic 的记录共享约束；按记录类型命名可能允许同一流中存在多种类型。必须核对所选命名策略、引用和跨环境映射，否则以为注册在一个范围受保护，实际生产者写入了另一个范围。Registry 是配套组件，不能假定 Kafka Broker 原生自动检查每条消息契约。

生产者发布前应使用获批结构、验证实例并检测序列化失败。消费者解析失败时保存原字节和可追踪元数据，进入明确隔离流程；不能捕获异常后跳过并报告业务成功。Schema 校验也不能证明所有输入符合业务规则，负金额、错误租户等仍需应用验证。

Registry 暂时不可用时，已缓存 Schema 的客户端可能继续工作，新 Schema 注册、冷启动或遇到未知 ID 的消费者可能失败。具体缓存和访问行为依客户端与版本而异。需要高可用、备份、访问权限、缓存测试和限流；不能把“平时只有第一次查询”当无依赖保证。删除仍被历史消息引用的 Schema，会让重放和新实例恢复失败，即使当前热缓存暂时掩盖问题。

## 4. Compatibility：先固定 Reader 与 Writer 方向

Writer Schema 描述写入数据的结构，Reader Schema 描述读者期待的结构。兼容性（Compatibility）是二者之间的关系，不是一个 Schema 单独拥有的永久属性。

| 模式 | 检查目标 | 典型发布推理 |
| --- | --- | --- |
| Backward 后向兼容 | 新 Reader 能读旧 Writer 数据 | 可先升级消费者，使其读旧数据；之后再启用新写法 |
| Forward 前向兼容 | 旧 Reader 能读新 Writer 数据 | 可先启用新生产者，但旧消费者的业务行为仍要验证 |
| Full 完全兼容 | 上述两个方向同时成立 | 允许更多混合版本部署，仍不自动保证语义兼容 |
| Transitive 传递检查 | 与模式要求的所有历史版本比较 | 适合需要读取长期历史数据的契约，范围受 Registry 实现约束 |

“典型顺序”不是只靠模式就能自动安全发布。Backward 只证明新读者能读旧数据，不证明旧读者能读新数据；如果旧消费者尚未全部退出，就不能仅凭 Backward 立即让新生产者发送不兼容数据。还要考虑服务回滚：新数据已写入后回滚到旧读者，旧程序是否仍能工作？

非传递检查可能只与最近版本比较。V3 能读 V2、V2 能读 V1，不应据此假定当前 Registry 已验证 V3 直接读取所有 V1 历史数据。长期保留、离线消费者和恢复镜像需要显式历史矩阵，不能把“连续发布都成功”当完整证明。

默认兼容模式和检查规则属于产品配置，不是行业统一标准。Confluent 文档定义了这些模式，也指出不同格式规则不同；生产环境应显式配置并在 CI 验证实际模式，而非依赖运维人员记忆默认值。

## 5. 格式差异：Optional 和 Default 不能机械通用

### 5.1 Avro：Writer/Reader 解析与默认值

Avro 根据 Writer 与 Reader Schema 解析字段。新 Reader 增加字段时，如果旧数据没有该字段，需要可用的 Reader 默认值；“允许 null”与“提供默认值”是两个不同问题。默认值帮助读取缺失字段，不表示写入时可以任意省略所有字段。

例如给订单增加以下字段，是一种面向旧数据的候选设计，仍要用 Avro 1.12.0 和实际 Registry 检验：

```json
{
  "name": "salesChannel",
  "type": ["null", "string"],
  "default": null
}
```

null 表示未采集，应用必须能处理它。若默认给 "WEB"，旧订单不一定真来自网页，结构解析成功却制造错误统计。删除字段还要检查旧 Reader 读取新记录时是否有适当默认值，不能把“新程序不再用”当作所有消费者都不再用。

### 5.2 Protobuf：字段编号、存在性与未知值

Protobuf 二进制编码以字段编号等信息识别字段，不能复用已经使用过的编号。删除字段后应保留相应编号，必要时保留名称，防止未来把旧数据解释成新含义。下面是 proto3 教学片段，展示保留和显式存在性，不是完整可编译应用：

```proto
syntax = "proto3";
message OrderAccepted {
  reserved 4;
  reserved "legacy_channel";
  string order_id = 1;
  int64 amount_minor = 2;
  string currency = 3;
  optional string sales_channel = 5;
}
```

显式存在性让应用区分未设置与设置为空字符串；普通标量的隐式默认值不能自动提供这种区分。具体生成 API 受语言和版本影响。新增枚举值时，旧程序可能遇到未知数值或无法进入既有 switch 分支，应定义未知值处理，而非崩溃或误映射为成功状态。

二进制线协议兼容不等于 JSON 映射兼容，也不等于源码 API 兼容。中间服务把消息转成 JSON 或手工复制字段时可能丢弃未知字段；不要假设所有转换链都像原生二进制解析器一样保留信息。更改字段类型、单值与重复字段或 oneof 归属需要专门评估，不能仅按“线类型看起来相似”批准。

### 5.3 JSON Schema：验证范围与开放内容

JSON Schema 描述 JSON 值的验证规则，不自动提供 Avro 那样的 Writer/Reader 解析过程。增加字段是否被旧消费者接受，取决于旧验证器是否允许额外属性和应用解析行为；若旧 Schema 关闭额外属性，新增字段可能被拒绝。

default 在 JSON Schema 中通常是注解信息，不能假定验证器会自动填充业务对象。把新字段加入 required、收紧数值范围、删除允许的枚举值，都会使原先有效的数据变无效；兼容判定还受 Schema 草案、Registry 和验证器实现影响，应固定并测试。

所以“增加带 Default 的 Optional Field”是常见演进思路，不是跨格式的自动安全定律。要分别检查旧数据如何被新程序读取、新数据如何被旧程序读取，以及缺失值进入业务逻辑后的含义。

## 6. 结构通过，语义仍可能破坏

结构兼容只能覆盖可表达和实际检查的约束。金额单位、事件完成条件、字段精度、枚举含义和用户权限都是契约的一部分。例如仍使用 amountMinor 整数字段却把值改为主单位，会使消费者误算；扩大 string 的格式范围也可能破坏依赖固定格式的应用。

事件应写明正反例、边界与不承诺内容。例如 OrderAccepted 不承诺已支付，currency 使用约定代码，未知渠道不推断为网页。消费者只能依赖明确承诺的字段与时序，不应从未文档化的 Header、对象序列化顺序或生产者内部类名推导业务逻辑。

容忍未知字段是允许演进的解析策略，不等于忽略未知业务动作。对于展示信息可保守显示未知状态；对于资金命令，不认识的操作类型应隔离或拒绝，不能静默确认。不同安全等级的消费者可以有不同处理，但须写清并可观测。

契约 Owner 应负责语义说明、变更审查、事故联系与退役决定。统一平台负责格式规则和工具，领域团队负责事实含义，消费团队验证自己的业务假设；不能把所有责任推给 Registry 管理员。

## 7. 版本策略：何时原位演进，何时新事件

优先在同一事件类型上做兼容增量变化，例如增加可选渠道说明。每加一个字段就建 Topic v2，会增加订阅、权限、保留、监控和迁移成本，也使长期重放更难管理。Schema 结构版本、事件语义版本和 Topic 版本可以独立变化，不应机械绑定。

事实含义或数据模型真正改变时，应考虑新 Event Type 或明确的新语义版本。例如把“已受理”替换为“已确认”应作为不同事实，不能只把 schemaVersion 加一就假设旧消费者理解。物理 Topic 是否拆分还取决于权限、保留、容量与迁移隔离，而非仅取决于版本数字。

迁移期双发必须管理双写可靠性和重复业务。可在本地事务中保存同一业务变化对应的发布意图，再由可靠机制发送两个表示；两个目标不一定同时可见。定义共同业务关联键和每个逻辑事件的身份，消费者避免同时订阅两种表示后重复扣库存。不能为了“新旧对齐”把所有通知重新发两遍。

双发不是无限期状态。需要迁移清单、观测窗口和退役条件：消费者升级并确认、旧积压处理完或有恢复方案、回滚窗口结束、历史解析能力保留。达到条件后停止旧生产，再按保留与审计要求退役，不能先删旧 Schema 再等待消费者报错。

## 8. Consumer Visibility 与契约测试

消费者可见性（Consumer Visibility）是知道谁在读取、用哪些字段、运行哪个版本、积压多久及负责人是谁。Broker 的消费组列表只能提供部分证据，离线导出、归档重放、临时分析和镜像消费者可能不在当前活跃列表。需要订阅登记和团队确认，不能因为“最近没有流量”就认定无人使用。

契约测试（Contract Test）应包含旧数据—新读者、新数据—旧读者的矩阵，并检查解析后的业务结果。样本不仅要有正常值，也要有缺失/null/零、未知枚举、最大金额、时区、被删除字段以及历史异常值。只测试当前生产者生成的最新消息，会遗漏实际保留的旧版本。

CI 可拉取获批历史 Schema，验证候选兼容，再运行消费者样本测试。生产发布前应注册或确认 Schema 可用、验证权限与客户端序列化格式，避免代码上线后才发现 Registry 拒绝。具体注册自动化和访问策略需按组织设计，不能让任意应用自动创建新 Subject 来绕过检查。

提供 Sample、Changelog、Deprecation 与 Sunset 的完整链条：样本帮助复现，变更记录说明新增字段与语义，弃用通知给迁移窗口，Sunset 是停止支持的明确条件与时间。保留联系人、依赖清单及验收结果；只有“文档已发”不足以证明消费者完成迁移。

Lag 要按业务解释。消费者落后数天可能仍在读取旧 Schema，也可能在升级后首次遇到新结构；应按消息版本观测解析失败、处理成功和最老未完成年龄。旧版本流量归零不等于历史不会再被重放。

## 9. Upcasting：保留原始事实，转换内部表示

Upcasting 在读取旧事件时，把其表示转换为当前应用内部模型，而不覆盖原始事件。它适合长期保留或事件溯源中的历史演进；例如 v1 没有 salesChannel，转换时设为明确的 Unknown，而不是伪造历史来源。

转换可形成 v1→v2→v3 的链，也可按版本直接转换到内部模型。链便于局部演进但可能积累成本和复杂性，直接转换减少层数却增加维护分支。选择需考虑历史版本数、重放吞吐、可测试性与维护责任，不能无限堆叠转换而不测恢复时间。

转换应尽量纯粹、确定且可重复：同一原始事件和转换版本得到同一结果。读取今天的客户地址来补昨日订单地址会改变历史含义，也让重放结果随时间变化。若旧事件确实没有必要信息，应表示未知、引用有时间语义的历史证据，或走明确的数据修复流程。

Upcaster 不能修复所有语义破坏。若旧字段只保存含税总额，新模型要求税率和未税额，而没有其他权威信息，不能凭空拆分。需要保留旧表示的处理能力、定义信息缺失策略或增加更正事实；代码能构造新对象不代表数据真实。

测试所有保留且允许重放的历史版本，并记录转换结果不变量。重复处理不能重新触发不必要的外部副作用，转换层也不要发送邮件或扣款。性能优化可缓存解析元数据或预计算只读投影，但必须保留原始数据和可追溯转换版本。

## 10. 发布、回滚与故障处置

一个可执行迁移顺序是：梳理读写者和历史范围，明确兼容方向与语义，加入样本和历史矩阵，注册候选结构，部署兼容读者，再逐步启用新写法，监控结果并完成旧版本退役。若只具前向兼容而采用生产者先行，也须证明旧读者行为正确；不能套固定流程而不验证方向。

回滚前要检查已经写出的数据。若新生产者发出了旧消费者不能解析的记录，仅回滚生产者不移除这些记录，旧消费者恢复后仍可能失败。需要回滚兼容的读者、关闭新功能、修复隔离记录或部署桥接转换，不能把“应用版本回退成功”当数据恢复完成。

未知 Schema ID、Schema 被删、权限失败、坏数据和业务校验失败应分别分类。前几类可能是配置与依赖故障，坏数据可能需隔离，业务拒绝可能是正常终态。不要全部无限重试，也不要全部跳过并提交消费进度。

Registry 和样本存储涉及敏感结构与数据，需最小权限、变更审计和备份。真实样本应脱敏且保留边界特征，不能为了方便测试把用户完整信息复制到公共仓库。安全与保留约束同样适用于历史事件和 Upcasting 证据。

## 11. 面试完整回答与追问

### 11.1 Schema Registry 能保证事件兼容吗？

回答：“它按选定格式、Subject 和模式自动检查结构关系，帮助定位 Schema 与解析数据，但不理解所有业务含义。我仍需明确金额单位、事实完成条件、字段缺失语义和消费者依赖，用历史样本与业务断言测试，并由领域 Owner 审查语义变化。”

追问：字段类型不变为什么还会破坏？整数金额从分改成元、accepted 从受理改成完成，结构都可能通过，消费者决策却会错。

### 11.2 Backward、Forward、Full 怎样影响发布？

回答：“Backward 是新读者读旧数据，通常支持先升级读者；Forward 是旧读者读新数据，支持评估生产者先行；Full 同时检查两个方向。还要看是否检查全部历史版本，以及混合部署与回滚读取已经写出的新数据是否安全。”

追问：Backward 检查通过就可以让新生产者上线吗？不一定，旧消费者可能尚在运行且不能读新数据，需要完成读者迁移或额外证明相反方向安全。

### 11.3 新字段有默认值是否一定安全？

回答：“不一定。Avro 默认值用于读取缺失字段，Protobuf 有存在性和字段编号规则，JSON Schema default 通常不自动填值。即使解析成功，默认 WEB 也可能伪造旧订单渠道，所以要按格式和真实语义验证。”

追问：Protobuf 删除字段后能否复用编号？不应复用，应保留，避免旧二进制被解释成新含义；经 JSON 转换还需另测兼容和未知字段处理。

### 11.4 如何管理事件 v2 迁移与重放？

回答：“兼容变化优先同类型演进，真正语义变化明确新事实契约。双发期用可靠意图、关联键和消费去重管理两个表示，确认读者、积压、回滚和历史保留后退役。历史读取用确定性 Upcasting 保留原始事实，并测试所有允许重放的版本。”

追问：缺少历史信息能否查当前数据库补？只有它符合契约和时间语义时才可，不能用今天地址伪造昨日地址；无法恢复应明确未知或修复流程。

## 12. 扫雷自测与完整答案

1. **Schema Version 与订单版本相同吗？** 不同，前者描述结构，后者描述同一聚合状态演进，不能用结构版本判断订单事件顺序。
2. **Registry ID 能否跨环境直接当业务版本？** 不能假定。注册范围和编号分配依产品及环境，应通过受控映射定位。
3. **Backward 的方向是什么？** 新 Reader 读取旧 Writer 数据，因此只检查该方向不能证明旧消费者可读新数据。
4. **Full 是否等于语义完全不变？** 不是，它检查结构双向关系，不知道金额单位、权限和业务承诺是否变化。
5. **只与最近 Schema 兼容是否足够重放全部历史？** 不够，应显式传递检查与历史矩阵，覆盖允许保留和重放的版本。
6. **Optional nullable 字段必然有读取默认值吗？** 不必然。允许 null 和缺字段默认是不同约束，需按格式验证。
7. **JSON Schema default 是否必然自动填入对象？** 不是，它通常是注解，实际填充属于工具行为，不能代替应用缺失值设计。
8. **金额字段仍是整数，改单位是否安全？** 不安全，结构未变但结果可能按数量级误算，必须明确单位和迁移。
9. **每加一个字段都创建 Topic v2 合理吗？** 通常增加不必要迁移和运营成本，应先尝试兼容演进；权限、保留或语义变化才支持独立拆分理由。
10. **双发新旧事件是否可能重复业务？** 会，消费者同时读取两种表示可能重复执行，需要共同业务关联、清晰逻辑身份与幂等。
11. **Upcaster 能否用当前地址填历史地址？** 不能无条件这样做，当前事实不等于历史事实，应保留未知或使用可证明的历史证据。
12. **回滚生产者能否消除新 Schema 消息？** 不能，已写数据仍可能被读取，应验证读者回滚兼容与隔离恢复，而非只回退代码。

## 13. 速记、一手来源与验证边界

- Contract 包含结构、语义、时序、缺失值与运营责任。
- Backward 新读旧，Forward 旧读新，Full 双向，Transitive 关注历史范围。
- Avro 默认解析、Protobuf 编号与存在性、JSON Schema 验证规则不能混为一谈。
- 兼容字段优先同类型演进，语义变化明确新事实；Topic 不随字段机械加版本。
- Consumer 清单、字段依赖、Lag、样本矩阵、Changelog、弃用和退役共同闭环。
- Upcasting 转表示不改原事件，不凭空补事实；回滚要检查已写数据。

一手资料于 2026-12-09 核验：[Confluent Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html)、[Protocol Buffers proto3 Guide](https://protobuf.dev/programming-guides/proto3/)、[Apache Avro 1.12.0 Specification](https://avro.apache.org/docs/1.12.0/specification/)。Confluent 规则属于该 Registry 实现，其他产品需核对模式、Subject 与格式支持；Protobuf 示例限定 proto3，不把 Editions 或所有语言 API 假定相同。Avro 说明以 1.12.0 为参考，在线文档与客户端需按部署版本核验。

所有案例均为虚构教学设计。已静态核对原知识点全部覆盖、所有正文自足性、兼容方向与发布回滚一致性、示例字段及Markdown围栏标题链接；未运行Registry、Avro解析、protoc、消费者或重放实验，不将示例视为生产验证。
