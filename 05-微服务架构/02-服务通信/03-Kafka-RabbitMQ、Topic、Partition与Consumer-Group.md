# 03. Kafka/RabbitMQ、Topic、Partition 与 Consumer Group

> 本章目标：能根据实际消息状态而不是产品名称选择中间件，推演 Kafka 的 Partition、Offset、ISR、Consumer Group 和 RabbitMQ 的路由、投递、确认及流控。所有订单、容量与时间数字均为教学假设。Kafka 以 4.1 的普通分区消费组及 Java client 为例，RabbitMQ 以 4.1 AMQP 0-9-1/常规队列为例。

## 1. 首先明确消息生命周期与对象模型

假设订单服务在订单 O42 支付后发布事实 OrderPaid，搜索、分析各有自己的进度，审计希望在修复程序后重读最近 7 天；与此同时发票任务 GenerateInvoice 必须交给某个工作者处理，按地区路由，并区分处理成功与失败。

~~~text
Kafka:
 producer -> topic order-events
              P0: [0:E1][1:E4][2:E6] ...
              P1: [0:E2][1:E3][2:E5] ...
                       |                 |
                search group        analytics group
                自己的 offsets       自己的 offsets

RabbitMQ:
 producer -> exchange invoice (routing key invoice.eu)
                 | binding invoice.eu   | binding invoice.#
                 v                      v
              queue eu-workers        queue audit
              C1 或 C2 处理            A1 独立处理
~~~

| 对象/行为 | Kafka 分区日志 | RabbitMQ 普通常规队列（Classic/Quorum） |
| --- | --- | --- |
| 目的地 | Topic 是多个分区组成的日志 | Exchange 负责路由；Queue 保存待投递/未确认消息 |
| 并发分工 | 相同 group.id 的消费者分配分区；不同 group 独立读取 | 同一 queue 的消费者竞争投递，独立订阅需独立 queue |
| 读取与保留 | 读不删除，保留由时间/大小/压缩策略决定 | 手动 ack 成功后该投递可结束，消息可被删除 |
| 恢复 | 从已提交的 offset 或指定保留范围内位置再读 | 未确认消息在断连等情况下重投；已确认消息通常不再可读 |
| 主要成本 | 多分区、副本、保存窗口、独立组读取网络 | 队列数量、每目标队列消息状态、未确认占用与复制 |
| 选择 | 多用途事件流、CDC、历史重放、分区并行 | 灵活路由、工作队列、每条任务确认、失败隔离 |

RabbitMQ 还有 Streams（保留日志模型），Kafka 也能承接任务分配；不能把特定模型说成产品绝对限制。CDC（Change Data Capture）指从数据库变更生成事件，适合日志式消费；命令与事件的同步/异步选择参见 [上一章](01-同步REST-gRPC与异步消息的选择.md)。只有一个简单队列且不希望维护 Broker 集群时可评估托管 SQS，需检查队列类型、可见性、顺序及计费，业务幂等与积压责任仍存在。不要仅凭产品宣传断言哪个延迟更低；在相同消息大小、确认复制安全语义、批处理和端到端业务延迟下比较。

## 2. Kafka：记录如何进入可定位读取的日志

### 2.1 Topic、Partition、Segment、Offset 的关系

Kafka Broker 是保存/提供分区数据的服务节点；Controller 管理元数据和分区领导权（4.1 为 KRaft 控制面，此处不展开控制器选举）。一个 Topic 有若干 Partition，每个 Partition 自有 offset 空间，常态下由一位 leader 接收 produce，follower 从 leader 拉取复制数据。逻辑日志在磁盘上拆为多个 segment（日志段），配套 offset/time 索引用于定位文件中的位置，不需要从最早记录线性扫描。每个副本存储同一分区的逻辑位置，而不是副本各自生成不同业务编号。

~~~text
order-events: Topic
 P0: offset 0:O42/v1 | 1:O70/v1 | 2:O42/v2
       B1 leader [segment ...] ----> B2 follower, B3 follower
 P1: offset 0:O83/v1 | 1:O83/v2 ...
       B2 leader ...
~~~

offset 2 只定位 P0 的日志记录，不是事件 ID、时间戳、订单版本号，更不能与 P1 offset 1 比较业务先后。消费者 position 是下一条可能读取的 offset，fetch/poll 可跨越空洞（压缩、事务控制记录等）。业务事件应带独立 eventId、aggregateId 和 version。

生产者通常先向 bootstrap.servers 中任一可用地址连接、获取集群元数据（Topic 分区及 leader 地址等），按 key/分区选择目标，然后向相应 broker 发送一批记录。不是所有请求都通过 bootstrap 地址代理。若 advertised.listeners 给客户端不可达地址，bootstrap 握手成功后仍可能无法 produce/fetch；需核对客户端网络和元数据公布地址。Leader 切换时客户端刷新元数据、在总时限内重试，原发送可能已成功，故另需下节的幂等/确认设计。

### 2.2 Retention 与 Compaction：消费不是删除

设 P0 最初保留 offset 0~99，group search 提交20、analytics提交80。search 一直不运行，Kafka 不因它停留20而无限保留。配置 delete 保留窗口 7 天，到期 segment 被清理后 log start offset（最早可读位置）变为40。此时 search 的20越界；auto.offset.reset=earliest 从40恢复，40之前不会被自动找回；latest 从可见末尾开始，连40~99也可能被跳过；none 则报错（具体客户端行为见第4节）。恢复需独立归档/权威数据重建，不把 retention 当消费者确认。

Kafka 4.1 的示例 CLI：仅用于已授权本地测试集群（本章未执行 Kafka CLI）。

~~~bash
kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic order-events --partitions 6 --replication-factor 3 \
  --config min.insync.replicas=2 \
  --config cleanup.policy=delete --config retention.ms=604800000
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --topic order-events
~~~

前提是存在至少三台符合放置条件的 broker；describe 可看 partition/leader/replicas/ISR。retention.ms 单位毫秒；生产设置还要考虑 retention.bytes（分区级限制）、segment 滚动与删除检查时机，不是每条消息到第 604800000ms 准点删除。应用消费慢不能阻止策略清理。

Compaction（日志压缩）是按 key 的逻辑清理，不是数据压缩 codec。假设状态 Topic 的 P0 是：

| offset | key | value |
| --- | --- | --- |
| 0 | A | CREATED |
| 1 | B | PAID |
| 2 | A | PAID |
| 3 | B | null（tombstone） |
| 4 | C | CREATED |

配置 cleanup.policy=compact 时，cleaner 在符合条件的日志段逐步清理被更新覆盖的旧值，A 的2、C 的4代表最新状态；B的删除标记会在一段保留窗口后也可被清理。可能阶段性仍读到0、1、2、3、4；清理后可能只读2、4，offset 不重编号。消费者从0读取不保证看到全历史，亦不能假定 tombstone 永远存在（delete.retention.ms 等约束清理）。压缩日志适合从足够完整的保留状态重建投影，不替代每次业务变化的长期审计，也不替代实时事件 ID 去重。可组合 compact,delete，但长期恢复边界受保留条件限制。

Topic 划分：订单状态事实可保留7天，含敏感支付细节的事实不应无授权进入相同 Topic；权限边界、保留、契约不同则拆 Topic。每租户/每事件一 Topic 会增加分区、元数据及打开文件等资源；统一 Topic 又可能让只需读某租户的消费者取得所有数据（Broker ACL 通常不是按记录过滤），须明确权限和租户吞吐配额。

## 3. Producer、复制、Key 与并行边界

### 3.1 Producer 的 send 不等于服务端已经写入

Java Kafka client 4.1 的教学片段（需 kafka-clients 4.1.x 与上节测试 Topic，未运行；生产 TLS/SASL 序列化与错误处理另配置）：

~~~java
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092");
props.put("key.serializer",
          "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer",
          "org.apache.kafka.common.serialization.StringSerializer");
props.put("acks", "all");
props.put("enable.idempotence", "true");
props.put("max.in.flight.requests.per.connection", "5");
props.put("delivery.timeout.ms", "120000");
props.put("request.timeout.ms", "30000");
props.put("linger.ms", "5");
try (KafkaProducer<String,String> p = new KafkaProducer<>(props)) {
    ProducerRecord<String,String> r =
        new ProducerRecord<>("order-events", "O42",
                             "{\"eventId\":\"E42\",\"version\":2}");
    RecordMetadata m = p.send(r).get();
    System.out.println(m.partition() + ":" + m.offset());
}
~~~

send 将序列化记录放入分区对应待发送缓冲区（获取元数据/缓冲空间有 max.block.ms 等限制），返回 Future；后台 sender 以 batch 发送，不是每条都立即网络往返。get 等待结果；实际异步代码可用 callback 统计成功/失败，不要在调用成功返回前宣称发票已被处理。batch.size、linger.ms、compression.type 等决定批处理和吞吐/等待；Kafka Java 4.0 起 linger.ms 默认5ms，本例显式设置。若输入慢达到 linger 等待才发送，若很快填满 batch 则可提前送；若 broker 过载，缓冲还可能等待更久。delivery.timeout.ms 约束总体交付重试，普通网络请求另有 request.timeout.ms；超时并不一定说明 broker 没有追加。生产者发送失败需记录事件 ID 和最终错误，区分明确拒绝与未知结果；不能无限重发。

### 3.2 Key 怎么选 Partition？为什么扩容改变顺序

显式 partition 指定时用该分区；普通 Java 默认策略在非空 key 且未忽略 key 的配置下按序列化 key 的哈希映射到分区；无 key 时可用 sticky/自适应批量选择等策略，不能假定逐条严格 RR。不同语言或自定义 partitioner、序列化可能改变映射。为了演算，假设某 key O42 的非负 hash=13，分区数3，算法为 hash % N，得到 P1。

| 时刻 | 分区数 | 操作 | 结果 |
| --- | --- | --- | --- |
| t1 | 3 | O42/v1 | P1 offset 7 |
| t2 | 3 | O42/v2 | P1 offset 8 |
| t3 | 4 | 扩分区 | 旧记录不迁移 |
| t4 | 4 | O42/v3 | P1（13 % 4=1，恰巧不变） |
| 另一 key O43 hash=14 | 3→4 | 旧事件→新事件 | P2→P2 也不变 |
| key O44 hash=11 | 3→4 | 旧事件→新事件 | P2→P3，两个分区可独立处理 |

哈希数为教学值，不是 O42/O43/O44 的真实 Murmur2。扩分区不能保证同 key 继续同分区，严格顺序迁移要协调写入、处理旧积压后切换路由，并用业务版本约束跨分区。即使固定分区，同一生产者有保证的发送顺序也不自动排列多个生产者的业务版本：v5 先到 leader、v4 后到时日志为 v5,v4。消费者可按业务语义拒绝旧版本或识别版本缺口；若每个增量必须执行，不能简单丢掉旧版本。

热点：6 个分区，每个单消费者实测上限在此仅假设为200条/s，总流量900/s，但某 key 占500/s且都在 P0，其他5个分区平分400/s，P0 每秒积压300条。不管增加到8消费者或更多分区，单 key 在传统消费组的一条分区仍不能分给多个消费者。若业务允许按订单明细 ID 进一步拆分并独立处理，可将负载分散后按业务规则归并；若必须每账户严格串行，需降低单次处理成本、限制该 key 写入或独立隔离该业务。随机加盐能均衡却破坏原有同 key 顺序。全局顺序需单分区或额外排序协调，代价是吞吐和故障域。

### 3.3 Leader、ISR、acks=all 与最小同步副本

教学拓扑 RF=3（replication.factor）、min.insync.replicas=2，按普通 ISR 模型解释，未启用改变选主/ISR 语义的 Eligible Leader Replicas（ELR）特殊配置。B1 leader，B2、B3 followers；先假定三者 ISR 均在且初始 log end offset=10。发送新消息 E10。

| 时间 | leader LEO | B2 LEO | B3 LEO | ISR | acks=all 结果 |
| --- | ---: | ---: | ---: | --- | --- |
| t0 | 10 | 10 | 10 | 1,2,3 | 尚未发送 |
| t1 | 11 | 10 | 10 | 1,2,3 | 等待复制 |
| t2 | 11 | 11 | 10 | 1,2,3 | 仍等待 B3，而不是仅达到2就成功 |
| t3 | 11 | 11 | 11 | 1,2,3 | 满足确认条件 |
| 变体：B3长期不同步移出 ISR，B1/B2仍同步 | 11 | 11 | 10 | 1,2 | 可在2副本符合条件时成功 |
| 再变体：只剩1在 ISR | — | — | — | 1 | 新 acks=all 写入不能获得成功确认 |

LEO（Log End Offset）此处指下一条追加位置。High Watermark 是已复制/可见边界（概念上下一条位置，正常 read_uncommitted 也不能读取未达复制可见条件的数据）；事务读还受 LSO 限制。ISR 是满足同步条件的集合，不必每个副本每时刻 LEO 都相等。B3 暂时落后不必立即移出，取决于同步条件、时间和版本。ISR 突然缩水可能在 append 前或后报 NotEnoughReplicas/NotEnoughReplicasAfterAppend 等错误，后者说明无法成功确认而不保证未追加。

- acks=0：不等 broker 应答，客户端无法通过响应得知写入是否成功；面向不可轻易丢失业务不适合。
- acks=1：leader 本地日志追加后应答，不等待 follower，确认后 leader 崩溃且 follower 未复制时有丢失风险。min.insync.replicas 不使 acks=1 等价于 all。
- acks=all：等待当前 ISR 都满足相应复制确认且最小 ISR 约束成立；RF=3 并不等于每次必须3个在线。ISR不足不能成功确认要求 all 的写，牺牲写可用性换持久性边界。

这里的复制追加不等同于每次写独立磁盘 fsync；相关故障下仍取决于同步副本、存储、选主策略。避免不安全的非同步副本选主，按独立故障域放副本，评估 RPO（恢复点）和 RTO（恢复时间），并另建归档/备份。错误事件或误删也会传播到副本；复制不是防误操作的备份。

### 3.4 重试、幂等 producer 和顺序

假设 B1 append E10 成功但确认响应丢失，producer 无法根据 timeout 判断 append 是否发生。若禁用幂等且重试同记录，可能追加第二份 E10，offset 分别10和11。若同分区有 A、B 两批同时在途，A失败、B成功、A再重试，则日志可能 B,A。Kafka 4.1 Java producer 幂等模式要求 acks=all、retries>0、max.in.flight.requests.per.connection<=5：Broker 依据 producer ID、epoch、每分区 sequence 等协议状态识别正常重试的已追加批次并维持同 producer/分区顺序。显式启用且配置冲突通常报配置异常；不能在禁用幂等时任意提升并发仍承诺顺序。

若应用重启，新 producer 再次构造同业务 E10 并调用 send，这是新业务层发送，不必是协议重试；仍可能重复，消费者需按 eventId 幂等。即使 producer 顺序正确，消费者并行处理 v4 (2s) 与 v5 (10ms) 时 v5 也先提交业务效果；应按键串行或用版本条件更新，提交水位另看第4节。Kafka 的事务 producer 进一步允许原子写多个 Kafka 分区及消费 offset，但不自动包含外部数据库，详见下节。

## 4. Consumer Group：并行、广播与再均衡

消费组（Consumer Group）代表一个独立处理应用。Kafka 传统分区消费组模型中，一个分区在同一组内同一时刻分配给一个消费者，消费者可负责多个分区；不同组可以独立读取同一 Topic。分析与搜索应使用不同组，搜索内部多个实例使用同一组来分担分区。

虚构例子：一个 Topic 有 6 个分区，组内 3 个消费者通常可以各承担约 2 个；增加到 8 个消费者，最多 6 个有分区，其他空闲。分配未必严格平均，处理成本也未必相同。分区数限制的是该模型的分区分配并行度，不是进程内绝对线程数；应用可以并行处理，但必须自行维护顺序与提交安全。Kafka 新版本的其他组模型不应混入此规则，本章聚焦传统 Consumer Group。

再均衡（Rebalance）在成员或订阅等变化时重新分配分区。它可能造成暂停、重复处理和延迟抖动。长时间处理导致客户端未按要求持续 poll，也可能失去分配。应限制批量、管理处理预算、监控再均衡频率，并在撤销分区时停止接受该分区新工作、协调在途任务与提交。

分区撤销后旧工作线程可能仍在调用数据库，与新消费者同时处理同一业务。仅“提交 offset 失败”不能阻止外部副作用。需要数据库唯一约束、事件去重、业务版本或隔离旧持有者的 fencing 机制；fencing 是让旧工作凭证失效的机制，不能只在日志里标记旧实例已退出。

## 5. Kafka 持久性与处理语义

复制因子（Replication Factor）表示分区副本数量。同步副本集合（In-Sync Replicas，ISR）跟踪满足相应同步条件的副本；生产者 acks=all 与最小同步副本数 min.insync.replicas 配合，约束成功接受写入的条件。虚构配置复制因子 3、最小 ISR 2 时，ISR 不足 2 会拒绝要求该保证的写入，用写可用性换取持久性边界。它不是每次都等待所有配置副本无条件在线，单独配置 min ISR 也不能替代正确生产者确认配置。

复制不等于备份。错误删除、错误事件和压缩策略会复制到副本；机房相关故障、磁盘容量和不安全主副本切换策略仍需治理。需要定义恢复点目标和恢复时间目标、独立备份或归档、恢复演练及跨故障域放置，而非只报“有三副本”。

消费者提交的 offset 通常表示下一条待读取的位置。例如处理完 0 到 9 后提交 10。提交不是与业务数据库自动组成事务：
- 先提交再更新数据库，崩溃可能跳过未完成业务；
- 先更新数据库再提交，崩溃后可能重新处理，产生重复；
- 最少一次处理通常选择可靠业务提交后提交进度，并通过幂等消除重复效果。

事件 ID 去重记录与本地业务更新应放入同一本地事务。若调用外部支付，去重表不能自动与支付系统原子提交，仍需支付幂等键、权威查询和对账。Kafka 幂等生产者抑制的是相应生产协议中的重复写入，不等于应用重启后用新业务 ID 重发也被去重；Kafka 事务对消费—处理—写回 Kafka 等有明确范围，不能自动覆盖任意外部数据库和邮件。

并行批处理提交尤其危险：offset 10 尚未完成，11 已完成，不能提交 12 后让重启跳过 10。应维护每分区连续完成水位，仅越过已可靠处理的连续前缀；失败记录是否阻塞后续、转入重试流后是否允许乱序，必须按业务约束决定。

## 6. Schema 演进与重放契约

Schema 是字段、类型及约束，Schema Registry 用于集中登记和校验兼容策略。它通常是配套组件或产品能力，不能假定 Apache Kafka Broker 自动提供同一套 Registry。后向兼容通常关注新读者能否读取旧数据，前向兼容关注旧读者能否读取新数据；具体编码与 Registry 对兼容模式的定义须按实现核对。

增加带合理默认值的可选字段通常比删除或改变字段含义更易演进。结构兼容仍不等于语义兼容：金额从“分”改成“元”但类型仍为整数，校验可能通过而业务出错。事件应说明单位、时区、枚举未知值、事件 ID、聚合 ID 和版本。

长期重放时运行的是新代码、读取的是旧事件。需要兼容旧 Schema、权限与删除要求，并区分重建投影和重做外部副作用。重放历史订单构建搜索索引通常合理，重新发送所有扣款命令则危险；重放模式要能关闭不应重复的通知和资金动作，并保留审计。

## 7. RabbitMQ：Exchange、Queue、Binding

生产者通常向交换机（Exchange）发布，绑定（Binding）决定记录进入哪些队列（Queue）。Direct 交换机按路由键精确匹配，Topic 交换机按绑定模式匹配，Fanout 交换机广播给绑定队列。RabbitMQ 的 Topic Exchange 是路由规则，不等同 Kafka Topic 的分区日志。

同一队列的多个消费者通常竞争处理任务；要让通知与审计各收到一份，应为它们创建独立队列并绑定，而不是把两个消费者放进同一队列后期待广播。一个消息匹配多个目标队列时，存储和处理成本也随副本数增长。

常规队列中，可靠消费完成并确认后，消息可以从队列删除，因此历史重放不如保留日志自然。需要长期审计可另存事件或评估 Streams，而不是把所有已处理消息故意保持 unacked。未确认占用资源，连接关闭后还可能重投。

无法路由的消息必须明确处置。发布确认不自动表示至少一个业务队列收到消息；应用应结合拓扑声明、路由策略及需要时的 mandatory 返回处理，检测“发布成功但没有匹配队列”。更不能把 TCP 写入成功当 Broker 已可靠接受。

## 8. RabbitMQ Ack、Prefetch 与队列可靠性

发布确认（Publisher Confirm）是 Broker 向生产者确认接受处理，消费确认（Consumer Acknowledgement）是消费者向 Broker 确认该投递可结束。两者独立：生产者收到 confirm 不代表消费者已经完成业务，消费者 ack 也不证明生产者已经知道发布结果。

需要可靠业务处理时选择手动确认，在可靠业务提交后 ack。提交后 ack 丢失或连接断开会重投，所以消费者必须幂等。投递标签（Delivery Tag）属于相应 Channel，不应拿到其他 Channel 确认；并行处理后使用批量确认也可能误确认尚未完成的较早消息，除非维护了安全完成边界。

Prefetch 限制一定范围内可同时投递而尚未确认的消息数，有助于限制在途量并让工作分配更均衡。具体作用于消费者还是 Channel，要按 RabbitMQ 与客户端配置理解。过小可能让消费者等待网络，过大可能使慢消费者囤积任务、增加内存和恢复重投量。还要限制进程内部队列、并发与消息大小，不能仅设置 prefetch 后继续无界缓存。

持久消息、耐久队列、复制队列和发布确认承担不同职责，应联合设计。Quorum Queue 以多数派复制机制提供持久复制队列；失去多数派时不能靠少数副本继续承诺相同安全写入。副本数增加也增加存储、复制和恢复成本。RabbitMQ 4.0 起经典镜像队列已移除，不能把旧版 mirrored classic queue 配置作为 4.x 高可用方案；本章以 4.x 基本模型说明，具体功能和默认值按部署小版本核对。

Connection 是网络连接，Channel 是其上的逻辑通道。复用有助于减少连接成本，但两者都需有界；每条消息新建连接会浪费握手和资源，无限创建 Channel 也会耗尽服务端内存。共享客户端对象的线程安全范围取决于库，应按文档使用，不随意跨线程共享确认状态。

## 9. TTL、死信、毒消息与失败预算

生存时间（Time To Live，TTL）限制消息在队列中的有效存留等行为，不能视为外部业务的精确定时撤销。已投递或已开始执行的付款不会因排队 TTL 到期自动回滚。业务任务需携带截止时间并在执行端检查，过期后进入明确状态。

死信交换机（Dead Letter Exchange，DLX）把符合条件的失败或过期等消息重新路由，死信队列（DLQ）通常是接收它们的队列。没有正确目标绑定可能无法保留预期死信；不同队列类型、版本和配置的转移安全保证不同，不能假定任意 DLX 都天然至少一次可靠。

毒消息（Poison Message）是反复处理仍失败的消息，如不可解析的数据。立即 nack 并 requeue 可造成高速重投循环，消耗全部资源。应区分暂时失败与永久错误，设置有界尝试、退避、截止时间和隔离队列，记录事件 ID、错误与处理版本。修复后限速重放，重新检查幂等与业务有效期。

Kafka 的重试 Topic 或 RabbitMQ 的延迟重试拓扑都会改变消息到达顺序。如果订单版本 4 进入重试而版本 5 继续，系统需选择阻塞同键、按版本缓冲或允许业务拒绝旧操作。不能把“进入 DLQ”当业务完成；还需要责任人、告警、修复和用户状态闭环。

## 10. 容量、监控、安全与排障

虚构估算：持续写入 1,000 条/秒、平均正文 1 KB，按十进制计算一天原始正文约 86.4 GB；三份副本约 259.2 GB。实际还需索引、协议、保留波动、压缩效果和恢复空间；该算例不是磁盘采购结论。长期保留和多消费应用的网络出流会显著影响成本，压缩收益必须用真实数据测量。

Lag 是消费进度相对日志末端的差距，但需明确指标位置与隔离级别。记录条数不等于等待时间，也不等于业务完成；错误地提前提交会使 lag 很低而业务持续丢失。应同时看成功率、最老未完成消息年龄、端到端完成延迟和未决业务。

分区偏斜（Partition Skew）体现各分区负载差异，需查热键、消息大小与慢依赖；副本同步不足（Under-replicated）提示复制健康风险，应查磁盘、网络与副本故障，而不是立即只扩消费者。频繁 rebalance 查成员抖动、处理耗时和客户端配置；RabbitMQ redelivery 增高则查确认、连接断开和处理失败。DLQ 为零也可能是死信路由错误，必须验证路径。

安全覆盖生产消费身份、Topic/Queue 访问权限、管理面权限、传输保护及日志脱敏。事件含个人信息时，长期保留、备份与重放都应纳入删除和授权设计；新消费者能连接不意味着有权把全部历史数据用于新用途。租户隔离还应包含配额与热点影响，避免一个客户拖垮公共消费者。

故障验证至少覆盖确认丢失、业务提交后崩溃、offset/ack 前后崩溃、消费者撤销时旧线程继续执行、毒消息、慢消费者、复制降级和磁盘逼近容量。以真实业务不重复、不跳过、可恢复为断言，不能只检查 Broker 进程重启成功。

## 11. 面试回答与追问

### 11.1 Kafka 和 RabbitMQ 怎么选？

回答：“先比较生命周期。长期保留、独立重放、事件流与多个消费应用通常优先评估 Kafka；灵活路由、任务竞争消费和逐条确认可以评估 RabbitMQ 常规队列。还要比较顺序、失败恢复、托管成本和团队运维能力。RabbitMQ Streams 也有日志模型，所以我不会把产品名字当绝对功能边界。”

追问：要求低延迟就选 RabbitMQ 吗？不能只凭名字判断。消息大小、确认复制、批量与消费者处理决定端到端延迟，需要等价安全语义下测量。

### 11.2 相同 Key 是否保证业务严格顺序？

回答：“它帮助相关记录进入同一分区，但需要稳定路由和正确生产顺序。消费后并行处理、重试转移、扩分区和多生产者都会引入边界。我会使用领域版本和同键执行约束，明确遇到缺口与旧版本怎样处理。”

追问：随机加盐解决热点可行吗？只有业务允许拆分并能重组时可行，否则把顺序约束打散，不能只看吞吐提高。

### 11.3 如何协调业务事务和提交进度？

回答：“外部数据库与 Broker 进度不自动原子。通常先在本地事务里完成业务和事件去重，再提交 offset 或 ack；崩溃重复由幂等处理。并行消费只能提交连续完成水位，外部支付需要对方幂等与查询对账。Kafka 事务的范围不能直接扩大到任意副作用。”

追问：先 commit 后处理有什么后果？崩溃后恢复从新位置开始，尚未处理的记录可能被跳过，除非另有可靠任务责任记录和恢复设计。

### 11.4 confirm、ack 和死信如何解释？

回答：“Confirm 面向发布可靠性，ack 面向消费结束，二者不互相证明。处理失败要分类、有限重试与隔离，避免即时 requeue 风暴；死信还要验证路由和转移保证，并有修复重放流程。DLQ 是未解决工作的容器，不是业务成功状态。”

追问：为什么 prefetch 不能越大越好？大值增加未确认、内存、分配倾斜和故障恢复重复量，应结合处理速度与消息大小测量。

## 12. 扫雷自测与完整答案

1. **6 分区、8 个传统组消费者，能否全部获得分区？** 不能，最多 6 个有分区；进程内并行另行设计，不能改变分区分配规则。
2. **offset 是全局时间顺序吗？** 不是，它仅定位分区内日志，同号不同分区没有全局先后意义。
3. **处理完 0—9 应提交什么？** 通常提交下一条位置 10；提交 9 会再次读取 9，不能把最后完成位置与下一条位置混淆。
4. **11 完成而 10 未完成，能否提交 12？** 不能无条件这样做，重启可能跳过 10；应保留连续完成水位或另有可靠恢复责任。
5. **Kafka 三副本是否永不丢？** 不是。确认、ISR、选主策略、故障域及错误删除等都影响结果，复制也不替代备份。
6. **RabbitMQ 同一 Queue 两个消费者是否各收到一份？** 通常是竞争分担；独立订阅需独立队列和绑定。
7. **收到 publisher confirm 能否显示付款完成？** 不能，它不证明消费者提交付款，需权威业务结果。
8. **先 ack 后提交数据库是否可靠？** 对必须完成任务不可靠，确认后崩溃可能使业务丢失；提交后确认则需处理重复窗口。
9. **毒消息一直 requeue 会怎样？** 可能形成高速失败循环并挤占正常任务，需要退避、有界尝试和隔离，修复后限速重放。
10. **lag 为零能否证明正确？** 不能，提前提交、错误处理与外部失败都可能被隐藏，必须监控业务成功与未完成年龄。
11. **TTL 到期是否自动取消已经发送的付款？** 不会，排队生命周期与外部业务事务不同，执行端要检查有效期并查询实际结果。
12. **金额类型不变但单位改变是否兼容？** 结构上可能通过，语义上仍破坏契约，必须明确单位与迁移，不依赖 Registry 自动发现。

## 13. 速记、一手来源和验证边界

- Kafka：保留日志、分区局部顺序、组内分担、组间独立；消费不自动删除。
- Key 稳定路由不等于业务完成有序；热点与严格顺序限制可并行空间。
- offset/ack 与数据库不天然原子；提交后重试依靠幂等与连续水位。
- RabbitMQ：Exchange 路由到 Queue，独立广播需要独立队列；常规队列与 Streams 分清。
- Confirm 管生产者到 Broker，ack 管消费结束；TTL、DLQ 不能替代业务状态。
- 观察 lag、最老未完成年龄、偏斜、复制、再均衡、重投、死信及业务成功。

一手来源于 2026-12-08 核验：[Apache Kafka 4.1 Design](https://kafka.apache.org/41/design/design/)、[RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)、[RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)。Kafka 正文以传统分区消费组及 4.1 文档概念为范围；RabbitMQ 采用 4.x 队列模型，在线文档为持续维护内容，具体默认值、队列特性和客户端 API 需按部署版本核对。没有把厂商保证扩大为跨外部系统的事务保证。

所有场景、容量参数均为虚构教学假设。已静态核对原知识点、所有正文自足性、86.4/259.2 GB 算术、并发确认与失败语义、Markdown 标题链接和重复内容；未运行生产消费代码、Broker、压测或故障实验，不将示例视为生产验证。
