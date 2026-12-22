# 03. CompletableFuture、虚拟线程与响应式编程

## 学习目标、案例与版本

本章回答同一个问题：一个请求需要访问商品、库存与推荐服务，怎样组织等待、组合结果、限制资源，并在超时和故障后保持可解释行为？CompletableFuture表达有限异步步骤的依赖；虚拟线程让大量阻塞任务使用同步写法；响应式编程表达持续数据流与需求控制。它们可组合使用，但都不自动提供无限容量、事务或恰好一次。

Java示例以Java SE 21为基线；虚拟线程正式API要求JDK 21及以上。响应式协议按 Reactive Streams 1.0.4 与 JDK Flow 解释，Reactor 片段以 3.x 常见 API 为主（核对滚动文档 3.8.8/3.9.1，具体版本和默认配置须按项目依赖确认）。JDK 24/25 只用于说明 Pinning 版本边界。所有业务、时延和并发数字都是教学假设，不是用户经历或benchmark。

读完应能解释“谁执行代码、谁等待、队列在哪里、失败怎么传播、谁取消工作、谁限制下游”，并能给出替代方案及工程验证。

## 一、先分清异步、非阻塞、并发与流

异步（Asynchronous）表示调用者可以在结果未就绪时继续推进，稍后通过回调、Future或事件得到结果。非阻塞（Non-blocking）在本章I/O语境中表示等待数据时不长期占住执行线程；它不等于并发算法中的Lock-free。把阻塞JDBC放进线程池可以对调用者异步，但池中线程仍在阻塞。

并发是多个工作交叠，CPU并行才是同时执行计算。两个独立远端调用分别耗时100ms和150ms，顺序等待约250ms，并发后理想约150ms加调度开销；如果第二步依赖第一步结果，不能靠换模型消除依赖。并发会增加在途请求与下游压力，降低单请求延迟不等于提高系统吞吐。

有限聚合要关注完成条件；无限事件流还要关注生产速度、消费速度与存储边界。`CompletableFuture<T>`只表达一次完成状态与一个结果，T可以是列表，但它不提供逐元素需求协议。响应式Publisher则可表达零到多个元素及终止，能在消费端能力不足时通过请求数量协调生产。

先画逻辑依赖，再选执行模型。不能因为方法返回Future就假定它延迟启动，也不能因为返回Mono就假定一定换线程或一定不会阻塞。

### 1.1 从时序推导关键路径

教学假设：入口 t=0，商品 P 的 I/O 100ms、库存 S 的 I/O 150ms，推荐 R 依赖 P 且耗时 80ms，后处理忽略。线程和连接均有余量。

| 模型/依赖 | t=0 | t=100 | t=150 | t=180 | 结果 |
|---|---|---|---|---|---|
| 并发发起 P、S；R 依赖 P | 发 P、S | P 完成，发 R | S 完成 | R 完成 | 180ms |
| 顺序阻塞 P→S→R | 发 P | 发 S | S 未完成 | S 未完成 | 330ms |
| 单工作线程且均阻塞 | P 占住线程，S 排队 | P 完成 | S 或 R 未完 | 仍有工作 | 无法同时执行两个阻塞调用 |

关键路径（Critical Path）是最长必须完成路径 max(100+80,150)=180ms。增加线程不能消除 P→R 的依赖。如果推荐可选且截止 t=160，P/S 正常、R 降级，入口可在约 160ms 返回；仍应管理未结束 R。如果客户端 get 返回 CompletableFuture 前已阻塞 DNS/连接/读取，则调用点仍然阻塞，不因返回类型改变。

## 二、CompletableFuture：把控制流变成依赖图

### 2.1 创建、完成与执行位置

CompletableFuture同时是Future和CompletionStage：前者提供结果等待与状态，后者提供后续转换和组合。它可由异步工作完成，也可由调用者显式complete或completeExceptionally；多个完成者竞争时只会有一个成功设置结果，不能把后续再次complete当作覆盖。

supplyAsync返回值，runAsync无业务返回值；任务提交后即可运行，不是等join才启动。completedFuture适合已有结果，failedFuture适合把已知失败放入同一组合协议。

不带Async的后续操作可能由完成上游的线程执行，也可能在注册时由调用者执行；不要依赖它总在某个业务池。带Async通常把工作调度给Executor；默认异步方法一般使用公共ForkJoinPool，公共池并行度不足时有API规定的替代行为，子类也可改变部分默认执行策略。因此需要资源隔离时显式传Executor。

“传过一次Executor，后面所有Async都继承”是错误推断。每个异步边界要检查其重载与执行策略。短小纯转换可直接thenApply；昂贵CPU或阻塞调用需要明确执行预算，避免占住网络回调或公共池。

**状态和实际 API。** 将 Future 视为一次性完成槽（Completion State），不是线程对象。初始 INCOMPLETE，complete(v)、completeExceptionally(t)、cancel(...) 竞争进入相应终态。OpenJDK 21 实现使用结果槽与依赖栈，以原子操作竞争结果；正常结果为 null 也合法，内部区分 null 与未完成。API 不暴露依赖栈顺序。以下不使用特殊的 obtrudeValue/obtrudeException 强制修改观察结果（异常管理 API，不应作为业务重试）。

| 初始/操作 | 返回或状态 | 后续 |
|---|---|---|
| new CompletableFuture() | isDone=false | 可注册依赖 |
| f.complete(7) | true，正常完成 | f.join()=7 |
| f.complete(9) | false | f.join() 仍 7 |
| f.completeExceptionally(e) | false | 不能覆盖已有 7 |
| g.completeExceptionally(e)（初始未完成） | true | isCompletedExceptionally=true |
| h.cancel(true)（初始未完成） | 取消 | h.join() 抛 CancellationException；依赖通常异常完成 |

JDK 19+ Future.state()、resultNow()、exceptionNow() 可在已知合适状态时非等待读取；resultNow 对未完成、失败或取消抛 IllegalStateException。isDone 包含正常、失败和取消，不能认定成功。getNow(default) 仅未完成时返回 default，失败/取消仍抛异常。

**线程执行推演**：f 尚未完成，T1 注册 thenApply(x->transform(x))；T2 调用 f.complete(7)，OpenJDK 常在 T2 推进非 Async 转换；若 f 注册前已完成，注册线程可能直接跑 transform。反例：T2 是网络事件循环，transform 阻塞 JDBC 200ms，事件循环被占 200ms。thenApplyAsync(transform,jdbcExecutor) 将其安排到指定域，但仍是阻塞工作。若执行器是 CallerRunsPolicy 或 Runnable::run，Async 也未必换线程；由 Executor 的执行策略决定，不承诺新线程。CompletionStage 只描述依赖，完整 CompletableFuture 暴露可写完成方法；可评估 minimalCompletionStage() 限制调用者操作；copy() 提供独立完成槽，但不隔离底层业务副作用。

### 2.2 thenApply、thenCompose和thenCombine为什么不同

thenApply是T→U：把已有结果同步转换为另一个值。thenCompose是T→`CompletionStage<U>`：前一步结果决定下一次异步工作，并把嵌套阶段展开。若用thenApply调用返回Future的方法，会得到`Future<Future<U>>`，外层完成时内层不一定完成。

下面为业务类型片段，client 方法必须由应用提供（除标明实测的三个完整 Java 程序，本章教学片段均未独立运行）：

~~~java
CompletableFuture<Product> product = productClient.get(id);
CompletableFuture<Stock> stock = inventoryClient.get(id);

CompletableFuture<ProductView> view =
    product.thenCombine(stock, ProductView::new);

CompletableFuture<Recommendation> recommendation =
    product.thenCompose(p -> recommendationClient.get(p.categoryId()));
~~~

商品与库存先分别发起，因此可并发；thenCombine只在两者正常完成后使用结果，不负责“替你启动两个调用”。推荐依赖商品分类，所以用thenCompose。若get本身在返回Future之前就阻塞，这段表面异步代码仍会先卡在调用点，需要先核实客户端契约。

thenAccept消费结果而不产生业务返回值，thenRun只关心正常完成、不读取上游结果。这些操作的名称说明依赖形状，不是线程数或并行度承诺。

**把类型与状态同时画出来**。设 src、next 均未完成：

~~~java
CompletableFuture<Integer> src = new CompletableFuture<>();
CompletableFuture<Integer> next = new CompletableFuture<>();
CompletableFuture<CompletableFuture<Integer>> nested = src.thenApply(x -> next);
CompletableFuture<Integer> flat = src.thenCompose(x -> next);
src.complete(3);
// nested 已完成，nested.join() 是 next；flat 仍未完成
next.complete(9);
// nested.join().join()=9，flat.join()=9，src.join()=3
~~~

| 时序 | src | next | nested | flat |
|---|---|---|---|---|
| 初始化 | pending | pending | pending | pending |
| src.complete(3) | 3 | pending | 正常完成(next句柄) | pending |
| next.complete(9) | 3 | 9 | 正常完成(next句柄) | 9 |

若 src 失败，映射函数不会正常运行；nested、flat 异常完成。若 src 正常但 next 失败，则 nested 外层仍正常完成，只有取内层结果才遇异常；flat 直接失败。因此错误的嵌套可能在外层 allOf 后误判全部成功。thenCombine 两个输入都正常完成才执行 BiFunction；不依赖两者都失败时的异常选择顺序。

补充 API 形状例：f 已正常完成值 7，f.thenAccept(n->sink.accept(n)) 接收 7，返回 `CompletableFuture<Void>`；thenRun(action) 不使用 7，只在正常完成后运行 action；f 失败时两者均跳过正常后续动作。supplyAsync(()->7,ex) 的结果为 Integer，runAsync(action,ex) 的正常结果为 null（Void）。它们不互相等价，也不自动改变上游的结果。若要在失败时也做清理观察，使用能接收失败信号的 whenComplete 并明确清理失败策略。

### 2.3 allOf、anyOf与结果收集

allOf返回`CompletableFuture<Void>`，表达全部阶段完成，不直接返回结果列表。正常完成后可读取各输入结果，此时join通常不会再等待；任一失败会使聚合异常完成，但不能把allOf当成自动取消其他任务或保证立即失败的工具。

anyOf返回最先完成阶段的结果，可能是失败；“先完成”不等于“第一个成功”。若需要两个供应商竞速取首个有效结果，应显式区分失败与成功，并在所有候选失败时结束，避免等一个永远不存在的成功。赢家出现后也要处理输家的资源与副作用，不能只丢掉引用。

循环提交十万个Future后再allOf，即使线程池线程数有限，Future、任务和队列也可能占大量内存。应该按批次、信号量或有界接纳限制在途工作；allOf只是组合器，不是流量控制器。

**确定性竞速**：A/B 初始未完成，同时构造 all=allOf(A,B) 和 any=anyOf(A,B)。A.completeExceptionally(E) 后 any 失败 E，all 仍 pending（OpenJDK 21 实验验证），B 未取消。B.complete(7) 后 all 才失败 E，B 仍可读取 7。若 A 先正常完成 2，则 any=2，即使 B 后来失败，any 不变。空输入 allOf() 已正常完成 null，anyOf() 则未完成；空候选集必须显式处理。正常 allOf 完成后可用输入列表 stream().map(CompletableFuture::join) 取结果，顺序取决于输入列表而非完成顺序。

若目标是首个成功，为每个输入注册 whenComplete：正常则 result.complete(value)；失败则记录原因并将剩余失败候选计数减一（初始=N），降到 0 时 result.completeExceptionally(...)；空候选直接失败。成功和最后失败由同一完成槽竞争；取消输家要另外持有实际任务/客户端句柄。该算法不假定任一个失败或成功就意味着所有源已停止。applyToEither 是二元正常完成依赖，不能把它或 anyOf 当首成功监督器；异常组合规则需按 CompletionStage 契约处理。

### 2.4 get、join与同池等待陷阱

get可以响应中断，失败通常以ExecutionException包装；join通常用CompletionException表达失败，不提供同样的受检中断接口。两者遇到取消还需按CancellationException处理。保留cause和业务上下文，避免把包装异常误判为唯一错误类别。

在请求线程最外层等待结果可以是明确选择，但不要在事件循环里join。固定池内父任务提交子任务到同池又阻塞join/get，可能所有线程都在等队列中没有执行机会的子任务。改用依赖组合、不同资源域或同步的每任务虚拟线程模型，不能只无限扩大池。

| 操作 | 正常 | 未完成 | 失败 E | 取消 |
|---|---|---|---|---|
| get() | 返回值 | 可中断等待 | ExecutionException，cause=E（按包装规则） | CancellationException |
| get(10,MILLISECONDS) | 返回值 | 到时 TimeoutException，不改变源 | ExecutionException | CancellationException |
| join() | 返回值 | 等待，不提供受检 InterruptedException | CompletionException | CancellationException |
| getNow(-1) | 返回值 | -1，不等待 | CompletionException | CancellationException |

**同池饥饿 Scenario**：固定线程池 2，P1/P2 各占一个线程，分别 submit C1/C2 到同池，随后 join 对应子任务。P1/P2 等待，C1/C2 在队列，两条线程都无机会执行它们。不是 monitor 的循环锁死；改为父阶段 thenCompose 子阶段，让父任务返回阶段句柄而非阻塞等结果。若改为 3 线程，两个子任务可能被第三条依次推进，但再次增加父并发仍会重现，根治是取消同资源池的持有-等待依赖。线程池与饥饿的基础实验见 [上一章](02-线程、线程池、锁、CAS与并发容器.md)。

## 三、异常、降级与重试：放在哪一层改变业务含义

### 3.1 三个异常操作符的职责

exceptionally在异常时返回替代值，正常时保留原值；handle同时接收结果与异常，可把二者转换成新值；whenComplete用于观察成功或失败，通常保留原结果，但回调自己抛异常会影响返回阶段，不能假定它绝不改变完成状态。

如果库存查询失败，返回0可能把“未知”伪装成“售罄”；对可选推荐服务失败返回空推荐则可能符合契约。降级（Fallback）必须是业务允许的结果，最好显式表达来源或降级状态，而不是把所有异常吞成默认对象。

对单个可选分支做降级后再合并，与对最终聚合统一降级不同。前者可以保留正常商品和库存；后者可能掩盖必需商品失败。应在能理解失败后果的层处理，底层保留真实原因，上层转换为稳定错误契约。

以 f 正常返回 10、异常 E 为输入，观察新返回阶段，而非只看原 f：

| 操作 | f=10 | f 失败 E |
|---|---|---|
| thenApply(x->x+1) | 11 | 异常；函数不执行 |
| exceptionally(e->-1) | 10 | -1（成功状态） |
| handle((v,e)->e==null?v*2:-1) | 20 | -1（成功状态） |
| whenComplete((v,e)->log(...)) | 10 | 同一失败语义 |
| whenComplete 回调自己抛 X | X 为新阶段异常 | 原 E 优先 |

whenComplete 返回新阶段，原完成槽不被回调改变。不要写 f.exceptionally(...); return f; 然后假定消费者收到替代值：应返回新阶段。handle 正常完成的 null 必须以 e==null 区分，不能以 v==null 判定失败。若 recovery 本身需要异步请求，Java 12+ exceptionallyCompose 可用返回 CompletionStage 的恢复函数，不能误写 exceptionally(e->future) 与所需 T 类型冲突。

### 3.2 Deadline与Timeout不是同一层概念

Timeout是某次等待或操作的时长限制；Deadline是整个请求不应超过的截止点。入口预算500ms，已排队200ms后，下游不能仍各拿全新的500ms。剩余预算应覆盖连接、读取、重试和结果组装。

本地剩余时间宜用单调时钟System.nanoTime计算；不要把一个进程的nanoTime数值原封不动发给另一个进程比较。跨服务传播要采用约定的剩余预算或时间语义，并处理传输与时钟误差。预算传播需要客户端与服务都参与，Future链条不会自动完成。

orTimeout会在期限到来且未完成时使该CompletableFuture异常完成；completeOnTimeout给默认完成值。它们返回并修改同一个Future，若该对象被多个消费者共享，会影响所有观察者。需要独立消费者预算时，可评估copy等独立阶段，并明确该副本超时仍不停止原工作。

设入口 t=0、deadline=500ms。排队 120ms，连接建立耗时 80ms，当前 t=200；剩余只有 300ms。库存首次读取上限 150ms，到 t=350 超时，再退避 50ms 到 t=400，剩余 100ms；第二次读取不能拿新的 150ms，需把剩余 100ms 分配给它及必要组装。若两次尝试各自用 500ms，一个请求可能拖过 1s。计算本地剩余时间使用 elapsed=System.nanoTime()-started（同一进程 monotonic 时间差），而非 wall clock。

独立观察者 f 是共享商品查询。A 需要 100ms，B 允许 500ms：A 不能对 f.orTimeout(100,...) 后让 B 继续期待 f 正常完成，因为同一个 f 将被异常完成。A 可用 f.copy().orTimeout(100,...)，之后 B 仍观察原 f；但独立超时不取消原请求。completeOnTimeout(-1,...) 让该阶段以正常值 -1 完成，后续 exceptionally 不会执行，所以必须提前说明 -1 是业务可用降级而非正常库存。

### 3.3 超时完成不等于停止执行

get(timeout)限制等待者等待；orTimeout限制Future完成状态。它们都不能保证底层线程、套接字或服务器停止。CompletableFuture.cancel(true)也不承诺中断正在工作的线程，它主要改变完成状态；取消依赖阶段不自动给所有源头建立一套端到端取消树。

资源控制要连接实际客户端的取消句柄、连接/读取超时、任务Future和远端协议。尽力取消仍可能有竞态：付款已提交但响应丢失，取消本地等待不会回滚。重试必须使用业务幂等键、结果查询或对账恢复，不能凭TimeoutException认定“未执行”。

原例view.orTimeout(500ms)适合表达聚合结果的期限，但仍需客户端级超时和剩余预算。不能在文档里只加一行orTimeout就宣称Deadline、Cancellation和资源释放已完整实现。

**状态与实际线程分离**：工作线程已进入 gate.await()；f.get(0,NANOSECONDS) 立即超时，f 未完成；对 f.copy() 调 orTimeout(1,MILLISECONDS) 后副本失败，f 与底层线程仍等待；随后 f.cancel(true) 返回 true、f.isCancelled=true，但 CompletableFuture 的 mayInterruptIfRunning 参数不负责中断计算，底层线程仍阻塞。释放 gate 后任务返回 42，f 不能恢复正常状态，晚到结果被丢弃。与 ExecutorService.submit 返回的 Future 不同，后者 cancel(true) 通常尝试中断运行任务；中断仍需代码/驱动协作。下面两个实验分别验证依赖、完成状态与等待者行为，未模拟真实网络。

### 3.4 重试需要预算与副作用边界

重试要限定可恢复错误、最大次数、总预算及退避抖动；权限错误、参数错误不应盲目重试。多个分支各重试再上层整体重试会放大流量，应计算最坏尝试数，并只重试所需部分。

例如两个必需分支中商品成功、库存暂时失败，重新请求整个聚合会重复商品读取；若其中有写操作，风险更高。先确认业务能否复用已成功结果及数据新鲜度，再选择重试层。重试属于架构与业务语义，不是任意exceptionally里再调一次自身。

重试定量例：P、S、R 各最多 2 次尝试，单层 fan-out 每入口最多 6 次；若外层整体再重试 1 次，最坏 12 次。若 R 可选且剩余 50ms，退避本身需 80ms，则不再尝试。库存 GET 读取通常可重复但会增加压力；库存扣减 POST 超时可能已执行，必须业务幂等键与权威状态查询。不能把不同异常都转换成重试，或为任何错误无上限递归重建 CompletableFuture。

## 四、完整CompletableFuture实验：验证形状与异常，而非靠sleep猜并行

下面是可保存为FutureCompositionDemo.java的完整JDK 21类。使用手工完成Future，确定性验证嵌套展开、独立合并和可选失败降级。命令为 `java FutureCompositionDemo.java`（JDK 21 源码启动器），也可用 javac 编译后执行。

~~~java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.atomic.AtomicInteger;

public class FutureCompositionDemo {
    record Product(String id, String category) {}
    record View(Product product, int stock, String recommendation) {}

    public static void main(String[] args) {
        CompletableFuture<Product> product = new CompletableFuture<>();
        CompletableFuture<Integer> stock = new CompletableFuture<>();
        CompletableFuture<String> recommendation = new CompletableFuture<>();
        AtomicInteger invoked = new AtomicInteger();

        CompletableFuture<String> optional = product.thenCompose(p -> {
            invoked.incrementAndGet();
            return recommendation;
        }).exceptionally(error -> "unavailable");

        CompletableFuture<View> view = product
            .thenCombine(stock, (p, count) -> new View(p, count, "pending"))
            .thenCombine(optional,
                (v, rec) -> new View(v.product(), v.stock(), rec));

        stock.complete(7);
        if (view.isDone() || invoked.get() != 0) {
            throw new AssertionError("dependency violated");
        }
        product.complete(new Product("p1", "books"));
        if (view.isDone() || invoked.get() != 1) {
            throw new AssertionError("inner stage not awaited");
        }
        recommendation.completeExceptionally(new IllegalStateException("demo"));
        View result = view.join();
        if (result.stock() != 7 || !result.recommendation().equals("unavailable")) {
            throw new AssertionError(result);
        }
        System.out.println(result);
    }
}
~~~

stock先完成不能让view完成，因为商品未到；商品完成触发一次推荐阶段创建，但推荐尚未完成，最终结果仍未完成；推荐失败被该可选分支转换成unavailable，库存7保留。它没有掩盖必需商品或库存失败。

本实验不创建线程，所以能检验依赖语义，却不能测并行速度、线程池饱和或网络取消。不要把输出的确定性理解成所有业务回调线程都确定。生产还需故障注入、有限Executor及真实客户端取消测试。

### 4.1 完成状态、异常与取消实验

实际环境 OpenJDK 21.0.13.1。本章原 FutureCompositionDemo 已实际执行成功，输出：

~~~text
View[product=Product[id=p1, category=books], stock=7, recommendation=unavailable]
~~~

另保存为 FutureStateLab.java，执行 java FutureStateLab.java。通过锁存器明确工作线程进入等待并由 finally 释放，而非靠 sleep 猜任务进度。关于已完成 Future 的非 Async 回调线程断言只验证当前 OpenJDK 实现，不将它作为跨实现线程约定。

~~~java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class FutureStateLab {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static Throwable failure(CompletableFuture<?> f) {
        try { f.join(); throw new AssertionError("expected failure"); }
        catch (CompletionException e) { return e.getCause(); }
    }
    static void waitFor(CountDownLatch latch) {
        try {
            if (!latch.await(5, TimeUnit.SECONDS)) throw new AssertionError("gate timeout");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> source = new CompletableFuture<>();
        CompletableFuture<Integer> inner = new CompletableFuture<>();
        var nested = source.thenApply(x -> inner);
        var flat = source.thenCompose(x -> inner);
        check(source.complete(3) && !source.complete(8));
        check(nested.isDone() && nested.join() == inner && !flat.isDone());
        inner.complete(9);
        check(flat.join() == 9 && source.join() == 3);

        var a = new CompletableFuture<Integer>();
        var b = new CompletableFuture<Integer>();
        var all = CompletableFuture.allOf(a, b);
        var any = CompletableFuture.anyOf(a, b);
        var boom = new IllegalStateException("A");
        a.completeExceptionally(boom);
        check(failure(any) == boom && !all.isDone() && !b.isCancelled());
        b.complete(7);
        check(failure(all) == boom && b.join() == 7);

        var bad = CompletableFuture.<Integer>failedFuture(boom);
        var observed = bad.whenComplete((v,e) -> { throw new IllegalArgumentException("observer"); });
        check(failure(observed) == boom);
        check(bad.exceptionally(e -> 0).join() == 0);
        check(bad.handle((v,e) -> e == null ? v : -1).join() == -1);
        check(failure(CompletableFuture.completedFuture(2)
                .whenComplete((v,e)->{throw new IllegalArgumentException("observer");}))
                instanceof IllegalArgumentException);

        try (var pool = Executors.newSingleThreadExecutor(r -> new Thread(r,"demo-pool"))) {
            var gate = new CountDownLatch(1);
            var entered = new CountDownLatch(1);
            var finished = new AtomicBoolean();
            var interrupted = new AtomicBoolean();
            var running = CompletableFuture.supplyAsync(() -> {
                entered.countDown();
                try { gate.await(); }
                catch (InterruptedException e) { interrupted.set(true); Thread.currentThread().interrupt(); }
                finished.set(true);
                return 42;
            }, pool);
            try {
                waitFor(entered);
                try { running.get(0, TimeUnit.NANOSECONDS); throw new AssertionError(); }
                catch (TimeoutException expected) {}
                check(!running.isDone());
                var independent = running.copy();
                check(independent.orTimeout(1, TimeUnit.MILLISECONDS)==independent);
                try { independent.get(5, TimeUnit.SECONDS); throw new AssertionError(); }
                catch (ExecutionException e) { check(e.getCause() instanceof TimeoutException); }
                check(!running.isDone() && !finished.get());
                check(running.cancel(true) && running.isCancelled());
                check(!interrupted.get() && !finished.get());
            } finally { gate.countDown(); }
            check(pool.submit(() -> Thread.currentThread().getName()).get(5, TimeUnit.SECONDS)
                    .equals("demo-pool"));
            check(finished.get() && !interrupted.get());
            var caller = Thread.currentThread().getName();
            check(CompletableFuture.completedFuture(1).thenApply(x -> Thread.currentThread().getName())
                    .join().equals(caller)); // OpenJDK 21 observed, not universal contract
            check(CompletableFuture.completedFuture(1).thenApplyAsync(x -> Thread.currentThread().getName(), pool)
                    .join().equals("demo-pool"));
        }
        System.out.println("composition, aggregation, failure, timeout, cancellation, execution: PASS");
    }
}
~~~

实际输出（退出码 0）：

~~~text
composition, aggregation, failure, timeout, cancellation, execution: PASS
~~~

未测试真实网络取消、公共池拥塞或性能。测试证实本地结果槽和底层工作分离，不代表生产超时后资源回收已经得到验证。

## 五、虚拟线程：同步控制流中的廉价等待

### 5.1 载体、挂载与吞吐

平台线程通常绑定OS线程；虚拟线程由运行时调度到载体线程（Carrier Thread）上执行。兼容阻塞I/O等待时，虚拟线程可挂起并释放载体去执行其他任务；恢复后未必是同一个载体。虚拟线程仍是Thread，局部变量、异常栈和大部分同步代码模型保持熟悉。

价值来自大量等待任务不必一对一长期占OS线程，不是让单次I/O响应更快。计算10ms再等90ms的任务可能受益；纯计算工作仍受CPU预算制约。虚拟线程也消耗栈与任务状态内存，并非免费或无限。

通常每任务一个虚拟线程，不为了复用而建固定虚拟线程池。限制的是稀缺依赖、在途请求和内存，可用Semaphore、连接池与入口接纳控制。只把阻塞线程池换虚拟线程执行器而取消所有上限，会让数据库面对更猛烈并发。

**对象关系与 API**：Thread.ofVirtual().name("order").start(runnable) 创建并启动虚拟线程；Thread.ofVirtual().unstarted(runnable) 仅创建、需 start；Executors.newVirtualThreadPerTaskExecutor() 每提交一个任务创建一个虚拟线程，不复用固定工作线程。Thread.currentThread().isVirtual() 返回是否虚拟线程；不能用 Thread.getName 推断载体。虚拟线程是 daemon，单独启动后台工作后主 JVM 可能退出，应通过 Future.get、join 或明确的应用生命周期等待。

~~~text
task / virtual Thread (Java stack, local variables, state)
          │ mount
          ▼
carrier platform Thread ──→ OS schedules it on CPU
          │
          └─ compatible blocking wait → virtual thread unmounts
                                          carrier executes other work
          I/O ready → virtual thread runnable → scheduler remounts
~~~

假设只有 2 条可用载体（教学模型，非 JDK 保证的固定数量），V1、V2 执行到阻塞 I/O 后卸载，V3、V4 可以在原载体上继续执行。V1 等到 I/O ready 后可能在任意可用载体恢复，Thread.currentThread() 仍是 V1；不等于 OS 有 4 条可同时执行 Java 代码的线程。若 4 个任务全是持续 CPU 计算，在 2 个可用计算核心上仍受计算预算约束。虚拟线程的调度和 OS 调度属于不同层，实际载体数、调度策略由目标实现决定。

### 5.2 同一商品聚合如何表达

以下是JDK 21方法片段，需导入java.util.concurrent.Future和TimeUnit，Product、Stock、ProductView及两个阻塞客户端是待提供业务类型。io是应用生命周期管理的newVirtualThreadPerTaskExecutor返回的ExecutorService，不在每次请求里关闭共享执行器。

~~~java
ProductView load(String id, long budgetNanos) throws Exception {
    long started = System.nanoTime();
    Future<Product> product = io.submit(() -> productClient.getBlocking(id));
    Future<Stock> stock;
    try {
        stock = io.submit(() -> inventoryClient.getBlocking(id));
    } catch (RuntimeException rejected) {
        product.cancel(true);
        throw rejected;
    }
    try {
        long left = budgetNanos - (System.nanoTime() - started);
        Product p = product.get(Math.max(0L, left), TimeUnit.NANOSECONDS);
        left = budgetNanos - (System.nanoTime() - started);
        Stock s = stock.get(Math.max(0L, left), TimeUnit.NANOSECONDS);
        return new ProductView(p, s);
    } finally {
        product.cancel(true);
        stock.cancel(true);
    }
}
~~~

两个任务先提交，随后依次get不等于远程调用顺序执行。第二次等待使用剩余预算，避免两个get各耗完整预算。finally向未完成任务发协作中断；已完成Future的cancel不会回滚结果。

这不是完整生产接口：还需验证预算为正、在提交前做接纳控制、为客户端设置超时、对ExecutionException映射、对中断传播，以及处理业务鉴权。按这个等待顺序，如果库存先失败而商品一直慢，可能直到商品结束或超时才观察到库存失败；若要求立即发现任一失败，需要完成顺序协调或其他明确协议。

不要用try-with-resources在每次聚合方法内新建执行器后，假定方法Future等待超时就立刻返回。ExecutorService.close会等待任务终止，可能继续阻塞；失控任务仍需取消与客户端边界。本片段选择应用共享生命周期，就是为了把执行器关闭与请求期限分开。

**等待顺序与观测**：设 P 150ms 成功，S 20ms 失败，预算 100ms。两者同时 submit，示例先 product.get(100ms)，所以在 t=100 首先遇到 P 的 TimeoutException；S 已失败但未被优先观察。若业务要求在 t=20 立即观察最先失败，可以让任一任务完成后由 ExecutorCompletionService.take/poll 按完成顺序收取带类型的结果，剩余任务 cancel；或在明确依赖图中使用失败监督。Java 21 的 StructuredTaskScope 属于 preview API，不是此基线的稳定 API；不同 JDK 版本预览接口有变化，不把它当无条件可部署解法。

执行器 close 示意：A 未结束且忽略中断；父线程 get(50ms) 超时，然后在 try-with-resources 隐式 close。close 会发起有序 shutdown 并等待终止，因此父线程可能远远超过 50ms。应把共享执行器生命周期与请求 deadline 分离。独立任务 retained Future 可在 finally 尝试取消；关闭服务时 shutdown 之后 awaitTermination 限时，再 shutdownNow 并检查任务是否退出。

### 5.3 Semaphore限制依赖，但也要限制等待者

假设供应商最多允许本服务100个并发调用，可先按剩余预算tryAcquire，成功后在finally release，获取失败则明确拒绝或降级。连接池限制连接并发，但不一定限制等待借连接的请求数；入口需要另外控制内存与排队时间。

许可证应覆盖真正占用下游的时段。若请求线程超时就释放许可证，而后台网络请求仍在运行，100许可可能对应超过100个真实远端调用；释放时机要和实际操作终止协议匹配。过载控制的计数对象必须说清，不能只在图上画Semaphore。

**具体许可表**：资源允许 2 个并发。V1/V2 成功 acquire 后正在 I/O，availablePermits=0；V3 调 acquire 阻塞，V4 调 tryAcquire(0, MILLISECONDS) 返回 false，不能释放未获取的许可。若 V3 被 cancel(true)，其阻塞 acquire 抛 InterruptedException，许可仍为 0。V2 实际结束才 release，available=1；若 V1 尚未结束，等 V3 已退出后新的 V5 可以占这个许可。V1/V5 各结束归还后恢复 2。反例：把 acquire 放在 try 内但无条件 finally release，V3 没有拿到许可却 release，虚增为 3。正确形式：

~~~java
boolean acquired = semaphore.tryAcquire(left, TimeUnit.NANOSECONDS);
if (!acquired) throw new RejectedExecutionException("dependency saturated");
try {
    return client.callBlocking();
} finally {
    semaphore.release();
}
~~~

该片段假定 left 为非负剩余预算且 callBlocking 在返回/抛出时资源占用真的结束；若后台 I/O 脱离调用仍在执行，需要资源自己的生命周期。限制 V1/V2 的 2 个有效操作并不限制 V3...V100000 的等待者，入口还需要有界接纳和等待期限。

### 5.4 Pinning与版本边界

Pinning指虚拟线程不能在相关阻塞期间从载体卸载。JDK 21的synchronized内长阻塞及native/外部函数相关路径需要注意；频繁长时间固定会减少可用载体，而非使程序本身必然错误。

JDK 24 起监视器相关固定行为改善（JEP 491），JDK 24/25 官方指南不再将 synchronized 本身列为固定原因，仍说明 native 或外部函数相关情形。因此不能把“虚拟线程必须全部改ReentrantLock”当跨版本规则。先用目标JDK的JFR事件与实际调用栈确认，再调整热点同步边界。

即使没有Pinning，长时间持锁I/O仍会串行化等待该锁的其他任务，这是锁竞争问题，不能靠卸载载体解决。版本升级不替代合理临界区设计。

Scenario：V1/V2 各拿不同 monitor 锁，在 JDK 21 的 synchronized 块中执行长时间阻塞操作，可能都固定载体；若此时可用载体不足，V3 已 ready 也可能需等待。在 JDK 24+ 同样 monitor 相关阻塞通常能卸载载体，但如果 V3 正要拿 V1 持有的同一锁，仍必须等 V1 解锁，互斥本身未消失。native/FFM 路径仍需按目标版本诊断。若看到 JFR jdk.VirtualThreadPinned，结合栈定位；不能通过一次性能曲线证明 pinning。JDK 21 可使用 jcmd PID Thread.dump_to_file -format=json threads.json 查看虚拟线程 dump（命令未在本轮服务环境执行）；调优详见 [GC 与 JVM 性能专章](05-GC算法、内存泄漏、性能分析与JVM调优.md)。

### 5.5 上下文、事务和观测

ThreadLocal在虚拟线程中仍可用，但每任务初始化巨大缓存会复制很多对象；过去给少量池线程缓存连接或大对象的做法需要重审。请求身份应显式传递或使用框架支持的上下文，不依赖载体线程身份。

事务绑定当前执行上下文时，另起子线程不会自动加入父线程事务。跨任务共享JDBC Connection或EntityManager通常违反其使用约束；按目标驱动/框架契约设计，不以“虚拟线程也是Thread”推导所有上下文自动传播。

观测仍看每依赖等待、连接池、在途与完成率，而非只看线程数量。线程dump要用能展示虚拟线程的目标JDK工具，JFR用于检查固定及阻塞；迁移前后在同样负载、超时和失败条件下比较吞吐、p99和内存。

**上下文推演**：父线程把 `ThreadLocal<String>` tenant 设为 tenant-A，随后 io.submit 创建一个虚拟线程。普通 ThreadLocal 在新线程没有父值（未初始化时 null）；虚拟线程即使换 carrier 后仍自己的 ThreadLocal，不会变为 carrier 的值。InheritableThreadLocal 具有创建时继承行为，但不代表线程绑定事务、连接或授权对象可跨线程安全共享，且继承可配置禁用。若有 10 万虚拟线程各分配 100 KiB 缓存，理论仅缓存约 9.5 GiB，不能照搬每 worker 缓存；这个数值为容量推演，非实测。更可靠的是不可变参数传入任务以及框架认可的上下文传播，明确父/子任务的生命周期。

## 六、Reactive Streams：背压是一套需求协议

### 6.1 四个角色与信号顺序

Publisher产生数据，Subscriber接收，Subscription连接二者并提供request(n)与cancel，Processor同时扮演订阅者和发布者以处理流水线。JDK 9起Flow提供对应语义接口，但类型与第三方Reactive Streams接口不是同一个Java类型，互通通常需适配。

订阅者先收到onSubscribe，再在需求许可内接收onNext，最后收到onComplete或onError之一；终止后不再正常发送元素。同一订阅信号必须序列化，序列化不要求始终同一个线程。订阅者若还访问链外共享可变状态，仍需正确同步。

request(n)表达增量需求，不是要求立即发送n个，也不是每秒n个。没有未消费需求，发布者不能继续无限推送onNext；Long.MAX_VALUE通常表示无界需求。取消要求停止后续工作并清理资源，但与已经在途信号可能竞态，不等于回滚已消费的数据。

**协议状态机**（Java Flow / Reactive Streams 核心语义）：

~~~text
subscribe(s) → onSubscribe(subscription)
               request(n>0) → demand += n (饱和计数)
               onNext(x)     → demand -= 1 (有限需求)
               onComplete() / onError(e) → TERMINATED
               cancel() → eventually stop (无终止回调保证)
~~~

终止信号不消耗需求，也不必先 request 才能发送；onNext 不可超过已请求数量。request(0) 或 request(-1) 应发 onError(IllegalArgumentException)（未取消的 Subscription），不是表示暂停；暂停应停止追加请求。请求为累加而非设定：先 request(2)，接收 A 后剩余 1；再 request(3) 后需求 4，最多再接收 B/C/D/E；源若只有 B，B 后可完成，未使用需求无需补齐。cancel 后可能收到已经在途的信号；不能假定必有 onComplete。在同步 Publisher 中 request 可能同步调用 onNext；Subscriber 必须意识到调用栈与状态更新顺序，避免无界递归和未初始化状态。Flow 是 Java SE 9+，Reactive Streams 1.0.4 是独立接口规范，二者语义接近而 Java 类型不同。

### 6.2 背压怎样保护资源，又保护不了什么

消费者每批处理完成再请求下一批，可以限制生产者越过异步边界的速度。若源头可控，如按需数据库游标或文件读取，需求可以减少读取；若源是不可暂停外部事件，必须选择有限缓冲、丢弃、合并最新值、拒绝或持久化转存，并说明丢失与延迟语义。

协议不是自动内存上限。操作符可能预取（Prefetch，提前申请若干元素）、缓存、并发映射或聚合全部结果；collectList面对无界流会永不正常收尾并积累内存。flatMap并发数、内层预取、重试和每元素字节都要预算。

request(10)只限制元素数，10个10 MB对象与10个100 B对象的内存差异很大。TCP流控也不等于业务背压：网络能少发字节，不保证上游业务不先在内存生成百万对象。跨系统是否传播需求取决于协议与实现，不能凭一个Publisher接口就推导端到端受控。

**缓冲与需求是两组状态，不混淆。** 假定 JDK SubmissionPublisher 有一个 Subscriber，buffer capacity=2（此例构造值确实为 2），使用直接执行器且通过 offer(item,onDrop) 非阻塞提交，onDrop 返回 false：

| 操作 | 未满足需求 | 缓冲 | 收到的值 |
|---|---:|---|---|
| subscribe，无 request | 0 | [] | [] |
| offer(1)、offer(2) | 0 | [1,2] | [] |
| offer(3) | 0 | [1,2] | []；3 丢弃，返回负数 |
| request(1) | 0 | [2] | [1] |
| offer(4) | 0 | [2,4] | [1] |
| request(2) | 0 | [] | [1,2,4] |
| close() | 0 | [] | onComplete |

换成 submit(3) 时，若缓冲满且无需求，提交者等待缓冲可用；若调用者也是唯一能发 request 的线程，会卡住，因此实验不调用该危险组合。这里有明确的丢弃策略，不代表所有业务都可丢（付款事件应持久化或拒绝，不应静默丢）。SubmissionPublisher 每订阅者有独立缓冲，若 100 个订阅者各缓冲 256 个 64 KiB 的独立 payload，最坏示意约 1.6 GiB 数据量（引用共享、对象内存和其他环境成本另计），不能根据某个 Subscriber 的 request 断言整个系统缓存很小。

区分背压、限并发与限速：request(10) 允许最多新增 10 个 onNext，不是 10/s；flatMap concurrency=4 限制同时订阅的内部序列数，不是 4/s；令牌桶等限速手段才按时间控制速率。若不可停事件源持续 1000/s、消费 600/s，容量 2000 的缓冲在稳态差值 400/s 下约 5s 满；此后必须持久化、拒绝、丢弃或合并。无界缓冲只是推迟 OOM。

### 6.3 Hot、Cold与重复订阅

Cold（冷源）通常为每次订阅建立独立产生过程；例如一个延迟执行的HTTP调用每次订阅都可能重新发请求。Hot（热源）可能独立于订阅者持续产生数据，不同订阅者看到不同时间段。具体行为由创建、共享和重放操作符决定，不能只看Mono/Flux类型判断。

两个地方各subscribe一次可能触发两次数据库写；retry也可能通过重新订阅重复源操作。share/cache/replay会改变共享、重放与生命周期，又可能带来过期、敏感数据跨用户共享和内存成本，不能把缓存操作符当通用去重或幂等机制。

**冷热源 Scenario**。设 counter 初始 0：Mono.fromSupplier(counter::incrementAndGet) 创建不增加 counter，订阅两次分别得到 1、2；Mono.just(counter.incrementAndGet()) 在组装时执行一次，订阅两次均读同一个值（这不是把写操作变成幂等，只是共享已求值结果）。若改为 defer 每次根据当前 Context 生成请求，则每次订阅都重新构造。热源（例如正在运行的行情广播）在 t=1 发 A、t=2 发 B、t=3 发 C，订阅者 X 从 t=0 持续、有需求则接收 A/B/C，Y t=2.5 加入且无重放时通常只接收 C；若显式 replay 最近 1 项，Y 可能先得到 B，再收到 C。实际还需各订阅者的需求策略及共享生命周期配置，不能以 Flux 就断定热或冷。

## 七、Reactor中的流水线：语法背后的执行与失败

### 7.1 Mono、Flux与惰性执行

Mono表示零或一个元素的序列，Flux表示零到多个；完成但没有元素是独立于错误的状态。典型冷流水线需要订阅才推进，但部分创建方式会在组装时就求值，例如Mono.just(blockingCall())已经调用了阻塞函数。

需要延迟阻塞调用可用fromCallable，并把它调度到受控阻塞工作域。下面是Reactor 3.x片段，非独立完整程序：

~~~java
Mono<Product> product =
    Mono.fromCallable(() -> legacyProductClient.getBlocking(id))
        .subscribeOn(blockingScheduler);
~~~

blockingScheduler应由应用管理并有容量预算，例如按版本与配置选择有界弹性调度器；它仍可能排队，不能当无限资源。若客户端已有真正非阻塞API，通常直接组合它返回的Publisher，而不是再包一层阻塞等待。

服务框架通常负责最终订阅。业务服务里手动subscribe再立即返回，会让错误、取消、上下文与事务脱离请求生命周期。应返回组合后的Mono/Flux，让边界统一接管。

**Mono 三种终态**：Mono.just(7) → onNext(7),onComplete；Mono.empty() → onComplete；Mono.error(E) → onError(E)。Reactive Streams 不允许 null onNext；ofNullable 风格的 Mono.justOrEmpty((String)null) 或 fromCallable 返回 null 会空完成，Mono.just(null) 则不合法。map 的转换函数返回 null 通常会导致错误，不能用 null 偷换空序列；显式 switchIfEmpty 用于空，onErrorResume 用于失败，defaultIfEmpty 用于提供一个值。例如用户不存在是空完成 → switchIfEmpty(Mono.error(new NotFoundException()))，而 DB 超时直接 error；不能把两者统一变为成功空值。

### 7.2 map、flatMap、zip与顺序

map做每元素同步转换；flatMap把元素映射为内部发布者再合并，可能交错结果；concatMap通常按顺序逐个推进，更容易保持顺序但减少并发。需要并发又保留输出顺序时可评估相应有序合并操作，但可能为等待慢元素而缓冲。

对商品与库存两个单值异步结果，可使用Mono.zip，等必要值齐全再构造视图；任一源为空时，组合可能没有值，不能把“空”当成“库存为0”。若业务要求必需数据，应明确switchIfEmpty转业务错误或约定替代值。错误与取消也会影响其他分支，具体操作符契约需要测试。

~~~java
Mono<ProductView> view = Mono.zip(
        productClient.get(id),
        inventoryClient.get(id))
    .map(tuple -> new ProductView(tuple.getT1(), tuple.getT2()))
    .timeout(Duration.ofMillis(500));
~~~

这里假设两个client返回必需单值Mono，ProductView为教学业务类型。timeout不能保证远端请求已经停止；实际客户端和驱动必须支持取消与资源释放。若库存失败可降级，应在库存分支明确处理，而非最终把商品错误也吞掉。

**有序与并行展开**：上游 Flux 依次发 1、2、3；每项映射为有一个结果的异步 Mono，1 等 100ms、2 等 10ms、3 等 20ms。假设 concurrency=2、无其他延迟且下游需求充足：

| 操作 | t=0 | t=10 | t=30 | t=100 | 输出 |
|---|---|---|---|---|---|
| flatMap(fn,2) | 1/2 在途 | 2 完成，开始 3 | 3 完成 | 1 完成 | 2,3,1 |
| flatMapSequential(fn,2) | 1/2 在途 | 2 完成但暂存 | 可能等待有序消费/补充 | 1 完成后输出可用后续项 | 1,2,3（时刻取决于补充和缓冲） |
| concatMap(fn) | 1 在途 | 等 | 等 | 1 完成，再启动 2 | 1,2,3；约130ms全完 |

flatMap 可让慢项之后的快速项先输出，也可在下游慢时积压内层结果；flatMapSequential 保留源顺序但可能为慢首项缓冲；concatMap 适合必须按顺序进行副作用的场景。map 不会自动异步展开：若 fn 返回 Mono，map 得 `Flux<Mono<T>>`，还需展开，正如 Future 嵌套。

Mono.zip(P,S) 要求两个源各提供一个元素。若 P=Mono.just(product)，S=Mono.empty()，结果为空（不是 product+null），组合函数不执行；若 S=Mono.error(E)，结果 error。普通 Mono.zip 的契约是空完成或错误会取消其他已订阅源，并立即以空或 error 结束组合；某些短路场景未必订阅全部源。只有明确的 fallback 才能给可选分支 defaultIfEmpty 值。远端执行若已发生仍可能继续。`Mono<Void>` 通常只有完成信号，没有值，不能拿 zip 等待业务值；仅等待全部完成可评估 Mono.when，仍须按错误/取消语义选择。

**预取计算**：设 flatMap(fn,4,8) 有最多 4 个活跃内部 Publisher、每内层 prefetch=8。粗略估算最多有 32 个内层请求额度，加上其他操作符的预取/队列、在执行的转换和下游缓冲；这是预算量级而非严格全链路上界。publishOn(s,16) 引入另一个预取及队列边界，下游 request(1) 并不保证源只收到 request(1)。如需把上游请求拆为固定大小批次，limitRate(highTide,lowTide) 调整 demand 批次，不是按时间限速；例如 limitRate(4,0) 用最大 4 的批次补充。不能把 flatMap 的 concurrency 与 prefetch 的乘积当内存硬限制。

### 7.3 subscribeOn与publishOn不是多写几个就并行

subscribeOn影响订阅和源端执行安排，常放在延迟阻塞源旁以便读者看清；publishOn在链中引入下游执行上下文切换。Scheduler负责安排任务，不等于每个操作符自动开新线程；多次切换增加调度、队列和上下文成本。

事件循环（Event Loop）用少量线程处理大量I/O就绪事件，要求回调迅速完成。在其上调用Thread.sleep、阻塞JDBC、join或同步远程接口，会阻塞同线程其他连接。即使外层是WebFlux或返回Mono，也不能改变内部阻塞事实。

把阻塞工作转移到有界池是一种桥接，不是令阻塞I/O变成非阻塞。必须限制桥接池、等待队列、调用时长和下游连接；当大量步骤都必须桥接，虚拟线程同步方案可能更易维护。

**执行位置推演**（未实际运行 Reactor，以下以同步冷源和典型 Scheduler 语义说明）：

~~~java
// log 用于演示记录线程名后返回原值；需要应用提供此函数。
Flux.range(1, 3)
    .map(x -> log("A", x))
    .subscribeOn(Schedulers.boundedElastic())
    .publishOn(Schedulers.single())
    .map(x -> log("B", x))
    .subscribe(x -> log("C", x));
~~~

调用 subscribe 的线程触发订阅；subscribeOn 安排上游订阅及源执行，A 通常在 boundedElastic 工作线程；publishOn 向下游引入调度/队列，B/C 通常由同一 single Scheduler worker 依次执行，不等于为每个元素建立线程。移除 subscribeOn，A 可在调用订阅的线程；移除 publishOn，下游继续沿源线程运行（若源本身异步则取决于源的执行方式）。若在 B 执行 200ms 阻塞，单 worker 后面的 B/C 工作排队，影响同一 Scheduler 的其他流。重复 publishOn 会增加独立边界；多个 subscribeOn 不应当作多个元素并行，位置与上游订阅行为由具体操作符语义决定。

在入口不使用 block()/join()，是为了不占住事件循环。若 JDBC 不能非阻塞，fromCallable+受控 boundedElastic 是桥接；更换 R2DBC 等非阻塞驱动还需检查事务和连接池。JDK 21+ Reactor 的 boundedElastic 可依具体版本/系统属性选择虚拟线程实现，不自动保证无上限或所有阻塞变非阻塞。WebFlux 具体请求模型见[Spring MVC/WebFlux 专章](../02-Spring生态/03-Spring-MVC、WebFlux与请求处理模型.md)。

### 7.4 错误、重试、释放和上下文

onError是终止信号；onErrorResume切换到替代序列，不是让已失败的原序列继续。doOnError适合观察但不等于恢复，onErrorReturn提供替代值需要业务许可。retry会重新订阅相关源，因此副作用可能重做；限定错误、次数与预算仍是必要条件。

同步try/finally可能只覆盖流水线组装，而执行在稍后发生；资源应跟订阅生命周期绑定。可按资源类型使用using/usingWhen等机制，doFinally适合终止观察，但不能把异步关闭放进一个不等待的回调就认定关闭已完成。正常、失败、取消三条路径都要验收资源归还。

Reactor Context是随订阅传播的上下文机制，不是线程局部变量的直接别名；读写位置与订阅方向有关。租户、追踪与安全身份需通过支持的机制传递或显式参数，不能假定线程切换后MDC自动保持。响应式事务也需与框架上下文集成，不能混用线程绑定事务的直觉。

**错误、重订阅、上下文与清理的状态推演**。

- 源 Flux 先发 A、B，第三项抛 E。下游 onErrorResume(e->Flux.just("fallback")) 收到 A、B、fallback、complete；原序列在 E 已终止。如果改为 retry(1) 且每次都在第三项失败，收到 A、B、A、B、error，重复前两项。所以有写入副作用时不能只靠 retry；空完成不会触发 error 恢复。
- Resource acquired → onNext ... → terminal/cancel。使用 using 的同步清理依其 eager 设置与终止顺序；异步事务 close/rollback 需要 usingWhen 等以清理 Publisher 明确建模。例如获取 Connection C1 后用户取消，清理路径必须还回连接或回滚，不能只在 doOnComplete 释放。doFinally 可观察 ON_COMPLETE、ON_ERROR、CANCEL；回调中启动一个异步 close 不等于清理已完成。取消不等价于数据库撤销已经提交的事务。
- Reactor Context 是 immutable key/value 容器，contextWrite 修改的是订阅向上游传播的 Context。以 Mono.deferContextual(ctx->Mono.just(ctx.get("tenant"))).contextWrite(ctx->ctx.put("tenant","A")) 为例，订阅时读取 A；若把 contextWrite 放在读取点的上游且没有其他设置，下面的 reader 不会自动收到该值。Context 随每次订阅而非静态线程身份，租户认证需在可信入口建立，不让客户端任意填充授权信息。MDC 依具体上下文传播配置，不能假定自动生效。

### 7.5 可运行的虚拟线程与 JDK Flow 实验

保存 VirtualFlowLab.java 并执行 java VirtualFlowLab.java。本轮使用 OpenJDK 21.0.13.1 源码启动器，断言实际通过。两个持有许可的虚拟任务由锁存器控制，第三个等待时被中断，不错误释放许可；Flow 用 JDK SubmissionPublisher 和直接执行器演示有限缓冲，不依赖 Reactor，不以测试结果推断 Reactor 特定实现。实际不会执行危险的满队列阻塞组合。

~~~java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.Flow.*;

public class VirtualFlowLab {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError();
    }
    static void await(CountDownLatch latch) throws InterruptedException {
        check(latch.await(5, TimeUnit.SECONDS));
    }
    static int held(Semaphore permits, CountDownLatch entered, CountDownLatch release)
            throws InterruptedException {
        check(Thread.currentThread().isVirtual());
        permits.acquire();
        try {
            entered.countDown();
            await(release);
            return 7;
        } finally { permits.release(); }
    }
    static class Probe implements Subscriber<Integer> {
        Subscription sub;
        List<Integer> values = new ArrayList<>();
        Throwable error;
        boolean done;
        public void onSubscribe(Subscription s) { sub=s; }
        public void onNext(Integer value) { values.add(value); }
        public void onError(Throwable e) { error=e; }
        public void onComplete() { done=true; }
    }
    public static void main(String[] args) throws Exception {
        var permits = new Semaphore(2);
        var entered = new CountDownLatch(2);
        var release = new CountDownLatch(1);
        var trying = new CountDownLatch(1);
        var cancelled = new CountDownLatch(1);
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            var a = exec.submit(() -> held(permits,entered,release));
            var b = exec.submit(() -> held(permits,entered,release));
            Future<Integer> c;
            try {
                await(entered);
                check(permits.availablePermits()==0 && !permits.tryAcquire());
                c = exec.submit(() -> {
                    check(Thread.currentThread().isVirtual());
                    trying.countDown();
                    try {
                        permits.acquire();
                        try { return 9; }
                        finally { permits.release(); }
                    } catch (InterruptedException e) {
                        cancelled.countDown();
                        throw e;
                    }
                });
                await(trying);
                check(c.cancel(true));
                await(cancelled);
                check(permits.availablePermits()==0);
            } finally { release.countDown(); }
            check(a.get(5,TimeUnit.SECONDS)==7 && b.get(5,TimeUnit.SECONDS)==7);
            check(c.isCancelled() && permits.availablePermits()==2);
            check(exec.submit(() -> Thread.currentThread().isVirtual()).get());
        }
        System.out.println("virtual threads, permit, interruption: PASS");

        // Direct executor: callbacks run within driving calls in this lab.
        // Never submit into a full buffer with zero demand on this executor.
        try (var pub = new SubmissionPublisher<Integer>(Runnable::run,2)) {
            var s = new Probe();
            pub.subscribe(s);
            check(pub.getMaxBufferCapacity()==2);
            pub.offer(1,(sub,item)->false);
            pub.offer(2,(sub,item)->false);
            check(s.values.isEmpty());
            check(pub.offer(3,(sub,item)->false)<0); // buffer full, drop 3
            s.sub.request(1); check(s.values.equals(List.of(1)));
            check(pub.offer(4,(sub,item)->false)>=0);
            s.sub.request(2); check(s.values.equals(List.of(1,2,4)));
            pub.close(); check(s.done && s.error==null);
        }
        try (var pub = new SubmissionPublisher<Integer>(Runnable::run,2)) {
            var s = new Probe(); pub.subscribe(s);
            s.sub.request(0); check(s.error instanceof IllegalArgumentException);
        }
        try (var pub = new SubmissionPublisher<Integer>(Runnable::run,2)) {
            var s = new Probe(); pub.subscribe(s);
            s.sub.request(1); pub.submit(8);
            s.sub.cancel(); pub.submit(9); pub.close();
            check(s.values.equals(List.of(8)) && !s.done && s.error==null);
        }
        System.out.println("Flow demand, bounded buffer, invalid request, cancel: PASS");
    }
}
~~~

实际输出（退出码 0）：

~~~text
virtual threads, permit, interruption: PASS
Flow demand, bounded buffer, invalid request, cancel: PASS
~~~

未实测 carrier 卸载、JFR、真实外部 I/O、Reactor 或框架事务；这些采用官方文档支持的状态推演。

## 八、同一个聚合需求，三种模型怎样作选择

| 维度 | CompletableFuture | 虚拟线程同步写法 | Reactive流水线 |
|---|---|---|---|
| 主要表达 | 有限异步依赖与一次结果 | 每任务同步控制流 | 零到多元素流、需求和信号 |
| 等待执行成本 | 取决于客户端及Executor | 兼容阻塞等待可让出载体 | 非阻塞客户端与短回调共享执行资源 |
| 限流手段 | 有界执行器、接纳与许可 | 接纳、许可与连接预算 | 需求、并发/预取/缓冲限制及入口配额 |
| 调试重点 | 回调执行者、异常和依赖图 | 任务栈、下游与版本行为 | 订阅链、信号、调度与上下文 |
| 不适合直接套用 | 无界流及无界Future扇出 | 期望提高CPU算力或无限放开下游 | 团队全是阻塞依赖却无桥接治理能力 |

普通低并发接口顺序同步代码可能已经足够；引入并发需要收益大于取消、资源和调试复杂度。有限的独立异步客户端调用，Future组合自然；团队主要用阻塞库且任务等待多，虚拟线程有吸引力；需要长期流、端到端非阻塞与需求管理，响应式更贴近问题。

CPU密集计算无论套Future、虚拟线程还是Flux都应限制并行度，考虑拆分、算法与CPU预算。混合系统也合理，例如响应式HTTP入口桥接有限阻塞遗留库；但每个边界要知道在哪里排队、上下文怎样传、取消怎样释放。

不能宣称虚拟线程取代所有Reactive，或Reactive必然性能最好。它们优化和表达的对象不同，比较需固定相同业务语义、可靠性、峰值和资源成本。

### 8.1 在具体约束下改变选型，而非背框架优劣

教学假设：接口 P95 目标 250ms（不以此代替真实测量），P/S 两个依赖独立，HTTP 客户端 A 已提供真正异步接口；服务经常等待 I/O，两个调用正常各约 100ms 和 150ms，仍需限制下游并发：

- 若客户端 A 的 Future 能与真实取消句柄、deadline 配合，使用 thenCombine/thenCompose，避免为了改成同步调用而 block Future。若业务仅需单次结果，引入长 Reactive 链没有额外需求协议收益。
- 若同样 client 都是 JDBC/阻塞 HTTP 且计划 JDK 21+，可以选择两个虚拟任务，用许可限制稀缺连接，父任务按同一剩余预算收集结果；取消仍依驱动。旧平台 JDK 17 无正式虚拟线程，只能先考虑有界平台线程池或专门升级方案。
- 若需求改为长期 SSE/流式导出，一条连接持续产生 10 万条记录且消费者可能慢：`CompletableFuture<List>` 必先持有列表；虚拟线程可按迭代/阻塞 I/O 流式写但需要额外定义慢消费者与资源协议；如果客户端及源都具备非阻塞、需求协议，Flux 可直接表达逐批需求、错误终止和取消。若源不可暂停，仍需有界队列或持久化。
- 若任务改为每次请求 200ms CPU 计算、8 个可用 CPU 核心（纯理想计算），满负荷最多约 40 次/s 的 CPU 能力上界，改线程/框架不可能把它变为 1000 次/s。需要减小计算工作、增加资源或接纳限制。

选择模型时先保留相同超时、鉴权、数据正确性、重试语义；分别验证队列、客户端、上下文与团队可维护性。

## 九、架构案例：Fan-out、配额与部分成功

假设入口1000 RPS，每请求并发查询商品、库存、推荐三个服务。没有缓存和重试时最多产生3000次下游请求/秒；若每个分支最多重试一次，最坏可能6000次。Fan-out（扇出）降低独立等待的关键路径，却扩大下游工作。

先区分必需与可选：商品不存在是业务失败；库存未知不能冒充0；推荐失败可省略且标注降级。设计截止时间内的结果契约，再对每依赖分配并发/连接/重试预算，避免推荐慢占尽商品资源。

若每请求平均在途0.2秒，1000 RPS稳态平均约200个入口请求；它们最多可对应更多下游在途。Little's Law中的平均量不能拿p99替换，也不能在积压不断增长时把完成吞吐当稳定系统容量。模型改变线程等待成本，不改变守恒的业务工作量。

隔离（Bulkhead）应按依赖故障域和业务重要性设置，过细会增加闲置资源与配置维护。停止等待、取消任务、关闭网络资源、远端终止是不同层，必须逐一说明。观测入口成功率之外，还要看每依赖尝试次数、有效完成、超时后仍在运行的工作及降级比例。

**从负载数字倒推配额**：1000 RPS × 每请求 1 次库存调用 = 1000 次/s。库存供应方允许本实例 80 并发，平均真正占用连接 100ms，则理想稳定容量 80/0.1=800 次/s（不含其他成本）。1000 RPS 无缓存且都访问库存意味着至少约 200 次/s 超过容量；若允许排队 400 项，净增长约 200/s 时约 2 秒填满。单纯创建更多虚拟线程会把等待移到 Semaphore 或连接池，不会提高该上界。改成入口削减、缓存已授权的可复用读结果（需考虑时效），或与下游协商容量；若商品必需、推荐可选，应让推荐单独使用更小配额而不抢库存连接。多副本若共享总供应商配额 80，每实例配置 80 会叠加，需预留或分配全局配额。

重试计数与真实尝试观测：入口 RPS 1000，若 P/S/R 都尝试一次且失败时重试一次，最大请求数 6000/s；不代表真实每秒稳定达到该数值，因为退避、故障和 deadline 会改变分布。若只观察最终请求成功率，无法发现底层重试把供应商打满。记录每依赖 started/finished/cancelRequested/inFlight、permit wait、queue wait、timeout 后仍未结束数、fallback 比例，按业务结果分类；并检查敏感租户标识不会成为无限基数指标。

## 十、工程验收与排障：测清资源从哪里泄漏

### 10.1 必测的失败场景

对Future组合，构造上游失败、内层未完成、可选降级、聚合超时、源头持续执行和同池等待；不要只测正常结果。手工complete可以稳定依赖测试，真实网络取消还要用可控慢服务验证。

对虚拟线程，测试目标JDK下客户端阻塞、许可等待中断、关闭期间任务不退出、线程本地大对象和下游饱和。不要只看平台线程减少就认定性能通过，关注目标p99、内存、连接与完成率。

对Reactive，用StepVerifier等测试工具验证值、终止、错误与取消，使用虚拟时间验证适用的时间操作符，并测试有限需求、慢消费者和溢出策略。虚拟时间不模拟真实网络与CPU，也不能证明驱动取消正确。相同源重复订阅要检查是否重复副作用。

### 10.2 如何从现象定位

Future链条不完成，检查是否有源从未complete、thenApply意外嵌套或任务在同池互等；异常“消失”，检查是否忽略返回阶段或统一降级吞掉失败。

虚拟线程很多且数据库等待长，先查连接预算、事务与查询，不忙着增加载体；JDK 21的固定事件需与目标版本对照。Reactive延迟普遍变差且少数事件循环栈在阻塞调用，定位阻塞源并治理桥接；队列/内存上涨则核查prefetch、flatMap并发、collectList与无限缓冲。

三种模型都应关联请求与下游traceId，记录排队与执行时间，避免在日志写完整令牌、敏感URL或巨大payload。线程ID可辅助排查，但异步链不能只靠一个线程ID串联全程。

**排障因果表（不是只看线程数）**：

| 现象 | 最小证据 | 推断与下一步 |
|---|---|---|
| Future 未完成，pool active=2/queue=2 | 两个父任务栈在 join，两个未执行子任务都指向同池 | 同池饥饿；先取消等待/恢复服务，然后重构依赖，不能只扩池 |
| 入口 timeout 增多、后台 inFlight 继续增长 | Future 超时完成时间与客户端实际终止时间不同 | 预算未连到客户端；测取消/连接释放及迟到响应 |
| 虚拟线程在等待许可而 CPU/载体空闲 | availablePermits=0，DB 80 连接繁忙 | 依赖容量瓶颈；优化查询/复用连接、限制入口；增加 carrier 无助 |
| JDK21 少量载体长期阻塞 | JFR pinned 事件栈指向 synchronized 内 I/O | 缩短锁范围或改热点机制，升级时重新测；JDK24+ 不直接套旧结论 |
| Reactive 事件循环线程堆栈在 JDBC read | 同一循环上的其他连接延迟同时恶化 | 阻塞源隔离或改驱动；确认切换位置与并发上限 |
| 下游 request 小但内存上涨 | operator 实际 upstream request、prefetch、inner 活跃数、队列字节、重复订阅 | 检查每层缓冲及源热/冷，不盲目增大 buffer |

不必把推断当结论：比如高延迟且 DB 等待，也可能是 SQL 执行变慢导致连接占用时间增加。用 trace 的 queue/connection/execute 时间段、同样输入和故障注入做区分。

### 10.3 演进与成本

迁移先选非关键但有代表性的接口，保持超时、错误、鉴权与返回契约，做相同负载对照及故障测试。回滚应能切回旧执行路径，而不是只比某个空任务微基准。

计算成本、内存、连接、网络、观测与团队维护共同构成成本。虚拟线程可能减少平台线程，却增加可同时运行的下游请求；响应式可能降低等待占用，却提高调试和上下文治理要求。成本结论应由可重复测量支持，不编造“节省百分之多少”。

## 十一、完整面试练习与追问

以下题目为学习练习，不是任何公司的官方真题。

**问：CompletableFuture、虚拟线程和Reactive怎样选？**

“我先看任务形状、依赖生态和资源限制。有限的异步依赖用CompletableFuture组合很自然，thenCompose处理依赖异步，thenCombine合并独立结果。已有大量阻塞库且等待多，我倾向评估JDK 21以上虚拟线程，让每任务同步编写，但用许可和入口配额保护数据库。长期流、慢消费者和端到端非阻塞链路则评估Reactive，明确需求、预取和溢出策略。CPU密集都要受控并行，不能用模型名称代替容量验证。”

**追问：thenApplyAsync就能避免阻塞问题吗？**

“它把回调调度出去，但默认可能用公共池，且阻塞本身仍占工作线程。需要显式执行域、队列/并发预算与超时，不能因为Async后缀就认为是非阻塞I/O。”

**追问：thenCompose与thenCombine的核心区别？**

“compose的第二步需要第一步结果才能创建，函数返回一个阶段并被展开；combine接收另一独立阶段并合并两个正常结果。是否并发还看独立操作是否已发起，combine自身不启动它们。”

**追问：超时后如何防止重复扣款？**

“先承认结果可能未知，超时不是未执行。传业务幂等键、查询权威状态，并按协议恢复；本地cancel和Reactive取消都不能回滚远端已提交付款。需要观测取消后剩余工作和资源释放。”

**追问：Reactive有背压，为什么还会OOM？**

“需求只是一部分，操作符可预取、缓冲、并发展开或收集全部元素，源头也可能不可暂停。要限制每层队列、在途和字节，并对不可控源选择拒绝、持久化或允许的丢弃，不能只看接口合规。”

**追问：换虚拟线程后还需要Reactor吗？**

“虚拟线程改善阻塞等待成本，Reactor还表达流式信号与需求管理；是否保留取决于任务形状和现有端到端生态。同步聚合可能更简单，持续事件流可能仍适合Reactive，不做全仓库机械替换。”

**问：给定 A/B 初始未完成，A 异常 E，B 之后成功 7，anyOf 与 allOf 分别何时完成？**

答：anyOf 在 A 完成时异常，allOf 直到 B 完成才异常，B 并未被自动取消。追问：需要首个成功？独立 result 槽，仅正常完成竞争，全部失败用剩余失败计数完成异常；还要处理空候选集和输家取消。不能只把 anyOf 放进 exceptionally 再猜测赢家。

**问：一个工作线程执行 Future，已经进入阻塞 gate；get(0) 超时、copy().orTimeout(1ms) 超时、源 cancel(true) 后实际工作如何？**

答：第一个只限制等待，第二个仅改变副本，第三个改变源的完成状态；CompletableFuture 的 cancel 参数不保证线程被中断，gate 释放前工作仍可在运行。追问：换成虚拟线程 ExecutorService.submit 返回的 Future？cancel(true) 试图中断具体任务线程，协议仍要求阻塞方法/客户端响应中断；它不能撤回远端已经执行的写入。

**问：Flow 的 Subscriber 先不 request，buffer=2，收到 offer(1)、offer(2)、offer(3) 且丢弃策略，随后 request(1)、offer(4)、request(2)？**

答：先缓冲 1、2，丢 3；request(1) 得 1，4 入空出的槽，request(2) 得 2、4。因此 [1,2,4]。追问：需求可以传 0 停止？非法 demand 会 onError，应停止发新 request。cancel 可能与在途信号竞态、也不承诺发送 onComplete。

**问：Flux 源发 1、2、3，内层分别等待 100/10/20ms，flatMap(fn,2)、concatMap 与 flatMapSequential 怎样选？**

答：flatMap 在可并发情况下可先完成 2、3、1；concatMap 按源顺序逐个启动，1、2、3 要到约 130ms；flatMapSequential 可并发但按序输出，快项可能缓冲等待 1。追问：为何不把预取设无限？高并发扩张在途，慢消费者导致队列和内存增长；应按元素大小、缓冲和业务顺序预算。

## 十二、扫雷自测与完整答案

### 12.1 为什么thenApply调用返回Future的方法会多一层？

thenApply把函数返回值原样当U，因此U本身若为Future就形成`Future<Future<U>>`，外层只表示函数已返回内层句柄。thenCompose专门等待并展开该阶段，最终结果随内层完成；不是简单语法糖，而是不同完成条件。

### 12.2 thenCombine后orTimeout是否完整实现500ms请求期限？

没有。它限制相应Future的完成，不证明底层停止，也不自动扣减此前排队与组装耗时。应在入口建立剩余预算、传到客户端和许可等待，并连接实际取消与清理；共享Future超时还会影响其他消费者。

### 12.3 allOf有一个失败会自动取消其他任务吗？

不会。allOf是聚合完成机制，不是任务生命周期监督器，也不能当首失败立即取消协议。需要显式失败策略与源任务句柄，取消后仍验证协作响应和外部副作用。正常allOf完成后读取输入可不再等，但异常完成要保留每分支诊断。

### 12.4 200个平台线程改成虚拟线程，数据库可以放开到十万并发吗？

不能。数据库CPU、锁、连接和供应商配额没增加，更多等待者还会耗内存。限制稀缺资源并限制接纳数量，核查目标驱动和JDK行为。虚拟线程提高等待任务可管理规模，不提高数据库物理能力。

### 12.5 request(100)是否每秒只消费100个？

不是。它增加最多100个元素的未满足需求，不设时间速率；生产者可以很快发送这些元素，也可能慢慢发送。限速需要时间策略，内存还需考虑每元素大小、预取和队列。累计无界请求则放弃了有限元素需求保护。

### 12.6 Mono.just(legacyCall())再subscribeOn能延迟调用吗？

不能。Java先求legacyCall()实参，阻塞已在组装线程发生。用fromCallable或适当defer将调用放进订阅过程，再用合适受控Scheduler安排；仍需下游与队列预算，不是把阻塞变非阻塞。

### 12.7 推荐服务失败返回空，与库存失败返回0为什么不同？

空推荐可能是业务允许的可选降级；库存0是“确认没有货”的断言，错误转0把未知变成事实，可能影响购买和监控。应显式表达未知/降级或失败，降级放在理解该业务意义的分支。

### 12.8 为什么同一响应式写入源retry会重复执行？

retry通过重新订阅相关源再次产生工作；上次写可能已成功但响应失败。需要业务幂等键与权威结果查询，并控制重试范围、次数和总时间。share/cache不等于持久幂等协议。

### 12.9 主请求事务会随Future或虚拟线程子任务自动传播吗？

不会自动成立。线程绑定事务与异步/订阅上下文的生命周期不同，JDBC连接等资源也未必允许跨线程共享。必须按框架明确的事务模型设计任务边界，不把创建子任务当加入父事务。

### 12.10 ThreadLocal 随虚拟线程换载体而改变吗？

不会。Thread.currentThread() 指当前虚拟 Thread，其 ThreadLocal 状态不来自 carrier。新创建的普通 ThreadLocal 不自动获得父值；不应把父事务或可变连接交给并发子任务。

### 12.11 有一个 Mono 源 empty，zip 仍会执行二元函数吗？

不，zip 需要两边值。空完成没有 null 值可以传给函数。若 S 数据必须存在，将空转成领域错误；若可选则在它自己的分支定义替代值。错误与空的终止不同，不能混用 onErrorResume 和 switchIfEmpty。

### 12.12 为何 publishOn 后 request(1) 可能对应更多上游请求？

publishOn 可用 prefetch 建立上游请求批次和队列；它向下游遵守需求，自己却会为改善吞吐提前申请数据。若上游每项很大，应配置预取、限制所有队列并按字节测量；request 数量不是字节上限。

### 12.13 JDK 24+ 已改善 monitor pinning，是否可以把耗时 DB 调用放锁里？

不是。卸载载体能改善其他不竞争该锁的任务运行机会，但相同 monitor 的等待者仍要等持锁者退出。锁竞争与 pinning 是两个独立问题。

### 12.14 Reactor 源发 A、B 后报错，retry(1) 是否从 B 之后继续？

不能假定。冷源重新订阅，通常重做之前工作，可能收到 A、B、A、B、error。是否从断点继续取决于源的偏移/恢复协议，Reactor retry 本身不记录业务断点。

## 十三、复习连接与速记

三种模型都围绕“等待、组合与资源”工作，但抽象不同：Future表达完成依赖，虚拟线程保留同步控制流，Reactive表达流与需求。架构选择要把编程复杂度、生态兼容性、失败语义、观测和成本放在同一比较条件里。

速记：apply转值、compose展平、combine合并；Async不等于非阻塞；allOf不监督取消；超时不等于停止或回滚；虚拟线程不放大下游；request控制元素需求不控制每秒速率；冷源订阅可重做；阻塞桥接仍要预算；上下文与事务显式治理；先定义业务结果再谈模型。

## 十四、来源、适用范围与验证记录

核查日期：2026-12-22。正文已就地解释必要概念，以下只供核验与追溯；不存在厂商吞吐保证或真实项目指标。

- [Java SE 21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)：完成、组合、执行与取消契约。
- [JDK 21 Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)、[JDK 24 Virtual Threads](https://docs.oracle.com/en/java/javase/24/core/virtual-threads.html)、[JDK 25 Virtual Threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)：载体、采用和监视器 Pinning 版本差异。
- [Java SE 21 Executors](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html)、[ExecutorService](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)：每任务线程、取消、关闭与等待。
- [Reactive Streams](https://www.reactive-streams.org/)与[Java SE 21 Flow](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Flow.html)、[Flow.Subscription](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Flow.Subscription.html)、[SubmissionPublisher](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/SubmissionPublisher.html)：需求、正数 request、取消、缓冲和 offer 语义。
- [Reactor线程与Scheduler](https://projectreactor.io/docs/core/release/reference/coreFeatures/schedulers.html)及[错误处理](https://projectreactor.io/docs/core/release/reference/coreFeatures/error-handling.html)：滚动参考文档本次显示 3.9.1，部分 API 索引显示 3.8.8；[Flux 3.x API](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Flux.html)、[Mono 3.x API](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html)、[Context 指南](https://projectreactor.io/docs/core/release/reference/advancedFeatures/context.html)、[订阅与需求指南](https://projectreactor.io/docs/core/release/reference/coreFeatures/simple-ways-to-create-a-flux-or-mono-and-subscribe-to-it.html)。本章不依赖具体默认容量/参数数字，使用显式参数推演。

验收覆盖原章：CompletableFuture三种核心组合与allOf、公共池隔离、商品聚合、异常/取消/Deadline、Fan-out压力；虚拟线程与载体、稀缺资源、Pinning；非阻塞流/背压、混入阻塞、上下文和调试代价；四类选型与CPU限制。原薄弱章节均原位整合，所有面试与自测附推理。

本轮环境 OpenJDK 21.0.13.1，无独立 javac；通过源码启动器实际执行 FutureCompositionDemo.java、FutureStateLab.java、VirtualFlowLab.java 均退出码 0，实测结果已在各节记录。Reactor 依赖不在本环境，业务客户端/Reactive 操作符片段未实际运行，依据官方 API 推演。JDK 24/25、真实网络取消、JFR、Spring 事务及负载性能均未实测。逐节验收核心状态、接口参数、具体输入输出、错误/取消/容量及版本边界，保留原主题，不将 JDK Flow 结果当 Reactor 专属测试。
