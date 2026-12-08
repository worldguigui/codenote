# Day 2-A：线程基础 + synchronized + volatile

> 并发是校招面试的**深水区**——问法固定但追问没有底：「synchronized 锁的是什么？」→「锁升级过程？」→「volatile 和 synchronized 区别？」→「volatile 为什么不能保证 i++？」→「可见性问题的根源是什么？」。回答这些需要一张底图：**并发三大问题的根源**。

## 先搭底图：并发问题的三大来源

面试回答任何并发题，先心里有这张图，所有机制都是对这三个问题的针对性解决：

```
可见性：一个线程改了共享变量，另一个线程看不见
        ←根源：缺少线程间的同步关系；缓存只是某些硬件上的一种直觉类比
有序性：代码执行顺序和书写顺序不一致
        ←根源：编译器/JIT 指令重排序 + CPU 乱序执行（单线程内语义不变）
原子性：操作被中途打断，出现"做了一半"的中间状态
        ←根源：操作系统时间片轮转，线程随时可能被切走

Java 内存模型 JMM 的承诺：
  volatile  → 解决【可见性 + 有序性】
  synchronized → 同一把锁保护的临界区互斥；unlock/后续 lock 建立可见性与有序性
  final     → 特定的安全发布保证
  其余工具(CAS/AQS) → 建立在 volatile + CAS 原语之上
```

以上是 JMM 的抽象语义，不规定必须通过“写回主存、让缓存失效”实现。面试优先说明 happens-before、互斥和原子性边界；硬件缓存只能作为辅助直觉。

---

## 知识点 1：线程基础与 `count++` 为什么不是原子操作

### 一句话本质

线程通常是操作系统调度的基本单位（进程是资源分配和保护的基本单位）；`count++` 看着是一行代码，语义上包含「读→加→写」多个步骤，并非原子复合操作。具体字节码会随变量种类和编译结果变化，不能一概说成固定的三条机器指令。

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
count++ 的逻辑步骤：
  ① 读取共享变量当前值
  ② 在当前线程计算加 1
  ③ 将新值写回共享变量
（字段、静态字段、局部变量会对应不同字节码；JMM 讨论的是可观察语义）

两个线程交错执行的事故现场：
  t1: 读 count=5          ┐ t1 被切走
  t2: 读 count=5, +1, 写6 │ t2 完成
  t1: +1,        写6      ┘ t1 用自己的旧值 5 算 → 两次自增只加了 1
```

这演示了复合操作缺少原子性。没有同步关系时，线程间还可能缺少可见性保证；但不应把它归结为“值只在 CPU 缓存里”。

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

要点：读-改-写语义 + 交错执行丢更新图 + 修复方案阶梯：`synchronized` 块 → `AtomicInteger.incrementAndGet()`（CAS）→ `LongAdder`（高并发分段）。不要将它说成固定的三条字节码或机器指令。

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

synchronized 是 JVM 内置的**互斥锁**：同步块关联一个锁对象，同一时刻只有一个线程能持有该对象的监视器。对遵循同一把锁的临界区，它提供互斥执行；一次 unlock happens-before 后续对同一锁的 lock，从而提供相应的可见性与有序性保证。它不会自动保护锁区之外的访问。

### 关键机制 / 原理

**① 锁的到底是什么？（面试原题，必答对）**

```
synchronized(instance)   →  锁这个实例对象
synchronized method()    →  锁 this（当前实例）—— 对象锁
static synchronized m()  →  锁 Class 对象（Xxx.class）—— 类锁，全类一把
synchronized(Xxx.class)  →  显式类锁

要点：同步语义关联指定对象的监视器，多个线程争的是同一把锁；
不同实例之间互不阻塞（这是"锁错对象"事故的根源）
```

**② 底层实现：monitor 与对象头**

同步语义由 JVM 监视器机制实现。常见 HotSpot 实现会使用对象头中的锁状态信息，并在需要时使用 ObjectMonitor；具体对象头布局、队列结构和轻量级锁实现会随 JVM/JDK 版本变化。字节码层面同步块使用 `monitorenter` / `monitorexit`，同步方法带有 `ACC_SYNCHRONIZED` 标志。

**③ 锁实现与版本差异（面试了解即可）**：

不同 HotSpot 版本可能采用不同的锁优化策略。面试可说明 JVM 会根据竞争情况尝试降低同步开销；不要把“无锁→偏向→轻量级→重量级、只升不降”背成所有 JDK 都固定遵守的状态机，也不要把每次重量级竞争都简单等同于一次内核态切换。

> **版本差异：** JDK 15 起偏向锁默认禁用并被弃用（JEP 374）；不同 JDK 的锁实现和诊断参数可能不同，不要笼统说它在所有后续版本都以同一方式存在或已被移除。`synchronized` 可重入：同一线程可重复获取自己持有的同一把锁。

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

要点：JVM 会针对同步开销做优化，但具体锁状态和优化策略依 JDK 实现而变。JDK 15 起偏向锁默认禁用并弃用；不要把某一版本的“升级链条”说成 JVM 规范保证。自旋可能占用 CPU，是否采用由实现和竞争情况决定。

**问法 3：synchronized 和 ReentrantLock 有什么区别？**（本批先给骨架，D2-B 展开）

要点：① synchronized 是 JVM 关键字、自动释放；ReentrantLock 是 API 层、必须 try-finally 手动 unlock；② ReentrantLock 多了可中断获取、超时获取（tryLock）、公平锁、多条件变量 Condition；③ 两者性能依场景和 JDK 实现而变，优先按所需语义选型。回答到这个结构就够，细节见 D2-B。

### 常见误区 / 易错点

1. **锁对象选错**：锁 `this` 但外部代码也能锁同一对象 → 被干扰；最佳实践用**私有的 final 锁对象**。
2. **以为 synchronized(String 常量) 没问题**——字符串常量池全局共享，两段不相干代码锁同一字面量会互相阻塞，经典事故。
3. **以为锁了方法所有字段就安全了**——只保护被锁块内访问的字段，锁外的读写仍裸奔。
4. **静态同步方法和实例同步方法之间互不阻塞**——一把类锁一把对象锁，各锁各的。
5. **锁对象是可变引用**（非 final），运行中被换成别的对象 → 两个线程锁不同的对象。

---

## 知识点 3：volatile

### 一句话本质

volatile 为变量的读写提供 JMM 规定的可见性与有序性语义，**不保证复合操作的原子性**。它适用于状态标志、不可变对象引用的安全发布等场景，不是“写入瞬间刷新到所有 CPU 缓存”的物理承诺。

### 关键机制 / 原理

**① 可见性怎么实现**：

```
JMM 语义：
  volatile 写与对同一变量后续的 volatile 读建立 happens-before 关系；
  读写周围的编译器/处理器约束由 JVM 按目标平台实现。
  具体实现可能利用内存屏障和硬件缓存一致性协议，但不能把它简化成
  “每次都从主存读取”或“写入立即刷新到所有缓存”。
```

面试表述：**对同一 volatile 变量的写与后续读建立同步关系；JVM 通过相应的编译器和处理器约束实现 JMM 语义**。不要承诺读到“墙上时钟意义的最新值”，应按 happens-before 与同步顺序解释可见性。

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
volatile 保证对同一变量的 volatile 读写遵守 JMM 的同步顺序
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

要点：volatile 为同一变量读写提供可见性与有序性语义，但不解决复合操作原子性（用 count++ 说明）；适用于状态标志、DCL 等。synchronized 对同一把锁保护的临界区提供互斥，并通过 unlock/后续 lock 建立可见性关系。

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

> 「并发问题可从可见性、有序性、原子性分析；具体硬件缓存只是解释直觉，JMM 用 happens-before 等规则规定语义。`count++` 是读-改-写复合操作，交错执行可能丢更新，可用同一把锁保护、`AtomicInteger` 或高并发统计场景的 `LongAdder`。synchronized 对同一把锁的临界区提供互斥，unlock 与后续 lock 建立可见性关系；实例方法锁 this，静态方法锁 Class 对象。volatile 为同一变量的读写提供可见性和有序性语义，不保证复合操作原子性。」

---

## 自测清单（本批）

1. 并发三大问题分别是什么？各自的根源？
2. `count++` 在语义上包含哪些步骤？两个线程交错执行如何丢失更新？
3. 线程六种状态是哪些？BLOCKED 和 WAITING 的触发条件分别是什么？
4. sleep 和 wait 的三个区别？谁释放锁？
5. synchronized 三种写法各锁什么对象？两个不同实例的同步方法互斥吗？
6. JVM 对 synchronized 做过哪些实现优化？为什么不能把某个 JDK 的锁状态链条当成规范保证？
7. 自旋可能带来什么成本？锁竞争的实现策略为什么会随 JDK 版本变化？
8. volatile 提供什么 JMM 语义？同一变量的 volatile 写与后续 volatile 读如何建立 happens-before？
9. 为什么 volatile 救不了 count++？用它修计数器的正确替代品是什么？
10. DCL 单例不加 volatile 会出什么事故？步骤 2 和 3 的哪种重排导致？
11. `volatile int[] arr` 的 volatile 修饰的是什么？`arr[0] = x` 有 volatile 语义吗？
12. volatile 的三个典型使用场景？

---

*对应计划文档：Day 2「进程与线程、线程状态、count++ 原子性、synchronized、volatile」部分。*
