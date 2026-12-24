# 04. Redis 缓存模式、缓存穿透、击穿与雪崩

> 目标：能从业务允许的陈旧程度、流量与数据库容量推导缓存方案，解释正常命中、未命中重建和 Redis 整体不可用三条路径，避免把缓存变成数据库事故放大器。
>
> 适用范围：以数据库为权威数据源、Redis 保存可丢弃副本的 Java 后端。命令例子采用 Redis 7.x 常用能力，不依赖新版本专属解锁命令；官方 latest 文档用于核验通用语义，不表示所有模块、托管产品和客户端能力相同。Bloom Filter 是否由模块提供须核对实际部署。全部容量数字与案例为教学假设。

## 一、先确定缓存能省多少工作、允许返回多久的旧值

### 1.1 一个具体的读路径和容量模型

本章固定场景：租户7的商品42，数据库表 product(tenant_id,id,name,price_minor,version)，主键为(tenant_id,id)，初始行 (7,42,"Cup",1000,7)。每次受保护变化递增 version。数据库是 Source of Truth（权威数据源），Redis 只保存可重建副本。price_minor=1000 表示最小货币单位的整数，浏览可以显示短暂旧价格，交易确认必须根据数据库重新定价；不能根据缓存余额、库存或权限直接作不可逆决定。

假设每秒10000个读请求，每个请求只读一个缓存键；命中率95%，无重试/预热/后台加载时：

- 命中9500次/s，理想 miss 500次/s；无合并时每一个 miss 实际查库一次。
- 数据库给该业务的安全回源预算800次/s，平时还余300次/s；Redis全不可用则候选回源10000次/s，是预算12.5倍。
- 如果数据库平均查询耗时50ms，800次/s的平均在途查询约40（Little's Law: L=λW，稳态），但尾延迟或其他业务竞争会增加连接占用。不能用800 QPS单指标替代在途上限。
- 如果每次查库5ms，Redis命中还需1ms往返和0.3ms反序列化，平均节省约3.7ms/命中；若缓存结果巨大、反序列化需20ms，节省可能变负。数字均为假设，不是性能实测。

缓存最适合高复用、较昂贵的读。按用户、秒级时间及数十个过滤参数组合的结果如果每个键只读一次，开销是查库+写缓存+键内存，无复用收益。公共商品说明可以共享；权限决定的视图不能把不同主体视为同值（第七节）。

### 1.2 Redis 的键、String、过期时间和返回值

Redis OSS 7.x 命令以专用测试库的唯一前缀 demo:7: 为例；以下 redis-cli 交互为预期结果，未连接实际 Redis。应用中键常是 UTF-8 字节串，值可为 JSON、二进制，Redis String 本身是字节序列而非 Java 对象。一个键只能对应一种当前 Redis 类型。缓存封装明确 schema、kind、sourceVersion、observedAt 和 payload，例如：

~~~text
SET demo:7:p:42 '{"schema":2,"kind":"VALUE","version":7,"payload":{"price_minor":1000}}' EX 300
# OK
GET demo:7:p:42
# 上面的 JSON
TTL demo:7:p:42
# 0..300 内的剩余秒数（取决于实际时间）
DEL demo:7:p:42
# 1（删除一个存在键）
GET demo:7:p:42
# nil / RESP2 null bulk string；Java 客户端通常映射为 null
TTL demo:7:p:42
# -2（不存在）
SET demo:7:p:42 "v8"
TTL demo:7:p:42
# -1（存在且无过期）
EXPIRE demo:7:p:42 60
# 1
SET demo:7:p:42 "v9"
TTL demo:7:p:42
# -1：普通 SET 覆盖并清除之前的 TTL
~~~

EX 是秒，PX 是毫秒，EXAT/PXAT 是绝对 Unix 到期时间，KEEPTTL 保留原 TTL（SET 的版本选项中 Redis6.0+）；普通 SET 是创建或覆写 String，GET 对 Hash/List 等非 String 返回 WRONGTYPE 错误，不能转成 miss。SET key val EX 300 是同一个原子命令；如果 SET、EXPIRE 分开，中间客户端崩溃会留下永久键。EXPIRE key seconds 返回1表示设置成功、0表示键不存在或条件不满足；对没有 TTL 的键，可在 Redis7.x 使用 EXPIRE ... NX（仅未设置 TTL），XX要求已有 TTL；GT/LT按有效期限比较，持久键相当于无限 TTL。HSET 原位更新已有 Hash 的字段通常保留键 TTL，不应以为每次字段更新就刷新整键过期。GET 不延长 TTL；若用滑动过期则热点可能永不过期，不适合作为源数据陈旧硬上界。

TTL 表示剩余生存时间，不是修改时间。Redis 在访问时判定过期，并主动周期性清理过期键；过期不保证某一毫秒物理内存全被回收。用 TTL=-2 表示未命中，不能推断是从未写、过期、淘汰还是被删除。

| 应用观察 | 意义 | 正确分支 |
|---|---|---|
| VALUE (v7) | 已缓存数据，可能旧 | 校验范围、schema、年龄和最低版本 |
| 明确 NOT_FOUND 封装 | 过去某次权威查询不存在 | 仅短期有效，不能视为新创建一定不存在 |
| nil | Redis 这次不存在该键 | 受控回源 |
| timeout/断线/WRONGTYPE/无法解码 | 依赖异常或数据不兼容 | 单独指标，受控降级/失败；不能写负值 |

### 1.3 陈旧预算不等于 Redis TTL

假设业务要求从一次权威快照观测起最多300s接受旧商品说明；R 在 t=0 读 DB v7，W 在 t=1 提交v8。若 R 因处理慢在 t=120 回填 TTL=300，物理过期点 t=420，仍可能读到旧v7长达419s，超过预算。若读的是已落后60s的副本，则 t=0 的观测也不是最新事实起点。严格的承诺需要限定副本滞后、读取快照起点、时钟误差和所有缓存层。

对于允许有界陈旧的读，用观测开始时间+预算设绝对 hardExpireAt，回填只分配剩余 TTL，而非每次重写后续300s；L1（进程内）也继承硬截止，不二次续命。对于写后读，客户端可携服务端可信提交版本 v8，缓存返回 v7 或 NOT_FOUND 不满足下限；转一次受限主库查证，失败时返回明确无法满足，而不是假称最新。读同一数据库的旧事务快照或者异步只读副本不具备该承诺。当前权限/交易逻辑必须按权威状态验证。TTL、版本判断和事件最终失效是不同机制，不能把任何一个字段当成全局线性一致。

## 二、缓存模式：读写控制权、成功边界和双写竞态

### 2.1 Cache Aside（旁路缓存）逐步推演

设数据库商品 v7，数据键 K=app:prod:7:s2:product:42 起初不存在：

| 操作 | Redis | 数据库 | 调用方 |
|---|---|---|---|
| R1 GET K | nil | v7 | 申请回源预算 |
| R1 主库成功读取并 SET K v7 EX 300 | v7/TTL | v7 | 返回 v7 |
| R2 GET K | v7 | 不访问 | 返回 v7 |
| W1 开事务修改价格1000→1200，version7→8 | v7 | 未提交变化 | 不返回成功 |
| W1 COMMIT，然后 DEL K | nil（若删除成功） | v8 | 返回权威提交结果 |
| R3 miss，重新回源并 SET K | v8 | v8 | 返回 v8 |

缓存读/写错误如何解释？若数据库读取成功但 SET 网络超时，R1 可以返回已读到的权威结果（回填成本/积压另追踪）；如果业务写已 COMMIT、DEL 超时，不能报告数据库写失败并鼓励调用方重做非幂等业务，应记录持久失效并返回准确的写入结果。若数据库明确失败，则不应向缓存发布未提交新值。Redis GET/SET 不会自动调用 DB；旁路由应用负责。

### 2.2 双写没有天然原子性：看三个交错

设初始 DB=v7，cache=v7/空，W要把DB改v8：

~~~text
先删后写：
t1 W DEL K
t2 R GET K=nil, SELECT db=v7, SET K=v7
t3 W COMMIT v8
结果：旧v7留在缓存，除非另失效或过期。

先写后删（仍有旧读晚回填）：
t1 R miss, SELECT db=v7，读取任务暂停
t2 W COMMIT v8
t3 W DEL K -> 0（因为还为空）
t4 R 恢复，SET K=v7 EX 300 -> OK
结果：数据库v8，缓存新TTL却是v7。

写后删的崩溃窗口：
t1 W COMMIT v8
t2 W 进程终止，未执行 DEL
结果：原缓存v7一直到有效失效、年龄/物理到期或淘汰。
~~~

延迟双删如 t3 后再等待100ms删除：R若暂停200ms并在第二次删除后 SET v7，结果仍旧；第二次删除也可能因进程死亡未执行。若双删动作顺序不按版本，会误删已经加载的新值，引起重建。将提交与 Outbox 记录同事务（八节）可保证失效意图持久，但传送前仍有窗口。直接用 Redis MULTI/EXEC 或 Lua 无法把 PostgreSQL COMMIT 纳入同一 Redis 原子操作；Lua 隔离其他 Redis 命令，不是跨库事务，也不保证脚本异常时撤销此前命令。

### 2.3 版本水位协议：失效删除后还需要记住较新版本

只在 value 存 version 不够；键变成空时没有版本可比较。下面是可推演的**单 Redis primary 健康代次内**的条件回填设计，既不是强一致承诺也不是通用代码。

两个键（Redis Cluster 需同 hash slot，因此显式共用 {...} hash tag）：

~~~text
p:{7:42}:floor      = "0000000000000000007"   # 19位非负 bigint 十进制固定宽度
p:{7:42}:data       = "0000000000000000007|{json}"  # 数据，有绝对过期
~~~

floor 是已知源版本下限，也是已成功/尝试接纳的最高版本；它不存响应正文，不随 data TTL 删除。所有填充、失效、读取必须协调。初始 floor 由可信的权威版本加载，在控制的新 generation 中初始化，完成后才启用该对象缓存；控制面缺失时，禁止旧读任务直接补 floor。版本编码固定宽度字符串比较（避免 Lua 5.1 double 精度对大整数的影响），应用校验 version 及其他参数。不允许版本复用；删除/重建须有可比较的源版本墓碑或新 generation。若 NOT_FOUND 没有可比较的源版本，则不经此协议伪造版本，按三节的独立短负缓存政策，强制最低版本的读不接受它。

回填脚本（fill.lua；应用已校验 ARGV[1] 版本、ARGV[2] JSON、ARGV[3] 绝对到期毫秒）：

~~~lua
local floor = redis.call('GET', KEYS[1])
if not floor then return -1 end
if ARGV[1] < floor then return 0 end
redis.call('SET', KEYS[1], ARGV[1])
redis.call('SET', KEYS[2], ARGV[1] .. '|' .. ARGV[2], 'PXAT', ARGV[3])
return 1
~~~

失效脚本 invalidate.lua，ARGV[1] 是提交后持久事件携带的版本：

~~~lua
local floor = redis.call('GET', KEYS[1])
if not floor then return -1 end
if ARGV[1] <= floor then return 0 end
redis.call('SET', KEYS[1], ARGV[1])
redis.call('DEL', KEYS[2])
return 1
~~~

读取脚本必须同一次原子动作取两键，并只接受 data 前19字节与 floor 相同、结构合法且符合年龄/最低版本的值；例如：

~~~lua
local floor = redis.call('GET', KEYS[1])
local data = redis.call('GET', KEYS[2])
if not floor or not data or string.sub(data,1,19) ~= floor then
  return false
end
return data
~~~

读者还要验证业务 schema、时间和授权。CLI 参数形态（假设专用空测试实例中已初始化 floor，填充时 expiry 是未来绝对 Unix 毫秒）：`redis-cli --eval fill.lua 'p:{7:42}:floor' 'p:{7:42}:data' , 0000000000000000008 '{"price_minor":1200}' <expiry-ms>`。括号中的数值须替换；此方案没有运行 Redis Lua，仅下方 Python 状态模型验证顺序。

| 操作 | floor | data | 返回 |
|---|---:|---|---|
| 初始化 v7 | 7 | v7 或空 | |
| invalidate(8) | 8 | 空 | 1 |
| 老读 fill(7) | 8 | 空 | 0 |
| 新读 fill(8) | 8 | v8 | 1 |
| 重投 invalidate(7) | 8 | v8 | 0 |
| fill(9) | 9 | v9 | 1 |
| 迟到 invalidate(8) | 9 | v9 | 0 |

若 fill 中 SET floor 成功、SET data 失败（OOM、权限/错误等），旧 data 即使还有 v7，读取也因 floor=8 而拒绝；脚本原子隔离不意味失败全回滚。相同 version 的数据必须属于同一语义快照，不用旧观测时间延长寿命。floor 若被 eviction、误操作或故障切换清除/倒退，保护失效；不能让缓存普通 miss 把 floor 重新设成陈旧版本，需要拒绝该 generation、从权威重新建立新键范围+切换所有读写入口，并隔离旧飞行任务。若业务不能承担保留大量 floor、重启重建与可靠代次的成本，就选择有界旧值+持久失效，关键读回权威。异步事件未送达前仍可读旧版本，因此这个协议只证明**已获知更高版本后不因迟到填充回退**（在上述故障模型内），不是数据库和缓存线性一致。精准一致性还需权威读/同步协调。

安全的 Python 状态模型（固定 epoch，模拟上表，不执行 Redis）：

~~~python
floor, data = 7, 7
def invalidate(v):
    global floor, data
    if floor is None: return -1
    if v <= floor: return 0
    floor, data = v, None
    return 1
def fill(v):
    global floor, data
    if floor is None: return -1
    if v < floor: return 0
    floor, data = v, v
    return 1
assert invalidate(8) == 1 and data is None
assert fill(7) == 0 and data is None
assert fill(8) == 1 and data == 8
assert invalidate(7) == 0 and data == 8
assert fill(9) == 1 and data == 9
assert invalidate(8) == 0 and data == 9
floor = None
assert fill(7) == -1
print("floor model: stale rejected, duplicate/late invalidation no-op, floor loss fails closed")
~~~

### 2.4 Read Through / Write Through 与异步 Write Behind

Read Through（读穿模式，不等于第三节的恶意/空对象穿透）：把 loader 放到缓存抽象里，业务调用 cache.get(id, loader)，miss 时抽象负责查库、构建、回填。Read Through 并不自然提供请求合并，需查看具体组件；普通 Redis GET 不会执行 SQL。Write Through 通过同一抽象协调后端提交及 cache 更新/失效：例如 write(42,1200) 先取得DB版本v8再写缓存，返回时必须定义两操作是否都成功、缓存失效失败是否允许成功以及如何恢复，仍有双写故障。其他绕过抽象的 SQL（脚本、同步作业）也需失效通知/CDC 或更短TTL。

Write Behind/Back（异步回写）先受理到缓存/缓冲区，再写权威存储。初始 DB 库存显示计数10（仅演示可丢浏览量统计，不是库存扣减）；连续提交绝对快照11/v8、12/v9，缓存立即返回12，后台可合并最终绝对值12/v9。若缓存节点在后台持久化前丢失，DB仍10；如果先写v9再收到迟到v8且无版本检查，DB从12退到11。可以用持久日志/写入队列和幂等操作ID、版本化条件 UPDATE ... WHERE version < :v 保护绝对快照乱序，增量事件 +1 不能简单按最后一个合并丢失另一个 +1。对外成功之前必须明确持久受理点、重放、积压上限、背压与确认；可丢缓存不应成为付款、订单/权限更新唯一副本。

| 模式 | 谁加载/写库 | 返回成功代表什么（按本例契约） | 选择边界 |
|---|---|---|---|
| Cache Aside | 应用 | 读取得合规结果；写 DB 提交 | 既有数据库应用，能管理回填/失效 |
| Read Through | 缓存抽象的 loader | 合规命中或源数据成功 | 多入口统一加载，核实并发与错误语义 |
| Write Through | 写抽象协调 DB 与 cache | 明确 DB commit 和 cache 更新的不同结果 | 所有写者可统一或能接入失效 |
| Write Behind | 异步消费者 | 已受理，不等于 DB 已提交 | 业务容许延迟并有可靠日志/顺序/背压；不能靠可丢副本确认关键数据 |

若服务跨本地事务边界，可扩展阅读 [ACID、事务边界、乐观锁与悲观锁](03-ACID、事务边界、乐观锁与悲观锁.md)，本章聚焦缓存副本而非重述事务协议。

## 三、穿透（Penetration）：不存在对象不断击中权威库

### 3.1 负缓存（Negative Cache）：必须区分三种否定结果

租户7的商品99不存在，初始 Redis K99 为空。多个合法格式请求都要求读取99，假设在 t=0 DB 查询成功返回0行，写入如下封装：

~~~text
SET app:prod:7:s2:product:99 '{"schema":2,"kind":"NOT_FOUND"}' EX 15
~~~

t=1、2、3 的同键请求在15秒范围内负命中，不访问 DB；若权威数据库在 t=5 创建99，则 t=6 仍可能看到不存在（若失效遗漏），直到失效或 t=15 过期。创建提交后必须写持久失效事件/删除负键；如果 t=4 的旧查询在 t=10 才回填 NOT_FOUND，也有晚回填竞态，不能仅靠创建的 DEL；限制原观测绝对截止且写后读权威库。若业务 ID 有可比较的源状态版本/删除墓碑，可进入2.3水位协议；若查询不到永远未创建的行且无版本，不能拿伪版本0作为强一致保证。

- 数据库查询超时、连接耗尽、熔断未查，不是“成功且查无记录”；不缓存 NOT_FOUND。
- 权限拒绝或不同租户查不到不能产出无范围的全局负值。先校验身份、角色及查询作用域，再把权威范围内的不存在标记入对应的键。
- 有效空 List（例如合法分类没有商品）仍是 VALUE；不能与 NOT_FOUND、nil、反序列化失败混淆。

对同一无效 ID 每秒100次、负 TTL=15s、连续访问60s，理想顺序加载约4次 DB（t=0、15、30、45），而不是6000次；若每个键只访问一次，缓存无收益。负缓存限制独立容量，若每秒10000个新的无效 ID、TTL=15s，最多约15万同时存在（不计淘汰、重复及边界），若每键实测总占用假定200字节，约30MB；这不是 Redis 实际内存基准。若负键与正缓存混用 maxmemory，可能淘汰真实热点，正命中率下降。按可信调用身份和接口设置预算，优先拒绝不合法 ID、过大分页参数及非法组合；不能仅按 IP（共享代理和分散来源都影响判断），格式合法也不等于存在。

### 3.2 Bloom Filter（布隆过滤器）从位图推导假阳性

Bloom Filter 是概率型 membership test：m 个 bit 初始全0，k 个哈希位置。插入时将位置设1，查询若至少一个位置0，则该对象一定未被这份完整正确维护的过滤器插入；全部1表示“可能插过”，不能直接认定 DB 存在。用8-bit玩具，k=2，指定哈希位置：

| ID | 位置 | 操作/结果 |
|---|---|---|
| 42 | (1,4) | 插入后 set bits={1,4} |
| 43 | (2,6) | 插入后 set bits={1,2,4,6} |
| 99 | (1,6) | 两位均1，假阳性：查 DB 才知道不存在 |
| 100 | (1,7) | 第7位0，数学模型的未插入 |
| 44 | (2,4) | 若DB新增但漏更新过滤器，两位恰好1，并不能证明一致 |
| 45 | (3,5) | 若DB已创建但未更新过滤器，两位0，误挡真实对象 |

普通 Bloom Filter 删除42不能把1、4清0：99或未来共用这些位的真成员会受影响；更直接地，若另一个真实 ID44 用(2,4)，清4必产生假阴性。支持删除的计数型结构需额外开销与约束。高 churn 可重建并切换代次。实际 Redis 7.x 需要部署 RedisBloom 模块/相应发行版才有 BF 命令，不是所有7.x原生安装都具备；在受控测试模块中命令（未实际运行）：

~~~text
BF.RESERVE demo:product:bf:v1 0.01 1000000
BF.ADD demo:product:bf:v1 42
BF.EXISTS demo:product:bf:v1 42
# 1（可能存在）
BF.EXISTS demo:product:bf:v1 99
# 0 或 1（后者可能假阳性）
~~~

BF.RESERVE 指定目标误判率和预计容量，选 EXPANSION/NONSCALING 等选项前核实模块版本；非扩容过滤器满可能报错，不能吞异常后仍宣称完整。单个普通 Bloom 的近似误判率 p=(1-e^(-kn/m))^k，合理独立均匀哈希与固定集合假设下最优 k≈(m/n)ln2，m≈-n ln(p)/(ln2)^2。n=100万、p=0.01 得 m≈9,585,059 bits≈1.14 MiB，仅位图理论值，k≈7；RedisBloom 的实际分配、扩容子过滤器和元数据另计。若每秒10000个确实不存在、可用过滤器误判率约1%，理论约100个候选回源/s，实际样本分布、热真键和同步滞后另计。它不限制真正存在的恶意请求，也不防热点击穿。

### 3.3 维护一致性与故障降级

创建/删除与过滤器不是共同数据库事务。若 DB 创建45成功且 BF.ADD 事件迟到，过滤器会把已存在45错误拒绝。因此把 BF 的“0”当强业务不存在，需要证明过滤器完整、与读所要求的源版本相符；常见方案将其仅视为过滤建议，对新创建的ID/可信写后读绕过、在同步延迟期间受控核验 DB。若要构建新代次，采集一致快照集合 + 记录变更日志位置，回放建库期间增量，核实追平，再切换指针；指针切换前不得用空新位图挡所有输入。遗漏添加、错误清位、过滤器淘汰/缺失、模块不可用均不能当作“不存在”。无法证明完整时有界回源或明确拒绝，不虚构404。权限判断、任意搜索条件、短期动态集合通常不适合直接用这种 Bloom 判不存在。

下面执行纯 Python 位图模型与容量算术（不是 RedisBloom 测试）：

~~~python
import math
positions = {42:(1,4), 43:(2,6), 99:(1,6), 100:(1,7),
             44:(2,4), 45:(3,5)}
bits = set()
def add(x): bits.update(positions[x])
def maybe(x): return all(i in bits for i in positions[x])
add(42); add(43)
assert maybe(42) and maybe(43)
assert maybe(99) and not maybe(100)
assert not maybe(45)
add(44)
bits.remove(4)
assert not maybe(44)  # 反例：删除共享bit破坏真成员
n, p = 1_000_000, .01
m = -n*math.log(p)/math.log(2)**2
k = m/n*math.log(2)
print(round(m), round(k), "bits / hashes; false positive and unsafe deletion verified")
~~~

预期 9585058/7（按 round 取整；公式近似），实际运行结果见第九节。监控负命中率、确认无对象的回源比例、过滤器候选通过率、同步延迟和键增长。负缓存保护同键重复，Bloom 过滤多数无效候选，入口限流和后端预算保护总工作量；三者不能互相替代。

## 四、击穿（Breakdown/Stampede）：热点同键缺失时为何重复重建

### 4.1 无协调时同键加载如何放大

商品42是热点，K 在 t=0 到期；20个实例各收到50个并发请求，总计1000，数据库加载同一商品需50ms（假设）。所有请求先 GET nil 若各自 load，约1000 DB工作可能同时竞争连接；即使先判断 containsKey 再 put，也是在两个操作之间存在竞态。若同进程请求合并（Request Coalescing / Single Flight），同一键只登记一个未完成计算，每个等待者共享结果；这20个实例最理想仍20次 DB，而非全局1次。若每个请求都是不同键，合并无效，因此需要整体预算。

实现时分清对象：ConcurrentHashMap<Key, CompletableFuture<Value>> 表示进行中的工作，不是缓存本身；工作已完成后必须清理，正常缓存值另有 TTL。第一个 putIfAbsent 返回 null 的调用获得创建权，其他线程读到已有 future。加载者不是 map.computeIfAbsent 中直接阻塞运行几十/几百毫秒的 lambda；map 的原子登记只负责所有权，真正 IO 放独立的有界 executor。与 [Java 并发专题](../01-Java核心与JVM/02-线程、线程池、锁、CAS与并发容器.md) 的原子复合 API 相同，不能拆为 get+put。独立请求的超时不得作用于共享 future 本身；Java CompletableFuture.orTimeout 是改变调用的那个 future，若直接对共享对象调用会使所有人超时，使用 copy() 或每个等待者自己的 get(timeout) 等期限。

### 4.2 最小可运行 Java 21 实验：共享对象、失败传播与过载

以下用字符串替代数据库结果，模拟一个长加载，工作队列仅1格；请求42的三个等待者同时持有尚未完成的 future，线程池工作者已进入 loader，使用 latch 保证时序而非猜 sleep。使用 CompletableFuture.copy()（Java9+）保证取消等待视图不会取消底层工作。代码演示本地并发协议，不包含真实 DB/Redis 网络、重查共享缓存与总限流。

~~~java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Supplier;

public class FlightDemo {
    static final class Flights {
        private final ConcurrentHashMap<String, CompletableFuture<String>> inFlight =
            new ConcurrentHashMap<>();
        private final Executor executor;
        Flights(Executor executor) { this.executor = executor; }

        CompletableFuture<String> read(String key, Supplier<String> loader) {
            var mine = new CompletableFuture<String>();
            var prior = inFlight.putIfAbsent(key, mine);
            if (prior != null) return prior.copy(); // 独立等待视图
            try {
                executor.execute(() -> {
                    try {
                        mine.complete(loader.get());
                    } catch (Throwable ex) {
                        mine.completeExceptionally(ex);
                        if (ex instanceof Error fatal) throw fatal;
                    } finally {
                        inFlight.remove(key, mine);
                    }
                });
            } catch (RejectedExecutionException ex) {
                mine.completeExceptionally(ex);
                inFlight.remove(key, mine);
            }
            return mine.copy();
        }
    }

    static void expect(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static void failed(CompletableFuture<String> f, Class<?> type) throws Exception {
        try {
            f.get(2, TimeUnit.SECONDS);
            throw new AssertionError("expected failure");
        } catch (ExecutionException ex) {
            expect(type.isInstance(ex.getCause()));
        }
    }
    public static void main(String[] args) throws Exception {
        var pool = new ThreadPoolExecutor(1,1,0,TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(1), new ThreadPoolExecutor.AbortPolicy());
        var flights = new Flights(pool);
        var loads = new AtomicInteger();
        var entered = new CountDownLatch(1);
        var release = new CountDownLatch(1);
        try {
            Supplier<String> load = () -> {
                loads.incrementAndGet();
                entered.countDown();
                try {
                    if (!release.await(5, TimeUnit.SECONDS))
                        throw new IllegalStateException("test timeout");
                } catch (InterruptedException ex) {
                    Thread.currentThread().interrupt();
                    throw new CompletionException(ex);
                }
                return "v8";
            };
            var a = flights.read("42",load);
            expect(entered.await(2,TimeUnit.SECONDS));
            var b = flights.read("42",load);
            var c = flights.read("42",load);
            expect(c.cancel(false)); // 取消一个等待者，不取消底层任务
            try {
                a.get(20,TimeUnit.MILLISECONDS);
                throw new AssertionError("expected timeout");
            } catch (TimeoutException expected) { }
            var queued = flights.read("43", () -> "v1");
            failed(flights.read("44", () -> "v1"), RejectedExecutionException.class);
            release.countDown();
            expect(b.get(2,TimeUnit.SECONDS).equals("v8"));
            expect(a.get(2,TimeUnit.SECONDS).equals("v8"));
            expect(queued.get(2,TimeUnit.SECONDS).equals("v1"));
            pool.submit(() -> {}).get(2,TimeUnit.SECONDS); // worker cleanup 已结束
            expect(loads.get() == 1 && flights.inFlight.isEmpty());
            failed(flights.read("42", () -> { throw new IllegalStateException("DB"); }),
                IllegalStateException.class);
            pool.submit(() -> {}).get(2,TimeUnit.SECONDS);
            expect(flights.read("42", () -> "v9").get(2,TimeUnit.SECONDS).equals("v9"));
            System.out.println("loads=1; one cancellation + timeout isolated; queue rejection; failure retried");
        } finally {
            release.countDown();
            pool.shutdownNow();
            expect(pool.awaitTermination(5,TimeUnit.SECONDS));
        }
    }
}
~~~

实际 OpenJDK 21.0.13.1 输出：

~~~text
loads=1; one cancellation + timeout isolated; queue rejection; failure retried
~~~

状态推演：

| 时刻 | inFlight | executor | 结果 |
|---|---|---|---|
| A read42 | 42→F | worker处理42，被屏障阻塞 | 返回 F 的独立视图 |
| B/C read42 | 同一42→F | 不新增任务 | B等待；C取消自己的视图 |
| A等待20ms超时 | F未完成 | loader仍运行 | A可以结束自身HTTP请求，B不受影响 |
| read43 | 42→F,43→G | 43入队 | 等待 |
| read44 | 44临时登记 | 队列满，AbortPolicy拒绝 | 44异常完成并按 identity 移除 |
| release | F完成v8，清理42，随后43执行 | 释放 | A/B视图可取得v8（实际A请求超时可已离开） |
| 同键后续失败 | 新 future异常完成并清理 | 业务不将异常改NOT_FOUND | 之后可再次登记 |

注意实验并不是同时从三个线程竞争 putIfAbsent，而是在工作未完成时顺序提交三个重叠等待视图，验证共享/取消/有限队列与失败路径。真实竞争时 map 的 putIfAbsent 保证同键只有一个登记者；条件 remove(key,mine) 避免错误删除后来者的 future。异常 catch Throwable 仅为保证等待者得到完成信号；严重 Error 继续抛，不把它当业务失败吞掉。若共享任务强制 shutdownNow 移出队列、从未执行，finally 不会运行；上线必须停止接收新请求、处理被丢任务的异常完成与 map 清理，使用有硬 deadline 的 loader（客户端读超时），避免共享挂死。测试最后所有任务已处理才关闭池。完成回调也不能做重 IO 或阻塞自身 worker；实际服务要避免 caller 使用相同有界线程池阻塞等待自身任务（饥饿死锁）。Executor 采用明确拒绝，不能静默 discard 使 future 永远不完成。

如果所有等待者都超时，是否取消加载？根据其他等待者与后台刷新政策决定；取消单一视图不产生服务端取消，DB 仍可能执行。失败后所有等待者各自重试会造成第二波，使用明确失败分类、有限退避/短故障抑制而非负缓存、共享总回源配额。

### 4.3 跨实例租约重建：double check 与未拿锁出口

两个实例 A/B 都从 Redis GET K=nil，使用 SET lock:{7:42} token NX PX 3000 尝试短租约：

~~~text
t0 A: SET lock tokenA NX PX 3000 -> OK
t1 B: SET lock tokenB NX PX 3000 -> nil
t2 A: 再次 GET K（防止此前其他加载者刚完成）
t3 A: miss -> 取得全局速率/并发许可 -> DB -> v8
t4 A: 依据版本和期限回填 K -> 比较 token 后释放
t5 B: 带抖动短等待后重新 GET K=v8, 返回，不再查DB
~~~

若 t2 已看到可接受 v8，A 立即返回并释放锁，无需 DB 查询。如果 A 的 DB 操作超过租约，B可能拿到新锁，两次 load 并存；旧 A 即便仍持有随机 token 字符串也不能代表 Redis 当前所有权。选择接受少数重复工作，但必须限制 DB，版本协议防旧填充（第七节深入租约失败）。拿锁失败且无可返回旧值时，只在剩余 deadline 内等待+重查，超时就明确拒绝或经共享配额做受限回源，不能所有等待者超时后各自无限重试。锁成功也先获取全局 backend permission；如果数据库并发限额40且已经满，释放锁并失败/降级，不把持租约当配额。不同键各有锁，1000把锁仍可能造成1000个不同 DB load。

### 4.4 逻辑过期（soft expiration）与硬截止（hard expiration）

缓存对象保存 version、observedAt、softExpireAt、hardExpireAt、payload；例：t=0 主库观察 v7，soft=240s，hard=300s，Redis data 物理到期固定300s（到期、淘汰可能更早）。政策只允许商品说明这类浏览读返回旧值：

| t | 状态与操作 | HTTP/后端后果 |
|---:|---|---|
| 239 | 有v7且 age<soft | 直接返回 |
| 241 | soft到期，DB已v8 | 返回v7给容忍旧读，登记一个异步刷新 |
| 242 | 其他19个请求到达 | 仍回v7；不复制19个后台任务 |
| 245 | 刷新成功，从t=241权威快照读v8 | 存v8，新的soft=481、hard=541（不过观测期限） |
| 假若刷新失败，t=299 | 仍v7，未超hard，短退避 | 可明确旧数据 |
| 假若失败持续，t=300 | 原v7已超hard | 不再提供旧值，受控权威读或拒绝 |

硬截止必须在应用检查（例如L1还留数据），不能靠 Key 物理存在；若缓存本身失效/淘汰，连软旧值都没有，走冷 miss。刷新排队100秒不能用任务完成时间重置旧快照年龄；若副本读有滞后，须计入预算。逻辑过期是 stale-while-revalidate 的业务变体，并非所有 API 都允许旧值，权限/订单最终确认不应采用。只为实际有流量的热点安排后台刷新，并共享 DB 总预算、限制 background queue；否则刷新很多冷键挤占核心读。对“后台已排队但迟迟未完成”要观测刷新延迟和旧值 age，而不是从命中率断言健康。

## 五、雪崩（Avalanche）：很多键同时消失或缓存服务整体失败

### 5.1 到期波峰为什么产生、Jitter 如何选择

假设发布时同时预热60000个商品键，每个之后都会被请求，数据库每秒可承受800次回源，日常其他加载为500/s。若一批键全设 EX 300，t=300后同时变成 miss，若1秒内每键重新读一次，候选60000/s；即使所有键各自 single-flight 只合并同键，仍60000种不同工作。TTL Jitter（时间抖动）将原先同一时刻集中失效分到一个区间。若每个键的陈旧预算300秒且最初观测一致，在241..300秒的60个整数槽均匀选 TTL，预期每个槽约1000键（60000/60），仍大于剩余300/s！因此随机抖动不等于容量保障。要在平均剩余预算300/s内重建，需要至少200秒的窗口，或减少需要加载的键数/提前分批刷新、增加容量，但需保留硬截止及实际随机尾峰安全余量。若初始写入非同一时刻，应按各自观测 deadline 计算，不无限推迟。

预热策略：60000项若预热速率限定200/s，至少300s才完成，必须优先近期真实热点（例如前2000项10s），不能同步启动时全量扫描数据库；低价值冷键由按需加载。版本schema升级从 s1→s2 导致旧新 key 共存且 s2 都冷，先部署兼容读/滚动预热/小批切换，将过渡内存和回源预算纳入计划。改为300..360s看似有60秒抖动但若最大陈旧300秒，违反预算；使用不超过硬截止的区间。抖动和预热不解决单热点（四节）、节点中断或所有实例共因失效。

### 5.2 Redis 超时与总预算：容量不是每个实例各自一份

设前面10000/s候选读，Redis 全部不可达。数据库容量800/s（已预留业务其他写的承载），服务20实例。在稳态可将共享 load admission 配额拆为：

| 子路径 | 全局速率 | 最大在途 DB 数（示例预算） |
|---|---:|---:|
| 核心前台 read | 600/s | 30 |
| 后台 refresh | 100/s | 5 |
| 制品切换/预热 | 100/s | 5 |
| 合计 | 800/s | 40 |

若核心 read 每秒10000候选而无旧值与其他保障，至多600个/s获准；其余9400需降级/明确拒绝或受限短队列，并非“让DB都处理，慢点而已”。上述在途和速率是两个独立约束：Bulkhead（隔离舱）用 semaphore.tryAcquire 防大量并发占连接；Rate Limit（令牌桶/漏桶等）限制启动速率。若 DB 50ms变500ms，40个在途意味着理想完成速率仅80/s，速率许可还有也不能超并发。反过来 DB很快，也不能仅以并发限制证明 QPS<=800。令牌桶本身允许突发：rate=40/s,bucket=4，初始满4，t=0最多放4个，25ms后补1个；在任意持续窗口 T 许可上界约4+40T，不能宣称每个1s精确<=40。若分配给20实例，每实例总40/s、burst2，在相同窗口可能额外突发40；DB要留处理余量并以共享总限制/统一授权分配可靠控制实例增减。20实例各配800/s会放到16000/s；40实例仍各40/s又变1600/s。共享 limiter 若也在发生故障的同一 Redis，不能失联时无限放行：使用不依赖本次故障域的限流或预先划定保守本地配额/明确拒绝。

端到端 deadline=200ms 示例：cache GET最多20ms（包括连接借用/命令等待），否则记录 error；不在每个请求内无限重试，breaker 统计错误达阈值后 OPEN，短时间直接走降级；之后 HALF_OPEN 限少量探测成功率确认再 CLOSE。DB 申请预算在剩余时间内，查询100ms、响应处理空间余80ms；若等待许可已消耗90ms则重新计算剩余，不能继续用100ms固定超时。超时不必然使后端请求停止；在途许可要在 actual backend completion/cancellation 确认后释放，否则客户端大量超时会过早释放，实际并发超限。无有界等待空间时拒绝，公共商品说明可以返回带年龄的合规 L1 旧值，实时权限/报价不能伪造默认值；对低优先级功能卸载（Load Shedding），重要写读预算独立。不要求使用特定熔断库；核心是限制实际工作量，系统级限流熔断在后续可靠性章节进一步讨论。

实际 Python 离散模型，假设所有在途按确定完成时刻释放，仅证明独立速率/并发限制的逻辑：

~~~python
def admitted_with_latency(latency_ms):
    ends = []
    accepted = 0
    # 1秒，均匀来800个许可候选（不含burst），并发上限40
    for i in range(800):
        t = i * 1.25
        ends = [e for e in ends if e > t]
        if len(ends) < 40:
            ends.append(t + latency_ms)
            accepted += 1
        assert len(ends) <= 40
    return accepted
assert admitted_with_latency(50) == 800
assert admitted_with_latency(500) == 80
print("one-second model: 50ms -> 800; 500ms -> 80; peak concurrency <=40")
~~~

这不是生产压测，也没有模拟排队、CPU或真实请求分布；仅验证忽略尾延迟会高估吞吐的原因。

### 5.3 高可用、异步复制、故障切换与渐进恢复

Redis primary P 存 v7；replica R 异步接收命令。t1 P SET v8 OK，R尚为v7；t2 P崩溃，R被提升，此时读可能回到v7/缺键。WAIT n timeout（Redis7.x：阻塞到若干 replica确认此前此连接写入的复制进度或超时，返回实际确认数）能降低丢写概率，但不是共识协议、不是所有副本持久刷盘和后续提升必然包含该写的承诺。副本平时也可能返回旧值，必须纳入读陈旧预算；不能把读副本当写后读权威。Redis Sentinel/Cluster 和托管 Multi-AZ 处理探测与选主，客户端处理拓扑变化及连接恢复；不防共同网络故障、误配置、流量热键和逻辑误删除。可丢缓存重建策略与锁/权威状态失效后果不同（第七节）。

恢复例：故障期间 breaker open，DB核心配额保持600/s；恢复探测10/s，确认命中/延迟稳定后逐步提升缓存使用及后台预热，例如每阶段100→200/s预热，但阶段总负载必须由数据库配额重新分配（不可超800/s），剩余前台优先。恢复失败重新打开 breaker，不在同一瞬间释放所有等待、刷新/重试积压。检测源版本水位丢失时按新 generation 重建或不依赖水位，不能在旧代次下宣布防回退。真实故障演练明确恢复目标、拒绝数量、旧值年龄及 DB 在途上限，不能只演练删除单键。

## 六、Hot Key、Big Key 与容量：三个瓶颈不要混为一谈

### 6.1 Redis Cluster 哈希槽与热键

Redis Cluster 划分16384个 hash slots，一个槽在稳定状态由一个主节点负责。通常 slot=CRC16(key) mod16384；若首个有效非空花括号区间则按其中内容算（例如 p:{7:42}:data 与 p:{7:42}:floor 同槽，支持脚本中的多键协调）。不能为了方便脚本把整个租户所有对象都指定同一个 {7}，可能将一个租户集中至一个 slot。不同槽一般不能用同一次多键 Lua/事务保证原子（CROSSSLOT），不能靠 pipeline 把多个节点变成同一事务。普通 key 不会自动跨多个节点分割。

假设3个分片每个能安全处理8000次小读/s（教学假设），总请求18000/s，看似低于24000/s；其中12000只读商品42，其他6000均匀分配2000/s。42 落在第1片，则三片流量14000、2000、2000，第1片超载，集群平均不高。新增第4片只可能迁移整个 slot，hot key仍需要单片承载至少12000/s。选择按语义拆分：

- 可短时陈旧公共数据：在每实例用有界 L1，假设42的 L1 命中90%，12000 小读只剩1200/s打 Redis；每进程容量和硬截止单独控制，L1仍需权限和失效，不分享私有响应。
- 若允许复制滞后，按实际客户端拓扑读取副本分摊，不能保证读到v8；将只读热点复制为多个物理 key 分流，所有副本失效都要可追踪，不能把独立键当一致的唯一值。
- 可分解计数：20次独立 +1 可以按4桶分别累加，再读4个桶合并；并发读不一定是一个全局瞬间快照。单个库存不变量不允许任意拆成4份“都可承诺同一库存”；须权威分配/预留协议。

### 6.2 大键与执行代价：拆分比只换命令重要

Big Key 可能是20MB的 String，也可能是含100万小字段的 Hash。两个成本分别是：传输20MB，按1Gb/s有效上界约160ms（忽略协议与排队，实际更慢），即使命令执行很快也可能拖慢网络/客户端反序列化；HGETALL 100万个字段则遍历和构造庞大响应。Redis7.x 核心命令执行通常在主执行线程序列化处理，网络 IO/后台释放线程存在不代表每条大命令可独立并行。避免在请求热路径全遍历。若接口只需要100个商品，缓存分页或单元素而不是整个20MB JSON；Hash 若仅取两个字段，用 HMGET field1 field2，不需要 HGETALL。时间复杂度 O(1) 的 GET 也不代表返回大值的网络/内存开销 O(1)。

以下为受控测试/诊断命令形态，不在生产批量执行：

~~~text
MEMORY USAGE demo:huge
HLEN demo:hugehash
HSCAN demo:hugehash 0 COUNT 100
SCAN 0 MATCH app:prod:7:s2:* COUNT 100
~~~

SCAN 在一次调用返回 nextCursor 和 keys，直到 cursor=0 才完成一轮；中间可返回空列表且 nextCursor非零。COUNT 是工作量提示，紧凑编码的小集合可一次全返回，并非恰好100。一次完整遍历对全程一直存在的成员有返回保证，可能重复；迭代期间新增/删除不保证返回，非一致快照；调用侧幂等处理并限速，Cluster 7.x 需按节点扫描，不等于一个节点扫全局。KEYS pattern 一次扫描键空间，容易长时间阻塞执行，不在大生产实例随意使用。大键删除可选 UNLINK（4.0+），键名立即从键空间移除，再将昂贵的内存释放延后/后台执行；DEL 典型同步释放复杂对象（也受 lazyfree 配置影响）。UNLINK 不是解决回收瞬时内存、后台 CPU、复制或大响应的万能办法；需要看 lazyfree_pending_objects、内存及延迟。根治是键值大小上限、分页、按数据生命周期拆分及容量监控；不能用全量清缓存解决一个大键问题。

### 6.3 Expiration（时间过期）与 Eviction（内存淘汰）

假设某纯缓存实例 maxmemory 预算可容纳3个等大小对象 A、B、C（实际内存按字节，三项仅模型），A无TTL，B剩200s，C剩20s。当新 D 写入需腾出一个：

| Redis7.x 策略 | 候选范围与选择理念 | 可能结果/边界 |
|---|---|---|
| noeviction | 不通过淘汰腾空间 | 新增内存的写可能 OOM 拒绝，读仍可用；不等于物理内存无限 |
| allkeys-lru | All keys，近期少访问 | A/B/C 都可能被选，真实 Redis 近似采样非精确 LRU |
| allkeys-lfu | All keys，较低访问频率 | 长期热点优先存活，计数近似且随时间衰减 |
| allkeys-random | All keys 随机 | 均匀工作集可考虑，热点也会被淘汰 |
| volatile-lru / volatile-lfu / volatile-random | 仅有TTL的 B,C | A 无过期不是候选，均无TTL时可能像 noeviction拒绝写 |
| volatile-ttl | 有TTL且偏向较短剩余时间 | C更可能先出局；不等于严格FIFO或最优命中率 |

策略候选还可能包含其他真实键、近似算法有采样差异，不能从上述小表预言 Redis 实际一定删除哪一个。若 A 是不可丢的业务锁或版本水位，allkeys 会破坏状态假设；volatile 也不保证锁有TTL不被淘汰。不要把可靠业务权威与可淘汰缓存混放同一 maxmemory 失效域；按数据性质拆实例而非只换策略。TTL没到的键仍可能被淘汰，物理过期也不等于 OOM。负键无限增加会挤正键。TTL过短反复回源，过长提高占用和旧值风险。使用 MEMORY USAGE 取样，不以 JSON 字节直接估算总空间。

容量估算例：宿主可用8GiB，假设 p95 单对象（含键/元数据）实测约2KiB，计划200万对象约3.81GiB，仅执行容量估算；预留OS、复制/AOF缓冲、客户端、碎片和峰值余量。例如 maxmemory 5GiB，另预留3GiB并通过 INFO memory、used_memory_rss、mem_not_counted_for_evict 与实际复制或重启峰值确认够不够。maxmemory不是整个进程RSS硬上限；部分缓冲不计入淘汰计算，碎片会抬高RSS，还需看宿主或 cgroup OOM。成本上，复制两份存储可能近似双倍数据内存，20实例各500MiB L1 又合计约10GiB，需与省下的 DB CPU/延迟比较，不以最高命中率为唯一目标。

## 七、正确性与锁：键范围、租期、所有权、源版本互不替代

### 7.1 缓存键与权限模型

假设租户7、8都有 id=42，但名称不同。如果键 product:42，租户7第一次缓存 "Cup"，租户8请求命中返回 "Cup" 而不是自己的商品。这是对象身份冲突，不是靠缩短TTL解决。使用 app:prod:7:s2:product:42（从已认证上下文提取租户，不能信任任意 URL tenant 参数）；如果公共商品基础数据与用户折扣分属不同权限边界，则可缓存基础公共部分，折扣放到受控身份/价目表版本的键或每次独立查证。缓存完整 API 响应时必须包含所有改变语义的维度。例如 locale en 和 zh、相同词但 page=1/page=2、排序列与过滤集合，不规范化参数会让同一含义有多个键或不同含义撞键。对字段规范化、明确顺序/编码和长度上限，必要时将规范化查询哈希化；绝不把 bearer token/敏感明文直接写入 Redis key/日志。即使 key 中含 user ID，也不能省略权限检查。

版本升级：旧应用 v1 只识别 price 字段，新应用 v2 使用 price_minor 与 currency。若共用 K，新应用解码旧值把缺 price_minor 默认0，将出现错误报价。应使用 s1/s2 命名空间和明确定义的 schema 校验，在滚动部署期间维护两个版本的失效或保证旧应用只读取旧格式、对新变更仍按明确预算；需要为共存内存和冷启动限速。解码异常记录兼容故障（不能吞成空结果），受控回源重建；禁用来自缓存的不受控任意 Java 对象反序列化。对于授权撤销，t0 用户A有访问权且缓存授权结果，t1 DB撤权，t2 A访问仍可能命中过去的授权。业务需立即撤权时不能仅凭 300s TTL，必须权威验证或有可证明的撤权版本/一致协议。缓存访问 Redis ACL/网络/TLS 权限应按应用与运维职责最小化，防止把缓存当敏感数据旁路。

### 7.2 Redis 租约获取与释放：随机 owner token 的范围

Lease（租约）是带截止时间的临时占用权，不是永久互斥。Redis7.x 获取方式在测试前缀下如下（未真实连接 Redis）：

~~~text
SET lock:{7:42} token-A NX PX 3000
# OK；NX 表示仅键不存在时设置，PX=3000毫秒
SET lock:{7:42} token-B NX PX 3000
# 如果A尚未过期 -> nil
PTTL lock:{7:42}
# 剩余毫秒数；-1无TTL，-2不存在
~~~

token-A/B 是讲解占位符；生产每次尝试产生新的高熵随机值（如 UUID.randomUUID），不可重复使用机器名或线程名。SET NX 与 TTL 同一个命令，不能 SETNX 后分开 PEXPIRE，否则进程崩溃可能有永不释放锁。释放错误时序：

| t(ms) | A | B | 锁 |
|---:|---|---|---|
| 0 | SET成功 | | A，到3000过期 |
| 2990 | GET读A，准备DEL后暂停 | | A |
| 3001 | | SET成功 | B，到6001过期 |
| 3002 | A 恢复、DEL→1 | | 空（误删B） |

改为 Lua 原子“比较并删除”：

~~~lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
~~~

CLI：`redis-cli --eval release.lua 'lock:{7:42}' , token-A`，或 EVAL script 1 lock:{7:42} token-A。脚本执行时若当前为B，返回0，B锁仍存在；若A仍持有，返回1。释放重复执行第二次返回0。续期同理必须原子比较 owner 后 PEXPIRE，不能直接延长任何已有锁。但自动续期线程可能 GC/调度暂停、网络中断、Redis切换；延长期限不是安全证明。锁获取请求 timeout 可能服务端已执行，调用方不应假设自己获得或没获得；在不确定时不要启动排他工作，保留该尝试的 token 并可做尽力比较删除/等待租约自动结束，绝不能 unconditionally DEL。释放超时也同样结果未知，重试只能带同 token。

### 7.3 租约还不能阻止旧持有者写入；fencing 与源版本不同

另一个独立时间线（假设 primary 稳定）：A在t=0拿到3s租约、读 DB v7后停顿；W提交v8，B在t=3001获新锁，读取v8并回填；A在t=4000醒来。A 原子比较删除会失败，但如果先无条件 SET cache v7，再释放失败，仍把 v8 覆盖。若同时使用前述水位协议，可以在同一 Lua 开头加入同槽锁判断：

~~~lua
-- 作为fill.lua的前置检查，KEYS[3] 是 lock:{7:42}
-- ARGV[4] 是本租约的随机token，随后继续2.3的floor与版本逻辑
if redis.call('GET', KEYS[3]) ~= ARGV[4] then return -2 end
~~~

注意只检查 owner 无法防 A 在有效租期内加载的源快照早于已知版本，也无法与 DB 操作构成原子临界区；只检查版本无法限制两个拥有同一 version 的加载者或副作用。因此在缓存重建中可接受重复工作但对旧数据采用 version 条件，若依赖 owner 则与回填同槽同脚本检查，不在客户端 GET 与 SET 两段间做可竞态判断。Redis failover 异步丢锁：P 接受 tokenA，尚未复制给 R 就崩溃，提升的 R 没锁、B成功，A可能仍处理；即使未到租期也会双持。WAIT 减少概率但不承诺共识互斥。

Fencing Token（栅栏代次）是可排序且不倒退的所有权，例如 A=101，B=102。接收端（权威 DB）在接受新代次时原子拒绝低代次。示例每个 epoch 只允许一次资源写（不是完整多写租期协议），表 resource(id, value, last_fence)，初始 id=42,value=100,last_fence=100：

~~~sql
UPDATE resource SET value=:value, last_fence=:token
WHERE id=42 AND last_fence < :token;
~~~

B携102改value=120成功，last_fence=102；A携101改110时零行，不能覆盖。若A在B首次写之前101成功，锁的过期本身并未使 DB 知道新代次；需要在接管时先通过权威资源推进/安装 epoch，再让新持有者工作，或明确仅将下游接受更高令牌后拒旧作为保证。若同持有者多次写，要设计 token 等于已安装 epoch 的授权协议、每步幂等键/序号及资源并发规则，而不是把上面的严格小于直接套用所有写。令牌分配必须在实际故障模型中单调且持久，普通异步复制 Redis INCR 可能丢已确认递增而倒退；随机 owner token 无大小顺序。源 version（商品变更序号）也不是 fencing（处理者所有权序号）：B可持102却从落后的只读库读v7，仍不能覆盖v8；因此两个检查保护不同条件。资金、库存唯一性等关键不变量要由数据库事务、持久幂等键和约束保证，缓存租约不作为唯一防重复执行措施。

状态模型实际执行（离散时序，不执行 Redis/Lua/SQL，不验证真实网络与故障切换）：

~~~python
lock = 'A'
observed = lock  # A GET
lock = 'B'       # A过期后B成功
assert observed == 'A'
# 错误释放：
bad = lock
bad = None
assert bad is None
# 安全释放：
def release(current, token):
    return (None, 1) if current == token else (current, 0)
lock, n = release(lock, 'A')
assert (lock, n) == ('B', 0)
lock, n = release(lock, 'B')
assert (lock, n) == (None, 1)
last, value = 100, 100
def write(token, x):
    global last, value
    if token <= last: return 0
    last, value = token, x
    return 1
assert write(102,120) == 1
assert write(101,110) == 0 and value == 120
print("owner model: late release rejected; fencing: 102 accepted, 101 rejected")
~~~

## 八、完整读取策略与写入失效的恢复协议

### 8.1 Java 后端端到端状态机：必须为每个等待出口给出答案

使用商品42、one read deadline=200ms、cache timeout≤20ms；single-flight 采用4.2的共享任务，但实际 loader 应确保执行前重查缓存和权威读。下述伪代码不绑定 Jedis/Lettuce 或 Spring Cache；按权限及读级别分组，例如同一商品公共浏览和保证 minimumVersion=8 的读不能盲目复用未承诺v8的任务；可将一致性需求纳入 flight key，或回调后重新检查版本并在剩余预算内权威查询。所有返回都校验授权范围、硬截止和最低版本。

~~~text
readProduct(auth, id, minVersion, deadline):
  validate id/authorize scope; normalizedKey = tenant+schema+entity+id
  if acceptable L1 (including version & age): return it
  if breaker allows:
      try GET or versioned read Lua, within min(20ms,remaining)
      if acceptable VALUE before soft: return
      if acceptable short NOT_FOUND: return 404 (only if minVersion absent)
      if VALUE stale but within hard and policy permits:
          schedule bounded flight refresh if budget/queue permits
          return stale with age/appropriate contract
      if wrong type/deserialization/error: record error distinct from nil
  if Redis failed and acceptable stale local result: return per policy
  register/join flight(normalizedKey, consistencyClass); each caller waits own deadline
  leader (bounded worker) uses its own maximum execution budget:
      ownedLease = none; backendPermit = none
      try:
          if shared cache available:
              recheck acceptable fresh value -> if hit, finish with it
          if Redis healthy:
              attempt lease with unique token and finite timeout
              acquired -> ownedLease = token
                          recheck fresh value -> if hit, finish with it
              denied/unknown -> bounded jittered recheck until deadline
                   if no acceptable result: reject (do not bypass healthy lease)
          else: continue without Redis lease
          admit backend using total rate & concurrent work limits
              refused -> explicit overload (e.g. 503 with retry policy)
              allowed -> backendPermit = acquired
          query authoritative DB with remaining duration
              found -> if within observation deadline, best-effort conditional fill
              confirmed absent -> optional short negative fill (scope + absolute expiry)
              timeout/error -> dependency failure, not NOT_FOUND
      finally (all paths incl. early recheck hit):
          if backendPermit: release concurrency permit only on actual backend
                            completion or confirmed cancellation (rate token spent)
          if ownedLease: release by atomic owner check within bounded time
          complete shared Future with chosen result/failure; clear registration
      executor rejection before leader runs -> exceptional completion & clear registration
  caller validates shared result (minVersion, deadline, age) or chooses allowed fallback
~~~

所有实际 DB load 共用总预算，包括缓存错误、Bloom 可能存在候选、负结果确认、预热、陈旧刷新与异步恢复。 Backend limiter must still function under Redis outage as 5.2 specified. If background uses semaphore but front reads bypass it, DB admission is not a real bound. Rechecking before load reduces duplicate work; if no acceptable old value and leases fail, the policy explicitly returns unavailable instead of treating miss as not-found. Shared task timeout is bounded by loader configuration; one caller's 200ms timeout does not cancel other callers. A caller requesting an unavailable minVersion cannot receive previously cached stale data just for high availability. Redis SET fill failure is counted independently from successful DB read, while writes invalidate reliably (§8.2). For detailed retry classifications see [超时、重试、熔断、隔离与限流](../05-后端性能与可靠性/03-超时、重试、熔断、隔离与限流.md).

### 8.2 Outbox 事务发件箱：失效意图必须与源版本一起提交

在同库编写以下 PostgreSQL 17 教学事务，product 按第一节模型、cache_outbox(event_id text PRIMARY KEY, tenant_id bigint, product_id bigint, source_version bigint NOT NULL, processed boolean NOT NULL DEFAULT false)。源 version 每次被保护更新递增，使用权威的 UPDATE RETURNING；假设操作已通过权限与业务验证：

~~~sql
BEGIN;
UPDATE product SET price_minor=1200, version=version+1
WHERE tenant_id=7 AND id=42 AND version=7
RETURNING version;
-- 应用确认恰好一行且实际返回8，否则回滚。
INSERT INTO cache_outbox(event_id,tenant_id,product_id,source_version)
VALUES ('cache:7:42:v8',7,42,8);
COMMIT;
~~~

同事务保证 DB v8 与待失效记录一起可见。异步 worker 领取待发事件，按稳定对象键执行重试幂等 DEL 或 2.3 invalidate(8)，确认成功后再标 processed；遇 floor 缺失返回 -1 进入当前 generation 重建/重试流程，不能当普通成功。若 worker 在 Redis 操作成功、数据库标记前崩溃，事件会重复处理：简单 DEL 重复无数据写错但可能误删一个已新鲜回填的 v9，水位条件 invalidate(8) 对 floor9返回0且保留 v9；0表示已知事件不更新，是可确认结果。若 Redis 操作结果未知（连接超时），按同事件重复确认，不能提前标记完成。消费者不能无限阻塞发件箱锁，领取记录/超时接管应该可恢复；详细消息协议在 [Transactional Outbox、CDC 与可靠事件发布](../../05-微服务架构/03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。数据库提交后的普通回调若进程崩溃，回调丢失，不能替代持久发件箱。

| 失败位置 | DB状态 | Cache状态/可见后果 | 恢复 |
|---|---|---|---|
| UPDATE 后，COMMIT 前 | v7，事件未提交 | 原数据可见 | 本地事务回滚 |
| COMMIT 成功，尚未失效 | v8，事件未处理 | 可能缓存v7 | worker稍后恢复，TTL/年龄兜底 |
| Redis确认失效但processed未提交 | v8，未处理 | 数据空或已加载新版 | 重投同ID且按版本处理 |
| Redis故障切换后 floor/data回退 | v8，可能事件已标处理 | 不应假定已永久失效 | 识别代次变更、权威重建/禁止旧代次，兑现强读需查权威 |

若缓存对象是商品详情、分类列表和首页聚合，W 修改类别导致 A/B两个列表及首页相关条目变化，只删 p:42 仍可能展示旧集合。为有限已知依赖写明确失效集合（不同键/slot分别成功跟踪），或使用查询版本命名空间（版本与相应查询状态一致、旧代次停止使用），不容易跟踪的组合查询可短TTL/不缓存；不能对无限搜索组合进行无界 KEYS/DEL。L1 也有自己的副本，使用事件通知可靠性策略、硬截止、不跨代次延长、写后读权威。TTL 不替代可靠 outbox；outbox 也不消除失效积压期间的陈旧，监控 oldest unprocessed age 与业务硬截止。

## 九、故障推演与排障

### 9.1 发布后数据库突然满载

先比较Redis错误、miss、eviction和键空间变化。如果TTL集中到期，检查抖动与预热；如果Redis网络超时，检查重试与熔断；如果键schema前缀升级，全体实例可能冷启动同一批新键。立即限制回源和低价值功能，不先扩大数据库连接并发。

恢复时按热点逐步填充，观察Backend QPS、连接等待和错误率。一次miss数量并不能表示真实回源数量，single-flight后应另统计加载数，才能判断合并是否有效。

### 9.2 命中率很高但p99恶化

p99是99%请求不超过的延迟。检查热分片队列、巨值网络传输、集合命令耗时、客户端连接、反序列化及GC。总集群平均CPU不高，仍可能一个热键把单分片压满。

按请求链路将GET耗时、解码耗时、锁等待与回源分开，采样诊断大键与热点。不要为提高命中率不断拉长TTL，可能让数据更旧、容量更紧而延迟更差。

### 9.3 用户修改成功，却一直读旧值

检查是否数据库尚未提交、失效在提交前执行、旧读晚回填、L1未失效、负缓存遮挡新对象、读副本滞后或键构造遗漏身份/版本。按业务ID与源版本追踪，而不只看“DEL返回成功”。

先让关键写后读走权威结果或最低版本校验，再修复失效与回填协议。全量清缓存可能瞬间冲垮数据库，不能当作无风险常规排障手段。

### 9.4 最小监控面板与演练

同时监控命中/未命中/负命中、实际重建数与合并等待、eviction/expired、内存与RSS、命令尾延迟、热分片、连接与超时、复制滞后、数据库QPS及并发、回源拒绝、陈旧返回年龄、失效Outbox最老年龄。指标要有口径：GET异常不混入正常miss，负命中不混成成功业务命中。

演练至少覆盖同键大量并发、随机不存在键、全批到期、Redis断连、加载者暂停超过租约、旧读晚回填、大键删除及冷启动。验证不只是API还有响应，还要确认数据库未越预算、敏感数据不串用户、旧值不超预算、恢复能逐步收敛。真实成本需结合内存、网络、复制、L1多副本与运维计算。

## 十、面试回答与深入追问

### 10.1 “怎么区分穿透、击穿、雪崩？”

完整回答：“穿透是不存在对象持续回源，我先校验和限流，再对权威不存在做有界负缓存或维护可靠过滤器。击穿是同一热点缺失造成重复重建，用请求合并、短互斥与允许范围内旧值应对。雪崩是大批失效或缓存层故障，用到期抖动、分批预热和高可用降低概率，但最终还要回源预算、熔断与卸载保证数据库存活。三个问题都不能只用一把锁解决。”

追问：“Redis挂了都查库，功能不是更完整？”答：“只有数据库承受得住才可。缓存平时可能屏蔽绝大多数流量，直接放行会把降级变成全站故障。我会按预算保核心、对其他请求返回明确降级或拒绝，并渐进恢复。”

### 10.2 “Cache Aside怎样保证一致性？”

完整回答：“常见先提交库后失效缓存只能降低窗口，并非强一致。旧读可在失效后回填旧值，失效也可能丢。我先约定陈旧预算，用持久失效与TTL兜底；若要求更严格，需版本水位和条件回填等协调，关键写后读则返回已提交结果或查权威来源。所有L1、负缓存与副本滞后都应计入。”

追问：“延迟双删能保证吗？”答：“只能降低特定时序的概率，不能覆盖无界暂停和失败。若业务必须保证，应改变协议或读路径，而非挑一个看似足够长的睡眠时间。”

### 10.3 “Redis锁拿到了就能防重复扣款吗？”

完整回答：“不能。租约可在GC或网络暂停时过期，旧持有者恢复仍可能执行；异步故障切换也影响互斥。随机持有者标识和原子比较删除只防误删，fencing还需接收端可靠拒旧。扣款应有权威持久幂等键与事务约束，缓存锁最多减少竞争。”

追问：“自动续约呢？”答：“续约任务同样会暂停或失联，不能证明永不重叠。需要从业务存储最终写入点阻止旧操作者，或设计重复执行仍安全。”

## 十一、扫雷自测与完整答案

### 11.1 数据库超时可以缓存NOT_FOUND吗？

**不可以。** 超时是未知或依赖失败，不是权威不存在。缓存它会把短暂故障扩大为一段时间的假缺失。只有成功确认不存在才按短TTL缓存，并配创建后失效。

### 11.2 一百万个随机无效ID，用空值缓存就够吗？

**不够。** 每个键只访问一次时几乎无复用，还会消耗内存挤走正缓存。需参数与身份限流、受控负缓存容量，必要时用可靠维护的过滤器，所有放行仍受后端预算限制。

### 11.3 同进程single-flight是否保证全系统只查一次库？

**不保证。** 它仅合并本进程同键工作，多实例、不同键和后台刷新仍可并发回源。可加跨实例协调减少重复，但仍需总回源预算与失败路径。

### 11.4 逻辑过期是否完全消灭冷miss？

**不是。** 首次访问、物理淘汰、Redis重启仍没有旧值可返回。必须保留有界加载、等待与拒绝路径，并限制旧值最长使用时间。

### 11.5 为什么300秒TTL加60秒抖动可能违规？

**如果业务最大陈旧预算300秒，就可能被延长到360秒。** 应在不超上限的区间抖动，并把其他同步与副本延迟计入。抖动解决到期分散，不能修改业务承诺。

### 11.6 DEL成功为何仍读旧值？

**旧读可能更晚回填，或旧值来自L1/副本/负缓存。** 删除成功只证明那一时刻的键操作，不证明所有并发与副本都已同步。需按版本与时序定位，关键路径用权威读取或条件协议。

### 11.7 锁持有者A可否先GET确认再DEL？

**不能作为安全释放协议。** GET后锁可能到期并被B取得，DEL会删B的锁。应原子比较token再删除；即使安全释放，也不阻止A在租约失效后的旧写入。

### 11.8 随机token是否就是fencing token？

**不是。** 随机token用于区分持有者，fencing需要单调代次和接收端原子拒绝旧代次。生成器与接收端的故障持久性也须证明，不能只在锁库里存一个数字就宣布安全。

### 11.9 SCAN的COUNT=100是否每次恰好100条且无重复？

**不是。** COUNT是提示，可能返回不同数量，完整迭代也可能重复，变化集合不提供固定快照。调用方需处理重复与更新语义，并限制整体扫描成本。

### 11.10 多可用区是否意味着Redis故障无需DB保护？

**不是。** 网络、配置、热键、冷启动和共同失效仍可能发生，复制与切换也存在边界。必须演练整体不可用、限制回源，并验证渐进恢复，不能只检查有几个副本。

## 十二、速记、验证边界与一手来源

- Cache Aside写库后失效是常用模式，不是强一致证明。
- 不存在、未命中、依赖故障必须分开；穿透防御也要防负键容量攻击。
- 合并减少重复工作，锁减少竞争，总预算控制不同键与不同实例的总压力。
- 抖动防集中到期，逻辑过期换有限陈旧；整体故障仍靠熔断、隔离与卸载。
- 热键看单分片，大键看执行/网络/回收；TTL未到也可能被淘汰。
- owner token防误删，fencing防旧持有者写入，源版本防旧数据回退，三者不相同。

命令和伪代码为教学材料；未运行Redis实例、Java客户端集成、故障切换或负载实验，不宣称真实并发与性能目标已验证。正文逐节检查了原主题覆盖、策略边界、失败时序、命令参数及全部问答；独立状态/算术检查只能验证推理，不能代替真实服务测试。

一手来源供核验与可选追溯：

- [Redis Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)：maxmemory、淘汰策略与容量边界。
- [Redis Distributed Locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)：租期、持有者比较释放、故障假设与fencing提醒。
- [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)：复制、滞后与故障切换范围。
- [SCAN](https://redis.io/docs/latest/commands/scan/)、[UNLINK](https://redis.io/docs/latest/commands/unlink/)：增量遍历语义与异步释放；分别自Redis2.8/4.0起提供，具体选项按部署版本核对。
- [SET](https://redis.io/docs/latest/commands/set/)、[EVAL](https://redis.io/docs/latest/commands/eval/)：NX/PX及脚本原子执行。本文采用基础Lua比较删除，不依赖较新解锁专用命令。
