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

下面是上述 Service 的最小配置；ServiceAccount 和 workload Pod 模板须已存在于 shop，分别设置 spec.serviceAccountName 和上述 app/version 标签。这里显式命名 port 为 http，帮助协议识别。它不是完整应用部署清单。

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: inventory
  namespace: shop
spec:
  selector:
    app: inventory
  ports:
  - name: http
    port: 80
    targetPort: 8080
    protocol: TCP
~~~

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

## 三、零信任的三道关：连接认证、服务授权、用户业务授权

零信任（Zero Trust）拒绝以“在内网”作为身份可信的充分条件。连接认证证明 peer，授权判断此主体能否执行操作；授权不要求每个包都去问控制面。以下以 Sidecar 路径和第 1 节 shop 环境为准，默认端口 HTTP，所有 Pod 已注入、策略生效，例外单独说明。

### 3.1 PeerAuthentication 与 DestinationRule 是两个方向

PeerAuthentication 配置接收端接受哪种连接，DestinationRule 的 trafficPolicy.tls 配置调用端使用哪种 TLS。Istio Auto mTLS 在未显式覆盖 outbound TLS 的场景根据目标能力自动选择；不能将入站 STRICT 理解为替未入网客户端安装证书。

~~~yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: inventory-strict
  namespace: shop
spec:
  selector:
    matchLabels:
      app: inventory
  mtls:
    mode: STRICT
~~~

| 客户端 outbound | 目标 inbound | 本次新连接（假设可信证书、匹配端口） |
|---|---|---|
| ISTIO_MUTUAL | STRICT | mTLS 成功；随后再授权 |
| DISABLE（明文） | STRICT | 传输失败，应用不会收到 HTTP 请求 |
| 明文 | PERMISSIVE | 连接成功，peer principal 为空；权限规则仍可拒绝 |
| ISTIO_MUTUAL | PERMISSIVE | mTLS 成功，带 peer principal |
| ISTIO_MUTUAL | DISABLE | 不匹配；不应期待成功 |
| 无 sidecar 的普通 HTTP 客户端 | STRICT | 不能凭 DNS 名自动 mTLS，除非本身按兼容协议提供有效凭据 |

STRICT、PERMISSIVE、DISABLE、UNSET（继承上级）是 Istio PeerAuthentication 模式。常见效力优先级是 workload > namespace > mesh（root namespace，通常 istio-system）；重叠同级规则有产品特定选择语义，不要将多个同层规则当作编排优先级。portLevelMtls 需要 workload selector，其端口填 workload 8080 而非 Service 80。仅改 Service port 为 80 不会改变目标监听端口。迁移期例外应只允许确定的端口/来源，独立限制，不通过全网 DISABLE 修复局部失败。

DestinationRule tls.mode 常见 DISABLE、SIMPLE（单向 TLS）、MUTUAL（显式客户端证书配置）、ISTIO_MUTUAL（使用 Istio 自动签发的凭据）。对外部 HTTPS SIMPLE 属 TLS origination，不等于双方 workload mTLS；显式 DestinationRule 覆盖 Auto mTLS 可能造成一侧发明文、另一侧要求 mTLS。检查 cluster transport socket 与 endpoint metadata，不仅检查 CRD 文本。

### 3.2 AuthorizationPolicy 的求值，如何做真正的默认拒绝

目标是 order 可读库存及预留，report 只读库存，其他服务不得调用；任何来自 report 的 POST 都明确拒绝。库存管理接口 /admin/recount 不对二者开放。采用以下配置（同一组，先在隔离环境验证）；本例允许不用最终用户 Token 的内部库存读取，用户写入权限另见 3.4。

~~~yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: inventory-allow
  namespace: shop
spec:
  selector:
    matchLabels:
      app: inventory
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/shop/sa/order"]
    to:
    - operation:
        methods: ["GET"]
        paths: ["/stock/*"]
        ports: ["8080"]
    - operation:
        methods: ["POST"]
        paths: ["/reservations"]
        ports: ["8080"]
  - from:
    - source:
        principals: ["cluster.local/ns/shop/sa/report"]
    to:
    - operation:
        methods: ["GET"]
        paths: ["/stock/*"]
        ports: ["8080"]
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: inventory-deny-report-post
  namespace: shop
spec:
  selector:
    matchLabels:
      app: inventory
  action: DENY
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/shop/sa/report"]
    to:
    - operation:
        methods: ["POST"]
        ports: ["8080"]
~~~

Istio 求值并非文件从上往下遇到第一条就退出。仅对被 selector/namespace 或 targetRefs 选中的目标工作负载：

1. CUSTOM（外部授权扩展）若匹配且返回拒绝，则拒绝；外部授权故障的行为依扩展配置，需定义 fail-closed 等条件。
2. 匹配任意 DENY -> 拒绝，ALLOW 不能覆盖。
3. 没有适用的 ALLOW 策略 -> 允许（若前两步未拒绝）。
4. 有至少一条适用 ALLOW 策略 -> 任意规则匹配就允许，否则拒绝。
5. AUDIT 只做审计标记，不改变允许结果；为实际产生审计还需支持插件和配置。

规则中 from 列表是 OR，to 列表是 OR，from/to/when 三部分相交；一个 source 内列出的字段需同时满足，一个 operation 内方法、路径、端口需同时满足。多个 policy 的 ALLOW 并集不是交集。没有 rules 的 ALLOW 一条都不匹配（可作为 default deny）；rules: [{}] 则任何请求匹配，含义正好相反。空 selector 作用于整个 namespace（root namespace 有更大范围）；错把 app=inventory 写为 app=inventroy 将策略选不到目标，若无其他 ALLOW，反而可能开放。检查实际 Pod labels 和 envoy 生成的 authz 配置。

| 输入请求 | peer principal 已验证 | 规则命中 | 结果 |
|---|---|---|---|
| O1 GET /stock/A | order | allow order GET | 交应用处理，可返回 200 或业务错误 |
| O1 POST /reservations | order | allow order POST | 交应用进一步校验用户/业务条件 |
| O1 GET /admin/recount | order | 不匹配任何 ALLOW | HTTP 403（目标代理） |
| R1 GET /stock/A | report | allow report GET | 交应用 |
| R1 POST /reservations | report | DENY | 403，即使另一个策略后来允许 report POST |
| 另一合法证书主体 billing GET /stock/A | billing | 无 ALLOW | 403；证书认证成功不等于请求有权 |
| 明文未入网 GET /stock/A | 无 | STRICT 在前面失败 | 不到授权规则 |

若为 HTTP 可解析流量，403 适用于代理授权拒绝（也可能是业务应用自身的 403，需要日志区分）；传输失败/纯 TCP 不保证 HTTP 状态码。改变协议为 TCP 时 methods/paths 等 HTTP 字段不可用，ALLOW 使用这些字段的规则不匹配；DENY 会把缺失 HTTP 属性视为匹配，所以 report 在该 8080 TCP 端口可能连 GET 对应的连接也被拒绝。这是配置必须限定 port 和正确声明协议的原因。不是为修复故障改成 ALLOW all。

路径规范化也有边界：例如 /stock/../admin/recount、重复斜杠、百分号编码在不同代理/后端解析下可能不同；不依赖字符串前缀自己实现全部安全策略。核对产品 normalization 配置和应用框架对编码路径的行为；涉及敏感接口让应用再次校验权限，拒绝不需要的异常路径并添加负例。

### 3.3 NetworkPolicy：TCP 连通不等于身份

网络层控制哪些 Pod/namespace/IP 可以连接到目标端口，无需知道 HTTP。需要支持 NetworkPolicy 的 CNI；仅创建资源不代表插件实现了规则。默认 Pod 在某方向未被策略隔离则该方向允许；存在适用策略后，允许集合取所有这些策略的并集，源 egress 与目标 ingress 必须都允许，响应流量通常隐含允许。Kubernetes 特殊节点流量、NAT/Service 转换、hostNetwork、现存连接对策略变化的处理依规范/插件边界。以下是普通同 namespace Pod 直连逻辑（需确认 Istio+CNI 组合捕获、实际端口规则；探针、DNS、istiod egress 等额外路径需另外设计）。

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: inventory-ingress
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app: inventory
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: order
    - podSelector:
        matchLabels:
          app: report
    ports:
    - protocol: TCP
      port: 8080
~~~

假设无其他相关 NetworkPolicy，且插件以 workload 端口 8080 执行。R1 的 TCP 可以建立，但 POST 后由网格拒绝；billing 的 TCP 被网络拒绝，即使身份有效；O1 的 egress 若后来被 default-deny 且未增加 inventory 例外，双方无法建立连接。Kubernetes 策略的 ingress.from 里多个 peer 块是 OR；同一 peer 块同时 namespaceSelector 和 podSelector 表示 AND。比如仅允许 shop namespace 之外标 project=frontend 且 app=gateway 的 Pod，必须把两个 selector 放同一项，拆成两个 item 会扩大权限。添加 ingress: [] 也不会覆盖另一个放行策略，NetworkPolicy 没有 Istio 那样的 DENY 优先语义。

注意网格捕获对安全很关键：对 sidecar 之外的业务监听端口、未注入 Pod、直连 Pod IP、外部出口、同节点流量都应做负例。Istio Sidecar 资源、ServiceEntry、outboundTrafficPolicy REGISTRY_ONLY 有助于管理服务可见性/路由，但不能独立成为防绕过的出站安全边界；必要时 CNI/防火墙强制全部指定出口/egress gateway。网络策略也不是“拦住所有已被攻陷的特权进程”。资源权限要限制创建特权 Pod、修改捕获和 ServiceAccount 的能力。环境边界详见后续 Kubernetes 网络章节，不在此展开各种 CNI 实现。

### 3.4 用户 JWT 和 workload principal 必须分开

设 Alice 是 tenant-A 的用户，持有 issuer=https://id.example.invalid 签发、aud=inventory-api、sub=alice、exp 未到期的 access token；order 服务收到用户请求后携带 Token 调 inventory POST /reservations。mTLS 的 source.principal 仍是 order，不是 Alice；JWT 的 request.auth.principal 是 issuer/sub 组合。Token 是请求凭据，不是 TLS 证书。RequestAuthentication 验证签名/JWKS（发行者公钥集合）、配置的 issuer/audience、有效时间等；配置了验证规则也不会自动要求每个请求必须有 Token，缺失凭据可通过认证层但无用户 principal。

下面是**替换**前述 order POST 允许规则的策略设计片段：先启用 RequestAuthentication，再修改原 ALLOW，不能仅新增一个 ALLOW 就试图使已有宽权限更严格。示例域名不可解析，需替换隔离环境发行者和公钥发现地址；不是可直接部署的生产配置。

~~~yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: inventory-user-jwt
  namespace: shop
spec:
  selector:
    matchLabels:
      app: inventory
  jwtRules:
  - issuer: https://id.example.invalid
    audiences: ["inventory-api"]
    jwksUri: https://id.example.invalid/.well-known/jwks.json
    forwardOriginalToken: true
---
# 这是 inventory-allow 的替换版本，保留两个读规则
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: inventory-allow
  namespace: shop
spec:
  selector:
    matchLabels:
      app: inventory
  action: ALLOW
  rules:
  - from:
    - source:
        principals:
        - cluster.local/ns/shop/sa/order
        - cluster.local/ns/shop/sa/report
    to:
    - operation:
        methods: ["GET"]
        paths: ["/stock/*"]
        ports: ["8080"]
  - from:
    - source:
        principals: ["cluster.local/ns/shop/sa/order"]
        requestPrincipals: ["https://id.example.invalid/*"]
    to:
    - operation:
        methods: ["POST"]
        paths: ["/reservations"]
        ports: ["8080"]
~~~

forwardOriginalToken 让下游应用可直接对原始 Token 做独立验证；若只依赖代理传递的可信 claim，必须删除外部伪造同名头并限制应用入口只来自受信代理，不能直接使用 X-User: alice 作认证。实际 Token 选择/Token Exchange 与 OAuth2/OIDC 的细节见 Java Spring-Security 专章。

| 输入 | Proxy 结果 | 应用结果 |
|---|---|---|
| order + 合法 Alice token + Alice 自己的订单 | 通过 mTLS、JWT、两主体 ALLOW | 业务验证 tenant、订单所有权、库存条件后才提交 |
| order + 合法 Alice token + tenant-B 订单 | Proxy 同样通过 | 应用拒绝，不能由 mesh 推出 DB 行归属 |
| order + 无 token POST | 无 request principal，ALLOW 不匹配 | 代理 403 |
| order + 错 aud、过期或无效签名 token | 请求认证拒绝（典型 HTTP 401） | 不到应用 |
| report + 合法 Alice token POST | DENY；用户凭据不能提升 workload 权限 | 不到应用 |

若业务服务调用不代表用户（后台补货），另设计独立主体、接口及精确规则，不在现有用户接口上无限制省略 Token。用户在 TLS 之前已经由 Gateway 验证也不能意味着下游自动拥有用户上下文；传输 canary 头或 X-User 不能用作未经验证的权限依据。

### 3.5 从 PERMISSIVE 到 STRICT 的迁移操作和验收

初始 inventory 1000 请求/分钟，900 来自已入网 order/report，100 来自旧批任务无 sidecar。若直接 STRICT，这 100 次在无兼容身份情况下不能建立连接；仅网格请求可用率看起来仍高。迁移顺序：

- 先清点实际调用者（源/目标 principal、明文比率、DNS、探针、Job、长连接、直接 Pod IP）。将批任务迁入、为其单独签发受控身份，仅开所需操作；不要赋予 order 的身份。
- PERMISSIVE 期间分别测两类流量，看明文是否仍可进入。关于 dry-run（Istio 的试验性授权策略模式）、AUDIT 与实际拦截的区别需以版本支持为准；统计不等于执行拒绝。
- 选 inventory 的一组实例/隔离环境先严格认证和明确 ALLOW。测试正确/错误证书、请求有/无 Token、正确/错误 method、网络源 egress 与直接 Pod IP，观察拒绝计数和用户 SLI。
- 所有必要客户端迁完且轮换/冷启动可行，再扩 STRICT，移除迁移例外；保留经过审查的上一个安全策略版本。回滚最新错误策略而非全网允许；发现不受保护路径即作为安全问题隔离。

在具有 curl 的隔离实验 Pod（假设名 order-1、report-1、legacy-1，app 容器中的 curl 可用）可以从真实来源发请求，而不是从 operator laptop 转发来伪造测试身份。以下 POST 测试使用隔离库存/模拟数据，并假设第 3.2 节原始规则已下发；若启用了第 3.4 节替换规则，合法 POST 需要测试 Token。

~~~sh
kubectl exec -n shop order-1 -c app -- curl -sS -m 3 -i http://inventory/stock/A
kubectl exec -n shop order-1 -c app -- curl -sS -m 3 -i http://inventory/admin/recount
kubectl exec -n shop report-1 -c app -- curl -sS -m 3 -i -X POST http://inventory/reservations
kubectl exec -n shop legacy-1 -c app -- curl -sS -m 3 -i http://inventory/stock/A
~~~

前者应到应用，接着两项在有效 mTLS 与网络连通的前提下被网格 403，legacy（未网格化）应被网络或 STRICT 拒绝，不能到应用；用目标日志判定阻断层。在单独验证 STRICT 时可让受控测试客户端具备网络连通条件，以避免先被 NetworkPolicy 拦住而错误认为证书强制验证成功。对所有测试记录源身份、目标、请求/响应、实际 route/日志，检查直接 Pod IP 的实际捕获与规则，而非假定同域路径相同。以上命令未执行。

此处三层规则彼此独立；从外向内的必要条件可抽象成 network_allowed AND transport_authenticated AND workload_allowed AND business_allowed。下列 Python 小模型检验授权并集、DENY、默认语义，不模拟 Envoy 或 CNI：

~~~python
def allow(matching_allows, any_allow_policy, matching_denies, custom_deny=False):
    if custom_deny or any(matching_denies):
        return False
    return not any_allow_policy or any(matching_allows)

assert allow([], False, [])                        # 没有适用 ALLOW -> 放行
assert not allow([], True, [])                     # 存在空 ALLOW -> 拒绝
assert allow([False, True], True, [False])         # ALLOW 并集
assert not allow([True], True, [True])             # DENY 优先
assert not allow([True], True, [], custom_deny=True)
network_src, network_dst = False, True
assert not (network_src and network_dst and allow([True], True, []))
print("authz model: OK")
~~~

## 四、流量治理：路由、重试、连接容量与遥测

### 4.1 金丝雀的正确对象：Route、Subset、Endpoint 三者缺一不可

Service 仍叫 inventory，包含三个 Pod；VirtualService 决定 HTTP 请求进哪个版本的 cluster，DestinationRule 定义 subset 的 label 过滤与路由后连接行为。只有 Deployment 标签还不足以改变路由，只有 VirtualService subset 无实际 endpoint 也不行。先为 v2 准备可接流量副本，兼容 DB schema/API，对端 route 全部可用后再加权。

以下是 inventory 的一组完整示例 CRD（不含 Deployment/Service，前置见 1.1；与第 3 节 STRICT 配套，业务调用无特殊 header，测试 header 只由可信测试入口设置，不能作为授权）。用 GET /stock/ 为读流量启用有限 retry；其他（含写入）不自动 retry。

~~~yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: inventory
  namespace: shop
spec:
  host: inventory.shop.svc.cluster.local
  trafficPolicy:
    tls:
      mode: ISTIO_MUTUAL
    loadBalancer:
      simple: ROUND_ROBIN
    connectionPool:
      tcp:
        maxConnections: 50
      http:
        http1MaxPendingRequests: 20
        http2MaxRequests: 100
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 5s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
      minHealthPercent: 0
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: inventory
  namespace: shop
spec:
  hosts:
  - inventory.shop.svc.cluster.local
  http:
  - name: internal-probe-v2
    match:
    - method:
        exact: GET
      uri:
        prefix: /stock/
      headers:
        x-canary:
          exact: trusted-test
    route:
    - destination:
        host: inventory.shop.svc.cluster.local
        subset: v2
        port:
          number: 80
    timeout: 700ms
    retries:
      attempts: 0
  - name: read-canary
    match:
    - method:
        exact: GET
      uri:
        prefix: /stock/
    route:
    - destination:
        host: inventory.shop.svc.cluster.local
        subset: v1
        port:
          number: 80
      weight: 95
    - destination:
        host: inventory.shop.svc.cluster.local
        subset: v2
        port:
          number: 80
      weight: 5
    timeout: 700ms
    retries:
      attempts: 1
      perTryTimeout: 260ms
      backoff: 50ms
      retryOn: "connect-failure,refused-stream,503"
  - name: other
    route:
    - destination:
        host: inventory.shop.svc.cluster.local
        subset: v1
        port:
          number: 80
    timeout: 700ms
    retries:
      attempts: 0
~~~

解释：HTTP 路由按声明顺序匹配，测试请求命中第一条则不继续；普通 GET /stock/A 命中第二条；POST /reservations 走最后一条 v1。这里的 port.number 是 Service port=80，与 PeerAuthentication 等目标 workload port=8080 不同。负载均衡先根据路由选择 subset，再在 subset 的健康端点间选；不会先把三 Pod 平均分再调整权重。

假设所有端点健康、读流量 1000/s（无测试请求、忽略重试与流量变化），期望 v1 950/s，I1/I2 若均匀各约 475/s；v2 I3 50/s。扩 v2 至 2 副本，权重仍 5%，期望约 25/s 每副本。若删除 v2 唯一可用实例而权重仍 5%，命中该 cluster 的请求可能无健康 upstream 返回 503；不应依赖网格自动把缺失版本权重重分到 v1。恢复应先修端点或将 v2 权重归零。

权重是统计分布而非严格计数。在独立 per-request 近似下，100 个请求一个 v2 都没有的概率为 0.95**100 ≈ 0.592%，并非不可能。长 TCP、WebSocket、gRPC stream 选定的 upstream 不会每条消息重新选择；对 HTTP 流量一般按请求/stream 路由，连接复用、stickiness、负载、重试都会改变观察与独立抽样假设。自动化监测要分别按版本比较分母、业务结果、P99、错误和容量，不仅看 route 权重是否是 5%。

回滚动作：把 read-canary 的 v2 权重调整为 0 或删除该 destination（内部测试路由也要决定是否关闭），查全部源 proxy 配置、确认新请求分流停止；已有 stream/正在执行请求仍可能到 v2；数据库迁移、已写数据、发布事件不能靠路由回滚。遵循 expand/contract schema 演进和业务补偿。

### 4.2 流量镜像（Mirroring）不是无副作用的流量采样

在隔离的只读 shadow 服务中，给 read-canary 配置类似：

~~~yaml
# VirtualService 的某个 http route 内的片段，不单独 apply
mirror:
  host: inventory-shadow.shop.svc.cluster.local
  port:
    number: 80
mirrorPercentage:
  value: 10
~~~

假设 shadow Service 已存在且接收相同 API 格式，10% 请求旁路复制，主响应不等待 mirror 的业务结果。1000/s 下期望 shadow 100/s，主路径仍约 1000/s；代理、网络和镜像端仍消耗资源。若漏写 mirrorPercentage，单 mirror 字段默认全部复制。镜像 host/authority 可能带 shadow 标识，后端应明确支持。不能将真实 POST 扣款直接镜像给共享数据库：镜像响应不返回用户，副作用照样发生，真实邮件/支付/事件都可能重复。采用只读、脱敏合成流量或隔离数据库并禁用外部动作；需验证 shadow 的认证和容量，镜像不会提供用户可见回滚。

### 4.3 Timeout 和 Retry：次数、deadline、错误位置与写入语义

timeout 限制调用者等待；不保证服务端停止。Istio VirtualService HTTPRetry.attempts 是**额外重试次数**，例如 attempts: 1 最多两次总尝试，attempts: 0 禁用。perTryTimeout 约束每次（初始及重试），route timeout 是整个请求的外层预算；退避带抖动、实际次数受错误类型和预算限制。retryOn: "503" 指上游实际返回 503，并非所有被代理翻译成 503 的故障；connect-failure、refused-stream、reset 等具体条件各自含义需查有效策略。对上面的读 route，不应假设所有 perTryTimeout 都必然满足 retryOn，以下按明确符合重试条件的失败推演。

假设外部请求总 deadline=1000ms，order 在 t=100ms 已完成用户验证，读取 inventory 的路由 timeout=700ms，perTryTimeout=260ms，假设本次实际退避 60ms（配置 backoff 是最小/基础值，不是恒定 50ms）：

| 时间 | 情况 | 剩余 |
|---|---|---|
| t100 | 尝试 A 开始 | route 700ms |
| t300 | A 返回真正上游 503，耗时 200ms | route 500ms |
| t360 | 退避 60ms 后尝试 B | route 440ms |
| t570 | B 成功，耗时 210ms | route 230ms，入口 deadline 剩 430ms |
| t800 | 若等待超过 route 预算 | 路由超时返回，不应无限等 |

改变条件：route timeout=300ms，A 在 t300 失败，t360 才重试，第二次最多剩 t400-t360=40ms（实际可提前放弃），不能再无条件等待 260ms。若应用、mesh、gateway 分别允许最多 3 次**总尝试**，最坏嵌套 3*3*3=27 次后端调用（假设每个上层失败触发全套下层且 deadline 没有限制）。将 Istio attempts 配成 3 则该层是 4 次，不是 3 次。

失败放大推导：假设 1000 原始请求/s，上游有 200/s 首次连接失败；每次重试都成功或至多额外一次，则最多 1200 后端尝试/s（若连不上，某些尝试可能根本未到应用）。若健康容量只有 1100/s，重试本身就造成超载。以 10% 重试预算为教学目标，额外尝试只允许 100/s，不足的 100/s 返回可识别的失败。预算是系统级控制目标，不能把 Istio attempts=1 当作实现此比例；可以用客户端 token bucket 或产品支持的 circuit breaker retry budget，并核验其分母和每代理作用域。Istio 1.32 的 DestinationRule 支持 trafficPolicy.retryBudget（按当前并发而非每秒吞吐）：例如 percent: 20、minRetryConcurrency: 3，活跃加待处理请求 25 个时允许 5 个并发重试；只剩 2 个请求时仍允许最少 3 个。它不能严格实现上面每秒 100 次的全系统限制，而且预算耗尽的请求应按应用契约失败。不要混用 retryBudget 与另一个固定并发 retry 阈值并假设两者简单相加。

POST 的反例：order 带 reservation-id=R51，inventory 在 220ms 成功提交，响应在网络丢失，源在 260ms 超时。如果另一层重试，库存可能再扣一次。禁用 mesh 写重试也无法禁止用户、应用、入口再提交；在业务表使用 idempotency key/唯一约束和事务性写入，重复请求返回已有结果或查询结果，不让连接行为承担 exactly-once 语义。详情见 [幂等键与去重表](../03-分布式数据一致性/05-幂等键、去重表与一致性校验.md) 与 [超时和重试](../04-弹性与稳定性/01-Timeout、Retry、Circuit-Breaker与Bulkhead.md)。

### 4.4 连接池、异常端点剔除与熔断不是一回事

DestinationRule 配置出站 cluster 的连接/并发上限和负载均衡策略：tcp.maxConnections=50 控制到 cluster 的连接限制；http1MaxPendingRequests=20 是 pending 请求上限（名字历史原因也用于其他 HTTP 版本的 pending）；http2MaxRequests=100 是活跃 HTTP 请求上限，适用于 HTTP/1.1 和 HTTP/2 的连接池（名称不是只影响 HTTP/2）；HTTP/2 一条 TCP 可多路复用多个 stream。因此连接数 50 不一定等于请求并发 50。实际阈值作用方式、线程局部连接池及并发竞态依 Envoy 实现，不能当作全局严格 semaphore。

教学边界：单源代理的单 upstream cluster 已有 100 个活跃请求，新增一个请求，假设未完成请求且正受到该请求阈值约束，会溢出/失败而非保证无限排队；若只有两个上行 HTTP/2 连接、每条允许并发 100 stream，配置的请求限制仍可能先触发。对于 10 个源代理各有 cluster，100 并发配置不是整个 inventory 的 100，而可能总达约 1000（不计其他来源、subset/优先级、实际池限制）。跨源公平/全局配额需独立限流或服务端保护。

Outlier Detection 是按代理观察的 endpoint 异常剔除，不是 Kubernetes 把 Pod 杀掉，也不是 resilience4j 那样对逻辑调用打开/半开/关闭的一致状态机。以 v1 的 I1/I2、consecutive5xxErrors=3、maxEjectionPercent=50、baseEjectionTime=30s 为例。假设源 P1 连续观察 I1 三次 5xx（没有中间成功、剔除启用且上限允许），可能将 I1 从其可选池暂时剔除；新的可用请求倾向 I2。P2 也许没观察到失败，仍用 I1。首轮剔除最短约 30s，重复剔除可延长，间隔扫描及配置决定恢复；不能保证精确第 30 秒业务已健康。若 v2 只有一个端点，剔除上限/最小健康量等可能阻止剔除或让路由无健康主机；不能靠异常剔除替代副本数。minHealthPercent 非零可触发健康比例过低时重新允许不健康 host 的行为，需按池大小实验。本例设 0 不启用这一阈值，不代表所有 panic/恢复机制自动消失。

若 I2 只能处理 600/s，而 v1 到达 950/s，剔掉 I1 后 I2 超容量约 350/s；此时不仅看 ejection 次数，还需降低流量或恢复容量。健康探针是服务端就绪/进程检查，outlier 是被动观察，连接池限制保护资源。三者可以共同用，失败位置及返回语义不同。

下面的 Python 教学模型说明上层尝试数、剩余预算及按权重容量，不模拟代理具体调度：

~~~python
from math import isclose

assert 3 * 3 * 3 == 27
start, route_timeout = 100, 700
finish_first, actual_backoff, duration_second = 300, 60, 210
second_start = finish_first + actual_backoff
assert second_start == 360
assert start + route_timeout - second_start == 440
assert 1000 - (second_start + duration_second) == 430
assert start + 300 - second_start == 40
assert isclose(0.95 ** 100, 0.005920529, rel_tol=1e-6)
assert (1000 * 0.95 / 2, 1000 * 0.05) == (475.0, 50.0)
assert 950 - 600 == 350
print("traffic model: OK")
~~~

### 4.5 可观测性：从 503 找到哪个代理/哪段路径

代理边界能记录 request count、duration、HTTP status、TCP reset、上游 cluster/host、身份/mTLS 状态、连接和字节指标；应用不需要每种语言实现完全相同的指标。但它不能识别 HTTP 200 内 businessStatus=FAILED、DB locks 或异步业务截止时间；应用仍要传播 traceparent 等上下文并插桩。源与目标代理都可能记同一请求，Istio 指标 reporter=source/destination 等维度必须控制，不能简单相加当用户请求数。重试可能令 destination 比 source 多，不能机械丢弃差额。不要把用户 token/请求正文写入 access log。

教学日志字段（Envoy 可通过格式配置，以下为假设输出）：

~~~text
time         proxy    path      code flags detail               upstream
12:00:00.01  order    /stock/A  503  UH    no_healthy_upstream  -
12:00:03.02  order    /stock/A  503  UF    upstream_reset...    10.1.3.23:8080
12:00:04.03  inv-v1   /admin    403  -     rbac_access_denied... -
12:00:04.04  inv-v1   /stock/A  200  -     via_upstream         app:8080
~~~

UH（no healthy upstream）、UF（upstream connection failure）、UO（overflow）、UT（upstream request timeout）等是 Envoy response flags 的例子，具体 status 与 detail 文本按版本/协议而变。UF 可能来自 TCP 连接拒绝、TLS 信任链/明文不匹配等；从源日志看到 503 不代表应用返回 503。可结合 RESPONSE_CODE_DETAILS、UPSTREAM_TRANSPORT_FAILURE_REASON、UPSTREAM_HOST、请求 ID、源/目标记录定位。若目标代理没有本次请求、源有 UF，先查传输而非业务代码；若目标应用明确返回 503 并记录 trace ID，则回到服务内部。若两个代理显示 200 而用户业务失败，转查业务指标而不是改 Envoy 配置。前一章 [Metrics、Tracing 与告警](02-Metrics、Tracing、OpenTelemetry与告警设计.md) 详细解释数据模型、采样与 SLO；本章只讲 mesh 观测边界。

## 五、Sidecar 生命周期与故障边界

### 5.1 Pod Running、代理 ready、应用 ready 是不同状态

Kubernetes Pod 里的多个容器共享网络与 Pod 生命周期。Pod Running 表示已绑定节点且容器创建完成、有容器运行/启动/重启等状态，不表示全部能提供服务。三个探针的角色：

| 探针 | 何时检查 | 失败的关键后果 |
|---|---|---|
| startupProbe | 启动后直到成功；同容器其他探针在此之前被门控 | 达失败阈值时重启容器（按重启策略） |
| readinessProbe | 周期检查是否可接收流量 | 容器不 Ready、Pod 不 Ready（其他容器/就绪门也参与）；Service 通常不选不就绪 endpoint；不因它自身失败重启 |
| livenessProbe | 检查运行进程是否陷入不可恢复状态 | 连续失败达到阈值触发重启；不宜把依赖短暂停机作为进程必重启信号 |

普通 Sidecar 是 PodSpec.containers 中与应用并列的长期运行容器。没有天然严格启动顺序。Init Container 一般必须成功退出才启动后续 init/main，原生 Sidecar 则是 initContainers 中指定容器级 restartPolicy: Always 的可重启 init container。Kubernetes 1.33 起该特性 Stable；1.28 首次出现，早期 gating 与稳定版本不同。原生 Sidecar 的 started 状态在进程已运行（无 startupProbe）或 startupProbe 成功时成立；之后 kubelet 才开始下一个 init/main，Sidecar 可独立重启并长时间运行。readinessProbe（若有）会参与 Pod Ready 判断，但不是 init 顺序的同一个门。

示意 YAML（仅讲原生生命周期，非实际 Istio 注入模板；假设容器镜像实现所列接口）：

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: lifecycle-demo
  namespace: shop
spec:
  restartPolicy: Never
  terminationGracePeriodSeconds: 30
  initContainers:
  - name: mesh-proxy
    image: example.invalid/lab/proxy:1
    restartPolicy: Always
    startupProbe:
      httpGet:
        path: /ready
        port: 15021
      periodSeconds: 2
      failureThreshold: 30
    readinessProbe:
      httpGet:
        path: /ready
        port: 15021
      periodSeconds: 2
  containers:
  - name: app
    image: example.invalid/lab/order:1
    ports:
    - containerPort: 8080
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      periodSeconds: 2
    livenessProbe:
      httpGet:
        path: /live
        port: 8080
      periodSeconds: 10
~~~

Pod startupProbe 最多等约 60 秒（探针调度、timeout 使精确时间有差异）；若 /ready 从进程启动后到收到 xDS、证书以及 listener 就绪才返回 200，应用不会仅因代理 process running 而提前运行。假设在 t0 启动代理、t6 得到证书、t8 xDS listener ready，t8/10 探针成功，才开始 app。普通 sidecar 没启动门时可能 app 在 t1 请求数据库失败。反例：若 /ready 只检查进程存活，原生模式也不能保证首次出站可用；若代理 readiness 又依赖尚未启动的应用，会发生启动循环。Istio 的 holdApplicationUntilProxyStarts 配置是产品自己的启动协调选项（检查版本、实际生成 Pod 和具体行为），不等于 kubelet 原生 sidecar 承诺。在原生模式下也应核查 Pod 内部署方式、探针实际响应、init DB migration 的相对顺序。

严格 mTLS 下，kubelet 的 HTTP/TCP 探针不是普通 mesh 应用。HTTP 探针可能缺客户端证书；TCP 探针可能因流量被重定向到代理而得到错误的成功信号。Istio 支持 HTTP/TCP/gRPC 应用探针重写：典型将 kubelet 探针指向 agent 的状态端口、agent 按映射探测应用自身路径。检查 PodSpec 探针端口、路径与 ISTIO_KUBE_APP_PROBERS 等生成配置；不要为探针将业务端口对任意明文来源开放。若 readiness 仅检查代理却不查应用，Pod 会在应用尚不能处理请求时被加入 endpoints。

### 5.2 停机时间预算：readiness 去掉 endpoint 不等于立刻没有流量

设 inventory-v1 Pod I1 的 terminationGracePeriodSeconds=30s，滚动部署删除 I1。控制器/EndpointSlice 标记端点 terminating 与 ready=false（对标准非 terminating 流量通常不再选它；负载均衡行为仍看具体实现），并行地 kubelet 开始 Pod 终止；并非严格先完成所有客户端配置分发再给 SIGTERM。GRPC stream、已有 HTTP/2 keep-alive、滞后的源 EDS 可能仍送活动请求。

假设应用收到停机信号后立即 readiness false 且拒绝新业务（按协议返回可重试的明确失败），仍处理已开始的工作；从演练估计：

| 时间 | 教学状态 |
|---|---|
| t0 | Pod delete，宽限期开始；开始 preStop/停止接收新流量；同时 EndpointSlice 变化 |
| t0–t4 | 最慢源代理新 endpoint 配置生效；旧连接可能仍在 |
| t4–t20 | 应用完成最后已有请求，提交 DB，需一次出站确认，t20 退出 |
| t20–t25 | Sidecar 排空剩余连接/发送最终遥测，退出 |
| t30 | 宽限期上限，仍在运行的容器可能被强制终止 |

stop、drain、业务提交和确认共享同一个 grace period；不是每容器独享 30s。preStop 消耗该预算。如果 preStop 固定等待 15s，应用在收到 SIGTERM 后还需 20s，已经超过 30s，即使代理还有独立 terminationDrainDuration 配置也不能增加 kubelet 的总体上限。具体选择应从测得的 P99 活跃时间和配置传播余量推导，不凭固定 sleep 宣称零中断；设明确最长请求/stream，超时后业务可恢复。Kubernetes 原生 Sidecar 在主容器已停止后按声明逆序终止，有利于主应用最后的网络操作，但宽限期用光时可能同时被强制停止，不提供绝对排空保证。

普通并列 Sidecar 终止顺序不保证：若代理 t5 先退出，应用 t15 需要发布确认事件则可能连接失败。应用仍需幂等恢复、Outbox 等业务机制，不能依赖优雅关闭一定成功。Istio agent/Envoy drain 配置如 terminationDrainDuration 影响代理停机等待；检查与实际 Pod 注入模板、应用停机策略及 Kubernetes grace 的关系，不能仅修改 drain 就认为所有流量已排空。HTTP/2 drain 可能发送 GOAWAY，既有 stream 有机会完成，新 stream 限制；不能当成对每个远端客户端的接收确认。

Job 场景：假设每日补货 Job 的主容器完成于 t=10，返回 exit 0，普通代理仍常驻，Pod 可能一直不进入 Succeeded；保留 Job 等待、不应强制 kill 应用最终网络请求。原生 Sidecar 不阻止 Job 主任务完成；由 kubelet 协调结束。测试主任务退出 0、退出非零、代理崩溃重启及 Job deadline 四种路径，核查实际生成的是普通还是原生机制。

消息消费者先停止拉消息、完成事务、提交 offset/ACK 后停止代理。若强杀发生在 DB commit 与 ACK 之间，则重投且可能重复业务执行，仍需去重。读者不应将网络 drain 误认为事务原子提交。健康检查与滚动发布机制详见 [健康检查与优雅关闭](../04-弹性与稳定性/03-健康检查、优雅启动、优雅关闭与滚动发布.md)。

### 5.3 控制面故障、数据面故障和策略失联的区别

假设 t0 所有代理有可用 xDS/SDS，证书到 20:00，流量均为已识别的内部 HTTP。

| 注入的隔离故障（假设） | 已有请求 | 新连接/新实例 | 观察点 |
|---|---|---|---|
| istiod 断连 2min，端点/证书未变 | 旧代理可能继续使用已接受配置 | 已存在代理间 new conn 通常可行；新 Pod 可能等待 bootstrap | proxy-status缺失/STALE、xDS重连、签发 |
| istiod 断连且 I2 被替换 | 已建立到 I1 的连接可能成功 | 旧 EDS 可能选到失效 I2，新增 I4 不可用 | 旧/新 proxy endpoint diff |
| CA 长期失效至证书过期 | 旧连接可能仍活跃 | 新完整 mTLS 可能失败 | 第二节时间表 |
| 源 Sidecar process 停止但捕获仍在 | 当前路径可能断流 | 捕获端口无监听，非自动 fallback | Pod restart/readiness、源连接错误 |
| Ambient 节点 ztunnel 故障 | 该节点多个 workload 路径可能受影响（由节点/配置决定） | 同节点代理接管与恢复期间可能失败 | 节点维度错误、DaemonSet状态；waypoint单独计量 |
| 错误策略同步到每个代理 | 符合新错误规则的请求失败 | 签发/xDS 可能全部正常 | 403 按版本分布、代理 config dump、变更时间 |

控制面不在逐请求 fast path，但会间接影响可用性和安全：旧允许规则滞留时，紧急撤销无法及时生效。禁止把“已缓存”描述为无限期保护；例如用户希望 1 分钟内撤销 order 访问，控制面失联 10 分钟不能证明目标已经收到新 DENY。需要隔离手段、覆盖所有路径的策略生效检查、连接处置和可观测目标。不要在数据面故障时自动放行未知流量；可暂停非关键报表，而不为恢复报表关闭支付域认证。

## 六、工程采用、资源预算和可操作排障

### 6.1 先从需要的通信能力推导部署方式

| 已有条件/需求 | 选择及理由 | 不能提供的保证 |
|---|---|---|
| 5 个同语言服务，成熟 SDK 和应用 TLS，只有一条入口、证书流程稳定 | 优先 SDK + 平台 CA + CNI；少一层进程与转发；API Gateway 管入口 | 语言 SDK 不会自动治理另一语言未接入服务，需版本协调 |
| 60 个多语言服务，需要统一工作负载身份、HTTP 路由、服务级授权并已具备 K8s 运维 | Sidecar mesh 可独立实施 L7，隔离每实例数据面；逐个版本/路径试点 | 不能将业务幂等、最终用户授权、应用内指标交给网格 |
| 大量服务只需 L4 身份/加密，少数需 L7、能运营节点代理 | Ambient ztunnel + 目标服务 waypoint，解耦升级；先核对版本功能 | L4 模式不具备 path policy，waypoint 未必涵盖所有入口 |
| 高吞吐流媒体、主机网络、UDP/专用协议，必须端到端加密且不能代理终止 | 先测试协议支持/性能，有可能直接应用 TLS 或网络层隔离更合适 | 不承诺通用 L7 或固定开销 |
| 混合虚机/跨集群 | 先确认身份信任域、服务发现、多网络 gateway 以及可见性 | 不应因为名字相同认为跨集群服务自动可达或可信 |

### 6.2 容量计算必须明确假设，不能背厂商性能数字

假设 60 个 service、平均各 5 个 Pod，15 个节点。教学资源预算（不是实测，也不是产品默认）：Sidecar request 每 Pod 100m CPU、128Mi；ztunnel 每节点 500m CPU、512Mi；10 个需 L7 的 waypoint Deployment 各 2 副本，每副本 500m CPU、512Mi。

| 方式 | 代理 CPU request | 代理 RAM request |
|---|---:|---:|
| Sidecar 300 个 | 300*0.1 = 30 vCPU | 300*128 = 38400 Mi ≈ 37.5 Gi |
| ztunnel 15 个 | 15*0.5 = 7.5 vCPU | 15*512 = 7680 Mi = 7.5 Gi |
| waypoint 20 个 | 20*0.5 = 10 vCPU | 20*512 = 10240 Mi = 10 Gi |
| Ambient 合计 | 17.5 vCPU | 17.5 Gi |

以上未算 istiod、gateway、CNI、日志/SaaS 存储，且 request 是调度预留，不是 CPU 使用量或计费。若 L7 服务从 10 增至 25 且各需 2 个相同 waypoint，则 50*0.5+7.5=32.5 vCPU，可能超过 Sidecar 假设，不能简单断言 Ambient 更便宜。若某节点运行 20 个网格 Pod，共享 ztunnel 失效可能影响该节点 20 个服务实例；单 sidecar 失败一般影响一个 Pod。还要分散 waypoint 副本、控制面、CA 及节点级域。

尾延迟不宜简单加各 hop 的 P99。比较同一端到端请求样本、相同 payload、流量与连接复用：基线 1k/s、2k/s、4k/s，分别 warm keep-alive 与新建连接（握手 CPU）、HTTP/2 长 stream、混合报文大小、有/无 L7 filter 和 telemetry。采集 source/client P50/P95/P99、错误率、排队、CPU throttling、RSS、连接/stream 数及入口业务 SLI。采用 Little's Law 的稳定近似：1000/s、平均等待 100ms -> 平均并发约 100；若代理资源不足将平均时间推至 400ms -> 约 400 并发，连接/请求限制需考虑排队正反馈；该近似不直接给 P99。瓶颈可能在代理而非应用 CPU；单扩 app 不增加共享 waypoint 能力。

教学验收目标而非实测：基线下成功率 >=99.9%、P99 <=250ms，启用 mesh 后仍满足，且代理 CPU 在峰值演练有 30% 余量；新证书、取消入口、控制面断连、节点代理失败、策略负例全部过关。若资源/latency 不合格，分别减少 filter、调整连接复用与采样，再验证，不靠禁用安全机制换取性能。

### 6.3 分阶段采用、升级与故障排查案例

案例：12:00 上线 read-canary 5% 后，1000/s GET /stock/A 的用户错误从基线 0.1% 上升到约 5%，POST v1 正常。代理视角（虚构）显示出站 v2 cluster UH；有 2 个 order 副本，大约 10% 流量由第二副本处理，只有第一个副本看到新权重。

排查从最小范围推进：

1. **定义分母和影响**：仅 GET /stock、version=v2，业务层非重试计数 50/1000 错误若所有来源均生效；若 90% 来源已生效且 v2 全败，期望约 45/1000，叠加基线误差而非精确值。按来源/版本的 route 分布对照，不能所有错误都归 TLS。
2. **网络与端点**：kubectl get Service/EndpointSlice、Pod readiness、labels。若 I3 实际标 version=v02（或没 Ready），相关 EDS 无健康 host；v1/I1/I2 可用。verify DestinationRule subset label 和实际 endpoints；DNS 成功不能证明 v2 存在。若无端点不再增重试。
3. **配置期望与实际**：用第 1 节 proxy-status、proxy-config routes/clusters/endpoints，逐 source/target 查 xDS 版本。若两源一个还在旧权重，等待或修复配置传播；不把一个 SYNCED 当全部代理接受。执行 istioctl analyze -n shop 检查配置引用（隔离环境命令未执行），静态有效不等于授权/数据面成功。
4. **连接与认证**：若端点存在但 UF，先查目标监听/网络策略和 transport socket TLS mode，确认 STRICT/ISTIO_MUTUAL、信任链、身份 SAN、过期及时间。Secret 检查注意不要泄露私钥。若目标代理日志显示 403 而应用无日志，检查 selector 和源 principal、JWT issuer/aud/method/path；若应用也有 403，则核查资源归属。
5. **恢复动作**：暂停加权、将普通读路由 v2 权重归零（保持安全规则不变），确认各源接收更新，观察新增流量和已建立 stream。修复标签并隔离测试 v2，接着小比例开放。恢复标准是用户 SLI 回到基线、无异常 retry/UH/UF、负例仍拒绝，并确认没有写入副作用；不是“curl 一次成功”。
6. **运营分工**：平台团队负责控制面可用性、版本兼容、证书和默认路径拦截；服务团队负责业务幂等、用户授权及接口 SLO；安全团队负责 CA、身份签发权限与审查例外。一次代码审查应核对具体 selector/端口、原/新状态矩阵、回滚的受影响对象、实际超时预算和可见性，不只审批 YAML 格式。

部署升级可采用并存的 control-plane revision：先准备新 revision 与 CRD 兼容，选择隔离 namespace/Pod 重新注入，验证其与老代理/网格模式互通、证书续期和路由配置，再分批扩展并回收旧版本；改变注入 revision 不会立刻换正在运行的 sidecar。查看官方版本偏差/兼容矩阵；不要同时变更应用、proxy、控制面、身份与根证书导致无法归因。回滚 proxy 前验证旧 proxy 对新配置字段、信任链与数据面的兼容；回滚路由、回滚配置、拔掉代理分别影响不同层。不要以生产绕过代理实验作为故障修复；只在隔离实验判定策略覆盖。

## 七、面试练习：完整回答与连续追问（非公司官方题）

### 7.1 给你一条 GET /stock/A，讲清数据面与控制面

**答：** DNS 返回 inventory Service ClusterIP:80，源 Pod TCP 被捕获到本地 listener，HTTP route 按 URI 选 subset，再用 EDS endpoint 建连；源代理与目标代理 mTLS，目标代理验证 peer 并授权，内部连接交应用的 8080。istiod 从 Service/EndpointSlice 与 CRD 编译配置，不同步转发此 HTTP 请求。若 app 自带内层 HTTPS，代理只见连接信息，无法按加密 HTTP path 处理。

**追问：** P1 ACK，P2 未收到更新，I2 已下线，会怎样？P2 仍可能选旧 endpoint，出现 connect failure；P1 依然要验证 active listener/endpoint 与数据面。ACK 不证明全部类型和代理原子同步。
**再追问：** DNS 正常是否排除错误？只证明逻辑名称可解析；Service selector、subset 和 EDS 可能不一致，也可能认证/授权失败。

### 7.2 为什么两个 Pod 都有有效证书还会拒绝访问？

**答：** 认证需验证可信 CA、有效期、对端期望身份和私钥持有。report 有有效证书只能证明其是 report；inventory 的 ALLOW 对 report 只开 GET /stock/*；POST 被 DENY。若误用 order ServiceAccount，两个 workload 获相同身份，单靠 service principal 无法区分。

**追问：** 证书过期为何老 gRPC stream 还在？完整握手已在有效期内完成，证书不会每条消息重新验证；控制 session lifetime/drain 和策略/网络隔离。
**再追问：** 更换 CA 时可否立刻删除 A？不行，旧 A 叶仍存在；先分发 A+B、换叶、验证、清旧信任。若签发根泄露，应立即按事件设计隔离和撤销，不盲从正常轮换。

### 7.3 求值题：已有 ALLOW order POST、又新增 ALLOW order+JWT，没 JWT 的请求是否会拒绝？

**答：** 不会必然拒绝。任一 ALLOW 匹配即可，旧规则仍允许。应修改/撤销旧宽规则并验证实际下发。只创建 RequestAuthentication 不足：缺凭据无 request principal，需授权规则要求该 principal。错误 Token 被认证拒绝；有效 Token 仍不证明具体订单归属。

**追问：** 空 ALLOW 与 rules:[{}]？前者无匹配，存在适用 ALLOW 因此默认拒绝（若还存在其他允许策略则可能放行）；后者任意请求匹配。
**再追问：** TCP 没 method 时 DENY POST 会怎样？Istio DENY 对缺失 HTTP 属性视为匹配，若端口匹配可拒绝该 TCP；要限定端口和协议、测试真实流量。

### 7.4 金丝雀的 5% 配置为何出现 503？能立即回滚吗？

**答：** Route 根据比例选择 v2 cluster，cluster 由 DestinationRule subset 标签过滤实际端点。若 v2 无健康端点，该部分请求可能 UH/503；不是自动按所有 v1/v2 Pod 平均。先归零普通读 v2 权重，查源 proxy 实际路由更新、监控再修标签。已有 stream/已提交数据不能撤销。

**追问：** 100 次必有 5 次去 v2？独立抽样近似下期望 5；全未命中也有约 0.592% 概率；长连接/粘性会改变观察。
**再追问：** 镜像 100% 写请求能测试吗？主路径忽略镜像响应不代表不执行副作用；只允许隔离 shadow/只读或模拟外部动作。

### 7.5 Timeout + retries 的数字如何算？网格如何防重复扣款？

**答：** Istio attempts 是重试数，不是总尝试数。应用、代理、gateway 各 3 次总尝试可能放大 27。route timeout=300ms，首次 200ms 返回可重试错误、实际退避 60ms，下一次最多剩 40ms。后端 commit 后响应丢失，源无法凭 timeout 知道是否成功，禁重试只能减少机会，持久幂等键与业务事务保证重复执行不再扣款。

**追问：** 将 attempts=1 是否保障额外流量 <=10%？否，100% 请求都可能遇到可重试失败。并发 retry budget 与每秒全局预算是两种不同控制，须标明分母与范围。
**再追问：** 每源最多 100 并发，10 源是否整个 inventory 最多 100？否，cluster/代理作用域不同，理论可以接近 1000，需要服务端容量保护。

### 7.6 冷启动为什么 Running 仍失败？Job 为什么不结束？

**答：** 普通同级容器无启动顺序 guarantee，代理可能未获得配置与证书，而应用已连接 DB。Kubernetes 原生 Sidecar 是 restartPolicy Always 的 initContainer；started 条件取决于 startupProbe，readiness 影响 Pod Ready。若 startupProbe 只检查进程，仍可能业务失败。普通常驻代理阻止 Job 完成，原生 sidecar 不阻塞主任务完成。

**追问：** 30s grace，preStop 15s，主 app 需 20s，proxy 要 5s？40s 需求超过预算，可能强杀；不能给各容器分别算 30s。
**再追问：** consumer commit 后 ACK 前被杀？消息会可能重投，业务要去重，不能凭优雅关闭保证 exactly-once。

### 7.7 Sidecar、Ambient 或 SDK 如何选？故障时会失去什么？

**答：** 先分 L4/L7、协议、身份、跨集群路径与需求；多语言统一 L7 需要 sidecar 或 waypoint，只有少量同语言成熟 SDK 可能不值。用 300 Pod/15 节点/20 waypoint 的假设预算得 30 vCPU vs 17.5 vCPU，不代表真实消耗；扩 L7 waypoint 到 50 副本可能超出 30。节点共享代理失败可影响一节点多个 workload，需要按共享故障域测量。

**追问：** 控制面挂了等于应用全断吗？不一定，已有配置和有效证书可服务，新的 endpoint、CA、撤销、扩容逐渐失效。
**再追问：** 如何知道新策略真正生效？实际配置+正/负例，多来源/新老连接、Pod IP/Service/入口与出口路径；拒绝时用目标 proxy 日志/业务 trace 定位，不自动 fail-open。

## 八、扫雷自测（含答案与理由）

1. **Service port=80，targetPort=8080；PeerAuthentication portLevelMtls 写 80？** 不应。它按 workload 8080；VirtualService route destination.port.number 则是 service 80。
2. **注入 namespace label 后，现有 Pod 立即有 proxy？** 否，普通 sidecar 注入是 Pod 创建时的 admission 修改，需重建并验证。
3. **新 xDS RDS 已 ACK，能否断定 EDS 已更新？** 不能。资源类型独立，ACK 是局部资源可接受，不保证实际应用或请求成功。
4. **mTLS 能隐藏 Pod 内 app 与 sidecar 之间的明文吗？** 典型 mesh mTLS 终止于代理，Pod 内可能明文；应用端到端 TLS 则牺牲某些 L7 可见性。
5. **有效 report 证书能冒充 order 吗？** 若不同身份且验证/签发正确，不能。若两者共用 SA，则 principal 本来相同，规则不能区分。
6. **PERMISSIVE 已有 90% mTLS 流量，可以写报告 100% 强制加密？** 不行；它允许明文，仍有旧客户端和可能绕过的路径。
7. **RequestAuthentication 校验 JWT，缺 Token 返回 401？** 不必然。缺凭据可通过认证层，无 principal；依 ALLOW 要求 principal 拒绝，典型 403；无效 Token 常为 401。
8. **ALLOW all 与 DENY report POST，谁赢？** 匹配 DENY 优先，不受 ALLOW 顺序影响。
9. **在已开放 ingress 的 Pod 再加 default-deny NetworkPolicy，有没有覆盖开放？** 无，允许取并集；还需撤销宽规则。源 egress 若 deny，也无法连通。
10. **TCP 端口上 DENY method=POST 会只拒绝 HTTP POST 吗？** 非 HTTP 流量无 method，Istio DENY 缺失属性视为匹配，可能拒绝整个 TCP 端口。
11. **三 Pod I1/I2/I3、v1 95%、v2 5%，1000/s 每个约 333？** 否，两次选择。v1 两个各约 475，v2 单个约 50，前提均匀健康。
12. **attempts=2、perTryTimeout=300ms、route timeout=500ms，只允许 2 次？** attempts=2 最多 3 次总尝试；如果第一次耗尽 300ms、退避 50ms，第二次最多剩 150ms，第三次未必开始，且重试条件必须匹配。
13. **每代理 maxConnections=50 是否代表只能有 50 HTTP 请求？** 否，HTTP/2 多 stream 和请求阈值分别起作用；限制非严格全局。
14. **I1 被 P1 outlier eject，P2 也必然不再使用 I1？** 否，被动健康状态按代理/cluster 观察，不是全局 Pod 删除。
15. **源 proxy 503 UH，应直接给应用加线程池？** 先查无健康 endpoint、路由/标签/就绪和 xDS；扩应用线程不能修复 cluster 无端点。
16. **只使用 ztunnel 能按 URI /reservations 授权吗？** 不解析 HTTP，需 L7 waypoint 或应用层，并验证所有来源的路径。
17. **普通代理退出后可假设应用会直接 fallback？** 不可；若捕获仍在，可能无监听或失败。安全方案不应隐式放行。
18. **Pod 删除后是否所有客户端马上停用该 IP？** 不保证；endpoint 传播与现有连接有竞态，grace/drain、重试语义和业务恢复共同保证结果。

## 九、学习速记

- 路径：Service DNS/ClusterIP -> 捕获 listener -> HTTP route -> cluster -> endpoint -> target proxy -> app；xDS 更新并非跨代理事务。
- 证书：CA + SAN + 私钥证明；mTLS peer principal 与 HTTP JWT user principal 是两种身份；证书续期和连接生命周期独立。
- 三层：网络两方向允许集合、服务端认证/授权、最终用户业务权限；空 ALLOW 与 allow-all 差异、DENY 优先、TCP 不具备 HTTP attributes。
- 版本路由：Subset 标签 + 端点 + 权重；旧流量回滚不撤销提交；mirror 会执行副作用。
- Retry：attempts=重试次数；deadline/退避/错误位置限制实际次数；连接池与 retry budget 是每源/cluster 的资源保护，不能冒充全系统配额。
- 生命周期：startup/readiness/liveness、native vs regular sidecar、grace 共用、Job、长连接与 ACK。
- Sidecar vs Ambient：逐 Pod vs 节点共享 L4，Waypoint 才 L7。用实际路径负例、身份、资源和用户 SLI 决定。

## 十、官方来源与验证边界

以下均为一手资料，核验日期 2027-01-01。使用 Istio 1.32 文档语义（当日 v1.32.2 页面），不是要求所有读者升级至动态 latest；应和安装版本的 CRD/schema、Envoy 版本及 Kubernetes 兼容矩阵比对。Envoy xDS API 以 v3 规范行为为主，以下 latest Envoy 文档当日为 1.41 dev 系列，不将 dev 特性视为 Istio 1.32 保证。Kubernetes 原生 Sidecar 的稳定版本边界 1.33，不依赖未来版本特性。

- [Istio 数据平面模式](https://istio.io/latest/docs/overview/dataplane-modes/)、[Ambient 概览](https://istio.io/latest/docs/ambient/overview/)、[Ambient 数据路径](https://istio.io/latest/docs/ambient/architecture/data-plane/)、[Ambient 捕获](https://istio.io/latest/docs/ambient/architecture/traffic-redirection/)。
- [Envoy xDS 协议](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)、[Istio proxy-config 排查](https://istio.io/latest/docs/ops/diagnostic-tools/proxy-cmd/)。
- [Istio Security/身份签发](https://istio.io/latest/docs/concepts/security/)、[TLS 配置](https://istio.io/latest/docs/ops/configuration/traffic-management/tls-configuration/)、[PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/)、[AuthorizationPolicy](https://istio.io/latest/docs/reference/config/security/authorization-policy/)、[RequestAuthentication](https://istio.io/latest/docs/reference/config/security/request_authentication/)、[JWT 授权示例](https://istio.io/latest/docs/tasks/security/authorization/authz-jwt/)。
- [TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)、[Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)。
- [VirtualService API](https://istio.io/latest/docs/reference/config/networking/virtual-service/)、[DestinationRule API](https://istio.io/latest/docs/reference/config/networking/destination-rule/)、[Envoy Response Code Details](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_conn_man/response_code_details)。
- [Kubernetes Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)、[Pod 生命周期](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)、[Istio 应用健康探针](https://istio.io/latest/docs/ops/configuration/mesh/app-health-check/)、[MeshConfig/ProxyConfig](https://istio.io/latest/docs/reference/config/istio.mesh.v1alpha1/)。

本次实际验证：OpenSSL 3.5.10 在隔离临时目录签出带 URI SAN 的叶证书，以 A 验证成功、B 验证失败（error 20）、A+B 验证成功，SAN 输出与预期相同；实验结束删除临时私钥/证书。Python 3.12.16 的授权模型与流量/预算模型均执行且通过 assertion；它们仅验证教学算术和布尔逻辑，不是代理/网络插件实现测试。8 个 YAML 代码块做语法解析和静态交叉核对（含多文档、镜像片段）。未运行 Kubernetes、Istio、Envoy CLI、真实握手、集成测试、故障注入或性能测试；配置含教学身份、不可解析的 example.invalid 地址和占位镜像，必须在锁定版本的隔离集群替换实际资源并验证以上正反路径，不能直接用在生产。未虚构实测吞吐量或延迟。
