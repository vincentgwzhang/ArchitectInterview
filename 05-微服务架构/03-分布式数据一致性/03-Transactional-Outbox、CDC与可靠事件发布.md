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

API 的 201 仅承诺 O7 被持久受理以及发布责任落盘，不承诺库存已经预留。若业务要求在库存确认后才能接受订单，应定义 PENDING 等状态并使用后续业务协调（见同目录 Saga 章节），而不是让 Outbox 假装跨服务 ACID。若动作都在同一个数据库，本地事务通常足够；若通知确实允许丢失，可明确用 best effort（尽力而为）。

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

示例 topic orders，复制因子 3（L 为 leader，F1/F2 为 follower），min.insync.replicas=2，客户端 acks=all、enable.idempotence=true。ISR（In-Sync Replicas）是当前同步副本集合，并不是所有配置副本的固定列表。acks=all 要求全部当前 ISR 确认；ISR 数量小于 min.insync.replicas 时写入不能获得该成功保证。

- ISR={L,F1,F2}：这条记录复制至当前 ISR 后确认，A 才允许更新 PUBLISHED。异步 send 返回 Future 不是 ACK；客户端仅接受进缓冲区也不是发送成功。需等待成功 callback 或 Future.get，并处理异常、超时未知结果。
- ISR={L,F1}：F2 落后，仍满足 2；若只剩 L（不满足门槛），请求失败或超时，A 进入重试/租约恢复；不能为了清空积压改 PUBLISHED。
- 改 acks=1：leader 本地日志接收后即可响应，随后 leader 故障且其未复制记录被新 leader 遗失时可能丢失；不应把它和上述持久接受条件混为一谈。
- 改 acks=0：不等待服务器确认，更不适合这里的可靠发布语义。

Kafka 幂等 producer 使用 producer ID、epoch、分区序列号识别协议重试；Kafka 4.1 配置要求 acks=all、retries>0、max.in.flight.requests.per.connection<=5（且不与幂等设置冲突），但应用重新调用 send 或新 producer 生命周期中的同一业务事件不自动由 event_id 去重。Kafka transactions 可为 Kafka 内 consume-transform-produce 提供协调的记录和 offsets 提交语义（消费者选择 read_committed），不自动让 PostgreSQL 事务或外部支付加入该事务。详见仓库 Kafka 与消费者专题。

官方版本依据：[PostgreSQL 18 SELECT（锁与 SKIP LOCKED）](https://www.postgresql.org/docs/18/sql-select.html)、[Kafka 4.1 Producer Configs](https://kafka.apache.org/41/configuration/producer-configs/)、[Kafka 4.1 Broker Configs](https://kafka.apache.org/41/configuration/broker-configs/)。等价业务模式参考 [AWS Transactional Outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)。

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
-- 在业务事务中写订单 O7 与下面事件。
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

<!-- WIP: 以下原文尾部尚待复审 -->
## 9. Cleanup、Partition 与恢复窗口

轮询模式常按确认发布状态和保留窗口清理，必须确保没有尚未完成的发送责任。PUBLISHED 的具体定义应是已满足 Broker 持久接受条件，而不是进入本地发送队列。后续消费者仍可能失败，因此 Broker 保留与业务对账不能因为 Outbox 清理而取消。

CDC 模式未必存在逐行 published_at，清理可能依据已确认的连接器水位与安全窗口。水位必须代表目标路径的可靠交付边界，不能只看“数据库日志已被读出”。重置连接器后是否需要旧行重新快照，也影响可清理范围。

按时间分区便于整分区归档或删除，但一个旧分区可能仍含未发送毒记录。删除前检查未完成责任、连接器进度、恢复和审计需求；不能因为超过 7 天就机械删除所有事件。留存全部历史也有数据库膨胀、索引和备份成本，应明确可靠归档与期限。

有些 CDC 连接器会捕获 Outbox 的更新、删除或快照记录，路由器需配置只将适当记录当业务事件，避免清理 DELETE 被消费者误解为“订单被取消”。本文不指定某产品默认处理，部署时必须验证其实际转换行为。

## 10. 容量、SLO 与故障切换

虚构估算：业务每秒写入 200 个事件，平均 Payload 2 KB，一小时原始正文约 1.44 GB，按十进制计算。还没计行头、索引、WAL、复制与备份。Broker 故障数小时会把发送积压留在数据库或日志保留里，因此要为故障而非只为正常吞吐规划容量。

旧未发布年龄（Oldest Unpublished Age）比单纯数量更能暴露单条卡住。还需监控待发数量、发布错误率、重试、最老认领年龄、连接器 Lag、日志保留量、毒记录和清理失败。年龄定义要固定起点，created_at 可能早于提交且依数据库时间语义，需说明指标测量范围。

受理成功 SLO 与发布完成 SLO 分开。若 API 持续成功而事件延迟已违反库存业务目标，应限流、降低承诺或进入明确恢复，不能用“最终会发”无限接受。Broker 恢复后限速追赶，避免发送与消费者同时打满下游。

主库故障切换、备份恢复和连接器迁移需要演练共同恢复点。数据库恢复到较早位置而 Broker 已有后续事件，可能形成下游孤立事实；连接器位置来自另一时间点，也可能跳过或重发。制定恢复顺序、事件 ID 与权威业务对账，不能只验证数据库能启动。

## 11. 安全、演进与替代方案

发布器和 CDC 账号仅授予所需表、日志及 Topic 权限，日志访问可能暴露大量数据，不能因为“只是复制”就赋予任意权限。Payload、错误日志与隔离记录按敏感等级保护，身份凭证不作为长期事件字段保存。

Schema 演进需同时考虑业务写入、Outbox 表、连接器转换与消费者。新增数据库列不应自动改变公共事件；改变已有字段单位即使编码兼容也会破坏语义。先测试旧记录与新代码、新记录与旧消费者，再灰度发布和验证回滚路径。

轮询适合规模可控、追求简单且能接受额外查询的团队；CDC 适合已有可靠变更平台、需要更连续传输或减少轮询的环境。CDC 运维、日志保留和权限成本可能超过小业务节省的查询成本，不应只按“先进”选型。2PC 等强协调方案仅在参与资源和业务条件支持时评估；直接尽力发送则只适合明确允许丢失的通知。

Outbox 也不是事件溯源（Event Sourcing）的自动实现。事件溯源以事件为权威状态来源，需要完整事件生命周期、重建与版本策略；Outbox 可以是短期传输责任表，清理后仍以业务数据库为权威。混淆二者会让团队错误删除唯一历史证据。

## 12. 故障验证与排障

至少验证本地提交前后崩溃、Broker 接受后断确认、标记前崩溃、重复认领、租约过期旧线程继续、并发事务反序提交、连接器重启与快照、日志缺口、毒记录、清理竞争及主库切换。每个测试断言业务事实对应持久事件责任和可解释下游结果。

排障先按业务请求键查订单，再查 Outbox 行或 CDC 位置、发布确认与 Broker 记录，最后查消费者去重和结果。找不到消息可能是未提交、未发、路由到其他 Topic、已过保留期或消费者已确认删除，不能直接归因“Kafka 丢消息”。

验证关键不变量：未提交业务不得发布事实，已提交的必发事实不得无责任消失，重复不能多产生效果，允许重放范围内证据可恢复。压测还需看主库延迟、锁、连接、日志和清理成本，而不是只报每秒发出多少条。

## 13. 面试完整回答与追问

### 13.1 Outbox 为什么能解决双写问题？

回答：“业务变化与事件意图在同一本地事务提交，所以不会出现业务已提交却没有任何待发责任的窗口。后台通过轮询或 CDC 传输，发送失败可恢复。它不把 Broker 加入数据库原子提交，发送成功但进度未保存仍会重复，因此消费者要幂等。”

追问：直接在事务提交后发消息够吗？不够，提交后回调执行前进程可能退出；持久 Outbox 把责任从内存变为可恢复数据。

### 13.2 轮询与 CDC 怎么选？

回答：“轮询简单可控、方便限速，但增加查询更新和延迟；CDC 读提交日志，适合连续变化传输，却需要日志位置、快照、权限和故障切换治理。二者都可以发布业务写入的稳定 Outbox 事件，按真实规模、目标时延和团队运维能力选择。”

追问：CDC 是否天然只发一次？不能假定，崩溃恢复、快照和位置重置可能重发，具体强保证也有实现与配置边界。

### 13.3 自增 ID 能否保证事件顺序？

回答：“不能单独保证，它的分配顺序不一定等于事务提交和网络到达顺序，多发布器与重试还会重排。需要同一聚合的权威版本、受控发布调度和消费者条件处理，避免为所有实体强加全局序。”

追问：同 Kafka Key 是否够？它不修复到达 Broker 前的版本颠倒，也不约束消费者并行完成顺序。

### 13.4 Outbox 如何清理才安全？

回答：“先明确可靠发布确认与恢复水位。轮询按已确认状态和窗口清理，CDC 按可靠交付进度及重建需要制定策略。旧分区含未发记录不能直接删除，还要匹配 Broker 保留、备份、审计和对账。清理本身不能产生错误公共事件。”

追问：连接器停机很久会怎样？积压可能保留日志并增加存储压力，达到保留边界后还可能需要重建，应监控年龄、日志空间和恢复责任。

### 13.5 Outbox 是否等于事件溯源？

回答：“不等于。Outbox 通常保存发送责任，权威状态仍在业务表，可以按规则清理；事件溯源把事件作为权威历史，需要完整重建和版本治理。若把短期 Outbox 当唯一事件库却照常清理，会丢失恢复依据。”

追问：Payload 只存 ID 可以吗？可以设计引用式通知，但必须承认读取的是当前或有版本约束的资源；不能动态查当前状态后伪造不可变历史事实。

## 14. 扫雷自测与完整答案

1. **先发消息后写库是否消除双写？** 没有，只把遗漏事件风险换成幽灵事实风险，需要原子持久意图。
2. **Outbox 写失败但订单成功能继续提交吗？** 对必须发布的变化不能，二者应同事务回滚，否则责任空隙仍在。
3. **Broker 确认丢失后该换新事件 ID 吗？** 不应，未知结果可能实际已接受，保留逻辑 ID 才有利去重。
4. **租约过期是否停止旧发布器？** 不会强制停止旧线程，需要认领令牌防旧标记、消费者幂等吸收重复。
5. **进入生产者内存缓冲就能标已发布吗？** 不能，它不等于 Broker 满足持久确认，进程崩溃仍可能丢失。
6. **Outbox+CDC 是否矛盾？** 不矛盾，Outbox 表达业务事实并原子保存，CDC 负责传输已提交变化。
7. **先拿自增 ID 的事务一定先发布吗？** 不一定，它可能后提交，多工作者网络完成也可反序。
8. **CDC 初始扫表后从当前日志末尾开始安全吗？** 不能这样假定，期间变化可能遗漏，需要受支持的一致快照与增量衔接。
9. **按日期删除旧分区是否总安全？** 不安全，仍可能有未发事件或重建所需数据，要检查进度与保留责任。
10. **200/s、2KB、1小时正文多少？** 十进制约1.44GB，即200×2,000×3,600字节；实际还需索引日志复制空间。
11. **CDC 读出日志是否证明下游业务完成？** 不是，读取、Broker接受和消费业务提交是不同阶段，需分别确认。
12. **删除字段后重放旧事件为何可能失败？** 新代码、Schema或转换配置可能不再理解旧数据，应在允许重放范围内保留解析能力和证据。

## 15. 速记、一手来源与验证边界

- 双写顺序无法消除窗口；本地事务同时保存业务与事件意图。
- 轮询是可恢复认领队列，CDC 是日志传输；Outbox 可以同时配合二者。
- 发送确认后进度丢失会重复，消费者幂等不可省。
- 自增 ID 不等于提交序，同键日志也不等于业务执行序。
- 清理看可靠确认、水位和恢复窗口，旧日期不是删除证明。
- 监控最老未发年龄、数量、错误、连接器Lag、毒记录、日志和Cleanup。
- Outbox 不自动提供跨系统恰好一次，也不自动成为事件溯源库。

一手资料于 2026-12-09 核验：[AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)、[PostgreSQL 18 Logical Decoding Concepts](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html)。PostgreSQL 的日志、复制槽与恢复说明限定18文档语境；其他数据库与连接器的快照、offset、故障切换及转换语义需按部署版本核验。AWS 模式说明不应扩大为“所有队列永不丢”或“只靠时间戳就自动全局有序”。

所有业务与容量参数均为虚构教学假设。已静态核对原知识点全部覆盖、所有正文自足性、1.44GB算术、SQL逻辑与发布恢复窗口、Markdown围栏标题表格链接；未运行SQL、发布器、CDC、Broker、压测或故障实验，不将示例视为生产验证。
