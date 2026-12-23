# 05. Spring Security、OAuth 2.0、OIDC 与方法级鉴权

> 适用基线：Java 17+、Spring Boot 3.5.0、Spring Security 6.5.0（6.5.x 后续补丁需重新核验），Servlet 应用。WebFlux 使用响应式安全 API，不能直接复制本章 SecurityFilterChain 配置。协议部分依据 OAuth 2.0、PKCE、OIDC Core 与 RFC 9700 安全最佳实践。所有组织、域名、权限和场景均为教学示例，不代表读者真实项目。

## 1. 从业务目标出发：身份、委托与资源政策分别回答什么

认证（Authentication）是验证主体的证据（密码、passkey、客户端证书、可信签发的令牌等）并建立可信身份；授权（Authorization）是在可信身份成立后，根据主体、动作、资源及环境属性作 Allow/Deny 决策。登录只证明身份，不表示所有动作获准。OAuth 2.0 是委托授权框架，不保证客户端能由 Access Token 确认最终用户身份；OIDC（OpenID Connect）为此增加可验证的认证结果。Spring Security 是应用内实施机制，不会推导企业真正的业务政策。

### 1.1 一个可逐行推演的多租户访问模型

本章固定教学数据。可信 issuer 为 https://id.example.invalid；用户实际身份键为 (iss, sub)，不是 email，也不是显示名。Token 里的 tenant_id 只是发行方按本系统约定声明的租户上下文；还须根据系统可信注册/成员关系校验。订单表如下：

| order_id | tenant_id | owner_subject | state | version |
|---|---|---|---|---|
| O101 | A | alice | OPEN | 3 |
| O102 | A | bob | OPEN | 1 |
| O201 | B | alice | PAID | 5 |

Alice 在 A 有普通成员身份；在 B 的同名标识即使相同也不自动赋予租户 B 权限。Bob 是 A 普通用户；Mary 是 A 租户管理员，不是全局管理员；Fin 是 A 财务成员。为本例定义：
- order:read 是读取 API 的委托 scope；普通成员只能读自己名下订单，管理员可读本租户订单（需另有本地有效管理角色）。
- order:cancel 是取消 scope；普通所有者仅能取消自己的 OPEN 订单，财务 role 不自动包含取消能力。
- order:refund 是退款 scope；还要财务角色、本租户、订单 PAID 和业务金额等条件。不是本章要实现的支付流程。

一次 GET /api/orders/O102（Alice）依次作判断：

~~~text
HTTP request        -> 未可信：orderId=O102, Authorization header
验证 Access Token   -> 可信身份 (issuer,alice), tenant=A, scope=order:read
验证本地成员关系     -> Alice 属于 A、普通成员
URL action policy   -> GET /api/orders/O102，已认证
service action      -> hasAuthority("SCOPE_order:read") = true
object policy       -> O102.tenant=A 但 owner=bob -> Deny
HTTP response       -> 按本 API 选择统一 403，不返回目标对象
~~~

| 只改变一个条件 | 结果 | 为什么 |
|---|---|---|
| O102 变为 O101 | Allow | scope、成员、所有权均满足 |
| Alice 以租户 A Token 读 O201 | Deny | tenant 不匹配，即使 owner 字符串相同 |
| Mary 读 O102，合法 A 管理权限 + order:read | Allow | 对象政策有明确管理员分支 |
| Mary 读 O201 | Deny | A 管理权限没有 B 的作用域 |
| Fin 拿 order:read 请求取消 O101 | Deny | scope 不包含取消，财务角色不补足 |
| Alice 将请求 Header X-Tenant 改 B | Deny | 客户端输入不是可信成员关系 |
| 任意人没有 Token | 401（受保护 API） | 不存在可信认证 |

这里 RBAC（Role Based Access Control）描述角色与动作，例如财务；ABAC（Attribute Based）描述 tenant、state 等属性约束；ReBAC（Relationship Based）描述用户与订单所有关系。业务表达可以组合，而不是给每个订单复制一个角色。默认拒绝，对资源改变的条件在写操作中以数据库约束再次验证（§5）。

### 1.2 谁可以信任谁？

~~~text
浏览器（不可信输入） --授权请求--> IdP/Authorization Server（认证、发令牌）
       |                              |  issuer / JWKS / TLS 信任
       | Access Token                  v
       +--------> Gateway ------> Orders API（资源服务器）
                                   | 验证 audience、scope/issuer
                                   v
                                  Service --> Repository（租户/所有者约束）
~~~

浏览器不能靠隐藏按钮或修改 Header 获得权限；网关可提前拒绝，但不应成为唯一认证点，除非下游有独立的强隔离与身份传播协议（例如仅允许已认证网关，服务仍校验可信主体及对象政策）。如果允许内部 HTTP 直连、后台消息或定时任务进入服务，单靠前端 URL 规则会遗漏授权。不能信任任意传入的 X-User/X-Role；若网关代签身份信封，服务只接收认证网关、丢弃外部同名 Header，并验证信封用途和有效时间。

**追问：认证和授权都能在网关做，为什么还要数据库 WHERE？** 网关不知道 O102 所有者何时变更，授权可能过时。动作资格可前置，对象约束应尽量靠近读写数据。对数据库变更，鉴权和不变量在事务中协调；网络层合法不能替代数据库一致性。

## 2. OAuth 角色、令牌与完整授权码流程

### 2.1 四个角色与三类令牌

| 角色 | 本章实例 | 拥有什么状态 |
|---|---|---|
| Resource Owner | Alice | 账户、认证因子、同意/授权记录 |
| Client | orders-web（BFF confidential client） | client_id、注册 redirect URI、登录事务、服务端可保护的客户端认证凭证 |
| Authorization Server (AS) / OIDC Provider (OP) | id.example.invalid | 认证会话、已注册客户端、授权码/刷新令牌状态、签名密钥 |
| Resource Server (RS) | orders-api | 信任 issuer、密钥/验证算法、受众、权限及对象政策 |

逻辑角色不等于一个物理应用；OIDC Client 也叫 Relying Party。AS 和 RS 可以同进程部署，但各自负责发放与接受，不应把 OAuth client 当最终用户。

| 令牌/对象 | 正确接收者 | 示例内容或用途 | 被盗影响 |
|---|---|---|---|
| Authorization Code | AS token endpoint | C101：短期、单次、绑定 client/redirect/PKCE 的授权凭据 | 若缺绑定可能被兑换；不是 API token |
| Access Token | orders-api | aud=orders-api，scope=order:read，exp=t+300；可为 JWT 或不透明值 | 普通 Bearer 持有者在有效期内可能重放 |
| Refresh Token | AS token endpoint | R101：代表可继续请求访问令牌的授权；通常长于 AT | 可能换取新 AT，轮换和重用检测很重要 |
| ID Token | orders-web | aud=orders-web， sub=alice，nonce=N1，iss、exp、iat | 认证声明，不能作为 API 授权凭据 |
| Session ID | orders-web BFF | S200：本地登录会话查找键 | 若可重放则可能冒充浏览器会话 |

Bearer 是 possession 语义，不是“密码加密”。TLS 防传输泄露，不能保护错误的日志和存储。Scope 是客户端可代表主体获得的能力范围，不等于应用本地 role；最终发放范围可能少于请求范围，客户端应以实际 grant/token 响应为准。

### 2.2 Authorization Code + PKCE 的实际步骤

具体初始状态：client_id=orders-web，注册 redirect_uri=https://orders.example.invalid/login/oauth2/code/corp，授权服务器固定 issuer=https://id.example.invalid，用户 Alice 尚未在 BFF 登录；AS 允许该客户端申请 openid、order:read，分配 orders-api audience 的规则由平台配置。PKCE（Proof Key for Code Exchange）验证的是发起授权与兑换者之间拥有同一个一次性秘密。示例用 RFC 7636 附录 B 的公开测试向量展示计算，生产必须每次用 CSPRNG 生成全新值，不使用公开值：
- verifier = dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk （43 个 URL 安全字符）
- challenge = BASE64URL_NOPAD(SHA256(ASCII(verifier))) = E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
- S1 为缩写 state；N1 为缩写 nonce，实际随机、高熵、各事务独立。BFF 将 verifier、state、nonce、预期 issuer 与 redirect URI 保存为浏览器会话对应的待完成事务；设置过期时间，回调后原子消耗。

~~~text
t0  Browser -> BFF    GET /login
    BFF -> Browser    302 Location: AS /authorize?... （建立待完成事务）
t1  Browser -> AS     GET /authorize + challenge + state + nonce
    AS   -> Browser   用户认证（可已有 SSO session）、同意/政策
t2  AS   -> Browser   302 到已注册回调 ?code=C101&state=S1
    Browser -> BFF    GET /login/oauth2/code/corp?code=C101&state=S1
t3  BFF  -> AS        POST /token + code + 原 verifier + client authentication
    AS   -> BFF       access_token, token_type, expires_in, id_token, (可选 refresh_token)
t4  BFF  验证 ID Token，消费登录事务，建立新的本地已认证会话
    BFF -> Orders API Authorization: Bearer <AT101>
t5  API  验证 Access Token 并应用 §1 的权限规则
~~~

具体 HTTP 形状（仅示意，不访问这些虚构域名；换行是阅读格式，实际参数 URL encode）：

~~~http
GET /authorize?response_type=code&client_id=orders-web
    &redirect_uri=https%3A%2F%2Forders.example.invalid%2Flogin%2Foauth2%2Fcode%2Fcorp
    &scope=openid%20order%3Aread&state=S1&nonce=N1
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256
Host: id.example.invalid
~~~

AS 校验 client 注册和回调严格匹配（原生 loopback 回调端口有规范特例），认证用户后将 code 与 client_id、redirect_uri、challenge、grant、expiry 等绑定。BFF 回调时确认浏览器的原登录事务仍存在、state 对应、issuer/授权服务器未被替换（多 AS 配置尤其重要）。成功后向 AS 提交：

~~~http
POST /token HTTP/1.1
Host: id.example.invalid
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <registered-client-authentication>

grant_type=authorization_code&code=C101
&redirect_uri=https%3A%2F%2Forders.example.invalid%2Flogin%2Foauth2%2Fcode%2Fcorp
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
~~~

此处 Basic 是 BFF 与 AS 之间的示意客户端认证，不是 Orders API 接收的浏览器 Basic 凭证；实际也可使用 private_key_jwt 或 mTLS 等注册的方式。AS 验证授权码未使用/未过期、client/redirect 对应、verifier 哈希与 challenge 相等；一次成功后不得再次兑换。成功响应例如：

~~~json
{"access_token":"AT101-demo-placeholder","token_type":"Bearer","expires_in":300,
 "scope":"order:read","id_token":"ID101-demo-placeholder","refresh_token":"R101-demo-placeholder"}
~~~

Token 是占位符而非真实可用凭据。登录客户端对 ID Token 验证可信 OP 签名（严格算法策略）、iss、aud 包含自己的 client_id、多受众场景的 azp 规则、exp、合理 iat、预期 nonce（本次已发送）和要求的 auth_time/max_age 等；不要从未经验证的 payload 创建会话。使用 UserInfo 时，其 sub 应与 ID Token 的 sub 相同。API 不是 BFF，另行验证 Access Token 与自身授权。Authorization 请求中申请 audience/resource 的参数依平台与 RFC 8707 等协议配置，不是 OAuth 基础协议的统一必填字段；不能凭客户端任意请求就授予访问所有 API。

| 改变条件 | 谁拒绝、为什么 |
|---|---|
| 回调 state=S2 与浏览器 S1 待处理事务不符 | BFF 拒绝，不消费另一个事务；不发送 token 请求 |
| redirect URI 比注册值多一个外部域名 | AS 拒绝，不向任意地址返回 code |
| C101 匹配但提交不同 verifier | AS token endpoint 拒绝（invalid_grant），S256 不匹配 |
| C101 已成功兑换后再次提交 | AS 拒绝；授权码单次使用 |
| ID Token nonce=N2 而待处理 N1 | BFF 拒绝认证，不建立会话 |
| Access Token 正确但 aud=reports-api | orders-api 拒绝，独立于登录成功 |
| 用户取消 consent | 授权错误回调，BFF 校验状态后以登录未完成处理 |
| token endpoint 已兑换 C101 但 HTTP 响应丢失 | BFF 不把网络超时当成功；再次兑换可能 invalid_grant，安全重新启动登录事务 |

state 关联请求和回调并防御 CSRF 等，PKCE 绑定兑换者，nonce 绑定 ID Token 到认证事务；保护目标交叉但不同。RFC 9700 要求 public client 使用 PKCE，confidential client 也推荐使用 PKCE；若服务器正确支持特定保护方案，标准允许组合，并非“一个随机字段万能”。PKCE 不加密 token、不防客户端本身被完全控制，不替代 TLS、严格 redirect、发行方检查。

Spring Boot 3.5.0 客户端若使用 spring-boot-starter-oauth2-client，常见配置：

~~~properties
spring.security.oauth2.client.registration.corp.provider=corp
spring.security.oauth2.client.registration.corp.client-id=orders-web
spring.security.oauth2.client.registration.corp.client-secret=${ORDERS_OAUTH_SECRET}
spring.security.oauth2.client.registration.corp.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.corp.scope=openid,order:read
spring.security.oauth2.client.provider.corp.issuer-uri=https://id.example.invalid
~~~

上面是 BFF 的配置，与 §4 的 Resource Server 配置不是同一角色；需要 http.oauth2Login(...) 并保留 Session/CSRF。默认登录起始 /oauth2/authorization/corp，回调 /login/oauth2/code/corp（需在 AS 精确注册外部 URL，反向代理需正确处理可信 forwarded 信息）。6.5 中 public client 的 authorization_code + client-authentication-method=none 可自动启用 PKCE；confidential client 要根据 ClientRegistration 设置 requireProofKey 或显式配置 OAuth2AuthorizationRequestCustomizers.withPkce()，不能假设 oauth2Login 默认对任意 confidential client 都发 challenge。后者应通过 DefaultOAuth2AuthorizationRequestResolver.setAuthorizationRequestCustomizer(...) 配置并挂入 authorizationEndpoint；实际查看发出的 challenge、token 请求中的 verifier 和平台是否强制 S256。教学协议流程假定显式启用了它。

本轮在 Python 3.12.16 本地实际运行 hashlib SHA256 + base64 URL-safe 编码，对照上述公开向量，正确 challenge 匹配，改变 verifier 末字符为 A 后不匹配。该实验只验证变换，不代表真实 AS 登录已执行；完整实验见 §11。

### 2.3 哪些流程不应继续用，机器身份怎样选

| 模式 | 谁的授权 | 与授权码流程不同的关键机制 |
|---|---|---|
| Authorization Code + PKCE | 用户授权/用户身份（OIDC） | 前通道只给 code，后通道换 token，绑定 verifier |
| Implicit | 用户 | token 直接经浏览器前通道返回；RFC 9700 建议避免，改用 code |
| ROPC/password | 用户密码交给 Client | RFC 9700 禁止使用；绕开 IdP 登录和现代认证流程 |
| Client Credentials | 客户端自身 | 客户端认证后直接向 token endpoint 取 token，没有浏览器、code、ID Token |
| Workload Identity | 工作负载实例 | 平台身份凭据换短期 token，需明确信任链和受众 |

后台 reconciliation-job 只需读 A 财务汇总，不代表 Alice。注册独立 client_id=reconcile-a，对 AS 用自己的受保护凭据请求 grant_type=client_credentials&scope=order:summary，AS 验证客户端及 scope，只发 aud=orders-api、机器主体与实际授权范围；通常不发 refresh token，过期后重新证明客户端。Orders API 不将这类 token 的 sub 当作自然人创建订单，也不自动赋予 Alice 所有权。机器 policy 应识别 client identity/明确的主体类型契约；不能仅靠 sub 是否存在判断 user vs client。

若 4 个 job 共用同一 secret，泄露一处无法定位原始机器，也无法单独吊销其他 Job 的授权；独立注册并缩小 scope 后影响边界仅该工作负载。Kubernetes service account 或云 workload identity 使用平台可信证明获得短期凭据（平台必须限制哪类 workload 可向哪 AS 兑换何种 audience/权限），不是任意 Pod 自带管理员能力。不把 SPA 的 JS bundle 里所谓 client_secret 当秘密；native client 同理。

服务 A 收到 aud=A 的 Access Token，要访问 B：如果 B 要求 aud=B，不能直接把 A token 透传给 B；可以使用服务 A 自身的 client credentials 执行其自身动作，或在平台支持时按授权委托协议（如 RFC 8693 Token Exchange）获取面向 B 的受限 token 并记录 actor/subject。两者审计和授权含义不同。确需跨服务代表用户时明确定义受众、delegation scope、最小化传播，不允许每个服务成为任意 Token 转发器。

## 3. Token 验证：解码、验签与授权是三层

### 3.1 JWT 可读不等于可信，也通常不保密

本节讲常见 JWS compact serialization (JSON Web Signature)。JWT 是 claims 格式，JWS 是签名/MAC 封装；加密 JWT 可使用 JWE（不等同签名的三段格式）。以下是单次授权所得 token 的逻辑内容（未编码、未签名，仅用来讨论字段）：

~~~json
{"alg":"RS256","kid":"K1","typ":"JWT"}
~~~
~~~json
{"iss":"https://id.example.invalid","sub":"alice","aud":["orders-api"],
 "iat":1000,"nbf":1000,"exp":1300,"jti":"T101","client_id":"orders-web",
 "token_use":"access","tenant_id":"A","scope":"order:read"}
~~~

时间值是教学用 Unix 秒刻度，实际应使用当前 epoch 秒（JWT NumericDate，不是 Java millis）。本例额外要求供应商契约 token_use=access；它不是 OAuth/OIDC 的标准字段。不能在未确认契约时把该自定义字段套到其他 IdP。对象结构：

~~~text
UTF-8(JSON header)  -> Base64URL 无填充 -> H
UTF-8(JSON payload) -> Base64URL 无填充 -> P
ASCII(H + "." + P)  -> RSASSA-PKCS1-v1_5 SHA-256 + private key K1 -> raw signature
raw signature      -> Base64URL 无填充 -> S
令牌 = H.P.S
~~~

验证者取受信任的 K1 public key，按 RS256 用原始前两段 H.P 验证 S，不能把 JSON 反序列化后再序列化来验签（字段顺序/空格不同也改变 bytes）。Base64URL 只是可逆编码，任何持有 JWT 的一方可能解读 payload；RS256 不加密账户信息。HS256 属于共享对称密钥 MAC：能验证的一方原则上也有签发能力；RS256 将私钥留在 AS，众多 RS 只持公钥，降低下游密钥泄露导致伪造的边界。算法与密钥类型由服务端允许列表确定，不能相信外部 alg/none 或把公钥当对称 secret。

JWT 校验链可以拆成：

1. **parse**：解析紧凑格式、检查合理 token 长度/字段类型。尚未可信，不因 iss 或 kid 直接动态信任任意 URL。
2. **key & algorithm**：从已配置信任的 issuer/JWKS 的允许集合选择与 kid、alg、用途相符的密钥；未知 kid 可有限度刷新该已信任集合。不要接受 header 中任意 jku/x5u 地址。
3. **verify**：密码学签名通过后，证明这段签名内容与密钥对应，仍需判断该密钥和 Token 所属业务域。
4. **claims**：exact issuer、aud 包含本 RS、有效时间、所需 claims、Token type/用途（区分 ID Token）及适当的 client_id/profile。
5. **authority**：JwtAuthenticationConverter 从可信 scope 等映射权限，创建 Authentication；不是任何 claim 都应变成权限。
6. **object**：服务应用 §1 的租户/对象/动作约束。通过 token validator 不保证这条对象允许。

**时间推演：** 设验时 now=1200，nbf=1000，exp=1300，本例另设可接受 skew=0 用于规则演示；时间应满足 nbf <= now < exp。Spring Security 6.5.0 JwtTimestampValidator 的默认 skew=60s，源码实际判断 now.minus(skew).isAfter(exp) 和 now.plus(skew).isBefore(nbf)，边界是其实现细节，不应在业务上依赖精确等号。默认 timestamp validator 只校验存在的时间字段，缺 exp 不一定被此 validator 拒绝，故对 Access Token 应按发行契约额外要求 exp。

| Token / 时间改变（未说明的字段和签名均有效） | parse / signature / validator | 结果 |
|---|---|---|
| 原 token，now=1200，skew=60 | 均通过 | 进入授权 |
| payload 的 tenant=A 改为 B，仍用原 signature | 签名失败 | 拒绝，不能由 claim 篡改转租户 |
| 另一组由可信 AS 正确签名的 aud=reports-api | 签名通过，aud 失败 | 拒绝 |
| now=1340，exp=1300，skew=60 | 该实现仍允许40秒误差 | 进入授权（安全窗口变长） |
| now=1361，同条件 | exp 超过允许窗口 | 拒绝 |
| now=939，nbf=1000，skew=60 | 未来生效时间仍差61秒 | 拒绝 |
| 签名有效，exp 缺失 | 默认时间检查可能通过；本例额外 require exp 失败 | 拒绝 |
| iss=另一个 issuer，kid 恰好 K1 | issuer 未在信任列表 | 拒绝，不自动下载未知 URL |
| 签名正确、aud 正确，token_use=id | 用途不符 | 拒绝 |

多发行方不能仅按 sub 去找账户：issuer X 的 sub=42 与 issuer Y 的 sub=42 不一定同一自然人，使用 (iss,sub) 再映射本地用户；相同 issuer 的 OIDC pairwise subject 也可能按 sector/client 不同，不靠 email 强行合并。多 issuer 时只从已配置可信发行方的 allowlist 选择 AuthenticationManager（例如 JwtIssuerAuthenticationManagerResolver.fromTrustedIssuers），不把 token 任意 claim 变成新信任根。租户名称来自不受控制的新发行方不具备可信授权含义。每个可信 issuer 分别限定 audience/算法/claim 契约。

### 3.2 ID Token、Scope、Role 与本地权限不可混用

OIDC ID Token 通常 aud=client_id，说明 OP 对某个客户端完成的认证事件；Resource Server Access Token 必须面向 API。即使 provider 允许两类 JWT 都由 K1 签名，都有 sub 和 exp，也不能互换。正确策略是验证 **互斥用途**：独立 audience，明确 profile 类型；如果两类 token 可能具有相同 aud，单独 aud 不足。使用 RFC 9068 profile 时要求 typ=at+jwt（或 application/at+jwt）、规定必需 claims 和 issuer/audience 等，不能仅将 typ 字符串当安全证明。某些厂商使用 typ=JWT + token_use=access 等契约，本章可运行 Spring 配置选择这种例子，额外要求用途及有效期。不要将 ID Token 的 aud 校验直接复制给 Access Token。

Spring Security 6.5.0 中 JwtAuthenticationProvider 使用 JwtDecoder 得到 Jwt，再由 JwtAuthenticationConverter 得到 JwtAuthenticationToken；默认 principal 为 Jwt、getName 通常来自 sub，默认 granted authorities 由 JwtGrantedAuthoritiesConverter 产生。

| 已验证 claims | 默认转换所得 authorities |
|---|---|
| scope="order:read order:cancel" | SCOPE_order:read、SCOPE_order:cancel |
| scp=["order:read","order:summary"]，没有 scope | 两个 SCOPE_ authority |
| scope="order:read"，scp=["admin"] | 默认先找到 scope，仅取 scope（不会合并） |
| role="ADMIN"，没有 scope/scp | 不自动获得 ROLE_ADMIN |
| scope 缺失 | 空权限（可已认证，但无此动作资格） |

hasAuthority("SCOPE_order:read") 精确匹配；hasRole("ADMIN") 默认匹配 ROLE_ADMIN；不要写 hasRole("ROLE_ADMIN") 再重复前缀。自定义角色映射应定义可信 claim 的类型、前缀及允许值；不将所有 claim 字符串变成管理员。不同 issuer 的 claim 语义未必相同，先归一化，再执行本地 RBAC/数据政策。

实际 API（片段，展示改变前缀/claim 名的效果，不是要求应用改默认）：

~~~java
JwtGrantedAuthoritiesConverter grants = new JwtGrantedAuthoritiesConverter();
grants.setAuthoritiesClaimName("permissions");
grants.setAuthorityPrefix("PERM_");
JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
converter.setJwtGrantedAuthoritiesConverter(grants);
// http.oauth2ResourceServer(o -> o.jwt(j -> j.jwtAuthenticationConverter(converter)));
~~~

若 permissions=["order:read"]，则只得到 PERM_order:read；原有 @PreAuthorize("hasAuthority('SCOPE_order:read')") 将拒绝，必须同步调整授权规则约定和测试。转换器仅映射一组权限，需并入 role 时写明确组合逻辑。不能由于这种 403 就改为 permitAll。scope 允许调用订单读 API，不代表 Alice 能读 Bob 的订单（§1）。

### 3.3 JWT 与 Opaque Token 的取舍

JWT（本地验签）路径减少远程查询；Opaque Token 对客户端及 RS 可以只是随机引用，Resource Server 通过 RFC 7662 introspection 查询授权状态。Opaque 指不依赖其结构，即使 AS 内部用 JWT 也可走 introspection。AS 必须认证、授权调用 introspection 的 RS；示意：

~~~http
POST /introspect HTTP/1.1
Host: id.example.invalid
Authorization: Basic <orders-introspection-client>
Content-Type: application/x-www-form-urlencoded

token=OPAQUE101-demo-placeholder&token_type_hint=access_token
~~~

~~~json
{"active":true,"sub":"alice","client_id":"orders-web","scope":"order:read",
 "aud":"orders-api","exp":1300,"tenant_id":"A"}
~~~

active=false 时拒绝，即使当前浏览器仍持有标识。active=true 仍要检查 AS 是否按 RS audience 约束，及返回的身份/tenant/权限是否符合本地契约，不能认为仅有 active 字段即可授予任意资源。Spring 资源服务器可用 .oauth2ResourceServer(o -> o.opaqueToken(...)) 和 spring.security.oauth2.resourceserver.opaquetoken.introspection-uri/client-id/client-secret；OpaqueTokenIntrospector 返回 OAuth2AuthenticatedPrincipal；默认 scope 映射 SCOPE_（具体返回 principal 与 Jwt 不同，§5 Jwt 专用示例需改）。可包装 introspector 检查 audience/必要 claim 和策略。两种验证模式选择需明确，不要基于外部 token 形状随意 fallback 到较弱验签路径。

假设 AS 的授权窗口为 300s，A 被禁权发生 t=1010，旧 token exp=1300。若 JWT 本地验证、不检查在线状态、skew60，理论可继续通过直到约1360，撤权最大剩余约350s（还要考虑传播、流程执行时间）；在 t=1011 introspection 请求已按新状态返回 inactive，此时拒绝。如果缓存 active 结果 30s，t=1009 缓存到1039，撤权后仍可能接受29s。TTL 必须不超过 token 剩余有效期与业务撤权 SLA 中的较小值。禁用用户与撤销刷新令牌是否同时使 AT inactive 取决于 AS 实现，不可假设 introspection 天生查本地业务权限。

容量例：每秒1000请求，在线 introspection 延迟40ms（教学假设，不是实测），若不缓存，Little's Law 平均约40个该阶段并发，AS 每秒1000查询。80%命中受控缓存，miss 200/s 时平均约8并发；缓存 TTL 延长则撤权延时增大。若风险操作要求5秒内撤权，不能选择30秒缓存后仍称达标。可本地验证 JWT + 关键状态变化在线检查；读低风险公开化数据与高风险写操作应用不同策略，但无法验证身份时绝不能匿名放行受保护动作。

| 方式 | 失败与成本 | 选择条件 |
|---|---|---|
| JWT 本地签名+claim 校验 | 密钥缓存、撤权滞后；AS暂时离线可能继续验证已知key | 撤权窗口可接受，规模大 |
| Introspection | 每次/缓存miss网络、依赖AS，网络超时非active=false证明但不能放行 | 需要集中实时状态且可保证容量 |
| JWT + 在线政策/短TTL | 组合故障与缓存一致性 | 高风险/动态本地角色变更 |
| sender-constrained token（mTLS/DPoP 等） | 需证明密钥持有并验证相应协议，部署更复杂 | 缩小 bearer 泄漏重放风险，不代替对象政策 |

“JWT 无法撤销”不准确：可加 deny-list jti、主体版本、在线状态、短 TTL 等；这些增加状态与故障边界。删除浏览器 token、撤销 refresh token 均不能自动令本地验签器拒绝仍有效的旧 AT。详见 §6、§7。

## 4. Spring Security 的请求链与最小 API 配置

### 4.1 请求怎样变成可信 Authentication

本章固定 Boot 3.5.0 Servlet stack（依赖 Spring Security 6.5.0；MVC 调度见[前一章请求模型](03-Spring-MVC、WebFlux与请求处理模型.md)）。安全链在 MVC DispatcherServlet 之前。DelegatingFilterProxy 是 Servlet 容器中的桥，委托给 Spring Bean springSecurityFilterChain（FilterChainProxy）；后者逐条匹配 SecurityFilterChain，选第一条适用链的 filters，非所有链合并。下面忽略不相关过滤器，仅展示相对关系（具体部署可通过 DEBUG 打印实际链）：

~~~text
Container FilterChain
 -> DelegatingFilterProxy
 -> FilterChainProxy（HttpFirewall + first matching SecurityFilterChain）
    -> SecurityContextHolderFilter（读取/延迟加载 context；finally clear）
    -> CORS / CSRF 等安全检查（配置决定）
    -> BearerTokenAuthenticationFilter（若有 Bearer 凭证）
         DefaultBearerTokenResolver -> BearerTokenAuthenticationToken (untrusted)
         AuthenticationManager / ProviderManager
          -> JwtAuthenticationProvider
           -> JwtDecoder (parse+verify+validate)
           -> JwtAuthenticationConverter
         -> JwtAuthenticationToken (authenticated, principal=Jwt, authorities)
         -> SecurityContextHolder set context / repository save as configured
    -> AnonymousAuthenticationFilter（仍未认证时填匿名）
    -> ExceptionTranslationFilter
    -> AuthorizationFilter (AuthorizationManager checks request)
 -> DispatcherServlet -> Controller -> method security -> business
 unwind: context cleared, response result
~~~

Authentication 对象有 principal、credentials、authorities、isAuthenticated 等，不能仅由调用方自己构造 authenticated=true 就信任；入站 client 字符串只进入未验证凭证 token。SecurityContextHolder 默认 MODE_THREADLOCAL；同一 worker 处理 R1 Alice 后再处理 R2 Bob，filter finally 清除确保 R2 不继承 Alice。STATELESS 的 Bearer 请求每次从 token 重新认证；RequestAttributeSecurityContextRepository 可在同一次请求 dispatch 间保存 context，不等于跨请求 Session。SecurityContextHolderFilter 负责加载和清除，若选持久会话模式，保存 context 需相应 repository 与显式保存机制；不能只 set ThreadLocal 就假设下次请求自动登录。

**并发推演：** T1 请求 Alice，submit(() -> service.read("O101")) 到线程池 T2。普通 ThreadLocal 不自动传播，T2 可能没有 Authentication；不能在 T2 无 context 时 default allow，更不能把线程池改成继承 ThreadLocal 就认为线程复用正确。需要明确委托的短期任务可用 DelegatingSecurityContextExecutor/ExecutorService 等包装，在执行前设置捕获 context，结束清除/恢复，且避免跨用户共享可变 context；长时作业应保存合法机器/用户授权上下文并在执行时重新验证权限，不无限复用登录时的快照。WebFlux 使用 Reactor Context/ReactiveSecurityContextHolder，不应复制 Servlet ThreadLocal 逻辑。

多条链的具体匹配：

~~~text
@Order(1) securityMatcher("/api/**"): STATELESS, Bearer, API errors
@Order(2) no securityMatcher: browser chain, oauth2Login, session, CSRF
~~~

GET /api/orders/O101 只进链1；即使用户持有 BFF Cookie，也不会再进入链2 获授权。GET /login 进链2。若将 catch-all 链设 @Order(1)，后续 API 链永远不可达；若只配 /api/** 而无其他链，非匹配路径无这些安全 filters（不是自动 deny）。链级 securityMatcher 决定是否参与；链内 requestMatchers 决定授权 policy，前序匹配优先。配置统一 catch-all 或显式拒绝，覆盖 actuator/management 独立端口时还需核查其实际上下文。自定义 Filter bean 若同时被 Boot 容器自动注册和 addFilterBefore 加入安全链，可能双执行/顺序错；需要禁用容器独立注册或只在一个明确位置安装。

ExceptionTranslationFilter 把下游 AuthenticationException 或匿名主体 AccessDeniedException 转给 AuthenticationEntryPoint；认证主体 AccessDeniedException 走 AccessDeniedHandler。Bearer filter 自身验证失败通常直接调用失败入口，不依赖下游 ExceptionTranslationFilter。公开端点 permitAll 仍会经过存在的认证 filters，如有坏 bearer 可先失败。对于 RFC 6750 Bearer API：缺凭证/invalid_token 一般401 + WWW-Authenticate: Bearer（无效 token 可带 error=invalid_token），已认证却 scope 不足一般403（insufficient_scope，可按配置/header 行为）；部分 malformed request 可能400 invalid_request，不能把所有失败都简化成403。浏览器会话的入口往往是302登录，不应返回给机器 API HTML 作为成功响应。

### 4.2 一个明确限定的 Bearer-only API 示例

保留原始最小链并强化约束。使用 spring-boot-starter-web、spring-boot-starter-oauth2-resource-server、spring-boot-starter-security（starter 传递依赖可涵盖），只接收 Authorization: Bearer，不启用 formLogin/HttpBasic/oauth2Login、Cookie token 提取或 Session 认证。若其他应用需要 BFF 登录，使用另一条明确隔离的链或独立服务 (§6)。下面 Java 源按文件 ApiSecurity.java，假定 issuer 按 §3.1 提供 typ=JWT/token_use=access，JWT 采用 RS256；不将真实域名/secret 写代码。

~~~java
package example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.core.OAuth2Error;
import org.springframework.security.oauth2.core.OAuth2TokenValidator;
import org.springframework.security.oauth2.core.OAuth2TokenValidatorResult;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.web.SecurityFilterChain;

@Configuration(proxyBeanMethods = false)
@EnableMethodSecurity
public class ApiSecurity {
    @Bean
    OAuth2TokenValidator<Jwt> accessTokenContract() {
        return jwt -> {
            boolean valid = jwt.getExpiresAt() != null
                && "access".equals(jwt.getClaims().get("token_use"))
                && jwt.getSubject() != null && !jwt.getSubject().isBlank();
            return valid ? OAuth2TokenValidatorResult.success()
                : OAuth2TokenValidatorResult.failure(
                    new OAuth2Error("invalid_token", "access token contract failed", null));
        };
    }

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable()) // only this explicit bearer-only model
            .authorizeHttpRequests(r -> r
                .requestMatchers(HttpMethod.GET, "/public/status").permitAll()
                .requestMatchers("/api/orders/**").authenticated()
                .anyRequest().denyAll())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .build();
    }
}
~~~

~~~properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://id.example.invalid
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=https://id.example.invalid/jwks
spring.security.oauth2.resourceserver.jwt.jws-algorithms=RS256
spring.security.oauth2.resourceserver.jwt.audiences=orders-api
~~~

Boot 3.5.0 OAuth2ResourceServerJwtConfiguration 源码：jwk-set-uri 直接构建 NimbusJwtDecoder，使用 jws-algorithms 配置；同时保留 issuer validator、默认 timestamp 等、非空 audience 配置及额外 OAuth2TokenValidator<Jwt> Bean。audiences 多值为至少一个交集，不是必须全匹配。默认的 iss 不能替代 audience。使用 issuer-uri only 的分支以 SupplierJwtDecoder 延迟真正创建 decoder/discovery 至 JWT 请求；仅配置 jws-algorithms 时须核实该分支实际算法选择，故本例显式 JWKS URL。jwk-set-uri 不会移除对已配置 issuer 的检查，也不等于完全无网络：首次/缓存缺失仍需取 JWKS。域名需真实受信任 HTTPS 配置，本章不访问。

自定义 JwtDecoder Bean 时 Boot 的 decoder 自动装配回退，额外 validator、audiences、issuer 属性不能假定自动生效，必须显式组合：

~~~java
// Alternate example for an AS following RFC 9068, one permitted client:
NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSetUri(trustedJwksUri)
    .jwsAlgorithm(SignatureAlgorithm.RS256)
    .validateType(false)
    .build();
decoder.setJwtValidator(JwtValidators.createAtJwtValidator()
    .issuer(trustedIssuer).audience("orders-api").clientId("orders-web").build());
~~~

这是替代方案片段，不与前面的 Bean 混用。6.5 createAtJwtValidator 要求 typ、exp、sub、iat、jti、iss、aud、client_id validator；上例固定 client_id，如允许多个客户端需显式 allowlist validator；validateType(false) 将 Nimbus 的 type 判断交给严格 profile validator，不是说可以删除 type 校验。额外的 mTLS/sender-constrained 检查、本地 actor 类型政策、时间与用途约束按需要组合，不能盲目替换掉所需默认验证器。对于普通 JWT 自定义 audience，应组合 JwtValidators.createDefaultWithIssuer 与 require exp/aud/use 的独立 validators。

以此配置且已实现 §5 的 Controller/Service，初始对象固定为 §1：

| 请求 | 凭证/动作 | 响应 |
|---|---|---|
| GET /public/status | 无 token，定义返回健康简要信息 | 200 |
| GET /public/status | 无效签名 bearer | 401（过滤器先失败） |
| GET /api/orders/O101 | 无 token | 401 |
| GET /api/orders/O101 | 正确签名，aud=reports-api | 401 |
| GET /api/orders/O101 | aud 正确，无 order:read | 403（service） |
| GET /api/orders/O101 | Alice/A，有 order:read | 200，O101 |
| GET /api/orders/O102 | 同样 token，其他所有者 | 403 |
| GET /admin/secret | 有效 Token | 403（denyAll） |
| GET /api/orders/O101 | 只有浏览器旧 JSESSIONID | 401（此链不读取登录会话） |

没有声明 Controller 的 /public/status 不能凭 permitAll 自动获得200；这里假定 §11 补齐 Controller。一个路径可能经 ERROR/FORWARD dispatch 再授权，生产需显式决定这些 dispatch 类型以及稳定错误映射；不要将所有 ERROR 路径设为无条件公开后返回敏感堆栈。

### 4.3 CORS、预检与认证的区别

CORS 是浏览器执行的跨来源访问约束，不是服务端身份。origin = scheme + host + port。例 React https://ui.example.invalid 请求 https://api.example.invalid/api/orders/O101，带 Authorization 头，浏览器通常先发 OPTIONS preflight（无 bearer）：

~~~http
OPTIONS /api/orders/O101 HTTP/1.1
Origin: https://ui.example.invalid
Access-Control-Request-Method: GET
Access-Control-Request-Headers: authorization
~~~

若请求合法，CorsFilter 在认证前处理，响应允许该 origin/method/header；浏览器再发带 bearer 的真正 GET，仍需 JWT/对象授权。如果 CORS 在认证后且 OPTIONS 被要求 bearer，preflight 可能401，真实 GET 根本未发生。配置示例可加 .cors(Customizer.withDefaults()) 并提供 CorsConfigurationSource：

~~~java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration c = new CorsConfiguration();
    c.setAllowedOrigins(List.of("https://ui.example.invalid"));
    c.setAllowedMethods(List.of("GET", "POST", "OPTIONS"));
    c.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    c.setAllowCredentials(false); // bearer-only, no browser ambient credentials
    c.setMaxAge(600L);
    var source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", c);
    return source;
}
~~~

此片段使用 java.util.List 和 org.springframework.web.cors 包。若 origin 改 evil.example.invalid，浏览器不得进行被拒的预检后请求；但是非浏览器客户端仍可直接请求 API，且某些简单跨站请求可能直接送到服务器并只禁止读取响应。Cookie/BFF 需额外 CSRF。不能用 allowCredentials=true 与通配来源放开所有 Cookie 读取；配置信任的实际 origin，CORS 层不替代授权。

## 5. 方法级鉴权与防 IDOR：权限必须落到这一条数据

### 5.1 原注解的完整语义

原有规则“hasAuthority('order:read') and @access.canRead(#orderId)”只有在 authority 映射、access Bean、参数名发现和方法安全均正确时才成立。@EnableMethodSecurity 需要显式启用；仅引入 Security Starter 不保证它已经启用。

IDOR（不安全的直接对象引用）是攻击者替换订单 ID 等引用，访问无权访问的对象。UUID 难猜可降低枚举效率，但知道别人的 UUID 后仍不能访问，真正保护是授权查询。

下面以 JWT 已通过请求链验证为前提，展示“动作权限 + 数据范围”实现。代码按类拆到 example.order 包；权限注解使用 SCOPE_ 约定。为避免编译器参数名影响 SpEL，不依赖 #orderId 表达式，直接在查询时绑定可信身份。

~~~java
package example.order;

import java.util.Optional;
public interface OrderReader {
    Optional<OrderView> findVisible(
        String issuer, String tenant, String subject, String orderId);
}
~~~

~~~java
package example.order;

public record OrderView(String id, String state) {}
~~~

~~~java
package example.order;

import java.util.Objects;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Service;

@Service
public class OrderQueryService {
    private final OrderReader orders;

    public OrderQueryService(OrderReader orders) {
        this.orders = orders;
    }

    @PreAuthorize("hasAuthority('SCOPE_order:read')")
    public OrderView read(String orderId) {
        Authentication auth = SecurityContextHolder.getContext()
            .getAuthentication();
        if (auth == null || !(auth.getPrincipal() instanceof Jwt jwt)) {
            throw new AccessDeniedException("unsupported principal");
        }
        String tenant = jwt.getClaimAsString("tenant_id");
        String subject = jwt.getSubject();
        if (tenant == null || tenant.isBlank()
                || subject == null || subject.isBlank()
                || jwt.getIssuer() == null) {
            throw new AccessDeniedException("identity context missing");
        }
        Objects.requireNonNull(orderId, "orderId");
        return orders.findVisible(jwt.getIssuer().toString(),
                tenant, subject, orderId)
            .orElseThrow(() -> new AccessDeniedException("order not accessible"));
    }
}
~~~

OrderReader 是必须实现的持久化契约，不是假装已有数据库实现。其查询必须同时约束订单 ID、可信发行方/租户和所有者映射，例如把 tenant_id 与 owner_subject 条件放入 WHERE，不能先按 ID 取任意订单再忽略这些参数。数据库 tenant/owner 数据与令牌标识的映射须有可信创建/同步流程；签名通过也不表示任意 issuer 自定义的 tenant_id 都是本系统授权命名空间。

代码从已认证 SecurityContext 获取主体，不让调用方通过方法参数任意冒充 Jwt。缺失租户/主体拒绝，不默认给一个“公共租户”。读不到与无权读使用统一外部行为可以减少存在性泄露；生产可选择经设计的 403 或隐藏存在性的 404，需统一映射，不把此处异常消息原样当公众诊断。

若使用 @access.canRead，必须让它真正查询归属、租户、授权记录；写操作还需处理检查与修改之间的竞态。例如检查后订单已被转移给别人，后续更新不能仍按过时判断写入。可在同事务通过条件更新、合适锁/版本和不变量约束把授权条件与动作协调，必要时重新检查。单独一个布尔权限函数不提供数据库原子性。

### 5.2 代理绕过、批量操作与默认拒绝

方法安全通常通过 Spring AOP 代理执行。同类内部 this.read、直接 new 对象、未受管理入口可能绕开拦截。调用方应经受保护服务 Bean，关键数据条件也在持久化契约中约束；不能仅靠 Controller 没暴露那个方法就认定没有绕路。

批量查询、导出、搜索、关联加载与计数接口都要按租户/权限范围执行。只保护 GET /orders/{id} 却让导出接口输出全部订单，等于侧门仍开着。先读所有数据再 @PostFilter 过滤，可能泄露计数、消耗大量资源并破坏分页；优先数据库限定范围。

跨租户管理员不应因 role 名称含 admin 就绕过所有租户。必须显式定义其可管理范围、是否需要提升认证强度、哪些动作记录审计。服务账号、最终用户和紧急账号应分开策略，权限政策应能解释每次允许的原因。

## 6. Session、CSRF、XSS 与 BFF 的实际取舍

### 6.1 CSRF 利用的是浏览器自动携带凭证

Cookie Session 模式下，浏览器会按 Cookie 规则自动附带会话凭证。攻击者可诱导浏览器向受害网站发起改变状态的请求，即使攻击者读不到响应也可能造成修改，这就是 CSRF 的关键。GET 应保持安全语义，不用 GET 执行删除或转账；不安全方法应验证与会话/请求关联的 CSRF 保护，并配合来源检查等措施。

SameSite 限制某些跨站 Cookie 发送，但跨站不等于跨来源，业务跳转和子域等也有边界，不能只设置一个属性就删掉 CSRF 设计。HttpOnly 防脚本直接读 Cookie，Secure 限制 HTTPS 传输；它们不阻止恶意脚本在同站上下文发出合法认证请求。

显式 Bearer Header-only API 因浏览器不会自动替攻击页面填该应用持有的 Authorization 值，经典 CSRF 风险不同。但如果 Bearer 放进自动发送的 Cookie，或仍接受 Session/Basic 认证，就必须重新分析。STATELESS 和 JSON 请求体都不是自动免疫证明。

### 6.2 XSS 与 Token 存储没有万能解

XSS（跨站脚本）让攻击代码在站点权限中运行。localStorage 中 Token 可被脚本读走，长期保存尤其扩大泄露窗口；内存保存降低持久暴露，但页面刷新、多个标签和刷新令牌管理更复杂，活动 XSS 仍可调用 API。

BFF（Backend for Frontend）让服务器持有 OAuth Token，浏览器只持不透明会话 Cookie。它减少 Token 暴露给 JavaScript 的机会，代价是服务器会话存储、横向扩展、CSRF 防护和代理容量。BFF 必须限制代理目标和可调用操作，不能成为拿着用户 Token 的任意 URL 转发器。

不论选哪种，都需要输出编码、限制危险 HTML、CSP 等减少脚本注入途径，保护依赖链和登录回调。HttpOnly 不是 XSS 修复工具。选择依据客户端类型、撤销目标、团队运维能力和风险，而不是声称某个存储方式绝对安全。

### 6.3 登录、刷新与退出的失败语义

登录成功后需要会话固定攻击防护，避免攻击者预设会话 ID 被沿用为已认证会话；优先使用框架受支持的 Session 管理。退出应使本地会话无效并清 Cookie，还要定义是否撤销 Refresh Token、是否结束身份平台 SSO 会话。三者不是同一动作。

Refresh Token Rotation 在刷新时替换令牌，配合重用检测识别被盗凭证；并发刷新可能让两个合法请求互相竞争，所以客户端/BFF 应协调刷新，服务端按平台明确的重用策略处理。不能因刷新失败就无限重试并扩大攻击或登录风暴。

Access Token 过期可按策略刷新后有限重试，403 通常不应通过反复登录修复权限不足。对于写请求，自动重放还要有幂等协议，不能让刷新后的重试重复执行支付。

## 7. 运营、故障与密钥轮换

### 7.1 最小权限、短期凭证与撤权目标

权限先按工作任务分配，避免全服务共用万能 scope。短期凭证减少长期泄露影响，但过短会增加刷新、时钟和身份平台依赖，应衡量安全窗口与可用性。业务权限变化若只存在 Token 中，会直到过期或在线状态检查才体现，离职停权时必须明确这段延迟。

Workload Identity、密钥托管和自动轮换减少静态凭证复制。权限变更要有 Owner、审批、期限和回收机制；临时访问到期自动收回比依赖人记住更可靠。不要为便于排障授予所有工程师长期生产管理员。

### 7.2 正常轮换与密钥泄露是不同事件

正常公钥轮换通常先发布新公钥，再用新私钥签发，保留旧公钥覆盖仍有效旧 Token 与合理传播延迟，最后移除旧钥。资源服务器需要受控缓存与刷新，未知 kid 不应触发无上限网络请求，否则攻击者可放大发现/公钥服务负载。

私钥泄露时，继续接受旧钥意味着攻击者可能继续伪造。需按应急流程停止信任泄露钥、处理缓存、撤销受影响凭证并准备重新认证，不能为避免少量 401 一直保留旧钥。安全与可用性的冲突要事前演练。

身份平台不可用时，已有缓存公钥可能允许部分 JWT 继续本地验证；新密钥、首次发现或在线 introspection 仍可能失败。不能假设“JWT 永远不依赖身份平台”，也不能在公钥获取失败后跳过验签。对于未能验证的凭证，应拒绝并返回受控错误，避免泄露内部连接细节。

### 7.3 审计、指标与 Break-glass

审计记录主体标识、可信租户、动作、目标、允许/拒绝、政策版本、时间和关联 ID，保护写入完整性并限制查看权限。不要记录完整 Token、Authorization Header、Refresh Token、密码或客户端 secret；排障使用不泄密的标识和受控采样。用户 ID/订单号也不应作为无限基数监控标签。

监控区分签名失败、过期、错误 audience、缺 scope、对象政策拒绝、身份平台延迟和密钥刷新失败；公众响应保持克制，内部诊断保留原因。大量 403 可能是正常缺权、配置错误或枚举攻击，需要结合行为和部署变更，不立即把全部失败当攻击。

Break-glass 是紧急情况下受控提升权限的通道，应独立身份、强认证、短时授权、范围限制、即时告警与事后复核。它不是藏一个永久超级密码。紧急恢复后必须撤销提升并检查审计，避免应急路径成为长期后门。

## 8. 事故推演：验签成功，为何仍然泄露订单

教学场景：API 接受企业发行方签名的所有 JWT，只判断 ROLE_USER。攻击者拿到面向报表服务的 Token，并替换订单 ID，成功读到其他租户订单。

这里至少有两处独立缺口：缺 audience 使发给别的资源的授权被错误使用；缺订单/租户政策使一般用户能读任意对象。仅换签名密钥不能修复它们。立即限制受影响入口与权限路径，修复受众验证和带数据范围的查询，再核查访问记录确定影响范围。

回归不能只测“正常用户登录成功”。应准备相同 issuer、不同 audience 的有效签名 Token，确认拒绝；准备同 audience 与 scope、不同租户/所有者，确认不能读取；检查批量、导出、缓存键和内部服务入口。缓存也必须包含授权范围或采用安全的数据缓存策略，不能把 A 的响应按订单 ID 缓存后直接发给 B。

如果权限先允许、随后账号被禁用，本地 JWT 仍通过，则是撤权窗口设计问题，不应谎称验签故障。应按风险缩短有效期或引入在线状态，明确缓存失效和故障策略。事故复盘要把认证、令牌有效性和业务授权三层分别说明。

## 9. 面试完整回答与追问

### 9.1 “OAuth2 与 OIDC 有什么区别？”

可表达回答：“OAuth2 让客户端获得访问资源的委托授权，Access Token 面向资源服务器。OIDC 在其上增加最终用户身份层和 ID Token，客户端按协议验证认证结果。我会按角色区分客户端、授权服务器和 API，Web 登录采用授权码与 PKCE，API 验证自己的 audience 和 scope，再做对象授权。不能把登录 ID Token 当作 API 通行证。”

追问：“有 PKCE 还需要 secret 吗？”答案：public client 不能有效保密 secret；保密客户端仍按约定认证自己。PKCE 绑定这次授权码与 verifier，客户端认证证明客户端身份，防护目标不同，不能简单互相替代。

### 9.2 “JWT 验签成功还要检查什么？”

可表达回答：“验签只证明令牌未被未授权篡改且来自对应密钥。还要限制发行方、受众、算法、有效期和使用类型，映射 scope/authority，并执行资源归属与租户政策。公钥必须来自受信任配置，不能跟着 Token 中任意地址取。撤销与权限变化另有窗口，需要在安全目标中明确。”

追问：“为什么不全部 introspection？”答案：它提供集中状态检查，但增加延迟、身份服务容量和故障依赖，缓存又带来滞后。可按操作风险选择，不是绝对优于本地验证。

### 9.3 “怎样避免 IDOR？”

可表达回答：“我把动作授权和对象范围结合，身份与租户从可信认证上下文获取，查询/更新按资源 ID、租户和主体范围约束；角色管理员也只在明确范围内生效。方法安全保护服务入口，数据访问保护批量、导出和绕路场景。写操作还要协调授权检查与更新之间的竞态，测试同租户他人和跨租户访问。”

追问：“把 ID 换成 UUID 就安全吗？”答案：只能降低猜测效率，泄露链接、日志或正常分享后 ID 仍可获得。授权不应依赖资源引用不可知。

### 9.4 “BFF 是否解决所有前端安全问题？”

可表达回答：“BFF 减少 OAuth Token 暴露给脚本，但浏览器仍持会话 Cookie，需要 CSRF、Session 生命周期和严格代理目标。XSS 仍可能以用户身份发动作，所以还需输出处理、CSP 与依赖治理。它是在客户端暴露面与服务器状态成本间做取舍，不是安全免责层。”

追问：“REST API 为什么会有 CSRF？”答案：是否 REST 与是否自动携带凭证不同。Cookie/Session/某些浏览器认证即使不保存应用业务状态，也可能被跨站请求利用；要分析真实凭证传输方式。

## 10. 扫雷自测与完整推理答案

### 10.1 Token 能 Base64 解出用户名，是否证明有效？

不能。解码不验证签名、受众、发行方和时效，更不验证访问哪张订单。未经验证 claims 只能当不可信输入，不能用于选择任意密钥源或建立主体。

### 10.2 ID Token 与 Access Token 都有企业签名，能互换吗？

不能。它们的接收方、语义和验证规则不同。API 必须要求面向自身的 Access Token，登录客户端验证 ID Token；同样的签名只解决部分来源问题。

### 10.3 hasAuthority('order:read') 为什么拿着正确 scope 仍拒绝？

Spring 默认转换常生成 SCOPE_order:read，应核对 authority 映射，避免混淆 ROLE_ 与 SCOPE_。修正表达式或明确配置转换器，不能用放开全部路径掩盖映射错误。

### 10.4 关闭 Session 是否足以关闭 CSRF？

不是。必须确认端点不会接受浏览器自动携带的凭证，且没有 Cookie Bearer/Basic 等其他认证路径。本章关闭示例仅适用于限定的 Bearer Header-only API；BFF 与 Session 路径保持相应防护。

### 10.5 租户 ID 从 Header 取，与 Token 中相同就安全吗？

还要验证 Token 来源与该 claim 的可信契约，并验证主体确实属于该租户、资源也在该租户。Header 可作为用户选择，但不能单独授予身份；签名方也可能不具备任意本系统租户的授权权力。

### 10.6 在服务方法上写 PreAuthorize 为什么仍可能被绕过？

可能没启用方法安全、对象未由 Spring 管理或同类内部调用绕过代理。测试必须从实际 Bean 入口调用；关键查询和更新也要带可信数据范围，减少遗漏的破坏面。

### 10.7 删除 Refresh Token 后为何旧 Access Token 还能用？

已签发令牌若本地验证，只要签名、时效等仍有效便可能继续被接受。撤销 Refresh Token 主要阻止以后刷新；立即撤权需要额外状态机制或更短有效期，并处理缓存窗口。

### 10.8 身份平台宕机时可以临时忽略签名吗？

不能。这样把无法验证变成任意人可冒充。可以按事先政策使用仍可信的缓存公钥验证既有 JWT，但缺少必要证据时拒绝，并通过隔离、容量和受控错误提升可用性。

### 10.9 允许用户读订单后，后台转移了所有者，写操作还能直接继续吗？

不能依赖旧判断。授权与操作之间可能存在竞态；写入条件需与可信租户、所有权/版本及状态协调，必要时在事务内重新验证。一次布尔检查不能保证后续数据库状态未变化。

## 11. 验证矩阵与本次执行范围

验证分层进行。令牌层测试缺凭证、坏签名、未知/错误发行方、错误 audience、过期、尚未生效、缺 scope 和有效凭证；权限层测试同租户自己、同租户他人、跨租户、缺 tenant claim、管理员有限范围和机器主体。对拒绝场景同时断言响应体不包含目标数据及敏感信息，而不只检查状态码。

Spring 的 mock JWT 测试可验证 authority 与方法政策，但常会绕过真实密码学解码，不能证明签名验证器正确。需另用受控测试密钥和真实解码器测试签名、算法、时间与 audience，并验证应用自定义 Decoder 没覆盖默认校验。不要用真实生产 Token 做测试夹具。

浏览器路径测试 OAuth 回调状态、错误 verifier/nonce、严格 redirect_uri、CSRF 缺失/正确、Session 退出与并发刷新；API 路径测试不意外接受 Cookie 认证。覆盖所有安全链与 catch-all，测试 public 端点带无效 Token 的预期，检查导出/搜索/缓存/内部入口。

运营演练正常轮换、公钥服务不可用、未知 kid 洪峰、权限撤销和紧急提升到期；验证故障时不误放行、审计无 Token、诊断指标能定位阶段。本章 Java 配置和服务代码**未实际编译或运行**，未执行真实身份平台与浏览器测试；已人工核对原主题覆盖、代码和权限约定、失败语义、Markdown 结构与官方版本资料。OrderReader 还需按项目实现与集成验证，示例不是可直接部署的完整身份系统。

## 12. 面试前速记

- 认证证明主体，OAuth 委托能力，OIDC 表达认证结果，对象政策决定这一条数据能否访问。
- Access Token 给 API，ID Token 给客户端，Refresh Token 给授权服务器；不能因都是 JWT 而互换。
- PKCE 绑定授权码与 verifier，不代替全部回调、客户端和浏览器保护。
- JWT 解码不等于验签，验签不等于受众正确，scope 不等于对象归属。
- 默认 authority 前缀要一致；方法安全需启用且经过代理，查询/更新要限制可信租户与主体。
- Cookie Session 与 BFF 需要 CSRF 设计，HttpOnly 不修复 XSS，CORS 不等于授权。
- JWT 本地验证与在线检查的取舍是延迟、可用性、撤销窗口和治理成本。
- 正常轮换保留兼容窗口，泄露密钥要应急撤信任；不得以可用性为由跳过验证。
- 所有拒绝路径、批量出口与内部调用都要测，审计永不输出 Token。

## 13. 一手来源与版本范围

来源用于核验与可选追溯，正文已解释必要概念与推理。Spring 示例固定在 Security 6.5 / Boot 3.5 系列，升级时重新验证默认行为与属性。

- [Spring Security 6.5：Servlet Architecture](https://docs.spring.io/spring-security/reference/6.5/servlet/architecture.html)
- [Spring Security 6.5：JWT Resource Server](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html)
- [Spring Security 6.5：Method Security](https://docs.spring.io/spring-security/reference/6.5/servlet/authorization/method-security.html)
- [Spring Security 6.5：CSRF](https://docs.spring.io/spring-security/reference/6.5/servlet/exploits/csrf.html)
- [RFC 9700：OAuth 2.0 Security Best Current Practice，2025-01](https://www.rfc-editor.org/rfc/rfc9700.html)
- [RFC 7636：PKCE](https://www.rfc-editor.org/rfc/rfc7636.html)
- [RFC 7662：Token Introspection](https://www.rfc-editor.org/rfc/rfc7662.html)
- [OpenID Connect Core 1.0，Errata Set 2](https://openid.net/specs/openid-connect-core-1_0.html)

- [RFC 6749：OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749.html)
- [Spring Security 6.5.0：授权请求解析器](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/DefaultOAuth2AuthorizationRequestResolver.java)
- [Spring Security 6.5.0：PKCE customizer](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/web/OAuth2AuthorizationRequestCustomizers.java)

- [FilterChainProxy.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/FilterChainProxy.java)
- [SecurityContextHolderFilter.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/context/SecurityContextHolderFilter.java)
- [ExceptionTranslationFilter.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/access/ExceptionTranslationFilter.java)
- [BearerTokenAuthenticationFilter.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/web/authentication/BearerTokenAuthenticationFilter.java)
- [JwtAuthenticationProvider.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/authentication/JwtAuthenticationProvider.java)
- [JwtGrantedAuthoritiesConverter.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/authentication/JwtGrantedAuthoritiesConverter.java)
- [JwtTimestampValidator.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtTimestampValidator.java)
- [NimbusJwtDecoder.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/NimbusJwtDecoder.java)
- [JwtValidators.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtValidators.java)
- [OAuth2ResourceServerJwtConfiguration.java（固定版本源码）](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/security/oauth2/resource/servlet/OAuth2ResourceServerJwtConfiguration.java)
- [build.gradle（固定版本源码）](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-dependencies/build.gradle)
- [RFC 9068：JWT access token profile](https://www.rfc-editor.org/rfc/rfc9068.html)
- [RFC 8725：JWT BCP](https://www.rfc-editor.org/rfc/rfc8725.html)
- [RFC 7519：JWT](https://www.rfc-editor.org/rfc/rfc7519.html)
- [RFC 6750：Bearer token](https://www.rfc-editor.org/rfc/rfc6750.html)
- [Spring 6.5 Opaque token](https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/opaque-token.html)
- [Spring 6.5 CORS](https://docs.spring.io/spring-security/reference/6.5/servlet/integrations/cors.html)
