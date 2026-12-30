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
        proposed = decide(state, intent)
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

读模型第一条开户应初始化为不存在/空态，再处理 AccountOpened 创建合法币种和余额；上面的运行例从已有 v7 开始。所有去重、累计、缓冲、连续版本和源位置在**一个本地事务**内提交，身份冲突（相同 seq 不同 ID/hash）视为数据错误，不当重复照吞。去重字段与消费 scope/generation 一起保存，不能为节省空间直接清掉仍可能重放的身份记录。源码位置 checkpoint 单独由读库持久化（不是 Kafka group offset 参与 DB 原子事务）；重新分配后恢复时从该 DB checkpoint seek/replay，若 Broker 已删除位置而无可靠源则判定不可直接恢复。若同时使用 group offsets，禁用随 poll 自动提前提交，提交值不领先 DB；对并行批处理只提交连续已可靠接管前缀。一条后完成的记录不能让前面的未完成记录失去责任。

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

<!-- WIP: 以下为尚待复审的原文，非发布稿 -->
### 9.2 Upcaster、兼容读取与新事件类型

上转换器（Upcaster）在读取旧事件时，把旧格式映射成当前可处理的内存表示，不覆盖原记录。例如 v1 的 amount 本来就明确表示“分”，v2 改名 amountMinor，可以无损映射；若旧事件的币种从未记录且无法从固定业务约束推导，不能随意填 CNY。无法确定应显式隔离并制定业务迁移方案。

新增可选元数据可以使用兼容读取器；改变业务含义，例如“付款授权”改成“已结算”，应定义不同事件类型。事件模式版本、聚合流版本和投影代码版本是三个维度：分别回答如何解码、排在何处、用什么算法计算。

发布新读取器前，测试所有保留的历史类型与版本组合，包含脱敏后的真实边界样本；验证旧事实恢复结果、快照兼容、新旧代码滚动期和回滚路径。一次全量重放能证明该数据集被处理，不能代替并发冲突、幂等和故障窗口测试。不要只测今天生产的新事件。

### 9.3 Privacy、留存与可解释性

事件长期保存会放大个人数据风险。可把姓名、联系方式等放在受控资料库，事件保存最小化业务标识；但删除资料后哪些历史视图仍可重建必须事先约定。密钥销毁可让加密内容不可读，却不自动等同所有场景下的合规删除；副本、索引、日志、备份和法律保留仍需纳入政策。

需要删除时，应有受审计的擦除流程及恢复后重新应用的删除记录，防止旧备份恢复个人数据。不要为了抽象的“永不修改事件”拒绝处理真实隐私义务，也不要把删除后的重建说成仍能恢复原始完整历史。

## 十、容量、诊断、灾难恢复与演进路线

事件存储是权威数据，投影可重建并不意味着系统可不做备份。备份必须覆盖事件、流版本/幂等记录以及所需密钥、模式与解释代码；演练恢复后再构建投影并对账。恢复点目标（RPO）是容忍丢失多少已提交数据，恢复时间目标（RTO）是多快恢复服务；如果只恢复读库却丢失事件尾部，就可能显示无法证明的余额。

容量应同时估事件增长、复制、索引、备份和重建临时空间。虚构计算：每秒100个事件、每条1KB，原始数据约8.64GB/天，30天约259.2GB，未含副本、索引与协议开销。重建时新旧视图共存且读取大量历史，必须限速，保护在线命令延迟，不能用平均流量预算覆盖灾难恢复高峰。

| 症状 | 优先检查 | 恢复方向 |
|---|---|---|
| 命令成功但页面旧 | 事件是否提交、发布积压、消费者错误和投影水位 | 定位停止层，恢复传播；不要重复业务命令 |
| 重建结果不一致 | 代码版本、缺口、重复、事件单位、外部非确定依赖 | 隔离新代次，修算法后重新构建并对账 |
| 热账户冲突多 | 同流命令并发、盲重试、聚合边界 | 串行化同流、限制重试，评估业务拆分 |
| 恢复越来越慢 | 长流、快照命中、尾部长度、历史读取性能 | 按实测生成快照并验证正确切点 |
| 消费看似无积压但少数据 | 检查点先行、毒事件跳过、错误的分区推进 | 找缺口及责任记录，从安全位置补算 |

延迟指标要同时看时间与工作量：积压条数小也可能卡住一笔关键交易；记录最老未处理事件年龄、每分区水位、错误重试、版本冲突率、恢复耗时、对账差异和读等待超时。事件 ID、命令 ID、流 ID 与关联 ID 用于串起证据，日志不复制完整敏感载荷。

迁移从普通系统开始时，优先把读写代码模型分开，再拆需要独立扩容的读视图。只有特定领域需要历史重建时才试点 ES。遗留当前余额可以作为“迁移时初始余额”事实，但不能伪造开户以来的交易历史；说明迁移切点、冻结或同步机制和余额对账结果。回退 ES 需要把权威重新迁移到可证明一致的当前状态模型，远比删除一个查询服务复杂，应在采用前考虑退出成本。

## 十一、面试完整回答与深入追问

### 问题1：CQRS 与 ES 是否必须一起用？

**回答示例：**“两者解决不同问题。CQRS 分离行为校验模型和查询模型，同一个关系库里就能实现；ES 用不可变事实序列作为权威，再恢复状态。我会先看是否有复杂命令和不同查询形状，再判断历史重建是否值得长期事件演进成本。普通订单列表可能只需 DTO 查询，不能因为读多就引入完整事件溯源。”

**追问：同库 CQRS 有什么价值？** 写侧不变量与读侧查询不必共享一个庞大实体，可分别测试、调索引与 SQL；但共享数据库资源，不保证独立扩容，也没有自动增加一致性等级。

### 问题2：事件日志只追加，为什么还会超扣？

**回答示例：**“两个请求可能从相同版本恢复到同样余额，各自通过检查，所以追加必须带预期流版本。一个成功后另一个冲突，后者重新加载并重新决策。追加的整组事件、幂等记录与结果要原子提交；仅给事件加唯一 ID 不能阻止两个不同取款命令超扣。”

**追问：响应超时能否再次取款？** 先用同一命令键查询或重试，内容不一致拒绝；返回原结果。未知结果不能当作业务失败。若换键提交，就是另一个业务意图，可能真的再次扣款。

### 问题3：怎么保证投影正确且能重建？

**回答示例：**“我把投影看成带位置的确定性计算。更新视图、事件去重与进度在同一事务内完成，按流版本识别缺口，分区只推进连续完成位置。新视图在隔离代次里重放，再追增量，对版本和业务总额，达到水位后切换。重放不触发付款或邮件，旧视图留作可验证回退。”

**追问：消费者停了一天，直接删检查点重跑可以吗？** 先确定历史保留、目标视图幂等能力与副作用隔离。若只删位置却保留不幂等累计表，会重复计算；应选择一致快照加尾部，或新代次从头构建，而非随意改进度。

### 问题4：提交后用户必须立即看到余额怎么办？

**回答示例：**“返回已提交的命令结果和账户流版本。后续查询要求该账户视图至少到这个版本，有限等待；超时显示已提交但同步中，或者受控地读权威侧。检查水位和读取结果必须来自一致视图。这个保证只针对相关写入，不等同所有客户、所有报表都强一致。”

**追问：跨多个账户的报表也带 version=8 吗？** 不行，流版本只在本流有意义。需要位置向量、一致日志切点或特定业务结算批次定义，不能比较两个账户的版本大小推断全局新鲜度。

### 问题5：多年历史格式不同，还能重放吗？

**回答示例：**“保留事件原始事实，为各历史版本提供兼容读取或可确定的 Upcaster；语义改变则定义新类型。事件模式、流序号、投影算法分别版本化。缺失的币种等关键事实不能猜。发布前测试历史样本与全量恢复，快照不兼容时从事件恢复，并把隐私删除后的可恢复边界写清。”

**追问：审计要求是否足够证明必须 ES？** 不足。普通事务表加可靠审计也能满足很多场景。只有需要按事实重新构建业务状态、长期解释行为演进等收益足够大，且团队能维护恢复链路时才采用。

## 十二、扫雷自测：参考答案与推理

1. **读库余额100，权威余额20，能批准取款80吗？** 不能。投影可滞后，写侧必须从权威状态检查并以版本控制提交，否则旧读直接造成透支。
2. **写事件后发消息失败，回滚已提交事件是否合适？** 不合适。事实已提交；应恢复可靠发布路径。若业务要撤销，提交新的受规则约束的逆向事实，不能让消息故障偷偷改历史。
3. **重复收到版本9的取款如何处理？** 在投影事务中识别已处理事件并跳过，保持原数据和位置；若相同版本出现不同内容，应报警调查，不当正常重复吞掉。
4. **投影版本7，先收到9怎么办？** 对增量算法不能直接应用，应保留缺口证据、暂存并补8，随后顺序应用。只记录“最大看到9”会掩盖漏算。
5. **快照版本100，流到105，重放几条？** 重放101至105五条，按同流顺序应用。快照若不是恰好代表100，数字正确也不能保证余额正确。
6. **把当前汇率带入十年前事件重放有问题吗？** 有。它会改变历史结果且依赖外部可用性。应使用事件中已确定的金额与币种；历史未保留的结果须明确不可恢复或做业务迁移。
7. **事件全量重放完成即可上线新投影吗？** 还不够。要追平增量、核对连续位置和业务结果、检验授权及切换回退，并确认没有外部副作用。数量相等不证明状态相等。
8. **删掉旧事件以节省空间，快照仍是缓存吗？** 不再是可随意丢弃的缓存。它成为不可缺的恢复根，且历史查询和重建能力受限，必须重新承诺留存和灾备。
9. **可以用 Upcaster 给旧事件随意补默认币种吗？** 不可以。只有能由当时明确约束唯一推导才安全，否则是伪造事实。应隔离不确定数据并由业务确认迁移口径。
10. **给搜索库加写权限能让客户直接修投影吗？** 不能把它当正式业务修复。直接改投影下次重建会消失，还可能绕过规则；事实错误追加纠正事件，算法错误修代码重建。
11. **ES 天然无写冲突且比 CRUD 快吗？** 不能这样推断。单流仍需串行一致性，冲突重试、恢复成本、索引和持久化策略影响延迟。必须按工作负载实测，没有普遍性能保证。
12. **删除个人资料后还能宣称完整重建任意历史吗？** 不能。可以恢复的范围取决于保留事实与解释所需依赖；删除政策、备份恢复和投影再生成必须一致，正文应明确损失的历史能力。

## 十三、面试前速记

- CQRS 决定模型职责，ES 决定事实如何保存；二者可独立采用。
- 命令是意图，事件是事实，投影是结果；权威不能倒置。
- decide 校验新行为，apply 恢复旧事实；重放不重新调用外部系统。
- Expected Version 防止并发过期决策；命令键防重试，事件 ID 防投影重复。
- 投影数据、去重和检查点一起提交；缺口与连续水位比最大序号重要。
- 读己之写靠相关版本与有限等待，不靠希望消息足够快。
- 快照绑定精确流版本；完整事件仍在时才是可丢缓存。
- 重建隔离代次、追增量、对账、切换、可回退；不能重复付款。
- 历史演进保语义，隐私删除保边界；采用前算上恢复与退出成本。

## 十四、来源与适用范围

核验日期：2026-12-10。本文为与具体产品无关的设计说明，不承诺任何事件存储默认具备多流事务、全局有序日志或恰好一次外部副作用；选型时必须验证目标产品和版本的具体契约。

- [Microsoft Azure Architecture Center：CQRS](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)：核对同库/异库职责分离、同步成本与采用边界。页面为持续更新架构指南，并非数据库事务规范。
- [Microsoft Azure Architecture Center：Event Sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)：核对事件权威、状态恢复、快照、演进与复杂度。本文进一步给出独立的原子追加与恢复契约；不能把指南中的示意发布流程视为已提交成功保证。
