# 02. Spring Boot 配置、Starter、Profile 与 Actuator

> 适用基线：Java 17+、Spring Boot 3.5.x、Spring Framework 6.2.x、Jakarta Validation 3.0。本文的管理端点属性和自动配置注册方式以此为准；不要把 Boot 2 的示例直接混用。所有场景均为教学示例，不代表读者真实项目经历。配置样例中的域名和参数用于解释机制，不是生产推荐值。

**学完可独立推演：** 从启动参数、环境变量、配置文件得到最终属性；根据 Profile 和 import 确定文件与 Bean；区别 Environment、Binder、配置实例与客户端；写出依赖版本/自动配置退让测试；判断端点注册、暴露、授权和真实 HTTP 响应；根据探针时序和指标计算资源风险；设计本地可验证的完整配置快照与安全回滚。

本章专注 Boot 装配入口以外的配置、依赖交付和运维机制。BeanDefinition、IoC/AOP 及自动配置导入的底层由[前一章](01-IoC、DI、AOP、Bean生命周期与自动配置.md)详述；这里重点看配置数据先于容器实例化如何决定装配，以及部署后的可观测行为。

## 1. 先建立模型：配置也是生产行为的一部分

外部化配置（Externalized Configuration）把部署间需要变化的数据移出代码，让相同构建产物（Artifact，例如同一摘要的容器镜像）进入测试、预生产和生产。它解决“每个环境重新编译一份”的漂移问题，但没有自动解决配置正确性。把支付地址改错，与发布有缺陷的代码一样可以造成事故。

应把运行行为理解为“代码版本 + 依赖版本 + 配置版本 + 运行环境”。只记录 Git commit 而不记录实际配置版本，回滚镜像后仍可能连接错误的支付通道。反过来，配置回滚也可能与新代码不兼容：新代码要求新增字段，旧配置没有，就会启动失败。因此发布单元要包含这几者的兼容关系。

本章贯穿场景：订单服务通过支付 HTTP 接口扣款，有连接超时、读取超时、通道地址和监控。业务目标是避免重复扣款、控制请求延迟，并能在事故时说明“哪一版配置在何时作用于哪批实例”。这决定配置不能只是任意字符串字典，而需要类型、范围、负责人、审计和回退路径。

**一个产物、两种配置的具体边界。** 假定 jar 摘要 D1，Staging 使用 C1 (endpoint=沙箱，read=2s)，Prod 使用 C2 (endpoint=正式网关，read=2s)。两实例启动由配置文件字符串转换成 URI/Duration，然后创建不同客户端。将 Prod 的 C2 改成 C3 (read=4s) 不改变 jar；若进程没有读取新数据或仍用 C2 对象，行为不会改变。应用版本 D2 新增必填字段 region 时，回滚到 D1+C3 是否可用还取决于 D1 对未知字段处理；若 D1 开启严格绑定并不认识 region，回滚甚至无法启动。发布记录至少含 {imageDigest, starterVersion, configRevision, activeProfiles, instanceId}（不得含密钥值），能够区别 D1/C2 与 D1/C3 两批运行实例。实际工程升级应验证 D1/C2、D2/C3 以及灰度期间新旧组合；不支持的组合不能接流。

“配置化一切”也有成本。把复杂结算规则藏进几十个开关，会失去代码审查、类型约束和可测试性。稳定业务规则适合代码或有独立版本治理的规则模型；部署地址、连接池上限等适合配置；逐步放量新功能适合功能开关（Feature Flag），后文解释三者的边界。

## 2. 配置从哪里来：覆盖规则与排障方法

### 2.1 从 PropertySource 到最终值：输入不是对象

Environment 是 Spring 的运行环境接口，主要承担属性读取、placeholder 解析及 Profile 状态查询；`ConfigurableEnvironment` 允许框架调整 PropertySource 列表。PropertySource 是有名称的值来源，例如 `systemProperties`、`systemEnvironment`、一个配置文档。Spring 的解析器通常从高优先级到低优先级找第一个非 null 值；不要把所有来源混成一个失去来源的 Map。

以 Boot 3.5 默认应用入口为例（不考虑定制 listener/env）：

~~~text
SpringApplication.run(args)
  ├─ 读取 JVM system properties、环境变量和 --key=value 参数
  ├─ prepareEnvironment -> EnvironmentPostProcessor
  │    ConfigDataEnvironmentPostProcessor: resolve/load ConfigData
  │    -> 根据位置、导入、Profile 得到有顺序的 PropertySources
  ├─ 将 Environment 交给 ApplicationContext
  ├─ refresh: 处理配置类、条件、注册 BeanDefinition
  ├─ 创建 Bean: placeholder / Binder / 校验 / 注入
  └─ 创建依赖该配置的客户端，启动 Runner / 就绪
~~~

Boot v3.5.0 中 ConfigDataEnvironmentPostProcessor 调用 ConfigDataEnvironment 的 processAndApply，把解析出的配置数据和 Profile 应用到 Environment；这是实现细节，不是自行注册同名后处理器的公共扩展契约。早期配置（例如 `spring.config.location`）决定去哪里找文件，不能等配置类的 @PropertySource 到 refresh 才设置；logging 和 spring.main 也有早于 refresh 的读取阶段。

下表为 Boot 3.5 文档约定的来源优先级，**从低到高**，每一行的概念还可包含多个 PropertySource。普通命令行应用只使用其中部分：

| 顺序 | 来源 | 例子 |
|---:|---|---|
| 1 | 默认属性 | SpringApplication.setDefaultProperties |
| 2 | @PropertySource | refresh 时从配置类读取，晚于早期启动参数解析 |
| 3 | Config Data | application.properties/yaml、profile 特定文件及 import |
| 4 | RandomValue | 只提供 random.* |
| 5 | OS 环境变量 | PAYMENT_READTIMEOUT |
| 6 | Java System properties | -Dpayment.read-timeout=3s |
| 7–9 | JNDI、ServletContext、ServletConfig | 外置 Servlet 容器可能有这些来源 |
| 10 | JSON 应用属性 | SPRING_APPLICATION_JSON / spring.application.json |
| 11 | 命令行 options | --payment.read-timeout=4s |
| 12–14 | 测试 properties、DynamicPropertySource、TestPropertySource | 测试特有；独立运行没有这些来源 |
| 15 | Devtools global settings | devtools 激活才有 |

测试层还受 Framework TestContext 注解及 context customizer 影响；例如 @DynamicPropertySource 与 @TestPropertySource 同用时，[Framework 6.2.0 的动态属性 API 文档](https://docs.spring.io/spring-framework/docs/6.2.0/javadoc-api/org/springframework/test/context/DynamicPropertySource.html)约定前者优先。不能从表中测试组的列举顺序推断任意组合的精确结果；应在实际测试中读取 Environment 核验。普通命令行若被 `SpringApplication#setAddCommandLineProperties(false)` 禁用，则该层不存在。Config Server 要由相应 Spring Cloud 版本接入，不是凭名称天然优先。

**逐层覆盖实验设计。** 假定 jar 内 application.properties：

~~~properties
payment.read-timeout=2s
payment.connect-timeout=500ms
payment.endpoint=https://payments.example.invalid
~~~

启动（bash 示例，在读者构建好的实验项目运行，不访问网络）：

~~~bash
PAYMENT_READTIMEOUT=3s SPRING_APPLICATION_JSON='{"payment":{"read-timeout":"3500ms"}}' \
  java -Dpayment.read-timeout=3200ms -jar target/config-lab-1.0-SNAPSHOT.jar --payment.read-timeout=4s
~~~

| 改变一项输入（其它条件不变，使用规范键名） | Environment 最终值 | Binder 的 Duration |
|---|---|---|
| 保留全部 | 4s（CLI） | PT4S |
| 去掉 --payment.read-timeout | 3500ms（JSON） | PT3.5S |
| 再去掉 JSON | 3200ms（JVM） | PT3.2S |
| 再去掉 JVM 属性 | 3s（env） | PT3S |
| 再去掉 env | 2s（文件） | PT2S |
| JSON 为 {"payment":{"read-timeout":null}}，无 CLI，保留 JVM 3200ms | 3200ms | PT3.2S |

JSON 的 null 由属性解析视为缺失，不能用 null 删除低优先级值。空字符串是不同情况：可能是明确空值、绑定失败或 null 的转换结果（取决于目标类型），不能用它代替可靠删除协议。JVM -D 必须在 -jar 前；在 jar 之后只是传给 main 的普通参数，不等价于系统属性。CLI 取 --key=value 选项，而不是所有 argv。配置中心变更还需装配客户端到 Environment 的机制。

Environment.getProperty("payment.read-timeout") 取得当前解析值（可请求类型转换）；`@Value` 是 Spring 对 Bean 注入点的 placeholder/表达式处理，例如 `@Value("${payment.read-timeout:2s}")` 可提供缺失时默认。Boot Binder 则以规范名称（canonical name）、可绑定类型（Bindable）和转换服务建立结构化对象。三者不是相同读法；不要依赖任意非规范属性名能在所有 API 一样匹配。JavaBean 字段默认值或构造绑定 @DefaultValue 不会反写 Environment：没有键时 Environment.getProperty 可为 null，配置对象却含有效默认。条件注解也不自动读取对象默认值。选择 @Value 时使用小写短横线规范键；不要把用户输入拼成 SpEL 执行。

### 2.2 Config Data：文件位置、Profile、导入以及集合覆盖

Boot 3.5 在默认位置寻找 application.properties/application.yaml：classpath 根、classpath:/config/、当前工作目录、./config/、./config/ 的直接子目录。默认组合中包内基础 → 包内特定 Profile → 包外基础 → 包外特定 Profile，后者优先；同位置同时有 properties 与 YAML，properties 优先，团队宜统一一种格式。

具体设以下 6 个已有文件或资源（每行只改同一个键 read-timeout），工作目录固定为 /lab/app：

| 位置 | read-timeout |
|---|---|
| jar!/application.yaml | 1s |
| jar!/application-prod.yaml | 2s |
| /lab/app/application.yaml | 3s |
| /lab/app/application-prod.yaml | 4s |
| /lab/override/application.yaml | 4500ms |
| /lab/override/application-prod.yaml | 5s |

启用 prod 且无更高优先级值，默认得到4s；若启动加 `--spring.config.additional-location=file:/lab/override/`，两处默认位置仍被读，新增位置中 prod 给5s。若改为 `--spring.config.location=file:/lab/override/`，默认位置被替换，只得到该目录值；其它仅在包内存在的配置也会丢失。若移除 override 的 prod 文件，前者从新增目录普通文件取4500ms（新增位置优先），后者也取4500ms，但缺少其它默认键。末尾斜杠让 loader 拼 spring.config.name 所生成的文件名；直接文件位置也会查对应 Profile 变体。三个 `spring.config.name/location/additional-location` 需来自启动早期属性，如 CLI、系统属性或环境变量。

**位置分组和最后一个 Profile 胜出。** 有 `/cfg/application-live.properties`=1s、`/ext/application-prod.properties`=2s；active 按 prod,live。若 `spring.config.location=file:/cfg/,file:/ext/`，这是两个组，ext 整组更晚，结果2s。若改为 `spring.config.location=file:/cfg/;file:/ext/`（CLI 中要给分号参数加引号），两位置同组，组内按 Profile 的优先级应用，live 更晚，结果1s。前提目录都存在且没有其他同键值。不能只背“最后一个 Profile 赢”，还要知道位置层级。

**import 与缺失：** 在包内普通 application.properties 中：

~~~properties
payment.read-timeout=2s
spring.config.import=file:/etc/order/payment.properties
~~~

若 /etc/order/payment.properties 含 read-timeout=3s，导入文档相对于声明它的文档优先，结果3s（若有更高优先来源还可覆盖）。导入只加载一次，文档里 import 出现在行首还是行尾不决定优先级。多个 import 按声明顺序处理，后导入可覆盖前导入，且可能发现 profile-specific 导入变体。以 `file:` 或绝对路径开始的固定位置按自身解析；不带协议的 `overrides/payment.properties` 是相对于声明文件的位置解析。必需位置缺失时通常在 ConfigData 阶段抛 ConfigDataLocationNotFoundException 或对应的资源缺失异常，甚至还没有业务 Bean；`optional:file:...` 允许缺失，不代表 YAML 语法/值类型错误可以忽略。不要把所有生产 Secret 都 optional 再默认空字符串。

目录树挂载方式：

~~~text
/run/secrets/
  payment.api-key   (文件内容为凭证，本文不提供真实值)
  payment.region    (文件内容 eu)
~~~

`spring.config.import=configtree:/run/secrets/` 把文件路径/文件名作为属性键，读内容为值（如 payment.region=eu）；可以绑定字符串或 byte[]，适合容器 Secret volume 注入；不提供加密或刷新承诺。只给必要进程读取权限，不允许将凭证输出到端点/日志。若缺少某个文件但目录存在，依旧需要在绑定时验证必填字段。

**单值覆盖与集合绑定不是一回事。** 假定 Java 属性类型为 List<Route> routes 和 Map<String, Route> channels，Route 有 name、timeout 两属性。两个 YAML 文档：

~~~yaml
payment:
  routes:
    - {name: a, timeout: 1s}
    - {name: b, timeout: 2s}
  channels:
    a: {name: a, timeout: 1s}
    b: {name: b, timeout: 2s}
---
spring:
  config:
    activate:
      on-profile: prod
payment:
  routes:
    - {name: c}
  channels:
    a: {timeout: 3s}
~~~

未激活 prod: routes=[a/1s,b/2s]、channels={a:a/1s,b:b/2s}。激活 prod：routes 只剩 [c/null]（假设 timeout 无 Java 默认且不做校验）；channels={a:a/3s,b:b/2s}。List 以来源为单位整体绑定，并非依索引合并各元素的子字段；Map 可从多个来源按键组合，对同键的嵌套属性也选高优先级，未声明的 b 不会自动删除。注意 `Environment.getProperty("payment.routes[1].name")` 仍可能找到低优先级文档的 b，这并不能证明 Binder 的 List 中还存在 b。对于安全相关名单、路由，应发布完整集合，Map 若需删除设计显式 tombstone/全量快照而不是用 null 猜测。

Map 键包含特殊字符时需要考虑规范化，如 YAML `payment.labels: {"[/v1/order]": "read"}` 保留 slash；无括号的非字母数字/短横线等字符可能被移除。对 Map<String,String> 的点键可按标量保留，Map<String,Object> 则可能解释为嵌套路径；采用方括号及引用包住 YAML key 可显式表达。环境变量映射键会小写，不能依赖其中保留大写 Map 键。复杂集合配置请实际检查绑定后的值。

### 2.3 一次“改了配置没生效”的完整排查

初始：实例 A(C2，启动 10:00) 和 B(C3，10:05) 镜像相同，文件都已经更新到3s；运维在 A `/actuator/env/payment.read-timeout`（仅受控诊断）看到有效来源 commandLineArgs 为4s（旧启动仍存在），B 看到 file property source 为3s，而业务日志中 A 客户端读4s，B 读3s。排查先定位实例与真实有效来源：

| 观察 | 下一步 |
|---|---|
| A 的 env 仍4s | 查启动命令及 manifest，不继续改 YAML；撤掉 CLI 覆盖后滚动重启 |
| env=3s 而 configprops 绑定值2s | 看绑定何时发生、是否真的重绑及使用哪个配置对象 |
| configprops=3s 而实际客户端仍2s | 客户端构造时复制了旧 Duration；创建新客户端并在途排空 |
| 三者均3s，请求仍5s超时 | 查入口 deadline、前置连接池等待、重试、另一层代理/SDK 的 idle vs total timeout |

Environment 的 origin（如文件名、位置）可由 Boot origin-tracked property source/Actuator 表达；不是所有来源都有行号。配置值默认脱敏，别为排障开放所有敏感值。可临时在隔离环境输出明确非敏感字段的来源、绑定值和客户端版本，结合实例名与启动时间。不要打印整个系统环境。Actuator 具体访问/授权见第6节。

## 3. 类型化绑定、校验与失败语义

### 3.1 为什么一组配置应该形成一个对象

@ConfigurationProperties 把同一前缀绑定成有意义的结构，让调用方依赖 PaymentProperties，而不是到处读取字符串。它使字段名称、类型、文档、默认值和约束集中，便于审查跨字段关系。@Value 仍适合少量简单注入，但大量分散使用会使哪些键必需、哪些 Bean 依赖它们难以发现；它也不是结构化配置治理的替代品。

宽松绑定（Relaxed Binding）允许不同来源的名称对应同一结构化属性；下文给出规范名称与环境变量的转换规则。

Duration 明确表达时间，不再让 2000 隐含“毫秒还是秒”。仍建议写 2s、500ms 这样的显式单位，并在边界层转换为客户端接受的类型。类型化只能防一部分错误，2h 也是合法 Duration，却可能使故障请求长时间占住资源，因此还要范围和业务约束。

**Binder 的执行链。** 假设 `payment.read-timeout=2s`，PaymentProperties 已通过 @EnableConfigurationProperties 注册。通常由 ConfigurationPropertiesBindingPostProcessor 在普通 JavaBean 初始化前绑定属性：从 Environment 适配 ConfigurationPropertySources，Binder 按前缀及目标类型匹配属性 → ConversionService 将 "2s" 变成 Duration.ofSeconds(2) → JavaBean setter 写值 → BindHandler/Validator 处理约束 → 对象进入其余初始化流程。构造绑定则由注册基础设施使用值构造对象，不是先 new 空对象再 setter。直接 `new PaymentProperties()` 不会触发绑定/校验；直接 `Binder.get(env).bind("payment", Bindable.of(PaymentProperties.class))` 能做程序化绑定，但默认不能假定执行与 @Validated Bean 注册同一套校验及 unknown field 策略。

| 配置目标 | 输入 | 结果或失败 |
|---|---|---|
| Duration | 500ms / 2s / PT2S | 500毫秒 / 2秒 / 2秒 |
| Duration 默认单位 | 2000 | 2000毫秒；可用 @DurationUnit 改默认，但显式单位不受其影响 |
| Duration | fast | 无法转换，绑定阶段失败 |
| DataSize | 10MB | 10×1024×1024 字节（Boot DataSize）；缺省单位字节，可用 @DataSizeUnit |
| URI | /pay | URI 语法合法但非 HTTPS 绝对地址；领域约束失败 |
| Duration | 0s / 10s | 类型合法，应用范围约束拒绝 |
| String | ${missing:demo} | 通过 placeholder 机制解析缺失时的默认；不适用于任意 Java 字段的隐式重新注入 |

Relaxed Binding 将规范键 `payment.read-timeout` 对应 env 的 `PAYMENT_READTIMEOUT`（连字符删除，不是替换为 underscore）；List 元素的数字索引用下划线包围，如 `PAYMENT_ROUTES_0_NAME` 对应 payment.routes[0].name。不要将 `PAYMENT_READ_TIMEOUT` 想当然作为等价写法，它表达不同的分段；严格绑定或诊断必须使用实际规范键。

构造绑定适合不可变配置：

~~~java
// 独立示例：没有在本章 JavaBean 测试中同时注册
@ConfigurationProperties("client")
public record ClientProperties(
    @DefaultValue("2s") Duration timeout,
    @DefaultValue("true") boolean enabled
) {}
~~~

Boot 3.5 通常推断单有参构造器/record 的构造绑定；多个构造器要标相应 @ConstructorBinding，需参数名（-parameters，Boot parent/plugin 通常已配置）。使用 @EnableConfigurationProperties 或 @ConfigurationPropertiesScan 注册，不能指望普通 @Component/@Bean 创建方式同时实现构造绑定。构造参数的 @DefaultValue 只对缺失值生效，不普遍替代错误值。包含 List/Map 的 record 只是引用 final，若要线程安全快照还需 defensive copy。嵌套配置的 @Valid 是级联校验，若整个对象缺失需要额外 @NotNull 或默认构造；只有 @Valid 不会要求对象非 null。

### 3.2 一个正确的支付配置示例

应用引入 spring-boot-starter-validation，以获得 Jakarta Validation 实现；只放注解 API 依赖不等于校验会执行。下面的类使用 JavaBean setter 绑定和字段/方法标准约束，避免把不支持的约束套在 URI、Duration 上。每个 public 类分别保存为同名 Java 文件；包名示例为 example.config。

~~~java
package example.config;

import java.net.URI;
import java.time.Duration;
import jakarta.validation.constraints.AssertTrue;
import jakarta.validation.constraints.NotNull;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "payment", ignoreUnknownFields = false)
public class PaymentProperties {
    @NotNull
    private URI endpoint;
    @NotNull
    private Duration connectTimeout;
    @NotNull
    private Duration readTimeout;

    public URI getEndpoint() { return endpoint; }
    public void setEndpoint(URI value) { endpoint = value; }
    public Duration getConnectTimeout() { return connectTimeout; }
    public void setConnectTimeout(Duration value) { connectTimeout = value; }
    public Duration getReadTimeout() { return readTimeout; }
    public void setReadTimeout(Duration value) { readTimeout = value; }

    @AssertTrue(message = "endpoint must be an absolute HTTPS URI without credentials, query or fragment")
    public boolean isEndpointAllowed() {
        return endpoint == null || (
            "https".equalsIgnoreCase(endpoint.getScheme())
            && endpoint.getHost() != null
            && endpoint.getUserInfo() == null
            && endpoint.getQuery() == null
            && endpoint.getFragment() == null
        );
    }

    @AssertTrue(message = "timeouts must be > 0; connect <= 2s; read <= 5s")
    public boolean isTimeoutPolicyValid() {
        return positiveAndAtMost(connectTimeout, Duration.ofSeconds(2))
            && positiveAndAtMost(readTimeout, Duration.ofSeconds(5));
    }

    private static boolean positiveAndAtMost(Duration value, Duration maximum) {
        return value == null || (
            value.compareTo(Duration.ZERO) > 0 && value.compareTo(maximum) <= 0
        );
    }
}
~~~

用配置类显式注册，不能只写属性类注解便假设它一定是 Bean：

~~~java
package example.config;

import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfiguration {
}
~~~

~~~yaml
payment:
  endpoint: https://payments.example.invalid
  connect-timeout: 500ms
  read-timeout: 2s
~~~

这里 @NotNull 单独处理缺失值；@AssertTrue 的 getter 处理字段间/领域语义，遇到 null 返回 true 是为了让缺失问题归属于 @NotNull，而不是产生重复报错。采用 JavaBean 的 is... 布尔 getter，使属性校验方法清晰可识别。ignoreUnknownFields=false 帮助发现 payment 前缀下拼错的键，但不能充当整个 Environment 的全局未知键检查器；共享命名空间也可能产生冲突，所以为该类保留明确前缀。

原先写法 @NotBlank URI 与 @Positive Duration 不正确：前者接受 CharSequence，后者针对规定的数值类型，Duration 不属于标准支持类型。它们可能编译通过，却在运行校验时因为找不到适用校验器而失败。上面的时间比较使用标准 Java API，没有把某个校验厂商扩展当成 Jakarta 保证。

这些数值只是教学策略，不是通用超时配置。生产应从入口剩余时间预算推导：若总预算为 3s，读取 5s 就不合理；连接、连接池等待、响应读取、重试与业务处理都要计入。还应核对客户端的 timeout 语义，有的是单次读取空闲超时，有的是整个响应截止时间，名称相近不代表保证相同。

HTTPS 与 host 校验也不是 SSRF（服务端请求伪造）的完整防护。若配置输入不完全可信，还需要目标主机/端口允许列表、受控 DNS 与出口网络策略，防止请求打到内部敏感地址。不要把校验通过等同于“目标就是合法支付商”。

**可复现的最小 Boot 工程：** 前文的 PaymentProperties.java 和 PaymentConfiguration.java 放入 src/main/java/example/config/，另建 src/main/java/example/ConfigLabApplication.java 与 src/main/resources/application.properties（取2.1示例）。固定 Boot 3.5.0 仅用于实验机制，不是生产推荐补丁。网络只用于 Maven 解析依赖，应用不向支付域名发请求。

~~~xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
        <relativePath/>
    </parent>
    <groupId>example</groupId>
    <artifactId>config-lab</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties><java.version>17</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
~~~

~~~java
package example;
import example.config.PaymentProperties;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.core.env.Environment;

@SpringBootApplication
public class ConfigLabApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigLabApplication.class, args);
    }
    @Bean ApplicationRunner report(Environment env, PaymentProperties p) {
        return args -> {
            System.out.printf("env=%s, read=%s%n",
                env.getProperty("payment.read-timeout"), p.getReadTimeout());
        };
    }
}
~~~

测试 src/test/java/example/config/PaymentPropertiesTest.java：

~~~java
package example.config;
import java.time.Duration;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import static org.assertj.core.api.Assertions.assertThat;

class PaymentPropertiesTest {
    private final ApplicationContextRunner base =
        new ApplicationContextRunner().withUserConfiguration(PaymentConfiguration.class);
    private final ApplicationContextRunner valid = base.withPropertyValues(
        "payment.endpoint=https://payments.example.invalid",
        "payment.connect-timeout=500ms",
        "payment.read-timeout=2s");

    @Test void bindsTypedValues() {
        valid.run(ctx -> {
            assertThat(ctx).hasNotFailed();
            PaymentProperties p = ctx.getBean(PaymentProperties.class);
            assertThat(p.getConnectTimeout()).isEqualTo(Duration.ofMillis(500));
            assertThat(p.getReadTimeout()).isEqualTo(Duration.ofSeconds(2));
        });
    }
    @Test void requiresEndpoint() {
        base.withPropertyValues("payment.connect-timeout=500ms",
            "payment.read-timeout=2s").run(ctx -> assertThat(ctx).hasFailed());
    }
    @Test void rejectsDomainAndConversionErrors() {
        for (String value : new String[]{"0s", "-1s", "6s", "fast"}) {
            valid.withPropertyValues("payment.read-timeout=" + value)
                .run(ctx -> assertThat(ctx).hasFailed());
        }
        for (String value : new String[]{"/pay", "http://payments.example.invalid",
                "https://user@payments.example.invalid"}) {
            valid.withPropertyValues("payment.endpoint=" + value)
                .run(ctx -> assertThat(ctx).hasFailed());
        }
    }
    @Test void rejectsUnknownProperty() {
        valid.withPropertyValues("payment.read-timout=2s")
            .run(ctx -> assertThat(ctx).hasFailed());
    }
}
~~~

另一个测试用于区分直接查平面属性和 Binder 的集合（不依赖真实文件系统，模拟两层 PropertySource），src/test/java/example/config/CollectionBindingTest.java：

~~~java
package example.config;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;
import org.springframework.boot.context.properties.bind.Bindable;
import org.springframework.boot.context.properties.bind.Binder;
import org.springframework.core.env.MapPropertySource;
import org.springframework.core.env.StandardEnvironment;
import static org.assertj.core.api.Assertions.assertThat;

class CollectionBindingTest {
    @Test void listReplacesMapCombines() {
        var env = new StandardEnvironment();
        env.getPropertySources().addFirst(new MapPropertySource("base-demo", Map.of(
            "routing.routes[0]", "a", "routing.routes[1]", "b",
            "routing.channels.a", "1s", "routing.channels.b", "2s")));
        env.getPropertySources().addFirst(new MapPropertySource("prod-demo", Map.of(
            "routing.routes[0]", "c", "routing.channels.a", "3s")));
        var binder = Binder.get(env);
        List<String> routes = binder.bind("routing.routes", Bindable.listOf(String.class)).get();
        Map<String,String> channels = binder.bind("routing.channels",
            Bindable.mapOf(String.class, String.class)).get();
        assertThat(routes).containsExactly("c");
        assertThat(env.getProperty("routing.routes[1]")).isEqualTo("b");
        assertThat(channels).containsExactlyInAnyOrderEntriesOf(Map.of("a","3s","b","2s"));
    }
}
~~~

运行 `mvn clean package` 将执行这些断言、打包可执行 jar；然后使用2.1命令预期看到 `env=4s, read=PT4S`；删除高优先级输入按表变化。也可以把 application 配置替换为2.2的实际文件进行位置/导入实验，但必须始终提供合法 payment.endpoint、connect-timeout。ApplicationContextRunner 本身不加载所有 SpringApplication ConfigData 路径，验证来源合并的单元测试不等于验证打包及实际查找路径。

**状态与失败分类：** 当 read-timeout=fast，先转换失败，Validator 未必能执行；read-timeout=6s 可转换，违反 isTimeoutPolicyValid；拼写 read-timout 即使正确 read-timeout 同时存在，严格绑定也应报告未绑定元素；endpoint 缺失则 @NotNull 失败。异常常包在 ConfigurationPropertiesBindException / BeanCreationException 等上层中，记录最深有效原因而非泄露整个原始配置。测试应使用单一无关错误以便定位。正常 case 明确验证绑定对象，而非只测 context 启动。当前环境无 Maven/Spring 依赖，上述 Spring 项目与断言均未运行；下文单独提供实际 Java 实验核实领域校验与快照原理，不把它们当 Boot 测试。

### 3.3 Fail Fast 不等于把所有依赖检查塞进启动

Fail Fast 是在不可恢复的静态配置错误出现时尽早失败：地址缺失、格式错误、超时非正数、相互矛盾的参数，都应在实例进入流量前发现。它的价值是错误定位到发布阶段，避免某个稀有业务路径首次使用时才炸掉。

但“数据库此刻暂时不可达”与“数据库地址写错”不同。对网络依赖进行无限启动重试会使发布挂死；启动一次探测失败就令整个集群反复重启也可能放大共享故障。应分别设定静态校验、带上限的初始化、Readiness 控流和运行期降级策略。

某些 Bean 被延迟初始化时，绑定错误也可能被推迟暴露。不能仅看到 @Validated 就宣称全应用启动必然完成所有配置验收，应以实际注册和初始化路径验证。嵌套对象还需要 @Valid 触发级联约束，并明确空对象、字段缺失和默认值的语义。

具体预算：入口3s，已耗0.4s，连接池等待最多0.2s，建立连接最多0.5s，预留响应后处理0.2s，则剩余可用于远端读及其后续重试约1.7s。配置2s虽满足教学静态政策，仍可能超请求预算；运行时应把剩余 deadline 传递给实际客户端，重试每次都重新扣减。若客户端 read-timeout 是两次读取之间的最大空闲时间而非总时限，还需要额外总 deadline。不能把合法 Duration 当端到端延迟保证。

密钥尽量不进入会自动生成 toString 的配置模型；日志中的绑定失败上下文也应审查，不能让敏感原值随异常发送到开放告警渠道。

## 4. Profile：选择装配组合，避免复制环境世界

### 4.1 Profile 解决什么，不解决什么

Profile 是一组被激活的配置/Bean 条件。比如 local 使用本地模拟支付实现，integration 使用沙箱实现；它帮助选择装配组合，而不是租户隔离、用户授权或生产安全边界。请求不能通过传一个 profile 参数切换服务器实现。

“dev/test/prod 每套重新打包”会让测试的二进制与生产不同。更稳妥的是同一 Artifact，通过外部值传不同端点和凭证；只有能力装配确实不同时才增加 Profile。这样能缩小需要证明的差异，但仍要检查环境差异，例如生产证书、网络权限与数据规模。

@Profile("!prod") 用来装配模拟支付很危险：生产忘传 prod 时，模拟实现反而生效。涉及真实扣款的模式宜显式选择，并对缺失/冲突拒绝启动。Profile 名称只是一种标签，不能替代“真实通道是否已配置”的校验。

**Profile 是条件，不是 Spring Bean 的另一个 Scope。** 在容器解析配置时，`@Profile` 通过 ProfileCondition 查询 Environment 的活动/默认 Profile，决定是否注册对应定义。已创建 ApplicationContext 不会因为后来改了 active 字符串就重新注册全部 Bean；需构建新 Context 或专门机制。无活动 Profile 时使用默认 `default`（可配置 spring.profiles.default），不是“所有 Bean 都启用”。`@Profile("!prod")` 在无 active 默认情况下也匹配，故危险。语法：`@Profile({"local","integration"})` 是 OR；`@Profile("prod & !mock")` 是 AND+NOT；混用 & 与 | 应用括号明确分组，如 `prod & (eu | us)`。Profile 名称和表达式不同，配置 active 时传名字列表，不传逻辑式。

模拟/真实通道需要恰好一个实现，不能仅凭默认 Profile 回退。以下独立实验不访问真实通道，返回模式字符串：

~~~java
package lab.profile;
import org.springframework.context.annotation.*;

@Configuration(proxyBeanMethods = false)
public class Modes {
    public interface PaymentMode { String name(); }
    public record Checkout(PaymentMode mode) {}

    @Bean @Profile("real-payment & !mock-payment")
    PaymentMode real() { return () -> "real"; }

    @Bean @Profile("mock-payment & !real-payment")
    PaymentMode mock() { return () -> "mock"; }

    @Bean Checkout checkout(PaymentMode mode) { return new Checkout(mode); }
}
~~~

将 Modes.java 和 ModesTest.java 放入本章 Maven 工程 src/test/java/lab/profile/（位于 example 扫描包之外，避免影响前文应用入口），测试显式注册它。假定它被显式注册，Checkout 为 eager singleton，且没有其他 PaymentMode：

| active | real 匹配 | mock 匹配 | Checkout |
|---|---:|---:|---|
| 无（default） | 否 | 否 | 缺依赖启动失败 |
| real-payment | 是 | 否 | real |
| mock-payment | 否 | 是 | mock |
| real-payment,mock-payment | 否 | 否 | 缺依赖启动失败，禁止混用 |
| observability | 否 | 否 | 缺依赖启动失败 |

如果把表达式简化成两个正向条件，最后一组同时激活时会出现两个同类型候选，Checkout 仍失败但属于歧义；若此时给 real @Primary，应用反而默默启动，破坏模式互斥。也可在启动校验中直接检查组合并给人类可读错误，而不是依赖注入异常作为唯一反馈。业务安全模式还有环境身份/目标端点/权限独立校验，不能因 Profile 名叫 prod 就信任身份。

测试（使用第三节相同 Maven 测试依赖，仅示范，未实际运行）：

~~~java
package lab.profile;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import static org.assertj.core.api.Assertions.assertThat;

class ModesTest {
    private ApplicationContextRunner mode(String... names) {
        return new ApplicationContextRunner().withUserConfiguration(Modes.class)
            .withInitializer(ctx -> ctx.getEnvironment().setActiveProfiles(names));
    }
    @Test void modesAreExclusive() {
        mode("real-payment").run(c ->
            assertThat(c.getBean(Modes.Checkout.class).mode().name()).isEqualTo("real"));
        mode("mock-payment").run(c ->
            assertThat(c.getBean(Modes.Checkout.class).mode().name()).isEqualTo("mock"));
        mode().run(c -> assertThat(c).hasFailed());
        mode("real-payment", "mock-payment").run(c -> assertThat(c).hasFailed());
    }
}
~~~

ApplicationContextRunner 验证 ProfileCondition 对 Bean 装配的行为，不会自动解析 SpringApplication 的 profile group 文档。要验证 group，使用实际应用入口及 ConfigData。若属性类通过 @ConfigurationPropertiesScan 注册，可在属性类标 @Profile；通过 @EnableConfigurationProperties 则应在启用它的配置类标 Profile（Boot 3.5 文档边界）。

### 4.2 如何组合并防止组合爆炸

~~~yaml
spring:
  profiles:
    group:
      production:
        - real-payment
        - observability
---
spring:
  config:
    activate:
      on-profile: production
payment:
  connect-timeout: 500ms
  read-timeout: 2s
~~~

启动时用 --spring.profiles.active=production 激活逻辑组合。上面 group 在非特定 Profile 的普通文档中定义；第二段通过文档激活条件提供差异值，不在该段再次设置 spring.profiles.active。active、include、group 等激活入口应放在普通文档，避免 Profile 内再递归决定启用什么的混乱。

**具体激活顺序：** 在上述普通文档再设 spring.profiles.active=mock-payment、spring.profiles.include=common，启动传 --spring.profiles.active=production。最高优先级 active 是 production（并非把 mock-payment 追加），include 加 common，group 展开为 production、real-payment、observability，同时保留 common；Mode 测试里的 Checkout 选 real。若高优先级 active 改成 mock-payment，production 组不会自动激活。include 每个属性来源可添加，不能套第2节普通 List 的“全量替换”规则；include 在 active 之前加入。group 名本身也是活动 Profile。无 active 时 default 生效，application-default 文件也可能加载；`spring.profiles.default=none` 只是将默认名称换成 none，不表示一个安全隔离策略。

若把 spring.profiles.active、include、default 或 group 写入由 on-profile 激活的文档或 application-prod 文件，则 Boot 3.5 不支持此写法，可能在 ConfigData 处理时以 InvalidConfigDataPropertyException 拒绝，避免配置激活递归。多文档顺序也重要，后激活文档可覆盖前应用文档；如第2节所述，多个 Profile 同一组内后者优先。程序化 `SpringApplication#setAdditionalProfiles` 是额外激活而非覆盖普通 active 参数，实际集合作为启动诊断输入。

这不是建议给每个环境复制所有键。公共值只定义一次；Profile 只保留差异。活动列表替换与 include 添加的意图也要区分，发布清单应记录最终活动组合，不能只记录其中一个标签。

如果有四个彼此独立的开关，每个都有开/关，理论上已有 16 种组合。团队没有时间逐个验证时，就不应声称所有组合都可用。可收敛为少数受支持的部署模式，为每种模式建立上下文启动测试；对不支持的组合在启动时校验失败。动态放量用 Feature Flag，避免不断重启应用切 Profile。

### 4.3 Secret 的环境边界

测试与生产即使使用相同镜像，也不能共享凭证。Secret Manager 是受控存储、授权、审计和轮换凭证的服务；它可以通过平台注入文件或专门客户端供应用读取。选文件还是直接拉取，要考虑启动依赖、轮换时效、权限、审计和故障时已有实例能否继续服务。

生产 Secret 不应放浏览器页面、聊天、Git 仓库或示例 YAML。环境变量也不是绝对安全容器：诊断信息、进程环境或错误采集可能泄露。挂载文件则面临文件权限、备份和更新可见性问题；应按威胁模型选择，避免“外部化=安全”的等号。

**轮换时序示例：** 3个实例 A/B/C 以 K1 创建连接客户端，Secret Manager 写 K2（假设提供方允许双密钥10分钟），平台把文件更新只改变磁盘字节。A 读到 K2但未重建客户端，B 已完成重建，C 尚未读取文件。此时撤销 K1 将使 A/C 新请求认证失败。将每批实例的凭证版本（非原值）和实际新连接认证成功作为确认条件：先启用 K2，分批重建并验证（失败则保留 K1且不扩大），在所有消费者迁移完成或隔离后才撤销 K1。若 K1 已确认泄露，安全处置可要求立即吊销，即使造成短时不可用；不能为保持可用性无限延长已泄露凭证。环境变量通常在进程创建时继承，外部修改部署对象不等于已运行 JVM 的 env 被改；文件挂载更新还取决于平台方式、读取频率和客户机重建。更多平台细节见[Secret 管理](../../06-CICD与DevOps/04-Infrastructure-as-Code与GitOps/04-Secret管理、密钥轮换与最小权限.md)，本节只解释应用消费边界。

若密钥已经提交，删除文件不能撤回历史泄露，优先吊销/轮换凭证、检查访问记录，再按组织流程处理历史。

## 5. 内部 Starter：提供可升级的默认路径

### 5.1 Starter、自动配置与版本管理不是同一件事

Starter 通常是方便引入一组依赖的入口；自动配置（Auto-configuration）负责按条件提供 Bean；BOM（Bill of Materials，依赖版本清单）负责版本对齐。三者可协作，但单独引入一个依赖包不会神奇地产生生产治理能力。

例如组织的 HTTP Starter 可以统一连接池、追踪上下文传递、指标和超时默认值。业务只声明 PaymentClient 所需配置。收益是减少各团队重复配置，也降低漏埋点风险；代价是一次默认重试或连接池策略变化可能影响大量服务，因此默认值是兼容性契约。

通常把 org-http-spring-boot-autoconfigure 与 org-http-spring-boot-starter 分开：前者包含装配逻辑，后者汇集常用依赖。不是每个小库都必须拆成两包；当存在非 Spring 使用者、可选依赖或独立测试需求时，拆分更有价值。

**依赖图与真正解析到的版本：** 假定团队发布两个虚构 artifact（不是实际中央仓库产品）：

~~~text
order-app
  ├─ corp-http-spring-boot-starter:1.2
  │    ├─ corp-http-spring-boot-autoconfigure:1.2
  │    │    └─ http-adapter:1.4
  │    └─ spring-boot-starter (version managed)
  └─ analytics-client:3.0
       └─ http-adapter:1.6
~~~

Maven 解析冲突时常按 nearest definition（离根近的声明优先，同深度按先声明顺序）选版本。这里 adapter 经 analytics 两跳、经 starter 三跳；如果没有 dependencyManagement 或直接声明，选择1.6。若组织 BOM 对 adapter 管理1.4，根项目导入 BOM，传递依赖可被管理为1.4；若分析方要求1.6新增的方法，运行可能出现 NoSuchMethodError（编译过不代表运行最终 jar 支持调用）。根应用直接声明显式1.6通常能覆盖管理默认版本。一个 BOM 不会把所有列出的依赖加入 classpath，仅供应版本约束。Boot parent 还提供插件管理等构建默认，单独导入 Boot BOM 不等价于 parent。

仅作为 POM 结构示意的依赖管理（在没有 Boot parent 的 Maven 项目；组织虚构坐标需先发布才能解析）：

~~~xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.5.0</version>
            <type>pom</type><scope>import</scope>
        </dependency>
        <dependency>
            <groupId>example.corp</groupId>
            <artifactId>corp-http-bom</artifactId>
            <version>1.2</version>
            <type>pom</type><scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>example.corp</groupId>
        <artifactId>corp-http-spring-boot-starter</artifactId>
    </dependency>
</dependencies>
~~~

BOM 内需实际管理 Starter 和 adapter 坐标，不然省略版本仍会报错。多个 BOM 管理同一 artifact 要检查 effective POM，不能假设后导入随意覆盖前一个；显式项目管理条目可用来解决冲突。Gradle 的 platform / enforcedPlatform 有自身约束/冲突规则（例如默认版本冲突处理不等于 Maven nearest），不要把两个构建工具的算法当成同一规范。

~~~bash
# 在实际有依赖的消费者实验目录执行，本文未运行
mvn help:effective-pom
mvn dependency:tree -Dverbose -Dscope=runtime
# Gradle 项目对应：
./gradlew dependencyInsight --dependency http-adapter --configuration runtimeClasspath
~~~

如果某库用 Maven optional 依赖，消费者不因传递依赖自动获得该 SDK；将必需依赖列于 Starter，将可选实现放到受 classpath condition 保护的模块。构建依赖图只能告诉“哪个 class 可用”，自动配置再决定“是否注册 Bean”，两阶段必须分开验证。

### 5.2 “允许覆盖”应该是有边界的契约

Boot 3.5 的自动配置使用 @AutoConfiguration，并通过 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports 列出配置类。类存在、属性启用等条件限制适用范围；@ConditionalOnMissingBean 让业务自定义同类型 Bean 时默认实现退让。这是主动设计的退让，不是开启同名 Bean 覆盖来碰运气。

假设业务提供 PaymentHttpClient，自定义实现必须继续遵守组织要求：TLS 校验、追踪、敏感头脱敏。可变策略与不可放开的底线要分开。通用超时默认值可以覆盖，但把证书校验关闭不能仅因“业务要灵活”而成为生产可选项。涉及强制安全策略时，除了默认配置，还需要验证、平台策略或审查，不能依赖业务永远使用默认 Bean。

属性关闭和自定义 Bean 是两个独立路径：前者表达不用这个能力，后者表达用另一种实现。禁用追踪不应顺带禁用 TLS，关闭重试不应导致整个 HTTP 客户端消失。按能力划分 Starter，避免一个“万能组织 Starter”拉入数据库、消息队列、安全和所有 Web 栈，扩大依赖冲突、启动条件与升级影响面。

**一个最小 Starter 交付契约（Boot 3.5）。** 假定组织有接口 PaymentHttpClient 和安全的默认实现 CorpPaymentHttpClient，配置属性 corp.http.enabled 控制是否提供默认实现，corp.http.read-timeout 独立于业务 payment.*。定义示意如下（接口与 SDK 实现为企业虚构类型，代码仅表达配置机制，不可直接执行；完整可编译的 AutoConfiguration/Runner 例见[前一章](01-IoC、DI、AOP、Bean生命周期与自动配置.md)）。

~~~java
@AutoConfiguration
@ConditionalOnClass(name = "example.sdk.HttpTransport")
@EnableConfigurationProperties(CorpHttpProperties.class)
@ConditionalOnProperty(prefix = "corp.http", name = "enabled",
    havingValue = "true", matchIfMissing = true)
class CorpHttpAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean(PaymentHttpClient.class)
    CorpPaymentHttpClient paymentClient(CorpHttpProperties p) {
        return new CorpPaymentHttpClient(p.getReadTimeout()); // 示例工厂
    }
}
~~~

含 SDK 直接类型引用的类应隔离到 class 条件保护的配置中（SDK 缺失时 JVM 可能在方法解析阶段报 NoClassDefFoundError；上章已详解）。autoconfigure jar 的 imports 文件含 `example.corp.CorpHttpAutoConfiguration`，Starter 的 POM 把 autoconfigure 与必要 SDK 加入消费方 classpath；配置处理器生成 spring-configuration-metadata.json 只用于 IDE/文档，条件与绑定不依赖它存在。若 imports 清单错，即使消费者解析到两个 jar、注解都写对，也不会由 @EnableAutoConfiguration 发现候选。将原 auto-config 类迁包时，Boot 3.5 支持 AutoConfiguration.replacements 记录旧全名=新全名（并更新 imports），避免既有 before/after/excludes 失效。

| 依赖/属性/已有定义状态 | 预期 Bean 装配 | 具体测试 |
|---|---|---|
| SDK 存在，enabled 缺失，无用户实现 | 一个默认客户端 | ApplicationContextRunner + AutoConfigurations.of |
| SDK 不在 classpath | 该配置不生效 | runner.withClassLoader(new FilteredClassLoader("example.sdk")) |
| SDK 存在，enabled=false | 无默认，用户实现可存在 | withPropertyValues("corp.http.enabled=false") |
| 自定义 PaymentHttpClient（有效候选）存在 | 仅用户实现，默认 Back-off | withBean(...), 检查引用身份 |
| 已有同名 String bean | 类型条件并不会因此退让，可能注册冲突 | 查同名定义，不开覆盖修补 |
| 配置启用且 read-timeout 非法 | 属性绑定/实例创建失败（需实际 CorpHttpProperties 约束） | 测试失败根因 |
| imports 资源没被打进 jar | 普通 Boot app 根本未发现配置 | 独立消费工程，启动但不显式 import；查打包资源 |

若 SDK 缺失同时业务必需 PaymentHttpClient，ApplicationContextRunner 隔离配置本身可正常启动但无 Bean，消费者反而应因缺依赖失败。不要只测 starter 单独启动便宣称业务应用可运行。

**如何保持安全底线：** 自定义 Bean 通过退让绕开默认工厂，例如直接引入自己的 SDK；不能声称 Starter 上的 TLS 默认配置仍自动应用到该 Bean。需在消费方集成测试用受控证书和测试服务器确认失败证书被拒绝、无敏感头输出，必要时由出口网络/服务认证与策略独立约束。将默认重试、连接寿命、指标命名定义为契约并测试，而非只测 bean 数量。

### 5.3 怎样升级而不让默认值制造事故

教学例子：Starter 从“支付调用不自动重试”改为“所有失败重试两次”。技术上只是默认值变化，业务上却可能重复扣款。即使请求超时，远端也可能已经完成扣款；没有业务幂等键、去重存储及结果查询，不能把超时解释为没执行。库作者应把语义变化当作行为兼容性变化，发布迁移说明，必要时用显式 opt-in 方式引入。

具体变更：1.2 中一次 submit(orderId=42) 最多调用支付一次；1.3 默认 retry=2 意味着最多额外尝试两次，总计3次。若第一次 100ms 已扣款、响应在网络中丢失，调用方 2s 抛超时，然后第二次无幂等键再次扣款；即使最终 HTTP 200，账本可能已有两笔。若用同一商户+订单幂等键且支付方在与扣款一致的边界持久去重，后续请求才有机会取得原结果或等待同一结果。无此协议时超时为 UNKNOWN，应查单/对账，不能盲目自动重试。连续故障下100个请求每秒→最多300次 outbound attempts/s（不计上层重试），比仅改一个默认值严重得多。将新功能默认禁用、明确 opt-in、限制总 deadline，然后用可控测试服务器模拟“提交成功但响应丢失”验证；不对真实资金试验。

升级验证至少覆盖：类路径缺失时不装配、不启用时不装配、默认只产生一个实现、自定义实现能退让、非法属性会失败、关键指标与敏感字段处理仍有效。ApplicationContextRunner 是启动小型应用上下文的测试工具，适合验证这些条件；端到端网络行为仍需真实客户端与测试服务器验证，容器能启动不等于重试和超时正确。

配置元数据可让 IDE 提示属性和说明，但不是运行时校验。BOM 统一版本也不保证协议和行为兼容。应给 Starter 版本建立支持矩阵，选择代表性服务灰度，观察错误率、延迟、连接占用和重复请求，再逐步推广。升级影响面（Blast Radius）由依赖该库的服务数量、共享基础设施压力和行为变化共同决定，不是只看改了几行代码。

## 6. Actuator：管理能力的可用性与安全边界

### 6.1 端点不是普通“调试接口”

Actuator 提供健康状态、指标、构建信息以及运行诊断。health 适合健康判断；metrics 用于查看某项测量；info 可输出受控构建信息；env、configprops 用于配置诊断。它们面向运维和平台，而不是让业务调用方依赖其内部结构。

“端点存在”“通过 HTTP 暴露”“请求者被授权”“返回内容脱敏”是四件事。Boot 3.5 的 access 属性控制端点操作可用范围；exposure 控制 HTTP/JMX 等通道是否暴露；Spring Security 负责身份与权限；show-values 等设置控制部分返回值可见性。任何一层都不能代替其他层。

以下是管理能力收敛示例，假设使用 Web 应用与 spring-boot-starter-actuator：

~~~properties
management.server.port=9091
management.endpoints.access.default=none
management.endpoint.health.access=read-only
management.endpoint.info.access=read-only
management.endpoints.web.exposure.include=health,info
management.endpoint.health.show-details=never
management.endpoint.env.show-values=never
management.endpoint.configprops.show-values=never
management.endpoint.health.probes.enabled=true
management.endpoint.health.probes.add-additional-paths=true
~~~

9091 只是示例端口，必须在 Service、Ingress、防火墙与身份策略上限制来源；换端口不会自动形成隔离。env/configprops 在该例中未开放，show-values=never 是额外的显式意图。info 也需要审查，不要发布内部仓库地址、密钥或不必要的基础设施细节。

Boot 3.5 默认只通过 HTTP/JMX 暴露 health，但不要把默认暴露范围当作永久组织策略。写出白名单并在升级时检查更可控。heapdump、线程、Bean 清单等诊断能力可能包含内存数据、代码路径和拓扑，临时开放要有期限、授权、审计和撤销步骤。对值进行 Sanitization（脱敏）也不等于响应完全无敏感信息，属性名和来源可能暴露内部设计。

**从 endpoint 定义到 HTTP 路由。** Boot 的 web endpoint 发现器读取可用 Endpoint 及其操作，根据 ID、base path 和参数建立映射；开启 actuator 依赖不等于任意 URL 存在。自定义 `@Endpoint(id="labstatus")` 的 `@ReadOperation` 通常映射 GET，`@WriteOperation` POST，`@DeleteOperation` DELETE（若支持对应暴露技术）；`@Selector` 参数可参与路径。例如 loggers 的 GET /actuator/loggers/ROOT 是读当前日志级别，POST 同路径可改变级别（会影响生产日志量和敏感内容，本文不执行写操作）。access=read-only 只允许读操作，不是把请求身份变成只读角色；none 会使 endpoint 不可用，通常连相关自动配置 Bean 都不注册。max-permitted 是全局上限，覆盖单端点更宽的设置。

| Boot 3.5 配置变更（假设依赖齐全） | 结果 |
|---|---|
| access.default=none、health.access=read-only、include=health,info | health 可映射，info 未 opt-in，不会仅因 include 就可用 |
| info.access=read-only + include=health,info | info 可映射，但访问仍取决于安全链 |
| 再加 web.exposure.exclude=info | exclude 优先，HTTP info 无映射；JMX 是否可访问另看 JMX 配置及启用状态 |
| endpoint.loggers.access=unrestricted、max-permitted=read-only | 即使 loggers 被暴露，修改日志的写操作也被全局上限禁止 |
| 把 base-path 改 /manage | 常规路径随之变 /manage/health；附加主端口 /livez 是另一个映射 |
| endpoint.env.access=read-only 但不将 env 暴露 | 仍无法经 HTTP 取得 env；不是授权失败，与 show-values 无关 |

Boot 3.5 控制端点可用性用 access（升级旧版 enabled 配置要核对版本），HTTP/JMX exposure 是独立维度；JMX 还需要 JMX 支持本身启用及访问控制。若设置管理独立端口9091，则常规管理路径在该 port，`management.server.address` 可在端口独立时绑定受控地址（如只允许本机 agent 的127.0.0.1），不是任意网络集群都适合 loopback；Kubelet 若访问 Pod IP 就无法访问那个 loopback 端口。端口没有加密/认证的魔法，需限制 Service/Ingress/防火墙与身份。

当端点不可用时，未匹配 URL 的请求可能被通用安全链先拒绝（401/403），也可能到 handler 后404；仅看1次匿名404/401不能确定 access/exposure 的具体原因。授权用户也需测试端点布尔可用性、响应内容，而非仅凭HTTP码做全链判断。

### 6.2 自定义安全链时最容易遗漏什么

当应用已有 SecurityFilterChain，不能继续假设 Boot 会替自己补全 Actuator 保护。应为管理请求明确设计匹配范围和权限，并保证其余业务请求有另一条覆盖规则。只创建“匹配管理端点”的安全链，可能留下未被任何链保护的路径。

例如允许平台匿名探测最小健康响应，但 info 需要运维角色；对管理端点设置更高优先级匹配，再为业务流量设置完整认证授权。若在主业务端口开放 /livez、/readyz，也要单独考虑这些路径，它们不能只靠 /actuator/** 规则推断得到保护或放行。必须通过实际请求验证匿名、普通用户、运维三类访问结果。

**可操作的 Servlet 示例：** 在第三节工程的独立副本中增加 `spring-boot-starter-web`、`spring-boot-starter-actuator`、`spring-boot-starter-security` 三个依赖（Boot parent 管理版本），采用6.1配置，另在 src/main/java/example/ManagementSecurity.java 放入以下配置。使用受控身份来源提供普通用户和 OPS 角色；最小教学运行可用 Boot 默认 UserDetailsService，设置用户名、角色 OPS、通过环境变量注入临时密码（非生产凭证），实际业务要改独立授权规则。代码只展示只读管理和探针隔离，剩余请求在实验中全部拒绝，不是应用的完整鉴权实现。

~~~java
package example;
import org.springframework.boot.actuate.autoconfigure.security.servlet.EndpointRequest;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;
import static org.springframework.security.config.Customizer.withDefaults;

@Configuration(proxyBeanMethods = false)
public class ManagementSecurity {
    @Bean @Order(1)
    SecurityFilterChain management(HttpSecurity http) throws Exception {
        return http.securityMatcher(EndpointRequest.toAnyEndpoint())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to("health")).permitAll()
                .anyRequest().hasRole("OPS"))
            .httpBasic(withDefaults())
            .build();
    }

    @Bean @Order(2)
    SecurityFilterChain application(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(auth -> auth
                .requestMatchers("/livez", "/readyz").permitAll()
                .anyRequest().denyAll())
            .httpBasic(withDefaults())
            .build();
    }
}
~~~

第一条链通过 securityMatcher 限定范围，管理链接和可用端点优先；第二条没有 securityMatcher，兜住其余请求。授权规则 requestMatchers 不是同义于 securityMatcher。SecurityFilterChain 自定义后 Boot 的默认 actuator 安全自动配置会退让；若删除第二条，未匹配第一条请求的保护就不能靠 Boot 补全。WebFlux 需要 SecurityWebFilterChain + ServerHttpSecurity + 对应的 reactive EndpointRequest API，不照搬上面的 Servlet 类型。具体上下文/匹配器及鉴权细节见[Spring Security](05-Spring-Security、OAuth2、OIDC与方法级鉴权.md)。

给定 port 8080 + 9091 且允许本机两个连接，读者在隔离环境实际验证。以下均为**预期**，未在本环境执行；健康组状态假定为 UP，身份库已配置 OPS/普通身份，HTTP Basic 在本机非生产实验使用，生产经 TLS 和真实认证。

~~~bash
curl -i http://127.0.0.1:9091/actuator/health
curl -i http://127.0.0.1:9091/actuator/info
curl -i -u ops http://127.0.0.1:9091/actuator/info
curl -i -u viewer http://127.0.0.1:9091/actuator/info
curl -i http://127.0.0.1:8080/livez
curl -i http://127.0.0.1:8080/readyz
curl -i -u ops http://127.0.0.1:9091/actuator/env
~~~

`curl -u ops` 会提示输入密码，避免在命令参数中留真实凭证；只有 ops 已注册且 ROLE_OPS 才能通过。viewer 若未建立身份会401而不是权限拒绝。验证表：

| 请求 |预期|
|---|---|
| 9091 health 匿名、状态 UP | 200，最小 status，不返回 details |
| 9091 info 匿名 | 401（HTTP Basic challenge） |
| 9091 info OPS | 200（可能为空 JSON），未授权普通身份则403 |
| 8080 livez/readyz 匿名 | 就绪/存活状态确定200或503等；不是所有阶段都能连接 |
| 9091 env 即使 OPS | 未映射，不能得到 env 内容；因兜底链可能403，非必404 |
| 8080 普通业务未授权 | 实验兜底拒绝，生产改为完整业务政策 |

还需通过实际入口从未受信网络请求 9091 验证不可达，以及确认 ingress 不把 /livez 等转发给无关客户端。分别校验安全链选择与路径，而不是凭端口猜。

对 env/configprops，show-values=never 保持值隐藏（通常 `******`）；when-authorized 还需合适 endpoint roles 及认证授权，未配置 roles 时所有已认证身份可能被视为授权显示值；always 会改变值可见性，不会自动放开 HTTP endpoint。不要通过开 always 排查密钥。JMX 与 HTTP 的身份机制不同；也要审查返回的属性名和 origin、响应缓存及诊断存档。heapdump、logfile 不因 env 脱敏就变安全。

不要为了让一个写端点返回成功而全局关闭 CSRF（跨站请求伪造保护）。浏览器带 Cookie 的会话可能被恶意页面利用；应按具体认证方式、客户端类型和端点隔离设计保护。管理写操作本来就比只读诊断风险更高，能不开放就不开放。对于 WebFlux，应使用相应的响应式安全链 API，不能复制 Servlet SecurityFilterChain 代码假设可用。

### 6.3 Metrics 是测量，不是可靠性结论

计数器（Counter）累计发生次数；计时器（Timer）记录请求数量和耗时分布；仪表（Gauge）观察某时刻值，如连接池占用。只看平均延迟会掩盖慢请求，应结合尾延迟、错误率、流量与资源饱和度判断。metrics 端点用于诊断，不等同于已把指标持续存储、告警和展示。

Prometheus 采集需要相应 Micrometer registry 依赖并受控暴露 prometheus 端点；只打开 metrics 不会自动建立采集链路。标签（Tag）是按维度区分时间序列的键值，如通道类型或结果分类。把订单号、用户 ID、完整请求 URL 当标签会造成高基数：每个独特组合都可能新增序列，消耗应用和监控存储资源。身份信息应放在受控日志或追踪上下文，指标保留有限分类。

监控本身也有成本。高频昂贵健康检查、无限维度和过多管理请求都可能挤占业务资源。指标必须服务于具体判断，例如“支付超时增加是否伴随连接池等待增长”，而不是收集越多越好。

**一次 Micrometer 记录是怎样变成观测的？** MeterRegistry 存储 Meter 的 identity（名称加标签集合），Boot 自动装配 Spring 管理的 registry，Actuator metrics 读取其中数据。向 registry 注册相同 name/tags 会复用对应 Meter（同 ID 类型冲突/标签差异需按 registry 规则处理），不是每请求自动创建一个独立 Counter。代码（片段，假设依赖 actuator、普通业务对象持有 registry）：

~~~java
Counter approved = registry.counter("payment.attempts", "result", "approved");
Counter timeout = registry.counter("payment.attempts", "result", "timeout");
Timer paymentLatency = registry.timer("payment.latency", "channel", "standard");
AtomicInteger inFlight = new AtomicInteger(0); // 必须由长寿命组件持有强引用
Gauge.builder("payment.inflight", inFlight, AtomicInteger::get).register(registry);

// 每次实际 attempt 完成时按分类 increment；仅用于教学记录固定样本
approved.increment();
paymentLatency.record(Duration.ofMillis(100));
timeout.increment();
paymentLatency.record(Duration.ofMillis(900));
~~~

输入两次 attempt（100ms成功、900ms timeout），Counter approved=1 timeout=1，Timer count=2、totalTime=1s、平均500ms；Gauge 是访问时的当前数量而非所有历史值，若两请求都退出后读 inFlight=0，并不能说明没有出现过并发；如 T1/T2 都开始后读是2，完成一项后是1。真实代码应在 finally decrement 并确保每次开始/完成配对。Counter 进程重启清零，监控应根据区间增量/速率处理 reset；Timer 已有计数，不要无意双计。max、percentile 等统计可能是时间窗口值，启用 histogram/percentile 由 registry 与配置决定，并非默认就有准确 p99；服务端直方图估计值与精确样本分位数不同。

在6.1白名单**显式新增** metrics/prometheus 的 read-only access 与 web include，同时将相应服务身份授权（上述 OPS 是教学管理角色），并添加 `io.micrometer:micrometer-registry-prometheus` 依赖。预期观察（未执行）：
- GET /actuator/metrics/payment.attempts?tag=result:approved 查询计数 Approved；URL tag 编码按实际客户端。
- GET /actuator/metrics/payment.latency?tag=channel:standard 取 count、total-time 等可用 statistics（metrics JSON 单位依 meter）；不传 tag 时可能聚合多个标签，不能把聚合均值当某通道均值。
- GET /actuator/prometheus 得到 exposition 格式样本，Prometheus server 还要配置独立 scrape target、身份、TLS、周期和留存策略，并在监控端建立 rate/histogram_quantile 等查询。仅开启端点不产生历史数据，更不会自动告警。
- Timer name 在 Micrometer registry 用点分隔，Prometheus 导出会规范化名称及单位、产生 count/sum 等系列；不要拿 /metrics 内部名称直接作为 PromQL 指标名。

配置示例（选用3.5的属性模型）：

~~~properties
management.endpoint.metrics.access=read-only
management.endpoint.prometheus.access=read-only
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.metrics.distribution.percentiles-histogram.payment.latency=true
management.metrics.distribution.slo.payment.latency=100ms,500ms,2s
~~~

Histogram bucket 是累计阈值计数，假设只演示阈值100ms/500ms/2s/+Inf，样本100ms、900ms 对应累积1/1/2/2；可按实例累加桶做近似分位，不能直接把每实例p99取平均。实际开启 histogram 后 registry 可能发布额外默认 buckets，数量与实现/配置有关。

**高基数有可算的成本。** 4个 channel × 3种 result × 20个 instance=240种 meter ID/实例标签组合（每实例12个），若某 Timer 每组合导出20个 bucket 加 count/sum（教学假设），监控侧约240×22=5280条时间序列；若再引入每实例10,000个 orderId 且均组合出现，则数量上界增长约10,000倍。即使组合稀疏，每个独特 orderId 仍可产生新序列，指标很难做统计。可通过有限枚举将未知值归入 other，在 Boot 中注册 `MeterFilter.maximumAllowableTags("payment", "channel", 4, MeterFilter.deny())` 约束防御上限（超过时相应 meter 被拒绝，不是自动聚合为 other；需记录监控完整性）。不要将秘密或 PII 作为 tag。业务事件详情进入有权限的日志/trace；分布式监控设计详见[Metrics、Tracing 与告警](../../05-微服务架构/05-服务治理与可观测性/02-Metrics、Tracing、OpenTelemetry与告警设计.md)。

## 7. Liveness、Readiness 与启动：探针执行的是处置策略

### 7.1 三种信号对应三种动作

Liveness（存活性）回答“这个进程是否已经坏到需要重启”。Readiness（就绪性）回答“这个实例现在是否应该接收新流量”。Startup Probe（启动探针）给慢启动应用独立的启动容忍窗口，避免应用尚未完成初始化就被存活探针杀死。它们不是同一份“所有依赖是否正常”清单。

**状态信号由谁产生？** Boot 的 ApplicationAvailability 提供进程内状态 LivenessState.CORRECT/BROKEN、ReadinessState.ACCEPTING_TRAFFIC/REFUSING_TRAFFIC。Context 刷新和 Runner 完成等应用事件更新状态；Actuator 的 LivenessStateHealthIndicator/ReadinessStateHealthIndicator 将它们映射到 health group 的 Health。健康组件 `HealthIndicator#health()` 可返回 UP、DOWN、OUT_OF_SERVICE、UNKNOWN 等，聚合器按严重程度合并组内状态；Boot 3.5 默认 DOWN 与 OUT_OF_SERVICE 映射HTTP 503，UP和没有特殊映射的 UNKNOWN 通常200（修改自定义 HTTP status mapping 时须保留必要默认项，否则改变语义）。具体 detector 与平台动作是独立的层：

~~~text
业务状态（本地资源、ApplicationAvailability）
  -> HealthIndicator / HealthContributor
  -> HealthEndpoint 的 liveness/readiness group 聚合
  -> HTTP status + 安全控制的 JSON
  -> kubelet 探针（HTTP 200–399 成功，或连接/超时失败）
  -> 按阈值采取 restart / Ready=false / startup gating
  -> EndpointSlice 和入口路由变化（传播有延迟）
~~~

状态 JSON 的字符串并不是 kubelet 解析字段；HTTP 成功/失败才是常规 HTTP 探针判据，因此误把所有健康状态映射200或登录302都可能误报。应让探针直达真实端点、无认证重定向，按组控制信息披露。

Boot 的探针健康组分别暴露 liveness/readiness 状态；上节配置让主端口也提供 /livez、/readyz。将主端口纳入检查，是为了减少“管理端口活着，但业务监听端口或连接池已经不可用”的盲区。不过 HTTP 健康成功依然不能证明每个业务路径正确，仍需真实流量指标与合成业务检查。

Kubernetes 探针参数示意如下，假设主业务端口为 8080：

~~~yaml
startupProbe:
  httpGet:
    path: /livez
    port: 8080
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 24
livenessProbe:
  httpGet:
    path: /livez
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 2
~~~

这是 Pod 容器规范中的片段，不是 application.yaml。启动探针大致给出 5×24 秒的失败预算，实际受请求耗时和调度影响；成功后才交给其他探针。参数应根据真实启动分布与恢复目标调整，而不是复制数字。存活探针误报会重启进程，丢失正在处理的请求并引入冷启动，因此阈值不能只追求最快。

**逐步推演：** 假定 t=0 开始启动，启动探针每5秒一次，t=0,5,...,50 为示意实际调度点，t=50 Context 刷新完成，Runner 还需10秒。Web 监听在 t=50 起能正常响应健康路径，未完成之前 HTTP 不可连接。第11次 startupProbe 成功时：

| 时间 | Boot 内部 L/R | HTTP | kubelet 动作 |
|---|---|---|---|
| 0–45s | BROKEN / REFUSING | 连接失败 | startup 累积10次失败，低于24；另两探针被 gate |
| 50s | CORRECT / REFUSING | livez=200，readyz=503（假定已可访问） | startup 成功，liveness/readiness 开始；还未接正常服务流量 |
| 60s | CORRECT / ACCEPTING | 两端点200 | 下次 readiness 成功后可进入 Service 就绪地址 |
| 100s 本地索引损坏 | CORRECT / 组的自定义检查 OUT_OF_SERVICE | livez=200，readyz=503 | 假定100/105s连续失败，第2次后 Ready=false，不会因此重启 |
| 125s 索引恢复 | CORRECT / 组UP | 两端点200 | readiness 默认成功阈值1次恢复 Ready（再传播到入口） |

Startup Probe 一次成功后不再检查本次容器；下次重启重新开始。若启动直到120秒仍没有任何成功，假定t=0开始的第24次失败在115秒附近（受 timeout 和调度影响），kubelet 可能终止并重启容器。Startup Probe 的 5×24 秒是近似预算，不是精确 SLA。若 liveness 连续3次失败（例如 t=200,210,220s），通常触发该容器重启；中途成功清除连续失败计数。若 readiness 失败仅一次，阈值2时不会立即摘流。探针超时、连接失败和HTTP非成功状态都会计入相应失败；生产要实测启动分布、业务主端口和实际网络路径。

### 7.2 数据库宕机为什么不应让所有实例重启

若 Liveness 每次都连数据库，数据库短暂故障会让全部实例不健康。编排器随即重启它们，重启后又一起建连接、加载缓存，进一步压垮数据库；共享依赖故障被放大成应用重启风暴。进程重启不能修复共享数据库，因此信号与处置手段不匹配。

Readiness 是否包含数据库要按业务决定。若实例离线也能返回缓存查询、接收可持久排队请求或提供降级能力，全部摘流量会让这些能力一起消失。若任何请求都必须访问数据库，可选择将数据库纳入 readiness，但要明确所有实例同时未就绪时，入口如何失败、如何限流、恢复时怎样避免连接洪峰。Boot 不会替业务自动选出正确依赖清单。

**把必要的本地状态接入 readiness 而不改变 liveness：** 默认探针组仅包含可用性状态检查，不自动把 DataSource 和所有外部指标加入。定义一个轻量检查（示意，无远端IO）并显式加入 readiness 组：

~~~java
// 片段：owner 组件维护 localRouteIndexReady（AtomicBoolean，初始 false）
@Bean("routeCache")
HealthIndicator routeCacheHealth(RouteState state) {
    return () -> state.isReady()
        ? Health.up().build()
        : Health.outOfService().build();
}
~~~

~~~properties
management.endpoint.health.group.readiness.include=readinessState,routeCache
management.endpoint.health.group.liveness.include=livenessState
~~~

假定 Runner 完成、ReadinessState 接流，但本地索引未完成，则 readiness 聚合 OUT_OF_SERVICE/503（没有自定义聚合与状态映射），liveness 仍UP/200。成功加载完整索引、校验后原子切换不可变对象并标记 ready，下一次探针转UP。如果 routeCache 指标 Bean 未注册，默认健康组成员校验可能使启动失败：这可帮助发现配置拼错而非默默探测不存在的对象。若使用健康组校验禁用开关，也需要明确成员策略。不要通过在生产暴露一个无认证写接口任意切换该状态；测试可在隔离环境直接设置模拟状态。

数据库故障场景：8个实例，每个连接池上限20，DB 容量160连接（教学假设）。把 db 加到 liveness，在共享 DB 宕机时所有实例每10s探测，3次失败后接近同时重启；恢复时最多同时尝试建立160个连接，同时可能有其他应用争用。重启不修共享 DB，可能制造连接洪峰。若 db 只加入 readiness，8个实例都可能 Ready=false，Service 选不到可用 endpoint，客户端可能遇到拒绝/连接失败，具体 ingress 才决定是否返回503；不是所有请求必定收到应用503。若服务还能提供缓存查询，保留 readiness，针对扣款 endpoint 快失败/有限排队且明确业务状态比全摘更适合；若任何新请求都需 DB 并且不希望占资源，则可摘流，但应设计限速恢复。将共享外部故障只报总 health/业务告警（非 liveness）即可区分检查与处置。

对某个实例独有的损坏，例如本地必要索引未加载，就绪性通常更适合阻止该实例接流量。探测代码应有短超时、有界资源，避免“健康检查在业务线程池排队，排队导致更多检查超时”的反馈回路。昂贵依赖检查可有短期缓存或独立频率，但要说明最大状态滞后，不可为追求便宜缓存到看不见事故。

### 7.3 启动完成与优雅退出也有竞争窗口

实例创建成功不代表可以扣款。必要密钥、路由与客户端初始化完成后才能就绪；把沉重预热工作放到后台，却提前宣布 Ready，会让首批请求承担初始化失败。

退出时先停止接收新流量，再为在途请求提供有界完成时间，最后关闭连接和线程池。摘流量并非瞬间传遍所有负载均衡层，仍可能有请求到达，因此必须协调容器终止宽限期、入口摘除延迟和应用优雅停机时间。支付请求若在关闭中超时，仍需凭幂等键查询结果，不能因客户端断连就判断未扣款。

**关闭时序与预算：** Boot 3.5 web 应用默认支持优雅停机，显式配置 `server.shutdown=graceful` 可记录设计意图，`spring.lifecycle.timeout-per-shutdown-phase=20s` 是每个生命周期阶段的等待上限，不是整个进程严格20秒。收到 SIGTERM/Context close 后，应用发布 readiness refusing，Web server 开始停止接纳新请求并等待在途请求，随后其余 Lifecycle 和 Bean 销毁；不同 embedded server、长连接行为不同。Kubernetes terminationGracePeriodSeconds 从终止开始计算，若有 preStop hook，其时间也计入；超时后强制终止，不能只把宽限期配20秒等于 Boot 一个 phase。

举例：宽限期45秒、preStop 5秒（协调入口摘除，非保证传播总是结束），Web graceful budget20秒、其它关闭阶段预算10秒、预留10秒。t=0 EndpointSlice 进入终止/入口开始传播、preStop 开始；t=5 SIGTERM，Web 拒绝新接纳并等待；t=8 返回一个原有请求；t=25 仍卡住的调用超出 Web 阶段等待，继续关闭其它资源；若 t=45 未结束可能 SIGKILL。注意并行控制面事件的具体先后不保证，部分已建立连接/入口缓存可继续送入请求；需要实际联调而非只按 preStop sleep 推断零请求。将 terminationGracePeriodSeconds 改10秒，t=5后仅余5秒，Boot 声称允许20秒也无法完成，平台截止会更早。给在途扣款使用幂等键，并保留未知结果供查单；关闭不保证任意业务都提交或回滚。

健康状态是平台决策的一部分，不能替代业务一致性。一个健康的进程也可能执行重复扣款；一个未就绪实例也可能还有合法在途事务需要完成。两者在推理上要分开。

## 8. 配置治理与动态变更：把一次改值当成一次发布

### 8.1 一份能落地的配置契约

对每个关键键，至少描述类型与单位、允许范围、默认值、是否必需、负责人（Owner）、敏感级别、何时生效、是否可动态修改以及回滚方式。Schema（配置结构契约）不是只验证 JSON 能解析，而是约束有效业务状态，例如“读超时不得超过请求剩余预算”。

示例契约：payment.read-timeout 是 Duration，显式带单位，生产范围由延迟预算确定，Owner 为支付集成团队，非 Secret，修改后通过滚动重启生效，不支持直接运行时改写连接池。把“重启生效”写清楚比提供一个看似动态但实际不更新客户端的界面更可靠。

审计记录谁、何时、为何、从哪版改到哪版、审批/事故关联与目标实例范围；不要把 Secret 明文放进 diff。发布前用目标代码版本校验配置，灰度后观察请求与资源指标，失败时恢复兼容版本。对超时、连接池、限流这类可引发负载变化的键，还需评估共享服务承受能力。

### 8.2 为什么修改配置中心不等于原子切换全系统

Spring Boot 本身不保证任意配置实时刷新。外部配置系统通知、重新绑定、客户端重建与连接排空属于额外机制。文件更新可能只发生在磁盘；环境变量一般需要新进程；旧连接池可能继续持有旧值。选型前必须逐项说明从发布到消费者使用的路径。

**本地快照的对象身份与版本变化：** 初始 Snapshot(v10, endpoint=A, credential=K1, timeout=2s) 存在 AtomicReference。请求 R1 先获取 v10；配置通知更新为 v12(B,K2,3s)，验证通过后 CAS 替换；R2 读取 v12；另一个线程稍后送 v11(C,K3,3s)，比较版本发现11<=12，拒绝。R1 一律使用 v10 对象，R2 一律使用 v12，不能在同一支付操作中把 endpoint 读自 v10、key 又读自 v12。如果先 get() 取 endpoint，另一个 get() 取 credential，即使每次读取原子也能得到 A/K2 的不合法组合。Rollback=v13(A,K1,2s) 才是满足单调性的回退；若 K1 已撤销则不能选回退内容。

若必须动态更新，应把一组相关值做成不可变快照，附单调版本，完整验证后原子替换引用。处理单个请求时只读一次快照，避免先读到新版地址、再读到旧版密钥。并发更新时要防止迟到的旧版本覆盖新版本，且失败更新应保留上一个有效快照并告警。

下面是准确的本地更新伪代码（真实 Java 实验见12节）。一个版本的所有字段不变，先校验整个候选，再 CAS；失败时重新读取当前版本，不能直接重试覆盖同一 old 引用：

~~~java
boolean update(Snapshot candidate) {
    validate(candidate); // 任何字段不合法抛异常，不触动现值
    for (;;) {
        Snapshot old = ref.get();
        if (candidate.revision() <= old.revision()) return false;
        if (ref.compareAndSet(old, candidate)) return true;
    }
}
// 业务单请求只在开始读一次 ref.get()，后续使用其局部引用
~~~

AtomicReference 的 CAS 是针对此进程 reference 的条件更新，保证读到某个已发布不可变对象；不同进程的 CAS 各自独立，不能当分布式事务。若多个更新候选在相同 version 内容不同，应将冲突告警并拒绝，而不是悄悄把同版本当正确；配置控制面最好由线性可验证的 revision/hash 标识。真实 Secret 不放 record 默认 toString 中；实验仅使用无敏感性的虚构值。

替换 Java 引用只保证本进程的切换，不保证所有实例同时看到新版，更不保证 HTTP 客户端或连接池跟着更新。资源型对象通常要先构造并验证新客户端，再切流量，旧客户端等在途调用排空后关闭；不能替换瞬间把正在进行的支付连接全部切断。全局策略需要兼容新旧并存窗口，若要求严格同时生效，就应重新审视控制面与执行协议。

**资源替换比数据引用多一步。** 假设 v10 对应连接池 P10 有2个 in-flight (R1、R2)，构造 P12 失败（TLS 参数错）时不能把 ref 指向 v12，因为数据正确而客户端不可用；关闭未发布 P12 保留 P10。若 P12 完整构造+测试成功，将“快照+客户端句柄”作为一个对象发布；新请求取 P12，R1/R2 仍持有 P10。需要通过受控租约（引用计数/读写锁）保证“取得旧句柄并计入在途”与“撤下旧句柄并确认无人使用”无竞态；简单 get 后才 increment 可能刚好被更新者关闭旧对象。可以用同一锁保护 acquire/swap/release 三个状态转换，执行 I/O 时不持锁；swap 置旧句柄为 retiring，仅在 count=0 时关闭；超过明确排空截止则按取消/未知结果路径处置，不无限留旧池。CAS 输给更高版本时应释放未发布候选资源；被多个更新交错覆盖也不能泄漏客户端。若硬要求全球同一时刻切换，普通通知+本地 CAS 不足，需要中心化请求路由/显式 epoch gating 等额外协议；不在本章展开整个配置中心实现。

回滚也不是简单把版本号减小。如果使用“只接受更大版本”的消费者，应发布一个更高版本、内容恢复为旧策略的新修订，避免被防倒退逻辑拒绝。回滚前也要检查旧目标是否仍然可用，例如旧凭证已经吊销就不能恢复它。

### 8.3 Feature Flag 与普通配置为什么分开治理

普通配置通常描述部署能力和稳定参数；Feature Flag 控制是否对某类请求启用新行为，可能按用户、租户或比例分流。它需要稳定分桶、观测与生命周期。例如按用户稳定哈希分 5% 流量，比每次随机抛硬币更容易让同一用户保持一致体验，也便于比较实验结果。

开关关闭不一定能逆转已写数据。若新流程写入旧版本无法理解的状态，关开关后旧流程可能读失败。发布前应先做兼容写入或明确数据迁移/补偿方案。支付“切备用通道”也不是纯布尔问题，处理中订单必须保留原通道关联以便查单和退款。

具体稳定分桶：将 `flagKey + ":" + tenantId` 用固定、跨实例一致的哈希算法与规范 UTF-8 输入映射为 bucket 0..9999（例如取 SHA-256 前32位无符号整数，再取模10000，固定算法而非随进程变化的随机种子）。假设租户 A bucket=123，B=780，C=8000；5% rollout 允许 bucket<500，只有A；10% bucket<1000，A/B，A 不会随机退回旧流程；关闭（阈值0）所有后续请求旧路径，但已经写入新状态的订单仍需按持久化的 flowVersion/支付通道查单。如果把 tenantId 换为 requestId，同一租户的每次请求可能落不同版本；若需要同一用户稳定体验就不合适。对仍在途的支付，一次请求快照该 Flag 决策，全流程保留通道；不要在每次重试重新评估而导致跨通道重复扣款。模拟桶号是教学输入，不是声称实际摘要计算值。

每个开关要有 Owner、默认行为、配置服务不可达时的策略、到期时间和删除计划。安全开关与实验开关的失败默认值可能不同，必须基于业务风险选择；不能统一假设“连不上配置中心就全部开启”。过期开关留在代码里会形成大量未验证路径，应在稳定后删除，而不是永久累积。

## 9. 综合事故推演：配置正确、发布安全、故障可解释

教学场景：团队把支付超时从 2s 提高到 10s，希望降低超时错误，同时升级了带自动重试的新 Starter。注意3节严格校验上限5s，此配置在正确启用校验的应用应启动失败；假设此次受影响的旧代码未实施该领域约束或新 Starter 拥有另一个未验证的 read-timeout 参数，才会跑进以下事故，不能在同一严格模型中矛盾地宣称10s被接受。

设 10个实例，每实例线程/连接各20个（总200个并发槽），到达率100次/s 平均每个100ms时，Little's Law 在稳定期估算平均在途=100×0.1=10。故障时假设20%的请求受下游慢影响，其他80%保持100ms，原策略慢请求每次等待2s、无重试：近似平均耗时0.8×0.1+0.2×2=0.48s，平均在途48。改10s并自动重试2次（同一慢请求三次都耗10s，暂不计队列/退避）：所需在途约100×(0.8×0.1+0.2×30)=608，超过200容量；这是给定负载条件下的**需求量估算**，系统已不稳定时不能说现实测得608并发。最多只执行200，剩余等待/拒绝、入口deadline到期或丢请求；若无界队列内存继续增长。实际支付尝试率理论需求80×1+20×3=140/s，故障可能使请求在排队时已被取消，真实速率以计数和窗口为准。若入口总截止3s，重试应尊重它而不是让后台工作30s继续耗资源；取消客户端也不能证明远端未扣款。

发布后可观察错误率一度下降（部分慢请求等待成功），同时连接活跃/等待和尾延迟上升、重复支付风险上升。用 metrics 的 attempt/业务请求计数区分放大，不把示例数字当实测。

第一步不是继续加线程。超时放长使每个失败请求占用资源更久；自动重试又放大下游请求数。如果输入到达率近似不变，平均在途量随平均处理时间上升，这是排队积压的基础原因。应对照请求量、等待时间、活跃连接、超时阶段和重试次数，确认究竟是连接池等待还是远端处理慢。

第二步控制影响面：暂停扩大发布，按已验证方式恢复不自动重试的兼容版本或配置，入口限流/降级保护下游；对结果未知的订单按幂等键与通道流水核对，不能直接再扣一次。若历史调用没有幂等支持，需要进入对账和补偿流程，而不是宣称一次技术回滚就修复了资金状态。

第三步修复发布体系：把总请求预算纳入配置校验；重试仅针对可证明安全的失败与业务操作，设置次数、总截止时间和随机退避；Starter 行为变化有迁移说明和灰度；配置版本与库版本一起记录。对退避的解释是让重试在时间上分散，随机抖动避免所有客户端同时再次冲击，不是让失败无限拖延。

第四步修复探针：如果这次下游慢触发数据库/支付健康探测失败，不应因此令 Liveness 重启所有服务。保留本进程故障检测，Readiness 按实际降级能力决定，配合业务告警。最后复盘用户影响、重复扣款修复结果和配置来源，确保不是只把监控曲线恢复为绿色。

这个推演体现架构判断：参数可以降低单次超时概率，却提高资源和下游压力；通用库可以减少重复劳动，却放大错误默认值；健康检查可以加速恢复，却也能触发错误恢复动作。选型与变更都要说明收益之外的代价。

## 10. 面试完整回答与深入追问

以下均为本章设计的面试练习题，不是任何公司的官方真题。先给出结论，再用操作过程、反例和条件变化说明依据。

### 10.1 “你怎样管理多个环境的 Spring Boot 配置？”

可表达的回答：“我会让同一构建产物晋级到不同环境，把地址、容量参数与 Secret 外部化，同时为关键配置建立类型、单位、范围和跨字段校验。部署记录代码、依赖和配置版本；明确哪些键重启生效，哪些支持受控动态切换。Profile 用于有限的装配模式，而不是复制整套配置。发生覆盖冲突时，我会追踪最终 PropertySource 和实际消费者，不只检查 YAML。生产密钥走受控凭证系统，诊断只暴露必要来源与脱敏信息。”

追问：“配置中心已经做校验，应用还要校验吗？”答案：需要。中心可能只有通用 Schema，无法知道当前代码版本和客户端语义；某实例也可能有命令行覆盖或缓存旧配置。中心校验降低发布错误，应用校验守住实际消费边界，两者验证的时点与上下文不同。

追问：“必须动态刷新吗？”答案：不是。低频变更且支持滚动发布的服务，重启生效更简单、更容易回放。只有确有秒级切换需求，才承担通知、快照一致性、资源替换和回滚复杂度。应以恢复目标和业务收益解释选择，而不是把动态当作先进程度指标。

### 10.2 “内部 Starter 怎样兼顾统一和灵活？”

可表达的回答：“Starter 提供可观测性和客户端装配的默认路径，自动配置按类路径与能力开关生效，自定义 Bean 能让默认实现退让。可变参数通过明确命名空间暴露，安全底线通过验证和平台策略约束。我们分别测试默认、缺依赖、关闭、自定义与非法配置路径。升级先审查默认值是否改变重试、连接或协议语义，再按服务灰度，避免一个万能依赖把全部服务绑在一起升级。”

追问：“业务要求打开 Bean 同名覆盖就行吗？”答案：不宜作为正式契约。同名覆盖可能依赖加载顺序，掩盖重复装配。应该设计按类型退让或明确扩展接口，并断言最终实现只有一个。如果确需多实现，使用明确的限定符和选择策略，而不是谁最后注册谁赢。

追问：“默认增加一次重试为何是破坏性变化？”答案：失败响应不等于远端未执行，对扣款等副作用操作可能造成重复。即使有幂等支持，重试仍改变请求量和时间预算。应在明确幂等、错误分类与总截止时间后引入，并让使用者知道行为发生了变化。

### 10.3 “Actuator 和 Kubernetes 健康检查怎样设计？”

可表达的回答：“我先按动作定义信号：Liveness 只判断重启能够改善的本进程问题，Readiness 判断实例是否有能力接新请求，Startup Probe 容忍合法慢启动。共享数据库故障不会进 Liveness；是否进 Readiness 由业务是否还能降级决定。探针覆盖业务端口并限制检查成本，管理端点按白名单、身份权限、网络边界和内容脱敏分层保护。监控还要有业务成功率与尾延迟，因为健康端点不能证明业务正确。”

追问：“管理端口健康，但用户访问失败可能是什么？”答案：两个端口可能不共享网络路径、连接容量和 Web 组件。业务端口故障而管理端口仍响应是可能的，应从主端口探测并结合入口与业务监控。但也不能把所有业务依赖重活都塞进探针，避免检查本身成为压力源。

追问：“暴露 env 并脱敏后是否安全？”答案：不能直接这样判断。还要考虑键名、来源、内部拓扑，以及谁能访问、响应是否被缓存或留存。通常保持不暴露，事故中按授权临时开最小范围，完成后撤销；排障也可从部署配置与受控日志追踪来源。

### 10.4 给定启动参数，推演 Environment、Binder 与条件的三个结果

**题目：** jar 内 `payment.read-timeout=2s`，系统属性 `-Dpayment.read-timeout=3s`，JSON 中该键为 null，无命令行覆盖。配置类型为 Duration，缺失时构造默认 1s。最终三者如何取值？

**答案：** Environment 按来源查找，JSON 的 null 不覆盖低优先级，因而读到 3s；Binder 转为 PT3S，默认值不会使用。若所有来源都删掉键，Environment 读到 null，构造型配置对象得默认 PT1S。若自动配置使用 `@ConditionalOnProperty(name="payment.enabled", havingValue="true")`，未配置该键时默认不匹配，即使另一个配置对象把 enabled 字段初始化为 true；条件判定针对 Environment，不针对已初始化对象。

**追问：** 两个 Profile 都给 read-timeout，是否最后一个必胜？在同一位置组内按激活顺序后者优先；如果不同位置组，后组可覆盖前组，即使前组中的 Profile 更晚。先确定组，再确定组内 Profile，而不是按文件修改时间排序。

**继续追问：** 对 List 的第二项单独调用 Environment，返回 b 是否证明对象仍有 b？不证明。Environment 对单键取值，而 Binder 以完整 List 绑定；高优先级列表取代低优先级列表。Map 可按键合并，但遗漏某个键不代表删除。

### 10.5 Maven 解析到旧 SDK，自动配置为什么突然失效？

**题目：** Starter 声明 sdk 2.0，业务 pom 直接声明 sdk 1.0，均为同 groupId/artifactId 且无其他管理规则；自动配置用 `@ConditionalOnClass(NewClient.class)`，只有 SDK 2.0 才含该类。

**答案：** Maven 最近路径 1.0 胜出，运行类路径缺 NewClient；如果条件声明与类加载隔离正确，自动配置退让，不创建默认客户端；依赖该客户端的业务 Bean 可能随后失败。用 dependency:tree 检查真实解析结果，不以 Starter pom 声明当作已打包版本。用一致的 BOM/显式依赖约束选择兼容版本，再检查最终包与测试上下文。BOM 管版本，不会凭空引入 SDK。

**追问：** SDK 已正确升级，但自定义了一个 PaymentClient 类型的 Bean 呢？`@ConditionalOnMissingBean(PaymentClient.class)` 应使默认 Bean 退让；这是查询已处理 BeanDefinition/类型信息的结果，不是先实例化两个客户端再关掉一个。若只有名字相同但类型不同、Bean 注册顺序不正确或者工厂方法返回类型太宽泛，不能假设退让正确，应通过上下文测试断言类型与数量。

### 10.6 端点访问链和指标行为判断

**题目：** Boot 3.5 配置 `management.endpoint.env.access=none`，HTTP exposure include 包含 env，且用户有 ADMIN 权限，能否读取 env？如果改为 read-only 呢？

**答案：** none 使端点不可用、从上下文移除，不会因为 exposure 或授权而恢复；对应请求不会由该端点处理。改 read-only 后，只允许读取操作；还需要 exposure、HTTP 映射、实际安全链匹配、身份权限和网络路径全部满足。即使获授权也不自动显示原始值，show-values 另有控制。404/401/403 还受请求先经过何种安全规则及应用路由影响，不能单凭状态码反推唯一根因。

**追问：** 记录 100ms、250ms、650ms 三次 Timer，和一个值先后为 1、3、0 的 Gauge 有何区别？Timer count=3，总时长=1s，累计区间平均约333ms；并不能由平均值推导 P99。Gauge 是对当前值采样，若只在第三次采集可能仅看到0，无法据此认定没有峰值。分别用于完成事件耗时与当前资源状态，不能用高频 Gauge 模拟事件总数。

**继续追问：** 把 userId 作为标签会怎样？每个不同 userId 与其他标签组合构成不同 Meter ID/时序；如果10万用户都请求，可能远超低基数路由/状态标签的规模，内存、采集、存储和查询成本都上升。用规范路由和有限结果分类，逐请求身份放到受控日志或 trace，而不是换一种名字继续高基数。

### 10.7 探针和回滚的状态推演

**题目：** Startup Probe 尚未成功时，Readiness 和 Liveness 是否执行？Startup 成功后一次 Readiness 失败，会自动重启容器吗？

**答案：** 对同一容器，Startup Probe 成功之前其他两种探针不工作。成功后启动各自探测；Readiness 连续失败达到阈值后，容器仍运行但 Pod 不再 Ready，正常 Service 路由会逐步停止向它分发新流量；这不是瞬时全局屏障，也不保证既有连接被强制切断。Liveness 达失败阈值才走重启路径；将共享数据库故障放入 Liveness 会重启健康进程，数据库并不会因此恢复。

**追问：** 停机窗口30s，请求最多20s、摘流传播预留5s、关闭连接池预留4s，是否必然足够？模型预算 5+20+4=29s，仅余1s，且传播、并发关闭、调度、preStop 等可能消耗时间，Spring 每阶段 timeout 与 Kubernetes 总宽限不同，不能机械相加后保证成功。测真实传播和在途请求上限，预留安全余量，避免将 hook 和 grace period 配成互相矛盾的值。

**继续追问：** 收到配置 v12 再收到 v11，且有人建议用 v10 回滚。答案：旧 v11 不应覆盖 v12；若 v10 内容确实是已验证的回滚目标，应以更高发布修订号 v13 重新发布其内容。这保留顺序判断。若请求 R1 已持有 v10，切换后仍使用该不可变快照；R2 读取 v13。若快照内含连接池，要单独管理引用计数/租约，不能在 CAS 成功后直接关闭仍被 R1 使用的池；进程崩溃后要从持久发布记录重建，不把内存 CAS 当持久事务。


## 11. 扫雷自测：每题都有推理答案

### 11.1 文件写 2s，环境变量写 3s，命令行写 4s，为什么还是不能只凭这三个数结束排障？

在本文普通来源排序前提下最终属性应是 4s。但还应检查具体实例、测试/自定义来源、命令行属性是否启用，以及绑定和消费者初始化时点。若客户端构造后没有重建，它可能仍使用启动时旧值。正确结论要落到“实际请求使用的值”，而不仅是 Environment 当前值。

### 11.2 @NotBlank URI 和 @Positive Duration 为什么不只是“校验得不够严格”？

它们的标准约束支持类型不匹配，可能导致校验阶段异常，而不是返回业务期望的字段不合法。URI 用 @NotNull 加协议/主机等领域检查；Duration 用明确比较或专门约束，并说明标准与厂商扩展边界。修正后还要测试 null、零、负数和越界，而不是只测正常值。

### 11.3 某 Profile 配置只写列表第一个元素，希望保留基础配置的第二个元素，会发生什么？

不能按逐元素补丁理解 List。较高优先级列表会替换整个列表，第二项可能不再存在。应发布完整列表并做预期数量/内容验证；如果业务语义确实是按稳定键独立覆盖，可以考虑 Map，但仍需处理同键优先级和删除语义，不能随意换容器便宣称问题消失。

### 11.4 数据库故障，全体 Pod Readiness 失败是否一定比继续接请求更好？

不一定。如果还能提供缓存查询或降级功能，全部摘流量会扩大不可用范围；若所有业务都必需数据库，则摘流量可能合理，但要考虑入口返回、恢复节流和实例齐刷刷恢复的冲击。Liveness 不应因共享数据库失败而重启所有实例，因为重启没有修复该依赖。

### 11.5 已配置单独管理端口并放行 /actuator/health，为什么 /readyz 仍可能访问失败或误开放？

/readyz 是主端口的附加路径，与 /actuator/health 的匹配规则和网络可达性不一定相同。需要核对它是否启用、主端口安全链是否允许平台探测、外部入口是否意外转发该路径。用真实访问身份与网络路径验证，不能只通过管理端口 curl 成功就结束验收。

### 11.6 原子替换配置对象后，是否保证一个支付请求不会混用两版配置？

只有请求读取一次不可变快照并在整个操作中使用它，才能避免本进程内多次读取跨版本。请求若每个字段都重新取引用，仍可能混用。实际客户端还可能持有旧配置；全体实例之间也不是同步切换。因此要把快照、资源生命周期与跨实例兼容窗口分别设计。

### 11.7 配置更新验证失败，应该使用部分新值还是保留旧值？

相关值应作为一个整体校验，失败保留上一个完整有效快照并告警，避免部分新值形成未经验证的组合。若旧策略本身已不安全，应执行事先设计的安全关闭/限流策略，而不是随意保留或强行拼接。默认行为取决于业务风险，须在发布前明确。

### 11.8 回滚 Starter 和超时后，重复支付问题是否已经解决？

仅阻止继续扩大风险。已经发出的请求可能成功，资金状态不会随代码回滚。必须以订单、幂等键、支付流水核对结果，对重复扣款做受控退款或补偿，并避免查单超时后再次直接扣款。技术恢复与业务修复必须分别确认。

### 11.9 只把外部文件从 2s 改为 4s，仍有 PAYMENT_READTIMEOUT=3s，重启后是否使用 4s？

不会。在普通来源优先级下环境变量覆盖 Config Data，仍绑定 PT3S；删除 env 再重启才会从新文件绑定 PT4S，除非还有更高优先来源或验证失败。若不重启，本地 Config Data 又没有额外刷新机制，单改文件甚至不保证 Environment 更新。

### 11.10 同一个环境启用了 payment-live 和 payment-mock，是否一定能按“后者优先”选 Bean？

不一定。Profile 文件的属性覆盖规则不等于 @Profile 的 Bean 注册规则。两个 Profile 均活动时，两个独立的 @Profile 条件都可能为真。若类型相同且无显式选择，注入可能歧义。使用互斥 Profile 表达式并检查恰一个实现，或清晰的单值模式属性与条件装配，不以配置文件顺序代替实例选择。

### 11.11 定时器已有 40 个标签组合，再添加 1000 个不同订单编号会产生多少 Meter ID？

假设每个原组合都出现过每种编号，最多 40×1000=40,000 个组合；不是简单相加。还要考虑每个 Timer 导出的 count、sum、histogram bucket 等多条时序。未出现组合不会自动创建；实际数量应检查 registry/后端。若标签仅固定为订单处理结果两类，上界则是80个组合。限制标签基数不是丢弃业务错误，而是分离聚合指标与可按请求查询的诊断信息。

### 11.12 在综合事故场景中，把每次慢请求的超时降为 1s，但保留两次重试，是否能恢复容量安全？

按第9节同样的20%慢请求假设，三次尝试各1s，平均服务时间需求为 0.8×0.1+0.2×3=0.68s，100/s 对应68个平均在途需求，低于200并发槽。但慢请求仍可能产生最多3次副作用尝试，理论尝试率仍为140/s；并且真实排队、重试退避、下游承载、连接池瓶颈和业务 deadline 未计入。不能以68小于200就证明投产安全，须验证幂等、失败分类、总预算与实际压测。


## 12. 验证方法与本文边界

先用小型上下文测试验证配置绑定：合法地址和显式单位启动成功；endpoint 缺失、URI 为相对路径/HTTP/含凭证，超时为 0s、负数、上界外值，以及规范前缀内拼错字段均应失败。注意“无效 URI 解析失败”和“合法 URI 违反领域约束”是不同路径，失败信息应能定位字段且不泄露敏感值。Profile 的每一种受支持组合要验证恰有一个预期实现，遗漏或同时启用真实/模拟实现要拒绝。

再做部署级验证：注入高优先级覆盖，确认最终来源与消费者值一致；匿名访问 info 应被拒绝，平台健康访问应按设计成功；未在白名单的管理端点不可访问。观察不同故障下的实际结果：共享依赖断开不应触发存活重启风暴，未就绪实例停止接收新流量，在途请求有界排空。动态配置还应注入乱序通知、半份配置、非法版本和资源重建失败，确认旧快照保持一致。

这不是以“启动一次成功”覆盖所有路径。上下文测试证明装配与绑定，HTTP 实验验证客户端超时和重试，编排环境验证探针及摘流量，三者证据不同。涉及支付副作用的测试只用受控测试服务器或沙箱，不调用真实扣款。

### 12.1 实际执行的纯 Java 最小实验

以下实验只依赖 JDK，不需要访问支付通道，也不需要启动 Spring。它将 URI/Duration 的领域约束与配置快照的版本、原子发布和读取动作剥离出来。在临时目录保存为 ConfigSnapshotLab.java，使用 Java 17+ 的 source-file mode 运行 `java ConfigSnapshotLab.java`。这里不模拟 Spring Binder、Jakarta Validator 或远程配置中心，也没有实现第8节的连接池退休协议；证明范围仅限本地数据模型。

~~~java
import java.net.URI;
import java.time.Duration;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicReference;

public class ConfigSnapshotLab {
    record Snapshot(long revision, URI endpoint, Duration connect, Duration read) {}
    static boolean endpointAllowed(URI endpoint) {
        return endpoint != null
            && "https".equalsIgnoreCase(endpoint.getScheme())
            && endpoint.getHost() != null
            && endpoint.getUserInfo() == null
            && endpoint.getQuery() == null
            && endpoint.getFragment() == null;
    }
    static boolean positiveAndAtMost(Duration v, Duration max) {
        return v != null && v.compareTo(Duration.ZERO) > 0 && v.compareTo(max) <= 0;
    }
    static void validate(Snapshot s) {
        if (!endpointAllowed(s.endpoint())
            || !positiveAndAtMost(s.connect(), Duration.ofSeconds(2))
            || !positiveAndAtMost(s.read(), Duration.ofSeconds(5)))
            throw new IllegalArgumentException("invalid snapshot");
    }
    static Snapshot snapshot(long rev, String host, long readMs) {
        return new Snapshot(rev, URI.create("https://" + host + ".example.invalid"),
            Duration.ofMillis(500), Duration.ofMillis(readMs));
    }
    static boolean update(AtomicReference<Snapshot> ref, Snapshot candidate) {
        validate(candidate);
        for (;;) {
            Snapshot old = ref.get();
            if (candidate.revision() <= old.revision()) return false;
            if (ref.compareAndSet(old, candidate)) return true;
        }
    }
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }

    public static void main(String[] args) throws Exception {
        check(endpointAllowed(URI.create("https://a.example.invalid")));
        check(!endpointAllowed(URI.create("/pay")));
        check(!endpointAllowed(URI.create("http://a.example.invalid")));
        check(!endpointAllowed(URI.create("https://demo@a.example.invalid")));
        check(!endpointAllowed(null));
        check(!positiveAndAtMost(Duration.ZERO, Duration.ofSeconds(5)));
        check(!positiveAndAtMost(Duration.ofSeconds(-1), Duration.ofSeconds(5)));
        check(positiveAndAtMost(Duration.ofSeconds(5), Duration.ofSeconds(5)));
        check(!positiveAndAtMost(Duration.ofSeconds(6), Duration.ofSeconds(5)));
        System.out.println("URI and Duration policy: 9 checks passed");

        AtomicReference<Snapshot> ref = new AtomicReference<>(snapshot(10, "a", 2000));
        CountDownLatch captured = new CountDownLatch(1);
        CountDownLatch published = new CountDownLatch(1);
        AtomicReference<Snapshot> readerResult = new AtomicReference<>();
        Thread r1 = new Thread(() -> {
            Snapshot local = ref.get();
            captured.countDown();
            try {
                published.await();
                readerResult.set(local);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });
        r1.start();
        captured.await();
        try {
            check(update(ref, snapshot(12, "b", 3000)));
            check(!update(ref, snapshot(11, "c", 3000)));
            try {
                update(ref, snapshot(14, "bad", 6000));
                throw new AssertionError("invalid accepted");
            } catch (IllegalArgumentException expected) {
                check(ref.get().revision() == 12);
            }
        } finally {
            published.countDown();
        }
        r1.join();
        Snapshot old = readerResult.get(), fresh = ref.get();
        check(old.revision() == 10 && old.endpoint().getHost().startsWith("a.")
            && old.read().equals(Duration.ofSeconds(2)));
        check(fresh.revision() == 12 && fresh.endpoint().getHost().startsWith("b.")
            && fresh.read().equals(Duration.ofSeconds(3)));
        System.out.printf("R1=v%d/%s, R2=v%d/%s%n",
            old.revision(), old.read(), fresh.revision(), fresh.read());
        System.out.println("v11 rejected; v14 invalid, current v12");
        check(update(ref, snapshot(13, "a", 2000)));
        check(ref.get().revision() == 13 && ref.get().read().equals(Duration.ofSeconds(2)));
        System.out.println("rollback content published as v13");
    }
}
~~~

实测环境：OpenJDK 21.0.13.1，使用 `java -Xmx128m ConfigSnapshotLab.java`，退出码 0，输出：

~~~text
URI and Duration policy: 9 checks passed
R1=v10/PT2S, R2=v12/PT3S
v11 rejected; v14 invalid, current v12
rollback content published as v13
~~~

为什么能验证时序而不仅是碰运气：captured 闭锁保证 R1 已读 v10，主线程随后成功发布 v12，published 闭锁再允许 R1 返回原来的快照；因此比较结果不依赖 sleep 的长短。晚到 v11 被拒绝、非法 v14 不改变当前版本；随后以 v13 发布旧内容。9 个纯 Java 断言覆盖合法/相对/HTTP/含凭证/null URI 与零、负、等于上界、超过上界的 Duration，未模拟 Bean Validation 的其他约束及框架启动路径。

**其余验证范围：** 运行环境未安装 javac 命令、Maven、Gradle 或项目所需 Spring/Micrometer 测试依赖，也未启动 Kubernetes 集群。因此第2–7节的 Spring 上下文、HTTP、依赖解析、指标及探针样例是基于指定版本的文档/源码静态检查与确定性推演，并未实测；第8节的资源退休与 Feature Flag 也是设计推演。不要将第12.1节的实验通过视为整个部署验证通过。

## 13. 面试前速记

- 配置值必须连同来源、类型、范围、生效时点和消费者生命周期理解；文件改了不等于行为变了。
- 同一 Artifact 晋级，Profile 管有限装配组合，Secret 管权限与轮换，Feature Flag 管可追踪的放量与清理。
- 属性校验既要支持类型正确，也要符合业务预算；Fail Fast 针对确定性错误，运行时依赖故障另有策略。
- Starter 的默认值是行为契约，退让要明确，重试必须证明副作用安全，升级要控制影响面。
- Actuator 可用、暴露、授权、脱敏分层控制；管理端口隔离不自动成立，指标要限制标签基数。
- Liveness 对应重启，Readiness 对应摘流量，Startup Probe 对应启动容忍；信号必须匹配恢复动作。
- 动态配置用验证后的完整快照；本地原子引用不等于全局原子切换，资源替换与回滚要单独设计。
- 技术回滚恢复服务，业务对账修复已发生的副作用，两者都需要证据。

## 14. 一手来源与适用范围

以下链接用于核验框架细节与可选追溯，正文已解释本章使用的机制和推理；版本升级时应重新验证属性、默认行为与安全配置。

1. [Spring Boot 3.5：Externalized Configuration](https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html)：配置来源、配置数据导入、绑定与校验；本文示例固定在该版本系列。
2. [Spring Boot 3.5：Profiles](https://docs.spring.io/spring-boot/3.5/reference/features/profiles.html)：活动 Profile、组与文档激活约束。
3. [Spring Boot 3.5：Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/3.5/reference/features/developing-auto-configuration.html)：Starter、自动配置注册、条件与测试入口。
4. [Spring Boot 3.5：Actuator Endpoints](https://docs.spring.io/spring-boot/3.5/reference/actuator/endpoints.html)：访问级别、暴露、安全、脱敏、健康组与探针附加路径。
5. [Jakarta Validation 3.0：NotBlank](https://jakarta.ee/specifications/bean-validation/3.0/apidocs/jakarta/validation/constraints/NotBlank.html) 与 [Positive](https://jakarta.ee/specifications/bean-validation/3.0/apidocs/jakarta/validation/constraints/Positive.html)：标准约束支持类型；不把 URI/Duration 误作它们支持的类型。
6. [Kubernetes：Liveness、Readiness 与 Startup Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)：平台探针动作语义；具体清单还需结合目标集群版本验证。
7. [Spring Boot 3.5：Metrics](https://docs.spring.io/spring-boot/3.5/reference/actuator/metrics.html) 与 [Graceful Shutdown](https://docs.spring.io/spring-boot/3.5/reference/web/graceful-shutdown.html)：指标配置、关闭阶段及服务器差异。
8. Boot v3.5.0 源码：[ConfigDataEnvironmentPostProcessor](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataEnvironmentPostProcessor.java)、[ConfigDataEnvironment](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/context/config/ConfigDataEnvironment.java)、[Binder](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/context/properties/bind/Binder.java)、[ConfigurationPropertiesBindingPostProcessor](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/context/properties/ConfigurationPropertiesBindingPostProcessor.java)、[DurationStyle](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/convert/DurationStyle.java)：用于核验启动时的调用与转换实现；类内部实现可在后续 patch 变化。
9. Micrometer v1.15.0 源码：[Timer](https://github.com/micrometer-metrics/micrometer/blob/v1.15.0/micrometer-core/src/main/java/io/micrometer/core/instrument/Timer.java)、[Gauge](https://github.com/micrometer-metrics/micrometer/blob/v1.15.0/micrometer-core/src/main/java/io/micrometer/core/instrument/Gauge.java)、[MeterFilter](https://github.com/micrometer-metrics/micrometer/blob/v1.15.0/micrometer-core/src/main/java/io/micrometer/core/instrument/config/MeterFilter.java)：核验计量、采样与基数限制 API；实际依赖版本以解析结果为准。
10. [Apache Maven：Dependency Mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html) 与 [Gradle：Platforms](https://docs.gradle.org/current/userguide/platforms.html)：依赖仲裁、约束与平台语义；分别对应本文 Java/Maven 和 Gradle 示例，不能假设两个解析器冲突策略一致。

核验日期：2026-12-23；Boot 3.5 系列文档与固定源码 v3.5.0 对照，Micrometer API 按 v1.15.0 源码；未声称在其他版本实际运行。
