# 05. REST、GraphQL、gRPC 与异步 API 的选择

> 本章要解决的是“谁需要什么结果、何时需要、失败后如何恢复”，然后才是选通信技术。阅读后应能从业务约束推导方案，解释执行机制，识别看似成功但业务未完成的情况，并给出迁移与验证办法。
>
> 版本范围：HTTP 语义与缓存按 RFC 9110/9111；GraphQL 核心语法与执行示例以 October 2021 规范为基线，不假设后续增量传输扩展；Protobuf 示例使用 proto3（含 optional），gRPC 行为按官方通用文档，具体库与代理能力需在项目锁定版本后验证；Kafka 语义参考 4.1 文档；AsyncAPI 使用 3.0.0 概念。本章不声称这些是所有技术的最新版本。教学场景、预算和指标均为假设，不是用户项目经历或性能基准。

## 一、先区分四种技术实际解决的层次

### 1.1 它们不是四个完全互斥的网络协议

REST（Representational State Transfer，表述性状态转移）是一种架构风格，强调资源标识、统一接口、无状态交互和缓存等约束；工程里常说的“REST API”通常是面向资源的 HTTP API。JSON 只是常见表示格式，HTTP/2 也可以承载 REST，不能把 REST 等同于 HTTP/1.1 + JSON。严格 REST 还包含通过超媒体引导交互的要求，只有名词 URL 并不足以证明满足全部约束。

GraphQL 是有类型的数据查询语言及执行模型：客户端提交字段选择，服务端依据 Schema（类型契约）验证并执行 Resolver（字段解析函数）。它不规定必须用某种数据库，也不由核心规范固定某一种传输。常见部署用 HTTP 处理查询和变更，用额外传输方案承载订阅。

gRPC 是远程过程调用（Remote Procedure Call，RPC）框架，通常用 Protobuf 定义消息与服务，生成客户端 Stub 和服务端接口，并通过 HTTP/2 传输。它让远程调用具有类似方法调用的编程界面，但网络延迟、部分失败、权限和版本偏差仍然存在。

异步 API 描述的是交互时序：发送方提交消息后，不要求业务处理在同一次请求中完成。Kafka 是分区日志平台，SQS 是托管队列服务，Event 是“事件”这一消息语义，三者不是同一分类层次。异步也可以由 HTTP 创建任务再查询完成状态实现，不一定要引入消息中间件。

因此，面试中先把“资源接口、查询表达能力、RPC 编程模型、异步时序”分开。例如 REST 的 POST 可以只受理后台任务；gRPC 可以使用非阻塞客户端，但仍在同一个 RPC 内等待最终回复。“异步代码”不自动等于“业务解耦”。

| 方式（以订单查询与报表生成为例） | 调用方提交什么 | 服务端生成什么 | 返回边界 |
| --- | --- | --- | --- |
| 资源 HTTP | GET /orders/o-1 | 订单的资源表示 | 这一次 HTTP 响应 |
| GraphQL | orders(first: 1) { id totalMinor } | 根据选择集组成的字段结果 | 查询执行结果，可能部分失败 |
| gRPC | GetOrder(OrderRequest{id:"o-1"}) | OrderReply 类型消息 | 本次调用的数据及最终 RPC 状态 |
| 异步任务 | POST /report-jobs 或发送 GenerateReport 指令 | 持久任务 job-42，随后生成报表 | 受理凭据；完成另查 |

同一系统可以同时具有这些能力，例如 GraphQL Resolver 内部调用 gRPC，RPC 服务再写 Outbox 触发异步任务。选择 REST 并不阻止使用队列；选择 GraphQL 并不意味着去掉领域层；换成 gRPC 也不会让跨服务事务变成本地函数。

**命令（Command）与事件（Event）不同**：GenerateReport 请求某个执行者产生结果，可能被拒绝；ReportGenerated 表示已发生事实，多个订阅者可独立响应。不能仅凭收到 GenerateReport 就发布 ReportGenerated。

### 1.2 三个成功时刻必须分别定义

以生成财务报表为例，至少有：请求被校验并持久受理、任务被执行器取走、报表成功生成且可下载。HTTP 202 或消息代理确认，只能证明契约规定的受理阶段成功，不能直接显示“报表生成完成”。

同步交互中也有差别：数据库已经提交，但响应丢失，客户端超时；客户端不知道结果，并不代表服务端失败。对于扣款、创建订单等写操作，各种协议都要定义业务操作 ID、幂等去重、结果查询和重试边界。幂等（Idempotency）指重复提交同一个逻辑操作不会重复产生业务效果，不等于每次网络响应必须完全一样。

选择技术前要回答：调用方必须立即得到确定结果，还是只要拿到可追踪的受理凭证？允许多久的数据陈旧？结果未知时谁负责查证？这三问往往比序列化格式更早决定架构。

### 1.3 Scenario：相同的超时，不同的实际状态

假设订单创建以操作 ID op-17 去重，数据库初始没有该 ID。客户端等待 200ms，业务规定订单提交后才算创建成功。

| 时刻 | 路径 A | 路径 B |
| --- | --- | --- |
| 0ms | 客户端发送 op-17 | 同左 |
| 80ms | 开始数据库事务 | 请求丢失，服务端未收到 |
| 150ms | 提交订单 o-1 和 op-17 的结果记录 | 无记录 |
| 200ms | 响应在途中丢失，客户端超时 | 客户端同样超时 |
| 250ms | 用相同 op-17 重试 | 用相同 op-17 重试 |
| 结果 | 根据唯一键读回 o-1，不再创建 | 首次成功创建一笔订单 |

幂等记录必须与订单提交在一个原子事务里，否则可能“订单存在、去重记录不存在”，下次重试再创建。并发重试同一 ID 应由唯一约束或等价原子状态变更裁决，而不是先 SELECT 不存在再各自 INSERT。还要校验重复 ID 的请求内容是否一致，避免同一 ID 被用于两个不同金额的订单。若用新 ID 重试，数据库无法判断这是对旧操作的重试还是第二笔真实订单。

改成异步时，150ms 提交的是 job-42 与待执行记录，200ms 超时仍有同样的未知状态，但 job-42 可能一直处于 PENDING。即使客户端在 180ms 收到 202，也不能推出报表存在。只要调用者在 200ms 内必须知道信用额度是否已扣减，就不能把“提交任务”悄悄改为“扣减成功”。

追问：客户端使用 Future、CompletableFuture 或非阻塞 I/O 能改变表中业务状态吗？不能；它改变等待线程的方式，不改变服务器是否已提交或何时产生结果。业务是否异步必须由契约和可查询状态决定。

## 二、REST：资源语义、成熟生态与可控的聚合

### 2.1 一次资源请求怎样工作

假设公开商品接口：

~~~http
GET /products/p-42?fields=id,name,price HTTP/1.1
Host: api.example.test
Accept: application/json
~~~

服务端认证、校验字段白名单，读取商品领域模型，将允许公开的字段映射为表示，再返回响应。GET 必须用于读取，不能借查询参数触发扣款；请求无状态意味着每次请求带足处理所需上下文，不意味着服务端不能有数据库、缓存或登录系统。

资源与 HTTP 方法形成统一语义，便于 SDK、网关、调试工具和跨组织调用者理解。创建订单可以 POST /orders，返回新资源位置；读取订单则 GET /orders/{id}。客户端不应依赖数据库表结构，API 里的 Order 是业务契约，不必与 ORM Entity 一一对应。

适合：外部合作方、公开 API、普通资源操作、团队希望用通用 HTTP 工具治理的系统。局限：复杂界面可能需要多个资源，统一的商品表示也可能携带当前屏幕用不到的字段。不能为了坚持“纯资源”而把业务指令拆成一串危险的客户端更新：取消订单应是受权限和状态机控制的一次业务操作，不能让前端直接改订单、库存、退款三张表。

#### 从实际 HTTP 方法和返回值推导调用者行为

| 请求 | 请求体/语义 | 成功返回示例 | 丢失响应后重试 |
| --- | --- | --- | --- |
| GET /orders/o-1 | 读取资源，不要求业务状态改变 | 200 + JSON；不存在 404 | 通常可重试，仍受预算限制 |
| POST /orders | 请求集合处理订单创建指令 | 201 + Location: /orders/o-1 | 方法本身不保证幂等，需操作 ID |
| PUT /orders/o-1/address | 用完整目标地址表示替换该资源 | 200 或 204 | 同样表示重复替换预期效果相同；并发修改仍可能覆盖 |
| PATCH /orders/o-1 | 局部修改指令，具体语义由补丁格式定义 | 200 或 204 | "设为 3" 与 "增加 1" 不同，后者可能重复生效 |
| DELETE /orders/o-1 | 移除资源关联 | 204，第二次可能 404 | 目标消失这个预期效果不变 |

HTTP 的安全方法（Safe Method）不要求业务写入；允许访问日志等附带效果。方法幂等性指目标的预期作用，不保证响应码相同，也不保证所有服务都正确实现。因此不能因为某接口名为 GET 就允许它扣款。

两个客户端同时读到地址 ETag "a7"；甲携带 If-Match: "a7" 更新成功，新版本 "a8"。乙仍带 "a7" 更新应返回 412 Precondition Failed，而不是把甲的地址覆盖掉。服务端需把版本比较与写入做成原子操作；如果先比较再独立 UPDATE，中间仍有竞态。If-Match 使用强比较，弱 ETag 不能作为这种写入前置条件的依据。HTTP 状态和写入并发控制的进一步练习见 [REST资源建模、HTTP语义与状态码](./01-REST资源建模、HTTP语义与状态码.md)、[分页、过滤、排序、批处理与部分更新](./02-分页、过滤、排序、批处理与部分更新.md) 及 [API版本、向后兼容、幂等性与错误模型](./03-API版本、向后兼容、幂等性与错误模型.md)。

### 2.2 “可缓存”有前提，个性化响应尤其危险

公开商品响应可以使用：

~~~http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: public, max-age=60
ETag: "product-p42-r7"
Vary: Accept-Language
~~~

缓存可在新鲜期直接复用；过期后客户端带 If-None-Match，表示未变时服务器可返回 304，节省主体传输。ETag 是表示的校验器，必须与实际表示版本相符。若不同 fields 参数形成不同 URL，缓存应区分它们；若语言由请求头决定，Vary 声明该表示随什么头变化。

订单、余额等私人数据不能套用上述 public 示例。可按风险选择 private 缓存，或用 no-store 禁止存储；no-cache 不是“完全不存”，而是复用前需验证。鉴权请求、共享缓存和响应控制存在专门规则，不能期待 CDN 自动识别全部租户边界。上线要用两个身份实测是否串数据，同时验证刷新、注销、权限变化后的行为。

缓存减少回源，代价是陈旧性与失效治理；如果库存必须在下单时准确，页面商品缓存不能作为扣库存依据，写路径仍需权威检查。REST 的缓存能力来自正确使用 HTTP，不是路径长得像资源就自动生效。

#### Scenario：缓存键、年龄、条件请求和真实回源

用 URL /products/p-42 和语言 en 作为示例缓存键（实际还取决于 HTTP 方法、Vary 指定的头及缓存配置）；初始缓存为空。商品 r7 的价格为 12900 最小货币单位，语言 en 的 ETag 为 "p42-r7-en"。假设 Age=0、无传输延迟、max-age=60：

| 操作 | 源站 | 共享缓存的行为和结果 |
| --- | --- | --- |
| t=0，en GET | 200、r7、ETag | 存下 body 和响应元数据 |
| t=20，zh GET | 200、中文 r7 表示，ETag "p42-r7-zh" | Vary: Accept-Language 使 en 条目不能直接匹配，另存 zh |
| t=30，en GET | 不访问 | 年龄 30 < 60，复用 r7 |
| t=60，en GET | 如果 r7 未变则验证 304 | 年龄 60 已非新鲜；条件请求 If-None-Match: "p42-r7-en"。保留 body、按新响应更新缓存元数据 |
| t=70，源站更新 r8，价格 13900 | 数据库变更 | 不会自动改变共享缓存中已存的 r7 |
| t=90，en GET | 默认无需访问 | 若 t=60 已成功验证且重新取得 60s 新鲜期，仍可能显示 12900 |
| t=125，en GET | 200、r8、ETag "p42-r8-en" | 条件不匹配，替换表示，价格 13900 |

若 t=90 带 Cache-Control: no-cache，缓存不能直接使用旧表示而不成功验证，此时回源得到 r8。304 没有表示主体，不代表业务返回空商品；缓存把已有主体用于响应。客户端若根本没有本地表示，就不能仅依靠 304 取得商品数据。新鲜期判断用实际 current_age（含 Age、Date、传输和驻留时间），不是“每转发一次就重新计时 60s”。

| 指令 | 允许存储？ | 再次复用的条件 |
| --- | --- | --- |
| public, max-age=60 | 可由共享缓存存储（其他条件仍需满足） | 新鲜期内直接使用 |
| private, max-age=60 | 私有缓存可以；共享缓存不得存储该响应 | 私有缓存内遵守 freshness 等规则 |
| no-cache | 可以存储 | 每次复用前需成功验证 |
| no-store | 不得存储本次请求/响应中受指令约束的数据 | 不依靠缓存复用；不是删除历史副本的通用命令 |
| s-maxage=10, max-age=60 | 共享与私有缓存可分别应用 | 共享缓存采用 10s，私有缓存采用 60s |

反例：两个租户用同一个 GET /orders/o-1，源站错误地返回 public,max-age=60 且共享缓存仅按 URL 匹配，没有其他隔离。租户 A 的价格和地址可能被返回给 B。权限校验在源站执行了也不够，因为命中缓存时不调用源站。不要把 Authorization 头当作天然的缓存键；敏感响应优先 private/no-store 并测试网关规则、身份切换与撤权。ETag 也必须对应所选表示，不能把 zh 的实体标签无条件用于 en。

**验证（实际运行）**：Python 3.12.16 标准库的本地 HTTPServer 绑定 127.0.0.1 随机端口，客户端使用 HTTPConnection。依次请求 en、带 en ETag 再请求 en、用 en ETag 请求 zh、源站改 r8 后再带旧 en ETag 请求 en，实际状态为 200 / 304（0 字节主体）/ 200（中文标签）/ 200（13900）。断言通过。这是最小条件 GET 处理器的实验，使用单个标签精确比较，未实现完整弱比较、标签列表、HTTP 缓存代理、真实 Age 计算；上表缓存年龄为规范推演而非 CDN 实测。

### 2.3 Over-fetch 与 Under-fetch 不只有 GraphQL 一个解法

Over-fetch 是取回不需要的字段，例如移动端只显示名称却下载长描述；Under-fetch 是一次调用不够，需要再查关联对象。假设订单页面顺序发五次请求，每次网络往返假设 80ms，光串行往返就约 400ms，尚未算业务处理。并行可以缩短等待，但会增加并发与下游压力；这里是预算推演，不是某协议实测成绩。

可以增加受控 fields 参数、批量查询，或用 BFF（Backend for Frontend，面向特定前端的后端）返回页面需要的聚合视图。BFF 把跨域请求合并在服务器附近，也集中处理部分失败，但增加一层发布、监控与业务映射维护。它适合界面需求稳定、消费者数量有限的场景；若每个终端都不断要求不同字段组合，维护众多页面端点可能比引入 GraphQL 更贵。

无论 REST BFF 还是 GraphQL，一次外部请求都可能展开为几十次内部调用。减少客户端请求数不代表减少数据库工作量。聚合层必须限制列表长度、并行扇出和总时间，并区分必需数据与可降级数据，例如“推荐服务失败可不展示推荐，订单金额失败不能伪造为零”。

#### Scenario：固定 80ms 客户端 RTT，接口形状变化后的成本

假设订单卡片依赖订单详情、买家、地址、配送、推荐共五次调用；订单详情先提供四个关联 ID，后四个可并行。忽略处理时间：

| 方案 | 客户端等待下限 | 服务器侧任务 |
| --- | --- | --- |
| 五次串行网络请求 | 5×80=400ms | 五个查询 |
| 先订单，再并行四个 | 2×80=160ms | 仍五个查询，第二波四并发 |
| BFF 或 GraphQL 一次客户端往返 | 80ms + 聚合内部等待 | 仍可能五个查询；若每个内部查询 10ms，详情后并行四个则约 100ms 总下限 |
| 单库可控 JOIN / 批量读取 | 一个外部往返 + 数据库处理 | 可能降低查询往返，但 JOIN 可能扩张行数；跨服务不能直接假设共享数据库 |

这个计算不是延迟基准，只比较指定依赖图。若四个关联存在串行依赖，不能按一波并发计算；若推荐依赖 200ms 且可降级，应给推荐较短超时并返回明确 unavailable，而不是整个订单页等待或把必需金额设为 0。HTTP/2 多路复用可以让并行请求共享连接，但没有消除客户端必须等待第一步 ID 的因果依赖。只有固定页面的少数消费端时先尝试 BFF；需求组合频繁变化且愿意维护 Schema、批量与成本控制时再考虑 GraphQL。

## 三、GraphQL：把字段选择权交给客户端，也把成本治理带进来

### 3.1 Schema、查询和 Resolver 如何衔接

下面是一个完整的最小教学类型定义，不包含变更与订阅：

~~~graphql
type Query {
  orders(first: Int!): [Order!]!
}

type Order {
  id: ID!
  totalMinor: Int!
  buyer: Buyer
}

type Buyer {
  id: ID!
  displayName: String!
}
~~~

ID 是标识而非可计算的数字；感叹号表示非空，方括号表示列表。orders 不为空，列表内的 Order 也不为空；buyer 可以为空，便于表达买家不可访问或依赖暂时失败。此例的金额采用最小货币单位且限定在 GraphQL Int 的有符号 32 位范围内；大金额应设计并解释自定义标量或字符串契约，不能悄悄溢出。真实多币种接口还必须返回币种。

客户端查询：

~~~graphql
query OrderCards($n: Int!) {
  orders(first: $n) {
    id
    totalMinor
    buyer { id displayName }
  }
}
~~~

变量 n 假设为 20。执行器先解析语法、检查字段和变量类型，再运行顶层 orders Resolver；它调用应用服务取得订单，每个 buyer 字段再由相应 Resolver 取得买家，最终按选择集组合响应。变量绑定避免自己拼接查询字符串，但 Resolver 内 SQL 仍须参数化。Schema 通过不代表请求便宜：first: 100000 仍然符合 Int!，必须额外限制业务范围。

领域边界要保留在应用服务：查 Order 时校验主体与租户范围，查 Buyer 时校验是否允许看到该字段。不能把 ORM 全图直接暴露为 Schema，否则一个看似普通关联可能绕过领域授权、引发懒加载扫描或泄露内部字段。客户端能选择字段，不意味着客户端有权定义数据库查询或跨租户读取。

#### 从 HTTP 输入到字段解析的完整路径

假设 orders 表内仅有 o-1（12900，b2）和 o-2（500，b1），买家 b2=Bo、b1=Ann；当前用户可读两笔订单及买家。下列请求使用上一段 Schema，明确指定操作名和变量：

~~~http
POST /graphql HTTP/1.1
Host: api.example.test
Content-Type: application/json
Accept: application/graphql-response+json, application/json

{"operationName":"OrderCards","query":"query OrderCards($n: Int!) { orders(first: $n) { id totalMinor buyer { id displayName } } }","variables":{"n":2}}
~~~

~~~json
{"data":{"orders":[
  {"id":"o-1","totalMinor":12900,"buyer":{"id":"b2","displayName":"Bo"}},
  {"id":"o-2","totalMinor":500,"buyer":{"id":"b1","displayName":"Ann"}}
]}}
~~~

真实处理链可分为四步：

1. Parse：把查询文本解析成 AST（抽象语法树），缺括号时直接失败，不执行 Resolver。
2. Validate：使用 Schema 校验 AST，例如把 totalMinor 改为 amountEuro（未声明）会拒绝；对象类型 buyer 必须有子选择集；Int 不能再选子字段。
3. Coerce variables：将 JSON 变量按声明解析。n 缺失、null 或字符串 "2" 都不能满足 Int!。n=100000 可满足类型，因此额外业务上限必须另外校验。
4. Execute：orders Resolver 返回列表，订单的 id、totalMinor 可直接读取对象属性；buyer Resolver 读取父对象 buyerId 后加载买家，返回对象再解析其属性。查询的独立字段可并行，不能依赖其书写顺序触发副作用。最终按照响应字段名（有别名则用别名）组装 JSON，同时报告执行期错误。

步骤 1–3 失败属于 Request Error，GraphQL October 2021 规范的错误响应包含 errors 且没有 data；第 4 步某字段失败则是 Field Error，data 项存在（可能为 null），errors 中记录错误位置。HTTP 传输有不同实现：开发时明确协商 media type；GraphQL-over-HTTP 的工作草案区分 GraphQL 响应媒体类型和旧 application/json，不能把草案细节当作核心语言规范，也不能只看 HTTP 状态码。

改变选择集为 orders(first:2){id}，嵌套 buyer Resolver 不需要执行；但 orders Resolver 如果内部无条件 JOIN 买家、加载所有属性，仍然浪费数据库资源。GraphQL 指定的是输出字段，不自动把选择集翻译成最优 SQL；优化要由应用服务、Resolver 或经过授权的查询规划实现。

### 3.2 N+1、DataLoader 与权限隔离

如果查订单用一次 SQL，20 个订单分别查买家，再发 20 次 SQL，就是 1+N。N 增大时即使单次查询很快，总连接占用和网络等待也会恶化。

DataLoader 是常见的“收集键 → 批量读取 → 按键还原”的加载工具，不是 GraphQL 内置保证。一次请求中把 buyerId 收集起来，用受租户和权限约束的批量接口查询，然后按原键顺序返回等长结果。数据库返回顺序不可靠，缺失项也不能被移除后让后续位置错配。请求内缓存避免同一买家重复加载，但不能代替分布式缓存。

例如原键 [b2,b1,b2,b9]，数据库只返回 b1、b2。正确对齐结果是 [买家2,买家1,买家2,null]，而不是把数据库两行直接返回。重复键是否由工具预先去重取决于配置，批量函数都必须遵守该工具的长度与顺序契约。应先在请求级创建加载器并绑定认证上下文；把不同用户共用同一个只按 buyerId 缓存的加载器，可能绕过新权限或串租户。

批量化有边界：20 个对象如果来自不同权限域或不同下游，未必能合为一个 SQL。批次太大还会超过参数限制；因此限制每批键数，控制并行批数，对缺失、无权限和依赖失败分别约定语义。变更后若同一请求还要读，必须清除或更新相应缓存，否则会读到请求内旧值。

#### Java 批加载 API 与调度时机

以 java-dataloader 的 DataLoaderFactory/BatchLoader API 为例（以项目锁定库版本为准；下面是未运行的 Java 片段，假设 repo 提供授权批查、ioExecutor 是受限的 I/O 线程池）：

~~~java
BatchLoader<String, Buyer> batch = keys ->
    CompletableFuture.supplyAsync(() -> {
        Map<String, Buyer> byId = repo.findVisibleByIds(tenant, principal, keys);
        List<Buyer> result = new ArrayList<>();
        for (String id : keys) result.add(byId.get(id));
        return result;
    }, ioExecutor);

DataLoader<String, Buyer> loader = DataLoaderFactory.newDataLoader(batch);
CompletableFuture<Buyer> a = loader.load("b2");
CompletableFuture<Buyer> b = loader.load("b1");
CompletableFuture<Buyer> c = loader.load("b2");
CompletableFuture<Buyer> d = loader.load("b9");
loader.dispatch(); // 独立使用该组件时，触发已登记的批工作
CompletableFuture.allOf(a,b,c,d).join();
// a=Bo, b=Ann, c=Bo, d=null（缺失，按本例约定）
~~~

对象关系：loader 是本次请求共享的调度和缓存对象；每次 load 返回 Future，而不是保证立刻执行 SQL。默认启用请求内缓存时重复键通常共享 Future；本例批次含 b2、b1、b9；返回值需要按这三项排列。关闭缓存后，同一批里可能有四项，必须保留重复顺序。若 max batch size=2，唯一键一次收集后分为 [b2,b1] 和 [b9]，把一批 DB 调用变成两批；限制每批参数但总调用次数增加。

在 GraphQL Java 集成中通常每请求建立 DataLoaderRegistry 并将其注入执行上下文，由选定版本的框架负责批调度；字段 Resolver 返回 loader.load(key) 的 Future，而不是立即 join。若在第一个 load 后阻塞等待再让调度器处理，可能因尚未 dispatch 卡住；逐项 load、dispatch、等待又退化成 N 次 RPC。独立示例中的显式 dispatch 是为了说明机制，不建议在每个 Resolver 里这样做。多级嵌套需要后续批次（父值加载完成才知道下一层键），不存在“一次批查所有未知关联”的保证。

同一次请求里若 Mutation 修改 b2 的名字，先前 Future 缓存了 Bo，应在成功修改后 clear("b2")，必要时 prime 新值；否则后续读取还是旧对象。请求结束丢弃加载器，跨请求 cache 需另行设计。

**实际验证范围**：Python 3.12.16 用 [b2,b1,b2,b9] 对无序两行执行真实字典索引和顺序重建，断言得到 [Bo,Ann,Bo,null]。唯一键批次容量 1、2、100 实际分别得到 3、2、1 批。这里只执行了核心对齐/拆批算法，未启动 Java DataLoader、GraphQL Java 或数据库；框架调度按官方说明推演。

### 3.3 深度限制不足以代表查询成本

一个深度只有两层、却列出十万个订单的查询，可能比深度五层但每层一个对象更贵。治理至少要同时考虑列表上限、嵌套乘数、别名重复选择、批量操作数、昂贵字段和主体配额。

一个自定义成本模型可以是：每个订单基础权重为 1，选择 buyer 时每订单再加 2，则 first=20 的估算成本为 20×(1+2)=60。这里的“2”是本服务根据执行路径校准的相对权重，不是 GraphQL 标准，也不是毫秒。若有嵌套列表，还需乘以子列表上限。对超出预算的查询应在访问下游前拒绝，而不是等连接池耗尽后再取消。

Persisted Query（持久化查询）将操作文本登记为 ID 或哈希。只有“生产环境仅允许已审核操作”的白名单策略，才能把未知查询排除；仅仅用哈希减少传输、允许未命中后上传任意文本，不能获得同样保护。参数仍可能造成高成本，所以已登记操作也需分页上限和授权。关闭 Introspection（类型自省）最多减少暴露，不能替代成本与权限控制。

执行阶段再用总 Deadline、下游超时、并发上限与熔断兜底；客户端取消后停止无用工作，并防止“每字段重试三次”造成扇出放大。按操作名或已登记 ID 统计成本、数据库查询数、依赖耗时；不要用任意查询全文当指标标签，既高基数又可能包含敏感值。

#### Scenario：深度相同、别名使负载翻倍

假设 max(first)=50，单操作成本预算 100，成本函数采用上文 1+2 的权重。比较：

~~~graphql
query TwoLists {
  recent: orders(first:20) { id buyer { displayName } }
  another: orders(first:20) { id buyer { displayName } }
}
~~~

两个不同响应键 recent、another 各自选择一组字段，估算 2×20×3=120，应在执行前拒绝。即使某些 Resolver 实现能复用部分数据，预算不能默认这种优化存在。若 each first=15，估算 90，可以进入执行；若 first=51，单列表上限先拒绝，即使只选 id。使用相同响应键且满足字段合并规则的重复选择与使用不同别名不是同一情况；成本分析器应基于验证后的字段组、实际参数值及保守扇出计算，不按查询文本长度收费。假设售后接口未来允许订单内 10 个明细并每明细取一个 SKU，20×10=200 个明细的乘数必须计入预算，不能仅看深度。

运行期若 90 成本的查询遇到数据库高延迟，前置预算仍无法保证延迟；再用线程池/连接池隔离、真实取消传播及全局并发控制兜底。对应监控项为订单 Resolver 次数、加载器 requested keys/unique keys/batch count、DB statement count、执行字段错误数，才能判断是查询形状还是依赖异常。上述 120 和 90 是自定义工作量推演，不是实测响应时间。

### 3.4 部分数据、非空传播与缓存

如果 buyer Resolver 失败，本例允许返回：

~~~json
{
  "data": {
    "orders": [
      {"id": "o-1", "totalMinor": 12900, "buyer": null}
    ]
  },
  "errors": [
    {
      "message": "Buyer unavailable",
      "path": ["orders", 0, "buyer"],
      "extensions": {"code": "DEPENDENCY_UNAVAILABLE"}
    }
  ]
}
~~~

extensions.code 是本 API 约定，不是核心规范统一业务码。客户端必须同时检查 data 与 errors，不能只看到 HTTP 200 就记录全成功。HTTP 状态如何映射还取决于传输规范、内容类型和实现，核心 GraphQL 规范不等于“所有错误必须 200”。

如果失败的是非空字段，错误会沿父级传播至最近可空位置；把 buyer 改成 Buyer! 会使本例 Order 失效，而 [Order!]! 又可能使整个 data 变为 null。非空承诺提升客户端类型确定性，也扩大故障影响范围，不能只为减少前端判空而把所有字段标为非空。Query 中多个字段也不意味着跨数据库快照；Mutation 顶层字段按规范串行执行，并不自动获得跨服务原子事务。

同一路径 /graphql 上不同查询的内容不同，通用 CDN 不容易只按 URL 直接复用 POST 响应；可以设计已登记 GET 查询、私有响应缓存，或客户端按实体 ID 规范化缓存。缓存键仍需包含变量、身份与影响表示的上下文；实体缓存需处理更新和权限变化。GraphQL 不是不能缓存，而是较多缓存语义需在应用层明确定义。

#### Non-null bubbling：改变一个符号怎样改变响应

沿用两笔订单 o-1、o-2，假设 o-1 的 buyer Resolver 抛出异常，o-2 正常，为突出非空传播，查询 orders(first:2){id buyer{id}}。错误 path 始终指向实际出错字段 ["orders",0,"buyer"]，不能因为整个 data 变 null 就把定位改成根节点。各次使用不同 Schema：

| orders 类型 | buyer 类型 | data 结果（简化） | 原因 |
| --- | --- | --- | --- |
| [Order!]! | Buyer | {"orders":[{"id":"o-1","buyer":null},{"id":"o-2","buyer":{"id":"b1"}}]} | buyer 可空，错误在这里停止 |
| [Order]! | Buyer! | {"orders":[null,{"id":"o-2","buyer":{"id":"b1"}}]} | buyer 非空强制 Order 失效；列表元素可空 |
| [Order] | Buyer! | {"orders":[null,{"id":"o-2","buyer":{"id":"b1"}}]} | 同上，列表本身也可空 |
| [Order!] | Buyer! | {"orders":null} | 列表元素不可为 null，整个列表失效；列表可空 |
| [Order!]! | Buyer! | null | 列表也不可空，错误传播到 data 根 |

最后一种不等于请求未执行；其他 Resolver 可能已经运行，也可能因传播而取消尚未完成的兄弟字段。不同客户端不能把 null 当成一切字段未被请求。若 Buyer.displayName: String! 出错，Buyer 对象首先失效，之后按 buyer/Order/list 的同一规则向上冒泡；errors.path 指向 displayName。

#### Mutation 串行执行不等于事务

假设扩展 Schema：
~~~graphql
type Mutation {
  changeAddress(id: ID!, street: String!): Order
  reserveStock(orderId: ID!): Boolean
}
~~~
执行 mutation M { changeAddress(id:"o-1",street:"A"){id} reserveStock(orderId:"o-1") }。初始地址 B、库存 0；第一个顶层字段提交地址 A，第二个发现库存不足抛错并返回 null（可空）。结果是 data.changeAddress.id="o-1"，data.reserveStock=null，errors 指向 reserveStock；数据库地址已改为 A。GraphQL 规范串行执行顶层 mutation 字段，未提供跨字段回滚。两个并发 HTTP mutation 也不因单次操作内部串行而自动按到达顺序执行。真正要求地址和库存原子变化时，应设计一个领域 Mutation，并在可覆盖资源范围内建立事务；跨服务则另定义补偿、状态机和幂等。

### 3.5 Schema Evolution 与订阅边界

演进应先增加新字段，保留旧语义，标记弃用，观测实际操作使用，迁移消费者后删除。新增必填输入会破坏旧调用；输出新增枚举值也可能让旧客户端穷举分支崩溃。已登记操作可在 CI 对新 Schema 做校验，但仅验证语法不足以证明金额单位、排序、权限或运行成本兼容。

Subscription（订阅）让一次操作持续接收源事件并执行选择集，它解决实时通知，不自动提供离线持久保存、重放或恰好一次。使用 WebSocket/SSE 时还要定义连接认证与撤权、重连游标、断线补读、慢消费者和连接资源。若用户离线一天后必须补齐通知，需持久事件或通知表，不能只保留内存中的在线连接。仅需简单单向进度推送时，HTTP SSE 可能比完整 GraphQL 订阅栈更省维护成本。

#### Subscription Scenario：从事件到响应，断线时会发生什么

假设扩展 Subscription 为 orderChanged(id: ID!): Order，客户端订阅 orderChanged(id:"o-1"){id totalMinor}。源事件流依次产生 o-1 的 v7（12900）和 v8（13900），执行器对每个匹配事件重新执行该选择集并推送两个结果。核心 GraphQL 只定义订阅执行；是否使用 WebSocket、SSE、哪种确认协议、如何重新认证，取决于传输和实现。订阅开始时也不保证返回当前快照，客户端可先 Query，再按契约订阅或使用可回放光标避免间隙。

客户端收到 v7 后断网，v8 在断网期间发生。若源是内存 Pub/Sub，重连新建订阅时通常只看到未来事件；v8 不会凭空补给客户端。若需要恢复最新价格而非每个变更，重连先查询权威快照并按版本处理随后到达的旧事件；若必须逐个送达 v8 等历史变化，则消息应包含持久游标/事件 ID，并定义补读与订阅交接方式。订阅不断产生数据，不能无限缓存同一个请求的 DataLoader；需要按事件执行或有界缓存、超时断开慢消费者和权限重新校验。

本节规范核验范围：[GraphQL October 2021 §6 执行、§7 响应](https://spec.graphql.org/October2021/)、[GraphQL over HTTP 工作草案](https://graphql.github.io/graphql-over-http/draft/)、[java-dataloader 官方文档](https://github.com/graphql-java/java-dataloader)（Java API 为官方仓库所述接口形态，非本机编译验证）。

## 四、gRPC：强契约与流式调用，不能隐藏远程失败

### 4.1 Protobuf 与 Stub 的实际价值

接口定义语言 IDL 把方法和消息结构放在 .proto 文件中，编译器插件生成 Stub 与消息类。调用者按类型构建请求，框架负责序列化、传输、解析和状态；服务器实现对应接口并执行应用服务。字段编号参与二进制编码，JSON 字段名式的思维不能直接套过来。

~~~proto
syntax = "proto3";
package interview.orders.v1;
option java_multiple_files = true;
option java_package = "example.orders.v1";

service OrderService {
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc WatchOrder(GetOrderRequest) returns (stream Order);
}

message GetOrderRequest {
  string order_id = 1;
}

message Order {
  string id = 1;
  int64 total_minor = 2;
  string currency = 3;
  optional string note = 4;
  reserved 5;
  reserved "legacy_status";
}
~~~

这是可交给生成工具的教学契约，尚未提供服务器实现。order_id 为空仍是合法编码，业务服务必须校验，并按身份判断该订单可否读取。optional note 可以表达“未提供”和“提供空字符串”的区别；不带显式存在性的 proto3 标量通常只暴露默认值，不能直接用于“缺失不改、零值重置”的补丁语义。字段存在性规则也不能机械套到 message、oneof 或其他版本语法。

删除历史字段后保留编号与名字，防止以后复用造成旧数据被解释为新含义；reserved 的名字对 JSON/文本等路径也有意义。二进制能读不等于业务兼容：把金额从分改为元，编码完全合法却会造成财务错误。ProtoJSON 与二进制有不同兼容边界，经过 JSON 网关时要额外测试字段名、枚举和大整数表示，不能只跑二进制互通测试。

强类型减少拼错字段和跨语言手写映射，但引入生成工具、运行库、插件和 SDK 发布管理。团队需锁定相互兼容的版本，审查 Schema Diff，并测试“新服务+旧客户端”和“旧服务+新客户端”，不能只让全部最新版本一起通过。

#### 从 .proto 到线上字节：实际计算

设 Order(id="o1", total_minor=150, currency="EUR")，note 未设置。Protobuf 对非负小整数以 Varint 编码（每字节低七位存数据，第八位表示还有后续字节），字段键由 (field_number << 3) | wire_type 组成。字符串是 wire type 2（长度前缀），int64 是 wire type 0（Varint）：

| 字段 | 键 | 值编码 | 完整十六进制 |
| --- | --- | --- | --- |
| id 1 | (1<<3)\|2=10 | 长度 2；UTF-8 "o1" | 0a 02 6f 31 |
| total_minor 2 | 2<<3=16 | 150=22+1×128，首字节 0x96 含继续位，第二字节 01 | 10 96 01 |
| currency 3 | (3<<3)\|2=26 | 长度 3；"EUR" | 1a 03 45 55 52 |

一种合法序列化结果为 12 字节（字段顺序不是规范的语义，也不承诺规范化序列化）：

~~~text
0a 02 6f 31 10 96 01 1a 03 45 55 52
~~~

若 note 设置为空字符串，末尾可再出现 22 00（字段4、字符串、长度0），共 14 字节。Java 生成代码的 hasNote() 此时为 true、getNote()=""；未设置则 hasNote()=false、getNote() 也可返回 ""。要表达“修改 note 为空”与“不修改 note”，不能只比较 getNote()。对于隐式存在性的 total_minor，缺失与设置 0 通常无法仅靠 getter 区别，不能借此判断是否重置金额。proto3 optional 在 protoc 3.15 起正式支持（3.12 需实验参数）。

如果老契约 field 5 是 string legacy_status，新契约把 field 5 复用给 string delivery_address，老消息里的 "PAID" 会被当成 delivery_address；线格式可解析，却是静默语义破坏。若新字段用 6 并 reserved 5 和原名，旧客户端并不知道新字段但可按旧字段解码，现代二进制运行库一般保留未知字段；转成 JSON 或手工逐字段复制时则可能丢弃它们。不能假设经过所有中间转换后保留。ProtoJSON 默认产生：
~~~json
{"id":"o1","totalMinor":"150","currency":"EUR"}
~~~
int64 默认以字符串表示，为了避免 JavaScript Number 在 2^53 附近无法区分相邻整数；不是把金额改为字符串后就不需要单位和范围规则。将 total_minor 改名可能保持二进制编号不变，却影响默认 JSON 字段名。改动前分别跑两种表示的消费者兼容测试，以及业务金额单位测试。

#### gRPC 实际传输的是带前缀的 Protobuf 消息

客户端生成的 Stub 把 GetOrderRequest 变成消息，服务路由由 proto package、service、method 组成。原生 gRPC 请求头的一种示意（HTTP/2 伪头，不是可直接发送的 HTTP/1.1 文本）：

~~~text
:method POST
:scheme https
:path /interview.orders.v1.OrderService/GetOrder
:authority orders.example.test
content-type: application/grpc
te: trailers
grpc-timeout: 200m
~~~

每条消息以 1 字节压缩标志 + 4 字节网络字节序长度 + 消息体组成。上一条 12 字节 Order 响应未压缩时：

~~~text
00 00 00 00 0c | 0a 02 6f 31 10 96 01 1a 03 45 55 52
|  5 字节前缀 |              12 字节 Protobuf              |
~~~

HTTP/2 DATA frame 边界不等于 gRPC 消息边界，消息可能跨 frame，一个 frame 也可能包含多条消息。真正成功还要等最终 grpc-status（通常位于 trailers；可有 Trailers-Only 错误响应），0 表示 OK。例如 HTTP :status=200 + grpc-status=5 是 NOT_FOUND，不是成功订单。反向代理丢掉尾部或给出 HTTP 错误时，客户端会按实际协议和库映射为错误，不能从中推断服务器业务未提交。

**实际验证**：Python 3.12.16 手写正整数 Varint 与字符串的最小编码，输出并断言上述 12 字节、note 空值补 22 00、5 字节前缀长度为 0c；未安装 protoc 或 gRPC runtime，所以未验证实际生成类的二进制、压缩、网络或未知字段透传。编码规则核验自 [Protobuf encoding](https://protobuf.dev/programming-guides/encoding/)、[field presence](https://protobuf.dev/programming-guides/field_presence/)、[gRPC over HTTP/2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)。

#### Java 客户端如何使用上述契约

将文件保存为 orders.proto 后，在已配置 protoc 与 grpc-java 生成插件的工程中，Java 消息类和 OrderServiceGrpc 由构建生成（常用 Maven/Gradle 插件调用生成器，不能只生成普通 Java 消息而不生成服务代码）。对本地教学服务 127.0.0.1:50051，可以这样调用；需已生成类型及 gRPC Java 运行库，下列代码未本机编译运行。

~~~java
ManagedChannel channel = ManagedChannelBuilder
    .forAddress("127.0.0.1", 50051)
    .usePlaintext() // 仅本地隔离实验；生产按服务身份配置 TLS
    .build();
try {
    OrderServiceGrpc.OrderServiceBlockingStub stub =
        OrderServiceGrpc.newBlockingStub(channel);
    GetOrderRequest req = GetOrderRequest.newBuilder()
        .setOrderId("o1").build();
    Order order = stub.withDeadlineAfter(200, TimeUnit.MILLISECONDS)
        .getOrder(req);
    System.out.println(order.getTotalMinor()); // 成功时，本例是 150
} catch (StatusRuntimeException e) {
    System.out.println(e.getStatus().getCode());
} finally {
    channel.shutdownNow(); // 本地一次性实验；生产长生命周期复用 channel
}
~~~

channel 承载连接/名称解析/选择可用端点等客户端传输状态；Stub 持有 channel 和调用配置，withDeadlineAfter 返回带新配置的 Stub。不要每个请求新建 channel，连接建立、TLS 握手和资源释放会掩盖 RPC 优势；也不要长期复用同一个带即将到期 Deadline 的派生 Stub。服务端接入方式是实现生成的 OrderServiceImplBase#getOrder(request, responseObserver)，检查授权、执行领域读取、成功调用 onNext(order) 再 onCompleted()，失败调用 onError(Status.NOT_FOUND.asRuntimeException()) 等。不能先 onCompleted 再发送结果。

使用 newStub(channel) 可以得到异步 Stub，用 StreamObserver 接收 onNext/onError/onCompleted，而不是让线程阻塞等待；Unary 仍然只有一次 RPC 结果，不会变成后台持久任务。

### 4.2 四种调用形态与 Streaming 的容量边界

| 形态 | 消息方向 | 场景与要补的控制 |
|---|---|---|
| Unary | 一请求、一响应 | 查订单；设置 Deadline，限制响应大小 |
| Server Streaming | 一请求、多响应 | 连续订单状态；定义断线恢复点和订阅寿命 |
| Client Streaming | 多请求、一响应 | 分块上传；限制累计大小、校验完整性，定义部分接收是否可恢复 |
| Bidirectional Streaming | 两方向各自连续发送 | 实时协作；定义应用级序号、确认、慢端与重连行为 |

流内消息顺序不等于多个连接间全局顺序。断开后建立新流，框架不会凭空知道上次业务处理到哪一条，必须用序号或游标恢复。HTTP/2 的流量控制限制传输中的数据，不代表应用队列有界；如果 onNext 后把每条消息丢入无界工作队列，内存仍会持续增长。

长期连接会消耗内存、连接额度和代理状态，且升级时需要优雅关闭与重连分散，避免所有客户端同时重连。双向流两端还需避免互相等待对方读完再发送造成停滞。判断是否需要 Streaming，要看业务是否持续产生结果以及对延迟、重放的要求，而不是因为框架支持就把所有查询改成长连接。

#### Streaming Scenario：消息顺序、流量控制和应用确认

WatchOrder 客户端发送一次 GetOrderRequest(o1)，服务端第1条消息表示 v7，第2条 v8，第3条 v9（版本字段是 WatchOrder 生产契约应增加的字段，此处 v 仅为实验事件标记，现有最小 Order 尚无可恢复游标）。如果客户端已经处理 v7、网络断开，客户端可能没有收到 v8，也可能收到 v8 但来不及持久处理；服务器也不知道客户端应用是否成功消费 v8。重新调用原来的 GetOrderRequest 只有 ID，没有 cursor，不能自动补齐。若只是观察最新状态，可重读快照；若每个状态都不可丢，另定义 last_processed_version、持久事件源和按版本去重。

流量控制：假设某条应用流每秒产生 100 条，每条 10KiB，接收者每秒处理 20 条。即使连接没有丢包，若调用 onNext 不做容量检查且将未发送对象堆在无界缓冲区，按净增长 80 条/秒，30 秒约 2400 条、23.44 MiB 纯 payload，另有对象和编码开销。必须让生产速度受发送能力影响，或按业务选择丢弃可覆盖的中间状态/阻断并重连补读。仅调整 HTTP/2 window 不能消除该差额。

Java 的 CallStreamObserver.isReady() 可判断是否适合继续写而不产生过多内部缓冲；setOnReadyHandler 在从非就绪转向就绪时通知应用。实际实现应保留有界队列，在回调里重新读取 isReady()（通知可能已过时），只在可发送且尚未取消时逐项 onNext。服务端可用 ServerCallStreamObserver 检查取消并注册取消处理；按选定 API 初始化规则注册 handler。发送对象必须串行化（不能多个应用线程无保护地调用同一个 StreamObserver）。接收侧可选手动入站请求数量，request(n) 是允许向应用交付 n 条消息的信用，不是确认这些消息已持久化。详见 [CallStreamObserver API](https://grpc.github.io/grpc-java/javadoc/io/grpc/stub/CallStreamObserver.html)（查阅页面标注 grpc-all 1.86.0，涉及实验性接口，实际使用锁定版本）。

追问：HTTP/2 一个 TCP 连接复用多个流，单条长流是否会占用其他流的业务处理线程？协议允许多路复用，但服务端 Executor、连接级流控、应用 CPU/消息缓冲共享，使长流仍可能影响其他 RPC；不能把不同流当成资源完全隔离。容量测试必须包含慢端、连接上限、流关闭与重连。

### 4.3 Deadline、取消、重试和业务结果未知

Deadline 是最晚愿意等到的时间点，Timeout 是一段等待时长。gRPC 默认不替应用设定合适期限，应由业务预算显式设置。假设入口预算 300ms，前序已经耗时 80ms，返回编码预留 20ms，下游最多只能使用约 200ms，不能每一跳重新获得完整 300ms。Java 等实现支持传播已有期限，但应用仍应核对上下文和拦截器是否保留它；不是所有语言默认行为相同。

超时后客户端得到 DEADLINE_EXCEEDED，不证明写事务回滚；取消也只能通知和协作停止，已经提交的扣款不会被“取消 RPC”撤销。服务器要把取消传给可取消任务，对已经开始的数据库或外部调用明确其实际支持范围。需要补偿时执行新的业务指令并记录状态。

UNAVAILABLE 可以是瞬时网络或依赖不可用，INVALID_ARGUMENT 是输入问题，PERMISSION_DENIED 是权限拒绝；不能对所有非 OK 状态一律重试。对可重试操作设置总期限、尝试上限、退避和抖动，并保证幂等。gRPC 有限定条件下的透明重试及可配置策略，不能概括为“完全不会自动重试”或“默认替你安全重试所有调用”。RPC 重试机制不提供业务去重。

写接口可带 operation_id，并由服务器在持久化事务中去重。第一次提交后响应丢失，第二次携同 ID 查询或返回已记录结果。流式 RPC 中应用已处理若干条后失败，通常要按业务检查点恢复，而不是从头无条件重放。重试责任应集中协调，网关、客户端、服务内三层各重试三次，可能放大到 27 次尝试。

#### Deadline 与 Retry Policy：逐步算出还剩多少尝试

对于上文只读 GetOrder 可用方法级 service config（前提是所用客户端支持并启用相应重试；示意配置，不在真实服务运行）：

~~~json
{
  "methodConfig":[{
    "name":[{"service":"interview.orders.v1.OrderService","method":"GetOrder"}],
    "retryPolicy":{
      "maxAttempts":3,
      "initialBackoff":"0.05s",
      "maxBackoff":"0.2s",
      "backoffMultiplier":2,
      "retryableStatusCodes":["UNAVAILABLE"]
    }
  }]
}
~~~

maxAttempts=3 包括初次调用，即最多再尝试两次（透明重试另有机制和条件）。假设剩余预算 200ms，忽略抖动、网络调度、退避服务器提示：

- 0–40ms 第一次失败 UNAVAILABLE，仍有 160ms；退避 50ms，第二次 90ms 开始。
- 90–130ms 第二次同样失败，剩 70ms；第二次退避 nominal 100ms，已超过剩余期限，通常没有第三次完整机会。
- 若第二次返回 INVALID_ARGUMENT，不符合策略，不重试。若在第一步已经收到响应 headers，调用按 gRPC 重试机制被 committed，不再按该策略重建调用，即使后续失败。

实际退避有抖动、重试节流/服务端 pushback、框架实现边界；上述仅是预算推演。即使第三次时间充足也不应把它套到任意写操作。支付 RPC 的初次尝试可能扣款成功，却以 UNAVAILABLE、DEADLINE_EXCEEDED 或连接错误结尾；若需要重试，必须重用业务 ID 并读回已提交结果。来自服务端的 gRPC status 与客户端因 deadline 本地生成的状态都只是调用观察。

| 常见 Code | 通常怎样处理 | 为什么 |
| --- | --- | --- |
| OK(0) | 使用返回值并检查领域语义 | RPC 正常完成但仍可能是明确业务状态 |
| INVALID_ARGUMENT(3) | 修改请求，不按原参数重试 | 输入无效 |
| NOT_FOUND(5) | 明确不存在或不可见策略 | 多次立即查询通常无益 |
| PERMISSION_DENIED(7) / UNAUTHENTICATED(16) | 修复权限或认证 | 不是普通网络瞬时故障 |
| RESOURCE_EXHAUSTED(8) | 检查限流/资源/配额；符合条件时等待或削峰 | 立即扩大并发可能加重故障 |
| UNAVAILABLE(14) | 符合幂等与期限时退避重试 | 可能暂时不可用，但不能推断未执行 |
| DEADLINE_EXCEEDED(4) | 查证写操作，剩余预算允许时有条件地重新发起安全读 | 等待上限不是事务的提交上限 |
| CANCELLED(1) | 停止无用工作，必要时查证结果 | 取消不是撤销已提交修改 |

如果调用链三层“各重试三次”意为初次加两次，总上界 3×3×3=27；若意为额外三次则上界 4³=64。应明确 attempt 与 retry 的计数口径，把整链路请求 ID 和一次重试预算传下去。

### 4.4 Browser、代理、安全与真实性能

浏览器通常不能像原生客户端一样直接控制完整的原生 gRPC 传输细节，常需 gRPC-Web 与代理或服务端适配。所用客户端、模式及代理对不同 Streaming 形态的支持必须实测，不能把原生双向流能力直接许诺给 Web。TLS 终止、HTTP/2、超时、消息大小、尾部状态和负载均衡都要在生产链路验证；只在 localhost 通不能证明公网代理支持。

内部服务也需认证和授权。mTLS（双向 TLS）能验证连接双方工作负载身份，但不自动判断“服务 A 是否可读取租户 B 的订单”；仍要基于可信身份执行业务权限。用户上下文转发要防伪造，不能相信调用方随便填的 tenant-id 元数据。日志应记录方法、状态、延迟和关联 ID，避免原样打印令牌与完整消息体。

Protobuf 的紧凑编码、代码生成和连接复用可能降低某些开销，但“gRPC 总比 REST 快”没有普遍保证。数据库、网络地域、负载、压缩、消息大小和连接数都可能主导延迟。需要比较相同语义和负载下的 p95/p99、吞吐、CPU、内存、网络和运维成本；p99 是 99% 请求不超过的延迟，不能把各阶段 p99 相加当成严格端到端 p99。若瓶颈在慢 SQL，先优化 SQL 通常比换协议更有价值。

#### 浏览器兼容的具体选择

对于官方 grpc/grpc-web 客户端仓库当前说明：Unary 支持 binary grpcweb 与 grpcwebtext；Server Streaming 要使用 grpcwebtext（Base64 表示）；Client Streaming 和 Bidirectional Streaming 尚不属于该客户端当前支持模式。不能把原生 gRPC Java 客户端的四种调用形态套到浏览器，其他实现也需按版本验证。

例如内部 WatchOrder 直接由 Java 使用原生 gRPC，浏览器若只需实时订单状态，可以使用原生 gRPC 到 BFF，BFF 对浏览器暴露 SSE 或 gRPC-Web；若需要浏览器真正双向协作，评估 WebSocket 与应用级协议，而不是宣称全部 gRPC-Web 支持。测试要经过实际入口：HTTP/2 上游、TLS 和 HTTP 状态/尾部状态映射、长连接空闲超时、代理刷新/缓冲是否延迟流式结果、允许的 CORS origin、认证转发与最大消息长度。即使应用返回 200，若代理中断流或丢掉状态也不能计为 OK。官方范围见 [gRPC-Web](https://github.com/grpc/grpc-web)，部署时用所锁定发行版验收。

## 五、异步 API：用时间解耦换取可追踪的状态与恢复责任

### 5.1 Command、Event 与 Queue/Log

Command（命令）表达希望指定能力执行的意图，例如 GenerateInvoice，可能被拒绝；Event（事件）表达已发生的事实，例如 InvoiceIssued，不能把“还没成功开票”命名为已开票事件。发送命令并收到代理确认，不等于业务接受命令，更不等于开票完成。

工作队列通常由竞争消费者分担任务；发布订阅让不同订阅方独立处理一份事件。Kafka 的主题分区是有保留期的日志，消费者组维护消费位置，不同组可独立读取；SQS 标准队列通过接收、可见性超时与删除来处理任务，不能把某个 Kafka 分区的有序日志语义当作所有队列保证。选择产品要依据保留/重放、路由、分组顺序、规模和团队运维能力，而不是只看“有消息队列”四个字。

适合：邮件、报表、审计投递、订单后的物流联动等不必占住前台请求的工作。同步库存确认或即时支付授权如果是下单前置条件，不能用“消息最终会处理”替代明确结果；可改业务为待确认状态，但必须让产品接受失败、取消与等待体验。

异步 HTTP 入口可以把“受理凭证”做成资源：POST /reports 成功持久受理后返回 202，并给 Location: /report-jobs/j-7。客户端 GET 该地址，读取本系统定义的状态 ACCEPTED → RUNNING → SUCCEEDED 或 FAILED；SUCCEEDED 才附可受权访问的下载地址，FAILED 给稳定错误码和可否重试的说明。状态转换应由服务端控制，并按租户与所有者鉴权，不允许客户端任意把 RUNNING 改为 SUCCEEDED。取消请求若与完成竞态，要返回实际终态或明确取消尚在进行，不能承诺一定撤销。

提交时用幂等键避免请求重传创建两份昂贵报表；客户端轮询设置退避和上限，也可辅以 SSE（Server-Sent Events，服务器通过 HTTP 持续向客户端单向推送事件）提示状态变化，断线后仍以持久任务资源为准。把任务设为 FAILED 不代表此前所有外部效果已回滚，若报表过程中还做了收费等动作，需另有费用状态和补偿规则。这比单纯“丢进队列返回成功”多出状态存储与恢复成本，却让失败能被解释和操作。

#### Scenario：客户端真正如何操作一个异步 API

r-17 是同一用户的一次报表操作 ID，初始任务表无该 ID。约定 POST /reports 的语义是“受理”；只有持久写入 job 和待执行记录后才返回：

~~~http
POST /reports HTTP/1.1
Host: api.example.test
Idempotency-Key: r-17
Content-Type: application/json

{"month":"2026-11","format":"csv"}
~~~

~~~http
HTTP/1.1 202 Accepted
Location: /report-jobs/j-7
Content-Type: application/json

{"id":"j-7","status":"ACCEPTED","pollAfterSeconds":2}
~~~

pollAfterSeconds 是该 API 自定义 JSON 字段，Idempotency-Key 使用与保留期也由本系统契约决定。若接收方没有能力持久受理（例如队列达到硬容量且数据库拒绝写入），返回相应 503/429 或明确失败，不发 202 伪造任务。客户端按建议间隔 GET /report-jobs/j-7：

| t | 持久 job 状态 | 操作/结果 |
| --- | --- | --- |
| 0s | ACCEPTED | 创建 job + Outbox 同事务提交 |
| 2s | RUNNING | worker 以条件更新 ACCEPTED→RUNNING 抢占任务 |
| 4s | RUNNING | 客户端查询仍返回 200、status=RUNNING |
| 6s | SUCCEEDED | 文件完成、可读，保存受权下载引用和终态 |
| 8s | SUCCEEDED | 200，body 包含 resultUri；下载仍重新校验权限 |

若 202 响应断开，客户端重发相同 r-17、相同参数，返回同一个 j-7，不重新创建任务；同 ID 改为另一月份应报告冲突，例如 409。worker 崩溃后若一直保持 RUNNING，需有执行 lease/heartbeat 和重领策略；不能仅靠状态名检测崩溃。假设 lease 10s 到期后第二个 worker 重领，旧 worker 迟到写入时应比较 attempt/version/lease token，只有当前拥有者可写 SUCCEEDED；外部文件写入则用幂等路径或版本化结果，防止旧 worker 覆盖。若生成文件成功但终态写入失败，恢复先查证文件是否完整，必要时补状态，而非无条件再次收费。

取消可扩展为 POST /report-jobs/j-7/cancel，服务端条件推进 RUNNING→CANCEL_REQUESTED，worker 确认停止后才 CANCELLED；如果 SUCCEEDED 已先提交，取消返回已完成/冲突而不是承诺撤回文件。用状态资源表达竞态而非只返回布尔值。

### 5.2 Outbox 与消费幂等解决两个不同崩溃窗口

问题一：数据库提交订单后进程崩溃，事件没发出；若先发事件再写库，又可能产生订单不存在的幽灵事件。Outbox（事务发件箱）把订单和待发消息写入同一个本地数据库事务，独立转发器持续发送待发记录。转发器在代理已接受后、标记已发之前崩溃，仍可能重复发送，所以它解决数据库与事件的可靠衔接，不消除重复。

问题二：消费者已写数据库，尚未确认消息就崩溃，消息被再次投递。把消费标识和业务修改放在同一事务中：

~~~text
begin transaction
  insert processed_message(consumer_name, event_id)  // 唯一键
  apply local business change
commit
acknowledge message
~~~

唯一键冲突表示该消费者已处理，确认重复消息即可；若业务修改失败，整个事务回滚，去重记录不能单独提交。consumer_name 用于区分独立业务处理方，同一事件可被发票与通知各处理一次；event_id 在同一次转发重试中保持不变。去重窗口必须覆盖可能的消息重放期限，不能任意一天后清空。

这里仅保护同一数据库内的修改。事务中调用外部支付后本地回滚，并不能撤回支付；需外部幂等键、持久操作状态、结果查证或业务补偿。Kafka 的事务与恰好一次能力有具体覆盖范围，不能扩张为任意数据库、邮件和支付都全局恰好一次。SQS 标准队列则明确要求应用容忍重复。业务效果的“恰好一次”需要精确定义边界，不能只报一个中间件配置名。

#### Scenario：数据库、代理与消费确认跨越哪些事务？

初始 orders、outbox、processed、invoices 四张表为空。订单 o1、事件 e1，invoice 消费者第一次收到 e1：

| 崩溃点 | 可靠存储状态 | 恢复结果 |
| --- | --- | --- |
| 创建订单、Outbox 已 INSERT 但未 COMMIT | 两者都不可见 | 本地事务回滚，不会产生幽灵事件 |
| 两者 COMMIT 后、发消息前 | o1 与 e1/sent=0 存在 | 转发器扫描待发，发送 e1 |
| 代理确认后、outbox.sent=1 前 | broker 可能已有 e1，数据库仍 sent=0 | 再次发布相同 e1（可能重复投递） |
| 消费者插入 processed(invoice,e1) 后、事务未提交 | 业务变更和去重一起回滚 | 重试 e1 应执行实际业务 |
| 消费者 COMMIT 后、broker ack 前 | 发票与 processed 均存在 | 重收 e1，唯一键控制不再开第二张发票 |
| ack 后 | 确认推进或消息删除 | 不依靠此前内存状态继续恢复 |

下面是已在内存 SQLite 3.55.0 / Python 3.12.16 验证的 SQL 机制片段（不是 Kafka/SQS/真实支付实验）：
~~~sql
CREATE TABLE orders(id TEXT PRIMARY KEY);
CREATE TABLE outbox(event_id TEXT PRIMARY KEY, order_id TEXT, sent INTEGER DEFAULT 0);
CREATE TABLE processed(consumer TEXT, event_id TEXT, PRIMARY KEY(consumer,event_id));
CREATE TABLE invoices(order_id TEXT PRIMARY KEY);

BEGIN;
INSERT INTO orders VALUES('o1');
INSERT INTO outbox(event_id,order_id) VALUES('e1','o1');
COMMIT;
-- 消费者使用独立本地事务
BEGIN;
INSERT INTO processed VALUES('invoice','e1') ON CONFLICT DO NOTHING;
-- 应用检查上条 INSERT 影响行数：1 才执行下一条，0 为已处理
INSERT INTO invoices VALUES('o1');
COMMIT;
~~~

初次事务用 Python cursor.rowcount 判断去重 INSERT：未提交时模拟 ROLLBACK，再处理成功后重复调用，实际订单回滚时 orders/outbox 行数均为 0、消费回滚后 invoices 行数 0、最终 invoices 与 processed 各只有 1 行；重复插入 affected rows=0 时跳过业务 INSERT。特定关系数据库的 SQL 方言/唯一键冲突语义不同，例如普通 PostgreSQL INSERT 唯一键错误可能使事务进入失败状态，所以不能笼统说“捕获 DuplicateKeyException 然后在同一事务继续”；应使用合适的无冲突插入或明确回滚/查证。若同 ID 携带已变化的载荷，不能静默视为相同事件，生产契约应防止这种冲突。

#### Kafka offset 和 SQS receiptHandle 不同

Kafka 示例（4.1 Java Consumer API）：Topic orders、Partition 0，G-invoice 当前已提交 offset=40（下一条待读）。poll 得到 e1@40、e2@41。enable.auto.commit=false；业务处理 e1 提交后使用 commitSync(Map.of(tp,new OffsetAndMetadata(41)))，表示下次从 41 恢复。具体：

- 若 e1 已成功，offset 仍为 40，consumer 崩溃，重新分配给同组的新消费者从 40 开始；e1 重复，processed 表去重。
- 若错误地提前 commit offset=42，然后 e2 尚未完成便崩溃，新消费者从 42 开始；e2 可能被跳过，除非另有重放机制补偿。即使 e2 先并行完成，也不能在 e1 未完成时直接提交 42。
- 独立消费组 G-notify 有自己的已提交位置，可以从 40 读取 e1 发送通知；G-invoice 提交不会推进 G-notify。
- Kafka 内部事务能把特定 Kafka 输出与消费 offset 放在同一事务，读端使用合适 isolation.level；不能把本例 SQLite 的 COMMIT 自动纳入该事务。

SQS 标准队列示例：t=0 ReceiveMessage 取到 e1，得到 ReceiptHandle=h1，VisibilityTimeout=30s。t=20 消费未完成，t=30 可见性超时到期后另一个 worker 可能收到同一消息并得到 h2。旧 worker t=35 提交后如果使用 h1 删除，不保证消息消失（必须使用最近接收获得的 handle）。应在处理期间用 ChangeMessageVisibility 在符合条件时延长可见性、检查当前执行权；处理提交后用 DeleteMessage(queueUrl, receiptHandle) 删除。即使可见性未到期，标准队列的至少一次语义也要求容忍重复，且延长可见性不是业务锁；业务唯一键仍防并发重复效果。

因此 Kafka 的 offset 是日志位置（提交不删除日志），SQS 的 receipt handle 是某次接收的凭据（删除针对消息，不是提交整个队列位置）；两者与业务 event_id 完全不同。具体分区协调和云资源配置在其他独立章节，本章用它们解释 API 的交付与结果边界。

### 5.3 乱序、积压、毒消息与最终一致性

假设订单状态事件包含 order_id、event_id、aggregate_version。相同订单按同一键路由到同一 Kafka 分区，有利于保留该分区的顺序，但并行处理、重试主题、多个生产者或迁移都可能改变业务观察顺序，不能省略应用防护。

若事件携带完整状态快照，消费者可在原子条件更新中仅接受更高版本，避免“已取消”被旧“已创建”覆盖；若是余额增量，版本 12 不能简单覆盖缺失的版本 11，应等待补齐、查权威源重建或按契约报错。比较版本与写入必须原子完成，否则并发仍可能让旧值最后落库。跨订单通常不需要全局顺序，强行所有消息一个分区会限制并行度。

队列只能吸收暂时峰值，不能修复长期吞吐不足。教学假设：每秒流入 1000 条、处理 800 条，积压以 200 条/秒增长；持续十分钟约积压 120000 条。峰值后若流入降至 400 条/秒、处理仍为 800，净清理速度 400 条/秒，还要约五分钟。实际还需考虑失败重试、消息大小与分区热点。应监控最老未完成消息年龄和业务完成延迟，不只看队列条数；达到容量或期限边界时限制受理、丢弃仅明确允许丢弃的消息，或扩容处理能力。

毒消息是持续处理失败的消息，例如不支持的版本、缺失必需业务数据。用有限重试与退避区分瞬时故障，超过阈值进入 DLQ（Dead-Letter Queue，死信队列），同时告警并指派处理人；死信不代表业务完成。修复后按原 ID 安全重放，检查去重、顺序和是否已被补偿。要求严格顺序时跳过毒消息会形成语义缺口，可暂停该业务键并隔离其他键，但需权衡可用性。

最终一致性（Eventual Consistency）不是“总有一天会对”：需要在故障恢复且处理机制继续工作的前提下收敛。应约定正常完成时间、超时报警、补偿/对账、永久失败终态，以及前台如何显示处理中。读模型落后时，写后读取可返回权威结果、操作回执，或显式版本水位；不要让用户把暂时未显示误认为操作丢失而重复提交。

#### Snapshot 与 Delta：为什么不能统一“只接收新版本”

| 到达次序 | 快照 consumer 初始 v10=PENDING | 增量 consumer 初始 v10=100 |
| --- | --- | --- |
| v12 | CANCELLED，允许原子更新到 v12 | -20，但 v11 缺失，不能直接推进 |
| v11 | PAID，被 WHERE version < 11 条件拒绝 | +50，应用后变 150/v11 |
| 重放 v12 | 同版本重复，忽略 | 此时才应用 -20，变 130/v12 |

快照策略能跳过旧事件的前提是 v12 本身描述完整目标状态，并且不要求每个中间变更的独立副作用；增量的正确性依赖前序状态，直接忽略缺口会得到 80 而非 130。一个常见原子快照更新是 UPDATE order_view SET state=?, version=? WHERE order_id=? AND version<?，影响行数 0 可能是版本不满足或记录尚不存在，必须区分初始化与旧版本。增量条件应为 version = incoming_version-1，失败后识别是重复还是缺口，再补读。

若需要清理已有的 120000 条积压、流入 400/s 仍在继续，800/s 处理能力恰好需要 300s；将两个消费者增加到四个只有在分区/下游连接/业务键并行度足够时才近似提高处理速度。若 Kafka 只有两个分区，一个组中最多两个消费者同时拥有分区，其余实例可能空闲；用 CPU 扩容不一定有效。已过期报表或无法解析的事件应进可诊断的终态，不能把 offset 前移与业务成功划等号。

### 5.4 异步契约、Schema Registry 与安全

建议消息至少明确事件 ID、业务实体 ID、事件类型、版本、发生时间和载荷。关联 ID 用于连接同一业务过程，因果 ID 指向直接触发该消息的前一操作；它们不替代业务去重 ID。时间戳受时钟偏差影响，不能直接当全局序号。长期流程可能跨多条 Trace，需要保留关联关系，而不是把一个 HTTP 请求无限延长。

AsyncAPI 文档描述应用的 channel（通道）、message（消息）与 send/receive operation（发送/接收操作）等契约；3.x 的组织方式与 2.x 不同，复制旧版 publish/subscribe 示例前要对齐版本。Schema Registry（模式注册服务）保存并检查消息格式的演进兼容性，但具体兼容模式由产品和配置决定，它不是 Kafka 核心协议自动提供的统一业务语义保证。两者可以配合，不能替代交付、顺序、保留期、失败责任和 SLA（Service Level Agreement，对外约定的服务水平及责任）的文字约定。

例如给 OrderCreated 新增可选字段通常比删除必需字段风险低，仍要测试老消息重放给新消费者、新消息给旧消费者；金额单位变更即使结构校验通过也不兼容。消息在日志中可能保存数周，迁移时不能只检查当天在线消费者，还要考虑历史数据、回滚版本和离线订阅方。

Topic/Queue ACL（访问控制表）限制谁能发和读，载荷中的 tenant_id 还需可信来源与消费端约束。广播个人数据会增加副本、保留和删除治理成本；应最小化载荷，必要时只给受权引用并由消费者读取。不要把访问令牌塞入长期保存的事件，重放时它既可能失效，也可能泄露权限。

#### 最小 AsyncAPI 3.0.0 契约例

订单服务是发送方，topic orders.created，收到事件的是独立应用。下面 YAML 描述订单服务可发布的消息类型，payload 的 required 不是 Broker 自动执行的校验：

~~~yaml
asyncapi: '3.0.0'
info:
  title: Order events
  version: '1.0.0'
channels:
  orderCreated:
    address: orders.created
    messages:
      event:
        name: OrderCreated
        contentType: application/json
        payload:
          type: object
          required: [event_id, order_id, aggregate_version, occurred_at]
          properties:
            event_id: {type: string}
            order_id: {type: string}
            aggregate_version: {type: integer, minimum: 1}
            occurred_at: {type: string, format: date-time}
operations:
  publishCreated:
    action: send
    channel:
      $ref: '#/channels/orderCreated'
    messages:
      - $ref: '#/channels/orderCreated/messages/event'
~~~

一条符合核心结构的具体载荷：
~~~json
{"event_id":"e1","order_id":"o1","aggregate_version":1,"occurred_at":"2026-12-01T10:00:00Z"}
~~~
action 从被描述应用视角理解：订单服务 send；发票服务拥有独立契约、相应操作为 receive。channel key orderCreated 是文档内标识，address 才是实际逻辑地址。消息契约还要在实现中约定 partition key/order_id、处理确认、重复 ID、重放窗口与生产者身份。若 v2 增加可选 currency，同时消费者为未知字段使用兼容解析，旧消息仍可消费；若改 aggregate_version 为字符串、删 required 字段或重定义 e1，则需版本迁移而非只修改文档。此示例未连接 broker 或运行 AsyncAPI validator；YAML/引用和载荷结构检查见末尾。

关于版本与 API 核验：[Kafka 4.1 Consumer API](https://kafka.apache.org/41/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)、[SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)、[SQS DeleteMessage](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/API_DeleteMessage.html)、[AsyncAPI 3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)。

## 六、用同一个业务场景比较并组合

### 6.1 先写可验证的选择依据

| 维度 | 应澄清的问题 | 对选择的实际影响 |
|---|---|---|
| 消费者与网络 | 浏览器、移动端、合作方还是内部受控服务？代理支持什么？ | 公网通用工具偏向 HTTP API；内部生成 SDK 可支撑 gRPC；浏览器复杂读图可考虑 GraphQL |
| 同步结果 | 受理即可，还是必须立刻确定是否扣款？ | 长流程适合异步状态机；即时业务条件必须有权威结果 |
| 数据形状 | 表示稳定还是多个 UI 的字段组合快速变化？ | 稳定资源/页面用 REST/BFF 即可；选择自由度足以抵偿治理成本时再选 GraphQL |
| 延迟与吞吐 | 瓶颈是 RTT（Round-Trip Time，网络往返时间）、序列化、SQL 还是排队？ | 先测瓶颈；协议更换不能代替容量治理 |
| 契约与版本 | 谁升级客户端，历史消息保留多久？ | 不受控外部客户端需长期兼容；生成接口与消息也需双向版本测试 |
| Streaming | 实时、单向/双向、断线补读分别需要什么？ | gRPC 流适合受控链路；SSE/订阅与持久日志解决不同部分 |
| 缓存与一致性 | 能否共享，能旧多久，写后读怎么办？ | 公共 GET 易结合 HTTP 缓存；私人聚合需隔离；异步读模型要显式陈旧性 |
| 故障和运维 | 谁重试、谁补偿，团队能否值守代理/消息平台？ | 可靠性能力不足时减少技术栈，避免用新组件增加无人负责的故障面 |

表格是思考入口，最终决策不能只打主观分。先排除不满足硬约束的方案，例如合作方只能调用普通 HTTPS；再比较满足约束的方案在维护、成本和演进上的差别。成本包括计算、网络、平台、生成工具升级、监控、值班和消费者迁移，而不只是单次请求费用。

### 6.2 订单平台的完整推导

教学假设：合作方创建订单，Web 与移动端显示差异很大的订单页面；库存服务由公司控制；开票允许一分钟内完成。团队已有 HTTP 与数据库运维经验，消息平台已有专职团队，尚无 gRPC 平台。

第一步，公开入口用 REST。创建操作携幂等键，校验后提交订单；如果库存确认是订单成立前置条件，就在预算内获取权威预留结果，或把订单明确定义为待确认，不能在消息尚未处理时返回“已保证有货”。

第二步，前端先用 REST BFF 聚合。如果多个前端的字段差异和变更频率持续增加，且团队愿意维护成本分析、字段授权和 Schema 治理，再迁移读聚合到 GraphQL。它仍调用应用服务，不直接穿透各数据库；订单金额等必需字段失败时给明确错误，推荐信息等可选字段失败时可部分降级。

第三步，内部库存调用暂用已有 HTTP。只有实测发现连接/序列化或 Streaming 能力是主要问题，且收益超过生成 SDK、代理、链路与升级成本时，才引入 gRPC。不能为了凑齐“公开 REST、前端 GraphQL、内部 gRPC、领域事件 Kafka”而部署全部技术；该组合可行，但需要每一层有独立理由。

第四步，订单事务通过 Outbox 发出已成立的事实，开票消费者幂等处理，记录开票状态，提供状态查询；一分钟只是业务目标，必须有监控和超时处理，不能靠“异步”自动保证。若开票永久失败，订单与发票关系按业务策略补偿或人工处理，不能静默丢入死信。

此方案把必须即时确认的行为留在权威路径，把容许等待的工作移出请求链。其代价是多种契约与状态都要治理；若团队不能承担，保留较少技术也可能是更好的架构选择。

#### 给选择设置可推翻的数字，而不是给协议打分

以下全是假设的设计演算，不是线上测量。订单读取入口目标 p95=250ms，合作方 REST 创建订单要求明确同步结果；前端网络 RTT=80ms，内部延迟预算 10ms/跳；开票完成目标 60s。现有页面按 2.3 的五请求图：

- 五串行调用仅网络就 400ms，不满足目标，先改变调用图而非序列化。BFF 一次外部往返 + 两波内部各 10ms，理想预算约 100ms，剩余 150ms 给业务处理、排队、编码和波动。若终端只有两种固定布局，BFF 稳定且无开放式查询成本，先实现；若每周多个客户端不断增加不同字段组合，需要反复发布 BFF 端点，并能维护字段授权与成本上限，再试点 GraphQL，仍需证实两个方案在相同输出/权限条件下的测量差异。
- 内部 inventory 请求体和响应仅 200 字节、数据库操作平均 50ms（假设）；即使协议编码与网络开销从 5ms 降为 1ms，理想单次节省仅 4ms。若目标仍有足够余量且只有两种语言，维护独立 gRPC 入口未必值。若需要持续传输且每次轮询返回 1000 个状态变化中的整个快照，流式增量可能显著减少传输，才值得用 gRPC 试验；须设计恢复序号并量化慢消费者。
- 开票 400/s 持续流入，消费者容量 800/s，初始积压 0，故障停消费 30s 后积压约 12000。恢复仍有 400/s 新流入，净消化 400/s，需要 30s 清空；单个消息等待由排队策略决定（若严格 FIFO 且恢复后服务速率稳定，故障期间最老消息约已等待 30s），不能把 60s 清空时刻直接当所有订单的完成延迟。若停 90s，部分订单仅等待恢复就超过 60s；应明确告警、容量上限和用户待处理状态，不能声称异步天然满足 SLO。

当条件从内部受控网络变为合作方公网，原生 gRPC 代理/SDK 可控性可能消失，保留 REST 外部契约并在内部转换更合理；当业务要求开票结果是付款前置条件，不得将其仅移入后台，而要改变业务承诺或留在同步确认路径。架构说明应该记录这些可逆的触发条件。

### 6.3 如何演进与验证，而不是一次换完

迁移从一个可逆读路径开始，先固定原行为契约，再让新实现离线回放或影子读取比较结果、权限与成本。影子流量不能重复执行扣款等写操作，也要计入额外下游负载。用特定消费者或小比例流量灰度，保留回退入口和 Schema 兼容窗口；停止旧接口前确认实际调用与历史重放需求都已迁移。

验收至少包含四类证据：相同语义下的输出与权限测试；兼容性和旧客户端测试；带真实消息大小、并发与慢依赖的负载测试；超时、断线、重复、乱序及消费者崩溃的恢复测试。比较成功率时区分“HTTP/RPC 成功”“消息受理成功”和“业务最终完成”，否则异步系统可能把错误移到后台后看起来成功率更高。

#### 实际迁移判断：怎样发现“兼容性通过但业务变了”

假设旧 REST 返回 o-1、totalMinor=12900、currency=EUR，另一个用户没有访问权限。新 GraphQL BFF 或 gRPC 返回同一订单时，对照固定账号组、已知数据版本与选择集：
| 测试向量 | 预期 | 失败如何处理 |
| --- | --- | --- |
| 有权限账号 A | 金额 12900 最小单位，EUR | 新实现若返回 129（元）且字段仍叫 totalMinor，停止灰度 |
| 别租户账号 B | 不泄露订单或存在性，按已定义的拒绝契约 | 即使延迟更好也不能上线 |
| 买家依赖失败 | 订单金额完整，买家部分结果有错误 | 若非空传播使整个订单消失，需评估契约变化 |
| 写入响应丢失，同 ID 重试 | 仍只一笔订单 | 若产生两个 DB 行，不允许扩灰度 |
| 老消费者读新增字段/旧事件重放 | 旧字段语义不变，能正常恢复 | 不满足时继续保留旧格式，明确版本路径 |

单次只读流量 1000/s，如果影子调用占 10% 且额外触发同样一次查询，旧库会增至约 1100/s（不含新实现 N+1 放大），先测连接池容量；不能把 10% 用户切流误当成影子负载无增加。灰度应比较相同输出、错误语义和权限，而不只对照 HTTP status。外部合作方保留原契约，以明确截止条件和实际消费者调用为迁移依据。

超出本章的独立深入题目：[服务通信选型](../../05-微服务架构/02-服务通信/01-同步REST-gRPC与异步消息的选择.md)、[Gateway、BFF 与负载均衡](../../05-微服务架构/02-服务通信/02-API-Gateway、BFF、服务发现与负载均衡.md)、[Kafka/RabbitMQ 分区与消费者组](../../05-微服务架构/02-服务通信/03-Kafka-RabbitMQ、Topic、Partition与Consumer-Group.md)、[消息失败与死信](../../05-微服务架构/02-服务通信/04-消息顺序、重复消费、丢失处理与死信队列.md)、[事件兼容性](../../05-微服务架构/02-服务通信/05-Schema-Registry、事件版本与兼容性管理.md)、[SQS](../../07-AWS云架构/05-集成与消息服务/01-SQS-Standard-FIFO、可见性超时与死信队列.md)。本章不重复消息平台集群或 SDK 的完整部署。

## 七、从症状定位问题

### 7.1 页面只发一次请求，数据库却被打满

先按 GraphQL operation ID 或 REST 聚合入口定位下游次数与耗时，再查每个 Resolver/聚合步骤的列表长度、批次、缓存命中与连接等待。若是 N+1，用请求级批量化；若查询本身返回十万行，先收紧分页与成本上限。只增加 Web 线程可能把数据库压得更严重。修复验收应比较相同页面负载的 DB 查询数、扫描行、尾延迟及授权结果，而不只看外部请求数。

### 7.2 RPC 频繁超时，写入却偶尔重复

沿操作 ID 查服务器是否已经提交，再核对各层期限和重试次数。若已提交但响应未到，应恢复已记录结果；若服务器未去重，先修业务唯一性与事务边界。延长超时可能减少表面错误，却增加排队与资源占用，不是根治。应同时观测排队、依赖耗时、CPU 与连接池，判断是预算不合理还是系统过载；在真实代理链路检查是否有更短的中间超时。

### 7.3 消息都已接收，用户仍一直看到处理中

分别检查 Outbox 未发送、代理积压、消费者失败、业务数据库提交和读模型推进。按 event_id/业务 ID 找最后可靠检查点；只看生产者 ack 无法判断消费者业务完成。若消费位点持续前进但业务没更新，检查是否提前确认、异常被吞或死信被当成功；若业务已完成但页面没变，检查缓存、投影版本与前端刷新。补救从真实状态恢复并安全重放，不能直接把状态批量改为成功掩盖缺失效果。

### 7.4 把指标与具体请求、状态对齐

假设同一分钟采集到如下教学样本，按每个请求/操作 ID 关联，而非直接相加各指标 p99：

| 观察 | 下一项证据 | 推断/处理 |
| --- | --- | --- |
| GraphQL OrderCards 返回 20 行，DB 发 21 条语句 | orders 1 次、buyer 20 次；loader 未创建或每次立即 dispatch | N+1；请求级 loader，目标一批买家查询，重测 SQL 数和权限；若仍 11 个批次，检查 batch cap/执行波次 |
| GraphQL HTTP 200、errors.path=orders.0.buyer | 查看字段错误、buyer 依赖、非空传播结果 | 不能按 200 判全成功；若 buyer 必需，必须按业务失败统计 |
| gRPC HTTP 200、grpc-status 14，order op-17 已在 DB | 服务提交在 deadline 之前，响应经过代理后断开 | 成果已存在；返回同一 ID 结果，修复代理与期限配置，不新建操作 |
| outbox.sent=0 持续年龄上升，broker 积压未升 | 检查转发器最后成功、发送权限/错误 | 问题在转发边界，不盲目增消费者 |
| broker offset 正常推进，invoices 无 o1 | 查 processed(e1)、异常/死信、提交时机 | 若无去重行且已确认，则提前确认或错误处理；恢复依据原事件，不批量改 SUCCEEDED |
| invoices 有 o1，GET 状态仍为 RUNNING | 对照 job 状态版本/读模型 offset/HTTP Age | 区分漏写终态、读模型落后和缓存陈旧；补写或重建正确状态 |

如果 GraphQL 21 次 SQL 优化为 2 次，但 p95 没下降，也不能立即撤回：检查 SQL 批查询扫描行、索引、锁等待以及根路径占用；如果合并的批量查询访问了更多数据或权限错误，不能仅凭调用次数判断收益。成功必须对应具体用户结果和一致性约束。

## 八、可直接表达的面试回答与深入追问

以下均为面试练习题，不代表任何公司的官方真题。先尝试自己推演，再读完整回答与连续追问。

### 8.1 “这四种方式怎么选？”

完整回答示例：“我先确认消费者、同步结果要求和可接受的数据陈旧性。对跨组织资源接口，我通常从 HTTP API 开始，使用通用鉴权、缓存和契约工具。多个 UI 对复杂关联数据有持续变化的选择需求时，我会考虑 GraphQL，但同时预算 Resolver 成本、字段权限和部分失败。内部受控调用若强类型、多语言生成或 Streaming 的收益足够，可选 gRPC，并统一 Deadline、代理与版本治理。对允许延迟完成的流程，我用异步消息与状态查询解耦，承担重复、顺序、重放和对账责任。我会根据现有平台能力尽量减少技术栈，而不是用协议名称替代业务设计。”

追问：“为什么不所有接口都 GraphQL？”答：“简单稳定资源可以用更低治理成本的 HTTP 接口。GraphQL 的查询自由度会把不受控工作量带到服务器；若没有成本分析、权限和 Schema Owner，减少前端改动可能换来后端容量与安全风险。只有自由度确实有业务价值时才值得。”

追问：“为什么不都异步？”答：“异步把即时失败转为状态机中的等待、重试和终态。需要立刻授权支付或确认库存的业务不能只返回受理成功；若愿意改成待确认，必须连同用户体验、超时、补偿与查询一起设计。”

### 8.2 “gRPC 看起来是方法调用，为什么还要幂等？”

完整回答：“Stub 隐藏了序列化，但没有消除网络的不确定性。服务端提交写入后响应丢失，客户端只知道超时；重试可能再执行一遍。因此我用稳定操作 ID、持久唯一约束和与业务同事务的结果记录识别重复，并提供结果查证。取消 RPC 也不是撤销已提交事务。”

追问：“只给 UNAVAILABLE 配重试够吗？”答：“不够。状态只能描述调用观察，不能证明业务没执行。还要检查操作语义、总预算、重复保护、退避和其他层是否也重试。读取虽无写副作用，也可能因过载重复读取而加重故障，所以同样需要容量和次数限制。”

### 8.3 “怎样证明 GraphQL 或异步真的改善性能？”

完整回答：“先定义相同业务输出与可靠性条件，再测端到端完成延迟、每个入口的下游工作量、CPU/内存/网络和成本。GraphQL 少了几次客户端往返可能改善页面延迟，也可能触发更多 SQL。异步降低受理延迟不等于缩短完成延迟，我会单独测排队时间和最终完成 SLO（Service Level Objective，量化的服务水平目标）。没有这种口径一致的测量，我不会声称换技术就更快。”

追问：“API p99 降了但发票晚了十分钟？”答：“这说明指标只覆盖受理。把订单成立到发票成功的业务时延作为另一项 SLI（Service Level Indicator，服务水平指标），监控积压年龄、失败率和恢复时长，决定扩容、限流或调整业务承诺，不能把后台等待从报表里隐藏。”

### 8.4 机制推演题：HTTP 条件请求与 GraphQL 错误如何区分？

考察点：缓存版本、字段级错误与业务成功，不要只背 200/304。

问题：商品 en 的 ETag 是 r7，客户端已有 body，缓存年龄超过 60s，发 If-None-Match: "p42-r7-en"。源站已变 r8，应发生什么？

答：源站比较所选表示的标签，r7 不匹配 r8，返回 200 + 新 body/ETag。若仍是 r7，则 304，不发送表示主体，已有 body 可结合更新后的元数据复用。若在未过期的 t=30，缓存可直接返回 r7，即使数据库已写到 r8；因此变更商品显示与结算的权威读取必须分开。

追问：如果条件是 PUT 的 If-Match: "a7"，而当前是 "a8" 呢？答：强比较不匹配，按前置条件返回 412；更新应在版本判断与写入的原子控制下不发生。不能把 GET 的 If-None-Match/304 规则照搬给写操作。

再追问：GraphQL 查询两笔订单，前一笔 buyer 失败，orders=[Order!]!, buyer=Buyer!，HTTP=200。data 是什么？答：buyer 不可空，导致第一笔 Order 失效；列表元素不可空，列表失效；列表也不可空，data=null。errors.path 保留实际字段位置。若仅改 buyer=Buyer，前一笔 buyer=null，其余字段仍可返回。HTTP 200 不足以判断业务是否正常。

### 8.5 API 行为题：gRPC 消息和 Deadline

考察点：实际线格式、字段存在性、重试边界。

问题：Order{id:"o1",total_minor:150,currency:"EUR"} 不设置 note，Protobuf 消息体有 12 字节，gRPC 未压缩帧长度是多少？

答：5+12=17 字节，不计 HTTP/2 的帧及头等外层开销；前缀 00 00 00 00 0c，由压缩标志和四字节大端长度组成。显式 note="" 再编码 22 00，Protobuf 长度14、gRPC 前缀变 00 00 00 00 0e；Java hasNote() 由 false 变 true。

追问：HTTP 200 但 grpc-status=5，算成功吗？答：不是。RPC 最终 NOT_FOUND，HTTP 成功承载协议不等于 RPC OK。业务写操作遇到 DEADLINE_EXCEEDED 也无法判断是否提交，必须按 ID 查证。

再追问：maxAttempts=3、剩余 200ms、第一次和第二次各耗时 40ms，初始退避50ms、乘数2，能保证尝试三次吗？答：不能。无抖动时第二次开始于90ms、结束130ms，第三次 nominal 开始于230ms，超预算。maxAttempts 是上限而非保证；若已收到提交 RPC 的 response headers，重试策略还受 committed 边界限制。

### 8.6 故障题：消费确认与业务事务谁先？

考察点：Offset、ReceiptHandle、幂等键并非同一对象。

问题：Kafka 已提交 offset40，消费者完成 e1@40 的 DB COMMIT，但还未执行 commitSync(41) 就退出。接管者会发生什么？

答：正常恢复从已提交位置 40 再取 e1；原事务已一起插入 processed(invoice,e1)，通过唯一键判断无需再次开票，成功确认后推进到 41。若提前提交 42 而 e2@41 尚未完成，重新开始在 42，会跳过 e2。并行提交只能推进连续完成的前缀。

追问：同样任务换成 SQS，30s 可见性超时到期，另一 worker 取得 h2，旧 worker 拿 h1 成功调用 DeleteMessage 就说明不会重收吗？答：不能。旧 handle 不能保证删除；至少一次语义本身仍允许重复。应处理后用本次有效 handle 删除，长任务延长 visibility timeout，并且用业务 event_id 幂等。

再追问：若实际效果是外部支付，processed 表能否保证全局恰好一次？答：不能，支付不参与本地事务；必须将同一个操作 ID 传给支付服务、持久保存操作状态和结果，遇到未知结果查证或按契约补偿，而不能因本地回滚假定支付回滚。

## 九、扫雷自测：答案与推理（均为面试练习）

### 9.1 REST 必然不能 Streaming，gRPC 必然比 REST 快吗？

**答案：都不是。** HTTP API 可用流式响应或 SSE；gRPC 提供明确的流式方法模型，但速度取决于相同业务下的实际瓶颈。用 REST/HTTP/1.1/JSON 与 gRPC/HTTP/2/Protobuf 混为一组比较还同时改变了多个变量，不能把结果归因给单一架构风格。应保持语义、硬件、并发与可靠性条件一致再测。

### 9.2 GraphQL first=100000 通过类型检查，为什么仍要拒绝？

**答案：类型有效不代表资源预算有效。** Int! 只限制输入类型与非空，不限制业务列表规模；大列表与嵌套字段可能放大 SQL、RPC 和内存。先校验 first 上限、估算字段成本和嵌套乘数，再用执行超时和并发限制兜底。只做深度限制抓不到浅而宽的查询。

### 9.3 DataLoader 查询返回顺序与请求键不同，会怎样？

**答案：不重新对齐可能把甲的数据返回给乙。** 批量函数按键索引构建结果，再按原键顺序返回等长数组，缺失项填约定的 null 或错误。权限过滤不能把缺失项直接删除。请求级加载器还需绑定主体与租户，避免共享缓存泄露；性能优化不能改变身份边界。

### 9.4 GraphQL 返回 data 和 errors，监控只看 HTTP 200 可以吗？

**答案：不可以。** 部分字段已失败，业务是否成功取决于该字段对场景是否必需。需观测操作级和字段级错误，客户端处理可空数据；非空错误会向上传播，甚至使整个 data 为 null。HTTP 层成功与 GraphQL 执行成功要分开，具体 HTTP 状态映射按实际传输实现约定。

### 9.5 删除 proto 字段 5，下一版用编号 5 表示新字段安全吗？

**答案：不安全，应保留编号和旧名字。** 老消息携带字段 5，新消费者可能按新含义解释；即使线格式可解码，语义也会损坏。新增字段使用新编号，并测试双向版本组合。经过 ProtoJSON 的接口还要检查 JSON 层兼容，不能仅以二进制能解析作为证明。

### 9.6 客户端 DEADLINE_EXCEEDED 后可以立刻用新 ID 再扣款吗？

**答案：不可以。** 第一次可能已提交，新 ID 会被视为另一笔业务。沿用原操作 ID 查证或幂等重试，遇到结果未知保留可恢复状态。Deadline 限制等待，取消传达停止意图，两者都不等于支付撤销或数据库回滚。

### 9.7 已用 Outbox，还要消费端去重吗？

**答案：要。** Outbox 转发器可能在代理接收后、标记已发前崩溃而重发；消费者也可能提交数据库后、确认消息前崩溃而重收。去重标识与本地业务修改需同事务，提交后再确认。外部副作用不在这个事务内，仍要外部幂等和结果查证，不能声称全局恰好一次。

### 9.8 同一订单按相同键发送 Kafka，就能忽略版本吗？

**答案：不能。** 它有助于同分区有序，但消费端并行、失败转移路径和重放仍需审视。快照可按版本原子拒绝旧值；增量遇到缺口不能直接跳过，须补齐或重建。跨连接、跨分区和跨业务实体的全局顺序并未自动获得。

### 9.9 队列十分钟积压 120000 条，处理速率 800 条/秒，何时清完？

**答案：还取决于新流入。** 若流入 400 条/秒，净消化 400，需约 300 秒；若流入仍为 1000，积压继续增加；若停止流入，理想情况下约 150 秒。还需计入重试、热点和暂停。单报消费者吞吐，无法推导用户等待时间与恢复承诺。

### 9.10 已有公开 REST，是否应立即加 GraphQL、gRPC 和 Kafka？

**答案：不应只为统一技术蓝图而增加。** 先定位字段变化、内部瓶颈和长流程需求，再逐一判断新增能力是否超过治理成本。可以只加异步报表，也可以保持内部 HTTP；架构一致性应体现在安全、契约、可观测与恢复原则，而不是所有团队强用同一协议或凑齐所有组件。

## 十、面试前速记与验证边界

- 先分清交互时序、业务语义和传输机制，再谈产品。
- REST：资源与统一 HTTP 语义；缓存要声明且隔离身份；复杂读可用 fields、批量或 BFF。
- GraphQL：选择集不等于低成本；Resolver 守领域与权限；批量加载需顺序对齐与请求隔离；非空影响失败传播。
- gRPC：IDL、生成 Stub 与四种流；字段编号不可复用；Deadline/取消不回滚业务；浏览器与代理能力单独验证。
- 异步：受理不等于完成；Outbox、消费幂等、版本/顺序、死信与对账各解决不同问题。
- 一切选型都要回答：谁拥有契约、谁承受失败、谁值守、怎样演进和怎样证明收益。

### 实验与验证范围

以下是本次 V2 整改实际在隔离环境运行的最小实验；不是声称集成测试或线上性能达标。

| 单元 | 实际执行的验证 | 限制 |
| --- | --- | --- |
| REST | Python 3.12.16 本地 HTTPServer/HTTPConnection；en 首次、同标签、不同语言、源站更新；断言状态 200/304/200/200，304 空主体、新价格 13900 | 未实现全条件请求算法、真实共享缓存或身份隔离测试 |
| GraphQL 批加载 | Python 3.12.16 对齐无序两行、多键/缺失项，断言 [Bo,Ann,Bo,null]；唯一键按容量 1/2/100 分成 3/2/1 批；成本 120 算术断言 | 只验证算法，不是 Java DataLoader、GraphQL schema validation 或执行器试验；类型校验、非空、订阅按 2021 规范推演 |
| gRPC | Python 3.12.16 正整数 Varint、UTF-8 长度编码与 5 字节前缀；断言 12 字节、22 00、0c 长度 | 未安装 protoc、Protobuf/gRPC runtime、Java 编译测试未执行；真实连接、TLS、流控、重试与浏览器代理待测试 |
| 异步 | Python 3.12.16 / SQLite 3.55.0 内存数据库，订单/Outbox 同事务回滚、消费事务回滚、重复事件不再 INSERT；最终一张发票与一条 processed 记录 | 模拟崩溃位置的本地事务回滚，不是杀进程/真实 Kafka/SQS、网络故障或外部支付实验 |
| AsyncAPI | PyYAML 6.0.3 解析 YAML，检查 channel/message 引用及样例必需字段、aggregate_version≥1 | 不是完整规范校验器，也没有生成 SDK 或访问 Broker |

本章 Java 与协议片段需按锁定版本集成验证，所有负载、时延和业务数字均为条件推演，不是 benchmark。进一步工程验收见第 6 节。对于生产系统，必须另测试多租户访问、Schema 演进、实际代理及数据库/消息平台故障。

## 十一、一手来源与适用范围

来源用于核验，可选阅读；理解与答题所需的机制和边界已在正文解释。

- [RFC 9110：HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)、[RFC 9111：HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)：资源交互所用 HTTP 语义与缓存规则，不把 REST 风格等同于单一传输版本。
- [GraphQL October 2021 规范](https://spec.graphql.org/October2021/)：类型、验证、执行、非空错误传播与 Mutation 顺序；本文不把特定 HTTP/订阅传输实现当核心规范。
- [GraphQL Security](https://graphql.org/learn/security/)：查询需求控制、深度/宽度/成本与受信操作；[DataLoader 官方仓库](https://github.com/graphql/dataloader)：批量结果对齐与请求内缓存。通用治理指南，具体 Java/JS 集成行为以所用库版本为准。
- [gRPC Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)、[Java Basics](https://grpc.io/docs/languages/java/basics/)、[Deadlines](https://grpc.io/docs/guides/deadlines/)、[Retry](https://grpc.io/docs/guides/retry/)：调用形态、期限传播与重试；[gRPC-Web 官方仓库](https://github.com/grpc/grpc-web)：浏览器适配及当前支持范围。库和代理升级需复核。
- [Protobuf proto3 Guide](https://protobuf.dev/programming-guides/proto3/)：编号、保留字段、存在性与演进；[ProtoJSON](https://protobuf.dev/programming-guides/json/)：JSON 映射与兼容边界，不能与二进制规则混用。
- [Apache Kafka 4.1 Design](https://kafka.apache.org/41/design/design/)：分区日志、交付与事务语义范围；[SQS 标准队列至少一次投递](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)：应用需容忍重复。二者不可互相套用保证。
- [AsyncAPI 3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)：应用、通道、消息和操作描述；不把规范文档视为代理交付保证。
