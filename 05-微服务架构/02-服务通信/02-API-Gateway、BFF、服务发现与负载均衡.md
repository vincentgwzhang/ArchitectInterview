# 02. API Gateway、BFF、服务发现与负载均衡

> 本章目标：能从一条请求的地址解析、连接、路由、身份验证、聚合和实例选择，解释每个组件实际改变了什么；能用端点状态和连接推演扩容不均、滚动发布失败、限流失效，并选择合理的入口与内部通信拓扑。本文订单、地址、容量、时延和配置均为教学假设。

## 1. 从一次请求理解四种职责

假设用户 U7（租户 T1）在手机读取订单 O42。系统有公网域名 api.example.test、两台移动 BFF、三台订单实例和两个物流实例。

~~~text
手机
  | DNS 解析 api.example.test → 公网入口地址
  | TCP + TLS + GET /mobile/orders/O42
  v
入口 LB（选择 Gateway 实例 G1/G2）
  |
  Gateway：验证令牌、匹配路由、请求/速率限制、公共日志
  |
  | 目的服务 mobile-bff（Discovery 提供可达地址；LB 选 B1）
  v
  Mobile BFF：并行查询、适配页面、标识部分结果
  |                |
  | orders          | shipment
  | discovery+LB    | discovery+LB
  v                v
  Order O2         Shipment S1
  检查资源权限      检查是否允许访问 O42 的物流
  查询订单          返回物流状态
~~~

| 职责 | 核心输入与输出 | 谁承担正确性 |
| --- | --- | --- |
| API Gateway（API 网关） | Host/路径/方法、凭证、策略版本 → 目标服务、转发或拒绝 | 通用准入、公共路由和策略，不决定订单状态 |
| Backend for Frontend（BFF） | 页面请求 → 多个内部调用 → 客户端契约 | 页面需要哪些字段、部分失败如何显示 |
| Service Discovery（服务发现） | 逻辑名 orders → 实例/地址或稳定入口 | 动态注册、端点状态的传播 |
| Load Balancing（负载均衡） | 可用候选、连接或请求、权重等 → 目标实例 | 调度、故障摘除、容量分布 |
| 领域服务 | 业务请求与可信用户 → 查询/状态变更 | 数据所有权、资源权限、不变量 |

某一个反向代理可以同时负责路由、发现与均衡；Gateway 也可直接调用领域服务。四者是职责，不是必须部署的四套产品。

**选型的起点：** 如果只有一个 Spring Boot 单体、一个 Web 前端，服务内部本地方法调用已经能聚合页面，额外独立 BFF 与注册中心可能只增加维护和网络成本。若外部客户端多、服务独立部署且实例动态变化，公共入口和发现机制的收益上升。内部服务调用通常走内部稳定地址/代理，不要无条件全部绕公网 Gateway（额外网络跳、中央故障点）；服务间认证和授权不会因此省略。服务网格（Service Mesh）侧重服务间数据面策略、mTLS、观测等，不是业务编排器，不等同外部 API Gateway；具体方案见 [Service Mesh](../05-服务治理与可观测性/03-Service-Mesh、Sidecar与零信任通信.md)。

## 2. Gateway：路由、TLS、身份与保护

### 2.1 从 DNS 到路由表：地址、连接与逻辑目的地不是一回事

客户访问 HTTPS 时，先取得入口地址，再建连。TLS 握手中服务器用证书证明受信身份，客户端验证证书链、域名和有效期；典型 HTTPS 在握手中使用 SNI（Server Name Indication）提示服务器选择证书，ALPN 协商 HTTP/1.1 或 HTTP/2 等。完成握手后 Gateway 才能读取 HTTP Host（HTTP/2 常用 :authority）、路径、方法等进行 L7 路由。若仅 TCP/TLS pass-through，不解密就不能按加密 HTTP 路径匹配；可用信息与实现有关。

Gateway 终止客户端 TLS 后，通过另一条连接请求 BFF：

- Client → Gateway 使用 TLS、Gateway → BFF 明文：第二跳不受第一跳加密保护，内部监听者可见凭证/数据。
- Gateway → BFF 再用 TLS：分别建立安全会话，正确验证 BFF 证书及服务名；mTLS（Mutual TLS）还验证客户端工作负载身份。并非将原客户端 TLS 隧道延伸到服务。
- 每一跳均 TLS 不能证明末端用户可读 O42。TLS 解决通信保密、完整性和对端身份；资源授权仍需第 2.3 节。
- 证书轮换时，先允许新的可信 CA/证书链，再切换叶子证书，验证新旧实例并行连接；若客户端信任不包含新 CA，则新握手失败，已有连接可能仍在工作。不能仅测一次健康连接证明轮换成功。

路由表是受控的匹配规则，而不是把请求 URL 直接拼成上游地址。例：路由范围 /mobile/orders/、/v1/orders/，管理入口只在内部。以下是 NGINX HTTP 反向代理的教学片段，假定处于已有的 HTTPS server 块、上游 mobile_bff/orders_v1 已定义。这里只演示路由重写，未配置实际 TLS/认证，未运行 NGINX。

~~~nginx
location = /mobile/orders/admin { return 403; }
location ^~ /mobile/orders/admin/ { return 403; }
location ^~ /mobile/orders/ {
    proxy_pass http://mobile_bff/orders/;
}
location ^~ /v1/orders/ {
    proxy_pass http://orders_v1/orders/;
}
location / { return 404; }
~~~

| 外部路径 | 匹配 | 上游看到的路径或结果 |
| --- | --- | --- |
| /mobile/orders/O42?view=short | /mobile/orders/ | mobile_bff 的 /orders/O42?view=short |
| /mobile/orders/admin | 完全匹配 | 403，不转发 |
| /mobile/orders/admin/users | 更长前缀 | 403，不转发 |
| /mobile/ordersXYZ | 无以上前缀 | 404 |
| /v1/orders/O42 | /v1/orders/ | orders_v1 的 /orders/O42 |

NGINX 普通 prefix 中选择最长匹配项，正则还可能参与；等号完全匹配优先结束，最长 prefix 若带 ^~ 则不再查正则等匹配。带 URI 部分的 proxy_pass 在这里将匹配到的规范化路径前缀替换为 /orders/。去掉 proxy_pass 的 URI 部分，正常原始请求将保留 /mobile/orders/O42 路径，若上游只实现 /orders/O42，会得到 404。不同网关对匹配、大小写、编码路径等语义不同；必须用实际控制器回归验证，尤其是百分号编码、重复斜杠、代理和服务路径规范化不一致。路径路由拒绝不是全部授权，域服务仍保护管理动作。若请求含 ?upstream=...，不允许任意转发至该值；从固定允许列表选择逻辑服务，避免 SSRF（Server-Side Request Forgery，借服务访问未经允许的网络目标）。

版本是 API 契约，如 /v1/orders/ 与 /v2/orders/ 可路由到不同服务版本；路径版本不等于网关自身配置版本或镜像版本。滚动迁移前保留兼容窗口，按 API 版本、低基数客户类型和实际调用量观察旧接口，而不是直接改默认规则将旧客户端切至破坏性新契约。简单字段映射可以在适配层做，不要让网关脚本长期负责完整领域模型转换。

### 2.2 限流：理解令牌状态、突发与副本边界

认证之前可以做连接/IP 粗保护和头部大小控制；验证身份后才能按可信租户与 API 做精确准入。令牌桶（Token Bucket）以速率 r 补充令牌，上限 C，请求消耗成本 w；每次请求前按距上次更新时间 Δt 计算 N=min(C,N+rΔt)，若 N≥w 就扣除 w，否则拒绝/按明确策略有限等待。状态需要原子更新，时间用单调时钟或由集中实现定义。

教学例：C=4、r=2/s、每次 w=1，初始满，t=0 并发 6 个请求在理想原子序列中处理：

| t | 操作 | 可用令牌前→后 | 结果 |
| --- | --- | --- | --- |
| 0 | 6 请求 | 4→0 | 4 个通过、2 个拒绝 |
| 0.25s | 1 请求 | 0.5→0.5 | 无完整令牌，拒绝 |
| 0.5s | 1 请求 | 1→0 | 通过 |
| 1s | 1 请求 | 1→0 | 通过 |
| 4s | 5 请求 | 4→0 | 4 通过、1 拒绝，前段未用完的补充不会无限积累 |

改变 r 或 C 产生不同效果：C 控制峰值突发，r 控制长时间平均准入。限流不等于并发上限，慢请求可能把资源耗尽，即便请求数符合限流。若一个请求可导出大量数据，用成本权重、请求体/响应体上限和并发上限分别约束。429 Too Many Requests 可表达限额（可带 Retry-After），503 可表达服务暂时过载；客户端也须按剩余预算和幂等安全处理。

三个 Gateway 独立配置 r=100/s、C=50：所有桶满时同时可接纳 150 个突发，稳态可能共 300/s，而不是全局 100/s。即使各副本分别设 33、33、34/s，也可能出现 G1 有需求却拒绝、G2/G3 有空闲额度，且扩容必须重新分配。全局集中计数器需让读取/补充/扣减是一个原子操作；例如两个 G 同时看到最后 1 个令牌，若各自读再写 0，都会放行。集中协调增加依赖与延迟；可租赁本地额度减少热路径网络调用，但过期、租约重复发放和失效处理决定实际误差。

限流依赖故障要分流：登录、支付等高风险接口不能无限放行（可拒绝或使用严格已分配额度），非敏感读可以使用保守有界本地额度提高可用性。资金每日额度不是 Gateway QPS 限流，必须由领域服务在交易原子提交中维护。NGINX limit_req 是漏桶（leaky bucket）实现之一，并非上面的通用令牌桶；具体 rate、burst、nodelay/延迟以及状态码配置按产品确认，不可混用公式。更多限流/过载/背压机制见 [Rate Limiting、Load Shedding 与 Backpressure](../04-弹性与稳定性/02-Rate-Limiting、Load-Shedding与Backpressure.md)。

### 2.3 身份传播：认证通过并不等于授权通过

在虚构 API 里，JWT Access Token（签名的身份/权限声明）来自预先信任的发行者 https://id.example.test，约定 aud=orders-api，sub=U7，tenant=T1，scope=read:orders，exp 为截止时刻。网关不是简单解码 Base64 就完成验证。验证签名、允许的算法、可信发行者及其密钥、预期 audience、有效时间/nbf（如适用）、token 类型后才信任声明；JWT 不是天然加密，不能放任意敏感数据进去。JWKS（JSON Web Key Set）是公钥集，缓存、未知 kid、安全轮换与不可达的处理需有边界；不能以令牌中未经信任的 URL 任意取键。

订单 O42 属 T1/U7，O43 属 T2/U9。即使 token 本身有效也只允许契约中的资源操作：

| 请求 | 网关准入 | 领域服务 |
| --- | --- | --- |
| GET O42，正确 token | 通过 | 校验属主/租户，200 |
| GET O43，同一 token | 可能通过公共 scope 检查 | 403 或按隐藏资源约定 404 |
| GET O43，外部伪造 X-Tenant:T2 | 删除/覆盖该不可信头；不能当可信身份 | 仍按 T1 权限拒绝 |
| aud=analytics-api 或过期/签名不合法 | 拒绝，通常 401 | 无调用 |
| POST 取消 O42，只具 read:orders | 403 或服务拒绝 | 即使有写 scope，也必须检查可取消状态 |

传播方案可选择原 token（服务能正确验证 issuer/audience、授权范围）或由受信服务按协议换取面向下游的短期内部 token，保留用户委托身份。不要把只面向 Gateway 的 token 当成适用于所有服务；也不要用 BFF 的高权限服务凭证把所有用户提升为管理员（confused deputy）。若使用内部头，只有经过身份认证的可信代理能发出，限制内部直连并验证完整性/信任边界；下游不能仅因 IP 属于内网而信任 X-User。mTLS 证明工作负载身份，服务仍检查最终用户或服务自身执行任务的明确权限。内部请求与原请求 trace 关联，不把认证 token 写日志。权限变更和撤销需定义短期 token/授权缓存过期与高风险操作在线检查等策略。

CORS（Cross-Origin Resource Sharing）由浏览器实施跨源脚本访问限制，浏览器可能先发 OPTIONS preflight；它不阻止 curl/服务端直接调用 API，也不是身份/CSRF 防护替代。只允许实际需要的 origin、方法和头；有凭证的跨源响应不能配任意 origin。WAF（Web Application Firewall）可拦截部分恶意模式/异常流量，但不能理解 O43 属谁；误报要记录命中规则、只对必要范围临时放行并可回退。

### 2.4 Gateway 的资源保护与中央单体反模式

假设允许正文最大 1 MiB、解压后最大 4 MiB，单连接头上限和并发请求另设控制。若 Content-Length 超限可提前拒绝；chunked/未知长度请求要边读边计数，压缩内容另限制实际解压量，避免先全部缓冲才返回 413。网关本身可能存内存/临时盘或向上游流式传输，必须协调上下游大小和超时，日志禁止完整敏感正文。异常 payload 或超长流应在进入领域服务前受到限制。

记录 route_id/config_version、状态、总耗时、上游耗时、拒绝原因、trace ID，并用低基数标签聚合，用户/订单 ID 仅在受控日志或 trace 中关联。Gateway 的共享配置应集中处理共性策略；如果所有订单取消、促销算价、支付补偿都变成网关脚本，订单服务的状态与脚本不一致，改一个促销可能发布影响全入口，故障域扩大。将这些业务放在应用服务/明确工作流中，由领域服务负责事实。Gateway 不因为看过一次旧响应便批准写入。

## 3. BFF：聚合是一个有边界的 API，而不是第二套领域服务

### 3.1 页面为何适合 BFF

手机要订单摘要、物流最新状态；桌面还要所有明细和付款历史。领域 API 按订单、物流、支付资源组织，BFF 将其适配成不同页面契约，而不让订单服务为每个屏幕承诺显示逻辑。

假设手机到公共入口 RTT（Round Trip Time，双向往返耗时）约 80ms，内网 RPC 耗时分别为订单 40ms、物流 90ms、库存展示 50ms。此处忽略传输体积、连接握手和排队；三个查询使用同一个已知、已授权订单 ID（且各服务自身验证资源权限），可并行。客户端串行发三个请求约 3×80+40+90+50=420ms；BFF 并行聚合、增加适配开销 15ms 时约 80+max(40,90,50)+15=185ms。若客户端自己并行发送并复用连接，改善幅度变小；若物流查询必须先取得订单的 shipment_id，则物流依赖订单，关键路径变成 40+90，不能盲并行。BFF 还可能减少移动端数据体积，但自身 CPU/内存、维护和发布成本会增加。

具体输出（教学字段）：

~~~json
{"id":"O42","state":"PAID","itemsCount":2,
 "shipment":{"status":"IN_TRANSIT"},"displayStock":4}
~~~

若订单 404 是必要依赖失败，页面接口返回明确业务未找到，不构造不存在的订单。如果物流超过分配时限且页面允许缺少此项，返回部分信息：

~~~json
{"id":"O42","state":"PAID","itemsCount":2,
 "shipment":null,"shipmentAvailability":"UNAVAILABLE","displayStock":4}
~~~

没有物流记录（NONE）与物流服务不可用（UNAVAILABLE）是不同事实；不能把 403、超时、一律映射成空列表。若物流资源不允许读取，在授权策略下省略/标识受限或拒绝页面，不通过默认值泄露存在性；必要订单权限拒绝时整体拒绝。将这些情况写入公开契约，包括字段 nullability、错误码、分页和缺省规则。取消、付款授权、价格、库存最终授权都由权威服务执行；BFF 可转发命令和展示结果，不从缓存判断“可以取消”就直接改库。

### 3.2 聚合带来的并发与尾延迟

假设页面 100 QPS，每页调用订单、物流、展示库存各一次：后端总输入 300 QPS，每个依赖 100 QPS，不算重试。若物流变慢至 1s 且无约束，稳态维持 100 QPS 完成需约 100 个在途物流请求；BFF 物流并发限制 20，则持续每个占 1s 时只可完成约 20/s，不能蓄积无限等待。

本例入站总预算 400ms，网关已用 50ms，BFF 预留汇总和返回 50ms，于 t=50 同时启动订单（最多 250ms）、物流（最多 150ms）、展示库存（最多 100ms）。若订单 40ms 成功、物流超时、库存 50ms 成功，t=200 时可汇合并返回部分响应，剩余预算用于序列化和返回。追问：如果订单超时而其它都成功？订单为必要依赖，不得返回伪订单；结束本次流程，并按协议取消无用调用（取消不自动回滚已提交的写）。若返回时仍让后台无限执行，调用方已离开但工作还占资源。设置总 deadline、每依赖并发/队列上限、响应大小，按必要/可选判断重试及降级。纯读与有副作用命令不应使用同一聚合策略；更多同步/异步与未知结果机制见 [上一节](01-同步REST-gRPC与异步消息的选择.md)。

缓存例：T1/U7 GET /mobile/orders/O42 与 T2/U9 相同 URL，若仅 URL 作 key，第一个用户的私有响应会泄露。私有页面默认不使用共享缓存；若业务允许缓存，用可信租户、主体/授权版本、路径、查询参数、语言等必要维度分隔并设置 TTL/失效机制，授权仍需校验。展示库存允许 5s 陈旧不代表下单授权也可使用 5s 旧值。

### 3.3 什么时候拆独立 BFF

共享适配层适合 Web/Mobile 字段重用度高、同一团队和发布节奏；独立 BFF 适合不同客户端网络约束、契约/团队/发布节奏明显分化。不要每个客户端版本部署一个 BFF；版本兼容可以在同一边界管理。若读聚合需直接读多个领域数据库，表模式变化会破坏契约、绕过授权并耦合发布；可以建立明确授权、允许陈旧的独立只读投影（按事件更新），需拥有其生命周期和失败语义。这仍不允许 BFF 直接在领域表写入。架构决策以端到端延迟、调用量、部分失败要求、团队成本衡量。

## 4. 服务发现：逻辑名、实例、端点状态和客户端缓存

### 4.1 控制面为什么不等于请求数据面

实例动态变化：初始 orders 有 A=10.2.0.11:8080、B=10.2.0.12:8080，扩容 C=10.2.0.13:8080；消费者不应该把固定 Pod IP 写进订单代码。Registry（注册表）维护逻辑名到实例地址、端口、健康、版本、区域等映射。发现客户端通过查询/polling、watch/订阅、DNS 解析等获取列表，负载均衡从候选里选目标。某些注册体系用心跳/续租清除失联实例；Kubernetes Service 主要依据 API 对象、控制器和 Pod 状态，不要求应用按某个通用注册协议主动发心跳。

| 模式 | 请求链 | 控制面故障时 | 主要代价 |
| --- | --- | --- | --- |
| Client-side discovery/LB | 调用端获取 A/B/C，自选 B，直接调用 | 可能使用有期限的已知列表；新端点、撤销不即时生效 | 每种客户端库需实现发现、刷新、选择、连接更新及安全 |
| Server-side discovery/LB | 调用端只访问稳定入口，代理/数据面选择 B | 代理可能保有最后有效配置；陈旧列表也会连错 | 额外数据面依赖、策略和容量集中，客户端简单 |
| DNS + 直接客户端选择 | 域名解析得到地址集合，客户端按实现选择 | 缓存到期前仍可能有旧地址；解析失败需要策略 | DNS 本身不跟踪每个活跃 RPC、业务健康与排空 |

控制面（Control Plane）负责生成并传播目标/路由状态；数据面（Data Plane）负责实际连接和转发。实例从 Ready 到 NotReady 的变化顺序可能为 kubelet→API Server→EndpointSlice controller→API→代理 watch→本地数据面。任一阶段有延迟。数据面保留最近有效配置可在控制面短暂故障时继续工作，但必须限制安全策略、端点及证书的陈旧窗口。实例已被删除或地址重用给另一个工作负载时，陈旧地址不仅可能失败，也可能连接错误服务；仍要验证对端身份/服务名，不能把 IP 当授权证书。注册发现不可用时不要无限信任最后列表，也不要因为控制面不可用就主动关闭所有正常数据面连接。

### 4.2 Kubernetes Service 的对象模型和实际命令

以下为 selector Service 的精简静态配置（API v1；假定在 namespace shop 已有带 app=orders 标签的 Pod，在 8080 端口监听）。不在真实集群 apply：

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: orders
  namespace: shop
spec:
  type: ClusterIP
  selector:
    app: orders
  ports:
    - name: http
      port: 80
      targetPort: 8080
      protocol: TCP
~~~

Pod 是运行实例的资源；Service 是稳定逻辑入口（本例由集群分配 ClusterIP 10.96.5.20）；EndpointSlice（discovery.k8s.io/v1）是后端端点集合资源，可包含 IP、端口、node/zone、targetRef 和 conditions，并通过 kubernetes.io/service-name 标签关联 Service。

~~~text
orders.shop.svc.cluster.local:80
       DNS → 10.96.5.20 (Service ClusterIP)
       节点 Service 数据面
       ├── A 10.2.0.11:8080 ready
       ├── B 10.2.0.12:8080 ready
       └── C 10.2.0.13:8080 not ready
~~~

port 是客户端访问 Service 的端口；targetPort 是 Pod 接收请求的端口（也可引用 Pod 命名端口）。如果写错 targetPort=9090，DNS 和 Service 资源仍正常，端点可能存在，但 TCP 连接到错误端口失败。selector 是匹配标签，不是匹配 Pod 名；若错误设 app=order，没有匹配端点，服务名成功解析也不能使请求成功。

典型 kube-proxy 或替代数据面实现为 Service 地址创建转发规则（例如基于内核 NAT/连接状态或其他 eBPF 类机制），传统 L4 选择通常在新连接/流建立时完成，同一条 TCP 连接的数据必须持续到同一后端，以维持连接状态。Kubernetes API 不承诺特定均衡序列；代理模式、拓扑偏好、流量策略、实现和版本会影响选择。ClusterIP 不是一台固定服务器在监听 HTTP；不能假定它理解 JSON、URL 或每个 HTTP/2 stream。

将上面的 Service 复制为 orders-headless，设置 clusterIP: None（字符串 None，不是省略字段），其余 selector/端口配置相同。对于该 selector Service 的典型 DNS：

| 模式 | A/AAAA 记录（假定 IPv4、A/B 就绪） | 谁选 Pod |
| --- | --- | --- |
| orders.shop.svc.cluster.local | 10.96.5.20 | Service 数据面 |
| orders-headless.shop.svc.cluster.local | 10.2.0.11、10.2.0.12 | 客户端/自己的代理，需要使用返回的集合 |

Headless 没有普通 Service 虚拟 IP 和相应内建 VIP 转发。C 就绪且传播完成后，正常 Service 的 DNS 仍可为原 ClusterIP；Headless 可新增 C 的 A 记录。命名端口还可有 SRV 记录表达端口/目标；普通客户端若直接用 Headless 的 IP，必须使用合适的目标端口（本例 8080，或按 SRV 信息/约定），不能把 Service port=80 当作每个 Pod 都监听的端口。K8s 还支持 publishNotReadyAddresses 等特定行为（例如对等节点初始化发现）；不要把该设置提供的未就绪地址直接作为普通业务健康承诺。

在已有测试 namespace 与有权限的终端，可用以下只读命令确认映射（本次未连接集群，未执行）：

~~~bash
kubectl -n shop get svc orders -o yaml
kubectl -n shop get pods -l app=orders -o wide
kubectl -n shop get endpointslices \
  -l kubernetes.io/service-name=orders -o yaml
# 在具备 dig 的测试 Pod/集群内 DNS 环境中
dig +short orders.shop.svc.cluster.local
dig +short orders-headless.shop.svc.cluster.local
~~~

cluster.local 是本例集群域，不是所有集群的固定后缀；Pod 所在 namespace 还影响短名称搜索。先确认 Service/selector、Pod IP/监听端口、EndpointSlice 状态，再检查 DNS。DNS 查询不能直接证明 TCP、TLS、应用路径或授权正确。

### 4.3 健康状态如何改变路由资格

三种应用探针（Probe）不要互换。例：启动需加载配置和连接必要资源 35s；/live 只检测进程自身能否工作，/ready 表示当前是否可服务主要业务，/startup 表示启动过程已完成。片段位于 Pod spec.containers 的对应 container 下，应用须实际实现这些路径，示例仅静态检查：

~~~yaml
startupProbe:
  httpGet: {path: /startup, port: 8080}
  periodSeconds: 5
  failureThreshold: 12
  timeoutSeconds: 1
readinessProbe:
  httpGet: {path: /ready, port: 8080}
  periodSeconds: 5
  failureThreshold: 2
  successThreshold: 1
  timeoutSeconds: 1
livenessProbe:
  httpGet: {path: /live, port: 8080}
  periodSeconds: 10
  failureThreshold: 3
  timeoutSeconds: 1
~~~

Startup 在成功之前阻止 liveness/readiness 探测执行；在本例约有 60s 设计窗口（12×5，非精确计时承诺；首次探测、超时、调度会影响）。若 35s 才启动完成，可避免启动时 liveness 反复重启，成功后正常评估 ready/live。startup/liveness 连续失败达到阈值时 kubelet 会触发容器终止，后续重启依 restartPolicy 等决定；readiness 失败主要把 Pod 标记不就绪，不等同重启。HTTP 探针按 HTTP 成功范围判断（Kubernetes HTTP 探针 200–399 视为成功），但应用需要让状态码实际反映契约。

已运行 A 在 t=0 正常，数据库于 t=1 短暂不可用。假设 readiness 每5s 的评估在 t=5、10 均失败，忽略探测执行时间，A 在第2次失败后不就绪，随后端点和代理才更新。若数据库 t=7 恢复，第二次 t=10 成功，则两次失败未连续达到阈值，A 可能未摘除。若把短暂共享 DB 故障写进 liveness 并触发所有 Pod 重启，会造成连接集中重建、冷缓存，DB 恢复更难。判断是否应该摘流的关键是业务承诺：订单服务 DB 不可用不能承诺写成功，非关键监控依赖失败却没必要导致全体摘流；必要时对接口使用隔离和明确降级。探针须轻量有超时、阈值和恢复条件。

EndpointSlice 三个条件的基础推演（均为满足普通 Service、未配置 publishNotReadyAddresses 的典型 Pod 情况）：

| Pod 阶段 | ready | serving | terminating | 常见选择策略 |
| --- | --- | --- | --- | --- |
| 启动还未就绪 | false | false | false | 不作为正常目标 |
| 已就绪 | true | true | false | 可承接 |
| 被删除，仍能提供响应 | false | true | true | 一般不选新请求；某些实现/无非终止候选时可选 serving+terminating |
| 被删除，已停止服务 | false | false | true | 不承接 |

serving/terminating 条件自 K8s v1.26 稳定。ready 通常表示 serving 且未 terminating；publishNotReadyAddresses 会改变 ready 表达。不同 Service proxy、外部 LB 或 mesh 使用状态的方式可能不同；无正常端点时按本例策略拒绝新请求（例如 Gateway 503），不保证所有产品都如此。主动健康检查（探针、代理发测试请求）与被动健康检查（实际连接/响应失败计数）也不同：kubelet 认为 Ready 不代表代理所有请求一定成功，后者可能依据实际错误暂时隔离某地址。健康判定、故障摘除和恢复均要观察，不能把 HTTP 200 /healthz 等同业务授权或容量足够。

### 4.4 DNS TTL、缓存和连接池是三条不同时间线

假设 Headless DNS t=0 返回 A/B，客户端按 30s TTL 缓存；立即与 A 建立一条可长时间复用的连接。t=10 C 加入，控制面 t=12 已发布 A/B/C，t=30 客户端重新解析得到三地址。此时旧连接 A 仍可被复用；没有新连接/新 stream 调度就仍可能不访问 C。降低 TTL 到 5s 只改变遵循该 TTL 的解析缓存刷新时间（客户端 JVM、库、resolver 可能还有独立缓存设置），不会终止既有连接。

若 A 在 t=15 被移除，DNS 还含 A；请求可在旧连接遇到 reset/timeout，也可能在排空阶段正常完成。连接失败后应更新候选或重新解析，设置总预算及最大陈旧时间；不能无限重试失效地址。普通 ClusterIP 场景 DNS 甚至从未改变，端点更新在 Service 数据面。排查需分开看：DNS 解析记录、EndpointSlice 内容/更新时间、实际代理/客户端解析列表、活跃连接和应用状态。只有能按新候选重新调度的机制才能让流量逐步重分布。

## 5. 负载均衡：单位、算法与分布的推导

### 5.1 L4 与 L7 的差别从连接推演

L4（Transport Layer）通常识别源/目的 IP、端口、协议和连接状态；可做 NAT 或 TCP proxy，在建连时决定后端。若将同一 TCP 流的不同段送给没有对应 socket/TCP 序号状态的另一个实例，就无法正常通信。因此目标选择常以连接/流为单位。L7（Application Layer）在协议终止后可理解 HTTP 请求、Host、path、gRPC 方法等，在同一入站连接中对不同新请求/stream 选择不同后端；它自己维护上游连接池，能否实际做到请求级选择取决于代理协议支持与配置。已经开始的 WebSocket/stream/在途请求不能任意移到另一实例。

假设 L4 前面有三个 gRPC 客户端，各维持一个长期 HTTP/2 连接，发送吞吐分别 100、10、10 RPC/s。初始 A/B，按连接 Round Robin：

| 连接 | 目标 | 负载 |
| --- | --- | --- |
| C1 | A | 100/s |
| C2 | B | 10/s |
| C3 | A | 10/s |
| 汇总 | A=110/s，B=10/s | 120/s |

现在加 Pod C；没有新建连接，C 可以一直 0 QPS，即使 EndpointSlice 正确。L7 代理按每个新 unary RPC 轮询 A/B/C，若工作量近似且稳定输入 120/s，期望各约 40/s；三条已有长 stream 仍可能被固定在旧端点。故障诊断不能仅比较 Pod 数和连接数，要看每端点 RPC、活跃 stream、请求队列和处理耗时。方案包括使用支持 gRPC 的 L7 LB、客户端 DNS/其他 resolver + 请求级 LB、受控的连接生命周期与滚动重连；不要同时强制所有客户端重连造成握手暴峰。

gRPC client 的 resolver 将目标转换为地址和可选 Service Config；LB policy 选择 subchannel/连接处理 RPC。官方指南描述默认 pick_first（使用首先可连接的地址，不代表轮询），可用 round_robin 调度就绪连接。教学 service config JSON（支持程度及如何注入按具体语言版本）：

~~~json
{"loadBalancingConfig":[{"round_robin":{}}]}
~~~

例如把 grpc-java 目标指向 Headless DNS 服务名（且正确 Pod 端口/证书），resolver 得到 A/B/C，配置 round_robin 后新 RPC 才可在就绪 subchannel 间选择。若目标仍是普通 ClusterIP，resolver 只得到一个虚拟地址，客户端难以感知三个 Pod；即使建立多个连接，实际端点仍由数据面决定。不要把一个 Service IP 的三次重复解析当成三个应用实例。客户端生成的 stub/channel 复用连接的机制见 [上一节](01-同步REST-gRPC与异步消息的选择.md)。

### 5.2 轮询、最少连接、权重与请求成本

| 策略 | 具体选择 | 适用/反例 |
| --- | --- | --- |
| Round Robin | 对候选 A/B/C 每个调度单位依次选 A,B,C,A,B,C | 单次成本相近时简单；若 R1、R4 都是 10s 导出而其余只 10ms，A 仍最忙 |
| Least Connections | 基于当前活跃连接数，选连接较少实例（加权实现可按容量调整） | 长连接承载相近工作时有益；HTTP/2 一条可有 100 活跃 RPC，多空闲连接的实例反而更闲 |
| Least Requests | 观察活跃/未完成请求数量（实现可能抽样或加权） | 比连接数更能表达多路复用负载；一个超大导出仍比 10 个快查询重，需延迟/成本与隔离 |
| Weighted | 用相对权重或加权算法调整份额 | 异构实例或灰度；不是实时 CPU 保证，也不是小样本精确配额 |
| Consistent Hash | 以稳定键映射到目标集合，成员变化减少键迁移 | 缓存局部性或会话亲和；热键仍可能集中 |

以 NGINX upstream 为例（静态配置，未运行；不同代理/商业版功能不同）：

~~~nginx
upstream orders_pool {
    server 10.2.0.11:8080 weight=2;
    server 10.2.0.12:8080 weight=1;
    server 10.2.0.13:8080 weight=1;
    # 如需改成最少活跃连接算法，启用 least_conn;
}
~~~

默认加权轮询在都健康且机会足够时趋向 2:1:1，400 个相近请求大致200/100/100；不是规定 R1、R2 一定去 A。权重应与处理能力或约定分流比例匹配。新 A 刚重启，缓存冷且真实能力暂低，立即给大权重可能过载，要逐步升流或预热。若灰度旧/新权重 90:10，少量样本不必刚好 90/10；如果粘性保持用户、同一用户请求量差别大，则“10% 用户”和“10% 请求”是不同指标。需要确定群体时用稳定的用户/租户分桶并明确分组版本，而不是把随机选择当精确实验分组。

NGINX least_conn 等选的是实现定义的活跃连接数；示例候选 A 有 1 条连接承载 60 个 RPC，B 有 8 条连接仅各 1 个 RPC，按连接数选 A，按未完成请求数选 B（60 vs 8）。这里假设观察对象确实是这些连接与请求；例如 L7 代理上游连接池不同于客户端连接，需查对应计数器。即使按请求数也不代表 CPU、锁、内存，需结合延迟和单实例容量。少量并发且请求成本差异大时，按类型隔离或加权限额比单调度算法更有效。

### 5.3 一致性哈希、一致性不是事务

一致性哈希（Consistent Hashing）使用环或等价结构使成员变化时一部分 key 保持原目标。教学环 0–99 顺时针，A 在20、B 在50、C 在80，key 取首个大于等于其 hash 的节点，找不到则绕回 A。

| key hash | A20/B50/C80 | 新增 D65 后 |
| --- | --- | --- |
| 10 | A | A |
| 25 | B | B |
| 51 | C | D |
| 65 | C | D |
| 70 | C | C |
| 95 | A（绕回） | A |

只有 (50,65] 的键重新映射从 C 到 D；如果是简单 hash % N，N=3→4 通常大量键换目标。真实环使用更大的哈希空间、每实例多个虚拟节点（VNode）提高均匀性，在节点移除/加入时尽量少迁移；并不保证任意数据分布均匀或自动同步状态。若租户 T1 单独产生 80% 请求，它的同一键仍集中在 D；可按业务允许拆分更细键、热点副本、共享缓存或不使用粘性（会牺牲缓存命中与增加协调成本）。NGINX hash $variable consistent 是一种具体实现（Ketama），环例子为解释原理，不是复刻该算法。

Session Affinity（会话粘性）如 Cookie/客户端 IP 映射，使同一会话多次访问趋向一实例。若 A 保存登录状态在本地内存，A 崩溃重定向到 B 时会话仍丢；粘性不是复制，也不是授权。共享会话存储/无状态 token 可改善伸缩与故障转移，但需要管理共享状态容量、有效期、安全和网络延迟。用客户端 IP 粘性时，许多移动/企业客户可能经同一 NAT IP，流量严重偏斜；按可信会话标识也仍有热会话。切换算法不会自动迁移数据库或恢复在途写入。新旧副本代码必须兼容共享状态/契约。

## 6. 摘流、入口容灾与故障定位

### 6.1 Graceful Deregistration：删除一个 Pod 时，已经建立的连接怎么办

“从候选列表删除”与“关闭实例”不是同一个动作。假设 A/B 两个 Ready Pod，A 正在处理一个读取请求，LB 有一条到 A 的 HTTP/2 连接。

~~~text
控制面:    delete A -> EndpointSlice terminating=true, ready=false
                         -> 代理/客户端接收更新 -> 停止选择 A
kubelet:   开始宽限期 -> preStop -> TERM -> 正常退出或超时强制 KILL
应用:      接收请求  -> 宣告排空，拒绝新工作 -> 等待在途完成 -> 关闭资源
~~~

这些线是并行的，不能认为 EndpointSlice 更新、每个代理的本地表修改与 TERM 在同一时刻发生。流量摘除只影响相应的选择；已经连接的客户端未必重新解析 DNS，新请求仍可能经旧连接到 A。如果所有非终止候选均不可用，部分数据面实现还可能使用 serving 的终止端点。应用需要停止接收新工作（HTTP/1.1 正常完成当前响应后关闭连接，HTTP/2 使用支持的优雅关闭/GOAWAY 通知不再接受新的 stream 等），并等待已开始的工作完成。已有 stream 不可随意转移。

教学时间线（假设无侧车、普通 TERM；传播、处理和清理时间均为人为设定）：

| 时间 | 事件 | 结果 |
| --- | --- | --- |
| t=0 | A 被请求删除，kubelet 开始 30s 宽限期；preStop 等待 5s | 控制面异步更新端点；A 暂时还有工作 |
| t=4.9s | 旧代理仍分配一个新请求 R，持续 20s | R 预计 t=24.9 完成 |
| t≈5s | 本例代理已更新；preStop 结束，运行时发送 TERM | 应用开启排空，不再接受新工作 |
| t≈25s | 在途请求完成 | 关闭 DB 连接池及其他资源，若预留 5s 刚好到 t=30 |
| t≈30s | 宽限期结束，未退出的进程可能被强制终止 | 不能再保证响应或清理 |

若 t=8s 旧连接仍发来 R2，而应用错误地继续接收，R2 预计 t=28s 完成，随后 5s 清理至 33s，超出 30s。正确做法不是仅加 sleep：TERM 后停止新工作，通知协议对端建立新连接；未被接受的工作按协议明确失败，不允许旧连接无限延长排空。若系统观测的传播长尾约 10s、最大已接受请求 20s、清理 5s，可先以 45s 宽限期（含 10s 传播与 10s 余量）作为待验证配置，例如：

~~~yaml
# Pod spec 的片段：需要容器镜像含 sleep，应用确实支持 TERM 排空
terminationGracePeriodSeconds: 45
containers:
  - name: orders
    image: example.test/orders:v2
    lifecycle:
      preStop:
        exec:
          command: ["sleep", "10"]
~~~

该片段是教学配置，非可直接部署镜像，本次未运行。preStop 在正常终止流程中先执行，宽限期覆盖它和应用关闭，不是在它之后重新计时。hook 若超过宽限期，Kubernetes 文档描述可能有一次很短的额外延长，不应依赖其作为业务预算。应用进程须实际接收信号（注意容器 PID 1/启动脚本转发）；清理顺序应为停止新业务、等待必要在途、最后关闭资源，而非先断数据库再等待线程。节点崩溃、进程 OOM 或强制删除可能没有上述正常流程。

**追问：** 客户端正在读取长时间 WebSocket/双向流怎么办？有限的宽限期不支持无限等待，应用协议应约定重连、恢复游标或会话恢复，并设置排空上限。服务端写入已经提交但响应还未发送就被强制结束，客户端得到 timeout/reset 不是“没成功”，应使用业务幂等键与权威查询区分未知结果，不能靠 LB 换实例实现回滚。详细发布和应用生命周期见 [健康检查与滚动发布](../04-弹性与稳定性/03-健康检查、优雅启动、优雅关闭与滚动发布.md)。

### 6.2 Multi-AZ 不是“有三份就高可用”

假设入口跨三个可用区（Availability Zone，AZ），每区最大可承载 100 个等成本请求/s（教学容量，不是 benchmark），峰值 240/s，均匀分布。

| 情形 | 存活容量 | 每存活 AZ 平均需求 | 结论 |
| --- | --- | --- | --- |
| 3 区健康 | 300/s | 80/s | 每区用到 80% |
| 1 区失效 | 200/s | 120/s | 至少 40/s 无法处理；若不限制等待，队列不断增长 |
| 每区扩为 120/s | 两区 240/s | 120/s | 理想均衡时恰好够，无余量 |
| 每区扩为 150/s | 两区 300/s | 120/s | 理想均衡下剩余区使用 80%，存在一定缓冲 |

若 t=0 故障后自动扩容需 90s，不可把未来容量算成这 90s 的可用容量。先准备故障预留、健康端点重新分流和过载准入；必要时优先保护订单写入、限制推荐读取或接受有界缓存陈旧。跨区延迟、带宽和费用可能上升，但只计算每区内网成本会遗漏失去一区后的业务失败。容量需根据最重接口、真实并发、实际区间偏斜和依赖的故障容量验证；上表的请求完全同成本假设不成立时按资源需求重算。无状态 Gateway/BFF 可水平扩容，但集中限流存储、认证服务、DNS、配置系统仍可能是共因故障点；设计有界本地额度、最后有效配置及密钥缓存，并规定超过一致性/有效期时拒绝哪些操作，而不是默认 fail-open。

### 6.3 配置、超时与回退的因果关系

假设路由配置 R17 将 /v1/orders 转发至 v1，R18 将 /v2/orders 转发至新版本 v2。安全顺序是：先部署支持新契约的 v2、验证就绪和权限，保留 v1；检查 R18 匹配优先级、上游 TLS 和超时，灰度到少量 Gateway，比较按 config_version/route_id 分组的状态码、延迟和流量；确认后扩大。要回退 R18，R17 引用的目标和契约必须仍有效。如果已删除 v1 依赖的字段，恢复路由只会把客户端转发至不兼容服务。配置持久化版本、变更测试、回退预案和审计信息需要对应真实发布顺序；不要靠临时控制台修改造成不可再现配置。

总截止时间（Deadline）限制整条请求，而不是每层重新获得相同超时。网关 500ms，已用了 100ms 后将剩余约 400ms 传给 BFF；BFF 预留自身/返回 50ms，最多只剩约 350ms 处理依赖。若一个顺序读请求首试耗时 250ms，重试预算不足 100ms（还需退避），不能再给 350ms；若 Gateway、BFF、SDK 每层各最多 2 次尝试，最坏依赖收到 2×2×2=8 次调用。选择一个明确层承担受限重试，传播截止时间，处理取消并防止重试风暴。HTTP POST 不是天然幂等，连接重置后即使代理没看见响应，后端也可能已经扣款。是否允许 retry 必须知道操作语义和服务的去重机制；状态未知时优先按业务请求 ID查询而不仅用另外一个实例再发。

### 6.4 从证据定位故障阶段

| 现象 | 优先查看的对象、字段 | 区分机制 |
| --- | --- | --- |
| 客户端域名解析失败 | DNS rcode、所用 resolver、搜索域 | NXDOMAIN 与解析超时不同；还未建立 TCP |
| HTTPS 握手失败 | SNI、证书域名、信任链、有效期、对端身份 | 路由规则未必已经执行；前、后跳分别验证 |
| 401/403 | token 验证原因、route_id、领域授权结果 | 无效凭证 vs 资源禁止；不能只看网关是否放行 |
| 429/503 | 限流键、桶或并发状态、依赖状态、候选端点数 | 某租户超额度 vs 全局过载/无可用端点，具体状态码依产品 |
| 502/504 | upstream 目标地址、连接失败/重置、协议、上游耗时、deadline | 502 常表示网关获得异常上游响应、504 表示网关等待超时；产品对 reset/无端点等映射可能不同 |
| 仅新版本 404 | 匹配的路由、实际 upstream URI、版本契约 | NGINX trailing slash 改写、路径错配或服务自身资源不存在 |
| C 扩容后无流量 | 实际解析地址、EndpointSlice 状态、连接数、活跃 RPC/stream、上游选择日志 | DNS 更新不等于连接更新；负载单位可能不是请求 |
| 发布时失败升高 | Pod deletionTimestamp、探针、端点状态和更新延迟、应用 TERM/排空日志、trace | 分辨摘流传播慢、旧连接继续接单、强制关闭和真实服务故障 |

在同一 trace 中关联 Gateway 的上游连接/读超时、BFF 的 fan-out、目标实例的处理和业务提交结果；记录失败阶段而非依赖一个状态码。HTTP 健康请求 200 无法证明授权、容量或写入幂等。验证计划应包含持续请求下滚动发布与长连接扩容、单区退出、DNS/注册表故障、限流存储故障、配置回退和恶意身份边界；观察成功率、延迟、端点和在途工作，另断言无跨租户访问和重复副作用。本章未进行真实集群故障注入。

## 7. 本地实验：同一连接上选择目标的时间点

以下 Python 标准库实验实际使用 localhost 的 HTTP/1.1 keep-alive。用标签模拟后端候选，而不是创建实际三台后端或真实 L4 代理；连接模式在 handler 对应连接建立时固定标签，请求模式每次 GET 选择标签。在同一条已建立连接中加入候选 C，比较结果。随后以整数环验证一致性哈希移动范围。测试仅使用进程本地临时端口，不涉及现有服务。

~~~python
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from http.client import HTTPConnection
from threading import Thread
from itertools import count

def run(by_request):
    targets, cursor = ['A', 'B'], count()
    def choose():
        return targets[next(cursor) % len(targets)]
    class Handler(BaseHTTPRequestHandler):
        protocol_version = 'HTTP/1.1'
        def setup(self):
            super().setup()
            self.target = None if by_request else choose()
        def do_GET(self):
            body = (choose() if by_request else self.target).encode()
            self.send_response(200)
            self.send_header('Content-Length', str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        def log_message(self, *args):
            pass
    with ThreadingHTTPServer(('127.0.0.1', 0), Handler) as server:
        worker = Thread(target=server.serve_forever)
        worker.start()
        c = HTTPConnection('127.0.0.1', server.server_port, timeout=3)
        try:
            def get():
                c.request('GET', '/')
                return c.getresponse().read().decode()
            before = [get() for _ in range(3)]
            sock = c.sock
            targets.append('C')
            after = [get() for _ in range(3)]
            assert c.sock is sock and sock is not None
            expected = (['A', 'B', 'A'], ['A', 'B', 'C']) if by_request else (['A']*3, ['A']*3)
            assert (before, after) == expected
            print('request' if by_request else 'connection', before, after)
        finally:
            c.close()
            server.shutdown()
            worker.join()

run(False)
run(True)

def ring(key, nodes):
    return next((name for h, name in nodes if h >= key), nodes[0][1])
old = [(20, 'A'), (50, 'B'), (80, 'C')]
new = [(20, 'A'), (50, 'B'), (65, 'D'), (80, 'C')]
changed = [k for k in range(100) if ring(k, old) != ring(k, new)]
assert changed == list(range(51, 66))
print('ring moved:', changed[0], changed[-1], len(changed))
~~~

Python 3.12.16 本地实际运行，断言全部通过，输出：

~~~text
connection ['A', 'A', 'A'] ['A', 'A', 'A']
request ['A', 'B', 'A'] ['A', 'B', 'C']
ring moved: 51 65 15
~~~

原因：HTTPConnection 取得完整响应体且连接未关闭，继续复用同一 socket。选择在连接建立时完成的模式一直是 A；每请求选择的模式 cursor 已前进三次，新列表长度 3，下一次索引 3 % 3=0，然后 1、2。这证明教学模型的连接复用、选择单位及环映射结果，不是生产 LB 精度测试，不模拟 gRPC streams、Kubernetes 代理、并发竞争、TLS 或健康检查。实验在客户端串行操作，不推广到多线程修改共享列表的线程安全；生产实现应使用一致的实例快照和安全的并发调度。可以把 request 模式改回固定标签，或去掉新增 C 观察索引序列；若建立新连接，连接模式有新的选择机会，不保证固定命中 C。

## 8. 面试练习：先回答机制，再连续深入

以下均为本章自编练习题，不是某公司真题。

### 8.1 Gateway、BFF 和领域服务的区别是什么？

**回答：** 从手机的 GET /mobile/orders/O42 出发，Gateway 做公共认证、准入、路由；BFF 按页面调用订单/物流并组合；领域服务拥有订单事实与资源级授权。服务发现告诉调用方候选地址，LB 决定一次连接或请求到哪个实例。对只有一个前端和单体的系统不必拆成四个部署单元，公共反代和进程内聚合即可。对不同客户端体验、多个动态服务才进一步拆分。

**追问 1：** 所有微服务都经公共 Gateway 调用好吗？不必；每一跳经公共入口增加连接与共享故障域。内部可经 Service/DNS、内部 LB 或 mesh 调用，仍需身份验证、授权、截止时间、观测。

**追问 2：** BFF 能否直接读各业务库？读底层表破坏服务契约/授权，多个服务发布被共同表结构绑定。可定义独立的只读投影，以可接受陈旧度维护，写入权威与业务不变量仍由服务掌握。

### 8.2 配置与身份判断

**题：** 按 2.1 的 location /mobile/orders/ 和 proxy_pass http://mobile_bff/orders/，GET /mobile/orders/O42 会转发到哪里？把 proxy_pass 改成 http://mobile_bff 呢？

**答案：** 前者是 /orders/O42，带 URI 的 proxy_pass 以匹配前缀作替换；后者正常原始请求保留 /mobile/orders/O42，上游若只有 /orders/O42 则 404。先确认路由匹配到哪条、上游实际收到什么，而不把所有 404 归因 DNS。

**追问：** 用户访问 O43 伪造 X-Tenant:T2、其有效 token tenant=T1，网关和订单服务怎样处理？网关丢弃未验证头，校验 token 后传可信上下文；服务比较可信 T1 与 O43 的 T2（不授权）。如果 BFF 有高权限服务凭证且不传用户委托，就有代理权限提升风险。mTLS 只能证明 BFF 工作负载身份，不能证明 U7 对 O43 的权限。CORS 或 WAF 也不能做这个资源归属判断。

### 8.3 令牌桶、跨副本与并发

**题：** C=4、r=2/s、当前满，瞬间 6 个请求怎样？若 0.25s 后新请求到达？如果复制为两个独立桶？

**答案：** 原子扣减产生 4 通过、2 拒绝；0.25s 后仅有 0.5 令牌仍拒绝。两个桶各满可同时通过 8 个，稳定补充 4/s，不是单桶承诺。还可能流量全到一个副本，该副本拒绝而另一个未用完。

**追问：** 全局存储临时故障能否全部放行？不应无限额。高风险操作要 fail-closed 或严格剩余额度；允许退化的读可用保守有界本地令牌。慢请求在允许速率内仍可占满工作线程，需独立并发/队列上限，不要提高吞吐阈值来解决慢下游。

### 8.4 BFF 的部分失败

**题：** 页面查询订单40ms、物流90ms、库存50ms，移动 RTT80ms，BFF 开销15ms，与客户端串行调用比较？

**答案：** 假定查询相互独立与忽略握手排队，串行约420ms，单次 BFF 调用并行约185ms；物流依赖订单结果则关键路径至少130ms（40+90），合计约225ms，不能盲并行。客户端自行并行时也可降低时延，拆 BFF 不保证带来相同收益。

**追问：** 100 页面/s，物流耗时1s，物流并发上限20，后果？满负荷最多约20/s，不能用无限队列装余下需求。若物流可选、处于订单有权限且存在的页面，用明确 UNAVAILABLE 和总截止时间；若订单查询失败，不能伪造页面。取消在途调用不代表其副作用回滚。

### 8.5 Service 解析和就绪

**题：** 普通 orders Service 的 DNS 正常，EndpointSlice 无 Ready 端点，调用为何失败？换成 Headless 后会不会自动均衡每个请求？

**答案：** 普通 Service 名取得稳定 VIP 并不保证后端；选择标签、Pod readiness、端口需要核对。Headless 通常返回就绪 Pod 地址集合，但客户端必须在正确端口调度，缓存和既有连接不自动更新。

**追问：** DB 故障导致 /ready 两次失败，是否立即重启？Readiness 负责是否接流量，Liveness/Startup 连续失败才会触发容器终止，重启还取决于策略；DB 没必要作为全体 liveness 重启条件。注册表瞬时失败时可用有界已知列表，但撤销/失效的安全风险需要期限和对端验证。

### 8.6 L4 连接分配与 L7 请求分配

**题：** 三条 HTTP/2 连接分别产生100、10、10 RPC/s，L4 轮询 A/B 获得何种流量？加 C 后？

**答案：** 若选 A、B、A，则 A110、B10；没有新连接，C 可以为0。L7 或支持多地址 resolver 的请求级 LB 在三端点都就绪时可按新 unary RPC 选择，均匀成本条件下期望约40/s。gRPC pick_first 不等于 round_robin；普通 ClusterIP 只暴露一个虚拟地址时，客户端不能把它直接识别成三 Pod。

**追问：** Least Connections 能修复吗？若 A 一连接承载60 RPC，B 八连接各1 RPC，选 A 会增加活跃工作量；需区分连接、请求和成本。按请求数也不足以理解重计算任务，按类型隔离和实际容量观测。

### 8.7 哈希和粘性

**题：** A20、B50、C80；加 D65，hash=51、70、95 的键去哪？旧用户登录态是否随映射自动到新实例？

**答案：** 51 从 C 变 D，70 仍 C，95 绕回 A；只改变环上 (50,65]。哈希只是目标选择，不迁移本地内存。会话留在旧 C 也不可假定新 D 有同样状态。Virtual nodes 改善多键分布，不拆同一个热键。需要共享会话、无状态身份、缓存重新填充或有业务语义的迁移。

### 8.8 灰度发布、摘流与容量

**题：** preStop=10s、grace=30s，收到 TERM 后最长在途20s、清理5s，可保证完整结束？三 AZ 每区100/s、峰值240/s，可以承受失一区？

**答案：** 不能。前者最坏设计预算10+20+5=35s，30s 不够，传播与长连接又不是原子屏障；需同时约束接收新请求、排空和宽限期（如45s 并实际验证）。后者损失一区余200/s，小于240/s，故障期间至少40/s不能服务。按理想均衡每存活区需120/s；若目标利用率80%，至少150/s 每区作为算例。

**追问：** 旧 R17 配置回退就恢复业务吗？若旧服务或数据库契约已移除，则仍失败；应保留新旧兼容窗口，回退前核对真实目标。强杀发生在写入提交之后、响应之前时结果未知，重试必须依赖幂等处理和权威查询。

## 9. 扫雷自测（含推理）

| 自测 | 正确结论与推理 |
| --- | --- |
| TLS 在 Gateway 终止后转成 HTTP，是否端到端加密？ | 否，只保护第一跳；后跳要独立 TLS 且校验服务身份。 |
| NGINX 同一前缀 proxy_pass 加/删 URI 有何影响？ | 在普通前缀场景，带 URI 替换匹配部分；不带 URI 正常原始请求保留原路径。 |
| 三 Gateway 各100/s、50 burst，最大总即时 burst？ | 初始全满可150次，持续约300/s；不是全局100。 |
| CORS 禁止外部 origin 是否挡住 curl？ | 否，浏览器脚本限制不是服务认证与授权。 |
| BFF 把物流 timeout 变 NONE？ | 错；NONE 表示确定无记录，UNAVAILABLE 表示无法获取事实，影响用户后续决策。 |
| 将仅按 URL 的订单页缓存共享给租户？ | 不安全；相同 URL 可属于不同可信身份和授权范围。 |
| Readiness 连续失败会重启？ | 不直接触发重启；先改变接流量状态。Liveness/Startup 有不同责任。 |
| Headless DNS TTL 改5s，原 HTTP/2 连接必然5s断开？ | 否，是 DNS cache 与 socket 两种生命周期。 |
| 10% 随机灰度一定得到10%用户？ | 不一定；请求选择与用户分组不同、样本波动/粘性改变比例。 |
| 同一热键可仅通过加虚拟节点均衡？ | 否，哈希同一键仍选一个目标；需拆键、复制或调整缓存策略。 |
| 停机后的写超时可以直接换目标重试？ | 响应失败不是提交失败；先依靠业务幂等/结果查询，不以目标选择替代事务判断。 |
| 入口 3 AZ 可以证明高可用？ | 否，按峰值、失区剩余容量和依赖故障模式计算并验证；实例数不是容量。 |

## 10. 速记与来源

- Gateway 是公共准入及路由；BFF 是页面契约及聚合；Discovery 提供可达候选；LB 选择目标；领域服务仍执行资源权限与业务不变量。
- 查实际路径重写、token 的受众/身份、每个桶的状态；不是只看请求通过入口。
- Service VIP / Headless DNS / EndpointSlice 是不同资源；DNS、控制面、连接池有不同生命周期。
- L4 按连接/流；L7 能按新请求/stream；连接数不代表工作量，哈希不复制状态。
- 摘流传播与排空并行，需要有限的宽限期和应用协议；失区容量及 deadline 用数字推导。

一手资料（2026-12-29 核验，用于可选追溯；正文已给出机制及推演）：

- NGINX HTTP [location 匹配](https://nginx.org/en/docs/http/ngx_http_core_module.html#location)、[proxy_pass URI](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)、[limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)、[upstream 模块](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)。按当前官方文档的普通 prefix 路由和基础调度语义讲解，非所有网关通用；涉及 NGINX 1.x 不同版本/商业扩展须核对对应指令，consistent hash 自 1.7.2 支持。
- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)、[Service 与 Pod DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)、[EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)、[Pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)、[配置探针](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)、[Pod termination](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)。Service core/v1、EndpointSlice discovery.k8s.io/v1；serving/terminating 条件按 v1.26 稳定语义，不保证所有 kube-proxy 模式或替代实现使用同样选择策略。
- [gRPC Custom Load Balancing](https://grpc.io/docs/guides/custom-load-balancing/)（resolver、pick_first、round_robin；具体客户端语言、版本和配置注入有差异）。
- [RFC 8725 JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)（2020，签名算法、受众及 token 验证边界）；[RFC 9110 HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)（2022，HTTP 方法和状态语义）。

验收：按原文入口路由/TLS/版本、认证限流和保护、BFF、发现及缓存/健康、均衡与粘性、优雅摘流、可靠性与配置、身份、排障、面试自测逐节原位复审；本地 Python 连接复用/目标选择及环映射实验通过。NGINX、gRPC、Kubernetes YAML 与命令仅作静态核对，未执行真实集群与负载/故障测试；所有时间、容量、业务数据为教学假设。
