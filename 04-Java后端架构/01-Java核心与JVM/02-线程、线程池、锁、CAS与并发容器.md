# 02. 线程、线程池、锁、CAS与并发容器

## 学习目标、版本与阅读方法

并发（Concurrency）是多个任务在时间上交叠推进；并行（Parallelism）是多个任务同时占用计算资源。单核也能并发，多线程也不保证更快。本章目标是从业务不变量推导共享状态、同步边界和资源预算，并能解释超时、重试、取消及故障之后的结果。

核心API以Java SE 21为基线，多数基础机制适用于较早版本；虚拟线程正式API属于JDK 21，后文单列版本差异。库存、调用配额和线程池参数均为教学案例，不代表用户项目。代码中的“不超卖”仅指单JVM内存对象，不能直接替代数据库事务或跨节点协调。

回答统一采用：结论 → 共享状态和不变量 → 机制 → 失败边界 → 工程选择与验证。先减少共享可变状态，再选择原语（Primitive，构建并发控制的基础操作），通常比遇到竞争就加更多线程有效。

## 一、线程的执行与生命周期：任务不是线程

### 1.1 start、run与状态

Runnable表示无返回值任务，Callable表示能返回结果并抛异常的任务；Thread是执行任务的线程对象。调用start启动新线程，直接调用run只是当前线程中的普通方法调用。同一Thread对象只能启动一次，任务可以反复执行不意味着线程对象可以反复start。

Java线程状态包括NEW、RUNNABLE、BLOCKED、WAITING、TIMED_WAITING、TERMINATED。RUNNABLE包括正在执行及等待CPU等情况，不等于一直在消耗CPU；BLOCKED特指等待进入对象监视器，显式锁等待常表现为WAITING或TIMED_WAITING。状态只是某个时刻的观察，不能仅凭一张快照判断泄漏或死锁。

sleep让当前线程暂停一段时间但不释放已持有监视器。Object.wait要求当前线程持有该对象监视器，等待时释放它，返回前重新获得；被唤醒不代表条件必然成立。join等待另一线程结束，可带超时；调用带超时join返回后仍需判断目标是否结束。

**具体操作与状态：** 创建 Thread t = new Thread(() -> print(Thread.currentThread().getName()), "W")，main 调 t.run() 时打印 main，t 仍为 NEW；随后 t.start() 才调度 W，t.join() 确认结束，此时 TERMINATED，再 t.start() 抛 IllegalThreadStateException。Runnable.run 没有 checked throws 或返回值；Callable.call 可返回 T 或抛 Exception，但必须由执行器或适配器调度。Thread.start 前写共享对象 x=10，W 的第一读有 HB 保证；W 写 y=20 后结束，main 成功 join 后读 y=20。
| 状态 | 示例 | 能否立即继续 |
|---|---|---|
| NEW | 刚构造 | 等 start |
| RUNNABLE | 计算或某些 native I/O | JVM 未区分 CPU 正在运行和就绪 |
| BLOCKED | T1 持有 monitor，T2 进入同一 synchronized | 等监视器 |
| WAITING | 无超时 wait、join、park、条件等待 | 等事件/唤醒 |
| TIMED_WAITING | sleep、限时 join/wait/park | 等期限或事件 |
| TERMINATED | run 返回或未捕获异常退出 | 不可再次启动 |
假设 A 在 synchronized(lock) 内 sleep(1000)，B 同时尝试 synchronized(lock)，B 仍 BLOCKED：sleep 只暂停 A，不释放锁。改成在持锁时 lock.wait(1000)，只释放 lock 的监视器而非 A 持有的其他锁；B 可以进入；A 被通知/超时后还需重新获取该 monitor。若 B 调 wait 时没有持有 lock，抛 IllegalMonitorStateException。join(50) 返回不证明结束，应检查 isAlive；join(0) 不限时。若 main 自身被 interrupt，join 抛 InterruptedException，目标线程不会自动中断。

### 1.2 平台线程与成本

平台线程通常对应操作系统线程，栈、调度和上下文切换都需资源。线程数上升可能增加并发等待能力，也可能增加CPU切换、内存占用及下游竞争。某个请求在等数据库时，增加线程不一定减少数据库等待。

线程池复用执行线程；线程安全的任务对象仍可能访问不安全依赖。把任务提交给池，既不自动赋予事务边界，也不自动传播登录身份、日志上下文和请求截止时间。

平台线程成本不是固定字节数：例如 200 个线程若每个栈保留1MiB地址空间，则单栈的保留量级约200MiB，实际物理提交、JVM原生内存和栈大小依JDK/OS及配置，不是Java堆。若只有4核而200任务纯计算，最多约4个在同时用核；额外线程切换增加开销。相反200任务常等I/O时，可提高等待并发但不能超过下游许可。

## 二、Java Memory Model：先证明读到的状态为什么正确

### 2.1 原子性、可见性、有序性

原子性（Atomicity）指某个操作在并发观察下不可被分割；可见性（Visibility）指线程何时可以观察其他线程写入；有序性（Ordering）约束允许观察到的操作顺序。JMM规定合法执行行为，不是“每个线程有一个缓存然后定时刷内存”的硬件流程图。

count++包含读取、计算、写回。两个线程都读到0再各写1，结果丢一次更新。把count声明volatile使访问具备相应可见性和顺序语义，但不能把这三个步骤合成原子操作。原子变量、同一把锁或单线程归属可以解决这个例子，选哪一种取决于是否还有其他状态要一起维护。

数据竞争（Data Race）涉及未由happens-before排序的冲突访问；竞态条件（Race Condition）更宽泛，例如两个线程分别用线程安全的containsKey和put，组合后仍能重复创建。单个API安全不代表业务操作安全。

给定 volatile int x=0，A、B 各一次 x++。允许交错 A读0→B读0→A写1→B写1，结束x=1；若 A完成后B读1则x=2。中间每次访问都合法，并不存在 volatile 读取陈旧值的必要前提，丢更新是复合操作原子性问题。用 AtomicInteger.incrementAndGet 将读取/加/更新作为一个原子RMW，两个线程成功后只能2。注意 64 位普通 long/double 在 JLS 中有非原子读写许可（实现常原子），volatile long/double 则必须原子，不能据本机测试替代规范。

### 2.2 Happens-before不是墙钟先后

Happens-before是保证可见性与顺序的关系。常用边包括同一线程的程序顺序、同一监视器的解锁到随后加锁、volatile变量的写到后续读、start之前的操作到新线程内操作，以及线程全部操作到另一个线程成功检测它结束。关系可传递，因此可跨多次同步把数据安全传递。

并发库也提供内存一致性契约：提交任务前的操作可见于任务执行；通过Future.get取得完成结果后，可见相应任务操作；将对象放入并发队列前的操作可见于随后取得该对象的线程。这些边不保证提交后继续乱改同一对象是安全的。

“线程A先打印完、线程B过一秒读取”不是同步证明。sleep、日志输出或调试器偶然改变时序，可能掩盖错误；不能把机器上暂未复现当作JMM保证。

**HB 推导题（普通 data 与 volatile 标志）：** 初始 data=0, ready=false。A: data=42; ready=true。B: if (ready) r=data; else r=-1。假定没有其他写，r 只能 -1 或42；读到 true 后写 data 经程序顺序→volatile写读边→程序顺序 HB 后读。若 A 先写 ready 再写 data，即使 ready volatile，B可读到0；若去掉 volatile，也没有同步边保证读到 true 后 data=42。若 B 在 while(!ready) 自旋，普通 ready 甚至可能被优化而不退出。单次实验从未出现0不能证明0不允许。同步还不等于快照：A 先写两个 volatile 字段 x=1、y=1，B读 x=1、y=0 合法；若它们必须成对一致，原子发布单个不可变对象或锁住两次读写。

### 2.3 volatile发布与不可变快照

下面是可嵌入类中的示意，语法以JDK 21为基线：

~~~java
record Config(int limit, String region) {}
final class ConfigHolder {
    private volatile Config current = new Config(10, "eu");
    Config get() { return current; }
    void replace(int limit, String region) {
        current = new Config(limit, region);
    }
}
~~~

构造完成的不可变Config通过volatile引用发布，读者读取一次引用即可使用一致的两个字段。若改成volatile引用指向可变Map，再无同步地修改Map内容，volatile引用不会让所有内部操作自动线程安全。

final字段有专门初始化安全语义，但对象构造期间不能让this提前逸出，例如在构造器里注册监听器并被其他线程调用。final List只是引用不能重新赋值，列表本身仍可变。工程上用不可变值、拷贝与明确发布边界，通常比维护多个零散volatile字段更容易证明正确性。

快照例中初始 Config(10,"eu")，替换为(20,"us") 时读者只做一次 get 后读 limit/region，得到旧或新组合，不会 (10,"us")。若分别调用 holder.get().limit() 和 holder.get().region()，两次 volatile 读取间可能更新，混合组合再次可能。若 record 中放入可变 List，record 本身仅浅不可变，应防御性复制或约束所有权。

## 三、锁保护的是不变量，不是某一行代码

### 3.1 synchronized锁谁，保护多久

实例同步方法锁this，静态同步方法锁声明类的Class对象，同步块锁括号中求得的对象。两把不同锁不会互斥；每次new Object再加锁也无法保护跨调用共享状态。不要用公开对象、字符串常量或外部可控制对象作为内部锁，以免无意共享锁。

synchronized同时提供互斥与内存语义，可重入，即持有者可再次进入同一监视器。正常或异常退出同步块会自动释放锁，但异常之前的字段修改不会自动回滚。转账若先扣款后因校验异常退出，锁释放了，业务仍可能不一致。

临界区（Critical Section）应覆盖检查与修改这一完整不变量，同时尽量短。下面是完整的单对象库存实现：

~~~java
final class Stock {
    private int remaining;
    Stock(int initial) {
        if (initial < 0) throw new IllegalArgumentException("initial");
        remaining = initial;
    }
    synchronized boolean reserve(int quantity) {
        if (quantity <= 0) throw new IllegalArgumentException("quantity");
        if (remaining < quantity) return false;
        remaining -= quantity;
        return true;
    }
    synchronized int remaining() { return remaining; }
}
~~~

所有访问通过同一实例监视器，检查与扣减不被其他reserve插入，因此remaining不小于零。若只给减法加锁，检查在锁外仍会超卖；若多个JVM各有一个Stock，仍各自出售同一库存，需要权威存储的条件更新或事务。进程崩溃也会丢失这里的内存状态。

库存=5，两个线程各 reserve(4)。同一 Stock 对象上 A 拿锁，检查5>=4，写1并解锁；B 获取同锁，读1，返回false。顺序可反，只有一个成功。若 A/B 使用不同 Stock 实例，即使 static 集合是同一个，实例方法锁对象不同，不相互排斥。static synchronized 锁 Stock.class；实例方法和静态方法的互斥也不是同一锁。重入时同一线程可重复获取，退出对应层后才最终释放。锁不自动回滚：如果扣4后抛异常，remaining仍是1；应先验证再变更或设计可恢复事务。

### 3.2 ReentrantLock何时值得用

ReentrantLock提供显式加解锁、可中断获取、限时尝试和多个条件队列。普通lock等待并不因中断直接抛InterruptedException；需要取消等待时使用lockInterruptibly或相应限时方法。获取后必须finally解锁，不能把“可能未拿到锁”的路径也执行unlock。

~~~java
boolean updateWithDeadline() throws InterruptedException {
    if (!lock.tryLock(50, TimeUnit.MILLISECONDS)) return false;
    try {
        updateState(); // 示意：短小的本地状态操作
        return true;
    } finally {
        lock.unlock();
    }
}
~~~

这里假定lock是共享的ReentrantLock字段；updateState是待实现业务方法，片段不能独立运行。超时拿不到锁与业务操作失败应区分。锁获取有50ms限制，也不意味着整个updateState只运行50ms，操作本身仍需预算。

公平锁倾向让等待更久者先获得锁，但可能牺牲吞吐，不保证操作系统调度公平；无参数tryLock可插队，不能靠公平构造参数推导所有获取方式都公平。若只是简单互斥，synchronized通常更少出错；不要背“显式锁永远更快”。

**tryLock 时序：** A lock() 后重入一次，holdCount=2；B.tryLock() 返回 false；A 第一次 unlock，holdCount=1，B 仍失败；A 第二次 unlock，B 可成功。B 无权替 A unlock（IllegalMonitorStateException）；不同于 Semaphore。若 B 用 lockInterruptibly 等待，第三方 B.interrupt() 使等待抛异常，B 并未取得锁，不能执行 unlock；若用普通 lock()，中断不会使其立即退出等待。公平锁 tryLock() 可插队，公平限时 tryLock 则遵循公平设定。

### 3.3 wait/notify与Condition为什么必须循环

等待条件必须在持锁时检查，条件不满足就await或wait，醒来后再次检查。原因包括虚假唤醒，以及唤醒到重新拿锁之间条件又被其他线程消费。signal/notify只让等待者有机会竞争锁，并不把条件和执行权直接交过去。

有界缓冲区通常有“非空”和“未满”两个Condition：生产者满时等待未满，消费者空时等待非空，修改状态后通知对应一类。await释放关联锁并在返回前重新获得；sleep不释放，因此拿sleep模拟等待会阻止别人改变条件。

优先使用成熟BlockingQueue，而不是自己实现缓冲区。若确需自定义，应测试容量1、多生产多消费、中断和关闭；关闭状态也要进入条件判断，否则等待者可能永远醒不过来。

**容量1的反例：** 缓冲区初始空，C1持锁检查为空后 await(notEmpty)，释放锁。P持锁加入 X 并 signal C1，仍持锁直到 unlock；此刻 C2 可能先抢到锁取走 X。C1 重新拿锁时队列已空；if 只检查一次，直接 remove 会抛异常；while 重新检查，继续等待。notify 通知一个对象等待集中的线程，notifyAll 将全部唤醒竞争；Condition 可分开 notEmpty 与 notFull，减少叫醒错误类型的等待者。信号不是计数器：没有等待者时 signal 不会储存下次信号，正确性靠受锁保护的条件状态，而非信号本身。
~~~java
// 容量1的教学实现，null 代表空，不接受 null 元素。
final class Slot {
    private String item;
    synchronized void put(String x) throws InterruptedException {
        java.util.Objects.requireNonNull(x);
        while (item != null) wait();
        item=x; notifyAll();
    }
    synchronized String take() throws InterruptedException {
        while (item==null) wait();
        String x=item; item=null; notifyAll(); return x;
    }
}
~~~
方法 requireNonNull 在锁内，wait 原子地释放当前 monitor 并进入等待，返回前重新持有；put/take 修改及通知也必须持同一 monitor，避免 lost wakeup。若需可关闭队列，再添加 closed 受锁保护、关闭时 notifyAll、每次循环判断 closed；示意未实现关闭接口，生产优先 BlockingQueue。

### 3.4 AQS及读写锁：知道机制，不把实现当保证

AbstractQueuedSynchronizer（AQS）是许多同步器使用的实现框架：以状态值表达占用，通过原子状态竞争、等待队列及park/unpark等机制协调阻塞与唤醒。ReentrantLock用状态表达持有次数；具体排队和优化随JDK实现演进，业务应依赖API契约而非内部节点结构。

ReentrantReadWriteLock允许多个读者或一个写者，但读锁期间共享状态必须真的不变。读多并不自动更快，锁开销与写者等待也要测；持读锁直接升级写锁容易卡住，应重新设计获取流程。StampedLock的乐观读先取戳、读取字段，再validate，失败则在读锁下重新读；它不是可重入锁，也不能在验证前执行不可回滚副作用。没有明确收益时不应为了复杂度引入它。

**AQS 推演：** 非公平 ReentrantLock 初始 state=0，T1 CAS 0→1 成功并登记 owner；T1重入使 state=2。T2获取失败进入同步队列，在反复检查能否获取的过程中可能 park；T1先释放一次 state=1，不交出锁；完全释放 state=0 才让候选等待者有机会运行（unpark不是所有权转移）。T2 醒来仍要竞争，非公平 T3 可能先 CAS 获得。AQS 同步队列协调获取，Condition 还有独立等待队列，signal 将条件等待者转入锁竞争流程；await 释放关联锁，醒后恢复持有次数。tryAcquire/tryRelease、共享获取等由同步器定义；不能把 state=1 普适为“已锁”——门闩 state 是剩余计数。
读写锁示例：R1、R2都持 readLock，W1 请求 writeLock 等两者释放；R1 若在持 readLock 时直接 writeLock.lock，等待自身也释放读锁，易无法推进。正确做法释放读锁后获取写锁并重检查状态；写持有者可先取读锁再释放写锁实现降级。StampedLock 读坐标 x,y，取得 stamp=tryOptimisticRead，读取局部 x/y 后 validate；如果写者期间更改任一字段导致验证失败，丢弃局部结果并在读锁下重读。没有成功验证不能对外付款或用可能不一致的 x,y 索引数组；乐观读不是锁也不阻挡写者。

## 四、CAS与原子类：把一个状态改变做成不可分割

### 4.1 比较并交换和重试循环

CAS（Compare-And-Set）把当前值与期望值比较，相同则原子写入新值并报告成功，不同则失败。调用者通常重新读值、计算和重试，避免先读再写被插入。底层可用硬件原子指令实现，但Java保证以所用API内存模式为准。

~~~java
static boolean reserveOne(java.util.concurrent.atomic.AtomicInteger stock) {
    for (;;) {
        int observed = stock.get();
        if (observed <= 0) return false;
        if (stock.compareAndSet(observed, observed - 1)) return true;
    }
}
~~~

此算法要求所有写入都保持同一库存语义。成功CAS是操作的线性化点，即可以把该操作看作在这一瞬间生效；失败必须重读，不能拿旧值永久重试。它不支持任意数量扣减的其他业务规则，也没有持久化和分布式保障。

AtomicInteger.incrementAndGet返回新值，getAndIncrement返回旧值。默认get/set和compareAndSet具备相应volatile语义；plain、opaque、acquire/release等变体有不同保证，不应看名字像就替换。updateAndGet的函数可能被重复执行，不能在函数中付款、发消息或累加外部审计副作用。

初始 stock=1：A get→1，B get→1，B CAS(1,0)成功；A CAS(1,0)失败，重读0，返回false。交换执行顺序则A成功，但不可能两个都成功。若初始2，B先CAS到1，A失败重读1再CAS到0，两者成功。compareAndSet 返回布尔，compareAndExchange 返回见证值（实际观察到的旧值）；weakCompareAndSet 各内存模式可能伪失败，需按契约重试。incrementAndGet vs getAndIncrement: 初始10，前者返回11，后者返回10但最终值均11。updateAndGet(v -> v+1) 若因竞争重做函数无害；回调若发两次消息但 CAS 最终只成功一次，外部副作用无法撤销。

### 4.2 Lock-free不等于每个线程都不会等待

CAS原语可用于无锁（Lock-free）算法，整体进展不依赖某个持锁线程释放；但某个线程可能持续失败。Wait-free要求每次操作在有界步骤内完成，更强。使用CAS的算法若还有锁或无界依赖，不能仅凭一个CAS就宣称整体Lock-free。

高竞争时多个核反复争同一缓存行，失败重试和缓存一致性流量可能比阻塞锁更贵。自旋适合预期极短等待；长时间CPU忙转会挤压真正能推进的线程。优先使用JDK成熟原子类，不自行在业务中编写复杂无锁链表。

### 4.3 ABA：值相同不代表没有变化

线程甲读到A后暂停；乙把A改B再改回A，甲CAS看到A成功，却不知道中间发生过变化。若算法只关心当前数值，ABA未必是问题；若依赖节点从未移除或资源生命周期，它可能破坏正确性。

AtomicStampedReference把引用与版本戳一起比较，可让A/版本1与A/版本3不同，但要求所有更新正确推进版本，还需考虑版本回绕与生命周期。Java垃圾收集减少手工内存释放风险，不意味着引用复用或逻辑状态ABA自动不存在。

假设空闲槽保存对象引用 A，T1 保存 A 和 stamp=1；T2 把 A 转给任务再归还：A/1→B/2→A/3。仅 compareAndSet(A,B) 可成功，因为同一引用回来；若 T1 还依赖旧的租用代号，状态已失效。AtomicStampedReference.compareAndSet(A,B,1,2) 返回false；必须读取新 stamp 并重新验证业务条件。stamp 由调用者管理而非自动增长；Java int 可回绕，长期系统还需定义生命周期/代号。若操作只关心当前库存数，并不依赖中间历史，1→0→1 后扣减未必错误。

### 4.4 AtomicLong与LongAdder怎样选择

AtomicLong对同一个数值提供原子更新，适合需要立即得到唯一序列或做条件状态转移。LongAdder在竞争下将更新分散到多个内部单元，读取sum再聚合，通常适合高竞争统计；额外单元增加空间，低竞争也未必更优，吞吐需实测。

sum不是并发更新时的单一原子快照。不能先看sum<限额再increment来实现严格限流，也不能用它发唯一ID。统计请求量可接受近似瞬时值时适用；无并发更新时汇总可得到准确总数。AtomicLong两个方法组合“get检查后increment”也不是完整的条件原子操作，需CAS或锁。

LongAdder 的典型分散计数实现（OpenJDK 21）：低竞争更新 base，高竞争使用 cells，不同线程可能更新不同 cell。设 base=2、cell0=3、cell1=5，总数10；sum 遍历聚合时可能先读 cell0=3，再有两个更新（cell0→4、cell1→6），最后读 cell1=6，返回11，而调用结束实际12，不应拿它当余额或原子配额快照。无更新时求和精确。严格限制100个进入者，应把条件和加一合成 CAS 或 Semaphore，不是 get 后 increment；每请求统计用 LongAdder（若允许调用间瞬时估计），不可声称有固定性能倍数。

## 五、线程池：从一次 execute 调用推导接纳、排队、拒绝及资源预算

### 5.1 先认识 Worker、任务、工作队列及状态

`Executor` 接受任务；`ExecutorService` 增加结果、取消和生命周期管理；`ThreadPoolExecutor`（以下称 TPE）是一种可配置的实现。Runnable 是工作内容，Worker 是池内的一名执行者（内部持有线程及其首个任务）；它们不是一对一的永久关系。Worker 执行完任务后可继续领取队列中的任务。没有新任务时可以阻塞等待，而不必为每个任务重新创建 OS 线程。

~~~text
submitter ── execute(task) ──> ThreadPoolExecutor
                               ├─ workers: W1, W2, ...
                               │   W1: firstTask / nextTask -> run()
                               │   W2: firstTask / nextTask -> run()
                               └─ workQueue: [T3, T4, ...]
                                  空闲 Worker 从此处取任务
~~~

以下七个构造参数不是独立开关，而是组成一个接纳协议：

| 参数 | 控制的对象和具体行为 |
|---|---|
| corePoolSize | 提交时 Worker 数小于它，优先尝试创建 Worker；默认不要求构造时就存在这么多线程 |
| maximumPoolSize | 接纳失败需要新 Worker 时的线程数上限，必须为正且不小于 corePoolSize；不保证实际创建到该值 |
| keepAliveTime | 默认只允许超出核心数的空闲 Worker 超时退出；计时的是空闲，不是任务执行时间 |
| unit | keepAliveTime 的单位；不负责业务请求的超时 |
| workQueue | 存放尚未获得 Worker 的任务，类型、容量及排序共同决定后续路径 |
| threadFactory | 创建实际 Thread，可指定名称、daemon、优先级等；返回 null 或创建失败可能导致池无法继续提供执行能力 |
| handler | 池不能接纳时，决定抛异常、调用者执行或丢弃等处理；不会自动持久化任务 |

`prestartCoreThread()` / `prestartAllCoreThreads()` 可提前创建等待任务的 Worker；默认是按需建线程。调用 `allowCoreThreadTimeOut(true)` 且 keepAliveTime 为正后，核心数内的空闲线程也可回收，因此 core 不再意味着空闲时最低保留数。举例：core=2、max=4、keepAlive=30s，4 个 Worker 都完成工作且不再有任务，默认多余的 2 个可超时退出、核心数内的 Worker 继续等待；允许核心超时后，全部也可能退出。线程不是永久的“核心线程身份”，回收依据池的当前数量与策略；不能拿 keepAliveTime 当作长任务强制取消计时器。

**一次 execute 的主要决策路径**（Java SE 21 API 接纳契约，结合 OpenJDK 21 实现解释，非逐行源码）：

1. 若池处于接纳状态且 Worker 数不足 core，先尝试将任务直接作为新 Worker 的首个任务；成功即返回。注意比较的是 Worker 数而非正在使用 CPU 的数量，即使有空闲 Worker 也可能先增员。
2. 否则在运行状态下尝试 `workQueue.offer(task)`；这是立即尝试，不是阻塞的 `put(task)`。
3. 成功入队后重新检查状态（例如提交时池恰好开始停机）；若已经不再接纳且还能从队列删除该任务，则拒绝。否则若已没有 Worker，尝试启动没有首任务的 Worker 来消费队列。不能只检查一次运行状态后永远相信它。
4. 如果没有成功入队，尝试按 maximumPoolSize 创建 Worker 并直接交付任务；如果失败，则调用 handler。关闭状态、线程创建失败也可能导致无法接纳，并非只有“队满且线程达到 max”才存在失败路径。

OpenJDK 21 的内部控制字 ctl 将运行状态与 Worker 计数编码在一个可原子更新的整数中，避免“看见旧状态却按新的线程数扩容”等独立状态竞争；Worker 的 firstTask 不一定进入队列。运行状态包括 RUNNING、SHUTDOWN、STOP、TIDYING、TERMINATED（停机语义见第六节）。业务应依赖 API 行为，不能依赖 ctl 的位布局。接纳成功也不等于任务已经运行或返回成功。

### 5.2 Scenario：8 次提交为何第 6 个比第 3 个先得到 Worker？

初始状态：新池、未预启动、core=2、max=4、ArrayBlockingQueue 容量 3、AbortPolicy，只有 main 顺序提交 T1…T8。假定正常线程创建、池未关闭；每个获得 Worker 的任务先等共同的 CountDownLatch(1)，main 做完 8 次提交才 countDown，因而任务在此期间不会执行完。门闩只为构造可复现时序，不依赖 sleep 的猜测；门闩的 API 和内存语义在第八节解释。

| 当前提交 | 接纳路径 | Worker 已分配首任务 | 队列（头在左） | Worker 数 |
|---|---|---|---|---:|
| T1 | 新 Worker（未达 core） | T1 | [] | 1 |
| T2 | 新 Worker（未达 core） | T1、T2 | [] | 2 |
| T3 | offer 成功 | T1、T2 | [T3] | 2 |
| T4 | offer 成功 | T1、T2 | [T3,T4] | 2 |
| T5 | offer 成功 | T1、T2 | [T3,T4,T5] | 2 |
| T6 | offer 失败，新 Worker | T1、T2、T6 | [T3,T4,T5] | 3 |
| T7 | offer 失败，新 Worker | T1、T2、T6、T7 | [T3,T4,T5] | 4 |
| T8 | offer 失败、无法再增加线程 | 不变 | [T3,T4,T5] | 4 |

T8 的 execute 抛 RejectedExecutionException，T1–T7 已接纳；分配首任务不代表 OS 已调度其 Java 代码。T6、T7 不经过工作队列，所以即使 ArrayBlockingQueue 保证元素 FIFO，也不能推导全部 7 个任务按提交顺序开始或完成。门闩打开后，任一 Worker 结束首任务可竞争下一个队列元素，T3/T4/T5 的出队顺序与实际开始/完成顺序也不应混同。

**只改变一个参数（其他实验条件不变）：**

| 队列 | T1…T8 的结果 | 到 T8 后 Worker / 队列大小 | 为什么 |
|---|---|---:|---|
| ArrayBlockingQueue(3) | T1,T2,T6,T7 分配 Worker；T3–T5 入队；T8拒绝 | 4 / 3 | 有限缓冲 + 扩线程 |
| LinkedBlockingQueue(3) | 同上一行 | 4 / 3 | 有界队列，接纳序列相同 |
| 默认 LinkedBlockingQueue() | T1,T2 分配 Worker；T3–T8 入队 | 2 / 6 | 默认容量极大，offer 未失败；max=4 无机会生效 |
| SynchronousQueue() | T1–T4 分配 Worker；T5–T8拒绝 | 4 / 0 | 无存储容量，又没有空闲取任务的 Worker |
| PriorityBlockingQueue(初始容量 3) | 任务可比较或指定 Comparator 时，T1,T2 分配 Worker；T3–T8 通常入队 | 2 / 6 | 构造容量是初始容量，不是上限；队头按优先级，不保证相等优先级 FIFO |

注意 SynchronousQueue 可将任务直接交给正在等待的消费者。如果在 T3 提交前 T1 已结束并在队列等待，可能直接移交任务而不创建第三个 Worker。本 Scenario 故意不允许任何先前任务结束，才得到固定结果。PriorityBlockingQueue 中 Runnable 通常不实现 Comparable，包括 submit 包装出的 FutureTask；没有恰当 Comparator 时可能在提交期间抛 ClassCastException，而非正常拒绝。详见[集合参考章](01-集合、泛型、反射、注解与异常体系.md)的不同 BlockingQueue 实现；此处重点是执行器调度语义。

### 5.3 工厂方法选择的是实际队列和线程上限

| Executors 工厂 | Java 21 的典型实现参数 | 在上述 8 个长任务下 |
|---|---|---|
| newFixedThreadPool(2) | core=max=2，默认 LinkedBlockingQueue | 2 分配、6 等待；不会为 T3 扩线程 |
| newSingleThreadExecutor() | 一个执行线程、默认无界队列；封装以免直接变更线程数 | 1 分配、7 等待；先后执行而非并行 |
| newCachedThreadPool() | core=0，max 极大，空闲回收 60s，SynchronousQueue | 在正常创建下 8 个 Worker，无排队；先有空闲者时复用 |
| 手工 TPE(2,4,30s,有界3) | 限制 Worker 与等待任务 | 7 接纳，1 拒绝 |

Cached 不是“缓存任务”，而是复用空闲线程；当没有空闲接收者时建立新线程，因而高峰可能耗尽平台线程/内存/下游连接。Fixed 不代表不会过载，只是把过载转为队列积压。两者都适用于**调用方可证明总任务量受控**的某些场景，例如一次仅提交 8 个独立任务的离线计算；对持续、不可信流量的业务入口，必须有明确接纳上限。使用工厂方法也要理解它所选的实际策略，不用一律禁止。

### 5.4 拒绝策略是业务契约，不是自动重试

换回本节容量3的池，固定 T1–T7 均未结束，提交 T8：

| Handler | 提交者看到什么 | 已排队任务 / T8 |
|---|---|---|
| AbortPolicy（默认） | 抛 RejectedExecutionException；调用者可返回过载错误或有界重试 | T3–T5 保留；T8 未接纳 |
| CallerRunsPolicy | 池未关闭时提交者同步执行 T8；execute 在 T8 返回后才返回 | 队列原样；T8 不占池 Worker，却占提交者 |
| DiscardPolicy | execute 可能正常返回、无异常 | T8 静默未执行 |
| DiscardOldestPolicy | 池未关闭时 poll 掉队头，然后重试 execute；仍可能失败或重复 | 此处 T3 丢失，T8 成功入队后 [T4,T5,T8] |

CallerRuns 的“背压”仅对该提交线程生效。如果 T8 要等待 main 稍后才打开的门闩，会发生循环等待：main 在 execute(T8) 中出不来，无法 countDown；不能用它解决所有负载问题。如果 main 是事件循环或持业务锁，阻塞会传播到其余请求；有多个提交线程时，调用者执行可能使实际并发超过 maximumPoolSize，要单独限制稀缺资源。池已关闭时 CallerRuns 不执行新任务。DiscardOldest 中的“oldest”实际是队头（优先队列可能舍弃最重要的任务），在 SynchronousQueue 没有队头可丢、池仍满时直接重试尤其危险，可能反复递归拒绝。

**更隐蔽的 Future 陷阱：** submit 先包装任务，再用 execute 交给池。如果 handler 不抛异常且不运行或取消 FutureTask，submit 仍可能返回一个永久处于未完成状态的 Future。假设只有 1 个 Worker、容量1，A 占用、B 已排队，submit(C)：

- DiscardPolicy：C 丢失，B 可运行；C 的 get() 可无限等待，即使池都终止了。
- DiscardOldestPolicy：B 丢失、C 进入队列；B 原先的 submit 已返回，等待方不会自动收到取消信号。
- CallerRunsPolicy：C 在调用线程计算完成，可能在 submit 返回时 Future 已完成，但 A、B 并未结束。

除非任务允许丢弃且能感知丢弃，通常使用 Abort 并在边界处理失败；若必须自定义淘汰，应显式向 Future 等待者/业务调用者反馈丢弃，例如 cancel(false) 加失败审计，不能静默移除。对不可丢任务使用持久化工作记录与确认机制，内存池拒绝策略本身没有崩溃重投保障。

### 5.5 可运行实验：不用 sleep 验证状态表和拒绝后的 Future

下面程序将所有接纳的首任务暂停在同一 gate。每次 execute 后立即记录 poolSize/queueSize/ok-or-reject。检查每一行而不靠日志先后判定线程身份；拒绝实验单独使用 TPE(1,1,容量1)，CallerRuns 的第三个任务刻意很短，避免上文演示的循环等待。

保存为 PoolAdmissionDemo.java；有 Java 21 JDK 时运行 `java PoolAdmissionDemo.java`，或先 javac 再 java。

~~~java
import java.util.concurrent.*;
import java.util.*;

class PoolAdmissionDemo {
    static void check(boolean ok, String detail) {
        if (!ok) throw new AssertionError(detail);
    }

    static void test(String name, BlockingQueue<Runnable> queue,
                     String[] expected) throws InterruptedException {
        CountDownLatch gate = new CountDownLatch(1);
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                2, 4, 30, TimeUnit.SECONDS, queue,
                new ThreadPoolExecutor.AbortPolicy());
        try {
            for (int i = 1; i <= 8; i++) {
                String outcome;
                try {
                    pool.execute(() -> {
                        try { gate.await(); }
                        catch (InterruptedException e) {
                            Thread.currentThread().interrupt();
                        }
                    });
                    outcome = "ok";
                } catch (RejectedExecutionException e) {
                    outcome = "reject";
                }
                String state = pool.getPoolSize() + "/" + queue.size() + "/" + outcome;
                check(state.equals(expected[i - 1]), name + " #" + i + " " + state);
                System.out.printf("%s #%d %s%n", name, i, state);
            }
        } finally {
            gate.countDown();
            pool.shutdown();
            if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
                pool.shutdownNow();
                throw new AssertionError("pool did not terminate");
            }
        }
    }

    static void rejection(String kind, RejectedExecutionHandler handler)
            throws Exception {
        CountDownLatch gate = new CountDownLatch(1);
        ThreadPoolExecutor p = new ThreadPoolExecutor(
                1, 1, 30, TimeUnit.SECONDS, new ArrayBlockingQueue<>(1), handler);
        try {
            p.submit(() -> { gate.await(); return "A"; });
            Future<String> b = p.submit(() -> "B");
            Future<String> c = p.submit(() -> Thread.currentThread().getName());
            if (kind.equals("caller")) {
                check(c.get().equals(Thread.currentThread().getName()) && !b.isDone(),
                        "caller should run C synchronously");
            } else if (kind.equals("discard")) {
                check(!c.isDone() && p.getQueue().contains(b), "drop C");
            } else {
                check(!b.isDone() && p.getQueue().contains(c), "drop B");
            }
            gate.countDown();
            p.shutdown();
            check(p.awaitTermination(5, TimeUnit.SECONDS), "termination");
            if (kind.equals("discard")) {
                check(b.get().equals("B") && !c.isDone(), "C remains incomplete");
                c.cancel(false);
            } else if (kind.equals("oldest")) {
                check(c.isDone() && !b.isDone(), "B remains incomplete");
                b.cancel(false);
            }
            System.out.println(kind + " verified");
        } finally {
            gate.countDown();
            p.shutdownNow();
        }
    }

    public static void main(String[] args) throws Exception {
        test("array", new ArrayBlockingQueue<>(3), new String[]{
            "1/0/ok","2/0/ok","2/1/ok","2/2/ok","2/3/ok","3/3/ok","4/3/ok","4/3/reject"});
        test("linked", new LinkedBlockingQueue<>(), new String[]{
            "1/0/ok","2/0/ok","2/1/ok","2/2/ok","2/3/ok","2/4/ok","2/5/ok","2/6/ok"});
        test("handoff", new SynchronousQueue<>(), new String[]{
            "1/0/ok","2/0/ok","3/0/ok","4/0/ok","4/0/reject","4/0/reject","4/0/reject","4/0/reject"});
        rejection("caller", new ThreadPoolExecutor.CallerRunsPolicy());
        rejection("discard", new ThreadPoolExecutor.DiscardPolicy());
        rejection("oldest", new ThreadPoolExecutor.DiscardOldestPolicy());
    }
}
~~~

本次隔离环境使用 OpenJDK 21.0.13.1 源码启动器实际执行，退出码 0，全部 24 个接纳状态断言及 3 组策略断言通过；完整输出如下（字段依次为 Worker 数/队列大小/本次提交结果）：

~~~text
array #1 1/0/ok
array #2 2/0/ok
array #3 2/1/ok
array #4 2/2/ok
array #5 2/3/ok
array #6 3/3/ok
array #7 4/3/ok
array #8 4/3/reject
linked #1 1/0/ok
linked #2 2/0/ok
linked #3 2/1/ok
linked #4 2/2/ok
linked #5 2/3/ok
linked #6 2/4/ok
linked #7 2/5/ok
linked #8 2/6/ok
handoff #1 1/0/ok
handoff #2 2/0/ok
handoff #3 3/0/ok
handoff #4 4/0/ok
handoff #5 4/0/reject
handoff #6 4/0/reject
handoff #7 4/0/reject
handoff #8 4/0/reject
caller verified
discard verified
oldest verified
~~~

这是对一个受控时序、三种队列和三类非抛异常策略的验证，不是证明任意并发调度下获得相同日志，更不是性能 benchmark。队列大小和 Worker 数在一般运行中只是观测快照；本实验通过 gate 防止被观察任务提前退出，且没有其他提交者。

### 5.6 从业务预算推导线程和排队容量，而不是背模板

下面配置片段保留原示例，8、16、64 都是教学值：

~~~java
AtomicInteger sequence = new AtomicInteger();
ThreadFactory factory = task -> {
    Thread t = new Thread(task, "quote-io-" + sequence.incrementAndGet());
    t.setUncaughtExceptionHandler((thread, error) ->
        System.err.println(thread.getName() + ": " + error));
    return t;
};
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    8, 16, 30, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(64), factory,
    new ThreadPoolExecutor.AbortPolicy());
~~~

片段需 import java.util.concurrent.* 与 java.util.concurrent.atomic.AtomicInteger，置于初始化方法，未作为单独程序执行；线程命名便于在 dump 中区分业务池，异常处理器只能观察线程未捕获异常，不能替代 submit/Future 失败处理。应用负责在终止时关闭池。生产日志避免敏感数据并关联任务 ID。

假设 8 核 CPU 配额，任务稳定需要 10ms CPU、90ms 非 CPU 等待，目标使用 80% CPU；粗算 8×0.8×(1+90/10)=64 个并发任务，对应约 640 次/秒的 CPU 预算（6.4 核 / 0.01 CPU 秒）。这是计算模型，不是实测。如果 90ms 等待期间每个任务都持有一条数据库连接，而本服务只有 20 个连接，数据库占用的理想吞吐约 20/0.09=222 次/秒，实际还可能更低；64 个任务同时推进不能突破连接限制，反而使更多任务等连接。应按数据库并发、实际占用时间及 CPU 预算共同选择工作并发，或用独立 Semaphore/连接池约束占用范围。CPU 纯计算任务则从可用核数附近起步，更多线程不能产生额外算力。

假设稳态完成 1000 个任务/秒、已有 10000 个待处理且没有新增任务，清空队列的量级约 10 秒。若外部请求只有 300ms 总预算、平均执行耗时 100ms，理想情况下排队最多分配 200ms，1000×0.2≈200 个任务仅是均匀服务速率下的粗预算，不等于保证 p99。高峰和长尾可让即使 200 也太大；对过截止时间的任务在开始前检查，避免浪费下游；通过真实任务分布压测校准。池隔离（Bulkhead）同理：若报表任务占满同一个池，交易任务连开始机会都没有；将池按资源预算分开可隔离，但要约束总 Worker 与连接数，防止三个独立池各分配 20 条连接而超过全服务 20 条预算。更完整的背压及系统级容量见[后端性能章节](../05-后端性能与可靠性/02-连接池、线程池、批处理与背压.md)。

**本节连续面试练习（非公司真题）：**

- Q：core=2，max=4，队列3，T3 为什么不创建第三个线程？A：已有两个 Worker，到达 core 后先用非阻塞 offer，只有不能入队时才按 max 创建 Worker。T6 绕过已有排队任务直接成为新 Worker 的首任务。
- 追问：队列长度显示 0，是不是不可能发生拒绝？A：不是，例如 SynchronousQueue 始终不存任务，但所有 4 个 Worker 都没在 take，此刻 offer 失败；若已到 max，立即拒绝。即使有容纳空间，关闭期间也可能拒绝。
- 追问：若 core=0、队列很大，还会有 Worker 消费吗？A：在正常创建线程与运行状态下，成功入队后检查 Worker 数为 0，会尝试创建一个没有首任务的 Worker，从队列取；不会必然永久积压。这是 OpenJDK 21 execute 重新检查状态的另一个原因。
- 追问：把 Abort 改为 CallerRuns 就永不丢任务且并发不超过 max？A：都不成立。关闭后它静默丢弃，正常满载时是调用者执行而非池内线程。若调用者持着完成任务所需的锁或承担事件循环，还可能把局部过载传播到系统。
- 追问：submit 正常返回就保证任务最后有结果吗？A：不保证。静默丢弃或移除已排队的任务可能导致 Future 一直未完成；必须设计拒绝反馈、超时/取消及必要的持久化，不能把“无异常”当成“执行成功”。下一节继续区分接纳、Future 完成和外部操作完成。

本单元核验资料（2026-12-22）：[Java SE 21 ThreadPoolExecutor API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)、[Executors 工厂 API](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executors.html)、[OpenJDK 21u ThreadPoolExecutor 实现](https://github.com/openjdk/jdk21u/blob/master/src/java.base/share/classes/java/util/concurrent/ThreadPoolExecutor.java)（实现示例，不作为 Java SE 内部结构保证）。实际实验版本和结果见 5.5。

## 六、Future、异常、超时和中断：取消是一种协作协议

### 6.1 execute与submit的失败出口

execute直接运行Runnable，未捕获异常走线程异常处理路径；submit包装任务并返回Future，get抛ExecutionException时应检查cause。Future成功完成证明任务正常返回，不证明它调用的外部系统没有其他异步失败。

get(timeout)只限制调用者等待，不自动停止任务。超时后可发起cancel(true)，但这只是请求中断，任务可能忽略，外部写也可能已完成。取消成功不等于回滚付款；重试外部副作用需业务幂等键或查询结果，不能仅凭超时判定未执行。

CompletableFuture的组合可把依赖表达清楚，但默认异步执行常涉及公共ForkJoinPool，阻塞工作应评估专用Executor。orTimeout使Future超时完成，不保证底层工作停止；CompletableFuture.cancel的mayInterruptIfRunning也不能当作中断执行线程的承诺。不要把所有Future类型的取消语义混为一谈。

**FutureTask 的结果状态（Java 21 的语义与典型实现）：** Future 是句柄；submit(Callable) 通常创建 FutureTask，Executor 把 RunnableFuture 放给 Worker。结果、异常、取消是不同的终态，不能把 Future.isDone() 当成成功。
| 状态/事件 | Future.get | isDone / isCancelled |
|---|---|---|
| 正在队列或正在计算 | 阻塞；限时版本可能 TimeoutException | false / false |
| 任务 return 42 | 42（Runnable 的 submit 通常为 null 或显式给的结果） | true / false |
| 任务 throw IllegalStateException | ExecutionException，getCause() 是真实异常 | true / false |
| cancel(false) 成功 | CancellationException；已开始的工作可能仍执行 | true / true |
| cancel(true) 成功 | CancellationException；尝试中断执行线程 | true / true |
| get 的调用线程被中断 | InterruptedException，此 Future 状态未必改变 | 不确定 |
完成后 get 可以反复取结果。实现中 FutureTask 保存终态与 outcome 并唤醒等待者，不必反复执行任务。线程池 execute 的普通 Runnable 抛未捕获 RuntimeException，典型 ThreadPoolExecutor Worker 异常退出并由 handler 报错、池可补 Worker；submit 的 FutureTask 则捕获 Throwable 并保存终态，所以同样抛异常时线程可能继续下个任务、UncaughtExceptionHandler 没有日志。afterExecute 若收到 FutureTask，参数 Throwable 可能为null，应检查已完成 Future 的结果/异常（不阻塞未完成任务）。

Scenario：A任务等 gate(1)，main 调 f.get(50ms) 超时，此时 isDone=false；main 打开 gate，A 返回42，再 get 得42。若 main 改为 f.cancel(true) 并成功，等待中的 gate.await 可能抛 InterruptedException；Future 已取消，但任务 catch 中断仍执行外部写是可能的。任务开始前取消成功时不会执行其业务体，但队列中包装对象未必立即删除，直到被领取或清理。若远端付款在 t=70ms 提交，本地 t=50ms get 超时与 t=60ms cancel 并不能撤销事实。重复支付应携带同一个幂等业务键，查权威结果。
**追问：** CompletableFuture.orTimeout(50ms) 可以改变 Future 的完成状态，但不像线程中断那样控制执行载体；默认 async 工作者及组合细节见[03异步章节](03-CompletableFuture、虚拟线程与响应式编程.md)。invokeAll(tasks) 等批次完成，限时版本会取消未完成任务，返回 Future 列表仍需逐个检查异常，而不是认为都成功。ExecutorCompletionService 可按完成顺序获取不同任务结果；若任务1慢、2快，按提交顺序 get(1) 会推迟处理2，completion queue 可先取得2。

### 6.2 正确处理中断

interrupt设置协作取消信号；sleep、wait、BlockingQueue.take等响应中断抛InterruptedException时通常清除标记。当前层能向上抛则传播；不能传播时恢复标记并退出，不能恢复后继续无限工作。

~~~java
try {
    while (!Thread.currentThread().isInterrupted()) {
        Task task = queue.take(); // Task和queue为业务类型与共享队列
        process(task);
    }
} catch (InterruptedException cancelled) {
    Thread.currentThread().interrupt();
    // 退出工作循环；清理资源放finally或try-with-resources
}
~~~

这里是流程片段，process必须自己遵守取消与资源清理约定。Thread.interrupted读取并清除当前线程标记，isInterrupted只读取；误用前者会把取消信号消费掉。监视器获取本身不提供可中断失败出口，显式锁可选择lockInterruptibly。

**标记和异常轨迹：** T 调 Thread.currentThread().interrupt()，isInterrupted()=true；Thread.interrupted() 返回true且清除，下一次 isInterrupted()=false。若 T 在 sleep/take 阻塞时被其他线程 interrupt，操作一般抛 InterruptedException 并清标记；catch 后直接继续循环，上层取消信号丢失。若 T 正持 monitor，interrupt 不释放 monitor，也不能强制抢占纯计算循环；CPU任务需要定期检查，网络I/O还需对应驱动的 timeout/close。资源清理放 finally；如果捕获 InterruptedException 决定转换成应用异常，通常恢复标记。

### 6.3 停机与嵌套任务饥饿

shutdown拒绝新任务并处理已提交任务；shutdownNow尽力中断执行者并返回尚未开始任务，不能保证强制终止。不响应中断的I/O需要客户端超时或资源关闭机制。应用必须等待有限时间、记录未完成状态并决定重投，不能只调用shutdown就声称安全下线。

~~~java
pool.shutdown();
try {
    if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
        java.util.List<Runnable> notStarted = pool.shutdownNow();
        // 按业务要求持久记录/取消notStarted，而不是静默丢弃
        if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
            System.err.println("pool still running");
        }
    }
} catch (InterruptedException cancelled) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
~~~

ExecutorService停机不自动把shutdownNow返回的Future任务全部标为取消，使用者应处理对应句柄与业务状态；示例不提供持久化实现。

若固定池两个工作线程都运行父任务，父任务又向同池提交子任务并阻塞get，子任务只能在队列等空闲线程，形成线程饥饿死锁。它不一定表现为传统监视器死锁。避免同池阻塞依赖，使用组合、不同资源域或改变任务结构；不能只把池从2调成20掩盖无限嵌套。

| Executor 状态（典型 TPE） | execute 新任务 | 已排队/运行任务 |
|---|---|---|
| RUNNING | 按接纳策略处理 | 执行 |
| SHUTDOWN | 拒绝 | 已接纳队列继续执行；空闲者退出 |
| STOP | 拒绝 | 尝试中断运行者、不再处理队列 |
| TIDYING | 拒绝 | Worker=0，执行 terminated hook |
| TERMINATED | 拒绝 | 清理结束，awaitTermination 可返回 true |

例如 core=max=1，A获得Worker，B/C排队。调用 shutdown 时 D被拒绝，A结束后B、C依次被领取，最终终止；调用 shutdownNow 时 B/C若还在队列会被返回，A被请求中断。返回的是未开始任务列表而非执行成功列表；FutureTask 应按策略取消/记录，保证等待者有明确结果。awaitTermination(5s) 超时不会自动做 shutdownNow。getQueue().isEmpty 只表明此刻没有排队者；A可能仍阻塞，甚至马上有新提交。若要等待一批而继续复用池，应跟踪这批 Future、CountDownLatch 或 CompletionService；仅等待池终止才用 shutdown + awaitTermination，Object.wait 不是 ExecutorService 的任务等待方法。

**同池子任务死锁推演：** fixed(2)中 A、B 各占 Worker，再各提交子任务 a、b 并 Future.get，无空闲线程，队列[a,b]；即使队列容量无限仍无法前进。若改为 cached 且正常建线程，a、b 能被其他Worker执行，但无限创建不可接受，尤其大量父任务。可以将依赖转换成完成回调/同步直接运行子任务（不需要独立并行时），或单独子执行器且容量明确；只有在资源依赖无环、总等待有界时才安全。等待链不仅是锁对象，线程池本身也是资源。

## 七、并发容器：选择的是操作语义与读取一致性

### 7.1 ConcurrentHashMap的原子边界

ConcurrentHashMap支持并发读写，不允许null键值，便于区分缺失。它不是给整个Map一把全局锁；现代实现通过不同并发机制协调桶和更新，具体布局属于实现细节。

putIfAbsent、compute、merge可表达单键复合操作。用containsKey再put仍有竞态。computeIfAbsent回调应短小，不能随意递归更新或进行昂贵、不可回滚的外部调用；发生异常、返回null或映射删除后，将来调用仍可能再次计算，不是业务“永远只执行一次”。

Map线程安全不使值对象自动安全：Map<K, ArrayList<V>>中的ArrayList仍需同步或改用不可变值/并发结构。遍历通常弱一致，可见部分并发更新，不是全局快照；size也不适合在并发写时决定严格配额。跨两个键转账需要更高层协议，单键compute不是跨键事务。

**API 状态表：** 初始 map={a:10}。所有操作按表顺序，Integer不可变。
| 调用 | 返回值 | map |
|---|---|---|
| putIfAbsent("a",20) | 10 | {a:10} |
| putIfAbsent("b",5) | null | {a:10,b:5} |
| merge("a",2,Integer::sum) | 12 | {a:12,b:5} |
| computeIfPresent("b",(k,v)->v*2) | 10 | {a:12,b:10} |
| replace("a",10,99) | false | 不变 |
| compute("a",(k,v)->null) | null | {b:10} |
| computeIfAbsent("c",k->null) | null | {b:10} |
两个线程同时 read get("a")=10，再各 put 11，会丢一次更新。改 merge("a",1,Integer::sum)，初始10且两次均成功最终12。computeIfAbsent 用于生成一个映射值，不是业务事件去重；回调抛异常不建立映射，下次会再调用。对 ConcurrentHashMap 的单键原子更新，现代 OpenJDK 使用 CAS 插入空桶、桶级同步等协调非空桶更新，扩容时线程协助迁移；读取通常无锁，不能推导所有键可同时冻结。普通 HashMap 的哈希定位、树化在第一篇；本节关注并发契约。
Map<String,List<String>> 中两个线程同时 `computeIfAbsent("a",k->new ArrayList<>()).add(message)`，只有映射建立原子，不保证 add 原子；有界读多写少可改 CopyOnWriteArrayList，或 compute 中复制并替换不可变 List（O(n)），也可让 per-key 单线程所有。跨键余额 A=100、B=0，先A.compute扣10、再B.compute加10，观察者可看到90+0=90；进程崩溃永久缺第二步。要保护总额需共同锁住两键/数据库事务，并避免外部副作用放进 map 回调。

### 7.2 BlockingQueue与生产消费

有界队列限制积压，但背压取决于操作：offer立即失败，限时offer有限等待，put等待空间或中断；消费poll返回缺失，take等待。生产者应把满队列反馈为限流、等待或明确失败，而不是无限重试占CPU。

入队前对元素的写可见于取得元素的消费者；入队后生产者继续修改同一可变对象，仍可能竞争。可传递不可变任务或移交所有权。队列线程安全也不等于任务可靠：消费者取出后崩溃会丢失内存任务，需持久消息系统与确认机制满足相应可靠性要求。

**队列 API 推演：** 容量2的 ArrayBlockingQueue，add A、put B，当前[A,B]。
| 操作 | 满时/空时行为 | 该场景 |
|---|---|---|
| add(C) | 满抛 IllegalStateException | 队列不变 |
| offer(C) | 满返回false | 队列不变 |
| offer(C,50ms) | 等有限时间 | 无消费者时false |
| put(C) | 等到空间或中断 | main 单线程调用且无消费者会卡住 |
| take() | 空则等 | 消费 A 后[B]，若有等待生产者则可放 C |
| peek/element | peek 空为null；element 空抛 NoSuchElementException | 非空均读头不移除 |
| poll/remove() | poll 空为null；remove 空抛 NoSuchElementException | 非空均移除头 |
| poll(50ms) | 空等有限时间 | 直到有元素或返回null |
队列不允许null，便于区分无元素。ArrayBlockingQueue 使用数组、固定容量；LinkedBlockingQueue 链节点、可设容量；SynchronousQueue 直接交接无容量。更全面对比及背压见第一篇和本章第5节，避免重复线程池调度。若消费者 take 后进程崩溃，队列已经移除任务，没有自动 ACK/重投；持久消息系统需额外的提交协议。

### 7.3 CopyOnWriteArrayList与其他结构

CopyOnWriteArrayList写时复制并发布新数组，迭代者持有旧快照，适合数量有限、读远多于写的监听器名单。它避免遍历与修改互相阻塞，但写入O(n)、瞬时双份数组与旧快照保留会增加内存和GC；修改后已有迭代器不会立即看见新监听器，迭代器也不支持remove。

ConcurrentLinkedQueue适合非阻塞FIFO，容量不受其自身上限保护；不需要等待不等于不需要过载控制。ConcurrentSkipListMap支持并发排序和范围查询，通常比纯哈希查找付出更多结构成本。容器应按顺序、容量、等待、快照与复合更新要求选，而非都换成名字带Concurrent的类。

具体快照：list=[A,B]，T1读取 Iterator i，T2 set(0,C) 再 add(D)，当前 list=[C,B,D]；i仍返回 A,B，新的 iterator 返回 C,B,D。即使 i 创建时没有遍历，快照也固定；但若元素 A 自身是可变对象，它的字段变化仍可被两个快照观察，复制的是引用数组不是深拷贝。监听器列表100个元素、每秒10次写会复制约1000个引用/秒（仅量级，实际随操作）；若每秒10000次写则约100万引用/秒并产生大量数组，优先其他方案。ConcurrentLinkedQueue 的 size 在并发扫描时可能昂贵且不准确；若严格限制100个任务，使用有界队列而不是 if(size<100) offer。ConcurrentSkipListMap 可 floorEntry/ceilingEntry/range 查询但范围遍历非全局一致快照。

## 八、同步工具与上下文：限制资源、等待完成和隔离身份

### 8.1 Semaphore：用许可而不是线程数限制真正稀缺的资源

Semaphore（信号量）内部维护可用许可（permit）计数，而不是一个必须由同一线程解锁的所有者。构造 `new Semaphore(2)` 表示初始两个许可，默认非公平；`new Semaphore(2,true)` 启用公平获取，公平性按获取方法内部排队点而不是方法调用的墙钟顺序，且无超时的 tryAcquire 不遵循公平设置。Java 允许负的初始许可数，表示需要先有足够 release 才能获取；与 CountDownLatch 的负数构造异常不同。

| API | 结果与等待条件 |
|---|---|
| acquire() / acquire(n) | 取得全部要求许可才返回；不足则等待，可中断 |
| acquireUninterruptibly() | 等待许可，不以 InterruptedException 退出；中断标记仍会保留 |
| tryAcquire() / tryAcquire(n) | 立即尝试；不足返回 false，不消耗部分许可 |
| tryAcquire(n,time,unit) | 允许限时等待；成功 true，超时 false，中断抛 InterruptedException |
| release() / release(n) | 增加计数并让等待者有机会重新竞争；不验证调用线程是否曾 acquire |
| availablePermits() | 查询当时可用许可，不是为下一次操作预留 |

**Scenario：两个数据库并发许可，三个任务 A/B/C。** 初始 permits=2，所有操作在指定顺序发生。

| 步骤 | 动作 | permits | 后果 |
|---|---|---:|---|
| 1 | A.acquire() | 1 | A 开始数据库调用 |
| 2 | B.acquire() | 0 | B 开始调用 |
| 3 | C.tryAcquire() | 0 | false，C 未获得许可 |
| 4 | A.release() | 1 | A 结束 |
| 5 | C.tryAcquire(2) | 1 | false，不会先扣走1 |
| 6 | C.acquire() | 0 | C 可以调用 |
| 7 | B、C分别release | 2 | 恢复初始配额 |
| 8 | C错误地再 release | 3 | 后续三个任务可能同时进入，配额已被破坏 |

因此不可把 acquire 放在 try 内，再无条件 finally release：若获取时中断，计数会凭空增加。正确模式（教学片段，callSupplier 是业务调用）：

~~~java
if (!permits.tryAcquire(50, TimeUnit.MILLISECONDS)) {
    return unavailable(); // 明确未接纳
}
try {
    return callSupplier(); // 成功、异常都归还许可
} finally {
    permits.release();
}
~~~

Thread A 获取、Thread B 释放在 API 层是允许的；是否有业务授权转移需要自己建立协议。二元 Semaphore(1) 可以实现互斥，但不自动可重入和校验持有者；线程持有唯一 permit 再 acquire 会卡住，而 ReentrantLock 可由同一线程重入。release 之前的写与另一个线程成功 acquire 后的操作有相应 HB，但两个不同许可的持有者可同时写同一对象，信号量不是多字段并发更新的替代。

如果许可数20、线程数100，20个实际占用依赖、80个仍可能等许可；如果入口无限接纳，等待队列/虚拟线程对象仍会堆积。所有实例各有20许可时，4实例的全局最大是80，不代表共享数据库允许80；必须分配跨实例预算或在权威连接层限制。限流如 100次/秒和并发20是不同维度：20个请求各持续10ms时理想可达2000次/秒，并发上限不自动限制频率。

### 8.2 CountDownLatch：一次性的完成门闩

门闩由计数器和等待者集合组成；表示还有多少次必要的完成事件，而非还有多少线程。OpenJDK 21 用 AQS 共享模式，以 count 表示 state；countDown 原子递减，到零时释放共享等待者。计数不能复位。CountDownLatch(0) 创建即开放；负数构造抛 IllegalArgumentException；到0之后再 countDown 不会变负，也不抛异常。

| 调用 | count > 0 | count = 0 |
|---|---|---|
| await() | 等待；中断抛 InterruptedException | 正常情况下立即返回；中断规则仍适用 |
| await(time,unit) | 计数到零 true；时间耗尽 false；中断抛异常 | 通常直接 true |
| countDown() | 减1，到0开放等待者 | 无效果 |
| getCount() | 当前计数快照 | 0 |

**Scenario：两个任务分别填不同槽，主线程汇总。** 初始 int[] values={0,0}、done=2。T1 写 values[0]=100，再 countDown（2→1）；T2 写 values[1]=200，再 countDown（1→0）。主线程仅在 done.await 成功后读两个槽，必为100、200，和为300，因为两次有效 countDown 前的写 HB 成功 await 后的读。两个任务写独立数组索引，无共享增量竞态；不需要把数组元素改为 volatile。若 T2 先 countDown 再写，主线程可能读到0；若 await(timeout) 返回 false，则不能用门闩证明尚未发布值可见。超时不减计数，也不会取消另一线程。

**为什么以下两个结果不可能都是0？** 初始 x=y=0（普通 int）；T1: x=100; done.countDown(); done.await(); resultA=y; T2: y=200; done.countDown(); done.await(); resultB=x; done=2，两者均成功 await、无后续修改，则只能 (200,100)。两个 countDown 必须均已发生才开放门闩，故双方写都 HB 对方读。若把 await 放在写之前且没有外部 countDown，两个线程会等待而不会读到两个0；若用限时 await 并忽略 false，则原先证明消失，甚至双方都在未写前超时后读0（取决于更改后的代码顺序）。volatile 不能替代协调计数：它保证访问语义而不保证对方已执行写。

**固定线程池为何可能永远等不到零？** pool size=2；任务 A、B 都执行 gate.await()；第三个任务 C 负责 gate.countDown()，此时 gate=1。

~~~text
W1: A 等 gate=0 ─┐
W2: B 等 gate=0 ─┴─ C 才能释放 gate，但 C 在队列
                      C 等 W1/W2 可用
~~~

第三个任务不是第三条线程。CachedThreadPool 若可再建线程，会使 C 运行，此例解除等待；但这是没有严格线程上限的代价，不是普遍修复。更好的结构：main 负责打开启动门、先提交所有独立工作再由非工作线程等待；或不要让同池所有 Worker 同时等待必须由同池执行的任务。若用 countDownLatch 等一批完成，计数应等于预期终止的任务数；任务失败也在 finally countDown，并独立保存异常或 Future；拒绝、取消未开始的任务根本不会进入 finally，调用者必须结算这些任务或终止汇总。门闩只保证指定事件发生，不保证每个任务成功，也不是可随时观察“线程池队列清空”的 API。

### 8.3 CyclicBarrier：让同一组参与者重复进入下一阶段

构造 `new CyclicBarrier(3, action)`，三个参与者都调用 await；前两者等待，第三个执行 action（仅当提供了且一轮成功到达），随后大家继续，下一轮自动复用。await 返回到达序号：第一位2、第二位1、最后一位0；线程返回时调度顺序仍不确定。某一轮 A、B 已到，C 未到；若 A 使用限时 await 并超时，A 收到 TimeoutException，B 收到 BrokenBarrierException；C 后来调用也会遇到 broken。若 action 抛异常，执行 action 的线程收到该异常，其余等待者收到 BrokenBarrierException。reset 会破坏正在等待的一轮并建立新的一轮，不应由任意线程在故障后盲目复位。正常 barrier 的阶段到达前操作通过 barrier action 和成功等待返回形成内存一致性关系。

| 机制 | 控制对象 | 失败与复用 |
|---|---|---|
| Semaphore(2) | 最多两个当前持有许可者，可重复 acquire/release | 获取方超时不消耗许可，错误多释放会扩大并发 |
| CountDownLatch(3) | 三次事件到达后放行所有等待者 | 超时只影响等待者；到0不能复位 |
| CyclicBarrier(3) | 三个参与者每轮互相等齐 | 超时/中断可能破坏本轮；正常自动循环 |
| Future.get | 单个任务的返回/异常/取消 | 可限时、失败可观察，不自动等待任意其他任务 |

选择：初始化时等三个服务各自准备完成用 latch；固定三分片计算完第1轮才允许第2轮用 barrier；第三方API最多两个并发调用用 semaphore。独立HTTP请求通常不该凑齐才能返回。第十三节提供可运行实验含计数、超时、重复 release、barrier 两轮和破坏状态。

**连续追问：** CountDownLatch(-1) 与 Semaphore(-1) 都会抛异常吗？不，前者非法，后者允许以负计数表达许可欠账。若完成事件是第三个排队任务，它为何不运行？Worker 被两个 await 占用，队列不会主动创建线程（Fixed 配置），需要改变依赖图。若任务被拒绝，finally 是否保证 countDown？不会运行，必须由接纳方单独处理。

### 8.4 ThreadLocal 泄漏与跨请求污染

ThreadLocal给每个线程独立值，不是让同一对象自动线程安全。线程池线程活得久，请求结束不remove会让下个任务沿用前个用户/租户身份，这是正确性和安全问题。典型实现中键弱引用不代表值能立刻回收：存活线程内的过期条目可能继续持有值，直到后续清理。

~~~java
try {
    tenantContext.set(tenantId);
    handleRequest();
} finally {
    tenantContext.remove();
}
~~~

以上变量为业务示意。若是可嵌套上下文，内层退出可能需要恢复旧值再由最外层清理，而非一律删除。异步任务可能换线程，ThreadLocal不会自动传过去；应显式捕获必要上下文、在任务边界设置和恢复，且避免把整个请求对象长期挂住。

不要把InheritableThreadLocal当线程池请求传播方案：线程创建时的继承与每次任务提交不是一回事。日志MDC、租户身份和追踪需要共同遵守清理规则。代码只清日志却残留授权身份仍可能串租户。

**可推演泄漏：** 使用单线程池，任务 R1 将 tenantContext.set("A") 后正常返回但没有 remove；同一个 Worker 执行 R2 时未设置上下文，get 返回 "A"。R2 可错误访问 A 的记录；故不仅是内存问题。若 R1 throws 而 finally remove，R2 的 get 默认返回 null。ThreadLocalMap 是线程拥有的表，不是 ThreadLocal 对象维护的全局 Map；OpenJDK 21 典型关系：
~~~text
worker Thread -> ThreadLocalMap -> Entry
                                  weak key -> ThreadLocal
                                  strong value -> tenant/request
~~~
键没有其他强引用时可能被GC，value仍由 Entry 强持有，后续 map 操作可能清理过期条目；不能把这当及时销毁协议。get 可能执行 initialValue，remove 使下一次 get 重新初始化。若外层 A 调内层 B，保存 old=A，设置 B，finally 恢复 A，外层 finally remove；直接内层 remove 会让外层失去 A。例子中 null 代表未设置；若 null 是合法业务值，需要独立的存在性约定。InheritableThreadLocal 在创建子线程时复制父值（默认共享值对象引用），固定池复用旧 Worker 不会在每次提交重做继承；显式上下文传递、按调用边界设置/清理。第十三节单线程池实验可复现相同 Worker 读到前一请求值。

## 九、死锁、饥饿、活锁与竞态：从现象找到等待关系

死锁（Deadlock）是互相等待使参与者无法前进，例如甲持A等B、乙持B等A。对多资源使用统一、稳定的锁顺序；在获取第二把锁失败时释放第一把，必要时限时重试；避免持锁调用网络、数据库或未知回调。缩小临界区不能替代正确锁顺序。

饥饿（Starvation）是部分任务长期得不到资源，可能来自长任务占满池、优先级或不公平竞争；公平锁只影响某种锁竞争，无法修复数据库或线程池饥饿。活锁（Livelock）是线程一直忙着让步或重试却没有业务进展，例如双方同时释放再同时抢；可用随机退避、集中协调或稳定顺序减少同步碰撞。

竞态条件是结果依赖未控制时序。常见反例为“余额检查与扣款分开锁”“并发Map里存普通List”“任务超时后无幂等重试”。修复先写不变量和线性化边界，而不是盲目给每个getter加synchronized。

本地锁只能协调共享同一锁对象的线程。多个服务节点、数据库事务与外部付款要在权威资源上保证条件更新、隔离与幂等；本地锁对进程崩溃也没有恢复协议。把分布式问题错当线程问题，是架构面试的重要扣分点。

**死锁状态与打破条件：** T1 持有 L1，T2 持有 L2；T1等待L2、T2等待L1。持有且等待、互斥、不能强制夺取、循环等待四个条件同时成立。固定所有线程按 L1→L2 顺序获取：T2 若尚未取得L1就不持有L2，环被打破。若两把锁必须动态确定，可按稳定账户ID排序（ID相同只获取一次），而不是用可能碰撞的 hashCode 决定不一致顺序。若使用 tryLock 获取第二把失败，应 finally 释放第一把；同时限时/退避否则同步竞争可能活锁：两线程各拿一把、都失败释放、又同步拿回原锁，CPU忙而余额未改变。随机退避降低概率，不保证单线程有界成功。线程池饥饿例不需要 monitor 环，ThreadMXBean.findDeadlockedThreads 不保证发现任务依赖环。

## 十、虚拟线程：释放等待成本，不放大下游能力

JDK 21正式提供虚拟线程（Virtual Thread），大量任务可在等待兼容阻塞I/O时让出载体线程（Carrier Thread，实际执行Java代码的平台线程）。它减少每任务绑定OS线程的成本，不让CPU代码更快，也不创造数据库连接或第三方配额。

适合大量独立阻塞I/O任务；CPU密集工作仍受核数制约。通常每任务一个虚拟线程，不应为了复用虚拟线程再造固定虚拟线程池；限制稀缺资源应用Semaphore、连接池与入口接纳控制。仅限制数据库执行而允许百万等待任务，仍可能耗尽请求状态内存。

版本边界很重要：JDK 21中，虚拟线程在某些synchronized和native相关阻塞路径可能被固定在载体上（Pinning）；后续JDK已改变监视器相关行为，不能把21的所有限制套在25。Oracle JDK 25指南已不把synchronized列为固定原因，仍说明native方法或外部函数相关固定情形。选择锁仍先看语义、实际JFR证据与目标JDK，不为“虚拟线程必定不能用synchronized”做机械替换。

迁移时核查线程本地大对象、驱动与客户端兼容性、取消超时、连接限制及观测能力；JDK 21传统线程dump对虚拟线程展示与专用dump能力不同，应使用目标JDK支持的工具。结构化并发等API有版本与预览边界，本章不依赖它们实现生产方案。

**资源数字**：教学假设1000个请求，平均每个等待外部调用200ms、计算2ms；平台固定池50，一次最多50个执行，理想仅约50/0.202≈247次/秒；每任务虚拟线程在等待时可释放载体，但如果下游只有50条连接，吞吐仍被50/0.2≈250次/秒约束。若一次启动1000个虚拟线程，950个可能等待许可，内存中的请求、超时计时器仍存在。API `Executors.newVirtualThreadPerTaskExecutor()` 每次任务一个虚拟线程；`Thread.ofVirtual().start(...)` 创建并启动，`isVirtual()` 可判断。不要用固定池复用虚拟线程去控制下游占用，先用 Semaphore 或实际连接池限制资源并在入口限量。JDK24 的 JEP 491 改进 synchronized 导致的 pinning，JDK25指南仍列 native/foreign 调用等限制；不将后续改进套用到JDK21。此处是执行模型边界，完整异步方案见[03章节](03-CompletableFuture、虚拟线程与响应式编程.md)。

## 十一、工程案例：给慢下游加并发，怎样避免拖垮交易

假设报价聚合需要访问三个供应商，每请求截止时间300ms，一个供应商有时阻塞2秒。顺序调用可能超预算，盲目并发可以降低正常端到端等待，却把入口每秒1000请求变成最多3000外部调用，供应商与本地连接可能先耗尽。

先定义结果语义：是否必须三家全到、允许部分报价吗、过期报价能否用、失败是否收费。若允许部分报价，可独立隔离每供应商并发、设置连接/读取超时，按剩余截止时间等待，并在返回后请求取消不再有价值的任务；取消仍不保证远端停止或不收费。

线程池或虚拟线程只是执行模型，入口还需有限接纳、每供应商许可与重试预算。假设某供应商每次平均占用100ms、允许200并发，理想稳定吞吐上界约2000调用/秒，但长尾和失败会降低有效能力；这不是容量承诺，应按真实分布压测。

拒绝应映射为可观察的业务降级或明确失败，不能静默返回全空报价伪成功。监控每供应商排队时间、调用时间、许可占用、超时/拒绝/取消和有效结果比例。资源隔离保护其他供应商，但会增加配置与常驻预算，需要按依赖风险维护。

具体时间线（假设三个供应商可以独立查询，业务允许2家返回）：t=0同时发 A/B/C，A在80ms返回，B在120ms返回，C阻塞2000ms；如果2家已足够，可在120ms结束，不需等到300；若需等待第三家但允许截止时部分结果，在300ms返回A/B并标记C超时、请求取消，剩余调用仍可能在远端继续。若C每秒1000次且持续2s，所需同时占用约2000；给C最多200许可，则稳定理想约100次/秒，另900次/秒应快速拒绝/降级，而不是在同一池排队直到客户端超时；A/B的配额不能被C借走。若业务必须三家全到，部分结果不能伪装成完整成功，需返回明确定义的失败。用相同请求ID和下游幂等标识跟踪未知结果；不自动重试加剧C过载。

## 十二、排障与性能验证：dump、JFR和指标如何互证

### 12.1 先看症状，再找资源链

先分清CPU高、延迟高、吞吐降还是内存涨。记录池active/pool size、队列长度与最老等待时间、完成率、拒绝、超时、下游连接等待。active只是线程在执行任务，不证明在有效工作，可能都阻塞在一个外部调用。

Thread Dump（线程转储）看多次快照中的线程栈和锁拥有者：大量线程等同一锁，查持有者；大量线程等Future，追子任务是否还在同池队列；都在套接字读取，核查客户端超时和下游。一次WAITING可能完全正常，不应直接杀进程。

JFR（Java Flight Recorder）以事件方式观察执行、锁竞争、分配和阻塞等，结合目标JDK事件及采样配置分析。不要凭“没看到事件”断言无竞争，阈值和采样可能遗漏。CPU忙的CAS自旋可能表现为热点代码而非锁等待，需结合栈与CPU采样。

**排障 Scenario（假设指标）：** 池 core=max=8、queue=100，连续三次快照 poolSize=8/active=8/queue=100，完成数每秒0，CPU总利用率10%，拒绝持续升高。不要先加CPU。看三次 dump：
~~~text
quote-1..8: WAITING -> FutureTask.get -> ParentTask.call
queue: 100 child tasks, no remaining worker
~~~
结论是假设父子同池饥饿，不是CPU瓶颈；移除同池同步依赖后验证完成计数增加、队列下降。若线程栈反而都在 Socket.read，父子解释不成立，检查下游调用时间/连接池等待/读超时；若CPU高且栈在CAS重试，查同一热键，考虑分片计数或有界锁等待。常用 JDK 工具命令示意（未在生产进程运行）：jcmd <pid> Thread.print -l（平台线程/锁），jcmd <pid> JFR.start name=conc settings=profile duration=30s filename=conc.jfr，jcmd <pid> Thread.dump_to_file -format=json threads.json（JDK21+按工具帮助确认，便于虚拟线程）。这些是诊断快照/采样，不是每个线程的完整历史。

### 12.2 验证正确性与吞吐是两类工作

正确性先列不变量，如库存非负、同意图最多一次、关闭后无新接纳、上下文不跨租户。用门闩/屏障构造关键交错，验证失败、中断、拒绝与停机，不靠sleep作为唯一同步。

压力测试未发现错误不证明所有交错正确；JMM专门测试可用jcstress，微基准可用JMH，但它们需要正确的场景、预热和结果解释。实际服务压测还要固定请求组合、CPU预算、下游延迟与错误率；不能用空任务基准证明某锁在业务中永远更快。

如果加线程后吞吐不涨而数据库等待变长，应减少并发并修查询/事务或下游容量；若CPU已满，减少重复工作或扩CPU可能有效。优化目标是目标延迟下的有效结果与成本，不是线程数或总尝试次数最大。

## 十三、可复制的正确性实验与阅读结果的方法

下面完整类使用固定线程池、Future结果传播和有界退出验证CAS扣减。保存为CasStockDemo.java，在完整JDK 21执行javac CasStockDemo.java再java CasStockDemo。它只验证这次实验结果，不是对所有交错的形式证明。

~~~java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class CasStockDemo {
    static boolean reserveOne(AtomicInteger stock) {
        for (;;) {
            int old = stock.get();
            if (old <= 0) return false;
            if (stock.compareAndSet(old, old - 1)) return true;
        }
    }
    public static void main(String[] args) throws Exception {
        AtomicInteger stock = new AtomicInteger(1000);
        AtomicInteger accepted = new AtomicInteger();
        ExecutorService pool = Executors.newFixedThreadPool(4);
        List<Future<?>> futures = new ArrayList<>();
        try {
            for (int i = 0; i < 8; i++) {
                futures.add(pool.submit(() -> {
                    for (int attempt = 0; attempt < 500; attempt++) {
                        if (reserveOne(stock)) accepted.incrementAndGet();
                    }
                }));
            }
            for (Future<?> future : futures) future.get(10, TimeUnit.SECONDS);
            if (stock.get() != 0 || accepted.get() != 1000) {
                throw new AssertionError("stock=" + stock + ", accepted=" + accepted);
            }
            System.out.println("remaining=0, accepted=1000");
        } finally {
            pool.shutdownNow();
            if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new IllegalStateException("pool did not terminate");
            }
        }
    }
}
~~~

任务总共尝试4000次，库存初始1000，只有CAS成功者计数，因此期望1000次成功、库存0。Future.get让工作线程异常传到main，也让主线程等待完成后再观察；若仅提交就立即打印，看到部分结果完全可能是主线程没等。

实验只提交8个短任务，所以这里固定池的默认队列有明确实验负载上界，不意味着推荐生产入口无界排队。accepted与stock分别更新，运行中同时读取不能当它们是原子快照；所有任务结束后才验证配套不变量。若模拟任务抛异常，程序应失败而不是吞掉后打印通过。

本轮在隔离 OpenJDK 21.0.13.1 源码启动模式（java CasStockDemo.java）实际运行，输出 remaining=0, accepted=1000，退出码0。第5节 PoolAdmissionDemo 同样复跑通过。下面第二组实验把第六至八节的 API 状态和 ABA、容器语义变成实际断言；保存 ConcurrencyMechanisms.java，使用 Java 21 执行 java ConcurrencyMechanisms.java。

~~~java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.locks.*;
import java.util.*;

class ConcurrencyMechanisms {
    static void check(boolean b) { if (!b) throw new AssertionError(); }
    static void latch() throws Exception {
        CountDownLatch done = new CountDownLatch(2);
        int[] values = new int[2];
        ExecutorService p = Executors.newFixedThreadPool(2);
        try {
            check(!done.await(0, TimeUnit.MILLISECONDS));
            p.submit(() -> { values[0] = 100; done.countDown(); });
            p.submit(() -> { values[1] = 200; done.countDown(); });
            check(done.await(5, TimeUnit.SECONDS));
            check(values[0]+values[1]==300);
            done.countDown();
            check(done.getCount()==0 && done.await(0, TimeUnit.MILLISECONDS));
        } finally { p.shutdownNow(); }
        try { new CountDownLatch(-1); throw new AssertionError(); }
        catch (IllegalArgumentException expected) {}
    }
    static void semaphore() throws Exception {
        Semaphore s = new Semaphore(2);
        s.acquire(2);
        check(s.availablePermits()==0 && !s.tryAcquire());
        s.release();
        check(!s.tryAcquire(2) && s.availablePermits()==1);
        check(s.tryAcquire() && s.availablePermits()==0);
        s.release(2);
        check(s.availablePermits()==2);
        s.release(); // deliberate bug
        check(s.availablePermits()==3);
    }
    static void barrier() throws Exception {
        AtomicInteger cycles = new AtomicInteger();
        CyclicBarrier b = new CyclicBarrier(2, cycles::incrementAndGet);
        ExecutorService p = Executors.newSingleThreadExecutor();
        try {
            for (int i=0;i<2;i++) {
                Future<Integer> other = p.submit(() -> b.await(5, TimeUnit.SECONDS));
                int mine = b.await(5, TimeUnit.SECONDS);
                check(mine + other.get(5,TimeUnit.SECONDS)==1);
            }
            check(cycles.get()==2);
            try { b.await(0, TimeUnit.MILLISECONDS); throw new AssertionError(); }
            catch (TimeoutException expected) {}
            check(b.isBroken());
            try { b.await(); throw new AssertionError(); }
            catch (BrokenBarrierException expected) {}
            b.reset(); check(!b.isBroken());
        } finally { p.shutdownNow(); }
    }
    static void futureAndContext() throws Exception {
        ExecutorService p = Executors.newSingleThreadExecutor();
        CountDownLatch gate = new CountDownLatch(1);
        ThreadLocal<String> local = new ThreadLocal<>();
        try {
            Future<Integer> f = p.submit(() -> { gate.await(); return 42; });
            try { f.get(0,TimeUnit.MILLISECONDS); throw new AssertionError(); }
            catch (TimeoutException expected) { check(!f.isDone()); }
            gate.countDown();
            check(f.get(5,TimeUnit.SECONDS)==42);
            Future<Integer> bad = p.submit(() -> { throw new IllegalStateException("bad"); });
            try { bad.get(5,TimeUnit.SECONDS); throw new AssertionError(); }
            catch (ExecutionException expected) {
                check(expected.getCause() instanceof IllegalStateException);
            }
            p.submit(() -> local.set("tenant-A")).get(5,TimeUnit.SECONDS);
            check(p.submit(local::get).get(5,TimeUnit.SECONDS).equals("tenant-A"));
            p.submit(local::remove).get(5,TimeUnit.SECONDS);
            check(p.submit(local::get).get(5,TimeUnit.SECONDS)==null);
        } finally { gate.countDown(); p.shutdownNow(); }
    }
    static void abaAndContainers() {
        Object a = new Object(), b = new Object();
        AtomicStampedReference<Object> ref = new AtomicStampedReference<>(a,1);
        check(ref.compareAndSet(a,b,1,2));
        check(ref.compareAndSet(b,a,2,3));
        check(!ref.compareAndSet(a,b,1,2));
        ConcurrentHashMap<String,Integer> m = new ConcurrentHashMap<>();
        check(m.putIfAbsent("a",10)==null);
        check(m.putIfAbsent("a",20)==10);
        check(m.merge("a",2,Integer::sum)==12);
        check(m.compute("a",(k,v)->null)==null && !m.containsKey("a"));
        CopyOnWriteArrayList<String> l = new CopyOnWriteArrayList<>(List.of("A","B"));
        Iterator<String> old = l.iterator();
        l.set(0,"C"); l.add("D");
        check(old.next().equals("A") && old.next().equals("B") && !old.hasNext());
        check(l.equals(List.of("C","B","D")));
    }
    public static void main(String[] args) throws Exception {
        latch(); semaphore(); barrier(); futureAndContext(); abaAndContainers();
        System.out.println("latch, semaphore, barrier, future, ThreadLocal, ABA, containers: PASS");
    }
}
~~~

实际输出（OpenJDK 21.0.13.1）：

~~~text
latch, semaphore, barrier, future, ThreadLocal, ABA, containers: PASS
~~~

实验只证明给定操作和交错，不证明所有调度的正确性。第1–4、6、8节的独立业务片段用于解释机制，未逐段编译；实际生产压测、虚拟线程与JFR诊断命令未部署运行。

## 十四、面试练习：完整回答与深入追问（非公司真题）

**问：你会怎样保证并发正确？**

“我先确定权威共享状态和必须同时保持的业务不变量。单个JVM库存检查加扣减，可以让所有访问经过同一把锁；单变量简单更新也可用CAS循环。volatile只解决相应可见性和顺序，不能保护count++。跨节点库存要靠数据库条件更新或事务等权威协议，本地锁不够。随后定义超时、取消、重试和崩溃结果，用可控交错测试，并用池指标、线程栈和JFR验证资源竞争。”

**追问：CAS是否总比锁快？**

“不是。短小低冲突时它可避免阻塞，但高冲突下失败重试会争同一缓存行。锁能让等待者休眠，多字段不变量也更容易表达。要比较相同正确性、竞争分布和目标JDK下的业务性能，不把无锁等同零成本。”

**问：如何设计线程池？**

“先区分CPU与阻塞任务，估计计算与等待，再以CPU、下游并发、连接、内存和截止时间限制参数。核心线程、最大线程与队列共同决定接纳顺序，必须说明满了怎么处理。比如有界队列加AbortPolicy，让入口明确降级；还要观测排队/完成/拒绝和安全退出。增加线程不是数据库过载的解法。”

**追问：CallerRunsPolicy不是天然背压吗？**

“它通过占用提交线程减慢生产，但如果提交者是事件循环，可能把所有请求卡住；持锁提交还会延长临界区。池关闭时该策略不运行任务。需要明确提交者身份与可靠性，不能当万能拒绝策略。”

**问：ConcurrentHashMap是否能保证只扣一次钱？**

“它提供单键并发操作，不提供外部付款事务。即便compute回调对当前映射有原子性，外部调用也可能在超时后成功，重试会再次付款。必须用业务幂等、权威状态及对账恢复，不能让内存回调的执行范围冒充端到端恰好一次。”

**追问：Future超时后重试安全吗？**

“get超时只是调用者不再等，任务或远端操作可能继续。先请求取消并记录未知结果，再按幂等键查结果或重试；无法保证幂等的副作用要有专门恢复，不直接当未执行。”

以下补充连续面试练习（非公司真题），每题从给定状态推导：
- **线程状态追问：** A sleep 持有 L、B 请求 L，B是什么状态？BLOCKED，因为B等 monitor，A sleep属于TIMED_WAITING；改成 A 在 L 上 wait 后释放 L，B可进入。B notify 后 A 能马上运行吗？不能，B 尚持 L，A需重获锁。A 同时持另一把锁，wait 会释放吗？不会，只释放等待对象的 monitor。
- **内存模型追问：** A写 data=42 后 volatile ready=true，B读 ready=true 再读 data，必得42（没有其他写）。先写ready再data为什么不保证？HB 只覆盖发布前的操作。把 data/ready 都 volatile 能保证两字段原子快照吗？不能，两次读取之间可写入新状态。
- **同步工具追问：** 两个 Worker 等 latch(1)，第三任务 countDown，为什么不行？门闩等待不释放Worker，第三任务排队；Cached可能增员但有资源代价，应把释放从同池饱和依赖里拆出。若第三任务被拒绝能靠它的 finally 吗？不能，没开始。将 latch 改Semaphore(1) 就能等待三任务完成吗？不能，Semaphore控制许可而非完成事件计数。
- **Semaphore追问：** permit=2，A acquire(2)，B tryAcquire(1) false 后 B release，会怎样？计数变1，尽管A仍持两个；C可开始，实际并发配额被突破。为什么不像ReentrantLock报异常？Semaphore无owner，许可协议由调用方维护。
- **容器追问：** map.computeIfAbsent新建List后两个线程分别add，映射至多一个，为什么仍有问题？原子性只覆盖映射，不覆盖List内部。若用COW，旧迭代器是否看到新元素？不会；元素可变字段仍不保证快照。若每秒写1万次，复制成本可能过高，可用锁或独立队列再评估。
- **停机追问：** shutdown后队列空，任务正在I/O；awaitTermination 1s false，可以认为停止了吗？不能，只是调用者等满1s。shutdownNow 请求中断，外部 I/O 或事务可能继续，要有客户端deadline与结果确认。

## 十五、扫雷自测与完整答案

### 15.1 volatile int count执行count++为什么丢更新？

读、加、写不是一个原子动作，两个线程可读到同一旧值再写同一新值。volatile不合并这三个步骤。改用原子增量、覆盖整个复合操作的同一把锁或单线程归属；若多个变量还需一起一致，单个原子计数也未必足够。

### 15.2 core=2、max=4、队列3，八个一直阻塞的任务会怎样？

前2个由核心线程执行，中间3个排队，第6、7个因入队失败扩到最大4线程，第8个拒绝。前提是之前任务未完成且池正常运行；并发完成和停机会改变结果。不能说先开4线程才排队。

### 15.3 一个ConcurrentHashMap里的ArrayList为什么仍会损坏？

Map只保护映射操作，取出的可变列表仍可能被多个线程同时add。选择每键锁、不可变替换或合适并发值，并明确遍历快照与顺序要求。把容器换Concurrent不会递归保护对象图。

### 15.4 AtomicLong和LongAdder能否用于严格余额？

LongAdder.sum不是并发原子快照，不适合严格条件扣款；AtomicLong也必须用CAS等把检查与扣减合起来。若余额还涉及账目、事务和持久化，两个类都不能直接替代数据库账本。

### 15.5 线程池任务超时为何仍可能产生副作用？

等待超时不等于停止执行，中断也只是协作请求；远端服务可能已提交。需要端到端截止时间、客户端超时、幂等键和结果查询。取消本地Future不意味着撤销已发生付款。

### 15.6 为什么等待Condition要while而非if？

允许虚假唤醒，而且其他线程可在等待者重新拿到锁前消费条件。循环在锁保护下重新验证不变量，不满足继续等待；同时应处理关闭与中断，避免无限等待。

### 15.7 ThreadLocal键是弱引用，为何还会泄漏和串租户？

实现中存活线程仍可能通过条目持有值，键回收不使值立即回收；线程复用还会让未清理值被下一任务读取。用任务边界finally清理或恢复旧上下文，异步传播显式处理，不能只依赖GC。

### 15.8 dump未报告死锁，为什么所有请求仍卡住？

可能是同池父任务等子任务、下游I/O无超时或连接耗尽，不是监视器环。结合队列、Future等待栈、连接池与完成率找到资源依赖；增线程只可能暂缓，不能消除无限依赖。

### 15.9 换虚拟线程能否取消数据库并发上限？

不能。等待线程便宜不代表数据库连接、锁与CPU无限。保留入口接纳和下游许可证，并按目标JDK验证驱动、取消与Pinning。否则只是更便宜地产生更多等待者和更猛烈的连接压力。

### 15.10 CountDownLatch(2) 两次 countDown 前分别写普通数组独立索引，成功 await 后是否需要 volatile？
不需要，门闩建立两次有效 countDown 前写到成功 await 后读的HB。若写在countDown后或超时返回false则不能如此推导。

### 15.11 CyclicBarrier(3) 两个参与者在等，第三个不参与，A限时等待超时，B会一直等吗？
不会因为本轮正常完成而返回；A超时使屏障broken，已经等待的B收到BrokenBarrierException，之后进入者也遇到broken。正常成功一轮才自动进入下一轮，故障需协调所有参与者后重新建立阶段。

### 15.12 线程池提交时 queue.size()==0 能断言所有任务结束吗？
不能，已经取出的Worker任务不在队列内。SynchronousQueue容量0，却可能有4个活跃任务及拒绝；等待指定批次用Future/门闩，关闭整个池才用shutdown+awaitTermination。

## 十六、复习连接与速记

并发正确性来自可证明的状态边界，稳定性来自可解释的资源边界。JMM保证发布与观察；锁和CAS决定状态转移；并发容器提供特定操作契约；线程池与许可证限制工作量；超时、取消和幂等决定失败后能否恢复。这些层次必须一起设计。

速记：volatile不让复合动作原子；同锁保护整个不变量；CAS重试无副作用；LongAdder用于统计；先core再队列再max再拒绝；get超时不停止工作；中断要传播或恢复退出；Map安全不等于值安全；ThreadLocal任务边界清理；虚拟线程不扩下游；dump看等待链，JFR和指标看证据。

## 十七、来源与验证范围

核查日期：2026-12-22（Java SE 21 API、JLS；版本差异参照 JDK25 官方指南）。以下为规范与官方API/指南，供核验，不替代正文。基础语义按Java SE 21；JDK 25只用于说明虚拟线程版本边界，未将实现内部结构当成语言保证。

- [JLS 21，第17章 Threads and Locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)：监视器、内存模型与happens-before。
- [Java SE 21 java.util.concurrent](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html)：任务、队列和同步工具的内存一致性及用途。
- [Java SE 21 ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)：参数、排队与拒绝。
- [Java SE 21 ReentrantLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)：获取、释放、公平性与扩展能力。
- [Java SE 21 CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)：异步执行与取消语义。
- [Java SE 21 LongAdder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html)：统计与sum边界。
- [Java SE 21 atomic包](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/package-summary.html)：单变量原子操作和相关类。
- [JDK 21 Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)及[JDK 25 Virtual Threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)：执行模型、采用与观测边界。

- [Java SE 21 CountDownLatch](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CountDownLatch.html)、[Semaphore](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Semaphore.html)、[CyclicBarrier](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CyclicBarrier.html)：许可、门闩内存一致性、阶段与失败。
- [Java SE 21 AQS](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/AbstractQueuedSynchronizer.html)、[StampedLock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/StampedLock.html)：同步队列、乐观验证。
- [Java SE 21 Future](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Future.html)、[ExecutorService](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)、[ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)、[BlockingQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html)：API 契约。
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)（JDK 24，JDK25官方指南已确认监视器固定行为变化）。

原主题覆盖：JMM三性质、happens-before与volatile；CPU/I/O线程池、队列/工厂/拒绝/指标/退出；synchronized、ReentrantLock、CAS/ABA、自旋、AtomicInteger/LongAdder；三类原有并发容器；死锁/饥饿/活锁/竞态/ThreadLocal；锁顺序、临界区、外部调用和JFR/dump。所有原薄弱章节均已原位整合，面试与自测附解释；三份完整 Java 实验源码实际运行通过（第5与13节）；其余业务片段和线上诊断未运行，验证边界已注明。
