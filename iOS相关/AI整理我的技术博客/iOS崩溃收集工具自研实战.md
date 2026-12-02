# iOS 崩溃收集工具自研实战

**2020-03-24**

面向读者：负责客户端稳定性建设、需要自建崩溃收集能力的 iOS 工程师。本文从「为什么不用第三方 SDK」讲起，完整走一遍自研崩溃工具的设计与落地：崩溃是如何产生的、日志怎么拿、符号化怎么手动做、bitcode 的坑在哪里，最后给出一套可运行的采集与上报代码。

---

## 序：为什么要自己造轮子

一个中型 App 通常接入不止一个崩溃收集 SDK。用久了会发现三个绕不开的痛点：

```
┌──────────────────────────────────────────────────────────┐
│              第三方崩溃 SDK 的三个痛点                   │
│                                                          │
│  痛点①：功能内聚过多                                     │
│  ┌────────────────────────────────────────────┐          │
│  │ 一个 SDK 塞了崩溃、性能、埋点、用户画像…     │          │
│  │ 我们只用崩溃，其他全是负担（体积/初始化/权限）│          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  痛点②：定制化场景少                                     │
│  ┌────────────────────────────────────────────┐          │
│  │ 不同业务线希望按不同维度查询崩溃             │          │
│  │ 第三方看板维度固定，无法按我们自己的口径聚合 │          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  痛点③：SDK 体积较大                                     │
│  ┌────────────────────────────────────────────┐          │
│  │ 对包体敏感的项目，几 MB 的 SDK 是硬成本      │          │
│  └────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

于是决定自研。自研工具必须守住三条设计原则：

```
┌──────────────────────────────────────────────────────────┐
│              自研崩溃工具的三条原则                      │
│                                                          │
│  ① 功能单一性                                            │
│     只做崩溃采集与上报，不夹带其他功能                    │
│                                                          │
│  ② 健壮性                                                │
│     崩溃工具自己绝不能崩；极端情况要能「优雅失败」        │
│                                                          │
│  ③ 定制化产出                                            │
│     输出格式、聚合维度、上报策略完全由自己定义            │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：自研崩溃工具不是为了「省 SDK 的钱」，而是为了「拿回控制权」。崩溃数据是稳定性体系的地基，地基的数据口径、采集时机、上报策略如果掌握在别人手里，上层所有分析都是空中楼阁。当然，自研意味着要自己维护整套链路——团队没有专职人力的话，第三方 SDK 依然是更务实的选择。先看投入产出比。

---

## 第一章：崩溃发生后到底发生了什么

### 1.1 一次崩溃的完整链路

```
┌──────────────────────────────────────────────────────────┐
│              崩溃产生到落盘                              │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌────────┐ │
│  │ 异常发生  │→ │ 系统捕获  │→ │ 生成报告  │→ │ 写入磁盘│ │
│  │(信号/NSEx)│   │(SIGABRT等)│   │.crash文件 │   │ 日志目录│ │
│  └──────────┘   └──────────┘   └──────────┘   └────────┘ │
│       │                                             │    │
│       ▼                                             ▼    │
│   Mach 异常                                   下次启动上报 │
│   转成 BSD 信号                                          │
└──────────────────────────────────────────────────────────┘
```

当 App 崩溃时，系统会在日志目录生成一条崩溃报告。为了研究它，我们先造一个最简单的崩溃现场——数组插入 nil：

```objc
NSMutableArray *array = [NSMutableArray array];
[array addObject:nil];   // 崩溃：NSInvalidArgumentException
```

在 Xcode 里直接运行，会看到非常友好的崩溃现场：有异常原因、有调用栈、有出错代码行。

### 1.2 Debug 环境为什么「看起来很美」

```
┌──────────────────────────────────────────────────────────┐
│              Debug 环境的「隐形福利」                    │
│                                                          │
│  ┌────────────────────────────────────────────┐          │
│  │ Xcode 默默做了很多事：                      │          │
│  │ • 崩溃 → 符号化，全程无感知                 │          │
│  │ • 打开全局断点，直接定位到出错代码行        │          │
│  │ • 异常原因、调用栈都可读                    │          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  但真实用户场景完全不同：                                │
│  ┌────────────────────────────────────────────┐          │
│  │ • 用户装的是 Release 包                    │          │
│  │ • 没有 Xcode 附着                          │          │
│  │ • 拿到的崩溃日志基本是「不可读」的地址      │          │
│  └────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：永远不要在 Debug 环境下评估崩溃工具的效果。我们曾经因为「Debug 下崩溃日志很清晰」而忽略了符号化链路的缺陷，结果灰度后拿到一堆十六进制地址，整个分析链路瘫痪。**评估崩溃能力，必须用 Release 归档包 + 真实安装 + 真实崩溃。**

### 1.3 模拟真实用户场景

要拿到「真实世界」的崩溃日志，按以下步骤：

```
┌──────────────────────────────────────────────────────────┐
│              模拟真实崩溃场景                            │
│                                                          │
│  ① Archive 导出 Release 包                               │
│     └─ 用归档方式，而非直接 Run                          │
│                    │                                     │
│                    ▼                                     │
│  ② 通过助手工具安装到真机                                │
│     └─ 不要用 Xcode 直接安装（会附着调试器）             │
│                    │                                     │
│                    ▼                                     │
│  ③ 触发崩溃，产生几条记录                                │
│     └─ 点击会崩的按钮几次                                │
│                    │                                     │
│                    ▼                                     │
│  ④ 从设备导出崩溃日志                                    │
│     └─ 走「设备日志」或 iTunes 同步目录                   │
└──────────────────────────────────────────────────────────┘
```

获取日志的两种方式：

**方式一：Xcode 设备日志**

```
Xcode → Window → Devices and Simulators
     → 选中崩溃手机（USB 连接）
     → View Device Logs
     → 等待扫描完成，找到 .crash 文件
```

**方式二：iTunes 同步目录（当 Xcode 扫描不到时）**

```
┌──────────────────────────────────────────────────────────┐
│              Xcode 扫不到日志的兜底方案                  │
│                                                          │
│  ① USB 连接电脑                                          │
│  ② 用 iTunes 同步手机到当前电脑                          │
│  ③ 进入目录：                                            │
│     cd ~/Library/Logs/CrashReporter/MobileDevice/<设备名> │
│  ④ ls 查看，即可看到崩溃文件                             │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：第二种方式是重要的兜底。我遇到过 Xcode 死活不执行「scaning」、同步不到日志的情况，最后就是在 `~/Library/Logs/CrashReporter/MobileDevice/` 里找到的。记住这个路径，关键时刻能救急。另外导出后务必核对崩溃时间，避免拿错文件。

### 1.4 读懂一份崩溃日志

一份未符号化的崩溃日志长这样（节选）：

```
Incident Identifier: 056AE3FF-0053-4B5F-8C42-5CFD2F4CE9F4
CrashReporter Key:   3c6d6b39fd3e330ce44828e97ab49661480cbb94
Hardware Model:      iPhone10,3
Process:             DemoApp [652]
Identifier:          com.example.demo
Version:             1 (1.0)
Code Type:           ARM-64 (Native)
Date/Time:           2018-08-10 17:43:31.2405 +0800
OS Version:          iPhone OS 11.4.1 (15G77)
Exception Type:      EXC_CRASH (SIGABRT)
Exception Codes:     0x0000000000000000, 0x0000000000000000
Triggered by Thread: 0

Last Exception Backtrace:
(0x18308ad8c 0x1822445ec 0x183023750 ... 0x1046d1134 0x1829e1fc0)

Thread 0 Crashed:
0   libsystem_kernel.dylib   0x182b112e0 __pthread_kill + 8
...
12  DemoApp                  0x1046d1134 0x1046c8000 + 37172

Thread 0 crashed with ARM Thread State (64-bit):
   x0: 0x0000000000000000   x1: 0x0000000000000000
   fp: 0x000000016b737350   lr: 0x0000000182cb66a8
   sp: 0x000000016b737320   pc: 0x0000000182b112e0

Binary Images:
0x1046c8000 - 0x1046d3fff DemoApp arm64 <1033c07aba8b3895bd20eb85e761bb49>
```

关键字段速查表：

```
┌──────────────────────────┬────────────────────────────────┐
│ 字段                     │ 含义                           │
├──────────────────────────┼────────────────────────────────┤
│ Incident Identifier      │ 崩溃报告唯一 ID                │
│ Process / Identifier     │ 进程名 / Bundle ID             │
│ Exception Type           │ 异常类型（SIGABRT/SIGSEGV 等） │
│ Triggered by Thread      │ 触发崩溃的线程                 │
│ Last Exception Backtrace │ OC 异常栈（未符号化）          │
│ Thread 0 Crashed         │ 崩溃线程的详细栈帧             │
│ Binary Images            │ 二进制镜像及 UUID（符号化关键）│
└──────────────────────────┴────────────────────────────────┘
```

读图口诀：**「先看 Exception Type 定性质，再看 Triggered by Thread 定线程，最后靠 Binary Images 的 UUID 找符号文件。」**

---

## 第二章：符号化——从地址到方法名

### 2.1 什么是符号化

未符号化的栈里，全是 `0x1046d1134` 这样的地址。符号化就是把这些地址翻译成 `-[ViewController function9] + 36956 (ViewController.m:88)` 这样可读的方法名和行号。

```
┌──────────────────────────────────────────────────────────┐
│              符号化前后对比                              │
│                                                          │
│  符号化前：                                              │
│  DemoApp  0x1046d105c 0x1046c8000 + 36956               │
│                                                          │
│                    │ 符号化                              │
│                    ▼                                     │
│  符号化后：                                              │
│  DemoApp  0x1046d105c -[ViewController function9]        │
│                       + 36956 (ViewController.m:88)      │
│                                                          │
│  关键信息：类名 + 方法名 + 源文件 + 行号                  │
└──────────────────────────────────────────────────────────┘
```

### 2.2 符号化的两个前提

符号化需要两样东西：

```
┌──────────────────────────────────────────────────────────┐
│              符号化的前提                                │
│                                                          │
│  ① dSYM 文件                                             │
│     位置：Archive → 选中 App → show in finder →           │
│           显示包内容 → dSYMs → xxx.app.dSYM               │
│                                                          │
│  ② 崩溃日志与 dSYM 必须一一对应                          │
│     判定标准：UUID 相同                                  │
│                                                          │
│  ⚠️ UUID 是 build 级别的，每次构建都可能不同               │
│     用错 dSYM，符号化结果全是错的                         │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：UUID 校验是符号化里最容易翻车的一步。一次归档对应一个 UUID，代码改一行重新归档，UUID 就变了。**必须建立「归档包 → dSYM → 版本」的对应关系并长期保存**，否则线上崩溃拿到手，却找不到对应的符号文件，等于瞎子摸象。我们后来把每次归档的 dSYM 自动上传到内部符号库，按「版本 + build 号 + UUID」三元组索引。

### 2.3 校验 UUID 是否匹配

从崩溃日志取 UUID：

```bash
grep "DemoApp arm" *.crash
# 输出：
# 0x1046c8000 - 0x1046d3fff DemoApp arm64
# <1033c07aba8b3895bd20eb85e761bb49> /var/containers/...
```

从 dSYM 取 UUID：

```bash
dwarfdump --uuid DemoApp.app.dSYM/Contents/Resources/DWARF/DemoApp
# 输出：
# UUID: 1033C07A-BA8B-3895-BD20-EB85E761BB49 (arm64) DemoApp.app.dSYM/...
```

```
┌──────────────────────────────────────────────────────────┐
│              UUID 校验示意                              │
│                                                          │
│  崩溃日志 UUID：1033c07aba8b3895bd20eb85e761bb49         │
│  dSYM     UUID：1033C07A-BA8B-3895-BD20-EB85E761BB49     │
│                       │                                 │
│                       ▼ 去掉横线、忽略大小写后比对        │
│              完全一致 ✅ 可以符号化                       │
│                                                          │
│  若不一致 ❌ → 说明 dSYM 与崩溃包不匹配，必须重新找对应文件 │
└──────────────────────────────────────────────────────────┘
```

### 2.4 手动符号化

用系统自带的 `symbolicatecrash` 工具：

```bash
# ① 导出开发者目录
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer

# ② 找到 symbolicatecrash 的位置（可能有多个）
find /Applications/Xcode.app/ -name symbolicatecrash

# ③ 拷贝 SharedFrameworks 里那份到当前目录
cp /Applications/Xcode.app/Contents/SharedFrameworks/DVTFoundation.framework/\
Versions/A/Resources/symbolicatecrash ./

# ④ 执行符号化
./symbolicatecrash DemoApp-2018-08-10-174331.crash DemoApp.app.dSYM > a.log
```

符号化后的结果：

```
Last Exception Backtrace:
0   CoreFoundation    0x18308ad8c __exceptionPreprocess + 228
1   libobjc.A.dylib   0x1822445ec objc_exception_throw + 55
2   CoreFoundation    0x183023750 _CFThrowFormattedException + 111
3   CoreFoundation    0x182f5705c -[__NSArrayM insertObject:atIndex:] + 1411
4   DemoApp           0x1046d105c -[ViewController function9] + 36956 (ViewController.m:88)
5   UIKit             0x18cdf964c -[UIApplication sendAction:to:from:forEvent:] + 95
...
```

```
┌──────────────────────────────────────────────────────────┐
│              symbolicatecrash 工作流                    │
│                                                          │
│  ┌──────────┐   ┌──────────┐                            │
│  │ .crash   │   │ .dSYM    │                            │
│  │ (地址)   │   │ (符号表)  │                            │
│  └────┬─────┘   └────┬─────┘                            │
│       └────────┬─────┘                                  │
│                ▼                                        │
│       symbolicatecrash                                  │
│                │                                        │
│                ▼                                        │
│       a.log（可读的符号化崩溃日志）                      │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：手动符号化只适合「偶尔分析一两个崩溃」。真要做稳定性体系，必须把这一步自动化——后台服务拿到崩溃日志，按 UUID 找到对应 dSYM，批量符号化入库。手工操作既慢又容易出错，规模化之后完全不可行。

### 2.5 借助 Xcode 自动符号化

如果崩溃包是通过本机 Xcode 归档导出的、本机还保留着 dSYM，那么把崩溃文件直接拖进 Xcode 的 Devices Logs，它会自动解析：

```
┌──────────────────────────────────────────────────────────┐
│              Xcode 自动符号化条件                        │
│                                                          │
│  条件①：IPA 是用本机 Xcode Archive 导出的                │
│  条件②：本机保留了对应的 dSYM                            │
│                                                          │
│  操作：把 .crash 拖到 Xcode → Devices Logs → 自动解析     │
│                                                          │
│  局限：只适合本地调试，无法处理海量线上崩溃               │
└──────────────────────────────────────────────────────────┘
```

---

## 第三章：bitcode——最隐蔽的坑

### 3.1 问题现象

归档时如果开启了 bitcode，安装后的二进制产生的崩溃**可能无法符号化**。

```
┌──────────────────────────────────────────────────────────┐
│              bitcode 导致的符号化失败                    │
│                                                          │
│  归档时开启 bitcode                                      │
│         │                                                │
│         ▼                                                │
│  上传给平台的是「中间码」，不是最终机器码                 │
│         │                                                │
│         ▼                                                │
│  平台按不同架构生成最终二进制                            │
│         │                                                │
│         ▼                                                │
│  本地归档的 dSYM 与平台最终二进制的 UUID 对不上           │
│         │                                                │
│         ▼                                                │
│  ❌ 用本地 dSYM 符号化失败                                │
└──────────────────────────────────────────────────────────┘
```

原因：bitcode 只是中间表示，最终机器码由平台按设备架构重新生成，因此 dSYM 也必须以平台生成的为准。

### 3.2 两种处理方式

```
┌──────────────────────────────────────────────────────────┐
│              bitcode 的两种处理方式                      │
│                                                          │
│  方式一：归档时关闭 bitcode                              │
│  ┌────────────────────────────────────────────┐          │
│  │ 优点：本地 dSYM 直接可用，链路简单          │          │
│  │ 缺点：失去 bitcode 带来的体积优化           │          │
│  └────────────────────────────────────────────┘          │
│                                                          │
│  方式二：保持 bitcode，从平台下载 dSYM                   │
│  ┌────────────────────────────────────────────┐          │
│  │ 优点：保留 bitcode 优化                    │          │
│  │ 缺点：多一步下载 dSYM 的流程，容易漏        │          │
│  └────────────────────────────────────────────┘          │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：如果团队选择了 bitcode，一定要把「下载平台 dSYM」固化进发布流程——比如归档脚本自动拉取，而不是靠人记得手动下载。我见过太多次「符号化失败，查了半天发现是忘了下 dSYM」。流程化的本质，就是把「靠人记得」变成「靠机器保证」。

### 3.3 从平台下载 dSYM

```
Xcode → Window → Organizer → Archives
     → 选中归档 → Download Debug Symbols
     → 下载后得到与线上二进制匹配的 dSYM
```

```
┌──────────────────────────────────────────────────────────┐
│              bitcode 发布流程                            │
│                                                          │
│  Archive(开bitcode) → Upload → 平台生成各架构二进制       │
│         │                              │                 │
│         │                              ▼                 │
│         │                        Download dSYM           │
│         │                              │                 │
│         └──────────────┬───────────────┘                 │
│                        ▼                                 │
│              用下载回来的 dSYM 符号化                     │
└──────────────────────────────────────────────────────────┘
```

---

## 第四章：自研工具的架构设计

前面讲的是「如何理解和分析崩溃」，现在进入「如何自己采集崩溃」。

### 4.1 整体架构

```
┌──────────────────────────────────────────────────────────┐
│              自研崩溃工具架构                            │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │                  采集层 (Capture)                │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐       │    │
│  │  │信号捕获   │  │NSException│  │上下文信息│       │    │
│  │  │SIGSEGV等  │  │捕获       │  │设备/版本  │       │    │
│  │  └──────────┘  └──────────┘  └──────────┘       │    │
│  └───────────────────────┬──────────────────────────┘    │
│                          ▼                              │
│  ┌──────────────────────────────────────────────────┐    │
│  │                  落盘层 (Storage)                │    │
│  │  写入本地文件 → 下次启动读取上报                  │    │
│  └───────────────────────┬──────────────────────────┘    │
│                          ▼                              │
│  ┌──────────────────────────────────────────────────┐    │
│  │                  上报层 (Report)                  │    │
│  │  批量上报 → 服务端符号化 → 入库聚合               │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

### 4.2 采集层：信号捕获

崩溃主要分两类：Objective-C 异常（NSException）和底层信号（SIGSEGV、SIGABRT 等）。

```
┌──────────────────────────────────────────────────────────┐
│              两类崩溃的捕获方式                          │
│                                                          │
│  NSException：                                           │
│    NSSetUncaughtExceptionHandler() 注册回调函数          │
│    回调里拿到异常对象、原因、调用栈                       │
│                                                          │
│  Signal（SIGSEGV/SIGBUS/SIGABRT/SIGFPE/SIGILL）：         │
│    sigaction() 注册信号处理函数                          │
│    回调里拿到信号编号，手动回溯栈                         │
│                                                          │
│  注意：信号处理函数里只能用「异步信号安全」的 API         │
└──────────────────────────────────────────────────────────┘
```

捕获代码：

```objc
/// 崩溃捕获器
@interface CrashCapture : NSObject
+ (instancetype)shared;
- (void)install;
@end

@implementation CrashCapture

static void UncaughtExceptionHandler(NSException *exception) {
    // ① 收集异常信息
    NSArray *stackSymbols = [exception callStackSymbols];
    NSString *reason = [exception reason];
    NSString *name = [exception name];

    // ② 组装崩溃报告
    NSMutableDictionary *report = [NSMutableDictionary dictionary];
    report[@"type"] = @"NSException";
    report[@"name"] = name ?: @"";
    report[@"reason"] = reason ?: @"";
    report[@"stack"] = stackSymbols ?: @[];
    report[@"timestamp"] = @([[NSDate date] timeIntervalSince1970]);

    // ③ 同步落盘（信号回调里不能做复杂操作）
    [CrashStorage writeReport:report];
}

static void SignalHandler(int signalCode) {
    // 信号处理函数：只能用 async-signal-safe 的操作
    // 这里简化处理，实际需手动回溯栈并写入文件
    int fd = open("/path/to/crash.flag", O_WRONLY | O_CREAT, 0644);
    if (fd >= 0) {
        write(fd, &signalCode, sizeof(signalCode));
        close(fd);
    }
}

+ (instancetype)shared {
    static CrashCapture *instance = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{ instance = [[CrashCapture alloc] init]; });
    return instance;
}

- (void)install {
    // 注册 NSException 捕获
    NSSetUncaughtExceptionHandler(&UncaughtExceptionHandler);

    // 注册信号捕获
    struct sigaction action;
    sigemptyset(&action.sa_mask);
    action.sa_flags = SA_SIGINFO;
    action.sa_sigaction = (void (*)(int, siginfo_t *, void *))SignalHandler;

    int signals[] = {SIGSEGV, SIGBUS, SIGABRT, SIGFPE, SIGILL};
    for (int i = 0; i < sizeof(signals)/sizeof(signals[0]); i++) {
        sigaction(signals[i], &action, NULL);
    }
}

@end
```

**我的提醒**：信号处理函数里**绝对不能**调用 `NSLog`、分配 Objective-C 对象、加各种锁——这些都不是异步信号安全的，在崩溃现场这样做大概率会导致二次崩溃或死锁。信号回调里只做最原始的系统调用（`open`/`write`/`close`），把复杂逻辑留到下次启动再处理。这是写崩溃捕获器的第一铁律。

### 4.3 落盘层

```objc
/// 落盘层：把崩溃报告写入本地文件
@interface CrashStorage : NSObject
+ (void)writeReport:(NSDictionary *)report;
+ (NSArray<NSDictionary *> *)loadPendingReports;
+ (void)clearReports;
@end

@implementation CrashStorage

+ (NSString *)reportDirectory {
    NSString *dir = [NSSearchPathForDirectoriesInDomains(
        NSCachesDirectory, NSUserDomainMask, YES).firstObject
        stringByAppendingPathComponent:@"crash_reports"];
    [[NSFileManager defaultManager] createDirectoryAtPath:dir
                              withIntermediateDirectories:YES
                                               attributes:nil
                                                    error:nil];
    return dir;
}

+ (void)writeReport:(NSDictionary *)report {
    // 用文件名时间戳保证唯一
    NSString *name = [NSString stringWithFormat:@"crash_%.0f.plist",
                      [[NSDate date] timeIntervalSince1970]];
    NSString *path = [[self reportDirectory] stringByAppendingPathComponent:name];
    [report writeToFile:path atomically:YES];
}

+ (NSArray<NSDictionary *> *)loadPendingReports {
    NSArray *files = [[NSFileManager defaultManager]
                      contentsOfDirectoryAtPath:[self reportDirectory] error:nil];
    NSMutableArray *reports = [NSMutableArray array];
    for (NSString *file in files) {
        NSDictionary *report = [NSDictionary dictionaryWithContentsOfFile:
                                [[self reportDirectory] stringByAppendingPathComponent:file]];
        if (report) { [reports addObject:report]; }
    }
    return reports;
}

+ (void)clearReports {
    // 上报成功后清空
}

@end
```

```
┌──────────────────────────────────────────────────────────┐
│              崩溃报告的生命周期                          │
│                                                          │
│  崩溃发生 ─▶ 写入本地缓存目录                            │
│                │                                         │
│                │ 下次启动                                │
│                ▼                                         │
│  读取待上报报告 ─▶ 网络上报 ─▶ 成功后清空本地文件         │
│                │                                         │
│                └─ 失败则保留，下次继续重试                │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：为什么不在崩溃现场直接上报？因为崩溃发生时进程随时会终止，网络请求根本来不及完成。**「崩溃时落盘、下次启动上报」是所有崩溃收集工具的通用范式。** 落盘要尽量简单可靠（plist 或原始文本），上报可以慢慢来。

### 4.4 上报层

```objc
/// 上报层：启动时把待上报的崩溃发出去
@interface CrashReporter : NSObject
+ (void)reportPendingCrashesIfNeeded;
@end

@implementation CrashReporter

+ (void)reportPendingCrashesIfNeeded {
    NSArray *reports = [CrashStorage loadPendingReports];
    if (reports.count == 0) { return; }

    // 组装上报数据：附加上设备、版本等上下文
    NSMutableArray *payload = [NSMutableArray array];
    for (NSDictionary *report in reports) {
        NSMutableDictionary *item = [report mutableCopy];
        item[@"appVersion"] = [[NSBundle mainBundle]
                               objectForInfoDictionaryKey:@"CFBundleShortVersionString"];
        item[@"buildNumber"] = [[NSBundle mainBundle]
                                objectForInfoDictionaryKey:@"CFBundleVersion"];
        item[@"osVersion"] = [[UIDevice currentDevice] systemVersion];
        item[@"deviceModel"] = [[UIDevice currentDevice] model];
        [payload addObject:item];
    }

    // 批量上报到自建服务（示例地址）
    NSURL *url = [NSURL URLWithString:@"app://collect.example.com/crash"];
    // 实际用 NSURLSession 发起 POST...
    NSLog(@"report %lu crashes", (unsigned long)payload.count);

    // 上报成功后清空
    [CrashStorage clearReports];
}

@end
```

### 4.5 服务端符号化与聚合

```
┌──────────────────────────────────────────────────────────┐
│              服务端处理流程                              │
│                                                          │
│  接收崩溃 ─▶ 按 UUID 找 dSYM ─▶ 批量符号化 ─▶ 入库       │
│                │                                         │
│                └─ 找不到 dSYM 的进入「待符号化队列」      │
│                                                          │
│  入库后可按自定义维度聚合：                              │
│  • 按版本 / 机型 / 系统版本                              │
│  • 按业务模块（自己定义堆栈归类规则）                    │
│  • 按崩溃类型（SIGSEGV / NSException / ANR）             │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：自研最大的价值就在这一层——「按自己的维度聚合」。第三方看板的维度是固定的，而自建服务可以定义「这个堆栈属于哪个业务模块」「这是不是同一个根因」这类贴合自己业务的规则。崩溃分析从「看数据」变成「懂数据」，这才是定制化的意义。

---

## 第五章：落地与验收

### 5.1 落地顺序

```
┌──────────────────────────────────────────────────────────┐
│                自研崩溃工具落地路线                      │
│                                                          │
│  ① 先做「影子运行」                                      │
│     └─ 只采集落盘，不上报，对比第三方 SDK 的崩溃数量      │
│                    │                                     │
│                    ▼                                     │
│  ② 打通符号化链路                                        │
│     └─ dSYM 管理 + 服务端自动符号化，验证可读性           │
│                    │                                     │
│                    ▼                                     │
│  ③ 灰度上报                                              │
│     └─ 小比例用户开启自研上报，观察数据一致性             │
│                    │                                     │
│                    ▼                                     │
│  ④ 全量切换                                              │
│     └─ 自研为主，第三方降级为兜底对照                     │
│                    │                                     │
│                    ▼                                     │
│  ⑤ 下线第三方 SDK                                        │
│     └─ 验证两个版本数据一致后彻底移除                     │
└──────────────────────────────────────────────────────────┘
```

### 5.2 验收指标表

```
┌────────────────────────┬──────────────┬──────────────────┐
│ 验收项                 │ 达标标准     │ 验证方式         │
├────────────────────────┼──────────────┼──────────────────┤
│ 崩溃捕获率             │ ≥ 第三方 SDK │ 影子运行对比     │
│ 符号化成功率           │ > 95%        │ 抽样检查日志     │
│ 工具自身崩溃           │ 0            │ 灰度监控         │
│ 上报成功率             │ > 99%        │ 服务端统计       │
│ SDK 体积               │ < 第三方 1/3 │ 包体对比         │
│ 端到端时延             │ < 5 分钟     │ 崩溃→看板可查     │
└────────────────────────┴──────────────┴──────────────────┘
```

### 5.3 上线检查清单

```
┌──────────────────────────────────────────────────────────┐
│                上线检查清单                              │
│                                                          │
│  □ 信号回调里只用了 async-signal-safe 操作               │
│  □ 崩溃落盘采用「崩溃时写、启动时报」范式                │
│  □ dSYM 自动归档、按 UUID 可检索                        │
│  □ 服务端符号化链路已打通                                │
│  □ bitcode 场景的 dSYM 来源已确认并流程化                │
│  □ 影子运行数据与第三方对齐                              │
│  □ 灰度开关就绪，可随时回退                              │
│  □ 自定义聚合维度已定义并验证                            │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：影子运行阶段一定要够长，至少覆盖一两个完整版本。崩溃采集有个特点——很多崩溃只在特定机型、特定系统版本、特定用户路径下才出现。样本不够就切换，等于把稳定性体系建在沙子上。

---

## 第六章：常见坑与答疑

### 坑 1：崩溃捕获器和第三方 SDK 抢占 Handler

```
┌──────────────────────────────────────────────────────────┐
│ 症状：自研上线后，第三方 SDK 收不到崩溃了                 │
│ 原因：NSSetUncaughtExceptionHandler 是「后注册覆盖前者」  │
│ 后果：两套工具互相覆盖，数据缺失                         │
│ 解法：注册前先保存旧的 Handler，自己处理完再转发回去      │
└──────────────────────────────────────────────────────────┘
```

转发的实现要点：

```objc
static NSUncaughtExceptionHandler *previousHandler = NULL;

static void UncaughtExceptionHandler(NSException *exception) {
    // 先做自己的采集
    [CrashStorage writeReport:[self buildReportFrom:exception]];

    // 再转发给之前注册的 Handler（比如第三方 SDK）
    if (previousHandler) {
        previousHandler(exception);
    }
}

// 注册时保存旧 Handler
previousHandler = NSGetUncaughtExceptionHandler();
NSSetUncaughtExceptionHandler(&UncaughtExceptionHandler);
```

### 坑 2：崩溃日志里全是系统库，找不到自己代码

```
┌──────────────────────────────────────────────────────────┐
│ 症状：栈顶全是 libsystem / UIKit，看不到业务方法          │
│ 原因：崩溃发生在系统回调里，业务代码在栈的更深处          │
│ 后果：无法定位是哪个业务模块触发                         │
│ 解法：不要只看栈顶，往下扫，找第一个属于自己二进制的帧    │
└──────────────────────────────────────────────────────────┘
```

```
┌──────────────────────────────────────────────────────────┐
│              找「归属帧」的示意                          │
│                                                          │
│  #0  libsystem_kernel   __pthread_kill        ← 系统      │
│  #1  libsystem_c        abort                 ← 系统      │
│  #2  libobjc.A          objc_exception_throw  ← 系统      │
│  #3  CoreFoundation     -[__NSArrayM insert]  ← 系统      │
│  #4  DemoApp            -[FeedVC onTap]       ← ✅ 归属帧 │
│  #5  UIKit              sendAction            ← 系统      │
│                                                          │
│  规则：从栈顶往下，第一个地址落在自己二进制范围内的帧     │
└──────────────────────────────────────────────────────────┘
```

### 坑 3：dSYM 丢失或版本错配

```
┌──────────────────────────────────────────────────────────┐
│ 症状：符号化失败 / 符号化出来行号对不上                   │
│ 原因：归档时没保存 dSYM，或拿错版本的 dSYM                │
│ 后果：崩溃日志不可用                                     │
│ 解法：归档脚本自动备份 dSYM，按 UUID 索引入库             │
└──────────────────────────────────────────────────────────┘
```

### 坑 4：上报把崩溃前的用户行为丢了

```
┌──────────────────────────────────────────────────────────┐
│ 症状：知道崩了，但不知道用户当时点了什么                  │
│ 原因：只上报了崩溃栈，没带「面包屑」                      │
│ 后果：复现困难                                           │
│ 解法：维护一个环形缓冲区，记录最近 N 个用户操作事件      │
│      崩溃时一并带上                                       │
└──────────────────────────────────────────────────────────┘
```

面包屑的实现思路：

```objc
/// 面包屑：记录最近的用户操作，崩溃时一起上报
@interface BreadcrumbCollector : NSObject
/// 环形缓冲区容量
@property (nonatomic, assign) NSUInteger capacity;  // 默认 20
- (void)leave:(NSString *)event;   // 记录一个事件
- (NSArray *)recentEvents;         // 崩溃时取出
@end
```

**我的理解**：坑 4 是「从能看崩溃到能懂崩溃」的分水岭。光有堆栈，你只知道「崩在哪」；加上面包屑，你才知道「用户怎么走到那的」。很多诡异崩溃，都是靠面包屑还原出操作路径后才复现的。这个环形缓冲区实现成本很低，但回报极高。

---

## 结语

自研崩溃工具的本质，是把「崩溃数据」这件事的控制权拿回自己手里：

```
┌──────────────────────────────────────────────────────────┐
│                  核心要点回顾                            │
│                                                          │
│  ① 理解崩溃：异常类型 / 触发线程 / UUID                   │
│  ② 符号化：dSYM + UUID 匹配 + symbolicatecrash            │
│  ③ 避坑：bitcode 要下载平台 dSYM                          │
│  ④ 采集：崩溃落盘 + 下次启动上报                          │
│  ⑤ 定制：服务端按自己的维度聚合                          │
│                                                          │
│  铁律：崩溃工具自己绝不能崩                              │
└──────────────────────────────────────────────────────────┘
```

从「为什么不用第三方」到「怎么自己采集、符号化、聚合」，这条链路上的每一步都有坑：UUID 不匹配、bitcode 的 dSYM、信号回调的线程安全、影子运行的样本量……但走通之后，团队拥有的是一套完全可控的稳定性基础设施。

**我的理解**：稳定性建设没有「银弹」。自研崩溃工具只是地基，上面还要建崩溃分级、自动归因、版本对比、告警响应。但地基必须自己打——因为只有真正理解崩溃从产生到分析的全过程，你才能在出问题时知道该往哪里看，而不是只能干等第三方看板更新。

---

## 附：命令速查表

```
┌──────────────────────────────────────────────────────────┐
│                   命令速查表                             │
├────────────────────┬─────────────────────────────────────┤
│ 场景               │ 命令 / 做法                         │
├────────────────────┼─────────────────────────────────────┤
│ 取崩溃日志 UUID    │ grep "AppName arm" *.crash          │
│ 取 dSYM UUID       │ dwarfdump --uuid xxx.dSYM/...       │
│ 导出开发者目录     │ export DEVELOPER_DIR=...            │
│ 找符号化工具       │ find Xcode.app -name symbolicatecrash│
│ 手动符号化         │ ./symbolicatecrash xx.crash xx.dSYM │
│ 找同步的崩溃日志   │ ~/Library/Logs/CrashReporter/...    │
│ 下载平台 dSYM      │ Organizer → Download Debug Symbols  │
│ 注册异常捕获       │ NSSetUncaughtExceptionHandler       │
│ 注册信号捕获       │ sigaction                           │
└────────────────────┴─────────────────────────────────────┘
```
