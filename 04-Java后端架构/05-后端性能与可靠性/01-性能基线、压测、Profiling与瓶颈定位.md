# 01. 性能基线、压测、Profiling 与瓶颈定位

> 学完本章，应能定义业务成功语义和可重现负载，使用原始数据推算分位、吞吐、并发与积压，解释为什么固定并发可能掩盖真实持续流量下的失败；能根据同一窗口的 CPU、等待、分配、GC、Trace 和 SQL 计划选择诊断工具，并以可证伪假设、对照实验和业务校验完成闭环。
>
> 版本范围：JDK 21（HotSpot）、PostgreSQL 17、Prometheus classic histogram；k6、async-profiler 和 JMH 按末尾官方资料在所用版本核实。所有业务负载和容量曲线均为明确的教学假设，不是生产测量；实际执行的小实验与未执行的集成测试在末尾分别记录。本章讲测量和归因，具体资源池调参、限流熔断及追踪埋点设计在相邻后续章节。

## 一、性能基线：测的是同一个承诺才可比较

### 1.1 从业务操作开始：基线是可复现实验而非单个数字

Baseline（基线）是某版本、环境、数据和负载下的完整测量结果。假设订单 API 做授权校验、创建订单头与明细、提交事务并返回订单号；改代码后，API 只将请求放进任务队列就返回 202。前者延迟从收到请求到提交确认，后者只是到受理确认。即使 HTTP 延迟从 200ms 降到 20ms，也不能称原业务快十倍；必须额外测入队到最终持久化时长、失败和丢失，以及业务成功吞吐。关闭鉴权、约束、审计或同步持久化不是同一契约下的性能优化。

构造一份可供他人复现的实验记录：

| 维度 | 教学示例记录 | 为何影响结论 |
|---|---|---|
| 版本 | Git commit A，镜像 SHA，JDK 21、GC、完整启动参数、数据库17、客户端库 | JIT/GC、驱动或 ORM 行为会改变 |
| 资源与拓扑 | 3 个实例，各 CPU quota=2 vCPU/memory=2GiB；固定 LB、DB 配额/副本；连接池每实例 20 | 横向扩展和共享资源改变饱和点；宿主机容量不等于容器 quota |
| 数据 | 1000 万订单，真实字段大小；最近一页与深页；种子42，最大租户占30% | B-tree / 缓存命中、热点锁、序列化成本不同 |
| 负载 | 列表/详情/创建/更新按 50/30/15/5；固定到达曲线与 token 权限；每次新操作 ID | 单一热键、全读、幂等复用会测到不具代表性的捷径 |
| 初始状态 | 冷启动、暖机与稳态分别报告；依赖的缓存、连接、水位和背景任务明确 | 第二次运行可能命中缓存、JIT 优化，或正处于 autovacuum/压实 |
| 成功条件 | 已确认持久化；合法请求 p99≤300ms；业务失败率≤0.1%；无重复订单 | 不能以受理率、HTTP 200 或空响应代替真实结果 |

实际记录需写**最终生效**的参数（例如容器 cpu.max、连接池生效配置和 JVM flags），不是仅留 Helm 值或环境文件名。数据可重复生成且不含真实用户个人信息。冷缓存并不只指 Redis：DB 缓冲、OS page cache、DNS/TLS、连接池、类加载、JIT profile/编译都影响不同阶段。预热至延迟、编译、分配、缓存命中进入可比较区间后再开始稳态测量；另外单独验证扩容冷启动/失效后的体验，而非把冷样本丢弃。缓存热度或数据增量需重置/固定；不能为了冷测试在共享生产主机上清 page cache。

### 1.2 到达、发送、完成、成功与成功吞吐不是同一个数

对一次业务操作使用唯一 ID，定义测量时间段 60s。假设计划到达 90,000 个操作（1500/s）；工具因无可用 VU 未开始 100；实际开始 89,900；在窗口与约定 drain（等待已开始请求的结束阶段）内收到成功响应且核对持久状态 89,600，200 明确业务失败，100 客户端超时、状态未知。每个唯一操作只归入一类：

- 计划负载 1500/s，实际开始速率按 60s 到达段计 1498.33/s；完成事件的速率必须按完成时窗独立统计（drain 不属于 60s 稳态），不能把跨界完成都除以 60s 当稳态吞吐。
- 此批确认成功比例 89,600/90,000≈99.56%，计划未达成 400（包括未开始与未知）：不能报 0.1% 以内。仅按已开始计算，已知失败+超时=300/89,900≈0.334%，也超过目标。未发出是负载试验不足而非服务器返回错误，单列。
- 若每个超时操作最多再试一次，89,900 是唯一已开始业务数，额外 HTTP 尝试最多100；下游 QPS 与业务吞吐不是一个概念。重试出 2 个成功响应也只可算一条唯一成功业务，需事后以持久状态查重。
- 超时是一类右删失（right-censored）观察：知道客户端等了至少 deadline，未必知道服务何时完成。不要删除超时以美化 latency。分开统计请求延迟（含失败响应与超时等待口径）、成功延迟与超时数/未知最终结果；没有启动的操作没有真实 HTTP latency，不能假造为0ms，也不能说所有计划请求通过。

业务错误要按明确契约：合法写失败、读授权失败、返回错误数据、技术 5xx 与用于主动验证的无效输入分别统计；若错误输入期望 400，不能当系统不可靠。SLO 的分母应由该目标所针对的流量定义。压测通过条件应同时验证目标计划/实际负载、成功率、尾延迟和积压/恢复。记录工具的完成、发送、丢弃和下游重试以区分问题层次。

### 1.3 分位数的机制：为什么不能平均、为何桶边界重要

Latency（延迟）是客户端观察边界的经过时间，Throughput（吞吐）是单位时间通过该边界的事件数量。p99（99th percentile）一种明确计算法为 nearest-rank：n 个样本排序，取第 ceil(0.99*n) 个（1-based）。不同工具可能插值，记录算法与样本数量；不等于最大值或每次都≤该数。

假设两组均 100 次请求：

| 分布 | 平均（ms） | p99 nearest-rank（ms） | max |
|---|---:|---:|---:|
| A: 99×10ms + 1×1000ms | 19.9 | 10 | 1000 |
| B: 97×10ms + 3×340ms | 19.9 | 340 | 340 |

均值一样，B 的 p99 违反 300ms 目标；A p99 达标但仍有一次 1s，故须看超时/失败/极端值。如果 n=50，nearest-rank p99 等于 max；p99.9 在少量样本中不稳定。应按同样窗口、相同业务分组并保存原始分布或合并直方图。跨实例反例：实例 A 有 1000 个10ms，实例 B 有20个1000ms，A p99=10、B=1000；合并 n=1020，第1010个值是1000。算术平均505、按请求量加权≈29.41，都不是总体 p99（Python 已核对）。

Histogram（直方图）存储各延迟区间的计数；Prometheus classic histogram 的 _bucket{le="..."} 是累计计数，单位按埋点（常用秒），_count 是总样本数，_sum 是延迟和。例如某 60s 窗口内 1000 次请求：

| 上界 le（秒） | A 增量 | B 增量 | 合并 |
|---|---:|---:|---:|
| 0.1 | 700 | 180 | 880 |
| 0.2 | 760 | 190 | 950 |
| 0.3 | 790 | 195 | 985 |
| 1.0 | 800 | 200 | 1000 |
| +Inf | 800 | 200 | 1000 |

所有≤0.3s 的比例精确为 985/1000=98.5%（桶边界恰好为目标）。p99 的位置990在 (0.3,1.0]，线性插值得 0.3+(990−985)/(1000−985)×0.7≈0.533s；这是根据分布假设估计，不知道真实值在区间何处。更细的目标附近桶改善分辨率，但增大时间序列；不能只设0.1和1s再期待精确0.3s SLO。PromQL 示意（标准 classic histogram，按相同单位/边界汇总）：

~~~promql
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket{route="/orders"}[5m])))
sum(rate(http_request_duration_seconds_bucket{route="/orders",le="0.3"}[5m]))
/
sum(rate(http_request_duration_seconds_count{route="/orders"}[5m]))
~~~

先对每条 counter 用 rate 处理重启/reset，再按 le 聚合。同一统计边界与窗口，若按 route 分组则保留 le,route；不能把不同桶布局的实例随意混合。Summary 在客户端算出的 φ quantile 一般不可聚合，直接对 p99 数字取 avg/max 均非全体 p99。这里的比例仅针对被埋点的请求，要和入口/生成端超时丢弃、业务失败联合，避免把服务器没收到的请求当成功。指标标签用 route 模板而非订单号，避免无限时间序列。

### 1.4 资源度量：单位、占用与饱和

| 层 | 要同步采集的量 | 解释 |
|---|---|---|
| 入口与客户端 | arrival/started/completed，超时/错误、端到端 histogram | 真实 SLO、测量遗漏 |
| 应用 | 每进程 CPU seconds、CPU quota、throttled periods、heap/RSS、分配 bytes/s、GC、线程状态 | CPU 用量/等待、内存或调度瓶颈 |
| 资源池 | active/busy、max、queue/pending、等待直方图、拒绝 | 并发容量与排队 |
| DB | SQL 调用/业务、锁等待、计划、连接/IO、复制 lag | 共享数据层瓶颈 |
| 远程依赖 | 扇出、尝试/业务、耗时/错误、限流 | 依赖与重试放大 |
| 生成端 | CPU、网络、可用 VU、连接/端口、调度误差、dropped_iterations | 目标负载是否真的发出 |

举例，单实例 2vCPU，500 次真实业务/秒，平均每个业务 CPU 时间=3ms，则需 500×0.003=1.5 core，即配额的75%；若变成 5ms，需2.5 core，2核无法长期满足，即使 host CPU 只报10%。Linux cgroup v2 下 cpu.max="200000 100000" 表示每100ms周期可用聚合CPU时间200ms（约2核额度）；并行4线程可早早消耗预算，随后等待下一周期。cpu.stat 的 nr_throttled、throttled_usec/period/trend 配合 CPU 使用、容器实际 quota 验证；宿主机 CPU 低并不能排除本容器限流，累计 throttled 时间不是单请求延迟。

同样总分配从 100MB/s 变 200MB/s，吞吐也从1000/s到2000/s，则分配/业务都约100kB（十进制）；不能仅凭总分配断言实现更差。只有在统计边界相同、相近负载下，CPU seconds/confirmed business、allocated bytes/op、SQL count/op 等才可用于归因。尾延迟/错误仍需独立验收。更详细的 GC 与对象生命周期见 [GC 专章](../01-Java核心与JVM/05-GC算法、内存泄漏、性能分析与JVM调优.md)。

## 二、负载模型、排队与容量：从实际到达推导

### 2.1 Open vs Closed：并发数不能推出固定到达率

Closed Model（闭环）固定 N 个用户，同一用户上一操作结束并等待 Z（think time）后启动下一操作。稳态、无其他阶段时响应时间定律 X≈N/(R+Z)。假设 N=100、Z=0、平均响应 R=0.1s，约1000/s；R 变1s，则100/s。如果 Z=0.9s、R=0.1s，仅100/s。闭环适合真实用户确实等待上一操作完成的交互场景，不适合假装固定外部到达率。

Open Model（开放）由外部时钟定义计划到达（例如1000/s），上一请求变慢不自动消除接下来该到达的请求。工具需要足够 VU/连接/资源，有工具侧未启动/排队时必须单独记录；也可以模拟泊松或真实突发到达，而非都均匀间隔。开放不保证 SUT 实际收到目标请求，更不保证所有未发送都有可测延迟。

**Coordinated Omission（协调遗漏）反例。** 教学单服务器一次处理1个操作，服务时间10ms；初始空闲，从 t=100ms 到 t=600ms 完全暂停（模拟 GC/依赖卡顿，非真实 GC 实验）。假设开放每100ms启动一个操作，FCFS 排队；闭环仅1 VU，上一完成再等待90ms。所有计划起点 t<1000ms，暂停时排队请求未超时，表按毫秒：

| 到达（open） | 实际开始处理 | 完成 | 用户等待+处理 |
|---:|---:|---:|---:|
| 0 | 0 | 10 | 10 |
| 100 | 600 | 610 | 510 |
| 200 | 610 | 620 | 420 |
| 300 | 620 | 630 | 330 |
| 400 | 630 | 640 | 240 |
| 500 | 640 | 650 | 150 |
| 600 | 650 | 660 | 60 |
| 700/800/900 | 同到达 | 到达+10 | 各10 |

闭环只发起 t=0,100,700,800,900，样本 [10,510,10,10,10]；开放10条 [10,510,420,330,240,150,60,10,10,10]。两者 max/p99 小样本均510，但开放有5/10>100ms，闭环只有1/5>100ms。若真实需求是外部时钟每100ms发请求，闭环漏掉暂停期间本应发生的等待，测量偏乐观；若真实用户确实等待上一请求，则闭环是合适模型，不应把每种闭环都称错误。

更隐蔽的情况：工具按计划 t=200 但自己没有 VU，到610才真正发 HTTP，服务10ms结束。只从实际发出计 latency=10ms，用户计划到完成=420ms；若直接 drop 则无该 HTTP 样本。记录 planned_start、actual_start、finish/dropped（按工具能力或外部调度记录），区别生成器队列与服务队列。对明确固定间隔的测量可以用预期间隔校正遗漏的分布估计，但不能用估算代替已知计划、失败和未完成结果。下面确定性模拟已实际运行（不是网络压测）：

~~~python
import math
p99=lambda a:sorted(a)[math.ceil(len(a)*.99)-1]
def finish(t, free):
    start=max(t,free)
    if 100 <= start < 600:
        start=600
    return start+10
free=0; opened=[]
for t in range(0,1000,100):
    free=finish(t,free)
    opened.append(free-t)
t=0; closed=[]
while t<1000:
    end=finish(t,t)
    closed.append(end-t)
    t=end+90
print(opened, closed, p99(opened), p99(closed))
~~~

### 2.2 Little 定律与资源上界：平均在途不是池大小

Little's Law：稳定系统、长期平均、同一边界、入/出守恒时 L=λW。假设入口业务500/s、平均停留 W=0.2s，则平均在途100（可能包含等待、处理、网络）。不能拿 p99=300ms 代入得到“线程池必须150”。若每业务平均占连接40ms，数据库连接边界 L_db=500×0.04=20；但若有池 max=20 则无余量，服务时间波动/热点会排队。若每请求有2个串行查库各20ms，总占连接40ms，平均仍20；并行可能影响峰值次数和吞吐瓶颈，不能只看业务在途。

单资源上限示例：2vCPU、每业务4ms CPU，理想上界 2/0.004=500/s（不留余量也不计其他进程）；连接20个，平均持有80ms/业务，连接资源上界20/.08=250/s。假设这两者是唯一瓶颈，开放400/s时数据库约250/s，不能期望加 CPU 让吞吐达到400。每秒队列+150，初始0；有界等待队列 300 个（不含20在服务）在约2秒被填满，随后持续约150/s工作必须拒绝/延后；实际离散过程由服务时间与并发决定。这是流体近似，不是 p99 预测。若共享 DB 总容量600/s，3应用实例即便理论可各400/s也不能乘出1200/s有效吞吐。

另一例：到达1000/s、完成800/s且无 drop 时，60s 后未完成差额12,000；若实际有限队列，只会接受至上限，之后拒绝或阻塞。长队列推迟失败并增加内存/尾延迟。Little 的稳定假设不成立时不要套稳态公式；应用每个窗口监测 arrived−completed−rejected 的积压趋势并与队列指标对账。

### 2.3 饱和前为何尾延迟已上涨：简单模型与限制

为了理解拐点，用 M/M/1 教学模型：1个服务台、Poisson 到达 λ、指数分布服务时间、平均服务能力 μ=100/s、无限队列、稳态 λ<μ。在这些假设下平均停留 W=1/(μ−λ)（包括处理），平均服务时间10ms：

| λ（/s） | ρ=λ/μ | W（ms） | 其中平均等待（ms） |
|---:|---:|---:|---:|
| 50 | 0.5 | 20 | 10 |
| 80 | 0.8 | 50 | 40 |
| 95 | 0.95 | 200 | 190 |
| 100或更多 | ≥1 | 无有限稳态 | 不用此公式 |

为什么？资源空闲概率低，多个到达重叠后只能排队；负载越接近服务能力，突发和时长波动越难消化。现实多线程、多阶段、有限队列、批处理和重尾分布不同，不能把这个公式、某个 CPU利用率阈值当生产容量保证。压测曲线要同时观察吞吐、p99、错误和 queue slope，确定**满足 SLO 的最大稳定到达率**而不是最大吞吐或接收峰值。

### 2.4 预算、超时与重试：用时间轴而非只看平均处理

假设全链路 deadline=300ms，请求从 t=0 开始，入口排队至 t=180、取连接至 t=220、调用依赖开始。此时只剩80ms（还需留本地响应/清理）；若给依赖独立300ms，最迟到520ms，客户端早在300ms超时。应传递 deadline/remaining budget（使用单进程单调时钟计算 elapsed，跨进程传递可解释的预算），并检查取消是否真正生效。超时后后台事务仍可能提交，补发必须带同一业务ID并验最终状态。

假设调用链 A→B→C，每一层各允许**最多3次总尝试（含初次）**，若入口客户端也重试且每次都耗尽下游尝试，最底层最多 3×3×3=27 次；若说“重试3次”意味着4次总尝试，则是64。不要混用术语。实际重试可能因 deadline 中断，压测记录真实下游 attempts/business 而非把最大理论当实测。若 DB 只有600/s能力，客户端业务300/s×3尝试已足以过载，且错误引发更高重试压力。队列要有界，验证拒绝/降级及恢复，资源池与超时机制详见本目录 [连接池与背压](02-连接池、线程池、批处理与背压.md) 和 [超时与限流](03-超时、重试、熔断、隔离与限流.md)；本章主要测这些机制的可观测后果。

## 三、五类压测是不同的实验，不是五个工具

### 3.1 改变哪个自变量，观察哪一个失败条件

以下使用同一个订单接口和隔离的测试环境。先假设三台实例在规定的延迟与错误率约束下各可处理 500 req/s（总计 1500），超过该速率时处理能力不会立即提高。数字用于推演，不是实测吞吐量。每轮恢复到相同的初始数据、连接数、缓存状态；只有测试对象不同的变量才更改。

| 实验 | 输入过程（到达率） | 观察和验收 |
|---|---|---|
| 负载测试（Load） | 500/s 预热，1500/s 保持 15 min | 稳定阶段业务成功吞吐、p95/p99、错误率、队列长度和 CPU 开销是否满足承诺；预热不计入成绩 |
| 压力测试（Stress） | 500、1000、1250、1500、1750/s，每档 5 min 并让队列恢复 | 找到最后一个满足 SLO 的档位，再缩小步长；出现确定的失稳条件就停止继续加压，验证回落到 500/s 后能否恢复 |
| 突刺测试（Spike） | 500/s → 2000/s，持续 20 s → 500/s | 峰值时拒绝、积压、过期请求以及弹性扩容的新实例真正 Ready 的时刻；骤降后恢复时间 |
| 耐久测试（Soak） | 1000/s 持续 4 h，包含正常后台任务 | 同样的流量和业务比例下，比较各小时 GC 后存活对象、RSS、连接、线程和队列；发现慢性增长或连接泄漏 |
| 故障测试（Failover） | 1500/s 稳态；在隔离环境撤掉一台实例并观察接管，再恢复 | 健康检查、负载再均衡、在途请求、重试、恢复时间和数据正确性；不能只看幸存节点存活 |

SLO（Service Level Objective）是定义了统计窗口及成功条件的服务水平目标，例如 15 min 内 p99 ≤ 300 ms、失败比例 ≤ 0.1%，且没有重复创建订单。负载低到全过不意味着上限已找到；压力到拒绝也不意味着正式容量等于极限。

**压力测试的安全停止示例。** 每 10 s 检查队列，不允许无上限积压；达到预先约定的队列上限、数据库连接出现持续获取失败、错误率连续两个窗口超过测试保护阈值或发现数据不一致，就停止增压，降载或终止实验。阈值是测试保护措施，不等同于正常请求的 SLO。先在没有生产流量和真实用户数据的环境执行，故障注入只对授权的实验资源。

### 3.2 突刺、扩缩容和故障：先算缺口再选择策略

突刺场景中，假设扩容从检测到新实例可接流量需要 20 s，活跃承载能力始终 1500/s，突刺期间没有丢弃和超时，则每秒净增加 500 个等待中的请求，20 s 后已有 10000 个待处理请求（假设初始积压为零）。若随后到达率降回 500/s，原容量还有 1000/s 可排空积压，理想状态下至少需要 10 s。若队列最多存 600 个请求，则约 1.2 s 即填满；余下的负载必须被明确拒绝、限流或转交其他容量，不能靠把队列设为无界实现低延迟。

这个模型按连续流量近似，未区分正在执行的在途请求。真实结果要对齐每实例到达、完成、放弃、拒绝及队列斜率；如果积压中的请求已超过调用方截止时间，继续执行它们甚至会抢占有效业务的容量。

再看 Failover：按目标 1500/s，3 台均摊是每台 500/s；失去 1 台后 2 台各承受 750/s。即使单台在 SLO 内实测可到 600/s，合计也只有 1200/s，缺口 300/s。若故障持续 10 s 且无拒绝，理想积压会多 3000 个。要在丢 1 台时仍承受 1500/s，需要至少 4 台（剩余 3 台各 500/s），前提是共享数据库和外部依赖也有相应容量、流量可以均匀转移。不能用单实例测得的容量简单乘以实例数来证明共享依赖的上限。

耐久测试不能只比较 JVM heap used 峰值。假设第 1、2、3、4 小时同类回收后的 heap 分别为 400、405、406、405 MiB，峰值却每次达 1 GiB，这更像正常分配与回收；若同类回收后分别为 400、550、700、850 MiB，且业务数据规模不变，才有较强的持续存活增长证据。再找增长的是缓存、未完成任务、监听者、ThreadLocal 或其他引用，不能直接把增长定性为泄漏；检查 RSS 与 off-heap 另见第 4 节。

### 3.3 k6：由调度器发起迭代，VU 执行迭代

Virtual User（VU）是执行测试脚本的工作单元，并不是一条 HTTP 连接或系统内部线程。Iteration 是一次脚本函数执行，一个迭代可以发零个、一个或多个请求。这里选择一个迭代恰好发一个 HTTP 请求，才能直接将迭代到达率对应到请求发起计划。脚本示例面向 **本地实验环境**，假定已有只读接口 /orders/42，返回 JSON 对象且 id 为数字 42。未安装 k6、未对该接口运行，因此没有虚构测试结果。

```javascript
// perf.js
import http from 'k6/http';
import { check } from 'k6';
import { Trend } from 'k6/metrics';

const base = __ENV.BASE_URL || 'http://127.0.0.1:8080';
if (base !== 'http://127.0.0.1:8080') throw new Error('local lab only');
const clientElapsed = new Trend('client_elapsed_ms', true);
export const options = {
  scenarios: {
    read: {
      executor: 'constant-arrival-rate',
      rate: 100, timeUnit: '1s', duration: '60s',
      preAllocatedVUs: 50, maxVUs: 200,
      gracefulStop: '5s'
    }
  },
  thresholds: {
    'client_elapsed_ms': ['p(99)<=300'],
    http_req_failed: ['rate<=0.001'],
    checks: ['rate>=0.999'],
    dropped_iterations: ['count==0']
  }
};
export default function () {
  const started = Date.now();
  const r = http.get(base + '/orders/42', {
    timeout: '1s', redirects: 0, tags: { name: 'GET /orders/:id' }
  });
  check(r, {
    'correct order': res => {
      if (res.status !== 200) return false;
      try { return res.json('id') === 42; }
      catch (_) { return false; }
    }
  });
  clientElapsed.add(Date.now() - started);
  // checks 失败会记录指标，不依赖 throw 终止下一次迭代。
}
```

```bash
k6 run perf.js
```

- 调度器以 100/s 均匀启动迭代，60 s 计划约 6000 次，等待空闲的 VU 执行；延迟上升时需要更多 VU，而不是自动降低设定速率。若无可用 VU 且不可再增长，记录 dropped_iterations；超时或被终止的在途迭代另外核对。
- 平均每次迭代 200 ms 时，Little 定律估计 100 × 0.2 = 20 个平均活跃 VU；若变成 2 s（例如更长的脚本或改变 timeout），平均需求变为约 200 个，已接近 maxVUs、还没有波动余量。preAllocatedVUs 过少，运行期分配 VU 本身会扰动结果；先按预期耗时与波动留余量，观察压测机 CPU、内存、网络及 VU 饱和。
- http_req_duration 是 sending + waiting + receiving，不包含 request blocked、连接建立等阶段；client_elapsed_ms 是一次脚本内 HTTP 调用和校验的粗粒度时间（Date.now 毫秒级），也不包括未被调度的迭代等待，二者的 p99 不必相同。异常响应仍记录耗时，按成功/失败再分组观察。http_req_failed 依据 HTTP 预期响应判断（默认通常 2xx/3xx），不证明订单内容正确；check 在这里补上业务语义，threshold 才使不达标时的测试退出状态失败。
- 如果实际启动 5700 次、dropped_iterations=300，已执行请求全部 200 OK，也不能声称通过 100/s：计划流量少了 5%。先检查是否生成端资源不足或 SUT 延迟把 VU 用尽；仅增大 maxVUs 后再次按同一条件测量，不同时修改后端。
- 若改为 `executor: 'constant-vus', vus: 50, duration: '60s'`（移除 rate、timeUnit、preAllocatedVUs、maxVUs），每个 VU 完成后再开始下一轮，变成闭环模型；同样的 200 ms 耗时理想情况下约 250/s，耗时 1 s 则约 50/s。这个结果代表固定并发用户的行为，不是固定 100/s 到达的容量。

因此发布门槛不能只取一行工具摘要；需要把入口到达、完成与业务副作用对账，并保存测试脚本、数据集、运行版本和时间窗口。

## 四、Profiling：从 CPU、等待、分配到引用证据

### 4.1 CPU profile 和 Wall-clock profile 看的是不同的时间

Profiling（性能剖析）通过采样运行栈、记录事件或插桩，将消耗归因到代码和状态。CPU sampling 周期性记录正在 CPU 上执行的线程，回答谁消耗计算资源；wall-clock sampling 按经过时间对线程栈采样，可以看到等待锁、park、阻塞 I/O 等。它们的权重、采样频率和线程过滤方式由工具决定，不能把 wall 样本比例直接读成单个请求延迟比例。系统处于 8 核运行 1 s 的窗口时，累计线程 CPU 时间最多约 8 CPU-s；许多同时阻塞的线程则可贡献远超 1 s 的累计等待。

一个 CPU 火焰图（Flame Graph）是栈样本的聚合，不是时间轴。纵轴是调用深度，横向宽度通常表示某方法在样本中的权重，包括它调用的子方法（inclusive）。假设 1000 个等权 CPU 样本：

```text
orders.handle                       1000
├── serialize                        600
│   ├── encode                       400
│   └── serialize 自身               200
└── price.compute                    400
```

serialize 的 inclusive 是 60%，self/exclusive 是 20%，encode 是 40%；三者不能再相加为额外 120%。若只优化 serialize 自身使它快一倍，理想情况下 CPU 消耗减 10%，不是减 30%。若请求在数据库连接池等待 100 ms，而 CPU 工作仅 5 ms，CPU 火焰可能把 serialize 画得很宽，却解释不了大部分响应耗时。先定位延迟发生的线程与等待状态，再选 CPU 或 wall/锁/trace。

### 4.2 实验：相近的墙钟耗时为什么对应完全不同的 CPU

下面程序用 Java 21 的 ThreadMXBean 获取当前线程 CPU 时间，分别执行约 200 ms 纯计算和 sleep。还用两个线程复现 monitor 竞争：holder 持有 lock，latch 通知 waiter 开始争用；主线程观察 BLOCKED 后再等约 100 ms，释放 holder；JFR 记录 waiter 等待进入 monitor 的事件。两个 latch 分别表示“锁已经持有”和“可以释放锁”，而不是靠假设线程调度顺序。

```java
import java.lang.management.ManagementFactory;
import java.nio.file.*;
import java.time.Duration;
import java.util.concurrent.*;
import jdk.jfr.*;
import jdk.jfr.consumer.*;

class ProfileLab {
    static volatile long sink;
    static final Object lock = new Object();
    public static void main(String[] args) throws Exception {
        var bean = ManagementFactory.getThreadMXBean();
        if (!bean.isCurrentThreadCpuTimeSupported()) throw new UnsupportedOperationException();
        bean.setThreadCpuTimeEnabled(true);
        long w = System.nanoTime(), c = bean.getCurrentThreadCpuTime();
        long x = 1;
        while (System.nanoTime() - w < 200_000_000L) x = x * 31 + 1;
        sink = x;
        System.out.printf("busy wall=%.1fms cpu=%.1fms%n",
          (System.nanoTime()-w)/1e6, (bean.getCurrentThreadCpuTime()-c)/1e6);
        w = System.nanoTime(); c = bean.getCurrentThreadCpuTime();
        Thread.sleep(200);
        System.out.printf("sleep wall=%.1fms cpu=%.1fms%n",
          (System.nanoTime()-w)/1e6, (bean.getCurrentThreadCpuTime()-c)/1e6);

        var entered = new CountDownLatch(1);
        var release = new CountDownLatch(1);
        var waiter = new Thread(() -> { synchronized(lock) { sink++; } }, "lab-waiter");
        var holder = new Thread(() -> {
            synchronized(lock) {
                entered.countDown();
                try { release.await(); } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            }
        }, "lab-holder");
        Path out = Path.of(args[0]);
        try (var r = new Recording()) {
            r.enable("jdk.JavaMonitorEnter").withThreshold(Duration.ZERO).withStackTrace();
            r.start();
            holder.start();
            try {
                if (!entered.await(2, TimeUnit.SECONDS)) throw new AssertionError("holder");
                waiter.start();
                long end = System.nanoTime() + 2_000_000_000L;
                while (waiter.getState() != Thread.State.BLOCKED && System.nanoTime() < end)
                    Thread.sleep(1);
                System.out.println("waiter state=" + waiter.getState());
                if (waiter.getState() != Thread.State.BLOCKED) throw new AssertionError("waiter");
                Thread.sleep(100);
            } finally { release.countDown(); }
            holder.join(); waiter.join();
            r.stop(); r.dump(out);
        }
        boolean found = false;
        try (var f = new RecordingFile(out)) {
            while (f.hasMoreEvents()) {
                var e = f.readEvent();
                if (e.getEventType().getName().equals("jdk.JavaMonitorEnter")
                    && e.getThread().getJavaName().equals("lab-waiter")) {
                    found = true;
                    System.out.printf("%s %s %.1fms%n", e.getEventType().getName(),
                      e.getThread().getJavaName(), e.getDuration().toNanos()/1e6);
                }
            }
        }
        if (!found) throw new AssertionError("monitor event absent");
    }
}
```

```bash
# 保存为 ProfileLab.java，在本机临时目录运行
java -Xmx64m ProfileLab.java lab.jfr
```

本章实际在隔离环境用 OpenJDK 21.0.13.1 源文件启动器运行成功（退出码 0）：

```text
busy wall=201.5ms cpu=201.2ms
sleep wall=200.7ms cpu=0.5ms
waiter state=BLOCKED
jdk.JavaMonitorEnter lab-waiter 104.1ms
```

精确毫秒值受机器与调度影响，不是生产 benchmark。若将 sleep 改为计算，wall 时间可能仍相近，但 CPU 时间会上升；若取消 holder 对同一 lock 的占用并移除 BLOCKED 断言，waiter 不再经历这种 monitor 等待。若只把 JFR 的阈值改为 200 ms，在本例约 104 ms 的竞争可能不出现在记录中，末尾 found 断言将失败。**缺少事件不证明竞争不存在**，还要查看事件是否启用、阈值、时间窗口和栈是否采集。

### 4.3 选择工具与采集边界

| 目标 | 证据来源 | 证据不能独立证明什么 |
|---|---|---|
| CPU 高频方法 | JFR ExecutionSample、async-profiler CPU | 不是 API p99 或确切方法调用次数；采样会遗漏短执行 |
| 等待、同步 | wall profile、JFR JavaMonitorEnter / ThreadPark / SocketRead 等事件，线程栈 | 多线程累计等待不等于一个请求的关键路径 |
| 分配速率 | JFR ObjectAllocationSample（看权重）、async-profiler alloc | 分配过的对象不一定继续存活，采样次数不等于对象总数 |
| GC 停顿与活动 | GC log、JFR GC 事件、时间序列 | GC 活动多不必然是 p99 的原因；还需匹配请求时间 |
| 保留内存与引用链 | Heap dump 的 dominator、retained size、GC Roots | 只覆盖 Java 堆快照；不能直接解释 native RSS |
| 线程阻塞与死锁 | Thread dump / ThreadMXBean，间隔重复采集 | 一张快照不说明等待持续多久，RUNNABLE 也不证明在占用 CPU |

JDK 21 的 JFR（Java Flight Recorder）在 JVM 内记录带时间的事件，可配置启动、事件阈值、采样周期、栈、持续时间。JMC（JDK Mission Control）可打开录制文件并按窗口、线程、事件查看。async-profiler（本章以 v4.2 模式文档为参照）则提供特定的采样模式，在 Linux 等受支持环境中可取得 Java/native 栈，具体可用事件和权限依赖 OS、版本、内核。因此不是二选一：持续记录用于发现某个 30 s 事故窗口，再用针对该问题的短 profile 提高证据分辨率。

以下 JDK 21 工具及 async-profiler 分析命令是运维用法示意，**未在当前环境执行**（实际实验使用上一节 JFR API；环境没有 jcmd/jfr/asprof CLI）。仅在授权测试 JVM 采集；生产需要独立评估磁盘、采集开销、权限与敏感信息。

```bash
# PID 必须是本实验进程；确保输出目录对目标 JVM 可写
jcmd "$PID" help JFR.start
jcmd "$PID" JFR.start name=perf settings=profile duration=60s filename=/tmp/perf.jfr
jcmd "$PID" JFR.check
jfr summary /tmp/perf.jfr
jfr print --events jdk.JavaMonitorEnter,jdk.ThreadPark /tmp/perf.jfr

# 使用安装版本自带 help 核对模式；分别运行，而不是同步混合比较
asprof --help
asprof -e cpu  -d 30 -f /tmp/cpu.html  "$PID"
asprof -e wall -d 30 -f /tmp/wall.html "$PID"
asprof -e alloc -d 30 -f /tmp/alloc.html "$PID"
asprof -e lock -d 30 -f /tmp/lock.html "$PID"
```

使用 default 或 profile JFR 配置时，应检查实际事件配置；profile 通常提供更详细采集且开销更大，不能承诺固定开销。JFR 的 ObjectAllocationSample 是按采样权重估算分配量；具体事件模式取决于 JDK 配置，不能假定所有对象分配都被记录。要验证采集扰动，应对相同负载分别运行未采集与采集版本，比较 CPU、吞吐和 p99。

### 4.4 分配热点、GC 与真正的内存保留

设某个 JSON 方法每请求短命分配 100 KiB，每秒 1000 次，理论分配速率约 97.7 MiB/s。即使这些对象均能回收，也可能引起更频繁的年轻代 GC、额外 CPU 和暂停。若另一个 Map 每秒新增 100 个对象、每个可达对象图 10 KiB、不淘汰，假设无共享引用，20 min 后约保留 1172 MiB。两者需要不同证据：

- 前者 allocation profile 中很宽，GC 后 live set 却稳定，先减少临时复制、一次性大对象或重复序列化，再比较每成功请求分配字节、GC 频率和延迟。
- 后者 heap dump 可看到 Map → Entry → Value 的引用链。浅大小（shallow size）只包含对象自身；retained size 在给定堆图中估计若该对象不可达而可释放的对象大小，不能直接等于所有被它引用的对象大小（共享引用可能仍使子对象可达）。找 GC Roots 到 Map 的路径，验证生命周期和淘汰机制，而不是盲目增大 Xmx。
- 若 Java heap 回收后稳定而 RSS 增长，排查 direct buffers、线程栈、Metaspace、JIT/native 分配、映射文件；容器 memory limit 可能在 Xmx 尚未达到时被触发。NMT（Native Memory Tracking）用于 HotSpot 自身部分 native 内存分配统计，不能涵盖所有外部库或等同 RSS。

```bash
# JVM 启动参数（JDK 21，实验用；磁盘路径和保留大小需按环境配置）
java -Xmx512m -Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20M \
  -XX:NativeMemoryTracking=summary -jar app.jar
jcmd "$PID" VM.native_memory baseline
jcmd "$PID" VM.native_memory summary.diff
# 只在确实需要引用证据且预留足够磁盘、暂停预算时
jcmd "$PID" GC.heap_dump /tmp/heap.hprof
```

JDK 21 jcmd 文档将 heap dump 标为高影响操作，默认可能请求 full GC（-all 选项有不同语义）；大堆可能产生很大的文件、停顿和大量 I/O，dump 可能包含凭证、请求数据，不应直接公开。以上命令未执行。具体收集器和 JVM 调参在[GC 与 JVM 调优](../01-Java核心与JVM/05-GC算法、内存泄漏、性能分析与JVM调优.md)展开，这里只从观测证据选择诊断工具。

### 4.5 Thread dump：把状态与时间结合

在 3 次相隔 5 s 的线程快照中，假设 40 个工作线程总有 36 个停在同一连接池获取栈，另有连接池 active=20/max=20，pending=36，数据库查询 p99=1.2 s。合理假设是连接被慢 SQL/长事务占用造成排队，应查连接持有时间、SQL 和数据库锁。把线程池从 40 加到 200 可能只增加 160 个等待者。反过来，如果数据库连接持有很短、查询无慢点，但池大小是 2 且正常并发需求 20，才考虑适量增加池并验证数据库容量。

JDK Thread.State 中 BLOCKED 指等待 Java monitor；WAITING、TIMED_WAITING 包括 join、park、sleep 或 Object.wait 等；Object.wait 会释放该对象的 monitor，而 Thread.sleep 不会主动释放持有的 monitor。RUNNABLE 可能包含正在运行、等待 OS CPU 调度或 native 调用，不等于 CPU 100%。Java deadlock 检测只覆盖相应 JVM monitor/ownable synchronizer，不会自动识别跨服务业务环路。

```bash
# 示意：本轮未运行 CLI，实际实验已观察 BLOCKED 和 JFR monitor 事件
jcmd "$PID" Thread.print -l > threads-1.txt
sleep 5
jcmd "$PID" Thread.print -l > threads-2.txt
```

注意快照的线程与监控时间是否同一窗口，锁对象身份、owner、调用栈是否一致。更完整的线程/池/背压实现参见[连接池、线程池、批处理与背压](02-连接池、线程池、批处理与背压.md)。

## 五、从指标到证据：Tracing、SQL Plan 和实验归因

### 5.1 Trace 的关键路径不是所有 span 的时间相加

Trace 表示一次跨进程或跨线程调用的因果链，trace ID 用于把关联记录聚在一起，span 表示一个操作及其开始、结束、父子/链接关系、状态与属性。入口 HTTP span、数据库 client span、下游 server span 可能互相包含或平行发生。如果按所有 span duration 求和，会重复计算包含和重叠的时间。

一个虚构的请求（同一时钟归一后的毫秒轴）：

| 时间 | 操作 | 耗时 |
|---|---|---:|
| 0–10 | 入口接收、调度等待 | 10 |
| 10–30 | 数据库连接池获取 | 20 |
| 30–80 | 异步查询商品信息 | 50 |
| 30–150 | 异步请求价格服务 | 120 |
| 150–170 | 合并并编码返回 | 20 |

查询和价格在 30ms 同时发起，必须都成功才能编码，总耗时是 10+20+max(50,120)+20=170ms，不是 220ms。若只把查询从 50ms 缩短为 10ms，价格仍占关键路径，总耗时保持 170ms（假设无资源竞争）。若将价格从 120 缩至 40ms，则查询变为关键路径，总耗时 10+20+50+20=100ms，继续优化价格到 20ms 不会减少这一请求的关键路径。这是选择优化目标时最有用的反例之一。

若两个任务不是并行，而是先取得商品再用商品版本查询价格，则应串行相加；不能擅自并行化有数据依赖或一致性要求的任务。同一个请求内部的计算也不等于总体的 p99：不同请求的最长部分可能不同，因此 p99(A)+p99(B) 不必等于 p99(A+B)。

排查 trace 要追同一请求的连接等待、应用排队、下游 client 与 server 行为。跨机时钟偏差、未插桩的等待、部分采样、未传播 trace ID 会留下空隙或错误的时序。慢查询采样可以帮助定位个例，不能单独推断全部请求的失败率。不要把用户 ID、完整 URL、请求正文无约束放进 metric 标签或 span，避免敏感数据泄露和高基数开销；使用有限的 route 模板和可控采样，必要时保留受保护的诊断样本。

### 5.2 SQL 查询慢：先弄清调用次数，再读执行计划

假设列表接口返回 100 个订单，先一次读取订单 ID，再对每个 ID 单独查询明细。每请求 101 次 SQL，即使每次平均只耗 2ms，串行部分也约需 202ms，并且 500 个列表请求/s 会发出 50,500 SQL/s。若用同一权限约束下的 JOIN 或批量 IN 查询，降为 2 次 SQL，请求数降到 1000 SQL/s，但必须检查 JOIN 的行数膨胀、分页语义、大批参数与返回数据量，不能只比较调用次数。这里是 N+1 问题，和单条 SQL 缺索引是不同故障。

执行计划（Execution Plan）说明查询引擎打算怎样访问数据与连接关系：扫描、索引、排序、聚合等算子，以及估计成本与行数。在 PostgreSQL 17 中，可对隔离库的只读查询使用：

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, amount FROM orders
WHERE customer_id = 42 AND status = 'PAID'
ORDER BY id DESC LIMIT 5;
```

- EXPLAIN 不执行该查询，给出优化器估计；加 ANALYZE 执行实际查询，提供实际时间、行数、loops 等信息（EXPLAIN ANALYZE 修改语句会真的修改数据，且本身可能耗资源）。不要把它当成无副作用的生产排查操作。
- 若内层节点显示 actual rows=100 loops=20，通常表示平均每次循环返回 100 行，共约 2000 行；行数只估 1 说明数据分布、统计信息或参数相关性可能使计划选错。成本是优化器模型中的相对单位，不是毫秒。节点耗时可能包含子节点，不要直接相加。
- shared hit 表示在 PostgreSQL shared buffers 中找到块，shared read 表示需要读取块进入 shared buffers（仍可能命中 OS page cache，不等同每次物理设备 I/O）。实际观察还应关注锁、连接等待、物理 I/O、行数和排序是否溢出内存。以上 PostgreSQL 命令未在本轮执行。

为验证“改变访问路径但保留结果”的概念，我们用本地 SQLite 3.55.0 内存数据库跑一个不依赖外部服务的最小实验。它不是 PostgreSQL 执行计划或性能的替代验证。表中插入 10000 行，客户编号 id%100，偶数订单为 PAID；42 号客户的订单因此均为 PAID。

```python
import sqlite3

c = sqlite3.connect(':memory:')
c.execute('CREATE TABLE orders(id INTEGER PRIMARY KEY, customer_id INTEGER, status TEXT, amount INTEGER)')
c.executemany('INSERT INTO orders VALUES(?,?,?,?)', [
    (i, i % 100, 'PAID' if i % 2 == 0 else 'NEW', i * 10)
    for i in range(1, 10001)
])
q = 'SELECT id, amount FROM orders WHERE customer_id=? AND status=? ORDER BY id DESC LIMIT 5'
for stage in ('before', 'after'):
    if stage == 'after':
        c.execute('CREATE INDEX idx_orders_customer_status_id ON orders(customer_id,status,id DESC)')
    print(stage, c.execute('EXPLAIN QUERY PLAN ' + q, (42, 'PAID')).fetchall())
    print(c.execute(q, (42, 'PAID')).fetchall())
```

实测输出（计划的其他数字由 SQLite 版本决定，此处突出访问路径与返回行）：

```text
before ... SCAN orders
[(9942, 99420), (9842, 98420), (9742, 97420), (9642, 96420), (9542, 95420)]
after ... SEARCH orders USING INDEX idx_orders_customer_status_id (customer_id=? AND status=?)
[(9942, 99420), (9842, 98420), (9742, 97420), (9642, 96420), (9542, 95420)]
```

没有索引的 SCAN 也不意味着必定读取整个表：这里按 rowid 降序并有 LIMIT，找到 5 条即可停止。新索引可以先定位到 customer_id/status 的连续范围，再按 id 顺序取得 5 条；amount 不在索引中，通常还要回表取值。换为 customer_id=43、status='PAID'，结果为空（所有该客户 id 都是奇数）；新访问路径不改变这个结果。索引的代价是维护额外结构、写放大、磁盘和缓存占用；应以读写混合负载检查结果，而不是见到 SEARCH 就宣布上线。

### 5.3 从症状提出能被推翻的假设，而不是立刻调参

Metric → Layer → Profile/Trace/Plan → Hypothesis → Change → Retest。每一步产物是可检查的证据或可反驳的预测。

| 同负载出现的症状 | 取证与可能机制 | 改一项验证；如果预测失败 |
|---|---|---|
| 应用 CPU 高、GC 频繁 | CPU 栈序列化宽，allocation 按业务归一化也增加，存活集稳定 | 去掉一次重复编码；预期 CPU-s/成功请求与 B/请求下降，若不变检查其他代码或压测请求形状 |
| CPU 利用低但 p99 增长 | 看 pool pending、长事务/锁、wall profile、trace 的等待段 | 若慢 SQL 持连接，优化该 SQL，预期连接占用时间及排队下降；若 DB 正常再查外部依赖/限流 |
| 宿主机 CPU 低，容器 throttle 上升 | 部署配额小于 runnable 需求 | 保持其他配置，验证合理增配或减少每次 CPU 开销后 throttle 下降；不能仅依据宿主机平均闲置 |
| 单机 CPU 更低，全站吞吐未升 | 数据库/网络/外部 API 是共享上限，或负载不均、热点 key | 在新旧实例同负载比较下游调用数和等待，进一步测整站瓶颈；不要只增加实例 |
| 内存增长，GC 后 live set 无明显变化 | native 内存或容器其他进程；分配热点不等于泄漏 | NMT、RSS、容器 memory.stat、线程数等交叉比对，定位增长范围再改 |

相关性只决定下一步调查，不足以建立因果。比如 GC 和高 p99 同时出现，可能共同由突刺导致。把假设写成“移除第二次序列化后，预期分配与 CPU/request 降低，若 GC 停顿是慢请求的主要因素，慢请求与 GC 的重叠比例也降低”。这样即使指标不符，也能收敛到另一个原因。

### 5.4 Amdahl 定律与微基准：优化局部收益怎样折算

设串行请求 100 ms，某纯 CPU 算法占 20 ms，其他耗时 80 ms 不变。局部算法加速 s 倍时，总体加速比为 1/((1-p)+p/s)，p=0.2。s=2 时总耗时 80+10=90 ms，整体约 1.111 倍；s→∞ 时也只有 1.25 倍。该模型只承诺这些假设下的串行耗时，若线上队列、并行关系或共享依赖随优化变化，端到端表现可能不同。CPU 饱和附近节省少量服务时间可能显著减少排队；反过来下游过载会抵消局部改进。

Java 微基准（Microbenchmark）旨在隔离小范围算法/对象操作成本，而非测生产 RPS。在 HotSpot JVM 里，JIT 会在代码多次执行后编译、内联、消除无效计算（Dead Code Elimination，DCE）、折叠已知常量。如果手写循环 “调用方法但不使用结果”，可能测的是空循环；热代码与冷启动也不具相同特征。

```java
// JMH 1.37 示例，放入已配置 annotation processor 的 JMH 项目。
// 本轮未安装 JMH，未执行该 benchmark，不给出虚构耗时。
import java.util.concurrent.TimeUnit;
import org.openjdk.jmh.annotations.*;

@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@Warmup(iterations = 3)
@Measurement(iterations = 5)
@Fork(2)
public class HashBench {
    @Param({"100", "1000"})
    public int n;

    @Benchmark
    public int fold() {
        int h = 1;
        for (int i = 0; i < n; i++) h = 31 * h + i;
        return h;
    }
}
```

JMH 为每个参数执行独立试验，fork 隔离 JVM 状态，warmup 后才统计 measurement；返回值由框架消费以避免简单死代码消除。Scope.Thread 使 state 按测试线程独立，不能用此实验推断共享锁竞争。n 是参数化输入，但真实业务的输入分布、编译优化与不同代码形态仍要核对。若测分配，可以在本地安装 JMH 后使用其 GC profiler 对比 B/op，注意测的是这个 benchmark 的 op，不是订单 API 的 op。

Microbenchmark 可回答“实现 A/B 每次运算的局部成本”，宏观压测必须回答“在固定业务形状、真实依赖、并发与错误语义下，用户 QoS 和资源是否改善”。顺序是宏观证据 → 局部实验 → 宏观复测，不用笔记本的纳秒结果承诺生产吞吐。

## 六、完整订单压测案例：同一基线、两轮诊断与验证

### 6.1 先固定输入及验收

**以下全是虚构的实验设计和算术推演，非本仓库实测。** 三台应用实例，每台 2 vCPU；测试数据库一千万条订单；读写比例 80/20，其中热点租户占总流量 30%。入口目标 1500 个业务操作/s，服务目标 p99 ≤ 300ms、错误比例 ≤ 0.1%、写不重复。假定操作每次只发一次 HTTP 请求；重试另计物理请求，并按操作 ID 归属。

设稳定阶段 15 min，总计划 1,350,000 次操作，读 1,080,000、写 270,000、热点租户 405,000。如果具体需求不允许写入失败，按更严格写业务承诺另定；当前测试允许可明确失败的写，但不允许重复写、不允许将超时的未知写当作未写。读取用多种页码与详情、限制每页记录数；写包括创建和状态更新。每个唯一创建操作使用不可重复的 operation ID；另跑同 ID 重放场景，按记录状态与关联 ID 验证是否只产生一个副作用。认证、租户权限、序列化、数据库事务、缓存正常启用。

固定测试装置：镜像/commit、JDK、JVM 参数、容器配额、测试数据快照及随机 seed、缓存热度与 TTL、数据库规格和索引、连接池、外部调用模拟的时延/错误分布、工具版本。先独立预热并确认数据准备完成；之后执行 500/1000/1250/1500/s 分档，每档独立记录，目标稳定阶段维持 15 min，阶段间恢复队列。突刺、耐久、故障另做并设置停止条件，防止状态污染。

### 6.2 从基线观察到两次单变量变更

示例表假设各行均为恢复初始状态后实际发出 1500/s、持续 15min、生成端无 dropped iterations；“成功/最终失败”按同一操作计数，观察延迟含确认与失败，业务正确性另做对账。CPU 为三台之和的平均实际用核数（最大约 6），不代表瞬时均匀；分配量为应用处理每个成功操作的总分配归一值。所有数字只是为解释决策构造。

| 观测 | A 原基线 | B 去掉一次重复 JSON 编码 | C B + 为慢查询加匹配索引 |
|---|---:|---:|---:|
| 计划/实际操作数 | 1,350,000 | 1,350,000 | 1,350,000 |
| 确认成功 | 1,323,000 | 1,336,500 | 1,349,325 |
| 最终失败 | 27,000 (2%) | 13,500 (1%) | 675 (0.05%) |
| 成功吞吐（/s） | 1470 | 1485 | 1499.25 |
| 全操作 p99（ms） | 1000 | 740 | 240 |
| 应用 CPU（cores） | 5.7 | 4.1 | 4.0 |
| CPU/成功操作（ms） | 3.88 | 2.76 | 2.67 |
| 分配/成功操作（KiB） | 100 | 65 | 64 |
| DB 连接获取 p99（ms） | 650 | 610 | 35 |
| 慢查询 p99（ms） | 450 | 450 | 80 |
| 已确认的重复创建 | 0 | 0 | 0 |

**第一轮假设：** A 中 CPU 使用 5.7/6=95%，且 CPU profile 指向重复 JSON 编码，allocation profile 显示编码相关短命对象；若去掉重复编码，CPU/业务和分配/业务都应减少。A→B 支持该假设（每成功操作 CPU 约下降 29%，分配约下降 35%），但 p99 仍超标，不能宣布容量达标。编码逻辑修改后必须校验价格、字段和权限输出等价；如果编码缓存带来跨租户错误，应拒绝该优化。

**第二轮假设：** B 的平均 CPU 降至约 68%，连接获取 p99 仍 610ms。选取慢 trace 发现 DB span 前获取连接耗时很高；pool active 达到上限，DB 的订单列表查询实际扫描大量不匹配行，查询持有连接时间长。先只增加匹配索引，预期降低查询耗时与连接占用，继而减少等待。B→C 支持；索引带来写成本，需要在 20% 写比例下检查写延迟和数据库 WAL/磁盘空间。这里没有在同一次变更里扩大连接池或改变 JVM 配置，以便归因。连接获取 p99 与查询 p99 不必来自同一个请求，不要加起来指称必然超出 API p99。

C 在这一组虚拟结果满足总体延迟、错误率和重复写条件，但还应按读/写、热点租户、结果状态分组验证（写错误是否集中、权限是否正确）；已确认重复数为 0 还需对所有实际操作 ID，包括超时后状态未知的写，检查服务端持久化记录。仅仅 HTTP 200 并不是验收完成。

### 6.3 如何复现、反证、做回归门槛

1. **生成端自证。** 每台工具机记录计划、启动、失败、完成、取消与丢弃迭代，监控 CPU、NIC、TLS 建连耗时、端口/连接资源。实际仅 1000/s 时的低延迟不能声称通过 1500/s。增加生成器再比较，若应用同样配置下实际到达率明显提升且旧生成器已饱和，说明此前有工具限制；还需控制不同连接数造成的分布变化。多机聚合直方图而非平均分位，校准时钟以匹配 trace 与阶段。
2. **比较一项变化。** 重复至少若干独立运行（次数按波动和成本选择）；例如 A、B、B、A 交替，分别恢复数据与缓存并预热，报各轮 sample count、各轮 p99、成功率与 CPU/成功操作，不以最佳单次代替。索引 A/B 应使用独立可恢复测试库，避免一轮建立索引改变另一轮的基线。
3. **检验容量余量。** C 只说明此表的测试点达到目标，不说明可持续最大到达率。如果逐档实验确认单实例安全能力仅 600/s，丢一台仍不足 1500/s；选择增加实例、削减工作、降低承诺流量或独立保留关键业务的容量，并验证共享 DB 上限。安排恢复窗口验证队列不永久积压。
4. **回归门槛。** 用相同 fixture 的小规模 CI 测试发现明显算法退化（不能直接作全站容量承诺），在可比专用性能环境做较完整的负载测试，发布前看回归阈值与多轮波动。若灰度 p99、错误或写正确性不满足明确目标则回滚或停止扩量；回滚配套考虑未完成队列、旧新 Schema 与缓存。切换配置不会瞬间清除积压。

记录模板（填入实测与未执行项，不填虚构数字作为成绩）：

```text
业务承诺：成功定义、样本/窗口、p99、错误、正确性、故障目标
版本装置：commit、配置、资源、工具、数据/seed、缓存/依赖状态
每阶段：计划、实际到达、确认成功/失败/未知、分位和直方图、队列、
        CPU/业务、分配/业务、连接及下游、按业务分组、生成端状态
假设：证据窗口、trace/profile/plan、可反驳预测
变更：仅改何项、读写副作用、安全停止与回退
重测：多轮结果及波动、数据对账、正常/异常路径
结论：最后实际通过的负载点、未验证边界、容量与恢复余量
```

当优化从“单个方法更快”提升到“整站可接受的负载及失败恢复”，才形成有证据的架构决策；不需要再用空泛的治理词汇替代测量。

## 七、面试练习：先给判断，再用机制接住追问

以下均为本章设计的练习题，不是特定公司的官方真题。

### 7.1 如何定位一次 p99 从 200ms 上涨到 700ms 的故障？

**回答：** 我先确定实际到达率、操作比例、成功定义和延迟测量边界是否一致。比如仍是 1500/s、相同读写分布，客户端超时是否计入；再检查应用 CPU、throttle、分配、GC、队列和连接等待的时间序列，并按请求类型和租户切分。若同窗口慢 trace 显示 500ms 花在连接获取，而 DB 连接占满、慢查询持续持有连接，就看查询计划和事务/锁，不会先增加线程。提出可证伪预测，例如索引减少不匹配行扫描后，查询耗时和连接占用、获取等待应该下降；只改这一项，恢复同一基线，交替重复测验证，按业务结果检查写副作用和成本。若预测不成立，更新假设。最后验证整站 p99、成功吞吐、错误率与故障余量，而不只看单条 SQL。

- **追问：为什么不能直接把连接池从 20 改为 100？** 如果连接持有 80ms/业务，20 个池槽理想上界 250/s；资源确实闲置时增池有帮助。但若 DB 服务能力已是 250/s，增池会将应用等待移入数据库，提升锁竞争、内存及 I/O，整体吞吐不一定升，p99 可能变差。
- **再问：单机提高吞吐50%，站点为何没变？** 可能共享数据库仍是600/s的硬上限。CPU profile 只证明单机局部开销；在原业务分布下监测共享资源，直到 API 级结果达标才能证明整站收益。
- **再问：改完 p99 降了，可能是缓存热了怎么办？** 前后使用相同初始状态、预热并检查缓存指标，交替重复运行；若把编码、索引、缓存一起改，不能将效果全部归因为某一因素。

### 7.2 固定 100 并发，无错误，是否可以承诺 1000 RPS？

**回答：** 不可以。设 100 用户前一请求完成才发送下一请求，无思考时间。平均响应100ms时约1000/s，恶化到1s时只产生约100/s。真实持续到达1000/s时则会排队；我会使用开放到达率模型测试固定1000/s，并检查生成端是否真的启动了所有计划迭代，分开报告延迟、丢弃和错误。只有同一场景持续达到目标实际到达率、稳定完成、正确性与 p99 等都满足时，才声明该测试点容量达标。

- **追问：k6 100/s，60s，只启动 5700，全部成功？** 计划6000，掉300（5%），不能宣称100/s通过；查 VU 可用情况、请求耗时以及生成机资源。
- **再问：要配多少 VU？** 一次迭代平均 500ms，100/s 平均需要50个活跃VU，另给抖动、长尾和脚本其他操作留余量；不能用平均数作为严格上限，也不把 maxVUs 当服务线程数。
- **再问：为什么开放模型也可能遗漏？** 没有空闲 VU 的工作根本没有 HTTP 延迟，已经迟到才发出的请求也会少计生成端等待；必须保留计划/实际启动、drop、超时、结束和相应统计范围。

### 7.3 CPU 火焰图最宽函数占60%，是不是优化它就能带来60%延迟收益？

**回答：** 不是。它是特定采样事件下的权重，inclusive 包含子方法。若1000个CPU样本，方法600（子方法400，自身200），将自身快一倍只可能节省约100个等权CPU样本（原CPU时间的10%），不是60%。请求还有等待和并发关键路径；先看每业务CPU、trace，判断是否处在瓶颈。

- **追问：一个工作线程 wall=200ms、CPU=0.5ms，怎么判断？** 说明线程绝大多数时间未消耗 CPU，可能 sleep、park、阻塞 I/O 或资源调度；结合 thread state、wall profile、JFR monitor/park/socket 等事件或 trace 查实际等待源，而非凭差值断言网络慢。
- **再问：JFR monitor 事件没出现能排除锁吗？** 不能。该事件可能未开启、等待低于阈值、记录窗口不匹配或实际等待的是其他同步器。先核对事件、配置和线程上下文。
- **再问：为什么不一直采集所有事件？** 采样和事件记录存在开销，栈和记录文件占用资源，超细过滤阈值会增加事件量；通过短窗口、合理配置和采集前后对照检查扰动，再决定长期连续记录哪些事件。

### 7.4 SQL 执行计划为什么和索引设计有关，EXPLAIN ANALYZE 只看计划吗？

**回答：** 给定订单表的条件 customer_id=42、status='PAID'、按 id 降序取 5 条，没有匹配索引可能沿 rowid 倒序检查大量不符数据；复合索引可以先定位等值范围再按所需顺序读少量条目，但还需回表取不在索引中的 amount。EXPLAIN 给估计，ANALYZE 执行并返回实际统计，更新 SQL 会真正执行，不能当只读命令使用。

- **追问：计划估计 1 行、实际 rows=100 loops=20，怎么看？** 通常实际每次循环100行，共约2000行，相对于每次预估1行严重低估；可能使 Nested Loop 等计划成本被低估，需检查数据与统计信息。loops 要和节点位置一起读，时间和子节点可能包含，不应机械相加。
- **再问：索引让读快就是好设计？** 索引维护会增加写入、存储和缓存竞争；固定80/20混合负载再检查读写 p99、数据库资源和结果正确性。对使用少、频繁更新的列，额外索引可能得不偿失。

### 7.5 系统能否承受失去一台实例？如何给出定量答案？

**回答：** 若总负载1500/s，三台每台500/s，一台离线后每台750/s（50%增长）。如果单台安全容量是600/s，总计仅1200/s，故障期间持续缺口300/s；10s 理想积压3000，或超过队列容量后拒绝/过期。至少4台才使剩下3台的应用计算容量足够（每台500/s），仍需分别证明共享依赖和恢复速度、负载均衡、业务副作用与正确性。Failover 的 HTTP 成功率不足以验证是否写重复和数据是否正确。

- **追问：负载恢复500/s之后队列是否立即没有？** 不是。若仍有3000积压、可用能力1200/s、到达500/s，理论净排空700/s，需要约4.29s，还需考虑取消与超时以及在途任务。
- **再问：扩容为什么不能保证瞬时抗突刺？** 从触发、创建容器、启动、预热到 Ready 有时间差；在此之前容量缺口会积累，队列和拒绝决定响应预算，必须用突刺阶段测量实际接流量时刻。

## 八、扫雷自测（答案与推理）

| 自测题 | 答案与推理 |
|---|---|
| A 有99次10ms和1次1000ms，B有97次10ms和3次340ms，均值相同，可以判定同样快吗？ | 不能。均值19.9ms，但 nearest-rank p99 分别10与340ms，B违反300ms目标，A仍有1次极端慢请求；需同时看错误、分布和统计边界。 |
| 两实例p99是10ms与1000ms，按请求量加权即可获得总体p99？ | 不能。1000条10ms和20条1000ms合并后第1010条是1000ms，非加权29.41ms；必须合并原始样本或兼容直方图。 |
| 合并直方图 le=0.3 的计数985、总1000、le=1.0 时1000，是否满足99%在0.3s内？ | 不满足，精确比例98.5%；p99落在(0.3,1.0]，线性估计约0.533s，而非确定真实值。 |
| 500/s、平均业务占连接40ms，建20连接一定够？ | Little定律仅给平均20个占用，接近饱和时波动会形成等待；还需验证 DB 处理能力、连接峰值、尾延迟与队列。 |
| 2vCPU、每操作4ms CPU、池20个、连接持有80ms，理论谁先成为瓶颈？ | CPU约500/s，连接约250/s，后者先饱和；400/s无拒绝时净积压150/s。池增大不自动增加 DB 容量。 |
| 6000计划、300没开始，其余都低于300ms，是否通过？ | 不通过目标负载。300没有延迟样本，不能从分位里推断它们成功；报告 dropped 和计划差额，定位生成器或 SUT。 |
| CPU profile 不出现 socket read 热点，是不是网络正常？ | 不一定。CPU采样主要见计算，阻塞等待常不占CPU。用 wall、SocketRead/trace、网络与连接指标交叉查证。 |
| 第四小时 heap 峰值上涨，但回收后 live set 仍是400MiB，能证明泄漏？ | 不能。分配速率和 GC 触发时机可提高峰值；持续保留及引用链才是证据，RSS另含 native 内存，需检查相同阶段。 |
| 两个异步 span 各50、120ms，同在30ms起始；把短 span 降到10ms，入口一定快40ms？ | 不。两个都需完成，后续从150ms开始，关键路径仍120ms的任务。若两任务存在资源竞争，仍要实验确认。 |
| 20% 串行耗时快10倍，整体快10倍吗？ | 100ms 原耗时，80ms不变+2ms=82ms，约1.22倍；即使局部耗时归零最大1.25倍，实际排队变化需另验证。 |
| EXPLAIN ANALYZE UPDATE 是纯计划分析？ | 否，真的执行 UPDATE、会持锁消耗资源，可能修改数据和发生副作用；用隔离实验资源，不能随意在生产运行。 |
| 第二轮测试快很多，能立即归为代码优化？ | 不能。JIT、连接、Redis、DB/OS缓存、数据和后台负载可能改变；恢复基线、交替多次对照、看假设预测和正确性。 |
| 故障后仍返回HTTP 200，能证明成功恢复？ | 不能。检查最终持久状态、重复/遗漏、未知结果、剩余容量和恢复时间；受理响应不等于持久化成功。 |

## 九、速记、验证范围与一手资料

- 基线 = 成功契约 + 可复现环境/负载 + 业务结果与资源；业务吞吐不是 HTTP 尝试次数。
- Closed 固定用户、Open 固定计划到达，必须对账未发送/丢弃；Little 用平均量和稳定边界，排队看净积压，容量同时看尾延迟和失败。
- Load 验目标；Stress 找边界；Spike 算缺口；Soak 看长期存活/资源；Failover 算剩余容量与实际恢复。
- CPU 样本看计算，wall 看经过时间与等待，alloc 看分配，GC 看活动和停顿，heap dump 看保留，trace 看关键路径，SQL plan 看数据访问。没有单一工具能直接证明因果。
- 从假设推导指标变化，只改一项，复跑并对账；Amdahl 限制局部收益，业务混合宏观测试决定是否可发布。

**本章实际验证与未覆盖的边界：**

- Python 3.12.16 确定性模拟：核对分位数、跨实例分位反例、服务器暂停时开放/闭环的数组与 p99、CPU/故障容量算术。属于计算验证，不是网络负载测试。
- OpenJDK 21.0.13.1（本地 JVM）：第4.2节程序通过，输出 busy/sleep wall 与 CPU 的不同、BLOCKED 状态和 JavaMonitorEnter 事件。该 API 面向平台线程；JDK 21 的 ThreadMXBean 不支持虚拟线程监控，不能把此结果直接扩展到虚拟线程。单次实验数值不是基准性能。
- SQLite 3.55.0（本地内存库）：第5.2节前后索引访问路径改变而结果相同；没有据此声称 PostgreSQL 性能提升。
- 未安装或运行 k6、jcmd/jfr CLI、async-profiler、JMH、PostgreSQL；其命令/代码是按相应一手资料解释的操作示例，未实际连接订单服务、未执行整站压测/故障注入/heap dump/GC 日志采集，不宣称任何生产容量成绩。

官方资料用于核验版本语义、可选继续阅读，核心机制和推演已在正文给出：

- [JDK 21 jcmd](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)、[java 参数](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)：JFR、线程、堆、NMT 与统一日志命令。
- [JDK 21 JFR 性能诊断](https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshoot-performance-issues-using-jfr.html)、[JFR 配置](https://docs.oracle.com/en/java/javase/21/jfapi/flight-recorder-configurations.html)、[Recording](https://docs.oracle.com/en/java/javase/21/docs/api/jdk.jfr/jdk/jfr/Recording.html)、[EventSettings](https://docs.oracle.com/en/java/javase/21/docs/api/jdk.jfr/jdk/jfr/EventSettings.html)、[ThreadMXBean](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/ThreadMXBean.html)：Java 21 API 与实现诊断范围。
- [async-profiler v4.2 Profiling Modes](https://github.com/async-profiler/async-profiler/blob/v4.2/docs/ProfilingModes.md)：模式和适用条件，安装版本应核对 help；正文以该版本的模式语义为参照。
- k6 官方文档（查阅时 latest；示例以文档所示 API 为准，未锁定/运行实际 k6 二进制）：[Open vs Closed](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)、[Constant arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/)、[Dropped iterations](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/dropped-iterations/)、[Metrics reference](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/)、[Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)、[check](https://grafana.com/docs/k6/latest/javascript-api/k6/check/)。
- Prometheus classic histogram：[Histograms and summaries](https://prometheus.io/docs/practices/histograms/)、[PromQL functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)（注意与 native histogram 区别）。
- [Linux cgroup v2](https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html)：cpu.max、cpu.stat 和资源控制。
- [PostgreSQL 17 Using EXPLAIN](https://www.postgresql.org/docs/17/using-explain.html)、[SQLite EXPLAIN QUERY PLAN](https://sqlite.org/eqp.html)：不同数据库的计划与执行边界。
- [OpenJDK JMH 1.37 死代码消除样例](https://github.com/openjdk/jmh/blob/1.37/jmh-samples/src/main/java/org/openjdk/jmh/samples/JMHSample_08_DeadCode.java)、[JMH 官方仓库](https://github.com/openjdk/jmh)：框架和局部 benchmark 的陷阱。
