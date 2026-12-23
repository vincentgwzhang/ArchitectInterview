# 03. Spring MVC、WebFlux 与请求处理模型

> 基线：Spring Framework 6.2.x、Spring Boot 3.5.x、Reactor Core 3.7.x（实验固定 Boot 3.5.0，按其 BOM 解析）；虚拟线程部分要求 Java 21+。场景与容量数字均为教学假设，不代表真实项目或基准测试。本文用具体请求、线程、订阅、连接和响应状态推演。底层并发 API 与 Reactive Streams 通用原理见[前一组 Java 并发章节](../01-Java核心与JVM/03-CompletableFuture、虚拟线程与响应式编程.md)；本章聚焦 Web 请求的框架执行边界，事务细节与安全鉴权分别见后续 Spring 章节。

## 1. 先区分阻塞、异步与响应式

阻塞（Blocking）指调用线程必须等待结果，例如 JDBC 查询未返回时，线程暂时无法处理其他任务。非阻塞（Non-blocking）指没有数据时不占住线程等待，由就绪事件通知后继续工作。异步（Asynchronous）指结果在之后交付：把阻塞查询交给线程池也是异步，但查询仍占用池中的线程。因此“返回 Future”不等于底层非阻塞。

响应式流（Reactive Streams）另外定义了生产者与消费者之间的协议：消费者订阅后通过 request(n) 表达还能接收多少元素，生产者按需求发出数据，并最终完成或报错。Reactor 的 Mono 表达零或一个结果，Flux 表达零到多个结果。它们是计算描述，不是结果已经完成的证明，更不意味着每个操作自动创建线程。

面试判断的核心是：等待发生在哪里，哪个资源在等待期间被占用，超过容量后在哪里排队，以及失败如何终止。MVC 与 WebFlux 都可以构建正确系统，也都可能因无限排队、阻塞依赖和错误重试而过载。框架选择无法取消下游数据库的容量边界。

例如商品详情请求并行读取库存和价格：同步写法可能顺序等待两次；异步可以让等待重叠，但总调用数仍是两次。若每个请求额外扇出十个子请求，即使使用非阻塞，连接、下游 QPS 和响应缓存仍可能先耗尽。应先减少不必要调用，再讨论承载等待的线程模型。

**把一次 HTTP 请求拆成资源占用。** 以下均假设连接已建立，不含 TLS、编解码与调度额外开销。R1 在 t=0 到达，需 5ms CPU 建请求、向库存发 I/O 等 200ms、用 5ms CPU 处理响应；R2 在 t=10 到达，只需 10ms CPU。假设只有一条平台工作线程（并无下游容量限制），两种执行关系为：

| 时间 | 同步阻塞 Servlet worker W1 | 单 event loop E1（真正非阻塞 I/O） |
|---|---|---|
| 0–5 | R1 发库存请求 | R1 发请求、登记回调 |
| 5–205 | W1 等库存，R2 进入可用 worker 等待队列 | E1 可处理 R2，10–20ms 输出 R2 |
| 205–210 | R1 得到数据并编码输出 | 库存就绪，E1 编码 R1 |
| 210–220 | W1 处理 R2 | E1 已可继续服务 |

这里 R1 延迟都是约210ms，非阻塞改善的是 R2 无需排在 R1 后面，不是把200ms 下游等待变为零。若 R1 调用 Thread.sleep(200) 或同步 SDK 而不是注册非阻塞 I/O，E1 与 W1 一样被占据。反过来若 R1 的 CPU 阶段本身耗200ms，E1 也不能在其间处理 R2。OS 调度有抢占，但同一 event loop 不会自动将一个业务回调拆成可交错执行的两段。若把 R1 发到另一个 worker 并返回 Future，W1 通常可以离开，但那个 worker 仍等200ms（异步而阻塞）。这三条路径必须分开描述。

| API/行为 | 结果何时交付 | 谁承担等待 |
|---|---|---|
| JDBC query | 同一调用栈返回 | 执行 JDBC 的线程/虚拟线程，通常仍占连接 |
| executor.submit(syncQuery) | Future 以后完成 | executor 中的执行线程等 JDBC |
| CompletableFuture.get / Mono.block | 在当前调用栈等待 | 当前线程；不要在事件线程使用 |
| 非阻塞 WebClient + Mono 组合 | 数据就绪经 onNext/onComplete 通知 | 网络连接及状态仍在途，事件线程在等待期间可做别事 |
| 虚拟线程同步 JDBC | 同一调用栈返回 | 虚拟线程保持栈/引用；受支持阻塞可卸载 carrier，但连接不释放 |

连接、数据库会话、任务/请求状态、CPU、数据缓冲与线程是不同资源。稳定系统中，Little's Law（L = 到达/完成率 λ × 平均在系统时间 W）用于估算平均在途量：100 requests/s × 0.2s = 20。若每个请求持有一个数据库连接200ms，则也约占20个连接；将 worker 从20增至1000 或把平台线程改成虚拟线程不改变实际 DB 单连接服务时间。已经过载时 L 不再能作为实际稳定并发测量；要观察队列是收敛还是持续增长。

Reactor 信号的方向：Subscriber 先获得 Subscription，request(n)/cancel 从下游向上游传播，onNext/onError/onComplete 从上游向下游传播。装配（assembly）创建描述；订阅（subscription）才使冷源开始运行。这里先建立这个模型，第3、6节将它落到服务器请求、调度和数据传输。

## 2. MVC：一次请求如何走过 Servlet 栈

### 2.1 正常同步请求的执行链

典型 MVC JSON 请求由容器接收，经过 Servlet Filter 链进入 DispatcherServlet。Filter 可以在进入 Spring MVC 之前处理认证、安全头、日志等；DispatcherServlet 是统一分派入口，不负责实现所有业务逻辑。

HandlerMapping 根据路径、HTTP 方法和媒体类型寻找处理器；HandlerAdapter 负责按约定调用它。调用前，参数解析器把路径、查询参数或请求体转换为方法参数，数据绑定和校验检查其合法性。Controller 调用业务服务，返回值由返回值处理器和消息转换器序列化为响应，例如 JSON。异常则由异常解析机制寻找适当映射，而不是任意异常都直接把堆栈发给客户端。

这解释几个常见现象：请求没有进入 Controller 也能被拒绝，因为认证、请求体解析或参数校验可能先失败；没有匹配的 HTTP 方法不是业务 Service 出错；JSON 序列化异常可能发生在业务成功之后。排障应按阶段定位，不能把所有 4xx/5xx 都归因于 Controller。

HandlerInterceptor 位于 MVC 处理器周围，可用于业务无关的处理器级观察，但不能替代完整安全过滤链。异步分派时还要考虑再次进入拦截器和 Filter 的条件，日志不得重复统计一次请求为两次。

**真实对象链（Servlet MVC，Spring Framework v6.2.7）。**

~~~text
HTTP request bytes
  -> Servlet container (HttpServletRequest / HttpServletResponse)
  -> Filter chain: Filter#doFilter(request,response,chain)
  -> DispatcherServlet#doDispatch
     -> HandlerMapping.getHandler -> HandlerExecutionChain(handler, interceptors)
     -> interceptor.preHandle
     -> HandlerAdapter.handle (RequestMappingHandlerAdapter for annotated methods)
        -> HandlerMethodArgumentResolver / WebDataBinder / HttpMessageConverter
        -> invoke Controller -> HandlerMethodReturnValueHandler
            -> @ResponseBody: choose converter, write response
            -> view name/ModelAndView: resolve view, render
     -> interceptor.postHandle (if synchronous successful invocation path)
     -> processDispatchResult / HandlerExceptionResolver
     -> interceptor.afterCompletion
  <- Filter unwinds (conditionally)
~~~

这并不是所有 handler 必然执行的固定清单。DispatcherServlet 是前端控制器（Front Controller），不直接做 Controller 的反射参数解析。HandlerMapping 返回 handler + interceptor 列表，多个映射器按顺序查询，HandlerAdapter 按支持的 handler 类型选取。注解控制器由 RequestMappingHandlerAdapter 承担调用；同一 dispatcher 可以适配其他类型 handler。Spring 在 Servlet MVC 中的反射调用仍可能穿过 Controller Bean 代理。返回值处理器决定是否渲染 View：普通 @Controller 返回 String 通常为视图名，@RestController（包含 @ResponseBody）中 String 通常为响应体文本；ResponseEntity 同时携带状态、头和 body。Jackson JSON 转换器把对象编码成响应字节，Content-Type/Accept 决定支持的媒体类型；不是所有 String 都被 JSON 化。

**输入及约束各在何阶段检查？** 独立的 MVC 教学控制器，依赖 spring-boot-starter-web 与 spring-boot-starter-validation（Boot 3.5.0；示例不需要真实订单库）。放入 Boot 扫描包，以下两个方法使用同一个路由；create 只是返回接收输入，不执行真实持久化。

~~~java
package example.mvc;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping(path = "/orders", produces = MediaType.APPLICATION_JSON_VALUE)
public class DemoOrderController {
    public record OrderView(long id, int quantity) {}
    public record CreateOrder(@Min(1) int quantity) {}

    @GetMapping("/{id}")
    public OrderView find(@PathVariable("id") long id,
                          @RequestParam(name="quantity", defaultValue="1") int quantity) {
        if (id != 42) throw new OrderMissing(id);
        return new OrderView(id, quantity);
    }

    @PostMapping(consumes = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<OrderView> create(@Valid @RequestBody CreateOrder input) {
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(new OrderView(42, input.quantity()));
    }

    static class OrderMissing extends RuntimeException {
        OrderMissing(long id) { super("order " + id + " missing"); }
    }
}

@RestControllerAdvice
class OrderAdvice {
    @ExceptionHandler(DemoOrderController.OrderMissing.class)
    ProblemDetail missing() {
        var p = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, "Order not found");
        p.setProperty("code", "ORDER_NOT_FOUND");
        return p;
    }
}
~~~

以下推演假定没有安全 Filter 拦截或其他自定义映射，序列化器与默认异常解析器已装配：

| 请求（Content-Type/Accept 无冲突，除明确注明） | 依次发生什么 | 结果、是否进入业务方法 |
|---|---|---|
| GET /orders/42?quantity=2 | 映射匹配，字符串转 long、int，调用 find，序列化 | 200，{"id":42,"quantity":2}，进入 |
| GET /orders/42 | quantity 缺失，使用 defaultValue | 200，quantity=1 |
| GET /orders/abc | PathVariable 转长整数失败，MethodArgumentTypeMismatchException | 400，不进入 |
| GET /orders/99 | 解析成功，find 抛 OrderMissing，Advice 返回 ProblemDetail | 404，code=ORDER_NOT_FOUND，进入 |
| POST /orders，JSON {"quantity":0} | converter 解析；@Valid 校验 @Min 失败（MethodArgumentNotValidException） | 400，不进入 |
| POST /orders，JSON 缺右括号 | HttpMessageNotReadableException | 400，不进入 |
| POST /orders，Content-Type:text/plain | 不满足 consumes 条件 | 415，不进入 |
| GET /orders/42，Accept: application/xml（只声明 produces JSON） | 不匹配 produces | 406，不进入 |
| DELETE /orders/42 | 路径匹配但方法不支持 | 405，不进入 |
| POST /orders，JSON {"quantity":3} | 绑定与校验通过；返回 ResponseEntity | 201，JSON quantity=3 |

普通 GET quantity=0 在上例可通过，因为该方法并未对它设置范围校验，不能把 POST DTO 的 @Min 误当全局规则。Spring 6.1+ 内置方法级校验，如直接注解 @RequestParam @Min(1) int quantity（且适用内置方法校验而非类级 @Validated AOP），可能抛 HandlerMethodValidationException；@Valid DTO 参数校验则是 MethodArgumentNotValidException。错误映射应覆盖实际两条路径，格式也不应假设由默认框架自动相同。

**Filter 与 Interceptor 的实际生命周期。** 举例有 F1 日志 Filter、F2 安全 Filter，I1/I2 两个 MVC 拦截器，均为已注册顺序：

| 条件 | 调用顺序及可见性 |
|---|---|
| 正常同步返回 | F1 before → F2 before → I1 pre → I2 pre → handler → I2 post → I1 post → I2 afterCompletion → I1 afterCompletion → F2 after → F1 after |
| F2 直接设置401、不调用 chain.doFilter | I1/I2 不运行；F1 finally 可记录拒绝状态 |
| I2 preHandle 返回 false 且已写拒绝响应 | 不进入 handler；I2 自身不会获 afterCompletion；先前 pre 返回 true 的 I1 会获 afterCompletion |
| handler 抛错，被 Advice 成功处理 | 不走正常 postHandle；进入异常解析；afterCompletion 的异常参数可能为 null，因为异常已被解析；日志不要依赖该参数判断 HTTP 成功 |
| 结果写入后报错 | exception resolver 可能无法改已提交响应；Filter/拦截器不能保证补写有效 JSON |

preHandle 只作用于成功找到的 handler；Filter 域可覆盖例如容器错误、资源和不同 Servlet，实际匹配由 mapping、dispatcher type 决定。异步路径在下一节不同。DispatcherServlet 的处理器选择靠匹配规则，而 Filter 在它之前，安全决策放在 Spring Security filter chain 更能覆盖 MVC 之外的入口；详见[Spring Security](05-Spring-Security、OAuth2、OIDC与方法级鉴权.md)。@ExceptionHandler 局部或全局可将领域异常映射为 HTTP；其他 resolver 包括 ResponseStatusExceptionResolver、DefaultHandlerExceptionResolver，均不是“所有异常等于500”的规则。Filter 外抛异常不会自动进入 DispatcherServlet 绑定异常处理器。

### 2.2 每请求一线程的含义与边界

传统同步 Servlet 请求通常在一个容器工作线程中执行；调用 JDBC 或阻塞 HTTP SDK 时，该线程也在等待。线程池有上限，过多并发会进入队列或被拒绝。平台线程还占栈等内存，因此不是把线程数调到几万就一定提高吞吐。

不过 MVC 不等于“永远只能同步”。Callable、DeferredResult 等异步返回方式允许容器线程先释放，完成后再分派输出响应；执行 Callable 的其他线程仍可能阻塞。MVC 也可以使用 WebClient 调用外部服务，不能由客户端类名判断整个服务器变成 WebFlux。

响应写入仍有自己的容量和容器行为，尤其慢客户端和流式输出不能只看 Controller 已经返回。异步超时应设置，异步执行器必须有界并监控队列；只把等待从容器池搬到一个无界业务池，会把线程耗尽变成内存积压。

**Servlet async 不是新 HTTP 请求，也不是开启无限线程。** Servlet 3+ 支持 async context。Spring MVC 使用 WebAsyncManager 管理并发结果和重新分派；Filter/Servlet 都必须允许 asyncSupported；第二次进入容器常是 DispatcherType.ASYNC，不能假设普通 REQUEST Filter 必然再跑一次。

给一个初始空闲 W1/W2 的容器，应用异步执行器只允许 A1 一个工作线程且有界等待队列。R1 返回 Callable，工作耗200ms。R2 为简单同步请求：

~~~text
REQUEST T1: W1 -> F/I pre -> Controller -> Callable 对象
                    -> WebAsyncManager.startCallableProcessing
                    -> request.startAsync / 提交 A1
                    -> 原 W1 退出（不是 close response）
A1: 200ms blocking load -> 保存 concurrent result -> AsyncContext.dispatch()
ASYNC T2: W2 -> DispatcherServlet 再匹配处理器
                    -> adapter 取保存的 result，包装成并发返回值
                    -> converter 写响应 -> 完成 async / afterCompletion
~~~

原 Controller 方法不会为同一次 async dispatch 再执行一遍业务体；但映射/拦截器阶段可能再次运行。初次异步退出时 AsyncHandlerInterceptor 的 afterConcurrentHandlingStarted 代替通常的 postHandle/afterCompletion，重新分派才有常规结束处理。日志以 request attribute 关联同一 HTTP 请求计数与开始时刻，并用 AsyncListener/结束钩子处理超时、错误、无第二次业务分派等路径。W2 可能恰好也是先前的 W1，线程标识不能用作请求唯一 ID。

- Callable：MVC 负责提交任务到 AsyncTaskExecutor（可用 WebMvcConfigurer.configureAsyncSupport 指定），调用线程与执行线程分离。WebAsyncTask 可对单请求指定 timeout/执行器/回调。
- DeferredResult<T>：MVC 不替你启动生产任务；它挂起响应，其他线程（消息/回调/外部任务）调用 setResult 或 setErrorResult，触发分派。setResult 返回 boolean 表示是否接受，不能反复提交。onTimeout/onError/onCompletion 用来管理资源；超时和正常完成竞争，要让副作用幂等并清理。
- 返回 Mono<T> 到 MVC 控制器：Spring 通过 ReactiveAdapterRegistry 等桥接单值异步结果；多值 streaming（如 SSE）与 JSON 收集有不同处理。Servlet 写入通常仍用阻塞语义、流式写需要专门执行器，不等同于 WebFlux non-blocking server。

**可操作的 Servlet 实验**（放在 MVC 教学工程扫描包内，不访问任何外部服务；尚未在当前环境运行）：

~~~java
package example.mvc;
import java.util.concurrent.Callable;
import java.util.concurrent.ThreadPoolExecutor;
import org.springframework.context.annotation.*;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.context.request.async.AsyncRequestTimeoutException;
import org.springframework.web.context.request.async.DeferredResult;
import org.springframework.web.servlet.config.annotation.*;

@Configuration
class AsyncConfig implements WebMvcConfigurer {
    @Bean("mvcAsyncExecutor")
    ThreadPoolTaskExecutor mvcAsyncExecutor() {
        var e = new ThreadPoolTaskExecutor();
        e.setCorePoolSize(1);
        e.setMaxPoolSize(1);
        e.setQueueCapacity(1);
        e.setThreadNamePrefix("mvc-async-");
        e.setRejectedExecutionHandler(new ThreadPoolExecutor.AbortPolicy());
        return e; // Spring 管理初始化与销毁
    }
    @Override public void configureAsyncSupport(AsyncSupportConfigurer c) {
        c.setTaskExecutor(mvcAsyncExecutor());
        c.setDefaultTimeout(500);
    }
}

@RestController
class AsyncDemo {
    @GetMapping("/call")
    Callable<String> call() {
        return () -> {
            Thread.sleep(200); // 模拟可中断阻塞，仅教学
            return "OK";
        };
    }

    @GetMapping("/callback")
    DeferredResult<String> callback() {
        var out = new DeferredResult<String>(300L);
        out.onTimeout(() -> out.setErrorResult(new AsyncRequestTimeoutException()));
        // 生产者可在任意线程 out.setResult(...); 此例故意没有生产者
        // 真实业务需在 onCompletion 中注销监听者/清理持有引用
        return out;
    }
}
~~~

在上述代码且容器可及时分派、未自定义错误处理的假设下：t=0 R1 /call 进入 A1，t=10 R2 /call 排队，t=20 R3 /call 被拒绝（1 active、1 queued），不能假定默认自动返回429，显式映射 TaskRejectedException/RejectedExecutionException 到约定的503或429。R1 t≈200 保存结果；R2 t≈400 得到结果，各自离开时都要加分派/写耗时。初始 Servlet async timeout 500ms，排队也占用超时预算。若 R1 占用600ms，R1 可能先发生 async timeout，R2 未开始时也可能超时；Callable 的 timeout 路径可尝试取消 Future，但不能保证底层不可中断 I/O 实际结束。DeferredResult /callback 无生产者，约300ms后触发超时回调，默认 AsyncRequestTimeoutException 解析为503（响应尚未提交）；若 t=100 成功 setResult("OK") 被接受，则初始超时路径不能改写正常结果，t=350 再 setResult 失败。真实调度/超时并不保证毫秒精度。

验证 MVC 生命周期用 MockMvc：
~~~java
// JUnit + MockMvc，假设已注册 AsyncDemo 和 AsyncConfig
MvcResult pending = mockMvc.perform(get("/call"))
    .andExpect(request().asyncStarted()).andReturn();
mockMvc.perform(asyncDispatch(pending))
    .andExpect(status().isOk()).andExpect(content().string("OK"));
~~~
这里 get/request/asyncDispatch/status/content 来自 MockMvcRequestBuilders 与 MockMvcResultMatchers 静态导入，MvcResult 来自 org.springframework.test.web.servlet。MockMvc 手动触发 asyncDispatch，不能替代真实 Servlet 容器的异步超时/客户端断开测试。Thread.sleep 只便于隔离实验；精确饱和测试应使用 latch 保持 A1 不退出，而不是靠请求恰好赶在200ms之前。


### 2.3 虚拟线程改善什么

Java 虚拟线程（Virtual Thread）让大量等待型任务以较低线程管理成本保留顺序代码。Boot 3.5 在 Java 21+ 可通过 spring.threads.virtual.enabled=true 启用其支持的虚拟线程集成，但具体组件是否采用它仍需按目标服务器和执行器核实。自建线程池、第三方 SDK 和连接池不会因此自动改变。

关键资源仍需配额：数据库最大连接、支付接口并发、文件描述符和请求内存。若数据库只允许 50 个连接，让 5000 个虚拟线程同时抢连接，只会得到大量等待者。需要入口并发限制、池等待超时和请求截止时间，不能通过廉价线程掩盖过载。

CPU 密集计算没有因为等待线程便宜而变快，应限制并行度以匹配 CPU。Java 21 下还需评估某些同步/本地调用导致载体线程无法释放的情况；后续 JDK 对锁相关固定问题有变化，不应把 Java 21 的结论泛化到所有版本。用目标 JDK、实际依赖和负载验证，比只凭“已开虚拟线程”可靠。

**容量对照，不用虚构性能结果。** 假定一应用有80个 Servlet 平台 worker、数据库连接池50、平均每个查询持连接100ms、其余业务 CPU5ms/request（仅教学）。当100个请求同时进入：
- 同步平台线程：最多80个占用 worker，其中最多50持有连接，其余最多30等池，20等 worker/准入（实际容器队列不是固定此数）；
- 虚拟线程：若服务器采用每请求虚拟线程，不再由80个平台 worker 上限约束；100个可进入但仍最多50持连接，剩余50等待；如果下游变慢为1s，池服务能力理想上界从 50/0.1=500次/s 降到50/1=50次/s；
- WebFlux + R2DBC：可以降低等待期间占线程数，但数据库只有同样50连接，不能凭 reactive API 增加事务并发。若仍用 JDBC 则需额外阻塞桥接。

所以目标入口1000次/s而每查询100ms、只有50连接时，单查询负载下都不能达到：理想容量500次/s。解决 SQL/缓存/查询合并/减少负载或扩展数据库，结合准入和超时，而非更改线程上限。虚拟线程不应模仿固定大小的线程池来限并发，独立使用 Semaphore/限流器或有界 admission；等待 permit 也需 deadline，否则它仍然是无界等待集合。

Boot 3.5 配置 spring.threads.virtual.enabled=true 在 Java 21+ 可让 Boot 支持的自动配置执行器使用虚拟线程，且支持的 Servlet server integration 需核对实际实现；自建 MVC async executor 如前面的 ThreadPoolTaskExecutor 还是平台线程，不会被一个全局属性改写。可打印 `Thread.currentThread().isVirtual()` 在普通 Controller、Callable、SDK 回调三处分别验证。如果 Lock/池等待期间持有 synchronized monitor，Java 21 的部分阻塞会 pin 住载体；JDK 24 JEP 491 改善 monitor 相关 pinning，但 native 等边界仍存在。因此对线程模型的选择必须绑定目标 JDK/库版本。用 JFR/线程栈确认，不依据线程数量猜测 pinning。

## 3. WebFlux：事件循环与订阅链怎样协作

### 3.1 事件循环不是为每个请求开一个线程

WebFlux 可以运行在支持非阻塞的服务器上，Reactor Netty 是常见组合，但 WebFlux 并不等于 Netty。事件循环（Event Loop）用少量线程处理许多连接的就绪事件，每次回调应快速结束，将等待交还网络机制。

Controller 返回 Mono 后，框架负责订阅并把结果写到响应。业务链通过 map 转换值，通过 flatMap 组合异步结果；等待网络响应时不要求某线程一直停在那个调用点。因此线程节省主要来自等待复用，而不是消灭 CPU 工作。

反例是事件循环回调里执行 JDBC、Thread.sleep、文件读取或阻塞 SDK。一个回调占住线程时，与该线程关联的其他连接也无法及时推进。表现可能是很多不相关接口一起出现尾延迟，而不是只有那条慢 SQL 的请求慢。线程名只是线索，应结合线程栈和实际耗时验证。

**服务器、框架、客户端三层不能混淆。** Boot 3.5.0 中，starter-web 通常引入 Servlet MVC/Tomcat，starter-webflux 通常引入 WebFlux/Reactor Netty。两者同时存在时，Boot 的 WebApplicationType 推断一般选择 SERVLET（DispatcherServlet 存在时不选择 reactive）；要启动 WebFlux server，应移除不必要的 MVC 依赖或显式设置 spring.main.web-application-type=reactive，并检验上下文和实际服务器。MVC 使用 WebClient 不改变这种推断。WebFlux 可以适配支持非阻塞请求 I/O 的其他服务器，包含 Servlet non-blocking API 适配形式，但编程模型不是 DispatcherServlet。不能通过 `Mono` 类是否在 classpath 判断 server 模型。

~~~text
Reactor Netty channel / event loop
  -> HttpHandler adapter
  -> HttpWebHandlerAdapter (ServerWebExchange：request/response/attributes/session...)
  -> ExceptionHandlingWebHandler / WebFilter chain
  -> DispatcherHandler (WebHandler)
     -> HandlerMapping.getHandler(exchange) -> Mono<handler>
     -> HandlerAdapter.handle(exchange,handler) -> Mono<HandlerResult>
        -> argument resolver / HttpMessageReader / Controller
     -> HandlerResultHandler -> HttpMessageWriter -> Mono<Void>
  -> response write / completion / cancellation
~~~

这是 WebFlux 6.2.7 的典型注解模型；函数式路由 RouterFunction/HandlerFunction 也可被相应 mapping/adapter/result handler 接入，不需要手写 DispatcherHandler。WebFilter 接收 ServerWebExchange 而非 Servlet request，返回 Mono<Void> 描述 filter 及下游何时结束；例如 `return chain.filter(exchange).doFinally(signal -> record(signal))` 可以观察整个后续处理的终止，不应在 filter 内手动 subscribe 再返回一个独立的 Mono.empty。正如 MVC Filter，WebFilter 可通过不调用下游链直接设置响应；在失败时 WebExceptionHandler 处理位于 Controller 之外的异常，Controller 的 @ExceptionHandler 不自动截获任意 WebFilter 抛错。

DispatcherHandler 在 v6.2.7 源码中依次查询 handler mappings，取第一个有效 handler，再调用适配器并进入 result handler；未找到走 not found 错误。ServerWebExchange 是一次 HTTP 逻辑交换的对象，可存 request attributes 供链内共享；但响应式上下文是每次订阅的 Context，二者含义不同。request body 是可增量读取的 Publisher<DataBuffer>；一个请求体不能假定可重复消费。如果日志 filter 先订阅读完并丢弃 body，Controller 再读时可能拿不到数据。需要重放时必须在有界尺寸内缓存并装饰 request（同时处理引用计数），默认不记录敏感 body。

**事件循环具体退化：** 假定 E0/E1 各处理3个已分配连接。C1/C2/C3 在 E0，C4/C5/C6 在 E1。t=0 时 C1 的 SDK 调用阻塞 E0 300ms；C2 在 t=20 收到可读事件，C3 在 t=50 已有响应待编码，它们的业务 callback 都至少等到 E0 释放，额外等待约280/250ms（不含其他队列工作）。C4–C6 若无共享锁/下游瓶颈可继续在 E1 处理。这是“CPU并不高却大批请求 p99 升高”的一种解释，不是每个请求全局都被锁住；若 E0/E1 都被同样 SDK 阻塞，整个实例的进展都受影响。把 SDK 移到有界阻塞池后，E0 只做提交和后续回调，池中饱和仍会引起该类请求排队/拒绝，但不应再阻塞共享 event loop。Reactor Netty 默认 server/client 可能共享 event-loop 资源；不能依赖“客户端会自动单独给我开线程”。

Spring Framework 6.1+ WebFlux 还提供 `WebFluxConfigurer.configureBlockingExecution(BlockingExecutionConfigurer configurer)`，配置 AsyncTaskExecutor 与可选 predicate；6.2.7 RequestMappingHandlerAdapter 对匹配 handler 的调用链应用订阅调度。默认判断以不被 ReactiveAdapterRegistry 识别的返回类型（排除 Kotlin suspending function）为阻塞候选，实际还要有配置的 executor。它可以处理传统同步 Controller 方法调用，不会分析方法内部所有 I/O；返回 Mono 的控制器在 lambda 中调用 JDBC，不能期望被这条默认 predicate 自动迁移。为具体阻塞源使用下面的显式桥接，避免仅凭 method 返回类型推断线程。

### 3.2 哪些写法只是把阻塞藏起来

~~~java
// 错误示意：调用方法时已经执行查询，Mono 并没有把它变成异步。
Mono<OrderView> result = Mono.just(repository.load(id));
~~~

Java 会先计算方法参数，再调用 just。因此 repository.load 发生在创建 Mono 时。即便换成 map，若其执行线程是事件循环，阻塞仍然在那里。惰性执行与正确调度缺一不可。

桥接遗留依赖时可采用以下局部写法，假设 repository.load 是同步方法，返回非 null 的 OrderView；业务“不存在”用明确领域异常表达：

~~~java
Mono<OrderView> result =
    Mono.fromCallable(() -> repository.load(id))
        .subscribeOn(blockingScheduler)
        .timeout(Duration.ofMillis(800));
~~~

fromCallable 延迟查询直到订阅；subscribeOn 把源的订阅/执行安排到专门调度器；timeout 限制这条流等待结果的时间。这里 blockingScheduler 必须是应用统一管理、容量受控的 Scheduler，而不是每次请求临时创建。一个可用于教学的 Bean 是：

~~~java
@Bean(destroyMethod = "dispose")
Scheduler blockingScheduler() {
    return Schedulers.newBoundedElastic(16, 64, "legacy-db");
}
~~~

所需导入分别为 reactor.core.publisher.Mono、java.time.Duration、org.springframework.context.annotation.Bean、reactor.core.scheduler.Scheduler、reactor.core.scheduler.Schedulers。上面的 16 是线程上限，64 是该工厂队列参数，并非“全服务只能排 64 个请求”的承诺；具体排队语义要按 Reactor 版本验证。因此仍需独立入口准入控制和拒绝策略。容量数字只是示意，应与数据库连接预算配合。

timeout 发出错误并取消上游订阅，不保证 JDBC 驱动立即停止查询。还需要 SQL/驱动超时、连接池等待上限，且必须观察取消后真实资源是否释放。桥接的代价是多了调度、排队和上下文传播；若大部分业务本来就是阻塞，MVC 往往更容易维护。

**惰性与调度的可观察区别：** 假定 load 每次执行将计数器加1并返回 "A"，它无外部副作用，只为推演：

| 代码 | 尚未订阅 | 第1/第2次订阅 | 为什么 |
|---|---:|---|---|
| Mono.just(load()) | count=1 | 值 A/A，count 仍1 | Java 参数在 assemble 时已求值 |
| Mono.fromCallable(this::load) | count=0 | 每次各自执行，count=2 | cold source 的求值延迟 |
| Mono.defer(() -> Mono.just(load())) | count=0 | count=2 | 每订阅重新创建内层 Mono |
| Mono.fromCallable(this::load).cache() | count=0 | 正常成功后第2个订阅读缓存，count=1 | 共享缓存改变每订阅计算；若放成单例跨用户缓存需核对 key/TTL/error 缓存 |

如果 load() 抛异常，第一行会在 assemble 时抛普通 Java 异常，不能靠挂在尚未创建的 Mono 后的 onErrorResume 捕获；fromCallable 则通常在订阅时转为 onError（不把 JVM 致命错误当业务异常）。fromCallable 返回 null 会空完成，不会发 onNext(null)。本文的 load 约定非 null；确实可缺失时显式 switchIfEmpty 转领域结果。不要无意中因空源而让 HTTP 200 空体掩盖 not found。

Reactor Core 3.7.6 的 newBoundedElastic(16, 64, "legacy-db") 具体含义为最多16 backing threads，每个 backing thread 的待执行任务提交上限64（不是16+64个全局请求，也不是精确1024个等待请求 SLA；worker 分配可能不均，调度器可在某个 backing thread 更早拒绝）。过载抛 RejectedExecutionException，不能给 event loop 绑定 CallerRuns 回退去执行 JDBC。若同一数据库连接预算8，最好先为该服务设置不超过8个实际 DB permit/查询连接；16工作线程仍可能有8个等连接。入口 20 并发且只支持一批短等待的策略，应独立定义允许在途/等待的请求数和总预算；用非阻塞准入（例如 tryAcquire 或有限异步队列），不能在事件循环上 semaphore.acquire() 无限等。permit 必须与实际资源释放配对；只在响应 timeout 的 doFinally 释放可能让仍占数据库连接的旧查询与新查询重叠。以实际执行单元完成为准，取消若未停止执行仍占容量。

newBoundedElastic 的命名实例应随 ApplicationContext 销毁，不在请求中创建。Reactor shared boundedElastic 在3.7 可选 JDK21 虚拟线程模式（系统属性 reactor.schedulers.defaultBoundedElasticOnVirtualThreads）；上面 newBoundedElastic 是平台线程实现，Boot server 虚拟线程开关不会自动更换它。调度器切换也有队列、上下文与生命周期成本，通常只隔离确需阻塞的操作。


### 3.3 subscribeOn、publishOn 与并行度

subscribeOn 主要影响向源订阅的执行位置，适合把阻塞源移走；publishOn 从其位置开始把后续信号处理切换到指定 Scheduler。不能把 publishOn 随意放在链尾，就期待前面已经执行的阻塞查询被移动。

flatMap 可以让多个内部异步操作同时在途，合并结果时不保证原顺序。限制 concurrency 参数是限制同时订阅数量的一种手段；需要按序输出可考虑 concatMap，但它减少并发，慢项会拖住后续项。若业务要求保序又希望并行，还要评估结果缓冲成本，不能把“保序”和“无限并发”同时免费获得。

在 Controller 内手动 subscribe 通常是错误信号：它创建与 HTTP 生命周期脱离的订阅，框架不知道何时完成、怎样传播错误和取消。一般返回组合好的 Publisher，由框架订阅。真正后台任务应交给有持久化、重试和停机语义的任务机制，不能把一次裸 subscribe 当作可靠消息队列。

**用位置推断，而非“整条链哪个线程”。** 假定两个自定义 single Scheduler A/B 分别命名 source/after，下面实验在普通 main/test 线程 block，仅用于验证，不放到 WebFlux handler。所有源是同步标量（无 timer、网络或额外异步边界）。

~~~java
Scheduler a = Schedulers.newSingle("source");
Scheduler b = Schedulers.newSingle("after");
try {
    Mono<String> pipeline = Mono.fromCallable(() -> {
        return Thread.currentThread().getName();
    }).subscribeOn(a)
      .map(t -> t + " / map1=" + Thread.currentThread().getName())
      .publishOn(b)
      .map(t -> t + " / map2=" + Thread.currentThread().getName());
    System.out.println(pipeline.block(Duration.ofSeconds(2)));
} finally {
    a.dispose();
    b.dispose();
}
~~~

预期线程前缀：source-… / map1=source-… / map2=after-…，具体数字后缀不是合同。将 publishOn(b) 放到 map1 之前，map1/map2 都在 after-…；去掉 subscribeOn(a)，同步 Callable 一般在订阅者 main/test 线程执行。若换掉 Callable 为非阻塞 HTTP 客户端，响应信号可能由网络 event loop 产生，subscribeOn 不保证所有回调都在 a，仍可在需要的边界 publishOn 明确后续处理。相反 `Mono.just(load()).subscribeOn(a)` 已在 Java 调用 a 之前求值，永远无法搬走已经发生的 load。Reactor 在标记 NonBlocking 的线程上阻止某些 block()/blockFirst()/blockLast() 操作，但任意 JDBC/锁/第三方同步方法仍可能阻塞，不能以“没有抛 IllegalStateException”当非阻塞证明。

**有序与吞吐的三种推演。** 设上游按 [1,2,3,4] 发 ID，分别调用耗时 [300,50,100,10]ms 的异步查询，每次返回一个非空值，CPU开销忽略。flatMap(mapper,2) 第1/2同时订阅；2 t=50完成，立即开始3，3 t=150完成，开始4，4 t=160完成；1 t=300完成。输出 [2,3,4,1]，耗时约300ms。concatMap 同一时间仅订阅一个，输出 [1,2,3,4]，完成时间约460ms。flatMapSequential(mapper,2) 同时预订阅前两个，但保序发元素；2 的结果需缓存等1，不能假定上面的4个调用还会完全同一时刻启动，因为保序 inner 的消费及需求也限制推进；输出仍 [1,2,3,4]，慢头项阻塞后续交付。一般选法：业务只看独立结果→flatMap 有界并发；有因果顺序/每步依赖前一步→concatMap；可并行但输出必须保序→flatMapSequential 并估计缓冲。若实际源是同步阻塞调用，flatMap 并不会凭空创建并行执行线程，应先隔离/变为非阻塞源。

T1/T2 只是两次独立 HTTP 请求，flatMap 的 concurrency=2 是每次订阅内部的并行 inner 上限，不是全服务最多2个下游请求。100个 HTTP 请求各自 flatMap(...,2) 可产生约200个在途子调用，须对共享客户端池和下游服务再设全局容量。


## 4. 一个端到端非阻塞聚合示例

假设以下 Controller 属于 WebFlux 应用，依赖 spring-boot-starter-webflux，包内有一个配置好的 WebClient Bean：baseUrl 指向受控测试服务。Inventory 与 Price 响应非空且 JSON 结构与 record 匹配。本例两条下游请求均为查询，不承担扣款副作用。

~~~java
import java.time.Duration;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;

@RestController
public class ProductController {
    private final WebClient client;

    public ProductController(WebClient client) {
        this.client = client;
    }

    public record Inventory(int available) {}
    public record Price(long cents) {}
    public record ProductView(String id, int available, long cents) {}

    @GetMapping("/products/{id}")
    public Mono<ProductView> product(@PathVariable("id") String id) {
        Mono<Inventory> stock = client.get()
            .uri("/inventory/{id}", id)
            .retrieve()
            .bodyToMono(Inventory.class)
            .switchIfEmpty(Mono.error(
                new IllegalStateException("inventory returned empty body")));

        Mono<Price> price = client.get()
            .uri("/prices/{id}", id)
            .retrieve()
            .bodyToMono(Price.class)
            .switchIfEmpty(Mono.error(
                new IllegalStateException("price returned empty body")));

        return Mono.zip(stock, price)
            .map(t -> new ProductView(
                id, t.getT1().available(), t.getT2().cents()))
            .timeout(Duration.ofMillis(800));
    }
}
~~~

zip 需要两边各有一个值才能形成产品视图，空完成并不等于错误；显式 switchIfEmpty 防止“下游返回空体，聚合接口却静默空完成”。retrieve 默认对错误 HTTP 状态产生异常，但业务还应按约定区分找不到商品、下游拒绝和协议错误；不能把所有错误都转换成空对象或 200。

两边可以在订阅后同时在途，因此整体等待常由较慢者支配，但连接获取、DNS、序列化和调度仍有成本，不能保证恰好等于最大耗时。总流超时不是完整网络配置：WebClient 所用连接器仍应设置连接获取、建立连接、读取等相应上限，并限制连接数量和等待队列。

若库存失败可以展示“库存暂不可用”，降级应该在库存子流中产生带状态的领域结果，不能直接填 0。0 表示确定无库存，与不知道库存不同。价格不可用可能必须整体失败，这由业务决定。对聚合整体 onErrorReturn 一个“正常商品”会掩盖来源和错误范围。

一边失败或总超时时，其他订阅会被取消，但取消是否抵达远端、远端是否停止工作不受这里保证。对写操作必须有幂等键、状态查询与补偿设计。非阻塞只改变等待方式，不提供分布式事务。

### 4.1 可画出每个信号及失败时刻

假设没有连接等待、两端都是冷网络源，订阅后正常各发一个值再完成，0ms 为 HTTP 请求开始订阅：

| 库存 stock | price | zip 及 HTTP 结果（忽略编码误差） |
|---|---|---|
| 120ms 返回 available=7 | 300ms 返回 cents=2999 | stock 值先暂存，300ms 组合 (7,2999)，正常200 |
| 120ms 返回 HTTP 204/空体 | 300ms 将成功 | stock bodyToMono 无值，switchIfEmpty 转 error，zip 失败，取消 price（若已订阅） |
| 500ms 将成功 | 100ms HTTP 503 | retrieve 默认映射 WebClientResponseException.ServiceUnavailable，zip 100ms error、取消 stock；这不自动成为聚合服务 HTTP 503，要定义错误映射 |
| 900ms 返回值 | 300ms 返回值 | 800ms 总 timeout onError(TimeoutException)，不仅取消 stock，还丢已暂存 price；若远端不可取消仍可能继续 |
| 两端均已成功但编码时客户端断开 | — | 客户端可能没收到完整商品 JSON；不能把成功 zip 直接记为已交付 |

当用 Mono.zip(empty(), other) 或 source 在订阅时立即失败，短路可能使某些后继源根本没被订阅，尤其嵌套 zip；不能靠 zip 保证每个副作用源都会执行。Mono<Void> 无 onNext，即使正常完成也无法提供 zip 的元素；只关心完成用 Mono.when(a,b)，但它只聚合终止、普通 when 遇错也 fail-fast，不保证两步原子提交。要在所有正常完成后返回值，使用 `Mono.when(a,b).thenReturn(reply)`；若期待两个不同数据库操作的原子性，该操作符不提供事务。两路查询均失败时，普通 zip 只需要交付一个终止错误；不依赖每个异常都进入对外响应。

**定义业务降级而非伪成功。** 若允许库存不可知：用 record StockView(Integer available,String state) 表达 OK(7)、UNKNOWN(null)。在 stock 子流仅对明确的临时下游异常（例如指定 HTTP 503/超时）onErrorResume 得到 UNKNOWN，保留其他协议/解析错误，不把 404/401 也当库存未知。stock 子流的默认预算 250ms、小于整体800ms；若 t=250 库存超时，价格 t=400 成功，则 t≈400 得到 available=null,state=UNKNOWN，调用方可禁用立即下单。若价格是核心数据且 t=500 返回503，仍整体错误；不要在 zip 之后 onErrorReturn 一个看似正常但无法解释来源的商品。对写请求取消与幂等语义见第5节。

### 4.2 WebClient 的连接详解与可验证配置

WebClient 是异步 HTTP 客户端 API，不仅仅是语法糖。Reactor Netty connector 的典型动作：WebClient 创建 request spec → 订阅 ExchangeFunction → 获取/创建连接 → DNS/connect/TLS（新连接）→ 写请求 → 收响应头 → decode 或流式消费响应体 → 连接可复用时归还池；中途失败/取消时按协议处理连接和缓冲。WebClient.retrieve() 提供 ResponseSpec，默认将 >=400 错误状态转换为异常，onStatus 可覆盖；exchangeToMono/exchangeToFlux 适合按状态选择解码，回调结束后未消费的响应体会由框架尝试释放，不要将未消费 ClientResponse 留到回调外再处理或自己无控制地订阅 body。

固定供应商教学配置：一个局部进程使用同一个 WebClient 访问同一测试 host（HTTP/1.1，无 pipelining）。实际下游应是授权测试 URL，以下默认 localhost stub，不访问生产。与原 ProductController 一起放到 Boot WebFlux 应用扫描包；默认 3.5 starter 管理 Reactor Netty 依赖。连接池与 client 由应用统一管理：

~~~java
package example.webflux;
import java.time.Duration;
import io.netty.channel.ChannelOption;
import reactor.netty.http.client.HttpClient;
import reactor.netty.resources.ConnectionProvider;
import org.springframework.context.annotation.*;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;

@Configuration
class ClientConfiguration {
    @Bean(destroyMethod = "dispose")
    ConnectionProvider productPool() {
        return ConnectionProvider.builder("product")
            .maxConnections(4)
            .pendingAcquireMaxCount(2)
            .pendingAcquireTimeout(Duration.ofMillis(100))
            .build();
    }
    @Bean WebClient productClient(ConnectionProvider productPool) {
        HttpClient http = HttpClient.create(productPool)
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 150)
            .responseTimeout(Duration.ofMillis(400));
        return WebClient.builder()
            .baseUrl("http://127.0.0.1:18080")
            .clientConnector(new ReactorClientHttpConnector(http))
            .build();
    }
}
~~~

Reactor Netty 1.2.6 官方 API 区分：
- maxConnections=4 针对连接池，实际分池受远端地址等因素影响，HTTP/2 可在连接上多路复用 stream，不能把连接数等同 HTTP/2 的请求并发；
- pendingAcquireMaxCount=2 表示该池中等待 acquire 的注册请求上限，-1 表示无上限；pendingAcquireTimeout=100ms 只是获取连接等待；
- CONNECT_TIMEOUT_MILLIS=150 约束 TCP connect，DNS/TLS 有不同阶段配置，并非整个连接获取流程；
- responseTimeout=400ms 约束响应期间两次网络读之间最大间隔（包含等待响应开始的读取阶段），不是整条响应必在400ms内完成；
- Controller 末尾 timeout(800ms) 对本 Mono 结果等待设总边界，通常包含上述等待、解码和组合；HTTP 响应最终 flush 还可能在该 Mono 后发生，入口总 deadline 要留余量。

连接饱和推演：t=0 同一 HTTP/1.1 地址接收两个商品请求，库存/价格共4个连接占满，假设都需要250ms。t=10 第三个产品请求的两次 acquire 排队（2个 pending）；t=20 第四个请求的第一个 acquire 立即因 pending 满失败，zip 取消已启动的其它子调用（不能假定第二个一定已订阅）。t=110 第三个请求的 waiting acquire 超过100ms，传播 pool acquire timeout，取消其他子流；到250ms前四个完成。若设置 pendingAcquireTimeout=300ms，第三个有机会在 t=250 取得释放连接但总耗时增加，第四个仍应饱和失败。若延迟是响应体慢速持续每300ms到一段，400ms responseTimeout 可能始终不触发；Mono 超时在800ms截断等待完整体（具体取消不保证远端终止）。不要只是把四种 timeout 一起调大。

排障按阶段观察：pending acquire↑且 active=max → pool/下游响应/过量扇出；新 connect 异常 → 目标监听/路由/握手；read timeout → 响应间隔；total timeout → 整体请求预算耗尽。级联重试会再次获取连接，应在明确幂等与剩余 budget 下才允许。连接池快拒绝通常优于无限等待；每种失败向客户端映射稳定错误（勿暴露 URL、凭证或内部栈），并保存 cause 供追踪。

### 4.3 本地 HTTP 契约实验的初始状态

为避免真实支付/库存依赖，可在独立测试进程（同一套 Boot WebFlux 依赖）启动以下虚构 stub，server.port=18080；不要把它装配进 ProductController 应用。它返回教学 JSON 与可控延迟，不依赖阻塞 sleep：

~~~java
@RestController
class StubController {
    @GetMapping("/inventory/{id}")
    Mono<ResponseEntity<Map<String,Integer>>> stock(@PathVariable String id) {
        if (id.equals("empty")) return Mono.just(ResponseEntity.noContent().build());
        if (id.equals("fail")) return Mono.just(ResponseEntity.status(503).build());
        return Mono.delay(Duration.ofMillis(id.equals("slow") ? 1000 : 120))
            .map(t -> ResponseEntity.ok(Map.of("available", 7)));
    }
    @GetMapping("/prices/{id}")
    Mono<Map<String,Long>> price(@PathVariable String id) {
        return Mono.delay(Duration.ofMillis(300)).map(t -> Map.of("cents",2999L));
    }
}
~~~

所需 import：java.time.Duration、java.util.Map、org.springframework.http.ResponseEntity、org.springframework.web.bind.annotation.*、reactor.core.publisher.Mono。Stub 与应用需各有 @SpringBootApplication 主类/独立运行；应用 ProductController 包应与启动类扫描范围一致。执行 curl /products/42 预期 {"id":"42","available":7,"cents":2999}；/products/empty 预期显式空体异常、/products/fail 预期下游状态异常，/products/slow 在此连接配置下通常先命中400ms read timeout 而不是800ms total timeout。要单独验证800ms total timeout，实验时把 responseTimeout 调到1500ms，其他条件不变，慢端仍1000ms，就能看到 total timeout 先发生。在实际 HTTP 状态测试中增加各异常映射器；原 ProductController 没有自定义 advice，不能声称它天然返回503/504。需记录下游尝试次数、取消与连接归还，不仅 curl 的状态。当前环境未运行该 Spring/Netty 实验。

## 5. 请求生命周期中的工程边界

### 5.1 限制输入要覆盖字节、结构和展开成本

请求大小限制保护内存与解析成本。Content-Length 可能不存在，也不能单独代表解压后的大小，因此入口代理、服务器与应用解析层要协调。JSON 深度、数组长度、批处理条数、分页上限和上传文件大小都要有边界。

WebFlux codec 的内存聚合上限限制某些解码/聚合操作，不是全服务器总内存预算；流式读取也可能被后面的 collectList 重新全部收集。MVC 则要避免把大文件一口气读成 byte[]。两种模型都应在读取过程中执行上限，超出后明确返回合适错误并释放资源。

安全校验与业务校验分层：认证（Authentication）确认身份；授权（Authorization）检查该身份能否访问这一个资源；参数校验确认输入结构和范围。合法 UUID 不代表用户拥有这个订单，反之授权也不能代替数量范围检查。不要先查询所有数据再在返回端过滤越权记录。

### 5.2 Deadline 比零散 Timeout 更容易保持预算

Timeout 是某一步允许等待多久；Deadline 是整个操作最晚完成的时刻。若入口预算 1 秒，三个调用每个都设 1 秒并顺序执行，整体可能超过 3 秒。应根据已消耗时间计算剩余预算，预留响应编码和网络时间，向下游传播受控截止信息。

外部传入的 deadline 不能无限信任，应裁剪到服务策略范围。已无剩余时间就不要再排队或重试。连接池等待、业务线程池等待和下游读取都要计入，而不是只有 socket 超时。

超时后的服务端处理可能继续运行，尤其不可中断 SDK 和远程写操作。因此需要把响应超时率与“响应后仍在工作的任务数”关联观察；否则客户端早已收到错误，服务还在后台耗资源。

### 5.3 响应提交前后，错误映射能力不同

Problem Details 是结构化错误表示，常见字段有 type、title、status、detail、instance，可附稳定业务码和 traceId。对外消息帮助调用方采取动作，对内日志保留原始原因；不能暴露 SQL、访问令牌或堆栈。

MVC 可以用 @RestControllerAdvice/@ExceptionHandler，WebFlux 注解控制器也支持相应异常处理机制。但安全过滤链和更早的解析失败可能走另一条错误通道，需要统一契约测试。不能只给 Controller 写一个异常处理器便宣称所有错误格式统一。

响应头和部分响应体一旦发送，通常不能再把状态从 200 改成 500，也不能在已发送的 JSON 后追加另一份 Problem Details。流式协议应预先定义中途失败信号，或关闭连接并让客户端按游标重连。日志要区分“完整成功交付”和“开始输出后失败”，否则成功率可能虚高。

### 5.4 客户端断开不是业务回滚

客户端断开后，WebFlux 链可能收到取消；MVC 中常在后续写入或容器通知时发现，不应假设瞬间检测。释放订阅、定时器和流式资源很重要，不能指望一个 finally 自动覆盖所有异步生命周期。

对于读取流，可以终止无用查询并关闭游标；对于已提交的订单事务，取消不能撤销数据库提交。事务提交后通知客户端失败，重试必须通过幂等键返回已有结果。若业务要求异步处理，请先可靠接受任务、持久化状态并返回可查询标识，而不是把长事务绑定到浏览器始终在线。

## 6. 背压、流式传输与内存边界

### 6.1 request(n) 不等于网络世界里的全局流量开关

背压（Backpressure）在支持相同协议的生产消费链上控制需求。HTTP 对端、数据库驱动、消息系统、操作系统 socket 与浏览器的缓冲方式不完全相同。Reactive Streams 的元素需求不能直接等同于 TCP 字节窗口，更不能保证数据库只读取 n 行。

因此要画清边界：来源是否支持按需读取，驱动是否预取，操作符是否缓冲，编码是否聚合，出口是否慢。上游不可减速时，只能在业务允许范围内选择有界缓冲、丢弃、保留最新值、拒绝或持久化转存；没有一种策略能同时保证无限输入、零丢失、有限内存和任意慢消费。

例如实时仪表盘可只保留最新状态；支付事件不能任意丢弃，应通过持久化日志/消息系统保存并控制消费；批量导出可限制并发与导出大小。这些选择由业务数据语义决定，而不是默认加 onBackpressureBuffer。

### 6.2 collectList、flatMap 与慢客户端如何隐藏积压

Flux 不代表恒定内存。collectList 在完成前保留全部元素；flatMap 高并发会让许多请求和结果在途；缓存、预取与按序合并也会保存尚未交付的数据。若每条数据很大，按元素计数的容量还可能低估字节占用。

教学预算：1000 条慢连接，每条排队 100 个结果，每个结果约 10 KiB，仅有效负载就约 977 MiB，尚未包含对象、编码和连接缓冲。要同时监控连接数、队列长度、字节和最老元素等待时间，不能只看堆总量暂时没有 OOM。

Server-Sent Events（SSE）适合服务器向客户端单向持续发送事件；WebSocket 适合双向消息交互。两者都要设计心跳、空闲超时、最大连接数和重连。SSE 的事件 ID 可辅助恢复，但客户端重连不自动得到 exactly-once：服务端需要保留可重放数据，客户端也可能重复处理，应按事件 ID 去重。

### 6.3 资源释放与数据缓冲

流式数据库游标、文件句柄和网络响应体应随正常完成、异常和取消都释放。Reactor 可用 using/usingWhen 表达资源生命周期，doFinally 观察完成/错误/取消；不要把观察回调当成自动事务补偿。若清理本身异步，需要把清理结果正确组合，不能仅在 doFinally 中启动一个无人管理的异步任务。

使用 Netty 等引用计数缓冲时，自行截断、丢弃或变换底层 DataBuffer 需要遵守释放约定，否则可能产生直接内存泄漏；反过来过早释放会导致访问已释放内存。普通 JSON DTO 场景优先让 codec 管理缓冲，只有确需操作原始数据时才承担这层复杂性。

## 7. Context、日志与事务：请求不等于线程

传统 MVC 同步路径中，MDC/安全身份常借助 ThreadLocal 关联当前请求，必须在结束时清理，以免线程复用把甲的身份带到乙。进入业务线程池、异步回调或新的虚拟线程后，普通 ThreadLocal 不会自动成为完整的跨任务传播协议。

Reactor Context 是随订阅关联的上下文，可在切线程后保持逻辑请求信息。contextWrite 向订阅上下文写入，deferContextual 在执行时读取；它不是可随意修改的全局 Map。下面片段说明写入与读取关系：

~~~java
Mono<String> message = Mono.deferContextual(context ->
    Mono.just("trace=" + context.get("traceId"))
).contextWrite(context -> context.put("traceId", "demo-123"));
~~~

这里读取在订阅时发生。不要把线程名作为 traceId，也不要把不受信任的外部追踪头直接视为可信身份。日志桥接应使用与当前 Micrometer/Reactor 集成兼容的机制，验证跨调度、取消和错误路径后信息仍正确且能清理。只在入口 MDC.put 一次不足以覆盖异步链。

事务也有同样问题：JDBC 的传统声明式事务通常依赖线程绑定，不能在其内部随意切线程并假设仍属同一事务。响应式事务需要响应式事务管理器和兼容驱动，其上下文随响应式链传播。R2DBC 是响应式关系数据库访问 API，不意味着 SQL 更快，也不与任意 JPA 代码互换。迁移必须重新验证事务边界、连接生命周期和库支持。

## 8. 怎样选择：先找约束，再比较方案

| 工作负载与约束 | 倾向方案 | 必须验证的代价 |
|---|---|---|
| 以 JPA/JDBC 和阻塞 SDK 为主的 CRUD | MVC，有需要再评估虚拟线程 | 池等待、下游连接与准入 |
| 大量并发慢 I/O，依赖均支持非阻塞 | WebFlux 或其他非阻塞方案 | 全链阻塞点、调试与上下文成本 |
| SSE、聚合网关、长连接 | WebFlux 是合理候选，MVC 异步也需比较 | 慢消费、缓冲、取消、代理超时 |
| CPU 密集计算 | 两者都须限并行或移交计算服务 | CPU 饱和、调度和排队 |
| 少量异步外部调用，团队主要使用 MVC | MVC 配合合适客户端 | 避免为局部异步整体重写 |

选择时先问瓶颈是否真是线程：如果 SQL 缺索引、下游限额太低或序列化很重，换 WebFlux 可能增加复杂度而没有收益。端到端非阻塞需要驱动、认证、日志输出与 SDK 等路径配合，不只是 Controller 返回 Mono。

团队成本也属于架构成本。响应式链需要理解订阅、调度、上下文和取消，事故定位工具与测试方式都会变化。若团队无法稳定维护，节省少量线程可能抵不过交付与恢复时间成本。另一方面，面对大量慢连接时，只因熟悉 MVC 而拒绝测量非阻塞方案也不合理。

迁移可从边缘聚合/流式接口试点，使用明确 API 契约与相同指标比较；不要一开始替换整个持久层。生产验证要观察尾延迟、错误率、CPU、堆/直接内存、连接等待、队列与取消后剩余工作。压测至少包含慢下游、慢客户端、下游错误、突发流量和长时间稳态，平均延迟和单次吞吐峰值不足以决定选型。

## 9. 排障推演：上线 WebFlux 后所有接口一起变慢

教学假设：流量未显著上涨，但 p99 延迟上升，数据库活跃连接未满，CPU 也不高。不要立即增加 Netty 事件线程；先取线程栈/采样，检查事件循环是否停在 JDBC、锁或阻塞日志输出中。

若发现某认证 SDK 在事件循环等待远端响应，它会拖住共享事件线程，表现为多个接口延迟一起上升。短期可把该阻塞调用以惰性源隔离到专用有界调度器，同时限制并发并设置底层超时；长期评估非阻塞替代或回到更匹配依赖的 MVC。隔离后要测专用队列是否持续增长，否则只是转移瓶颈。

若线程不阻塞，但内存持续增长，则追踪 collectList、缓存、无界缓冲、响应消费速度和数据缓冲释放。若取消量高且数据库仍持续执行，则检查驱动是否响应取消以及实际查询超时。一次请求超时变快并不意味着资源恢复变快。

修复后重放原故障条件，而不是只跑健康下游；验证限制生效时明确拒绝且错误契约稳定。增加告警应聚焦最老排队时间、池等待、事件循环延迟与取消后工作，而不仅是线程数量。

## 10. 面试回答与追问

### 10.1 “MVC 和 WebFlux 怎么选？”

完整回答：“我先看依赖和等待模型。以 JDBC/JPA 为主的 CRUD 通常选择 MVC，控制连接池和入口并发；Java 21 后可评估虚拟线程降低等待成本。需要大量长连接或端到端非阻塞聚合时，我会考虑 WebFlux，但要核对 SDK、驱动和日志路径，限制扇出与缓冲。最终用相同业务和故障负载比较尾延迟、资源、成本与团队维护能力，而不是用框架名称推断性能。”

追问：“WebFlux 一定更快吗？”答案：不一定。它主要改善等待型高并发的资源使用，不消除 CPU、网络和数据库瓶颈。低并发请求的操作符和调度成本也可能抵消收益，必须测量。

追问：“已有 WebFlux 却只有阻塞库怎么办？”答案：少量阻塞可隔离并限流，且配置真实底层超时；若绝大多数路径阻塞，就应比较 MVC 的整体复杂度与收益，不能为保留返回类型不断叠线程池。

### 10.2 “背压可以解决所有过载吗？”

完整回答：“背压只在支持需求协议的链路内控制元素发送。网络、数据库预取和消息系统可能有自己的缓冲，应用中 collectList 或高并发 flatMap 也可能积压。我会定义每个边界的元素与字节上限，以及满时选择拒绝、丢弃、最新值或持久化。支付事件不能像仪表盘刷新那样丢弃，业务语义决定策略。”

追问：“无限缓冲是否能保证不丢？”答案：只能把过载延后到内存耗尽，进程崩溃还可能丢失更多；要保留数据需要持久化且控制写入速率、磁盘容量和恢复消费速度。

### 10.3 “接口 timeout 后是否可以安全重试写入？”

完整回答：“不能只看接口超时。远端可能已提交，取消也不保证终止服务器执行。写操作应携带稳定幂等键，服务器对相同请求返回同一业务结果；结果未知时先查状态，必要时补偿。时间预算与有限重试保护资源，一致性靠业务协议，不由 WebFlux 或虚拟线程提供。”

追问：“客户端断开后事务回滚吗？”答案：取决于操作是否尚在可回滚事务中及取消怎样传播，已提交事务不能因连接断开撤回。需要明确提交与响应交付之间的窗口。

## 11. 扫雷自测与完整答案

### 11.1 返回 Mono.just(jdbc.query(...)) 是否非阻塞？

不是。参数先求值，查询在构造 Mono 之前已执行。应使用延迟源并调度到合适的有界执行资源，或使用真正非阻塞驱动；即便隔离成功，JDBC 仍然是阻塞调用，容量由线程和连接预算限制。

### 11.2 在链尾 publishOn 能挪走前面的慢代码吗？

不能。它影响其后的信号处理，不能倒转已执行的代码。对阻塞源用 fromCallable 等延迟包装并在源附近指定 subscribeOn，同时核对底层超时、队列和拒绝行为。

### 11.3 zip 两个 Mono，其中一个没有值地完成，会返回缺字段对象吗？

不会自动填空。组合需要两边值，空源可能导致整体无组合结果。若空体违反协议，显式转成异常；若业务允许缺失，先转为表达“未知/缺失”的领域值，而不是含糊吞掉。

### 11.4 多了虚拟线程能否把数据库连接池从 50 放大为 5000？

没有依据。线程变便宜不代表数据库容量增加。过大连接池可能增加锁竞争、数据库内存和上下文切换，应按数据库承载与请求预算测量；先限制并发和等待时间，而不是让大量任务无限等待。

### 11.5 为什么 Flux 接口仍然 OOM？

它可能内部聚合全部数据、无限缓冲、高并发扇出，或遇到慢客户端导致队列增加。还可能是底层缓冲未释放。需要检查源、操作符、编码和出口每个边界，不能凭 Flux 返回类型排除积压。

### 11.6 流式响应已发送一半，抛异常后能否统一返回 500 Problem Details？

通常不能，状态和部分响应体已提交。协议应允许错误事件或断流重连，客户端按游标恢复，并明确重复/缺失处理。服务端日志记录中途失败，不要将开始响应计为完整成功。

### 11.7 为什么入口设置 MDC 后，异步日志没 traceId？

MDC 常基于线程本地值，而异步操作可能在其他线程上执行。使用与订阅关联的 Context 和受支持桥接，测试调度、错误及取消后的传播/清理。不能通过全局共享可变 Map 修复，否则可能串用户信息。

### 11.8 timeout 已生效而 SQL 仍运行，是否框架 Bug？

不一定。取消是协作信号，驱动和远端未必响应。应用超时只限制等待结果，需要查询/驱动超时与资源释放策略；验证取消后的实际连接和任务，而不是只验证响应在期限内返回。

## 12. 验证矩阵与本次执行范围

对示例聚合控制器，应验证两边正常、任一 4xx/5xx、任一空体、慢响应、连接获取超时和客户端取消。正常结果必须组合正确字段；错误映射应保留内部 cause 并输出稳定契约；空体不能误报完整成功；超时后观察连接与下游是否仍工作。

用 MockMvc 验证 MVC 分派、绑定和错误映射，用 WebTestClient 验证响应式 HTTP 契约，用 Reactor StepVerifier 验证流的值、错误和完成；它们不自动证明真实网络断连和池资源释放。还需受控测试服务器、真实连接器与慢消费者实验，分别记录响应交付时间与后台资源回收时间。

对隔离调度器，超过线程/队列预算时要看到受控拒绝或限流，而不是无限内存增长。对上下文，同时发不同 traceId 请求并制造切线程，确认日志不串请求。对流式接口，在发送若干事件后断开，确认游标/文件/缓冲释放，同时验证已提交写入仍可查询。

本次正文示例未实际编译、运行 Spring 应用或执行网络故障实验，不把上述验证计划宣称为已通过测试。已人工核对原主题覆盖、执行顺序、异常/取消语义、API使用与 Markdown 结构。生产参数需要目标 JDK、服务器、驱动和团队负载下的实测。

## 13. 面试前速记

- 异步不等于非阻塞，Mono/Flux 不等于另起线程。
- MVC 有同步与异步路径，虚拟线程降低等待成本但不扩大下游容量。
- WebFlux 事件回调要短，阻塞源必须隔离且有界；大面积阻塞依赖应重新评估模型。
- 限输入、限扇出、限缓冲、限等待；背压只在可传播边界内成立。
- Deadline 管总预算，timeout 与取消不能撤回已发生副作用。
- Context 绑定逻辑订阅，ThreadLocal 绑定线程；跨异步边界要验证传播。
- 流式响应提交后无法随意改状态，必须设计中途失败与恢复协议。
- 选型依据业务负载、依赖、测量和维护成本，修复必须在故障条件下复测。

## 14. 官方来源与版本范围

来源用于核验，不替代本章正文。框架细节固定以 Spring 6.2 / Boot 3.5 为基线；Reactor 文档 release 链接会滚动，落地时应对齐 Boot 实际管理版本，不机械套用新版默认值。

- [Spring Framework 6.2：DispatcherServlet](https://docs.spring.io/spring-framework/reference/6.2/web/webmvc/mvc-servlet.html)
- [Spring Framework 6.2：WebFlux Overview](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/new-framework.html)
- [Reactor：Threading and Schedulers](https://projectreactor.io/docs/core/release/reference/coreFeatures/schedulers.html)
- [Spring Boot 3.5：SpringApplication](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html)
