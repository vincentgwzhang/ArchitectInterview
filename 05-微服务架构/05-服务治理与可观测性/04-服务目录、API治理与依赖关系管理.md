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

## 三、Guardrail：让正确做法成为默认路径

Guardrail（自动化护栏）是在模板、构建、发布和运行边界落实共同规则，而非让委员会逐个批准所有接口。服务模板可以创建目录声明、健康检查、规范文件、测试骨架和遥测字段；Lint 检查命名与必填元数据；兼容检查比较已发布版本；网关执行认证、请求上限和访问记录。

一条可实施的流水线是：契约与代码提交后先验证语法及引用，再做结构差异与安全基线检查，运行提供方/消费者测试，生成绑定制品摘要的契约，部署小流量环境并验证实际行为。合并批准不等于生产发布，注册契约也不应提前宣称已运行。

规则要分严重度。缺失认证或公开敏感字段可以阻断；命名偏差可先警告；确需破坏兼容时走有负责人、消费者清单和截止时间的例外。紧急发布可以有受审计的快速路径，但例外要复查，避免“临时关闭检查”永久化。

网关能验证令牌、限流和请求大小，应用仍需做对象级授权、业务校验和幂等。例如用户具有 orders:read 范围，也不能读取其他租户订单。测试必须包含无令牌、错受众、跨租户、重复请求和过大分页参数等负例；目录中声明“有安全策略”不是运行时执行证据。

治理效果应看未知负责人比例、契约与生产偏差、消费者破坏事故、迁移时长和退役资源残留等指标。不能以 Lint 规则数量或审批数量作为成功标准。对小团队，可先使用仓库声明和简单检查；大型平台再引入门户、插件及集中分析，避免维护平台本身超过获得的收益。

## 四、依赖图：从服务名连线走向失败语义

### 4.1 静态声明与运行观测互补

Dependency Map（依赖图）用节点表示服务、数据库、Topic、外部供应商等实体，用有向边表达调用或数据关系。静态声明表达设计意图和低频路径，运行 Trace、网关和 Broker 观测反映实际发生。两者都不完整：声明会过期，Trace 会采样并漏掉夜间批任务，Broker 关系也未必出现在一次请求 Trace 中。

每条边应包含来源证据、环境、最后观测时间、协议、同步/异步、必需/可选、超时重试、数据级别及负责人。未观察到不等于不存在，长期未确认的边要标为未知或待复核；不能直接删除。区分客户端尝试数与业务请求数，否则重试风暴会把依赖强度夸大。

事件关系可建为 producer → Topic → consumer，而非简单说两个服务“解耦”。消费者依赖生产者事件语义和保留期，生产者可能依赖 Broker 可用性，业务流程还依赖消费者及时完成。异步降低同步等待，不能消除业务依赖和恢复责任。

### 4.2 关键路径、单点、循环与 Fan-in

Critical Path（关键路径）是在给定用户操作中决定完成时长的依赖链。并行调用不能全部相加，父调用包含子调用时间也不能重复累计。高延迟边若不在关键路径上，优化后可能不改善用户耗时。静态依赖图提供候选路径，需结合具体 Trace 和工作流验证。

Single Point of Failure（单点故障）是某组件失败足以使目标能力不可用。三个应用副本共用一个数据库仍可能有共同单点；两个区域依赖同一身份服务、DNS 或控制面，也不一定是真正独立。应从用户能力反推共同故障域，而不是按副本数判定高可用。

循环依赖如 A 同步调用 B，B 又必须回调 A，容易形成启动顺序、超时和变更耦合。检测到图上的环不等于一定死锁，但必须检查是否存在同时等待、锁持有和资源池耗尽。可通过明确领域边界、传递必要上下文、引入状态机或异步通知解环；异步化会增加最终一致性、重复处理和排障成本，不能只为让图好看而引入消息。

Fan-in 是一个服务被多少上游依赖。高 Fan-in 的身份、定价或配置服务需要谨慎发布、容量隔离和故障演练，但连接数量不是风险的全部：一个关键支付消费者可能比一百个非关键报表更重要。评估调用量、业务等级、失败是否降级、恢复窗口及共享数据影响。

### 4.3 变更影响分析与故障推理

虚构场景：inventory 准备移除 v1 预留接口。目录显示 order 同步调用它，夜间 reconciliation 作业每周调用一次，还有 Topic 消费者用于库存对账。只看一天 Trace，可能漏掉后两种流程。正确做法是合并声明、代码引用、网关身份、事件订阅和负责人确认，分别验证各消费者是否已迁移。

依赖图支持事故时估计 Blast Radius（影响范围），但“上游连着故障服务”不代表上游必然不可用。缓存、超时、熔断和可选路径可能允许降级；反过来，恢复上游进程也不代表积压已处理完。Runbook 应给出服务级和端到端业务恢复证据。

多服务可靠性也不能机械相乘。只有在明确独立等假设下，串行必需依赖的可用性才可作近似乘积；共同区域故障、重试和缓存会改变结果。面试更应说明假设和共同故障域，而非给一个看似精确的总可用率。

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
