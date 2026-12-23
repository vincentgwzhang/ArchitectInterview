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
浏览器（不可信输入） --授权跳转--> IdP/Authorization Server（认证、发令牌）
        |                              | issuer / JWKS / TLS 信任
        v                              v
Client（BFF 持AT；SPA可作为public client直接持AT）
        | Authorization: Bearer AT
        +-------> Gateway ------> Orders API（资源服务器）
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
t0  Browser -> BFF    GET /oauth2/authorization/corp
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
 "scope":"openid order:read","id_token":"ID101-demo-placeholder","refresh_token":"R101-demo-placeholder"}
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

~~~java
// BFF http config fragment, ClientRegistrationRepository clients is injected
var resolver = new DefaultOAuth2AuthorizationRequestResolver(
    clients, "/oauth2/authorization");
resolver.setAuthorizationRequestCustomizer(
    OAuth2AuthorizationRequestCustomizers.withPkce());
http.oauth2Login(login -> login.authorizationEndpoint(
    endpoint -> endpoint.authorizationRequestResolver(resolver)));
~~~

两种 API 分别所属 org.springframework.security.oauth2.client.web；ClientRegistrationRepository 在 org.springframework.security.oauth2.client.registration。此片段只用于 authorization-code BFF，不加到 §4 的 bearer-only RS。实际 provider 需按注册的客户端支持 PKCE；代码未运行。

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

若 4 个 job 共用同一 secret，泄露一处无法定位原始机器，也无法单独吊销其他 Job 的授权；独立注册并缩小 scope 后影响边界仅该工作负载。Kubernetes service account 或云 workload identity 使用平台可信证明获得短期凭据（平台必须限制哪类 workload 可向哪个 AS 兑换何种 audience/权限），不是任意 Pod 自带管理员能力。不把 SPA 的 JS bundle 里所谓 client_secret 当秘密；native client 同理。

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
 "token_use":"access","principal_type":"user","tenant_id":"A","scope":"order:read"}
~~~

时间值是教学用 Unix 秒刻度，实际应使用当前 epoch 秒（JWT NumericDate，不是 Java millis）。本例额外要求供应商契约 token_use=access，用户订单服务使用 principal_type=user（机器约定为 workload）；两者均不是 OAuth/OIDC 的标准字段。不能在未确认契约时把该自定义字段套到其他 IdP。对象结构：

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

hasAuthority("SCOPE_order:read") 精确匹配；hasRole("ADMIN") 默认匹配 ROLE_ADMIN。统一使用裸角色名：方法 SpEL 的 SecurityExpressionRoot 会避免重复已有 ROLE_ 前缀，但请求 DSL 的 AuthorityAuthorizationManager.hasRole("ROLE_ADMIN") 会拒绝参数，不能把两个 API 的细节混用。自定义角色映射应定义可信 claim 的类型、前缀及允许值；不将所有 claim 字符串变成管理员。不同 issuer 的 claim 语义未必相同，先归一化，再执行本地 RBAC/数据政策。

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

IDOR（Insecure Direct Object Reference）或 BOLA（Broken Object Level Authorization）是访问接口只校验身份/动作，却未验证指定对象是否属于允许范围。§1 中 Alice 访问 /api/orders/O102 没有任何签名错误，仍应被拒绝。举例：将 O102 换成随机 UUID 只能降低猜测概率，别人从分享链接或日志得到 UUID 后一样可以请求，不能把不可猜测当授权。

Spring Method Security 将注解转为 Advisor/MethodInterceptor。@EnableMethodSecurity（默认启用 pre/post annotations）注册对应方法安全组件；没有该注解/等价配置时，单纯依赖 starter 不会自动实施这些策略。

~~~text
Caller -> Spring proxy -> AuthorizationManagerBeforeMethodInterceptor
                           -> PreAuthorizeAuthorizationManager
                           -> SpEL evaluation context:
                              Authentication supplier + method invocation
                              (authentication, principal, args, bean resolver)
                         Allow -> proceed target method
                         Deny  -> AccessDeniedException（默认不执行 target）
                      <- target result
           AuthorizationManagerAfterMethodInterceptor (if @PostAuthorize)
                         Allow -> return result
                         Deny  -> do not return result
~~~

原规则 @PreAuthorize("hasAuthority('order:read') and @access.canRead(#orderId)") 需要四个条件：真实 authority 名、@Component("access") 的 policy Bean、参数名可解析、调用经过代理。默认 JWT 名为 SCOPE_order:read。#orderId 可通过 Java 编译 -parameters、@P("orderId") 等参数发现机制（项目需验证）取得，不应该假定任意编译产物都保留源代码参数名。and 短路：scope 不匹配时不会调用 policy Bean。

| 注解 | 时点 | 适合 | 陷阱 |
|---|---|---|---|
| @PreAuthorize | 方法执行前 | 动作/输入参数/政策判断 | self-invocation 绕过；方法内 DB 状态仍可能变化 |
| @PostAuthorize | 方法返回后 | 基于返回对象的判断 | 方法已经执行，不能防止写/远端副作用；事务拦截器顺序影响何时 commit |
| @PreFilter | 执行前过滤输入集合/数组等 | 明确允许部分处理时 | 静默删掉元素可能违反原子批量契约，集合可能不可修改 |
| @PostFilter | 执行后过滤返回集合等 | 小规模、明确结果语义 | 已取出全部数据，分页/计数/日志泄露和性能开销 |
| @Secured / @RolesAllowed | 角色规则 | 简单角色限制 | 需按 EnableMethodSecurity 配置 securedEnabled/jsr250Enabled；不自动支持任意 SpEL |

若将 @PostAuthorize("returnObject.owner == authentication.name") 加到退款写方法，外部系统可能已完成支付才拒绝返回值；即使数据库事务能回滚，也撤不回远程扣款。不要用 post check 保护有副作用动作。多个不同注解以及类/方法规则的组合按框架匹配语义执行；用实际代理 Bean 做集成测试而非只看注解。关键写条件必须在数据访问边界再次保证。

### 5.2 一个 JWT 用户读取服务及实际数据权限 SQL

以下保留并深化原有 OrderReader/OrderView/OrderQueryService。示例用单 issuer 下的业务数据，扩展到多个 issuer 时每个外部身份都须先映射到经验证的内部主体。为避免 SpEL 依赖参数名，注解只检查 scope，数据查询统一检查有效成员关系和所有者/管理员。此处角色来自数据库 membership，而非 token 自报 role；业务读管理员分支不是给所有管理员通配。

~~~java
package example.order;
import java.util.Optional;
public interface OrderReader {
    Optional<OrderView> findVisible(String issuer, String tenant,
                                   String subject, String orderId);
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
        var auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth == null || !auth.isAuthenticated()
                || !(auth.getPrincipal() instanceof Jwt jwt)) {
            throw new AccessDeniedException("unsupported principal");
        }
        Object tenantClaim = jwt.getClaims().get("tenant_id");
        String subject = jwt.getSubject();
        if (!"user".equals(jwt.getClaims().get("principal_type"))
                || !(tenantClaim instanceof String tenant) || tenant.isBlank()
                || subject == null || subject.isBlank() || jwt.getIssuer() == null) {
            throw new AccessDeniedException("identity context missing");
        }
        Objects.requireNonNull(orderId, "orderId");
        return orders.findVisible(jwt.getIssuer().toString(), tenant, subject, orderId)
            .orElseThrow(() -> new AccessDeniedException("order not accessible"));
    }
}
~~~

只接受经过本章 JWT resource server 建立的 Authentication，不让任意调用者直接传某个 Jwt 对象冒充主体。这个服务适用于人类 user token 的明确发行契约：只接受 AS 已验证的 principal_type=user 与 String tenant_id，客户端不能自行请求任意 principal_type。若实际 AS 不提供这种 claim，应先建立兼容的可信用户/机器分类契约，不可无条件默认为 user；不能把 client_id 当业务用户。机器 subject 不应被注册成人类 membership。Opaque token 模式应由可信 OAuth2AuthenticatedPrincipal 转换成规范业务身份，而非强制 cast Jwt。

实际持久层最小表（PostgreSQL 16 或本章 SQLite 逻辑实验相同基础谓词；生产应有 FK、适合的状态约束、同名主体隔离与索引）：

~~~sql
CREATE TABLE membership (
 issuer varchar(200) NOT NULL,
 tenant_id varchar(40) NOT NULL,
 subject varchar(80) NOT NULL,
 role varchar(20) NOT NULL,
 active boolean NOT NULL,
 PRIMARY KEY (issuer,tenant_id,subject)
);
CREATE TABLE orders (
 order_id varchar(40) PRIMARY KEY,
 tenant_id varchar(40) NOT NULL,
 owner_issuer varchar(200) NOT NULL,
 owner_subject varchar(80) NOT NULL,
 state varchar(20) NOT NULL,
 version bigint NOT NULL
);
~~~

membership 中有 (I,A,alice,MEMBER,true)、(I,A,bob,MEMBER,true)、(I,A,mary,ADMIN,true)、(I,A,fin,FINANCE,true)，其中 I=本章 issuer。另设 B 真实成员以业务流程维护；O201 的 owner 不能因 Alice 的 A membership 得到 B 权限。读 SQL 将角色检查与订单行绑定，使用参数化 SQL 防止把 orderId 当 SQL 语法：

~~~sql
SELECT o.order_id, o.state
FROM orders o
JOIN membership m ON m.tenant_id=o.tenant_id
WHERE o.order_id=:orderId AND o.tenant_id=:tenant
  AND m.issuer=:issuer AND m.subject=:subject AND m.active=true
  AND (m.role='ADMIN'
       OR (o.owner_issuer=m.issuer AND o.owner_subject=m.subject))
~~~

这个 OR 对的是有效本地管理员，不能把角色字符串从请求拼进去。即使 Mary 是 A 管理员，JOIN 与 WHERE 的 tenant 条件仍把 B 排除。如果要给 FINANCE 更严格的读取范围，应明确独立 policy，本示例 finance 非 ADMIN 仍只能读本人订单。实现 OrderReader 的一个实际 Spring JDBC 版本（需要 spring-boot-starter-jdbc 和 DataSource；用 JdbcClient 参数绑定）：

~~~java
package example.order;
import java.util.Optional;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

@Repository
public class JdbcOrderReader implements OrderReader {
    private final JdbcClient jdbc;
    public JdbcOrderReader(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Override
    public Optional<OrderView> findVisible(String issuer, String tenant,
                                          String subject, String orderId) {
        return jdbc.sql("""
            SELECT o.order_id,o.state FROM orders o
            JOIN membership m ON m.tenant_id=o.tenant_id
            WHERE o.order_id=:orderId AND o.tenant_id=:tenant
              AND m.issuer=:issuer AND m.subject=:subject AND m.active=true
              AND (m.role='ADMIN'
                   OR (o.owner_issuer=m.issuer AND o.owner_subject=m.subject))
            """).param("orderId",orderId).param("tenant",tenant)
            .param("issuer",issuer).param("subject",subject)
            .query((rs,n) -> new OrderView(rs.getString(1),rs.getString(2)))
            .optional();
    }
}
~~~

PRIMARY KEY 保证同一 identity-tenant 仅一 membership 行，order_id 也唯一，optional() 才能可靠表示0/1行。缺身份不降级成“默认公共租户”。业务可统一返回403或404 以减少资源存在性泄露，本例选403，无权与不存在都不返回对象；异常、日志与缓存同样不应显露另一租户数据。接口映射见 §11。

### 5.3 代理绕过、批量操作与默认拒绝：检查与使用之间的竞态（TOCTOU）

原来的布尔 @access.canRead(#orderId) 如果只用于 read 方法，可用于提示或拒绝，但如果用于修改，必须解决 time-of-check-to-time-of-use。初始 O101=(A,alice,OPEN,v3)，T1 读到可取消并返回 true；T2 把订单转让给 Bob 并提交 v4；T1 再执行裸 UPDATE orders SET state='CANCELLED' WHERE order_id='O101'，可能错误取消他人的订单。即使 T1 的 Java 线程拥有正确 token，权限检查仍陈旧。

本地取消规则：普通所有者、有效 membership、order:cancel、同租户、OPEN、期望版本。让业务 Service 的动作权限与一条条件写组成最终决策：

~~~sql
UPDATE orders o
SET state='CANCELLED',version=version+1
WHERE o.order_id=:id AND o.tenant_id=:tenant
  AND o.owner_issuer=:issuer AND o.owner_subject=:subject
  AND o.state='OPEN' AND o.version=:expectedVersion
  AND EXISTS (
      SELECT 1 FROM membership m
      WHERE m.issuer=:issuer AND m.tenant_id=:tenant
        AND m.subject=:subject AND m.active=true
  );
~~~

Spring JDBC update() 返回行数；=1 表示本语句变更1行，必须实际 commit 后才通知成功；=0 可能不存在、无权、状态/版本变化等，不向未授权调用方泄露额外原因。T2 若先提交转让，T1 版本或 owner 不匹配返回0。T1 若先完成取消，再按业务规则规定转让是否可处理 CANCELLED；不能把 T2 后来的转让 retroactively 当 T1 越权。PostgreSQL READ COMMITTED 对目标行并发更新等待后重新评估 WHERE（具体见[事务与锁](04-Spring-Data-JPA、事务传播与连接池.md)）。但 EXISTS 读取另一个 membership 行有独立的快照语义：若必须保证撤权与任何在途写入严格顺序化，所有参与者还需共同锁 membership/授权版本、或者使用 SERIALIZABLE 等并发协议并重试；只写 EXISTS 不自动保证撤权即时线性化。明确业务约束是“每次 SQL 决策时有效”还是“撤权提交后绝无旧授权动作完成”。后者代价是重校验、锁与外部副作用协调。

代理反例：

~~~java
@Service
class ReportService {
    @PreAuthorize("hasAuthority('SCOPE_order:read')")
    public String protectedReport() { return "data"; }

    public String wrapper() { return this.protectedReport(); }
}
~~~

从其他 Spring Bean 调 reportService.protectedReport() 经代理判断；无 scope 时方法不执行。wrapper() 若没有授权注解且无类级 policy，调用 this 绕过代理，protectedReport 的注解不会拦截。这是教学反例，不是生产可用服务。应拆独立受保护 Bean 并经注入代理调用，或在 wrapper 作为真实入口加相同政策，并优先统一受限数据访问；禁止 new ReportService() 当受保护对象使用。JDK 动态代理/类代理可拦截的方法范围不同；private/final 方法、直接调用目标需警惕。相关 AOP 参见[IoC 与 AOP](01-IoC、DI、AOP、Bean生命周期与自动配置.md)。

批量/导出/计数：假设 A 有100订单，Alice 拥有3条，按第一页 limit=10 先无过滤查询取前10再 @PostFilter，可能只剩1条，页数/total=100 泄露他人数量且结果错误。先把 WHERE tenant/owner/membership 条件加入查询和 count，再做分页/排序；total=3。批处理请求 [O101,O102] 若要求原子，不能 @PreFilter 默默扔 O102 后成功，应该预检所有并在事务中保证一致性或明确逐项结果。缓存推荐优先缓存受控原始数据，输出每次重新授权；若缓存响应，至少包含可信 issuer/tenant/subject/授权版本与动作，撤权时失效，不能只以 orderId 做用户响应缓存。
## 6. Session、CSRF、XSS 与 BFF 的实际取舍

### 6.1 CSRF 利用的是浏览器自动携带凭证

CSRF（Cross-Site Request Forgery）与 XSS 不同：CSRF 不需要读响应，只要让受害者浏览器在不知道用户意图的情况下发出一条带浏览器自动凭据的修改请求。假设 BFF session ID S200 已认证 Alice，Cookie Host=orders.example.invalid、Secure、HttpOnly、SameSite=Lax。站点的 POST /orders/O101/cancel 接受表单。比较条件：

| 浏览器来源、动作 | Cookie 行为（现代通常语义） | 为什么仍需政策 |
|---|---|---|
| Alice 在 orders 页正常 POST | 自动发送 S200 | 需要 CSRF token 验证请求意图、再验证订单 |
| 跨站页面 POST 到 orders，Lax | 通常不发送该 Cookie | 不能依赖所有 Cookie/same-site 情况与浏览器兼容 |
| 同一 registrable domain 的不可信子域发向 orders | 可能 same-site 但不同 origin，匹配目标 Cookie 仍可能发送 | SameSite 不是 origin 级授权 |
| Lax 下跨站顶层 GET 导航 | 通常发送 S200 | 若 GET 执行取消，安全语义被破坏 |
| SameSite=None; Secure 的跨站请求 | 浏览器允许时可能发送 | 禁 third-party cookies 等另有浏览器策略；不证明 CSRF 安全 |
| Bearer-only API，需要 Authorization: Bearer AT | 恶意跨站脚本不能凭空得到 AT；浏览器不替它填自定义 header | 若 cookie/basic/其他 ambient credentials 也被接受则条件失效 |

Cookie 的 HttpOnly 阻止 JS 直接读该 Cookie，但浏览器仍按规则发送；Secure 限制安全传输，不等于认证意图。SameSite site 通常考虑 scheme + registrable domain，而 CORS origin 还区分 host/port；不同 origin 可能同 site。避免 GET/HEAD 等安全方法产生业务状态修改，不能靠 CORS 阻止普通表单提交。XSS 在目标源内执行，能读取页面中的 CSRF token 或发同源请求，CSRF token 不能修复 XSS。

Spring Security 6.5 CsrfFilter 默认保护非 GET/HEAD/TRACE/OPTIONS 等安全方法。默认 HttpSessionCsrfTokenRepository 把期望 token 放 session，CsrfTokenRequestHandler 将 token 暴露给页面并解析提交值；6.x 默认延迟加载与 XOR 掩码（BREACH 防护）意味着显示 token 可能每次不同但底层 secret 不必不同。不要把掩码后的字符串同原 token 文本直接比较；由库解码验证。Scenario：

~~~text
GET /orders/O101 -> session S200, 服务端生成 csrf secret C200
render <form ...> hidden _csrf=<request token> 或受控前端读取 token
POST /orders/O101/cancel + Cookie S200 + _csrf=<valid request token>
CsrfFilter -> load expected via repository -> resolve actual via handler
 -> constant-time compare with expected -> pass
 -> request authorization using loaded Authentication + business policy -> action
~~~

同一个 POST 不带 _csrf/header，或带另一 session 生成的 token -> CsrfFilter 默认403，目标 Controller 不执行，即使 Alice 的 Session 和 order:cancel 都正确。token 与 cookie 不是同一个东西；若 CSRF token 也只被浏览器自动发送且没有独立请求值，就没证明请求意图。Session 变更/认证/退出可能清旧 CSRF token，SPA 应按受支持方式重新取得；不能缓存永久 token。

客户端需要 JS 读取 CSRF token 时可由受控同源 endpoint 返回 token/headerName，或者 CookieCsrfTokenRepository.withHttpOnlyFalse()（仅 CSRF cookie 可由 JS 读取，Session Cookie 仍 HttpOnly）。默认 cookie XSRF-TOKEN/header X-XSRF-TOKEN；在 Spring 6.x SPA 还需处理 raw header 与 XOR masked token 的 request handler、延迟 token 加载，以及登录/退出后重新获取。不能仅设置 withHttpOnlyFalse 就认为所有 SPA CSRF 集成正确。最简同源服务端模板用默认 Session repo，不启用这个复杂组合。示例 BFF 另一部署：

~~~java
// separate BFF deployment or separate chain, not copy to bearer-only API
@Bean
SecurityFilterChain browser(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(r -> r.requestMatchers("/","/login/**",
                    "/oauth2/**").permitAll().anyRequest().authenticated())
        .oauth2Login(Customizer.withDefaults())
        .csrf(Customizer.withDefaults())
        .logout(Customizer.withDefaults())
        .build();
}
~~~

对 POST /logout，默认 CSRF 检查应保留；logout 成功后本地 session 无效，OIDC 单点退出和 token 撤销不同。表单需包含框架提供的 request token。上述 BFF 链不等同 §4 的 Resource Server；若二者同部署，必须为 API 匹配优先独立链，不要使用两个未限定 catch-all。Cookie 安全属性与 Session store/负载均衡需部署显式验证，例如 Boot 可配置 server.servlet.session.cookie.http-only=true、secure=true、same-site=lax（考虑实际授权回调 top-level GET/业务需求）。认证时框架通常调用 changeSessionId（Servlet3.1+ 的 session fixation 防护策略），防止已知匿名 ID 原封不动升级为认证会话。

### 6.2 XSS 与 Token 存储没有万能解

XSS 是不可信脚本在目标 origin 的权限内执行；可操作 DOM、读取 JS 可读 token 或发送带 Cookie 的同源动作。典型架构对照（具体威胁而非绝对安全排名）：

| 设计 | 登录后持有状态 | XSS / CSRF | 横向扩展与恢复 |
|---|---|---|---|
| SPA 把 AT 存 localStorage | 每个 origin 可长期读；刷新仍在 | 活动恶意脚本可读取并带走 token，Header-only API 降低经典 CSRF | 需要过期/多标签/刷新策略；退出清理仅本浏览器 |
| SPA AT 存内存 | 仅活动 JS runtime | 恶意脚本仍可调用 API/读取可达状态；页面关掉缩短持久暴露 | 刷新重建授权/状态；不擅自把 RT 写长期存储 |
| BFF | Browser S200 Cookie，BFF server store AT101/R101 | HttpOnly 减少 JS 直接读 token；同源 XSS 可通过 BFF 执行动作；Session 需要 CSRF | 多实例 Session/authorized-client store、刷新协调、代理下游负荷 |
| Native app | 平台安全存储 + 标准外部浏览器授权码PKCE | 平台威胁与浏览器 cookie 模式区别 | 应用不能保密通用 client secret，明确设备丢失撤销 |

BFF request path：Browser -> BFF /orders/O101 (Cookie + CSRF as needed) -> BFF 查 server session/authorized client -> BFF 对固定 orders-api 发 Authorization: Bearer AT -> API 独立检查 -> BFF 映射必要响应。BFF 绝不接受 browser 传 url=https://任意目标 来转发用户 token；使用固定 service route/host allowlist、仅允许业务所需 HTTP action、限制请求大小与 timeout。BFF server session store 若被窃取可能泄露大量持有 token，需要加密保护、最少访问权限和 TTL/清理。若两实例没有共享 authorized client/session store 且无合理 routing，用户命中另一台时可能丢登录态；使用受保护共享存储或合适的会话路由并设计失效恢复。UI 安全边界详见[前端安全](../../02-React与前端架构/04-前端工程化与质量/05-前端安全：XSS、CSRF、CSP、Token存储与依赖安全.md)。

选择示例：企业内部审批系统需要避免长期 bearer 暴露给浏览器，允许维护有状态 BFF，则服务器持 token 与短 session 更可控；公开多端 API 还支持 native/机器，则资源服务器保留严格授权码/机器 token 校验，不让 BFF Cookie 直接认证内部 API。不论架构，CSP、输出编码、禁不可信 HTML、防依赖注入、少暴露 Token 仍重要。HttpOnly 不是 XSS 修复。

### 6.3 登录、刷新与退出的失败语义

分开四个状态：IdP SSO session、BFF session、AT、RT。S200 登录成功后使用 AT1 与 RT1，AT1 exp=t300、RT1 还可刷新。t280 两个浏览器请求同时触发刷新：

~~~text
BFF A reads RT1 (generation=1) -> AS token endpoint -> accepts RT1
AS marks RT1 consumed and issues AT2 + RT2
BFF B also reads RT1 -> AS rejects old RT1 (invalid_grant)
AS may revoke whole refresh-token family if reuse detection triggers
BFF B must not overwrite newly stored RT2 with stale generation1
~~~

Refresh Token Rotation 是 AS 创建新刷新令牌并使旧令牌失效；public clients 的刷新令牌按 RFC9700 要采用 sender-constrained 或 rotation 等防重放机制；平台可规定有限并发宽限或发现重用就撤整个 family。不能假设所有实现行为相同，也不能只看 HTTP 成功判定以后一直可刷新。客户端/BFF 应 per authorized client/session 单飞（single-flight）刷新，跨实例用持久协调与 generation CAS，其他请求等待并重读新 token；写入失败/崩溃后不无限重试旧 RT。

正常重试的具体结果：AT1 到期收到401 invalid_token，BFF 若已有合法 RT，在总 deadline 内至多刷新并重试一次；若 RT invalid_grant 或用户会话失效，要求重新认证。403 表示校验已通过但授权不足，重复登录通常不会使所需 scope 自动出现，应提示缺权。修改类操作即使收到超时/401 也必须依据明确的“请求是否执行”语义和幂等键；不能无条件重放退款，尤其服务器已执行但网络响应丢失。参考[幂等性与错误模型](../03-API设计/03-API版本、向后兼容、幂等性与错误模型.md)。

| t=290 执行的动作 | 本地 Session S200 | AS SSO | AT1/RT1 |
|---|---|---|---|
| 删除 browser cookie | 浏览器失去 S200，server 可能仍有效 | 通常保留 | 缓存 AT/RT 可能仍有效 |
| 本地 invalidate session + 清 authorized client | S200 不能再用 | 不一定退出 | 已被他处持有的 AT1 仍可能有效 |
| RFC7009 revoke RT1 | 本地会话需相应更新 | 不必退出 | 阻止 RT1 继续刷新；AS 是否连带撤 AT 依实现 |
| OIDC RP-initiated logout（支持时） | 需本地同时清除 | 请求 OP 清 SSO session | 不是每个 AT 立即失效证明 |
| 禁用账户/撤权 | 策略决定何时失效 | AS 自身政策 | 本地 JWT 仍有有效窗口，需 §7 策略 |

退出需要清本地 Session、Cookie、authorized-client 存储，按策略撤 RT / 发 OP logout 通知并处理 AS 故障。IdP 不支持统一退出或网络失败时不能假称 SSO 已清；仍可本地退出并禁止再用本地凭据。登录/注销各接口避免把 Token 或 return URL 任意回传，避免 token 出现在 URL、历史和日志。

## 7. 运营、故障与密钥轮换

### 7.1 最小权限、短期凭证与撤权目标

先给撤权目标，不从 JWT 与 Session 的名词选择开始。Alice 的 AT101 在 t=1000 发放，exp=1300，权限 order:read；t=1010 IT 禁用 Alice。若订单服务只验证签名、issuer、aud、scope、timestamp（skew=60s），t=1200 请求仍可能通过；如果 §5 membership.active 在 t=1011 更新 false，之后普通查询即使 token 本身有效也返回0行，业务访问拒绝。已有长事务、缓存结果、已授权的流式响应仍需单独考虑撤权语义。

| 机制 | 数据状态及撤权行为 | 明确限制 |
|---|---|---|
| 短期 JWT | exp 之外再加校验容许时差 | t=1010 取消，剩余约350秒本地验签窗口 |
| 在线业务 membership | 请求在数据策略执行时判断 active | 缓存/事务快照和在途业务状态影响生效边界 |
| deny-list jti | 保存已撤销 T101 到其最大有效期，逐次检查 | 存储可用性、容量、过期清理；无检查就不起作用 |
| token subject version | AS 签发 authz_ver=7，RS 在线取当前=8 | 不匹配拒绝；同步延迟、版本维度需明确 |
| Introspection | 查询 AS active（§3） | 依赖 AS 的撤销契约与缓存 |
| sender constrained | token 与客户端持有密钥绑定 | 降低单独偷 token 的风险，不阻止被授权客户端自身越权 |

如果目标是“紧急账号 5s 内拒绝新请求”，不能只用 5min JWT；选择在线 local policy、短缓存上限不超过 SLA 且约束 propagation lag，清晰规定失败拒绝。对数据库中已开始的事务、已合法读取后被复制的内容、外部副作用不可宣称回收。高风险写考虑短事务、状态版本/锁、审计和审批，不假设 global logout 是强一致分布式事务。每类 service token 独立 client_id、最小 scope、aud 精确到目标，使重放到其他服务失败；静态 secret 使用密钥库和轮换，不进入源码与镜像。工作负载身份原理见 §2，详细云设施另见[Secret 管理](../../06-CICD与DevOps/04-Infrastructure-as-Code与GitOps/04-Secret管理、密钥轮换与最小权限.md)。

### 7.2 正常轮换与密钥泄露是不同事件

JWK 是 JSON 表达的密钥；JWKS 是受信任 URL 返回的 keys 数组。RSA JWK 的 n/e 是公钥模数/指数的 Base64URL unsigned 整数，不应包含私钥 d,p,q；kid 用作集合内选择标识，不是强授权声明。典型配置：

~~~json
{"keys":[
 {"kty":"RSA","kid":"K1","use":"sig","alg":"RS256","n":"<public modulus 1>","e":"AQAB"},
 {"kty":"RSA","kid":"K2","use":"sig","alg":"RS256","n":"<public modulus 2>","e":"AQAB"}
]}
~~~

假设 token 最大 TTL=300s，允许 skew=60s，JWKS cache 刷新与边缘传播通常需要不超过120s（教学假设，非 Spring 固定默认）。所有 RS 使用同一可信 issuer/JWKS 并已缓存 K1。

| 时刻 | AS 状态 | RS 状态/行为 |
|---|---|---|
| t=0 | 仅签 K1、发布 K1 | 缓存 K1 验签 |
| t=100 | 先发布 K1+K2，仍签 K1 | 部分缓存仍只有 K1；旧 token 继续通过 |
| t=220 | 确认 K2 已传播/实测可验后开始签 K2，停止签 K1 | 验新 token K2；仍合法 K1 token 必须可验 |
| t=219 的旧 token | exp=519 | skew60 时约到579仍可能有效 |
| t=580+ | 若不存在更晚旧 token/时钟边界，移除 K1 | 缓存更新后仅信任 K2，停止接受旧 key |

预发布不是必须盲等固定秒数，要监控公钥传播与所有实例成功验证；缓存 TTL、路由、刷新错误都需检查。正常轮换保留覆盖最后签 K1 的 token 有效期+skew，而不是从开始发布 K2 的时刻算。未知 kid 不应触发无界并发网络刷新；使用已信任固定 URI、缓存、受控请求并发和速率、超时/熔断及监控。具体库的刷新策略与缓存实现相关；不要把本表的120s当 Nimbus 或 Boot 的默认时间。Security 6.5 NimbusJwtDecoder/JWKSource 可用 builder 的 cache(Cache) 和 restOperations(RestOperations) 定制，但 cache 内容/失效的选择必须用实际集成测试确认，不能为了吞吐跳过验证。

**私钥泄露** t=220 时则不同：攻击者可能用 K1 在正常 TTL 之外构造签名正确的 JWT；不能为正常 token 兼容继续信任 K1。应停止签发并按事件响应快速撤销 K1 的信任、更新 JWKS、确认所有 RS 缓存失效/直接拒绝 compromised key（通过受控配置），重建受影响会话/令牌授权，分析使用窗口。仅在 AS 移除 K1 但 RS 缓存仍信任，并不立即阻止伪造。若攻击者已获得 Token 本身而非 key，可针对具体会话/token family/jti/用户撤权；公钥公开本身不是泄露。

| 故障 | 已缓存且可信 K1 JWT | 需要未知 K2/首次启动发现 | Opaque introspection |
|---|---|---|---|
| AS token endpoint 暂不可用 | 可能正常直至 exp/业务撤权，不能刷新 | discovery/JWKS 若独立可用仍可能验证 | 依 introspection 是否可用 |
| JWKS endpoint 暂不可用 | 依库缓存状态，命中可正常验证 | 缺证据不能接受 | 不直接需要公钥（仍需可信 AS） |
| Introspection 超时 | 不相关（若没有在线策略） | 不相关 | 未能确定 active，不放行 |
| 安全团队明确撤销 K1 | 已知 compromised 也不得继续接受 | K2 如可信可用 | 依 AS 处理 |

对认证服务依赖异常的 public error 可按 API 契约映射可用性故障（例如503 或默认认证失败），避免暴露 TLS/数据库堆栈；客户端不得无界刷新/重试。监控区分 invalid_token（确实无效）与 verifier unavailable（无法验证）。对于尚未通过可信证据的受保护 API 一律拒绝，不能“临时关闭验签”。

### 7.3 审计、指标与 Break-glass

记录一次拒绝时，应能区分未建立身份、认证已成功但 scope 不足、对象政策拒绝。例记录经脱敏内部 JSON（只含合成 ID，不输出 Authorization/原 token）：

~~~json
{"trace_id":"tr-101","issuer_alias":"corp","subject_ref":"U-19",
 "tenant_ref":"A","action":"order:read","resource_ref":"O102",
 "decision":"DENY","reason_code":"OWNER_MISMATCH","policy_version":"order-v3",
 "time":"2026-01-01T10:00:00Z"}
~~~

未经验证 token 的 sub/tenant 字段不能作为可信审计身份，记录为 unauthenticated/unknown，必要取样的非可信数据须标记且长度有界。日志中不记录 Access Token、Refresh Token、密码、secret、完整授权头或 nonce/verifier；可用受控内部 correlation ID 与 trace，按数据敏感等级决定最小字段、留存及访问授权。审计记录防篡改与访问隔离，失败是否允许高风险写应预定义，不能默默丢审计。

指标不要拿 subject/orderId/jti 作为标签制造无限基数。用有限原因枚举（invalid_signature、issuer_mismatch、audience_mismatch、expired、missing_scope、object_denied、jwks_unavailable、introspection_timeout）与 route template，分别统计 p95 依赖延迟、429/401/403、缓存命中与刷新失败。具体排查：部署后所有 API 401 上升而 /public/status 无 token 正常，先看公共 key/discovery/issuer/aud/time；某新 endpoint 全 403 且其他 endpoint 正常，先看 chain matcher、authority converter、对象政策；某用户频繁访问不存在/他人订单，结合审计而非单个403判断攻击。不要在生产开会打印完整 token 的 DEBUG 日志。

Break-glass 示例：主 IdP 管理面不可用，预先注册独立受审计紧急账号。操作员以强认证申请 t=0–900s 的特定 tenant A 的 recovery 动作，而不是拿永久 ADMIN Token；执行前在线检查授权记录的审批、时间、范围，记录事件并即时告警。t=901s 再请求应拒绝（紧急授权记录不是普通 JWT 的宽松 skew），事后撤回/轮换凭证、核查所有动作。若 emergency identity/批准链不可用，应选择预先设计的恢复路径，不为了“维护”临时关闭业务安全。完整云平台/运维权限治理见其他章节。

## 8. 事故推演：验签成功，为何仍然泄露订单

教学反例：某迁移将 Spring decoder 仅校验 issuer/signature 与时间，方法规则只验证 ROLE_USER；Repository.findById 不绑定租户。固定数据为 §1，报表服务合法签名 token T-report 有 aud=reports-api、sub=alice、tenant=A、ROLE_USER（教学中错误映射）。API 错误接受合法签名 token，并返回 O201。诊断不是“JWT 被破解”，而是两个独立缺口：

| 修复阶段 | T-report 请求 O201 | orders-api scope 正确的 Alice 请求 O201 | 解释 |
|---|---|---|---|
| 初始缺口 | 泄露 | 泄露 | 没aud且没object |
| 只补 audience | 401 | 泄露 | token misuse 修复，但仍缺对象政策 |
| 只补对象约束 | 403 | 403 | 这两个请求被拒但 T-report 仍可调用其不应有资格的 API |
| 同时补 issuer/aud/type/scope + 对象策略 | 401 | 403 | 各自正确阶段拒绝 |
| 同时补响应缓存与批量策略 | 同上 | 同上 | 不通过缓存和列表重新泄露 |

若把密钥 K1 换 K2 而保留错误逻辑，新合法报表 token 仍可能被错误接受。应先限制受影响 endpoint/撤回危险权限，修复验证器及 Repository，核查已知日志/缓存/查询出口确定实际影响；不假设所有潜在订单皆已泄露。检查 gateway 与内部调用，使用同 issuer、正确签名不同 aud 的测试 token 验证401；正确 aud/no scope 验403；正确 aud+scope+错误 tenant/owner 验403无 body；Mary 本租户允许、跨租户拒绝；导出、统计、缓存、异步入口、所属变更也要验证。从机制定位“认证正确但授权错误”，才能避免只换证书/只改变 CORS 的无效补丁。

如果修复后离职 Alice 仍可拿旧 AT101 读 O101，这不是签名校验异常，而是 §7.1 撤权状态未同步到策略层。具体定位 t=1010 disable，查询 membership.active 是否 false，是否已禁用刷新，有无旧响应缓存，哪条记录证明在途请求的许可。修复后重新跑回归矩阵：不仅 HTTP status，而且 DB 受影响行数、响应不含目标数据、日志不输出 token。策略变化的时序和故障语义必须可说明。

## 9. 面试完整回答与追问

以下是围绕本章设计的面试练习题，不代表任何公司的官方真题。先说清对象及状态，再回答操作结果。

### 9.1 “OAuth2 与 OIDC 有什么区别？”

**答：** OAuth2 让 client 获得访问 RS 的委托能力，Access Token 面向资源；OIDC 在 OAuth 之上增加终端用户认证的 ID Token，面向 client。BFF 通过授权码+PKCE 得到两类 token，校验 ID Token 的 issuer/audience/nonce、时效及认证事件信息后建立 Session；Orders API 只验证面向自己的 Access Token，再检查 scope 和对象。没有用户时 Client Credentials 代表机器自己，不建立虚构用户的 SSO。

**追问链：** “Code、state、nonce、verifier 有何区别？”Code=C101 是 AS 发的单次凭据，state=S1 关联本地回调，nonce=N1 绑定 ID Token，verifier 是客户端自己生成的秘密。错误 state 由 BFF 拒绝，错误 verifier 由 AS 拒绝，错误 nonce 导致 BFF 不建会话。“有 secret 还需要 PKCE 吗？”secret 证明 confidential client 身份，PKCE 绑定同一授权事务，保护面不同；public client 无法保密 secret，规范要求用 PKCE。即使拿到 code 也不能直接调用 API。

### 9.2 “JWT 验签成功还要检查什么？”

**答：** 验签验证原始 H.P bytes 与对应密钥，必须预先选择可信发行方的密钥来源、限定算法、检查 audience、时间、用途及所需 claims，再映射权限。假定 exp=1300、now=1340、skew60，6.5.0 timestamp validator 仍可能允许；到1361拒绝。默认时间验证不意味着 exp 一定存在；按 profile 额外 require exp。正确签名的 reports-api Token 仍应401。

**追问链：** “改 Base64 payload 不改 signature？”验证失败，编码不是加密。 “ID Token 同一 key 同一 aud 呢？”需区分互斥使用类型与消息 profile；例如 RFC9068 typ=at+jwt 且配完整校验，不只看字符串。“为什么不全部 introspection？”每秒1000请求、40ms线上查询约40并发且耦合AS；若要5秒撤权，30秒 cache 或5min JWT不能满足目标，选择按业务风险使用在线状态与短 TTL，而不是任一方式永远更优。

### 9.3 “怎样避免 IDOR？”

**答：** 读请求 Alice 有 SCOPE_order:read、tenant=A，但 O102 owner=bob，SQL JOIN membership 后要求 m.active、tenant 及 owner 或明确本地管理员分支，不返回 O102。Mary 在 A 有 ADMIN 可读 O102，但不能读 B。资源 ID 难猜不是授权。写用具体动作 scope + tenant/owner/state/version 条件；O101 v3 被转给 Bob v4，Alice 旧取消命令更新0行。若需严格同步撤权和写入，还须共同锁或可序列化协议覆盖 membership。

**追问：** “先 findById 然后 @PostFilter？” 会先取未授权数据，分页总数可能泄露且消耗资源。“UUID 替代 ID？”共享链接/日志可得 UUID，知道引用不等于读权。“缓存呢？”不能只 key=O101 直接缓存已授权响应，需当前主体范围+授权版本，优先缓存后再鉴权。

### 9.4 “BFF 是否解决所有前端安全问题？”

**答：** BFF 将 AT/RT 放服务器，浏览器只有 S200 会话 cookie，减少 JS 直接获取 token。它依旧面临浏览器自动附带凭据的 CSRF，同源 XSS 可发正常请求。应有 CSRF token/安全 Cookie、固定代理目的地、XSS 防护、Session 存储与退出策略，资源服务器仍验证 Bearer。

**追问：** “REST API + STATELESS 就能关 CSRF？”只有明确不接受自动附带 cookie/basic 等凭据才可使用 §4 配置。若改为从 Cookie 读取 bearer，经典 CSRF 风险回来。“SameSite=Lax 能代替 CSRF？”跨站顶层 GET 可能发送；same-site 子域不是同 origin，不能用 Lax 覆盖全部威胁。

### 9.5 给定两个 FilterChain，判断具体 HTTP 结果

**题：** 链1 @Order(1) 匹配 /api/**，Bearer 与 stateless；链2 @Order(2) catch-all oauth2Login/session。请求 GET /api/orders/O101 只有已登录 JSESSIONID，会进入哪条？若链1 permitAll /api/public，带坏 token 会怎样？若把 catch-all 设 Order1？

**答：** 仅链1，Cookie 不是该 Bearer-only 链的凭据，所以401。permitAll 是 AuthorizationFilter 决策，不跳过 BearerTokenAuthenticationFilter；坏 token 通常提前401。catch-all 排首则 API 链永不执行，应按最具体先匹配。若任何链都未覆盖一个 endpoint，就不能假设 Spring 自动拒绝。认证失败通常401，而已认证缺 action/object 权限403；CORS 合法 preflight 要在认证前处理，不能要求不存在的 Authorization header。

### 9.6 线程、代理与拦截器如何影响方法权限？

**题：** OrderService.read() 有 @PreAuthorize，另一个 wrapper() 用 this.read()，业务线程池 execute 时没有显式传 SecurityContext，会发生什么？

**答：** 外部直接调用代理的 read 先做授权；wrapper 的 self-call 绕过方法安全 advisor，不能用“是同一 Bean”推导一定拦截。如果 read 还检查可信 subject 并调用受限 SQL，可挡掉部分错误，但 action guard 仍被绕开，应保护实际入口。普通 ThreadLocal 不自动传播到复用 worker；T2 可能无 authentication，不应默认 allow。受控短期委托使用 DelegatingSecurityContextExecutorService 等并清理；长期任务在运行时重新授权。PostAuthorize 不能保护已经执行的副作用。

**追问：** “把 worker 的 ThreadLocal 换 InheritableThreadLocal？” 继承发生在线程创建，不是每次提交，新任务可能读到旧主体，线程池不安全。应明确捕获上下文的生命周期及清理。

### 9.7 并发刷新与退出是否等于即时撤销？

**题：** 2个 BFF 节点同时读取 RT1，A 刷新成功成 RT2，B 用旧 RT1 失败；若平台检测 reuse 就撤整个 family，应如何处理？退出本地 session 后旧 AT 还能用吗？

**答：** 用每 authorized-client/session 的 single-flight（跨实例需要持久协调），存储 generation 1→2 原子更新；失败者不能覆盖 RT2，重读新状态。若 AS 已撤 family，按 invalid_grant 处理并重新认证，不能无界重试。删除浏览器 cookie、清 BFF Session、撤 RT、结束 OP SSO 是不同状态变更。已签发 AT 若本地仍验证通过，可能继续到期；需实际在线撤权或可接受 TTL。401 有限刷新重试；403 不靠刷新无限恢复；写重试需幂等。

### 9.8 公钥轮换场景与可用性

**题：** t=220 停签 K1、K2 开始签，K1 最后 token exp=519，validator skew60。何时移除 K1？如果 t=220 确认私钥泄露呢？

**答：** 正常轮换要先发布 K2、验证传播、从最后 K1 token 的 exp+skew 后撤 K1（假设≥580且实际无更晚旧 token）。密钥泄露是紧急撤信任，不能按正常 TTL 保留；必须处理实际 RS 缓存，阻断 compromised key，不等到签发 token 自报 exp。AS/JWKS 暂不可用时缓存可信 K1 可能还能验已知 token，新 key/cache miss 则缺证据拒绝；introspection 依赖在线状态，做容量/timeout/可靠性预算，不 fail open。

## 10. 扫雷自测与完整推理答案

### 10.1 Token 能 Base64 解出用户名，是否证明有效？

不能。解码未验证签名、issuer、aud、token用途和时效。修改 tenant A→B 后原签名无法匹配 H.P；只有可信密钥和完整 claims 校验才能建立 Authentication。

### 10.2 ID Token 与 Access Token 都有企业签名，能互换吗？

不能。ID Token 的目的在 OIDC client 认证，AT 面向 RS；即使 aud 恰相同仍需验证 type/profile。真实签名不等于授权目的相同。

### 10.3 hasAuthority('order:read') 为什么拿着正确 scope 仍拒绝？

默认 converter 把 scope=order:read 转成 SCOPE_order:read，精确匹配失败。hasRole("ADMIN") 则默认 ROLE_ADMIN，不是 scope。修改自定义 converter 的 prefix 后所有相关规则和测试必须一致。

### 10.4 关闭 Session 是否足以关闭 CSRF？

不是。SessionCreationPolicy.STATELESS 管 Spring 使用 HttpSession 认证状态，不证明系统无 ambient credentials。若接受 Cookie Bearer/Basic，仍应分析 CSRF；只有显式 Authorization Bearer-only 的特定链才按本章条件关闭。

### 10.5 租户 ID 从 Header 取，与 Token 中相同就安全吗？

不够。JWT claim 是可信 issuer 的断言但需要本地命名空间与成员关系的契约；SQL 仍须确认 m.active、tenant 与 owner。A 用户的客户端不能将 Header 改 B 获得权限；即使 B 的 owner_subject 也写 alice。

### 10.6 在服务方法上写 PreAuthorize 为什么仍可能被绕过？

未启用方法安全、Bean 非 Spring 管理、self-call、不可代理的方法等都会影响 advisor。必须从实际代理入口进行测试；持久层绑定对象政策作为另一层保护，不能只在 Controller 验权。

### 10.7 删除 Refresh Token 后为何旧 Access Token 还能用？

RT 主要供新 token 兑换；AS 是否连带撤 AT 依实现。离线 RS 验签仍可能接受已签 AT 到 exp+skew，除非本地 deny-list/在线状态/业务成员关系等同步阻断。清本地 session 也不会神奇回收外部持有的 AT。

### 10.8 身份平台宕机时可以临时忽略签名吗？

不能。已知、仍可信公钥缓存命中可能继续验证；未知密钥或必须 introspection 且失败时，受保护动作拒绝。不能把无法证明有效当有效。

### 10.9 允许用户读订单后，后台转移了所有者，写操作还能直接继续吗？

不能。原授权只证明过去读取状态，TOCTOU 竞态需要 SQL 同时绑定当前 owner/tenant/state/version；T2 已转让 v4 后 T1 expected v3 update=0。跨表即时撤权还涉及事务快照和协调锁，不能仅凭原布尔检查。

### 10.10 oauth2Login 默认就表示所有 confidential client 启用 PKCE 吗？

否。6.5.0 resolver 在 client authentication none 或 requireProofKey 时加入 PKCE；其他 confidential client 应显式配置并核查请求 S256 challenge 与兑换 verifier。存在 client_secret 不代表有 PKCE。

### 10.11 Bearer-only API 对 public 路径 permitAll，坏 token 与没有 token 是否等价？

不等价。没有 token 时 bearer filter 可继续，permitAll 允许；坏 token 尝试认证时会失败，提前进入 entry point。permitAll 只约束授权，不等于忽略认证凭证。

### 10.12 scope 和 scp 同时存在时默认取哪一个？

6.5.0 JwtGrantedAuthoritiesConverter 默认搜索顺序 scope、scp，取存在的第一个，而非自动合并；scope=order:read 时 scp 里的 admin 不增加 authority。自定义合并必须按可信契约。

### 10.13 Cookie SameSite=Lax，GET /orders/O101/cancel 可以不加 CSRF 吗？

不能设计这种有副作用 GET。Lax 下跨站顶层导航 GET 仍可能发送 Session Cookie，且 CSRF filter 默认不保护 GET；动作改为不安全方法如 POST 并按 Session 验 CSRF token，再检查授权。

### 10.14 token exp=1300，now=1360 与1361 的区别？

Security 6.5.0 默认60s skew，过期判断用 now-skew > exp，因此边界1360不因 exp 被拒绝、1361拒绝（其他验证条件不变）。业务不应依赖精确等号；选择撤权窗口需计入 skew，时钟同步。

### 10.15 某 API 用 5min JWT、缓存在线 active 结果30s，能承诺停权5秒吗？

不能。新旧状态传播与 cache TTL 都影响窗口，即使 AS 已即时 inactive，缓存可能继续允许约30秒；且还有在途操作。要降低 TTL、主动 invalidation 或同步在线检查，定义 SLA 与故障拒绝语义。

### 10.16 验签测试用 MockMvc 的 jwt() 就证明真实 JWT 安全了吗？

不能。MockMvc 的 jwt() 后处理器创建测试 Authentication，适合验证 scope/业务数据政策，但通常绕过真实签名和 decoder 验证；另用测试 RSA key 签实际 compact token，经过 Bearer filter/decoder/validator，检查错误 key、aud、用途、exp。

## 11. 验证矩阵与本次执行范围

### 11.1 实际执行：独立密码学与数据授权实验

本次在隔离临时目录使用 OpenJDK 21.0.13.1、Python 3.12.16/SQLite 3.55.0 实际执行以下两个实验；无外部请求、生产 token、生产 secret 或数据库连接。RSA key 临时生成不持久保存。不要将最小密码学测试当通用 JWT parser/validator 直接上线。

将以下保存为 SignatureLab.java，执行 java -Xmx128m SignatureLab.java：

~~~java
import java.nio.charset.StandardCharsets;
import java.security.*;
import java.util.Base64;

public class SignatureLab {
    static final Base64.Encoder B64 = Base64.getUrlEncoder().withoutPadding();
    static byte[] bytes(String s) { return s.getBytes(StandardCharsets.UTF_8); }
    static String enc(String s) { return B64.encodeToString(bytes(s)); }
    static String sign(String input, PrivateKey key) throws Exception {
        var s = Signature.getInstance("SHA256withRSA");
        s.initSign(key);
        s.update(bytes(input));
        return B64.encodeToString(s.sign());
    }
    static boolean verify(String input, String signature, PublicKey key) throws Exception {
        var s = Signature.getInstance("SHA256withRSA");
        s.initVerify(key);
        s.update(bytes(input));
        return s.verify(Base64.getUrlDecoder().decode(signature));
    }
    static void check(boolean b) {
        if (!b) throw new AssertionError();
    }
    public static void main(String[] args) throws Exception {
        String verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk";
        var sha = MessageDigest.getInstance("SHA-256");
        String challenge = B64.encodeToString(sha.digest(bytes(verifier)));
        check(challenge.equals("E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM"));
        check(!challenge.equals(B64.encodeToString(
          sha.digest(bytes(verifier.substring(0,42) + "A")))));
        System.out.println("PKCE S256 matches; changed verifier differs");

        var gen = KeyPairGenerator.getInstance("RSA");
        gen.initialize(2048);
        var k1 = gen.generateKeyPair();
        var k2 = gen.generateKeyPair();
        String header = enc("{\"alg\":\"RS256\",\"kid\":\"K1\",\"typ\":\"JWT\"}");
        String payload = "{\"aud\":\"orders-api\",\"tenant_id\":\"A\"}";
        String input = header + "." + enc(payload);
        String sig = sign(input,k1.getPrivate());
        check(verify(input,sig,k1.getPublic()));
        check(!verify(input,sig,k2.getPublic()));
        check(!verify(header+"."+enc(payload.replace("\"A\"","\"B\"")),
                      sig,k1.getPublic()));
        String other = header + "." + enc("{\"aud\":\"reports-api\",\"tenant_id\":\"A\"}");
        check(verify(other,sign(other,k1.getPrivate()),k1.getPublic()));
        // This other input must still fail the RS audience policy; this lab
        // does NOT implement a JWT parser or resource-server validator.
        System.out.println("original ok; wrong key rejected; modified payload rejected");
        System.out.println("reports-api payload correctly signed; audience rule still needed");
    }
}
~~~

实际输出第一部分：

~~~text
PKCE S256 matches; changed verifier differs
original ok; wrong key rejected; modified payload rejected
reports-api payload correctly signed; audience rule still needed
~~~

第三个断言证明相同签名不能用于修改过的 payload；最后不同 audience 的 payload 使用同一可信私钥重新签名，密码学通过，说明必须额外验证 audience。这不是“伪造真实令牌”或完整认证框架，实验数据只包含两个教学 claims。

以下保存 policy_lab.py，执行 python policy_lab.py：

~~~python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE membership (
 issuer TEXT, tenant_id TEXT, subject TEXT, role TEXT, active INTEGER,
 PRIMARY KEY (issuer,tenant_id,subject)
);
CREATE TABLE orders (
 order_id TEXT PRIMARY KEY, tenant_id TEXT, owner_issuer TEXT,
 owner_subject TEXT, state TEXT, version INTEGER
);
INSERT INTO membership VALUES
 ('I','A','alice','MEMBER',1),('I','A','bob','MEMBER',1),
 ('I','A','mary','ADMIN',1),('I','A','fin','FINANCE',1);
INSERT INTO orders VALUES
 ('O101','A','I','alice','OPEN',3),('O102','A','I','bob','OPEN',1),
 ('O201','B','I','alice','PAID',5);
""")
select = """
SELECT o.order_id,o.state FROM orders o
JOIN membership m ON m.tenant_id=o.tenant_id
WHERE o.order_id=:orderId AND o.tenant_id=:tenant
 AND m.issuer=:issuer AND m.subject=:subject AND m.active=true
 AND (m.role='ADMIN'
      OR (o.owner_issuer=m.issuer AND o.owner_subject=m.subject))
"""
def read(subject, tenant, orderId, issuer="I"):
    return db.execute(select, dict(subject=subject, tenant=tenant,
                       orderId=orderId, issuer=issuer)).fetchone()

assert read("alice","A","O101") == ("O101","OPEN")
assert read("alice","A","O102") is None
assert read("alice","A","O201") is None
assert read("alice","B","O201") is None
assert read("mary","A","O102") == ("O102","OPEN")
assert read("mary","A","O201") is None
assert read("alice","A","O101","OTHER") is None
print("read: owner/admin allowed; other owner/tenant/issuer denied")
# Sequential simulation of stale decision after ownership transfer,
# no claim of PostgreSQL concurrent lock semantics.
db.execute("UPDATE orders SET owner_subject='bob',version=4 WHERE order_id='O101'")
db.commit()
cancel = """
UPDATE orders AS o
SET state='CANCELLED',version=version+1
WHERE o.order_id=:id AND o.tenant_id=:tenant
 AND o.owner_issuer=:issuer AND o.owner_subject=:subject
 AND o.state='OPEN' AND o.version=:expectedVersion
 AND EXISTS (SELECT 1 FROM membership m
             WHERE m.issuer=:issuer AND m.tenant_id=:tenant
               AND m.subject=:subject AND m.active=true)
"""
def update(subject, version):
    return db.execute(cancel, dict(id="O101",tenant="A",issuer="I",
                      subject=subject,expectedVersion=version)).rowcount

assert update("alice",3)==0
assert update("bob",4)==1
db.commit()
assert db.execute("SELECT state,version FROM orders WHERE order_id='O101'").fetchone()==("CANCELLED",5)
print("stale ownership/version: 0 rows; current owner: 1 row, CANCELLED v5")
db.execute("UPDATE membership SET active=0 WHERE subject='mary'")
db.commit()
assert read("mary","A","O102") is None
print("revoked admin membership: denied")
print("SQLite",sqlite3.sqlite_version)
~~~

实际输出第二部分：

~~~text
read: owner/admin allowed; other owner/tenant/issuer denied
stale ownership/version: 0 rows; current owner: 1 row, CANCELLED v5
revoked admin membership: denied
SQLite 3.55.0
~~~

程序退出码0，所有断言通过。SQL 实验使用内存数据库与简化 issuer I，验证参数化条件、角色/归属、更新行数和 membership 撤权；顺序模拟过时授权，不代表 PostgreSQL 并发锁/隔离或 JDBC/Spring 方法代理已经实测。Python hashlib 另独立验证了 §2 的 PKCE S256 测试向量及 verifier 改变后不再匹配。

### 11.2 Boot 3.5.0 + Security 6.5.0 的最小复现工程（未运行）

当前环境没有 Maven/Gradle 和框架构建依赖；以下工程配置经静态核对，实际 Spring/浏览器/IdP 集成未运行。为避免连接真实系统，测试只用本地测试 RSA keys、嵌入式 H2（SQL 范围仍用同一政策谓词），不需要 AWS 或 IdP。签名实验不等同 Spring decoder 集成。读者可以独立建实验目录，把 §4.2 ApiSecurity.java 和 §5.2 OrderReader、OrderView、OrderQueryService、JdbcOrderReader 放到各自 package 文件；不要复制 §4.2 的虚构远程 issuer/JWKS properties 到测试工程。

pom.xml：

~~~xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
 <modelVersion>4.0.0</modelVersion>
 <parent>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-parent</artifactId>
   <version>3.5.0</version><relativePath/>
 </parent>
 <groupId>example</groupId><artifactId>security-lab</artifactId><version>1.0-SNAPSHOT</version>
 <properties><java.version>21</java.version></properties>
 <dependencies>
   <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
   <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-oauth2-resource-server</artifactId></dependency>
   <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-jdbc</artifactId></dependency>
   <dependency><groupId>com.h2database</groupId><artifactId>h2</artifactId><scope>test</scope></dependency>
   <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
   <dependency><groupId>org.springframework.security</groupId><artifactId>spring-security-test</artifactId><scope>test</scope></dependency>
 </dependencies>
</project>
~~~

src/main/java/example/LabApp.java：

~~~java
package example;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
@SpringBootApplication
public class LabApp {
    public static void main(String[] args) {
        SpringApplication.run(LabApp.class,args);
    }
}
~~~

src/main/java/example/order/OrderController.java：

~~~java
package example.order;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderController {
    private final OrderQueryService service;
    public OrderController(OrderQueryService service) { this.service=service; }

    @GetMapping("/public/status")
    public String status() { return "ok"; }

    @GetMapping("/api/orders/{orderId}")
    public OrderView read(@PathVariable("orderId") String orderId) {
        return service.read(orderId);
    }
}
~~~

src/test/resources/application.properties：只允许内存数据库。

~~~properties
spring.datasource.url=jdbc:h2:mem:orders-security-lab;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.datasource.password=
spring.sql.init.mode=always
~~~

src/test/resources/schema.sql 放 §5.2 中两张表 DDL；src/test/resources/data.sql 初始化数据（issuer 用完整 URL）：

~~~sql
INSERT INTO membership VALUES
 ('https://id.example.invalid','A','alice','MEMBER',true),
 ('https://id.example.invalid','A','bob','MEMBER',true),
 ('https://id.example.invalid','A','mary','ADMIN',true),
 ('https://id.example.invalid','A','fin','FINANCE',true);
INSERT INTO orders VALUES
 ('O101','A','https://id.example.invalid','alice','OPEN',3),
 ('O102','A','https://id.example.invalid','bob','OPEN',1),
 ('O201','B','https://id.example.invalid','alice','PAID',5);
~~~

src/test/java/example/OrderSecurityTest.java；测试使用自己生成的 RSA，配置自定义 local JwtDecoder，不去 discovery/JWKS，显式组合 issuer、时间、aud、§4.2 的 contract validator；用真实 compact JWT 经过 HTTP filter，再对照 mock JWT 测对象层。H2 测试不替代 PostgreSQL 并发实验。

~~~java
package example;

import java.nio.charset.StandardCharsets;
import java.security.*;
import java.security.interfaces.RSAPublicKey;
import java.time.Instant;
import java.util.Base64;
import java.util.Map;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Import;
import org.springframework.security.oauth2.core.*;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
import static org.hamcrest.Matchers.containsString;
import static org.hamcrest.Matchers.not;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;

@SpringBootTest
@AutoConfigureMockMvc
@Import(OrderSecurityTest.LocalKeys.class)
class OrderSecurityTest {
    static final String ISS="https://id.example.invalid";
    static final KeyPair K=keys(), OTHER=keys();
    static final Base64.Encoder B64=Base64.getUrlEncoder().withoutPadding();
    static KeyPair keys() {
        try {
            var g=KeyPairGenerator.getInstance("RSA");
            g.initialize(2048);
            return g.generateKeyPair();
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException(e);
        }
    }

    @TestConfiguration(proxyBeanMethods=false)
    static class LocalKeys {
        @Bean
        JwtDecoder jwtDecoder(OAuth2TokenValidator<Jwt> accessTokenContract) {
            var decoder=NimbusJwtDecoder.withPublicKey((RSAPublicKey)K.getPublic()).build();
            var aud=new JwtClaimValidator<java.util.List<String>>("aud",
                    a -> a != null && a.contains("orders-api"));
            decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
                    JwtValidators.createDefaultWithIssuer(ISS),aud,accessTokenContract));
            return decoder;
        }
    }

    @Autowired MockMvc mvc;
    @Autowired ObjectMapper json;

    String token(KeyPair k,String aud,String use,String subject,String scope,
                 String tenant,long exp) throws Exception {
        String h=B64.encodeToString(json.writeValueAsBytes(Map.of("alg","RS256","typ","JWT")));
        String p=B64.encodeToString(json.writeValueAsBytes(Map.of(
             "iss",ISS,"sub",subject,"aud",java.util.List.of(aud),"scope",scope,
             "tenant_id",tenant,"token_use",use,"principal_type","user","exp",exp,"iat",exp-300)));
        String input=h+"."+p;
        Signature s=Signature.getInstance("SHA256withRSA");
        s.initSign(k.getPrivate());
        s.update(input.getBytes(StandardCharsets.US_ASCII));
        return "Bearer "+input+"."+B64.encodeToString(s.sign());
    }

    @Test void actualBearerFiltersAndPolicy() throws Exception {
        long now=Instant.now().getEpochSecond();
        String valid=token(K,"orders-api","access","alice","order:read","A",now+300);
        mvc.perform(get("/api/orders/O101"))
           .andExpect(status().isUnauthorized());
        mvc.perform(get("/public/status")).andExpect(status().isOk());
        mvc.perform(get("/public/status").header("Authorization","Bearer invalid"))
           .andExpect(status().isUnauthorized());
        mvc.perform(get("/api/orders/O101").header("Authorization",valid))
           .andExpect(status().isOk()).andExpect(jsonPath("$.id").value("O101"));
        mvc.perform(get("/api/orders/O102").header("Authorization",valid))
           .andExpect(status().isForbidden()).andExpect(content().string(not(containsString("O102"))));
        mvc.perform(get("/api/orders/O201").header("Authorization",valid))
           .andExpect(status().isForbidden());
        String mary=token(K,"orders-api","access","mary","order:read","A",now+300);
        mvc.perform(get("/api/orders/O102").header("Authorization",mary))
           .andExpect(status().isOk());
        mvc.perform(get("/api/orders/O201").header("Authorization",mary))
           .andExpect(status().isForbidden());

        for (String invalid : java.util.List.of(
             token(OTHER,"orders-api","access","alice","order:read","A",now+300),
             token(K,"reports-api","access","alice","order:read","A",now+300),
             token(K,"orders-api","id","alice","order:read","A",now+300),
             token(K,"orders-api","access","alice","order:read","A",now-120))) {
            mvc.perform(get("/api/orders/O101").header("Authorization",invalid))
               .andExpect(status().isUnauthorized());
        }
        String noScope=token(K,"orders-api","access","alice","profile","A",now+300);
        mvc.perform(get("/api/orders/O101").header("Authorization",noScope))
           .andExpect(status().isForbidden());
    }

    @Test void mockJwtOnlyForAuthorizationNotCryptography() throws Exception {
        mvc.perform(get("/api/orders/O102").with(jwt().jwt(j -> j
            .issuer(ISS).subject("alice").claim("tenant_id","A").claim("principal_type","user")
            .claim("scope","order:read"))))
           .andExpect(status().isForbidden());
        mvc.perform(get("/api/orders/O101").with(jwt().jwt(j -> j
            .issuer(ISS).subject("alice").claim("tenant_id","A").claim("principal_type","user")
            .claim("scope","order:read"))))
           .andExpect(status().isOk());
    }
}
~~~

运行 mvn test（依赖需正常获取）。测试没有在真实 IdP 注册客户端、调用 API 或创建长期密钥。预期各断言通过；拒绝时同时断言不泄露 O102；生产还应按稳定的错误 JSON 契约验证敏感数据和错误字段。mockJwt 测试依赖 Security test 的默认 scope converter，若自定义 authority，测试须显式匹配 production converter 的结果或定制 auth converter。切勿把 mock JWT 的 “iss” 设置当真正 issuer 认证。生产配置中验证 Decoder 自动装配的独立测试应使用本地假 JWKS HTTP 服务与固定 issuer 配置，而不是这个覆盖 Bean；本测试显式复现 validators，不验证 property binder/discovery 网络行为。

### 11.3 真正的回归矩阵：不能只测试成功请求

| 范围 | 输入/操作 | 通过条件 |
|---|---|---|
| 签名/claims | 实际 test key 签发，错 key、正确签名错 aud/iss/type、过期、未来 nbf、缺 exp | 通过 decoder 而非 mock JWT；拒绝未可信身份，响应无 token |
| 业务读及代理 | §1 Alice/Bob/Mary、A/B、缺 tenant、缺 scope；从 Spring Bean 调用并用 wrapper 反例 | 查询/代理/数据范围共同正确；403不含目标数据 |
| 写入竞态 | 两独立 PG session，T1读取 v3，T2转让提交 v4，再让T1取消 | T1更新0行，事务结果一致；另测 membership 撤权同步契约 |
| 多链与 CORS | api 请求只带 session、public路径坏 bearer、预检来源允许/禁止 | first matcher 及 HTTP 结果与定义一致；不意外接受 Cookie |
| BFF/CSRF | 本地测试 IdP或 mock provider、默认 Session csrf、错误 state/verifier/nonce、回调错误 | 不建立非法登录；无 token POST403，正确token才进入动作授权；不要在真实用户账户试验 |
| 刷新/退出 | 并发两请求重复读 RT1，A成功B失败；注入网络错误 | 单飞/generation保护，logout不误称所有旧 AT 已撤销 |
| JWKS/撤权 | 本地可控测试 JWKS，K1预发布K2，切换，cache miss模拟网络失败，撤 compromised key | 已知可信钥可在定义条件下验证；未知/撤销钥不放行 |
| 导出/缓存/审计 | 数量/分页/缓存命中，账号变更，无效请求 | 不跨租户；日志不输出秘密；指标能判定失败阶段 |

以上矩阵的网络、浏览器、Spring Framework 和 PostgreSQL 并发部分均为待执行集成验证方案，不冒充本次实测。测试成功也不证明完整企业身份系统适用所有 provider profile；上线仍需核查使用的实际版本、claim namespace/issuer/role 映射、浏览器策略及故障 SLA。

## 12. 面试前速记

- 认证建立可信 Authentication；授权分别校验动作 scope 与数据范围。issuer/sub 联合身份；tenant claim 不自动等于有效本地 membership。
- Authorization Code 是一次兑换；PKCE verifier 与 challenge 配对，state 关联请求回调，nonce 绑定 OIDC 认证结果。AT 给 API，ID Token 给 client，RT 给 AS。Client Credentials 不是用户委托。
- JWS H.P.S 中验原始 H.P；Base64URL 非加密。算法与 key 来源受限；签名正确仍可能 aud/type/exp 错误。
- Boot 3.5.0 默认 timestamp skew60，缺 exp 要额外校验；§4 中固定 RS256、issuer、aud 和契约 validator。自定义 Decoder，要重新组合。
- FilterChainProxy first match、authentication before authorization、context per thread/request，permitAll 不跳过坏凭据。401无人/无效，403已认证缺权；malformed request 可400。
- 方法 advisor 经代理触发；scope默认 SCOPE_，ROLE_ 与 scope 不等价。SQL 用当前 tenant/owner/active/state/version；并发跨行协议另定义。
- CORS 是浏览器跨源约束；CSRF 利用自动凭据；HttpOnly 不修复 XSS；SameSite 不等于 same-origin。
- BFF 存 Token，浏览器存会话标识，需 CSRF、固定代理与刷新协调；退出 Session、撤RT、清SSO、撤AT分别定义。
- 正常 K1/K2 先发布再切换，给旧 token 留窗口；私钥泄露需要撤信任包括缓存。不 fail open。
- 验签测试、代理测试、SQL 逻辑、真实并发、浏览器/IdP 分开验证；mock JWT 不是密码学测试。

## 13. 一手来源与版本范围

来源用于核验与可选追溯，正文已解释必要概念与推理。Spring 源码与实验工程固定在 Security 6.5.0 / Boot 3.5.0，6.5 系列参考文档可能随补丁更新；升级时重新验证默认行为与属性。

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

- [AuthorizationManagerBeforeMethodInterceptor.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/core/src/main/java/org/springframework/security/authorization/method/AuthorizationManagerBeforeMethodInterceptor.java)
- [CsrfFilter.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/csrf/CsrfFilter.java)
- [CookieCsrfTokenRepository.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/csrf/CookieCsrfTokenRepository.java)
- [ChangeSessionIdAuthenticationStrategy.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/web/src/main/java/org/springframework/security/web/authentication/session/ChangeSessionIdAuthenticationStrategy.java)
- [RFC 7009：令牌撤销](https://www.rfc-editor.org/rfc/rfc7009.html)
- [Spring 6.5 Session management](https://docs.spring.io/spring-security/reference/6.5/servlet/authentication/session-management.html)

- [RFC 8693：Token Exchange](https://www.rfc-editor.org/rfc/rfc8693.html)

- [Jwt.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/Jwt.java)
- [JwtClaimAccessor.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-jose/src/main/java/org/springframework/security/oauth2/jwt/JwtClaimAccessor.java)
- [SecurityMockMvcRequestPostProcessors.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/test/src/main/java/org/springframework/security/test/web/servlet/request/SecurityMockMvcRequestPostProcessors.java)
- [EnableMethodSecurity.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/config/src/main/java/org/springframework/security/config/annotation/method/configuration/EnableMethodSecurity.java)
- [SpringOpaqueTokenIntrospector.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/oauth2/oauth2-resource-server/src/main/java/org/springframework/security/oauth2/server/resource/introspection/SpringOpaqueTokenIntrospector.java)

- [RFC 7515：JWS](https://www.rfc-editor.org/rfc/rfc7515.html)
- [RFC 7517：JWK](https://www.rfc-editor.org/rfc/rfc7517.html)
- [RFC 8707：Resource Indicators](https://www.rfc-editor.org/rfc/rfc8707.html)
- [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [Spring Security 6.5：MockMvc OAuth2 测试](https://docs.spring.io/spring-security/reference/6.5/servlet/test/mockmvc/oauth2.html)

- [JdbcClient.java（固定版本源码）](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-jdbc/src/main/java/org/springframework/jdbc/core/simple/JdbcClient.java)
- [SecurityExpressionRoot.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/core/src/main/java/org/springframework/security/access/expression/SecurityExpressionRoot.java)
- [AuthorityAuthorizationManager.java（固定版本源码）](https://github.com/spring-projects/spring-security/blob/6.5.0/core/src/main/java/org/springframework/security/authorization/AuthorityAuthorizationManager.java)
