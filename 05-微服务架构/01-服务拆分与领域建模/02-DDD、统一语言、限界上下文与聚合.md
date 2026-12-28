# 02. DDD、统一语言、限界上下文与聚合

## 1. DDD 解决什么问题，什么时候值得投入

领域驱动设计（Domain-Driven Design，DDD）让软件模型围绕业务知识持续演进。领域（Domain）是软件要解决的业务问题范围；领域模型是对其中重要概念、规则和关系的选择性表达，而非现实世界的全部复制。DDD 的价值在于减少理解偏差、让规则有明确归属，并控制变化传播，不在于多建几个命名特殊的目录。

战略设计关注模型边界和团队协作，典型工具是统一语言、限界上下文和上下文映射；战术设计关注边界内部如何表达规则，使用实体、值对象、聚合和领域事件等。先做战略分析再决定实现，通常比先创建 Entity、Repository、Service 三个包更有效。

复杂定价、审批、交易、履约等规则密集且持续变化的领域适合深入建模；简单后台 CRUD 或已有成熟外部产品解决的通用能力，可以采用更简单的事务脚本或产品集成。投入应优先放在核心差异化能力，而不是为每张配置表都设计复杂聚合。DDD 可以用于模块化单体，也不要求微服务、事件溯源或某个框架。

本章使用**虚构电商场景**：销售负责报价与下单，库存负责预留，履约负责发货，支持部门处理售后。以下流程与数据只用于教学，不是用户项目或实测案例。

### 1.1 一个规则变更为什么会改变模型，而不只是改 SQL

订单 O42 的两瓶商品，每瓶 1,000 分 EUR；会员折扣 10%，报价总额 1,800 分，用户接受报价有效期内的条款。翌日目录价变成 1,200 分。业务规定客户接受的价格应保持 1,800 分，而不是变为 2,160 分。

- 事务脚本（Transaction Script）写法可以在一个 `submitOrder()` 内读取商品、计算折扣、写订单、扣库存。如果只有这一个入口和稳定规则，这完全可行。
- 若还有客服改订单、重试、导入、批处理等入口，每个入口都复制计算和确认规则，就可能出现同一个 O42 以前已接受、现在被重新算价的缺陷。此时提炼 `Money`（金额和币种）、不可变报价快照、`Order.accept(quote, now)` 的状态规则，将“历史成交价格不随目录变化”的知识放入模型，不取决于调用路径。
- 不要反过来给简单的国家代码字典设计十几个聚合：它只需要维护唯一代码和名称时，数据库约束、简单 CRUD 与测试就足够。

| 业务问题空间 | 在该电商的假设分类 | 解决方案投入 |
| --- | --- | --- |
| 个性化定价/促销与成交规则 | 核心域 Core Domain | 自有模型、专门测试、快速迭代，错价直接影响竞争力 |
| 履约调度与售后审批 | 支撑域 Supporting Subdomain | 满足本业务约束，可避免不必要的自研复杂度 |
| 通用 SMTP 或通用身份认证 | 通用域 Generic Subdomain | 优先成熟组件，保留必要适配与权限边界 |

若企业是支付处理商，清结算可能反而是核心域；若电商靠配送速度获利，履约可能是核心。分类不是永久标签，也不是三类必须各有一个服务。DDD 的战略设计回答「哪种模型在哪里成立」，战术设计回答「如何让业务操作产生合法状态」。模块单体中也能实现这些边界，不需要先购买微服务平台。

## 2. 统一语言：让词语对应可验证规则

统一语言（Ubiquitous Language）由业务专家与开发者共同形成，并用于讨论、文档、测试和代码。统一的是一个上下文内部的概念，而不是强迫全公司同一个词只有一个含义。销售的 Customer 可能强调报价资格与客户经理，支持部门的 Customer 可能强调工单联系人与服务等级；二者可以关联同一外部身份，但不需要共享一个包含所有字段的 Customer 类。

用业务行为检验词义。例如“订单确认”究竟指客户提交、库存预留成功，还是付款授权完成？若会议、接口和数据库各用不同含义，模型即使编译通过也可能发错货。应为词条记录所属上下文、定义、触发条件、反例、负责人和状态变化，而不只是中英文对照。

一个可填写条目是：“术语：[名称]；上下文：[范围]；当且仅当：[业务条件]；不包含：[易混淆情况]；命令：[动作]；事件：[已发生事实]；例子与反例：[数据]；待确认问题：[问题与责任人]”。虚构例子：“销售订单接受（OrderAccepted）”要求价格快照固定且客户接受条款，不表示包裹已发出，也不自动意味着款项到账。

遇到争议不要仅由技术人员选一个词。把真实案例、异常与时间顺序拿给领域专家验证，并把未解决处显式保留。业务规则变化后同步更新语言、测试和代码；术语表长期不维护，也会成为另一份误导文档。避免使用含糊的 process、handle、status 覆盖所有行为，方法名应尽量表达 approveQuote、reserveStock 等业务意图。

### 2.1 用相同输入推演不同人员所说的“确认”

本章统一采用下列词义，避免把销售成交与实际可发货混为一谈。O42 数量 2、报价 1,800 分 EUR，库存 A 有 5 件；假定用户接受报价后才启动库存和支付流程。付款只在实际结算后才称 SETTLED；履约政策在本例要求库存已预留且支付至少已授权才能进入可发货（不代表已经发货）。

| 时间 / 事实 | Sales 的订单 | Inventory 的预留 | Payment 的交易 | Fulfillment 的发货任务 |
| --- | --- | --- | --- | --- |
| t0 创建草稿 | DRAFT | 无 | 无 | 无 |
| t1 AcceptOrder 成功 | ACCEPTED（成交报价固定） | 无 | 无 | 不可创建可发货任务 |
| t2 ReserveStock 成功 | ACCEPTED | R42=RESERVED，available=3 | 无 | 等待支付 |
| t3 AuthorizePayment 成功 | ACCEPTED | RESERVED | AUTHORIZED 1,800 分 | READY，可创建发货任务 |
| t4 实际出库 | ACCEPTED | 另记录消耗 | AUTHORIZED 或后续 SETTLED | SHIPPED |

在 t1 如果把一个全局 `status=CONFIRMED` 同时供仓库和财务使用，就可能把 SALE_ACCEPTED 错解成“可以发货”或“钱已到账”。用各自状态和明确命令替代：`AcceptOrder` 是尝试，只有规则通过才产生 `OrderAccepted`；`ShipmentDispatched` 才表示出库。测试反例：若 t2 库存不足，则操作失败或按业务政策等待，不能生成 StockReserved；若 t3 支付拒绝，不能生成 PaymentAuthorized，也不能发货；销售的已接受报价仍是历史事实，取消通过后续操作记录，不删除历史。

可直接从表生成验收测试：Given O42=DRAFT、报价仍有效且已接受条款，When accept，Then O42=ACCEPTED 且总额 1,800；Given 同样输入但过期，When accept，Then 拒绝且仍为 DRAFT。名称随词义变更而修改。语言不是开发者单方面命名指南，而是领域专家可确认的业务协议。

## 3. 限界上下文：模型在哪个范围内成立

限界上下文（Bounded Context）限定一个模型及语言适用的范围。内部概念和规则一致，外部通过明确契约交互。它不只是数据库 schema 或部署包：同一进程可以包含多个受约束上下文，一个上下文也可能因运行需求有多个部署组件。

识别边界可看语言分歧、规则归属、数据权威、生命周期、变化频率和团队责任。例如销售关心承诺给客户的价格，履约关心包裹和收货位置；强制履约读取销售内部优惠规则，会把不必要变化传播过去。跨边界传递订单 ID、收货快照和必要履约请求，比共享全部订单实体更清晰。

子域（Subdomain）描述业务问题空间的分区，上下文描述软件模型适用的解法边界，二者不应机械等同。历史系统可能在一个模型里混合几个子域，也可能把同一子域分布在多个系统中。核心域值得定制投资，支撑域服务业务但非核心差异，通用域可考虑采购或复用；分类取决于企业战略，例如支付对电商和支付公司可能有不同地位。

上下文是服务边界的重要候选，但不是“一上下文必一微服务”。先回答语义和责任，再评估独立发布、扩容、安全、事务和运维成本。边界不稳定时可先在单体内模块化，避免把错误模型变成昂贵网络契约。也不要直接照组织图切分，团队关系可提供约束，却不能证明业务语义正确。

### 3.1 从模型差异确定对象及引用关系

```text
现实客户（外部身份 T1:C7）
    |                           |
Sales Customer C7          Support Contact S91
{taxRegion, pricingTier}   {caseHistory, serviceLevel}
    |
Sales Order O42 ---- SKU A, qty=2 ----> Inventory Stock(T1, WH1, A)
    | 订单地址快照、商业价格             Reservation(R42, O42, qty=2)
    |                              
    +-- 订单 ID + 必要的配送请求 --> Fulfillment Shipment F11
                                    {addressSnapshot, packageId, status}
```

两种 Customer 表达不同规则，甚至可有不同身份体系；先用受控映射记录 `(tenant,externalCustomerId) -> supportContactId`，避免 T2 的 C7 被解析为 T1 的客户。若 Sales 新增定价等级 VIP2，Support 不需要改工单模型。若共享同一个 Customer ORM 类，则即使只改销售模型也可能迫使支持端数据库迁移、升级共享库；若直接共享可变 Address，客户 t5 修改通讯地址后，历史订单/已发货快照被错误地改写。

表、单位进程与模型边界分别考虑：可在一个数据库内用各 schema 和所有权分隔模型；也可同一上下文部署写端和只读查询端。上下文没有固定类数和固定部署数，聚合又比上下文小：Sales 内可有 Order 和 Quote 多种聚合。子域是企业问题（例如订单销售），Bounded Context 是实现问题的一套语义边界；公司将旧销售和履约合在一个历史模型里并不证明它们应永远同一上下文。

## 4. 上下文映射：表达协作能力与模型转换

上下文映射（Context Map）记录谁依赖谁、谁影响契约、如何转换，以及失败由谁处理。“上游”表示其模型或服务影响下游，不只是网络请求流向；一个调用下游 API 的通知动作，并不自动改变整体的模型依赖关系。

| 关系 | 含义与适用条件 | 主要风险和落地方式 |
| --- | --- | --- |
| Partnership，伙伴关系 | 双方目标相关，愿共同规划和协调演进 | 需要共同投入与沟通机制；一方不能配合时不能只靠文档维持 |
| Customer/Supplier，客户—供应方 | 下游需求能进入上游规划，双方协商交付 | 明确兼容周期、变更通知和验收；“下游是客户”不表示它可任意要求立刻变更 |
| Conformist，遵奉者 | 下游缺少影响上游能力，接受其模型 | 适合转换收益低或通用集成；上游语义会渗入内部，核心域应慎选 |
| Anti-corruption Layer，防腐层 | 下游建立翻译与适配，保护自己的领域模型 | 要处理状态、单位、身份和失败转换，不只是改字段名 |
| Open Host Service，开放主机服务 | 上游为多个集成方提供稳定公开协议，而不是每个客户都直接访问内部模型 | 维护对外入口、兼容及错误契约；并不意味着向互联网匿名开放 |
| Published Language，发布语言 | 双方以明确、可理解的交换模型沟通 | 定义字段、枚举、语义、版本及示例；一个 JSON Schema 不足以解释业务含义 |

这些关系可以组合：上游提供发布语言，下游仍用防腐层转换成自己的模型；伙伴关系也可以通过正式契约协作。不要把它们当只能选一个的技术产品清单。关系变化应更新映射，例如供应商不再接受需求时，原 Customer/Supplier 假设可能失效。

原文的 ACL 在此指 Anti-corruption Layer，不能与安全访问控制列表（Access Control List）混淆。虚构遗留接口 status=2 可能表示付款已授权，而新系统“已付款”要求实际结算。防腐层必须输出“已授权”或待核实状态，不能直接把 2 翻译成 PAID。未知枚举应保留原始受控证据、拒绝错误映射并告警，而非默认为成功。

防腐层通常放在边界适配器中，让领域对象不依赖供应商 DTO。它增加开发和排障成本，且可能成为热点；需要契约测试、超时、幂等与版本记录。若只是稳定、无差异的简单字段，薄适配即可，不必制造巨大翻译框架。跨上下文契约同时要包含权限与最小数据范围，模型边界不能代替安全授权。

### 4.1 针对同一依赖做上下文映射，而不是背关系名

例：Payment 上游为商业成交流程提供付款事实，Sales 下游依赖其含义，尽管 Sales 发起请求，依赖方向仍为 Sales 依赖 Payment。箭头在下图明确表示模型依赖，不是请求或消息方向。

```text
Sales (D) --depends on--> Payment (U) [Published Language]
  internal Money, PaymentFact   ^ external legacy DTO / response codes
           ^                   |
         ACL maps provider status and amounts
```

如果两个团队同一产品共同排期，为 Payment 发布 DTO 扩展和 Sales 消费测试一起工作，可选 Partnership；如果 Sales 的需求能纳入 Payment 的迭代计划但两团队职责独立，可选 Customer/Supplier；若第三方支付商不接受变更、内部规则不同，应优先 ACL。只有上游模型确实适合内部且改动传播成本可接受时才 Conformist。若支付系统要面向几十个应用，统一 Open Host Service + Published Language，让下游选择自己的 ACL，而非为每个应用暴露不同内部表。若多个遗留上下文暂共享关键类型，可用少量共享内核（Shared Kernel），但共同测试、发布协调和变更权限都成为成本，不能把一切放进 common 包。双方没有集成依赖时，Separate Ways 也可能更便宜，不必强行共享模型。

### 4.2 防腐层的具体合同：状态、单位、身份与失败

假设外部 v1 只支持 EUR，响应字段如下（虚构，不代表真实支付商）：

```json
{"merchant":"M1","reference":"R42","status":2,"cents":1800,"currency":"EUR"}
```

本地有 `(M1,R42) -> (T1,O42)` 映射，订单应付 EUR 1,800 分。转换规则：

| 外部输入 | 本地输出 | 为什么 |
| --- | --- | --- |
| status=2，cents=1800 | AuthorizationObserved(O42, EUR 1800) | 仅代表授权，不能生成 PaymentSettled |
| status=3，cents=1800 | SettlementObserved(O42, EUR 1800) | 按该合同代表结算成功；仍需有效身份和因果校验 |
| status=3，cents=180 | AMOUNT_MISMATCH，等待核实 | 差十倍，不允许默认为成功 |
| merchant=M2、reference=R42 | 未知映射 / 禁止关联 T1 | 外部 reference 不保证跨商户唯一 |
| status=99 | UNKNOWN_STATUS，受控保留证据 | 不得推断为 DECLINED 或 SETTLED |
| HTTP timeout | UNKNOWN_RESULT | 不等于拒绝；查询原 reference 与业务幂等键 |

这是一项总有定义域限制的翻译：先验证认证来源和关联身份，再检查金额币种，再依据契约版本映射状态；最后由内部领域状态机校验合法转换，避免迟到的授权事件覆盖已结算状态。若 v2 增加 currency=JPY，不可仍把整数按两位小数除以 100；明确每种货币的单位合同和精度，新版本契约测试覆盖变更。若 v2 重新定义 status=2，则按新版本单独翻译，不让外部数字穿过领域边界。复杂状态翻译需要告警、拒绝及人工核实；只把字段改名不能解决它。此处 ACL 只说明模型转换，实际支付安全和重试协议另有边界。

## 5. 实体与值对象：身份和相等性的取舍

实体（Entity）由稳定身份和生命周期区分。订单改了地址仍是同一个订单；两份属性完全相同但 ID 不同的订单仍是两笔业务。领域身份可以由业务号或内部 ID 表达，跨上下文关联还可能需要映射，不能假定外部 ID 永远全局唯一，也要明确租户范围。

值对象（Value Object）由属性值定义，没有需要追踪的独立身份，通常设计为不可变（Immutable）。例如 Money 由金额和币种共同定义，EUR 10 与 USD 10 不可直接相加；Address 可以是一次订单交付地址快照，客户后来修改通讯地址不应自动改写历史订单。

值对象集中保护格式、单位和业务规则，创建时拒绝不合法值，运算返回新值，避免共享引用被外部修改。金额宜使用明确精度的十进制或最小货币单位并定义舍入；BigDecimal 等工具的数值等价与语言默认 equals 语义未必相同，应显式规范相等策略。不能只把一个 String 换成 record 就认为所有规则已保护。

实体和值对象由领域语义决定，而非有没有数据库主键。持久化工具为地址表生成 ID，不一定让地址成为领域实体；若业务需要跟踪某处设施地址的审批与变更历史，它又可能是实体。不要为了复用客户地址而让订单持有一个会被其他流程修改的可变对象，否则历史事实会被悄悄重写。

业务行为应靠近拥有规则的对象，例如 order.accept() 验证当前状态与必需条件，而非让所有人直接 setStatus。简单数据搬运用 DTO 合理；复杂规则若全部散落在服务与 Controller 的 if 中，容易出现绕过校验的写入路径。建模目的是让错误状态难以产生，并不要求每个字段都附带复杂继承层次。

### 5.1 身份与值在代码中的实际后果

| 输入和变更 | 应判断相同吗 | 原因 |
| --- | --- | --- |
| Order(T1,O42) 草稿 vs 持久化后接受态 | 同一个领域实体 | 版本、状态与地址变化不改变身份 |
| Order(T1,O42) vs Order(T2,O42) | 不一定同一个，按本例不是 | 两租户可各自生成 O42 |
| Order(T1,O42) vs Order(T1,O43)，金额均 1,800 | 不是 | 两个业务生命周期 |
| Money(1000,EUR) vs Money(1000,EUR) | 值相等 | 业务意义由金额和币种共同决定 |
| Money(1000,EUR) vs Money(1000,USD) | 值不等 | 单位/币种不同 |
| 订单地址和客户默认地址初始值相同 | 初始值相等，但不共享生命周期 | 改客户地址不能修改已成交订单快照 |

在 Java 中可把值对象写成不可变 record（Java 16 起正式支持）或 final class，注意 record 的不可变性只是组件引用不可重新赋值，若组件是可变 List，仍需防御性复制。业务金额可用整型最小单位或规范化 BigDecimal，不能用二进制 double 直接做货币相等：`new BigDecimal("10.0").equals(new BigDecimal("10.00"))` 为 false，因为 scale 不同；compareTo 为 0。若值对象以数值等价为相等规则，hashCode 也必须与之匹配，例如创建时按币种精度规范化并拒绝无定义的舍入。若业务确需保留报价精度，scale 本身可以成为值语义。此例只演示 EUR/USD 两位小数、非负销售金额，退款、跨币种和汇率是额外规则。

实体的 hashCode 不应依赖会变化的状态，否则作为 HashSet 元素后变更状态可能找不回；数据库生成主键前的瞬时对象也要明确身份策略，避免两个 ID=null 的新订单因此相等。领域身份比较与 ORM 实例同一性是两件事，不要求每个语言对象都实现领域 equals；可以用稳定 OrderId 直接比较。

## 6. 聚合：以立即一致的不变量决定边界

聚合（Aggregate）是一组作为一致性单位处理的实体和值对象，聚合根（Aggregate Root）是外部修改入口。它负责维护不变量（Invariant，即每次成功提交后必须成立的业务规则），而不是把所有有对象关系的内容都装进去。

虚构 Order 聚合包含订单行和价格快照，规则为订单至少一行、每行数量为正、币种一致、接受报价后不可任意改价。OrderLine 是内部实体或值对象取决于是否需行身份，调用方不得绕过根直接改变其数量。Product、Customer、Inventory 通常有独立生命周期，用 ID 关联，而非让 Order 加载并控制整位客户和全仓库存。

聚合边界不是 ORM 关系图。外键、对象导航和级联加载只是存储与实现选择；“订单属于客户”并不说明客户聚合必须包含其全部订单。巨型聚合会增加加载、序列化、锁范围及乐观冲突，不相关更新也互相阻塞。反之，拆得过细又可能无法可靠保护立即一致规则。应先列不变量，再选最小足够边界。

“一次事务通常修改一个聚合”是控制一致性与耦合的设计指导，不是数据库禁止跨聚合事务的定律。相同数据库中可以有跨聚合本地事务，但频繁需要一起锁定可能提示边界划错；也可能是业务确有协调需求，必须解释权衡。不能为了遵守口号，把必须原子成立的规则改成未经业务接受的最终一致。

安全权限仍在应用与执行边界验证。例如能加载订单的用户不一定能确认它；根保护领域状态，不会自动知道可信身份与资源权限。可将必要的已验证业务权限事实传入操作，避免领域对象直接信任客户端自报角色。

### 6.1 先列不变量，再画聚合

| 规则 | 在哪个边界内必须成立 | 不应该让谁维护 |
| --- | --- | --- |
| 数量严格为正、订单所有行币种一致、至少一行 | Order | 不应各 Controller 重复检查 |
| 一旦接受报价，快照、数量、总额不可被普通编辑操作改变 | Order | 不让客户目录修改直接影响历史 |
| available >= 0，预留必须归属于确定的请求 | Stock(Tenant,Warehouse,SKU) / 对应 Reservation | 不让每个订单独立检查旧库存 |
| 一个促销活动仅允许 100 个优惠资格 | Campaign/Quota 或共享配额权威 | 单独的 Order 版本不能保护全局计数 |

OrderLine 是否要有身份取决于用例：只允许整体替换行、同一 SKU 合并数量时可按值表示；如果支持针对某行售后，哪怕 SKU 与数量相同也要识别不同 lineId，则内部实体正确。外部应用可用 orderId + lineId 请求 root 路由，但不能独立加载该内部行、绕过 root 更新。Customer、SKU 和库存保留独立身份，Order 内留下必要快照（成交单价、数量等），只凭 ProductId 重新查询当前价格不够。

### 6.2 可运行的模型实验：拒绝非法状态，而非只定义字段

下面用 Python 3.12 标准库演示同一套语言与聚合机制，便于本地不依赖框架执行。对应 Java 可用不可变 record、private 字段、List.copyOf、方法前置条件与领域异常实现；本实验不是 Java/ORM 测试。业务规则限定为非负 EUR/USD 的最小单位金额、订单有行、报价对应当前订单行、在截止时刻之前接受且用户已经同意条款。本地报价由可信应用加载，不能信任客户端提交的总额。为简化只建模 ACCEPTED 前的销售动作，不模拟退款或取消流程。

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Money:
    cents: int
    currency: str
    def __post_init__(self):
        if type(self.cents) is not int or self.cents < 0:
            raise ValueError("invalid amount")
        if self.currency not in ("EUR", "USD"):
            raise ValueError("unsupported currency")
    def add(self, other):
        if self.currency != other.currency:
            raise ValueError("currency mismatch")
        return Money(self.cents + other.cents, self.currency)

@dataclass(frozen=True)
class Line:
    sku: str
    quantity: int
    unit: Money
    def __post_init__(self):
        if not self.sku or type(self.quantity) is not int or self.quantity <= 0:
            raise ValueError("invalid line")

def subtotal(lines):
    if not lines:
        raise ValueError("empty order")
    total = Money(0, lines[0].unit.currency)
    for line in lines:
        total = total.add(Money(line.unit.cents * line.quantity, line.unit.currency))
    return total

@dataclass(frozen=True)
class Quote:
    order_id: tuple
    lines: tuple
    discount: Money
    expires_at: int  # 教学逻辑时间
    def __post_init__(self):
        if not isinstance(self.lines, tuple):
            raise ValueError("need immutable lines")
        base = subtotal(self.lines)
        if self.discount.currency != base.currency or self.discount.cents > base.cents:
            raise ValueError("invalid discount")
    @property
    def total(self):
        base = subtotal(self.lines)
        return Money(base.cents - self.discount.cents, base.currency)

class Order:
    def __init__(self, identity, lines):
        self._id = identity
        self._lines = tuple(lines)
        subtotal(self._lines)
        self._state = "DRAFT"
        self._accepted_quote = None
    @property
    def state(self):
        return self._state
    @property
    def lines(self):
        return self._lines
    @property
    def accepted_total(self):
        return None if self._accepted_quote is None else self._accepted_quote.total
    def replace_lines(self, lines):
        if self._state != "DRAFT":
            raise ValueError("not editable")
        candidate = tuple(lines)
        subtotal(candidate)  # 先验证全部，再替换
        self._lines = candidate
    def accept(self, quote, now, terms_accepted):
        if self._state != "DRAFT":
            raise ValueError("not draft")
        if quote.order_id != self._id or quote.lines != self._lines:
            raise ValueError("quote does not match draft")
        if now >= quote.expires_at or not terms_accepted:
            raise ValueError("quote expired or terms not accepted")
        self._accepted_quote = quote
        self._state = "ACCEPTED"

def rejected(action):
    try:
        action()
    except ValueError as ex:
        print("rejected:", ex)
    else:
        raise AssertionError("expected rejection")

eur = Money(1000, "EUR")
assert eur == Money(1000, "EUR")
assert eur != Money(1000, "USD")
rejected(lambda: eur.add(Money(1, "USD")))
rejected(lambda: Line("A", 0, eur))

source = [Line("A", 2, eur)]
order = Order(("T1", "O42"), source)
quote = Quote(("T1", "O42"), order.lines, Money(200, "EUR"), 100)
source.clear()  # 构造时复制，外部 List 不再控制内部行
assert len(order.lines) == 1

rejected(lambda: order.accept(quote, 100, True))  # 截止时刻不含
assert order.state == "DRAFT"
rejected(lambda: order.replace_lines([Line("B", 1, Money(1, "USD")),
                                      Line("A", 2, eur)]))
assert order.lines == quote.lines

order.replace_lines([Line("A", 3, eur)])
rejected(lambda: order.accept(quote, 99, True))   # 旧报价失效
order.replace_lines(quote.lines)
rejected(lambda: order.accept(quote, 99, False))
order.accept(quote, 99, True)
assert order.state == "ACCEPTED" and order.accepted_total == Money(1800, "EUR")
rejected(lambda: order.replace_lines([Line("A", 2, Money(1200, "EUR"))]))
print("order:", order.state, order.accepted_total.cents)
```

实测输出（Python 3.12.16，所有 assert 通过）：

```text
rejected: currency mismatch
rejected: invalid line
rejected: quote expired or terms not accepted
rejected: currency mismatch
rejected: quote does not match draft
rejected: quote expired or terms not accepted
rejected: not editable
order: ACCEPTED 1800
```

推演：初始 source 列表有 1 行、quote 总额为 2×1000−200=1800；清空原列表不清空聚合，因为 tuple 已复制其引用且 Line/Money 为不可变值（本例输入类型受信任）。修改行到 3 件后旧 quote 的 lines 不再匹配，拒绝接受；恢复原行且在 99 时接受才成功。真实系统还需含报价版本或一次性标识：业务若规定即使改回原行也不得重用旧报价，应比较 draft revision，而非只比较内容。本例规则特意允许未过期的相同内容报价再次匹配。接受后改价失败，若需要管理已接受订单变更，新增明确 amend/cancel 命令和版本规则，不开一个 setStatus 后门。

Python 的下划线属性是约定而非安全隔离，不阻止恶意代码直接改 `_lines`；示例说明通过公共 API 表达不变量的设计。Java private 和不可变集合能防常见意外修改，但领域封装同样不是认证授权或数据库约束。根的内存操作也不自动原子化同一对象的多线程访问：通常每个请求加载独立实例、在事务中保存；下一节验证持久化竞争。

### 6.3 聚合大小的成本与反例

假设 Customer C7 有 10,000 笔历史 Order，每笔概要 200 B（纯教学估算），如果每次改手机号都加载并遍历整个聚合，仅概要就约 2 MB，实际对象/索引/序列化开销另计。两用户分别更新 C7 的 O42 和 O43，如果全都共享根版本 v20，第一次提交将版本推进到 21、第二次因为 v20 失败，即使两订单无共享规则。以 Order 为根时，两个版本独立，不必要冲突消失；单客户额度限制则需明确独立的 CreditQuota 权威，而不是忽略真实的共享不变量。

反过来把每个订单行做独立聚合：O42 最后两行若并发被各自删除，各次都看到另一行存在，即使行版本不冲突也会生成空订单。若「接受前订单至少一行」必须保护，则保持根控制集合及根版本/事务；简单表外键只约束从行到订单的引用，不能保证订单存在至少一行。数据模型与不变量共同决定聚合，不是对象图深度。

## 7. 聚合根不自动解决并发：把规则落到提交条件

另设独立的库存预留竞争场景（不与 O42 的 2 件流程混用）：库存聚合当前 available=5，两个请求各预留 4。它们分别加载 5 并通过“数量不超过可用”检查，若无并发控制，两者可能都成功，产生超卖。单个对象方法正确，不代表数据库中并发提交正确。

乐观并发控制（Optimistic Concurrency Control）为聚合保存版本。读取版本 v，提交时要求数据库当前版本仍等于 v，并原子更新状态及版本；影响零行表示发生冲突，事务应失败。重新加载后要重新评估规则，第二个请求看到 available=1，应拒绝 4 的预留，不能只重放旧状态覆盖新值。

另一方式是在数据库原子条件更新中要求 available >= requested，并原子扣减；也可采用悲观锁（Pessimistic Lock）锁定相关行。前者适合规则能表达为数据库条件的高频路径；后者要控制锁顺序、持有时间和死锁重试。锁定整个仓库可能严重限制吞吐，可按业务允许范围分区库存或令牌化预留，但需证明不会破坏总量规则。

同一聚合的版本保护不了跨聚合的全局唯一或总量限制。例如不同订单聚合都申请同一优惠码名额，需要唯一约束、共享配额权威或明确协调，不能各自检查后各自提交。数据库唯一键、检查约束和条件更新是最后一道重要防线，应与领域规则保持一致。

仓储（Repository）提供按聚合根加载与保存的抽象，而非为每张表暴露任意 CRUD；应用服务负责事务边界与用例编排。保存成功前在内存产生的事件只是待提交事实，不能立即向外宣称业务已完成。高并发测试应验证两次冲突、重复命令和失败回滚，而不只是单线程 happy path。

### 7.1 版本比较的核心不是读时检查，而是写时 CAS

以 Inventory 聚合 `Stock(T1,WH1,A)` 为例，初始 available=5，version=7。T1、T2 分别加载同一快照并准备为 O42、O43 各预留 4 件。两份对象都在内存成功执行 reserve，但尚未提交：

| 次序 | T1 内存 | T2 内存 | DB available/version |
| --- | --- | --- | --- |
| 读快照 | 5/v7 | 5/v7 | 5/v7 |
| 内存计算 | 1/v7 | 1/v7 | 5/v7 |
| T1 CAS 写入 | UPDATE WHERE version=7 → 1 行 | 未提交 | 1/v8 |
| T2 CAS 写入 | 已提交 | UPDATE WHERE version=7 → 0 行 | 1/v8 |
| T2 重新读取并判断 | 已成功 | 1 < 4，拒绝预留 | 1/v8 |

若不用版本也不用 `available >= requested`，两个 `SET available=1` 都可能成功；DB 依然显示 1，但两个预留合计 8 > 5，CHECK(available>=0) 不会发现这种丢失更新。若改成直接 `available = available - 4` 而无条件或 CHECK，第二次可能扣成 -3；两种错误不同。

下面的 Python/SQLite 实验用确定的两份旧读取快照模拟并发冲突，然后顺序提交（避免将 SQLite 自身写锁误解释成普遍数据库并发语义）。库存记录、预留和待发送事件在同一事务内；第二个请求如果冲突，不应写入 Reservation 或 Outbox。

```python
import sqlite3

c = sqlite3.connect(":memory:", isolation_level=None)
c.executescript("""
CREATE TABLE stock(id TEXT PRIMARY KEY, available INTEGER CHECK(available>=0),
                   version INTEGER NOT NULL);
CREATE TABLE reservation(id TEXT PRIMARY KEY, qty INTEGER CHECK(qty>0));
CREATE TABLE outbox(event_id TEXT PRIMARY KEY);
INSERT INTO stock VALUES ('T1/WH1/A',5,7);
""")

def read():
    return c.execute("SELECT available,version FROM stock").fetchone()

def save_reservation(snapshot, request_id, qty, *, crash=False):
    available, version = snapshot
    if qty <= 0 or available < qty:
        return "REJECTED"
    c.execute("BEGIN")
    try:
        changed = c.execute(
            "UPDATE stock SET available=?, version=version+1 "
            "WHERE id=? AND version=?",
            (available-qty, "T1/WH1/A", version)).rowcount
        if changed != 1:
            c.execute("ROLLBACK")
            return "CONFLICT"
        c.execute("INSERT INTO reservation VALUES(?,?)", (request_id,qty))
        c.execute("INSERT INTO outbox VALUES(?)", ("reserved:"+request_id,))
        if crash:  # 故障注入：commit 前抛异常
            raise RuntimeError("before commit")
        c.execute("COMMIT")
        return "COMMITTED"
    except Exception:
        c.execute("ROLLBACK")
        raise

s1, s2 = read(), read()
assert s1 == s2 == (5,7)
print(save_reservation(s1,"R42",4), read())
print(save_reservation(s2,"R43",4), read())
print(save_reservation(read(),"R43",4), read())
assert read() == (1,8)
try:
    save_reservation(read(),"R44",1,crash=True)
except RuntimeError:
    print("rolled back:", read())
else:
    raise AssertionError("expected injected failure")
assert read() == (1,8)
assert c.execute("SELECT * FROM reservation").fetchall() == [("R42",4)]
assert c.execute("SELECT * FROM outbox").fetchall() == [("reserved:R42",)]
print("reservation/outbox:", 1, 1)
c.close()
```

实测输出（Python 3.12.16、SQLite 3.55.0）：

```text
COMMITTED (1, 8)
CONFLICT (1, 8)
REJECTED (1, 8)
rolled back: (1, 8)
reservation/outbox: 1 1
```

注意：该实验用于比较版本冲突和原子持久化，简化为单库存根；不实现生产幂等查重、鉴权、外部进程崩溃及消息传输。如果同键 R42 再次到来，应先在可信存储查询已提交的对应业务请求，核对 qty/sku/tenant 参数一致才返回原结果；数据库唯一约束防并发重复插入，不能让失败的重复写留下单独扣减。本例不实现重复请求回放。错误返回须区分业务拒绝、版本冲突、连接失败和提交结果未知；遇到连接中断不得直接假定 rollback，须按请求键查询。

如果只关心高并发数量限制，也可使用 SQL：

```sql
UPDATE stock
SET available = available - :qty, version = version + 1
WHERE id = :id AND :qty > 0 AND available >= :qty;
```

受影响 1 行代表此条件更新成功，0 行代表条件未命中（如不存在/不足/非法 qty），仍需同事务写预留记录。对复杂跨子对象不变量，不能把根的所有校验简化成一个计数器；需要根版本保护整个写入范围（包含子行更新）。若采用悲观锁，例如支持行级锁的数据库内在事务中 SELECT ... FOR UPDATE，第二方应等锁释放后按规则重新读取/判断；死锁、超时和隔离级别行为取决于具体 DB。数据库细节见 [ACID、事务边界与锁](../../04-Java后端架构/04-数据与持久化/03-ACID、事务边界、乐观锁与悲观锁.md)，这里保持在聚合的正确性边界内。

### 7.2 跨聚合唯一约束与保存契约

一个优惠码 PROMO 只有 1 次资格（从 0 开始）。两个不同订单版本分别为 3、9，T1/T2 都读到 quota=1；若仅按各自 Order.version 保存，两次都会成功，订单版本互不冲突。解决方案是建立共同的名额权威，如 `campaign_quota(id,remaining,version)` 原子扣减并记录领取键；若同库需资格与订单同时成立，可显式同一事务处理。若跨库允许订单待资格，状态管理与补偿要由业务确认。对于每用户只能领取一次，`UNIQUE(campaign_id,tenant_id,user_id)` 可以直接阻止重复键，但不是全活动总量限制，仍需配额权威。

仓储接口可设计为 `load(orderId) -> (Order,version)`、`save(order, expectedVersion)`，返回成功或冲突异常，而不是 `saveLine(line)` 让外部随意写。实际实现应在同一事务中进行根版本检查、保存变更的子行和 Outbox；任一步失败全事务回滚。事件对象在内存暂存不代表已提交，只有提交后才有资格发布对应事实；仓储一旦返回冲突，丢弃该旧内存状态和待发事件，重新加载重新判断。业务版本与 ORM 版本可以关联，但不能假定一个 ORM 自动对所有子对象改动传播根版本。

## 8. 跨聚合流程：事件与 Process Manager

领域事件（Domain Event）表示领域中已发生且有业务意义的事实，如本章销售的 OrderAccepted。命令（Command）表达希望做什么，如 AcceptOrder，可能被拒绝；事件记录已经发生什么，不能把失败命令也命名为 OrderAccepted。表行更新是技术变化，只有业务赋予其意义时才形成领域事件。

事件应包含足够解释事实的标识、时间、业务版本及必要快照，但不应直接序列化整个内部 Entity。内部事件可以服务当前上下文，跨边界的集成事件（Integration Event）则需要稳定发布语言、兼容演进和敏感字段审查；两者可以不同，不必把所有内部事件永久公开。

跨聚合采用事件或流程管理器（Process Manager）时，需要明确中间态。例如 OrderAccepted 后商业订单为 ACCEPTED，独立流程记录 WAIT_STOCK；库存预留成功才进入 WAIT_PAYMENT，授权成功才可形成 READY_TO_SHIP；失败则按业务规则取消、补偿或等待核实，而非覆写成交历史。流程管理器持久化每步状态、关联 ID、截止时间和重试记录，决定下一命令；它不应吞并所有聚合的内部规则。

本地业务更新与发件箱（Outbox）记录在同一事务提交，再由后台发布，避免更新成功但事件发送意图丢失。发布确认丢失仍可能重复，消费者按事件 ID 去重，并将去重状态与本地业务更新协调提交。订单实体版本可帮助识别旧事件，但不能只按时间戳排序；若必须顺序处理，需按业务 ID 分区或补齐缺口。

最终一致性（Eventual Consistency）必须说明何时可收敛、最长等待、查询显示什么以及失败怎样恢复。补偿是新的业务操作，比如释放预留，不是把历史抹掉。支付超时可能已执行，必须查询与对账；重试带业务幂等键。补偿持续失败需告警和人工处理，不能把“用了事件”当成一致性自然成立。

如果流程每一步都必须立即原子、无法容忍或补偿中间状态，应回头调整边界或采用明确事务协调方案。DDD 不要求异步优先，也不要求事件溯源（Event Sourcing，即以事件记录作为重建状态的主要依据）；领域事件可与普通状态表并存。

### 8.1 命令、事件、聚合状态及流程状态不能混为一个 Status

继续第 2 节 O42 数量 2、库存 5、报价 EUR 1800 分，区别于第 7 节两笔各 4 件的独立冲突实验。销售内部事件 OrderAccepted 表示商业事实；发布给库存/履约流程的集成事件只包含它们需要的数据（授权消费方才可访问）。

```json
{
  "eventId": "E1", "type": "OrderAccepted", "schemaVersion": 1,
  "tenantId": "T1", "orderId": "O42", "aggregateVersion": 1,
  "occurredAt": "2026-01-15T10:00:00Z",
  "items": [{"sku":"A","quantity":2}],
  "total": {"minorUnits":1800,"currency":"EUR"}
}
```

时间和版本用途不同：occurredAt 是业务时间；aggregateVersion 是该 Order 的因果序号，仅同根内可比较；schemaVersion 代表报文格式/含义，不能作为聚合版本；eventId 用来识别事实是否已处理（必须与生产方的唯一性范围一致）。不需要库存消费方看到客户邮箱、支付密钥或完整数据库实体；敏感数据用授权查询或专门最小快照。以上 JSON 为教学合同示意，不宣称真实标准。

Process Manager 持久化记录 `(T1,O42,flowVersion,state,reservationId,paymentRef,lastTransition)`，初始未创建。消费事实后发命令的预期过程：

| 接收的事件/输入 | 当前流程态 | 本地更新 / 下一命令 | 最终效果 |
| --- | --- | --- | --- |
| E1 OrderAccepted | 无 | WAIT_STOCK，写发送 ReserveStock(R42,A,2) 的意图 | 订单仍 ACCEPTED（不同根） |
| E2 StockReserved(R42,2) | WAIT_STOCK | WAIT_PAYMENT，写发送 AuthorizePayment(P42,1800) 的意图 | 库存 available=3，预留有效 |
| E3 PaymentAuthorized(P42,1800) | WAIT_PAYMENT | READY，产生 ReadyForFulfillment(O42,R42) | 履约可创建任务，不是已发货 |
| E4 ShipmentDispatched(F11) | READY | DONE | F11 已出库，销售成交历史保持 |
| E2 重复 | WAIT_PAYMENT/READY | 已处理 eventId，或状态和业务键防重复 | 不再次授权扣款，不改变库存 |
| PaymentDeclined(P42) | WAIT_PAYMENT | CANCELLING，发 ReleaseReservation(R42) | 不允许发货 |
| ReservationReleased(R42) | CANCELLING | CANCELLED，记录完成 | available 恢复到 5（假定无其他库存操作） |

流程态与聚合态各有维护者：取消流程达到 CANCELLED 不应直接 SQL 改库存或删除 Sales 历史，若需要显示销售订单取消，向 Sales 发送独立取消命令，由 Order 根据业务规则生成新的 OrderCancelled 事实。支付超时与明确 DECLINED 不同；先进入 WAIT_PAYMENT/UNKNOWN_RESULT 并查询 P42，不能因网络超时直接认为钱没扣。若库存预留有到期时刻，流程应有到期的合法状态、延迟授权冲突的补偿或人工路径；不能在预留已经过期时仅凭旧 E2 宣告可履约。

乱序反例：若 READY 前收到 ShipmentDispatched，不能直接推进 DONE，因为履约事实与关联状态不匹配。记录异常，按业务因果查询或暂存等待缺失事实，不是简单按 timestamp 排序或无限重试。若 P42 授权重复收到但 eventId 不同，单靠消费者 eventId 去重不够，应校验支付引用/金额/流程状态以及业务动作唯一键。

事务推演：消费 E2 时，把 inbox 去重记录、流程从 WAIT_STOCK→WAIT_PAYMENT、下一命令的 Outbox 在同一流程库提交。若提交前崩溃，三项都没有，E2 可重放；若提交后、确认消息前崩溃，重放读到已处理记录，不再新增 P42 命令；若发送 P42 后未写发送确认，Outbox 可能重发，Payment 必须以固定业务键 P42 防重复副作用。多个消费者并发更新同一 flowVersion 也需要条件更新及唯一约束。这里说明领域协作与中间态，不展开 broker/补偿实现，详见 [Saga](../03-分布式数据一致性/02-Saga编排、事件协同与补偿事务.md) 和 [Outbox](../03-分布式数据一致性/03-Transactional-Outbox、CDC与可靠事件发布.md)。

最终一致性不是没有时限：假设预留有效期 5 分钟，流程目标 30 秒内确认或显示待处理，4 分钟仍未知就查询并进入明确的异常处理；5 分钟到期不允许依据旧预留发货。具体数值是教学设定，真实业务需确定授权、预留和退款合同。若所有操作必须统一立即原子生效，不能靠把名称改成 Saga 来满足约束，应把一致性要求反馈到边界设计。

## 9. 如何发现和验证边界：从 Event Storming 到变化证据

事件风暴（Event Storming）是业务与技术共同梳理流程的协作方法。先沿时间线收集业务事件，再追问触发命令、执行者、决策规则、外部系统、异常和等待，标出双方理解不同或尚未确定的热点。它的产物是共同知识与待验证假设，不是贴纸颜色齐全的架构审批。

虚构工作坊从“客户提交订单”开始，发现“价格锁定”“库存预留”“付款授权”“发货”分别由不同人员认定成功；再讨论取消和超时，可能发现销售中的接受并不等于履约中的可发货。语言转折和不同不变量帮助形成上下文候选；同一事务必须保护的规则帮助形成聚合候选，两种边界不能混用。

用具体反例验证：客户改地址会不会改已发货订单？重复付款通知会不会重复确认？库存不足时订单应消失、失败还是保留等待？业务回答决定模型。随后用代码原型、状态转换测试、并发测试和契约示例验证可实现性，不要仅凭白板推导永远正确的边界。

上线后观察哪些概念总一起修改、哪些聚合冲突频繁、哪些接口暴露大量内部字段。频繁跨上下文同步变更可能是职责错误，也可能是少量真实跨域需求；应查原因再合并或拆分。模型演进记录语言、契约与迁移，不以类数量或服务数量评价 DDD 成熟度。

### 9.1 一场工作坊怎样产出可落地的规则而不是图

假设参与者有销售、库存、财务、仓库代表及开发者。先放事实再放触发命令和规则；每张卡至少带一个示例实体、时间和前后状态。

| 行为人 / 命令 | 事件（成功才有） | 条件或决策策略 | 反例 / 待确认 |
| --- | --- | --- | --- |
| 客户 AcceptOrder(O42,Q7) | OrderAccepted | 仍为草稿、报价匹配且未过期、已接受条款 | t=100 恰好到期按第6节拒绝 |
| 流程 ReserveStock(R42,A,2) | StockReserved | 库存>=2，R42 唯一且可验证 | available=1 时拒绝或排队？由业务定 |
| 流程 AuthorizePayment(P42,1800) | PaymentAuthorized | 本例由付款系统确认授权 | timeout 是未知结果而非拒绝 |
| 仓库 Dispatch(F11) | ShipmentDispatched | 有有效预留且支付授权、配送快照有效 | 预留已过期不能发货 |
| 客服 Cancel(O42) | OrderCancelled（何时形成由销售合同决定） | 未发货可取消并释放预留；已发货则走退货 | “取消”不同于删除订单 |

沿卡片顺序发现三个热点：报价与库存的时间约束不同、支付的授权与结算不同、包裹出库后不能简单撤销历史。将“Sales ACCEPTED 不等于 READY”写入共享语言，并为异常路径建立用例。Sales、Inventory、Payment、Fulfillment 是上下文候选；Order 不变量和 Stock 不变量分别归属根候选。下一步用第 6–7 节代码和提交实验验证模型可执行，再决定是否模块化或独立部署。若领域专家回答「成交必须在客户看来已经获得真实库存」，需修改 t1 词义或增加确认阶段，连同 API、事件与测试共同更新，而不是维持这张图不变。Event Storming 是发现和验证业务模型的协作手段，不自动生成微服务和类图。

## 10. 工程落地与架构取舍

领域层保存业务规则和状态转换，应用层编排用例、身份授权、事务与仓储，基础设施层负责数据库、消息和供应商适配。领域服务（Domain Service）承载不自然属于单个实体或值对象的业务规则，例如跨输入的定价策略；它不是微服务进程，也不应成为所有逻辑堆放的万能 Service。

查询可以使用专用只读模型，不必为了报表每次加载整批聚合。命令查询职责分离（CQRS）在这里首先是区分写规则和读展示的思路，不自动要求不同数据库或异步复制。若使用投影，要明确延迟，不能用过期查询结果作最终额度授权。

测试应覆盖值对象非法输入、聚合状态转换、不变量反例、版本冲突、事件重复乱序、上下文翻译及权限边界。使用快照与纯领域测试可以缩短反馈，数据库约束与并发语义则必须做集成验证，不能用内存假实现证明。

成本与安全同样影响边界。过度建模增加学习和维护负担，巨型聚合增加资源争用，过细网络服务增加尾延迟和故障点；发布全部实体会扩大敏感数据面。选择可解释的最小模型，重要规则集中但不神化纯粹层次。模型服务于业务演进，而不是让业务迁就框架模板。

### 10.1 应用服务、领域服务、工厂、仓储在调用链中各做什么

以下是围绕 O42 的框架无关伪代码（非独立可执行程序），使依赖方向和事务责任清楚：

```text
POST /tenants/T1/orders/O42/accept {quoteId:"Q7"}
    -> API: 从可信认证信息取得 tenant、actor；解析输入
    -> AcceptOrderUseCase.execute(actor, orderId, quoteId)
         assert canAccept(actor, tenant, orderId)  // 资源级授权
         begin transaction
         (order, v) = orderRepo.load(tenant, orderId)
         quote = quoteRepo.loadForOrder(tenant, orderId, quoteId)
         order.accept(quote, clock.now(), termsAcceptedFromTrustedRecord)
         orderRepo.save(order, expectedVersion=v)
         outbox.insert(OrderAcceptedPayload(order, version=v+1))
         commit
    -> HTTP 成功（只有 commit 成功才可声称接受）
```

认证、资源授权、事务与调用仓储在应用用例中；根决定能不能接受以及哪些状态可改；quoteRepo 标识使用可信持久数据，不能凭客户端的 amount 自行生成成功响应；领域对象不依赖 HTTP、ORM 或消息中间件。示例设定 termsAcceptedFromTrustedRecord 表示此前已保存的条款接受证据，生产应核对条款版本与授权关系。若并发权限变化需即时生效，要让权限校验与状态变化满足相应一致性，而不是把自报 actor 信任为事实。

领域服务例：报价策略需要顾客等级、商品快照和数量规则，不自然属于任何一个实体。输入 2×1000、VIP 折扣 10%，按本例非负金额以分向下取整 `discount = subtotalMinor * 10 // 100 = 200`，输出 Quote 数据，Order 接受并冻结结果；对 1005 分折扣得 100 分，不是 100.5 分，外部显示、税务及其他币种规则需另外定义。该计算服务不应该负责持久化或调用支付。创建复杂根时可以由工厂（Factory）集中生成稳定 ID、默认状态和经验证的对象；仓储重建已有根不应再次生成“创建订单”事件或把 ACCEPTED 重置为 DRAFT。保存时联动版本和子对象，见第7节。

若授权失败，用例在读取或写入资源前拒绝；若 quote 已过期，根拒绝，事务不提交；若 CAS 冲突，重新读并根据新状态决定是否需重试；若 commit 响应丢失，查询 O42 的已接受报价及请求幂等记录，而非再发一份事实。外部网络调用尽量不放入长数据库事务，付款放在独立流程。这种职责划分并不要求所有代码都做独立进程或总采用四层框架。

### 10.2 写规则模型与读模型的分离、测试定位

例如客服列表显示 1000 个订单摘要，只需 `orderId,status,total,updatedAt`，无需逐个加载 Order 的所有 line 和内部事件。读查询可在同一 DB 用专门 SQL/投影读取，减少对象重建；跨上下文报表也可用只读投影。如果投影最多迟 30 秒，当 O42 刚接受时页面仍显示 DRAFT 是读延迟，不意味着允许再次接受：写用例必须从权威根加载最新状态。若要求提交后立即可见，读自己的权威状态或使用明确读一致性机制，不承诺异步投影即时一致。更完整 CQRS 见 [读写模型](../03-分布式数据一致性/04-CQRS、Event-Sourcing与读写模型分离.md)。

| 测试层 | 具体输入 | 必须断言 |
| --- | --- | --- |
| 纯领域 | Money 1000 EUR+1 USD；O42 在 100 到期后接受 | 抛领域异常，状态仍 DRAFT |
| 持久化集成 | 两份 v7 库存快照，分别预留 4 | 仅一笔提交，另冲突且未留下事件和预留 |
| 契约/ACL | M2/R42、180 分结算、status=99 | 不关联 T1、不生成结算成功事实，错误类型明确 |
| 流程集成 | E2 重复两次、提交前异常、重放 | 下一命令业务键 P42 唯一，流程不跳过前置 |
| 权限 | T2 actor 试图操作 T1 O42 | 拒绝，既无订单更新也无 Outbox |
| 查询验证 | 投影还是 DRAFT，权威状态已 ACCEPTED | 写入按权威状态拒绝编辑，不依赖读模型延迟 |

不要用纯领域测试证明数据库锁、事务或 broker 去重。对于每秒几百次变更的热点 Stock，先观察实际版本冲突率、锁等待、重复命令数和聚合大小，再决定是否调整业务分区；若库存允许按仓库独立预留，则可按 warehouse+SKU 分根，若全仓统一限额必须由额外权威保护。简单 CRUD 场景仍可保留较少层次。

## 11. 面试练习：完整回答与连续追问

以下是本章模型设计练习，不是任何公司的官方真题。先画出对象、写入边界和状态，再推导结果。

### 问题一：DDD 的核心是什么？

**回答：**“DDD 用业务知识和共享语言指导软件模型。战略上明确模型在哪个上下文成立、上下游怎样协作；战术上用实体、值对象和聚合表达状态与规则。我先通过业务流程、事件、异常和不变量发现边界，再用测试与变化历史验证。它适合复杂规则，但简单 CRUD 不必强上全部模式，也不要求微服务。”

**追问：统一语言是不是全公司共享一个 Customer？** 不是。Sales 与 Support 对客户的关注点和规则可能不同，在各自上下文保持一致并通过契约关联身份，更利于独立演进。

### 问题二：限界上下文与聚合有什么不同？

**回答：**“上下文界定模型语义和责任，聚合界定局部立即一致的规则。一个订单上下文可包含多个聚合，一个聚合也可以只有根实体。服务部署还要考虑运行目标，不能把上下文、聚合和容器机械一对一。”

**追问：根据表关系能确定聚合吗？** 不能。外键表明存储关系，不表明必须原子成立的业务规则。应从不变量、生命周期和并发代价推导，再决定持久化实现。

### 问题三：如何保护库存不会超卖？

**回答：**“先让库存权威拥有预留规则，通过根或受控写接口执行；再用数据库版本条件或原子数量条件保证并发提交。两个请求都看到 5、各扣 4 时，必须只让一个成功，另一个重读后拒绝。单纯把检查放进 reserve 方法仍不够。”

**追问：冲突是否直接无限重试？** 不是。有限重试要重读并重新评估规则，考虑截止时间和热点；已产生外部副作用的请求还需幂等查询。持续冲突应检查聚合大小与业务分区。

**第二层：失败方改为预留 1 件呢？** 两方仍先读 v7；第一方提交后 DB=1/v8，第二方首次 CAS 失败，重读后 1>=1，允许重新计算并提交 0/v9。能否成功由新状态决定。

**第三层：两个事务都做绝对值 SET available=1，CHECK 不小于 0 能发现第二次吗？** 不能。两次写入均非负，但两张预留总量 8，实际只有 5。需要版本或数量条件、预留和记录的事务约束。若根版本不随子行变化而更新，单根不变量同样可能失守。

### 问题四：防腐层与普通 DTO 映射有什么区别？

**回答：**“防腐层保护内部语义，需处理外部身份、单位、状态和失败含义。比如遗留系统的已授权不能译成实际已结算。DTO 映射只是实现手段，若仍把上游枚举和规则散到内部，就没有达到保护目的。”

**追问：所有集成都需要厚防腐层吗？** 不需要。通用、稳定且可直接接受的模型可遵奉或薄适配；核心规则与上游差异大时，转换投入更有价值。必须考虑团队能否影响上游契约。

### 问题五：跨聚合一致性怎么处理？

**回答：**“先判断能否容忍中间状态。允许时用领域事件与持久化流程管理器协调，通过 Outbox 保留发送意图，消费者去重，超时查询与补偿收敛。若规则必须立即原子且无法补偿，就重新审视边界或显式事务协调，不能为了模式把需求改成最终一致。”

**追问：发布 OrderAccepted 是否代表其他上下文都完成？** 不代表。按第 2 节只证明成交报价固定且条款已接受，消费方仍有自己的状态、失败与延迟；不能凭这一事件发货或认定已结算。

### 问题六：给定 O42 的领域代码，判断值和状态（API/代码推演）

**题目：** 初始 draft 行 A×2、单价 1000 EUR 分，Q7 折扣 200、截止 t=100。t=98 调 replace_lines 为 A×3，t=99 尝试 accept(Q7,99,True)，会怎样？

**回答：** Q7 的 lines 是不可变 A×2，当前 draft 为 A×3。接受操作检查状态、身份和行内容，发现 mismatch 抛异常，draft 仍 A×3，没有已接受金额或 OrderAccepted。需要重新报价（或本例规则允许在未过期时恢复完全相同的行）。不能拿旧 1,800 分报价覆盖新数量。

**追问一：** t=99 恢复 A×2 后成功接受，客户档案和目录价以后如何影响订单？不改变已接受的不可变快照，总额仍 1,800 分。若业务要求改价/取消，要走新的有审计含义的命令，而不是直接改内部字段。

**追问二：** 两个 Money 值 10.0 和 10.00 在 BigDecimal 中 equals 为 false，业务上想它们相等怎么办？在构造值对象时统一币种精度及舍入、规范化相等策略，使 equals 与 hashCode 一致；若以 compareTo==0 自定义 equals，却沿用不一致的 scale-sensitive hashCode，就会破坏哈希集合契约。

**追问三：** 为何不把 Line 单独保存？至少一行与接受后不可改价都是跨行规则，若直接 saveLine 可绕过 root 和根版本；用根命令及同事务保存子行，读投影不受这条写入口限制。

### 问题七：根据上下游合同推导防腐层（接口与演进）

**题目：** 上游 v1 规定 2=授权、3=结算，M1/R42→T1/O42，应付 1800 分 EUR。收到 HTTP 200、status=3、cents=180，能否标记结算？

**回答：** 不能。传输成功只证明拿到响应，金额不匹配应生成受控异常或待核实结果，不进入已结算状态。ACL 要核对商户、请求引用、币种、单位、金额与合同版本，再交内部模型校验状态。不要在 Controller 中把 2 或 3 直接映射成一个 paid=true。

**追问一：** 改成 status=2 且金额正确？输出授权事实；履约政策可能允许发货，但财务不能记结算到账。该状态在不同模型里含义不同。

**追问二：** HTTP 请求从 Sales 发往 Payment，谁是上游？就支付模型而言 Payment 为上游，因为它决定被依赖的事实语义；请求方向不自动决定关系。

**追问三：** 若 Payment 为多个下游提供统一公开契约，同时拒绝个别下游变更需求？Open Host Service + Published Language 描述其公开交互；Sales 可采用 ACL，并不因为使用了标准 JSON 就必须 Conformist。若模型语义确实一致且变化成本低，薄适配即可。

### 问题八：跨聚合状态机崩溃及乱序（失败推演）

**题目：** flow WAIT_STOCK，收到 E2 并准备授权 P42，依次分析提交前崩溃、提交后未 ack、Outbox 已发送未确认、Payment 调用 timeout。

**回答：** 提交前崩溃三项（inbox、flow 更新、P42 发送意图）均回滚，允许重放 E2；提交后未 ack 会重复投递，但去重记录阻止重复业务迁移；发送后未确认可能重发 P42，接收方必须以业务键和参数一致性去重；timeout 是结果未知，需查 P42；只有满足授权及有效预留规则才能进入 READY。

**追问一：** 同一 PaymentAuthorized 以不同 eventId 再收到一次？eventId 去重未必命中，检查流程状态、P42、金额币种和业务动作唯一键防重复推进，不能再创建发货任务。

**追问二：** 如果支付事实比库存事实先到？不能仅以时间戳强制推进 READY；按关联 ID 查询权威状态或等待缺失前提，若授权存在而库存未预留/已到期，根据明确业务合同撤销授权或人工核实，不把中间态当成功。

**追问三：** 每个聚合都用了乐观锁是不是已经实现全局原子一致？不是。版本只保护它所约束的写入集合；跨不同根或数据库的已提交变更不能由另一个根的 rollback 撤销。若不允许中间态，重新考虑事务边界与协调成本。

### 问题九：领域服务和应用服务怎么选（工程实现）

**题目：** 接单请求验证权限、查订单和报价、计算折扣、接受订单、落库和通知，各逻辑放哪里？

**回答：** 应用层做鉴权、用例编排、可信报价读取、事务及仓储调用；折扣计算作为独立领域策略，输入为具备含义的 Money、会员等级、数量；Order 根检查报价匹配、有效期、条款和状态，保存时根版本控制竞争；提交时持久化发送意图，发布由基础设施完成。DTO/ORM 与 HTTP 细节不进入领域规则本身。

**追问：** 查询 1000 个订单摘要必须构造 1000 个聚合吗？不必；可按只读需求直接查询投影。若查询显示 DRAFT 而权威根已 ACCEPTED，写命令依然应从权威根读取并拒绝已接受后的普通编辑。纯读不变量与写一致性区别明确，不是 CQRS 必须建两个库的理由。

## 12. 扫雷自测与完整答案

1. **Sales 和 Support 的 Customer 字段不一样，是否违反统一语言？**  
   不违反。统一语言有上下文范围；不同模型反映不同规则。需要明确身份关联和交换契约，而不是强行共享一个不断膨胀的类。

2. **一个限界上下文能否先放在模块化单体中？**  
   可以。上下文是语义边界，部署是运行选择。先用公开接口、数据所有权和依赖检查落实边界，等有独立发布或隔离收益再抽取。

3. **Address 表有数据库 ID，就一定是实体吗？**  
   不一定。技术主键不决定领域身份。若只是订单不可变地址快照，按值建模即可；若业务追踪同一设施地址的生命周期，它可能是实体。

4. **把 Customer 的所有订单放进 Customer 聚合有什么风险？**  
   聚合可能无界增长，加载与锁范围过大，不相关订单更新也冲突。关联关系不等于立即一致，通常以客户 ID 引用独立订单更合理，除非存在必须共同保护的规则。

5. **聚合方法验证了数量，是否足以阻止并发超卖？**  
   不足。两个内存实例可同时看到旧值。需要提交时原子版本检查、条件更新或锁，失败方重新判断，防止丢失更新与重复预留。

6. **每事务一聚合是否是不可违反的技术限制？**  
   不是，它是减少耦合的设计指导。跨聚合本地事务可能合理，但需解释规则与代价；频繁共同提交提示应重新检查边界，而非机械异步化。

7. **Order 表更新事件能否直接作为外部领域事件？**  
   不应机械这样做。领域事件应表达已发生业务事实，外部契约要过滤内部结构和敏感数据。表更新可能只是技术修复或无业务意义字段变化。

8. **消费者收到两次 OrderAccepted，是否一定是生产者错误？**  
   不一定。发布和确认之间故障可造成重复交付。消费者需要去重与业务幂等，不能依赖“消息只来一次”，还要处理旧版本和乱序。

9. **ACL 在 DDD 与安全中是否指同一概念？**  
   不是。DDD 此处为防腐层，保护模型免受外部语义污染；安全 ACL 为访问控制列表，限制主体资源权限。防腐层存在并不证明访问已授权。

10. **Event Storming 完成后边界是否就固定了？**  
    不固定。它建立共同理解和假设，需通过异常案例、并发与契约测试及后续变更历史验证。业务变化后可调整边界，但要管理数据和契约迁移。

11. **T1/O42 与 T2/O42 同名，能否只用 orderId 关联外部通知？**  
    不行，租户间 ID 可重复。使用 tenantId 与 orderId 的组合或全局唯一键，同时核验外部 merchant/reference 映射及认证，避免越权和误更新。

12. **客户改通讯地址后，已成交订单保留 Address 对象引用是否安全？**  
    若引用的是可变对象，不安全。业务应保留不可变地址快照及必要版本，变更通过明确的订单配送修改命令而非共享引用传播。

13. **每个订单聚合都检查只有一个促销名额且版本不同，为什么仍能超发？**  
    因为它们更新各自不同的根，两个局部 CAS 都能成功。共同配额需要独立权威原子条件更新；每用户唯一约束解决的是不同规则，不等价于总量上限。

14. **数据库 UPDATE 返回 0 行但不抛 SQL 异常，能否继续插入成功事件？**  
    不行。WHERE 条件未命中，业务写入没成功，应回滚事务并区分冲突或业务拒绝。否则事件声称已发生的事实实际上不存在。

15. **将 event schemaVersion 从 1 改为 2，能否判断这是第二次订单变更？**  
    不能。schemaVersion 描述消息合同，aggregateVersion 描述该根状态序号，eventId 标识事实。它们不能互换，也不能跨根比较序号。

16. **预留 5 分钟到期，迟到 PaymentAuthorized 能直接触发发货吗？**  
    不行；它只证明付款侧事实，库存是否仍有效需由权威预留状态和流程策略判断。若已失效，应重新预留、撤销授权或按合同进入异常处理，不能依据历史事件跳过前提。

## 13. 速记、一手来源与验证边界

- 统一语言在上下文内部一致，模型不是全公司万能实体。
- 上下文界语义，聚合界不变量，部署边界另看收益和运行成本。
- 实体靠身份和值的变化延续，值对象靠值定义并集中规则。
- 聚合根控制入口，并发正确性仍要提交条件、锁与约束。
- 领域事件是已发生事实；跨聚合流程需持久状态、重复处理和失败恢复。
- 上下文映射表达协作与转换，防腐层保护语义，不代替安全授权。
- DDD 不是目录命名或模式数量，用业务例子与变化证据判断模型是否有用。

一手核验来源（2026-12-28 复核）：

1. [Microsoft Azure Architecture Center：Use domain analysis to model microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)，持续维护的厂商实践文档。用于核验战略分析、统一语言、上下文与协作映射的实践范围；它是厂商架构指导，不是 DDD 标准或强制一上下文一服务的保证。
2. [Microsoft Azure Architecture Center：Use tactical DDD to design microservices](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/tactical-domain-driven-design)，持续维护的厂商实践文档。用于核验实体、值对象、聚合与事件概念；本章明确区分设计指导与数据库技术能力，不把建议作为禁止跨聚合事务的定律。

3. [Eric Evans, Domain-Driven Design Reference (2015)](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf)，原作者的模式定义与总结，核验模型边界、Context Map、Shared Kernel、Aggregate、Repository、Factory 等概念。正文采用自行构造的商城例子；设计指导与 DB 约束区分。
4. [Java SE 21 BigDecimal](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html) 与 [Java SE 16 Language Updates](https://docs.oracle.com/javase/jp/16/language/java-se-language-updates.pdf)，核验 equals/compareTo 与 scale 语义及 record 正式版本。
5. [Python 3.12 dataclasses](https://docs.python.org/3.12/library/dataclasses.html)，核验 frozen 及生成相等比较的方法；frozen 不保证被引用的任意可变对象也不可变。
6. [SQLite：UPDATE](https://www.sqlite.org/lang_update.html) 与 [Transaction](https://www.sqlite.org/lang_transaction.html)，核验 WHERE 匹配行数及事务提交/回滚；实际 SQLite 版本 3.55.0。

**验证范围：** 第6.2、7.1节从最终正文提取两段 Python 实验实际执行通过（Python 3.12.16，SQLite 3.55.0），覆盖值对象非法输入、报价截止、集合别名、根状态拒绝、两份旧快照竞争、失败回滚以及预留/Outbox 同事务。SQLite 用确定性旧快照顺序提交，并未启动两个真实数据库连接同时争抢锁；异常为代码注入而非进程崩溃。其他业务图、状态表、伪代码和计算为静态推演；未运行 Java/ORM 框架、真实消息代理、外部支付、安全测试或 Event Storming 工作坊；没有生产吞吐或成本 benchmark。

**章节边界：** 本章聚焦 DDD 模型及局部规则，进一步的 [服务边界](03-按业务能力拆分服务与识别服务边界.md)、[数据所有权与团队自治](04-数据所有权、团队自治与康威定律.md)、[演进式拆分](05-服务粒度、分布式复杂度与演进式拆分.md) 以及消息和分布式事务均单列学习专题。
