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

前章 [索引、执行计划、锁、隔离级别与死锁](02-索引、执行计划、锁、隔离级别与死锁.md) 有 PG17 与 MySQL8.4 两会话详细推演及实验步骤。本章从事务边界看：假设 T1 第一次读余额100，T2 提交改成80，T1 再读。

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

以第一节表为例，一个**无框架**的 JDBC 教学片段（需 PG JDBC 驱动及 DataSource，未连 PG 实跑；Java 片段经 JDK21 代理桩编译并检查分支，见第九节）：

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

初始行仍 DRAFT/v8；T1 修改，flush 成功后数据库事务内可看到 CANCELLED/v9；另一个 RC 普通读仍看到 DRAFT/v8。T1 随后因业务异常 rollback，DB 回到 DRAFT/v8（旧 Java 对象已经改值，不能假装其属性会自动撤回；失败后清理/关闭上下文，新事务重载）。若提交时 FK 延迟检查失败，flush 成功也无已提交效果。FlushModeType.AUTO 可因查询同步变更以反映查询相关更新，COMMIT 模式至少在提交时同步但查询对未同步变化的可见性并不统一；提供方可能提前发送 SQL。不能靠“没调用 saveAndFlush 就肯定没 SQL”推理锁时间。反过来 flush != commit，flush 也可能使锁更早取得。JPA EntityManager.persist/merge 与 Spring Data Repository.save/saveAndFlush 不会仅因 API 名不同就形成不同事务；save 不是 EntityManager API。需确认实际使用同一 EM/事务上下文，具体 ORM 机制详见 [Spring Data JPA、事务传播与连接池](../02-Spring生态/04-Spring-Data-JPA、事务传播与连接池.md)。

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

### 4.1 版本是一次决策的前提，不是权限

乐观锁（Optimistic Locking）允许多个事务先读同一数据，写时由数据库原子比较预期版本（Compare-And-Set, CAS）。在 PostgreSQL 17 中这条 UPDATE 本身仍须协调行级写冲突；“乐观”指不在最初的读与随后思考之间保持排他锁。

设 PostgreSQL 表 orders(id bigint PRIMARY KEY, tenant_id bigint NOT NULL, status text NOT NULL, note text, phone text, version bigint NOT NULL) 的一行如下（id 全局唯一，tenant_id 用于隔离租户；Java 实体示例单独说明 JPA，不要求与 SQL 共用物理命名策略）：

| id | tenant_id | status | note | phone | version |
|---|---|---|---|---|---|
| 101 | 7 | DRAFT | A | 123 | 8 |

客户端 A 和 B 都先读到版本 8，再各请求取消。授权在服务端确认，更新必须同时约束租户、状态及预期版本：

~~~sql
UPDATE orders
SET status = 'CANCELLED', version = version + 1
WHERE tenant_id = 7 AND id = 101
  AND version = 8 AND status = 'DRAFT'
RETURNING version;
~~~

在 PostgreSQL Read Committed 下，假设两个独立事务按以下次序执行：

| 步骤 | T1 | T2 | 对其他普通读者的可见状态 |
|---|---|---|---|
| 1 | SELECT 得到 DRAFT/8 | SELECT 得到 DRAFT/8 | DRAFT/8 |
| 2 | UPDATE 匹配一行，生成 CANCELLED/9 | | DRAFT/8 |
| 3 | | 同样的 UPDATE 等待 T1 结束 | DRAFT/8 |
| 4 | COMMIT | 醒来后重新判断更新后的行，version=8 不成立，返回零行 | CANCELLED/9 |
| 5 | | 结束事务，不把零行当成成功 | CANCELLED/9 |

如果第 4 步 T1 ROLLBACK，T2 在无其他竞争且仍满足条件时命中一行，提交后版本仍是 9；不是 10。若改用 PostgreSQL Repeatable Read，面对已在当前快照之后被其他事务修改的目标行，可能直接收到 SQLSTATE 40001，而不是零行。这是隔离级别与业务版本条件两个不同层次。

为什么只比 status 不够？T1 读 DRAFT/8 后，审批流程把状态变为 REVIEW/9，之后撤回 DRAFT/10。T1 的旧 DRAFT 条件会误判未发生变化（ABA：值经历 A→B→A），version=8 则拒绝。版本必须在每次受保护变化时递增，删除后重建同一身份也不能随意复用旧版本标识；迁移/批量脚本不能绕过协议。

零行可能意味着查无该行、租户不匹配、状态不可取消、陈旧版本。不要只凭影响行数选择错误原因；在权限允许下重新读取当前数据再分类，不允许仅凭 id 绕过租户查询，也不因 version 猜中就授予权限。对无权主体可以统一不暴露存在性。

### 4.2 冲突恢复：重读、三方合并还是要求用户确认？

仍以版本 8 为基准，A 改备注 B 后提交版本 9；B 用户同时将电话改为 456，携带旧版提交。服务端拒绝 B 的 version=8，再比较三份资料：

| 字段 | 基线 v8 | 当前 v9 | B 的期望 | 处理 |
|---|---|---|---|---|
| note | A | B | A（未改） | 保留 B |
| phone | 123 | 123 | 456 | 应用 456 |

若两字段在业务上独立，可生成 note=B、phone=456，以 v9 为条件提交 v10；若中途出现 v10，还需重新判断。整个旧 DTO 覆盖当前实体会把 A 的备注改回去。反例：原价 100 CNY，A 改 USD，B 改数字为 150，即便字段不相交也不能自动合并成 150 USD；需用户确认汇率、金额与币种的语义。

后台计算若输入已过期，可在预算内重读并重算（例如根据最新库存生成下一项计划），但用户明确批准过原始价格时，不能自动基于新价格重放购买。HTTP 自定义冲突可用 409；按 HTTP If-Match 表达条件时，强 ETag 比较失败一般返回 412（Precondition Failed），例如客户端 If-Match: "v8"，当前 ETag: "v9"。ETag 是表示的验证器，应随受保护的表示变化（含需要区分的变体）；弱 ETag 不满足 If-Match 强比较。响应状态码是协议契约，不是数据库异常的固定映射。

### 4.3 JPA @Version、锁模式与逃逸的写路径

Jakarta Persistence 3.2 的版本字段由提供方管理。以下是简化实体（省略普通 getter/setter，JPA 代码未运行）：

~~~java
@Entity
class OrderEdit {
    @Id Long id;
    Long tenantId;
    String status;
    String note;
    @Version Long version;
    protected OrderEdit() {}
}
~~~

当两个 EntityManager 分别在事务中 find(OrderEdit.class, 101L)，各获得 version=8 的托管对象。T1 改 note，在 flush/commit 时提供方按版本保护写入；T2 改 note 时发现版本已变，抛 OptimisticLockException（可能在 merge、flush 或 commit 时发生，具体时机按规范及实现），事务标记回滚。典型 SQL 为 UPDATE ... WHERE id=101 AND version=8，递增 version；具体 SQL 结构及递增时机不是 JPA 标准固定实现。

必须区分三种对象：

- managed（托管）：当前 EntityManager 中，修改由 dirty checking（脏检查，即检测托管状态变化）同步。
- detached（脱管）：曾被托管但已不属于当前上下文，例如关闭 EntityManager 后；merge 把状态复制到托管对象并返回它，原对象不因此变托管。旧版本的 detached 实体应经过版本检查，但不能依靠 merge 自动合并用户语义。
- DTO：请求携带旧版本 8；服务端若重新 find 得到 v9 的托管对象，直接 setter 后提交，提供方检查的是 v9，不是用户的 v8！应先确认 tenantId/授权，再比较 dto.version 与 managed.version；通过后修改。之后的并发变化由提供方版本检查保护。

JPQL bulk update（批量更新）直接更新数据库，不按普通实体的乐观锁规则自动比较/递增版本，也不会同步内存持久化上下文。受控写路径示例：

~~~java
// 已开启事务，且上下文无无关待写入实体；参数已绑定、授权已校验。
em.flush();
int n = em.createQuery("""
    UPDATE OrderEdit o SET o.status = :newStatus, o.version = o.version + 1
    WHERE o.id = :id AND o.tenantId = :tenant
      AND o.version = :expected AND o.status = :oldStatus
    """)
    .setParameter("newStatus", "CANCELLED").setParameter("id", 101L)
    .setParameter("tenant", 7L).setParameter("expected", 8L)
    .setParameter("oldStatus", "DRAFT").executeUpdate();
em.clear(); // detach 所有实体；后续需要重新查询，不使用旧托管引用
// n != 1 时按权限与当前状态分类；需要撤销前置变更则回滚。
~~~

这里故意显式维护版本，不是让应用任意修改托管实体的 @Version 字段。clear 前必须考虑未 flush 的改动会丢失；必要时将 bulk 操作隔离在专门事务/上下文。原生 SQL、运维脚本也一样。

JPA 版本保护范围包含实体非关系字段及该实体拥有（owning side）的关系状态；不意味着另一个关联实体的内部字段都被同一版本保护。若订单头 v8 总价 100，另一事务直接改独立的订单项价格至 200 却不更新订单头，依赖总价的确认仍能看到 v8。要统一经聚合根更新且共同增加其版本（必要时使用 OPTIMISTIC_FORCE_INCREMENT），或者锁定稳定协调行/采用能保护不变量的方案。OPTIMISTIC 要求检查版本；OPTIMISTIC_FORCE_INCREMENT 同时确保版本增加，增加时机可能延后到 flush/commit。READ、WRITE 是这两个模式的旧别名；不等于数据库的共享/排他悲观锁。

### 4.4 安全实验：版本条件的最小行为

以下 Python 3 标准库实验仅使用临时 SQLite 数据库与两条独立连接，先顺序读同一版再提交竞争写，不模拟 PostgreSQL 同时锁等待；已实际运行：

~~~python
import sqlite3, tempfile, pathlib
with tempfile.TemporaryDirectory() as d:
    p = pathlib.Path(d) / 'cas.db'
    a, b = [sqlite3.connect(p, isolation_level=None) for _ in range(2)]
    a.execute("create table edits(id integer primary key, status text, version integer)")
    a.execute("insert into edits values(101,'DRAFT',8)")
    assert a.execute("select version from edits").fetchone() == b.execute(
        "select version from edits").fetchone() == (8,)
    q = "update edits set status=?,version=version+1 where id=101 and version=? and status=?"
    assert a.execute(q, ('CANCELLED', 8, 'DRAFT')).rowcount == 1
    assert b.execute(q, ('CANCELLED', 8, 'DRAFT')).rowcount == 0
    assert a.execute("select * from edits").fetchone() == (101, 'CANCELLED', 9)
    a.close(); b.close()
    print(sqlite3.sqlite_version, 'CAS: 1 then 0, final CANCELLED/9')
~~~

实际输出：`3.55.0 CAS: 1 then 0, final CANCELLED/9`。去掉 version 条件仍因 status=CANCELLED 拒绝本例第二次执行，但不能拒绝 4.1 的 ABA 场景；若只改 note、不改 status，则没有版本条件的后一写可能覆盖前者。

## 五、悲观锁：先获得协调权，再决策

### 5.1 PostgreSQL 行锁、事务生命周期与读取

设 account(tenant_id=7,id=101,balance_minor=10000)。T1 在连接 A 执行：

~~~sql
BEGIN;
SELECT balance_minor, currency FROM account
WHERE tenant_id = 7 AND id = 101 FOR UPDATE;
-- 假设校验通过，短事务内扣减 1000：
UPDATE account SET balance_minor = balance_minor - 1000
WHERE tenant_id = 7 AND id = 101;
COMMIT;
~~~

T1 在 SELECT 时取得相应行的 FOR UPDATE 锁，直到事务结束（回滚到保存点时该保存点后取得的锁可释放）。连接 B 的普通 Read Committed SELECT 在 T1 未提交时可以读到旧的 10000，不能把这个旧数据拿去决定无条件覆盖；B 的 FOR UPDATE 或 UPDATE 与该锁冲突时需要等待。T1 提交后，B 在 Read Committed 下锁定满足条件的更新后版本，读到 9000，再作自己的判断；若 T1 回滚则读到 10000。被等待者在快照后删除行时可能不再得到该行。PG Repeatable Read/Serializable 对快照之后已变化的锁定目标可以报错。详细隔离机制与锁矩阵见 [上一章](02-索引、执行计划、锁、隔离级别与死锁.md)。

反例：autocommit=true 时单独执行 SELECT FOR UPDATE，语句事务结束后锁已释放。后一个 UPDATE 并不在同一临界区。查不到 id=101 时，PostgreSQL 也没有因此锁住将来可能插入的那一行；唯一创建要靠唯一约束。若不变量覆盖“所有满足条件的记录”，锁住现在存在的几行不能阻止未来插入；考虑稳定协调行（如租户配额记录）或 Serializable 加整事务重试。

JPA 可在已开启事务中使用：

~~~java
OrderEdit o = em.find(OrderEdit.class, 101L,
    LockModeType.PESSIMISTIC_WRITE,
    Map.of("jakarta.persistence.lock.timeout", 200)); // 提示，单位毫秒
// 校验 o != null、租户及权限，完成短读改后 commit。
~~~

PESSIMISTIC_READ/WRITE 请求长期持有相应悲观锁直至事务完成，WRITE 要防止并发写，且可用于读后写；提供方可用更强的锁实现 PESSIMISTIC_READ。PESSIMISTIC_FORCE_INCREMENT 对版本实体还要求增加版本。锁定的最小范围由映射及规范决定，不等于锁定整个对象图；扩展锁范围可涵盖拥有关系的关联表行，但不会自动锁定其他实体本身，也不保证防止幻读。提供方不保证生成某个固定 FOR UPDATE SQL，也不保证数据库支持 timeout hint。

锁失败若只导致语句级回滚，JPA 使用 LockTimeoutException，不能仅凭该异常断言整个事务已经回滚；若导致事务级回滚，则是 PessimisticLockException 并标记回滚。实际 PostgreSQL 显式事务内 SQL 错误常使事务进入 aborted 状态，应用应结束该事务再决定重试（除非明确采用保存点恢复），不能捕获异常后继续提交原业务。

### 5.2 等待与死锁：从图到可控失败

两账户 101、202，T1 转出 101→202，T2 转出 202→101。如果按付款账户先锁：

~~~text
T1 holds 101 ── waits for 202 held by T2
T2 holds 202 ── waits for 101 held by T1
~~~

等待环形成后，两者都无法独自前进，PostgreSQL 检测死锁并中止其中一个事务（40P01），胜者继续。不能预先假定哪一个失败。将所有写路径统一为先锁 101 再锁 202，T2 若先等 101，尚未持有 202，T1 可继续；业务扣款方向不改变。触发器、外键及其他资源可能带来额外环，顺序协议只消除其覆盖的环。

| PG17 用法 | B 遇到被 T1 锁定的目标行 | 适用/陷阱 |
|---|---|---|
| FOR UPDATE | 默认等锁；受超时/死锁控制 | 转账必须读到目标行后决策 |
| FOR UPDATE NOWAIT | 无法立即取得行锁则报 55P03 | 快速返回忙；不是所有其他锁都不等待 |
| FOR UPDATE SKIP LOCKED | 跳过当前锁定行 | 领取可由其他 worker 处理的任务；不是完整一致查询，不能用于漏查账户 |
| SET LOCAL lock_timeout = '200ms' | 单次锁获取等待超过预算报错 | 与 statement_timeout（整条语句）不同；连接池归还前结束事务 |

重试 40P01 或 40001 时回滚后开启新事务，重新读和判断全部业务条件；补跑最后一条 SQL 可能基于废弃快照。设 20 个请求都在同一订单 v8 上先做 80ms 计算且一起提交：版本保护只能保证首次版本更新至多一笔成功，其余需要重新判断，不能说所有 20 笔必然完成；若前置计算可在读锁外进行、事务内只需 5ms 检查和更新，同一热点的短悲观协调可降低无效重算，但串行临界区也会累积等待。80/5ms 为假设输入而非测试结果。锁内等待 500ms 的远程调用把连接与行锁同时拖住；不要单纯扩大池。不同业务键且冲突稀少时，版本比较或原子条件更新通常更简单；用户编辑数分钟应绝不长持数据库锁。

## 六、完整本地转账：把一致性、锁和恢复连起来

### 6.1 数据模型与操作身份

限定同一 PostgreSQL 17 数据库、同租户、同币种的两个余额记录；金额以最小货币单位的整数表示，不做外部清算或汇率。设租户 7 有 101=10000 CNY、202=5000 CNY（均为分）。一次业务请求 op=A 从 101 向 202 转 1000 分；API 客户端在提交结果未知时必须保留 A。

~~~sql
CREATE TABLE account (
  tenant_id bigint NOT NULL, id bigint NOT NULL,
  currency char(3) NOT NULL,
  balance_minor bigint NOT NULL CHECK (balance_minor >= 0),
  version bigint NOT NULL DEFAULT 0,
  PRIMARY KEY (tenant_id, id)
);
CREATE TABLE transfer_operation (
  tenant_id bigint NOT NULL, operation_id text NOT NULL,
  from_id bigint NOT NULL, to_id bigint NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor > 0),
  currency char(3) NOT NULL,
  state text NOT NULL CHECK (state = 'APPLIED'),
  PRIMARY KEY (tenant_id, operation_id),
  CHECK (from_id <> to_id)
);
INSERT INTO account(tenant_id,id,currency,balance_minor)
VALUES (7,101,'CNY',10000), (7,202,'CNY',5000);
~~~

表的主键使同租户的同一业务 ID 最多形成一个成功记录；从同一源向同一目标转同样金额两次但 ID 不同，仍是两笔。调用者需经过账户级授权，不可以凭知道 operation_id 查询他人的结果。生产系统还需要审计、不可随意改写的账本分录、对账、风控和限额；本教学模型不直接用于银行实现。操作表仅持久成功，不永久冻结余额不足之类的拒绝结果；若业务要求稳定拒绝，需另定义拒绝状态的提交与重试策略。

### 6.2 Read Committed 下的每一步 SQL 与应用分支

以下 SQL 片段中的冒号为应用绑定参数，条件分支由应用实现，所有语句在同一物理连接中的同一事务。先校验来源身份、租户、正金额及 bigint 范围、账户不同，并在操作内校验两账户授权与币种。

1. BEGIN，首先登记幂等业务操作（尚未提交，不对其他事务宣称成功）。

~~~sql
INSERT INTO transfer_operation
(tenant_id,operation_id,from_id,to_id,amount_minor,currency,state)
VALUES (:tenant,:op,:src,:dst,:amt,:ccy,'APPLIED')
ON CONFLICT (tenant_id,operation_id) DO NOTHING
RETURNING operation_id;
~~~

2. 若 RETURNING 无结果，不能执行扣款；另起一条 SELECT（同事务，Read Committed 新语句快照）按 tenant_id、operation_id 查已有操作，重新核对读取权限、源/目标/金额/币种完全相同。相同则结束事务，回原成功回执（此例稳定字段为 operation_id 和 APPLIED，不把当前余额伪装成当时余额）；不同拒绝 ID 复用。若无预期记录，例如隔离/清理策略改变，按异常恢复而非无条件转账。

3. 若插入成功，按 min(src,dst)、max(src,dst) 分别执行下面的 SQL 取得两行，而不按付款顺序。两行必须存在且处于授权范围、币种匹配，源余额足够，目标加法无 bigint 溢出；任意失败都回滚操作记录。

~~~sql
SELECT id,currency,balance_minor,version FROM account
WHERE tenant_id = :tenant AND id = :lock_id FOR UPDATE;
-- 两次查询绑定 lock_id=101，再绑定 202。
UPDATE account SET balance_minor = balance_minor - :amt, version = version + 1
WHERE tenant_id = :tenant AND id = :src AND balance_minor >= :amt;
UPDATE account SET balance_minor = balance_minor + :amt, version = version + 1
WHERE tenant_id = :tenant AND id = :dst
  AND balance_minor <= 9223372036854775807 - :amt;
~~~

4. 两条 UPDATE 各应影响一行；否则 ROLLBACK 整笔。执行中出错（约束/超时/溢出等）也不能提交部分。COMMIT 得到确认再返回成功。PG 示例未在真实数据库运行。

| 步骤 | T1：op=A | T2：也是 A | 实际已提交余额/记录 |
|---|---|---|---|
| 1 | INSERT 成功，尚未提交 | | 10000/5000，无 A |
| 2 | 锁 101、202，扣、加 | INSERT 同一主键，等待唯一性仲裁 | 10000/5000，无 A |
| 3 | COMMIT | INSERT 不产生行 | 9000/6000，一条 A |
| 4 | 响应可能丢失 | 新语句 SELECT 见 A 参数相同，返回原回执，不扣款 | 9000/6000，一条 A |

T1 若先回滚，T2 的插入可以成为成功插入者并完成转账；两份 APPLIED 不会同时提交。若 T2 amount=999，必须拒绝，不应把原 A 的成功冒充本次请求成功。再从 101→202 转 1000，但 ID=B，则新成功记录与余额 8000/7000 一同提交。若在 Serializable 或 Repeatable Read 遇到 40001，回滚重试整个事务并使用同 ID。不要把 ON CONFLICT 的唯一索引冲突判定与当前语句可见性混为一谈：Read Committed 下 DO NOTHING 可能因为该语句快照不可见的并发提交而不插入，下一条独立 SELECT 才读取它。

### 6.3 故障点、恢复依据与事务结果未知

| 故障点（初始 10000/5000） | 数据库可恢复结果 | 决策 |
|---|---|---|
| BEGIN 前失败 | 无 A，10000/5000 | 同 A 可重做 |
| INSERT A 后失败 | 未提交，回滚后无 A | 重试完整业务，不提交 APPLIED 空壳 |
| 扣源至 9000 后异常、未加目标 | 回滚后仍 10000/5000，无 A | 绝不能只补加目标 |
| COMMIT 明确被拒绝（例如已确认约束失败） | 本次无已提交效果 | 按错误分类重试或拒绝 |
| 数据库已经 COMMIT，客户端响应丢失 | 9000/6000，A 已提交 | 查询/按同一 A 幂等仲裁，不能换 ID |
| 提交请求发出后连接断开，服务端结果未明 | 两种状态都可能 | 不是确认失败；持久记录处理中，再查权威库或使用同 A |

不要将从可能滞后的异步只读副本查询不到 A 当作未提交的证明；真正的业务恢复还取决于故障切换后的权威记录、复制确认与 RPO。应用应暴露可查证的处理中状态而非承诺失败。正常数据库崩溃恢复会撤销未提交效果、恢复满足持久条件的提交，不能据此推导跨区零丢失。

### 6.4 乐观实现的条件与局限

改用普通 SELECT 获取两账户 version=0、初始余额，算出有效金额后，同一事务执行两次条件更新，每个 WHERE 再增加 version=:read_version，按一致的账户顺序执行。如果另一个事务先更新了 202 并提交为 v1，我们对 101 的更新暂时成功（v1），第二次更新零行或发生序列化失败必须回滚整个事务，101 仍 v0。不能保留部分成功再补第二条，也不能只改期望版本重放先前计算。重读后需验证新余额、权限、状态；每个成功写入口遵守版本协议。

乐观版本在读后较长的计算期间不占用行锁，但 UPDATE 仍取得相应写协调。高热点下反复两条更新与回滚浪费计算；确定两行且判断短，悲观锁较易推导。单行条件增减则常不需先 SELECT。依据业务的允许冲突次数、超时/阻塞预算、重算成本与独立键分布做压测；两种方案均应比较最终成功吞吐、p95/p99 延迟及冲突/回滚比例。

### 6.5 实际实验：唯一键、并发重复、扣款后回滚

以下 Python 标准库 SQLite 实验将同租户同币种前提固定为仅两账户，用 BEGIN IMMEDIATE 获取 SQLite 的写事务权限（SQLite 串行化写者，不是 PostgreSQL 行锁），不演示 PostgreSQL 的 FOR UPDATE、快照或复制。双线程、独立连接、Barrier 同时发起同 ID；之后分别测试相同 ID 再请求（模拟调用方未拿回原回执）、不同参数、扣后注入、余额不足、目标缺失和不同 ID。

~~~python
import sqlite3, tempfile, pathlib
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier

with tempfile.TemporaryDirectory() as d:
    p = pathlib.Path(d) / 'transfer.db'
    def connect():
        return sqlite3.connect(p, isolation_level=None, timeout=5)
    setup = connect()
    setup.executescript("""
      CREATE TABLE account(id INTEGER PRIMARY KEY,
          balance INTEGER NOT NULL CHECK(balance >= 0));
      CREATE TABLE operation(id TEXT PRIMARY KEY, src INTEGER, dst INTEGER,
          amount INTEGER CHECK(amount > 0), CHECK(src <> dst));
      INSERT INTO account VALUES (101,10000),(202,5000);
    """)
    setup.close()

    def apply(op, src, dst, amount, fail=False):
        assert src != dst and amount > 0
        c = connect()
        try:
            c.execute("BEGIN IMMEDIATE")
            n = c.execute("INSERT INTO operation VALUES (?,?,?,?) "
                          "ON CONFLICT(id) DO NOTHING",
                          (op, src, dst, amount)).rowcount
            if n == 0:
                old = c.execute("SELECT src,dst,amount FROM operation WHERE id=?",
                                (op,)).fetchone()
                if old != (src, dst, amount):
                    raise ValueError("id reused for different operation")
                c.commit()
                return "duplicate"
            n = c.execute("UPDATE account SET balance=balance-? "
                          "WHERE id=? AND balance>=?",
                          (amount, src, amount)).rowcount
            if n != 1:
                raise ValueError("missing account or insufficient balance")
            if fail:
                raise RuntimeError("injected after debit")
            n = c.execute("UPDATE account SET balance=balance+? "
                          "WHERE id=? AND balance<=?",
                          (amount, dst, 2**63-1-amount)).rowcount
            if n != 1:
                raise ValueError("missing account or overflow")
            c.commit()
            return "applied"
        except Exception:
            c.rollback()
            raise
        finally:
            c.close()

    barrier = Barrier(2, timeout=5)
    def race():
        barrier.wait()
        return apply("A", 101, 202, 1000)
    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(race) for _ in range(2)]
        assert sorted(f.result() for f in futures) == ["applied", "duplicate"]

    assert apply("A", 101, 202, 1000) == "duplicate"
    for args, exc in [
        (("A",101,202,999), ValueError),
        (("FAIL",101,202,1000,True), RuntimeError),
        (("LOW",101,202,99999), ValueError),
        (("ABSENT",101,303,1000), ValueError),
    ]:
        try:
            apply(*args)
        except exc:
            pass
        else:
            raise AssertionError(args)
    check = connect()
    assert check.execute("SELECT * FROM account ORDER BY id").fetchall() == [
        (101,9000),(202,6000)]
    assert check.execute("SELECT id FROM operation").fetchall() == [("A",)]
    assert apply("B", 101, 202, 1000) == "applied"
    balances = check.execute("SELECT * FROM account ORDER BY id").fetchall()
    ids = check.execute("SELECT id FROM operation ORDER BY id").fetchall()
    assert balances == [(101,8000),(202,7000)]
    assert ids == [("A",),("B",)]
    check.close()
    print(sqlite3.sqlite_version, "concurrent duplicate, rollback, mismatch OK",
          balances, ids)
~~~

实际输出（SQLite 3.55.0）：

~~~text
3.55.0 concurrent duplicate, rollback, mismatch OK [(101, 8000), (202, 7000)] [('A',), ('B',)]
~~~

中间断言证明 A 后余额只变一次（9000/6000）、失败操作没有留下记录，B 才让总金额再移动 1000；不是 PostgreSQL 并发、SQLSTATE 或崩溃恢复保证的实测。

## 七、库存、文档与高价值序列操作：从业务等待到短事务

### 7.1 文档编辑：区分用户等待与物理锁

编辑者从文档 v5 读到正文 X，用 10 分钟准备改为 X'。这段时间不能持数据库事务；他编辑时 B 提交正文 Y/v6。当 A 点击保存，条件 UPDATE ... WHERE version=5 影响零行；若用户确认基于 Y 的 Y'，以 v6 执行得到 v7。审批可能还依赖签字、附件和金额，这些关联数据应进入同一版本协议或其他同步机制。三方合并参考 4.2；变更有语义冲突时显示差异并要求确认。读期间普通 MVCC 快照即可；实时协同编辑需要操作合并等另一协议，version 不自动提供。

### 7.2 单行扣减与库存预留的状态机

设 stock(tenant_id bigint, sku text, available bigint NOT NULL CHECK(available>=0), owner_epoch bigint NOT NULL)，主键 (tenant_id,sku)，租户7的 S1 的 available=5，两个请求分别要 4 和 3。owner_epoch 在采用队列所有权时使用；先假定不存在所有权切换。无需先 SELECT 后按旧值写回：

~~~sql
UPDATE stock SET available = available - :qty
WHERE tenant_id = :tenant AND sku = :sku
  AND :qty > 0 AND available >= :qty;
~~~

在 PG Read Committed 下，若先 4 成功并提交，库存变 1；等待中的 3 在最新行重新判断 available>=3 为假，零行，绝不能认为已扣。若先 3 提交，库存变 2，4 失败。未承诺哪个先取得锁。若改为先读 5，再分别写入绝对值 1、2 而不比较版本，后一覆盖前者，可能两单都承诺有货，总销量 7 > 5。CHECK(available>=0) 也拦不住后一方案，因为两个绝对值皆非负。

若客户需等待付款，数据库锁不应持续几十分钟。对库存引入 reservation(tenant_id,id,sku,qty,state,expires_at)；主键 (tenant_id,id)，qty>0，state 限 HELD/CONFIRMED/EXPIRED。HELD 表示已从可售库存扣除但尚未售出。设初始可售 5，R1 预留 2，创建 reservation 的唯一键仲裁和条件扣减在同一事务；失败回滚两项，同 ID 参数相同返回已有状态而不二次扣减，不同参数拒绝。成功后 available=3、R1=HELD。以下是到期后的状态转换的关键 SQL（字段均来自已授权、已验证的请求或持久记录）：

~~~sql
-- 付款确认：业务政策是过期时刻之前才能确认，
-- :now 为服务统一定义的判断时刻；检查操作时间与支付查证结果。
UPDATE reservation SET state = 'CONFIRMED'
WHERE tenant_id=:tenant AND id=:rid AND state='HELD'
  AND expires_at > :now
RETURNING sku,qty;

-- 到期处理：在同一事务中进行以下两步
UPDATE reservation SET state = 'EXPIRED'
WHERE tenant_id=:tenant AND id=:rid AND state='HELD'
  AND expires_at <= :now
RETURNING sku,qty;

-- 仅上一 UPDATE 返回一行时执行；sku/qty 取返回行，不取客户端数据
UPDATE stock SET available = available + :returned_qty
WHERE tenant_id=:tenant AND sku=:returned_sku;
-- 影响行数必须为 1，失败回滚两步。
~~~

关键是两种迁移的状态前提都为 HELD，且一次终态变更与库存释放一起提交。以下是假设确认者在期限前、到期者在期限后尝试，各自时间判定满足条件，在竞争同一行时的两种结果：

| 已提交迁移次序 | 后一迁移 | 最后状态 | 可售库存 |
|---|---|---|---|
| 确认先提交 | 到期 UPDATE 零行 | CONFIRMED | 3（已售 2） |
| 到期先提交 | 确认 UPDATE 零行 | EXPIRED | 5（取消预留） |
| 重复到期投递 | 第二次零行，不增加库存 | EXPIRED | 5（不是 7） |

必须明确到期与确认的业务生效时间：这里条件取统一的判断时刻，若要求“实际成功提交时刻必须尚未到期”，单纯 UPDATE 的 time 条件不足，可能发生等待后迟交；需重新设计边界。需要跨时点核对的付款结果由状态机/对账处理；不要仅凭收到晚回调从 EXPIRED 改为 CONFIRMED，可能已卖给别人。跨多个 SKU 与建订单要审查同一事务或跨服务补偿；单行正确性不意味着整单都正确。

实际运行的 SQLite 状态迁移实验（固定 S1 与预留数量，顺序模拟不同获胜次序，不验证期限时钟、并发锁和支付集成；生产 SQL 增加上述到期条件）：

~~~python
import sqlite3
c = sqlite3.connect(':memory:', isolation_level=None)
c.executescript("""
CREATE TABLE stock(sku TEXT PRIMARY KEY, available INTEGER CHECK(available>=0));
CREATE TABLE reservation(id TEXT PRIMARY KEY, sku TEXT, qty INTEGER CHECK(qty>0),
    state TEXT CHECK(state IN ('HELD','CONFIRMED','EXPIRED')));
INSERT INTO stock VALUES ('S1',5);
""")
def reserve(rid, qty):
    c.execute("BEGIN")
    try:
        n = c.execute("INSERT INTO reservation VALUES (?,'S1',?,'HELD') "
                      "ON CONFLICT(id) DO NOTHING",(rid,qty)).rowcount
        if n == 0:
            assert c.execute("SELECT qty FROM reservation WHERE id=?",
                             (rid,)).fetchone() == (qty,)
            c.commit()
            return False
        assert c.execute("UPDATE stock SET available=available-? "
                         "WHERE sku='S1' AND available>=?",(qty,qty)).rowcount == 1
        c.commit()
        return True
    except Exception:
        c.rollback()
        raise

def transition(rid, new):
    assert new in ('EXPIRED','CONFIRMED')
    c.execute("BEGIN")
    try:
        row = c.execute("UPDATE reservation SET state=? WHERE id=? AND state='HELD' "
                        "RETURNING sku,qty",(new,rid)).fetchone()
        if row and new == 'EXPIRED':
            sku,qty = row
            assert c.execute("UPDATE stock SET available=available+? WHERE sku=?",
                             (qty,sku)).rowcount == 1
        c.commit()
        return bool(row)
    except Exception:
        c.rollback()
        raise

assert reserve('R1',2) and not reserve('R1',2)
assert transition('R1','EXPIRED')
assert not transition('R1','EXPIRED') and not transition('R1','CONFIRMED')
assert c.execute("SELECT available FROM stock").fetchone()==(5,)
assert reserve('R2',2) and transition('R2','CONFIRMED')
assert not transition('R2','EXPIRED')
assert c.execute("SELECT available FROM stock").fetchone()==(3,)
print(sqlite3.sqlite_version, 'expire-first=5, confirm-first=3; duplicate no-op')
c.close()
~~~

实际输出：`3.55.0 expire-first=5, confirm-first=3; duplicate no-op`。

### 7.3 极热 SKU 的所有权、fencing 与迟到写

即使库存用原子条件更新，同一 SKU 仍竞争一个存储写点。在请求极多且需要受控排队时，可令同一 SKU 消息落到同一分区的一个处理者，减少应用同时重算与限速压力。入队不是已扣库存；回执区分等待、成功、无货。消费者可能重启、重复或重平衡，必须保留操作 ID，并有可由持久化资源验证的所有权 epoch（代次）。

例：数据库库存协调行 epoch=1，worker A 获得租约但暂停；新 worker B 接管，把 epoch 在数据库中原子增加到 2 后才服务。库存初始100，B 持 token=2 扣10，变90。A 恢复并试图用 token=1 扣20：

~~~sql
UPDATE stock SET available = available - :qty
WHERE tenant_id=:tenant AND sku=:sku AND owner_epoch=:token
  AND :qty>0 AND available>=:qty;
~~~

A 返回零行，库存仍90。没有 epoch 条件，即使外部租约系统认为 A 已超时，A 的迟到 SQL 仍可执行，库存成70。fencing 是下游资源拒绝旧代次，不是仅检查 JVM 当前时间；接管必须安全地分配单调代次、原子记录，并让所有受保护写入口校验。相同 epoch 的重复业务消息仍需独立幂等键。分区方案增加队列延迟、积压与接管协议，若普通事务足以满足成功吞吐，先不增加这种复杂度。

### 7.4 唯一编号、短悲观协调与连续序列

普通序列（sequence）优化的是并发取唯一值。PostgreSQL 17 中 nextval 的分配不因事务回滚而撤回：

~~~sql
CREATE SEQUENCE receipt_seq START 101;
-- T1
BEGIN;
SELECT nextval('receipt_seq'); -- 101
ROLLBACK;
-- T2
SELECT nextval('receipt_seq'); -- 102
~~~

假设无其他调用、cache/default 等无额外消耗，101 仍形成空洞。冲突插入或故障也可能留下缺口，序列分配次序不等于提交次序。若需求只是技术唯一 ID，接受空洞；若需要同一业务范围内每个已提交凭证连续编号，则可维护 counter(tenant_id, next_no) 的稳定行。例如 next_no=101，事务执行 UPDATE counter SET next_no=next_no+1 WHERE tenant_id=7 RETURNING next_no-1（返回101），同事务插入唯一凭证；失败回滚 next_no=101，下一事务仍可用101。若前者成功，后者获得102。此设计强制按该租户编号串行，需要短事务、独立范围、唯一约束；只有严格事务覆盖所有编号和记录，且定义删除/作废为可审计保留时，才可保证已提交记录无内部缺口。先向外部披露101再回滚并重新分配可能违反业务承诺，外部发布在提交后进行，仍需可靠恢复。不能仅将 SQL 序列设置为 CACHE 1 就宣称无缺。

同样的稳定协调行可发放一份唯一名额：先锁名额记录检查 UNUSED，更新 USED；第二个请求取得锁后发现 USED 返回业务拒绝。短而高价值、冲突率高的判定可用这种悲观协调，但别把全租户所有不相关事务都锁在一个全局计数器上。

## 八、跨系统边界：可靠发布、补偿与对账

### 8.1 Outbox：先让业务效果与发布意图同生共死

假设订单 O1 在本地 DB 由 DRAFT 变为 ACCEPTED（待支付），事件 E1=OrderAccepted。直接写 DB 再发消息，二者之间崩溃，订单存在但订阅者永远不知；先发消息再写 DB，后者回滚时订阅者已看到假事件。假定 orders 使用第四节简化结构，outbox(event_id text PRIMARY KEY, aggregate_id bigint, event_type text, payload jsonb, sent boolean NOT NULL)。事务内写两张表：

~~~sql
BEGIN;
UPDATE orders SET status='ACCEPTED', version=version+1
WHERE id=101 AND status='DRAFT' AND version=8;
-- 应用确认恰好一行；失败回滚，不插入事件。
INSERT INTO outbox(event_id, aggregate_id, event_type, payload, sent)
VALUES ('E1',101,'OrderAccepted','{"orderId":101}',false);
COMMIT;
~~~

这里 outbox.event_id 为稳定唯一键；转发器从已提交 outbox 中取 sent=false 的事件并发送，收到 broker 确认后标记 sent=true（更新是另一个本地事务）。

| 崩溃点 | orders / outbox | broker | 恢复 |
|---|---|---|---|
| 本地 COMMIT 前 | 两者均无已提交变更 | 无 E1 | 整事务重做 |
| COMMIT 后、发送前 | ACCEPTED、E1 false | 无 E1 | 转发器补发 |
| broker 收到 E1、sent 尚未提交 | ACCEPTED、E1 false | 有 E1 | 重发 E1，可能重复 |
| sent=true 提交后 | ACCEPTED、E1 true | 已确认 E1 | 按发布协议结束 |

消费者在自己的本地事务中 INSERT processed(consumer_id,event_id)（唯一键）并检查是否新插入，只在新插入时变更本地业务，二者同事务提交；然后确认 broker 消息。若消费者事务提交后 ACK 丢失，再收到 E1，去重键使效果不重复；若本地事务失败，去重记录也回滚，重投能重做。只在内存缓存去重或先单独提交 processed 再做业务都会产生失效窗口。调用外部支付不在此事务内，即使去重表成功也不能证明支付恰好一次。afterCommit 回调不是持久 outbox：提交后回调执行前进程可消失。更多发布协议与 CDC 见 [Transactional Outbox、CDC 与可靠事件发布](../../05-微服务架构/03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。

### 8.2 Saga（长事务分步协调）：失败是可恢复的业务状态

假设 O1 需预留 R1=2 件、支付 P1=1000 分、再安排发货。数据库只能原子提交每个服务的本地状态，不能用 JDBC rollback 撤销外部已经收款/发货。建立持久流程状态及每步操作 ID：

| 状态 | 输入与动作 | 后续合法状态 |
|---|---|---|
| NEW | R1 预留成功 | RESERVED |
| RESERVED | 记录支付操作 P1 并发出请求 | PENDING_PAYMENT |
| PENDING_PAYMENT | 权威支付返回 P1 成功，确认 R1 | CONFIRMED（前提预留仍可确认） |
| PENDING_PAYMENT | P1 明确失败，释放 R1 | CANCELLED |
| PENDING_PAYMENT | 超时，无确定答案 | 继续 PENDING_PAYMENT / 待查证 |
| PENDING_PAYMENT | P1 成功但 R1 已 EXPIRED | 待补偿，如使用独立退款 ID；不能盲目复售 |
| CONFIRMED | 发货已提交 | SHIPPED；后续可能需退货而不是删除记录 |

支付请求超时后不可自动认定未扣款并更换 P2 再扣，查权威支付记录或用 P1 幂等恢复；若库存保留有硬截止，到期后可能要退款而非发货。补偿也是新动作，可能重试或失败；例如 refund:P1 必须有稳定操作 ID，退款未知时保留 REFUND_PENDING 下次查询。只允许 CONFIRMED 状态产生发货，拒绝旧支付回调把已经进入退款流程的订单改回成功。补偿不消除已对外可见状态或已发生费用、时间；不可逆步骤要把风险显式表达为可人工处理的业务状态，而非虚假“全局回滚”。进一步见 [Saga 编排、事件协同与补偿事务](../../05-微服务架构/03-分布式数据一致性/02-Saga编排、事件协同与补偿事务.md)。

### 8.3 Reconciliation（对账）：从漂移状态收敛到事实

一次定时对账扫描超过处理时限的支付 P1，按商户/币种/金额/支付操作 ID 匹配支付机构的权威流水。例如本地 P1=PENDING_PAYMENT, amount=1000 CNY分，外部已成功同金额。这不是重新扣款的信号；应在授权范围内用条件状态迁移更新本地，再检查预留是否仍 HELD（否则进入补偿）。如果外部返回金额 900 或币种不同，是差异，应告警和人工查证，不能自动把本地金额改成外部值，也不能仅凭未认证回调认定成功。若外部暂未查到且存在最终一致查询延迟，记录查证时间与下一次查询，不把“暂未看到”当确凿失败。

对账记录差异分类、账期/查询水位、下次重试及修复审计；设置可自动修复的边界，自动退款/补扣需独立授权和幂等。对重复消息，处理端去重；对遗漏事件，outbox 补发；对未知支付结果，按外部权威记录查证；对不可逆错误，补偿与人工。各机制覆盖不同故障，不相互替代。见 [幂等键、去重表与一致性校验](../../05-微服务架构/03-分布式数据一致性/05-幂等键、去重表与一致性校验.md)。

## 九、工程验证与排障：先找实际未完成的状态

### 9.1 已执行实验与未执行的数据库集成验证

本次在独立安全环境执行 Python 3.12.16 标准库的 SQLite 3.55.0 实验；全部断言通过，使用内存或自动删除临时数据库。SQLite 不是 PostgreSQL/JPA/Spring，不能据此声称验证了 PG 行级锁、SSI、WAL 持久化、Java 代理或生产并发吞吐。

| 正文位置 | 实际输入与断言结果 |
|---|---|
| 1.6 | 两余额 100/50，全回滚原值；保存点撤销 CHECK 失败，最终 115/50；延期 FK 缺父记录的提交失败并回滚，仅保留合法 child |
| 4.4 | 两独立连接均读到版本8，依次 CAS 为 1、0 行，最终 CANCELLED/9 |
| 6.5 | 两线程同 ID A 仅一笔效果，9000/6000；重复 A、不同参数、扣后注入、余额不足、目标缺失；B 再执行则 8000/7000，仅 A、B 两条 |
| 7.2 | 状态迁移先 EXPIRED → 5、先 CONFIRMED → 3，重复请求不二次释放 |

1.6 实际输出：`3.55.0 rollback, savepoint, deferred FK OK [(115,), (50,)]`。其他实际输出在各实验后。另外使用 OpenJDK 21.0.13.1 源文件启动模式，将 2.1 的原 JDBC 方法与临时 Java 动态代理桩（DataSource/Connection/PreparedStatement 接口）一起编译运行，检查三条方法调用路径。该桩本身不连接数据库：模拟两句影响行数1、第二句零行、commit 抛 SQLException 三种返回。实际断言输出如下：

~~~text
ok: [auto=false, debit, credit, commit, close]
zero: [auto=false, debit, credit, rollback, close]
commitError: [auto=false, debit, credit, commit, rollback, close]
~~~

这只验证 Java 分支、异常传播与清理调用顺序；commitError 后调用 rollback 不等于真实服务端未提交。无 PG/MySQL 服务、PG JDBC 驱动与 Spring/JPA 集成依赖；PG SQL 和 Spring/JPA 片段依据官方规范静态核对，未进行实际集成运行。异常码、PG 行锁等待、主机崩溃、同步复制、网络 ACK 丢失、外部支付/补偿均未进行真实故障注入。

可在自己独立 PG17 实验实例验证第5节的两个会话（先完成 6.1 初始化，使用专用测试库，切勿在生产直接执行）：

| 会话 A | 会话 B | 期望而非本次实测 |
|---|---|---|
| BEGIN; SELECT ... id=101 FOR UPDATE; | BEGIN; SET LOCAL lock_timeout='200ms'; SELECT ... id=101 FOR UPDATE; | B 等待至预算报 55P03；回滚 B |
| UPDATE ... SET balance_minor=9000 ...; COMMIT; | B 新事务 SELECT ... FOR UPDATE; | B 得到 9000（注意此处只演示锁，与转账测试分开，重置数据） |
| A 锁101，B 锁202；A 再尝试锁202 | B 再尝试锁101（不设过短锁超时，独立会话交错） | 等待环；一事务报40P01，回滚它，另一可继续，结束两个事务 |
| A、B 均先请求101，再请求202 | 等 A 释放后再由 B 读 | 消除这一对账户反向顺序的环；不能证明所有系统无死锁 |

上述结果依赖 T1/T2 都操作实际存在的同一租户账户、使用默认 RC，未被其他会话打扰。还需对 JDBC commit 发送及回执两个位置分别注入网络故障，用权威主库与 opId 查明哪一状态；不要用简单抛异常模拟出一个声称来自真实 PG 的结果。Outbox/Saga 测试应在发布/ACK 前后分别停止进程、模拟重复回调及补偿未知，并检查持久业务状态，而非只测 HTTP 200。

### 9.2 从锁等待、冲突率到根因

设 p95 请求从 50ms 升至 800ms，应用发现连接取得等待和数据库 Lock 等待同时升高。不要先扩池；先确认谁占连接、谁在等待。PG17 只读诊断语句（授权监控角色、按需短频采样，未在 PG 实跑）：

~~~sql
SELECT pid, state, now() - xact_start AS tx_age,
       wait_event_type, wait_event, pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname=current_database() AND xact_start IS NOT NULL
ORDER BY xact_start;
~~~

示例为假设输出而非生产实测：

| pid | state | tx_age | wait_event_type | blockers |
|---|---|---|---|---|
| 401 | idle in transaction | 30s | Client | {} |
| 402 | active | 6s | Lock | {401} |
| 403 | active | 3s | Lock | {401,402} |

401 可能已取得锁却等待应用的下一条语句（例如事务里远程请求迟迟未返回）；402、403 等待。pg_blocking_pids 同时可能报告正在等待队列前方的阻挡者，不能仅凭 403 列表断言两个 PID 都持实体行锁。关联请求 trace/opId 定位 401 的事务时序，缩短锁内操作，设置适当 timeout，并检查最终事务结果。不能盲目杀会话或自动重试已提交但未回执的业务。若锁等待很少但版本冲突率从 1% 到 35%，检查是否同键热点、用户编辑持久周期、重复请求，或把不必要字段写入同一版本；零版本冲突也可能是 bulk/native SQL 没维护 version。

建议分开量化：事务时长/连接借用等待、锁等待/死锁、40001/40P01/版本谓词零行的业务分类、重试成功/放弃次数、提交未知状态停留时间、Outbox 最老未发年龄、重复投递与去重命中、Saga 状态停留时长、对账差异。例：每秒100个请求、平均持连接200ms，稳定情况下平均占用约20条连接（Little's Law，L=λW）；若同样吞吐但因锁等待持连接1s，则约100条（假设稳态，不是容量压测）。增加池可能把更多等待搬到数据库，不能加速同一热点行的串行段。日志使用业务操作 ID关联实例/步骤，避免把高基数 id 当指标标签或输出敏感内容。

## 十、面试练习：每组从事实追问到工程选择

以下均为本章面试练习，不是任何公司真题。

### 10.1 基础与事务边界：@Transactional 能保证订单、扣款、发消息一起成功吗？

**回答：** 先确认参与的资源与实际物理事务。如果同库订单、余额与 outbox 通过同一连接/事务管理器提交，约束失败时三者都回滚；普通 HTTP 支付和 Kafka 不自动加入该本地事务。把本地发布意图与订单同事务提交，跨服务分为可核对的持久状态、幂等业务操作与补偿。

- 追问一：两个 Repository 在同一 Java 方法，为什么也可能只提交一个？如果各自获取不同 auto-commit 连接，每条语句是独立事务，注解若未被代理拦截或未参加同一个事务管理器，不能凭方法边界推导数据库原子。
- 追问二：目标方法返回后还可能失败？代理在目标返回后实际 commit，可能遇到延迟 FK、乐观冲突或网络异常；flush 成功、目标返回与持久提交不同。
- 追问三：自调用的 REQUIRES_NEW 审计能逃离外层回滚吗？常见代理模式不能，因为 this.audit 没过代理；另 Bean 经代理则可独立提交，但记录的是“尝试”还是“成功”必须真实。

### 10.2 API 和状态推演：版本8读两次，再执行两个 UPDATE，会出现10吗？

**回答：** 初始 DRAFT/8，在 RC 下 T1、T2 都要求 version=8。T1 先写后提交 CANCELLED/9，T2 重判 WHERE 返回零行。因此这两次同一预期值的更新不会直接产生 v10。若 T1 回滚，T2 可单独成功 v9。若 T2 重新读取并发现业务状态允许另一合法变更，才可基于 v9 执行得到 v10；取消的第二次通常不需再更改。PG RR 下可能为序列化失败。

- 追问一：@Version 能自动拦住携 v8 的 DTO 吗？不一定。若新事务 find 得 v9 并盲目 setter，ORM检查 v9，可覆盖用户未知的新值；应用先检验客户端预期版本，再修改托管对象。
- 追问二：为什么不能仅比较状态 DRAFT？ABA DRAFT/8→REVIEW/9→DRAFT/10 不会被状态条件发现。同样要确保 bulk/native SQL 维护版本。
- 追问三：两字段各自无冲突就三方合并？仅字段及领域规则真正独立时可以；币种与价格即使字段不同也语义关联，须要求重新确认。

### 10.3 并发机制和失败：锁住行读后提交，再开事务修改安全么？

**回答：** 不安全。锁已经释放，在两事务之间其他写可改变余额。读判断写必须在同一受控短事务完成，或借助版本/原子条件 WHERE。锁不阻止 PG 普通快照读，锁未命中的不存在行也不防未来插入。

- 追问一：T1 持101等202、T2 持202等101怎么办？等待环，PG 中止一个（40P01），整个事务回滚后重试；统一先小后大消除这一对环，而不是统一先付款。
- 追问二：SKIP LOCKED 可替代转账等锁吗？它允许跳过目标，队列领取可以接受“本批少几条”，转账不能缺账户；NOWAIT/lock_timeout 可控制失败，在明确未提交时有界重试。
- 追问三：写多就选悲观？数量不是决定性属性。高冲突且临界区短可用悲观减少无效计算；每个请求前置长时间等待或独立键多，优先把等待移出事务、选择版本或单行条件写。量化实际成功率、重算、持锁和尾延迟。

### 10.4 持久化与未知结果：COMMIT 请求后断网，是否能用新 ID 重试？

**回答：** 不能。A 的余额可能是10000/5000，也可能已9000/6000；网络异常不能判定何者。使用 A 查权威库，或同 ID 在唯一约束下恢复。如果原提交成功返回原回执；若回滚，新事务可重新验证并执行。换 ID B 会使已成功的业务再执行一次。

- 追问一：COMMIT ACK 到达后主机断电能不能丢？PG 默认正常 fsync 与同步提交、可靠本地存储的承诺下，WAL commit record 应已持久，恢复可重放数据页。但同步提交关闭或异步备库尚未收到提交就切换，可能丢已 ACK 的业务。
- 追问二：所有 ACK 都等第二台机器落盘吗？仅设 synchronous_commit=on 不代表已配置同步副本；检查 synchronous_standby_names 和实际参与确认的节点。remote_write 与远端持久刷盘不同，remote_apply 还要等重放。
- 追问三：幂等表能解决异步灾备数据丢失吗？它与余额同事务、可一起丢；因此必须满足业务 RPO 并对仍有外部效果的操作进行查证/对账，不能拿幂等键代替持久性。

### 10.5 应用选型：库存等支付 10 分钟，怎么避免重复释放与迟到调用？

**回答：** available=5、预留2，在一事务唯一登记 R1=HELD 且扣到3，确认和到期都以 HELD 为条件。确认赢则仍3/CONFIRMED；到期赢则5/EXPIRED，第二次释放零行。数据库锁只覆盖短迁移，不覆盖10分钟。若已 EXPIRED 却晚到支付成功，要查 P1 并按策略退款或重新申请库存，不能直接确认旧 R1。

- 追问一：队列加单 worker 就不用数据库校验？可能有旧 worker 在租约过期后恢复；新 epoch=2 的写成功后，持 token=1 的写必须在资源上因条件失败而拒绝。相同合法 epoch 的消息仍需业务去重。
- 追问二：Outbox 发布确认后崩溃，消费者会执行两次吗？事件可再投递；消费者将去重键与本地效果同事务，重复 E1 不重做。外部 P1 扣款不受本地事务覆盖，要支付幂等/查证。
- 追问三：Saga 补偿成功算历史不存在？不算。中间可见、已经发货有退货成本，退款可能未知；终态与过程都需可追溯。

## 十一、扫雷自测（含答案和推理）

建议先遮住答案自行推演，再对照正文。

1. **acid_account 100/50，扣30成功但加30之前异常，ROLLBACK 后分别多少？** 100/50。扣款的 UPDATE 成功并非提交；同事务撤销全部，补加30反而破坏总额。
2. **外层把账户1从100加到110，保存点后非法修改失败，回滚到保存点再加5，最终外层 ROLLBACK？** 100/50。保存点回滚只撤销其后的部分，外层回滚仍撤销110与115。若外层 COMMIT 才是115/50。
3. **延期 FK 插入时无父记录，flush 成功意味着能返回业务成功吗？** 否，若提交时仍缺父记录，延迟约束拒绝提交；JPA 的 flush 与事务确认不等同。
4. **JDBC setAutoCommit(false) 后 UPDATE，再 setAutoCommit(true) 是回滚吗？** 不是，活动事务切换 autoCommit 模式会提交。必须显式处理 rollback 并清理/淘汰问题连接。
5. **Spring 默认 REQUIRED 内层标 rollback-only，外层 catch 并返回，能保证成功吗？** 不能，共用物理事务已经不能提交，外层可能收到 UnexpectedRollbackException。支持保存点的 NESTED 与独立 REQUIRES_NEW 的失败边界不同。
6. **同租户的 v8 UPDATE 零行是否一定版本冲突？** 否，还可能不存在、状态前提不满足；如果租户约束不匹配同样零行。先确保权限，再分类当前状态。命中版本不等于授权。
7. **有 @Version 的订单批量 JPQL 修改 note 但不维护版本，旧页面为何还能保存？** 旧预期版本仍匹配，绕过了普通实体写入的版本协议；显式维护比较/递增或统一托管路径，并清理可能过期的 context。
8. **A 在 autocommit 下 SELECT FOR UPDATE，B 随后更新，A 读旧余额后再 UPDATE，先前锁能保护 A 吗？** 不能。单语句事务结束已经释放锁；重新判断或引入版本条件。
9. **医生1、2 的版本独立，两事务都读 count=2 并只改自己；RR 下各自版本都匹配，能否 count=0？** 能。不同写集不冲突，跨行不变量未被一个共同协调点保护；用 RC 父行锁后重读，或 Serializable 重试。
10. **A 执行成功 9000/6000 但响应丢失，同 A 同参数重复与新 B 分别怎样？** 旧 A 无第二笔；B 为新合法请求时余额8000/7000。A 不同参数应拒绝；若先前 A 未提交，同 A 可以重新验证和执行。
11. **R1 到期释放到5，晚到两条释放与一次确认，最后库存？** 状态 EXPIRED，三次都不能从 HELD 迁移，库存仍5。晚到支付需要独立恢复，不等于允许旧确认。
12. **PG nextval 得101后回滚，下一个调用一定能重新获得101吗？** 不会因为回滚自动回收。在无其他调用等本例条件下是102。连续凭证需要事务计数器及外部发布规则。
13. **Outbox 与消费端去重能保证远程支付恰好一次吗？** 不能。远端支付不在消费者的本地事务之内，外部可能已完成但本地未记录；稳定外部键、查询、补偿/对账是额外的恢复协议。
14. **允许同步副本晚5秒并在主机损坏时直接切换，是否可承诺每个 ACK 零丢失？** 不能；备用的 commit record 可能缺失。明确同步策略、故障范围及可接受 RPO；不能把本地 durable 与任意灾难的零丢失混淆。

## 十二、速记、版本边界与可选核验来源

- ACID：同一物理事务全提交/全回滚；规则需显式表达；隔离限制可见性与并发异常；持久性在配置及故障模型内成立。
- 生命周期：读改 → flush/SQL → COMMIT → ACK；commit 不确定时按业务 ID 查证而非换 ID。
- 乐观：比较预期版本与状态、授权仍要单独检查、所有受保护写入口维护版本、零行分类；悲观：锁内短读改、统一锁顺序、预算明确；单行不变量常只需条件 UPDATE。
- 事务之外：预留表达业务等待，epoch 拒绝迟到资源写，outbox 表达持久发布意图，补偿与对账解决外部事实漂移。
- 已执行实验见第九节；PG、Spring/JPA 及跨资源示例是版本文档核验后的教学推演；JDBC Java 方法另有代理桩测试，均不是 PG/Java 框架真实集成测试记录或生产测量。

一手资料供可选追溯，正文已给出所需机制及示例。版本以 PG17、Java SE21、Spring Framework 6.2、Jakarta Persistence 3.2 为基线。

- [PG17 事务教程](https://www.postgresql.org/docs/17/tutorial-transactions.html)、[约束](https://www.postgresql.org/docs/17/ddl-constraints.html)、[SET CONSTRAINTS](https://www.postgresql.org/docs/17/sql-set-constraints.html)、[ROLLBACK TO SAVEPOINT](https://www.postgresql.org/docs/17/sql-rollback-to.html)：原子性、保存点、延迟检查。
- [PG17 WAL](https://www.postgresql.org/docs/17/wal-intro.html)、[WAL configuration](https://www.postgresql.org/docs/17/runtime-config-wal.html)、[异步提交](https://www.postgresql.org/docs/17/wal-async-commit.html)：持久化承诺和复制确认边界。
- [PG17 Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html)、[Transaction Isolation](https://www.postgresql.org/docs/17/transaction-iso.html)、[SELECT](https://www.postgresql.org/docs/17/sql-select.html)、[INSERT](https://www.postgresql.org/docs/17/sql-insert.html)：锁与隔离、NOWAIT/SKIP LOCKED、唯一键冲突与可见性。
- [PG17 处理序列化失败](https://www.postgresql.org/docs/17/mvcc-serialization-failure-handling.html)、[序列函数](https://www.postgresql.org/docs/17/functions-sequence.html)、[客户端超时配置](https://www.postgresql.org/docs/17/runtime-config-client.html)、[监控统计](https://www.postgresql.org/docs/17/monitoring-stats.html)、[系统信息函数](https://www.postgresql.org/docs/17/functions-info.html)：重试、序列与阻塞诊断。
- [JDBC Connection（Java SE 21）](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html)：事务与连接契约。
- [Spring 6.2.x Transactional API](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/Transactional.html)、[EnableTransactionManagement](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/EnableTransactionManagement.html)、[Propagation](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/Propagation.html)、[事务传播参考](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)：代理、传播、回滚规则与资源。
- [Jakarta Persistence 3.2 规范](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2)：3.5 锁与版本、4.11 批量操作、实体生命周期/flush 契约；不能把某个提供方 SQL 当规范。
- [RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1)：If-Match 强比较及前置条件失败。
