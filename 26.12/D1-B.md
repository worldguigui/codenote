# Day 1-B：String 不可变、常量池、`==`/`equals`/`hashCode`

> 这三个知识点通常被面试官连成一串追问：「String 为什么不可变？」→「那 `s += "b"` 是改了什么？」→「常量池是什么？」→「`==` 和 `equals` 区别？」→「那 HashMap 的 key 用 String 安全吗？自己写的类呢？」。

---

## 知识点 1：String 不可变

### 一句话本质

String 对象一旦创建，内部存储的字符序列**永远不能被修改**——所有看似「修改」的方法（`concat`、`substring`、`replace`、`toUpperCase`……）实际都是**返回一个新的 String 对象**，原对象纹丝不动。不可变是 String 被 JVM 特殊优化的前提。

### 关键机制 / 原理

不可变是靠「三重锁」实现的：

```
public final class String {          ← 锁1: final 类，杜绝子类重写破坏不变性
    private final byte[] value;      ← 锁2: private + final 引用，外部拿不到、类内不换指向
    private final byte coder;        // JDK 9+: LATIN1 / UTF16 编码标记
    private int hash;                // 缓存的 hashCode，默认 0（不可变才敢缓存）
    // 没有任何方法会写 value 数组的元素  ← 锁3: 无修改器(mutator)
}
```

注意 `value` 是 `final` 只锁住**引用指向**——数组元素本身仍可写，真正保证是「String 类内部从不写它 + 外部访问不到它」。这是面试的深层考点：`final` 数组 ≠ 不可变数组。

**为什么要设计成不可变（四个理由，面试按价值排序答）：**

1. **支持常量池共享**——多个引用安全地共享同一对象，前提是没人能改它；
2. **hashCode 可缓存**——String 内容不变，hash 只算一次（懒计算），HashMap/HashSet 大量以 String 为 key，性能关键；
3. **线程安全**——不可变对象天然线程安全，无需同步；
4. **安全性**——文件路径、网络地址、数据库连接串等如果可变，`checkURL()` 通过后又被另一线程改掉，会造成 TOCTOU 类安全问题；类加载器用类名字符串同理。

> **文档补充：** JDK 9 起内部存储从 char[] 改为 byte[] + coder（Compact Strings，JEP 254）：纯 ASCII/Latin-1 字符串每个字符只占 1 字节（原来 char 占 2 字节），中文等仍用 UTF-16 编码（coder=UTF16）。这是「JDK 8 与新版本差异」的真实案例，面试提一句是加分项。另一个版本差异：substring 在 JDK 7u6 之前共享底层大数组（老资料常说 substring 有内存泄漏风险），之后改为复制，这一老知识已过时。

### 最小可运行代码示例

```java
public class StringImmutable {
    public static void main(String[] args) {
        String s = "hello";
        s.concat(" world");            // 返回新对象，但没人接收它
        System.out.println(s);         // hello  ← 原对象没变

        s = s.toUpperCase();           // 引用 s 换指向新对象，旧对象等 GC
        System.out.println(s);         // HELLO

        // "修改"只会产生新对象，堆上可能积累大量中间字符串
        String out = "";
        for (int i = 0; i < 10000; i++) {
            out += i;                  // ✗ 每轮循环 new 一个 StringBuilder + 一个 String
        }
        // 正确做法：循环拼接必须用 StringBuilder
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 10000; i++) sb.append(i);   // ✓ 一个对象搞定
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：String 为什么设计成不可变？**

要点：先答「怎么实现的」（final 类 + private final 数组 + 无修改器），再答「为什么值得」（常量池共享 / hash 缓存 / 线程安全 / 安全性），最后可以带一句 JDK 9 compact strings 显示你知道版本演进。

**问法 2：`s += "b"` 到底发生了什么？**

要点：编译器实际生成 `s = new StringBuilder(s).append("b").toString()`（单条语句时）——创建了新对象，s 只是引用换了指向；因此循环拼接 O(n²) 次对象操作，要用 StringBuilder。追问「StringBuilder 和 String 区别」：StringBuilder 可变、非线程安全；StringBuffer 可变、方法加 synchronized 线程安全但更慢。

**问法 3：既然不可变，为什么还有 StringBuilder？**

要点：不可变意味着「每次改都要新建对象+复制」，高频修改场景代价大；StringBuilder 内部维护可扩容的 char[]/byte[]，原地修改，只在最后 `toString()` 时复制一次。

### 常见误区 / 易错点

1. **以为 `s.concat()` 修改了原字符串**——返回值被忽略是最常见的编译无误但逻辑错误。
2. **以为 `final char[] value` 使数组不可变**——final 只锁引用，数组元素仍可改；不可变靠的是「不写它」。
3. **循环里用 `+=` 拼接**——经典性能题，必答 StringBuilder。
4. **混淆 String 与 char[]**——`getChars()`/`toCharArray()` 会复制出来，改副本不影响原 String。
5. **以为 `String.valueOf`/`new String` 有区别地修改内容**——都只是创建新对象。

---

## 知识点 2：字符串常量池

### 一句话本质

JVM 维护一张 **StringTable**（字符串规范实例表，JDK 7 起位于堆中），为字符串字面量和 `intern()` 提供可共享的规范引用。相同内容的字面量通常解析到同一个规范实例；但普通 `new String(...)` 仍可创建独立对象，StringTable 不会自动去重程序创建的所有 String 对象。

### 关键机制 / 原理

```
执行 String s = "abc" 的流程：
  字面量 "abc" ──查 StringTable──► 已存在? 直接返回池中引用
                              └─► 不存在? 在池中创建，再返回引用
  （相同字面量使用规范引用；不要据此推断所有相同内容的 String 对象都只有一份）

执行 new String("abc")：
  ① 求值字面量 "abc" 时会取得其规范引用（必要时加入 StringTable）
  ② 再在堆中 new 一个独立的 String 对象
  （字面量引用与 new 出来的对象是两个不同引用）
```

**版本差异（高频考点）：**

| | JDK 6 | JDK 7+ |
|---|---|---|
| StringTable 位置 | 永久代（PermGen） | 堆（Heap） |
| `intern()` 行为 | 堆中字符串会**复制一份**进常量池，返回池中拷贝的引用 | 堆中已有同内容字符串时，池中只**记录该堆对象的引用**，不再复制 |

JDK 7 的 `intern()` 改变催生了一个经典陷阱题：

```java
String s = new String("a") + new String("b");  // 堆中新对象 "ab"，池中此时没有 "ab"
String s2 = s.intern();   // 池中没有 "ab" → 只记录 s 的引用 → s2 就是 s
System.out.println(s == s2);  // JDK 7+ 输出 true（JDK 6 是 false）

String t = new String("ab");
String t2 = t.intern();   // 池中已有 "ab"（上面那行已经放进了 s 的引用）
System.out.println(t == t2);  // false
```

另一组必会题——**编译期常量折叠**：

```java
String a = "ab";
String b = "a" + "b";           // 两个常量相加，编译期直接折叠为 "ab"
System.out.println(a == b);     // true，b 指向同一个池对象

String c = "a";
String d = c + "b";             // 含变量，运行期才拼接 → 堆中新对象
System.out.println(a == d);     // false
final String e = "a";
System.out.println(a == e + "b"); // true！final 常量同样参与编译期折叠
```

### 面试高频问法 + 标准回答要点

**问法 1：`new String("abc")` 创建了几个对象？**

要点：标准答案「1 个或 2 个」——池中无 `"abc"` 时创建 2 个（池 1 + 堆 1），池中已有则只 new 堆中 1 个。能主动说出这个分支条件，就超过了答「2 个」的多数人。

**问法 2：`intern()` 有什么用？JDK 7 前后有什么区别？**

要点：强制返回池中规范实例，适合程序里有大量重复字符串时去重；JDK 6 复制进永久代（有 PermGen 溢出风险），JDK 7 起只存引用、对象留堆。追问「什么场景用 intern」：大量重复字符串（如解析日志的 token）先 intern 再存，配合 `-XX:StringTableSize` 调优（JDK 8 默认 60013，JDK 11+ 起步更大）。

**问法 3：常量池在哪？只有 String 吗？**

要点：JDK 7 起 StringTable 在堆；运行时常量池（Class 文件常量池的运行形态）在 JDK 8 起随元空间在本地内存。常量池除字符串外还存类名、方法名、字面量数值等符号引用。

### 常见误区 / 易错点

1. **以为常量池是独立于堆的一块内存**——JDK 7 起 StringTable 就在堆里，老资料说的「方法区/永久代」已过时。
2. **`==` 比较 new 出来的 String**——永远 false（除非同一引用），`==` 只适合字面量与 intern 场景。
3. **变量参与拼接就不走常量池**——运行期 StringBuilder 拼接产生堆新对象；但 `final` 常量会触发编译期折叠，一正一反两个 case 都要会。
4. **以为 `intern()` 总能省内存**——若字符串各不相同，intern 反而增加 StringTable 负担。

---

## 知识点 3：`==`、`equals()`、`hashCode()` 约定

### 一句话本质

`==` 比较的是**同一个东西吗**（基本类型比值，对象比引用/地址）；`equals()` 应该表达**逻辑上相等吗**（由类自定义）；`hashCode()` 是给哈希容器用的**快速分桶摘要**——三者构成一套约定：**equals 相等则 hashCode 必须相等**。

### 关键机制 / 原理

`Object` 的默认 `equals()` 就是 `==`；不重写的话「逻辑相等」不存在。`hashCode()` 的价值在哈希容器里的查找流程：

```
HashMap.get(key) 的两段式查找：
  hashCode() ──► 定位桶（O(1)，快速缩小范围）
  equals()   ──► 桶内逐个精确比对（可能 O(n)，但范围小）

hashCode 是"粗筛"，equals 是"精查"——所以两者缺一不可
```

**约定三条**：① equals 相等 → hashCode 必须相等；② hashCode 相等 → equals 未必相等（哈希冲突合法）；③ equals 不等 → hashCode 尽量不等（降低冲突，性能考虑）。违反①的直接后果——**重写了 equals 不重写 hashCode，对象放进 HashMap 后找不到**：

```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
    @Override public boolean equals(Object o) {
        if (!(o instanceof Point)) return false;
        Point p = (Point) o;
        return x == p.x && y == p.y;
    }
    // 忘了重写 hashCode！
}

Map<Point, String> m = new HashMap<>();
m.put(new Point(1, 2), "A");
System.out.println(m.get(new Point(1, 2)));  // null！
// 两个 equals 相等的对象 hashCode 不同 → 落进不同桶 → get 粗筛阶段就失败
```

**String 的示范**：重写 equals（逐字符比较）的同时重写 hashCode（`s[0]*31^(n-1) + ...` 的多项式），并懒缓存结果——不可变性保证了缓存安全，这里和知识点 1 形成闭环。

### 最小可运行代码示例

```java
import java.util.*;

public class EqualsHashDemo {
    public static void main(String[] args) {
        // ① == vs equals：String 场景
        String s1 = "abc";
        String s2 = new String("abc");
        System.out.println(s1 == s2);          // false：不同对象
        System.out.println(s1.equals(s2));     // true：内容相等
        System.out.println(s1 == s2.intern()); // true：intern 返回池中对象

        // ② Integer 缓存池：== 的经典变形题
        Integer a = 127, b = 127;
        System.out.println(a == b);            // true：装箱走 IntegerCache(-128~127)
        Integer c = 128, d = 128;
        System.out.println(c == d);            // false：超出缓存，各自 new
        System.out.println(c.equals(d));       // true：包装类一律用 equals

        // ③ 完整正确写法：equals + hashCode 成对重写
        record Key(int id) {}                  // JDK 16+：record 自动生成两者
        Map<Key, String> m = new HashMap<>();
        m.put(new Key(1), "A");
        System.out.println(m.get(new Key(1))); // "A" ✓
    }
}
```

> **文档补充：** JDK 8 中你需要手写 equals/hashCode（或用 IDE / `Objects.hash` 生成）；JDK 16+ 的 record 类型自动生成正确的两者，这是「值对象」的官方答案。另外 JDK 17 没有改变 Integer 缓存行为，默认仍是 -128~127（上限可用 `-XX:AutoBoxCacheMax` 调整）。

### 面试高频问法 + 标准回答要点

**问法 1：`==` 和 `equals` 的区别？**

要点：① `==` 对基本类型比值、对引用类型比地址；② Object 默认 equals 即 `==`，String 等类重写为内容比较；③ 补一刀 Integer 缓存变形题主动展示深度（`127==127` true、`128==128` false）。追问「为什么要重写 equals」：默认实现不表达业务上的「逻辑相等」，如两个 id 相同的 User 应视为同一用户。

**问法 2：为什么重写 equals 必须重写 hashCode？HashMap 会出什么问题？**

要点：哈希容器查找是 hashCode 定桶 + equals 精查的两段式；只重写 equals 时两个逻辑相等的对象 hashCode 不同、落不同桶，`get(new Key)` 返回 null。追问「反过来只重写 hashCode 行不行」：行，但 equals 用默认 `==`，等于没实现逻辑相等。

**问法 3：equals/hashCode 约定具体是什么？违反会怎样？**

要点：三条约定（见上文）；违反①造成哈希容器行为错误，违反③只是性能差不算 bug。追问「equals 写法要求」：自反、对称、传递、一致、对 null 返回 false；推荐 `Objects.equals()` / `Objects.hash()` 防 NPE。

### 常见误区 / 易错点

1. **以为 `==` 对 String「有时也能比较内容」**——字面量恰好共享池对象才 true，纯属巧合，不能依赖。
2. **Integer 用 `==` 比较**——缓存池范围内恰好 true，是面试最爱设的陷阱；包装类永远用 equals / `intValue()`。
3. **用可变字段做 HashMap key 后修改它**——put 时按原 hashCode 落桶，修改后 get 按新 hashCode 找桶，直接丢失（这就是计划文档 Day 1 闭卷验收里「key 字段不宜修改」的机制解释）。
4. **equals 参数类型写成重载**：`equals(Point p)` 是重载不是重写，`map.get` 传 Object 走的还是原生 equals——必须写 `equals(Object o)`，配合 `@Override` 防笔误。
5. **instanceof 与 getClass() 之争**：equals 用 instanceof 允许子类相等，可能破坏对称性（子类追加字段时）；JDK 源码多数用 getClass() 或 final 类避免此问题——能提到这一点是超出校招平均线的回答。

---

## 本批小结（面试串讲版）

> 「String 不可变靠 final 类 + private final 数组 + 无修改器实现，换来了常量池共享、hashCode 缓存、线程安全和安全性（JDK 9 起底层还是 byte[] + coder 的紧凑存储）。常量池是堆里的 StringTable，字面量自动复用、`new` 必然绕开、JDK 7 起 `intern()` 只存引用不再复制。`==` 比地址、equals 比逻辑相等、hashCode 负责哈希容器分桶——equals 相等则 hashCode 必须相等，所以自定义类做 key 必须成对重写，且 key 的字段插入后不能改；包装类的 `==` 还要小心 -128~127 的缓存陷阱。」

---

## 自测清单（本批）

1. String 不可变的「三重锁」是什么？`final byte[] value` 本身能保证不可变吗？
2. 不可变设计带来哪四个好处？按面试价值排序。
3. `s.concat("b")` 的返回值没人接收，s 变了吗？为什么？
4. 循环里 `+=` 拼接字符串有什么问题？正确写法？StringBuilder 和 StringBuffer 区别？
5. `String s = "abc"` 和 `new String("abc")` 的创建流程有什么不同？各创建几个对象？
6. `new String("a")+new String("b")` 之后调用 `intern()`，`s == s.intern()` 在 JDK 7+ 的结果？为什么？
7. `"a"+"b"` 与 `变量+"b"` 在常量池行为上有什么本质区别？`final` 变量呢？
8. 重写 equals 不重写 hashCode，HashMap 会发生什么？具体死在哪一步（定桶还是精查）？
9. `Integer.valueOf(127) == Integer.valueOf(127)` 和 `Integer.valueOf(128) == Integer.valueOf(128)` 各是什么结果？原因？
10. 用可变对象做 HashMap key 然后修改字段，put 后 get 找不到的机制是什么？
11. `equals(Point p)` 和 `equals(Object o)` 的区别是什么？这算重写吗？

---

*对应计划文档：Day 1「对象与 String」部分（String 不可变、字符串常量池、`==` 与 `equals()`、`equals()` 与 `hashCode()` 约定）。*
