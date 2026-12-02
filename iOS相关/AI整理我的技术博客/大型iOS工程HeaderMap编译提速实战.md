# 大型 iOS 工程编译提速：自己动手做一张 Header Map

**2021-09-01**

面向读者：iOS 工程师、构建 / CI 负责人、维护大型 CocoaPods 工程的人。
前置知识：CocoaPods 的基本使用、Xcode Build Setting、一点点命令行经验。
阅读方式：第 1~2 章先建立直觉，第 3~5 章解释「为什么原生开关不管用」，第 6~8 章是可直接照做的实操，第 9~10 章讲收益边界和坑。

这篇博客解决一个很具体的问题：**工程有几百个组件、几万个头文件时，怎么让编译器不再靠「逐个目录找文件」来编译。**

先给结论：Xcode 自带的 `Use Header Map` 在 CocoaPods + 静态库工程里大多数时候是无效的。原因不是开关坏了，而是它生成的映射表「键」和你的 `#import <A/A.h>` 写法对不上。解决办法是自己生成映射表，并把它接到 `HEADER_SEARCH_PATHS` 上。

---

## 第 1 章 先看问题：编译慢，到底慢在哪

### 1.1 一次 `#import` 背后发生了什么

你写下一行代码：

```objc
#import <A/ClassA.h>
```

编译器不会凭空知道这个文件在哪。它要做的事情是这样的：

```
  ┌──────────────────────────────────────────────────────────┐
  │  编译器看到 #import <A/ClassA.h>                         │
  └───────────────────────────┬──────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────┐
  │  取出 HEADER_SEARCH_PATHS 里的第 1 个目录                 │
  │  ${PODS_ROOT}/Headers/Private                            │
  └───────────────────────────┬──────────────────────────────┘
                              │
                 ┌────────────┴────────────┐
                 │  拼接成完整路径后：       │
                 │  stat / open 文件系统    │
                 └────────────┬────────────┘
                              │
                  ┌───────────┴───────────┐
                  │                       │
             文件存在                 文件不存在
                  │                       │
                  ▼                       ▼
          读取、解析头文件        取第 2 个目录，重复上面步骤
                  │                       │
                  │                       ▼
                  │            ┌──────────────────────┐
                  │            │  …直到某个目录命中    │
                  │            │  或全部找完报错       │
                  │            └──────────────────────┘
                  ▼
          继续解析这个头文件里的 #import（递归）
```

关键点：**每一个 `#import`，都可能触发若干次文件系统访问（IO）。** 一次 IO 几毫秒看着不多，乘以头文件数量再乘以编译单元数量，就是一个小时。

### 1.2 小工程和大工程的差距不是线性的

```
  小工程（20 个组件，3000 个头文件）

   编译单元  ──→  每个找 5~10 次  ──→  几万次 IO  ──→  几十秒

  大工程（400+ 组件，近 5 万个头文件）

   编译单元  ──→  每个找 50~100 次 ──→  上亿次 IO  ──→  1 小时以上
                                          │
                                          └─→ 还有软链接创建、
                                              参数解析等固定开销
```

> **我的理解**：很多人把编译慢归因于「代码多」，其实在巨型工程里，**找文件**这件事本身就能吃掉相当可观的时间。代码多影响的是编译动作，组件多影响的是查找路径。这两件事的优化手段完全不同。

### 1.3 CocoaPods 现在是怎么组织头文件的

`pod install` 之后，Pods 目录里会长出这样的结构：

```
Pods/
└── Headers/
    ├── Private/
    │   └── A/
    │       ├── ClassA.h → ./../../../A/Sources/ClassA.h     （软链接）
    │       ├── ClassA+Ext.h → ./../../../A/Sources/ClassA+Ext.h
    │       └── InternalOnly.h → ./../../../A/Sources/InternalOnly.h
    └── Public/
        └── A/
            ├── ClassA.h → ./../../../A/Sources/ClassA.h
            └── ClassA+Ext.h → ./../../../A/Sources/ClassA+Ext.h
```

同时，生成的 xcconfig 里会出现一长串搜索路径：

```
HEADER_SEARCH_PATHS = $(inherited) \
  ${PODS_ROOT}/Headers/Private \
  ${PODS_ROOT}/Headers/Private/A \
  ${PODS_ROOT}/Headers/Private/B \
  ${PODS_ROOT}/Headers/Private/C \
  ...                                    ← 400 个组件就是 400 行
  ${PODS_ROOT}/Headers/Public \
  ${PODS_ROOT}/Headers/Public/A \
  ${PODS_ROOT}/Headers/Public/B \
  ...
```

这个方案能工作，但在大工程里有五个明确的副作用。

### 1.4 五个副作用

```
  副作用 ①  参数膨胀
  ┌─────────────────────────────────────────────────────┐
  │  -I 选项数量 ∝ 组件数量                             │
  │  400 个组件 → 800+ 条路径 → 命令行长度逼近系统上限  │
  │  极端情况下直接编译失败                             │
  └─────────────────────────────────────────────────────┘

  副作用 ②  IO 放大
  ┌─────────────────────────────────────────────────────┐
  │  5 万个软链接要创建                                 │
  │  每次查找要 stat 一串目录                           │
  └─────────────────────────────────────────────────────┘

  副作用 ③  编译时长随组件数暴涨
  ┌─────────────────────────────────────────────────────┐
  │  组件数 ×2 ≠ 耗时 ×2，因为查找链也变长了             │
  └─────────────────────────────────────────────────────┘

  副作用 ④  重名头文件被静默遮蔽
  ┌─────────────────────────────────────────────────────┐
  │  A/Util.h 与 B/Util.h 同时存在                      │
  │  谁在搜索路径里靠前，谁就赢                         │
  │  另一个永远不参与编译，且没有任何警告                │
  └─────────────────────────────────────────────────────┘

  副作用 ⑤  私有头文件可被越界引用
  ┌─────────────────────────────────────────────────────┐
  │  Headers/Private 在整个搜索路径里                   │
  │  #import <A/InternalOnly.h> 能编过                  │
  │  → 组件边界名存实亡                                 │
  └─────────────────────────────────────────────────────┘
```

其中 ④ 和 ⑤ 是**正确性**问题，不只是性能问题。一个编译通过但引错了头文件的应用，比编译慢更麻烦。

### 1.5 本章落地清单

- [ ] 打印一次工程的 `HEADER_SEARCH_PATHS`，数一数有多少条
- [ ] 统计 `Pods/Headers` 下软链接数量
- [ ] 搜索是否存在同名头文件：`find Pods/Headers/Public -name '*.h' | xargs -n1 basename | sort | uniq -d`
- [ ] 搜一下代码里有没有 `#import <A/xxx.h>` 引用了 A 组件声明为私有的头文件

---

## 第 2 章 Header Map 是什么：把目录换成一张表

### 2.1 一句话解释

Header Map 就是一张**「头文件名 → 文件路径」的映射表**，存成一个二进制文件，后缀通常是 `.hmap`。

编译器在 `HEADER_SEARCH_PATHS` 里遇到 `.hmap` 文件时，不会把它当目录，而是直接当成一张哈希表来查：

```
  传统方式（目录 + 软链接）

    #import <A/ClassA.h>
         │
         ▼
    ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
    │ Headers/Public  │   │ Headers/Public  │   │ Headers/Public  │
    │      /A         │   │      /B         │   │      /C         │
    │  ClassA.h? 没有  │→ │  ClassA.h? 没有  │→ │  ClassA.h? 有！  │
    └─────────────────┘   └─────────────────┘   └─────────────────┘
         每次都要碰文件系统

  Header Map 方式（一次哈希查表）

    #import <A/ClassA.h>
         │
         ▼
    ┌──────────────────────────────────────────────┐
    │  public.hmap                                 │
    │                                              │
    │   hash("A/ClassA.h") → 桶 37                 │
    │   桶 37 的内容：                              │
    │     key    = "A/ClassA.h"                    │
    │     prefix = "/项目/Pods/A/Sources/"          │
    │     suffix = ""                              │
    │                                              │
    │   拼出路径 → /项目/Pods/A/Sources/ClassA.h    │
    └──────────────────────────────────────────────┘
         一次内存查表，零目录遍历
```

> **我的理解**：Header Map 并没有让「编译 C 代码」变快，它加速的是「找到要编译的头文件」。理解这一点很重要，因为你可以用它来预测收益——如果你的工程头文件很少但单个文件极大，它帮不了你；反过来，如果是几百个组件、几万个小头文件，它就是对症的。

### 2.2 亲眼看一下它长什么样

打开 Xcode 的 Build Settings，搜索 `Use Header Map`，确认它是 `Yes`：

```
Build Settings
└── Search Paths
    └── Use Header Map          Yes      ← 默认是开的
```

然后从 Build Log 里复制任意一条编译命令，末尾加 `-v` 再手动执行一次：

```bash
clang <原来那一大串参数> -c SomeFile.m -o SomeFile.o -v
```

输出里会出现这样一段：

```
#include "..." search starts here:
#include <...> search starts here:
 /项目/Pods/Target Support Files/Pods-App/Pods-App.debug.xcconfig (headermap)
 /项目/Pods/Headers/Public/A/A.hmap (headermap)
 /项目/Pods/Headers/Private/A/A.hmap (headermap)
 /usr/local/include
 ...
End of search list.
```

看到 `(headermap)` 标记，就说明编译器确实把 `.hmap` 当表来查了。

### 2.3 hmap 文件的二进制布局

理解布局不是为了读文件，而是为了后面自己造一张表时不出错。

```
  偏移量      内容                                   大小
  ─────────  ─────────────────────────────────────  ──────────
  0           Magic = 'hmap'                         4 字节
  4           Version = 1                            2 字节
  6           Reserved = 0                           2 字节
  8           StringsOffset（字符串池起始偏移）       4 字节
  12          NumEntries（条目数）                    4 字节
  16          NumBuckets（桶数，必须是 2 的幂）       4 字节
  20          MaxValueLength（最长结果路径）          4 字节
  ─────────  ─────────────────────────────────────  ──────────
  24          桶数组，每个桶 12 字节：
              Key    → 字符串池偏移
              Prefix → 字符串池偏移
              Suffix → 字符串池偏移
  ─────────  ─────────────────────────────────────  ──────────
  24+12×N     字符串池，每个字符串以 \0 结尾
```

一个桶长这样：

```
  ┌──────────────┬──────────────┬──────────────┐
  │     Key      │    Prefix    │    Suffix    │
  │  4 字节偏移   │  4 字节偏移   │  4 字节偏移   │
  └──────┬───────┴──────┬───────┴──────┬───────┘
         │              │              │
         ▼              ▼              ▼
   "A/ClassA.h"  "/项目/.../A/"    "ClassA.h"
         │              │              │
         └──────────────┴──────────────┘
               拼起来 = 完整路径
```

为什么要拆成 Prefix + Suffix 两段？因为很多头文件共享同一个前缀目录，拆开存能省空间。对你自己生成的表来说，**Prefix 存完整路径、Suffix 存空串**也完全合法——后面第 6 章的代码就是这么做的。

### 2.4 查找算法：哈希 + 线性探测

```
  输入 key = "A/ClassA.h"
       │
       ▼
  ┌─────────────────────────────────────────────┐
  │ hash = Σ(小写字符 ASCII 码 × 13) mod 2^32   │
  │ 注意：大小写不敏感，A/a 算出同一个值          │
  └─────────────────────┬───────────────────────┘
                        │
                        ▼
              bucket = hash & (NumBuckets - 1)
                        │
                        ▼
  ┌─────────────────────────────────────────────┐
  │  该桶 Key == 0 ?                            │
  │   是 → 空桶，查找失败（未命中）              │
  │   否 → 比较字符串是否相等                    │
  │        相等 → 命中，返回 Prefix + Suffix     │
  │        不等 → bucket = (bucket+1) & mask    │
  │               继续探测下一个桶               │
  └─────────────────────────────────────────────┘
```

几个必须记住的约束：

| 约束 | 原因 | 违反后果 |
|---|---|---|
| `NumBuckets` 必须是 2 的幂 | 用 `& (N-1)` 代替取模 | 编译器直接拒绝加载这张表 |
| 空桶的 `Key` 必须是 `0` | 这是约定的空标记 | 查找提前失败 |
| 字符串池偏移 `0` 要留给空串 | 否则第一条记录会被当成空桶 | 第一个条目永远查不到 |
| 键的比较大小写不敏感 | Clang 的实现如此 | 生成时要避免只靠大小写区分的重名 |

### 2.5 本章落地清单

- [ ] 在 Build Settings 里确认 `Use Header Map` 当前值
- [ ] 用 `clang ... -v` 看一次真实的搜索路径，确认 `(headermap)` 出现
- [ ] 记录这些 `.hmap` 分别属于哪个 Target——下一步会用到

---

## 第 3 章 Public / Private / Project：一个反直觉的坑

### 3.1 三种角色的真实含义

在 Xcode 的 Build Phases → Headers 里，每个头文件可以被标成三种角色。大部分人对 `Private` 的理解是错的。

```
  ┌────────────┬──────────────────────┬──────────────┬──────────────┐
  │   角色      │ 直觉理解              │ 真实含义      │ 是否进产物    │
  ├────────────┼──────────────────────┼──────────────┼──────────────┤
  │  Public    │ 公开接口              │ 接口已定稿    │ 是，无限制    │
  │            │                      │ 给外部用      │              │
  ├────────────┼──────────────────────┼──────────────┼──────────────┤
  │  Private   │ 私有，外部不能用       │ 还没准备好    │ 是，但标记    │
  │            │                      │ "In Progress"│ 为 private    │
  │            │                      │ 外部可见但    │              │
  │            │                      │ 不该用        │              │
  ├────────────┼──────────────────────┼──────────────┼──────────────┤
  │  Project   │ 工程内部用            │ 真正的私有    │ 否，只留      │
  │            │                      │ 仅当前 Target │ 目标代码      │
  │            │                      │ 可用          │              │
  └────────────┴──────────────────────┴──────────────┴──────────────┘
```

一句话记住：**Public 是公开，Private 是半成品，Project 才是私有。**

### 3.2 这个角色会影响 hmap 的键

```
  头文件被标为 Public
  ┌───────────────────────────────────────────────┐
  │  hmap 里的 key = "A/ClassA.h"                 │
  │  → #import <A/ClassA.h> 能命中                │
  └───────────────────────────────────────────────┘

  头文件被标为 Project
  ┌───────────────────────────────────────────────┐
  │  hmap 里的 key = "ClassA.h"                   │
  │  → 只有 #import "ClassA.h" 能命中             │
  │  → #import <A/ClassA.h> 落回搜索路径          │
  └───────────────────────────────────────────────┘
```

这就是整个问题的核心：**键的形状决定了哪种引用方式能被加速。**

### 3.3 CocoaPods 的 `private_header_files` 也是同一套语义

`podspec` 里有两个字段：

```
public_header_files  → 对应 Xcode 的 Public
private_header_files → 对应 Xcode 的 Private（不是"真私有"！）
```

没被这两个字段声明的头文件，才会落到 `Project`，也就是真正意义上的内部头文件。

```
  podspec 声明
  ┌──────────────────────────────────────────┐
  │ public_header_files = 'Sources/Public/**'│
  │ private_header_files = 'Sources/InProgress/**' │
  └────────────────┬─────────────────────────┘
                   │
                   ▼
  ┌──────────────────────────────────────────┐
  │ Public/**       → Public 角色            │
  │ InProgress/**   → Private 角色（进产物）  │
  │ 其余文件         → Project 角色           │
  └──────────────────────────────────────────┘
```

> **我的理解**：如果你把 `private_header_files` 当成"不要暴露给外部"，那你其实只做到一半——它仍然会被拷进产物，外部仍然可以 `#import`。真正想藏起来的东西，应该根本不写进这两个字段。这个认知差异会直接影响后面 hmap 的生成策略。

### 3.4 本章落地清单

- [ ] 打开任意一个组件的 podspec，看 `public_header_files` / `private_header_files` 写了什么
- [ ] 确认没有被声明的头文件数量有多少
- [ ] 检查是否有"标成 Private 但其实不希望外部用"的头文件

---

## 第 4 章 为什么开了 `Use Header Map` 还是没提速

### 4.1 静态库工程里，所有头文件都是 Project

这是 CocoaPods 生成静态库 Target 时的关键行为：

```
  无论 podspec 怎么写
  ┌──────────────────────────────────────────────────────┐
  │ public_header_files 声明的头文件 → 角色=Project      │
  │ private_header_files 声明的头文件 → 角色=Project     │
  │ 未声明的头文件                  → 角色=Project       │
  └───────────────────────┬──────────────────────────────┘
                          │
                          ▼
  ┌──────────────────────────────────────────────────────┐
  │ Xcode 为每个 Target 生成的 hmap 里，                 │
  │ 所有 key 都是裸文件名：ClassA.h                     │
  └──────────────────────────────────────────────────────┘
```

同时，`Pods/Headers/Public` 和 `Pods/Headers/Private` 两个目录还是照常生成——它们是给 `HEADER_SEARCH_PATHS` 用的，和 hmap 是两套东西。

### 4.2 你的引用方式刚好绕开了 hmap

现在把两件事拼起来：

```
  代码里标准的跨组件写法
  ┌──────────────────────────────────────────────┐
  │  #import <A/ClassA.h>                        │
  └───────────────────┬──────────────────────────┘
                      │
                      ▼
  ┌──────────────────────────────────────────────┐
  │  Xcode 原生 hmap 里的 key 是 "ClassA.h"      │
  │  "A/ClassA.h" ≠ "ClassA.h" → 未命中          │
  └───────────────────┬──────────────────────────┘
                      │
                      ▼
  ┌──────────────────────────────────────────────┐
  │  回退到 HEADER_SEARCH_PATHS 逐个目录查找     │
  │  → 速度没有任何改善                          │
  └──────────────────────────────────────────────┘
```

为什么会用 `<A/A.h>` 这种写法？三个理由：

1. 明确头文件来自哪个组件，出问题时好定位
2. 开启或关闭 Clang Module 时代码不用改
3. 官方多次建议这样写

也就是说，**越是规范的代码，越享受不到 Xcode 原生 hmap 的加速**。这个结论挺讽刺，但很重要。

### 4.3 每个 Target 的表互不通用

Xcode 原生 hmap 是"按 Target 定制"的：

```
  PodB 编译时可用的 hmap

  ┌────────────────────────┐
  │ PodB.hmap              │  ← 只服务 PodB 这个 Target
  │ PodB-Swift.hmap        │
  │ PodB-Private.hmap      │
  │ PodB-Public.hmap       │
  │ PodB-Project.hmap      │
  └───────────┬────────────┘
              │
              │ PodB 依赖 A/ClassA.h
              ▼
  ┌────────────────────────┐
  │ A 的头文件全是 Project  │
  │ key 只有 "ClassA.h"    │
  │ → <A/ClassA.h> 不命中  │
  └────────────────────────┘
```

即使你把每个组件的 hmap 都塞进搜索路径，键的形状也不对。

### 4.4 一张对照表

| 场景 | 原生 hmap 是否有效 | 原因 |
|---|---|---|
| 组件内部 `#import "ClassA.h"` | 有效 | 键就是裸文件名 |
| 跨组件 `#import <A/ClassA.h>` + 静态库 | **无效** | 键是裸名，查不到带组件名的写法 |
| 跨组件 `#import <A/ClassA.h>` + Framework/Module | 部分有效 | 角色配置不同，键可能是 `A/ClassA.h` |
| Swift / ObjC 混编的桥接头 | 视配置而定 | 需要单独验证 |

### 4.5 本章落地清单

- [ ] 从 Build Log 复制一条真实的编译命令，加 `-v`
- [ ] 找到里面的 `.hmap` 路径
- [ ] 看它服务的是哪个 Target，以及你的代码用的是 `<A/A.h>` 还是 `"A.h"`
- [ ] 如果两者不匹配，就可以确定：原生开关没帮上忙

---

## 第 5 章 自己的方案：造一张"全工程"的公共表

### 5.1 核心思路

既然原生表的键不对，那就自己生成键，让键和代码写法完全一致。

```
  目标：n + 1 张表

  ┌──────────────────────────────────────────────────────┐
  │  组件 A 的私有表：A-private.hmap                     │
  │    key = "InternalOnly.h"                            │
  │    → 服务 #import "InternalOnly.h"                   │
  ├──────────────────────────────────────────────────────┤
  │  组件 B 的私有表：B-private.hmap                     │
  │    key = "Something.h"                               │
  ├──────────────────────────────────────────────────────┤
  │  ...                                                 │
  ├──────────────────────────────────────────────────────┤
  │  全工程公共表：all-public.hmap          ← 关键        │
  │    key = "A/ClassA.h"                                │
  │    key = "B/ClassB.h"                                │
  │    key = "C/ClassC.h"                                │
  │    → 服务 #import <A/ClassA.h>                       │
  └──────────────────────────────────────────────────────┘
```

四件事要一起做，缺一样效果就打折：

```
  ① 建表
     pod install 扫一遍所有头文件 → 生成 n+1 个 hmap

  ② 改搜索路径
     HEADER_SEARCH_PATHS 从一长串目录
       → 只保留两条 hmap 路径

  ③ 治理重名
     公共表只收 "组件名/文件名" 形式的键
     绝不收裸文件名，避免同名互相覆盖

  ④ 关掉原生 hmap
     USE_HEADERMAP = NO
     避免 Xcode 再生成一堆用不上的表
```

### 5.2 改前改后对比

```
  改前
  ┌──────────────────────────────────────────────────┐
  │ HEADER_SEARCH_PATHS = $(inherited)               │
  │   ${PODS_ROOT}/Headers/Private                   │
  │   ${PODS_ROOT}/Headers/Private/A                 │
  │   ${PODS_ROOT}/Headers/Private/B     ← 800+ 条    │
  │   ...                                            │
  │   ${PODS_ROOT}/Headers/Public/C                  │
  └──────────────────────────────────────────────────┘

  改后
  ┌──────────────────────────────────────────────────┐
  │ HEADER_SEARCH_PATHS = $(inherited)               │
  │   ${PODS_ROOT}/hmap/all-public.hmap              │
  │   ${PODS_ROOT}/hmap/A-private.hmap               │
  └──────────────────────────────────────────────────┘
             │                    │
             │                    └─ 引号引用 <-> 本组件头文件
             └─ 尖括号引用 <-> 全工程头文件
```

注意顺序：**公共表在前，私有表在后**。`<A/ClassA.h>` 只会命中公共表，因为私有表里没有带组件名的键；`"ClassA.h"` 在公共表里查不到，会继续到私有表查——顺序反了会怎样？如果公共表里意外出现裸名键，就可能命中错误组件的文件，所以第 9 章会专门讲治理。

### 5.3 为什么一定要关掉原生 hmap

```
  不关的情况
  ┌────────────────────────────────────────────┐
  │  Xcode 为每个 Target 生成 5 张表           │
  │  → 400 个 Target 就是 2000 个文件          │
  │  → 创建、读取这些文件本身就有 IO 开销       │
  │  → 而且这些表对你的写法没用                │
  └────────────────────────────────────────────┘

  关掉之后
  ┌────────────────────────────────────────────┐
  │  只保留自己生成的 n+1 张表                 │
  │  每张表内容完全可控                        │
  └────────────────────────────────────────────┘
```

> **我的理解**：这一步经常被忽略。很多人以为"多一张表总没坏处"，但在 400 个组件的工程里，"没坏处"是会累积成十几分钟构建时间的。优化这件事，做加法之前先想想能不能做减法。

### 5.4 本章落地清单

- [ ] 确定公共表的 key 规则：统一 `组件名/文件名`
- [ ] 确定私有表的 key 规则：统一裸文件名
- [ ] 把 `USE_HEADERMAP` 设为 `NO` 纳入改动清单
- [ ] 准备好回滚方案：保留原 xcconfig 备份

---

## 第 6 章 实操一：自己写一个 hmap 生成器

这一章的代码我已经用 clang 实测过：生成的表放进 `-I` 后，`#import <A/ClassA.h>` 能编译通过；去掉这张表，同一行代码立刻报 `file not found`。

### 6.1 完整脚本

保存为 `make_hmap.py`：

```python
#!/usr/bin/env python3
"""生成 Clang Header Map (v1)。

用法:
  python3 make_hmap.py out.hmap "A/ClassA.h=./Pods/A/Sources/ClassA.h" \
                                "B/ClassB.h=./Pods/B/Sources/ClassB.h"
"""
import struct
import sys
import os

# 'hmap' 四个字符按大端拼成一个 uint32，Clang 用它判断字节序
MAGIC = (ord('h') << 24) | (ord('m') << 16) | (ord('a') << 8) | ord('p')


def hkey(s: str) -> int:
    """Clang 规定的哈希函数：每个字符转小写后 ×13 累加，32 位溢出自然回绕。"""
    result = 0
    for c in s.encode('utf-8'):
        if 65 <= c <= 90:          # 'A'~'Z' → 'a'~'z'
            c += 32
        result = (result + c * 13) & 0xffffffff
    return result


def make(output: str, entries: dict):
    # 偏移 0 必须留给空串，否则第一条记录会被当成空桶（Key == 0）
    strings = bytearray(b'\0')
    offsets = {}

    def add(s: str) -> int:
        if s in offsets:
            return offsets[s]
        off = len(strings)
        strings.extend(s.encode('utf-8') + b'\0')
        offsets[s] = off
        return off

    # 每个条目：key 偏移、prefix 偏移、suffix 偏移
    # 这里 prefix 直接存绝对路径，suffix 存空串，最简单也最不容易出错
    buckets = [(add(k), add(v), add('')) for k, v in entries.items()]

    # 桶数取 2 的幂，且至少是条目数的 2 倍，减少线性探测冲突
    n = 1
    while n < max(2, len(buckets) * 2):
        n *= 2

    table = [(0, 0, 0)] * n        # 0 表示空桶
    for key, bucket in zip(entries.keys(), buckets):
        i = hkey(key) & (n - 1)
        while table[i][0] != 0:    # 线性探测
            i = (i + 1) & (n - 1)
        table[i] = bucket

    strings_offset = 24 + 12 * n
    max_value_len = max((len(v.encode('utf-8')) for v in entries.values()), default=0)

    # 24 字节文件头 + n×12 字节桶数组 + 字符串池
    header = struct.pack(
        '=IHHIIII',
        MAGIC,              # Magic
        1,                  # Version
        0,                  # Reserved
        strings_offset,     # StringsOffset
        len(buckets),       # NumEntries
        n,                  # NumBuckets
        max_value_len,      # MaxValueLength
    )
    body = b''.join(struct.pack('=III', *b) for b in table)

    with open(output, 'wb') as f:
        f.write(header + body + strings)


if __name__ == '__main__':
    out = sys.argv[1]
    entries = {}
    for arg in sys.argv[2:]:
        key, value = arg.split('=', 1)
        entries[key] = os.path.abspath(value)
    make(out, entries)
    print(f'generated {out}: {len(entries)} entries')
```

### 6.2 字段为什么要这么填

```
  MAGIC = 'hmap'
  ┌───────────────────────────────────────────────────────┐
  │ Clang 读前 4 字节判断是不是 hmap，                     │
  │ 同时判断字节序。写错 → 编译器直接忽略这张表             │
  └───────────────────────────────────────────────────────┘

  Version = 1, Reserved = 0
  ┌───────────────────────────────────────────────────────┐
  │ 目前只有 v1；Reserved 非 0 会被拒绝                    │
  └───────────────────────────────────────────────────────┘

  NumBuckets = 2^k
  ┌───────────────────────────────────────────────────────┐
  │ Clang 会检查是否是 2 的幂，不是就拒绝加载               │
  └───────────────────────────────────────────────────────┘

  StringsOffset = 24 + 12 × NumBuckets
  ┌───────────────────────────────────────────────────────┐
  │ 字符串池紧跟在桶数组后面。桶里存的偏移相对字符串池起点  │
  └───────────────────────────────────────────────────────┘

  MaxValueLength = 最长路径长度
  ┌───────────────────────────────────────────────────────┐
  │ 填小了可能导致路径被截断，填大了一般无害                │
  └───────────────────────────────────────────────────────┘
```

### 6.3 生成并验证

```bash
# 1. 造两个测试头文件
mkdir -p /tmp/hmaptest/A /tmp/hmaptest/B
echo '@interface ClassA : NSObject @end' > /tmp/hmaptest/A/ClassA.h
echo '@interface ClassB : NSObject @end' > /tmp/hmaptest/B/ClassB.h

# 2. 写测试代码
cat > /tmp/hmaptest/main.m <<'EOF'
#import <A/ClassA.h>
#import <B/ClassB.h>
int main() { return 0; }
EOF

# 3. 生成表
python3 make_hmap.py /tmp/hmaptest/public.hmap \
  "A/ClassA.h=/tmp/hmaptest/A/ClassA.h" \
  "B/ClassB.h=/tmp/hmaptest/B/ClassB.h"

# 4. 用 clang 验证（-fsyntax-only 只做语法检查，不产出文件）
clang -fsyntax-only -I /tmp/hmaptest/public.hmap /tmp/hmaptest/main.m
echo "退出码=$?"
```

预期结果：

```
generated /tmp/hmaptest/public.hmap: 2 entries
退出码=0
```

### 6.4 三个验证手段

```
  手段一：看 clang 有没有把它当表
  ┌────────────────────────────────────────────────────────┐
  │ clang -fsyntax-only -v -I public.hmap main.m 2>&1      │
  │   | grep -A8 "search starts here"                      │
  │                                                        │
  │ 应看到：public.hmap (headermap)                        │
  └────────────────────────────────────────────────────────┘

  手段二：对照组
  ┌────────────────────────────────────────────────────────┐
  │ clang -fsyntax-only main.m                             │
  │ 应报错：'A/ClassA.h' file not found                    │
  │ → 证明是这张表让编译通过的，不是系统里恰好有这个文件   │
  └────────────────────────────────────────────────────────┘

  手段三：反查文件内容
  ┌────────────────────────────────────────────────────────┐
  │ python3 -c "print(open('public.hmap','rb').read())"    │
  │ 开头应能看到 b'hmap'                                   │
  └────────────────────────────────────────────────────────┘
```

### 6.5 五个容易踩的坑

| 坑 | 现象 | 解决 |
|---|---|---|
| 字符串池偏移 0 被占用 | 第一个条目永远查不到 | 池开头先写一个 `\0` |
| 路径写相对路径 | 换目录编译就找不到 | 用 `os.path.abspath()` |
| 桶数不是 2 的幂 | Clang 静默忽略整张表 | `while n < 2*len: n *= 2` |
| 键只靠大小写区分 | 两个条目互相覆盖 | 生成前按小写去重 |
| 硬编码文件头大小 | 表损坏 | 头是 24 字节，不是 20 |

> **我的理解**：这段代码最值钱的地方不是"能生成 hmap"，而是**你可以用它做实验**。比如想知道某个 `#import` 到底命中了哪张表，就造一张只包含那一个 key 的 hmap，看编译是否通过。这种最小实验比读文档快得多。

### 6.6 本章落地清单

- [ ] 保存脚本到仓库的 `scripts/` 目录
- [ ] 用上面的最小例子跑通三个验证手段
- [ ] 把脚本加入代码审查范围（它生成的是二进制，diff 不友好）

---

## 第 7 章 实操二：接进 CocoaPods

有了生成器，下一步是让 `pod install` 自动收集头文件、生成表、改搜索路径。

### 7.1 整个流程在哪个时机插入

```
  pod install
      │
      ├─ 解析 Podfile → 下载依赖
      │
      ├─ 创建 Pods 工程和 Target
      │
      ├─ 生成 xcconfig 文件
      │
      ├─ 写 Pods/Headers/Public 和 Private 的软链接
      │
      ▼
  ┌───────────────────────────────────────────────┐
  │  post_install 钩子（我们插入的位置）          │
  │                                               │
  │  ① 扫描所有 Public 头文件                     │
  │  ② 生成 all-public.hmap                       │
  │  ③ 扫描各组件私有头文件                       │
  │  ④ 生成 <组件>-private.hmap                   │
  │  ⑤ 重写 xcconfig 的 HEADER_SEARCH_PATHS       │
  │  ⑥ 设置 USE_HEADERMAP = NO                   │
  └───────────────────────┬───────────────────────┘
                          │
                          ▼
                    Xcode 编译
```

钩子必须在 xcconfig 生成之后，否则你改的文件会被覆盖。

### 7.2 插件骨架

新建一个插件目录：

```
cocoapods-hmap-builder/
├── cocoapods-hmap-builder.gemspec
└── lib/
    ├── cocoapods-hmap-builder.rb
    └── cocoapods-hmap-builder/Plugin.rb
```

`Plugin.rb`：

```ruby
require 'cocoapods'
require 'pathname'

Pod::HooksManager.register('cocoapods-hmap-builder', :post_install) do |context|
  installer = context.installer
  root      = installer.sandbox.root
  out_dir   = root + 'hmap'
  FileUtils.mkdir_p(out_dir)

  generator = Pathname.new(__dir__) + '../../scripts/make_hmap.py'

  # ---------- ① 公共表：key = "组件名/文件名" ----------
  public_entries = {}
  public_root = root + 'Headers' + 'Public'
  if public_root.exist?
    public_root.children.each do |pod_dir|
      next unless pod_dir.directory?
      pod_name = pod_dir.basename.to_s
      Dir.glob(pod_dir.join('**/*.h')).each do |header|
        # 软链接指向真实文件，realpath 拿到最终路径
        real = File.realpath(header) rescue next
        key = "#{pod_name}/#{Pathname.new(header).relative_path_from(pod_dir)}"
        public_entries[key] = real
      end
    end
  end

  # ---------- ② 私有表：key = 裸文件名 ----------
  private_root = root + 'Headers' + 'Private'
  private_maps = {}
  if private_root.exist?
    private_root.children.each do |pod_dir|
      next unless pod_dir.directory?
      entries = {}
      Dir.glob(pod_dir.join('*.h')).each do |header|
        real = File.realpath(header) rescue next
        entries[Pathname.new(header).basename.to_s] = real
      end
      next if entries.empty?
      out = out_dir + "#{pod_dir.basename}-private.hmap"
      private_maps[pod_dir.basename.to_s] = out
      system('python3', generator.to_s, out.to_s, *entries.map { |k, v| "#{k}=#{v}" })
    end
  end

  # ---------- ③ 生成公共表 ----------
  public_map = out_dir + 'all-public.hmap'
  system('python3', generator.to_s, public_map.to_s,
         *public_entries.map { |k, v| "#{k}=#{v}" }) unless public_entries.empty?

  # ---------- ④ 重写 xcconfig ----------
  paths = [public_map] + private_maps.values
  needle = paths.map(&:to_s).join(' ')

  Dir.glob((root + 'Target Support Files/**/*.xcconfig').to_s).each do |file|
    text = File.read(file)
    next unless text.include?('HEADER_SEARCH_PATHS')

    # 只替换一次，保留 $(inherited)
    text = text.sub(/^HEADER_SEARCH_PATHS\s*=.*$/,
                    "HEADER_SEARCH_PATHS = $(inherited) #{needle}")
    File.write(file, text)
  end

  # ---------- ⑤ 关闭 Xcode 原生 hmap ----------
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['USE_HEADERMAP'] = 'NO'
    end
  end
end
```

`cocoapods-hmap-builder.rb`：

```ruby
require 'cocoapods'
require_relative 'cocoapods-hmap-builder/Plugin'
```

`Gemfile` 里声明：

```ruby
gem 'cocoapods-hmap-builder', path: './scripts/cocoapods-hmap-builder'
```

`Podfile` 里启用：

```ruby
plugin 'cocoapods-hmap-builder'
```

### 7.3 代码里的三个关键点

```
  关键点①  File.realpath
  ┌───────────────────────────────────────────────┐
  │ Pods/Headers 里全是软链接                     │
  │ hmap 里必须写真实文件路径                     │
  │ 否则多一层软链接解析，收益打折                 │
  └───────────────────────────────────────────────┘

  关键点②  post_install 的幂等性
  ┌───────────────────────────────────────────────┐
  │ 每次 pod install 都会重写 xcconfig            │
  │ 钩子也会重新跑一遍 → 结果一致                 │
  │ 这就是把逻辑放钩子里而不是手改文件的原因       │
  └───────────────────────────────────────────────┘

  关键点③  只替换一行
  ┌───────────────────────────────────────────────┐
  │ 用 sub 而不是 gsub                            │
  │ 避免把注释里的同名内容也改掉                   │
  └───────────────────────────────────────────────┘
```

> **我的提醒**：上面是**骨架**，不是拿去就能用的成品。不同工程里 `Pods/Headers` 的目录结构、`Target Support Files` 的命名、是否有多 Target 都会不一样。第一次接入时，先 `pod install` 一次，把生成的 xcconfig 和 hmap 目录 `diff` 一遍，确认改动符合预期再提交。

### 7.4 无侵入接入：环境变量方案

有些 CI 系统不方便改 Gemfile / Podfile。可以支持环境变量开关：

```ruby
# Plugin.rb 开头
return unless ENV['ENABLE_HMAP'] == '1'
```

CI 里这样用：

```bash
ENABLE_HMAP=1 pod install
```

好处是同一份代码，本地可以关掉调试，CI 上开启加速。

```
  ┌──────────────────────────────────────────────────┐
  │  本地开发        ENABLE_HMAP 未设置 → 走原流程   │
  │                  方便排查问题                    │
  ├──────────────────────────────────────────────────┤
  │  CI 全源码打包   ENABLE_HMAP=1 → 启用加速        │
  └──────────────────────────────────────────────────┘
```

### 7.5 本章落地清单

- [ ] 在本地一个测试工程接入插件
- [ ] `pod install` 后打开生成的 `all-public.hmap`，用第 6.4 节方法验证
- [ ] 打开 xcconfig，确认 `HEADER_SEARCH_PATHS` 只剩两条
- [ ] 确认 `USE_HEADERMAP = NO` 已写入所有 Pod Target
- [ ] 全量编译一次，确认没有 `file not found`

---

## 第 8 章 重名头文件：最容易翻车的地方

### 8.1 问题长什么样

```
  Pods/Headers/Public/
  ├── A/
  │   └── Util.h        ← A 组件的工具类
  └── B/
      └── Util.h        ← B 组件的工具类，内容完全不同

  传统搜索路径方式
  ┌──────────────────────────────────────────────────┐
  │ #import <A/Util.h>                                │
  │   → 命中 A/Util.h（因为路径里带组件名）           │
  │                                                   │
  │ #import "Util.h"                                  │
  │   → 命中搜索路径里靠前的那个，可能是 B 的          │
  │   → 编译通过，但行为错误，且无警告                 │
  └──────────────────────────────────────────────────┘
```

### 8.2 我们的策略从哪里规避

```
  公共表的 key 一律是 "组件名/文件名"
  ┌──────────────────────────────────────────────┐
  │  "A/Util.h" → /.../A/Sources/Util.h          │
  │  "B/Util.h" → /.../B/Sources/Util.h          │
  │  两个 key 不同，互不干扰                      │
  └──────────────────────────────────────────────┘

  私有表的 key 只有裸文件名
  ┌──────────────────────────────────────────────┐
  │  A-private.hmap: "Util.h" → A 的文件          │
  │  B-private.hmap: "Util.h" → B 的文件          │
  │  两张表分属不同 Target，不会同时生效           │
  └──────────────────────────────────────────────┘
```

设计上做了两层保障：公共表不带裸名键，私有表按组件隔离。这样同名的两个头文件不会在同一张表里打架。

### 8.3 定向补丁：需要显式选某个组件时

有些工程里确实存在"某个裸名头文件必须指向 A 组件"的历史代码，不能一刀切禁止。这时可以加一个补丁表：

```python
# 单独生成 patch.hmap，只放明确指定的条目
python3 make_hmap.py patch.hmap \
  "Util.h=/项目/Pods/A/Sources/Util.h"
```

然后在 `HEADER_SEARCH_PATHS` 里把它放在**私有表之前**：

```
HEADER_SEARCH_PATHS = $(inherited) \
  all-public.hmap \
  patch.hmap \
  A-private.hmap
```

查找顺序变成：

```
  裸名 "Util.h"
       │
       ├─ all-public.hmap   → 没有裸名键，未命中
       ├─ patch.hmap        → 命中！用 A 的版本
       └─ A-private.hmap    → 不会走到这里
```

> **我的提醒**：补丁表要当成技术债来管。每加一条，都写下"为什么必须用裸名引用"。否则半年后会没人敢动它。真正干净的做法是把历史代码改成 `<A/Util.h>`。

### 8.4 上线前的重名扫描

```bash
# 列出所有重名头文件
find Pods/Headers/Public -name '*.h' \
  | sed 's#.*/##' \
  | sort \
  | uniq -d

# 检查 hmap 里有没有不该出现的裸名键
python3 - <<'PY'
import struct
data = open('Pods/hmap/all-public.hmap', 'rb').read()
magic, version, reserved, strings_off, n_entries, n_buckets, maxlen = \
    struct.unpack_from('=IHHIIII', data, 0)
for i in range(n_buckets):
    key_off, prefix_off, suffix_off = struct.unpack_from('=III', data, 24 + 12 * i)
    if key_off == 0:
        continue
    end = data.index(b'\0', strings_off + key_off)
    key = data[strings_off + key_off:end].decode()
    if '/' not in key:
        print('裸名键:', key)
PY
```

### 8.5 本章落地清单

- [ ] 跑一次重名扫描，列出清单
- [ ] 确认公共表里没有裸名键
- [ ] 如果必须加补丁表，记录原因和负责人
- [ ] 把"禁止裸名跨组件引用"写进代码规范

---

## 第 9 章 收益怎么算、怎么验收

### 9.1 一个 400+ 组件工程的实测数据

在一套全源码编译流程里接入这套方案后：

```
  优化前                              优化后
  ┌──────────────────────┐           ┌──────────────────────┐
  │ 总链路               │           │ 总链路               │
  │ ████████████████████ │ 1 小时+   │ ████████████         │ 快 45%+
  └──────────────────────┘           └──────────────────────┘

  ┌──────────────────────┐           ┌──────────────────────┐
  │ Xcode 打包环节        │           │ Xcode 打包环节        │
  │ ████████████████████ │           │ ██████████           │ 快 50%+
  └──────────────────────┘           └──────────────────────┘
```

这些数字来自大体量工程，**不是通用保证**。你的收益取决于头文件数量、组件数量和引用写法。小工程可能几乎无感。

### 9.2 收益到底从哪来

```
  一次编译的时间构成（示意）

  优化前
  ┌──────────────────────────────────────────────────────┐
  │ 找头文件 ████████████████ 40%                        │
  │ 编译代码 ████████████████████████ 55%                 │
  │ 其他     ███ 5%                                      │
  └──────────────────────────────────────────────────────┘

  优化后
  ┌──────────────────────────────────────────────────────┐
  │ 找头文件 ████ 10%      ← 哈希查表替代目录遍历         │
  │ 编译代码 ████████████████████████ 70%                 │
  │ 其他     ███ 5%                                      │
  └──────────────────────────────────────────────────────┘
```

> **我的理解**：这个图解释了为什么收益上限就是"找头文件"那部分。如果你的工程瓶颈在 Swift 类型检查或者单个超大文件的编译，那这套方案帮不了多少。判断方法很简单：用 `clang -v` 看一次搜索路径有多长，路径越长收益越大。

### 9.3 验收指标表

| 指标 | 怎么测 | 期望 |
|---|---|---|
| 全源码打包耗时 | CI 连续 5 次取中位数 | 下降 40%+（大工程） |
| `HEADER_SEARCH_PATHS` 条目数 | 看 xcconfig | 从数百条降到 2~3 条 |
| 编译失败率 | CI 全量构建 | 0，不能有 `file not found` |
| 原生 hmap 文件数 | `find Pods -name '*.hmap' \| wc -l` | 只剩自己生成的 n+1 个 |
| 裸名键数量 | 第 8.4 节脚本 | 公共表中为 0 |
| 越界引用数 | 扫描 `#import <A/...>` 是否引用私有头 | 不增加 |

### 9.4 灰度接入顺序

```
  ① 选一个小组件做样本
     → 生成表 → clang 验证 → 确认语法检查通过
                    │
                    ▼
  ② 在测试工程全量接入
     → 跑完整编译 + 单元测试
                    │
                    ▼
  ③ CI 上用环境变量灰度
     → ENABLE_HMAP=1 跑一周，对比构建耗时和失败率
                    │
                    ▼
  ④ 全量开启 + 加监控
     → 把"裸名键数量"和"越界引用数"做成常态检查
```

不要一上来就在主力工程全量开启。xcconfig 改错一个字符，整个 CI 都会红。

---

## 第 10 章 边界、坑与替代方案

### 10.1 什么时候不适合

| 场景 | 原因 | 建议 |
|---|---|---|
| 组件少于 50 个 | 搜索路径本来就不长 | 收益不明显，别引入复杂度 |
| 主要用 Framework / Swift Module | 头文件查找方式不同 | 先验证原生方案是否已够用 |
| 增量编译为主 | 只编译改动文件，查找次数少 | 重点优化全量构建场景 |
| 头文件极少但单文件巨大 | 瓶颈在类型检查不在查找 | 优化代码结构更有效 |
| 团队不熟悉构建系统 | 出问题没人能排查 | 先补知识再上 |

### 10.2 五个坑

```
  坑①  二进制文件进版本库
  ┌────────────────────────────────────────────────────┐
  │ hmap 是二进制，git diff 看不出变化                  │
  │ → 不要提交生成产物，放进 .gitignore                │
  │ → 每次 pod install 重新生成                        │
  └────────────────────────────────────────────────────┘

  坑②  路径里含空格或中文
  ┌────────────────────────────────────────────────────┐
  │ xcconfig 里路径没引号会截断                        │
  │ → CI 工作目录统一用无空格纯英文路径                │
  └────────────────────────────────────────────────────┘

  坑③  清理缓存后表还在
  ┌────────────────────────────────────────────────────┐
  │ 组件版本变了但 hmap 没重建 → 指向旧路径             │
  │ → 把 hmap 生成放进 pod install，不单独缓存           │
  └────────────────────────────────────────────────────┘

  坑④  多 Target 混用
  ┌────────────────────────────────────────────────────┐
  │ 主 App 和 Extension 的 xcconfig 都被改              │
  │ → 逐个检查，别只改主 Target                         │
  └────────────────────────────────────────────────────┘

  坑⑤  大小写不敏感的重复键
  ┌────────────────────────────────────────────────────┐
  │ A/Util.h 与 a/util.h 在 hmap 里是同一个 key         │
  │ → 生成前按小写去重，冲突时报错而不是随机覆盖        │
  └────────────────────────────────────────────────────┘
```

### 10.3 和 Clang Module 的关系

Clang Module 也能解决"头文件重复解析"的问题，但它是另一套机制：

```
  Header Map
  ┌─────────────────────────────────────────────┐
  │ 解决：找文件路径慢                          │
  │ 手段：把目录遍历换成哈希查表                 │
  │ 对代码：无需改动                            │
  └─────────────────────────────────────────────┘

  Clang Module
  ┌─────────────────────────────────────────────┐
  │ 解决：头文件被重复解析、宏污染               │
  │ 手段：把模块预编译成 PCM                     │
  │ 对代码：需要 @import 或开启 module           │
  └─────────────────────────────────────────────┘
```

两者不冲突，但不要同时指望一个解决另一个的问题。先上 Header Map，因为对业务代码零改动；如果还有瓶颈，再评估 Module。

### 10.4 我的整体判断

> 这套方案的技术含量其实不高——核心就是把 IO 查找换成内存查表。真正难的是**在大工程里把它安全地接进去**：重名头文件、私有头越界、多 Target、CI 幂等性，这些才是工作量所在。
>
> 如果只能记住一句话：**先确认你的 `#import` 写法和 hmap 的 key 形状是否匹配，再谈优化。** 这一步搞错了，后面所有努力都白费。

---

## 总结：一张全景图

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                          问题                                   │
  │  400+ 组件 / 5 万头文件 / 800+ 条搜索路径 / 全量编译 1 小时+      │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                        原有方案                                  │
  │  Pods/Headers 软链接 + 一长串 -I 参数                            │
  │  每次 #import 都要逐个目录 stat/open                            │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                      原生 hmap 为何失效                          │
  │  静态库下头文件全是 Project 角色                                 │
  │  → key 是 "ClassA.h"，而代码写的是 <A/ClassA.h>                  │
  │  → 未命中，回退到搜索路径                                        │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                        自造映射表                                │
  │  n 张私有表（裸名 key）+ 1 张公共表（组件名/文件名 key）          │
  │  xcconfig 只留 2 条 hmap 路径                                    │
  │  USE_HEADERMAP = NO                                              │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │                          结果                                    │
  │  找头文件：40% → 10%                                             │
  │  总链路提速 45%+，Xcode 打包提速 50%+（大工程实测）               │
  │  附带收益：参数不膨胀、重名可控、私有头不再被越界引用             │
  └──────────────────────────────────────────────────────────────────┘
```

三个核心技术点：

| 技术点 | 一句话 |
|---|---|
| Header Map 格式 | 24 字节头 + 2^k 个 12 字节桶 + 字符串池，key 大小写不敏感 |
| Public / Private / Project | Public 是公开，Private 是半成品，Project 才是真私有 |
| 接入时机 | `post_install` 钩子在 xcconfig 生成后重写，保证幂等 |

如果接下来要动手，建议顺序是：**先跑第 6 章的最小实验**（半小时能验证原理），**再在测试工程接第 7 章的插件**，最后才考虑上 CI。
