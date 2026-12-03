# Day 2-A：线程基础 + synchronized + volatile

> 并发是校招面试的**深水区**——问法固定但追问没有底：「synchronized 锁的是什么？」→「锁升级过程？」→「volatile 和 synchronized 区别？」→「volatile 为什么不能保证 i++？」→「可见性问题的根源是什么？」。回答这些需要一张底图：**并发三大问题的根源**。

## 先搭底图：并发问题的三大来源

面试回答任何并发题，先心里有这张图，所有机制都是对这三个问题的针对性解决：

```
可见性：一个线程改了共享变量，另一个线程看不见
        ←根源：每核私有 CPU 缓存/L1 cache，写先落缓存、不一定立刻刷主存
有序性：代码执行顺序和书写顺序不一致
        ←根源：编译器/JIT 指令重排序 + CPU 乱序执行（单线程内语义不变）
原子性：操作被中途打断，出现"做了一半"的中间状态
        ←根源：操作系统时间片轮转，线程随时可能被切走

Java 内存模型 JMM 的承诺：
  volatile  → 解决【可见性 + 有序性】
  synchronized → 三者全解决（互斥原子 + 进出锁的内存屏障）
  final     → 特定的安全发布保证
  其余工具(CAS/AQS) → 建立在 volatile + CAS 原语之上
```

---

## 知识点 1：线程基础与 `count++` 为什么不是原子操作

### 一句话本质

线程是 CPU 调度的基本单位（进程是资源分配的基本单位）；`count++` 看着是一行代码，实际是「读→加→写」**三步内存操作**，任何两步之间线程都可能被切走——这就是所有计数丢失问题的原型。

### 关键机制 / 原理

**线程生命周期六态**（`java.lang.Thread.State`，面试画图题）：

```
NEW ──start()──► RUNNABLE ◄──┐
                  │ ▲         │
        等锁       │ │ 拿到锁   │ notify()/锁释放
                  ▼ │         │
               BLOCKED ────────┘

RUNNABLE ──wait()/join()/park()──► WAITING
RUNNABLE ──wait(ms)/sleep(ms)──► TIMED_WAITING
RUNNABLE ──run()结束──► TERMINATED
```

易混点：**BLOCKED 是「抢 synchronized 锁没抢到」专用**；`wait()` 进 WAITING；`sleep()` 不释放锁、`wait()` 释放锁（高频对比）。RUNNABLE 包含「就绪」和「运行中」两种 OS 状态——JVM 层面不区分，是否在 CPU 上跑由 OS 决定。

**`count++` 的三步分解**：

```
count++ 编译后是三条指令：
  ① getfield    把 count 从内存读到线程工作内存(寄存器/缓存)
  ② iadd        加 1（在寄存器里算）
  ③ putfield    写回 count

两个线程交错执行的事故现场：
  t1: 读 count=5          ┐ t1 被切走
  t2: 读 count=5, +1, 写6 │ t2 完成
  t1: +1,        写6      ┘ t1 用自己的旧值 5 算 → 两次自增只加了 1
```

这同时演示了**原子性**问题；而如果机器是多核且变量无同步，t2 写的 6 还可能迟迟不被 t1 看见——那是**可见性**问题。一个 `count++` 就能引出整套知识体系。

### 最小可运行代码示例

```java
public class CountRace {
    static int count = 0;                 // 共享变量，无同步
    public static void main(String[] args) throws Exception {
        Runnable task = () -> {
            for (int i = 0; i < 10_000; i++) count++;   // 读-加-写三步非原子
        };
        Thread t1 = new Thread(task), t2 = new Thread(task);
        t1.start(); t2.start();
        t1.join(); t2.join();               // 等两个线程结束
        System.out.println(count);          // 几乎每次都 < 20000，如 17342
    }
}
```

多跑几次结果都不同且小于 20000——这就是给面试官讲「线程不安全」的最短实验，计划文档 Day 2 实践任务第一项就是它。

### 面试高频问法 + 标准回答要点

**问法 1：`count++` 为什么不是原子操作？怎么修？**

要点：三步指令分解 + 交错执行丢更新图 + 修复方案阶梯：`synchronized` 块 → `AtomicInteger.incrementAndGet()`（CAS）→ `LongAdder`（高并发分段）。能主动报出三个方案并说清各自适用场景是标准中级水平。

**问法 2：线程有哪几种状态？BLOCKED 和 WAITING 有什么区别？**

要点：六态图；BLOCKED 等的是 synchronized 的监视器锁，WAITING 是主动调用 wait/join/park 进入、需要被显式唤醒或拿到许可。追问「sleep 和 wait 区别」：sleep 是 Thread 静态方法、**不释放锁**、到时间自动醒；wait 是 Object 方法、**释放锁**、必须先持有该对象的锁才能调用、要 notify 唤醒——这一对比几乎必问。

**问法 3：创建线程有几种方式？start 和 run 有什么区别？**

要点：本质只有一种——`new Thread`，所谓「实现 Runnable/Callable」只是任务载体不同；`t.run()` 是普通方法调用（当前线程执行），`t.start()` 才是请求 OS 新建线程去执行。追问「Callable 和 Runnable 区别」：Callable 有返回值（FutureTask 包装）、可抛受检异常。

### 常见误区 / 易错点

1. **以为 `count++` 是一条指令**——实际三条，这是整个并发话题的入口题。
2. **sleep 和 wait 混淆**（释放锁与否）。
3. **以为 RUNNABLE 一定在 CPU 上跑**——JVM 的 RUNNABLE 包含就绪态。
4. **直接调 `run()` 方法**——没有新线程，是串行假并发。
5. **线程对象复用**——Thread 不能重复 start，第二次抛 IllegalThreadStateException。

---

## 知识点 2：synchronized

### 一句话本质

synchronized 是 JVM 内置的**互斥锁**：锁住的是**一个对象**（不是代码），同一时刻只有一个线程能持有它——用它修饰的代码块天然获得原子性、可见性（进出锁插入内存屏障）和有序性三重保证。

### 关键机制 / 原理

**① 锁的到底是什么？（面试原题，必答对）**

```
synchronized(instance)   →  锁这个实例对象
synchronized method()    →  锁 this（当前实例）—— 对象锁
static synchronized m()  →  锁 Class 对象（Xxx.class）—— 类锁，全类一把
synchronized(Xxx.class)  →  显式类锁

要点：锁的是【对象头里的锁标记】，多个线程争的是同一个对象的锁；
不同实例之间互不阻塞（这是"锁错对象"事故的根源）
```

**② 底层实现：monitor 与对象头**

每个 Java 对象都关联一个 **monitor**（监视器）：对象头 Mark Word 存锁状态，ObjectMonitor（C++ 实现）里有 owner（持有线程）、entryList（阻塞队列）、waitSet（wait 集合）。字节码层面同步块是 `monitorenter` / `monitorexit` 指令，同步方法靠方法上的 ACC_SYNCHRONIZED 标志。

**③ 锁升级（JDK 6 优化，中级面试高频）**：

```
无锁 → 偏向锁 → 轻量级锁 → 重量级锁（只升不降）

无锁：    Mark Word 存 hashCode 等
偏向锁：  只有一个线程反复获取 → 在 Mark Word 记下线程 ID，之后该线程进入零成本
轻量级锁：出现第二个线程交替竞争 → 线程栈上建 Lock Record + CAS 抢 Mark Word
          抢不到就【自旋】几次（赌对方马上释放）
重量级锁：自旋失败/竞争激烈 → 膨胀为 ObjectMonitor，抢不到的线程真正【阻塞挂起】
          （涉及用户态→内核态切换，成本最高）

设计思想：大多数锁没有竞争或竞争很短——按竞争激烈程度渐进升级，避免
一开始就付出内核态阻塞的代价。
```

> **文档补充/版本差异：** JDK 15 起**偏向锁被默认禁用并废弃**（JEP 374）——现代应用偏向锁的收益不再大于撤销成本（撤销需要安全点停顿）。JDK 8 默认开启。如果面试官问锁升级，答完整链条后带一句「JDK 15+ 已移除偏向锁」是显著加分项。另：synchronized 一直**可重入**（同线程可重复获取自己持有的锁，计数实现），这不是新特性。

**④ 可重入性与死锁的关系**：可重入意味着同一线程 `m1()` 里调 `m2()`（都 synchronized）不会自己锁死自己；但**两个线程交叉持锁**仍会死锁——可重入防「自我死锁」，不防「交叉死锁」。

### 最小可运行代码示例

```java
public class SyncDemo {
    private int count = 0;
    private final Object lock = new Object();   // 私有锁对象：不让外部锁干扰

    // 写法一：同步方法 = synchronized(this)
    public synchronized void inc1() { count++; }

    // 写法二：同步代码块（推荐，锁粒度更细）
    public void inc2() {
        synchronized (lock) { count++; }
    }

    // 写法三：静态同步方法 = 类锁，与对象锁互不干扰！
    public static synchronized void classLevel() { /* ... */ }

    public static void main(String[] args) throws Exception {
        SyncDemo a = new SyncDemo(), b = new SyncDemo();
        // 同步方法锁 this：a、b 两个实例【不互斥】——经典"锁错对象"bug 来源
        new Thread(a::inc1).start();
        new Thread(b::inc1).start();   // 两把不同的锁，count 各自加

        // 可重入验证：同一线程嵌套获取同一把锁不会死锁
        synchronized (a) {
            synchronized (a) {   // ✓ 可重入，直接通过
                System.out.println("reentrant ok");
            }
        }
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：synchronized 锁住的到底是什么？**

要点：锁的是对象（monitor），不是代码；三种写法对应的锁对象（this / Class / 指定对象）；多实例不互斥的陷阱。追问「字节码层面」：monitorenter/monitorexit、ACC_SYNCHRONIZED。

**问法 2：synchronized 的锁升级过程？**

要点：四级链条 + 「只升不降」+ 设计动机（渐进优化）。带 JDK 15 废弃偏向锁一句。追问「轻量级锁自旋的代价」：占 CPU 空转，适合持锁时间短的场景；持锁长则直接重量级更划算。

**问法 3：synchronized 和 ReentrantLock 有什么区别？**（本批先给骨架，D2-B 展开）

要点：① synchronized 是 JVM 关键字、自动释放；ReentrantLock 是 API 层、必须 try-finally 手动 unlock；② ReentrantLock 多了可中断获取、超时获取（tryLock）、公平锁、多条件变量 Condition；③ 性能 JDK 6 之后基本持平。回答到这个结构就够，细节见 D2-B。

### 常见误区 / 易错点

1. **锁对象选错**：锁 `this` 但外部代码也能锁同一对象 → 被干扰；最佳实践用**私有的 final 锁对象**。
2. **以为 synchronized(String 常量) 没问题**——字符串常量池全局共享，两段不相干代码锁同一字面量会互相阻塞，经典事故。
3. **以为锁了方法所有字段就安全了**——只保护被锁块内访问的字段，锁外的读写仍裸奔。
4. **静态同步方法和实例同步方法之间互不阻塞**——一把类锁一把对象锁，各锁各的。
5. **锁对象是可变引用**（非 final），运行中被换成别的对象 → 两个线程锁不同的对象。

---

## 知识点 3：volatile

### 一句话本质

volatile 是**轻量级同步**：只保证**可见性**（写立即对所有线程可见）和**有序性**（禁止指令重排），**完全不保证原子性**——它是「一个线程写、其他线程读」这一最简单共享模式的专用工具。

### 关键机制 / 原理

**① 可见性怎么实现**：

```
写 volatile 变量：
  ① 值写入后，强制把本线程缓存中的修改刷出（store + 写屏障）
  ② 并使其他 CPU 核缓存中该缓存行失效（硬件层缓存一致性协议 MESI）
读 volatile 变量：
  读之前 invalidate 自己的缓存副本（load + 读屏障），强制从主存/最新缓存行拿
```

面试表述（不必背硬件细节）：**volatile 读写前后插入内存屏障，写操作立即可见、读操作不读旧值；JIT 不会把 volatile 读优化进循环外**。

**② 有序性：禁止重排的 happens-before 规则**（JMM 核心，说两条就够中级）：

```
volatile 写 happens-before 后续的 volatile 读
  → 写之前的所有普通写，在别的线程读到 volatile 新值后全部可见
    （相当于 volatile 写带了"一批"之前的写入一起发布）

经典应用：DCL 单例 —— volatile 不只是为了原子性，更是为了禁止
"分配内存→初始化→引用赋值"被重排成"分配→引用赋值→初始化"
（半初始化对象被别的线程看到的经典事故）
```

**③ 为什么 volatile 修不了 `count++`**（必考）：

```
volatile 保证的是"读到的总是最新值"和"写完立刻可见"
但 count++ = 读、加、写三步，volatile 对每一步各自可见，
不保证【三步作为一个整体不被打断】
交错执行：t1 读 5 → t2 读 5 加 1 写 6 → t1 用旧值 5 加 1 写 6
（和知识点 1 的图相同，只是每次读都拿到了"当时最新"——依然会丢更新）
```

**④ volatile 的正确使用场景**（面试主动举例是加分点）：

- **状态标志位**：`volatile boolean running = true;` 单写多读，最典型；
- **DCL 单例**的实例字段；
- **一次性安全发布**：写方先填充对象再写 volatile 引用，读方看到引用即看到完整对象。

### 最小可运行代码示例

```java
public class VolatileDemo {
    // ① 无 volatile：主线程可能永远看不到 stop 被改 → 死循环
    private static volatile boolean stop;   // 试着去掉 volatile 对比

    public static void main(String[] args) throws Exception {
        Thread worker = new Thread(() -> {
            while (!stop) { }             // 无 volatile 时 JIT 可能优化成死循环
            System.out.println("worker stopped");
        });
        worker.start();
        Thread.sleep(100);
        stop = true;                      // volatile 保证 worker 能看到
        System.out.println("main set stop=true");

        // ② volatile 不能救 count++（对照实验）
        // static volatile int count = 0; 两线程各 1 万次 ++ → 结果依然 < 20000
    }
}
```

②的实验（计划文档 Day 2 实践任务）非常值得亲手跑：**加不加 volatile，count++ 都会丢更新**——这一个对比就能向面试官证明你理解「可见性 ≠ 原子性」。

### 面试高频问法 + 标准回答要点

**问法 1：volatile 能解决什么问题、不能解决什么问题？**（计划文档闭卷验收原题）

要点：解决可见性 + 有序性（两条机制各一句）；不解决原子性（count++ 反例）；适用场景（状态标志、DCL）；对比「synchronized 三者全包但更重」。

**问法 2：volatile 和 synchronized 的区别？**

要点：三个维度——原子性（无 vs 有）、阻塞与否（不阻塞 vs 阻塞）、适用场景（单写多读的标志/引用 vs 复合操作的互斥区）；资源代价（volatile 只插屏障 vs monitor 可能内核态）。追问「volatile 能替代 synchronized 吗」：仅当写操作不依赖当前值（纯赋值 true/false、发布引用）时可以。

**问法 3：DCL 单例为什么要加 volatile？**

要点：不加的问题——`new` 分三步（分配、初始化、赋引用），步骤 2/3 可能重排，另一线程拿到「已赋引用但未初始化」的半成品对象；volatile 禁止该重排。追问「还有别的单例方式吗」：静态内部类（类加载机制天然线程安全且懒加载）、枚举（防反射/序列化破坏，Effective Java 推荐）。

### 常见误区 / 易错点

1. **「volatile 保证原子性」**——最高频错误答案，count++ 反例是标准反驳。
2. **以为 volatile = 变量存主存、普通变量存缓存**——这是粗糙化的民间说法，准确机制是内存屏障。
3. **对数组/对象加 volatile 的误解**：`volatile int[] arr` 只 volatile **引用**，`arr[0]=x` 不具有 volatile 语义（AtomicIntegerArray 才是）。
4. **滥用 volatile 做计数**——应该用 Atomic 类。
5. **DCL 只加 synchronized 不加 volatile**——JDK 5 前的老代码遗留问题，JMM 修订后必须 volatile 才正确。

---

## 本批小结（面试串讲版）

> 「并发的三大问题是可见性、有序性、原子性，根源分别是多核缓存、指令重排、时间片切换。`count++` 是读加写三步非原子操作，两个线程交错就丢更新，修复方案是 synchronized / AtomicInteger / LongAdder 三阶梯。synchronized 锁的是对象（monitor），方法锁 this、静态方法锁 Class，JDK 6 起按无锁→偏向→轻量级→重量级渐进升级（JDK 15 起废弃偏向锁），可重入；volatile 只保证可见性和有序性（内存屏障 + happens-before），不保证原子性，适合状态标志和 DCL 发布，救不了 count++。」

---

## 自测清单（本批）

1. 并发三大问题分别是什么？各自的根源？
2. `count++` 编译后是哪三步？两个线程交错执行丢失更新的具体过程？
3. 线程六种状态是哪些？BLOCKED 和 WAITING 的触发条件分别是什么？
4. sleep 和 wait 的三个区别？谁释放锁？
5. synchronized 三种写法各锁什么对象？两个不同实例的同步方法互斥吗？
6. 锁升级的完整链条？偏向锁在哪个 JDK 版本被废弃？
7. 轻量级锁靠什么避免内核态切换？什么情况下反而不如直接重量级？
8. volatile 实现可见性的机制（面试表述版）？happens-before 的 volatile 规则是哪条？
9. 为什么 volatile 救不了 count++？用它修计数器的正确替代品是什么？
10. DCL 单例不加 volatile 会出什么事故？步骤 2 和 3 的哪种重排导致？
11. `volatile int[] arr` 的 volatile 修饰的是什么？`arr[0] = x` 有 volatile 语义吗？
12. volatile 的三个典型使用场景？

---

*对应计划文档：Day 2「进程与线程、线程状态、count++ 原子性、synchronized、volatile」部分。*
