# 03. API 版本、向后兼容、幂等性与错误模型

> 本章讨论 HTTP/JSON API 的演进与可靠写入。协议基线为 RFC 9110、RFC 9457、RFC 9745 与 RFC 8594；数据库示例以 PostgreSQL 17 为参考。Idempotency-Key 的冲突、重放与保留规则在这里是明确的应用契约，不假设所有平台行为相同。场景和数字均为教学设计。

## 1. API 契约：调用者能够依赖的行为

API Contract（接口契约）约束生产者 Provider（服务实现）与消费者 Consumer（SDK、移动端、其它服务）之间的交互：方法、URI、请求和响应的形状、字段的业务单位、默认值、可见资源、状态转换、错误、可重试条件、时限和副作用等。消费者与服务分别编译、部署；生产者不能假定调用者同时升级。

### 1.1 一个类型不变却破坏交易的例子

本文使用虚构订单商户 A，一笔订单 O42 的金额为 EUR 12.34，旧 API v1 规定 totalCents 为欧元分（整数）。旧消费者 C1 的展示/结算逻辑把字段除以 100。

~~~json
{"id":"O42","totalCents":1234,"state":"AUTHORIZED"}
~~~

如果服务直接把 totalCents 改成单位为元的 12.34，JSON number 类型仍成立；允许小数的旧消费者显示 EUR 0.1234，四舍五入成 EUR 0.12，使用整数类型的 SDK 甚至可能拒绝反序列化。对 100 笔同样的订单，按原约定总计 1234 欧元，新值经旧算法得到 12.34 欧元。错误不是 JSON 格式，而是字段语义。另一个例子：旧 POST /orders 返回 201，消费者知道订单资源已创建；将它改成 202 但没有操作查询模型，旧端可能把尚未持久完成的操作当作成功。

因此定义兼容性时固定消费者的**输入和可观察结果**：已合法的旧请求是否仍能被接受？旧客户端读取响应并执行后续操作是否仍正确？失效、重试、授权、时限是否仍满足公开约定？要明确兼容方向，不能只说“向后兼容”四个字。

### 1.2 演进时实际会出现的四个组合

S1=旧服务（只支持 v1 的 totalCents）；S2=新服务；C1=旧消费者；C2=新消费者。假设 S2 能接受旧格式并在 v1 响应同时提供 totalCents 与 money（可选新增字段），C1 忽略未知属性，C2 优先读取 money，若缺失则回退旧字段并只在已确认支持新输入时发送新格式。

| 组合 | 交互结果 |
|---|---|
| C1→S1 | 原始成功：1234 欧元分 |
| C1→S2 | totalCents 仍为 1234，额外 money 被忽略，成功 |
| C2→S1 | money 缺失，读取 totalCents，仍正确；不可给 S1 发送仅新格式 |
| C2→S2 | 支持新字段，EUR/1234 仍一致 |

若 C2 强制读取 money，C2→S1 失败；若 S2 不再返回 totalCents，C1→S2 失败。只跑 C2→S2 测试不能覆盖滚动部署、停留旧版移动端或回滚。常见术语：新提供方继续服务旧消费者是 backward compatibility；新消费者在旧提供方仍可工作（功能可能降级）是 forward compatibility 的一个常见部署语境。不同团队术语方向可能不同，直接列四格矩阵比争词更清楚。

面向开放客户，通常需保证 C1→新 S2；若要求服务与客户端可任意顺序发布，还要保证 C2→S1（例如通过能力判断、回退或延迟启用）。不能用内部 build number 代替外部契约版本。

## 2. 从请求接受范围和响应保证拆解兼容性

### 2.1 新字段、默认值、缺失与 null

以对现有 O42 的授权操作为例（不同于 §6 的新订单创建；此处仅展示业务字段），旧请求只表达授权（authorize，不执行实际扣款），新能力由 captureMode 控制。旧请求：

~~~json
{"orderId":"O42","totalCents":1234}
~~~

新模型（本文规定）：缺失 captureMode 表示旧行为 AUTHORIZE_ONLY；显式 null 非法（400）；可选择 CAPTURE_NOW 表示授权并立即扣款。处理流水：

| 输入 | S1 | S2 正确行为 | 错误实现 |
|---|---|---|---|
| 无 captureMode | 仅授权 | 仅授权 | 默认 CAPTURE_NOW，旧客户端发生新副作用 |
| captureMode=AUTHORIZE_ONLY | S1 不支持此字段，需客户端不发 | 仅授权 | 无 |
| captureMode=CAPTURE_NOW | S1 不理解 | 新能力实际扣款 | 忽略字段偷偷只授权 |
| captureMode=null 或未知值 | S1 不理解 | 400，不产生副作用 | 无条件当作默认值 |

新增请求字段可以不改变旧客户端的集合，但还要定义缺省语义和错误行为。若旧服务静默忽略新字段，C2 可能以为钱已扣实际只授权；在新请求侧宜默认拒绝未声明字段（必须符合原契约及扩展政策），显式协商支持能力再发送。不要机械要求所有 JSON 边界“宽进严出”。

响应相反：对扩展非关键成员允许未知字段，通常能降低客户端升级耦合。假设 C1 严格校验对象键恰好为 id,totalCents,state，S2 增加 money，C1 即使不读该字段也拒绝整份响应。使用严格生成 SDK、完全对象相等断言、固定字节签名的消费者都有类似风险（正确签名协议验的是实际被签数据，问题在于客户端自行重构旧形状/固定内容才验签）。要用真实读取路径验证，不把“JSON 天生可扩展”当证据。

在 Java 数据模型可用明确的默认值逻辑；response DTO 的新增字段是否可容忍依序列化配置而定，不保证所有框架一致。未知枚举同理，不是“忽略一个新属性”那么简单：

~~~text
旧 C1 分支: AUTHORIZED -> 显示待扣款
            CAPTURED   -> 发货
            FAILED     -> 失败终态
新 S2 新增: REVIEW_REQUIRED -> 待风控人工核验
~~~

严格枚举解码可能抛异常；宽松客户端可将 unknown 显示为待确认、保存原始字符串，禁止发货并刷新/升级。绝不能将未知默认映射 CAPTURED。对资金状态、不变量等关键字段，需要封闭安全状态集合或显式新能力，不只是提供 UNKNOWN 常量。

### 2.2 变更矩阵：给出能失败的组合

| 具体变化 | 受影响方向及结果 | 替代做法 |
|---|---|---|
| POST 旧请求允许缺失 note，S2 改必填 | C1→S2 400 | 先可选且旧默认不变，新 Major 再改变 |
| 响应 id 曾必有，S2 允许缺失/null | C1 需要 id 查询下一步而失败 | 保留输出保证，新增状态模型 |
| totalCents 重命名 amount | C1 读取失败，Schema 工具能发现 | 同源并行输出并迁移 |
| totalCents 从 EUR 分改元 | C1 数值错误，可能 Schema 不报警 | 不变旧单位，另设 money |
| 新枚举 REVIEW_REQUIRED | C1 switch 不认识；资金操作必须停 | 先安全回退/能力协商，必要时 new Major |
| state=PAID 查询默认从时间降序改升序 | 用旧 cursor 遍历会换顺序 | 排序固定；新显式选择/游标绑定 |
| 同步 201 创建改成 202 | C1 错将接受等同完成或不接受 202 | 新的异步操作模型/版本 |
| 409 永久冲突改为 503 | 旧 SDK 自动重试，耗尽预算甚至重复执行 | 保留稳定问题类别和恢复 |
| 请求校验：note 最大 1000 改 100 | 原合法 500 字符请求突然失败 | 兼容窗口、客户端迁移；安全约束例外说明 |
| 旧凭据被错误授予他人订单权限 | 修复后请求变 403/404 | 安全修复优先，通知与正确授权迁移，不留后门 |

响应结构放宽可选字段并不等于请求侧放宽：输入集合扩大可能兼容旧调用，但新输入诱发旧消费者无法理解的资源状态，仍需检查读路径。举例，v2 支持 JPY，旧消费者金额单位 EUR 分固定；即使 v2 创建请求没有影响旧 v1 创建，v1 的列表若混入 JPY 订单就会错误结算。要按资源访问范围、共享状态和用途验证，见 §3.3。

性能也可成为契约：客户端总 deadline=500ms，旧响应 200ms（教学假设），新服务需 2s；客户端每次 500ms 就放弃并重试，虽 schema 一致却无法按原行为完成。涉及保留期缩短、分页上限调整、权限变化、错误恢复等同理：明确对旧合法调用的影响，不能简单归为“非功能变化”。

## 3. 版本如何被选择、缓存如何区分、核心用例如何共享

### 3.1 三个可执行的路由契约

下面三种是不同设计方案，不要在同一个项目里无规则地叠加。对只支持 v1,v2 的 API：

| 选择方式 | v2 请求 | 路由及未指定/不支持时 |
|---|---|---|
| URI Major | GET /v2/orders/O42 | 网关路径→v2 adapter，旧 /v1 不变；不存在的 /v9 可 404 |
| 自定义请求 Header | GET /orders/O42 + API-Version: 2 | 固定路由后根据 header 选适配器；省略默认 v1，不支持/格式错误按本契约 400 + UNSUPPORTED_API_VERSION |
| Media Type 版本 | GET /orders/O42 + Accept: application/vnd.example.order.v2+json | 服务端根据可接受表述选择，若只有不支持的表述且采取严格协商则 406 |

Header 不应取任意拼写或“猜最新”；若版本信号冲突（例如 /v1 与 API-Version:2），本项目只允许 URI 版本信号或明确拒绝冲突，不默默降级。升级协议不能假定旧 SDK 会主动发送该 Header；网关、反向代理及应用都要传播同一值。

Media Type（媒体类型）版本需区分两个独立方向：Accept 是客户端想收到的响应表述，Content-Type 描述收到的请求内容。显式声明输出 v2 并不会把请求 v1 字段当 v2 格式。假定服务能将 v1 输入规范化后生成 v2 输出：

~~~http
POST /orders HTTP/1.1
Host: api.example.invalid
Content-Type: application/vnd.example.order.v1+json
Accept: application/vnd.example.order.v2+json
Idempotency-Key: k-42

{"merchantOrderRef":"cart-checkout-42","totalCents":1234}
~~~

服务用 v1 输入解析器读 1234 欧元分，用统一核心创建资源，选择 v2 响应序列化器并设置 Content-Type: application/vnd.example.order.v2+json。若请求 Content-Type 不支持，则本 API 返回 415（Unsupported Media Type）；若无法提供可接受响应则 406。RFC 9110 的 Accept 协商允许服务器在不愿按首选表述提供时选择 406 或忽略 Accept；这里选择严格模式，避免返回调用者不理解的版本。Content-Type 不认识和 Accept 不满足不是一类问题。

URI 方式容易在请求日志、网关路由、文档直接观察版本，链接迁移及多版本路径有成本；Header/媒体类型保持 URI 稳定，但增加转发、变体缓存、客户端工具等约束。Major 用于不能兼容的外部变化，不等于每次加字段；SDK 包版本、OpenAPI 文档版本和内部服务 build 不必具有相同数字。

### 3.2 Header 版本不正确处理缓存就可能跨版本返回

用非敏感、公开的商品目录资源 /public/prices/P7 举例，缓存默认按 method+URI 匹配：

~~~http
GET /public/prices/P7 HTTP/1.1
API-Version: 1
~~~

返回 200、Cache-Control: public, max-age=60，加响应体 {"totalCents":1234}。若没有 Vary，10 秒后另一消费者相同 URI 带 API-Version: 2，缓存可能直接返回 v1 表述，不进入源站路由器，C2 尝试读 money 失败。正确配置源站和真实 CDN/代理：v1/v2 及缺省变体都发送 Vary: API-Version；协商依赖 Accept 时 Vary: Accept（若还依赖 Accept-Encoding，则都列入），缓存复用需匹配相应请求头值或重验证。URI /v1 与 /v2 变为不同目标 URI，但仍需检查缓存的实际配置；不能认为所有 CDN 都自动可缓存任何 Header。响应被选的实体标签 ETag 也要匹配特定表述变化，不能给不同字节的 v1/v2 表述错误使用相同强 ETag。

订单带租户/用户敏感数据，本章示例使用 Cache-Control: private, no-store（no-store 禁止存储；private 禁共享），而不是只加 Vary 就宣称授权安全。请求认证授权和缓存隔离是另一维度，不在版本信号里信任 tenant。

### 3.3 Adapter：用内部金额类型表达新旧契约

~~~text
POST /v1/orders {totalCents:1234}
            -> V1RequestAdapter -> (EUR, minorUnits=1234)
POST /v2/orders {money:{currency:"EUR",minorUnits:1234}}
            -> V2RequestAdapter -> (EUR, minorUnits=1234)
                                      |
                                  CreateOrder
                                      |
                             持久化 amount,currency
                                      |
                             V1 / V2 ResponseAdapter
~~~

上图省略 merchantOrderRef、捕获模式等非金额字段，只展示金额适配。核心可用不可变 Money(currency,minorUnits)，以整数最小单位存储，校验金额范围/非负、币种和精度；教学系统只支持 EUR（2 位小数）和 JPY（0 位）。Java long 安全加减/乘法或 BigInteger/BigDecimal（按具体金额精度与约束），不能用 double 从元近似转换为分。V1 兼容映射是 EUR 1234→totalCents=1234；V2 为 {"money":{"currency":"EUR","minorUnits":1234}}。若 JPY 1234 元订单读 v1，则不能映射成 totalCents=1234，因为旧字段意为 EUR 分；不能随意换算汇率。可定义 v1 只可访问历史 EUR 订单的资源范围（明确对旧列表/计数契约的影响），或对无法表达的表示返回明确错误并迁移消费者；本教学部署在迁移前**禁用创建 JPY 订单**，直到旧资金消费者退出或具备处理能力。单纯加 adapter 不会自动解决共享数据/语义表达能力。

如果 v1 创建意图仅授权、v2 为立即捕获，两个适配器必须明确转换 captureMode；它们共享可表达这些差异的核心，不是把 if (version==1) 撒到 Repository、领域规则和支付服务。每个长期版本多一套入口映射与契约测试，安全修复要覆盖所有支持版本；核心不变量测试共享，减少组合爆炸。若真实业务无法通过参数表达差异，则分离用例，不为了复用而改变旧流程。

## 4. Expand-and-Contract（扩展—迁移—收缩）按兼容方向设计

### 4.1 原始状态、过渡状态与双字段冲突

t0：数据库 money 为 old totalCents=1234（固定 EUR），S1/C1 全量；目标 t4：money 对象表达多币种。

| 阶段 | 数据与服务 | 消费者 | 可验证结果 |
|---|---|---|---|
| t1 Expand | 增加 currency/amount_minor（旧值 EUR/1234 可无损回填）；S2 兼容读写旧数据；响应可选增加 money，先验证旧读取器能容忍 | C1 | 旧语义保持，两字段由同源生成 |
| t2 Migrate | S2 同时接受旧新输入；滚动中仍可能有 S1，暂禁新能力 | C2 读 money，缺失回退 totalCents；只发送已支持的输入 | C2→S1、C1→S2 仍正确 |
| t3 Enable | 确认所有服务实例能读新表示，所有需消费新状态/币种的消费者准备好 | C2 开始发送新能力 | 允许 JPY 或新状态前验证读写和回滚 |
| t4 Contract | 到新 Major 或达到公开旧契约退役政策后，移除旧入口与旧存储 | 已迁移或确认停用 | 旧版本不被静默路由新版本 |

采用单一事实：数据库统一 Money，返回 totalCents=1234 与 money.minorUnits=1234（currency EUR），不在两套代码独立计算；否则旧消费者显示 12.34、新消费者显示 12.35。迁移窗口请求双字段允许同时发送时（只展示金额部分）：

~~~json
{"totalCents":1234,"money":{"currency":"EUR","minorUnits":1235}}
~~~

按本契约 400 AMOUNT_FIELDS_CONFLICT；未选择任何一个，不由 JSON 属性先后覆盖。若一致（1234 与 EUR/1234），可转换为同一业务指令；缺失两字段、旧字段与 JPY 同时存在、过大整数或不支持精度均先校验失败。响应逐步新增前确认已有消费者可读，否则在新 Major 新增，不能先发破坏性数据再要求升级。

### 4.2 回滚不是把镜像换回 S1

假设 t3 S2 已写入 JPY 1234，S1 的读取假设所有金额 EUR 分；一键回滚 S1 会把 JPY 1234 显示 EUR 12.34 或直接无法读。消息 topic 也可能已有 REVIEW_REQUIRED，旧消费者不知道如何处理；缓存中的 v2 内容仍可能存在，未完成请求已经规范化为新版本。本次迁移的 rollback gate：未启用新数据语义前可回到旧镜像（已加列不影响旧代码，还需同步旧字段）；启用后只回到能理解新数据的兼容版本，必要时 forward fix，禁止执行会破坏金额的自动数据降级。若必须保留旧系统，先准备双读/兼容写及可逆规则，并验证 DB、消息、缓存和在途请求。不把 API 层迁移当完整数据库迁移，数据库实施另见相关章节。

## 5. 验证兼容：结构检查、真实消费者和部署矩阵

结构检查是必要但不充分。Schema 若规定 number，不能说明单位；若规定 integer，可能发现 12.34 但发现不了把 1234 分改成 1234 元。需要把消费者可观察行为的断言一起记录。

以 Pact Consumer-driven Contract（消费者驱动契约）为例，本章不展开工具安装细节：
1. C1 消费者测试在 mock provider 设置 provider state（O42 是 A 的 EUR 12.34 订单），向 mock 发 GET /v1/orders/O42，预期 200、id=O42、totalCents=1234。运行真实 C1 解析/展示代码，断言读成 EUR 12.34。
2. 测试通过后生成交互契约（请求、期望响应匹配规则、provider state 等），交给 Provider 验证。Provider 测试在真实应用 endpoint 设置同前置数据，重放合法请求，实际响应需匹配期望。
3. 如果只用整数类型 matcher，没有绑定该固定 state 的金额值，则金额语义变化可能躲过验证。关键金额场景需要具体值或业务测试。若用严格逐字 equality 比对全部响应，增加无关字段可能被误报；依实际消费者选择 matcher。
4. 将验证结果关联消费者版本/提供方构建/环境；发布前验证 C1/S2（线上还有 C1），C2/S1（若滚动/回滚可能遇到）和 C2/S2。只在 mock 返回 JSON 后断言自己的 mock 未验证真实提供方。

例如假设线上 C1=100 台移动端、C2=900 台，月结 partner=M 仅每月第一天触发。最新 SDK Pact 通过不能证明 M 或 C1 正确；需收集实际已登记依赖和适用版本。合同测试不证明并发同键、不重复扣款、授权回收、跨版本真实路由/缓存、数据库迁移或性能，需独立故障、集成、安全和性能实验。观察按注册 client_id、API Major、SDK 版本和有限路由聚合；不以完整 Token、请求体或用户 ID 当指标标签。回放/影子流量仅对只读或隔离模拟环境，写请求不能重复执行真实扣款。工具细节与契约门禁在下一章展开。

## 6. 幂等性：方法语义、业务意图、请求身份是三层问题

RFC 9110 §9.2.2 的 Idempotent Method（幂等方法）指重复同样的请求，其预期服务端效果与执行一次相同，而不是每次 HTTP 响应字节相同。DELETE /orders/O42 首次 204、再次 404，资源都不存在，仍可满足幂等语义；PUT 把备注设为 "leave at reception"，重复提交目标状态相同。服务仍可有每次尝试的访问日志。GET 等安全方法也幂等。POST、PATCH 不因方法名自动幂等，可以在业务协议中提供去重，或针对特定操作设计幂等。反例：POST /payments 语义为每次扣 1234 分，重复两次扣 2468 分，虽然 body 相同却可能是两个合法独立意图。

### 6.1 四种标识及其作用域

商户 A 在结算页提交订单 O42，金额 EUR 1234 分，使用本 API 自定义协议（Idempotency-Key 是 Header 名，本文不是某厂商或所有 HTTP API 的通用实装保证）。

~~~http
POST /v1/orders HTTP/1.1
Host: api.example.invalid
Content-Type: application/json
Idempotency-Key: k-42

{"merchantOrderRef":"cart-checkout-42","totalCents":1234}
~~~

客户端先生成足够唯一的随机键并把它与持久操作意图关联（例如本地待同步表）；在第一次发送前保存，进程崩溃重启后还能读取。如果用户明确再次下单则新建业务引用/键。不要仅把 body 的 hash 当幂等键，两笔金额一样的合法订单要能独立处理。

| 对象 | 例子 | 作用 |
|---|---|---|
| Idempotency key | k-42 | 同一业务意图的多次网络尝试保持不变 |
| Request/Trace ID | trace-1、trace-2 | 各自链路诊断，可跨服务关联；不等于请求去重 |
| Stable operation identity | create-order | 服务端命名的业务动作，跨 v1/v2 语义相同时相同 |
| Business resource/reference | O42 / cart-checkout-42 | 订单实体/业务端唯一引用，可作更长期防重复或恢复查询 |

服务端以已认证租户和商户范围、operation_name、request_key 为唯一命名空间（本例 actor_scope=merchant-A，来自可信身份；更细的用户级授权仍每次检查）。保存请求指纹、状态、结果及失效时间。不同租户 A/B 发 k-42 不共享记录：不能仅以 key 作为全局数据库查询条件，更不能仅用“知道 key”作为授权。

| 尝试 | 记录状态/指纹 | 服务端本契约 |
|---|---|---|
| A create-order k-42, EUR 1234 | 不存在 | 认领并执行 |
| A 同键同输入，已完成 O42 | 相同、COMPLETED | 重放 O42，不创建 O43 |
| A 同键但金额改 EUR 1334 | 不同 | 409 / IDEMPOTENCY_KEY_REUSED，保持 O42 不变 |
| A 同键同输入，异步操作已接受但未完成 | 相同、PENDING/RUNNING | 202 与同一 operation URL；不另启支付 |
| B 自己的 k-42 | 另一作用域 | 可创建 B 自己的新订单（先授权） |
| A 权限撤销后重放 | 即使记录匹配 | 403/不可见响应，不泄露历史结果 |

请求头长度、可用字符和缺失行为是应用契约；例如该 POST 强制 key，1–128 ASCII 字符，缺失/非法返回 400；状态 409 与 202 也为本 API 选择。认证、基本格式与业务前置检查要独立，不能绕过。对于短同步事务并发第二请求可能等待唯一约束，超出预算返回可恢复的错误（§7）；不要将“处理中的 202”返回给没有持久可查 operation 的同步接口。

### 6.2 指纹怎么生成，为什么不是原始 JSON 字符串

三个输入：

~~~json
{"merchantOrderRef":"cart-checkout-42","totalCents":1234}
~~~

~~~json
{"totalCents":1234, "merchantOrderRef":"cart-checkout-42","captureMode":"AUTHORIZE_ONLY"}
~~~

~~~json
{"money":{"currency":"EUR","minorUnits":1234},"merchantOrderRef":"cart-checkout-42"}
~~~

本 API 规定 v1/v2 无 captureMode 时均保留旧 AUTHORIZE_ONLY，且 v1 totalCents 是 EUR 分。因此三份在同一作用域内被规范化成同一指令（先完成版本适配、类型/权限校验）：

~~~json
{"action":"create-order","captureMode":"AUTHORIZE_ONLY","currency":"EUR","merchantOrderRef":"cart-checkout-42","minorUnits":1234}
~~~

对这个确定性结构的编码计算 SHA-256（指纹算法版本 fp-v1）；字段排序、JSON 空白不影响。traceId、Accept（只选择输出投影）不进入指纹，实际 target resource、金额、币种、业务引用、收款方、影响效果的模式必须进入。改变为 CAPTURE_NOW 就必须产生不同指纹；如果两个 API 版本默认副作用不同，缺省也会映射成不同指令。同键不同键值拒绝，不能“只 hash 业务 id”就让修改输入悄悄通过。

原始字节 hash 方案简单，若同一客户端保存并原样发送请求可以采用，但 JSON 属性重排和显式默认值会被视为不同。语义规范化需拒绝重复 JSON 成员（如 {"totalCents":1234,"totalCents":1334}，不同解析器可能 first/last wins）；本契约 amountMinor 必须为精确整数，禁止浮点、超范围、模糊数字，币种大写允许列表。缺失与 null 不总等价，明确 captureMode 不接受 null。RFC 8785 的 JCS 是对符合 I-JSON 的 JSON 数据作确定性编码（属性排序、数字序列化等），不是从 arbitrary JSON 数字/默认值自动推断业务相等，也不是任意 json.dumps(sort_keys=true) 的同义词。本章实验只对受控整数/字符串模型编码，非通用 JCS 实现。

指纹版本存于记录；保留窗口内若规范化函数升级，检查旧记录时用其原有版本/兼容转换，不能把 fp-v2 摘要直接与 fp-v1 比较或把同键操作派到另一个 namespace。旧客户端重放时若新适配默认改变必须拒绝冲突而非重新执行。指纹摘要不是加密，低熵金额等可被枚举；限制访问、最小化响应/日志，必要时使用受管理密钥的 HMAC 作指纹，明确密钥轮换与旧记录策略。即使 fingerprint 匹配仍需验证授权。

## 7. 本地事务幂等：精确的 SQL、时序、失效窗口

### 7.1 记录结构与同步短事务

PostgreSQL 17 示例（命名参数由客户端绑定，SQL 片段为说明；完整生产需事务管理、校验、索引、保留策略）。先聚焦本地订单创建，不在事务内调用远程支付。订单表的 business_ref 作为长期的第二道防线。

~~~sql
CREATE TABLE orders (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id text NOT NULL,
  actor_scope text NOT NULL,
  merchant_order_ref text NOT NULL,
  currency text NOT NULL,
  amount_minor bigint NOT NULL CHECK (amount_minor >= 0),
  UNIQUE (tenant_id, actor_scope, merchant_order_ref)
);
CREATE TABLE api_requests (
  tenant_id text NOT NULL,
  actor_scope text NOT NULL,
  operation_name text NOT NULL,
  request_key text NOT NULL,
  fingerprint_version integer NOT NULL,
  fingerprint bytea NOT NULL,
  state text NOT NULL CHECK (state IN ('IN_PROGRESS','COMPLETED')),
  resource_id bigint,
  response_status integer,
  response_body jsonb,
  expires_at timestamptz NOT NULL,
  PRIMARY KEY (tenant_id, actor_scope, operation_name, request_key),
  CHECK (state <> 'COMPLETED'
         OR (resource_id IS NOT NULL AND response_status IS NOT NULL))
);
~~~

为 ORD(A;k-42) 定义在 READ COMMITTED 一笔事务里：

~~~sql
BEGIN;
INSERT INTO api_requests
  (tenant_id,actor_scope,operation_name,request_key,fingerprint_version,
   fingerprint,state,expires_at)
VALUES (:tenant,:actor,'create-order',:key,1,:fp,'IN_PROGRESS',:expiry)
ON CONFLICT (tenant_id,actor_scope,operation_name,request_key) DO NOTHING
RETURNING request_key;
~~~

返回 1 行是本次认领；此分支执行订单 INSERT ... RETURNING id，再 UPDATE api_requests SET state='COMPLETED',resource_id=:id,response_status=201,response_body=:stable_projection WHERE 唯一键匹配。要求更新恰好一行；COMMIT 后才向客户端返回 201 和 Location。任何错误在 COMMIT 前回滚，不提交不完整请求记录。本同步示例失败响应策略为：格式/授权等前置失败不认领，事务内确定性业务拒绝回滚整个事务并返回稳定错误；若应用需要保存可重放的拒绝结果，须另外定义终态 FAILED_FINAL、错误 payload、无资源的约束及重试语义，不能把它混成成功的 COMPLETED。

返回 0 行代表本次没有认领。**下一条** SELECT 按可信唯一键取已提交记录，比较指纹版本/内容及权限、expiry 策略，根据状态重放或报冲突；不执行 INSERT orders。不是在同一条 SQL 的 CTE 中假设已经能读到竞争方。若查不到（例如并发合法清理或其它异常），结束本事务、按保留期规则核对业务引用/有限重试，不能直接绕开约束创建。若新 key 但 business_ref 重复，订单唯一约束同样阻止第二单；必须回滚并查询原业务单、核对输入/权限后按接口政策返回既有结果或业务冲突，而不是吞 SQL 错误。

### 7.2 两个连接竞争同一个 key

初始没有 k-42 和订单。T1、T2 都以 A/merchant-A/create-order/k-42 与完全相同的 fp 发起事务，PG 默认 READ COMMITTED：

| 时刻 | T1 | T2 | 别的事务可见 |
|---|---|---|---|
| t1 | INSERT api_requests 返回 1 | 尚未写 | 未提交请求对正常读不可见 |
| t2 | INSERT orders 得 id=42 | INSERT 同唯一键，等待冲突事务决定 | 无已提交订单 |
| t3 | UPDATE 记录 COMPLETED,42 | 仍等待 | 无已提交订单 |
| t4 | COMMIT | 唯一约束判定冲突，DO NOTHING 返回 0 | ORD42 和请求记录同时持久 |
| t5 | 201 O42 | 新 SELECT 读 COMPLETED,42，比较 fp 后重放 | 只有一个业务订单 |

PG 17 READ COMMITTED 的每条语句获新快照；ON CONFLICT DO NOTHING 可以因 INSERT 命令快照未见的另一事务产生冲突而不插入，因此需要下一条 SELECT。若 t4 T1 ROLLBACK，T2 可获得插入权并执行，之前分配的 ID 可能有空洞（sequence 分配不是事务回滚的业务承诺）；不能保证新单一定仍叫 42。若 T2 fp 不同，等待后发现已有记录，返回 409，不执行任何第二次业务操作。

常见错误：T1 和 T2 都先 SELECT 没找到，再各自创建订单；除非有效唯一约束阻止，同步时序会创建两笔。单 JVM synchronized 只能约束这台实例；Redis SET NX EX 锁可能在暂停时过期、新执行者进入，且外部副作用与锁状态不同事务。唯一键与业务事务要协调，而不是仅先查再写。

PostgreSQL 的普通 unique violation 使该事务进入失败状态，JPA catch Exception 后继续用同事务 SELECT/COMMIT 不能恢复；使用 ON CONFLICT 或正确 savepoint/rollback，或在新事务读取。REPEATABLE READ/SERIALIZABLE 可能因为并发更新出现序列化错误，回滚并重新执行整个事务、重新检查 key。锁等待也耗连接并可能超时；例如用数据库 lock_timeout/statement_timeout 与请求总 deadline 配合，在超时后回滚并返回本协议允许的有限同键恢复，而非无限忙等。不要假定所有数据库有 PG 的 SQL 语义和并发可见性。

### 7.3 COMMIT 和 HTTP 是两种确认

| 故障 | DB 的可能状态 | 准确恢复方式 |
|---|---|---|
| 创建订单后、COMMIT 前进程退出 | DB 回滚事务（连接结束后），业务及 key 未提交 | 同键重新竞争 |
| COMMIT 成功后响应丢失 | ORD42+COMPLETED 已持久 | 同键重放 201/Location |
| 发送 COMMIT 后连接断开，无确认 | 可能已提交或未提交，客户端不能判定 | 新连接查询稳定 key / 业务引用，同键重新按仲裁协议处理 |
| 已提交，故障切换到落后副本 | 若系统允许已确认事务丢失，记录和资源可能缺失 | 按数据库持久/复制契约与恢复点核对；外部效果必须对账 |

客户端超时只是没有得到结果，并不证明服务端取消。幂等事务能协调本地写入和记录，不涵盖跨系统真实扣款。不要在业务方法里先创建订单并提交、再异步写幂等表到缓存，崩溃间隙会导致第二单。SYNC 模式的 IN_PROGRESS 未提交时其它事务通常不能读取；T2 等唯一锁或超时，不能直接根据 SELECT 不存在断言没人在处理。

### 7.4 若必须短响应，持久操作状态另行设计

异步接受模式：请求事务共同保存操作 op-42=QUEUED 与 Outbox/待执行记录，COMMIT 后才返回 202、Location:/operations/op-42；同 key 返回相同操作地址。worker 通过条件状态/租约认领，而非每个 HTTP 重试重新执行。

~~~text
QUEUED -> RUNNING(epoch=1,lease=t+30s) -> SUCCEEDED | FAILED_FINAL
                              |
                              +-> UNKNOWN/RECONCILING (远端结果未知)
                                -> SUCCEEDED | FAILED_FINAL | MANUAL_REVIEW
~~~

本地写入受 epoch（单调执行代次）约束：W1 pause 40s，W2 在 30s 后接管 epoch=2。W1 恢复时如执行 UPDATE operations SET ... WHERE id='op-42' AND epoch=1，受影响行数为 0；本地副作用与 epoch 检查需在同一事务协调（锁定认领行或条件写，不能先读 epoch 再无条件写）。租约过期不是旧 worker 已停止；外部支付不一定理解本地 epoch，必须另有下游去重/状态查询，见 §8。立即可读的 IN_PROGRESS 与同步单事务未提交标记不是一回事。

## 8. 跨系统副作用、结果重放、跨版本及保留窗口

### 8.1 支付故障时序：Outbox 不是 exactly-once 的魔法

教学系统在本地 op-42 对应扣款 EUR 12.34，稳定外部键 p-A-42；假设支付服务支持同商户相同键同金额的去重、按键或交易引用查询且保留时间覆盖恢复窗口。Outbox 是同本地业务事务写入的待发送记录，用于在提交后可靠地尝试发送，不表示支付已成功。

| 时点 | 订单 DB/Outbox | 支付系统 | 结果 |
|---|---|---|---|
| t0 | op-42=QUEUED, outbox event=p-A-42 同事务提交 | 无扣款 | 可返回 202 |
| t1 | W1 认领，op RUNNING | 请求 charge(p-A-42,1234) | 尚未得到结果 |
| t2 | W1 等响应 | 实际扣款一次，paymentId=P9 | 网络响应丢失 |
| t3 | 本地 UNKNOWN，W1 崩溃或租约过期 | P9 已存在 | 不把失败视为未扣 |
| t4 | W2 以同 p-A-42 查询或重试；不能生成新 key | 返回 P9，实际扣款仍 1234 | 核对金额/订单/状态 |
| t5 | 条件确认 epoch、保存 P9、状态 SUCCEEDED；持久标记待发记录完成 | 同一 P9 | 重放 op-42 的完成结果 |

Outbox 的发送者可能在发送后、记录确认前崩溃，并重复发送；它解决本地意图可靠发布而不保证外部恰好一次，必须让接收方也支持去重。不要持有 DB 事务等待任意长远端网络；这样既无法回滚远程已提交扣款，又占连接和锁。

如果支付商不提供幂等或结果查询，t4 的盲目 charge 可能第二次扣 1234（总计 2468）。此时没有仅靠本地锁/数据库就能区分 t2 成功但响应丢失与请求从未到达的方法。采用 UNKNOWN/人工核对、账单/商户引用查证；不能证实前暂停再次扣款。已证实多扣需受控退款（新的退款业务意图、唯一退款引用、查询状态），Saga 补偿可能失败也要有状态、重试与对账，不是自动回到原时刻。外部键的保留期必须覆盖重试；超期才重发不能依赖旧去重承诺。

### 8.2 重放的是业务结果还是 HTTP 字节？

定义本 API 同版本成功重放返回原 201、原资源 ID/location、稳定创建快照；Date、traceId 等反映本次传输。绝不盲目重放旧 Set-Cookie、授权 token、已过期签名下载 URL；按当前认证授权重新检查。若采用只存 resource_id 后重新投影最新数据，结果可变化，例如首次 O42 state=AUTHORIZED、后变 CAPTURED，第二次 body 不再是首份。两者都可防重复，但必须明确选择：这里普通读 GET 当前状态，幂等 POST 返回创建快照；快照受删除/隐私策略限制，若无法安全返回旧数据则约定重放不披露、仍不得创建第二单。

跨版本示例（参见 §6 指纹）：

~~~text
v1 POST k-42 {totalCents:1234,...} -> create-order -> O42
HTTP 响应丢失，SDK 升级
v2 POST k-42 {money:{currency:"EUR",minorUnits:1234},...} -> 同指令
~~~

如果唯一键包含 /v1 与 /v2 URI，第二请求落入不同 namespace，可能重复执行业务；必须跨版本用稳定 operation_name=create-order，复用指纹与业务引用。返回 v2 能理解的 O42 创建结果投影（EUR/1234），不是把 v1 JSON 原样给 v2；可存版本中立的资源/创建快照供投影，或明确限制不可无损重放时的错误与查询指引。若 v2 请求其实 CAPTURE_NOW 而 v1 只 AUTHORIZE_ONLY，同 key 指纹不同，应拒绝 409；不能把授权与扣款当同一个业务效果，也不能静默再扣一次。不同动作使用稳定命名空间且明确其业务关系。客户端若想执行授权后的 capture，应调用单独且合法的业务动作、使用其意图键。

### 8.3 过期不是可重做许可证：容量、租约与恢复期限

假设公开幂等窗口 24h，100 个**新键**/秒（重试复用键），86400 秒×100=864 万条记录；每条有效负载平均 1024 字节约 8.85 GB（约 8.24 GiB），尚未计行头、索引、日志、复制、备份与峰值。延长到 7 日，条目约 6048 万、有效负载约 61.9 GB；具体存储取决于记录大小和数据库实现。合理分级：返回必要结果或资源引用，配置每租户键数/长度/配额；后台按过期终态分批清理/归档，避免单事务删数百万记录导致锁/日志膨胀。若用 PG 分区优化清理，必须先验证分区唯一约束的适用条件，不能把唯一键因按天分区变成仅单日唯一而允许重放（长期业务引用仍保护订单）。

t=23h59m 重试 k-42：记录仍在，O42 重放。t=25h record 已清：API 不能承诺此前历史结果仍可重放；若 business_ref=cart-checkout-42 长期唯一仍存在，拒绝或恢复既有 O42，不增加订单。若没有长期引用/墓碑，单靠过期 key 可能再次执行；尤其资金业务要按实际离线、队列重投、合作方补发和灾难恢复窗口设计额外保护。有效期检查要以可信服务时间与明确契约为准，不信客户端 clock；不能删除状态 RUNNING/UNKNOWN 的记录只因为到期，新请求可能接管时旧 worker 仍支付。清理需状态与认领互斥、先完成核对并保留必要的引用/墓碑、对仍未终态的操作告警或人工处理。权限撤销也必须先检查，不能为了兑现重放继续泄露旧信息。

## 9. 错误模型：从 HTTP 状态到稳定恢复策略

### 9.1 Problem Details 的对象和解析行为

RFC 9457（取代 RFC 7807）定义 problem detail JSON 的标准成员（并非全部必填）：type（URI reference，问题类型标识；缺省 about:blank）、title（简短类型描述）、status（源服务实际 HTTP 状态的便于传递的副本）、detail（本次问题说明）、instance（特定事件标识 URI reference）。应用可扩展 code、traceId、retryable、fieldErrors 等。消费者用稳定 type/code 决定行为，不解析可能翻译/改词的 title/detail。实际 HTTP 状态和 Problem status 发出时必须一致；代理可能改变状态，因此客户端按实际 HTTP 语义处理而非让 body 覆盖传输状态。标准要求消费者忽略不识别的扩展成员，不代表所有业务错误都必须被静默忽略。

本例 A 将 k-42 用于 1334 分，而已完成指纹对应 1234 分：

~~~http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
Cache-Control: no-store

{"type":"https://api.example.invalid/problems/idempotency-key-reused",
 "title":"请求键已用于不同输入",
 "status":409,
 "detail":"请核对原请求；新业务意图需要新的请求键。",
 "instance":"/problem-occurrences/err-87",
 "code":"IDEMPOTENCY_KEY_REUSED",
 "traceId":"trace-attempt-2",
 "retryable":false}
~~~

type 标识错误类别（不应将 traceId 拼到 type），instance 标识具体一次发生的事件（不要求一定能 GET；如果提供查询必须授权）。traceId 与 key 和资源 ID 的关系见 §6；可以在受控日志关联这些 ID，但不把高基数 ID 当 metrics label。此处不给出原金额或另一客户的响应，不暴露原始 SQL exception、堆栈、连接串或凭证。若校验失败，可使用 400（本 API 选择）+ fieldErrors:[{"pointer":"/money/minorUnits","code":"INTEGER_REQUIRED"}]；pointer 供前端定位字段，格式参照 JSON Pointer（每段以 / 分隔，成员名中的 ~ 编码为 ~0，/ 编码为 ~1）。别回显非法的卡号/凭证。可另约定 422 语法可读但领域不能处理；选择后保持含义稳定。

Spring Framework 6.2 ProblemDetail 提供标准字段与扩展属性，Spring MVC 默认以 Jackson2ObjectMapperBuilder 配置 Jackson 的 ProblemDetail mixin（若自定义 ObjectMapper，需核验配置） 将扩展属性渲染为 JSON 的顶层成员。示意 Java 代码（业务异常已由应用层转换为本领域类型，省略 imports；未在真实 Spring 服务运行）：

~~~java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(IdempotencyKeyReused.class)
    ResponseEntity<ProblemDetail> reused(IdempotencyKeyReused ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(
            HttpStatus.CONFLICT, "请核对原请求");
        p.setType(URI.create("https://api.example.invalid/problems/idempotency-key-reused"));
        p.setTitle("请求键已用于不同输入");
        p.setProperty("code", "IDEMPOTENCY_KEY_REUSED");
        p.setProperty("retryable", false);
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .contentType(MediaType.APPLICATION_PROBLEM_JSON)
            .cacheControl(CacheControl.noStore())
            .body(p);
    }
}
~~~

从数据层将可确定的唯一键冲突转换为领域异常时应保留 cause 供内部日志；不能把所有 DataIntegrityViolationException 都当成 key 冲突（可能是非空/其他唯一约束故障），且应先按 §7 事务规则回滚/查询明确约束与状态。全局 handler 处理未预期异常时向外发通用 500 与可追踪 ID、内部保留受控诊断信息。Spring 具体异常映射、响应协商和 traceId 注入要按本应用配置验证，不因框架类存在就自动实现全部协议。

### 9.2 选择错误后，客户端下一步动作才是核心

| 情况/示例 | HTTP（本契约或标准语义） | 合理恢复 |
|---|---|---|
| 语法错误、无 Idempotency-Key、未知请求字段 | 400 | 改输入，不原样重发 |
| 凭据无效或过期 | 401（按 RFC 9110 带 WWW-Authenticate challenge） | 有界刷新/重新身份认证 |
| 已认证但 A 无对象权限 | 403 或按隐藏存在性的策略 404 | 停止，重新授权；不要无限刷新 |
| 请求内容格式不支持 / 输出无法协商 | 415 / 406 | 修改 Content-Type / Accept |
| 同 key 不同指纹、订单状态不允许 | 409 + 具体 type/code | 不自动生成新键；核对意图或状态 |
| If-Match 不成立（参见前章） | 412 | 重新读取版本并由业务合并/确认，不去掉条件 |
| 未满足语法可读的业务输入约束 | 422（或已书面定义的 400） | 修改业务输入 |
| 配额/速率超限 | 429（RFC 6585） + 可选 Retry-After | 限速、延后且保留同键 |
| 短期不可用/数据库锁等待超限 | 503 + 可选 Retry-After | 有预算且可安全重试时同键再试 |
| 未预期内部故障 / 网关超时 | 500 / 504 等 | 不确定是否执行，先同键协议或查状态 |
| 远程支付状态 UNKNOWN，有已持久 operation | 202 与操作状态链接（不是错误终态） | 查操作，禁止盲目另起扣款 |

不应把所有错误包装为 HTTP 200（批量部分成功的显式 envelope 另有语义），否则通用 HTTP 软件、告警、缓存、SDK 错误路径都失效。客户端要接受网关返回非 JSON 的 502/503，例如 HTML；解析失败不代表业务成功，也不能抛二次 JSON 解析异常吞掉原 HTTP 状态。对未知错误类型，依据外层状态、操作安全性和公开恢复协议保守处理，不按陌生 code 做危险动作。

### 9.3 Retry-After、重试乘法、结果未知的可推演例子

Retry-After 可为 HTTP-date 或非负整数秒。429 或 503 返回 Retry-After: 2，当前尝试消耗 0.3s，总 deadline=1s，仅剩 0.7s：等待 2s 后本次预算已耗尽，直接结束当前调用并告知可恢复，或持久化任务由独立预算稍后恢复，而不是立即发送。deadline=5s 时可在约 2s 后（按策略只加非负抖动）使用同 key 再尝试，仍要留出本次请求预算。若错误设 retryable=true，也不覆盖这个计算。

如果客户端、网关、支付 SDK 三层都最多 3 次尝试（含首次），最坏一次用户意图触发 3×3×3=27 次下游尝试；不是 9 次。仅在责任层设置重试，或传播总预算、限制下游重试叠加，使用指数退避和抖动避免所有客户同时恢复。详细稳定性策略在后续超时/重试章节；此处重点：状态码/业务错误类别决定是否有恢复动作，幂等键保证同意图，时间与次数预算控制成本。

## 10. 弃用（Deprecation）与退役（Sunset）：信号、迁移事实、真正关闭

RFC 9745（2025-03）规定 Deprecation HTTP Header 使用 Structured Field Date（@ 后的 Unix 整数秒）；它告诉消费者预定或已经弃用的时点，不自动改变资源行为。RFC 8594（Informational）规定 Sunset Header 使用 HTTP-date，表示预计不再提供资源的时点提示；不是 TTL/缓存失效日期，也不保证严格直到该时点一直可用。两者同时存在时 Sunset 不得早于 Deprecation。示例为教学日期，由标准日期库生成：

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Deprecation: @1798761600
Sunset: Wed, 30 Jun 2027 23:59:59 GMT
Link: <https://developer.example.invalid/migrate/orders>; rel="deprecation"; type="text/html"
~~~

Deprecation 对应 2027-01-01 00:00:00 UTC，Sunset 2027-06-30 23:59:59 UTC。@1798761600 是秒而不是毫秒，不是随意 true、字符串 ISO 时间；Sunset 按 HTTP-date（含 GMT 和正确星期）发出。Header 通常适用于返回它的资源，若用于整个 API 需文档明确扩大范围；Link 的 deprecation 提供迁移信息，也可通过 rel="sunset" 指向退役政策。弃用时允许旧调用按原语义成功，不能在日期发出时突然改变金额单位。缓存 max-age 有独立语义，不能由 Sunset 替代。

假设已登记 3 个消费者，v1 1 月 1 日弃用、6 月 30 日计划退役：

| 客户 | 真实使用规律 | 3 月首周观察 | 迁移决策 |
|---|---|---|---|
| App C1 | 日用，注册 client_id app-old | 还有 100 台旧客户端 | 发布/推广升级，观测版本比例；高风险动作安全降级 |
| 财务 M | 每月首日导出 | 3 月 2–7 日无流量 | 必须至少覆盖真实月结周期并让负责人验证新报表 |
| 合作方 X | 季度同步且可能离线 | 近期为零、负责人未确认 | 按合同支持窗口联系/演练；不能把未知当已迁移 |

Dashboard 按注册 client identity/契约版本展示最后使用、已迁移、确认停用、仍依赖、无法联系，不只看过去 24h 总流量为零。提供具体前后报文、字段单位转换、状态/错误与重试变更、SDK/适配器、测试环境、时间表及风险窗口。钱款/定期任务需回归成功与负责人确认/按已公示生命周期处理。Header 是通信补充，不代替客户沟通及上线决策；日期变化要同步通知，不能承诺自动关闭却忽视在途订单、重试键与可查询历史结果。

达到退役条件后，可按策略让 /v1/orders 返回 410 Gone + 稳定 API_VERSION_RETIRED 类型和迁移说明（已确定永久退役时合适；未知资源/不披露可 404），不得静默重定向 POST 到语义不同的 v2。可留有限时间的授权状态/退款查询入口防止旧在途意图无法恢复。若仍有合约未迁移，应延后退役或限制受支持范围并公示；版本适配维护安全修复成本也需纳入退出计划。

## 11. 综合事故练习：金额语义破坏与重复扣款是两个独立 Bug

虚构场景，不是实际经历。一次发布将 v1 totalCents=1234 改成 12.34，却保留 number schema；同次 SDK 将每次超时自动生成新 key，支付商本来按键去重。一次结算按以下时序：

1. C1 GET O42 显示 EUR 0.12 而非 12.34；需检查消费者持久化、导出与决策是否用错金额（不假定显示错误等于真实扣款错误）。
2. 用户发起扣款 p-A-42、EUR 1234 分，支付商实际成功 P9；响应丢失。SDK retry 换 p-A-43，支付商当成不同意图，第二次 P10 扣 1234，总计 2468 分。
3. 后端显示业务未知，运营把 500 改 200 会让客户更早误判成功，并不能修复支付效果或显示金额。

处置要先恢复 v1 字段原语义、禁用相关破坏性新能力、停掉危险自动换键重试，保全请求记录、交易引用和授权审计（不记敏感卡数据）。查询已证实支付流水 P9/P10，若确实多扣，按明确退款意图幂等处理并核对最终账单；本地恢复备份之后必须重建/核对外部已发生效果，不能将本地记录缺失当未扣款。恢复镜像不能自动撤销远端交易。

预防回归条件：

| 失败类别 | 测试输入 | 通过条件 |
|---|---|---|
| 语义破坏 | 旧客户端读 1234 分，双字段/币种场景 | 显示与实际账务仍为 EUR 12.34；不表达 JPY 的旧契约不伪造 EUR |
| 重放 | t2 已扣、回执丢失、客户端升级 v2，原业务身份 | 仅一笔 P9，稳定查询结果 |
| 数据回滚 | 新币种已写，试回到 S1 | 阻止不安全回滚，只回可读新数据版本 |
| 状态恢复 | 同键不同金额、权限撤销、UNKNOWN、代理非 JSON | 不重复执行，不泄露，错误动作正确 |

监控应区分 HTTP 传输失败率、业务拒绝、结果 UNKNOWN 的数量/年龄、重复效果（对账发现）、幂等重放/冲突率、按契约版本的调用方；不是 2xx 就证明订单结算正确。对确定仍在 UNKNOWN 的资金动作以业务 SLA 规定核对路径，不用技术自动重试掩盖未知状态。

## 12. 面试练习（非公司官方真题）：按机制继续追问

### 12.1 怎样证明向后兼容？（概念→状态→发布）

**回答：** 先固定旧消费者能发什么、对响应及后续行为有什么承诺，再列新旧服务与新旧消费者四格。例：旧 totalCents=1234 表示 EUR 12.34；改成 12.34 元虽然 number 不变，旧 C1 /100 得 0.1234。S2 保留旧字段及默认 AUTHORIZE_ONLY，新增 money，C2 优先新字段、缺失时回退，滚动部署四格可推演。结构检查、真实 SDK、契约/业务场景测试都需覆盖；无法保持语义的变化提供新 Major。

- **追问 1：** 加 optional 字段一定兼容？不一定。严格 C1 拒绝 unknown property，S2 新增字段导致反序列化失败；新增请求字段缺省若从只授权改立即扣款，同样破坏。先验证旧读取器/默认值。
- **追问 2：** 新枚举怎样处理？例如 REVIEW_REQUIRED，旧 switch 没有分支不能默认 CAPTURED，否则错误发货。展示可降级为待确认，支付/发货业务停止推进并查询或升级。
- **追问 3：** 新版本已写 JPY，能直接回滚旧服务？不能。旧 EUR 分模型无法无损读 JPY；若尚未开放新数据可回滚，如果已开放则回退到兼容新数据的版本或向前修复，需考虑缓存、消息与在途操作。

### 12.2 URI 与 Header / Media Type 怎样选？（具体 HTTP→缓存→领域适配）

**回答：** URI Major 为不同目标路径，调试和路由直接；Header 和 media type 版本保持同一 URI，但代理传播和 cache variant 复杂。明确缺省版本、拒绝未知/冲突信号。Accept 选输出，Content-Type 描述输入；POST Accept v2、Content-Type v1，可 v1 输入适配为内部 EUR 1234 后生成 v2 响应。若输入媒体不支持 415，严格协商无法给出可接受表述 406。

- **追问 1：** GET /public/prices/P7 第一次 API-Version:1 被缓存，v2 请求为何得到 v1？缓存按 URI 命中，未按该 Header 区分。v1/v2 及缺省都需正确 Vary: API-Version，并核实代理的实际缓存键；敏感订单不共享缓存。
- **追问 2：** 两版本共用领域服务会迫使写许多 if(version) 吗？边界适配把 totalCents 和 money 转为统一 Money，领域规则不依赖 URI。但新 JPY 不可投影到只支持 EUR 的契约，需要限制能力/旧读取范围或明确不支持。
- **追问 3：** Pact 全通过是否证明上线安全？仅证明登记的交互匹配。例如只检查 number matcher 仍无法发现分变元；补充固定金额/默认行为、线上旧客户及数据库/故障矩阵。

### 12.3 POST 幂等如何防止并发创建两笔？（意图→指纹→事务）

**回答：** 客户端首次发送前持久化 key 与业务意图；作用域由可信 tenant、actor、operation 和 key 构成，输入按版本适配到业务指令后计算带版本的指纹。PG17 的唯一约束仲裁 INSERT ... ON CONFLICT DO NOTHING RETURNING，只有获得行的事务创建订单，然后记录 COMPLETED + 结果并同事务提交。冲突方 READ COMMITTED 的下一条 SELECT 查看已提交结果、比较指纹，匹配且授权则重放，不同返回 409。

- **追问 1：** 两个 SELECT 都没找到怎么办？不能把 SELECT 作为认领，T1/T2 都可能看到不存在。T1 插入未提交，T2 唯一键检查等待；T1 commit 后 T2 DO NOTHING 返回 0，下一条 SELECT 见到记录。T1 rollback 时 T2 可认领。
- **追问 2：** T2 插入冲突和查询通过一个 CTE 实现就行吗？不能假定。PG READ COMMITTED 中 ON CONFLICT 可能受命令快照不可见行影响，冲突后需要新语句快照（并处理清理/状态变化）；其他隔离级别可能需整笔重试。
- **追问 3：** 请求 COMMIT 后断线，接着用新 key？不应。没有确认并非未执行，新键可能产生第二个业务效果；在新连接同键恢复、核对长期 business_ref。只有新业务意图才新建 key。
- **追问 4：** 同键的 v1/v2 请求字段不同怎么重放？若规范化后都 EUR/1234/AUTHORIZE_ONLY，则同稳定 operation 和 fp、同一 O42，按 v2 投影返回；若 v2 默认 CAPTURE_NOW，则是不同业务指令，409，不再扣款。

### 12.4 外部支付和 Job 能保证 exactly-once 吗？（故障窗口→接管→成本）

**回答：** 本地事务无法原子包含远端 HTTP 扣款。订单意图与 Outbox 提交后使用稳定外部键 p-A-42；支付商在丢回执前可能已扣，worker 恢复时同键查状态/重放返回 P9，实际扣一次。没有下游去重或结果查询时，不能断言远端没做，只能 UNKNOWN、核对/人工处理。租约仅为接管判断，本地 epoch fencing 和下游幂等需分别保证。

- **追问 1：** 如果 W1 停顿 40s，锁 30s 到期，W2 开始，W1 又恢复？W2 获 epoch=2，W1 用 epoch=1 条件更新匹配 0。外部不一定检查 epoch，同一外部稳定键防止两次扣款。仅 Redis EX 不能保护业务提交。
- **追问 2：** Outbox 已发送为何不直接删除？发送可能成功但确认丢失，若先删除会丢待恢复意图；保存处理结果并可至少一次重试，重复由目标协议处理。
- **追问 3：** 24h 后 key 清理安全吗？若运行/UNKNOWN 未完成则不能删除。100 新键/秒 24h 为 864 万条、1 KiB 有效负载约 8.24 GiB；需要限额/分批清理/归档，长期 business_ref 或墓碑防止窗口外重复。下游保留期也需覆盖重试窗口。

### 12.5 错误与退役是如何改变消费者恢复的？（API 行为→预算→运营）

**回答：** 按 HTTP 实际状态+Problem Details 稳定 type/code 解析，401 认证、409 同键不同语义、412 条件失败、429/503 可有 Retry-After 等不同恢复动作。无可靠结果的网络异常按同键查状态，未知错误/非 JSON 不假装成功。Deprecation @epoch 秒提示弃用，Sunset HTTP-date 提示预计退役；确认证据覆盖真实使用周期后按政策切断旧入口。

- **追问 1：** retryable=true、Retry-After=2、总剩余 0.7s 怎么选？在当前预算内不能等待 2s 再请求，也不能立刻忽略提示重试，交付可恢复结果或调度独立后台预算。三层各 3 次尝试最多 27 次下游尝试。
- **追问 2：** Body status 409 但代理实际 503 呢？服务生成时应一致；代理改变后的通用语义看真实 HTTP 状态，body status 只作为原始状态线索。不能依据文案或 body 把错误当成功。
- **追问 3：** 3 月一周没有 v1 请求，可以关？若月结/季度合作方低频使用，零流量并非迁移证据。确认负责人和实际周期、支持期限、在途操作、回退与迁移指引；永久退役可 410，但不能将老 POST 静默导向不兼容新 API。

## 13. 扫雷自测（先独立作答，再核对推理）

| 问题 | 答案与原因 |
|---|---|
| totalCents 值 1234 改 12.34，都为 number，为何不兼容？ | C1 除以 100 得 12.34→0.1234，类型相同而单位变化。 |
| S2 提供 money，C1 读取旧字段；C2 要求 money，先发布 C2 如何？ | C2→S1 失败；必须允许回退、能力确认或服务先完全支持。 |
| Accept=v2,Content-Type=v1，哪种解析器读请求？ | v1；Accept 选响应，Content-Type 描述输入，输出可适配 v2。 |
| URI 相同且 Header 控制版本，未设 Vary，10s 缓存内 v2 会怎样？ | 可能直接命中 v1，无源站路由；需变体缓存匹配或不共享。 |
| 两个订单金额相同可直接用 body hash 作为 key 吗？ | 不可；可为两个独立意图。key 是意图身份，fp 核对相同身份的语义输入。 |
| A k-42 成功，B 持同 key 可读取 A 结果吗？ | 不可；可信租户/主体绑定且每次重新授权。B 仅自己的作用域。 |
| T1 在提交前崩溃，T2 等唯一键；结果？ | T1 回滚后 T2 可以认领；没有已持久的第一单；分配过的 ID 可有空洞。 |
| COMMIT 结果未知，T2 查不到就直接创建订单？ | 不能，提交/切换状态未必已定；重新按唯一约束仲裁并核对业务引用。 |
| 付款 P9 后丢应答，换 key 为什么危险？ | 支付系统认成新意图，可能从 1234 变 2468；保持 p-A-42。 |
| epoch=2 接管后，epoch=1 worker 还能执行什么？ | 它可能还运行，但受保护的本地条件提交失败；远端需另有稳定键或隔离机制。 |
| 保存 24h 是否永久防重？ | 非永久。长期业务唯一引用/墓碑可能仍保护，须定义真实恢复窗口。 |
| 429 Retry-After:2，0.7s 预算还剩，马上重试？ | 不可；提示等待超预算，返回可恢复/异步调度且遵守同 key。 |
| Deprecation:@1798761600 与 Sunset: Wed, 30 Jun 2027... 是缓存 TTL 吗？ | 不是；分别表示弃用和预计退役信号，缓存新鲜度单独决定。 |

## 14. 可复现实验与本次验证边界

2026-12-23 在隔离环境实际执行 Python 3.12.16 + SQLite 3.55.0 的内存实验。仅创建进程内临时数据，无外部支付、生产 DB 或网络访问。ID 由 SQLite 分配，用于验证“同一个业务 ID”而非保证具体数字 42。SQL 模型只测试本地提交、回滚、旧 key 重放、不同输入与作用域、长期业务引用以及 epoch 谓词；实际 PostgreSQL 17 的双连接锁/快照时序以官方文档为依据，**没有实跑 PG17**。

下面是本次实际执行脚本。normalize 针对教学指令，不是生产输入完整校验、通用 JCS、授权或权限实现；C1/C2 是固定 EUR 数据的最小消费者逻辑（不支持 JPY，严格模式反例只对比键集合），未使用真实 SDK/Pact。charge 是纯 in-process 模拟，绝不是实际支付代码。

~~~python
import json, hashlib, sqlite3
from decimal import Decimal
from datetime import datetime, timezone
from email.utils import format_datetime

def unique_pairs(pairs):
    out = {}
    for k, v in pairs:
        if k in out:
            raise ValueError("duplicate member")
        out[k] = v
    return out

def normalize(raw):
    x = json.loads(raw, object_pairs_hook=unique_pairs)
    if not isinstance(x, dict) or set(x) - {"merchantOrderRef",
             "totalCents", "money", "captureMode"}:
        raise ValueError("unknown field/shape")
    ref = x.get("merchantOrderRef")
    mode = x.get("captureMode", "AUTHORIZE_ONLY")
    if not isinstance(ref, str) or not ref or mode not in (
            "AUTHORIZE_ONLY", "CAPTURE_NOW"):
        raise ValueError("invalid input")
    money = x.get("money", {"currency":"EUR","minorUnits":x.get("totalCents")})
    if not isinstance(money, dict) or set(money) != {"currency","minorUnits"}:
        raise ValueError("invalid money")
    curr, n = money["currency"], money["minorUnits"]
    if curr not in ("EUR","JPY") or type(n) is not int or not 0 <= n < 2**63:
        raise ValueError("invalid amount")
    if "totalCents" in x and (curr != "EUR" or
           type(x["totalCents"]) is not int or x["totalCents"] != n):
        raise ValueError("field conflict")
    return {"action":"create-order", "merchantOrderRef":ref,
            "currency":curr, "minorUnits":n, "captureMode":mode}

def fp(raw):
    return hashlib.sha256(json.dumps(normalize(raw), sort_keys=True,
                      separators=(",", ":"), ensure_ascii=False).encode()).digest()

v1='{"merchantOrderRef":"cart-checkout-42","totalCents":1234}'
v1b='{"totalCents":1234,"captureMode":"AUTHORIZE_ONLY","merchantOrderRef":"cart-checkout-42"}'
v2='{"money":{"currency":"EUR","minorUnits":1234},"merchantOrderRef":"cart-checkout-42"}'
changed=v1.replace("1234","1334")
assert fp(v1)==fp(v1b)==fp(v2) and fp(v1)!=fp(changed)
for bad in [
    '{"merchantOrderRef":"x","totalCents":1,"totalCents":2}',
    '{"merchantOrderRef":"x","totalCents":1.0}',
    '{"merchantOrderRef":"x","totalCents":1,"captureMode":null}',
    '{"merchantOrderRef":"x","totalCents":1,"money":{"currency":"EUR","minorUnits":2}}'
]:
    try:
        normalize(bad)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid request accepted")
old={"id":"O42","totalCents":1234,"state":"AUTHORIZED"}
expanded={**old,"money":{"currency":"EUR","minorUnits":1234}}
def c1(o): return Decimal(str(o["totalCents"])) / 100
def c2(o): return Decimal(o["money"]["minorUnits"]) / 100 if "money" in o else c1(o)
assert c1(old)==c1(expanded)==c2(old)==c2(expanded)==Decimal("12.34")
assert c1({**old,"totalCents":12.34})==Decimal("0.1234")
assert set(expanded)!=set(old)  # strict field-set reader rejects expansion
print("compatibility matrix, unit-change, fingerprint, strict input OK")

db=sqlite3.connect(":memory:", isolation_level=None)
db.executescript("""
CREATE TABLE orders(id INTEGER PRIMARY KEY,
  tenant TEXT, actor TEXT, ref TEXT, currency TEXT, amount INTEGER,
  UNIQUE(tenant,actor,ref));
CREATE TABLE req(tenant TEXT, actor TEXT, op TEXT, k TEXT, fp BLOB,
  state TEXT, resource INTEGER, PRIMARY KEY(tenant,actor,op,k));
CREATE TABLE operations(id TEXT PRIMARY KEY, epoch INTEGER, state TEXT);
INSERT INTO operations VALUES('op-42',1,'RUNNING');
""")
def create(tenant, actor, key, raw, crash=False, lose_response=False):
    x=normalize(raw); f=fp(raw)
    scope=(tenant,actor,"create-order",key)
    db.execute("BEGIN")
    try:
        new=db.execute("""INSERT INTO req VALUES(?,?,?,?,?,'IN_PROGRESS',NULL)
            ON CONFLICT(tenant,actor,op,k) DO NOTHING RETURNING k""",
            scope+(f,)).fetchone()
        if new is None:
            stored,state,rid=db.execute("""SELECT fp,state,resource FROM req
                WHERE tenant=? AND actor=? AND op=? AND k=?""",scope).fetchone()
            db.commit()
            return (201,rid) if stored==f and state=="COMPLETED" else (409,None)
        rid=db.execute("INSERT INTO orders(tenant,actor,ref,currency,amount) VALUES(?,?,?,?,?)",
            (tenant,actor,x["merchantOrderRef"],x["currency"],x["minorUnits"])).lastrowid
        if crash:
            raise RuntimeError("simulated failure before commit")
        assert db.execute("""UPDATE req SET state='COMPLETED',resource=?
             WHERE tenant=? AND actor=? AND op=? AND k=?""",(rid,)+scope).rowcount==1
        db.commit()
    except sqlite3.IntegrityError:
        db.rollback()
        return (409,None)  # simplified business-reference conflict
    except Exception:
        db.rollback()
        raise
    if lose_response:
        raise TimeoutError("simulated response loss after commit")
    return (201,rid)

try: create("A","merchant-A","k-42",v1,crash=True)
except RuntimeError: pass
else: raise AssertionError("failure missing")
assert db.execute("SELECT COUNT(*) FROM req").fetchone()==(0,)
assert db.execute("SELECT COUNT(*) FROM orders").fetchone()==(0,)
try: create("A","merchant-A","k-42",v1,lose_response=True)
except TimeoutError: pass
else: raise AssertionError("response loss missing")
res=create("A","merchant-A","k-42",v2)
assert res[0]==201 and res==create("A","merchant-A","k-42",v1b)
assert create("A","merchant-A","k-42",changed)==(409,None)
assert create("A","merchant-A","new-k",v1)==(409,None)
assert db.execute("SELECT COUNT(*) FROM orders").fetchone()==(1,)
assert create("B","merchant-B","k-42",v1)[0]==201
assert db.execute("SELECT COUNT(*) FROM orders").fetchone()==(2,)
assert db.execute("UPDATE operations SET epoch=2 WHERE id='op-42' AND epoch=1").rowcount==1
assert db.execute("UPDATE operations SET state='SUCCEEDED' WHERE id='op-42' AND epoch=1").rowcount==0
print("transaction rollback, lost response, cross-version replay, scope, unique business ref, fencing predicate OK")

# Pure in-process model of the external system; no real charge.
ledger={}
def charge(key, amount):
    if key in ledger:
        old, pid=ledger[key]
        if old!=amount: raise ValueError("conflict")
        return pid
    pid="P"+str(len(ledger)+1)
    ledger[key]=(amount,pid)
    return pid
p=charge("p-A-42",1234)  # response lost
assert charge("p-A-42",1234)==p
assert sum(v[0] for v in ledger.values())==1234
charge("p-A-43",1234)
assert sum(v[0] for v in ledger.values())==2468
dep=datetime(2027,1,1,tzinfo=timezone.utc)
sun=datetime(2027,6,30,23,59,59,tzinfo=timezone.utc)
assert "@"+str(int(dep.timestamp()))=="@1798761600"
assert format_datetime(sun,usegmt=True)=="Wed, 30 Jun 2027 23:59:59 GMT"
assert sun>=dep
print("simulated provider stable key vs new key, dates OK")
print("SQLite",sqlite3.sqlite_version)
~~~

实际输出（全部断言通过）：

~~~text
compatibility matrix, unit-change, fingerprint, strict input OK
transaction rollback, lost response, cross-version replay, scope, unique business ref, fencing predicate OK
simulated provider stable key vs new key, dates OK
SQLite 3.55.0
~~~

本地故障前后由显式异常模拟而非真正 kill 进程；并发唯一锁等待与 MVCC、真实数据库故障切换、实际 HTTP 头/缓存代理、Spring Java 代码、Pact 合同、远程支付及多 Worker 接管均未执行，不以模拟结果宣称生产可用。完整实现还要在隔离预生产环境追加：

| 目标环境 | 输入/步骤 | 通过条件 |
|---|---|---|
| 真实 Web SDK + 旧新服务 | 四格部署、未知字段/枚举/默认值、JPY、查询与错误响应 | 旧合法调用含义不变，未知资金状态安全停 |
| HTTP 缓存与网关 | v1 后 v2、无 Header 与有 Header、Accept 与 Content-Type 不同、非 JSON 503 | 无跨变体/租户泄露；正确 406/415/恢复 |
| PG17 两连接 | T1 插入未提交，T2 同键；分别 commit/rollback；断连与 lock_timeout | 仅一笔持久业务，重读正确快照/最新记录 |
| 真实幂等 API | 变更指纹、过期与清理、撤权、业务引用冲突、版本切换 | 不泄露/不再次执行，相同意图按契约重放 |
| 故障模拟支付商 + worker | 远端成功回执丢失、两 epoch、外部 key 保留期内外 | 仅已证实效果推进，未知进入对账，旧 worker 不能越权写终态 |
| Problem Details 和弃用 | Java 序列化、未知扩展、实际 Retry-After、202/410、日期信号 | 稳定 type/code、不暴露 cause、日期与公开契约一致 |

## 15. 面试前速记与章节边界

- 契约不只是 Schema：请求接受范围、响应保证、金额单位、默认副作用、错误/恢复。按实际四格组合验证。
- URI、Header、Media Type 是选择契约的方式；Accept 与 Content-Type 分离；变体缓存要匹配选择 Header。
- Expand→Migrate→Contract，先兼容读写再开放不能回滚的新状态；旧契约无法无损表达时不用伪造值。
- Key 固定业务意图，fingerprint 固定语义输入，namespace 体现授权/操作，业务引用长期防重。唯一约束仲裁、事务内协调结果，冲突后新语句读取。
- 超时/COMMIT 未确认不是未执行。Outbox 交付可能重复，外部稳定键及真实状态查询/对账必不可少。epoch 保护本地写，不自动保护远端。
- 错误 type/code 稳定、人类 detail 可变；retryable 受幂等、总预算和下游成本约束。Deprecation 与 Sunset 表达不同日期，观察真实使用周期及负责人证据。

进一步学习（本章已经解释必要前置）：[HTTP 状态和基础语义](01-REST资源建模、HTTP语义与状态码.md)、[分页与部分更新、If-Match](02-分页、过滤、排序、批处理与部分更新.md)、[OpenAPI 及消费者驱动契约测试](04-OpenAPI、Contract-First与消费者驱动契约测试.md)、[ACID、事务边界与锁](../04-数据与持久化/03-ACID、事务边界、乐观锁与悲观锁.md)、[超时、重试、熔断、隔离与限流](../05-后端性能与可靠性/03-超时、重试、熔断、隔离与限流.md)。Outbox、Saga 及跨服务的一致性恢复在 05 微服务的相关独立章节，不复制完整实现。

## 16. 一手来源与版本范围

所有链接供核验及可选追溯；正文的 key scope、窗口、操作名、冲突码、示例数据/单位与部署计划是教学应用契约，不是 HTTP 规范统一规定。

- [RFC 9110：HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)（方法幂等性 §9.2.2、Retry-After §10.2.3、协商 §12、状态 §15），[RFC 9111：HTTP Caching §4.1](https://www.rfc-editor.org/rfc/rfc9111.html)（Vary 与缓存匹配）。
- [RFC 9457：Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html)，[RFC 6585：429 与 428](https://www.rfc-editor.org/rfc/rfc6585.html)，[RFC 6901：JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901.html)。
- [RFC 9745：Deprecation Header](https://www.rfc-editor.org/rfc/rfc9745.html)（2025-03，Structured Field Date），[RFC 8594：Sunset Header](https://www.rfc-editor.org/rfc/rfc8594.html)（Informational）。
- [RFC 8785：JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html)；确定性表示不等价于业务语义规范化。
- [PostgreSQL 17 INSERT / ON CONFLICT / RETURNING](https://www.postgresql.org/docs/17/sql-insert.html)，[PG 17 Transaction Isolation](https://www.postgresql.org/docs/17/transaction-iso.html)；本文的 READ COMMITTED 冲突可见性不能推广为所有数据库实现。
- [Pact 官方：How Pact works](https://docs.pact.io/getting_started/how_pact_works)（消费者交互与提供方验证的角色；具体工具版本依项目）。
- [Spring Framework 6.2 ProblemDetail Javadoc](https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/http/ProblemDetail.html)（标准字段及 JSON 扩展属性；JDK/Spring 服务未运行）。
