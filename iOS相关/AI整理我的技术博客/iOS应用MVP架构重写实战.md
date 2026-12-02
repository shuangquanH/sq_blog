# iOS 应用 MVP 架构重写实战

**2019-03-25**

面向读者：有 1～5 年 iOS 开发经验、正在被「巨型视图控制器」折磨，或者准备给老项目做架构升级的同学。本文不讲空泛的架构哲学，只讲一次真实的迁移：为什么改、怎么拆、拆完如何验证，以及那些只有踩过才知道的坑。

---

## 序：一次不得不做的重写

咱们先从一个场景聊起。

你接手了一个上线三年的社区类 App。代码量百万行级别，核心信息流页面有一个叫 `FeedViewController` 的类，文件 6000 多行。产品要加一个「帖子卡片长按弹出菜单」的需求，你打开这个文件，发现里面已经塞了：

- 网络请求与分页逻辑；
- 数据缓存与数据库读写；
- 卡片布局计算；
- 图片下载与圆角裁剪；
- 埋点上报；
- 登录态判断与跳转；
- 动画与转场；
- 十几个 delegate 的实现。

你想改一个按钮的颜色，结果要在 6000 行里找半天；你改完一处，另一个页面的列表莫名其妙崩了。这就是典型的 **Massive View Controller（巨型视图控制器）** 问题。

这不是某一个人的编码习惯问题，而是 MVC 模式在 iOS 里被「用歪了」的必然结果。苹果官方推荐的 MVC，理论上长这样：

```
┌──────────────────────────────────────────────────────────┐
│                        MVC 理想模型                      │
├──────────────┬──────────────────────┬────────────────────┤
│   Model      │      View            │   Controller       │
│  ───────     │     ──────           │   ──────────       │
│  数据模型    │  UI 展示 / 用户交互   │  协调二者          │
│  业务实体    │   UIView 子类         │  UIViewController  │
├──────────────┼──────────────────────┼────────────────────┤
│  • 数据定义  │  • 布局              │  • 接收 View 事件   │
│  • 持久化    │  • 绘制              │  • 更新 Model       │
│  • 网络解析  │  • 手势              │  • 通知 View 刷新   │
└──────────────┴──────────────────────┴────────────────────┘

        Model  ──通知──▶  Controller  ──更新──▶  View
          ▲                                        │
          └──────────── 用户操作 ────────────────────┘
```

看起来很美好：Model 管数据，View 管展示，Controller 只做中间协调。

但现实是，View 和 Controller 之间天生就是「连体婴」。一个 `UITableViewCell` 的点击，要走 delegate 回到 Controller；Controller 要直接操作 `tableView.reloadData()`、`view.addSubview()`；生命周期方法 `viewDidLoad` / `viewWillAppear` 又全在 Controller 里。久而久之，Controller 把本该属于 View 的布局代码、本该属于 Model 的业务逻辑，全都吸了过来：

```
┌──────────────────────────────────────────────────────────┐
│              现实中的 MVC（Massive View Controller）      │
├──────────────────────────────────────────────────────────┤
│                                                          │
│   ┌────────────────────────────────────────────────┐     │
│   │              ViewController  (6000+ 行)         │     │
│   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐  │     │
│   │  │网络请求│ │缓存管理│ │布局计算│ │埋点上报│  │     │
│   │  └────────┘ └────────┘ └────────┘ └────────┘  │     │
│   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐  │     │
│   │  │数据解析│ │登录判断│ │动画转场│ │手势处理│  │     │
│   │  └────────┘ └────────┘ └────────┘ └────────┘  │     │
│   └────────────────────────────────────────────────┘     │
│              ▲                        │                  │
│              │ delegate               │ 直接操作         │
│         ┌────┴─────┐            ┌──────▼──────┐          │
│         │   View   │◀──────────▶│    Model    │          │
│         │(几乎没逻辑│  直接读写  │ (沦为数据壳) │          │
│         └──────────┘            └─────────────┘          │
│                                                          │
│   结果：View 与 Controller 紧耦合，逻辑无法独立复用        │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：很多人以为「重构」就是把 6000 行拆成几个 extension，按 `// MARK: - Network`、`// MARK: - Layout` 分个类。这当然比不拆强，但只是「把一团乱麻分成几团乱麻」。真正的解耦，必须让「视图」和「逻辑」之间有明确的边界，且这个边界是**可被替换、可被测试**的。分文件解决不了耦合，只有引入新的结构角色才能解决。

一次性能事故最终推动了这次重写：信息流列表的滚动帧率，从流畅的 60fps 掉到了 45～55fps。用户明显感觉到「滑动发涩、掉帧」。而排查下来根因正是视图与控制器耦合——任何一次针对视图渲染的优化，都要改动几千行控制器代码，牵一发而动全身，优化根本无从下手。

```
┌──────────────────────────────────────────────────────────┐
│                     掉帧现场还原                         │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  60fps ──────────────────────────────── 理想：每帧 16.7ms │
│  ████████████████████████████████████████████             │
│                                                          │
│  45~55fps                                                │
│  ██████████░░██████████░░█████████░░░████████████        │
│            ▲       ▲          ▲     ▲                    │
│            │       │          │     └── 掉帧：超过 16.7ms  │
│            └───────┴──────────┴──────── 卡顿时刻          │
│                                                          │
│  用户感受：滑动时「一顿一顿」，信息流越大越明显             │
└──────────────────────────────────────────────────────────┘
```

于是团队决定：不再在 MVC 上修修补补，而是把核心页面迁移到 **MVP（Model-View-Presenter）** 架构。

**我的提醒**：架构重写一定要有「业务触发点」，不要为了重写而重写。这次的触发点非常清晰——滚动掉帧 + 迭代效率低下。如果你手里没有明确的痛点数据，贸然重写只会把「已知的混乱」变成「未知的混乱」。先把问题量化（帧率、crash 率、需求交付周期），再决定动不动刀。

---

## 第一章：MVP 到底是什么

### 1.1 一句话说清 MVP

MVP 是 MVC 的一个变体，核心变化只有一个：

> **在 View 和 Model 之间插入一个 Presenter（展示器），让 Presenter 承担全部的展示逻辑与业务协调，View 退化成一个纯粹「被动」的展示层。**

```
┌──────────────────────────────────────────────────────────┐
│                        MVP 结构                          │
│                                                          │
│   ┌──────────┐         ┌──────────────┐    ┌──────────┐  │
│   │   View   │◀──协议──▶│   Presenter  │───▶│  Model   │  │
│   │(UIVC)    │         │ (展示逻辑)    │    │ (数据)   │  │
│   └──────────┘         └──────────────┘    └──────────┘  │
│        │                      ▲                           │
│        │ 用户事件             │                           │
│        └──────────────────────┘                           │
│                                                          │
│   View     : 显示什么，全听 Presenter 的                  │
│   Presenter: 拿数据、做转换、决定界面怎么展示              │
│   Model    : 只管数据，不知道界面存在                     │
└──────────────────────────────────────────────────────────┘
```

三个角色各自的心智模型：

| 角色 | 它负责什么 | 它**不**负责什么 |
| --- | --- | --- |
| View（ViewController） | 用户交互、视图搭建、绑定、生命周期 | 网络请求、数据解析、业务规则 |
| Presenter | 数据获取、转换、展示决策、状态管理 | 直接操作 UIView |
| Model | 数据结构、持久化、领域规则 | 界面刷新、事件响应 |

### 1.2 MVP 最关键的一条纪律

MVP 和 MVC 表面看很像，都有一个「中间人」。真正的分水岭是这一条：

> **Presenter 绝不直接持有 UIView 对象，它通过一个「协议（Protocol / Interface）」来间接访问 View。**

这句话是整套架构的地基。为什么这么重要？看两张图就明白了。

违反纪律的做法（Presenter 直接持有 ViewController）：

```
┌──────────────────────────────────────────────────────────┐
│         ❌ Presenter 直接依赖具体 ViewController         │
│                                                          │
│  ┌──────────────┐       强引用        ┌──────────────┐   │
│  │  Presenter   │───────────────────▶│ FeedVC (具体) │   │
│  └──────────────┘                     └──────────────┘   │
│         │                                     ▲          │
│         └── 想单测？必须 new 一个真实的 VC ────┘          │
│             还要管它的 viewDidLoad、生命周期……            │
│                                                          │
│  后果：Presenter 与具体页面死绑，无法复用，无法单测        │
└──────────────────────────────────────────────────────────┘
```

遵守纪律的做法（Presenter 只认协议）：

```
┌──────────────────────────────────────────────────────────┐
│          ✅ Presenter 只依赖 View 协议                   │
│                                                          │
│  ┌──────────────┐       weak       ┌──────────────────┐  │
│  │  Presenter   │─────────────────▶│  FeedViewProtocol│  │
│  └──────────────┘                  │ (协议/接口)       │  │
│         ▲                          └────────▲─────────┘  │
│         │                                   │ 遵守        │
│         │                          ┌────────┴─────────┐  │
│         │ 单测时注入                │ FeedVC (真实)     │  │
│  ┌──────┴───────┐                  └──────────────────┘  │
│  │ MockView     │  遵守同一个协议                        │
│  │ (测试替身)   │                                        │
│  └──────────────┘                                        │
│                                                          │
│  好处：Presenter 可脱离 UIKit 单测，可换不同 View 实现     │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：很多团队「学 MVP」只学了个壳——把代码从 VC 挪到 Presenter，但 Presenter 里照样 `self.view tableView reloadData`。这不是 MVP，这是「换了个地方继续耦合」。判断你有没有真的做 MVP，只需要问一句：**能不能不启动 App、不创建任何 UIView，就把 Presenter 的逻辑跑一遍单测？** 能，才算过关。

### 1.3 MVC 与 MVP 的全维度对比

```
┌──────────────────────┬────────────────────┬────────────────────┐
│       对比维度        │        MVC         │        MVP         │
├──────────────────────┼────────────────────┼────────────────────┤
│ View 与 Model        │ 直接通信（常见）    │ 完全隔离           │
│ 业务逻辑位置         │ 散落在 Controller  │ 集中在 Presenter   │
│ View 角色            │ 主动 + 被动混合    │ 纯被动             │
│ Controller/Presenter │ 依赖具体 View      │ 依赖 View 协议     │
│ 可测试性             │ 差（依赖 UIKit）   │ 好（可 Mock View） │
│ 复用方式             │ 继承为主           │ 组合为主           │
│ 视图替换成本         │ 高（改几千行）     │ 低（换协议实现）   │
│ 代码复杂度           │ 前期低，后期爆炸   │ 前期略高，后期稳   │
└──────────────────────┴────────────────────┴────────────────────┘
```

读图口诀：**「MVC 里 View 和 Model 偷偷恋爱，MVP 里 Presenter 当起了严格的家长。」**

**我的提醒**：对比表要读出「权衡」，不要读出「MVP 完胜」。MVP 的代价是类变多、协议变多、前期要多写一些「胶水代码」。对于只有两三个页面的小工具 App，上 MVP 是过度设计。它适合的是「页面多、逻辑重、需要长期迭代」的项目。

---

## 第二章：迁移前的准备工作

### 2.1 先划定迁移范围

不要一上来就「全 App 重构」。这是新手最容易犯的错。正确的做法是**选一个高价值、高痛点的页面做试点**。

选试点页面的判断表：

```
┌──────────────────────────────────────────────────────────┐
│              试点页面选择判断表                          │
├──────────────────┬──────────┬────────────────────────────┤
│ 判断项           │ 权重     │ 说明                       │
├──────────────────┼──────────┼────────────────────────────┤
│ 代码行数         │ 高       │ >2000 行，收益明显          │
│ 需求变更频率     │ 高       │ 高频改动，痛点持续          │
│ 性能问题         │ 高       │ 有帧率/crash 数据支撑       │
│ 逻辑复杂度       │ 中       │ 网络+缓存+状态混合          │
│ 与其他页面耦合   │ 低优先   │ 耦合越少越适合先动          │
│ 有无单测覆盖     │ 加分     │ 有测试则迁移更安全          │
└──────────────────┴──────────┴────────────────────────────┘
```

试点页面选好后，画一张「现状依赖图」，把 VC 里的所有职责列出来。这一步是后面所有拆解的地图。

```
┌──────────────────────────────────────────────────────────┐
│              现状职责盘点（信息流页示例）                 │
├──────────────────────────────────────────────────────────┤
│                                                          │
│   FeedViewController                                     │
│      │                                                   │
│      ├── ① 网络层：请求列表、分页、下拉刷新               │
│      ├── ② 缓存层：读本地、写本地、过期策略               │
│      ├── ③ 解析层：JSON → 模型                           │
│      ├── ④ 布局层：计算 cell 高度、行高缓存               │
│      ├── ⑤ 渲染层：图片加载、圆角、异步绘制               │
│      ├── ⑥ 状态层：加载中/空/错误/正常                    │
│      ├── ⑦ 交互层：点击、长按、滚动、跳转                 │
│      ├── ⑧ 埋点层：曝光、点击上报                        │
│      └── ⑨ 生命周期：viewDidLoad / Appear / Dispose       │
│                                                          │
│   迁移目标：①③④⑥⑧ → Presenter；⑤ → 独立视图组件        │
│            ②⑦⑨ → 视情况拆分；生命周期留在 VC            │
└──────────────────────────────────────────────────────────┘
```

### 2.2 建立基线数据

重构前必须记录基线，否则你无法证明「重构有收益」。

```
┌──────────────────────────────────────────────────────────┐
│                  重构前基线记录表                        │
├──────────────────┬──────────┬────────────────────────────┤
│ 指标             │ 基线值   │ 采集方式                   │
├──────────────────┼──────────┼────────────────────────────┤
│ 列表滚动帧率     │ 48 fps   │ Instruments / CADisplayLink│
│ 页面类行数       │ 6120 行  │ cloc 统计                  │
│ 单测覆盖率       │ 0%       │ Xcode Coverage             │
│ 冷启动到首屏     │ 2.1 s    │ 打点                       │
│ 需求平均交付周期 │ 8 天     │ 迭代记录                   │
│ 页面相关 crash   │ 12 个/周 │ 崩溃平台                   │
└──────────────────┴──────────┴────────────────────────────┘
```

**我的提醒**：基线数据一定要「可复现」。帧率要在同一台设备、同一批数据、同一滑动速度下测。我见过团队用不同机型对比，得出「重构后反而变慢」的荒唐结论——因为基线是在旧 iPhone 上跑的，重构后在新机上跑，数据没有可比性。

---

## 第三章：动手迁移——四步法

### 3.1 第一步：定义 View 协议

协议是 View 与 Presenter 之间的「合同」。合同上只写「Presenter 能让 View 做什么」，不写「View 具体怎么做的」。

```
┌──────────────────────────────────────────────────────────┐
│               View 协议设计示意                          │
│                                                          │
│   protocol FeedViewProtocol: AnyObject {                 │
│       func showLoading()        // 展示加载态             │
│       func hideLoading()                                 │
│       func renderFeed(_ items: [FeedItem])  // 渲染数据   │
│       func showError(_ message: String)    // 展示错误    │
│       func showEmptyState()                // 展示空态    │
│   }                                                      │
│                                                          │
│   设计原则：                                              │
│   • 方法名描述「结果」而非「操作」                        │
│     ✅ renderFeed(...)  ❌ reloadTableView()              │
│   • 参数是 View 需要的「展示数据」，不是 Model 原对象      │
│   • 用 AnyObject 约束，Presenter 才能 weak 持有           │
└──────────────────────────────────────────────────────────┘
```

对应的真实代码：

```swift
/// View 层协议：Presenter 通过这个协议间接触达界面
protocol FeedViewProtocol: AnyObject {
    func showLoading()
    func hideLoading()
    func render(items: [FeedItemViewModel])
    func showError(_ message: String)
    func showEmptyState()
}

/// 展示用的视图模型：把 Model 转换成 View 直接能画的数据
struct FeedItemViewModel {
    let title: String
    let subtitle: String
    let avatarURL: URL?
    let timeText: String
    let likeCountText: String
}
```

为什么要引入 `FeedItemViewModel` 这个中间层，而不是直接把 Model 丢给 View？

```
┌──────────────────────────────────────────────────────────┐
│          Model 直接给 View 的问题                        │
│                                                          │
│   Model: FeedItem {                                      │
│       title, content, authorId, createdAt(时间戳),       │
│       likeCount(Int), avatarId ...                       │
│   }                                                      │
│                    │                                     │
│                    ▼                                     │
│   View 里得自己做：                                       │
│   • 时间戳 → "3小时前"       ← 展示逻辑渗进 View          │
│   • authorId → 头像 URL      ← View 要知道拼 URL 规则     │
│   • likeCount → "1.2万"      ← 格式化逻辑渗进 View        │
│                                                          │
│   ❌ 这些逻辑无法单测，且换个 View 要重写一遍             │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│          Presenter 转换后再给 View                       │
│                                                          │
│   FeedItem --[Presenter 转换]--> FeedItemViewModel        │
│                                                          │
│   ViewModel: timeText="3小时前", likeCountText="1.2万"    │
│                    │                                     │
│                    ▼                                     │
│   View 只需：label.text = vm.timeText                     │
│   ✅ 转换逻辑集中在 Presenter，可单测、可复用             │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：`ViewModel` 这一层是 MVP 里「最容易被嫌弃、又最不该省」的东西。很多人嫌它麻烦，直接把 Model 传给 View。短期看省了几个类，长期看是把「展示逻辑」重新塞回了 View，等于变相回到 MVC。我的经验是：**只要一个字段需要经过「计算/格式化/拼接」才能显示，它就该出现在 ViewModel 里。**

### 3.2 第二步：实现 Presenter

Presenter 是 MVP 的心脏。它持有 Model 服务、持有 View 的弱引用，负责所有展示决策。

```
┌──────────────────────────────────────────────────────────┐
│              Presenter 内部职责与数据流                  │
│                                                          │
│   ┌────────────┐                                         │
│   │  用户事件  │ (load / refresh / loadMore / tapItem)    │
│   └─────┬──────┘                                         │
│         ▼                                                │
│   ┌────────────────────────────────────────────────┐     │
│   │              Presenter                         │     │
│   │  ┌──────────┐  ┌──────────┐  ┌─────────────┐  │     │
│   │  │ 调 Service│→│ 数据转换  │→│ 状态机决策   │  │     │
│   │  └──────────┘  └──────────┘  └──────┬──────┘  │     │
│   └─────────────────────────────────────┼─────────┘     │
│                                         │               │
│                    ┌────────────────────┴───┐           │
│                    ▼                        ▼           │
│           view.showLoading()      view.render(items)    │
│           view.showError()        view.showEmptyState() │
└──────────────────────────────────────────────────────────┘
```

真实代码：

```swift
/// 信息流 Presenter：所有展示逻辑集中在此
final class FeedPresenter {

    // MARK: - 依赖
    private weak var view: FeedViewProtocol?
    private let service: FeedServiceProtocol
    private let cache: FeedCacheProtocol

    // MARK: - 状态
    private var items: [FeedItem] = []
    private var currentPage = 1
    private var isLoading = false

    // MARK: - 初始化
    init(view: FeedViewProtocol,
         service: FeedServiceProtocol,
         cache: FeedCacheProtocol) {
        self.view = view
        self.service = service
        self.cache = cache
    }

    // MARK: - 用户动作入口
    func viewDidLoad() {
        if let cached = cache.loadCachedItems(), !cached.isEmpty {
            view?.render(items: mapToViewModels(cached))
        }
        loadFirstPage()
    }

    func pullToRefresh() {
        currentPage = 1
        loadFirstPage()
    }

    func loadMore() {
        guard !isLoading else { return }
        currentPage += 1
        load(page: currentPage)
    }

    // MARK: - 私有逻辑
    private func loadFirstPage() {
        currentPage = 1
        view?.showLoading()
        load(page: 1)
    }

    private func load(page: Int) {
        guard !isLoading else { return }
        isLoading = true

        service.fetchFeed(page: page) { [weak self] result in
            guard let self = self else { return }
            self.isLoading = false

            switch result {
            case .success(let newItems):
                if page == 1 {
                    self.items = newItems
                    self.cache.saveCachedItems(newItems)
                } else {
                    self.items.append(contentsOf: newItems)
                }

                if self.items.isEmpty {
                    self.view?.showEmptyState()
                } else {
                    self.view?.render(items: self.mapToViewModels(self.items))
                }

            case .failure(let error):
                self.view?.showError(error.localizedDescription)
            }
        }
    }

    /// Model → ViewModel 的转换，集中在这里，可单测
    private func mapToViewModels(_ items: [FeedItem]) -> [FeedItemViewModel] {
        return items.map { item in
            FeedItemViewModel(
                title: item.title,
                subtitle: item.content,
                avatarURL: URL(string: "app://avatar/\(item.authorId)"),
                timeText: Self.formatTime(item.createdAt),
                likeCountText: Self.formatCount(item.likeCount)
            )
        }
    }

    private static func formatTime(_ timestamp: TimeInterval) -> String {
        let delta = Date().timeIntervalSince1970 - timestamp
        if delta < 60 { return "刚刚" }
        if delta < 3600 { return "\(Int(delta / 60))分钟前" }
        if delta < 86400 { return "\(Int(delta / 3600))小时前" }
        return "\(Int(delta / 86400))天前"
    }

    private static func formatCount(_ count: Int) -> String {
        if count >= 10000 { return String(format: "%.1f万", Double(count) / 10000.0) }
        return "\(count)"
    }
}
```

几个关键设计点，我用图解标注出来：

```
┌──────────────────────────────────────────────────────────┐
│              Presenter 代码的五个设计要点                 │
│                                                          │
│  ① weak var view                                         │
│     Presenter 不能强持有 View，否则循环引用               │
│     View → Presenter → View  ❌                           │
│                                                          │
│  ② 依赖注入 service / cache                              │
│     单测时注入 Mock，无需真实网络                         │
│                                                          │
│  ③ isLoading 防重入                                       │
│     快速连续下拉，避免并发请求导致数据错乱                 │
│                                                          │
│  ④ 状态集中在 Presenter                                   │
│     items / currentPage / isLoading 全在这里              │
│                                                          │
│  ⑤ formatTime / formatCount 是纯函数                      │
│     静态、无副作用，单测可以直接断言                      │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：`[weak self]` 在闭包里不是可选项而是必选项。我见过最隐蔽的一次内存泄漏：Presenter 强持有 View，View 又通过 `presenter` 属性强持有 Presenter，页面 pop 后两个对象都留在内存里，附带整个信息流图片缓存，几十 MB 就这么漏掉了。写完 Presenter 第一件事，就是用 Memory Graph 验证循环引用。

### 3.3 第三步：瘦身 ViewController

ViewController 现在只需要做三件事：搭建视图、实现协议、转发事件。

```
┌──────────────────────────────────────────────────────────┐
│            瘦身后的 ViewController 职责                  │
│                                                          │
│   之前：6120 行                                          │
│   ┌────────────────────────────────────────────┐         │
│   │ 网络 缓存 解析 布局 渲染 状态 交互 埋点 生命周期│         │
│   └────────────────────────────────────────────┘         │
│                      │ 迁移                              │
│                      ▼                                   │
│   之后：约 300 行                                        │
│   ┌────────────────────────────────────────────┐         │
│   │ ① 搭建 tableView                           │         │
│   │ ② 遵守 FeedViewProtocol                    │         │
│   │ ③ 把用户事件转发给 Presenter                │         │
│   │ ④ 生命周期：调用 presenter.viewDidLoad()    │         │
│   └────────────────────────────────────────────┘         │
└──────────────────────────────────────────────────────────┘
```

真实代码：

```swift
final class FeedViewController: UIViewController, FeedViewProtocol {

    private var presenter: FeedPresenter!
    private let tableView = UITableView(frame: .zero, style: .plain)
    private var viewModels: [FeedItemViewModel] = []

    override func viewDidLoad() {
        super.viewDidLoad()
        setupTableView()
        presenter = FeedPresenter(
            view: self,
            service: FeedService(),
            cache: FeedCache()
        )
        presenter.viewDidLoad()
    }

    private func setupTableView() {
        tableView.register(FeedCell.self, forCellReuseIdentifier: "FeedCell")
        tableView.dataSource = self
        tableView.delegate = self
        view.addSubview(tableView)
        // 省略 frame / Auto Layout 设置
    }

    // MARK: - FeedViewProtocol 实现
    func showLoading() {
        // 展示刷新指示器
    }

    func hideLoading() {
        // 隐藏刷新指示器
    }

    func render(items: [FeedItemViewModel]) {
        viewModels = items
        tableView.reloadData()
    }

    func showError(_ message: String) {
        let alert = UIAlertController(title: "加载失败", message: message, preferredStyle: .alert)
        alert.addAction(UIAlertAction(title: "知道了", style: .default))
        present(alert, animated: true)
    }

    func showEmptyState() {
        // 展示空态占位图
    }

    // MARK: - 事件转发
    @objc private func onRefresh() {
        presenter.pullToRefresh()
    }
}

extension FeedViewController: UITableViewDataSource, UITableViewDelegate {
    func tableView(_ tableView: UITableView,
                   numberOfRowsInSection section: Int) -> Int {
        return viewModels.count
    }

    func tableView(_ tableView: UITableView,
                   cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = tableView.dequeueReusableCell(
            withIdentifier: "FeedCell", for: indexPath
        ) as! FeedCell
        cell.configure(with: viewModels[indexPath.row])
        return cell
    }

    func tableView(_ tableView: UITableView,
                   didSelectRowAt indexPath: IndexPath) {
        // 跳转到详情，事件也可交给 Presenter 决策
    }
}
```

**我的提醒**：`render(items:)` 里直接 `reloadData()` 是最简单但也最粗糙的做法。数据量一大，全量 reload 会导致明显卡顿。后面第五章会讲怎么配合「异步绘制 + 差异更新」把帧率拉回来。迁移的第一阶段先求「结构正确」，性能优化可以分阶段做——但千万别把「性能优化」当作不迁移的借口。

### 3.4 第四步：迁移时序与回滚预案

```
┌──────────────────────────────────────────────────────────┐
│               四步迁移时序图                              │
│                                                          │
│  步骤1          步骤2           步骤3          步骤4      │
│ 定义协议  ───▶  实现Presenter ──▶ VC瘦身 ────▶ 接入验证   │
│   │               │               │              │       │
│   ▼               ▼               ▼              ▼       │
│ 编译通过      单测覆盖通过     功能回归通过    灰度上线     │
│ (1天)         (2~3天)          (2天)          (持续)     │
│                                                          │
│  ▲ 每一步都可独立回滚：                                   │
│  └── 保留旧分支，新 Presenter 用开关控制是否启用           │
└──────────────────────────────────────────────────────────┘
```

回滚预案是重中之重。我的做法是保留一个「功能开关」：

```swift
/// 架构迁移灰度开关：出问题可一键切回旧逻辑
enum ArchitectureFlip {
    static var useMVPPresenter: Bool {
        // 从配置中心读取，默认 false，灰度时逐步打开
        return RemoteConfig.bool(forKey: "feed_use_mvp", defaultValue: false)
    }
}
```

在 VC 里：

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    if ArchitectureFlip.useMVPPresenter {
        presenter = FeedPresenter(view: self, service: FeedService(), cache: FeedCache())
        presenter.viewDidLoad()
    } else {
        legacy_loadFeed()   // 旧逻辑，保留一到两个版本
    }
}
```

**我的理解**：迁移类改动最怕「一刀切」。哪怕你对新架构再有信心，也要留一条退路。功能开关 + 旧逻辑保留两个版本，是我从几次「上线即回滚」里换来的血泪经验。等新架构稳定运行两个版本、数据全面达标后，再删掉旧代码不迟。

---

## 第四章：可测试性——MVP 最大的红利

### 4.1 为什么业务逻辑测试这么重要

MVC 架构下，「测试业务逻辑」几乎等于「启动 App 模拟点击」。这不仅慢，而且脆弱。MVP 把逻辑抽到 Presenter 后，测试变成了普通的 Swift 单元测试。

```
┌──────────────────────────────────────────────────────────┐
│              MVC vs MVP 测试对比                         │
│                                                          │
│  MVC 测试：                                              │
│  ┌──────┐   ┌──────────┐   ┌───────────┐                │
│  │启动App│→ │模拟点击UI │→ │断言界面文案│                 │
│  └──────┘   └──────────┘   └───────────┘                │
│  慢 / 依赖 UIKit / 难覆盖边界条件                         │
│                                                          │
│  MVP 测试：                                              │
│  ┌──────────┐   ┌────────────┐   ┌──────────┐           │
│  │Mock Service│→│Presenter   │→ │Mock View │            │
│  │(返回假数据)│  │(纯逻辑运行) │  │(断言调用)│            │
│  └──────────┘   └────────────┘   └──────────┘           │
│  毫秒级 / 不依赖 UIKit / 可覆盖所有分支                    │
└──────────────────────────────────────────────────────────┘
```

### 4.2 写一个 Mock View

```swift
/// 测试替身：记录 Presenter 调用了哪些 View 方法
final class MockFeedView: FeedViewProtocol {
    private(set) var loadingShown = false
    private(set) var renderedItems: [FeedItemViewModel]?
    private(set) var errorMessage: String?
    private(set) var emptyShown = false

    func showLoading() { loadingShown = true }
    func hideLoading() { loadingShown = false }

    func render(items: [FeedItemViewModel]) {
        renderedItems = items
    }

    func showError(_ message: String) {
        errorMessage = message
    }

    func showEmptyState() {
        emptyShown = true
    }
}
```

Mock Service：

```swift
/// 测试替身：返回预设结果，不发起真实网络请求
final class MockFeedService: FeedServiceProtocol {
    var result: Result<[FeedItem], TestError> = .success([])

    func fetchFeed(page: Int, completion: @escaping (Result<[FeedItem], Error>) -> Void) {
        completion(result)
    }
}
```

### 4.3 完整的单测用例

```swift
import XCTest

final class FeedPresenterTests: XCTestCase {

    func testViewDidLoad_rendersCachedAndRemoteData() {
        // Given：准备假数据
        let mockView = MockFeedView()
        let mockService = MockFeedService()
        let mockCache = MockFeedCache()
        let item = FeedItem(
            title: "标题",
            content: "内容",
            authorId: "u1",
            createdAt: Date().timeIntervalSince1970 - 7200,
            likeCount: 12345
        )
        mockService.result = .success([item])

        let presenter = FeedPresenter(
            view: mockView,
            service: mockService,
            cache: mockCache
        )

        // When
        presenter.viewDidLoad()

        // Then：断言 Presenter 正确驱动了 View
        XCTAssertEqual(mockView.renderedItems?.count, 1)
        XCTAssertEqual(mockView.renderedItems?.first?.timeText, "2小时前")
        XCTAssertEqual(mockView.renderedItems?.first?.likeCountText, "1.2万")
        XCTAssertTrue(mockView.loadingShown)
    }

    func testLoadFailure_showsError() {
        let mockView = MockFeedView()
        let mockService = MockFeedService()
        mockService.result = .failure(.network)

        let presenter = FeedPresenter(
            view: mockView,
            service: mockService,
            cache: MockFeedCache()
        )

        presenter.viewDidLoad()

        XCTAssertNotNil(mockView.errorMessage)
        XCTAssertNil(mockView.renderedItems)
    }

    func testEmptyResult_showsEmptyState() {
        let mockView = MockFeedView()
        let mockService = MockFeedService()
        mockService.result = .success([])

        let presenter = FeedPresenter(
            view: mockView,
            service: mockService,
            cache: MockFeedCache()
        )

        presenter.viewDidLoad()

        XCTAssertTrue(mockView.emptyShown)
    }
}
```

这些测试不需要模拟器、不需要网络、不需要 UI，跑一遍只要几毫秒。这就是 MVP 最实在的回报。

```
┌──────────────────────────────────────────────────────────┐
│                可测试性验收清单                          │
├──────────────────────────────┬───────────────────────────┤
│ 验收项                       │ 达标标准                  │
├──────────────────────────────┼───────────────────────────┤
│ Presenter 可在无 UIKit 环境跑│ ✅ 纯 Swift 类            │
│ 网络/缓存依赖可注入          │ ✅ 协议抽象                │
│ 成功/失败/空态全覆盖         │ ✅ 3 类分支都有用例        │
│ 格式化逻辑有独立断言         │ ✅ formatTime/Count 覆盖  │
│ 单测运行时间                 │ ✅ < 1 秒                 │
└──────────────────────────────┴───────────────────────────┘
```

**我的理解**：单测的价值不在「测的时候」，而在「改的时候」。架构迁移后，每次需求变更我都敢直接改 Presenter，因为有测试兜底。以前改 VC 像拆炸弹，现在改 Presenter 像改普通函数——这种安全感的提升，比任何架构图都实在。

---

## 第五章：组合优于继承——Presenter 的复用之道

### 5.1 为什么继承在 iOS 里容易失控

MVC 时代复用代码，靠的是继承基类 VC。但基类会不断膨胀：

```
┌──────────────────────────────────────────────────────────┐
│              继承体系的膨胀                              │
│                                                          │
│                 BaseViewController                       │
│                 (网络/埋点/登录/弹窗…)                     │
│                        │                                 │
│        ┌───────────────┼───────────────┐                 │
│        ▼               ▼               ▼                 │
│   ListBaseVC      DetailBaseVC     CommentBaseVC         │
│   (分页逻辑)       (分享逻辑)       (输入逻辑)            │
│        │               │               │                 │
│        ▼               ▼               ▼                 │
│   FeedVC         PostDetailVC    ReplyVC                 │
│                                                          │
│  问题：                                                   │
│  • FeedVC 想用 DetailBaseVC 的分享，做不到（单继承）       │
│  • 基类改一行，所有子类受影响                             │
│  • 继承层级越来越深，方法来源难追溯                       │
└──────────────────────────────────────────────────────────┘
```

### 5.2 用组合拆解

MVP 里，Presenter 是从 VC 里分离出来的独立组件，天然适合组合。

```
┌──────────────────────────────────────────────────────────┐
│              组合方式复用能力                            │
│                                                          │
│  ┌──────────────────────────────────────────────┐        │
│  │              FeedPresenter                   │        │
│  │  ┌────────────┐  ┌────────────┐              │        │
│  │  │ Pagination │  │  Analytics │  ← 组合       │        │
│  │  │ Component  │  │ Component  │              │        │
│  │  └────────────┘  └────────────┘              │        │
│  └──────────────────────────────────────────────┘        │
│                                                          │
│  ┌──────────────────────────────────────────────┐        │
│  │             DetailPresenter                  │        │
│  │  ┌────────────┐  ┌────────────┐              │        │
│  │  │  Share     │  │  Analytics │  ← 同样组合   │        │
│  │  │ Component  │  │ Component  │              │        │
│  │  └────────────┘  └────────────┘              │        │
│  └──────────────────────────────────────────────┘        │
│                                                          │
│  ✅ AnalyticsComponent 被两个 Presenter 复用             │
│  ✅ 改一个组件，不影响无关页面                           │
└──────────────────────────────────────────────────────────┘
```

组合的代码示例：

```swift
/// 分页组件：可被任意 Presenter 组合
final class PaginationComponent {
    private(set) var currentPage = 1
    private(set) var isLoading = false

    func beginLoad() -> Bool {
        guard !isLoading else { return false }
        isLoading = true
        return true
    }

    func finishLoad(success: Bool) {
        isLoading = false
        if success { currentPage += 1 }
    }

    func reset() {
        currentPage = 1
        isLoading = false
    }
}

/// 埋点组件：集中处理上报
final class AnalyticsComponent {
    func track(event: String, properties: [String: Any] = [:]) {
        // 统一上报逻辑，可被各 Presenter 复用
    }
}
```

在 Presenter 里组合它们：

```swift
final class FeedPresenter {
    private let pagination = PaginationComponent()
    private let analytics = AnalyticsComponent()

    func loadMore() {
        guard pagination.beginLoad() else { return }
        analytics.track(event: "feed_load_more", properties: ["page": pagination.currentPage])

        service.fetchFeed(page: pagination.currentPage + 1) { [weak self] result in
            guard let self = self else { return }
            self.pagination.finishLoad(success: result.isSuccess)
            // 处理 result...
        }
    }
}
```

**我的理解**：判断该用继承还是组合，有个简单标准——如果 B「是」一种 A，用继承；如果 B「有」一个 A 的能力，用组合。`FeedPresenter` 并不是一种 `PaginationComponent`，它只是「拥有」分页能力，所以该用组合。继承会让你在基类里堆满所有可能的能力，组合则让每个能力各司其职。

---

## 第六章：视图层重写——把帧率从 48 拉回 60

架构迁移解决了「迭代效率」和「可测试性」，但滚动掉帧的问题还需要单独解决。这就是引入异步绘制框架的契机。

### 6.1 主线程绘制的瓶颈

```
┌──────────────────────────────────────────────────────────┐
│              主线程绘制为什么掉帧                        │
│                                                          │
│  一帧 16.7ms 的预算：                                    │
│  ┌──────────────────────────────────────────────┐        │
│  │ 事件处理 │ 布局 │ 绘制 │ 图片解码 │ 提交渲染  │        │
│  │  2ms     │ 4ms  │ 6ms  │   3ms   │   2ms     │        │
│  └──────────────────────────────────────────────┘        │
│           合计 17ms > 16.7ms  → 掉帧                     │
│                                                          │
│  复杂卡片：圆角 + 阴影 + 富文本 + 多图                    │
│  绘制成本飙升到 30ms+，一帧直接丢掉                       │
└──────────────────────────────────────────────────────────┘
```

UIKit 的 `UIView` 绘制默认在主线程。当 cell 里有很多视图、圆角、阴影时，`drawRect:` 和布局会吃掉大量主线程时间。

### 6.2 异步绘制的思路

异步绘制框架（以 AsyncDisplayKit 这类为代表）的核心思路是：

> **把 UIView 换成一个轻量的「节点（Node）」，节点的布局和绘制都在后台线程完成，主线程只负责最终把已渲染好的内容提交显示。**

```
┌──────────────────────────────────────────────────────────┐
│              异步绘制工作流                              │
│                                                          │
│  ┌─────────────┐                                         │
│  │  数据到达    │                                         │
│  └──────┬──────┘                                         │
│         ▼                                                │
│  ┌─────────────────────────────────────────┐             │
│  │  后台线程                               │             │
│  │  • 计算节点尺寸                          │             │
│  │  • 排版文本                              │             │
│  │  • 解码图片                              │             │
│  │  • 预合成图层                            │             │
│  └────────────────────┬────────────────────┘             │
│                       ▼                                  │
│  ┌─────────────────────────────────────────┐             │
│  │  主线程                                 │             │
│  │  • 只做最终提交（极轻量）                │             │
│  └────────────────────┬────────────────────┘             │
│                       ▼                                  │
│              流畅 60fps ✅                                │
└──────────────────────────────────────────────────────────┘
```

节点树结构：

```
┌──────────────────────────────────────────────────────────┐
│                  节点树示意                              │
│                                                          │
│         ┌──────────────────────┐                         │
│         │    CellNode (根)      │                         │
│         └──────────┬───────────┘                         │
│                    │                                     │
│      ┌─────────────┼─────────────┐                       │
│      ▼             ▼             ▼                       │
│  ┌────────┐   ┌────────┐   ┌────────────┐                │
│  │ImageNode│  │TextNode│   │TextNode    │                │
│  │ 头像    │   │ 标题   │   │ 副标题/时间│                │
│  └────────┘   └────────┘   └────────────┘                │
│                                                          │
│  每个节点的布局/绘制在后台并发计算，主线程零负担           │
└──────────────────────────────────────────────────────────┘
```

### 6.3 最大的坑：状态访问同步

引入异步绘制后，遇到一个非常隐蔽的问题：**Presenter 在后台准备 UI 数据时，状态可能被多线程同时访问，导致数据错乱或崩溃。**

```
┌──────────────────────────────────────────────────────────┐
│              状态竞争现场                                │
│                                                          │
│  线程 A（后台绘制）：读取 items[5] 的标题                 │
│         │                                                │
│         │  ┌──────────────────────────┐                  │
│         ├──▶│ 共享状态 items 数组      │◀──┐              │
│         │  └──────────────────────────┘   │              │
│         │                                 │              │
│  线程 B（主线程刷新）：正在替换 items      │              │
│                                           │              │
│  结果：A 读到一半数据被 B 改掉 → 越界/脏数据/崩溃         │
└──────────────────────────────────────────────────────────┘
```

解决方案：给状态访问加锁，确保「渲染输入」期间状态是稳定的。

```
┌──────────────────────────────────────────────────────────┐
│              加锁后的安全访问                            │
│                                                          │
│  线程 A：                                                │
│  ┌──────────┐   ┌──────────────────┐   ┌──────────┐      │
│  │ lock()   │→ │ 读取状态快照      │→ │ unlock() │      │
│  └──────────┘   └──────────────────┘   └──────────┘      │
│                       │                                 │
│                       ▼                                 │
│              用快照去后台绘制（不碰原始状态）             │
│                                                          │
│  线程 B：                                                │
│  ┌──────────┐   ┌──────────────────┐   ┌──────────┐      │
│  │ lock()   │→ │ 替换状态          │→ │ unlock() │      │
│  └──────────┘   └──────────────────┘   └──────────┘      │
│                                                          │
│  同一时刻只有一个线程能访问状态 ✅                        │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：这里的教训是——「把绘制挪到后台」不是简单的 `DispatchQueue.global().async`。一旦多线程介入，共享状态就成了定时炸弹。我的原则是：**后台线程只读「快照」，绝不直接读「活状态」**。在锁内拷贝一份不可变快照，解锁后用快照绘制，既安全又不用长时间持锁。

用 Swift 实现一个线程安全的快照读取器：

```swift
/// 线程安全的状态容器：读时拷贝快照，写时加锁
final class ThreadSafeState<Value> {
    private var _value: Value
    private let lock = NSLock()

    init(_ value: Value) {
        self._value = value
    }

    /// 读取快照：在锁内拷贝，锁外使用
    func snapshot() -> Value {
        lock.lock()
        defer { lock.unlock() }
        return _value
    }

    /// 原子更新
    func update(_ block: (inout Value) -> Void) {
        lock.lock()
        defer { lock.unlock() }
        block(&_value)
    }
}
```

在 Presenter 里使用：

```swift
/// 用线程安全容器包装 items
private let safeItems = ThreadSafeState<[FeedItem]>([])

private func renderOnBackground() {
    // ① 在锁内取快照，立刻释放锁
    let snapshot = safeItems.snapshot()

    // ② 后台用快照做布局计算，不碰共享状态
    DispatchQueue.global(qos: .userInitiated).async {
        let layouts = snapshot.map { LayoutCalculator.layout($0) }

        // ③ 回到主线程，只做提交
        DispatchQueue.main.async {
            self.view?.render(layouts: layouts)
        }
    }
}
```

**我的提醒**：`NSLock` 的 `lock()` / `unlock()` 必须成对出现，用 `defer` 是最保险的写法——哪怕中间抛异常或提前 return，锁也会释放。我见过因为某条分支忘了 `unlock()` 导致整个页面死锁的事故，排查了两天。另一个选择是 `os_unfair_lock`，性能更好，但 `NSLock` 已经够用，先保证正确再说。

### 6.4 性能优化前后的数据对比

```
┌──────────────────────────────────────────────────────────┐
│              优化前后指标对比                            │
├────────────────────┬──────────┬──────────┬───────────────┤
│ 指标               │ 迁移前   │ 迁移后   │ 变化          │
├────────────────────┼──────────┼──────────┼───────────────┤
│ 列表滚动帧率       │ 48 fps   │ 59 fps   │ +23%          │
│ 掉帧次数/百次滑动  │ 34 次    │ 3 次     │ -91%          │
│ 首屏渲染耗时       │ 210 ms   │ 95 ms    │ -55%          │
│ VC 文件行数        │ 6120 行  │ 310 行   │ -95%          │
│ 单测覆盖率         │ 0%       │ 72%      │ 从无到有      │
│ 需求平均交付周期   │ 8 天     │ 4.5 天   │ -44%          │
└────────────────────┴──────────┴──────────┴───────────────┘
```

帧率恢复的可视化：

```
┌──────────────────────────────────────────────────────────┐
│                帧率恢复对比                              │
│                                                          │
│  迁移前  ████████████░░██████████░░██████████████  48fps │
│                                                          │
│  迁移后  ██████████████████████████████████████████  59fps │
│          ▲                                              │
│          └── 几乎满帧，滑动手感明显顺滑                    │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：别指望「换了架构」帧率就自动变好。我们这次是「MVP 重构」+「异步绘制」两件事一起做，帧率提升主要来自后者。MVP 的价值在于让代码结构清晰，从而**使得**异步绘制这种深度优化变得可行——在 6000 行的 VC 里，你根本无从下手做异步绘制。这就是架构的间接价值。

---

## 第七章：常见踩坑清单

### 坑 1：Presenter 里 import UIKit

```
┌──────────────────────────────────────────────────────────┐
│  症状：Presenter 单测必须依赖模拟器                      │
│  原因：Presenter 里写了 UIColor / UIImage / UIEdgeInsets │
│  后果：逻辑无法脱离 UIKit 测试                           │
│  解法：Presenter 只处理数据，颜色/图片交给 View          │
└──────────────────────────────────────────────────────────┘
```

### 坑 2：协议方法太细

```
┌──────────────────────────────────────────────────────────┐
│  症状：协议有 setTitle / setColor / setFont / setHidden…  │
│  原因：把「操作」写进了协议                              │
│  后果：Presenter 本质上还是在操作 View                   │
│  解法：协议只暴露「结果」方法，如 render(viewModel:)     │
└──────────────────────────────────────────────────────────┘
```

### 坑 3：循环引用

```
┌──────────────────────────────────────────────────────────┐
│  症状：页面 pop 后内存不降                               │
│  原因：View → Presenter → View 强引用环                  │
│  后果：整个页面连同图片缓存泄漏                          │
│  解法：Presenter 对 view 用 weak；闭包用 [weak self]      │
└──────────────────────────────────────────────────────────┘
```

### 坑 4：状态不同步

```
┌──────────────────────────────────────────────────────────┐
│  症状：快速下拉多次，列表数据错乱/重复                   │
│  原因：多个请求并发返回，都去改 items                    │
│  后果：数据重复、顺序错乱                                │
│  解法：isLoading 防重入 + 请求序号（只接受最新请求结果）  │
└──────────────────────────────────────────────────────────┘
```

### 坑 5：异步绘制的线程爆炸

```
┌──────────────────────────────────────────────────────────┐
│  症状：滑动时线程数暴涨，反而更卡                        │
│  原因：每个 cell 都开一个 async 任务                     │
│  后果：线程切换开销超过绘制收益                          │
│  解法：用统一并发队列 + 限流，复用线程池                  │
└──────────────────────────────────────────────────────────┘
```

请求序号防错乱的代码：

```swift
/// 用请求序号保证「只接受最新请求的结果」
private var requestSerial = 0

private func load(page: Int) {
    requestSerial += 1
    let serial = requestSerial

    service.fetchFeed(page: page) { [weak self] result in
        guard let self = self else { return }
        // 过期的请求结果直接丢弃
        guard serial == self.requestSerial else { return }
        // 处理 result...
    }
}
```

**我的理解**：坑 4 和坑 5 有个共同点——都是「并发」引入的。我的经验法则是：**任何异步操作，都要问自己三个问题：① 它会不会重入？② 它的结果会不会过期？③ 它访问的共享状态安全吗？** 把这三个问题回答清楚，能避开 80% 的异步 bug。

---

## 第八章：落地顺序与验收清单

### 8.1 推荐落地顺序

```
┌──────────────────────────────────────────────────────────┐
│                迁移落地路线图                            │
│                                                          │
│  阶段一：结构与契约                                      │
│  ├─ 画出职责盘点图                                       │
│  ├─ 定义 View 协议与 ViewModel                           │
│  └─ 编译通过（此时 View 仍用旧逻辑）                     │
│                    │                                     │
│                    ▼                                     │
│  阶段二：逻辑迁移                                        │
│  ├─ 实现 Presenter，迁入网络/缓存/状态                   │
│  ├─ VC 实现协议，切换数据源                              │
│  └─ 加功能开关，灰度 10% 用户                            │
│                    │                                     │
│                    ▼                                     │
│  阶段三：测试补齐                                        │
│  ├─ 写 Mock View / Service / Cache                       │
│  ├─ 覆盖成功/失败/空态/格式化                            │
│  └─ 覆盖率达标 70%+                                      │
│                    │                                     │
│                    ▼                                     │
│  阶段四：深度优化                                        │
│  ├─ 引入异步绘制                                         │
│  ├─ 解决状态同步（快照 + 锁）                            │
│  └─ 帧率验收通过                                         │
│                    │                                     │
│                    ▼                                     │
│  阶段五：全量与清理                                      │
│  ├─ 灰度 100%，观察两个版本                              │
│  ├─ 删除旧逻辑与功能开关                                 │
│  └─ 推广到下一个页面                                     │
└──────────────────────────────────────────────────────────┘
```

### 8.2 验收指标表

```
┌──────────────────────┬──────────┬──────────┬──────────────┐
│ 验收项               │ 基线     │ 目标     │ 是否达标     │
├──────────────────────┼──────────┼──────────┼──────────────┤
│ VC 文件行数          │ 6120     │ < 500    │ ✅ 310       │
│ Presenter 单测覆盖率 │ 0%       │ ≥ 70%    │ ✅ 72%       │
│ 滚动帧率             │ 48 fps   │ ≥ 55 fps │ ✅ 59 fps    │
│ 需求交付周期         │ 8 天     │ ≤ 6 天   │ ✅ 4.5 天    │
│ 页面相关 crash       │ 12/周    │ ≤ 3/周   │ ✅ 2/周      │
│ 循环引用（内存图）   │ 有       │ 无       │ ✅ 无        │
└──────────────────────┴──────────┴──────────┴──────────────┘
```

### 8.3 上线前检查清单

```
┌──────────────────────────────────────────────────────────┐
│                上线前检查清单                            │
│                                                          │
│  □ 功能开关默认值关闭，灰度配置已就绪                    │
│  □ Memory Graph 检查无循环引用                           │
│  □ 单测全部通过，覆盖率达标                              │
│  □ 弱网 / 空数据 / 错误态 手工验证                        │
│  □ 快速下拉 / 反复进出页面 压力测试                      │
│  □ 帧率数据用同一机型复测                                │
│  □ 旧逻辑分支保留，回滚方案确认                          │
│  □ 监控埋点：新架构的 crash / 卡顿单独标记               │
└──────────────────────────────────────────────────────────┘
```

**我的提醒**：上线前一定要把「新架构的崩溃」和「旧架构的崩溃」在监控里分开标记。否则灰度期间你根本分不清崩溃是新引入的还是本来就有的。这个小小的标记，能让灰度决策快好几倍。

---

## 第九章：全景回顾

### 9.1 一张图看懂整次迁移

```
┌──────────────────────────────────────────────────────────┐
│                   MVP 迁移全景图                         │
│                                                          │
│   ┌──────────────────────────────────────────────────┐   │
│   │                     View                         │   │
│   │  ┌──────────┐   ┌────────────┐   ┌──────────┐   │   │
│   │  │ 用户交互  │→ │ VC(瘦身后) │→ │ 遵守协议  │   │   │
│   │  └──────────┘   └──────┬─────┘   └────▲─────┘   │   │
│   └─────────────────────────┼──────────────┼─────────┘   │
│                             │ 事件转发     │ render      │
│                             ▼              │             │
│   ┌──────────────────────────────────────────────────┐   │
│   │                  Presenter                       │   │
│   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐  │   │
│   │  │分页组件│ │埋点组件│ │状态管理│ │数据转换  │  │   │
│   │  └────────┘ └────────┘ └────────┘ └────┬─────┘  │   │
│   │                                         │        │   │
│   │  ┌──────────────────────────────────────▼─────┐  │   │
│   │  │ 异步绘制：快照 + 锁 + 后台布局              │  │   │
│   │  └────────────────────────────────────────────┘  │   │
│   └──────────────────────────┬───────────────────────┘   │
│                              ▼                           │
│   ┌──────────────────────────────────────────────────┐   │
│   │                    Model                         │   │
│   │  ┌──────────┐   ┌──────────┐   ┌──────────┐      │   │
│   │  │ 网络服务  │   │ 本地缓存  │   │ 数据模型  │      │   │
│   │  └──────────┘   └──────────┘   └──────────┘      │   │
│   └──────────────────────────────────────────────────┘   │
│                                                          │
│   收益：VC -95% 行数 / 帧率 +23% / 单测 0→72% / 交付 -44% │
└──────────────────────────────────────────────────────────┘
```

### 9.2 三条最重要的经验

```
┌──────────────────────────────────────────────────────────┐
│                  三条核心经验                            │
│                                                          │
│  ① 边界比框架重要                                        │
│     MVP 的价值不在「多了一个 Presenter 类」，而在          │
│     View 与逻辑之间有了「协议」这条清晰边界               │
│                                                          │
│  ② 可测试性是试金石                                      │
│     能否不启动 App 就跑通业务逻辑，是检验重构真假的标准   │
│                                                          │
│  ③ 优化要分阶段                                          │
│     先结构正确（MVP），再深度优化（异步绘制）             │
│     在乱麻上做优化，等于在流沙上盖楼                      │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：写到这里，我最想强调的是——架构不是目的，是手段。我们做 MVP 不是为了「架构好看」，而是为了让那个卡成 PPT 的信息流重新流畅起来，让每周的需求能按时交付。当你把架构选择和具体的业务痛点绑定，团队才会真正认同它，而不是把它当成「又一套花架子」。

---

## 结语

这次从 MVC 到 MVP 的迁移，本质上是一次「把混乱关进笼子」的过程：

- 用 **协议** 把 View 和 Presenter 隔离；
- 用 **ViewModel** 把展示逻辑从 View 里赶出来；
- 用 **组合** 替代失控的继承；
- 用 **快照 + 锁** 让异步绘制安全落地；
- 用 **单测** 把逻辑锁进可验证的笼子。

迁移完成后，代码行数少了 95%，帧率回到 59fps，需求交付周期几乎减半。但比数字更重要的是：团队终于敢改那个曾经人人避之不及的信息流页面了。

如果你的项目也在被巨型视图控制器折磨，希望这篇实战记录能给你一张可执行的地图。记住——**先画地图，再动刀；留好退路，分阶段走。**

---

## 附：操作速查表

```
┌──────────────────────────────────────────────────────────┐
│                   操作速查表                             │
├────────────────────┬─────────────────────────────────────┤
│ 场景               │ 做法                                │
├────────────────────┼─────────────────────────────────────┤
│ 定义 View 边界     │ protocol + AnyObject + weak 持有     │
│ 传递展示数据       │ 用 ViewModel，不直接传 Model         │
│ 防止重复请求       │ isLoading 防重入                     │
│ 防止过期结果       │ requestSerial 请求序号               │
│ 多线程安全         │ ThreadSafeState + snapshot()         │
│ 避免循环引用       │ [weak self] + weak var view          │
│ 单测依赖隔离       │ 注入 Mock Service / Cache / View     │
│ 安全上线           │ 功能开关 + 灰度 + 旧逻辑保留         │
│ 效果验证           │ 同一机型复测帧率 + 内存图查泄漏      │
└────────────────────┴─────────────────────────────────────┘
```
