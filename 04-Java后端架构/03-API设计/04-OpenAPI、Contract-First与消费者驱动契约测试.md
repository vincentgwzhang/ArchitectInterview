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

JSON Schema 的 integer 判断的是数值是否为整数（例如 JSON 1.0 也可满足 integer），不是原始 JSON 数字的词法表示；若需要禁止小数点写法需在报文解析或业务层定义额外约束。JSON 中 null 是值，缺失是没有 key；Java DTO 的 String note 可能把两种输入都映射为 null，PATCH 等有不同语义时必须用能保留 presence 的模型或原始对象（不在本章展开补丁设计）。在 3.0.4 可用 `type: string` 与同一 Schema Object 中 `nullable: true`；其他约束仍可能排除 null。将 3.0 文档只改 openapi 字段不够，需迁移方言和验证输入。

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


## 5. 工具链：每一个命令的输入、输出与失败界限

### 5.1 解析、Lint、Compatibility Diff 是三种不同检查

假设已发布 S1、候选 S2、规范和实现都在 PR，分别运行：

| 步骤 | 输入 → 输出 | 具体失败（而前一步可能绿） |
|---|---|---|
| YAML 解析/OAS 引用解析与规范校验 | YAML → OAS 对象图 | YAML 可解析但 responses 的引用 #/components/schemas/Orders 不存在 |
| Lint | OAS + 团队规则 → 违规位置及严重级别 | operationId 缺少或重复，404 无应用统一错误描述 |
| Compatibility Diff | S1 + S2 → 结构变更与方向 | S2 将 Order.currency 从 required 移除，S1 对消费者承诺不再成立 |
| Implementation conformance | 编译制品的真实 HTTP + S2 → 状态、参数、媒体、Schema 匹配 | S2 有 currency，但真实 P11 仍漏字段 |
| CDC 和行为验证 | 具体消费者交互 + P11 | S2 中仍有 currency 和 totalMinor，但金额单位发生变化 |

不要把 Lint 和规范本身混同：operationId 可选，但项目可以要求每个公开 operation 都显式提供；匿名健康检查也可以合法地覆盖顶层认证，而不是给每个端点盲加认证规则。门禁在 PR 报出具体 operation/schema/path，而非只对文件行数或命名评分。比较基线要选仍承诺支持的已发布版本，不只是当前 Git master；若 S0、S1 都受支持，两者均要检查。

一种可实施的 CI 作业（命令为示意，需安装并按项目锁定 OpenAPI Generator、Spectral 和 oasdiff 的版本，未在本机运行）：把基线已发布制品下载为 baseline.yaml，候选为 openapi.yaml。以 Spectral 为例，.spectral.yaml 可以从预置 OAS 规则开始，再明确项目规则和允许的例外：

~~~yaml
extends: ["spectral:oas"]
rules:
  operation-operationId: error
~~~

原规范有 getOrder；删除该 operationId 后仍可能是一份合法 OAS，但这个规则应在 operation 位置报告错误。

~~~bash
set -e
openapi-generator-cli version
openapi-generator-cli validate -i openapi.yaml
spectral lint openapi.yaml --ruleset .spectral.yaml
oasdiff breaking baseline.yaml openapi.yaml
~~~

第一条记录实际工具版本；第二条只验证描述（工具对 3.1 的覆盖有版本差异，需选支持 3.1 的验证器补全），第三条执行显式规则集，第四条检查相对于基线的破坏性变化（项目应按锁定版本验证严重度与退出码策略）。CI 要有已知必失败的负例，例如删除 currency，实测工具是否使作业失败；不应把任意非零状态当作可忽略告警，网络、工具运行失败也是缺证据。静态 Diff 不读业务单位和 UI 行为；如果候选所有结构关键词不变，只把 description 的 minor units 改成 major units，也需要明确人工评审与功能验证。

### 5.2 生成器怎样从 OAS 产生代码

以 OpenAPI Generator CLI 的 Java client 与 spring server generator 为例（具体版本和 library 要在项目锁定；以下为命令示意，本次未下载工具/未执行）：

~~~bash
openapi-generator-cli config-help -g java
openapi-generator-cli config-help -g spring
openapi-generator-cli generate -i openapi.yaml -g java -o build/client
openapi-generator-cli generate -i openapi.yaml -g spring -o build/server \
  --additional-properties=interfaceOnly=true
~~~

生成器读取操作、Schema、参数和响应，建立内部模型，再经语言模板输出类、方法、序列化配置等。`-i` 是规范，`-g` 选择目标生成器，`-o` 输出目录，`interfaceOnly=true` 是 spring 生成器配置，只生成接口 stub 而非完整服务器文件；不是任何生成器都支持。实际 Java 方法签名、HTTP library、包名和返回包装随版本/配置变化。概念上的接口边界如下（伪 Java 签名，不是对某版本生成内容的保证）：

~~~java
// generated boundary
OrderDto getOrder(String orderId);
// application adapter (our hand-written code)
OrderDto mapped = mapper.fromDomain(orderService.findVisible(orderId, trustedSubject));
~~~

调用链：生成客户端填充 path（URL 编码）、构造请求 header、发出 HTTP、依据实际状态/媒体解码 DTO 或错误；生成服务 stub 帮助定义路径、参数、响应的结构，但接口本身不会鉴权、执行业务 SQL、决定重试。构建流程应先清空属于本次生成的输出目录后再生成、编译、跑边界测试，禁止把自写业务逻辑放进下次会被覆盖的生成目录。

具体的生成边界测试：

| 输入变化 | 生成/编译能证明什么 | 仍需验证 |
|---|---|---|
| operationId getOrder → findOrder | 新 SDK 可生成，但旧源码 getOrder 调用可能编不过 | 已发布 SDK 兼容策略与旧客户端 |
| note 缺失 vs null | 类型可能相同 | JSON presence 解释是否满足契约 |
| state 新增 ON_HOLD | 新 SDK 可能生成成功 | 旧 SDK 的 enum 解析及 UNKNOWN 行为 |
| totalMinor=9007199254740991 | Java long 可容纳 | 前端不使用浮点近似进行金额计算 |
| 503 application/problem+json | 成功模型可编译 | SDK 能否区分状态及解析 Problem |
| oneOf 两个分支 | 类型可能生成为接口/包装 | 两分支均符合/均不符合是否正确拒绝 |

Java generator 文档有 enumUnknownDefaultCase 等选项：在适用生成器和 library 下可生成未知值回退。若启用后只得到固定 UNKNOWN sentinel，原始未知字符串可能丢失；本章读取契约要求保留未知值，须实际测试生成结果或维持开放字符串和显式映射。生成器不是领域模型：把 DTO 当 JPA Entity，新增外部 JSON 字段可能意外修改表和持久化规则；把它作为 adapter 边界，独立映射和验证。选择固定版本、具体 library、模板、CLI 参数和输入摘要；修改共用模板须重新编译所有受影响 SDK。客户端超时和重试同样要实际配置，尤其不要因生成器默认值对有副作用的请求无条件重试。

### 5.3 在运行报文上校验与发布顺序

例如 P11 返回 HTTP 200、Content-Type: text/html 和网关错误页，即使某一段 JSON 包含合法 Order 字段都不能当契约成功。校验顺序是：识别真实 operation（method/path template）→ 校验输入（位置和参数编码、Body）→ 执行业务 → 按实际 status 选响应定义 → 按响应 Content-Type 选 Schema → 验证结构和额外跨字段断言。status、媒体、header 或 $ref 选择错了须定位前一步，不是拿成功 Schema 校验所有 Body。

在 CI 发真实请求校验能快速发现实现漂移；若生产逐响应执行复杂 JSON Schema 验证需要 CPU、内存及解析时间（例如 1000 请求/秒、每个额外消耗假设 2ms CPU，则仅该步骤约需 2 个 CPU core 的忙碌时间，不是实际测量）；响应已产生后强制阻断也可能影响线上可用性。先用 CI 和预生产验收全量、生产采样检测和结构化指标并避免记录敏感数据，按测量决定是否强制。请求边界上的验证必须区分输入错误与服务故障，不要用验证器超时伪装成业务 400。

API Catalog 至少记录：API id、Owner、支持版本 S1、不可变规范制品摘要、服务构建 P10/环境、认证方式和弃用日期。设计中的 S2 可以作为预览但不能标记为已可调用；在生产成功部署并验证对应制品后再切换稳定文档。若 P11 不符合 S1，先定位实际错误、规范错误还是已批准演进；不能只是把规范改成错金额或越权响应让检查绿。

## 6. CDC：消费者测试与提供方验证的两次真实执行

### 6.1 Interaction 的最小对象和匹配规则

在 HTTP Pact 中，Consumer 发起请求，Provider 应答；两者是应用身份而非 Git 分支。一个 pact 文件含若干独立 Interaction（交互）。一个正常查询交互的逻辑模型如下（说明对象含义，不冒充某 Pact 版本的完整文件格式）：

~~~text
consumer=SupportWeb, provider=OrderApi
interaction="read paid order"
  providerState="Alice can see paid order ord-42, EUR 12.34"
  request.method=GET
  request.path=/orders/ord-42
  request.header.Accept=application/json
  request.Authorization=Bearer <synthetic credential>
  response.status=200
  response.Content-Type=application/json
  response.body example={id:"ord-42",state:"PAID",totalMinor:1234,currency:"EUR"}
  response.matchingRules:
    id == "ord-42", state == "PAID",
    totalMinor == 1234, currency == "EUR"
~~~

示例值（example）用于 Mock 返回给消费者；matching rule 用在比较实际报文。给出固定值的主要理由是 provider fixture 确定：订单金额已知，匹配类型会丢失重要不变量。对动态 ID/traceId，可改成 string 类型或约定格式的 regex；正则要锚定实际格式，否则可能仅部分匹配。在 Pact 的通常 HTTP 匹配模型中，精确限制实际发送请求，响应按消费者声明的最小依赖检查；额外未期望响应 JSON 成员一般不会使匹配失败。数组/空列表、内容类型、匹配器级联有版本及实现差异，需要明确指定数量/元素匹配策略并验证。

| Provider 真返回（其他依赖不变） | 精确 amount/state | 若只用 integer 类型 + string state |
|---|---|---|
| 1234 / PAID | 通过 | 通过 |
| 12 / PAID | 失败，因为已知金额 fixture | 错误通过 |
| 1234 / CANCELLED | 失败 | 错误通过 |
| 缺 currency | 失败 | 失败（如果声明了该字段） |
| body 多出 note:"x" | 通常通过 | 通常通过 |

不要断言每次 traceId 恰好等于 t-1 或整个 JSON 字符串字节完全相同；这样的契约把随机值/字段顺序视作保证，制造无谓耦合。相反，不能只声明任意字符串 state，若测试前置条件就是已支付订单。消费者对未知值另有客户端行为测试，必要时建立独立契约交互，而非依靠 PAID 的正常样本推断。

### 6.2 消费者侧：先启动 Mock，再执行真实客户端

Pact JVM 的 JUnit 5 消费者扩展使用 `@PactConsumerTest`、`@Pact` 和 `@PactTestFor` 将描述和测试方法绑定；由 extension 启动本地 Mock Server，将 MockServer.getUrl() 注入真实 OrderClient 的 base URL。以下展示 Pact JVM 4.4.x 文档中的 API 组合（请求/响应 builder 与项目客户端省略 import/构造，未编译执行；可用于迁移到锁定版本）：

~~~java
@PactConsumerTest
class OrderContractTest {
    @Pact(consumer = "SupportWeb", provider = "OrderApi")
    RequestResponsePact readPaid(PactDslWithProvider builder) {
        return builder
            .given("Alice can see paid order ord-42, EUR 12.34")
            .uponReceiving("read paid order")
            .method("GET").path("/orders/ord-42")
            .headers("Accept", "application/json",
                     "Authorization", "Bearer test-token")
            .willRespondWith().status(200)
            .headers("Content-Type", "application/json")
            .body(new PactDslJsonBody()
                .stringValue("id", "ord-42")
                .stringValue("state", "PAID")
                .integerType("totalMinor", 1234)  // 示例值；只匹配整数类型
                .stringValue("currency", "EUR"))
            .toPact();
    }

    @Test
    @PactTestFor(pactMethod = "readPaid")
    void readOrder(MockServer mock) {
        // OrderClient 是消费者生产代码，配置的是本地 mock 地址和测试凭证
        var model = new OrderClient(mock.getUrl(), "test-token")
                        .getOrder("ord-42");
        assertEquals(1234L, model.totalMinor());
        assertEquals("EUR", model.currency());
        assertEquals("PAID", model.state());
        // 真实客户端格式化/展示逻辑也应有 EUR 12.34 的断言
    }
}
~~~

这个 DSL 特意展示了陷阱：integerType 的 1234 是样本，不等于金额匹配 1234。若使用精确匹配，可将 body 用固定 JSON 字符串（默认按实际响应结构和值匹配），或按锁定版本使用其精确数值 DSL。消费者侧单元测试即使断言 1234，Mock 本来就返回 1234；如果 pact 文件的规则仅匹配整数，Provider 验证仍可能放过 12。所以既要消费者理解正确，又要提供方将已知业务金额转换正确。

Mock 收到 GET /orders/ord-42 + 期望 headers 才返回预定 200；若真实客户端误拼 /order/ord-42、漏 Accept 或发送 POST，交互不匹配并由测试报告。若只把 Mock JSON 读入 assert 而未发出期望真实请求，工具应发现未消费的 Interaction；若测试仅用假的 OrderClient 返回构造对象，无法覆盖真实序列化路径。通过后生成 pact JSON，本地输出目录按工具配置（通常 target/pacts 或 build 下相应目录）；CI 将契约发布为不可变消费者构建身份 C7，不能复用 C7 覆盖不同客户端二进制。不要手工改 pact 文件规避失败。

### 6.3 提供方侧：Provider State 不是 Mock 响应

OrderApi 的 verifier 取该 pact，按每个 Interaction 设置前置状态，执行真实请求并比较响应，而不是直接 Stub Controller：

| 交互 | fixture 初态 | 请求 | 真实实现应返回 |
|---|---|---|---|
| read paid order | 重置数据；A / Alice / ord-42 / PAID / EUR12.34 | Alice GET ord-42 | 200，已知字段和金额 |
| order not found | 重置后 ord-42 不存在；Alice 有有效测试身份 | Alice GET ord-42 | 404 Problem |
| order not visible | 重置后 ord-42 属于 B 或 Bob，无 Alice 可见性 | Alice GET ord-42 | 同外部 404 契约 |

状态 fixture 是准备 DB、身份、下游等，不是把期望 JSON 写入 mock Controller。若先运行 read paid order，然后 order not found 未清理 DB，就会依赖执行顺序；并行验证还可能互相删 fixture。每个交互具备独立数据空间或串行重置、teardown，不使用生产数据。

Pact JVM provider JUnit 5 扩展的关键 API 是 `@State("...")`（状态名与契约严格对应）、配置待测 HttpTestTarget（真实本地服务端口）、`@TestTemplate` 及 `PactVerificationInvocationContextProvider`，然后 `context.verifyInteraction()` 发实际请求并断言。待测服务可能是本地 Spring Boot 真实 HTTP + 测试 DB；可 stub 第三方下游以稳定前置条件，但若 Repository/安全链一起 stub，证据只覆盖映射等部分，不验证真实 SQL、真实 token 和对象授权。对于动态认证，provider test 可以注入本地测试凭证（不能随便改契约请求、把真实鉴权绕过）。使用经过测试的 token 验证器与受控 test issuer/audience；若刻意替代它，另建真实安全集成测试。契约和测试日志中只用合成数据，绝不发布生产 token/密钥。

对于 Pact JVM 4.4.x 从 Broker 加载的 pact，将 pact.verifier.publishResults=true、pact.provider.version=P11、pact.provider.branch=main（需要 Broker 支持 branch）传给实际测试 JVM，才能把结果与构建绑定；Gradle/Maven 的构建 JVM 不一定自动把 -D 属性传给测试 JVM，需配置 test system properties。若本地测试通过但 Broker 查询 P11 仍未知，首先核对这些参数和发布日志，不要重新标记绿色。

操作顺序：读取契约 → 调用相匹配的 @State fixture → 建实际 HTTP 请求 → 向指定 provider build 发送 → 比状态、header、body/matcher → 上报具体 build 的验证结果。fixture 失败不是“没有找到用户所以正常 404”；该交互不可验证，流水线失败或未知。

### 6.4 可运行的小型 HTTP 实验：亲手观察两半验证的区别

以下用 Python 标准库的 loopback HTTP server 演示最小机制（非 Pact 引擎，非真实 JWT 或 DB，不冒充框架兼容性实验）。消费者真实发 HTTP 并解析 JSON；provider 用已知记录和固定 test-token 处理请求。Mock 固定响应，只用于消费者侧。测试 provider fixture 和错误金额的具体差异。所有数据均为本地教学数据。

~~~python
import json
from contextlib import contextmanager
from http.server import BaseHTTPRequestHandler, HTTPServer
from threading import Thread
from urllib.request import Request, urlopen
from urllib.error import HTTPError

sample = dict(id="ord-42", state="PAID", totalMinor=1234, currency="EUR")

def problem(status):
    return status, {"status": status, "code": "NOT_VISIBLE" if status == 404 else "AUTH"}

@contextmanager
def serve(fn):
    class Handler(BaseHTTPRequestHandler):
        def do_GET(self):
            status, data = fn(self.path, self.headers)
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.end_headers()
            self.wfile.write(json.dumps(data).encode())
        def log_message(self, *_):
            pass
    with HTTPServer(("127.0.0.1", 0), Handler) as server:
        t = Thread(target=server.serve_forever, daemon=True)
        t.start()
        try:
            yield f"http://127.0.0.1:{server.server_port}"
        finally:
            server.shutdown()
            t.join()

def real_client(url, token="test-token", path="/orders/ord-42"):
    r = Request(url + path, headers={"Accept":"application/json",
                                      "Authorization":"Bearer " + token})
    try:
        with urlopen(r, timeout=2) as res:
            return res.status, json.load(res)
    except HTTPError as e:
        with e:
            return e.code, json.load(e)

def mock(path, headers):
    if (path, headers.get("Authorization"), headers.get("Accept")) != (
        "/orders/ord-42", "Bearer test-token", "application/json"
    ):
        return 400, {"code":"REQUEST_MISMATCH"}
    return 200, sample

def provider(visible=True, bad_unit=False):
    def respond(path, headers):
        if headers.get("Authorization") != "Bearer test-token":
            return problem(401)
        if path != "/orders/ord-42" or not visible:
            return problem(404)
        return 200, dict(sample, totalMinor=12 if bad_unit else 1234)
    return respond

def match(status, data, exact):
    return (status == 200 and data.get("id") == "ord-42"
            and data.get("state") == "PAID" and data.get("currency") == "EUR"
            and (data.get("totalMinor") == 1234 if exact
                 else type(data.get("totalMinor")) is int))

with serve(mock) as url:
    assert real_client(url) == (200, sample)
    assert real_client(url, path="/order/ord-42")[0] == 400
    print("consumer: real request OK; wrong path rejected")
with serve(provider()) as url:
    status, data = real_client(url)
    assert match(status, data, exact=True)
    assert real_client(url, token="bad")[0] == 401
    print("provider: expected fixture and auth branch OK")
with serve(provider(visible=False)) as url:
    assert real_client(url)[0] == 404
    print("provider: non-visible fixture -> 404")
with serve(provider(bad_unit=True)) as url:
    status, data = real_client(url)
    assert match(status, data, exact=False)
    assert not match(status, data, exact=True)
    print("wrong amount: loose matcher PASS; exact matcher FAIL")
~~~

本次在 Python 3.12.16 本地 loopback 实测四行输出均符合预期：正常请求成功、错误路径 400、正确 fixture/认证分支、不可见 404、错误金额宽匹配通过而精确匹配失败。

在真实 Pact 中，上述 mock 的注册/匹配、缺失请求检测、matcher 表达、状态提供和结果发布由工具实现；本实验只展示可重现的 HTTP 行为和断言方向，简化的 Problem/Content-Type 不是第4节完整 OAS 合规实现。实际生产测试必须同时运行第4节的报文结构断言。改变 bad_unit=True，消费者的 mock 测试仍通过：只有提供方实际输出或功能集成测试能发现 bug；把 visible 改成 False，200 交互必然失败，需要按交互 fixture 重置，而非让测试依赖上一次 200。

## 7. Broker：版本、验证结果、环境与部署顺序

### 7.1 版本矩阵的关系

Pact Broker 保存并关联以下对象，不在业务 HTTP hot path 中：

~~~text
consumer application SupportWeb
  C7 ──publishes──> pact content hash H7 ──verified by──> P10 (pass)
  C8 ──publishes──> pact content hash H8 ──verified by──> P10 (fail)
                                      └──verified by──> P11 (pass)
provider application OrderApi
  P10, P11 ...
environment production
  deployed SupportWeb=C7, OrderApi=P10
~~~

同样契约内容可关联多个消费者版本，Broker 可复用相同内容已有验证结果；版本必须唯一绑定构建，而不是把不同 pact 都叫 latest。假设 C8 依赖新增的 optional discountMinor 字段，C7 不读该字段（P11 仍保留 C7 全部旧保证）。以下矩阵为教学状态，其中未知意味着没有所需结果：

| 消费者版本 | P10 | P11 | P12（候选重构） |
|---|---|---|---|
| C7 线上 | ✓ | ✓ | ? |
| C8 候选 | ✗（缺 discountMinor） | ✓ | ✓ |

当前 production=C7/P10。C8 虽对 P11 通过，不能直接上线（P10 红）。P11 对 C7 通过，可先部署；P11 rolling deployment 的一半实例仍旧 P10 时，C8 可能收到不含 discountMinor 的响应，因此不能提前发 C8。等 P10 完全下线、记录 P11 部署后，C8 才能根据实际环境门禁发布。之后若要回滚 P11→P10，C8/P10 为红，必须先回滚/禁用依赖新能力的客户端并确认不再运行，或走兼容修复，不能只看 P10 曾经运行过。

再问 P12 能部署吗？若 C7 仍受支持（例如移动客户端旧版本无法全部替换），C7/P12=? 即缺证据，不能批准。若 C7 已正式退役且没有实际调用者、唯一生产版本 C8，P12 的 CDC 矩阵可通过，但仍要数据库、权限、性能、运行故障等独立验收。P12 验证 C8 通过无法证明不存在旧消费者；错误登记环境会让矩阵回答错误的问题。

### 7.2 CI 中具体的 Broker 命令和状态变化

使用支持 based-on-environment 的 Broker/CLI 版本。以下为 pact-broker CLI 官方命令形状，所有值均为教学示意，未运行、不连接真实 Broker；实际版本号用构建 commit/artifact id，凭证经 CI secret 注入，环境/应用标识预先配置：

~~~bash
# Consumer CI: publish after successful local contract test.
pact-broker publish target/pacts --consumer-app-version C8 --branch main \
  --broker-base-url "$BROKER_URL"

# Provider CI: select relevant pacts, verify real P11, publish results
# through the verifier, identifying provider version P11 and its branch.

# Gate before P11 rollout
pact-broker can-i-deploy --pacticipant OrderApi --version P11 \
  --to-environment production --broker-base-url "$BROKER_URL"

# Only AFTER successful rollout and old P10 is no longer serving:
pact-broker record-deployment --pacticipant OrderApi --version P11 \
  --environment production --broker-base-url "$BROKER_URL"

# Consumer candidate gate; before P11 rollout -> NO, after -> YES (matrix)
pact-broker can-i-deploy --pacticipant SupportWeb --version C8 \
  --to-environment production --broker-base-url "$BROKER_URL"

# After actual web rollout:
pact-broker record-deployment --pacticipant SupportWeb --version C8 \
  --environment production --broker-base-url "$BROKER_URL"
~~~

can-i-deploy 所需组合来自目标环境实际部署/支持版本及已登记集成关系；流水线以退出状态作为门禁，失败和未知都不能当作成功。若验证结果还在异步产生，可以按 CLI 支持的重查配置/有界等待重试查询；超过预算仍未知就阻断或经过显式风险审批，不能造假 PASS。record-deployment 会替换该环境相应 application instance 之前的部署记录，所以 rolling 时不能提前调用。长期独立部署实例需用 application-instance 等正式建模能力，而非用一个版本覆盖全部。

移动端/已发布库不因为新版本上架就自动淘汰旧版。使用 `record-release --pacticipant ... --version ... --environment production` 记录新版，旧 release 仍有效；到真正停止支持时再以 `record-support-ended` 标明结束。只有 latest 的契约选择会漏掉仍运行的旧版本。Provider verifier 配置应包含 deployedOrReleased 选择策略以及必要的主分支/匹配分支等，名称和细节依各 SDK 版本；先明确实际要验证哪些版本再配置，而不是任意选最新版。真实发布后如果登记 Broker 失败，应用实际已变但 Broker 未更新，要重试登记并禁止后续依赖该环境的部署，直到状态对齐。

### 7.3 Pending/WIP 与并发门禁陷阱

新契约 H8 提出 discountMinor，而提供方 main 尚未实现。普通 provider 构建若每次强制新需求，会导致所有 main 的无关修复都红。Pact Broker 的 pending pacts（需支持的 Broker/SDK、启用 pending 并提供 provider branch）可使首次未验证过的契约内容失败时不破坏该提供方分支整体 CI，但验证结果仍记录失败；它没有赋予 C8 上线权限。相同内容在 provider 分支成功验证后不再 pending（其他已存在分支的状态按其历史而异）。WIP pacts 用于补充标准选择策略尚未选中的在开发中契约，提前反馈，而非表示已部署。实验分支验证通过不等于 main 的 P10 也通过。

并发发布的反例：T1 检查 C8 对当前 P11 通过；T2 同时检查 P10 回滚对当前 C7 通过；两边各通过后同时部署 C8/P10，组合实际失败。Broker 矩阵查询与编排部署之间不是跨系统原子事务。对互相依赖的发布/回滚，部署管道需基于共享环境的串行 promotion（或兼容窗口使所有可达组合通过），在真正切流前重查并在部署结束登记。对互相独立应用不必全公司全局串行。Broker 不应被业务请求依赖；它不可达时暂停发布、运行系统仍服务。契约及验证结果发布权限应限 CI 身份，构建 id 与 artifact 不可变，避免凭可变版本号覆盖历史验证证据。

## 8. Mock、Sandbox 与各测试层各自负责的失败

设目标是让客服 C7 与新 P11 独立发布。用上述已知订单 fixture 划分证据，不按“测试种类越多越可靠”评分：

| 测试位置 | 初始数据/动作 | 能抓到的故障 | 仍无法证明 |
|---|---|---|---|
| OAS 校验、Lint/Diff | 规范 S1 与候选 S2、正常/错误 JSON | 引用错误、漏 required、旧保证缩小 | SQL、真实解析 |
| 消费者 Mock | 模拟已支付 ord-42；真的调用 OrderClient | 路径误拼、默认 header 缺少、客户端错误处理 | P11 是否实现 |
| Provider Pact | Fixture EUR12.34 → P11 实际请求/响应 | unit 变更、旧字段删除、特定交互状态不符 | 未记录的业务路径 |
| Provider 功能/数据库、安全集成 | A 与 B 各有记录；以 A 的凭证查询 B | SQL 忘记租户条件、事务/领域不变量失败 | 所有客户端实际如何理解 |
| Sandbox/E2E | 完整测试环境（网关+测试 IdP+实际服务+DB） | 网关 rewrite、TLS、CORS、真实 token/路由错误 | 任意负载下都可用 |
| 故障/性能 | 慢 DB、断连接、压测并观测时延与资源 | 超出 deadline、连接池耗尽、取消失效 | 业务不变量自动满足 |

从同一规范生成 Mock 可快速联调，但生成器往往只会从示例返回合法 200；模拟 404、503、长延迟可以验证消费者分支，不会证明真实后端。比照第6节：如果 Mock 每次返回成功，C7 的 503 错误解析完全没有执行过。应加入两个独立交互：未知订单 → 404（显示无记录）；暂时失败 → 503（显示暂不可用，不清空现有有效订单），再单独测网络断连/超时（此时甚至没有 HTTP 响应）。Mock 的 sleep(2s) 也不证明后端数据库取消、线程释放或生产 p99。

Sandbox 是可实际部署和调用的受控环境，与 Mock 区别在于走完整或指定范围的真实基础设施。例如测试 Alice 用 test IdP 发出的 token 访问测试网关，网关把 /api/orders/ord-42 转到 /orders/ord-42。初始环境 P11 和测试 A/B 数据；若 rewrite 少删 /api，直接调用 P11 的 Pact 验证通过，但 Sandbox 得 404。排查先查网关 route 和 upstream status，而不是改 OAS 允许错误路径。Sandbox 应暴露环境构建身份、数据范围、重置策略和与生产差异；支付、消息等副作用仅指向隔离资源，不向真实客户发通知或真实扣款。不要让共享 Sandbox 的状态依赖不受控的别人测试。

CDC 不替代 provider functional test。Pact 捕获“已付款可查询”的交互，不自动证明写接口的余额/库存不变量、幂等同键并发、事务回滚、退款状态机；这些由专门业务测试证明。测试金字塔及其 CI 策略具体划分可见 [持续集成：单元、集成、契约、E2E与性能测试金字塔](../../06-CICD与DevOps/01-持续集成/03-单元、集成、契约、E2E与性能测试金字塔.md)，本章聚焦契约证据的机制而非复述整个测试体系。

## 9. 兼容性判定：请求接受集合与消费者可理解的响应

用 R_old 表示旧协议允许的请求集合，R_new 表示新服务接受的请求集合。想在不升级旧客户端的前提下更新服务，旧合法请求不应因结构变动而变非法，即 R_old 应包含于 R_new（忽略有意的安全紧急变更）。对响应，新服务不应产生旧消费者无法理解的响应；关键是消费方实际接受集合，不一定与开放 OAS 的 Schema 完全相同。

以 S1 单操作为基础考虑候选变化：

| S1 → S2 变化 | 旧端实际行为 | 结论与推导 |
|---|---|---|
| 请求新增必填 header X-Channel | 旧 C7 不发送 | 旧合法请求失效；破坏性，先 optional 或单独迁移 |
| 请求可选 limit 的 maximum 从 100 到 50（假设列表接口） | 旧请求 limit=80 曾合法 | 新拒绝；缩小接受集合 |
| 读取响应增加可选 discountMinor | C7 只读已知字段，解析器允许未知项 | 对这个客户端可兼容；C8 依赖它以后需先部署提供方 |
| 同样新增字段 | 某旧消费者严格拒绝未知属性 | 虽是 additive 也失败 |
| 响应移除 currency | C7 读取币种、D2 不读 | C7 失败；D2 仍通过也不等于履行公开契约 |
| 响应 state 新值 ON_HOLD | 老 SDK 仅已知 enum | 可能反序列化失败；开放字符串+UNKNOWN 的 C7 可以安全显示未知 |
| 503 改为 200 + error 对象 | C7 按 HTTP status 分类 | 调到成功解析器或缓存错误结果；破坏错误契约 |

这里“先 optional”只解决旧请求仍可发；不意味着新消费者自动能读新字段。例：发布 P11 前把折扣字段在 S2 中声明为 optional，C8 若代码写 `response.discountMinor()` 后直接计算金额、未检查缺失，其实际契约应要求该字段。因此仍必须用第7节矩阵控制部署，或 C8 在字段缺失时有经过产品批准的 fallback 并测试。

**结构未变的反例：** 数据源 EUR 12.34 不变，P11 返回 totalMinor=12，整数 Schema 绿；需要以 fixture 的 1234 精确断言；如果业务真的要 major units，应新增名称或新版本、用双读/兼容窗口迁移而非原地改变值含义。类似地，排序默认 ASC→DESC、同步完成→已受理、错误 code 发生变化可能不影响结构，却会改变客户端动作。与兼容迁移、幂等的完整设计见 [前一章：API版本、向后兼容、幂等性与错误模型](03-API版本、向后兼容、幂等性与错误模型.md)。

安全修复不承诺维持错误的放行范围。例如此前 Bob 可看 A，修复后 404，受影响客户端可能报告“变更不兼容”，应明确这是有意收紧错误权限，尽快修复，不为通过旧 Pact 恢复越权。修改测试以反映正确授权需要审批、记录真实风险并沟通，而非把破坏性 Diff 全部关闭。

**非结构兼容性：** C7 预算为 300ms、正常处理假设 80ms，P11 为新增折扣字段每次独立查第三方需 250ms（教学假设，不是 benchmark），串行关键路径约 330ms，即使 JSON 完全合法，调用仍可能超时。选择不在默认返回计算该字段、预先准备数据或独立控制其读取路径，或共同调整有界预算并量测，不是规定所有新字段都引入缓存。Pact 未执行性能证明，需覆盖关键路径和慢依赖的性能实验。

## 10. 从设计 PR 到部署：一次有状态的完整发布

以 C7/P10 已上线、C8 要显示折扣为例。需求约定折扣是订单总额之外准确的最小货币单位 discountMinor，0 表示无折扣。旧 C7 不依赖，P10 没该字段；计划 P11 增加。依照之前知识单元，把流水线工件和门禁串起来：

| 时刻 | 操作/输入 | 结果与继续条件 |
|---|---|---|
| t0 | S1/C7/P10 当前已部署 | 保存稳定 S1 基线和生产部署记录 |
| t1 | S2 PR 增加 optional discountMinor: integer, minimum:0；说明单位 | OAS/Diff/Lint 通过不等于业务通过；审查旧解析器支持未知字段 |
| t2 | 固定生成器生成新 SDK、编译 C8；Mock 固定 ord-42 的 totalMinor=1234、discountMinor=100 | C8 客户端根据已同意业务规则显示折扣 EUR1.00；发布 H8 契约 C8（需要 discountMinor） |
| t3 | P11 实现领域映射；真实状态 fixture 中折扣 EUR1.00 | 验证 C7/H7 和 C8/H8；失败时定位具体交互。另用 DB/权限/负载测试 |
| t4 | Broker gate P11→production | C7/P11 ✓；若生产还有其他受支持消费者，全部所需组合应通过 |
| t5 | 部署 P11，全量替换 P10 后记录部署、发布 S2 稳定制品 | 期间不发 C8，因为 P10 可能返回无 discountMinor |
| t6 | C8 gate→production | 当 P11 已登记且相关组合通过、其他测试完成，发布 C8 |
| t7 | C8/P11 运行，发现另一个 P11 Bug，评估回滚 | C8/P10 ✗，禁止直接回滚；先做兼容 Hotfix P12 并验证双方，或先让 C8 不再运行且记录状态 |

产品要求的字段意义、测试期望、生成输入和发布版本都可回到同一个 PR。不可变 artifact 与测试结果关联，避免测试 A11、部署 A12。一个 PR 对应多个交付制品时，把它们的版本写入 build manifest；基线选的是用户实际使用/承诺支持的规范。把设计预览和稳定发布区分，不可在 t1 提前给接入客户宣告折扣字段可用。契约验证结果与部署记录发布失败应单独告警；若发布结果未知，重试查询具体构建证据，不假设成功。

对外开放 API 无法要求所有外部使用者发布 Pact，仍可使用公开 OAS、版本支持承诺、官方 SDK、多语言代表性客户端回归与 Sandbox；通过客户登记和观测识别迁移风险。没有真实 client coverage 就不能宣称所有未知客户端兼容。CDC 适合有明确消费者、能共同维护交互和独立发布的团队；只有一个紧耦合小模块、随同服务发布且无需异构 HTTP 边界，直接集成测试成本可能更低。对于 GraphQL、gRPC 或异步消息，契约形态和验证工具不同，比较见 [下一章：REST、GraphQL、gRPC与异步API的选择](05-REST、GraphQL、gRPC与异步API的选择.md)。

## 11. 排障推演：所有检查绿但生产失败，如何定位？

| 症状（具体观测） | 定位过程 | 纠正和回归 |
|---|---|---|
| C7 将 EUR12.34 显示成 EUR0.12，HTTP 200，字段为 12 | 比对 raw response → 消费者显示代码 → fixture DB 金额 → 实际 matcher；若只是 integer，类型通过不能保护单位 | 在真实 P11 将 EUR12.34 映射 1234；已知数据上的精确匹配 + 业务断言，保留 C7 格式化测试 |
| P12 被部署，旧 C7 读不到 currency，C8 测试都绿 | 查实际产物及 C7 支持版本、Broker selector/矩阵；发现只选择 latest C8 | 修选择策略、验证 C7/P12 才部署；不得擅自删除旧契约 |
| C8 看见 404，但 Pact 直接访问本地 P11 是 200 | 对比网关 access log、upstream path、token audience、环境真实版本；确定 gateway route 错或 token/主体不同 | 走真实 Sandbox 集成路径并复验；不修改正常交互期待迁就网关 |
| 跨租户读到 order，Pact 绿 | 确认 fixture 是否覆盖 Bob、Repository 是否 mock、生产 SQL 是否限制 tenant | 添加真实 DB 安全测试（A 查询 B→404），保留对应 Provider State |
| Provider CI 测试绿、can-i-deploy UNKNOWN | 查 P11 的实际版本 id、publishResults 属性是否传测试 JVM、Broker 是否接收、部署记录是否正确 | 修发布配置并确认结果、重新 gate；不将 UNKNOWN 当 pass |
| can-i-deploy 绿但 C8 错误率激增 | 核对访问流量是否仍达 P10；新旧版本并存/记录过早；并发部署或回滚 | 恢复兼容路由、停止危险 rollout；确认真实环境状态，串行 gate 与推广过程 |

每个路径都先明确哪条证据覆盖了哪个对象、哪个构建、哪个请求及其初始状态，不要看到 failed HTTP 就盲目归因为网络，也不要为绿色更改规范为生产当前错误行为。发现敏感数据暴露按安全事件及时止损；采集报文差异时应对 token、PII、订单敏感字段脱敏。

## 12. 面试练习：从单个知识点连续追问（非公司官方真题）

### 12.1 概念/对象：OAS 和 CDC 都有 request/response，为什么不能二选一？

**回答：** OAS 给接口的输入范围、输出保证、媒体、安全描述以及供工具解析的对象图；CDC 给某消费者版本实际依赖的交互。P11 漏 currency：D2 pact 可能通过，C7 pact 和公开 OAS 均不通过。OAS 对 wrong-unit=12 可能通过，若 pact 固定 fixture 精确匹配 1234 就不通过。因此结构、业务、消费者证据分别存在，不能用任一文件代替其他验证。

**追问：** Contract First 下还会漂移吗？会。设计 S1 经过评审，P10 的真实序列化可能漏字段；生成代码不能执行正确的业务映射。需从实际构建取 HTTP 响应进行 conformance，并确认发布门户对应 S1。Code First 同样需要把导出制品与外部稳定基线比较。

### 12.2 API/参数推演：query 是 array，为什么改 explode 可能破坏客户端？

**回答：** form+true 给 `state=PAID&state=PENDING`，form+false 给 `state=PAID,PENDING`。如果服务按重复键绑定数组，而收到单个逗号字符串不拆分，初始两个状态被变成一个未知状态；相同 Schema 数组类型不保证运输编码一致。需测试 URI 实际字节和服务解码结果。

**追问：** 把 path 参数 required 改为 false 呢？OAS path 参数必须声明必填；URL 缺失那一段意味着不同 path 或不匹配该 operation，不等价于 query 缺省。**再问：** 所有相同 Content-Type 头都定义成 parameter？不应；媒体表示用 requestBody/response.content，认证用 security，否则工具不能从正确结构理解报文。

### 12.3 Schema 推演：required=[note]、type=[string,"null"] 时，{} 和 {"note":null} 如何判断？

**回答：** 前者缺必需成员，拒绝；后者成员存在、值是允许的 null，通过。若 removed required，则两者都通过；若 type:string，则 null 不通过。default 不自动填充不存在值，Schema validator 不等于对象 mapper。3.0 用同 Schema Object 的 nullable:true，3.1 使用 null 联合类型而非混写。

**追问：** 为什么同时包含 cardLast4 和 iban 的对象能通过 anyOf 但不能通过 oneOf？因为两个分支都成立，anyOf 要至少一项、oneOf 恰好一项。discriminator 的提示并不能改变这个逻辑；加入互斥 const 或明确禁止另一字段后再验证。

### 12.4 安全：security 是 [{bearerAuth:[]},{apiKey:[]}]，是否必须携带两个凭证？

**回答：** 否，这是 OR；同一 Requirement Object 内两个 key 才是 AND。Bearer 正常也只验证身份机制的一部分；Bob 跨租户查询时，处理器必须用可信租户与对象可见性过滤。若安全 schema 和 status 都绿却读取他人的订单，错误在领域与 SQL/缓存边界，不在 JSON Schema。

**追问：** 操作 security:[] 与空 map {} 有何不同？操作级空数组可覆盖全局无需认证；Requirement 列表的一项为空 map 表示匿名也是可选方案。不能为了让 Mock 调用简单就去掉实际接口的认证要求。

### 12.5 Pact 机制：为什么消费者单测断言 1234，供方返回 12 仍然可能通过？

**回答：** 消费者 Mock 由例子生成 1234，真实消费者代码能正确解析；pact 的 integerType 匹配规则只要求整数。供方验证不是重跑消费者 UI，而是对 fixture 真实响应应用记录的匹配规则。要保证单位，对已知金额 fixture 用精确值并测试提供方业务映射；动态 traceId 则适合格式匹配。

**追问：** 为何不把所有字段都检查为精确值？动态的 traceId、时间或生成 id 并非固定，错误锁定示例会导致无意义失败。**再问：** provider @State 直接返回 Pact JSON 呢？测试不再执行真实代码，仅验证复制；应当准备数据，调用真实待测实现，另补安全及真实 DB 测试。

### 12.6 Broker 推演：C7/P10 生产，C8/P11 绿，C8/P10 红。部署/回滚次序？

**回答：** 先确认 P11/C7 绿，并验证其他仍受支持消费者；部署 P11 直到无 P10 处理请求并登记部署。此时 C8/P11 绿才发 C8。若 C8 已在线，P10 回滚会破坏它，先兼容修复，或确保 C8 真正回退/禁用并完成记录。

**追问：** P12/C8 绿，旧移动端 C7/P12 无结果？不能部署，旧版本仍可用表示未知，不是通过；record-release 不取代旧 release。**再问：** 两个独立管道都 can-i-deploy 绿是否一定安全？若一个发布 C8，一个同时回滚 P10，都基于旧快照，就会产生失败组合；需共享环境部署协调或证明所有混合版本兼容。

### 12.7 工程选择：每次 PR 是否都需要完整 E2E 和生产响应校验？

**回答：** 先分辨风险。OAS 解析/Lint/Diff 快速失败，契约测试覆盖已知 HTTP 交互，少量穿过网关+IdP+数据库的 E2E 覆盖部署配置和关键路径，业务/性能测试覆盖独立不变量。复杂 Schema 在每个生产响应上的 CPU 成本需实测；可选择 CI/预生产强校验和生产采样检测。对金融金额或授权不能因契约测试快就取消真实功能及安全集成。

**追问：** 第7节 Broker 不可达怎么办？运行中的服务不应依赖它；部署门禁因缺证据暂停，按恢复流程重查，不能用生产业务路径绕过权限或把 unknown 记录成 green。

## 13. 扫雷自测（含答案与理由）

尝试先独立写出结果，再看答案。所有题都基于本章教学数据。

| 题目 | 答案与推理 |
|---|---|
| YAML 可解析但 responses.$ref 指向不存在的 Orders，OAS 能通过吗？ | 应失败。YAML 只构造对象，引用解析还要逐节定位实际 Schema。 |
| 输入 {}，limit 不必填且 default:20，校验后是什么？ | 仍是 {}；默认值必须由服务或客户端逻辑明确应用。 |
| Order 有 id/state/totalMinor/currency，另有 unknownFlag:true，原规范允许吗？ | 允许。没有设置 additionalProperties:false；但真实 SDK 可有更严格解析配置。 |
| state=ON_HOLD 与 totalMinor=9007199254740992 同时出现时，是否有效？ | 无效。state 开放字符串通过；金额超过上界，整个对象不通过。 |
| currency="ZZZ" 是否保证支持？ | 不保证。正则只检查三个大写字母，需币种领域规则。 |
| 503 的 JSON Problem.status=404，单独 Schema 可能绿吗？ | 可能，404 落在 400–599 之内；需验证外层 HTTP status 与 body.status 一致。 |
| generated Java 方法中 getOrder 改 findOrder，URL不变，是否一定兼容？ | 不一定。旧网络客户端可能可用，但调用旧方法的源码若升级 SDK 可能编译失败。 |
| Provider State 清理漏掉旧 ord-42，预期 404 却返回 200，怎么修？ | 恢复独立 fixture，确认初态和身份，真实请求重新验证；不把 404 断言改为 200。 |
| provider 收到真实 wrong-unit 值12，消费者的 mock 仍返回1234，会有绿吗？ | 会；宽 matcher 可能绿，模型/展示的消费者单测也可能绿；真实 fixture 的精确金额断言能抓到。 |
| 生产还存在 P10 的 rolling 实例，P11 的 Broker verification 绿，C8 可开新能力吗？ | 不可保证；同一 C8 请求可能命中 P10。待旧实例不再服务并登记状态后 gate。 |
| 新的 pending H8 在 P10 失败，但 provider pipeline 绿，C8 可以直接发布吗？ | 不可；pending 只影响提供方构建处理方式，验证结果仍失败。 |
| 可以把旧消费者契约删除来让 P12 部署通过吗？ | 不应。如果仍受支持，会丢掉真实依赖证据；应按实际部署/支持状态管理，只有退役后更新记录。 |
| 真实 Provider 验证已通过，是否证明数据库事务及 p99 目标？ | 不证明。验证的交互、隔离范围和负载与这些不变量不同，需要真实数据库、慢依赖和性能实验。 |

## 14. 本章实验和验证边界

- 第4节实际运行 Python 3.12.16、PyYAML 6.0.3、jsonschema 4.26.0：解析完整 YAML 的文档结构，组件 Draft 2020-12 Schema 自检，以及 11 种 Order 响应断言（合法基准、null/缺失、超范围、未知值、错误单位等）；另验证 query 重复键/逗号解码、presence/null 的四组 Schema、oneOf/anyOf 和启用 UUID FormatChecker 的差异。URI 可选 checker 未安装，相关 format 断言不运行；不误报其已通过。
- 第6节的独立标准库 loopback HTTP 实验实际执行成功：真实 HTTP 客户端正确请求/错误路由、provider fixture 测试认证/不可见状态、错误单位的两种 matcher 结果明确。该简化 fixture 无 DB、完整 OAS 合规 Problem、真实 JWT、Pact 格式和 verifier，不是 Pact 框架验证。
- 本次环境没有完整 OpenAPI 规范验证器、OpenAPI Generator、Spectral、oasdiff、Pact JVM/Broker；未运行文档 CLI、Java DSL、真实 Spring 服务、部署或安全链。相关片段为说明 API/config 机制和在预装锁定版本中的落地路径，不宣称运行成功。第7节矩阵是教学推演，不是生产 Broker 返回。性能数值均为假设计算。
- 逐节复核原主题：契约优先/代码优先、规范对象/请求/错误/认证、开闭状态与单位、Lint/Diff/生成/文档、真实消费者/provider 状态、Broker 部署回滚及 pending、测试分层、兼容性/安全/性能、完整交付、失败案例、自测和追问。原订单查询完整 YAML 保留。交叉引用仅为边界扩展，不代替本章机制。

## 15. 面试前速记

- OAS 的核心：object graph、operation/path/template、参数编码、状态→媒体→Schema、security OR/AND。
- JSON Schema：required 只要求存在；null 是类型；default 不自动写入；anyOf 至少一个，oneOf 恰好一个；额外属性和 format 不能由猜测决定。
- 校验 200 JSON 只是传输结构；已知 fixture 保护金额语义，真实授权策略保护对象可见性。
- Contract First 先冻结可实现交互，Code First 从构建导出，二者统一已发布基线、生成版本、运行制品。
- CDC 两半：消费者运行真实客户端+Mock，provider 准备独立状态+真实 HTTP+匹配规则；example 与 matcher 不同。
- Broker 关联不可变版本/内容/结果/环境；rolling 完再登记，长期 release 并存，未知或失败不放行；检查和发布之间也有竞态。
- 请求接受范围不能无意收窄；响应不能让已有客户端读不懂；单位、错误、性能和权限不止 JSON 字段。
- 各证据各自范围：契约不是 DB、安全链、E2E、负载或故障恢复的替代。

## 16. 一手来源与版本范围

均供核验；正文已给出核心 API/行为和推演。固定 OAS 3.1.1，比较 3.0.4；JSON Schema 2020-12。工具选项/CLI 按实际锁定版本验证，Pact JVM 片段以官方 4.4.x JUnit 5 文档为参考，Broker 需支持环境及对应 selector、branch/pending 等特性，不宣称所有历史版本均有相同行为。

- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)、[OpenAPI Specification 3.0.4](https://spec.openapis.org/oas/v3.0.4.html)：对象、参数、Schema 方言、安全及版本边界。
- [JSON Schema Draft 2020-12 Validation](https://json-schema.org/draft/2020-12/json-schema-validation)、[Core](https://json-schema.org/draft/2020-12/json-schema-core)：required、类型、组合校验、format/default 语义。
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)：HTTP 问题表达与应用扩展。
- [OpenAPI Generator CLI Usage](https://openapi-generator.tech/docs/usage/)、[Java client](https://openapi-generator.tech/docs/generators/java/)、[Spring server](https://openapi-generator.tech/docs/generators/spring/)、[Customization](https://openapi-generator.tech/docs/customization/)：生成命令及受配置影响的行为。
- [Spectral 官方仓库](https://github.com/stoplightio/spectral)、[oasdiff CLI Quick Start](https://www.oasdiff.com/docs/getting-started)：规则集、结构 Diff 与 breaking 检查。
- [Pact How Pact Works](https://docs.pact.io/getting_started/how_pact_works)、[Matching](https://docs.pact.io/getting_started/matching)、[Provider States](https://docs.pact.io/getting_started/provider_states)：交互、匹配和状态。
- [Pact JVM consumer JUnit 5](https://docs.pact.io/implementation_guides/jvm/consumer/junit5)、[provider JUnit 5](https://docs.pact.io/implementation_guides/jvm/provider/junit5)：扩展/DSL/context 和结果上报属性。
- [Pact Broker Publishing and retrieving pacts](https://docs.pact.io/pact_broker/publishing_and_retrieving_pacts)、[Can I Deploy](https://docs.pact.io/pact_broker/can_i_deploy)、[Recording deployments and releases](https://docs.pact.io/pact_broker/recording_deployments_and_releases)、[Pending pacts](https://docs.pact.io/pact_broker/advanced_topics/pending_pacts)、[WIP pacts](https://docs.pact.io/pact_broker/advanced_topics/wip_pacts)：矩阵、环境、版本选择和分支支持。
