# Day 1-A：方法调用机制（重载 / 重写 / 动态分派）+ 值传递

> 这两个知识点是面试官测「你是否真懂 Java 对象模型」的第一道关卡，几乎每场校招面试都会以某种形式出现，而且**几乎必然追问一层**。

---

## 知识点 1：重载、重写与方法分派

### 一句话本质

**重写**解决的是「子类替换父类行为」——同一个方法签名，运行时按对象的实际类型执行实现；**重载**解决的是「同一逻辑接受不同参数」——同一方法名、不同参数列表，编译期就定死调用哪个版本。两者是**两个不同阶段、两套不同机制**，名字像但没有任何联动关系。

### 关键机制 / 原理

核心口诀：**重载看左边（引用的静态类型），重写看右边（对象的实际类型）。**

一次方法调用 `obj.method(args)` 的完整决策过程：

```
编译期（静态）                          运行期（动态）
─────────────────                      ─────────────────
1. 看 obj 的【声明类型】                 3. 看 new 出来的【实际类型】
2. 按实参的【声明类型】匹配重载版本         4. 按对象实际类型选择最具体实现
   → 确定"要调用哪个签名"                  （HotSpot 常用 vtable 等机制加速）
   → 编译进字节码（invokevirtual 指令里）
```

在 HotSpot 等 JVM 实现中，虚方法表（vtable）是加速动态分派的一种常见机制：运行时根据对象的实际类型找到最终实现。**vtable 和固定槽位不是 Java 语言或 JVM 规范要求的实现形式**，因此可以把它作为常见实现解释，但不要说成所有 JVM 都必须“继承父表并覆盖同一槽位”。`invokevirtual` 是常见的实例方法调用字节码；JVM 可用不同实现策略完成方法分派。

注意时间顺序：`javac` 编译源码时依据源码和 classpath 中的类型信息完成检查与签名选择；类加载发生在 JVM 运行程序时，不是编译前。运行期的动态分派也不是重新选择重载，而是为已确定的实例方法签名选择覆盖实现。

一个经典陷阱：**重载版本的选择在编译期就完成，依据是实参的声明类型**，而不是运行时实际类型：

```java
void f(Animal a) { System.out.println("Animal"); }
void f(Dog d)    { System.out.println("Dog"); }   // Dog extends Animal

Animal a = new Dog();
f(a);            // 输出 "Animal"！重载按声明类型 Animal 在编译期选定
```

需要区分三种情况：`static` 方法按编译期类型选择，子类同名方法属于隐藏；`private` 方法不被子类继承或重写，调用不做子类覆盖查找；`final` 实例方法不能被覆盖，但不应笼统地说它“不参与动态分派”——它的实现不会被子类替换，JIT 也可能据此优化调用。

> **文档补充：** JDK 8 引入接口默认方法后，「类优先原则」是多态的新考点：父类和接口提供同签名的默认实现时，子类继承父类实现；多个接口提供冲突的默认实现时，子类必须显式重写并选择实现（可用 `IXxx.super.m()`）。private 方法不被子类继承或重写；面试时说明它不参与子类覆盖查找即可，无需把特定字节码指令当作语言规则。

### 最小可运行代码示例

```java
class Parent {
    void greet()          { System.out.println("Parent.greet"); }
    void greet(String s)  { System.out.println("Parent.greet(" + s + ")"); }
    static void stat()    { System.out.println("Parent.stat"); }
    private void hide()   { System.out.println("Parent.hide"); }
}
class Child extends Parent {
    @Override
    void greet()          { System.out.println("Child.greet"); }  // 重写
    void greet(int i)     { System.out.println("Child.greet(int)"); } // 重载
    static void stat()    { System.out.println("Child.stat"); }   // 隐藏，不是重写！
    private void hide()   { System.out.println("Child.hide"); }   // 新方法，不是重写
}

public class DispatchDemo {
    public static void main(String[] args) {
        Parent p = new Child();
        p.greet();        // Child.greet      → 动态分派，看实际类型
        p.greet("hi");    // Parent.greet(hi) → 编译期选定 greet(String)，运行期没有子类覆盖它
        p.stat();         // Parent.stat      → static 看声明类型，编译期绑定
        // p.hide();      // 编译错误：声明类型 Parent 上 hide 不可见

        Child c = new Child();
        c.greet();        // Child.greet      → 按 Child 对象的实际类型执行
        c.greet(1);       // Child.greet(int) → 编译期选定更具体的重载版本
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：`Parent p = new Child()`，调用重写方法为什么执行子类实现？**

要点：
1. 编译期按声明类型 Parent 校验方法可见，并按实参类型确定调用的签名；
2. 运行期对可覆盖的实例方法，根据对象的实际类型 Child 选择最具体的实现；
3. HotSpot 等实现可用 vtable 等机制加速查找，但这是实现细节，不是规范强制的数据结构；
4. 反向问法「那字段呢？」——**字段没有多态**，`p.field` 按声明类型取，这是高频追问，务必区分方法与属性。

**问法 2：重载和重写分别在什么阶段确定？**

要点：重载——编译期静态绑定，依据参数列表（声明类型）；重写——运行期动态分派，依据对象实际类型。追问「构造器能重写吗」：不能，构造器不继承；但构造器**能重载**。

**问法 3：重写有什么约束？为什么 private 方法「重写」子类同名方法不算重写？**

要点：两同两小一大——方法名、参数相同；返回值 ≤ 原类型、抛出异常 ≤ 原类型；访问权限 ≥ 原类型。private 方法对子类不可见，子类同名方法是一个全新方法，不构成重写。追问「static 方法呢」：static 方法属于类，子类同名 static 是「隐藏（hiding）」，按编译期类型选择。

### 常见误区 / 易错点

1. **以为重载也看运行时类型**——上面 `f(Animal a)` 陷阱题，很多人答 Dog。
2. **以为重写可以收窄访问权限**——`public` → `protected` 直接编译错误。
3. **混淆「隐藏」与「重写」**——static 和字段同理，都按声明类型。
4. **参数列表相同但返回值不同 ≠ 重载**——这是重写失败或编译错误，不是重载。
5. **自动装箱参与的模糊重载**：`f(int)` 与 `f(Integer)` 同存时，`f(1)` 优先匹配 `f(int)`（widening > 装箱 > varargs 的优先级顺序），冷门但出现过。

---

## 知识点 2：Java 只有值传递

### 一句话本质

Java 的参数传递永远是**拷贝实参的值**：基本类型拷贝数值本身，引用类型拷贝的是**引用（对象的地址）**——所以「传对象能改内容、改不了指向」，这正是它和 C++ 引用传递的本质区别。

### 关键机制 / 原理

```
方法调用时栈上的变化：

main 栈帧:                          method 栈帧:
  p ──┐   (引用变量，存地址)           q ──┐  (p 的拷贝，同一份地址)
      ▼                                 ▼
        ┌──────────────┐  ← 同一个堆对象
        │  Dog(name=...)│
        └──────────────┘

→ 通过 q 修改对象字段：有效（两边看到同一对象）
→ 给 q 赋新对象：只改了 q 自己的拷贝，p 毫无感知
```

**引用变量本身也是值。**「Java 传对象是引用传递」是错误表述——引用传递（pass by reference）意味着形参是实参的别名，赋值会影响实参；Java 中形参是引用的拷贝，赋值不影响。

### 最小可运行代码示例

```java
class Dog { String name; Dog(String n) { name = n; } }

public class PassDemo {
    static void rename(Dog d)  { d.name = "旺财"; }   // 生效：改的是同一对象
    static void replace(Dog d) { d = new Dog("新狗"); } // 无效：只改了引用拷贝
    static void swapInt(int a, int b) { int t = a; a = b; b = t; } // 无效

    public static void main(String[] args) {
        Dog dog = new Dog("大黄");
        rename(dog);   System.out.println(dog.name);  // 旺财  ✓
        replace(dog);  System.out.println(dog.name);  // 仍为旺财 ✗ 换指向无效

        int x = 1, y = 2;
        swapInt(x, y); System.out.println(x + "," + y); // 1,2  ✗
    }
}
```

### 面试高频问法 + 标准回答要点

**问法 1：Java 是值传递还是引用传递？**

要点：只有值传递；引用类型传的是「引用的值（地址拷贝）」。给出 rename/replace 双例是最有说服力的回答方式——能主动举出「改内容生效、换指向无效」两个例子，面试官基本不再追问。

**问法 2：那为什么方法里能修改传入的对象？**

要点：因为拷贝的引用和原引用指向同一个堆对象，通过任一引用都能操作对象本身；但引用变量本身是两个独立的栈上变量。

**问法 3：那 String 传进去为什么改不了？**

要点：先答值传递（换指向无效），再叠一层 String 不可变（没有任何方法能改内容，只能产生新对象）。这一问是在同时考两个知识点，分两层答。

### 常见误区 / 易错点

1. **说「Java 对基本类型是值传递、对对象是引用传递」**——最常见错误答案，正确说法是「全是值传递，对象传引用的拷贝」。
2. **以为 `Collections.swap` 之类证明 Java 有引用传递**——那是方法内部操作同一容器对象，不是引用别名。
3. **数组同理**：数组也是对象，传数组能改元素、不能换数组指向。
4. 追问延伸——「如何让方法真正交换两个外部变量？」Java 没有直接手段，惯用方案：返回新值 / 包装成 holder 对象 / 用数组或 AtomicReference。

---

## 本批小结（面试串讲版）

> 「Java 的方法调用分两步定型：**编译期**按引用的声明类型和参数的声明类型决定「调哪个签名」（管住了重载）；**运行期**按对象实际类型决定可覆盖实例方法执行哪个实现（管住了重写；HotSpot 可用 vtable 加速）。参数传递永远拷贝值，对象传的是引用的拷贝——所以行为上表现为『能改内容、不能换指向』。」

这三句话能在 30 秒内说清，建议作为你的标准开场答法，面试官想深入哪块再展开哪块。

---

## 自测清单（本批）

1. `Parent p = new Child()`，`p.greet()` 和 `p.greet("hi")` 各在哪个阶段确定调用目标？
2. 重写方法的「两同两小一大」分别指什么？
3. 子类定义与父类相同的 static 方法，算重写吗？通过父类引用调用时执行谁？
4. 字段有多态吗？`((Parent)new Child()).field` 取谁的值？
5. `void f(Animal a)` 和 `void f(Dog d)` 同存，传入声明类型为 `Animal`、实际类型为 `Dog` 的引用，调用哪个版本？
6. Java 是值传递还是引用传递？如何用两行代码证明？
7. 方法内 `d = new Dog()` 为什么不影响外部引用？方法内 `d.name = "x"` 为什么影响？
8. String 传参「改不了」是几层原因叠加？
9. private 方法参与动态分派吗？字节码层面走什么指令？
10. 构造器能重载吗？能重写吗？

> 答案要点见正文各节；第 5 题答案是 `f(Animal)`（编译期按声明类型选定）。

---

*对应计划文档：Day 1「面向对象与方法调用」+「Java 始终采用值传递」部分。*
