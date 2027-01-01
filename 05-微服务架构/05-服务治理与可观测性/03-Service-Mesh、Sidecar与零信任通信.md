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

失败放大推导：假设 1000 原始请求/s，上游有 200/s 首次连接失败；每次重试都成功或至多额外一次，则最多 1200 后端尝试/s（若连不上，某些尝试可能根本未到应用）。若健康容量只有 1100/s，重试本身就造成超载。以 10% 重试预算为教学目标，额外尝试只允许 100/s，不足的 100/s 返回可识别的失败。预算是系统级控制目标，不能把 Istio attempts=1 当作实现此比例；可以用客户端 token bucket 或产品支持的 circuit breaker retry budget，并核验其分母和每代理作用域。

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
