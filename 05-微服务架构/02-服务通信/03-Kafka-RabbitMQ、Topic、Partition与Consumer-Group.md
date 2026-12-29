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

RabbitMQ 还有 Streams（保留日志模型），Kafka 也能承接任务分配；不能把特定模型说成产品绝对限制。CDC（Change Data Capture）指从数据库变更生成事件，适合日志式消费；命令与事件的同步/异步选择参见 [同步与异步通信](01-同步REST-gRPC与异步消息的选择.md)。只有一个简单队列且不希望维护 Broker 集群时可评估托管 SQS，需检查队列类型、可见性、顺序及计费，业务幂等与积压责任仍存在。不要仅凭产品宣传断言哪个延迟更低；在相同消息大小、确认复制安全语义、批处理和端到端业务延迟下比较。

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

## 4. Consumer Group：分配、位置、提交和再均衡

### 4.1 同一 Topic，两组如何互不影响

传统 Kafka partition consumer group（使用 subscribe，不包括 Kafka Share Group 等其他模型），组协调器维护成员、分配及 offset 元数据；组内同一个分区在有效分配中最多归一个消费者，消费者可持有多个分区。组内不是按消息逐条平均分配，普通 KafkaConsumer 是非线程安全客户端。

设 Topic 6 个分区 P0~P5，Search 组有 A/B/C，Analytics 组有 X/Y，各订阅整个 Topic；一份可能的分配（算法与订阅不同则结果可能不同）：

| 组 | 消费者 | 分区 |
| --- | --- | --- |
| search | A | P0,P1 |
| search | B | P2,P3 |
| search | C | P4,P5 |
| analytics | X | P0,P1,P2 |
| analytics | Y | P3,P4,P5 |

P1 的 E42 被 A 用于搜索，X 用于分析。若 A 提交 P1=11、X 提交 P1=6，二者互不影响；服务分别持有自己的处理责任，不能用相同 group.id 实现广播。Search 再加入 D/E/F/G/H，总计8个，最多6个分配到分区，两个空闲；仍允许应用线程池并行但需维护每分区业务顺序及安全提交。若只见 lag 在 P1，扩消费者到超过分区数不能拆 P1 的热点。

Consumer Group 的管理可采用 classic 协议（本章推演采用此协议）或 Kafka 4.x 新 consumer 协议，成员、分配、心跳和增量协调细节不同；不把 classic 的客户端 session 参数当新协议的参数。普通 subscribe 通过 poll 触发加入和处理分配；assign(Collection) 手动分配时不参与动态组管理，多个实例手动 assign 同分区可能同时处理并争用提交，必须自己协调。

### 4.2 Position、Committed Offset 和真正业务完成不是同一值

假设 P1 的连续可见记录 offset 10,11,12，end offset=13，search 已提交10。

| 操作 | 本地 position | broker 持久 group offset | 外部业务 |
| --- | ---: | ---: | --- |
| 初始 | 10 | 10 | 10~12 未处理 |
| poll 返回10,11,12 | 13 | 10 | 尚未更新 |
| 业务事务完成10 | 13 | 10 | 10完成 |
| 业务事务完成11 | 13 | 10 | 10,11完成 |
| commitSync(P1→12) 成功 | 13 | 12 | 12未处理 |
| 进程崩溃重启 | 12 | 12 | 重新处理12 |

提交值表示下次读取位置，不是最后处理的记录。poll 返回数据时 position 已推进，不等于应用完成；enable.auto.commit=true 的周期性提交也不会检查业务事务/线程池结果。若把 poll 的批次交给后台线程，可能提前确认未处理的任务。可靠业务通常关闭自动提交，并在可靠处理之后提交明确的分区位置。

Java 4.1 客户端的同步单线程批处理片段（需 Kafka 客户端、已建 Topic 和实现可靠业务的 processInLocalTransaction；本次静态核对，非可直接生产运行应用）：

~~~java
Properties props = new Properties();
props.put("bootstrap.servers", "localhost:9092");
props.put("key.deserializer",
          "org.apache.kafka.common.serialization.StringDeserializer");
props.put("value.deserializer",
          "org.apache.kafka.common.serialization.StringDeserializer");
props.put("group.id", "search");
props.put("enable.auto.commit", "false");
props.put("auto.offset.reset", "earliest");
props.put("max.poll.records", "50");
props.put("max.poll.interval.ms", "300000");

try (KafkaConsumer<String,String> c = new KafkaConsumer<>(props)) {
    c.subscribe(List.of("order-events"));
    while (true) {
        ConsumerRecords<String,String> batch =
                c.poll(Duration.ofMillis(500));
        for (TopicPartition tp : batch.partitions()) {
            for (ConsumerRecord<String,String> r : batch.records(tp)) {
                processInLocalTransaction(r); // 失败抛出，不提交此分区批次
            }
            c.commitSync(Map.of(tp, batch.nextOffsets().get(tp)));
        }
    }
}
~~~

完整批次处理后 nextOffsets() 包含该批次对应的下一位置/leader epoch 元数据，更稳妥地处理因压缩/事务出现的 offset 空洞。若实际返回[10,12]（11已不存在或不可见），安全连续前缀是这次 fetch 顺序中的已处理记录，不是要求业务等待一个永远不存在的11。没有处理完整批次时，要提交第一条未完成记录的位置而不是盲用 nextOffsets。异常退出后下次从已提交位置重新读，已做业务的记录需幂等；不要 catch 处理失败然后继续提交该分区整个批次。生产需要有限关闭/取消、错误分类和重试预算。

auto.offset.reset=earliest、latest、none 影响没有有效已提交 offset（新组或越界）时的选择；并不是每次重启都重置。group.id 改名代表另一个进度空间。可使用 assign+seek、seekToBeginning/seekToEnd 进行受控独立重放；seek 只是移动本地读取位置，不自动提交。CLI（只读诊断，未在 Broker 上运行）：

~~~bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group search
~~~

CURRENT-OFFSET 是该组已提交位置，LOG-END-OFFSET 与 LAG 用于估计距离，不能以 LAG=0 判定业务成功。不同指标/隔离级别对可读末端有差异；后续容量部分再算。

### 4.3 Rebalance（再均衡）与旧执行者

承接初始分配：Search 的 A 持有 P1，已提交10，poll 得到10~12。此时 A 因长时间 DB 阻塞停止 poll，B/C 正常。Classic 组有两个不同的活性约束：

- heartbeat/session.timeout.ms：组协调器在一定时间内收不到成员心跳会判失联；
- max.poll.interval.ms：即使后台心跳曾正常，应用太久没有再调用 poll 也可能失去成员资格（静态成员 group.instance.id 超时后的移交行为有差异）。
- max.poll.records：限制每次 poll 返回给应用的记录数，不是 broker fetch/客户端全部缓冲条数的精确上限。若每条处理200ms且单线程每批50条，处理约10s＋提交开销；若每条6s则约300s，达到300000ms预算边界，不应盲设批量过大。

具体时序（假设普通动态成员与实际发生再均衡）：

~~~text
t0  A: poll P1 10~12, position=13; committed=10
t1  A: 10 的 DB 事务完成，尚未提交 Kafka；11 的异步工作阻塞
t2  超过 max.poll.interval，A 失去 P1；group 新分配 P1 给 B
t3  B: 从 committed=10 读 10，去重发现已完成；继续 11
t4  A 的旧后台任务恢复，可能尝试写 11；原 group ownership 已失效
~~~

A 的过期组提交可遭 CommitFailedException 等，但无法撤销 A 在数据库、邮件、支付上的外部副作用。应用接收 ConsumerRebalanceListener 的 onPartitionsRevoked 时停止分区新任务、在有界时间内完成/取消在途并提交确知安全的位置；onPartitionsLost 表示已丧失分区，不能假设还能提交。Eager 与 Cooperative（增量协作）分配策略的停顿范围不同，不能承诺无中断。需要对旧执行者使用业务唯一键、版本条件更新或下游授权 epoch fencing，确保过期 worker 即使继续执行也不能破坏数据。

处理耗时不稳定时可采用一个 poll 线程持有 consumer，分区内有序的有界工作队列，达到容量后 pause(tp)，仍定期 poll 并消费完成通知/协调事件，容量恢复后 resume(tp)。pause 停止该分区后续 poll 交付，不是撤销已返回记录，且仍需处理分配变化。commit/seek/pause 由 consumer 所属线程操作，不跨线程共享。rebalance 后清理已撤销任务状态并重新建立安全位置；不能让旧线程写入新 owner 的内存完成水位。

### 4.4 业务事务和提交：从崩溃窗口推导至少一次

假设 P1 offset10 对应 eventId=E10，业务计数从100加到101。三种时序：

| 处理步骤 | 崩溃点 | 重启结果 |
| --- | --- | --- |
| commit offset11 -> DB 从100变101 | 两者之间 | 从11开始，E10 未执行，发生业务丢失 |
| DB 更新到101 -> commit offset11 | 两者之间 | 从10重读，若无幂等，重复更新到102 |
| DB 事务内唯一键插入 E10 + 计数更新 -> commit offset11 | 两者之间 | 从10重读，唯一键拒绝重复更新，结果仍101 |

第三种是可恢复的至少一次投递+幂等业务效果，不代表消息只被投递一次。检查去重表和业务更新必须同一数据库事务。若分别提交，崩溃可能写了去重标记但没业务效果，后续重读被误判完成；反过来则重复副作用。外部支付/邮件不可直接并入本地事务：需下游幂等键、权威查询/对账，超出 Broker offset 能力。

并行 offset10耗时2s，11耗时20ms，12耗时10ms。假设11/12都已可靠完成但10未完成，安全 commit 仍为10；如果错误提交13，崩溃就跳过10。10完成后连续安全位置13；维持每分区水位和完成集合，回收已越过前缀。若10/11是同订单的两个增量，再要求业务顺序还要按 key 串行（仅水位保证不跳过，不保证执行顺序）。下一节专章 [消息顺序、重复消费、丢失处理与死信队列](04-消息顺序、重复消费、丢失处理与死信队列.md) 深入恢复设计。

### 4.5 Kafka 事务的精确范围

对于 Kafka input -> 处理 -> Kafka output，可使用事务 producer 把输出记录和消费 group offset 放入同一 Kafka 事务；设置 transactional.id（每个逻辑处理实例稳定且互斥），initTransactions(), beginTransaction(), send(), sendOffsetsToTransaction(offsets, consumer.groupMetadata()), commitTransaction()；消费端 enable.auto.commit=false、isolation.level=read_committed。在异常处理中按 API 区分可重试、可 abort 和 fatal/fencing 错误，不无条件重试 commit 或继续使用旧 producer。

设 input group committed=10，事务 T 读取10并输出 E10'，将待提交 offset11 纳入 T。

- T commit 成功：输出 E10' 变为 committed，组位置11更新；重新启动不应再次从10处理。
- T abort：read_committed 下游不返回 T 中的输出；group仍10。消费进程本地 position 曾前进，需要 seek 回已提交位置或重建消费者/分配，才能真正重处理；abort 不自动倒带本地状态。
- 旧实例尚存而相同 transactional.id 的新实例 initTransactions：协调器通过 producer epoch fencing 旧实例的事务能力，不给两个实例同时提交同一事务身份的机会。不同逻辑实例不应共用 ID。
- 假设输出日志 high watermark=30，open transaction 从 offset25开始，LSO（Last Stable Offset）可能为25：read_committed 只能读到该边界以前（且过滤 aborted 数据），后面已复制的非事务记录也可能暂时等候。read_uncommitted 不做这类事务过滤；长事务会影响可见延迟。

这个模式保证范围内 Kafka 写入及 Kafka offset 的原子结果，并有消费隔离条件。不覆盖独立 SQL、邮件、第三方付款等副作用，不是所有消费者都必然只调用业务一次。事务异常恢复和外部事件发布边界另见 [Transactional Outbox、CDC 与可靠事件发布](../03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。

## 5. RabbitMQ：Exchange、Queue、Binding 和路由

RabbitMQ AMQP 0-9-1 的生产者使用 Connection（网络/TCP连接）上的 Channel（逻辑通道）发布。一个 Connection 可复用多个 Channel，避免逐消息握手；Channel 持有独立的投递及 confirm 序号，客户端的线程安全及自动恢复按库约束，避免无限分配或无序共享通道。Exchange 不等于存储队列；binding 指定如何从交换机选择队列。RabbitMQ topic exchange 的 topic 是路由类型，不等同 Kafka Topic。

假设 exchange order-route 类型 topic；三个队列绑定如下：

| 队列 | binding key | 含义 |
| --- | --- | --- |
| eu-invoice | invoice.eu.* | 地区 EU 且恰有一个后缀 |
| audit | invoice.# | invoice 开头，后缀零个或多个单词 |
| paid | order.paid | 精确的两个单词 |

路由以点分隔单词，* 匹配一个，# 匹配零或多；演算：

| routing key | 已匹配队列 |
| --- | --- |
| invoice.eu.created | eu-invoice、audit |
| invoice.eu.created.retry | audit |
| invoice | audit |
| order.paid | paid |
| invoice.us.request | audit |
| order.cancelled | 无匹配 |

Direct exchange 使用完整 routing key 与 binding key 相等；以相同的字符串作为 direct binding 时 invoice.eu.* 中 * 只是普通字符。Fanout 忽略 routing key，把消息路由到所有绑定队列。默认 exchange 名字为空字符串，是预声明的 direct 交换机，通过队列名称路由到相应队列。一个消息匹配多个独立队列产生多份处理责任；同一队列 multiple matching bindings 不代表同一队列必须收到多份相同发布（路由目标按队列去重）。如果 eu-invoice 有 C1/C2 两个消费者，它们竞争该队列的一份任务；audit 独立完成。普通先进先出队列也不是严格业务完成顺序：优先级、多消费者并行、重投可改变观察/完成顺序。

Java RabbitMQ client 教学片段（已授权隔离测试 vhost/连接和合法 credentials 为前提，不在真实 Broker 运行；需 amqp-client 5.x）：

~~~java
// ch 是已打开的 Channel；以下创建持久 topology
ch.exchangeDeclare("order-route", "topic", true);
ch.queueDeclare("eu-invoice", true, false, false,
        Map.of("x-queue-type", "quorum"));
ch.queueDeclare("audit", true, false, false,
        Map.of("x-queue-type", "quorum"));
ch.queueBind("eu-invoice", "order-route", "invoice.eu.*");
ch.queueBind("audit", "order-route", "invoice.#");
ch.confirmSelect();   // 该发布 Channel 启用 confirm
ch.addReturnListener(ret -> {
    // mandatory 未路由：按 messageId 关联原发送，
    // 标记 routing failure，不当作业务成功
    System.err.println("unroutable: " + ret.getProperties().getMessageId());
});
AMQP.BasicProperties p = new AMQP.BasicProperties.Builder()
        .messageId("E42").deliveryMode(2).build();
ch.basicPublish("order-route", "invoice.eu.created", true,
        p, "E42".getBytes(StandardCharsets.UTF_8));
ch.waitForConfirmsOrDie(5000); // 等待本通道未确认发布；不是返回路由结果
~~~

片段只声明前两条队列，paid 队列的配置可按同样方式加入。此处 true 的 publish 参数为 mandatory；它只保证未路由情况由返回机制暴露，不保证所有期望订阅存在（例如 eu-invoice binding 误删，但 audit 仍匹配）。持久声明的属性需要与已有资源一致，否则 Broker 会拒绝不兼容重新声明（例如同名队列不同类型）。确认动作和返回处理需在调用方状态机中统一跟踪 messageId/序号、超时、nack、连接中断；片段只打印 return，不是完整可靠发布器。单靠 waitForConfirmsOrDie 返回正常不能证明路由到了任何队列：对于 mandatory 未路由，Broker 通常先 basic.return 后 producer confirm ack。mandatory=false 且无其他路由可能直接丢弃未路由消息；可配置 Alternate Exchange 做额外路由。不存在的 exchange 则属于协议错误而非普通无匹配返回。

## 6. RabbitMQ 可靠性：Confirm、Ack、Prefetch、Quorum Queue

### 6.1 两个独立的确认方向

~~~text
发布者 -- publish seq=1, E42 --> 交换机 --> Queue
发布者 <-- publisher confirm -- Broker  (队列按类型/持久性接受)
                                             |
                                          delivery tag=7
                                             v
                                          消费者
                                             |
                                  DB commit + consumer ack tag=7
~~~

publisher confirm 由 Broker 回给发布者，consumer ack 则由消费端回给 Broker。没有一个能替代另一个。Confirm 的序号与消费 delivery tag 是不同通道上的编号，不是可跨重试稳定的 eventId。网络 socket write 成功不代表 broker 接收；收到 confirm 不代表业务完成。对持久消息路由到耐久队列，确认取决于对应队列的持久化/复制条件；多个目标须满足相应确认条件。异步 confirm 可用 getNextPublishSeqNo 与 confirm listener 维护未确认发布集合，multiple=true 表示该序号及此前待确认发布范围；不应假设回调严格按发布顺序。超时/断开后未确认发布结果未知，重发同 messageId 仍可能重复；业务去重另做。

### 6.2 basicAck、basicNack、basicReject 的对象和失败窗口

状态表：Q 中初始 M1/M2/M3 均 Ready，C1 订阅使用 manual ack。投递后移入 Unacked，Broker 保留该消息的处理责任直至收到确认。

| 操作 | Ready | Unacked | 结果 |
| --- | --- | --- | --- |
| C1 取得 M1(tag=1), M2(tag=2) | M3 | M1,M2 | 尚未结束 |
| M2 完成，basicAck(2,false) | M3 | M1 | 仅结束 M2 |
| C1 连接丢失 | M1,M3（顺序不承诺） | 无 | M1 可重投，带 redelivered 提示 |
| 改为 M2 完成后 basicAck(2,true) | M3 | 无 | 同时确认尚未完成的 M1，有业务丢失风险 |

delivery tag 仅在对应 Channel 有效；另一通道 tag=1 可属于完全不同消息。错通道或重复 ack 会触发 unknown delivery tag 等 channel error。redelivered 是提示而非可靠去重 ID，首次投递也可能是生产端重复发布的同业务事件。

- basicConsume(queue, false, callback, cancelCallback) 的 false 为 autoAck=false；autoAck=true 时 Broker 发出消息即不再等待处理确认，消费者接收/处理前断开可能造成业务丢失。
- basicAck(tag,false) 确认单条；true 批量确认该通道上<=tag的未确认投递，必须已保证全部完成。
- basicNack(tag,false,true) 拒绝单条并 requeue，可能立即被再次投递；basicNack(tag,false,false) 不重入原队列，有 DLX 时按规则死信，否则丢弃。basicReject(tag,requeue) 为单条拒绝，不能执行批量。
- 正常先完成 DB 事件去重及业务原子事务再 ack；DB commit 后 ack 丢失可能重投，业务状态应不变。先 ack 后 commit 则可能跳过。详细用第4节相同 E10 推演即可。

一个消费 Channel 的最小操作示意（Java client 5.x，已有 DLX 路由及合法连接；业务方法为应用实现，静态示例）：

~~~java
consumerCh.basicQos(2);
consumerCh.basicConsume("eu-invoice", false, (consumerTag, delivery) -> {
    long tag = delivery.getEnvelope().getDeliveryTag();
    String eventId = delivery.getProperties().getMessageId();
    // classifyAndProcess: 仅在本地业务+去重事务提交成功后返回 DONE。
    // 永久错误返回 DEAD；暂时失败返回 RETRY_LATER，但不能直接 ack。
    Disposition result = classifyAndProcess(eventId, delivery.getBody());
    switch (result) {
        case DONE -> consumerCh.basicAck(tag, false);
        case DEAD -> consumerCh.basicNack(tag, false, false);
        case RETRY_LATER -> {
            // persistRetryResponsibility 必须先可靠记录待重试责任，
            // 以 eventId 幂等写入；失败时不得继续 ack。
            persistRetryResponsibility(eventId, delivery.getBody());
            consumerCh.basicAck(tag, false);
        }
    }
}, consumerTag -> { /* 记录取消，停止接收新工作 */ });
~~~

这里 DEAD 的前提是失败路径已配置且符合可靠性要求；RETRY_LATER 不是简单地先 ack 再把消息放内存。持久责任可由数据库重试表/Outbox 承担，另有工作者按截止时间、退避与重试上限执行；该片段没有实现此业务组件。实际要捕获异常、处理通道断开、协调取消和有界排空；若无法安全转移，保持未确认并按策略关闭/恢复通道，而不是无界即时 requeue。通道的确认由拥有该通道的消费处理流程执行。

### 6.3 Prefetch 是未确认上限，不等于线程数或总队列长度

RabbitMQ 4.1 AMQP 0-9-1 中 basicQos(2) 默认 per-consumer（global=false）；两个 consumer 各有独立额度。假设 C1 慢、C2 快，初始6条 M1..M6，两个 consumer 均手动 ack，按一种可能的分配：

| 操作 | C1 unacked | C2 unacked | Ready |
| --- | --- | --- | --- |
| 初始分配 | M1,M3 | M2,M4 | M5,M6 |
| C2 完成 M2，ack | M1,M3 | M4,M5（额度释放后补送） | M6 |
| C2 完成 M4，ack | M1,M3 | M5,M6 | 0 |
| C1 断连 | 空 | M5,M6 | M1,M3 可重入 |

每次 ack 释放一个信用额度，快消费者可继续拿新任务，慢消费者不会因为已经未确认两个而仍无限获得任务；实际调度顺序由 broker 决定。prefetch=0 表示无限制（产品/队列类型还可能有特定上限），不是零条。prefetch=1000、100个 consumer、平均消息大小1KB 理论上可让约100,000条/100MB 原始正文同时 unacked，还没算客户端解码、对象、复制与应用队列；断连恢复范围也大。过低则在网络延迟下可能使处理 worker 等待，需根据 RTT、处理时长、可用内存估算和测量。Prefetch 只限制未确认，不能提前 ack 后将工作无限堆进本地内存。

若普通队列使用 global QoS，可能形成 Channel 聚合上限；Quorum Queue 不支持此 global prefetch 形式（4.1），用 per-consumer 配置。应用每个 consumer 实际 worker 数量与并发、内部队列应有单独预算。对处理速度差异大的任务，通过有限 prefetch 减少慢 worker 囤积。若要求某 key 顺序，常规竞争消费者不是同 key 分区保证；应显式按业务键路由分片或单活消费者并管理重投/版本条件。

### 6.4 Durable、Persistent、Quorum 与确认不是一件事

Durable 队列/交换机表示其定义能跨 Broker 重启保存（非临时拓扑）；持久消息 deliveryMode=2 表达消息持久要求；经典队列单副本不能因 durable 就变为复制容灾队列。Quorum Queue 用 Raft 多数派复制（4.1 默认应评估的高可用常规队列类型）；Quorum Queue 本身必须耐久，其消息按队列类型持久化（不是靠逐消息 deliveryMode 决定源队列持久性），不使用经典镜像队列，镜像经典队列功能自 RabbitMQ 4.0 移除。

设单个 Quorum Queue 有 B1/B2/B3 成员，B1 leader。多数派要求 floor(3/2)+1=2。E42 由 leader 复制，达到多数派并确认后，若 B3 落后/不可用但 B1、B2 仍连通，可以继续；若只剩 B1，则无法形成多数派，不能承诺同样安全写入/消费可用。若旧 leader 隔离，剩余两节点能选 leader 并继续；不能把孤立少数派上的旧状态拿来当权威。5 副本需3个多数派，可承受2成员故障（假设多数派连通），成本是更多存储/网络/恢复工作。与 Kafka ISR ack=all 不同，Quorum Queue 是多数派复制机制，不能把 Kafka 的 min ISR 参数照搬到 RabbitMQ。

选择 Quorum 用于必须可靠完成的任务，配合 durable topology、正确的 producer confirm、manual ack 与幂等、容量监控；瞬态可丢数据或独立重放业务需要不同时可以评估经典队列或 Streams。任何单个设置都不提供任意外部支付 exactly once，也不能把副本当独立备份。

## 7. 消息失败、TTL、Schema 与重放边界

### 7.1 TTL、DLX、DLQ 解决什么，不解决什么

TTL（Time To Live）限制 RabbitMQ 消息在队列内的存留/可投递时间。队列可通过 message-ttl policy 或声明 x-message-ttl（毫秒）配置；发布者可设置 BasicProperties.expiration 字符串表示该条消息的毫秒 TTL；两者同时存在取较短时间。x-expires 则是未使用队列的过期/删除时间，不是消息处理时限。

例：队列 TTL=10,000ms，M1 单条 expiration="1000"，t=0 入队；M2 单条 expiration="20000"，同样 t=0 入队。M1 的有效 TTL=1s，M2=10s。若 M1 在 t=0.8 已交付给支付消费者，t=1 后仍可能执行，TTL 无法撤回已投递消息或回滚外部付款；执行者需根据业务 expiresAt 检查、使用幂等键并查询权威结果。若短 TTL 消息排在长 TTL 消息后，过期后未必立即释放存储（队列类型和清理时机有差异）；TTL+DLX 不应视为精确毫秒级定时调度。

DLX（Dead Letter Exchange）是重新路由失败/过期等消息的 exchange；DLQ（Dead Letter Queue）是绑定到相应 exchange 的接收队列。假设 queue eu-invoice 配置 policy dead-letter-exchange=invoice-fail、dead-letter-routing-key=invoice.dead；创建交换机 invoice-fail 为 direct，queue invoice-dlq 绑定 invoice.dead。当消费者 basicNack(tag,false,false) 或消息按规则过期并触发死信时，消息被重新路由到 invoice-dlq，而非自动变成业务成功。若目标没有绑定或不可达，默认死信转移不能保证可靠保留；4.1 Quorum Queue 支持条件满足时的 at-least-once dead-lettering（如正确配置 dead-letter-strategy=at-least-once、overflow=reject-publish，已启用所需 stream_queue feature flag、配置 dead-letter-exchange 且目标路由和容量可用），会增加源队列未释放工作及资源，目标重投也可能重复。若目标长期不可达，源队列会积累死信甚至拒绝新发布；把 overflow 改回 drop-head 可能退回 at-most-once 并删除未确认死信。不能把普通 DLX 视为原子去重转移。

毒消息（Poison Message）：E99 正文不符合解析契约，消费者每次5ms失败，立即 basicNack(...,true)。若 Broker/网络开销忽略，单 worker 可每秒重试200次同一永久失败消息，占用正常任务机会。永久错误进隔离；可恢复错误如 DB 短暂故障才有限重试，采用延迟/指数退避和抖动、最大尝试/截止时间，确保重试计数持久且不会因进程重启清零。RabbitMQ Quorum Queue 自 4.0 起默认 delivery-limit=20，利用 x-delivery-count 等机制识别多次重投，可通过 policy 调整，但这不是全局跨多队列的业务重试次数；若无 DLX，达到上限后可能丢弃。设计明确的失败归属与告警；修复后按可恢复权限和有效期限速回放，业务先校验 eventId/版本。

Kafka retry Topic 同样可能将 v4 延迟，v5 先到主处理器。例：库存增量事件 v4 +3，v5 -2，若 v4 失败转 retry 而先执行 v5，库存可能违反前序约束。按 key 阻塞后续、在权威版本处识别缺口、或者对绝对值快照允许新版本覆盖旧版，须根据事件语义选择。不要把所有失败无差别 requeue；DLQ 需要未决任务状态、修复和审计。完整去重、失败转移和恢复流程由 [下一节](04-消息顺序、重复消费、丢失处理与死信队列.md) 深入讲解。

### 7.2 Schema 和历史读取

Schema 定义事件字段、类型及约束；Schema Registry 是配套的 schema 登记/兼容性策略服务，不是 Kafka Broker 固有统一功能。例：旧事件 { "eventId":"E10", "orderId":"O42", "amountCents":1599, "version":2 }；新 schema 新增可选 currency 默认 "EUR"（假设旧事件确实全 EUR），新读者能按约定读旧记录，属于 backward compatibility 方向。Forward compatibility 则旧读者能读新事件；full 要兼顾两向，具体 Avro/Protobuf/JSON Schema 编码、默认值/未知字段等因实现而异。若把1599的含义从分变成元，即便整数类型不变，结果也从15.99元变1599元（此处币种以协议定义为准），结构校验不能保障业务语义。应显式单位、币种、时区、eventId、aggregateId 和业务 version；不能靠 offset 当业务版本。

重放7天历史重建搜索索引时使用独立 group.id 或手动指定范围，并单独写新投影，不应重新执行历史付款/通知命令。读取用新版程序解释旧 Schema，需兼容、授权/隐私删除规则，还要检查 retention/compaction 的实际可读范围。业务命令重放需显式审计、幂等键和查询，不能将任意历史事件直接视为新请求。详细编码/兼容治理见 [Schema Registry、事件版本与兼容性管理](05-Schema-Registry、事件版本与兼容性管理.md)。

## 8. 容量与定位：把正确性、可用性和吞吐联系起来

### 8.1 容量估算与积压时间

假设 Kafka 1000条/s、平均正文1000B（1KB十进制），忽略压缩/协议/索引，RF=3，保留7天：

- 一天原始正文 1000×1000×86400=86.4GB；RF3 为259.2GB/天；7天为1814.4GB（约1.8144TB），不包含空间冗余、磁盘水位、索引、压缩、重平衡双份暂存；按 broker 和分区分布继续估算。
- 两个独立组都读取完整数据，消费应用总读取约2MB/s 原始载荷，不等于磁盘总读（存在页缓存、压缩等），加 producer 入流、follower 复制与跨区网络。
- RabbitMQ 常规队列按未完成存量/队列数及复制估算；如果每条事件进入两个 Quorum Queue，分别完成及释放，每个都有复制与状态成本。不能用 Kafka 仅一份 Topic 数据的估算公式直接计算每队列广播成本。

假设 P0 写500/s、有效处理200/s，60s 后积压增加18,000条。若持续输入500/s，扩到传统组更多消费者无助于拆该热分区；若处理机制优化后 P0 能700/s，净排空200/s，需要90s清空已有18,000条（假设到达率稳定，无故障）。若写入降到100/s、处理仍200/s，需要180s。Lag 从条数推时间需要生产/服务速度；同样18,000若每条处理成本差异大，不能简单除以理论 QPS。保留窗口必须超过可接受最大中断和追赶时间，否则消费者恢复时数据已被清理。

RabbitMQ 有 ready 与 unacked 两个状态维度。例：ready=0, unacked=1000，10 worker 每秒各完成2条，至少约50s（假设不再增加且均匀）。ready=0 与 Kafka committed lag=0 都不能证明业务无失败；ack/prefetch/提前提交可能隐藏真实未完成。用最老未完成年龄、业务状态和端到端完成延迟作为补充。

### 8.2 指标到机制的排障表

| 现象 | 证据 | 推断、动作及反例 |
| --- | --- | --- |
| 仅 P0 lag 持续增长 | 每分区输入字节/条数、consumer 分配、热点 key、处理时长 | P0 入流超过能力或下游慢；扩超过分区数无效，先定位 key/DB |
| 所有 Kafka partition lag 上升 | group 成员、rebalance、poll 间隔、处理成功、DB时延 | 可能下游共享瓶颈，不能盲扩导致 DB 更饱和 |
| Kafka produce timeout 同时 ISR shrink | describe leader/ISR、UnderReplicatedPartitions、磁盘和 follower fetch 网络 | minISR 不满足或复制慢；不要为恢复吞吐直接降 acks 持久要求 |
| group lag 低、实际订单少 | current offset 与业务事件 ID/完成数对账，检查 auto commit/并行提交 | 提前提交可绕过未完成，需从可靠位置恢复，避免副作用重复 |
| Rabbit ready 增长 | 发布/投递/ack rate、consumer数、连接状态 | 净入流超过有效消费能力；判断队列/工作者资源和 backpressure |
| Rabbit unacked 大、ready 少 | prefetch、worker pool队列、处理耗时、channel | 慢任务囤积或消费错误不 ack；释放需实际处理或安全失败，不提前 ack 伪造完成 |
| Rabbit redelivery 激增 | ack/nack、断连、错误类型、delivery-count | 毒消息或频繁断线；永久失败隔离、临时重试退避 |
| DLQ 为零却有永久失败 | DLX policy、目标绑定、返回/丢弃指标 | 路由缺失可能直接丢失，0不等于无失败 |
| Kafka bootstrap可达却无法消费 | advertised.listeners、leader地址、TLS证书、ACL | 控制面/初始连接正常不保证数据面可达 |

观测应关联 eventId（日志/trace）、group/queue/partition、offset/tag、尝试次数/处理版本与权威业务结果；用户ID和eventId不宜作为无限基数的指标标签。对于故障验证计划：模拟确认响应丢失、DB commit 后崩溃、offset/ack前后断开、再均衡旧线程、poison、复制降级、磁盘告警、限流与保留期越界；以业务责任不跳过、重复的副作用可控及可恢复时间为断言，不能只看到 Broker 恢复进程。

### 8.3 最小权限与安全资源边界

示例 producer 只负责 order-events：Kafka SASL/TLS 建立与认证通信身份，对账号仅授 Topic Write/Describe 等必要权限；search consumer 只读该 Topic 且只能操作 group search 所需的 group 权限，analytics 使用不同身份。不能给所有应用 Topic/Group 全局通配；事务 producer 还需所用 transactional.id 等权限，按实际版本 ACL 配置。TLS 证书/advertised 地址需匹配；管理 ACL 与业务 payload 日志分离。不用 Kafka group 隔离冒充数据访问隔离：持有 Topic 读权限的应用可能读到全部租户记录。按权限拆 Topic/独立资源、敏感字段最小化，管理重放权限、归档/删除窗口与审计。

RabbitMQ vhost 是独立命名与授权范围；producer 对 order-route 所需 write，consumer 对 eu-invoice 所需 read，创建交换机/队列/绑定的工作负载还需要 configure 及相应读写权限；生产与拓扑管理账号尽量分开。Topic exchange 如需按 routing key 授权应按实际 topic permission 能力，而不能假定普通队列权限自动限制 payload 租户。连接/通道、消息大小、未确认、broker 磁盘水位和 producer flow control 均影响并发与资源消耗。底层限流/背压详见 [Rate Limiting、Load Shedding 与 Backpressure](../04-弹性与稳定性/02-Rate-Limiting、Load-Shedding与Backpressure.md)。

## 9. 本地实验：提交窗口、完成水位和路由

以下为无需中间件的 Python 标准库实验。使用临时目录实现真正的 SQLite 事务；Broker group offset、崩溃恢复及 topic exchange 路由的部分是确定性模型，不声称验证 Kafka/RabbitMQ 网络协议、真实 rebalance、事务协调器或复制故障。没有操作任何生产资源。

~~~python
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory

# 模拟 Kafka offset 已提交到 Broker；DB 文件是实际 SQLite 事务。
# 一次只处理一条，初始 broker offset=10，业务计数=100。
def scenario(mode):
    with TemporaryDirectory() as tmp:
        path = str(Path(tmp) / "orders.db")
        def connect():
            return sqlite3.connect(path)
        with connect() as db:
            db.executescript("""
              CREATE TABLE counter(value INTEGER NOT NULL);
              INSERT INTO counter VALUES(100);
              CREATE TABLE processed(event_id TEXT PRIMARY KEY);
            """)
        committed = 10

        def apply_e10():
            with connect() as db:
                if mode == "dedup":
                    n = db.execute(
                        "INSERT OR IGNORE INTO processed VALUES (?)", ("E10",)
                    ).rowcount
                    if n == 0:
                        return
                db.execute("UPDATE counter SET value=value+1")
            # with 结束后真实事务已提交

        if mode == "early":
            committed = 11       # 模拟先提交 Broker 进度，再崩溃
        else:
            apply_e10()          # 模拟真实 DB 提交后崩溃，Broker 尚未提交
        if committed == 10:      # 模拟重启，重新从 Broker 进度读取
            apply_e10()
            committed = 11
        with connect() as db:
            value = db.execute("SELECT value FROM counter").fetchone()[0]
        return committed, value

assert scenario("early") == (11, 100)
assert scenario("no_dedup") == (11, 102)
assert scenario("dedup") == (11, 101)
for mode in ("early", "no_dedup", "dedup"):
    print(mode, scenario(mode))

# 简化模型：已拉取三个连续可见 offset，按完成进度移动安全水位。
frontier, completed = 10, set()
for offset in (11, 12, 10):
    completed.add(offset)
    while frontier in completed:
        completed.remove(frontier)
        frontier += 1
    print("complete", offset, "commit", frontier)
    assert frontier == (13 if offset == 10 else 10)

# 教学路由器：仅模拟 topic exchange 的 * 和 #，按目标队列去重。
def matches(pattern, key):
    p, k = pattern.split("."), key.split(".")
    def match(i, j):
        if i == len(p):
            return j == len(k)
        if p[i] == "#":
            return any(match(i + 1, n) for n in range(j, len(k) + 1))
        return j < len(k) and (p[i] == "*" or p[i] == k[j]) and match(i+1, j+1)
    return match(0, 0)

bindings = [("eu-invoice", "invoice.eu.*"), ("audit", "invoice.#"),
            ("paid", "order.paid"), ("audit", "invoice.eu.*")]
for key, expected in {
    "invoice.eu.created": {"eu-invoice", "audit"},
    "invoice.eu.created.retry": {"audit"},
    "invoice": {"audit"}, "order.paid": {"paid"},
    "invoice.us.request": {"audit"}, "order.cancelled": set()
}.items():
    routed = {q for q, pattern in bindings if matches(pattern, key)}
    assert routed == expected
    print(key, sorted(routed))

assert 1000 * 1000 * 86400 == 86_400_000_000
assert 11 % 3 == 2 and 11 % 4 == 3
assert (500 - 200) * 60 == 18000
print("capacity and partition arithmetic OK")
~~~

本地 Python 3.12.16，SQLite 3.55.0 实际运行，所有 assert 成功，输出：

~~~text
early (11, 100)
no_dedup (11, 102)
dedup (11, 101)
complete 11 commit 10
complete 12 commit 10
complete 10 commit 13
invoice.eu.created ['audit', 'eu-invoice']
invoice.eu.created.retry ['audit']
invoice ['audit']
order.paid ['paid']
invoice.us.request ['audit']
order.cancelled []
capacity and partition arithmetic OK
~~~

第一组证明在模型设定的崩溃窗口，提前提交使业务仍100；提交业务后重复执行使之102，唯一键和计数更新同一真实本地事务使之101。第二组只对连续可见 offset 作前缀演算，实际 Kafka 空洞需要依 fetch 的已交付顺序（第4.2）。第三组验证本章 routing patterns，重复 audit binding 仍得到一个目标队列。若改为把 dedup 标记先单独提交、随后异常，模型会出现标记已存在而业务仍100；这正是要求同一事务的原因。未执行 Kafka CLI、Java producer/consumer、RabbitMQ Java 片段及真实 Broker 集成/压测/故障实验。

## 10. 面试练习与多层追问

以下是围绕本章机制的自编练习，不是公司官方真题。

### 10.1 选型：订单事实与发票任务

**题：** 订单事实供搜索和分析各取7天数据，处理完仍可重放；发票按地区分工，处理后结束。如何选？

**回答：** Kafka 的 topic 保存分区日志、两个消费组各有独立 offset，适合前者；RabbitMQ topic/direct exchange 路由任务至区队列，工作者竞争、手动 ack 后移除，适合后者。判断重点是生命周期、失败恢复、数据访问及成本；RabbitMQ Streams 也有日志模型，托管 SQS 对简单工作队列也是替代。若业务只要求低延迟，不应只凭名称选择，要在相同确认和复制约束下测端到端延迟。

**追问：** 两者广播如何实现？Kafka 两个 group.id 各读同一日志；RabbitMQ 两个独立 queue 均绑定，不能只创建两 consumer 同一 queue。代价前者额外读取进度/带宽，后者增加每目标 queue 存储/状态。

### 10.2 Offset、Key 与扩分区

**题：** P0 offset10 与 P1 offset11 谁先发生？hash=11 的 key 在3增至4分区发生什么？

**答案：** offset 只在分区内标识位置，跨分区无先后比较；hash%3=2，hash%4=3，新记录改到P3，旧留P2。若严格同 key 事件序列，两个分区消费者可能逆序完成，迁移必须协调并验证业务版本。

**追问：** 一律使用随机 key 能扩吞吐吗？可以减少热点分区概率，却打破同订单顺序和局部性，若事件依赖前序不能无条件这样做。多个生产者同 key 也不自动保证领域顺序；版本号和业务一致性约束仍需要。

### 10.3 Kafka 复制和失败确认

**题：** RF3/minISR2，三个都在 ISR，B1/B2 写完 B3 尚未复制，acks=all 已成功吗？

**答案：** 尚不满足正常条件；等待当前 ISR 的各成员。若 B3 合法移出 ISR，B1/B2 合格时可成功；ISR跌至1则不能成功确认 all 写。若用 acks=1，leader 可提前应答，随后丢 leader 可能丢未复制记录。规定的确认不是外部任务已完成，也不是永久备份。

**追问：** 生产端 timeout 是否表示未写入？不一定，可能写后回包丢失。正常 producer protocol 重试可利用幂等 sequence；应用重新构造同 eventId 发送仍可能重复，业务去重必须另做。

### 10.4 Group、Poll 和 Rebalance

**题：** 6个分区，search组原3成员后扩到8，analytics组2成员。最多各有几个分区占用的消费者？Search 的 P1 lag 很大如何排？

**答案：** search最多6活跃分配，analytics最多2且独立进度。分区负载不均、热点 key、慢下游都可能导致单分区 lag，超过6个 search 消费者不拆 P1。先检查实际 assignment、生产速率/处理时延。

**追问1：** A 暂停 poll 超过设置但后台心跳曾正常，为什么发生再均衡？max.poll.interval 监测应用活性；仅 heartbeat 不够。使用有界批次或 poll 线程+有界工作队列、pause/resume，并在回调处理撤销。

**追问2：** 旧 A commit 被拒绝是否保证 A 的 DB 操作没有发生？不，Kafka offset fencing 不会阻止 DB/支付；必须在业务侧用唯一键、版本或有效 epoch。

### 10.5 手动提交与事务

**题：** poll 10~12，position=13，但只完成11、12，能否 commit13？

**答案：** 不行；恢复从13跳过10。安全位置10，10可靠完成后才13。若10和11是同订单的两个增量，必须另外保证同 key 业务顺序，单纯提交水位不能解决。

**追问：** 先 DB commit 再 offset，崩溃后不就重复了吗？是，至少一次重投。eventId 唯一键与 DB 修改同一事务，使重复业务效果为零；如果对外支付还要对方幂等与对账。Kafka consume-transform-produce 可用事务将 output 和 offset 原子提交，配 read_committed；不能把本地 DB 隐式包进 Kafka 事务。

### 10.6 RabbitMQ 路由与确认

**题：** topic binding invoice.eu.* 与 invoice.#，发布 invoice.eu.created.retry 和 invoice 分别如何路由？mandatory=true 且无匹配，confirm ack 是成功入队吗？

**答案：** 两条都仅匹配 invoice.#；* 只匹配一个单词，# 零个或多个。无匹配时 mandatory 触发 basic.return；Broker 可照样随后 ack publisher confirm。发布跟踪必须识别 return 和 confirm，且一个匹配不表示所有预期订阅都存在。

**追问：** 收到 confirm 后能通知付款成功吗？不能，consumer还没运行；需独立业务状态与确认。若 confirm 在网络丢失，重发可能重复，messageId 不会自动去重。

### 10.7 RabbitMQ Prefetch、Ack 与 Quorum

**题：** 一个普通通道两个 consumer，每个 prefetch=2，autoAck=false，总 unacked最多多少？M2已完成而M1未完成，basicAck(2,true) 有什么后果？

**答案：** 每个限2则4（假设没有别的 channel limit），不是总2。确认 tag2 且 multiple=true 会结束该通道此前未确认 M1，崩溃后 M1 丢任务。应单条 ack 或有安全前缀才批量确认；不跨 Channel 用 tag。

**追问：** 慢消费者为什么不继续拿新任务？已满未确认额度；ack 释放后才可继续。增大 prefetch 不能加快 DB，还增加囤积与恢复范围。三成员 Quorum Queue 失去两节点无法形成多数派；durable 和 deliveryMode 不能替代复制与 confirm。

### 10.8 TTL/死信与容量

**题：** 队列 TTL 10s、单条 TTL1s，t=0.8s 已投递，t=2s 未处理完成，能否断定操作取消？若单分区输入500/s处理200/s，1分钟 lag 增量？

**答案：** TTL 约束排队，不撤回已投递任务；执行端检查 expiresAt 并查询实际结果。lag 增长(500-200)×60=18000；扩容处理至700/s 后以200/s净速度需要90s。若 offset提前提交，lag可为0但业务未完成。

**追问：** 错消息 DLQ 后即可从监控消除吗？不，DLX 可能默认不可靠转移；确认目标和权限，记录未决业务、修复后限速回放并验证幂等/顺序。直接 requeue 永久坏消息会挤占 worker。保留期不足还会让 lag 恢复时数据不存在。

## 11. 扫雷自测（含答案和理由）

| 自测 | 答案与理由 |
| --- | --- |
| Consumer poll 后日志会删除？ | Kafka 不会，retention/compaction 独立于组的进度。 |
| Kafka offset 必然连续？ | 否，压缩/事务可产生空洞；offset不重编号，按读取顺序和下一位置处理。 |
| 新 group 使用 earliest 能读史上所有事件？ | 不能，最多从当前最早保留位置；删除数据要归档恢复。 |
| key 固定即可跨扩分区保持旧历史顺序？ | 否，哈希映射依赖分区数，旧记录不迁移。 |
| 6分区8传统组消费者都持分区？ | 否，同组有效分配每分区至多一个成员。 |
| minISR=2 等于 acks=all 只等待两个？ | 否，普通ISR模型等当前ISR条件；最小数是接受边界。 |
| 处理完0~9要 commit9？ | 应commit10，表示下一位置；commit9会重读9（若仍可见）。 |
| 10未完成、11完成可commit12？ | 不可跳过10，崩溃后从12恢复；按安全完成前缀。 |
| Kafka EOS 保证 SQL/邮件也恰好一次？ | 不保证，Kafka output/offset 事务与外部系统不同。 |
| RabbitMQ Topic Exchange 是保留日志？ | 否，该 exchange 只负责按模式选择队列。 |
| publisher confirm 和 consumer ack 同一性质？ | 两个方向，发布接受和消费责任结束，不代表彼此。 |
| 同一 queue 两消费者收到两份？ | 通常竞争处理同一份；广播需要独立队列。 |
| prefetch=0 表示不投递？ | 否，表示不设该额度上限，仍可能有其他限制。 |
| tag=7 可以换一个通道确认吗？ | 否，tag在本 Channel有意义，错误 ack 可使 Channel 关闭。 |
| 三节点 Quorum RF 能容忍两节点失效仍写？ | 否，至少2个形成多数派。 |
| TTL 到期能撤销外部支付？ | 否，过期不能回滚已投递/已完成的业务。 |
| 类型不变但金额单位改变是兼容？ | 结构可能兼容，语义不兼容，须版本迁移。 |
| Kafka lag 或 Rabbit ready 为0代表业务正确？ | 否，提前提交或 unacked/外部失败均可能隐藏未完成。 |

## 12. 速记、版本及一手来源

- Kafka 日志：Topic→Partition→Segment，offset 局部位置；Retention/Compaction 与消费独立，重放须有保留范围。
- Producer：key 路由+批处理；RF/ISR/minISR/acks 有不同保证，幂等 producer 不等于业务唯一。
- Consumer：group.id 区分独立应用；分区分配、position、commit、真实业务事务不同；再均衡 fencing 不覆盖 DB，提交连续完成前缀。
- RabbitMQ：Exchange+Binding→Queue；同队列竞争，Confirm 与 Ack 方向不同；prefetch 限制未确认，Quorum 多数派。
- 失败与运维：去重与业务同事务，TTL/DLX 有失败边界，观察每分区/队列的积压、最老年龄、复制和实际业务成功。

官方文档（2026-12-29 查证，固定讲解 Kafka 4.1、RabbitMQ 4.1，具体部署版本、协议和实现配置仍需核对）：

- [Kafka 4.1 Design](https://kafka.apache.org/41/design/design/)、[Producer Configs](https://kafka.apache.org/41/configuration/producer-configs/)、[Consumer Configs](https://kafka.apache.org/41/configuration/consumer-configs/)、[Topic Configs](https://kafka.apache.org/41/configuration/topic-configs/)、[Authorization and ACLs](https://kafka.apache.org/41/security/authorization-and-acls/)：日志、复制、幂等、事务、retention 与 group 参数。
- [KafkaConsumer 4.1 Javadoc](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)、[KafkaProducer 4.1 Javadoc](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html)：poll、position、commit、事务 API。
- [RabbitMQ 4.1 Exchanges](https://www.rabbitmq.com/docs/4.1/exchanges)、[Confirms](https://www.rabbitmq.com/docs/4.1/confirms)、[Consumer Prefetch](https://www.rabbitmq.com/docs/4.1/consumer-prefetch)、[Quorum Queues](https://www.rabbitmq.com/docs/4.1/quorum-queues)、[Classic Queues](https://www.rabbitmq.com/docs/4.1/classic-queues)：路由、确认、批量与复制。
- [RabbitMQ 4.1 TTL](https://www.rabbitmq.com/docs/4.1/ttl)、[Dead Letter Exchanges](https://www.rabbitmq.com/docs/4.1/dlx)、[Access Control](https://www.rabbitmq.com/docs/4.1/access-control)、[Java Client API Guide](https://www.rabbitmq.com/client-libraries/java-api-guide)、[Channel API](https://rabbitmq.github.io/rabbitmq-java-client/api/current/com/rabbitmq/client/Channel.html)：过期、转移边界和 AMQP 0-9-1 Java API。

验收：原13节涉及消息生命周期、分区与保留、顺序及热点、消费组/复制/提交、Schema、RabbitMQ拓扑/确认/复制/TTL、容量安全排障、面试与速记均原位保留并深化。实验结果如第9节，真实 Broker/Java 代码/CLI 未运行；全部容量和故障时间为教学假设，不作性能基准。
