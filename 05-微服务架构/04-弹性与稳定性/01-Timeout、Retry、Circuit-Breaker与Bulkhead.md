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

若 client 已超时而 underlying 未结束，不能按 caller Future 完成时刻释放真实在途许可，否则又接入新任务。第4节和实验会展示这个问题。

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

Resilience4j Retry 在线指南中还有 retryOnResultPredicate、retryExceptionPredicate、ignoreExceptions 及 intervalFunction/intervalBiFunction；结果值/异常都可做资格判定。maxAttempts 与间隔配置本身不承载跨实例预算或端到端 deadline；业务需外层封装，并为当前依赖版本显式记录配置、锁定版本测试，不能把库默认“异常都重试”当业务策略。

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

以 Resilience4j 在线 CircuitBreaker 指南的行为为参考（后文配置显式设置而非默认）。计数窗口（Count-based）大小 N 只保留/聚合最近 N 个已统计结果；时间窗口（Time-based）大小 T 秒，按秒聚合当前及过去 T−1 个秒桶。不是每次扫描全部历史，可维护总计数、失败数、慢调用数及总耗时，在旧项/桶淘汰时减掉，加入新结果时加上。读取预聚合值近似 O(1)，空间 O(N/T)，与时间窗口内实际请求数不直接成正比。并发完成的先后决定结果进入窗口的顺序，不必等于开始顺序。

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

<!-- WIP: 以下为尚待复审原始章节 -->
## 六、组合顺序：以执行语义定义，不背一条箭头

原先“Deadline → Bulkhead/Rate Limit → Circuit Breaker → Timeout → 受控Retry”只能表达涉及哪些机制，不能当作通用嵌套顺序。如果Timeout包住Retry，它可能限制所有尝试总时长；若Retry包住Timeout，每次尝试有独立时限。两者效果不同。

本文选择一种明确策略：整个逻辑请求受Deadline约束；每次尝试分别受并发隔离和熔断限制；一次尝试结束后释放许可，再退避；只有符合重试分类且有额度时才继续。业务要求保持全请求并发份额时，也可以在Retry外层再加逻辑请求隔离，但要接受退避期间占用名额的成本。

```text
execute(request, deadline):
  validate and establish stable business idempotency key
  for attempt from 1 to maxAttemptsIncludingFirst:
    require remainingBudget > cleanupReserve
    acquire attemptBulkhead within remainingBudget
    try:
      acquire circuit permission, otherwise fail fast
      try:
        call dependency with attemptTimeout <= remainingBudget - reserve
        record real attempt outcome to circuit
      finally:
        settle circuit permission according to library contract
    finally:
      release underlying-resource permit when actual occupancy ends

    if result succeeded or error not retryable: return result
    if no retry budget or too little time: stop
    await cancellable bounded backoff with jitter
  return explicit failure or unknown-result status
```

这是流程伪代码；异常分类、异步完成回调与资源清理由具体实现完成，不可当作可编译代码。熔断许可拿到后若调用未真正开始，应按库契约归还/取消，而不是伪造下游失败；许可已结算也不能重复归还。

Rate Limit限制单位时间进入量，Bulkhead限制同时在途数，两者不等价。可以先检查熔断再拿隔离许可以减少排队，也可以先取得隔离资格再请求熔断许可；前者需要处理排队期间状态变化，后者在熔断打开时会有少量获取开销。关键是拒绝不被重试风暴放大、许可不泄漏、实际下游尝试有一致统计口径。

熔断包在Retry外时可能只看到最终逻辑结果，前两次失败被第三次成功隐藏；包在每次尝试外时能看到实际依赖压力。Fallback若放在熔断内部把错误转成功，也可能掩盖事故。应分别记录attempt结果、logical request结果与degraded结果，不要用装饰器顺序意外改变运维事实。

## 七、Fallback：返回替代能力必须符合业务语义

降级（Fallback）只在业务允许时提供旧缓存、默认值或精简功能。推荐模块可显示通用热门项，库存展示可标“信息暂不可用”；实际付款授权、权限校验不能因为依赖失败默认成功。

过期缓存（Stale Cache）应带数据时间和最大可接受陈旧度，区分“查询不到”与“查询失败”。陈旧价格、库存或权限不能用于批准不可逆操作。若无符合边界的数据，应明确失败或待确认，不伪造0余额、0库存等会误导用户的默认值。

Fallback本身也可能调用数据库或备用供应商，因此需要独立预算、并发上限和故障隔离。若主依赖失败后所有流量打到容量更小的备用，降级会成为第二次雪崩。备用能否承接全部流量、是否只服务核心请求，应提前验证。

缓存加载要避免大量请求同时穿透；可以合并同键加载并设置有界等待，但不能用无限锁等待抵消Deadline。需要标注degraded状态、触发原因及缓存年龄，并让监控区分正常成功与降级成功，否则业务看起来200全绿，真实故障持续被隐藏。

## 八、完整结算场景：从业务时限到恢复

虚构结算流程包含库存预留、付款和推荐展示。总预算1秒；推荐为可选，付款为核心。服务为付款和推荐分别设置并发与连接边界；推荐超时可用不含个人数据的通用列表，付款超时则返回操作ID和“处理中”，以原付款键继续查询确认。

库存预留有到期时间，但付款未知时不能简单释放库存又允许发货；需用持久状态机协调迟到付款、预留过期与补偿。前台请求Deadline结束并不等于整个业务流程取消。长期恢复任务有独立持久化状态和重试策略，不能让一个后台线程无限继承已过期的用户请求。

若推荐依赖慢调用升高，熔断快速拒绝并切换合规Fallback；推荐线程/许可不能占付款资源。付款依赖过载时先限制新受理量及重试额度，不把全部请求都变成三次尝试。成功、拒绝与未知结果分别计数，用户刷新沿用原操作身份，防止“补救重试”变成第二次付款。

此场景的目标是把错误影响控制在相关能力范围，而非保证所有故障下订单都能成功。架构取舍需要业务确认：宁可暂时少显示推荐；付款正确性优先于即时显示最终结果；接收能力不足时明确拒绝优于接受后无限排队。

## 九、验证与排障：看真实工作量，不只看返回码

| 故障实验 | 验收重点 |
|---|---|
| DNS/TLS/连接池获取变慢 | 总Deadline覆盖预期阶段，能定位耗时来源 |
| 下游提交后丢响应 | 保留未知结果和幂等身份，不重复副作用 |
| 慢请求忽略取消 | 实际在途量受底层资源边界约束，不假释放许可 |
| 大量实例同时失败 | Jitter和重试预算限制额外流量，半开探测有界 |
| 推荐完全挂起 | 付款仍有资源，队列有上限且过期任务不执行 |
| 主备同时失败 | Fallback也按时结束，不返回伪成功 |
| 本地取消/隔离拒绝 | 不污染供应商失败率，许可最终归还 |
| 扩容与配置变更 | 总连接、探测流量和窗口重置影响可解释 |

本文仅静态检查，未执行这些实验。实现后应在隔离环境进行并发、取消与故障测试，记录资源释放和副作用证据；用只会sleep的模拟器不足以验证真实客户端的取消和连接释放。

至少观测逻辑请求率、实际尝试率、重试放大倍数、连接获取时间、队列长度与年龄、实际在途量、超时阶段、熔断状态与拒绝、半开探测、Bulkhead拒绝、Fallback次数与陈旧度。重试放大倍数可定义为实际依赖调用数/首次逻辑调用数，并明确窗口和分母。

故障时先查“在哪等”和“还有多少真实工作未结束”，再看重试与熔断配置。熔断打开通常是症状或保护动作，不应只手工强制关闭；先确认依赖容量、网络、连接泄漏和恢复证据。调大超时或队列可能延长排队并扩大故障，调小又可能触发更多重试，必须同时评估。

指标标签避免使用订单ID、任意租户ID等无限高基数字段；具体请求用受控日志和链路追踪定位，敏感载荷不写入。策略变更小流量发布，保留回滚参数，记录库版本与装饰器顺序，以便重现实测结果。

## 十、面试完整回答与深入追问

### 1. 如何设置微服务超时与重试？

**回答示例：**“先从业务端到端Deadline分配预算，覆盖排队、建连、TLS、读取、退避与清理。每次尝试用剩余预算限制，重试只给瞬时且重复安全的操作，复用业务幂等键。明确总尝试数、指数退避、Jitter和重试预算，并盘点SDK和网关，避免多层相乘。付款超时按未知结果处理，不能认为下游没执行。”

**追问：下游平均20ms，设30ms可以吗？** 不能据平均值决定。要看尾延迟、冷连接、业务误超时容忍度与剩余预算，观察被超时截断的请求，避免误超时引发重试放大。

### 2. 有Timeout为什么还要熔断与Bulkhead？

**回答示例：**“Timeout限制一次等待，但在时限内仍可能同时占满资源。Bulkhead限制该依赖在途数量和排队，熔断根据近期失败或慢调用减少新尝试。熔断形成统计前仍可能有大量并发，所以三者互补。它们都不自动保证远端取消或副作用幂等。”

**追问：熔断器窗口100次是不是只允许100并发？** 不是，统计窗口与并发许可是不同维度；并发限制需隔离器、连接池或等效机制承担。

### 3. Retry应该在Circuit Breaker内还是外？

**回答示例：**“先确定要统计实际尝试还是最终请求。我通常希望每次真实依赖尝试经过熔断与并发限制，退避不占尝试许可，总Deadline包住整个逻辑请求。若熔断只看到最终成功，会隐藏中间失败；但逐尝试统计也要正确分类本地拒绝。具体库的同步异步、超时取消与许可结算必须用失败路径测试验证。”

**追问：Fallback返回成功后，原错误还要记录吗？** 要，分别记录依赖失败、逻辑结果和降级结果。否则降级掩盖事故，熔断也可能错误地认为依赖健康。

### 4. 付款超时后怎样保证体验和正确性？

**回答示例：**“返回原操作ID和待确认状态，禁止换键重复付款；查询或恢复任务沿用稳定幂等身份，从供应商证据确认结果。前台Deadline结束不等于业务取消，库存预留、迟到成功和退款由持久状态机协调。查询也有时限，不能让用户请求无限等待。”

**追问：可以用备用付款方立即再扣吗？** 只有能证明原操作未生效并有跨渠道业务去重/结算策略时才可能安全。原渠道结果未知时切换供应商可能造成两次扣款，本地锁不能消除该窗口。

### 5. 如何证明隔离有效？

**回答示例：**“让非核心依赖持续挂起，观察核心路径的成功率和延迟、各池连接与真实在途量；验证队列边界、Deadline出队检查、取消后释放和重试额度。不能只看配置分了两个线程池，如果最后共享同一个耗尽的数据库池，隔离仍不完整。”

**追问：完全每租户独立资源最好吗？** 不一定，浪费与管理成本很高。可用共享底座加受控分类配额、核心份额与整体上限，结合噪声邻居风险和公平要求决定边界。

## 十一、扫雷自测与答案

1. **三个调用层各总尝试3次，底层最多几次？** 在全部触发重试的路径上可达27次，即3×3×3。若“3次”仅指额外重试，则总尝试4次，结果64次，因此要统一语义。
2. **读超时100ms代表整个HTTP调用不超过100ms吗？** 不一定。连接池获取、DNS、TLS和持续流式读取可能不在同一限制内，要设置并验证完整调用预算。
3. **调用超时能否认定付款失败？** 不能。远端可能已提交但响应丢失，保留原键查询确认，返回未知/待确认，避免再次扣款。
4. **Future超时后立即释放并发许可总是对的吗？** 不总是。底层可能仍在运行，释放后新任务进入会使真实并发超过限制；按实际资源占用完成结算并配合底层上限。
5. **熔断OPEN会杀掉所有在途调用吗？** 通常不会，主要拒绝新调用。在途工作仍需Timeout、取消与底层资源治理。
6. **半开允许所有请求试一次能更快恢复吗？** 容易形成洪峰并把刚恢复服务压垮。应限制探测量、设置探测时限并渐进恢复。
7. **200ms平均耗时、100请求/秒，平均在途多少？慢到2秒呢？** 稳态约20与200。说明延迟增大会放大资源需求，不能只靠增线程承接。
8. **队列很长但不报错说明容量足够吗？** 不说明。队列可能隐藏过载，等待已超过Deadline且占内存；看年龄与真实完成率，限制积压和过期执行。
9. **所有5xx都可以重试吗？** 不可以。需判断错误是否瞬时、是否过载、是否已经产生副作用及预算是否允许，遵守接口契约。
10. **权限服务失败时用上次允许结果可以吗？** 不能无条件使用。撤权与敏感操作可能要求当前授权；只有明确的短租约及风险契约允许时才可接受缓存，否则拒绝或待确认。
11. **虚拟线程是否让Bulkhead过时？** 没有。它不增加下游容量、连接和内存，仍须限制实际在途量与资源份额。
12. **依赖恢复但接口仍失败，是否立即关闭熔断？** 先查本实例半开探测、配置、连接池和真实请求证据。强制关闭可能再冲击依赖，应该解释恢复条件并小流量验证。

## 十二、面试前速记

- Deadline管全链时间，Timeout管具体等待；排队、退避、降级都花预算。
- 超时不证明未执行，取消不证明远程回滚，付款未知先查证。
- Retry要求瞬时且重复安全；总尝试数、Jitter和额外流量预算缺一不可。
- 熔断是反馈状态机，样本窗口不是并发上限；半开探测必须有界。
- Bulkhead隔离真实资源，异步与虚拟线程同样需要容量上限。
- 组合顺序决定统计、总时限与许可持有范围；必须验证失败路径。
- Fallback符合业务语义，有独立预算和指标；降级成功不应掩盖依赖失败。
- 资源、正确性、用户结果一起验收，不能只看HTTP 200。

## 十三、官方来源与适用范围

核验日期：2026-12-10。本文以通用弹性机制为主，数值均为教学假设；不提供未经验证的库默认配置。

- [AWS Builders’ Library：Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)：核验超时、重试副作用及抖动原则，属于工程经验指南，不是所有客户端的实现保证。
- [Resilience4j：CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)：核验窗口、最小样本、失败与慢调用状态转换。该在线指南持续更新，本文不把其默认值当作固定版本承诺。
- [Resilience4j：Bulkhead](https://resilience4j.readme.io/docs/bulkhead)：核验信号量与线程池两类隔离及等待边界。接入项目需记录实际依赖版本，针对同步、CompletionStage或响应式适配器分别测试取消和资源释放语义。
