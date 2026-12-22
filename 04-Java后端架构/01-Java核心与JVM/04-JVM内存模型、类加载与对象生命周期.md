# 04. JVM内存模型、类加载与对象生命周期

## 学习目标与版本范围

本章把“对象存在哪里、为什么仍活着、类何时初始化、进程为什么被杀”连成一套可以用于设计与排障的推理。需要区分三个层次：JVMS定义的抽象运行时区域、HotSpot的具体实现、操作系统与容器的内存计量。Java Memory Model（JMM）另行规定并发读写可观察行为，不能用Heap/Stack示意替代。

规范与命令以Java SE 21及HotSpot JDK 21为基线；具体收集器、对象布局、压缩指针、默认参数和诊断命令按目标JVM核实。案例和预算均为教学假设，不代表用户实际项目。目标是能解释机制、辨认证据、提出可验证修复，而不是背一串内存区域名。

## 一、先建立两张地图：规范区域与进程资源

### 1.1 运行时数据区不是固定物理分区图

JVMS定义每线程的程序计数器、JVM栈，以及共享Heap和Method Area等概念。虚拟机实现可选择不同物理布局、垃圾收集和优化方式，因此“Java规定对象头固定多少字节”“方法区一定是某块连续内存”都过于绝对。

程序计数器（pc）用于标识当前线程正在执行的JVM指令位置；执行native方法时其值在规范中未定义。JVM栈保存调用帧（Frame），帧内含局部变量表、操作数栈和动态链接等信息；方法调用入帧、正常或异常返回出帧。异常退出不等于堆对象立即释放。

Native Method Stack（本地方法栈）服务于实现所需的native调用，具体是否以及怎样与平台线程栈结合由实现决定；它不等同于存储所有native对象的内存池。

局部变量表可以保存基本值或对象引用。引用位于某帧，不代表它指向的对象也必定位于栈。HotSpot可以优化掉部分对象分配，规范上的对象语义与最终机器码布局应分开理解。

**推演：一次方法调用如何在帧中工作？** 假设线程 T1 执行以下片段，Counter 初始 n=10，T2 也持有同一个 Counter 引用（此处不并发修改）。这是教学方法片段。

~~~java
static class Counter { int n = 10; }
static int add(int a, int b) { return a + b; }
static int read(Counter c) { return add(c.n, 2); }
~~~

解释器视角的简化指令序列（不是特定编译器反汇编；栈顶在右）：

| 位置 | 当前帧局部变量 | 操作数栈变化 | 动作 |
|---|---|---|---|
| read(c) 入口 | slot0=c | [] | c 引用同一个堆对象 C |
| aload_0; getfield n | slot0=c | [] → [c] → [10] | 通过字段符号引用定位 C.n，取基本值 |
| iconst_2 | slot0=c | [10,2] | 压入常量 |
| invokestatic add | read 暂停，add 的 slot0=10, slot1=2 | add: [] | 参数出调用方操作数栈，进入被调用帧 |
| iload_0; iload_1; iadd | add: 10,2 | [] → [10] → [10,2] → [12] | 整数加法 |
| ireturn | add 出帧，恢复 read | read: [12] | 返回结果交给调用方；read 再返回 12 |

每个线程有自己的当前帧，执行到哪里由自己的 pc 维护。局部变量和操作数栈有 class 文件方法元数据（max_locals、max_stack，单位是 slot）；long/double 在局部变量表占两个 slot，不能把 slot 直接解释成机器地址或固定字节。非 static 方法 slot0 是 this，static 方法 slot0 可是第一个参数。每帧持有其当前方法所属类的运行时常量池引用，用于动态链接。JIT 可把值放入寄存器、内联 add、消除实际帧，结果仍须遵守语义。

改变条件：read(null) 执行 getfield 时抛 NullPointerException，add 未被调用；若 read 无匹配处理器，该帧异常退出，向调用者传播，不会凭空产生返回值。两线程同时执行 read 时帧隔离，但 c 所指对象可能共享；若 T2 修改 n，读取保证需靠 JMM（第八节）。Java 传参始终按值：传 c 是复制引用值，给 read 内的 c 重新赋值不会修改调用者变量，而修改 c.n 会修改双方指向的对象。

### 1.2 规范区域和HotSpot实现如何对应

| 区域/资源 | 主要内容与寿命 | 关键边界 |
|---|---|---|
| Heap（堆） | 对象、数组的运行时存储；由GC管理 | -Xmx只限制堆上限，不限制整个进程 |
| JVM Stack（栈） | 平台线程调用状态、帧和局部值 | 递归深度、线程数及-Xss共同影响资源 |
| Method Area（方法区） | 规范中的类级运行信息、运行时常量池等 | 不应简单等同全部物理元空间 |
| Metaspace（元空间） | HotSpot保存大量类元数据的native内存 | 类加载器生命周期会影响回收 |
| Code Cache（代码缓存） | HotSpot编译后的机器码等 | 不属于Java堆，影响JIT与性能 |
| Native/Direct | 直接缓冲、JNI库及其他native资源 | 不都在堆dump里，也不都由NMT完整统计 |

运行时常量池是每类/接口的符号和常量信息，不等于把所有String对象都放进Metaspace。Class镜像对象、静态字段引用所指对象等与类有关的数据也不意味着全部物理位于元空间。面试应先讲规范职责，再说明实现映射，而非把方法区、元空间、常量池混成同一个词。

**类、实例、常量池的关系。** 以 Account 类含 static int count、static final String LABEL="vip"、实例字段 long id、方法 getId() 为例：

~~~text
HotSpot 类元数据 Account（类名/方法描述符/字段信息/运行时常量池…）
  ↔ 堆上的 java.lang.Class<Account> 镜像（反射所见）
    └─ 静态状态（count；LABEL 引用 → 堆中的 String "vip"）
堆：A {id=1, 类型关联 Account}    B {id=2, 类型关联 Account}
T1 帧：a → A                    T2 帧：b → B
Code Cache：getId 可能被编译成机器码（也可能被内联）
~~~

实例各有 id，不为每个实例复制一份静态字段或方法字节码；同一个运行时类中 count 是共享状态（不保证 count++ 原子）。class 文件 constant_pool 含字面量、类/字段/方法等符号条目；运行时常量池是链接时所用的运行时表示；String.intern() 则返回具有规范化内容的字符串对象引用。三者不是一个表。若执行 new String("vip")，所得实例与字面量的引用身份不同，但 equals 为 true；intern 后和字面量引用相同。字符串去重等优化不改变这些可观察语义。HotSpot JDK8 以 Metaspace 替代 PermGen（JEP 122），不是 Java 规范删除 Method Area；JDK16 Elastic Metaspace（JEP 387）改进返还未使用元空间内存的能力，仍取决于类卸载及分配粒度。

### 1.3 reserved、committed、used与RSS

Reserved是保留虚拟地址范围；Committed是JVM已提交可供使用的内存口径；Used是某区域已用量。RSS（Resident Set Size）反映进程当前驻留物理页，并不等于所有reserved的总和。不同工具对共享页、文件映射、堆内空闲页的统计也有差异。

因此看到预留32GB不等于容器消耗32GB物理内存，堆used降了也不保证RSS立即降。GC回收对象、收集器归还内存、操作系统回收页是不同过程；是否及何时归还依实现、配置和负载而定。

容器cgroup的内存计量又不等于单个JVM RSS：可能含同容器其他进程、文件缓存与内核相关计费项。应按实际cgroup版本与监控口径对齐，不能用“容器减堆used”就精确推断native泄漏。

**数值场景（MiB、假设同一时点）：** Heap reserved=1024，committed=512，used=300；进程 RSS=780。发生收集后 used=180、committed=512、RSS=770。回收了约120 MiB 的堆空间给 JVM 再用，但并没有从 OS 释放120 MiB。下一波再分配100 MiB 可利用已有空闲空间，未必增加 committed。若收集器后续 uncommit 到384 MiB，也不能断言 RSS 精确减少128 MiB（原页面是否驻留、其他分配均会影响差值）。RSS 不是 committed 的简单总和；cgroup 的 memory.current 也可能高于 RSS。

## 二、堆与栈：生命周期和故障方式怎样不同

### 2.1 方法返回为何不一定让对象消失

方法创建List并放入static缓存，方法返回只结束调用帧，缓存仍引用List。反过来，一个方法尚未返回，某局部对象以后不再使用，优化后的可达性判断可能不要求它活到源代码作用域结束。源码大括号不是严格GC时间表。

递归时每次调用都需帧，过深可能StackOverflowError。增大-Xss可以容纳更深调用，但会提高大量平台线程下的栈预算，也不能修复无终止递归。线程数量过多导致无法创建native线程，可能涉及内存、OS线程或进程数限制，并不是“堆再加大就能解决”。

**栈预算推演：** 假设 Linux HotSpot 平台线程 400 个且 -Xss1m，则仅按配置估算的 Java 栈地址空间就约400 MiB（忽略 guard page、OS及JVM内部线程）。实际触碰的页平均若为128 KiB，则这400个线程的相关栈驻留量仅约50 MiB，不是400 MiB。把 -Xss 改为2m，地址空间预算约800 MiB，驻留量取决于调用深度；线程创建限额也仍在。若深度不断增长最终栈溢出，捕获错误后再原样递归仍会失败。更合理的是修递归终止条件、改用迭代，或限制输入深度（显式栈本身也占堆）。不能用固定“最多 N 层”跨机器推断，解释器和优化代码帧大小、平台和参数均不同。

局部引用出帧的具体例子：T1 执行 f() 创建 8 MiB byte[] B；若 f 仅用它计算长度后返回 int，且无外部引用，则 B 不再需要时具备回收条件；若 f 返回 B 并由调用方存入队列，f 出帧只是删除一条根路径，队列路径仍活着；若 f 仍在执行但 B 最后一次使用已经结束，JIT 的活性分析可使其更早具备回收条件。这里没有规定回收时刻。

### 2.2 虚拟线程不要套平台线程栈乘法

在HotSpot虚拟线程实现中，挂起状态的栈可由堆中的栈块承载，载体平台线程仍有自己的栈。不能把每个虚拟线程都机械按完整-Xss承诺量乘一遍，也不能说虚拟线程没有栈或没有堆成本。

大量等待请求会保留参数、上下文和缓冲，虚拟线程降低OS线程成本，却可能让更多对象同时存活。内存预算仍须看在途任务与真实对象，而不只看平台线程数。

例如 5000 个虚拟线程等待，每个请求仍强引用 32 KiB 输入，则仅请求输入就有 5000×32 KiB≈156.25 MiB（另计栈块、对象头、上下文与其他缓冲）。把等待数增加10倍，输入存量也增加10倍，不能称为“线程免费”。用信号量限制跨 I/O 待处理请求或限制输入大小时，才实际约束活对象数；线程模型比较详见 [03 异步与虚拟线程](03-CompletableFuture、虚拟线程与响应式编程.md)。

## 三、对象从new到可回收：机制、优化与观察边界

### 3.1 创建顺序与构造期间逸出

对象创建涉及确定类、所需初始化、分配空间、字段默认值及实例初始化/构造器等语义。字段先有默认零值、null、false，再按规定执行初始化和构造逻辑；不能假设构造器一开始所有业务字段都已赋值完成。

构造器调用可重写方法，子类字段可能尚未初始化；构造期间把this注册到其他线程可使外部观察到未完整状态。构造完成后的安全发布与final字段初始化语义都需要尊重边界，不能把new返回的引用随意无同步共享。

**实例初始化顺序实验（完整可运行，见第十二节验证记录）：**

~~~java
class ConstructionDemo {
    static class Base {
        Base() { System.out.println("base sees " + value()); }
        int value() { return -1; }
    }
    static class Child extends Base {
        final int answer = 42;
        int n = 7;
        Child() { System.out.println("child sees " + n); }
        @Override int value() { return n; }
    }
    public static void main(String[] args) {
        Child c = new Child();
        System.out.println("done=" + c.value() + ", final=" + c.answer);
    }
}
~~~

推演：为 Child 分配整个实例（含 Base 字段），所有实例字段默认值；Child 构造器隐式 super()，执行 Base 初始化与构造器；Base.value 的调用按实际接收者动态派发到 Child.value，所以返回 n 的默认值0；Base 返回后才执行 Child 的字段初始化与构造器体，n=7。输出 base sees 0 → child sees 7 → done=7, final=42。若 Base 改调 private 或 final 方法并使用自己的已初始化字段，就消除了这个覆盖调用路径。final 也不意味着在超类构造器执行时子类所有字段已经初始化。若构造器抛出异常，调用者的 new 表达式不正常返回；若此前把 this 放入全局容器，则部分构造对象仍可被引用，不能把失败构造等同于自动撤销副作用。

### 3.2 分配快路径、TLAB与大对象

HotSpot常用指针推进等快速分配方式；TLAB（Thread-Local Allocation Buffer）是从堆中划给线程的分配缓冲，减少多个线程争同一分配指针。TLAB仍是堆，不是线程私有的GC免管区，也不使对象只能被该线程访问。

对象布局通常含头部、字段/数组内容与对齐填充，但具体字节数受JDK、压缩指针、对齐和类结构影响。估算容量应测目标配置下实际大小及保留路径，不能只加字段声明大小。

“对象通常在Eden分配”是对某些分代收集器正常路径的概括。以JDK21 G1为例，堆按Region组织，年轻代和老年代是角色集合；较大Humongous对象有特殊分配路径，不能承诺每个对象都走Eden→Survivor→Old。其他收集器的布局与晋升语义也可能不同。

**TLAB 具体推演（简化地址，不是实际 VM 布局）。** T1 TLAB [1000,1128)，top=1000；T2 有独立区域。T1 分配已对齐的32 B 对象 A，top 变1032；分配64 B B 后 top=1096；下一项48 B 需要 top+48=1144 > end，无法走当前缓冲快路径。HotSpot 会根据策略选择重填 TLAB、放弃剩余空间或在 TLAB 外分配等慢路径；未必立刻 GC。线程发布 A 给 T2 后 A 仍是普通共享堆对象，其所有权与分配缓冲归属无关。-XX:-UseTLAB（HotSpot 实验开关）可关闭此类线程本地分配优化，不意味着对象就不能分配或必然每次触发GC。

布局算例：仅以 HotSpot JDK21 64 位、传统对象头、压缩类指针/普通引用均开启、8 字节对齐为假设，byte[10] 的典型头含8字节 mark word、4字节类指针、4字节数组长度，再加10个字节元素，26向上对齐为32 B。byte[17] 则33向上对齐为40 B。这里的 mark word 可承载锁/身份哈希/年龄等实现状态，字段布局可重排；不同 JVM/头部方案不保证这些数值。Object[] 存的是引用槽，不含每个目标对象的完整大小。若 -XX:G1HeapRegionSize=1m，按对象总对齐大小达到半个 region 即 humongous（JDK21 G1），例如 600 KiB 字节数组加头会占至少一个完整 region 的 humongous 分配空间，尾部余量不能分配普通对象；更改 region 到2 MiB 同一数组不达到该阈值。不要只根据数组 payload 判定精确边界。

### 3.3 存活、晋升与分配压力

分代思想利用许多对象寿命短这一常见分布。年轻对象经过收集后仍可达，可能复制到Survivor或晋升老年代；年龄、空间与收集器策略影响路径，晋升阈值不应当语言规范背诵。

大量短命对象可能让GC频繁、CPU升高但存活基线稳定；少量长寿命对象持续被保留可能造成存活基线增长。两者都表现“分配很多”，修复方向却不同：前者看不必要中间对象和缓冲复制，后者看持有者与生命周期。换收集器不能让仍被强引用的无用业务对象自动消失。

假设稳态每秒 1000 请求，每请求创建 200 KiB 临时对象，分配率约195.3 MiB/s。若每次年轻代可容纳约256 MiB新分配（只作粗略模型），约1.31秒就填满；实际触发由 GC策略、TLAB余量等决定。若每请求还有 4 KiB 写入永不移除的历史 Map，每秒净保留约3.91 MiB，10分钟约2.29 GiB；增大年轻代只能降低前一种频次，不能解决后一种保留。反例：若历史 Map 容量上限10000且值不共享，保留值载荷上限约39.1 MiB，仍有 Map 与对象管理开销。GC算法和日志深入见 [05 GC与调优](05-GC算法、内存泄漏、性能分析与JVM调优.md)。

### 3.4 Escape Analysis与标量替换

逃逸分析（Escape Analysis）判断对象是否逃出某个优化范围。如果对象无需作为可观察独立实体存在，JIT可能通过标量替换（Scalar Replacement）把字段拆成计算值，甚至消除整个分配和相关锁。

~~~java
record Point(int x, int y) {}
static int distanceLike(int x, int y) {
    Point p = new Point(x, y);
    return p.x() * p.x() + p.y() * p.y();
}
~~~

这是方法片段；足够优化后可能不再真正分配Point，但是否发生取决于编译、内联和实际使用。不能把“不逃逸”直接说成“JVM必定把对象分配到线程栈”，也不能从一段微基准推导业务中所有new都免费。

若把Point存进共享集合、作为身份对象同步或通过复杂调用暴露，优化条件会改变。性能测试应防常量折叠和无用代码消除，用目标负载的分配事件/Profiler验证，不为凑基准捏造分配次数。

对上例输入 x=3,y=4，未优化版本创建 Point(3,4) 再读取字段，结果25；标量替换后只需 3×3+4×4→25，不再需要可观察实例。返回 Point 给另一方法并不一定阻止优化（若该方法被内联且整体不逃逸）；把 Point 放入会逃出方法的全局集合则会实际保留其引用，除非更大范围优化可证明无可观察效果。-XX:-DoEscapeAnalysis 是 HotSpot 对比实验的开关，不是生产默认建议。上述 Point 片段未作 JIT/性能实验，不能据此断言实际机器码无分配。

## 四、GC Roots与泄漏：业务不再需要不等于不可达

### 4.1 引用图比引用计数更重要

追踪GC从根出发标记可达对象。根的具体集合依实现和时点，常见有线程栈中的活引用、活跃类静态状态关联引用、JNI全局引用等。两个对象互相引用但不从任何根可达，仍可回收；“循环引用必泄漏”是把引用计数直觉错误套用。

通常强可达对象不能作为垃圾回收。这里不能泛化成“任何Reference语义的可达都不会回收”，软/弱/虚引用有专门处理规则。可达性还可能在并发标记与程序运行中变化，不要把一次dump视为整个历史。

**引用图推演：** 假设只考虑强引用，根 R（静态注册表）与根 S（活线程帧）：

~~~text
R → Map → A → B → A
S → C → B
D ↔ E （无根路径）
~~~

| 操作 | 强可达集合（省略根自身） | 结论 |
|---|---|---|
| 初始 | Map,A,B,C | D/E 即使互指也符合回收条件 |
| Map.remove(A) | Map,C,B,A | S→C→B→A 仍在，A/B 不可回收 |
| C.b=null | Map,C | A/B 成环但无根路径，具备回收条件 |
| S出帧，无其他路径 | Map | C也具备条件 |

“具备回收条件”不表示操作当场释放，可能等后续适当收集。反过来如果 R 释放 Map，但 S 还持有 C→B→A，A/B 仍活。找到所有独立根路径是修泄漏的关键。

### 4.2 Strong、Soft、Weak、Phantom与资源关闭

强引用维持普通对象生存；SoftReference可在内存压力相关策略下被清理，但不能据此获得可预测容量和延迟；WeakReference不以普通强保留方式阻止对象回收，适合某些关联表；PhantomReference配合ReferenceQueue用于回收相关通知，其get不返回目标。

弱键容器也有边界：若值通过别的强路径又指回键，可能仍保留；弱引用不是一键修复缓存策略。业务缓存应优先明确上限、过期和失效，不把SoftReference当可靠淘汰算法。

GC释放内存不等于及时关闭文件、套接字、事务或native句柄。优先AutoCloseable和try-with-resources，按协议显式释放。Cleaner等清理机制只适合作兜底，时机无确定保证；finalize已被弃用并朝移除方向演进，不应用来承担业务资源正确性。

Java SE21 引用 API 的具体使用方式：

| 类型 | 仍有更强引用时 | 只有该等级路径时 | 应用观察 |
|---|---|---|---|
| 普通强引用 | 保留对象 | 仍强可达 | 断开所有强路径才可能进一步处理 |
| SoftReference | 不因软引用规则清除 | 收集器可选择清除；抛 OOME 前对软可达对象的软引用有清理保证（不等于避免 OOM） | get() 可返回对象或 null，不能设定淘汰时刻 |
| WeakReference | 不因弱引用规则清除 | GC 确定弱可达后清理相关弱引用；可在之后入队 | get() 可能变 null |
| PhantomReference | 不因虚引用规则清除 | 到虚可达阶段由 GC 清理并可入队（JDK21） | get() 始终 null；通知不提供对象本身 |

初始 Object o=new Object()，WeakReference<Object> w=new WeakReference<>(o,q)，ReferenceQueue<Object> q。o仍被真实使用时 w.get() 返回对象（假定未显式 clear/enqueue）；断开所有强/软路径后，GC 可能清理 w，此后 get() 为 null；q.poll() 可能暂时仍为 null，因为清除与入队并非同一瞬时。q.remove(timeoutMillis) 可等待通知；正超时值到期返回 null，0 表示无限等待，可被中断。需要使用 referent 时只读取一次并存局部变量：Object live=w.get(); if(live!=null) use(live); 不要先判 w.get()!=null 再第二次 get，后者可能已为 null。显式 w.clear() 只清引用，不自动入队；JDK21 w.enqueue() 会清除引用并尝试加入关联队列，是主动操作而非 GC 证据。GC 自动通知前需保持 Reference 对象可达（队列不会替程序强持有所有注册 Reference）。

WeakHashMap 的 key 是弱引用，value 是普通强引用。若 map.put(k,new Value(k)) 且 Value 保存 k，路径 R→map→value→k 仍为强引用，弱键不消失。改为 value 不依赖 k 或只存弱引用才消除该路径，但业务需允许失效。PhantomReference + ReferenceQueue 或 Cleaner 可以通知清理关联 native 资源，清理动作不能强捕获 referent 自身，否则不会进入相应可达状态；显式 close 仍是主路径。涉及 native 句柄、JIT 提前判定不可达的代码必要时使用 Reference.reachabilityFence(owner) 保持 owner 到指定位置（不能代替并发协议）。

### 4.3 常见泄漏链如何成立

无界缓存：存活类的static Map持有每个键和值，访问结束也不删除；监听器：长寿命事件总线持有短寿命页面/会话；ThreadLocal：池线程复用而任务不remove，值可能跨请求保留并串身份；排队任务：队列持有请求体、Future和上下文，过载把临时对象变成长寿命对象。

每条链都要回答谁是owner、何时应释放、上限是什么。把值设null但其他集合仍有引用无效；强制System.gc也无效。修复可能是有界缓存、取消注册、任务finally清理、有限排队或缩小捕获对象，而不是简单调大-Xmx。

| 初始状态及操作 | 仍活的对象/根路径 | 原位修复及反例 |
|---|---|---|
| static Map 无上限；每请求 put 唯一 ID→128 KiB payload，10k请求 | 活类→Map→各值，仅 payload 约1.22 GiB | 上限1000时约125 MiB，不等于总堆；必须实际移除而非仅设置TTL配置 |
| 事件总线注册 listener L，L 捕获 session S（10 MiB），会话结束未注销 | root→总线→L→S | unregister 对应实例并处理已排队回调，否则另一任务仍可能持有 S |
| 池中64个线程，各 ThreadLocal 保存最后处理的 1 MiB 对象 | thread→ThreadLocalMap→Entry.value，约64 MiB | try/finally remove；弱 key 被回收也不保证 value 立即消失，跨请求还可能读到旧上下文 |
| executor 队列 2000 个任务，每个闭包捕获256 KiB | queue→Runnable/Future→payload，约500 MiB | 队列限200个时约50 MiB（另计运行任务、节点等）；拒绝/取消策略必须确实减少持有 |

不是所有长寿命对象都是泄漏；业务要求保留的数据应从容量规划上消化。调 GC 只能回收已经不再需要保留的对象，不能替业务决定缓存淘汰和任务结束。

## 五、类加载：同名不一定是同一个类型

### 5.1 Loading、Linking、Initialization分开理解

Loading找到类的二进制表示并创建对应运行时类型；不要求来源一定是磁盘.class，也可由网络、生成字节码或其他受支持来源提供。Linking包含验证、准备和解析：验证检查合法性与类型安全等；准备分配静态状态并建立初始值；解析把符号引用连接到实际运行时实体。

普通静态字段准备时先有默认值，显式初始化通常在Initialization执行；常量变量的处理有特殊规则，不能说所有static final都等到clinit才赋值。解析可以延迟，规范约束必须保持，但不要把三阶段内部实现说成一次不可拆开的固定时间线。

Initialization执行类初始化方法`<clinit>`，源自静态字段初始化器和静态代码块，顺序受声明与继承规则约束。构造器`<init>`初始化实例，不是`<clinit>`；同类可以有很多实例，但每个运行时类的初始化只会成功完成一次。

**从 class 文件到第一次调用：** 假设 A.run() 调用 B.calc(int)，B 中有 static int counter=5，定义加载器均为 L。

| 阶段 | 对象/状态变化 | 条件变化或失败 |
|---|---|---|
| Loading | L 定位 B 的二进制、定义运行时类型 B@L，形成 Class 镜像并建立运行时常量池 | 找不到显式 loadClass 请求 → ClassNotFoundException；格式不合法可抛 ClassFormatError |
| Verification | 对 class 格式约束、操作数栈与类型等作验证 | 例如指令试图以引用值做整数加法且类型不匹配 → VerifyError；不是业务参数校验 |
| Preparation | 普通静态字段 counter 具有默认 int 值0，尚未执行 "=5" | 默认值并非业务发布成功；不同 Java class 对象各一份静态状态 |
| Resolution | A 对 B.calc:(I)I 的符号引用转为目标运行实体并作访问/链接检查 | 运行时 B 版本删除该方法 → NoSuchMethodError；调用方编译成功仍会链接失败。解析可按需进行 |
| Initialization | 首次主动使用 B 执行其 `<clinit>`，counter=5，成功后可被其他线程正常使用 | 初始化器异常 → erroneous（第六节） |
| Execution | invokestatic 进入 B.calc 的方法帧 | 后续调用不重复执行类初始化 |

常量变量与普通字段区分：class 文件中 ConstantValue 属性供 VM 在类初始化早期设定常量字段值（JVMS §5.5，在初始化其父类之前），普通 static int 则通常由 `<clinit>` 字节码写入。不能依靠观察普通反射读取到“准备阶段的0”来做实验，因为普通静态反射读取本身可能触发初始化。常量池里的 Methodref 含目标类、方法名、描述符；若 B.calc(int) 改为 calc(long)，旧 A class 文件仍寻找 (I)I，不会重新执行 Java 源码重载选择。修复是部署兼容版本或同时重新编译消费者，不是捕获 NoSuchMethodError 循环重试。

### 5.2 什么操作触发初始化

new实例、调用该类声明的静态方法、读写该类声明的非编译期常量静态字段等主动使用会触发相应初始化；反射某些操作也会触发。引用子类名读取实际由父类声明的静态字段，不能据此断言子类也初始化。

类字面量Foo.class不等于初始化Foo；Class.forName(name)通常触发初始化，带initialize=false与明确加载器的重载可只加载/链接相关处理而不主动初始化；ClassLoader.loadClass通常不主动初始化。数组类型创建也不能简单说成初始化元素类。

常量内联是陷阱：static final int VERSION=1可作为常量变量被调用方内联，读它未必初始化声明类；static final Integer BOXED=1不是同样的编译期常量。更新提供方常量但不重编译消费者，可能仍读取旧内联值。

**触发矩阵：** 假设每行都在新 JVM，Parent 声明 static int x=9、static final int C=7；Child extends Parent，自己声明 static int y=8。父子静态块分别打印 P/C；接口 I 另有 static int z=init()，且未声明 default method。

| 第一条操作 | 初始化输出/结果（假设无其它先行主动使用） | 原因 |
|---|---|---|
| Child.class / new Child[2] | 无 P/C；得到 Class/数组 | 加载或创建数组类不初始化元素类 |
| Class.forName("Child", false, L) | 无 P/C；取得 Class | 不请求初始化 |
| int k=Child.C | 无 P/C；k=7 | 编译期常量，消费者可直接取值 |
| int k=Child.x | P；k=9 | 真正声明字段的 Parent 初始化 |
| int k=Child.y / new Child() | P→C；k=8 或新实例 | Child 主动使用，先初始化父类 |
| Class.forName("Child", true, L) | P→C | 明确请求初始化 |
| I.z | I 对应初始化；不因继承关系初始化所有 superinterfaces | 接口初始化规则与类不同 |

类初始化还要求先初始化相应声明 default method 的超接口（包括规范规定的合成 default 方法情形）；仅 implements 一个没有 default 方法的接口通常不导致接口初始化。反例：Parent 与 Child 的静态块并非每次 new 都打印。常量兼容性：Library.VERSION=1 编译 Consumer 后只替换 Library 为 VERSION=2，原 Consumer 可能继续输出1；改成 static int version() 返回值或重新编译 Consumer 才让调用方观察到新的实现。这是二进制兼容/部署问题，不是 CPU 缓存陈旧。

### 5.3 Parent Delegation的收益与边界

JDK常见加载器包括Bootstrap、Platform、Application及自定义加载器。通常的父优先委派先检查已加载类，再委托父级，父级找不到再由自身查找，帮助避免核心类重复定义和版本混乱；Bootstrap在Java API中常用null表示，不能据此说不存在加载器机制。

父优先是常用ClassLoader策略，不是所有加载场景不可改变的语言铁律。插件或容器可对子包采用子优先隔离，但Java平台命名、安全与模块约束依然存在；不能通过随便写个java.lang.String就替换核心类。

类型身份由二进制名称和定义加载器等运行时规则决定。两个加载器各定义com.example.Plugin，哪怕字节完全相同，也可能不能互相强转；ClassCastException里两边类名一样时，要查加载器而不只查包名。

JDK9+（本章 JDK21）通常层级为 Bootstrap → Platform → Application，箭头表示父到子；调用 loadClass 往父方向委托。JDK8 的 Extension loader 不能原样套到模块化 JDK。父优先算法的示意如下（简化正常路径，不是完整并行加载源码）：

~~~text
loadClass(name, resolve):
  在加载锁下:
    c = findLoadedClass(name)
    若 c 为空:
       先尝试 parent.loadClass(name)（parent=null 时 VM bootstrap）
       若父端找不到 (ClassNotFoundException)，c = findClass(name)
    若 resolve=true，则 resolveClass(c)
    返回 c
~~~

findClass 负责自定义来源的查找，通常调用 defineClass(name, bytes, offset, length)；loadClass 决定查找流程。只覆盖 findClass 可以保留父委派。解析 resolveClass 不等同于初始化。定义加载器（defining loader）真正创建类，发起加载器（initiating loader）可能只是委托；若 L1 与 L2 都委派到同一个父 P，所得 Class 相同。若在一个 L 中再次定义相同二进制名，一般得到 LinkageError，而非“覆盖旧类型”。数组运行时类由 JVM 创建，引用数组的定义加载器随元素类型，故 Plugin@L1[] 与 Plugin@L2[] 也不是同类型。

**实验 LoaderIdentityLab（JDK21，独立临时目录、仅生成一份本地教学 class，结束删除）。** 同一份字节由两个不同定义加载器加载，各有 static count，调用一次分别得到 1 与 1。第二次调用第一个类得到2。使用 Class.cast 证明另一对象不能强转。这里直接 define 目标名用于展示身份，不是生产子优先加载器。

~~~java
import java.nio.file.*;
import javax.tools.ToolProvider;

public class LoaderIdentityLab {
    static class L extends ClassLoader {
        Class<?> define(byte[] bytes) {
            return defineClass("Payload", bytes, 0, bytes.length);
        }
    }
    public static void main(String[] args) throws Exception {
        Path dir = Files.createTempDirectory("loader-lab");
        Path src = dir.resolve("Payload.java"), cls = dir.resolve("Payload.class");
        try {
            Files.writeString(src, "public class Payload { static int n;"
                    + " public static int next(){return ++n;} }");
            var compiler = ToolProvider.getSystemJavaCompiler();
            if (compiler == null) throw new IllegalStateException("need JDK compiler");
            if (compiler.run(null, null, null, "-d", dir.toString(), src.toString()) != 0)
                throw new AssertionError("compile failed");
            byte[] bytes = Files.readAllBytes(cls);
            L l1 = new L(), l2 = new L();
            Class<?> a = l1.define(bytes), b = l2.define(bytes);
            System.out.println("sameName=" + a.getName().equals(b.getName())
                    + ", sameClass=" + (a == b));
            System.out.println("count=" + a.getMethod("next").invoke(null)
                    + "," + b.getMethod("next").invoke(null)
                    + "," + a.getMethod("next").invoke(null));
            Object obj = b.getConstructor().newInstance();
            System.out.println("isInstance=" + a.isInstance(obj));
            try {
                a.cast(obj);
                throw new AssertionError("cast should fail");
            } catch (ClassCastException expected) {
                System.out.println("cast=ClassCastException");
            }
            System.out.println("sharedObjectClass="
                    + (l1.loadClass("java.lang.Object") == l2.loadClass("java.lang.Object")));
        } finally {
            Files.deleteIfExists(cls);
            Files.deleteIfExists(src);
            Files.deleteIfExists(dir);
        }
    }
}
~~~

结果推导：sameName=true 但 sameClass=false；count=1,1,2；isInstance=false；cast=ClassCastException；sharedObjectClass=true。两个 Payload 各自独立初始化；java.lang.Object 经父委派共享。将实现改为两加载器都向一个能加载 Payload 的共同父级委派，就会得到同一个类型与同一份 count。

### 5.4 插件边界如何落地

稳定SPI接口由共同父级加载器定义，各插件加载自己的实现与私有依赖；跨边界传父级可见接口或稳定DTO，而非泄露插件私有类。SPI即Service Provider Interface，用来约定可插拔实现的调用契约。

线程上下文类加载器（TCCL）允许某些框架/服务发现从调用上下文查找实现，解决父级代码需要发现子级实现的问题，但不能把它当所有加载都自动倒置。临时切换TCCL应finally恢复，避免线程池任务影响下一任务及阻止插件卸载。

热加载不同版本需要管理版本隔离、线程、资源与引用图；“新建ClassLoader就完成热部署”忽略了旧版本的生命周期，也可能让类数量与Metaspace不断上涨。

具体设计：宿主 P 定义 interface Transformer { String convert(String input); }；插件 L1 私有依赖 Json v1、L2 私有依赖 Json v2，分别定义实现 Impl@L1、Impl@L2。只要接口解析到 Transformer@P，宿主可通过同一接口调用两个实例；若在子优先名单内错误包含 Transformer，每个插件定义了自己的 Transformer，则即使方法签名相同，宿主强转也失败。把契约包设为父优先，隔离名单只含插件实现及冲突依赖；跨边界只传 JDK/父级共有类。若只为进程内版本兼容且插件不可信，加载器本身不是可靠安全沙箱（共享进程资源、线程和权限）；需进程隔离及协议边界。

ServiceLoader.load(Transformer.class) 默认使用当前线程的 TCCL 发现服务；显式 ServiceLoader.load(Transformer.class, loader) 可限定查找加载器，加载器仍需能看见服务接口。插件任务从 TCCL=L1 临时切换 L2，务必 finally 恢复原值；Thread.currentThread().getContextClassLoader()/setContextClassLoader() 操作的是发起服务查找用的上下文，而非改变已定义的类身份。长期缓存 ServiceLoader 或其返回实例也可能保留插件（见第七节）。

## 六、类初始化的同步、失败与死锁

### 6.1 初始化为何能提供安全发布

类初始化有同步过程，其他线程主动使用时需要等待相应初始化完成，完成后的静态状态具备规定的可见性。因此按需持有者（Holder）模式可用于懒加载单例，但它只保障实例的初始化发布，不使实例以后任意可变操作都线程安全。

~~~java
final class ClientRegistry {
    private static class Holder {
        static final ClientRegistry INSTANCE = new ClientRegistry();
    }
    static ClientRegistry instance() { return Holder.INSTANCE; }
}
~~~

第一次访问Holder.INSTANCE触发Holder初始化。若构造器连接远端并长期阻塞，所有等待者都受影响；懒加载也把首次成本转嫁到请求，不一定优于受控启动与预热。

初始化是一套每个运行时类独立的状态机（JLS §12.4.2）。不是从 `<clinit>` 开始到结束一直持有普通 Java synchronized 锁；VM 通过对应的初始化锁与状态协调等待、释放再执行初始化。以下是语义级推演：

~~~text
未初始化 --T1获得初始化资格--> INITIALIZING(owner=T1)
  T1自身递归请求同一类：正常返回，不重复初始化
  T2主动请求：等待T1完成，醒来重新检查状态
  成功 → INITIALIZED，通知等待者，T2继续
  失败 → ERRONEOUS，通知等待者，T2得到NoClassDefFoundError
~~~

假设 Holder.INSTANCE 需要构造 200 ms（教学时长）：t=0 T1 读取 Holder.INSTANCE，t=10ms T2 读取，T2 等至 T1 成功完成才可正常得到同一实例；不允许 T2 从普通访问看到还处于默认 null 的 Holder.INSTANCE。若初始化内部同一线程递归访问自身或相互依赖的类，则可观察尚未写入的默认值，不能把“等待其他初始化线程”套到该情况。

~~~java
// 可独立放进测试类中；每次新 JVM 从未初始化状态开始
static class A { static int x = B.y + 1; }
static class B { static int y = A.x + 1; }
~~~

先读 A.x：A.x 初始0；A 开始求 B.y，B 初始化，B 读初始化中的 A.x=0，y=1；返回 A 的表达式，x=2。如果第一次改为读 B.y，则先初始化 B，A读到B.y=0→A.x=1→B.y=2。动态依赖有顺序敏感性，不必出现线程死锁也能得到不同结果；所以别在静态初始化器中互相计算状态。

### 6.2 失败为什么不能靠重复调用静态方法重试

静态初始化抛出某些异常时，首次使用可能看到ExceptionInInitializerError，类进入错误状态；后续同一运行时类的主动使用可能收到NoClassDefFoundError。这不一定是jar缺失，而可能是类早前初始化失败，必须找第一次cause。

异常本身属于Error时包装规则有差异，不能说所有失败一律包装。错误状态不意味着下一次调用自动重跑`<clinit>`。需要可重试连接的业务，应把可失败外部初始化设计成明确状态机或受控组件生命周期，不塞进不可恢复的静态初始化器。

失败类型区分（同一运行时类）：

| 失败阶段 | 示例 | 首次失败观测 | 下一步 |
|---|---|---|---|
| 显式加载找不到 | L.loadClass("Absent") | ClassNotFoundException | 修路径、可见性；不意味着目标类已进入初始化错误 |
| 链接不兼容 | 旧调用者引用被删除方法 | NoSuchMethodError | 修二进制版本，不重复调用 |
| 初始化器抛 RuntimeException | static int x=fail() | ExceptionInInitializerError（cause 是原异常） | 同类后续主动使用 → NoClassDefFoundError |
| 初始化器直接抛 Error（如 AssertionError） | static int x=failError() | 直接传播该 Error | 同类后续主动使用 → NoClassDefFoundError |

上述包装还受资源不足等规范异常边界影响；实验仅测试 RuntimeException 路径。类的错误状态属于特定运行时 Class；新定义加载器可能产生独立新类并重新初始化，但不应当把重建加载器用作普通远端连接重试。正确替代：类静态字段只保存无副作用的配置/工厂，业务 start() 明确区分 NEW/CONNECTING/READY/FAILED；并发请求通过同一个 Future 等待连接结果；失败完成该 Future、按重试预算建立新尝试，而不是把失败永久绑定 Class。

### 6.3 互相等待如何卡住启动

线程甲初始化A并等待B，线程乙初始化B并等待A，可能形成类初始化等待环。静态代码块还可能启动新线程并join，而新线程回调该类静态方法，导致新线程等初始化、初始化线程等join。

避免在`<clinit>`中执行网络调用、复杂锁协议、线程启动与等待。启动依赖用可观察的显式阶段、超时和失败处理管理；加载日志与线程栈可帮助看出谁在初始化谁。类初始化同步不是业务事务，也不替外部副作用提供回滚。

精确等待环场景：T1 已取得 A 初始化资格，T2 已取得 B 初始化资格；A.`<clinit>` 下一条 getstatic B.value，而 B 另一线程未完成 → T1 等 B；B.`<clinit>` 下一条 getstatic A.value → T2 等 A。双方都无法到达正常/异常完成通知点。若换成单线程先初始化 A，递归请求 A 由同线程进入，则不形成这个两线程环，却可能得到上面默认值结果。此处不运行故意永久挂起的死锁实验；可用两个隔离子进程和外部超时研究，但线上排障应保留线程转储与类初始化日志。jcmd Thread.print 中可见初始化等待线索，不保证普通 Java monitor 死锁自动检测能发现所有类初始化依赖环。带外部超时的启动组件能显式报错退出；类初始化等待不是可由任意调用者设置超时的公开API。

## 七、卸载与ClassLoader Leak：为什么重部署后内存不回落

普通类的卸载与其定义类加载器是否可回收紧密相关，具体卸载由收集器与运行时决定。类没有实例并不等于类可卸载；Class对象、加载器及相关引用仍可能被外部持有。也不是每次GC都保证立即卸载全部合格类。

典型链：应用存活池线程的TCCL指向旧插件加载器；父级静态注册表持有旧插件监听器；定时任务捕获插件对象；ThreadLocal值是插件类实例。加载器持有其类及元数据相关结构，外部根使整批旧版本无法释放。

卸载流程需要停止接纳、取消并等待任务、注销监听器/驱动/指标、清理线程本地与TCCL、关闭加载器相关资源并去掉外部引用。URLClassLoader.close释放其打开的文件资源，不等于强制卸载所有类。关闭文件、删除引用和实际GC是不同动作。

诊断要对比重复部署后的加载器数量、类数量、元空间基线及到根路径；类不断新增但同一加载器仍业务存活，可能是动态代理/脚本类无界生成，而不一定是旧加载器泄漏。修复需分清“旧版本留住”还是“现版本无限造类”。

**三次热更新的引用图。** P 是宿主长期存活加载器，插件 v1→v2→v3 每次创建新加载器 L1/L2/L3，各含 5000 个类（假设数量），各自元数据总量假设20 MiB。当前插件只有 L3 应活：

~~~text
活线程 T → contextClassLoader → L1  → classes/镜像
宿主 P → registry → listener@L2 → Class<Impl>@L2 → L2
宿主 P → current → impl@L3 → L3
~~~

若只 L1.close()，T 仍保持 L1；L2 即使没有请求执行，注册表仍持有监听器。三批元数据可能合计60 MiB（另计共享元数据等，不是实测）。修复：把 T 的 TCCL 恢复 P，注销 L2 的 listener 并确认任务已完成，释放跨版本缓存与其他外部路径。旧 L1/L2 加载器和类具备卸载资格后，需目标 JVM 在支持类卸载的 GC 周期处理，不承诺立即减少40 MiB RSS。普通类只有定义加载器可以回收时才有资格卸载；bootstrap 定义的普通类不会如此卸载。JDK21 hidden class 有专门较弱生命周期规则，不应把普通类的规则扩展成全部动态类。

对比证据：连续三次部署若 VM.classloader_stats 看到 L1、L2、L3 同时存在且 retained path 来自 TCCL/注册表，优先修引用。若始终只有 L3，但每次请求生成新代理类且没有复用、ClassLoadingMXBean 的当前已加载类数持续上升，则先检查类生成缓存键（按接口组合复用，而非按 requestId 造类）。ClassLoadingMXBean.getTotalLoadedClassCount() 是累计加载数，本身只能增不能作为泄漏证据；getLoadedClassCount() 当前值与 getUnloadedClassCount() 累计值结合时间线判断。卸载、元空间 uncommit 与 RSS 下降仍是三件事。

## 八、JMM与内存区域：存放位置不能证明并发正确

JMM规定不同线程能观察到哪些读写及顺序。Heap/Stack模型描述运行时数据职责，不能证明一个线程读取共享对象会及时看见最新字段。TLAB分配或“对象在堆上”都不提供业务同步协议。

~~~java
final class Config {
    final int limit;
    Config(int limit) { this.limit = limit; }
}
final class ConfigStore {
    private volatile Config current = new Config(10);
    Config get() { return current; }
    void replace(int limit) { current = new Config(limit); }
}
~~~

完整构造的不可变Config通过volatile引用发布，读者读取引用获得相应可见性；把current改成普通字段后仅靠“在堆中共享”不足。volatile引用也不使它指向的可变集合内部操作原子。

happens-before包括同一锁释放到后续获取、volatile写到后续读、线程启动及完成检测等关系，并可传递。它不是墙钟时间先后；sleep一秒不等于安全发布。final有构造相关保证，但this逃逸或后续可变字段仍要正确同步。容量排障与并发排障可互相影响，却不能用一种图替代另一种证明。

**发布推演：** T1 调用 replace(20) 构造 B；构造及字段写入先于 volatile current=B。T2 若读取该 volatile 写入的 B，则 B.limit=20 是构造后的值。若读取发生在发布之前，则可返回旧 A.limit=10；因此单次 get 返回的是一个完整版本，但不保证所有读者在同一墙钟瞬间切换。同一次业务操作若调用 store.get() 两次，可能第一次取 A、第二次取 B；需要一致版本时先 Config snapshot=store.get()，此后均读 snapshot。若 Config 增加可变 List 并由后台线程直接 add，volatile current 只为引用发布建立顺序，不保证后续 List 操作原子或无数据竞争；应该构造不可变快照再整体替换，或者对内部变更建立独立同步协议。

final 的特殊构造保证在对象正确构造且未提前逸出时成立；即使普通引用传递存在数据竞争，也不能把 final 字段的保证推广到普通字段、引用内容的后续修改或保证读到最新引用。去掉 volatile 不代表必然发生坏读，只是缺少所需同步保证；不要用循环跑一次成功证明正确。完整 JMM、锁和 CAS 推演见 [02 并发机制](02-线程、线程池、锁、CAS与并发容器.md)。

## 九、容器资源预算：-Xmx只是其中一项

### 9.1 预算从峰值和故障场景建立

假设容器limit为2 GiB，教学预算为堆上限1 GiB、Metaspace峰值150 MiB、Code Cache实际提交100 MiB、平台线程栈预计实际占用120 MiB、Direct/其他native峰值350 MiB、其他计费与余量304 MiB，合计2048 MiB。数字只是分类算术，不能直接复制成生产参数，尤其部分项需要用高水位实测。

线程栈reserved与实际驻留不能混加；预算也不能重复统计NMT中已归入其他类别的数据。Xms、Xmx、收集器和页提交策略影响实际峰值；把Xmx设为limit减当前非堆used，会漏掉启动、重建和突发空间。

容器可能在Java堆未到Xmx时被内核杀死。自动按容器大小计算堆的参数也不保证剩余native足够；CPU配额还会影响GC与业务竞争，内存压力和延迟需一起验证。不给所有环境统一“堆必须占75%”的魔法比例。

把预算变成参数决策：假定 -Xmx1024m、-Xms256m，尽管启动堆 committed 可能接近256 MiB，峰值需容许达1024 MiB；若改 -Xms1024m（是否实际驻留受预触页等影响），启动和回收后归还行为可能不同。若目标每进程最大平台线程400个、-Xss1m，则不能直接用400 MiB代替峰值RSS；应测栈实际触页，同时预算极端深调用和 JVM 内部线程。-XX:MaxRAMPercentage 是参与 JVM 堆自动计算的比例参数，不是整个进程内存上限；用 -Xmx 显式指定时不应期望该比例另行限制堆。-XX:+UseContainerSupport 在 HotSpot JDK21 支持的平台上可让 VM 识别容器约束；仍需通过启动日志/VM.flags 验证有效值。cgroup v2 观察 memory.current（当前计费）、memory.max（上限）、memory.events（oom/oom_kill 等事件累计计数），定位该容器实际 cgroup 路径和采样区间，而非盲目读取宿主机根目录。

### 9.2 直接内存、代码缓存与元空间限制

ByteBuffer.allocateDirect在堆外分配主要内容，堆里仍有管理对象；不能只看堆dump中的wrapper浅大小判断真实占用。MaxDirectMemorySize约束相关直接缓冲分配，不是整个native进程内存硬上限，也不限制所有JNI库分配。

MaxMetaspaceSize可限制相关元空间增长，但调大只可能延后类增长故障。Code Cache受编译代码与运行特征影响，满了可能影响编译与性能，不必表现为普通Java heap space错误。限制哪一层，要对应实际增长来源而非同名“内存”都调Xmx。

native分配器碎片、库缓存或映射页也会影响RSS。需要OS证据和目标库统计；NMT与BufferPool指标是局部视角，不应硬凑成一张永远相等的总账。

**ByteBuffer 对象关系与 API 行为：**

~~~text
ByteBuffer.allocate(1024)
  堆 wrapper → byte[1024]
ByteBuffer.allocateDirect(1024)
  堆 wrapper → native 数据区域（1024字节容量）
  slice()/duplicate() → 新视图（各自 position/limit）
                      → 共享底层数据及其生命周期相关引用
~~~

初始 direct buffer position=0, limit=8, capacity=8；put((byte)7) 后 position=1；flip() 后 position=0、limit=1；get() 返回7、position=1；再次 get() 抛 BufferUnderflowException。clear() 恢复 position=0、limit=8，不释放 native 内存，也不保证擦除旧字节。slice 从当前 position 到 limit 创建共享剩余内容的视图；若原缓冲在 offset=2 处是值9，position=2、limit=5，则 slice.capacity()=3，slice.get(0)=9；写入 slice.put(0,(byte)10)，原缓冲 get(2)=10。即使丢弃原变量，视图可能保持底层区域存活。direct 在某些 native I/O 路径可减少中间拷贝，但不是所有 I/O 的零拷贝保证；小而频繁的直接分配本身成本更高，宜通过合理有界池复用，正确归还而非无边界缓存。

**DirectBudgetLab：在独立短生命周期 JVM 内验证直接缓冲上限，而非耗尽宿主机。** 参数固定 -Xmx64m -XX:MaxDirectMemorySize=8m，先保留5 MiB direct、再请求5 MiB direct；已保留容量与新请求之和10 MiB超过上限，无法靠回收仍强可达的第一块来腾出空间，应在第二次请求看到 OOME。下面 catch 仅用于实验，生产不能假定 OOME 后服务安全。用 4 MiB 替代第二块仍超过8 MiB；用 2 MiB 则总容量7 MiB，若其他 direct 容量不挤占即可成功。启动器/其他库也可能用 direct，所以正式实验不要把总量等于限制当作普遍可用。

~~~java
import java.nio.ByteBuffer;
import java.lang.ref.Reference;
import java.lang.management.*;

public class DirectBudgetLab {
    public static void main(String[] args) {
        int mib = 1024 * 1024;
        var pool = ManagementFactory.getPlatformMXBeans(BufferPoolMXBean.class)
                .stream().filter(p -> p.getName().equals("direct")).findFirst().orElseThrow();
        long before = pool.getTotalCapacity();
        ByteBuffer first = ByteBuffer.allocateDirect(5 * mib);
        first.put(0, (byte) 7);
        ByteBuffer view = first.duplicate();
        view.put(0, (byte) 9);
        System.out.println("shared=" + first.get(0));
        System.out.println("direct capacity delta=" + (pool.getTotalCapacity() - before));
        int secondMiB = args.length == 0 ? 5 : Integer.parseInt(args[0]);
        try {
            ByteBuffer second = ByteBuffer.allocateDirect(secondMiB * mib);
            System.out.println("second=" + second.capacity());
            if (secondMiB == 5) throw new AssertionError("expected limit failure");
        } catch (OutOfMemoryError expected) {
            if (secondMiB != 5) throw expected;
            System.out.println("second=OutOfMemoryError");
        } finally {
            Reference.reachabilityFence(view);
            Reference.reachabilityFence(first);
        }
    }
}
~~~

在隔离环境使用源码启动器：
~~~bash
java -Xmx64m -XX:MaxDirectMemorySize=8m DirectBudgetLab.java
java -Xmx64m -XX:MaxDirectMemorySize=8m DirectBudgetLab.java 2
~~~

BufferPoolMXBean.getCount() 与 getTotalCapacity()/getMemoryUsed() 分别估计池的缓冲数、总容量（字节）、实际内存使用估计（可因对齐不同）；不能用 view.capacity 与池总量相加。映射缓冲、第三方 native allocator 或 JNI 分配另有统计边界。这里使用 reachabilityFence 避免编译器在最后一次普通访问后提前让第一块成为可回收对象，而不是要求立即释放它。JDK21 普通直接 ByteBuffer 无通用公开 close()，不要用私有 Cleaner/Unsafe 直接释放还被其他线程或视图使用的区域。

## 十、OOM故障分类：先找发生在哪个资源边界

| 表现 | 优先证据 | 不能直接推导的结论 |
|---|---|---|
| Java heap space | 错误堆栈、GC前后堆占用、heap dump | 不等于一定泄漏，可能请求或存量超预算 |
| Metaspace | 类/加载器数量、元空间趋势、加载路径 | 不一定是堆小，可能动态类或旧加载器保留 |
| Direct buffer memory相关错误 | BufferPool、直接分配栈、native与RSS趋势 | 堆used低不代表进程资源健康 |
| unable to create native thread | 平台线程数、OS/cgroup限制、栈和进程资源 | 不一定Xmx不足，增堆还可能挤占native |
| StackOverflowError | 重复递归栈、调用深度与-Xss | 不应先当成Heap OOM |
| 容器OOMKill/进程被杀 | 容器终止原因、cgroup事件、内核/平台记录 | exit 137单独不能证明OOM，SIGKILL也可人为触发 |

Java抛OutOfMemoryError意味着某分配或资源请求无法满足，并不保证应用仍可安全继续。不要在全局catch(Throwable)后返回伪成功，内存紧张时连日志与恢复动作也可能失败。应按服务故障策略保留最小证据、隔离流量并安全重启，修复原因后验证。

OOMKill可能没有Java异常和堆dump，因为进程被外部强制结束。预先配置HeapDumpOnOutOfMemoryError只覆盖适用的JVM OOM路径，不能当容器被杀后必有证据的承诺；也要有可写目录、足够磁盘和安全访问控制。

**分支诊断案例：** 三台不同 JVM 同样 -Xmx1g，假设在 t0/t1 的实测口径分别如下（教学数据，不是跑分）：

| 现象 | 证据 | 首个诊断动作 |
|---|---|---|
| A: Java heap space | GC 后 used 从300→950 MiB；大量请求仍保留 | dump 找 retained path；若单次请求必须创建>剩余可分配空间也可能失败，不必等到 used 精确=Xmx |
| B: Metaspace | heap GC后300 MiB稳定，类数量与Class分类持续上涨 | 比较 VM.classloader_stats，找旧加载器或无界类生成；调整 -XX:MaxMetaspaceSize 只在合理稳定需求时采用 |
| C: exit137 | heap GC后300 MiB稳定，memory.current 达limit且 memory.events.oom_kill 增1 | 核对 cgroup、direct/native、线程等，别盲加堆；如果 oom_kill 不增加则查其他 SIGKILL 来源 |

若栈过深报 StackOverflowError，线程栈可能显示几十/几百重复方法；若平台线程创建失败但 RSS 仍低，检查 PID/线程数量和 cgroup pids.max、OS 限额，并查看创建线程路径；不是同种 OOM。Code Cache 饱和重点看编译日志、CodeHeap 占用、JIT 是否被暂停/降级；不当作普通 Java heap space。合理的故障证据配置如 -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/secure/path（先确定目录权限、磁盘及故障类型），但不能期待覆盖所有 OOME，更不能覆盖外部 SIGKILL。

## 十一、排障工作流：证据、影响和解释连起来

### 11.1 先留低成本趋势和运行环境

记录JDK构建、收集器、启动参数、容器限制、发布时间、流量与错误起点；对照堆used/committed、GC后存活量、元空间、类数量、线程数、BufferPool、RSS和容器计量。先统一时间与单位，再谈哪个区域增长。

部署后启动预热导致类与代码增长，随后稳定，可能是正常生命周期；相同负载下每次GC后基线仍阶梯上涨则需调查。但“GC后低水位上涨”也不自动证明泄漏，业务活跃集合和缓存预热可能合理扩大，应与业务量、保留策略核对。

### 11.2 Heap Dump、Dominator与到根路径

Heap dump记录对象及引用等快照。Shallow Size是对象自身占用；Retained Size是若移除该对象，按引用支配关系可随之释放的那批对象大小。支配（Dominator）表示从根到目标对象的所有路径都经过某个对象；它适合找集中持有者，但不等于直接“该对象分配了全部内存”。

先看大支配者，再查看Path to GC Roots确认是谁保留；多个独立持有者共享同一对象时，删除其中一个可能无法释放，因此浅大小、保留大小和引用路径要一起看。类直方图只有数量/大小，不能独立回答为什么活着。

例如HashMap节点很多只是症状，需继续查到缓存owner、键基数、TTL是否真的执行、值是否捕获请求上下文。修复后在相同负载/周期重测基线与功能，不以一次手工清空缓存当完成。

dump可能停顿、占磁盘，并含用户数据、密钥和令牌；采集前评估副本与容量、尽量隔离实例，文件按敏感生产数据管理。不要为了诊断把全部副本同时dump导致额外故障。

**Dominator 小图（教学大小均已计自身）：**
~~~text
Root R ─→ Holder H (10 B) ─→ A (100 B) ─→ Shared X (500 B)
       └→ Holder J (20 B) ────────────────→ Shared X
~~~
H 的 shallow=10 B，retained=110 B（H+A，X还有 J 保留）；J shallow=20 B，retained=20 B。若断开 J→X，则 H 支配 X，retained=610 B；若先删除 H，J→X 仍活。公共集合 X 可能很大却未被任何单一业务 holder 独占。工具的 retained set 计算还受 dump 是否含不可达对象与弱引用过滤策略影响；本例仅强引用图。排障不能简单把每个支配者 retained size 加成全堆，也不能只统计 HashMap$Node 数量就归咎 HashMap 实现。

### 11.3 NMT如何使用，为什么不能等同RSS

HotSpot NMT需启动时启用summary或detail，默认不启用；不能靠jcmd在未启用的进程中随时开始完整跟踪。先建立baseline，稍后对比summary.diff，以定位HotSpot分类增长。NMT有开销，级别与开启策略需评估。

~~~text
# 启动配置片段，合并到真实应用命令中
java -XX:NativeMemoryTracking=summary -jar app.jar

# PID替换为目标进程，先确认目标支持哪些命令
jcmd PID help
jcmd PID VM.native_memory baseline
jcmd PID VM.native_memory summary.diff scale=MB
~~~

NMT主要跟踪HotSpot自身相关内存，不覆盖所有第三方native及类库分配，也不能精确代表全部驻留页或CDS映射。若RSS涨而NMT稳定，应继续查native库、映射、分配器和OS计量，而不是宣布“没有native泄漏”。

summary.diff是相对基线差值，不是峰值历史；建立基线过晚可能看不到启动阶段异常，基线期间工作负载变化也会影响解释。

**差分例（教学输出简化）：**

| NMT 分类 | baseline committed MiB | 10分钟后 | diff |
|---|---:|---:|---:|
| Java Heap | 512 | 512 | 0 |
| Class/Metaspace相关（不重复计分类） | 80 | 82 | +2 |
| Thread | 40 | 90 | +50 |
| Code | 50 | 53 | +3 |
| 其他已跟踪 | 100 | 120 | +20 |

合计已跟踪 committed 增75 MiB，同时 RSS 增200 MiB，不能断言差125 MiB就是泄漏：旧已提交页面可能此前没驻留、映射与他方分配未计入、总体采样时点不同。先看线程数是否从100变300及 Thread.print 的重复栈；再看 BufferPool 变化；最后根据权限结合 /proc/PID/smaps_rollup 或 native 库内存指标。用 -XX:NativeMemoryTracking=detail 在下一次受控重启才可获得更细 HotSpot 调用点数据；不能用 jcmd 补录此前未跟踪的分配。若 NMT 从未启用，直接报告该证据缺失而非推测其结果。

### 11.4 jcmd、JFR和GC日志怎样分工

以下为HotSpot JDK21诊断命令示例，先运行目标jcmd help COMMAND核对可用参数与影响。attach需满足进程、权限和命名空间等条件；容器里工具缺失或PID不一致不是JVM必然损坏。

~~~text
jcmd PID VM.flags
jcmd PID GC.heap_info
jcmd PID GC.class_histogram
jcmd PID GC.heap_dump /secure/path/heap.hprof
jcmd PID Thread.print
jcmd PID JFR.start name=memory settings=profile duration=60s filename=/secure/path/memory.jfr
~~~

直方图与dump可能产生明显停顿/GC影响，不能当低成本每秒监控。JFR分配采样、线程、类及GC相关事件帮助还原时间关系，但采样和阈值不提供每个对象的全历史。Thread.print用于平台线程与等待关系，虚拟线程需采用目标版本支持的相应转储工具。

GC日志示例为-Xlog:gc*:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20M，属于HotSpot JDK21统一日志语法，实际路径与轮转容量按环境配置。类加载/卸载可按需用-Xlog:class+load=info,class+unload=info，注意体量；不同时无差别打开所有detail。

GC日志回答何时分配/回收压力高、暂停和回收后基线怎样；heap dump回答当时谁保留对象；NMT和OS指标回答非堆/进程边界。三者相互补充，任何一个都不是万能证据。

操作次序示例：教学故障 t0 发布，t1 RSS/线程数上升，t2 发生错误。先看现有日志和低成本指标；VM.flags确认堆与容器设置，GC.heap_info 查看堆区域，VM.classloader_stats 对比 loader；若堆持续保留，选一已隔离副本采集 dump；若仅 CPU/分配率高、存活基线平稳，应先选短时 JFR 而非反复 dump。按已知现场PID操作（不使用0/模糊匹配所有 JVM），JFR 文件、heap dump 都可能包含敏感信息。JDK21 虚拟线程可使用 jcmd PID Thread.dump_to_file -format=json /secure/path/threads.json（先 check help）；Thread.print 的传统转储不能当所有虚拟线程清单。此处诊断命令为说明/未执行，实验环境没有 jcmd。

## 十二、完整类初始化实验：读出“加载”与“初始化”的区别

保存为 InitLifecycleDemo.java，在 JDK21 执行 java InitLifecycleDemo.java（或 javac 编译后 java InitLifecycleDemo）。实验不依赖 sleep 或 GC 时机：

~~~java
public class InitLifecycleDemo {
    static class Target {
        static final int CONSTANT = 7;
        static int value = init();
        static int init() {
            System.out.println("Target initialized");
            return 9;
        }
    }
    static class Broken {
        static int value = fail();
        static int fail() {
            throw new IllegalStateException("teaching failure");
        }
    }
    public static void main(String[] args) throws Exception {
        System.out.println("constant=" + Target.CONSTANT);
        Class<?> type = Target.class;
        Class.forName(type.getName(), false, type.getClassLoader());
        System.out.println("loaded without initialization");
        System.out.println("value=" + Target.value);

        try {
            System.out.println(Broken.value);
            throw new AssertionError("expected initialization failure");
        } catch (ExceptionInInitializerError first) {
            System.out.println("first=" + first.getCause().getClass().getSimpleName());
        }
        try {
            System.out.println(Broken.value);
            throw new AssertionError("expected erroneous class state");
        } catch (NoClassDefFoundError later) {
            System.out.println("later=NoClassDefFoundError");
        }
    }
}
~~~

期望先输出constant=7和loaded without initialization，再输出Target initialized、value=9；Broken第一次访问包装原IllegalStateException，第二次看到NoClassDefFoundError。原因是常量内联和类字面量不触发Target初始化，value访问触发；Broken进入错误状态后不自动重试。

实验不证明任何特定GC回收时间。不要写“对象设null后System.gc，再断言弱引用一定清空”的不稳定测试，System.gc只是请求而非普遍时限保证。类卸载实验也要结合目标收集器、加载器引用及日志验证，不能用一次sleep当证据。

**本次实际验证（OpenJDK 21.0.13.1，Debian 64-bit，源码启动模式，独立实验环境）**：

| 命令/实验 | 实际输出（顺序） | 结论 |
|---|---|---|
| java ConstructionDemo.java | base sees 0；child sees 7；done=7, final=42 | 超类构造器覆盖派发与子类初始化顺序一致 |
| java LoaderIdentityLab.java | sameName=true, sameClass=false；count=1,1,2；isInstance=false；cast=ClassCastException；sharedObjectClass=true | 使用 JDK 编译器 API 生成同名类字节，独立定义、静态状态隔离、类型不兼容、父委派共享 |
| java InitLifecycleDemo.java | constant=7；loaded without initialization；Target initialized；value=9；first=IllegalStateException；later=NoClassDefFoundError | 触发边界及错误状态符合预期 |
| java -Xmx64m -XX:MaxDirectMemorySize=8m DirectBudgetLab.java | shared=9；direct capacity delta=5242880；second=OutOfMemoryError | 共享数据视图、5 MiB计量差，第二次5 MiB容量超限 |
| 同命令后加参数 2 | shared=9；direct capacity delta=5242880；second=2097152 | 第二次2 MiB在本实验成功 |

五次进程执行均退出码0（预期 OOME/转型失败已捕获）。没有 javac/jcmd 独立命令，但 java 源码启动器和 javax.tools 编译 API 可用。其他代码片段、帧/引用/死锁模型、JIT 标量替换、对象布局、GC/类卸载时机、生产诊断命令、容器 OOMKill 及所有容量/时间数字为规范推导或教学假设，未在该环境做对应实测；不声称存在真实线上故障或性能收益。

## 十三、架构场景：堆稳定但容器反复被杀

教学场景：2 GiB容器、Xmx约1.6 GiB；业务堆GC后稳定，上传并发增加时Pod被杀，没有Java OOM日志。不能因为堆稳定就判监控误报，也不能先把堆加到1.9 GiB。

假设监控确认 memory.max=2048 MiB，memory.events.oom_kill 从0到1；旧基线峰值计费 1500 MiB（其中GC后 heap used 650 MiB，但预算看实际提交/驻留与其他计费）。每个上传额外保留 4 MiB direct 缓冲 + 2 MiB 堆解码和请求状态 + 1 MiB 其他计费，共7 MiB 模型增量。并发从40提升到100，模型峰值分别1780、2200 MiB；后者超limit 152 MiB，解释为什么堆 used 低于Xmx仍被杀。必须用真实 BufferPool、请求并发、线程、库与 cgroup 指标验证这条因果链，而不能把这组教学数字当实测。若 oom_kill 不增且平台 reason 不符，就转查外部 kill 等原因。

为额外保留 200 MiB 安全余量，100个请求上限应先调整为 floor((2048-1500-200)/7)=49。具体做法：入口许可 49 个，在分配缓冲之前 tryAcquire（带限时），未取得返回明确繁忙响应；请求完毕或失败在 finally 归还许可且关闭流/归还池缓冲；排队的任务也不能提前保留大请求体。如果改为流式读取，将 direct 上限从4 MiB降到1 MiB，其余不变，模型增量4 MiB，许可上限变87；若解压后的2 MiB假设在恶意大输入下不成立，就必须另设解码后大小/比例限制，不能仅按压缩文件大小做 admission。若根因是池未归还或插件泄漏，限制并发只延缓故障，还需修复引用/关闭链。降低Xmx或增容只有在峰值各项重新验证后才可采用。

提高副本数也要考虑流量分摊是否均匀、热点、数据库和成本；长远应建立按每在途请求字节与固定JVM开销计算的容量模型，并演练峰值、恢复及dump时的额外空间。可靠性目标、租户隔离和数据安全与内存调优是同一个交付问题。

## 十四、面试练习：按机制连续追问（非公司官方真题）

**问：JVM内存有哪些区域，和容器limit有什么关系？**

“我先区分规范与HotSpot实现。Heap保存对象数组，JVM栈保存调用帧，方法区是类级运行信息的抽象；HotSpot还有元空间、编译代码缓存和各类native/直接内存。Xmx只管堆，不等于进程RSS或cgroup计量。容器预算需加入线程、类元数据、直接缓冲及库分配的峰值和余量，再用目标JDK指标、NMT与OS数据校准。”

**追问：方法里的new是否一定进堆，是否一定产生GC压力？**

“规范按对象语义描述堆，但最终实现可做逃逸分析和标量替换，消除一些分配。不能说所有不逃逸对象必定栈分配，也不能承诺优化总发生。要看内联和实际使用，并用目标负载分配证据验证。”

**问：Java有GC为什么还泄漏？**

“GC按可达性，不按业务需要回收。static缓存、监听器、线程本地、任务队列或旧类加载器可能让不再需要的数据继续强可达。我会用dump的支配树和到根路径找持有者，确认释放时机与上限，而不是只看哪个类数量最多或强制GC。”

**追问：NoClassDefFoundError是否就是jar没放进去？**

“不一定。它也可能是同一个运行时类早先初始化失败后进入错误状态。要找首次ExceptionInInitializerError及cause、类加载日志和加载器身份；不能看到后续错误就反复重启或补jar。”

**问：NMT和RSS为什么对不上？**

“NMT跟踪HotSpot分类，RSS反映驻留页，reserved/committed又是不同口径；第三方native、类库和映射等也不全被NMT覆盖。我会比较同时间趋势与差值，再结合OS及具体库证据，不硬把一份统计当总账。”

**追问：是否应把Metaspace限制取消来解决故障？**

“先看类和加载器是否合理增长。若是预期动态类量大且稳定，可重新预算；若每次重部署保留旧加载器或无限生成类，放开限制只把故障推向容器。要修生命周期、容量上限，并验证卸载和基线。”

### 14.1 API与字节码推演：加载成功为何仍执行失败？

**题（考察运行时类型/链接/初始化）：** A.java 编译时 B.calc(int) 存在。只将 B.jar 升级为仅有 calc(long)，没有重新编译 A。A 执行 Class.forName("B", false, L) 成功后调用 calc(1)，是否自动匹配 long？

**答案：** 不会。A.class 中符号引用包含 B.calc:(I)I，运行时解析按旧描述符，不会重新跑源码的重载选择。链接失败可见 NoSuchMethodError（解析具体时机按 VM 规范约束）。B 被加载不等于 A 的所有方法引用已成功解析，更不等于初始化。应保留兼容重载或重新编译、部署一致依赖。

- 追问：B 仍有 calc(int)，但改为 private？符号引用存在，访问校验不允许时可抛 IllegalAccessError。修复契约可见性，不是加一次 Class.forName。
- 追问：两个类加载器分别定义旧版和新版 B，可以强转接口吗？只有共同定义加载器提供的接口才是同一类型；不同 loader 的同名实现不是同类型。检查双方 Class.getClassLoader()，将 SPI 交给共同父级，隔离实现与私有依赖。
- 追问：为什么不能无条件采用 child-first？可能复制宿主接口/平台依赖而破坏类型一致性；只对明确隔离的包子优先，并遵守平台/模块限制。

### 14.2 并发状态与失败：initialization lock 是否等于业务互斥锁？

**题：** 线程T1初始化 Registry，初始化器先写 count=1，再抛 IllegalStateException。T2此时执行 Registry.get()。两个线程分别可能看到什么？

**答案：** T1 是初始化 owner；T2 主动使用同一运行时类需等待。T1 非 Error 异常由 VM 包装为 ExceptionInInitializerError（资源极端不足等边界另论）；类标为错误状态并通知等待者。T2 收到 NoClassDefFoundError，不会正常执行 get()，也不重新运行初始化。count写入不是事务，其他已经发生的外部副作用不会回滚。

- 追问：T1 初始化时递归调用 Registry.get()？同一线程请求自己的初始化直接通过检查，可能读取已写或仍为默认值的字段；这与 T2 的等待语义不同。
- 追问：改成初始化成功就能让 count++ 线程安全吗？不能；初始化发布保证不扩展到以后任意修改。对计数用 AtomicInteger.incrementAndGet() 或在同一锁下更新。
- 追问：Registry 的远端连接时不时失败怎么办？把连接拿到可失败可重试的显式组件生命周期，静态初始化只建配置/工厂；多个调用者共享一次连接尝试的 Future，失败后按重试预算重新创建尝试，不试图重置 Class 状态。

### 14.3 引用与 GC：移除一条根路径有用吗？

**题：** listener 注销以后 100 MiB session 仍在 dump；图中还有正在等待的 Runnable 捕获同一个 session。为什么 retainer 改了但堆没有下降？

**答案：** 原来有总线和任务两条独立强路径，注销只移除其一。待任务结束/取消且队列实际移除引用后再看所有根路径是否消失。GC 处理时间不确定；即使 used 下降，committed/RSS 也未必同步下降。

- 追问：把总线改成 WeakReference 够吗？任务仍强持有 session，弱引用没有改变那条路。WeakHashMap 的 value 若反向引用 key，还能留住 key。
- 追问：如何区分泄漏与高分配率？同负载下，对比分配采样、GC后基线及持有路径。1000请求/秒×200KiB临时数据约195MiB/s但未必泄漏；每请求4KiB永久保留，10分钟约2.29GiB，即使分配率更低也会耗尽容量。
- 追问：捕获引用释放是否可以替代 close？不能；资源协议要求及时释放文件、socket等，GC回收时机不确定，使用 try-with-resources。

### 14.4 配置推导：heap 上限为何不能解决 Direct Buffer OOM？

**题：** HotSpot JDK21 设置 -Xmx64m -XX:MaxDirectMemorySize=8m，先保留5MiB direct，再申请5MiB。将 -Xmx 改128m 能避免错误吗？（考察实际 API 和资源边界。）

**答案：** 不能由此推出；显式 direct limit 仍是8MiB，5+5=10MiB超过它。GC 不能清理仍强可达的第一块。改第二块2MiB，在其他 direct 容量允许时总7MiB可成功（实验已验证）。扩大堆反而可能侵蚀容器余量。

- 追问：对 first 调 clear() 呢？只重置 buffer position/limit，不释放 native 区域。
- 追问：只保留 duplicate()，原 first 设 null 呢？共享底层空间的视图仍可以使区域存活。不能用原变量不再存在推导已释放。
- 追问：如果是 JNI malloc 呢？MaxDirectMemorySize 不是所有 native 分配的上限；需要库与 OS 指标、NMT 可见边界，不能使用 direct pool 指标代替全部。

### 14.5 架构选型：为何更多线程不是无代价吞吐？

**题：** 2 GiB 固定容器，非上传计费峰值1500MiB，安全余量200MiB，每请求额外7MiB。团队打算用虚拟线程接受100并发。如何决策？

**答案：** 先算 floor((2048-1500-200)/7)=49。虚拟线程减少平台线程资源但不消除 payload，100并发会超过假设上限。许可应在大缓冲分配前获取，失败不无限排队；流式处理若把每请求增量降到4MiB则阈值变87；验证真实峰值与异常请求再调整。若磁盘/下游连接也更少，还需取更小瓶颈上限，不能只按内存允许量接纳。

## 十五、扫雷自测与完整参考答案

### 15.1 Heap/Stack图为什么不能替代JMM？

运行时区域说明数据职责，JMM说明线程能观察哪些读写。共享堆不保证可见性，栈中引用也不意味着对象不共享。需要volatile、锁或并发库等明确发布关系，并解释happens-before，而非靠sleep和“刷新内存”口号。

### 15.2 对象互相引用就不能回收吗？

可以回收，只要整个循环不从GC Roots可达。追踪式GC不靠简单引用数为零判断；应找外部保留链。相反只有一个static引用也足以让巨大对象图存活。

### 15.3 Eden→Survivor→Old是否每个对象必经？

不是。它是某些分代收集器的常见概括，大对象、晋升空间、年龄策略及收集器布局都会改变路径，JIT还可能消除分配。必须说明目标JDK和收集器，不把HotSpot某路径当Java标准。

### 15.4 Class.forName与Foo.class是否都初始化类？

不一样。Foo.class取得类镜像不主动初始化Foo；Class.forName(name)通常会初始化，显式false重载可抑制主动初始化。访问编译期常量也未必触发初始化；测试要用非常量静态字段区分。

### 15.5 同名Plugin为何无法强转为Plugin？

可能由不同定义加载器加载，运行时类型身份不只是类名。检查加载器与模块信息，让跨插件SPI由共同父级定义，避免把插件私有版本泄露到共同接口。仅把jar文件内容比成一样不能证明类型相同。

### 15.6 旧ClassLoader.close了，Metaspace为什么仍涨？

close可释放加载器打开的资源，不强制卸载类；存活线程TCCL、父级注册表、ThreadLocal或任务仍可保留它。需停止任务、注销及移除引用，并通过目标GC日志和加载器趋势验证；也要排查现加载器无限生成新类。

### 15.7 堆dump没有巨大对象，RSS很高，下一步是什么？

先统一dump与RSS时间及单位，核查堆committed、直接缓冲、线程、元空间、代码、native库、映射和cgroup口径。启用NMT的进程可作差分，但NMT不覆盖所有native；不能凭heap dump否定进程内存问题。

### 15.8 exit137能否直接证明OOMKill？

不能。它常表示SIGKILL相关退出，外部人工或平台终止也可能如此。需要容器终止原因、cgroup与内核记录交叉确认；若真OOMKill，JVM可能来不及产生Java异常或dump。

### 15.9 Retained Size最大是否意味着分配最频繁？

不是。它反映引用支配下可随持有者移除而释放的规模，分配频率是时间维度。一个缓存可能只负责保留别处创建的对象；应结合分配采样、到根路径和业务owner判断原因。

### 15.10 把Xmx加大为什么可能让容器更容易死？

堆上限占更多预算，使直接内存、元空间、线程和库分配峰值没有空间，外部cgroup上限仍固定。若原故障不在堆，增加Xmx可能恶化。应根据各层证据做整体预算并限制在途量，不能只调一个参数。

### 15.11 帧、字段与调用：read(null) 会不会调用 add？

不会。在第一节 getfield 指令需要有效对象引用；null 使读取字段直接抛 NullPointerException，尚未执行 invokestatic。异常会按处理器规则传播、帧退出，但其他根引用不受该帧删除的直接影响。

### 15.12 初始 A.x=默认0，B.y=默认0，A.x=B.y+1，B.y=A.x+1。先读 B.y 最终两个值是什么？

A.x=1，B.y=2。B先进入 INITIALIZING，求 A.x 时触发 A；A读正在由同线程初始化的B.y时得到0，因此A.x=1，恢复B初始化得到2。改成先读A.x，结果互换；若两线程同时分别拥有A/B初始化资格，可能形成等待环，而非固定数值。

### 15.13 目标对象有弱引用 w 和一个强引用 owner，w.clear() 后 owner 会变 null 吗？

不会；clear 清的是 Reference 对象封装的 referent 槽，不修改其他强引用变量。w.get() 变 null；clear 本身不意味着入队、不意味着 GC 已发生。若需要验证通知，检查 ReferenceQueue 并区分 explicit enqueue 与 GC；owner 仍强可达时不能仅凭 queue 通知证明对象死了。

### 15.14 TLAB剩32B，下一对象48B；是否一定 Full GC？

不一定。当前 TLAB 快路径失败，VM可调整缓冲或在外部区域分配；只有整体分配资源不足、收集器策略等条件满足才可能进入相应收集。TLAB只优化分配竞争，不定义 GC 触发时刻。

### 15.15 两个加载器都 loadClass("java.lang.Object") 为何通常同 Class？分别 define Payload 呢？

Object 经父委派由 bootstrap 定义，两个发起加载器共享同一运行时类型。Payload 若由两个加载器分别 define，即使字节相同也有独立身份，静态状态隔离、跨类型 cast 失败。同一个加载器重复 define 同名类也不是替换，而是链接错误。

### 15.16 一个5MiB direct buffer 创建10个 duplicate()，能否按55MiB计算 native payload？

通常不能。duplicate 创建共享数据视图，各有游标状态，但不复制底层5MiB数据。要统计真实分配池容量与所有持有路径，别重复计量；若改成另外十次 allocateDirect(5MiB)，才是另外十块内容空间（在上限及资源允许时）。

## 十六、复习连接与速记

对象的生命周期受“分配优化、可达关系、收集器与资源关闭”共同影响；类的生命周期受“定义加载器、初始化状态和外部引用”影响；进程生存则受全部native及容器计费边界限制。三条链连起来，才能解释堆低却被杀、热部署元空间涨、类存在却初始化失败等现象。

速记：规范不等于HotSpot布局；Xmx不等于RSS；TLAB仍在堆；标量替换不等于承诺栈分配；GC看可达不是业务需要；资源要显式关；类身份看定义加载器；加载不等于初始化；初始化失败找第一次cause；dump找持有者、NMT看局部native趋势、OS看进程边界。

## 十七、来源与验证范围

V2 核查日期：2026-12-22。规范部分按Java SE21；HotSpot参数、G1路径和诊断命令限定JDK21，目标环境需核实支持和影响，正文已给出理解与作答所需解释。

- [JVMS21第2章](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html)：抽象运行时数据区及实现边界。
- [JVMS21第5章](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html)与[JLS21第12章](https://docs.oracle.com/javase/specs/jls/se21/html/jls-12.html)：加载、链接、初始化、实例和卸载语义。
- [JLS21第17章](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)：JMM与发布关系。
- [Java SE21引用包](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/package-summary.html)、[ClassLoader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ClassLoader.html)与[虚拟线程指南](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)：引用语义、加载器边界与线程实现背景。
- [JDK21 G1指南](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-first-g1-garbage-collector1.html)：Region与分代路径背景。
- [JDK21 NMT](https://docs.oracle.com/en/java/javase/21/vm/native-memory-tracking.html)：启用、差分与覆盖限制。
- [JDK21 jcmd](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html)和[java命令](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)：诊断命令、启动与日志参数。

- [JDK8永久代移除说明（Oracle迁移指南）](https://docs.oracle.com/en/java/javase/16/migrate/migrating-jdk-8-later-jdk-releases.html)、[JDK16 Elastic Metaspace 发布说明（OpenJDK 团队）](https://inside.java/2021/03/16/the-arrival-of-java16/)：版本边界。
- [Java SE21 ByteBuffer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/ByteBuffer.html)、[BufferPoolMXBean](https://docs.oracle.com/en/java/javase/21/docs/api/java.management/java/lang/management/BufferPoolMXBean.html)：缓冲区视图、计量。
- [Java SE21 ServiceLoader](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html)、[MethodHandles.Lookup](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/invoke/MethodHandles.Lookup.html)：服务发现和 hidden class 的边界。
- [Java SE21 SoftReference](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/SoftReference.html)、[Reference](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/ref/Reference.html)：强弱可达、enqueue 与 reachabilityFence。
- [Linux cgroup v2 文档](https://docs.kernel.org/admin-guide/cgroup-v2.html)：内存计费、限制和事件（非 cgroup v1 参数说明）。

已原位覆盖原章Heap/Stack/Metaspace/Code/Native、容器预算、分配与逃逸优化、GC Roots与四类泄漏、类加载与委派、初始化同步、JMM区分、dump支配树/Retained Size、NMT/jcmd/JFR/GC日志/RSS及OOM分类。所有面试与自测附完整解释。V2 已在原单元中加入栈帧和字段状态、构造器、TLAB、引用图、加载与初始化状态机、类型隔离、三版本卸载、实际 direct buffer 实验及容量/证据推演。第十二节记录五次实际运行，其余推演和未执行诊断的边界；没有编造 GC 时机、容量实测或生产故障结果。
