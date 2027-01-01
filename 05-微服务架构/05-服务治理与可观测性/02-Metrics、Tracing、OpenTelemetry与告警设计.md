# 02. Metrics、Tracing、OpenTelemetry 与告警设计

本章沿着“用户动作 → 度量事件 → 聚合/查询 → Trace → 遥测传输 → 告警 → 排障”的知识链学习。在本章结束时，能够计算聚合后的 SLI 与分位数、解释一条 Trace 为什么断裂、根据流量和窗口推导尾采样容量及告警时序，知道何时不能从观测数据推断业务事实。所有订单、负载、容量、时间和配置均为虚构教学数据，不是生产基准。Prometheus 示例以 3.x 的经典 float Counter 与 classic Histogram API 为主，OpenTelemetry（OTel）规范、SDK、Agent 和 Collector 的版本分别管理，末尾给一手资料。日志格式、细粒度日志投递另见同目录前章。

## 1. 从用户操作定义观测契约：SLI、RED、USE

### 1.1 为什么 HTTP 200、没有 ERROR、CPU 低都不能说明系统正常

Observability（可观测性）利用系统输出推断无法直接看到的内部状态。Metrics 是带时间及有限维度的聚合；Trace 是一次分布式执行的结构化操作记录；Logs 是离散事件（错误、状态变化）。SLA 是对外合同及责任，SLO 是对服务水平设定的目标，SLI 是实际测出来的比例或量。比如同步接口 SLO 为滚动30天内至少99.9%的合格请求成功且300ms内完成；不能仅把机器 uptime 当作这个 SLI。

订单入口返回202意味着受理，而不是最终履约成功。先定义边界和事件：

- 从可信入口观测“合格请求”，包含容量不足的503、系统限流429和服务超时；依据已登记的契约排除明显不合法输入/攻击等。正常库存不足是业务拒绝，可视合同定义为正确服务响应，不是系统故障；业务结果另做指标。如果契约把有效库存不足定义为不合格，就必须在统计中一致执行。用户主动取消、客户端超时要区分：例如入口检测超时归 bad，确证用户主动取消另列 excluded，不明取消不得自动排除。
- 对每个合格完成入口事件恰好加一次 total（下文 good/bad 标签互斥穷尽），同一事件成功且耗时≤0.3s 为 good，否则 bad。重试发生在服务内部不增加入口事件分母；客户重新发起新请求可形成另一次入口事件，而支付业务操作 P7 不一定是新操作。
- 用单调时钟测服务入口的耗时、用带时区的墙时钟记录时间。入口看不到 SDK 到网关之前的网络；若 SLO 是设备端体验，需要从真实用户端或受控合成探针另测，不能拿后端耗时偷换。

某分钟有 1,000 个合格完成请求：

| 结果 | ≤300ms | >300ms | 合计 |
|---|---:|---:|---:|
| 正确响应 | 970 | 15 | 985 |
| 系统失败（含429、超时） | 10 | 5 | 15 |
| 合计 | 980 | 20 | 1000 |

成功率=98.5%，快请求率=98%，联合 good=970/1000=97%，不是 0.985×0.98。失败往往与延迟相关；若分别承诺成功与耗时两类 SLO，分别定义预算，联合目标必须用同一事件的交集。把15个失败删出分母则快且成功970/985≈98.48%，看起来更好，但事实与契约不符。

一个请求可从入口计到完成，若入口崩溃且未记完成，Counter 会漏事件；需与接入层终态计数、in-flight、客户端探针交叉核对。计数器本身不是审计/账本。应用自定义指标契约：

| Metric（Prometheus 输出命名） | 类型、标签及记点 |
|---|---|
| slo_requests_total | Counter，service/region/instance/outcome=good或bad；每合格入口终态+1；实例启动将允许 outcome 初始化为0 |
| requests_total | Counter，service/route/region/instance/result；所有请求终态分类，区分 excluded 等 |
| request_duration_seconds | classic Histogram，同一合格入口终态记录秒值，service/route/region/instance；含失败请求，不等同联合 SLI |
| requests_in_flight | Gauge，入口开始+1、结束 finally -1（取消也要退出） |
| order_deadline_total | Counter，独立后台 SLI，按已到判定时刻的业务操作 good/bad 唯一归类，不用消费尝试计数 |

指标全部由契约定义，后文 PromQL 针对这些确切导出名，而非假定 Spring/OTel 自动输出同名。资源标签来自认证的工作负载，不从用户 header 任意产生。生产要固定 region/service 语义及目标表；不同 SLO 类型不混用。

### 1.2 异步任务：截止时间 cohort 与积压年龄

假设订单 O1、O2、O3 在 10:00:00 受理，SLO 为120秒内持久完成。O1 在10:01完成；O2 10:01重试三次，10:02:30完成；O3 到10:03仍 pending。定义某队列“已到截止时间 cohort”：每个唯一 operationId 在截止时刻或之后第一次由可恢复评估器依权威状态的完成时间相对 deadline 判定。10:01:30 时三者未到判定时刻，不能说 2/3 失败；10:02 后 O1 good、O2/O3 bad，完成时效 SLI=1/3。O2 之后完成不会追改过去的超时判定，但业务仍可恢复。及时完成可先记录在权威状态，在 cohort 成熟才计入同一统计窗；否则早完成的 good 和到期的 bad 不在同一时间口径。

真实工程可在持久业务库中记录 accepted_at、finished_at、deadline；以唯一操作ID的判定表防止重跑重复判定，并产生可重放的聚合增量或重算窗口。计数器的内存+1 与事务不是原子联合，崩溃会漏/重，审计型 SLI 要用持久判定/聚合、核对重复传输和评估器延迟，不能宣称 Counter exactly-once。若评估器自身停机，检测 last_successful_evaluation 与未判定过期操作数；不能把无数据当100%。

| 10:03 场景 | 积压量 / 最老年龄 | 结论 |
|---|---|---|
| 100条新单均刚入队 | 100 / 2s | 暂不超截止，检查输入/出队速率 |
| 仅 O3 超时未完成 | 1 / 180s | 即使总积压下降仍有实际影响 |
| consumer 每秒重试100次、成功0 | 大或小 / 增长 | 重试速率不是业务完成速率 |

### 1.3 RED 与 USE 是不同观察面

RED（Rate、Errors、Duration）针对请求，USE（Utilization、Saturation、Errors）针对资源。每个字段能回答一个可验证问题：

| 对象（初态→变化） | 度量 | 可推导及不能推导 |
|---|---|---|
| 请求 100/s→200/s，错误 1/s→2/s | rate、bad ratio、duration histogram、in-flight | 错误绝对数翻倍但比例仍1%；需看实际用户目标，不能仅按错误数比较 |
| 连接池 max=20，active=20，waiting=15，acquire P95=200ms | utilization=100%、等待、获取耗时、超时、DB耗时 | 即使 CPU 30%，连接已成为候选瓶颈；提高 pool 到40 若 DB 已达20并发安全容量，会把等待转移并恶化 |
| consumer input 80/s，完成60/s | backlog 每秒净增20、最老待处理年龄、重试、DLQ | 5min 净增6000；队列下降也要确认成功而非丢弃 |
| 磁盘剩余10GB，净写100MB/min | 可用空间、增长速率、写失败、IO等待 | 无回收时约100min耗尽，可按响应时间提前 Page；突增速率会改变预测 |

指标告警先确定用户影响、资源指标用于定位与提前应对有明确后果的耗尽。合成探针与入口计数独立于业务进程采集；当流量骤降、所有指标同时消失，先判断真实无流量还是采集失明。

## 2. Metrics：从进程内仪器到时间序列与 PromQL

### 2.1 采集与存储对象：标签集合才是身份

Prometheus pull 模型：目标进程将聚合值暴露在 HTTP /metrics；Prometheus 按 scrape_interval 拉取，为返回每个样本赋时间（显式合法时间戳另论），按 metric name+完整 labels（抓取加入 job/instance 等）形成独立 series。在 TSDB 中，某序列是一组 (timestamp,value) 样本；instant vector 是某时刻每个匹配序列的一个值，range vector 是窗口内每条序列多个原始样本，PromQL 的 rate/聚合操作输入类型不同。下面是合成抓取格式（不是原始请求流）：

~~~text
# TYPE slo_requests_total counter
slo_requests_total{service="order",region="eu",outcome="good"} 985
slo_requests_total{service="order",region="eu",outcome="bad"} 15
# TYPE requests_in_flight gauge
requests_in_flight{service="order",region="eu"} 7
~~~

抓取 config 示例，若本地有相应 exporter 可运行（此处未启动服务）：

~~~yaml
global:
  scrape_interval: 15s
  evaluation_interval: 1m
scrape_configs:
  - job_name: order
    metrics_path: /metrics
    scrape_timeout: 5s
    static_configs:
      - targets: ["127.0.0.1:8080"]
~~~

Prometheus 自动生成 up{job,instance}=1/0 反映抓取是否成功；up=1 只证明该端点可抓取，不证明业务正确，不保证指定业务 metric 存在。目标从服务发现消失可能连 up 都没有；配合预期目标清单、absent 与独立探针。抓取值在 15s 间隔之间的所有中间变化不一定可见。Pull 与 OTLP push 的差异是传输/聚合时机而不是谁更“可靠”，见第4节。

### 2.2 Counter reset、Gauge 与正确聚合顺序

Counter 非负单调不减（重启/重置除外），Gauge 可增加/减少（连接数、队列长度）。Histogram 使用分布，而不是把平均值当最大值。Summary 可输出客户端计算的分位数及 count/sum；它们的分位数不是可相加对象。

两个实例，每分钟抓取一个 samples，单位为次，t=0→1→2→3min：

| t | A requests_total | B requests_total | A+B |
|---|---:|---:|---:|
| 0 | 100 | 1000 | 1100 |
| 1 | 160 | 1200 | 1360 |
| 2 | 10（A重启） | 1400 | 1410 |
| 3 | 70 | 1600 | 1670 |

在教学模型（抓取边界恰当，不考虑边界外推）中 A 增量 60+10+60=130，B 增量600，共730。A 重启前最后抓取之后可能还有未观察请求，无法推断；用 reset 后首值10作为从0起的近似。若先 sum 得一条单调序列，差值570，A的 reset 被B增长隐藏，少算160（reset 前样本）。这就是为什么 **先对每条原始序列执行 rate，再 sum**。实际 PromQL 的 rate 对范围内 Counter 下降作重置修正、按首末样本间距与范围边界外推，返回每秒平均速率；increase 是相同机制按窗口秒数换算，可能非整数。范围选择需有足够样本，Prometheus 的 range 选择左开右闭；本表不是声称执行 rate[3m] 会恰好返回730/180（t=0若恰在左边界会被排除）。若标签变动、实例换名，则是新 series，不是同 series reset；极短生命周期连两个样本都没抓到，无从计算。

~~~promql
# 入口流量与坏率，按 service/region 聚合，保留定位维度
sum by (service, region) (rate(slo_requests_total[5m]))
sum by (service, region) (rate(slo_requests_total{outcome="bad"}[5m]))
/
sum by (service, region) (rate(slo_requests_total[5m]))

# 重置诊断
resets(slo_requests_total[30m])
# Gauge 按当前值与历史比较，不对其用 Counter rate
sum by (service, region) (requests_in_flight)
max_over_time(requests_in_flight[5m])
~~~

上述为独立查询，非单条拼接表达式。5min 窗口、15s 抓取理论上约20个点，漏抓也可能少；窗口太短噪声大/两个点不足，太长检测迟缓。irate 只用最后两个样本，适合快速可视化而非平稳告警。Gauge 从7变0 是完成不是 reset；若想算队列变化趋势可用 delta/deriv（需理解 Gauge 采样与时间近似），不能解释为请求吞吐。对 Gauge 的采集回调不得查询昂贵 DB 或加会阻塞业务的锁。

### 2.3 Histogram：桶是分布，不是多份独立总量

经典 Prometheus Histogram 的 le 是 inclusive upper bound（含上界）累计**观察计数**。在同一实例 fresh histogram 观测 0.08、0.25、0.8 秒，边界 0.1、0.3、1、+Inf：

| le | 0.1 | 0.3 | 1 | +Inf |
|---|---:|---:|---:|---:|
| 累计 count | 1 | 2 | 3 | 3 |
| 各互斥区间 count | 1 | 1 | 1 | 0 |

_count=3，_sum=1.13s；0.1～0.3 桶真实区间为 (0.1,0.3]，数量2−1=1。不能把1+2+3+3=9当9次请求；累计还跨时间单调变化，需要 rate 后合并。正耗时时 sum 是单调累计。对可能为负的观测，_sum 不保证适合 Counter rate，需另设计。

全局 P95/99 必须合并兼容分布。A有10个请求均100ms，B有990个请求均1s。A P99=100ms，B P99=1s，全局 P99=1s（排序第990/1000），算术平均550ms、按请求量加权平均991ms 都不是全局 P99。Summary 的 count/sum 可合并算均值，但 quantile 值不能。经典桶应在所有实例统一边界；桶不兼容时某个 le 聚合缺少部分实例，分布不可直接合并，应迁移双写或重建兼容指标。

另一个合成窗口有1000次（以窗口增量给出）：

| le(s) | 0.1 | 0.3 | 0.5 | 1 | +Inf |
|---|---:|---:|---:|---:|---:|
| A | 300 | 380 | 395 | 400 | 400 |
| B | 450 | 550 | 580 | 595 | 600 |
| 合计 | 750 | 930 | 975 | 995 | 1000 |

快比例≤0.3s =930/1000=93%。P95 目标排名950，落在(0.3,0.5]，线性插值 0.3+(950−930)/(975−930)×0.2≈0.389s；P99 落在(0.5,1]，0.5+(990−975)/(995−975)×0.5=0.875s。真实观察值可能集中于桶的某端，因此估计不是精确实际值。若 P99 落在 +Inf 桶，classic histogram_quantile 输出最大有限桶边界（不是证明所有值不超过它），说明超高延迟区需增桶或关注超时。P95 是样本分布位置，不是95%用户一定满意。无观测或无合法 bucket 时结果可能 NaN。

~~~promql
# P99；先 rate，聚合保留 le，按区域/路由定位
histogram_quantile(0.99,
  sum by (service, region, route, le) (
    rate(request_duration_seconds_bucket[5m])
  )
)

# 300ms 内比例（快但可能失败）
sum by (service, region) (rate(request_duration_seconds_bucket{le="0.3"}[5m]))
/
sum by (service, region) (rate(request_duration_seconds_count[5m]))

# 平均耗时（秒），不是按实例简单平均
sum by (service, region) (rate(request_duration_seconds_sum[5m]))
/
sum by (service, region) (rate(request_duration_seconds_count[5m]))
~~~

300ms 作为 SLO 阈值时应明确设置 le=0.3，直接计算合格比例比通过 P99 估算更可解释；缺0.3可估 quantile，但不能精确计算恰好≤300ms的比例。Prometheus 原生直方图（Native Histogram，Prometheus 3.8 进入稳定支持；具体摄取、远写、客户端仍需核验）在一个 histogram sample 内包含桶/计数/和，查询不再保留 le，例如 histogram_quantile(0.99, sum by (service,region)(rate(request_duration_seconds[5m])))；标准 exponential bucket 插值不同，不可借用本表线性算法。本文其余查询采用 classic 表示；OTel Histogram 转换详见第4节。

本地 Python 模型验证 reset 算术、互斥区间、线性插值与联合 SLI（不模拟 PromQL 外推）：

~~~python
def delta(xs):
    return sum(b-a if b>=a else b for a,b in zip(xs,xs[1:]))
a,b=[100,160,10,70],[1000,1200,1400,1600]
assert delta(a)==130 and delta(b)==600
assert delta([x+y for x,y in zip(a,b)])==570
bounds=[.1,.3,.5,1.]
counts=[750,930,975,995]
def q(phi):
    rank=phi*1000
    prev_c,prev_b=0,0.
    for hi,c in zip(bounds,counts):
        if c>=rank:
            return prev_b+(rank-prev_c)/(c-prev_c)*(hi-prev_b)
        prev_c,prev_b=c,hi
    return bounds[-1]  # highest (+Inf) bucket rule
assert abs(q(.95)-.388888888888889)<1e-12
assert abs(q(.99)-.875)<1e-12
assert q(.999)==1.
assert counts[1]/1000==.93
assert [x-y for x,y in zip([1,2,3,3],[0,1,2,3])]==[1,1,1,0]
assert 970/1000 != (985/1000)*(980/1000)
print("reset-aware delta=730, sum-first=570, P95/P99, SLI: PASS")
~~~

### 2.4 基数（Cardinality）为何首先影响应用与后端

假设 20条 route（使用模板 /orders/{id} 而不是原始URL）、5类 result、3 region、10 instance 标签组合都出现：20×5×3×10=3000组（独立于本章无 result 的合格延迟示例）。如果每组有10个有限桶，11个累计 bucket（包括 +Inf）、_count、_sum，共13条序列，39,000条潜在序列。15s 抓取，每条 5760 samples/day，约2.2464亿样本/日，不含其他指标、可选 _created、压缩、索引、HA 副本及历史 churn。不能将理论数量直接当 storage bytes。加入100万 orderId 将使组数随业务ID出现而暴涨，SDK 在内存维护属性/聚合状态、collector 传输与 TSDB 索引和查询均受影响；Hash 不降低取值数且不意味着匿名。

做法：稳定路由和结果枚举，不将 traceId/userId/orderId 当常规指标标签；对未知 route 用固定 "unknown" 而非原始 URL；长尾租户专项6类档位或独立限额统计，个体查有权限的日志/Trace/Exemplar。部署滚动改变实例ID必然造成一段 churn，评估 active series 与总 series/天；指标 exporter 配置 cardinality limit 是防护，不可依赖其准确保持所有属性（溢出处理因实现/视图而异）。Metric 改名、ms→s 或标签语义变更需新契约并行导出，用同样事件比对历史查询，再切换规则和仪表板，不能把值100ms直接当100s。

## 3. Tracing：对象关系、上下文与采样

### 3.1 从 Span 的 state 到真实关键路径

一个 Span 代表一个操作，有 name、kind（SERVER/CLIENT、PRODUCER/CONSUMER、INTERNAL）、start/end timestamp、Status（UNSET/ERROR/OK）、Attributes（键值）、Events（带时间的离散点）、Links（SpanContext 引用）。SpanContext 包含 trace ID（16字节）、span ID（8字节）、flags、tracestate，以及 remote 属性；它不同于包含所有操作数据的 Span 对象。Trace 是共享 trace ID 的多个 spans 及父子关系，一个 span 至多一个直接 parent，Link 可有多个，跨 trace 关联，不强迫多来源消息变成树。典型 SDK 在 startSpan 时取父上下文、生成身份、决定采样；结束 end 后 SpanProcessor 得到可导出的数据；未结束的操作在进程强杀时可能始终不存在于后端。Status=UNSET 通常不等于失败；HTTP 语义约定区分 client/server 错误分类，不能直接把 HTTP code 与 Span Status/业务 SLI 画等号。记录异常 Event 并不自动设置 ERROR；根据操作最终失败语义设置状态，只记录安全字段，SDK 的 recordException 可能采集异常消息和堆栈，先核验脱敏。

订单请求总耗时450ms，假设同一单调时间轴上的真实业务依赖如下：

~~~text
SERVER  0------------------------------------------------450
PRE     0--50
            +--stock 50--250--+
            +--price 50--170--+--join(250)--DB(250,400)--response(400,450)
~~~

精确区间：prework[0,50]；stock[50,250]；price[50,170]；DB[250,400] 依赖两个结果；response[400,450]。最长依赖路径=50+max(200,120)+150+50=450。如果价格从120优化为40，仍450；库存从200改到90，使并行阶段由200降到120，总耗时370；若两调用改串行，总耗时570。父 span 时长已包含子调用，不能再加父450和子320等得总耗时。Trace 树记录包含关系，不自动提供每条逻辑依赖边；这里明确业务 join 才可计算关键路径。跨节点时钟偏差50ms可使子节点看似提前开始，不能盲目将时间条全序理解为因果；单进程测 duration 用 monotonic 差值，跨服务用因果与同步时钟证据。

若 DB span 仅50ms，而端到端 1s，可能是获取连接的等待未计入 DB query span、线程池排队、重试/backoff、网络、序列化或缺失 span。加上 pool.acquire [250,900] 与 query[900,950] 才能解释缺口；不是见到 SQL 就宣称 SQL 慢。Trace 是样本而非总体。

### 3.2 W3C Context、线程与异步消息的实际传播

W3C Trace Context Level1 (2021) 的 v00 traceparent 示例：

~~~text
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
|  | trace-id(32 hex)              | parent-id(16)   | flags
~~~

小写 hex；v00 格式固定，traceId/parentId 全零无效，版本 ff 无效，其他未来版本按规范兼容解析，不用 v00 的字符串长度规则假定所有版本。flags 低位 sampled=1 只是传播的采样建议/结果，不是授权或对落盘完整性的担保；tracestate 是受限的厂商传播状态，Baggage 是独立传播机制（有独立限额、信任边界，不能放 Token/密码/个人信息）。

A 的 CLIENT span C1 注入 traceparent，B 提取 remote context，建立 SERVER span S2（同 trace、新 span ID、parent=C1），B 调 C 再建立 CLIENT C3（parent=S2），注入 C3 而不是原样转发 C1。缺/非法头启动新根，第三方不可信入口可按本地策略重新建根/有限关联；不能因客户伪造 sampled=1 就承诺全采样。认证身份另外校验。

Java OTel 1.x API 示意（需要项目依赖、已初始化的 SDK 或 Agent，以及适配实际 HTTP carrier 的 getter/setter，未编译）。关键是 OpenTelemetry 实例由运行环境配置，避免 SDK 未注册时 no-op，也不要与 Agent 双建同一 HTTP span。为一个尚未覆盖的入口手工插桩的片段：

~~~java
// incoming/outgoing 是 Map<String,String> 的教学 carrier；HTTP 框架适配 header
TextMapGetter<Map<String,String>> getter = new TextMapGetter<>() {
    public Iterable<String> keys(Map<String,String> c) { return c.keySet(); }
    public String get(Map<String,String> c, String key) {
        return c == null ? null : c.get(key);
    }
};
TextMapSetter<Map<String,String>> setter = (c,k,v) -> c.put(k,v);
TextMapPropagator propagator =
    W3CTraceContextPropagator.getInstance();
Context upstream = propagator.extract(Context.root(), incoming, getter);
Span server = tracer.spanBuilder("POST /orders")
    .setSpanKind(SpanKind.SERVER).setParent(upstream).startSpan();
try (Scope s = server.makeCurrent()) {
    Span client = tracer.spanBuilder("inventory.reserve")
        .setSpanKind(SpanKind.CLIENT).startSpan();
    try (Scope c = client.makeCurrent()) {
        propagator.inject(Context.current(), outgoing, setter);
        callInventory(outgoing); // 示例假设同步调用，失败抛 RuntimeException
    } catch (RuntimeException e) {
        client.setStatus(StatusCode.ERROR);
        // 不记录未经审查的原始异常消息、请求体或凭据
        throw e;
    } finally { client.end(); }
} catch (RuntimeException e) {
    server.setStatus(StatusCode.ERROR);
    throw e;
} finally { server.end(); }
~~~

Map 中 key 已归一化（HTTP header 大小写不敏感）；真实实现使用框架适配器及注册的 propagators，按规则处理 tracestate/Baggage；示例不注入 baggage。Scope.close 恢复此前 Context，不会自动结束 Span；end 不会自动从线程移除 active context。嵌套顺序必须先关闭子 scope 再父 scope；不同线程不能任意关闭另一个线程的 scope。

如果 A 线程提交任务到已存在线程池，worker 当前 Context 是 W（甚至空），不捕获上下文就会以 W 建 span。提交时 capture、执行时 makeCurrent、finally close/end；任务还没开始不应提前 end。以下是只度量实际 worker 执行的片段，排队等待需要记录 submit timestamp / 单独阶段；若任务被拒绝则没有 worker span，要在 submit 边界记录拒绝。对取消/超时，确保完成边界和异常路径不泄漏 scope。响应式框架需其逻辑 Context 的桥接而非线程继承。

~~~java
Context captured = Context.current();
long submitted = System.nanoTime();
executor.execute(() -> {
    try (Scope parent = captured.makeCurrent()) {
        Span work = tracer.spanBuilder("order.validate").startSpan();
        try (Scope active = work.makeCurrent()) {
            double queueSeconds = (System.nanoTime()-submitted)/1_000_000_000.0;
            work.setAttribute("app.queue_wait_s", queueSeconds);
            validateOrder();
        } catch (RuntimeException e) {
            work.setStatus(StatusCode.ERROR);
            throw e;
        } finally { work.end(); }
    }
});
~~~

消息异步传播与业务身份不同：producer 写受控 trace headers（Kafka Headers 支持 byte[]，适配注入/提取，重复 header 需定义处理），consumer 按消息上下文建立处理 span；明确所用 messaging 语义约定对 create/send/process/receive 的 parent/link 选择。举例 batch 消费 E1(T1/S1)、E2(T2/S2)，批处理 span B 建立本地父或根，addLink(S1)、addLink(S2)，而非伪造两个 parent：

~~~java
// s1, s2 为从两个消息提取的有效 SpanContext
Span batch = tracer.spanBuilder("orders.process-batch")
    .setSpanKind(SpanKind.CONSUMER).setNoParent()
    .addLink(s1).addLink(s2).startSpan();
try (Scope sc = batch.makeCurrent()) {
    processBatch();
} catch (RuntimeException e) {
    batch.setStatus(StatusCode.ERROR);
    throw e;
} finally { batch.end(); }
~~~

若 E1 处理失败重新投递，同 eventId/business operationId 保持、新 attempt/span；不要复用已经结束的 span 或创建一个两天不结束的 span。长周期回调用新 trace + 业务 ID + causationId 关联，追踪不保证 Link 在后端自动遍历，也不保证业务执行去重。日志详细身份/线程 MDC 机制见[前章](./01-集中日志、结构化日志与关联ID.md)。业务幂等需持久条件写入，独立于 Trace。

### 3.3 Head / Tail Sampling：概率、路由、状态与不可恢复损失

Trace SDK 在 span start 时决定 DROP（不记录）、RECORD_ONLY（记录但 sampled=false）或 RECORD_AND_SAMPLE（记录并标记 sampled），真正导出还受 SpanProcessor、exporter 与故障影响。默认 SDK sampler 规范常为 ParentBased(root=AlwaysOn)，Agent/配置可覆盖；ParentBased 依据 parent 是否存在/本地远端/是否 sampled 委托对应策略，根可使用概率采样（例如 Java 1.x 常用 Sampler.parentBased(Sampler.traceIdRatioBased(0.1))；TraceIdRatioBased 在新规范里已被 ProbabilitySampler 方向替代，迁移看实际 SDK 能力，不假定已替换）。Head decision 只看到操作开始时已有属性，无法预知结束时错误。

假设10000条 Trace，每条4 spans，100条错误，剩余正常。10%随机且独立于错误的根采样期望保留1000 traces/4000 spans，其中10条错误，实际有统计波动。若四跳独立地各10%随机采样，某条全部四段保留概率0.1^4=0.01%，期望只有1条完整链；共享根决策则期望1000条完整（先假设通路无损）。把 1% 头采样后的数据交 tail sampler，原100条错误期望仅1条可到达，不可能恢复前端已 DROP 的99%。要保留错误+慢链，应允许候选数据到达决策点，独立聚合 SLI 不依赖采样。

Tail sampling 流程：以 traceId 为键累积各个 span，在首个到达后等待决策窗口（具体实现支持其他策略），匹配 error status、duration、业务类型、随机 baseline 等；keep 后把缓存 spans 下发，drop 则释放。它不是等“所有 span 已知必然结束”，没有完备的全局结束通知。例 T1：S1 t=0 到决策器，S2 t=2，S3 error t=12；decision_wait=10s，t=10 只看到正常 S1/S2，若它不命中其他保留规则则 drop；t=12 的晚到 error 无法恢复前两段，在已保留决策或 decision cache 中按原决策处理；若决策已被淘汰可能当新 trace 重新决策，因版本/缓存策略而异。若 wait=15s 且未驱逐可看到错误，但内存增长。

Contrib Collector 当前 tail_sampling 示例（仅 processor 配置片段，必须在 traces pipeline 启用；完整 pipeline 示例见第4节。未部署，实际组件版本必须锁定）：

~~~yaml
processors:
  tail_sampling:
    decision_wait: 15s
    num_traces: 15000
    expected_new_traces_per_sec: 500
    decision_cache:
      sampled_cache_size: 20000
      non_sampled_cache_size: 20000
    policies:
      - name: errors
        type: status_code
        status_code: {status_codes: [ERROR]}
      - name: slow
        type: latency
        latency: {threshold_ms: 500}
      - name: baseline
        type: probabilistic
        probabilistic: {sampling_percentage: 5}
~~~

上述使用正常 positive match 策略的“任一命中则保留”意图；复杂 drop/composite/反向策略有其决策优先级，勿简单套 OR。latency 策略按收到的 trace span 时间范围评估，缺失/偏时会影响。expected_new_traces_per_sec 是容量分配提示，不是限流；num_traces 是缓存 trace 数上限，不是 bytes；cache 保存有限 ID 决策而非永久历史。即使说“所有错误优先”，洪峰会打满下游预算，因此生产还需按输入限额、服务优先级、采样策略和丢弃独立指标设计，不作绝对保证。

容量：每秒500条新 traces、每条平均4 spans、编码后1KB/span，15s 等待内候选约7500条/30,000 spans/30MB有效负载（不含对象、分组、决策缓存、处理开销及 in-flight）。如果到1500/s，等待期22,500条超过 num_traces=15,000；理想缓存年龄仅约10s，尚未决策就可能驱逐；仅增 wait 会加重，需增加实际可用容量或按 traceId 分片、限制到达。2个决策副本若均匀则各750/s，但随机负载均衡会拆散同一 trace：S1→A、S2→B、S3(error)→A，A保留部分，B可能drop。使用前置 Collector load-balancing exporter 依据 traceID（一手当前 type 名 load_balancing，旧 loadbalancing 是兼容别名，按发行版选择）及一致的后端集合分配；滚动扩缩容/哈希环变化使进行中 trace 重映射，需滚动排空、考虑等待窗口与丢失预算/监控；两个决策进程没有天然共享状态。源端缓冲和出口队列也是损失边界。

采样偏差：1000成功、100失败，假设成功恰保留10%、错误全保留，则样本失败率100/(100+100)=50%，真实100/1100≈9.09%。可知且独立的固定概率时可作逆概率估计，但实际尾策略、丢弃和 Trace 数≠入口事件数；不把采样后 spanmetrics 当成精确 SLI，即便尾前生成也会受头采样、未结束、重试及采集丢失影响。

本地模型验证关键路径、缓存估计与样本偏差（不是 SDK/Collector 性能测试）：

~~~python
def critical(stock,price,parallel=True):
    return 50+(max(stock,price) if parallel else stock+price)+150+50
assert critical(200,120)==450
assert critical(200,40)==450 and critical(90,120)==370
assert critical(200,120,False)==570
assert 500*15==7500 and 1500*15>15000
assert 15000/1500==10
assert 100/(100+100)==.5
assert abs(100/1100-.09090909090909091)<1e-12
assert abs(10000*.1**4-1)<1e-9
# 首次到达后做一次决策时，改变窗口能否看见 error
spans=[(0,"ok"),(2,"ok"),(12,"error")]
keep=lambda wait: any(result=="error" for t,result in spans if t<=wait)
assert not keep(10) and keep(15)
print("critical path, sampling probability, wait and capacity: PASS")
~~~

## 4. OpenTelemetry：从 SDK 的仪器与聚合到传输和存储

### 4.1 API、SDK、Resource、Instrumentation Scope 和 MetricReader

OTel API 是应用与插桩库的稳定编程接口；SDK 实现 Provider、采样、聚合、处理与 export，将测量转数据。API 可在未注册 SDK 时成为 no-op；不是只加依赖就已采集。Java Agent 可通过字节码插桩已有 HTTP/DB/消息框架，自动产生基础 spans/metrics；手工 API 用于明确业务语义（例如 SLI/履约完成），不重复实现自动 span/HTTP 计数。Agent、SDK、Exporter 与语义约定均锁定版本，升级时对同一请求核对 span tree、metric label/unit 与最终查询。

在项目的初始化阶段，用已配置 OpenTelemetry 实例建立 Meter（一种 Instrumentation Scope 标识，如 com.example.order.metrics 及库版本）和 Tracer。Resource 表示被观测服务实体，常见 service.name=order、service.version=v2、service.instance.id=pod-1、deployment.environment.name=staging（按所选 Semantic Conventions 核对），不要把业务每次操作 ID 放进 Resource。属性（Attributes）附着于单个 span 或 metric point 的维度；作用域不是服务归属或租户认证。Instrument 是记录测量的 API，SDK View 选择 stream 名称、属性白名单、聚合类型/桶及 cardinality 限制；MetricReader 控制收集时机，Exporter 发送聚合值。回调 observable Gauge 在 collection 时执行并读状态，不能用回调改业务数据。

以下 Java 1.x API 片段展示 instrument 生命周期及记点（未编译；Context 默认为当前链用于 exemplar，不作为维度）。同 Meter 重复构建不应在每次请求热路径进行；这里明确小写自定义 OTel instrument 名称，**最终转到 Prometheus 时必须核对命名/标签 mapping 是否与第2节一致**，不能从 SDK 名猜自动 suffix：

~~~java
Meter meter = openTelemetry.getMeter("com.example.order.metrics");
LongCounter slo = meter.counterBuilder("slo.requests").setUnit("{request}").build();
DoubleHistogram duration = meter.histogramBuilder("request.duration")
    .setUnit("s")
    .setExplicitBucketBoundariesAdvice(List.of(0.1,0.3,0.5,1.0,2.0))
    .build();
LongUpDownCounter inflight = meter.upDownCounterBuilder("requests.in_flight")
    .setUnit("{request}").build();
// 每次合格入口（示例已分类；真实实现需处理取消、异常及终态唯一性）
long start = System.nanoTime();
inflight.add(1);
boolean success = false;
try {
    success = handleOrder(); // 假设返回契约定义的正确响应与否
} finally {
    double seconds = (System.nanoTime()-start)/1_000_000_000.0;
    duration.record(seconds, Attributes.of(AttributeKey.stringKey("route"), "/orders"));
    String outcome = success && seconds <= 0.3 ? "good" : "bad";
    slo.add(1, Attributes.of(AttributeKey.stringKey("outcome"), outcome));
    inflight.add(-1);
}
~~~

Counter add 非负测量聚合 Sum(monotonic=true)；UpDownCounter 正负 delta 聚合非单调 Sum 适合可加的 in-flight；Gauge last value 适合温度等不能简单跨实例相加的观测；Histogram record 任意合规非负耗时进入 ExplicitBucketHistogram。边界 advice 可能被 View 覆盖，不是自动确保0.3桶；应检查实际 reader/exposition 与初始化 good/bad streams，独立维度 service/region/instance 由资源映射或受控视图添加。生产对 instrument 命名冲突、版本、采集延迟及 SDK cardinality overflow（规范支持溢出属性聚合，而各版本能力需核对）设测试，不能把 overflow 合并到无损分租户统计。

### 4.2 Delta / Cumulative：OTLP 点模型与 Prometheus classic 的差异

Metrics Data Model：metric type/name/unit + Resource + scope + 属性组合定位流；Sum、Histogram 的点含 (start,end] 时间区间与 aggregation temporality。Delta 表示该时间区间新增量，每次 collection 后新窗口；Cumulative 表示从同 start timestamp 累积，reset 时开始新起点。OTel histogram bucket_counts 为*各区间*计数（含有限上界），与 Prometheus classic le **累计**计数不同；OTel 可以另有 min/max，不能从累计 min/max 精确恢复各 delta 窗口 min/max。

| 窗口（秒） | 实际新增次数 | Delta Sum start→end / value | Cumulative Sum start→end / value |
|---|---:|---|---|
| 0–10 | 50 | 0→10 /50 | 0→10 /50 |
| 10–20 | 70 | 10→20 /70 | 0→20 /120 |
| 20–30 | 20 | 20→30 /20 | 0→30 /140 |
| 30重启，30–40 | 8 | 30→40 /8 | 30→40 /8 |

错误地把 [50,70,20] delta 当 Counter 样本，20<70 会被判 reset；错误地把累计50+120+140=310当总140也不对。Delta→Cumulative 需按 writer identity 与时间窗维护状态，重复区间不能再次加、丢掉 delta 70无法从后续20恢复；丢中间累计120通常仍可从50到140观察跨窗口总变化（但不能恢复单窗、重启前未采集部分）。多 writer 共享同一身份交错会破坏 reset 推断；有状态转换需要路由、持久/重置及重叠区间检测。

OTel 示例 point，观测0.08,0.25,0.8：

~~~json
{"start":0,"end":10,"count":3,"sum":1.13,"explicit_bounds":[0.1,0.3,1.0],"bucket_counts":[1,1,1,0]}
~~~

这是数据模型示意 JSON（不是 OTLP JSON wire schema，时间用相对秒简化）。转换到 classic exposition：le 0.1=1，0.3=2，1=3，+Inf=3；需保证输入 temporality 与目标 Counter 累积语义，并核对单位与属性。OTel ExponentialHistogram 和 Prometheus Native Histogram 具有各自编码、桶 schema 和转换约束，不保证所有 exporter 能无损映射。

~~~python
from itertools import accumulate
assert list(accumulate([1,1,1,0]))==[1,2,3,3]
assert list(accumulate([50,70,20]))==[50,120,140]
assert sum([50,70,20])==140 and sum([50,120,140])==310
# cumulative reset epoch identified via start time, not blindly summing
samples=[(0,10,50),(0,20,120),(0,30,140),(30,40,8)]
assert samples[-1][0]!=samples[-2][0]
assert samples[2][2]+samples[3][2]==148
print("temporality and bucket conversion: PASS")
~~~

### 4.3 Collector Pipeline：组件引用、Agent 与 Gateway 的取舍

OTLP 是遥测传输（gRPC 或 HTTP/protobuf，常用4317/4318端口），非存储/查询/告警。一个典型方案：

~~~text
app API -> SDK(MetricReader/SpanProcessor) -> bounded export
     | scrape endpoint -> Prometheus (optional alternative metric path)
     v
local Agent -> Gateway Receiver -> Processor(s) -> Exporter -> backend
                        | traces: tail_sampling (TraceID affinity)
                        | metrics: stream normalization (writer identity)
                        + logs: source/transport security controls
~~~

Java Agent 2.x 启动示意（本地测试 JAR 路径需自行准备，未运行；Agent 已配置 SDK 时不要再注册第二套全局 SDK）。接入下文 loopback OTLP 接收器的明确 gRPC 协议/端口配置：

~~~bash
export OTEL_SERVICE_NAME=order
export OTEL_RESOURCE_ATTRIBUTES=service.version=v2,deployment.environment.name=staging
export OTEL_TRACES_EXPORTER=otlp
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=none
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4317
export OTEL_TRACES_SAMPLER=parentbased_always_on
java -javaagent:opentelemetry-javaagent.jar -jar order-demo.jar
~~~

指定协议是为了避免 Agent/SDK 默认值不同；若采用 OTLP HTTP/protobuf 使用4318，通用 endpoint按协议追加 /v1/traces 或 /v1/metrics，而信号专用 endpoint应明确完整路径。上例 parentbased_always_on 允许正常根全采样，但远端未采样父仍可能导致 DROP；若候选需完整 tail 决策，确保信任域根策略和上传游一致，不盲从外部标志。不做 tail时可用 parentbased_traceidratio 加 OTEL_TRACES_SAMPLER_ARG=0.1 控制根采样（锁定支持该配置的 Agent/SDK）；指标和日志 exporter 另配置。生产连接不能直接暴露明文端口。

小团队直接 SDK→后端减少一跳，代价是出口配置/认证分散；Agent靠近工作负载可接收本地 telemetry、补资源信息及隔离短期失败，集中 Gateway统一处理/路由；Agent 节点失效仍可能损失；Gateway 水平扩容对于无状态和有状态聚合/尾采样不同。不要同时 scrape exporter 和推同一业务 metric 并当两份独立总量相加；双写做迁移需辨别 replica/来源。

Collector config（示例通用 OTLP gateway；需包含这些组件的发行版并 validate，示例域名非实际出口，未运行）。示例 traces 不启用 tail_sampling，若需采样请将第3节组件放在 trace-affine 决策层、pipeline 列表添加 tail_sampling，顺序 memory_limiter→tail_sampling→batch；指标不进入该 trace processor。

~~~yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    timeout: 1s
    send_batch_size: 256
    send_batch_max_size: 512
extensions:
  file_storage:
    directory: /var/lib/otelcol/storage
exporters:
  otlp/traces:
    endpoint: traces.example.test:4317
    sending_queue:
      enabled: true
      storage: file_storage
      queue_size: 5000
      sizer: requests
      block_on_overflow: false
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 10m
  otlp/metrics:
    endpoint: metrics.example.test:4317
    sending_queue:
      enabled: true
      queue_size: 1000
      sizer: requests
service:
  extensions: [file_storage]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/traces]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/metrics]
~~~

receiver binds loopback（演示不暴露无认证端口）；跨主机改 bind 必须先配置 TLS/mTLS 或认证扩展、网络准入、租户配额，验证证书/身份、禁止任意跨租户写/读。真实后端域名、证书、权限、磁盘持久目录需独立配置。processor 的声明不等于启用，service.pipelines 中决定顺序。memory_limiter 软阈值（示例 hard=512MiB、spike=128、soft约384）以上会拒收以控制内存，硬阈值触发更积极回收（按组件机制/版本），不保证绝对进程 RSS 上限或业务无丢，须为运行时/尖峰留余量；batch send_batch_size 触发发送而不是天然上限，send_batch_max_size 限制批大小；timeout 1s 即使凑不满也尝试发送，降低尾延迟但包数增多。export queue_size 在 sizer=requests 时是请求/批，非 span 数；retry 控制可重试错误的退避与重试预算，不等于保证最长队列保留时间。都需核对发行版支持的配置 schema。

共享 Receiver/进程不意味着隔离：同信号共享 receiver 多 pipeline 时 fan-out 同步序列调用 processor，某条链阻塞可能拖另一条。同一进程共享内存/CPU，分别配置 exporter queue 仍可能一起失明。需要保障核心 SLI 的独立采集/故障域时使用独立 receiver、独立进程/资源及通知通路，不只是复制 pipeline 名称。服务名/版本/环境一致性要在后端验证，升级可在 canary 比较旧新同一输入的 route/unit/status/resource/采样，保留查询兼容期。OTLP 减少 transport coupling，但查询语言、索引、保留、仪表板与告警实现仍有迁移成本；实际双写验证下游各自语义、总量及可恢复性再切换。

### 4.4 有界失败：从 ACK 到独立监控的容量预算

App 完成操作→SDK 内存队列/聚合→receiver→processor→sending queue→backend write→searchable，ACK 的具体边界取决于组件；OTLP successful response 可报告 partial_success/rejected_*，不等于全量写入索引；协议要求 partial success 不整包重试，网络结果未知重试可能重复。SDK drop/Collector crash/磁盘损坏/后端永久拒收/重试过期都可能丢，持久队列只降低已入队数据在进程重启的损失，不提供 exactly-once 或业务审计。

定量例：2000 spans/s ×1KB×600s=1.2GB净载荷；假设固定200 spans/request，无出队、初始空、无 in-flight，则 10 requests/s，queue_size=5000 可缓存500秒（100万 spans≈1GB），第501秒开始拒入，600秒后额外20万 spans 未入队。真实批次不固定/处理有并发，需按批的实测大小、编码+磁盘放大和积压时间测算；max_elapsed_time 控制单次发送的重试预算，不能保证等候中的记录安全10min。恢复2500/s、输入2000/s，净500/s，100万积压需2000s（约33.3min）排空；出口1900/s则永远追不上。memory_limiter 与有界 SDK queues 防止监控后端反过来压死业务；block_on_overflow=false 满时拒入可能丢，true 背压沿上游传播，需要超时与独立度量。保存“生成、采集、处理、接受、拒收、重试、导出、落库”的口径/分母；队列空可能是全部丢了，不能作为恢复证据。

资源预算同时算不同信号：上例全量 trace 约172.8GB/day原始，不是实际计费；头采样10%可大致减少已记录 trace 数据，尾采样若保留10%则后端出口下降，但前段 transport/缓存仍全量。先去除重复 span、高基数/无消费属性，按目标设代表性样本、服务优先级、冷热留存；不能靠采样扭曲 SLI。传输及存储权限/加密、资源隔离、源端最小化（禁止 token、完整 URL query、SQL bind、异常中的敏感内容），Collector 再兜底，展示隐藏不能回收已进入内存/网络的秘密。OTel 自监控例如 exporter queue size/capacity、拒收/失败/丢弃 counters、tail 早期驱逐与迟到计数（具体名及稳定性查发行版），用独立 synthetic probe 和告警送达 heartbeat；三信号共用一条故障通路不构成三份独立证据。

## 5. 告警设计：将用户影响转换成可计算的状态机与通知时序

### 5.1 SLO/Error Budget/Burn Rate 不是同一个量

假设订单入口30天滚动、联合 good SLO=99.9%，允许不合格比例 e=1−0.999=0.001。期间恰10,000,000个合格完成事件，允许 bad=10,000个；若已经有2500个 bad，按这批已知分母计算消耗25%，剩7500。滚动窗会有新事件进入/旧事件移出，不是每月1日固定清零账本。Burn Rate = 近期窗口 bad/events 除以 e；若5min 100,000个合格请求中2000 bad，bad ratio=2%，BR=20x；窗口实际消耗当期预算2000/10000=20%，并不是20倍就等于耗尽20%或20分钟。两者需要的分母不同。

在流量大致恒定的简化模型，T=30×24=720小时，长窗口 L 小时，burn b 时占周期预算约 b×L/T。想在1h 消耗2%时通知，阈值 b=0.02×720/1=14.4；6h 消耗5%阈值6；72h(3d) 消耗10%阈值1。相同阈值对应实际 bad 比例分别 0.0144、0.006、0.001。99.99%目标时 e=0.0001，同 b=14.4 只容许0.144%，阈值不能硬复制。若高峰1h流量占整周期10%，BR14.4 意味着该小时 bad≈14.4×0.1%=1.44%，消耗周期预算约14.4×10%=144%，而非2%；真实预算应按事件总量计量并考虑滚动窗口/未来分母变化。不能把时间近似当精确预算。

双窗口条件：长窗口过滤仅短时波动、确认预算损失；短窗口确认损伤仍在发生。例已稳定60min，流量1000/min，t=0 开始10%失败持续10min后恢复；每分钟100 bad。忽略采集/评估外推且用整数分钟的精确计数窗口：

| t | 最近60min bad/60000 | 近5min bad/5000 | 两窗是否 >1.44% |
|---:|---:|---:|---|
| 1 | 100/60000=0.167% | 100/5000=2% | 否，长窗口未超 |
| 8 | 800/60000=1.333% | 500/5000=10% | 否 |
| 9 | 900/60000=1.5% | 500/5000=10% | 是 |
| 10 | 1000/60000=1.667% | 500/5000=10% | 是 |
| 14 | 1000/60000=1.667% | 100/5000=2% | 是 |
| 15 | 1000/60000=1.667% | 0/5000=0% | 否 |

若只1h窗口，长时间条件依旧满足，可能继续通知已恢复的问题；短窗口单独会在t=1触发一次小尖峰，忽略累计损失。如果改为持续0.8%错误，低于14.4x但 BR8，高于6x；6h 与30m 双窗口在累积够阈值后能发现慢性消耗。3d/6h BR>1适合较慢的人工处理。每个条件仍按具体业务延迟/流量/响应时间判断；这组阈值不是规定每个 SLO 通用。

### 5.2 完整 Prometheus rule：rate→record→match→alert

以下文件 rules.yml 示意 Prometheus 3.x，评估1m，以同一SLO契约的 service/region 为分组、保留区域风险。若目标是单一全局 SLO，则以全局同口径聚合另建规则、不是对各 region ratio 做平均。例如 A=10请求5错，B=990请求5错，平均(50%+0.505%)/2=25.25% 错误；全局10/1000=1%。不同目标/产品应通过配置或明确标签匹配允许比例。bad 初始化为0是**必要条件**；分母0时 NaN 比较不成立，不代表健康。下面同时定义快 Page、慢 Page（同一通知）及慢性 Ticket：

~~~yaml
groups:
  - name: order-slo
    interval: 1m
    rules:
      - record: service_region:slo_bad_ratio:5m
        expr: |
          sum by (service, region) (rate(slo_requests_total{service="order",outcome="bad"}[5m]))
          / sum by (service, region) (rate(slo_requests_total{service="order"}[5m]))
      - record: service_region:slo_bad_ratio:1h
        expr: |
          sum by (service, region) (rate(slo_requests_total{service="order",outcome="bad"}[1h]))
          / sum by (service, region) (rate(slo_requests_total{service="order"}[1h]))
      - record: service_region:slo_bad_ratio:30m
        expr: |
          sum by (service, region) (rate(slo_requests_total{service="order",outcome="bad"}[30m]))
          / sum by (service, region) (rate(slo_requests_total{service="order"}[30m]))
      - record: service_region:slo_bad_ratio:6h
        expr: |
          sum by (service, region) (rate(slo_requests_total{service="order",outcome="bad"}[6h]))
          / sum by (service, region) (rate(slo_requests_total{service="order"}[6h]))
      - record: service_region:slo_bad_ratio:3d
        expr: |
          sum by (service, region) (rate(slo_requests_total{service="order",outcome="bad"}[3d]))
          / sum by (service, region) (rate(slo_requests_total{service="order"}[3d]))
      - alert: OrderSLOBurning
        expr: |
          (
            (service_region:slo_bad_ratio:1h / 0.001 > 14.4)
            and on (service,region)
            (service_region:slo_bad_ratio:5m / 0.001 > 14.4)
          ) or on (service,region) (
            (service_region:slo_bad_ratio:6h / 0.001 > 6)
            and on (service,region)
            (service_region:slo_bad_ratio:30m / 0.001 > 6)
          )
        for: 2m
        labels:
          severity: page
          team: order
        annotations:
          summary: "Order SLO burning in {{ $labels.region }}"
      - alert: OrderSLOSlowBurn
        expr: |
          (service_region:slo_bad_ratio:3d / 0.001 > 1)
          and on (service,region)
          (service_region:slo_bad_ratio:6h / 0.001 > 1)
        for: 15m
        labels:
          severity: ticket
          team: order
        annotations:
          summary: "Order SLO slow burn in {{ $labels.region }}"
~~~

Recording rules 把重复的查询结果定期写入新 series（ratio 的 sample），同组依次执行，后续告警读当前结果，代价是额外 series 和评估延迟；rule name 中 : 用于 recording rule 命名习惯。PromQL 比较不带 bool 时是过滤：条件不满足的 series 被移除；and on(service,region) 只保留左侧具有右侧匹配 label 的元素，or 是集合并；若两个 page 条件都真，只产生一组同 label 的告警。错误写法 (ratio > bool threshold) 后直接 and 会把值为0但存在的 series 当作匹配；告警表达式判断的是 vector 元素存在，不是值是否非零。不能把两窗口 ratio 相加或相乘，也不能让 alert labels 含动态 $value（值每次变化将形成不同身份，for 无法持续）。template 动态值放 annotations。另应明确部署历史数据不足时的行为；rate[3d] 若只有近期样本，仍可能按已有点估算，不保证已有完整3天历史，发布或监控迁移需先补足历史/明确 warm-up。

### 5.3 从 inactive→pending→firing→resolved，到真正收通知

Prometheus 对每个 alert label set 维护状态。假设使用5.1中快窗口条件，不考虑慢分支，t=9 首次满足；interval=1m，for=2m，无 keep_firing_for。每次 eval t=9 pending、10 pending、11 firing、12–14 firing、15 表达式空解除。若 t=10 因 5min ratio 掉下阈值/缺样本，pending 被清空；t=11再次满足才重新计时，13才 firing。没有 for 则 t=9 首次就 firing；keep_firing_for=3m 可在最后满足后继续保持 firing 一段时间降低 flapping，但也延迟恢复通知，不能掩盖数据中断；采用配置前核对版本。本例从观测到值班 Page 还包括抓取、规则评估、Prometheus→Alertmanager、group_wait、通知服务；不是只看 for。

Alertmanager 接收 firing/resolved 通知，通过 routing tree（label match）选择 receiver、group_by 聚合、抑制、静默与重发。假设 t=11:00 firing；group_wait=30s，若无新故障且仍 firing，约11:30首发；同一 group 的新增实例在 group_interval=5m 时批量通知；持续未变故障按 repeat_interval=4h（并受去重状态/保留周期）重送。若11:20已 resolved、未到 group_wait，则该组可能根本不发首条。t=15 解警后下一次组检查才可能通知 resolved；受 send_resolved、发送失败、HA和去重状态影响。Alertmanager 不是精确一次送达队列；关键链路用值班确认/升级/独立 heartbeat 验证。

下面是单独 alertmanager.yml 示意，示例域名非真实通知站点，未执行。生产需要真实内部 receiver、认证/TLS、Prometheus alerting 配置，并以最小权限限制 silence 操作。

~~~yaml
route:
  receiver: ticket
  group_by: [alertname, service, region]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - matchers: ['severity="page"']
      receiver: oncall
receivers:
  - name: oncall
    webhook_configs:
      - url: https://oncall.example.test/alerts
        send_resolved: true
  - name: ticket
    webhook_configs:
      - url: https://ticket.example.test/alerts
        send_resolved: true
inhibit_rules:
  - source_matchers: ['alertname="OrderSLOBurning"', 'severity="page"']
    target_matchers: ['alertname="OrderSLOSlowBurn"', 'severity="ticket"']
    equal: [service, region]
~~~

example inhibition：相同 service/region 的 Page firing 时抑制重复 slow ticket，不抑制其他 region 或独立用户影响。若 equal 两方都缺 label 会被视作相同，规则需保证 service/region 存在。Silence 是某人在有限时间内匹配 label 的临时静默，留责任人/原因/到期；不是删除规则或宣称恢复。对同一故障的实例按 region+service 聚合有助降噪，不要把每个新值作为 label 或静默所有下游告警，独立系统影响仍须显示。

Page 必须需要及时行动，Ticket 允许工作时排期，Dashboard 是诊断。磁盘100min耗尽且人工恢复要2h，可以提前 Page；正常 cache warm-up CPU80%且用户 SLI 正常、无容量风险，趋势图或工单即可。实际 Page 字段包括 owner/team、severity、region/service、触发窗、SLI与预算、dashboard/runbook链接以及有可执行操作。上述 rules.yml 只有告警计算示例，实际应添加真实内部 links/owner/oncall，避免编造本仓库不存在的值班地址。

### 5.4 低流量、无数据与数据质量必须单独建规则

一次失败发生在2个请求的低流量服务，bad rate=50%，BR500；不能机械下限“至少100请求”后忽略低频关键交易。可同时监测关键业务单笔超时/失败、合成链路探测，或较长窗口与明确最少事件条件（非关键服务适用，需说明漏报风险）。对后台任务检测 deadline cohort，以及 last_success_timestamp、过期未判定个数/最老消息年龄，而非每条消息处理次数或 CPU。

状态要区分：

| 情况 | 信号组合 | 行动 |
|---|---|---|
| 无请求但进程健康 | up=1、total rate=0、ratio NaN、probe成功 | 显示 N/A，无用户比例可测；探针验证路径 |
| 目标抓取失败 | up=0、业务 sample 缺失/陈旧 | 触发采集故障调查，不把 bad 当0 |
| 指标改名或 outcome 缺失 | up=1、total 有值、bad 无 series，ratio为空 | 契约/迁移失败，报警而非填补0 |
| 目标从 discovery 消失 | up 可能也消失 | 用独立预期清单与实际目标差集 |
| 真实 bad >0、入口量降低 | ratio高或无数据 | 核对接入层流量、合成和用户影响，不能认为恢复 |

PromQL absent_over_time(matcher[5m]) 检测整个选择无样本，不生成每个消失的未知实例。若已知预期 service/region（例如由独立 inventory exporter 提供 expected_slo_target=1），用集合差逐组检测：

~~~promql
# 预期有 bad 指标但最近5min没有任何样本的 service/region
(expected_slo_target{service="order"} == 1)
unless on (service,region)
count by (service,region) (
  count_over_time(slo_requests_total{service="order",outcome="bad"}[5m])
)

# 已发现但抓取失败的目标
up{job="order"} == 0
# 整个 job 是否没有 up 样本（需配合更细清单）
absent_over_time(up{job="order"}[5m])
~~~

差集在 region 还有一个健康 instance 时不会检测同 region 另一实例缺指标；实例级清单另行检查。expected_slo_target 自身必须独立监控，若它也空无法发现失明。不能无条件用 or vector(0) 填空；除了掩盖无数据，还可能因标签不匹配产生额外 series。独立探针、源事件计数与监控链路 heartbeat 能区分业务正常/失明。MetricReader、Collector/exporter 问题第4节。非严格比例型关键任务由 deadline 告警直接表达。

### 5.5 验证：规则时序与通知必须分别验证

本地 Python 模型验证上表的精确整数事件与告警状态，不模拟 PromQL range extrapolation，也不发送通知：

~~~python
from math import isclose
def ratio(t,w):
    # t=第t分钟结束；故障分钟1..10，其余正常
    return sum(100 for m in range(t-w+1,t+1) if 1<=m<=10)/(w*1000)
def fast(t):
    return ratio(t,60)>.0144 and ratio(t,5)>.0144
assert not fast(1) and not fast(8) and fast(9) and fast(14) and not fast(15)
pending, states=None,{}
for t in range(1,17):
    if not fast(t):
        pending=None
        states[t]="inactive"
    else:
        if pending is None:
            pending=t
        states[t]="firing" if t-pending>=2 else "pending"
assert [states[t] for t in (9,10,11,14,15)]==["pending","pending","firing","firing","inactive"]
assert isclose(.02*720/1,14.4)
assert isclose(.05*720/6,6)
assert isclose(.1*720/72,1)
assert isclose(.02/.001,20)
assert isclose(2000/(10_000_000*.001),.2)
assert (5+5)/(10+990)==.01
print("burn budget, dual windows, pending/firing and regional ratio: PASS")
~~~

具体 rules.yml 的 promtool 测试文件 test.yml（需保存上一节规则文件与测试在同一临时目录，**未实际运行 promtool**，本地无该二进制；下面是可复现实验计划）。使用相同每分钟递增样本构造持续2%错误、正常、无请求三个情形，每条样本 series 独立，eval_time=70m 时有足够1h样本且已持续2m。对于3d慢规则仍需另做>=3天历史模拟；这里仅检查 OrderSLOBurning。

~~~yaml
rule_files: ["rules.yml"]
evaluation_interval: 1m
tests:
  - name: sustained-2-percent
    interval: 1m
    input_series:
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="good"}'
        values: "0+98x90"
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="bad"}'
        values: "0+2x90"
    alert_rule_test:
      - eval_time: 70m
        alertname: OrderSLOBurning
        exp_alerts:
          - exp_labels: {service: order, region: eu, severity: page, team: order}
            exp_annotations: {summary: "Order SLO burning in eu"}
  - name: no-errors
    interval: 1m
    input_series:
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="good"}'
        values: "0+100x90"
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="bad"}'
        values: "0+0x90"
    alert_rule_test:
      - eval_time: 70m
        alertname: OrderSLOBurning
        exp_alerts: []
  - name: no-traffic
    interval: 1m
    input_series:
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="good"}'
        values: "0+0x90"
      - series: 'slo_requests_total{service="order",region="eu",instance="a",outcome="bad"}'
        values: "0+0x90"
    alert_rule_test:
      - eval_time: 70m
        alertname: OrderSLOBurning
        exp_alerts: []
~~~

~~~bash
promtool check rules rules.yml
promtool test rules test.yml
amtool check-config alertmanager.yml
~~~

语法通过不证明端到端通知：补充 reset 样本、A/B区域流量不同、短突发/持续慢性错误、恢复、抓取 staleness/缺样本、低流量、ready 但无业务指标样本。通知演练在合成隔离队列注入受控依赖延迟：确认探针→采集→记录规则→pending→firing→Alertmanager route/group/inhibit→值班收到并确认→撤销注入后恢复通知；记录实际时间和责任动作。不要为了测试在生产人为制造故障。

## 6. Trace–Metric–Log 关联：一条慢链不能替代整体分布

### 6.1 Exemplar（样本关联）如何从 aggregate 跳到单个观察

对 metric latency histogram 的每次 record(value,attributes,context)，SDK 可在有限 reservoir 中选择某次观察作为 Exemplar；数据点保存记录值/时间、可选 trace_id/span_id、被过滤的属性（按 filter/reservoir/版本实现）。Exemplar value 已进入 histogram 的 count/sum/bucket_counts，不是额外一次请求。后端是否支持 exemplar 存储/查询、图表 datasource 是否正确配置、Trace 是否存活是另一回事。示例 OpenMetrics 概念输出（仅示意含 exemplar 的一条 bucket，不是完整可抓取文档）：

~~~text
request_duration_seconds_bucket{service="order",route="/orders",le="1.0"} 395 # {trace_id="4bf92f3577b34da6a3ce929d0e0e4736",span_id="00f067aa0ba902b7"} 0.875
~~~

这是给某条聚合样本附带一条受控索引关联，而非把每个 Trace ID 都作为普通 series label。不能保证每个桶、每次慢请求一定有 exemplar，也不保证 exemplar 是 P99 的精确样本；上下文缺失、采样 filter、尾部 drop、索引延迟、TTL（Trace 常短于 Metrics）和权限不匹配都可能让链接查不到。不能因 trace lookup 404 就否认 metric；先检查 trace ID、环境/租户、选择时间范围、后端保留与传输健康。Exemplar 可含敏感 filtered attributes，仍需要白名单及权限。

Trace 页面使用 traceId 查询同权限域日志（需 time、service、instance、operationId 等），长流程用业务操作/事件关联。没有 traceContext 的进程启动日志无需伪造。保证 service.name/version/environment/region 的一致含义并用实际映射和权限查询测试，不能把相同字符串视为身份凭据。

### 6.2 Scenario：发布后区域延迟突变，怎样验证而不是猜故障

虚构窗口 W0/W1 各10min，EU 订单服务 v2 刚发布（US继续v1）。以下为独立入口全量数据假设，与第2节桶例独立。失败定义为系统错误；快且成功 good 为 SLO：

| 窗口/区域 | eligible | bad系统错误 | 快且成功 | slow或bad（联合 bad） | pool active/max | 等待者/获取连接 P95 |
|---|---:|---:|---:|---:|---|---|
| W0/EU v1 | 60000 | 30 | 59940 | 60(0.1%) | 10/20 | 0 / 5ms |
| W1/EU v2 | 60000 | 30 | 58800 | 1200(2%) | 20/20 | 15 / 200ms |
| W1/US v1 | 540000 | 270 | 539460 | 540(0.1%) | 10/20 | 0 / 5ms |

W1 EU 系统错误率还是0.05%，但联合 SLI=98%，BR20；US SLI99.9%，BR1。全局联合 bad=1740/600000=0.29%（BR2.9），A/B区域错误比例不能等权平均；单看全球成功率/错误率可能错过EU体验。短窗口5m若均匀故障 ratio≈2%，长1h若之前50min均0.1%、流量平稳则约(50×0.1%+10×2%)/60≈0.417%（BR4.17），快 Page 尚不会触发；需根据风险设置区域、持续和针对明确高价值任务的策略。若一直2%且旧好窗口均0.1%，要约43分钟才令1h比率>1.44%；当持续时间达43min，(43×2%+17×0.1%)/60≈1.462%。实际规则按抓取/评估与分母计算，不保证固定43min。不是“任何用户损失都应该立刻报 BR14.4 Page”，应通过目标及通知预算选择其余风险告警与回滚监控。

调查步骤：
1. 固定环境/region/route/version、事件定义与窗口，确认真实独立入口流量和探针未失明，查看按 region 的 ratio、duration bucket、in-flight，按发布分组对比。若需要按 version 查询，则确保指标确有受控 version 标签（第2节基本 SLI 无该标签，版本可在分流实例级映射或独立指标加入，不从聚合里反推）。
2. 在 EU 大延迟桶点 Exemplar，选 Trace T（本例入口900ms，prework 50ms、并行依赖 max=120ms、pool.acquire 600ms、DB query 80ms、响应50ms）；计算50+120+600+80+50=900，证据指向连接获取等待，不是 DB 单次 query 慢。查多个样本（不同 instance 和 time）、resource version 与连接池等待指标，核实是否有连接长期持有、事务未关闭、下游锁等待或池配置变更。若只有一个样本，提出假设不宣布根因。
3. 日志检索同 Trace 与业务操作，确认 pool.acquire timeout 类事件；检查采集队列/丢弃，与业务检查状态区分超时、未完成和回调。若 Trace 查不到，先检查 head→tail 路由及采样、晚到/过期、租户权限，不把缺观测当没发生。
4. 将候选原因转成可验证假设：v2 持有连接不归还（active=20，等待持续增长，DB实际活跃 queries 不高），vs DB 变慢（大量长事务/锁、连接都忙）。受控回滚 v2 至 v1 或切流前判断旧版本兼容、DB schema、流量容量和失败预算；若 DB已达安全并发上限，盲目将应用 pool 20→40 或增加 replicas 会放大 DB压力。先限流并减少重试、保留证据，再小流量验证修复。若实际发现依赖超时，使用已验证的超时/回退策略而非重复扣款。
5. 恢复验收：EU 新5min 联合 bad从2%降至≤0.1%、pool waiting回到基线，成熟业务 cohort 成功率/最老消息年龄恢复、独立探针成功且采集健康，之后短窗口停止持续 burn，长窗口预算损失仍保留。告警解除与用户恢复分别按契约判断，incident 报告保留事实/假设/证据缺口。

可复算本例和第4节队列模型：

~~~python
from math import isclose
total=60_000+540_000
bad=(60_000-58_800)+(540_000-539_460)
assert isclose(bad/total,.0029)
ratio=lambda t: (.001*(60-t)+.02*t)/60
assert ratio(42)<.0144<ratio(43)
assert 50+120+600+80+50==900
incoming=2000
cap=5000*200
assert cap/incoming==500
assert incoming*600-cap==200_000
assert cap/(2500-incoming)==2000
assert 2500>incoming>1900
print("regional SLI, burn crossing, sample path and queue recovery: PASS")
~~~

改变条件：若 W1 EU 所有指标消失，但探针仍900ms、投诉不断，先查 scrape/Collector 与业务分流实际请求。若版本 v2 的错误日志数量少、tail drop 多，不能据记录数量推翻独立 SLI。若两 region 同时异常且共享数据库，优先故障域/依赖与变更证据，不按“v2时间相近”无条件归因。此处专注信号和告警机制，面板布局、Golden Signals 和复盘流程在[同目录后续章节](./05-Golden-Signals、SLO-Dashboard与故障复盘.md)深化。

## 7. 逐节验收与实验边界

教学示例 2027-01-01 本地 Python 3.12 做确定性算术和状态模型，不调用任何生产/云资源。5段 Python 均实际运行并通过断言；YAML/JSON 通过语法解析（YAML检查配置引用，不保证组件识别）；没有 prometheus/promtool、amtool、OTel SDK/Collector 服务可运行，Java API片段未编译，PromQL/规则测试及通知演练没有实际执行。版本键、属性映射、采样策略和配置需以真实锁定版本验收。下表区分已核实的模型和还须完成的集成测试：

| 知识单元 | 输入与验证目标 | 实际范围 |
|---|---|---|
| U1/U2 | 1000 请求联合 SLI、A/B reset、bucket 插值与基数组合；真实抓取含 reset/stale/多 instance | Python 验证算术；Prometheus engine未运行 |
| U3 | 并行→串行、库存优化、trace context、晚到12s与窗口10/15s | Python路径/采样模型；Java、W3C传播集成、Contrib路由未运行 |
| U4 | delta/cumulative、bucket转换、配置引用、隔离与5000批满时机 | Python数据模型、YAML/JSON解析；未启动 Collector、无故障注入/实测容量 |
| U5 | 1h/5m的 t=1..15，pending/firing/恢复、低流/N/A | Python状态与预算模型；promtool 测试计划、Alertmanager 真通知未运行 |
| U6 | EU/US 的 ratio、连接等待 Trace 的关键路径、Exemplar 查不到的替代路径 | Python 区域 SLI/路径/容量复核通过；非真实事故、未运行后端联调 |

集成验收最低闭环：部署已锁版本的单一服务与测试 Collector、使用固定合规合成业务 ID，产生 100 次确定请求（已知好/坏、耗时分布），检查源端 Counter 与实际 scrape/export count 对照、reset、bucket le=0.3、PromQL 告警规则测试、Trace parent/link、尾采样失效的独立错误计数。断连→填队列→恢复分别验证 loss/duplicate/lag，独立探针与告警确认；模拟 missing metric 与零分母，确认未被当成成功；所有示例配置中的 .example.test 不可直接用于真实服务。每次升级在 canary 比较前后契约、资源足迹与接收端查询结果，而不是依赖 SDK 名称相同。

## 8. 面试练习：机制、推导和多层追问

以下均为本章自制练习，不是任何公司官方真题。

### 8.1 如何为新微服务设计可观测性，而非列出三种工具？

**答：** 先定义业务操作、成功与时效及终态唯一记录。同步入口按成功且300ms内、一请求一次的 good/bad；异步订单按 deadline cohort 与持久状态唯一判定。RED 观测流量/错误/耗时，USE 解释连接池和队列饱和；Histogram围绕SLO边界设桶，限制 label 基数。Trace 跨HTTP/消息执行链保留正确 Context，日志补细节；OTel 将 API 与 SDK/Collector 分离，不保证存储/查询/告警。用预算燃烧多窗口匹配区域及负责人并测试最终通知。若 HTTP202 但消息一直未处理，入口 SLI 和后台 SLI 会得不同结论，这恰是合理设计。

**追问：** 预算有限先删什么？去掉无界标签、重复 instrumentation 与敏感/无消费属性，调整 Trace 采样与冷热周期；保留独立全量合格事件、核心饱和与通知。若在尾采样后构造 SLI，错误偏置令分母失真，省钱却失去真实影响判断。

### 8.2 Counter reset 为什么必须先 rate 再 sum？

**答：** 两实例 100→160→10→70 与1000→1200→1400→1600，A下降为reset，逐条可计算观察增量130+600=730；先和的序列单调，差570，掩盖重置。PromQL rate 对单序列内下降作 reset 修正并外推到窗口边缘，因此使用 sum(rate(...))，不要从本表跨度假定精确 PromQL 结果。

**追问：** 先 sum by(service) 后用 subquery rate 可以吗？语法上可能构造 range，但 reset 已被隐藏，不能再恢复。若标签 instance 变了，旧新是两条独立 series；采样点不足仍不能算真实速率。Gauge 降低不是 reset。

### 8.3 Histogram 与 Summary 怎么选？

**答：** Classic Histogram 保留每个 le 的累计计数，先聚合各实例同边界的增量，再算分位数。Summary 在客户端算 quantile，无法通过平均各实例的 P99 得全局 P99，count/sum 可算总体 mean。若 SLO=300ms，直接用0.3桶/count 算快比例，若还要求成功，需要联合 Counter，而不是估计分位数代替比例。Classic 桶粗导致插值误差，native histogram 用含多个桶的 histogram sample，查询/协议支持需锁版本。

**追问：** P99 估计落在 +Inf 如何理解？经典实现返回最大有限边界，实际延迟可能更高；检查超时区和桶配置，不能声称最大值等于边界。

### 8.4 Trace/Span 上下文错误为什么会造成“孤岛”？

**答：** A发 W3C traceparent，B从头提取 remote context，建立同 Trace 新 Span，以传入 parent-id 为父，再注入当前调用者 span ID；原样转发使父子拓扑错误。进入异步池前捕获 Context，在执行时激活、结束 restore/end；否则 worker 自己的旧 Context 可能串链。batch 可用 Links 关联多来源、每次重投产生新 attempt span，但不替代消息幂等。Span end 与 scope.close 是两项独立职责。

**追问：** 为什么父子 span 时间不能相加？父包含子、并行路径重叠；关键路径在已知 join 下取 max，优化短分支未必降低延迟。跨机器时钟偏差与遗漏 span 都影响时间轴。

### 8.5 能否只保留错误、慢请求的 Trace？

**答：** Head 在开始决策不知错误；若1%头采样，只把到达尾部的少量候选送去 tail，不可能恢复已 DROP 的99%。Tail 必须按 traceID 聚合，decision_wait=15s、500/s约7500条待决策；变1500/s而num_traces=15000，缓存约10s即驱逐，错误第12s到达可能被漏。配置 error/slow+random baseline、容量/速率控制与独立 SLI，明确晚到故障。

**追问：** 扩两台普通 LB 就行吗？随机把同 trace 分到不同缓存会导致部分 keep/drop；consistent traceID routing 且后端集合一致，扩容重映射也需控制在途。若所有错误都 high traffic 会突破预算，不保证“全留”。

### 8.6 OpenTelemetry 的 API 和 OTLP 并不保证 metric 与日志完整？

**答：** API 录测量，SDK采样/聚合/处理/export，Collector 将 receiver→processor→exporter 串起来，OTLP传输不提供查询和事务。Delta 50,70,20 与累积50,120,140不能混作 Counter；转换需维护 writer/window 状态。OTel histogram bucket_counts 是区间，Prometheus classic 是累计；对照最终输出。共享 receiver fan-out/进程资源可造成一条慢 pipeline 阻塞其他信号；持久 queue只覆盖已入队数据，ACK/partial_success/重投/重试过期不能保证 exactly-once。

**追问：** 扩 queue 而下游恢复为1900/s、输入2000/s能恢复吗？不行，净积压每秒100；增加容量只延后耗尽，需要限输入或增安全吞吐。与业务账本仍要独立。

### 8.7 SLO 告警为什么使用多窗口、不能只配 CPU？

**答：** 目标99.9%，e=.001，1.5%坏率=15x。若平稳流量且 30d，14.4x 持续1h约2%预算，长窗确认；5m短窗确认仍损伤。若窗口流量不平稳要按实际坏事件除以周期预算。for要求同标签连续活跃，Alertmanager分组/等待/抑制影响最终通知。CPU低也可能连接池满，只有用户 SLI和资源等待一起看才能做行动决定。

**追问：** 发现 ratio NaN 或 absent 后直接填0否？不可，可能是无请求、坏指标没有初始化、采集失明；用 up、预期清单、独立探针及低流量关键事件监测。真正紧急的低频超时不能因为少于100请求被忽略。
 
**再追问：** 两个区域同名 Page 怎样处理？按 service/region聚合相同影响，核对根因与共享依赖，抑制同组的慢 ticket 但不隐藏别的区域，runbook 先确认真实影响与可逆动作。若 trace exemplar 指向一个慢SQL不能说所有P99都是SQL，必须从整体量/率和复核样本验证。

## 9. 扫雷自测（含答案与理由）

1. **两个实例 P99 100ms 与1s，能求全局550ms吗？** 否，分布及流量权重不同；不能求精确全局分位数，合并可比较的 Histogram 分布后估计。
2. **300ms内占比99%等于成功且快99%吗？** 否，快速失败算快；必须同一次合格完成事件判定交集。
3. **1% head + tail 优先错误可以保留所有错误吗？** 否，head 丢失的 Span 不可恢复，tail还受路由、晚到/驱逐限制。
4. **99.9% SLO近期0.5%坏率，Burn Rate？** 0.005/.001=5，而非周期预算已用5%；需周期实际预算事件数和窗口坏数。
5. **Collector持久化重试可证明订单恰好完成一次？** 否，遥测记录并非原子业务事务；可能重复/漏记，权威业务状态和幂等键独立。
6. **队列从1000降100即可解除业务告警？** 否，可能剩一条关键任务超时1天或被丢弃；看最老年龄、deadline cohort、最终状态及采集健康。
7. **Trace ID hash 放 labels 降 cardinality？** 否，唯一值数基本不变且不匿名；用 exemplar/日志/Trace，限定属性与权限。
8. **三信号同时归零说明恢复？** 否，共享 Collector故障可能全部丢数据，检查独立探针、入口计量与采集/通知状态。
9. **Counter样本 100→160→10→70，没考虑外推的观测增量？** 60+10+60=130；重启前未抓增量未知，不能直接70−100。
10. **classic le累计[1,2,3,3]表示9次请求？** 否，+Inf=3，互斥桶[1,1,1,0]；不能对累计桶求和。
11. **OTel delta 50,70,20 直接 rate可正确计量？** 否，delta 不是累计 Counter；转换需有状态，输出累计50,120,140。
12. **Scope.close会 end Span？** 否，恢复上下文与结束记录是不同职责；实际结束时 finally end，否则导出可能不发生。
13. **每 trace 4跳独立10%全保留概率？** 10%四次相乘=0.01%，ParentBased 协调根决策才能减少碎片，仍不能保证出口完整。
14. **采样后100成功/100失败，真实错误率50%？** 未必，若成功仅保留10%、错误全留，原1000/100，真实9.09%。使用独立入口计数。
15. **PromQL ratio > bool threshold 值0时不会触发告警？** 错，0元素仍存在，alert expression以 label set 存在为active，应使用过滤比较或显式再过滤。
16. **2min for 第一次满足t=9、第10满足、第11仍满足时何时 firing？** t=11；若第10条件缺失则重新计时。通知还需 group_wait/发送通路。
17. **2000 span/s,200/batch,5000批 buffer 能扛600秒全断？** 无出队时500s满，余100s约20万 span未入队，磁盘/超时/in-flight还需另测。
18. **Exemplar需要将 traceId放进每条时序标签？** 否，Exemplar是有限的关联样本，其值已经参与聚合；链路可能因TTL、权限和采样不可查询。

### 速记

- 先定义事件、成功/失败、时间点/分母；受理与完成，以及快速与成功，不可偷换。
- RED观用户请求，USE观资源排队；先单序列rate再聚合，分位数先合并分布；控制标签。
- Trace以 SpanContext 传播，Scope恢复与 end 独立；并行关键路径取 max；批处理 Link 多来源，业务幂等独立。
- Head不知结果，Tail要完整输入、TraceID路由、等待与缓存，错误偏置不能作真实 SLI。
- SDK聚合/temporality，Collector管道和 OTLP 传输有状态与容量限制；版本需核实。遥测不是事务/审计。
- Burn=坏率/容许率，多窗口再加告警状态及通知时序；零分母、缺观测、低流量与真正恢复不同。
- 指标查影响，Trace定位路径，日志补事件；Exemplar跳转不是全量关联，独立观测避免共同失明。

## 10. 一手资料与适用版本

核验日期2027-01-01。这些资料用于版本校对和可选深入学习；理解本章不依赖外部阅读。Prometheus 3.x classic histogram/PromQL例子不宣称原生 histogram 及任意 exporter 兼容；Collector 主线文档随发行版演进，实际必须锁定支持相关选项的发行版并 validate。

- [Prometheus Histograms and summaries](https://prometheus.io/docs/practices/histograms/)、[Query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/)、[Native Histograms specification](https://prometheus.io/docs/specs/native_histograms/)：rate/reset和经典桶/插值、native从3.8稳定；3.9之后显式 scrape_native_histograms、remote write配置按版本检查。
- [Prometheus Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)、[Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)：范围、样本、抓取设置和 staleness。
- [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)、[recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)、[unit testing](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/)、[Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)：规则、for、keep_firing_for、测试文件、通知分组与抑制。
- [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)：多窗口多 burn rate 示例；阈值需实际 SLO、流量与响应目标推导，不是所有服务默认值。
- [W3C Trace Context Level1 (2021-11-23)](https://www.w3.org/TR/trace-context-1/)、[W3C Baggage](https://www.w3.org/TR/baggage/)：v00格式、采样 flags及安全边界。
- [OpenTelemetry Traces Data Model](https://opentelemetry.io/docs/specs/otel/trace/data-model/)、[Tracing API](https://opentelemetry.io/docs/specs/otel/trace/api/)、[Tracing SDK](https://opentelemetry.io/docs/specs/otel/trace/sdk/)、[Java API](https://opentelemetry.io/docs/languages/java/api/)、[Messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)：Span/Context/Link与采样、异步插桩；不同 instrumentation/semantic convention版本适用行为不同。Java以1.x API示意，未锁定可运行依赖。
- [OTel Metrics Data Model](https://opentelemetry.io/docs/specs/otel/metrics/data-model/)、[Metrics SDK](https://opentelemetry.io/docs/specs/otel/metrics/sdk/)：temporality、bucket、View、exemplar 与 cardinality；规范版本不是SDK/Collector版本。
- [OTel service resource conventions](https://opentelemetry.io/docs/specs/semconv/resource/service/)、[Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/)：服务身份和可演进命名。
- [Java Agent getting started](https://opentelemetry.io/docs/zero-code/java/agent/getting-started/)、[SDK environment variables](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)、[OTLP exporter configuration](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)：启动、采样与协议配置。
- [OTLP Specification 1.12.0](https://opentelemetry.io/docs/specs/otlp/)：gRPC/HTTP传输、partial success不可整包重试及错误语义。
- Collector：[Architecture](https://opentelemetry.io/docs/collector/architecture/)、[Configuration](https://opentelemetry.io/docs/collector/configuration/)、[Resiliency](https://opentelemetry.io/docs/collector/resiliency/)，[memory_limiter](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/memorylimiterprocessor/README.md)、[batch](https://github.com/open-telemetry/opentelemetry-collector/blob/main/processor/batchprocessor/README.md)、[exporterhelper](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/exporterhelper/README.md)：组件引用、同步耦合、限制及 retry/storage 范围。
- Collector Contrib 主线：[tail_sampling](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/tailsamplingprocessor/README.md)、[load balancing exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/exporter/loadbalancingexporter/README.md)：decision_wait、num_traces、晚到策略与 routing_key。主线组件命名及 beta 特性不作为所有发行版承诺。

