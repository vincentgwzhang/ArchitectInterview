# 03. Service Mesh、Sidecar 与零信任通信

> 学习目标：从一次实际的 TCP/HTTP 调用出发，能指出代理如何得到目标地址和身份、在哪个阶段决定放行，如何验证版本路由、证书轮换、失败和 Pod 停机；最后能够依据证据选择 Sidecar、Ambient 或不使用 Mesh。以下案例、地址、时钟、成本参数都是教学假设。产品配置以 Istio 1.32（2027-01-01 核验的文档系列）、Envoy xDS v3、Kubernetes 1.33+ 原生 Sidecar 为边界，不代表所有网格都支持相同功能。

## 一、从一次请求理解 Service Mesh

### 1.1 Mesh 和 Gateway 到底分别管理什么

Service Mesh 是应用之外的通信中间层（Infrastructure Layer），而不是一个所有请求都必须经过的中央服务器。工作负载（Workload）是运行服务代码的实例或实例集合。它的身份应随运行主体而非 IP 变化。数据平面（Data Plane）负责在实际连接/请求路径中转发、加密、拒绝及记录；控制平面（Control Plane）负责观察服务发现、身份和期望配置，并编译、分发给数据面。Istio 的控制面是 istiod，经典数据面代理是 Envoy。其他产品的架构和 API 不一定相同。

假设 Java order、Go inventory、Python report 三个服务都需要 mTLS、超时、服务发现。逐语言 SDK 方案需要分别适配 TLS 密钥、升级、重试语义；网格可以把传输规则通过代理统一，但依旧不能替代业务事务、对象级权限和客户端的一致错误契约。API Gateway 一般承担系统外部入口、用户认证与快慢客户端适配；Service Mesh 管理服务间（East-West）连接，也可提供入口/出口网关。两者不互斥，也不是每次内部调用都要经公共入口转发。

设本章统一教学环境：

| 对象 | Namespace / 标签 | 实际地址或身份 |
|---|---|---|
| order Pod O1 | shop / app=order | 10.1.1.11；ServiceAccount order |
| inventory Service | shop / app=inventory 选择器 | DNS inventory.shop.svc.cluster.local；ClusterIP 10.96.0.20，port 80 -> targetPort 8080 |
| inventory Pod I1、I2 | shop / app=inventory, version=v1 | 10.1.2.21:8080、10.1.2.22:8080；ServiceAccount inventory |
| inventory Pod I3 | shop / app=inventory, version=v2 | 10.1.3.23:8080；同 inventory 身份 |
| report Pod R1 | shop / app=report | 10.1.1.12；ServiceAccount report |
| istiod | istio-system | xDS、签发与分发配置，信任域 cluster.local |

Service 是逻辑稳定名称/IP，EndpointSlice（由 Kubernetes 维护的端点列表）记录匹配的实例地址、端口、就绪状态等；Deployment 控制实例模板与副本。ServiceAccount 是工作负载在 Kubernetes 中的身份主体，而不是某个 Pod 的 IP。

### 1.2 Sidecar 的实际路径：三个独立连接，不是一条端到端 TLS

假设 O1 发 HTTP GET /stock/A，复用前没有现存连接，两端均已注入代理、Service 端口协议为 HTTP、所有端点就绪。典型 Sidecar REDIRECT 模式：

~~~text
应用 O1 (10.1.1.11)      源 Envoy              目标 Envoy I2       inventory 应用
 connect(10.96.0.20:80) → outbound listener   mTLS TCP to I2:8080 → local:8080
      HTTP plaintext     选 v1/I2；建 TLS       inbound filter       GET /stock/A
      HTTP response  ←    解密/记录    ←       加密响应         ← 200 stock=17
                    istiod --xDS/SDS等配置-->（控制通路，非请求转发）
~~~

应用先通过 DNS（假设标准 Kubernetes DNS）解析 Service；connect 的原目标是 ClusterIP 和 service port。在 Linux Pod 网络命名空间，入站/出站重定向规则把纳入捕获的 TCP 流量送到 Envoy listener（Istio 典型出站 15001、入站 15006，具体模式以有效配置为准）。代理识别原始目的地址，HTTP connection manager 解析请求，按 Host/:authority、path、method、header 等找路由，选择 upstream cluster，再从健康 endpoint 中挑 I2。代理自己的连接必须排除重复捕获，否则会形成环；Istio CNI 或 init container 可以负责设置规则；CNI 不是为每次 HTTP 请求执行路由的中央组件。

原应用 TCP 与代理到代理的 TCP 不是同一 TLS 会话；目标代理终止 mTLS，通常向同 Pod 的应用转发明文。Pod 内应用与代理共享网络命名空间。若要求连应用进程之间也不可见明文，可以由应用自身端到端加密，但代理不一定能再解析 HTTP。不能把链路加密等同于主机被攻陷时的内存保密。

具体回想三个场景：

| 改变条件 | 代理能做什么 | 结果 / 边界 |
|---|---|---|
| HTTP 请求在代理处可见 | 按路径/方法/头做 L7 授权、路由、单请求指标 | 两次 HTTP/2 stream 可以各自做路由，复用 upstream 连接 |
| 应用直接发 HTTPS，代理只 TLS passthrough | 可处理 TCP 连接及可见 ClientHello SNI 等，不能读取加密 URI | 即使代理间再套 mTLS，也不能按 /admin 授权内层 HTTP |
| 普通 TCP 自定义协议 | IP、端口、连接级规则；没有 HTTP method/status | 不能以 HTTP 403 表达每种拒绝，常见为关闭连接 |
| UDP、hostNetwork、排除端口、特权容器、loopback 等 | 是否捕获取决于产品/模式及端口；同 Pod 本地路径非独立安全域 | 仅测试 Service DNS 不足以证明所有管理端口受保护 |

若新建 Pod 打上注入标签，它不是立刻自动变成已注入的存量 Pod：Mutating Admission Webhook 在 Pod 创建阶段修改 PodSpec，添加 istio-proxy、启动参数、必要的卷及捕获配置（若使用 CNI，捕获实现不同）。改变 namespace 注入标签后须重新创建原 Pod 才能改变其模板；先核验 revision、生成的 PodSpec、代理 readiness 和实际抓取流量。Istio Sidecar 还有名为 Sidecar 的配置 CRD，用于限制代理可见的服务配置/监听器等；它不是注入容器本身，更不是安全 ACL。应用仍可能通过直接地址或其他出口访问，不能把配置裁剪当作隔离。

### 1.3 xDS：控制面如何使路由真正生效

Envoy 通过 xDS（发现协议集合）得到动态配置。以下是 Sidecar 模式的概念映射，非固定生成 JSON：

| 发现资源 | 负责状态 | 本例 |
|---|---|---|
| LDS Listener | 监听地址、端口、Filter Chain | outbound 15001 上捕获 TCP/HTTP |
| RDS RouteConfiguration | 虚拟主机、匹配、目标 cluster/权重 | host inventory；GET /stock -> v1 |
| CDS Cluster | 上游连接、负载均衡、TLS、熔断 | outbound\|80\|v1\|inventory.shop.svc.cluster.local |
| EDS ClusterLoadAssignment | upstream 的具体 endpoint、健康/权重 | I1、I2 的 IP:8080 |
| SDS Secret | 动态密钥证书与信任材料 | order 私钥、证书、CA bundle |

Istiod 观察 Service、EndpointSlice、VirtualService、DestinationRule 和安全规则等，将其转换成代理的配置；代理使用 gRPC discovery stream（常用 ADS 聚合多个资源类型）接收。SDS 的工作负载证书典型由 Pod 内 agent 提供，不是每个业务请求直接向 CA 查询。对 State-of-the-World xDS 来说，一种资源类型的响应带 version_info、nonce；代理回传 nonce 与已接受版本、若拒绝则带 error_detail。Delta xDS 订阅与资源版本表示不同，不能把 SotW 的 version 字段规则机械套给它。

教学推演，初始两源代理 P1/P2 的 EDS cluster 版本 X1 都含 I1/I2；RDS 都指 v1。I2 被替换为 I4(10.1.2.24)，期望 X2=[I1,I4]：

| 时刻 | istiod / P1 | P2 | 结果 |
|---|---|---|---|
| t0 | X1 | X1 | 两者均可能选 I2 |
| t1 | watch 收到 EndpointSlice 更新；发送 nonce=n2 的 X2 | 与控制面断连 | 没有跨代理瞬时原子更新 |
| t2 | P1 ACK n2/version X2；假设配置已生效 | 仍用 X1 | P1 新选择可能到 I4，P2 仍可能尝试 I2 |
| t3 | I2 已停止监听 | 仍选 I2 的请求 | connect failure 或超时；其他 I1 请求可能成功 |
| t4 | P2 重连并接受最新配置 | X2 | 两者收敛（仍须验证连接池与新请求） |

若 P1 NACK 某无效更新，它报告错误；这不保证整个配置批次未部分接受，也不保证所有其他资源都在 X1。即使 ACK 也只确认资源可接受/意图应用，不能证明 listener 已 ready、端点有响应或业务调用成功。不同类型资源版本独立，路由指向尚未可用的 cluster 可能产生短暂错误，需分阶段先准备目标，再发布路由；回滚同理。

在隔离实验集群（以下命令未在本轮执行）可按顺序查：

~~~sh
kubectl get pod -n shop -l app=order -o wide
kubectl get svc inventory -n shop -o yaml
kubectl get endpointslice -n shop -l kubernetes.io/service-name=inventory -o wide
istioctl proxy-status
# 假设实际 Pod 名为 order-1（替换为 kubectl 得到的名字）
istioctl proxy-config listeners order-1 -n shop
istioctl proxy-config routes order-1 -n shop
istioctl proxy-config clusters order-1 -n shop --fqdn inventory.shop.svc.cluster.local
istioctl proxy-config endpoints order-1 -n shop --cluster 'outbound|80|v1|inventory.shop.svc.cluster.local'
istioctl proxy-config secret order-1 -n shop
~~~

proxy-status 的 SYNCED 是最后下发配置已获 ACK；STALE 是发了更新未收到 ACK；缺席代理可能未连 istiod。结合实际 config、endpoint 状态和数据面测试，不把 SYNCED 当请求成功。头部 routing 匹配错误先看 route、无 endpoint 先看 selector/EDS，而非盲目增大重试。避免将含敏感材料的 proxy dump 发到公开渠道。

### 1.4 Ambient：节点代理与 Waypoint 分层，而非删掉代理

Istio Ambient 的 ztunnel 在每节点以 DaemonSet 运行，为节点上不同 Pod 的身份/网络命名空间执行 L4 安全与遥测；CNI 配合捕获，不代表所有流量穿过一个节点外部的中央进程。两个 ambient Pod 间的 TCP 被 HBONE（基于 HTTP CONNECT 的隧道）承载并使用 mTLS，ztunnel 持有与各工作负载身份相关的凭据；即使源/目标在同一节点亦执行路径策略。ztunnel 不解析应用 HTTP 头。

~~~text
O1 应用 -> 源 ztunnel == mTLS/HBONE == 目标 ztunnel -> I2 应用
                         或按目标选择:
             -> inventory Waypoint (Envoy L7) -> 目标 ztunnel -> I2
~~~

需要七层路由、HTTP 授权或请求指标时，为目标服务/工作负载部署并绑定 waypoint（独立于业务 Pod 的 Envoy）。Istio Ambient 1.32 的具体选择/绑定、入口网关及 sidecar 来源的 waypoint 路径功能有版本和配置边界；不能把只设置标签/创建 waypoint 等同于所有来源必经它。应验证直接 Pod IP、Service、网格外来源和 gateway 流量，并限制目标入站只接受预期路径（例如目标 L4 允许指定 waypoint 身份的规则，验证真实 principal）。在 waypoint 做原始调用者的 L7 授权，目标 ztunnel 的 peer 可能是 waypoint，不宜把所有跳的身份混在一起。Ambient 默认可接受来自非网格的明文，严格保护还需 PeerAuthentication STRICT 或要求认证身份的策略；仅启用 Ambient 并不能保证全路径强制认证。PeerAuthentication DISABLE 在 Ambient 不支持。

选择时区分两种成本：Sidecar 的故障通常落在单 Pod 代理（共同配置错误仍可能全局），节点共享代理的故障可以影响整个节点上的入网 Pod，但升级可与业务生命周期解耦。Waypoint 是额外 hop、CPU、容量和故障域。不能断言 Ambient 总是快或便宜。第六节给具体数量推导。

## 二、mTLS、证书、信任域和续期

### 2.1 证书不是密码：双向认证发生在哪里

普通服务器 TLS 客户端验证服务端证书（可信链、有效期、期望身份），协商会话密钥，使网络旁观者无法直接读明文/篡改不被发现。mTLS 增加服务端对客户端证书和私钥持有的证明。证书（公开的 X.509）含公钥、发行者、有效期和身份 SAN（Subject Alternative Name）；私钥必须保密。CA 签名将公钥与身份绑定。TLS 1.3 典型完整握手概念过程：

~~~text
O1 proxy -> ClientHello(支持算法、临时密钥份额)
I2 proxy -> ServerHello（协商参数/临时密钥份额）
            CertificateRequest + Certificate(chain, SAN)
            CertificateVerify(用服务端私钥签握手 transcript), Finished
O1       -> 验签、身份与有效期检查；发送自己的 Certificate
            CertificateVerify(客户端私钥签名), Finished
双方     -> 交换加密应用数据（对称会话密钥保护）
~~~

上图省略 TLS 1.3 加密握手消息的细节，不表示所有 TLS 版本或会话恢复都走相同消息序列。密钥协商与证书签名认证是不同操作；不是将私钥或每个 HTTP 请求送往 CA 加密。证书本身被复制而无私钥不能完成完整认证；CA 被错误信任、私钥泄露或没有验证期望的对端身份则不同。信任链有效不等于任意该 CA 签发的主体都是 intended inventory；客户端应验证对端服务允许的身份集合（Istio 自动关联服务的身份或明确 SAN 配置，检查生效值），否则可能连到错服务。

### 2.2 从 ServiceAccount 到 SPIFFE 身份

SPIFFE（Secure Production Identity Framework）定义可验证工作负载身份；SPIFFE ID 以 URI 表达，Istio 典型格式：

~~~text
order:     spiffe://cluster.local/ns/shop/sa/order
inventory: spiffe://cluster.local/ns/shop/sa/inventory
report:    spiffe://cluster.local/ns/shop/sa/report
~~~

授权策略的 source.principals 常用去掉 spiffe:// 的字符串（cluster.local/ns/shop/sa/order）；不是 Pod 名/IP/JWT sub。不同 trust domain 或集群是否共享身份、根证书及别名由配置决定，不能简单将跨集群同名账户视作同一信任主体。

Istio Sidecar 典型签发流程：

1. Pod 配置 serviceAccountName: order，挂载受限有效期和 audience 的 ServiceAccount Token（启动凭据）；不是 ServiceAccount 名字字符串即可证明身份。
2. Pod 内的 agent 生成私钥、CSR（Certificate Signing Request，包含待签公钥及证明），带身份凭据向 istiod CA 服务提交请求。
3. CA 核验 Token/映射主体，签发代表该工作负载身份的短期 X.509 证书；不能让请求者任意指定更高权限的 SAN。
4. Envoy 经 SDS 从本地 agent 获取证书、私钥、信任材料，建立 mTLS；agent 在到期前刷新，数据面连接可在通常不重启应用情况下使用新凭据。
5. 此过程失败时已有凭据仍可能有效；新实例没有旧凭据则不能建立受保护连接。对端认证不是调用 Kubernetes API 进行逐请求 TokenReview。

假设 O1 被替换为 O2=10.1.1.50，仍使用 shop/order，合法签得新证书。inventory 的 workload 规则不须随 IP 更新。若 report 被错误赋予同一个 ServiceAccount order，即使 app=report、IP 不同，其有效身份也可通过 order 的规则；因此每项最小权限主体应单独 ServiceAccount，约束能创建 Pod/指定该账户的权限。反例：两个 order 副本同一身份是合理的角色粒度，但不能说明某个具体 Pod 的唯一性。

### 2.3 续期、时钟、根轮换和长连接推演

教学时间表（不使用厂商固定默认 TTL）：O1、I1 叶证书有效 08:00–20:00，agent 计划 14:00 更新；CA 13:55–21:00 不可用，代理与路由正常。假设双方校验证书的本地时钟同步，不做会话恢复。

| 时刻 | 条件 | 新完整 mTLS 握手 |
|---|---|---|
| 12:00 | 双方证书有效 | 成功，连接 C 已建立 |
| 14:30 | 续期失败，但旧证书未到期 | 新连接仍可成功 |
| 16:00 | 新扩容 O2 无已签发证书 | 无法取得身份，受保护请求失败 |
| 20:01 | 任一侧旧证书到期 | 新完整握手失败（已有 C 不一定立即断开） |
| 21:00 | CA 恢复并签发，agent/Envoy 成功刷新 | 新握手恢复；验证所有实例 |

TLS 证书有效期主要在认证时校验，不天然每个应用请求重新校验证书或立即撤销 C；TLS 会话恢复、连接最大寿命、代理更新是否 drain 会影响实际效果。若需迅速切断被授权主体，还需目标授权撤销、连接生命周期与主动排空/隔离措施。时钟快 5 分钟会令同一证书在本地看似提前过期；检查 NTP 与 notBefore/notAfter。不要通过禁用证书校验修时钟问题。

根证书从 A -> B 轮换，假设客户端和服务端都用 A 签发的叶证书：

| 阶段 | 验证端信任 bundle | 签发状态 | A/B 双方可互通？ |
|---|---|---|---|
| 0 | A | A | 是 |
| 1 | A+B（先分发并确认全部必要端点） | 仍 A | 是 |
| 2 | A+B | A/B 混合，逐步刷新叶证书 | 是，前提期望身份与链匹配 |
| 3 | B | 全部已换 B、旧连接按需求排空 | 是 |
| 错误顺序 | 一部分只 A，另一部分只 B | 混合 | 异根握手失败 |

真实产品/CA 的根轮换流程可能需额外步骤和重启；双信任的概念计划不等于任意版本都支持在线替换。保护 CA 签发权限和私钥；泄露属于安全事件，可能需要加速撤销/隔离，不能默认继续信任被攻陷根。核验用短期证书余额、签发错误率、SDS 证书状态与双向探针；保留对旧客户端的有边界迁移计划而非全网明文降级。

### 2.4 一个可在本地复现的 TLS 验证实验

以下命令只生成临时教学证书和本地文件，不需要实际 Kubernetes。使用 OpenSSL 创建自签根 A、独立根 B、带 URI SAN 的 order 叶证书；验证链与实验身份信息。它只能验证 X.509 链和 SAN，不证明已实现真实 Istio 身份签发、TLS 双向握手或运行期策略。后文验证记录报告实际运行结果。

~~~sh
# 在新临时目录；退出后删除，不用于生产
d=$(mktemp -d)
(
  cd "$d" || exit 1
  openssl req -x509 -newkey rsa:2048 -nodes -days 2 -subj /CN=RootA \
    -keyout a.key -out a.pem >/dev/null 2>&1
  openssl req -x509 -newkey rsa:2048 -nodes -days 2 -subj /CN=RootB \
    -keyout b.key -out b.pem >/dev/null 2>&1
  openssl req -new -newkey rsa:2048 -nodes -subj /CN=order \
    -keyout order.key -out order.csr >/dev/null 2>&1
  printf 'subjectAltName=URI:spiffe://cluster.local/ns/shop/sa/order\nextendedKeyUsage=clientAuth,serverAuth\n' > ext.cnf
  openssl x509 -req -in order.csr -CA a.pem -CAkey a.key -CAcreateserial \
    -days 1 -extfile ext.cnf -out order.pem >/dev/null 2>&1
  openssl verify -CAfile a.pem order.pem
  openssl verify -CAfile b.pem order.pem || echo 'expected: untrusted issuer'
  cat a.pem b.pem > bundle.pem
  openssl verify -CAfile bundle.pem order.pem
  openssl x509 -in order.pem -noout -ext subjectAltName
)
rm -rf "$d"
~~~

A -> OK、B -> verify error、A+B -> OK；输出 URI SAN 为 order。即使链校验通过也仍需按应用/网格期望的身份匹配，此处 openssl verify 默认不校验 SPIFFE URI 授权。使用另一个账户叶证书并由 A 签发，一样能通过链校验，但不应自动通过 order 的授权。


### 3.2 加密不代表有权访问

零信任（Zero Trust）的核心是不能因“在内网”就默认可信。它要求明确身份、最小授权和持续维护信任条件，并非每个数据包都重新访问控制平面。

授权策略应先描述谁能对哪个服务执行哪些操作。例如允许 order 服务调用 inventory 的预留库存接口，不意味着允许它执行库存管理员接口。服务端代理执行服务级/操作级规则；应用仍需验证最终用户身份、资源归属和业务条件。被允许调用退款服务的订单服务，也可能携带一个无权退款的用户请求。

不能信任任意 HTTP 头声称的调用者身份。若网关向应用传递认证结果，必须删除外部伪造字段，保护网关到应用的通路，并明确应用接受哪种签名或受信身份。JWT 验签还需验证签发者、受众、有效期等条件；有合法 Token 也不自动拥有所有对象权限。

### 3.3 NetworkPolicy 与默认拒绝

NetworkPolicy 控制哪些网络主体可以建立通信，身份授权控制受信服务能执行什么操作，业务授权控制某个用户能访问哪个对象。三层互补。例如网络层只允许 order 到 inventory 的端口，网格限制 order 身份只能预留库存，应用确认请求对应的订单合法。

默认拒绝是先不授予访问，再显式开放必要路径。上线不能只验证合法流量成功，还应验证未知身份、明文连接、错误方法和直接绕过代理的路径被拒绝。产品默认行为不能凭直觉猜测；在 Istio 中是否存在匹配的授权策略会影响允许语义，需验证策略实际选择了哪些工作负载。

迁移期同时接收明文与 mTLS 的宽容模式可以减少切换中断，却不能作为“已强制加密”的证据。先盘点未入网客户端、探针和批任务，逐步迁移并观测，然后强制受保护路径；保留例外应有责任人、期限及独立限制。紧急回滚也不能随意把严格认证改成全网允许。

## 四、流量治理：一致策略不等于业务正确性

### 4.1 分流与金丝雀

Traffic Split 按规则或权重把流量分配给版本，用于金丝雀（Canary）发布。需要确保目标版本标签与实例集合一致，否则 5% 权重可能指向零个健康实例。小流量下实际比例会波动，连接复用、长连接与会话亲和也影响观察，不能期待每连续 100 次请求恰好 5 次进入新版本。

虚构场景中，先将内部测试用户路由到 inventory-v2，验证兼容，再逐步扩大普通流量。按版本比较用户错误率、延迟、资源消耗和业务结果，触发阈值即停止扩量。回滚路由只会影响后续匹配流量，不会撤销已提交数据库变更或已经发出的消息；数据库和事件格式必须支持版本共存。

流量镜像（Mirroring）复制请求供旁路观察时，目标可能仍执行真实副作用。写操作应使用隔离环境、禁用实际外部动作或设计安全回放，不能因为“响应不返回用户”就认为不会重复扣款。

### 4.2 超时与重试预算

超时（Timeout）约束等待，重试（Retry）尝试恢复瞬时失败，熔断或异常实例剔除减少持续向坏目标发送流量。三者不相互替代。代理请求超时后，目标业务可能仍继续执行；返回超时不证明事务回滚。

假设入口总预算 1 秒，应用计划调用一次依赖，最多两次尝试，每次上限 300ms，加一次 50ms 退避，理论等待可达 650ms，还要为排队、序列化和其他步骤留空间。若应用、Mesh 和入口各最多尝试 3 次，最坏可能放大为 27 次后端尝试，而非 9 次；具体是否发生还受总截止时间与失败位置限制。

重试策略需写明责任层、可重试错误、最大尝试数、单次超时、总截止时间、退避抖动和重试预算。不要假定所有 Mesh 默认启用相同重试。读取也可能昂贵，写入更需幂等键与持久化去重；仅凭 HTTP 方法或连接重置不能判定业务是否已提交。

重试预算可以限制重试量相对原始请求的比例，避免故障时无限增加负载。应用知道业务幂等与剩余截止时间，通常应持有业务重试决策；代理只负责明确允许的传输层恢复。配置时验证有效策略，而非只看声明文件。

### 4.3 统一遥测的边界

语言无关代理可提供请求量、状态码、耗时、连接和握手指标，使服务间比较更一致，但不知道 HTTP 200 内的业务失败，也看不到应用内部锁等待的具体原因。代理 Trace 仍需应用正确传播上下文；没有入站到出站的关联，不能凭空恢复完整调用链。

排障要区分应用日志、源代理、目标代理和控制平面事件。代理返回 503 可能是无健康上游、连接拒绝、TLS 失败或资源过载，不能直接归因应用崩溃。请求 ID、时间、服务版本和代理配置版本应可关联，敏感请求头和正文默认不记录。

## 五、Sidecar 生命周期与失败语义

### 5.1 启动、就绪与探针

启动顺序的目标不是“两个容器都在 Running”，而是应用第一次出站调用及首次入站请求都经过已可用的代理。Readiness（就绪）控制是否接收服务流量，Startup Probe 给慢启动时间，Liveness（存活）用于识别需要重启的状态。代理配置未同步或证书未就绪时，即使进程存在也不能代表可转发。

Kubernetes 原生 Sidecar 使用可重启的 init container 机制，与普通并列 containers 的辅助容器不同；该特性在 Kubernetes 1.33 标为稳定。在这种机制下，启动探针成功（若定义）后才继续后续初始化；就绪探针参与 Pod 就绪判断。终止时主应用先停止，再按声明逆序停止这些 Sidecar；原生 Sidecar 不阻止 Job 在主任务结束后完成。宽限期耗尽仍可能强杀，因此不能取代业务恢复。原生生命周期能力也不自动证明所用 Mesh 发行版已经按该机制部署，应检查生成的 Pod 定义。探针经过重定向时可能需要适配或重写，不能把“绕过认证的健康检查端口”暴露成业务旁路。

应用启动阶段的数据库迁移、注册和配置拉取也需要网络。若它们在代理就绪前执行，可能启动失败；若代理又等待应用条件，会形成循环依赖。验收时应从冷启动测试完整依赖，不只测已有连接的稳态请求。

### 5.2 停机、Job 与长连接

安全停机应先停止接收新工作，等待服务发现变化和连接排空，让应用处理完已有请求及必要的出站操作，最后结束代理。终止宽限期需覆盖这些步骤，固定睡眠只能缓解部分竞态，不能证明所有客户端都已停止发送。

长连接、gRPC 流和消息消费者可能超过普通 HTTP 请求时间。需要停止拉新消息、完成或取消当前处理并提交必要确认，不能为了快速结束代理而制造消息重投和重复副作用。强杀时仍可能失败，业务需要幂等与恢复机制。

普通常驻辅助容器可能使 Job 在主任务完成后仍不结束；原生 Sidecar 有不同的 Job 完成及关闭语义。应测试 Job 成功、主容器失败、代理失败和超时取消四条路径，不能把 Web 服务的部署模板直接复用到批处理。

### 5.3 故障域与降级边界

控制平面故障时，已有代理能否继续服务取决于缓存配置、证书有效期和组件行为；新 Pod 可能不能正常进入网格。恢复前不能只看老实例健康，还要测试扩容、重启和续期。数据平面故障则可能直接断流，节点共享代理还可能同时影响多个工作负载。

安全策略一般不应在故障时自动放行未知流量，但拒绝优先会牺牲可用性，需预先设计受控例外或业务降级。例如可暂停非关键报表请求，不能为恢复报表而关闭支付域认证。配置回滚、证书回滚和绕过网格是不同操作，风险应分别评估。

## 六、工程采用与排障方法

### 6.1 先证明收益能覆盖成本

采用条件是多服务/多语言治理确有痛点，有明确身份和流量需求，并有团队承担 CA、控制平面、代理升级、策略审查和全天候故障响应。若只有少量同语言服务且 SDK 已满足需求，优先完善库、入口治理和网络隔离可能更合适。

总成本包括每实例 CPU/内存、额外转发与加密、遥测出口、配置分发、升级和人员认知负担。没有固定的“每跳增加多少毫秒”可通用套用。比较同负载下的吞吐、P50/P99、错误率、资源消耗，以及握手频率、连接复用、报文大小和开启的过滤器；保留无网格基线。避免只测空请求平均延迟，忽略突发与尾延迟。

试点选一条非关键但真实的调用路径，先观测再限制，随后验证身份拒绝、路由回滚、代理故障、控制面断连和轮换。使用 SLO（服务水平目标）评价用户结果，如端到端成功率和延迟，而不是只用“策略数量”证明收益。满足退出条件后才扩展，保留可审核的配置与恢复步骤。

### 6.2 排障顺序与具体判断

虚构事故：发布后 order 调 inventory 全部失败，应用日志只有连接错误。先确认影响是单版本、单区域还是所有调用，再检查 DNS、端点和端口；然后核对源/目标代理就绪、实际配置与证书，最后核对身份授权和应用响应。

| 证据 | 下一步判断 | 避免的误操作 |
|---|---|---|
| 无可用目标端点 | 检查就绪、标签和版本子集 | 直接调大重试只放大失败 |
| TLS 握手失败 | 核对信任根、身份、到期时间、时钟及客户端模式 | 为恢复连接全局关闭校验 |
| 身份匹配但拒绝操作 | 检查策略作用范围、方法和路径解析 | 用允许全部替代具体规则 |
| 代理 CPU 节流且尾延迟升高 | 对比负载、过滤器、资源限额和连接数 | 只扩应用不扩代理预算 |
| 仅新 Pod 失败 | 检查注入、配置同步和证书签发 | 用老 Pod 成功证明控制面正常 |

每个假设都需要反证：绕过代理的实验只能在隔离环境受控进行，不宜作为生产安全修复。恢复后确认业务 SLI、重试量和被拒绝流量，而非只看到单次请求成功。

### 6.3 配置、升级与责任划分

策略是代码：提交审查、静态分析、目标选择验证、小范围发布和回滚缺一不可。声明成功写入 API 不等于所有代理已接受；需要观察分发状态和实际配置。多对象更新也不应默认具有跨代理原子性，迁移期间需容忍新旧策略共存。

平台团队拥有网格运行与默认边界，服务团队拥有业务幂等、用户授权和接口 SLO，安全团队审查信任根与例外。升级控制平面和代理应参考兼容矩阵，采用小批次验证，避免把所有应用与代理同时升级而失去归因能力。回滚旧代理前还要确认新配置格式和证书链可兼容。

## 七、面试完整回答与深入追问

### 7.1 “Mesh 是否能实现零信任？”

参考回答：“Mesh 可以提供工作负载身份、mTLS 和代理授权，使服务访问不依赖内网 IP 信任。但我仍要验证未捕获路径、身份签发和策略默认行为，并用网络隔离减少绕过。用户是否能访问某笔订单仍由应用依据用户和资源归属判断。零信任是体系和运营方式，不是安装成功的产品状态。”

追问“证书有效是否就允许调用？”回答：“证书只证明主体及信任链，授权还要检查该主体是否可执行对应操作。认证成功与权限允许必须分别验证；共享身份过粗也会破坏最小权限。”

### 7.2 “为什么用了 Mesh 还发生重复扣款？”

参考回答：“代理超时不代表服务没有提交事务；应用和代理重试叠加，可能让同一请求重复到达。网格不知道扣款的业务唯一性。我会统一重试责任和总预算，写操作使用持久化幂等键、唯一约束或状态转换保证重复请求返回一致结果，必要时提供按业务键查询结果的接口。”

追问“禁用重试能解决吗？”回答：“能减少重复尝试，但客户端仍可能因响应丢失再次请求，所以业务幂等仍必需。禁用重试还可能降低瞬时故障恢复能力，应按操作语义选择。”

### 7.3 “Sidecar 与 Ambient 怎么选？”

参考回答：“先列出身份加密、七层路由、扩展和跨集群需求，再核对版本支持。Sidecar 带来逐 Pod 成本与生命周期耦合；节点基础代理加按需七层代理可以改变资源和升级方式，但要承担共享故障域和路径差异。我会用真实流量及故障演练测量 SLO 和总成本，不凭产品宣传给性能结论。”

追问“控制面挂了会不会立即全站断？”回答：“不一定，缓存配置可能让已有数据面继续运行，但发现更新、扩容和证书续期会受影响；持续时间越长风险越大。我会分别测试已有连接、新连接、新 Pod 与证书到期路径。”

### 7.4 “如何安全上线服务授权？”

参考回答：“先盘点调用关系与身份，区分网络、工作负载和用户授权。用观测模式或隔离环境确认策略目标，验证合法调用与非法调用，再分批启用严格认证和最小允许规则，保留有期限的例外。发布后看拒绝量、用户 SLO 和配置分发，回滚到已知安全策略。”

追问“紧急情况能否允许全部？”回答：“需要明确影响和授权的应急流程，不能把全局开放当作常规回滚。优先撤销本次错误变更、缩小策略范围或暂停非关键功能，恢复后复核例外与审计。”

## 八、扫雷自测与答案

1. **应用与 Mesh 各允许最多三次尝试，单次调用最多几次后端请求？**  
   在每次应用尝试都触发代理三次且时间预算允许的最坏情况下是九次。若入口还有三次可达二十七次。必须说明“次数”包含首次请求，避免把三次重试误算为三次尝试。

2. **mTLS 正常，用户却读到别人的订单，网格哪里失效？**  
   不一定是网格失效。工作负载身份认证不等于最终用户对象级授权。应用必须验证用户、租户和订单归属；检查网关身份传递和应用权限逻辑。

3. **启动时代理容器 Running 就可以做数据库迁移吗？**  
   不能。还需配置、证书及转发可用，且迁移容器的路径确实被支持。应验证就绪条件及启动依赖，避免应用与代理相互等待。

4. **回滚金丝雀权重是否能撤回写入？**  
   不能。路由控制后续流量，不回滚业务事务或消息。版本共存、数据迁移兼容和补偿流程必须独立设计。

5. **节点模式不放 Sidecar，是否没有代理故障？**  
   不是。故障被移到节点代理和可选七层代理，可能影响多个工作负载。要按共享组件容量与故障半径做隔离和演练。

6. **控制面失联时老实例正常，能否放心扩容？**  
   不能。新实例可能需要身份签发、配置和发现信息。已有缓存的成功不证明新工作负载可用，应监测并演练扩容与续期。

7. **代理能看到所有业务错误吗？**  
   不能。HTTP 200 中的业务失败、异步处理失败或应用内部问题需要业务指标和插桩。代理遥测覆盖通信边界，不能替代业务可观测性。

8. **Job 主容器退出后代理仍运行，应直接套用 Web 服务停机脚本吗？**  
   不应。先识别普通辅助容器还是原生 Sidecar，再验证该版本的完成和终止语义，并覆盖失败取消及长连接排空。粗暴停止代理可能截断最终出站确认。

## 九、速记

- 数据面处理请求，控制面管理策略；失联、失效与证书到期不是同一故障。
- mTLS 认证身份并保护传输；服务授权和最终用户授权仍要分别执行。
- Sidecar 隔离与逐 Pod 成本并存；节点共享降低某些耦合，也扩大某些故障域。
- 七层能力需要看见协议；透明捕获和全量覆盖必须用实际路径验证。
- 重试次数相乘，超时不等于回滚；幂等由业务状态保证。
- 版本分流不能撤销副作用；镜像写流量也可能执行真实操作。
- 生命周期检查冷启动、就绪、排空、Job、长连接和轮换。
- 采用网格要有明确收益、运营团队、性能基线、安全负例与退出路径。

## 十、一手来源与验证范围

以下资料用于核验，不替代正文。核验日期为 2026-12-12；部署前应对照锁定产品版本，不能把动态 latest 页面当永久兼容承诺。

- [Istio Security](https://istio.io/latest/docs/concepts/security/)：当日文档显示 v1.32，用于工作负载身份、证书管理、认证与授权机制。
- [Istio 数据平面模式](https://istio.io/latest/docs/overview/dataplane-modes/)：用于 Sidecar、Ambient 及四层/七层能力区分。本文没有采用页面性能数值作为本系统开销结论。
- [Kubernetes Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)：原生 Sidecar 的声明、启动、终止和 Job 行为；稳定性边界为 Kubernetes 1.33，具体 Mesh 集成另行确认。

本文实施步骤与故障场景为工程推理；未实际部署集群、运行故障注入或性能测试。
