# 01. 同步 REST/gRPC 与异步消息的选择

> 学完本章应能根据业务依赖画出调用与状态时序，解释 HTTP 与 gRPC 的实际交互、推演超时与重试、计算消息积压，并设计一个受理和完成分离的业务契约。以下订单、库存、支付及数字均为虚构教学例子，不是生产测量数据。

## 1. 先选择协作语义，而不是协议

### 1.1 三个独立维度

同步通信（Synchronous Communication）：A 在继续某个业务步骤前必须取得 B 的结果。异步消息（Asynchronous Messaging）：A 将工作或事实转交给可独立运行的消费者，不以消费者完成作为 A 本次返回的条件。时间耦合（Temporal Coupling）指业务双方是否必须在同一时间可用。非阻塞（Non-blocking）则是执行线程在等待期间是否能做其他事。

| 方式 | A 发出什么 | A 等什么 | B 暂时不可用时 |
| --- | --- | --- | --- |
| 阻塞 HTTP 客户端查询库存 | 查询 | 权威库存响应 | 不能完成此次查询；等待或失败 |
| HTTP Async client/Future | 同一查询 | Future 中的库存结果 | 仍无法完成该业务步骤，只是线程可做其他事 |
| HTTP POST 启动后台任务 | 受理命令 | 任务 ID 和受理状态 | 若 B 是后台工人且任务已持久保存，可暂时受理 |
| 消息队列发送命令 | 消息 | 可选择等待 Broker 接收确认 | 若 Broker 可用且有容量，消费者离线也能接收 |
| 消息请求-应答 | 请求、关联 ID | 回复消息 | 若仍需要在 200ms 内收到回复，则和同步 RPC 一样依赖 B |

REST（Representational State Transfer）是面向资源与统一接口等约束的架构风格；gRPC 是带接口定义与客户端桩的 RPC 框架；消息是一类交互方式。它们不在同一分类轴上：HTTP 能承载异步任务，gRPC 能使用非阻塞客户端，消息能实现同步请求-应答。不能把「HTTP+JSON」自动等同完整 REST。

具体例：订单 O1 含 SKU-A 两件。库存 B 此刻剩 3 件；A 要求只有预留成功才能返回 CONFIRMED。

~~~text
同步：A -> B Reserve(O1,A,2) -> B 原子扣减 3→1 -> Reserve OK -> A 返回 CONFIRMED
异步：A -> 持久化 O1=PENDING + 待执行命令 -> A 返回 ACCEPTED
                    后台 B 稍后 Reserve -> 3→1 -> O1=CONFIRMED
~~~

若 B 停机 20 秒，而用户等待上限 800ms：

- 第一种不能在 800ms 内确认库存；返回超时/暂不可用或明确未决状态，不能用默认“成功”代替。
- 第二种在持久任务容量、业务允许等待、安全校验等前提满足时仍可在 800ms 内受理；恢复后竞争库存。若这 20 秒里其他订单先合法占用 2 件，O1 可能被拒绝，受理承诺仍成立。

查询（Query）取得事实，命令（Command）请求权威服务改变状态，事实事件（Event）记录已发生的事。例如 GetStock 返回 3 不是 Reserve 已成功；读取之后库存可能变化，最终必须由库存所有者原子判定。事件名 OrderConfirmed 必须在实际确认后发布。

### 1.2 同步依赖怎样消耗容量

假设稳定到达率 200 req/s，每次请求需要占用一个下游并发许可直到响应；正常等待 50ms，故障时变成 2s。Little's Law（稳态平均在途量 L=λW）给出：正常约 10 个在途；若仍维持 200/s 的完成率、每个占 2s，则约需 400 个。只有 100 个许可时，若每个持续占 2s，理想上限约 50/s；开放式输入若仍为 200/s，排队每秒净增约 150 个。这里忽略调度、重试和其他资源，不能把估算当压测。

| 方案 | 故障时效果 | 不能解决什么 |
| --- | --- | --- |
| Future/响应式非阻塞 | 等待期间不必为每个 RPC 独占业务线程 | 在途请求对象、连接、缓冲、并发许可和业务依赖仍存在 |
| 并发上限 100，队列上限 50 | 至多 150 个请求处于这两类状态，满时快速拒绝 | 不会自动修复慢依赖 |
| 支付、库存各自独立许可池 | 支付排满不会直接抢占库存池（隔舱 Bulkhead） | 同一订单仍可能必须等待支付 |
| 熔断（Circuit Breaker） | 连续失败触发暂时停止请求，允许探测恢复 | 不会把未知支付变成失败或成功 |
| 异步接单 | 用户等待与后台耗时分离；积压可观察 | 稳态输入超过消费率仍会爆满 |

串行库存 80ms、支付 120ms、通知 300ms，加本地开销 30ms，理想路径为 530ms；若通知只需在订单完成后 30s 内送达，持久转交后可移出用户关键路径（假设转交已包含在 30ms 内），变为 230ms。库存与支付若有因果依赖不能盲目并行，否则可能出现已扣款无库存。独立只读查询可以并行，耗时约为较慢分支加汇合开销；并行不等于请求数或资源用量减少。

**追问：同步成功是否意味着强一致？** 不是。库存本地提交 OK 后订单服务可在写本地数据库前崩溃；支付也有独立状态。RPC 返回是对该 RPC 所定义范围的承诺，不是跨库事务。事务、补偿、最终一致性的实现见 [分布式事务](../03-分布式数据一致性/01-分布式事务、2PC与最终一致性.md)；本章先决定哪些结果必须在当前请求路径得知。

## 2. HTTP：用资源、方法和状态表达承诺

### 2.1 方法、响应与资源的状态变化

HTTP 统一语义支持异构客户端、缓存、代理与调试，表示可用 JSON、二进制等。假设订单服务中 O1 已存在，版本 v7，状态 PENDING，备注 "A"。

| 请求示例 | 业务变化及正常响应 | 再发一次 |
| --- | --- | --- |
| GET /orders/O1 | 读取当前表示，200；不应该触发调用方请求的状态变化 | 可能读到不同版本（安全不等于每次返回相同数据） |
| PUT /orders/O1/note，body 为 {"text":"B"} | 把备注设为 B，200 或 204 | 仍为 B；日志可增加，不要再执行扣费 |
| POST /orders，body 为 {"sku":"A","qty":2} | 创建订单，201 + Location | 无业务去重则可能创建第二个订单 |
| DELETE /orders/O1/draft（假设草稿存在） | 删除草稿，204 | 可能 404，目标仍是不存在；响应不同不破坏幂等 |

HTTP 方法幂等（Idempotent）是对请求预期效果的约定，不是框架替你在数据库去重。GET 若写成“每次查询就扣一件库存”，预取、重试或缓存都会破坏预期。POST 可以通过业务协议具有幂等效果：使用已认证租户和稳定请求键，服务端原子占位，保存参数摘要及结果。PUT 也不能用方法名掩盖重复外部扣款。

条件读取：首次响应返回 ETag: "v7"，下一次 GET 携带 If-None-Match: "v7"，若选定表示未改变，可以返回 304 并复用既有表示；没有响应体中的新业务记录。更新场景：两个编辑者都读取 v7，A 先 PUT 并带 If-Match: "v7"，产生 v8；B 再带 v7 更新，前置条件失败返回 412，不悄悄覆盖 A。ETag 是表示验证器，具体应用必须正确维护验证器并原子进行比较更新。缓存鉴权、租户隔离与允许的陈旧度必须单独定义，不能拿展示缓存批准库存扣减。

### 2.2 201、202 和业务终态的差异

API 可以在持久受理后关闭连接，用户通过状态资源查询：

~~~http
POST /order-requests HTTP/1.1
Content-Type: application/json
Idempotency-Key: k-42

{"sku":"A","quantity":2}
~~~

~~~http
HTTP/1.1 202 Accepted
Location: /order-requests/R42
Content-Type: application/json

{"id":"R42","state":"PENDING","statusUrl":"/order-requests/R42"}
~~~

Idempotency-Key 是本例明确约定的应用契约；不能假定所有 HTTP 服务器自动识别。Location 是本例约定的状态链接，并非 202 强制要求。202 仅意味着请求已被接受处理，不保证最终执行；本业务额外要求可靠受理记录，提交失败不能返回该受理承诺。若 REST 目标是创建一个独立资源“订单 O1”而该资源已存在于数据库，201 Created + Location: /orders/O1 也合理，即使其业务状态仍为 PENDING；201 不等于履约完成。

| 时间 | 操作 | HTTP 与业务状态 |
| --- | --- | --- |
| 0ms | 初始无 R42 | 未受理 |
| 40ms | 受理记录 + 待发意图同事务提交 | 返回 202，R42=PENDING |
| 100ms | GET /order-requests/R42 | 200，body PENDING |
| 10s | Worker 被库存权威拒绝（不足） | R42=REJECTED，reason=OUT_OF_STOCK |
| 11s | 再 GET R42 | 200，body REJECTED；查询成功，订单未确认 |

HTTP 状态和业务状态要分层；GET 成功查询失败任务的 200 合理，但将同步创建本身被拒绝包装成无区分 200 会破坏失败语义。400 参数无效、401 未认证、403 权限不足、404 目标不存在（也可用于隐藏资源存在性）、409 状态冲突、429 限额拒绝、503 暂不可用、504 网关等待上游超时各有用途；可以商定稳定业务错误码，临时过载附 Retry-After（如适用）。客户端不能从 504 推出下游没有执行。异步状态查询也需要资源授权和保留期限；到期应定义 404/410 或归档行为，而不是自动再建任务。不要返回堆栈、凭证和其他租户信息。

## 3. gRPC：从 IDL 到 HTTP/2 流

### 3.1 接口、生成代码与 wire 契约

下面以 proto3 为例（教学接口，未编译生成客户端）：

~~~proto
syntax = "proto3";
package stock.v1;

service Inventory {
  rpc Reserve(ReserveRequest) returns (ReserveReply);
  rpc Watch(WatchRequest) returns (stream StockUpdate);
  rpc Upload(stream StockUpdate) returns (UploadReply);
  rpc Exchange(stream StockUpdate) returns (stream StockUpdate);
}
message ReserveRequest {
  string request_id = 1;
  string sku = 2;
  int32 quantity = 3;
}
message ReserveReply {
  string reservation_id = 1;
}
message WatchRequest { string sku = 1; int64 after_seq = 2; }
message StockUpdate { string sku = 1; int64 seq = 2; int32 available = 3; }
message UploadReply { int32 count = 1; }
~~~

调用链：生成的客户端 stub 将方法名、元数据（metadata）、请求对象交给框架；以原生 gRPC over HTTP/2 为例，请求使用 POST，方法路径为 /stock.v1.Inventory/Reserve，content-type 为 application/grpc（可带 +proto 后缀）；一个 RPC 对应一个 stream，多个并发流可复用连接；Protobuf 消息通常经过含压缩标志和长度的 gRPC 消息封装（1+4 字节头，长度为大端序），由 HTTP/2 数据帧传输，服务端按方法分派并解析，返回消息与调用的最终状态。HTTP/2 帧边界不一定等于消息边界；复用降低反复建连成本，但同一 TCP 连接丢包仍可能影响多个流，且 stream/连接资源有限。复用 channel 而非每次新建连接；服务发现、负载均衡、网关在 [下一节](02-API-Gateway、BFF、服务发现与负载均衡.md) 展开。

Protobuf 字段编号而非名称标识二进制字段。例如 quantity=2 的 varint 字段 3，键为 (3<<3)|0=24，即 0x18，随后 0x02；若把字段 3 改作同 wire type 的 discount，旧请求可能被按“折扣=2”解释。添加新编号通常允许旧的二进制读者跳过未知字段，但业务语义和 JSON 名称仍可能不兼容。删除字段应保留编号，例如 reserved 3; reserved "quantity";（演进后的定义中删除原字段再添加 reserved），不随意复用。强类型只检查结构，不会保证 quantity>0、权限或金额单位。

四种调用形式不是四种可靠性等级：

| 形态 | 请求 / 响应消息数 | 场景与终止 |
| --- | --- | --- |
| Unary | 1 / 1 | Reserve 请求后收到一个响应及最终状态 |
| Server streaming | 1 / 0..N | Watch 订阅库存变化，服务端逐条发结果及终态 |
| Client streaming | 0..N / 1 | Upload 客户端发送多条更新，结束发送后服务端返回汇总（取决于实现） |
| Bidirectional streaming | 0..N / 0..N | Exchange 两个方向独立读写；无固定一发一收关系 |

同一个 RPC 的每个方向保持消息顺序，跨 RPC/重连/多个副本没有自动全局顺序。客户端发送结束（half-close）意味着此方向不再发送，仍可接收服务端剩余消息。反例：Watch 已处理 seq=41、42，发送 43 时断线；客户端只知道已处理到 42，不知道 43 在哪里。重新建立 Watch(after_seq=42) 必须由应用定义保留历史及重放（重复 43 时按 seq 去重，若历史已清除则重新读取快照及版本），不是 gRPC 自动提供持久游标。

### 3.2 流控意味着什么，不意味着什么

教学假设应用侧 Watch 队列容量 4 个更新，客户端每秒处理 1 个；服务端每秒产生 5 个。若第一秒产生 5、消费 1，队列满 4；第二秒仍产生 5、消费 1，则仅能接纳一个新的积压条目，其余四个必须阻塞、合并成新快照（仅当业务允许丢中间更新）、拒绝或断开并要求重放。若应用使用无界队列，上述净积压每秒 4 个，传输流控保护不了该队列。

HTTP/2/gRPC 通过接收方释放传输额度等限制发送，实际按字节与实现配置管理，不是上述应用消息容量。write/onNext 成功也可能只把数据交给框架缓冲，而不是远端业务提交。以 grpc-java 的流式 API 为例，可观察 CallStreamObserver.isReady()，配合 setOnReadyHandler 就绪回调与有界应用队列，回调执行时再次检查 isReady（通知可能滞后），多线程写入须自行串行化；不能认为每次 onNext 都会阻塞等待消费者执行。双向流若双方只写不读且缓冲耗尽，可能互相等待；应按协议同时推进读取和写入。限制单条消息大小、并发 stream、缓存与慢消费者生命周期。具体流控 API 随语言和库版本变化。

### 3.3 状态码与选型

gRPC 的最终状态独立于 HTTP 通用 status，通常由 trailers 中的 grpc-status 等表达（也可能 trailers-only）；HTTP/2 返回 200 不能证明 RPC 成功。应用需要识别 gRPC Status.Code。

| 状态 | 示例 | 客户端决策 |
| --- | --- | --- |
| OK | Reserve 返回 R1 | 按契约解释 R1，不表示订单和支付已成功 |
| INVALID_ARGUMENT | quantity=-1 | 修正参数，不重试原请求 |
| FAILED_PRECONDITION | 订单状态不允许预留 | 修改业务条件或拒绝，不盲重试 |
| UNAUTHENTICATED / PERMISSION_DENIED | 凭证无效 / 有身份但不具权限 | 更新认证或拒绝，不能换租户重试 |
| RESOURCE_EXHAUSTED | 配额耗尽或容量受限 | 根据失败原因与预算限流，勿机械重试 |
| UNAVAILABLE | 暂不可用 | 仅安全操作、有预算时重试 |
| DEADLINE_EXCEEDED | 截止前无响应 | 对写入可能未知，查询结果或同键重试 |
| CANCELLED | 调用取消 | 清理资源，不证明数据库回滚 |

公共浏览器 API 常选 HTTP/JSON，因为兼容性与工具链成熟；gRPC 内部适用于受控客户端、多语言生成代码、流式或热点通信。浏览器通常需 gRPC-Web/代理，双向流等具体支持取决于实现版本。若已有 REST 内部接口 100ms 中数据库耗时 90ms，即使假设传输/编解码从 10ms 减至 3ms，也仅缩短到 93ms（不是基准测试）。比较应保持业务语义、TLS、连接复用、payload、并发和故障条件一致，测 CPU、字节和尾延迟；不宣称 gRPC 必然快于 REST。

## 4. Timeout、Deadline、Retry：超时不是业务失败

### 4.1 同一调用链共享时间预算

Timeout 是允许等待的时长；deadline 是本次调用结束的时间边界。连接超时只保护建连，读取超时可能只限制读等待或读事件间隔，具体语义由客户端库决定；它们不一定限制整个请求（包括排队、DNS、连接、重试）。必须另外约束总耗时。

假设从 t=0 起总预算 800ms，订单服务预处理到 t=250，保留最后 100ms 用于本地清理和返回，允许下游截止至 t=700。此时最多 450ms。

| 时刻 | 操作 | 剩余下游预算 |
| --- | --- | --- |
| 250 | 预留请求第一次尝试，单次超时 300ms | 450ms |
| 550 | 第一次超时，结果未知 | 150ms |
| 600 | 若退避 50ms 且安全重试 | 100ms |
| 700 | 第二次最多再等待 100ms | 0ms |
| 800 | 用户总截止 | 不再继续同步等待 |

若重试前固定 sleep 200ms，则 t=750 已越过保留边界，即使第二次只需 1ms 也违反此预算政策。不断在 A→B→C 各设独立 800ms 会让下游在用户已失去兴趣后仍工作；应传播剩余预算。上表为确定性教学时间，不是把不同阶段 P95 相加。真实端到端尾延迟受相关性、并发与排队影响，应使用端到端样本。

grpc-java 典型 API（生成的 stub 和上下文示意，非独立运行代码）：

~~~java
long remainingMs = 450; // 真实系统每次按当前时钟/Context 重新计算
ReserveReply result = inventoryStub
    .withDeadlineAfter(remainingMs, java.util.concurrent.TimeUnit.MILLISECONDS)
    .reserve(request);
~~~

withDeadlineAfter 返回带新 CallOptions 的 stub，不要把该实例缓存供下一次请求使用（deadline 会过时）。应考虑已有入站 deadline，并使用更早的边界。gRPC 默认不设 deadline，未由上层配置时可能长时间等待。传播支持/默认行为因语言实现而异（官方指南列 Java、Go 默认支持，C++ 需显式开启）；如果工作移交线程或异步框架使上下文丢失，也不能假设自动传播。取消会通知调用结束，服务端应用需主动检查取消、停止派生计算、释放资源；取消与数据库提交可并发，框架不自动回滚已提交写入。

### 4.2 为什么重试会让库存扣减两次

初始 available=3，库存服务请求键为 (tenant=T1,k=42)，请求数量 1。两个网络尝试可能共享业务键但有不同 attempt ID。

| 时刻 | A 观察 | B 权威状态 |
| --- | --- | --- |
| t=0 | 发送 Reserve(k42,1) | available=3，无 k42 |
| t=80 | 仍等待 | 事务提交 available=2，保存 k42→R1 |
| t=90 | 响应包丢失 | R1 已存在 |
| t=100 | deadline 到，认为未知 | available=2 |
| t=120 | 同 k42 重试 | 查到结果 R1，返回原结果，不再扣减 |
| t=130 | 查询成功 | available=2，只有 R1 |

没有去重记录时，第二次扣成 1；使用新键 k43 重试也会产生合法的新预留（错误地把一次业务意图变成两次）。同 k42 改 qty=2 应拒绝键冲突，而不是复用原成功。服务端去重必须与产生的本地效果处于同一个原子边界；朴素“先查不存在、再扣减、最后写 key”在两个并发请求时会竞态。可用数据库唯一约束和事务进行原子占位，冲突者读取提交后的状态；若仅把结果放入进程 Map，重启后即丢失。若去重记录过早过期，迟到重放也会再次执行。外部付款不一定与本地库共事务，必须依赖外部幂等业务键和权威查询/对账。

客户端超时也可能发生在提交之前：网络未送达与提交后丢响应都可观察为同一种超时，客户端不能单方面区分。这就是 Unknown Outcome；查询未决状态或按安全契约重试，而不能直接假设失败。取消也不能跨越已经发生的外部副作用去“撤销”它。

### 4.3 重试政策必须明确范围和上限

若 A、B、C 三层各将一次失败调用最多尝试 3 次（含初次），最坏底层执行尝试可达 3³=27；若说各重试 3 次（不含初次）则是 4³=64。应指定责任层、退避与 jitter（抖动，避免同时重试）、总截止和每次上限。服务端 503/UNAVAILABLE 可能是暂时错误而不是安全证明；写入必须额外满足幂等契约。权限、参数、余额不足一般非瞬时错误。过载时优先限制并发、拒绝及使用服务端反馈，不要无条件立即重发。Hedging（对冲）同时发多个相同调用可能降低尾延迟，也放大流量；不应对无幂等保护的写路径使用。

gRPC 支持按服务配置定义 retry policy（maxAttempts 含原始尝试、退避、可重试状态等，支持及默认因语言/部署而异）；在特定未交给服务端应用的传输失败下还可能有透明重试。框架判定 RPC 已 committed（例如收到响应 headers 后不再按该 policy 重试）不等于业务数据库已提交，也不能替代业务去重。详细熔断、隔舱和预算策略见 [Timeout、Retry、Circuit Breaker 与 Bulkhead](../04-弹性与稳定性/01-Timeout、Retry、Circuit-Breaker与Bulkhead.md)。

## 5. 异步消息：独立推进的对象与状态

### 5.1 命令、事件、消费组和时间耦合

Producer→Broker→Consumer 不是自动事务。Broker 是保存/转发消息的基础设施；消费者从队列或主题读取。队列式工作分配希望同一逻辑任务由一个处理者负责；Pub/Sub（发布订阅）让多个独立订阅各自获得消息。队列、主题、消费组的具体实现随后再讲。例：订单 O1 已确认；发事件 E1，包含 event_id、order_id、sequence=1、type=OrderConfirmed、schema_version=1。通知、分析各有独立订阅；同一通知订阅两个 worker 分摊工作，不是两个都发一封邮件。两组处理进度独立：

| 消费者 | t=0 收到/可取 E1 | t=1 通知服务停机 | t=20 恢复 |
| --- | --- | --- | --- |
| 分析订阅 | 尚未处理 | 消费并更新统计 | 已处理 |
| 通知订阅 | 尚未处理 | 积压 E1 | 若仍在保留/可投递范围内，恢复消费 |
| 订单服务 | E1 已持久转交 | 无需等待通知、分析 | 仍为 CONFIRMED |

若 OrderConfirmed 的定义要求通知成功，那么通知并非独立副作用，应通过明确的业务流程状态建模。不能为了“事件驱动”而把需要执行一次的 ChargePayment 命令广播给所有订阅者；它必须有一个明确权威处理责任。事件只陈述当时的业务事实，例如 OrderAccepted 不是 OrderConfirmed；从表行变化机械生成 UpdateTableRow 容易把存储细节泄露成契约。CDC 管道可以传原始行变更，但它是技术数据流，不自动成为领域事件。

### 5.2 削峰的定量推演

设队列初始空、新消息到达率 λ=300/s、处理能力 μ=200/s；为方便按每秒末计数，假设没有失败重试且消费者持续工作。B(t+1)=max(0,B(t)+λ-μ)。60s 后 B=6000。生产降到 100/s 后，每秒净消化 100，60s 后清空；若降到 200/s，则保持 6000，根本不会恢复；若一直 300/s，持续以 100/s 增长。

| t | 本阶段输入 / 输出能力 | B |
| --- | --- | --- |
| 0 | 初始 | 0 |
| 30s | 300 / 200 | 3000 |
| 60s | 300 / 200 | 6000 |
| 90s | 100 / 200 | 3000 |
| 120s | 100 / 200 | 0 |

简化 FIFO 中位于 6000 条末尾的消息，在稳定 200/s 处理速度且无优先/重试变化时，等待大致 30s（不是清空全队列的 60s，因为后续到达排在它之后）；真实消息年龄取决于分区、失败、批次和在途工作。若容量只能存 4000 条待处理消息，t=40s 达到上限；随后每秒最多按腾出的 200 个接纳，其余 100 个需背压、拒绝或按明确可丢语义处理。容量不是吞吐能力。

若消费者完全停机 20s，输入 300/s，需至少 6000 条新增持久容量（另加既有积压、安全余量和在途），恢复后 μ=200/s 仍追不上；若扩至 450/s 且仍 300/s，净 150/s，约 40s 清空这 6000 条。1 KiB 消息、6000 条 payload 约 5.86 MiB，另有元数据、索引、复制等；不可直接当 Broker 磁盘需求。选择接收窗口、队列容量、过期、接入限流与清理策略，确保等待时间和存储有界。只有业务允许迟到才能削峰；库存立即授权不宜排几十秒后仍假装即时确认。

### 5.3 确认链与失败窗口

~~~text
P:本地业务提交+待发送记录
  -> publish(E1)
  -> Broker 接收/按配置持久化
  <- producer ack
  -> C 收到或主动拉取 E1
  -> C 本地业务提交
  <- C ack/commit 消费位置
~~~

这些不是一个原子步骤。以要求至少一次投递的教学消息系统为例；具体确认、持久程度、消费位置和保留条件按产品设置核对。

| 故障点 | 恢复后可能观察 | 决策 |
| --- | --- | --- |
| P 提交订单后、发送 E1 前崩溃 | 已有订单，无事件 | 业务 + 待发送记录同一数据库事务（Transactional Outbox）；发布器后续发送 |
| Broker 接收成功、producer ack 丢失 | P 认为未知，再发 E1 | 稳定事件 ID；可能出现两条交付 |
| C 收到、提交前崩溃 | 无本地效果且未确认，可能重投 | 重试，失败有界 |
| C 提交后、ack 前崩溃 | 业务效果已存在，E1 可能重投 | 去重记录与本地更新同事务 |
| C 先 ack 再提交，中途崩溃 | 平台认为该交付已完成，效果没发生 | 不用于可靠任务；先提交再确认 |
| 外部付款成功、本地写入失败 | 外部副作用已发生 | 外部幂等键与权威查询；不能用本地去重断言全链一次 |

Outbox 只保存待发意图，不等于已经发布；Broker ack 也不证明消费者提交。At-most-once 允许丢失以避免重投；At-least-once 在相应持久和重试条件下可重复投递；Exactly-once 必须指明保证的操作和边界（例如某产品内部消息处理事务），无法自动延伸到邮件、独立数据库和付款。

序号用于检测旧消息和缺口：一条订单投影已到版本 5（已发货），旧取消版本 4 到达不能盲目将状态回退；若收到了 7 却尚未看到 6，需按事件是完整快照还是增量决定容忍跳跃、等待补齐或重建。为实体有序通常按实体路由到同一顺序域，牺牲部分并行度（热点实体）。死信（DLQ）保留失败消息便于诊断和人工重放，不表示业务已完成；必须关联原业务状态、失败原因、租户授权、过期和去重窗口。不能只测试最新 producer 与最新 consumer，历史事件可能被重放。

本节只明确选择异步后必须承担的交付责任，不展开产品实现：下一步 [Kafka/RabbitMQ、Topic、Partition 与 Consumer Group](03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)、[消息顺序、重复、丢失与死信](04-消息顺序、重复消费、丢失处理与死信队列.md)、[Schema Registry](05-Schema-Registry、事件版本与兼容性管理.md)；事务发件箱实现见 [Outbox 与 CDC](../03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。

## 6. 按业务承诺选择：完整订单 Scenario

假设接入层须在 800ms 内反馈、订单可等待库存/支付 30s、通知可等待 5min、分析可等待 1h。库存权威剩 3 件；O1 请求 2 件，O2 请求 2 件。库存服务可以离线 20s；订单本地数据库仍可用。

~~~text
Client -> Order API (HTTP: POST)
             |  本地事务: request R42, order O1=PENDING, outbox E1
             +-> 202 + statusUrl (仅受理)
             |
             +-> Relay -> Message Broker -> Workflow (库存/支付执行责任)
                                           |-> Inventory Reserve (gRPC unary, 幂等)
                                           |-> Payment (预算+状态查询)
                                           +-> Order 状态写入: CONFIRMED/REJECTED/UNKNOWN
                                               -> Outbox OrderConfirmed
                                                      |-> Notification
                                                      |-> Analytics
Client -> GET statusUrl (直到终态)
~~~

假设 O1 先取得库存 2，available=1；O2 后执行原子预留，因不足被拒绝。反过来 O2 先取得库存则 O1 被拒绝。两者同时被受理并不违反库存不变量；只有实际确认不能超过可用数量。若要求用户 800ms 内必须知道「是否能发货」，且不可接受等待，则不能以这个 202 契约代替实际预留结果；应同步完成必要权威动作，预算不足则返回未决或拒绝（按照实际执行状态），或与产品方重新约定承诺。

| 失败注入 | 状态变化 | 对用户/恢复者的正确行为 |
| --- | --- | --- |
| 受理事务未提交便崩溃 | 无 R42，E1 也不存在 | 不返回受理；客户端同键再试 |
| 受理提交，HTTP 响应丢失 | R42、O1、E1 已存在 | 同键返回已有状态链接；不要新建 O1 |
| Broker 离线 | E1 仍在 Outbox，O1=PENDING | 容量允许则继续受理；积压超过定义阈值拒绝新请求 |
| 库存已扣、结果超时 | Workflow UNKNOWN/WAITING_INVENTORY | 查询或同键重试，不直接扣第二次 |
| 支付结果未知 | WAITING_PAYMENT/RECONCILING | 查询权威支付、对账，禁止直接确认或重复扣款 |
| 确认后通知失败 | O1=CONFIRMED、通知单独失败 | 重试/补救通知，通常无需回滚已确认订单 |

若增加订单取消，必须有状态机：PENDING→REJECTED 或 CONFIRMED；若支付未知，只能先进入待决并核实；已确认后取消不该简单覆写成 PENDING，应遵循退货或补偿规则。不要因接收事件成功就提前发布终态。若订单处理超过 30s，状态仍必须真实，SLO 记录未达成并进入恢复流程，不用超时状态掩盖实际资金和库存。

### 6.1 六个选择问题（可以转化成决策记录）

| 问题 | 答案来自哪个机制 | 本例决策 / 改变条件 |
| --- | --- | --- |
| 立即需要权威结果吗？ | 同步把依赖延迟带进关键路径 | 库存最终预留必须权威，但可让后台 workflow 等待；若客户必须立即确认则同步且限制路径 |
| 消费者不可用仍要受理？ | 持久存储隔离消费者生命周期 | 允许 20s 停机，按积压算容量；不能存储或超等待约束时暂停受理 |
| 命令还是事实？ | 明确唯一执行责任与发布前置条件 | Reserve 是命令，OrderConfirmed 是事实 |
| 一对多吗？ | 独立订阅可分离各自处理进度 | 通知/分析独立订阅；不广播扣款命令 |
| 多陈旧才可用？ | 异步投影延迟及缓存可见性 | 展示库存允许 5s，授权扣减不能使用 5s 前值 |
| 未知结果怎么恢复？ | 确认丢失不证明动作未发生 | R42 与预留键可查询、去重；终态按权威事实 |

选择公共 HTTP 资源接口、内部 gRPC unary、异步领域事件的组合，并不要求引入所有基础设施。小系统若只有一个 worker 且 DB 有容量，可以使用持久任务表 + worker，等到多订阅组、独立扩容或较大积压才引入 Broker；对已有 HTTP 实现无需为“架构统一”迁移 gRPC。反向情况：跨语言内部高频 RPC 已有契约治理，gRPC 较省手写客户端成本；仍需要监控尾延迟和连接/流配额。同步链十几跳时先检查服务粒度与聊天式调用（chatty RPC），用粗粒度 API、消除不必要依赖或适当异步化，不是机械加队列。

**四个反模式的识别：** ①用 Kafka 做 RPC 并在原 deadline 内等唯一 reply，需要请求 ID、回复关联、孤儿清理，时间耦合没消失；集成确有这种协议时可用，但应有有界过期。②链式调用将所有非核心通知纳入必要依赖，局部停机逐层传导。③ UpdateTableRow 把数据库实现细节当领域合同，消费者随表变更崩溃。④内存线程 fire-and-forget 在进程崩溃时丢工作；可丢遥测明确 best-effort 才适用，资金/履约不适用。

### 6.2 如何观察、测试与保护租户边界

SLO（Service Level Objective）须分别定义：例如 99% 的合法接单在 800ms 内获得明确受理/拒绝结果；99% 的已受理订单在 30s 内达业务终态（按约定是否将人工未决算失败）。假设某窗口 1000 个已受理，990 个 200ms 内返回，但只有 900 个 30s 内完成；不能仅展示接口的 99% 快速受理，完成率实际 90%。指标分母与业务目标对齐，慢/未知不能从样本中剔除。

- 同步慢：测整条 trace 的排队、建连、远端执行、网络返回、重试；例如 800ms 中 SQL 30ms、下游许可队列等待 650ms，先查饱和和并发，而不是更换 JSON 编码。不同实例 P95/P99 不能直接取均值得到全局分位数。
- 异步慢：记录 publish 与 processing 时间、队列最老消息年龄、生产/处理速率、重投、DLQ、每分区/订阅落后。例：队列只有 1 条但年龄已 20min，可能是分区热点/毒消息，数量小也未达 SLO。关联业务请求 ID（k42/R42）、attempt ID、event ID（E1）、trace context；重投变更 attempt，不应变更业务或事件 ID。
- 安全：mTLS（互相验证服务证书）能识别通信服务，不代表该用户有读取订单权限。若 T2 试图 GET T1 的 R42，即使格式合法也应拒绝；异步 worker 以自身服务身份取消息，但仍按可信租户归属、委托授权与任务契约执行业务操作，不能信任客户端随意写的 tenant_id。权限在排队时撤销，要明确授权是在受理还是执行时判定（例如敏感导出任务执行时复核）。Broker 发布/订阅权限按最小范围；事件只携带必要字段、避免凭证与敏感明文，控制保留和删除；日志不泄露用户数据。
- 验收：契约测试覆盖字段缺失、单位、未知字段、HTTP/gRPC 错误及同键异参；集成测试覆盖 TLS、代理转发、deadline/cancel 和真实库；故障注入覆盖业务提交后断开响应、Broker ack 丢失、消费者提交后崩溃、重复、乱序、落后、权限撤销与任务过期。目标是校验不变量（只预留一次、不能跨租户、确认需权威结果）与 SLO，而不是仅断言返回了 200。

## 7. 本地实验：提交后丢响应与积压计算

以下 Python 标准库 + 临时 SQLite 文件演示一个最小串行预留协议：初始库存 3；同键参数/结果持久化；模拟“提交后响应丢失”，关闭并重开数据库后同键重试。事务失败回滚，唯一键约束明确。只演示本地事务效果、跨连接持久与键语义，**不是并发安全生产实现**：真实场景须先原子认领键、处理竞争/事务冲突，定义租户和 SKU 键空间、去重 TTL、失败结果和外部副作用。未模拟网络或实际进程崩溃。可直接运行（不需要安装依赖）。

~~~python
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory

def reserve(db, key, qty):
    # 仅单租户、单 SKU、串行调用教学实验
    with db:
        old = db.execute("SELECT qty, rid FROM results WHERE k=?", (key,)).fetchone()
        if old is not None:
            if old[0] != qty:
                raise ValueError("KEY_CONFLICT")
            return old[1]
        if qty <= 0:
            raise ValueError("REJECTED")
        updated = db.execute("UPDATE stock SET available=available-? WHERE available>=?",
                             (qty, qty))
        if updated.rowcount != 1:
            raise ValueError("REJECTED")
        rid = "R-" + key
        db.execute("INSERT INTO results VALUES(?,?,?)", (key, qty, rid))
        return rid

with TemporaryDirectory() as tmp:
    path = Path(tmp) / "stock.db"
    db = sqlite3.connect(path)
    db.executescript("""
        CREATE TABLE stock(available INTEGER);
        INSERT INTO stock VALUES(3);
        CREATE TABLE results(k TEXT PRIMARY KEY, qty INTEGER, rid TEXT);
    """)
    reserve(db, "k42", 1)  # 假装提交后的响应丢失
    db.close()
    db = sqlite3.connect(path)  # 模拟重启，保留数据库文件
    assert reserve(db, "k42", 1) == "R-k42"
    assert db.execute("SELECT available FROM stock").fetchone()[0] == 2
    try:
        reserve(db, "k42", 2)
        raise AssertionError("should conflict")
    except ValueError as e:
        assert str(e) == "KEY_CONFLICT"
    assert db.execute("SELECT available FROM stock").fetchone()[0] == 2
    assert db.execute("SELECT COUNT(*) FROM results").fetchone()[0] == 1
    print("same key: available=2, results=1, conflict rejected")
    reserve(db, "k43", 1)
    assert db.execute("SELECT available FROM stock").fetchone()[0] == 1
    print("new key: available=1")
    db.close()

b = 0
for _ in range(60):
    b = max(0, b + 300 - 200)
assert b == 6000
for _ in range(60):
    b = max(0, b + 100 - 200)
assert b == 0
print("backlog: 6000 -> 0")
assert 800 - 250 - 100 == 450
assert 700 - (250 + 300 + 50) == 100
print("budget: 450 -> 100 ms")
~~~

实际运行：Python 3.12.16，SQLite 3.55.0，全部 assert 通过，输出：

~~~text
same key: available=2, results=1, conflict rejected
new key: available=1
backlog: 6000 -> 0
budget: 450 -> 100 ms
~~~

仅验证串行本地 SQL 和数值推演；HTTP 请求、proto IDL、grpc-java 调用仅为静态教学示例，未运行真实服务、Broker、性能压测和故障注入。读者可以再将 k42 改为 k44，预测库存减少；把恢复输入改为 200/s，预测积压不会清空。两处分别对应第 4、5 节机制。

## 8. 面试练习：按机制逐层深入（非公司官方题）

**题 1（概念与选择）：A 用 CompletableFuture 调用 Inventory，返回之前必须执行 future.join()。这和异步消息有什么区别？**

答：Future 减少等待时独占线程的必要性，join 若结果未就绪仍会等待；业务仍依赖 Inventory，Inventory 停机则 A 无法正常获取权威事实。持久异步命令可先受理、后执行，条件是任务状态、容量和业务承诺允许。HTTP 202 可实现后一种协作，不必要求使用 gRPC 或 Kafka。

追问：REST/gRPC/消息能混用吗？可以，外部浏览器用 HTTP 资源，库存内部用 unary，确认事件给独立订阅。进一步追问：所有工作改为异步是不是更可靠？不是，必须解决积压、重复、过期和最终完成；有即时计算依赖时多一层消息还可能提高延迟。

**题 2（HTTP API）：创建请求返回 202；用户下一次 GET 任务得到 200 和 REJECTED。前端应显示成功吗？**

答：202 为受理，GET 的 200 是查询成功；业务为 REJECTED，所以不显示订单确认。若订单资源本身已创建并为 PENDING，可按资源创建契约返回 201，仍不表示库存/支付完成。

追问：POST 超时后能否以 PUT 重试？不是改方法就安全；同一意图需要已约定的资源 URI/业务键及实际去重。再追问：两个编辑者都带 If-Match "v7"，第一个将表示更新为 v8 后第二个会怎样？正确原子比较下第二个 412，不覆盖更新。

**题 3（gRPC机制/API）：服务端 Watch 先发 seq=41、42，客户端消费完 42 后断线，服务端可能已发送 43。重连的顺序和重放由谁保证？**

答：单 RPC 流方向有序；另一次 RPC 不继承旧流的状态，write 成功也不证明应用消费。客户端携带已处理游标 42，服务端从其保留历史提供 >42 的更新；若历史过期则重新同步带版本的快照。流控只控制传输，应用仍需有界队列。

追问：proto 的 field 3 从 quantity 改为 discount，两者均 int32，为什么比编译失败更危险？按编号解码可成功却语义错误，旧请求 quantity=2 被解释成 discount=2；应 reserve 删除字段编号，新增不同编号并迁移。追问：HTTP 200 就表示 RPC OK 吗？不是，必须检查 gRPC 最终 status。

**题 4（deadline/失败推演）：总预算 800ms，前置花 250ms，保留 100ms；一次尝试 300ms 超时。如果退避 50ms，还能重试多久？**

答：下游最晚 t=700，尝试结束 t=550，退避后 t=600，剩 100ms；若第二次尚未开始也应检查真实耗时。不安全的写即使有余额也不能盲目重试。若把退避改 200ms，t=750，不能启动此同步重试。

追问：第一次是 DEADLINE_EXCEEDED，服务端为何可能已成功？提交和响应不是原子操作；已提交后响应丢失。再追问：客户端 deadline 取消可否回滚库存？不能，需查询 R1 或同键重试；撤销已提交效果是另一个业务动作。再追问：3 层每层最多 3 次尝试，最坏多少？27 次；单责任层＋总预算＋jitter 控制放大。

**题 5（消息可靠性）：生产者收到 broker ack，消费者发送邮件后、确认消息前崩溃。是否会重复？**

答：可能重投。Broker 接收不等于业务处理。若本地业务更新，在同一事务保存事件 ID 和更新，再确认；若发送邮件是外部副作用，需要外部支持的幂等业务键或可查询交付状态，否则只能明确重复/丢失风险、通过补救控制，不能宣称全链 exactly-once。

追问：先 ack 再发送可防重复吗？也会增加丢失窗口，崩溃时消息已确认、邮件未发。追问：DLQ 能算订单完成吗？不能；DLQ 是处理失败记录，不是业务终态。

**题 6（容量与工程选型）：120 秒持续 300/s，消费者 200/s，空队列最大 4000。能全接吗？**

答：无上限时累计 12000；有上限时 t=40s 填满，余下 80s 每秒超出 100，若按腾出容量接入且不重试/阻塞，则需拒绝 8000 条或另行可靠存储。不能同时声称全接和容量只有 4000。若在 t=40s 扩至 400/s，保持 300/s，约 40s 清空；前提扩容真正使瓶颈处理能力增加。

追问：如何判断扩容而不是优化依赖？先查消费者速率、下游数据库容量、分区偏斜与最老年龄；若瓶颈是同一热实体或 DB 锁，加 worker 不能线性提高吞吐，反而可能恶化争用。

**题 7（混合架构与安全）：两用户同时下 2 件，库存仅 3，订单服务允许先受理。是否可都回 202？**

答：可在受理条件和容量允许时都持久记录 PENDING；最终库存权威原子预留只能允许一个成功。不能把两次 202 显示为两次库存确认。

追问：订单状态查询 T2 读取 T1 的 R42，内部调用带 mTLS 是否够？不够，mTLS 认证服务而非业务资源权限。执行层按可信身份与资源归属检查。再追问：通知服务停机是否取消已确认订单？通常否，通知与订单状态独立；如果业务定义通知为确认的必要条件，则应改明业务状态机与 SLO，而不是用此假设隐去失败。

## 9. 扫雷自测（含答案）

| 判断题或计算题 | 答案与理由 |
| --- | --- |
| 非阻塞 gRPC Future 消除了业务时间耦合 | 错。仍需权威结果才能继续，只改变等待实现 |
| DELETE 第一次 204 第二次 404，不幂等 | 错。目标删除效果不变，响应不必相同 |
| HTTP 202 保证任务最终成功 | 错。只承诺接受处理；本例额外保证持久受理 |
| gRPC onNext 成功证明对端已提交 | 错。可能仍在框架缓冲 |
| DEADLINE_EXCEEDED 后用新 key 重试写操作更安全 | 错。新 key 意味着新业务意图，可能产生重复效果 |
| 业务提交后进程崩溃，Outbox 仍有待发记录 | 对，前提是两者同一可靠本地事务提交；不意味着 Broker 已接受 |
| 6000 条积压、输入 100/s、消费 200/s，清空约 60s | 对。净消化 100/s；不代表每条消息都等待 60s |
| Kafka request/reply 天然时间解耦 | 错。若原调用仍需在 deadline 内得到回复则依赖不变 |
| 投影版本 5 收到版本 4，直接覆盖更简单 | 错。会退回旧状态，需基于业务版本和处理规则 |
| 所有失败返回 200，靠 JSON 标志可简化监控 | 错。会破坏同步调用 HTTP 失败语义；成功查询失败任务的 200 是另一回事 |

## 10. 速记与一手来源

- 先问“何时必须知道什么”，再选 HTTP/gRPC 或异步消息；阻塞线程是另一维度。
- HTTP 方法预期效果、状态码、条件请求；gRPC IDL + stub + stream + status；传输成功均不意味着跨服务原子提交。
- 超时是观察，不是权威业务终态；总预算应传递，稳定业务键查询和去重，重试有上限。
- 消息的受理、Broker 确认、消费、本地提交、消费确认是不同状态；容量和陈旧度明确。
- 同步必要权威协作，异步非关键扇出/长流程；持久任务、状态资源、独立业务 SLO 和租户安全。

官方资料（本次核验 2026-12-29；链接供核对，不是理解正文前置）：

- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)，2022-06，§9.2 方法属性、§13 条件请求、§15 状态码；HTTP 语义不是完整 REST 风格定义。
- [gRPC Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)、[HTTP/2 protocol](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)、[Flow control](https://grpc.io/docs/guides/flow-control/)、[Status codes](https://grpc.io/docs/guides/status-codes/)：gRPC 原生协议及持续维护指南，区分每流顺序/流控和业务持久化。
- [gRPC Deadlines](https://grpc.io/docs/guides/deadlines/)、[Retry](https://grpc.io/docs/guides/retry/)：deadline 与重试传播/配置依据当前部署语言与版本确认。
- [grpc-java AbstractStub](https://grpc.github.io/grpc-java/javadoc/io/grpc/stub/AbstractStub.html)、[CallStreamObserver](https://grpc.github.io/grpc-java/javadoc/io/grpc/stub/CallStreamObserver.html)：核验时 Javadoc 显示 1.86.0，API 示例按该文档；流观察者 API 标有 ExperimentalApi，部署版本需确认。
- [Protobuf proto3 language guide](https://protobuf.dev/programming-guides/proto3/)、[Encoding](https://protobuf.dev/programming-guides/encoding/)：字段编号、保留和二进制编码；不把二进制兼容推广到业务或 ProtoJSON 兼容。

进一步阅读：[Java API 设计](../../04-Java后端架构/03-API设计/05-REST、GraphQL、gRPC与异步API的选择.md)（接口类型）、[幂等键与去重](../03-分布式数据一致性/05-幂等键、去重表与一致性校验.md)（具体并发实现）、[Rate Limiting 与 Backpressure](../04-弹性与稳定性/02-Rate-Limiting、Load-Shedding与Backpressure.md)、[Metrics 与 Tracing](../05-服务治理与可观测性/02-Metrics、Tracing、OpenTelemetry与告警设计.md)。
