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
| use.latest.version=true | auto.register.schemas=false 时选择最新注册结构；latest.compatibility.strict=true（默认）会检查最新版对对象派生 schema 的 backward 兼容，false 跳过此检查；不能靠它自动迁移任意数据 |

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

compatibility 接口返回 is_compatible 布尔值，可用 verbose 查看诊断；不等于注册。register 成功响应例如 {"id":85}，不兼容常为 HTTP 409，格式无效可能 422；Not Found、权限失败、5xx 应区分。即使测试通过，也可能有并发注册或配置变更导致实际注册失败；注册是最后一次实际校验。不能忽略 HTTP 状态，也不能只拿 latest 的一次测试替代所有历史版本矩阵。注册检查按实际 subject 兼容配置执行。Confluent 7.9 还提供 POST /compatibility/subjects/orders-value/versions?verbose=true（不带末尾版本号），在 TRANSITIVE 模式下检查所有此前注册版本、非传递模式仅检查最新版；若要显式检查历史版本，可列版本后逐个调用接口并执行真实读写组合测试。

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

## 4. Avro：Writer Schema 决定怎样读字节，Reader Schema 决定怎样构造对象

### 4.1 完整 record 与两种编码

保存 W1 为 Order-v1.avsc：

```json
{
  "type": "record",
  "name": "OrderAccepted",
  "namespace": "commerce",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "amountMinor", "type": "long"},
    {"name": "currency", "type": "string"}
  ]
}
```

保存 W2 为 Order-v2.avsc：

```json
{
  "type": "record",
  "name": "OrderAccepted",
  "namespace": "commerce",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "amountMinor", "type": "long"},
    {"name": "currency", "type": "string"},
    {"name": "salesChannel", "type": ["null", "string"], "default": null}
  ]
}
```

Avro 原始二进制 record 没有字段名或每字段 ID，依 Writer Schema 的字段顺序拼接编码。整数采用 ZigZag（把 0,-1,1,-2,2 映射为 0,1,2,3,4），再采用变长编码（Varint）：每字节低 7 位为数据，最高位表示后面是否还有字节。1250→2500；2500=19×128+68，编码为 c4 13（68 加 continuation bit 128；19 是最后字节）。string 先编码 UTF-8 的字节长度（以 Avro long 表示），再写字节；null 本身不占字节。union 先写选中的分支下标（从 0 开始的 Avro long），再写分支内容。

| Encoder 输入 | Avro 原始 payload（不含 Registry 前缀） |
| --- | --- |
| W1 A,1250,EUR | 02 41 c4 13 06 45 55 52 |
| W2 A,1250,EUR,null | 02 41 c4 13 06 45 55 52 00 |
| W2 A,1250,EUR,WEB | 02 41 c4 13 06 45 55 52 02 06 57 45 42 |

为什么 W2 的 null 仍有一个 00？它不是 null 值的内容，而是 union 的分支编号。旧 W1 没有这个字节；不能用 W2 的布局直接硬读 W1 数据，否则可能读到结尾错误。必须首先获得 W1（ID 42），才能正确解析旧 bytes。

### 4.2 Reader/Writer 解析算法与常见反例

以 R2 读 W1 为例：首先匹配 record fullname commerce.OrderAccepted；遍历 W1 字段，根据各自编码读出 A/1250/EUR；依字段名匹配 R2，发现 R2 多出 salesChannel，使用 R2 的默认 null。实际 Avro 库可以流式跳过不用的字段，不要求构造一个完整的旧对象。R1 读 W2 则按 W2 布局消费包括 union 的字节，忽略 R1 未定义的 salesChannel。两个方向都能读。

| Writer 数据 | R1 输出 | R2 输出 |
| --- | --- | --- |
| W1 A/1250/EUR | A/1250/EUR | A/1250/EUR/null（reader default） |
| W2 A/1250/EUR/WEB | A/1250/EUR（丢弃额外字段） | A/1250/EUR/WEB |
| W2 A/1250/EUR/null | A/1250/EUR | A/1250/EUR/null（实际写了 null） |

继续改变条件（各行是独立候选）：

- R2 的 salesChannel 允许 null 但无 default：读取 W1 时该字段不存在且无默认值，不能仅因可空就成功。默认值负责 schema resolution，不是删除字段编码的许可；某些写入 API 会替用户填值，但规范仍按 Writer Schema 编码该字段。
- R2 默认 "WEB" 且设计为 string：读取旧记录可得到 WEB，但旧订单本来未采集渠道，分析结果错误。设计应使用 null/UNKNOWN 并在业务代码检查。union 默认值需符合所用规范和库版本；null-first + default null 是常见跨版安全写法，而不是认为 null 与缺失相同。
- 把 amountMinor 从 int 改为 long：新 long 读旧 int 可以提升，旧 int 读新 long 不是 Avro schema resolution 允许的反方向，即使某个小数值可装入 int。若将 string 改 long 不能靠内容恰好是数字自动转型。
- 更换字段顺序：只要双方拿到真实 Writer Schema，匹配按名称进行，重排本身不要求重写旧数据。若丢失了 Writer Schema，按新布局猜测则可能读错。
- 改 orderId 为 orderKey：在新读者字段上声明 aliases:["orderId"] 可供支持别名解析的实现读取旧字段；旧读者不知道新别名，不能证明反方向兼容（尤其是无默认值时）。record fullname 也需处理类型别名，不是类名任意修改。
- enum 增加新值：旧 Reader 若没有该 symbol 且无 reader enum default，会报解析错误。若旧 Reader 定义合法 UNKNOWN enum default，可能解析到 UNKNOWN；业务端必须能识别它。删除 union 分支也要检查历史数据是否选中该分支。

在 Java 中可用 Avro 1.12.0 的 GenericDatumWriter/GenericDatumReader 明确传入两个 Schema，而非简单读取最新 ID。示例片段（需 Apache Avro 依赖及上述两个文件，本轮未运行真实 Avro 库）：

```java
Schema w = new Schema.Parser().parse(new File("Order-v1.avsc"));
Schema r = new Schema.Parser().parse(new File("Order-v2.avsc"));
GenericRecord old = new GenericData.Record(w);
old.put("orderId", "A");
old.put("amountMinor", 1250L);
old.put("currency", "EUR");
ByteArrayOutputStream out = new ByteArrayOutputStream();
BinaryEncoder enc = EncoderFactory.get().binaryEncoder(out, null);
new GenericDatumWriter<GenericRecord>(w).write(old, enc);
enc.flush();
BinaryDecoder dec = DecoderFactory.get().binaryDecoder(out.toByteArray(), null);
GenericRecord result = new GenericDatumReader<GenericRecord>(w, r).read(null, dec);
assert result.get("salesChannel") == null;
```

所需 import 来自 java.io、org.apache.avro.Schema、org.apache.avro.generic 和 org.apache.avro.io；assert 需 JVM -ea 或测试框架。预期 result 字段来自 R2。如果只传 w 不传 r，得到的是旧结构的 GenericRecord；如果错误地用 r 同时充当 writer 和 reader，丢失正确布局。Confluent 经典前缀不是 Avro Object Container File（后者有独立的文件头和嵌入 schema）。

## 5. Protobuf：Field Number 是长期 Wire Contract

### 5.1 Key、Wire Type 与字节推演

proto3 的字段二进制 key = (field_number << 3) | wire_type，使用无符号 varint 写出。string 属于 length-delimited (wire type 2)，后接字节长度和内容；int64 的非负值直接用 varint（不同于 Avro 的 ZigZag；Protobuf sint64 才用 ZigZag）。

旧 .proto（W1）：

```proto
syntax = "proto3";
package commerce;
message OrderAccepted {
  string order_id = 1;
  int64 amount_minor = 2;
  string currency = 3;
  string legacy_channel = 4;
}
```

新 .proto（W2）：

```proto
syntax = "proto3";
package commerce;
message OrderAccepted {
  reserved 4;
  reserved "legacy_channel";
  string order_id = 1;
  int64 amount_minor = 2;
  string currency = 3;
  optional string sales_channel = 5;
}
```

| 项目 | 字节 | 推导 |
| --- | --- | --- |
| order_id=A | 0a 01 41 | (1×8+2)=10，length=1，A |
| amount_minor=1250 | 10 e2 09 | (2×8+0)=16，1250=9×128+98 |
| currency=EUR | 1a 03 45 55 52 | (3×8+2)=26，length=3 |
| legacy_channel=WEB | 22 03 57 45 42 | (4×8+2)=34 |
| optional sales_channel 显式空串 | 2a 00 | (5×8+2)=42，length=0 |

字节顺序是教学示例；Protobuf 序列化不应依赖跨语言/跨版本固定字段顺序。新 W2 解析旧含 #4 的 bytes 时，不认识编号 4，可作为 unknown field 保留（正常 proto3 二进制解析/重序列化），不会自动成为 #5。如果错误地把编号 4 重新定义成 string shipping_method，旧值 WEB 会按相同 wire type 被解读为 shipping_method=WEB，而非一定报错。reserved 让编译器阻止重新声明这些字段编号/名称。删除字段不能回收编号，尤其有保留历史数据时。字段改名且编号不变可能保持二进制可读，但会改变 JSON 名称或生成源码 API；不同类型同 wire type 也不证明业务值安全，比如 int32 读取较大 int64 值的风险。

### 5.2 Presence、Unknown Fields 与枚举

对于由 proto3 optional 生成的 Java API（现代 protoc 支持 proto3 optional；早期版本支持不同），用 hasSalesChannel() + getSalesChannel() 分开判断：

| Writer 的操作 | Wire #5 | Reader has/get |
| --- | --- | --- |
| 没有调用 setter | 不出现 | false / "" |
| setSalesChannel("") | 2a 00 | true / "" |
| setSalesChannel("WEB") | 2a 03 57 45 42 | true / "WEB" |
| clearSalesChannel() | 不出现 | false / "" |

若去掉 optional 使用普通 proto3 string，则隐式 presence 通常只保留值，缺失与默认空串无法通过普通生成 API 区分，设置为默认值时也通常不会写出。假设 patch 服务以空串表示清除、缺失表示不更新，隐式 presence 就不足以承载这两个不同动作。optional 不是自动验证业务必填，仍需显式业务判定。

旧消费者未知字段可以通过二进制消息对象再序列化保留，但中间层转成 ProtoJSON 或字段逐一复制到新消息时可能丢失。例：W2 写 #5 WEB，W1 旧中继只复制 #1–3 后转发，W2 下游读回时 hasSalesChannel=false，不能假设“旧服务不认识的字段一定会完好”。ProtoJSON 默认通常拒绝未知属性，某些 parser 提供忽略选项，忽略并不等于转发保留。枚举增加新数值（如 UNKNOWN=0, WEB=1 后增加 MOBILE=2）时，proto3 open enum 可保留新数值，旧 Java 生成 API 可能以 UNRECOGNIZED 返回未知 symbol，数值 API 可读取 2；应用应走明确未知策略，不能悄悄把 2 映射为 WEB。具体语言和枚举语义核对实际生成 API。oneof 改动、单值与 repeated 互换以及 wire type 变化另须专项测试，不能用“protobuf 一定向前向后兼容”概括。

### 5.3 实际隔离实验：字节计算

以下 Python 代码仅实现本节有限范围的字节计算（正常非负 varint、64 位 Avro long、UTF-8 string 与 Protobuf LEN 字段），用于检查手工推演；不是生产 codec，不处理任意恶意/截断或溢出输入，不实现完整 Avro schema resolution、Protobuf parser 或 Registry。

```python
def uvarint(n):
    assert n >= 0
    out = bytearray()
    while n >= 128:
        out.append((n & 127) | 128)
        n >>= 7
    out.append(n)
    return bytes(out)

def take_varint(buf, pos):
    n, shift = 0, 0
    while True:
        b = buf[pos]
        pos += 1
        n |= (b & 127) << shift
        if b < 128:
            return n, pos
        shift += 7

def avlong(n):
    return uvarint((n << 1) ^ (n >> 63))

def take_long(buf, pos):
    n, pos = take_varint(buf, pos)
    return (n >> 1) ^ -(n & 1), pos

def avstr(s):
    b = s.encode()
    return avlong(len(b)) + b

def take_str(buf, pos):
    n, pos = take_long(buf, pos)
    assert 0 <= n <= len(buf) - pos
    return buf[pos:pos+n].decode(), pos+n

payload = avstr("A") + avlong(1250) + avstr("EUR")
wire = b"\x00" + (42).to_bytes(4, "big") + payload
assert wire.hex(" ") == "00 00 00 00 2a 02 41 c4 13 06 45 55 52"
order, p = take_str(payload, 0)
amount, p = take_long(payload, p)
currency, p = take_str(payload, p)
assert (order, amount, currency, p) == ("A", 1250, "EUR", len(payload))
# B writer adds union [null,string]: index 1 then string
assert (payload + avlong(1) + avstr("WEB")).hex(" ") == (
    "02 41 c4 13 06 45 55 52 02 06 57 45 42")
print("avro-prefix", wire.hex(" "), "decoded", order, amount, currency)

def length_field(number, value):
    b = value.encode()
    return uvarint((number << 3) | 2) + uvarint(len(b)) + b

proto = length_field(1, "A") + uvarint(2 << 3) + uvarint(1250) + length_field(3, "EUR")
assert proto.hex(" ") == "0a 01 41 10 e2 09 1a 03 45 55 52"
assert length_field(4, "WEB").hex(" ") == "22 03 57 45 42"
assert length_field(5, "").hex(" ") == "2a 00"
print("proto", proto.hex(" "), "field4", length_field(4, "WEB").hex(" "),
      "present-empty", length_field(5, "").hex(" "))
```

实际在 Python 3.12.16 执行通过：Avro 前缀 00 00 00 00 2a，payload 解码为 A 1250 EUR；Protobuf 本体 0a 01 41 10 e2 09 1a 03 45 55 52，#4 WEB 为 22 03 57 45 42，#5 显式空为 2a 00。真实 Avro/Protobuf 库、protoc 和 Registry 本轮不可用，相关兼容表、API 与生成类行为为规范和官方资料核对，不声称集成实测。

## 6. JSON Schema：验证的是实例集合，不是自动补全模型

Draft 2020-12 中，properties 描述存在时如何验证属性；required 才要求出现；additionalProperties 决定未被 properties/patternProperties 匹配的属性是否被允许。default 是注解，通常不改变输入对象。以老接口只要求 id 字符串为例：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {"id": {"type": "string"}},
  "required": ["id"],
  "additionalProperties": false
}
```

构造 S2：保留 S1，增加 channel 属性 {"type":"string","default":"WEB"}，不加入 required。再构造开放版本：将 S1、S2 的 additionalProperties 均改为 true。

| JSON 实例 | S1 closed | S2 closed | S1 open | S2 open |
| --- | --- | --- | --- | --- |
| {"id":"A"} | ✓ | ✓ | ✓ | ✓ |
| {"id":"A","channel":"WEB"} | ✗ | ✓ | ✓ | ✓ |
| {"id":"A","channel":7} | ✗ | ✗ | ✓ | ✗ |
| {"id":"A","channel":null} | ✗ | ✗ | ✓ | ✗ |

封闭 S1 下新增可选字段：旧实例都能通过新验证（backward 方向的实例集合包含关系），但新实例含 channel 时被旧验证拒绝。开放 S1 下：旧 schema 原来允许 channel=7，新增同名 string 属性反而缩小可接受集合，backward 不成立；所有 S2 实例满足开放 S1，则 forward 方向成立。这里是实例集合推演，不是声称某版本 Registry 的 schema compatibility checker 对任何 JSON Schema 都能完全判定集合关系。Registry 支持的草案、策略（不同版本有差异）、serializer 是否实际启用实例验证均需另验。

若 channel 加入 required，则第一行失败，default 不会补入 WEB。若 type 改成 ["string","null"]，第四行可通过新 closed schema，但缺失依旧允许，除非 required。数值范围、枚举、正则、联合规则也会收紧或拓宽集合；不能看到 optional 就判断所有格式兼容。

以下实测使用 jsonschema 4.26.0 / Python 3.12.16，在本地无网络的隔离环境运行（schema 已内嵌）：

```python
from copy import deepcopy
from jsonschema import Draft202012Validator as V

def schema(closed, channel):
    props = {"id": {"type": "string"}}
    if channel:
        props["channel"] = {"type": "string", "default": "WEB"}
    return {"$schema": "https://json-schema.org/draft/2020-12/schema",
            "type": "object", "properties": props,
            "required": ["id"], "additionalProperties": not closed}

schemas = [schema(True, False), schema(True, True),
           schema(False, False), schema(False, True)]
for s in schemas:
    V.check_schema(s)
rows = [{"id": "A"}, {"id": "A", "channel": "WEB"},
        {"id": "A", "channel": 7}, {"id": "A", "channel": None}]
expected = [[True,True,True,True], [False,True,True,True],
            [False,False,True,False], [False,False,True,False]]
actual = [[V(s).is_valid(row) for s in schemas] for row in rows]
assert actual == expected
assert rows[0] == {"id": "A"}
required = deepcopy(schemas[1])
required["required"].append("channel")
assert not V(required).is_valid(rows[0])
nullable = deepcopy(schemas[1])
nullable["properties"]["channel"]["type"] = ["string", "null"]
assert V(nullable).is_valid(rows[3])
print("json matrix", actual, "default did not mutate input; required and null assertions passed")
```

输出为四行布尔矩阵，与上表一致；required、nullable、default 不改变输入的断言全部通过。需要特别区分 JSON Schema validator 和应用 mapper：即使验证器接受未知字段，某个严格反序列化器仍可能拒绝；验证器接受 null，业务代码若直接调用 string 方法也会失败。实际发布应以两级测试（结构 + 业务对象处理）确认。

## 7. 事件演进与迁移：把兼容检查转化成部署条件

### 7.1 何时保留同一事件类型，何时独立定义

| 需求 | 选择及推理 |
| --- | --- |
| 增加 salesChannel（旧值未知） | 同 OrderAccepted、同 Subject，采用适合格式的可选字段及默认语义。旧通知消费者不需要改订阅。 |
| 无法兼容地替换金额表示 | 保留原 amountMinor 作为过渡，新增明确单位字段并定义一致性断言；若不能表达等价事实，则建立独立契约并迁移。 |
| 将“受理”变成“库存已预留且支付成功” | 新 Event Type（如 OrderConfirmed），不同业务事实与 eventId；原事件保持不变。 |
| 付款数据只有财务组能读 | 独立授权/Topic 可能合理，即使同编码兼容；不让其他 consumer 仅靠忽略字段来“隔离”敏感数据。 |

Topic 不必随 schemaVersion 增加。每建一个 Topic，需配置保留、ACL、订阅、监控，处理可能跨 Topic 失序的问题。当安全隔离、保留策略或吞吐隔离确实不同才有充分理由。对同类型在同 Topic 支持多版可减少操作面，但依赖各读者正确处理保留的数据和顺序；不要给消费者突然换 Topic 并假定原 offset 可直接迁移。

### 7.2 Rolling deployment 和 rollback：新写入的数据不会随代码消失

假设第 3 节只有 backward 的 W2（删除无默认的 amountMinor），既有消费者 C1 通知与 C2 库存，均是 R1。C1 处理到 100，C2 断线停在 99；Topic 保留 90 天。部署时间线：

| 时刻 | Writer | C1 | C2 | 数据与结果 |
| --- | --- | --- | --- | --- |
| t0 | W1 | R1 | R1（离线） | offset 100=W1 |
| t1 | W1 | R2 | R1（离线） | C1 可读取旧 W1；C2 将来仍需更新 |
| t2（错误） | W2 | R2 | R1（恢复） | offset 101=W2；C2 在读取 101 时缺 amountMinor 而失败 |
| t3 | 回滚 W1 | R2 | R1 | offset 102=W1；101 仍在，C2 依旧可能卡住 |
| t4 | W1 | R2 | R2 | R2 可解析旧 100、102 及新 101，但库存原有业务若需要金额，仍须迁移模型 |

正确做法：先审查 C1 与 C2 的业务依赖，若 C2 仍需金额，此方案即使 R2 技术可读也不能删除字段。可以先采用 full 兼容的增量方案，或先提供新事实/替代字段并改消费者；确认所有读者版本（包括灾备镜像、离线 job）及所需历史范围，部署在写入边界之外运行的读者，最后 feature flag 切换 Writer。

若只具 forward，旧读者能读新 Writer，但 R2 在读取保留的 W1 时可能失败。所谓 producer-first 只解决在线交叉方向，不解决历史；可先迁移/转码或建立能同时解析两版的 reader adapter。两方向暂时都需要（滚动回滚窗口），优先 FULL_TRANSITIVE 或有证据的桥接方案。全兼容仍不是“随便发”：金额单位、未知枚举及业务状态必须保留含义。保留 90 天只表示在线数据范围，若归档保留 3 年，还需能够恢复那批 Schema。

### 7.3 双发的身份与失败窗口

当必须迁移不兼容的同一受理事实，可并行发送 V1 表示和 V2 表示。设数据库一次事务提交订单 A 的聚合版本 3 与发布意图 M；业务事件身份 E（或另设同一 operationId）对同一事实保持稳定。目标 A=orders-old，B=orders-new。发布器为每个目标分别记录完成标志。

| 操作 | outbox A/B | 结果 |
| --- | --- | --- |
| DB 提交 | pending/pending | 业务变化及两个意图持久化 |
| A Broker ack | delivered/pending | 旧订阅者看到旧表示，新订阅者暂时没看到 |
| 发送 B 后连接断开（ack 丢失） | delivered/pending | B 可能已经写入 |
| 重试 B，收到 ack | delivered/delivered | B 可能出现重复；两个版本均能对外可见但非原子同时 |

采用同一 eventId 表示同一逻辑事实（或按消费者的 effectId=业务意图及效果类型做去重）；如果系统要求不同事件 ID 区分不同表示，则明确 shared operationId。同一个库存 handler 同时消费 A 的 V1 与 B 的 V2 时，必须把“预留一次”的幂等键落在效果层，而非 (topic,offset)；offset 跨 Topic 不可比较。不能用相同键去重两个真正不同事实，如受理和支付成功。Outbox 仅保证意图可靠，不保证跨多个目标的全局原子可见，消费者也需处理延迟、重复与顺序，专题见 [Transactional Outbox 与 CDC](../03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md) 和 [幂等键、去重表](../03-分布式数据一致性/05-幂等键、去重表与一致性校验.md)。

双发成本：流量、存储、订阅及测试矩阵增多（不是简单要求“两个 Topic 一定双倍成本”，大小、保留和消费组数不同）。必须有终止条件，而非永久维持两份契约。退役先停止旧 Writer，再根据实际历史保留和消费者需求停止旧订阅，最后才评估删除结构，不应先删除 schema 试探是否有人报错。

## 8. Consumer Visibility 与 CI：从“有人读”到“证明可以升级”

### 8.1 谁在使用哪些历史与字段

为迁移维护可验证的消费清单（虚构）：

| 消费者 | 可见证据 | 字段/业务依赖 | 发布前判定 |
| --- | --- | --- | --- |
| notify-v2 | group lag=0，部署 R2 | orderId；未知渠道显示“未记录” | R2×历史样本通过 |
| reserve-v1 | 最老积压消息 2 天，部署 R1 | amountMinor 决策 | 不得删除金额；负责人确认后重测 |
| archive-replay | 无常驻 group；每月读归档 | 90 天以上早期 W1 | 从归档抽样、恢复正确 ID 映射及解析器 |

Broker list groups 只能发现部分在线群组；零流量不证明不存在灾备或临时消费者。要求消费团队登记数据集、Owner、依赖字段、版本和测试结果，记录 schema ID/版本解析成功和错误的观察窗口。lag=0 仅说明处理位置接近写入，不能判断某字段是否仍被使用，也不能判断以后是否重放；lag 的时间维度可用最老未处理事件的 age 补充。

### 8.2 Contract Test 的明确输入和预期

至少保留如下 fixture（原始 bytes、writer ID/schema、业务语义预期），不要每次都用最新 serializer 重新生成所谓历史样本：

| Fixture | 必要测试 |
| --- | --- |
| v1 A/1250/EUR，无渠道 | R2 得 unknown；金额 12.50 EUR；不可随机填渠道 |
| v2 B/0/EUR/WEB | R1 读允许结构；零是明确金额而非缺失 |
| v2 C/1250/EUR/null | R2 unknown，不把 null 转字符串 "null" |
| 超出业务金额范围/错误币种 | 结构可能通过但业务按约定拒绝 |
| 新枚举、错误 tenant、不同时间区 | 未知策略/鉴权/时间语义分别明确；不得当作无错误成功 |
| 损坏 bytes/未知 schema ID | 按第 10 节错误类型保留原始记录并安全重试/隔离 |

CI pipeline 的最小闭环：
1. 将候选 schema、事件语义文档及 samples 纳入版本库；读取受控 Registry subject 配置和历史版本。
2. 执行 compatibility API（按指定历史编号及当前模式），再从历史 fixture 与真实 serializer 构造 R2×W1、R1×W2 及跨历史版本的矩阵。注意 Registry 检查只代表结构，测试应覆盖实际消费语言/生成类和 mapper。
3. 对解析后的类型、单位、未知值、订单状态及消费者副作用做断言（例如旧受理事件不能触发发货）。失败阻止发布。
4. 经授权注册，确认实际 ID+Subject+Version，运行冷启动查询和 smoke test 后再启用 Writer；生产账号不允许随意注册无关 subject。
5. 维护 Changelog、Deprecation 与 Sunset：例如 1 月 5 日发布、1 月 12 日所有在线及离线消费者确认迁移、1 月 20 日结束观察/回滚窗口后关闭旧 Writer（假设日期）。若 1 月 19 日发现归档程序仍无法读，则不达 Sunset 条件。即使结束在线支持，仍保留可追溯历史结构供符合保留政策的归档读取。

数据安全：真实 fixture 需脱敏又保留边界特征（租户范围、未知值等），不能把真实订单明细直接复制到共享库。对 Registry 使用 TLS、认证与最小权限；producer lookup、reader fetch、CI register、管理员删除和 policy 变更分权，记录审计。Schema 文本自身可能暴露内部字段设计，归档及样本同样设访问边界。

## 9. Upcasting：用确定性转换读取历史事实

Upcaster 把历史版本转成当前内部模型，不改动原始 bytes。与 Avro schema resolution 的差别：后者处理结构规则，Upcasting 可以由应用显式表达语义（例如 v1 未采集渠道、不是 WEB）。把 schema 身份可靠解析为业务版本后才调用 upcaster；不能仅把 ID=42 当作 v42。

假设版本 1 没有渠道，版本 2 有 salesChannel（null 表示未记录；此教学函数将任何字符串视为已提供，空串是否合法由另外的业务校验决定）。当前内部需要 channelKnown。实现可纯函数化：

```python
def upcast(version, raw):
    if version not in (1, 2):
        raise ValueError("unsupported schema version")
    channel = raw.get("salesChannel") if version == 2 else None
    if channel is not None and not isinstance(channel, str):
        raise ValueError("invalid channel")
    return {"eventId": raw["eventId"], "orderId": raw["orderId"],
            "amountMinor": raw["amountMinor"], "currency": raw["currency"],
            "salesChannel": channel, "channelKnown": channel is not None}

v1 = {"eventId": "e1", "orderId": "A", "amountMinor": 1250, "currency": "EUR"}
v2 = {**v1, "eventId": "e2", "salesChannel": "WEB"}
a, b = upcast(1, v1), upcast(2, v2)
assert (a["salesChannel"], a["channelKnown"]) == (None, False)
assert (b["salesChannel"], b["channelKnown"]) == ("WEB", True)
assert a == upcast(1, v1) and "salesChannel" not in v1
assert upcast(2, {**v2, "salesChannel": ""})["channelKnown"]
try:
    upcast(3, v1)
except ValueError:
    pass
else:
    raise AssertionError("unknown version accepted")
print("upcast", a, b, "unknown version rejected")
```

本地 Python 3.12.16 执行通过：v1 返回 null/False，v2 WEB/True，显式空串仍被识别为已提供，未知版本 3 被拒绝；重复执行不变且原始 v1 不被修改。此实验只验证转换函数，不是 Kafka/数据库端到端重放。

如果今天客户地址由 X 变成 Y，从当前数据库读取 Y 填充去年订单，会使去年同一个 eventId 每次重放结果不同；需要保留订单事件当时记录的地址，或关联有时间语义、可验证的历史快照。旧事件只保存含税 1250 分，没有税率或未税额，转换时不能凭猜测输出税额；保留旧表示/unknown、允许明确的历史数据修复或追加更正事实。转换层不直接发邮件、扣款，只构造内部模型。

选择 v1→v2→v3 链还是每版直接到 current：例如保留 4 个历史版本，链式可以逐版验证，重放 v1 每条需多次转换；直接映射只调用一次但需要为各历史版维护代码和测试。假设要重放 100 万条，有 3 步转换，则最多 300 万次转换调用（不是实测耗时），通过隔离基准确认恢复时间，必要时缓存 schema metadata 或预计算有版本的投影。保留原始 bytes、Schema 及 upcaster 版本，使重放可复现。事件溯源模型与投影见 [CQRS、Event Sourcing](../03-分布式数据一致性/04-CQRS、Event-Sourcing与读写模型分离.md)。

## 10. 故障排查：先确定失败在什么层

假设消费者处理 partition 0 的 offset 100（ID42）和 101（ID85），100 的业务效果已完成，当前下一条待处理为 101。到 101 失败时，先保留原始 bytes、topic、partition、offset、ID、时间、消费者版本、异常类别（日志不记录敏感 payload）。

| 现象 | 验证步骤 | 处理与边界 |
| --- | --- | --- |
| 冷启动 ID85 lookup timeout | 核对 Registry URL、连接、缓存 miss、健康与限流；热实例对 42 可能正常 | 有界重试/暂停该分区；恢复后读 101；不是坏数据 |
| lookup 得 404/不存在 ID | 查同一环境 context、备份、schema/reference 是否硬删除 | 修复映射/恢复 Registry；盲目注册当前 schema 不能保证原 ID85 对应 |
| 401/403 | 验证服务身份、ACL、token 更新 | 修复授权；不因权限失败关闭认证或用管理员 key |
| lookup 成功但 parser 失败 | 看前缀、实际 serializer、Writer/Reader 版本、是否错误使用 latest | 修复 serializer/reader；单独坏 bytes 则隔离，保留原值和记录身份 |
| 解析成功但领域校验失败 | 检查事实条件、币种、范围、未知值、tenant | 明确是正常拒绝还是契约事故，不静默按成功处理 |
| 数据已处理但提交进度失败 | 可能重读 101 | 幂等效果与明确提交顺序，不能单靠 schema version 解决 |

举例：101 的 ID 因 Registry outage 暂时不可用，如果直接提交下一 offset=102，恢复后消费组继续读 102，101 的业务效果未发生。反之永远阻塞 101 也会造成积压。暂时性故障优先暂停并有界重试；确认不可处理且业务允许隔离时，先可靠存储原消息和错误信息，再按约定推进 offset；若隔离存储失败，不能当作已处理。严格顺序场景允许阻塞分区而非绕过。重放隔离消息应使用原业务身份和正确定义的 schema，不再触发已完成效果。具体投递、DLQ 与 offset 参见 [消息顺序、重复消费、丢失处理与死信队列](04-消息顺序、重复消费、丢失处理与死信队列.md)。

备份恢复至少覆盖结构、版本、ID、配置、引用依赖，按实际 Registry 部署流程备份持久状态并执行隔离恢复演习（包括冷客户端读取所有仍保留的旧消息）。Confluent 7.9 默认软删除 subject/version 仍使 schema ID 可用；硬删除需先软删除再 permanent=true，可能移除解码所需的 schema 元数据（还需核实其他 subject 引用）。不要在生产实验这些删除操作；只要历史仍需读取就保留结构和引用。修改 Schema 策略或 ID 映射前，先评估保留数据与消费者；不直接用热缓存测试得出恢复成功。

## 11. 面试练习（非公司官方真题）：按机制继续追问

### 11.1 定义与字节：为何消息只有 ID 就能解析？

**题目：** Confluent 7.9 Avro 收到 00 00 00 00 2a 02 41 c4 13 06 45 55 52，怎么解释？

**答案：** magic=00，4 字节 ID=42；lookup 取 Writer Schema W1，按 schema 顺序解码 length/string A、ZigZag long=1250、EUR。若当前 Reader R2 有销售渠道 default null，解析结果才补该值。不是拿最新 schema 直接猜 bytes。

**追问链：** ID42 能否等于 subject version 42？不能，两者分配与命名范围不同。同一 schema 可复用 ID，另一 subject version 可为 5。换环境？ID 映射需核实。Registry 网络断开为什么一台可用一台不可用？冷热缓存不同；遇到陌生 ID 或启动时的额外 lookup 仍依赖 Registry。

### 11.2 历史兼容：V3 为什么失败？

**题目：** Avro V1 有 x:string、V2 删除、V3 加 x:long default=0，BACKWARD 注册会怎样？

**答案：** 其余不变时 V2 可跳过 V1 的 x；V3 可用默认值读 V2，所以相邻变更可通过。但是 V1 明确存在同名 x:string，V3 优先尝试解析这个字段，不会用默认值掩盖类型不匹配。BACKWARD_TRANSITIVE 应阻断 V3。要根据数据保留时间和重放范围选择模式。

**追问：** 只更新生产者是否安全？旧 R1 读 W2 缺 x，失败；必须先确保消费者及业务迁移。回滚 Producer？已写 W2 还保留在 Topic，不会被回滚擦掉。

### 11.3 API/配置：为什么不能设置 auto.register.schemas=true 就结束？

**答案：** 自动注册让 serializer 在需要时注册它实际构造的 schema；兼容检查作用于其 subject。若策略意外从 TopicNameStrategy 变成 RecordNameStrategy，新 subject 的历史不一定存在，检查约束就不同。生产应提前通过 CI register，禁自动创建，执行 exact writer lookup：auto.register.schemas=false、use.latest.version=false。若 CI compatibility 返回 true 之后并发注册了另一版，实际 register 仍可能失败，应停止发布并读取最新状态。HTTP 200 的 is_compatible=false 也不能视为成功。

### 11.4 格式题：同样增加可选字段，结果一定一样吗？

**答案：** 不一样。Avro Reader 新字段可空且无 default 时读缺字段旧数据失败；proto3 optional string 的 presence 区分缺失/显式空，编号决定 wire identity；JSON Schema closed→closed 增加 channel 后旧 validator 拒绝 channel，open→open 增加约束可能反而拒绝以前合法的 channel=7。需区分注册检查、实例通过、对象反序列化和业务结果四层。

**追问：** Protobuf 删 #4 后能否定义 shipping_method=4？不能，旧 WEB 会被同 wire type 当新含义；reserved 防止重用。将消息转换成 JSON 再还原是否保留未知字段？不能依赖，正常二进制未知字段保留与 JSON 映射是不同协议。

### 11.5 工程选型：何时双发，何时同 Topic 演进？

**题目：** 用户只新增渠道，两个消费者不关心；另有财务事件语义/权限变化。都建 Topic v2 吗？

**答案：** 新增渠道使用 compatible schema 在同类型演进更省订阅与迁移工作；不同事实定义新 Event Type，权限或保留不同则可拆 Topic。双发仅用于必须并行支持的不兼容表示，outbox 保存双方发布意图，两个目标 ack 分开记录。消费者以逻辑事件或效果键去重，而非 topic-offset。收敛条件是所有依赖方通过迁移、无必要旧积压或已制定恢复方案、回滚窗口结束且历史 schema 保留有保障。

### 11.6 恢复题：读者失败能否查数据库补值，然后跳过？

**答案：** 先分类。ID lookup 暂时失败应恢复依赖而不是猜业务值；缺失历史信息可在可证明的历史快照下恢复，不能用今日数据补历史。解析失败需可靠隔离后才按业务语义决定 offset 是否推进。若 handler 已执行副作用但 offset 未提交，重试应靠幂等；upcaster 只构造模型，不触发外部效果。

## 12. 扫雷自测（含答案与理由）

1. **两个 Topic 都使用 ID42，是否代表相同业务消费者？** 不代表。相同 Registry context 下可定位同 schema，但 subject、授权、语义、消费组独立；结构相同不等于事实相同。
2. **schemaVersion=2、aggregateVersion=3 能否用于全局排序？** 不能。前者是契约结构，后者是聚合状态演进；跨聚合或租户不保证排序。
3. **同一受理事件重试应生成新 eventId 吗？** 不应。重试同一逻辑事实保持稳定，否则消费端误当新事实；尝试 ID 另记。
4. **Full 是否等于语义完全不变？** 否。整数从分变元、accepted 从受理变完成都可绕过结构检查。
5. **Avro null union 分支编号为 0、旧消息没有字段。二者 wire 一样吗？** 不一样。新 Writer 写 00 作为 branch index；旧 Writer 无该字节。Reader default 是从不存在的旧字段推导 null。
6. **新增 Protobuf optional string 5 后，旧消息的 #4 是否自动搬到 #5？** 否。字段由编号识别，不会自动从 4 迁到 5。如需保留旧渠道，应明确保留旧字段的读取及转换，且语义相等才映射。
7. **JSON Schema 给 channel default="WEB" 并加入 required，{"id":"A"} 是否通过？** 不通过；default 是注解，不是填值过程。即使去掉 required，也不能让统计把未采集解释为 WEB。
8. **为什么 BACKWARD_TRANSITIVE 不等于只看 latest？** 它比较全部历史结构的对应方向；相邻链成功并不能保证最后一版直接读最初一版，见第 3 节同名 x 类型变化。
9. **每加字段就建 Topic v2 合理吗？** 通常没有必要，兼容增量保留订阅及原 offset 轨迹；独立授权、保留或真实语义变化才支持拆分。
10. **双发 B 收到 timeout，重试是否一定重复？** 不一定，第一次可能未写也可能已写。应使用共享事实/效果身份处理两种可能，不能把 timeout 当明确失败。
11. **Upcaster 能否用今日客户地址恢复去年地址？** 不能无条件这样做。当前状态不是历史事实，结果可能不确定；只使用有效历史证据，否则明确未知。
12. **回滚 Writer 能否消除新 schema 消息？** 不能。已写 offset 101 保留，若旧读者不能读，需兼容 adapter、升级读者或受控隔离/修复。
13. **Schema ID 正常、payload 也解析成功，负金额是否可以直接接受？** 不能。金额领域约束独立于 schema；即使类型为 long，必须按合同检查业务范围与负数是否合法。
14. **Registry 备份只恢复 schema 文本，ID 重分配可以吗？** 不足。已写 bytes 仍引用旧 ID，还需要恢复同一映射与 dependencies；冷热客户端恢复演习是检验手段。

## 13. 速记、一手来源与验证边界

- Contract = 业务事实 + 编码结构 + 缺失值/单位 + 时序与失败约定。
- Subject 是版本及兼容检查范围；Schema ID 定位实际 Writer；eventId 标识事实，aggregateVersion 排聚合演进。
- Backward 新读旧；Forward 旧读新；Full 双向；Transitive 检查历史。可部署性还取决于消费者、已写数据与回滚。
- Avro 按 Writer 布局读 bytes，Reader 按字段名/default 解析；Protobuf key 是编号+wire type，explicit presence 区分默认与缺失；JSON Schema 检查实例集合，不自动填值。
- 兼容增量优先同类型；语义/权限不同明确分离；双发有失败窗口，幂等看业务效果；Upcasting 不造历史。
- 保留历史 schema、ID、references，使用消费者清单和真实读写矩阵；错误按 lookup、解析、业务分层。

一手资料（2026-12-29 核验，正文可独立学习，链接供追溯）：

- [Apache Avro 1.12.0 Specification](https://avro.apache.org/docs/1.12.0/specification/)：二进制编码、default、schema resolution、type promotion、aliases。
- [Confluent Platform 7.9 Schema Evolution and Compatibility](https://docs.confluent.io/platform/7.9/schema-registry/fundamentals/schema-evolution.html)、[7.9 Subject 命名及 Wire Format](https://docs.confluent.io/platform/7.9/schema-registry/fundamentals/serdes-develop/overview.html)、[7.9 Serdes 参数](https://docs.confluent.io/platform/7.9/schema-registry/fundamentals/serdes-develop/index.html)、[7.9 Schema Registry REST API](https://docs.confluent.io/platform/7.9/schema-registry/develop/api.html)：兼容检查、命名策略、经典线格式、API。新版本还可参考 [Confluent current wire format](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html)；不能将新版本选项假定适用于 7.9。
- [Protocol Buffers proto3 guide](https://protobuf.dev/programming-guides/proto3/)、[Encoding](https://protobuf.dev/programming-guides/encoding/)、[Field Presence](https://protobuf.dev/programming-guides/field_presence/)：限定 proto3，不把 Editions 或所有语言 API 假定相同。
- [JSON Schema object](https://json-schema.org/understanding-json-schema/reference/object)、[Annotations](https://json-schema.org/understanding-json-schema/reference/annotations)、[Draft 2020-12 Validation specification](https://json-schema.org/draft/2020-12/json-schema-validation)：额外属性、required、default、实例验证。

实际验证：本地执行第 5.3 节纯 Python 字节计算、第 6 节真实 Draft202012Validator 矩阵及第 9 节 Upcaster 断言，全部通过。Avro/Protobuf 真实库、protoc、Confluent Registry 和消息系统未运行；其片段、矩阵及 curl 为规范/官方文档推演和静态审查，不是生产验证。全文案例均为教学假设。
