# Masonry 自动布局从入门到进阶

**2019-12-01**

面向读者：熟悉 UIKit、被纯代码 Auto Layout 语法折磨过的 iOS 工程师。本文从「为什么需要 Masonry」讲起，系统梳理 MASViewAttribute、参数类型、批量分布、优先级、复合属性，并给出完整实战与避坑清单。

---

## 一、为什么需要 Masonry

Auto Layout 是苹果官方的布局系统，它的核心思想是「用约束描述视图之间的关系」，而不是写死 frame。但原生的 `NSLayoutConstraint` API 极其冗长，创建一个简单的居中约束就要十几行代码。Masonry 是一个轻量级的 DSL 封装，用链式语法把这件事变得简洁可读。

```
┌──────────────────────────────────────────────────────────┐
│  三种布局方式对比                                         │
│                                                          │
│  ┌────────────────┬──────────────────────────────────┐  │
│  │ 方式           │ 特点                              │  │
│  ├────────────────┼──────────────────────────────────┤  │
│  │ frame 直接布局  │ 简单但难适配多屏幕，旋转需重算     │  │
│  │ Autoresizing   │ 只能处理相对父视图的简单伸缩        │  │
│  │ Auto Layout    │ 强大但原生 API 冗长                │  │
│  │ Masonry        │ Auto Layout 的链式语法封装，简洁   │  │
│  └────────────────┴──────────────────────────────────┘  │
│                                                          │
│  Masonry = Auto Layout 的能力 + 优雅的 DSL               │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：Masonry 不是另一套布局引擎，它最终生成的还是 `NSLayoutConstraint`，交给系统的 Auto Layout 引擎求解。所以「Auto Layout 的坑」（约束冲突、歧义、性能）Masonry 一个都不会少。理解这点很重要——Masonry 解决的是「写法繁琐」，不是「布局原理」。

---

## 二、Masonry 基础

### 2.1 分层架构

Masonry 的内部结构可以分三层理解。

```
┌──────────────────────────────────────────────────────┐
│  第1层：MASConstraintMaker (DSL 入口)                 │
│  mas_makeConstraints:^(MASConstraintMaker *make) {...}│
│  make.left / make.right / make.edges / make.size      │
└──────────────────────┬───────────────────────────────┘
                       │ 构建
┌──────────────────────▼───────────────────────────────┐
│  第2层：MASConstraint (链式描述)                      │
│  equalTo / lessThanOrEqualTo / offset / insets       │
│  priority / mas_equalTo / with / and                 │
└──────────────────────┬───────────────────────────────┘
                       │ 安装
┌──────────────────────▼───────────────────────────────┐
│  第3层：NSLayoutConstraint (系统原生)                 │
│  交给 Auto Layout 引擎求解                            │
└──────────────────────────────────────────────────────┘
```

### 2.2 三种约束方法

Masonry 提供三个添加约束的入口，用途不同。

```
┌──────────────────────────────────────────────────────┐
│  mas_makeConstraints      添加新约束 (最常用)          │
│  mas_updateConstraints    更新已存在的约束值           │
│  mas_remakeConstraints    移除旧约束并重新添加          │
│                                                      │
│  选择原则：                                           │
│  首次布局 → make                                      │
│  只改常量 → update                                    │
│  结构变化 → remake                                    │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：`mas_updateConstraints` 只能更新「常量值」（如 offset、insets），不能改变约束关系（如把 left 改成 right）。如果约束结构变了，必须用 `mas_remakeConstraints`，否则旧约束还在，会冲突。

### 2.3 基础使用完整示例

下面给出一个经典入门示例。

```objc
UIView *superview = self.view;

UIView *view1 = [[UIView alloc] init];
view1.translatesAutoresizingMaskIntoConstraints = NO;
view1.backgroundColor = [UIColor greenColor];
[superview addSubview:view1];

UIEdgeInsets padding = UIEdgeInsetsMake(10, 10, 10, 10);

[view1 mas_makeConstraints:^(MASConstraintMaker *make) {
    make.edges.equalTo(superview).with.insets(padding);
}];
```

这段代码做了什么：创建一个绿色 view，添加到父视图，然后让它四边都距离父视图 10 个点。

```
┌──────────────────────────────────────────────┐
│ superview                                    │
│  ┌────────────────────────────────────────┐  │
│  │  padding top = 10                      │  │
│  │  ┌──────────────────────────────────┐  │  │
│  │  │                                  │  │  │
│  │  │            view1 (绿色)           │  │  │
│  │  │                                  │  │  │
│  │  └──────────────────────────────────┘  │  │
│  │  padding bottom = 10                   │  │
│  └────────────────────────────────────────┘  │
│  left=10 ←→ right=10                        │
└──────────────────────────────────────────────┘
```

### 2.4 translatesAutoresizingMaskIntoConstraints

这行代码是新手最容易漏掉的：

```objc
view1.translatesAutoresizingMaskIntoConstraints = NO;
```

**必须设置为 NO**，否则系统会把 autoresizingMask 自动转换成约束，与 Masonry 添加的约束冲突，导致布局异常或控制台刷屏「Unable to simultaneously satisfy constraints」。

```
┌──────────────────────────────────────────────────┐
│  translatesAutoresizingMaskIntoConstraints        │
│                                                  │
│  YES (默认)                                       │
│   系统自动生成约束 ──┐                            │
│   Masonry 添加约束 ──┼──▶ 冲突 ⚠️                  │
│                                                  │
│  NO (必须设置)                                    │
│   系统不生成约束 ───┐                             │
│   Masonry 添加约束 ─┼──▶ 正常 ✅                   │
└──────────────────────────────────────────────────┘
```

**我的提醒**：用 Masonry 布局自定义 view 时，只要这个 view 不是从 storyboard/xib 加载的，就要手动把 `translatesAutoresizingMaskIntoConstraints` 设为 NO。不过 Masonry 的 `mas_makeConstraints` 内部其实会自动帮你设置，但显式写出来是很好的习惯，代码意图更清晰。

### 2.5 简化写法

如果 view1 是 superview 的子视图，可以省略 `equalTo(superview)`，直接写：

```objc
[view1 mas_makeConstraints:^(MASConstraintMaker *make) {
    make.edges.insets(padding);
}];
```

因为 Masonry 会默认把约束添加到最近的共同父视图（这里是 superview）。

```
┌──────────────────────────────────────────────┐
│  完整写法                      简化写法        │
│  make.edges.equalTo(superview)  make.edges   │
│      .with.insets(padding);      .insets(padding);│
│         │                            │       │
│         └────────── 等价 ─────────────┘       │
│  前提：view1 是 superview 的子视图              │
└──────────────────────────────────────────────┘
```

### 2.6 添加约束的时序

```
┌──────────────────────────────────────────────────┐
│  ① addSubview:                                   │
│         │                                        │
│         ▼                                        │
│  ② mas_makeConstraints: 描述约束                   │
│         │                                        │
│         ▼                                        │
│  ③ Masonry 生成 NSLayoutConstraint                │
│         │                                        │
│         ▼                                        │
│  ④ 安装到对应视图 (addConstraints)                 │
│         │                                        │
│         ▼                                        │
│  ⑤ layoutSubviews 时 Auto Layout 求解             │
│         │                                        │
│         ▼                                        │
│  ⑥ 得到最终 frame                                 │
└──────────────────────────────────────────────────┘
```

**我的提醒**：约束添加后不会立即生效，要等下一次布局周期（`layoutSubviews`）系统才求解出 frame。所以添加完约束后立刻读 `view.frame` 拿到的还是旧值（通常是 CGRectZero）。如果确实需要立即得到尺寸，调用 `layoutIfNeeded` 强制布局。

---

## 三、约束关系：equalTo / lessThanOrEqualTo / greaterThanOrEqualTo

Masonry 用三个方法对应 `NSLayoutRelation` 的三种关系。

```
┌──────────────────────────────────────────────────────┐
│  Masonry 方法              NSLayoutRelation          │
│  ┌──────────────────────┬────────────────────────┐  │
│  │ .equalTo             │ NSLayoutRelationEqual  │  │
│  │ .lessThanOrEqualTo   │ NSLayoutRelationLess   │  │
│  │                      │ ThanOrEqual            │  │
│  │ .greaterThanOrEqualTo│ NSLayoutRelationGreater│  │
│  │                      │ ThanOrEqual            │  │
│  └──────────────────────┴────────────────────────┘  │
│                                                      │
│  数学含义：                                           │
│  equalTo          →  view.left == label.left         │
│  lessThanOrEqualTo→  view.left <= label.left         │
│  greaterThanOrEqualTo → view.left >= label.left      │
└──────────────────────────────────────────────────────┘
```

使用场景：

- `equalTo`：精确相等，最常用。
- `lessThanOrEqualTo`：设置上限，比如「宽度不超过 400」。
- `greaterThanOrEqualTo`：设置下限，比如「宽度至少 200」。

```
┌──────────────────────────────────────────────────┐
│  关系示意 (view.width 相对于固定值)                │
│                                                  │
│  greaterThanOrEqualTo(@200)                      │
│  |──────────────▶ (可以很宽)                      │
│  200       300       400       500               │
│                                                  │
│  lessThanOrEqualTo(@400)                         │
│  |──────────────────▶| (不能超过 400)             │
│  0        200       400                          │
│                                                  │
│  两者结合：200 ≤ width ≤ 400                      │
└──────────────────────────────────────────────────┘
```

**我的理解**：`lessThanOrEqualTo` 和 `greaterThanOrEqualTo` 是实现「自适应 + 边界保护」的关键。比如一个标签的宽度，你希望它根据内容自适应，但最长不超过屏幕宽度减去边距——用 `lessThanOrEqualTo` 就能优雅实现，而不用手动计算文本宽度。

---

## 四、MASViewAttribute 属性映射

Masonry 的 `mas_xxx` 属性对应系统原生的 `NSLayoutAttribute`。这是理解 Masonry 写法的基础。

### 4.1 完整映射表

映射关系如下。

```
┌──────────────────────────────────────────────────────┐
│  MASViewAttribute   →   NSLayoutAttribute            │
│  ┌──────────────────┬────────────────────────────┐  │
│  │ view.mas_left    │ NSLayoutAttributeLeft      │  │
│  │ view.mas_right   │ NSLayoutAttributeRight     │  │
│  │ view.mas_top     │ NSLayoutAttributeTop       │  │
│  │ view.mas_bottom  │ NSLayoutAttributeBottom    │  │
│  │ view.mas_leading │ NSLayoutAttributeLeading   │  │
│  │ view.mas_trailing│ NSLayoutAttributeTrailing  │  │
│  │ view.mas_width   │ NSLayoutAttributeWidth     │  │
│  │ view.mas_height  │ NSLayoutAttributeHeight    │  │
│  │ view.mas_centerX │ NSLayoutAttributeCenterX   │  │
│  │ view.mas_centerY │ NSLayoutAttributeCenterY   │  │
│  │ view.mas_baseline│ NSLayoutAttributeBaseline  │  │
│  └──────────────────┴────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

### 4.2 属性使用示例

```objc
make.centerX.lessThanOrEqualTo(view2.mas_left);
```

这句的意思是：当前 view 的中心 X 坐标小于等于 view2 的左边缘。

```
┌──────────────────────────────────────────────────┐
│  view2                   当前 view                │
│  ┌──────────┐                                    │
│  │          │        centerX ≤ view2.mas_left    │
│  │          │             │                      │
│  │          │             ▼                      │
│  └────┬─────┘      ┌──────────────┐              │
│  mas_left          │   current    │              │
│       │            │   view       │              │
│       └───────────▶│      ●       │              │
│                    │   centerX    │              │
│                    └──────────────┘              │
└──────────────────────────────────────────────────┘
```

### 4.3 leading / trailing 与 left / right

`leading`/`trailing` 是根据语言方向自适应的，而 `left`/`right` 是固定的物理方向。国际化 App 应优先使用 `leading`/`trailing`。

```
┌──────────────────────────────────────────────────┐
│  从左到右语言 (中文/英文)                          │
│  leading = left      trailing = right            │
│  ┌────────────────────────────────────────────┐  │
│  │ leading│                        │trailing  │  │
│  └────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────┤
│  从右到左语言 (阿拉伯语/希伯来语)                  │
│  leading = right     trailing = left             │
│  ┌────────────────────────────────────────────┐  │
│  │ trailing│                       │leading   │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

**我的提醒**：如果 App 有出海计划，从一开始就养成用 `mas_leading`/`mas_trailing` 的习惯。等支持 RTL 语言时再回头改所有 `mas_left`/`mas_right`，工作量会非常大。

---

## 五、参数类型详解

`equalTo` 等关系方法可以接受多种类型的参数，理解这些类型是掌握 Masonry 的关键。

### 5.1 参数类型总览

```
┌──────────────────────────────────────────────────────┐
│  equalTo / mas_equalTo 可接受的参数类型              │
│                                                      │
│  ① MASViewAttribute   view.mas_left                  │
│  ② UIView / NSView    label (自动取 mas_left 等)      │
│  ③ NSNumber           @200                          │
│  ④ 原始类型/结构体     42, CGSizeMake(50,100)         │
│  ⑤ NSArray            @[view1.mas_height, @100]     │
└──────────────────────────────────────────────────────┘
```

### 5.2 UIView / NSView 参数

如果想让 `view.left` 大于等于 `label.left`，下面两种写法完全等价。

```objc
// 这两种约束完全等价
make.left.greaterThanOrEqualTo(label);
make.left.greaterThanOrEqualTo(label.mas_left);
```

```
┌──────────────────────────────────────────────────┐
│  make.left.greaterThanOrEqualTo(label)            │
│         │                                        │
│         │ Masonry 自动推断                        │
│         ▼                                        │
│  make.left.greaterThanOrEqualTo(label.mas_left)   │
│                                                  │
│  规则：传入 UIView 时，自动取对应的属性             │
│  left → mas_left, top → mas_top, width → mas_width │
└──────────────────────────────────────────────────┘
```

**我的提醒**：虽然 Masonry 能自动推断，但显式写 `.mas_left` 的可读性更好，尤其在复杂约束里。团队编码规范可以统一要求显式写出属性，减少歧义。

### 5.3 NSNumber 参数

用 NSNumber 可以直接设置数值约束。

```objc
// width >= 200 && width <= 400
make.width.greaterThanOrEqualTo(@200);
make.width.lessThanOrEqualTo(@400);

// 创建 view.left = view.superview.left + 10
make.left.lessThanOrEqualTo(@10);
```

```
┌──────────────────────────────────────────────────┐
│  NSNumber 参数示例                                │
│                                                  │
│  make.width.greaterThanOrEqualTo(@200)           │
│       └─▶ width ≥ 200                            │
│                                                  │
│  make.width.lessThanOrEqualTo(@400)              │
│       └─▶ width ≤ 400                            │
│                                                  │
│  组合效果：200 ≤ width ≤ 400                      │
└──────────────────────────────────────────────────┘
```

**我的提醒**：用 `@200` 这样的 NSNumber 字面量时，注意它生成的是 `NSNumber` 对象。如果误写成 `200`（原始类型），Masonry 会把它当成「相对于父视图的偏移」处理，语义完全不同。这正是下一节 `mas_equalTo` 要解决的问题。

### 5.4 原始类型与结构体：mas_equalTo

除了 NSNumber，还可以用原始类型和结构体直接构建约束。

```objc
make.top.mas_equalTo(42);
make.height.mas_equalTo(20);
make.size.mas_equalTo(CGSizeMake(50, 100));
make.edges.mas_equalTo(UIEdgeInsetsMake(10, 0, 10, 0));
make.left.mas_equalTo(view).mas_offset(UIEdgeInsetsMake(10, 0, 10, 0));
```

```
┌──────────────────────────────────────────────────────┐
│  原始类型 / 结构体参数                                │
│  ┌───────────────────────┬────────────────────────┐  │
│  │ make.top.mas_equalTo(42)      │ top = 42        │  │
│  │ make.height.mas_equalTo(20)   │ height = 20     │  │
│  │ make.size.mas_equalTo(CGSizeMake(50,100))       │  │
│  │                               │ 50x100         │  │
│  │ make.edges.mas_equalTo(UIEdgeInsetsMake(...))   │  │
│  │                               │ 四边内边距      │  │
│  └───────────────────────┴────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

`equalTo` 与 `mas_equalTo` 的区别：

```
┌──────────────────────────────────────────────────────┐
│  equalTo(@200)      → 参数被包装成 MASBoxValue        │
│  mas_equalTo(@200)  → 直接作为常量值                  │
│                                                      │
│  记忆技巧：                                           │
│  传对象 (NSNumber/UIView) → equalTo                   │
│  传原始类型/结构体        → mas_equalTo               │
│                                                      │
│  mas_equalTo 内部会调用 equalTo，是更宽松的写法          │
└──────────────────────────────────────────────────────┘
```

**我的理解**：实际开发中，很多人干脆全用 `mas_equalTo`，因为它对参数类型更宽容——既能传对象也能传基本类型。虽然语义上 `equalTo` 更精确，但 `mas_equalTo` 的「少踩坑」特性让它成为团队里的常见选择。关键是全组统一，别混用。

### 5.5 NSArray 参数

NSArray 可以一次传入多个约束目标，Masonry 会为每个元素生成独立约束。

```objc
make.height.equalTo(@[view1.mas_height, view2.mas_height]);
make.height.equalTo(@[view1, view2]);
make.left.equalTo(@[view1, @100, view3.right]);
```

```
┌──────────────────────────────────────────────────┐
│  make.height.equalTo(@[view1.mas_height,          │
│                        view2.mas_height])         │
│         │                                        │
│         ├──▶ height == view1.height               │
│         └──▶ height == view2.height               │
│                                                  │
│  make.left.equalTo(@[view1, @100, view3.right])   │
│         ├──▶ left == view1.left                   │
│         ├──▶ left == 100                          │
│         └──▶ left == view3.right                  │
│                                                  │
│  ⚠️ 多个约束同时生效，可能冲突                      │
└──────────────────────────────────────────────────┘
```

**我的提醒**：数组参数会同时添加多个约束，如果这些约束互相矛盾（比如 `left == view1.left` 和 `left == 100` 不可能同时成立），Auto Layout 会报冲突。数组参数更适合「多重下限/上限」场景，比如 `@[view1.mas_height, @100]` 表示「高度既等于 view1 高度，又至少 100」——但这里要注意关系方法的选择。

---

## 六、批量分布：mas_distributeViewsAlongAxis

当需要等间距排列多个 view 时，Masonry 提供了专门的分布方法。

### 6.1 间距优先

```objc
- (void)mas_distributeViewsAlongAxis:(MASAxisType)axisType
                    withFixedSpacing:(CGFloat)fixedSpacing
                         leadSpacing:(CGFloat)leadSpacing
                         tailSpacing:(CGFloat)tailSpacing;
```

这个方法固定「间距」，让 view 的尺寸自适应。

```
┌──────────────────────────────────────────────────────┐
│  水平方向分布，固定间距 10                            │
│                                                      │
│  lead=10                                      tail=10 │
│  │┌────┐  10  ┌────┐  10  ┌────┐  10  ┌────┐       │
│  ││ v1 │      │ v2 │      │ v3 │      │ v4 │       │
│  │└────┘      └────┘      └────┘      └────┘       │
│                                                      │
│  总宽 400，间距 10×3=30，首尾 10×2=20                 │
│  每个 view 宽度 = (400-30-20)/4 = 87.5               │
│  → 尺寸自适应，间距固定 ✅                            │
└──────────────────────────────────────────────────────┘
```

### 6.2 元素尺寸优先

```objc
- (void)mas_distributeViewsAlongAxis:(MASAxisType)axisType
                 withFixedItemLength:(CGFloat)fixedItemLength
                         leadSpacing:(CGFloat)leadSpacing
                         tailSpacing:(CGFloat)tailSpacing;
```

这个方法固定「view 的尺寸」，让间距自适应。

```
┌──────────────────────────────────────────────────────┐
│  水平方向分布，固定每个 view 宽度 60                   │
│                                                      │
│  lead=10                                      tail=10 │
│  │┌────┐ ──── ┌────┐ ──── ┌────┐ ──── ┌────┐       │
│  ││ 60 │      │ 60 │      │ 60 │      │ 60 │       │
│  │└────┘      └────┘      └────┘      └────┘       │
│                                                      │
│  总宽 400，view 总宽 60×4=240，首尾 20                │
│  间距 = (400-240-20)/3 ≈ 46.7                        │
│  → 尺寸固定，间距自适应 ✅                            │
└──────────────────────────────────────────────────────┘
```

### 6.3 两种方法对比

```
┌──────────────────────────────────────────────────────┐
│                   固定什么      自适应什么  适用场景  │
│  ┌────────────────────┬────────┬────────┬────────┐  │
│  │ withFixedSpacing   │ 间距    │ view尺寸│ 等宽排列 │  │
│  │ withFixedItemLength│ view尺寸│ 间距   │ 固定尺寸 │  │
│  └────────────────────┴────────┴────────┴────────┘  │
│                                                      │
│  axisType: MASAxisTypeHorizontal / MASAxisTypeVertical │
└──────────────────────────────────────────────────────┘
```

**我的理解**：这两个方法内部会自动为数组里的所有 view 添加约束，非常方便。但它们要求所有 view 已经有共同的父视图，并且通常要先设置好垂直方向（对于水平分布）的约束。使用时容易忽略「另一个方向也要约束」这一点，结果 view 高度乱跑。

---

## 七、优先级

当约束冲突时，Auto Layout 会根据优先级决定满足谁。Masonry 提供了便捷的优先级设置。

### 7.1 优先级刻度

```
┌──────────────────────────────────────────────────────┐
│  优先级刻度 (0 ~ 1000)                                │
│                                                      │
│  1000 ┤ required (必须满足)                           │
│       │                                              │
│   750 ┤ priorityHigh (UILayoutPriorityDefaultHigh)   │
│       │                                              │
│   500 ┤ priorityMedium (high 与 low 的中点)            │
│       │                                              │
│   250 ┤ priorityLow (UILayoutPriorityDefaultLow)     │
│       │                                              │
│     0 ┤                                              │
│  ─────┴──────────────────────────────────────────────│
│  .priority(600) → 自定义任意优先级                     │
└──────────────────────────────────────────────────────┘
```

常用的优先级方法如下：

- `.priority`：指定精确的优先级数值。
- `.priorityHigh`：等价于 `UILayoutPriorityDefaultHigh`。
- `.priorityMedium`：high 与 low 的中点。
- `.priorityLow`：等价于 `UILayoutPriorityDefaultLow`。

### 7.2 使用示例

```objc
make.left.greaterThanOrEqualTo(label.mas_left).with.priorityLow();
make.top.equalTo(label.mas_top).with.priority(600);
```

优先级可以附加在约束链的末尾，用 `.with` 连接（`.with` 只是语法糖，增强可读性，也可以省略）。

```
┌──────────────────────────────────────────────────┐
│  make.left.greaterThanOrEqualTo(label.mas_left)   │
│      .with.priorityLow();                        │
│         │                                        │
│         ├── 关系: left ≥ label.left              │
│         └── 优先级: 250 (低)                      │
│                                                  │
│  make.top.equalTo(label.mas_top).with.priority(600)│
│         ├── 关系: top == label.top               │
│         └── 优先级: 600 (自定义)                   │
└──────────────────────────────────────────────────┘
```

### 7.3 优先级如何解决冲突

```
┌──────────────────────────────────────────────────────┐
│  场景：label 宽度既要 == 200，又要 ≤ 父视图宽度        │
│                                                      │
│  约束1: width == 200        priority = 1000 (required)│
│  约束2: width ≤ 父视图-20   priority = 1000           │
│                                                      │
│  父视图只有 180 宽 → 两条约束冲突 → 崩溃/警告 ⚠️       │
│                                                      │
│  修复：把约束1 的优先级降为 750                        │
│  → 空间不足时，系统优先满足 constraint2                 │
│  → label 宽度自动收缩到 160 ✅                         │
└──────────────────────────────────────────────────────┘
```

**我的理解**：优先级是处理「弹性布局」的利器。典型模式是：主约束用 required（1000），期望约束用 high（750）。这样布局空间充足时满足期望，空间不足时优雅降级，而不是直接冲突。比如「宽度最好是 200，但至少要留 20 边距」。

---

## 八、复合属性

Masonry 提供了 `edges`、`size`、`center` 等复合属性，一次操作多个维度。

### 8.1 edges

```objc
// 让 top, left, bottom, right 都等于 view2
make.edges.equalTo(view2);

// top = superview.top + 5, left = superview.left + 10,
// bottom = superview.bottom - 15, right = superview.right - 20
make.edges.equalTo(superview).insets(UIEdgeInsetsMake(5, 10, 15, 20));
```

```
┌──────────────────────────────────────────────┐
│  make.edges.equalTo(view2)                   │
│  ┌────────────────────────────────────────┐  │
│  │ view2                                  │  │
│  │  ┌──────────────────────────────────┐  │  │
│  │  │ 当前 view (完全重合)              │  │  │
│  │  └──────────────────────────────────┘  │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  UIEdgeInsetsMake(5, 10, 15, 20)              │
│  上 5  左 10  下 15  右 20                    │
└──────────────────────────────────────────────┘
```

### 8.2 size

```objc
// width 和 height 都大于等于 titleLabel
make.size.greaterThanOrEqualTo(titleLabel);

// width = superview.width + 100, height = superview.height - 50
make.size.equalTo(superview).sizeOffset(CGSizeMake(100, -50));
```

```
┌──────────────────────────────────────────────┐
│  make.size.equalTo(superview)                 │
│      .sizeOffset(CGSizeMake(100, -50))        │
│                                              │
│  width  = superview.width  + 100              │
│  height = superview.height - 50               │
│                                              │
│  ┌────────────────┐                          │
│  │ superview      │   ┌──────────────────┐   │
│  │                │   │ 当前 view        │   │
│  │                │   │ 宽 +100, 高 -50   │   │
│  └────────────────┘   └──────────────────┘   │
└──────────────────────────────────────────────┘
```

### 8.3 center

```objc
// centerX 和 centerY 都等于 button1
make.center.equalTo(button1);

// centerX = superview.centerX - 5, centerY = superview.centerY + 10
make.center.equalTo(superview).centerOffset(CGPointMake(-5, 10));
```

```
┌──────────────────────────────────────────────┐
│  make.center.equalTo(superview)               │
│      .centerOffset(CGPointMake(-5, 10))       │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │ superview                              │  │
│  │              ● superview.center         │  │
│  │                                        │  │
│  │         ┌──────────────┐               │  │
│  │         │      ●       │ ← view.center  │  │
│  │         │  (-5, +10)   │               │  │
│  │         └──────────────┘               │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

### 8.4 链式写法

可以通过链式连接多个属性，提高可读性。

```objc
// 除 top 外的所有边都等于 superview
make.left.right.and.bottom.equalTo(superview);
make.top.equalTo(otherView);
```

```
┌──────────────────────────────────────────────┐
│  make.left.right.and.bottom.equalTo(superview)│
│         │                                    │
│         ├── left   == superview.left          │
│         ├── right  == superview.right         │
│         └── bottom == superview.bottom        │
│                                              │
│  make.top.equalTo(otherView)                  │
│         └── top == otherView.top              │
│                                              │
│  `.and` 是语法糖，可以省略不写                 │
└──────────────────────────────────────────────┘
```

**我的提醒**：链式写法虽好，但一条链里属性太多时，调试约束冲突会变得困难——控制台报错信息里很难看出是哪一条链的问题。建议一条链最多约束 2~3 个属性，复杂的布局拆成多条语句，定位问题时更轻松。

---

## 九、完整实战：登录界面

把前面的知识点整合到一个登录界面的布局中。

### 9.1 界面结构

```
┌──────────────────────────────────────────────┐
│  self.view                                   │
│                                              │
│         ┌──────────────────────┐             │
│         │      logoImageView    │             │
│         │        (80x80)        │             │
│         └──────────┬───────────┘             │
│                    │ 间距 40                   │
│         ┌──────────▼───────────┐             │
│         │     accountField      │             │
│         │  高度 44, 左右边距 20  │             │
│         └──────────┬───────────┘             │
│                    │ 间距 20                   │
│         ┌──────────▼───────────┐             │
│         │    passwordField      │             │
│         └──────────┬───────────┘             │
│                    │ 间距 30                   │
│         ┌──────────▼───────────┐             │
│         │      loginButton      │             │
│         │   高度 44, 宽度自适应   │             │
│         └──────────────────────┘             │
└──────────────────────────────────────────────┘
```

### 9.2 约束代码

```objc
UIImageView *logoImageView = [[UIImageView alloc] init];
[self.view addSubview:logoImageView];

UITextField *accountField = [[UITextField alloc] init];
UITextField *passwordField = [[UITextField alloc] init];
UIButton *loginButton = [UIButton buttonWithType:UIButtonTypeSystem];
[self.view addSubviews:@[accountField, passwordField, loginButton]];

[logoImageView mas_makeConstraints:^(MASConstraintMaker *make) {
    make.top.equalTo(self.view.mas_top).offset(100);
    make.centerX.equalTo(self.view);
    make.size.mas_equalTo(CGSizeMake(80, 80));
}];

[accountField mas_makeConstraints:^(MASConstraintMaker *make) {
    make.top.equalTo(logoImageView.mas_bottom).offset(40);
    make.left.equalTo(self.view).offset(20);
    make.right.equalTo(self.view).offset(-20);
    make.height.mas_equalTo(44);
}];

[passwordField mas_makeConstraints:^(MASConstraintMaker *make) {
    make.top.equalTo(accountField.mas_bottom).offset(20);
    make.left.right.equalTo(accountField);
    make.height.mas_equalTo(44);
}];

[loginButton mas_makeConstraints:^(MASConstraintMaker *make) {
    make.top.equalTo(passwordField.mas_bottom).offset(30);
    make.left.right.equalTo(accountField);
    make.height.mas_equalTo(44);
}];
```

### 9.3 约束依赖图

```
┌──────────────────────────────────────────────┐
│  self.view (根)                              │
│      │                    │                  │
│      ▼ top+100            ▼ centerX          │
│  logoImageView ────bottom+40────┐            │
│      │ size(80,80)              │            │
│      │                          ▼            │
│      │                   accountField        │
│      │                    │  left/right ±20  │
│      │                    │  height 44       │
│      │                    ▼ bottom+20        │
│      │                   passwordField       │
│      │                    │  left/right 同上  │
│      │                    │  height 44       │
│      │                    ▼ bottom+30        │
│      │                   loginButton         │
│      │                    │  height 44       │
│      └────────────────────┘                  │
│                                              │
│  依赖关系单向向下，无环 → 无歧义 ✅             │
└──────────────────────────────────────────────┘
```

**我的理解**：约束依赖应该是「树状」或「单向链」，不能形成环。比如 A.left 依赖 B.right，同时 B.left 又依赖 A.right，就形成环，Auto Layout 无法确定位置。写约束时心里要有这张依赖图，保证从根节点（self.view）开始，每个 view 的位置都能被唯一确定。

---

## 十、常见坑与排查

### 10.1 约束冲突

```
┌──────────────────────────────────────────────────────┐
│  控制台警告                                          │
│  "Unable to simultaneously satisfy constraints"      │
│                                                      │
│  排查步骤：                                           │
│  ① 读警告里列出的 NSLayoutConstraint 描述              │
│  ② 找出互相矛盾的那两条 (如 left==10 与 left==20)      │
│  ③ 检查是否重复添加约束 (make 调用了两次)              │
│  ④ 检查是否忘了关 translatesAutoresizingMask          │
│  ⑤ 用优先级降级非关键约束                             │
└──────────────────────────────────────────────────────┘
```

### 10.2 循环引用与布局循环

```
┌──────────────────────────────────────────────────────┐
│  布局循环 (Layout Loop)                              │
│  ┌──────────────────────────────────────────────┐    │
│  │ A.width 依赖 B.width                         │    │
│  │ B.width 依赖 C.width                         │    │
│  │ C.width 依赖 A.width   ← 形成环 ❌             │    │
│  └──────────────────────────────────────────────┘    │
│                                                      │
│  后果：约束无解，view 位置错乱或崩溃                   │
│  修复：打断环，让某一个 view 有独立的尺寸来源           │
└──────────────────────────────────────────────────────┘
```

### 10.3 动画更新约束

约束变化要配合 `layoutIfNeeded` 才能产生动画。

```
┌──────────────────────────────────────────────────┐
│  正确做法                                         │
│  [self.view layoutIfNeeded];   // 先强制布局一次    │
│  [UIView animateWithDuration:0.3 animations:^{    │
│      [self.view mas_updateConstraints:^(...) {    │
│          make.left.offset(100);                   │
│      }];                                          │
│      [self.view layoutIfNeeded]; // 动画内再布局    │
│  }];                                              │
│                                                  │
│  关键：动画前后各一次 layoutIfNeeded               │
└──────────────────────────────────────────────────┘
```

**我的提醒**：很多「约束动画不生效」的问题，都是因为漏了动画前的 `layoutIfNeeded`。Auto Layout 在动画块里只有检测到 frame 从旧值变到新值才会插值，如果不先强制布局一次，旧值就没被记录，动画自然不发生。

### 10.4 避坑清单

```
┌──────────────────────────────────────────────────────┐
│  Masonry 避坑清单                                     │
│                                                      │
│  [✓] 自定义 view 设 translatesAutoresizingMask=NO     │
│  [✓] 先 addSubview 再加约束                           │
│  [✓] 传原始类型用 mas_equalTo，传对象用 equalTo        │
│  [✓] 避免约束成环                                     │
│  [✓] 冲突时调整优先级而非硬撑 required                 │
│  [✓] 改结构用 remake，改常量用 update                  │
│  [✓] 动画前后各一次 layoutIfNeeded                    │
│  [✓] 国际化场景用 leading/trailing                    │
│  [✓] 添加约束后别立刻读 frame                         │
└──────────────────────────────────────────────────────┘
```

---

## 十一、总结与知识地图

把 Masonry 的核心知识整理成一张地图。

```
┌──────────────────────────────────────────────────────────┐
│                  Masonry 知识地图                          │
│                                                          │
│  ┌──────────────────────┐    ┌──────────────────────┐    │
│  │ 基础                 │    │ 属性                 │    │
│  │ • make/update/remake │    │ • MASViewAttribute   │    │
│  │ • translatesAuto...  │    │ • edges/size/center  │    │
│  │ • 约束时序           │    │ • leading/trailing   │    │
│  └──────────┬───────────┘    └──────────┬───────────┘    │
│             │                           │                │
│  ┌──────────▼───────────┐    ┌──────────▼───────────┐    │
│  │ 参数类型             │    │ 高级                 │    │
│  │ • MASViewAttribute   │    │ • 优先级             │    │
│  │ • UIView / NSNumber  │    │ • 批量分布           │    │
│  │ • 结构体 / NSArray   │    │ • 关系三大方法        │    │
│  └──────────┬───────────┘    └──────────┬───────────┘    │
│             │                           │                │
│             └────────────┬──────────────┘                │
│                          ▼                               │
│  ┌──────────────────────────────────────────────────┐    │
│  │  工程实践                                         │    │
│  │  • 约束依赖图   • 冲突排查   • 动画更新            │    │
│  │  • 国际化       • 避坑清单                         │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

### 11.1 记住这几句话

1. **Masonry 是 Auto Layout 的 DSL 封装**，不是新布局引擎。
2. **先 `addSubview` 再 `mas_makeConstraints`**。
3. **传原始类型用 `mas_equalTo`，传对象用 `equalTo`**。
4. **`translatesAutoresizingMaskIntoConstraints` 要设为 NO**。
5. **约束依赖不能成环**，从根节点单向展开。
6. **冲突用优先级解决**，别都设成 required。
7. **改结构用 remake，改常量用 update**。
8. **动画更新约束要配合 `layoutIfNeeded`**。

**我的提醒**：Masonry 的语法学习成本很低，真正需要沉淀的是「约束思维」——把界面拆解成视图之间的相对关系，并保证这套关系无歧义、无冲突、可维护。写代码前先在脑子里画一遍约束依赖图，比写完再调试高效得多。遇到布局异常时，对照第十节的避坑清单和排查流程，绝大多数问题都能快速定位。
