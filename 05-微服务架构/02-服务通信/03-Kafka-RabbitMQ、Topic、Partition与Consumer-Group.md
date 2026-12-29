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

此处 true 的 publish 参数为 mandatory；它只保证未路由情况由返回机制暴露，不保证所有期望订阅存在（例如 eu-invoice binding 误删，但 audit 仍匹配）。持久声明的属性需要与已有资源一致，否则 Broker 会拒绝不兼容重新声明（例如同名队列不同类型）。确认动作和返回处理需在调用方状态机中统一跟踪 messageId/序号、超时、nack、连接中断；片段只打印 return，不是完整可靠发布器。单靠 waitForConfirmsOrDie 返回正常不能证明路由到了任何队列：对于 mandatory 未路由，Broker 通常先 basic.return 后 producer confirm ack。mandatory=false 且无其他路由可能直接丢弃未路由消息；可配置 Alternate Exchange 做额外路由。不存在的 exchange 则属于协议错误而非普通无匹配返回。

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

Durable 队列/交换机表示其定义能跨 Broker 重启保存（非临时拓扑）；持久消息 deliveryMode=2 表达消息持久要求；经典队列单副本不能因 durable 就变为复制容灾队列。Quorum Queue 用 Raft 多数派复制（4.1 默认应评估的高可用常规队列类型）；Quorum Queue 本身必须耐久，不使用经典镜像队列，镜像经典队列功能自 RabbitMQ 4.0 移除。

设单个 Quorum Queue 有 B1/B2/B3 成员，B1 leader。多数派要求 floor(3/2)+1=2。E42 由 leader 复制，达到多数派并确认后，若 B3 落后/不可用但 B1、B2 仍连通，可以继续；若只剩 B1，则无法形成多数派，不能承诺同样安全写入/消费可用。若旧 leader 隔离，剩余两节点能选 leader 并继续；不能把孤立少数派上的旧状态拿来当权威。5 副本需3个多数派，可承受2成员故障（假设多数派连通），成本是更多存储/网络/恢复工作。与 Kafka ISR ack=all 不同，Quorum Queue 是多数派复制机制，不能把 Kafka 的 min ISR 参数照搬到 RabbitMQ。

选择 Quorum 用于必须可靠完成的任务，配合 durable topology、正确的 producer confirm、manual ack 与幂等、容量监控；瞬态可丢数据或独立重放业务需要不同时可以评估经典队列或 Streams。任何单个设置都不提供任意外部支付 exactly once，也不能把副本当独立备份。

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
