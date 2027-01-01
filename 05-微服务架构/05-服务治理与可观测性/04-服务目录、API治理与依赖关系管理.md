# 04. 服务目录、API 治理与依赖关系管理

> 学完本章，应能设计并查询服务目录的实体关系、推演同步事件乱序和失败、判断 API 变更能否发布、计算依赖影响范围并核验退役条件。所有业务数字、团队及版本均为虚构教学数据。OpenAPI 固定 3.1.1，AsyncAPI 固定 3.0.0；其他自定义规则不宣称为产品标准。

## 一、服务目录：身份、关系与同步收敛（U1）

### 1.1 先区分三种对象，才能避免目录一上线就成为单点

Service Catalog（服务目录）是关于软件实体及其关系的可查询元数据，例如谁负责某项能力、提供什么 API、依赖什么资源。它不同于 Service Discovery（服务发现），后者在请求或连接建立时寻找可用实例；也不同于只描述机器、账户等资源的资产清单（CMDB）。

设订单系统中有如下对象：

| 对象（稳定键） | 当前属性/关系 | 更新触发 |
|---|---|---|
| 服务 S17 inventory-reservation | Owner=fulfillment，提供 A1/A2，依赖 D1 | 团队交接、契约变更 |
| API A1 | POST /v1/reservations，契约 revision 1.9 | 发布新的契约修订 |
| API A2 | POST /v2/reservations，契约 revision 2.0 | 发布新版本 |
| 部署 (S17,prod,eu-west) | releaseSeq=41，image digest=d41，3 个实例 | 部署/运行事件 |
| 部署 (S17,test,eu-west) | releaseSeq=43，digest=d43，1 个实例 | 测试发布 |
| 资源 D1 inventory-db | 库存数据存储，所有者 fulfillment | 资源/数据责任变更 |

一个服务可由多个仓库构建，一个 monorepo 可构建多个服务；仓库 URL 或 Pod 名都不能当稳定服务 ID。S17 即使从 inventory 改名 reservation、换仓库，仍是同一个服务。旧引用经别名解析或受控迁移，不能凭同名把两个不同系统合并。若业务拆分是真正新服务，则分配新 ID，保留 replaces/迁移关系。

请求路径与运营查询路径分离：

```text
order runtime -> service discovery / DNS -> inventory instance
工程师/CI -> catalog API -> S17 -> owner、A1/A2、部署、D1、runbook
```

目录临时不可用不应让已有的正常请求全部失败。反例：若每次请求都在线查目录 Owner 才能路由，则目录 503 会扩大为订单全站故障；应将已批准的路由或策略发布至数据面，目录属于控制/管理面，不替代就绪探针、DNS/负载均衡。反之，新增服务的发布门禁可以依赖已核验目录状态，因为这不是每次交易的关键路径。

### 1.2 实体模型、引用及元数据的权威来源

可以将目录理解为有向属性图，也可以用关系数据库存储：service(id PK, name, owner_id FK, lifecycle)、api(id, revision, digest, provider_id)、deployment(service_id, env, region, release_seq, image_digest)、edge(source, target, type, env, evidence)。PK 是主键，FK 是外键；API 修订与部署要保留历史而非覆盖所有旧值。若 deployment 有三个实例，实例另建表，以部署键和 Pod UID/实例 ID 为外键。删除实例不等于删除服务。

例如 Backstage 的软件目录实体描述采用 kind、metadata、spec 等结构；Component 表示软件组件，API、Resource、Group、System 等是可独立引用的实体。下面是最小 Component 描述（Backstage descriptor apiVersion=backstage.io/v1alpha1；仅静态示意，未部署 Backstage）：

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: inventory-reservation
  namespace: commerce
spec:
  type: service
  lifecycle: production
  owner: group:default/fulfillment
  providesApis:
    - api:commerce/inventory-http-v2
  dependsOn:
    - resource:commerce/inventory-db
```

这里引用使用 kind:namespace/name，必须确保目标实体可解析。实际实体关系可由目录处理器生成正向与反向关系，例如 ownedBy/ownerOf、providesApi/apiProvidedBy、dependsOn/dependencyOf；查询反向索引可找出消费者。name 改变可能改变该产品的实体引用；若业务要求跨改名稳定身份，还需自定义稳定 ID 与迁移规则，不能假定 Backstage 的名称或 UID 就是企业永久 ID。生产、弃用等生命周期取值由组织约定。

Backstage 的后台过程可分为导入原始实体、处理（验证并产出关系/错误等）、拼装最终实体后供查询。由此可理解：写入 Git 不等于关系马上可查询；解析失败或处理尚未完成时，API 视图可能滞后。该实现中 provider 明确报告删除会触发清理，因此 provider 不可把读取失败伪装成一次权威的空全量。业务退役证据和历史记录仍应另有持久化，不能仅依靠产品目录是否显示某条记录。

本章建议的组织自定义 JSON 声明（非 Backstage 配置，可由 CI 校验）：

```json
{
  "serviceId": "S17",
  "name": "inventory-reservation",
  "ownerTeam": "fulfillment",
  "lifecycle": "Active",
  "criticality": "Tier-1",
  "repository": "https://example.invalid/repos/inventory",
  "contracts": {"provides": ["A1", "A2"], "consumes": ["order-accepted-v1"]},
  "dependencies": [{"target": "D1", "kind": "sync", "required": true,
                    "failureMode": "reject-new-reservations"}],
  "operations": {"sloRef": "reservation-slo", "runbookRef": "reservation-recovery",
                 "onCallRef": "fulfillment-primary"},
  "dataClassification": "internal-business"
}
```

引用值是另一个对象的标识而非秘密；example.invalid 是占位域名。检查不仅是 JSON Schema 字段必填，还要查 Group/资源/API 是否存在、归属已被接收、是否有权限解析链接、依赖边能否定位。字段越来越多，关键不是录入率，而是能否驱动查询与操作。

| 元数据 | 权威来源与更新条件 | 用途/验收 |
|---|---|---|
| Owner、On-call | 已确认团队归属；排班系统实时解析 | 事故找团队和当前值班，不写死个人姓名 |
| Repository、语言/框架、制品 | 源码配置与实际构建清单/运行制品 | 从漏洞或版本定位部署；不把 Git HEAD 当生产 |
| API / Event | 已发布契约摘要、提供/消费引用 | 找消费者与契约维护人 |
| SLO、Dashboard、Runbook | 服务团队与监控/演练记录 | SLO=可测服务目标；Runbook=诊断、处置、停止条件；验证链接和查询 |
| Dependencies | 团队声明、代码/运行观测分别带来源 | 影响分析，不覆盖相互矛盾证据 |
| Data Classification | 数据责任人、用途、访问和保留规则 | 覆盖 DB、日志、事件、导出与副本 |
| Lifecycle、容量、DR | 有证据的状态转换、压测/恢复记录 | 不能按最后 Git 提交时间推断退役或恢复能力 |

目录也可能泄露网络拓扑、内部接口和管理入口；查询、修改、导入应分别授权，按环境/角色过滤；不要写真实客户数据、Secret、Token。可存受控引用但目录读权限不应隐含读取凭据的权限。

### 1.3 Reconciliation（对账收敛）：事件重复、晚到、失败，该更新哪一行？

采用部署系统生成的每个部署键独立单调序号 releaseSeq（不是版本字符串、Git SHA 大小或不可靠的事件时间）。事件表示完成结果，失败发布可记录发生过但不能冒充已成功运行的制品。初始 prod eu-west 的已确认部署为 (40,d40)，以下按到达顺序处理：

| 到达 | 事件 | 已确认状态 | 理由 |
|---|---|---|---|
| 1 | (42,d42,FAILED) | 40/d40 | 失败记录保留，成功状态不变；另查是否局部运行 d42 |
| 2 | (41,d41,SUCCEEDED) | 41/d41 | 比已确认成功序号更新 |
| 3 | (41,d41,SUCCEEDED) 重发 | 41/d41 | 幂等，不新增重复部署 |
| 4 | (39,d39,SUCCEEDED) 晚到 | 41/d41 | 过时事件，不能回退 |
| 5 | (43,d40,SUCCEEDED) 回滚 | 43/d40 | 回滚是新的发布操作，不是序号回退 |
| 6 | (43,d99,SUCCEEDED) | 43/d40 + 冲突 | 同序号不同 digest，不能自动以最后写入为准 |

测试环境即使有 releaseSeq=100，也不能更新生产，因为键包含 env/region。失败发布可能部分改变运行事实；因此 deployed（成功发布记录）和 observed（运行副本实测）分列，例如 desired=d41，observed={d40:1,d41:2} 说明滚动更新未收敛或失败，而不是目录中只有一个无条件的 version。

下面的 Python 3 教学模型演示单部署键的合并规则（真实持久化需事务/原子更新，验证见文末）：

```python
def merge(state, event):
    k, seq, digest, result = event
    old_seq, old_digest = state.get(k, (-1, None))
    if result != "SUCCEEDED" or seq < old_seq:
        return "ignored"
    if seq == old_seq:
        return "duplicate" if digest == old_digest else "conflict"
    state[k] = (seq, digest)
    return "applied"

key = ("S17", "prod", "eu-west")
state = {key: (40, "d40")}
for seq, digest, result in [
    (42, "d42", "FAILED"), (41, "d41", "SUCCEEDED"),
    (41, "d41", "SUCCEEDED"), (39, "d39", "SUCCEEDED"),
    (43, "d40", "SUCCEEDED"), (43, "d99", "SUCCEEDED")
]:
    print(merge(state, (key, seq, digest, result)), state[key])
```

并发消费者不能先 SELECT 后无条件 UPDATE：两个线程都读到 40，先写 43 后写 41 就丢失了新状态。生产可以用事务锁或 compare-and-set（CAS，比较并交换），条件为已确认 release_seq < incoming_seq；同序号冲突另记录。如使用 SQL UPSERT，唯一键必须包含部署身份；相同序号的不同 digest 要产生告警而不是被悄悄吞掉。若事件系统没有可比较的源版本，则需要从权威 API 拉取对象当前版本或在源端串行化，不能用消费者接收时间代替。

消息写入后消费者在确认前崩溃，重放同一版本应无害；确认后却未持久化会丢更新。采用持久化提交成功再确认，事件处理错误进有界重试/失败队列；定期全量 reconciliation 发现漏事件。获取全量数据返回 503 或权限错误时保留 last-known-good 和 stale 标志（例如 freshness 超过 15 分钟），不能当 0 个部署。只有成功且范围完整的权威快照才能作为缺失证据，再结合明确删除事件/墓碑与生命周期流程判断；多个来源冲突显示各自证据。

追问：如果 41 在 43 之后到来但事件时间更晚？序号定义为源提交顺序，仍拒绝。若源重建导致序号从 0 开始？需要受控 generation/epoch 切换，不允许仅凭小序号“重新开始”。如果运行观察发现 external-pricing 的新依赖，目录可登记 observed/pending 边并通知 Owner，不应自动开通网络授权——一次意外连接并不是安全审批。

## 二、API 治理：契约是可验证的行为，不是文档格式（U2）

### 2.1 Contract Registry 与运行时的对象关系

API Governance（接口治理）统一跨团队协作的可验证约束。API Registry（契约注册中心）保存 API ID、版本/修订、内容摘要、提供方、消费者以及发布状态；它不是流量网关、Broker 或服务发现。契约是对调用行为的承诺，代码、运行配置和数据状态才决定实际行为。

例如 A1 是稳定逻辑 API 标识，其 v1 路径 POST /v1/reservations，revision 1.9 绑定 digest h19；A2 是后继路径 POST /v2/reservations，revision 2.0 绑定 h20。服务镜像 d41 可同时实现 A1/h19 与 A2/h20；测试环境的 d43 则可引用 h21 draft。不要使用 latest URL 冒充运行契约。正式发布版本作为不可变快照保存，修复错误定义应生成新修订并保留旧版本的消费者和验证关系。

OpenAPI 3.1.1 描述 HTTP paths、operations、parameters、requestBody、responses、安全要求等。下面是简化的独立规范片段（此例不声明安全配置，只说明结构；实际外部 API 的认证/授权需另配置）：

```yaml
openapi: 3.1.1
info:
  title: Inventory Reservation
  version: 1.9.0
paths:
  /v1/reservations:
    post:
      operationId: createReservation
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [sku, qty]
              properties:
                sku: {type: string}
                qty: {type: integer, minimum: 1}
      responses:
        '201':
          description: Reservation resource created
          content:
            application/json:
              schema:
                type: object
                required: [id, status]
                properties:
                  id: {type: string}
                  status: {type: string, enum: [ACCEPTED, REJECTED]}
        '409':
          description: Insufficient inventory or conflicting request
```

required: true 表示 body 必须存在；Schema 的 required 列表是 body 内的必需字段，两者不同。openapi 是描述格式版本，不是业务 API 版本；info.version 描述 API 文档版本，与 URI 路径版本的对应由团队约定。这里假设创建一个预留记录时返回 201，记录可能有不同状态；无法创建记录的业务冲突用 409。实际契约必须进一步明确每个状态对应的业务结果。典型 consumer 根据规范生成 client 或写请求，provider 根据规范实现并测试；即使文档说 201，服务也仍可能返回错误字段或未授权数据。

AsyncAPI 3.0.0 描述应用所执行的消息操作（send/receive）、channel、message 与协议 binding。例如 order 服务 send OrderAccepted 到 orders.accepted，库存服务 receive 同一地址。消息契约还要记 eventId、orderId、partition key=orderId、业务语义“订单已持久化受理”、重复/重放与保留期。字段未变却把触发时点提前到参数校验后，库存可能预留最终未受理的订单。规范不会替 Broker 或应用提供 exactly-once：仍要分析确认、幂等与恢复。Schema Registry 的消息结构兼容检查只是契约治理的一层，具体 Avro/Protobuf 等见[事件版本与兼容性管理](../02-服务通信/05-Schema-Registry、事件版本与兼容性管理.md)。

Contract-first 先发布讨论中的定义再实现，消费者可并行生成客户端；Code-first 从代码生成，减少手工漂移，但不能把框架偶然暴露的字段当正式承诺。两者都需要确定已发布的基线、版本化的契约/测试及绑定制品的证据。

### 2.2 从部署顺序和读取方向推演兼容性

不要孤立说“向后兼容”。在滚动发布中至少检查旧客户端请求→新服务、新服务响应→旧客户端、新客户端→旧服务（灰度/回滚），以及消息历史→新消费者、新消息→旧消费者。需要明确旧解码器是否拒绝未知属性、未知枚举，是否允许缺省。

设 order@o7 发送 {"sku":"S1","qty":2}，要求响应 id 与 status 属于 ACCEPTED、REJECTED。inventory 目前可用库存 5，正常返回 {"id":"R1","status":"ACCEPTED"}。以下变更分别独立应用：

| provider 变更 | 旧客户端/新服务结果 | 反向/其他条件 |
|---|---|---|
| 新增必填 warehouse | 旧请求缺字段，验证失败 | 先可选并有确定默认；新客户端新增字段时旧 provider 可能拒绝 |
| 新增可选 priority | 旧请求无字段，可按默认继续 | 旧 provider 不接受未知字段或忽略但业务需要优先级时不兼容 |
| 响应新增 expiresAt | 宽松旧解码器可忽略 | 严格 DTO 或签名覆盖完整字段会失败 |
| status 新增 PENDING | 旧穷举解析无法识别，或错误进入失败处理 | 新 client 需要能识别旧值；未知值保守处理不等于业务可继续 |
| 删除/改名 id | 旧解析器缺少必需 id，不能查询预留 | 双字段并行、验证旧行为后再删 |
| qty 上限从 100 降到 10 | 原先合法 qty=20 被拒 | 先看真实合同和消费者；放宽也需评估库存持久化及下游 |
| 单位分改元、权限收紧、限额/超时收紧 | JSON 结构可能完全相同，但行为破坏 | 迁移专门版本/新字段；验证实际消费者调用频率和权限 |

简单实验用旧消费者的严格与宽松解码策略证明同一新增字段可能产生不同结果：

```python
def old_decode(response, strict=False):
    if not {"id", "status"} <= set(response):
        return "missing"
    if strict and set(response) != {"id", "status"}:
        return "unknown field"
    if response["status"] not in {"ACCEPTED", "REJECTED"}:
        return "unknown enum"
    return "ok"

base = {"id": "R1", "status": "ACCEPTED"}
extra = {**base, "expiresAt": "2027-01-02T00:00:00Z"}
pending = {**base, "status": "PENDING"}
print(old_decode(extra), old_decode(extra, True))
print(old_decode(pending), old_decode({"status": "ACCEPTED"}))
```

预期：ok / unknown field；unknown enum / missing。此为缩小范围的解码模型，不代表所有 SDK。旧客户端完全没读某个字段也不证明可以删除，另一个消费者可能在读取；没有消费者登记时要用运行证据和支持承诺补足。

扩展—迁移—收缩（Expand/Migrate/Contract）：先让新 provider 同时支持旧、新行为，测试两者；随后迁移消费者并登记版本；最后在生命周期约束下撤掉 A1，不在一次部署同时切换全部服务。若新消费者已经使用新字段，回滚到只支持旧值的 provider 也可能破坏，因此保留旧程序制品并不等于可回滚。

### 2.3 命名、错误和分页：统一背后的可推演语义

稳定资源名之外，金额应带币种及最小货币单位（EUR 1234 cents=EUR 12.34），时间用明确格式及时区。只检查 camelCase 无法识别把 1234 从 cents 改成 EUR 的 100 倍金额误差。

错误需要可机读 code、HTTP 状态、可安全展示 message、traceId，必要时 Retry-After；不要把所有失败塞进 200 或让消费者解析自然语言。

| 输入/故障 | 示例结果 | 调用方行为 |
|---|---|---|
| qty=0 | 400 INVALID_QUANTITY | 修正参数，不重试同请求 |
| 缺认证 / 已认证但越权 | 401 / 403（也可有约定隐藏资源存在性） | 重新认证或停止越权请求 |
| 库存不够 / 幂等键不同 payload | 409 OUT_OF_STOCK / KEY_CONFLICT | 处理业务冲突 |
| 超出配额 | 429 RATE_LIMITED，可附 Retry-After | 有预算地限速退避 |
| 依赖不可用 | 503 DEPENDENCY_UNAVAILABLE | 区分查询和写操作是否可重试 |
| 写入已完成但响应丢失 | 网关可能返回 504 或客户端超时 | 结果未知；用同一请求幂等键查询/重试，不新建另一事务 |

例如 K1 首次预留 2 件，数据库已经从 5 减至 3，但响应丢失。若消费者误把超时当“未执行”，用 K2 再请求 2 件，库存可能减到 1；使用原 K1，provider 幂等记录命中已保存结果 R1，不再扣。API 合同应定义键作用域（租户+操作）、payload 冲突以及键保留期，实际实现详见[幂等键、去重表与一致性校验](../03-分布式数据一致性/05-幂等键、去重表与一致性校验.md)。

分页也属于行为合同。假设按 id 降序读取 [50,40,30,20]，limit=2：

| 步骤 | offset | cursor（保存最后 id=40） |
|---|---|---|
| 首次 | OFFSET 0 -> [50,40] | 无 cursor -> [50,40] |
| 并发插入 60 | [60,50,40,30,20] | 相同 |
| 第二页 | OFFSET 2 -> [40,30]（40 重复） | WHERE id < 40 ORDER BY id DESC LIMIT 2 -> [30,20] |

反例：第一页后新增 id=35，则 cursor 第二页会读到 35；并不保证跨页快照。若 id 不唯一，用稳定复合键 (created_at,id) 而非时间单值。游标应绑定已经批准的 filter、sort、租户和页大小约束，编码/签名防篡改；签名不是加密，不把秘密写进去。明确是否支持一致性快照，否则消费者不能认为遍历必为某固定时刻数据全集。

## 三、Guardrail（自动化护栏）：从静态声明到可部署的证据（U3）

### 3.1 门禁不能只比较 Git 主分支

假定订单 o7、批处理 reconciliation r3 是生产消费者，inventory p19 正在生产。候选 p20 将 status 增加 PENDING，但不再提供旧 id。消费者驱动契约测试（Consumer-driven Contract Test, CDC 在本节特指契约测试，不是 Change Data Capture）由消费者定义依赖的请求/响应互动、provider state（例如 SKU S1 有 5 件可用）和匹配规则，再由真实 provider 测试环境验证。消费者的 Mock 通过只证明它按该约定发请求并处理示例；还必须让 provider 验证相同契约。

| 验证 pair | p19 | p20 | p21（保留 id，旧消费者路径仍返回旧枚举） |
|---|---|---|---|
| order o7: 必需 id、ACCEPTED | PASS | FAIL | PASS |
| reconciliation r3: 旧路径查询预留 id | PASS | 未验证 | PASS |
| order o8: 认识新值 PENDING，仍能读旧值 | PASS（若已验证） | FAIL（缺 id，同样依赖） | PASS |

生产发布 p20 必须阻断：一个已知失败加一个 UNKNOWN 都不满足放行条件。p21 只有在矩阵证明与**当前生产和仍可访问的旧版**兼容时才放行。假如 o8 已在 staging，但生产仍是 o7，测试只覆盖 o8 并不够。生产是灰度状态 p19+p21 时，应验证要发布的消费者可与两者交互，或严格路由隔离；回滚窗口中的旧 provider 也要考虑。

Pact Broker 是一类真实实现：记录消费者版本发布的 pact、provider 版本验证结果和部署环境，通过矩阵查询候选是否与目标环境相容。以下命令使用支持环境部署记录的 Pact Broker Client（示意，需部署自己的 Broker、配置连接和凭据，本章未调用）：

```bash
# 发布之前：对已经发布验证结果的候选 provider 查询 production
pact-broker can-i-deploy --pacticipant inventory --version p21 --to-environment production
# 成功部署之后再登记：不要在构建成功或部署尝试时提前登记
pact-broker record-deployment --pacticipant inventory --version p21 --environment production
```

正式使用版本应为不可变构建标识，例如提交+制品 ID，而非每次覆盖的 latest 标签。生产环境记录更新必须与实际发布和回滚协调；失败发布不报成功，混合版本的运行窗口按拓扑/部署实例补足，不能把单条“已部署”记录当全体副本状态。Pact 矩阵只证明已登记的互动和匹配规则；未登记的脚本、真实网络、授权、交易语义和容量不在其证明范围内。完整的 API 测试实现见[OpenAPI、Contract-First 与消费者驱动契约测试](../../04-Java后端架构/03-API设计/04-OpenAPI、Contract-First与消费者驱动契约测试.md)。

合并、发布、部署和验证为不同状态：

```text
Git commit C21 + 契约快照 h21
    -> lint/引用检查、与 prod 基线做 diff
    -> 构建 image d21、以 d21 对消费者契约验证
    -> 记录 d21 与 h21 的不可变关联及测试结果
    -> 对当前环境矩阵判断可发布性
    -> 部署灰度 d21 -> 检查真实路由、状态码、业务行为
    -> 确认推广成功 -> 更新目录部署与注册中心发布指针
```

若 CI 先验证了 C21，实际部署却使用重新构建的 mutable tag d22，结果不能自动继承，因为测试的二进制和发布的二进制不同；若运行网关还指向 A1 不兼容的路由，规范通过也不能证明真实流量正确。因此制品摘要、契约摘要、配置版本、目标环境、消费者版本及验证时间应一同入证据。若在 can-i-deploy 后又发生消费者发布，旧审批可能失效；在发布前重新核对目标环境基线或使用组织的发布协调机制，并控制灰度可见性。

### 3.2 把规则落在能执行的位置，例外必须可失效

模板（Golden Path）创建服务声明、规范、测试骨架、健康检查与遥测字段。护栏不是架构委员会逐个过目，而是让错误在产生处被明确拒绝或提示。以下是小团队也可实现的决策表（阈值为示例政策）：

| 规则 | 输入与执行位置 | PASS / FAIL 时行为 |
|---|---|---|
| Owner、API 引用可解析 | PR lint 查目录/签名快照 | 缺失阻止新服务；格式建议可警告 |
| 已发布契约结构差异 | CI 比 provider h21 和生产 h19；方向按 U2 | 已知 breaking 拒绝，允许规范例外需验迁移 |
| 消费者版本兼容 | 候选制品验证，发布前矩阵 | FAIL 或缺关键证据=阻断，不是零测试=绿 |
| 鉴权、数据约束和分页上限 | 网关和应用负例验证 | 缺认证/公开敏感字段阻断上线 |
| 发布行为 | canary 验证成功率、状态码和库存不变量 | 未达阈值暂停推广/回滚，旧成功指针不推进 |

例如网关策略接受 audience=inventory、scope=reservation:read 的 token，并限制 pageSize≤100。用户属于 tenant-A，携带合法 token 请求 tenant-B 的 reservation R9；网关仅知道令牌和路由，若应用未按 tenant 条件查询，仍可能泄露 R9。必须在应用查询按 resource owner/tenant 判定，预期 403 或约定的 404；目录中有安全策略标签不等于请求被正确授权，网关自身也不能验证任意领域不变量。负例还包括无令牌、错误 audience、超大 pageSize、同幂等键不同 payload；结合真实集成环境测试。Service Mesh/网关负责的认证与转发边界不替代业务授权。

例外对象可包含 ruleId、serviceId、候选 digest、适用环境/期限、批准者、受影响消费者确认、替代控制和到期复核。例如 E12 仅豁免命名规则至 1 月 31 日，不豁免跨租户授权，不能复用于另一个 digest。紧急发布可经受审计快速批准，但保留原因、证据、后续改正日期，不关掉全组织检查。

目录故障的例外判断：既有服务只改日志，且有 10 分钟前签名的 Owner/兼容基线快照，策略允许 15 分钟内使用快照（还需独立可验证的安全检查）；目录不可用 20 分钟后或新服务没有 owner/身份时应拒绝或走紧急有记录的人工路径。读到了空列表不是“全部通过”。如果组织标记某安全规则不得豁免，则即使有批准也不能绕过。

衡量治理效果用分母明确的数据：假设 50 个 Active 服务中 4 个 Owner 不可达，则 8% 未知责任；30 个已发布 API 中 3 个契约 digest 与部署不符，则 10% 漂移。要先定义观测时间、环境、未知值并分开计数。统计版本迁移覆盖率、消费者破坏事故、实际退役资源残留，优于统计 lint 数量。小团队可先以版本库声明+CI+查询索引实施；需要跨上百仓库/组织有高查询频率时再引入门户/集成，目录本身的维护、访问控制、收敛与可用性也有成本。

## 四、Dependency Map（依赖图）：从候选影响到因果推演（U4）

### 4.1 有类型的边和证据，而非只有箭头

统一约定：**同步依赖边 A → B 表示 A 需要 B 的能力**；分析 B 失败/变更时沿反向边找 A。事件画出消息流与依赖方向，不能直接把 producer→consumer 的流向复制为故障依赖方向。

教学数据（生产环境）：

```text
web -> order -> inventory -> inventory-db
          |                   |          -> pricing (可选，允许缓存)
          -> payment -> payment-db
reconciliation -> inventory (每周一次，使用 A1)
order --publish--> orders.accepted --deliver--> audit
                            |
                            +----> inventory-projector
```

消息流 order→Topic→audit 是数据路径；audit 依赖 Topic/Broker、order 提供语义及可重放窗口；order 是否依赖 audit 的及时完成，要看业务合规承诺（不能由箭头自动推出）。图中 D1 节点不必是“服务”，可为 DB、Topic、外部支付、DNS、身份或共享集群。若依赖某 API，边应尽量引用 A1 而非 S17：A1 退役只影响使用它的消费者，不一定影响使用 A2 的调用者。

建议每条边保存 (caller, target, env, protocol, contractId, required, timeout/retry, dataClass, source, lastSeen, freshness, owningTeam)。例如：

| caller→target | intent/observation | 决策信息 |
|---|---|---|
| order→inventory:A2 | 声明 + Trace，今天有流量 | sync, required, 120ms 超时 |
| reconciliation→inventory:A1 | 代码+调度，每周一；今日未观测 | sync, required for reconciliation |
| inventory→pricing | Trace 出现、声明未登记 | 先作 pending；Owner 确认缓存是否可降级 |
| audit→orders.accepted | Broker group 订阅与 offset 证据 | async，延迟目标 60s，事件保留 7 天 |

Trace（分布式调用链）只能显示已采到/已传播上下文的请求；夜间任务、未插桩应用、采样、共享身份、Broker 异步都可能漏边。7 天没有 trace 的边不能自动删除；用 gateway client identity、静态声明、代码调用/部署配置、调度、Topic 授权/订阅和人工核实补证。运行边频率也要区别 attempt 数与逻辑请求数：100 个请求中 10 个各重试 2 次，共 120 次尝试，不能当作 120 个独立业务调用。不同环境不能混图，且不能从 trace 新边自动授权。

### 4.2 反向遍历、Fan-in 与环

Fan-in 是直接依赖目标的上游数量，Fan-out 是目标直接依赖的下游数量。间接上游要递归求传递闭包。假设使用上图的同步关系，D1 故障后计算“候选影响”，包含可选边，但不是全部失败。下面用 Python 3 建反向索引、BFS（广度优先搜索，队列）并使用 visited 防环：

```python
from collections import defaultdict, deque

deps = [
    ("web", "order", True), ("order", "inventory", True),
    ("order", "payment", True), ("inventory", "inventory-db", True),
    ("payment", "payment-db", True), ("inventory", "pricing", False),
    ("reconciliation", "inventory", True),
]

def impacted(failed, edges, required_only=False):
    rev = defaultdict(list)
    for caller, target, required in edges:
        if not required_only or required:
            rev[target].append(caller)
    seen, todo = {failed}, deque([failed])
    while todo:
        for caller in rev[todo.popleft()]:
            if caller not in seen:
                seen.add(caller)
                todo.append(caller)
    return sorted(seen - {failed})

print(impacted("inventory-db", deps))
print(impacted("pricing", deps))
print(impacted("pricing", deps, required_only=True))
print(impacted("inventory-db", deps + [("inventory", "order", True)]))
```

预期：

```text
['inventory', 'order', 'reconciliation', 'web']
['inventory', 'order', 'reconciliation', 'web']
[]
['inventory', 'order', 'reconciliation', 'web']
```

D1 的直接 Fan-in 是 1，但候选影响四个上游；pricing 虽同样可达四个，却是可选依赖，可以用缓存维持核心功能。required_only 仅是保守模型中的“纯必需依赖链”，仍不能判定真实失败：某条边也许有多个可用实例、容错或按请求条件才必需。图构建和遍历时间 O(V+E)，空间 O(V+E)；如果高频查询可缓存索引，但必须绑定 graph snapshot 与环境，变更后失效。按契约 ID、环境、版本过滤才能定位移除 A1 的具体消费者。

为什么环不一定死锁？若 A 调 B 只读并立即返回，B 的 callback 是独立异步事件，就没有同步互等。但是设 A 的工作线程池只有 2，两个外部订单占满并同步等待 B；B 在返回前同步回调 A，回调进 A 队列无人执行，双方等待直至超时，造成线程饥饿。若取消 callback、在 A 请求 B 时传递所需数据，或分开处理回调资源，等待环可消失；单纯增加 2 个线程可能在下次高并发重现。异步化需处理状态、重复、重放和最终一致性，不能为消除图上的环强行加 Broker。

### 4.3 关键路径、Blast Radius、共同故障域

Critical Path 是特定请求/工作流决定完成时间的最长因果路径，不是最长单个 span 或静态依赖图。设同一请求中 order 自身入口 10ms，之后并行发起库存和支付，再用 10ms 汇总：

| 时间区间 (ms) | 工作 |
|---|---|
| 0–10 | order 验证 |
| 10–90 | inventory 80ms，其中 DB 60ms 被包含在内 |
| 10–60 | payment 50ms |
| 90–100 | order 汇总 |

总时间 10+max(80,50)+10=100ms，库存是关键路径。不能把 60ms DB 重复加到 80ms，也不能把并行两支相加。支付从 50 降为 20，仍约 100ms；库存降为 30，支付仍 50，则约 70ms。若 payment 改为必须在库存成功后才执行，则串行 10+80+50+10=150ms。实际 Trace 需处理父子跨度、重叠、异步 link 和时钟误差；p95 也不能用每支 p95 直接相加（联合分布不同）。

故障推演（假设关键流量路径库存必须成功且未命中可降级缓存）：

| 故障 | 直接效果 | 对外效果/验证 |
|---|---|---|
| inventory-db 不可用 | inventory 三副本都不能可靠提交预留 | order 拒绝新订单，不应返回成功；查端到端成功率 |
| pricing 500 | inventory 使用仍在允许新鲜度内的缓存 | 核心预留仍可用；缓存过期时按定价业务约束拒绝或降级 |
| audit 消费停止 | Topic 积压，发布仍成功（Broker 可用） | 若 60s 合规延迟目标，超过则业务 SLO 已失败，即使 HTTP 成功 |
| inventory 恢复进程 | 健康检查通过 | 仍需确认数据库可写、重试幂等、积压清空 |

Blast Radius（影响半径）是给定故障下受影响的能力、用户或交易，不只是图可达节点数。高 Fan-in 的身份、定价、配置需要更谨慎发布、容量隔离和演练，但应按实际流量、业务等级和失败可选性区分优先级。

Single Point of Failure（单点故障）指某资源独立失效足以使目标能力不满足要求。三服务副本共用一个 DB，两个区域共用权限服务/DNS/控制面，可能形成共同故障域。如果仅假定 inventory 和 payment 两个必需依赖独立，成功概率各 0.999 与 0.998，串行（或并行但两者都必需）联合成功概率为 0.999×0.998=0.997002，即 99.7002%；若共享故障域造成相关性，不可直接相乘，重试/缓存也改变成功事件。用用户能力划分故障域、模拟实际依赖，而非看副本数量或一串百分数。

### 4.4 变更影响分析怎么落地

A1 停用候选：查询静态关系显示 reconciliation 每周一调用；HTTP 网关记录 order o7 上周仍调用过 A1；Trace 仅有今日 A2。用契约键 A1+prod、客户端身份与版本筛选，得到 {reconciliation r3, order o7}，再核对夜间作业、共享凭据、Topic 订阅及旧 SDK。若 order 已升级 o8 但有旧离线任务或回滚到 o7 的可能，需要迁移证据和回滚策略；不能仅凭 24 小时 trace 删除 A1。对于 Topic 消费者，验证其是否依赖同一旧事件契约和保留期，不能凭 HTTP 图推断全部已迁移。生命周期的具体退出门禁见下一单元。

边界：同步/异步通信选型、服务发现路由细节见[API Gateway、BFF、服务发现与负载均衡](../02-服务通信/02-API-Gateway、BFF、服务发现与负载均衡.md)；遥测采样与传播细节见[Metrics、Tracing、OpenTelemetry 与告警设计](02-Metrics、Tracing、OpenTelemetry与告警设计.md)。本节专注关系数据如何支持变化及故障分析，不将目录图充当监控、消息投递或事务系统。

## 五、Ownership、Tier 与生命周期：责任和退出都需要状态证据（U5）

### 5.1 Owner 不是“谁最近提交代码”，交接不是改一个字符串

Owner 是长期承担服务行为、契约与运营风险的团队；on-call 是某个时间段被安排响应的角色，二者用团队实体和排班系统连接。一个团队可负责多个服务，事故可能涉及多个 Owner；平台团队往往负责运行环境，不自动负责业务规则和数据。

S17 原由 fulfillment 持有，拟转给 inventory-team。教学交接按以下记录：

| 阶段 | catalog owner | 权限/责任、证据 | 允许推进？ |
|---|---|---|---|
| T0 | fulfillment | 新团队尚无仓库或生产访问 | 否 |
| T1 | fulfillment | inventory-team 可读取代码、Dashboard；部署/数据责任未交接 | 否 |
| T2 | fulfillment | 接收方已演练回滚、确认契约/数据 Owner；值班未生效 | 暂不切 |
| T3 | inventory-team | 生效时间到达、双边确认、排班和升级路径验证 | 可以 |
| T4 | inventory-team | 撤销不再需要的旧权限并复核事故通知 | 交接闭环 |

权限不应该因为目录 owner 字段改变就自动扩大。若有自动权限工作流，也必须检查接收批准、最小权限、回滚、资源作用域；ownerOf 是元数据关系，不是授权令牌。所谓“无人服务”，包括组已删除、值班不可达、Owner 不承认责任。标记风险并限制高风险变更；明确接收团队或者启动退役。平台临时兜底要明确运行维护范围、业务责任人、截止时间和升级路径，不能以改成 platform-team 结束任务。组织结构变化同步时产生待复核状态，保留原责任直到完成接管或经批准的例外。

### 5.2 Tier-1 如何转化为实际容量和恢复决策

Tier 由组织定义，不是产品通用枚举。这里 Tier-1 指核心交易必需能力，要求值班、可测 SLO、容量计划、灾难恢复。SLO 是 Service Level Objective（目标），SLI 是实际测量指标，例如合法预留请求在 200ms 内正确完成的比例，不能仅用“进程可连接”。RTO（Recovery Time Objective）是目标恢复时间上限；RPO（Recovery Point Objective）是可接受的数据丢失时间窗口，不是备份文件数量。

示例：每笔预留需 2 次 DB 写，预计峰值 300 笔/s，当前 DB 经假设的安全容量上限为 800 次写/s，后台任务固定 100 写/s；当前总需求 2×300+100=700，剩余 100 写/s。如果峰值升至 400，需求=900，超限 100，应用扩 Pod 不能提升 DB 的写能力，还可能增加连接压力。可用容量给业务的上限 (800−100)/2=350 笔/s；短峰可限流/排队（明确延迟和积压恢复），持续 400 则需降低写放大、扩 DB 或改变边界，且验证数据一致性。若要求 20% 容量留白，则可使用 640 写/s，上限降至 270 笔/s，当前 300 已不达标。再把扩容启动需 10 分钟这一假设加入，不能靠峰值发生后才扩容。记录输入、测量日期、瓶颈和依赖配额，而不是只填“可水平扩展”。

DR 情景：S17 承诺 RPO≤5min、RTO≤30min；D1 每日 00:00 备份且没有日志增量，11:00 数据库损坏，则最近可恢复数据可能只有 00:00，丢失最多约 11h，RPO 失败。即使有可读备份，恢复花 20min、密钥/身份恢复 15min、应用验证 5min，若三者串行则总 40min，RTO 也失败。若备份和密钥恢复可并行，目标耗时才可按 max(20,15)+5=25min 推演。需要演练真实恢复顺序、权限、密钥、外部依赖和恢复后订单/库存对账。不能把备份成功、Pod ready 或单一服务 SLO 当作端到端业务恢复。相邻[Golden Signals、SLO Dashboard 与故障复盘](05-Golden-Signals、SLO-Dashboard与故障复盘.md)专讲观测、告警和复盘。

### 5.3 API/服务生命周期作为有条件的状态机

这是本章自定义状态机，不是 Backstage 等产品的内建状态或执行器。状态作用在具体实体上：A1 可以 Deprecated/Retired，而 S17 和 A2 仍 Active，不能将 API 弃用误当整个服务可删除。

```text
Proposed --[负责人+边界+契约+发布/运营就绪]--> Active
Active --[替代方案+消费者清单+时间表]--> Deprecated
Deprecated --[迁移证据+停流验证+处置审批]--> Retired
```

Deprecated 阶段仍维护必要安全补丁、值班和支持承诺。退役过程可有内部子状态（Observe、TrafficDisabled、CleanupPending）；未满足退出条件不可提前 Retired。回退 Deprecated 到 Active 需要恢复公告与责任；退役后若已不可逆删除数据，不能随手改回 Active。

对 A1，假设规定 60 天迁移窗口（自通知日开始），每周一批处理、月末对账和两周离线重试；组织还要求最近 35 天可信流量证据、所有已知消费者迁移确认、无未解决的未知消费者以及保持 7 天受控恢复窗口。具体关闭日期要满足所有条件而非只满足日历。35 天仅是示例组织阈值，需要覆盖实际最长业务周期；如果发现季度调度，延长或直接验证季度流程，不能只等待 35 天盲判。

| 时刻 | 证据 | 决策 |
|---|---|---|
| D0 | order o7、reconciliation r3 使用 A1；未知共享 API key | Deprecated，可现有调用，阻止新接入 |
| D20 | order 升 o8，兼容测试 + 运行 A2 确认；r3 尚未升级 | 不停流 |
| D40 | r4 迁移；未知 key 仍有调用 | 不能宣称所有已知/未知处理完 |
| D50 | 未知 key 查明是月末脚本 M，完成迁移；日志可信 | 重新计算最后 A1 有效请求时间和覆盖窗口 |
| D60 | 时间已到，但距 D50 仅 10 天 | 不停流；至少等到 D85 且条件均真 |
| D85 | 满 35 天，覆盖月末、重试，所有签认完成 | 可受控停流并观察；保留回滚窗口 |
| D86 | 如出现未迁移合法客户端 | 应暂停清理/按承诺恢复路由并更新清单 |
| D92 | 7 天停流窗口结束，无异常且批准齐全 | 处置 A1 专属资源；保留 S17/A2 共用资产 |

消费者可见性（Consumer/Usage Visibility）使用 client ID、API key 所属团队、SDK 版本、API 路由、网关日志/指标、授权与事件订阅记录；服务目录记录谁声称依赖、实际观测与最后确认时间。匿名调用、共享凭据、离线脚本降低可见性：需要治理身份或依据已批准的外部支持承诺，而不是凭缺身份按零消费者处理。通知要包含替代路径、行为差异、迁移示例、测试环境、期限、责任人和未迁移后果；旧协议的文档、测试和回滚仍要维持到窗口结束。

OpenAPI 3.1.1 可在 Operation Object 设置 deprecated: true，向消费者和生成工具表明应迁移；并不让 API 自动返回失败。RFC 8594 定义 Sunset 头，值为 HTTP-date，例如：

```http
HTTP/1.1 200 OK
Sunset: Sun, 28 Mar 2027 00:00:00 GMT
Link: <https://example.invalid/migrations/reservation-v2>; rel="sunset"
```

这是预期 URI 停用日期与迁移信息，不是自动禁用路由或授权机制，也不保证所有客户端读取。若支持期限调整，通知和响应头同步更新；已弃用不等于立即不可用。

判断停流的证据模型（不连接任何生产环境）：

```python
def may_disable(elapsed, quiet_days, telemetry_ok, pending, approved):
    return (elapsed >= 60 and quiet_days >= 35 and telemetry_ok
            and not pending and approved)

for state in [
    (60, 10, True, [], True),
    (85, 35, False, [], True),
    (85, 35, True, ["month-end"], True),
    (85, 35, True, [], False),
    (85, 35, True, [], True)
]:
    print(may_disable(*state))
```

预期 False、False、False、False、True。此函数只回答是否满足本例进入停流观察的条件，不回答能否删除数据；真实流程需审计每个布尔值的来源、覆盖时间、身份分类与责任人。若 35 天的指标源故障，即使请求数显示 0 也不是有效零流量：对比日志心跳、已知健康流量、网关覆盖和监控完整性。

### 5.4 退役执行、回滚与资源对账

受控停流可先阻止新接入，迁移老消费者，按路由粒度撤去正常入口（例如对已正式停用操作按契约返回 410），然后观察、处理残余请求；支持承诺仍有效时不要提前关闭。仅保留镜像无法保证回滚：旧路由、身份、证书、配置、数据库 schema、消费者兼容及依赖都必须能恢复。停流后若发现未迁移调用，应按已批准回滚路径恢复 A1 而不重建 S17。涉及不可逆操作，等待回滚窗口结束和对应责任人批准。

S17 同时提供 A1 和 A2，退役对象是 A1：检查具体资源的引用集合。下表从图及实际云/运行清单交叉核验，数字仅教学：

| 资源 | 仍在使用？ | 停用后的处理 |
|---|---|---|
| gateway route /v1/reservations、旧 SDK 下载 | A1 专用 | 受控停流，恢复窗结束后删除路由/维护公告，文档留替代链接 |
| DNS/LB、证书、S17 服务账号 | A1+A2 共用 | 不能随 A1 删除；验证只移除专用授权 |
| D1、备份、日志、搜索索引、导出 | A2 仍用；部分有审计保留要求 | 继续由责任人持有；仅按批准的保留/转移/删除计划处理 |
| A1 专属测试环境、定时作业、Secret | 无其他调用者（需核对） | 取消调度，撤销专用身份/密钥，清理资源 |
| 旧事件 Topic/队列 | audit 仍订阅或需要重放 | 不能凭 HTTP A1 退役删除；先另行迁移事件及确认保留期 |
| 专属告警、Dashboard、计费标签 | 观察期仍有用 | 清理失效告警/视图，保留所需日志与历史引用 |

DNS 移除还要考虑 TTL、外部缓存与域名被重新占用风险，凭据撤销前确认没有共用者；Topic 删除可能丧失回放数据或影响其他订阅者。业务停止不自动授权删除个人数据或审计记录；保留、归档、删除或转移要由对应责任人依适用要求确认。

若整个服务真的退休，检查计算、LB、DNS、证书、IAM/服务账号、数据库、对象存储、队列/Topic、定时任务、告警、日志与计费。比如清单仍有闲置 A1 独占 LB 20 EUR/月和按政策保留一年、归属明确的归档 5 EUR/月，前者为待清理残留，后者不是误留，但要有 Owner/保留期限/预算；不能以应用副本为 0 认定账单为 0。Retired 墓碑保留稳定 ID、日期、替换关系与历史责任，防止下次导入同名对象或旧调用者查询时失去迁移线索；不保留敏感内部细节。

## 六、面试练习：连续追问必须基于前面的对象与状态（U6）

以下均为教学模拟题，非任何公司的官方真题。先作答，再对照答案。

### 6.1 目录里生产版本显示 d43，实际在运行 d41，应该相信谁？

**答案：**不要以目录或 Git HEAD 单方面覆盖实际运行状态。分别查部署键 (S17,prod,eu-west) 的成功发布序号与镜像 digest，查实际副本及更新时间。若 d43 仅在 test，不能混入 prod；若生产发布失败但残留 d43 副本，展示 desired/deployed 与 observed 的不一致，并调查滚动状态。服务 ID 跨环境一样，部署不是同一行。

**追问一：**若事件 43 先到、41 后到，为什么不以最后到达为准？源 releaseSeq 确定提交顺序，CAS 只允许推进较新已确认成功序号；晚到与重复不覆盖。**追问二：**回滚到 d40 却用了更大 44 是否合理？合理，回滚是一项新操作。**追问三：**目录 provider 拉取返回空列表，何时能删？只有可信完整快照/明确删除证据，加生命周期批准；失败或部分响应保留旧状态并标 stale。

### 6.2 provider 新增可选字段，同时把 ACCEPTED 扩成 PENDING；自动结构检查通过，还能直接部署？

**答案：**不能只看 diff：旧请求缺可选字段通常仍可处理，但旧严格解码器可能拒绝响应新增字段，旧枚举解析可能无法识别 PENDING，哪怕 JSON 语法完全正确。按 o7、r3 等实际生产消费者版本和 provider 候选 p21 验证矩阵，再查业务状态含义、授权、限额及真实运行行为。

**追问一：**若 o8 已发布且能处理 PENDING？仍检查旧版是否在线、离线或可回滚。**追问二：**消费者 Mock 全绿，为什么 provider 可能失败？Mock 不是实际代码执行；需要把同一契约交由 provider 验证并绑定实际制品。**追问三：**can-i-deploy 成功后就写 production？不，部署成功并验证后才记录；若并发改变环境，应重新核对。

### 6.3 一个目录护栏应该何时 fail closed，何时允许缓存？

**答案：**新服务缺 owner 或敏感 API 缺认证证据应拒绝上线；已验证服务低风险变更，政策允许有期限签名快照、核验其他强制证据时，可以在目录短时故障继续。U3 例中 10 分钟快照可用，20 分钟超期不可用。例外要绑定规则、候选、环境、审批和到期日期，不替代实际安全控制。

**追问：**scope 正确是不是有权限访问所有预留？不是，必须按租户和对象在应用验证，不能依赖网关的粗粒度 scope；使用跨租户负例证明不会泄露。

### 6.4 给定 U4 的图和时间线，DB 故障影响谁？支付加速 30ms 能否改善端到端时间？

**答案：**从 inventory-db 沿反向边得到 inventory、order、reconciliation、web；这是候选影响集合。核心库存必须成功且不可缓存的假设下订单创建失败，但其他非库存操作可能继续。支付原 50ms，库存 80ms 并行执行；支付降至 20ms 后总时长仍为 10+80+10=100ms，库存是关键路径。库存降至 30ms、支付维持 50ms 则为 70ms。

**追问一：**pricing 同样可达四个上游，是否全失败？它可选且在有效缓存条件下可维持核心功能；缓存过期需要按业务约束判断。**追问二：**图有环是否立即拆？看是否同步互等、资源被持有；两个线程都等待 B 而 B 必须回调 A 的同一池才可能饥饿，异步环未必死锁。**追问三：**三副本为何仍有单点？D1 共同必需，副本共享资源的失效使所有写入失败。

### 6.5 迁移窗口 60 天已过、最近 10 天 0 旧流量，能关 A1 吗？能删 D1 吗？

**答案：**不能。U5 规则还要求 35 天可信证据、覆盖业务周期、消费者确认和批准；D50 到 D60 仅 10 天，D85 才可能进入停流。D1 与 A2 共用，即使 A1 确实 Retired 也不能删除。旧接口、数据资源各有自己的引用关系和批准条件。

**追问一：**监控显示 35 天 0，但采集器停运？证据不可信，验证日志覆盖与心跳，不能以空结果通过。**追问二：**关路由后发现旧脚本？恢复窗口内根据支持承诺恢复 A1、查身份并迁移，暂停不可逆清理。**追问三：**Owner 字段改成平台团队算接管？不；需要实际责任范围、访问/部署权限、值班与恢复演练。

## 七、扫雷自测（逐题答案与理由）

1. **S17 在 2 个环境部署，共 4 个实例，目录要建 4 个业务服务吗？** 不。一个稳定服务身份，按环境/区域关联部署实例；实例删除不改变业务服务生命周期。
2. **成功序号 43 回滚到了 d40，迟到 41/d41 可以写入吗？** 不可；43 是更新操作，比较部署序号而非 digest、版本名称或接收时间。相同序号不同 digest 是冲突。
3. **新 provider 增加 expiresAt，旧 client 严格只允许 id/status，返回会怎样？** unknown field；宽松解析可成功，但还需测试业务含义；字段增加并非普遍兼容。
4. **首次预留扣库存后响应超时，使用新幂等键重试可行吗？** 不安全。数据库可能已提交，新的键被判为不同交易；原键在约定保留期和作用域内可定位原结果。
5. **排序 [50,40,30,20]，第一页 [50,40] 后插入 60，OFFSET 2 与 cursor<40 各返回？** 前者 [40,30] 重复 40，后者 [30,20]；cursor 仍不保证跨页快照。
6. **所有最新分支的 Pact 都成功，但生产 r3 没验证 p20，可部署吗？** 不满足本例门禁。当前实际环境的版本及灰度/回滚窗口才是比较对象，UNKNOWN 不是 PASS。
7. **Trace 七天未见 reconciliation→A1，删除边？** 不。按静态声明、调度、身份日志及观测覆盖复核；无观察不是不存在。
8. **异步 publish 成功且 HTTP 请求成功，audit 积压两小时，系统健康？** 只证明前半链路成功。本例 audit 延迟目标 60s 已违约；须检查积压与消费恢复，不能用 HTTP 200 替代最终业务目标。
9. **每笔 2 写，后台 100 写/s，DB 安全容量 800 写/s，400 笔/s 能靠增加 Pod 达成吗？** 需求 900 写/s 超上限；应用扩容无法解除共享 DB 约束，评估限流、降低写放大或 DB 扩容。
10. **凌晨备份、11 点损坏，RPO≤5 分钟，能否达标？** 无增量时最近备份 00:00，可能丢失 11 小时，不达标；恢复时长还需按依赖顺序验证 RTO。
11. **Sunset 响应头已过期，调用方未迁移，必然 410 吗？** 不。头只表达预期停用日期，不直接操作路由；需按迁移承诺、实际停流策略处理。
12. **A1 停流、容器已删、LB 和归档仍计费，怎么判断？** 若 LB 专属且无保留理由则需清理；按批准保留且有 Owner 的归档是有意资源。若 S17 与 A2 仍活跃，不应删除共用容器或数据库。

## 八、验证与速记

### 8.1 本章实验和核验范围

本次在隔离环境运行 Python 3.12.16，使用正文原样的四段独立短程序：部署事件序号合并（六次状态与表一致）、消费者严格/宽松解码（ok、unknown field、unknown enum、missing）、依赖图反向遍历（含可选边、环的四组输出与正文一致）、停流条件五组布尔值。它们是教学模型，不声称实际目录、网关或 Pact/Kubernetes 产品集成已经成功。状态合并在真实分布式环境还要使用事务或 CAS；单进程实验不证明并发安全。JSON 声明经 json.loads 解析成功，两段 YAML 经 PyYAML safe_load 解析成功并核对顶层字段；YAML 仅做语法解析/静态字段检查，不宣称通过 Backstage/OpenAPI 产品级语义验证；Pact 命令和 HTTP 响应仅为说明，未调用外部服务。容量、延迟、DR 数字均为明确假设与演算，不是测量报告。

### 8.2 一手来源与章节边界

以下来源本次核验（2027-01-01），作为版本/实现依据而非取代本章讲解：

- [Backstage Catalog Descriptor Format](https://backstage.io/docs/features/software-catalog/descriptor-format/)：v1alpha1 描述符与实体引用关系；[The Life of an Entity](https://backstage.io/docs/features/software-catalog/life-of-an-entity/)：导入、加工、拼装及删除行为。按官方当前文档示例说明，不假定所有目录产品实现一致。
- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)：固定标准版本的操作、Schema、请求/响应、deprecated；不代表最新版本或所有工具支持程度。
- [AsyncAPI Specification 3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)：应用角度 send/receive 与 channels/messages，投递/事务独立于描述。
- [Pact Broker Can I Deploy](https://docs.pact.io/pact_broker/can_i_deploy)：支持环境部署记录的实现与版本矩阵、命令；实际 CLI/Broker 版本需保证支持相关参数。
- [RFC 8594](https://www.rfc-editor.org/rfc/rfc8594)：2019 Informational RFC，Sunset 的 HTTP-date 及迁移信息链接，不是自动关闭机制。

### 8.3 面试前速记

- 稳定 service ID ≠ repo ≠ deployment ≠ instance；目录在管理面，发现系统在数据面。
- 字段来源各自独立：保留上次成功、观测状态、源序号、CAS、定期核对；未知不是空集。
- 兼容问方向、实际版本与语义：发布契约摘要、制品摘要、消费者矩阵、网关/应用负例共同形成证据。
- 依赖图有方向、类型、环境和证据；反向闭包只是候选，必需性、缓存、异步时效与共享故障域决定真实影响。
- Owner 交接要有能力和责任证据；Tier、容量、RPO/RTO 用数字和实际依赖推导。
- 生命周期作用于具体实体；迁移、可信零流量、停流观察、回滚、资源与数据处置、墓碑，各自有独立条件。
