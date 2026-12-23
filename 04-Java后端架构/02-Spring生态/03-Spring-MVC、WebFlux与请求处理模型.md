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
    Mono<ResponseEntity<Map<String,Integer>>> stock(@PathVariable("id") String id) {
        if (id.equals("empty")) return Mono.just(ResponseEntity.noContent().<Map<String,Integer>>build());
        if (id.equals("fail")) return Mono.just(ResponseEntity.status(503).<Map<String,Integer>>build());
        return Mono.delay(Duration.ofMillis(id.equals("slow") ? 1000 : 120))
            .map(t -> ResponseEntity.ok(Map.of("available", 7)));
    }
    @GetMapping("/prices/{id}")
    Mono<Map<String,Long>> price(@PathVariable("id") String id) {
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

**区分三个尺寸限制。** 假定 API 允许 1MiB 解压后的 request body、一批最多100对象、单个 JSON token/嵌套结构受限。场景 A 2MiB Content-Length，入口可在读 body 前拒绝413；B 分块上传没有 Content-Length，读过累计1MiB时才知超限；C 200KiB 压缩数据解压为5MiB，若只检查 wire bytes 就放过过大数据（在哪层解压就在哪层设 expanded limit）；D 50KiB JSON 含101条小对象，字节检查通过但业务批次校验失败。深层嵌套或超长字符串还要限制 parser（如 Jackson StreamReadConstraints 按实际版本配置），不能只监控总长度。入口/应用错误契约要约定413 vs 参数/业务400；交付前读取阶段可改状态，已经部分响应时不能随意更改（第5.3节）。

Boot 3.5.0 对自动配置的 codecs 使用 spring.http.codecs.max-in-memory-size（旧版 spring.codec 前缀注意版本迁移）。示例限制聚合内存256KiB：

~~~properties
spring.http.codecs.max-in-memory-size=256KB
spring.servlet.multipart.max-file-size=2MB
spring.servlet.multipart.max-request-size=3MB
~~~

前者对 Boot 自动配置 WebFlux server/WebClient codecs 起作用，不是所有自行构建客户端的全局限制；后两者是 MVC multipart，不能作为普通 JSON 请求或 WebFlux multipart 限制。WebFlux multipart 有独立 spring.webflux.multipart.* 内存、每 part 磁盘、parts 数量策略。若使用第4节手建 WebClient.builder，可显式配置 `.codecs(c -> c.defaultCodecs().maxInMemorySize(256 * 1024))`，避免误以为自动定制器注入所有 builder。单次聚合300KiB JSON 对象可能 DataBufferLimitException，若响应是流式数组，解码器按对象解析则可能成功处理1000个1KiB对象；后接 collectList 又累计约1MiB payload（对象更大），没有由 codec limit 自动终止。该异常也不必然映射413，若在消费下游响应时发生则是服务消费错误，而非用户 request 过大。

MVC 示例 `@RequestBody byte[]`/MultipartFile#getBytes() 会一次性持有数据，处理大文件应以流式读取到有界输出/隔离存储、按块计数；Servlet blocking read 会占线程，WebFlux raw DataBuffer 则有第6节的引用释放边界。仅检查 request.getContentLengthLong() 在 absent 时可能得到 -1，不能用负数当实际大小。业务身份与资源访问应先检查（例如 user=A 的 /orders/42 属于 B，DTO 合法也必须403或按业务隐藏策略404），而非将全量订单读入再于输出端过滤。这一节仅界定请求执行顺序；鉴权策略详见 Spring Security 章节。


### 5.2 Deadline 比零散 Timeout 更容易保持预算

Timeout 是某一步允许等待多久；Deadline 是整个操作最晚完成的时刻。若入口预算 1 秒，三个调用每个都设 1 秒并顺序执行，整体可能超过 3 秒。应根据已消耗时间计算剩余预算，预留响应编码和网络时间，向下游传播受控截止信息。

外部传入的 deadline 不能无限信任，应裁剪到服务策略范围。已无剩余时间就不要再排队或重试。连接池等待、业务线程池等待和下游读取都要计入，而不是只有 socket 超时。

超时后的服务端处理可能继续运行，尤其不可中断 SDK 和远程写操作。因此需要把响应超时率与“响应后仍在工作的任务数”关联观察；否则客户端早已收到错误，服务还在后台耗资源。

**给定 deadline 逐步扣除。** 外部入口请求开始1000ms为总预算，使用 monotonic clock（System.nanoTime 测本地 elapsed，不比较不同机器的 nanoTime；跨服务传递协议约定的绝对截止或剩余预算要考虑时钟误差并裁剪）。本服务最大预算1000ms，即使不可信调用方传10s也要截断为1s。分配响应编码/出站余量100ms：

| 时刻 | 已发生 | 剩余可用于业务调用（1000 - elapsed - 100） |
|---|---|---:|
| t=0 | 收请求 | 900ms |
| t=120 | 参数/授权完 | 780ms |
| t=320 | 池等待及连接获取再耗200ms | 580ms |
| t=620 | 第一次下游调用消耗300ms并可重试失败 | 280ms |
| t=720 | 抖动退避100ms后 | 180ms |

若该调用至少需要200ms才合理（例如一次查询的策略最小预算），t=720 已没有一次可接受的重试窗口，应直接失败并留编码时间。若退避只有50ms，剩230ms，可把下一次调用 timeout 截断到230ms（前提操作幂等且有必要）。若 SDK timeout 仍固定1s，入口可能先返回失败，后台线程又执行数百毫秒。把总截止作为显式参数传给各资源边界，而非使用 ThreadLocal 中永久不变的“每次 timeout=1s”。

示意代码计算本地余量：`remaining = budgetNanos - (System.nanoTime() - startedNanos) - reserveNanos`，若 <=0 不启动下一步；每次重试重新计算；从用户 header 读到巨大/负值应拒绝或按策略截断，不能在 duration 转换前溢出。对于 Mono 终止时的 timeout 还需记得客户端实际写入在其之后。对于 Flux timeout 常限制相邻元素之间的间隔（首元素也有等待约束），不能用它表达“总流必须在1s内完整”；长连接通常本来不需要1s总时限，但需要 idle/heartbeat/最大存活策略。


### 5.3 响应提交前后，错误映射能力不同

Problem Details 是结构化错误表示，常见字段有 type、title、status、detail、instance，可附稳定业务码和 traceId。对外消息帮助调用方采取动作，对内日志保留原始原因；不能暴露 SQL、访问令牌或堆栈。

MVC 可以用 @RestControllerAdvice/@ExceptionHandler，WebFlux 注解控制器也支持相应异常处理机制。但安全过滤链和更早的解析失败可能走另一条错误通道，需要统一契约测试。不能只给 Controller 写一个异常处理器便宣称所有错误格式统一。

响应头和部分响应体一旦发送，通常不能再把状态从 200 改成 500，也不能在已发送的 JSON 后追加另一份 Problem Details。流式协议应预先定义中途失败信号，或关闭连接并让客户端按游标重连。日志要区分“完整成功交付”和“开始输出后失败”，否则成功率可能虚高。

**响应状态机。** 在 Servlet API，response.isCommitted() 表示状态与头已发送/提交；flushBuffer 或写满容器缓冲可提交。WebFlux ServerHttpResponse.isCommitted() 与 beforeCommit(Supplier<? extends Mono<Void>>)、writeWith(Publisher<DataBuffer>) 相关，AbstractServerHttpResponse 的实现包含 NEW、COMMITTING、COMMITTED 等状态；提交前可用 beforeCommit 注册异步动作，不能在任意时刻无视状态改变头。HTTP/2 状态等协议细节不改变头先于 body 的基本事实。

例：GET /export 返回流式 NDJSON（每行一个 JSON），初始 status=200 未提交，t=10 读第一行出错，可在尚未提交前映射500 ProblemDetail；若 t=10 已成功发送 headers，t=20 已发送第1、2行，t=30 DB 抛错，则状态仍200，后续只可能断流或按已约定的 in-band error event 终止。若是普通 JSON 数组已输出 "[" 和两个元素，随便追加另一份错误 JSON 会产生无效协议。错误处理中检查 committed，不尝试同时写第二个响应。成功指标区分 response-start 与 response-complete，记录传送字节、终止原因和游标；用客户端校验结束标志或预期完整性，而不是看到200就确认整批数据已收完。HTTP 错误契约与状态码更多见[REST 与 HTTP 语义](../03-API设计/01-REST资源建模、HTTP语义与状态码.md)。


### 5.4 客户端断开不是业务回滚

客户端断开后，WebFlux 链可能收到取消；MVC 中常在后续写入或容器通知时发现，不应假设瞬间检测。释放订阅、定时器和流式资源很重要，不能指望一个 finally 自动覆盖所有异步生命周期。

对于读取流，可以终止无用查询并关闭游标；对于已提交的订单事务，取消不能撤销数据库提交。事务提交后通知客户端失败，重试必须通过幂等键返回已有结果。若业务要求异步处理，请先可靠接受任务、持久化状态并返回可查询标识，而不是把长事务绑定到浏览器始终在线。

**写入与断开的分离时间线。** 使用虚构订单 ID=42，客户端发送幂等键 K，数据库事务原子写订单与 K→result。场景：
- t=10 POST 进入 → t=50 尚未提交，客户端断开；如果取消实际传到当前事务且事务管理器响应，有机会回滚；如果业务已脱离连接或驱动不可中断，可能继续完成；
- t=100 COMMIT 成功 → t=101 客户端断开 → t=110 server 写响应失败。此刻订单仍存在，不能通过重新抛出异常自动撤回已提交事务；
- t=250 客户端使用同键 K 重试，服务查询已持久化结果返回订单42；若使用新键或仅以内存 Map 去重（服务在 t=120 崩溃重启），可能重复创建。

因此要将“取消已传播、DB transaction aborted、HTTP reply lost、已提交”分别观测。即使检查请求是否断开，也无法把 HTTP delivery 与数据库 commit 原子化。可靠异步接口在落任务/状态（与唯一请求键同一持久边界）后返回202，然后可以断开查询，不使用 Controller 中的裸 subscribe 冒充持久队列。更完整幂等与错误模型见[API 幂等与兼容性](../03-API设计/03-API版本、向后兼容、幂等性与错误模型.md)。

## 6. 背压、流式传输与内存边界

### 6.1 request(n) 不等于网络世界里的全局流量开关

背压（Backpressure）在支持相同协议的生产消费链上控制需求。HTTP 对端、数据库驱动、消息系统、操作系统 socket 与浏览器的缓冲方式不完全相同。Reactive Streams 的元素需求不能直接等同于 TCP 字节窗口，更不能保证数据库只读取 n 行。

因此要画清边界：来源是否支持按需读取，驱动是否预取，操作符是否缓冲，编码是否聚合，出口是否慢。上游不可减速时，只能在业务允许范围内选择有界缓冲、丢弃、保留最新值、拒绝或持久化转存；没有一种策略能同时保证无限输入、零丢失、有限内存和任意慢消费。

例如实时仪表盘可只保留最新状态；支付事件不能任意丢弃，应通过持久化日志/消息系统保存并控制消费；批量导出可限制并发与导出大小。这些选择由业务数据语义决定，而不是默认加 onBackpressureBuffer。

**真正的 demand 怎么演化？** 对遵循 Reactive Streams 的同步 cold Flux.range(1,5)，下游在 onSubscribe 时先不 request：

| 动作 | 可用下游 demand | range 传递 |
|---|---:|---|
| subscribe | 0 | onSubscribe，不发元素 |
| request(2) | 2 | onNext(1), onNext(2)，发送后 demand=0 |
| request(1) | 1 | onNext(3)，然后停 |
| request(10) | 10 | onNext(4), onNext(5), onComplete；剩余额度不会凭空制造数据 |
| 若在第2步后 cancel | — | 不再请求新值；已在途信号可能有竞态，不能假设远端执行一定停止 |

onError 与 onComplete 是终止信号，不要求正 demand；onNext 不能超过累计 request、信号串行。request(0) 或负数违反协议，应向下游错误终止；Reactor Test/官方 Reactive Streams TCK 比手写特殊 publisher 更适合验证规范，不能指望无效 request 的所有非合规实现都一致。普通 subscribe(consumer) 通常请求 Long.MAX_VALUE（无界 demand），并不自动体现慢消费需求。

最小需求实验（需 Reactor 3.7.x，此环境未运行）：

~~~java
Flux.range(1,5)
    .doOnRequest(n -> System.out.println("upstream request " + n))
    .subscribe(new BaseSubscriber<Integer>() {
        @Override protected void hookOnSubscribe(Subscription s) { request(2); }
        @Override protected void hookOnNext(Integer value) {
            System.out.println(value);
            if (value == 2) request(1);
            if (value == 3) cancel();
        }
        @Override protected void hookFinally(SignalType t) {
            System.out.println("terminal=" + t);
        }
    });
~~~

imports：reactor.core.publisher.Flux、BaseSubscriber、SignalType，org.reactivestreams.Subscription。同步 range 无额外异步边界时，预期数字1,2,3，最终 CANCEL，不会输出4/5或下游 onComplete。此 cancel 只是该订阅。给它插入 publishOn(scheduler,2)，上游可能提前获取或缓存元素，doOnRequest 观测会变，不应把上述1:1 demand 推断延伸到整个链。

**背压是方向和单位转换，不是万能限流。** 假定 `source.publishOn(scheduler, 8).map(...)`，publishOn 可向上游先 request(8) 并缓冲，慢下游只请求2时，上游仍可能已有8个元素进入队列；消费一定比例后操作符补充需求（Reactor 实现细节，不应依赖精确阈值设计业务 SLA）。`buffer(10)` 下游请求2个 List 可能向上游请求20个元素；`limitRate(8)` 分割下游大 demand，不代表整个网关每秒只允许8个请求。flatMap(concurrency,prefetch) 中 concurrency 约束同时处理的 inner 数量，prefetch 控制每个 inner 的请求批量；二者都不是总字节限制。

| 无法减速的 hot source，1秒产100事件，消费者20/s，队列容量40 | t≈0.5s | t≈1s（流体估算） |
|---|---|---|
| 无界队列 | 积压40 | 积压80，再1秒约160，长期不稳定 |
| 有界40且溢出 error | 达容量边界 | 之后溢出失败，不能偷偷丢订单 |
| 有界队列+DROP 最新到达 | 接近满 | 只保留20已消费+40等待，其余约40丢失 |
| latest 单槽 | 只保留最近未消费状态 | 旧状态反复覆盖，适合允许跳过中间帧的 gauge |

实际时点取决于离散到达/消费顺序，不是实测吞吐。Reactor `onBackpressureBuffer(maxSize)` 在上游无法继续被需求限制时提供有限缓冲（默认溢出报错，查看具体重载策略），无参不限大小不应放在不受控热源；onBackpressureDrop/onBackpressureLatest 改变数据交付语义，需做丢弃计数和资源释放（原始 DataBuffer 特别注意）。支付事件必须可恢复，应落持久消息系统并保证消费位点/幂等；不把内存缓冲当零丢失保证。TCP 流量控制按字节，socket/channel 内存水位与元素 demand 可相互影响但不是同一协议；数据库 driver 可能预取 N 行，不能靠 request(1) 就断言服务端仅执行一行查询。


### 6.2 collectList、flatMap 与慢客户端如何隐藏积压

Flux 不代表恒定内存。collectList 在完成前保留全部元素；flatMap 高并发会让许多请求和结果在途；缓存、预取与按序合并也会保存尚未交付的数据。若每条数据很大，按元素计数的容量还可能低估字节占用。

教学预算：1000 条慢连接，每条排队 100 个结果，每个结果约 10 KiB，仅有效负载就约 977 MiB，尚未包含对象、编码和连接缓冲。要同时监控连接数、队列长度、字节和最老元素等待时间，不能只看堆总量暂时没有 OOM。

Server-Sent Events（SSE）适合服务器向客户端单向持续发送事件；WebSocket 适合双向消息交互。两者都要设计心跳、空闲超时、最大连接数和重连。SSE 的事件 ID 可辅助恢复，但客户端重连不自动得到 exactly-once：服务端需要保留可重放数据，客户端也可能重复处理，应按事件 ID 去重。

**并发和字节预算推演。** 100个正在导出的 HTTP 请求，各自 `flatMap(loadPage, 4, 8)`（每个 inner 为 Flux<Row>），每行序列化后约10KiB。假设每个 inner 都填满一次8元素 prefetch，且消费者停滞，单请求 inner 预取 payload 约4×8×10KiB=320KiB，100个约31.25MiB；这只是预取这一层的数量级，不含 outer source、融合队列、结果重排、DTO、DataBuffer、socket，不能当实际上限。把 concurrency 从4到16，理想同时订阅的 inner 数与预取需求增4倍，下游最大在途也增加。若每个 inner 只是单值 Mono，prefetch=8 不表示每个 inner 真有8个元素。collectList 再将所有1000行保留到完成，即便上游 chunked，1000×10KiB≈9.77MiB/请求，100请求≈977MiB payload；不能靠调小 publishOn prefetch 修掉 collectList 聚合。

SSE 的具体契约：

~~~java
@GetMapping(path="/events", produces=MediaType.TEXT_EVENT_STREAM_VALUE)
Flux<ServerSentEvent<String>> events() {
    return Flux.range(101,3)
        .map(n -> ServerSentEvent.builder("state-"+n)
            .id(Integer.toString(n)).event("update").build());
}
~~~

imports: org.springframework.web.bind.annotation.GetMapping、org.springframework.http.MediaType、org.springframework.http.codec.ServerSentEvent、reactor.core.publisher.Flux。这里只演示帧，非真实无限事件源。初始客户端收到 id101、102，id103 写到一半断开；若客户端重连携带 Last-Event-ID: 102（表示传输层记录到的事件 ID，并不证明应用已持久化处理），支持 replay 的服务可以重新从103开始，而不是永远只给当前最新值。该静态 demo 不处理 header，不具备 replay。生产协议必须明确游标来自有持久或有界重放能力的数据源，例如保留101..200；当请求 Last-Event-ID=80 而历史已淘汰，返回协议约定的 reset/snapshot，不能静默从101假装完整。若应用已完成处理103但持久化游标仍为102，使用该游标恢复时会重读103，应按事件 ID 去重。浏览器原生 EventSource 会维护自己的 Last-Event-ID，不能把它当业务 ack；持久化游标需由应用协议单独管理（例如恢复请求中携带游标），并定义两者冲突时的行为。心跳可穿过中间代理的 idle timeout（仍需确认代理不缓冲 SSE），不能无限延长资源不释放。

WebSocket 双向消息、独立关闭/TCP/帧；SSE 基于 HTTP 单向 server→client，普通请求可另走 HTTP POST。两者不自动具有业务 ack/replay；心跳成功不等于业务数据追上。对于需要持续订阅的应用，不要用无界 Flux 维持每个连接的全部历史，消息源保留范围、最大连接数、每连接字节/元素上限和 slow consumer 处置须独立定义。MVC SSE 可用 SseEmitter 在异步Servlet生命周期内发送（写仍可能阻塞，清理 emitter 注册表/onCompletion/onTimeout），WebFlux 用 Flux<ServerSentEvent<T>>，两者都受真实客户端与代理消费速度约束。


### 6.3 资源释放与数据缓冲

流式数据库游标、文件句柄和网络响应体应随正常完成、异常和取消都释放。Reactor 可用 using/usingWhen 表达资源生命周期，doFinally 观察完成/错误/取消；不要把观察回调当成自动事务补偿。若清理本身异步，需要把清理结果正确组合，不能仅在 doFinally 中启动一个无人管理的异步任务。

使用 Netty 等引用计数缓冲时，自行截断、丢弃或变换底层 DataBuffer 需要遵守释放约定，否则可能产生直接内存泄漏；反过来过早释放会导致访问已释放内存。普通 JSON DTO 场景优先让 codec 管理缓冲，只有确需操作原始数据时才承担这层复杂性。

**资源所有权必须能说清楚。** 假定订阅时获取 cursor C，已发送行1、2；客户端在第2行后取消。不能只用 `.doOnComplete(C::close)`，因为 cancel 不产生 onComplete。对每订阅独立、同步可安全关闭的资源可以用 `Flux.using(open, cursor -> rows(cursor), close)`；若关闭返回 Mono<Void> 则 `usingWhen(acquire, use, closeOnComplete, closeOnError, closeOnCancel)` 将异步释放作为生命周期的一部分，而不是丢弃未订阅的 close Publisher。Reactor Core 3.7.6 的 Flux.usingWhen 与 Mono.usingWhen 在终止/值交付时机有差异；正常 Flux 元素可以在 cleanup 前发出，终止信号需等异步 cleanup，若 cleanup 失败会影响终止结果，Mono.usingWhen 连值的发出也等清理成功。不要依赖 cleanup 失败仍能得到成功信号；取消后已没有正常下游接收者，清理失败要有监控。

例如只读流 cursor（伪接口，假设驱动真的提供异步 open/rows/close）：
~~~java
Flux<Row> output = Flux.usingWhen(
    cursorFactory.open(),     // Mono<Cursor>
    cursor -> cursor.rows(),  // Flux<Row>
    Cursor::closeAsync,
    (cursor, error) -> cursor.closeAsync(),
    Cursor::closeAsync);
~~~
初始没有 cursor，订阅后 acquire 一个；消费成功→消耗至完成→closeAsync→完成；读错误→closeAsync→错误；取消→closeAsync（仍需验证底层驱动）；若 open 本身出错则没有已获取资源可关闭。close 应幂等、可观察且有界；这是资源关闭不是撤销已提交数据。若 open 实际是阻塞 JDBC，不能因为返回 Flux 就称为异步，仍需隔离并处理取消。using 中的资源源一定要按订阅获取，不在 controller 单例字段共享同一 cursor。

**DataBuffer 引用计数推演（Netty pooled buffer）。** 假设 decoder 得到 B1，refCnt=1。
- 正常只读并复制所需 bytes 后 DataBufferUtils.release(B1) → count降到0，可回收到池；不能再从 B1 读。
- 将 B1 交给下游异步写入器且由写入器接收所有权：不要在交付后自行 release 同一份引用；如果还要同时自己持有并在异步回调使用，先 retain 增 count（2），两方分别 release 各自份额，最终0。
- 某个支持 discard 的 filter 丢弃 B2 或 publishOn 缓存 B3 后取消，若没有释放丢弃的持有份额，直接内存可能泄漏，即使 JVM 堆表现正常。

自定义有界读取例，只需要每个 DataBuffer 大小（不保存引用，处理完立即释放）：
~~~java
Flux<Integer> sizes = body
    .filter(b -> b.readableByteCount() > 0)
    .map(b -> {
        try {
            return b.readableByteCount();
        } finally {
            DataBufferUtils.release(b); // 本消费者拥有并消耗的引用
        }
    })
    .doOnDiscard(DataBuffer.class, DataBufferUtils::release);
~~~
body 是本消费端取得所有权的 Flux<DataBuffer>；DataBuffer、DataBufferUtils 在 org.springframework.core.io.buffer。doOnDiscard 对支持该 hook 的上游操作符负责被丢弃项，不是所有错误/所有第三方自定义 operator 都自动释放；不要多处注册释放同一份引用或额外对已移交的对象 release。若需将 body 合成一个有上限的 buffer，DataBufferUtils.join(body, maxByteCount) 可在超限抛 DataBufferLimitException 并处理累积输入释放，但返回聚合 buffer 的消费方仍需释放其所有权。正常 JSON DTO 让 codec 管理，避免自己操作 refCnt。验证慢流或取消场景可结合 Netty leak detection（测试环境开启，可能有开销）、direct memory 指标及具体 DataBuffer 生命周期；不以 GC 自动清池引用当保证。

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

### 7.1 Context 的方向与两次订阅的隔离

Context 是 Reactor 每个 Subscriber 关联的不可变 key/value 容器；contextWrite 从**下游向上游**给该订阅写入值，不是 onNext 中额外传一个 Map，也不绑定某个线程。Context 自身不可变，不保证其中任意可变对象也线程安全。给定两个 key 相同的写入：

~~~java
Mono<String> chain = Mono.deferContextual(c -> Mono.just(c.get("traceId").toString()))
    .contextWrite(c -> c.put("traceId", "inner"))
    .contextWrite(c -> c.put("traceId", "outer"));
~~~

subscribe 时从尾部向头部传播，先写 outer，再靠近 source 的 inner 覆盖，deferContextual 读到 inner。若把 deferContextual 放在写入的下游（例如上游 contextWrite(...) 后面 concatWith(Mono.deferContextual(...))），下游 reader 不一定看到上游的写入；它不是任意位置赋值的全局线程上下文。flatMap 内部订阅中的 contextWrite 一般只作用自身内链，不应依赖修改外层上下文。Context 中 key 冲突要用约定键，避免两个库互相覆盖。

模拟两个请求，各自在不同或同一 scheduler：
~~~java
Mono<String> identify = Mono.deferContextual(c ->
    Mono.just("request=" + c.get("traceId")))
    .publishOn(Schedulers.parallel());

Mono<Tuple2<String,String>> pair = Mono.zip(
    identify.contextWrite(c -> c.put("traceId","R1")),
    identify.contextWrite(c -> c.put("traceId","R2")));
~~~
imports reactor.util.function.Tuple2、reactor.core.publisher.Mono、reactor.core.scheduler.Schedulers。预期 pair 第1项 request=R1，第2项 request=R2，具体线程顺序不重要。identify 虽是同一个装配对象，两次订阅各有 Context。若把 traceId 放共享 volatile String，R1 写后 R2 覆盖，R1 回调可能读 R2；线程安全读写不是请求级隔离。若简单 MDC.put 在入口线程 E0，后续回调到 E1 不保证继承；同一 E0 还会处理多个请求，忘记 remove 会串数据。

WebFilter 可先由受控 tracing 生成/验证 traceId，再 `return chain.filter(exchange).contextWrite(c -> c.put("traceId", trustedTraceId));`，不要靠 client header 自称某身份。需要把 Context 桥接给使用 ThreadLocal 的 logger/Micrometer instrumentation 时，使用相应 context propagation 与 accessor（Micrometer Context Propagation + Reactor 支持）；自动传播模式必须在应用启动时配置、验证已注册的 accessor，且不能认为任何 ThreadLocal 自动复制。也可在有限回调内按读到的 Context 设置 MDC 并在 finally 恢复原值/清理。若跨线程使用安全身份、租户等，优先使用框架提供的上下文绑定，不能只传播字符串然后把它当授权（WebFlux ReactiveSecurityContextHolder 和 Servlet SecurityContextHolder 不同）。日志不可输出敏感凭证或完整 body。

### 7.2 事务为何取决于执行模型

假设传统 Spring 声明式事务业务方法 transfer() 在线程 W1 进入代理，DataSourceTransactionManager/JpaTransactionManager 绑定当前线程连接/EntityManager，T1 update A 后提交异步调用给 W2 update B。W2 没有 W1 资源绑定，可能开新连接/事务；T1 在 W1 回滚并不能撤销 W2 已提交的 B。即使捕获 Future 等它，也不等于两个 update 在同一事务；不要把 JPA EntityManager 在异步任务间共享（也不是线程安全组件）。如果一个虚拟线程承载同步方法整个调用栈，ThreadLocal 仍附着该虚拟线程，carrier 切换不会自然丢掉它；开启新虚拟线程执行另一个子任务则仍是新逻辑线程。事务传播和连接池详细机制见[Spring Data JPA 与事务](04-Spring-Data-JPA、事务传播与连接池.md)。

R2DBC 兼容 reactive transaction 所有者的状态放在 Reactor subscriber Context。Spring 的 ReactiveTransactionManager 在订阅时取得资源，TransactionalOperator 将 Publisher 的生命周期与 commit/rollback 联系起来。假设初始 DB A=100, B=0；以下为机制示意（repo 是 R2DBC repository，返回完成或 error 的 Mono，不是 JPA/阻塞库）：

~~~java
Mono<Void> operation = repo.debit("A", 10)
    .then(repo.credit("B", 10))
    .then();
Mono<Void> withinTx = operation.as(transactionalOperator::transactional);
return withinTx; // 让 WebFlux 订阅，不在这里自行 subscribe
~~~

具体取决于 repo 是否在执行时检查更新行数与余额约束、同一个 transaction manager/resource factory，下面假设二者属于同一合法 DB 事务且出错都会回滚。
- 未订阅：没有开始 reactive 事务，也没有扣款（repository 应是 cold 执行描述）；
- debit 成功、credit 成功、operation 正常完成：管理器完成事务 commit，此后 A=90/B=10；
- debit 成功、credit error 在事务内部向外传播：rollback，可回到 A=100/B=0；
- 如果把 onErrorResume 放在 transaction 内吞掉 credit 失败并改为正常完成，可能被当作成功而提交部分业务写（某些数据库错误已使事务不可提交则不同）。要在边界外映射错误，或明确 rollbackOnly/传播失败。
- Spring 5.3+ 响应式 TransactionalOperator 对在事务尚未成功完成的取消通常发起 rollback（6.2.7 源码使用 Flux.usingWhen 的 cancel cleanup 路径）；不能承诺取消一定赢过已经开始的 commit、也不能保证外部系统副作用撤回。对多值事务 Publisher，下游 take(1) 可能提前 cancel，不能因为收到第一行就断言 commit 成功；读取持久结果确认。

R2DBC 与 JDBC 仍共享数据库容量与隔离约束；在单连接事务中 flatMap 并发发多条 SQL 也未必被驱动支持或有你想要的顺序，依赖关系用 then/concatMap 顺序组合。外层 subscribe 内部再裸 subscribe 会切断 Context/事务边界；返回同一组合链而非脱离事务的并行任务。注意 R2DBC 没有 JPA persistence context/懒加载完全等价能力，不把迁移理解为把返回类型从 List 换 Flux。完整事务传播/SQL 详见下一章。

## 8. 怎样选择：先找约束，再比较方案

| 工作负载与约束 | 倾向方案 | 必须验证的代价 |
|---|---|---|
| 以 JPA/JDBC 和阻塞 SDK 为主的 CRUD | MVC，有需要再评估虚拟线程 | 池等待、下游连接与准入 |
| 大量并发慢 I/O，依赖均支持非阻塞 | WebFlux 或其他非阻塞方案 | 全链阻塞点、调试与上下文成本 |
| SSE、聚合网关、长连接 | WebFlux 是合理候选，MVC 异步也需比较 | 慢消费、缓冲、取消、代理超时 |
| CPU 密集计算 | 两者都须限并行或移交计算服务 | CPU 饱和、调度和排队 |
| 少量异步外部调用，团队主要使用 MVC | MVC 配合合适客户端 | 避免为局部异步整体重写 |

先确定瓶颈是等待线程、下游连接还是 CPU/序列化/SQL；稳定的 JDBC 服务不能仅因框架名称而迁移。以下把三个常见选择换成具体容量门槛，判断哪些变化真正使选型反转。

**用数值选型，而不是通过技术标签。** 三个假设场景（不做 benchmark 声明）：

| 负载与约束 | 先算的资源 | 决策、反转条件 |
|---|---|---|
| 300次/s CRUD，平均 JDBC 持连接80ms，应用CPU约4ms/request，单实例8核，DB连接上限40 | 稳定期需求24个连接，纯 CPU 约1.2核，40/0.08=500查询/s 理想上界 | MVC + 有界连接池/准入；若实际 worker 等 I/O 而内存占用过高，可测 Java21+ virtual threads；请求成对 SQL 或 DB 时延恶化会先撞连接容量，反对仅换 WebFlux |
| 聚合网关 800请求/s，每个2个非阻塞查询，各平均150ms，同时发 | 理想在途1600×0.15=240个下游请求（另有入口、编解码、TLS）；如果两个服务各只能接100 concurrent，总需求每个120，已经超限 | 无法仅换模型达到800/s；先缓存/批量/限流或扩容，若下游容量满足且高并发 I/O，WebFlux合理；MVC async + WebClient也是低风险试点 |
| 5000个 SSE 连接，每连接每秒1个200字节帧 | 仅有效载荷约1MB/s、5000 socket+心跳+缓冲；若每连接允许积压100帧，单payload100MB（十进制） | WebFlux降低占等待线程的成本，但慢客户端触发每连接上限和重连；MVC SseEmitter也可行，必须实际比较阻塞写 executor 容量；若每事件需同步 DB 查，5000 query/s可能先摧毁 DB |

若负载为 CPU-bound 800次/s × 20ms CPU =16 CPU核的理论需求，8核无法持续承担，即便有10000个虚拟线程或8个 event loop 也不行；需要减少计算、缓存、水平扩展或有界计算池。不能在 event loop 中直接运行20ms×大量请求长任务；移到 fixed core-sized CPU 池并限制队列，超载拒绝/降级。请求总预算还要计入跨节点调用。

把迁移做成对照实验：保留同样的 ingestion rate（open-loop 压测让慢响应不隐式降低到达率），相同数据、连接/请求预算与错误注入；记录实际到达率、完成率、错误码、p50/p95/p99、CPU核数/使用率、heap/direct bytes、线程数、业务池/HTTP pool pending、在途和取消后资源回收。避免把“客户端压测固定并发，吞吐低导致请求更少”误判为延迟改善。能满足需求且故障可定位的最简单结构优先，不为了 Reactive 而重写稳定 JDBC 服务。

## 9. 排障推演：上线 WebFlux 后所有接口一起变慢

**用一组自洽假设复盘**（不是实测）。假设4条 event loop，每条平均承载1/4请求；总流量200/s。15% 请求要调用同步认证 SDK，且变慢至200ms，每次占住调用线程。SDK阻塞需求=200×0.15×0.2=6个线程持续忙，已经超过4条 event loop，哪怕其他业务 CPU 为空，系统也无法持续消化。初始 SDK 耗10ms时需求只有0.3线程，因此过去没觉察到错误。即使只有 E0 被阻塞一段时间，其他共享连接亦出现尾延迟；当负载分布到所有 loop，队列增长。此时 CPU低是等待，不代表有可用的事件线程。

排查顺序和预期证据：

| 具体观察 | 如何验证 | 可能反证或下一步 |
|---|---|---|
| reactor-http-nio-* 的某几线程停在 SSL SDK Future.get/JDBC/socket read/监视器 | 同一故障窗口取多次 stack/thread dump 或 JFR，结合事件 loop 排队/调度延迟 | 单次采样只是瞬间，锁/CPU密集也会堵；确认阻塞在共享 loop 而非专用池 |
| SDK 隔离后 event loop 恢复但 legacy-db pending不断增长 | 监控 blocking executor active/queued/oldest wait，DB/HTTP 连接池 pending/active及超时原因 | 只是移动瓶颈；入口准入、限制并发、缩短真实底层等待，不能继续加无限队列 |
| 所有线程快但 heap/direct memory持续上升 | heap dump 查 List/队列持有、metrics 沿 codec/连接/预取边界，测试环境检查 Netty leak detection | 若只是池内已回收的缓存/分配没有归还 OS，不是必然泄漏；检查存活引用、稳态和 allocator 指标 |
| timeout 错误升高而后台 query active不降 | 按请求 ID 对齐取消、驱动真正完成/归还连接和 server committed 时间 |取消不是资源完成，限制真实 query time、隔离不可取消 SDK，明确定义 UNKNOWN 结果 |
| 响应平均变快但完整交付率下降 | 统计 HTTP started vs completed/closed，模拟慢客户端 | 200 status 不能证明 SSE/大响应完整，核对流重连及游标 |

短期修复：把30个/s的认证 SDK 调用放入专用 bounded executor。若第三方仅允许4并发且每次200ms，容量理想20次/s，仍少10次/s；因此应限制承载该 SDK 的请求到不高于实际可持续率（正常方案可暂拒绝其余或降低流量，认证状态不能用“默认允许”降级），同时修下游/缓存合乎安全约定的结果或换非阻塞 API。把 worker 改16并不能扩展下游4并发限制。长期比较 MVC+同步 SDK、虚拟线程、全非阻塞改造，按业务路径测。修复验证：分别注入 SDK 200ms/超时、不回应取消、慢 client、错误响应，在固定到达率下确认无关 endpoint 的 p99、阻塞池 queue 不持续增长，被拒绝请求的状态明确，已提交写操作可查询。用相同负载前后比较，不虚构性能提升幅度。

## 10. 面试回答与追问

以下均为本章面试练习题，不是任何公司的官方真题。先推演机制，然后给选型条件。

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

### 10.4 HandlerMapping、HandlerAdapter、Filter、Interceptor 分别负责什么？

**答案：** 容器先运行 Filter 链，DispatcherServlet 再查 HandlerMapping 得到 handler 和 interceptor；前者决定“谁负责这个请求”，HandlerAdapter 决定按该类型的约定怎样调用（绑定/转换/校验、执行 Controller、处理返回值）。Interceptor 在 handler 周围，Filter 更靠近 Servlet 请求边界。比如 GET /orders/abc 匹配路由后 long 转换失败返回400，I1 pre 可能已跑，Controller 未执行；POST JSON 合法但 quantity=0 时是 DTO 校验错误。F2 若认证拒绝并不调用 chain.doFilter，DispatcherServlet 从未运行。三个失败的原因不同。

**追问：** Advice 能把安全 Filter 的错误自然统一吗？不会，Filter 抛错的位置通常在 dispatcher 之外；要通过安全异常入口、自定义过滤器的错误处理或容器错误映射保证契约，不能认为 @RestControllerAdvice 把所有错误包住。postHandle 能在 JSON 已写后补响应头吗？不能保证，@ResponseBody 的消息转换常在 adapter.handle 中已写入；应该在适合的提交前钩子设置 header。

### 10.5 Callable、DeferredResult 的线程和状态题

**题：** 只有一个 MVC async worker 和一个队列槽，R1/R2/R3 返回 Callable，各需长时间执行，且在前两个未完成时提交第三个。R3 的状态是什么，容器 worker 是否一直等待 R1？

**答：** 原 Servlet worker 启动 async 并返回，不必直到业务 Callable 完成一直持有。R1 获 async worker，R2排队，R3拒绝；拒绝由执行器反馈/异常映射，非天然429。Controller 初次调用只生成 Callable；完成后 AsyncContext.dispatch，MVC 取保存的并发结果完成响应，不再执行业务方法 body。若 DeferredResult 由外部回调 setResult，它不自动申请业务 worker，依赖生产者，且多个回调竞争只接受首次结果。超时后 callback 还可能运行，要独立清理。

追问：为什么两次 filter/interceptor 日志？REQUEST 与 ASYNC dispatch 不等于两个业务请求，按 dispatcher type/async callbacks 与 request ID 关联；超时和 error 也可能没有预期的正常第二次分派，不能双计或漏计。

### 10.6 给定 Reactor 链，两个订阅到底执行几次？

**题：** load 每调用使 count+1；设 count=0，装配 `Mono.just(load())`，没人订阅，count多少？如果改 `fromCallable` 并订阅两次呢？链尾 `publishOn(b)` 可以保护事件 loop 吗？

**答：** just 的 Java 实参先求值，count=1；两个订阅复用该值；fromCallable 装配不执行，两个订阅各执行一次，count=2。publishOn 只影响位置之后的下游信号处理，无法改变已执行的代码。把真正阻塞源延迟包装并在源附近订阅调度；线程容量和底层硬超时另配。即使从 Callable 返回 Mono 再加 subscribeOn，也不保证非阻塞网络回调都执行在该 scheduler。

追问：多个请求共用 `flatMap(..., 2)` 就保证全局最大2个下游调用？不，concurrency 是该外层订阅内部的并行 inner 上限；100订阅可能约200调用，还需共享连接/准入限制。要求按输入顺序且慢头项不能被超越时 concatMap 顺序或 flatMapSequential 保序缓存，代价不同。

### 10.7 WebClient 的超时和 zip 失败题

**题：** HTTP/1.1 池4连接占满、2个 pending 已满，下一次 acquire 是否等100ms？已取得连接后，对端每300ms读一部分而未结束；responseTimeout=400ms 与聚合 Mono timeout=800ms 会怎样？

**答：** 新 acquire 因 pending 槽满可立即失败，不必等 acquireTimeout。已取得连接的另一个请求中，300ms读间隔没越过400ms，response timeout可能一直不报；800ms总 Mono 尚未完成则超时（只约束结果，不代表远端停止或响应写完）。要诊断 pool 队列、连接、读间隔、总体截止，不能统称 socket timeout。zip 若 stock 在100ms报错，price尚未完成，会 cancel price 的已有订阅，不能承诺 price 远端没继续执行。空 Mono 非错误但 zip 无值，需显式区分未知与成功。

### 10.8 Context、事务和取消的深入追问

**题：** 某 WebFilter 把 traceId 装入 ThreadLocal，两个请求 R1/R2 都在同一 E0 处理，切 scheduler 后会怎样？

**答：** E0 上的 ThreadLocal 值并非请求专属，若复用/切线程会串或丢。通过 contextWrite 把值作为 subscriber Context 向上游传递，每个订阅独立，deferContextual 在执行时读；再按受支持 instrumentation 把需要的字段桥接给日志，并恢复/清理。若 Context 值本身可变且被不同订阅共享，仍会竞态。

追问：R2DBC transaction 内后续 Flux 被 take(1) 提前取消，能保证已经看到的第一条记录所属写事务提交？不能，ReactiveTransactionManager 在完整链终止才确定 commit/rollback，Spring TransactionalOperator 对取消尝试 rollback，可能与已经进行的提交竞争。不能把第一条 onNext 当提交凭据。普通 JDBC 事务切线程又为什么不同？它使用线程绑定资源，新线程不自然共享该连接，已独立提交的操作不会随原事务回滚。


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

### 11.9 Boot 同时引入 starter-web 与 starter-webflux，返回 Mono 是否自动切换 server？

不。Boot 3.5 按类路径等条件推断，通常两者同在时选择 Servlet MVC；MVC 有响应式返回值适配器，不意味着请求由 DispatcherHandler/非阻塞 server 处理。检查实际 ApplicationContext/server 类型，而非方法签名。

### 11.10 一个 Flux 请求3个元素，为什么 source 在加入 publishOn(...,8) 后可能收到 request(8)？

publishOn 可能预取并缓存以支持异步边界；下游需求限制下游所收 onNext，但上游会看到经过操作符重写的需求。prefetch=8 不等于 8 bytes，也不等于每秒8请求；要在每个边界约束字节、并发与队列。

### 11.11 SSE id102 已处理但未存 checkpoint，重连携带 Last-Event-ID=101，是否会再次处理102？

可能，会从102重播，若事件已从保留范围移除则需要约定的 reset/snapshot。数据端要有 replay 范围，消费者按 id 去重（副作用也需持久去重）；EventSource 重连本身不提供 exactly-once。

### 11.12 静态 codec 限制256KiB，为何100个请求每个 collectList 1000条10KiB数据仍可能近1GiB payload？

codec 限制某一聚合/解码阶段，不是每个业务流端到端内存限制。100×1000×10KiB≈976.56MiB，尚未含其他开销；需要取消全量聚合、分页、限制请求数和慢消费者，而不是只减小单个 codec 上限。

### 11.13 已把慢调用移出 event loop，但 4个下游并发、平均200ms、30调用/s；为什么队列仍增长？

理想服务容量 4/0.2=20/s，需求30/s超容量，持续净积压约10/s（无拒绝时）。隔离保护其他请求不被共享线程拖住，不扩容下游。可在入口有界拒绝、减少调用或改善下游；若10个/s连队列都超预算，不应通过无界重试求“全部成功”。


## 12. 验证矩阵与本次执行范围

对示例聚合控制器，应验证两边正常、任一 4xx/5xx、任一空体、慢响应、连接获取超时和客户端取消。正常结果必须组合正确字段；错误映射应保留内部 cause 并输出稳定契约；空体不能误报完整成功；超时后观察连接与下游是否仍工作。

用 MockMvc 验证 MVC 分派、绑定和错误映射，用 WebTestClient 验证响应式 HTTP 契约，用 Reactor StepVerifier 验证流的值、错误和完成；它们不自动证明真实网络断连和池资源释放。还需受控测试服务器、真实连接器与慢消费者实验，分别记录响应交付时间与后台资源回收时间。

对隔离调度器，超过线程/队列预算时要看到受控拒绝或限流，而不是无限内存增长。对上下文，同时发不同 traceId 请求并制造切线程，确认日志不串请求。对流式接口，在发送若干事件后断开，确认游标/文件/缓冲释放，同时验证已提交写入仍可查询。

### 12.1 已实际运行的 JDK 机制实验

以下是一份独立 Java 源文件，使用 CountDownLatch 固定并发事件的先后（不是用 sleep 猜测调度），测试等待隔离、虚拟线程配额、取消结果与执行副作用的区别、以及 JDK Flow demand。把代码保存为 RequestModelLab.java；Java 21+ 用 `java -Xmx128m RequestModelLab.java` 运行；失败时抛 AssertionError 或超时，不需要额外依赖、端口、网络或数据库。

~~~java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class RequestModelLab {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static void await(CountDownLatch l) {
        try {
            if (!l.await(3, TimeUnit.SECONDS)) throw new AssertionError("latch");
        } catch (InterruptedException ex) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(ex);
        }
    }

    // One-thread executor stands in for one event loop, not a Netty instance.
    static void eventLoop() throws Exception {
        var e = Executors.newSingleThreadExecutor();
        var io = Executors.newSingleThreadExecutor();
        var entered = new CountDownLatch(1);
        var release = new CountDownLatch(1);
        var ioEntered = new CountDownLatch(1);
        var ioRelease = new CountDownLatch(1);
        try {
            Future<?> first = e.submit(() -> { entered.countDown(); await(release); });
            await(entered);
            Future<String> r2 = e.submit(() -> "R2");
            check(!r2.isDone()); // first holds the only worker
            release.countDown();
            first.get(3, TimeUnit.SECONDS);
            check(r2.get(3, TimeUnit.SECONDS).equals("R2"));

            // Event loop only schedules a task; wait is on a different worker.
            Future<Future<?>> dispatch = e.submit(() -> io.submit(() -> {
                ioEntered.countDown(); await(ioRelease);
            }));
            Future<?> slow = dispatch.get(3, TimeUnit.SECONDS);
            await(ioEntered);
            check(e.submit(() -> "R3").get(3, TimeUnit.SECONDS).equals("R3"));
            check(!slow.isDone());
            ioRelease.countDown();
            slow.get(3, TimeUnit.SECONDS);
            System.out.println("single worker: R2 queued; isolated wait: R3 advanced");
        } finally {
            release.countDown();
            ioRelease.countDown();
            e.shutdownNow();
            io.shutdownNow();
        }
    }

    static void virtualPermit() throws Exception {
        var executor = Executors.newVirtualThreadPerTaskExecutor();
        var permits = new Semaphore(2);
        var holding = new CountDownLatch(2);
        var finish = new CountDownLatch(1);
        try {
            Callable<Boolean> work = () -> {
                if (!permits.tryAcquire()) return false;
                try {
                    check(Thread.currentThread().isVirtual());
                    holding.countDown();
                    await(finish);
                    return true;
                } finally {
                    permits.release();
                }
            };
            Future<Boolean> a = executor.submit(work);
            Future<Boolean> b = executor.submit(work);
            await(holding);
            check(permits.availablePermits() == 0);
            check(!executor.submit(work).get(3, TimeUnit.SECONDS));
            finish.countDown();
            check(a.get(3, TimeUnit.SECONDS) && b.get(3, TimeUnit.SECONDS));
            check(permits.availablePermits() == 2);
            System.out.println("virtual threads: 2 admitted, 3rd rejected, permits restored");
        } finally {
            finish.countDown();
            executor.shutdownNow();
        }
    }

    // Future cancellation is an example of result cancellation, not Reactor.
    static void cancellation() {
        var executor = Executors.newSingleThreadExecutor();
        var entered = new CountDownLatch(1);
        var release = new CountDownLatch(1);
        var finished = new CountDownLatch(1);
        var effects = new AtomicInteger();
        try {
            var f = CompletableFuture.supplyAsync(() -> {
                entered.countDown();
                await(release);
                effects.incrementAndGet();
                finished.countDown();
                return 42;
            }, executor);
            await(entered);
            check(f.cancel(true) && f.isCancelled());
            check(effects.get() == 0);
            release.countDown();
            await(finished);
            check(f.isCancelled() && effects.get() == 1);
            System.out.println("result cancelled, worker still completed one local effect");
        } finally {
            release.countDown();
            executor.shutdownNow();
        }
    }

    // JDK Flow, direct executor for deterministic local signal delivery.
    static void demand() {
        List<Integer> received = new ArrayList<>();
        var ended = new CountDownLatch(1);
        try (var pub = new SubmissionPublisher<Integer>(Runnable::run, 8)) {
            pub.subscribe(new Flow.Subscriber<Integer>() {
                Flow.Subscription sub;
                public void onSubscribe(Flow.Subscription s) { sub = s; sub.request(2); }
                public void onNext(Integer value) {
                    received.add(value);
                    if (value == 2) sub.request(1);
                    if (value == 3) { sub.cancel(); ended.countDown(); }
                }
                public void onError(Throwable error) { throw new AssertionError(error); }
                public void onComplete() { throw new AssertionError("cancelled subscriber completed"); }
            });
            for (int i = 1; i <= 5; i++) pub.submit(i);
            await(ended);
            check(received.equals(List.of(1,2,3)));
            System.out.println("Flow demand: " + received + ", cancelled at 3");
        }
    }

    public static void main(String[] args) throws Exception {
        eventLoop();
        virtualPermit();
        cancellation();
        demand();
    }
}
~~~

本次在 OpenJDK 21.0.13.1 实际执行上述命令，退出码 0，输出：

~~~text
single worker: R2 queued; isolated wait: R3 advanced
virtual threads: 2 admitted, 3rd rejected, permits restored
result cancelled, worker still completed one local effect
Flow demand: [1, 2, 3], cancelled at 3
~~~

怎样解读：第一行验证同一 worker 无法一边阻塞一边处理后续任务，隔离等待后 R3 在慢任务完成前已执行；第二行为两个许可限制三个虚拟线程的进入，最终许可归还；第三行为已取消 CompletableFuture 完成状态与仍在执行的任务相互独立；第四行为只请求2、再请求1、随后取消，即便生产5项也仅收到前3项。此处 SubmissionPublisher 使用直接执行器与小缓冲，是本地 JDK Flow 实验；不等于 Netty event loop、Reactor 的所有操作符或 JDBC 实现已经验证。也不代表虚拟线程卸载 carrier 或驱动取消语义已实测。

### 12.2 可复现的框架级验证（尚未运行）

分别建 mvc-lab 与 flux-lab 两个 Maven 工程，不在同一工程同时添加两个 server starter。固定 Boot 3.5.0，Java 21。先用以下 pom.xml 建 MVC 工程：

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
    <groupId>example</groupId>
    <artifactId>mvc-lab</artifactId>
    <version>1.0-SNAPSHOT</version>
    <properties><java.version>21</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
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

把第2.1节 DemoOrderController 与 OrderAdvice 放入 src/main/java/example/mvc/DemoOrderController.java。再在同目录创建 MvcApp.java：

~~~java
package example.mvc;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MvcApp {
    public static void main(String[] args) {
        SpringApplication.run(MvcApp.class, args);
    }
}
~~~

执行 `mvn test`，下面是 src/test/java/example/mvc/OrderMvcTest.java，可检验正常、转换失败、Advice 与校验失败。MockMvc 不必启动真实 TCP 服务器。

~~~java
package example.mvc;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(DemoOrderController.class)
@Import(OrderAdvice.class)
class OrderMvcTest {
    @Autowired MockMvc mvc;

    @Test void paths() throws Exception {
        mvc.perform(get("/orders/42").param("quantity","2"))
            .andExpect(status().isOk()).andExpect(jsonPath("$.quantity").value(2));
        mvc.perform(get("/orders/abc")).andExpect(status().isBadRequest());
        mvc.perform(get("/orders/99"))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.code").value("ORDER_NOT_FOUND"));
        mvc.perform(post("/orders").contentType("application/json")
                .content("{\"quantity\":0}"))
            .andExpect(status().isBadRequest());
    }
}
~~~

若将第2.2节的 AsyncConfig、AsyncDemo 另存 AsyncConfig.java，可额外用 `mvn spring-boot:run` 启动，向本机 /call 和 /callback 发请求，再用并发与真实容器实验触发拒绝/超时。这些测试与第2.2节预期的 dispatcher 生命周期区分开。不能通过 MockMvc 的同步模拟证明网络断开行为。

Flux 工程复制上述 pom.xml，将 artifactId 改为 flux-lab，替换 starter-web 为 starter-webflux，并给 dependencies 增加：

~~~xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-test</artifactId>
    <scope>test</scope>
</dependency>
~~~

依赖版本由 Boot BOM 管理。以下 src/test/java/example/flux/ReactiveModelTest.java 不需要启动 Spring context（StepVerifier 是 Reactor 测试 Subscriber）。虚拟时间先验证299ms无值、第300ms两值齐全；若将300改成500但断言不改，应失败而不是把测试误解为性能测量。需求实验显式初始请求0，并仅接收共3个元素。

~~~java
package example.flux;
import java.time.Duration;
import org.junit.jupiter.api.Test;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
import reactor.util.function.Tuples;

class ReactiveModelTest {
    @Test void parallelCompletion() {
        StepVerifier.withVirtualTime(() -> Mono.zip(
            Mono.delay(Duration.ofMillis(120)).thenReturn(7),
            Mono.delay(Duration.ofMillis(300)).thenReturn(2999)))
            .expectSubscription()
            .expectNoEvent(Duration.ofMillis(299))
            .thenAwait(Duration.ofMillis(1))
            .expectNext(Tuples.of(7,2999))
            .expectComplete()
            .verify(Duration.ofSeconds(5));
    }
    @Test void emptyIsNotValue() {
        StepVerifier.create(Mono.zip(Mono.just(1), Mono.<Integer>empty()))
            .expectComplete().verify(Duration.ofSeconds(5));
    }
    @Test void boundedDemand() {
        StepVerifier.create(Flux.range(1,5),0)
            .thenRequest(2).expectNext(1,2)
            .thenRequest(1).expectNext(3).thenCancel()
            .verify(Duration.ofSeconds(5));
    }
    @Test void contextPrecedence() {
        StepVerifier.create(Mono.deferContextual(c ->
                Mono.just(c.get("traceId").toString()))
            .contextWrite(c -> c.put("traceId","inner"))
            .contextWrite(c -> c.put("traceId","outer")))
            .expectNext("inner").expectComplete().verify(Duration.ofSeconds(5));
    }
}
~~~

要测试第4.3节真实 HTTP，在 flux-lab 按 MVC 主类同样方式建立 example.webflux.FluxApp，分别创建独立 app/stub 工程，避免组件扫描互相发现；将第4节相应配置、Controller 和 imports 放在 example.webflux 包下（ProductController 和 StubController 示例需补 package；各工程只保留自己的角色），stub 配置 port=18080，两个进程只连接 localhost。对外部 HTTP 请求使用 WebTestClient 或 curl，核对返回值和预期错误，再关闭测试进程。使用较小连接池与合成延迟，测 acquire/response/total timeout，模拟慢消费者及取消；需要观察真实连接、服务端工作和资源归还，不能以 StepVerifier 结果替代。

当前执行环境没有 Maven/Gradle 与 Spring/Reactor 依赖，因此未实际编译或运行本节及此前框架代码。已对框架 API、版本和行为进行源码/文档静态核验；JDK 独立实验是实际通过的运行验证。生产参数仍需在目标 JDK、服务器、驱动与负载上测量。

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

来源供核验，不替代正文。本文框架基线固定 Spring Boot 3.5.0 / Spring Framework 6.2.7 / Reactor 2024.0.6（Core 3.7.6、Netty 1.2.6）；其他 patch/major 或其他服务器/驱动实现须重新核对。官方参考文档未固定小版本的链接可能滚动，此处另列对应版本源文件核验具体实现。

- Boot 3.5.0：[依赖管理](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-dependencies/build.gradle)、[版本属性](https://github.com/spring-projects/spring-boot/blob/v3.5.0/gradle.properties)、[Reactor BOM 2024.0.6](https://github.com/reactor/reactor/blob/2024.0.6/build.gradle)、[WebApplicationType 推断逻辑](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/WebApplicationType.java)；[Boot 3.5 应用启动](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html)、[任务执行与调度](https://docs.spring.io/spring-boot/3.5/reference/features/task-execution-and-scheduling.html)。
- MVC v6.2.7：[DispatcherServlet 分派](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java)、[WebAsyncManager 异步分派](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-web/src/main/java/org/springframework/web/context/request/async/WebAsyncManager.java)、[DeferredResult 结果状态](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-web/src/main/java/org/springframework/web/context/request/async/DeferredResult.java)；[MVC 异步请求](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)、[Controller 校验](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html)。
- WebFlux v6.2.7：[DispatcherHandler](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webflux/src/main/java/org/springframework/web/reactive/DispatcherHandler.java)、[RequestMappingHandlerAdapter](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webflux/src/main/java/org/springframework/web/reactive/result/method/annotation/RequestMappingHandlerAdapter.java)、[HttpWebHandlerAdapter](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-web/src/main/java/org/springframework/web/server/adapter/HttpWebHandlerAdapter.java)、[WebClient 实现](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webflux/src/main/java/org/springframework/web/reactive/function/client/DefaultWebClient.java)、[BodyExtractors](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webflux/src/main/java/org/springframework/web/reactive/function/BodyExtractors.java)、[响应提交状态](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-web/src/main/java/org/springframework/http/server/reactive/AbstractServerHttpResponse.java)；[WebFlux 概览](https://docs.spring.io/spring-framework/reference/web/webflux/new-framework.html)、[6.2 WebFlux 配置](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/config.html)。
- [Reactive Streams JVM 1.0.4 规范](https://github.com/reactive-streams/reactive-streams-jvm/blob/v1.0.4/README.md)；Reactor Core 3.7.6：[Mono API 与 Javadoc](https://github.com/reactor/reactor-core/blob/v3.7.6/reactor-core/src/main/java/reactor/core/publisher/Mono.java)、[Flux API 与 Javadoc](https://github.com/reactor/reactor-core/blob/v3.7.6/reactor-core/src/main/java/reactor/core/publisher/Flux.java)、[Schedulers API 与 Javadoc](https://github.com/reactor/reactor-core/blob/v3.7.6/reactor-core/src/main/java/reactor/core/scheduler/Schedulers.java)、[Context API 与 Javadoc](https://github.com/reactor/reactor-core/blob/v3.7.6/reactor-core/src/main/java/reactor/util/context/Context.java)。
- Reactor Netty 1.2.6：[连接池配置](https://github.com/reactor/reactor-netty/blob/v1.2.6/reactor-netty-core/src/main/java/reactor/netty/resources/ConnectionProvider.java)、[HTTP client 超时语义](https://github.com/reactor/reactor-netty/blob/v1.2.6/reactor-netty-http/src/main/java/reactor/netty/http/client/HttpClient.java)。
- Codec 与内存：Boot 3.5.0 [HttpCodecsProperties](https://github.com/spring-projects/spring-boot/blob/v3.5.0/spring-boot-project/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/http/codec/HttpCodecsProperties.java)；Framework v6.2.7 [WebFluxConfigurationSupport](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-webflux/src/main/java/org/springframework/web/reactive/config/WebFluxConfigurationSupport.java)、[DataBufferUtils](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-core/src/main/java/org/springframework/core/io/buffer/DataBufferUtils.java)，以及 [Framework 6.2 DataBuffer 与 Codec](https://docs.spring.io/spring-framework/reference/6.2/core/databuffer-codec.html)。
- 响应式事务：Framework v6.2.7 [TransactionalOperatorImpl](https://github.com/spring-projects/spring-framework/blob/v6.2.7/spring-tx/src/main/java/org/springframework/transaction/reactive/TransactionalOperatorImpl.java)（使用 usingWhen 关闭、取消清理），[程序式事务和取消语义](https://docs.spring.io/spring-framework/reference/data-access/transaction/programmatic.html)。
- JDK 21 API： [Flow.Subscription](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Flow.Subscription.html)、[CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)、[Executors](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html)；[Inside Java：JEP 491，JDK 24 同步监视器 pinning 改进](https://inside.java/2024/11/15/jep491-target-jdk24/)。
