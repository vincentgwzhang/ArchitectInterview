# 04. Spring Data JPA、事务传播与连接池

> 基线：Java 17+（实验采用 21），Spring Boot 3.5.0 BOM：Spring Framework 6.2.7、Spring Data JPA 3.5.0、Jakarta Persistence 3.1、Hibernate ORM 6.6.15.Final、HikariCP 6.3.0。数据库并发实例明确使用 PostgreSQL 16 语义；其他数据库/驱动不可直接套用。所有容量、数据和时序为教学假设，不是基准测试。本文从 Java 对象到数据库事务和连接解释执行链；数据库索引和锁实现另见[索引、执行计划、锁与隔离](../04-数据与持久化/02-索引、执行计划、锁、隔离级别与死锁.md)。

## 1. 先分清五个角色与业务边界

| 角色 | 主要对象/API | 负责什么、不负责什么 |
|---|---|---|
| Jakarta Persistence (JPA) | Entity、EntityManager、EntityManagerFactory、JPQL、@Version | 规定对象持久化契约；不规定每条 SQL 的生成时机和 JDBC 池算法 |
| Hibernate ORM | Session、SessionFactory、ActionQueue、SQL dialect | 实现 JPA、维护上下文、生成 SQL、绑定参数；优化是实现细节 |
| Spring Data JPA | JpaRepository<T,ID>、@Query、@Modifying、@EntityGraph | 根据 Repository 接口创建实现/代理；不是独立数据库，也不替代应用用例事务 |
| Spring Transaction | @Transactional、TransactionInterceptor、JpaTransactionManager、TransactionSynchronizationManager | 以调用边界创建或参与事务、绑定资源、提交/回滚；不是数据库锁管理器 |
| HikariCP / JDBC driver | DataSource、Connection、PreparedStatement、ResultSet | 前者分配及回收物理数据库连接，后者将 SQL/参数与事务协议送到数据库；不维护 Entity 的 dirty state |

贯穿案例：库存表初始为 id=42、available=10、version=0，库存变更记录初始为空。业务保证：(a) 库存不得为负；(b) 同一预留请求 R123 不能扣减两次；(c) 本次扣减与库存变更记录同时提交或回滚。这三条约束各需要不同机制：版本/条件更新，唯一业务请求键，同一物理事务。SQL 执行成功和对象值变化不是可交付的已提交结果。

~~~text
HTTP 调用 -> StockService Spring proxy
                 | TransactionInterceptor: 开始/加入事务
                 | JpaTransactionManager: 取 EntityManager
                 v
             Service.reserve -> Repository proxy -> SimpleJpaRepository
                                  | EntityManager (当前上下文)
                                  v
                        Hibernate Session (identity map / dirty state)
                                  | SQL + bind / flush
                                  v
                         JDBC Connection (池借出) -> PostgreSQL session/transaction
                 | Service 返回业务值
                 | proxy -> flush (如有) -> DB commit -> unbind/close/归还连接
                 v
              返回调用者；commit 失败则抛错而不是正常业务值
~~~

假定 OSIV 关闭、单库、资源本地事务。EntityManagerFactory 通常是应用级、重型、线程安全工厂；实际 EntityManager/Session 是短生命周期上下文，不线程安全。Spring 注入的 EntityManager 通常是可共享的委托代理：它通过当前线程绑定的 factory resource 找到实际 EntityManager；这使多个 Service 注入同一代理可在同一事务看到相同 managed 实例，却不会把 T1 的上下文共享给 T2。工厂不等于连接；上下文可在未借物理连接时存在（实际取连接时机由 provider、事务模式和连接准备决定）。同理，池 Active 不是「正在跑 SQL 的数量」，还包括持连接的空闲事务。

**边界推演：** 先扣3再插日志。没有应用服务事务时，假设在 Controller 中调用两个 Repository 写方法，每个独立提交。第一步提交后 stock=7，第二步因唯一键冲突失败，日志仍为空，违反 (c)。如果在同一个 service @Transactional 里执行，两 repository 参与同一物理事务，第二步出错且事务回滚，stock 恢复10。把 POST 支付接口也放在本地事务内却不能自动撤销远端扣款；而且增加持锁时间。第5节给出可靠发布窗口。

只有在同一事务管理器、同一 DataSource 和事务感知访问（例如 JdbcTemplate 经 DataSourceUtils 取得绑定连接，且 JpaTransactionManager 配置兼容）时，JPA 与 JDBC 可以共同参加本地事务。直接调用另一 DataSource.getConnection() 创建独立连接不自动加入；多个数据库更不能仅靠注解完成原子事务。需要复杂聚合、窗口函数、精确 SQL 或批量写时，用 DTO/JPQL、JdbcTemplate/native SQL 或 SQL mapper 选择可控程度；不必用对象图表达所有报表。

## 2. Entity、Persistence Context 与 SQL 的真实时机

### 2.1 Entity 生命周期不是 Java 对象生命周期

Entity 的持久化身份由实体类型与主键决定，不是 JVM 对象地址。Persistence Context（PC）维护身份映射、托管对象以及把变化同步到数据库所需的状态。在同一个 PC 内查同一实体身份通常是同一个对象实例（代理初始化不改变这个身份契约）。PC 不等于二级缓存（跨上下文共享、可选）或数据库快照。

| 状态 | EntityManager API / 事件 | 结果与陷阱 |
|---|---|---|
| new/transient | new Stock(42L,10) | 普通 Java 对象，未受追踪，赋 id 不代表 DB 已存在 |
| managed | persist(new)、find、query 或 merge 返回实例 | 更改字段可被 dirty checking；contains(entity)=true |
| detached | detach(entity)、clear()、关闭 PC | 仍是原 Java 对象；更改不再自动同步，需重读或 merge |
| removed | remove(managed) | 标记待删除，通常在 flush 发 DELETE；contains 返回 false；在提交前 rollback 可使 DB 行仍在 |

假设独立事务，关闭二级缓存，stock(42,10,0) 已存在，初始 PC 空：

~~~java
Stock a = em.find(Stock.class, 42L);   // SELECT（此前未加载）
Stock b = em.find(Stock.class, 42L);   // 同一 PC；不需要再查这行
assert a == b;
a.reserve(2);                         // a、b.available 都是 8
assert em.contains(a);
em.detach(a);                         // 丢失该实体未 flush 的改动
assert !em.contains(a);
Stock c = em.find(Stock.class, 42L);   // 再读数据库，仍是 10
assert c != a;
~~~

该片段假定 reserve 后不曾 flush，也无其他并发。将 detach 改成 flush(); detach(a); 则在当前数据库事务内 c 读8；若整个事务 rollback，数据库回到10。clear() 与逐个 detach 不同——全 PC 管理对象均分离，未同步修改不保留；refresh(managed) 重读数据库并覆盖内存状态，也可能丢掉希望保留的修改。不要为了修正偶然陈旧状态就无条件 refresh。

再追问：执行两次 JPQL "select s from Stock s where s.id=42" 为什么可能仍有两条 SELECT？因为数据库需计算查询结果满足条件的身份集合；即使返回的是 PC 中同一个 a，查询本身仍可访问 DB。query cache 与二级缓存是独立优化，不能从一级缓存推出所有查询零 SQL。即使 DB 被 T2 更新，同一 PC 的 find 仍可能返回早先的 a；PC identity map 与数据库 READ COMMITTED 的每条语句快照不是同一个概念。需要一致刷新时应明确 refresh/clear 或新事务的语义，而不是以 find 次数猜快照。

getReference(Stock.class,42L) / Repository.getReferenceById(42L) 可能返回未初始化代理，用于只需外键身份的场景。访问非标识字段才可能发 SELECT；若 id 根本不存在，可能在访问时抛 EntityNotFoundException，provider 也允许更早抛出。不要用它替代存在性验证。find 不存在返回 null，findById 把它封装 Optional.empty。实体 @Id 在字段上通常采用 field access；标在 getter 上采用 property access；混用需明确 @Access。无参构造（public/protected）、非 final 可代理类等 JPA 要求与 Hibernate 各实现边界分开理解。

### 2.2 Dirty Checking、flush、commit 各做什么

Hibernate Session 对已加载实体维护已知快照（或使用字节码增强等辅助），在 flush 识别待同步修改。ActionQueue 可组织 INSERT/UPDATE/DELETE 等操作；SQL 顺序不保证与 Java 调用顺序相同。固定 Hibernate 6.6 中 SQL 形状受版本字段、动态更新、生成策略、映射和 dialect 影响。业务在写事务内修改 managed 对象不需要再 save 才生效。

| 阶段（T1 使用 PostgreSQL 16 RC） | Java managed Stock | T1 数据库读 | 另一个事务 T2 读 |
|---|---|---|---|
| 初始并 find | 10/v0 | 10/v0 | 10/v0 |
| reserve(3)，假定尚未 flush | 7/v0 | SQL 还未 UPDATE | 10/v0 |
| em.flush() 成功 | 7/v1（Hibernate 数值版本） | 7/v1 未提交，持写锁 | 普通 SELECT 仍见旧已提交 10/v0 |
| T1 commit | PC 随事务结束（OSIV 关闭） | 7/v1 已提交 | 新 RC 语句可见 7/v1 |
| 如果改为 rollback | a 字段可能仍是7、版本已在内存推进 | DB 回到10/v0 | 10/v0 |

事务中 flush 只是同步数据库，仍可能因唯一约束、FK、版本冲突抛错；commit 才结束物理事务。数据库 deferrable constraint 可能到 commit 才检查，连接中断还可能造成提交结果未知。若 service 方法内部 return 了 DTO，外面 proxy 提交失败，会向调用者抛异常；内部 try/catch 包住 reserve 不一定捕获 commit 错误。回滚后不要期望内存对象恢复，也不要继续用已回滚的 PC 重试。

FlushModeType.AUTO：事务内执行查询需要能反映可能影响该查询的 pending 状态；provider 可 flush 或采取其它方式。Hibernate 6.6 典型 JPQL 查询表空间与待更新表重叠时 flush：
~~~java
Stock s = em.find(Stock.class,42L);
s.reserve(3);
Long n = em.createQuery(
    "select count(s) from Stock s where s.available < 8", Long.class)
    .getSingleResult(); // 若只有这一行，AUTO 下预期 1，而不是旧值造成的0
~~~
换查完全无关的表可能不 flush；COMMIT 模式中对中间查询是否反映 pending 修改没有相同保证，但仍不能承诺 SQL 永不提前执行。native SQL 的自动刷新与 EntityManager/Session API、同步表空间和 flush mode 有关，应查实现。persist 使用 IDENTITY 主键策略时，在需要立即获得数据库生成 id 的事务中通常必须提前 INSERT；SEQUENCE 可先拿序列值而将 INSERT 延迟。不要依赖 save 调用次数推断 SQL 次数。

**唯一约束排序反例：** 表 code 唯一，原行 id1/code="A"；同一 PC 中 remove(id1) 再 persist(id2/code="A")，Hibernate 常先执行 insert 后执行 delete（ActionQueue 顺序），可能唯一冲突。Java 调用顺序不是 DB 操作顺序。需要替换时直接更新原行，或在确实要求先删的事务中显式 flush 删除再插入，测试 FK/触发器/约束；不能用随意多 flush 规避错误设计。

### 2.3 persist、merge 与 Spring Data save

- persist(new x)：使 x 本身 managed；正常返回 void。对 detached 实体调用可能立即或刷新/提交时抛 EntityExistsException 等 PersistenceException；不是「新旧都可」的 upsert。
- merge(x)：复制 x 当前可合并状态到具有同一身份的 managed 实体 y（如果 x 已 managed，可返回本身）；新对象也可能复制成新 managed 实例。detached 参数 x 不会重新成为 managed。它不是只更新 diff，不是 SQL MERGE/ON CONFLICT。
- save(x)：Spring Data JPA 3.5.0 的 SimpleJpaRepository 先调用 entityInformation.isNew(x)，若 true → em.persist(x); return x；否则 return em.merge(x)。saveAndFlush 先 save 再 flush；saveAll 内循环 save 并返回列表，并不保证单 SQL 或 JDBC batch。

默认新实体判定（Spring Data JPA 3.5.0）优先非 primitive @Version 是否为 null；无这样的字段则根据 id 是否为 null（primitive id 有 0 语义）。使用 long version=0 时不会以它判断新旧，因为版本0对已存在实体也是合法值。Persistable 实现可覆盖 isNew；常见手分 id 且无 version 的新实体 id=42 不为空，会进入 merge 路径，可能先查 DB。实现 Persistable 时 new flag 应在 @PostLoad/@PostPersist 后翻转，不把它映射为持久列；错误返回 true 对已有行 persist 会出错。这里 Stock 使用 Long version，因此 new Stock(42L,10) 的 version=null → persist；DB 非 null version 由 provider 初始化。

~~~text
初始 DB: stock(42, available=10, version=0)
T1: x=em.find(42); commit/close -> x detached
离线 x.reserve(2) -> x=8
T2: y=em.merge(x) -> managed y=8, x 仍 detached
    x.reserve(1) -> x=7, y=8
    commit -> DB=8/version1，不是7
~~~
如果在第2阶段对 y.reserve(1)，正常提交为7/version1。如果 T0 在离线期间已经提交 stock=9/version1，则 detached x 的旧 @Version=0 可在 merge 或 flush/commit 发生 OptimisticLockException；不能用 merge 擅自覆盖别人的更新。若没有版本字段，merge 可能把完整旧状态覆盖新值。对于未抓取的 LAZY 属性，JPA 要求 merge 忽略未加载的 LAZY 字段；这也不是对客户端反序列化 null 的自动 PATCH 规则。

**反例：** Product entity 包含 tenantId="T1"、name="X"、price=50。客户端 PATCH 只传 name="Y"；若直接反序列化为空缺字段的 entity 并 save/merge，则可能覆盖 price/tenantId，且绕过字段授权。应从授权范围内加载当前 managed entity，应用 DTO 显式允许的修改，并验证版本/业务约束；HTTP 语义详见[API 幂等与错误模型](../03-API设计/03-API版本、向后兼容、幂等性与错误模型.md)。Repository.findById 不会凭 id 自动判断租户授权，查询条件本身应包含访问边界。

事务外直接调用 Repository.save：默认该方法事务通常在返回时已结束，返回实例可能已 detached；处于外层 service 事务时它参与外层，返回后仍可能 managed。判断状态要问 PC 和事务真正在哪里，而不是问 Java 方法名叫不叫 save。

## 3. 关系映射、抓取计划与 N+1

### 3.1 关系的拥有方、级联与删除要分别推理

假设 orders(id, customer_id) 与 order_line(id, order_id, sku, quantity)；外键 order_line.order_id 指向 orders.id。关系拥有方（Owning Side）控制外键，mappedBy 指向另一侧 Java 属性，而不是列名。以下最小映射片段（imports jakarta.persistence.*、java.util.*，每类同包独立文件），明细只能属于一个订单，Customer 是共享实体，不随订单删除。

~~~java
@Entity @Table(name="orders")
class PurchaseOrder {
    @Id Long id;
    @ManyToOne(fetch=FetchType.LAZY, optional=false)
    @JoinColumn(name="customer_id", nullable=false)
    Customer customer;

    @OneToMany(mappedBy="order", cascade=CascadeType.ALL, orphanRemoval=true)
    List<OrderLine> lines = new ArrayList<>();

    protected PurchaseOrder() {}
    void addLine(OrderLine line) {
        if (line.order != null) throw new IllegalStateException("already attached");
        lines.add(line);
        line.order = this;
    }
    void removeLine(OrderLine line) {
        if (lines.remove(line)) line.order = null;
    }
}

@Entity @Table(name="order_line")
class OrderLine {
    @Id Long id;
    String sku;
    int quantity;
    @ManyToOne(fetch=FetchType.LAZY, optional=false)
    @JoinColumn(name="order_id", nullable=false)
    PurchaseOrder order;
    protected OrderLine() {}
}

@Entity
class Customer {
    @Id Long id;
    String name;
    protected Customer() {}
}
~~~

id 都由示例分配，无 @GeneratedValue。DDL 外键与 JPA mapping 需对应；optional=false/nullable=false 是映射意图/生成 DDL 提示，真实约束必须由数据库迁移维护。初始数据库 orders(42,1)，customer(1,"Ana")，明细空；PC 已加载订单42。准备新 L100(id=100,sku="A",quantity=2)。

| 操作 | 内存变化 | flush 结果（假定新实体 id 唯一） |
|---|---|---|
| 只 order.lines.add(L100) | inverse 集合增加，但 L100.order=null | Cascade persist 可以使 L100 managed，拥有方未设置，可能 ORM nullability 检查或 DB NOT NULL 失败；不能得到正确 FK |
| 正确 order.addLine(L100) | 两边引用一致 | cascade persist 令子实体持久化，INSERT order_line(...order_id=42) |
| 只 L100.order=order，且 em.persist(L100) | DB 关联的拥有方是正确的，inverse 集合可能陈旧 | 可 INSERT 正确 FK，但同一 PC 中 order.lines 仍可能没有 L100 |
| 已持久化 L100，order.removeLine(L100) | 从聚合脱离 | orphanRemoval=true：计划删除该明细，flush 通常 DELETE，而非只更新 FK=null |
| 删除 order | cascade REMOVE 传播到独占明细 | 删除明细和订单；Customer 没 cascade REMOVE，应仍存在 |

orphanRemoval 只适合子实体随父关联的生命周期；不应把它当作「可任意转移孩子」的机制。若需将 L100 转到订单43，必须根据模型明确允许转移，避免先从带 orphanRemoval 的关系删除再期待同一实体被其它父对象保留。非拥有方的更改不能单独承担 FK 更新；保持双向图一致是应用职责。ManyToMany 关联通常是共享实体：删除一个关联记录不是删除对端实体，盲用 CascadeType.REMOVE 可能删除其他订单依赖的商品。

Cascade 是 EntityManager 操作传播，数据库 ON DELETE CASCADE 是 SQL 外键行为，两者不等价。若 DB 级联删除了其他行，已存在的 PC/二级缓存可能仍持有被删除对象；原生 SQL/批量操作后必须考虑同步。从对象图删除 1 个父、1000 个子可能先装载子实体并逐条处理回调，而数据库级联/批量 SQL 可更高效，但会绕过逐实体部分行为。选择依据审计/生命周期和真实 SQL，不凭 cascade 名称猜性能。

**equals/hashCode 陷阱：** 若类以数据库生成 id 作为 hashCode，构造时 id=null，插入 HashSet 落在桶 h0；persist 分配 id=42 后 hashCode 改成 h42，set.contains(e) 可能 false，remove 也失败。这是可变哈希键问题，不是 Hibernate 缓存失败。可使用不可变业务键（前提数据库 UNIQUE，实体身份确实以该键稳定定义），或采取只对非 null id 判断相等、生命周期内 hashCode 稳定的策略并测试 ORM 代理/继承。两个都未分配 id 的不同对象不能仅因 null==null 相等。避免 @Data 等自动把 LAZY 集合、可变字段用于 equals/hashCode/toString：访问会触发 SQL，双向关系可能递归；不要机械使用 getClass() 忽略代理实际类型，按 Hibernate 代理策略测试同一实体的 managed/detached/reference 比较。

### 3.2 LAZY 与 EAGER 描述时机，不承诺 SQL 形状

Jakarta Persistence 3.1 默认 @ManyToOne/@OneToOne EAGER、@OneToMany/@ManyToMany LAZY；EAGER 是必须及时抓取的数据要求，LAZY 是 provider 可以延迟加载的提示（尤其 to-one 受代理、增强与 optional 等映射影响）。EAGER 不等于 JOIN，LAZY 不等于永远不查。Hibernate 可用实体代理或持久化集合包装器（例如 PersistentBag）表示尚未获取关联；访问属性时如果需要初始化则利用当前 Session 发 SQL。若 PC 已关闭、LAZY 关系未初始化，常见 LazyInitializationException；仅访问 id 不一定初始化整个对象，不依赖该细节执行存在检查。

固定数据：50 个订单，每个对应不同 Customer，所有客户均未进入 PC/二级缓存，LAZY，无 batch fetch。执行 JPQL：

~~~sql
select o from PurchaseOrder o order by o.id
~~~

产生一次 orders 查询；遍历 order.customer.name 时每个客户需 SELECT，合计约 51 SQL。若 50 订单只关联5个不同客户，一级缓存复用同一实体，通常是1+5；若某条查询需要 EAGER，Hibernate 可能在主查询之后批量或逐个获取客户，仍有 N+1 风险。用 SQL 计数器/统计而非只看注解判断。以单次往返 2ms 简化估算，51次顺序 SQL 的往返预算约102ms；1+5约12ms，实际还要计入查询、网络字节、连接持有、CPU，不宣称基准。

抓取计划的粒度是用例。订单首页只要 id/customer.name：不必跟踪明细/地址/商品图；订单确认需要访问明细：在事务内获取所需集合；大订单详情可能需要分明细分页。直接将 managed entity 作为 JSON 输出会让序列化器不受控地访问引用。与其把所有 LAZY 设 EAGER，不如在查询时明确需要什么。

### 3.3 Fetch Join、Entity Graph、Projection 如何选

下面用上一节模型，package example.orders，DTO record OrderSummary(Long orderId, String customerName) 单独 public 文件。Spring Data JPA 3.5 示例接口，不要求真实运行：

~~~java
interface OrderRepository extends JpaRepository<PurchaseOrder,Long> {
    @Query("select o from PurchaseOrder o join fetch o.customer where o.id=:id")
    Optional<PurchaseOrder> findWithCustomer(@Param("id") Long id);

    @EntityGraph(attributePaths={"customer","lines"})
    @Query("select o from PurchaseOrder o where o.id=:id")
    Optional<PurchaseOrder> findDetail(@Param("id") Long id);

    @Query("""
        select new example.orders.OrderSummary(o.id,c.name)
        from PurchaseOrder o join o.customer c order by o.id
        """)
    List<OrderSummary> listSummaries();

    @Query("select o.id from PurchaseOrder o order by o.id")
    Page<Long> pageIds(Pageable pageable);

    @Query("select distinct o from PurchaseOrder o left join fetch o.lines where o.id in :ids")
    List<PurchaseOrder> findPageWithLines(@Param("ids") Collection<Long> ids);
}
~~~

imports：Spring Data JpaRepository、@Query、@EntityGraph，org.springframework.data.repository.query.Param，org.springframework.data.domain.Page/Pageable，java.util.*。Fetch Join 本次查询明确抓取关联；INNER JOIN 会过滤无关联的父对象，LEFT JOIN 保留无匹配行；customer optional=false 这里可 inner。EntityGraph 指定路径，默认 Spring Data 的 FETCH graph 表达这些属性需抓取，其余属性按 LAZY 语义处理（provider 仍允许多抓）；LOAD graph 则其余遵从映射，EAGER 不会被自动压低。Graph 不承诺单个 SQL。DTO constructor projection 直接取指定字段而非完整 managed Entity，适合只读列表；DTO 修改不会触发实体脏检查。接口 closed projection 可由 Spring Data 优化选择列；open projection 使用 SpEL 表达式可能无法精确缩减，嵌套属性也可能引入 JOIN，需检查实际查询。

**实际行数才是 JOIN 的成本。** 初始 orders=[10,20,30]，每个有10条 lines；再假定各有4条独立 payments，若一次 LEFT JOIN 两个集合，返回约3×10×4=120行（重复订单、明细、支付字段）。即使 Hibernate 6 自动移除查询结果中的重复 root entity，也无法撤销 SQL 已传120行的成本；若同时 fetch 两个 bag（没有索引的 List）还可能直接 MultipleBagFetchException。不要为了修异常把 List 改 Set 就认为已解决乘积，Set 还改变业务去重/顺序。分两次抓取常是30+12行（加必要主查询），或使用 DTO 只取汇总。

**分页场景：** 要第一页2个订单、按 id 升序。订单10有3条明细，订单20有2条，30有1条。SQL JOIN 排序后第一、二条物理行都是订单10，直接 LIMIT 2 不能等同「2 个父对象且完整集合」。Hibernate 对集合 fetch join + 分页常发警告并在内存分页（全部匹配行已被读取），可设置 spring.jpa.properties.hibernate.query.fail_on_pagination_over_collection_fetch=true 把这种错误直接失败以便检测。to-one join 合理的基数下通常可正常分页，但仍需确定排序和过滤条件。

两阶段做法：先查询 pageIds(PageRequest.of(0,2)) 得 [10,20]（Page 通常含 count 查询，可能按实际结果优化不执行）；再 findPageWithLines([10,20]) 得5物理行、两个完整父对象；IN 不保证顺序，在 service 按 id 建 map 并恢复 [10,20]。空 ids 直接返回空列表，避免空 IN。若 T2 在这两次查询之间删除20，RC 第二条 SELECT 可能只得到10，应明确页面容忍变化还是使用合适快照。PostgreSQL 16 同一 RR 事务可读取一致快照，但长期分页跨多个 HTTP 请求并不能共享这一保证；大数据翻页可用稳定排序/keyset（id>lastId，含唯一 tie-breaker）。

Hibernate @BatchSize(size=16) 或 hibernate.default_batch_fetch_size=16 可以让初始化一个代理/集合时顺便获取当前 PC 中一批未初始化关系。50个不同 Customer，若恰能完整分批，1+ceil(50/16)=5次查询左右；实际批次受访问顺序、PC、缓存、dialect 限制，不保证精确数字。批量抓取减少往返但可能读出暂时不需要的对象；投影直接减少字段与跟踪开销。选型请通过 SQL 次数、物理结果行数、读字节、连接持有和输出字段共同验证。

## 4. 一段完整的乐观并发更新示例

以下类分别放在 example.stock 包下的同名文件，依赖 spring-boot-starter-data-jpa 和对应数据库驱动，应用需扫描该包。建表通过迁移完成；本例保留原 Stock、StockRepository、StockService 代码，先观察版本冲突，随后补齐真实幂等业务协议。任何服务方法的成功都以代理提交成功为准。PostgreSQL 16 教学表：

~~~sql
CREATE TABLE stock (
    id bigint PRIMARY KEY,
    available bigint NOT NULL CHECK (available >= 0),
    version bigint NOT NULL
);
INSERT INTO stock(id,available,version) VALUES (42,10,0);
~~~

~~~java
package example.stock;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Version;

@Entity
public class Stock {
    @Id
    private Long id;
    @Version
    private Long version;
    private long available;

    protected Stock() {}

    public Stock(Long id, long available) {
        if (id == null || available < 0) {
            throw new IllegalArgumentException("invalid initial stock");
        }
        this.id = id;
        this.available = available;
    }

    public Long getId() { return id; }
    public Long getVersion() { return version; }
    public long getAvailable() { return available; }

    public void reserve(long quantity) {
        if (quantity <= 0 || quantity > available) {
            throw new IllegalArgumentException("invalid reservation quantity");
        }
        available -= quantity;
    }
}
~~~

~~~java
package example.stock;

import org.springframework.data.jpa.repository.JpaRepository;

public interface StockRepository extends JpaRepository<Stock, Long> {}
~~~

~~~java
package example.stock;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class StockService {
    private final StockRepository stocks;

    public StockService(StockRepository stocks) {
        this.stocks = stocks;
    }

    public record StockView(Long id, long available) {}

    @Transactional
    public StockView reserve(Long id, long quantity) {
        Stock stock = stocks.findById(id)
            .orElseThrow(() -> new IllegalArgumentException("stock not found"));
        stock.reserve(quantity);
        return new StockView(stock.getId(), stock.getAvailable());
    }
}
~~~

调用必须从另一个 Bean 经 Spring 代理进入 reserve。查询得 managed Stock，修改字段，flush 时 Hibernate 数值 version 通常递增，产生类似：

~~~sql
UPDATE stock SET available=:newAvailable, version=:newVersion
 WHERE id=:id AND version=:oldVersion;
~~~

版本检查本质是并发条件更新：数据库受影响行数必须符合期望；0行可能代表行已更新/删除，Hibernate 报 stale/optimistic lock failure，JPA 语义可为 OptimisticLockException，Spring 转换后常为 ObjectOptimisticLockingFailureException 或 OptimisticLockingFailureException。具体包装取决于异常从 repository、em.flush() 或 transaction manager commit 冒出的位置。StockView 刻意不返回 version，因为在 service 方法体 return 时最终刷新尚未保证发生；需要提交后版本供 ETag 可以显式 flush、映射并保证 commit 成功后才对外返回，不将方法内普通返回视作已提交。

**给定 T1/T2，计算可达结果（PostgreSQL 16 READ COMMITTED）：**

| 步骤 | T1.reserve(7) | T2.reserve(6) | DB 的已提交状态 |
|---|---|---|---|
| 1 | find:10,v0 | find:10,v0 | 10,v0 |
| 2 | 内存3 | 内存4 | 10,v0 |
| 3 | flush UPDATE WHERE version=0 成功，持锁 | 尝试 flush，若同一行被锁就等 | 10,v0 |
| 4 | commit | 被唤醒，PostgreSQL 重评条件，v1≠v0，影响0行，失败并回滚 | 3,v1 |
| 5 | — | 在新事务重读3，6>3 → 拒绝，不再次扣减 | 3,v1 |

若 T1 对这次更新 rollback，则 T2 等待后可匹配 version0，提交4/v1；若 T2先提交则本轮剩4。旧版本双方同时成功写同一行是不可能的（前提所有写路径都遵守 version 协议和数据库原子 UPDATE）。如果数量改为 T1=3、T2=2，则第一次提交剩7，另一次按旧 version失败；新事务重读7后仍有足量，可正常扣2，最终5/v2。改变约束条件即可解释重试是否合理。

没有 @Version 时，两边应用先检查 available≥quantity 并计算绝对值，随后 SQL UPDATE available=3 与 available=4 先后提交，最后可能4；实际接受了两笔合计13，非负 CHECK 并不能发现丢失更新。CHECK 可阻止负数但不阻止对旧值覆盖。高争用单行建议比较原子条件更新（第7节）与短悲观锁；对用户编辑旧页面，不自动重试覆盖用户意图，应让客户端显式解决版本冲突。

**幂等请求不是乐观锁。** 客户端 R123 reserve(3)，第一次 DB 提交7/v1，响应在网络丢失，第二次全新事务读到7/v1，再扣3提交4/v2，完全没有版本冲突，却重复执行。设计应让请求键和扣减结果与库存处在一个本地事务。以下是 PostgreSQL 16 语义示例（需绑定参数；库存非负，qty>0，业务键应按授权 tenant 或 account 隔离，且请求 payload/hash 防键复用）。仅存成功结果，本方案拒绝的业务请求回滚其 key，允许后来库存变化后重试；若 API 要求拒绝结果也固定，应设计明确的失败结果记录策略。

~~~sql
CREATE TABLE reservation (
    request_id text PRIMARY KEY,
    stock_id bigint NOT NULL REFERENCES stock(id),
    quantity bigint NOT NULL CHECK (quantity > 0),
    stock_after bigint CHECK (stock_after >= 0)
);
~~~

1. 开始事务 T1，以 INSERT INTO reservation(request_id, stock_id, quantity) VALUES ('R123',42,3) ON CONFLICT (request_id) DO NOTHING RETURNING request_id 声明请求所有权；返回1行才继续。如果相同 key 并发，唯一索引冲突可等另一事务决定提交或回滚。注意这是 PostgreSQL 特性而非通用 JPQL。
2. UPDATE stock SET available=available-3, version=version+1 WHERE id=42 AND available>=3 RETURNING available；成功返回7，随后 UPDATE reservation SET stock_after=7 WHERE request_id='R123'，commit。同一 reservation 即库存变更记录（业务上需要独立审计也可同事务插入）。stock_after 的中间 NULL 对外不应可见，因为尚未提交；失败路径回滚全部。
3. T2 重复请求 INSERT 返回0行（T1已提交），READ COMMITTED 的下一条 SELECT reservation 得已记录参数和结果。相同请求返回7（当时的结果，不是当前实时库存），不同 sku/数量用同键则拒绝冲突。T1 若回滚，T2 可能获所有权并执行一次。
4. 若更新影响0行，回滚初始 key，按契约返回不存在/不足；若已允许其它写在两次语句之间改变状态，就不要把事后 SELECT 当成失败原因在那个瞬间的绝对证据。若 commit 的网络回复丢失，客户端用同一 key 查询/重试此协议，不能换新 key 直接重扣。

上述 SQL 与 ORM 混用时，JPA PC 中若已加载 Stock 则执行 bulk/native UPDATE 后内存可能过期；版本也需所有路径一致维护（包括迁移脚本、离线写任务）。用纯 JDBC 的短事务或明确 flush/clear 的写用例是更简洁方案。外部通知不可直接充当本地事务中的第三张表；下一节补充 Outbox 交付边界。

## 5. @Transactional 的代理、回滚与用例边界

### 5.1 注解生效取决于调用经过什么

@Transactional 只是元数据。默认 AdviceMode.PROXY，Spring 创建 AOP 代理；TransactionInterceptor 根据目标方法和类（方法级配置优先）、事务管理器选择和 TransactionAttribute 得到传播/隔离/超时/readOnly/回滚规则，然后 getTransaction → invoke target → commit 或 rollback。若是 JPA，本地事务通常由 JpaTransactionManager 绑定当前线程 EntityManagerHolder（可与同一 DataSource 的 JDBC 连接协同），后续 Repository 代理查询相同资源；close 归还/清理。详细 AOP 机制参见[Spring IoC、AOP 与 Bean 生命周期](01-IoC、DI、AOP、Bean生命周期与自动配置.md)。

~~~text
调用者 -> service proxy -> TransactionInterceptor (REQUIRED)
                                 -> 获取/创建 T1, PC1
                                 -> target.reserve()
                                    -> Repository (同 T1)
                                    -> this.inner() (普通 Java 方法，无另一拦截)
                                 -> 完成 T1 (commit/rollback)
~~~

假定 OSIV 关闭，audit repo 的 save 是普通 REQUIRED。上例外层事务 T1 已开始，this.inner 即使标 REQUIRES_NEW，内部 save 仍加入 T1，不能独立提交。若外层方法本身无事务，经 this.inner 调用 @Transactional 也不会开事务；但 Repository.save 自身仍可启动一个短事务，所以观察到 DB 中有行并不能证明 service 注解生效。

**最小反例**（示意，AuditRepository 是有数据库表的另一个 Spring Bean；只观察事务与结果）。把下面两个类放进扫描包，caller 注入 Outer 代理。

~~~java
@Service
class Outer {
    private final Audit audit;
    Outer(Audit audit) { this.audit=audit; }

    @Transactional
    public void failWithSelfCall() {
        this.inner();                  // 没有事务切换
        throw new IllegalStateException("rollback outer");
    }

    @Transactional(propagation=Propagation.REQUIRES_NEW)
    public void inner() {
        audit.writeAttempt();          // 该方法 REQUIRED，加入当前 T1
    }

    @Transactional
    public void failWithSeparateBean() {
        audit.writeIndependentAttempt(); // 经过 Audit 代理，真正开启 T2
        throw new IllegalStateException("rollback outer");
    }
}
@Service
class Audit {
    private final AuditRepository repo;
    Audit(AuditRepository repo) { this.repo=repo; }

    @Transactional
    public void writeAttempt() { repo.save(new AuditEntry("TRY")); }

    @Transactional(propagation=Propagation.REQUIRES_NEW)
    public void writeIndependentAttempt() {
        repo.save(new AuditEntry("TRY"));
    }
}
~~~

imports：org.springframework.stereotype.Service、org.springframework.transaction.annotation.Transactional、Propagation。假定两个入口分别独立执行，audit 表原先空、审计行仅记录 TRY，不依赖外层未提交外键。
- failWithSelfCall → T1 rollback，audit=0 行。
- failWithSeparateBean → T2 audit 提交；恢复 T1 后回滚，audit=1 行。
- 如果 failWithSelfCall 不再标 @Transactional，this.inner 不创建 T1，但 audit.writeAttempt 经独立 Bean 代理开事务，audit 提交后外层抛错无法撤销。根因不是 @Transactional 在字面上「失效」，而是调用路径与物理事务不同。

Spring 6.x 类代理可处理可覆盖的 public/protected/package-visible transaction method（默认 annotation source 支持非 public）；接口代理只经 public 接口方法，private/static 不能按普通实例代理重写，final 类不能被 subclass 代理，final 方法也不能被其增强。接口代理可拦截接口调用到 final 实现方法，不能一概说 final 永不可能被代理。直接 new、构造器、@PostConstruct 初始化阶段不依赖普通代理生效。建议用 public service 跨 Bean；或将边界明确写成 TransactionTemplate。

例如显式执行代码（imports org.springframework.transaction.support.TransactionTemplate、org.springframework.transaction.PlatformTransactionManager）：
~~~java
TransactionTemplate tx = new TransactionTemplate(transactionManager);
Integer result = tx.execute(status -> {
    // 同一事务中进行 repository 操作
    if (!businessCheck()) {
        status.setRollbackOnly(); // 可选择正常返回，但明确不提交
        return 0;
    }
    writeBothTables();
    return 1;
});
~~~

这里 businessCheck/writeBothTables 是应用伪接口；status.setRollbackOnly 标记由 template 结束时处理，不能把 result=0 当「提交成功」；若加入外层事务，仍受外层最终结果约束。使用多个 transactionManager 时必须明确 qualifier（@Transactional(transactionManager="stockTransactionManager")）；两个管理器对同一个 DataSource 的独立资源绑定可能冲突，跨库更不是本地原子提交。普通 imperative transaction 的资源与当前线程绑定，异步 executor/新虚拟线程不会自动继承：W1 开 T1，W2 在 @Transactional 方法创建 T2，W1 rollback 不撤销 T2。虚拟线程 carrier 切换不使同一虚拟线程的 ThreadLocal 丢失，但启动另一个虚拟线程是独立逻辑线程。

### 5.2 默认回滚规则与吞异常的后果

假设 stock=10；独立 @Transactional public 方法读取并 reserve(3)，且无底层 SQL 错误。只改变退出方式，Spring 默认规则下：

| 方法的退出 | 拦截器动作（新物理事务） | 最终库存 |
|---|---|---:|
| 正常 return | commit | 7 |
| 抛 IllegalArgumentException / Error | rollback | 10 |
| 抛 IOException（checked） | 默认 commit 之后向调用者传播 IOException | 7 |
| 抛 IOException 且 rollbackFor=IOException.class | rollback | 10 |
| 自己 catch RuntimeException 后 return；数据库/其他参与者尚未 mark rollback | commit | 7 |
| 自己 catch 后 status.setRollbackOnly() 并正常退出 | rollback；本地显式回滚不一定抛异常 | 10 |
| 另一 REQUIRED 参与者将共享事务标记 global rollback-only，外层正常 return | 不会提交，外层完成时通常 UnexpectedRollbackException | 10 |

Spring 6.2 可以通过 @EnableTransactionManagement(rollbackOn=RollbackOn.ALL_EXCEPTIONS) 改变默认规则（org.springframework.transaction.annotation.RollbackOn）；实际优先遵循 transaction-specific rollbackFor/noRollbackFor 等最匹配规则。与 rollbackForClassName 字符串模式相比优先类型，避免字符串匹配相近类名。noRollbackFor 只能影响 Spring 对异常的决策，不会恢复数据库已失败的事务。

**UnexpectedRollbackException 的因果链：** 初始 audit_attempt 空，stock=10。Outer.reserve 在 T1 把 stock 改7，调用另一个代理 Inner.failRequired（默认 REQUIRED）, 内层 save 一条日志后抛 RuntimeException。内层拦截器对参与事务的失败默认 globalRollbackOnParticipationFailure=true，将共享事务置 rollback-only；没有自己的 DB commit。Outer catch 后再保存「成功」记录并返回。Outer proxy 此时尝试 commit，发现全局 rollback-only，实际 rollback 整个 T1 并抛 UnexpectedRollbackException；stock=10、两条日志都不存在。若 inner 只是 private helper，RuntimeException 在外层方法体内直接被 catch，且 JDBC/provider 没标失败，结果可能 commit。两种 catch 的代码形状几乎一样，关键是异常是否越过另一个事务拦截器或底层资源是否已失败。

第三层追问：如果 PostgreSQL 收到唯一约束错误（SQLSTATE 23505），当前事务进入 failed 状态，后续 SQL 一般得到 25P02，不能用 catch 然后继续同一事务写日志。保存点回滚（兼容 JDBC）或结束整事务才恢复；Hibernate PC 的失败状态也不能靠一条 rollbackFor 配置修复。建议在代理外捕获提交/冲突错误，在明确的新事务重新加载或写「失败尝试」记录；不得自动吞掉异常给客户端成功。全局早期失败开关 failEarlyOnGlobalRollbackOnly 可改变抛 UnexpectedRollbackException 的时点，缺省通常在外层边界。

### 5.3 readOnly、timeout 与远程调用

readOnly=true 是事务属性/优化提示，不是权限。Spring Framework 6.2.7 HibernateJpaDialect 对 Hibernate 只读事务可将 FlushMode 调为 MANUAL，并对 transaction-local Session 默认只读；具体还涉及 JDBC readOnly 标志。收取 50 个对象纯读无需逐个 dirty checking 的成本；但如果在 readOnly 方法里改 managed Stock 字段，不能指望自动 flush 成功，也不能保证显式 native UPDATE 一定被拒绝：取决于 manager、驱动与 DB。PostgreSQL 16 真正 READ ONLY transaction 会拒绝对非临时表的更新；不是所有 JDBC readOnly hint 都等价。DataSourceTransactionManager.setEnforceReadOnly(true) 可以对支持语句的 DB 显式设置事务只读；权限仍需数据库账号 GRANT 范围和应用授权。Spring 的 readOnly 内层 REQUIRED 也不能自动使外层写事务只读。

超时按责任分层：@Transactional(timeout=2) 单位秒，用在新事务上，并由 manager/provider/资源访问层执行（现有事务参与者不能重新设置）；不是任意 Java sleep 到2s就 interrupt，更不保证 HTTP/DB 回滚瞬时完成。Hikari connectionTimeout 毫秒约束池获取，不是 SQL 执行。PostgreSQL 16 statement_timeout/lock_timeout 分别限制服务器端语句/取锁时间，pgjdbc socketTimeout 是驱动网络读上限（秒）。JPA jakarta.persistence.query.timeout 提示通常毫秒，标准允许 provider/DB 不支持，实际要核验转换/驱动；JDBC PreparedStatement#setQueryTimeout 单位秒。

给定 HTTP 总截止 1000ms，t=0 开始，计划 reserve 100ms 编解码/响应、150ms池等待、500ms DB（含锁）、其余250ms验证/前置。实际 t=200才开始借池，借到时 t=350，业务可用 deadline 只有 550ms（1000-350-100）；若 DB 锁一直等，设置服务器 lock_timeout='200ms'，statement_timeout='500ms'（会话级不能污染下一借用者，在 PostgreSQL 新事务用 SET LOCAL），出现数据库错误需 rollback 再归还连接。即使接口在1000ms超时，驱动/提交仍可能在途；commit 回复丢失不能直接判断 rollback，依幂等业务 key 查结果。不要为了满足预算把所有参数都设1000ms，否则串行各层可能超时总和远大于入口。

**远端事务不可回滚的窗口：** T1 先扣 stock 3 再持锁调用支付 HTTP；远端已扣款，T1 插日志遇约束失败 rollback，stock=10 但付款已成功。另一方向 T1 commit 完成后进程崩溃，尚未发送通知，库存已经7但是下游未知。使用同库 Outbox（事务内 stock update + INSERT outbox(eventId=E123,status=PENDING) 原子提交），提交后异步发布。若发布者在 broker 接收后、标记 SENT 前崩溃会再次发送 E123；消费者用 eventId 幂等，不冒充 exactly-once。若 DB rollback，outbox 不存在，没有要发布的事件。若需要独立审计失败，也要区分「尝试」「本地成功」「远端成功」，不要把一次 REQUIRES_NEW 的审计等同主业务完成。[Transactional Outbox、CDC 与可靠事件发布](../../05-微服务架构/03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md) 专章展开跨服务可靠性，本节只解释本地事务边界与失败窗口。

## 6. 事务传播：逻辑范围与物理资源

### 6.1 各传播模式真正约束什么

传播（Propagation）不等于隔离（Isolation）。逻辑 scope 是一次受事务拦截的 Java 调用，物理事务是数据库连接上的 begin/commit/rollback；两个逻辑 REQUIRED 可以共享一个物理事务。假定同一 JpaTransactionManager、普通本地事务（有/无现有事务都指该管理器识别出的事务），T0/C0 已存在，内层 I 被另一个 Bean 代理调用：

| 模式 | 无现有物理事务 | 有 T0 时 | I 的失败/成功如何影响 T0 |
|---|---|---|---|
| REQUIRED | 创建 T1 | 参与 T0 | 共享提交/rollback-only |
| REQUIRES_NEW | 创建 T1 | suspend T0 资源，创建 T1（独立 PC/连接） | T1 独立完成，T0 恢复；异常若向外传播仍可导致 T0 回滚 |
| MANDATORY | IllegalTransactionStateException | 参与 T0 | 同 REQUIRED；要求调用者提供事务 |
| SUPPORTS | 可无物理事务（仍可能有同步 scope） | 参与 T0 | 无事务时不能承诺多 SQL 原子性；有时同 REQUIRED |
| NOT_SUPPORTED | 无物理事务 | suspend T0，非事务执行 | 非事务 JDBC 写通常 auto-commit；T0 回滚不撤销；JPA 要求事务的写可能失败 |
| NEVER | 无物理事务 | IllegalTransactionStateException | 禁止已有事务 |
| NESTED | 支持时通常新建 | 支持时在 C0 上 SAVEPOINT | 内层可回到保存点；外层 rollback 撤销全部，不独立提交 |

NOT_SUPPORTED 的内部又调用 @Transactional REQUIRED repository 时，可以再开启独立事务，不能从外层 NOT_SUPPORTED 推断整条下游调用永远不启动事务。事务挂起是资源从当前线程绑定中暂移，等结束再恢复，并非调用数据库 commit/释放 C0；JtaTransactionManager 及跨资源会有不同实现，本章不把本地行为套用所有管理器。

**以实际事务对象推演：** T0 begin RC，PC0 loaded stock42=10。Inner REQUIRED 声明 isolation=SERIALIZABLE、timeout=1、readOnly=true，默认参与 T0，PC0仍同一个，RC 不被改成 SERIALIZABLE，timeouts 与只读不重新创建物理边界。AbstractPlatformTransactionManager#setValidateExistingTransaction(true) 在 6.2.7 可对不匹配的明确隔离级别、内层非只读参与外层只读等情况报 IllegalTransactionStateException；并不是把所有内层属性动态重新应用，也不是验证所有 timeout。Outer 的传播/属性声明取决于业务用例；不能为了内层升级隔离误用 REQUIRES_NEW，失去扣减和日志原子性。

### 6.2 REQUIRES_NEW 为什么可能卡死连接池

假设 10 个请求线程均已实际获得 C1..C10（maxPoolSize=10），执行 outer(R1..R10) 写过各自不同业务行，进入 barrier 后同时调用 Audit.requiresNew()。内层真经代理；为日志新建独立事务需再借1个连接。初始 active=10 idle=0，所有 outer 挂起但仍持 C1..C10。时间线：

| 时刻 | 外层状态 | 内层状态 | 池 |
|---|---|---|---|
| t=0 | 10 个 T0 运行 | 尚无事务 | active10 |
| t=10ms | 10 个 T0 suspended，等各自内层返回 | 请求新 JDBC 连接 | active10, pending10 |
| t≈10ms+connectionTimeout（假设1000ms） | 因某内层 begin 超时抛错而恢复/回滚，或捕获后继续 | 一些超时，一旦 outer 释放连接其它可能推进 | 超时打破集体等待；不能保证全部同时失败 |

这是资源等待环：线程依赖内层、内层依赖空闲连接、全部空闲依赖外层返回。不一定是数据库死锁（数据库看不到待借连接的 Java 线程）。若 pool=11，且内层不依赖外层锁、都独立写新行，额外一个 C11 可以让内层依次完成，外层陆续归还资源；这只保证该理想场景存在推进机会，不是任意嵌套/突发的容量公式。若各内层再调用另一个 REQUIRES_NEW，或者 C11 内层等外层锁，仍可能卡住。要确保每个已收入请求能同时占 outer+inner 两连接的最坏并行上界，需2N（此例20）加上其他用例预算，现实数据库可能承受不了，优先删除不必要独立事务或限制外层 admission。下一节连接池容量计算包含整个实例群。

**连接充足也会造成逻辑死锁：** T0/C0 已锁 stock42，T1/C1 独立事务 UPDATE 同一行，需要 T0 释放锁；T0 Java 调用又等待 T1 返回。DB 的 wait-for graph 只有 C1→C0（C0 本身未等另一个 DB 锁），死锁检测未必识别应用层循环；lock_timeout/statement_timeout 能打断，设计应避免让 T1 改 T0 持锁的数据。若 T0 刚 INSERT order42 未提交，T1 普通 SELECT 在 RC 看不到它，引用该 parent 的日志 FK 也可能等待/失败；不要用未提交的父行做独立审计 FK。独立审计只记录 attempt 和稳定 requestId，或改为主事务中 Outbox/日志。

**PC 并非同步视图：** 外层加载 Stock42=10/v0，未修改；内层独立 T1 更新它为9/v1并提交，恢复外层后同一 PC0 的 find 仍可能得到10/v0。若外层随后按旧版本修改并 flush 将发生冲突（或在特定数据库隔离下 serialization failure）；不会因为恢复外层自动 refresh。读取、写入同一聚合尽量保持一个事务，并分清独立事务必须修改哪个对象。

### 6.3 NESTED 不是 REQUIRES_NEW 的廉价替代品

保存点（Savepoint）记录同一物理事务内可回滚到的边界。以 PostgreSQL 16、纯 JDBC/DataSourceTransactionManager 为例，初始 orders/log 都为空：

~~~sql
BEGIN;
INSERT INTO audit_attempt(id) VALUES (10);  -- 外层 A
SAVEPOINT inner_scope;
INSERT INTO audit_attempt(id) VALUES (20);  -- 内层 B
ROLLBACK TO SAVEPOINT inner_scope;         -- B 撤销
RELEASE SAVEPOINT inner_scope;             -- 删除保存点
INSERT INTO audit_attempt(id) VALUES (30);  -- 外层 C
COMMIT; -- 最终 {10,30}
~~~

若内层成功只 RELEASE，不 commit，外层最终 rollback，则 10/20/30 都不存在。REQUIRES_NEW 是 T1 独立提交，外层 rollback 后 B 可能仍保留（不依赖 T0 数据时）；NESTED 没有第二连接，也没有独立持久化。PostgreSQL 回滚到保存点也可释放其后取得的锁（不对其他数据库作相同承诺）；外层之前取得的锁仍持有。

Spring Framework 6.2.7 DataSourceTransactionManager 默认允许 JDBC nested，在支持 savepoints 的驱动中为嵌套 scope 创建保存点；JpaTransactionManager 的 nestedTransactionAllowed 缺省 false，JPA 规范不支持实体嵌套事务。即使显式置 true，保存点仅作用到 JDBC Connection，不能回退 EntityManager 缓存和对象图：PC0 内 stock=10，SAVEPOINT 后改到7并 flush→DB事务内7、PC内7/v1，rollback 保存点使 DB 回到10/v0，PC 可能仍是7/v1或记录脏状态。后续 find 返回7、flush 甚至可能冲突/错误重写，故不应使用 JPA nested 承诺局部实体级回滚。需要这类机制的 JDBC 短操作明确选同一 manager 与连接，避免混持脏 JPA PC；更常见是拆业务验证阶段和整体事务，失败重走整个用例。

编程式示例：独立 JDBC 应用用 org.springframework.jdbc.datasource.DataSourceTransactionManager、JdbcTemplate、TransactionTemplate（DTO/业务类省略）。外层与内层 template 必须共享同一个 manager/source，内层 setPropagationBehavior(TransactionDefinition.PROPAGATION_NESTED)，异常越过内层 template → 它回滚 savepoint 后由外层 catch。不要在 inner callback catch SQL 错误并返回成功，否则不会按预期回滚到保存点。外层若 catch 后仍抛异常，最终整事务撤销。第12节提供可运行的 SQL 保存点和有界资源实验；Spring/JDBC 真实嵌套需另行用目标 DB 验证。

## 7. 隔离、乐观锁与悲观锁

### 7.1 先把并发异常讲成时间线

ACID 的 Isolation 规定并发事务的可观察结果；MVCC（Multi-Version Concurrency Control，多版本并发控制）让读取者可依据事务或语句快照选择已提交版本，并不消除写写竞争。以下专用 PostgreSQL 16（默认 RC）。每个 T1/T2 都是独立连接，先关闭 auto-commit/BEGIN；普通 SELECT 非锁定读。区别 Java PC：以下是 SQL 层，不经过可能返回旧实例的 EntityManager.find。更完整数据库实现见本章开头交叉链接。

| PG16 隔离模式 | 普通 SELECT 的快照 | 不可重复读/幻读 | 其他边界 |
|---|---|---|---|
| READ UNCOMMITTED | PostgreSQL 按 READ COMMITTED 实现 | 可能 | 不会读其他事务未提交数据，与某些 DB 不同 |
| READ COMMITTED（RC） | 每条语句取得新快照 | 可能 | UPDATE 冲突等待后可重评 WHERE；旧绝对值覆盖仍可能丢失业务更新 |
| REPEATABLE READ（RR） | 第一次非事务控制语句建立事务快照 | 普通读不出现重复读差异/幻读 | 写同一行若快照后别人成功修改，可能 40001；仍可能 write skew |
| SERIALIZABLE | 快照+SSI（Serializable Snapshot Isolation）检查依赖 | 不出现成功提交的序列化异常 | 可中止某事务 SQLSTATE 40001，调用方必须重试完整事务 |

SQL 标准的最低保证与 PostgreSQL 实现不同：标准 RR 可以允许幻读，不能据此否定 PG16 RR 实测的快照行为。Spring Isolation.DEFAULT 使用 DB 默认；READ_COMMITTED、REPEATABLE_READ、SERIALIZABLE 等在新事务开始请求 JDBC 隔离属性，是否支持及如何实现由 driver/manager/DB 决定。

**不可重复读与幻读：** 初始化 stock(42,10,0)，不存在43；T1 在 RC BEGIN, SELECT available FROM stock WHERE id=42 →10, SELECT count(*) FROM stock WHERE available>=5 →1。T2 同一事务修改42为7/v1并插入43=8/v0，commit；T1 再次执行两 query →7与2。若将 T1 改 RR，且两个初始 SELECT 已建立快照，第二轮仍10与1（不提交写，直到 T1 结束）。若 T2 未提交，T1 RC 的普通 SELECT 也不能看到 T2 未提交的7/43，隔离不是「顺序读到谁取决于运气」。如果 T1 用 JPA find 两次且 PC 未清空，第二次可能仍返回旧 managed 10，即使 DB RC 已可见7；用原生 SQL、新 PC 或明确 refresh 测量数据库行为。

**丢失更新**：T1/T2 均读10，分别计算7/6，随后 SQL UPDATE stock SET available=7/6 WHERE id=42，RC 中第二条可能在第一条释放行锁之后仍满足 WHERE id=42，覆盖第一条，最终6而非3。这与 DB 行锁实际存在不矛盾；DB 不知道 Java 计算依据过时。版本条件或数据库原子扣减解决这个具体问题。PG16 RR 中第二个 UPDATE 若行已被快照后并发事务改动并提交，可能得到 40001 而不是覆盖；仍需完整事务重试，不可只捕获异常重发 SQL。

**写偏差（Write Skew）**：假设 duty 表两个医生 A/B，on_call=true,true；业务约束至少1人在岗。两个事务均用 RR，T1 SELECT count on_call=2，T2 同样2，T1 UPDATE doctor A=false，T2 UPDATE B=false，各行 @Version 独立且无写写竞争；两者可提交，最终 false,false，违反跨行不变量。把两者改 SERIALIZABLE（所有参与者遵守），PG SSI 观察读写依赖环，至少一个事务中止；成功的一方使在岗仅1个，失败方新事务再查 count=1，不执行下班。另一方案是让所有参与者先锁同一个 duty_group 行，再在 RC 下重新查 count，或用单个汇总状态/DB 约束建模；每个医生行仅有自己的版本无法表达整组约束。若在 RR 中先取协调行锁但快照已建立，锁后读未必是刷新后的最新快照，需根据 DB 选择正确事务与重试策略。

### 7.2 乐观锁如何处理失败

@Version 是实体乐观并发检查；JPA 允许具体版本更新/异常时点依 provider（第4节）。LockModeType.OPTIMISTIC 可要求版本检查，即便只是读取实体作业务判断；OPTIMISTIC_FORCE_INCREMENT 可以请求推进版本以协调参与该版本协议的其它事务，通常不要求立刻取得数据库悲观锁，具体增量时点看 provider。单实体 version 不自动随所有子行变化推进（关系拥有方、版本参与的状态和 provider 有关），跨聚合不变量必须明确协调对象。

对于热点更新，用数据库单条条件更新而非 Java 读-改-写，可使冲突者等待后重评余额。以下 Repository 方法在已有应用 service 写事务中执行（Spring Data 3.5）：
~~~java
@Modifying(flushAutomatically=true, clearAutomatically=true)
@Query("""
   update Stock s set s.available=s.available-:quantity,
       s.version=s.version+1
   where s.id=:id and s.available>=:quantity
   """)
int reserveAtomically(@Param("id") Long id, @Param("quantity") long quantity);
~~~
声明需要 @Transactional（在 service 或显式 repository），@Modifying 本身不会创建事务，调用前验证 quantity>0。Spring Data 的 @Modifying 默认 clearAutomatically 和 flushAutomatically 均为 false；设 true 会先 em.flush()（所有 pending 变更可能同步），再 executeUpdate()，最后清空整个 PC，不只 Stock。若 unrelated managed 实体被 clear，后续修改它不再跟踪。这样写用例最好短且独立，避免从有未完成对象图的上下文突然进入 bulk。

具体 RC：库存10/v0，T1 原子扣7返回1行，在 commit 前 T2 扣6等待。T1 commit 后 T2 重评 available>=6，3不足→返回0，最终3/v1；若 T2 扣2则1行最终1/v2；若 T1 rollback，T2 可按原始10扣6，最终4/v1。没有两个 SELECT+绝对值覆盖窗口。0 行可能不存在或不足；需要精确同一时点错误分类时可先锁定记录或设计返回协议，不用事后 SELECT 猜绝对原因。若换 RR/SERIALIZABLE，发生冲突时不保证返回0，可能 40001，需要完整重试。

批量 JPQL 更新本身不自动检查每个实体旧 @Version 或增加版本（这里显式 +1），不会像普通 managed 实例 update 一样触发所有实体回调。它保护余额约束，不代表用户编辑要求的 expectedVersion；需严格版本 API 可以另加 WHERE s.version=:expected。若执行 bulk 前 PC 已有42=10/v0，bulk 直接改至7/v1，未 clear 时 find 可能仍10，随后普通修改可能基于旧快照 flush 失败或在无版本时覆盖；clear/refresh/隔离写用例才是机制性解决，清空前要决定未同步修改怎么处理。独立任务或原生写也遵循同一协议。

**重新尝试单位是事务，而非 SQL。** 版本失败/40001/40P01（deadlock_detected）在 DB/ORM 上已可能令旧事务无法提交。外层协调器处于无事务入口，调用另一个 Bean TransactionalStockService.reserve，每次失败等代理结束，再重试新事务、重读、检查余量/幂等键。最多例如3次、退避（20ms、40ms 加抖动，受总 deadline），仍失败则返回可重试冲突/错误；不要在同一个 @Transactional 方法内部循环 save。对于 SQLSTATE 23505 唯一键错误，可能是业务重复键，按明确协议在新事务查已有记录，不将所有约束错误视为暂态。对于乐观用户编辑，expectedVersion 的业务语义通常禁止自动覆盖，返回409/412按契约，由用户确认。对未知 commit 状态先查业务 key，不无条件重试非幂等付款/通知。

### 7.3 悲观锁适合短临界区，不适合长业务流程

JPA 的 LockModeType.PESSIMISTIC_WRITE 要求 provider 对实体取得排他式数据库锁语义（不一定阻止 MVCC 普通快照读）。Spring Data JPA 可用：

~~~java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select s from Stock s where s.id=:id")
Optional<Stock> findForUpdate(@Param("id") Long id);
~~~

imports jakarta.persistence.LockModeType、org.springframework.data.jpa.repository.Lock、@Query、@Param。调用时必须有活动事务；否则可能 TransactionRequiredException。PostgreSQL 16 典型 SQL 为 SELECT ... FOR UPDATE（Hibernate 方言可能选择相应变体）；T1 取得 stock42 锁后读10、扣7、flush/commit，T2 SELECT FOR UPDATE 等待（普通 SELECT 仍可读旧已提交10）；RC 下锁取得后 T2 可以看到更新后的3，再判断 reserve(6) 不足。PESSIMISTIC_READ 通常共享锁语义、实际 DB 如 FOR SHARE 变体，PESSIMISTIC_FORCE_INCREMENT 还推进 version；只有写业务并发需要才持锁，不能对所有读取默认锁定。

JPA lock timeout 提示 jakarta.persistence.lock.timeout（毫秒）是否生效、0（无等待）到具体 SQL 解释依 provider/DB；LockTimeoutException 表示特定锁等待问题、PessimisticLockException 可意味着事务级回滚，具体数据库失败语义必须检查，不能仅按 Java 异常名继续当前事务。PG16 NOWAIT 会使锁冲突立即报 55P03（lock_not_available）；SKIP LOCKED 可跳过竞争行用于队列领取任务，不能用于必须找到目标库存的普通业务读取，否则会把「锁住」误判为不存在。锁一般持有至事务结束；长 HTTP 等待会放大串行队列。

**死锁时序（PostgreSQL，A=42/B=43 都存在）：**
~~~text
T1 BEGIN; SELECT ... WHERE id=42 FOR UPDATE;  -- locks A
T2 BEGIN; SELECT ... WHERE id=43 FOR UPDATE;  -- locks B
T1 SELECT ... WHERE id=43 FOR UPDATE;         -- waits B -> T2
T2 SELECT ... WHERE id=42 FOR UPDATE;         -- waits A -> T1
DB detects cycle -> abort one (SQLSTATE 40P01), release victim locks;
other transaction continues, caller of victim must restart entire tx.
~~~
不要假定 T2 必是受害者。将所有业务按主键升序锁 [42,43]，T2 会先等 A 就不会持 B 等 A，消除这个具体循环（不能证明系统无任何其它死锁）。精确主键访问可减少无关扫描，但具体锁范围还涉及计划、表约束、触发器、产品实现；PG16 的 SELECT FOR UPDATE row locks 与其他 DB 的 gap/next-key lock 不等价。Java synchronized 仅保护该 JVM 的参与者，另一个实例仍能更新数据库。并发正确性依数据库约束/协议，幂等请求仍需独立保证。

**选择的数字条件：** 冲突低、同一 row 更新每100次只有少量重试且不涉及外部副作用，可用 @Version 保留对象模型。若100请求/s全打同一库存行，每个持写锁平均20ms，单行串行上界约50/s，无论 pooled connections 增至多少都不能稳定承载100/s；短条件更新若将持锁缩至5ms，理想上界约200/s（仍需实测）。若每个请求需多个互相依赖的库存/订单行，短悲观锁、顺序锁定或事务级 SERIALIZABLE 更适合；必要时按业务拆分争用热点，但不能拆散必须原子的约束。

## 8. 连接池：容量、等待与超时预算

### 8.1 连接是有限工作许可

DataSource 是连接工厂，HikariCP 持有已建立的物理 JDBC connection 与 PoolEntry（对应某个服务端会话）。业务拿到 Hikari ProxyConnection；close() 通常回收至池（实际连接可能因 broken/evicted 而关闭），并非每次 TCP disconnect。Hikari 6.3.0 getConnection：从内部 ConcurrentBag 借 entry，检查是否已驱逐或连接失活，必要时关闭丢弃并在剩余获取预算内重试，成功发包装连接并记录借用/泄漏任务。它不是 SQL executor，不保证 FIFO 公平或每次都访问相同 PostgreSQL session。ProxyConnection.close 会清 statement、处理未提交 dirty transaction 的 rollback、重置已知 connection 状态（autoCommit、readOnly、isolation 等）并 recycle；不要用池归还替代显式 commit/rollback。任意 session-level SQL（SET search_path、临时表/未解锁 session advisory lock）并不保证池自动清除，事务级设置优先 SET LOCAL，保证正确权限/隔离。

~~~text
IDLE (pool) -> borrow -> IN_USE (proxy)
     ^                    | SELECT / pending lock / wait in application
     |                    | COMMIT/ROLLBACK + proxy.close
     +------- reset/recycle (unless evicted/broken)
                            -> physical close -> new entry as needed
~~~

JDBC 独立任务正确资源关闭：try(Connection c=ds.getConnection(); PreparedStatement ps=c.prepareStatement("select available from stock where id=?")) { ps.setLong(1,42L); try(ResultSet rs=ps.executeQuery()){...} }。在 Spring 管理的 JDBC 事务内优先 JdbcTemplate，它通过 DataSourceUtils 等获取/释放事务绑定资源；若手写 DataSourceUtils.getConnection，必须用对应 releaseConnection 而不是直接 close 可能仍属当前事务的物理连接。不要将连接返回给 Controller 后长时间持有；Streaming ResultSet 必须保持可消费的连接，并在正常/异常/提前结束路径关闭。

**容量预算从 DB 倒推。** 假定数据库 max_connections=200，保留管理/维护等40，应用安全会话上限160（假设已测），10实例各最多12，滚动升级最多12实例，则12×12=144，剩16留给批处理/其他池。若每实例再加一个 reporting pool 6，则12×(12+6)=216>160，不能用「每个池都只有12」来辩解。若同时运行4批任务各占2、监控4条，合计156仍小于160但余量4；数据库 CPU/IO 实际可接受并行 SQL 可能远小于160，不应直接令所有会话都运行重查询。

Little's Law 在稳态 L=λ×W。100 SQL事务/s、平均借连接持有100ms => 平均在用10（而非池必须等于10）；若慢锁使平均持有500ms，则需50个在用才能同速，pool size12 的理想吞吐仅12/0.5=24/s，入口仍100/s，缺口76/s 最终超时/拒绝。将应用从10扩容为20实例但 DB预算固定，实例连接份额必须下降，总容量不会凭实例数翻倍。线程池/虚拟线程可让更多调用者等待池，不改变连接供给；需要业务 admission/有界队列，避免每个 request 持连接同时等另一个池（第6节）。

### 8.2 HikariCP 参数各管哪一段

Boot 3.5.0 管理 HikariCP 6.3.0。教学 properties（单位毫秒，与生产值无关；若选固定池12而非弹性，minimum-idle=12，idle-timeout 不用于缩池）：

~~~properties
spring.jpa.open-in-view=false
spring.datasource.hikari.maximum-pool-size=12
spring.datasource.hikari.minimum-idle=4
spring.datasource.hikari.connection-timeout=1000
spring.datasource.hikari.validation-timeout=500
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1500000
spring.datasource.hikari.keepalive-time=120000
spring.datasource.hikari.leak-detection-threshold=5000
~~~

| 参数 | HikariCP 6.3.0 行为 | 错误理解 |
|---|---|---|
| maximumPoolSize=12 | 物理 pool size 上限（含借出/空闲） | 不是每秒12 SQL，也不是限制所有应用实例 |
| minimumIdle=4 | 尽力维护4空闲，繁忙时扩至12；未设通常等于 maximum | 并非仅允许4活跃；不保证任意时刻已建好4条 |
| connectionTimeout=1000 | 申请池连接超过获取预算抛 SQLTransientConnectionException 等，不是 SQL 超时（最低250ms） | 不是物理 TCP connectTimeout；不取消已借连接的 SQL |
| validationTimeout=500 | 连接存活检测预算，需小于 connectionTimeout、最低250ms | 不是每次 query 强制校验，更不验证业务正确 |
| idleTimeout=600000 | 超过 minimumIdle 的闲置连接可在约10min后回收；后台调度带偏差 | 固定池时不收缩；active 不被当 idle |
| maxLifetime=1500000 | 单物理连接寿命约25min，带负向抖动；in-use 标记退休、归还时关闭 | 不是事务或语句超时，不能杀死长查询 |
| keepaliveTime=120000 | 只对 idle 连接做存活检测（reserve/check/return）；非0 须小于 maxLifetime，最小30s | 不给正在执行查询的连接做 keepalive，不保证穿过任何 proxy |
| leakDetectionThreshold=5000 | 借出超过约5s 记录疑似泄漏调用栈；归还可记录 recovered | 不强制回收，也可能是合法长事务/锁等待 |

最小/默认值仅以指定版本，实际 Boot/driver 默认可能覆盖。HikariCP 6.3.0 内置 connectionTimeout=30s, validationTimeout=5s, maxLifetime=30min, keepaliveTime=2min，max pool 默认10（未配置时），不是建议照搬。若数据库 proxy 对连接硬寿命30min，设置25min使常态轮换早于硬切断，但 active 连接仍可能超过25min直至业务结束，驱动/DB 超时仍需配置；若基础设施 idle kill=90s，keepalive=120s 不足以避免，选择小于该 idle threshold 的策略或允许清理并监控重建。不要无视 DBA 的 idle 策略。

**小池确定性推演：** maxPool=2，C1/C2 均已借，任务 A t=0 持 C1 100ms，B持 C2 300ms，任务 C t=20 请求、connectionTimeout=250ms。如果无其它竞争且归还有效，t=100 C 得 C1（等80ms）；D t=30 请求，若 C 再持250ms，D 等到 t=280超时，虽 B t=300将归还也无济于事。改 D timeout=500ms 可 t≈300获 C2，但 HTTP deadline 若是200ms则请求早已失败，应控制剩余预算。Hikari 实际不承诺等待者 FIFO、这里假定 C 先得到 C1；如果调度使 D先得到 C1，C可能超时，容量与超时机制不变。不要将瞬时活跃度低当作过去排队不存在。

### 8.3 连接池耗尽的排查顺序

教学故障：服务10实例、每实例 max12，p95 获取连接从2ms变900ms，HTTP timeout 增加；Actuator/Micrometer（已正确接入）观察其中实例 active=12 idle=0 pending=40，数据库CPU仅20%。从下列互相区分的观测推断：

| 观测 | 验证路径/反证 | 具体处理 |
|---|---|---|
| 获取超时、pending 上升，PG 大量 wait_event_type=Lock | pg_blocking_pids 查阻塞者，事务开始时间和 SQL；若 blocker 持锁等外部 API，SQL很短也保持锁 | 缩短事务、统一锁顺序、取消/终止需按运维授权，限制请求；增池只增加竞争 |
| 数据库大量 idle in transaction、长 xact_start | Java thread dump 看持连接时在 HTTP/CPU/文件；追踪 service boundary | 移远端等待出事务，用短状态转换或 outbox |
| Java 大量 getConnection() 等，外层在 requiresNew begin 等内层 | 检查 trace 中 suspend、同批外层连接池占满；PG可能只是各会话空闲 | 减少嵌套、入口并发与池配额，修相互依赖 |
| active 长时间不降且高 leak log | 借出栈、归还日志、stream/result close；合法慢事务也会告警 | finally/TWR/事务清理，测试异常路径 |
| total < max，创建物理连接失败 | 驱动认证/DNS/TCP/数据库 max_connections；Hikari 获取超时可能是无法填池 | 修配置/网络/数据库会话预算，不盲加 max |
| DB 执行计划错误，大量 I/O | 活跃查询、EXPLAIN ANALYZE 仅在受控只读/测试条件；不能对生产写随意执行 | 索引/SQL/分页、限制扇出，先缩短 service time |

在授权的 PostgreSQL 测试环境使用只读诊断（实际字段查询结果受权限影响，避免在日志泄漏 SQL/个人数据）：
~~~sql
SELECT pid, state, wait_event_type, wait_event,
       now()-xact_start AS tx_age, pg_blocking_pids(pid) AS blockers
FROM pg_stat_activity
WHERE datname=current_database() AND pid<>pg_backend_pid()
ORDER BY xact_start NULLS LAST;
~~~
Micrometer 常见 hikaricp.connections.active/idle/pending/max、hikaricp.connections.acquire、hikaricp.connections.usage、hikaricp.connections.timeout（命名随监控后端转换）；不能把 acquire duration 与 usage duration 混淆。使用 request trace 与 pool name、SQL duration、实际事务时长做关联，所有实例聚合查看预算；滚动发布若创建额外两个实例也需算。修复后在等到达率下重放慢锁、长事务、异常取消，比较等待时长、持有时间、p99、错误率、DB并发和积压是否收敛，不以仅「超时没发生」为成功。

## 9. Open Session in View、DTO 与批处理

OSIV（Open Session/EntityManager in View）在 Web 请求渲染期间保持 PC 可用，Boot 3.5.0 Servlet JPA 自动配置在未明确设置时通常默认开启（OpenEntityManagerInViewInterceptor，有限条件）；设置 spring.jpa.open-in-view=false 关闭，不代表 WebFlux 有相同自动配置。它不是把业务事务延长到整个 HTTP 请求，也不能保证业务读取一致快照。

**状态演示：** T0 service 查订单10（lines lazy），commit 并返回实体。在 OSIV=true 下，仍有请求级 PC，Jackson 序列化访问 lines 可能发 SELECT（常见事务外自动提交读），此时另一个事务可能已增加明细——返回 order snapshot 与 lines 读取时点不同。50订单、各不同 customer：序列化时出现 N+1，并额外占用/借用连接，service metrics 可能只有一次 SQL，而请求实际51次。关 OSIV，service PC 关闭，未初始化关系序列化将 LazyInitializationException。正确修复不是盲开 OSIV 或在 entity 上全局 EAGER，而是在 service @Transactional(readOnly=true) 内按用例 fetch/projection 并映射 DTO：
~~~java
@Transactional(readOnly=true)
public List<OrderSummary> list() {
    return repo.listSummaries(); // 第3节 DTO query，无需要额外 LAZY 加载
}
~~~
需要完整编辑对象时先按 graph/两段查询抓取再映射，DTO 只允许字段、避免双向递归和敏感属性泄漏。事务结束后序列化 DTO 不会触发实体 SQL（除非 DTO 自己持 Entity/proxy 等，设计上避免）。判断一致性需问 DB 隔离；关闭 OSIV 自身不会使多个 RC 语句共享快照。

**批处理两个不同的边界：** flush 发送 pending SQL，clear 释放 PC 对实体跟踪引用，commit 决定事务原子性/锁与资源释放。假设要插入10000条 import row，每条跟踪实体+快照估算1KiB，单事务不 clear 将仅对象跟踪留存约9.77MiB，实际还包括集合/字符串等；百万行则仅这一项约977MiB。每50条 flush/clear 可令 PC 管理约50个新实体（仍需释放应用自身保留的 list 引用），但 DB 事务如果整个批次不 commit，WAL/锁/连接仍持续占用，失败全部回滚。分批 commit（每1000）缩短事务、改变业务原子性：第3批失败，前两批2000条已存在，需要从已提交 checkpoint 恢复、以稳定业务键去重，不能把重启当全量无副作用。

示例（Boot Hibernate 6.6，实体 ImportRow 以业务键为主键且无其他图，服务外层 coordinator 无事务）：
~~~java
// 每次外部调用只处理最多1000条，checkpoint 与数据同事务提交
@Transactional
public void importChunk(List<InputRow> chunk, long nextOffset) {
    for (int i=0; i<chunk.size(); i++) {
        em.persist(new ImportRow(chunk.get(i)));
        if ((i+1)%50==0) {
            em.flush();
            em.clear();  // 之前对象 detached，不再靠它们的 dirty checking
        }
    }
    em.flush();
    em.clear();
    // 重新加载当前 checkpoint，校验 expectedOffset，更新进度
    advanceCheckpoint(nextOffset);
}
~~~
约束是相同批次只由一持有者推进（DB唯一/版本 checkpoint CAS），若重跑要先查持久 checkpoint、幂等导入；上段省略 DTO 和 checksum/校验细节，非可直接生产程序。em.clear 没有释放数据库已经取得的锁，也不结束事务；未 flush 就 clear 可能丢失插入/更新。saveAll 可创建一个返回 list 保存所有对象引用，不自动保持固定内存。JDBC batch 是减少网络往返的机制，Hibernate 的 spring.jpa.properties.hibernate.jdbc.batch_size=50、hibernate.order_inserts=true、hibernate.order_updates=true 等可帮助相同 SQL 分组；实际批次受生成策略、实体类型、驱动、SQL shape 等限制。IDENTITY 主键 Hibernate 6.6 通常禁用 insert batching（需要立即获得 id）；用 SEQUENCE/分配策略可评估 batching，但需数据库支持和正确序列配置，不能以最少 SQL 条数代替吞吐测量。

**批量 JPQL/SQL：** 第7.2节 @Modifying 直接更新数据库，不同步已有 PC snapshot，不逐一调用 @PreUpdate/@PreRemove/cascade（DB 触发器另论），版本也须显式维护。JPA 规范规定 bulk 更新后的 PC 不自动同步；二级缓存/查询缓存的失效由 provider 针对其所知的查询空间处理，原生 SQL/外部写数据库的路径不能认为自动正确失效。一个 million-row 状态更新若必须执行逐实体审计回调，不能单独换 bulk；可用明确审计表/数据库约束/事件处理改变实现并验证一致性。对于大报表/导出可用 projection, JDBC fetchSize/游标（PG驱动的服务器游标依事务等设置），避免把一个无限 Stream 暴露给 Web：消费期连接被持有，必须 close，按有界批与恢复协议设计。

## 10. 完整面试回答与追问

以下均为本章设计的面试练习题，不代表任何公司的官方真题。

### 10.1 “JPA 的性能问题怎样排查？”

可表达的回答：“我按用例采集 SQL 次数、耗时、结果行数和事务持连接时间，先确认是 N+1、单条慢查询还是对象图过大。列表读取可用 DTO Projection，编辑用例按需 Fetch Join 或 Entity Graph；集合抓取与分页分开设计，避免行乘积。关闭隐式 Web 懒加载后在服务边界映射 DTO，并通过真实数据规模验证执行计划和连接等待，而不是把全部关系改为 EAGER。”

追问：“一条 SQL 是否一定比十条好？”答案：不是。一条连接多个集合可能返回巨大笛卡尔展开，网络和组装成本更高。目标是满足延迟、资源与正确性预算，不是单独最小化查询条数。

### 10.2 “为什么 catch 异常后事务仍回滚？”

可表达的回答：“外层捕获 Java 异常不会清除物理事务的 rollback-only 状态。内层 REQUIRED 与外层共享资源，内层失败可能已经使事务不能提交；最终代理提交时报告 UnexpectedRollbackException，避免调用者误以为成功。我会终止失败用例，在新事务中执行允许独立的记录或重试，同时确保独立记录不被误称为业务成功。”

追问：“换 REQUIRES_NEW 就行吗？”答案：只有独立提交符合业务意图时才合理。它可能多借连接、等待外层锁，也看不到外层未提交数据；必须重新设计数据依赖与容量，不能作为通用异常补丁。

### 10.3 “怎样保证库存不超卖？”

可表达的回答：“我先定义单商品库存非负与重复请求不重复扣减。可用 @Version 在更新时检测竞争，并在新事务有限重试；热点可比较原子条件更新或短悲观锁。扣减与预留记录同事务提交，业务请求键有数据库唯一约束。远端通知通过 Outbox 可靠发布，重复消息按业务键去重。单行版本不自动保护跨商品总额度，也不提供远端原子提交。”

追问：“查询后在 Java if 检查数量为什么不够？”答案：两个事务可以同时读到相同余量，检查都通过。必须使检查与写入由数据库并发协议协调，例如带版本或余量条件的更新，或持锁后检查。

### 10.4 “连接池越大越好吗？”

可表达的回答：“池是数据库工作许可，大小要按数据库安全并发和所有实例总预算分配。我会先测持有时间与等待，排除长事务、锁、泄漏和嵌套新事务，再调整池。扩容实例和滚动发布都要算进去；过大的池可能把应用排队转移到数据库，反而拉高尾延迟。”

追问：“CPU 不高为什么连接满？”答案：连接可以在等锁、网络或事务内慢 API，不一定在计算。应看会话等待与借出堆栈，不能用 CPU 低推断数据库有无限余量。

### 10.5 给定 PC 状态，什么时候真正发 SQL？

**考察：** 同一 T1 中 find(42) 得到10，a.reserve(3)，然后 a2=em.find(42)，a2==a 吗？flush、detach、commit 怎样影响 DB？如果调用 saveAndFlush 后第三方立即收到通知，可能产生什么？

**答：** 同一 PC 按实体身份复用，a2 通常就是 a，读到7，尚未保证 SQL 已更新。flush 将变更同步，可能验证 @Version、约束并取得锁；未提交数据其它 RC 事务普通读仍看不到。若先 detach 且未 flush，未同步修改不再受追踪；若先 flush 再 detach，已执行 SQL 仍留在 T1，之后 rollback 可撤销。commit 正常完成才确认持久结果；第三方通知若在 flush 后而 T1 rollback，外部已发生副作用无法撤销。可靠通知使用同事务 outbox。

**追问：** 再次执行 JPQL 查询必然无 SQL 吗？不，数据库可能需查询匹配的身份，即便返回 managed a；AUTO 下还可能先 flush 相关修改。二级缓存/查询缓存与 PC 是不同机制。merge 的返回值为何关键？detached x 被复制进管理实例 y，修改 x 不自动写入；用 y 或重新加载更新，版本检查可能在 merge 或 commit 失败。

### 10.6 关系拥有方、集合 fetch join 与分页

**考察：** Order.lines mappedBy="order"，只 add 新 Line 到 List 而未设置 line.order，会不会更新正确 FK？订单10有3条明细、20有2条，用 JOIN 后 LIMIT 2 为什么错误？

**答：** owning side 是 Line.order，外键值读该字段。inverse collection 单独 add 可能触发级联 persist，但行 FK 没设、NOT NULL 失败或关系缺失；领域方法维护两边。分页 JOIN 后2条物理行都是订单10，无法同时保证2个订单和完整集合；Hibernate 可能退回全结果内存分页。先 page IDs [10,20]，再查询完整集合并恢复顺序。若连接两个集合 each 10/4，单父最多40行，去重对象不减传输量。

**追问：** 将 LAZY 全设 EAGER 是否修复？EAGER 只保证及时获取，不承诺单 SQL；50不同客户可触发51次查询。DTO 列表避免实体图，编辑用例 fetch graph；真正验证物理行数和 SQL。若两阶段查询之间删除20，RC 第二条可缺20；业务如要求一致快照，PG RR 同事务提供一致视图但需管理时长。

### 10.7 自调用、REQUIRES_NEW、保存点的 API 推演

**题：** Outer @Transactional 含 this.audit() 标 REQUIRES_NEW，然后抛 RuntimeException。审计记录会提交吗？改成调用独立 Bean 的同名代理方法呢？若改 NESTED 呢？

**答：** self-call 绕过事务拦截器，审计的 REQUIRED repository 仍在 T0，回滚无记录；跨 Bean REQUIRES_NEW suspend T0、创建 T1 独立 PC/连接，审计若成功提交不受 T0 后续回滚影响。NESTED 对支持的 JDBC manager 使用同一连接的 SAVEPOINT，内层正常结束不成为独立提交，外层 rollback 会撤销它；JPA 本身没有实体嵌套支持，JpaTransactionManager 默认 nested false，不能通过打开开关让 PC 对象也回退。

**追问：** 独立审计可不可以读外层刚 INSERT 的未提交订单？PG RC 普通 SELECT 看不到；FK 检查可能等/失败；若 T1 要更新 T0 已锁住的行，它会等 T0，应用层 T0 又等 T1，DB 死锁检测未必识别环。应只记独立 attempt，不引用未提交数据，或将成功记录放主事务。连接池 10 线程都持外层再借独立连接会耗尽，与 SQL 死锁不同。

### 10.8 同一数据，两种隔离级别、不同正确结果

**题：** 两医生 A/B 在岗，T1/T2 都查 count=2、分别把本人置 off duty，行各有 @Version。PG16 RR 能保证至少一个在岗吗？SERIALIZABLE 呢？

**答：** RR 的同一事务快照没有幻读，但两个事务写不同的行，均可能提交，版本各自成功，产生 write skew。SERIALIZABLE SSI 发现相互依赖的并发结果不能按任一串行顺序出现，可能中止一方（40001）；失败方完整重试，新快照查 count=1，不执行下班。选择锁共同 duty_group 行并在 RC 重检查也可协调此不变量。若跨多个数据库，单库隔离不适用，这不是本章要解决的范围。

### 10.9 连接池参数与事故定位

**题：** Hikari max=12、active=12、pending=40、PG CPU低、pg_stat_activity 大量 idle in transaction；把 max 改60或 maxLifetime改短是否会治本？如果 connectionTimeout 1s，已借连接的 SQL 会1s取消吗？

**答：** 不能。active 表示已借，idle in transaction 说明连接在开放事务中等待下一命令，检查 Java 是否在外部 API、等待内层、处理结果或忘记归还。maxLifetime 到期通常只对在用 entry 标退休，归还后关闭；connectionTimeout 只限制借连接，不影响已运行 SQL。用 PostgreSQL lock/statement timeout、JDBC 驱动超时、短事务、admission、总连接预算控制。额外48条连接可能放大锁争用和 DB 会话开销。先跟踪阻塞者、事务时长/pool acquire 与 usage，再重放原故障。

## 11. 扫雷自测与推理答案

### 11.1 saveAndFlush 返回后是否可以告诉第三方业务已提交？

不能。flush 发送 SQL，但事务仍可回滚，提交还可能失败。可靠外部通知宜用同事务 Outbox 并在提交后发布；只靠提交后内存回调也有进程崩溃丢通知的窗口。

### 11.2 merge 后修改传入 detached 对象，为什么没有写入？

merge 返回托管副本，原对象仍 detached。后续修改原对象不必然受脏检查跟踪。应使用返回实例或更清楚地加载当前托管实体、应用允许字段，避免整图合并的覆盖与级联风险。

### 11.3 全部 EAGER 能否避免 N+1 与懒加载异常？

它可能减少某些延迟访问，却不保证单 SQL，还可能扩大图与额外查询。正确方法是用例级抓取/投影和事务内 DTO 映射，实际测查询数、结果规模及执行计划，而不是全局提前加载。

### 11.4 外层 REQUIRED 内层 REQUIRED 设置更高隔离，为何未实现目标？

两者通常加入同一物理事务，隔离已由外层决定；内层声明不自动重建事务。应在真正创建事务的边界设置合适属性，或启用不兼容属性验证；不能为“升级隔离”随意独立提交破坏原子性。

### 11.5 池有 10 条连接，10 个外层事务都调用 REQUIRES_NEW，会怎样？

若外层均已占连接且内层也需要连接，就没有可借连接；所有请求可能等到超时。外层挂起不会释放已有锁/资源。要减少嵌套独立事务、核对业务依赖并重新预算，不能只无限加池。

### 11.6 @Version 是否同时解决请求重复和跨行约束？

不能。它主要检测参与版本协议的实体竞争。相同业务请求两次顺序执行仍可两次成功；跨行条件也可能写偏差。分别需要幂等请求键/结果记录以及覆盖完整不变量的锁、约束或隔离策略。

### 11.7 关闭 OSIV 后序列化报错，应重新打开还是改服务？

应先补服务层抓取与 DTO 映射，使输出不再依赖已关闭上下文。是否保留 OSIV 是明确的边界决策，不能仅以消除异常为由保留隐式 SQL；也不能关闭后不做配套测试。

### 11.8 乐观锁失败后在原事务循环 save 是否可靠？

不可靠。当前事务/上下文可能已失败，旧实体状态也不能代表最新数据库。应结束失败事务，在外层重试协调器中新建事务、重读并重新判定，限制次数；用户编辑冲突有时应直接告知，不应自动覆盖意图。

### 11.9 readOnly=true 是否能保护数据库免受写入？

不能视作权限控制。它主要表达意图与可能的优化，具体限制取决于实现。需要数据库账号权限、应用授权和测试共同约束；不得通过只读标记绕过安全设计。

### 11.10 没有 @Version 的手工 assigned id，save 会先 persist 还是 merge？

没有非 primitive 类型的 @Version 属性时，默认新实体检测回退到 id；id=42 非空通常走 merge。merge 即使最终 INSERT 也不能保证无 SELECT，它不是 SQL upsert。用正确 @Version/Persistable 或明确 persist，避免错误把已存在对象当 new。

### 11.11 同一事务中先 find 库存10，再执行 @Modifying UPDATE，find 仍显示10，数据库已经7，为什么？

bulk DML 直接更新数据库，不同步 PC 内对象。clearAutomatically=true 会使所有 managed 实例 detached，先 flush 避免丢未同步修改，然后重新加载；若使用版本+1，旧对象写入可能冲突。不能用一级缓存值判断 bulk 是否执行成功。

### 11.12 PostgreSQL RR 同一个 WHERE 条件读两次没有幻读，所以足以保护跨行约束吗？

不够。RR 快照阻止普通读幻读，但两事务写不同的行仍可 write skew；用共同协调行/数据库完整约束或 SERIALIZABLE，并处理事务中止重试。行版本不覆盖读到的其它行。

### 11.13 连接池 maximum=12，实例10，滚动升级最多12实例，每个新增 reporting pool 6，DB预算160，配置是否安全？

不安全：12×(12+6)=216，高于160，即使平时 pool 没全用，也不能作为最大容量保障。分配总额时还要为管理、批任务、迁移或其它服务预留连接，并测数据库可持续运行 SQL 的并发上限。缩短持有时间往往比增加池有效。

### 11.14 每50条 em.flush()/clear()，处理10000行后前9000是否已经提交？

没有必然提交。flush 把 SQL 发出、clear 脱管，但如果仍在同一个物理事务，最后一次失败 rollback 会撤销全部10000条。若每1000行独立事务，前九批可已提交，重启必须按持久 checkpoint、唯一键和一致业务策略恢复。批量 JPQL 也不逐行触发所有实体回调。

### 11.15 Service 返回 DTO 后还能因为 commit 失败向调用者抛异常吗？

能。代理要先 flush/commit，之后才把正常结果返回给外部 caller。字段校验、版本更新行数、数据库 deferred constraint、连接错误都可能在这个阶段暴露。要捕获该阶段异常需在代理外或显式 template 结束处；不要因内部 return 正常就通知第三方成功。

## 12. 验证方案与执行边界

### 12.1 本次实际执行：本地 SQL 不变量与连接许可模型

当前环境有 Python 内置 SQLite 3.55.0 和 OpenJDK 21.0.13.1，无 Maven/Gradle、Spring/Hibernate/HikariCP 依赖及 PostgreSQL server。下面两份实验均已实际运行成功（退出码0）。它们验证数据库 SQL 谓词/rollback/保存点/重复业务键，以及外层持有许可时内层获取的容量关系；**不证明 PostgreSQL MVCC/行锁、Spring 代理或 Hikari 算法已经集成测试通过**。所有框架代码均为静态检查、预期行为为推演，未运行。

将以下保存为 lab.py，用 python lab.py 执行。仅使用内存 SQLite，不连接用户数据库。版本实验模拟两个调用者先持相同旧值，再依次执行条件 SQL；不是两个真实并发事务。与 PostgreSQL 的语法/锁实现区别不能抹去。

~~~python
import sqlite3

# In-memory SQLite only: no concurrent PostgreSQL locking semantics.
db = sqlite3.connect(":memory:", isolation_level=None)
db.executescript("""
CREATE TABLE stock(id INTEGER PRIMARY KEY,
  available INTEGER NOT NULL CHECK(available>=0),
  version INTEGER NOT NULL);
CREATE TABLE reservation(request_id TEXT PRIMARY KEY,
  quantity INTEGER NOT NULL CHECK(quantity>0), stock_after INTEGER);
CREATE TABLE audit_attempt(id INTEGER PRIMARY KEY);
INSERT INTO stock VALUES(42,10,0);
""")

def state():
    return db.execute("SELECT available,version FROM stock WHERE id=42").fetchone()

# Simulate two callers holding an old read value, submit their writes sequentially.
a = b = state()
assert a == b == (10,0)
sql = "UPDATE stock SET available=?,version=version+1 WHERE id=42 AND version=?"
db.execute("BEGIN")
assert db.execute(sql, (a[0]-7,a[1])).rowcount == 1
db.execute("COMMIT")
db.execute("BEGIN")
assert db.execute(sql, (b[0]-6,b[1])).rowcount == 0
db.execute("ROLLBACK")
assert state() == (3,1)
print("stale-version: second update=0, stock=(3,1)")

db.execute("UPDATE stock SET available=10, version=0 WHERE id=42")
def reserve(q):
    assert q > 0
    return db.execute("""UPDATE stock SET available=available-?,version=version+1
        WHERE id=42 AND available>=?""", (q,q)).rowcount

assert reserve(7) == 1 and reserve(6) == 0 and state() == (3,1)
print("conditional: 7 accepted, 6 rejected, stock=(3,1)")

db.execute("UPDATE stock SET available=10, version=0 WHERE id=42")
db.execute("BEGIN")
assert reserve(3) == 1
assert state() == (7,1)
db.execute("ROLLBACK")
assert state() == (10,0)
print("rollback: uncommitted (7,1) -> (10,0)")

def request(key, q, crash_before_commit=False):
    db.execute("BEGIN")
    try:
        inserted = db.execute("""INSERT INTO reservation(request_id,quantity)
            VALUES (?,?) ON CONFLICT(request_id) DO NOTHING""", (key,q)).rowcount
        if not inserted:
            qty, after = db.execute("""SELECT quantity,stock_after
                FROM reservation WHERE request_id=?""", (key,)).fetchone()
            if qty != q:
                raise ValueError("key reused with different quantity")
        else:
            if reserve(q) != 1:
                raise ValueError("not enough")
            after = state()[0]
            db.execute("UPDATE reservation SET stock_after=? WHERE request_id=?", (after,key))
        if crash_before_commit:
            raise RuntimeError("simulate failure")
        db.execute("COMMIT")
        return after
    except Exception:
        db.execute("ROLLBACK")
        raise

try:
    request("R122",3,True)
except RuntimeError:
    pass
else:
    raise AssertionError("failure expected")
assert state() == (10,0)
assert db.execute("SELECT count(*) FROM reservation").fetchone()[0] == 0
assert request("R123",3) == request("R123",3) == 7
assert state() == (7,1)
try:
    request("R123",2)
except ValueError:
    pass
else:
    raise AssertionError("key conflict expected")
assert state() == (7,1)
print("idempotency: failed attempt rolled back; R123 duplicate reused 7")

db.execute("BEGIN")
db.execute("INSERT INTO audit_attempt VALUES(10)")
db.execute("SAVEPOINT inner_scope")
db.execute("INSERT INTO audit_attempt VALUES(20)")
db.execute("ROLLBACK TO SAVEPOINT inner_scope")
db.execute("RELEASE SAVEPOINT inner_scope")
db.execute("INSERT INTO audit_attempt VALUES(30)")
db.execute("COMMIT")
assert db.execute("SELECT id FROM audit_attempt ORDER BY id").fetchall() == [(10,),(30,)]
print("savepoint: committed [10,30]")
print("SQLite",sqlite3.sqlite_version)
db.close()
~~~

第二份 PoolPermitLab.java，用 java -Xmx128m PoolPermitLab.java 执行。2个线程用 CountDownLatch 固定都已占外层许可，Semaphore 模拟 2/3 个连接。特意在两个内层尝试都结束前不释放 outer，以便确定性区分容量；生产的连接获取、归还、失败竞争不一定与此模型相同。

~~~java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class PoolPermitLab {
    static void check(boolean yes) {
        if (!yes) throw new AssertionError();
    }
    static void run(int size, int expectedSuccess) throws Exception {
        Semaphore connections = new Semaphore(size);
        var pool = Executors.newFixedThreadPool(2);
        var bothOuter = new CountDownLatch(2);
        var bothInnerDone = new CountDownLatch(2);
        var success = new AtomicInteger();
        Callable<Void> outer = () -> {
            check(connections.tryAcquire(2, TimeUnit.SECONDS));
            try {
                bothOuter.countDown();
                check(bothOuter.await(2, TimeUnit.SECONDS));
                boolean inner = connections.tryAcquire(300, TimeUnit.MILLISECONDS);
                if (inner) {
                    success.incrementAndGet();
                    try {
                        // no DB/lock work: inner returns permit immediately
                    } finally {
                        connections.release();
                    }
                }
                // For this experiment hold the outer until both observed inner result.
                bothInnerDone.countDown();
                check(bothInnerDone.await(2, TimeUnit.SECONDS));
            } finally {
                connections.release();
            }
            return null;
        };
        try {
            var a = pool.submit(outer);
            var b = pool.submit(outer);
            a.get(5, TimeUnit.SECONDS);
            b.get(5, TimeUnit.SECONDS);
            check(success.get()==expectedSuccess);
            check(connections.availablePermits()==size);
            System.out.printf("size=%d innerSuccess=%d permits=%d%n",
                size, success.get(),connections.availablePermits());
        } finally {
            pool.shutdownNow();
        }
    }
    public static void main(String[] args) throws Exception {
        run(2,0);
        run(3,2);
    }
}
~~~

本次实际输出：
~~~text
stale-version: second update=0, stock=(3,1)
conditional: 7 accepted, 6 rejected, stock=(3,1)
rollback: uncommitted (7,1) -> (10,0)
idempotency: failed attempt rolled back; R123 duplicate reused 7
savepoint: committed [10,30]
SQLite 3.55.0
size=2 innerSuccess=0 permits=2
size=3 innerSuccess=2 permits=3
~~~

推理：第1、2行的 old predicate 和余额条件让第二次写影响0行；rollback 恢复已修改行及请求记录；已提交的 R123 结果可重放而余额只扣一次；SAVEPOINT B 回滚保留 A、C。第7行 poolSize=2 时2个 outer 已全部占用，内层都不能获取；3时有1额外许可可快速顺序归还供另一个 inner，最终全部3个许可恢复。300ms 是有界测试等待，不是延迟基准。

### 12.2 PostgreSQL + Spring Data JPA 可复现工程（未运行）

在独立 Maven 工程用以下 pom.xml 管理锁定版本，Java 21。只使用新建的可丢弃本地数据库实例；不要把配置指向已有或共享 DB。DB 可由安装好的 PostgreSQL 16 或本地容器提供，例如在具备 Docker、允许拉镜像的实验环境：

~~~bash
docker run --rm --name jpa-study-lab -e POSTGRES_DB=jpa_study \
  -e POSTGRES_USER=study -e POSTGRES_PASSWORD=study_local_only \
  -p 127.0.0.1:55432:5432 postgres:16
~~~

该命令本次未执行；等容器日志 ready 后再测试，结束 Ctrl-C/停止容器即可。示例密码仅用于隔离本地实验，不用于生产。Maven:

~~~xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.5.0</version>
  <relativePath/>
 </parent>
 <groupId>example</groupId><artifactId>jpa-lab</artifactId><version>1.0-SNAPSHOT</version>
 <properties><java.version>21</java.version></properties>
 <dependencies>
  <dependency>
   <groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId>
  </dependency>
  <dependency>
   <groupId>org.postgresql</groupId><artifactId>postgresql</artifactId><scope>runtime</scope>
  </dependency>
  <dependency>
   <groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope>
  </dependency>
 </dependencies>
</project>
~~~

将第4节 Stock、StockRepository、StockService 置于 src/main/java/example/stock 下；另建 StockLabApp.java：

~~~java
package example.stock;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.SpringApplication;
@SpringBootApplication
public class StockLabApp {
    public static void main(String[] args) {
        SpringApplication.run(StockLabApp.class,args);
    }
}
~~~

src/test/resources/application.properties 明确只连接本地实验，禁止套用已有环境凭据：
~~~properties
spring.datasource.url=jdbc:postgresql://127.0.0.1:55432/jpa_study
spring.datasource.username=study
spring.datasource.password=study_local_only
spring.datasource.hikari.maximum-pool-size=4
spring.datasource.hikari.connection-timeout=2000
spring.jpa.open-in-view=false
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.properties.hibernate.generate_statistics=true
spring.sql.init.mode=always
~~~
src/test/resources/schema.sql 在新建 DB 初始化两个表（独立测试，非生产迁移）：
~~~sql
CREATE TABLE IF NOT EXISTS stock (
 id bigint PRIMARY KEY, available bigint NOT NULL CHECK(available>=0),
 version bigint NOT NULL
);
CREATE TABLE IF NOT EXISTS audit_attempt (id bigint PRIMARY KEY);
~~~

以下 src/test/java/example/stock/StockTransactionTest.java 用两个真实独立事务，barrier 固定读到同一版本，显式等待事务 template 结束以观察 commit；避免 @DataJpaTest 或 @Transactional test 默认回滚掩盖 commit 语义。另测两种传播在同一 manager 上的共享/独立资源。该代码本轮不能编译/运行，预期结果基于固定版本源码和 PostgreSQL RC 机制。

~~~java
package example.stock;

import java.util.concurrent.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.TransactionDefinition;
import org.springframework.transaction.UnexpectedRollbackException;
import org.springframework.transaction.support.TransactionTemplate;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
class StockTransactionTest {
    @Autowired StockRepository stocks;
    @Autowired StockService service;
    @Autowired PlatformTransactionManager manager;
    @Autowired JdbcTemplate jdbc;

    @BeforeEach void resetOnlyDisposableLab() {
        jdbc.update("DELETE FROM audit_attempt");
        jdbc.update("DELETE FROM stock");
        jdbc.update("INSERT INTO stock VALUES(42,10,0)");
    }

    long available() {
        return jdbc.queryForObject("SELECT available FROM stock WHERE id=42",Long.class);
    }
    int audits() {
        return jdbc.queryForObject("SELECT count(*) FROM audit_attempt",Integer.class);
    }

    @Test void updateViaProxy() {
        assertEquals(7, service.reserve(42L,3).available());
        assertEquals(7, available());
        assertThrows(IllegalArgumentException.class, () -> service.reserve(42L,8));
        assertEquals(7, available());
    }

    @Test void competingOldVersion() throws Exception {
        var bothRead = new CyclicBarrier(2);
        var workers = Executors.newFixedThreadPool(2);
        try {
            var a=workers.submit(() -> tryReserve(7,bothRead));
            var b=workers.submit(() -> tryReserve(6,bothRead));
            boolean wonA=a.get(10,TimeUnit.SECONDS);
            boolean wonB=b.get(10,TimeUnit.SECONDS);
            assertNotEquals(wonA,wonB);
            assertEquals(wonA?3:4,available());
            assertEquals(1L,jdbc.queryForObject(
                "SELECT version FROM stock WHERE id=42",Long.class).longValue());
        } finally {
            workers.shutdownNow();
        }
    }

    boolean tryReserve(long amount,CyclicBarrier bothRead) {
        TransactionTemplate tx=new TransactionTemplate(manager);
        tx.setIsolationLevel(TransactionDefinition.ISOLATION_READ_COMMITTED);
        try {
            tx.executeWithoutResult(status -> {
                Stock s=stocks.findById(42L).orElseThrow();
                assertEquals(10L,s.getAvailable());
                assertEquals(0L,s.getVersion().longValue());
                try { bothRead.await(5,TimeUnit.SECONDS); }
                catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    throw new IllegalStateException(e);
                } catch (BrokenBarrierException|TimeoutException e) {
                    throw new IllegalStateException(e);
                }
                s.reserve(amount); // no extra save, commit flush
            });
            return true;
        } catch (OptimisticLockingFailureException expected) {
            // Expected Spring-translated conflict at outer transaction boundary;
            // other errors must fail this test, not be treated as expected.
            return false;
        }
    }

    @Test void requiredCannotCommitAfterInnerFailure() {
        var outer = new TransactionTemplate(manager);
        var inner = new TransactionTemplate(manager); // REQUIRED
        assertThrows(UnexpectedRollbackException.class, () ->
            outer.executeWithoutResult(status -> {
                jdbc.update("UPDATE stock SET available=7 WHERE id=42");
                try {
                    inner.executeWithoutResult(s -> {
                        jdbc.update("INSERT INTO audit_attempt VALUES(1)");
                        throw new IllegalStateException("fail inner");
                    });
                } catch (IllegalStateException expected) {
                    // no exception leaves outer body, but T0 is rollback-only
                }
            }));
        assertEquals(10, available());
        assertEquals(0, audits());
    }

    @Test void requiresNewIndependent() {
        var outer = new TransactionTemplate(manager);
        var inner = new TransactionTemplate(manager);
        inner.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
        outer.executeWithoutResult(status -> {
            jdbc.update("UPDATE stock SET available=7 WHERE id=42");
            inner.executeWithoutResult(s -> jdbc.update("INSERT INTO audit_attempt VALUES(1)"));
            status.setRollbackOnly();
        });
        assertEquals(10, available());
        assertEquals(1, audits());
    }
}
~~~

说明：模板测试用同一个 JpaTransactionManager 和兼容的 JdbcTemplate 资源绑定，不在 JPA PC 内加载 Stock 后用原生 update 造成陈旧对象。两个线程写 stock42，均确认读到 version0，最后最多一方按该 version 成功。若不同版本/配置导致异常包装不同，应先检查 cause 和数据库 SQLSTATE，不能把任意异常都当成预期冲突。模板验证传播但不能代替 @Transactional 自调用代理实验；第5节两个 Bean 的审计测试可用相同两表与 ORM 映射实现，记录调用是否经过代理。只运行上述 Maven test，不访问生产。若要在实际 PG 两个 psql session 执行第7节死锁/隔离场景，先设置合理 lock_timeout/statement_timeout，失败后 ROLLBACK，再恢复初始数据；不可在生产用人为死锁实验。

### 12.3 逐用例验证矩阵（预期，不是实测成绩）

| 要验证 | 初始数据/操作 | 通过条件 |
|---|---|---|
| Entity 状态/state diff | 第2节 find/merge/flush/clear，两个独立 PC | same identity、detach/rollback 不误报落库、版本/异常实际阶段 |
| Fetch & N+1 | 构造50不同 Customer，再换5共享；关闭二级缓存，em.clear，Hibernate statistics.clear()，记录 getPrepareStatementCount 增量与结果行数 | 无额外懒加载路径；查询数符合设计或解释缓存/批次差异；分页两父实体完整 |
| 代理/checked 异常 | 跨 Bean vs this、IOException/rollbackFor、外层 catch 参与者异常 | 对最终持久行和代理出口异常断言，非只 assert 方法体结果 |
| 保存点/隔离/锁 | 两物理 PG session，RR/RC 对照，固定 barrier；纯 JDBC nested savepoint 与外层 rollback | 对比读值、受影响行数、SQLSTATE、最终提交；JPA PC 不当作可回滚保存点 |
| 池压力 | 测试池2，两个外层先确认持连接再调用 REQUIRES_NEW；获取超时≥250ms，等待和 overall test timeout 有上限 | 观察 active2、pending、获取失败/恢复、归还后可继续；再改3对照，不把许可模型视作实际 Hikari |
| 大批/OSIV | 10000行 chunk、故意第3批失败，恢复；序列化 entity/DTO，记录事务后 SQL | 断言已提交批次不重复、PC/应用引用有界、DTO 序列化无额外 SQL |

实际生产选型需补齐授权、JPA schema mapping/迁移、幂等业务键与事务失败分类；实验不承诺性能提升和跨数据库行为。

## 13. 面试前速记

- Entity 与 DTO 分离，managed 才受跟踪，merge 返回对象与原 detached 对象不同。
- save、flush、commit 是不同阶段；SQL 发出不代表事务已提交。
- 抓取按用例，EAGER 不承诺单 SQL，集合 JOIN 要防行乘积与分页陷阱。
- 事务放应用用例，代理入口与实际管理器决定语义，失败后不要复用坏事务。
- REQUIRED 共享物理事务，REQUIRES_NEW 独立但占额外资源，NESTED 受保存点与实现限制。
- 隔离保护完整不变量，版本锁防覆盖，幂等键防重复，三者不能互相替代。
- 总连接预算包括实例扩容、多个池和滚动重叠；先治长占用，再评估池大小。
- OSIV 延长上下文而非自动延长原事务；服务内加载 DTO，让查询边界显式。
- 数据库原子性不跨 HTTP，可靠通知需要 Outbox 等协议与消费者去重。

## 14. 一手来源与适用版本

来源供版本事实核验，不替代正文。本文固定 Boot 3.5.0、Spring Framework 6.2.7、Spring Data JPA 3.5.0、Hibernate 6.6.15.Final、HikariCP 6.3.0、Jakarta Persistence 3.1；DB 示例 PostgreSQL 16。不同实现需要重新核对 SQL/锁/属性。

- [Jakarta Persistence 3.1 规范](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1)：Entity 状态、映射、持久化上下文、flush 和锁。
- [Boot v3.5.0 依赖管理](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-dependencies/build.gradle)；[Boot JPA 自动配置/OSIV](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/orm/jpa/JpaBaseConfiguration.java)。
- Spring Data JPA 3.5.0 [SimpleJpaRepository 的默认事务与 save](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/SimpleJpaRepository.java)、[JpaMetamodelEntityInformation 新实体检测](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/support/JpaMetamodelEntityInformation.java)、[JpaQueryExecution.ModifyingExecution](https://github.com/spring-projects/spring-data-jpa/blob/3.5.0/spring-data-jpa/src/main/java/org/springframework/data/jpa/repository/query/JpaQueryExecution.java)。
- Hibernate 6.6.15：[ActionQueue SQL动作排序](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/engine/spi/ActionQueue.java)、[dirty checking](https://github.com/hibernate/hibernate-orm/blob/6.6.15/hibernate-core/src/main/java/org/hibernate/event/internal/DefaultFlushEntityEventListener.java)、[官方 User Guide flushing](https://github.com/hibernate/hibernate-orm/blob/6.6.15/documentation/src/main/asciidoc/userguide/chapters/flushing/Flushing.adoc)、[官方 fetching](https://github.com/hibernate/hibernate-orm/blob/6.6.15/documentation/src/main/asciidoc/userguide/chapters/fetching/Fetching.adoc)、[官方 batching](https://github.com/hibernate/hibernate-orm/blob/6.6.15/documentation/src/main/asciidoc/userguide/chapters/batch/Batching.adoc)。
- Spring Framework v6.2.7：[TransactionAspectSupport 拦截与完成事务](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/interceptor/TransactionAspectSupport.java)、[传播、rollback-only 和属性验证](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/support/AbstractPlatformTransactionManager.java)、[JpaTransactionManager 资源绑定与嵌套限制](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-orm/src/main/java/org/springframework/orm/jpa/JpaTransactionManager.java)、[EntityManager 代理](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-orm/src/main/java/org/springframework/orm/jpa/SharedEntityManagerCreator.java)、[HibernateJpaDialect readOnly/flush mode](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-orm/src/main/java/org/springframework/orm/jpa/vendor/HibernateJpaDialect.java)、[EnableTransactionManagement](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/annotation/EnableTransactionManagement.java)、[RollbackOn 默认策略](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/annotation/RollbackOn.java)、[JDBC 保存点](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-jdbc/src/main/java/org/springframework/jdbc/datasource/DataSourceTransactionManager.java)、[TransactionTemplate](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/support/TransactionTemplate.java)。
- PostgreSQL 16：[Transaction Isolation](https://www.postgresql.org/docs/16/transaction-iso.html)、[SET TRANSACTION](https://www.postgresql.org/docs/16/sql-set-transaction.html)、[Serialization Failure Handling](https://www.postgresql.org/docs/16/mvcc-serialization-failure-handling.html)、[REL_16_STABLE 事务隔离、显式锁与死锁官方文档源](https://github.com/postgres/postgres/blob/REL_16_STABLE/doc/src/sgml/mvcc.sgml)。
- HikariCP 6.3.0：[配置说明](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/README.md)、[HikariConfig 参数/默认值](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/HikariConfig.java)、[HikariPool 借用/驱逐](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/pool/HikariPool.java)、[ProxyConnection.close 归还与重置](https://github.com/brettwooldridge/HikariCP/blob/HikariCP-6.3.0/src/main/java/com/zaxxer/hikari/pool/ProxyConnection.java)。
