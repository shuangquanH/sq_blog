# iOS 绘图与重绘机制详解

**2019-12-01**

面向读者：具备 Objective-C 基础、希望系统掌握 UIView 绘制时机与 CoreGraphics 上下文机制的 iOS 工程师。本文从渲染管线讲到重绘触发，从 CALayer 讲到实时触摸绘图，并给出可直接复用的自定义 View 模板。

---

## 一、从一次屏幕刷新说起

当你在 App 里看到一个红色描边的多边形时，屏幕上其实发生了一连串精密的协作：你在代码里写下的 `CGContextAddLineToPoint` 只是把一条线段提交给了一个叫「图形上下文」的画布，随后系统把画布内容提交给渲染服务，渲染服务再把最终像素交给 GPU 显示。理解这条链路，是搞清楚「为什么我的 drawRect 没被调用」「为什么画面没刷新」的前提。

很多人把绘图和重绘混为一谈，其实它们是两件事：

- **绘图**：在一次绘制周期内，把几何描述（点、线、路径、文字、图片）转换成位图。
- **重绘**：当内容需要变化时，让系统重新发起一次绘制周期。

绘图发生在 `drawRect:` 里，而重绘的开关掌握在 `setNeedsDisplay` 手里。下面这张图给出整体分工。

```
┌──────────────────────────────────────────────────────────┐
│                        应用层                             │
│   自定义 UIView  ──重写──▶  drawRect:(CGRect)rect          │
│                                │                         │
│                     获取 CGContextRef 上下文               │
└────────────────────────────────┬─────────────────────────┘
                                 │ 提交绘制指令
┌────────────────────────────────▼─────────────────────────┐
│                     CoreGraphics / Quartz                │
│   CGPath ─▶ CGContext ─▶ 位图缓冲区 (Bitmap Context)       │
└────────────────────────────────┬─────────────────────────┘
                                 │ 作为 CALayer.contents
┌────────────────────────────────▼─────────────────────────┐
│                     CoreAnimation                        │
│   CALayer ─▶ 图层树 ─▶ 打包发送给 Render Server            │
└────────────────────────────────┬─────────────────────────┘
                                 │
┌────────────────────────────────▼─────────────────────────┐
│                          GPU                             │
│   合成图层 ─▶ 帧缓冲区 ─▶ 屏幕显示 (60/120 FPS)            │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：把这条链路记在脑子里，很多问题会迎刃而解。比如「我在 `viewDidLoad` 里拿到的 context 为什么画不出来」——因为那个时刻根本不在绘制周期里，系统没有为当前线程压入任何上下文。再比如「为什么改了 frame 画面没变」——因为改 frame 默认只触发布局，不触发重绘。

---

## 二、绘图体系的分层

iOS 提供两套绘图 API，理解它们的定位比记住函数名更重要。

### 2.1 UIKit 与 CoreGraphics

UIKit 是面向对象的高层封装：`UIColor`、`UIFont`、`UIBezierPath` 都是它的成员。CoreGraphics（也叫 Quartz 2D）是 C 语言底层框架，核心是 `CGContextRef`。两者关系如下。

```
┌────────────────────────────────────────────────────┐
│                    UIKit 高层                      │
│  UIBezierPath   UIColor   UIFont   UIImage         │
│       │            │         │        │           │
│       └────────────┴────┬────┴────────┘           │
│                         │ 内部转换                  │
└─────────────────────────┼──────────────────────────┘
                          │
┌─────────────────────────▼──────────────────────────┐
│                  CoreGraphics 底层                  │
│  CGPathRef  CGColorRef  CGFontRef  CGImageRef      │
│                         │                         │
│                  CGContextRef 绘制引擎              │
└─────────────────────────┬──────────────────────────┘
                          │
                    位图 / PDF / 打印机
```

UIKit 的 `UIBezierPath` 最终会转成 `CGPathRef` 交给上下文；`UIColor` 会转成 `CGColorRef`。所以你可以在 `drawRect:` 里混用两套 API，它们作用于同一个上下文。

### 2.2 一次绘制周期的完整时序

系统并不是每次 `drawRect:` 调用都重新开一块画布，而是由显示系统的 vsync 信号驱动。下图是一次典型的从触发到上屏的时序。

```
   时间轴 ───────────────────────────────────────────▶

   用户代码              RunLoop              渲染服务            GPU
      │                    │                     │                │
      │ setNeedsDisplay    │                     │                │
      ├───────────────────▶│                     │                │
      │  (标记 dirty)       │                     │                │
      │                    │  vsync 到来          │                │
      │                    │◀────────────────────│                │
      │                    │  开始布局/绘制         │                │
      │◀───────────────────┤                     │                │
      │ drawRect: 被调用    │                     │                │
      ├───────────────────▶│ 提交 layer.contents  │                │
      │                    ├────────────────────▶│                │
      │                    │                     │ 合成+上屏        │
      │                    │                     ├───────────────▶│
      │                    │                     │                │ 显示
```

**我的提醒**：`setNeedsDisplay` 只是「打标记」，不是「立即画」。即使你连续调用十次，通常也只会在下一个绘制周期合并成一次 `drawRect:`。这个特性天然帮你做了节流，但也意味着你不能在调用后立刻读取绘制结果。

---

## 三、drawRect: 方法基础

### 3.1 什么是 drawRect:

`drawRect:` 是 UIView 提供的一个回调，系统会在需要绘制这个视图时调用它。它的签名如下。

```objc
- (void)drawRect:(CGRect)rect {
    // Drawing code.
    // 在这里通过 UIGraphicsGetCurrentContext() 获取当前上下文并绘制
}
```

要点有三：

1. **它是 UIView 的方法**，想要自定义绘图，必须新建一个 UIView 的子类并重写它。
2. **参数 rect 是「需要重绘的脏区域」**，不是 view 的 bounds。当你用 `setNeedsDisplayInRect:` 局部刷新时，rect 只是其中一块。
3. **普通情况下它只会被调用一次**，除非被显式标记为需要重绘。

### 3.2 调用时机与控制器生命周期

很多人担心「控制器里的 View 会不会在我还没准备好数据时就开始画」。答案是不会。`drawRect:` 在 `loadView` 和 `viewDidLoad` 之后才被调用，因此你可以在控制器里先把数据赋给 View，再让它绘制。

```
┌───────────────────────────────────────────────────┐
│  UIViewController 生命周期                        │
│                                                   │
│   initWithNibName / init                          │
│          │                                        │
│          ▼                                        │
│   loadView ──创建 view 层级                        │
│          │                                        │
│          ▼                                        │
│   viewDidLoad ──设置数据、赋初值                    │
│          │                                        │
│          ▼                                        │
│   viewWillAppear                                   │
│          │                                        │
│          ▼                                        │
│   ┌────────────────────────────────────────┐      │
│   │  布局阶段 layoutSubviews               │      │
│   │  绘制阶段 drawRect:  ← 这里才真正画      │      │
│   └────────────────────────────────────────┘      │
│          │                                        │
│          ▼                                        │
│   viewDidAppear                                    │
└───────────────────────────────────────────────────┘
```

**我的理解**：正因为 `drawRect:` 晚于 `viewDidLoad`，一个很实用的模式是：在控制器里等数据请求回来后，给自定义 View 的 `dataModel` 赋值，并在 setter 里调用 `setNeedsDisplay`。这样 View 的绘制永远基于最新数据，而不需要重写初始化流程。

### 3.3 drawRect 的调用链全貌

把上一节和本节串起来，`drawRect:` 的触发路径可以归纳成下面这张图。

```
┌──────────────┐
│  View 初始化  │  initWithFrame / initWithCoder
└──────┬───────┘
       │ bounds.size 非 0 ?
       ├──── 否 ──▶ drawRect 不会被自动调用 ❌
       │
       └──── 是
             │
             ▼
┌──────────────────────┐
│  加入视图层级          │  addSubview
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  系统布局             │  layoutSubviews / sizeThatFits
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  标记需要显示         │  setNeedsDisplay
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  绘制周期到来         │  drawRect: 执行 ✅
└──────────────────────┘
```

---

## 四、图形上下文 CGContextRef

### 4.1 上下文是什么

`CGContextRef` 可以理解成一支「画笔 + 画布」的组合。它保存了当前的线宽、颜色、变换矩阵、裁剪区域等状态，你调用的每一个 `CGContextXXX` 函数都是在修改状态或往画布上画东西。

获取上下文的标准方式只有一种——在 `drawRect:` 里调用：

```objc
CGContextRef context = UIGraphicsGetCurrentContext();
```

**我的提醒**：离开 `drawRect:`（或 `drawInContext:`、UIGraphicsBeginImageContext 开启的上下文）后，`UIGraphicsGetCurrentContext()` 返回的可能是一个失效的引用（invalidate ref），用它绘制不会产生任何可见结果，甚至可能崩溃。这是新手最常踩的坑之一。

### 4.2 上下文栈与状态管理

上下文内部维护一个「图形状态栈」，可以用 `CGContextSaveGState` 和 `CGContextRestoreGState` 成对操作。这对于临时修改颜色、透明度、变换后再恢复非常有用。

```
┌─────────────────────────────────────────────┐
│            CGContext 状态栈                  │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │ 栈顶 当前状态                          │  │
│  │  线宽=1.0  颜色=red  变换=identity      │  │
│  └───────────────────────────────────────┘  │
│                  ▲                          │
│                  │ SaveGState 压栈           │
│  ┌───────────────────────────────────────┐  │
│  │ 栈底 先前状态                          │  │
│  │  线宽=2.0  颜色=blue 变换=scale(2)      │  │
│  └───────────────────────────────────────┘  │
│                                             │
│  RestoreGState 弹栈 → 恢复 blue / scale(2)   │
└─────────────────────────────────────────────┘
```

保存/恢复必须成对出现，否则栈不平衡，后续绘制状态会错乱。一个典型用法：

```objc
CGContextSaveGState(context);
CGContextSetAlpha(context, 0.5);
// 绘制半透明内容
CGContextRestoreGState(context);
// 后续绘制不受影响
```

### 4.3 坐标系与变换

CoreGraphics 默认的坐标原点在左下角，x 轴向右、y 轴向上；而 UIKit 的坐标系原点在左上角，y 轴向下。系统在 `drawRect:` 里已经帮你做了一次 y 轴翻转，所以你直接用 UIKit 习惯的坐标即可。

```
┌──────────────────────────┐        ┌──────────────────────────┐
│ CoreGraphics 原始坐标     │        │ UIKit drawRect 坐标       │
│ (0,H) ┌──────────┐ (W,H) │        │ (0,0) ┌──────────┐ (W,0) │
│       │    ↑y    │       │        │       │    ↓y    │       │
│       │    │     │       │  翻转   │       │    │     │       │
│       │    └─→x  │       │ ──────▶ │       │    └─→x  │       │
│ (0,0) └──────────┘ (W,0) │        │ (0,H) └──────────┘ (W,H) │
└──────────────────────────┘        └──────────────────────────┘
```

如果确实需要手动变换，可以用 `CGContextTranslateCTM`、`CGContextRotateCTM`、`CGContextScaleCTM`。记得变换也会影响后续所有绘制，配合 Save/Restore 使用。

---

## 五、完整绘制示例：逐行解析

下面给出一个绘制多边形的经典例子，并逐行拆解。

```objc
- (void)drawRect:(CGRect)rect {
    // Drawing code.
    // 获得处理的上下文
    CGContextRef context = UIGraphicsGetCurrentContext();
    // 设置线条样式
    CGContextSetLineCap(context, kCGLineCapSquare);
    // 设置线条粗细宽度
    CGContextSetLineWidth(context, 1.0);

    // 设置颜色
    CGContextSetRGBStrokeColor(context, 1.0, 0.0, 0.0, 1.0);
    // 开始一个起始路径
    CGContextBeginPath(context);
    // 起始点设置为(0,0)：注意这是上下文对应区域中的相对坐标
    CGContextMoveToPoint(context, 0, 0);
    // 设置下一个坐标点
    CGContextAddLineToPoint(context, 100, 100);
    // 设置下一个坐标点
    CGContextAddLineToPoint(context, 0, 150);
    // 设置下一个坐标点
    CGContextAddLineToPoint(context, 50, 180);
    // 连接上面定义的坐标点
    CGContextStrokePath(context);
}
```

### 5.1 绘制指令的状态机视角

这段代码本质上是一个「设置状态 → 构建路径 → 描边」的状态机。

```
┌──────────────────────────────────────────────────┐
│  步骤1 设置画笔状态                               │
│  ┌────────────────────────────────────────────┐  │
│  │ LineCap = kCGLineCapSquare                 │  │
│  │ LineWidth = 1.0                            │  │
│  │ StrokeColor = RGBA(1,0,0,1) 红色            │  │
│  └────────────────────────────────────────────┘  │
│                     │                            │
│                     ▼                            │
│  步骤2 构建路径 (Path 是独立对象，不是立即绘制)     │
│  ┌────────────────────────────────────────────┐  │
│  │ BeginPath → MoveTo(0,0) → AddLine(100,100) │  │
│  │           → AddLine(0,150) → AddLine(50,180)│ │
│  └────────────────────────────────────────────┘  │
│                     │                            │
│                     ▼                            │
│  步骤3 提交绘制                                   │
│  ┌────────────────────────────────────────────┐  │
│  │ StrokePath → 按当前状态把路径描到画布        │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

**我的理解**：`BeginPath` / `MoveTo` / `AddLineToPoint` 这几步只是「描述路线」，并不画任何东西；真正让像素出现的是最后一句 `StrokePath`。如果你写了路径却忘了 `StrokePath`（或 `FillPath`），画面会一片空白，而且编译器不会给任何警告。

### 5.2 路径的几何形状

把四个点连起来，实际画出的形状如下（注意最后一个点不会自动连回起点，除非你手动 `CGContextClosePath`）。

```
        (0,0)
          ●
           ╲
            ╲
             ╲
              ╲
               ● (100,100)
                ╲
                 ╲
                  ╲
                   ╲
          ●─────────● (50,180)
        (0,150)

    红色描边，线宽 1.0，线帽 square
```

### 5.3 关键参数逐条说明

| 函数 | 作用 | 易错点 |
|------|------|--------|
| `UIGraphicsGetCurrentContext` | 获取当前上下文 | 必须在绘制周期内调用 |
| `CGContextSetLineCap` | 设置线端点样式 | 只影响开放路径的两端 |
| `CGContextSetLineWidth` | 设置线宽（点为单位） | 太细在高清屏可能看不清 |
| `CGContextSetRGBStrokeColor` | 设置描边色，四参数 RGBA | 范围是 0.0~1.0，不是 0~255 |
| `CGContextBeginPath` | 开始新路径，清空旧路径 | 不调用会累加上一次的路径 |
| `CGContextMoveToPoint` | 移动画笔，不画线 |  Coordinate 是相对上下文的 |
| `CGContextAddLineToPoint` | 从当前点连线到新点 | 连续调用会串联 |
| `CGContextStrokePath` | 描边（只画轮廓） | 与 FillPath 别混用 |

**我的提醒**：`CGContextSetRGBStrokeColor` 的四个参数是 0.0~1.0 的浮点数。把 `255` 直接传进去只会得到一个被截断的白色/异常颜色。要把 0~255 转换，需除以 255.0。

---

## 六、重绘机制：setNeedsDisplay

### 6.1 为什么不能直接调用 drawRect:

苹果明确不建议直接调用 `drawRect:`。如果你强行手动 `[self drawRect:self.bounds]`，不会发生任何效果——因为那个时刻没有有效的上下文，系统也没有为你准备画布。即使能画出东西，也不会走正常的合成上屏流程。

正确做法是调用 UIView 的 `setNeedsDisplay`，由系统自动调度 `drawRect:`。

```
┌─────────────────┐          ┌─────────────────────────┐
│  你的代码         │          │  ❌ 直接调用 drawRect:   │
│                 │          │  - 无有效上下文          │
│  [view drawRect] ├─X───────▶│  - 无合成上屏            │
│                 │          │  - 结果不可见            │
└─────────────────┘          └─────────────────────────┘

┌─────────────────┐          ┌─────────────────────────┐
│  你的代码         │          │  ✅ setNeedsDisplay     │
│                 │          │  - 标记 dirty            │
│  [view setNeeds ─├─✓───────▶│  - 下个周期系统自动调用   │
│   Display]       │          │  - 正常合成上屏          │
└─────────────────┘          └─────────────────────────┘
```

### 6.2 setNeedsDisplay 的内部流程

```
┌──────────────────────────────────────────────────────┐
│  调用 [self setNeedsDisplay]                         │
│         │                                           │
│         ▼                                           │
│  ┌────────────────────────────────────────────────┐  │
│  │ 给 layer 打上 needsDisplay 标记 (setNeedsDisplay)│ │
│  │ 注意：此时不立即绘制                            │  │
│  └────────────────────┬───────────────────────────┘  │
│                       │                              │
│                       ▼                              │
│  ┌────────────────────────────────────────────────┐  │
│  │ 下一个 RunLoop / vsync 周期                     │  │
│  │ 系统检查标记 → 调用 display 流程                │  │
│  └────────────────────┬───────────────────────────┘  │
│                       │                              │
│                       ▼                              │
│  ┌────────────────────────────────────────────────┐  │
│  │ UIView 的 drawRect: 被调用                      │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**我的理解**：`setNeedsDisplay` 是一个「延迟合并」机制。如果你在一次触摸移动里连续调用它 60 次，系统只会安排一次重绘。这既是性能优化，也提醒我们：不要指望调用后立刻拿到绘制结果。

### 6.3 setNeedsDisplayInRect: 局部重绘

当只有视图的一小块区域变化时，可以用 `setNeedsDisplayInRect:` 只标记脏区域，减少绘制开销。

```objc
// 只重绘 (10, 10, 100, 100) 这块区域
[self setNeedsDisplayInRect:CGRectMake(10, 10, 100, 100)];
```

此时 `drawRect:` 收到的 `rect` 参数就是这块脏区域，你可以在 `drawRect:` 里判断并只绘制该区域，避免全量重绘。

```
┌─────────────────────────────────────┐
│ View bounds (整个视图)               │
│                                     │
│   ┌───────────────┐                 │
│   │ 脏区域 rect    │ ← 只重绘这块     │
│   │ (dirty)       │                 │
│   └───────────────┘                 │
│                                     │
│   其余区域沿用缓存，不参与绘制        │
└─────────────────────────────────────┘
```

**我的提醒**：`setNeedsDisplayInRect:` 有个前提条件——传入的 rect 不能是 CGRectZero。如果传了零区域，它什么也不会触发，而且没有报错，极难排查。

---

## 七、四种触发 drawRect 的方式

让 `drawRect:` 被调用的方式有四种，下面逐一展开并说明推荐程度。

### 7.1 方式一：初始化时设置 rect 大小（推荐）

如果在 UIView 初始化时没有设置 rect 大小，也就是 bounds 为 CGRectZero，那么 `drawRect:` 不会被自动调用。

```objc
// ✅ 正确：初始化时给出非零尺寸
CustomDrawView *view = [[CustomDrawView alloc] initWithFrame:CGRectMake(0, 0, 200, 200)];

// ❌ 错误：尺寸为 0，drawRect 不会自动调用
CustomDrawView *view = [[CustomDrawView alloc] initWithFrame:CGRectZero];
```

```
┌──────────────────────────────┐
│ initWithFrame:               │
│        │                     │
│        ▼                     │
│ bounds.size 是否非 0 ?        │
│    ┌───┴───┐                 │
│   是       否                │
│    │        │                │
│    ▼        ▼                │
│ drawRect   drawRect 不调用    │
│ 自动调用    (空白视图) ⚠️      │
└──────────────────────────────┘
```

### 7.2 方式二：sizeToFit / sizeThatFits（推荐）

`drawRect:` 在 `sizeThatFits` 之后被调用。因此可以先调用 `sizeToFit` 让系统计算出合适的 size，随后系统会自动调用 `drawRect:`。

```objc
[view sizeToFit];   // 内部调用 sizeThatFits，确定 bounds
// 之后系统自动调用 drawRect:
```

```
┌──────────────────────────────────────┐
│  调用 sizeToFit                      │
│         │                            │
│         ▼                            │
│  ┌────────────────────────────────┐  │
│  │ sizeThatFits: 计算合适尺寸       │  │
│  └───────────────┬────────────────┘  │
│                  │                    │
│                  ▼                    │
│  ┌────────────────────────────────┐  │
│  │ 更新 bounds                    │  │
│  └───────────────┬────────────────┘  │
│                  │                    │
│                  ▼                    │
│  ┌────────────────────────────────┐  │
│  │ 系统自动调用 drawRect:          │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
```

**我的理解**：方式一和方式二之所以被推荐，是因为它们符合系统的自然流程——尺寸确定后才绘制。而方式三、方式四属于「手动干预」，用不好容易引入性能问题或状态不一致。

### 7.3 方式三：contentMode = Redraw（不提倡）

把 `contentMode` 设为 `UIViewContentModeRedraw`，会在每次设置或更改 frame 的时候自动调用 `drawRect:`。

```objc
view.contentMode = UIViewContentModeRedraw;
view.frame = CGRectMake(0, 0, 300, 300);  // 触发重绘
```

```
┌──────────────────────────────────────────┐
│  contentMode = UIViewContentModeRedraw   │
│                                          │
│   设置 frame ──▶ 系统调用 drawRect:       │
│   更改 frame ──▶ 系统调用 drawRect:       │
│   更改 bounds ─▶ 系统调用 drawRect:       │
│                                          │
│   ⚠️ 每次 frame 变化都重绘，开销大         │
└──────────────────────────────────────────┘
```

为什么不提倡？因为 `Redraw` 模式下，任何 frame 的微小变化都会触发一次完整重绘。在动画场景里，frame 每帧都变，等于每帧都重绘，极易掉帧。大多数情况下用 `UIViewContentModeScaleAspectFit` 等缩放模式配合缓存位图更划算。

### 7.4 方式四：直接调用 setNeedsDisplay（不提倡）

直接调用 `setNeedsDisplay` 或 `setNeedsDisplayInRect:` 可以触发 `drawRect:`，但这种做法通常「不提倡」。这里的「不提倡」不是语法错误，而是提醒你：频繁手动调用会导致不必要的重绘。

```objc
[self setNeedsDisplay];                                  // 全量重绘
[self setNeedsDisplayInRect:CGRectMake(0, 0, 50, 50)];   // 局部重绘
```

```
┌──────────────────────────────────────────────┐
│         四种方式对比                          │
│                                              │
│  方式           推荐度   适用场景              │
│  ──────────────────────────────────────────  │
│  1. 设置 rect    ⭐⭐⭐    初始化，一劳永逸      │
│  2. sizeToFit    ⭐⭐⭐    尺寸内容自适应        │
│  3. Redraw       ⭐       仅在需要缩放重绘时    │
│  4. setNeeds...  ⭐⭐      数据变化时的显式刷新  │
└──────────────────────────────────────────────┘
```

**我的提醒**：这里的「不提倡」要结合语境理解。在实际业务里，「数据变化后调用 setNeedsDisplay」是最常用的模式，并不能算错误。真正的坑是「在 `layoutSubviews` 里无条件调用 setNeedsDisplay」——layout 可能被调用很多次，会造成重绘风暴。务必加条件判断。

---

## 八、UIView 绘图与 CALayer 绘图

### 8.1 UIView 绘图的限制

若使用 UIView 绘图，**只能在 `drawRect:` 方法中获取相应的 contextRef 并绘图**。在其他方法中获取将得到一个失效的 ref，不能用于画图。同时 `drawRect:` 不能手动显示调用，必须通过 `setNeedsDisplay` 或 `setNeedsDisplayInRect` 让系统自动调用。

```
┌───────────────────────────────────────────────┐
│              UIView 绘图规则                   │
│                                               │
│  ✅ drawRect: 内                              │
│     UIGraphicsGetCurrentContext() → 有效       │
│                                               │
│  ❌ init / viewDidLoad / touchesBegan 内        │
│     UIGraphicsGetCurrentContext() → 失效 ⚠️    │
│                                               │
│  ✅ 触发方式                                   │
│     setNeedsDisplay / setNeedsDisplayInRect    │
│                                               │
│  ❌ 直接 [view drawRect:] → 无效果              │
└───────────────────────────────────────────────┘
```

### 8.2 CALayer 绘图

UIView 本身不负责真正绘制，它把绘制任务委托给 backing layer（根层）。若使用 CALayer 绘图，有两种方式：

1. 在 `drawInContext:` 中绘制（类似 `drawRect:`）。
2. 在 layer 的 delegate 的对应方法（`drawLayer:inContext:`）中绘制。

同样也是通过调用 `setNeedsDisplay` 等间接调用以上方法。

```
┌──────────────────────────────────────────────┐
│                 UIView                       │
│  drawRect: ──┐                               │
│              │ 系统自动转交                    │
└──────────────┼───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│                CALayer                       │
│  ┌────────────────────────────────────────┐  │
│  │ 方式A: 重写 drawInContext:(CGContextRef)│ │
│  │ 方式B: delegate drawLayer:inContext:   │  │
│  └────────────────────────────────────────┘  │
│                  ▲                           │
│                  │ setNeedsDisplay 触发       │
└──────────────────────────────────────────────┘
```

一个 CALayer 自定义绘制的例子：

```objc
@interface CustomLayer : CALayer
@end

@implementation CustomLayer
- (void)drawInContext:(CGContextRef)ctx {
    CGContextSetFillColorWithColor(ctx, [UIColor redColor].CGColor);
    CGContextFillRect(ctx, CGRectMake(0, 0, 50, 50));
}
@end

// 使用
CustomLayer *layer = [CustomLayer layer];
layer.frame = CGRectMake(0, 0, 100, 100);
[layer setNeedsDisplay];   // 间接触发 drawInContext:
[self.view.layer addSublayer:layer];
```

### 8.3 UIView 与 CALayer 的关系

```
┌──────────────────────────────────────────────┐
│  UIView (响应事件，管理子视图)                 │
│  ┌────────────────────────────────────────┐  │
│  │  layer (负责绘制与动画)                  │  │
│  │  contents ← 位图缓存                    │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  UIView 是「管理者」，CALayer 是「执行者」       │
└──────────────────────────────────────────────┘
```

**我的理解**：记住「UIView 管交互，CALayer 管渲染」这句话，很多设计就清晰了。`drawRect:` 的本质是把 UIView 的绘制需求转交给它的 backing layer，layer 生成位图后存进 `contents`，再由渲染服务合成。理解这一点，就能明白为什么 CALayer 的动画不经过 UIView 却依然可见。

---

## 九、实时绘图：触摸事件驱动

### 9.1 为什么不能用 gestureRecognizer

需要特别注意：若要实时画图，不能使用 `gestureRecognizer`，只能使用 `touchesBegan` 等方法来调用 `setNeedsDisplay` 实时刷新屏幕。

原因如下：

- 手势识别器是「离散 + 延迟」的，它要等手势判定成功才回调，且回调频率不适合逐点绘制。
- `touchesBegan/Moved/Ended` 是「连续 + 高频」的，能在手指移动的每一帧拿到坐标。

```
┌───────────────────────────────────────────────┐
│         gestureRecognizer 方式 ❌             │
│                                               │
│  手指移动 ──▶ 手势判定(延迟) ──▶ 回调(低频)     │
│  结果：线条卡顿、不连续                        │
├───────────────────────────────────────────────┤
│         touchesBegan/Moved 方式 ✅            │
│                                               │
│  手指移动 ──▶ touchesMoved(高频) ──▶ 记录点     │
│           ──▶ setNeedsDisplay ──▶ 实时刷新      │
│  结果：线条流畅、连续                          │
└───────────────────────────────────────────────┘
```

### 9.2 触摸事件驱动绘制的完整流程

```
┌──────────────────────────────────────────────────┐
│  手指触摸屏幕                                     │
│         │                                        │
│         ▼                                        │
│  ┌────────────────────────────────────────────┐  │
│  │ touchesBegan: 记录起点                      │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│                 ▼                                 │
│  ┌────────────────────────────────────────────┐  │
│  │ touchesMoved: 持续记录坐标点                 │  │
│  │  加入 points 数组                           │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│                 ▼                                 │
│  ┌────────────────────────────────────────────┐  │
│  │ [self setNeedsDisplay] 标记重绘              │  │
│  └──────────────┬─────────────────────────────┘  │
│                 │                                 │
│                 ▼                                 │
│  ┌────────────────────────────────────────────┐  │
│  │ drawRect: 把 points 连成路径并描边           │  │
│  └────────────────────────────────────────────┘  │
│                 │                                 │
│                 ▼                                 │
│  ┌────────────────────────────────────────────┐  │
│  │ touchesEnded: 收尾，保存笔迹                 │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

### 9.3 可运行的涂鸦 View 示例

下面给出一个完整的实时涂鸦实现，直接在 `drawRect:` 里把点连成线。

```objc
@interface DrawBoardView : UIView
@property (nonatomic, strong) NSMutableArray<NSValue *> *points;
@end

@implementation DrawBoardView

- (instancetype)initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
        self.backgroundColor = [UIColor whiteColor];
        _points = [NSMutableArray array];
    }
    return self;
}

- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
    UITouch *touch = [touches anyObject];
    CGPoint p = [touch locationInView:self];
    [self.points addObject:[NSValue valueWithCGPoint:p]];
    [self setNeedsDisplay];
}

- (void)touchesMoved:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
    UITouch *touch = [touches anyObject];
    CGPoint p = [touch locationInView:self];
    [self.points addObject:[NSValue valueWithCGPoint:p]];
    [self setNeedsDisplay];
}

- (void)touchesEnded:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
    [self setNeedsDisplay];
}

- (void)drawRect:(CGRect)rect {
    CGContextRef ctx = UIGraphicsGetCurrentContext();
    CGContextSetLineWidth(ctx, 2.0);
    CGContextSetLineCap(ctx, kCGLineCapRound);
    CGContextSetStrokeColorWithColor(ctx, [UIColor blueColor].CGColor);

    if (self.points.count == 0) return;

    CGPoint first = [self.points[0] CGPointValue];
    CGContextMoveToPoint(ctx, first.x, first.y);
    for (NSValue *value in self.points) {
        CGPoint p = [value CGPointValue];
        CGContextAddLineToPoint(ctx, p.x, p.y);
    }
    CGContextStrokePath(ctx);
}

@end
```

**我的提醒**：这个朴素实现每来一个触摸点就 `setNeedsDisplay` 一次，会不断用「全量点数组」重画整条线，点数多时性能会下降。生产环境应改用「增量绘制到离屏 bitmap」或直接用 `CAShapeLayer` 更新 path，避免 O(n²) 的累积开销。

---

## 十、性能与优化

### 10.1 CPU 与 GPU 的分工

理解谁在干活，才能对症优化。

```
┌──────────────────────────────────────────────────┐
│                     CPU                          │
│  ┌────────────────────────────────────────────┐  │
│  │ drawRect: 中的绘制指令                       │  │
│  │ 布局计算 / 文本排版 / 路径构建                │  │
│  └──────────────────┬─────────────────────────┘  │
│                     │ 生成位图                    │
└─────────────────────┼────────────────────────────┘
                      │ layer.contents
┌─────────────────────▼────────────────────────────┐
│                     GPU                          │
│  ┌────────────────────────────────────────────┐  │
│  │ 图层合成 / 纹理采样 / 混合 / 显示             │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

`drawRect:` 里的 CoreGraphics 绘制主要跑在 CPU 上。计算量大、频繁重绘都会让 CPU 成为瓶颈。

### 10.2 离屏渲染的代价

某些效果（圆角 + 裁剪、阴影、蒙版、光栅化）会触发「离屏渲染」——GPU 需要先开一块临时缓冲区渲染，再合成回主屏，成本明显高于普通渲染。

```
┌──────────────────────────────────────────────┐
│  普通渲染                                     │
│  CPU位图 ──▶ GPU直接合成 ──▶ 屏幕  ✅ 快       │
├──────────────────────────────────────────────┤
│  离屏渲染                                     │
│  CPU位图 ──▶ GPU开临时缓冲区 ──▶ 再合成        │
│                    ──▶ 屏幕        ⚠️ 慢       │
│  触发条件：masksToBounds+cornerRadius, shadow, │
│           shouldRasterize, groupOpacity 等     │
└──────────────────────────────────────────────┘
```

**我的提醒**：在 `drawRect:` 里用 `CGContext` 画圆角矩形，通常比设置 `layer.cornerRadius + masksToBounds` 更可控——前者是一次 CPU 绘制，后者在列表滚动时可能反复触发离屏渲染。选型时要结合场景测量，不要凭感觉。

### 10.3 缓存位图，避免重复绘制

如果绘制结果不变，最好的优化是「画一次，缓存起来」。可以用 `UIGraphicsBeginImageContextWithOptions` 生成一张位图复用。

```
┌──────────────────────────────────────────────────┐
│  首次绘制                                         │
│  ┌────────────────────────────────────────────┐  │
│  │ UIGraphicsBeginImageContextWithOptions      │  │
│  │ → 在上下文里画好内容                         │  │
│  │ → UIGraphicsGetImageFromCurrentImageContext  │  │
│  │ → 存为 UIImage / CGImage 缓存                │  │
│  └──────────────────┬─────────────────────────┘  │
│                     │                             │
│  后续绘制             ▼                             │
│  ┌────────────────────────────────────────────┐  │
│  │ drawRect: 里直接 drawInRect 缓存的图片       │  │
│  │ 不再重新构建路径 → 快                        │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

```objc
- (UIImage *)cachedImage {
    static UIImage *cached = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        UIGraphicsBeginImageContextWithOptions(CGSizeMake(200, 200), NO, 0);
        CGContextRef ctx = UIGraphicsGetCurrentContext();
        CGContextSetFillColorWithColor(ctx, [UIColor redColor].CGColor);
        CGContextFillRect(ctx, CGRectMake(0, 0, 200, 200));
        cached = UIGraphicsGetImageFromCurrentImageContext();
        UIGraphicsEndImageContext();
    });
    return cached;
}
```

### 10.4 异步绘制思路

对于极其复杂的绘制，可以把绘制放到后台线程，生成图片后再回主线程显示。

```
┌──────────────────────────────────────────────────┐
│  主线程                    后台线程               │
│    │                          │                  │
│    │ 派发绘制任务              │                  │
│    ├─────────────────────────▶│                  │
│    │                          │ 生成 UIImage      │
│    │                          │ (离屏上下文)      │
│    │◀─────────────────────────┤                  │
│    │ 拿到图片                  │                  │
│    ▼                                             │
│  设置 layer.contents / 触发 setNeedsDisplay        │
│  注意：UI 操作必须回主线程                         │
└──────────────────────────────────────────────────┘
```

**我的提醒**：`UIGraphicsBeginImageContextWithOptions` 在后台线程是安全的（因为它创建独立上下文），但 `drawRect:` 内部、任何 UIKit 对象（如 `UIColor`、`UIFont`）的使用仍需注意线程安全。异步绘制的坑往往不在绘制本身，而在「画完后回主线程更新 UI」这一步。

---

## 十一、常见避坑清单

把上述关键约束整理成一张排查图，遇到「画不出来」时按图索骥。

```
┌──────────────────────────────────────────────────────┐
│          drawRect 不生效排查流程                       │
│                                                      │
│  Q1: View 的 bounds 是否为 0 ?                        │
│      是 ──▶ 给一个非零 frame  ⭐                       │
│      否 ──▶ 继续                                      │
│                                                      │
│  Q2: 是否在 drawRect 之外获取 context ?                │
│      是 ──▶ 移到 drawRect 内 / setNeedsDisplay ⭐      │
│      否 ──▶ 继续                                      │
│                                                      │
│  Q3: 是否手动调用了 drawRect: ?                        │
│      是 ──▶ 改成 setNeedsDisplay ⭐                    │
│      否 ──▶ 继续                                      │
│                                                      │
│  Q4: 构建路径后是否调用 Stroke/Fill ?                  │
│      否 ──▶ 补上 CGContextStrokePath ⭐                │
│      是 ──▶ 继续                                      │
│                                                      │
│  Q5: 是否期望局部刷新但传了 CGRectZero ?               │
│      是 ──▶ 传非零 rect ⭐                             │
│      否 ──▶ 检查颜色/线宽是否符合预期                  │
└──────────────────────────────────────────────────────┘
```

### 11.1 约束汇总表

| 编号 | 约束 | 原因 |
|------|------|------|
| 1 | UIView 初始化要设置 rect 大小 | 否则 drawRect 不被自动调用 |
| 2 | sizeThatFits 后 drawRect 被调用 | 可先 sizeToFit 确定尺寸 |
| 3 | contentMode=Redraw 每次 frame 变化重绘 | 开销大，不提倡 |
| 4 | setNeedsDisplay 要求 rect 非 0 | 零区域无效果 |
| 5 | 只能在 drawRect 内获取有效 context | 其他地方拿到的是失效 ref |
| 6 | drawRect 不能手动调用 | 无上下文，无效果 |
| 7 | 实时绘图用 touchesBegan 系列 | gestureRecognizer 不满足实时性 |
| 8 | CALayer 用 drawInContext 或 delegate | 与 UIView 绘图路径不同 |

---

## 十二、完整实战：自定义描边 View

把前面所有知识点整合进一个可复用的自定义 View。

```objc
// StrokeView.h
#import <UIKit/UIKit.h>

@interface StrokeView : UIView
@property (nonatomic, strong) NSArray<NSValue *> *points;
@property (nonatomic, strong) UIColor *strokeColor;
@property (nonatomic, assign) CGFloat lineWidth;
@end
```

```objc
// StrokeView.m
#import "StrokeView.h"

@implementation StrokeView

- (instancetype)initWithFrame:(CGRect)frame {
    self = [super initWithFrame:frame];
    if (self) {
        self.backgroundColor = [UIColor clearColor];
        self.opaque = NO;                 // 透明背景，避免多余绘制
        _strokeColor = [UIColor redColor];
        _lineWidth = 1.0;
    }
    return self;
}

- (void)setPoints:(NSArray<NSValue *> *)points {
    _points = [points copy];
    [self setNeedsDisplay];               // 数据变化 → 标记重绘
}

- (void)drawRect:(CGRect)rect {
    CGContextRef context = UIGraphicsGetCurrentContext();

    CGContextSetLineCap(context, kCGLineCapSquare);
    CGContextSetLineWidth(context, self.lineWidth);
    CGContextSetStrokeColorWithColor(context, self.strokeColor.CGColor);

    CGContextBeginPath(context);
    [self.points enumerateObjectsUsingBlock:^(NSValue *obj, NSUInteger idx, BOOL *stop) {
        CGPoint p = obj.CGPointValue;
        if (idx == 0) {
            CGContextMoveToPoint(context, p.x, p.y);
        } else {
            CGContextAddLineToPoint(context, p.x, p.y);
        }
    }];
    CGContextStrokePath(context);
}

@end
```

### 12.1 数据流全貌

```
┌──────────────────────────────────────────────────────┐
│  控制器                                              │
│  view.points = newPoints;                            │
│         │                                            │
│         ▼                                            │
│  ┌────────────────────────────────────────────────┐  │
│  │ setPoints: setter                              │  │
│  │  _points = [points copy];                       │  │
│  │  [self setNeedsDisplay]  ← 标记 dirty            │  │
│  └──────────────────┬─────────────────────────────┘  │
│                     │                                 │
│                     ▼                                 │
│  ┌────────────────────────────────────────────────┐  │
│  │ 下一个绘制周期                                   │  │
│  │  drawRect: 被调用                               │  │
│  │  获取 context → 设置状态 → 构建路径 → 描边        │  │
│  └──────────────────┬─────────────────────────────┘  │
│                     │                                 │
│                     ▼                                 │
│              layer.contents 更新 → 上屏                │
└──────────────────────────────────────────────────────┘
```

**我的理解**：把「数据赋值」和「触发重绘」封装在 setter 里，是 iOS 自定义 View 的最佳实践。调用方只需要 `view.points = xxx`，不必知道重绘机制的存在。这种封装让 View 的行为自洽，也降低了出错概率。

---

## 十三、总结与知识地图

绘图与重绘的核心可以浓缩成一张知识地图。

```
┌──────────────────────────────────────────────────────────┐
│                    绘图与重绘知识地图                       │
│                                                          │
│  ┌───────────────┐    ┌───────────────┐                  │
│  │ 绘图基础       │    │ 重绘机制       │                  │
│  │ • drawRect:   │    │ • setNeeds... │                  │
│  │ • CGContext   │    │ • 脏区域       │                  │
│  │ • 路径/状态   │    │ • contentMode │                  │
│  └───────┬───────┘    └───────┬───────┘                  │
│          │                    │                          │
│          └────────┬───────────┘                          │
│                   ▼                                      │
│  ┌──────────────────────────────────────────────────┐    │
│  │            底层支撑                                │    │
│  │  • UIView ↔ CALayer   • UIKit ↔ CoreGraphics      │    │
│  │  • 坐标系变换         • 上下文状态栈               │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │            进阶主题                                │    │
│  │  • 实时触摸绘图   • 位图缓存   • 异步绘制          │    │
│  │  • 离屏渲染优化   • 性能测量   • 避坑清单          │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

### 13.1 记住这几句话

1. **绘图只在 `drawRect:`（或 `drawInContext:`）里发生**，其他地方拿到的 context 是失效的。
2. **重绘由 `setNeedsDisplay` 触发**，不要直接调用 `drawRect:`。
3. **尺寸为 0 的 View 不会自动绘制**，初始化时给非零 frame 或用 `sizeToFit`。
4. **`CGContextSetRGBStrokeColor` 用 0.0~1.0**，不是 0~255。
5. **路径描述不等于绘制**，最后要有 `StrokePath` / `FillPath`。
6. **实时绘图用 `touchesBegan/Moved`**，不要用手势识别器。
7. **不变的内容要缓存**，别每帧都重画。

**我的提醒**：这套机制的复杂度集中在一堆「隐式规则」上——系统什么时候调用、上下文什么时候有效、哪些操作会触发重绘。把这些规则显性化地记在心里（或贴在开发位旁），排查绘制问题时能省下大量时间。遇到画不出来的情况，先按第十一节的排查图走一遍，80% 的问题都能定位。
