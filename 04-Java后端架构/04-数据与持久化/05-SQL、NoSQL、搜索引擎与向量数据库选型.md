# 05. SQL、NoSQL、搜索引擎与向量数据库选型

> 学完后应能从一个请求推回数据布局、索引、锁/事务边界与失败结果：给定订单和明细，推断哪些修改可以一起提交；给定分区键和流量，计算扇出；给定文档与查询，手算倒排候选和向量排序；面对异步索引乱序、撤权和重建，设计不会回退的读模型。最后根据实测约束选择最少且足够的存储引擎。
>
> 产品基线：PostgreSQL 17、MongoDB 8.0、DynamoDB 单区域表、Cassandra 查询驱动模型、Elasticsearch 8.19、pgvector 0.8.0；具体不是所有 SQL/NoSQL 产品的共同保证。所有数据、负载、时间线都是教学假设。实验与未执行范围见末尾。

## 一、先写访问契约，再讨论产品

### 1.1 一个实体有多种访问模式，不等于需要多个权威存储

以采购平台为例，下面是同一个系统的不同请求。权威来源（System of Record）指可以据其结果确定业务事实的记录，而派生读取结构（Read Model）是为特定查询构造、允许从源重建的数据。

| 操作 | 输入与输出 | 正确性/新鲜度约束 | 访问代价的关键 |
|---|---|---|---|
| 创建订单 | tenant=7, externalNo=X1, 两条明细，返回 orderId=101 | 订单与两条明细要么都提交要么都不提交；同租户 X1 唯一 | 事务覆盖哪些键、并发冲突如何仲裁 |
| 客户订单列表 | tenant=7, customer=9, 最近 20 条 | 不串租户，确定排序，游标连续 | 能否用有序索引定位而非扫全表 |
| 商品检索 | “java book”, brand=B | 相关性排序、品牌聚合；假设允许落后 5 秒 | 词项倒排、过滤与跨分片归并 |
| 语义检索 | “怎么解决连接耗尽”，top 5 | 必须授权；近似质量可测，未找到不意味着不存在 | 距离度量、候选数、过滤选择性 |
| 设备指标 | device=D1, 最近 15 分钟 1min 平均温度 | 原始点保留 7 天，小时聚合保留 90 天 | 按时间范围扫描，标签索引与压缩 |

不变量（Invariant）是任何合法业务状态都必须满足的谓词，例如订单号唯一。它不是“所有读必须最新”的同义词：可以允许搜索晚 5 秒，不能允许两个有效订单共享一个业务号。选型第一步是将这些不变量与读写边界写出来。

假设每秒 200 个创建订单，每单 1 个头和 2 个明细，就是至少 600 次行插入/秒（尚未计索引、outbox、库存更新、WAL 和副本流量），不是 200 次存储写。每天 1,000 万条搜索访问均匀时约 116 请求/秒，但某 10 分钟内若 100 万条便是约 1,667 请求/秒。容量测试必须使用峰值、请求尺寸、热点租户、更新/查询并行，而非仅凭平均 QPS。p99 是 99% 的观测请求不超过的延迟值，失败和超时必须分开计数，不能删除慢请求美化数字。

恢复契约也是输入：若订单已确认便不能接受故障后消失，必须按实际故障范围检验提交持久性与复制（不能仅靠异步备份）；假如派生索引允许重建，RPO（可接受丢失的时间窗口）可按源与重放水位确定，RTO（可接受不可用时长）则取决于回填吞吐与积压。节点故障、整区域故障与误删不能用同一个成功读写测试证明。

## 二、SQL：把业务约束交给共享的事务与索引

### 2.1 主键、唯一键、外键、CHECK 各保护什么

以下 SQL 是 PostgreSQL 17 基线（刻意用跨产品常用类型；例中时间是固定格式且假设同一时区，生产应根据时区契约使用 timestamptz）。假设已有当前租户身份由认证层提供，而不是信任请求传入的 tenant_id。

~~~sql
CREATE TABLE purchase (
  id BIGINT PRIMARY KEY NOT NULL,
  tenant_id BIGINT NOT NULL,
  external_no TEXT NOT NULL,
  customer_id BIGINT NOT NULL,
  created_at TEXT NOT NULL,
  UNIQUE (tenant_id, external_no)
);
CREATE TABLE line (
  order_id BIGINT NOT NULL REFERENCES purchase(id),
  line_no INTEGER NOT NULL,
  sku TEXT NOT NULL,
  qty INT NOT NULL CHECK (qty > 0),
  PRIMARY KEY (order_id, line_no)
);
CREATE INDEX ix_customer
  ON purchase(tenant_id, customer_id, created_at DESC, id DESC);
~~~

id 是系统内全局唯一标识，(tenant_id, external_no) 才是此业务的幂等业务键；(order_id,line_no) 不允许同一订单两个第 1 行。外键拒绝没有订单头的明细，但不会自动证明一张订单至少有两条明细；后者由创建逻辑在提交前校验。CHECK 保护单行数量正数；SQL 三值逻辑中 NULL 不一定使 CHECK 失败，所以还要 NOT NULL。它也不能代表跨行库存总量约束。

初始表为空，业务创建 101。应用依次执行 BEGIN、INSERT purchase VALUES(101,7,'X1',9,'2026-12-01T10:00:00')、INSERT line VALUES(101,1,'A',2)、INSERT line VALUES(101,2,'B',0)。最后一步违反 CHECK。PostgreSQL 普通事务此时进入失败状态（除非用 savepoint 恢复），应用应 ROLLBACK；表中订单和明细均为 0 行。把最后 qty 改为 3 再从 BEGIN 执行并 COMMIT，结果为 1 个头、2 条明细。

两个请求 T1/T2 在另一次重置为空表的实验中都创建业务号 X1，id 分别 101、102：

| 时序 | T1 | T2 | 结果（PG 默认 READ COMMITTED，立即唯一约束） |
|---|---|---|---|
| t0 | SELECT X1 → 无 | SELECT X1 → 无 | 单纯检查无法排他 |
| t1 | INSERT X1 成功，尚未提交 | | 唯一索引中存在未提交冲突 |
| t2 | | INSERT 同一租户 X1 | 等待冲突事务结局 |
| t3 | COMMIT | 返回 unique_violation（23505） | 只有 T1 的订单合法 |
| 变体 | ROLLBACK | 可继续尝试插入并提交 | 若无其他冲突，T2 获得业务号 |

在 PostgreSQL 可用 INSERT ... ON CONFLICT (tenant_id, external_no) DO NOTHING RETURNING id；返回 0 行表示不是新建，另查现有记录并比较原始业务请求是否相同，不能将不同 payload 误判成幂等成功。若进程在 COMMIT 后、响应前崩溃，客户端用同一外部号重试仍能找到 101。若把订单头和明细拆到不同数据库，外键和本地事务不再覆盖这条链，必须再设计操作状态和补偿；“支持事务”还需明确跨表、跨分片与隔离边界。

### 2.2 Join 与有序索引：为什么关系库可以高效处理变化中的查询

补充数据（101 已有效提交）：

| id | tenant_id | external_no | customer_id | created_at |
|---|---:|---|---:|---|
| 101 | 7 | X1 | 9 | 2026-12-01T10:00:00 |
| 102 | 7 | X2 | 9 | 2026-12-01T11:00:00 |
| 103 | 7 | X3 | 9 | 2026-12-01T11:00:00 |
| 104 | 8 | X1 | 9 | 2026-12-01T12:00:00 |

~~~sql
SELECT id, created_at FROM purchase
WHERE tenant_id=7 AND customer_id=9
ORDER BY created_at DESC, id DESC LIMIT 2;

SELECT p.id, l.sku, l.qty
FROM purchase p JOIN line l ON l.order_id=p.id
WHERE p.id=101 AND p.tenant_id=7
ORDER BY l.line_no;
~~~

第一个查询输出 103、102；ix_customer 的前缀先限制租户/客户，后缀按时间和 id 降序；LIMIT 2 可提前停止匹配索引扫描，不必强制排序所有客户记录。第二个查询输出 (101,A,2)、(101,B,3)：主键找到订单，明细主键以 order_id 为前缀可定位其明细。优化器可选择 Nested Loop、Hash Join 或其他路径，不保证给定 SQL 必用某算法；用 EXPLAIN (ANALYZE, BUFFERS) 对只读测试查询观察真实行数、扫描、排序与 I/O（ANALYZE 会实际执行）。小表顺序扫描可能比索引好。Join 不天然慢；若应用循环查询列表中 100 个订单的明细，N+1=101 次请求往返，通常先比较单条 Join 或批量 IN，控制结果行数。

第二页不是 OFFSET 2 的唯一方案：

~~~sql
SELECT id, created_at FROM purchase
WHERE tenant_id=7 AND customer_id=9
  AND (created_at,id)<('2026-12-01T11:00:00',102)
ORDER BY created_at DESC,id DESC LIMIT 2;
~~~

返回 101。若只用 created_at < 上一页最后时间，而第一页 size=1 返回 103，则同时间的 102 会被跳过。游标需完整排序键；连续页不代表跨请求固定快照（修改排序字段仍可能跨页移动）。例中 SQLite 3.55.0 实验启用外键并验证失败回滚、唯一冲突、第一页/第二页及覆盖索引计划；它不是 PostgreSQL 并发/执行计划实测。

### 2.3 PostgreSQL/MySQL 的起点及扩展边界

结构变化小部分字段时，PG jsonb 可以承载供应商额外认证信息，核心 ID、金额、唯一约束仍为类型明确的列。已知频繁 JSON 查询可为具体表达式或合适的 GIN 索引建索引；不为每个动态字段都建索引。JSON 不消灭关系约束，也不能替代 schema 演进。

当一次列表读 20 条过慢，先检查执行计划、连接池等待、扫描行数、锁等待、测热点与 p99。选到合适索引/批量 API 后才评估：

| 手段 | 改变什么 | 不会自动解决什么 |
|---|---|---|
| 主库+异步只读副本 | 把部分读移走；主库提交后副本尚未回放可能读旧 | 一个库存行的并发扣减；读后写安全 |
| 按月 RANGE 分区 | 当 WHERE 命中月份边界可排除其他分区；归档可按分区 | 多台机器水平写扩容；跨月份全局唯一键（PG 分区表唯一约束需含全部分区键） |
| 按 tenant 路由到独立实例 | 例如 8 个租户分片各承担不同业务数据 | 单大租户热点；无路由键的广播查询；跨分片原子事务 |
| 列式分析引擎/物化聚合 | 例如只扫描销量/日期而不读整行备注；隔离报表 | 交易约束与最新余额判断 |

一个 50M 行订单表的“按订单号查一条”与“扫描 50M 行按 SKU 汇总”是不同负载，分析数据库按列压缩和扫描的优势不能推导出更适合逐笔交易。SQL 支持水平扩展的多种拓扑；是否划算取决于写热点、跨分片查询、回滚/迁移与操作成本，而非 SQL 语法。PG/MySQL 的锁、JSON、复制细节也不同，详细 SQL 执行、隔离和事务实验在同目录 01–03 节。

## 三、Key-value 与 Document：从键路由和聚合写入出发

### 3.1 Key-value：单键可定位不代表任意字段可定位

键值存储提供键到值的映射；单键访问通常可按 hash/路由查找。Redis 的 GET/SET、DynamoDB 的 GetItem/PutItem 并非相同持久性契约：缓存丢失可能只是回源，权威业务项丢失不可接受。下例使用 DynamoDB 单区域表 Transactions，键为 PK（分区键）+ SK（排序键）：

| PK | SK | amount | state |
|---|---|---:|---|
| T7#C9 | 2026-12-01T10:00#101 | 120 | PAID |
| T7#C9 | 2026-12-01T11:00#102 | 80 | NEW |
| T7#C9 | 2026-12-02T09:00#103 | 90 | PAID |
| T8#C9 | 2026-12-01T10:00#201 | 300 | NEW |

以下为 DocumentClient 风格请求参数（普通 JSON 值；SDK v3 DynamoDBDocumentClient 会负责 marshalling，非底层 AttributeValue JSON），教学，不发云请求：

~~~json
{
  "TableName":"Transactions",
  "KeyConditionExpression":"PK = :p AND begins_with(SK, :d)",
  "ExpressionAttributeValues":{":p":"T7#C9",":d":"2026-12-01"},
  "ScanIndexForward":false
}
~~~

Query 先用 PK 等值定位键范围，再按 SK 前缀裁剪并逆序读，输出 102、101。若要只 PAID，添加 FilterExpression "#s = :paid"、ExpressionAttributeNames {"#s":"state"} 和值 ":paid":"PAID"，输出 101，但已经读过 102。FilterExpression 在读取一页后应用；因此一页 Items 可能为空而 LastEvaluatedKey 仍存在，不能将空页当结束。按 amount>100 横跨全部客户无法用这张表的 KeyConditionExpression，可能 Scan 或为明确访问模式设计另一索引，索引增加写入、存储和可能的延迟。

假设初始没有 (T7#C9,...#101)，两个 PutItem 并发。默认同一个完整键会覆盖旧项。使用 ConditionExpression "attribute_not_exists(PK)" 的条件写，针对完整 PK/SK 定位的那一项检查，只有一个创建成功；失败返回 ConditionalCheckFailedException，不需要先 Get 再 Put 竞态。注意它不是整个 PK 下不存在任何 item，也不能保证不同 SK 的 externalNo 唯一；后者需专门的唯一键记录与 TransactWriteItems，或调整业务键模型。

写入成功后 GetItem 默认可能看到更早已提交值，设 ConsistentRead=true 可在同区域主表读到此前成功更新（不是锁，读后仍可能被别人写）。GSI（Global Secondary Index，全局二级索引）只支持最终一致读取；在主表强读不能让 GSI 立即同步。DynamoDB 支持多项事务，不要把 NoSQL 定义成无事务；细节和跨区域模式分别核验，参阅 [AWS DynamoDB 专章](../../07-AWS云架构/04-存储与数据库/04-DynamoDB分区键、GSI、容量模式与Global-Tables.md)。

### 3.2 分区键的关键是访问分布，不是键数量

假设设备 D1 一天有 1,000,000 个事件，每条 500 byte（不计索引/存储开销），另有一百万个几乎不活动的设备。若 PK=deviceId，D1 的 500 MB/天和集中写入可能压在有限路由范围，不能因为“键有一百万”就判断均匀。设计 PK=(device,day,bucket) 其中 bucket=hash(eventId) mod 4，SK=(eventTime,eventId)。均匀散列假设下每桶约 250,000 条/125 MB/天；七天查询要读 28 个逻辑键范围、执行有序归并和维护各范围分页游标，而不是一次 Query。实际物理分区由具体系统决定；4 个逻辑桶不保证恰好 4 台机器。

举例同一天四桶最后两条时间戳秒值：b0=[12,10], b1=[15,7], b2=[14,11], b3=[13,9]。全局 top3 是 15、14、13（不是取任意一个桶 3 条）。先取每桶堆顶，选全局最大，再推进该桶下一项；需读取四个桶并保存各自进度。某桶超时无法保证 top3 完整；返回 partial 必须显式标注，不能悄悄把缺桶视为空。

如果所有请求更新同一设备的同一个计数器，把事件按桶分散无助于这个共享行。可分桶计数并求和，但牺牲即时全局原子约束；若要求“全局余额不能负”，不能直接这样重写。逻辑分区扩容还需要旧版本键的读写路由、回填和去重，哈希桶数不是随意修改的参数。

### 3.3 文档聚合：MongoDB 单文档更新与引用的区别

假设采购单的明细上限 20，读列表总是一起取得头和明细，成交价格/送货地址是历史快照。可将其作为一个 document：

~~~json
{
  "_id":"7:X1",
  "tenantId":7,
  "state":"NEW",
  "version":1,
  "lines":[{"sku":"A","qty":2,"priceCents":1000},
           {"sku":"B","qty":3,"priceCents":500}],
  "shippingSnapshot":{"city":"Madrid"},
  "schemaVersion":2
}
~~~

以 MongoDB 8.0 的 mongosh API 为例（未连接执行）：

~~~javascript
db.orders.updateOne(
  {_id:"7:X1", tenantId:7, state:"NEW", version:1},
  {$set:{state:"PAID"}, $inc:{version:1}}
)
~~~

T1/T2 同时支付，都是对同文档的原子条件更新；初始 (NEW,1)。假设 T1 先成功，matchedCount=1, modifiedCount=1，状态变 (PAID,2)；T2 再检查条件时不匹配，matchedCount=0。仅保证数据库状态更新，不保证双方调用外部支付系统恰好一次，必须支付幂等号和对账。若减一份共享库存是独立文档，单文档原子性不涵盖它；MongoDB 副本集/分片集群多文档事务能协调适用修改，却增加事务及跨片成本。不要为了减少一次 Join 永远嵌入变化无限的记录。

比较当前地址和快照：客户 9 从 Madrid 搬到 Barcelona，20 万张历史订单不应被修改其送货快照；若 UI 显示的是客户当前地址，复制在每单意味着更新 20 万处或允许滞后。将当前地址保存在 customers 文档并引用 ID，按需查或 $lookup。将 100 万条评论每条粗估 200 byte 都嵌入一个商品文档，原始数据约 200 MB，超过 MongoDB 单文档 16 MiB 上限且不计 BSON 元数据；可限定展示前 10 条，历史评论以 productId、时间独立索引分页。

### 3.4 灵活 Schema 不等于没有 Schema

假设旧记录 {"schemaVersion":1,"price":"12.50"}，新记录 {"schemaVersion":2,"priceCents":1250}。读 v1 必须按明确币种/精度转换为 1250 分，不能对字符串做字典序金额比较或对缺字段默认 0。迁移顺序：先部署兼容两种格式的读端，再写 v2，分批以版本条件更新 v1（防止覆盖并发新写），对账总额，最后禁旧字段。若金额 "N/A" 无法转换，则隔离失败记录而非伪造价格；数据库可通过 JSON Schema validator 拒绝新格式的错误类型。兼容窗口内索引也需要覆盖实际查询字段，不能期待 v2 字段索引自动包含 v1。JSON 字段 tenantId 用于存储过滤，不等于身份认证；业务权限来自可信主体，不能相信客户端随意指定。

## 四、Wide-column 与 Time-series：写路径、时间窗口和保留期限

### 4.1 Cassandra：分区键路由，聚簇键排序，按查询建表

Wide-column 的含义不是随意增加 SQL 列；以 Cassandra 5.0 的 CQL（Cassandra Query Language）为例，一张表由 partition key 决定数据分布，clustering columns 描述分区内行的排序和主键唯一性。典型用法是预知查询、避免跨大量分区读取。用事件表解释：

~~~sql
CREATE TABLE events_by_device_day (
  device text, day date, ts timestamp, event_id text,
  temp int,
  PRIMARY KEY ((device,day),ts,event_id)
) WITH CLUSTERING ORDER BY (ts DESC,event_id ASC);
~~~

假设 D1 在 2026-12-01 有 (10:00,e1,20)、(10:01,e2,30)、(10:02,e3,25)，D2 有 (10:01,e4,99)。以下 CQL 根据完整分区键定位 replicas，并按聚簇顺序读取时间窗口：

~~~sql
SELECT ts,event_id,temp FROM events_by_device_day
WHERE device='D1' AND day='2026-12-01'
  AND ts >= '2026-12-01T10:00:00Z' AND ts < '2026-12-01T10:02:00Z';
~~~

返回 e2、e1（不含 10:02，不含 D2）。若需求改为“全设备 temp>25”，这个键不能直接支持该访问路径；不能假定 WHERE 任意字段与 SQL Join 同等自由。一般根据新查询建有适当分区键的另一表/选择其他分析引擎。ALLOW FILTERING 可能迫使执行大量过滤工作，并不能修复错误的数据布局；二级索引能力也需按版本、字段分布验证。插入相同完整主键是 upsert，不是新增第二条同键行；不同 event_id 使同一毫秒多个事件可保留。

如果日分区太大，可按小时或散列桶拆；代价正是上一节的查询扇出。温度更新若要同步到两张按不同维度建的表，要记录源事件、重试、对账；一次 CQL batch 的保证与传统关系数据库的任意查询事务不同。Cassandra 支持可调一致性与轻量级事务（LWT），普通读改写不是 CAS。RF=3 且单中心假设，QUORUM 需要两个副本响应；在同一 replica set 上读写都 quorum 形成集合交叠，但不等于任意多行串行化，也不消除时间戳写冲突。不能用“强一致”替代具体 API 与拓扑。

### 4.2 LSM 写入为何适合写密集，为什么读、删除与后台合并仍有成本

LSM（Log-Structured Merge-Tree）通过内存中排序结构和磁盘不可变有序文件处理写入。Cassandra 的典型路径：

~~~text
coordinator -> replicas
每个 replica:
  CommitLog（追加日志，持久性取决于同步配置）
       + Memtable（内存有序状态）
                   |
              flush: SSTable（不可变文件）
                   |
              compaction: 读取多个 SSTable、合并后写新文件
~~~

读时根据分区索引、Bloom Filter（允许假阳性、不允许对已加入键产生假阴性）等减少无关 SSTable 探测，并合并仍可能包含该键的 memtable 和文件中的值。以单 key K、时间戳严格递增且无 TTL 的简化推演：

| 时刻 | 操作 | Memtable | SSTable | 逻辑读取 K |
|---|---|---|---|---|
| 1 | K=20,t=100；flush | 空 | S1:20@100 | 20 |
| 2 | K=30,t=200；flush | 空 | S1、S2:30@200 | 30 |
| 3 | DELETE K,t=300；flush | 空 | S1、S2、S3:删除标记@300 | 不存在 |
| 4 | 压实合并 | 空 | 新文件保留必要删除标记；旧版本可被淘汰 | 不存在 |

不是修改 S1 的随机磁盘位置。t=2 的更新写新版本；读可能需要检查多个文件（read amplification）。Compaction 读旧文件、写新文件（write amplification），额外占 I/O/临时磁盘。若一批 100 MB 新数据在之后一次压实中又写出 100 MB，仅这两次 SSTable 写就 200 MB，不包括 CommitLog、进一步压实和副本；不能用这个示例当实际固定放大倍数。

删除标记 Tombstone 必须能阻止落后副本把旧值带回来。若删除仅在 A/B 上，C 离线仍持有 20@100；在 C 修复前过早清除标记就有旧数据复活风险。按产品 gc_grace_seconds、repair、压实条件治理，不能简单缩短 grace 作为“清磁盘”优化。TTL 过期也可能产生 tombstone，不等于磁盘立即释放。节点崩溃时可重放已持久化 CommitLog；同步模式/确认策略决定未同步写的损失风险。若测量发现读延迟伴随 pending compactions、磁盘空间/吞吐与大量 tombstone 增长，先调整分区、保留、压实方案和 I/O，而不是盲加查询线程。

Wide-column 与列式 OLAP（Columnar Storage）区分：前者重点是分布式键/行布局和预设访问路径；后者主要让聚合只读必要列。即使都处理海量事件，也不是相同 API 或事务模型。

### 4.3 时间序列：按时间裁剪、降采样、迟到与标签基数

时序点可以看作 (seriesKey,timestamp,value)，seriesKey 由 metric name 与标签组合确定。假设 1000 台设备、每秒产生一个温度点，24 小时 8640 万点；原始每点 24 byte 粗估 2.0736 GB/天，不含索引、压缩、复制、元数据。如果按天分块，查询最近 15 分钟通常只访问一个或跨午夜两个时间块，而不是遍历全部保留天数。时间块可用 min/max、时间索引等裁剪；有序点可用时间差压缩与数值压缩（具体实现不同）。

以下使用时间窗数据说明聚合和保留语义，不是专用引擎 API 保证。设 D1：

| ts（同一小时） | temp | 到达时机 |
|---|---:|---|
| 10:00:10 | 20 | 正常 |
| 10:00:40 | 30 | 正常 |
| 10:01:05 | 100 | 正常 |
| 10:00:50 | 40 | 10:02 迟到 |

先按半开区间 [10:00,10:01) 聚合 sum=50,count=2,avg=25；[10:01,10:02) sum=100,count=1,avg=100。前两分钟整体平均不是 (25+100)/2=62.5，而是 (50+100)/(2+1)=50。迟到点到达后，前一窗口变 sum=90,cnt=3,avg=30，总平均 190/4=47.5。如果只保留平均而不保留 count/sum，无法正确组合不等样本数；如果聚合作业在 10:01:00 关闭前窗且永不复算，结果永远漏 40。用允许迟到的刷新窗口或增量修正，迟到超过原始数据保留期必须另外记录和处理。事件时间不等于接收时间；重复采样要明确 ID 冲突采用覆盖还是去重，不能把同一次观测累加两次。

原始点 7 天，分钟/小时 aggregate 90 天：保留作业先验证聚合水位和迟到窗口，再删除已完成时间块。超过 7 天无法重算未保留的细粒度分位数；备份仍可能含已删除数据，要设计备份到期/恢复后重新删除。每设备 3 种测量、4 地区（设备固定归一地区）最多 3000 个实际设备/metric 序列，不是简单把所有标签值的基数相乘；若新增每请求唯一 requestId 且每条点都不同，序列增长近似点数，时间块再好也会造成索引与内存压力。指标用稳定 service、status 等维度，单请求钻取进入日志/trace，而不是把完整 URL/query string 当标签。

## 五、搜索引擎：从原始文本到精确过滤、候选、分面和可见性

### 5.1 倒排索引、Analyzer 和查询类型

Search 引擎的关键不是另一张关系表，而是倒排表（Inverted Index）：字典中每个 term 指向包含该 term 的文档列表，可以附带词频、位置等信息，用于候选与短语判断。Elasticsearch 8.19 示例，假设使用 standard analyzer（此处英文样例经分词小写化）。输入：

| docId | tenant | title | brand |
|---|---:|---|---|
| 1 | 7 | Java book | B |
| 2 | 7 | Java Java guide | A |
| 3 | 7 | SQL book | B |
| 4 | 8 | Java book | B |

分析后位置从 0 开始（教学表示）：

~~~text
java -> 1:[0], 2:[0,1], 4:[0]
book -> 1:[1], 3:[1], 4:[1]
guide -> 2:[2]
sql -> 3:[0]
tenant:7 -> [1,2,3]
brand:B -> [1,3,4]
~~~

查询 "Java BOOK" 也分析为 java、book。AND：交集 {1,4}，再交 tenant=7 得 {1}；OR：并集 {1,2,3,4}，再过滤得 {1,2,3}。短语 "java book" 还要求顺序和位置相邻（这组数据中满足 1,4）；换成 "book java" 词项交集相同，但短语不匹配。中文分词器、停用词、词干和同义词影响字典与位置；新增索引时分词器不能自动修改旧 segments 中的词项，应按实际 mapping/analysis 规则重建或迁移。

BM25 是一种文本相关性评分机制，词出现次数增加通常提升匹配贡献但逐渐饱和；其他条件相同，稀有词通常贡献更大，长度归一化会影响短长文档的比较。doc2 的 java 词频 2 并不能保证 "java book" 查询中排名第一，因为它缺少 book；分片统计、评分参数亦会改变排序。分数不是“回答正确的概率”。

在隔离 Elasticsearch 测试索引可使用以下 mapping（API 请求示例，本轮未连接执行）：

~~~http
PUT catalog_v1
{
  "mappings": {
    "dynamic":"strict",
    "properties":{
      "tenant":{"type":"long"},
      "title":{"type":"text","analyzer":"standard"},
      "sku":{"type":"keyword"},
      "brand":{"type":"keyword"},
      "doc_id":{"type":"keyword"}
    }
  }
}

POST catalog_v1/_analyze
{"field":"title","text":"Java BOOK"}
~~~

逐文档以业务唯一 _id 写入，例如 PUT catalog_v1/_doc/1 后 JSON {"tenant":7,"title":"Java book","sku":"J-01","brand":"B","doc_id":"1"}，其余按上表，补 sku=J-02、S-03、J-04 和 doc_id=2、3、4。查询：

~~~http
POST catalog_v1/_search
{
  "query":{"bool":{
    "must":[{"match":{"title":{"query":"Java BOOK","operator":"and"}}}],
    "filter":[{"term":{"tenant":7}}]
  }},
  "aggs":{"brands":{"terms":{"field":"brand","size":10}}}
}
~~~

待索引 refresh 后，返回 doc 1，分面 B=1；operator 改 or，候选 1、2、3，A=1、B=2（这里说的是小样本精确计数；真实跨分片 terms aggregation 可能存在桶计数误差，需看 shard_size 和误差字段）。过滤不作为文本相关性打分项；必须先限定授权范围，聚合也要在范围内。term 查询的是已索引词项，不对输入做普通全文分析，对 title 使用 term: "Java BOOK" 找不到单一词项；sku J-01 为 keyword 默认保留精确值，term 匹配 J-01，"j-01" 未设置 normalizer 时不会匹配。实际验证可先用 _analyze 看词项；不要拿 LIKE '%java%' 的子串语义推断全文结果。

### 5.2 Mapping、nested、聚合与分页为什么会影响容量

Mapping 规定字段类型与索引方式。动态映射若把用户任意属性名变成字段，十万不同键导致字段元数据膨胀；动态 strict 会拒绝未知字段，适合可控模型，需要通过新版本 mapping 发布。若原字段 long 已写 99，再提交 "free" 可能解析失败；Bulk API 每个 item 都有独立结果，不是 HTTP 200 就表示全批成功。

数组相关条件的典型陷阱：商品 P 的 offers=[{seller:"A",price:100},{seller:"B",price:10}]。普通 object 扁平索引类似 seller=[A,B],price=[100,10]，条件 seller=A AND price<20 可能错误命中 P，但实际上没有 A 的低价 offer。将 offers 映射为 nested；每个元素当作独立隐藏 Lucene 文档，同一 nested query 绑定同一元素：

~~~json
{"query":{"nested":{"path":"offers","query":{"bool":{"filter":[
  {"term":{"offers.seller":"A"}},
  {"range":{"offers.price":{"lt":20}}}
]}}}}}
~~~

此处 seller 需映射 keyword、price long。不会匹配；换 seller=B 匹配。nested 增加索引文档和查询成本；如果不用关联同一元素可保留简单 object，反之不能用假匹配换性能。

分面 counts 按查询命中的完整候选集计算（而非首页 10 条），高基数字段、多个聚合消耗额外资源。分页 from=9990,size=10、5 个分片时，粗略每片要取自身最多 10000 个排序候选并向协调节点合并（最多约 5 万候选，不是只处理 10 个）。若只需向后翻页，PIT（Point In Time，固定搜索视图）+ search_after 用最后一条 sort 值继续搜索；非 PIT 的变动视图会造成重复/遗漏。假设按 (timestamp,doc_id) 排序第一页末项 (10:00,"2")，下一页从完整排序值（使用 PIT 时还带实际返回的 tie-breaker）之后，不能只传 timestamp。PIT 按 keep_alive 保留旧视图/资源，完成后关闭。深分页和复杂查询限制应服务端强制，客户端不直接提交无限 DSL。

### 5.3 写成功、refresh、flush 与同步积压是四件事

Elasticsearch 分片内文档被写入索引缓冲区与 translog，持久化确认受 translog/replica 配置影响；refresh 让新 segment 可由新 searcher 搜索，不等于执行持久 Lucene commit；flush 是 Lucene commit 和 translog 管理相关的操作。近实时索引意味着先写后搜的可见窗口，不代表读不安全或未持久化。

假设商品版本 1 原价 100 已可搜索，数据库在 t=0 提交 v2 价格 80；CDC 在 t=+3s 才处理，索引 PUT 在 t=3.1s 返回，下一次 refresh 在 t=3.8s。如下时间线（假设没有其他更新、正常提供读）：

| 时间 | 主库权威 | 搜索 _search |
|---|---|---|
| 0.1s | v2,80 | v1,100（尚未同步） |
| 3.2s | v2,80 | v1,100（已写索引但未 refresh） |
| 3.9s | v2,80 | v2,80 |

GET 按 _id 默认实时读取与 _search 可见性是不同 API。PUT ...?refresh=wait_for 等待该请求变更可见再响应，通常不要求立刻刷新；refresh=true 主动刷新相关分片，频繁使用导致小 segments/合并开销；默认 false 不要求写请求等待搜索可见。即使 wait_for 解决 0.7s refresh 窗口，也解决不了前面的 3s CDC lag，更不保证端到端 5s SLA；自动 refresh 禁用时等待还可能持续。若用户刚下单搜不到，返回订单创建响应并按权威 ID 读，不应把空搜索结果当不存在或再次创建订单。

搜索引擎很适合作为可重建读模型，但是否适合作为某种业务的主存储取决于其事务、持久、唯一及恢复契约。对于订单与库存跨行不变量，不因“搜索也保存 JSON”而替代交易库。权限与删除不能依赖默认 refresh 周期：撤权后索引可能暂留旧权限，返回内容、摘要、聚合/计数前需要完整授权策略；无法确认时失败关闭。版本拒旧、删除与重建详见第七节。

## 六、向量检索：先掌握距离与候选，再选 Exact、ANN 与过滤方案

### 6.1 Embedding 与距离：同一批向量可以有不同最近项

Embedding 将对象映射为固定维数的实数向量，索引保存数值和指向片段的标识。模型决定空间语义，不是数据库自己理解问题。假设 query q=[1,0,0]，向量 a=[1,0,0]、b=[2,2,0]、c=[0.8,0.6,0]。三个常用度量：

- 点积（Inner Product）：q·v=各维乘积和，越大越相似；a=1,b=2,c=0.8，所以 b 优先。模长会影响值。
- L2 欧氏距离：sqrt(sum((q_i-v_i)^2))，越小越近；a=0,b=sqrt(5),c=sqrt(0.4)≈0.632，a 最近。
- 余弦相似度：q·v/(||q||·||v||)；cosine distance=1-similarity。a=0，b=1−2/sqrt(8)≈0.293，c=0.2，a、c、b；零向量余弦无定义，应按模型/产品拒绝或明确策略。向量全部归一化到单位长度时，L2²=2−2·cos similarity，排序关系一致；不归一化时不能任意换指标。

语义相似不代表事实相同（错误码 E104 与 E140、撤回文档、不同租户）。关键词候选可能优先匹配精确编号，向量候选擅长不同措辞。Hybrid Search（混合检索）可融合两路排序，例如关键词 [A,B,C]、向量 [C,D,A]，采用 Reciprocal Rank Fusion：score(d)=sum(1/(60+rank_d))，A≈0.03227,C≈0.03227 并列、B≈0.01613,D≈0.01613；用稳定 tie-break，不需强行直接相加不在同一尺度的 BM25 和余弦分数。Reranking（重排序）再对有限授权候选做更贵的相关性判断。若两路都没召回 X，重排不能凭空找回 X。详细模型、切分、混合和答案评估在 [RAG 向量与索引策略](../../03-AI全栈架构/02-RAG系统设计/02-Embedding模型、向量数据库与索引策略.md) 及同目录检索章节；本章聚焦存储/索引的机制。

### 6.2 精确 SQL 示例：先限定集合再找最近项

这是 PG17 + pgvector 0.8.0 的三维教学数据，非真实模型输出。原例扩为五条以证明租户过滤不足的问题。

~~~sql
CREATE EXTENSION IF NOT EXISTS vector VERSION '0.8.0';
-- IF NOT EXISTS 不会升级/降级已存在的扩展，先检查实际版本
SELECT extversion FROM pg_extension WHERE extname='vector';
CREATE TABLE document_chunk (
  id bigint PRIMARY KEY,
  tenant_id bigint NOT NULL,
  source_version bigint NOT NULL,
  model_version text NOT NULL,
  content text NOT NULL,
  embedding vector(3) NOT NULL
);
INSERT INTO document_chunk VALUES
(1,7,1,'demo-v1','教学片段A','[1,0,0]'),
(2,7,1,'demo-v1','教学片段B','[0,1,0]'),
(3,8,1,'demo-v1','另一租户片段','[1,0,0]'),
(4,7,1,'demo-v1','教学片段C','[0.8,0.6,0]'),
(5,8,1,'demo-v1','另一租户近似片段','[0.99,0.1,0]');
CREATE INDEX ix_chunk_scope ON document_chunk(tenant_id,model_version);

SELECT id,content,embedding <=> '[1,0,0]'::vector AS distance
FROM document_chunk
WHERE tenant_id=7 AND model_version='demo-v1'
ORDER BY embedding <=> '[1,0,0]'::vector
LIMIT 2;
~~~

未建向量近似索引时，执行逻辑是筛掉租户 8、计算剩余 3 个距离后取最小 2 项；id1=0、id4≈0.2，id2=1 不返回。pgvector 的 <=> 是 cosine distance，<-> 是 L2 距离，<#> 返回负点积（因为 PostgreSQL 索引按升序找最小值）。距离函数和索引 operator class 必须一致。若有 M 个候选、D 维，精确距离运算量约 O(MD)，用大小 k 的堆取 top k 可限制排序空间；引擎实际计划和计算优化需实测。对于选择性很高的元数据过滤，先用 B-tree 查几十行，再做 Distance 可能比维护 ANN 更经济。

### 6.3 HNSW、IVFFlat 到底省了哪部分工作

**HNSW（Hierarchical Navigable Small World）** 构造多层邻接图：顶层少量长跳节点，底层所有索引对象有局部邻居。查询从入口开始，用距 q 的距离决定探索更近的候选；逐层下降，底层维护候选前沿和当前最好序列，达到搜索条件停下。示意而非某产品固定图：入口 P 距 q=0.9，边连接 Q(0.7)、R(0.5)，走 R 到 S(0.3)、T(0.4)，而 Q 连到 U(0.1)。贪心只保留一个更近结点且最终停在 S，就会错过 U。允许保留更多 Q 等备选路径会扩大搜索范围、可能发现 U，但多算距离、访问内存；真实 HNSW 具体终止和建图过程比此图复杂。近似的含义是返回集合不保证为全局真正 top k，而非每个已返回距离都只是估算。

~~~sql
-- 以下 HNSW 配置用于说明参数关系，未在真正扩展执行
CREATE INDEX ix_chunk_hnsw ON document_chunk
USING hnsw (embedding vector_cosine_ops)
WITH (m=16, ef_construction=64);
BEGIN;
SET LOCAL hnsw.ef_search = 100;
SET LOCAL hnsw.iterative_scan = strict_order;
SELECT id FROM document_chunk
WHERE tenant_id=7 AND model_version='demo-v1'
ORDER BY embedding <=> '[1,0,0]'::vector LIMIT 2;
COMMIT;
~~~

m 控制邻接连接参数，ef_construction 控制建图候选范围；增大通常耗更多内存/构建工作，可能改善质量。ef_search 是搜索动态候选大小，不是最终 LIMIT，也不保证扫描恰好该数量；增大通常改善 recall但增加工作。SET LOCAL 避免查询参数泄露到连接池后续请求。小样本优化器可能不用 HNSW；用 EXPLAIN (ANALYZE, BUFFERS) 核对走哪条计划。0.8.0 增加 iterative scan，可在过滤丢掉候选时继续扫描，受 max_scan_tuples 等限制；strict_order 保证返回候选按距离顺序，不代表召回了所有真实近邻。版本默认值不应套用其他版本。

**IVFFlat（Inverted File Flat）** 先训练空间中心（centroids），将向量归入中心对应的 list；查询只探测最近的若干 list，再在对应列表中按距离查候选。示意：两列表 L1=[A 距 q=0.3,B=0.4]，L2=[C=0.1,D=0.5]；若 q 距 L1 的中心较近，probes=1 只搜索 L1，得 A；probes=2 才能发现 C。距离示意不代表真实训练过程。list 划分太粗会计算很多候选，太细或分布漂移则漏查重要邻居；训练需有代表性数据。

~~~sql
-- 另一种索引方案，在代表性数据加载后单独评估，不建议同时盲建
CREATE INDEX ix_chunk_ivf ON document_chunk
USING ivfflat (embedding vector_cosine_ops) WITH (lists=100);
SET ivfflat.probes=10;
~~~

上述 lists=100 只是**更大训练集**的参数示例，不应用在本节 5 条样本；测试时从实际行数/分布选参数。pgvector 0.8.0 probes 增大到 lists 时精确搜索且优化器不会用该索引。HNSW 与 IVF 的区别是图遍历 vs 聚类倒排，选择要测更新开销、内存、训练/重建时间、过滤后 recall 与 p99。不是 HNSW 永远优于 IVF，也不是 ANN 自动扩容的同义词。

### 6.4 过滤失败的可推演反例

以 6.2 五条数据，全库按 (distance,id) 的精确顺序为 [1(7),3(8),5(8),4(7),2(7)]（距离 0,0,≈0.005063,≈0.2,1）。括号是 tenant。即便 ANN 完美找到全库前三名，先 top3 后 tenant=7 只剩 [1]，目标租户内真正 top2 是 [1,4]。扩大到 top4 才返回两条；若其他租户数量巨大，固定倍数不保证足够。

| 路径 | 返回 | 风险 |
|---|---|---|
| 先准确按 tenant/model 限制，再计算距离 | [1,4] | 大集合计算开销 |
| 全库候选 top3 再过滤 | [1] | 不是没有其他授权结果；召回不足 |
| 扩大候选/迭代扫描 | 可能 [1,4] | 过滤稀疏时仍可能触及扫描上限 |
| 按少数稳定范围建 partial index、分区/隔离集合 | 只搜相关范围 | 可能增加索引数量、路由、迁移成本；仍需要授权 |

不同引擎的 pre-filter、post-filter、混合策略不相同：pgvector 0.8.0 近似索引扫描后应用过滤；可以从过滤列索引、partial index、分区或 iterative scan 评估改进。应用必须在可信身份约束下查询；若授权源撤回 doc4 而索引尚未同步，在返回前复验 source_version/ACL，丢弃 doc4，再有界补检。不能把私有候选交给 LLM 后靠提示词隐藏；统计、摘要和日志也会泄露。结果不足就明确返回不足，而非取消权限条件。相关场景向量算术与过滤顺序已用 Python 验证；pgvector HNSW/IVF 未执行。

### 6.5 版本、存储预算与检索质量

同维数不同模型可能是不同空间。比如 v1 对问题和文档输出 [1,0]，v2 训练后同语义均输出 [0,1]，若把 v2 query 与旧 v1 源混搜，距离=1 而非同模型自匹配 0。因此记录 source_id、source_version、chunk_id、chunking_version、embedding_model_version、tenant/ACL、有效状态。升级先从权威源同一水位重新切分/编码到 v2，追增量与删除，以 v2 编码查询做影子评估，确认后切路由；不能把不同版本距离直接混算。片段过大混入多个主题，过小可能缺上下文；重叠增加重复候选和存储。模型外部调用需数据授权，embedding 可能泄露敏感语义，需访问控制和加密。本章不执行任何模型服务。

容量例：200 万片段，每向量 768 个 float32，仅原始向量数值约 6.144 GB (2,000,000×768×4)，还不含文本、索引、邻接边、WAL、元数据与副本。重新编码期间 v1/v2 同存储，至少两份原始向量预算；索引构建可能与交易 CPU/I/O/缓存竞争。若 PG 已承载交易，先限并发测试、考虑独立资源/只读场景；独立专用向量库只有在过滤语义、质量、容量/隔离或可运维性带来实际收益时才增加。没有“100 万向量必须换库”的通用阈值。

评估要区分近邻召回与业务相关性：在上例获得 [1]，精确授权 top2 [1,4]，ANN Recall@2=|交集|/2=0.5。另有人工相关真值 G={1,4,2}，返回 k=2 的 [1,5]（假设在另一个授权数据集内），Recall@2=1/3，Precision@2=1/2；MRR（平均倒数排名）若某题首个相关结果 rank=2，则该题 reciprocal rank=1/2，与其他题取平均。对缺结果如何计算 precision 要固定分母约定（不足 k 按 k 计便惩罚不足）。答案是否忠实于文档是下一层评估，不能从 ANN Recall 推出。测试集需覆盖长尾、精确编号、语言、无答案、撤权、稀疏租户，比较 p95/p99、索引更新延迟、过滤后不足 k、内存、成本；用精确路径作 baseline 并且与真实用户质量指标区分。

## 七、Polyglot Persistence：派生存储的一致性与重建

### 7.1 权威事实只有一份，派生模型允许重复消息但不能回退

典型采购平台：PG purchase/item 权威，目录 Elasticsearch、语义向量为可重建派生索引；时序监控不参与订单提交。错误方案：在 HTTP 线程先写 PG、再 PUT 搜索；PG commit 成功后进程崩溃，搜索永远缺少这次变化，重试订单也可能重复。反过来先写搜索、再 PG commit，PG 回滚会留下不存在的商品。

Outbox（事务性发件箱）将业务变更和待发事件同一个本地事务提交。例如 purchase 保存 id=101, state=NEW,version=12，在 outbox 写 event_id=e12,key=101,version=12, payload。事务提交才同时存在，转发进程读未发送事件、向流/消息队列发送、收到确认后标记或推进位置。发送后/标记前崩溃会导致再发 e12；先标记再发则可能永久漏。CDC（Change Data Capture）可从数据库变更日志捕获提交变化，但需要持续消费位置、保留窗口、schema 兼容；两者都不是自动跨引擎原子事务。参阅 [Outbox 与 CDC 专章](../../05-微服务架构/03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。

对搜索索引用每个业务 ID 一个独立投影版本，假设源对同 ID 每次修改单调增 version，删除也版本化。消费者用**原子条件更新**（不能先查 version 再无条件写），状态包含 version 和 tombstone：

| 到达顺序 | event | 应用前状态 | 动作/应用后 |
|---|---|---|---|
| 1 | (P7,12,price=80) | 无 | 写 v12=80 |
| 2 | (P7,11,price=100) | v12=80 | 11<12，忽略 |
| 3 | (P7,12,price=80) | v12=80 | 12=12，重复忽略 |
| 4 | (P7,13,DELETE) | v12=80 | 写 v13 tombstone，搜索不返回 |
| 5 | (P7,12,price=80) | v13 tombstone | 忽略，禁止复活 |

如果两个消费者同时读取 v11，一个写 v13 一个写 v12，非原子 check-then-write 仍可回退。可用引擎的原子文档条件更新（例如 ES Update script 检查 source version，冲突重试必须重新求值），或将完整版本化 payload 写入支持 external version 的索引 API、对版本冲突按过期/重复处理。例如在映射包含 active(boolean)、price(long) 的独立投影索引上，PUT projection/_doc/P7?version=12&version_type=external，body 为 {"active":true,"price":80}；接着 PUT 同一 ID?version=13&version_type=external，body 为 {"active":false}（完整替换，去掉价格等正文）。再次 PUT version=12 返回 HTTP 409；version=13 重复也返回 409。需确认冲突确为旧版本/同一事件而非其他写错误，不要将所有失败吞掉。逻辑删除标记仍需保留到已证明不会有旧事件的水位，并限制所有搜索过滤 active=true；直接物理删除且忘记 version 高水位会让旧事件复活。若要求隐私删除，保留最小非敏感版本标记，清除正文、向量、缓存和备份生命周期。更复杂的局部增量事件不能直接丢掉乱序旧版本（可能包含其他未应用字段），需 per-key 有序消费或由源重读完整状态；上述推演基于完整快照事件。

故障：主库不可用不能确认订单，返回明确失败/未知并持幂等键查询；索引不可用可按精确 ID 查源、提示关键词结果暂不可用；向量失败可退关键词但仍必须授权。不能一律返回空数组伪装无数据。监测源提交到索引可见的 end-to-end lag、未处理事件年龄、失败 item、重试/backlog、源/索引不一致数，而不是只看消息消费成功率。

### 7.2 修复、重建与切换：snapshot + 增量水位

变更 analyzer/mapping 或 embedding 模型时新建 catalog_v2。假设 w=1000 是一致快照关联的提交日志位置（必须由 CDC/数据库提供对应关系，不是随便取一个时间）。在 v2 回填 w 的全量版本；同时保存并重放 >w 的事件。P7 在快照中 v11，但重放 v12 先到；回填迟到 v11 应拒绝，删除 v13 也应拒旧如上。若直接先扫描后才开始订阅，扫描第 1 行后修改的数据可能永远缺失。若保留日志不足而丢失水位，需要重新建立一致快照，不能跳过缺口。

回填及同步验证：两百万文档，写入能力假设 2000 doc/s，增量每秒 500 且每条与回填同等开销，余 1500 doc/s，理想下界约 1333s≈22.2 分钟（未计查询、合并、失败重试）；若写入能力仅 400/s < 增量 500/s，积压持续增大，无法追平。用实际压测规划 worker 限速、CDC 保留期与数据库扫描预算。验证 count 不能代替按 ID+版本+delete 标记对账、授权样本、搜索质量与水位完整。

切换步骤：保持 v1/v2 同步，到目标水位后检查索引状态、查询语义、权限和错误率；Elasticsearch 支持一次 _aliases 请求原子交换别名，例如以下操作（先确认旧 alias 确实指向 v1，must_exist 防止旧 alias 缺失时仅完成 add；检查响应及实际 alias）：

~~~http
POST /_aliases
{"actions":[
  {"remove":{"index":"catalog_v1","alias":"catalog_read","must_exist":true}},
  {"add":{"index":"catalog_v2","alias":"catalog_read"}}
]}
~~~

成功时避免读路由中间不存在的窗口；写路由应明确消费者写哪个版本，不把 alias 原子性误认成数据库+两个索引事务。观察回滚窗口，保留 v1 增量同步，否则回滚会读陈旧数据；之后清理旧索引、版本、配置和不必要存储。若社会/合规要求撤权马上生效，则最终返回必须查询权威 ACL 或有足够强的权限更新保证，不能等待回填/refresh。

## 八、案例：从最少可行引擎开始，依据实际瓶颈增加能力

以下是假设目标，不是厂商性能基准。采购订单峰值 200/s、商品 200 万、全量商品检索峰值 800/s、语义查询 100/s，温度指标 1000 点/s；订单 API p99≤150ms、商品检索 p99≤250ms/允许 5s 滞后、语义 top5 授权召回与业务相关性要达到事先人工标注阈值。团队 4 名后端，暂无 Cassandra 值班技能。业务号唯一、支付原子状态与授权不可失效优先于命中率。

| 备选 | 首轮实验 | 增加复杂度的条件 |
|---|---|---|
| PG + 现有指标服务 | 一次订单事务、有序列表索引、必要 JSONB、PG 全文/pgvector 小范围精确过滤 | 如果关键词分词/分面、读写干扰或尾延迟不达标，评估独立搜索；若指标挤占交易，继续现有时序服务 |
| PG + 搜索派生索引 | 输入相同商品样本，测关键词/分面、热点查询、CDC lag，注入消费者宕机与撤权 | 若关键词已达标无需另库；若语义确有收益，比较搜索引擎现有向量能力与 pgvector/独立服务 |
| PG + 专用向量 + 搜索（或兼容两种检索的单一派生引擎） | 按相同授权和 exact baseline 比较 recall@5/不足5、更新吞吐、索引大小、重建期间延迟 | 只有独立向量额外收益覆盖双管道/删除/值班成本才增加 |
| 加 NoSQL/宽列 | 仅当已确定按键访问负载，单库路由/容量或时序保留实测达不到目标 | 不能牺牲订单原子约束；团队需能承担分区、修复、跨键查询，先验证托管替代 |

举例比较成本：若 800 查询/s 中 10% 横跨 28 个桶，其他只访问 1 桶，底层键范围请求约 720+80×28=2960/s（3.7 倍于入口，尚未算分页/重试），请求计费型服务要将 fan-out 算入；若两个索引各 200 万条，回填、复制、版本升级期同时存在的额外数据和监控值班也计入。TCO（Total Cost of Ownership）是计算、存储、副本、网络、备份、工程/值班/升级成本和迁移退出，而非只比单位容量。托管不负责应用唯一约束、ACL 和源事件对账。恢复演练从备份恢复源、验证 log position/重放和已撤权删除；实际 RPO/RTO 按故障范围验证。供应商退出要验证导出完整性、速率、迁移窗口、embedding 重编码成本。

决策记录列：硬约束及候选淘汰原因、查询/负载分布、实验版本/输入/结果、未满足指标、失效/回退路径。影子读对比后按租户灰度、出现错误回旧路径；影子写只写派生模型或隔离环境，不能复制真实支付。重新评估的触发条件是具体指标（例如 5s lag 持续超标且测得瓶颈在索引容量，而不是缺事件）；增加容量不能修复缺 CDC、非原子版本检查或失效 ACL。业务负载改变则重新评估，不提前预支未来十年的复杂度。

## 九、面试练习：每题带推理及连续追问（非公司官方真题）

### 9.1 SQL 与 NoSQL：存储边界必须覆盖不变量

**题：** 订单及明细必须一起创建、租户内 externalNo 唯一，字段每月变化，选择关系库还是文档库？

**答：** 先确认订单和明细的事务范围。如果还需关联客户、库存、账单且经常临时查询，PG/MySQL 的约束与多表本地事务是最直接起点：唯一键 (tenant,externalNo) 仲裁并发，不依赖应用先查。同时可以将不参与核心约束的动态字段用 JSON/JSONB 管理，不必因字段变化新增引擎。若明细严格有界且总与头一起读写，MongoDB 嵌入能单文档原子写；跨文档库存仍需适用事务或不同业务协议。不能用“SQL 慢/NoSQL 快”作结论。

- 追问：并行两事务先 SELECT 都查不到 X1，是否保证两次 insert 成功？不；唯一索引执行冲突检查，在立即约束下另一事务等待先事务结局，先提交后冲突、先回滚时可继续。若没有 UNIQUE，两次写可都成功。
- 再追问：同一月份分区加唯一索引是否确保不同月份不能重复？不。PG17 分区表唯一/主键约束要求包含分区键；按时间分区的复合唯一不保证只由业务号定义的全局唯一，要另设相应的权威键约束/路由方案。

### 9.2 Key-value：Query、Filter 与热点

**题：** 用 DynamoDB 3.1 表查 tenant7 customer9 的 12 月 1 日 PAID 订单，KeyCondition 与 Filter 各做什么？

**答：** 定位 PK=T7#C9 再 SK 前缀/范围，读出 102、101；Filter PAID 去掉 102，仅返回 101，不降低已读项目的计费。当前 page 为空但 LastEvaluatedKey 存在时仍需继续。若要跨所有客户按价格查，原 PK 访问路径不合适。

- 追问：切成每设备每日 4 个桶，最近 7 天查询要访问几个逻辑键范围？28；每个桶内可排序，全局用多路归并，某桶失败不能证明完整。
- 再追问：GSI 加 ConsistentRead=true 能否解决新订单查不到？不能，GSI 不支持强一致读；按完整主表键强读或按产品约定显示同步中，不能以 GSI 空结果重建订单。

### 9.3 Document：单文档原子性是否等于业务原子性

**题：** 两次 updateOne 都过滤 version=1 并 $inc version，能否两次都 matchedCount=1？

**答：** 在 3.3 初始同一文档状态 NEW/v1、无其他状态重置的假设下不能。先完成条件更新的写变成 PAID/v2，后面的条件不再满足。因此它可做文档 CAS；但另外一个支付 HTTP 请求可能已经发出，并不受单文档原子性保护。

- 追问：将用户当前地址复制在全部旧订单中是否一定错误？若代表成交时快照，应该保持旧地址；若语义为当前地址，则需要同步全部复制、容忍滞后或改为引用。区分业务含义才知道该更新什么。
- 再追问：MongoDB 支持分布式事务，是否可随意拆分所有文档？不；跨文档增加协调、锁/冲突、网络往返成本，嵌入有界一对多仍可能更合理。高频共享字段或无界评论则应引用。

### 9.4 Cassandra 与时间序列：写入、删除和窗口

**题：** Cassandra 的 K=20@100、K=30@200、DELETE@300 存在三个 SSTable 时，读为什么不返回最早值？

**答：** SSTable 不就地更新；读合并包含该 key 的内存/磁盘版本，根据时间戳和删除语义，t=300 的 tombstone 覆盖更早值。读多个文件、压实和磁盘空间都要预算。若提前清 tombstone 又让仍持有旧版本的离线副本参与修复，可能复活；repair 窗口与保留期要匹配。

- 追问：为何不把整个 7 天所有设备定义在同一分区？会集中到少量副本，大分区造成写/读热点；以设备+日建模、按时间窗取是有目标的裁剪，改变访问方式再调整。
- 再追问：两个窗口 avg=25(2点)、100(1点)，整段 avg 是多少？(25×2+100×1)/3=50，不能平均两个平均值。迟到 40 进入首窗后整体 190/4=47.5，必须更新旧聚合；过了保留期不能凭旧平均数重算任意指标。

### 9.5 搜索：用倒排索引解释返回集合和排序

**题：** 5.1 中 tenant=7 的查询 match("Java BOOK",and) 与 or 分别返回哪些文档？如果 term("Java BOOK") 呢？

**答：** analyzer 给出 java/book，AND 取 posting 交集后按 tenant 过滤只剩 1，OR 返回 1/2/3；term 不做普通全文分词，索引中不存在单个 "Java BOOK" 词项。品牌分面 OR 为 A=1、B=2，排序还需相关性统计，不从 membership 推断准确 score。SKU 用 keyword 精确过滤。

- 追问：商品的 A 报价 100、B 报价 10，查 A 且价格<20 为什么 object 有假阳性？扁平多值字段失去同元素配对关系。nested query 两条件必须在同一个隐藏 nested document 中成立，不会匹配。
- 再追问：新增品牌聚合、每页只 10 条是否只有 10 条开销？聚合处理全部候选，from 分页各 shard 维护前 from+size；需限定复杂度，并按排序游标/PIT 取得稳定视图。

### 9.6 写入确认与读后可搜索

**题：** PG 在 t0 写 v2，CDC 等 3s，然后索引 refresh 等 0.7s。设置 refresh=true 能否保证 PG 提交后 1s 搜到？

**答：** 不能。该参数只在索引 API 写入发生后控制 searcher 可见性；t=3s 之前 v2 还未抵达索引，刷新旧数据无效。refresh 也不是持久化 commit。若请求要立即确认事实，返回 PG 提交结果并从权威 ID 读。若业务硬要求新搜索能看到，就设置端到端同步和超时失败契约，不能承诺某默认 refresh 数值。

- 追问：索引 PUT 已成功，按 ID GET 能看到，但 _search 仍否，矛盾吗？不；ES 的实时 GET 和近实时 Search 是不同路径，直到 refresh 搜索视图可能还在旧版本。
- 再追问：每条写 refresh=true 为什么吞吐可能下降？小 segments 多，创建、搜索、merge 工作都增加。批量索引+wait_for 在确有同步可见要求时比较吞吐与等待，不能解决 CDC lag。

### 9.7 向量：Exact、ANN、过滤和指标

**题：** 6.2 全库 top3 为 [1(7),3(8),5(8)]，查询 tenant7 LIMIT 2，能否保证两个结果？

**答：** 先 top3 后过滤只剩 [1]，而精确租户 top2=[1,4]，即 Recall@2=1/2。先过滤再精确排序得到正确集合；若用近似索引可增候选/迭代，隔离范围并测上限，不能解除过滤。若另一个请求精确排序采用内积而非余弦，未归一化向量会使长向量偏置，模型与索引操作符要对应。

- 追问：pgvector SET LOCAL hnsw.ef_search=100 是否保证返回精确 top100？不是；这是动态图检索候选规模参数，不是 LIMIT/查询精度保证；严格排序也只确定返回集合的顺序。
- 再追问：相同维度的 v2 模型能复用 v1 index 吗？只能在证明空间兼容的情况下，否则新建/重编码，同版本查询，按授权及业务样本 eval。
- 再追问：Recall@5=100% 是否能保证最终回答真实？基准可能只是真近邻，不代表内容正确、实际相关、授权或模型忠实。分别验向量召回、人工相关性、版本/权限及答案。

### 9.8 多存储恢复：消息重复和删除

**题：** 源写与搜索双写分别成功，进程在中间死掉如何保证最终正确？

**答：** 写入主库事务同时记录待发事件，提交后可靠转发，或读取已提交 CDC。不能保证消息只传一次，要设计幂等投影和重放：完整快照事件 (12,11,12,13删,12) 经原子版本检查最后必须保留删标 v13。不能用非原子 SELECT version 后无条件更新。

- 追问：重建时 v11 快照晚于 v12 增量到达？同一版本检查拒绝 v11；快照水位 w 和 >w 日志必须关联，不可在扫描完才订阅。
- 再追问：重新导入 200 万条，能力 2000/s，业务 500/s，至少多久？净 1500/s，约 1333s；若增量 2100/s，永远追不上，先提高有效消费能力/降低负载/调整回填窗口。
- 再追问：别名切换后旧索引不再更新，可以立即切回吗？可以改路由却不能保证新鲜读；回滚窗口要维持旧索引同步或明确先追平。恢复过程中不能允许已撤权文档再次展示。

## 十、扫雷自测（逐题答案与理由）

| 自测 | 答案与推理 |
|---|---|
| CHECK(qty>0) 能否阻止 NULL？ | 单独不能可靠拒绝 SQL UNKNOWN；加 NOT NULL。CHECK/外键也不自动保证明细数正好为 2。 |
| 第一页 LIMIT 1 最后时间 11:00，只按 created_at<11:00 取第二页？ | 丢 id102；必须含唯一 tie-break 的完整排序键。 |
| NoSQL 是否没有 schema 和事务？ | 类别不决定能力。MongoDB 单文档原子/多文档事务，DynamoDB 条件写/事务；旧新字段仍要兼容和验证。 |
| 高频 1 个键加百万冷键是否一定分布均匀？ | 不。热点取决于访问流量。拆 bucket 增加读扇出，若约束跨桶还增加协调成本。 |
| 一个 DynamoDB Query 的 filtered Items 为空即可停止吗？ | 否，需要查看 LastEvaluatedKey；服务端先获取页，后过滤。 |
| Cassandra 的 wide-column 是否等价于按列扫描的 OLAP？ | 否。前者按 partition/clustering 组织访问，后者扫描聚合所需列。 |
| 时序平均值 25 和 100 两窗平均 62.5 合法吗？ | 只有有效样本权重相同才可；本例 2 与 1，正确 50。 |
| term("Java BOOK") 搜 text 与 match 等价？ | 不等价，text 已变成 java/book，term 查单词项；match 先分析查询。 |
| refresh 强制让上游 CDC 到达、并保证磁盘落盘吗？ | 否，refresh 管搜索可见性，不负责上游传播，也不是 Lucene commit。 |
| 同模型 q=[1,0]，x=[1,0]、y=[2,2]，余弦和内积最近项是否相同？ | 不同：余弦 x=1、y≈0.707；内积 x=1、y=2。单位归一化时才有相应排序等价条件。 |
| top3 过滤只剩 1 条可把另一租户数据发送给模型填满吗？ | 绝不能。授权是硬约束，增加有界候选或返回不足，不能用 ANN 质量交换泄露。 |
| CDC 保证不存在重放/乱序，因此无需对账吗？ | 否，需恢复位置、幂等、版本、删除与源对账；日志有保留窗口，水位失效时需新快照。 |
| 选托管就无须验证恢复/删除？ | 否。恢复必须核对源与索引水位、重放、权限恢复及 RTO/RPO；备份仍可能含已撤回数据。 |
| 单库是否一定最简单？ | 只有满足要求且总体成本低才成立。不能达到全文质量/尾延迟或污染交易负载时，专用引擎可能降低整体复杂度。 |

## 十一、速记、实验与验证边界

- SQL：主键标识、UNIQUE 仲裁、外键引用、CHECK+NOT NULL、事务覆盖边界；索引匹配访问顺序，分区≠自动分片。
- KV：完整键路由、条件写；Filter ≠ KeyCondition，GSI ≠ 强读，分桶写分散与读取归并。
- Document：有界聚合嵌入、共享/无界数据引用，单文档原子性不自动覆盖外部调用；版本 schema。
- Wide-column：partition key + clustering，CommitLog/Memtable/SSTable/Compaction，tombstone 不是即刻物理删除。
- 时序：半开时间窗、sum/count、迟到修正、标签基数、保留先聚合。
- Search：Analyzer → postings → bool/filter → score/aggregation；mapping/nested；PIT 分页；refresh 与持久性/上游 lag 分离。
- Vector：同模型/距离，先精确基线，HNSW 图/IVF list，过滤可能减召回，权限不让步。
- 多存储：权威 → 可重建索引；本地事务 Outbox/CDC；原子版本拒旧、删除标记、snapshot + 增量；TCO 包括人力、同步和恢复。

**实际验证（隔离环境）**

| 实验 | 工具/版本 | 具体输入及实际结果 |
|---|---|---|
| 关系约束、分页 | Python 3.12.16 / SQLite 3.55.0 in-memory，PRAGMA foreign_keys=ON | §2: 101、A×2、B×0；CHECK 失败后 ROLLBACK 得头/明细数量 (0,0)；B×3 成功，重复 (7,X1) 拒绝；第一页 [103,102]，下一页 [101]；EXPLAIN QUERY PLAN 显示 ix_customer covering index。SQLite 事务失败状态、执行计划不是 PG 并发语义证据。 |
| 词项交集/并集和品牌分面 | SQLite FTS5，unicode61 analyzer | §5 四文档，过滤 tenant=7："java AND book" → [1]，"java OR book" → [1,2,3]，"java"→[1,2]；OR 品牌分面 A=1、B=2。不等价于 Lucene 的实际 analyzer/score/refresh。 |
| 向量距离、预期候选 | Python math | §6 五向量按 (distance,id) 排序 [1,3,5,4,2]；id5 的余弦距离≈0.005063；租户精确 top2 [1,4]，post-filter top3=[1]、top4=[1,4]。 |
| 重放版本逻辑和算术 | Python 3.12.16 简化顺序模型 | §7 输入 12,11,12,13删,12；动作 apply/ignore/ignore/apply/ignore，最终 (13,None)。聚合 190/4=47.5，4×7=28 范围，2M/(2000−500)=1333.33s。仅验证推演，不是网络/并发故障注入。 |

读者可用下列独立最小代码复现词项与向量推演；不访问外部服务（FTS5 需 SQLite 编译支持）。与上表实验等价的合并版：

~~~python
import sqlite3, math
c = sqlite3.connect(":memory:")
c.execute('CREATE VIRTUAL TABLE catalog USING fts5(title, tenant UNINDEXED, brand UNINDEXED, tokenize="unicode61")')
c.executemany("INSERT INTO catalog(rowid,title,tenant,brand) VALUES(?,?,?,?)", [
    (1,"Java book",7,"B"), (2,"Java Java guide",7,"A"),
    (3,"SQL book",7,"B"), (4,"Java book",8,"B")])
for q in ["java AND book", "java OR book", "java"]:
    print(q, c.execute("SELECT rowid FROM catalog WHERE catalog MATCH ? AND tenant=7 ORDER BY rowid",(q,)).fetchall())
q=(1,0,0)
vs={1:(7,(1,0,0)), 2:(7,(0,1,0)), 3:(8,(1,0,0)),
    4:(7,(.8,.6,0)), 5:(8,(.99,.1,0))}
def cosine_dist(a,b):
    return 1-sum(x*y for x,y in zip(a,b))/(math.sqrt(sum(x*x for x in a))*math.sqrt(sum(y*y for y in b)))
ordered=sorted((cosine_dist(q,v),i,t) for i,(t,v) in vs.items())
print([i for d,i,t in ordered if t==7][:2])
print([i for d,i,t in ordered[:3] if t==7])
~~~

其余 PostgreSQL 并发、MongoDB、DynamoDB、Cassandra、Elasticsearch 8.19、pgvector 0.8.0 SQL/索引和跨系统时序为按官方行为推演的教学配置，本轮无实际服务环境，未运行集群、真实 LLM/embedding、ANN 或延迟/吞吐 benchmark。实际采用前须按环境做验证；这里的数字只表达机制与预算，不能用作生产性能保证。范围内已核查所有原主题：访问契约、SQL/NoSQL 各类型、Schema、分面/索引/重建、向量与评估、Polyglot/TCO/案例、面试和自测，并核对相邻章节（事务、缓存、性能，以及后续 RAG/AWS/CDC）不重复展开。

## 十二、一手来源与版本边界

- PostgreSQL 17：[Constraints](https://www.postgresql.org/docs/17/ddl-constraints.html)、[唯一索引检查](https://www.postgresql.org/docs/17/index-unique-checks.html)、[索引与 ORDER BY](https://www.postgresql.org/docs/17/indexes-ordering.html)、[分区表](https://www.postgresql.org/docs/17/ddl-partitioning.html)、[JSON 类型与索引](https://www.postgresql.org/docs/17/datatype-json.html)。
- DynamoDB Developer Guide（单区域表；服务持续演进）：[分区键设计](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)、[KeyCondition](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.KeyConditionExpressions.html)、[FilterExpression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.FilterExpression.html)、[条件写](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)、[读一致性](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)、[事务 API](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)。
- MongoDB 8.0：[Embedding](https://www.mongodb.com/docs/v8.0/data-modeling/embedding/)、[Reference](https://www.mongodb.com/docs/v8.0/data-modeling/referencing/)、[Schema 与建模建议](https://www.mongodb.com/docs/v8.0/data-modeling/best-practices/)、[原子性与事务](https://www.mongodb.com/docs/v8.0/core/write-operations-atomicity/)。
- Cassandra： [查询驱动建模](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html)、[存储引擎](https://cassandra.apache.org/doc/stable/cassandra/architecture/storage-engine.html)、[Tombstones](https://cassandra.apache.org/doc/stable/cassandra/managing/operating/compaction/tombstones.html)、[5.0 架构与一致性](https://cassandra.apache.org/doc/stable/cassandra/architecture/dynamo.html)。stable 链接本次核验页面标为 5.0；本文使用 5.0 常见模型，不承诺所有压实、复制、TTL 默认配置一致。
- Elasticsearch 8.19（固定版本）：[match](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/query-dsl-match-query.html)、[全文检索](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/full-text-queries.html)、[nested](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/nested.html)、[terms aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/search-aggregations-bucket-terms-aggregation.html)、[分页](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/paginate-search-results.html)、[Near real-time](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/near-real-time.html)、[refresh](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-refresh.html)、[translog](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/index-modules-translog.html)、[GET realtime](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-get.html)、[Index API/version](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/docs-index_.html)、[Aliases](https://www.elastic.co/guide/en/elasticsearch/reference/8.19/aliases.html)。
- [pgvector v0.8.0 官方 README](https://github.com/pgvector/pgvector/blob/v0.8.0/README.md)：距离操作符、HNSW、IVFFlat、元数据过滤和 iterative scan。实际部署固定扩展版本并核对配置、托管安装能力及默认参数；不将后续版本变更当成本例语义。
