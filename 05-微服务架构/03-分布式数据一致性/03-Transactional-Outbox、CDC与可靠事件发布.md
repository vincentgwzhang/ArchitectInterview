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

<!-- WIP: 以下为尚待复审的原文，不作为完成稿发布 -->
## 5. CDC：从提交日志到事件传输

变更数据捕获（Change Data Capture，CDC）读取数据库变化。日志型 CDC 利用 WAL（Write-Ahead Log，预写日志）或 Binlog（数据库二进制变更日志等实现），避免持续轮询业务表。连接器（Connector）解析变化、按配置转换并发布，同时保存读取位置与传输进度。

Outbox 与 CDC 不是互斥方案：业务仍同事务写 Outbox，CDC 只捕获该表的已提交事件插入并转换为稳定公共消息。直接把业务表行变化公开则是另一种数据复制契约，适合受治理的数据管道，但通常暴露内部 Schema，缺少“为何变化”的领域含义。

CDC 的“侵入低”通常指减少应用发送代码或查询负载，不表示无运维成本。需要数据库日志配置、权限、复制位置、连接器状态、Schema 变更、快照和故障切换。高吞吐潜力也不等于必然比所有轮询方案快，应在等价持久语义和真实数据下测量。

初始化快照（Snapshot）与增量日志必须衔接。已有 Outbox 行可能被快照再次发布，快照期间的新提交也要通过一致边界接上，不能简单“先扫表再从当前日志末尾开始”而漏掉中间变化。重建连接器、重置 offset 和切换快照模式可能触发重复，消费者不能假定历史只到达一次。

PostgreSQL 18 的逻辑解码通过 WAL 提取变化，复制槽（Replication Slot）维护相关日志保留与读取责任；崩溃恢复可能重发近期变化。复制槽在连接断开后仍可能保留资源，若消费者停止而长期不推进，会带来存储压力。具体故障切换槽同步、日志保留限制与连接器行为必须按部署版本配置和演练，不可假定主库切换后自动无损续接。

## 6. 进度与确认：通常是 At-least-once

至少一次（At-least-once）意味着在声明的故障与保留范围内可恢复投递，但可能重复。不是“任何灾难永不丢”：误删除、日志缺口、错误路由、无持久确认和保留期不足都可能超出保证。Outbox 消费端必须幂等，不能依赖发布进程从不崩溃。

| 故障窗口 | 恢复结果 | 关键要求 |
| --- | --- | --- |
| 本地事务未提交就崩溃 | 业务与事件都不应对外成立 | 只发布已提交变化 |
| 提交成功，发布器尚未读取 | 稍后继续发送 | 行或日志与进度仍可恢复 |
| Broker 已接受，确认丢失 | 发布者未知，可能重试 | 原 event_id 保持稳定 |
| 发送成功，标记/offset 未推进 | 再次发布 | 消费幂等吸收重复 |
| 先推进进度，发送尚未可靠完成 | 可能永久遗漏 | 不把“已交给客户端缓冲”当可靠接受 |
| CDC 所需日志已不可恢复 | 不能直接正常续读 | 从可靠快照/归档重建并对账 |

Kafka 生产事务或连接器宣称的恰好一次能力需要核对具体范围、配置与版本，不能直接扩展到“订单数据库、Broker、所有消费者与外部付款只发生一次”。即便日志传输没有重复，应用可能创建两份等价业务事件，消费者也可能重复执行外部动作。

消费者可在本地事务中利用“消费者范围+事件 ID”唯一约束协调处理记录与业务更新。提交后再确认消息，重复时返回已知结果。外部付款、邮件等不在该事务内，需要对应业务幂等键、查询和对账。Outbox 解决发送责任，不消除下游全部分布式事务问题。

## 7. 顺序：自增 ID、提交序与消费完成序不同

Outbox 表有自增 ID 并不保证 ID 顺序就是事务提交顺序。事务 A 先拿到 ID 后变慢，事务 B 后拿到 ID 却先提交；发布器只看已提交行可能先发 B。按 created_at 排序也可能遇到并发与时钟、事务时间语义差异，不能凭一个时间戳证明全局有序。

多发布器通过 SKIP LOCKED 取不同记录后并发发送，后取的可能先到 Broker。重试也可能把较早事件延后。若每个订单需顺序，可以在业务权威生成聚合版本，并按聚合分片串行发布或采用满足顺序约束的 CDC 路径；消费者仍需识别重复、旧版本和缺口。

同一 Key 进入同一 Kafka 分区只提供特定日志顺序，不修复发布之前已经颠倒的领域版本。不同数据库的 CDC 流也没有天然全局顺序。Consumer 并行完成还可能再次打乱效果，应按键执行、条件版本更新或有界重排。

严格排序会牺牲吞吐与故障隔离。可以仅阻塞失败聚合而让其他键继续；不能把一个毒事件阻塞全系统当无代价正确性。顺序要求必须来自业务，分析计数与订单状态转换可能需要不同策略。

## 8. Poison Record：隔离之前先明确责任转移

毒记录（Poison Record）指序列化、Schema、不合法数据或实现缺陷导致反复无法发布的记录。临时 Broker 故障可以退避重试，永久结构错误应告警并隔离，避免高速重试消耗全部能力。隔离不代表业务事件已成功发布。

若把记录转入修复队列后继续发布后续版本，需要说明顺序如何恢复。关键事件可暂停对应聚合或分片；允许跳过的展示流也应记录缺口。原事件证据和业务关联必须可追溯，不能直接 DELETE 一行让未发数量下降。

修复可能是部署兼容序列化器、补齐登记的 Schema，或发布带明确关系的更正事件。不能在没有审计的情况下把历史 Payload 改成当前业务状态，然后当作原事件重发。正常重试保留逻辑 ID，修复批次 ID 另存，并按业务有效性决定是否允许重放。

CDC 路径发生错误时，“跳过 offset”可能跳过同一批内其他有效变化，风险与配置相关。操作前需要圈定日志位置和记录范围、备份证据并验证恢复结果；不能靠盲目重置连接器从最新位置开始掩盖问题。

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
