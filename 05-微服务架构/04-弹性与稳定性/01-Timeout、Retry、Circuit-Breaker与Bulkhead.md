# 01. Timeout、Retry、Circuit Breaker 与 Bulkhead

本章从微服务调用链出发，学习怎样在有限的时间和资源内处理依赖变慢、异常与局部过载。所有业务、数值和响应契约均为教学假设，不是线上测量值或生产默认配置。Java 线程/API 的基础另见 [超时、重试、熔断、隔离与限流](../../04-Java后端架构/05-后端性能与可靠性/03-超时、重试、熔断、隔离与限流.md)；这里重点是跨进程时间预算、实际尝试数、反馈状态和资源边界的联动。

## 1. 可靠性先保护正确性，再保护时延和资源

场景：Checkout Service 调用 Inventory、Payment、Recommendation。付款是不可重复的业务动作，推荐是可选查询。约定入口总时限1000ms，在此时限内给出真实的结算结果或明确的待确认状态；不能把 1000ms 内随便返回 200 统计为结算成功。

| 机制 | 控制对象 | 当保护触发 | 不解决什么 |
|---|---|---|---|
| Timeout（超时） | 一次或一段等待的时长 | 调用者不再等待 | 远程工作停止、事务回滚 |
| Deadline（截止时间） | 逻辑请求从入口到响应的总预算 | 不再开始无价值的工作 | 业务异步流程已取消 |
| Retry（重试） | 真实尝试次数、时间和额外流量 | 有条件再尝试 | 自动消除重复副作用 |
| Circuit Breaker（熔断） | 近期结果反馈、下一次准入 | 暂停/限量允许新调用 | 限制所有同时在途数 |
| Bulkhead（舱壁隔离） | 某类任务实际占用的许可、线程、连接、队列 | 满时拒绝或有界等待 | 让下游无条件成功 |
| Fallback（降级） | 业务可接受的替代结果 | 返回旧数据/精简功能/明确暂不可用 | 自动产生正确、最新的业务事实 |

故障传播的因果链：推荐处理平均由20ms变为2s，100请求/s都等待推荐，则该分支未限制时平均在途需求由2变成200（稳态估算）。共享100连接时，慢请求可占满；付款即使健康也等待连接。调用者超时后盲目再发，旧任务若仍在服务端运行，实际负载更高。线程扩容不增加下游容量。保护策略要切断这个闭环，而不是靠异常捕获把错误吞掉。本章讨论拒绝与时间/并发限制的联动，速率算法、背压与负载丢弃详见 [下一章](02-Rate-Limiting、Load-Shedding与Backpressure.md)。

服务等级目标（SLO）须明确分母和业务结果。例如每10,000个合法结算请求，要求99%在1000ms内得到已确认的成功或确定拒绝；PENDING虽是及时且诚实的响应，不算已确认成功，单独统计待确认比例及最终确认耗时。实际目标由业务约定，勿把降级响应和成功混为一项。

## 2. Timeout 与 Deadline：完整阶段和剩余预算

### 2.1 各类超时的起点和终点不相同

一次网络调用可能经过如下阶段，连接复用时部分阶段会跳过：

~~~text
业务线程 -> 调度队列 -> pool acquire -> DNS -> TCP connect -> TLS handshake
        -> request write -> server queue/work -> first byte -> body read -> decode
~~~

| 配置/边界 | 典型语义 | 例子 |
|---|---|---|
| acquire/pool timeout | 等池内可用连接/stream | 池已满，等40ms后未获连接，尚未发请求 |
| connect timeout | 新建连接 | TCP建连慢，复用连接时可能不生效 |
| TLS/DNS timeout | 名称解析或握手 | 是否纳入连接时限取决于客户端 |
| write timeout | 请求发送相关等待 | 发送部分请求后断开，不能证明服务端未收到 |
| response/header/first-byte timeout | 响应建立/首字节 | 发出请求后服务端排队或执行太久 |
| read/idle timeout | 读取等待或数据间空闲 | 特定客户端以两次读之间的静默时间计，不等价于完整响应时间 |
| total call/deadline | 业务定义的全程 | 还含排队、重试、退避、解码和降级 |

反例：设置 read idle=100ms，服务端在t=90,180,270,...ms每次发一个字节，若空闲计时每次重置，则一秒后仍可能未读取完整响应。要有首响应、空闲和总生命周期不同的限制；流式接口可允许较长总生命周期，但需要明确结束/取消政策。短支付与大文件下载不可套同一超时值。

JDK 21 实际 API：
- HttpClient.newBuilder().connectTimeout(Duration.ofMillis(100)) 配置新连接建立的时限；已复用连接不会重新建立。
- HttpRequest.newBuilder(uri).timeout(Duration.ofMillis(180)) 设置请求响应等待超时；send 抛 HttpTimeoutException，sendAsync 异常完成。对流式 BodyHandler 不能把返回 HttpResponse 的时刻当作响应体完全消费，应为后续读取、解码及关闭单独定边界。
- Future.get(180, MILLISECONDS) 只是等待 Future，超时抛 TimeoutException；并不自动 cancel。CompletableFuture.orTimeout(180, MILLISECONDS) 会使该 Future 异常完成（如果此前未完成），不是杀掉产生结果的线程或远端事务。
- JDBC Statement.setQueryTimeout(seconds) 属于驱动/数据库语句等待与取消契约，单位是秒；Connection.setNetworkTimeout 等保护的是不同阶段。具体驱动取消语义要验证，客户端等待超时不等于数据库未提交。

教学 Java API 片段（需有合法 URI，本节不实际访问服务）：

~~~java
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(100)).build();
HttpRequest req = HttpRequest.newBuilder(uri)
    .timeout(Duration.ofMillis(180)).GET().build();
// 真实系统还需把连接池、接受结果、响应体消费等纳入整体预算。
CompletableFuture<HttpResponse<String>> future =
    client.sendAsync(req, HttpResponse.BodyHandlers.ofString());
~~~

先依据实际客户端文档、版本和测试核对 DNS/TLS、连接获取及 body 完成边界。没有全调用 deadline 时，多个局部 timeout 相加也可能越过业务时限。不能仅靠给每个阶段同一个数字。

### 2.2 从入口 Deadline 逐次扣预算

Deadline 是整个逻辑请求的结束时间；局部 timeout 是某次操作最多可等多久。一个进程用单调时钟（Java System.nanoTime）计算剩余时长，避免墙钟被 NTP 校准。示意：

~~~java
long end = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(1000);
long remainingNanos = end - System.nanoTime();
long attemptNanos = Math.min(TimeUnit.MILLISECONDS.toNanos(180),
    remainingNanos - TimeUnit.MILLISECONDS.toNanos(100));
if (attemptNanos <= 0) { /* 不再启动新调用 */ }
~~~

这里只设定近程、有限的时长；真实代码需要限制输入范围、处理过期和取整。不可将本机 nanoTime 值直接发送给另一台机器：不同进程的单调时钟原点无关。gRPC Java 例如在 Stub 上 withDeadlineAfter(750, MILLISECONDS) 设置该 RPC 的最大等待，过期客户端可得到 DEADLINE_EXCEEDED；服务器需协作响应取消。调用下游时依据当前 Context 尚余预算再缩短，协议传播剩余时间而非复制本机单调时间；不同语言/框架是否自动传播要查证。自定义 HTTP 剩余预算头不是身份或授权；限制客户端极大数值、扣除本地和网络开销，不能不断重置到1000ms。外部不可信 deadline 不能延长本地最大 SLA。

**具体预算表（同一虚构请求，毫秒，从 t=0 起）：**

入口 deadline=1000；保留100给最终响应序列化/清理，依赖最迟 t=900 完成。鉴权与本地处理耗时100，库存最多250但实际耗时220；Payment 单次上限180，总尝试3次，退避上限40/80，业务要求下一次至少剩120ms才有意义。推荐是可选，在独立资源边界并行，不能持有付款资源。

| 时间/动作 | 已用 | 依赖剩余（900减当前时刻） | 结果 |
|---|---:|---:|---|
| 鉴权完成 | 100 | 800 | 库存尝试 |
| 库存完成 | 320 | 580 | Payment 第1次可等180 |
| 第1次超时 | 500 | 400 | 仍需检查幂等/结果未知 |
| 退避40结束 | 540 | 360 | 第2次可等180 |
| 第2次超时 | 720 | 180 | 退避80后只剩100 |
| 计划退避80 | 800 | 100 | 少于120，不应开启第3次；甚至可提前不等 |
| 改条件：第2次失败后抽中退避20 | 740 | 160 | 第3次可等160而非180，且需额外流量额度 |

时间预算须在每个阻塞前、获取许可后、退避结束后重新算；表中不含额外的连接获取和调度开销，实际这些也扣余额。若调用无法在160ms内返回有价值结果，应提早放弃。业务禁止重试时即使剩余580也不能执行第二次。串行关键路径耗时相加；并行推荐从t100到t500、库存和支付串行到t720时，并行路径最长约720（还需汇合及调度），不能算 720+400，也不能把两个 P99 简单相加当全链 P99，因为不同事件/分布不具备该加法性质。

### 2.3 超时、取消与真实完成是不同事件

付款 P7 服务端可能 t=120 已提交，客户端 t=180 仍未收到响应，抛超时。另一个历史：请求尚未发送时网络断开。客户端同样“无响应”，不能据此区分已扣或未扣。首次逻辑请求进入前确定业务键 P7 和供应商稳定幂等键，并持久化；结果未知应返回原 operation_id 和待确认（或相应错误契约），查询或在有效幂等契约内重试原键。不能临时新建付款 ID/切新供应商。详见 [幂等键、去重表与一致性校验](../03-分布式数据一致性/05-幂等键、去重表与一致性校验.md)。

取消（Cancellation）是一个协作信号。Future.cancel(true) 在典型 ExecutorService 的 FutureTask 中尝试中断执行线程；线程可以忽略中断。Future.isDone/isCancelled 这时可为真，但业务 runnable 可能尚未退出。CompletableFuture 的 cancel(boolean) 不使用该参数来中断业务执行。关闭 HTTP 连接也不能撤销已提交的外部交易。服务端需传播取消、检查 deadline、关资源，阻塞代码捕获 InterruptedException 时可向上抛，或在不能抛时恢复中断标记并结束工作；禁止吞掉后无限等待。数据库驱动、连接池和网络 I/O 对取消契约也不同，须安全实验。

核心区别：
- caller deadline expired：对用户不再等待；
- underlying execution finished：本地 worker /连接等真实资源释放；
- remote business committed：独立外部状态，可能在上述任何时间之前或之后。

若 client 已超时而 underlying 未结束，不能按 caller Future 完成时刻释放真实在途许可，否则又接入新任务。第5节和实验会展示这个问题。

### 2.4 如何定时限而不是拍数值

假设隔离的健康查询1万次，9900次<=80ms，90次介于80~180ms，另10次>180ms（假设不含冷启动，未实测）。若设80，最多约1%的观察样本有超时；设180约0.1%。注意这些是该样本内超限比例，而非未来保证。若用户全链只余120ms，不能直接采用180。分开统计 warm/cold、排队、连接、服务处理、body读取、失败超时；只看成功请求平均值会遗漏已被超时截断的尾部（censoring）。冷连接/部署首次TLS可能超过正常尾部，预热可降低首次风险，但不能删除总时限。用业务容忍误超时率和容量边界选择参数，再小流量验证；调得太短导致更多重试，太长占用连接。

## 3. Retry：先决定有无资格，再算时间和额外工作量

### 3.1 三个判断：瞬时、重复安全、预算允许

| 观察结果 | 通常是否重试 | 机制理由 |
|---|---|---|
| 参数无效、当前授权失败、明确余额不足 | 否 | 同输入并不会因重试自动合法化；修复输入/重新鉴权另行发起 |
| TCP 连接拒绝、短暂DNS失败、实例切换 | 可能 | 可能恢复；不能假定全部连接异常发生在发送之前 |
| HTTP 429 或 503，带 Retry-After | 有条件 | 同时考虑服务端建议、剩余预算及是否已过载 |
| HTTP 500 | 不一律重试 | 可能确定业务失败、已执行后报错或瞬时错误；需接口契约 |
| 熔断拒绝 CallNotPermitted、BulkheadFull | 本层通常不紧密重试 | 远端调用未发生；正在保护饱和资源，重试会放大本地压力 |
| 付款超时且无业务幂等/查询 | 否，待确认 | 未知事实不能靠额外请求解决 |

RFC 9110 的方法幂等语义并不保证所有实现正确，PUT/DELETE 的预期效果可重复，POST 若有服务端持久幂等契约也可安全重复。读取虽没有业务写副作用，昂贵搜索、计费 AI 请求等重试仍有成本。判定 429/503 的 Retry-After 可是相对秒数或 HTTP date；例如返回 Retry-After: 2，而剩余Deadline 500ms，不能在前台等两秒或立即忽略后再发。返回重试提示/显式失败，或由业务授权的独立持久异步任务恢复。解析绝对日期考虑时钟偏差和最大等待，不把不可信输入直接用于无限 sleep。

### 3.2 指数退避（Exponential Backoff）与抖动（Jitter）

约定 maxAttempts 包括首次，等于3即至多重试两次；Resilience4j Retry 的 maxAttempts 正是这个语义。第 k 次失败后若还有尝试，计算 b_k=min(cap,base*2^(k-1))，k从1起。base=40ms、cap=100ms，失败后的等待上限分别40/80/100/100...；Full Jitter 均匀随机取[0,b_k]，不是每个实例固定等40ms再80ms。

| 模式 | 第一、第二次退避 | 100个调用者同一时刻失败的效果 |
|---|---|---|
| 无退避 | 0 / 0 | 立即同步重试 |
| 固定退避 | 40 / 40 | 洪峰被整体平移 |
| 指数不加抖动 | 40 / 80 | 仍在同一时间集体醒来 |
| Full Jitter（示意抽样） | A:10/75；B:37/12 | 期望分散，不能证明每毫秒绝无冲突 |

每次尝试最多120ms，两次退避上限40/80，单个请求理论时间上限120*3+40+80=480ms，未计获取许可与其他开销。若剩余总预算300ms、清理保留20，第一次120后剩160，等待40后剩120，第二次最多120，如果第二次用尽则没有第三次；若第二次50成功，总计210ms加开销。若调用必须至少100ms才有用，则在退避前检查 b的实际抽样值+100以及剩余时限。不能睡到 deadline 之后才醒来执行。

教学控制流程（非可编译实现，实际退避通过有界可取消调度）：

~~~text
while attempts < maxAttempts:
    检查 Deadline，申请真实尝试许可（也有获取上限）
    尝试一次，取得真实依赖结果或等待超时
    若成功/确定不可重试：结束
    if 旧尝试仍实际运行且无法证明并行重复安全：不启动下一次
    if 无剩余额外流量额度：结束
    delay = random(0, min(cap, base * 2^retryIndex))
    delay = max(delay, 合法的服务器等待建议)
    if 剩余预算不足 delay + 最小可用调用时长：结束
    可取消等待 delay
~~~

不要长时间占用稀缺 worker 线程 sleep；使用有界 scheduler（仍需限制挂起定时任务和逻辑请求），取消则移除待执行重试。同步线程模型也可有短有界等待，需计入其资源占用。重试失败需保存真正 cause，不能把 max attempts exhausted 全部转成无法区分的 500。

### 3.3 多层放大与 Retry Budget

如果 A 调 B、B 调 C、C 调 D 各最多3次，假设所有路径完整执行且每层失败使上层重新调用整层：

~~~text
A->B  3
B->C  每个 B 收到请求最多再 3   = 9
C->D  每个 C 收到请求最多再 3   = 27
~~~

若每层是“首次+3次重试”，为4^3=64。真实 deadline 可能提前截断，但不能以此为唯一保护；SDK、sidecar/service mesh、LB、API Gateway 的自动重试也算真实尝试。建议由一个了解业务幂等与剩余时间的层拥有重试权；传递可信 correlation/operation_id，内部可携带累计尝试与剩余预算，接收者仍施加本地上限。不让外部头控制重试配额。跨业务调用的正常扇出应与重试额外量分开计数。

举例：10s内原始1000次，限制所有额外尝试 <=10%（100次），不因单请求 maxAttempts=3 就允许2,000次额外调用。若200个请求失败且各需2次，最多只批准100次额外调用（总实际调用至多1100，以该窗口协议为前提）。一种实现是维护每窗口原始数和额外数，以原子方式在预约额外调用时比较 floor(0.1*firstCount)+低流量额度（若有），成功才增加。或者令牌桶：每首次调用补0.1枚令牌，上限100，额外请求消费1枚；允许窗口边界短突发，不能声称在任意10秒内严格10%，还需独立基线/突发约束。若窗口末首调用数只有3，floor(0.3)=0；可按业务允许加入少量固定探测额度，必须计入压测上限。

重试预算是整体/单依赖额外出流量的上限，不替代单请求次数或 bulkhead。若10个调用者实例各本地100枚，最多额外1,000，扩容前核算全局份额；每实例按健康容量分配或集中配额（考虑控制面失败）。对冲（Hedging）是在首尝试未完成时额外并行请求以降低尾延迟，必须满足并行重复安全、能限制额外工作且取消 loser；不适合结果未知的扣款。

Resilience4j Retry 在线指南中还有 retryOnResultPredicate、retryExceptionPredicate、ignoreExceptions 及 intervalFunction/intervalBiFunction；结果值/异常都可做资格判定。例如同步 Supplier 将可安全重试且瞬时的错误映射成应用异常 TransientSafeFailure（RuntimeException 子类），本地拒绝、无幂等保证的未知结果和业务错误不得映射成此类型。

~~~java
RetryConfig cfg = RetryConfig.custom()
    .maxAttempts(3)
    .retryExceptions(TransientSafeFailure.class)
    .intervalFunction(attempt -> ThreadLocalRandom.current()
        .nextLong((attempt == 1 ? 40L : 80L) + 1))
    .build();
Retry retry = Retry.of("inventory-read", cfg);
Supplier<Response> decorated = Retry.decorateSupplier(retry, safeRead);
~~~

这是第三方 API 示意（Response、safeRead、TransientSafeFailure 为应用类型，未实际运行该库）。attempt 为重试间隔函数接收的失败尝试序号，最多两次等待，抽样0~40/0~80ms；改变 maxAttempts 则需相应修改间隔策略。该片段没有处理 Retry-After，也未限制整个逻辑请求的 deadline、获取许可或跨实例预算；不能直接用于第2.2节付款流程。应在真实尝试/调度前扣除剩余时长，并有独立资格和额外流量控制；若用 intervalBiFunction 还可基于上一次结果或异常计算间隔，不要同时配置两个相冲突的间隔函数。接入时锁定版本测试并显式配置，不能把库默认“异常都重试”当业务策略。

## 4. Circuit Breaker：反馈控制而不是并发锁

### 4.1 对象、状态与权限

熔断器维护某个依赖/操作的状态、滚动统计、阈值、冷却时间、半开探测资格。通常每次真实调用先申请许可，在完成时上报结果，下一次准入根据状态决策。状态转移（以常见策略为例）：

~~~text
CLOSED -- 样本充足且失败率或慢调用率达阈值 --> OPEN
OPEN -- 冷却期结束，按策略自动/由新请求触发 --> HALF_OPEN
HALF_OPEN -- 探测达到成功条件 --> CLOSED（新统计周期）
HALF_OPEN -- 探测失败达到阈值/探测总时限到期 --> OPEN
~~~

| 状态 | 允许行为 | 资源后果 |
|---|---|---|
| CLOSED | 允许真实尝试，并在完成时统计 | 并发没有因此受限 |
| OPEN | 快速拒绝，例如 CallNotPermittedException（Resilience4j） | 不产生这次网络调用，不能把拒绝叠加成一次远端失败 |
| HALF_OPEN | 有限的探测许可 | 其他请求拒绝；等待在途探测结果，探测也需 timeout |

打开熔断器只停止接受新的许可，不会自动 kill 所有已发请求。Synchronized/原子状态变更保护内部统计，不把远端 I/O 放在状态锁内；否则所有调用会串行。即使 count window=10，100个请求可能在任何结果返回前都通过 CLOSED 检查（设无其他准入），所以窗口不能替代 Bulkhead。应监控 in-flight 与实际依赖压力。

### 4.2 滑动窗口怎样算、什么时候打开

以 Resilience4j 在线 CircuitBreaker 指南的行为为参考（后文配置显式设置而非默认）。计数窗口（Count-based）大小 N 只保留/聚合最近 N 个已统计结果；时间窗口（Time-based）大小 T 秒，按秒聚合当前及过去 T−1 个秒桶。不是每次扫描全部历史，可维护总计数、失败数、慢调用数及总耗时，在旧项/桶淘汰时减掉，加入新结果时加上。读取预聚合值近似 O(1)，计数窗口空间 O(N)，时间窗口空间 O(T)，与时间窗口内实际请求数不直接成正比。并发完成的先后决定结果进入窗口的顺序，不必等于开始顺序。

具体计数场景 A（教学参数）：slidingWindowSize=5、minimumNumberOfCalls=4、failureRateThreshold=50%、slowCallRateThreshold=60%、slowCallDurationThreshold=200ms。失败和慢是独立标签：失败也可慢，慢成功也可统计，非互斥。

| 完成序号 | 结果 / 耗时 | 样本数 | 失败率 | 慢调用率（>200ms） | 状态 |
|---|---|---:|---:|---:|---|
| 1 | F / 50 | 1 | 不判定 | 不判定 | CLOSED |
| 2 | S / 260 | 2 | 不判定 | 不判定 | CLOSED |
| 3 | S / 70 | 3 | 不判定 | 不判定 | CLOSED |
| 4 | F / 300 | 4 | 2/4=50% | 2/4=50% | OPEN（失败率达到阈值） |
| 5 | 新请求到达 | 仍4 | — | — | 拒绝，不记远端失败 |

改条件：前四次都是失败但 min=5，则前4次仍不足样本；第5个真实结果记录后才评估。改成第4次 S/300，失败25%、慢50%（不触发）；第5 S/300 后慢3/5=60%，OPEN，即使失败只有20%。若调用恰好200ms，不达本例严格“大于”慢阈值。注意慢阈值是统计标准，Timeout 才终止等待；可能观察到超时180ms但服务端实际运行500ms，必须明确熔断采样是在 caller/attempt 观察层，不是远程真实耗时。

窗口淘汰场景 B：新实例 min=4，N=5，failure threshold=60%，慢阈值不会触发。六次快速结果 F,S,S,F,S,S。前5次失败2/5=40%，第6次最旧 F 被淘汰，失败变1/5=20%；不是累积2/6，也不是每5次清零。时间窗3秒：t0秒记录2失败，t1秒记录1成功，t2秒记录1成功；t2时失败2/4，若阈值60%则不打开。进入t3秒，t0桶移出，旧结果只剩两次成功，样本不足4。低流量时过大的 minimumNumberOfCalls 与过短时间窗组合，可能永远无法积够有效样本。反之小样本可被偶发错误触发。根据该依赖实际尝试率和恢复时长设定窗口，而非全局套一个百分比。

### 4.3 OPEN 冷却与 HALF_OPEN 恢复推演

假定上述第一次触发 OPEN 的时间为 t=1000ms；冷却500ms；探测许可3，失败比例>=50%或慢比例>=60%重新打开，探测最大等待400ms。假设由下一次请求触发 HALF_OPEN，非自动定时转移。

- t=1200，10个请求全部快速拒绝，不发网络，不因拒绝不断重置冷却。
- t=1500，P1、P2、P3 依次取走3个探测槽；P4 在三次未完成时没有许可。
- 若 P1=成功100ms、P2=失败90ms、P3=成功80ms，全部完成后失败1/3、慢0，教学模型转 CLOSED。
- 若 P1/P2 都失败，P3成功，失败2/3，转 OPEN，从该转移时刻重新计500ms。
- 若 P3 永远不返回而探测最大等待0（在该指南中0表示无此最大等待），可能长期 HALF_OPEN；400ms的有界策略可重新打开，但探测真正占用仍受底层超时与资源隔离约束。

上述是按3个已统计探测结果作最终判断的演示，不承诺所有库的实时状态回调时刻。对于晚完成的旧 CLOSED 尝试、半开超时后迟到结果及强制状态切换，不能让旧探测当作新一代成功或超额归还资格；自研可用 generation 标记许可，维护不同阶段的状态。具体 Resilience4j 版本的晚完成归属需并发测试，不能把教学 generation 模型当成该库内部保证。自动转移关闭时，冷却期过后没有新请求，一般不会仅因时间到了自动产生真实探测。

### 4.4 失败分类与实现 API

不应将调用者自己的取消/隔离拒绝视为供应商 5xx。若窗口有2远端失败、2远端成功、2本地取消，正确忽略本地取消得到2/4=50%；如果当成功计数则为2/6=33.3%；当失败统计则4/6=66.7%。因此 ignore（不进入分子分母）、record failure 和 record success 差别很大。Resilience4j 文档 recordExceptions 指定需要记为失败的异常类型，未列入且未被忽略的异常按其规则可计为成功；ignoreExceptions 则不计成成功或失败。HTTP 503 若客户端将状态码当普通返回，仍需判断结果（或映射成明确异常）才能记作失败。业务拒绝例如余额不足，供应商实际上健康，按契约可计为健康响应；客户端参数校验则应在远端调用之前，不占样本。

以下为 Resilience4j CircuitBreaker Java builder 示意（API 名称由官方在线指南核验；未实际运行该第三方库，不假定项目现有依赖版本）：

~~~java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()
    .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED)
    .slidingWindowSize(5)
    .minimumNumberOfCalls(4)
    .failureRateThreshold(50)
    .slowCallRateThreshold(60)
    .slowCallDurationThreshold(Duration.ofMillis(200))
    .waitDurationInOpenState(Duration.ofMillis(500))
    .permittedNumberOfCallsInHalfOpenState(3)
    .maxWaitDurationInHalfOpenState(Duration.ofMillis(400))
    .automaticTransitionFromOpenToHalfOpenEnabled(false)
    .build();
CircuitBreaker cb = CircuitBreaker.of("recommendation-read", config);
Supplier<Response> decorated = CircuitBreaker.decorateSupplier(cb, remoteCall);
~~~

Response/remoteCall 为应用类型和 Supplier。例子只设置状态与统计参数，不代表默认失败分类适用于生产。手动控制许可时需区分 tryAcquirePermission 返回 true/false；实际调用后正确 onSuccess/onError 记录耗时和结果；已取许可但未开始真实尝试时按版本契约 releasePermission（不得虚构远端失败），且不能对同一许可既 onSuccess 又重复 release。优先库的正确同步/CompletionStage/Reactive decorator，验证取消和晚结果语义；未配置环境不能直接把伪代码当库调用实现。

额外状态如 METRICS_ONLY（只观测不自动保护）、DISABLED/FORCED_OPEN 等有助于小流量校验或运维，但不要用强制关闭代替依赖恢复。切换前看状态和故障证据。

### 4.5 按什么维度建熔断器

假设 payment-charge、recommendation-read 共用供应商域名，但两个 endpoint 后端不同。推荐90%失败并没有证据表明付款失败，按整个 host 一把熔断器会扩大影响；按 capability/operation 及真实共享故障边界分开。若下游数据库整体故障，共享边界的整体上限仍需要。若建100万个 per-user breaker，样本稀疏、内存和指标爆炸，宜按有限操作、区域或相同故障域。单个异常租户应主要靠分类配额/输入隔离。

每个 JVM/Pod 的典型进程内熔断器窗口不同；假设10实例，每个半开3次，则同一冷却结束可能同时产生30次探测。扩容10→20会出现60次探测上限，且新实例通常是新窗口，可能 CLOSED。不是全局“只有3次”。可通过分散探测时间、限制共享边界并发和渐进恢复控制总量；若集中熔断状态，则须设计控制面失效、状态陈旧和误切断的影响，不一定比本地可靠。不能把集群平均失败率直接当某一个 breaker 的本地判断证据。

## 5. Bulkhead：真实资源占用比线程名称更重要

### 5.1 信号量隔离（Semaphore Bulkhead）

Semaphore(2) 初始许可2。R1、R2 用 tryAcquire 各获得一个，availablePermits=0；R3 的非阻塞 tryAcquire 返回 false。设 R1 在100ms 时调用者 timeout，底层拒绝取消、直到500ms工作才结束。若 caller 在100ms归还一个许可，R3立即进入，底层同时仍有R1/R2/R3三项，超过配置2。正确做法是 R1 的实际本地工作/连接生命周期结束才释放；R2若200ms结束，R3此时才可获得许可。许可归还必须恰好一次；获取失败不得 release（Java Semaphore 并不检查拥有者，额外 release 会破坏上限）。

~~~java
if (!permits.tryAcquire()) {
    throw new RejectedExecutionException("dependency saturated");
}
try {
    return blockingRemoteOperation(); // 约定返回时该本地工作/资源已释放
} finally {
    permits.release();
}
~~~

上面是阻塞资源模型，未执行网络代码。异步不能把 return CompletionStage 当作实际执行完毕，而应由真实本地资源释放事件结算；如果 underlying future 本身已先标记取消完成但工作仍在运行，也不能盲目将其 whenComplete 当真完成。可把许可放到实际执行体 try/finally，并明确排队期间未运行的任务无许可或取消后保证归还；线程池上限补充约束。若应用能证明 HTTP stream 已关闭，也仅证明本地 stream 不再占用，并非远端已经停止。对不可取消的已发远端工作，下游必须也有自己的资源/事务时限和限额。

tryAcquire(20,MILLISECONDS) 是有界等待，会阻塞当前线程；还需 <= 剩余 deadline。非公平 tryAcquire 可能插队；公平性需求不能仅靠 semaphore fairness 解决全业务优先级。禁止无限 wait；虚拟线程减轻部分本地线程成本，但不增加远端CPU、连接、文件描述符或数据库锁，异步/虚拟线程仍需隔离。

### 5.2 独立池、队列及拒绝时序

假设推荐有独立 ThreadPoolExecutor(core=2,max=2,ArrayBlockingQueue(2),AbortPolicy)，付款独立池2线程、队列1，底层连接池也分别有容量。推荐的五个任务在没有工作完成前连续到达：

| 请求 | 推荐运行 | 推荐队列 | 结果 |
|---|---:|---:|---|
| R1 | 1 | 0 | 执行 |
| R2 | 2 | 0 | 执行 |
| R3 | 2 | 1 | 排队 |
| R4 | 2 | 2 | 排队 |
| R5 | 2 | 2 | RejectedExecutionException |
| P1付款 | 2 | 2 | 付款池仍可执行P1 |

若 R3 deadline 已在排队中耗尽，出队时检查剩余预算，不再执行远端；池队列任务需要记录提交时间/到期并及时取消或清理过期条目。若 R1/R2 各耗时2s，R3/R4在t=0入队，最早2s才有worker，若请求期限500ms，接收这些任务几乎确定无价值；小队列或拒绝比积压更诚实。设实际完成率10/s，20个前置任务在保持该速率的假设下至少约2s才轮到末尾（估算，不是最坏保证）。改 CallerRunsPolicy 时 R5 在提交线程同步跑，可能占 checkout 请求线程，破坏隔离；只有提交者确实是可放慢的独立生产者才考虑。改无界队列将隐藏过载，堆积任务对象、请求体及超时后仍执行无用请求。

ThreadPoolBulkhead 本身不会限制共享底层资源：即便推荐/付款都有独立线程池，若共用最多2条 DB 连接且推荐占满，付款仍挂在 acquire。反过来若共享网络池中可多路复用（HTTP/2），“连接数”并不等于请求并发，还要限 stream/在途调用。连接获取、队列、worker、远端容量和租户分类必须一起核算。

### 5.3 容量计算及多实例

Little 定律 L=λW 适用于稳定系统的长期平均量。在100请求/秒有效吞吐、平均响应200ms 的稳定期，平均在途=20；如果仍接受100/s而平均耗时2s，需要200在途才能维持该吞吐。实际许可上限40，且每次占许可2s，理想持续完成率约20/s；继续入100/s意味着每秒约80个积压/拒绝，而不是稳定系统仍满足原100/s完成。超载时不能用 Little 定律直接承诺所需容量。

假设数据库连接总安全容量120，管理/其他业务预留20，Checkout 有5 Pod，每个分配 payment=12、report=8，则5*(12+8)=100，正好用满可用100。扩容到8仍用20=160，超100，即使各Pod本地配置没变也会压垮库。需重新分配例如每Pod12条合计96，再分出8+4给核心/非核心，或者使用整体容量协调、池代理和准入控制（核对数据库实际吞吐）。连接预算不是唯一瓶颈，还需验证 query、CPU、锁与IO。若每租户一个池，1000租户即使每池1连接也超过容量；可共享基础池，加分类许可与整体许可，关键业务保留部分份额。固定额度隔离性强但空闲浪费，弹性借用须保证借用任务不会长期占满关键保留量。

嵌套同步池死锁反例：A池2线程，A1/A2各等待B池任务，B1/B2要再提交需要A池运行的子任务，A两线程均阻塞，B也阻塞。timeout 能有限失败，不消除依赖环。拆同步调用、避免持稀缺资源等同池子任务、使用独立执行路径；资源获取顺序一致并设获取上限。

Resilience4j 官方 Bulkhead 模块区分 SemaphoreBulkhead（限制同时执行，maxConcurrentCalls与maxWaitDuration）和 FixedThreadPoolBulkhead（独立线程及有界队列，coreThreadPoolSize/maxThreadPoolSize/queueCapacity等）。示例：

~~~java
BulkheadConfig semConfig = BulkheadConfig.custom()
    .maxConcurrentCalls(2)
    .maxWaitDuration(Duration.ZERO)
    .build();
Bulkhead bulkhead = Bulkhead.of("recommendation-read", semConfig);
Supplier<Response> limited = Bulkhead.decorateSupplier(bulkhead, remoteCall);
~~~

真实客户端与调用类型决定何时释放。第三方 API 片段未执行，接入时锁定依赖，测试同步、CompletionStage/Reactive、超时取消的真实工作生命周期和拒绝异常；不要只看 configured maxConcurrentCalls。Java 真实执行体/取消实验见下文。

## 6. 组合顺序：以真实调用、业务请求和资源生命周期为单位

### 6.1 Retry 放在 Circuit Breaker 内外的区别

令一次逻辑请求底层三次结果依次为失败F、失败F、成功S，每次耗时80ms，退避40/80ms。这里先假设熔断器一直允许（min=10，初始空窗口）、业务允许重试，其他开销为0。记 `X(Y(call))` 为 X 装饰 Y 的调用。

| 配置顺序 | 熔断器收到的样本 | 逻辑结果、时长 |
|---|---|---|
| Retry(CB(call)) | F,F,S，失败2/3，每个80ms | S，360ms |
| CB(Retry(call)) | S，一次360ms，失败0/1 | S，360ms |
| CB(Fallback(call))，首次失败即用缓存 | S（若缓存正常返回且无额外分类） | 缓存成功；真实远端失败被掩盖 |
| Fallback(CB(call)) | F（若真实失败且在记录范围） | 缓存成功；依赖失败仍可见 |

若慢阈值200ms，第二种记录慢成功、第一种三次都不慢；不能把两者的 slow call rate 拿来直接比较。改成 min=2、failureThreshold=50%，初始窗口为空：第一种在第2次失败后已 OPEN，第3次申请被拒绝，逻辑请求不能获得假定的 S；不要再对 CallNotPermittedException 紧密重试。第二种在重试内部没有逐次熔断检查，可能按计划执行第三次并记录一个成功。并不是 CB 外层一定不合理：可用于观测整个业务操作的可用性，但若目标是供应商保护，应独立观察真实出流与每次尝试的失败，不能混用指标。

Timeout(Retry(call)) 若实现覆盖总逻辑等待，期限200ms时：第一尝试结束80、等待40、第二尝试开始120，至200ms总期限结束，无第3次；第二次的远端真实工作是否结束另查。Retry(Timeout(call)) 若每次最大等待200ms、三次及退避40/80，理论上至720ms才结束；若无外层 deadline 会超过例如300ms的业务时限。实际装饰器是否中断调度/客户端，需看 API；仅 Future.orTimeout 不保证内部 Retry 停止安排尝试。所以在 retry loop 自身检查 deadline 仍必要。

### 6.2 明确许可生命周期，别让本地拒绝污染依赖统计

本章采用一种具体策略，逻辑请求可另有入口准入，而每一次实际尝试独立申请资源（退避期间不持有已结束尝试的许可）：

~~~text
入口限额/业务 deadline
  -> retry loop（最大次数 + 重试额外流量预算 + 剩余时限）
      -> attempt bulkhead（获取失败：本地拒绝）
      -> breaker 申请许可（拒绝：归还未使用的 bulkhead 许可）
      -> 在真正开始前再检查 deadline
      -> transport timeout + remote work
      -> breaker 记录该次观察结果或按契约归还未使用资格
      -> 真实本地资源释放事件：结算 bulkhead 许可
      -> 判断下一次：未知是否已执行？旧尝试是否仍在途？
  -> 业务 fallback / 持久恢复 / 明确失败
~~~

这是状态流程而非可运行库代码。同步阻塞的正常结束由 try/finally 结算；异步取消要求底层有真实资源结束信号，必要时将许可放到实际执行体内部。区分异常路径：

| 事件 | attempt 资源许可 | breaker 资格和统计 | 是否启动网络 |
|---|---|---|---|
| 等许可超时 | 未取得，不归还 | 未申请，不统计下游 | 否 |
| 取得资源但 breaker OPEN | 归还 | 拒绝，不记远端失败 | 否 |
| 两种许可均取得，启动前 deadline 到期 | 归还 | 按 API 归还未使用资格 | 否 |
| 已发出但 caller 超时 | 真实本地占用结束才归还 | 按已定义的 attempt 观察层、异常规则结算一次 | 是 |
| 成功/确定失败 | 占用结束后归还 | 上报一次结果 | 是 |

如果先取得 breaker 许可再排 bulkhead 队列，半开探测资格可能被长排队占住；期间状态也可能已改变。可在队列后、实际尝试前重新进行有效准入，并遵守具体版本许可释放规则。反过来先取 bulkhead 会在 OPEN 时短暂占有许可，需快速归还。并发状态变化不代表可以撤回已放行请求。若要在整个逻辑请求级限制积压，可增设 logical bulkhead（其许可跨重试/退避持有），不要用它替换真实 worker/stream 上限。后者限制物理工作数，前者限制挂起请求内存与定时任务。

Rate Limiting 是限制时间窗口或长期流量速率，Bulkhead 是限制同时在途数。例如速率10/s，单次占用10s，仍可能有100项在途；限制并发10则在此条件下持续吞吐约1/s。两者互补，具体算法见下一章。本地限流/隔离拒绝不应在同一层立即循环重试，否则保护形同虚设。

### 6.3 Fallback：业务事实是否允许替换

虚构推荐查询在 t=0 时主依赖不可用，本地有两份缓存：A 生成于120秒前，B 生成于360秒前。产品契约允许最多300秒的推荐陈旧度且不含个性化隐私内容：可以返回 A（显式 degraded=true、age=120s、reason=dependency_timeout），不能取 B 冒充最新；无 A 则显示精简模块或明确暂不可用。缓存未命中不是“用户无商品”。实际价格、库存批准、权限、付款状态不是推荐，不能按同一规则取旧数据。

授权反例：用户 t=0 有权限，t=30s 被撤权，t=40s 权限服务不可用。如果用上次 allow 作为一般降级，撤权无法生效。高风险操作应拒绝或待确认；只有已明确接受撤权传播延迟的业务，且有可验证、未过期的授权租约时才按该租约处理，而不是任意旧缓存。付款未知亦不能返回 success、failed 或默认0金额；结果须有外部交易证据。

Fallback 也消耗时间与资源。假设主推荐失败流量100/s，备用最多20/s（固定能力假设）；把全部100/s转发会造成至少80/s积压/拒绝。可让至多20/s进独立备用，剩余80/s走本地合规缓存或精简结果；备用并发和等待预算单独上限，主备都失败时仍能如期返回明确降级。对于同一缓存 key 被100个请求同时 miss，可用 per-key single-flight（只创建一个加载任务，其余共享结果）；每个等待者仍有独立 deadline，不应因为其中一人超时就必然取消所有人共享的加载。同时限制不同 key 的总加载并发，防止高基数请求穿透。TTL 到期可加分散抖动；缓存 age、来源、fallback 类型和原失败原因须区分，不能让所有200都变成健康指标。

### 6.4 完整结算 Scenario：前台结束不等于业务结束

沿用第2.2节预算；假设 Checkout 在送出付款前持久化 operation=P7、库存 reservation=R7 (到期 t=30s)、稳定供应商幂等键 PAY-7。供应商契约：相同键和相同金额/币种只产生一次交易，并能按键查询，且覆盖完整恢复窗口。若契约不成立则不能按此示例重试。

| 时间 | Checkout 观察与动作 | 供应商/库存事实 |
|---|---|---|
| t=320 | 库存预留后发 PAY-7 | 付款可能尚未处理 |
| t=420 | 尚未收到响应 | 供应商已扣款并存 PAY-7 结果（假设） |
| t=500 | 第1次等待超时；UNKNOWN | 响应可能丢失，扣款未撤销 |
| t=540 | 退避40后复用 PAY-7 发第2次 | 若允许并行重复安全、额度及资源有余；供应商返回原交易或正在处理 |
| t=720 | 第2次仍超时 | 不因超时生成新键 |
| t=720 | 剩180ms、退避80后不足120；不再尝试 | 准备返回 PENDING/P7 |
| t<=1000 | 返 P7 和查询入口；推荐若超时走合规缓存 | 库存规则继续由持久任务处理 |
| t=3s | 恢复 worker 按 PAY-7 查询到已付款 | 将 P7 确认为 PAID，按契约提交库存并推进订单 |

如果改变一个条件：查询在 t=31s 才确认已扣款，R7 已过期且库存被其他订单占有。不能直接把订单标记可发货；按持久状态机尝试重新预留（必须真正成功），否则发起一次有自身幂等键的退款/人工确认，记录退款是否完成。若供应商查询仍 UNKNOWN，不能据此再扣钱，也不能先释放库存又保证订单必然发货；需明确预留到期、延长/释放政策及迟到成功的补偿。前台 deadline 是即时响应约束，后台有自己的截止点、持久工作记录和有界重试，不是无限续命的前台线程。事务和消息恢复细节在 [Saga](../03-分布式数据一致性/02-Saga编排、事件协同与补偿事务.md) 等一致性章节讨论，此处只要求弹性机制保留未知事实与恢复身份。

改条件：推荐故障使其池2+2全部占用，付款的独立资源仍有可用许可；推荐熔断达到样本门槛后拒绝新调用，不能打断付款。若付款自身的实际占用达上限，必须在发新交易之前快速拒绝/让既有 P7 保持待确认，不能为了即时返回200而偷偷转备用供应商。如果 T1 早已扣款，备用供应商 T2 的新键可能再次扣；仅当有确定的原交易未生效证据以及跨通道去重/结算政策才可切换。

## 7. 排障：区分被接受、真实启动、真实完成和业务最终结果

假想同一10秒观测窗，所有首次请求、额外尝试均从同窗开始；传输真实启动 1,080 次（1,000 首次 + 80 重试）、得到900个明确结果，本地已向另180个调用者报超时。其中150个本地执行体已经退出，30个仍在后台占资源；窗口末没有其他旧工作。则：

- 出流放大=1,080/1,000=1.08；不包含从未发往下游的 CB 或 bulkhead 拒绝。单独记录准入拒绝。
- 观察层已收到1,080个 attempt 结局（如约定 timeout 为结果），实际本地退出1,050，残留30；不能只看 Future.done 数目。跨窗口要用 gauge 和 inflight 的开始/退出增减，而非简单相减不同 cohort 的计数。
- 如果 100 个逻辑请求走缓存降级并按 HTTP 200 回应，依赖错误指标不应因此减少。业务 PAID、明确失败、PENDING、可选 degraded 独立统计，分母为适用的逻辑请求数，而不是混入重试后的1,080。

排查顺序：

| 观测 | 推断与下一步证据 | 不该直接做的动作 |
|---|---|---|
| pool acquire P99=300ms，已占连接=20/20，服务端耗时P99=40ms | 连接池前在等；查看慢 body、泄漏、实际释放事件及每 Pod 配额 | 只提高 read timeout |
| queue age=800ms、用户 deadline=500ms | 队尾已不可能按时完成；查队列入/出、expired-before-start、真实完成率 | 无限扩大队列 |
| attempt timeout多、实际在途30长时间不降 | 取消与实际资源释放脱节；查 worker/stream/DB语句，做中断/断连实验 | 将 caller timeout 的任务当作容量归还 |
| breaker OPEN、remote start骤降、下游5xx仍多 | OPEN 是保护；检查依赖健康、配置分类及有界探测的结果 | 强制全量 CLOSE |
| 备用请求100/s、容量20/s | 降级引发第二次过载，查 fallback-budget-exhausted、缓存年龄 | 继续把所有流量导向备用 |
| SDK/网关重试不可见 | 逻辑和下游 span 计数对不上；检查代理配置、attempt_index、实际出流 | 仅看应用的 maxAttempts |

故障注入计划要覆盖 DNS/TLS/连接获取、远端提交后丢响应、慢工作忽略取消、多实例重试同步、推荐悬挂、主备同时失败、取消/隔离拒绝分类、扩容后的总连接与半开探测。分别记录注入的时刻/数量、用户结果、真实在途曲线、最终交易证据及恢复后的压力。使用有界隔离实验而非生产支付，模拟器不能证明真实网络/驱动的释放行为。下一节仅运行可在本地证明的机制。

指标 label 用有界的 dependency/operation/outcome/attempt type/stage；订单 ID、任意用户 ID 不应成为无限基数 label，按受控日志或 trace 关联，敏感载荷不记录。发布前明确库版本、实际装饰顺序、预算和回滚配置，小流量比较上述计数、资源和业务正确性，不能仅比对 HTTP 200。

## 8. 可复现实验：先验证本地语义，再验证实际客户端

以下两份完整独立程序已在临时隔离环境执行，未访问网络或生产系统。环境：OpenJDK 21.0.13.1、Python 3.12.16，2026-12-31。Java 用单个许可使“错误归还”的反例可直接观察；用 CountDownLatch 固定关键时序，而非靠 sleep 猜线程调度。测试刻意忽略一次中断且由有限时长的 latch 释放，这不是推荐的生产取消写法。

### 8.1 Java：Future 取消不是 worker 退出；独立池拒绝边界

保存为 ResilienceLab.java，执行 `java ResilienceLab.java`（JDK21 source-file mode）。

~~~java
import java.util.concurrent.*;
import static java.util.concurrent.TimeUnit.MILLISECONDS;
import static java.util.concurrent.TimeUnit.SECONDS;

class ResilienceLab {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static void waitFor(CountDownLatch latch) throws Exception {
        check(latch.await(3, SECONDS));
    }
    static ThreadPoolExecutor pool(int workers, int queue) {
        return new ThreadPoolExecutor(workers, workers, 0, SECONDS,
            new ArrayBlockingQueue<>(queue),
            new ThreadPoolExecutor.AbortPolicy());
    }
    public static void main(String[] args) throws Exception {
        var permits = new Semaphore(1);
        var started = new CountDownLatch(1);
        var interrupted = new CountDownLatch(1);
        var release = new CountDownLatch(1);
        var exited = new CountDownLatch(1);
        var executor = Executors.newSingleThreadExecutor();
        try {
            Future<?> f = executor.submit(() -> {
                check(permits.tryAcquire());
                started.countDown();
                try {
                    // Deliberate non-cooperative task, bounded by the test.
                    while (true) {
                        try {
                            check(release.await(5, SECONDS));
                            break;
                        } catch (InterruptedException ignored) {
                            interrupted.countDown();
                        }
                    }
                } finally {
                    permits.release();
                    exited.countDown();
                }
            });
            waitFor(started);
            try {
                f.get(20, MILLISECONDS);
                throw new AssertionError("expected timeout");
            } catch (TimeoutException ex) {
                check(!f.isDone());
                System.out.println("get timeout, future still incomplete");
            }
            check(f.cancel(true));
            waitFor(interrupted);
            check(f.isDone() && f.isCancelled());
            check(exited.getCount() == 1 && !permits.tryAcquire());
            System.out.println("cancelled future, real permit unavailable");
            release.countDown();
            waitFor(exited);
            check(permits.tryAcquire());
            permits.release();
            System.out.println("worker exited, permit available");
        } finally {
            release.countDown();
            executor.shutdownNow();
            check(executor.awaitTermination(3, SECONDS));
        }

        var recommendation = pool(2, 2);
        var payment = pool(2, 1);
        var running = new CountDownLatch(2);
        var finish = new CountDownLatch(1);
        Runnable hold = () -> {
            running.countDown();
            try {
                check(finish.await(5, SECONDS));
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };
        try {
            recommendation.execute(hold);
            recommendation.execute(hold);
            waitFor(running);
            recommendation.execute(hold);
            recommendation.execute(hold);
            check(recommendation.getQueue().size() == 2);
            try {
                recommendation.execute(hold);
                throw new AssertionError("expected rejection");
            } catch (RejectedExecutionException expected) {
                System.out.println("recommendation R5 rejected, queue=2");
            }
            check(payment.submit(() -> 7).get(3, SECONDS) == 7);
            System.out.println("independent payment returned 7");
        } finally {
            finish.countDown();
            recommendation.shutdown();
            payment.shutdown();
            check(recommendation.awaitTermination(3, SECONDS));
            check(payment.awaitTermination(3, SECONDS));
        }
    }
}
~~~

实际输出（退出码0）：

~~~text
get timeout, future still incomplete
cancelled future, real permit unavailable
worker exited, permit available
recommendation R5 rejected, queue=2
independent payment returned 7
~~~

前3行证明等待超时未自动取消、显式取消后 Future 立即进入终态但许可仍不能取得，直到执行体真正退出。最后2行在 R1/R2 被 latch 阻塞、R3/R4 已排队的初始状态下，验证 R5 被拒绝且付款可独立执行。若换共享2线程池且队列已满，付款也会被拒绝；若改无界队列且工作持续阻塞，R5 会进入队列但没有及时完成的保证。场景推演未另外执行这些变体。

### 8.2 Python：预算与熔断阈值的确定性算术实验

保存为 resilience_lab.py，执行 `python3 resilience_lab.py`。这是第2.2、4.2、4.3节的简化教学模型，非 Resilience4j 实现；不验证冷却定时器、并发、实际装饰器、具体版本的状态回调或迟到结果归属。

~~~python
from collections import deque

def plan(second_delay):
    stop = 900
    t = 320 + 180 + 40 + 180  # first two attempts and first backoff
    remaining_after_delay = stop - t - second_delay
    return (t, remaining_after_delay,
            min(180, remaining_after_delay)
            if remaining_after_delay >= 120 else 0)

assert plan(80) == (720, 100, 0)
assert plan(20) == (720, 160, 160)
print("deadline:", plan(80), plan(20))

def state(window, minimum=4):
    if len(window) < minimum:
        return "CLOSED"
    failures = sum(not ok for ok, ms in window)
    slow = sum(ms > 200 for ok, ms in window)
    n = len(window)
    return ("OPEN" if failures * 100 >= 50 * n
            or slow * 100 >= 60 * n else "CLOSED")

w = deque(maxlen=5)
states = []
for item in [(False, 50), (True, 260), (True, 70), (False, 300)]:
    w.append(item)
    states.append(state(w))
assert states == ["CLOSED", "CLOSED", "CLOSED", "OPEN"]
print("count window:", states)
w[-1] = (True, 300)
assert state(w) == "CLOSED"
w.append((True, 300))
assert state(w) == "OPEN"  # 3/5 slow, only 1/5 failed
print("slow window: OPEN at 3/5")

# Evaluate exactly three recorded probe outcomes, not a full library state machine.
p1 = [(True, 100), (False, 90), (True, 80)]
p2 = [(False, 100), (False, 90), (True, 80)]
assert state(p1, 3) == "CLOSED"
assert state(p2, 3) == "OPEN"
print("half-open:", state(p1, 3), state(p2, 3))
~~~

实际输出（退出码0）：

~~~text
deadline: (720, 100, 0) (720, 160, 160)
count window: ['CLOSED', 'CLOSED', 'CLOSED', 'OPEN']
slow window: OPEN at 3/5
half-open: CLOSED OPEN
~~~

这里 remaining=100时不发第3次，抽到退避20后则允许160ms；第4次结果引发失败率50%的熔断，改成成功且增加慢样本，失败率不达阈值但慢比例达到60%仍触发 OPEN。三个半开结果分别给出1/3与2/3失败率。没有执行真实 Resilience4j、HTTP/JDBC/gRPC、DNS/TLS、供应商付款、故障注入或集群压测；上线必须按第7节的计划对锁定的客户端和库验证，不能用这两个本地程序替代集成测试。

## 9. 面试练习：完整回答与连续追问（非公司官方题）

### 9.1 Timeout：为什么多个100ms配置不能保证100ms响应？

**答：** 连接获取、连接建立、请求发送、响应首字节、body读取、退避可能是先后各自等待。假设连接池等60ms、建连80ms、响应90ms，都低于各100ms局部时限，仍共230ms（忽略其他阶段）。全链需从入口建立 deadline，以剩余预算再缩短局部等待。读空闲超时也可能被连续的小块响应不断重置；流式 body 的消费应有明确空闲和总生命周期限制。

**追问：下游平均20ms，设30ms可行吗？** 平均值不足以得知误超时比例；看尾分布、冷连接、排队和被超时截断数据。若99%在80ms内、端到端只剩120ms，80ms是一个可试验起点，而非由平均20ms直接推出。设置太短可能造成额外重试反而变慢。

**继续：Future.get 超时后能否确定未执行？** 不能。等待超时只抛出 TimeoutException，不取消任务；cancel(true) 也只是尝试中断，远端提交独立。应从真实执行结束和交易状态分别证明，不能混为一个信号。

### 9.2 Retry：三层各重试3次，底层几次？

**答：** 先确认“3次”是总尝试还是额外重试。三层均总3次，完整失败路径最多3^3=27；首次再重试3次则4^3=64。预算与错误分类可使实际数字下降，但不能依赖偶然提前超时。应由能维护业务幂等与截止时间的一层拥有重试权，控制代理及SDK额外出流。

**追问：总尝试3次、每次120ms、退避40/80，300ms业务预算还能跑满吗？** 至多480ms，且未含清理和排队；在300ms情况下要用实际剩余与清理余量裁剪，可能两次即用尽；第三次不能无条件开启。

**继续：429 Retry-After=1秒但只剩200ms？** 不应立即重试或等1秒后继续这个请求，应给当次结果或稍后处理的明确契约；若后台有持久化任务及独立预算，可定时恢复。抖动只能分散到达，不能突破服务端等待建议。

### 9.3 CB：窗口、并发和半开

**答：** 计数窗口收集最近N个已记录结果，最小样本数控制何时作判断，并非N个并发许可；CLOSED 时即使100在途尚未完成也可能都准入。失败率或慢比例达阈值后 OPEN 拒绝新调用；原有在途仍可能占资源。冷却后 HALF_OPEN 按有限许可探测，评估失败/慢结果并限制探测总时限。

**追问：10实例各半开3次，是全局3次吗？** 若每实例独立，最坏同时30次；扩容20实例就是60次。应依据共享依赖的上限限制总探测压力，避免同步冷却与恢复洪峰。

**继续：2远端失败、2成功、2本地取消，失败率是多少？** 忽略本地取消是2/4=50%；把它计成功是2/6；计失败是4/6。要区分依赖健康与本地准入，不应一概 record 或吞成成功。

### 9.4 Bulkhead：为何异步或虚拟线程仍需隔离？

**答：** 线程是否阻塞不决定连接、stream、远程执行和内存是否占用。信号量限制同时执行，独立池隔离阻塞调度；两者都必须计真实资源。两线程两队列中前4任务已接收，第5在 AbortPolicy 下拒绝；对付款的独立资源边界允许其继续工作。

**追问：caller 超时后许可何时归还？** 实际本地占用结束。若早释放，旧任务与新任务可同时运行，实际并发越界。异步 CompletionStage 取消完成不必然表示 worker 或连接已释放，须按真正资源生命周期结算，远端另外自限。

**继续：8 Pod 每个20连接，DB预算100，怎么扩？** 需要160超过上限，应将每Pod总配额降到例如12（96），按支付/报表分配8+4，再压测容量；扩容之前核算总连接，不能只提升 maxPoolSize。

### 9.5 如何选择装饰器顺序？

**答：** 先明确统计单位和资源范围。整体 deadline包住逻辑请求，Retry loop每次检查时间/预算，实际尝试通过 CB 与 Bulkhead 并正确结算许可，退避不占已结束尝试的许可；变成 CB(Retry(call)) 会只统计最终结果。F,F,S 组成逻辑成功，但依赖尝试失败2/3，若保护目标是下游健康就不能隐藏失败。

**追问：CB 已 OPEN，Bulkhead 先拿到许可怎么办？** 不发网络，立即归还未使用的资源许可，并记录本地 CB 拒绝；如果实际拿到半开资格但启动前截止，则按库契约释放未使用资格，不报虚假失败，不重复释放。

**继续：fallback 成功会令 breaker 误判吗？** 如果 fallback 把异常吞在 breaker 内部且无额外分类，可能只看到成功。推荐用外部业务降级处理并独立记录原依赖失败、逻辑结果、缓存年龄。

### 9.6 付款超时如何恢复？主备能否切换？

**答：** 将付款请求与稳定键 PAY-7 持久化；结果丢失时外部可能已扣款，返回 PENDING 与原 operation_id。在幂等契约允许且预算充足时复用原键，否则查询/持久化恢复。绝不能用另一个键“补救重试”。前台结束不自动取消交易；若迟到成功且预留过期，由状态机处理重新预留失败、退款或人工确认。

**追问：推荐超时可用旧缓存，付款/权限也这样吗？** 推荐若契约允许一定陈旧度可降级；付款状态要求外部证据，撤权后的敏感路径也不能默认允许。只有明示可接受的未过期授权租约才允许相应缓存语义。

**继续：切另一家付款供应商就能恢复可用性吗？** 原供应商已扣款但超时时，新供应商再次扣款会重复；必须有原交易未生效的确定证据且有跨通道去重/结算政策。降级是减少非必要能力或提供诚实的替代结果，不是制造业务事实。

## 10. 扫雷自测（含答案和推理）

| 题目 | 答案与推理 |
|---|---|
| read idle=100ms，服务端每90ms发一个字节；全响应一定100ms内结束？ | 否。若每次读取重置空闲计时，则一直不违反100ms空闲上限；需单独总时限。 |
| t=720、依赖截止900、退避80、最小120，是否发第3次？若实际抖动20？ | 前者只剩100，不发；后者剩160，可用单次上限160，但仍要核对幂等、旧尝试与额外流量额度。 |
| 1000首次请求，严格窗口额外预算10%，200个请求各需两次额外调用，最多几次额外？ | 100，不是400；按原始1,000次乘10%，原始+额外最大1100。令牌桶允许边界突发，口径不同。 |
| N=5、minimum=4、失败阈值50%，前3个失败，是否立即 OPEN？ | 不到最小样本，不按失败率打开。第4个即使成功，3/4也会达到阈值。 |
| min=4，慢阈值60%，耗时50F,260S,70S,300S,300S，何时 OPEN？ | 第4个时失败1/4、慢2/4，均未达；第5个慢3/5=60%，OPEN，尽管失败仅20%。 |
| 滑动窗口最近5次 F,S,S,F,S，之后 S；假定阈值未触发，失败率？ | 最旧 F 被淘汰，1/5=20%；不是累积2/6。 |
| 半开3个探测槽已用完，另一个请求到来；OPEN/拒绝会杀旧请求吗？ | 新请求被拒绝，没有网络调用；已有请求仍可能执行。所有探测需个别时限和总探测边界。 |
| 40许可、每项耗时2s，持续100/s进入时系统能稳定完成100/s吗？ | 理想饱和吞吐约40/2=20/s，所以每秒约80项需要拒绝或积压；无限队列不是容量。 |
| R1/R2都在2线程池运行，2队列已放R3/R4，R5 改 CallerRunsPolicy 后怎样？ | R5 可能在提交线程执行；它绕开 worker/queue 的隔离，若提交者为付款路径线程则有传播风险。 |
| 异步回调刚因取消完成，但 worker仍在执行，释放 Semaphore 安全吗？ | 不安全。该 worker 仍占真实资源，必须等真实占用终止并确保恰好释放一次，实验已验证这个区别。 |
| 100/s主失败，备用20/s且无本地缓存，全量切备用？ | 至少80/s不能被持续处理，需按容量准入并显式降级/失败；备用也有独立限时，不能无限排队。 |
| 改成 CB(Fallback(call))，缓存总命中，CB 失败率会真实吗？ | 若 fallback 返回普通成功且未分类，观察不到原始错误；应分离原尝试与降级指标，明确装饰顺序。 |
| breaker 关闭了但核心接口仍失败，先看什么？ | 查看本实例实际准入、连接/队列、实际依赖结果和真实在途占用；关闭仅表示反馈状态允许，不证明容量/网络健康。 |

## 11. 面试前速记

- Deadline 管整个时间预算；每一段等待、退避、fallback 都消耗它；Timeout 不等于未执行。
- Retry 先判断瞬时/重复安全，再计算实际剩余、次数、额外流量；多层按乘法放大；Jitter 不替代限额。
- CB 以完成样本反馈控制新调用，窗口不等于并发；CLOSED/OPEN/HALF_OPEN，失败和慢是独立标签。
- Bulkhead 隔离真实许可/线程/连接/队列；总资源预算跨实例，取消完成不等于实际释放。
- 组合顺序决定观察分母、总时限、许可释放；本地拒绝别污染远端失败率。
- Fallback 有业务正确性和容量边界，付款 UNKNOWN 保留原身份；不要以第二个副作用换假成功。
- 先看实际启动/完成/残留、队列年龄和最终业务状态，再调配置。

## 12. 官方核验来源与版本边界

核验日期：2026-12-31。Resilience4j 在线指南持续变化，不宣称本库锁定了某个依赖版本；示例均显式设置教学参数，生产接入需记录实际版本并按该版文档/测试确认。

- [AWS Builders’ Library：Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)：工程机制、重试放大、超时与抖动，非统一客户端契约。
- [gRPC Deadline 指南](https://grpc.io/docs/guides/deadlines/)：设置截止时间、传播与取消。
- [RFC 9110 §10.2.3 Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)：HTTP 等待建议的秒数/日期语义。
- [JDK21 HttpClient.Builder](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.Builder.html)、[HttpRequest.Builder](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html)：连接和请求超时边界。
- [JDK21 Future](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html)、[CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)：等待、取消与超时完成。
- [JDK21 Semaphore](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html)、[ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)：许可、队列、拒绝及线程池行为。
- [JDK21 JDBC Statement](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Statement.html)、[Connection](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)：查询超时与网络时限、驱动边界。
- [Resilience4j Retry](https://resilience4j.readme.io/docs/retry)、[CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)、[Bulkhead](https://resilience4j.readme.io/docs/bulkhead)：尝试数、分类、窗口与状态、信号量及线程池配置。
- [Resilience4j IntervalFunction 源代码](https://github.com/resilience4j/resilience4j/blob/master/resilience4j-core/src/main/java/io/github/resilience4j/core/IntervalFunction.java)：核对间隔函数从1起算和毫秒返回值（上游 master 查阅时的定义，非固定依赖版本承诺）。
