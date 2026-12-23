# 01. IoC、DI、AOP、Bean生命周期与自动配置

## 学习目标、版本与贯穿案例

Spring的价值不仅是少写new，而是把对象依赖、创建/销毁、横切行为和默认配置放到可治理的边界。面试要能从业务代码解释容器做了什么、没做什么，以及“注解存在但行为没有发生”如何定位。

本章以Java17及以上、Spring Framework 6.2、Spring Boot 3.5为解释基线，示例不要求使用最新大版本。Boot3使用jakarta.annotation的生命周期注解，与旧教程javax.annotation不能混用；AOP、生命周期和自动配置内部细节也不可不加版本地泛化。所有通知、订单、指标均为教学案例，不是用户项目。

贯穿案例是订单应用：OrderService依赖通知接口Notifier，默认日志通知可被企业实现替换；容器管理资源，AOP统一观察耗时，业务失败不能因日志切面被吞掉。涉及事务时只解释代理边界，不宣称内存示例已实现真实数据库事务。

## 一、IoC与DI：控制什么，依赖怎样明确

### 1.1 IoC不是接口，也不是注解

IoC（Inversion of Control，控制反转）表示对象创建、协作装配或流程控制由框架/外部机制接管；DI（Dependency Injection，依赖注入）是其中一种方式，调用者不自行new或查找依赖，而在构造器、工厂参数或属性中声明需要什么。

例如OrderService只接收Notifier，不在业务方法里判断环境再new某个短信客户端。这样测试可注入内存替身，生产可注入企业适配器，依赖选择集中在组合根（Composition Root，组装对象图的边界）。DI不要求一定用Spring，手动构造也能实现。

它不能自动消除业务耦合。若接口暴露供应商专有请求结构，换实现仍会影响调用者；若接口粒度过大，只是把实现依赖换成同样不稳定的抽象。架构师要先确定变化边界，再用容器装配，而不是为每个类机械造接口。

**同一个对象图，两种组装路径。** 假定业务输入orderId=42，通知实现A写入名单，B向企业通知网关发请求（这里只推演，不访问外部）。

~~~java
interface Notifier { void send(String message); }
final class OrderService {
    private final Notifier notifier;
    OrderService(Notifier notifier) {
        this.notifier = java.util.Objects.requireNonNull(notifier);
    }
    void submit(long id) { notifier.send("order=" + id); }
}
// 组合根（main 或配置类）做以下装配，业务不认识实现类型：
// List<String> sent = new ArrayList<>();
// OrderService test = new OrderService(sent::add);
// test.submit(42);  // sent == ["order=42"]
~~~

容器装配时，可把 OrderService 注册为 `@Service`（单构造器时在Framework 6.2无需标注@Autowired），把Notifier实现注册为Component或Bean；容器负责选择构造器、解析Notifier并传入对象。手动装配时相同构造器由main或测试调用，不需要启动Spring。若把选择写进submit中 `new EmailNotifier()`，每次处理都可能创建实例、无法替换或共享相应资源，测试还可能触发真实网络；不是IoC必须使用接口才成立，关键是依赖选择与对象创建控制权从业务转移出去。

### 1.2 Constructor、Setter与Field Injection

构造器注入适合必要依赖：对象创建时必须具备所有协作对象，可用final字段固定引用，普通单元测试直接new即可。final引用不保证被引用对象不可变，也不让整个Service自动线程安全。

Setter适合真正可选或需要后续配置的依赖，但对象可能出现未配置阶段，要定义默认行为和校验。字段注入省代码，却隐藏构造前提，实例化后依赖才被反射填入，手动new会留下null，测试常被迫启动容器或使用反射。它不是语言上禁止，但通常降低可读性与可测试性。

构造器参数很多也不是改字段注入的理由，可能表示职责过多或依赖层次混乱。应检查是否能拆领域能力，而不是用一个大Context对象把所有依赖再藏起来。

| 初始状态及操作 | 对象状态与失败位置 |
|---|---|
| 构造器必须接收非null Notifier，容器没有候选 | OrderService无法创建，依赖错误通常在eager singleton启动时暴露 |
| 使用无参构造 + @Autowired字段，在构造器中读取字段 | 注入发生在实例化后，构造时仍为null；即使容器最终成功也来不及修复该读取 |
| 直接new此字段注入类再调用submit | 不经容器，不自动赋值，不会自动代理；可能NPE |
| Setter带默认no-op，缺失配置 | 仍可创建对象，但业务有意选择忽略通知；若通知必须发生，就不应这样设计 |
| final Notifier指向内部可变List实现，两个线程调用submit | 引用不可重新赋值，但List仍可竞争；不是线程安全保证 |

@Value也是注入的一类：容器读取Environment/表达式，再将结果转换成参数类型，例如 `@Value("${demo.timeout-ms:1000}") int timeoutMs` 对缺失属性使用1000；若配置为abc，转换成int会失败而不是默默使用默认。类型化属性与来源优先级在下一章展开。对必需依赖用构造器，将可选的默认行为写清楚，不用 `@Autowired(required=false)` 把真实错误隐藏掉。

### 1.3 Service Locator为何难维护

在业务代码中调用applicationContext.getBean按名称取依赖，是Service Locator风格：方法签名看不出依赖，错误可延后到运行时，核心逻辑与容器耦合。对稳定业务协作优先显式注入。

插件选择、按需多实例或框架基础设施可能确需运行时定位。可把定位限制在适配层，使用明确接口、ObjectProvider或策略注册表，并写清缺失/多候选行为。不是所有getBean都错误，问题是它是否把业务依赖和生命周期隐藏到无法推理。

例如处理渠道channel=email/sms，两个Notifier分别接受不同渠道。与其业务调用 `context.getBean(channel)`（输入直接变为容器名称，未知/内部bean都可能被访问），更合适是在组合根构造白名单Map，例如 email→emailNotifier、sms→smsNotifier，业务查Map，未知channel明确拒绝；不把外部输入交给全容器。若每次任务需要新的实例，注入`ObjectProvider<TaskState>`比把BeanFactory传入全领域层更窄。Service Locator仍有用，如插件宿主在配置时选择策略，关键是让查找范围和失败行为可测试。

## 二、BeanDefinition到对象图：容器的工作单位是什么

### 2.1 定义、实例和容器边界

Bean是由容器管理生命周期的对象；BeanDefinition是创建配方，描述类型、依赖、作用域、初始化和销毁等元数据。一个类可以被注册成多个定义，一个定义也会因Scope产生多个实例，所以“Bean就是类”不准确。

@Component及派生注解通过扫描发现候选；@Bean明确用工厂方法创建对象，适合第三方类或需要精确配置的对象。ApplicationContext在BeanFactory能力上整合事件、资源、环境等服务，但容器本身不该成为领域对象的万能依赖。

父子Context可能各有定义和实例，类型与名称查找还受层级可见性规则影响。Spring singleton是每容器、每Bean定义的共享实例，不是整个JVM或所有微服务节点全局唯一。

**定义与实例的区别能用容器操作验证。** 以下为Framework6.2 API的独立教学片段，假定Notifier和OrderService如1.1（依赖spring-context等，尚未运行）。

~~~java
try (var ctx = new org.springframework.context.annotation.AnnotationConfigApplicationContext()) {
    ctx.registerBean("customer", Notifier.class, () -> msg -> {});
    ctx.registerBean(OrderService.class);
    // 此时注册了配方，还没执行完整 refresh
    ctx.refresh();
    Notifier a = ctx.getBean("customer", Notifier.class);
    Notifier b = ctx.getBean("customer", Notifier.class);
    if (a != b) throw new AssertionError();
    ctx.getBean(OrderService.class).submit(42);
}
~~~

注册阶段产生名称→BeanDefinition，工厂在refresh期间或按需构造并记录singleton；相同名称的两次getBean取得同一管理实例（也可能是同一代理）。若又注册 `audit` 同类型定义，则名字不同、实例边界独立；原来唯一候选的OrderService在没有消歧规则时可能启动失败。如果有两个独立Context都注册customer，两者分别创建和缓存，不共享实例（除非你的工厂刻意返回同一个全局对象）。`getBean("customer", Notifier.class)` 是按名称再校验类型；`getBean(Notifier.class)` 需要按类型选唯一候选。别用 `containsBeanDefinition` 推断当前已有对象，`containsSingleton` 与定义查询是不同问题；FactoryBean及父级还会改变查找视图。

**BeanFactory、ApplicationContext、FactoryBean三者不是一回事。** BeanFactory是查找和创建对象的容器接口，ApplicationContext是带刷新、资源、Environment、事件等生命周期的容器。FactoryBean<T>本身则是容器内的特殊工厂对象，例如名为client的FactoryBean<Client>，其 `getObject()` 生产Client，`getObjectType()` 提供容器可预测的产品类型，`isSingleton()` 声明产品是否共享。若工厂本身singleton且产品声明singleton，通常容器缓存该产品；`ctx.getBean("client")` 返回产品，`ctx.getBean("&client")` 返回FactoryBean本身，不能将这两者强转混用。普通 @Bean 工厂方法不等于实现FactoryBean接口。FactoryBean产品的资源释放需工厂明确安排，容器通常管理的是FactoryBean本身；不能假定任意getObject产品会获得所有完整常规Bean生命周期回调。

### 2.2 BeanFactoryPostProcessor与BeanPostProcessor

BeanFactoryPostProcessor在实例化普通Bean前修改定义等配置元数据，例如调整属性配方；BeanPostProcessor围绕对象创建/初始化处理实例，可实现注入、生命周期注解处理或代理包装。两者操作对象不同，不能把“后置处理器”全部当成new完以后执行的回调。

自定义扩展应避免过早getBean导致普通对象提前实例化，绕开尚未注册的处理器。基础设施Bean的依赖要克制；某个Bean“not eligible for all BeanPostProcessors”等提示需要追创建时机，而非只加一个注解。

普通业务多数不需写后置处理器。能用显式@Bean、配置属性或切面表达时更易理解；使用扩展点需解释运行阶段、顺序与对其他Bean的影响，不把容器当业务流程引擎。

**refresh是分阶段推进，而不是扫描到一个类立即new。** Framework 6.2.0 源码 AbstractApplicationContext.refresh、DefaultListableBeanFactory、ConfigurationClassPostProcessor 可验证以下主线（省略特定扩展路径）：

| 阶段 | 关键入口及状态 | 订单案例 |
|---|---|---|
| 注册初始定义 | register/扫描/配置入口进入registry | OrderConfig、Notifier等定义可被枚举 |
| 解析配置及扩展定义 | invokeBeanFactoryPostProcessors；BeanDefinitionRegistryPostProcessor可先新增定义 | ConfigurationClassPostProcessor解析@Configuration、@Import、@Bean、扫描等；产生更多定义 |
| 修改定义 | BeanFactoryPostProcessor.postProcessBeanFactory | 替换某定义属性、校验配置元数据；通常不该提前getBean |
| 注册实例处理器 | registerBeanPostProcessors | AutowiredAnnotationBeanPostProcessor处理注入点；CommonAnnotation处理生命周期；AutoProxyCreator准备代理 |
| 创建常规单例 | finishBeanFactoryInitialization / preInstantiateSingletons | Notifier、OrderService按依赖创建（非lazy）；singleton缓存最终对象 |
| 完成刷新 | finishRefresh | 生命周期启动、刷新事件；之后Boot再执行runner等 |

假设BFPP修改名为notifier的构造属性prefix，从demo改为corp。只要尚未实例化，之后创建的LoggingNotifier使用corp；若BFPP先getBean导致实例提前创建，后改配方不会自动替换已经缓存的实例，也可能缺失尚未注册的BPP与AOP处理。用BPP的before/after方法可观察对象类型，并允许返回包装对象；缓存的最终可能是包装器而非原实例。如果BPP本身依赖普通OrderService，创建BPP时可能把OrderService提前拉起，这就是“不具备全部BeanPostProcessor处理资格”警告的根因之一。定义扩展与实例包装分别解决不同层次问题。

避免过早创建的简单做法：将声明BFPP的@Bean方法写为static，处理器只依赖元数据和必要基础设施；不要在注册/后处理期间发业务请求。Spring还允许InstantiationAwareBeanPostProcessor在实例化前/属性填充时干预，SmartInstantiationAwareBeanPostProcessor参与早期代理预测，不能把常规流程当所有Bean唯一分支。

### 2.3 @Configuration方法调用的特殊边界

完整@Configuration默认可对@Bean方法调用做增强，使同配置类中直接调用@Bean方法时获取受管理语义。proxyBeanMethods=false取消这种方法拦截，直接Java调用可能创建额外对象；普通@Component中的@Bean方法也不应按完整配置增强理解。

更清晰方式是把依赖写成@Bean方法参数，由容器解析。自动配置通常采用不依赖配置类自调用的方式，避免为配置类子类代理付出不必要复杂度。配置类增强与Spring AOP业务代理是不同用途，不要混为“所有方法有代理”。

具体比较同配置内两个Bean的引用（教学代码仅需spring-context，未实际运行）：

~~~java
@Configuration // 默认 proxyBeanMethods=true
class FullConfig {
    @Bean Notifier notifier() { return new LoggingNotifier("demo"); }
    @Bean OrderService orderService() { return new OrderService(notifier()); }
}
~~~

定义默认singleton。容器按工厂方法创建notifier时，增强子类识别“容器正在调用该工厂方法”，执行方法体得到N1；当orderService()中的notifier()由增强配置实例自调用时，拦截器改为按名称从BeanFactory取得N1（未创建则按规则创建）。因此orderService持有N1且 `ctx.getBean("notifier")==N1`。改变一个条件：

| 配置形式 | orderService持有 | getBean("notifier") | 后果 |
|---|---|---|---|
| 完整@Configuration | N1 | N1 | 同一个受管理对象 |
| @Configuration(proxyBeanMethods=false) | 直接执行方法体产生额外N2 | 容器定义创建N1 | N2未作为独立Notifier Bean经过相应处理/销毁 |
| 手动new FullConfig().orderService() | 手动创建N3 | 与容器无关 | 注解不会自动使Java实例变成增强配置 |
| lite配置且 `@Bean OrderService orderService(Notifier n)` | 容器传入N1 | N1 | 不依靠配置类自调用，依赖显式 |

对象创建顺序可能相反，但引用身份关系不变。上述 new LoggingNotifier 是新对象，不是无状态lambda的身份比较。完整配置类需要能够子类化及覆盖相关@Bean方法；不要将其final/private化。Framework6.2.0 ConfigurationClassEnhancer的BeanMethodInterceptor正是用当前工厂方法上下文区分“创建”与“查询”。这不是6.3节业务AOP自调用失效的反例，因为配置增强的被调用对象与调用机制不同。使用方法参数作为默认设计，既利于单测也能使用lite配置。

## 三、依赖解析：歧义、可选项、集合与循环

### 3.1 多候选不是随便取一个

按类型有多个Notifier时，注入单个依赖会需要消歧。@Primary表达默认优先候选，@Qualifier缩小语义候选范围；不能假设扫描顺序或类名恰巧决定稳定结果。参数名回退等规则有版本/编译参数边界，显式表达选择更可靠。

例如客户通知与审计通知都是Notifier，但语义不同，可用限定符或更明确接口，不能只为了消启动错误随意把任一个设Primary。注入List<Notifier>或Map<String,Notifier>可构建策略注册表，但需要定义顺序、键稳定性与空集合行为。

**候选推演（单Context、两个常规候选、参数名不匹配，未启用其它优先规则）。** 列表是候选筛选语义，不是声称所有6.x版本内部固定同一算法。OrderService需要一个Notifier；定义emailNotifier带`@Qualifier("customer")`、auditNotifier带`@Qualifier("audit")`。假定两个工厂方法返回具体实现，均实现Notifier。

| 注入点或变更 | 候选/结果 |
|---|---|
| OrderService(Notifier n) | 两个类型匹配，无唯一决策，NoUniqueBeanDefinitionException（通常包在UnsatisfiedDependencyException） |
| emailNotifier标@Primary，依然单参数 | emailNotifier |
| `OrderService(@Qualifier("audit") Notifier n)` | 限定符先缩小候选，auditNotifier，即使email为primary |
| 两个同级候选都标@Primary且无其它筛选 | 仍歧义，不能靠注册先后 |
| `List<Notifier> all` | 两个都注入，Primary不排除其它；可用@Order/Ordered表达列表顺序 |
| `Map<String,Notifier> all` | 两个，键为容器bean名称（不是Qualifier字符串） |
| 将audit标@Fallback（6.2新增）、email普通且无Primary | 单候选解析可选唯一非fallback；集合仍含两者 |
| 两个均不存在且注入必须单个Notifier | NoSuchBeanDefinitionException，创建依赖方失败 |

若 `Notifier emailNotifier` 是真实参数名且编译保留 `-parameters`，当没有更强消歧条件时Spring可按参数名与Bean名匹配。6.2还存在条件满足时的按名快捷路径，不要把参数名巧合当稳定业务契约。对于多个泛型实现 `Handler<Order>` 与 `Handler<Invoice>`，注入`Handler<Order>`可通过ResolvableType等泛型元数据缩小候选，而不是实例通过擦除后猜出类型；工厂返回裸Handler/Object会削弱定义可预测信息。前提是类型及泛型元数据确实可获取；反射与擦除详见第一章参考文件。

实现上Framework6.2.0 DefaultListableBeanFactory.doResolveDependency以DependencyDescriptor表示成员/参数及类型、注解、required；处理已解析shortcut、@Value、名称快捷路径、集合解析和候选筛选，必要时调用determineAutowireCandidate选唯一候选再getBean。具体分支顺序与版本相关。注入集合没有候选时，常规必需字段/方法与单构造器或工厂方法的特殊空集合处理可不同；如业务必须至少一个策略，显式校验`!list.isEmpty()`并测试实际注入点。不要把List注入一定非空或一定返回空作为跨API保证。

### 3.2 Optional与Provider怎样体现真实语义

Optional<Notifier>适合缺失时有明确定义的可选能力，不适合把必须的付款网关隐藏为可选。ObjectProvider可延迟解析、按需取得实例或在缺失时选择行为；它把获取时机变成运行时决策，也把部分错误延后，需要测试。

构造器注入prototype对象只在singleton创建时解析一次，不会每次业务调用自动new。确需每次获取新prototype，可注入Provider并在任务边界取得，且自行处理需要关闭的资源。Provider解决生命周期获取问题，不能当规避所有循环依赖的魔法。

Provider的实际API边界（假定匹配类型为Notifier、缺失不代表创建其他Bean失败）：

| API | 0候选 | 1候选 | 2候选都无优先条件 |
|---|---|---|---|
| Optional<Notifier>注入 | Optional.empty | Optional.of(N) | 歧义，不是empty |
| ObjectProvider.getObject() | 缺失异常 | N | 歧义异常 |
| getIfAvailable() | null | N | 歧义异常 |
| getIfUnique() | null | N | null |
| orderedStream() | 空流 | N | 全部符合候选规则、按顺序消费 |

如果两候选存在唯一Primary或其它明确选择，单候选API可成功，getIfUnique并非简单判断候选计数恰好为1；初始化本身抛错也不等同于“没有候选”，不能靠getIfAvailable吞掉。Provider延迟直到实际解析，且每次调用根据Scope获取对象。

~~~java
@Component
@Scope("prototype")
class JobState { int count; }
@Service
class JobService {
    private final ObjectProvider<JobState> states;
    JobService(ObjectProvider<JobState> states) { this.states = states; }
    int execute() { return ++states.getObject().count; }
}
~~~

教学推演单线程执行execute两次：Provider每次取得P1、P2，count分别从0到1，输出1,1。如果改为构造器直接注入JobState state，长期持有P1，输出1,2；多个线程会竞争count。若Provider指向的是singleton而非prototype，也不能得到新对象。资源型prototype应在execute边界自行关闭，不因Provider自动关闭。

### 3.3 循环依赖为什么优先改边界

A构造时必须有B，B构造时必须有A，容器无法先造出完整任一方，构造器循环通常直接失败。某些setter/字段循环在特定容器配置下可能借提前引用解决，但容易暴露未初始化对象和代理一致性问题；Boot是否允许循环也需看配置，不依赖历史默认。

真实原因可能是双向业务职责混合：订单服务调用通知，通知又同步回调订单服务。可提取查询接口、把协调移到第三个应用服务或改成符合业务语义的事件边界。异步事件同时改变事务、失败和一致性，不能只为启动成功机械“解环”。

@Lazy或Provider有时可延迟获取，但循环仍存在，只是首次调用时才显现；初始化期间再访问还可能失败。面试应说明何时延迟合理、失败怎样暴露，而不是回答“加Lazy就行”。

**为什么所谓三级缓存主要只能解决部分单例属性循环。** Framework6.2.0 对允许循环的普通singleton，DefaultSingletonBeanRegistry维护三种不同状态：

- singletonObjects：创建完成、对外发布的最终Bean。
- earlySingletonObjects：已经生成的早期引用，可能是代理，也可能是未初始化目标。
- singletonFactories：可按需产生早期引用的ObjectFactory，通过getEarlyBeanReference让相关处理器有机会提供正确包装。它不是第三份已初始化对象。

假设A、B都是singleton无参构造，字段分别需要B和A；显式允许循环，普通依赖填充且代理处理器能维持引用一致性。

| 步骤 | A | B | 缓存/结果 |
|---|---|---|---|
| 1 getBean(A) | 标记创建中、new A0 | 不存在 | 注册A早期工厂 |
| 2 填A.b | 等B | 标记创建中、new B0 | 注册B早期工厂 |
| 3 填B.a→getBean(A) | A0尚未初始化 | 得到早期A引用A* | A早期工厂取出生成A*，放early |
| 4 B初始化完成 | 等B | B*可发布 | B*进完成缓存，移除早期条目 |
| 5 A.b=B*、A初始化 | 完成 | 已发布 | A最终引用与早期A*兼容，清理并发布 |

注意B的@PostConstruct可能在步骤4调用A，此时A.b未填，业务仍可失败。若B拿到了A的裸目标而A最终被另一处理器包装成不同代理，Spring可能抛BeanCurrentlyInCreationException而不是让同一Bean对外出现两个不一致版本。三级缓存是实现机制，不能保证所有循环能解。构造器循环时步骤1在new A之前就必须取得B，步骤3又要A但尚无A0，根本无法注册早期工厂。prototype缺少上述共享单例的早期缓存。Boot3.5默认 `spring.main.allow-circular-references=false`，因此即使字段循环也默认失败；Framework裸容器与Boot配置不要混淆。

如果A构造接收ObjectProvider<B>但只存引用、创建完成后再getObject，B此时可注入A；若A构造中直接调用getObject，则仍在创建中，原环可能重现。@Lazy注入点可创建延迟解析代理，同样不能在初始化里马上反向调用。更可靠的改法：通知业务只依赖参数化的OrderSnapshot而不是调用OrderService；由协调者先提交订单再通知，消除B→A边；是否允许异步重试要另按一致性章节讨论。

## 四、Bean生命周期：概念顺序与真实扩展点

### 4.1 从创建到可用的典型流程

常见流程可理解为：解析定义和依赖 → 实例化 → 属性/依赖填充 → 相关Aware回调 → 初始化前处理 → 初始化回调 → 初始化后处理/可能包装代理 → 对外取得可用Bean。销毁发生在容器关闭或相应Scope结束的受管理边界。

这是概念模型，不是所有扩展点无条件只执行一次的固定列表：实例化感知处理器可在更早阶段介入，部分处理器可返回替代对象；@PostConstruct本身由特定后置处理器在初始化前处理阶段调用。不能把“所有before回调全部结束后才执行PostConstruct”作为通用保证。

普通初始化回调的常见顺序是@PostConstruct、InitializingBean.afterPropertiesSet、自定义initMethod；同方法重复配置的处理与去重受机制约束，不应故意把同一副作用配置三遍。优先选择一种适合的回调方式，并测试真实Bean行为。

**实际Bean状态机与回调顺序。** 对一个普通singleton Client（非lazy、无特殊实例化替代），设构造器接收final Config conf；字段@Autowired Meter meter；BeanNameAware保存名字；三种不同init回调仅打印事件。容器中的初始化路径可按下表推演。

| 阶段 | 目标状态 | 本阶段能安全假定什么 |
|---|---|---|
| 构造器解析与执行 | conf有值，meter=null | 可检查构造参数；不应读尚未注入字段 |
| populateBean | meter被解析并赋值 | 依赖注入完成；但若依赖是允许循环的早期引用，则其生命周期可能未完成 |
| invokeAwareMethods | BeanNameAware、BeanClassLoaderAware、BeanFactoryAware相关回调 | 已知容器身份；ApplicationContextAware等其它接口通常经处理器 |
| beforeInitialization处理链 | 某个处理器发现@PostConstruct并调用 | 不是全部before之后才PostConstruct |
| invokeInitMethods | afterPropertiesSet、指定initMethod（不同方法时） | 校验目标对象局部状态、建立资源 |
| afterInitialization处理链 | AutoProxyCreator等可把Client T包装为P | 对外可能获得P；不能仅从T内部调用推断经过Advice |
| singleton发布 | getBean取得最终对象 | 非lazy常规单例通常在refresh预创建 |

若 `@PostConstruct` 中抛IllegalStateException（例如端口配置非法），该Bean创建失败，依赖它的普通eager singleton也可能失败，refresh将取消启动并尝试清理已创建的singleton；不保证当前失败对象的构造器内临时资源会被自动关闭（应由创建路径本身在失败时清理）。如果标@Bean @Lazy且无eager依赖迫使其创建，错误可能延后到首次getBean；如果OrderService非lazy且构造需要该Client，常规lazy定义仍会被解析创建。延迟初始化可缩短启动路径，但把部分故障移到首个请求，不能只比较启动日志。

例如配置类声明 `@Bean(initMethod="open", destroyMethod="close") Client client()`，Client同时实现InitializingBean、DisposableBean并有不同@PostConstruct/@PreDestroy方法；在无特殊处理器改变轨迹时，初始化期先PostConstruct、再afterPropertiesSet、再open；关闭阶段先PreDestroy、再DisposableBean.destroy、再close。Boot3/Framework6应用用 `jakarta.annotation.PostConstruct`、`jakarta.annotation.PreDestroy`，不是旧javax命名空间。若回调重复指向同一方法，容器可能去重，不能依赖重复执行副作用。

### 4.2 初始化不等于完整业务代理已生效

初始化回调作用在目标对象生命周期，通常不能依赖该对象最终对外AOP代理拦截自身调用。@PostConstruct里this.saveTransactional()即使方法有@Transactional，也不能据此认定事务已开启。

初始化阶段适合验证本地必填配置、建立轻量内部状态；不可控网络、全量数据扫描、无限重试或等待其他服务会延长整个依赖图启动。若必须预热，要有超时、失败策略与可观测进度，并明确应用是否可接流。

Boot ApplicationRunner/CommandLineRunner可用于容器刷新后的启动工作，但它们也会影响启动与ready时机，不是天然后台。Lifecycle/SmartLifecycle适合管理可启动/停止的长期组件，需定义phase、停止协议与超时；这些机制不能承诺在强制杀进程时仍有回调。

**Boot启动顺序与可用性例。** 假定refresh创建数据库Client和OrderService，预加载本地规则耗时2秒，远端缓存同步耗时3秒（均教学假设）：

1. 如果远端同步放Client的@PostConstruct，则该Bean创建未完成，依赖也被阻塞；远端连接没有超时可能拖死启动。
2. 移到ApplicationRunner：Context已经刷新，Web服务器可能已开始监听；Boot在runner完成后才到应用ready相关阶段、切换接受流量的readiness状态（默认生命周期）。TCP监听不证明业务数据就绪；入口流量还需遵守readiness。
3. 如果runner只提交线程池任务立即return，ready并不等后台同步完成。业务必需规则未就绪时，应显式保留未ready状态并限制接流或在业务检查状态，或以有界同步启动直接失败；可选规则可用明确降级策略。若同步可能失败且无限重试，容器反复启动会伤害下游；限时与退避才有边界。

这里不替代Actuator readiness配置细节，参见[Spring Boot配置和Actuator](02-Spring-Boot配置、Starter、Profile与Actuator.md)。核心机制是bean已创建、Context已刷新、应用可接业务、外部依赖已达成业务状态，是不同条件。

### 4.3 销毁顺序与清理责任

受管理singleton关闭时可执行@PreDestroy、DisposableBean.destroy、自定义destroyMethod等销毁逻辑，依赖关系影响销毁顺序。正常关闭不是业务事务，回调抛错或超时可能留下未完成工作，需要设计幂等关闭与日志。

prototype通常只负责创建、装配与初始化，不自动追踪所有实例以执行销毁；谁取得、谁管理后续资源责任。应用手动new的对象也不因类上有@PreDestroy就获得容器销毁待遇。

关闭网络客户端或线程池之前，应停止新接纳、等待/取消在途并按业务保存未完成状态。只写close而不控制顺序，可能让消费者仍在用已关闭依赖。容器/OS强制终止和崩溃不保证钩子运行，关键数据必须在正常处理路径持久化。

**启动/停止与资源顺序。** 假定ResourceClient和Consumer分别实现SmartLifecycle，phase=0、100，Consumer依赖Client。生命周期处理器按依赖关系及phase启动（较小phase先）并反向停止（较大phase先）；显式依赖关系优先于phase排序。

~~~text
refresh / start: Client.start -> Consumer.start (开始接任务)
close / stop:    Consumer.stop -> Client.stop
destroy Beans:  Consumer销毁 -> Client销毁（已登记依赖关系）
~~~

Consumer.stop(Runnable callback)应停止接纳，并在受控时间内完成/处理任务后调用callback告知完成，否则LifecycleProcessor可能等待该phase超时；Boot3.5可配置 `spring.lifecycle.timeout-per-shutdown-phase`（常见默认30s，具体环境核实），不是无限等待保证。假设待处理任务3个，每个最长5秒串行，停止预算10秒：第三个可能未完成，必须有持久化任务状态/重新交付，不能依赖关闭钩子强制发送。若系统直接SIGKILL，两个停止动作都可能不执行；必须从已提交持久状态恢复。在Bean销毁回调抛错时通常记录异常并继续尝试其它销毁，但资源关闭函数仍需幂等且业务状态不能只依靠它。Prototype型临时文件/流由使用者try-with-resources管理。

## 五、Scope与并发：共享实例不等于安全实例

| Scope | 大致实例边界 | 常见陷阱 |
|---|---|---|
| singleton | 每容器每定义共享 | 请求特有字段被多线程覆盖 |
| prototype | 每次容器获取创建 | 注入singleton后并不会每调用刷新；销毁需调用者管 |
| request | Web请求范围 | 请求结束后异步任务继续使用，Scope可能已失效 |
| session | HTTP会话范围 | 同会话多个请求可能并发；不是天然线程隔离 |
| application | ServletContext范围 | 不等同任意Context内singleton的全部语义 |
| websocket | WebSocket会话范围 | 连接结束后的资源与订阅清理 |

把tenantId、当前用户或订单临时变量写进singleton字段，会串请求甚至串租户；优先方法局部值、显式参数和不可变依赖。构造器注入只固定依赖引用，不保证某个Map、客户端或缓存本身的并发行为。

短Scope注入长Scope可通过Scoped Proxy或Provider在使用时解析当前目标；这需要活跃作用域上下文。把request代理捕获到后台线程，并不自动延长HTTP请求或传播授权身份。异步场景应复制必要不可变数据并明确生命周期，而不是抓住整个请求对象。

request与session属于Web作用域，普通非Web Context可能不支持。测试若用简化容器，要明确没有模拟真实HTTP Scope，不把单次getBean成功当成跨请求隔离已验证。

### 5.1 用对象身份和并发时序验证Scope

假设Controller及OrderService均为单例，两个并发请求R1、R2，其中R1租户A、R2租户B。若在单例字段写入临时值 `currentTenant` 并稍后读取：

| 时序 | 线程 | 操作 | 字段值 |
|---|---|---|---|
| 1 | T1 | currentTenant="A" | A |
| 2 | T2 | currentTenant="B" | B |
| 3 | T1 | 发送订单时读字段 | 可能B，串租户 |
| 4 | T2 | 发送订单 | B |

即使改为volatile（保证可见性，不保证多步操作原子性）上述结果仍可能发生；把两个方法都加锁也不能保证一个跨方法业务流程的原子性。更好做法是 `submit(orderId, tenantId)` 用局部值贯穿调用链，并校验租户权限；共享可变计数器需另外使用合适同步/并发结构。

对于request scope，假定存在 `@RequestScope` 的RequestInfo，在常见Servlet场景默认是类作用域代理。singleton注入的是长期代理P，不是永久保存第一个请求实例。T1在R1内调用P.getTenant()→目标Q1，T2在R2内调用→Q2；R1生命周期内重复取同一逻辑request对象，另一请求不相同。请求结束Q1清理，随后无活动请求的后台线程调用P，无法解析当前scope（常见ScopeNotActiveException包装底层原因），并不自动继承R1。用ObjectProvider按需取对象也要活跃scope。若将后台消息保存为不可变 `new NotificationCommand(orderId, tenantId)`，工作线程使用明确传递、重新校验的业务身份，而不是保留RequestInfo代理。切忌简单复制整个ServletRequest/安全上下文就认为权限或生命周期无限延长。

Session S同时有浏览器两个标签页，R1/R2同S时session bean可能同一个实例，仍需并发控制；session不同才隔离同一作用域实例。Application scope按ServletContext而非任意父子ApplicationContext；websocket scope随对应WebSocket会话。没有注册相应web scope的裸AnnotationConfigApplicationContext不会模拟这些语义，测试需要真实适配web上下文。

## 六、AOP：代理边界、匹配规则和副作用

### 6.1 Aspect、Pointcut、Advice、Join Point

AOP（Aspect-Oriented Programming，面向切面）把多个模块共享的横切关注点集中表达。Aspect是切面模块；Pointcut选择哪些连接点；Advice定义连接点周围执行的行为；Spring代理式AOP主要拦截方法执行，不是任意字段读写和构造器事件。

Before在调用前，After Returning仅正常返回，After Throwing匹配异常，After类似最终观察，Around可包围调用并决定是否/何时proceed。Around若忘proceed，目标业务就不执行；若调用两次，可能重复副作用。切面不是注解本身在执行，仍有处理器、匹配和代理调用链。

日志、事务、安全、指标适合集中治理，但核心审批、付款顺序和补偿决策应显式出现在应用流程。切面过多时同一方法发生什么难以发现，必须控制范围、文档和测试。

**从匹配到调用链。** 假设 `OrderService.submit(long)` 返回订单号或抛业务异常，监测切面只应覆盖该模块public方法，使用 `execution(* demo.order..*.*(..))`（示意，匹配demo.order及子包中的方法；若严格只public应写 `execution(public * demo.order..*.*(..))`），或者 `@annotation(demo.order.Timed)` 选择标注的方法。Pointcut不是权限本身；范围越宽，越可能意外拦截基础设施或健康检查。Advisor可理解为Pointcut+Advice；自动代理创建器在Bean生命周期中寻找适用Advisor、包装Bean。外部调用时匹配目标类/方法与动态参数条件，建立/复用相关拦截链。

~~~text
caller -> Proxy
           -> timing interceptor: start
              -> authorization interceptor: check
                 -> target OrderService.submit(42)
              <- return 或 throw
           <- timing interceptor: finally
       <- result 或原异常
~~~

Spring AOP的MethodInvocation.proceed概念上沿适用的MethodInterceptor逐个推进，最终调用target。@AspectJ风格使用ProceedingJoinPoint.proceed()可控制是否进入后面链。不同Advice的行为（假定它就在本次调用有效链上，附近其它Advice没有改变结果）：

| Advice | target正常return "OK" | target抛IllegalStateException |
|---|---|---|
| Before | 调用前执行 | 调用前执行；若Before自身抛错，target根本没执行 |
| AfterReturning | 正常返回后执行，可读取返回结果（不能靠它换掉返回引用） | 不触发正常返回逻辑 |
| AfterThrowing | 不触发 | 匹配异常类型才触发 |
| After | finally式退出时执行 | 同样执行 |
| Around | 调用proceed并返回结果，或主动短路/替换 | 可以catch/rethrow；吞异常会改变上层看到的失败 |

例如订单写入计数初始0；Around不调用proceed且直接返回OK，计数仍0，调用方却收到成功；调用proceed两次且目标每次写一次，计数可能2。幂等/重试策略必须由真实业务约束决定，不允许在日志Around中无意重复调用。若需求只是记录参数，优先使用更窄的Advice。

注解匹配与拦截链来源不同：在普通Java类上写@Timed只有元数据；必须将Aspect作为Bean注册（@Aspect本身不是Component）、启用自动代理基础设施（如Framework `@EnableAspectJAutoProxy` 与所需AspectJ类库），并通过代理进入匹配方法。若使用Boot3.5的AOP自动配置且AspectJ在类路径满足条件，可自动注册。注解保留策略和代理查找方式需要对应框架约定。

### 6.2 JDK代理与类代理：final的结论要带条件

JDK动态代理通过接口实现调用转发，消费者应按暴露接口使用，不可随意强转为目标实现类。类代理（Spring中的CGLIB机制）通过生成目标子类实现拦截，final类无法被继承，final方法不能被覆盖，private方法也不能通过这种覆盖被拦截。

不能把“final方法永远不能被任何Spring AOP拦截”作为无条件结论：JDK接口代理接收接口调用后转发到目标，目标实现方法是否final与子类覆盖是不同问题。另一方面，不在接口暴露范围内的方法也不能借JDK代理随意调用。

框架通常依据接口和配置决定代理方式，Boot及显式设置可能改变选择，应该检查运行时代理而非只背默认。即使类代理可覆盖某些非public方法，具体@Transactional或方法安全功能的可见性约束仍按目标版本与机制验证，不把代理能力等同每个注解的全部规则。

| Scenario（目标声明接口Work） | JDK接口代理 | Spring CGLIB子类代理 |
|---|---|---|
| 调用Work接口声明的public方法 | 可拦截 | 可拦截（方法可覆盖且匹配） |
| 目标实现方法final | 仍可从接口代理转发并拦截 | 不可覆盖，无法靠类代理拦截该方法 |
| 实现独有public方法、不在暴露接口 | 代理不暴露该方法 | 可以拦截（可覆盖且匹配） |
| private/static方法 | 不经接口实例代理 | 不可通过覆盖拦截 |
| 目标类本身final | 可通过接口代理 | 无法正常创建类代理 |
| 通过代理强制转换目标实现类 | ClassCastException（JDK代理不是该类子类） | 通常可赋值为目标类，但仍不是原对象身份 |

这里的“可”不是必然执行Advice，还取决于匹配、基础设施及真实调用边界。原生Framework根据接口和配置选代理；Boot3.5 AOP自动配置默认倾向CGLIB，可设 `spring.aop.proxy-target-class=false` 采用接口代理（缺少合适接口时仍可能采用类代理）。不要只看配置猜类型；用 `AopUtils.isAopProxy(bean)`、`isJdkDynamicProxy`、`isCglibProxy`、`getTargetClass`诊断。若需要接口代理，依赖声明使用接口，而非要求它能强转private实现。不能在生产为绕开安全/事务直接解包target。

### 6.3 自调用为什么绕过

外部调用进入代理，再经过拦截器到目标；目标内部this.other()直接调用自身，没有回到代理，相关Advice不会因此再次触发。把代理改为CGLIB不自动解决自调用，因为目标内部调用边界仍未经过外部代理链。

典型例：public submit调用同类@Transactional persist，事务未按预期生效；修复可以把persist移到另一个明确事务协作者，由注入的代理调用，或使用显式事务API。切面织入（例如AspectJ方式）是不同模型，有构建/运行配置代价，不是“换个注解”即可。

自注入或AopContext取当前代理会把业务耦合到代理配置，可能涉及循环/线程上下文并降低测试性，作为特殊选择要说明代价。new Service绕过容器获得的是普通目标对象，注解不会自动注入拦截行为。

**两个调用边界，四次具体调用。** 目标实现如下（片段，假定Outer/Inner均为public）：

~~~java
public void outer() { this.inner(); }
public void inner() { writes++; }
~~~

令切面匹配两个方法、计数hits=0，target.writes=0：

| 操作 | hits累计 | writes累计 |
|---|---:|---:|
| proxy.outer() | 1 | 1 |
| proxy.inner() | 2 | 2 |
| target.inner()（直接引用） | 2 | 3 |
| proxy.outer() | 3 | 4 |

这是代理边界与业务实际执行次数的区别，@Transactional放inner只意味着从代理调用inner且事务匹配时才进入事务拦截器。若outer本身由外部代理进入且已有事务，内部inner仍在该上下文里运行；但inner注解自己的传播、只读或回滚配置未通过独立拦截器应用。不要把“自调用未拦截”误说成“必定无事务”。将inner拆成另一个Bean，outer注入其代理并调用，就会重新进入对应链；若想使用编程式TransactionTemplate，可明确回调边界，事务条件和传播细节见[Spring Data JPA、事务传播与连接池](04-Spring-Data-JPA、事务传播与连接池.md)。

配置类@Configuration增强的自调用用于@Bean语义（第二节）；这与普通Spring AOP目标实例的this.outer/inner不同。若启用AopContext.currentProxy，需要exposeProxy且仅在相应代理调用上下文中可取；换线程或直接调用可能失败。不要因AOP修复而引入容器级循环依赖。

### 6.4 顺序、异常与异步边界

多个切面顺序会改变行为：重试包事务表示每次尝试可能新事务，事务包重试可能在一个已失败事务中继续。安全校验应在副作用之前，指标需说明包含排队、重试还是单次方法耗时。用@Order等明确相对顺序后仍要以集成测试验证，不靠扫描偶然顺序。

Around应在finally记录结束和耗时，异常按原契约传播；捕获Exception后返回null会掩盖失败、破坏事务判断和监控。日志避免写密码、令牌和完整请求体。指标Tag若把每个用户ID当维度，会形成高基数成本与内存问题。

若方法返回CompletableFuture或Publisher，普通Around计时到方法返回只测到提交/组装，不是异步业务完成。要通过返回类型对应的完成/终止信号记录，区分成功、异常和取消；也要避免装饰时重复订阅或改变线程和上下文。

**顺序是嵌套，不是简单“先后一列”。** 令TimingAspect @Order(0)，RetryAspect @Order(10)，两个匹配同一目标；数值较小优先进入、最后退出。假设Retry为可安全重试的操作，第一尝试抛临时错误，第二成功：

~~~text
Timing start
  Retry start
    attempt 1 -> target throws
    attempt 2 -> target returns OK
  Retry end
Timing end (结果OK，包含两次尝试)
~~~

如果把Retry优先级调到更高（例如-10），则Timing在每次尝试内部执行两次，第一条失败、第二条成功。若两Aspect未指定相对顺序，不能凭方法声明先后做契约。对于事务拦截，每次尝试在外层重试中重新进入事务边界较容易形成独立尝试；若外部已存在事务且传播加入同一事务，也不一定新建。回调吞异常导致事务拦截看到正常返回或已经被标记rollback-only，结果并不等同业务成功；真正事务需以数据库状态验证。只在有幂等性/重试预算的情况下做重试，不把此教学推演当生产重试实现。

普通同步Around可使用以下片段，假定 `recordOutcome` 不抛异常且不写敏感内容，生产监控失败不得覆盖原业务异常：

~~~java
@Around("execution(public * demo.order..*.*(..))")
public Object time(ProceedingJoinPoint pjp) throws Throwable {
    long start = System.nanoTime();
    boolean success = false;
    try {
        Object result = pjp.proceed();
        success = true;
        return result;
    } finally {
        recordOutcome(success, System.nanoTime() - start);
    }
}
~~~

给定t=0进入，t=2ms返回未完成Future，t=55ms异步处理成功，finally看到2ms及“正常返回”，不是55ms及真实成功。若Future在t=55ms异常完成，计时器仍误记成功。需要按返回类型绑定完成信号，例如 `future.whenComplete((v,e) -> record(...))`；如果不希望改变原业务Future，挂载观察回调后返回原Future，观察回调应隔离异常与开销。对冷Publisher，方法返回只构建Pipeline，真正执行从订阅开始，需在订阅生命周期内计时并在完成/错误/取消终止时记录，不能由切面擅自subscribe造成第二次副作用。CompletableFuture与响应式细节详见[异步与响应式章节](../01-Java核心与JVM/03-CompletableFuture、虚拟线程与响应式编程.md)。

## 七、自动配置：默认装配是一套有条件的规则

### 7.1 Component Scan与Auto-configuration不同

组件扫描按包发现应用组件；自动配置按候选清单导入配置类，再依类路径、配置属性和已有Bean等条件提供默认能力。SpringBootApplication把常见入口能力组合起来，但不会无条件扫描所有依赖jar的所有包。

Boot3.5的自动配置类使用@AutoConfiguration，通过META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports列出候选，每行一个全限定类名。不要把Boot2时代某些spring.factories注册教程直接当Boot3.5自动配置注册方式，也不要笼统说spring.factories在所有用途消失。

自动配置应放独立包且通过导入发现，不依赖宽泛组件扫描；不要让库擅自扫描消费者整个应用。依赖传递是Starter的职责之一，默认Bean及条件是Auto-configuration的职责，两者可以分模块发布，也可在简单库内组织。

**一次实际装配决策如何从jar走到BeanDefinition（Boot3.5.0源码对应）。** `@SpringBootApplication`组合SpringBootConfiguration（配置类）、EnableAutoConfiguration（导入默认配置）和ComponentScan（通常从启动类包向下）。启动类 `demo.app.Main` 的扫描不会天然扫到独立库 `demo.notify`；自动配置可以完全不在扫描范围。

~~~text
@EnableAutoConfiguration
    -> AutoConfigurationImportSelector (DeferredImportSelector)
        -> ImportCandidates读取各jar的*.AutoConfiguration.imports
        -> 去重、处理exclude、预过滤、排序/分组导入
    -> ConfigurationClass解析及条件
        -> 已可见的用户定义 / 类路径 / Environment
        -> 注册匹配的自动配置及@Bean定义
    -> 正常Bean生命周期/依赖解析
~~~

DeferredImportSelector意味着自动配置导入通常在普通配置处理后，从而提供user-bean先于默认定义的退让机会。不是所有条件在同一阶段一次性执行：class条件可能提前预过滤，Bean条件取当时已处理的定义，配置类或工厂方法也可各自判断；这不是运行时每来一个请求重新查询jar。ImportSelector负责选择导入类，不会直接完成所有对象实例化。Boot3.5的@AutoConfiguration本身使用`@Configuration(proxyBeanMethods=false)`，默认不拦截配置方法间调用，因此@Bean参数装配更合适。显式排除可用`@SpringBootApplication(exclude=SomeAutoConfiguration.class)`或`spring.autoconfigure.exclude`；排除的是自动配置，不等于删除用户注册Bean。

### 7.2 条件判断的输入与时机

ConditionalOnClass检查相关类可用，ConditionalOnProperty检查配置值，ConditionalOnMissingBean在条件评估可见定义范围内决定是否补默认Bean。条件匹配不是随运行流量每次重算，改配置也不等于已存在对象自动热切换。

MissingBean与配置处理顺序有关；自动配置应遵守相关顺序机制，声明足够明确的返回类型，让类型条件能判断。before/after主要安排配置定义处理，不保证任意Bean按该顺序实例化；真正初始化依赖应表达在依赖图，必要时用合适的DependsOn等机制。

类路径条件包围的方法若在签名中直接引用不存在的可选类，类加载可能在预期条件生效前遇到问题。可隔离到受条件保护的嵌套配置，并使用适当的name形式等方式，按Boot文档验证。不能只加一个OnClass就认为任意引用位置安全。

**条件真值表。** 以8节 `@ConditionalOnProperty(prefix="demo.notify", name="enabled", havingValue="true", matchIfMissing=true)` 和 `@ConditionalOnMissingBean(Notifier.class)` 为例，假设没有其他条件，应用先注册用户配置：

| Environment有效值 | 已有默认候选Notifier | 注册默认LoggingNotifier? | 原因 |
|---|---|---|---|
| 无enabled属性 | 0 | 是 | matchIfMissing=true |
| true 或 TRUE | 0 | 是 | havingValue大小写不敏感 |
| false | 0 | 否 | 属性不匹配 |
| treu 或空值（显式存在） | 0 | 否 | 不是true；matchIfMissing不救错误值 |
| true | 1 | 否 | 缺失条件不匹配，退让 |
| false | 1（用户自有） | 否 | 关闭默认配置，不删除用户实例 |
| true | 2 | 否 | 已存在；OrderService单值注入仍需消歧 |

若省去havingValue（默认空字符串），属性存在且值不是false时通常就匹配，所以"treu"也会被视为启用；不要把它当布尔解析/校验。若name数组指定多个属性，则每个都必须满足。以上按Boot3.5.0 OnPropertyCondition源码核查。MissingBean按类型检查时会忽略某些非autowire/default候选（3.5源定义），默认SearchStrategy.ALL考虑父容器；使用 `search=SearchStrategy.CURRENT` 才限制当前Context。比如父容器已注册Notifier，默认条件可能退让；CURRENT时子容器可补默认，实际注入仍需处理父子可见性。具体类型、name、ignored属性的条件约束不同，不应把“存在任意对象”当作所有MissingBean规则。

**类路径条件不能靠方法签名事后拦住类链接。** 设SDK类 `vendor.SdkClient` 为可选依赖。如果外层配置类直接声明 `@Bean @ConditionalOnClass(SdkClient.class) SdkClient client()`，JVM/反射解析该类的方法时可能已需要解析SdkClient，缺包先出现NoClassDefFoundError。将有直接类型引用的代码放受条件保护的独立嵌套类：

~~~java
@AutoConfiguration
class OptionalSdkAutoConfiguration {
    @Configuration(proxyBeanMethods = false)
    @ConditionalOnClass(name = "vendor.SdkClient")
    static class SdkOnly {
        @Bean
        @ConditionalOnMissingBean(vendor.SdkClient.class)
        vendor.SdkClient sdkClient() {
            return new vendor.SdkClient(); // 假设SDK提供无参构造；教学片段
        }
    }
}
~~~

当SDK不存在，外层仍可被加载和分析，嵌套配置的class条件先否决；存在则走工厂方法及类型条件。真实SDK构造参数按库API，不能编译/运行此虚构SDK片段。Boot类级条件可通过ASM读取注解元数据而不加载可选类；组合元注解另需关注name形式。建议将可选类型引用保持在隔离配置内，并用实际依赖及FilteredClassLoader验证。

### 7.3 Back-off不等于同名覆盖

自动配置提供默认实现，应用显式声明同类型Bean时默认配置退让（Back-off），是可预期的扩展点。不要混成“允许同名Bean定义后者覆盖前者”；同名冲突和缺失条件判断是两回事，覆盖设置还可能受Boot配置限制。

例如企业提供Notifier实现，默认LoggingNotifier不注册；若同时给两个企业实现，应让应用明确Qualifier/Primary或设计策略集合，而不是自动配置偷偷选择最后一个。扩展契约越清楚，升级和排障成本越低。

在应用注册 `@Bean("notifier") String marker() {return "marker";}` 时，类型条件看不到Notifier，默认方法仍尝试注册Bean名notifier。Boot3.5默认禁止同名定义覆盖，因此可能直接触发BeanDefinitionOverrideException而非退让。改用户Bean名、修契约或为定义设计合理名称；不要将 `spring.main.allow-bean-definition-overriding=true` 当修复所有冲突的通用方式。另一个误区是用户定义 `@Bean Object enterprise() {return new EnterpriseNotifier();}`，定义阶段返回类型Object无法充分暴露Notifier信息，MissingBean可能误判并补默认；若确需该扩展，工厂返回EnterpriseNotifier具体类型（或至少Notifier接口）。用户定义后续两个实现仍由第3节候选规则解决。

配置顺序场景：AutoConfigA和AutoConfigB都补Notifier，假设B应该是默认更优选择，如果A先登记默认，B的MissingBean可能退让；设置A `@AutoConfiguration(after=B.class)` 表达定义次序，A看到B的定义才退让。然而A的其它Bean是否在B的对象实例化之后，仍由构造依赖或DependsOn决定，不是after属性能保证。若用户注册自己的Notifier，两个默认都应退让；测试矩阵应覆盖三种组合。

## 八、一个完整的最小自动配置设计


以下是一个可供读者独立组装/运行的最小Maven工程，固定Boot3.5.0（Framework6.2系列，由Boot依赖管理确定实际patch），Java17+。本环境没有Maven/Spring依赖，Spring实验和测试只做静态核对、未执行；不要把预期输出当作实测。所有文件放入新的实验目录，不必启动真实网络服务。

~~~text
notify-demo/
  pom.xml
  src/main/java/demo/notify/Notifier.java
  src/main/java/demo/notify/LoggingNotifier.java
  src/main/java/demo/notify/NotifyProperties.java
  src/main/java/demo/notify/NotifyAutoConfiguration.java
  src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
  src/test/java/demo/notify/NotifyAutoConfigurationTest.java
  src/test/java/demo/consumer/DiscoverySmokeTest.java
~~~

~~~xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.0</version>
        <relativePath/>
    </parent>
    <groupId>demo</groupId>
    <artifactId>notify-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties><java.version>17</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
~~~

这是实验库/测试工程，非可部署Web应用，无需Boot重打包插件；`mvn test`会解析依赖，编译并运行测试，`mvn package`可生成普通库jar（含imports资源）。如果环境无依赖仓库访问就会在依赖解析失败，不代表Bean装配错误。生产需使用维护中的patch版本和相应安全升级策略，固定3.5.0仅为可重复的机制基线。


### 8.1 契约与默认实现

~~~java
// Notifier.java
package demo.notify;
public interface Notifier {
    void send(String message);
}
~~~

~~~java
// LoggingNotifier.java
package demo.notify;
public final class LoggingNotifier implements Notifier {
    private final String prefix;
    public LoggingNotifier(String prefix) { this.prefix = prefix; }
    @Override public void send(String message) {
        System.out.println(prefix + ": notification accepted");
    }
}
~~~

示例只输出受控固定内容，不记录业务message，避免把敏感通知正文写日志。它不是可靠投递系统，也不保证远端收到；send返回语义应在真实适配器契约中定义。final类没问题，因为本例未要求对它使用类代理；若将来增加AOP，应重新检查代理类型。

### 8.2 类型化属性与条件配置

~~~java
// NotifyProperties.java
package demo.notify;
import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties("demo.notify")
public class NotifyProperties {
    private String prefix = "demo";
    public String getPrefix() { return prefix; }
    public void setPrefix(String prefix) { this.prefix = prefix; }
}
~~~

~~~java
// NotifyAutoConfiguration.java
package demo.notify;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

@AutoConfiguration
@EnableConfigurationProperties(NotifyProperties.class)
@ConditionalOnProperty(prefix = "demo.notify", name = "enabled",
        havingValue = "true", matchIfMissing = true)
public class NotifyAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean(Notifier.class)
    LoggingNotifier notifier(NotifyProperties properties) {
        if (properties.getPrefix() == null || properties.getPrefix().isBlank()) {
            throw new IllegalArgumentException("demo.notify.prefix must not be blank");
        }
        return new LoggingNotifier(properties.getPrefix());
    }
}
~~~

消费者可用demo.notify.enabled=false关闭这一默认能力；这意味着依赖必需Notifier的应用仍需自定义实现，否则启动应失败，不能“关闭就默认业务不需要”。prefix在默认Bean创建时校验，不是所有可能场景的全局配置验证；若要求不论是否back-off都校验，可用合适的配置属性校验并测试。

@EnableConfigurationProperties注册属性绑定。属性类与使用它的Bean分开，便于文档和测试；复杂属性应有单位、默认值、验证、敏感标记和升级兼容策略，不能用几十个随意的@Value字符串散落业务中。

此处返回具体LoggingNotifier而条件显式使用Notifier.class：工厂定义暴露足够类型元数据，用户只需实现接口即可触发退让。若省略条件参数、不带其它条件限制，@Bean方法的返回类型会成为默认匹配目标；此时具体返回类型可能只检查LoggingNotifier，用户的EnterpriseNotifier未能退让，这正是需要显式声明替换契约的原因。

### 8.3 发现清单与元数据

在jar资源路径META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports中写一行：

~~~text
demo.notify.NotifyAutoConfiguration
~~~

自动配置候选清单负责“被发现”；spring-configuration-metadata.json负责属性工具提示等元数据，可用配置处理器生成，二者不是同一个文件。元数据不负责创建Bean，也不能代替运行时属性验证。

Starter应声明明确依赖、支持版本与配置说明，避免拉入不必要Web/数据库组件。默认值要保守，例如不自动启用外部付款或强制开放管理端口；库提供的隐式行为会影响所有消费方，升级应有兼容与退让测试。

### 8.4 ApplicationContextRunner验证什么

测试片段需导入Boot测试工具、JUnit5及AssertJ，并按上述文件包结构编译：

~~~java
package demo.notify;
import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import static org.assertj.core.api.Assertions.assertThat;

class NotifyAutoConfigurationTest {
    private final ApplicationContextRunner runner =
        new ApplicationContextRunner().withConfiguration(
            AutoConfigurations.of(NotifyAutoConfiguration.class));

    @Test void providesDefault() {
        runner.run(context ->
            assertThat(context).hasSingleBean(Notifier.class));
    }
    @Test void backsOff() {
        Notifier custom = message -> {};
        runner.withBean("customNotifier", Notifier.class, () -> custom)
            .run(context -> {
                assertThat(context).hasSingleBean(Notifier.class);
                assertThat(context.getBean(Notifier.class)).isSameAs(custom);
            });
    }
    @Test void disabledMeansNoDefault() {
        runner.withPropertyValues("demo.notify.enabled=false")
            .run(context ->
                assertThat(context).doesNotHaveBean(Notifier.class));
    }
    @Test void rejectsBlankPrefix() {
        runner.withPropertyValues("demo.notify.prefix=")
            .run(context -> assertThat(context).hasFailed());
    }
}
~~~

这些测试检验默认存在、显式替换、关闭和错误配置四条边界，不能只测“容器启动成功”。因为直接指定AutoConfigurations，它不证明jar候选清单打包和消费者真实发现已正确；还应有使用实际Starter的独立消费应用烟测，检查资源清单、类路径缺失、升级和管理端暴露。

本次环境无独立javac/Maven命令及Spring依赖，以上基于Spring的Java及测试未实际编译运行，已人工检查导入、Bean类型、条件与预期。不能把测试代码存在宣称为测试通过，也不把日志默认实现说成真实消息投递。

### 8.5 独立消费入口检验“被发现”而不是强行导入

上述ContextRunner只验证被明确选中的配置。再添加下列测试：消费方位于与库不同的包，不声明 `@Import(NotifyAutoConfiguration.class)`、不扫描库包，让EnableAutoConfiguration自己读取imports资源。

~~~java
package demo.consumer;
import demo.notify.Notifier;
import org.junit.jupiter.api.Test;
import org.springframework.boot.SpringBootConfiguration;
import org.springframework.boot.WebApplicationType;
import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.boot.builder.SpringApplicationBuilder;
import static org.assertj.core.api.Assertions.assertThat;

class DiscoverySmokeTest {
    @SpringBootConfiguration
    @EnableAutoConfiguration
    static class ConsumerApp {}

    @Test void importsResourceIsDiscovered() {
        try (var ctx = new SpringApplicationBuilder(ConsumerApp.class)
                .web(WebApplicationType.NONE)
                .properties("demo.notify.enabled=true",
                        "demo.notify.prefix=smoke")
                .run()) {
            assertThat(ctx.getBeansOfType(Notifier.class)).hasSize(1);
            ctx.getBean(Notifier.class).send("example");
        }
    }
}
~~~

预期：正常启动，无网络Web端口，取到唯一LoggingNotifier并打印 `smoke: notification accepted`。移除imports资源再clean test，ContextRunner四项可能仍成功，因为它直接导入配置；DiscoverySmokeTest则找不到Notifier并失败。它验证真实Boot候选发现（测试类路径资源），不证明最终发布jar正确打包；用 `mvn clean package` 后 `jar tf target/notify-demo-1.0-SNAPSHOT.jar` 检查imports路径，并在单独消费方工程依赖该jar进行烟测。若同名资源在别的jar中或测试环境注入额外定义，需要隔离测试，一次只改一个前提。这里所有Spring/Maven命令仍未执行。

完整验证矩阵（预期，不是假装运行结果）：

| 测试输入 | 预期可观察结果 |
|---|---|
| 默认ContextRunner | 单个Notifier，类型LoggingNotifier |
| withBean("customNotifier", Notifier.class, () -> custom) | 仅custom，引用身份一致 |
| enabled=false | 没有默认Notifier |
| prefix为空且默认创建 | Context startup failure，IllegalArgumentException根因 |
| imports存在 / 移除后clean | 消费入口分别发现 / 无默认Notifier |
| 用户同时提供两个合格Notifier，业务需一个 | 默认退让；业务必须消歧否则依赖失败 |
| 可选SDK缺失、受保护配置 | 仅SDK子配置不注册；其他部分正常 |

条件评估只说明装配路径，无法替代真实发送、数据库事务、WebScope、权限等业务测试。

## 九、最小代理实验：理解自调用而不是只背结论

下面单文件依赖spring-aop及spring-core等匹配版本依赖，演示ProxyFactory/JDK接口代理，不需要完整Boot应用。public类放ProxyBoundaryDemo.java，JDK17+。它验证调用路径，不验证数据库事务或注解扫描。

~~~java
import java.util.concurrent.atomic.AtomicInteger;
import org.aopalliance.intercept.MethodInterceptor;
import org.springframework.aop.framework.ProxyFactory;

public class ProxyBoundaryDemo {
    public interface Work {
        void outer();
        void inner();
    }
    static class Target implements Work {
        public void outer() { inner(); }
        public void inner() { System.out.println("business"); }
    }
    public static void main(String[] args) {
        AtomicInteger intercepted = new AtomicInteger();
        ProxyFactory factory = new ProxyFactory();
        factory.setTarget(new Target());
        factory.setInterfaces(Work.class);
        factory.addAdvice((MethodInterceptor) invocation -> {
            intercepted.incrementAndGet();
            return invocation.proceed();
        });
        Work proxy = (Work) factory.getProxy();
        proxy.outer();
        if (intercepted.get() != 1) throw new AssertionError(intercepted.get());
        proxy.inner();
        if (intercepted.get() != 2) throw new AssertionError(intercepted.get());
        System.out.println("intercepted=2");
    }
}
~~~

outer经代理计一次，目标内部inner直接调用不经过代理；随后从外部调用proxy.inner再计一次。业务输出两次，拦截总数2，不是3。此实验未运行，结果是按代理语义推导；真实@Transactional还需启用基础设施、真实事务管理器并用数据库回滚结果验收。

类上/方法上写注解只是元数据；代理工厂、切面识别、匹配条件和调用边界缺一不可。排查不能只截图注解证明“Spring坏了”。

### 9.1 无依赖的实际Java实验：代理调用与完成时刻

上面的Spring ProxyFactory仍未运行。为了不把原理仅停留在文字，另用JDK自己的动态代理验证可执行的基础机制，并对手动DI和Future完成行为做断言。注意：这是JDK实验，不是Spring AOP/Bean生命周期或Boot测试；Spring实现仍以其源码和文档核验。

保存为 PlainJavaBoundaryLab.java：

~~~java
import java.lang.reflect.*;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class PlainJavaBoundaryLab {
    interface Notifier { void send(String msg); }
    record OrderService(Notifier notifier) {
        void submit(long id) { notifier.send("order=" + id); }
    }
    public interface Work {
        void outer();
        void inner();
        void fail();
    }
    static final class Target implements Work {
        public void outer() { inner(); }
        public final void inner() { System.out.println("business"); }
        public void fail() { throw new IllegalStateException("failed"); }
    }
    public static void main(String[] args) {
        List<String> sent = new ArrayList<>();
        new OrderService(sent::add).submit(42);
        if (!sent.equals(List.of("order=42"))) throw new AssertionError(sent);
        System.out.println("manual DI=" + sent);

        AtomicInteger hits = new AtomicInteger();
        Work target = new Target();
        Work proxy = (Work) Proxy.newProxyInstance(Work.class.getClassLoader(),
            new Class<?>[]{Work.class}, (p, method, argv) -> {
                hits.incrementAndGet();
                System.out.println("enter " + method.getName());
                try {
                    return method.invoke(target, argv);
                } catch (InvocationTargetException e) {
                    throw e.getCause();
                } finally {
                    System.out.println("exit " + method.getName());
                }
            });
        proxy.outer();
        proxy.inner();
        if (hits.get() != 2) throw new AssertionError(hits.get());
        try {
            proxy.fail();
            throw new AssertionError("exception swallowed");
        } catch (IllegalStateException expected) {
            System.out.println("caught=" + expected.getMessage());
        }
        if (hits.get() != 3 || Target.class.isInstance(proxy))
            throw new AssertionError();
        System.out.println("hits=" + hits.get() + ", proxyIsTarget=false");

        CompletableFuture<String> future = new CompletableFuture<>();
        AtomicInteger completions = new AtomicInteger();
        future.whenComplete((v, e) -> {
            completions.incrementAndGet();
            System.out.println("completion=" + (e == null ? v : "error"));
        });
        if (completions.get() != 0) throw new AssertionError();
        System.out.println("returned incomplete future");
        future.complete("ok");
        if (completions.get() != 1) throw new AssertionError();
    }
}
~~~

命令（JDK11+ source launcher，实验使用OpenJDK21且record语法需Java16+）：

~~~bash
java -Xmx128m PlainJavaBoundaryLab.java
~~~

实际运行于Debian OpenJDK 21.0.13.1 (build 21.0.13.1+2-1-deb13u1-Debian)，退出码0，输出：

~~~text
manual DI=[order=42]
enter outer
business
exit outer
enter inner
business
exit inner
enter fail
exit fail
caught=failed
hits=3, proxyIsTarget=false
returned incomplete future
completion=ok
~~~

解析：manual DI把消息写入测试List，不依赖容器。Work接口代理把调用交给InvocationHandler，outer内目标调用inner仍是目标自身，日志只有enter outer一次；第二次外部inner即使实现方法final仍由接口代理拦截。目标是final class也不影响JDK代理，因为代理实现Work而非继承Target。第三次fail在method.invoke时以InvocationTargetException包装，实验重新抛出cause使调用者获得真正业务异常，finally仍执行。没有unwrap时，调用方可能看到反射包装或UndeclaredThrowableException（取决于异常与接口声明），不应由监控切面默默吞异常。最后Future返回时尚未完成；whenComplete回调在complete("ok")后才执行。这里使用手动完成、无睡眠时序依赖，并不证明生产Future在同一线程执行。

此实验验证纯Java的对象/接口/异常/完成信号机制，可帮助理解Spring代理设计；没有实际验证Spring自动代理创建器、CGLIB及其拦截链、容器生命周期、事务资源或异步框架集成。

## 十、启动、代理与条件装配的排障流程

### 10.1 依赖缺失或多候选

从第一条根因异常与注入点开始，确认Bean定义是否被扫描/导入、条件是否匹配、包/模块是否正确。检查缺失类型是否实际由代理暴露，或@Bean返回类型过宽使类型推断不充分。多候选先查语义，不能直接开Bean覆盖让启动蒙混过去。

循环异常画出最小依赖环，区分业务结构、配置类自调用与基础设施过早创建；构造器循环应优先改职责。测试替身应在配置边界替换，而不是让生产代码主动查一个特殊“testBean”。

### 10.2 代理行为未生效

依次确认对象是否由容器管理、调用者拿到的是代理还是手动new目标、切面/事务/安全基础设施是否启用、Pointcut与注解是否匹配、方法是否对当前代理可拦截、是否自调用。最后再看异常传播、顺序与具体功能限制。

初始化中调用、异步回调换线程和直接对象引用都可能绕开预期边界。集成测试应验证实际业务效果，如失败后的数据库状态、安全拒绝时无副作用、指标成功/失败分类，而非只断言对象类名包含Proxy。

### 10.3 自动配置为何生效或未生效

Boot可通过debug启动日志查看条件评估信息；Actuator的conditions端点展示条件匹配原因，beans和configprops可辅助核对实例与属性。它们有依赖、访问许可及HTTP/JMX暴露条件，不是只装Starter就都向外开放。

先看候选是否发现，再看每条正/负条件、实际属性来源、用户定义的Bean与配置顺序。某个类路径条件未满足时，不要只问“依赖pom写了没有”，应查运行时最终jar和版本冲突。配置文件内容也不等于生效值，环境变量/命令行等可能改变属性。

conditions、beans、env/configprops含内部结构或配置相关信息，需认证授权、网络边界与脱敏；不要为了排查把全部Actuator端点公开互联网。Condition Report证明的是装配决策，不证明外部连接、业务授权或数据正确性。

### 10.4 启动脆弱怎样演进

若@PostConstruct全量拉远端数据导致每次重启失败，先确定无该数据是否允许服务：必需则有界重试、明确失败和可观测启动；可选则允许降级并把状态放进readiness/业务响应。不能静默吞错又宣布ready。

将预热移到后台会改变接流时数据可用性；拆分初始化任务还要管理取消、重复启动、并发刷新和停机顺序。Spring提供生命周期工具，最终责任仍在应用契约。架构价值是降低启动级联故障，同时保留真实健康信号。

## 十一、Solution Architect视角：哪些机制带来收益，何时过度

构造器DI让依赖与替换明确，适合分层和模块演进；但为极小内部实现增加过多抽象，会增加导航成本。把供应商依赖隔离在适配器有意义，给每个无变化的数据类造工厂通常没有同等收益。

克制AOP可统一安全与观测，减少重复；过宽Pointcut、过多隐式重试、吞异常与异步计时误差会破坏可靠性。核心业务决策保持显式，把横切契约变成可测试标准，并对性能和高基数指标做预算。

自动配置降低多团队接入成本，但默认值、依赖冲突和升级会扩大影响面。可替换默认、关闭开关、类型化验证、条件报告和消费方测试构成治理基础。Starter不是把公司所有平台依赖一次拉进每个服务的理由。

AOT/Native Image等部署方式会对动态代理、反射与运行期注册有额外要求，需按目标版本工具链核实并测试；本章不把JVM运行通过直接当原生镜像也通过。选型还要考虑团队调试能力与发布成本，而非只比较启动毫秒数。

## 十二、完整面试回答与深入追问

**问：IoC、DI和Spring容器有什么关系？**

“IoC是控制反转的思想，DI是让对象声明协作者、由外部组装的一种方式。Spring容器按BeanDefinition创建、注入并管理对象生命周期。我倾向构造器注入必需依赖，让对象构造即有完整前提，测试可直接new替身；但final引用不代表整个对象不可变或线程安全。动态选择会限制在明确适配边界，不让领域代码到处getBean。”

**追问：构造器循环依赖怎么修？**

“先画最小依赖环，判断是否双向职责混在一起，提取查询端口或独立协调者。Lazy/Provider可延迟特定依赖，但会延后错误且不消除结构；异步事件还改变事务和失败语义，不为启动成功随意替换。”

**问：Bean生命周期和AOP有什么容易踩坑？**

“普通流程是构造、注入、初始化相关处理与回调、初始化后处理，再对外使用可能包装的代理。PostConstruct也由后置处理器参与，不应背成所有before都结束后才调用。初始化中不能依赖本对象最终代理，自调用事务方法可能没生效。销毁还受Scope和正常关闭边界限制，prototype和手动new资源要另管。”

**追问：CGLIB能解决this调用事务方法吗？**

“不能自动解决。外部代理转目标后，目标this调用仍没回到拦截链。我更倾向明确事务协作者或显式事务边界；AspectJ织入是另一种模型，需付配置和验证成本。”

**问：自动配置和Bean覆盖有什么区别？**

“自动配置根据类路径、属性和已有定义提供默认能力，MissingBean使默认退让；同名覆盖则是替换注册定义，两者不同。Boot3.5自动配置候选通过AutoConfiguration.imports发现，条件顺序也不等于实例创建顺序。我会测试默认、替换、关闭和错误配置，并用条件报告定位。”

**追问：一个计时Around是否能测Future任务总耗时？**

“普通finally只测到方法返回，可能只是提交任务。要在Future完成或Publisher终止时记录成功、异常、取消，同时避免重复订阅和高基数标签。指标边界要写清，不把异步提交时间当业务延迟。”

## 十三、扫雷自测与完整答案

### 13.1 构造器注入是否让Service线程安全？

不自动。它明确必要依赖并可固定引用，依赖对象、缓存和后续可变字段仍可能竞争。请求特有状态用局部值和参数，真正共享状态另定义同步与一致性，不依赖singleton或final口号。

### 13.2 singleton注入prototype，是否每次调用都有新对象？

不是，依赖在singleton装配时通常只解析一次。每次业务获取新对象需Provider或其他明确机制，并管理prototype后续资源销毁。Scope规定容器获取实例的边界，不改写任意Java方法调用。

### 13.3 @PostConstruct中调用自己的@Transactional方法安全吗？

不能据此保证事务Advice执行。初始化阶段目标与最终代理边界不同，this自调用本来也可能绕过代理。需要把工作放到明确事务协作者并验证真实事务效果，同时限定外部初始化时长与失败策略。

### 13.4 final方法是否一律不能使用Spring AOP？

需区分代理方式。类代理无法覆盖final方法；JDK接口代理拦截接口调用并转发到目标，与目标实现是否final不是同一约束。仍需方法暴露、Pointcut与具体功能规则匹配，不能凭一个final关键字作跨机制结论。

### 13.5 @Primary能否代替所有@Qualifier？

不能。Primary表达默认单候选优先，Qualifier表达特定语义选择或筛选。业务需要“客户通知”而默认是“审计通知”时，随意Primary虽可能消歧却选错协作者；集合注入也有自己的候选语义。

### 13.6 为什么MissingBean正确，默认仍可能不按预期退让？

检查配置处理顺序、条件可见定义范围、类型返回信息与容器层级，以及消费方是否真的注册目标Bean。条件是装配期决策，不是运行时实时查询；查Condition Report和实际定义，不盲开覆盖。

### 13.7 @PreDestroy能否保证宕机前一定把内存任务发完？

不能。强制kill或崩溃不保证回调，正常关闭也可能超时或依赖已失效。需要正常处理路径持久化、停止接纳、在途协调与恢复协议，不能把销毁回调当可靠消息存储。

### 13.8 ApplicationContextRunner测试通过是否证明Starter交付无误？

只证明该受控Context中指定配置的行为。直接导入配置绕过jar候选发现，未覆盖真实依赖组合、扫描、资源打包、WebScope和生产管理端安全。需要实际消费应用烟测及必要集成验证。

### 13.9 为什么不在业务里手动new一个注解Service？

可以构造普通对象用于明确纯逻辑测试，但它不会自动得到容器注入、生命周期或AOP。若业务依赖事务/安全等代理行为，生产调用必须经过相应管理边界，测试也需分清纯逻辑与基础设施验收。

### 13.10 自动配置把Notifier关掉后，OrderService启动失败是否一定是bug？

不一定。如果通知是应用必需依赖，关闭默认而未提供替代就应暴露缺失。若能力真可选，应用必须显式定义缺失行为与业务契约。自动配置开关不应静默改变必要业务保证。

## 十四、复习连接与速记

DI描述对象需要谁，Scope决定实例边界，生命周期规定何时初始化和释放，AOP规定哪些调用经过横切行为，自动配置决定什么条件下提供默认实现。把五者连接起来，才能解释“对象存在但代理没生效”“定义有了但依赖选错”“关闭配置后业务不能启动”。

速记：IoC思想、DI装配；构造必需依赖；定义不是实例；singleton不是线程安全；prototype注入不自动刷新；初始化不依赖自身代理；this调用绕过；final看代理方式；MissingBean是退让不是覆盖；imports发现、metadata提示；条件报告解释装配；真实效果需集成验收。

## 十五、来源与验证记录

核查日期：2026-11-11。Framework内容限定6.2、Boot限定3.5；已核查固定版本文档，避免无版本URL跳到7.x后混用。正文足以理解和作答，来源仅供核验。

- [Framework6.2依赖注入](https://docs.spring.io/spring-framework/reference/6.2/core/beans/dependencies/factory-collaborators.html)、[容器扩展点](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-extension.html)与[Java配置](https://docs.spring.io/spring-framework/reference/6.2/core/beans/java/basic-concepts.html)。
- [Framework6.2生命周期](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-nature.html)、[Scope](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-scopes.html)与[AOP代理](https://docs.spring.io/spring-framework/reference/6.2/core/aop/proxying.html)。
- [Boot3.5创建自动配置](https://docs.spring.io/spring-boot/3.5/reference/features/developing-auto-configuration.html)：候选、条件、属性与测试机制。
- [Boot3.5 Actuator端点](https://docs.spring.io/spring-boot/3.5/reference/actuator/endpoints.html)：conditions、beans及配置观测与暴露边界。

已原位覆盖原IoC/DI、构造器/字段/Service Locator、完整生命周期与PostConstruct、四类原Scope与共享状态、AOP横切/自调用/final/private、自动配置三类条件/条件报告/Starter属性默认与元数据、循环/歧义/代理/启动脆弱问题。新增完整实验与自测均有解释，未保留原提纲再追加详解。

验证范围：逐节自足性、原主题、代码与版本边界人工核对，Markdown标题/围栏/来源链接检查。当前只有Java运行时，无javac/Maven和Spring依赖，Java、代理实验及ContextRunner测试未编译运行；期望结果不是实测通过，真实事务、WebScope和Starter打包需按正文计划验证。
