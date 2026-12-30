# 03. Transactional Outbox、CDC 与可靠事件发布

本章建立一条可恢复的发布链路：订单事务 → 持久事件意图 → 发布者（轮询或 CDC）→ Kafka → 消费者事务。能推导为什么事件不会因正常的进程崩溃而悄悄消失、为什么重复不可避免、以及什么情况下仍然会丢失。所有业务 ID、时序、容量数字都是教学假设。

## 1. 双写（Dual Write）：从失败窗口推导 Outbox

### 1.1 两个独立资源不能靠交换调用顺序变成原子事务

初始：订单 O7 不存在，Kafka topic orders 也没有事件 E7。调用 createOrder 要生成事实 OrderAccepted；库存订阅这一事实。

| 操作及中断点 | 数据库 O7 | Kafka E7 | 业务后果 |
| --- | --- | --- | --- |
| DB 提交后，send 前进程退出 | ACCEPTED | 无 | 库存没有任何可重试的发送责任 |
| send 确认后，DB 约束失败而回滚 | 无 | 有 | 消费者已按不存在的订单预留库存 |
| DB 提交后，send 超时 | ACCEPTED | 未知 | 可能没接收，也可能接收但响应丢失 |
| 在 DB 事务内部 send 成功，随后 DB 回滚 | 无 | 有 | 把调用写在同一函数里并没有共享事务管理器 |

这里的未知结果（Unknown Outcome）与失败不同。客户端没有收到 ACK，只说明它不知道结果；若每次重试都生成新事件 ID，下游会把两次投递误认为两个事实。事务提交响应也可能丢失，不能凭 SQLException 推断订单一定回滚。提交后回调、内存队列和异步线程都存在进程退出后无法恢复的时间窗口；在 DB 锁内等待网络还会延长锁持有。

### 1.2 本地事务同时写业务事实与发送责任

Transactional Outbox（事务发件箱）是一个持久数据结构，和订单表由同一数据库事务管理。保证是：对订单 O7 的这次已提交变化，E7 的待发记录也存在；回滚则二者都不存在。发布传输与消费者事务仍独立。

~~~text
HTTP create(K7)
   |
   +-- 单一 DB transaction --+
   | orders: O7 ACCEPTED v1  |
   | outbox: E7 OrderAccepted|
   +--------- COMMIT --------+
                 |
       另一个进程（可重启）
          读取已提交意图
                 |
          Kafka append + ACK
                 |
          订阅者自身事务
~~~

API 的 201 仅承诺 O7 被持久受理以及发布责任落盘，不承诺库存已经预留。若业务要求在库存确认后才能接受订单，应定义 PENDING 等状态并使用后续业务协调（见同目录 [Saga 章节](02-Saga编排、事件协同与补偿事务.md)），而不是让 Outbox 假装跨服务 ACID。若动作都在同一个数据库，本地事务通常足够；若通知确实允许丢失，可明确用 best effort（尽力而为）。

## 2. 从表、事务和请求键构造稳定的 Integration Event

### 2.1 轮询版最小 PostgreSQL 18 Schema 与业务事务

下列 PostgreSQL SQL 用于学习，未在 PostgreSQL 实例执行；后文有独立本地实验模拟事务与崩溃窗口。以单订单每次状态变化产生一个集成事件为前提；若一次变化产生多类事件，唯一约束必须加上稳定事件序号或类型，而不能强行复用同一 ID。

~~~sql
CREATE TABLE orders (
  tenant_id text NOT NULL,
  order_id text NOT NULL,
  request_key text NOT NULL,
  amount_cents bigint NOT NULL CHECK (amount_cents >= 0),
  status text NOT NULL,
  version bigint NOT NULL,
  PRIMARY KEY (tenant_id, order_id),
  UNIQUE (tenant_id, request_key)
);
CREATE TABLE outbox (
  event_id text PRIMARY KEY,
  tenant_id text NOT NULL,
  aggregate_id text NOT NULL,
  aggregate_version bigint NOT NULL,
  event_type text NOT NULL,
  schema_version integer NOT NULL,
  payload jsonb NOT NULL,
  status text NOT NULL DEFAULT 'PENDING'
    CHECK (status IN ('PENDING','IN_FLIGHT','PUBLISHED','QUARANTINED')),
  attempt integer NOT NULL DEFAULT 0,
  next_attempt_at timestamptz NOT NULL DEFAULT now(),
  owner_token text,
  lease_until timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  published_at timestamptz,
  error text,
  UNIQUE (tenant_id, aggregate_id, aggregate_version)
);
BEGIN;
INSERT INTO orders VALUES ('T1','O7','K7',1200,'ACCEPTED',1);
INSERT INTO outbox
  (event_id,tenant_id,aggregate_id,aggregate_version,
   event_type,schema_version,payload)
VALUES
  ('E7','T1','O7',1,'OrderAccepted',1,
   '{"orderId":"O7","amountCents":1200,"currency":"EUR"}');
COMMIT;
~~~

1. 连接 A 在同一事务中先插入 O7，再插 E7；连接 B 在 READ COMMITTED 下无法看到未提交行。
2. E7 如果违反 PRIMARY KEY，事务应整体回滚（PostgreSQL 普通语句错误会使当前事务处于失败状态，直到回滚或回到 savepoint；不能通过捕获异常、回滚到 savepoint 然后提交 O7 来跳过 Outbox）。
3. COMMIT 成功后，B 在下一条 READ COMMITTED 查询可见两个记录。此时应用进程结束，独立发布者仍可恢复。
4. ORM 中要求同一事务/连接；延迟 flush 的异常仍应导致事务失败。另启线程/REQUIRES_NEW/另一数据源写 E7 都不是上述原子边界。

这里依赖数据库持久提交、备份恢复和权限约束；若运维恢复到 COMMIT 之前，Kafka 已存在 E7，则需要跨系统对账，Outbox 不是灾难恢复协议。

### 2.2 请求幂等不等于事件去重

K7 是客户端为一次创建意图生成的请求键，E7 是一次业务变化的事件 ID。两者生命周期不同。初始无订单：

| 顺序 | 操作 | 结果 |
| --- | --- | --- |
| 1 | 客户端 K7 金额 1200，服务提交 O7/E7 | 两条记录 |
| 2 | HTTP 201 响应断开 | 客户端不知道结果 |
| 3 | 重试 K7、1200 | 查询同一 tenant+request_key，返回已保存的 O7，不新建事件 |
| 4 | 重试 K7、9900 | 拒绝键复用冲突，不把原订单改价 |
| 5 | 新请求 K8、1200 | 可创建 O8/E8，金额相同不等于业务操作相同 |

并发 K7：用唯一约束串行化冲突；例如 INSERT ... ON CONFLICT (tenant_id, request_key) DO NOTHING RETURNING order_id，只在实际 INSERT 成功的事务中创建事件。若没有返回行，在 READ COMMITTED 后续语句读取胜出的已提交订单，核对金额等全部语义输入或持久化请求摘要；不可仅凭唯一冲突就返回成功（可能是另一个请求内容）。若胜出事务回滚，另一方可能成功插入。不要用无锁 SELECT not exists + INSERT 代替数据库唯一约束。若响应包含非确定字段，持久保存首次响应语义。请求键保留期应覆盖客户端重试窗口，过期后重复操作风险要有产品契约。

### 2.3 事件契约：ID、版本、路由、快照和存储

| 字段 | 精确含义 | 反例 |
| --- | --- | --- |
| event_id | 一个逻辑事件的身份，重投保持 E7；每次尝试另记 token | 改成 E7-retry-2 会绕过 Inbox |
| tenant_id / aggregate_id | 实体身份与路由范围；Kafka key 应采用无歧义组合，如 JSON 数组编码 T1/O7 | 两个租户都叫 O7，只有 O7 不能表达完整身份 |
| aggregate_version | 业务权威实体变化序，示例中 v1、v2；不是 Kafka offset | 自增 ID 先分配的事务未必先提交 |
| event_type / schema_version | 选择业务语义和解析版本 | schema v2 不表示订单状态 v2 |
| payload | 事务内确定的事实、金额单位、币种、必填/可选字段 | 把 ORM 所有内部字段自动导出会泄露细节 |
| created_at / published_at | 事件写入时间与发布器记录可靠确认时间；不是全局提交序 | PostgreSQL now() 为事务开始时间 |
| status / attempt / next_attempt_at / owner_token / lease_until / error | 轮询调度的可恢复状态；CDC 版通常不需要 | 拿到租约不代表 Broker 已接受 |

假设 O7 v1 金额 1200，v2 取消，v3 因另一业务逻辑调整金额。如果 E7 只存 O7，发布器在 v3 才查询订单，将取消或改价状态当作 v1 的接受事实发出。正确做法是持久化 v1 当时所需值，或明确定义为“实体有变化，请按版本/当前状态查询”的通知契约（不是历史事实）。大对象可保存受控引用与内容摘要，但需保证目标版本、授权、保留期；若先写对象再 DB 回滚会有孤立对象，先提交引用后对象上传失败会有不可读事件，需要暂存+校验+清理/修复策略。传输成本不能靠把可靠性问题移动到 URL 来消失。

## 3. Polling Publisher：认领不是投递，租约不是分布式锁

### 3.1 可执行的认领与状态迁移

初始 3 个 PENDING 行 E7/E8/E9，next_attempt_at 都已到期；发布器 A、B 各批量认领 2。为简化先不要求同聚合严格排序，后文解释顺序控制。

~~~sql
CREATE INDEX outbox_ready_idx
  ON outbox (next_attempt_at, event_id) WHERE status = 'PENDING';
CREATE INDEX outbox_expired_idx
  ON outbox (lease_until, event_id) WHERE status = 'IN_FLIGHT';

-- PostgreSQL 18，短 READ COMMITTED 事务。
-- $1 为每次批次唯一 token；$2 为 batch_size（例如 2）。
BEGIN;
WITH picked AS (
  SELECT event_id FROM outbox
  WHERE (status='PENDING' AND next_attempt_at <= now())
     OR (status='IN_FLIGHT' AND lease_until <= now())
  ORDER BY next_attempt_at, event_id
  LIMIT $2
  FOR UPDATE SKIP LOCKED
)
UPDATE outbox o
SET status='IN_FLIGHT', owner_token=$1,
    lease_until=now()+interval '30 seconds', attempt=attempt+1
FROM picked p WHERE o.event_id=p.event_id
RETURNING o.event_id,o.tenant_id,o.aggregate_id,o.aggregate_version,
          o.event_type,o.schema_version,o.payload,o.attempt;
COMMIT;
~~~

参数用驱动绑定，而不是拼接字符串；仅认领提交成功才向 Broker 发送。若认领 COMMIT 响应未知，可以用 token 查实际行再决定，或者等租约到期恢复。FOR UPDATE 在事务内锁住选中行；SKIP LOCKED 不等待其他事务持有的行锁，提供适合队列的非一致性视图，不适用于需要完整一致数据集的统计查询（也不是跳过所有表级锁）。A 已锁 E7/E8 尚未提交时，B 跳过两行并认领 E9；A/B 提交后释放数据库行锁，但 IN_FLIGHT 状态/租约仍持久。实际查询计划需要 EXPLAIN (ANALYZE, BUFFERS) 在测试库验证；OR、过期顺序和索引分布可能导致扫描或排序，可分开做 pending/expired 两种批次。不要承诺索引必被采用。

发送得到可靠 ACK 后，执行带 token 的条件更新：

~~~sql
-- $1=event_id, $2=token；检查受影响行数
UPDATE outbox SET status='PUBLISHED',published_at=now(),
    owner_token=NULL,lease_until=NULL,error=NULL
WHERE event_id=$1 AND status='IN_FLIGHT' AND owner_token=$2;

-- 失败或未知结果：保留 event_id，应用计算有上限的退避+随机抖动 $3
UPDATE outbox SET status='PENDING',next_attempt_at=$3,
    owner_token=NULL,lease_until=NULL,error=$4
WHERE event_id=$1 AND status='IN_FLIGHT' AND owner_token=$2;
~~~

返回 1 行说明该 token 仍是所有者，0 行说明被接管或已经完成，不能强制覆盖。这个实现允许租约过期但尚未被接管的 token 完成（只要 owner_token 未被改变），如果策略要求严格截止，还要增加 lease_until > now() 条件，代价是成功发送也可能被重投。续租也用 token 条件更新；超时应该略大于发送时限，批量越大越需考虑后续事件等待租约耗尽。不能把 network send 放在长数据库事务里；会持锁和连接等待，且网络成功但数据库更新失败的窗口仍存在。

### 3.2 精确故障时序：为什么 token 不能防止重复发送

| 时刻 | DB E7 | Broker 中 E7 个数 | 事件 |
| --- | --- | ---: | --- |
| 0 s | PENDING | 0 | 初始 |
| 1 s | IN_FLIGHT token A, lease 31s | 0 | A 短事务认领成功 |
| 2 s | 同上 | 1 | A 发送成功，但 ACK 丢失 / A 暂停 |
| 32 s | IN_FLIGHT token B, lease 62s | 1 | B 重新认领 |
| 33 s | 同上 | 2 | B 发送相同 E7，新的 producer session 可重复 |
| 34 s | PUBLISHED | 2 | B 收 ACK，条件更新成功 |
| 35 s | PUBLISHED | 2 | A 恢复，旧 token 更新 0 行；若旧线程在恢复时再 send，可能更多 |

token 对 DB 状态具有 fencing（隔离旧持有者）效果，但 Broker 并没有和 DB 原子检查 token。若反过来先 PUBLISHED 再 send，A 在两者之间崩溃，轮询永远跳过 E7，除非独立对账发现。At-least-once（至少一次）倾向接受重复来避免正常故障路径的静默漏发；必须有可靠持久确认、保留和持续恢复，不表示任意事故永不丢。

轮询间隔为 1 秒时，空载新行通常等待下一次扫描（不是保证小于 1 秒，调度、连接、积压会延长）；改 100 ms 会增加空查询。批量大小 200、10 个 worker 可能同时占 2000 行租约并冲击连接池/发送缓冲；应以数据库和下游容量限并发，不能仅通过无限 worker 追积压。

### 3.3 Kafka 确认具体是什么（Kafka 4.1）

示例 topic orders（常规 ISR 模式，未启用改变确认语义的 Eligible Leader Replicas 特性），复制因子 3（L 为 leader，F1/F2 为 follower），min.insync.replicas=2，客户端 acks=all、enable.idempotence=true。ISR（In-Sync Replicas）是当前同步副本集合，并不是所有配置副本的固定列表。acks=all 要求全部当前 ISR 确认；ISR 数量小于 min.insync.replicas 时写入不能获得该成功保证。

- ISR={L,F1,F2}：这条记录复制至当前 ISR 后确认，A 才允许更新 PUBLISHED。异步 send 返回 Future 不是 ACK；客户端仅接受进缓冲区也不是发送成功。需等待成功 callback 或 Future.get，并处理异常、超时未知结果。
- ISR={L,F1}：F2 落后，仍满足 2；若只剩 L（不满足门槛），请求失败或超时，A 进入重试/租约恢复；不能为了清空积压改 PUBLISHED。
- 改 acks=1：leader 本地日志接收后即可响应，随后 leader 故障且其未复制记录被新 leader 遗失时可能丢失；不应把它和上述持久接受条件混为一谈。
- 改 acks=0：不等待服务器确认，更不适合这里的可靠发布语义。

Kafka 幂等 producer 使用 producer ID、epoch、分区序列号识别协议重试；Kafka 4.1 配置要求 acks=all、retries>0、max.in.flight.requests.per.connection<=5（且不与幂等设置冲突），但应用重新调用 send 或新 producer 生命周期中的同一业务事件不自动由 event_id 去重。Kafka transactions 可为 Kafka 内 consume-transform-produce 提供协调的记录和 offsets 提交语义（消费者选择 read_committed），不自动让 PostgreSQL 事务或外部支付加入该事务。详见 [Kafka 与消费者专题](../02-服务通信/03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)。

官方版本依据：[PostgreSQL 18 INSERT（ON CONFLICT）](https://www.postgresql.org/docs/18/sql-insert.html)、[Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)、[Date/Time Functions](https://www.postgresql.org/docs/18/functions-datetime.html)、[PostgreSQL 18 SELECT（锁与 SKIP LOCKED）](https://www.postgresql.org/docs/18/sql-select.html)、[Kafka 4.1 Producer Configs](https://kafka.apache.org/41/configuration/producer-configs/)、[Kafka 4.1 Broker Configs](https://kafka.apache.org/41/configuration/broker-configs/)。等价业务模式参考 [AWS Transactional Outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)。

## 4. CDC：理解日志、复制槽、快照，而不是把数据库当消息队列

### 4.1 PostgreSQL WAL、逻辑解码与三种进度

CDC（Change Data Capture）捕获变化。日志型 CDC 的源是数据库的提交日志：PostgreSQL WAL（Write-Ahead Log，用于崩溃恢复，由数据页修改前的持久日志保障恢复）经 logical decoding（逻辑解码）转为行变化。MySQL Binlog 也可作为 CDC 源，但格式、位置、GTID 和保留策略不是 PostgreSQL LSN/复制槽，不能套用下面 SQL。轮询读取表当前状态；日志型 CDC 解析变化历史，不是每隔 10 ms 全表查询。

事务 T1 写订单与 E7，再提交；事务 T2 写 E8 后回滚。正常提交语义下，下游只能将 T1 提交的 E7 当业务事实，不能在 T2 提交前按 E8 分配库存；若底层插件支持流式传送未完成事务片段，解码客户端也必须正确处理事务提交/中止边界，不得把预提交片段当已提交事实。PostgreSQL pgoutput 是内建逻辑复制输出插件；publication（发布集合）选择参与复制的表/操作；replication slot（复制槽）保存独立消费流的保留状态；LSN（Log Sequence Number）是 WAL 位置，既不是事件 ID 也不是 Kafka partition offset。

~~~text
DB WAL / slot                       Kafka Connect                  Kafka                  库存数据库
restart_lsn <= confirmed_flush_lsn  源 offset + in-flight records  topic partition offset  inbox/业务版本
    | 保留起点     | 已确认接收           | 重启恢复源端位置         | 可读取的日志位置       | 业务效果
~~~

具体故障模型（LSN 为简化十六进制示意，不是实测）：

| 步骤 | 源端变化 | Connect 持久 offset / Kafka | 说明 |
| --- | --- | --- | --- |
| 1 | E7 提交位置 0/100 | 上次 offset 0/080；无 E7 | 槽须保留必要 WAL |
| 2 | Connector 解码 E7 | E7 已持久写 Kafka offset 42，但源 offset 尚未持久化 | Kafka 和源位置是不同对象 |
| 3 | Connector 崩溃后恢复 | 从持久恢复位置继续，可能又读 E7，写 offset 43 | 稳定 E7 ID 吸收重复 |
| 4 | 持久源 offset 推进到 0/100，反馈槽 | 槽 confirmed_flush_lsn 可推进；restart_lsn 可能仍较早（如需要旧 WAL） | 不是库存已提交 |
| 5 | 消费者读取 42，业务事务后提交 group offset=43 | 若 43 正好是重复 E7，去重后再提交 44 | Kafka group offset 是下一条消费位置 |

不要把 observed LSN（看到）、confirmed_flush_lsn（客户端确认收到）、Connect 持久源位置、Kafka ACK 与库存结果混同。PG 18 的槽位置在数据库 checkpoint 时持久化，崩溃后可能重发近期数据；Kafka Connect 的 offset 提交节奏、是否支持源端 exactly-once、连接器实现与配置影响实际窗口，示例按至少一次推理。反例：只看 current_lsn - confirmed_flush_lsn 接近 0 就删除所有业务历史，消费者仍可能长时间停机。

排查用 PostgreSQL 18：

~~~sql
SELECT slot_name,active,restart_lsn,confirmed_flush_lsn,
       wal_status,safe_wal_size, catalog_xmin,
       pg_wal_lsn_diff(pg_current_wal_lsn(),restart_lsn)
          AS approx_retention_bytes
FROM pg_replication_slots WHERE slot_type='logical';
~~~

active=false 并不删除永久槽，restart_lsn 后 WAL 仍可能保留；长事务、低读取进度或 catalog_xmin 可能阻碍清理资源。差值是 WAL 位置差，不等同磁盘实际文件大小或延迟秒数；多个槽共享 WAL，不能把各差值直接相加。max_slot_wal_keep_size=-1 允许无限槽 WAL 保留；若设置 10 GB 上限，达到检查点时可能丢弃所需 WAL，不能简单接着读。保留上限保护主数据库、但代价是槽可能失效并需要恢复。不能擅自删槽治磁盘告警，必须先确定 E7 等未传输责任是否可重建。

### 4.2 Debezium 3.4 EventRouter：从私有日志转换为稳定公共事件

推荐 CDC 版 Outbox 为 append-only（仅插入），不同时维护轮询的 IN_FLIGHT/PUBLISHED 更新。以下为另一个部署方案，不要对同一份业务启用两个发布者而无迁移控制。使用 Router 默认字段，额外字段显式放入消息 header；订单业务仍与该表 INSERT 同一事务。

~~~sql
CREATE TABLE outbox_cdc (
  id uuid PRIMARY KEY,
  aggregatetype text NOT NULL,
  aggregateid text NOT NULL,
  type text NOT NULL,
  payload jsonb NOT NULL,
  aggregate_version bigint NOT NULL,
  schema_version integer NOT NULL
);
-- 在业务事务中写订单 O7 与下面事件（此片段只展示事件 INSERT；建表与 publication 由管理员事先完成）。
INSERT INTO outbox_cdc VALUES (
  '00000000-0000-4000-8000-000000000007',
  'orders','["T1","O7"]','OrderAccepted',
  '{"orderId":"O7","amountCents":1200,"currency":"EUR"}',1,1
);
CREATE PUBLICATION order_outbox_pub FOR TABLE outbox_cdc;
~~~

在隔离环境由数据库管理员配置 wal_level=logical、足量 max_replication_slots 与 max_wal_senders，配置授权的 REPLICATION 登录及快照表 SELECT 权限、pg_hba/连接 TLS；由管理员预建 publication，避免连接器使用全库超级权限。以下为 Kafka Connect 配置的核心片段，尚未部署；需要实际 broker、converter、认证、连接器插件和安全的秘密注入设置，数据库账号不是示例里的明文凭据。

~~~properties
connector.class=io.debezium.connector.postgresql.PostgresConnector
plugin.name=pgoutput
topic.prefix=ordersdb
database.dbname=orders
slot.name=order_outbox_slot
slot.drop.on.stop=false
publication.name=order_outbox_pub
publication.autocreate.mode=disabled
table.include.list=public.outbox_cdc
snapshot.mode=initial
transforms=outbox
transforms.outbox.type=io.debezium.transforms.outbox.EventRouter
transforms.outbox.table.fields.additional.placement=type:header:eventType,aggregate_version:header:aggregateVersion,schema_version:header:schemaVersion
transforms.outbox.route.by.field=aggregatetype
transforms.outbox.route.topic.replacement=outbox.event.${routedByValue}
~~~

当上述 INSERT 提交，原始 CDC record 概念上具有 source、op=c（create）、after={id, aggregatetype, aggregateid, type, payload, ...}。SMT（Single Message Transformation）在 Kafka Connect 内对记录做转换：Topic=outbox.event.orders、key 为 aggregateid 字符串、header id 为 UUID、header eventType=OrderAccepted、aggregateVersion=1、schemaVersion=1，value 为 payload（实际编码由 converter 和 JSON expansion 配置决定，不保证等于一个原生 JSON 对象）。数据库列不应通过原始表 CDC 直接充当业务契约；若同连接器输出心跳等非 Outbox 记录，应通过 SMT predicate 限定 topic 以避免拿不存在的 after.id 做转换。默认 EventRouter 假设事件行 INSERT；更新行不是正常事件产生操作，清理 delete 应按专用转换策略过滤并实测，不能把删除理解成 OrderCancelled。

若用直接业务表 CDC，库存表的 UPDATE 可能只是后台修复或内部字段变更，消费者却不得不了解内部 schema 和变更原因。Outbox+CDC 明确领域事实，数据复制/分析需要行历史时可以单独保留原始 CDC 流，不混用业务事件语义。

### 4.3 Snapshot 必须和日志位置成对恢复

初始：表里有早期 E1，连接器从未运行。假设连接器使用一致快照并记录衔接日志位置 P。扫描中事务新插 E2 提交（P 之后）。

~~~text
一致快照（边界 P）：  E1 --------> snapshot READ E1
P 后提交 WAL：          E2 ------> stream CREATE E2
~~~

Debezium 3.4 snapshot.mode=initial 在无存储 offset 时进行初始快照，扫描可见记录并生成 READ (r) 事件，完成后继续从日志边界传输后续变化。若 E1 先前通过轮询已投递过，快照可能重放；部署时需验证 EventRouter 的快照消息实际转换结果，消费者按 id 幂等。若错误地先 SELECT 到 E1，随后从 E2 之后的最新 WAL 位置启动，E2 不在旧快照又被跳过，产生漏发。snapshot.mode=no_data 不复制现存行，仅从可用的日志位置捕获变化；若老 E1 对应 WAL 已被移除，就没有 E1 的发送保障。initial_only 完成快照后不继续增量，不适用持续发布。when_needed 可在缺少 offset/位置失效时触发快照，但新快照不能复活已被清理的 E7，必须对账。不要在未了解位置与表保留责任时重置 offset 或 slot。具体一致快照、隔离级别、重试及 schema 变化使用部署版本支持的组合，不能任意拼接自制快照+tail WAL。

官方文档：[PostgreSQL 18 Logical Decoding](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html)、[pg_replication_slots](https://www.postgresql.org/docs/18/view-pg-replication-slots.html)、[Replication Settings](https://www.postgresql.org/docs/18/runtime-config-replication.html)、[Debezium 3.4 PostgreSQL Connector](https://debezium.io/documentation/reference/3.4/connectors/postgresql.html)、[Debezium 3.4 Outbox Event Router](https://debezium.io/documentation/reference/3.4/transformations/outbox-event-router.html)。配置为教学草案，未部署真实 CDC 集群。

## 5. 幂等消费、顺序缺口与 Poison Record

### 5.1 Inbox：把消费去重与本地效果做成同一事务

假设 Kafka partition 2 offset 42、43 都是 E7。inventory 表 O7 尚未预留；group inventory-service 的已提交 offset=42。Inbox（消费者处理记录）是独立的去重表，唯一键 (consumer_scope,event_id) 表达某业务处理器已完成的效果，不是全局所有消费者。通知处理器也需要处理 E7，所以不能跨两个业务用途共享无 scope 的“全局已消费”标记。

~~~sql
CREATE TABLE inbox (
  consumer_scope text NOT NULL,
  event_id text NOT NULL,
  processed_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer_scope,event_id)
);
CREATE TABLE reservation (
  tenant_id text NOT NULL, order_id text NOT NULL,
  reserved boolean NOT NULL,
  PRIMARY KEY (tenant_id,order_id)
);
BEGIN;
INSERT INTO inbox (consumer_scope,event_id)
VALUES ('inventory-v1','E7')
ON CONFLICT DO NOTHING RETURNING event_id;
-- 应用只有拿到返回行才做下列业务写入；
-- 若返回 0 行，消费已完成，不再执行业务写入。
INSERT INTO reservation VALUES ('T1','O7',true);
COMMIT;
-- 数据库事务确认成功后才提交 Kafka 分区 offset=43
~~~

上述第二个 INSERT 必须由应用按第一个 INSERT 的结果分支执行，不是将两条 SQL 无条件连续跑。并发重复 E7 由唯一约束控制：首个事务未提交，另一个插入可能等待；首个回滚，第二个可以取得处理权；首个提交，第二个返回空。业务写入失败时也回滚 Inbox，不能提前单独提交标志。

| 故障点 | Inbox | reservation | group offset | 恢复结果 |
| --- | --- | --- | --- | --- |
| 插入 Inbox 后、业务提交前崩溃 | 无 | 无 | 42 | 重读 42，正常处理 |
| DB 提交后、offset commit 前崩溃 | E7 | true | 42 | 重读 42，命中 Inbox，跳过效果，再提交 43 |
| 读 offset 43 | E7 | true | 43 | 仍是 E7，跳过，再提交 44 |
| 错误方案先 commit 43 再写 DB，崩溃 | 无 | 无 | 43 | offset 42 业务效果可能丢失 |

需要关闭或约束自动提交（例如 consumer enable.auto.commit=false；使用受控 offset commit），并确保一分区的并行任务仅推进已连续完成的 offset 前缀。如果 offset 42 仍失败而 43 完成，不能提交 44。Kafka consumer group offset 是下次读取位置，不是业务数据库事务。外部邮件、支付不在 Inbox 数据库事务内：若支付成功而 Inbox 回滚，下次可能重复扣款。需使用稳定支付业务键、对方幂等接口/状态查询，或在本地业务事务再写一个下游 Outbox；仍要对账未知结果。Kafka EOS 并不能替代这些措施。

### 5.2 同 key 的 Kafka 记录也可能业务版本反序

聚合 O7 的版本必须由权威订单服务在提交状态变化时生成。示例用乐观并发控制：UPDATE orders SET status='CANCELLED',version=version+1 WHERE tenant_id='T1' AND order_id='O7' AND version=1 RETURNING version；返回 1 行时版本=2，在同事务写 Cancellation E8 v2；否则重新读取业务状态再决定，而不是无条件加版本。并发两个更新只有一个能在 version=1 条件下成功。

即使数据库序列先分配 ID=10 的事务 T1 暂停，另一个 T2 先分配 11 并提交，轮询只能读 T2；序列 ID、时间戳、提交序不等价。对于同一 O7，前述 version 更新约束能保证业务版本连续提交（假设每版都有一条事件），但发布顺序可能相反：A 认领 v1 后网络超时，B 认领 v2 后率先发送，Kafka 同 key 分区中 offset 50=v2、51=v1。Kafka 只保存到达日志的顺序，无法重排成领域版本。多个数据库或分区更不存在自动全局顺序。事务 CDC 可减少同一源的并发轮询重排，但快照、重放、路由/生产者配置也需核对。

投影（projection，下游按事件维护的读取状态）初始 O7 version=0：

| 收到 | 仅接受 v=current+1 的状态机 | 如果无条件覆盖 |
| --- | --- | --- |
| v2 CANCELLED | 缺 v1，不能应用；暂存 v2，等待/补查缺口 | 状态 CANCELLED v2 |
| v1 ACCEPTED | 应用 v1，version=1；再应用暂存 v2 | 错误退回 ACCEPTED |
| 重复 v2 | Inbox/版本条件识别重复，不再处理 | 可能再次释放库存 |

处理缺口不能只 nack offset 50 并永远不读 51；若早期版本就在日志后面，会死锁式阻塞。因此可在 DB 事务中保存 v2 到持久 gap buffer（唯一 event_id、aggregate_version），提交 offset 51（代表责任已转给持久缓冲，并非已经产生业务效果），然后读 v1 触发连续应用。只有实际应用时标记 Inbox 已完成；暂存和已应用要分不同状态。另一方案是在发布器按 aggregate 分桶并保证前一版确认才发下一版（失败阻塞该聚合而非所有键）；固定 Kafka key/partition 映射、受控消费并发、版本条件共同保证所需粒度。增加 partition 数可能改变默认按 key 的映射，迁移期间需单独定义顺序策略。对于“最新状态快照”而非每步不可丢的副作用，可用 version>current 的条件更新直接忽略旧版本；对增减库存、财务流水等每步事实不能这样跳过差额。顺序需要针对业务语义选择。

### 5.3 毒记录与修复：失败不等于已发布

E8 v2 的 payload amountCents="abc" 不符合 schema；E9 v3 合法。Broker 连接超时可用有上限的指数退避和抖动；永久序列化错误继续每秒尝试没有价值。把 E8 标记 QUARANTINED（隔离），保留原 payload/错误类型/event_id/aggregate/version/重试记录；不得改 PUBLISHED 或删除来制造“零积压”。若 v3 依赖 v2，暂停 O7 的后续事件或在消费者保存缺口，其他 O8 不受影响。隔离到 DLQ（Dead Letter Queue，死信队列）需要确认其持久接受，再保存责任转移状态，否则丢失未修复责任；错误与原 payload 可能含敏感数据，限权和脱敏。

修复分两种：

- 事件原本合法，只是新发布器不识别旧 schema：部署兼容转换器，按原 ID、原事实重试，尝试 ID 另记。若部分消费者早已成功，Inbox 去重。
- 业务事实本身错误：不应把同 E8 的历史内容悄悄改成新业务结果（不同消费者可能处理不同内容却都去重）；按业务批准发布显式 correction 事件，引用原 E8，说明撤销/补偿；若尚未任何消费者看到，也需审计确定同 ID 修复的边界。

CDC 的 source offset 可能代表批次/事务/位置，不能用“跳一条 offset”想当然解决毒记录，可能漏同批正常记录。先保存源记录和部署配置、准确定位 ID/LSN、broker offset，确认可恢复范围；通过修转换或受控重放，核对业务 ID 和目标消息，避免把连接器 reset 到日志末尾。普通重放仍使用稳定 ID；若确实要重建新 projection，使用隔离的新 consumer_scope、目标存储和完整的数据起点，而非清生产 Inbox 让所有历史支付再执行。

## 6. Cleanup、容量与恢复：什么时候才可以删除发送责任？

### 6.1 轮询与 CDC 采用不同的删除证明

轮询表的 PUBLISHED 表示获得了约定的 Broker ACK，不表示所有消费组完成。一个清理批次的教学 SQL：

~~~sql
WITH expired AS (
  SELECT event_id FROM outbox
  WHERE status='PUBLISHED'
    AND published_at < now() - interval '7 days'
  ORDER BY published_at,event_id
  LIMIT 1000 FOR UPDATE SKIP LOCKED
)
DELETE FROM outbox o USING expired e
WHERE o.event_id=e.event_id AND o.status='PUBLISHED'
RETURNING o.event_id;
~~~

7 天是假设的操作重放窗口，不是通用最佳值。按小批次提交减少长事务；生产中根据批量耗时、表死元组、autovacuum、复制和查询计划调整。E7 发布 8 天，E8 8 天前创建但 QUARANTINED，E9 发布 2 天：只有 E7 符合上述条件。若依赖 E7 重建已过期的 Kafka 记录，必须另外验证归档责任；不能把“已清理”当作所有订阅者处理成功。Inbox 去重期限也需覆盖可能的历史重放；如果 Kafka 保留 14 天但 Inbox 仅 3 天，第 4 天的重放可能重复扣库存。

CDC append-only 表普遍没有 published_at。需由系统建立可证明交付的水位：例如保留经确认发布的 event_id 审计/归档，并记录对应数据库源位置、Kafka 目标位置、快照边界，再删除已确认且超过恢复窗口的行。仅看到源端 confirmed_flush_lsn=0/900，不能直接把 created_at < 某时间的整表删除：行时间不等于提交 LSN，长事务和快照会跨时间边界；槽反馈也不能证明所有下游消费。若只有按时间删除策略，应明确保留窗口、失效后恢复来源和对账，并验证截止点之前所有待传事实能够恢复，不要假设读过就安全。删除动作产生 WAL，CDC 转换器必须过滤 cleanup delete（按实际版本/配置集成测试）。slot 所需 WAL 与表行保留是两回事：删除行不会立即消除滞后槽的 WAL，槽失效后被删行也无法靠新快照复活。

时间分区的另一个约束：PostgreSQL 18 分区表全局 UNIQUE/PK 要包含全部分区键；按 created_at 分区时不能直接假设原 event_id 单列全局唯一约束无改动可用。可选独立未分区 ID registry（同事务写入）或调整分区/幂等设计；先论证身份保证。只在整个旧分区没有未完成责任、迟到记录或重放需求时，才归档/drop 分区；E8 在旧分区会阻止整体删除。不能因 E8 一个失败就删除分区，也不必无期限留全部事件：可以先持久归档并证明责任、维护修复队列。参考 [PostgreSQL 18 Partitioning Limitations](https://www.postgresql.org/docs/18/ddl-partitioning.html#DDL-PARTITIONING-DECLARATIVE-LIMITATIONS)。

### 6.2 从基线输入推算积压、追赶时间和容量

假设平均每秒 200 条，每条 payload 2,000 字节，均匀到达；无发布能力持续 2 小时；恢复后总发布能力每秒 500 条且接收端能跟上。计算采用十进制 GB，不是实测吞吐。

| 项目 | 推导 | 结果 |
| --- | --- | --- |
| 1 小时原始 payload | 200 × 2000 × 3600 | 1.44 GB |
| 2 小时积压 | 200 × 7200 | 1,440,000 条 / 2.88 GB |
| 恢复净速率 | 500 - 200 | 300 条/s |
| 理想排空时间 | 1,440,000 / 300 | 4800s = 80 分钟 |
| 恢复能力改为 200/s | 200 - 200 = 0 | 原积压不会下降 |
| 恢复能力改为 150/s | 每秒新增 50 | 积压继续增长 |

实际容量还要测量行头、JSONB 编码、索引、WAL、表膨胀、物理副本和备份；WAL 含其他表事务，不必与 2.88GB 成比例。假如数据库只有 2GB 可安全使用空间，单纯按 payload 估算已不足以撑过 2 小时。明确 API 是否允许继续受理：若投递 SLO 为 30 秒内到 Kafka，oldest_pending_age=2h 时即使订单 API 99.9% 成功也不满足此目标。业务需选择限流、暂停特定需要及时通知的入口或显式接受更长 SLA，而不能靠忽略告警维持受理成功。恢复限速按最慢下游能力设置；如果库存只能消化 250/s，发布加速到 500/s 只是把积压推到 Kafka；应估算消费保留期和磁盘空间。

SLO（Service Level Objective）针对不同链路分别计量：例如受理成功率；从业务提交到 Kafka ACK 的 p99 与超时比例；从受理到库存可见的时延。created_at 是事务开始附近的代理指标，不能精确替代提交时刻；若使用，指标须注明起点，避免长事务导致误判。至少监控未发布条数/最老年龄、PENDING/IN_FLIGHT/QUARANTINED 各分布、lease 回收与错误、发送 ACK 延迟、Connect source lag/槽 WAL 位差及磁盘、Kafka 消费者 lag、Inbox/修复队列。若 1 个 E8 卡 5 小时而其余 10 万条都正常，数量告警可能沉默，最老年龄和按类型/分片指标可定位。

### 6.3 主库切换、槽同步与业务数据时间线

假设 primary P 的 O7/E7 已提交且 Kafka 有 E7；physical standby S 只复制到 E6 前（异步复制）。若直接 promote S，订单 O7 不存在而 Kafka 仍有 E7，即使新的 connector 运行健康，也已形成孤立事实。RPO（Recovery Point Objective，可接受的数据时间损失）必须覆盖订单数据库、源日志、持久 offset 与消息保留的组合，而不能单独规定数据库 RPO。若 S 数据已追到 E7 但没有正确的逻辑槽，随手在新主库创建槽从“现在”开始会跳过旧未发布 E8（若 E8 已在其 WAL 中）。

PostgreSQL 18 支持 failover logical slots；Debezium 3.4 slot.failover=true 用于创建 failover 槽（PG 16 及以前不具备该方式）。配置不是一行就自动无损：主库指定 synchronized_standby_slots 对应物理复制槽，目标 standby 配置槽同步（sync_replication_slots=true），物理复制槽、hot_standby_feedback、primary_conninfo 中必要的数据库连接信息与权限按 PG18 要求配置。同步异步进行，应在切换前验证目标 standby 上目标槽已同步、仍有效且持有必要 WAL；待晋升节点必须达到所需复制进度。用 pg_replication_slots 查 failover/synced/temporary/invalidation_reason/restart_lsn/confirmed_flush_lsn；非临时、synced 且有效才可作为可用候选，仍需比对 connector offsets 与具体故障点。同步位置不同可能重发，事件 ID 不变。强制故障转移无法确保预检查成功时，停用自动发布、对账权威状态、从可靠归档/快照恢复，不盲目复建新槽。旧主库需 fencing，不能双主同时发布同一实体的新业务事实。

备份恢复也有同样问题：如果 DB 从 t=120 恢复到 t=100 而 Kafka 已有 t=101..120 的事件，不能把这些 Kafka 事实简单抹去或让重放自动修复。需要冻结流量，确定权威恢复点，按订单 request_key/event_id 检查缺失、孤立事实和消费者结果，补发确认缺的、对错误外部效果作业务补偿，保存修复记录；如果允许重复消费要维持身份一致。验收时演练具体 connector 重启、快照、slot WAL 缺口、主库故障，分别验证数据、消息与业务效果不变量。

版本依据：[PostgreSQL 18 Logical Replication Failover](https://www.postgresql.org/docs/18/logical-replication-failover.html)、[Logical Decoding Slot Synchronization](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html)、[Debezium 3.4 PostgreSQL Connector](https://debezium.io/documentation/reference/3.4/connectors/postgresql.html)。未执行真实故障切换。

### 6.4 选型、安全、Schema 演进：从机制选择而非技术标签

假设服务 A 每秒 5 个事件、目标 3 秒内发布、无现成 CDC 平台：可先用两 worker 短事务轮询、1 秒间隔和有界批量，实测是否满足主库开销与时延。服务 B 每秒 2000 条、已具备由平台维护的 Kafka Connect 及槽监控、低延迟目标：优先评估日志型 CDC，避免频繁轮询更新写放大，但需验证 WAL、恢复、Schema 和 Connector 的能力；若 B 的主库不允许逻辑复制或不能接受槽风险，规模并不自动令 CDC 成为唯一解。对承诺实时原子交易、且所有参与资源真正支持协调式 2PC（two-phase commit，两阶段提交）的场合，可评估协调事务与阻塞/可用性成本；Outbox 适用于业务允许最终完成的发布责任。不是所有 Kafka 与数据库驱动都共享 XA。若通知允许丢失，可省 Outbox；同库变更先用本地事务。

安全划分：应用角色只 INSERT 本服务 outbox 并更新业务表；轮询角色仅 SELECT/受控 UPDATE/DELETE 必要 Outbox 行；CDC 使用范围尽量窄的 publication 与权限，但逻辑复制接口的权限可能非常敏感，table.include.list 是连接器过滤配置而非独立安全边界。Broker 发布者只获目标 topic 写权限，消费者按 topic、group 限权；不要将登录 Token、凭证或完整个人信息放入可长时间保留和重放的 payload/日志。多租户隔离须校验 tenant 与 key，不能仅相信客户端提供的 tenant 字符串。

Schema 场景：v1 amountCents=1200，v2 直接把同字段改为 amountEUR=12 的语义会让旧消费者误解。先发布兼容的新字段（明示单位和默认值），允许新消费者理解旧消息，再观察旧消费者升级与历史窗口，最后停旧字段；如果必须不兼容，使用新 schema_version、明确转换或不同契约，不能在原 field 名下悄悄改单位。测试新 producer/旧 consumer、旧历史/新 consumer、connector converter、回滚、清理及重放。Schema Registry 的结构兼容检查不能自动发现字段单位变化；内部 ORM 增列与公共 event schema 分离。

Outbox 不是 Event Sourcing（事件溯源）：订单数据库是权威状态，Outbox 仅记录发送责任，可清理；事件溯源把完整事件历史当作权威，重建状态可能需要从起点或已知快照+增量开始，不能用普通 Outbox 清理窗口删除唯一历史。CQRS（Command Query Responsibility Segregation）则将写模型与读取模型按用途分离，也不要求一定使用事件溯源。本章不抢跑其投影建模，详见 [CQRS 与 Event Sourcing](04-CQRS、Event-Sourcing与读写模型分离.md)。补偿和幂等设计详见 [Saga](02-Saga编排、事件协同与补偿事务.md)、[幂等键与一致性校验](05-幂等键、去重表与一致性校验.md)、[Kafka 分区和 Consumer Group](../02-服务通信/03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)。

## 7. 排障：给定 O7 存在但库存无记录，逐层缩小范围

| 查找对象 | 若看到的证据 | 下一步 |
| --- | --- | --- |
| 业务 tenant+request_key | O7 不存在或事务回滚 | 核对 response/commit 未知结果，不立即补发 OrderAccepted |
| Outbox E7 | PENDING 且 next_attempt_at 到期 20 min | 查 poll worker 健康、认领 SQL、索引和锁；若 IN_FLIGHT lease 过期，检查接管和旧 token |
| CDC slot、LSN/connector offset | slot inactive、required WAL 不可读 | 先保留证据和可重建来源、核实快照/offset，不能 reset 到最新 |
| Broker topic/key/partition/offset | E7 已存在 offset 42、43 | 重复发送有可能正常；验证可靠 ACK 与有效 EventRouter 目标 |
| consumer group | lag 高 / offset 已过 43 | 查事务错误、rebalance、offset 是否提前提交，核对 Inbox/reservation |
| consumer 业务状态 | Inbox 有 E7 但 reservation 无 | 检查是否分成两个事务或记录错误；核对权威数据和修复责任 |

当 E7 已过 Kafka retention（消息保留期限），日志查询不到并不自动证明从未发送。排查需关联 ID/时间/位置和归档证据，而非只看最终 topic。正常验证应检查：未提交业务无事实、已提交必发意图仍有恢复责任、重复投递无重复本地效果、关键顺序缺口可发现和补齐、允许重放范围内能定位责任。性能测试另外测主库写入/查询 p95、WAL、复制、锁、清理、消费者能力；本章没有生产 benchmark。

## 8. 隔离可运行实验：原子回滚、租约与重复、Inbox、版本逆序

下面 Python 标准库 SQLite 脚本实际于 2026-12-30 在 Python 3.12.16 / SQLite 3.55.0 执行。仅在内存创建数据，用确定时序模拟崩溃、broker append/ACK 丢失和租约重领；P/I/D 分别表示 PENDING/IN_FLIGHT/PUBLISHED。不是 PostgreSQL SKIP LOCKED 并行锁实验，也不是实际 Kafka、CDC、网络或 failover 集成实验。实验 request_key 只检验同键重复，未模拟请求摘要冲突处理；gap set 只是状态机演示，生产暂存必须持久化。读者可以直接运行 python3 复制下段：

~~~python
import sqlite3

# :memory: fixture; process crashes and broker ACK loss are simulated
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (id TEXT PRIMARY KEY, req TEXT UNIQUE);
CREATE TABLE outbox (id TEXT PRIMARY KEY, status TEXT,
                     owner TEXT, lease INTEGER);
CREATE TABLE inbox (scope TEXT, id TEXT, PRIMARY KEY(scope,id));
CREATE TABLE effects (counter INTEGER);
INSERT INTO effects VALUES (0);
""")
broker = []
def create(order, key, event):
    with db:
        inserted = db.execute(
            "INSERT INTO orders VALUES (?,?) ON CONFLICT(req) DO NOTHING",
            (order, key)).rowcount
        if inserted:
            db.execute("INSERT INTO outbox VALUES (?,'P',NULL,NULL)",
                       (event,))
    return inserted

assert create("O7","K7","E7") == 1
assert create("other","K7","E7-new") == 0
try:
    create("O8","K8","E7")  # duplicate event causes rollback
    raise AssertionError("expected constraint failure")
except sqlite3.IntegrityError:
    pass
assert db.execute("SELECT id FROM orders").fetchall() == [("O7",)]
assert db.execute("SELECT id FROM outbox").fetchall() == [("E7",)]
print("atomic write + request retry: O7/E7 only")

def claim(owner, now):
    with db:
        return db.execute("""
          UPDATE outbox SET status='I',owner=?,lease=?
          WHERE id='E7' AND (status='P' OR (status='I' AND lease<=?))
        """, (owner, now+30, now)).rowcount

def mark(owner):
    with db:
        return db.execute("""
          UPDATE outbox SET status='D',owner=NULL,lease=NULL
          WHERE id='E7' AND status='I' AND owner=?
        """, (owner,)).rowcount

assert claim("A",1) == 1
broker.append("E7")  # broker accepted; ACK lost, A abandoned
assert claim("B",30) == 0
assert claim("B",32) == 1
broker.append("E7")
assert mark("A") == 0
assert mark("B") == 1
assert broker == ["E7","E7"]
print("lease expiry: two deliveries, stale mark=0, new mark=1")

def consume(event, crash=False):
    with db:
        n = db.execute("""
            INSERT INTO inbox VALUES ('inventory',?)
            ON CONFLICT DO NOTHING
        """, (event,)).rowcount
        if n:
            db.execute("UPDATE effects SET counter=counter+1")
            if crash:
                raise RuntimeError("before commit")
    return n

try:
    consume(broker[0], crash=True)
except RuntimeError:
    pass
assert db.execute("SELECT counter FROM effects").fetchone()[0] == 0
assert db.execute("SELECT count(*) FROM inbox").fetchone()[0] == 0
assert [consume(e) for e in broker] == [1,0]
assert db.execute("SELECT counter FROM effects").fetchone()[0] == 1
print("inbox + effects: rollback=0, after two deliveries=1")

version, gap, history = 0, set(), []
for incoming in [2,1,2]:
    if incoming > version:
        gap.add(incoming)
    while version+1 in gap:
        version += 1
        gap.remove(version)
        history.append(version)
assert history == [1,2] and not gap
print("version 2,1,2 -> applied 1,2 once")

# Negative control: incorrect mark-before-send, then crash
assert create("O9","K9","E9") == 1
with db:
    db.execute("UPDATE outbox SET status='D' WHERE id='E9'")
# no broker.append("E9")
assert "E9" not in broker
assert db.execute("SELECT id FROM outbox WHERE status='P'").fetchall() == []
print("negative control: E9 falsely marked done and never delivered")
~~~

实际输出（所有 assert 通过）：

~~~text
atomic write + request retry: O7/E7 only
lease expiry: two deliveries, stale mark=0, new mark=1
inbox + effects: rollback=0, after two deliveries=1
version 2,1,2 -> applied 1,2 once
negative control: E9 falsely marked done and never delivered
~~~

改变实验：把 mark 的 owner=? 条件删掉，A 接到迟来的 ACK 时可能将 B 的认领提前标记完成（即使 B 尚未确定提交），因此 stale mark=0 的断言失效。将 Inbox 预先独立提交再模拟效果失败，重试会被 Inbox 拦住，效果仍为 0。真实 PostgreSQL/Kafka/Debezium 配置和 SQL 为静态核查、官方版本核验与时序推演；本环境没有 PostgreSQL/Kafka/容器服务，未实际执行真实锁、复制槽、broker 或故障切换。部署前应以两个 PG 连接验证认领互斥、暂停 A 后重取和条件更新；用测试 broker 故障注入/断 ACK、Connect 重启与快照、日志保留边界、隔离修复和切换验证端到端结果。

## 9. 面试练习（非公司官方题）及连续追问

### 9.1 API 201 能否声明库存已预留？

**答：**不能。201 的本章契约是 O7 和 E7 同事务持久化；发布器、Kafka、库存消费者仍有独立状态。若库存是业务确认前置，返回受理状态，等库存结果推进 Saga 状态，或不同的强事务方案；不能把 Outbox 当跨服务事务。
**追问：**DB 提交后服务进程马上退出，为什么仍能发布？E7 是持久记录，不是被进程持有的回调。**再问：**客户端没收到响应如何重试？按同一 tenant+K7 唯一键核对内容并返回 O7；不能生成新请求键，否则可能产生第二个合法订单。

### 9.2 给出 E7 lease A 至 31s，B 在 32s 接管，A 34s 再 ACK；执行结果？

**答：**A/B 都可能向 Broker 发送。A 的 DB 更新带 owner_token=A，B 接管已改为 B，A 影响 0 行。B 收到 ACK 后可 mark，消费者 E7 去重；这不是全链路 exactly-once。
**追问：**若加 lease_until>now() 能防重复吗？只能拒绝旧/过期 DB 更新，无法撤销早已发出的网络请求；成功但过期会促成重投。**再问：**SKIP LOCKED 能保证顺序吗？不能，它会跳过忙行，B 后认领的记录可能先到达；依据业务版本实现所需顺序。

### 9.3 复制因子=3、ISR=1、min.insync.replicas=2、acks=all，发布者应该做什么？

**答：**不能把本次 send 当持久成功，应处理写失败/超时未知，保持 E7 ID，退避/reclaim。min.insync.replicas 在 acks=all 下要求足够 ISR；改 acks=1 增大单 leader 确认后丢失窗口。
**追问：**enable.idempotence=true 是否能去掉 Inbox？不能，它处理 Kafka producer 协议重试，不负责新 producer 的重发或外部 DB 效果。**再问：**Kafka transaction 呢？范围在 Kafka 协调资源，PostgreSQL 订单或库存事务不能因配置它就自动加入。

### 9.4 CDC 源位置已达到 0/100，库存为什么还没有结果？

**答：**观察/确认 WAL 位置、持久 Connect offset、Kafka topic/offset、consumer group offset、Inbox/业务结果是不同阶段。需要按 E7 查消息、分组 lag、消费失败、业务提交；不能以 pg_replication_slots 位差小为完成证据。
**追问：**停机，max_slot_wal_keep_size 截断历史怎么继续？若所需 WAL 不在，不能无损直接续读；保存可用证据、判断旧表记录/归档能否补齐，采用一致快照+增量并对账。**再问：**新主库怎么处理？检查 standby 数据及同步 failover slot、offset 和 WAL 可恢复性，而不是建新槽从当前位置开始。

### 9.5 同 key 记录 v2 在 offset50，v1 在51，如何避免错误状态？

**答：**Kafka 顺序以日志到达为准。若每步效果必须执行，v2 持久暂存，安全转移责任后继续读 v1，应用 v1 后按连续版本应用 v2；重复用 Inbox/已应用版本处理。若直接拒绝 v2 并永远停 50，v1 永远读不到，若无条件覆盖状态则最终倒退。对只关心最新快照型 projection，可用更大版本覆盖，但不能跳过业务增量。
**追问：**自增 ID、created_at 可替代业务 version 吗？不能，分配时间/事务起始时间≠提交时间，多发布器又会重排。**再问：**如果 v2 毒记录？隔离并保留原证据，暂停对应聚合或维护明确缺口，其他聚合继续，修复后按版本恢复。

### 9.6 轮询、CDC、Event Sourcing 选什么？

**答：**有简单低频发布、无日志平台时先验证有界轮询；高持续吞吐且有可靠日志平台时验证 CDC，特别核算 WAL 和故障恢复。二者都是传输 Outbox，短期传输表不是永久领域历史；只有业务状态由完整事件历史权威重建时才是事件溯源。
**追问：**记录 8 天前创建能否直接删除？不能；看 PUBLISHED/确认水位、未发隔离记录、重放/审计窗口，且 CDC 清理动作不应被解释为业务取消。**再问：**只存 ID/URL 再读当前订单？适用于明确的当前状态通知或有版本约束的资源引用；v1 事实不能从 v3 当前状态伪造，明确对象生命周期与权限。

## 10. 扫雷自测（答案与理由）

1. **业务和 Outbox 各用一个数据库连接但相同线程，能证明原子吗？**不能。事务上下文而非线程决定提交边界；第二连接独立提交可能留下半份数据。
2. **HTTP 响应丢失，换 event_id 重试能保证不重复订单吗？**不能。event_id 唯一约束只能识别同一逻辑事件的重复，业务需 tenant+request_key 唯一和请求内容校验。
3. **事务 T1 分配 ID10，T2 分配 ID11；T2 先提交，轮询会违反数据库规则先读 11 吗？**不会违反。只有提交可见，序列分配≠事务提交；全局 ID 并不保证领域顺序。
4. **A 成功发 E7 但未 mark，B 认领后再发送 E7 是错误吗？**不一定，至少一次的正常恢复窗口；业务重复由 stable event_id 和 Inbox 吸收。
5. **只使用队列 ACK，不需要 Inbox？**错误。ACK 是 Broker 接受，不是消费者事务提交；ACK/offset 丢失或重平衡仍会导致重复。
6. **消费者先 commit offset=43，再处理 42，故障如何？**可能从 43 恢复、永久跳过 42 的效果。应在本地效果事务提交/持久责任转移之后推进连续前缀。
7. **复制因子 3、ISR 只剩 leader、acks=all/minISR=2 可以标记已发吗？**不能，以该配置无法得到所要求的成功确认；需要保留责任重试。
8. **CDC 初次扫描表后才读当前最新 LSN，为何可能丢 E2？**E2 在扫描一致视图之外、但已位于开始读取点之前。需一致快照与日志衔接。
9. **confirmed_flush_lsn 很新是否意味着 restart_lsn 也同位置、库存已完成？**否。restart_lsn 可能因解码需要保留更早 WAL，二者均不是消费者业务结果。
10. **8 天前分区有 E8 QUARANTINED，7 天保留可 drop 吗？**不能仅依据日期。需证明未发/修复责任已可靠转移、归档或完成。
11. **200/s、2 KB、1h 是多少？2h 故障恢复能力500/s多久排空？**十进制 1.44 GB/小时；2h 产生 144 万条，净速率300/s，理想80分钟，实际需测。
12. **删除字段后为什么重放旧 schema 可能失败？**解析代码、SMT 与消费者对字段含义/格式假设不同。维护旧消息可解析策略并测新旧组合；不能将历史 payload 随意改写。
13. **外部支付成功、本地事务失败，Inbox 是否能自动撤销扣款？**不能。外部操作不在本地事务；固定支付业务幂等键、查询状态、对账补偿。
14. **主库异步切换后旧 E7 存 Kafka 而 O7 不在新主库，重新快照能消除库存孤立事实吗？**不能。快照只读当前状态，已经执行的下游效果需依据业务权威恢复点对账/补偿。

## 11. 速记

- 原子边界：业务数据 + durable outbox，同事务；提交后网络传输仍独立。
- 业务 request_key ≠ event_id ≠ attempt token ≠ LSN ≠ Kafka offset。
- 轮询：短事务认领 → 可靠 ACK → token 条件 mark；先 mark 后 send 是漏发反例。
- CDC：WAL/slot/publication → consistent snapshot + stream → durable offset；槽滞后有主库空间代价，故障切换要有同步槽及恢复证据。
- 同键 Kafka 日志顺序 ≠ 业务版本顺序 ≠ 并行执行完成顺序；按版本、持久缺口与隔离恢复。
- 可靠发布允许重复但不允许无责任丢失；Inbox 与效果同事务，外部副作用另做幂等。
- 清理看确认、重放窗口与归档，不靠日期或读取 LSN；容量看净排空速率，SLO 分开计量。

一手来源按各机制段落列出，2026-12-30 核验；主要实现版本 PostgreSQL 18、Kafka 4.1、Debezium 3.4。全部业务场景及吞吐数字为教学假设；除第 8 节隔离实验外，其余 SQL、部署配置、负载与真实故障场景未运行，不构成生产性能或可用性保证。
