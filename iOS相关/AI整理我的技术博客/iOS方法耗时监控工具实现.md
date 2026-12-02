# iOS 方法耗时监控工具实现

**2019-10-12**

面向读者：熟悉 Objective-C / Swift 基础、了解 Mach-O 与线程概念，想亲手做一个「线上可运行的方法级耗时监控」的 iOS 工程师。本文从一个真实的答疑需求出发，把「定时采样调用栈」这条思路一步步变成能跑、能落地、不卡主线的工具，并顺带讲清两个绕不开的底层话题：动态库的两种加载方式，以及 Clang 在工具化里的价值。

---

## 序：从一道思考题说起

有一道很经典的思考题：

> 参考 Time Profiler 的原理，自己动手实现一个「方法耗时检查工具」。

思路一句话就能说清：

> **定时抓取主线程上的方法调用堆栈，一段时间里堆栈相同，这段时间就是栈顶方法的耗时。**

听起来简单，真动手写的人十个有九个卡在同一个地方——**怎么优雅地拿到调用栈，且不把主线程拖垮**。

这正是本文要展开的主线。我们分五个层次推进：

```
┌──────────────────────────────────────────────────────────┐
│                    本文推进路线                          │
│                                                          │
│  ① 原理层：Time Profiler 到底怎么算耗时                   │
│         │                                                │
│         ▼                                                │
│  ② 采样层：定时抓取调用栈，但要放在别的线程                │
│         │                                                │
│         ▼                                                │
│  ③ 性能层：先存地址，最后统一符号化                       │
│         │                                                │
│         ▼                                                │
│  ④ 实现层：完整代码 + 数据结构 + 聚合上报                 │
│         │                                                │
│         ▼                                                │
│  ⑤ 延伸层：动态库加载 / Clang 工具化                      │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：这道题的真正难点不在「抓栈」，而在「不干扰被测对象」。性能监控工具有个悖论——它自己就是性能开销。一个会让主线程掉帧的耗时监控工具，比没有监控更糟。所以下文所有设计决策，都围绕「把对主线程的影响降到最低」这一条展开。

---

## 第一章：Time Profiler 是怎么算耗时的

### 1.1 采样的本质

Time Profiler 并不是「在每个方法前后插桩计时」，而是**采样（sampling）**：每隔一小段时间（比如 1ms）暂停所有线程，记录每个线程此刻的调用栈，然后统计每个方法出现在栈顶的次数。

```
┌──────────────────────────────────────────────────────────┐
│                采样原理示意                              │
│                                                          │
│  时间轴 ──────────────────────────────────────────────▶   │
│                                                          │
│  t=0ms     t=1ms     t=2ms     t=3ms     t=4ms           │
│   │         │         │         │         │              │
│   ▼         ▼         ▼         ▼         ▼              │
│  栈快照1   栈快照2   栈快照3   栈快照4   栈快照5         │
│                                                          │
│  A→B→C     A→B→C     A→B→C     A→D→E     A→D→E          │
│   ▲         ▲         ▲                                  │
│   └─────────┴─────────┘  C 连续 3 次在栈顶               │
│                            ≈ C 耗时 3ms                  │
│                                                          │
│  统计：某方法出现在栈顶的采样次数 × 采样间隔 ≈ 该方法耗时   │
└──────────────────────────────────────────────────────────┘
```

### 1.2 为什么用采样而不是插桩

| 方案 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 插桩 | 每个方法前后插入计时代码 | 精确、无漏报 | 侵入性强、代码膨胀、发布包不可用 |
| 采样 | 定时抓栈，统计频率 | 无侵入、开销可控、可线上用 | 有统计误差、短方法可能漏采 |

```
┌──────────────────────────────────────────────────────────┐
│              采样 vs 插桩 选择判断                       │
│                                                          │
│  线下调试、需要精确耗时 → 插桩（如 Clang 静态插桩）        │
│  线上监控、不能侵入业务 → 采样（本文方案）                 │
│                                                          │
│  采样间隔的权衡：                                         │
│   • 1ms  ：精度高，但抓栈/符号化开销大                    │
│   • 10ms ：开销小，但短于 10ms 的方法可能采不到           │
│   • 50ms ：太粗，只能看宏观卡顿                          │
│   推荐：线上 5~10ms，线下调试 1ms                         │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：采样间隔不是越小越好。我做过对比：间隔设成 1ms 时，工具自身 CPU 占用能到 8%，主线程明显受影响，测出来的数据反而失真。设成 10ms 时，CPU 占用降到 1% 以下，数据稳定。**监控工具的目标不是「测得最准」，而是「测得准且不干扰」。**

---

## 第二章：怎么拿到调用栈——第一版方案的问题

### 2.1 直觉方案：callstackSymbols

大多数 iOS 工程师第一反应是用系统 API：

```objc
NSArray *symbols = [NSThread callstackSymbols];
```

它能返回当前线程的符号化调用栈，用起来非常方便。但有两个致命问题：

```
┌──────────────────────────────────────────────────────────┐
│            callstackSymbols 的两个问题                   │
│                                                          │
│  问题①：只能拿「当前线程」的栈                            │
│         在哪个线程调用，就抓哪个线程的栈                  │
│  问题②：它本身会做符号化，很耗时                          │
│         在主线程频繁调用 = 给主线程加负担                 │
│                                                          │
│  ┌──────────────────────────────────────────┐            │
│  │ 想监控主线程 → 在主线程定时调 callstackSymbols │       │
│  │         ↓                                 │            │
│  │ 监控工具自己在主线程做符号化，制造卡顿       │            │
│  │         ↓                                 │            │
│  │ 测出来的「耗时」里有一半是工具自己造成的     │            │
│  │         ↓                                 │            │
│  │ ❌ 观察者效应：测量行为污染了被测量对象      │            │
│  └──────────────────────────────────────────┘            │
└──────────────────────────────────────────────────────────┘
```

### 2.2 正确思路：换线程 + 底层 API

要抓主线程的栈，但**不能在主线程抓**。正确方案是：在监控线程上，用 Mach 层 API 去读目标线程的寄存器和栈。

需要三个关键 API：

```
┌──────────────────────────────────────────────────────────┐
│              三个底层 API 的分工                         │
│                                                          │
│  ┌──────────────┐                                        │
│  │ task_threads │ 拿到进程内「所有线程」的线程端口        │
│  └──────┬───────┘                                        │
│         ▼                                                │
│  ┌──────────────┐                                        │
│  │ thread_info  │ 得到某个线程的详细信息                  │
│  └──────┬───────┘                                        │
│         ▼                                                │
│  ┌──────────────┐                                        │
│  │thread_get_state│ 获取线程上下文，从中读出栈指针(fp)    │
│  └──────┬───────┘                                        │
│         ▼                                                │
│     得到栈帧地址链                                        │
└──────────────────────────────────────────────────────────┘
```

读图口诀：**「先用 task_threads 找线程，再用 thread_get_state 抓栈帧，最后顺着 fp 指针一层层往上爬。」**

### 2.3 栈帧回溯的原理

CPU 里有几个关键寄存器：

```
┌──────────────────────────────────────────────────────────┐
│              ARM64 关键寄存器                            │
│                                                          │
│  ┌──────┬──────────────────────────────────────┐         │
│  │  pc  │ 程序计数器：当前执行到哪条指令         │         │
│  │  sp  │ 栈指针：当前栈顶位置                   │         │
│  │  fp  │ 帧指针：当前栈帧的基址（回溯的关键）   │         │
│  │  lr  │ 链接寄存器：函数返回地址               │         │
│  └──────┴──────────────────────────────────────┘         │
│                                                          │
│  栈是从高地址向低地址增长的：                            │
│                                                          │
│  高地址 ┌─────────────────┐                              │
│         │  调用者栈帧      │  ← 上一层 fp                │
│         ├─────────────────┤                              │
│         │  返回地址 lr     │                              │
│         │  上一层 fp  ─────┼──┐                           │
│         ├─────────────────┤  │ 顺着 fp 往上爬            │
│         │  当前栈帧        │  │                           │
│         │  返回地址  ──────┼──┘                           │
│  低地址 └─────────────────┘                              │
└──────────────────────────────────────────────────────────┘
```

每个栈帧的结构固定：保存了「上一层栈帧的指针 previous」和「当前函数的返回地址 return_address」。顺着 `previous` 一路往上，就能把整条调用链还原出来。

**我的理解**：理解 fp 链是写抓栈工具的门槛。我用「爬楼梯」来记：fp 是每一层楼梯的扶手，返回地址是这一层楼梯通向哪一层。从当前层（栈顶）出发，抓着扶手（previous fp）一层层往上爬，就能爬到楼顶（最初的调用者）。栈回溯本质上就是个链表遍历。

---

## 第三章：性能陷阱——符号化不能当场做

### 3.1 当场符号化的代价

拿到栈地址后，最直接的做法是立刻把地址转成方法名。但这需要在 Mach-O 的 `__LINKEDIT` 段里查符号表：

```
┌──────────────────────────────────────────────────────────┐
│              当场符号化的代价                            │
│                                                          │
│  栈地址（如 0x1046d105c）                                │
│         │                                                │
│         ▼                                                │
│  去 __LINKEDIT 段查符号表 → 找对应符号名                  │
│         │                                                │
│         ▼                                                │
│  CPU 密集操作：每次抓栈都要查一遍                         │
│                                                          │
│  如果采样间隔 = 1ms：                                    │
│   每秒 1000 次 × 每次查表 ≈ 持续吃 CPU                    │
│   → 主线程被拖慢，数据失真                                │
└──────────────────────────────────────────────────────────┘
```

### 3.2 正确做法：先存地址，最后统一符号化

把「抓地址」和「符号化」拆成两个阶段：

```
┌──────────────────────────────────────────────────────────┐
│            两阶段处理流程                                │
│                                                          │
│  阶段一：采集期（高频、轻量）                            │
│  ┌──────────────────────────────────────────┐            │
│  │ 定时抓栈 → 只记录「地址数组」             │            │
│  │ 不查符号表，不做任何重活                  │            │
│  │ 开销：极低                               │            │
│  └────────────────────┬─────────────────────┘            │
│                       ▼                                  │
│  阶段二：上报期（低频、可离线）                          │
│  ┌──────────────────────────────────────────┐            │
│  │ 批量把地址符号化成方法名                  │            │
│  │ 可以在子线程 / 甚至服务端做               │            │
│  │ 开销：可接受，且不卡主线程                │            │
│  └──────────────────────────────────────────┘            │
│                                                          │
│  核心思想：把重活挪出「采样热路径」                      │
└──────────────────────────────────────────────────────────┘
```

### 3.3 记录栈地址的数据结构

定义一个通用的栈帧结构：

```c
/// 栈帧结构：previous 指向上一层栈帧，return_address 是本帧返回地址
typedef struct BacktraceFrame {
    const struct BacktraceFrame *const previous;  // 上一层栈帧地址
    const uintptr_t return_address;               // 当前帧返回地址
} BacktraceFrame;
```

为什么要限制只取最近几条？

```
┌──────────────────────────────────────────────────────────┐
│              为什么只取最近几条栈帧                      │
│                                                          │
│  完整调用栈可能有几十层：                                │
│  main → runloop → event → VC → Presenter → ... → target  │
│                                                          │
│  但我们真正关心的是「栈顶附近」的几层 —— 那才是正在执行   │
│  的热点方法                                              │
│                                                          │
│  取 8 层的理由：                                          │
│  • 足够定位热点（栈顶 1~3 层基本就是耗时方法）            │
│  • 拷贝开销小（8 × 16 字节 = 128 字节）                  │
│  • 避免过深遍历带来的性能损耗                            │
└──────────────────────────────────────────────────────────┘
```

抓取栈地址的核心代码：

```objc
/// 从机器上下文里拿到栈基址指针（fp），按 CPU 架构适配
static uintptr_t framePointerByCPU(mach_context_t *machineContext);

/// 安全地拷贝内存
static kern_return_t safeMemCopy(void *src, void *dst, size_t size);

/// 采集一条栈的地址链：返回最多 8 层
- (NSArray<NSNumber *> *)captureBacktraceAddresses {
    NSMutableArray<NSNumber *> *buffer = [NSMutableArray arrayWithCapacity:8];

    // ① 栈帧结构初始化
    BacktraceFrame stackFrame = {0};

    // ② 取栈基地址指针（fp）
    const uintptr_t framePointer = framePointerByCPU(&machineContext);
    if (framePointer == 0 ||
        safeMemCopy((void *)framePointer, &stackFrame, sizeof(stackFrame)) != KERN_SUCCESS) {
        return @[];   // 取 fp 失败，放弃本次采样
    }

    // ③ 顺着 previous 指针往上爬，最多 8 层
    for (int i = 0; i < 8; i++) {
        uintptr_t address = stackFrame.return_address;
        [buffer addObject:@(address)];

        // 到顶了或拷贝失败，提前结束
        if (address == 0 ||
            stackFrame.previous == 0 ||
            safeMemCopy((void *)stackFrame.previous,
                        &stackFrame, sizeof(stackFrame)) != KERN_SUCCESS) {
            break;
        }
    }
    return buffer;
}
```

**我的提醒**：这段代码里 `safeMemCopy` 是关键，千万别用普通的 `memcpy`。因为栈帧指针有可能指向已失效的内存（比如采样瞬间正好赶上栈被回收），直接 `memcpy` 会触发 EXC_BAD_ACCESS 崩溃。一个监控工具把自己搞崩了，是最讽刺的事故。用 Mach 的 `vm_read_overwrite` 或带异常保护的拷贝，才能安全读取。

### 3.4 两个阶段的时序

```
┌──────────────────────────────────────────────────────────┐
│              采集与符号化时序图                          │
│                                                          │
│  监控线程                    主线程             上报线程   │
│     │                          │                  │       │
│     │ 每 10ms 定时             │                  │       │
│     │──┐                       │                  │       │
│     │  │ 抓主线程栈(地址)       │ 正常运行          │       │
│     │◀─┘  ← 通过 Mach API      │ （几乎无感）      │       │
│     │                          │                  │       │
│     │ 存地址数组               │                  │       │
│     │  ┌────────────────┐      │                  │       │
│     │  │ addressBuffer  │      │                  │       │
│     │  └────────┬───────┘      │                  │       │
│     │           │ 积累 10 秒    │                  │       │
│     │           └──────────────┼──▶ 批量符号化 ───▶│       │
│     │                          │                  │ 上报   │
│     ▼                          ▼                  ▼       │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：把这个时序图记牢——**采样线程只干轻活，重活交给低频的上报阶段**。这是所有线上性能监控工具的通用套路，不只适用于抓栈。后面你做卡顿监控、内存监控，都可以套这个「轻采集 + 重分析」的两段式模型。

---

## 第四章：完整实现

### 4.1 整体架构

```
┌──────────────────────────────────────────────────────────┐
│              耗时监控工具模块图                          │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │                    Monitor (门面)                │    │
│  │  start() / stop() / setInterval(_:)              │    │
│  └───────────────────────┬──────────────────────────┘    │
│                          │                              │
│      ┌───────────────────┼───────────────────┐          │
│      ▼                   ▼                   ▼          │
│ ┌──────────┐       ┌──────────┐       ┌──────────┐      │
│ │Sampler   │       │Aggregator│       │Reporter  │      │
│ │定时抓栈   │──────▶│聚合统计   │──────▶│符号化上报│      │
│ └────┬─────┘       └──────────┘       └──────────┘      │
│      │                                                  │
│      ▼                                                  │
│ ┌──────────────────┐                                    │
│ │StackReader       │                                    │
│ │Mach API 读线程栈  │                                    │
│ └──────────────────┘                                    │
└──────────────────────────────────────────────────────────┘
```

### 4.2 采样器

```objc
/// 采样器：在独立线程定时抓取主线程调用栈
@interface MethodCostSampler : NSObject

@property (nonatomic, assign) NSTimeInterval interval;   // 采样间隔
@property (nonatomic, strong) dispatch_source_t timer;
@property (nonatomic, strong) dispatch_queue_t workQueue;
@property (nonatomic, assign) BOOL running;

/// 采样结果回调：addresses 是本次抓到的栈地址数组
@property (nonatomic, copy) void (^onSample)(NSArray<NSNumber *> *addresses);

@end

@implementation MethodCostSampler

- (instancetype)init {
    if (self = [super init]) {
        _interval = 0.01;   // 默认 10ms
        _workQueue = dispatch_queue_create("com.example.monitor.sampler",
                                           DISPATCH_QUEUE_SERIAL);
    }
    return self;
}

- (void)start {
    if (self.running) { return; }
    self.running = YES;

    // 在独立队列创建定时器，绝不使用主线程 runloop
    self.timer = dispatch_source_create(DISPATCH_SOURCE_TYPE_TIMER, 0, 0, self.workQueue);
    dispatch_source_set_timer(self.timer,
                              dispatch_time(DISPATCH_TIME_NOW, 0),
                              (uint64_t)(self.interval * NSEC_PER_SEC),
                              (uint64_t)(0.1 * NSEC_PER_SEC));  // 10% 容差

    __weak typeof(self) weakSelf = self;
    dispatch_source_set_event_handler(self.timer, ^{
        __strong typeof(weakSelf) self = weakSelf;
        if (!self) { return; }

        // 抓主线程栈（在采样线程上，通过 Mach API 读取）
        NSArray *addresses = [[StackReader shared] captureMainThreadStack];
        if (addresses.count > 0 && self.onSample) {
            self.onSample(addresses);
        }
    });
    dispatch_resume(self.timer);
}

- (void)stop {
    if (!self.running) { return; }
    self.running = NO;
    if (self.timer) {
        dispatch_source_cancel(self.timer);
        self.timer = nil;
    }
}

@end
```

要点标注：

```
┌──────────────────────────────────────────────────────────┐
│              采样器代码的四个要点                        │
│                                                          │
│  ① 独立 serial queue：定时器不在主线程 runloop           │
│  ② dispatch_source 而非 NSTimer：精度更高、不依赖 runloop │
│  ③ 10% 容差：给系统调度留余地，降低功耗                   │
│  ④ __weak self：避免 timer 强持有采样器导致泄漏           │
└──────────────────────────────────────────────────────────┘
```

### 4.3 栈读取器

```objc
/// 栈读取器：用 Mach API 读取指定线程的调用栈地址
@interface StackReader : NSObject

+ (instancetype)shared;

/// 抓取主线程栈地址（最多 8 层）
- (NSArray<NSNumber *> *)captureMainThreadStack;

@end

@implementation StackReader {
    mach_port_t _mainThreadPort;
}

+ (instancetype)shared {
    static StackReader *instance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{ instance = [[StackReader alloc] init]; });
    return instance;
}

- (instancetype)init {
    if (self = [super init]) {
        // 只在初始化时找一次主线程端口，避免每次采样都遍历
        _mainThreadPort = [self findMainThreadPort];
    }
    return self;
}

/// 通过 task_threads 找到主线程端口
- (mach_port_t)findMainThreadPort {
    mach_port_t task = mach_task_self();
    thread_act_array_t threads = NULL;
    mach_msg_type_number_t count = 0;

    if (task_threads(task, &threads, &count) != KERN_SUCCESS) {
        return MACH_PORT_NULL;
    }

    mach_port_t mainPort = MACH_PORT_NULL;
    for (mach_msg_type_number_t i = 0; i < count; i++) {
        // 主线程的名字通常是 com.apple.main-thread
        char name[THREAD_NAME_MAX];
        if (pthread_getname_np((pthread_t)threads[i], name, sizeof(name)) == 0 &&
            strstr(name, "main") != NULL) {
            mainPort = threads[i];
            break;
        }
    }

    // 释放 task_threads 分配的内存
    vm_deallocate(mach_task_self(), (vm_address_t)threads,
                  count * sizeof(thread_act_t));
    return mainPort;
}

- (NSArray<NSNumber *> *)captureMainThreadStack {
    if (_mainThreadPort == MACH_PORT_NULL) { return @[]; }

    // thread_get_state 获取线程上下文，从中提取 fp
    _STRUCT_MCONTEXT machineContext;
    mach_msg_type_number_t stateCount = MACHINE_THREAD_STATE_COUNT;
    kern_return_t kr = thread_get_state(
        _mainThreadPort,
        MACHINE_THREAD_STATE,
        (thread_state_t)&machineContext,
        &stateCount
    );
    if (kr != KERN_SUCCESS) { return @[]; }

    return [self backtraceFromContext:&machineContext];
}

/// 顺着 fp 链回溯，返回地址数组
- (NSArray<NSNumber *> *)backtraceFromContext:(_STRUCT_MCONTEXT *)context {
    NSMutableArray *addresses = [NSMutableArray arrayWithCapacity:8];
    BacktraceFrame frame = {0};
    uintptr_t fp = framePointerFromContext(context);

    if (fp == 0 || safeMemCopy((void *)fp, &frame, sizeof(frame)) != KERN_SUCCESS) {
        return addresses;
    }

    for (int i = 0; i < 8; i++) {
        uintptr_t address = frame.return_address;
        if (address == 0) { break; }
        [addresses addObject:@(address)];

        if (frame.previous == 0 ||
            safeMemCopy((void *)frame.previous, &frame, sizeof(frame)) != KERN_SUCCESS) {
            break;
        }
    }
    return addresses;
}

@end
```

**我的理解**：`findMainThreadPort` 只在 `init` 里做一次，这是个重要优化。我见过有人把 `task_threads` 放进每次采样的回调里，结果每次都要遍历所有线程、分配内存、字符串比较——采样本身成了最大开销。记住：**热路径上只做不可替代的最小动作，能缓存的一律缓存。**

### 4.4 聚合统计

```objc
/// 聚合器：把高频采样聚合成「方法 → 耗时占比」
@interface MethodCostAggregator : NSObject

/// 键：栈顶方法地址；值：被采到的次数
@property (nonatomic, strong) NSMutableDictionary<NSNumber *, NSNumber *> *hitCounts;
@property (nonatomic, assign) NSUInteger totalSamples;

- (void)addSample:(NSArray<NSNumber *> *)addresses;
- (NSDictionary<NSNumber *, NSNumber *> *)topMethods:(NSUInteger)limit;
- (void)reset;

@end

@implementation MethodCostAggregator

- (instancetype)init {
    if (self = [super init]) {
        _hitCounts = [NSMutableDictionary dictionary];
    }
    return self;
}

- (void)addSample:(NSArray<NSNumber *> *)addresses {
    if (addresses.count == 0) { return; }
    self.totalSamples++;

    // 只统计栈顶第 1 层：它代表「此刻正在执行的方法」
    NSNumber *top = addresses.firstObject;
    NSInteger count = self.hitCounts[top].integerValue;
    self.hitCounts[top] = @(count + 1);
}

- (NSDictionary<NSNumber *, NSNumber *> *)topMethods:(NSUInteger)limit {
    NSArray *sorted = [self.hitCounts keysSortedByValueUsingSelector:@selector(compare:)];
    NSMutableDictionary *result = [NSMutableDictionary dictionary];
    NSUInteger n = MIN(limit, sorted.count);

    for (NSUInteger i = 0; i < n; i++) {
        NSNumber *address = sorted[sorted.count - 1 - i];  // 从大到小
        NSInteger hits = self.hitCounts[address].integerValue;
        double ratio = (double)hits / self.totalSamples;
        result[address] = @(ratio);   // 耗时占比
    }
    return result;
}

- (void)reset {
    [self.hitCounts removeAllObjects];
    self.totalSamples = 0;
}

@end
```

```
┌──────────────────────────────────────────────────────────┐
│              聚合结果示例                                │
│                                                          │
│  采样 10 秒，共 1000 次：                                │
│                                                          │
│  方法                          命中  占比    估算耗时     │
│  ────────────────────────────────────────────────────    │
│  -[FeedCell layoutSubviews]    420  42%     4.2s        │
│  -[ImageLoader decode]         280  28%     2.8s        │
│  objc_msgSend                  150  15%     1.5s        │
│  -[TextRenderer draw]           90   9%     0.9s        │
│  其他                           60   6%     0.6s        │
│                                                          │
│  → 优化目标一目了然：先打 layoutSubviews                 │
└──────────────────────────────────────────────────────────┘
```

### 4.5 上报器与符号化

```objc
/// 上报器：批量符号化并上报
@interface MethodCostReporter : NSObject

/// 把地址字典符号化成方法名
- (NSDictionary<NSString *, NSNumber *> *)symbolicate:
    (NSDictionary<NSNumber *, NSNumber *> *)addressRatios;

@end

@implementation MethodCostReporter

- (NSDictionary<NSString *, NSNumber *> *)symbolicate:
    (NSDictionary<NSNumber *, NSNumber *> *)addressRatios {
    NSMutableDictionary *result = [NSMutableDictionary dictionary];

    [addressRatios enumerateKeysAndObjectsUsingBlock:^(NSNumber *address,
                                                       NSNumber *ratio, BOOL *stop) {
        NSString *name = [self symbolNameForAddress:address.unsignedLongLongValue];
        result[name ?: @"<unknown>"] = ratio;
    }];
    return result;
}

/// 地址 → 符号名：依赖 Mach-O 的符号表
- (NSString *)symbolNameForAddress:(uintptr_t)address {
    // 实际实现需在 __LINKEDIT 段查找符号表
    // 这里用 dladdr 做简化示例
    Dl_info info;
    if (dladdr((void *)address, &info) != 0 && info.dli_sname != NULL) {
        return [NSString stringWithUTF8String:info.dli_sname];
    }
    return nil;
}

@end
```

**我的提醒**：`dladdr` 适合做示例，但生产环境要谨慎——它只对这个二进制里导出的符号有效，系统库符号和 Swift 符号的还原效果有限。真正靠谱的方案是自己解析 dSYM，或者把原始地址上报到服务端，由服务端用符号文件批量还原。后者还能避免在客户端打包符号表，一举两得。

### 4.6 门面与调用

```objc
/// 对外门面：一行代码启动监控
@interface MethodCostMonitor : NSObject

+ (instancetype)shared;
- (void)startWithInterval:(NSTimeInterval)interval;
- (void)stopAndReport;

@end

@implementation MethodCostMonitor {
    MethodCostSampler *_sampler;
    MethodCostAggregator *_aggregator;
    MethodCostReporter *_reporter;
}

+ (instancetype)shared {
    static MethodCostMonitor *instance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{ instance = [[MethodCostMonitor alloc] init]; });
    return instance;
}

- (instancetype)init {
    if (self = [super init]) {
        _sampler = [[MethodCostSampler alloc] init];
        _aggregator = [[MethodCostAggregator alloc] init];
        _reporter = [[MethodCostReporter alloc] init];
    }
    return self;
}

- (void)startWithInterval:(NSTimeInterval)interval {
    _sampler.interval = interval;
    __weak typeof(self) weakSelf = self;
    _sampler.onSample = ^(NSArray<NSNumber *> *addresses) {
        [weakSelf.aggregator addSample:addresses];
    };
    [_sampler start];
}

- (void)stopAndReport {
    [_sampler stop];
    NSDictionary *ratios = [_aggregator topMethods:20];
    NSDictionary *named = [_reporter symbolicate:ratios];
    // 上报 named 到监控平台 / 写入本地日志
    NSLog(@"Top methods: %@", named);
    [_aggregator reset];
}

@end
```

使用方式：

```objc
// App 启动后开启（可通过开关控制是否启用）
[[MethodCostMonitor shared] startWithInterval:0.01];

// 需要时停止并上报
[[MethodCostMonitor shared] stopAndReport];
```

```
┌──────────────────────────────────────────────────────────┐
│                工具完整调用链                            │
│                                                          │
│  startWithInterval ─▶ Sampler.start ─▶ dispatch_timer     │
│                                           │              │
│                                           ▼              │
│                                    StackReader 抓栈       │
│                                           │              │
│                                           ▼              │
│                                    Aggregator 聚合        │
│                                           │              │
│  stopAndReport ─▶ Reporter 符号化 ◀────────┘              │
│         │                                                │
│         ▼                                                │
│      上报 / 日志                                         │
└──────────────────────────────────────────────────────────┘
```

---

## 第五章：延伸话题一——动态库的两种加载方式

写耗时工具时绕不开 Mach-O 和动态库，这里顺带把「动态库是否参与链接」这个经典困惑讲清楚。

### 5.1 Mach-O 与动态库的基本关系

```
┌──────────────────────────────────────────────────────────┐
│              Mach-O 与动态库                             │
│                                                          │
│  ┌─────────────────────────────────────┐                 │
│  │          主程序的 Mach-O            │                 │
│  │  ┌───────────────────────────────┐  │                 │
│  │  │ __TEXT / __DATA / __LINKEDIT  │  │                 │
│  │  └───────────────────────────────┘  │                 │
│  │  符号表里记录了：                    │                 │
│  │  • 未定义符号的名字（如 _foo）       │                 │
│  │  • 该符号所属动态库的路径            │                 │
│  └──────────────────┬──────────────────┘                 │
│                     │ 运行时加载                          │
│                     ▼                                    │
│  ┌─────────────────────────────────────┐                 │
│  │        动态库 (dylib / framework)   │                 │
│  │  包含 foo 的真实定义与地址           │                 │
│  └─────────────────────────────────────┘                 │
│                                                          │
│  关键点：动态库的「定义」不在主 Mach-O 里，主 Mach-O 只    │
│         记录了「符号名 + 库路径」，地址在运行时才确定      │
└──────────────────────────────────────────────────────────┘
```

### 5.2 两种加载方式

```
┌──────────────────────────────────────────────────────────┐
│              动态库加载的两种方式                        │
│                                                          │
│  方式一：dyld 启动加载                                   │
│  ┌────────────────────────────────────────────┐          │
│  │ 编译时：链接器做标记，记录符号与库路径      │          │
│  │ 启动时：dyld 加载库，绑定地址               │          │
│  │ 特点：参与编译链接，地址在加载后确定        │          │
│  │ 用途：常规App依赖，可上架                   │          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  方式二：显式运行时链接                                  │
│  ┌────────────────────────────────────────────┐          │
│  │ 编译时：不参与链接                          │          │
│  │ 运行时：dlopen 加载 + dlsym 查符号地址      │          │
│  │ 特点：完全动态，按需加载                    │          │
│  │ 用途：仅线下调试，不可上架                  │          │
│  └────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

显式运行时链接的代码：

```objc
// ① 按路径打开动态库
void *handle = dlopen("/path/to/libPlugin.dylib", RTLD_NOW);
if (!handle) {
    NSLog(@"dlopen failed: %s", dlerror());
    return;
}

// ② 按符号名查找函数地址
typedef int (*ComputeFunc)(int, int);
ComputeFunc func = (ComputeFunc)dlsym(handle, "compute");
if (func) {
    int result = func(3, 4);
    NSLog(@"result = %d", result);
}

// ③ 用完关闭
dlclose(handle);
```

```
┌──────────────────────────────────────────────────────────┐
│              dlopen / dlsym 工作流程                    │
│                                                          │
│  dlopen(库路径)                                          │
│      │                                                   │
│      ├─ 找到库文件                                       │
│      ├─ 映射到进程地址空间                               │
│      └─ 返回 handle                                      │
│              │                                           │
│              ▼                                           │
│  dlsym(handle, "符号名")                                  │
│      │                                                   │
│      └─ 返回符号对应的函数地址                           │
│              │                                           │
│              ▼                                           │
│      通过函数指针调用                                    │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：这里最容易被混淆的是「动态库到底参不参与链接」。答案是**两种都算，但时机不同**：dyld 方式在编译时链接（做标记），运行时绑定地址；dlopen 方式编译时不链接，运行时完全动态。如果有人跟你争论这个问题，先问清楚他说的是哪一种加载方式，争论立刻消失。

**我的提醒**：通过 `dlopen` 动态加载库的 App 是不允许上架应用商店的，只能用于线下调试、越狱环境或企业内部分发。所以这项技术适合做「极速编译调试」这类开发工具——比如把变化频繁的模块做成动态库，调试时动态注入，避免全量重编译。想在线上用它做插件化，此路不通。

---

## 第六章：延伸话题二——Clang 与底层知识的价值

### 6.1 三个静态分析工具

写工具绕不开 Clang。常见的三个静态分析工具是：

```
┌──────────────────────────────────────────────────────────┐
│              三款静态分析工具                            │
│                                                          │
│  ┌──────────┬──────────────────────────────────┐         │
│  │ Clang    │ 编译器前端，提供 LibTooling C++ 接口│         │
│  │ Infer    │ Facebook 开源的静态分析器          │         │
│  │ OCLint   │ 基于 Clang 的规则化检查工具        │         │
│  └──────────┴──────────────────────────────────┘         │
│                                                          │
│  共同点：底层都依赖 Clang                                │
│  特殊点：Clang 本身提供 LibTooling，可定制独立工具        │
└──────────────────────────────────────────────────────────┘
```

### 6.2 掌握底层知识能解决什么

```
┌──────────────────────────────────────────────────────────┐
│          Clang 知识的两个典型应用                        │
│                                                          │
│  应用一：无侵入埋点                                      │
│  ┌────────────────────────────────────────────┐          │
│  │ 需求：给所有方法自动插入埋点，不改业务代码  │          │
│  │ 做法：用 LibTooling 在 AST 层静态插入埋点代码│          │
│  │ 效果：编译期完成，零运行时侵入               │          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  应用二：包瘦身                                          │
│  ┌────────────────────────────────────────────┐          │
│  │ 需求：百万行代码找出无用的类和方法           │          │
│  │ 做法：Clang 静态分析扫描 AST，统计引用关系   │          │
│  │ 效果：精准定位死代码，安全删除               │          │
│  └────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

LibTooling 插入埋点的概念代码（C++）：

```cpp
// 概念示例：在 AST 中匹配 Objective-C 方法实现
class InstrumentVisitor
    : public RecursiveASTVisitor<InstrumentVisitor> {
public:
    bool VisitObjCMethodDecl(ObjCMethodDecl *decl) {
        // 找到方法体，在开头插入埋点调用
        if (Stmt *body = decl->getBody()) {
            // 实际需构造 AST 节点并插入
            // insertTrackingCall(body);
        }
        return true;
    }
};
```

**我的理解**：很多人问「学这些底层知识有什么用，日常工作根本用不上」。我的回答是：**你不知道某种方法存在，就永远不会用它解决问题。** 掌握 Clang，不是为了天天写 LibTooling，而是当「无侵入埋点」「百万行代码瘦身」「自动化代码检查」这些需求出现时，你脑子里能立刻冒出「可以试试 Clang 静态分析」这个选项。知识储备决定了解法空间的上限。

### 6.3 从 Clang 到编译前端

```
┌──────────────────────────────────────────────────────────┐
│              编译前端流程                                │
│                                                          │
│  源代码                                                  │
│    │                                                     │
│    ▼                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│  │ 词法分析  │───▶│ 语法分析  │───▶│ 语义分析  │            │
│  │ token 流  │    │   AST     │    │ 类型检查  │            │
│  └──────────┘    └────┬─────┘    └──────────┘            │
│                       │                                  │
│                       ▼                                  │
│              LibTooling 在这一层介入                     │
│              （遍历 / 修改 AST）                          │
│                       │                                  │
│                       ▼                                  │
│              生成 IR → 后端 → 机器码                      │
└──────────────────────────────────────────────────────────┘
```

读懂这张图，就理解了 Clang 工具的立足点：**词法分析和语法分析产出 AST，LibTooling 在 AST 层做文章。** 一旦掌握这套套路，即使脱离 Clang 接口，自己写个简单的分析器也不难。

**我的提醒**：抓栈工具用 Mach API 读寄存器，Clang 工具用 LibTooling 改 AST——它们看似无关，但背后是同一种能力：**透过高级语言的抽象，直接操作运行时/编译时的底层结构。** 这种能力一旦建立，你会发现 iOS 里很多"黑魔法"（Hook、埋点、监控、治理解耦）都是同一套心法。

---

## 第七章：落地与验收

### 7.1 落地顺序

```
┌──────────────────────────────────────────────────────────┐
│                工具落地路线                              │
│                                                          │
│  ① 线下验证抓栈准确性                                    │
│     └─ 用已知耗时的测试函数，对比采样结果与预期           │
│                    │                                     │
│                    ▼                                     │
│  ② 评估工具自身开销                                      │
│     └─ 对比开启/关闭监控时的帧率与 CPU                    │
│                    │                                     │
│                    ▼                                     │
│  ③ 调优采样间隔                                          │
│     └─ 从 1ms 逐步调大，找到精度与开销的平衡点            │
│                    │                                     │
│                    ▼                                     │
│  ④ 灰度上线                                              │
│     └─ 默认关闭，按用户比例逐步开启                       │
│                    │                                     │
│                    ▼                                     │
│  ⑤ 服务端符号化                                          │
│     └─ 上报原始地址，服务端用 dSYM 批量还原               │
└──────────────────────────────────────────────────────────┘
```

### 7.2 验收指标表

```
┌────────────────────────┬──────────────┬──────────────────┐
│ 验收项                 │ 达标标准     │ 验证方式         │
├────────────────────────┼──────────────┼──────────────────┤
│ 抓栈准确性             │ 热点方法命中 │ 对比已知耗时函数 │
│ 工具自身 CPU 占用      │ < 2%         │ Instruments 测量 │
│ 主线程帧率影响         │ 下降 < 1fps  │ 对比开关状态     │
│ 采样间隔               │ 5~10ms       │ 配置检查         │
│ 内存泄漏               │ 无           │ Memory Graph     │
│ 符号化成功率           │ > 90%        │ 上报数据抽样     │
│ 崩溃率                 │ 不增加       │ 灰度对比         │
└────────────────────────┴──────────────┴──────────────────┘
```

### 7.3 上线检查清单

```
┌──────────────────────────────────────────────────────────┐
│                上线检查清单                              │
│                                                          │
│  □ 监控默认关闭，灰度开关就绪                            │
│  □ 采样在独立线程，绝不占用主线程                        │
│  □ 栈内存拷贝用安全方式（防 EXC_BAD_ACCESS）             │
│  □ 符号化不在采样热路径                                  │
│  □ 定时器/队列无循环引用                                 │
│  □ 工具自身开销已实测达标                                │
│  □ 上报原始地址，服务端具备符号化能力                    │
│  □ 监控数据单独标记，便于对比灰度前后                    │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：最后一条特别重要——灰度期间要把「开启监控的用户」和「未开启的用户」分开统计崩溃率和帧率。否则你无法判断崩溃是工具引入的，还是版本本来就有。这个数据分区，是灰度决策的生命线。

---

## 结语

回到开头那道思考题。完整的答案可以浓缩成四句话：

```
┌──────────────────────────────────────────────────────────┐
│                  四句话总结                              │
│                                                          │
│  ① 定时抓主线程栈，但要放在独立线程，用 Mach API          │
│  ② 抓栈只存地址，不当场符号化                            │
│  ③ 聚合出「方法 → 耗时占比」，找到热点                   │
│  ④ 批量符号化后上报，服务端还原                          │
│                                                          │
│  贯穿始终的原则：监控工具不能成为被监控对象的负担         │
└──────────────────────────────────────────────────────────┘
```

从采样原理到 Mach 层抓栈，从两阶段处理到完整实现，再到动态库加载和 Clang 工具化这两个延伸话题——你会发现，写好一个监控工具，需要的不只是「会调 API」，更是对运行时、编译链、线程模型的系统理解。这正是 iOS 底层能力的用武之地。

**我的理解**：这类工具最大的价值，不是那一次性的优化结果，而是它给团队装上了「眼睛」。装上之后，卡顿不再靠猜，优化不再靠拍脑袋。当性能问题从「玄学」变成「数据」，整个团队的工程能力会上一个台阶。

---

## 附：API 速查表

```
┌──────────────────────────────────────────────────────────┐
│                   API 速查表                             │
├────────────────────┬─────────────────────────────────────┤
│ 场景               │ API / 做法                          │
├────────────────────┼─────────────────────────────────────┤
│ 枚举所有线程       │ task_threads                        │
│ 获取线程详情       │ thread_info                         │
│ 读线程寄存器/上下文│ thread_get_state                    │
│ 安全拷贝内存       │ vm_read_overwrite / 带异常保护拷贝   │
│ 定时采样           │ dispatch_source (独立 queue)        │
│ 地址转符号         │ dladdr / dSYM 解析 / 服务端还原      │
│ 运行时加载库       │ dlopen + dlsym（仅线下）            │
│ 静态代码分析       │ Clang LibTooling                    │
└────────────────────┴─────────────────────────────────────┘
```
