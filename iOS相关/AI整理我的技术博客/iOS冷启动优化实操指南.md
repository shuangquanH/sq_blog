# iOS 冷启动优化：一张图看懂，一步步落地

**2019-06-06**

> 这篇博客不讲"冷启动很重要"这种正确的废话，而是回答三个问题：
> **时间花在哪了？用什么方法找到它？怎么改、改完怎么验证？**
>
> 全文配图解，每个优化手段都给出可运行代码和踩坑提示。你不需要记住所有 API，理解图就够了。

---

## 目录

- [一、先建立心智模型：冷启动到底发生了什么](#一先建立心智模型冷启动到底发生了什么)
- [二、治理框架：别一上来就改代码](#二治理框架别一上来就改代码)
- [三、实操一：启动项治理（收益最大）](#三实操一启动项治理收益最大)
- [四、实操二：优化 main() 之前](#四实操二优化-main-之前)
- [五、实操三：找到隐藏的耗时点](#五实操三找到隐藏的耗时点)
- [六、实操四：串行改并行](#六实操四串行改并行)
- [七、实操五：线上监控](#七实操五线上监控)
- [八、落地路线图与避坑清单](#八落地路线图与避坑清单)

---

## 一、先建立心智模型：冷启动到底发生了什么

### 1.1 一个生活化的类比

把 App 启动想象成**开一家餐厅迎客**：

```
顾客推门（点击图标）
   │
   ├─ 服务员开门、开灯、检查水电     ← T1：系统在准备"场地"
   │     （你插不上手，但场地越大越慢）
   │
   ├─ 厨师到位、备菜、摆餐具         ← T2：你的启动项在这里跑
   │     （可以决定哪些菜提前备、哪些等客人点了再做）
   │
   └─ 第一道菜端上桌，顾客能吃       ← T3：首屏内容真正可见
         （可以边做边等，不必等所有菜齐）
```

**关键洞察**：很多人以为"厨房准备好了"（`didFinishLaunching` 返回）就算启动完成，但顾客真正满意是"第一道菜上桌"（首屏可见）。中间那段等待，用户是能感觉到的。

### 1.2 完整时间轴（这张图最重要）

```
用户点击图标
     │
     ├────────────── T1 ──────────────┬────── T2 ──────┬────── T3 ──────┐
     │                                │                │                │
     ▼                                ▼                ▼                ▼
┌─────────┐  ┌──────────────────┐  ┌────────┐  ┌──────────────┐  ┌─────────┐
│  exec() │→ │      dyld        │→│ main() │→│didFinishLau..│→│ 首屏可见 │
│ 创建进程 │  │ 加载+链接+初始化  │  │        │  │  + 启动项    │  │ 定位/请求│
└─────────┘  └──────────────────┘  └────────┘  └──────────────┘  └─────────┘
     │              │                   │              │                │
     │         +load 在这里跑           │        你写的代码在这      渲染也在这
     │         C++ 静态对象             │
     │                                  │
   系统主导 ←──────────────────────────→ 你主导
```

**三段定义对照表**：

| 阶段 | 起点 → 终点 | 这段时间在干嘛 | 谁说了算 |
|:---:|:---|:---|:---:|
| **T1** | 点击图标 → `main()` | 系统把可执行文件搬进内存、dyld 把动态库链接起来、跑 `+load` | 系统为主，你能间接影响 |
| **T2** | `main()` → `didFinishLaunching` 返回 | `UIApplicationMain`、AppDelegate、你的启动项 | 你完全主导 |
| **T3** | `didFinishLaunching` 返回 → 首屏有内容 | 定位、网络请求、页面渲染 | 你完全主导 |

### 1.3 T1 内部到底发生了什么（展开看）

```
exec() 系统调用
     │
     ├─ ① 分配内存空间
     │
     ├─ ② 把 Mach-O 可执行文件加载进内存
     │       └─ 里面有：__TEXT（代码）、__DATA（数据）、符号表...
     │
     ├─ ③ 把 dyld（动态链接器）加载进内存
     │
     ├─ ④ dyld 递归加载所有依赖的动态库
     │       ├─ 主 App 依赖 A.framework
     │       ├─ A 又依赖 B.framework
     │       ├─ B 又依赖 C.framework  ← 递归！库越多越慢
     │       └─ ...
     │
     ├─ ⑤ Rebase（修正内部指针）
     │       因为 ASLR（地址随机化），每次启动地址都变，
     │       要把代码里的指针按随机偏移量修正一遍
     │
     ├─ ⑥ Bind（绑定外部符号）
     │       把"我要调用 printf"这种符号引用，
     │       查符号表找到真正的函数地址填进去
     │
     ├─ ⑦ Objc setup
     │       ├─ 注册所有 ObjC 类
     │       ├─ 把 category 的方法插进类的方法列表
     │       └─ 保证每个 selector 全局唯一
     │
     ├─ ⑧ Initializers
     │       ├─ 执行所有 +load
     │       ├─ 执行 C 的 constructor 函数
     │       └─ 创建 C++ 静态全局变量
     │
     └─ ⑨ 调用 main() → UIApplicationMain()
```

**从这张图能直接推出优化方向**：

| 你想减少什么 | 对应的动作 |
|:---|:---|
| 动态库加载时间 | 合并/删减动态库，避免依赖链过深 |
| Rebase / Bind 时间 | 减少类、方法、符号数量 |
| Objc setup 时间 | 删无用类和分类 |
| Initializers 时间 | 减少 `+load`、C++ 静态对象 |

---

## 二、治理框架：别一上来就改代码

很多人优化启动失败的原因是：**没有基线数据，改完不知道有没有效果，过两个版本又退回去了。**

正确的治理是三个目标同时推进：

```
        ┌─────────────────────────────────────┐
        │        冷启动治理 = 三件事           │
        └─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐     ┌─────────┐     ┌─────────┐
   │ 解决存量 │     │ 管控增量 │     │ 完善监控 │
   └─────────┘     └─────────┘     └─────────┘
   找到并修掉       用规范和代码      线上持续观测
   现在的瓶颈       约束新增任务      及时报警
        │               │               │
        ▼               ▼               ▼
   一次性的工作     长期机制           长期机制
   （本文第三-六节）  （本文第三节规范）  （本文第七节）
```

**我的理解**：这三个目标里，**管控增量最难但最重要**。因为一次性优化能砍掉 30% 的启动项，但如果每个版本新增 0.1s，三个版本就吃回去了。所以治理的重点不是"这次优化了多少"，而是"能不能保持在优化后的水平"。

**建议执行顺序**（按投入产出比）：

```
收益高、成本低 ──────────────────────────→ 收益高、成本高
     │                    │                      │
     ▼                    ▼                      ▼
①建立监控          ②梳理启动项分阶段        ④串行改并行
（先有数据）        （通常能推迟30%的任务）   （改造业务逻辑）
                    ③改造 +load               ⑤代码瘦身
                    （直接改善 T1）           （需逐项确认）
```

---

## 三、实操一：启动项治理（收益最大）

### 3.1 问题长什么样

一个迭代了几十个版本的 App，`didFinishLaunching` 通常长这样：

```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [CrashSDK start];           // 崩溃监控
    [AnalyticsSDK start];       // 统计
    [LocationManager start];    // 定位
    [NetworkConfig setup];      // 网络
    [PushSDK register];         // 推送
    [PaymentSDK init];          // 支付
    [MapSDK init];              // 地图
    [Router registerAll];       // 路由
    [ABTest setup];             // AB 测试
    [ImageCache config];        // 图片缓存
    ... // 还有二十几个
    return YES;
}
```

**三个问题一眼可见**：

```
┌──────────────────────────────────────────────┐
│ ① 全串行：一个没跑完，下一个不能开始          │
│    A → B → C → D → E → ...  总耗时 = 全部之和 │
├──────────────────────────────────────────────┤
│ ② 无优先级：Crash 监控和支付 SDK 排一起      │
│    其实支付可以等首屏出来再初始化             │
├──────────────────────────────────────────────┤
│ ③ 中心化：所有代码堆在一个文件               │
│    新增要改这个文件，模块间互相依赖           │
└──────────────────────────────────────────────┘
```

### 3.2 解法一：分阶段启动

**核心思想**：不是所有启动项都配在启动时立刻跑。按优先级分层，把可以等的往后挪。

```
改造前：所有任务挤在一条线上
    ┌────────────────────────────────────────────────────┐
    │ A  B  C  D  E  F  G  H  I  J  K  L  M  N  O  P ... │
    └────────────────────────────────────────────────────┘
                          全部在 didFinishLaunching 里

改造后：按优先级分到不同阶段
    阶段1（最早，不可延迟）：  ┌────┬────┐
                              │Crash│统计│     ← 晚了会丢数据
                              └────┴────┘
                                   ↓
    阶段2（didFinish 前段）： ┌────┬────┬────┐
                              │定位│网络│用户│   ← 首屏要用
                              └────┴────┴────┘
                                   ↓
    阶段3（首屏可见后）：      ┌────┬────┬────┬────┐
                              │支付│地图│配置│路由│  ← 可以等
                              └────┴────┴────┴────┘
```

**分类判断表**（照着这个表给每个启动项归类）：

| 类别 | 判断标准 | 典型任务 | 放到哪一阶段 |
|:---|:---|:---|:---|
| **不可延迟** | 延迟会丢数据 / 崩溃时抓不到 | Crash 监控、埋点基础配置 | 最早，甚至 `main` 前 |
| **需要较早** | 首屏功能依赖它 | 定位、网络层、用户信息 SDK | `didFinishLaunching` 前段 |
| **可以延迟** | 首屏不用，用户点了才用 | 支付 SDK、地图 SDK、分享、ABTest | 首屏可见后 |
| **按需加载** | 只有某个功能页才用 | 特定业务 SDK、扫一扫 | 进入该功能时再初始化 |

**我的理解**：实操中最容易出错的是第 4 类——很多 SDK 被"习惯性"放在启动时初始化，但实际上用户 90% 的情况下根本不会用到那个功能。把这类 SDK 改成**懒加载**（首次使用时初始化），收益往往比想象中大。

**效果参考**：梳理后通常能找出 **约 30% 的启动项可以推迟执行**。

### 3.3 解法二：自注册（解决中心化问题）

分阶段解决了"什么时候跑"，但还有一个问题：**这些启动项代码写在哪？**

```
方案 A：中心化管理（不推荐）
┌─────────────────────────────────────┐
│ StartupManager.m                    │
│   import ModuleA_Init               │
│   import ModuleB_Init               │
│   import ModuleC_Init               │  ← 所有模块都得 import 到这里
│   ...                               │     改一个模块要改这个文件
│   - startAll { [A init]; [B init]; } │
└─────────────────────────────────────┘
  问题：① 文件越来越臃肿  ② 模块间耦合  ③ 多个 App 复用时要重复实现

方案 B：自注册（推荐）
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  ModuleA.m   │  │  ModuleB.m   │  │  ModuleC.m   │
│ 自己声明：    │  │ 自己声明：    │  │ 自己声明：    │
│ "我在阶段2跑" │  │ "我在阶段3跑" │  │ "我在阶段1跑" │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ▼
              ┌────────────────────────┐
              │  启动器：到点按阶段取   │
              │  出来执行，不需要 import│
              └────────────────────────┘
```

**自注册的底层原理**（这是理解的关键）：

```
编译期                                    运行时
─────────────────────────              ─────────────────────────
 你写的代码：                            启动器：
 STARTUP_TASK("阶段A", func) {            getsectiondata() 找到
    ...                                   __DATA,__startup_tasks
 }                                        这块内存
      │                                          │
      ▼                                          ▼
 编译器把 {阶段key, 函数指针}              遍历这块内存，
 写进可执行文件的                          找出阶段key匹配的
 __DATA,__startup_tasks 段                 函数指针，调用它
      │                                          │
      └──────────────┬───────────────────────────┘
                     ▼
          ┌────────────────────────┐
          │  同一块"告示板"内存      │
          │ ┌────────┬──────────┐  │
          │ │ "阶段A" │ func指针  │  │  ← 每个启动项往板上贴一条
          │ │ "阶段A" │ func2指针 │  │
          │ │ "阶段B" │ func3指针 │  │
          │ └────────┴──────────┘  │
          └────────────────────────┘
```

**为什么用 `__DATA` 段？** 因为这块数据在 Mach-O 文件里是真实存在的，dyld 加载后就能访问，不依赖 Objective-C Runtime 初始化完成。这意味着它**能覆盖 `main()` 之前的阶段**——这是用普通单例、plist 配置做不到的。

### 3.4 完整可运行代码

**头文件：定义注册宏**

```objc
// StartupTask.h
#import <Foundation/Foundation.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef void (*StartupTaskFunction)(void);

// 一条"告示"：阶段 key + 函数指针
typedef struct {
    const char *stage;
    StartupTaskFunction func;
} StartupTaskEntry;

/**
 * 定义一个启动项并注册到指定阶段
 * 用法：
 *   STARTUP_TASK("StageBeforeHome", setupCrashMonitor) {
 *       // 初始化代码
 *   }
 */
#define STARTUP_TASK(stage, name) \
    static void name(void); \
    __attribute__((used, section("__DATA,__startup_tasks"))) \
    static StartupTaskEntry name##_entry = { stage, name }; \
    static void name(void)

@interface StartupTaskRunner : NSObject
+ (void)runTasksForStage:(const char *)stage;
@end

#ifdef __cplusplus
}
#endif
```

**实现：从内存段里取出来执行**

```objc
// StartupTask.m
#import "StartupTask.h"
#import <mach-o/getsect.h>

@implementation StartupTaskRunner

+ (void)runTasksForStage:(const char *)stage {
    unsigned long size = 0;
    // _mh_execute_header 是链接器提供的符号，指向主可执行文件
    StartupTaskEntry *data = (StartupTaskEntry *)getsectiondata(
        _mh_execute_header, "__DATA", "__startup_tasks", &size);
    if (!data || size == 0) return;

    size_t count = size / sizeof(StartupTaskEntry);
    for (size_t i = 0; i < count; i++) {
        if (data[i].func && strcmp(data[i].stage, stage) == 0) {
            data[i].func();   // 找到属于这个阶段的任务，执行
        }
    }
}

@end
```

**业务模块里使用**

```objc
// CrashMonitor.m —— 最早阶段
STARTUP_TASK("StageEarliest", setupCrashMonitor) {
    [CrashSDK startWithAppKey:@"xxx"];
}

// NetworkConfig.m —— 首屏前
STARTUP_TASK("StageBeforeHome", setupNetwork) {
    [NetworkConfig setup];
}

// PaymentSDK.m —— 首屏后（和上面写在不同的文件里，互不依赖）
STARTUP_TASK("StageAfterHome", setupPayment) {
    [PaymentSDK init];
}
```

**触发点**

```objc
- (BOOL)application:(UIApplication *)application
didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    [StartupTaskRunner runTasksForStage:"StageEarliest"];   // ① 最早的
    [StartupTaskRunner runTasksForStage:"StageBeforeHome"]; // ② 首屏前

    // 构建 window 和 rootViewController ...

    dispatch_async(dispatch_get_main_queue(), ^{
        [StartupTaskRunner runTasksForStage:"StageAfterHome"]; // ③ 首屏后
    });
    return YES;
}
```

### 3.5 我踩过的坑（这段比代码更重要）

```
┌────────────────────────────────────────────────────────────┐
│ 坑 1：静态库里的启动项"消失"                                 │
│ 现象：代码明明写了 STARTUP_TASK，运行时却取不到               │
│ 原因：静态库 .a 中未被显式引用的 .o 会被链接器 Dead Strip    │
│ 解法：OTHER_LDFLAGS 加 -force_load 或 -all_load 保留该库     │
├────────────────────────────────────────────────────────────┤
│ 坑 2：忘了 used 属性                                        │
│ 现象：Release 包里启动项丢失，Debug 包正常                   │
│ 原因：编译器优化时把"没人用"的静态变量优化掉了                │
│ 解法：__attribute__((used, section(...))) 中的 used 不能省    │
├────────────────────────────────────────────────────────────┤
│ 坑 3：结构体对齐导致取值错乱                                  │
│ 现象：读出来的 stage 是乱码                                   │
│ 原因：结构体在 32/64 位下对齐不同                             │
│ 解法：用固定宽度类型，编译期加 static_assert 校验 sizeof      │
├────────────────────────────────────────────────────────────┤
│ 坑 4：同一阶段内任务仍是串行的                                │
│ 现象：分了阶段但总时间没降多少                                │
│ 原因：阶段3里 10 个任务还是一个接一个跑                       │
│ 解法：对无依赖的任务用 dispatch_group 并发执行                │
└────────────────────────────────────────────────────────────┘
```

**管控增量的规范**（写进团队文档）：

```
新增启动项前必须回答三个问题：
  ① 它晚于首屏展示执行，会不会丢数据或崩？
     └─ 会 → 放 StageEarliest
  ② 首屏功能依赖它吗？
     └─ 依赖 → 放 StageBeforeHome
  ③ 都不满足 → 放 StageAfterHome，或者干脆改成懒加载

禁止事项：
  ✗ 不允许在 +load 里做耗时操作
  ✗ 不允许新增启动项时直接写进 didFinishLaunching
  ✗ 每新增一个启动项，必须在文档里登记分类和理由
```

---

## 四、实操二：优化 main() 之前

### 4.1 先看清楚这段时间和你有多大关系

```
main() 之前 = 系统说了算，你能做的只有"减少系统要干的活"

┌─────────────────────────────────────────────────────────────┐
│  你可以控制的因素                    你能做的动作             │
├─────────────────────────────────────────────────────────────┤
│  动态库的数量和依赖深度       →     合并/删除不必要的动态库   │
│  ObjC 类和方法的数量          →     删除无用代码              │
│  +load 的数量                 →     改成启动项延迟执行        │
│  C++ 静态对象的数量           →     改成懒加载                │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 代码瘦身：用差集找出无用方法

**原理图**：

```
┌─────────────────────────────────────┐
│  __TEXT,__objc_methname             │
│  「工程里定义的所有方法」             │  比如 50000 个
│    ┌───────────────────────────┐    │
│    │ A  B  C  D  E  F  G  H ... │    │
│    └───────────────────────────┘    │
└──────────────────┬──────────────────┘
                   │
                   │   取差集
                   │
┌──────────────────▼──────────────────┐
│  __DATA,__objc_selrefs              │
│  「运行时真正被引用的 selector」      │  比如 47000 个
│    ┌───────────────────────────┐    │
│    │ A  B  D  E  G  H ...      │    │
│    └───────────────────────────┘    │
└──────────────────┬──────────────────┘
                   │
                   ▼
              差集 = { C, F, ... }  ← 疑似无用，待人工确认
```

**可运行脚本**：

```python
# find_unused_selectors.py
import re
import subprocess
import sys

def dump_section(macho_path, seg, sect):
    out = subprocess.check_output(
        ["/usr/bin/otool", "-v", "-s", seg, sect, macho_path],
        text=True, errors="ignore")
    return out.splitlines()

def parse(lines):
    pat = re.compile(r"__TEXT:__objc_methname:(.+)")
    result = set()
    for line in lines:
        m = pat.search(line.strip())
        if m:
            result.add(m.group(1))
    return result

if __name__ == "__main__":
    macho = sys.argv[1]  # 必须是 Mach-O 可执行文件，不是 .app 目录
    all_methods = parse(dump_section(macho, "__TEXT", "__objc_methname"))
    used        = parse(dump_section(macho, "__DATA", "__objc_selrefs"))
    unused = sorted(all_methods - used)
    print(f"总方法 {len(all_methods)}，被引用 {len(used)}，疑似无用 {len(unused)}")
    for name in unused:
        print(name)
```

```bash
python3 find_unused_selectors.py \
  ~/Library/Developer/Xcode/DerivedData/xxx/Build/Products/Release-iphoneos/App.app/App
```

> ⚠️ **我的提醒**：这个脚本的输出是"疑似"，**绝对不能直接批量删除**。以下情况会误判：
> - `performSelector:@selector(foo)` — 字符串形式调用
> - `NSSelectorFromString(@"foo")` — 动态构造
> - KVC：`valueForKey:@"foo"`
> - JS / 脚本桥接调用的方法
>
> 删除前务必全局搜索方法名字符串，确认无任何动态调用。

### 4.3 改造 `+load`

```
改造前：                          改造后：
┌─────────────────────┐          ┌─────────────────────────────┐
│ + (void)load {      │          │ STARTUP_TASK("StageAfterHome",│
│   [self setupRouter];│   ───→  │ setupRouterTasks) {          │
│ }                   │          │   [Router setupRouter];      │
│                     │          │ }                            │
│ 在 Initializers 阶段│          │ 在首屏后执行，不阻塞启动      │
│ 一定会拖慢 T1       │          └─────────────────────────────┘
└─────────────────────┘
```

**判断标准**：这项工作在首屏展示前会被用到吗？不会 → 延迟。只有 Crash 监控这类"晚注册就丢数据"的才留在早期。

---

## 五、实操三：找到隐藏的耗时点

### 5.1 为什么必须靠工具

```
人眼读代码的局限：
  你看到：[UIImage imageNamed:@"xxx"]        ← 一行代码，看起来很快
  实际发生：磁盘 I/O → 数据解压 → 图片解码 → 缓存写入  ← 几毫秒到几十毫秒

  你看到：[NSKeyedUnarchiver unarchiveObjectWithData:data]
  实际发生：反射遍历所有属性 + 创建对象图  ← 可能几十毫秒
```

**结论**：耗时操作经常藏在看起来无害的一行代码里，必须靠工具采样。

### 5.2 Time Profiler 的工作原理

```
时间轴 ──────────────────────────────────────────────→
       ↑      ↑      ↑      ↑      ↑      ↑      ↑
采样点  ●      ●      ●      ●      ●      ●      ●   （每 1ms 采一次）

每个采样点记录当时主线程的调用栈：

采样1: main → didFinish → setupA → [NSKeyedUnarchiver unarchive]
采样2: main → didFinish → setupA → [NSKeyedUnarchiver unarchive]
采样3: main → didFinish → setupA → [NSKeyedUnarchiver unarchive]
采样4: main → didFinish → setupB → [UIImage imageNamed]
采样5: main → didFinish → setupB → [UIImage imageNamed]
采样6: main → didFinish → setupC → ...
采样7: main → didFinish → setupC → ...

统计：unarchive 出现在 3/7 个采样中 → 估算它占了约 43% 的时间
```

**操作步骤**：

```
1. Xcode → Cmd + I → 选 Time Profiler
2. 设备选真机，配置选 Release（Debug 会严重高估耗时）
3. 点录制 → 启动 App → 首屏稳定后停止
4. Call Tree 面板勾选：
   ✓ Hide System Libraries    （隐藏系统库，只看自己的代码）
   ✓ Invert Call Tree         （可选：按被调用者聚合）
5. 按 Self Weight 降序，看主线程上耗时最大的栈帧
```

> **我的理解**：Time Profiler 给的是**采样估算值**，不是精确计时。它适合找"哪块代码占了 10ms 以上"，不适合测单个函数的微秒级开销。要精确测某个方法，用 `CFAbsoluteTimeGetCurrent()` 手动打点。

### 5.3 火焰图怎么看（图解）

```
            ┌─────────────────────────────────────────────┐
            │  main()                         宽度=总耗时  │
            │┌────────────┬──────────────┬───────────────┐│
            ││ didFinish  │  layout      │  render       ││
            ││┌─────┬────┐│┌────────────┐│               ││
  栈顶 ↑    │││setupA│setupB│││ calcFrames││   平顶山！    ││
        │   │││┌────────┐││└────────────┘││  ┌─────────┐  ││
        │   ││││unarchive│││              ││  │ 宽且平  │  ││
  栈底 ↓    ││││└────────┘││              ││  └─────────┘  ││
            ││└─────┴────┘│└────────────┘│               ││
            │└────────────┴──────────────┴───────────────┘│
            └─────────────────────────────────────────────┘
                       横轴 = 消耗的时间 →
```

**读图口诀**：

| 看到的形状 | 含义 | 该做的事 |
|:---|:---|:---|
| **又宽又高的柱子** | 该函数调用栈整体耗时长 | 优先优化 |
| **平顶山**（顶部平坦且很宽） | 函数自身在烧 CPU，没有更深的子调用 | 最典型的瓶颈，重点看 |
| **细高的尖塔** | 调用栈深，但每层耗时少 | 通常不是瓶颈 |
| **很多窄条并列** | 任务多但每个都不长 | 考虑并发执行 |

**从火焰图里典型的三类优化**：

```
发现隐晦的耗时操作
  例：启动过程中 archive 了一张图片 → 改成直接读原图或延迟

推迟 & 减少 I/O
  例：动画图片组太多 → 减帧数、换小图、首次使用时再加载
  原理：磁盘 I/O 比内存操作慢 10~100 倍

推迟执行任务
  例：布局计算、对象创建 → 挪到首屏之后
```

---

## 六、实操四：串行改并行

### 6.1 用闪屏页"偷"时间

```
❌ 常见做法：先构建首页，再盖闪屏
时间轴：
  ├─ 构建首页 UI (0.2s) ─┬─ 显示闪屏 (1s) ─┬─ 用户看到首页 ─→
                          ↑                 ↑
                     用户在这里干等      其实闪屏可以提前显示

✅ 正确做法：闪屏先当 rootViewController
时间轴：
  ├─ 构建闪屏(极快) ─┬─ 闪屏展示中，同时后台构建首页 ─┬─ 切换 ─→
                      ↑                              ↑
                  用户立刻看到画面               首页已构建好
```

**代码**：

```objc
// 1. 闪屏先上，它只有一个 ImageView，构建几乎不耗时
SplashViewController *splash = [SplashViewController new];
self.window.rootViewController = splash;
[self.window makeKeyAndVisible];

// 2. 利用闪屏展示的时间构建首页
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    MainTabBarController *main = [MainTabBarController new];  // 耗时
    dispatch_async(dispatch_get_main_queue(), ^{
        self.window.rootViewController = main;
    });
});
```

> **关键点**：闪屏必须先成为 `rootViewController` 并且**可见**，否则这段并行不成立。如果你先构建首页再 present 闪屏，等于没优化。

### 6.2 缓存定位 + 预请求（收益最大的一处并行）

**串行的问题**：

```
优化前（串行）：
  ┌────────┐   ┌────────┐   ┌────────┐
  │ 定位   │ → │ 首页请求│ → │ 首页渲染│
  │ 300ms  │   │ 400ms  │   │ 100ms  │
  └────────┘   └────────┘   └────────┘
  总计 ≈ 800ms，三步占首页加载的大部分
```

**优化后（并行）**：

```
优化后：
                 ┌─────────────────────┐
                 │  用缓存坐标预请求    │
                 ├─ 读取上次定位 ──────┤
                 └─ 发起请求 ──────────┤
                                       │
  ┌────────┐                           ├──→ ┌──────┐
  │真实定位│ ──────────────────────────┘    │ 渲染 │
  │ 300ms  │    判断是否命中缓存              └──────┘
  └────────┘    ┌──────────────┐
                │ 命中 → 直接用 │  ← 省掉二次请求
                │ 未命中→重新请求│
                └──────────────┘

  命中时总计 ≈ 300ms（定位时间），节省约 40%
```

**决策流程图**：

```
              开始
               │
               ▼
      ┌────────────────┐
      │ 有缓存定位吗？  │
      └───┬────────┬───┘
          │是      │否
          ▼        ▼
   ┌─────────────┐  └──────→ 等真实定位 → 正常请求 → 渲染
   │立即用缓存请求│
   │同时启动真定位│
   └──────┬──────┘
          ▼
   ┌─────────────────┐
   │真实定位与缓存差 │
   │距 < 阈值？       │
   └───┬─────────┬───┘
       │是       │否
       ▼         ▼
 ┌──────────┐ ┌──────────────┐
 │用预请求数据│ │丢弃预请求数据 │
 │直接渲染   │ │用真实定位重请求│
 │(省一次请求)│ └──────────────┘
 └──────────┘
```

**代码**：

```objc
// ① 缓存定位立刻预请求
CLLocation *cached = [LocationCache lastLocation];
if (cached) {
    [HomeAPI prefetchWithLocation:cached.coordinate completion:^(HomeData *data) {
        self.prefetchedData = data;
    }];
}

// ② 同时启动真实定位
[LocationManager currentLocation:^(CLLocation *real) {
    if ([self cached:cached hitRealLocation:real]) {
        [self renderWithData:self.prefetchedData];   // 命中，直接用
    } else {
        [HomeAPI requestWithLocation:real.coordinate completion:^(HomeData *data) {
            [self renderWithData:data];              // 未命中，重新请求
        }];
    }
}];
```

> **我的提醒**：
> - 阈值要按业务定。本地生活、餐饮配送类场景几百米内可接受，地图导航类必须精确到米级。
> - 缓存太旧（比如几天前）就别用了，命中了反而返回错误数据。
> - 预请求失败要有兜底：真实定位回来后正常发请求，不能因为预请求挂了就卡住。

---

## 七、实操五：线上监控

### 7.1 为什么不能用 `main()` 当起点

```
起点选择的差异：

进程创建（exec）
     │
     ├── T1 前段：dyld 加载、Rebase/Bind、ObjC setup  ← 这段被漏掉了！
     │
     ├── +load 执行                                   ← 有人从这里开始算
     │
     ├── main()                                       ← 多数人从这里开始算
     │
     └── didFinishLaunching

实测数据（iPhone 7 Plus / iOS 12）：
  ┌─────────────────────────────────────────────┐
  │ 空白 App：进程创建比 +load 早 12ms，比 main 早 13ms │
  │ 复杂 App（线上）：进程创建比 +load 早 688ms         │
  │ 全机型全版本统计：差距可达 878ms                   │
  └─────────────────────────────────────────────┘

结论：用 +load 或 main 当起点，会系统性低估冷启动时间，
      在复杂 App 上误差可达几百毫秒，完全不可接受。
```

### 7.2 用 `sysctl` 取进程创建时间

```objc
#import <sys/sysctl.h>
#import <mach/mach.h>

+ (BOOL)processInfoForPID:(int)pid procInfo:(struct kinfo_proc *)procInfo {
    int cmd[4] = {CTL_KERN, KERN_PROC, KERN_PROC_PID, pid};
    size_t size = sizeof(*procInfo);
    return sysctl(cmd, sizeof(cmd) / sizeof(*cmd), procInfo, &size, NULL, 0) == 0;
}

+ (NSTimeInterval)processStartTime {
    struct kinfo_proc kProcInfo;
    if ([self processInfoForPID:[[NSProcessInfo processInfo] processIdentifier]
                       procInfo:&kProcInfo]) {
        return kProcInfo.kp_proc.p_un.__p_starttime.tv_sec * 1000.0
             + kProcInfo.kp_proc.p_un.__p_starttime.tv_usec / 1000.0;
    }
    NSAssert(NO, @"无法获取进程信息");
    return 0;
}
```

### 7.3 打点设计：记录时间点，不记录时间段

```
为什么记录"时间点"而不是"时间段"？

❌ 记录时间段的困境：
  ┌──────────┐         ┌──────────┐
  │ 任务A    │  异步空隙 │ 任务B    │
  └──────────┘         └──────────┘
  如果只记 A=100ms, B=200ms，
  你无法知道 A 结束到 B 开始之间那 150ms 空隙发生了什么

✅ 记录时间点的优势：
   t0=进程创建  t1=main  t2=didFinish开始  t3=请求发出  t4=请求回来  t5=首帧
   ├────────────┼────────┼─────────────────┼──────────┼────────┤
   任意两点可相减：t3-t1 = main到请求发出的时间
                   t5-t0 = 完整冷启动时间
   异步和多线程场景照样能算，因为时间点是有序的绝对坐标
```

**埋点位置建议**：

```
t0  进程创建           ← sysctl
t1  main() 执行
t2  didFinishLaunching 开始
t3  各启动阶段开始/结束
t4  首页请求发出
t5  首页请求返回
t6  首屏关键视图渲染完成  ← 终点
```

**统计口径**：用 **P90 / P95**，不要用平均值。平均值会被大量"后台快速唤醒"的样本稀释，看不出最差用户体验。

```
时长分布示意：
  样本数
    │        ▁▂▃▅▇▆▄▃▂▁
    │      ▂▄▆█▇▅▃▂▁
    │   ▁▂▄▆███▆▄▂▁
    └──────────────────────→ 时长
              ↑     ↑   ↑
             P50   P90  P95
    优化效果要看 P90/P95 有没有下降，而不是平均值
```

---

## 八、落地路线图与避坑清单

### 8.1 完整执行路线

```
第 1 步：建立监控
  └─ 没有基线数据，后面所有优化都无法证明有效

第 2 步：梳理启动项清单
  └─ 列出现有所有启动项，按四类优先级打标
  └─ 通常能发现约 30% 可以推迟

第 3 步：实现自注册机制
  └─ 用本文第三节的代码，把启动项搬到各自模块

第 4 步：改造 +load
  └─ 直接改善 T1，风险低

第 5 步：Time Profiler / 火焰图定位耗时点
  └─ 处理隐藏的 I/O 和构造开销

第 6 步：串行改并行
  └─ 闪屏页 + 缓存定位预请求

第 7 步：写规范文档
  └─ 管控增量，这是长期保持成果的关键
```

### 8.2 验收指标表

| 指标 | 优化前 | 目标 | 数据来源 |
|:---|:---:|:---:|:---|
| 冷启动总时长 P95 | 记录基线 | 下降 20%+ | 线上监控 t6-t0 |
| T1（进程创建 → main） | 记录基线 | 动态库数 / `+load` 数下降 | Mach-O 检查 + 打点 |
| T2（main → didFinish） | 记录基线 | 启动项数量下降 | 启动项清单 |
| T3（didFinish → 首屏） | 记录基线 | 并行化后下降 30%+ | 打点 t6-t3 |

### 8.3 避坑清单（血泪版）

```
□ 用 Debug 包测启动耗时          → 数据严重失真，必须用 Release
□ 优化前没记录基线               → 改完无法证明有效
□ 看平均值不看 P95                → 优化效果被噪声淹没
□ 代码瘦身脚本结果直接批量删除    → 动态调用的方法会被误删
□ 静态库启动项没加 -force_load    → 代码写了但运行时不执行
□ 闪屏页在首页构建后才显示         → 并行失效，白改
□ 缓存定位阈值设太大/缓存太旧     → 用户看到错误数据
□ 只做一次性优化不建规范          → 三个版本后打回原形
□ 所有启动项塞进同一个阶段        → 等于没分阶段
□ 阶段内任务全串行                → 分了阶段也要并发无依赖任务
```

---

## 九、最后一点理解

冷启动优化有个反直觉的地方：**大部分收益不来自"把代码写更快"，而来自"让代码晚点跑"和"让代码同时跑"。**

- 把支付 SDK 从启动时挪到首次使用 → 代码一行没改，启动快了。
- 把定位和请求从串行改成并行 → 总时间取最大值而不是求和。
- 把 `+load` 改成启动项 → 同一段代码，换个执行时机。

这也是为什么**规范和监控比优化技巧更重要**：技巧用一次就完了，规范能保证每个新版本都不破坏它。

> 冷启动性能不是一次项目，而是一项长期工程。每个版本新增 0.1s，三个版本就吃掉了你辛苦优化的全部成果。建立规范 + 持续监控，才是真正的解法。
