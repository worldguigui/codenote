# Day 1-C：集合框架核心（ArrayList / fail-fast / HashMap / HashSet）

> 集合是校招 Java 面试**提问密度最高的单一板块**，其中 HashMap 一家就占了大半。追问链条通常是：「ArrayList 和 LinkedList 区别？」→「ArrayList 扩容过程？」→「遍历时删除元素报什么错？为什么？」→「讲讲 HashMap put 过程」→「1.7 和 1.8 有什么区别」→「为什么链表转红黑树？」→「自己写的类做 key 有什么要求？」（接 equals/hashCode）。

---

## 知识点 1：ArrayList 的结构与扩容

### 一句话本质

ArrayList 是**动态数组的封装**：底层一个 `Object[] elementData`，查改 O(1)、增删（尤其头部/中间插入）O(n)——它用「扩容时整体搬移」这一低频大代价，换取随机访问的高频小代价。

### 关键机制 / 原理

```
add 触发扩容的完整流程：

add(e)
  └─ ensureCapacityInternal(size+1)
       └─ 若 size+1 > elementData.length（容量不足）：
            grow()
              新容量 = 旧容量 * 1.5        ← int newCap = oldCap + (oldCap >> 1)
              若还不够（如首扩或 addAll 大批量）→ 直接取所需的最小容量
              Arrays.copyOf() ──► 分配新数组 + System.arraycopy 整体搬移
              （O(n) 的一次性开销）
```

关键细节（面试能说出的越多越好）：

- **懒初始化**：`new ArrayList<>()` 时 elementData 是**空数组**，第一次 add 才分配 10（默认容量 `DEFAULT_CAPACITY`）。
- **1.5 倍**：不是 2 倍（区别于 HashMap 的 2 倍），是 `oldCap + (oldCap >> 1)`。
- **`size` 与 `capacity` 是两个概念**：size 是元素个数，capacity 是数组长度；`size()` 永远不等于数组长度。
- **`trimToSize()`** 可把容量收缩到 size。
- **`RandomAccess` 标记接口**：ArrayList 实现它，表示支持高效随机访问——`Collections` 内部据此对它选用下标循环而非迭代器遍历（标记接口用途的活例子）。
- **`remove(int)` 之后 get**：数组搬移，复杂度 O(n)；批量删除推荐从后往前遍历或 `removeIf`。

**ArrayList vs LinkedList 对比**（高频第一问）：

| 维度 | ArrayList | LinkedList |
|---|---|---|
| 底层 | Object[] | 双向链表（Node：item/prev/next） |
| 随机访问 | O(1) | O(n)（从头/尾数一半路） |
| 尾部插入 | 均摊 O(1) | O(1) |
| 头部/中间插入删除 | O(n)（搬移） | O(1)*（找到位置本身 O(n)，*号处面试官会抓） |
| 内存 | 数组连续、缓存友好 | 每节点额外两个引用，内存碎片化，CPU 缓存不友好 |

面试加分点：**实践中几乎总是 ArrayList 更快**——链表理论上的「插入 O(1)」被「定位 O(n)」抵消，且数组连续内存对 CPU 缓存友好。说「插入多用 LinkedList」是典型的教科书式错误答案。

### 最小可运行代码示例

```java
import java.util.*;

public class ArrayListDemo {
    public static void main(String[] args) throws Exception {
        List<Integer> list = new ArrayList<>(0);   // 无参构造：懒分配
        // 反射看 capacity（面试口头说结论即可，代码仅验证用）
        var f = ArrayList.class.getDeclaredField("elementData");
        f.setAccessible(true);
        Object[] arr = (Object[]) f.get(list);
        System.out.println("初始容量: " + arr.length); // 0（懒初始化）

        list.add(1);
        arr = (Object[]) f.get(list);
        System.out.println("首次 add 后: " + arr.length); // 10

        for (int i = 2; i <= 16; i++) list.add(i);
        arr = (Object[]) f.get(list);
        System.out.println("15 个元素后: " + arr.length); // 15（10 * 1.5）
        System.out.println("size: " + list.size());       // 16 —— size ≠ capacity
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：ArrayList 扩容机制？为什么是 1.5 倍不是 2 倍？**

要点：流程如上（1.5 倍 + copyOf 搬移）。1.5 倍的答法：是「扩容频率」与「内存浪费」的折中——2 倍尾部空间浪费更多，1.5 倍下旧数组搬移次数与空间利用率较均衡。**不确定标注**：「1.5 倍防内存碎片」这类定量解释 JDK 官方文档没有明确说明，面试说到「折中」即可，不要过度演绎。

**问法 2：`Arrays.asList()` 返回的数组能 add 吗？**

要点：不能——返回的是 `Arrays` 内部的 `ArrayList`（同包私有类），**不是** `java.util.ArrayList`，无 add/remove（抛 UnsupportedOperationException）。追问「怎么转成真正可用的 List」：`new ArrayList<>(Arrays.asList(...))`。

**问法 3：ArrayList 是线程安全的吗？并发下怎么办？**

要点：不安全——并发 add 可能丢元素、size 错乱、扩容时读到空。方案按历史排：`Vector`（方法 synchronized，已过时，不推荐）→ `Collections.synchronizedList`（包装层加锁）→ **`CopyOnWriteArrayList`**（读不加锁、写时复制整个数组，适合读多写少）。这是引向并发的桥接问题，会接着问。

### 常见误区 / 易错点

1. **以为 `new ArrayList<>()` 立刻分配 10 个位置的数组**——懒初始化。
2. **「插入多就选 LinkedList」**——忽略了定位的 O(n) 与缓存不友好，实践结论相反。
3. **混淆 size 与 capacity**。
4. **在 for 循环里按下标连续 `remove`**——删除后数组前移，导致跳元素；应倒序遍历或用迭代器。
5. **以为 ArrayList 能存基本类型**——泛型只支持引用类型，`List<int>` 不合法，装箱带来开销。

---

## 知识点 2：Iterator 与 fail-fast

### 一句话本质

Iterator 把「遍历」和「容器内部结构」解耦——调用方不需要知道底层是数组还是链表；而 fail-fast 是迭代过程中**检测到结构被外部修改就立即抛异常**的失败策略，目的是防止「遍历到一个已经错位的结构」。

### 关键机制 / 原理

fail-fast 靠一个**修改计数器**实现：

```
AbstractList/HashMap 内部维护 int modCount（结构性修改次数）
  add / remove / 扩容 … 每次都 modCount++

new Iterator 时记下 int expectedModCount = modCount
  每次 next() / remove() 都先检查：
      if (modCount != expectedModCount)
          throw new ConcurrentModificationException();
```

> **文档补充：** fail-fast 的准确边界——它检查的是【结构性修改】（增删），不检测【值修改】（`set(i, x)` 改元素值不会触发）；它是"尽力而为"的机制，Javadoc 明确说不保证抛异常（依赖 modCount 恰好变化），不能作为程序正确性依据。多线程并发修改时可能碰巧不抛异常，这是它的已知弱点。

**正确的删除方式——迭代器自己的 remove**：

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if ("b".equals(it.next())) {
        it.remove();   // ✓ 迭代器内部会同步 expectedModCount = modCount
    }
}
// it.remove() = 删掉"刚 next 出来的那一个"，同时让游标回退一位，不破坏遍历状态
```

JDK 8+ 更简洁的替代：`list.removeIf(e -> "b".equals(e))`（内部也用迭代器 + 计数同步）。

### 最小可运行代码示例

```java
import java.util.*;

public class FailFastDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("a", "b", "c", "d"));

        // ✗ 方式一：增强 for 里直接 remove —— 抛 CME
        try {
            for (String s : list) {
                if ("b".equals(s)) list.remove(s);
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("增强for中remove: " + e.getClass().getSimpleName());
        }

        // ✗ 方式二："碰巧不报错"的陷阱 —— 删除倒数第二个元素不抛异常！
        List<String> l2 = new ArrayList<>(List.of("a", "b", "c", "d"));
        for (String s : l2) {
            if ("c".equals(s)) l2.remove(s);   // c 是倒数第二个
        }
        System.out.println("删倒数第二个: " + l2);  // [a, b, d] 且没抛异常！
        // 原因：remove 后 hasNext() 判断 cursor==size，删除后 size 减一，
        // 游标恰好等于 size，hasNext 返回 false，直接退出——没走到检查点

        // ✓ 方式三：Iterator.remove
        List<String> l3 = new ArrayList<>(List.of("a", "b", "c", "d"));
        for (Iterator<String> it = l3.iterator(); it.hasNext(); ) {
            if ("b".equals(it.next())) it.remove();
        }
        System.out.println("Iterator.remove: " + l3);  // [a, c, d]

        // ✓ 方式四：JDK 8+ removeIf
        l3.removeIf(s -> s.equals("c"));
        System.out.println("removeIf: " + l3);         // [a, d]
    }
}
```

「删倒数第二个不抛异常」这个陷阱是区分背题者和真懂的人的试金石——机制上讲得清「为什么恰好逃过检查」，面试官就知道你不是背的。

### 面试高频问法 + 标准回答要点

**问法 1：遍历 ArrayList 时删除元素为什么会抛 ConcurrentModificationException？**

要点：modCount 机制（见上）+ 给出 `it.remove()` 正确方案。追问「for-each 的本质」：编译器语法糖，集合走 Iterator、数组走普通下标循环——所以 for-each 里改结构同样会触发 fail-fast。

**问法 2：fail-fast 能保证一定抛异常吗？**

要点：不能，Javadoc 明确「尽力而为」；举「删倒数第二个元素不抛」的反例。追问「fail-safe 是什么」：`CopyOnWriteArrayList`、`ConcurrentHashMap` 的迭代器遍历的是快照/安全视图，不抛 CME，但可能读到旧数据——fail-fast 牺牲遍历安全性换取低开销，fail-safe 牺牲实时性换取遍历安全。

**问法 3：`it.remove()` 和 `list.remove(i)` 有什么区别？**

要点：前者同步 expectedModCount 且游标回退，遍历状态自洽；后者只改容器让 modCount+1，迭代器下次 next 就检测到不一致。

### 常见误区 / 易错点

1. **以为所有「遍历中删除」都会抛异常**——倒数第二个元素反例。
2. **以为改值（set）也触发 fail-fast**——只查结构性修改。
3. **以为 CME 一定意味着多线程**——单线程下迭代中直接改容器就是最常见来源。
4. **Map 的 for-each 里 `map.remove(key)` 同理抛 CME**——正确做法是 `Iterator<Map.Entry<K,V>>` + `it.remove()`，或 `entrySet().removeIf(...)`。
5. **以为 fail-fast 是 ConcurrentHashMap 不抛异常的原因**——那是 fail-safe 设计，两回事。

---

## 知识点 3：HashMap 的结构、put 流程、扩容与树化

### 一句话本质

HashMap 用「**数组 + 链表 + 红黑树**」的混合结构实现 O(1) 期望的键值存取：key 的 hashCode 决定落在哪个桶，冲突就串链表，链表太长退化成红黑树兜底，元素太多就扩容 rehash 重排。

### 关键机制 / 原理

**先区分哈希与键相等**：HashMap 不是把 `hashCode` 本身当作 key。它先用 hash 定位桶；桶内节点保存 hash、key 和 value，随后比较 hash，并用引用相同（`==`）或 `equals()` 判断是否为同一个键。因此，不同对象即使 `hashCode()` 相同，只要 `equals()` 为 `false`，仍可作为两个不同键共存于同一桶；若 `equals()` 为 `true`，则必须遵守相同 hashCode 的约定，后一次 put 会更新已有键的 value。

**① hash 扰动**

```java
// JDK 8：让高位参与定位，减少因低位相同造成的碰撞
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**② 定位桶**：容量恒为 2 的幂（所以可以用位运算）：

```java
// n 为容量（2 的幂），等价于 hash % n，但位运算更快
index = (n - 1) & hash;
```

**③ put 全流程（JDK 8）**：

```
put(key, value)
  ├─ 1. 计算 hash(key)
  ├─ 2. table 为空 → 先 resize() 初始化
  ├─ 3. (n-1)&hash 定位桶，桶为空 → 直接放入新 Node
  ├─ 4. 桶不空 →
  │     ├─ 4a. 首节点 key 相同(hash 相等且 equals) → 覆盖 value
  │     ├─ 4b. 首节点是 TreeNode → 走红黑树插入
  │     └─ 4c. 遍历链表：
  │           ├─ 找到相同 key → 覆盖
  │           └─ 到尾仍没有 → 尾插法追加【JDK 7 是头插】
  │                 插入后若链表长度 ≥ 8(TREEIFY_THRESHOLD)
  │                 且 数组容量 ≥ 64 → 链表转红黑树
  │                 容量 < 64 → 只扩容不树化
  └─ 5. ++size > threshold(容量×0.75) → resize() 扩容为 2 倍
```

**④ 树化的两个阈值**（面试必问「为什么是 8 和 6」）：

- **8**：链表节点数服从泊松分布，默认参数下单个桶达到 8 的概率约千万分之一——树化是极端冲突的**兜底防御**（防哈希碰撞攻击），不是常态路径。树节点占内存约是链表节点的 2 倍，不轻易启用。
- **退化为链表的阈值是 6**：不是 8，留出缓冲带避免在 7/8 之间反复树化↔链表化抖动。
- **64**：小容量下冲突多说明整体元素少而容量不够，扩容（rehash 重排）比树化更治本。

**⑤ 扩容 rehash 的 JDK 8 优化**：容量翻倍后，每个节点的新位置只有两种可能——`原位置` 或 `原位置+旧容量`，判断依据只需看 hash 新增的那一位是 0 还是 1：

```
旧容量 n=16, 新容量 32
hash 在 bit4(第5位) 上是 0 → 新 index 不变
hash 在 bit4 上是 1        → 新 index = 原index + 16
（JDK 7 需要每个节点重新取模；JDK 8 按高低位拆成两条链，一次完成）
```

**⑥ JDK 7 vs JDK 8 的核心差异（高频对比题）**：

| | JDK 7 | JDK 8 |
|---|---|---|
| 结构 | 数组 + 链表 | 数组 + 链表 + 红黑树 |
| 插入方式 | **头插**（新节点插链表头） | **尾插** |
| 扩容 rehash | 逐节点重新取模 | 按高低位拆两条链 |
| 并发扩容风险 | **头插法 + 并发扩容会导致链表成环 → get 时 CPU 100% 死循环** | 尾插消除成环，但**仍然线程不安全**（可能丢数据） |
| 初始定位 | 先扩容判断 | 先插入后按需扩容（大致） |

> **文档补充：** JDK 7「并发扩容链表成环」是经典题，但注意**JDK 8 的 HashMap 依然不是线程安全的**——尾插只是消除了成环这一种事故，并发 put 仍会丢数据、size 错乱。面试如果说「JDK 8 用了红黑树所以线程安全了」就是大错。并发场景答案永远是 ConcurrentHashMap。

**⑦ HashSet 与 HashMap 的关系**（计划文档明确要求）：HashSet 就是**只使用 key 部分的 HashMap**——内部持有一个 `HashMap<E,Object>` 实例，add(e) 就是 `map.put(e, PRESENT)`，PRESENT 是一个共享的哑值对象。所以 HashSet 的去重机制完全依赖 equals/hashCode 约定，与 D1-B 的知识闭环。

### 最小可运行代码示例

```java
import java.util.*;

public class HashMapDemo {
    public static void main(String[] args) {
        // ① 定位是 (n-1)&hash：容量 16 时，index 只能是 0~15
        Map<String, Integer> m = new HashMap<>();   // 懒初始化，table 此时为 null
        m.put("A", 1);      // 第一次 put 触发 resize()，容量变 16
        m.put("B", 2);
        m.put("A", 99);     // 相同 key → 覆盖 value（put 返回旧值 1）

        // ② null key 的特殊处理：hash(null)=0 → 永远落在 0 号桶
        m.put(null, 0);
        System.out.println(m.get(null));   // 0 —— HashMap 允许 1 个 null key

        // ③ 容量与阈值验证
        Map<String, Integer> m2 = new HashMap<>(16);
        for (int i = 0; i < 12; i++) m2.put("k" + i, i);
        // 12 = 16 * 0.75（threshold），下一个 put 触发扩容
        m2.put("k12", 12);  // size 变 13 > 12 → resize 成 32
        // 经验法则：预估容量 n 时，new HashMap<>(n / 0.75 + 1) 或直接给 2 的幂

        // ④ HashSet 去重 = HashMap key 去重，依赖 equals/hashCode
        Set<String> s = new HashSet<>();
        s.add("x"); s.add("x");
        System.out.println(s.size());      // 1 —— 底层 map.put("x",PRESENT)
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：讲一下 HashMap 的 put 过程。**

要点：按上面 5 步流程讲（hash 扰动 → 定位 → 空桶直放 / 冲突三岔口 → 树化判断 → 扩容判断）。讲完面试官通常追问树化阈值（8/6/64 三件套，说出泊松分布背景和「兜底防御」定位）。

**问法 2：为什么容量是 2 的幂？**

要点：让 `(n-1)&hash` 等价于取模且为位运算；同时保证 (n-1) 的二进制全 1，使 hash 的每一位都能参与定位、分布均匀。追问「我传 new HashMap<>(10) 会怎样」：tableSizeFor() 向上取整到 16。

**问法 3：为什么树化阈值是 8、退化是 6、还要求数组容量 ≥ 64？**

要点：泊松分布下概率极低（防碰撞攻击的兜底）；6 留缓冲防抖动；小容量优先扩容治本，树节点内存代价大。追问「红黑树相比 AVL 为什么选它」：插入删除旋转次数少、近似平衡（最长路径 ≤ 2×最短），读写场景综合更优。

**问法 4：HashMap 1.7 和 1.8 的区别？1.8 并发安全吗？**

要点：结构/插入方式/rehash 优化三差异 + 1.7 头插成环死循环事故；**1.8 仍线程不安全**，并发用 ConcurrentHashMap。追问「ConcurrentHashMap 1.7/1.8 差异」可简单答「1.7 分段锁 Segment → 1.8 CAS + synchronized 锁单桶」。

### 常见误区 / 易错点

1. **以为 HashMap 线程安全**（1.8 红黑树救不了它）；同理 HashTable 是全表锁，已过时。
2. **树化条件只答「链表长度 8」**——漏掉「容量 ≥ 64 才树化，否则先扩容」，这是最常见的半分答案。
3. **以为扩容发生在 put 开头**——JDK 8 是插入元素**之后**判断 size 超 threshold 才扩。
4. **get 的时间复杂度答「O(1)」**——严格说是「期望 O(1)」，最坏（退化前）O(n)、树化后 O(log n)。
5. **以为 `Map.of` / `List.of` 也是普通集合**——它们是不可变集合，add/remove 直接抛 UnsupportedOperationException（与 Arrays.asList 陷阱同属「不可变集合」考点）。
6. **自定义类做 key 忘记重写 equals/hashCode**——put 后 get 返回 null（D1-B 知识点 3 的直接应用，计划文档 Day 1 实践任务指定要写这个验证）。

---

## 本批小结（面试串讲版）

> 「ArrayList 是懒初始化的动态数组，扩容 1.5 倍整体搬移，随机访问 O(1)——实践里几乎总比 LinkedList 快，因为数组对 CPU 缓存友好。迭代器的 fail-fast 靠 modCount 计数器检测结构性修改，是尽力而为的防御，遍历中删元素只能用 Iterator.remove 或 removeIf。HashMap 是数组+链表+红黑树：hash 高低位扰动、(n-1)&hash 定位、冲突尾插、链表满 8 且容量满 64 才树化、size 超 0.75 容量翻倍且 rehash 只看新增位；JDK 8 修了 1.7 头插成环的并发死循环，但它依然线程不安全。HashSet 本质是只用 key 的 HashMap。」

---

## 自测清单（本批）

1. `new ArrayList<>()` 后立刻反射看 elementData 长度是多少？第一次 add 后呢？
2. ArrayList 扩容倍数？扩容的搬移动作是哪个方法完成的？
3. 「插入删除多应该用 LinkedList」这句话错在哪？
4. ConcurrentModificationException 的检测机制是什么？它检查「值修改」吗？
5. 删除倒数第二个元素为什么恰好不抛 CME？这说明 fail-fast 有什么性质？
6. for-each 遍历 Map 时想删 entry，三种正确写法是什么？
7. HashMap 的 hash 扰动为什么是 `h ^ (h >>> 16)`？容量为什么必须是 2 的幂？
8. 链表树化的完整条件是什么（几个数字、各是什么含义）？退化阈值为什么是 6 不是 8？
9. JDK 8 扩容 rehash 为什么只需看 hash 的一个二进制位？新位置有哪两种可能？
10. JDK 8 的 HashMap 并发下安全吗？1.7 的「成环」事故是怎么发生的（哪两个机制叠加）？
11. `new HashMap<>(10)` 实际容量是多少？预估存 1000 条应该给多大初始容量？
12. HashSet 的 add 内部调用什么？为什么 HashSet 去重完全依赖 equals/hashCode？

---

*对应计划文档：Day 1「集合」部分（ArrayList、Iterator/fail-fast、HashMap、HashSet 与 HashMap 的关系）。*
