# Day 2-B：CAS、ReentrantLock、死锁、JUC 工具类、线程池

> 这批是 Day 2 的后半场，也是面试「从概念走向原理」的分水岭——CAS 会接 volatile、线程池会接生产场景设计，追问密度最高。

---

## 知识点 1：CAS 与 ABA 问题

### 一句话本质

CAS（Compare-And-Swap）是一种**原子比较并交换语义**：比较当前值与期望值，相等才写入新值，并将比较与写入作为一个不可分割的原子动作。JVM 通常借助目标平台的原子指令实现，但不应把它说成所有架构上都必定是一条相同的 CPU 指令。它是 `AtomicInteger` 等并发工具的基础，可用「乐观重试」替代部分加锁场景。

### 关键机制 / 原理

```
CAS(V, E, N)：V=内存地址当前值，E=期望值，N=新值
  if (V == E) { V = N; return true; }
  else return false;   // 说明别人改过了，调用方自行重试（自旋）

JDK 8 的实现可通过 `Unsafe.compareAndSwapInt` 使用平台原子操作；
较新 JDK 也使用 VarHandle 等机制。具体指令和内存屏障取决于 JVM 与 CPU 架构。
```

`AtomicInteger.incrementAndGet()` 的实现就是**自旋 CAS**：

```java
// JDK 8 源码骨架（简化）
public final int incrementAndGet() {
    for (;;) {                       // 自旋：失败就重试
        int current = get();
        int next = current + 1;
        if (compareAndSet(current, next))
            return next;             // 成功才退出
        // 失败 → 说明有人抢先改了 → 循环再来
    }
}
```

**CAS 的三个问题**（面试标准三点，缺一不可）：

```
① ABA 问题：
   值从 A → B → A，CAS 只比对"值"，察觉不到中间变过
   风险场景（用栈说明）：线程1 准备把栈顶 A 弹出，被挂起；
   线程2 弹 A、弹 B、又压回 A（此时栈顶又是 A 但下面的链已经变了）；
   线程1 恢复，CAS 发现值还是 A，成功——但它以为的"A 上面还是老链表"
   已经不是了，导致结构损坏。
   解决：加版本号 → AtomicStampedReference（值+戳）；或
   AtomicMarkableReference（值+布尔标记）

② 自旋开销：
   竞争激烈时 CAS 反复失败重试，CPU 空转——高竞争场景不如锁
   （JDK 8 的 LongAdder 就是为此而生：分段 Cell 数组分散热点）

③ 只能保证单个变量的原子性：
   "a=b+1" 或同时改两个变量，CAS 管不了 → 要么把变量打包成一个对象
   （AtomicReference），要么退回加锁
```

> **文档补充：** ABA 在【引用/链表】场景才真正危险，在纯数值计数场景（count 从 5 变回 5）通常无害——所以 AtomicInteger 不需要版本号。面试要能说出「ABA 的风险取决于 CAS 之外是否还依赖了值的历史」，这一句能明显区分背诵和理解的层次。

### 最小可运行代码示例

```java
import java.util.concurrent.atomic.*;

public class CasDemo {
    static AtomicInteger count = new AtomicInteger(0);

    public static void main(String[] args) throws Exception {
        // ① CAS 修复 count++（对照 D2-A 的丢更新实验）
        Runnable task = () -> {
            for (int i = 0; i < 10_000; i++) count.incrementAndGet(); // 自旋CAS
        };
        Thread t1 = new Thread(task), t2 = new Thread(task);
        t1.start(); t2.start(); t1.join(); t2.join();
        System.out.println(count.get());    // 恒等于 20000

        // ② ABA 演示与版本号解决
        AtomicReference<String> ref = new AtomicReference<>("A");
        System.out.println(ref.compareAndSet("A", "B")); // true
        ref.set("A");                                     // 另一线程改回 A
        System.out.println(ref.compareAndSet("A", "C")); // true！察觉不到 ABA

        AtomicStampedReference<String> stamped =
                new AtomicStampedReference<>("A", 0);     // 值 + 版本戳
        int[] stamp = new int[1];
        Integer old = stamped.get(stamp);
        stamped.compareAndSet(old, "B", stamp[0], stamp[0] + 1); // 值和戳都要匹配
        System.out.println(stamped.compareAndSet("B", "C", 999, 1000)); // false：戳不对
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：CAS 是什么？AtomicInteger 怎么保证原子性？**

要点：硬件原子指令三参数流程 + incrementAndGet 自旋重试骨架；对比 synchronized「失败阻塞」vs CAS「失败重试」，说出「乐观锁/悲观锁」的类比。追问「AtomicInteger 底层」：value 字段 volatile（保证可见性）+ Unsafe CAS（保证原子性）——**volatile + CAS 组合**，正好串回 D2-A。

**问法 2：ABA 是什么问题？怎么解决？什么时候需要管它？**

要点：A→B→A 时值比对失效；`AtomicStampedReference` 加版本号；「引用结构场景才危险、纯计数无害」的边界判断（见文档补充）。

**问法 3：CAS 的局限性？**

要点：三问题——ABA、自旋空转（高竞争退化）、单变量限制。追问「LongAdder 为什么快」：把一个热点 value 拆成 base + Cell[]，写分散到不同 Cell，读时求和；高并发更新期间 `sum()` 不是原子快照，但并发更新停止后结果准确，适合统计吞吐优先的场景。

### 常见误区 / 易错点

1. **把 CAS 说成「Java 的一个类」**——它是 CPU 指令，Atomic 类只是封装。
2. **以为 Atomic 类不用 volatile**——value 就是 volatile 的，二者配合缺一不可。
3. **ABA 一律要解决**——多数计数场景不需要，能说边界才是理解。
4. **以为 CAS 无锁 = 永远比锁快**——高竞争下自旋空转，LongAdder/synchronized 可能更优。
5. **`i++` 换成 `count.set(count.get()+1)`**——这不是 CAS！还是三步，依然丢更新；必须用 incrementAndGet 这种「服务端完成比较交换」的方法。

---

## 知识点 2：ReentrantLock 与 AQS

### 一句话本质

ReentrantLock 是 JUC 中基于 **AQS（AbstractQueuedSynchronizer）** 实现的可重入互斥锁——功能是 synchronized 的超集（可中断、可超时、公平、多条件变量），代价是要手动 unlock、用错就出事故。

### 关键机制 / 原理

**AQS 一句话骨架**（校招说到这层即可）：`state`（volatile int 同步状态）+ **CLH 变体双向队列**（获取失败的线程包装成 Node 入队挂起）+ `acquire/release` 模板方法（子类实现 tryAcquire/tryRelease 决定 state 怎么变）。ReentrantLock 的语义就是「state 记录重入次数，0 无主、非 0 归属某线程」：

```
lock() 流程（非公平模式）：
  CAS 尝试把 state 0→1
    成功 → 设 exclusiveOwnerThread = 自己
    失败 → 是自己持有？state+1（可重入）
         → 否则包装 Node 入 AQS 队列，park() 挂起，等前驱 release 时 unpark
unlock()：state-1；减到 0 → owner 置 null → unpark 队列头后继
```

**与 synchronized 的对比表**（面试直接给表）：

| 维度 | synchronized | ReentrantLock |
|---|---|---|
| 层面 | JVM 关键字（monitor） | JDK API（AQS） |
| 释放 | 异常也会自动释放 | 必须 `finally { lock.unlock() }` |
| 可中断 | 不可（等锁时死等） | `lockInterruptibly()` 可被中断 |
| 超时 | 无 | `tryLock(3, SECONDS)` |
| 公平性 | 非公平 | 可选公平/非公平 |
| 条件变量 | 一个（wait/notify） | 多个 `Condition`（精准唤醒分组） |
| 性能 | 依场景与 JDK 实现而变 | 依场景与 JDK 实现而变 |

**公平 vs 非公平**：非公平——新来的线程直接 CAS 抢锁，抢到就插队（吞吐高，可能饿死）；公平——严格按 AQS 队列顺序（无插队，吞吐低）。**默认非公平**，因为大多数场景吞吐更重要；synchronized 只有非公平。

**Condition 的价值**：一个锁可以挂多个条件队列——生产者消费者里 `notFull.await()` / `notEmpty.signal()` 分组唤醒，替代 wait/notify 的「notifyAll 全员惊群」。

### 最小可运行代码示例

```java
import java.util.concurrent.locks.*;
import java.util.concurrent.TimeUnit;

public class ReentrantDemo {
    private final ReentrantLock lock = new ReentrantLock(); // 默认非公平

    public void work() {
        lock.lock();
        try {
            // 可重入验证：锁计数 +1，再次 lock 同一线程不死锁
            System.out.println("holdCount=" + lock.getHoldCount());
        } finally {
            lock.unlock();               // ★ 必须在 finally，否则异常时死锁全场
        }
    }

    public static void main(String[] args) throws Exception {
        ReentrantDemo d = new ReentrantDemo();
        d.work();

        // 超时获取：避免无限等待（synchronized 做不到）
        ReentrantLock another = new ReentrantLock();
        new Thread(() -> { another.lock(); try { Thread.sleep(3000); } catch (Exception e) {} finally { another.unlock(); } }).start();
        Thread.sleep(100);
        if (another.tryLock(1, TimeUnit.SECONDS)) {
            try { System.out.println("got lock"); } finally { another.unlock(); }
        } else {
            System.out.println("1 秒拿不到就放弃，去走降级逻辑"); // 破死锁利器
        }
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：ReentrantLock 和 synchronized 怎么选？**

要点：给对比表（六维度）；结论——默认用 synchronized（简单、不会忘解锁、JVM 持续优化），需要「可中断/超时/公平/多条件」四个特性之一时才用 ReentrantLock。这题考的是「知道什么时候不用高级工具」。

**问法 2：什么是可重入锁？为什么需要？**

要点：同一线程可重复获取自己持有的锁（计数）；否则 `m1()` 调 `m2()`（都加锁）就自我死锁，继承场景父类同步方法调子类重写同步方法同理。追问「怎么实现」：owner 线程 + state 计数（AQS 就是这么干的）。

**问法 3：AQS 是什么？**

要点：volatile state + 等待队列 + 模板方法三件套；ReentrantLock/Semaphore/CountDownLatch/ReentrantReadWriteLock 全建在它上面——学一个懂全家。追问「公平锁怎么实现」：加锁前先判断队列里有没有排在自己前面的线程（hasQueuedPredecessors），有就不抢。

### 常见误区 / 易错点

1. **unlock 不放 finally**——最常见也最致命，异常路径漏解锁导致后续全部死锁。
2. **以为 ReentrantLock 性能远超 synchronized**——现代 JDK 对两者都有优化，性能取决于具体场景；通常应按中断、超时、公平性和 Condition 等语义选型。
3. **公平锁默认值记反**——默认非公平。
4. **以为 lock() 期间能被 interrupt 唤醒**——lock() 不响应中断，要用 lockInterruptibly()。
5. **Condition 忘了先 lock 才能 await**——和 wait 必须持有 monitor 同理。

---

## 知识点 3：死锁

### 一句话本质

死锁是**一组线程互相持有对方需要的锁、谁都不肯先放**的永久阻塞；Java 内存里死锁线程不会自动解开，只能预防（破坏四条件之一）或事后靠工具发现。

### 关键机制 / 原理

**四个必要条件**（缺一不可，预防=破坏其中任意一个）：

```
① 互斥：资源一次只能被一个线程占用
② 请求与保持：拿着 A 还去要 B（不释放已有资源）
③ 不可剥夺：别人不能抢走你手里的锁
④ 循环等待：T1 等 T2 的锁，T2 等 T1 的锁（形成环）

对应破坏方案（面试重点）：
  破② → 一次性申请所有需要的锁（拿不齐就全退回）
  破④ → 【全局统一加锁顺序】——最实用的方案
  破③ → tryLock 超时放弃（ReentrantLock 的看家能力）
  破① → 通常破坏不了（锁本来就是互斥的）
```

**排查工具**（计划文档 Day 3 也要求）：`jstack <pid>` 直接输出 `Found one Java-level deadlock` 并给出互相等待的两个线程栈；或 `jconsole`/`jvisualvm` 的死锁检测页。

### 最小可运行代码示例

```java
public class DeadlockDemo {
    static final Object A = new Object(), B = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (A) {                        // t1 先拿 A
                sleep(100);                           // 确保 t2 拿到 B
                synchronized (B) { System.out.println("t1 got B"); }
            }
        });
        Thread t2 = new Thread(() -> {
            synchronized (B) {                        // t2 先拿 B —— 顺序相反！
                synchronized (A) { System.out.println("t2 got A"); }
            }
        });
        t1.start(); t2.start();
        // 两个线程永久卡住。jstack 会报 "Found one Java-level deadlock"
    }
    static void sleep(long ms) { try { Thread.sleep(ms); } catch (Exception ignored) {} }
}
```

修复：把 t2 改成同样先拿 A 再拿 B（统一顺序），循环等待条件消失，死锁不可能发生——这是计划文档 Day 2 实践任务「可复现死锁 + 统一加锁顺序修复」的标准答案。

### 面试高频问法 + 标准回答要点

**问法 1：死锁的四个必要条件？怎么避免？**

要点：四条件 + 至少说出两个破坏方案（统一加锁顺序最常用、tryLock 超时次之）。追问「怎么排查线上死锁」：jstack 抓线程栈找 deadlock 标记，或监控告警 + `ThreadMXBean.findDeadlockedThreads()` 程序化检测。

**问法 2：活锁和饥饿和死锁有什么区别？**

要点：死锁——阻塞不动；活锁——线程不阻塞但互相「礼貌谦让」反复重试白转（两人让路悖论），解法是重试加随机退避；饥饿——优先级/调度不公导致某线程永远拿不到资源（非公平锁下的可能现象）。

**问法 3：可重入锁能防死锁吗？**

要点：防「自我死锁」（同线程重入），防不了「交叉死锁」（跨线程循环等待）——接 D2-A 的可重入知识点。

### 常见误区 / 易错点

1. **四条件背成「三个」或漏「不可剥夺」**。
2. **以为 synchronized 可重入就死不了锁**——重入只管同一线程。
3. **以为 JVM 会自动检测并解开死锁**——不会，进程内死锁线程永久挂起（数据库的死锁检测会回滚受害者，Java 没有）。
4. **只想到锁，想不到「锁顺序统一」这类业务侧方案**——面试更欣赏预防思路而非事后排查。

---

## 知识点 4：CountDownLatch / CyclicBarrier / Semaphore

### 一句话本质

三个都是基于 AQS 的**协作工具**：CountDownLatch 是「一次性倒计时门闩」（等 N 件事完成）、CyclicBarrier 是「可复用的集体栅栏」（N 个线程互等到齐再一起走）、Semaphore 是「信号量配额」（最多 N 个线程同时进入）。

### 关键机制 / 原理

```
CountDownLatch：state=计数
  countDown() → state-1        await() → state==0 才放行
  一次性：到 0 后不可重置；应用「主线程等 N 个子任务全部完成」

CyclicBarrier：基于 ReentrantLock + Condition
  await() → 到达人数+1，不足 parties 就挂起；最后一个到达触发 barrierAction
  可复用（Cyclic=循环）；应用「多线程分头计算，全部到齐后合并/进入下一阶段」
  人为破坏（某线程 broken）整批失败，可 reset

Semaphore：state=许可数
  acquire() → 许可-1（不足则挂起）   release() → 许可+1
  应用「限流：数据库连接池、接口并发上限」；公平/非公平可选
```

**对比记忆表**：

| | CountDownLatch | CyclicBarrier | Semaphore |
|---|---|---|---|
| 角色 | 1 等 N（事件） | N 等 N（对齐） | 限流配额 |
| 复用 | 不可 | 可 | 持续 |
| 完成动作 | 无 | 可带合并回调 barrierAction | 无 |
| 底层 | AQS state | ReentrantLock+Condition | AQS state |

### 最小可运行代码示例

```java
import java.util.concurrent.*;

public class JucToolsDemo {
    public static void main(String[] args) throws Exception {
        // ① CountDownLatch：主线程等 3 个任务全部完成
        CountDownLatch latch = new CountDownLatch(3);
        for (int i = 0; i < 3; i++) {
            int id = i;
            new Thread(() -> {
                try { Thread.sleep((long)(Math.random()*500)); } catch (Exception ignored) {}
                System.out.println("task " + id + " done");
                latch.countDown();               // 完成一个减一
            }).start();
        }
        latch.await();                            // 阻塞到计数为 0
        System.out.println("all tasks done");

        // ② Semaphore：最多 2 个线程同时进入
        Semaphore sem = new Semaphore(2);
        for (int i = 0; i < 5; i++) {
            int id = i;
            new Thread(() -> {
                try {
                    sem.acquire();                // 抢许可，抢不到阻塞
                    System.out.println("enter " + id);
                    Thread.sleep(300);
                } catch (Exception ignored) {
                } finally { sem.release(); }      // ★ 归还许可
            }).start();
        }
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：CountDownLatch 和 CyclicBarrier 有什么区别？**

要点：一次性 vs 可复用；「等事件」vs「等彼此」；barrier 可带合并动作。追问「CountDownLatch 用完后想复用怎么办」：换 CyclicBarrier，或 new 一个新的 latch。

**问法 2：Semaphore 用在什么场景？**

要点：限流/资源池——连接池并发上限、接口 QPS 控制。追问「permits=1 是什么」：退化为互斥锁（但不限持有者，可以 A acquire B release，锁做不到）。

**问法 3：为什么他们的 countDown/acquire 是线程安全的？**

要点：底层 AQS 的 volatile state + CAS + 队列挂起——再一次回到 AQS，体现知识闭环。

### 常见误区 / 易错点

1. **countDown 少调一次**（异常路径漏掉，没放 finally）→ await 永久阻塞；防御写法 `await(10, TimeUnit.SECONDS)`。
2. **Semaphore release 在异常路径漏掉** → 许可泄漏，池慢慢枯死。
3. **把 CyclicBarrier 的 parties 和线程数搞混**。
4. **以为 await() 一定要 countDown 次数精确匹配**——latch 计数到 0 即放行，多了也没事，少了才卡死。

---

## 知识点 5：线程池执行流程（计划文档 Day 2 缺失、Day 13 必考，补强）

### 一句话本质

线程池用「池化复用」解决「线程创建销毁贵 + 无限线程会压垮系统」两个问题；它的核心是一套**有明确优先级的任务分流规则**——新任务先给核心线程、满了进队列、队列满了才开临时线程、全满了触发拒绝策略。

### 关键机制 / 原理

**七大构造参数**（必背，但按「一条任务的生命周期」串起来记）：

```
ThreadPoolExecutor(
    corePoolSize,       核心线程数：常驻，不回收（默认）
    maximumPoolSize,    最大线程数：核心+临时的上限
    keepAliveTime, unit 临时线程空闲多久被回收
    workQueue,          任务队列：核心满时任务先排队
    threadFactory,      线程工厂：命名、守护属性（排查问题的救命稻草）
    handler)            拒绝策略：全满时的处理

常用队列：LinkedBlockingQueue(默认无界!)/ArrayBlockingQueue(有界)/SynchronousQueue(不存任务，直接交接)
拒绝策略：AbortPolicy(默认,抛异常) / CallerRunsPolicy(调用者线程自己执行,可形成反压；线程池已关闭时不会执行任务)
         / DiscardPolicy(静默丢弃) / DiscardOldestPolicy(丢最老的)
```

**execute() 的分流流程**（高频必考，注意顺序）：

```
submit/execute(task)
  ├─ ① 运行线程数 < corePoolSize？
  │      是 → new Worker 执行（即使有空闲核心线程也不复用，直接建）
  ├─ ② 否 → 尝试入队 workQueue.offer
  │      成功 → 排队等核心线程取
  ├─ ③ 队列满 → 运行线程数 < maximumPoolSize？
  │      是 → 建临时线程执行
  └─ ④ 线程也到 max → 触发拒绝策略 handler.rejectedExecution
```

**经典追问：「为什么队列满了才开临时线程，而不是先开线程再入队？」**

标准答法：这是设计取舍——① 创建线程昂贵，队列（链表节点）便宜，任务抖动时先缓冲能避免线程数震荡；② 核心线程处理队列里的任务，比新建临时线程开销小；③ 如果「先开到 max 再入队」，突发流量会瞬间炸出大量线程。代价是「队列很大时 max 参数形同虚设」——所以生产上**必须用有界队列**。

**参数怎么定**（结合场景答，不要背公式）：

```
CPU 密集型：核心数 ≈ N核 + 1（多 1 个防止缺页等空闲浪费）
IO 密集型：  核心数 ≈ N核 * (1 + 等待时间/计算时间)，经验上 2N 起
但真正规范的做法：压测定参数 + 线程池参数动态化（如美团的方案，
监控队列水位自动调 core/max）
```

**Executors 快捷工厂的四大坑**（阿里规约高频题）：

```
newFixedThreadPool / newSingleThreadExecutor → LinkedBlockingQueue 无界
    → 任务堆积 → OOM
newCachedThreadPool → maximumPoolSize = Integer.MAX_VALUE
    → 线程无限增长 → OOM / 线程爆炸
newScheduledThreadPool → 无界 DelayedWorkQueue → 堆积 OOM
结论：生产必须手动 new ThreadPoolExecutor(有界队列+明确拒绝策略)
```

### 最小可运行代码示例

```java
import java.util.concurrent.*;

public class PoolDemo {
    public static void main(String[] args) {
        // 核心满→入队→开临时→拒绝 的完整演示
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                2, 4,                                   // 核心2，最大4
                30, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(2),            // 有界队列容量2
                new ThreadFactory() {
                    private int n = 0;
                    public Thread newThread(Runnable r) {
                        return new Thread(r, "biz-pool-" + (++n)); // ★必须命名
                    }
                },
                new ThreadPoolExecutor.CallerRunsPolicy()); // 未关闭时由调用者执行被拒任务

        for (int i = 1; i <= 8; i++) {                  // 8 个任务
            int id = i;
            pool.execute(() -> {
                System.out.println("task" + id + " on " + Thread.currentThread().getName());
                try { Thread.sleep(1000); } catch (Exception ignored) {}
            });
            System.out.printf("提交%d后: 活跃=%d 队列=%d%n",
                    id, pool.getActiveCount(), pool.getQueue().size());
        }
        pool.shutdown();
        // 预期观察：1,2 直接建核心线程；3,4 入队；5,6 开临时线程；
        // 7,8 触发 CallerRunsPolicy——由 main 线程执行并阻塞提交，形成反压
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：线程池的执行流程？**

要点：四步分流（核心→队列→临时→拒绝），能画出流程；重点说清「先入队后开线程」的设计取舍（上面的经典追问）。

**问法 2：线程池参数怎么设置？**

要点：CPU/IO 密集型公式 + 「公式只是起点，压测才是答案」+ 动态调参趋势。追问「你的项目里线程池怎么配的」：结合自己的项目（消息消费、模型调用等 IO 密集）给一个真实配置和理由——这是展示项目深度的机会。

**问法 3：为什么不让用 Executors？**

要点：四个快捷工厂各自的 OOM 风险（无界队列堆积 / 线程数无上限），结论手动创建 + 有界队列 + 命名线程工厂。追问「无界队列的 OOM 是堆 OOM 还是线程 OOM」：任务对象堆积是堆 OOM（unable to create native thread 是另一种，线程数耗尽）。

**问法 4：拒绝策略怎么选？**

要点：默认 Abort 抛异常让调用方感知；CallerRuns 让提交线程自己执行、反压上游（但要警惕阻塞了调用方的主流程）；不可丢的任务要自定义 handler（记日志 + 落库重试）。

### 常见误区 / 易错点

1. **流程顺序背反**——「先开到 max 再入队」是最常见错误答案。
2. **以为核心线程也受 keepAliveTime 回收**——默认不会（除非 allowCoreThreadTimeOut）。
3. **用无界队列却不自知**——newFixedThreadPool 的隐藏炸弹。
4. **shutdown 和 shutdownNow 混淆**——前者平滑（已提交任务跑完）、后者中断正在跑的并返回未执行任务。
5. **execute 和 submit 混淆**——submit 返回 Future、异常被吞进 Future 里（不调用 get 就看不到）；execute 直接走 uncaughtExceptionHandler。异常排查必考。

---

## 本批小结（面试串讲版）

> 「CAS 是 CPU 原子指令支撑的乐观重试，AtomicInteger 靠 volatile 保证可见、CAS 保证原子，三个局限是 ABA（版本号解决，引用场景才危险）、自旋空转、单变量；ReentrantLock 是 AQS（volatile state + 等待队列）上的可重入锁，比 synchronized 多可中断、超时、公平、多 Condition 四个能力，代价是必须 finally 解锁；死锁四条件互斥/请求保持/不可剥夺/循环等待，最实用的破法是全局统一加锁顺序和 tryLock 超时；JUC 三工具 CountDownLatch 等事件、CyclicBarrier 等彼此可复用、Semaphore 限流配额，全在 AQS 上；线程池分流是核心→队列→临时→拒绝四步，先入队后开线程是设计取舍，生产必须手动创建——有界队列加明确拒绝策略，Executors 快捷工厂全是 OOM 坑。」

---

## 自测清单（本批）

1. CAS 的三参数流程？AtomicInteger.incrementAndGet 的实现骨架？
2. ABA 问题怎么发生？解决方案？什么场景才真正需要解决？
3. CAS 的三个局限分别是什么？LongAdder 为什么在高并发下更快？
4. ReentrantLock 相比 synchronized 多哪四个能力？各自对应什么方法？
5. AQS 的核心三件套是什么？ReentrantLock 怎么用 state 表达重入？
6. 公平锁和非公平锁的差别？JDK 默认哪种？为什么？
7. 死锁四个必要条件？说出至少两个破坏方案及原理？
8. 自我死锁和交叉死锁的区别？可重入性防哪个？
9. CountDownLatch、CyclicBarrier、Semaphore 各自适合什么场景？哪个可复用？
10. 线程池 execute() 的四步分流顺序？为什么队列满了才开临时线程？
11. 七大参数分别是？keepAliveTime 管谁？
12. Executors 四个快捷工厂各有什么 OOM 风险？生产上怎么正确创建线程池？
13. CallerRunsPolicy 有什么副作用？
14. submit 和 execute 在异常处理上的区别？

---

*对应计划文档：Day 2「CAS、ReentrantLock、死锁、CountDownLatch/Semaphore/CyclicBarrier」+ Day 13 线程池考点（计划文档 Day 2 学习内容缺失的补强）。*
