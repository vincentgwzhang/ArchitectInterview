# 03. ACID、事务边界、乐观锁与悲观锁

> 面试目标：先说明要保护的业务不变量，再解释本地事务覆盖哪些资源、如何处理并发与提交失败，最后选择锁和跨边界恢复策略。不能只背四个单词或认为一个注解等于业务正确。
>
> 版本范围：数据库例子以 PostgreSQL 17 为基线；Spring 事务说明限于 Framework 6.2 的常见代理模式；JPA 概念参考 Jakarta Persistence 3.2。它们是分别说明的语义基线，不表示 Spring 6.2 默认依赖 Persistence 3.2，也不声称是最新版本。所有业务场景均为虚构教学材料。

## 一、ACID：四项性质分别保护哪个阶段？

一个事务（Transaction）是数据库执行与提交的逻辑工作单位，不等于一个 Java 方法、一条 HTTP 请求或一个业务长流程。理解它先问：**谁参与事务、哪些修改一起提交、并发中允许什么结果、怎样才算持久成功**。

### 1.1 Atomicity（原子性）：转账两条 SQL 成功才是成功

以下 PostgreSQL 17 教学小表只讨论事务机制，完整转账模型见第六节：

~~~sql
CREATE TABLE acid_account (
  id integer PRIMARY KEY,
  balance integer NOT NULL CHECK (balance >= 0)
);
INSERT INTO acid_account VALUES(1,100),(2,50);
~~~

两个连接 T1、T2，默认 Read Committed（RC）。T1 想转30：

| 时刻 | T1 | T2 普通 SELECT | 已提交状态 |
|---|---|---|---|
| 0 | BEGIN; | | (100,50) |
| 1 | UPDATE acid_account SET balance=balance-30 WHERE id=1; | | (100,50) |
| 2 | T1 读两行 →(70,50) | 读两行 →(100,50) | (100,50) |
| 3 | UPDATE acid_account SET balance=balance+30 WHERE id=2; | | (100,50) |
| 4 | COMMIT; | 下一条查询 →(70,80) | (70,80) |

T1 可以观察自己的未提交工作，不代表原子性失败；外部正常提交视角不会出现“先扣款已提交、入账未提交”。若 T1 在步骤2应用崩溃且连接最终断开，数据库撤销未提交事务；若步骤3抛 SQL 错误且整个事务回滚，最后仍(100,50)。不能只补 +30：原扣款也未提交。若两条 UPDATE 带 auto-commit 分别执行，则第一条已经提交70，第二条失败使总额从150变120，原子边界划错；数据库并未违反其单语句事务承诺。

PG 的实现结合事务提交状态、MVCC 行版本与 WAL。UPDATE 通常生成新元组版本；新事务是否能看见它取决于创建事务是否成功及读取快照。ROLLBACK 并非 Java 对象逐字段自动恢复，PG 也不必对每次失败手工发反向 UPDATE；未提交版本失去可见性并后续回收。InnoDB 的 undo/redo 方案与 PG 不同，不以同一种物理操作描述所有数据库。

### 1.2 Savepoint（保存点）：部分失败可恢复，但不是部分提交

在同一独立 PG17 测试库，初始化余额100、50。应用接受“订单成功但可选通知偏好不保存”的业务语义时，才需要局部撤销；这里用简化的余额修改说明命令行为：

~~~sql
BEGIN;
UPDATE acid_account SET balance=balance+10 WHERE id=1;  -- 110
SAVEPOINT optional_step;
UPDATE acid_account SET balance=-1 WHERE id=2;          -- CHECK 失败（23514）
ROLLBACK TO SAVEPOINT optional_step;                   -- 清除该子事务的失败
RELEASE SAVEPOINT optional_step;
UPDATE acid_account SET balance=balance+5 WHERE id=1;
COMMIT;
~~~

PG 该失败语句之后事务通常处于 aborted 状态；继续 SQL 会报25P02，直到 ROLLBACK 或回滚到合适的保存点。上述最后为(115,50)。改为在最后 ROLLBACK 而不是 COMMIT，结果回到(100,50)，因为 RELEASE SAVEPOINT 只移除保存点，不持久化前半段；PG 在回滚至保存点时通常释放其后取得的锁（已存在的外层锁不是因此全释放）。保存点不能撤销先前事务、已发送 HTTP 请求或外部副作用。JDBC 有 setSavepoint()/rollback(savepoint)/releaseSavepoint()，Spring NESTED 在支持的 JDBC 事务管理器上映射到保存点；JPA 管理实体的内存状态不能假定与局部回滚自动一致。正常失败应回滚完整用例，不以 savepoint 隐藏转账缺一半等错误。

### 1.3 Consistency（一致性）：数据库只能执行表达出来的规则

先明确领域不变量（Invariant）：在本例同币种转账中，源账户非负、目标非负、合计始终150，且只允许授权主体从自己的账户划出。对应机制：

| 不变量 | 策略 | 反例 |
|---|---|---|
| 一行余额≥0且不能为空 | CHECK + NOT NULL | SQL CHECK 对 UNKNOWN 可通过，只有 CHECK(balance>=0) 不拒绝 NULL |
| 订单号在租户内唯一 | UNIQUE(tenant_id,external_no) + 非空 | Java SELECT 后 INSERT 不保证并发唯一 |
| 明细引用真实订单 | FK，使用完整租户和订单键 | 只按 id 关联可能越过租户 |
| 两账户总额守恒 | 两边同事务、同一金额、所有写入口受控 | 两个余额各自都合法，不表示总额合法 |
| 正确主体、金额/币种、状态 | 授权检查、条件 UPDATE、约束、明确协调范围 | 同一笔金额转给错误客户，数据库类型完全正确仍是业务错误 |

场景：初始余额100，两个请求都扣80。若先读100后各执行绝对赋值20，两者都“成功”，只实际扣80（丢失更新）；若执行相对更新 balance-80，第二笔会试图写-60而 CHECK 拒绝。更直接的是 UPDATE ... SET balance=balance-80 WHERE balance>=80 ... RETURNING balance，并以零行判定未扣款，详情见前章。数据库检查最终一行条件，不会凭空知道两个业务承诺只实现一个。跨记录求和不能简单靠 PG CHECK 跨行读取保证；约束只能保护其声明的范围，必须为跨行规则明确协调协议。

延迟约束（Deferred Constraint）说明“SQL成功不等于状态合法”。PG17：

~~~sql
CREATE TABLE acid_parent(id integer PRIMARY KEY);
CREATE TABLE acid_child(id integer PRIMARY KEY,
  parent_id integer NOT NULL REFERENCES acid_parent(id)
    DEFERRABLE INITIALLY DEFERRED);

BEGIN;
INSERT INTO acid_child VALUES(1,99); -- 此时暂缺父记录，DEFERRED 允许
INSERT INTO acid_parent VALUES(99);
COMMIT; -- 父子最终一致，成功

BEGIN;
INSERT INTO acid_child VALUES(2,100); -- 缺父记录，语句可成功
COMMIT; -- 23503，整个事务不能成功
~~~

把约束改成 NOT DEFERRABLE 或事务中 SET CONSTRAINTS ALL IMMEDIATE 后，缺父记录可能在 INSERT/切换时立即校验，而不是最后提交。PG 允许延迟某些 UNIQUE/PRIMARY KEY/FK/EXCLUDE；NOT NULL 和 CHECK 不能按此延期。此功能适合需要暂时重排对象关系且最终必须满足全约束的工作，不是关闭完整性检查。

ACID 的 C 不等于分布式一致性模型里的 Linearizability（线性一致性），也不保证副本立刻看到主库数据，不要混淆数据规则与数据可见性。

### 1.4 Isolation（隔离性）：保护的不是所有业务规则，而是允许的并发行为

前章 [索引、执行计划、锁、隔离级别与死锁](02-索引、执行计划、锁、隔离级别与死锁.md) 有 PG17 与 MySQL8.4 两会话详细实验。本章从事务边界看：假设 T1 第一次读余额100，T2 提交改成80，T1 再读。

| PG17 隔离级别 | T1 第二次普通 SELECT | T1 再写同一行 | 是否自动保护所有跨行规则 |
|---|---:|---|---|
| Read Committed（默认） | 80（新语句快照） | UPDATE 在必要等待后重判最新目标行 | 否 |
| Repeatable Read | 100（原事务快照） | 若 T2 更新后已提交，可能40001 | 否，允许写偏差 |
| Serializable | 原事务快照 | 依赖/冲突可能使事务失败 | 参与的成功事务需要可串行解释，但应用仍须正确表达规则、重试 |

例如两医生都 read count=2、分别把自己设离岗，RR 下写集不同可能都成功，最终 count=0；仅给医生各加 version 不会产生同一行冲突。让所有修改者先取得同一班次父记录锁、在 RC 下锁后用独立语句重新读取人数，或使用 Serializable 并从头重试，才保护共同条件。选择哪种协调取决于规则涉及的最小数据范围，而非“事务越长、级别越高越稳”。

### 1.5 Durability（持久性）：WAL、提交确认和灾难模型

WAL（Write-Ahead Log，预写日志）是恢复数据页所需的变更日志。PG17 的关键关系是持久 WAL 先于对应脏数据页的永久写入；提交正常只需要将相关日志（含提交记录）刷到持久存储，不必逐个刷所有改变的数据页。以下 LSN（Log Sequence Number，日志位置）为简化示意：

~~~text
100: 账户1页变更
120: 账户2页变更
140: T1 commit record
         |
本地 WAL flush 到 >=140  -- 正常持久提交可确认
         |
数据页稍后由后台写/checkpoint 写出
~~~

若在 WAL 已持久到140但第二个数据页尚未写出时主机崩溃，恢复重放必要日志并恢复事务提交状态，两个账户都应可见；若 commit record 未持久，数据库不能据未提交修改认定转账成功。不是每次都要读写全表，多个事务也可能共享一次 WAL flush（group commit）。假设设备每次同步写约2ms，串行逐个 flush 的理论上限约500次/s；若10笔共享一次，理论可聚合更高，但实际受日志带宽、CPU、请求并发和延迟约束，不是基准测试。

在 PG17 可只读检查配置（不随意修改生产）：

~~~sql
SHOW fsync;
SHOW synchronous_commit;
SHOW synchronous_standby_names;
~~~

假定 fsync=on、存储诚实遵守刷盘约定。如下表仅在正确配置了同步副本并由参与的副本确认时谈远端承诺：

| synchronous_commit | 本地 WAL 刷盘后 ACK? | 同步副本要求（配置存在时） |
|---|---|---|
| off | 不必等待；最近已确认事务在崩溃时可能丢失 | 不等待 |
| local | 是 | 不等待 |
| remote_write | 是 | 对方 OS 已接受日志写入，非远端 OS 崩溃下同等持久 |
| on（默认） | 是 | 同步副本持久刷盘 |
| remote_apply | 是 | 同步副本已重放，可由新的适当快照读取 |

未设 synchronous_standby_names 时，非 off 各模式本地同步，不能凭 remote_apply 字符串认为存在副本。off 不等于 fsync=off：前者可能丢最近成功事务但仍维持数据库一致性；后者可能使崩溃后的物理恢复不可靠，不能作为普通性能开关。同步复制对参与节点的承诺也不等于任何地域灾难下都零丢失，提升错误的滞后副本仍会丢数据。例如主库日志到140，异步备用只到120就提升，可能缺少 T1 commit；若只以原主库 ACK 宣称灾备 RPO=0 就错了。

RPO（可接受丢失窗口）与 RTO（目标恢复时长）是不同指标：如果业务容许最多5秒数据损失且要求30秒恢复，需要复制滞后、故障时选择合格节点、恢复和客户端核验策略共同验证；若灾备实际落后10秒则不能宣称达标。同步复制可增加跨地域网络等待并在同步成员不可用时阻塞提交；备份+WAL归档用于时间点恢复以及误删/腐败灾难，复制则会传播逻辑误删，不能互相代替。正常本地持久化、ACK丢失与主库销毁是三类故障，第2节处理调用方未知结果。

### 1.6 安全对照实验：局部与整体回滚、延迟约束

下面只在 SQLite 3.55.0 内存库运行；SQLite 支持保存点、原子事务和延期 FK，但错误后的事务状态及恢复机制不等同 PG。明确执行 ROLLBACK TO 后再继续，而不是依靠 SQLite 普通约束异常是否中止事务。

~~~python
import sqlite3

c = sqlite3.connect(":memory:", isolation_level=None)
c.execute("PRAGMA foreign_keys=ON")
c.executescript("""
CREATE TABLE account(id INTEGER PRIMARY KEY,
 balance INTEGER NOT NULL CHECK(balance>=0));
INSERT INTO account VALUES(1,100),(2,50);
CREATE TABLE parent(id INTEGER PRIMARY KEY);
CREATE TABLE child(id INTEGER PRIMARY KEY,
 parent_id INTEGER NOT NULL REFERENCES parent(id)
 DEFERRABLE INITIALLY DEFERRED);
""")
balances = lambda: c.execute("SELECT balance FROM account ORDER BY id").fetchall()
c.execute("BEGIN")
c.execute("UPDATE account SET balance=balance-30 WHERE id=1")
c.execute("ROLLBACK")
assert balances() == [(100,),(50,)]

c.execute("BEGIN")
c.execute("UPDATE account SET balance=balance+10 WHERE id=1")
c.execute("SAVEPOINT s")
try:
    c.execute("UPDATE account SET balance=-1 WHERE id=2")
    raise AssertionError("CHECK should fail")
except sqlite3.IntegrityError:
    c.execute("ROLLBACK TO s")
    c.execute("RELEASE s")
c.execute("UPDATE account SET balance=balance+5 WHERE id=1")
c.execute("COMMIT")
assert balances() == [(115,),(50,)]

c.execute("BEGIN")
c.execute("INSERT INTO child VALUES(1,99)")
c.execute("INSERT INTO parent VALUES(99)")
c.execute("COMMIT")
c.execute("BEGIN")
c.execute("INSERT INTO child VALUES(2,100)")
try:
    c.execute("COMMIT")
    raise AssertionError("deferred FK should fail")
except sqlite3.IntegrityError:
    c.execute("ROLLBACK")
assert c.execute("SELECT * FROM child").fetchall() == [(1,99)]
print(sqlite3.sqlite_version, "rollback, savepoint, deferred FK OK", balances())
c.close()
~~~

实际执行结果见第九节。它验证局部/整体回滚以及提交阶段约束失败的状态变化；不能证明 PG 的 aborted 状态、WAL flush/LSN、同步复制或隔离实现。

## 二、事务生命周期：SQL、flush、commit、响应是四个状态

### 2.1 JDBC：一个物理连接上的事务状态

Java SE 21 JDBC 的 Connection 对应数据库会话；事务状态由连接上的数据库事务控制，不是 Statement 自己负责。新 JDBC 连接通常 auto-commit=true：每个语句完成时独立提交（返回 ResultSet 的语句完成时机也受结果处理影响）。需要多条语句同生共死时，必须在事务管理器控制下共享连接；手工 JDBC 可关闭 auto-commit。

以第一节表为例，一个**无框架**的 JDBC 教学片段（需 PG JDBC 驱动及 DataSource，未实跑 Java/PG；SQL 与字段一致）：

~~~java
static void transfer30(javax.sql.DataSource ds) throws java.sql.SQLException {
    try (java.sql.Connection c = ds.getConnection()) {
        c.setAutoCommit(false);
        try {
            try (var debit = c.prepareStatement(
                    "UPDATE acid_account SET balance=balance-30 WHERE id=1 AND balance>=30");
                 var credit = c.prepareStatement(
                    "UPDATE acid_account SET balance=balance+30 WHERE id=2")) {
                if (debit.executeUpdate() != 1 || credit.executeUpdate() != 1) {
                    throw new java.sql.SQLException("not applied");
                }
            }
        } catch (java.sql.SQLException | RuntimeException e) {
            // 未尝试 commit；显式结束本次事务
            try { c.rollback(); }
            catch (java.sql.SQLException rb) { e.addSuppressed(rb); }
            throw e;
        }
        try {
            c.commit(); // 只有正常返回才能按此连接的提交承诺继续
        } catch (java.sql.SQLException commitError) {
            // rollback 是尽力清理，不能证明服务端未提交
            try { c.rollback(); }
            catch (java.sql.SQLException rb) { commitError.addSuppressed(rb); }
            throw commitError; // 调用方必须分类；未知结果不能换 ID 重试
        }
    }
}
~~~

此片段只展示连接边界；未实现租户、授权、幂等与池失效处置，不是生产转账（第六节补协议）。假设 c1 执行借方，c2 执行贷方，即使 Java 在同一个 try 中，也属于不同事务；c1.rollback 无法撤销 c2 的提交。若 credit 更新0行，短路条件或异常导致整个事务 rollback，不能根据 debit 的 update count=1 宣称业务成功。

JDBC 规范中若事务仍活动时从 false 切回 setAutoCommit(true)，可能**提交**未结束的工作（切换模式会提交当前事务）；不能把它当清理/回滚。close() 对未结束事务的行为由实现决定，应用必须主动 commit/rollback；池化 Connection.close 往往仅归还逻辑连接，池/事务管理器负责正确清理隔离/只读/auto-commit 等状态。失联、回滚失败等连接不要直接复用；由驱动/连接池淘汰或明确失效。SET LOCAL/隔离设置应该在正确事务阶段执行；JDBC setReadOnly 是优化提示，不能作为数据写权限控制。Spring 管理事务时不要再手动 getConnection、commit、关闭共享连接，除非使用框架适用的资源接入方式。

### 2.2 ORM persistence context：save 与 flush 与 commit

Jakarta Persistence 3.2 的 Persistence Context（持久化上下文）管理已加载实体、身份和改动；提供方在合适的同步时机生成 SQL（dirty checking），而不是每次 setter 都立即写数据库。示意：

~~~text
EM.find(id) -> managed entity (status=DRAFT, version=8)
setStatus(CANCELLED) -> 内存属性变了
EM.flush() -> 发送 UPDATE ... WHERE version=8，DB 检查、返回1行
EM transaction.commit() -> 可能再次 flush、检查延迟约束、持久提交
服务调用方拿到代理返回值 -> 可按实际事务完成状态决定响应
~~~

初始行仍 DRAFT/v8；T1 修改，flush 成功后数据库事务内可看到 CANCELLED/v9；另一个 RC 普通读仍看到 DRAFT/v8。T1 随后因业务异常 rollback，DB 回到 DRAFT/v8（旧 Java 对象已经改值，不能假装其属性会自动撤回；失败后清理/关闭上下文，新事务重载）。若提交时 FK 延迟检查失败，flush 成功也无已提交效果。FlushModeType.AUTO 可因查询同步变更以反映查询相关更新，COMMIT 模式至少在提交时同步但查询对未同步变化的可见性并不统一；提供方可能提前发送 SQL。不能靠“没调用 saveAndFlush 就肯定没 SQL”推理锁时间。反过来 flush != commit，flush 也可能使锁更早取得。JPA save、Spring Data saveAndFlush 不是不同事务：需确认实际使用同一 EM/事务上下文，具体 ORM 机制详见 [Spring Data JPA、事务传播与连接池](../02-Spring生态/04-Spring-Data-JPA、事务传播与连接池.md)。

### 2.3 COMMIT 结果未知（Unknown Outcome）：三条故障路径

以 op-123，转账1000、余额10000/5000 为例：

| 发生位置 | 数据库真相 | 客户端收到 | 能否重新扣款 |
|---|---|---|---|
| 已扣但未提交，DB 明确回滚（例如40P01/40001） | 余额原值 | 明确事务失败 | 用相同 opId 新事务，重新读/校验整个用例 |
| COMMIT 已持久且 ACK 到达 | 9000/6000 | 成功 | 不再重复 |
| COMMIT 请求可能到达，ACK 丢失 | 可能9000/6000，也可能原值或仍在进行 | 连接异常/超时 | 不能以新 opId 直接再扣，先按相同 ID 查证/仲裁 |

第三种两条不同真实路径在客户端都可能表现为 SocketException/SQLException；即使 catch 内 rollback 尝试失败或连接重连，无法由异常文字证明先前事务状态。先把稳定业务操作 ID + 租户/操作类型/请求指纹 + 最终本地结果与余额同事务写入（第六节 DDL）。重试携原 ID，由唯一约束处理同时正在提交的原尝试：若先前成功就返回已保存结果；若先前回滚就有机会插入并执行业务；参数不同则拒绝。读结果应走主库等能满足所需一致性的路径，查不到时可能原请求尚未完成，不一定立即失败。作用域限制、授权、金额及币种匹配、去重记录保留期要覆盖业务重试/对账窗；同 ID 返回已有成功事实不是 HTTP 响应字节完全相同的承诺。

若持久配置允许已 ACK 提交在灾备丢失，操作记录和余额可能一起缺失，外部已支付仍需对账；幂等表不是替代 RPO 的工具。对于数据库明确拒绝事务，重试仍需有界、重算后可能发现余额不足，不能承诺最后成功。外部网络失败类型不能直接照搬数据库 SQLSTATE 重试白名单。

### 2.4 取消、超时、截止时间

假设客户端预算500ms：借连接100ms、SQL锁等待/执行合计250ms、提交或结果查证剩150ms；此处数字为预算分配。若 RPC 在450ms 超时，服务端可能仍在处理；取消 HTTP、Thread.interrupt、Future.cancel、JDBC Statement.cancel、PG statement_timeout 不是同一个动作。驱动支持程度、请求到达时机不同，取消可能赶在执行前、等锁中、提交前，或提交后（此时无法撤销）。PG 在普通显式事务发生语句取消错误后，应结束事务/按保存点协议恢复。用户看不到 ACK 只是未知，不是余额复位；已经完成的业务需要有授权的新退款/冲正操作，不是 JDBC rollback。

把总 Deadline 逐层传递，每次计算剩余预算。PG lock_timeout=150ms 限单次取锁等待，statement_timeout=300ms 限语句；两条300ms SQL 仍可超出500ms，不是整事务保证。连接池获取、等待重试、提交和业务状态查询均应纳入整体设计。网络取消路径要生产可观测：opId + 数据库事务实际结果 + 业务状态，不能用“客户已断开”替代一致性检查。

## 三、怎样选择事务边界：Spring 代理与实际参与资源

### 3.1 一个用例中的原子单位

判定顺序：明确禁止的已提交中间态 → 找到涉及的数据和约束 → 选覆盖这些资源的物理事务 → 把长等待和外部不可回滚操作移出临界区 → 用业务状态显式跨越边界。

同库下单的教学初始状态：库存1、没有订单O1。若“扣库存 + 插入订单”必须一起成立，库存 WHERE available>=1、订单插入都应加入同一事务；订单唯一键失败时库存也回滚。把两个 Repository 分别 COMMIT 即便都在一个 Java service 中，也可能留下扣库无单。反之等待用户确认30秒不应锁定库存数据库行30秒：假设每次独占行30s，单 SKU 理论最多2次/分钟；使用短事务创建带过期时间/明确状态的业务 Reservation，后续确认/释放再用短事务，第七节推演。不要为了缩短持锁把已定义的强不变量拆断，更不要在事务内进行不必要的慢 RPC、文件上传、人工审批。

### 3.2 Spring Framework 6.2 常见代理式事务：逻辑范围 vs 物理事务

底层关系（命令式、同一个资源事务管理器、常规代理模式）：

~~~text
caller -> service proxy -> TransactionInterceptor
       -> manager: obtain/bind Connection or EntityManager
       -> target method -> repository (joins same bound resource)
       -> target returns / throws
       -> interceptor: commit or rollback (and unbind)
       -> caller receives return / exception
~~~

外部调用 public 方法经过代理，注解才参与决策。下面是行为片段而非完整应用，import/依赖省略，未运行 Spring：

~~~java
@Service
class OrderService {
    private final OrderRepository repo;
    OrderService(OrderRepository repo) { this.repo = repo; }

    @Transactional
    public void place() {
        repo.insertOrder();  // 参与当前事务
        this.audit();        // self-invocation：未经过代理
        throw new IllegalStateException("fail after audit");
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void audit() {
        repo.insertAudit();
    }
}
~~~

假定 repo 方法使用同资源且不独立开启新事务。外部 caller 调用代理 place，内部 this.audit 未触发 REQUIRES_NEW；二者随外层异常一同回滚。若把 audit 放入单独的 Spring Bean，外部通过代理调用并成功提交，则 audit 可保留、外层 order 回滚；这只有在审计记录表达“尝试过、失败也保留”时合理，若记录却宣称“订单成功”就是业务错误。AspectJ weaving 模式不依赖相同代理边界，不能将 self-invocation 结论泛化。

| 外层已有物理事务 X | 内层经过代理 | 内层动作及外层失败结果 |
|---|---|---|
| REQUIRED（默认） | 加入 X | 同一物理事务，不可能独立提交；内层设置 rollback-only 后即使外层 catch 也可能在外层 commit 抛 UnexpectedRollbackException |
| REQUIRES_NEW | 暂停 X，开独立事务 Y | Y 提交后外层回滚不撤销它；Y 使用额外资源（通常另一连接），看不到 X 未提交的数据，甚至等待 X 已经持有的锁 |
| NESTED（支持 JDBC 保存点时） | X 内保存点 | 内层失败回退部分修改，外层仍可决定提交；外层回滚时全部撤销。并非所有事务管理器/JPA 操作支持此语义 |

反例：两个并发外层请求各占一条连接，池最大2，同时进入 REQUIRES_NEW，两个线程等待借第三条连接而自己持有前两条，谁也不能结束；有超时则失败。池+1在特定单层/无其他阻塞时可保证至少一方前进，但若 Y 还需 X 锁住的记录，即使有空闲连接，也可能自我等待到锁超时。因此避免不必要的独立事务，不能只扩池。

默认回滚策略（Spring 6.2）：目标方法抛 RuntimeException 或 Error 默认回滚；普通 checked exception 默认不触发回滚（仍可能因数据库/其它规则标记失败）。例如 insert 后 throw new IOException，默认事务可能成功提交而 caller 收到异常；若业务要求其触发回滚，明确 @Transactional(rollbackFor=IOException.class) 或配置 6.2 的 @EnableTransactionManagement(rollbackOn=RollbackOn.ALL_EXCEPTIONS)，核对工程实际策略。反过来 catch RuntimeException 仅返回“成功”，拦截器未收到异常；若内部未标 rollback-only，修改可能提交。如果 SQL 已使 PG 事务失败、或另一经过代理的 REQUIRED 已置 rollback-only，catch 无法使它变成可提交。应让业务失败准确传播、调用明确回滚策略；不要把所有异常和已知业务拒绝简单归一为“全部重试”。

隔离、timeout 与 readOnly 默认以新建的实际事务为准，加入外层 REQUIRED 不自动把已有 RC 升为内层声明的 SERIALIZABLE。可在事务管理器启用严格验证既有事务属性，避免静默不匹配。Spring readOnly 通常是优化提示，某些配置在 DB 层施加只读；不替代数据库角色权限和领域授权。

### 3.3 线程、资源、远程调用边界

命令式 Spring 事务通常通过线程关联资源；如果 @Transactional 方法在当前线程开启事务 X，再 CompletableFuture.supplyAsync(() -> repo.write(...))，默认 worker 没有 X 的线程上下文。worker 可能另开事务并独立提交，外层回滚不保证撤销它；join() 只是等待 Future，不把两个事务合并。不要跨线程共享非线程安全 EntityManager 或 JDBC Connection。若用 ReactiveTransactionManager，事务资源与 Reactor Context/同一 reactive pipeline 相关，不等同 ThreadLocal；不能把阻塞 JDBC 和 pipeline 任意混用并假定自动参与。详细框架传播原理在 Spring 专章，本节重点是选择实际事务边界。

两个普通数据源、数据库+Kafka/HTTP，也不会因位于同一注解自动加入同一物理事务。JTA/XA/2PC 需要事务管理器和支持/加入协议的实际资源；参与者可以进入 prepared（已准备、尚未最终提交）状态、恢复依赖可靠协调器日志，通信中断会延长锁/资源占用。普通第三方 HTTP 支付通常没有这种参与/回滚接口，不在 2PC 物理保护范围。更多分布式协调协议在 [分布式事务、2PC与最终一致性](../../05-微服务架构/03-分布式数据一致性/01-分布式事务、2PC与最终一致性.md)，本章后面给出如何识别并跨越边界，而非重述整套架构。

## 四、乐观锁：比较预期版本，拒绝陈旧决策

### 4.1 版本条件与受影响行数

乐观锁（Optimistic Locking）假设冲突相对少，读取时获得版本，提交时比较预期。例子：

~~~sql
UPDATE orders
SET status = 'CANCELLED', version = version + 1
WHERE tenant_id = :tenant
  AND id = :id
  AND version = :expected_version
  AND status = 'DRAFT';
~~~

只有身份、版本与状态都匹配才修改。version 每次受保护修改递增，避免“值改了又改回去”仅比较状态无法发现的变化。受影响行数一行表示本次更新成立，但外层事务仍要成功提交；零行则可能是不存在、无权限范围、版本变化或状态已不允许，不应对所有零行统一宣称“版本冲突”。

先执行受租户约束的查询才能向有权用户解释具体原因；为不泄露对象存在性，无权请求可能统一返回未找到。版本号不是权限证明，猜中版本也不能操作他人订单。

### 4.2 冲突后重读、合并、拒绝分别何时适用

用户在页面读取版本 8，另一用户提交版本 9，旧页面保存应提示冲突并提供当前数据。若只改两个互不相关字段，可以在领域规则允许时做三方合并：比较原值、用户修改、新当前值，确认没有相互影响后再提交新版本。不能直接把旧 DTO 整体覆盖到新实体。

例如一人改送货备注、一人改联系电话可能可合并；一人更改币种、一人更改价格，字段不同却语义关联，不能自动合并。用户确认型操作通常应返回业务冲突而非后台无限重试，避免把用户未同意的新事实当作已授权。

HTTP 自定义版本冲突可按契约返回 409；如果用 ETag 与 If-Match 表达前置条件失败，则通常对应 412。协议码要匹配契约，不能说“乐观锁永远返回 409”。后台纯计算操作可在次数与总预算内重读后重算，但业务拒绝不应被伪装成瞬时故障。

### 4.3 JPA @Version 的能力与边界

实体有 @Version 字段时，持久化提供方在受保护更新/检查时比较版本，发现冲突抛 OptimisticLockException，时机可能在 flush 或 commit。应用不应手工随意篡改版本，而要让受控写路径维护。

批量 JPQL/原生 SQL 等路径不能假定自动遵守与普通托管实体相同的版本检查；直接 SQL 写入若不比较或递增版本，会破坏整个协议。批量更新后持久化上下文也可能仍持旧值，需明确刷新或清理策略。

乐观锁保护被比较的实体版本，关联集合与其他实体是否导致同一版本递增要核对具体映射与规则。若订单总额依赖多条明细，只给订单头加 @Version 却允许其他路径独立修改明细，未必能保护整体。可将所有相关修改统一经过聚合根并递增同一保护版本，或选择其他并发机制。

## 五、悲观锁：先取得协调权，再在短事务内决策

### 5.1 SELECT FOR UPDATE 的有效范围

悲观锁（Pessimistic Locking）在执行关键读改逻辑前锁住相关记录：

~~~sql
BEGIN;
SELECT balance, currency
FROM account
WHERE tenant_id = 7 AND id = 101
FOR UPDATE;
-- 在同一连接和事务中完成授权后的业务判断与修改
COMMIT;
~~~

锁通常保持到事务结束，其他不兼容修改等待；普通快照读不一定被阻塞，具体模式与产品有关。自动提交下 SELECT 结束事务后锁已释放，随后 UPDATE 不再受刚才的临界区保护。拿到锁后等用户输入，更会把整个系统资源留给一个慢操作。

PostgreSQL 查不到行时，不会因此锁住“未来可能插入的同一业务号”，创建唯一性需唯一约束。跨行范围不变量也不能只锁当前查出的少量行就保证没有新成员，需要稳定协调记录、合适隔离或其他设计。

### 5.2 等待、死锁与锁顺序

两个转账 A→B 与 B→A，若各先锁付款账户再锁收款账户，会形成循环等待。统一按账户 ID 从小到大锁，再按业务方向扣加，可减少这类死锁。数据库内部触发器、外键和其他资源也可能参与，顺序协议需覆盖实际写路径。

锁等待应有预算，超时快速失败或有限重试；NOWAIT 可在不愿等待时快速拒绝，不能一律把它改为无限等待。SKIP LOCKED 会跳过被锁行，适合部分队列领取，不适合“必须检查全部账户”的资金查询。

高冲突下悲观锁减少无效重算，却可能成为串行瓶颈；它不保证更高吞吐，也不保证永不失败。优化要缩短持锁时间，控制并发入口与热点，而不是仅扩大连接池。死锁或序列化失败应回滚后重试整个业务事务，不能只补跑最后一条 SQL。

## 六、完整本地转账：把一致性、锁和恢复连起来

### 6.1 最小模型与约束

本例限定同租户、同币种、同 PostgreSQL 数据库转账，金额用最小货币单位整数，不处理外部银行或汇率。生产需补权限、风控、审计、单位范围和账本治理。

~~~sql
CREATE TABLE account (
  tenant_id bigint NOT NULL,
  id bigint NOT NULL,
  currency char(3) NOT NULL,
  balance_minor bigint NOT NULL CHECK (balance_minor >= 0),
  PRIMARY KEY (tenant_id, id)
);

CREATE TABLE transfer_operation (
  tenant_id bigint NOT NULL,
  operation_id text NOT NULL,
  from_id bigint NOT NULL,
  to_id bigint NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0),
  currency char(3) NOT NULL,
  state text NOT NULL CHECK (state IN ('APPLIED')),
  PRIMARY KEY (tenant_id, operation_id),
  CHECK (from_id <> to_id)
);
~~~

operation_id 只在该租户内代表一次逻辑转账，结果与余额一起提交。此简化表只保存成功操作，不承诺对失败响应也永久幂等；若产品要求同一 ID 连余额不足结果都固定，需要另设计拒绝结果记录和重试语义。账户余额不是完整财务账本，真实资金系统通常还需要不可随意改写的分录与对账，不应把此示例当可直接上线的银行实现。

### 6.2 按步骤执行与处理分支

下面是事务算法，冒号参数由应用绑定，条件分支由应用实现；不是可直接复制执行的 SQL 脚本。

~~~text
校验身份、租户、金额>0、源目标不同、币种与整数范围
BEGIN
  INSERT transfer_operation(..., state='APPLIED')
    ON CONFLICT (tenant_id, operation_id) DO NOTHING
    RETURNING operation_id

  若未插入：
    查询该租户的已有操作
    参数完全一致：返回已有成功结果，结束当前事务
    参数不一致：拒绝同一ID复用，回滚

  分别按较小ID、较大ID对两个账户 SELECT ... FOR UPDATE
  验证两账户存在、授权范围、币种一致
  验证源余额>=金额，目标余额+金额不会溢出
  UPDATE 源账户 SET balance_minor=balance_minor-金额
  UPDATE 目标账户 SET balance_minor=balance_minor+金额
COMMIT
提交确认后返回成功
~~~

APPLIED 在此事务未提交时对正常读者不可见；后续校验失败必须回滚连同操作记录，不能提交“已应用”但未转账的状态。遇到并发相同 ID，唯一性仲裁可能等待对方事务；PostgreSQL Read Committed 下冲突后另起一条查询可观察已提交结果。若实际隔离或错误状态不同，应按事务结果重试，而不是假定同一 SQL 快照永远能读到对方。

成功操作必须校验所有语义相关参数，不能只看 ID。先锁小 ID 再锁大 ID与资金方向无关；账户 202 给 101 转账，仍先锁 101。更新零行、溢出或任意约束失败都须回滚。账户跨租户查不到时不能退化为只按 id 再查。

### 6.3 五个故障点与恢复

| 故障时刻 | 数据库应有结果 | 调用方恢复 |
|---|---|---|
| 开事务前失败 | 没有本次转账 | 同 ID 可再次请求 |
| 只插入操作记录后失败 | 回滚后无成功记录与余额变化 | 重做完整用例 |
| 已扣款、未入账时失败 | 同事务全部回滚 | 不能只补入账，应完整重试 |
| COMMIT 被明确拒绝 | 没有本次已提交效果 | 按错误类型重试或拒绝 |
| 已提交但响应丢失 | 余额与操作结果都已提交 | 同 ID 查回结果，不能新 ID 再转 |

正常进程崩溃后未提交事务由数据库恢复处理，但本地持久化与灾难切换仍遵循前述故障模型。应用在结果未知时不能先给对端“保证已失败”，又稍后发现钱已到账；API 应提供可查证状态。

### 6.4 改成乐观锁是否更好

也可给两账户加 version，读取后分别条件更新，并与操作记录同事务，任何一项冲突回滚全部。低冲突时减少预先锁定的等待，但 UPDATE 本身仍有数据库并发协调，不是“完全无锁”。

若热点账户持续竞争，乐观失败导致两条账户逻辑不断重算，可能比短悲观临界区更贵；反之长时间持锁会拖垮系统。选择应看冲突率、临界区成本、等待预算与公平性，验证两种方案在相同业务约束下的成功吞吐与尾延迟，而非按读写比例单独决定。

## 七、库存、文档和高价值序列操作的不同选择

### 7.1 用户编辑文档：尊重用户意图

编辑持续几分钟时不能一直持数据库行锁。客户端带版本或 ETag，保存时乐观比较；冲突后展示差异，按领域规则合并或让用户确认。重试不是把旧全文覆盖到最新版本，尤其审批文件、合同和医疗记录不能静默“最后写入者胜”。

版本检查只在保存时短暂运行，读取可通过普通快照；若还要协同实时编辑，那是另一种变更合并协议，不能因为加了 version 就声称支持协作编辑。

### 7.2 库存热点：条件更新、排队与所有权

只需库存不低于零，可优先原子条件更新并检查行数，不一定先 SELECT FOR UPDATE：

~~~sql
UPDATE stock
SET available = available - :quantity
WHERE tenant_id = :tenant AND sku = :sku
  AND :quantity > 0 AND available >= :quantity;
~~~

单行正确性不等于整个订单正确性；多个 SKU 与订单创建仍需合适事务，扣了库存却没建单不能无恢复地遗留。预留模式可建预留 ID、数量和到期状态，确认/释放用条件状态迁移，避免重复释放把库存加多。

极热 SKU 仍可能串行竞争。队列或分区所有权把同一键交给一个处理通道，能控制并发和削峰，但增加等待、故障接管、重复消息与所有权 fencing（隔离旧持有者）责任。仅用一个租约锁而无法拒绝旧持有者的迟到写入，可能在接管后出现双写。无论哪种模式，不能以排队受理等同最终有货。

### 7.3 小范围高价值操作：短悲观协调可更直接

发放某个唯一名额或变更少量高度关联记录，若冲突高而判断很短，先锁稳定协调记录再执行，可能比重复乐观失败更清晰。需要有界等待、统一顺序、数据库约束和审计，避免锁粒度扩大成全租户串行。

若操作真正要求“序号连续无缺”，普通数据库序列不能自动满足，因为回滚等可能留空；应先澄清是否只是唯一且大致递增，还是法律/业务要求连续。更强的编号规则会增加串行化与恢复成本，不要把技术 ID 当业务承诺。

## 八、跨系统边界：可靠发布、补偿与对账

### 8.1 Outbox：避免数据库成功但事件丢失

数据库提交订单后直接发 Kafka，进程可能在二者之间崩溃；先发 Kafka 再提交又可能产生没有订单的事件。Outbox 在同一本地事务写订单与待发消息，转发器持续投递并记录进度。

若代理已收到消息但转发器尚未记成功时崩溃，会重发。因此消费者按稳定消息 ID 去重，并把去重记录与本地业务效果同事务提交。它缩小并可靠恢复发布窗口，不保证任意下游效果全局恰好一次。事务提交后的回调也不是持久 Outbox，进程可能在回调执行前消失。

### 8.2 Saga：补偿是新的业务动作

Saga 是把跨服务流程分成多个本地事务，每步成功推进状态，失败后按业务执行补偿。例如预留库存、授权支付、创建发货；支付失败可释放预留，已发货后则可能需要退货而不是简单删除订单。

补偿自身可能失败、重试或遇到并发，必须有操作 ID、持久步骤状态和人工处理入口。它不是数据库回滚，不保证中间状态从未被人看到。业务需要隔离这些状态，例如仅对已确认订单允许发货，并为重复与乱序的回调定义状态转换。

高价值流程要明确不可逆点：向外付款或发货后补偿可能有成本与时延，不能承诺“失败就恢复到从未发生”。选择最终一致前必须得到业务对中间状态与恢复时限的接受。

### 8.3 幂等与 Reconciliation：把遗漏和不确定收敛

幂等保护重复执行，对账（Reconciliation）比对权威记录并找出遗漏、漂移与结果未知。例如本地付款显示处理中，但支付机构已有成功流水，应按可信外部业务 ID查询并更新状态；不能仅凭客户端回调金额。

对账应有周期、差异分类、自动修复边界与审计。自动退款或补扣本身是新高风险写入，要有授权规则，不能把所有差异直接抹平。来源、重试、补偿和对账共同构成恢复闭环，而不只是列四个模式名。

## 九、工程验证与排障：验证不变量而非只测方法返回

### 9.1 本地并发实验应该看到什么

在独立测试环境创建第六节表，两账户初始 10000 与 5000。A 读取订单版本 8，B 也读版本 8；A 成功更新到 9 后，B 的 version=8 更新应零行，或 ORM 抛适用版本冲突。检查最终值不被旧请求覆盖，不要只断言异常类。

转账实验用两个独立连接并设置屏障：让两个请求同时带同 operation_id、同参数开始，最终只一笔效果，余额为 9000 与 6000；不同参数复用同 ID应拒绝。再在扣款后人为抛异常，确认两余额和操作记录一起回滚。不同 ID 的合法两笔转账则必须累计两次，不能误去重。

验证悲观锁时让 A 锁住较小账户，B 尝试取得同一锁，应等待或按预算失败；A 完成后 B 重新读实际状态。分别模拟反向访问制造死锁、统一顺序减少死锁。实验需要真实独立连接，单线程内顺序调用两个服务不能证明并发正确性。

### 9.2 故障注入与指标

还需在提交响应丢失、消费者提交后确认丢失、补偿服务超时、旧持有者恢复等故障点测试。单纯关闭应用不一定能准确制造 COMMIT 结果未知，测试必须记录注入位置与数据库真实结果。不能把其他数据库或内存模拟的通过结果视为 PostgreSQL 崩溃恢复证明。

监控事务时长、锁等待、版本冲突率、重试次数、连接获取等待、提交失败/未知数量、Outbox 最老未发年龄、Saga 卡住时长与对账差异。按业务操作 ID 串起日志，避免敏感载荷与高基数字段进入通用指标标签。

冲突率升高先看是否是热点、过长临界区或多层重试；“零版本冲突”也可能是某些 SQL 绕过 version。出现连接耗尽查长事务和远程等待，不能仅扩池。事务成功而业务仍不一致，则查写入口、跨资源副作用与状态机，不要只换隔离级别。

## 十、完整面试回答与深入追问

### 10.1 “一个 @Transactional 能保证订单、扣款和发消息原子吗？”

回答示例：“先确认事务管理器和参与资源。如果只是一个本地数据库，注解可以保护实际加入的数据库操作，但不自动覆盖远程支付和 Kafka。我会把本地订单状态与 Outbox 同事务提交，远程支付使用稳定操作 ID、结果查证和持久状态机；跨步骤失败按业务补偿并对账。只有支持且实际加入分布式事务的资源，才谈相应协调保证。”

追问：“提交后再发消息不是够了吗？”答：“进程可在提交后、发出前崩溃，回调不是持久任务。Outbox 把待发意图随订单提交；转发仍可能重复，消费端必须去重。”

### 10.2 “乐观锁和悲观锁怎样选择？”

回答示例：“我先确定不变量与冲突范围。编辑文档适合版本比较，冲突后让用户确认；短而高竞争的少量记录可悲观协调；单行库存条件可以直接原子更新。乐观锁也会在数据库更新时协调，悲观锁也可能死锁，两者都需处理提交失败。实际选择比较冲突率、重算成本、持锁时间、等待与吞吐，而非简单读多选乐观、写多选悲观。”

追问：“乐观锁失败直接重试原更新？”答：“不应盲目重放旧绝对值。必须重读后重算或返回冲突；若是用户意图关联新状态，应让用户确认。若是完整事务失败，则新事务重新执行整个决策。”

### 10.3 “事务成功返回后服务器断电，会丢钱吗？”

回答示例：“要区分应用进程崩溃、主机/磁盘损坏和跨区域切换。正常持久配置下数据库通过 WAL 等机制恢复本地已确认提交，但异步提交或异步副本切换会改变承诺。我会确认写持久化、复制确认范围、RPO 与恢复演练，不笼统承诺任何灾难都零丢失。若只是响应没送达，客户端也不能认定失败，要按操作 ID查证。”

追问：“ACID 不就是绝对可靠？”答：“它有资源与故障模型边界，而且不自动证明业务规则、授权或外部副作用正确。可靠性需要事务、配置、存储、复制、备份和应用恢复一起成立。”

## 十一、扫雷自测与推理答案

### 11.1 flush 成功是否代表事务已提交？

**不代表。** flush 只是把待处理变更同步到数据库，仍可能回滚，提交阶段也可能失败。应在实际提交结果确定后声明对应成功；代理外的调用方也要处理提交时异常。

### 11.2 version 更新零行一定是并发冲突吗？

**不一定。** 记录不存在、租户范围不符、状态条件失败也会零行。先防信息泄露，再对有权主体按实际状态分类。不能以一次零行证明某个特定原因，更不能把零行当成功。

### 11.3 同一记录所有写入口都要维护 version 吗？

**受该协议保护的写入都要遵守。** 一个批量 SQL 绕过比较或递增，就可能让旧客户端无法识别变化。JPA 注解不是对数据库所有入口自动生效的魔法；脚本、作业与关联修改都要审查。

### 11.4 悲观锁查完后结束事务，再更新是否仍受保护？

**不受先前锁保护。** 锁随事务结束释放，其他事务可在两步之间修改。读、判断、写应在同一受控事务，或改为版本条件/原子更新。

### 11.5 为两账户加独立版本是否自动保护所有跨行规则？

**不自动。** 本地转账可通过两次条件更新同事务、任一失败全部回滚保护；但跨行读取、分别修改的写偏差可能没有同一行冲突。需围绕具体不变量选共同协调或可串行化。

### 11.6 扣款成功后入账抛异常，重试只补入账可以吗？

**在同一已回滚本地事务的前提下不可以。** 扣款也已撤销，只补入账会凭空加钱，应完整重试。若本来跨两个已独立提交系统，则要按真实状态机恢复，不能套用本地回滚假设。

### 11.7 COMMIT 后断网是否等于可以换 ID重试？

**不能。** 可能已经提交，换 ID会成为新业务。保留原操作 ID，查证或在数据库幂等仲裁下恢复，区分明确回滚与结果未知。

### 11.8 Outbox 是否保证下游支付恰好一次？

**不保证。** 转发和消费都可能重复；本地消费事务不能回滚外部支付。需外部幂等键、操作状态与结果查询，再配合补偿和对账，明确每一份保证的覆盖范围。

### 11.9 有钱时先申请悲观锁，是否适合让用户几分钟后确认？

**不适合长时间持数据库事务。** 用业务预留状态、到期规则、确认/释放幂等和恢复机制表达等待，数据库事务只完成短暂状态迁移。业务预留与数据库锁是不同层次。

### 11.10 Saga 补偿成功是否证明流程从未发生？

**不能。** 中间状态可能已经可见，补偿是新事务，可能有费用、延迟或无法完全逆转的效果。需定义不可逆点、受限可见性、重试与人工处理，不把补偿包装成数据库回滚。

## 十二、速记、验证范围与来源

- ACID 先说明资源、约束、隔离与故障模型；本地正确不代表跨系统原子。
- flush、方法返回、commit 确认、业务最终完成不是同一时刻。
- 乐观锁比较预期版本，冲突需重读重算或提示；悲观锁在短事务内协调，并承担等待与死锁。
- 热点库存优先分析原子条件更新与状态模型，不机械先加锁或换队列。
- 重试明确回滚的完整事务；提交结果未知按稳定业务 ID查证。
- 跨边界用持久状态、可靠发布、幂等、补偿与对账形成闭环。

本章 SQL与算法是教学实现，转账算法包含应用分支，不是可直接执行的 SQL 脚本。未运行 PostgreSQL/JPA/Spring 集成、双连接并发、崩溃或外部支付实验；正文的预期结果不能视为测试通过。已检查原主题覆盖、全部小节自足性、参数/字段与事务失败时序、面试追问和自测答案。独立状态模型验证只能帮助检查算术与恢复推理，不能证明真实引擎行为。

一手资料用于核验与可选追溯：

- [PG17 事务教程](https://www.postgresql.org/docs/17/tutorial-transactions.html)、[约束](https://www.postgresql.org/docs/17/ddl-constraints.html)、[SET CONSTRAINTS](https://www.postgresql.org/docs/17/sql-set-constraints.html)、[ROLLBACK TO SAVEPOINT](https://www.postgresql.org/docs/17/sql-rollback-to.html)、[异步提交](https://www.postgresql.org/docs/17/wal-async-commit.html)。
- [JDBC Connection（Java SE 21）](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)。
- [Spring 6.2.x Transactional API](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/Transactional.html)、[EnableTransactionManagement](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html)、[Propagation](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/Propagation.html)、[事务传播参考](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)。

- [PostgreSQL 17 WAL introduction](https://www.postgresql.org/docs/17/wal-intro.html)、[WAL configuration](https://www.postgresql.org/docs/17/runtime-config-wal.html)：日志、提交确认与持久配置边界。
- [PostgreSQL 17 Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)、[Transaction Isolation](https://www.postgresql.org/docs/17/transaction-iso.html)：锁生命周期、死锁、隔离与重试。
- [Spring Framework 6.2 Using @Transactional](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/annotations.html)：代理、事务规则及配置；项目实际策略须核对。
- [Jakarta Persistence 3.2 规范](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)：实体版本、乐观/悲观锁、flush 与批量操作边界；不把某个提供方额外行为当标准保证。
