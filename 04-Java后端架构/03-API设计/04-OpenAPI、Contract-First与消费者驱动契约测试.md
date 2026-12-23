# 04. OpenAPI、Contract First 与消费者驱动契约测试

> 本章固定 OpenAPI 3.1.1（不是最新版本的声明）。所有订单场景和版本号均为教学假设。学习目标：能从一份契约推导 HTTP 报文、校验结果、生成代码边界，能解释 Pact 两次验证各自执行了什么，以及如何判断独立部署和回滚安全性。这里不重复 REST 资源命名、通用版本迁移和分页设计；它们属于同目录其他章节。

## 1. 契约的对象和证据：先确定谁可以依赖什么

API Contract（接口契约）是跨进程调用中服务端与调用方对可观察行为的共同约定；OpenAPI Specification（OAS）是其中一种可机器解释的 HTTP 接口描述。它不是协议实现，也不是测试结果。把契约至少拆成三层：

| 层 | 订单查询例子 | 证据 |
|---|---|---|
| 传输结构 | GET /orders/ord-42；200 + application/json；Body 必有 totalMinor（整数） | OAS 解析及报文校验 |
| 业务语义 | 数据库金额 EUR 12.34 → totalMinor=1234；不可见对象返回 404 | 以已知初始数据运行真实提供方 |
| 消费者依赖 | 客服 UI 读 totalMinor 并按币种格式化；不把未知 state 当已支付 | 调用真实客户端的契约测试和行为测试 |

设两个消费者：客服 Web C7 使用 id、state、totalMinor、currency；运营脚本 D2 只使用 id、state。订单提供方 P10 有订单 ord-42，租户 A，主体 Alice 可见，状态 PAID，金额 EUR 12.34。若 P10 发出以下报文：

~~~http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"ord-42","state":"PAID","totalMinor":1234,"currency":"EUR"}
~~~

两者都可使用；如果把 currency 删除，D2 的功能仍可能正确，C7 的金额显示不能确定币种；整个公开 API 仍违背第4节的必填约定。反过来返回 12 而非 1234，两种值均是整数，结构验证通过，但 C7 显示 EUR 0.12，客户看到错误金额。若 Bob 属于租户 B、持有效 token，错误的实现直接按 id 查订单并返回同样 JSON，仍可能通过结构校验，却泄露租户 A 数据。可见“报文合法”“业务正确”“某消费者可用”不是同一个断言。

CDC（Consumer-driven Contract）记录消费者真正使用的交互；Pact 是实现 CDC 的工具之一（不是数据库 Change Data Capture）。OAS 面向接口的完整声明，CDC 面向具体的使用者及版本，两者互补。公共 API 未知客户无法穷举 Pact，因此 OAS 和公开兼容承诺仍有独立价值。

## 2. Contract First 和 Code First：从设计到运行制品

### 2.1 Contract First 的可执行流水线

Contract First（契约优先）先约定外部行为，再开发实现。不是规范越长越好，而是先完成一条真实调用链。例如初始仓库只有旧版订单详情需要迁移：

~~~text
设计 PR：openapi.yaml (S1) + 具体正常/失败用例
         │ 评审、解析、Lint、比对已发布 S0
         ├──> 生成客户端 + 本地 Mock ──> C7 消费者代码/契约
         └──> 生成服务接口 ──> P10 Controller/领域映射
                                 │
                  编译、真实报文验证、CDC provider verification
                                 │
                  发布 P10 制品 + S1 摘要及部署版本
~~~

在写 P10 前，客服前端可以拿 S1 Mock 跑出 ord-42 的 EUR 12.34 页面，后端可以独立编写 Repository。评审时直接议定下列输入输出，而不是双方猜测：

| 输入与前提 | 结果与客户端动作 |
|---|---|
| Alice token，ord-42 存在且可见 | 200，格式化 1234 个最小货币单位 |
| Bob token（有效但不在可见范围），ord-42 | 404，与不存在订单同一外部契约，不展示存在性 |
| 无 token/无效 token | 401，走重新认证；不能解释成订单不存在 |
| 数据库不可用 | 503；查询可在有限预算内再试，不能把错误当空订单 |

若早期 PR 的字段为 total=12.34，没有单位，前端猜是元而后端猜是分，两边 Mock 仍有机会一致地写错。评审必须用上述 EUR 金额推导序列化与显示，确认未知状态行为以及可见性，再冻结 S1。需求变化时以 PR 修改 S1 并通知消费者，不是实现临时改字段、另一份 Wiki 继续保留旧承诺。

### 2.2 Code First 与权威制品的选择

Code First（代码优先）从 Controller、DTO、注解或框架元数据导出 OAS。例如现有 Java 接口返回内部 ORM 的 OrderEntity，新增字段 internalRiskScore 后，若直接导出实体模型，公开描述和真实报文都可能暴露内部字段。修复是单独的 OrderResponse DTO 和映射，导出制品仍作为正式评审输入。Code First 不是不需要契约，Contract First 也不意味着每个实现必须由代码生成。

| 方式 | 权威入口 | 必须防止的漂移 |
|---|---|---|
| Contract First | 经过批准的 S1 YAML（含引用的所有文件） | 服务接受/发出 S1 之外的报文；生成器改变类型映射 |
| Code First | 指定源代码构建生成并审查的 OAS 制品 | 未标注错误响应、默认值、序列化注解与实际 JSON 不一致 |

例如 P10 构建 A10 对应 S1，构建 A11 导出 S2，删掉 currency。若部署 A11，却继续在门户显示 S1，用户根据文档编写的客户端必然可能失败。若只比对 A11 导出的 S2 与自身，再生成客户端，测试也可能一起通过。正确因果关系是：候选 S2 必须对照仍受支持的已发布 S1；审查结果、SDK、测试、服务制品和部署记录关联同一个构建身份。记录文件内容 SHA-256（多文件描述需打包或记录全部引用制品）和不可变构建 id，禁止将不同字节覆盖同一发布版本。构建和文档门户不是两个可以独立手工漂移的事实来源（Source of Truth）。

单团队快速演化的内部接口可先 Code First，现有服务补 OAS 成本低；跨语言、多个团队、长期支持客户时，Contract First 的前置评审更有价值。若消费者需求尚不可知，先用第4节单操作纵向切片而非一次定义几十个 endpoint。两者共同需要真实实现与已发布基线验证。

## 3. OpenAPI 对象、序列化和 Schema 逻辑

### 3.1 从 YAML 到可用的 Operation

YAML 是文档的序列化格式；解析后是 OAS 对象树，而非服务器路由。以第4节规范为例：

~~~text
OpenAPI Object
 ├─ openapi = 3.1.1        # 解析规则
 ├─ info.version = 1.0.0   # 描述 API 版本，不自动决定 URI
 ├─ servers[0].url
 ├─ security -> components.securitySchemes.bearerAuth
 └─ paths["/orders/{orderId}"].get (Operation)
      ├─ parameters[orderId] (in:path, required:true)
      ├─ operationId = getOrder
      └─ responses["200"].content["application/json"].schema.$ref
          -> components.schemas.Order
~~~

`$ref: '#/components/schemas/Order'` 是 URI fragment 中的 JSON Pointer，从文档对象根按 components → schemas → Order 解析；并非 Java 类型名，也不会触发 HTTP 资源加载。若被改成 `#/components/schemas/Orders` 而无该 key，YAML 仍可解析，OAS 解析引用应失败。跨文件引用按基 URI 等规则解析（Schema Object 的 `$id` 也可改变基 URI），发布必须携带可解析的依赖；不要在不受控 CI 中自动获取任意远程引用。components 只是可复用定义，必须由操作实际引用或安全要求选用才影响相应契约。operationId 在设置时必须唯一，生成器通常以此产生方法名，改 getOrder 为 findOrder 即使 HTTP 请求不变也可能让旧调用源码无法重新编译。

### 3.2 参数位置与编码：都是 array，URL 仍可不同

参数对象按 `name + in` 区分，path 必须 required:true；query、header、cookie 则按各自编码方式放入对应位置。以扩展列表接口的一个可选 query 为小实验（不加入本章 GET 详情规范）：

~~~yaml
name: state
in: query
required: false
style: form
explode: true
schema:
  type: array
  items:
    type: string
~~~

| 传入数组 | style/explode | 请求 URI |
|---|---|---|
| ["PAID","PENDING"] | form / true | /orders?state=PAID&state=PENDING |
| 同一数组 | form / false | /orders?state=PAID,PENDING |
| 缺省 | form / true | /orders（无该参数） |

如果接收端用只读第一个值的方法解析重复键，第一种只得到 PAID；若期待重复键却收到第二种，不拆逗号，得到一个 "PAID,PENDING" 字符串。改变 explode 不是纯内部重构；需生成器和服务端以同一规则编码、解码，测试重复键、单值、空值、百分号编码。query 默认 style=form、其默认 explode=true；path 默认 simple，不能机械沿用 query 规则。路径模板中必需的 orderId 缺失，不是传空字符串补齐；应拒绝构造或命中不同请求路径。Header 中认证、请求格式及协商有专用机制，不应把 Authorization、Content-Type、Accept 当普通 header 参数来绕开 security/content 声明。

请求带 Body 的操作通过 requestBody.content 指定媒体类型和各自 Schema，requestBody.required 决定整个 Body 是否必需（不等于其中属性必填）。例如只接受 application/json 的 POST 如收到 text/plain，应按实现约定拒绝（通常 415）；Accept: application/xml 而服务只支持 JSON，若不接受该表示则 406，HTTP 允许服务器在一些情况下忽略 Accept，必须明确所承诺的行为。OAS 的 content map 描述可选表示，不自动配置 Spring 的消息转换器或内容协商。

### 3.3 required、nullable、default、additionalProperties 的集合含义

OAS 3.1 Schema Object 采用基于 JSON Schema Draft 2020-12 的方言；不能用 OAS 3.0 的 nullable:true 代替 3.1 的联合类型。假设父 Schema 是 object，以下只关注 note 这一个属性：

| required 包含 note | properties.note | {} | {"note":null} | {"note":"abc"} | {"note":42} |
|---|---|---|---|---|---|
| 否 | type:string | ✓ | ✗ | ✓ | ✗ |
| 是 | type:string | ✗ | ✗ | ✓ | ✗ |
| 否 | type:[string,"null"] | ✓ | ✓ | ✓ | ✗ |
| 是 | type:[string,"null"] | ✗ | ✓ | ✓ | ✗ |

JSON 中 null 是值，缺失是没有 key；Java DTO 的 String note 可能把两种输入都映射为 null，PATCH 等有不同语义时必须用能保留 presence 的模型或原始对象（不在本章展开补丁设计）。在 3.0.4 可用 `type: string` 与同一 Schema Object 中 `nullable: true`；其他约束仍可能排除 null。将 3.0 文档只改 openapi 字段不够，需迁移方言和验证输入。

如果 Schema 中 limit 是 integer、minimum=1、default=20 且没有列为必填，输入 {} 可以通过；校验完成后仍是 {}，不会凭 Schema 自动变为 {"limit":20}。业务需真正设默认值并测试；添加 required 后 {} 会不合法，default 不救场。example/examples 是有代表性的样本，也不是约束。format:uuid 在 2020-12 通常为注解，实际强制校验依方言/工具配置；必须实测而不是以有关键字就认定 UUID 被校验。

additionalProperties 默认允许未声明属性。考虑 {"id":"ord-42","state":"PAID","debug":1}，只要其他约束满足，若不设置 additionalProperties:false，debug 不会单独使验证失败。显式关闭后则拒绝；在响应中这一配置也会禁止将来增加字段。请求可按业务拒绝拼错字段，例如 totlaMinor；响应通常保留消费者允许未知字段的策略，但敏感字段仍应由 DTO 白名单控制，不能把开放对象当数据泄露许可。

### 3.4 组合 Schema 与生成器

`allOf` 要求每个子 Schema 都成立，不保证生成语言会使用继承；`anyOf` 至少一个成立；`oneOf` 恰好一个成立。例如有 A（object，required:[cardLast4]，cardLast4:string）和 B（object，required:[iban]，iban:string），其余属性允许：

| JSON | 匹配 A/B | anyOf | oneOf |
|---|---|---|---|
| {"cardLast4":"1234"} | A | ✓ | ✓ |
| {"iban":"TEST"} | B | ✓ | ✓ |
| {"cardLast4":"1234","iban":"TEST"} | A+B | ✓ | ✗ |
| {} | 无 | ✗ | ✗ |

如果你希望两种支付方式互斥，可在每个分支增加 required 的 type 字段分别用 const:"CARD" 和 const:"BANK"（3.1），再决定是否禁止另一分支字段。discriminator 是路由/选择提示，不能替代子 Schema 的真实约束（在 3.1.1 不改变校验结果）。allOf 中如果每个子对象都写 additionalProperties:false，组合时每个子对象可能拒绝另一子对象的属性；可评估 2020-12 的 unevaluatedProperties 或调整模型。复杂组合应测试具体 SDK 的反序列化，而不是只凭生成成功。

## 4. 完整的订单查询契约及手工执行

下面仍采用完整的单操作 OAS 3.1.1。域名仅占位，不向互联网发送请求。保存为 openapi.yaml 可用于第5节静态工具和本章实验。HTTP Bearer 只声明传递凭证的方式，服务端需另外验证签名、有效期、issuer/audience 和对象授权。

~~~yaml
openapi: 3.1.1
info:
  title: Order Query API
  version: 1.0.0
servers:
  - url: https://orders.example.invalid
security:
  - bearerAuth: []
paths:
  /orders/{orderId}:
    get:
      operationId: getOrder
      summary: Read a visible order
      description: >
        Returns only an order visible to the authenticated subject in its trusted
        tenant scope. Missing and non-visible orders use the same 404 contract.
        Amount is an integer number of minor units of the indicated currency.
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
            minLength: 1
            maxLength: 80
      responses:
        '200':
          description: Visible order
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
              example:
                id: ord-42
                state: PAID
                totalMinor: 1234
                currency: EUR
        '401':
          description: Missing or invalid credentials
          headers:
            WWW-Authenticate:
              schema:
                type: string
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
        '404':
          description: Order not found or not visible
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
        '503':
          description: Temporarily unable to serve the query
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
  schemas:
    Order:
      type: object
      required: [id, state, totalMinor, currency]
      properties:
        id:
          type: string
          minLength: 1
          maxLength: 80
        state:
          type: string
          description: >
            Known values include PENDING, PAID and CANCELLED.
            Consumers must preserve unknown values and must not treat them as success.
        totalMinor:
          type: integer
          minimum: 0
          maximum: 9007199254740991
          description: Exact minor units; never a floating point major-unit amount.
        currency:
          type: string
          pattern: '^[A-Z]{3}$'
          description: Valid supported currency code; pattern alone is not a code registry.
        note:
          type: [string, 'null']
          maxLength: 200
    Problem:
      type: object
      required: [type, title, status, code, traceId]
      properties:
        type:
          type: string
          format: uri
        title:
          type: string
        status:
          type: integer
          minimum: 400
          maximum: 599
        detail:
          type: string
        code:
          type: string
        traceId:
          type: string
~~~

### 4.1 根据规范构造并检查 HTTP 往返

初始记录是租户 A 的 ord-42，状态 PAID，金额 EUR 12.34。Alice token 为实验占位值，不是真凭证。生成客户端的 getOrder("ord-42") 应等价于以下报文（假设真实凭证由调用方提供）：

~~~http
GET /orders/ord-42 HTTP/1.1
Host: orders.example.invalid
Authorization: Bearer test-token
Accept: application/json
~~~

服务端确定路由 /orders/{orderId}、解析 id、验证 credential、再在可信主体的可见范围内查数据，序列化 DTO、选择状态码及媒体类型；最后可用契约验证器根据 operation → responses[状态码] → content[媒体类型] → schema 进行验证。不是只拿任意 JSON 去匹配 Order，错误状态应匹配 Problem。

| 实际结果（其他字段保持样例） | Order 的 Schema 结果 | 消费者/业务结果 |
|---|---|---|
| 200，原样例 | 通过 | EUR 12.34 |
| 200，缺 currency | 拒绝 | 不知道币种，禁止猜 EUR |
| 200，note:null 或省略 note | 通过 | 均可显示无备注（此读取模型约定） |
| 200，note:42 | 拒绝 | 不是字符串或 null |
| 200，state:"ON_HOLD" | 通过 | 显示未知状态，不能执行仅 PAID 允许的操作 |
| 200，totalMinor:9007199254740992 | 拒绝 | 超过约定的 JS 安全整数上界 |
| 200，currency:"ZZZ" | 形式通过 | 仍须领域校验是否是有效/支持币种 |
| 200，totalMinor:12 | 通过 | 违反 EUR 12.34 对应 1234 的语义 |
| 503，Problem status:404 | Problem 结构可能通过 | 状态与 HTTP 不一致，额外断言失败 |

state 刻意采用开放字符串，以便消费者保留未知值并走 UNKNOWN 分支。若采用 enum:[PENDING, PAID, CANCELLED]，ON_HOLD 立即被旧 Schema 拒绝，Java enum SDK 还可能在反序列化阶段失败。对读取宽容不代表写入允许任意状态；写模型应独立限制。totalMinor 使用非负整数和 9007199254740991 上界是服务的具体选择，不是 OAS 通用规则。EUR 小数位为2，因此 1234/100=12.34；不同币种精度不必为2，消费者需要币种元数据与精确十进制计算，不能一律除100。更大金额可选择十进制字符串，并约定解析和范围。

### 4.2 security 的 OR/AND 与真正授权

顶层 security: [{bearerAuth: []}] 要求按声明的 Bearer 方案认证。以另一个假设 API 同时声明 apiKey 方案为例：

| security | 契约含义 |
|---|---|
| [{bearerAuth: []}, {apiKey: []}] | 两个方案任选其一（OR） |
| [{bearerAuth: [], apiKey: []}] | 两方案同时满足（AND） |
| [{}, {bearerAuth: []}] | 可匿名，也可认证 |
| 操作级 security: [] | 覆盖顶层要求，不要求认证 |

OAuth2/OpenID Connect 方案的列表可声明具体 scope；Bearer 空数组在本例并不表示允许匿名。写 YAML 不会创建过滤器，也不会让网关自动正确执行。假设 Bob token 有效且拥有 order:read，但查询条件为单纯 WHERE id='ord-42'，就会错读 A 的订单；必须用从可信 token 和服务端策略取得的 tenant/subject 做范围约束，例如 WHERE id=? AND tenant_id=?，并检查同租户的对象访问规则。不能用请求自带租户 header 替代可信身份。401 应带合适的 WWW-Authenticate challenge；在 OAS 显式声明 header 并不保证运行时真的发送。404 与不可见同形状可减少信息泄露，仍需检查错误 code、响应信息与可能的侧信道，不能只比状态码。Problem 的 code/traceId 是本项目扩展，并非 RFC 9457 必填；实际 HTTP status 与 body.status 需独立比较。对外错误不得包含堆栈、SQL 或凭证。

### 4.3 小实验：直接验证第4节中的组件

有 Python 3、PyYAML、jsonschema 时可复制上面的 YAML 为 openapi.yaml，然后运行以下脚本，不启动服务、不发送网络请求。这里组件只用普通 2020-12 验证关键字，使用 Draft202012Validator；整份 OAS 文档和参数规则需要专用 OAS 验证器。

~~~python
import yaml
from jsonschema import Draft202012Validator, FormatChecker

spec = yaml.safe_load(open("openapi.yaml", encoding="utf-8"))
schemas = spec["components"]["schemas"]
for schema in schemas.values():
    Draft202012Validator.check_schema(schema)
v = Draft202012Validator(schemas["Order"])
base = dict(id="ord-42", state="PAID", totalMinor=1234, currency="EUR")
cases = [
    ("base", base, True),
    ("note-null", dict(base, note=None), True),
    ("note-int", dict(base, note=42), False),
    ("missing-currency", {k: x for k,x in base.items() if k != "currency"}, False),
    ("unknown-state", dict(base, state="ON_HOLD"), True),
    ("extra", dict(base, extra=True), True),
    ("negative", dict(base, totalMinor=-1), False),
    ("too-large", dict(base, totalMinor=9007199254740992), False),
    ("bad-currency-form", dict(base, currency="eur"), False),
    ("not-a-registry-check", dict(base, currency="ZZZ"), True),
    ("wrong-unit", dict(base, totalMinor=12), True),
]
for name, data, expected in cases:
    actual = v.is_valid(data)
    assert actual == expected, name
    print(name, actual)
p = dict(type="not a URI", title="Unavailable", status=503,
         code="TEMPORARY", traceId="t-1")
assert Draft202012Validator(schemas["Problem"]).is_valid(p)
f = FormatChecker()
# URI checker may require optional dependencies.
if "uri" in f.checkers:
    assert not Draft202012Validator(
        schemas["Problem"], format_checker=f).is_valid(p)
else:
    print("URI checker unavailable; Problem.type not asserted")
uuid_schema = {"type":"string", "format":"uuid"}
assert Draft202012Validator(uuid_schema).is_valid("not-a-uuid")
assert not Draft202012Validator(uuid_schema, format_checker=f).is_valid("not-a-uuid")
print("UUID format: annotation vs configured checker OK")

from urllib.parse import parse_qs
assert parse_qs("state=PAID&state=PENDING") == {"state":["PAID","PENDING"]}
assert parse_qs("state=PAID,PENDING") == {"state":["PAID,PENDING"]}
for required in ([], ["note"]):
    for typ in ("string", ["string","null"]):
        s = dict(type="object", required=required,
                 properties={"note":{"type":typ}})
        assert Draft202012Validator(s).is_valid({}) == (not required)
        assert Draft202012Validator(s).is_valid({"note":None}) == isinstance(typ,list)
a = {"type":"object","required":["cardLast4"],"properties":{"cardLast4":{"type":"string"}}}
b = {"type":"object","required":["iban"],"properties":{"iban":{"type":"string"}}}
both = {"cardLast4":"1234","iban":"TEST"}
assert Draft202012Validator({"anyOf":[a,b]}).is_valid(both)
assert not Draft202012Validator({"oneOf":[a,b]}).is_valid(both)
print("query decoding, presence/null, anyOf/oneOf OK")
~~~

本次在 Python 3.12.16、PyYAML 6.0.3、jsonschema 4.26.0 实测：上述 11 组 Order 断言、Schema 自检、query 解析、缺失/null 和组合校验全部通过。环境没有 URI format 可选检查器（即使启用 FormatChecker 也不强制 URI），因此 URI 检查分支未运行；UUID 检查器对非法字符串正常拒绝。未运行完整 OAS validator。

实验同时回答一个陷阱：wrong-unit 被接受不是校验器 Bug，而是 integer 约束根本不知道订单数据库金额。下一步应以真实 fixture 验证 P10 的金额映射，而不是继续堆正则。


## 5. OpenAPI 治理：每一道检查提供什么证据

### 5.1 版本控制、Lint 与 Compatibility Diff

把设计文件、复用组件、文字语义、示例和工具配置纳入版本控制，PR 显示契约变化而不只显示生成代码。发布不可变规范制品及摘要，API Catalog（接口目录）关联负责人、支持版本、访问方式、弃用状态与部署，不能只堆 Swagger UI 链接却找不到责任人。

Lint（静态规范检查）检查可执行的团队规则，例如 operationId 唯一、path 参数完整、错误响应存在、分页参数上限和安全声明。规则应解释目标与例外：健康端点可匿名，但必须显式审查；不能为过 Lint 给所有接口机械添加一个从不实现的错误响应。

Compatibility Diff 比较候选与已发布规范，识别字段删除、类型/必填/范围和状态变化。基线要选真正支持中的版本，而非随便比较主分支最新；工具应固定版本，误报/漏报通过可追溯例外处理，不能把退出码永久忽略。

结构差异无法读懂“分改成元”“默认排序反转”“原来同步完成现只接受”。这些需文字变更审查、业务案例和消费者测试。工具门禁越容易制造绿色假象，越要写清它不验证什么。

### 5.2 生成 Client/Server Stub 的收益和陷阱

生成客户端减少手写序列化、路径和错误类型；生成服务接口/Stub 提供方法边界，业务实现依旧需要自己完成。生成模型是传输类型，不应直接作为 ORM Entity 或领域聚合，避免外部字段变化迫使数据库结构和内部规则一起变化。

固定生成器版本、模板、参数和输入摘要，保证可复现；生成后编译与关键序列化测试，不因“生成成功”就认定行为正确。直接改生成目录会在下次覆盖丢失；扩展应放适配器、受控模板或生成器支持的定制点，且模板本身要版本化。

尤其验证可空/缺失、日期时区、大整数、未知枚举、oneOf 等复杂模型与错误 Body。SDK 默认超时和重试也属于交付行为：生成代码对 POST 自动重试可能制造副作用，需应用层配置幂等和恢复，不把生成器的默认策略当业务真理。

### 5.3 实现符合性与文档发布顺序

请求校验可检查路径/参数/Body 是否满足规范，响应校验发现真实状态码、字段和媒体类型偏离。但生产强制响应校验会有性能与可用性成本，可在 CI、预生产、采样观测等位置部署，按风险选择，不能未经预算直接让验证器成为线上单点。

发布时记录规范制品与服务构建关联，Catalog 不能提前把尚未部署能力标成已可用；设计预览与稳定发布分开。Code First 导出应来自明确构建，Contract First 则验证该构建符合已批准规范；两者都要防止手工发布错文件。

发现漂移应判断是实现 Bug 还是规范需要合法演进。不能为让测试绿而无条件把规范更新成线上错误行为，尤其金额、权限与幂等承诺的退化必须经过设计决策。

## 6. CDC 的两个半场：消费者测试与提供方验证

### 6.1 消费者测试必须调用真实客户端代码

Consumer-driven Contract（消费者驱动契约，CDC；此处不是数据库 Change Data Capture）表达消费者真正依赖的交互。消费者使用契约工具启动 Mock Provider，注册预期请求与最低响应，再让自己的实际 API 客户端调用它，断言业务代码正确理解结果。

教学伪代码，不是某个 Pact SDK 的可运行语法：

~~~text
Given provider state: tenant A owns order ord-42 in PAID state
Expected request: GET /orders/ord-42 with required authentication mechanism
Example response: 200 {id:"ord-42", state:"PAID", totalMinor:1234, currency:"EUR"}
Run real consumer OrderClient.getOrder("ord-42")
Assert consumer model keeps totalMinor=1234 and currency="EUR"
Assert presentation formats it according to currency rules, not as 1234 major units
Publish contract with immutable consumer build identity
~~~

若测试仅检查 mock 自己吐出的 JSON，没有调用真实客户端序列化/解析路径，它没有证明消费者能使用接口。若客户端真会读取 currency，契约也必须包含它；只声明 id 一个字段会错过关键依赖。

匹配器应表达真实保证而不是偶然样本：订单 ID 常检查类型/格式，固定业务状态的前置条件下可检查 PAID；traceId 通常无需等于某个固定字符串。过度精确会让无害变化失败，过度宽松会让错单位、错状态通过。对未知枚举回退另建消费者行为测试，不靠一个正常样本推断。

### 6.2 提供方验证真实实现与前置状态

Provider Verification 读取已发布契约，为每个交互建立 Provider State（提供方前置状态），向真实待测实现发送请求，并核对响应匹配。订单查询需准备租户/主体/订单及业务状态，不应直接 Stub Controller 返回契约 JSON，否则只证明复制文档成功。

状态设置必须可重复、交互独立并清理数据，不依赖测试执行顺序或共享环境恰好已有 ord-42。可以替代下游来隔离测试，但要记录证据范围：Repository 全被 mock 时，无法证明真实 SQL 的租户限制和数据映射。

认证处理要谨慎。用测试专用凭证和身份平台/验证器配置，不能关闭安全链后宣称认证契约通过。若为某类交互绕开认证，应将其限定为响应结构验证，另用安全集成测试补真实 issuer/audience、scope 和对象授权。契约制品中不要保存生产 Token、个人数据或客户端 secret。

验证完成需发布“哪个 provider build 验证了哪个 consumer contract”的结果。只在日志写 PASS，没有可追溯版本，就无法判断当前待部署构建与生产客户端是否兼容。

## 7. Broker、版本矩阵与独立发布

Broker 是保存契约、验证结果与部署/发布关系的协作服务，不是业务请求运行时必须调用的代理。它帮助回答“这个候选版本是否验证过当前环境中真实存在的对端版本”。

教学版本矩阵：

| 消费者版本 | 提供方 P10 | 提供方 P11 |
|---|---|---|
| C7，当前生产使用 | 通过 | 通过 |
| C8，候选，需要新增字段 | 失败 | 通过 |

若生产仍是 P10，C8 不能只因为与 P11 通过就先上线；可先部署同时支持 C7/C8 的 P11，再发布 C8。若 C8 已在用，回滚 P11 到 P10 也要重新检查矩阵，不能默认旧版本永远安全。矩阵只反映已验证交互，不证明全部业务能力。

发布门禁（例如 Pact 的 can-i-deploy）要结合可靠的部署/发布记录与消费者选择策略。仅取 latest 契约可能漏掉仍在线的旧版本；移动端或外部应用常有多版长期共存，应登记仍受支持的发布版本，不可把某个 Git 分支头误当全部线上用户。

缺结果是“不知道”，不是通过。新分支契约可使用工具支持的 pending/WIP 等流程避免立刻阻断所有无关提供方开发，但新能力消费者上线前仍要获得必要验证；不能把 pending 永久当免验证标签。例外须有负责人、范围、期限和替代证据。

Broker 权限要保护契约和验证结果的可信性，构建身份尽量不可变。不要复用一个可变版本号覆盖不同内容，也不要随意删除“看起来旧”的消费者契约；退役前用实际部署记录和负责人确认。否则矩阵会展示虚假的安全。

## 8. Mock、Sandbox 与各种测试怎样互补

| 机制 | 主要证明 | 不直接证明 |
|---|---|---|
| OpenAPI 解析/Lint | 描述结构、约定及静态规则 | 服务实际履约 |
| Schema/兼容 Diff | 可表达结构变化风险 | 单位、默认行为和所有消费者依赖 |
| 消费者 Mock 测试 | 客户端构造/理解约定交互 | Provider 实现正确 |
| Provider 验证 | 指定构建满足选中契约 | 未记录交互、真实外部故障 |
| 功能/数据库集成测试 | 领域规则、持久化与隔离边界 | 所有消费者都能解析 |
| Sandbox/E2E | 部署链路的代表性真实交互 | 无限负载和所有故障均安全 |

由同一规范生成 Mock 可让前端并行开发，Sandbox 提供受控测试环境与凭证，帮助验证更完整集成。它们应标明模拟数据、支持范围和重置方式，避免被误当生产；真实支付只用沙箱，不在测试中发送真实扣款。

Mock 可能一直返回一个合法 200，掩盖 404、超时、授权拒绝与未知枚举。需要明确失败场景、延迟和数据状态，但模拟延迟不等于生产性能证明。Sandbox 也可能部署滞后、数据太少或安全配置放宽，必须核对它与生产的差异。

CDC 不替代 Provider Functional Test：例如库存扣减非负、幂等同键并发、事务回滚和退款状态机需要服务端测试。也不替代少量关键 E2E：证书、网关路径、CORS、身份平台、序列化与网络配置可能在真实链路出错。测试策略按风险组合，不用一个工具宣称删除其他所有测试。

## 9. Breaking Change：结构、行为与安全逐项判定

请求新增必填、缩小合法范围、禁止原来允许的 null，通常使旧请求失败；响应删除保证字段、改变类型或状态码会破坏读取。响应新增枚举、optional 字段也可能使严格 SDK 失败，不能把任何“添加”一概归为安全。

改变默认排序、金额单位、错误 code 或同步完成语义，可能在结构不变时破坏业务；新旧 Schema Diff 看不出这些变化。PR 应给具体旧请求/响应与消费者动作的前后对比，解释为什么仍兼容或如何迁移，而不是只写“非破坏性重构”。

安全修复有时必须收紧错误放行行为，不能为了兼容保留越权。应明确安全风险、受影响客户端、迁移/应急路径与审计，采用受控流程，而不是把所有授权变化当成无需说明的内部细节。

性能也影响契约：新增昂贵字段让响应超出消费者超时，或 totalCount 造成每页大扫描，可能在生产上失败。规范可以描述预算，但需要真实测量与压测验证，不能因为 response schema 正确就忽略延迟与容量。

## 10. 一个从设计 PR 到部署的完整流程

先用订单查询纵向切片：消费者列实际读取字段和恢复动作，提供方列授权与数据约束。设计 PR 提交 OAS、文字语义、成功和失败示例、版本影响及 Owner；共同评审金额单位、未知状态和 404 隐藏政策。

CI 首先固定工具版本并解析/解析引用，检查 Lint、示例和发布基线 Diff。随后生成客户端/服务接口并编译，验证缺失/null、错误解析等边界；实现映射到领域类型，不直接暴露 Entity。规范样例与 Schema 要互相校验，避免样例本身长期错误。

消费者测试调用真实客户端并发布不可变契约；提供方准备隔离状态、启动真实接口验证选中消费者版本并发布结果。数据库、授权与并发功能测试独立运行；关键 E2E 穿过网关/身份链路。所有结果关联同一个待发布构建，不能拿昨天构建的通过证明今天制品安全。

部署前查候选与目标环境/支持发布的矩阵，未知或失败按规则阻断。部署后记录版本，更新 Catalog 稳定制品与环境指向，观测错误/延迟/契约漂移。回滚也需矩阵和数据兼容判断，不能在紧急时刻默认向后随便退。

外部消费者无法直接提交 Pact 时，可提供公开 OAS、官方 SDK、代表性客户端回归套件和 Sandbox，并结合客户登记与使用观测。CDC 在已知团队间价值高，不能假装能穷举互联网所有客户端。

## 11. 故障推演：所有契约绿了，生产为何仍然失败

教学场景：提供方把金额从分改为元，字段仍是 integer；契约仅用“任意整数”匹配。生成 Mock 与真实接口都通过，消费者却将值再除以 100，显示错误。

问题是契约没有表达/断言实际依赖的单位。修复要恢复旧语义或新增明确字段，消费者测试断言真实模型/显示行为；提供方功能测试以业务金额验证序列化。不能为测试绿而把消费者断言也同步改错，必须先确认权威业务含义。

另一场景是只验证最新 C8，而生产仍有 C7。P11 删除 C7 依赖字段，latest 验证通过但旧用户报错。修复选取真实支持版本、记录部署关系，并把未验证视为未知。契约文件本身保存正确也不够，选择和门禁逻辑同样是架构的一部分。

如果接口结构正确但跨租户泄露，说明状态和权限测试不足；若一直 Mock Repository，则它从未验证 SQL 范围。补充不同主体/租户、不可见对象、批量导出与缓存测试。绿色结果必须解释“验证了什么”，不能等同所有风险归零。

## 12. 面试完整回答与深入追问

### 12.1 “Contract First 有什么实际价值？”

可表达回答：“它在实现前让消费者和提供方共同确认输入、响应、错误与业务语义，支持双方并行开发。我会把 OAS、示例、文字约束和工具配置版本化，生成边界代码但保持领域模型独立，再用实际接口符合性和消费者契约验证防漂移。成本是治理和同步，所以从真实纵向用例开始，不先写不可实现的大而全规范。”

追问：“Code First 就不合适吗？”答案：不是。已有服务可从代码导出，但生成制品必须评审、与稳定基线比较并验证运行行为。关键是明确权威来源与可验证流程，不是选择一个名字后自动获得一致性。

### 12.2 “CDC 到底验证谁？”

可表达回答：“消费者测试通过 Mock 检查自己的真实客户端能构造请求并理解响应，产生它依赖的契约；提供方验证用对应前置状态调用真实实现，证明某个提供方构建满足这份契约。两边证据与不可变版本进入 Broker，部署前检查目标环境中实际可能共存的版本组合。”

追问：“只跑消费者测试为什么不够？”答案：Mock 是按预期返回，生产者即使从没实现该接口也可能通过。必须验证真实提供方，反过来只有服务测试也不能证明客户端实际解析正确。

### 12.3 “为什么 CDC 不替代 E2E？”

可表达回答：“CDC 缩小了交互验证范围并提供快反馈，但不覆盖所有业务不变量和部署基础设施。数据库事务、真实认证、网关路由、TLS、故障恢复和性能需要其他层证据。我会用契约覆盖大量已知边界，保留少量关键 E2E 与专门功能/故障测试，而不是用一种测试证明所有东西。”

追问：“测试太多如何控制成本？”答案：按失败风险分层，快速结构检查最前，契约只表达真实依赖，昂贵 E2E 选择关键路径。删除重复且无独立证据的检查，不能把关键故障窗口一并删掉。

### 12.4 “Breaking Change 怎样识别？”

可表达回答：“先分别看请求接受范围与响应保证，再看单位、默认、状态码、错误和恢复语义。Diff 找结构变化，消费者测试找真实依赖，业务审查和负载测试补行为与性能。新增字段和枚举也要检查真实 SDK；安全修复允许必要收紧，但应有明确沟通和迁移。”

追问：“Schema 都没变呢？”答案：金额单位、排序、同步变异步、权限和幂等窗口都可能变。契约必须包含文字和行为测试，不能只比较 JSON 类型。

## 13. 扫雷自测与完整推理答案

### 13.1 OAS security 写了 Bearer，是否已保证订单只被所有者读取？

没有。它描述认证方案，不执行验签、受众检查或对象政策。实现需验证 Token 和可信租户/主体，数据查询限定范围；测试要包含同角色他人订单与跨租户。

### 13.2 required: [note] 是否代表 note 不能为 null？

不能单独推断。required 控制成员存在，允许类型控制 null。3.1 可用联合类型表达可空；缺失与 null 要分别测试，不依赖生成器恰好如何映射。

### 13.3 example 是 1234，匹配任意整数是否能保护金额单位？

不能。样例不是完整语义断言，宽匹配只证明数值类型。需明确最小单位并让实际消费者/提供方以业务金额验证解释，不只检查反序列化不报错。

### 13.4 C8 对 P11 通过，当前生产 P10，能直接部署 C8 吗？

不能据此判断。需要 C8 对当前 P10 或实际将共存版本的验证结果；若 P10 不满足，先部署兼容旧新消费者的 P11，再发布 C8，并记录部署关系。

### 13.5 Provider State 直接让 Controller 返回预设 JSON，有何问题？

只证明测试夹具能复现期望，没有验证真实路由、映射与业务读取。应准备前置数据/依赖并调用真实待测实现；必要隔离下游时明确范围，补数据库与权限集成验证。

### 13.6 生成代码为何不直接当 Domain Model？

它服务传输契约和工具，字段与可空策略会随外部 API 改变。直接绑定领域/持久化会把接口变化传到核心模型，暴露内部字段并增加迁移耦合。用适配层明确映射和校验。

### 13.7 Broker 没有失败结果，能否理解为可上线？

不能。缺验证是未知，可能选错消费者、未发布结果或从没测过。门禁需检查具体候选和目标环境/支持发布的完整证据，不能把没有红色当绿色。

### 13.8 Mock 能否证明 p99 延迟和取消释放资源？

不能。Mock 的固定响应和延迟没有真实线程、连接、数据库与取消行为。需要真实负载、慢依赖、断连与资源观测实验；模拟帮助准备客户端恢复，不替代承载证明。

### 13.9 规范与实现不一致，应该总是更新规范吗？

不应。先判断规范是否正确承诺、消费者是否依赖，以及实现是否是 Bug。金额/安全/恢复退化不能通过改文档合法化；合法演进则走兼容评审和迁移流程，保留审计。

## 14. 验收与执行边界

静态检查应覆盖规范版本、内部引用、operationId、路径参数、媒体类型、安全方案与示例。用正确 Schema 方言验证合法响应、字段缺失/null、金额范围和错误结构；验证器支持 format 的方式要明确，不把解析 YAML 成功当 OAS 完整有效。

契约流程验收需证明真实客户端被调用、提供方状态隔离、真实接口执行、结果绑定构建、部署/发布记录可靠、回滚也检查矩阵。负面用例包括选择 latest 漏掉生产旧版、缺验证、状态夹具失败和凭证错误。测试制品与 Broker 不含秘密或生产个人数据。

集成验证覆盖数据库映射、真实安全链、不可见对象、网关错误、故障恢复与关键 E2E。发布 Catalog 的制品摘要应与被验证描述一致，防止文档页面指向与服务实现不同版本。

本次已人工核对原主题覆盖、所有正文小节自足性、示例的 OpenAPI 3.1 语义和工具责任边界。已实际通过 YAML 解析、两个组件的 Draft 2020-12 Schema 自检；合法响应及可省略/可空 note、未知 state/额外字段通过，负金额、超出安全整数上限、错误 note 类型和缺 currency 被拒绝。这是组件级检查，未使用完整 OpenAPI 验证器，不证明所有 OAS 规则；未运行 Pact、生成 SDK 编译、真实 Spring 服务或部署门禁，不把流程伪代码宣称为已运行测试。

## 15. 面试前速记

- OAS 描述结构与交互，业务语义还需文字、不变量和行为测试。
- Contract First 与 Code First 都要明确权威来源、制品版本和实现符合性。
- required 是存在，null 是值类型，default 不自动执行业务默认。
- 生成代码是边界适配，不是 Entity；工具、模板、输入版本都要固定。
- 消费者测试验证真实客户端，提供方验证真实实现，两半不能互相替代。
- Broker 记录版本矩阵，部署看实际共存组合，不只 latest，未知不是通过。
- Mock 支持并行开发，不能证明授权、数据库、故障和性能。
- 结构 Diff 加消费者证据，再补行为、安全与性能；绿色结果有范围。
- API Catalog 关联负责人、稳定制品、环境与弃用，发布和回滚都可追溯。

## 16. 一手来源与版本范围

来源供核验和可选追溯，正文已解释必要概念和推理。OAS 固定在 3.1.1 以避免方言混用，不宣称它是最新版本；Pact/Generator 工具执行应按项目锁定版本验证。

- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)：对象、参数、Schema、安全声明及版本语义。
- [Pact 官方：How Pact Works](https://docs.pact.io/getting_started/how_pact_works)：消费者测试、前置状态和提供方验证。
- [Pact Broker：Can I Deploy](https://docs.pact.io/pact_broker/can_i_deploy)：版本矩阵与部署判断。
- [OpenAPI Generator：Customization](https://openapi-generator.tech/docs/customization/)：模板和生成定制；使用方式依工具版本。
