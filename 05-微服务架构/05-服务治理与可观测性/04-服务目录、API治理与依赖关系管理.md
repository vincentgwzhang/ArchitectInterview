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
          description: Reservation accepted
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

required: true 表示 body 必须存在；Schema 的 required 列表是 body 内的必需字段，两者不同。openapi 是描述格式版本，不是业务 API 版本；info.version 描述 API 文档版本，与 URI 路径版本的对应由团队约定。典型 consumer 根据规范生成 client 或写请求，provider 根据规范实现并测试；即使文档说 201，服务也仍可能返回错误字段或未授权数据。

AsyncAPI 3.0.0 描述应用所执行的消息操作（send/receive）、channel、message 与协议 binding。例如 order 服务 send OrderAccepted 到 orders.accepted，库存服务 receive 同一地址。消息契约还要记 eventId、orderId、partition key=orderId、业务语义“订单已持久化受理”、重复/重放与保留期。字段未变却把触发时点提前到参数校验后，库存可能预留最终未受理的订单。规范不会替 Broker 或应用提供 exactly-once：仍要分析确认、幂等与恢复。Schema Registry 的消息结构兼容检查只是契约治理的一层，具体 Avro/Protobuf 等见[事件版本与兼容性管理](../02-服务通信/05-Schema-Registry、事件版本与兼容性管理.md)。

Contract-first 先发布讨论中的定义再实现，消费者可并行生成客户端；Code-first 从代码生成，减少手工漂移，但不能把框架偶然暴露的字段当正式承诺。两者都需要确定已发布的基线、版本化的契约/测试及绑定制品的证据。

### 2.2 四个方向推演兼容性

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

为什么环不一定死锁？若 A 调 B 只读并立即返回，B 的 callback 是独立异步事件，就没有同步互等。但是设 A 的工作线程池只有 2，两个外部订单占满并同步等待 B；B 在返回前同步回调 A，回调进 A 队列无人执行，双方等待直至超时，造成线程饥饿。若取消 callback、在 A 请求 B 时传递所需数据，或分开处理回调资源，等待环可消失；单纯増加 2 个线程可能在下次高并发重现。异步化需处理状态、重复、重放和最终一致性，不能为消除图上的环强行加 Broker。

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

## 五、Ownership：把责任写进交接与运营

Owner 是对服务长期维护、契约和风险负责的团队，不等于每次事故的唯一处理人，也不等于提交最多代码的个人。On-call 是当前响应安排，两者应通过团队目录和排班系统连接；目录可以链接实时排班，不必把每天的人名复制到文件里。

Tier-1 是组织定义的高关键度等级，并非通用行业标准。本章将其定义为故障会显著影响核心交易或关键业务的服务。它至少需要有效值班与升级路径、可测 SLO、容量计划和灾难恢复方案，并验证关键依赖是否具有相容的目标。

Capacity Planning（容量规划）应记录需求驱动因素、峰值、瓶颈、扩容延迟和限额。例如每笔订单需要两次数据库写，峰值翻倍后数据库比应用先到上限；增加 Pod 可能只提高连接压力。DR 需演练恢复顺序、备份可读性、密钥和外部依赖，不能只贴“已启用备份”。

无 Owner 服务应进入明确风险队列：转交给接收团队、正式退役，或由平台按商定范围托管。转交需要接收方确认代码/部署权限、数据责任、契约、已知问题、值班和演练，并设置生效时间；把目录 owner 改成另一个组不等于交接成功。

平台托管应说明覆盖范围，例如平台维护运行环境，业务团队仍维护规则与数据。若平台临时兜底，设置期限和升级负责人，防止把“没有人负责”改写成“默认平台负责”。组织调整时根据团队变更自动产生复核任务，避免服务随团队消失而失联。

## 六、生命周期：从提议到退役的可验证状态机

### 6.1 四种状态与转换条件

Proposed → Active → Deprecated → Retired 是本章建议的组织状态机，不是所有目录产品的内建标准。Proposed 有用途、拟任 Owner 和边界；Active 表示已被允许提供服务且运营要素就绪；Deprecated 表示不鼓励新增使用并有迁移计划；Retired 表示已停止提供约定能力并完成经批准的退出处理。

状态转换需要证据。Active 应绑定实际发布、契约和责任；Deprecated 应绑定替代方案、消费者清单、通知与停用目标；Retired 应绑定依赖确认、停流验证及资源处置结果。弃用期间仍需值班、修复和安全维护，不能把 Deprecated 当作免责标签。

### 6.2 弃用不是“发一封邮件”

先建立 Consumer/Usage Visibility（消费者及使用可见性）：结合客户端身份、API Key 所属团队、SDK 版本、网关调用、Topic 订阅与目录声明识别使用方。共享凭据、匿名接口和离线脚本会降低可见性，应逐项处理未知消费者，而不是凭缺失身份宣称没有用户。

迁移计划包含新旧行为差异、迁移示例、测试环境、期限、负责人、未迁移后果与必要例外。OpenAPI 的 deprecated 标识用于表达弃用意图；RFC 8594 的 Sunset 响应头可表示 URI 预计何时不再响应，但并不能保证消费者读取或执行迁移，也不等于访问权限自动失效。组织通知、合同约束及确认仍要独立完成。

流量归零是重要证据，却不是唯一退出条件。观察窗口应覆盖最长合理业务周期和重试/离线场景；月末作业可能连续数周无调用。结合消费者签认、代码和调度检查，区分真实零请求与遥测失效，验证访问日志和计数覆盖。对未知外部消费者要依据已有支持承诺决定停用，不能擅自缩短窗口。

### 6.3 退役执行与回滚

退役采用分阶段执行：停止新接入并完成迁移，撤去正常入口或限制路由，保留约定的观察与恢复窗口，再按批准计划释放资源。回滚能力需包含应用制品、路由、身份、数据兼容与依赖，不能只保留一个容器镜像。

资源清单应覆盖 DNS、网关路由、负载均衡、证书、Secret、服务账号/IAM、数据库、对象存储、队列/Topic、定时任务、Dashboard、告警、日志保留和计费资源。删除 DNS 需考虑缓存与域名被重新占用风险；撤销凭据要确认没有多个服务共用；删除 Topic 要考虑重放及其他订阅者。

数据处理必须明确保留、归档、删除或转移的依据与责任，禁止把业务退役自动等同于删除所有数据。备份、搜索索引、缓存、导出文件和审计记录也要纳入范围；涉及保留要求时由对应责任人确认。具有不可逆性的删除应在回滚窗口结束且批准条件满足后执行。

最后关闭无效告警、更新依赖并对账成本。目录保留 Retired 墓碑记录，说明曾经存在、何时停用、替代服务与责任信息，防止旧调用者找不到迁移线索；墓碑无需保留敏感内部细节。若资源残留仍产生成本，退役工作就没有完全闭环。

## 七、贯穿示例：一份声明怎样进入工程流程

下面是组织自定义的简化声明，不是 Backstage、Kubernetes 或 OpenAPI 配置，未经工具执行验证：

```yaml
serviceId: inventory-reservation
ownerTeam: fulfillment
lifecycle: Active
criticality: Tier-1
repository: https://example.invalid/repos/inventory
contracts:
  provides: [inventory-http-v2]
  consumes: [order-accepted-v1]
dependencies:
  - target: inventory-db
    kind: synchronous
    required: true
    failureMode: reject-new-reservations
operations:
  sloRef: inventory-reservation-slo
  runbookRef: inventory-reservation-recovery
  onCallRef: fulfillment-primary
dataClassification: internal-business
```

这份声明表达服务身份、责任、契约和失败语义；引用必须解析到受控对象，example.invalid 是占位地址。它不能证明数据库真的被使用、权限已配置或 SLO 达标。CI 验证引用与枚举，部署事件补充环境/制品，运行观测与声明对比，负责人处理差异。

例如运行 Trace 出现新的 external-pricing 依赖，系统应产生待确认关系，要求团队说明是否必需、超时和数据流。不能直接把观测结果变成授权白名单，否则一次异常连接就可能扩大权限；目录发现与权限审批是不同动作。

如果目录平台暂时不可用，发布流程如何处理取决于字段重要性和缓存。已验证的既有服务可以使用有期限的快照继续低风险发布；新服务缺少 Owner 或身份边界时应阻止正常上线或走明确例外。门禁可用性与安全性需要具体设计，不能一律“失败放行”或把所有故障变成全公司停止交付。

## 八、面试完整回答与追问

### 8.1 “如何避免服务目录变成过期 Wiki？”

参考回答：“我先给服务稳定 ID，并为归属、契约、部署和运行观测分别定义权威来源。团队在代码审查中维护声明，CI/CD 和运行平台补事实，所有字段保留来源与更新时间。定期核对漏事件和冲突，不把空观测当删除。目录要参与找 Owner、变更影响和事故响应，过期字段会形成具体任务，才能有持续维护动力。”

追问“能否全部自动生成？”回答：“部署位置可自动观测，但业务负责人接受责任、依赖是否可降级、数据用途等需要明确声明与确认。自动发现提供证据，不能替代组织承诺。”

### 8.2 “API 加字段是否兼容？”

参考回答：“要说明方向和实际消费者。新增可选请求字段通常容易让新服务接受旧请求，但新增响应字段仍可能让严格旧客户端失败；新增枚举、改变单位和行为更危险。我会比较已发布契约，测试真实旧 SDK 与消费者契约，并在运行环境验证，不能只靠 Schema diff。”

追问“自动检查通过还要人工吗？”回答：“结构工具不能充分理解价格单位、权限和事件时机。人工集中评审高风险语义与例外，常规风格用自动护栏，避免所有改动都排委员会。”

### 8.3 “依赖图能直接算出故障影响吗？”

参考回答：“它给出候选影响范围，需要边的必需性、超时、缓存与业务等级才能判断。静态和运行图互补，异步 Topic、低频批处理和共享基础设施也要纳入。三个副本共用一个数据库仍可能有单点，恢复进程后还要确认业务积压恢复。”

追问“图有循环要不要立即拆？”回答：“先看是否同步互等和资源持有，图环不自动等于死锁。按领域边界重构或异步化可以减少耦合，但异步化会带来状态、重复处理和最终一致性成本。”

### 8.4 “一个月没有流量，可以删旧服务吗？”

参考回答：“先确认遥测可信且窗口覆盖最长业务周期，再结合客户端身份、代码引用、调度、订阅和消费者确认。完成弃用承诺与迁移，分阶段停流并保留恢复窗口。最终处理权限、DNS、数据及成本资源，并在目录保留退役记录。”

追问“为何不直接删除数据库？”回答：“业务停用不等于所有数据都可删除，可能还有恢复、审计或共享消费需求。必须明确归档和删除依据，先核实副本和备份，按批准计划执行不可逆操作。”

## 九、扫雷自测与完整答案

1. **目录记录 production 版本来自最新 Git commit，是否可靠？**  
   不一定。代码合并可能尚未发布或部署失败。应使用成功发布记录与实际运行制品核对，保留仓库提交到制品到部署的关联。

2. **Trace 七天没发现某依赖，能删掉静态声明吗？**  
   不能。采样、未插桩、周/月批任务或遥测故障都可能解释缺失。标记待复核并查代码、调度和负责人确认，不能把未知当不存在。

3. **旧客户端处理所有已知枚举，新服务只新增一种状态，是否无风险？**  
   不是。旧客户端可能穷举报错或错误进入默认分支。需要未知值策略、真实旧客户端测试或版本隔离；结构合法不等于行为兼容。

4. **order 不再同步调用 inventory，改订阅事件后是否没有依赖？**  
   仍依赖事件语义、发布完整性、Broker 和消费时效。同步等待变少，但需考虑积压、重复、重放和端到端完成目标。

5. **把 Owner 改为 platform-team 是否完成无人服务整改？**  
   没有。接收方要确认维护范围、权限、值班、数据与恢复责任，完成交接和演练。字段修改只是记录，不是实际能力转移。

6. **所有实例都有跨区域副本，是否消除了单点？**  
   不一定。共享身份、DNS、数据库和发布配置可形成共同故障域。应按用户能力分析必需路径和恢复依赖，不能只数实例。

7. **Sunset 头已发出，是否可以不再联系消费者？**  
   不可以。它表达预计失效时间，消费者未必读取，且不代替支持承诺和迁移沟通。仍需使用证据、通知与例外管理。

8. **服务容器全删了，账单仍有存储和负载均衡费用，退役是否完成？**  
   未完成资源闭环。要对账所有关联资源并明确哪些按保留要求继续存在、哪些应删除；保留资源需有 Owner、期限和预算，不能默认为遗留无人资产。

## 十、速记与来源

- 服务目录管身份、责任和运营元数据，服务发现管当前可连接实例。
- 自动同步必须有字段权威来源、时间和冲突处理；空观测不等于不存在。
- 契约包含结构与语义，兼容性必须说明新旧双方及读取方向。
- 模板、Lint、差异检查和网关形成护栏，高风险语义与例外才集中评审。
- 依赖边要写同步/异步、必需性和失败行为，Topic 与共享基础设施同样重要。
- Owner 需要接受责任；Tier-1 需要值班、SLO、容量和可验证 DR。
- 弃用要识别消费者、履行迁移窗口；退役还要处理身份、数据、DNS 和成本，保留墓碑。

一手来源（2026-12-12 核验）：

- [Backstage Catalog Descriptor Format](https://backstage.io/docs/features/software-catalog/descriptor-format/)：目录实体、Owner 与关系模型的产品实例。本文组织生命周期和 YAML 字段为自定义，不是该产品默认契约。
- [OpenAPI Specification 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)：HTTP 接口描述、Schema 和弃用声明；本章固定该版本，不宣称它是最新版本。
- [AsyncAPI Specification 3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)：事件驱动接口描述；本文采用其概念范围，未提供规范配置，投递和事务语义仍取决于实际实现。
- [RFC 8594：Sunset HTTP Header](https://www.rfc-editor.org/rfc/rfc8594)：2019 年 Informational RFC，描述预计 URI 失效时间及相关信息链接；不是迁移自动执行机制。

本文 YAML 仅为结构示意，未运行解析器、契约测试或目录集成；案例和运营步骤为教学推理，不包含用户实际项目经历。
