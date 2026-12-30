# 04. CQRS、Event Sourcing 与读写模型分离

学习本章后，应能从同库读写模型出发，设计权威事件流、原子追加和投影，并推演冲突、重复、乱序、读延迟、重建、版本演进和灾难恢复。下文账户、订单、ID、时间、容量均为虚构教学数据；账户只表示简化的单币种聚合，不是完整资金账本（真实资金业务还需复式记账、结算、对账和合规设计）。

## 1. 三个独立决策：写入行为、查询形状、权威事实

### 1.1 命令、事件、查询分别承诺什么？

- Command（命令）：请求改变领域状态，例如 WithdrawMoney(A7, 8000, CNY)，可能因权限、余额、状态或并发冲突被拒绝。
- Domain Event（领域事件）：某次业务行为已经成立的事实，例如 MoneyWithdrawn(A7, 8000, CNY)；只有被权威存储成功提交后才成为持久事实。命令处理器暂时构造的候选事件不算已成立。
- Query（查询）：请求信息，例如 GetAccountSummary(A7)，返回查询 DTO（Data Transfer Object，即为调用接口设计的数据形状），不改变领域业务状态。访问日志、指标等技术副作用不等于业务变更；不能 GET 余额时顺便扣钱。

CQRS（Command Query Responsibility Segregation）把写侧行为模型与读侧查询模型分开；Event Sourcing（ES，事件溯源）决定权威状态的存储方式：有序领域事实是权威，当前状态由事实计算得出。Projection（投影）是将权威事实转换成可查询结构（如账户余额、客户月度收支）；可同步维护、异步增量维护或按需计算。

| 设计 | 权威事实 | 命令怎样校验 | 怎么读 | 是否要求消息 |
| --- | --- | --- | --- | --- |
| CRUD 共用实体 | 当前业务行 | 业务规则+数据库约束 | 同行或关联查询 | 否 |
| 逻辑 CQRS、同库 | 当前业务行 | 独立领域行为模型 | 专用 SQL/DTO、索引 | 否 |
| 物理 CQRS、异库 | 当前业务行或事件流 | 仅在权威写侧校验 | 专用读库存储投影 | 通常需可靠变更传播，不限定 Broker |
| ES，无独立读库 | 持久事件流 | 恢复聚合、原子追加 | 从流/快照恢复单对象 | 否 |
| ES + 异步 CQRS | 持久事件流 | 同上 | 异步投影及搜索/报表库 | 需可靠订阅/传播 |

两个数据库若只是主从复制同一 schema、同一应用 CRUD 模型，不必然是 CQRS；CDC/Kafka/审计表有事件不代表事件是权威；ES 也可直接恢复对象读取，但大规模检索逐流重放通常成本过高。ES 不是简单把 SQL UPDATE 改为 INSERT，还要能恢复全部业务状态和守住并发不变量。

### 1.2 从同库读写模型演进：场景 A（不是测量结果）

假设客服查询订单列表，每次按 customer_id、状态、最近更新时间检索；命令包含下单、确认、取消各自不同规则。初始表 orders(T1, O7, C1, ACCEPTED, total=12000, version=3)，库存状态在库存服务。写模型定义 CancelOrder(orderId, expectedVersion)，而非任意 SetStatus；例如已发货不能走普通取消。查询用专用 DTO，不必加载订单领域对象以及全部子对象。

~~~sql
-- PostgreSQL 18，同库逻辑 CQRS 示例：写入和查询独立代码路径
CREATE TABLE orders (
 tenant_id text NOT NULL, order_id text NOT NULL,
 customer_id text NOT NULL, status text NOT NULL,
 total_minor bigint NOT NULL, version bigint NOT NULL,
 updated_at timestamptz NOT NULL,
 PRIMARY KEY (tenant_id,order_id)
);
CREATE INDEX order_service_search
 ON orders (tenant_id,customer_id,status,updated_at DESC,order_id);

-- 领域规则允许时，用条件写作为最终并发防线
UPDATE orders SET status='CANCELLED',version=version+1,updated_at=now()
WHERE tenant_id='T1' AND order_id='O7'
  AND version=3 AND status='ACCEPTED'
RETURNING version;
-- 1 行、version=4；并发先发货使条件不成立时 0 行，不能宣称取消成功

-- 查询仅按业务授权的租户及客户读取 DTO，不返回整个 ORM graph
SELECT order_id,status,total_minor,updated_at
FROM orders
WHERE tenant_id='T1' AND customer_id='C1' AND status='CANCELLED'
ORDER BY updated_at DESC,order_id
LIMIT 20;
~~~

该 SQL 假设取消不涉及另一个聚合事务（实际库存释放可走已介绍的 [Saga](02-Saga编排、事件协同与补偿事务.md)）。若直接在权威库以新的 READ COMMITTED 语句查询，且取消事务已提交，该客户的 O7 可出现在查询结果（没有其他变动且排序页包含它）；若在旧 REPEATABLE READ 事务快照或异步副本读取，则可能仍看到旧值。逻辑 CQRS 没有自动升级隔离级别，也没隔离数据库 IOPS 和连接池。

改变需求：客服要按商品名、手机号、物流状态模糊查询，读峰值假设 3000 QPS、写 100 QPS，且分析扫描造成写查询超出 50 ms 目标。先用真实 EXPLAIN (ANALYZE, BUFFERS)（测试环境避免执行带副作用写 SQL）检查索引/分页/谓词，尝试查询专用索引、同步物化结构、缓存或只读副本；若仍需要独立扩容或倒排索引，才设专用 read index。投影可在写/变更阶段预先组合必要字段，读时减少 join；每个更新可能复制至多个索引，写放大、存储和重建成本并未消失。

| 约束 | 优先方案与原因 | 何时不够 |
| --- | --- | --- |
| 简单表单，读写规则近似 | CRUD（最少模型和运维） | 领域行为多、列表不应加载整个聚合 |
| 同库、必须读刚提交权威状态 | 逻辑 CQRS：专用 SQL | 搜索能力/资源竞争无法通过同库优化解决 |
| 读取多但访问同一种实体结构 | 副本/缓存，规定滞后和失效 | 独立查询形状、聚合查询仍需大量计算 |
| 可容忍有界目标延迟，查询极不同 | 异步投影，可独立扩容/换引擎 | 不能提供无条件立即一致；重建/数据复制成本 |
| 要解释、重算过去业务状态 | 评估 ES | 仅需要普通审计历史，事务表+审计或时态数据已足够 |

Counterexample：搜索库中 O7 因延迟尚不存在，若 OrderService 用其结果决定允许创建/取消，可能重复下单或拒绝已经合法存在的 O7。业务判断必须使用权威写侧状态，查询库仅为查询。只读搜索凭据可以保护写资源不被直接修改，却不能防止用户读到其他租户手机号。每个数据副本仍需租户/资源级授权、最小字段、删除/备份治理；不能把读写物理隔离冒充安全边界。

来源：[Microsoft Azure Architecture Center — CQRS](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)（模式指南，不是事务规范）、[PostgreSQL 18 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)。本章 PostgreSQL SQL 仅作具体产品协议示例，未在真实 PG 实例运行；后文独立 SQLite 实验实际执行。

## 2. Event Store：从事件折叠到并发写入

### 2.1 事件流与聚合（Aggregate）

聚合是具有共同业务不变量的一次原子提交边界。这里单账户 A7 是聚合，stream_id=(T1,A7)；stream_version 是该流内连续顺序（本章自定义从 1 开始，空流版本 0；产品可能用从 0 开始的 revision）。不表示其他流版本或系统时钟。事件 ID 标识事实，命令 ID 标识原始意图，一个命令可产生多个事件。Snapshot 记录状态在精确版本的切点，非权威替代物。

~~~text
A7 (stream)                         derive
v1 AccountOpened(CNY)  ------+
v2 MoneyDeposited(10000)     +---- fold ---> {open:true, currency:CNY, balance:7000}
v3 MoneyWithdrawn(3000) -----+
~~~

Fold（折叠）从空状态按 v1→v3 应用：

| 输入 | 初始/前状态 | apply 的确定性状态变化 |
| --- | --- | --- |
| AccountOpened(CNY) | 未开户 | open=true, currency=CNY, balance=0 |
| MoneyDeposited(amountMinor=10000,currency=CNY) | 0分 | +10000 = 10000分 |
| MoneyWithdrawn(amountMinor=3000,currency=CNY) | 10000分 | -3000 = 7000分 |

使用最小货币单位整数和币种，拒绝负数/零金额、错误币种和越界输入（生产需明确数值范围与溢出检查）。回放必须能校验序号连续、已知类型和必要字段。一旦事件未知、缺失或同一版本出现另一事实，停止并隔离，不是悄悄跳过。

decide(state, command, currentPolicy) 校验现在的新意图，产生候选事实；apply(state, event) 只解释已提交历史事实。比如旧规则允许取款30元，v3 已记录3000分；今天最低额50元，恢复 v3 时仍扣3000分，不能执行今天规则拒绝旧合法事实。若费用由当天决定，事件记录实际费用/币种与费率版本（不是重放时再次访问汇率服务或读当前配置）。历史错误用新的 AdjustmentRecorded（含原事件引用、金额、原因、审批）纠正，过去已知结果仍可解释；投影算法错误则修读模型，不虚构领域事实。状态应用纯函数不执行支付、发送消息、调用时间/随机服务。不可变的工程语义是业务层不覆盖历史，非天然可信/防篡改，也不意味着可以无视隐私删除义务。

### 2.2 数据模型与原子追加（Atomic Append）

以下以 PostgreSQL 18 为一种实现契约；并不声称某个商用 Event Store 都具备这些约束。若同一命令需要两个事实（如 MoneyWithdrawn 与 FeeCharged），必须整批原子追加。简化 DDL：

~~~sql
CREATE TABLE stream_head (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 version bigint NOT NULL CHECK (version>=0),
 PRIMARY KEY(tenant_id,stream_id)
);
CREATE TABLE domain_event (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 seq bigint NOT NULL CHECK (seq>0),
 event_id uuid NOT NULL UNIQUE,
 event_type text NOT NULL, schema_version integer NOT NULL,
 payload jsonb NOT NULL,
 effective_at timestamptz NOT NULL,
 recorded_at timestamptz NOT NULL DEFAULT clock_timestamp(),
 PRIMARY KEY(tenant_id,stream_id,seq),
 FOREIGN KEY (tenant_id,stream_id)
   REFERENCES stream_head(tenant_id,stream_id)
);
CREATE TABLE command_result (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 command_id text NOT NULL, request_fingerprint text NOT NULL,
 response jsonb NOT NULL,
 PRIMARY KEY(tenant_id,stream_id,command_id),
 FOREIGN KEY (tenant_id,stream_id)
   REFERENCES stream_head(tenant_id,stream_id)
);
~~~

stream head 是并发协调与尾部索引，不是余额事实。写入口需鉴权，限制直接改事件表的权限；版本递增与事件完整性由事务协议负责，DDL 主键只能防重复序号，不能单独防缺口或证明领域合法。存储业务事件尽量 INSERT-only，若需要对外传播可靠意图，按本目录 [Outbox/CDC](03-Transactional-Outbox、CDC与可靠事件发布.md) 一并落盘或使用可靠事件订阅。recorded_at 为实际写入时间字段，不等同提交时间/commit order；effective_at 是业务生效时间，后文区分。

读取权威聚合：在 REPEATABLE READ 的只读事务中先查询 stream_head 得 version，再 SELECT ... WHERE seq<=version ORDER BY seq（若已有精确 snapshot，从其 version+1 开始），检查不缺号和最终版本，结束读事务。或者用同一个 SQL 快照返回 head 和事件；不能在 READ COMMITTED 先读事件、再读较新的 head，把旧余额和新版本配对。空流初始版本 0；开户提交时可 INSERT head ON CONFLICT DO NOTHING 并在同事务锁定，再写第一条，失败回滚空 head；事件与 head 从不分别提交。

### 2.3 具体并发时序与 SQL 事务

初始：A7 已有 v1..v7，折叠余额 10000分。T1 命令 K1 取 8000分、T2 命令 K2 也取 8000分，两者各自从同一个一致快照读取 v7，余额检查都通过。下表是 expected-version（预期版本）控制的实际操作顺序：

| 时刻 | T1 | T2 | committed head/余额 |
| --- | --- | --- | --- |
| 0 | 恢复 v7 | 恢复 v7 | 7 / 10000 |
| 1 | 得到行锁，核对 v7，形成 E8 | 等待同一行锁 | 7 / 10000 |
| 2 | 原子提交 E8、command_result K1、head=8 | 锁可获取 | 8 / 2000 |
| 3 | 返回成功 version=8 | 读到 8 != expected7，回滚并重新读取 | 8 / 2000 |
| 4 | -- | 重新判断 2000<8000，业务拒绝 | 8 / 2000 |

具体协议（参数由驱动绑定，不拼 SQL；以下是 SQL+应用分支，其中 $1 等对应各语句自身参数；假设该 head 已存在，初始流创建上节说明）：

~~~sql
BEGIN; -- READ COMMITTED
SELECT version FROM stream_head
 WHERE tenant_id=$1 AND stream_id=$2 FOR UPDATE;
-- 应用取得该行锁，下面查询命令结果，优先处理已经提交过的命令。
SELECT request_fingerprint,response FROM command_result
 WHERE tenant_id=$1 AND stream_id=$2 AND command_id=$3;
-- 存在：比较规范化请求摘要；一致则结束事务并返回保存结果，
-- 不一致拒绝。不存在：比较锁定的 version 与 expectedVersion；
-- 不相等则 ROLLBACK 返回版本冲突，绝不把旧候选事件直接改号重交。
-- 相等且候选事件通过业务校验时，执行整批 INSERT：
INSERT INTO domain_event
 (tenant_id,stream_id,seq,event_id,event_type,schema_version,payload,effective_at)
VALUES
 ($1,$2,$3,$4,$5,$6,$7,$8);
-- 若多条，连续 expected+1..expected+n，全部在同一事务插入。
UPDATE stream_head SET version=$3
 WHERE tenant_id=$1 AND stream_id=$2 AND version=$4;
-- $3=expected+n, $4=expected；必须影响 1 行
INSERT INTO command_result
 (tenant_id,stream_id,command_id,request_fingerprint,response)
VALUES ($1,$2,$3,$4,$5);
COMMIT;
~~~

应用伪代码体现带返回结果的契约：

~~~text
handle(actor, tenant, stream, commandId, intent):
    authorize(actor, tenant, stream, intent)      // 包括重试访问结果的权限
    fingerprint = canonicalHash(intent)           // 包含语义参数、币种、操作
    for attempt in 1..boundedRetry:
        state, v = consistentLoad(tenant, stream)
        # 旧命令若已经成功而现在余额不足，不能先依据余额否定重复请求。
        old = lookupCommandResult(tenant, stream, commandId)
        if old exists: return verifyFingerprintAndReturn(old)
        proposed = decide(state, intent)  // 返回候选事件或业务拒绝决定，不直接对外返回
        outcome = atomicCheckAndAppend(tenant, stream, v, commandId,
                    fingerprint, proposed)
        if outcome == CONFLICT: continue
        return outcome
    return retryableConflict
~~~

atomicCheckAndAppend 必须在锁内复查已有 command_result（即使本次 proposed 是业务拒绝），在缺失的情况下验证版本，再根据决定追加全部事件、结果或者在当前版本确定拒绝。此设计只持久化接受结果，拒绝不持久化；若 API 承诺同键永久返回拒绝，就要在锁内保存拒绝结果且不追加事件。避免无界冲突重试；外部副作用不得进入可重试 decide。若 T2 取 1000分而非8000，冲突后重读余额2000，重新决策为合法，再追加 v9，余额1000分；若直接在 T1 后将 T2 旧事件改 v9，无论取款8000还是交易费变化，都是跳过重新验证的不安全决策。无条件追加情形，旧两个候选都进流会得 -6000分。

### 2.4 响应超时、幂等与跨流边界

K1=取8000，提交 E8 但响应断开；客户端以相同 tenant/stream/command_id、相同规范化参数重试，返回保存的 version=8 结果，即使 A7 当前已余额0也不再扣。K1 改取9000是请求键冲突，应拒绝；K3 同样取8000是新的意图，按新余额判断。命令键范围这里是租户+聚合+命令 ID；跨聚合全局幂等必须另行设计一致的键范围/锁顺序。保留期覆盖客户端重试和对账窗口，不能因清结果而默默让很久前的键重新执行。event_id 唯一管的是事实/投递，不管两个不同命令产生的不同 ID。若批次插第一条后第二条违反约束，整个事务回滚，head、结果、第一条均不推进；如果 ORM 捕获异常改为部分提交，会破坏领域事实。连接丢失表示提交结果未知，按原键查，而不是当失败或换键重试。

跨账户 A7→B7 转账需要同时保护扣款、入账和交易身份，两个 stream 的分别成功不等于原子。若同一 PG 实例且业务事务边界允许，可以按统一键顺序锁两个 head、检查二者条件并一起提交两个事件批次，减少死锁；不同存储没有此原子边界时，需预留/确认/Saga 补偿或其他实际支持的协调事务，不能根据滞后余额投影作决策（见 [分布式事务](01-分布式事务、2PC与最终一致性.md)）。单热门账户的强不变量意味着竞争必须串行化，增加分区或消费者不会增加同一余额的安全并行决策；只有能验证新的分桶/配额不变量，例如先分配各桶额度总和≤余额，才可拆分写热点。

来源：[Microsoft Azure Architecture Center — Event Sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)（事件权威、快照与冲突）；[PostgreSQL 18 SELECT 行锁](https://www.postgresql.org/docs/18/sql-select.html)、[Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)、[Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html)。实际 PG 并发 SQL 未运行，本章末使用 SQLite 独立隔离模拟 CAS 与完整事务。

## 3. 投影不是事实：可靠订阅、处理进度和读己之写

### 3.1 三个成功边界，不要把消息确认当业务提交

~~~text
command -> event store (authority, committed v8)   -> success to client
                    |
        durable subscription / outbox + CDC
                    |
                 broker     (accept + offset)
                    |
        projection worker -> read DB (view_v8 + checkpoint in same txn)
                    |
                query API
~~~

本章返回 command accepted result 指**权威事件已按持久性契约提交**。若只是把取款命令入队尚未校验，则最多返回 202 Accepted 和 operationId，稍后可查最终拒绝/成功，不可宣称已扣款。提交后直接发送消息会遇到进程崩溃间隙；可靠订阅要从持久可恢复的源位置读取；若使用 Outbox 则与事件同事务持久化发送意图。不同事务数据库之间双写不自动可靠。领域内部事件（可能含恢复字段）不一定等于对外 Integration Event（稳定事实契约）。前一章 [Outbox/CDC](03-Transactional-Outbox、CDC与可靠事件发布.md) 已解释可靠 ACK、租约、故障窗口，本章只关心投影正确处理事实。

源位置、流版本、消息 ID 是三个维度：

| 标识 | 范围 | 能用于什么 | 不能推出什么 |
| --- | --- | --- | --- |
| stream_seq=8 | 租户+账户流 | 版本冲突、连续投影 | 全库事务顺序 |
| event_id=E8 | 逻辑事实 | 重放去重、对账 | 单独不能检查缺失事实 |
| partition=2, offset=42 | 一个 broker 主题分区 | 恢复该传输日志位置 | 领域版本顺序、其他分区进度 |

PostgreSQL sequence 即使递增，也可能先分配 id10 的事务后提交，id11 先提交并被读到。若订阅只执行 SELECT WHERE id>lastId 并推进到11，会漏后来提交的10；不要把普通自增序列当全局提交水位。应使用有明确持久顺序/提交语义的事件订阅 API、CDC 或发布协议；分区后使用位置向量（vector of positions），不要制造虚假的全局时间。Kafka offset 是分区位置且可有间隙（如事务控制记录等），不是业务事件数量；以下时序假设普通非压缩、无控制记录、连续可见位置以便计算，不将例子当成 Kafka 必须密集的规范。

### 3.2 增量投影：视图、事件身份、已转移责任的位置应共同提交

单个账户视图 balance_view 只需余额、币种和 last_version。初始 A7 已投影到 v7，余额10000分；broker P2 下一条可读位置42，42 为 E8 取8000，43 为重复 E8，44 为 E9 存1500。假设源每个聚合路由至同一分区（稳定 key 由 tenant+stream 构成），一个分区的记录按顺序处理，允许明确控制的重试/换 worker；每个分区 checkpoint 代表已经持久接管的连续前缀。

~~~sql
-- PostgreSQL 18 教学 schema；同一读模型 generation 使用独立表或 schema
CREATE TABLE balance_view (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 balance_minor bigint NOT NULL, currency text NOT NULL,
 last_version bigint NOT NULL,
 PRIMARY KEY(tenant_id,stream_id)
);
CREATE TABLE projection_event (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 seq bigint NOT NULL, event_id uuid NOT NULL UNIQUE,
 event_hash text NOT NULL, body jsonb NOT NULL,
 status text NOT NULL CHECK (status IN ('BUFFERED','APPLIED')),
 PRIMARY KEY(tenant_id,stream_id,seq)
);
CREATE TABLE projection_checkpoint (
 source_partition integer PRIMARY KEY,
 next_offset bigint NOT NULL,
 owner_epoch bigint NOT NULL
);
-- 初始 fixture 已处理 v1..v7，保存相应 APPLIED 身份记录，
-- balance_view(A7)=10000,v7，P2 next_offset=42。
~~~

每个分区只有当前 owner 获准提交；DB 中 owner_epoch 由受控认领更新，旧 worker 被 fencing（隔离旧持有者）。不能仅依赖 broker rebalance 认为旧线程已停止；旧 worker 即使继续执行也要在投影 DB 的 checkpoint 行锁内比较 epoch。若所有 worker 处理同一分区是严格串行的，SQL+应用分支：

~~~text
onRecord(p, offset, nextPosition, event, myEpoch):
  BEGIN (read model DB)
    lock projection_checkpoint[p] FOR UPDATE
    require owner_epoch == myEpoch
    if offset is already before next_offset: ignore (already durable)
    else require this record belongs to next unprocessed source prefix
      # 本例 offset == next_offset；真实 Kafka 按实际可见记录顺序处理，
      # 而不是等待一个不可见的数值 offset。
      lock or initialize balance_view[tenant,stream]
      find by event_id and (tenant,stream,seq)
      if identity already known:
          require same seq, type/payload hash and stream
      else:
          insert projection_event(..., status='BUFFERED')
      # 只有连续 next stream version 才执行 reducer：
      while buffered event with seq == view.last_version+1 exists:
          apply immutable fact to view
          set status='APPLIED', last_version=event.seq
      update next_offset=nextPosition
  COMMIT
  # 若使用 Kafka group offset，仅在 DB COMMIT 后再提交已持久前缀。
~~~

读模型第一条开户应初始化为不存在/空态，再处理 AccountOpened 创建合法币种和余额；上面的运行例从已有 v7 开始。所有去重、累计、缓冲、连续版本和源位置在**一个本地事务**内提交，身份冲突（相同 seq 不同 ID/hash）视为数据错误，不当重复照吞。去重字段与消费 scope/generation 一起保存，不能为节省空间直接清掉仍可能重放的身份记录。源码位置 checkpoint 单独由读库持久化（不是 Kafka group offset 参与 DB 原子事务）；重新分配后恢复时从该 DB checkpoint seek/replay，若 Broker 已删除位置而无可靠源则判定不可直接恢复。若同时使用 group offsets，禁用随 poll 自动提前提交（KafkaConsumer 配置 enable.auto.commit=false），分区重新分配后按权威读库进度调用 consumer.seek(tp, dbNextOffset)，校验该位置仍在可恢复范围；DB 成功后 consumer.commitSync(Map.of(tp, new OffsetAndMetadata(dbNextOffset))) 可记录该分区下一位置（失败时按 DB 证据重试/恢复，不能回滚已提交效果）。提交值不领先 DB；对并行批处理只提交连续已可靠接管前缀。一条后完成的记录不能让前面的未完成记录失去责任。

为具体原子更新，假设锁内取到应应用的 E8、view.last_version=7：

~~~sql
-- PostgreSQL SQL 片段，属于上述同一投影事务。
UPDATE balance_view
SET balance_minor=balance_minor-8000,last_version=8
WHERE tenant_id='T1' AND stream_id='A7' AND last_version=7;
-- 必须返回影响行数 1，才把该已持久 BUFFERED 事件设 APPLIED
UPDATE projection_event SET status='APPLIED'
WHERE tenant_id='T1' AND stream_id='A7' AND seq=8 AND status='BUFFERED';
UPDATE projection_checkpoint SET next_offset=43
WHERE source_partition=2 AND owner_epoch=10 AND next_offset=42;
-- 检查影响行数；失败全部回滚。
~~~

| 时序 | 余额 / last_version | DB checkpoint P2 | 结果 |
| --- | --- | --- | --- |
| 初始 | 10000 / 7 | 42 | 尚未处理 E8 |
| 处理42，SQL 更新余额后崩溃但事务未提交 | 10000 / 7 | 42 | 三项均回滚 |
| 重读42、事务成功，随后 worker 在 broker commit 前退出 | 2000 / 8 | 43 | DB已接管，重投安全 |
| 重启从 DB 43 读取；或 broker 42 重投后被 DB checkpoint 拦下 | 2000 / 8 | 43 | 不会再次扣款 |
| 处理43（新 offset 但相同 E8） | 2000 / 8 | 44 | 身份去重后推进位置 |
| 处理44，E9 存1500 | 3500 / 9 | 45 | 完成 |

反例：先存 checkpoint=43 后再更新余额，崩溃后恢复从43开始，丢 E8；先把余额减8000并提交、不保存任何去重/版本，重投后再减8000，得 -6000。Kafka producer idempotence/transactions 的范围不是读库事务；即使 broker 不重复，数据库提交结果未知也需上述协议。实际 SQL 未在 PostgreSQL/Kafka 集群运行，末尾隔离实验校验等价状态与事务。

### 3.3 缺口、顺序及两种不同的 watermark

变更输入：P2 offset42 被错误重排成 E9(v9, +1500)，offset43 才是 E8(v8,-8000)。如果把 v9 应用后直接设 last_version=9，此后 v8 当旧事件跳过，余额变 11500（真实应3500）。若一直阻塞在 offset42 等 v8，v8 位于下一个 offset，可能永远无法处理。因此对**每个事实都要应用**的增量投影，可持久暂存缺口并将位置定义为已接管而不是已完成业务：

| 接收记录 | view/version | projection_event | next_offset |
| --- | --- | --- | --- |
| 42: v9 | 10000/7 | E9 BUFFERED | 43 |
| 43: v8 | 应用 E8→2000/v8，再 E9→3500/v9 | E8/E9 APPLIED | 44 |
| 44: v8 重复 | 3500/9 | E8 已存在同 hash | 45 |

如果 v8 永远不来，checkpoint 可能追平而 view 仍 v7，需监控缺口的最老年龄、按流查权威源补齐。不要把 BUFFERED 误标 APPLIED；处理异常记录保留 ID、位置、原 payload、错误与责任状态。暂存是持久责任转移，需要额外空间/恢复逻辑；更简单的策略是按聚合顺序发送并从权威 event store 拉缺失版本，不能盲目增 offset 丢事实。消费者内部并行、重试、rebalance 可能破坏完成顺序，固定 key/单分区本身还不够。Kafka 分区机制见 [Kafka 与 Consumer Group](../02-服务通信/03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)。

对完整状态事件（例如 AccountBalanceSnapshot(v9,balance=3500) 包含此 view 所需全部字段）可用版本条件 last_version < incoming_version 覆盖，晚来的 v8 不必回退；这不是对每条 MoneyWithdrawn(amount) 累计的正确算法，也不能用于审计每笔扣款。跨流报表若 P0 next=100、P1 next=200，用 [100,200] 作为传输向量；不能写 max(100,200)=200 再从所有分区200起步，也不能以 A7=v9 证明 B7 已处理。即使走到向量，也必须验证无未解决的相关 BUFFERED/错误事件；跨聚合原子一致报表需要业务结算切点或源/投影的更强一致快照契约。

### 3.4 Read-your-writes：写已成功，但用户下一次 GET 为什么还是旧余额？

假设 t=0 取款提交 A7 到 v8，命令响应含 accountId=A7、streamVersion=8、balanceAfter=2000、operationId=K1。投影仍 v7=10000，t=450ms 才应用 E8。业务接受读延迟 SLO 500ms，但某次网络异常拖到 5000ms。

| 请求策略 | 具体步进（t=30ms GET） | 边界 |
| --- | --- | --- |
| 返回命令结果 | 客户端立即展示已接受2000分；GET 可能返回 v7 | 只能解释该次结果，之后别的合法交易可能改变余额 |
| minimum version（最小版本读取） | GET A7?minVersion=8; wait budget=200ms；到230ms仍 v7，返回同步中 | 不能返回 v7 当新余额、不能当取款失败；到450ms后再查询可得 v8 |
| 权威查询 fallback | 只对已获授权的 A7 从 event store 恢复到至少 v8 | 成本由长流与 snapshot 决定；不适合全文检索/全体报表 |

Read-your-writes 指会话之后读取至少包含自己确认的写入版本，不要求整套系统 linearizable（线性一致）或所有用户都立即看到它。若客户端允许后续状态 v9，返回3500也是满足 minVersion=8，不是承诺一定仍2000。返回 contract 示例：成功 200 {balanceMinor:3500, version:9, projectionGeneration:"g2"}；仍未达标时 202 {state:"SYNCING", requiredVersion:8, observedVersion:7, retryAfterMs:200}（此处 202 是本应用明确约定的等待状态；HTTP Retry-After 的标准语法不是毫秒，这里是业务字段），或应用定义的明确待同步结果。命令不会因查询等待超时而回滚，不诱导客户换键再扣款。

版本检查与返回数据必须出自同一原子读（比如 SELECT balance_minor,last_version WHERE tenant_id=:tenant AND stream_id=:stream AND last_version>=:minVersion）；不能在 replica A 看 v8 再从落后 B 返回 v7。版本令牌与 tenant/stream/操作语境绑定，服务端校验权限和可接受范围，限制等待时间/并发并用通知或短轮询而不长期持有事务/连接；不能靠客户端传 999999999 占满线程。切换投影代次后，领域流版本仍有意义，但要明确代次/算法兼容，检查新 view 实际版本和状态。授权即时撤销本身不能依赖长时间滞后的读视图，须从当前权威授权/有定义的短租约判断。

## 4. Snapshot、Temporal Query 与 Projection 重建

### 4.1 Snapshot 优化恢复，而非另一份真相

以第二节的 A7 v1..v3 为例，增加 v4 MoneyDeposited 500分、v5 MoneyWithdrawn 1000分：

| 切点 | 余额 |
| --- | ---: |
| v1 开户 | 0 |
| v2 存10000 | 10000 |
| v3 取3000 | 7000 |
| v4 存500 | 7500 |
| v5 取1000 | 6500 |

snapshot(A7,v3,balance=7000,currency=CNY,open=true,schema=1) 恢复时只读 v4/v5，得到6500；从 v3 重放三条（重复扣3000）会得到3500；若从 v5 才开始，漏 v4，得到6000。精确切点与连续尾部是正确性前提。

~~~sql
CREATE TABLE account_snapshot (
 tenant_id text NOT NULL, stream_id text NOT NULL,
 last_event_version bigint NOT NULL,
 format_version integer NOT NULL,
 state jsonb NOT NULL,
 state_checksum text NOT NULL,
 PRIMARY KEY(tenant_id,stream_id,last_event_version)
);
-- 在一致读事务得到当前 head N，取 <=N 的可理解最新快照
SELECT last_event_version,format_version,state,state_checksum
FROM account_snapshot WHERE tenant_id=$1 AND stream_id=$2
  AND last_event_version<=$3
ORDER BY last_event_version DESC LIMIT 1;
-- 校验身份、格式、完整性后，在同一快照读 v_snap 之后到 N 的连续事件；
-- 不选超过目标版本的快照。无有效快照时从头重放。
~~~

生成快照先固定目标 n（如 head=3），只折叠 1..n，再 INSERT (stream,n,state)；即使生成期间 v4/v5 提交，也不把旧 state 标 v5。校验 checksum 防止存储损坏，但错误 reducer 也能产生匹配 checksum，抽样全量重放校验同版本状态才验证语义。状态格式和事件格式独立。新代码不理解旧 snapshot 格式，从可信较旧 snapshot 或完整事件回放；若历史已经删，则它不再是可丢的缓存，而成为恢复所必需的权威根，必须纳入备份、校验、审计和历史恢复范围。

性能计算示例（非基准）：长流 head=1030，snapshot=1000，尾部30条，重放工作量从1030降到30，加快照读取/解码；若每事件平均成本 c、snapshot I/O 成本 s，近似重放成本为 1030c vs s+30c，只有 s<1000c 才理论节省，实际看缓存、批量与网络。频率用 p95/p99 恢复时间、分布长度、快照写放大及存储测量，不机械每100条；不一定每个流都需要快照。单个聚合快照只保存状态，不含全部交易明细，不能用余额快照重建过去每月收支报表。

### 4.2 Temporal Query：流版本与两条时间线

给定 v1..v3，可以 restoreAtVersion(2) 得10000，不受后续取款影响；v4/v5 已存也不能选 v5 的 snapshot 来回答 v2。按顺序应用事件事实，不能任意按时间戳排序；业务录入时间与实际生效时间可不同。虚构退款例，初始截至12月1日账户报表余额7000分：

| 事件 | seq | effective date（生效） | 业务记录日（当时可知） | 变化 |
| --- | --- | --- | --- | ---: |
| RefundReceived | 6 | 12-02 | 12-05 | +2000 |
| FeeCharged | 7 | 12-03 | 12-06 | -100 |

以简化增量报表、无其他记录为前提：
- 12月3日当时掌握的信息（截至03日记录切点）：7000；退款/手续费尚未记录。
- 12月6日重新结算12月3日有效余额（含已录入且 effective≤03日）：7000+2000-100=8900。
- 按流版本6恢复的账本处理状态：9000；不是按12月2日截断所有事件的“当时已知”。

两条时间线常称 bitemporal（双时间：记录/系统可知、业务有效）。上例只对可加总事实有效；对于开户/关闭等非交换状态转换，不能把有效时间过滤/重排后直接复用聚合 apply；需要业务定义的时态读模型和切点。PG recorded_at 字段若为 INSERT 时间，并不证明记录当时已提交（长事务可跨日）；严格“当时已知”需要定义可证明的已提交日志位置、处理批次或事务可见切点，非仅 timestamp。多流要用明确的全局已提交位置或一致的向量/业务批次，而不是各节点 wall clock（时间戳不保证因果顺序）。若历史从未记录地区，不能凭重放得到交易当时地区；用今天地区是新的统计口径，需要显式标注。

### 4.3 不停机重建：新代次、追增量、证明一致、切换、可回退

需要把 balance_v1 升级为 balance_v2（统一使用最小货币单位，另新增月度计算）。源有 P0、P1 两分区，旧视图在向量 [100,200]，仍在线消费。初始定义每个位置为下一条待处理；假设源历史完整、保留足够，所有已提交历史只有一个可靠订阅协议，按流版本可查。

| 时刻 | v1 serving | v2 新独立读库/代次 | 要核查什么 |
| --- | --- | --- | --- |
| T0 | [100,200] | [0,0]，固定 reducer/schema 解释版本 | 从 source origin 开始，历史未截断 |
| T1 | [110,220] | [100,200] | v2 只追到 T0，不算已追平当前流量 |
| T2 | [115,225] | [115,225] | 同一可证明切点；核对状态、各流版本、未处理 gap/毒记录 |
| T3 | [116,226] | [116,226] | 转换读路由到 v2，保留 v1 消费 |
| T4 | [120,230] | [120,230] | 如新算法出错可回 v1；v1 若停了需先补齐和检查契约 |

源持续写时，简单各库 SELECT 当前余额可能读不同版本；对账需要一致切点上的证据（例如暂时固定 checkpoint、采用快照/版本化状态或专门验证进程）而不是要求系统静止直到全量重放结束。验证每流最后版本、余额/总额、缺口/错误状态、样本业务事实、权限与查询契约。两个消费队列各消费100条并不意味着处理同100条或算法一致；若期待 v2 算法有意改变统计口径，需要预先定义差异和可解释样本。切换通过配置指针/路由原子改变 generation，单次请求读一个代次并返回它；用户持有 minVersion 令牌时不能回退到不满足的副本；确认新代次可提供目标读协议后切流。旧版若停止消费，回退前必须重新追平，不能因还保存旧表直接回退。

Snapshot+tail 也可用于重建，但要求快照恰好覆盖目标结构和源位置、按同一完整边界继续 tail。余额状态快照不能重建交易明细；若用主库快照初始化搜索索引，必须捕获扫描期间的新提交，不可扫描完成后直接从最新位置订阅（遗漏窗口）。若使用独立历史任务与实时任务，先持久化切点，写入同一排序/去重契约或先缓冲实时增量再按顺序交接。重放不调用付款、发邮件、发货；采用纯 reducer + 只授予目标读库权限，禁用外部凭据及网络出口。缺失业务动作独立审核并使用原业务幂等键恢复，不让 replay 自动触发。这与修复投影算法不同于纠正错误领域事实同理。

主要来源： [Azure Event Sourcing — snapshots/replay](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)、[PostgreSQL 18 Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html)、[Kafka 4.1 KafkaConsumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)（分区位置、提交、seek 的产品语义；示例自定义 DB checkpoint 协议）。

## 5. 历史事件演进、隐私与可靠恢复

### 5.1 Event schema version、stream version、snapshot/projection version 不是一回事

多年事件不能只测试今天的新 JSON。假设 A7 v2 的 MoneyDeposited 旧格式为 {"amount":10000,"currency":"CNY"}，当年的 v1 契约明确 amount 单位是分；A7 v3 新格式为 {"amountMinor":3000,"currency":"CNY"}。Event schema version 决定反序列化和转换，stream version 决定业务顺序，snapshot format version 决定状态序列化，projection generation/reducer version 决定读模型算法；四者各自主键/元数据不能混写。

Upcaster（上转换器）把旧事件读成当前内存表示，不改变原始历史内容、ID 或 stream seq。教学函数（Python 3.12.16，字段映射及以下测试实际运行；不是完整 schema 验证器）：

~~~python
def decode_amount(schema_version, payload):
    if schema_version == 1:       # 旧契约明确 amount 为最小货币单位
        minor = payload["amount"]
    elif schema_version == 2:
        minor = payload["amountMinor"]
    else:
        raise ValueError("unsupported event schema")
    currency = payload["currency"]  # 不擅自补缺失币种
    if type(minor) is not int or minor <= 0 or currency not in {"CNY", "EUR"}:
        raise ValueError("invalid amount or currency")
    return {"amountMinor": minor, "currency": currency}

assert decode_amount(1, {"amount":10000,"currency":"CNY"}) == {"amountMinor":10000,"currency":"CNY"}
assert decode_amount(2, {"amountMinor":3000,"currency":"CNY"}) == {"amountMinor":3000,"currency":"CNY"}
for schema,payload in [(1,{"amount":10000}),
                       (2,{"amountMinor":"3000","currency":"CNY"}),
                       (3,{"amountMinor":1,"currency":"CNY"})]:
    try:
        decode_amount(schema,payload)
        raise AssertionError("expected rejection")
    except (ValueError, KeyError):
        pass
print("upcaster: 2 valid cases; 3 invalid cases rejected")
~~~

实际输出：upcaster: 2 valid cases; 3 invalid cases rejected（两个有效转换、缺币种/错误金额类型/未知版本三种失败断言均通过）。

给输入 v1 amount=10000 CNY 得10000 CNY；v2 amountMinor=3000 CNY 得3000 CNY；若 v1 只记录 amount=10000 而币种无法由当时明确约束推导，函数抛错，隔离后由业务确认迁移口径。若旧 amount 是元，不能只重命名为 amountMinor：必须根据旧版精确定义转换，核实精度和舍入；若未知就不可无损转换。若从旧字段 PaymentAuthorized（只预授权）演进到 PaymentSettled（实际结算），不是重命名，必须定义新事实类型与状态机，不能把老授权解释为已经收款。

滚动发布：先部署能读取历史 v1、v2 的 reader/投影器（旧 reader 若不认识 v2 要保持不产 v2），核验所有消费者和回滚兼容性；再逐步启用写 v2，保留原始历史和 schema 解释器。若已经落 v2，新 writer 回退到只识别 v1 的代码可能无法重放，不能假设部署回滚等于数据回滚。可用兼容读取、双版本适配或明确回退支持矩阵；测试未知类型、缺字段、旧样本、快照不兼容、同版本重放、一致性对账，及并发/故障窗口。测试用脱敏数据，不把原始个人信息复制到测试。结构兼容检查不能证明语义兼容（amount 单位变更可能 JSON 类型完全没变）。

### 5.2 Privacy（隐私）、留存、完整性与授权边界

持久原始事件长期增长，避免把不必长期存在的个人资料嵌入不可变流。订单搜索只需客户 pseudonymous ID 或经授权的受限联系方式索引；姓名/手机号放可管理资料库，事件保存最小事实与引用。如果合规要求删除 C1 的联系方式，必须知道删除后按旧事件重建搜索不能重新生成手机号；若需要历史统计，设计不依赖该可删除字段的聚合。根据业务和适用义务制定经审批的删除/匿名化、备份恢复后再次擦除、索引/投影/日志治理流程，不把“不可变”当作拒绝真实隐私义务的理由。

加密密钥销毁可让特定密文不可解，但其他副本/明文日志、备份、缓存/索引和法律保留仍须评估；不能宣称所有系统 crypto-shredding（销毁解密能力）即等同合规删除。若删除历史使任意日期不可完整重建，明确保留边界，不能继续承诺完整事实恢复。具体法律合规结论需由专业人员按适用规定判断。

安全机制：数据路径包含写 API、持久事件库、订阅、投影服务、读 API 和备份，限制每段身份。命令先校验 actor、tenant、stream、操作，不能信任客户端 event_type/余额（只能传意图）；普通写角色使用受控 append 服务/数据库最小权限，不能任意 UPDATE 旧事实，管理员纠正走审批和记录；projection 角色只读源且只写对应代次，重放禁生产外部凭据。读接口按客户/租户授权，即使 DTO 只读也可能泄露敏感信息。event ID、command ID、stream ID、trace/关联 ID 用于串接证据，不把完整敏感 payload 写进日志。事件表“只追加”或存在 checksum 不天然防管理员篡改；若有强审计要求，另评估受控日志、独立审计证据与完整性/密钥治理。

### 5.3 容量与瓶颈：把恢复能力算进方案

假设平均每秒100个事件、每条原始 payload 1000 bytes，30天、均匀写入；重放能力先假设5000 events/s，在线源持续生成100/s。不含行头、协议、索引、schema 元数据、WAL、压缩、网络或投影成本，不是 benchmark。

| 指标 | 计算 | 结果 |
| --- | --- | --- |
| 日事件数 | 100×86400 | 8,640,000 |
| 日原始 payload | 8,640,000×1000 | 8.64 GB |
| 30天事件数 | 8,640,000×30 | 259,200,000 |
| 30天原始 payload | 上项×1000 | 259.2 GB |
| 三份全量副本仅原始正文 | 259.2×3 | 777.6 GB |
| 边重建边写，净追平能力 | 5000-100 | 4900/s |
| 理想追平时间（从头重放此30天） | 259200000/4900 | 52898s，约14.7小时 |

如果恢复目标 RTO 2小时，以上计划不满足：理想净速率至少36000/s，含实时写需36100/s，实际还要考虑成本与限速，或采用足够新且经过验证的快照/备份和尾部恢复；快照是否可用还取决于目标投影是不是完整历史结构。若实时流达到5000/s，净能力为0，永远追不平；若重建打满 DB 连接、缓存和磁盘，使写 SLA 下降，先确保在线命令的资源预算，暂停/限速重建并重新评估恢复目标。ES 不天然比 CRUD 写得快：append 避免原位余额更新，但有 head 冲突、索引、事件解释、重放、复制、投影成本；在热点聚合上，写入仍需串行。实际测量同时观察写 p95/p99、失败/冲突率、读取/快照命中、尾部长度、主库 I/O、最老待处理年龄、分区位置、缺口/错误与读等待超时。事件积压条数少可能是一笔关键交易一直卡住，不能只看平均 lag。

### 5.4 诊断和 Disaster Recovery（灾难恢复）

RPO（Recovery Point Objective）是可接受的数据丢失时间/恢复点目标；RTO 是服务恢复耗时目标。权威事件、head 版本、命令结果、必要 schema/解释代码、身份/密钥和可靠订阅/外部集成证据必须纳入一致恢复。Projection 可重建并不表示备份无价值：若重建需要14.7小时而 RTO2小时，需验证可用视图备份及其源位置和尾部；只能把视图当可验证派生数据，不能代替权威事件。

模拟故障：主 event store 已提交 A7 v8（余额2000），投影也 v8，备份仅到 v7（余额10000）。恢复到 v7 后继续服务却直接相信读库 v8，读写看到不同事实；若 K1 命令结果丢失而外部付款已执行，换键重试更危险。应暂停受影响写入/投影，确认权威实际恢复点、补齐事件尾部（如果有可靠日志/副本）、核验每流最大连续版本与 command results，核对已发布或执行的副作用，必要时由业务处理孤立事实，再从同一恢复点重建/恢复投影并对账。不能从投影倒推出未保留的唯一历史；命令成功的持久性承诺要与实际 RPO 一致，不能以“ES能重放”掩盖数据已丢。恢复演练的输入必须包含重复、缺口和未知提交结果，并验证权限及旧备份中已删除资料的处理。

| 症状和具体证据 | 原因定位 | 下一步 |
| --- | --- | --- |
| 命令 K1 成功 v8，读还 v7 | 查事件流是否 v8、订阅是否送达 E8、P2 cp 与 view.last_version | 停在发布/投影哪层就恢复该层，不重做 K1 |
| P2 cp=45、A7仍 v7 | 已接管≠已应用；可能 E9 BUFFERED 或错误 | 查 v8 源、身份/错误、按事实补缺，监控 oldest gap |
| v2 重放比 v1 少3000 | 比同切点 version、逐条事件单位、代码版本和记录哈希 | 定位重复/缺失、错单位或外部不确定依赖，隔离新代次 |
| 热 A7 冲突激增 | 记录期望/实际版本、重试次数、锁/排队 | 限制冲突重试/同键串行，按不变量判断能否业务拆分 |
| 单流恢复时间持续上涨 | 流长度、尾部事件数、快照失效原因、查询索引 | 实测后选择快照策略；验证切点 |
| 故障后源和视图无法对账 | 源 RPO/备份、命令结果、外部效果和消费位置不一致 | 冻结处理，按权威恢复点对账，修复后有审计地恢复 |

### 5.5 演进与退出：不用为整套架构一次性切换

从当前表权威逐步演进：
1. 同库命令模型与查询 DTO 分离，修正业务并发规则；只拆真正需要异库的读视图。若审计只是“何人何时更新字段”，可靠审计表可能足够。
2. 若某领域确有从事实重建状态、解释过去政策决策或新增读视图的长期收益，选择该限定聚合试点 ES，预先明确并发、重放、事件 schema、保留、授权、RPO/RTO 和退出方案。
3. 遗留 A7 当前7000分但无历史：迁移时可产生 v1 OpeningBalanceImported(7000,CNY,source=legacy,cut=批次X) 作为新流的明确初始事实，不能伪造开户后的存取款历史。冻结/受控同步写，选权威切点、保存源记录和幂等映射，校验迁移余额、币种、状态，再切换命令路由；避免旧表和事件流同时独立接受业务命令。若不停写，则需可靠捕获切点后的变化并精确交接，不直接两边双写。
4. 出 ES 时按已验证切点从事件流构建新的权威当前状态，校验约束、结果/命令去重、历史保留和未完成外部责任，再切换唯一写入口。回退不是删除查询服务或丢掉权威日志；已提交新事实须一并迁移。

结论由业务与工程约束推出：简单 CRUD 无需为 ES 长期存储、事件兼容、恢复和重建付费；同库 CQRS 可以先改善领域与查询测试独立性；只有需要不同查询能力且能承受异步读语义才物理拆分；采用 ES 必须先证明持久/并发/恢复链路可运营。

## 6. 隔离可运行实验：CAS、重复、原子失败、Snapshot 与投影缺口

以下完整程序于 2026-12-30 用 Python 3.12.16 / SQLite 3.55.0 实际执行（临时文件与内存，无网络或生产数据）。第一部分用两个独立 SQLite 连接**按确定时序**读同一旧版本再分别写，SQLite BEGIN IMMEDIATE 取得写事务（数据库写入串行化），不是 PostgreSQL 单行锁/真实并发压测。事件 fixture 从 v2 开始，使用有符号金额变化，只验证状态/版本/事务契约，不是完整领域 reducer。第二部分单独模拟 v7 的投影视图和 P2 offset/epoch；真实 broker/网络截断/再平衡未运行，模拟崩溃以抛异常触发事务回滚，密集 offset 是测试假设。脚本无需额外依赖，复制给 python3 即可：

~~~python
import sqlite3, tempfile
from pathlib import Path

# Event store: two independent connections, deliberately interleaved reads/writes.
# Fixture: v1 open, v2 deposit 10000. Amounts are signed minor-unit deltas.
with tempfile.TemporaryDirectory() as tmp:
    file = Path(tmp) / "events.db"
    a, b = sqlite3.connect(file), sqlite3.connect(file)
    a.executescript("""
      CREATE TABLE head(v INTEGER);
      INSERT INTO head VALUES(2);
      CREATE TABLE event(seq INTEGER PRIMARY KEY, id TEXT UNIQUE, delta INTEGER);
      INSERT INTO event VALUES(1,'E1',0),(2,'E2',10000);
      CREATE TABLE command(id TEXT PRIMARY KEY, fingerprint TEXT, result_v INTEGER);
    """)
    def load(c):
        with c:
            c.execute("BEGIN")
            v = c.execute("SELECT v FROM head").fetchone()[0]
            n = c.execute("SELECT sum(delta) FROM event WHERE seq<=?", (v,)).fetchone()[0]
        return v,n

    def append(c, expected, key, fingerprint, events):
        # SQLite serializes writers with BEGIN IMMEDIATE; PG uses row-level locking.
        with c:
            c.execute("BEGIN IMMEDIATE")
            prior = c.execute("SELECT fingerprint,result_v FROM command WHERE id=?",
                              (key,)).fetchone()
            if prior:
                if prior[0] != fingerprint:
                    raise ValueError("key reused with different request")
                return "duplicate", prior[1]
            v = c.execute("SELECT v FROM head").fetchone()[0]
            if v != expected:
                return "conflict", v
            # Caller already decided against a consistent state/version.
            for i, (eid, delta) in enumerate(events, 1):
                c.execute("INSERT INTO event VALUES(?,?,?)",(v+i,eid,delta))
            new_v = v + len(events)
            assert c.execute("UPDATE head SET v=? WHERE v=?",(new_v,v)).rowcount == 1
            c.execute("INSERT INTO command VALUES(?,?,?)",(key,fingerprint,new_v))
            return "accepted", new_v

    v1, balance1 = load(a)
    v2, balance2 = load(b)
    assert (v1,balance1)==(v2,balance2)==(2,10000)
    assert append(a,v1,"K1","withdraw:8000",[("E3",-8000)]) == ("accepted",3)
    assert append(b,v2,"K2","withdraw:8000",[("E4",-8000)]) == ("conflict",3)
    assert load(b)==(3,2000) and load(b)[1] < 8000  # must reject on re-decide
    assert append(b,v2,"K1","withdraw:8000",[("another",-8000)]) == ("duplicate",3)
    try:
        append(b,3,"K1","withdraw:9000",[("other",-9000)])
        raise AssertionError("expected key conflict")
    except ValueError:
        pass
    print("CAS: winner v3/2000; stale conflict; same-key retry returns v3")

    try:
        append(a,3,"K3","batch",[("E4",1000),("E3",500)])
        raise AssertionError("expected duplicate event id")
    except sqlite3.IntegrityError:
        pass
    assert load(a)==(3,2000)
    assert a.execute("SELECT count(*) FROM event WHERE id='E4'").fetchone()[0]==0
    assert a.execute("SELECT count(*) FROM command WHERE id='K3'").fetchone()[0]==0
    print("batch failure: no partial event, version, or result")

    assert append(a,3,"K4","deposit:1500",[("E4",1500)]) == ("accepted",4)
    snap_v,snap_balance=2,10000
    tail=a.execute("SELECT delta FROM event WHERE seq>? ORDER BY seq",(snap_v,)).fetchall()
    assert snap_balance+sum(x[0] for x in tail)==load(a)[1]==3500
    assert snap_balance+sum(x[0] for x in tail[1:])==11500  # omitted v3
    print("snapshot v2 + v3/v4 = 3500; missing tail event = 11500")
    a.close(); b.close()

# Separate projection fixture: starts at stream v7, P2 next offset 42.
r=sqlite3.connect(":memory:")
r.executescript("""
 CREATE TABLE view_state(v INTEGER,balance INTEGER);
 INSERT INTO view_state VALUES(7,10000);
 CREATE TABLE seen(seq INTEGER PRIMARY KEY,id TEXT UNIQUE,delta INTEGER,applied INTEGER);
 CREATE TABLE cp(next INTEGER,epoch INTEGER);
 INSERT INTO cp VALUES(42,10);
""")
def projection():
    return (r.execute("SELECT v,balance FROM view_state").fetchone(),
            r.execute("SELECT next FROM cp").fetchone()[0])

def consume(offset,seq,eid,delta,epoch=10,crash=False):
    with r:
        r.execute("BEGIN IMMEDIATE")
        pos,owner=r.execute("SELECT next,epoch FROM cp").fetchone()
        if owner!=epoch:
            raise ValueError("fenced")
        if offset<pos:
            return
        assert offset==pos # dense log in this fixture only
        existing=r.execute("SELECT seq,id,delta FROM seen WHERE seq=? OR id=?",
                           (seq,eid)).fetchall()
        if existing:
            assert existing==[(seq,eid,delta)], "identity mismatch"
        else:
            assert seq>projection()[0][0]
            r.execute("INSERT INTO seen VALUES(?,?,?,0)",(seq,eid,delta))
        while True:
            v,balance=projection()[0]
            row=r.execute("SELECT delta FROM seen WHERE seq=? AND applied=0",
                          (v+1,)).fetchone()
            if row is None:
                break
            r.execute("UPDATE view_state SET v=?,balance=?",(v+1,balance+row[0]))
            r.execute("UPDATE seen SET applied=1 WHERE seq=?",(v+1,))
        if crash:
            raise RuntimeError("before commit")
        r.execute("UPDATE cp SET next=?",(offset+1,))

consume(42,9,"E9",1500)  # gap buffered; offset responsibility accepted
assert projection()==((7,10000),43)
try:
    consume(43,8,"E8",-8000,crash=True)
except RuntimeError:
    pass
assert projection()==((7,10000),43)
assert r.execute("SELECT seq,applied FROM seen").fetchall()==[(9,0)]
consume(43,8,"E8",-8000)
assert projection()==((9,3500),44)
consume(44,8,"E8",-8000)
assert projection()==((9,3500),45)
print("gap -> rollback -> ordered drain -> duplicate: v9/3500, next=45")

with r:
    r.execute("UPDATE cp SET epoch=11")
try:
    consume(45,10,"E10",100,epoch=10)
    raise AssertionError("expected fence")
except ValueError:
    pass
assert projection()==((9,3500),45)
consume(45,10,"E10",100,epoch=11)
assert projection()==((10,3600),46)
print("stale worker fenced; new owner commits v10/3600")
r.close()
~~~

实际输出（所有断言通过）：

~~~text
CAS: winner v3/2000; stale conflict; same-key retry returns v3
batch failure: no partial event, version, or result
snapshot v2 + v3/v4 = 3500; missing tail event = 11500
gap -> rollback -> ordered drain -> duplicate: v9/3500, next=45
stale worker fenced; new owner commits v10/3600
~~~

改变条件的推导：删除 expected 比较，第二个不同取款命令可以从旧余额决策后无条件追加，导致 -6000；若把批次拆成独立提交，第二条约束异常也无法回滚第一条；若删除 epoch 核验，旧 worker 仍能在新 owner 认领后改 view/checkpoint；若将 offset 与投影更新拆成两个事务，出现跳过或重复。只有上面脚本的断言结果实际测得，改变条件反例为静态推演。真实 PostgreSQL 行锁、Kafka 消费连接器、负载、跨节点失效重建或灾备未运行。本章 SQL/伪代码为静态检查（第5.1节 Python upcaster 另已执行），部署前还应在目标版本执行多线程并发、冲突/重试、数据事务中断、快照损坏、源日志截断、投影切换回退、真实备份恢复等集成实验；不能把本地 SQLite 测试当生产保证。参考 [SQLite transaction](https://www.sqlite.org/lang_transaction.html)（SQLite 3 系列写事务语义）。

## 7. 面试练习（非公司官方题）及连续追问

### 7.1 CQRS、ES、复制和审计有什么根本区别？

**回答：**CQRS 分离写行为与读模型；同库专用 SQL/DTO 就有价值，不要求消息或物理分库；ES 把领域事件序列当权威，折叠得到状态，独立于 CQRS。审计日志若故障恢复仍以当前表为准，不是 ES；主从复制也不自动表达不同读写模型。可先逻辑分离，仅当搜索形状/资源隔离变成瓶颈才异库。

**追问：**读 QPS 是写的30倍一定要异库吗？不一定，测索引/分页/副本/缓存及主库资源；读模型不同且可容忍投影延迟才考虑分离。**再问：**可用搜索库判断是否允许取消订单吗？不能，异步滞后可能错过已发货状态，权威写侧条件提交才守住规则。

### 7.2 两个取款各8000、初始10000、都读取 v7，追加为何会超扣？

**回答：**仅追加不能阻止两个过期决策组合；带 expected=7 的原子追加只有一批可以成功，head→8/余额2000。另一方看到版本冲突必须恢复 v8 重新判断，8000应拒绝，若金额1000可重新产生事件提交v9/余额1000。版本检查、多个事件及命令结果在同事务，防止部分写。

**追问：**只约束 event_id 唯一不够吗？两个合法命令候选 ID 不同，仍可超扣；流版本是另一个不变量。**再问：**原 K1 HTTP 超时后余额不足，应返回失败吗？先核对命令键及指纹；已提交则返回原保存的 v8 结果，即使现在状态改变。**再问：**转账跨两个流？单流 CAS 不保证两流原子；同库可真正多流事务，异库则需要业务协调/预留/补偿或实际支持的协调事务。

### 7.3 先到 v9，v8 位于下一个 Kafka offset，如何处理？

**回答：**增量状态不能跳过 v8。持久暂存 v9，DB 原子记录责任和 source next offset，继续读 v8，应用 v8 再 drain v9。示例从10000/v7到2000/v8再3500/v9。重复事件根据身份/版本核对；检查点只证明连续传输前缀已接管，不证明全部领域版本已经应用。

**追问：**一直阻塞在 v9 等 v8 行吗？若 v8 在后一个 offset 永远不能读到，可从权威源补齐或采用持久 gap buffer。**再问：**业务读库先更新余额但崩溃未 commit Kafka offset？若本地视图、去重与 source cp 一起提交，重投不会重复扣；若提前保存 offset 独立于视图就可能丢效果。**再问：**v9 若是完整余额快照？对该最新状态 view 可以版本条件覆盖，但不能这样省略每笔增量/审计事件。

### 7.4 客户提交 v8 立即查询 v7，如何提供 read-your-writes？

**回答：**命令返回已提交版本、结果及稳定操作 ID，查询带相关 stream minVersion。使用同一一致读判定版本+数据，有限等待（例如200ms）；若 t=450ms才追平，t=30ms的请求到230ms返回同步中，而不是取款失败；单对象可受控读取权威，报表不能普遍走权威逐个重放。

**追问：**若另一个命令已经 v9，返回3500而非2000正确吗？正确，v9 包含 v8 事实，读己之写不是固定旧值。**再问：**能拿账户 v8 作为全公司报表新鲜度么？不能，流版本局部；需要分区位置向量/业务结算切点，并证明没有相关 gap。**再问：**权限撤销也允许同步中？不应盲目信任旧授权副本，应由当前授权语义控制。

### 7.5 Snapshot、Temporal Query 和不停机重建如何保证结果？

**回答：**快照必须精确标 n，尾部 n+1..N，异常时用可靠旧快照/全历史；snapshot v3=7000、v4 +500、v5 -1000 得6500，重复 v3 得3500。新投影单独代次，从完整历史或匹配目标结构的一致快照+tail 重放，追到可证明向量，与旧/权威同切点比较余额/每流版本/错误状态、权限，切路由，保留旧消费以回退。

**追问：**余额快照能重建每笔交易明细吗？不能，它没有明细；需要原事件或等价保留数据。**再问：**退款2日生效、5日才录入，3日历史余额哪个正确？按3日当时掌握信息与按生效日重算的结果不同，需明确记录/有效时间口径，不能只按时间戳重排非交换事实。**再问：**重放时发邮件/支付？不能，纯投影只写目标读库，缺失业务动作独立审核和幂等恢复。

### 7.6 如何评估 ES 长期成本与退出？

**回答：**历史 schema 与当前状态独立；upcaster 只能按明确旧契约转换，旧记录缺币种不可凭猜测补默认。100/s、1KB、30天原始259.2GB；假设重放5000/s实时100/s，理想追平约14.7小时，不能满足2h RTO，需要验证备份/一致快照/恢复能力。只要简单审计，事务表+审计可能够用，真正需要按事实重建且能维护长期解释和恢复的限定领域才采用。

**追问：**事件已不兼容，能回退只识别旧格式的代码吗？不能直接回退，先证明 reader 兼容现存历史及新事实；可以分步部署 reader 再启用 writer。**再问：**删历史只留快照是否还任意过去可恢复？不能，快照变成恢复根；保留边界和灾备承诺须变化。**再问：**迁移时只知余额7000怎么生成历史？记录 OpeningBalanceImported 与切点，不能编造交易；将权威切换至单一写入口并对账。

## 8. 扫雷自测（答案与理由）

1. **只给 QueryService 单独部署和数据库就叫 CQRS 吗？** 不必然；关键是命令行为模型与查询模型职责不同。普通副本查询可只是 CRUD。
2. **读库余额100、权威20，能批准取80吗？** 不行；投影滞后，写侧以权威20校验，且用 expected-version 保证校验后的状态仍有效。
3. **提交 E8 后消息发布失败，要删除 E8 吗？** 不应。E8 是已提交事实，恢复订阅/Outbox；如要撤销须追加经规则校验的纠正事实。
4. **T1 v7 取8000，T2 v7 取1000，T1先提交，T2能直接变更 expected=8 吗？** 不能。要重新读取 v8=2000 并执行 decide，成功才生成 v9 候选；旧状态派生的其他费率/约束可能变更。
5. **K1 成功后超时，同 key 同指纹与不同指纹各会怎样？** 前者返回原记录，后者拒绝，不能因为此次操作与原意图金额不同而静默返回成功或再扣。
6. **版本9同 ID 重复，同版本另一 ID/hash 能一起跳过吗？** 只有一致的已处理身份才正常去重；另一 ID/hash 是权威流/数据冲突，需报警隔离。
7. **投影 v7 先收到 v9，能直接写 last_version=9 吗？** 增量不能，需暂存/补v8；完整状态覆盖仅适用于真正包含目标全部状态的契约。
8. **源记录 id 从10到11，能只按最大 id 增量读 SQL 吗？** 并发分配和提交反序可使10晚于11可见，漏10；要使用可靠已提交变化/订阅位置。
9. **DB cp=44、投影版本7，是必然 bug 吗？** 若已持久接管 v9 并暂存缺口，这是允许状态；不能宣称视图已追平，要查缺失 v8 与年龄。
10. **快照100，流到105，重放几条？** 101..105 五条；状态必须恰好对应100，完整历史仍在时才是可丢缓存。
11. **新投影消费条数与旧相同即可切换？** 不够。证明同切点、每流连续版本、结果及算法差异、授权、gap 归零/可解释、回退最新旧库。
12. **回放时用今天汇率/政策重新计算十年前交易是否合理？** 不作为历史事实解释。应使用当时已决定金额/币种；无法确定明确不可恢复或审批迁移。
13. **Upcaster 能给没记录的币种默认 CNY 吗？** 只有原始契约可唯一推导时可以，否则伪造事实；保存证据并隔离。
14. **只需审计何人改变字段是否足以采用 ES？** 不足，可用当前状态事务表+审计；评估重建与长期业务历史价值、迁移/退出成本。
15. **直接改读库余额让用户问题消失，能否修业务事实？** 不能，绕过权威规则且重建后会消失；读算法错误修投影，领域事实错则追加纠正。
16. **每秒100事件、1KB、30天数据量；5000/s 重放且实时100/s，能2小时完成？** 259.2GB原始，净4900/s，约14.7小时，不足2h；还要测其他开销。
17. **删除资料后还能宣称完整任意历史？** 不能，恢复依赖保留事实/引用/解释，删除和备份恢复须保持一致，并明确能力限制。
18. **从备份恢复 v7 而读库 v8，继续以 v8 为权威是否可行？** 不可；核对权威事件和外部效果/命令记录，按可靠恢复点恢复或业务修复，不能由投影倒推丢失事实。

## 9. 面试前速记

- CQRS 分职责，ES 定义权威，Projection 管查询结果；不等于必然分库/上 Kafka。
- Command 是意图，commit 后 Event 才是事实；decide 新规则、apply 历史结果。
- 权威一致读 + expected-version + 原子批次/command result；业务重试与投递去重不同。
- stream version、event id、source position、schema version、projection generation 分开。
- 投影数据/身份/进度事务内一致；缺口持久责任、已接管不等于已应用。
- 读己之写用相关版本最低要求与有限预算；查询同步慢不等于命令失败。
- Snapshot 绑定精确版本，完整历史仍在时才可丢；双时间查询定义口径。
- 重建隔离代次，重放追增量、同切点对账、切换和回退；禁止外部副作用。
- 事件 schema 解释保原语义，隐私留存和灾备决定恢复范围；估算净追赶能力、退出成本。

一手参考链接列于相应机制段落，2026-12-30 核验；模式指南不是事务规范，具体 SQL 假设 PostgreSQL 18，Kafka 消费 API 4.1（核验页面 4.1.2），SQLite 实验为 3.55.0。未宣称任何事件存储天生具备全局日志、跨流事务或外部副作用恰好一次。所有场景、容量/目标是假设，不是用户项目或实测吞吐；实际运行范围为第5.1节 upcaster 与第6节隔离实验。
