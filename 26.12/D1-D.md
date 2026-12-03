# Day 1-D：泛型（类型擦除 / 不变性 / 通配符 / PECS）

> 泛型是 Java 基础里「看似简单、追问两层就露馅」的典型区域。追问链条通常是：「类型擦除是什么？」→「擦除后运行时怎么拿到类型？」→「`List<String>` 和 `List<Integer>` 什么关系？」→「为什么 `List<Dog>` 不是 `List<Animal>` 的子类型？」→「`? super` 有什么用？PECS 是什么？」

---

## 知识点 1：泛型与类型擦除

### 一句话本质

泛型是**编译期的类型检查工具**：让「容器里只能放什么类型」这件事在编译时就被验证，省掉强制转换和 ClassCastException 风险；但 JVM 层面**不存在泛型**——编译后类型参数被擦除，`List<String>` 和 `List<Integer>` 运行时是**同一个类** `java.util.ArrayList`。

### 关键机制 / 原理

**为什么要擦除？** 泛型是 JDK 5 才引入的，而 Java 对「二进制兼容」有近乎偏执的要求——JDK 4 的老代码（裸用 `ArrayList`，元素当 Object 存）必须不做任何修改就能在 JDK 5+ 的 JVM 上运行。于是选择了擦除式泛型：**编译器在编译期插入检查和强转，生成后把类型参数扔掉**。

擦除的规则（记住这三条，擦除类的问题全能推出来）：

```
List<String>  → List           无界通配符 <?> → Object
List<T>       → List           T extends Number → Number
T             → Object（或上界）   方法里的 T 同理

编译器在【调用方】自动插入 checkcast 强转
```

擦除的直接后果（每一条都是面试题）：

```
① 运行时拿不到泛型参数：
   List<String> a = new ArrayList<>();
   List<Integer> b = new ArrayList<>();
   System.out.println(a.getClass() == b.getClass());  // true，同一个 Class 对象

② 不能 new 类型参数：
   new T()、new T[]、T.class 全部编译错误
   （运行时不知道 T 是什么，无从构造）

③ 不能用 instanceof 判泛型参数：
   obj instanceof List<String>  编译错误（只有 obj instanceof List<?> 合法）

④ 泛型类的静态成员不能引用类型参数：
   class Box<T> { static T field; }  编译错误
   （静态成员属于类、全类共享；T 属于实例、已被擦除——矛盾）

⑤ 桥方法（bridge method）：
   编译器为「重写泛型父类方法」自动生成一个参数为擦除类型的方法，
   内部强转后委托给真正的重写方法——保证多态在擦除后依然正确
```

> **文档补充：** 运行时并非完全拿不到泛型信息。泛型信息被擦除到【字节码的 Signature 属性】里保留（编译器可见，反射可见）：通过 `Field.getGenericType()`、`Method.getGenericReturnType()`、TypeToken/Gson 的 super type token 技巧（匿名子类保留父类泛型签名）都能拿到。这也是 Jackson/Gson 反序列化 `List<User>` 能还原元素类型的原理。面试能区分「运行时对象上没有泛型」和「字节码元数据里保留了泛型签名」这一层，就超过大多数候选人了。
>
> **版本说明：** JDK 5 引入泛型；至今（JDK 21/25）Java 仍是擦除式泛型，Project Valhalla 的「具体化泛型」多年未正式落地——如果面试官问「Java 以后会改成不擦除吗」，回答方向是 Valhalla 但要明确说它尚未随任何正式版本发布，不要说死。

### 最小可运行代码示例

```java
import java.lang.reflect.*;
import java.util.*;

public class ErasureDemo {
    static class Box<T> {
        private T value;
        void set(T v) { this.value = v; }
        // T set(T v)  ← 擦除后签名是 set(Object)
    }
    public static void main(String[] args) throws Exception {
        // ① 同一个 Class
        List<String> a = new ArrayList<>();
        List<Integer> b = new ArrayList<>();
        System.out.println(a.getClass() == b.getClass()); // true

        // ② 擦除导致的"漏洞"：绕过编译器检查放进去不同类型
        List<String> list = new ArrayList<>();
        list.add("hello");
        List raw = list;               // 裸类型(raw type)绕过检查
        raw.add(123);                  // 编译只有警告，运行能放进去！
        System.out.println(list.get(0));
        try { System.out.println(list.get(1)); }        // 取出时编译器插入的强转
        catch (ClassCastException e) {                  // 在这里爆炸
            System.out.println("CME at get: " + e.getMessage());
        }
        // 结论：checkcast 在"读"的时机，不是"写"的时机——CME 延迟爆炸的原因

        // ③ 反射视角：参数已擦除，泛型签名仍在字节码里
        Method m = Box.class.getDeclaredMethod("set", Object.class);
        System.out.println(m.getParameterTypes()[0].getName());      // java.lang.Object
        // Box.class.getDeclaredField("value").getGenericType() 是 TypeVariable "T"
    }
}
```

② 是理解泛型的钥匙题：**泛型检查全部发生在编译期，强转发生在读取时**——所以乱类型能放进去（通过 raw type/反射），到读的时候才 CME。

### 面试高频问法 + 标准回答要点

**问法 1：什么是类型擦除？为什么要擦除？**

要点：编译期检查 + 字节码层面类型参数被替换（无界→Object，有界→上界），调用点插入 checkcast；原因是 JDK 5 要兼容 JDK 4 的裸类型老代码（二进制兼容/迁移兼容）。追问「擦除后 List 运行时是什么」：`List` 原始类型，`getClass()` 相同。

**问法 2：运行时还能拿到泛型类型吗？**

要点：对象实例上拿不到（`getClass()` 无参数信息）；但字节码 Signature 属性保留了声明处的泛型签名，反射 `getGenericType()`、以及 super type token 技巧可以拿到——这是 JSON 库 `List<User>` 反序列化的原理。

**问法 3：为什么 `new T()` 不行？有什么替代方案？**

要点：T 被擦除为 Object，运行时不知道具体类型。替代：① 传 `Class<T>` 进去反射 `clazz.getDeclaredConstructor().newInstance()`；② 工厂/Supplier 传入创建逻辑；③ 泛型数组用 `(T[]) new Object[n]`（ArrayList 源码就是这么干的，`@SuppressWarnings` 标注）。

### 常见误区 / 易错点

1. **以为泛型是运行时机制**——是编译期检查，运行时不存在。
2. **以为 `instanceof List<String>` 能用**——编译不过；泛型做模式匹配只支持 `<?>`。
3. **裸类型（raw type）混用泛型**——产生 unchecked 警告且打开类型漏洞，新代码永远不该写裸类型。
4. **以为「编译器插入的强转」发生在 add 时**——在 get/读时，所以污染会被延迟引爆。
5. **泛型方法与泛型类的 T 是两个 T**：`static <T> T f(T x)` 里的 T 独立于类的 T；泛型方法的类型参数靠**实参推断**，可以比声明处更精确。

---

## 知识点 2：泛型不变性、通配符与 PECS

### 一句话本质

Java 泛型是**不变的（invariant）**：即使 Dog 是 Animal 的子类，`List<Dog>` 和 `List<Animal>` 也**没有任何父子关系**——这是擦除式泛型为了运行时安全做的取舍；通配符 `? extends`/`? super` 就是官方提供的「手动声明协变/逆变」的补救机制，PECS 是何时用哪个的口诀。

### 关键机制 / 原理

**为什么不能直接让 `List<Dog>` 是 `List<Animal>` 的子类型？** 反证法（面试讲清这个推理就赢了）：

```java
// 假设允许（协变）——数组就真的允许，看它出的事故：
Object[] objs = new Dog[3];     // 数组协变，编译通过！
objs[0] = new Cat();            // 编译通过，运行抛 ArrayStoreException！
// 因为 objs 运行时还是 Dog[]，放 Cat 违反了实际类型

// List 若也协变，同样的事故连运行时检查都没有（擦除了），只能禁止：
// List<Object> lo = new ArrayList<Dog>();   // 编译错误
// lo.add(new Cat());   ← 会把 Cat 塞进 Dog 列表，且无人拦截
```

数组的协变是**历史遗留设计缺陷**（运行时检查兜底），泛型吸取教训选择不变 + 通配符。这也解释了为什么 `Integer[]` 能赋给 `Number[]`，`List<Integer>` 却不能赋给 `List<Number>`。

**通配符 = 恢复灵活性的受控方式**，控制的是「哪些操作被禁止」：

```
List<? extends Number>        List<? super Integer>
  读：✓  出来的都是 Number      读：✗ 只能读出 Object
  （生产者：往外提供数据）        （消费者：往里放 Integer 及其子类）
  写：✗ 不能 add 任何东西       写：✓ 能 add Integer/子类
```

**为什么 `? extends Number` 不能 add？** 因为编译器只知道「某个 Number 的子类型」——具体是 `List<Double>` 还是 `List<Integer>` 运行时才知道，编译器无法保证你 add 的类型和它匹配，干脆禁止一切写入（null 除外）。

**为什么 `? super Integer` 读出来只能是 Object？** 因为编译器只知道「某个 Integer 的父类型」——可能是 `List<Number>`、`List<Object>` 甚至 `List<Comparable<Integer>>`，唯一共同确定的上界就是 Object。

**PECS 口诀**（Producer Extends, Consumer Super，出自 Effective Java）：

```
如果你只从它【读】数据(它是生产者)   → 用 ? extends T
如果你只往它【写】数据(它是消费者)   → 用 ? super T
既要读又要写                       → 不用通配符，用精确类型 T
```

JDK 源码的标准范例：`Collections.copy(List<? super T> dest, List<? extends T> src)`——src 只被读（extends），dest 只被写（super）。

### 最小可运行代码示例

```java
import java.util.*;

public class PecsDemo {
    // 生产者：只读 src —— 用 extends
    static double sum(List<? extends Number> nums) {
        double s = 0;
        for (Number n : nums) s += n.doubleValue();   // 读：统一按 Number
        // nums.add(1);   ← 编译错误：extends 列表禁止写入
        return s;
    }
    // 消费者：只写 dest —— 用 super
    static void fill(List<? super Integer> dest) {
        dest.add(1);                                  // 写：Integer 可放
        // Integer x = dest.get(0);  ← 编译错误：只能读出 Object
        Object o = dest.get(0);
    }
    public static void main(String[] args) {
        sum(List.of(1, 2, 3));          // List<Integer> ✓
        sum(List.of(1.5, 2.5));         // List<Double> ✓ —— 灵活性来了

        List<Number> ln = new ArrayList<>();
        fill(ln);                       // List<Number> ✓
        fill(new ArrayList<Object>());  // List<Object> ✓

        // 数组协变事故 vs 泛型不变：对照记忆
        Object[] objs = new Integer[3]; // ✓ 编译过（数组协变）
        try { objs[0] = "x"; } catch (ArrayStoreException e) { System.out.println("数组：运行时炸"); }

        // List<Object> lo = new ArrayList<Integer>(); // ✗ 编译不过（泛型不变）
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：为什么 `List<Dog>` 不是 `List<Animal>` 的子类型？**

要点：不变性 + 反证（协变会允许塞入其他子类且擦除后无运行时检查）；对比数组协变 + ArrayStoreException。这是计划文档 Day 1 闭卷验收原题——「`List<? extends Number>` 为什么通常不能安全地添加一个 Integer」是同一题的变形，答法：extends 通配符代表「某个未知的 Number 子类型列表」，写入无法验证类型安全，所以禁止。

**问法 2：PECS 是什么？举个 JDK 里的例子。**

要点：口诀四字解释 + `Collections.copy(dest=super, src=extends)` 范例。追问「既读又写怎么办」：不用通配符。

**问法 3：`List<?>` 是什么？和 `List<Object>` 一样吗？**

要点：不一样——`List<?>` 是「某种具体参数化的 List」（不可写，只能读出 Object），`List<Object>` 是「明确装 Object 的 List」（什么都能写）。`List<?>` 可以接受 `List<String>`/`List<Integer>` 等任何参数化实例，`List<Object>` 只接受本身是 `List<Object>` 的引用。

### 常见误区 / 易错点

1. **把 PECS 背反**——记住方向：extends 出数据（读）、super 进数据（写）。可用「extends=生产=读、super=消费=写」捆绑记忆。
2. **以为 `? extends` 列表「不能 add 是 bug」**——那是刻意的类型安全设计，能讲出「未知子类型无法验证写入」才是真懂。
3. **以为通配符能用 `? extends Number` 后随便 add Number**——add Number 也不行，因为不知道它具体是哪个子类型的列表。
4. **混淆「泛型不变」与「数组协变」**——两者行为不同且原因不同（后者是历史包袱+运行时检查），对比着讲是加分项。
5. **方法签名里到处用通配符**——通配符只用于「调用方 API 灵活性」，自己类内部存储字段一般用精确类型参数，滥用会把自己锁死（写不进去）。

---

## 本批小结（面试串讲版）

> 「泛型是编译期检查、运行时擦除：类型参数在字节码里被替换成 Object 或上界，读取点插入强转——为了 JDK 4 老代码的二进制兼容；擦除导致 new T()、instanceof 泛型、静态成员引用 T 全部非法，但声明处的泛型签名保留在字节码里，反射和 super type token 还能拿到。泛型类型是不变的：`List<Dog>` 不是 `List<Animal>` 的子类型，否则协变写入会造成擦除后无人拦截的类型污染（数组的 ArrayStoreException 就是前车之鉴）；灵活性靠通配符补——PECS：生产者用 extends 只读、消费者用 super 只写、既读又写用精确类型。」

---

## 自测清单（本批）

1. 类型擦除的三条规则是什么？为什么 Java 选择擦除式泛型？
2. `List<String>` 和 `List<Integer>` 的 `getClass()` 相等吗？运行时它们是同一个类吗？
3. 通过 raw type 往 `List<String>` 塞一个 Integer，什么时候报错——写入时还是读取时？为什么？
4. 运行时还有办法拿到泛型参数类型吗？两条路径？JSON 库 `List<User>` 反序列化靠什么？
5. 为什么 `new T()`、`T.class`、`obj instanceof List<String>` 都不合法？
6. 泛型类的静态字段能声明为 T 吗？为什么？
7. `Object[] objs = new Integer[3]; objs[0]="x"` 会发生什么？同样的操作 List 为什么编译不过？
8. `List<? extends Number>` 能 add 什么？能读出什么类型？
9. `List<? super Integer>` 能 add 什么？能读出什么类型？
10. PECS 四个词分别是什么？`Collections.copy` 两个参数各用了哪个？
11. `List<?>` 和 `List<Object>` 有什么区别？
12. 泛型方法 `static <T> T f(T x)` 的 T 和泛型类 `Box<T>` 的 T 是同一个吗？

---

*对应计划文档：Day 1「泛型」部分（泛型类/泛型方法、类型擦除、泛型不变性、`? extends T` 与 `? super T`、PECS）。*
