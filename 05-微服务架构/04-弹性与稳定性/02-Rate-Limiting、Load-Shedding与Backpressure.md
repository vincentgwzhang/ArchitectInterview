# 02. Rate Limiting、Load Shedding 与 Backpressure

本章学习如何让系统只接受能够以有用时延完成的工作：从限流的数学与状态，到分布式额度、过载拒绝与上游反馈。订单、导出、消息和所有容量参数都是教学假设，不是线上测量或产品默认值。Timeout、Retry、Circuit Breaker、Bulkhead 已在 [上一章](01-Timeout、Retry、Circuit-Breaker与Bulkhead.md) 讲解；本章聚焦真正控制工作量的机制。

## 1. 三种控制不是同义词

假设 Checkout 每秒收到100项工作，正常每项占一个连接/执行许可200ms。稳态平均在途量 L=λW=100*0.2=20。若依赖变慢到2秒，为维持同样完成率理论上需200在途；实际只有40个许可，则理想饱和吞吐约40/2=20/s。开始积压或拒绝约80/s。稳定性已经破坏，不能继续用 Little 定律声称实际完成率仍是100/s。

| 机制 | 谁观察什么、控制什么 | 具体行为 |
|---|---|---|
| Rate Limiting（速率限制） | 准入者维护时间与额度，控制单位时间的工作量 | 100/s合同，超过配额拒绝或按规则等待 |
| Load Shedding（负载丢弃） | 服务观察实际饱和，拒绝价值较低或已过期的工作 | 连接池/队列满，尽早拒绝，不耗完资源才返回 |
| Backpressure（背压） | 下游把需求/可用容量反馈给上游，控制发送 | 消费者只允许3个新元素，上游停止继续发 |
| Concurrency Limit（并发限制） | 资源所有者限制真实占用数 | 40个许可用完则等待或拒绝；实际结束归还 |

速率10/s、每项持续10秒的稳定负载可能有100项同时在途；若限制10并发，长期通过能力约1/s。反过来10并发、每项耗时1ms，理想速率可以是10000/s；并发不等于请求/秒。三者配合使用，且限流令牌是随时间补充的消耗品，执行许可是结束时归还的可重用资源。不要把每次调用完成都退回速率令牌，否则会把每秒速率上限变成并发上限。

持续输入1000条/s、下游仅完成800条/s时，只有下游反馈减慢生产、入站拒绝、明确可损失的数据丢弃或增加**真实**完成能力才能解除长期积压；无限队列、增加内存只是推迟耗尽。HTTP 202 Accepted 本身表示已接受处理、尚未完成，不是完成保证；若我们的业务契约承诺“可靠受理”，必须先持久化任务及稳定身份再应答，不能靠内存队列。已接受的不可丢任务不能在事后当作从未接受。

## 2. Rate Limiting：先定义额度、Scope 和拒绝契约

### 2.1 可信身份和成本单位

规则可写作 (scope,key,algorithm,budget,window/rate,capacity,costPolicy,failPolicy)。key 是状态分区，不是任意字符串。以下是同一个商城的例子：

| Scope | key来源 | 预算用途/限制 |
|---|---|---|
| 连接/IP粗限 | 受信代理解析到的客户端地址 | 未认证入口每地址20/s，保护 TLS/鉴权等前置环节；NAT后多用户会共享，IP可变化 |
| Tenant | 验证令牌签名、issuer、audience、到期等后，且授权访问的租户 | 合同额度、防噪声邻居 |
| User/API | 经鉴权的身份、规范化路由/接口类别 | 用户公平、区分查询与导出 |
| Global/Dependency | 配置固定的共享资源标识 | 保护全局CPU、数据库、供应商资源 |

来自客户端的 `X-Tenant-ID: premium-A` 不能作为「我是A」的证据；必须用认证上下文及授权决定租户。X-Forwarded-For 只能按可信代理链拓扑解析；互联网直连客户端自填的地址不可信。边缘先做廉价连接/请求体大小控制，避免恶意大 body 在认证/限流前已耗尽内存。规范化路由（例如 /orders/{id} 归同一类）而非按任意 URI 生成无限键；限制状态表容量、TTL和可创建身份，避免高基数键把限流服务本身打满。租户ID、订单ID不要直接作为指标 label。

**加权额度**：一个租户当前100个 cost units，查询成本1，导出成本20。在同一时刻收到5次导出，全部花完100；第6次拒绝，即使 QPS 只有6。若收到80次普通查询，剩20只够1个导出。成本应反映实际CPU/扫描字节/供应商调用，而不是请求数量；对同接口可依据输入范围限制成本。例如导出1千行和1千万行不能按同一单位。成本大于单桶容量的请求不可能被时间补充解决，应拆分或走有独立限额的持久任务通道。

模型 Token（文本单位）与限流 Token（令牌）不要混用：若一次调用最大输入500+输出1500文本 token，按本例计费额度预留2000，实际输出400则总900，按合约退还1100；若不限制输出，事后发现用4000不能保护真正预算。并发结算需原子、幂等，不能重复退；速率保护的尝试成本可以不退。业务计费账本独立，不把限流计数器当资金账本。

### 2.2 多级扣减与三种结果

假定同一时间有 tenant A 余额5、全局余额3，一笔成本4的业务申请。

- 若先扣租户→1，全局检查失败→仍3，可选择保守消耗（该额度约束尝试，已花部分入口成本）；若规则承诺仅对准入成功计数则必须返还租户4，但只返一次且不超过语义上本应有的余额。相隔补充、并发扣减、过期和重建会使简单 `INCR` 退款不正确。
- 若两个状态在同一原子边界内，先读取并补充两桶，双双足额才一起扣减；结果拒绝后租户5、全局3（不计其他补充/尝试规则）。
- 若已持久提交订单才发现响应通道限流，副作用不能回滚成“未受理”。客户端应复用原订单幂等身份查询结果，而不是创建新订单。

将入口尝试限制、实际准入许可、业务提交/结算分别建模。不同存储中的多桶检查不天然原子；后文给出分布式边界。连接/内存等真正资源，还必须由业务执行层自己的并发隔离和 deadline 控制。

### 2.3 拒绝 API 及调用方行为

| 状态 | 适用情形（本系统约定） | 客户端 |
|---|---|---|
| 429 Too Many Requests | 该 caller/tenant/route 超配额 | 减少速率，可读取等待建议；请求不是必然已经执行、按业务契约判断 |
| 503 Service Unavailable | 服务暂时过载或维护，无法接受 | 有界退避或降级；业务未知不能盲目重复 |
| 202 Accepted | 已接受处理但未完成；本例额外约定先持久化任务 | 用返回的 operation_id 查询，不因暂未完成不停提交 |
| 400 或业务拒绝码 | 参数/成本本身超过合法范围，例如成本>容量且永久不可执行 | 修改输入或换异步通道，不反复等待 |

RFC 6585 §4 规定429可附 Retry-After，不规定究竟按 user、IP、API还是服务器计数，并规定缓存不得存储429响应。RFC 9110 §10.2.3 的等待建议为非负整数秒或 HTTP-date；503也可附此头，不是预订未来执行机会。例：估计无竞争时下次缺8个令牌，补充20/s，需0.4秒；选择向上取整成 Retry-After: 1（单位是秒，不是毫秒）：

~~~http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 1
Cache-Control: no-store

{"code":"TENANT_RATE_LIMIT","requestId":"r17","message":"请稍后尝试"}
~~~

若本请求 deadline 只剩300ms，不能等1s再在原请求里继续。只有瞬时、重复安全且有额外重试预算时才重试，尊重服务端建议并加抖动；多个代理和SDK的实际尝试都消耗资源，失败不要在应用层和网关层同时紧密循环。对于已持久受理的操作查询原身份，不能把模糊503当事务未执行证据。可公开规则类型、traceId、估计余额/等待；不要返回其他租户额度、内部拓扑或攻击阈值。超额拒绝应尽早、轻量，不用同步逐条写巨型错误日志。

## 3. 限流算法：状态、并发与边界推演

### 3.1 固定窗口（Fixed Window）

给定 limit=100、W=60s，以权威 UTC epoch 对齐，窗口编号 floor(now/W)。每个 key、窗口维护使用量。原子逻辑：窗口改变则新窗口计数0，若 used+cost<=100 就递增并允许，否则拒绝。注意拒绝是否也计入另一个“尝试计数”是契约选择。

| 时刻 | 窗口 | 输入 | 通过后 used |
|---|---|---:|---:|
| t=59.9s | 0 | 100 | 100 |
| t=59.95s | 0 | 1 | 拒绝，仍100 |
| t=60.1s | 1 | 100 | 100 |

0.2秒通过200次（相邻窗口各100）。这是算法许可的行为，不是并发bug。若合同是任意滚动60秒不超过100，就不能只用固定窗口。换成每个日历日配额则可能正符合合同；日历边界需明确定义时区、DST和非24小时日长，不要默认用 epoch 86400 表达当地自然日。

实现中 Redis INCR + EXPIRE 分两次发送，客户端可能在增计数后崩溃，导致键不按预期过期；并发检查与增加也可能超发。应在单个原子脚本内完成窗口判断、计数、TTL。固定窗口键按窗口号区分，过期仅清理，不任意重置仍有效窗口。状态 O(1)/活跃 key，成本低，边界突发明显。

### 3.2 精确滚动日志（Sliding Log）

定义在时间 t 上检查 (t-W,t] 中已准入的工作成本。每个 key 按时间保留事件；先淘汰 timestamp<=t-W，再验证剩余总成本+本次成本<=limit，允许才加入，整个过程原子。费用均为1时可用 deque 保存时间，非均匀费用同时保存 cost 并维护 running sum。若权威时钟倒退，必须遵守既定单调时间政策，不能把乱序事件直接插进只适合有序输入的 deque。

教学场景 W=10s、cap=4，初始空，不考虑其他请求：
| t | 本次前淘汰 | 本次 cost | 本次后保留(time,cost) |
|---:|---|---:|---|
| 0 | 无 | 2 | (0,2) |
| 3 | 无 | 1 | (0,2),(3,1) |
| 9 | 无 | 2 | 拒绝，合计3不变 |
| 10 | (0,2)到边界移除 | 2 | (3,1),(10,2)，合计3 |
| 13 | (3,1)移除 | 2 | (10,2),(13,2)，合计4 |

相邻固定窗口的双倍突发现象消失；时间恰好相隔W的旧事件按半开区间定义被淘汰。对于每成本>=1的精确日志，限制1000/s、W=60，可能保存最多60000项/活跃键（按每窗limit=60000的定义），要算内存、清理和时间索引成本。Redis ZSET(score=timestamp, member=唯一事件ID) 可按范围删除和计数；不能 member=timestamp，否则同毫秒两个请求覆盖；加权版本还需同原子边界更新 running sum，不能只 ZCARD。一次长时间闲置后的清理可能较贵；按 TTL、活跃键数量、事件上限预算，并验证脚本耗时。若重复发相同 operation_id，要明确是幂等准入重放还是新尝试，不能因 ZSET 覆盖误当新请求免费。

### 3.3 滚动计数近似（Sliding Window Counter）

一类轻量方案：保存上一固定窗口的总量 prev 和当前窗口 curr；若当前窗口已过去 f 比例，估计当前滚动 W 内使用量 E=curr+(1-f)*prev。请求成本c，E+c<=limit才允许。假设W=10s、limit=10，上一窗口[0,10)用了8，当前[10,20)已用2。t=15，f=0.5，E=2+0.5*8=6。若再来成本4则估计10，允许；成本5则拒绝。

**反例：** 8项若全发生在t=9，真实滚动(5,15]已有10，实际不应再放4；算法会放行，真实达到14。若8项全在t=1，真实只有2，近似反而保守。加更多子桶可缩小边界不确定的时间范围，但在边界桶高度集中时误差仍受其中实际工作量影响，不能无证明宣称严格上限。若要求绝不超滚动预算，可以对重叠边界桶全部计入（保守）或精确日志。该算法状态低，适合允许误差的公平保护，需说明精度/桶大小/成本。

### 3.4 Token Bucket：可控 Burst、持续补充和失败估计

以容量B=100令牌、速率r=20令牌/s、初始满桶为例（令牌可以是 cost units）。状态为当前余额 T、上次计算时间 last，调用时按 elapsed 补充：

T' = min(B, T + r * elapsed)，若 T'>=cost 则 T=T'-cost 并允许，否则 T=T' 并拒绝。

在无退款、无重置及理想单调时间条件下，任意长度 Δt 的区间通过总成本最多 B+r*Δt：区间开始最多B，之后只能挣得rΔt。它不是每秒20的硬固定窗，满桶瞬间可以接受100；持续稳定速率上限才是r。每个cost>0，cost>B永远不满足，r>0才有有限补充等待。

| 相对时刻 | 上次余额 | 新补充 | 请求成本 | 结果与新余额 |
|---:|---:|---:|---:|---|
| 0 | 100 | 0 | 90 | 允许，10 |
| 0 | 10 | 0 | 12 | 拒绝，10；估计等0.1s |
| 100ms | 10 | 2 | 12 | 允许，0 |
| 350ms | 0 | 5 | 7 | 拒绝，5；估计等0.1s |
| 450ms | 5 | 2 | 7 | 允许，0 |
| 6s | 0 | >=100 | 5 | 只补到100，允许后95 |

等待估计 = max(0,(cost-T')/r)，只在无其他竞争、无后续异常的假设下成立。100个客户端等到同一时刻只有一份令牌时可能全部抢；服务端不应许诺许可，客户端应尊重 Retry-After 并分散重试。大 cost 还可能被连续小 cost 抢光导致饥饿，后文用公平通道解决。

**并发正确性：** 余额5，同一时刻线程A/B各申请4。若读、判断、写分开，两者均读5、判断通过、各写1，实际发了8，超出初始余额，最终余额1还看似正常。原子更新时 A先扣后余额1，B读1则拒绝，或反向，允许者恰好1。用单个 lock 保护整个 state，或把 {tokens,last} 作为一份不可变状态通过 CAS 反复重读更新；只对 tokens 做 atomic decrement 无法同时保证补充和 last 一致。

下面是单机教学实现的伪代码，使用整数 milli-token（1 token=1000）与毫秒；r=20 milli-token/ms=20 token/s，不须浮点，每次 elapsed 先截断到补满上限5000ms，避免巨大时间乘法；测试代码见第8节。

~~~text
STATE tokens=100000, last=monotonicMsAtCreation
atomic admit(cost, now):
    if cost not integer or cost < 1 or cost > 100: invalid
    elapsed = max(0, min(5000, now - last))
    tokens = min(100000, tokens + elapsed * 20)
    last = max(last, now)
    c = cost * 1000
    if tokens >= c:
        tokens -= c
        return (allowed, tokens, 0)
    waitMs = ceil((c-tokens)/20) + max(0,last-now)
    return (rejected, tokens, waitMs)
~~~

本地用单调时钟如 JVM System.nanoTime 的差值，避免 NTP 改墙钟；上述 now 为小范围非负毫秒，真实代码注意精度（不能每次舍弃亚毫秒补充并不断重置基点）、乘法范围、计数器回绕及配置变更。若单位无法整除速率可保存余数/用更小的单位。时间倒退时 last 不倒退、不重复补充，等待估计须含追上旧时间的差；仅对逻辑时钟作保护，墙钟突然前跳仍可提前发放（最多补足桶），跨机器严格物理时间合同需可信时钟策略。

TTL 至少覆盖最慢补满时间 B/r=5s（这里满桶初始化），正常单调时钟下空闲5s才删除，重建满桶与自然补满才等价。反例：t=0花光100、TTL=1s，下次t=1.1s本来仅22，若已过期重建100，多送78。主动驱逐/进程重启也有相同问题。状态表限制活跃键需结合认证、容量、拒绝新键或安全的失效策略，不能直接采用会随意逐出未补满桶的 LRU 而宣称严格限额。修改 B/r 要版本化、保留或按明确迁移规则折算余额，不是无条件重置满桶。

### 3.5 Leaky Bucket：真实队列和虚拟排程不是一回事

**整形器（Shaper）**：容量3的待发送FIFO队列，输出间隔200ms（5/s），假设 t=0 前队列空，第一个输出槽在t=200。t=0来了A/B/C/D 四个成本1：A/B/C入队，D因满拒绝；依次在200/400/600ms输出。若第一个槽在t=0且可立即发，结果会不同，因此必须交代初始状态。若 B 的 deadline=350ms，预计400出队已经无效，应入队前拒绝或出队丢弃（仅在尚未开始且业务允许），不是保证匀速就保证低延迟。下游停掉时槽只能在真实可用时发送，更需队列边界。

**准入式漏桶 / 虚拟排程**：不保存真实请求，而维护理论下一可用时刻 next。举例仅允许一个请求每200ms，无等待、不容突发；初始 next=0，t=0接A→next=200，t=100拒B，t=200接C→next=400。可用 max(now,next)+间隔更新并定义允许提前量（Burst tolerance），有类似 GCRA 的虚拟进度模型；如果提前准入立即发请求，它只限制时间模式，并没有替业务平滑排队输出。不要把漏桶定义成所有实现都固定输出且不容突发。

| 需求 | 选择及反例 |
|---|---|
| 自然日合同，简单统计 | 固定窗口；接受边界突发 |
| 任意10秒硬上限 | 精确滚动日志/保守桶组合；近似 counter 不能承诺硬上限 |
| 平均20/s但闲时积累突发100 | Token Bucket，须配并发限制 |
| 上游要求输出平稳且能等待 | 有界漏桶整形，算排队deadline与实际服务速率 |
| 需要拒绝而非排队，限制节奏 | 虚拟排程/GCRA 类，定义容忍突发，不宣称实际发送被平滑 |

算法选型基于所需保证、峰值工作量、内存、延迟、身份基数和故障语义，而不是哪一个名称更“高级”。

## 4. Distributed Rate Limiting：权威状态、原子语义和故障边界

### 4.1 本地、集中、分配份额的区别

假设合同为全局同一租户100/s，同时有4个网关Pod：

| 部署方式 | 在均匀或偏斜流量下的真实上限 |
|---|---|
| 各Pod本地100/s | 理想稳定期总最多400/s，4份桶突发上限也相加 |
| 各25/s，其他假设相同 | 长期总100/s，但全流量落在一个Pod时只有25/s可用，其他75/s闲置 |
| 全部对同一权威状态原子扣减 | 同一 key 的决策统一；每次准入需网络往返，权威服务有CPU/内存及可用性边界 |
| 从全局预扣份额，再本地消耗 | 减少往返，可能闲置；不能重复授予或依赖不可靠上报维持硬上限 |

从4个扩到6个且仍各25/s，长期上限变150/s；滚动发布若旧新实例同时活跃也可能放大。对令牌桶不仅应分配r还要分配B，否则速率和 burst 各自超额。局部策略是物理容量保护，非严格租户合同。使用粘性key路由可减少同 key 冲突但有热点/路由故障，迁移也需防旧实例继续花同一额度。

### 4.2 Redis 原子脚本：一次读、补、判断和写

Redis 单一主节点内执行 Lua 脚本期间，不与其他普通命令穿插。可以把前述多步逻辑放入同一次 EVAL（或 SCRIPT LOAD / EVALSHA），避免 A/B 都读到余额5再各扣4。Pipeline 将多个命令一批发送减少RTT，不等于原子检查和更新；WATCH + MULTI/EXEC 可在被观察状态变化时放弃并重试事务，也要限制竞争重试的时间和次数。Redis 脚本/事务的执行隔离不代表运行错误后自动回滚已写的命令，因此验证输入与状态在写之前，避免先写A再发生不可恢复的错误。

**实际命令/API 示意：** 下面 Redis 7.0+ 单 key 教学脚本（Redis 7只支持 effects replication，允许 TIME 返回服务器时间参与写操作；并不证明时间单调）。使用 B=100、r=20/s、整数 milli-token，保存为 bucket.lua。假定权威单主、数据库无任意驱逐/状态丢失、应用不绕过脚本修改 hash、配置不变、时间处于精确整数范围。不依赖调用客户端时间。为清楚展示状态不设TTL，生产必须按前述安全回收条件处理键基数；无去重，仅有一次决策的原子性。未实际在 Redis 执行（本地未安装），第8节实测同样的状态计算与并发模型。

~~~lua
-- KEYS[1] = quota:{tenant-a}:query ; ARGV[1] = cost (integer tokens)
local c = tonumber(ARGV[1])
if not c or c ~= math.floor(c) or c < 1 or c > 100 then
    return redis.error_reply("INVALID_COST")
end
local tm = redis.call("TIME")
local now = tonumber(tm[1])*1000 + math.floor(tonumber(tm[2])/1000)
local old = redis.call("HMGET", KEYS[1], "tokens", "last")
local tokens, last
if not old[1] and not old[2] then
    tokens, last = 100000, now
else
    tokens, last = tonumber(old[1]), tonumber(old[2])
    if not tokens or not last or tokens < 0 or tokens > 100000
        or tokens ~= math.floor(tokens) or last < 0
        or last ~= math.floor(last) or last > 9007199254740991 then
        return redis.error_reply("INVALID_BUCKET_STATE")
    end
end
local dt = math.max(0, math.min(5000, now - last))
tokens = math.min(100000, tokens + dt*20)
last = math.max(now, last)
local ok, waitMs = 0, 0
if tokens >= c*1000 then
    ok = 1
    tokens = tokens - c*1000
else
    waitMs = math.ceil((c*1000-tokens)/20) + math.max(0,last-now)
end
redis.call("HSET", KEYS[1], "tokens", tokens, "last", last)
return {ok, tokens, waitMs}
~~~

~~~bash
# 仅在自己的隔离 Redis 7+ 上；下面命令本次未执行
redis-cli --eval bucket.lua 'quota:{tenant-a}:query' , 90
redis-cli --eval bucket.lua 'quota:{tenant-a}:query' , 12
redis-cli HGETALL 'quota:{tenant-a}:query'
# 生产客户端可 SCRIPT LOAD 取得SHA，再 EVALSHA SHA 1 key cost
~~~

初始空 key 时第1次返回 [1,10000,0]；若第2次在完全相同的服务器毫秒（实际网络不保证）执行，返回 [0,10000,100]；若已过去100ms恰好补足2，则返回 [1,0,0]。应用读第1项决定是否准入；余额单位是 milli-token，等待单位ms，不能直接当 HTTP Retry-After 的秒数。应用应对 Lua 数据类型/未来时间/整数范围作严格约束；Unix毫秒当前在 Lua 双精度精确整数范围内，限额较大或更细精度需评估2^53边界、溢出及舍入。服务端 TIME 权威化不意味着能抵御墙钟前跳及 failover 节点时钟偏差；硬物理时间承诺需专门设计。若 add TTL，只能在可信时钟/保留策略允许情况下，安全覆盖自然补满所需时间及过期误差；脚本仍需控制运行时间。此例 hash 全空被视为新 key，若真实发生淘汰/重启丢状态，重建满桶会超发，不得用于无误差合同。

EVALSHA 避免每次传整个脚本，同样在服务器执行；收到 NOSCRIPT（明确未执行该脚本）时可以加载后再调用。网络 timeout 则不等于 NOSCRIPT：可能脚本已写成功。不要在所有异常上无条件重新 EVAL。

### 4.3 分片、复制和结果未知

Redis Cluster 普通多 key Lua 操作须让涉及键落同槽，所有访问的键用 KEYS 传入；hash tag（如 quota:{tenant-a}:read 与 quota:{tenant-a}:export）令其按同一 tag 哈希，便于同租户原子检查；全局 quota:{all}:global 和不同租户的 key 通常在不同槽。简单脚本不能跨任意槽原子扣全局和租户额度。强行全部聚同槽会形成一个热点瓶颈；可选择单权威服务/事务储存、保守分配、分层近似保护或有明确部分扣减规则。多键脚本应先读/校验所有状态再决定，避免部分成功。Lua 原子也不覆盖后端数据库事务。

两个故障场景（忽略补充）：

| 事件 | 状态与风险 |
|---|---|
| 初始10，准入请求Q成本8，Redis已执行后余额2，网络丢响应 | 客户端看到timeout，重试新的扣减可能再次消耗；即使这次不够也无法知道原许可是否可用。无条件退8则可能从未扣却凭空发额度 |
| 主节点余额10扣8→2，响应成功；异步复制尚未传播，主故障，新主仍10 | 新请求又花8，真实已允许16>10；单主脚本无竞态也无法防止这类跨主丢写 |

应使用稳定准入 operation_id（每个真实尝试一个，不能用业务订单 ID 给不同尝试免费重放）。同一个准入请求重放需在**同一个原子状态边界**检查去重记录：同 ID、同 key/成本/参数且仍在有效期，返回原决策并且最多执行一次实际工作；相同 ID 改成本必须拒绝冲突。去重记录保留覆盖网络重试/请求失效窗口，有界内存；ID 在记录安全过期后不能作为新准入继续使用，否则还是重放。限流器无法仅凭“许可重放”确保业务只执行一次，业务执行端要另有幂等/一次性消费协议（也要防并发重复使用同一许可）。若没有可靠去重，可以在超时后保守拒绝、接受可能浪费额度而不试图退款；不得报告为精确计费。

Redis 默认异步复制；WAIT N timeout 可以等待副本确认之前写入的复制进度，增加复制安全性但不构成线性一致性或强一致提交保证；失败切换仍可能丢已应答写入。若合同是严格不可超发，应选满足所需一致性、故障转移与持久性契约的权威设计（例如带事务/共识提交的额度存储）并验证，不是把 Redis Lua/WAIT 当作资金、库存事务。限流本身失败要选择策略，下一节推演。

### 4.4 Quota Lease：预扣份额如何减少网络成本

假定合同明确固定一分钟总额度1000（不讨论滚动窗），全局协调者原子分配 epoch=7、各1000里的份额。给P1/P2/P3各300，未分配100。三个Pod使用本地计数，不用每次网络查询。全局最多授权1000（包括未消费额度）。P1已用200，崩溃且未报告，协调者仅知它领了300。

- 若仍可验证 P1 永久停止、未用100已证明且旧许可永不再消费，可收回。若只是网络不通，P1可能还拥有100或在分区中已经使用这100；协调者贸然额外发100，最坏本分钟实际1100。把“租约过期”当“从未使用”错误。
- 若要求每个授予的 grant 至多用一次且额度硬上限，基准安全方案将整个300一直算作已分配直到窗口结束（可能浪费100）。剩余原100仍可分配，不会增发；也可动态小额批次以减少闲置代价，但批次更小则更多协调往返。
- 新窗口分配新 epoch。旧份额不能花在新窗口；客户端要验证有效期并留时钟偏差安全裕度，进程重启丢失本地计数则放弃旧 grant，不自行恢复满额。如果可回收/跨epoch移交，需下游有效验证 fencing generation（拒旧授权）并证实实际剩余，在途保留/已执行额度不能重发。分区或崩溃存在无法查证时宁可保守损失。单凭“旧Pod不再续租”无法让它立即停止执行。

若采用事后异步上报流量，而非预扣，允许超额则必须算上界：假设5实例，每个仅能在失联期间额外使用20次、不能刷新这20且不能有新增身份继续领，故额外最多100；若不断本地补充、扩容或重启重新满桶，100的保证失效。严格限制这类透支并有清晰合约。

多区域：全局1000/分钟预分EU=600、US=400，EU只用300、US需求700，US拒300而EU闲300；换成跨区权威动态授额降低浪费但增加RTT、分区时不保证可用。若两个区域异步复制各认为余额100，则各发100，实际200；最终一致只能让计数最后收敛，不能撤销已执行工作。多区域硬上限要支付协调或不可重复预分的代价。按实际业务容忍选择，不将近似保护包装成精确合同。

### 4.5 Fail-open / Fail-closed / 有界应急

限流服务本身超过本次查询时限，例如50ms且没有收到可靠决策：

| 类型 | 业务动作 | 具体约束 |
|---|---|---|
| Fail-open | 低风险可用性优先的读取继续 | 本地真实并发、请求大小及本地低速率上限仍有效；全局精确额度放弃 |
| Fail-closed | 高成本、严格预算/安全限制的动作不准入 | 明确503（依赖不可用，不假装已知超配额）；不能让权限检查本身 fail-open |
| 有界应急 | 核心下单允许小额度继续，导出拒绝 | 例如5个固定成员，每个失联事件最多20 units，整体额外最大100；若严格总量不可超，则从全局提前扣除应急份额，而不是离线增发 |

必须控制失联状态的重启、授权过期、实例数、最大断联时间；无法确定本地已消费量时不重新满额。恢复后不自动“补偿”未知扣减，清理应急 generation，渐进恢复并核对额度治理/独立业务对账。监控 limiter latency/timeout、未知结果、使用/闲置份额、故障模式时长、误拒和可能超额。不能以 fail-open 保护可用性为理由取消对真实资源的限制，也不能对全部轻量读统一 fail-closed 造成整个业务被一个 Redis 拖住。

## 5. Load Shedding：按实际饱和拒绝、按容量恢复

### 5.1 Admission Control 要放在昂贵工作之前

服务若CPU仅20%但DB连接40/40、队列最老已300ms，新增请求剩200ms deadline，继续接入很可能造成无效工作。应看瓶颈资源/排队，而非CPU单指标。示例：共享DB容量40，保留管理/健康等4；订单独立可用24，推荐/报表合计12。订单单项200ms时24许可理想持续能力120/s，变2s则12/s；配置固定订单100/s时也得减准入，不能因为“订单优先”允许无限在途。若允许有界排队，可估计该类最近稳定完成率以及排在前面的工作量；若前面20项而完成率10/s，约2s才轮到，200ms deadline 明显不值得接。估计不是硬实时保证，还要出队检查实际剩余，按较保守上限。

Admission Control 的拒绝条件可以明确：
1. 不可信/非法/超界请求在解析大body及DB访问前挡掉。
2. 请求经过额度判断；根据 actual in-flight、可用连接和预计排队时间，以及是否满足关键资源保留，判定可启动/有界等待/立即拒绝。
3. 已入有界队列等待的未开始工作若过期，按受理契约取消并返回真实状态；已持久化受理或已提交副作用则须走状态机/恢复。
4. 保留控制面及关键健康查询的独立资源，不能让拒绝路径在饱和业务线程上创建大量工作。

丢弃不是单纯丢异常，否则客户仍不断重试；503明确全局容量不足，可给合理的 Retry-After；客观已超 caller 的规则给429。拒绝体短小，日志采样但财务/安全审计不可随意丢。按 attempt/逻辑请求分别统计成功与拒绝，避免吞吐虚高。

### 5.2 动态控制和 Hysteresis（滞回）能怎样避免振荡

假想控制器每秒测一次数据库连接等待 p95（教学值，样本太少时还应观察饱和、队列年龄并避免错误恢复）。订单24份额不变，非核心允许同时执行 cap 初始12、下限0、上限12。高阈值>=80ms 连续2样本才 cap 减4、计数清零；低阈值<=30ms 连续3样本才 cap 加2、计数清零；中间值清零两种连续计数，高/低彼此重置。实际工作仍受整体40容量；减 cap 时仅停止新准入直到自然降至新上限，不强行归还旧许可或杀事务。

| 秒 | p95(ms) | 连续高/低（动作前） | 动作后 cap |
|---:|---:|---|---:|
| 1 | 90 | 1/0 | 12 |
| 2 | 100 | 2/0 | 8 |
| 3 | 85 | 1/0 | 8 |
| 4 | 90 | 2/0 | 4 |
| 5 | 40 | 0/0 | 4 |
| 6 | 25 | 0/1 | 4 |
| 7 | 28 | 0/2 | 4 |
| 8 | 20 | 0/3 | 6 |
| 9 | 55 | 0/0 | 6 |

若高低都设50、一次样本即全增全减，采样55→45→55的噪声会反复切换；本例保留(30,80)不变区及连续观测窗口，下降快、恢复慢。真正系统上下游反馈滞后、p95抽样不足、不同Pod同时动作等都可能使振荡发生，须按采样周期/统计口径小流量验证（不是通用默认控制器）。观测长期无成功样本时不能把 p95=0 当恢复；要有真实探测和最多恢复斜率，扩容也受数据库总容量。若健康状态持续而低优先级积压很长，恢复时按预算分批追赶，避免第二次过载。

### 5.3 如何选择丢弃对象、保护优先级并避免饥饿

| 工作 | 过载行为 | 为什么 |
|---|---|---|
| 已接受订单/支付/财务或安全事件 | 持久记录、查询和恢复；新动作可限流/拒绝 | 不可将已有副作用当作未发生 |
| 可重建推荐 | 缓存、关闭个性化/返回明确缺省 | 合约允许不影响交易；不能全部转给更弱备用 |
| 导出、Batch | 暂停新批、限并发，持久 checkpoint、幂等恢复；新任务若不能可靠受理则拒绝 | 已提交批次不强杀猜结果；不能静默截断“完整导出” |
| 可舍弃 telemetry | 采样、聚合、最新值替换并报告采样率 | 可再生成/业务接受统计损失；不是所有日志都可丢 |
| 核心下单 | 保留资源份额但仍有硬上限 | 否则全部请求标核心等于取消保护 |

优先级队列的作用是先选谁，并不凭空增加并发。即便高低队列分开，若共享DB池40被低优先级的长任务占满，核心依然等待；必须限制真实低优先级占用，保留核心可用份额。客户端传 priority=high 不可信，服务端按授权和业务分类。同优先级还应限制租户，否则大租户可堵住小租户。

**公平调度 Scenario：** 共享每轮10个 cost units 执行槽，A=核心，B=后台，两个 FIFO 都持续积压，每项cost=1。严格优先级每轮10个A，B永远0；设置8给A、1给B、1共享且本轮给A，则每轮9A+1B，B至少有进展。若A本轮只有4，未使用的4个保留槽可按策略借给B，但下一轮必须预留A份额；不能让B的长任务无界借占关键许可。若 A/B 的任务成本不相同，按请求数量轮询不公平。可以用 Deficit Round Robin（欠额轮询）：每轮给每个有积压队列加其 quantum，能支付队头 cost 就执行并扣；剩余欠额传到下一轮，空队列重置，受全局实际槽/并发限制。

例：B每轮 quantum=2，队头cost=5，初始 deficit=0，前两轮余额2/4无法支付，第三轮余额6可以调度1项，剩1；因此大任务不会因每轮分配2而永久无法执行。需保证全局有足够5 units执行槽/可分块，否则积累欠额并不能让任务凭空完成；限制积累、避免头阻塞、不同类型任务的真实成本估计。也可用等待时间老化（Aging）、限制连续核心批次、为大任务设窗口。严格优先不保证饥饿自由；紧急暂停后台必须给出结束条件、持久受理与恢复节奏，否则是无声违约。

## 6. Backpressure：下游容量怎样反馈给生产者

### 6.1 有界队列不是反馈本身

本地队列 max=2，初始为空，生产者已放 A、B，消费者暂未运行：

| 生产者操作 | 结果 | 上游行为 |
|---|---|---|
| `add(C)` | IllegalStateException | 明确失败，需决定停止或丢弃 |
| `offer(C)` | false，队列仍[A,B] | 上游应停止/减速/明确拒绝；立刻 while 重试会忙循环 |
| `offer(C, 50, MILLISECONDS)` | 若50ms内无空位返回false；10ms时消费A则可能成功 | 以deadline约束反馈等待 |
| `put(C)` | 直到有位置或中断抛 InterruptedException | 阻塞生产线程，减少发出速度 |
| 消费者 `take()` 取A，生产者再offer C | true，队列[B,C] | 真正消费腾出空间，恢复发送 |

JDK21 BlockingQueue 的这些API只控制本地元素存取。若业务线程池的 execute 用有界队列，不代表调用 execute 会用 put 无限等待：线程池会按自身 worker/queue/拒绝流程；CallerRuns 可通过占用提交线程形成反馈，但若提交者是event loop、支付请求线程或持有锁，反而传播故障。细节见 [Java 连接池、线程池、批处理与背压](../../04-Java后端架构/05-后端性能与可靠性/02-连接池、线程池、批处理与背压.md)。

反例：生产者持数据库事务锁 L 调用 put，队列满；消费者需 L 才能完成并继续消费。两者互相等待，背压变成死锁或长期阻塞。解法是先结束/释放锁，采用有限可取消等待或持久化任务，而不是把队列改无限大。信号量可在向异步下游发送前取得许可，真实工作/资源释放后才归还；若仅提交后立即 release，限制的是提交函数的并发，不是异步在途量。如果许可获取失败，应该传播拒绝/减少拉取，不能把它换到无界后台队列。

### 6.2 Reactive Streams：Demand 信用的状态、信号、边界

Reactive Streams JVM 1.0.4 及 Java 9+ Flow（本章 API 按 JDK21）给出异步元素流的需求协议：

~~~text
Publisher  -- onSubscribe(subscription) --> Subscriber
Publisher  <-- subscription.request(n) -- Subscriber
Publisher  -- onNext(item) -------------> Subscriber
Publisher  -- onComplete / onError ------> Subscriber （终止）
Publisher  <-- subscription.cancel() ---- Subscriber （最终停止）
~~~

Publish 与 subscribe 之间的 `Subscription` 代表一次独立订阅；demand 是尚未兑现的信用。request(n>0) 累加需求，发送一个元素扣1，未终止时累计发送数不得超过累计有效请求；实现可饱和计数避免long溢出，Long.MAX_VALUE可被当作无界。request(0) 或负数为非法，活动的 Java Flow 订阅会接收 IllegalArgumentException 的 onError。cancel 是最终停止接收信号，并非瞬时禁止所有已在途回调，取消订阅不保证业务已提交的动作回滚，也不要求还能收到 onComplete。终止信号不需等待元素需求。有多线程时保证信号串行关系；不要在同步重入实现中无限递归（例如 onNext -> request -> onNext 应由 drain-loop/序列化调度处理）。

**信用账本（初始未发送，单订阅）**：
| 动作 | 累计 request | 已发 onNext | 尚余 demand | 业务异步处理 |
|---|---:|---:|---:|---|
| onSubscribe | 0 | 0 | 0 | 无 |
| request(3) | 3 | 0 | 3 | 无 |
| 发 A/B | 3 | 2 | 1 | 两项处理在途 |
| 再 request(2) | 5 | 2 | 3 | 若没有完成就申请，可能积压 |
| 发 C/D/E | 5 | 5 | 0 | 最坏5项业务在途 |
| 拟发 F | 5 | 5 | 0 | 不能发；等待新的信用 |

如果消费者只允许2个同时处理，应 onSubscribe request(2)，实际完成一个（不只是 dispatch 到异步 worker）才补 request(1)。初始收到A/B均未完成，demand=0，C必须等待；A真正处理结束才允许C；若A处理抛错，应按业务策略整体终止/取消，或记录该项失败并在资源已释放后恢复信用。onNext 已调用不代表数据库事务成功，另行管理持久确认和失败重放。在同步逐项处理中可以在 onNext 完成处 request 下一项，但异步处理时 onNext 可能很快返回、工作仍占资源；信用策略必须绑定真实容量。

每个异步边界可能有预取（Prefetch）和并发。例如3级处理器各缓冲32个元素，最后8个worker在执行，在不重复计数、假定各层 buffer cap=32 且各自占用不同元素时可能有32*3+8=104项；只限制最终消费者 request(8) 不足以证明全链只有8。具体 operator 的 prefetch、并发、重排序缓存必须按实际库版本测量，元素1KB与100MB差异巨大，还需 byte budget 和每项大小限制。

### 6.3 JDK SubmissionPublisher：缓冲、等待和丢弃策略

JDK21 提供 SubmissionPublisher，构造时 `new SubmissionPublisher<>(executor, maxBufferCapacity)`；为每个订阅者有独立缓冲，实际最大容量可能取整，getMaxBufferCapacity 可核对；订阅者 demand 为0时不调用 onNext，但生产者可以先提交到缓冲。submit(item) 在资源不可用时可阻塞且不适合作为 event loop 的无限等待路径；offer(item,onDrop) 用立即尝试/可选择丢弃的处理器，或带 timeout 的 offer 做有限等待。offer 返回负数表示有订阅者发生丢弃（不是元素必然对所有订阅者都丢失），非负是估计最大 lag。onDrop 返回 true 会尝试一次重新 offer，false则保留丢弃结果；它不是无限重试回调。

实验（§8.2）使用一个订阅者，固定有效缓冲2，初始 request=0。A/B先进入缓冲，C因缓冲满 offer 失败；订阅者 request(2) 才收到A/B，pending demand回0；D进入缓冲，request(1)再收到D。改变条件 request(Long.MAX_VALUE) 只取消有限 demand 边界，若生产者仍比消费快，SubmissionPublisher 的缓冲仍可能满并触发等待/丢弃。若多订阅者其中一个很慢，submit可能因该订阅者没有空间而阻塞发布；offer允许不同订阅者有不同丢失结果。业务不可丢流不该选任意 offer/drop，需持久队列或可暂停上游、并明确 ack。

设备或远端源不一定实现 Reactive Streams。例如传感器固定发1000/s，消费者只能处理200/s，缓冲800个从空到满约1s。若不能停设备，选择：仅保留最新值（中间数据明确丢弃）；每5个采样1个（假设均匀输入约200/s，但峰值仍需缓冲/上限）；对不可丢数据提供可持久受理与发送端减速，或明确拒绝新工作。只写一层 reactive adapter 并无限缓存并不能创造源头反馈。TCP 流量控制也只反馈接收字节，不自动证明远端业务线程已完成处理；要明确应用层反馈到真正生产者。

### 6.4 Kafka pull、pause/resume 与 Broker 反馈不是一回事

Kafka 的 Topic/Partition、offset与消费组机制见 [Kafka-RabbitMQ、Topic、Partition与Consumer-Group](../02-服务通信/03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)；本节仅关心压力如何跨边界传播。以 Kafka Java client 4.1 API为例：

- `poll(Duration)` 接收当前已分配分区记录；`max.poll.records=4` 约束每次 poll 返回的记录数，而非底层 fetch 的数量/字节缓存。fetch.max.bytes / max.partition.fetch.bytes 是接收大小参数，某些首个过大 record batch 可例外返回，仍需限制 broker/topic允许的消息大小、解码和 worker 侧缓冲。
- 业务执行慢时可在 consumer-owning thread 使用 `pause(Collection<TopicPartition>)` 暂停这些分区的记录交付，保留定期 poll 维持组协议/处理 rebalance；不是直接 stop polling 到无穷。过久不 poll 会触发 max.poll.interval.ms 条件，静态成员和不同协议的分区再分配时刻有版本边界。结束/有空位用 resume，rebalance 后重新按新 assignment 判断暂停状态。KafkaConsumer API 不是线程安全的（wakeup 等特殊例外）；worker 用结果通道通知拥有 consumer 的线程，不要多线程无序操作 poll/commit。
- 关闭自动 offset 提交或确保确认语义等同实际处理完成。手动提交只推进每分区已连续完成的 offset+1；push/Poll 返回不表示业务事务成功。

假设同组消费者 C1 拥有 P0、P1，只有4个 work slots（包括正在执行和应用队列，初始全空、一个 poll 返回最多4），每个消息只能在其 slot 中直到真实结束。为简单设剩余>=4才 resume，否则 pause 两个分区继续 poll（不阻塞心跳/组处理；静态阈值可能降低利用，生产按分区和缓冲资源调节）。

| 事件 | poll返回 | work slots已用 | 动作 |
|---|---|---:|---|
| t0 | P0:10,11；P1:20,21 | 4 | pause P0/P1，不能再接受业务记录 |
| t1 | 已暂停，仍poll；P0:11先完成 | 3 | P0:10尚未完成，不得 commit 12 |
| t2 | P1:20/21均完成 | 1 | P1可提交22；P0仍有缺口，剩3槽不足以承诺下一批4 |
| t3 | P0:10完成 | 0 | P0已连续到11可提交12；resume已分配分区 |
| t4 | 返回最多4条新工作 | <=4 | 重复上述流程 |

若在 t1 提交P0=12，随后 consumer 崩溃，P0:10的未完成业务可能被跳过；必须保留连续完成缺口。若 t3 DB提交成功但提交offset前崩溃，可以重放，应有业务幂等。若 rebalance 收回分区，要停止新工作并按所有权/时间边界处理已在途及提交，不把过期 worker 成功直接当作新拥有者的完成；具体事务/组机制在前章。这个暂停策略仅限制应用侧在途，Kafka 自身仍可缓存 fetch 数据，业务应另算客户端缓冲/消息字节与完成结果队列。不能把 max.poll.records=4 宣称“整个客户端只占4条内存”。

最重要的是：pause poll 交付减少消费者拉取，独立生产者可能仍以1000/s向 Broker 写入，Consumer Lag 增加。Lag是消费组位置/已提交进度与分区末尾的差值（具体监控采用何种 offset 口径需核对），不是自动对生产者的反压。还需要 broker存储限额/保留策略、生产者配额、应用受理限制，真正把信号反馈到入口。

Kafka 4.1 设计文档的吞吐配额按 client group（例如 user/client-id）并**按 broker**计 bytes/s，broker会节流。以下为自有隔离 Kafka 的配置示意，本次未执行：
~~~bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --add-config 'producer_byte_rate=1048576' \
  --entity-type users --entity-name report-producer
~~~
限制某信任 principal 每 broker 1 MiB/s；若3个broker均承担对应 produce流量，粗略聚合上限可达3 MiB/s（实际按配额窗口、路由、协议和broker负载），不是集群硬全局1 MiB/s。不能仅靠可任意伪造/改变的 client-id 保证租户合同。producer端 `buffer.memory` 约束用于缓冲待发送记录的内存（非整个客户端内存的硬上限），`max.block.ms` 约束 send() 等 metadata/缓冲分配等待的那部分阻塞（不含用户 serializer/partitioner耗时），`delivery.timeout.ms` 限制 send返回后报告成功/失败的时间。若被限速而不断向另一个无界本地队列写，实际压力仍没回传到业务源。应在不能持久受理/缓冲空间耗尽时减少生产或拒绝新请求，并妥善处理 producer异步错误和可能的未知结果，不能吞消息。

对 SQS 等使用可见性/ACK的系统，同样只按空闲并发领取；大量预取占用可见性期限，超时后可能再次被领取并重复处理。确认只能在业务完成后，按实际时长调整/延长可见性；详见 [SQS](../../07-AWS云架构/05-集成与消息服务/01-SQS-Standard-FIFO、可见性超时与死信队列.md)。Kafka offset 与 SQS receipt/visibility 不是同一种确认机制，不应直接套用。

### 6.5 Queue 容量、消息年龄与恢复净能力

初始空，恒定入1000条/s、有效处理800条/s、容量6000（本例表示**等待积压**的边界，忽略已运行项）；每秒积压+200。下表按流体近似，不保证单条消息时延：

| 经过时间 | 积压 | 若继续当前速率 |
|---:|---:|---|
| 0 | 0 | 空 |
| 10s | 2000 | 增200/s |
| 20s | 4000 | 还可缓冲10秒 |
| 30s | 6000 | 满，再来时需使上游减速/明确拒绝或按损失契约丢弃 |
| 之后入改500/s、处理仍800/s | 每秒减少300 | 满6000时理想20s后清空 |

满时每项平均2KiB，仅载荷6000*2048=12,288,000 bytes≈11.72MiB，未含对象、索引、压缩、复制、在途和解码；若每项200KiB，约1.14GiB，元素有界仍可能超内存。初始有积压Q0、稳定入λ出μ，净增率λ−μ；若λ>μ，到满理想时间=(capacity−Q0)/(λ−μ)，若λ<μ，已有Q0清空时间=Q0/(μ−λ)（不考虑调度、失败/重试及波动）。扩大6000→12000仅把从空到满延长到60s，长期瓶颈没有解决。入恢复800/s而出800/s，积压始终不减；需要暂时增加真实能力或进一步减入口。

**年龄 vs 深度：** 如果某Partition仅1条毒消息已经等待2h，队列深度很小仍可能违反业务SLO；如果1000条刚入队但有800/s稳定服务，预计尾部需约1.25s，既能看到突发也能评估用户影响。要看最老业务消息年龄、分区/租户积压、完成吞吐和已处理/已确认差异；Kafka端需使用可信事件时间/摄入时间，offset差值不直接等于时间。单条失败导致顺序处理头阻塞时可按业务允许的隔离/重试/DLQ契约处理，不能为降低Lag跳过不可丢的财务事件。

**扩容反例：** Topic6 partition，当前3个consumer，每个理想200/s，数据库最大可持续800/s；增加到6个，消费端理论1200/s但DB最多800，真实瓶颈800。增加到10个，同组至多6个能拥有分区，其余可能闲置；热点partition、排序和DB锁会使实际更低。Lag增加时先核对哪一环：消费者CPU、每分区热点、DB连接/锁或外部供应商。根据资源上限、分区和扩容启动延迟控制拉取、同时收紧生产。自动扩容增加能力不是直接背压，扩容也可能把压力转移到DB。恢复期间若总完成能力800/s且新任务需500/s，剩余300/s 才可追赶旧积压；给追赶指定预算和优先级，不能同时按800/s额外启动历史任务。

同步交互队列需考虑消息年龄（或任务剩余deadline），不合理的等待应在入口拒绝；异步已受理任务有独立业务到期、结果查询、检查点与补偿约定。取消未开始且可取消的任务与回滚已执行副作用是不同操作，不得只删除队列项假装撤销。

## 7. 综合设计与故障定位：入口额度、实际容量、可持久工作

### 7.1 从需求到可计算的保护策略

虚构商城有下单、推荐查询和历史导出。订单的业务事实必须准确，推荐可降级，导出可靠受理后允许延迟。数据库有40个安全连接预算，本例划分管理4、订单24、非核心12（固定上限，无借用）。订单请求教学 deadline=3000ms（含清理及返回预算300ms），正常占用一个连接200ms，变慢可到2000ms；只有真实释放连接才归还并发。

单个大租户入口订单合同100个成本1的请求/s，本例假设稳态、忽略瞬间桶 burst，真实提供150/s：

~~~text
Client -> 边缘连接/IP/大小 -> AuthN/AuthZ -> tenant/route rate quota
   -> core/optional admission (deadline + in-flight + queue)
      -> 订单：持久业务状态 -> 确认 / PENDING
      -> 推荐：独立资源 + 可选降级
      -> 导出：持久任务 + 有界消费，HTTP 202 + operationId
   -> 结果/拒绝反馈给客户与上游生产者
~~~

| 观测阶段 | 过额度门槛/秒 | DB订单实际容量 | 理想结果（假设无队列、每项均成功） |
|---|---:|---:|---|
| 正常稳态 | 100（另50为429） | 24/0.2=120/s | 100成功/s，在途约20 |
| 变慢稳态 | 100（另50为429） | 24/2=12/s | 约12完成/s，约88在资源准入处503 |
| 若deadline只有800ms | 仍100 | 工作仍需2s | 启动的工作也无法按时完成；按预计耗时尽早拒绝/业务语义处理，而非仅设置QPS |
| 健康恢复 | 100 | 120/s | 控制恢复斜率，旧工作不重复释放，订单先恢复 |

真实离散到达有并发波动、冷连接、额外工作/失败，因此100/88/12是特定稳态算例，不是压测数据。示例中额度按尝试准入消耗，不对后端容量拒绝无条件退还；独立账本仅对真实业务结算。若付款调用结果未知，必须用同一操作ID查证，不能把“超时拒绝”当成未执行。推荐可在压力上升时按第5.2节 cap 减12→8→4，降级通用列表；若订单占用达到24仍须拒绝部分订单。非核心长任务占用12中尚未释放的许可，在cap下降时仍算真实工作，禁止伪归还。导出最大每请求允许扫描/分块20成本单位，入口有独立更小的配额和待执行任务上限；只有持久任务被可靠创建才返回202。后续 worker 根据实际连接和空闲并发领取；暂停启动并不删除已受理任务。

集中限流查询失败时：核心若预先获少量应急份额则在有限额度和真实24许可下继续，未获则拒绝；推荐可依合约降级，导出拒绝新受理。应急份额若不是预留，明确可能额外发出的上限，不宣称严格合同。若消息积压满，收紧新工作的生产受理，历史已受理订单的审计不随意丢。恢复过程中留出净追赶能力，逐步恢复非核心（不直接从4恢复12），验证订单SLO、后台有进展且不会再占满DB。

### 7.2 监控和诊断必须基于正确分母

在10秒独立观测 cohort 中，假设1000个不同逻辑请求中有200被首次429、100首次503、700首次准入并各产生真实依赖尝试；部分请求合法重试共60次（其中40次实际准入，20次被拒绝），最终500个逻辑请求在deadline内正确完成、100个超时但状态待确认、400个未完成或确定拒绝。则入口attempt=1060，真实依赖启动740，逻辑成功率500/1000=50%，不是把首次和重试混合成“500/1060”，也不能把所有429快速返回算有效成功。分别统计限流次数/成本、容量拒绝次数、真正依赖尝试次数。对跨窗口的重试和迟到结果用 correlation/窗口口径，不能照搬这个同cohort假设。高拒绝率可能是保护生效，要看业务损失与核心有效吞吐。

| 异常表现 | 排查什么 | 反例/验证 |
|---|---|---|
| 每实例符合100/s，总量却400/s | scope、实例数、桶B/r分配、滚动发布 | 把同一个键打到4实例，观察总准入量 |
| Redis响应慢/失败后额度异常 | 明确超时是否已扣、重试ID、TTL/驱逐、故障转移与时钟、授权generation | 注入执行后丢响应/重启/分区；观察实际超额上限而非只看最终计数 |
| 拒绝率低但 P99极高 | 队列年龄/深度/字节、连接获取及真实在途占用、是否空等 | CPU低也可能DB满，不能先调大队列 |
| 高429仍持续下游压力 | SDK/代理重试、旧工作未结束、不同scope的额外准入 | 比较逻辑请求与实际尝试数、真实资源释放 |
| Lag上升、消费扩容不改善 | 分区不均、DB瓶颈/提交缺口、生产速率/bytes | 暂停worker后检查消费者缓存和broker/producer反馈，避免内存无界 |
| 推荐减流后后台永久不动 | cap、最低份额、控制器sample、业务暂停截止 | 持续高优先级压测，验证有声明的后台进度或暂停契约 |
| 恢复时再次超时 | cap恢复斜率、历史追赶预算、重试同步 | 把原始流量和追赶流量分开看，计算净消化能力 |

实施前可做影子判断（仅计“若启用将拒绝”的规则；不把影子结果计成真实扣费/许可）、锁定版本参数，先小流量施行并保存可回滚配置。真实验证应覆盖固定窗边界和同键并发、扩缩容和重启、权威服务超时/复制与分区、消费暂停/生产不停、CPU低而DB饱和、优先级持续繁忙、恢复追赶及重试取消。每项记录受理身份、资源最大值、错误分类、有效完成吞吐/尾延迟、最老消息年龄及可能误差边界。聚合指标按有限的 operation/tenant tier/reject reason/key class 等标签，不把任意用户ID或订单ID作为label；受控日志/trace定位具体工作，不记录敏感数据。日志链路本身需限流，关键审计另有可靠通道。

## 8. 本地可复现实验（已执行）

以下实验在临时隔离环境运行（2026-12-31，Python 3.12.16，OpenJDK 21.0.13.1）。用显式输入与断言验证机制，不使用生产服务、额外付费 API 或声称有真实吞吐基准。

### 8.1 Python：窗口、令牌、并发竞争与恢复算例

保存 pressure_lab.py，执行 `python3 pressure_lab.py`。Barrier 强制两个线程读完同一余额后才写，Lock 版则在一个临界区更新 tokens/last；该程序是单机教学模型，不是 Redis 实现。固定窗口只计算两次边界通过；滚动日志按入参顺序运行，模型为小队列直接求和（生产加权日志维护聚合/原子更新）。

~~~python
from collections import deque
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock

# Fixed and exact rolling windows; integer ms, nondecreasing times.
fixed = {}
for t in (59900, 60100):
    w = t // 60000
    fixed[w] = fixed.get(w, 0) + 100
    assert fixed[w] <= 100
assert sum(fixed.values()) == 200
print("fixed boundary: 200 in 200ms")

log = deque()
def rolling(t, c):
    while log and log[0][0] <= t - 10000:
        log.popleft()
    if sum(cost for _, cost in log) + c > 4:
        return False
    log.append((t, c))
    return True
results = [rolling(t, c) for t, c in
           [(0, 2), (3000, 1), (9000, 2), (10000, 2), (13000, 2)]]
assert results == [True, True, False, True, True]
assert list(log) == [(10000, 2), (13000, 2)]
print("rolling:", results, list(log))
assert 2 + 0.5 * 8 + 4 == 10 and 2 + 8 + 4 == 14
print("counter estimate 10, true 14 (concentrated previous events)")

# A single in-process token bucket model, not Redis.
class Bucket:
    def __init__(self):
        self.tokens, self.last = 100000, 0
        self.lock = Lock()
    def admit(self, cost, now):
        if type(cost) is not int or not 1 <= cost <= 100:
            raise ValueError("invalid cost")
        with self.lock:
            dt = max(0, min(5000, now - self.last))
            self.tokens = min(100000, self.tokens + dt*20)
            self.last = max(self.last, now)
            c = cost*1000
            ok = self.tokens >= c
            if ok:
                self.tokens -= c
            wait = 0 if ok else (c-self.tokens+19)//20 + max(0,self.last-now)
            return ok, self.tokens, wait

b = Bucket()
actual = [b.admit(c, t) for t, c in
    [(0,90),(0,12),(100,12),(350,7),(450,7),(6000,5)]]
expected = [(True,10000,0),(False,10000,100),(True,0,0),
            (False,5000,100),(True,0,0),(True,95000,0)]
assert actual == expected
print("bucket:", actual)
b = Bucket()
assert b.admit(100, 0)[0]
assert b.admit(21, 1000) == (False, 20000, 50)
assert b.admit(21, 900) == (False, 20000, 150)
print("clock regression: no extra refill; estimated wait 150ms")

# Deterministically force two reads before either write.
balance = 5
barrier = Barrier(2, timeout=3)
def racy():
    global balance
    seen = balance
    barrier.wait()
    if seen >= 4:
        balance = seen - 4
        return True
    return False
with ThreadPoolExecutor(2) as pool:
    fs = [pool.submit(racy) for _ in range(2)]
    r = [f.result(timeout=3) for f in fs]
assert sum(r) == 2 and balance == 1
b = Bucket()
assert b.admit(95,0)[0]
with ThreadPoolExecutor(2) as pool:
    fs = [pool.submit(b.admit, 4, 0) for _ in range(2)]
    r = [f.result(timeout=3)[0] for f in fs]
assert sum(r) == 1 and b.tokens == 1000
print("race: 2 passes vs locked 1 pass; both final balances 1")

cap, hi, lo = 12, 0, 0
caps = []
for p in (90,100,85,90,40,25,28,20,55):
    hi = hi+1 if p >= 80 else 0
    lo = lo+1 if p <= 30 else 0
    if hi == 2:
        cap, hi = max(0, cap-4), 0
    elif lo == 3:
        cap, lo = min(12, cap+2), 0
    caps.append(cap)
assert caps == [12,8,8,4,4,4,4,6,6]
assert 6000//(1000-800) == 30
assert 6000//(800-500) == 20
print("shedding caps:", caps, "fill=30s, drain=20s")
~~~

实际输出（退出码0）：
~~~text
fixed boundary: 200 in 200ms
rolling: [True, True, False, True, True] [(10000, 2), (13000, 2)]
counter estimate 10, true 14 (concentrated previous events)
bucket: [(True, 10000, 0), (False, 10000, 100), (True, 0, 0), (False, 5000, 100), (True, 0, 0), (True, 95000, 0)]
clock regression: no extra refill; estimated wait 150ms
race: 2 passes vs locked 1 pass; both final balances 1
shedding caps: [12, 8, 8, 4, 4, 4, 4, 6, 6] fill=30s, drain=20s
~~~

余额读写竞态即使最终存的都是1，也产生两个准入（实际消耗8）。只有原子版本能排除超发。在时钟从1000倒退到900时，不应再补充，也要把100ms追赶时间纳入等待估计。实验未测真实墙钟跳变、GC、分布式时钟或日志内存成本。

### 8.2 Java：有界队列等待、Demand和缓冲丢弃

保存 PressureLab.java，执行 `java PressureLab.java`（JDK21 source-file mode）。单订阅者与单执行器，先用 latch 确保 onSubscribe 已发生，订阅者明确不申请初始需求；断言 JDK 实际最大缓冲=2（该参数的实际容量需核对）。所有等待有上限。

~~~java
import java.util.concurrent.*;
import java.util.concurrent.Flow.*;
import static java.util.concurrent.TimeUnit.*;

class PressureLab {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static void await(CountDownLatch l) throws Exception {
        check(l.await(3, SECONDS));
    }
    static class Sub implements Subscriber<String> {
        final CountDownLatch subscribed = new CountDownLatch(1);
        final CountDownLatch terminated = new CountDownLatch(1);
        final BlockingQueue<String> seen = new ArrayBlockingQueue<>(4);
        volatile Subscription subscription;
        volatile Throwable error;
        public void onSubscribe(Subscription s) {
            subscription = s;
            subscribed.countDown(); // no initial demand
        }
        void ask(long n) { subscription.request(n); }
        public void onNext(String x) { seen.add(x); }
        public void onError(Throwable e) { error = e; terminated.countDown(); }
        public void onComplete() { terminated.countDown(); }
        String get() throws Exception {
            String x = seen.poll(3, SECONDS);
            check(x != null);
            return x;
        }
    }

    public static void main(String[] args) throws Exception {
        var q = new ArrayBlockingQueue<String>(2);
        q.put("A"); q.put("B");
        check(!q.offer("C"));
        check(!q.offer("C", 20, MILLISECONDS));
        check(q.take().equals("A") && q.offer("C"));
        check(q.take().equals("B") && q.take().equals("C"));
        System.out.println("queue: immediate/timed reject, then B,C");

        var executor = Executors.newSingleThreadExecutor();
        try (var publisher = new SubmissionPublisher<String>(executor, 2)) {
            var sub = new Sub();
            publisher.subscribe(sub);
            await(sub.subscribed);
            check(publisher.getMaxBufferCapacity() == 2);
            check(publisher.offer("A", (s,x) -> false) >= 0);
            check(publisher.offer("B", (s,x) -> false) >= 0);
            check(publisher.offer("C", (s,x) -> false) == -1);
            System.out.println("zero demand: A,B buffered, C dropped");
            sub.ask(2);
            check(sub.get().equals("A") && sub.get().equals("B"));
            check(publisher.offer("D", (s,x) -> false) >= 0);
            check(sub.seen.poll(30, MILLISECONDS) == null);
            sub.ask(1);
            check(sub.get().equals("D"));
            System.out.println("request 2 -> A,B; request 1 -> D");
            sub.ask(0);
            await(sub.terminated);
            check(sub.error instanceof IllegalArgumentException);
            System.out.println("request 0 -> IllegalArgumentException");
        } finally {
            executor.shutdownNow();
            check(executor.awaitTermination(3, SECONDS));
        }
    }
}
~~~

实际输出（退出码0）：
~~~text
queue: immediate/timed reject, then B,C
zero demand: A,B buffered, C dropped
request 2 -> A,B; request 1 -> D
request 0 -> IllegalArgumentException
~~~

当队列满且无消费者，立即和限时 offer 都失败；take A 后新提交C才成功。Flow 实验在 demand=0时A/B进入订阅缓冲，C因容量被丢，收到 request(2) 才交付A/B，D待后续request(1)，request(0)触发错误；这验证了发送信用与发布端缓冲是两回事。30ms观察窗口没有收到D不是对所有时序的证明，关键契约由 Flow API/规范约束；实验不等同完整协议竞态测试。

**验证范围：** 未安装真实 Redis，Lua/redis-cli 片段仅静态检查并按 Redis 官方 API核对；没有运行 Kafka broker、SQS、真实网络分区、数据库、跨区域租约和业务故障压测。实验只证明本地状态计算及实际 JDK 队列/订阅行为；生产需按第7.2节核验实际客户端、服务器版本和所有缓冲/故障域。不得把数学推演的容量当性能成绩。

## 9. 面试练习：完整回答与连续追问（非公司官方题）

### 9.1 为什么既要限流、也要负载丢弃和背压？

**答：** 限流按额度与时间决定入口，例如100/s；实际并发还依赖工作耗时，200ms变2s且40许可时真实能力仅约20/s。Load Shedding 根据当前资源饱和、队列年龄和 deadline 拒绝无价值或低优先级工作，避免所有请求一起超时。Backpressure 是下游通过信用、等待或明确失败反馈上游减少发送，例如consumer只允许在途4个消息。三者不能互替：大队列也不能缓解长期入大于出，必须减生产、拒绝或增加实际能力。

**追问：限流已经拒绝一部分，为什么CPU20%仍要503？** 如果DB连接全占满且队列最老300ms、本次只剩200ms，CPU空闲说明线程可能在等IO。继续接收任务会浪费内存及增加超时，应该按瓶颈准入。

**继续：429和503的区别？** 本系统429用于caller超额，503用于临时整体过载；两者都可按协议附Retry-After，调用者遵循deadline和幂等/重试预算。已持久接受的操作不能以保护错误伪装成未执行。

### 9.2 选择 Token Bucket 还是 Sliding Window？并发怎样保证？

**答：** 令牌桶B决定突发，r决定长期补充，区间长t的通过成本最多B+rt（单调、无重置/退款）。固定窗边界59.9/60.1秒各100，可瞬时200；若合同任意滚动窗口<=100，精确日志按(timestamp,cost)淘汰与原子判断，或使用已证明满足硬界的算法。近似滑动计数可被上一桶事件集中在边界击穿：估计10、实际14，需明确容差。具有平滑输出要求且可等待时可选有界漏桶整形，而不是以令牌桶假装固定节奏。

**追问：余额5，两请求cost4，为什么只用 AtomicInteger 不一定行？** 「读余额5、检查、补充、更新last、扣减」是复合操作。两个线程均读5最终写1可能双放；应单锁或对完整{tokens,last} CAS并重算，集中存储则原子执行。

**继续：空桶1秒TTL是否节省内存且正确？** B=100,r=20/s自然补满5秒。1秒删除后重建满会多送约80，违反约束。按补满/窗口且可信时间安全回收；限制键基数，重启/驱逐不能无条件满桶。cost>B永久无法准入，等待没有作用。

### 9.3 如何做分布式限流，Redis 故障怎么办？

**答：** 先问硬合同还是近似资源保护。本地4*100/s=400/s，固定份额低延迟但热点浪费；集中同一原子状态决策统一，引入网络/单权威容量和故障语义。Redis脚本用TIME、HMGET、计算、HSET一次执行，不与同节点其他命令穿插；多key在Cluster普通同槽约束下才可原子检查。Redis默认异步复制，主已扣8但切换到旧余额10，下一次又扣8，会超发；WAIT改善复制安全不保证线性一致。严格上限需满足一致性/持久性契约的权威设计，或全局原子预发不可重复份额。

**追问：扣额timeout应立刻补偿吗？** 不。可能已提交但丢响应，可能没有执行。用稳定真实尝试ID在同一状态边界记录并查询，业务执行端防重复使用；否则保守拒绝允许浪费额度，不无条件退款或盲重扣。

**继续：租约到期就能把未报告的额度重发吗？** 若1000总额度已授予，旧Pod可能已用、分区还可花，重发100最坏1100；用预扣、generation验证、实际使用证明和可信过期隔离。无法证明时保守不回收，下一窗口重新发不同epoch。应急份额5实例各20且不可刷新时额外最多100；若不能允许超额，应提前预扣该份额。

### 9.4 Demand 是否等于业务处理完成？Kafka pause 是否会限制生产者？

**答：** Reactive Streams demand是可发送的元素信用，request(3)之后累计最多3个onNext，不能因异步 dispatch完成就补无限信用。实际处理结束后按容量申请新额度；取消只意味着最终停止信号，远端已执行不可逆。SubmissionPublisher还可以在需求0时缓存元素，缓冲满时submit等待或offer按策略丢弃；必须计算所有边界和字节。Kafka `pause` 暂停当前分区记录交付，仍poll维护组关系；Broker可继续被独立生产者写入，所以需要生产端 quota、存储和业务入口准入，否则Lag继续增长。

**追问：P0:11先完成、10还没处理，可提交12吗？** 不行；offset=12意味着恢复时从12开始，10可能丢失。必须按每分区已连续完成的offset+1推进；DB成功但offset未提交可能重放，要幂等。

**继续：max.poll.records=4是否保证整个consumer只占4条内存？** 不。只限制一次poll返回数量，底层可能缓存fetch批次，还需fetch/消息尺寸、worker与结果队列限制。Kafka bytes/s quota通常per broker，并非集群硬全局；客户端缓冲满应把压力传给真正生产者。

### 9.5 Consumer Lag升高后怎样计算恢复？为什么不能无脑扩容？

**答：** 输入1000/s、输出800/s，Q初始0、容量6000，30秒满。恢复入500/s后净消化300/s，6000条要20秒；若新入仍800/s，积压不减。扩容受topic分区与DB等瓶颈，6 partition最多6个同组活跃分区拥有者；DB只能800/s时，consumer理论1200/s也无法有效完成1200。应查每分区积压、最老消息年龄、实际吞吐、DB锁/连接，并同步生产端保护。

**追问：只要队列够大就不丢？** 它只延后耗尽；可靠不丢要有持久确认、有限存储、拒绝/减速和恢复策略。已受理不可丢任务不能删除追求Lag指标，过期新工作按业务语义拒绝。

**继续：小队列、长年龄怎么判断？** 可能毒消息或局部热点，平均 depth/age掩盖问题，按分区/租户看最老业务等待及确认缺口。

### 9.6 优先级、动态降级与过载恢复如何设计？

**答：** 明确核心与可丢能力，保护实际资源份额；例如DB40，管理4、核心24、非核心12。非核心在压力连续>=80ms时逐步减cap，连续<=30ms才慢恢复，防阈值附近振荡；减cap只限制新开始，不能杀已提交交易。核心也有上限，低价值推荐走合规缓存、Batch持久暂停，不丢财务审计。严格优先会让后台饿死，按真实成本加权公平或预留份额。

**追问：8核心、1后台、1共享，为什么不完全让核心抢占？** 若每轮高优先级一直有10项，严格优先导致后台0进展，有明确SLA时就是失约。保留至少1份额，空闲可安全借用；若不可抢占的后台长任务占满核心连接则不是真隔离。

**继续：后台队头cost5、每轮分2怎么避免永远不处理？** Deficit Round Robin 累积2→4→6，第三轮可支付5，余1，前提总调度能力能承载该成本且申请合理；不能将不可执行的大任务无限等待。事故恢复时限定追赶净能力，观察核心有效完成率而非只看429变少。

## 10. 扫雷自测（含答案与推理）

| 题目 | 答案与推理 |
|---|---|
| 限流100/s是不是保证并发<=100？ | 否。耗时2s时在稳定100/s完成假设下平均在途需要200，速率和并发是不同约束。 |
| 100 cost units，导出cost20、查询cost1，先4次导出再25次查询，各通过多少？ | 导出4花80，余20，只通过20次查询，后5拒绝（忽略补充）。 |
| 固定窗口100/min，在59.9s、60.1s各100是否违规？ | 不违规；合同若是任意60s才违反，应选满足滚动约束的算法。 |
| 精确日志W=10s，(0,2),(3,1)，t=10再cost2？ | 删除timestamp<=0，余1，加2总3<=4，通过；t=9则余3+2=5拒绝。 |
| prev8、curr2、f=0.5，近似估计后再cost4是否保证实际<=10？ | 估计10可通过，但prev8全在t9时真实14；近似非硬上限。 |
| B=100,r=20/s，空桶等0.35s后cost8？ | 补7，不足，估计再等0.05s；若其他竞争先花，则不保证0.05后成功。 |
| 桶cost101，容量100，等多久能通过？ | 永不，余额上限100，拆任务/拒绝/独立通道。 |
| Redis Lua是否保证切主后不重复发额度？ | 否，原子执行与复制持久性不同；旧余额可在切换后恢复，多发已执行许可。 |
| 租约300中已用200但P1失联，还能立即重发100吗？ | 未能证明旧grant剩余且不能再用就不应重发，最坏多发100；固定窗口保守扣全部授予。 |
| 429 Retry-After:1，deadline剩300ms能立刻重试？ | 不应；等待建议1秒不能满足预算。合法持久异步任务可在独立时限处理，而非同步循环。 |
| DB40/40、CPU20%，说明可接更多任务吗？ | 否，连接饱和、队列可能过期；应以实际资源上限和用户时限准入。 |
| demand=3而已onNext 2，又request(2)，还有几份信用？ | 3（3+2−2），不是2；业务是否已完成另行判断。 |
| SubmissionPublisher demand=0，容量2，第三次offer能正常无损发给单订阅者吗？ | 前两项若仍占缓冲，第三次无空间，可能丢并给负返回；需处理实际返回或改为可背压/可靠持久受理。 |
| Kafka暂停所有已分配分区后能永远不poll吗？ | 否，组管理有poll间隔约束，可能触发重新分配；仍定期poll，worker完成才恢复。 |
| 容量6000、入1000/s出800/s，输入变500/s后多久清满积压？ | 先30s满；恢复时净300/s，20s清空；入出相等则清不掉。 |
| 核心永久积压，严格优先是否保证后台完成？ | 不保证，会饿死；按成本保留份额、加权欠额或明确暂停/恢复契约。 |

## 11. 面试前速记

- 速率管时间/额度，并发管真实占用，Load Shedding 管当前饱和，Backpressure 管上游反馈。
- 固定窗边界可突发、滚动日志精确但成本高、滑动计数近似；Token Bucket 的B/r分别管突发与平均，漏桶的队列/虚拟排程含义不同。
- 身份要可信，成本可加权；准入扣减与业务计费/执行许可不同。
- 读取、补充、判断、扣减须原子；TTL/驱逐/时间跳变/重启都可能改变保证。
- 429 vs 503按契约；Retry-After不是预约，不可越过deadline，已受理副作用不能假装拒绝。
- Redis同主脚本原子不等于跨槽/故障切换强一致；租约预扣、避免双花和无界应急额度。
- 有界缓冲只是边界；Flow需求信用非业务完成，Kafka pause不自动减独立producer速度。
- Queue增长用入减出、清理用出减入，观察最老年龄与字节而不只是depth/Lag。
- 真实容量保留核心，低优先级按契约舍弃/保留进展；滞回与渐进恢复避免再次拥塞。

## 12. 官方核验来源与版本边界

核验日期：2026-12-31。所有配额和容量示例为教学假设，版本相关API/行为以文档核验范围为准。

- [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585#section-4)、[RFC 9110 §10.2.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)、[§15.3.3 202](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3)、[§15.6.4 503](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.6.4)：状态码与等待建议语义，不规定具体计数算法。
- [Redis Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/)、[Lua API](https://redis.io/docs/latest/develop/programmability/lua-api/)、[TIME](https://redis.io/docs/latest/commands/TIME/)：脚本执行、KEYS/ARGV、effects replication（本章脚本按Redis7+）、权威服务器时间。
- [Redis Cluster specification](https://redis.io/docs/latest/reference/cluster-spec/)、[Replication](https://redis.io/docs/latest/manual/replication/)、[WAIT](https://redis.io/docs/latest/commands/WAIT/)：hash tag与多键约束、异步复制及故障边界。latest页面持续更新，部署需锁定具体版本与配置；不提供跨节点强一致承诺。
- [Reactive Streams JVM 1.0.4](https://www.reactive-streams.org/announce-1.0.4)、[JDK21 Flow.Subscription](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Flow.Subscription.html)、[SubmissionPublisher](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/SubmissionPublisher.html)、[BlockingQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html)：按需求发送、取消、JDK API及缓冲策略。真实操作符预取、取消传播需按具体库核验。
- [Kafka 4.1 KafkaConsumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)、[Consumer configs](https://kafka.apache.org/41/generated/consumer_config.html)、[Producer configs](https://kafka.apache.org/41/configuration/producer-configs/)、[Design: Quotas](https://kafka.apache.org/41/design/design/)、[Operations: client quotas](https://kafka.apache.org/41/operations/basic-kafka-operations/)：poll、暂停/恢复、缓冲与按broker的客户端配额，未声称其他版本的默认值或其他消息产品相同。
