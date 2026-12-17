# 02. Pod、Deployment、Service、Ingress 与 ConfigMap

> 目标：从一次请求和一次发布解释对象如何协作，能设计可恢复部署并逐层定位故障。以2026-12-17核验的Kubernetes v1.38文档为范围，示例使用稳定API；控制器、网络插件和云实现仍需单独验证。所有场景为虚构教学，YAML与命令未实际运行。

## 一、声明式系统：API对象不是实际业务结果

Kubernetes把期望状态（Desired State）保存在API对象中，控制器（Controller）持续观察实际状态并调谐（Reconcile）使其接近期望。创建Deployment成功，只证明API接受了请求；镜像可能拉取失败、Pod可能没有可调度资源、应用也可能未就绪。状态和事件用于解释收敛过程，不能以“YAML apply成功”替代上线验证。

这些对象分别解决不同问题：Pod封装一起运行的容器；Deployment维护可替换副本并控制更新；Service提供稳定发现入口；Ingress或Gateway把外部请求路由到服务；ConfigMap与Secret提供配置和敏感输入。Label与Selector把对象关联。API声明、控制器和实际数据面之间存在传播时间，所以更新通常不是全局瞬间生效。

一个HTTP订单请求可能先经DNS和外部负载均衡到入口控制器，由域名和路径规则选择Service对应后端，再到某个就绪Pod。具体入口实现也可能直接使用EndpointSlice中的Pod地址，而非实际经过Service虚拟IP。逻辑路由关系不能当作所有实现都相同的逐跳网络路径。

## 二、Pod：共同调度和共同命运的边界

Pod是最小可调度单元，同一Pod中的容器一起安排在同一个节点，通常共享网络命名空间，通过localhost通信，并共享端口空间。因此两个容器都监听同一个地址的8080会冲突。容器可以挂载同一个声明卷以交换文件，但不是所有容器的根文件系统自动共享，也不是所有卷自动挂载到每个容器。

常见设计是一个主业务容器，只有紧密耦合的代理、文件处理或本地辅助能力才放入Sidecar。Sidecar是伴随主应用运行的辅助容器；其具体启动、停止顺序取决于使用普通容器还是受支持的原生Sidecar机制，不能仅凭名字假设顺序保证。独立扩容、独立发布或故障隔离需求强的组件应拆成不同工作负载，否则每扩一个业务副本也复制辅助容器，增加成本与耦合。

Pod身份由UID等标识，替换Pod是新对象，即使名称类似也不是原进程复活。容器崩溃后可在同一Pod内被重启；节点失效后通常由上层控制器创建替代Pod，而不是把原Pod“搬到另一节点”。不要把Pod IP、容器本地目录或内存当成稳定业务身份。

emptyDir卷在Pod存活期间可跨容器重启保留，但Pod删除后不会作为业务持久数据保存。持久卷声明（PVC）可请求持久存储，仍需定义访问模式、备份、恢复与应用一致性。把一个数据库进程放入Pod不等于获得复制、选主和数据安全。

Pod状态Running表示容器运行状态的概括，不保证业务可服务。Pending可能来自资源、亲和性、卷或镜像等前置问题，CrashLoopBackOff是容器反复失败后重启退避的表现，不能直接当作根因；应看退出原因、上一轮日志和事件。

## 三、Deployment、ReplicaSet与发布

Deployment主要适用于副本可替换的无状态服务。“无状态”表示请求不依赖某个特定Pod的本地状态，不表示业务没有数据库。ReplicaSet负责维护匹配模板的副本数，Deployment在模板变化时协调新旧ReplicaSet。通常不要直接手工维护它管理的Pod或ReplicaSet，否则调谐可能恢复期望状态。

修改Pod模板中的镜像、环境变量或配置引用会触发新一轮发布；只改副本数属于伸缩，通常不产生新模板版本。apps/v1 Deployment的Selector创建后不可随意修改，应把稳定服务身份作为Selector，版本Label放在模板中供观察，不要要求每次镜像更新都改Deployment身份。

滚动更新（Rolling Update）逐步增加新副本并减少旧副本。maxSurge限制期望副本数之外允许增加的数量，maxUnavailable限制更新期间允许不可用的数量；百分比计算有取整规则，不能凭直觉估算小副本服务。教学例子使用整数：3副本、Surge=1、Unavailable=0，控制器允许先创建额外新Pod，满足可用条件后再减少旧Pod。实际终止中的Pod仍可能占用资源，容量预算不能只算4个副本就认为绝不会超过。

minReadySeconds要求新Pod持续就绪一段时间才算可用，可减少瞬时就绪抖动；它不能替代业务错误率和尾延迟观察。progressDeadlineSeconds用于报告发布长时间无进展，Kubernetes Deployment不会仅因这个状态自动回滚；自动恢复需要上层流水线或控制器。发布卡住时先识别镜像、资源、探针或权限问题，不要无证据重复更新。

Recreate策略先移除旧副本再启动新副本，可能造成停机，适用于确需避免新旧并存且能够接受中断的工作负载；即便如此也不自动保证数据库写入单主或分布式互斥。滚动发布则必须保证API、事件和数据结构兼容，否则两个版本同时运行可能互相破坏。

回滚模板可以恢复旧镜像和声明，但不会自动撤销数据库迁移、已发消息或外部扣款，也不保证找回已删除的ConfigMap。保留兼容配置和恢复制品，执行后核验实际版本、就绪副本与用户旅程；同一环境并发发布应协调，防止旧决策回退后续健康版本。

有稳定网络身份、顺序或独立持久卷需求时可评估StatefulSet，它不等于数据库高可用方案。自建数据库还需承担备份恢复、升级、复制故障、容量与值班责任；运营能力不足时，托管数据库可能更合适。一次性批任务与周期任务通常分别考虑Job和CronJob，不要让Deployment不断重启一个本应完成的任务。

## 四、探针、资源与终止：避免把自愈变成自毁

启动探针（Startup Probe）为慢启动提供受控等待；就绪探针（Readiness Probe）判断当前是否应接收流量；存活探针（Liveness Probe）判断是否需要重启容器。就绪失败通常不重启，存活或启动探针达到失败条件才会触发相应重启行为。启动探针成功前，其他两类探针不会按普通流程抢先判死慢启动应用。

Liveness不应简单把共享数据库不可用当成“进程必须重启”，否则下游故障会使所有副本反复启动，进一步增加压力。Readiness也不能无条件依赖所有非核心下游，否则可降级服务会被全部摘除。探针应便宜、无业务副作用，明确是否验证核心能力；仅检查HTTP监听存在又可能放过真正不可服务的实例。

资源Request用于调度等资源决策，Limit用于运行时约束；二者不是应用性能承诺。内存Limit可能触发OOM终止，CPU Limit可能导致节流。应结合压测和运行趋势设置，Java还需为非堆和本地内存留余量。SecurityContext用于声明非root、禁止提权等运行限制，但镜像权限与卷权限仍需匹配。

终止时要协调端点状态变化、入口传播、应用停止接收新请求和在途排空。terminationGracePeriodSeconds是有限宽限期；preStop若存在也会占用该终止预算，不能先睡满全部时间再指望应用有同样长时间退出。连接、消息消费和事务结果可能跨越终止窗口，需幂等与恢复机制，不能用固定sleep证明零丢失。

## 五、Service：稳定发现，不是应用认证

Service为动态后端提供稳定发现接口。常见带Selector的Service通过Label匹配Pod，并由控制面维护EndpointSlice中的后端地址与状态；EndpointSlice是把服务后端分片存储的API对象，适合动态端点管理。正常流量通常只选择符合就绪条件的后端，但publishNotReadyAddresses等特殊设置会改变边界，应明确检查。

| 类型 | 解决的问题 | 取舍与限制 |
|---|---|---|
| ClusterIP | 集群内稳定虚拟IP与DNS入口 | 默认不直接提供公网入口，不是网络隔离或身份认证 |
| NodePort | 在节点端口暴露服务 | 需管理可达性、防火墙与暴露面，不适合随意绕过统一入口 |
| LoadBalancer | 请求外部负载均衡集成 | 取决于云或控制器实现，存在费用、配额和公网/私网配置 |
| Headless，clusterIP: None | 通过DNS发现具体后端等场景 | 不提供普通ClusterIP虚拟IP，客户端需处理多个地址和变化 |

Service的port是客户端访问服务的端口，targetPort是实际后端端口或容器端口名称，nodePort则是NodePort类型相关的节点端口。containerPort主要声明容器预期端口，不会让未监听的应用自动开始监听，也不会自动开放防火墙。

常见DNS名为service.namespace.svc.<集群域>，集群域可配置，不应把cluster.local当所有集群的硬保证。跨命名空间访问应明确名称；同命名空间短名不适合直接复制到所有环境。ClusterIP稳定也不保证每次连接选不同Pod，长连接、会话亲和和实现算法会影响分布，因此副本数比例不等于HTTP请求比例。

Selector错误可能完全没有匹配端点，也可能错误选中别的工作负载；匹配了Pod却都不Ready时也可能没有可用后端。应监控可用后端数量与业务成功率，结合Namespace、Label、EndpointSlice条件、端口和NetworkPolicy逐层检查。NetworkPolicy是控制允许网络通信的策略，是否生效依赖支持它的网络插件，Service本身不替代它。

## 六、Ingress、Controller与Gateway API

Ingress是HTTP/HTTPS入口路由规则API，不是自动运行的代理。实际转发由Ingress Controller实现，必须有相应控制器和匹配的IngressClass。没有Controller，创建规则可能没有任何流量效果；不同Controller的注解、重写、超时、限流与TLS行为不能当作统一标准。

基本规则按Host和Path选择Service后端。TLS终止涉及证书、私钥引用和客户端域名校验，还需决定入口到后端是否再次加密。TLS启用不代表业务权限正确，认证、租户授权、限流、请求大小与超时应在明确的治理层配置，服务端仍执行必要授权，避免内部调用绕过入口后越权。

Kubernetes v1.38文档说明Ingress API已冻结但仍保留稳定支持，不是宣布已经删除。新架构可评估Gateway API，它将网关基础设施与路由职责进一步区分，常见对象包括GatewayClass、Gateway与HTTPRoute；使用前需安装相应API和受支持实现，不能仅创建对象就假定生效。选择时考虑团队职责、现有控制器、所需路由能力、迁移成本与实现支持，不应仅为新名词重建稳定入口。

排查入口404时检查Host、Path、PathType与Class是否命中，以及响应究竟来自默认入口还是应用；502/503要检查控制器到后端的连接、协议、端口、就绪端点与TLS。状态码是线索而不是唯一诊断，因为控制器或应用都可能自定义响应。DNS、证书与外部负载均衡不在Ingress对象中自动全部完成，需要分别验证。

## 七、ConfigMap、Secret与变更一致性

ConfigMap保存非敏感配置，Secret保存敏感数据的专用API对象。Secret data中的base64是编码而不是加密；安全还需存储加密（Encryption at Rest）、基于角色的访问控制（RBAC）、审计及最小读取权限。外部Secret Manager可提供集中轮换与治理，但如何同步、挂载、授权和刷新仍是具体实现责任，不能用产品名代替安全设计。

配置可作为环境变量、挂载文件或通过API读取。环境变量不会随对象变化自动更新已有容器；卷投影会在一定延迟后更新，但subPath挂载不会收到相同的自动更新。文件已变化也不意味着进程重新解析，应用必须支持可靠Reload；不要把ConfigMap更新和应用生效画等号。

生产常采用版本化ConfigMap：为新配置创建新名称，将新引用写进Pod模板并滚动更新，记录制品与配置版本组合。这样传播可观察且易恢复，但需保留旧引用、处理混合版本兼容和对象清理。只修改同名ConfigMap内容不会自动改变Deployment模板，也不能保证产生新ReplicaSet。

Secret轮换需先让下游接受新凭证，再让应用切换并验证新建连接，最后撤销旧凭证。旧凭证撤销后，回滚旧引用可能再次失败；发生泄露时更不能重新启用它。ConfigMap和Secret都不适合存放无限增长业务数据，应设置大小、Owner和保留政策，不把完整配置或密钥打印到日志。

## 八、Label与Selector：身份不能随意漂移

Label是可查询的键值元数据，Selector用它选择对象。统一app、version、owner、environment等标签可支持工作负载关联、成本归属和监控。稳定服务Selector通常匹配app与组件角色，version用于观测和受控流量分组，不应不经设计地混进稳定Selector。

标签不是权限证明，攻击者若有修改对象权限，可能伪造owner或让Pod被Service选中；需要RBAC和准入规则共同治理。避免把个人信息、请求ID等不可控高基数（Cardinality）值转成所有监控标签，否则时间序列数量与成本会失控。需要详细追踪时使用受控日志或Trace。

两个Deployment的Selector重叠可能产生管理混乱，应明确Owner与匹配范围。删除或更改Label可能使Service不再发现Pod，即使进程完全健康；因此Label变化也需要审查和验证，不是无风险的文档修改。

## 九、贯通示例：版本化配置、滚动副本与稳定服务

以下教学清单假设应用监听8080，并提供/startup、/ready和/live三个无副作用端点；镜像必须替换为实际批准摘要。资源值和探针时限只是示例，必须按启动、峰值和依赖行为验证，不是通用生产默认值。未包含Namespace、Ingress、Secret和生产完整安全政策。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-config-v1
data:
  LOG_LEVEL: "INFO"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders
spec:
  replicas: 3
  minReadySeconds: 10
  progressDeadlineSeconds: 600
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: orders
  template:
    metadata:
      labels:
        app: orders
        version: v1
        owner: commerce
        environment: test
    spec:
      terminationGracePeriodSeconds: 40
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
      containers:
        - name: app
          image: registry.example/orders@sha256:<完整已批准摘要>
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: LOG_LEVEL
              valueFrom:
                configMapKeyRef:
                  name: orders-config-v1
                  key: LOG_LEVEL
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1"
              memory: "1Gi"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          startupProbe:
            httpGet:
              path: /startup
              port: http
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /live
              port: http
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: orders
spec:
  type: ClusterIP
  selector:
    app: orders
  ports:
    - name: http
      port: 80
      targetPort: http
```

Service选择所有app=orders的合格后端，不按version锁定，因此更新期间可同时选中新旧版本。端口链是Service的80到命名targetPort http，再对应容器8080；实际程序仍须监听Pod可访问地址，而不是仅绑定localhost。ConfigMap先存在且键名正确，否则环境注入可能阻止容器启动。

改为orders-config-v2并更新模板引用会创建新发布；只改ConfigMap-v1中LOG_LEVEL，已有环境变量不会刷新。3个副本若都被调度到同一故障节点，仍可能一起失效；副本数不是跨节点或跨可用区分布保证，需要额外调度约束与容量设计。本例也不保证应用实现了40秒内排空，必须实际测量。

## 十、由内向外排障，按证据缩小范围

先检查Pod是否创建、调度、拉取镜像和启动：查看事件、退出状态、当前及上一轮容器日志。再在受控条件下验证应用监听、探针、配置与权限，确认故障不只是进程内部。对生产排障使用最小权限并避免输出Secret。

应用直连正常而Service失败时，查Namespace、Selector、EndpointSlice、Ready条件、targetPort、网络策略和服务代理/网络插件。Service正常而外部入口失败时，查DNS、外部负载均衡、Controller、Class、Host/Path和TLS。不要一开始就重建全部对象，清空现场可能掩盖竞态与错误配置。

发布失败要区分期望副本、已更新副本、就绪副本与可用副本；检查新ReplicaSet及Pod事件，不能只看旧副本仍可服务就认为新版本完成。恢复后验证用户旅程、错误率与实际版本，并保留镜像和配置身份。业务写入结果未知时按幂等键查询，重启Pod不能撤销已提交事务。

## 十一、面试回答与深入追问

### 问：Pod与Deployment有什么区别？

答：Pod定义一起调度和共享网络等资源的运行单元，是可替换的短暂实例。Deployment声明副本与模板，借助ReplicaSet维持数量并协调新旧版本。单独建Pod缺少这层期望副本恢复与发布管理，所以普通无状态线上服务通常由Deployment管理，持久身份或批任务再选相应控制器。

追问：删Pod是否能发布新配置？答：可能让替代Pod读取当前配置，但不形成清楚的版本化发布证据，也会受模板和读取方式影响。应更新受控配置引用和模板，验证实际生效版本。

### 问：Service为什么访问不到健康Pod？

答：进程健康只覆盖应用一层，还要匹配Namespace和Selector、生成正确端点、处于合适Ready状态，并有正确targetPort与网络可达性。我会先看实际EndpointSlice，再验证监听、端口和网络策略，避免仅凭Pod IP可访问就判断Service应当正常。

追问：ClusterIP能保证内部安全么？答：不能，它提供发现和流量入口，不是身份认证与授权；仍需服务授权、RBAC及适用网络策略。

### 问：如何做到滚动发布不中断？

答：先保证新旧版本的接口和数据兼容，再为Surge预留容量，用Startup保护慢启动、Readiness控制接流和minReadySeconds观察稳定；同时设计入口传播、终止排空与恢复。发布系统观察业务指标并处理失败，不能假设Deployment超时自动回滚。长连接和在途交易仍需协议级处理，不能承诺仅凭几个YAML字段实现绝对零失败。

追问：数据库故障时Liveness应失败吗？答：通常不应机械这样做，重启无法修复共享数据库，还会放大压力；区分进程失活、核心不可服务和可降级能力。

### 问：选Ingress还是Gateway API？

答：先看已有控制器、所需协议与路由能力和团队职责。Ingress仍受支持但API冻结；新需求可评估Gateway API的角色分离与实现支持。迁移应验证TLS、路由、认证限流和可观测性，而非只换对象名称。

追问：配置了TLS就能信任请求吗？答：TLS保护传输和对应的服务身份验证，不代替租户和业务授权，也需评估入口到后端链路及可信代理边界。

## 十二、扫雷自测与答案

1. **同Pod容器自动共享所有目录吗？**不是。共享网络与可共同挂载卷，不代表根文件系统相同；目录交换需显式挂载和权限。
2. **Running是否等于Ready？**不等于。容器可以运行但尚未通过就绪条件，业务也可能失败。
3. **Deployment超时后会自行回到旧镜像吗？**不会因此自动回滚，主要报告无进展条件；上层发布系统需决定恢复并核验。
4. **3副本是否保证跨3个节点？**不保证。分布依赖调度约束和可用容量，需显式设计。
5. **Service没有可用端点只可能是Selector错吗？**不是。也可能命名空间、就绪、端点条件或特殊配置问题；错误Selector还可能选中错误服务。
6. **把targetPort设80就让应用监听80吗？**不会。它只是转发目标，必须匹配实际程序监听端口。
7. **ConfigMap文件更新是否自动Reload？**不保证。投影传播与进程重新解析是两件事，环境变量和subPath又有不同更新限制。
8. **Secret做base64是否足够保密？**不够。编码可逆，需要权限、存储加密、密钥治理与运行时边界。
9. **maxUnavailable=0是否保证用户零错误？**不保证。它约束更新可用性，不能解决数据兼容、连接排空、错误探针或下游故障。
10. **Ingress API冻结是否表示必须立即删除现有Ingress？**不是。冻结指不再扩展API，仍有稳定支持；是否迁移由需求、实现支持和成本决定。

## 十三、速记与一手来源

- Pod定义共同运行边界，Deployment维护副本与版本，Service稳定发现，入口规则由Controller执行。
- Running、Ready、Available与业务成功不同；发布API成功不代表收敛。
- Rolling需兼容与容量，超时报告不等于自动回滚。
- Selector、EndpointSlice、端口与网络是Service排障主线。
- Ingress仍受支持且API冻结，Gateway API需实现和配套安装。
- ConfigMap更新、文件传播和应用Reload不同；Secret编码不等于加密。
- 标签用于选择与归属，不是权限证明；避免不可控监控高基数。
- 副本和持久卷都只是构件，可靠性来自完整生命周期与恢复设计。

以下官方在线文档于2026-12-17核验，页面标示v1.38；集群版本、Controller与网络插件不同会影响行为。示例未运行集群验证，来源用于可选核验：

- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
