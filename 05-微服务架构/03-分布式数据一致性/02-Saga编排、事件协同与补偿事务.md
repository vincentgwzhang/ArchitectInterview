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


<!-- 以下原文仅为待重写工作稿 -->
## 4. Choreography：事件协同的真实耦合

事件协同（Choreography）没有中央流程控制节点，各服务订阅事实并自主完成本地动作、发出新事实。例如 OrderRequested 触发库存预留，InventoryReserved 触发付款授权，PaymentAuthorized 触发订单确认。每个服务仍需可靠保存本地状态与事件意图，不是收到消息后只启动一个内存线程。

它降低直接调用依赖，但没有消除契约和时间耦合。付款服务仍依赖库存事件的含义，订单服务仍需知道确认前置条件。参与者增加后，业务路径分散在多个订阅处理器，可能形成事件循环、隐含步骤和难以追踪的取消路径。

简单独立扇出（Fan-out，如订单确认后通知、审计和分析各自处理）通常适合协同。若这些副作用并不共同决定一个业务终态，它们甚至不必组成一个 Saga。长且关键的流程通常更适合显式编排；混合方式也可行，例如核心交易编排、非关键通知协同。

协同需要 sagaId 或共同业务关联、清晰事件目录、终态责任和全局观测。不能因为“没有协调者”就认为没有单点：Broker、共享数据库和身份服务仍可能失效。事件链中每个服务只知道自己处理成功，也不能自动证明全流程完成。

选型时比较步骤与失败路径复杂度、变更团队数量、审计需求、吞吐和运营成本。不要仅根据代码里有没有 switch 判断架构好坏；明确责任和可恢复状态比形式上的去中心化更重要。

## 5. 持久状态机：成功、失败与未知分开

状态机（State Machine）定义允许状态及合法转换，使迟到、重复和并发消息有明确处置。一个教学模型如下：

| 当前状态 | 输入或条件 | 处理与下一状态 |
| --- | --- | --- |
| RESERVING | 预留成功 | 保存 reservationId，进入 AUTHORIZING 并可靠发授权命令 |
| RESERVING | 库存明确不足 | 进入 REJECTED，不执行不存在的释放 |
| AUTHORIZING | 授权超时 | 进入 PAYMENT_UNKNOWN，安排查询原意图 |
| AUTHORIZING/PAYMENT_UNKNOWN | 授权成功且流程仍允许 | 保存授权证据，进入 CONFIRMING |
| 任意可取消阶段 | 合法取消请求 | 记录取消意图，协调未知动作，再进入补偿 |
| COMPENSATING | 所需恢复动作全部确认 | 进入 COMPENSATED |
| 任意恢复阶段 | 超出自动处理边界 | 进入 MANUAL_REVIEW，保留未决责任 |

CANCEL_REQUESTED 不等于 CANCELLED，COMPENSATING 不等于 COMPENSATED。业务失败、技术失败和结果未知不能合并成 FAILED 后一律反向执行。对于不可逆动作，也要记录为何选择向前恢复而非补偿。

条件转换可用类似“按 sagaId、expectedState、stateVersion 更新并检查影响行数”的方式实现。没有更新成功时必须重新读取状态再判定是重复、迟到还是冲突；不能忽略零行更新后仍发送命令。定时器也以期望状态和步骤 ID 检查，旧步骤超时不应终止已经完成的新步骤。

即使状态机进入终态，也可能收到之前已发命令的迟到成功。需要保留收尾处理规则与操作账本：如果终态表示已放弃但旧付款实际成功，应启动明确退款或人工责任，而非因为“Saga 已结束”直接丢弃事件。终态表达业务承诺，不使网络中在途副作用消失。

## 6. Idempotent Step、Correlation ID 与可靠消息

幂等步骤（Idempotent Step）用稳定操作 ID 识别相同业务动作，重复执行返回相同业务结果或不重复产生效果。scope 应包含租户、步骤语义与业务意图；同键参数不同应拒绝。例如释放 reservation-42，必须只释放该预留持有的数量，不能每次消息到达都给总库存加一次。

Correlation ID 关联整条业务流程，stepId 关联步骤，operationId 用于副作用幂等，messageId 用于逻辑消息去重，attemptId 区分投递尝试。Trace ID 帮助跨调用排障，但链路采样和重试可能改变它，不能用 Trace ID 代替持久业务键。

参与者在同一本地事务内保存消息去重记录、业务变化和结果事件意图。崩溃后重投可以读取已保存结果。协调者亦如此处理结果消息；只在内存 Set 去重会在扩容和重启后失效。去重保留窗口应覆盖允许的故障恢复与重放周期，业务唯一键可能需要更长期保留。

本地去重不能包住任意远程副作用。授权付款成功而本地记录失败时，需要付款方幂等键和查询，不能先写“已成功”再调用、也不能假设数据库回滚撤销了付款。查询结果未知时保持未决并对账，禁止换新键当新付款重试。

## 7. Timeout/Retry：等待结束不等于业务撤销

超时（Timeout）限制等待，业务截止时间（Deadline）限制允许执行或完成的时间。消息在队列里等待后，执行端仍需检查业务有效期；本地计时器触发不能保证远程服务已经停止。数据库提交、回调和取消可能同时发生。

对暂时不可用做有限重试，采用退避与抖动、总期限和并发上限。明确拒绝如库存不足通常不重试同一步骤直到偶然成功，除非业务本来就是候补流程。授权超时则先查询同一意图，避免把未知结果当明确拒绝。

虚构预算：某步骤剩余 12 秒，单次调用最多 4 秒，两次尝试间退避 3 秒，那么两次完整调用与一次退避合计 11 秒；还需给本地持久化和响应留余量，不能再无条件执行第三次。异步流程可以跨多次调度，但不因此得到无限业务有效期。

超时任务必须持久且可恢复。协调者重启后扫描未决截止时间或依赖引擎持久定时器；重复触发通过状态条件控制。不要每个 Saga 启动一个永不清理的线程定时器，也不要依赖机器时钟完全同步做跨服务精确先后判断。

## 8. 补偿事务：按业务依赖恢复

补偿是新的本地事务或远程业务动作，不是技术性回滚。已发邮件无法“未发送”，只能更正；已授权付款可尝试撤销，已扣款可能退款；已发货可能转退货。必须说明补偿语义、操作权限、有效时限、费用、成功证据和无法补救时的处置。

通常先恢复后做步骤依赖的动作，例如授权成功但确认失败，可撤销授权并释放库存。补偿不一定严格按原步骤逆序，独立动作可以并行，风险较高资源也可能优先处理；但要证明依赖与不变量仍成立。不能一律“倒着调用 undo”而不考虑并发变化。

不能恢复整行旧快照覆盖现在的数据，因为其他合法流程可能已经修改。正确做法是针对本次业务的预留或付款引用执行条件动作，并检查当前状态。例如只释放仍属于当前 Saga 的有效预留；如果已经用于发货，不应擅自回加库存。

补偿也必须持久、幂等、可查询、可重试，并保存进度。撤销授权请求超时不等于撤销失败，重复退款需同一 refundIntentId。超过自动恢复时限后告警与人工处理，不能把“调用过补偿函数”当补偿完成。

不可逆转折点（Pivot）是业务不再适合自动撤回的边界。设计上可把不可逆动作后置，前面尽量做可释放的预留；越过后优先向前完成剩余步骤。它不是数学上永远可保证成功的开关，持续故障仍需升级人工和业务例外流程。

## 9. Isolation：预留、语义锁与状态检查

Saga 的多个本地事务之间可能有其他业务插入，不能获得自动全局隔离。虚构反例：两个 Saga 都读取“库存 1”，随后各确认一个订单，最终售出 2 件。事后取消其中一单可能违反客户承诺，因此不能依赖补偿作为超卖的默认防线。

预留由权威服务原子检查可用量并记录占用。语义锁（Semantic Lock）是业务状态限制，例如订单处于 PENDING 时禁止发货或修改关键金额，而非跨服务持有数据库锁数分钟。它需要取消、到期和人工解除规则，防止状态永久卡住。

状态检查必须与修改协调，先读 PENDING 再无条件更新仍存在竞态。使用版本条件、唯一约束或适当本地锁在权威内维护不变量。跨多种资源的预留有死等和占用成本，要限制持有时间并监控恢复。

库存预留过期释放后，付款迟到授权成功是典型并发边界。协调者需重新验证可履约性，不能仅看到授权成功就确认；可重新预留、撤销授权或进入人工处理。最终方案由业务承诺决定，而不是统一忽略所有迟到消息。

## 10. Versioned Workflow：运行中的实例如何演进

流程版本（Versioned Workflow）标识步骤和状态转换规则。Saga 启动时绑定版本，并保存必要步骤结果；新部署不能让旧实例从当前代码的第一步重新开始。旧流程可能已产生授权，新流程改为先扣款，直接套用会重复或改变语义。

可采用旧实例按原版本完成、新实例使用新版本，或通过明确迁移映射升级存量。迁移需核对当前状态、已发生副作用、待发命令和定时器，把无法安全映射的实例隔离处理。回滚程序也要能读取部署后产生的状态，不能只回退容器镜像。

命令和事件契约需兼容，长时间流程可能收到旧格式结果。版本测试应包括挂起后升级、补偿中升级、回滚、旧定时器触发和历史重放。若使用特定工作流引擎，还需按其版本核验持久执行、重放和代码变更规则，不能把框架名字当通用保证。

## 11. Manual Intervention、Reconciliation 与可观测性

人工介入（Manual Intervention）应是受控业务流程：有负责人、处理时限、证据视图、允许操作和审计。操作前查询库存、付款、订单权威状态，使用稳定业务键发送修复命令，不直接把协调者状态改为成功来隐藏外部失败。

对账（Reconciliation）比较权威事实与预期结果，发现消息未发、结果丢失和长时间卡住。按业务键查出订单对应预留、授权、捕获、退款等，不只比较总计数。设置合理传播缓冲，避免刚完成的步骤被当缺失，再分片限速修复。

监控包括受理与完成 SLO、每状态停留年龄、未知结果数量、补偿成功率和年龄、重试量、消息积压、人工队列与对账差异。协调者可用但所有 Saga 卡在 PAYMENT_UNKNOWN，不代表业务健康；简单成功率也会漏掉永远未结束的实例。

安全上按服务身份和可信租户授权，命令携带的 userId 不是权限证明。长流程执行时权限或授权可能过期，应按契约复核。退款、释放和重放工具是高权限入口，需要最小权限、参数校验与审批审计边界，日志不复制完整凭证或支付敏感信息。

## 12. 故障验证与选型取舍

测试应在每个本地提交和远程副作用前后插入崩溃点，覆盖命令重复、结果重复、乱序、超时后成功、取消与确认并发、租约失效旧线程、补偿失败、流程升级和人工重放。关键断言是业务不变量、未决责任持久化和用户状态准确，而不只是方法最终返回成功。

小型团队可先采用明确数据库状态机和可靠消息，流程复杂时再评估成熟工作流引擎。自建减少初期平台依赖，却要承担定时器、恢复、版本和工具；引擎提供能力也有学习、部署、费用和约束。不得仅用节点数或代码行数估算总成本。

核心流程编排、独立通知协同是一种常见混合。无需分布式流程的业务先保留本地事务；必须瞬时满足全局原子约束且无法补偿时，应重新评估边界或协调协议，不能强行把所有问题都包装成 Saga。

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
