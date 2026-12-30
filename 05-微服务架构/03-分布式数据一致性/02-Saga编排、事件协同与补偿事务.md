# 02. Saga 编排、事件协同与补偿事务

> 学习目标：看到一个跨服务流程，能够画出其本地提交边界、命令和事件、状态机、取消和恢复路径；能根据崩溃位置推断哪些效果已经发生，选择继续、查询、重试、补偿或人工介入；能解释编排与协同的真实成本。所有业务、ID、时间、价格、容量数字均为虚构教学假设。

## 1. Saga 的保证是什么？先拆业务约束而不是拆接口

### 1.1 长事务与局部原子性

Saga 是由一系列可独立提交的本地事务（Local Transaction）组成的业务事务。每个服务只对自己的资源做 ACID 提交；当整个业务不能继续时，用另一个可持久执行的业务操作抵消先前效果。它不是数据库里的一条长 SQL，也不是 Spring 的 @Transactional 跨 HTTP 自动传播。

例如订单库 A 和库存库 B 各自拥有独立事务连接：

~~~text
Order:     BEGIN INSERT O42(PENDING) COMMIT
Inventory:                           BEGIN reserve R42 COMMIT
Payment:                                                      authorize P42 -> DECLINED
Inventory:                                                                     release R42 COMMIT
Order:                                                                                             mark CANCELLED COMMIT
~~~

第三个操作失败时，前两个 COMMIT 已经发生，其他请求早已能看到 PENDING 和库存变化。对 Order 连接执行 ROLLBACK 只能撤销还未提交的本地工作，不能撤销 B 的提交或外部付款。release R42 是新的事务，保留原预留及释放日志。

与 2PC（Two-Phase Commit）对比：2PC 在 prepare 后由协调者持久决定全体提交或回滚，资源参与者必须支持协议，不能把普通 HTTP 支付接口当 XA resource。Saga 允许每步独立提交、释放数据库锁，适合等待第三方审批/物流的秒至天级流程，但不保证全局隔离，不保证任何时刻都等于串行执行，也不承诺在永久故障下必然结束。最终一致（Eventual Consistency）指在可恢复、停止新冲突且协议持续推进等假设下到达约定终态，而非接受所有瞬时非法值。有关原子提交协议细节见 [上一章](01-分布式事务、2PC与最终一致性.md)。

**反例**：同库内从 A 扣 100、给 B 加 100，业务要求任何已提交快照中总额不变。将其分成两次独立提交会出现少了 100 的窗口，即使随后补偿也已违背约束。优先同一事务；跨资源且不能接受可见中间态时，重划所有权或评估支持原子提交的协议，不硬套 Saga。

### 1.2 贯穿案例：订单、预留、支付和履约的所有权

使用 O42、S42（Saga 实例）、SKU-X、R42（预留）、P42（支付意图），数量 2，单价 EUR 30，合计 EUR 60.00（以整数 6000 分存储）。库存初始 available=5，held=0，allocated=0，已出库=0。假设本例没有进货，库存守恒 5=available+held+allocated+shipped；任何分量不得为负。状态 PENDING 不允许承诺已发货。

| 权威对象 | 持久状态 | 谁有权改变、必须保证什么 |
| --- | --- | --- |
| Order O42 | PENDING / CONFIRMED / CANCELLED；金额、tenant、version | Order 服务；确认和取消只能择一生效，确认后取消进入另一售后协议 |
| Reservation R42 | HELD / ALLOCATED / RELEASED / EXPIRED / SHIPPED / REJECTED | Inventory；预留量、SKU、归属固定；每次分量转换必须原子 |
| Payment P42 | NOT_STARTED / PENDING / AUTHORIZED / CAPTURED / DECLINED / VOIDED / REFUNDED 等 | 支付系统持有真实金融状态；本地投影可能 UNKNOWN；授权不等于资金已捕获 |
| Saga S42 | 当前步骤、版本、命令和证据、取消意图、补偿责任 | 协调者；根据事实决定下一指令，不直接改 Inventory 或远端资金记录 |
| Shipment F42 | NOT_REQUESTED / ACCEPTED / SHIPPED | 履约服务；只有有效确认许可才能发货 |

本例刻意把库存 **预留** 和 **分配** 分开：HELD 有过期时间；ALLOCATED 表示为该订单保留履约份额，不再走普通 HELD 到期释放。否则先读取有效预留、随后网络中断，再确认时已被第二个订单抢走。

教学成功顺序（本地提交发生后才产生可信结果）：

| 时刻 | 指令/结果 | 库存 available/held/allocated | 支付 | 订单 |
| --- | --- | --- | --- | --- |
| t=0 | 创建 S42 和 O42 | 5/0/0 | 未发起 | PENDING |
| t=1 | Reserve(R42, 2, expiry=t60) 成功 | 3/2/0 | 未发起 | PENDING |
| t=2 | Authorize(P42, 6000, EUR) 成功 | 3/2/0 | AUTHORIZED(A42) | PENDING |
| t=3 | Allocate(R42) 成功 | 3/0/2 | AUTHORIZED | PENDING |
| t=4 | Capture(P42, A42, 6000) 成功 | 3/0/2 | CAPTURED(C42) | PENDING |
| t=5 | Confirm(O42, R42, C42) 成功 | 3/0/2 | CAPTURED | CONFIRMED |
| t=6 | 发货命令以 F42 幂等执行 | 3/0/0，shipped=2 | CAPTURED | CONFIRMED |

这里确认是本 Saga 的**业务承诺边界**：之后不能再走旧的取消脚本，而转售后/履约流程；真正不可撤回的物理点可能是交付承运人。付款可退款并不等于没有费用/审计、退款必达或能恢复账户每一历史快照。支付授权与捕获的状态、有效期和部分退款能力均需验证真实产品；本章不声称某一家支付 API 有上述统一状态枚举。

改变输入：数量改为 6，Reserve 明确拒绝 -> O42 CANCELLED（也可用 REJECTED，本文归到取消并留 reason=OUT_OF_STOCK），不会发送 Authorize、也不发送 Release，因为没有获得资源。t=2 授权明确 DECLINED -> 只释放 R42；t=4 捕获明确失败且授权仍有效 -> 撤销授权、释放分配；捕获超时则不能走明确失败分支，见第 4 节。确认失败若还未越过承诺边界，按证据退款或撤销，再释放；若已经 CONFIRMED，则继续履约或售后，不允许制造一个假 CANCELLED。

### 1.3 Saga 的隔离漏洞：预留、语义锁与事务约束

先读再写的错例：SKU 库存只剩 1，S42 和 S43 都执行 SELECT available 得到 1；各自创建订单并确认，随后分别扣 1。如果 UPDATE 用读出的旧值 0 覆盖，表面库存仍 0，实际承诺 2；若直接减 1，则可能负数。事后取消其中订单不再满足已承诺的履约 SLA。

正确做法：以 Inventory DB 为权威，将“检查余额、占用、预留唯一标识、返回证据”合成一个事务。以下是 PostgreSQL 18 的 SQL/应用协议示意（不是可直接执行的整套迁移脚本；实际竞争实验见末尾 SQLite 模型）。参数均用驱动绑定，不拼 SQL。

~~~sql
-- inventory 建表时包含 CHECK(available >= 0), CHECK(held >= 0),
-- CHECK(allocated >= 0); reservation 的 (tenant_id, reservation_id) UNIQUE。
BEGIN;
UPDATE inventory
SET available = available - :qty, held = held + :qty
WHERE tenant_id = :tenant AND sku = :sku AND available >= :qty
RETURNING available, held;
-- 返回一行才 INSERT reservation(... state='HELD', expires_at=...)
-- 同事务记录 operation 结果与 outbox；若 INSERT 冲突，回滚整个事务，
-- 再查原 operation/预留及请求指纹，不能忽略冲突后仍提交扣减。
COMMIT;
~~~

约束 qty>0 在服务入口和表内校验。UPDATE 返回零行时需区分 SKU 不存在、不足或 tenant 非法，按本地协议记录明确拒绝，不伪造预留。PostgreSQL 18 READ COMMITTED 下 T2 更新同一行会等待 T1，提交后重新对当前行求 WHERE。available=1、qty=1：T1 更新为 0 并提交，T2 重新检查不满足，返回 0 行。若 T1 ROLLBACK 则 T2 可成功。SERIALIZABLE 等级遇并发时可能抛序列化失败（SQLSTATE 40001），以同一操作身份重跑整个本地事务。若约束跨多行，要独立设计锁顺序/串行化/唯一约束，单行条件 UPDATE 不能自动维护任意跨行不变量。

**语义锁（Semantic Lock）** 是可见业务状态而非持续持有 SQL row lock。O42 PENDING 时禁止改变金额/收货承诺；R42 HELD 阻止其他人占用那 2 件。库事务几十毫秒结束后仍可保持业务预留一分钟。过期任务必须仅释放 HELD、到期且仍属于 R42 的数量。与 Allocate 竞争时，两者都锁同一预留行并检查状态；Allocate 只允许在库存权威判定未过期时将 HELD -> ALLOCATED，Expire 只允许在到期时 HELD -> EXPIRED。按线性化顺序，一个胜出，另一个读新状态返回无效果。若 Allocate 先成功，旧过期定时器不可释放 ALLOCATED；若 Expire 先成功，Allocate 拒绝，协调者撤销授权或取消。不能只根据 orchestrator 的机器钟认为预留仍有效。

变种：R42 和 R43 各预留一类 SKU，又等待对方占住的另一类。虽然没有持有原 SQL 锁，却出现业务级等待循环。可规定库存按 SKU 顺序占用、多 SKU 在同库一次提交，或设绝对 TTL 和退避释放；这会牺牲一些吞吐或提高重试，不等于分布式死锁由 DB 自动检测。

## 2. Orchestration：持久流程控制与消息协议

### 2.1 Message 不等于业务操作

命令（Command）有指定接收者和意图，可能拒绝：ReserveInventory。事件（Event）发布已确认事实：InventoryReserved。协调者（Orchestrator）读取事件后决定下一步，而参与者在自己的权威状态下判断是否允许执行。下列消息体是本项目自定义的 JSON 协议（不是 Kafka、云或支付平台的标准 API）。

~~~json
{
  "messageId": "m-42-02",
  "type": "AuthorizePayment",
  "schemaVersion": 1,
  "tenantId": "shop-A",
  "sagaId": "S42",
  "workflowVersion": 1,
  "stepId": "authorize",
  "operationId": "shop-A:S42:authorize:v1",
  "attemptId": "a-02-1",
  "causationId": "m-42-01-result",
  "payload": {"paymentIntentId": "P42", "amountMinor": 6000, "currency": "EUR"}
}
~~~

| 字段 | 何时变化 | 用途 |
| --- | --- | --- |
| sagaId / correlationId | 同一业务执行保持稳定 | 串联 S42 的所有命令、事件、补偿 |
| stepId | 逻辑步骤变化才变 | 匹配等待中的步骤，防止旧结果唤醒新步骤 |
| operationId | 同一意图重试不变；不同动作/新合法业务意图才变 | 参与者去重、查询、付款幂等；需含 tenant、动作语义 |
| messageId | 同一逻辑消息重复投递不变；重新构造命令可变 | Inbox 去重，不足以防止不同消息重复同一效果 |
| attemptId | 每次真实重试不同或由投递元数据表达 | 次数统计、排障，不参与业务幂等 |
| causationId | 指向触发消息 | 排查事实因果；不是全局顺序保证 |
| traceId | 观测系统决定，可能采样或重试换值 | 分布式 tracing；不能作为付款业务键 |
| workflowVersion / schemaVersion | 流程语义 / 契约格式分别演进 | 不能混为一个版本号 |

支付成功事件必须携带原 operationId、P42、A42/有效期、金额和货币、来源/版本；协调者匹配本次已发意图和权威主体，才把成功记成证据。重复的 m-42-02 与新消息 m-42-09 若 operationId 一样，业务只能授权一次。两个事件所声称的结果冲突（AUTHORIZED vs DECLINED），不是正常重复；保存异常、核对权威，不采用“最后到的包赢”。

### 2.2 持久状态模型与初始事务

建议在 Order 所有权内将 O42 与 Saga S42 的决定放同一关系库（仍独立于库存和支付），当确认/取消需要原子仲裁时尤其有价值。若协调者另库，最终业务判决仍必须在订单权威 CAS；不能拿协调者版本替代订单版本。建模最小结构：

| 表/索引 | 字段示例 | 写入边界 |
| --- | --- | --- |
| orders | (tenant, order_id) PK, amount_minor, currency, status, version | 订单权威 |
| saga | (tenant, saga_id) PK, order_id UNIQUE（本流程假定一个执行）, workflow_version, phase, version, cancel_requested, deadline, next_retry_at | 编排事务 |
| saga_step | (tenant, saga_id, step_id) PK, operation_id UNIQUE（tenant scope）, request_hash, status, result_ref, attempt_count, next_retry_at | 同编排库；记录已发、未知、成功或明确拒绝 |
| compensation | (tenant, saga_id, compensation_id) PK, forward_operation_id, status, result_ref, deadline | 待恢复责任，独立动作分别留证 |
| inbox | (tenant, consumer_name, message_id) PK, payload_hash | 处理结果去重 |
| outbox | event_id PK, tenant, recipient, operation_id, payload, publish_status | 与状态转换原子写；发送器可重复 |
| timers | (tenant, saga_id, step_id, timer_generation) PK, due_at, status | 持久定时触发，按期望步骤/状态 CAS |

入口 POST /orders 带客户端请求键。订单库本地一个事务插入 O42(PENDING,v0)、S42(RESERVING,v0)、reserve 的 step(ISSUED) 和 outbox m-42-01，commit 后才向客户端返回 202 Accepted + orderId/statusUrl（或同步等待有明确终态再返回成功）。202 不是确认。客户端断线重试用同一请求键查询 O42，而非创建 O43；同键金额不同拒绝。系统入口可接受而后续不可完成，应在查询接口反映 PENDING/CANCEL_REQUESTED 的真实承诺。

### 2.3 状态机：等待证据、取消、补偿而不是一个 FAILED

阶段 phase 保存当前待完成动作；cancel_requested 单调为真并禁止新正向授权，不能把它直接等同 CANCELLED。这里一时刻至多一个正向在途操作；已发操作的结果即使收到取消也必须解决。用下表把协议做成可执行 reducer（状态 + 事件 -> 状态 + 待发命令）。

| 当前阶段 | 输入/守卫 | 原子决定 |
| --- | --- | --- |
| RESERVING | ReserveSucceeded(R42) 且匹配操作 | 记 HELD；无取消进入 AUTHORIZING，生成 Authorize；已取消转 COMPENSATING |
| RESERVING | ReserveRejected 明确无影响 | 无需释放；进入 CANCELLED |
| AUTHORIZING | AuthorizeSucceeded(A42) | 记 AUTHORIZED；无取消进 ALLOCATING，发 Allocate；已有取消先补偿 |
| ALLOCATING | AllocateSucceeded(R42) | 记 ALLOCATED；无取消进入 CAPTURING，发 Capture；否则补偿 |
| CAPTURING | CaptureSucceeded(C42) | 记 CAPTURED；无取消进入 CONFIRMING，尝试本地 Order confirm；有取消只补偿 |
| 任一远程待完成阶段 | 明确拒绝（契约保证本操作未产生所期望效果） | 保存结果；按已知资源补偿；与之前已生效动作区分 |
| 任一远程待完成阶段 | 超时/响应丢失/未知 | step=UNKNOWN，保持 waiting phase 或展示 PAYMENT_UNKNOWN，安排查询；不擅自发后续 |
| 任一未确认阶段 | CancelRequested | CAS 记录取消，禁止新正向操作；有未决事实保持取消等待，有明确事实才补偿 |
| CONFIRMING | 本地 Order PENDING、取消=false、证据完整 | 同一事务 Order CONFIRMED、Saga CONFIRMED、写履约命令 |
| COMPENSATING | 各必须恢复责任均证实完成 | Order CANCELLED、Saga COMPENSATED；记录取消原因 |
| 待处理阶段 | 超过自动恢复期限/证据冲突 | MANUAL_REVIEW，记录未决责任；用户仍见 pending 或取消处理中 |
| CONFIRMED | 新取消请求 | 拒绝此 Saga 的取消操作或创建独立售后流程；不复用旧补偿 |

非终态查询会记录最新权威证据，但查询返回 NOT_FOUND 并不默认是最终拒绝；在途命令可以随后提交。详见第 4 节。对 COMPENSATED/CANCELLED 的迟到成功做 operation ledger 核对：已记录且已补偿则无新效果；新真实效果则创建 cleanup incident 和可审计的退款/释放责任，不允许简单忽略；若协议的关闭机制正常、没有未知命令，这类“新”成功本来不应出现。

### 2.4 两个协调者如何不会同时推进：CAS + Inbox + Outbox

下面以 AUTHORIZING,v7 收到 E8 为例。Inbox、状态、step 与下一命令必须同一数据库事务。Outbox 是本地持久待发记录，独立 relay 将它发往 broker；不要求数据库与 broker 的跨资源原子提交。SQL 为 PostgreSQL 18 教学伪代码，应用检查所有返回值。

~~~sql
BEGIN;
INSERT INTO inbox(tenant_id, consumer_name, message_id, payload_hash)
VALUES (:tenant, 'order-saga', :message_id, :hash)
ON CONFLICT DO NOTHING
RETURNING message_id;
-- 0 行：核对同一消息 hash，重复则结束，不得再次推进；冲突隔离。
-- 1 行：读取当前 saga / step / order，验证 operationId、来源、金额。
UPDATE saga
SET phase = 'ALLOCATING', version = version + 1
WHERE tenant_id = :tenant AND saga_id = 'S42'
  AND phase = 'AUTHORIZING' AND version = 7 AND cancel_requested = false
RETURNING version;
-- 1 行：保存 authorize 结果、创建 allocate step，INSERT outbox，
-- 再 COMMIT 后 ACK；0 行：ROLLBACK（包括 inbox），重读分支和证据。
COMMIT;
~~~

实际 reducer 对“迟到且不需再推进”的结果，也可在新的事务里保存 evidence/duplicate classification 再 ACK；绝不是看到 0 行就永远重试。抵达真实成功而已经 cancel_requested=true 时，需保存 A42 并生成 Void 而非 Allocate。不同 messageId 却对应同一 operationId 的消息不会靠 Inbox 拦住，要结合 step result 和 version。

推演：

1. W1、W2 同时从未确认的 E8/E9（同一事实）读 v7。W1 更新成功 -> v8，写 Allocate 命令和证据并提交。W2 等行锁后更新 0 行，回滚并重读，发现 authorize 已成功，不再产生第二条逻辑 Allocate。
2. 若 W1 在 COMMIT 之前进程死，数据库回滚所有写入，E8 未 ACK，重投 W2 可以推进。
3. W1 在 COMMIT 后、ACK 前死：E8 重投，Inbox 已有记录，确认 payload 一致后 ACK；Allocate 仍在 outbox。
4. Relay 已发 Allocate 但未把 publish_status 改为 SENT 就死：重复发布同一消息，Inventory 以 operationId 防止再次分配。反例：先标 SENT 再发，断电会永久丢命令。
5. Cancel worker 先拿到 v7，写 cancel_requested=true,v8；E8 的 v7 更新 0 行，重读后保存授权并产生补偿。若确认事务先成功，则取消不得改成 CANCELLED。两个动作必须在同一权威 Order/Saga 事务内互斥。

水平扩展可以按 sagaId 分区使大多消息落同一 worker，仍不能依赖 broker 顺序；重均衡、旧 worker、重放、跨 topic 结果可能并发。租约仅保证新调度权，不自动停止旧 CPU/远端 I/O。协调者写入使用版本 CAS；若远端需要排除过期命令，可让权威端维护单调 fencing token 并原子拒旧 epoch。若不支持 fencing，至少使用稳定 operationId 和状态门禁，不能假装旧工作线程已物理停止。数据库/relay 自身要有高可用和恢复能力；协调者逻辑中心不等于单进程单点。

> 后续 [Transactional Outbox、CDC 与可靠事件发布](03-Transactional-Outbox、CDC与可靠事件发布.md) 详解发布链路，本节只保留 Saga 状态 + 发送意图的原子性和恢复路径。

## 3. Choreography：谁决定下一步？谁知道整个流程已经结束？

### 3.1 相同业务目标，两种控制拓扑

编排（Orchestration）是一个持久控制器主动发每一步命令，事件协同（Choreography）是各领域服务订阅上游事实，按本地策略完成下一动作并发布新事实。两种都可能走消息队列，也都可以有同步 API；是否异步不是区分标准。以下同样使用第 1 节的 S42。事件主题名/消费组为教学协议。

~~~text
编排：
Order/Saga --Reserve--> Inventory --Reserved--> Order/Saga
Order/Saga --Authorize--> Payment --Authorized--> Order/Saga
Order/Saga --Allocate--> Inventory --Allocated--> Order/Saga
Order/Saga --Capture--> Payment --Captured--> Order/Saga -> Confirm

协同：
OrderRequested -> Inventory.Reserve -> InventoryReserved
InventoryReserved -> Payment.Authorize -> PaymentAuthorized
PaymentAuthorized -> Inventory.Allocate -> InventoryAllocated
InventoryAllocated -> Payment.Capture -> PaymentCaptured
PaymentCaptured -> Order.TryConfirm -> OrderConfirmed
~~~

Choreography 的每个箭头都需要本地消息消费事务及 Outbox，不能把前一个事件仅当异步 RPC callback。一张可用于设计/测试的订阅表（同一 Saga 事件可扇出给多个 consumer group）：

| 事实 | 核心订阅者与守卫 | 新事实 |
| --- | --- | --- |
| OrderRequested(S42,R42,P42,amount,qty) | Inventory：请求合法且不存在同一 reserve 操作 | InventoryReserved 或 InventoryRejected |
| InventoryReserved(S42,R42,expiresAt) | Payment：按固定意图授权；尚未关闭且 tenant/金额合法 | PaymentAuthorized 或 PaymentDeclined |
| PaymentAuthorized(S42,P42,A42) | Inventory：用 R42 一次性分配，未过期 | InventoryAllocated 或 AllocationRejected |
| InventoryAllocated(S42,R42) | Payment：匹配已授权意图，捕获一次 | PaymentCaptured 或 CaptureDeclined |
| PaymentCaptured(S42,C42,R42) | Order：已有库存分配和付款证据、决议尚未取消 | OrderConfirmed 或 OrderCancelRequested |
| 任一明确失败 | Order：记录 cancel 决议，发布恢复意图；其他领域观察并关闭/补偿自己的操作 | InventoryClosed/PaymentClosed |
| OrderConfirmed | Fulfillment 创建 F42，通知、分析独立消费 | FulfillmentAccepted 等 |

Event Type 表示事实，OrderCancelRequested 是 Order 已持久记录取消这一事实，而不是它已经知道所有副作用撤销。事件只携带最少必要业务数据，金额来自受信订单或付款记录。库存绝不能因为收到 PaymentAuthorized 事件就相信事件 payload 中任意一项 sku/qty 并扣库；查 R42 的归属和原请求。

### 3.2 无中央控制并不等于无状态，也不消除取消竞态

**Scenario A：正常事件可能乱序到达同一观察者。** 09:00:00 R42 HELD；09:00:01 PaymentAuthorized；09:00:02 InventoryAllocated；09:00:03 PaymentCaptured。Order 同时订阅 inventory 与 payment 两条结果流，因 topic/重投，Captured 先于 Allocated 到。若 handler 仅订阅 Captured 后立刻写 CONFIRMED，则可能误用不同订单的库存证据。正确做法：按 sagaId+operationId 保存各事实，确认 guard 要求二者属于同一合法意图。先到任何一个，记录但不确认；另一个到达后 CAS 确认。若只信 PaymentCaptured 隐含 allocated，那么 Payment 服务必须严格保证其因果证据、不可变引用及撤回协议；不能凭毫秒时间戳猜因果。

**Scenario B：取消与事件交错。** InventoryReserved 已经发出，用户取消，Order 先记录 CANCEL_REQUESTED；Payment 尚未消费取消事件却已消费 Reserved。此时授权可能成功。仅广播 OrderCancelled 就让 UI 说“无资金影响”是不可靠的；取消消息可能落在另一个分区之后。一个可实现的协同合同如下：

- Order 是取消与确认的唯一判决权威。发布 CancelRequested(S42, decisionVersion) 后确认 guard 永久拒绝这次正向流程。
- Inventory 在自己的事务里把 R42 关闭并释放未发货量，保存 **关闭墓碑**（Tombstone），拒绝之后迟到 Reserve/Allocate；若已经发生效果，执行补偿后发 InventoryClosed。
- Payment 本地关闭意图，阻止新 worker 启动授权/捕获；但已交给外部提供方的调用可以迟到。只有在核实所有在途操作获得终定结果、完成撤销/退款、没有后续可执行请求，才发 PaymentClosed。查询暂未找到不是闭合证据（第 4 节）。
- Order 必须收到两份针对该取消决议的 Closed 证据，或得到等价可证明的无副作用事实，然后才能写 CANCELLED。若一个无法证明，进入人工/待定，不得按“所有监听器都没报错”终结。

如果关闭事件恰好先于初始请求到 Inventory，仍需要创建以 R42 为键的墓碑，而不是因为数据库里无预留记录而忽略；否则迟到 Reserve 会重新占库。若关闭合同需保留 7 天，而 broker 允许 30 天后重放旧命令，墓碑 TTL 过短会产生资源复活，需保留到重放窗口结束或让永久业务 ID 拒绝过期意图。

若加入优惠券、积分、风控和配送 4 个参与者，不能让所有服务随意订阅所有失败事件并相互发布“失败失败”。定义单一判决权威、参与依赖、每条事件的 owner 和终态合约；用因果 ID 和事件版本检查循环。例如 A 每次收到 BUpdated 都写 AUpdated，无状态变化也发；B 又无条件反向发布，形成永不收敛回路。只有有效状态转换才发布新事实，重复事实返回原结果。

### 3.3 选择不是“中心化和去中心化谁更先进”

| 决策维度 | Orchestration | Choreography |
| --- | --- | --- |
| 控制流存放在哪里 | S42 状态机、明确待发命令和定时器 | 多个订阅处理器、每个服务本地状态及契约图 |
| 第四步新增风控 | 编排新增 CheckRisk 并变更流程版本，领域服务仍独立 | 改订阅关系/新事实，旧订阅者可能过早推进，需协调版本 |
| 资金不明、取消中 | 编排知道待查询操作和补偿清单 | 各参与方解决不明效果，Order 汇总 Closed 证据 |
| 故障位置 | 控制库、relay、执行器可能瓶颈，需要HA | broker、消费者、各 DB 仍是依赖；没有单一代码路径，复杂追踪 |
| 团队耦合 | 流程策略显式依赖参与者合约，不应集中领域规则 | 上游事件语义/时间、回放窗口和取消协议也是耦合 |

若需求只是 O42 CONFIRMED 后发送邮件、更新推荐画像、审计记录各自成功，不共同决定订单能否确认，则采用事件扇出（Fan-out）；邮件失败不能自动撤销订单，这组独立副作用不必组成 Saga。核心交易涉及付款不明、取消期限和人工审计，选择可持久编排，外围通知协同，是具体的混合方案。

编排不等于中央服务直接 UPDATE 每个业务库。若将 inventory 价格、库存条件、支付风控都搬进 orchestrator，参与团队每改一个字段都要改中央代码，形成新的分布式单体。按业务流程归属拆控制器；保持资源权威 API 的领域约束。

## 4. Timeout、Retry、Idempotency：网络不提供“没有发生”的证明

### 4.1 对外部副作用分清请求生命周期和真实结果

假定 Payment 服务调用提供方的自定义适配器契约（示意，不冒充厂商现成端点）：

| 方法 | 稳定业务 ID | 可确认的输出 |
| --- | --- | --- |
| authorize(P42, amount=6000, currency=EUR, key=Kauth) | Kauth = shop-A:S42:authorize:v1 | AUTHORIZED(A42,expiresAt) 或 DECLINED，或网络 UNKNOWN |
| capture(P42,A42,6000,key=Kcap) | Kcap = shop-A:S42:capture:v1 | CAPTURED(C42) 或明确失败，或 UNKNOWN |
| query(P42 或 providerOperationRef, opKind) | 原意图和动作 | 权威状态、金额、引用；NOT_FOUND 是否终定依契约 |
| void(A42,key=Kvoid) | Kvoid = shop-A:S42:void:v1 | VOIDED 或明确不可撤销，或 UNKNOWN |
| refund(C42,6000,key=Krefund) | Krefund = shop-A:S42:refund:cancel:v1 | REFUNDED(FR42) 或处理/明确失败/UNKNOWN |

同一 key + 同一参数返回原业务结果或进行同一意图的恢复。同 key 不同金额（6000->7000）必须报冲突，不接受重试修改业务意图。Key 可能有提供方作用域、保留时间、并发复用限制；不得凭本地数据库长期保留 key 推出远端也永久去重。产品不支持幂等/可查询时，额外对账或人工才能限制损失，不能许诺自动 exactly-once。

关键时序：t=2.000 Payment 本地写 operation PENDING，durable commit；t=2.100 发送授权；t=2.150 提供方写 A42 并 commit；t=6.100 本地 HTTP 超时，业务状态应 UNKNOWN；t=6.150 用户取消，Order 记录 CancelRequested。HTTP 超时只说明客户端没在期限内取得结果，TCP 断开/线程取消/任务超时不能回滚 A42。此时：

| 查到的结果 | 取消路径 | 仍愿继续的路径 |
| --- | --- | --- |
| AUTHORIZED(A42) | 撤销授权，不再捕获 | 验证 R42 未过期并 Allocate；过期则重新业务决策或撤销 |
| CAPTURED(C42) | 退款，而非尝试撤销授权 | 校验证据与订单 guard，继续确认 |
| DECLINED，且协议保证无后续成功 | 无该动作的补偿，释放已持资源 | 结束/替代付款需新业务授权 |
| NOT_FOUND 或 PENDING，不能保证无在途提交 | 保持取消等待，继续查或用提供方关闭能力 | 查询/按契约同 key 重试 |
| 查询返回 503 | 仍 UNKNOWN，进入退避和人工时限 | 同左 |

**错误方案**：t=6.100 超时就换 Kauth2 再授权。原 A42 与 A43 可能同存，持卡人额度冻结 EUR120；本地另一个 inbox/trace ID 不能覆盖提供方第二次效果。更糟的是本地先写“授权成功”再发送，若根本没有授权会虚构成功。正确顺序：先持久化意图，外部调用，持久化证据；中间失败用同一意图查询/幂等恢复；不得把远程调用包进数据库事务假设 ROLLBACK 撤销资金。

**更深边界：** 查询 NOT_FOUND 与操作请求同时在网络中，哪怕查询走主库也只说明在查询时未找到。若提供方提供原子 Cancel/Close-if-absent（对 P42/Kauth 建墓碑、保证以后不能新执行，或返回已存在动作结果），可以将未发生变成可证明终态；否则必须按提供方实际接收期限、操作状态及查询能力获得终定证据。此教学协议若缺乏这项保证，就让 CANCEL_REQUESTED/人工挂起，不把猜测当权威。取消后一般不再重发可能产生新业务效果的 authorize；仅查询或关闭。允许同 key 幂等重新调用的条件，不能代替取消后的业务许可。

### 4.2 本地幂等负责本地事务，不负责远端物理副作用

库存 operation 表的唯一约束 (tenant, operation_id) 与请求 hash、结果证据一同存储。处理 Release(R42) 的正确流程：

1. 开启事务，尝试插入 operation Krel，若冲突读取旧 hash、结果；相同请求返回原结果；不同请求拒绝。
2. 锁 R42 或条件更新只允许 HELD/ALLOCATED 且 owner 匹配且未发货，将状态改 RELEASED；当前已 RELEASED/EXPIRED 则无额度变化，返回实际状态；SHIPPED 则返回不允许。
3. 根据先前状态将 held 或 allocated 减 qty，available 加 qty，删除/更新相应预留关系（本例保留历史状态）。
4. 在同事务保存成功证据与 InventoryReleased outbox；提交后 ACK。

例如初始 3/2/0，Krel 第一次 -> 5/0/0；重复 Krel 返回原证据，仍 5/0/0。换一个 messageId 或 delivery attempt 不应变化；甚至另一个错误的新 release operation 若想释放同一个已 RELEASED 的 R42，也必须被资源状态挡住。用 UPDATE inventory SET available=available+2 不看 reservation 状态会在第二次变 7，违反守恒。一前一后同时处理到期和 release 也同理。对于已分配库存，释放只在 Order 取消决议且尚未允许发货时执行；不能拿老 drop 消息冲掉已履约资源。

与外部支付不同，Inventory 可以把所有本地效果与 operation record 一次 commit。Payment 的记录与提供方不在一库，它需要对方 key/query；不能把本地 UNIQUE 当作全链路 exactly-once。详见 [幂等键、去重表与一致性校验](05-幂等键、去重表与一致性校验.md) 的独立主题。

### 4.3 超时预算、重试、调度恢复：改变参数推导结果

Timeout 是一次等待上限；Deadline 是整个业务或恢复阶段不再接受新动作/需要升级的时间。T=0 距授权业务截止还有 12 秒，单次请求最多 4 秒，第一次重试前退避 3 秒，持久化与排队至少预留 1 秒（教学预算）。两次完整请求 + 间隔 4+3+4=11 秒，正好剩 1 秒；第三次即使零退避也不够。若第一次 1 秒返回可重试 503，则剩 11 秒；第二次最迟 t=8 结束，考虑退避和剩余预算再决定是否安排新尝试，而不是把 retryCount 当独立许可。

| 分类 | 示例 | 恢复 |
| --- | --- | --- |
| 参数、权限、明确业务拒绝 | INVALID_AMOUNT、租户权限失败、库存不足 | 拒绝或升级修复；不盲目自动重试 |
| 明确暂态 | 可证实尚未提交的数据库事务冲突；提供方明确可重试错误 | 原意图重试，退避+抖动、限并发、总时限 |
| 不确定 | 网络读取超时、503 但上游可能已提交 | 查询；仅在合约允许且仍有业务许可时同 key 安全重试 |
| 超出自动预算 | UNKNOWN 3 分钟，库存 TTL 已过 | 不发新正向动作，保持未决并对账/人工；补偿有独立预算 |

若 1000 个 Saga 同时失败，一律固定 3 秒后重试会造成同一波峰。指数退避基准 1,2,4,8 秒、封顶 8 秒，可在 [0,基准] 内随机选实际等待（Full Jitter）；每次按剩余 deadline 缩小，限制同时在途数。假设提供方恢复吞吐 50 次/s，1000 项至少需要 20 秒（不含其他流量、重试和延迟），10 秒业务窗口不可能全部完成。不要无限重试耗光所有 worker；为补偿/查询预留独立并发份额。

持久定时器记录 sagaId、stepId、generation、dueAt。worker 定时扫描（或工作流引擎调度）时事务内检查 step 状态与 generation，并更新下一触发时间/插入查询命令。若 t=7 的旧授权定时器在 t=8 被投递而 Saga 已在 CAPTURING，guard 不满足就结束，不能把 capture 标未知。重启后按持久 dueAt 扫描未处理 timer，不从当前时间重新开始全部 TTL。业务有效期由资源权威验证，不假设所有机器物理钟完全同步。

### 4.4 补偿事务、依赖图与 Pivot

补偿把本次操作的业务影响处置到可接受状态，不要求复原全部数据。比如预留后另一个用户又拿了 1 件，如果把库存快照恢复到最初 5，会抹去合法交易；只针对 R42 释放 2 件才对。发邮件不能“未发送”，只能更正；已发物理商品只能走退货等后续流程。

S42 在确认之前的已知事实组合：

| 已确认事实 | 必要恢复 | 结果证明 |
| --- | --- | --- |
| reserve 拒绝、无其他动作 | 无资源补偿 | 终定拒绝记录 |
| HELD、付款未发生/被拒且已终定 | Release(R42) | R42=RELEASED 或 EXPIRED（未分配） |
| HELD/ALLOCATED + AUTHORIZED | Void(A42)、Release(R42) | 支付授权终止证据 + 库存释放/合约无占用 |
| ALLOCATED + CAPTURED、尚未 CONFIRMED | Refund(C42,6000)、Release(R42) | 权威退款证据（提交请求不一定到账）+ 库存释放 |
| 已 CONFIRMED | 不接受原 Saga 自动取消；推进履约或按售后协议处理 | 新流程有独立证据 |
| 授权/扣款 UNKNOWN | 先解未知，禁止当作未发生 | 查询或权威关闭；必要时人工 |

补偿通常依赖先确认原动作是否成功。Void 与 Refund 是按真实支付状态二选一或在部分捕获合同下拆分；不要无条件同时发两者。对本例未确认订单，履约门禁确保不会发货，库存释放与付款退款互不依赖，可并行降低库存占用，但客户资金责任仍未解决，因此 O42 只能 CANCEL_REQUESTED。若业务规定必须先撤销资金方可释放某份稀缺权益，则加入依赖边，不能机械逆序。

~~~text
resolve capture/authorize final state
              |
              +--> VOID(A42) 或 REFUND(C42) --> payment_closed
cancel decision seals order (no confirm / shipment)
              |
              +--> close/release R42 ----------> inventory_closed
payment_closed & inventory_closed & no unresolved forward effect
              |
              +--> COMPENSATED / Order.CANCELLED
~~~

故障推演：t=10 发 Refund(Krefund)，提供方实际退款成功，t=11 响应断线；t=12 Release 返回成功。若协调者仅看退款调用异常，换 Krefund2 再退款可能多退或遭拒。应保存退款 UNKNOWN，查询同一 refund intent，重试按原 key 合约；若只能查到 REQUESTED 而处理尚未完成，不报告资金已退到卡上。待两个闭合证据齐备，CAS 进入 COMPENSATED。失败超出期限则进入 MANUAL_REVIEW，记录还欠付款闭合，不能让已释放库存的成功掩盖资金问题。

Pivot（不可逆转折点）是流程中从可取消补偿转入业务必须向前完成的点。此处 CONFIRMED 持久提交就是原订单 Saga 承诺边界；配送交接是更强的物理不可逆点。尽量把不可逆动作后置并让后续可重复完成。例如确认后发货服务返回 503，优先同 F42 按策略重试；持续失败升级而非盲目重置订单。Pivot 后的“retryable”是设计目标，并非数学保证永久故障必成功。退款或退货另有业务约束与费用。

## 5. Versioned Workflow：运行中的实例不是一段随时重启的代码

### 5.1 区分流程版本、状态版本、消息 Schema 与操作 ID

t0 启动 S42 绑定 workflow_version=1，停在 AUTHORIZING（A42 也许已授权），t1 新部署 v2 加入 CheckRisk，改变顺序为 Reserve -> CheckRisk -> Authorize -> Allocate -> Capture -> Confirm。错误实现从当前代码第一步重新跑所有 PENDING 实例；会再次 Reserve、甚至用新 key 再授权。仅改消息 schemaVersion=2 不代表旧流程可以按新顺序执行。

| 版本 | 所属对象 | 示例 |
| --- | --- | --- |
| workflow_version | Saga 逻辑定义 | v1 已开始的 S42 继续 v1；新 S43 用 v2 |
| state version | 同一个 S42 状态的并发版本 | v7->v8 不是工作流升级，是 CAS |
| schemaVersion | 命令/事件协议结构 | 新增可选 riskRef 兼容老消息；必填字段需协商 |
| operationId | 一次实际副作用意图 | v1 authorize 已发不能因为代码 v2 就换 key；迁移保留 |

可选方案：
- **Drain**：旧实例继续旧 reducer、处理器、定时器及补偿逻辑，新实例走 v2。代价是至少同时维护两套兼容路径直到旧实例/重放期结束。若 v1 仍存在高风险缺陷，不能无脑继续，需受控拦截。
- **显式迁移**：仅有可证明映射的状态允许转换。例如 S42 RESERVING 且 Reserve 已成功、未发 Authorize，v2 可从 RISK_CHECK 开始；若 Authorize 已发且 UNKNOWN，不能迁移为“未授权”，先解决未知或迁到具有等价状态与恢复语义的版本。迁移事务 CAS 旧版本/状态版本，复制已有证据，保留原 operation ID，更新新 step 与 timer generation 的原子关系。迁移期间暂停发新版命令直到旧在途动作得到处置。
- **Rollback**：不能只回退容器。旧二进制如果不认识 RISK_CHECK，可能把它误当初始状态或失败；保留兼容读/处理器、将新入口流量改回 v1，新版已开始的实例仍按对应版本完成。数据库采用兼容扩展/回填/收缩，不能立即删旧事实字段。

验证矩阵至少包含：v1 卡在 PAYMENT_UNKNOWN -> 部署 v2 -> 老授权事件到达；v1 补偿中 -> 切回旧版本 -> Refund 重投；v2 新实例 -> 回滚入口 -> RISK_CHECK 仍可执行；旧 timer 迟到不触发新步骤。每一种要断言已产生的操作次数、状态 guard、终态证据和版本可读性。

### 5.2 引擎实例：AWS Step Functions 标准工作流的机制和限度

以下使用 AWS Step Functions 文档当前可用的 Standard workflow、Amazon States Language (ASL) JSONPath 版本模式，说明真实配置语义；未创建云资源、未运行以下命令/API，ARN 为教学占位（假设版本、别名、函数已由 IaC 发布）。本节不要求依赖云产品完成前述协议。

例如已发布 OrderSaga 不可变版本 3 和 4，别名 PROD 将入口流量切换到版本 4。StartExecution 指定版本 ARN：

~~~bash
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:eu-west-1:123456789012:stateMachine:OrderSaga:3 \
  --name shop-A-S42 \
  --input '{"sagaId":"S42","tenantId":"shop-A","orderId":"O42","workflowVersion":1}'
~~~

版本号 3 是引擎定义快照，不要求等同业务 workflowVersion=1。也可通过 :PROD 入口选择已配置的版本，执行在启动时关联版本；将别名改向 4 不会把已经开始的 S42 自行搬成另一个工作流。未限定 ARN 使用启动时最新 revision，且不关联某个已发布 version；审计/可复现性需要明确版本。DescribeExecution 可查询 Standard 执行的状态、输入输出（注意敏感数据和权限）与相关版本 ARN；不能只依据执行 ARN 推定资金状态。

StartExecution 的 Standard 幂等范围：同一状态机、name 和 input 与仍运行中的执行相同时，可取回相同启动响应；已关闭或输入不同会出现 ExecutionAlreadyExists；名字可按文档在关闭后 90 天复用。Express 的该 API 不具同样幂等保证。这是**引擎执行启动**语义，不是业务付款幂等，更不保证所有 Task 副作用一次。不能用新的执行名把失败重放为新付款意图。

示意 ASL 的一个 Task 状态（不是完整状态机；需要定义 ClassifyAuth、ResolveAuth 和已部署 Lambda，未执行验证）。假设 Lambda 将明确业务拒绝作为结构化正常返回，由 Choice 状态分类；只有已证明安全的暂态异常才以自定义 TransientSafe 抛出。超时进入查询，而非自动退款。

~~~json
{
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke",
  "Parameters": {
    "FunctionName": "arn:aws:lambda:eu-west-1:123456789012:function:payment-adapter:3",
    "Payload.$": "$"
  },
  "TimeoutSeconds": 4,
  "Retry": [
    {
      "ErrorEquals": ["TransientSafe"],
      "IntervalSeconds": 3,
      "MaxAttempts": 1,
      "BackoffRate": 2.0,
      "JitterStrategy": "FULL"
    }
  ],
  "ResultPath": "$.authResult",
  "Catch": [
    {
      "ErrorEquals": ["States.Timeout"],
      "ResultPath": "$.authError",
      "Next": "ResolveAuth"
    },
    {
      "ErrorEquals": ["States.ALL"],
      "ResultPath": "$.authError",
      "Next": "ResolveAuth"
    }
  ],
  "Next": "ClassifyAuth"
}
~~~

- 输入必须已有 Kauth 等固定 ID 和 deadline（上例仅是启动输入，前序步骤应补足）；payload 沿用原意图，函数端验证授权/期限。Task 成功返回的 Lambda integration 输出有 Payload 等包装，ClassifyAuth 需要检查 $.authResult.Payload 的业务结果。
- TimeoutSeconds=4 只控制任务等待；不证明 Lambda 或下游支付未生效。TransientSafe 的 MaxAttempts=1 表示初次失败后最多一次重试，总调用至多 2 次；首次间隔上限 3 秒，FULL jitter 随机化。状态机整体超时、排队和应用业务 deadline 不是靠此段自动满足。Catch 将错误保存到指定路径，原输入不会被错误覆盖；States.ALL 也不是所有终止错误都可捕获（如 States.Runtime）。顶层执行超时/中止还需外部恢复。
- 工作流定义版本固定不代表所有调用目标版本固定：若 Resource 调用可变 Lambda 别名，旧流程也可能调用新函数；示例显式函数版本 :3，并要求消息和下游服务治理兼容。引擎提供持久执行历史、重试调度和查询，仍需要资源端幂等和补偿证据。不要把引擎状态 SUCCEEDED 当作外部退款到账。

自建 DB reducer 优点是与 Order CAS/Outbox 同事务很直接；缺点是自己维护 timer、分区、恢复、审计和迁移。引擎适合长时间等待/审批、高复杂度、多种调用，但新增平台依赖、SDK/IAM、运维或按转移计费，且引擎与业务数据库之间仍有跨资源边界。评估每订单实际状态转移和恢复预算，不能用产品名称替代上述不变量。

## 6. 生产中的恢复责任、对账、安全与容量

### 6.1 对账不是总数相等，而是逐业务键、证据与修复闭环

假设现在 t=600 秒，正常传播缓冲 30 秒，SLO 99% 的订单在 60 秒内达到确认或真实取消（虚构目标，不是实测）。从协调 DB 找到以下订单，根据 O42->R42/P42/C42 映射查询 **权威** 服务状态，不以缓存/搜索索引为准。对账批次必须有游标、限速和操作审计，按 tenant 切分。

| Saga / 年龄 / 局部记录 | 权威证据 | 修复动作 |
| --- | --- | --- |
| S42 PAYMENT_UNKNOWN 500s | P42 AUTHORIZED(A42)，R42 EXPIRED | 记录授权事实；因不可分配进入取消，Void 同一 Kvoid，等闭合 |
| S43 COMPENSATING 200s | R43 RELEASED；C43 refund FR43 已成功 | 重建原退款证据，CAS 汇总补偿，可取消；不再创建退款 |
| S44 CONFIRMED 120s | R44 ALLOCATED，C44 CAPTURED，F44 不存在 | 校对 outbox F44，重发同一履约意图，不回滚确认 |
| S45 CANCELLED 300s | P45 CAPTURED（账目无退款） | 严重不一致；冻结/升级新的补偿责任、通知资金负责人，核验并执行原范围退款；保留历史决议和差异 |
| S46 CAPTURING 2s | 权威捕获成功，本地未更新 | 在传播缓冲内先按既定消费/查询恢复；不要马上双重修复 |

示意扫描查询（PostgreSQL SQL；未运行）：索引可为 (phase, next_retry_at) 或针对未决状态的部分索引；用 keyset 游标批量读，重试不改原业务意图。截止时间只用权威数据库时钟刻度。人工与扫描器也必须走同一 reducer/command CAS，避免两个修复任务分别退款。

~~~sql
SELECT tenant_id, saga_id, phase, version
FROM saga
WHERE phase IN ('AUTHORIZING','CAPTURING','COMPENSATING','MANUAL_REVIEW')
  AND next_retry_at <= CURRENT_TIMESTAMP
ORDER BY next_retry_at, saga_id
LIMIT 100;
~~~

该查询只是候选，不取得排他执行权；多个扫描器可能读到同一行，必须 claim/CAS，实际分片或 SKIP LOCKED 可用于调度本地行，不能持锁执行远端 I/O。也要做反向查询（远端退款/捕获日志有 P45 但本地已终态或投影缺失），仅扫描非终态会漏掉孤儿效果。

人工介入（Manual Intervention）应保留谁、何时、理由、权威证据、原 step/operation、当前版本、申请/审批、执行结果和待办期限。运维 UI 示例：operator 查询 S45，发 POST /ops/sagas/S45/actions/refund（教学接口），携带 expectedVersion=19、C45、amountMinor、idempotencyKey 和审批票据。服务端从权威记录校验金额/归属、批准范围及当前状态，CAS 创建一次补偿责任并投递正常命令；若 v19 已变化返回 409，让操作员重新查看。不能让 UI 直接 UPDATE status='SUCCESS' 或无审核重发任意付款。日志只留脱敏引用、错误分类和金额币种（按合法需要），不写完整支付凭证、原始 Token 等。验签 webhook、校验 event source 与 tenant；用户可提交 orderId 不能据此获得跨租户退款权限。

### 6.2 衡量的是完成和积压，不是“协调者活着”

| 指标 | 初始示例和解释 |
| --- | --- |
| 入口 acceptance latency / rate | 100ms 内受理不等于履约完成；单独看完成分位数 |
| end-to-end resolution time | accepted_at -> CONFIRMED 或真正 CANCELLED；未终态也要计年龄，不只统计完成者 |
| per-phase age / stuck count | 300 个 PAYMENT_UNKNOWN 超过 60 s，而 Saga HTTP 健康，表示业务故障 |
| compensation backlog / oldest | 退款成功率高但 1 个卡 2 天也应告警；监控待退款金额和币种 |
| retry / conflict / relay lag | 分辨业务拒绝、超时未知、CAS 冲突、未发布命令、消费堆积 |
| reconciliation discrepancy | 按意图检测 orphan 捕获或未释放预留；统计修复与人工关闭证据 |

容量推演（不是性能基准）：稳态每秒 80 新 Saga，平均闭环耗时 20 秒（包含恢复），根据 Little's Law 预期约 1600 活跃实例。假如网关 IP 故障导致 80/s 已受理持续 120s，新增 9600 待处理；恢复能力 100/s，而继续接入 80/s，净消化 20/s，理论需 480s 消化积压（无额外重试和瓶颈）。若恢复能力降为 80/s，积压不会降低。将所有重试挤进同一 worker 队列，会让新订单、查询和补偿互相阻塞；为补偿/到期释放预留处理配额，否则库存可能被大量僵尸预留占住。入口限流/暂停受理、优先关闭旧资金责任，具体阈值按 SLO 和资源权威容量设定。

存储也可估算：假设每 Saga 10 条持久 step/event/意图、平均 1 KiB 原始记录，80/s 即 800 KiB/s，24 小时约 65.9 GiB 未压缩逻辑数据（不含索引/WAL/复制/消息体实际差异）。不能只保留最后 status；但也不能无限把全量 payload 写热表。归档完成实例、保留永久订单/资金引用和足够去重/关闭窗，按合规期限删除敏感数据。若业务重放窗口 30 天，7 天删除全部幂等记录是不安全的，需更长期权威唯一约束或终态门禁。跨租户分片避免全局一行锁；热点同一 SKU 则仍由库存自己的权威序列化，不能靠增加协调者副本消除热点。

### 6.3 场景选型得出可实施结论

- **同服务同库强约束**：优先一笔本地事务。跨库拆分之前先证明组织和数据边界收益大于 Saga 的中间态、运营和补偿成本。
- **跨服务长流程可接受 pending**：S42 这样的资金/库存/取消流程选择持久编排、同意图重试、局部不变量和对账；初期不一定需额外引擎，先满足状态机恢复机制。流程大量人工等待、版本和调度复杂时比较成熟引擎。
- **独立扇出**：订单确认后通知、审计、分析各自订阅事实，失败不决定原订单终态，适合协同。不要为此引入中心协调服务和无意义补偿。
- **强制即时全局原子约束、资源无法补偿**：Saga 不合适。重新建模单一权威，或者在参与方支持时评估原子提交协议。外部不支持可查询、幂等也不支持封闭，则把无法自动恢复的责任明确暴露，不能对用户承诺无损自动回滚。


<!-- 以下原文仅为待重写工作稿 -->
## 13. 面试完整回答与追问

### 13.1 Saga 和普通远程调用链有什么区别？

回答：“Saga 是有持久状态、恢复责任和补偿策略的跨服务业务流程，不是简单按顺序调用三个接口。每步本地提交，未知结果可查询，重复可幂等处理，失败后按状态选择重试、补偿、向前恢复或人工。它允许中间可见状态，因此还需在资源权威维护不变量。”

追问：协调者重启怎么办？从持久步骤、结果、待发意图和定时器恢复，不从头重做全部副作用；重复触发依状态版本与操作幂等处理。

### 13.2 编排和事件协同怎么选？

回答：“简单独立扇出适合事件协同，减少集中流程依赖；步骤较多、超时补偿复杂、需要审计的关键流程通常编排更可控。编排只管理进度，领域规则仍在参与服务；协同也需全局关联和终态责任。我会按恢复复杂度、团队归属和运维成本选择或混合。”

追问：协同是不是完全无耦合？不是，仍耦合事件语义、时序和前置事实，服务多时反而容易出现隐含路径和循环。

### 13.3 补偿能否恢复到最初状态？

回答：“不能普遍保证。补偿是业务动作，退款不删除历史扣款，邮件只能更正，其他流程也可能改过资源。恢复应针对本次预留或付款的稳定标识，按状态执行，避免覆盖并发合法更新；补偿本身也要持久、幂等和对账。”

追问：一定逆序吗？不一定，按业务依赖和风险决定，独立步骤可以并行，但不能破坏资源约束。

### 13.4 付款超时、用户又取消怎么处理？

回答：“记录取消意图并保持付款未知，查询同一付款意图；若已授权，按规则撤销，若已捕获则走退款，若确定未发生则无需伪造补偿。迟到结果必须和当前状态协调，不能因 Saga 标终态就丢弃真实资金成功。”

追问：能否换键重新付款？不应，这可能创建第二个业务意图并重复扣款，重试应沿用原键或先查权威结果。

### 13.5 怎样升级正在运行的 Saga？

回答：“启动时绑定流程版本，旧实例按旧规则完成或执行经过验证的迁移。迁移需要核对已发生动作、待发命令和定时器，新部署及回滚都要读得懂存量状态。测试挂起、补偿、升级和迟到消息，不能只测试新实例成功路径。”

追问：仅改事件 Schema 版本够吗？不够，数据结构兼容不等于流程步骤和副作用语义兼容，两类版本要分别管理。

## 14. 扫雷自测与完整答案

1. **Saga 能否自动提供全局隔离？** 不能，中间提交可见，需预留、语义状态及权威原子约束防止非法并发。
2. **库存明确不足要释放库存吗？** 不应释放不存在的预留，先确认实际结果，补偿针对已发生效果。
3. **付款授权与扣款能否用相同补偿？** 不能假定，授权通常撤销、已捕获可能退款，具体依真实支付协议。
4. **两个协调者都收到成功结果怎么办？** 用消息去重、状态版本条件及同事务下一动作意图，只允许合法推进，参与者仍幂等。
5. **定时器超时是否证明远程动作停止？** 不证明，它只结束等待，结果可能迟到，应查询并协调未知状态。
6. **补偿调用返回前断线怎么办？** 结果可能已成功，查询同一补偿意图并安全重试，不能直接创建新退款。
7. **先读状态再无条件写安全吗？** 不安全，并发可能已改变状态，需要原子条件检查与更新。
8. **已终态 Saga 的迟到付款成功能否丢弃？** 不能无条件丢弃，需要退款或人工等收尾责任，终态不抹去在途效果。
9. **12秒预算、两次4秒调用和3秒退避还剩多少？** 理论剩1秒，还要覆盖本地开销，不能无条件第三次尝试。
10. **旧实例升级后能否按新流程从头执行？** 不能，已发生副作用会重复，应绑定版本或安全迁移。
11. **Trace ID 能否用作付款幂等键？** 不宜，它用于观测且可能随尝试变化，应使用稳定业务意图 ID。
12. **补偿队列变空能否证明业务恢复？** 不能，可能误确认或删除，需权威结果、状态与对账共同证明。

## 15. 速记、一手来源与验证边界

- Saga 是本地事务、持久状态、恢复责任与业务补偿，非跨库技术回滚。
- 编排控制流程，参与者拥有领域；协同隐藏部分直接调用，也保留契约依赖。
- 成功、拒绝、未知分开，超时不抹去副作用，迟到结果仍需责任。
- 每步与补偿稳定幂等，状态转换与待发意图协调提交。
- 预留与语义锁管理中间态，不能用补偿替代强不变量。
- 流程版本、人工介入、对账和故障实验属于实现本身。

一手资料于 2026-12-09 核验：[AWS Saga Orchestration](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)、[Microsoft Saga Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)、[Microsoft Compensating Transaction](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction)。资料用于核验编排/协同、幂等、隔离及补偿恢复边界，不把示例云产品或文档中的概括当作所有数据库和工作流引擎的保证。具体引擎的持久执行、版本升级、消息与重试 API 需按部署版本另行核验，本文未依赖某一引擎默认值。

所有案例与预算为虚构教学设计。已静态核对原知识点全部覆盖、所有正文自足性、12秒预算算术、状态与迟到补偿语义、Markdown标题表格链接和重复内容；未运行流程引擎、代码、支付或故障实验，不将设计示例视为生产验证。
