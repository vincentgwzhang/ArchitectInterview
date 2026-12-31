# 04. 故障注入、Chaos Engineering 与恢复演练

本章学习的是如何**证明保护机制在故障条件下真的成立**，而不是如何制造最多故障。阅读后可以独立设计假设、推导安全预算和影响、选取正确注入点、判断超时后的业务状态、计算追赶和恢复时间，并用证据区分实验成功、假设失败、停止和无效。所有业务数据为虚构教学数据；本章只有标记为本地验证的 Python 实验实际执行，未向外部服务、Kubernetes 或 AWS 资源注入故障。

## 1. 从风险到可证伪实验：稳态、对照与判决

### 1.1 四类活动并非同义词

| 活动 | 输入和操作 | 应产出的证据 |
|---|---|---|
| Fault Injection（故障注入） | 在选定调用/资源上改变响应、时延、容量等 | 故障是否命中、命中次数、实际强度 |
| Chaos Engineering（混沌工程） | 先定义业务稳态假设，再实施受控扰动、比较结果 | 假设在什么条件下成立或被推翻 |
| Disaster Recovery Drill（恢复演练） | 假设服务/数据/故障域损坏，从副本、备份、替代路径恢复 | 恢复耗时、恢复点、数据差异、切回能力 |
| Game Day（联合演练） | 加入真实值班角色、告警、权限、运行手册及业务决定 | 检测、决策、操作、沟通、交接各阶段能否完成 |

例：随机停止一个测试 Pod、看到 Deployment 补回副本，只完成了注入和部分控制器机制验证；若想证明结算不受影响，必须确认目标被实际流量命中、剩余实例容量、在途订单、重复付款和恢复。若已知单实例没有副本，无需冒生产风险证明它停止后服务失联；在隔离环境先修复再验证未知行为。Chaos 并不是用测试取代基本设计或正常单元测试。

### 1.2 定义 SLI/SLO，避免分母错误

SLI（Service Level Indicator）是观测指标，SLO（Service Level Objective）是目标。实验中的稳态是可测的业务输出，包含允许的降级，而非 CPU 图表水平。设虚构的 checkout 接口接受逻辑订单，每个订单有稳定 ID；推荐是可选依赖，付款是强正确性依赖。合同规定 1s 内返回正确已受理/已完成/明确可查询的待确认状态；不可无依据返回“付款成功”。另有不变量：一个 orderId 对应最多一次有效扣款、已确认提交不可无故消失。HTTP 200 不是正确性的充分条件。

| 同长度观察窗口 | 逻辑订单数 | 业务合格数 | 真实推荐尝试数 | 重复扣款 | 合格率 |
|---|---:|---:|---:|---:|---:|
| 注入前实验组 | 1,000 | 998 | 1,000 | 0 | 99.8% |
| 注入中实验组 | 1,000 | 970 | 1,600 | 0 | 97.0% |
| 注入中对照组 | 1,000 | 998 | 1,000 | 0 | 99.8% |

以上是教学输入而非测量值。假设：在推荐额外延迟 500ms 的条件下，本窗口核心合格率 ≥99.5%，不变量无违规。实验组 970/1000 = 97%，失败。差额 28 笔（相对基线）是观察到的额外不合格，不自动证明皆因注入。1,600 个尝试不是用户请求数；若 30 笔逻辑失败除以 1,600 得 1.875%，会把失败率错误稀释。即使失败订单全部最终补偿成功，也不能抹掉首次 1s 合同违约；反过来，合同允许的待确认不应一律算失败，但必须有实际的状态查询及后续收敛检查。

延迟分布也需声明口径。nearest-rank P99 定义为排序后第 ceil(0.99×n) 个值；20 个样本中它就是最大值，1,000 个样本中是第 990 个。1,000 个均小于 1s 只是该样本支持假设，不证明极少的异常不存在；低流量时列出样本数和单笔结果，不声称稳定长尾。失败请求须有明确延迟/失败计数策略，不能从分位数样本中静默丢弃超时；不同分片的 P99 不可直接取算术平均。实验 120s 通过亦不能等同整月 SLO 达标。

### 1.3 对照、故障确认和共享依赖

对照组（control）不施加该扰动，并尽量匹配并发、版本、请求种类与缓存命中率。实验组（treatment）只改变主变量。另看全局及共享组件，避免全站均值掩盖切片故障。例如总流量 100,000，实验切片 1,000 全失败，对照其余全部成功，全站仍是 99%，切片却是 0%。相反，实验组和对照都依赖同一数据库，实验产生大量重试把数据库连接耗尽，导致两边同时降低到 95%；这种对照受污染，不能把“两个组结果相同”当作无影响。需记录共享资源、对照独立性和基线漂移，必要时缩小冲击或采用独立测试资源。

实际实验时间线（假设）：

1. t=-120s 至 0s：合成订单流，基线监控和告警通道健康；确认推荐约 50ms 且有未命中缓存调用。
2. t=0：解析并锁定一个测试推荐实例，设置 500ms **应用响应延迟**，不同时发布代码。
3. t=1s：通过请求 trace 确认该目标实际收到调用且响应出现额外延时；注入器状态 Running 不够。
4. t=0–120s：按业务 ID 收集结果、尝试、活跃连接、在途、队列及对照；护栏独立运行。
5. t=120s 或提前停止：移除规则并核对；继续观测直到核心指标稳定、在途追平、数据对账通过。

如果缓存全部命中、注入未命中真实请求，实验**无效**；若检测到重复扣款，主假设立即失败且触发停止；若停止条件先触发但样本不足，记录中止及已确认事实，不能硬判通过。按新版本、客户请求比例、数据规模、拓扑和故障组合维护实验覆盖矩阵。真实事故期间如与实验无关的容量/监控异常，暂停实验、事件优先。

### 1.4 Blast Radius（爆炸半径）不等于目标数

假设有测试 namespace 中结算 C1–C4、推荐 R1–R3，另有真实环境同名推荐实例 Rprod，所有测试实例共享一个 20 连接的模拟依赖池。批准测试推荐 R2 的 UID u2，仅合成账号，不超过一个实例，持续 120s，过期清理上限 180s。若 R2 故障后重试仍走共享池，它可以占 20 个连接，波及 C1–C4；即使目标数=1 也不满足授权业务范围。若 R2 被重建成同名 UID u9，旧选择器重新匹配不能视为已批准的新目标。

真实控制器应先预览目标标识（环境/账号/区域、namespace、资源 UID/ARN），校验白名单、标签、所有者、目标数、流量和共享依赖；执行前重验身份；拒绝空匹配、超额、身份变化及越权。例：逻辑许可集合 {u2}，解析结果 {u2,u3} 即使只想随机挑一个也应拒绝（批准集合不匹配）；若预先批准 {u2,u3} 且允许 COUNT(1)，则二者中选一个，必须记录实际目标。不要允许持续动态匹配扩容出来的资源。身份校验能限制直接目标，仍需监控传播。

从本地函数/协议测试，到隔离集成环境，再到具真实版本、容量、拓扑的 staging；生产才可能覆盖部分真实依赖/负载，但是必须由资源所有者及业务另行批准，且只使用合成交易或低风险切片。本文不授权任何生产实验。不可恢复数据、真实扣款、跨租户共享控制面或缺少独立控制通道的场景，优先使用可丢弃副本；在实验前实测停止、恢复权限及备用通信通道。

## 2. 风险预算与停止机制：Abort、Kill Switch、TTL

### 2.1 计算停止上限，而非只写一个告警名

令 B=100（授权最多额外失败笔数）；最坏注入期间额外失败速率 r=20笔/s；已经观察到 F=20 笔，停止后在途可能再失败 I=20 笔。允许的检测+决策+传播+停生效时间：

剩余偿付空间 B-F-I=60 笔，故 L≤60/20=3s。若还未出现累计失败且无在途，理论上限才是 100/20=5s。假设采样最长 1s、聚合计算 0.5s、发送停止 0.5s、目标确认生效 1s，总计 3s，刚好没有安全裕量，应降低强度或提早停止；若告警最坏 60s，可能多出 1,200 笔，不能成为这次实验的主要保护。若 r 不确定，应使用速率上界或在请求接纳处实现硬限额，不用平均值假装最坏上界。对“零容忍重复付款”，发现首例已经超越不变量，必须尽量使用无真实副作用数据；停止只能限制扩散，不能保证零风险。

成功标准与 Abort（中止）不是一件事。例：主假设合格率 ≥99.5%，观测 1,000 笔中 7 笔不合格，假设已被推翻；安全预算还未耗尽，仍应主动结束而不是等待耗尽。停止侧观察 1) 累计失败上界 2) 实验组及对照的核心失败/延迟 3) 最老队列年龄 4) 业务不变量 5) 未授权影响 6) telemetry 心跳。监控数据缺失不是数值 0；约定心跳最大间隔 2s，超出则停止继续施压并验证目标局部状态。告警状态 UNKNOWN/INSUFFICIENT_DATA 不能默认为 OK。观察频率与停止通道容量必须在注入前自测。

### 2.2 控制器状态与并发、崩溃

~~~text
 PREPARED --身份/权限/监控/预算校验--> INJECTING
       |拒绝                               |
       v                                   |到期、护栏、人工停止、正常结束
   REJECTED                                v
                                      STOP_REQUESTED
                                           | 目标确认已移除
                                           v
                                       FAULT_REMOVED
                                           | 业务/数据/资源验证
                                           v
                                     RECOVERED 或 ESCALATED
~~~

Stop 请求要带 experiment_id 和当前目标身份；重复停止幂等，只清理自己添加的规则，不能清除另一个实验的网络策略。Kill Switch 是能够主动要求立即停止的入口：若注入网络切断目标服务所在网段，而停止控制也在同一网段，就不能假设可达。独立管理路径、目标端本地 TTL（Time To Live，到期自撤销）和外部 watchdog 是互补机制。TTL 必须在目标故障执行器上实际生效；只把到期时间写控制器内存且进程崩溃，不会清理遗留规则。对可撤销的注入使用租约、单调时钟、所有权 token；本地 TTL 到期也要读回目标确认。不可撤销的动作（进程被杀、已提交付款）只能重建或补偿，不是删注入规则就逆转。

下面是**可运行的安全状态机模型**，仅在本地内存中演示预算、身份、幂等停止与本地到期，不代表某产品控制器的分布式一致性。时间为手动推进的虚拟秒。

~~~python
def permit(resolved, allowed, limit):
    return bool(resolved) and resolved <= allowed and len(resolved) <= limit

assert permit({"u2"}, {"u2"}, 1)
assert not permit({"u2", "u3"}, {"u2"}, 1)
assert not permit({"u9"}, {"u2"}, 1)
assert not permit(set(), {"u2"}, 1)

def safe_latency(budget, failed, inflight, rate):
    return max(0, budget - failed - inflight) / rate

assert safe_latency(100, 20, 20, 20) == 3
assert safe_latency(100, 80, 20, 20) == 0

class LocalRule:
    def __init__(self, owner, expires):
        self.owner, self.expires, self.active = owner, expires, True
    def stop(self, owner):
        if owner == self.owner:
            self.active = False
        return not self.active
    def tick(self, now):
        if now >= self.expires:
            self.active = False

r = LocalRule("exp-A", 120)
assert not r.stop("exp-B")   # 非所有者不可清理
r.tick(119)
assert r.active
r.tick(120)                 # 模拟控制器失联、本地到期
assert not r.active
assert r.stop("exp-A") and r.stop("exp-A")
print("scope, budget, ownership, expiry: PASS")
~~~

在实际平台必须测试：本地执行器本身崩溃时规则是否仍存在，重启是否清理，管理路径是否随目标同时失效，时间偏移是否破坏 TTL；模型只验证状态及预算逻辑，未证明分布式实现。

### 2.3 AWS Fault Injection Service（FIS）配置语义（不执行）

FIS template 由 targets、actions、stopConditions 和 experiment role 等组成。以下为**不完整、不可直接提交的教学 JSON 片段**：假设两台可丢弃测试实例事先批准，实验只允许一台；动作、IAM 角色和实际测试资源仍须在隔离账号另行设计。

~~~json
{
  "targets": {
    "approvedTestInstances": {
      "resourceType": "aws:ec2:instance",
      "resourceArns": [
        "arn:aws:ec2:us-east-1:111122223333:instance/i-00000000000000001",
        "arn:aws:ec2:us-east-1:111122223333:instance/i-00000000000000002"
      ],
      "selectionMode": "COUNT(1)"
    }
  },
  "stopConditions": [
    {
      "source": "aws:cloudwatch:alarm",
      "value": "arn:aws:cloudwatch:us-east-1:111122223333:alarm:isolated-test-checkout-guard"
    }
  ]
}
~~~

FIS 用目标名将动作绑定到目标定义，COUNT(1) 是从符合定义的目标选一个，不保证是哪一个；ALL 则可覆盖两个。显式 ARN 避免同标签扩大目标，仍需验证账号/区域/实际业务路径；标签匹配多个条件时要求所有指定标签满足。角色承担动作所需 API 权限，须按资源类型与动作限制；实验操作员授权和 FIS 执行角色不是同一个概念。CloudWatch Alarm 达到触发状态时 FIS 停止实验，已停止的实验不能从原处续跑；具体动作中止后如何恢复（例如已停止实例、残留资源或数据）需依动作定义单独验证。FIS StopExperiment 是终止入口，而不是业务回滚 API；GetExperiment 可读状态，状态 stopping 不是已恢复。CloudWatch 采样和状态传播不是硬实时保证，缺测策略和独立本地停止仍必须评估。

**追问：** 若实验已到期、规则解除、熔断器还在 OPEN，是否已恢复？没有。FAULT_REMOVED 与 RECOVERED 之间可能需等待半开探测成功、池释放、恢复路由、消费积压追平和业务对账。若 Kill Switch 返回成功但目标上的规则仍在，要按未清理处置。权限不足时应停止试验计划、修权限并预演，不临时发全局管理员权限。

## 3. 注入点决定测试到的故障语义：延迟、丢响应与未知提交

### 3.1 延迟的三种位置与 Resource Exhaustion

客户端（caller）、注入点（fault point）、服务端（callee）及其存储是四个不同环节。应用代理增加响应延迟只覆盖经过代理的调用，可能发生在服务端已经完成工作之后；网络层单向分区（partition）可能使请求能到达、响应无法返回，也可能让握手或重传失败。DNS 失败可能只影响新建连接，不影响已有连接。固定每请求 +500ms 与每包 +500ms 不等价（多包、握手、重传的时序不同）。

设 checkout 的总 deadline = 1000ms，其其他步骤固定共 400ms（含付款与返回所需时间），正常推荐耗时 50ms。推荐接口调用超时 150ms，推荐仅提供可选展示，超时后允许无推荐完成结算。先不考虑实际调度抖动、排队；推荐在剩余 deadline 内最多尝试一次，客户端严格限制本地等待。

| 情形 | 推荐服务实际准备响应时刻（从调用起） | caller 结束等待 | 核心时长（理想） | 结果 |
|---|---:|---:|---:|---|
| 正常 | 50ms | 50ms | 450ms | 正常 |
| 响应额外 +500ms | 550ms | 150ms 超时 | 550ms | 无推荐 |
| 同故障，错误配置超时 800ms | 550ms | 550ms | 950ms | 未降级，余 50ms |
| 同 800ms，增加一次 100ms 排队 | 650ms（含排队） | 650ms | 1050ms 需求 | 截止前无法完成；若正确传播总 deadline 应提前终止 |
| 固定 150ms，超时重试 4 次（总 5 次，不退避） | 各 550ms | 最多累计 750ms | 1150ms 需求 | 超预算；实际须按剩余 deadline 限制 |

如果实际等待 150ms，但服务端继续处理 550ms，caller 超时**不等于请求被取消**。假设吞吐 100/s 均匀到达且无额外重试，稳定在途量（Little's Law 在稳态的近似）=吞吐×持有时间：正常约 5，注入后若工作资源实际占用 550ms 则约 55；20 个槽位不足。若延迟只在代理缓冲响应而服务端在 50ms 释放，服务端槽位仍约 5，代理/连接持有资源可能增至 55；要测具体持有时间而不是看到 caller 变慢就断言 server CPU 高。若把 checkout 核心与推荐放同一线程/连接池，拥塞会传播；独立 bulkhead（隔板，限制推荐在途）、短 deadline、明确拒绝/降级和受限重试保护核心。墙钟并发测量须结合池指标、队列及 trace，不能用上式当性能基准。相关保护机制的完整实现见同目录超时/重试及隔离主题，本章聚焦怎样验证这些保护。

本地时序模型（虚拟毫秒、固定输入、没有真正的 HTTP 请求）可验证预期，不依赖 sleep 的抖动：

~~~python
def checkout(delay_ms, timeout_ms, attempts=1, queue_ms=0,
             deadline_ms=1000, other_ms=400):
    remaining = deadline_ms - other_ms
    elapsed = 0
    for _ in range(attempts):
        if elapsed >= remaining:
            return ("fallback", deadline_ms)
        actual = 50 + delay_ms + queue_ms
        budget = min(timeout_ms, remaining - elapsed)
        elapsed += min(actual, budget)
        if actual <= budget:
            return ("normal", other_ms + elapsed)
    return ("fallback", other_ms + elapsed)

assert checkout(0, 150) == ("normal", 450)
assert checkout(500, 150) == ("fallback", 550)
assert checkout(500, 800) == ("normal", 950)
assert checkout(500, 800, queue_ms=100) == ("fallback", 1000)
assert checkout(500, 150, attempts=5) == ("fallback", 1000)
print("deadline model: PASS")
~~~

第四行模型用总 deadline 留出其他步骤 400ms，在第 600ms 停推荐、走 fallback，刚好 1s；实际不应卡满预算，应考虑调度、序列化和取消开销，预留 margin。真实系统还需测底层连接/工作是否释放；这个模型不模拟并发线程、取消、网络和熔断状态。

### 3.2 立即失败与提交后丢响应是不同的实验

以订单 O-7 支付 500 分为例。考察的不是 HTTP 状态码，而是**提交点（commit point）**相对丢包位置。

~~~text
Caller                   Payment/DB
  | -- O-7,key=K7,500 -->    |
  |                         | BEGIN, INSERT debit(K7,500)
  |                         | COMMIT
  |    X response lost      | 已扣款500
  | timeout                |
  | -- O-7,key=K7,500 -->    | 查 K7，返回原结果，不二次扣款
  | <-- result(K7,500) ---- |
~~~

| 扰动位置 | 首次服务端状态 | caller 看到 | 重试结果 |
|---|---|---|---|
| 请求未到达 | 无记录 | 超时 | 同 key 可首次执行 |
| 写入后、提交前异常回滚 | 无记录 | 超时/错误 | 同 key 可首次执行 |
| 提交成功、响应丢失 | 已有记录 | 超时 | 同 key 应返回原结果；新 key 可能造成第二次扣款 |
| 提交后服务进程退出，客户端连不上 | 已有记录（持久存储完好假设） | 连接失败/超时 | 重连后必须查询/幂等重试，不猜未执行 |

对上层 caller 三种超时可完全一样，不能凭超时推导未扣。幂等键 idempotency key 应与一次逻辑意图绑定，重试沿用，服务端将去重事实与本地业务副作用同事务提交，并验证相同 key 的请求内容一致（冲突不是成功）。多实例并发依靠存储唯一约束/原子操作处理竞争，而不是先在进程 Map 查询再插入。真实外部付款由另一系统承担，不能用本地唯一键声称原子覆盖外部调用：须利用支付方幂等接口/业务状态查询、对账和可恢复状态机；独立新意图才使用新 key。

以下本地 SQLite 实验实际执行事务和模拟异常；无真实资金、网络和外部资源。每次测试新建内存数据库；用同一 key 与新 key 对比，以及提交前异常回滚。显式 BEGIN/COMMIT 模式采用 isolation_level=None（Python 3.12.16 的 legacy transaction control），不是任何生产支付系统实现。

~~~python
import sqlite3

def db():
    conn = sqlite3.connect(":memory:", isolation_level=None)
    conn.execute("CREATE TABLE debit (key TEXT PRIMARY KEY, cents INT NOT NULL)")
    return conn

def debit(conn, key, cents, fault=None):
    conn.execute("BEGIN")
    try:
        # 唯一键去重，重试读取原始结果；模型无外部副作用
        conn.execute("INSERT INTO debit VALUES (?, ?) ON CONFLICT(key) DO NOTHING",
                     (key, cents))
        old = conn.execute("SELECT cents FROM debit WHERE key=?", (key,)).fetchone()[0]
        if old != cents:
            raise ValueError("same key, different intent")
        if fault == "before_commit":
            raise TimeoutError("before commit")
        conn.execute("COMMIT")
    except Exception:
        if conn.in_transaction:
            conn.execute("ROLLBACK")
        raise
    if fault == "after_commit":
        raise TimeoutError("client lost response after commit")
    return old

def loss(conn, key, fault):
    try:
        debit(conn, key, 500, fault)
    except TimeoutError:
        pass
    else:
        raise AssertionError("fault expected")

def totals(conn):
    return conn.execute("SELECT COUNT(*), COALESCE(SUM(cents),0) FROM debit").fetchone()

c = db()
loss(c, "K7", "after_commit")
assert totals(c) == (1, 500)
assert debit(c, "K7", 500) == 500
assert totals(c) == (1, 500)
try:
    debit(c, "K7", 600)
except ValueError:
    pass
else:
    raise AssertionError("different intent must not succeed")
assert totals(c) == (1, 500)
# 反例：同次逻辑付款错误地生成新 key
debit(c, "K8", 500)
assert totals(c) == (2, 1000)
c.close()

c = db()
loss(c, "K7", "before_commit")
assert totals(c) == (0, 0)
assert debit(c, "K7", 500) == 500
assert totals(c) == (1, 500)
c.close()
print("commit/rollback, retry identity, conflicting intent: PASS")
~~~

这个实验只证明单连接 SQLite 本地事务的选择和确定性模拟所示结果，不验证多线程争抢、磁盘持久性、主从切换和真实 payment API。扩展实验的断言应是同 orderId 的实际付款记录数量与金额（加外部账单对账），不只是请求返回次数。故障解除后依旧未知的订单应保持待确认、查询原 key；不能用 fallback 伪造成功或绕过授权。与“直接返回 500”相比，只有在业务提交点后丢失响应才能覆盖这种未知提交窗口。

## 4. 选择故障层级：故障域、消息、容量和低频依赖

### 4.1 Pod、节点、AZ：区分局部进程死亡和共同失效域

虚构 6 个 checkout 实例，AZ-A/B/C 各 2，单实例经测试的可持续容量假设 100 req/s，基线 450 req/s 均匀负载（此容量是题设，非实测）。设故障后可及时摘除失效端点但还不能扩容，每实例同质、负载均衡理想。

| 故障 | 剩余实例 | 容量 | 剩余实例平均需求 | 可能结果 |
|---|---:|---:|---:|---|
| 1 Pod 死亡 | 5 | 500/s | 90/s | 具余量50/s；在途可能失败 |
| 1 节点同时跑2个实例，失联 | 4 | 400/s | 112.5/s | 每秒缺50容量 |
| AZ-A 整体失效 | 4 | 400/s | 112.5/s | 同样容量不足，且可能有跨域依赖 |
| 基线改 350/s、AZ-A 失效 | 4 | 400/s | 87.5/s | 仅计算层有余量 |

若缺 50/s 且没有拒绝/降载，20s 就可能积压 1,000 请求；队列有限则提早拒绝，长等待又可能使 deadline 失效而造成无用工作。若剩余容量 400/s，安全要求故障后不超过 80% 利用，则正常受理最多 320/s，或预先提高故障域冗余；不能假设自动扩容会在瞬间补齐。若按每区 3 实例部署（共 9）失去一区后 6×100=600/s，450/600=75%，但成本增加且存储、入口容量和仲裁仍需验证。

正常滚动删除有 readiness 摘流、drain、宽限时间，进程突然终止可能来不及完成在途事务；应该分别测试。节点失联可能连带本机 sidecar、监控、卷挂载，控制面需要发现并重新调度。若只是模拟 AZ 不可用而抽掉应用实例，却数据库主节点、DNS、跨域网络都正常，结论只限于应用层容量。若共享 DB 写入需要 3 副本中的多数（2），失去 1 副本可能继续提交，失去 2 副本则不能正常写；取决于实际产品仲裁与配置。详细部署和故障域架构在后续灾备主题，本节不把单 Pod 试验扩展成完整 AZ 容灾证明。

### 4.2 Kafka Lag、Broker Loss 与 Offset：故障解除后还要追赶

Kafka partition 有有序 offset；consumer position 是下一条要交付的位置，而 group committed offset 是恢复时读取起点。以 Kafka Java Consumer 4.0 API 为例，poll 推进 position，commitSync/commitAsync 提交组进度。用一条 partition（无压缩、事务空洞，仅假设连续 offset）推演：

- 开始 committed=100，poll 收到 offset 100–104，position=105。
- 业务写入到 102 后进程异常。若 committed 仍是 100，恢复从 100 重放，100–102 可能重复（应依稳定事件 ID 去重），103–104 待处理。
- 若程序在业务完成前就提交了 105，恢复从 105，103–104 可能没有业务副作用却被跳过；这是业务处理丢失，不是 broker 一定丢数据。
- 若处理完 104 后成功提交 105，恢复从 105。处理与 offset 提交间仍有崩溃窗口，至少一次处理的常见重复需对账。不能把 position 105 当成业务已完成 104 的证明。

Lag 可用 log-end offset 与 group committed offset 差近似观察尚未确认范围，但 Kafka offset 可能不连续（压缩、事务等），read_committed 的可见终点也受 Last Stable Offset 限制；差值不一定等于实际消息数。必须同时看最老业务待处理年龄、分区倾斜和真实完成速率。

假设持续有 1,000 条/s 到来，消费者完全停止 30s，新增 30,000 条。恢复后业务完成并确认能力 1,500/s，且初始旧积压为 0、输入稳定、下游不成为新瓶颈：

~~~text
lag(t) = max(0, 30000 + (1000-1500)*t)
t=0:30000  t=20:20000  t=40:10000  t=60:0
~~~

理想 60s 追平；若用 30000/1500=20s，漏算新流量。若恢复容量降到 1000/s，永远追不掉旧堆积；若升到 2000/s，理想 30s，但需下游能承受该速率。若最热 partition 已积压 6,000 且单分区上当前消费者只比输入多 100/s，则该 partition 自己需 60s，即使全局净速率足够也不能假设平均追平。选择限入、增加分区并行能力、临时安全提高消费速率或降载需看分区与下游限制；避免恢复风暴。

~~~python
def backlog(initial, arrival, completed, seconds):
    return max(0, initial + (arrival-completed)*seconds)

assert [backlog(30000, 1000, 1500, t) for t in (0,20,40,60)] == [30000,20000,10000,0]
assert backlog(30000, 1000, 1000, 600) == 30000
assert backlog(30000, 1000, 2000, 30) == 0
assert backlog(6000, 500, 600, 60) == 0
print("backlog model: PASS")
~~~

暂停消费实验主要验证积压、重平衡、重放、下游饱和和恢复；Broker Loss 则须核对实际 replication factor、同步副本集合（in-sync replicas, ISR）、producer acks 和 min.insync.replicas。假设 RF=3，ISR=3，acks=all，min.insync.replicas=2；失去 1 个同步副本可能在剩余健康 leader/ISR=2 条件下继续确认；ISR 降至 1 时配置要求不足，正常生产者写入会失败/重试，不是仍能无条件确认。acks=1 只等待 leader 接受，不保证已经复制到足够副本；leader 故障后重选能否保留已确认消息取决于复制进度与选举配置。不要破坏真实权威日志验证这一点：先在隔离可丢弃主题验证 producer 结果、重选、已确认 ID 集合、消费提交、业务对账、重复/丢失。若测试仅暂停消费者，不能对 broker 容灾作结论。

### 4.3 资源、证书、DNS、Control Plane：区分症状与注入方式

| 故障及隔离方式 | 精确的场景及观察 | 条件变化与工程解释 |
|---|---|---|
| Disk Full（使用专用测试卷/配额，不填宿主机盘） | 空间 100MiB，已用 95MiB，事务需增写 10MiB；应用需观察写失败、事务 rollback 或消息未确认，不能把未持久化当提交成功。 | 若日志与业务数据共享卷，日志也可能失败，告警与证据须独立；只是返回 mock ENOSPC 不测试存储真实回收。清理后仍检查读写恢复、积压、临时数据。 |
| CPU 饱和（受控独立容器） | 已有每秒 80 CPU 工作单位，能力 100；注入额外 40，需求 120，理想每秒缺 20 单位。看节流、队列、deadline，不能只看 CPU 总均值。 | 若 cgroup 限额让 Pod 独享 100 单位，影响可能局限；若共享 worker/节点，其他服务可能被抢占。移除负载后必须确认进程停止、等待队列消化。 |
| Memory pressure（受限测试进程） | 512MiB 上限，正常工作集 400MiB，新一批缓存需 200MiB；若无回收会越界，可能 OOM Kill，来不及执行关闭钩子。 | 若内存可回收如缓存共 200MiB，可能仅 GC/回收变慢；不能保证每次都被杀。检查重启原因、在途和幂等恢复，不只观察 Pod Ready。 |
| 凭据/证书轮换 | 测试证书 C1 于 t=60s 到期，新证书 C2 于 t=30s 加载；验证 t=40、t=61 建立新 TLS 连接和重连，记录实际选用证书、验证链及拒绝。 | 已建连接通常不会因证书过期就立即执行新握手验证；连接池可掩盖问题。若程序仅启动时读文件，C2 已写入磁盘但进程仍使用 C1。应在测试身份上模拟，不调整共享时钟、不暴露密钥。 |
| DNS（测试解析器/域名） | 假设 DNS 正缓存 TTL=30s、t=0缓存旧地址 A、t=10 解析器不可用。t=20 使用缓存可能正常；t=31 冷解析可能失败。 | 不假设所有客户端严格遵循 DNS TTL：应用/JVM、OS、代理与负缓存策略可能不同。已有连接继续用 A 不涉及解析；同时测试新连接、失效缓存和重连，不把旧连接成功当全路径健康。 |
| Control Plane（管理面） | 假设运行中 3 副本可由现有路由持续服务，控制面暂不可用；一实例崩溃后，扩容/调度不可完成，可用容量从300/s变200/s。 | 若现有数据面也依赖该 API 每次求值，则会立刻受影响；不能把管理面/数据面完全独立当公理。若清理实验也依赖控制面，必须预先提供独立出口或本地 TTL。 |

上述资源注入均为推演，未运行真实容器/平台实验。具体 cgroup、卷、DNS 缓存和 TLS 行为依实际版本/配置验证。每类试验单独挑主假设，逐渐组合；避免同时更改多个变量后无法定位因果。所有清理动作应包括负载进程、临时磁盘数据、代理规则、测试身份/连接，并检查遗留容量与额外资源占用。 

## 5. 一份完整实验卡：从启动批准到业务后置条件

下面把前文机制合成实验设计。数值为**虚构配置及示例结果，不是实测成绩**。卡片不是任何产品的可部署 Schema；不包含实际资源访问、注入命令或凭据。先在隔离 staging 以合成订单执行。

~~~yaml
experiment_id: checkout-rec-delay-v1
environment: isolated-staging
owner: test-reliability-oncall
scope:
  approved_uids: [u2]
  max_instances: 1
  traffic: synthetic-checkout-only
  max_arrival_per_second: 10
  exclude: [real-payment, shared-prod-db, other-tenants]
fault:
  type: application-response-delay
  added_ms: 500
  duration_s: 120
  local_expiry_s: 180
baseline_s: 120
hypothesis:
  core_deadline_ms: 1000
  logical_order_good_ratio_min: 0.995
  duplicate_payment_count_max: 0
  recommendation_fallback: allowed
  sample_min: 1000
abort:
  extra_failure_budget: 100
  stop_before_cumulative_failure: 20
  inflight_failure_allowance: 20
  worst_extra_failures_per_s: 20
  max_detection_to_stop_s: 2
  telemetry_heartbeat_max_gap_s: 0.5
  stop_immediately_on_invariant_violation: true
  stop_if_impact_outside_scope: true
recovery:
  core_good_ratio_min: 0.995
  stable_windows: 2
  window_s: 60
  no_unknown_orders_at_end: true
  reconcile_payments_and_orders: true
  verify_target_rule_removed: true
  verify_inflight_and_backlog_at_baseline: true
  escalate_if_not_converged_after_stop_s: 300
~~~

最大 10 个逻辑请求/s，但可能有在途完成突发或误影响传播，因此保守预算采用额外失败上界 20/s；实际若无法证明此界限，应缩小范围或拒绝运行。最大延迟 2s（比第2节理论 3s 少1s）时按 F=20、I=20 计算最坏 80 笔，仍留 20 笔余量。心跳缺失允许间隔设0.5s；例如最坏0.5s 发现心跳异常、0.5s 决策/传播、1s 停止生效，总计2s。心跳采集本身和调度抖动也必须包含在这些最坏值内，不能把2s检测窗口另加到2s传播预算；实际实施必须在 staging 证明完整最坏时延，否则不可启动。样本 min=1000，10/s×120s 最多 1200 笔；提前停止可能样本不足，不能硬判通过。若无法达到这个流量，调整样本和假设并重新批准，不改变判定以便实验通过。

### 5.1 Detection、Degradation、Recovery 三阶段的证据

| 阶段 | 记录的对象 | 假设输出 A | 反例 B |
|---|---|---|---|
| Detection（检测） | trace 命中 u2、注入状态、实际延迟、有效告警到达及人确认 | 目标调用由50ms变550ms；推荐超时指标增加，告警到正确值班 | 注入器 Running 而目标未收到请求；或告警无人接收 |
| Degradation（降级） | 订单 ID、业务结果、响应耗时、付款结果、推荐 fallback、真实尝试、活跃槽位/队列 | 1200笔中1198符合1s合同，0重复，推荐失败时合规 fallback，核心连接有余量 | 1198笔 HTTP 200 但其中一笔错误付款；或 core 仍成功但共享池占满且积压持续增长 |
| Recovery（恢复） | 独立检查规则解除、熔断状态、连接释放、在途和 lag、主写入权、数据对账 | 规则清除、无残留注入、两连续60s窗口符合 SLI，业务ID对账无差异且回到基线 | 停命令成功但规则残留；或健康探针成功、消费还积压30,000条；未知付款未核实 |

A 的合格率 1198/1200≈99.83%，仅在安全前置及全部后置验证满足时支持实验假设。B 的情况按证据分别判定主假设被推翻、无效或中止。核心指标一度恢复后又恶化（例如半开探测成功却突然放量，再耗尽池），稳定窗口必须重新计数。需要同时监测真实 dependency attempts、worker occupied、fallback rate、order outcome、duplicate count；只看“有 Circuit Breaker”无法证明保护成功。若实验的安全上限到期而恢复仍失败，转入事件处置，不能任意延长注入。

### 5.2 Game Day 联合演练：验证人、权限和决策路径

设另一个隔离恢复演练的业务恢复目标：RTO 4min（定义为核心结算可受理且持续两个 30s 窗口满足 SLI），RPO 30s（已确认数据最远允许丢失的时间范围，关键付款不得丢失或重复），完整对账目标 6min。演练前登记目标、业务方批准影响范围、模拟供应商、独立通信/停止，明确停止者有实操权限。演练人员依真实 on-call 角色使用对应测试权限，而不是由 Runbook 作者用管理员代办。

| 相对开始时点（虚构） | 角色与操作 | 要保存的证据/失败分支 |
|---|---|---|
| 0s | 注入者执行已批准的测试故障，记录真正开始时间 | 目标UID、规则ID、请求 trace、时钟同步状态 |
| 20s | 告警到值班渠道 | 业务异常监控产生有效信号，不是预先通知或注入日志 |
| 45s | 值班确认并召集事件指挥 | 告警 routing、通知接收/确认时间；若未接收，备用呼叫实际能否送达 |
| 60s | 安全观察员发现故障域跨越计划，提出中止；业务决定暂停新增高风险操作 | 记录 decision 与审批人，错误条件立即停止；无需等待供应商 |
| 90s | 执行器确认故障移除 | 停止已完成的目标读回，若不可达走备用控制通道、本地TTL与事件升级 |
| 120s | 值班按手册确认唯一 active writer、转接备用路由、查询业务ID | 若403，走预批准紧急访问与审计；若旧主仍写，禁止双主写入，先完成 fencing |
| 180s | SLI满足两个30s稳定窗口 | 核心业务终点证据，不只是实例 Ready |
| 300s | 积压与数据对账完成 | 未解释遗漏/重复为0，清理完毕；否则升级事件、保留风险 |
| 事后 | Owner、业务、值班、平台共同复盘 | 报告缺口、修复期限、重复试验条件和下次审批 |

这里每项动作与角色都要能追溯：执行人不能未经批准扩大目标；安全观察员可以发出停止要求，不需等待实验成功；业务角色决定只读或暂停受理；若真实供应商参与前须事先协调，本例仅模拟 vendor escalation（如发现测试数据库切换失败，记录何时调用测试支持入口、回执是否到达、替代路径，避免把供应商响应时间凭空当实测）。Runbook 要写明前置状态、精确资源、确认目标、预期输出、操作失败分支、恢复与回退；演练作者提示时记录提示，要求新值班以后独立重演。可提前通知安全窗口，检测时点不宜直接提前告诉受测值班；如果已知场景和时间，报告其对检测成绩的偏差。不能屏蔽所有真实告警；出现真实事故立即停止实验，转正式事件管理。

## 6. MTTD、MTTR、RTO/RPO：计算、恢复与对账

### 6.1 单次耗时和目标不同

MTTD（Mean Time To Detect）是多次可比事件的平均检测耗时；MTTR 常被解释为 Mean Time To Recover、Repair 或 Resolve，必须声明是从故障起到核心恢复、完整修复还是关闭事件。按 5.2 时间线，本次从有效扰动到检测 20s，从检测到确认 25s，从起点到核心业务恢复 180s=3min，完整收敛 300s=5min。故障源在90s清除，从解除到核心恢复仍90s；不能把恢复只计解除之后的耗时。相比 RTO 4min，核心终点 180≤240，达标；相比完整收敛 6min，300≤360，达标，数据目标仍要单独验证。若三个可比实验从故障到检测分别 20/30/10s，则样本 MTTD=20s；若三次核心恢复 180/240/120s，则按上述口径 MTTR=180s。单个事件不是平均；若每场严重程度不同或故障没有检测到，应报告样本和相应统计缺失/删失，防止幸存者偏差。

RTO（Recovery Time Objective）定义从扰动导致业务不可用起至可接受恢复状态的目标时长；RPO（Recovery Point Objective）定义可接受的恢复点距离故障点的时间范围，二者是目标而不是实测值。RPO 30s 不意味着所有 30s 内数据都允许丢弃；例如财务不变量可能明确要求 RPO=0 或可重放/对账无丢，按业务定义的最严格条件验收。

### 6.2 如何实际核验恢复点，而不是看数据库 Ready

示例：隔离 ledger 按序确认 5 条订单，t=0 时故障，故障前时点如下（秒）。假设备份/复制进度可证明截至 -12s 的一致前缀已持久恢复：

| id | 已确认提交时刻 | 金额 | 恢复结果 |
|---|---:|---:|---|
| O1 | -45 | 500 | 有 |
| O2 | -30 | 600 | 有 |
| O3 | -12 | 700 | 有 |
| O4 | -8 | 800 | 无 |
| O5 | -2 | 900 | 无 |

可证明的恢复点 -12s，时间差 12s，若普通订单允许 RPO 30s 则时间目标可满足，但已确认缺失两个 ID、合计1700分，不可称零数据损失。若付款关键账本要求缺失=0，即使时间 RPO 达标也失败。若 O5 存在但 O2 丢失，不能凭最大 ID 或最新时间就断言恢复点 -2s；一致前缀破损，-30s 的缺口需单独解释。外部付款已扣而本库无 O4 属未知状态，不能直接重新下发新 key；查询付款方原幂等业务 ID，确认后补写或按明确补偿流程处理。如果恢复后旧主仍写 O5，则可能产生分叉，必须先验证单写所有权（例如版本/epoch fencing：存储拒绝过期 writer 的写入）再导入重放数据。

可运行的本地集合对账模型如下。真实系统应从权威确认日志/事件与恢复库分别取一致 cut，核验金额、状态、租户和重复 ID；不是把两个来自同一损坏库的副本互相比对。

~~~python
from collections import Counter

expected = {"O1": 500, "O2": 600, "O3": 700, "O4": 800, "O5": 900}
restored = [("O1",500), ("O2",600), ("O3",700)]
def reconcile(expected, rows):
    counts = Counter(k for k, _ in rows)
    actual = set(counts)
    missing = set(expected) - actual
    unexpected = actual - set(expected)
    duplicates = {k for k, count in counts.items() if count > 1}
    wrong = {k for k, amount in rows if k in expected and amount != expected[k]}
    return missing, unexpected, duplicates, wrong

assert reconcile(expected, restored) == ({"O4","O5"}, set(), set(), set())
assert sum(expected[k] for k in reconcile(expected, restored)[0]) == 1700
bad = [("O1",500), ("O1",501), ("O3",700), ("O5",900), ("X",1)]
assert reconcile(expected, bad) == ({"O2","O4"}, {"X"}, {"O1"}, {"O1"})
assert reconcile(expected, list(expected.items())) == (set(), set(), set(), set())
print("reconciliation model: PASS")
~~~

只有定义证据生成方式且目标真实命中，才能解释 RPO 值；只读取最高 offset、最新主库记录时间或“服务 Ready”都不足够。灾备架构、备份方式、切回策略进一步见 [下一章 多可用区、多区域与灾难恢复架构](05-多可用区、多区域与灾难恢复架构.md)。

### 6.3 实验报告：判决、复测和证据保留

把安全状态与主假设分列（例如主假设已被推翻，同时实验被中止），避免护栏提前结束后掩盖发现。通过只在明示的样本/故障域/强度和所有后置条件范围内成立；注入不生效、样本不足、对照被污染、监测失联无法得出主结论时标无效/不可判定。不通过是证据，不是考核个人失败。若停止成功却数据尚未对账，仍处于恢复阶段。

一张具体虚构缺口记录：

| 字段 | 例 |
|---|---|
| 基线与复现 | checkout v1，推荐响应额外500ms；150ms×5次重试、无剩余deadline限制；模型显示需求1150ms，实地待验证 |
| 影响与证据 | 逻辑订单超时，可能仍有服务端工作；使用 trace 核对4/5次尝试的真实进入、退出及资源占用 |
| Owner/时限 | checkout 负责人与平台池负责人；示例期限下一发布前 |
| 方案 | 推荐一次尝试、限制等待150ms、独立池容量及 fallback；保持原付款 idempotency key |
| 验收 | 相同测试切片、版本变化仅修复项、等量输入、确认延迟命中；合格率≥99.5%、无重复、无池持续增长、全局护栏不破，恢复对账通过 |
| 状态 | IMPLEMENTED 仅表示配置已变；观察和复测通过才 VERIFIED，未复测不得关闭。延期由指定业务风险接受者登记到期复查。 |

实验报告还要记录实验 ID、操作者/批准范围、版本与配置 hash、目标解析快照、流量/缓存/依赖、前中后窗口、真实故障生效证据、时间线、停止原因/时间、所有权与数据对账、未覆盖范围、资源清理和实际费用影响（如有）。对不必要的敏感数据做删减，安全保存证据引用，而非保存真实支付凭据或完整个人资料。重复自动化仅在范围和护栏批准后使用，版本、资源身份、权限、监控或底层动作改变时重新 preflight；按风险复测，不为了频率制造事故。真实事故优先。无 owner 的“学到了经验”不会关闭已知缺口。

## 7. 面试练习：连续追问（非公司官方题）

**题 1（基础+机制）：为什么删一个 Pod 并看到 Ready 恢复不足以称为 Chaos 工程？**

答案：删除是注入手段，Ready 只是路由/实例信号。假设要定义业务行为（例：终端订单 1s 合同、0 次重复扣款），控制目标和真实命中，收集实验/对照/全站结果，并独立验证清理和状态收敛。只删 Pod 无法覆盖部分成功、节点共同故障域、外部依赖超时和恢复流程。

- 追问：实验切片 1%，全站 99%，是否说明影响不大？不一定；该切片可能 100% 失败，且共享数据库可能传播给其他切片。分别量化各组及最坏间接影响。
- 再追问：两组同为95% 是否支持假设？如果共享资源受损，两组已不独立；检查资源池/trace、基线变化和故障命中，不能以对照相等判通过。

**题 2（参数推演）：预算100笔、已失败20、在途20、最坏额外20/s，采样到停生效共4s，可批准吗？**

答案：最多 20+20+80=120，超过100。最多只允许3s且无安全余量，应减强度或预先限流、降低检测传播时间。方案通过还需实际验证停止、流量上界和权限。

- 追问：FIS CloudWatch Alarm 触发停止之后，是否已回到稳态？没有。Alarm 是触发机制；实验可能 stopping，已发生的业务动作不可逆，规则、路由、资源、积压与数据仍需检查。
- 再追问：观测失联还能保持注入直到 TTL 吗？不能在无法量化风险时继续主动注入，应独立发出停止、靠本地 TTL 限制持续时间并核对，且 TTL 不能替代预算和业务不变量。

**题 3（超时和部分成功）：第一次 payment O7 在 COMMIT 后响应丢失，caller超时，数据库一笔500分。新 key K8 重试会怎样？应如何修？**

答案：超时不证明未执行，K8 与原 K7 不同，唯一约束不阻止再次执行，总额可能1000分。沿用 K7，原子记录幂等键与业务副作用，校验同 key 内容，重复请求返回原结果；外部支付用支付端幂等、状态查询和对账。若故障在提交之前且回滚，原 key 重试会首次产生记录。

- 追问：仅加 retry 3 次能保证成功吗？不能，可能放大拥塞或重复副作用；推荐 +500ms、150ms×5次已超 1s deadline，把剩余预算传下去、非关键调用降级，验证真实占用是否释放。
- 再追问：每次 timeout 都取消底层工作吗？不保证；取决于协议、库和服务端取消机制。注入响应延迟与执行延迟持有资源的位置不同，需用 trace 和池指标证实。

**题 4（故障域选型）：6实例，三区各2，100/s每实例，450/s负载。失去一个实例通过，能推断失去一个AZ也通过吗？**

答案：单实例后500/s，90/s平均需求；失一区400/s，不足50/s，20s潜在积压1000。可预留三区各3实例，失一区剩600/s，负载75%；或业务批准降载到320/s（故障后400/s的80%）。容量计算只覆盖应用层，仍要测试跨区依赖、存储和仲裁。
- 追问：正常删除 Pod 与进程突发死亡有何差异？正常有机会摘流、drain；突发会使在途请求未知，必须用幂等/重试恢复。Node故障还可能同时影响多个Pod及卷。
- 再追问：测试区容量350/s够不够？如果保持实际450/s输入当然不够。降低测试流量可以证明小负载下的机制，但不能外推生产容量。

**题 5（消息推演）：committed=100，poll至104，业务提交100–102后崩溃；如果已提交105？如果仍100？**

答案：提交105时恢复跳过103–104，业务可能缺失；保持100时恢复重放100–104，100–102重复风险，需幂等。若 Lag=30000、入1000/s、出1500/s，净500/s，理想60s追平；不能以 consumer 重启 Ready 或 position 前进代表数据收敛。
- 追问：RF=3，ISR剩1，acks=all,min.insync.replicas=2 时是否仍成功确认？在该条件不满足最低同步副本，写入失败，客户端可能重试；这体现耐久性与可写性的取舍。另一场仅暂停消费者的试验不覆盖该窗口。

**题 6（恢复与组织）：告警20s、确认45s、停止90s、核心恢复180s、对账300s，若RTO=240s且恢复数据缺 O4/O5，如何报告？**

答案：实际检测20s、人工确认延迟25s、核心恢复180s、完整300s；核心RTO达标。数据恢复点 -12s 则距故障12s，缺2笔1700分；即使普通RPO30s允许尾部损失，财务零丢规则不满足。不能将核心RTO、RPO、数据一致性混同。单次数据非 MTTD/MTTR 平均。必须安全停止旧主写入、按原业务ID查询外部付款并对账。
- 追问：Game Day 作者指导新人得到结果，能证明新值班独立恢复吗？不能，记录介入步骤，把隐藏知识变为可判断的 Runbook 和权限流程，再由目标角色独立复演。未复测缺口不能宣称关闭。

## 8. 扫雷自测（逐题答案与理由）

1. **定义**：注入器显示 Running 即可证明延迟假设通过？**否。** 若缓存或路由旁路了目标，需 trace 确认真实扰动；无命中是无效。
2. **数据**：1,000订单失败30，推荐尝试1,600，失败率为30/1600？**否。** 按逻辑订单分母30/1000=3%；包括重试的尝试只能单独衡量依赖压力。
3. **范围**：允许 u2，查询得 u2/u3，COUNT(1) 是否足够？**否。** u3 不在允许集合，随机可能选中；目标数量与身份分别校验。
4. **预算**：预算100、F=20、I=20、r=20/s，1分钟告警够吗？**否。** 最大3s，60s单窗口已可超1200额外失败；须限制强度并验证更快护栏。
5. **恢复**：控制器内存保存 TTL、控制器崩溃，规则一定删除？**否。** TTL 必须由仍可执行清理的目标端机制保障；人工 stop 通道也要独立，实际检查残留。
6. **延迟**：caller 150ms 返回便意味着550ms下游工作释放？**否。** 响应等待、服务端资源与代理缓冲可独立；测持有时间和取消效果。
7. **数据**：COMMIT后丢响应与立即500相同？**否。** 前者结果未知，重试新 key 产生二次业务副作用；必须另测。
8. **消息**：lag30000,入1000/s,出1000/s，30s能清？**否。** 净处理0，无法追平。提高至2000/s才理想30s，且下游需支持。
9. **DNS/证书**：已有长连接仍能发请求就说明轮换完成？**否。** 测试冷解析、新建 TLS 握手和断线重连，并确认实际选用材料。
10. **指标**：从检测时起到核心恢复160s就能报 RTO 实际160s？**否。** 按本章从故障起算是180s；另列检测到核心恢复160s。MTTD/MTTR需多样本平均。
11. **对账**：看到 O5 为最大ID，能证明 O1–O4 均存在？**否。** 比较完整已确认集合、数量、金额、重复及一致前缀；旧主写入也须 fencing。
12. **改进**：变更了 timeout 配置且无复测，能关闭 Gap？**否。** 记录 IMPLEMENTED；同等条件实际验证假设、资源与恢复才 VERIFIED。

### 速记

- 先风险与可证伪业务稳态，再注入；逻辑订单与调用次数分开；对照会受共享依赖污染。
- 影响预算=B-F-I，按最坏速率换算可用停止时间；目标身份、数量、流量、时长和传播都要受控。
- Abort、Kill Switch、目标本地到期、故障移除、业务恢复是不同阶段。异常时优先安全、真实事件优先。
- 检查故障在提交之前还是之后、是否持有资源、突发与排空区别；测试业务正确性而不只可达。
- 追赶时间=积压/(出-入)，净速率≤0追不平；Kafka恢复位点不等于已完成业务。
- RTO/RPO分别量化；核对权威已确认数据与恢复集合，确保没有旧所有者和无法解释的副作用。
- Game Day 要测试权限、告警、手册、业务和沟通；未验证的 Gap 保留复测任务。

## 9. 验证记录、边界及一手来源

**实际本地验证：** 2026-12-31，Python 3.12.16，标准库，无外部网络与真实资源注入。第2节范围/预算/所有权/TTL模型、第3节 deadline 模型与 SQLite 唯一键/提交/回滚实验、第4节 backlog 模型、第6节对账集合模型的全部 assert 已通过。执行输出依序为：

~~~text
scope, budget, ownership, expiry: PASS
deadline model: PASS
commit/rollback, retry identity, conflicting intent: PASS
backlog model: PASS
reconciliation model: PASS
~~~

复现方式：把任一独立 Python 代码块保存为本地 .py，运行 python3 文件名即可。不需外部依赖；SQLite 实验使用内存数据库。上面的虚拟时钟与集合模型只是机制推导检查，不是性能、实际分布式故障、CloudWatch 告警延迟、Pod、Broker、TLS、DNS 或控制面实验。AWS FIS JSON 仅配置片段、实验卡 YAML 仅文字模型，均未提交或在真实环境执行。所有外部平台测量、版本配置和容量测试须在另行授权的隔离环境进行。

参考供复核，正文已说明上述行为；AWS 文档为持续更新的服务说明（2026-12-31 核验），并非其他平台保证。

- [Principles of Chaos Engineering](https://principlesofchaos.org/)：稳态假设、可反证实验、真实类型扰动和最小爆炸半径。
- [AWS FIS stop conditions](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html)、[targets](https://docs.aws.amazon.com/fis/latest/userguide/targets.html)、[template components](https://docs.aws.amazon.com/fis/latest/userguide/experiment-templates.html)：核验停止条件结构、目标选择和实验组成。
- [FIS StopExperiment](https://docs.aws.amazon.com/fis/latest/APIReference/API_StopExperiment.html)、[GetExperiment](https://docs.aws.amazon.com/fis/latest/APIReference/API_GetExperiment.html)：终止和状态读取接口。
- [AWS Well-Architected REL12-BP05：Conduct game days regularly](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_game_days_resiliency.html)：与值班、业务角色一起验证响应流程和反馈修复。
- [Kafka 4.0 KafkaConsumer API](https://kafka.apache.org/40/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)、[broker配置](https://kafka.apache.org/40/configuration/broker-configs/)、[producer配置](https://kafka.apache.org/40/configuration/producer-configs/)：position、commit、ISR、acks 与 min.insync.replicas 行为；其他版本/特殊选举特性须核对实际配置。
- [Python 3.12 sqlite3 文档](https://docs.python.org/3.12/library/sqlite3.html)：显式事务、isolation_level、in_transaction 和异常处理边界。
- 相邻保护机制：[Timeout、Retry、Circuit Breaker 与 Bulkhead](01-Timeout、Retry、Circuit-Breaker与Bulkhead.md)、[Rate Limiting、Load Shedding 与 Backpressure](02-Rate-Limiting、Load-Shedding与Backpressure.md)、[健康检查、优雅启动、优雅关闭与滚动发布](03-健康检查、优雅启动、优雅关闭与滚动发布.md)。
