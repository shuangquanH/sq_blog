# iOS 技术知识体系完整指南

**2019-09-01**

面向读者：有 Objective-C 基础、想系统梳理 iOS 底层原理与工程实践的开发者。本文不是零散知识点的堆砌，而是按「对象是怎么来的 → 运行时怎么工作 → 线程与事件怎么调度 → 工程上怎么优化」这条主线组织，帮你把分散的概念连成一张完整的图。

---

## 目录

- 一、Objective-C 的本质：从 OC 到 C/C++
- 二、内存布局与引用计数
- 三、KVO 与 KVC 的底层实现
- 四、Category、Extension 与关联对象
- 五、Block 的本质与内存管理
- 六、Runtime 与消息机制
- 七、RunLoop：事件循环的完整逻辑
- 八、多线程：pthread、GCD 与 NSOperation
- 九、线程同步与锁
- 十、HTTPS 原理与抓包
- 十一、架构模式与组件设计
- 十二、性能优化：包体积、启动、卡顿与耗电
- 十三、总结：把知识串成一条线

---

## 一、Objective-C 的本质：从 OC 到 C/C++

### 1.1 OC 代码最终变成了什么

Objective-C 是一门「披着面向对象外衣」的 C 语言。你写的每一句 `[[Person alloc] init]`，最终都会被编译器翻译成 C/C++ 函数调用，再编译成汇编，最后变成机器指令：

```
┌──────────────────────────────────────────────────────────┐
│                    Objective-C 源码                       │
│   Person *p = [[Person alloc] init];                     │
└───────────────────────────┬──────────────────────────────┘
                            │ 编译期翻译
                            ▼
┌──────────────────────────────────────────────────────────┐
│                    C / C++ 代码                          │
│   objc_msgSend(objc_msgSend(Person, @selector(alloc)),   │
│                 @selector(init));                        │
└───────────────────────────┬──────────────────────────────┘
                            │ LLVM 编译
                            ▼
┌──────────────────────────────────────────────────────────┐
│                    汇编 → 机器指令                        │
└──────────────────────────────────────────────────────────┘
```

理解这件事非常关键：OC 的「类」「对象」「方法」并不是语言层面凭空存在的魔法，而是用 C 的结构体、函数指针和运行时库模拟出来的。所谓 Runtime，就是这套支撑 OC 动态性的 C 语言 API。

**类与对象的底层都是结构体**：

```c
// NSObject 的实例对象底层结构
struct NSObject_IMPL {
    Class isa;
};

// Class 本质是指向结构体的指针
typedef struct objc_class *Class;
```

`Class` 是指针，所以它的大小由 CPU 位数决定：64 位占 8 字节，32 位占 4 字节。但一个 `NSObject` 实例实际分配了 16 字节——只用了 8 字节存 `isa`，另外 8 字节是空的。原因是底层 `calloc` 和 CoreFoundation 都硬性规定对象最小分配 16 字节，这样有利于内存对齐和框架统一处理。

> 我的理解：初学时最容易困惑的是「为什么对象大小和成员变量大小对不上」。记住两条规则就好——系统分配看 `class_getInstanceSize`（内存对齐后），实际占用看 `malloc_usable_size`（系统最小分配）。对齐的目的不是浪费空间，而是让 CPU 按总线宽度一次读完一个成员，避免多次读取。

### 1.2 内存对齐规则

- **结构体对齐**：结构体总大小必须是「最大成员大小」的整数倍。例如成员最大是 8 字节，结构体大小就一定是 8 的倍数。
- **对象对齐**：iOS 中对象大小是 16 的倍数，这是系统层面对 `alloc` 的额外约束。

```
┌─────────────────────────────────────────────────┐
│  struct { char a; int b; double c; }            │
├──────────┬───────────────┬──────────────────────┤
│ a (1B)   │ padding (3B)  │ b (4B)               │
├──────────┴───────────────┴──────────────────────┤
│ c (8B)                                          │
└─────────────────────────────────────────────────┘
总大小 = 16 字节（8 的倍数）
```

### 1.3 三种对象：实例、类与元类

iOS 中有三种对象，它们的底层结构相同，但职责不同：

| 对象类型 | 获取方式 | 存储内容 |
|---|---|---|
| 实例对象 instance | `[[Class alloc] init]` | `isa` + 成员变量的具体值 |
| 类对象 class | `[Class class]` | `isa`、`superclass`、属性、对象方法、协议、成员变量描述（只有名字，不存值） |
| 元类对象 meta-class | `objc_getClass([Class class])` | `isa`、`superclass`、类方法（`+` 方法） |

```
┌──────────────────────────────────────────────────────────────┐
│ 实例对象 instance                                             │
│  ┌──────────┬──────────┬──────────┐                          │
│  │ isa      │ int age  │ bool sex │ ...                      │
│  └────┬─────┴──────────┴──────────┘                          │
│       │ 指向                                                 │
│       ▼                                                      │
│ 类对象 class                                                  │
│  ┌──────────┬────────────┬──────────────┬──────────────┐     │
│  │ isa      │ superclass │ 对象方法列表  │ 属性/协议/IVAR│     │
│  └────┬─────┴─────┬──────┴──────────────┴──────────────┘     │
│       │           │ 指向父类                                  │
│       ▼           ▼                                          │
│ 元类对象 meta-class                                           │
│  ┌──────────┬────────────┬──────────────┐                    │
│  │ isa      │ superclass │ 类方法列表    │                    │
│  └──────────┴────────────┴──────────────┘                    │
└──────────────────────────────────────────────────────────────┘
```

类对象和元类对象是同一种数据结构，都可以通过 `Class` 类型访问。区分它们只看 `isa` 指向哪里：实例对象的 `isa` 指向类对象，类对象的 `isa` 指向元类对象。

### 1.4 isa 与 superclass 的完整指向关系

这是理解消息查找的基础，必须记牢五条规则：

```
                        ┌─────────────────┐
                        │  Root class     │
                        │    (meta)       │◀────────────┐
                        └────────┬────────┘             │ isa
                                 │ superclass           │
                                 ▼                      │
                        ┌─────────────────┐             │
                        │  Root class     │             │
                        │    (class)      │─────────────┘
                        └────────▲────────┘
                                 │ isa
                                 │
┌──────────────┐   superclass   ┌──────────────┐   isa   ┌──────────────┐
│ Subclass     │◀───────────────│  Superclass  │◀────────│ Subclass     │
│   (class)    │                │   (class)    │         │    (meta)    │
└──────▲───────┘                └──────▲───────┘         └──────▲───────┘
       │ isa                           │ isa                    │ superclass
┌──────┴───────┐                ┌──────┴───────┐         ┌──────┴───────┐
│ Instance of  │                │ Instance of  │         │ Superclass   │
│  Subclass    │                │ Superclass   │         │    (meta)    │
└──────────────┘                └──────────────┘         └──────────────┘
```

1. 实例的 `isa` 指向类对象；
2. 类对象的 `isa` 指向元类对象；
3. 元类对象的 `isa` 指向根元类；
4. 类对象的 `superclass` 指向父类的类对象；没有父类则为 `nil`；
5. 元类的 `superclass` 指向父类的元类；根元类的 `superclass` 指向根类对象（这是闭环的关键）。

由此得到两条方法查找路径：

```
对象方法调用 [obj method]
┌────────┐   isa   ┌────────┐   superclass   ┌────────┐
│ 实例    │────────▶│ 类对象  │───────────────▶│ 父类    │──▶ ... ─▶ nil
└────────┘         └────────┘                └────────┘
  在类对象方法列表找；找不到沿 superclass 找父类

类方法调用 [Class method]
┌────────┐   isa   ┌────────┐   superclass   ┌────────┐
│ 类对象  │────────▶│ 元类    │───────────────▶│ 父元类  │──▶ ... ─▶ 根类
└────────┘         └────────┘                └────────┘
  在元类方法列表找；找不到沿 superclass 找父元类
```

> 我的理解：面试常被问「为什么根元类的 superclass 指向根类」，答案是保证类方法查找最终能兜到 NSObject 的对象方法上，让元类体系不至于断成孤岛。画这张图时，只要记住「isa 管类型，superclass 管继承」就不会绕晕。

### 1.5 arm64 下的 isa 位域

在 arm64 之前，`isa` 就是一个普通指针，直接存 Class 地址。从 arm64 开始，为了省内存并塞进更多信息，`isa` 变成了共用体（union）+ 位域：

```c
union isa_t {
    Class cls;              // 普通指针模式
    uintptr_t bits;         // 位域模式
    struct {
        uintptr_t nonpointer        : 1;   // 0=纯指针, 1=优化过的位域
        uintptr_t has_assoc         : 1;   // 是否有关联对象
        uintptr_t has_cxx_dtor      : 1;   // 是否有 C++ 析构函数
        uintptr_t shiftcls          : 33;  // 类/元类地址（核心字段）
        uintptr_t magic             : 6;   // 调试标记，判断是否初始化完成
        uintptr_t weakly_referenced : 1;   // 是否被弱引用指向
        uintptr_t deallocating      : 1;   // 是否正在释放
        uintptr_t has_sidetable_rc  : 1;   // 引用计数是否溢到 SideTable
        uintptr_t extra_rc          : 19;  // 引用计数减 1
    };
};
```

各字段的工程意义：

| 字段 | 作用 | 为什么重要 |
|---|---|---|
| `nonpointer` | 区分纯指针与位域 | 决定后续按哪种方式解析 |
| `shiftcls` | 存放 Class 地址 | 消息查找时真正用到的类指针 |
| `extra_rc` | 存引用计数减 1 | 小计数直接放 isa，避免查表 |
| `has_sidetable_rc` | 计数溢出标记 | 溢出后去 SideTable 查 |
| `has_assoc` | 是否设过关联对象 | 没有则释放路径更快 |
| `has_cxx_dtor` | 是否有 C++ 析构 | 没有则释放路径更快 |
| `weakly_referenced` | 是否被弱引用 | 没有则无需清理 weak 表 |
| `deallocating` | 正在释放 | 防止重复释放 |
| `magic` | 初始化标记 | 调试时识别异常对象 |

```
┌─────────────────────────────── 64 bit isa_t ──────────────────────────────┐
│non│assoc│cxx│      shiftcls (33bit)      │ magic │weak│dealloc│side│extra_rc│
│ 1 │  1  │ 1 │   类对象地址（移位存储）      │  6bit │ 1  │   1   │ 1  │ 19bit  │
└───┴─────┴───┴────────────────────────────┴───────┴────┴───────┴────┴────────┘
```

> 我的理解：这几个「是否有xxx」的标志位，本质都是释放路径的快速短路。对象 dealloc 时要检查关联对象、C++ 析构、弱引用，如果 isa 里能直接告诉你「都没有」，就可以跳过一堆查表操作。这是典型的「用几位空间换一段热路径时间」。

---

## 二、内存布局与引用计数

### 2.1 iOS 程序的内存布局

进程地址空间从低到高大致分成这些区域：

```
高地址 ┌──────────────────────────┐
       │        内核区             │
       ├──────────────────────────┤
       │        栈 stack           │  函数调用开销、局部变量
       │        ↓ 向低地址增长      │  自动分配/释放
       ├──────────────────────────┤
       │                          │
       │        堆 heap ↑         │  alloc/malloc/calloc 动态分配
       │        向高地址增长        │  程序员负责释放（ARC 下由系统管理）
       ├──────────────────────────┤
       │     未初始化数据 (.bss)    │  未初始化的全局/静态变量
       │     已初始化数据 (.data)   │  已初始化的全局/静态变量
       │     字符串常量            │  @"hello"
       ├──────────────────────────┤
       │     代码段 (.text)        │  编译后的机器指令
低地址 └──────────────────────────┘
```

栈从高地址向下长，堆从低地址向上长，中间是空闲区。栈上分配由系统自动完成，速度快但空间小；堆上分配灵活但容易产生碎片。理解了这张图，就能明白为什么 Block 在栈上时会随着函数返回失效——它的生命周期跟着栈帧走。

### 2.2 引用计数存在哪里

ARC 下我们看不到 `retain/release`，但引用计数仍然存在，存储位置有两条路径：

```
              ┌──────────────────┐
              │  objc_retain(obj)│
              └────────┬─────────┘
                       ▼
        ┌──────────────────────────────┐
        │ isa.extra_rc 能否容纳？       │
        └───────┬──────────────┬───────┘
            是  │              │ 否（溢出）
                ▼              ▼
     ┌────────────────┐  ┌────────────────────┐
     │ 直接 +1         │  │ has_sidetable_rc=1 │
     │ 无锁、最快       │  │ 到 SideTable 查表   │
     └────────────────┘  └────────────────────┘
```

`extra_rc` 有 19 位，能存约 50 万次引用计数，绝大多数对象一辈子都不会溢出。只有极端情况才需要查 SideTable，因此引用计数操作通常是很快的。

### 2.3 SideTables 的结构

SideTable 是全局的引用计数与弱引用管理表，它不是单个大锁，而是「分桶 + 每桶一把锁」的结构：

```
┌─────────────────────────────────────────────────────────┐
│ SideTables（全局哈希数组）                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                │
│  │SideTable │ │SideTable │ │SideTable │ ...            │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
└───────┼────────────┼────────────┼───────────────────────┘
        ▼            ▼            ▼
┌──────────────────────────────────────────┐
│ SideTable                                │
│  ┌────────────────┐  ┌────────────────┐  │
│  │ spinlock_t     │  │ RefcountMap    │  │  ← 引用计数表
│  │ slock（锁）     │  │ refcnts        │  │
│  └────────────────┘  └────────────────┘  │
│  ┌────────────────────────────────────┐  │
│  │ weak_table_t weak_table            │  │  ← 弱引用表
│  │  ┌──────────┬──────────┬────────┐  │  │
│  │  │num_entries│  mask   │ entries│  │  │
│  │  └──────────┴──────────┴────────┘  │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

- 对象地址为 key，通过哈希落到某个 SideTable，不同对象可能落在不同桶，减少锁竞争。
- `RefcountMap` 存溢出后的引用计数。
- `weak_table_t` 存所有指向该对象的弱引用指针；对象释放时遍历这张表，把弱引用置为 `nil`。
- 分桶结构的意义：如果全局只有一把锁，所有对象的 retain/release 都会串行；分桶后只有落在同一桶的对象才竞争。

### 2.4 Tagged Pointer

从 64 位 iOS 开始，系统引入 Tagged Pointer 优化小对象（`NSNumber`、`NSDate`、短 `NSString`）的存储：

```
传统对象：
┌────────────────┐      ┌────────────────────────┐
│ 指针（堆地址）  │─────▶│ 堆上的 NSNumber 对象    │
└────────────────┘      │ isa + 引用计数 + 数据    │
                        └────────────────────────┘
                         需要分配、释放、维护引用计数

Tagged Pointer：
┌──────────────────────────────────────┐
│ Tag（类型标记） │ Data（直接存数据）   │
└──────────────────────────────────────┘
 指针本身就是值，不指向任何堆内存
```

关键点：

1. 指针里直接存数据，省掉堆分配和引用计数维护。
2. `objc_msgSend` 能识别 Tagged Pointer，比如 `NSNumber` 的 `intValue` 直接从指针提取数据，省去一次消息发送。
3. 指针位不够装数据时，才退回普通堆对象。
4. 判断方式：iOS 平台最高有效位（第 64 位）为 1；Mac 平台最低有效位为 1。

> 我的理解：Tagged Pointer 不是对象，所以给它发消息时千万不要用 `object_getClass` 去拿类再判断，也不要直接访问 `isa`。另一个常见坑是：如果代码里对 Tagged Pointer 做了指针比较或位运算，在 32 位设备上没问题，到 64 位设备就可能出现「两个 NSNumber 指针相同但值不同」的误判。

### 2.5 位运算枚举：一个实用的小技巧

isa 位域和日常开发中的「多选枚举」用的是同一套位运算思想：

```c
typedef NS_OPTIONS(NSUInteger, SQOptions) {
    SQOptionOne   = 1 << 0,   // 0b0001
    SQOptionTwo   = 1 << 1,   // 0b0010
    SQOptionThree = 1 << 2,   // 0b0100
    SQOptionFour  = 1 << 3,   // 0b1000
};

// 组合：按位或
SQOptions options = SQOptionOne | SQOptionTwo | SQOptionThree;  // 0b0111

// 判断包含：按位与
if (options & SQOptionOne)   { /* 包含 One */ }
if (options & SQOptionFour)  { /* 不包含 Four */ }
```

```
 0b0111       组合值
&0b0001       判断 One
 ------
 0b0001       非 0 → 包含

 0b0111       组合值
&0b1000       判断 Four
 ------
 0b0000       为 0 → 不包含
```

用 `1 << n` 而不是手写 `1/2/4/8`，既避免写错数字，又让每个选项对应一个独立的 bit，天然支持组合与判断。这也是 `UIViewAutoresizing`、`NSJSONReadingOptions` 这类系统枚举的设计方式。

---

## 三、KVO 与 KVC 的底层实现

### 3.1 KVO：isa-swizzling

KVO（Key-Value Observing）监听属性变化的本质是「运行时偷偷换类」：

```
注册监听前：
┌──────────────┐   isa   ┌──────────────┐
│ person 实例   │────────▶│ Person 类     │
└──────────────┘         └──────────────┘

注册监听后：
┌──────────────┐   isa   ┌───────────────────────┐
│ person 实例   │────────▶│ NSKVONotifying_Person │ （runtime 动态生成子类）
└──────────────┘         └───────────┬───────────┘
                                     │ superclass
                                     ▼
                              ┌──────────────┐
                              │ Person 类     │
                              └──────────────┘
```

流程：

1. 系统用 runtime 动态生成被监听类的子类，类名前缀是 `NSKVONotifying_`。
2. 把实例的 `isa` 指向这个子类。
3. 子类重写被监听属性的 `setter`，在调用父类的 setter 前后插入通知逻辑。
4. 直接给属性赋值会走 setter，所以能触发监听；直接改成员变量（如 `_name = @"x"`）不走 setter，不会触发。

有两个容易被忽略的细节：

- 通过 KVC 赋值时，即使没有显式 setter，也会触发 KVO。因为 KVC 底层会调用 `willChangeValueForKey:` 和 `didChangeValueForKey:`，这两个方法会主动触发通知。
- 如果类实现了 `+automaticallyNotifiesObserversForKey:` 并返回 `NO`，即使走了 setter 也不会通知，此时必须手动调用 `willChange/didChange`。

> 我的理解：KVO 的「换 isa」手法说明一件事——OC 对象的类型在运行时是可变的。也正因如此，调试时打印对象的 `class` 方法可能会看到原类名（子类重写了 `-class` 来伪装），要看真实类型得用 `object_getClass(obj)`。

### 3.2 KVC：查找顺序

KVC（Key-Value Coding）通过字符串 key 间接读写属性，查找顺序有严格规则。

**设值 `setValue:forKey:`**：

```
1. 查找 set<Key>: 或 _set<Key>: 方法
   ├─ 找到 → 直接调用（此时会触发 KVO）
   └─ 没找到 ↓
2. 检查 +accessInstanceVariablesDirectly 返回值
   ├─ NO  → 调用 setValue:forUndefinedKey:，默认抛异常
   └─ YES ↓
3. 按 _<key> → _is<Key> → <key> → is<Key> 顺序查找成员变量
   ├─ 找到 → 直接赋值
   └─ 没找到 → 抛 NSUnknownKeyException
```

注意：方法查找是先当前类再父类，直到找到为止；成员变量查找同样先当前类再父类。setter 优先于直接访问成员变量，这就是为什么走 KVC 一定能触发 KVO。

**取值 `valueForKey:`**：

```
1. 查找 get<Key>、<key>、is<Key>、_<key> 方法（按顺序）
2. 没找到 → +accessInstanceVariablesDirectly 判断
3. YES → 按 _<key> → _is<Key> → <key> → is<Key> 顺序找成员变量
4. 都没找到 → valueForUndefinedKey: 抛异常
```

KVC 的典型用途：字典转模型、批量给属性赋值、私有属性访问、触发 KVO。但它是字符串匹配，编译器不做检查，key 写错只能运行时才发现，所以建议把 key 定义成常量。

---

## 四、Category、Extension 与关联对象

### 4.1 Category 的底层结构

Category（分类）用于在不修改原类的前提下添加方法。编译后它是一个 `category_t` 结构体：

```c
struct category_t {
    const char *name;                    // 类名
    struct classref *cls;                // 所属类
    struct method_list_t *instanceMethods; // 实例方法列表
    struct method_list_t *classMethods;    // 类方法列表
    struct protocol_list_t *protocols;     // 协议列表
    struct property_list_t *properties;    // 属性列表
};
```

关键点：**编译时分类方法并未合并进类**，而是在运行时由 Runtime 完成：

```
┌─────────────────────────────────────────────────────────┐
│ 编译期                                                   │
│  类：方法列表 [原始方法]                                   │
│  分类：category_t [分类方法]                              │
└───────────────────────────┬─────────────────────────────┘
                            │ runtime 加载镜像时
                            ▼
┌─────────────────────────────────────────────────────────┐
│ attachCategories → remethodizeClass                     │
│  把分类方法/属性/协议「插到」类的方法列表前面               │
│    类对象：实例方法列表 ← 分类实例方法                     │
│    元类对象：类方法列表   ← 分类类方法                     │
└─────────────────────────────────────────────────────────┘
```

因为分类方法被插在前面，所以**同名方法会覆盖类的原始方法**；多个分类都有同名方法时，后编译的分类优先（可通过 Build Phases → Compile Sources 调整顺序）。

> 我的理解：很多人以为分类「扩展」了类，其实是「覆盖 + 追加」。这也是为什么分类里调用 `[super xxx]` 要非常谨慎——你覆盖的是原类方法，但 `super` 指向父类方法，不会调用回原类的实现。

### 4.2 Extension 与 Category 的区别

Extension（类扩展）常被称为「匿名分类」，但两者的实现时机完全不同：

| 对比项 | Category | Extension |
|---|---|---|
| 合并时机 | 运行时动态合并 | 编译期就合并到类里 |
| 能否添加成员变量 | 不能（只能间接用关联对象） | 可以 |
| 是否依赖 Runtime | 是 | 否 |
| 典型用途 | 给系统类/其他类加方法 | 声明私有属性、私有方法 |
| 效率 | 运行时有合并开销 | 无运行时开销 |

```
Category:  .m 编译完 → category_t 独立存在 → 运行时 attach → 类
Extension: 编译期直接写进类的结构 → 类（没有任何运行时步骤）
```

所以能用 Extension 表达私有成员时，不要用 Category 绕圈子。

### 4.3 关联对象：给分类加「属性」

在分类里声明 `@property` 只会生成 setter/getter 声明，**不会生成成员变量**。要真正存值，必须用关联对象 API：

```objc
// 设置
objc_setAssociatedObject(obj, &key, value, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
// 获取
id value = objc_getAssociatedObject(obj, &key);
// 移除某个
objc_setAssociatedObject(obj, &key, nil, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
// 移除全部（慎用，会影响其他分类设置的关联对象）
objc_removeAssociatedObjects(obj);
```

observed storage structure：

```
┌──────────────────────────────────────────────────────────┐
│ AssociationsManager（全局单例，管理所有关联对象）           │
│  ┌────────────────────────────────────────────────────┐  │
│  │ AssociationsHashMap                                │  │
│  │  ┌──────────────┬──────────────────────────────┐  │  │
│  │  │disguised_ptr │ ObjectAssociationMap         │  │  │
│  │  │（对象地址）   │  ┌──────┬─────────────────┐  │  │  │
│  │  │              │  │ key  │ ObjectAssociation│  │  │  │
│  │  │              │  │ void*│ ┌──────┬───────┐ │  │  │  │
│  │  │              │  │      │ │policy│ value │ │  │  │  │
│  │  │              │  │      │ └──────┴───────┘ │  │  │  │
│  │  │              │  └──────┴─────────────────┘  │  │  │
│  │  └──────────────┴──────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

这是一个两级哈希：第一级 key 是对象地址（`DISGUISE(obj)`），第二级 key 是传入的 `void *key`，value 是策略 + 值。设置 `nil` 等价于移除。对象销毁时，系统会自动清理它对应的整个 map，不需要手动释放。

常用的关联策略：

| 策略 | 等价属性语义 |
|---|---|
| `OBJC_ASSOCIATION_ASSIGN` | `assign` |
| `OBJC_ASSOCIATION_RETAIN_NONATOMIC` | `strong, nonatomic` |
| `OBJC_ASSOCIATION_COPY_NONATOMIC` | `copy, nonatomic` |
| `OBJC_ASSOCIATION_RETAIN` | `strong, atomic` |
| `OBJC_ASSOCIATION_COPY` | `copy, atomic` |

> 我的理解：关联的 key 一定要用「地址稳定的静态变量」（如 `static char kNameKey;` 取 `&kNameKey`），不要用 `@"name"` 字符串常量。字符串常量地址在不同模块可能不同，容易导致取不到值。另外关联对象存活在全局表里，生命周期与对象绑定但不在对象 ivar 里，所以不能在 `-dealloc` 里依赖它做资源释放顺序控制。

---

## 五、Block 的本质与内存管理

### 5.1 Block 是什么

Block 是「封装了函数调用和调用环境的 Objective-C 对象」。它既有代码，也有代码执行时需要的上下文（捕获的变量）：

```objc
// 定义并立即调用（没意义，只是语法演示）
^{ NSLog(@"这就是 block"); }();

// 正确的用法：保存起来，需要时再调用
void (^blockName)(void) = ^{
    NSLog(@"这就是 block");
};
blockName();   // 在需要的时候调用
```

Block 底层是一个结构体，第一个成员是 `isa`，所以它本质上就是一个 OC 对象：

```
┌──────────────────────────────────────────────┐
│ Block（OC 对象）                              │
│  ┌──────────┬──────────┬──────────┬────────┐ │
│  │ isa      │ flags    │ invoke   │ descriptor │
│  └────┬─────┴──────────┴────┬─────┴────────┘ │
│       │                     │ 函数指针        │
│       │                     ▼                │
│       │              ┌──────────────────┐    │
│       │              │  Block 的函数体   │    │
│       │              └──────────────────┘    │
│       ▼                                      │
│  ┌──────────────────────────────────────┐    │
│  │ 捕获的变量（copy/dispose 辅助函数）    │    │
│  └──────────────────────────────────────┘    │
└──────────────────────────────────────────────┘
```

### 5.2 Block 的三种类型

Block 有三种类型，都继承自 `NSBlock`，可以通过 `class` 或 `isa` 查看：

| 类型 | 存储位置 | 产生条件 |
|---|---|---|
| `_NSConcreteGlobalBlock` | `.text` 代码段 | 不访问任何 auto 变量 |
| `_NSConcreteStackBlock` | 栈 | 访问了 auto 变量，且没有被 copy |
| `_NSConcreteMallocBlock` | 堆 | StackBlock 执行 copy 之后 |

```
┌─────────────────────────────────────────────────────────┐
│  内存区域划分                                            │
├──────────────────────────┬──────────────────────────────┤
│ .text 代码段              │ GlobalBlock                  │
│ （程序结束才销毁）         │ 不捕获 auto 变量              │
├──────────────────────────┼──────────────────────────────┤
│ 堆 heap                  │ MallocBlock                  │
│ （手动管理生命周期）       │ StackBlock copy 后产生        │
├──────────────────────────┼──────────────────────────────┤
│ 栈 stack                 │ StackBlock                   │
│ （函数返回即销毁）         │ 捕获了 auto 变量              │
└──────────────────────────┴──────────────────────────────┘
```

为什么 StackBlock 必须 copy 到堆上？因为栈上的 Block 生命周期跟着当前函数栈帧，函数一返回，Block 的内存就被回收了。如果把它赋给一个属性或异步回调，等你再调用时访问的是已经失效的内存。ARC 下很多场景编译器会自动插入 copy（比如 Block 作为返回值、赋值给 strong 属性、作为参数传给某些系统 API），但手动管理时要有意识。

### 5.3 对象类型 auto 变量的捕获

当 Block 内部访问了对象类型的 auto 变量时，内存管理行为分两种情况：

```
Block 在栈上：
┌──────────────┐         ┌──────────────┐
│ StackBlock   │         │ obj 对象      │
│ （不持有 obj）│········▶│ 引用计数不变  │
└──────────────┘         └──────────────┘
  栈上不会对 auto 变量产生强引用 → 对象可能提前释放

Block 被 copy 到堆上：
   调用 Block 内部的 copy 函数
            │
            ▼
   _Block_object_assign()
            │
            ▼
   根据 auto 变量修饰符（__strong / __weak / __unsafe_unretained）
   做对应的 retain / 弱引用操作

Block 从堆上移除：
   调用 dispose 函数 → _Block_object_dispose() → 释放捕获的对象
```

| 时机 | 调用的函数 | 作用 |
|---|---|---|
| 栈 Block 复制到堆 | `copy` → `_Block_object_assign` | 按修饰符建立强/弱引用 |
| 堆 Block 被废弃 | `dispose` → `_Block_object_dispose` | 释放引用的对象 |

这就是 Block 循环引用的由来：如果对象强持有 Block，Block 又强捕获了对象，就形成环。

```
┌──────────┐  strong  ┌──────────┐
│  self    │◀─────────│  Block    │
│ (VC)     │─────────▶│ (堆上)    │
└──────────┘ 捕获self └──────────┘
       ↑___________________|
              循环引用
```

解法是用 `__weak`（或 `__block` 配合手动置 nil）：

```objc
__weak typeof(self) weakSelf = self;
self.block = ^{
    __strong typeof(weakSelf) strongSelf = weakSelf;
    if (!strongSelf) return;
    [strongSelf doSomething];
};
```

> 我的理解：block 里用 `__strong typeof(weakSelf) strongSelf = weakSelf;` 这一步不是多余的。如果直接用 weakSelf，Block 执行到一半对象可能被释放，导致后续访问半途而废；先转 strong 能保证整个 Block 执行期间对象存活。

### 5.4 `__block` 的本质

默认情况下，Block 内部不能修改外部 auto 变量（只能读值，因为捕获的是值拷贝）。`__block` 用于解决这个问题：编译器会把 `__block` 变量包装成一个对象。

```objc
__block int age = 10;
^{
    age = 20;   // 可以修改
}();
```

底层包装结构大致是：

```c
struct __Block_byref_age_0 {
    void *__isa;
    struct __Block_byref_age_0 *__forwarding;  // 指向自己（关键）
    int __flags;
    int __size;
    int age;                                   // 真正的变量值
};

struct __main_block_impl_0 {
    struct __block_impl impl;
    struct __main_block_desc_0 *Desc;
    struct __Block_byref_age_0 *age;           // 捕获的是包装对象的指针
};
```

```
普通 auto 变量：          __block 变量：
┌────────────┐           ┌────────────────────────┐
│ age = 10   │           │ byref 对象              │
│ （值拷贝）  │           │  isa / forwarding / age │
└────────────┘           └───────────┬────────────┘
 Block 拿到的是副本                   │ 指针共享
 改了不影响外部                       ▼
                            Block 和外部都通过
                            forwarding 访问同一份值
```

`__forwarding` 指针是理解 `__block` 的核心：Block 从栈复制到堆时，栈上的 byref 对象会把 `forwarding` 指向堆上的新对象，这样无论通过栈上还是堆上的引用访问，最终都落到堆里那一份数据。

注意：`__block` 不能修饰全局变量和静态变量，因为它们本来就在全局数据区，不需要包装。

### 5.5 `__block` 的内存管理

`__block` 变量被捕获后的引用计数行为：

```
Block 在栈上时：
  → 不会对 __block 变量产生强引用

Block copy 到堆上时：
  → copy 函数 → _Block_object_assign(..., 8 /* BLOCK_FIELD_IS_BYREF */)
  → 对 __block 变量形成强引用（retain）

Block 从堆上移除时：
  → dispose 函数 → _Block_object_dispose(..., 8)
  → 释放 __block 变量
```

对象类型的 auto 变量使用标志位 `3`（`BLOCK_FIELD_IS_OBJECT`），`__block` 变量使用 `8`（`BLOCK_FIELD_IS_BYREF`），Runtime 靠这个标志区分处理：

```
                  _Block_object_assign
                          │
         ┌────────────────┴────────────────┐
         ▼                                 ▼
  flag=3 (OBJECT)                    flag=8 (BYREF)
  对象类型 auto 变量                   __block 包装对象
  按 __strong/__weak 处理             直接 retain byref 对象
```

如果一个 `__block` 变量修饰的是对象类型，情况更复杂：

```
__block 变量在栈上：
  → 不会对指向的对象产生强引用

__block 变量被 copy 到堆时：
  → byref 对象内部的 copy 函数 → _Block_object_assign
  → 根据对象修饰符（__strong/__weak/__unsafe_unretained）建立引用
     （ARC 下 retain，MRC 下不会 retain）

__block 变量从堆上移除：
  → dispose → _Block_object_dispose → 释放指向的对象
```

> 我的理解：能用 `__weak` 解决循环引用时，就别用 `__block`。`__block` 修饰对象会把对象包进 byref 结构，多一层间接访问，还会让对象生命周期变得不直观（它在 Block 执行完后才释放，而不是作用域结束）。`__block` 的正经用途是「需要在 Block 里改写变量值」，比如控制一个 `BOOL shouldStop` 标志。

---

## 六、Runtime 与消息机制

### 6.1 Runtime 是什么

Objective-C 是一门动态性很强的语言：很多决定可以推迟到程序运行时才做。支撑这些动态能力的，是一套 C 语言 API，也就是 Runtime。

我们平时写的 OC 代码，底层基本都会转成 Runtime API 调用。典型应用场景：

1. 用关联对象给分类添加属性；
2. 遍历类的成员变量（字典转模型、自动归档解档、修改 UITextField 占位文字颜色）；
3. 交换方法实现（Hook 系统方法做统一处理）；
4. 用消息转发机制解决「方法找不到」问题；
5. 动态创建类、动态添加方法。

### 6.2 常用 Runtime API

**类相关**：

```c
Class objc_allocateClassPair(Class superclass, const char *name, size_t extraBytes); // 动态创建类
void  objc_registerClassPair(Class cls);          // 注册类（注册前要加成员变量）
void  objc_disposeClassPair(Class cls);           // 销毁类
Class object_getClass(id obj);                    // 获取 isa 指向的 Class
Class object_setClass(id obj, Class cls);         // 设置 isa 指向
BOOL  object_isClass(id obj);                     // 判断是否为 Class
BOOL  class_isMetaClass(Class cls);               // 判断是否为元类
Class class_getSuperclass(Class cls);             // 获取父类
```

**成员变量相关**：

```c
Ivar  class_getInstanceVariable(Class cls, const char *name);   // 获取某个 ivar
Ivar *class_copyIvarList(Class cls, unsigned int *outCount);    // 拷贝列表（需 free）
void  object_setIvar(id obj, Ivar ivar, id value);              // 设值
id    object_getIvar(id obj, Ivar ivar);                        // 取值
BOOL  class_addIvar(Class cls, const char *name, size_t size,
                    uint8_t alignment, const char *types);      // 仅未注册的类可添加
const char *ivar_getName(Ivar v);
const char *ivar_getTypeEncoding(Ivar v);
```

**方法相关**：

```c
Method class_getInstanceMethod(Class cls, SEL name);
Method class_getClassMethod(Class cls, SEL name);
IMP    class_getMethodImplementation(Class cls, SEL name);
IMP    method_setImplementation(Method m, IMP imp);
void   method_exchangeImplementations(Method m1, Method m2);
Method *class_copyMethodList(Class cls, unsigned int *outCount); // 需 free
BOOL   class_addMethod(Class cls, SEL name, IMP imp, const char *types);
IMP    class_replaceMethod(Class cls, SEL name, IMP imp, const char *types);
SEL    method_getName(Method m);
IMP    method_getImplementation(Method m);
const char *method_getTypeEncoding(Method m);
unsigned int method_getNumberOfArguments(Method m);
```

> 我的理解：凡是 API 名字里带 `copy` 的（`class_copyIvarList`、`class_copyMethodList`、`method_copyReturnType` 等），底层都是 `malloc` 出来的，用完必须 `free`，否则在循环里遍历几十个类就会泄漏出可观的内存。这是个很常见的面试加分点。

### 6.3 objc_msgSend 三大阶段

OC 的方法调用都会被编译成 `objc_msgSend(receiver, selector, ...)`。其内部有三个阶段：

```
┌──────────────────────────────────────────────────────────┐
│ 阶段 1：消息发送 Message Sending                          │
│   receiver → isa → cache → class_rw_t → superclass 链     │
│   找到 IMP → 调用；找不到 → 进入阶段 2                     │
└───────────────────────────┬──────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────┐
│ 阶段 2：动态方法解析 Dynamic Method Resolution             │
│   +resolveInstanceMethod: / +resolveClassMethod:          │
│   动态添加方法实现后返回 YES → 重新走消息发送               │
└───────────────────────────┬──────────────────────────────┘
                            ▼
┌──────────────────────────────────────────────────────────┐
│ 阶段 3：消息转发 Message Forwarding                        │
│   forwardingTargetForSelector: → forwardInvocation:       │
│   都没有处理 → doesNotRecognizeSelector: 崩溃              │
└──────────────────────────────────────────────────────────┘
```

### 6.4 阶段一：消息发送的完整流程

```
                    ┌──────────────────┐
                    │ receiver 是 nil？ │
                    └────┬────────┬────┘
                      是 │        │ 否
                         ▼        ▼
                    ┌────────┐  ┌──────────────────────────┐
                    │ 静默返回 │  │ receiver 通过 isa 找到     │
                    │ (0)    │  │ receiverClass            │
                    └────────┘  └────────────┬─────────────┘
                                            ▼
                                ┌──────────────────────────┐
                                │ receiverClass 的 cache    │
                                │ 中查找 selector           │
                                └────┬──────────────┬───────┘
                                  找到│              │没找到
                                     ▼              ▼
                              ┌──────────┐  ┌──────────────────────┐
                              │ 调用 IMP │  │ 在 class_rw_t 中查找   │
                              │ 结束     │  │ 已排序→二分；未排序→遍历│
                              └──────────┘  └────┬───────────┬──────┘
                                               找到│           │没找到
                                                  ▼           ▼
                                   ┌──────────────────┐  ┌──────────────┐
                                   │ 调用并缓存到      │  │ 沿 superclass│
                                   │ receiverClass    │  │ 重复上述查找  │
                                   │ 的 cache          │  └────┬─────────┘
                                   └──────────────────┘       │
                                                               ▼
                                                   ┌───────────────────┐
                                                   │ 到根类还没找到      │
                                                   │ → 动态方法解析      │
                                                   └───────────────────┘
```

几个关键点：

- **nil 接收者**：给 `nil` 发消息不会崩溃，直接返回 0，这是 OC 的重要特性。
- **缓存优先**：`cache` 是哈希表，查找是 O(1)；方法列表查找要二分或遍历。所以热路径几乎都命中缓存。
- **找到后回填缓存**：从 `class_rw_t` 找到的方法会写进 `receiverClass` 的 cache，下次就快了。注意是写进「 receiver 的类」，不是写进找到它的父类。
- **继承链查找**：通过 `superclass` 指针逐级向上，直到 `nil`。

### 6.5 阶段二：动态方法解析

如果消息发送阶段没找到方法，Runtime 会给类一次「临时补方法」的机会：

```objc
+ (BOOL)resolveInstanceMethod:(SEL)sel {
    if (sel == @selector(fetchData)) {
        // 把已有的 otherMethod 的实现挂到 fetchData 上
        Method m = class_getInstanceMethod(self, @selector(otherMethod));
        class_addMethod(self, sel, method_getImplementation(m), method_getTypeEncoding(m));
        return YES;   // 告诉 Runtime：已经补好了，重新走消息发送
    }
    return NO;
}

+ (BOOL)resolveClassMethod:(SEL)sel {
    // 类方法在元类里补，逻辑同上
    return NO;
}
```

返回 `YES` 后，Runtime 会重新执行消息发送流程；返回 `NO` 则进入消息转发。这个机制常用于 `@dynamic` 属性（如 CoreData 的 NSManagedObject），实现「运行时才决定方法实现」。

### 6.6 阶段三：消息转发

消息转发分两轮，越往后越灵活也越昂贵：

```
没找到方法
    │
    ▼
┌───────────────────────────────────────────────┐
│ 快速转发：forwardingTargetForSelector:         │
│ 返回一个能处理该消息的对象（不能返回 self）       │
└─────────────┬─────────────────────────────────┘
              │ 返回 nil 或未实现
              ▼
┌───────────────────────────────────────────────┐
│ 慢速转发：methodSignatureForSelector:          │
│ 返回方法签名（参数/返回值类型）                  │
│           ↓                                    │
│ forwardInvocation:                             │
│ 拿到 NSInvocation，可以改 target、改参数、转发   │
└─────────────┬─────────────────────────────────┘
              │ 都没处理
              ▼
     doesNotRecognizeSelector: → 崩溃
```

```objc
// 快速转发示例
- (id)forwardingTargetForSelector:(SEL)aSelector {
    if (aSelector == @selector(otherMethod)) {
        return self.backupObject;   // 交给备用对象处理
    }
    return [super forwardingTargetForSelector:aSelector];
}

// 慢速转发示例
- (NSMethodSignature *)methodSignatureForSelector:(SEL)aSelector {
    if (aSelector == @selector(otherMethod)) {
        return [NSMethodSignature signatureWithObjCTypes:"v@:"];
    }
    return [super methodSignatureForSelector:aSelector];
}

- (void)forwardInvocation:(NSInvocation *)anInvocation {
    if ([self.backupObject respondsToSelector:anInvocation.selector]) {
        [anInvocation invokeWithTarget:self.backupObject];
    } else {
        [super forwardInvocation:anInvocation];
    }
}
```

> 我的理解：快速转发开销小，适合一对一的代理转发；慢速转发能改写参数和调用目标，适合做「多播」「日志埋点」「容灾兜底」。但两条路都别滥用——消息转发绕过了编译期检查，写错了只有运行时才发现。真正稳定的方案仍然是协议 + 明确的接口。

### 6.7 `+load` 与 `+initialize`

这两个方法看着像，调用机制完全不同：

| 对比项 | `+load` | `+initialize` |
|---|---|---|
| 调用方式 | Runtime 直接按函数地址调用 | 通过 `objc_msgSend` 调用 |
| 调用时机 | 类/分类被加载时（很早） | 类第一次收到消息时（懒加载） |
| 调用次数 | 类只调用 1 次 | 每个类只初始化 1 次，父类可能被调用多次 |
| 是否走继承 | 不继承，子类不会自动调用父类 load | 先初始化父类，再初始化子类 |

**`load` 的调用顺序**：

```
1. 先调用所有类的 +load
   a) 先编译的类优先
   b) 调用子类 load 之前先调用父类的 load
2. 再调用所有分类的 +load
   先编译的分类优先
```

**`initialize` 的调用顺序**：

```
1. 先初始化父类
2. 再初始化子类
   （如果子类没实现 +initialize，最终执行的是父类的实现，
    所以父类实现里要用 [self class] 判断，避免重复逻辑）
```

```objc
+ (void)initialize {
    if (self == [MyBase class]) {
        // 只做一次的基础初始化
    }
}
```

> 我的理解：`+load` 早到连 autorelease pool 都可能还没建立，里面不要做复杂逻辑，更不要依赖其他类已初始化。很多「Method Swizzling 写在 +load 里」的做法就是为了尽早生效，但要注意同一分类里交换顺序在多次 load 时的幂等性。`+initialize` 是懒加载的，如果类从来没被用过，它永远不会执行。

---

## 七、RunLoop：事件循环的完整逻辑

### 7.1 什么是 RunLoop

RunLoop 是一个「运行循环」：线程在里面循环处理事件，没事件时休眠，有事件时唤醒。它的核心价值是让线程「闲时不烧 CPU，忙时立即响应」。

应用范畴：

- 定时器（NSTimer）
- `performSelector:...afterDelay:`
- GCD Async Main Queue
- 事件响应、手势识别、界面刷新
- 网络请求回调
- AutoreleasePool 的创建与销毁

```
┌───────────────────────────────────────────────┐
│              RunLoop 循环                      │
│   ┌───────────────────────────────────────┐   │
│   │ 有事件？                              │   │
│   └──────┬───────────────────┬────────────┘   │
│       否 │                   │ 是             │
│          ▼                   ▼                │
│   ┌─────────────┐   ┌────────────────────┐   │
│   │ 休眠（不耗CPU）│   │ 处理 Timer/Source  │   │
│   │ 等待事件唤醒  │   │ 处理 Block/Observer│   │
│   └──────┬──────┘   └─────────┬──────────┘   │
│          └──────────┬─────────┘               │
│                     ▼                         │
│               继续下一轮循环 ──────────────────┘
└───────────────────────────────────────────────┘
```

主线程默认开启 RunLoop，所以 App 能一直响应用户操作；子线程默认没有 RunLoop，需要手动获取并运行。

### 7.2 RunLoop 相关的五个类

CoreFoundation 中定义了 5 个类：

| 类 | 作用 |
|---|---|
| `CFRunLoopRef` | RunLoop 本体 |
| `CFRunLoopModeRef` | 运行模式 |
| `CFRunLoopSourceRef` | 事件源（输入事件） |
| `CFRunLoopTimerRef` | 定时器 |
| `CFRunLoopObserverRef` | 观察者（监听 RunLoop 状态变化） |

结构关系：

```
┌────────────────────────────────────────────────────────────┐
│ CFRunLoop                                                   │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ _pthread     │  │ _currentMode     │  │ _modes       │  │
│  │ （所属线程）   │  │ （当前运行模式）  │  │ （所有模式）  │  │
│  └──────────────┘  └────────┬─────────┘  └──────┬───────┘  │
│  ┌──────────────────┐        │                   │          │
│  │ _commonModes     │        ▼                   ▼          │
│  │ _commonModeItems │  ┌───────────────────────────────┐   │
│  └──────────────────┘  │ CFRunLoopMode                 │   │
│                        │  ┌────────┐ ┌────────┐        │   │
│                        │  │sources0│ │sources1│        │   │
│                        │  └────────┘ └────────┘        │   │
│                        │  ┌────────┐ ┌────────┐        │   │
│                        │  │observers│ │timers  │        │   │
│                        │  └────────┘ └────────┘        │   │
│                        └───────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

一个 RunLoop 有多个 Mode，但同一时刻只能运行在其中一个 Mode 下。切换 Mode 需要退出当前 Loop 再重新进入，目的就是隔离不同 Mode 的事件源，避免互相干扰。

常见的两个 Mode：

- `kCFRunLoopDefaultMode`：App 空闲时的默认模式。
- `UITrackingRunLoopMode`：界面滑动时的模式。

这就是「NSTimer 在 tableView 滑动时停住」的原因：Timer 被加到了 DefaultMode，滑动时 RunLoop 切到了 TrackingMode，Timer 不再被处理。解决办法是把 Timer 加到 `NSRunLoopCommonModes`（它其实是 DefaultMode 和 TrackingMode 的统称标记）。

### 7.3 RunLoop 的运行逻辑（11 步）

```
01  通知 Observers：进入 Loop
02  通知 Observers：即将处理 Timers
03  通知 Observers：即将处理 Sources
04  处理 Blocks
05  处理 Source0（可能再次处理 Blocks）
06  如果存在 Source1 → 跳到第 8 步
07  通知 Observers：开始休眠（等待消息唤醒）  ← CPU 真正休息的地方
08  通知 Observers：结束休眠（被消息唤醒）
      ├─ 处理 Timer
      ├─ 处理 GCD Async To Main Queue
      └─ 处理 Source1
09  处理 Blocks
10  根据执行结果决定：回到第 02 步 / 退出 Loop
11  通知 Observers：退出 Loop
```

各类事件源与观察者的职责：

```
Source0        Source1                  Timers
触摸事件        基于 Port 的线程通信       NSTimer
performSelector :onThread:  系统事件捕捉  performSelector:afterDelay:

Observers
监听 RunLoop 状态；UI 刷新在 BeforeWaiting 阶段，
AutoreleasePool 也在 BeforeWaiting 阶段做 pop/push
```

> 我的理解：AutoreleasePool 在 RunLoop 的 BeforeWaiting 时机销毁并重建，这解释了一个常见现象——大量临时对象不会立刻释放，而是在一次事件循环结束后统一释放。如果你在循环里创建大量 autorelease 对象（比如批量处理图片），最好自己套一层 `@autoreleasepool`，别等 RunLoop 那一轮。

### 7.4 GCD 定时器

`NSTimer` 受 RunLoop Mode 影响，滑动时容易失准。对精度要求高、又不想被 Mode 干扰的场景，可以用 `dispatch_source` 做定时器：

```objc
// 队列：需要异步回调时换成非主队列
dispatch_queue_t queue = dispatch_queue_create("timer.queue", DISPATCH_QUEUE_SERIAL);

// 创建定时器源
dispatch_source_t timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, queue);

// 参数：2 秒后开始，每 1 秒触发，误差 0 纳秒
NSTimeInterval start = 2.0;
NSTimeInterval interval = 1.0;
dispatch_source_set_timer(timer,
                          dispatch_time(DISPATCH_TIME_NOW, start * NSEC_PER_SEC),
                          interval * NSEC_PER_SEC,
                          0);

// ⚠️ Block 捕获 self 会强引用，注意用 __weak 打破循环
__weak typeof(self) weakSelf = self;
dispatch_source_set_event_handler(timer, ^{
    __strong typeof(weakSelf) self = weakSelf;
    [self doSomething];
});

// 启动
dispatch_resume(timer);

// ⚠️ 必须强引用持有 timer，否则出了作用域立刻销毁，回调不会触发
self.timer = timer;
```

三个必踩的坑：

1. `dispatch_source_t` 不强持有就立即释放，必须用属性保存。
2. Block 捕获 `self` 形成循环引用，用 `__weak` 打破。
3. `dispatch_source_set_timer` 的第三个参数是「误差容限」，设 0 表示尽量精确，但过度精确会增加功耗。

---

## 八、多线程：pthread、GCD 与 NSOperation

### 8.1 四种多线程方案

| 方案 | 语言 | 生命周期管理 | 特点 |
|---|---|---|---|
| `pthread` | C | 程序员手动 | 跨平台（Unix/Linux/Windows），最底层 |
| `NSThread` | OC | 程序员手动 | 面向对象，用得较少 |
| `GCD` | C | 系统自动 | 替代 NSThread，性能最好，用得最多 |
| `NSOperation` | OC | 系统自动 | 底层是 GCD，面向对象，支持依赖与取消 |

四者的共同底层都是 `pthread`。日常开发的选型建议：

```
需要最大程度控制 + 跨平台代码 → pthread
偶尔需要直接操作线程            → NSThread
普通异步任务、并发控制           → GCD（首选）
有依赖关系、需要取消/暂停/进度    → NSOperation
```

### 8.2 任务与队列

理解 GCD 只需要两个概念：

**任务 = 要执行的代码**，有两种执行方式：

- **同步 `sync`**：立即在当前线程执行，执行完才返回；会阻塞当前线程。
- **异步 `async`**：不要求立即执行，可以创建子线程执行；不阻塞当前线程。

**队列 = 任务的执行方式**：

- **并发队列 Concurrent**：允许多个任务同时执行。
- **串行队列 Serial**：任务一个接一个执行。
- **主队列 Main Queue**：特殊的串行队列，任务一定在主线程执行。

```
┌─────────────────────────────────────────────┐
│ 并发队列                                     │
│  ┌─────┐ ┌─────┐ ┌─────┐                   │
│  │task1│ │task2│ │task3│  → 3 条线程同时跑   │
│  └─────┘ └─────┘ └─────┘                   │
├─────────────────────────────────────────────┤
│ 串行队列                                     │
│  task1 → task2 → task3  → 一条线程顺序执行    │
├─────────────────────────────────────────────┤
│ 主队列（特殊串行队列）                        │
│  task1 → task2 → task3  → 只能在主线程执行    │
└─────────────────────────────────────────────┘
```

队列遵守 FIFO（先进先出），但注意「先进先出」指的是**任务开始执行的顺序**，并发队列里后入队的任务可能先执行完。

### 8.3 sync/async × 三种队列的执行效果

| 组合 | 是否开启新线程 | 执行方式 |
|---|---|---|
| sync + 并发队列 | 否 | 串行执行（同步不产生新线程） |
| sync + 手动串行队列 | 否 | 串行执行 |
| sync + 主队列 | 否 | 串行执行（主线程）⚠️ 在主线程调用会死锁 |
| async + 并发队列 | 是 | 并发执行 |
| async + 手动串行队列 | 是 | 串行执行（只开一条新线程） |
| async + 主队列 | 否 | 串行执行（主线程） |

这张表是理解 GCD 的核心，建议直接背下来。最容易记错的是「sync + 并发队列」——同步任务永远不会开新线程，所以即使队列是并发的，也只能一个接一个执行。

### 8.4 死锁

经典死锁代码：

```objc
dispatch_queue_t queue = dispatch_get_main_queue();
dispatch_sync(queue, ^{
    NSLog(@"这行永远不会执行");
});
```

如果在主线程执行这段代码，过程是这样的：

```
主线程正在执行 viewDidLoad
        │
        │ 调用 dispatch_sync(mainQueue, block)
        ▼
主线程停下来等待 block 执行完（sync 的特性）
        │
        │ block 被放进主队列队尾
        ▼
主队列是串行队列，必须等主线程当前任务（viewDidLoad）结束
        │
        │ viewDidLoad 在等 block，block 在等 viewDidLoad 结束
        ▼
            ┌───────────────┐
            │   互相等待     │
            │    死锁       │
            └───────────────┘
```

结论：**往「当前串行队列」里同步添加任务，必定死锁**。同理，在自己创建的串行队列里 `dispatch_sync` 到同一个队列也会死锁。

> 我的理解：判断死锁只需要问两个问题——「这个队列是串行的吗？」「当前正在执行的线程是不是就是这个队列绑定的线程？」两个都是 YES 就死锁。GCD 的 `dispatch_queue_create` 创建的队列不需要手动 release，ARC 下系统会自动管理，这点比 CoreFoundation 对象省心。

---

## 九、线程同步与锁

### 9.1 常见锁的性能排序

在 iOS 中，常见的线程同步方案按性能从高到低大致是：

```
性能高 ┌────────────────────────────────────────────┐
       │ os_unfair_lock      iOS 10+，互斥锁，休眠唤醒 │
       │ OSSpinLock          自旋锁，忙等，已不推荐   │
       │ dispatch_semaphore  GCD 信号量，推荐         │
       │ pthread_mutex       Unix 通用互斥锁，推荐    │
       │ dispatch_queue      串行队列                 │
       │ NSLock              封装 pthread_mutex      │
       │ NSCondition         条件锁                  │
       │ pthread_mutex(recursive) 递归互斥锁          │
       │ NSRecursiveLock     封装递归锁               │
       │ NSConditionLock     基于 NSCondition 封装    │
       │ @synchronized       递归锁 + 哈希表，最慢    │
性能低 └────────────────────────────────────────────┘
```

几个必须知道的结论：

- **`OSSpinLock` 已不安全**：自旋锁在等待时忙等（一直占用 CPU），arm64 之后会出现优先级反转——低优先级线程持锁被挂起，高优先级线程忙等永远拿不到锁。iOS 10 起应使用 `os_unfair_lock` 替代。
- **`os_unfair_lock` / `pthread_mutex`**：等待时线程休眠，不浪费 CPU，是更稳妥的选择。
- **`@synchronized` 最慢**：本质是对传入对象做 hash，取对应的 `pthread_recursive_lock` 实例，还带递归锁开销。只在代码简洁性优先的情况下使用。

> 我的理解：选型时不要只看性能数字。临界区很小（几条指令）且冲突概率低时，自旋/信号量开销最小；临界区里有 I/O 或可能阻塞时，必须用会休眠的锁。另外递归锁虽然方便，但它隐藏了「同一线程重复加锁」的设计问题，很多场景重构后其实不需要递归锁。

### 9.2 读写锁：pthread_rwlock

当场景是「多读少写」时，普通互斥锁会把并发读也串行化，读写锁则允许多个读者同时进入：

```c
// 初始化
pthread_rwlock_t lock;
pthread_rwlock_init(&lock, NULL);

// 读加锁（多个线程可同时持有读锁）
pthread_rwlock_rdlock(&lock);
// 读尝试加锁（不阻塞，拿不到立即返回）
pthread_rwlock_tryrdlock(&lock);

// 写加锁（独占，等待所有读锁释放）
pthread_rwlock_wrlock(&lock);
// 写尝试加锁
pthread_rwlock_trywrlock(&lock);

// 解锁 / 销毁
pthread_rwlock_unlock(&lock);
pthread_rwlock_destroy(&lock);
```

```
┌───────────────────────────────────────────────────────┐
│ 读写锁规则                                             │
├──────────────┬──────────────┬─────────────────────────┤
│ 读 + 读       │ 读 + 写       │ 写 + 写                  │
│ 允许并发      │ 写等待读完成   │ 互斥，一次只有一个写者    │
└──────────────┴──────────────┴─────────────────────────┘
```

注意：等待锁的线程会进入休眠，不忙等，所以读多写少场景下性能明显好于互斥锁。

### 9.3 读写锁的 GCD 版本：dispatch_barrier_async

用 GCD 也能实现读写锁语义，写法更简洁：

```objc
// ⚠️ 必须是自己用 dispatch_queue_create 创建的并发队列
//    传串行队列或全局并发队列时，barrier 等同于普通 async
dispatch_queue_t queue = dispatch_queue_create("com.example.rw", DISPATCH_QUEUE_CONCURRENT);

// 读：并发执行
dispatch_async(queue, ^{
    // 同时可以有多条线程在读
});

// 写：栅栏任务，等前面所有读完成后执行，执行期间阻塞其他任务
dispatch_barrier_async(queue, ^{
    // 此队列中肯定没有其他读/写任务在执行
});
```

```
时间轴 →
┌─────────────────────────────────────────────────────────┐
│ 读1 ──────┐                                             │
│ 读2 ──────────┐       ┌── barrier 写 ──┐                 │
│ 读3 ─────┐    │       │                │                 │
│          ▼    ▼       ▼                ▼                 │
│  三条读并发完成 → 写独占执行 → 后续读继续执行               │
└─────────────────────────────────────────────────────────┘
```

> 我的理解：barrier 最容易踩的坑是「用了全局并发队列」。系统全局队列里跑着未知任务，barrier 无法真正隔离，所以 GCD 会把它当成普通 async。要写自己的并发队列，这是硬性前提。

---

## 十、HTTPS 原理与抓包

### 10.1 TLS 握手过程

HTTPS = HTTP + TLS。握手阶段的目标是：验证服务端身份，并协商出一个只有双方知道的对称密钥。

```
Client                                                    Server
  │                                                          │
  │ ① Client Hello                                           │
  │   TLS 版本 + 支持的加密算法 + random_C                    │
  │ ───────────────────────────────────────────────────────▶ │
  │                                                          │
  │ ② Server Hello                                           │
  │   选定加密算法 + random_S + 服务端证书（含公钥 P）         │
  │ ◀─────────────────────────────────────────────────────── │
  │                                                          │
  │ ③ 验证证书（CA 链 + 域名 + 有效期）                        │
  │   生成 pre-master key                                    │
  │   用服务端公钥 P 加密 pre-master 后发送                   │
  │ ───────────────────────────────────────────────────────▶ │
  │                                                          │
  │                     ④ 服务端用私钥 S 解密得到 pre-master │
  │                                                          │
  │ ⑤ 双方用 random_C + random_S + pre-master 生成会话密钥 K  │
  │   ┌──────────────────────────────────────────────────┐  │
  │   │ K = PRF(random_C, random_S, pre_master_key)      │  │
  │   └──────────────────────────────────────────────────┘  │
  │                                                          │
  │ ⑥ 加密的握手消息（Finished）互相确认                      │
  │ ───────────────────────────────────────────────────────▶ │
  │ ◀─────────────────────────────────────────────────────── │
  │                                                          │
  │ ⑦ 之后所有应用数据都用对称密钥 K 加密传输                  │
  │ ◀──────────────── 加密数据 ────────────────────────────▶ │
```

为什么要三个随机数？

- `random_C` 和 `random_S` 是明文传输的，单独用来生成密钥不安全。
- `pre-master` 用公钥加密传输，只有服务端私钥能解开。
- 三者混合后生成对称密钥，保证密钥不被中间人窃听，且每次会话都不同（前向安全）。

为什么最后用对称加密？非对称加密（RSA）计算慢，只用于握手阶段传递 pre-master；握手完成后改用对称加密（AES 等）传输数据，速度快得多。

### 10.2 抓包工具的原理

Charles 这类 HTTPS 抓包工具本质上是一次「被授权的中间人攻击」：

```
正常连接：
终端 ◀──────── 加密数据(K) ────────▶ Server

代理抓包：
┌──────┐        ┌──────────┐        ┌────────┐
│ 终端  │◀──────▶│ Charles  │◀──────▶│ Server │
└──────┘        └──────────┘        └────────┘
                  ↑ 双向解密
```

具体过程：

```
1. 终端向 Server 发 Client Hello（含 random_C）
   └─ Charles 截获，同时伪装成终端向 Server 发请求

2. Server 返回真实证书 A（公钥 P）+ random_S
   └─ Charles 截获证书 A 和 random_S，用自己的证书 A1（公钥 P1）替换后发给终端

3. 终端「验证」证书 A1
   └─ 前提是用户在设备上安装了 Charles 根证书并信任它
      否则这一步会失败，连接中断

4. 终端生成 Pre-master key，用 P1 加密发给 Charles
   └─ Charles 用自己的私钥 S1 解密，得到 Pre-master

5. Charles 用同样的 random_C + random_S + Pre-master 算出会话密钥 K
   同时用真实公钥 P 加密 Pre-master 发给 Server
   └─ Server 用私钥 S 解密后也算出同一个 K

6. 三方都持有 K：终端↔Charles 用 K 通信，Charles↔Server 也用 K 通信
   └─ Charles 作为中间人解密、查看、转发数据
```

关键前提：**设备必须信任代理的根证书**。这就是抓包前要在手机上描述文件安装证书、并在「证书信任设置」里打开全量信任的原因。App 如果做了证书固定（Certificate Pinning），即使系统信任了代理证书，App 也会校验服务端证书指纹不匹配而拒绝连接——这是防抓包的常见手段。

> 我的理解：理解抓包原理对安全测试很重要。只装证书不配 Pinning 校验的 App，等于把 HTTPS 退化成了明文；做了 Pinning 的 App，测试时需要 hook 校验函数或提供测试包。另外要意识到：HTTPS 防的是「不可信网络上的窃听」，防不了「用户主动信任了恶意根证书」的场景。

---

## 十一、架构模式与组件设计

知识库里关于组件设计的核心原则只有五条，但每一条背后都是大量踩坑经验：

```
┌──────────────────────────────────────────────────────────┐
│ 原则 1：高层依赖低层                                       │
│  业务层 → 服务层 → 基础层                                  │
│  依赖方向单向向下，禁止反向依赖                             │
├──────────────────────────────────────────────────────────┤
│ 原则 2：实现依赖接口                                       │
│  模块之间只依赖抽象协议，不依赖具体实现                     │
├──────────────────────────────────────────────────────────┤
│ 原则 3：接口层无依赖                                       │
│  定义协议的那一层不 import 任何业务模块                     │
├──────────────────────────────────────────────────────────┤
│ 原则 4：前向声明优先                                       │
│  头文件里能用 @class / @protocol 就不用 #import            │
├──────────────────────────────────────────────────────────┤
│ 原则 5：服务层去 UI                                        │
│  服务层不 import UIKit，不返回 UIView/ViewController       │
└──────────────────────────────────────────────────────────┘
```

对应的依赖结构：

```
┌──────────────────────────────────────────────┐
│ 业务层（Module A / Module B / Module C）       │
└───────────────────┬──────────────────────────┘
                    │ 依赖协议
                    ▼
┌──────────────────────────────────────────────┐
│ 接口层（Protocol 定义，无任何依赖）             │
│       ▲                                      │
│       │ 实现                                  │
┌───────┴──────────────────────────────────────┐
│ 服务层（网络/存储/定位，不依赖 UI）             │
└───────────────────┬──────────────────────────┘
                    ▼
┌──────────────────────────────────────────────┐
│ 基础层（工具类、宏、Category）                  │
└──────────────────────────────────────────────┘
```

**为什么服务层要去 UI？** 一旦服务层返回 `UIView` 或 `ViewController`，它就和展示强绑定，无法在后台任务、单元测试、其他平台复用。正确的做法是服务层返回数据模型，由业务层决定怎么展示。

**为什么前向声明优先？** `#import` 会把被引用头文件的全部内容带进来，引出传递依赖和编译时间膨胀。头文件里只需要知道「有这个类」时，`@class Foo;` 就够；只有在 .m 里真正用到成员时才 `#import "Foo.h"`。

> 我的理解：组件化最容易失败的地方不是拆模块，而是「拆完之后依赖乱成一团」。判断标准很简单：随便挑一个底层模块，看它的头文件里有没有 import 上层模块；如果有，架构就已经开始腐化了。定期用工具扫描 import 图，比写一堆架构文档有用。

---

## 十二、性能优化：包体积、启动、卡顿与耗电

### 12.1 安装包瘦身

IPA 主要由「可执行文件 + 资源」组成，两边都要优化。

**资源优化**：

1. 图片、音频、视频做无损压缩。
2. 删除未使用资源（可用 `LSUnusedResources` 这类工具扫描）。
3. 检查重复资源、无用文案、废弃的 xib/storyboard。

**可执行文件瘦身**：

| Xcode 设置 | 建议值 | 作用 |
|---|---|---|
| Strip Linked Product | YES | 去掉符号信息 |
| Make Strings Read-Only | YES | 字符串放只读段 |
| Symbols Hidden by Default | YES | 隐藏符号，减小导出表 |
| Enable C++ Exceptions | NO | 去掉 C++ 异常处理（如果不使用） |
| Enable Objective-C Exceptions | NO | 去掉 OC 异常处理 |
| Other C Flags | `-fno-exceptions` | 编译期去掉异常支持 |

还可以用静态分析工具（如 AppCode 的 Inspect Code）找未使用代码，或编写 LLVM 插件检测重复代码和未调用的方法。

```
┌──────────────────────────────────────────────┐
│ IPA 组成                                      │
│  ┌────────────────────┐  ┌────────────────┐  │
│  │ 可执行文件          │  │ 资源            │  │
│  │  · 符号表           │  │  · 图片         │  │
│  │  · 异常支持         │  │  · 音视频       │  │
│  │  · 重复/无用代码     │  │  · xib/文案     │  │
│  └────────────────────┘  └────────────────┘  │
└──────────────────────────────────────────────┘
```

> 我的理解：关异常支持是有代价的——一旦真发生异常会直接崩溃且没有堆栈信息。上线前要确认项目里确实没有依赖 `@try/@catch` 的第三方库，否则宁可多几十 KB 也别关。

### 12.2 启动优化

启动优化分两层：业务层和系统底层（dyld）。

**业务层：按阶段拆分启动项**

```
main() 之前
  └─ 系统 dyld 加载、+load、C++ 构造函数

main() → willFinishLaunch
  └─ 异常 & 性能监控（最早启动，才能捕获后续问题）

didFinishLaunch
  ├─ 首页构建前：基础信息、网络配置、定位相关、基础 SDK、自定义配置
  ├─ 首页构建中：首页请求、首页渲染
  └─ 首页构建后：业务 SDK、业务功能服务、设置监听、统计上报
```

核心原则：

1. 启动项分阶段：只保留「首页渲染前必须完成」的任务在首屏路径上。
2. 延迟执行：非必要 SDK 放到首页渲染完成后再初始化。
3. 监控最早启动：性能监控组件要在 main 之后第一时间初始化，才能覆盖后续阶段。

**代码层：dyld 做了什么**

| 阶段 | 工作内容 |
|---|---|
| 加载动态库 | 从主执行文件 header 获取依赖 dylib 列表，递归加载所有依赖 |
| Rebase | 因 ASLR（地址空间布局随机化），修正镜像内部的指针偏移 |
| Bind | 把指向外部的符号指针绑定到实际实现（查符号表） |
| Objc Setup | 注册 Objective-C 类、插入 Category 方法、保证 selector 唯一 |
| Initializers | 执行 `+load`、C++ 构造函数、非基本类型 C++ 静态全局变量创建 |

```
┌───────────────────────────────────────────────────────┐
│ 启动时间线                                             │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌─────────────────┐ │
│  │ dyld   │ │Rebase/ │ │Objc    │ │ Initializers    │ │
│  │ 加载库  │ │Bind    │ │Setup   │ │ +load/C++构造   │ │
│  └────────┘ └────────┘ └────────┘ └────────┬────────┘ │
│                                            ▼          │
│  ┌──────────────────────────────────────────────────┐ │
│  │ main() → 业务启动项 → 首屏渲染                     │ │
│  └──────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────┘
```

可优化点：减少动态库数量（合并或转成静态库）、减少 `+load` 里的逻辑、把类/方法的注册压力降下来（减少无用类和 Category）、二进制重排减少缺页中断。

### 12.3 卡顿优化：CPU 与 GPU

屏幕成像由 CPU 和 GPU 协作完成：

```
┌──────────┐   计算    ┌──────────┐   渲染    ┌──────────┐
│   CPU    │─────────▶│   GPU    │─────────▶│ 帧缓存区  │
└──────────┘          └──────────┘          └────┬─────┘
                                                 │ 读取
                                                 ▼
                                          ┌──────────────┐
                                          │ 视频控制器     │
                                          └──────┬───────┘
                                                 ▼
                                          ┌──────────────┐
                                          │    屏幕显示    │
                                          └──────────────┘

iOS 使用双缓冲机制：前帧缓存 + 后帧缓存交替工作
```

**CPU 侧的活**：对象创建与销毁、属性调整、布局计算、文本计算与排版、图片格式转换与解码、Core Graphics 绘制。

**GPU 侧的活**：纹理渲染、图层合成。

**CPU 优化清单**：

1. 用轻量级对象：不需要事件处理时用 `CALayer` 代替 `UIView`。
2. 不要频繁改 `frame` / `bounds` / `transform`，提前算好一次性设置。
3. AutoLayout 比直接设 frame 更耗 CPU，复杂列表慎用。
4. 图片 size 尽量与 `UIImageView` 的 size 一致，避免额外缩放。
5. 控制最大并发线程数。
6. 耗时操作放子线程：文本尺寸计算、图片解码与绘制。

**GPU 优化清单**：

1. 避免短时间显示大量图片，尽量合成一张显示。
2. 单张纹理不超过 4096×4096，超过会退回 CPU 处理。
3. 减少视图数量和层级。
4. 不透明的视图设置 `opaque = YES`，减少透明图层（alpha < 1）混合。
5. 尽量避免离屏渲染。

**离屏渲染为什么慢**：正常渲染是「屏幕内直接绘制并丢弃中间结果」；离屏渲染需要额外创建一块缓冲区，先渲染到缓冲区再合成到屏幕，多了一次上下文切换和内存拷贝。

```
正常渲染：
CPU → GPU → 帧缓存 → 屏幕         （一条通路）

离屏渲染：
CPU → GPU → 离屏缓冲区 → 合成 → 帧缓存 → 屏幕
              ↑ 额外的内存 + 上下文切换
```

典型触发场景：圆角 + `masksToBounds`、阴影、遮罩、组透明度、光栅化。优化手段包括：用圆角图片代替裁切、预渲染阴影、避免阴影和圆角叠加。

### 12.4 耗电优化

耗电大户有四类：**CPU 处理、网络、定位、图形**。

**CPU / GPU**：

- 少用定时器，避免频繁唤醒。
- 批量 I/O：不要频繁写小数据，尽量一次写入。
- 大量数据读写用 `dispatch_io`（基于 GCD 的异步文件 I/O，系统会自动优化磁盘访问）。
- 数据量大时用数据库（SQLite / CoreData）。

**网络**：

- 减少和压缩网络数据。
- 相同请求结果做缓存。
- 使用断点续传，避免网络不稳定时重复传输。
- 网络不可用时不要发起请求。
- 设置合理超时，允许用户取消长时间操作。
- 批量传输：视频分片下载、广告一次多下载几张、邮件一次拉多封。

**定位**：

- 只需快速定位时用 `requestLocation`，拿到后系统自动关闭定位硬件。
- 非导航应用不要实时更新位置，定位完就关。
- 降低精度要求，别默认用 `kCLLocationAccuracyBest`。
- 需要后台定位时设置 `pausesLocationUpdatesAutomatically = YES`，用户静止时系统自动暂停更新。

```
┌──────────────────────────────────────────────┐
│ 耗电优化 = 少唤醒 + 批处理 + 早释放            │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │
│  │  CPU   │ │ 网络    │ │ 定位    │ │ 图形    │ │
│  │少定时器 │ │批量+缓存│ │精度+时长│ │少离屏   │ │
│  │批量I/O  │ │断点续传 │ │及时关闭 │ │降纹理   │ │
│  └────────┘ └────────┘ └────────┘ └────────┘ │
└──────────────────────────────────────────────┘
```

> 我的理解：耗电优化和流畅度优化经常冲突——为了保证 60fps 需要更多计算和网络预取，为了省电又要少做。真实项目里应该按场景分级：前台交互时优先流畅，后台或低电量模式优先省电。不要为了省电牺牲用户能直接感知的体验。

---

## 十三、总结：把知识串成一条线

这篇文档覆盖的知识其实可以浓缩成一条主线：

```
     对象的本质
         │  OC → C/C++ → 结构体 + 函数指针
         ▼
   isa / superclass / 内存布局
         │  决定方法查找路径和生命周期
         ▼
   Runtime 三大阶段（发送 → 解析 → 转发）
         │  支撑 KVO / Category / 关联对象 / Block
         ▼
   RunLoop 事件循环
         │  决定定时器、事件、 autorelease 的时机
         ▼
   多线程与锁
         │  决定并发安全和性能上限
         ▼
   HTTPS / 架构 / 性能优化
         │  从「能跑」到「跑得稳、跑得快」
         ▼
     完整的 iOS 技术体系
```

几个贯穿全文的判断标准：

1. **看到一个语法特性，先问底层是什么结构**。`@property`、`Block`、`Category` 最终都是结构体和函数。
2. **看到一个性能问题，先问时间花在哪一层**。启动看 dyld 和业务启动项，卡顿分 CPU / GPU，耗电看唤醒次数。
3. **看到一个并发问题，先问有没有共享可变状态**。锁的选择取决于读写比例和临界区大小。
4. **看到一个设计问题，先问依赖方向对不对**。高层依赖低层、实现依赖接口、接口层无依赖。

这些知识点单独记很容易忘，串成因果链之后就能互相印证：理解了 isa 位域，才能理解 KVO 为什么能换类；理解了 RunLoop，才能理解 Timer 为什么会被滑动卡住；理解了消息转发，才能理解为什么 Hook 系统方法可以在运行时完成。技术体系的建立不是记住更多名词，而是把名词之间的关系搞清楚。
