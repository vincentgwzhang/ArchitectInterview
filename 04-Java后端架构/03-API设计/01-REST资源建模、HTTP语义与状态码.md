# 01. REST 资源建模、HTTP 语义与状态码

> 本章以 RFC 9110（HTTP Semantics）、RFC 9111（HTTP Caching）、RFC 9457（Problem Details）为协议基线，PATCH 格式分别注明。HTTP/1.1 报文用于展示语义，不代表 API 只能运行在 HTTP/1.1。所有订单场景和参数均为教学设计，不是实际项目经历。

## 1. REST 的约束、资源和 HTTP 消息

REST（Representational State Transfer，表述性状态转移）是 Fielding 在 2000 年论文中描述的分布式超媒体架构风格，不是 JSON over HTTP 的同义词。具体约束及其后果：

| 约束 | 机制与取舍 |
|---|---|
| Client-Server | 客户端掌握交互状态，服务端管理资源；前端可替换而无需更改订单存储 |
| Stateless | 每次请求提供理解该操作所需的上下文；不依赖上一次请求在某台进程中留下的隐式会话状态，便于负载均衡，但可能重复传输信息 |
| Cache | 响应表达可否复用及新鲜期；减少网络和源站开销，代价是陈旧与隔离问题 |
| Uniform Interface | 用资源标识、表述操作、自描述消息、超媒体驱动交互，使客户端和中间层不必了解内部实现；代价是通用接口未必像专用 RPC 一样高效 |
| Layered System | 客户端不必知道实际后端位于哪台机器，代理可负责路由或缓存；增加跳数、故障定位难度 |
| Code on Demand（可选） | 服务端可向客户端传送可执行代码（如浏览器脚本），增加扩展能力，也使行为审查困难 |

**先分清四个对象**：

~~~text
客户端持有 URI /orders/ord-42
    -> GET + Accept: application/json
API 解析身份、权限、选择表述
    -> 领域对象 {id: ord-42, tenant: A, state: PAID, version: 7}
    -> 存储行 orders(id, owner, state, total_cents, version)
    <- 200 + Content-Type + ETag + JSON 表述
~~~

资源（Resource）是可寻址的概念、身份和交互边界；URI 是标识；Representation 是某时刻、某权限和内容协商下可交换的状态信息；Entity 是业务/存储实现。一个 URI 可以先后对应不同状态，也可同时有不同表述（JSON、HTML、不同语言）。把订单从关系表迁到文档库不必改变 URI。相反，商品改名一般不应改变其稳定 ID。

HTTP 请求包括 method、target、headers、可选 content；响应包括 status、headers 和按语义允许的 content。以相同 URI 做媒体协商：

| 请求 | 服务端行为（假定只支持 JSON 和 HTML） | 结果 |
|---|---|---|
| GET /orders/ord-42 + Accept: application/json | 序列化 JSON | 200，Content-Type: application/json |
| GET 同 URI + Accept: text/html | 生成 HTML | 200，Content-Type: text/html |
| GET 同 URI + Accept: application/xml | 契约选择拒绝无法满足的媒体偏好 | 406 |
| POST /orders + Content-Type: text/plain | 创建接口仅处理 JSON | 415 |

Accept 表示偏好的**响应**媒体，Content-Type 描述消息当前的**内容**，两者互不替代。JSON 与 HTML 需要独立的强验证器；若可缓存，应考虑 Vary: Accept。规范允许服务端在无法满足 Accept 时忽略偏好或给 406，本 API 选择后者。

**无状态推演**：请求 1 到节点 A 读取订单，请求 2 带凭证、订单 ID 和待取消原因到节点 B；B 从共享存储读取状态并校验即可。若请求 2 只带“取消上一张订单”，依赖 A 的内存变量，即使 B 正常也无法理解。共享 Session 可降低粘性路由要求，但若请求依赖服务端保存的会话上下文，仍不满足严格 REST stateless 约束。订单、任务和授权数据持久化不与无状态冲突：它们是资源及权限状态，而非隐藏的对话步骤。

超媒体（Hypermedia as the Engine of Application State, HATEOAS）：例如在 PAID 状态返回 self、cancel 链接及受约定的 rel、方法、输入媒体类型；SHIPPED 时不提供 cancel 而提供 return。客户端懂这些关系而不是从订单 ID 拼硬编码取消 URL。少一个链接不等于安全（恶意客户端可以直接发请求）；服务端仍执行状态与权限判断。只返回 JSON 和固定 URI 的工程 API 可以可靠，但应诚实称资源导向 HTTP API，不假称完全符合 REST。

## 2. 从订单身份和生命周期推导资源建模

### 2.1 集合、成员、关系与所有权

以下虚构初始数据贯穿本章：

| 资源 ID | tenant / customer | 状态 | version | 备注 |
|---|---|---|---:|---|
| ord-42 | A / cus-7 | PAID | 7 | p-1 两件，共 2000 分 |
| ord-43 | A / cus-8 | SHIPPED | 5 | 已交付配送 |
| ord-99 | B / cus-9 | PAID | 3 | 与 A 隔离 |

约定认证后的 principal 为 A/cus-7，仅能访问自己订单（租户员工管理权限另行定义）。

| 请求 | 解析和检查 | 结果 |
|---|---|---|
| POST /orders | 在 A/cus-7 下创建新 ID | 新订单 Location |
| GET /orders/ord-42 | 根据 ID 查询并校验 A/cus-7 | 200 |
| GET /customers/cus-7/orders | 校验客户范围，查询该客户集合 | 200，列表只包含 ord-42（过滤前） |
| GET /customers/cus-7/orders/ord-43 | 子资源实际所属 cus-8，父子关系不匹配 | 404（契约选择隐藏） |
| GET /orders/ord-99 | tenant 不匹配 | 404，即使 ID 可猜到 |
| GET /orders/ord-42/items/item-1 | 明细仅在订单范围内存在 | 先校验父订单，再查属于此订单的 item |

集合与成员 URI 不是数据库表名；用复数名词只是惯例。若商品 p-1 作为独立资源，以 /products/p-1 暴露；删除订单不能等同删除商品。子资源有独立身份时避免仅因外键存在而强行嵌套；例如客户转移归属后仍可保持 /orders/ord-42 稳定。任何别名/父路径都应解析到同一订单并按真实归属授权，不能以路径拼接当验权。

### 2.2 业务命令还是生命周期资源？

订单状态机（简化，教学）：

~~~text
PENDING -> PAID -> SHIPPED
    |        |
    +-------> CANCELLED
              （PAID 取消则可能还有 refund=PENDING）
~~~

ord-42 处于 PAID。一次取消不仅改状态，还要记录 reason、申请 ID、操作者与退款结果。选择 POST /orders/ord-42/cancellations 创建申请；GET /orders/ord-42/cancellations/can-9 读取申请。若已 SHIPPED，普通取消须拒绝（409），即使请求格式正确。申请独立生命周期让客户端能区分“申请已创建”“取消已生效”“退款完成”。如果只是关闭本地 UI 配置而无独立过程，可以用 PUT/PATCH 属性；如果动作很简单而没有独立身份，用 POST /orders/{id}/cancel 也合理，不必为了名词纯度制造空资源。具体差别是是否需要持久的独立对象、是否能查询、重试怎样识别同一命令。

不能让调用者直接 PATCH {"status":"CANCELLED"} 就跳过退款和订单状态机。即使接口采用 PATCH，也必须验证允许的状态转换，并在本地事务中协调订单状态、记录和待发布事件。事务外的支付或库存系统另有失败语义，HTTP 的方法名不会提供跨系统原子性。

### 2.3 Request DTO、Response DTO 和 Entity 分离

合法创建输入：{"items":[{"productId":"p-1","quantity":2}]}。反例：额外传入 {"ownerId":"cus-9","tenant":"B","totalCents":1,"state":"PAID"}。若直接将 JSON 映射为 Entity 并 save，可能导致越权和价格篡改。正确定义输入白名单；本接口选择拒绝未知/不可写字段（400），而非采用输入的价格。服务端从 principal 得到租户/所有者，用可信商品价格计算 2000 分、生成订单 ID，初始状态 PENDING。响应按权限选择字段，客服视图和客户视图可以不同，数据库 version 相同也不自动意味着能用同一个强 ETag。字段级授权同样适用于 PATCH 路径和嵌套对象。

## 3. HTTP 方法：操作语义怎样约束客户端和服务端

### 3.1 Safe 与 Idempotent 是两条独立维度

安全（Safe）描述请求的预期语义是读取，而非用户请求业务写入。GET 产生访问日志、统计、缓存填充等附带行为是允许的。GET /orders/ord-42/cancel 若实际发起退款，浏览器预取或搜索爬虫打开链接就可能取消订单，因此不应使用 GET。CSRF 防护和鉴权依然必要，但并不能改变 GET 的语义。

幂等（Idempotent）比较重复相同请求的**预期作用**与执行一次相同，而非响应字节或状态码相同。例如初始 /drafts/d-1 存在，第一次 DELETE 204，第二次 404，最终均不存在；审计可写两条，但如果删除同时每次重复退款 2000 分，则业务期望效果未幂等。若两次 DELETE 中间另一个用户用同 URI 新建对象，第二次可能删除新对象；这不是对无其他干预状态的幂等推导，需用条件请求保护具体版本。

| 方法 | 预期行为 | Safe | 协议幂等属性 |
|---|---|---|---|
| GET | 读取表述 | 是 | 是 |
| HEAD | 与 GET 对应元数据，不传响应内容 | 是 | 是 |
| OPTIONS | 询问通信能力，可能有 Allow、Accept-Patch | 是 | 是 |
| PUT | 指定目标 URI 创建或替换可写表述 | 否 | 是 |
| DELETE | 移除 URI 与功能/当前表述的关联，不必物理清除历史 | 否 | 是 |
| POST | 按目标资源定义处理输入（创建、命令、搜索等） | 否 | 不保证 |
| PATCH | 应用补丁文档 | 否 | 不保证 |

HEAD 可以返回与 GET 相同的 Content-Length（若提供，必须对应假想 GET 的内容长度），不能据此再读取正文。OPTIONS 与 CORS 预检可能使用同一方法，但 OPTIONS 成功不代表当前主体获得写权限。GET Body 没有普遍定义语义，代理/服务器可能拒绝或忽略，也存在请求走私相关互操作风险；过滤条件用 Query，超长复杂检索可设计 POST /order-searches，注明是否产生资源、缓存和重试契约。不把秘密放在 Query。

幂等允许客户端在通信失败时考虑自动重试，但需要有限次数、总时限和业务状态保护。默认不自动重试非幂等请求，除非能确认其真实语义幂等或能判断原请求从未执行。GET / HEAD 可能缓存，PUT/DELETE 响应不可缓存；POST 响应仅在明确新鲜度且满足 Content-Location 为目标 URI 等条件时可缓存并用于后续 GET/HEAD，不能直接用缓存 POST 响应省去再次 POST 的执行。PATCH 缓存特殊条件见 RFC 5789；不要默认缓存写响应。

### 3.2 PUT、Merge Patch、JSON Patch：同一初始数据，改动结果不同

教学资源 /preferences/current 当前可写状态（不含只读 id/version）：

~~~json
{"theme":"dark","nickname":"Ana","alerts":{"email":true,"sms":false},"tags":["a"]}
~~~

契约：PUT 是完整替换，theme 和 alerts 为必填，nickname/tags 可缺省（默认移除/空数组）；PATCH 采用显式媒体类型，完整验证结果后才提交。

| 输入（每行从初始状态独立开始） | 结果/理由 |
|---|---|
| PUT + application/json + {"theme":"light"} | 422，缺 alerts，不做部分更新 |
| PUT + {"theme":"light","alerts":{"email":false,"sms":true}} | 200 或 204，theme=light，nickname 不存在，alerts 被替换，tags=[]；再执行一次仍是该预期状态 |
| PATCH + application/merge-patch+json + {"alerts":{"sms":true},"nickname":null} | email 保持 true，sms=true，删除 nickname，theme/tags 不变 |
| Merge Patch + {"tags":["b"]} | 整个数组变为 ["b"]，不是追加或逐项合并 |
| JSON Patch + [{"op":"add","path":"/tags/-","value":"b"}] | 一次 ["a","b"]，两次 ["a","b","b"]；不是幂等 |
| JSON Patch + [{"op":"replace","path":"/theme","value":"light"}] | 两次均 theme=light（路径持续存在时），该具体操作幂等 |
| JSON Patch + [{"op":"replace","path":"/theme","value":"light"},{"op":"test","path":"/alerts/email","value":false}] | 第 2 步失败，整个 PATCH 不提交，theme 仍 dark |

Merge Patch 对对象递归合并，null 意味着移除成员；不能用它表达“设置 JSON 成员为显式 null”而非删除。非对象补丁会替换整个目标值，本 API 对根类型仍做校验。JSON Patch 是有顺序的操作数组：add、remove、replace、move、copy、test；路径用 JSON Pointer，数组尾部用 /-，路径中的 ~ 和 / 字符分别转义成 ~0 和 ~1。test 仅检查补丁内的指定值；整个补丁须原子应用（包括不向并发 GET 暴露中间结果）。如果服务端先写 theme 再检查 test，在检查失败后仍保留 theme，就违反 PATCH 原子性。需要临时副本/事务及最终原子提交。限制允许路径、操作数、内容体积和展开后的资源大小。

PUT 是客户端选择 URI 的替换/创建；不存在且允许创建可返回 201，已存在成功返回 200 或 204；不要求客户端写只读 ID、计算字段。重复相同完整替换与 POST /orders（由服务端分配新 ID）不同。部分更新也会有竞态：两人都基于 tags=["a"] 替换数组为 ["a","b"] 和 ["a","c"]，最后一个覆盖前一个，PATCH 不自动合并并发。第 6 节用 If-Match 与原子版本检查解决。分页、批量与更多补丁设计见 [本目录 02](02-分页、过滤、排序、批处理与部分更新.md)，这里仅讲 HTTP 语义及基本行为。

## 4. 状态码不是装饰：表达调用方下一步该做什么

### 4.1 成功的四种主要阶段

200 表示请求成功，常带查询结果或处理结果；201 表示创建了资源，可用 Location 告诉客户端资源位置；202 表示已接受处理，但尚未完成，甚至后续可能失败；204 表示成功且没有响应内容，不能再附一份 JSON Body。

不要为了“统一 DTO”给所有请求返回 200。客户端若需要知道是否创建、是否仍在处理中，强行塞进 status 字段会绕开协议工具。反过来，也不能仅因返回 201 就推断支付、发货等所有后续工作均已完成，应明确创建的到底是哪一个资源。

异步接受需要可靠的承诺边界：收到 202 前是否已持久化任务？进程崩溃后能否继续？任务结果能保留多久？这些不是 202 状态码自动提供的能力。应提供任务状态资源或其他受支持的结果通知机制，不让客户端只能盲目重复提交。

### 4.2 请求、认证与政策错误

| 状态 | 适用判断 | 调用方常见动作 |
|---|---|---|
| 400 Bad Request | 请求语法、结构或一般无效请求 | 修正输入，不原样无限重试 |
| 401 Unauthorized | 缺少有效认证凭证 | 按认证协议处理；响应应含适用 WWW-Authenticate |
| 403 Forbidden | 服务端理解但拒绝执行 | 检查权限/政策，不靠无限刷新 Token 修复 |
| 404 Not Found | 目标无当前可用表述，或不愿透露存在性 | 检查地址/权限；不等同已证明永久删除 |
| 405 Method Not Allowed | 目标不支持该方法 | 参考 Allow Header 选择支持方法 |
| 406 Not Acceptable | 无法提供满足 Accept 的表述 | 调整可接受响应媒体类型 |
| 413 Content Too Large | 请求内容超限 | 缩小内容或使用适合上传机制 |
| 415 Unsupported Media Type | 请求内容媒体类型/编码不支持 | 修正 Content-Type 和格式 |
| 422 Unprocessable Content | 内容格式可理解但指令语义不能处理 | 按字段/业务约束修正 |

401/403 的日常简记是“未认证/无权限”，但不能只靠登录页面判断。Token 过期或 audience 错误属于凭证不可接受；403 也可表达不只角色缺失的拒绝政策。隐藏对象存在性可用 404，但相应计数、错误细节和时序也要避免泄露。

400 与 422 在 API 实践中有约定差异，应在团队保持一致。例如 JSON 破损选 400，数量为负选 422；不要宣称所有业务拒绝都只能用 422。状态应辅助客户端判断恢复方式，稳定业务码解释更具体原因。

### 4.3 冲突、条件失败与限流

409 Conflict 表达与当前资源状态冲突，例如已发货订单不能按普通流程取消。412 Precondition Failed 表达请求 Header 中的条件不成立，例如 If-Match 的版本已过时。若接口要求条件更新但请求未带前置条件，可以用 428 Precondition Required。不能把缺条件、条件过期、业务状态拒绝都机械归为 409。

429 Too Many Requests 表达请求超过限额，可以返回 Retry-After 提示等待，具体按用户、租户、凭证、IP 还是全局计数由服务契约决定。Retry-After 可以是等待秒数或 HTTP 日期，但不是保证到点必成功；客户端仍需有抖动、次数和总时限，避免大量请求同一秒再次冲击。

错误码体系中应区分“配额已满且需人工处理”和“瞬时速率超限”。同样一个 429，恢复策略可能不同，不能让 SDK 自动无限重试直到预算耗尽。

### 4.4 5xx 与结果未知：失败不是自动重试许可

500 表示服务端遇到未预期情况；502 常用于网关/代理收到不合适的上游响应；503 表示临时不可服务或过载，可给恢复提示；504 表示作为网关/代理等待上游超时。这些状态应对应实际部署角色，不是所有数据库错误都固定映射 502。

依赖不可用可能使本服务无法履行契约，但不应无差别转发依赖的状态和内部文本。用户库存不足不是 500；内部数据库连接泄漏也不应伪装成用户参数错误。分类会影响告警、SLO 与客户端行为。

最危险的情况是写入已提交而响应丢失。客户端看见超时或 5xx 可能只知道“结果未知”，不能得出“未执行”。需要幂等请求键、资源查询和对账协议。即使错误标记 retryable=true，SDK 也必须确认重试该操作不会制造第二次业务效果。

### 4.5 按同一请求链逐层定位状态，而不是只背数字

假定 API 网关最大请求 1 MiB、订单 API 接受 JSON、校验 quantity 为 1–10，租户 A/cus-7 持有效 Bearer Token。以下独立请求依次考虑传输/路由、认证、输入、领域、持久化；过滤链具体执行顺序按实现，本例假设网关先限大小，应用先认证再查对象。

| 输入/条件（教学） | 谁返回 | 结果与客户端下一步 |
|---|---|---|
| 2 MiB 上传，应用尚未收到 | 网关 | 413，缩小请求；不能靠刷新 Token |
| Token 缺失 | 安全过滤器 | 401 + WWW-Authenticate: Bearer；重新认证（不是自动无限刷新） |
| Token 有效但没有 create 权限 | 应用授权层 | 403，申请权限 |
| GET /orders/ord-99（B 租户） | 资源层 | 404，隐藏存在性；不能当成任意尝试的许可 |
| GET /orders/ord-42/cancellations 仅支持 POST | 路由层 | 405 + Allow: POST（若还支持 OPTIONS，列入）；修正方法 |
| POST Body 是 {"items": [ | 解析层 | 400，JSON 语法不完整 |
| POST Content-Type: text/plain | 媒体检查 | 415；改成约定 JSON |
| POST quantity=-1 | 校验层 | 422（本契约），输入形式正确但值不满足规则 |
| 取消 ord-43，主体有权且已 SHIPPED | 领域层 | 409，改走售后，而非重试相同动作 |
| 当前 version=8，If-Match: "v7" | 条件检查 | 412，基于新表述合并 |
| 更新未带强制条件 | 接口政策 | 428，先 GET；注意 428 响应不能被缓存 |
| 此分钟配额 10 次，第 11 次 | 限流层 | 429 + Retry-After: 15（假设剩 15 秒） |
| 数据库连接池故障未能提供服务 | 应用 | 若可确认临时不可用可用 503；未知提交结果仍按 §10 处理 |
| 网关连上上游但收到无效 HTTP 响应 | 网关 | 502 |
| 网关等上游超过 2s | 网关 | 504；上游可能仍完成事务 |

HTTP 中 1xx 是信息性响应（如 100 Continue，非最终成功）；2xx 是成功；3xx 表示重定向或缓存相关操作；4xx 通常请求无法按当前条件完成；5xx 服务端/网关无法完成请求。不能由类别直接判断是否重试写请求。

重定向边界：POST /old-orders 返回 307/308 + Location: /orders 时，自动重定向不得把方法改成 GET；301/302 对 POST 有历史兼容行为（客户端可能改 GET）；303 常用于提交后转到结果资源用 GET/HEAD 读取（例如浏览器刷新结果页不重复 POST）。307/308 仍可能重复执行写操作：例如上游错误地先写再重定向，所以 SDK 对写重定向及跨源凭证要谨慎，不能自动把 Authorization 发到陌生域。304 是已缓存的表述验证结果而非通用地址迁移。


## 5. 创建与取消的完整交互设计

### 5.1 创建订单：201 与 Location

以下报文是契约示例，省略 Host、认证和内容长度等传输细节，非已运行测试。假设订单创建事务已可靠提交，后续履约仍通过业务状态表达。

~~~http
POST /orders HTTP/1.1
Content-Type: application/json
Accept: application/json
Idempotency-Key: req-create-7

{"items":[{"productId":"p-1","quantity":2}]}
~~~

~~~http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/ord-42
Cache-Control: no-store

{"id":"ord-42","state":"PENDING","links":{"self":"/orders/ord-42"}}
~~~

Location 指向新资源，不是描述当前响应媒体类型；Content-Type 描述实际响应内容，Accept 表达客户端接受的类型。links 是本 API 自定义的导航形状，不应冒称通用标准超媒体格式。若想让链接引导交互，还需定义关系、方法、输入与状态变化等约定。

Idempotency-Key 在这里是明确约定的应用契约，不应仅因 Header 名称常见就认为所有服务器、网关和 SDK 具有相同实现。服务端要定义键的作用域、有效期、并发同键处理与相同键不同 Body 的拒绝方式；数据库唯一约束等机制协调创建与去重结果。同一键不能跨租户共用结果，也不应保存无限长或含敏感数据的键。

### 5.2 取消操作：接受请求不等于完成退款

~~~http
POST /orders/ord-42/cancellations HTTP/1.1
Content-Type: application/json
Idempotency-Key: req-cancel-9

{"reason":"CUSTOMER_REQUEST"}
~~~

~~~http
HTTP/1.1 202 Accepted
Content-Type: application/json
Location: /operations/op-9
Retry-After: 3
Cache-Control: no-store

{"operationId":"op-9","state":"PENDING","statusUrl":"/operations/op-9"}
~~~

这里契约选择“处理尚未完成”的 202，并明确把 Location 约定为操作监控地址；不是 HTTP 要求所有 202 必须如此。客户端轮询操作资源时，GET 成功返回 200，Body 可为 RUNNING、SUCCEEDED 或 FAILED。GET /operations/op-9 的 200 表示成功读取任务状态，不代表订单取消一定成功。

任务可能因已发货竞争而 FAILED，也可能订单已取消但退款仍处理中。状态模型需区分这些阶段和可补偿边界。用户取消任务本身也不是无条件撤销远端退款；应定义已开始、已完成时能否取消。任务资源属于谁、何时过期、到期后如何查最终订单，都必须说明。

若设计选择同步创建取消申请资源并返回 201，同样可以合理，但务必强调“创建申请”与“实际取消完成”的不同。状态码选择要匹配本接口承诺，不存在所有取消 API 唯一正确的一个码。

### 5.3 同一业务场景的时序和故障假设

§5.1 是独立创建示例（ord-42 的创建时刻，早于 §2 的 PAID 快照）；§5.2 在该订单 PAID 时开始。约定 202 前已经原子持久化 operation=op-9 和待处理命令，不意味着退款已成功。

| 时刻 | 请求/内部操作 | 订单状态 | 操作/退款 | 调用方看到 |
|---|---|---|---|---|
| t0 | POST /orders，事务提交 | PENDING | 无 | 201 + Location: /orders/ord-42 |
| t1 | 支付结果已确认 | PAID | 无 | GET 订单 200 |
| t2 | POST cancellations，持久化 op-9 | PAID | op=PENDING | 202 |
| t3 | Worker 取得任务，本地原子取消并记录退款待处理 | CANCELLED | op=RUNNING, refund=PENDING | GET /operations/op-9 200，state=RUNNING |
| t4 | 退款成功信息可靠记录 | CANCELLED | op=SUCCEEDED, refund=SUCCEEDED | GET 200，state=SUCCEEDED |

如果 t2 后 Worker 尚未取消而配送先将订单置 SHIPPED，则 t3 的状态条件更新失败，op=FAILED，订单 SHIPPED，无退款；GET 操作仍 200，Body 明确失败原因。若 t3 提交后 Worker 崩溃，恢复时从退款待办继续，不把订单状态改回 PAID 假装没有取消。若退款请求已发出、收不到应答，是未知结果，不能原样当作未扣款或无限创建新退款。取消申请与退款分别持久化、协调和查询（实现细节见后续可靠性章节）。

这种生命周期较长且客户端可等待的过程用 202 合理；若 t2 只是把独立取消申请创建成功，也可 201 + Location: /orders/ord-42/cancellations/can-9，Body 仍为 PENDING。两种契约不能混为“取消成功”。约定操作状态保留 24h（假设），过期后本 API 返回 410 且无敏感详情；订单仍可在成员地址查询，但客户端是否能恢复历史操作结果依赖服务端持久化的业务记录。GET 任务需对操作 owner 校验，不允许猜 ID。


## 6. 条件请求（Conditional Requests）：缓存校验与并发写

### 6.1 ETag、Last-Modified 和比较函数

验证器（Validator）标识被选中的 Representation。ETag 是不透明字符串，不一定哈希；强 ETag 不能在不同表述数据之间复用相同标识，弱 ETag（W/ 前缀）允许服务端判定弱等价。gzip 与 identity 的不同编码表述通常需要不同强标签，语言、角色视图也不能随意共用。客户端不能自己按数据库版本拼 ETag。

| 当前标签 | 请求标签 | 强比较（If-Match） | 弱比较（If-None-Match） |
|---|---|---|---|
| "v7" | "v7" | 匹配 | 匹配 |
| "v7" | W/"v7" | 不匹配 | 匹配 |
| W/"v7" | W/"v7" | 不匹配 | 匹配 |
| "v8" | "v7" | 不匹配 | 不匹配 |

Last-Modified 是表述修改时间，HTTP 日期精度为秒；同一秒多次变化未必能区分，正常情况下版本/ETag 更适合精确并发检查。If-Modified-Since 用于 GET/HEAD 验证；If-Unmodified-Since 条件表示只有未在给定时间之后修改才允许操作。两者各有精度/时钟边界。

首次 GET /orders/ord-42（已授权）返回 200、ETag: "order-42-json-v7"，Body 为 v7；客户端存储允许保存的响应（下一节）。第二次带 If-None-Match: "order-42-json-v7"，若版本仍 7，返回 304 和相应验证/缓存头，无内容；客户端沿用旧 Body。若订单变成 v8，返回 200 与新标签/Body。304 与 204 区别：304 要利用原先缓存的表述，204 只说本次成功但没有内容。没有对应 Body 却收到 304 的客户端不能恢复数据，应重新取得完整表述。

### 6.2 从两个客户端的 lost update 到原子条件更新

资源 /preferences/current 的可写设置初始 {theme:"dark",alerts:{email:true,sms:false}}，版本 7，ETag: "v7"（假设只有一种 JSON identity 表述）。A/B 都先 GET v7，A 要改 theme=light，B 要改 sms=true；双方使用完整 PUT。

| 时间 | 操作 | 无条件更新结果 | 启用 If-Match 的结果 |
|---|---|---|---|
| 0 | A/B 分别 GET | v7 dark, sms=false | 相同 |
| 1 | A PUT {light,false} + If-Match: "v7"（有条件列） | v8 light,false；200 | v8 light,false；200 |
| 2 | B PUT {dark,true} + If-Match: "v7" | v9 dark,true，A 更改丢失 | 412，仍 v8 light,false |
| 3 | B GET v8 后确认合并，PUT {light,true} + If-Match: "v8" | 不适用 | v9 light,true；200 |

换成 PATCH 也并非天然解决：例如双方 patch 同一数组，仍可能覆盖彼此。If-Match: * 只要求存在至少一个当前表述，不检查 v7 是否仍然最新；若 B 用它，可能仍覆盖 A。弱 ETag 对 If-Match 强比较永不匹配。If-None-Match: * 配合 PUT 可要求仅在不存在当前表述时创建；已存在返回 412；GET/HEAD 匹配 If-None-Match 的失败条件则是 304。请求必须首先通过正常的身份、授权、路由、业务等有效性检查，条件不能帮助未授权主体探测资源。规范对已能确认请求效果已经成功的特例允许 If-Match 不匹配时返回 2xx，不再次执行；本 API 选择统一 412，不能仅看到目标字段碰巧相等就假定已执行过同一意图。

错误的代码顺序：读取 version=7；在应用比较成功；T2 改为 v8；T1 无条件 UPDATE。正确做法把版本判断和写入放在同一数据库原子操作中（教学 SQL，具体事务/锁见持久化章节）：

~~~sql
UPDATE preferences
SET theme = 'light', version = version + 1
WHERE owner_id = 'cus-7' AND tenant_id = 'A' AND version = 7;
~~~

在假设该 owner/tenant 唯一且已授权、资源存在、事务提交成功的情况下，affected_rows=1 表示本次更新成功；0 表示没有匹配当前版本（也可能被删/不在范围，重新确认正常请求语义再映射 404/412）。两事务同时发同条件，数据库协调后最多一笔以 v7 为条件更新成功；成功方回读/返回其已提交的版本而不是无锁读到不相关后续版本。不能将 SQL 行数=1 视作事务已提交。若有跨行不变量，仍需数据库事务/约束；单个 ETag 不提供全局事务。

### 6.3 同时带多个条件时

RFC 9110 §13.2.2 给出求值顺序；常见组合（忽略 Range 等本章不展开的条件）：先 If-Match；无它才考虑 If-Unmodified-Since；再 If-None-Match；在 GET/HEAD 且没有 If-None-Match 时才评估 If-Modified-Since。普通请求本来就会返回非 2xx/412（例如 401、404、重定向）时，通常优先该正常结果而非条件。例：GET v8 同时带 If-None-Match: "v7" 与未来日期 If-Modified-Since，ETag 不匹配，应继续正常 GET，不能因日期返回 304。条件失败后不得自动删 If-Match 重试，否则业务并发保护被主动绕过。

## 7. HTTP 缓存：存储、选择、新鲜度、重验证、失效

客户端私有缓存和代理/CDN 共享缓存保存的是 HTTP 响应（状态、Header、Body），不是 Redis 里的订单对象。缓存键主要依据请求方法和目标 URI，常见缓存只存 GET；Vary 追加影响选定表述的请求 Header。是否允许缓存、是否适合当前请求、是否新鲜是不同判断。

### 7.1 指令的具体行为

| 响应 Cache-Control | 私有缓存 | 共享缓存 | 复用行为 |
|---|---|---|---|
| no-store | 不得保存 | 不得保存 | 无可复用的新条目；不是清除全部历史存储的隐私措施 |
| no-cache | 可存 | 满足其他条件可存 | 每次复用前成功验证 |
| private, max-age=60 | 可存 | 不得保存该响应 | 私有缓存可在新鲜期内复用 |
| public, max-age=60, s-maxage=10 | 可存 | 可存 | 私有新鲜期 60s，共享 10s |
| max-age=0, must-revalidate | 可存 | 满足其他条件可存 | 立即陈旧；陈旧后不能未经成功重验证而复用（断网也不能擅自回旧值） |

表中假设 GET/200，未触发其他存储限制。带 Authorization 的请求，RFC 9111 默认限制共享缓存复用，特定指令（如 public、s-maxage、must-revalidate）可允许共享缓存依据其各自条件保存/复用；不要把它们无意加入用户订单响应。Cookie 也不自动保证隔离。对敏感订单通常 no-store；私有保存若允许要评估共享设备及退出登录后留存。no-cache 并非不存，private 不等于浏览器不存。

### 7.2 带 Age、Vary 和 ETag 的具体时间线

假设公开商品 /products/p-1 响应：

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=60, s-maxage=10
Vary: Accept-Language
ETag: "p1-en-v1"
Age: 4

{"id":"p-1","name":"Pen","priceCents":1000}
~~~

简化忽略网络时延与时钟偏差，代理在 t=0 接到已有 4 秒 Age 的英文表述；Age 是 HTTP 响应自生成或成功验证起的估计年龄，不是该进程收到后的时间。假设缓存正常且允许存储。

| 时刻 | 请求/事件 | 共享缓存和源站动作 |
|---|---|---|
| t=0 | 英文 GET | 存下英文条目，年龄 4 < 10 |
| t=3 | 英文 GET | 年龄约 7，新鲜，缓存可直接返回 200 与原 Body |
| t=4 | 中文 GET | Vary 不匹配，另向源站取得中文表述（不同 ETag），不能复用英文 |
| t=5 | 源站价格改 1200，版本 v2（绕过此缓存） | 英文条目仍新鲜，缓存尚不知道 |
| t=6 | 英文 GET | Age≈10，已陈旧，通常发 If-None-Match: "p1-en-v1" 向源站验证 |
| t=6+ | 源站选定表述 v2 | 200，缓存替换 Body/ETag；若价格没改、ETag 仍 v1，则源站回 304，缓存更新元数据并利用旧 Body |

t=5 到 t=6 可读到旧价格是 TTL 合同允许的短暂陈旧；不能据此认定支付价格，创建订单应按明确服务端定价规则校验。若客户端仅需要旧响应且缓存按规定允许陈旧复用，流程可以不同；本例假设正常在线并执行验证。若改为 no-cache，则 t=3 也必须验证；若改为 private，则 CDN 不保存而浏览器缓存可在 60s 内使用。Vary: Accept-Language 只按相关 Header 匹配，绝不替代身份授权。高基数 Header 会增加变体数量降低命中率，不能把任意追踪 ID 纳入 Vary。

### 7.3 写入后的失效、负缓存（Negative Cache）

成功的 unsafe 请求穿过缓存时，缓存对目标 URI 的已存响应须失效；同源 Location/Content-Location 等关联 URI 可能被失效，并非任意关联路径都自动刷新。未穿过该缓存的其他写入也不会自动知晓。

教学场景：t0 缓存 /orders/ord-42 与 /customers/cus-7/orders（均假设私有、允许保存）；t1 PUT /orders/ord-42 成功且经过此缓存；成员缓存失效，列表旧值却仍可能保存。选择短 TTL=5s 能接受最多约 5s 新鲜期（不含允许陈旧的其它策略）；需要读己之写时，在这一客户端成功写之后对列表主动失效或要求验证，跨设备/多缓存仍需适当失效机制。应用缓存与 HTTP 缓存独立，不能只删除 Redis 数据就认为 CDN 已更新。

404 可在满足缓存条件时被启发式缓存。初始 GET /products/p-2 → 404 + max-age=30；若 t5 产品在另一入口创建，t8 GET 仍可能被缓存为 404，直到失效或重验证。若该对象马上可创建并要求及时可见，负响应采用短 TTL 或 no-store。对于隐藏权限的 404，应特别阻止跨身份缓存与错误复用。验证缓存实现须从真实浏览器/代理路径检查 Age、Vary、Authorization、不同租户与实际失效；本章实验不宣称测试了实际 CDN。

## 8. 错误契约：Problem Details 让机器决策与人类诊断分开

RFC 9457 定义 application/problem+json。type 标识问题类型，title 是简短概述，status 若提供应与实际 HTTP 状态一致，detail 解释这次发生的情况，instance 可标识这次问题发生。code、traceId、fieldErrors 是应用扩展，不是该 RFC 保证所有 API 都有的标准字段。

~~~http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
Cache-Control: no-store
~~~

~~~json
{
  "type": "https://api.example.invalid/problems/order-not-cancellable",
  "title": "订单当前不能取消",
  "status": 409,
  "detail": "订单已进入配送流程，请使用售后流程。",
  "instance": "/problems/occurrences/err-7",
  "code": "ORDER_NOT_CANCELLABLE",
  "traceId": "trace-7"
}
~~~

客户端依据稳定 type/code 选择动作，不通过解析中文 detail 判断错误。文案可以本地化，机器标识不随措辞改变；新增错误类型时客户端仍应有未知类型回退，不能直接崩溃或把未知错误视为成功。type URI 在本例是占位文档地址，生产应有稳定解释与恢复指引。

字段校验可附 fieldErrors，但路径和错误码格式需要约定；不要把密码、银行卡输入原值或内部 SQL 放进 detail/扩展。traceId 用于关联受控日志，不是让公网用户凭此查询内部任意日志。instance 也不要求公开内部堆栈页面。

异常映射要覆盖过滤器/安全链、反序列化、领域拒绝与提交失败，不能只保护 Controller 正常进入后的异常。网关可能自行返回另一种格式，SDK 必须能安全处理非 JSON 错误。线上 HTTP 状态是通用协议处理结果的信号，不能 Body 写 500、外层仍 200，让监控、缓存和调用方各作不同判断。

### 8.1 稳定类型、HTTP 状态和诊断的不同职责

使用 §4 的网关、认证和 API。假设 SDK 根据 status 做通用错误路由，根据稳定的 type（或 API 另有约定时 code）做具体交互。

| 请求结果 | 线上可用的信息 | 客户端判定 |
|---|---|---|
| 422 + application/problem+json, type=/problems/invalid-quantity, fieldErrors=[{path:"items[0].quantity",code:"OUT_OF_RANGE"}] | 字段错误，禁止回显秘密 | 标红该输入；不自动重试 |
| 409 + 订单不可取消 Problem Details | 订单当前状态冲突 | 引导售后；不重复取消 |
| 412 + 版本冲突 Problem Details | 丢失更新前提不满足 | GET 最新数据，合并后带新版本 |
| 429 + Retry-After: 15 | 暂时限流（或 API 稳定码表明配额耗尽） | 确认可重试及预算，否则转人工 |
| 502 + text/html（网关默认页） | 无可读业务错误；结果可能未知 | 只按 HTTP 状态处理，不执行 HTML、不当 JSON 成功解析 |
| 200 + {"status":500} | HTTP 层声明成功，Body 矛盾 | SDK 视为契约违规，记录安全诊断；不能指望网关按 500 处理 |

RFC 9457 的 type 缺省语义为 about:blank（表示不额外区分通用 HTTP 状态）；如果选用类型 URI，本例中的占位地址替换为稳定的问题类型文档。status 是源站生成状态的提示字段，生成器必须与线上 HTTP 状态协调；代理确实可能改变线上状态，客户端应以收到的 HTTP 状态决定通用行为，而非把 Body status 当 HTTP 替代品。新增 type 不应导致 SDK 崩溃；detail 可本地化，不能充当机器码。

实现时可在 Spring MVC 集中定义异常映射，但不能假定 ControllerAdvice 接住安全过滤器、网关或已提交流式响应中的所有错误。举例：解析器拒绝 malformed JSON，领域方法从未执行，映射 400；领域拒绝取消映射 409；事务提交阶段抛连接异常，不能先写 201 再补一个 500，客户端可能已看到成功。先确定提交结果再发送成功响应；若事务结果不确定，保留请求标识供恢复。真实的框架注册/异常链见 [Spring MVC 与 WebFlux](../02-Spring生态/03-Spring-MVC、WebFlux与请求处理模型.md)，API 版本和统一错误模型见 [本目录 03](03-API版本、向后兼容、幂等性与错误模型.md)。


## 9. 安全与可观测：资源引用不是访问许可

URI 和 Query 可能进入浏览器历史、代理日志、监控和 Referer 等路径，所以不要把 Access Token、密码和敏感个人资料放进去。HTTPS 保护传输路径，不会自动清除端点日志和历史。Body 也需要脱敏与访问控制，不能把“移到 Body”当作全部安全治理。

每个资源访问都做 Ownership/Tenant Authorization，批量、导出、计数、子资源和操作状态同样受保护。路径 ID 不能直接决定可信租户；选择不可猜 ID 只减少枚举，不能替代授权。对删除/退款/审批等动作还需检查当前状态和操作者角色，字段级可写权限也应限定。

Correlation ID 是关联一次调用链的标识，W3C Trace Context 等是另一种可采用的标准传播机制；任意自定义 X-Correlation-ID 不因普遍出现而自动是 HTTP 核心标准。外部 ID 需要长度、字符和日志安全校验，避免注入、伪装或高基数指标；必要时生成内部可信 ID，保留受控映射。

观测分别记录 HTTP 状态、稳定业务码、延迟、依赖原因和结果未知次数。不要将每个路径中的订单 ID 当作指标标签，应用路由模板聚合，避免时间序列爆炸与个人数据暴露。日志记录请求体也应按字段最小化，而不是为了调试输出全部资料。

### 9.1 对象授权和缓存隔离反例

即使攻击者知道 ord-99 的 URI 或上一请求的 ETag，也不能访问 B 的订单。教学查询：

~~~sql
SELECT id, state, total_cents, version
FROM orders
WHERE id = :id AND tenant_id = :principalTenant AND owner_id = :principalCustomer;
~~~

参数取自服务器已验证 principal，而非请求体或 X-Tenant-Id 自称值。A/cus-7 查 ord-99 时无匹配行；A/cus-7 查 ord-42 命中一行。若管理角色允许查同租户多个客户，必须先确定管理权限再放宽 owner 条件，不能放宽 tenant。子资源、导出、统计、任务 op-9 都从可信归属约束派生，校验须与实际查询/写入协调。不经过该约束的 GET + If-None-Match 返回 304 也可能泄露是否存在，且缓存可能错误复用旧 Body。所有被保护的表述应先授权再执行条件求值；隐藏存在性的 404 和私有内容设 no-store 是本 API 的保守选择。

错误例：GET /orders/ord-42?access_token=secret-42 即使 HTTPS，反向代理可能把完整 URL 写到 access log；网页同源导航可能传播含 Query 的 Referer。改用 Authorization Header，限制日志采集该头、Cookie 和请求 Body 的敏感字段；本例的 Token 只是占位。不要把 URL 转 Body 就认为安全。

### 9.2 监控如何发现协议错误

教学输入：60 秒内 POST /orders 共 1000 请求，其中 20 次网关 504、10 次领域 409、5 次 500。若后端统一把错误包装成 200，应用按 2xx 统计会把那 15 次实际失败视作成功（20 次网关 504 不会被应用包装）。网关从线上 HTTP 仍可观察到 504，须用 trace id 连接应用事务记录区分“超时且提交”和“未提交”。若本例将 409 定义为预期业务拒绝，应单列而非当成可用性故障；是否纳入特定 SLO 分母由定义决定。一次重试可能多一个 HTTP request，却是同一业务 intent，监控应区分传输请求量和新建订单量。

以路由模板 /orders/{id}、method、status、有限稳定错误码聚合。把 100 万订单的 ID 作为 metrics label 会额外产生最多约百万级维度组合，暴露敏感信息且占用时序库容量；详情放在授权日志，必要时采样，traceId 验证格式/长度，来自外部的值不能无条件作为可信身份。Correlation ID 是应用约定，采用 W3C Trace Context 时则按 traceparent 格式与信任边界传播（不因头名存在就保证全链追踪）。


## 10. 请求结果未知：重复订单如何产生，又如何恢复

教学场景：租户 A/cus-7 提交 POST /orders，items=[p-1 ×2]，意图键 k7。最初订单数 0，去重结果表无行。HTTP 客户端读取响应超时 2s。

| 时刻 | 无去重 | 同一业务键 + 持久化结果 |
|---|---|---|
| t0 | 解析请求、检查权限 | 同样，额外查 (tenant, principal, operation, key) |
| t1 | 本地事务插入 ord-42、提交 | 同一事务占用唯一键 k7、写 ord-42 和结果，提交 |
| t2 | 201 尚未到达，连接断开 | 相同，客户端仅知结果未知 |
| t3 | 重试 POST 另一个请求键/无键 | 同 k7、同输入指纹重试 |
| t4 | 插入 ord-44，订单数 2 | 读取已提交结果 ord-42，按约定返回原 201/Location，订单数 1 |

原请求从未送达与已提交但响应丢失，在客户端可能表现为相同超时；所以 504/连接断开不证明未执行。接口需要定义结果查询/重试策略：相同键作用域（租户+主体+操作）、稳定输入指纹（业务规范化方式一致）、有效期、并发与错误处理；这不是 HTTP 标准为所有名为 Idempotency-Key 的 Header 提供的实现。

并发同键两个请求在 t0 同时看到“没有”：不能只做普通 SELECT 再 INSERT 订单；唯一约束协调占用，第二事务等待首事务结果。如果首事务提交，第二读回成功结果；若首事务回滚，第二可取得占用并尝试创建（注意有些 DB 中唯一冲突会使当前事务须回滚后开启新事务查询）。同键但商品改成三件（不同指纹）则拒绝（本契约 409，code=IDEMPOTENCY_KEY_REUSED），不能返回旧二件订单假装成功。租户 B/k7 有独立命名空间，仍必须验权。

两个坏顺序：先建订单，再单独写 Redis 去重（中间崩溃 → 第二次创建）；先写去重成功，再建订单（中间失败 → 返回不存在的资源）。若本地事务包含订单、唯一占用及可重放结果即可关闭本地这个窗口。外部退款/支付仍有独立的未知结果，需要稳定业务标识、对端支持相应去重/查结果契约、可靠状态机，不能靠本地键证明全链 exactly-once。

假设 k7 结果保存 24 小时，客户端在 26 小时后用原键再次 POST 可能产生新订单；因此承诺只在协议有效时间内，超出窗口应查询业务记录并人工/业务判断，不能无限自动重试。429 的 Retry-After=15 但调用方总剩余时限只有 5 秒，则停止本轮并报告暂不可完成，不等待 15 秒突破预算。对瞬态错误的有限退避加抖动、调用链预算和幂等条件是不同约束。具体去重表、锁竞争、补偿及最终一致性见 [API 版本与幂等](03-API版本、向后兼容、幂等性与错误模型.md) 及 [幂等、去重、补偿与最终一致性](../05-后端性能与可靠性/04-幂等、去重、补偿与最终一致性.md)；本章只定义 HTTP 结果语义和恢复边界。

## 11. 面试练习：完整回答与深入追问

以下均为本章设计的练习题，不是任何公司的官方真题。先给结论，再明确对象、操作、结果和反例。

### 11.1 “怎样设计创建、查询、取消订单 API？”

可表达回答：“我先明确订单与取消申请的身份和生命周期。POST /orders 创建订单并在提交后返回 201 与 Location；GET 成员和集合保持安全读取。取消若涉及退款等长流程，我会创建可跟踪操作，202 表示接受而非完成，提供状态地址、终态错误和结果保留策略。并发修改用条件请求，重复提交用作用域明确的幂等协议，所有查询与状态资源都受租户和归属授权。”

追问：“为什么不直接 PATCH status=CANCELLED？”答案：若取消只有简单状态替换且业务明确允许，可以设计；但实际退款、库存释放和审计使它通常不是任意字段更新。命令/申请资源更能表达过程，避免让调用者跳过状态机。

### 11.2 “PUT、PATCH、POST 的区别？”

可表达回答：“PUT 针对客户端已选择 URI 的创建/替换，可写表述范围要定义清楚，预期效果幂等。PATCH 按媒体类型定义的补丁修改，不保证幂等；POST 按目标资源语义处理，常用于创建或命令，也不默认幂等。选择不是看 Body 大小，而是看身份由谁决定、修改语义和重复执行效果。”

追问：“重复 PATCH 设置名字是否幂等？”答案：相同替换操作可以幂等，但重复向数组追加就可能增加多个元素。必须按具体补丁操作判断，不能由方法名统一推导。

### 11.3 “409 和 412 怎样选？”

可表达回答：“If-Match 等请求前置条件不成立用 412；当前业务状态与操作冲突，如已发货不能取消，可用 409；若政策要求条件请求却没提供，可用 428。对每类错误提供稳定 type/code，让客户端知道是重新读取合并、修改业务动作还是补条件。”

追问：“版本过期后自动拿最新版本覆盖呢？”答案：这会隐藏并发编辑冲突。应重新读取并按业务合并或让用户确认，不能悄悄放弃原前提。

### 11.4 “为什么不能所有错误都返回 200？”

可表达回答：“HTTP 状态会被客户端、网关、缓存和监控共同使用。把失败塞进 200 Body，会使重试、告警和成功率失真，还可能缓存错误结果。我会用适当状态表达通用阶段，再用 Problem Details 的稳定类型和业务码表达具体原因，公众消息与内部诊断分开。”

追问：“返回 500 就安全重试吗？”答案：不保证，写入可能已提交。应按操作幂等性和结果查询协议决定，限制重试次数和总预算，而不只看状态码。

### 11.5 “为什么使用同一个 URI 返回两种表述？怎么验证缓存正确？”

答案：资源身份与表述格式独立。GET /orders/ord-42 带 Accept: application/json 或 text/html，可得到同一资源不同格式，HTTP Content-Type 确认实际格式。若可缓存，Vary: Accept 将两种请求区分，强 ETag 必须绑定表述；不能拿 JSON 的标签证明 HTML 未改。追问：客户端发送两个 If-None-Match 标签？弱比较只要任一匹配所选表述，就可 304；缓存应只更新/复用对应的表述。再追问：为什么不能在授权前匹配标签？因为 304 可泄露存在性或让客户端复用另一主体的数据。

### 11.6 “下面的 PATCH 请求两次后是什么？第二步失败又如何？”

初始 tags=["a"]，theme=dark。输入 JSON Patch [{"op":"add","path":"/tags/-","value":"b"}]。答案：两次成功应用依次 ["a","b"]、["a","b","b"]，追加不是幂等。若在一个 Patch 文档追加后再 test theme=light，test 失败，整个文档不提交，tags 仍 ["a"]。追问：如果换 Merge Patch {"tags":["b"]}？数组整体替换，两次都是 ["b"]。再追问：换 {"nickname":null}？移除成员；若要保留显式 null，需选择支持此语义的补丁格式/契约。不能凭 HTTP PATCH 方法名判断幂等。

### 11.7 “两个客户端都拿到 v7，如何避免覆盖？”

答案：GET 拿到强 ETag，A/B 的 PUT 均带 If-Match: "v7"。A 先用数据库 WHERE version=7 条件更新并提交 v8，B 的同条件影响 0 行，目标仍存在时返回 412，不写入。B 重新 GET 并合并独立字段后用 v8，成功成为 v9。追问：如果查询后在 Java 中比较 version 再 UPDATE？T2 可在比较与 UPDATE 之间改版，故必须原子比较/修改。再追问：If-Match: *？只检查存在，不能保护旧版本；W/"v7" 也不会强匹配。追问：A 的 204 丢了再次改同样值是否一定 204？本 API 选择 412，客户端 GET/查询确认结果，规范允许已经可靠确认请求效果成功的情况下返回 2xx 而不再执行。

### 11.8 “CDN 保存 Age: 4、s-maxage=10 的商品响应，3 秒后和 6 秒后差什么？”

答案：忽略时延时，3 秒后年龄 7<10，可以直接使用；6 秒后年龄 10，不再新鲜，按本章条件执行重验证；ETag 匹配源站 304，缓存利用旧 Body，否则 200 替换。追问：浏览器 max-age=60 呢？私有缓存仍可认为新鲜，即使 CDN 已刷新。追问：如果刚 PUT /products/p-1？途经的缓存须使该目标 URI 的响应失效，不保证其它列表 URI、其它边缘缓存都失效。追问：用户订单想像商品这样共享缓存？必须防止跨主体泄露，本 API 用 no-store，不能相信 Cookie 自动隔离。

### 11.9 “网关 504 后如何决定是否再次 POST？”

答案：如果服务器已经提交订单但响应晚到，新的 POST 可能创建第二张。使用在原业务 intent 存活期内相同的键、相同主体和指纹，服务端需在同一事务协调唯一记录和订单结果。若未提交，重试可以创建；若已提交，重放 ord-42；相同键不同输入则冲突。追问：两请求同时查无键？唯一约束协调，不能只查后写。追问：去重记录过期？在有效期外不再保证去重，应查询业务结果。追问：若退款由另一个服务做？订单去重并不能确保退款去重，需对端协议与持久状态协调。追问：如果 429 Retry-After 15，剩 5 秒？不能无限等待，返回暂不可用/延迟处理，保持重试预算。


## 12. 扫雷自测与完整答案

### 12.1 GET /orders/{id}/cancel 能否通过“文档说会取消”变合理？

不能。它违反 GET 的安全语义，预取、爬虫和链接访问可能无意触发动作。应改用有明确写语义的方法，并保留认证、授权和防重机制；文档不能让中间层知道该 GET 不应自动访问。

### 12.2 DELETE 第一次 204，第二次 404，是否不幂等？

仍可幂等。幂等比较预期作用，删除一次与多次后的资源目标状态相同，响应可以不同。若每次都再次退款，就在业务副作用上破坏幂等，不能只看资源已不存在。

### 12.3 202 后 GET 任务返回 200 且 state=FAILED，是否自相矛盾？

不是。202 表示接受处理，GET 的 200 表示成功读取任务表述，业务失败由该表述的终态说明。契约应提供稳定失败原因和恢复方式，而不是让客户端只看轮询状态码猜业务结果。

### 12.4 no-cache 和 no-store 哪个允许存储？

no-cache 允许存储，但复用前要验证；no-store 要求不存储。处理敏感资料时不能误把 no-cache 当彻底禁止缓存，也不能认为 private 禁止浏览器私有缓存。

### 12.5 If-Match: * 是否能保证用户读到的版本未变化？

不能。它主要要求当前存在表述，不校验具体版本。丢失更新保护要使用适合强比较的实际验证器，并使比较与写入原子协调；弱 ETag 也不能替代这个要求。

### 12.6 同一请求键同 Body，跨两个租户能否共用去重响应？

不能。去重命名空间和结果读取必须包含可信授权范围，否则一方可获得另一方订单结果。键不可猜也不能代替权限。应同时定义输入指纹、有效期与并发状态。

### 12.7 422 是否应该包含原始密码帮助用户排障？

不应该。字段错误应给安全的字段标识与原因码，不回显秘密或内部实现。错误响应可能被浏览器、代理、日志和支持系统留存，最小披露必须贯穿全链。

### 12.8 204 能否附 {"success":true}？

不能把它作为有内容响应使用。需要 JSON 结果选合适的 200；选 204 就没有响应内容，客户端也不应强行 JSON 解析。统一封装工具要尊重这一边界。

### 12.9 内容一样但租户不同，ETag 相同能否跳过授权返回 304？

不能。条件验证不是权限证明。先确定调用方可访问哪个选定表述，再处理验证条件；缓存也要正确隔离，避免重用别人的响应或泄露存在性。

### 12.10 客户端带 Accept: application/xml，但服务只会 JSON；改 Content-Type 能解决吗？

不能。Accept 选择响应，Content-Type 描述消息内容，本 API 返回 406。换 Accept 为 application/json 才符合可用表述；POST 输入格式错误则 415，两者独立。

### 12.11 同时发送 If-None-Match: "v7" 和未来的 If-Modified-Since，当前 v8 会怎样？

正常 GET 返回 200 与 v8 表述；If-None-Match 存在时日期条件被忽略，不匹配代表允许执行 GET。

### 12.12 307 后 SDK 是否可以自动改成 GET？

不可以在自动重定向时改 method。307/308 要保留方法；303 常用于提交后到另一 URI 读结果。写方法自动重定向还要处理结果未知和跨域凭证。

### 12.13 客户端发送 HEAD，返回 Content-Length: 17，可以从连接读取 17 字节 JSON 吗？

不能。HEAD 不含响应内容，Content-Length 若提供描述假想 GET 的字节数。HTTP 客户端应按方法和响应语义判断读取边界。

### 12.14 公开产品在 t0 返回 404、max-age=30，t5 新建，t8 GET 一定看到新产品吗？

不一定。如果写入不经过原缓存、没有失效通知，缓存中的负响应仍新鲜。用合适的负缓存 TTL 或 no-store，必要时验证/失效。

### 12.15 原样重复 PUT 是协议幂等，因此 If-Match 不可能 412 吗？

错误。第一次已将 v7 更新到 v8；第二次旧前提不匹配可 412，且不执行写。幂等关注预期作用，不要求相同响应。其他客户端在两次之间更新时，条件还能保护其变化。


## 13. 实验：在本地观察 HTTP 条件和数据库版本更新

以下是本章实际在隔离环境执行的 Python 3.12.16 / SQLite 3.55.0 标准库实验，不需要安装依赖、联网或操作真实服务。将代码保存为临时的 rest_demo.py，运行 python3 rest_demo.py。HTTP 服务仅在 127.0.0.1 随机端口监听，运行后自动关闭。演示只支持指定的单一资源、强/弱单标签与 *、固定玩具凭证（未满足权限返回 403）；不是完整 RFC parser、生产认证、请求格式校验、缓存或 Spring 实现。SQL 使用内存数据库顺序验证旧版本写入，不宣称实测数据库并发隔离。

~~~python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.client import HTTPConnection
from threading import Thread
import sqlite3

# Single-thread HTTP teaching server; only exact tags / wildcard from this example,
# not a general RFC parser. Normal auth first.
class Handler(BaseHTTPRequestHandler):
    value, version = b'{"theme":"dark"}', 7
    protocol_version = 'HTTP/1.1'
    def log_message(self, *args): pass
    def reply(self, status, body=b'', length=None):
        self.send_response(status)
        if status in (200, 204, 304):
            self.send_header("ETag", f'"v{self.version}"')
        if status not in (204, 304):
            self.send_header("Content-Length", str(len(body) if length is None else length))
            self.send_header("Content-Type", "application/json")
        self.end_headers()
        if body: self.wfile.write(body)
    def authorized(self):
        if self.headers.get("Authorization") != "Bearer demo":
            self.reply(403)
            return False
        return True
    def read(self, head=False):
        if not self.authorized(): return
        tag = self.headers.get("If-None-Match", "").removeprefix("W/")
        if tag in (f'"v{self.version}"', "*"):
            self.reply(304)
        else:
            self.reply(200, b"" if head else self.value, len(self.value))
    def do_GET(self): self.read()
    def do_HEAD(self): self.read(True)
    def do_PUT(self):
        data = self.rfile.read(int(self.headers["Content-Length"]))
        if not self.authorized(): return
        tag = self.headers.get("If-Match")
        if tag is None:
            self.reply(428)
        elif tag not in (f'"v{self.version}"', "*"):
            self.reply(412)
        else:
            Handler.value = data
            Handler.version += 1
            self.reply(204)

server = HTTPServer(("127.0.0.1", 0), Handler)
t = Thread(target=server.serve_forever, daemon=True)
t.start()
def req(method, headers=None, body=None, auth=True):
    c = HTTPConnection("127.0.0.1", server.server_port, timeout=3)
    h = {"Authorization":"Bearer demo"} if auth else {}
    h.update(headers or {})
    try:
        c.request(method, "/preferences/current", body=body, headers=h)
        r = c.getresponse()
        return r.status, r.getheader("ETag"), r.read()
    finally: c.close()
try:
    assert req("GET") == (200, '"v7"', b'{"theme":"dark"}')
    assert req("HEAD") == (200, '"v7"', b'')
    assert req("GET", {"If-None-Match":'W/"v7"'}) == (304, '"v7"', b'')
    assert req("GET", {"If-None-Match":'"v7"'}, auth=False) == (403, None, b'')
    assert req("PUT", body=b'{"theme":"light"}')[0] == 428
    assert req("PUT", {"If-Match":'W/"v7"'}, b'{"theme":"light"}')[0] == 412
    assert req("PUT", {"If-Match":'"v7"'}, b'{"theme":"light"}') == (204, '"v8"', b'')
    assert req("PUT", {"If-Match":'"v7"'}, b'{"theme":"dark"}')[0] == 412
    assert req("GET", {"If-None-Match":'"v7"'}) == (200, '"v8"', b'{"theme":"light"}')
    assert req("PUT", {"If-Match":"*"}, b'{"theme":"dark"}')[0] == 204
    print("HTTP 10 assertions passed")
finally:
    server.shutdown()
    server.server_close()
    t.join()
# Exercise SQLite conditional writes with stale version; no concurrency claim.
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE preferences(tenant_id TEXT, owner_id TEXT, theme TEXT, version INTEGER, PRIMARY KEY(tenant_id,owner_id))")
db.execute("INSERT INTO preferences VALUES('A','cus-7','dark',7)")
db.commit()
sql = "UPDATE preferences SET theme=?,version=version+1 WHERE tenant_id='A' AND owner_id='cus-7' AND version=?"
assert db.execute(sql, ("light",7)).rowcount == 1
db.commit()
assert db.execute(sql, ("dark",7)).rowcount == 0
db.commit()
assert db.execute("SELECT theme,version FROM preferences").fetchone() == ("light",8)
print("SQLite CAS 3 assertions passed", sqlite3.sqlite_version)
db.close()
~~~

实际输出（两组共 13 项断言全部通过）：

~~~text
HTTP 10 assertions passed
SQLite CAS 3 assertions passed 3.55.0
~~~

读代码时把观察结果与机制一一对应：初始 v7，GET 返回 Body，HEAD 与 304 不带内容；弱 If-None-Match 可命中，未通过授权不能 304，且不泄露 ETag；PUT 缺条件 428、弱 If-Match 412；强 v7 成功后 204、版本 v8，旧 v7 再写 412；旧标签 GET 返回新 Body；* 仍可改现存资源。SQLite 的受影响行数先 1 后 0，最终 light/v8。HTTP 服务是串行的，避免测试竞态假象；生产并发正确性应在目标数据库用双事务验证。

### 13.1 生产契约检查（尚未执行）

- 创建：模拟提交与响应之间断网，以同一键重试验证订单唯一；同键不同输入、并发同键及键过期要覆盖。取消：可取消/已发货/重复、异步任务失败、状态越权、退款结果未知。
- 协议：断言 Content-Type、Location、WWW-Authenticate、Allow、ETag 与缓存头，204/304/HEAD 无内容，Problem Details status 与源站 HTTP 状态一致。真实 PATCH 原子性、并发写与提交失败需在实际框架/数据库环境测试。
- 缓存和安全：穿过实际代理/CDN，检查语言和媒体协商、用户/租户隔离、404 后新建、写入后列表刷新。检查成员、集合、子资源、任务、导出、字段级权限和实际日志。
- SDK：非 JSON 网关错误、未知 Problem type、无 Body 成功、重定向与结果未知，确认不会错误解析、无限重试或把失败当成功。

其余 HTTP/JSON 报文、PATCH 操作表、缓存时间线与订单状态机为按规范核对的教学推演，未连接生产或真实 Spring、代理、支付系统，未执行完整端到端和并发实验。上述测试计划不能宣称已经通过。


## 14. 面试前速记

- 资源不是数据库表，表述不是 Entity；URI 身份应稳定，复杂动作按业务生命周期建模。
- Safe 管请求的业务意图，Idempotent 管重复作用；日志可变化，状态码也可不同。
- PUT 替换、PATCH 按补丁格式、POST 按资源语义；方法名不提供去重实现。
- 201 创建、202 接受、200 成功读取/处理、204 无内容；任务成功与 HTTP 查询成功分开。
- 409 管状态冲突，412 管条件失败，428 管要求条件；5xx 不证明写入未发生。
- ETag 校验表述，If-Match 防旧版本覆盖；条件比较必须落到原子写入边界。
- no-cache 可存但需验证，no-store 不存，private 限共享；缓存必须纳入权限范围。
- Problem Details 标准字段与业务扩展分清，客户端读稳定码，不解析文案。
- Header、URI 与 Token 都可能泄露信息；对象授权、输入白名单、日志脱敏共同保护契约。

## 15. 一手来源与适用范围

以下来源供协议核验与可选追溯，正文已解释本章使用的概念和失败推理。Idempotency-Key、任务 Location、业务错误码和 Correlation ID 的具体行为在本文明确为 API 契约，不冒充所有 HTTP 实现共同保证。

- [Fielding 论文，第 5 章 REST（2000）](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)：架构风格、资源、表述与统一接口约束。
- [RFC 9110：HTTP Semantics，2022-06](https://www.rfc-editor.org/rfc/rfc9110.html)：方法、状态、条件请求与表述语义。
- [RFC 9111：HTTP Caching，2022-06](https://www.rfc-editor.org/rfc/rfc9111.html)：存储、验证与缓存指令。
- [RFC 9457：Problem Details，2023-07](https://www.rfc-editor.org/rfc/rfc9457.html)：问题类型、标准成员与扩展。
- [RFC 5789：PATCH Method](https://www.rfc-editor.org/rfc/rfc5789.html)：补丁请求与原子应用。
- [RFC 7396：JSON Merge Patch](https://www.rfc-editor.org/rfc/rfc7396.html)：null、对象与数组处理语义。
- [RFC 6902：JSON Patch](https://www.rfc-editor.org/rfc/rfc6902.html)：操作序列与媒体类型。
- [RFC 6585：Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html)：428、429 等补充状态。
- [W3C Trace Context Level 1（2021-11-23）](https://www.w3.org/TR/2021/REC-trace-context-1-20211123/)：traceparent/tracestate 传播格式及安全边界；本章只使用关联观测语义。
