# WKWebView 与 JavaScript 双向通信实战

**2019-12-01**

面向读者：熟悉 Objective-C、正在或准备做 Hybrid 混合开发的 iOS 工程师。本文完整讲解 WKWebView 与 JavaScript 的双向通信：JS 如何调用原生、原生如何调用 JS、KVO 监听加载状态，以及循环引用、线程、参数校验等工程问题。

---

## 一、为什么需要双向通信

Hybrid 应用里，原生与 H5 各有所长：原生负责设备能力、性能敏感模块和统一的用户体验；H5 负责快速迭代、跨端复用和动态内容。两者结合的前提，就是建立一条可靠、安全、易维护的通信通道。

WKWebView 是苹果在 iOS 8 推出的现代 Web 容器，相比老旧的 UIWebView，它在性能、内存、标准支持上都有质的提升，也提供了更规范的通信机制。

```
┌──────────────────────────────────────────────────────────┐
│                      Hybrid 应用架构                      │
│                                                          │
│  ┌───────────────────────────────────────────────────┐   │
│  │  原生层 (Objective-C / Swift)                      │   │
│  │  设备能力 / 支付 / 分享 / 数据缓存 / 统一的 UI       │   │
│  └───────────────────────┬───────────────────────────┘   │
│                          │  双向通信桥                    │
│  ┌───────────────────────▼───────────────────────────┐   │
│  │  WKWebView 容器                                   │   │
│  │  ┌─────────────────────────────────────────────┐  │   │
│  │  │  JavaScript 层 (H5 页面)                     │  │   │
│  │  │  动态内容 / 表单 / 动画 / 业务逻辑             │  │   │
│  │  └─────────────────────────────────────────────┘  │   │
│  └───────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

### 1.1 为什么选择 WKWebView

在 WKWebView 之前，UIWebView 是唯一选择，但它性能差、内存占用高、不支持现代 Web 标准。两者的对比如下。

```
┌──────────────────────────────────────────────────────┐
│  UIWebView (已废弃)          WKWebView (推荐)          │
│  ┌────────────────────────┐  ┌────────────────────┐  │
│  │ 进程：与应用同进程       │  │ 进程：独立网络进程   │  │
│  │ 内存：泄漏常见           │  │ 内存：更可控        │  │
│  │ 性能：JS 执行慢          │  │ 性能：Nitro 引擎    │  │
│  │ 通信：stringByEvaluating │  │ 通信：messageHandlers│ │
│  │ 标准：支持旧             │  │ 标准：支持 HTML5    │  │
│  └────────────────────────┘  └────────────────────┘  │
│                                                      │
│  结论：新项目一律用 WKWebView，通信机制也更规范          │
└──────────────────────────────────────────────────────┘
```

双向通信包含两个方向：

- **JS 调用 OC**：H5 在按钮点击、页面就绪等时机，通知原生执行某段逻辑。
- **OC 调用 JS**：原生在页面加载完成、数据就绪时，让 H5 更新界面。

下面分别展开。

---

## 二、WKWebView 基础

### 2.1 核心组件

WKWebView 不是一个孤立的类，它由一组协作对象组成。理解它们的关系，是后续配置通信的前提。

```
┌──────────────────────────────────────────────────────┐
│                    WKWebView                         │
│                                                      │
│  configuration ──▶ WKWebViewConfiguration            │
│  ┌────────────────────────────────────────────────┐  │
│  │ userContentController ──▶ WKUserContentController│ │
│  │  ┌──────────────────────────────────────────┐  │  │
│  │  │ addScriptMessageHandler:name:            │  │  │
│  │  │   ↑ 注册 JS→OC 的消息处理器               │  │  │
│  │  └──────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  navigationDelegate ──▶ 页面导航控制                   │
│  UIDelegate ──────────▶ 弹窗、窗口管理                 │
│  estimatedProgress ───▶ KVO 可观察的加载进度           │
│  title ───────────────▶ KVO 可观察的页面标题           │
│  loading ─────────────▶ KVO 可观察的加载状态           │
└──────────────────────────────────────────────────────┘
```

`userContentController` 是通信的关键——JS 调用原生时注册的消息处理器，就挂在这个对象上。

### 2.2 创建并加载 WKWebView

下面是标准的创建与加载代码，并附上要点说明。

```objc
// 创建 wkwebview
CGRect webFrame = CGRectMake(0, 0, kWidth, kHeigh);
self.webview = [[WKWebView alloc] initWithFrame:webFrame];
[self.view addSubview:_webview];
[self.webview loadRequest:[NSURLRequest requestWithURL:[NSURL URLWithString:@"https://example.com"]]];
```

要点说明：

1. `kWidth` / `kHeigh` 是屏幕宽高宏，实际项目中通常用 `self.view.bounds`。
2. URL 使用占位域名 `example.com`，实际使用时替换成你的页面地址。
3. `loadRequest:` 传入 `NSURLRequest`，也可以传 `NSURLRequest` 的子类或用 `loadHTMLString:baseURL:` 加载本地 HTML。

```
┌──────────────────────────────────────────────────┐
│  创建与加载流程                                   │
│                                                  │
│  ① initWithFrame:webFrame                        │
│         │                                        │
│         ▼                                        │
│  ② addSubview: 加入视图层级                       │
│         │                                        │
│         ▼                                        │
│  ③ loadRequest: 发起网络请求                      │
│         │                                        │
│         ▼                                        │
│  ④ 渲染服务加载 HTML/CSS/JS                       │
│         │                                        │
│         ▼                                        │
│  ⑤ 页面就绪，可开始通信                           │
└──────────────────────────────────────────────────┘
```

**我的提醒**：WKWebView 的初始化不要用 `initWithFrame:` 之后再手动改 `configuration`——configuration 必须在初始化时传入（`initWithFrame:configuration:`）。如果先创建再改 `self.webview.configuration.userContentController`，在某些情况下不会生效或行为异常。需要注册消息处理器时，务必使用带 configuration 的初始化方法。

---

## 三、JS 调用 OC

### 3.1 整体链路

JS 调用原生的机制，本质是 WKWebView 在 JavaScript 上下文里注入了一个 `window.webkit.messageHandlers` 对象，H5 向它 `postMessage`，原生通过代理回调接收。

```
┌──────────────────────────────────────────────────────────┐
│  JS 端                                                   │
│  window.webkit.messageHandlers.XXXX.postMessage(payload)  │
│                        │                                 │
│                        │ WKWebView 拦截                   │
│                        ▼                                 │
│  ┌────────────────────────────────────────────────────┐  │
│  │ userContentController 查找 name="XXXX" 的处理器     │  │
│  └────────────────────┬─────────────────────────────┘  │
│                       │                                  │
│                       ▼                                  │
│  原生端                                                   │
│  ┌────────────────────────────────────────────────────┐  │
│  │ id<WKScriptMessageHandler> 收到回调                │  │
│  │ userContentController:didReceiveScriptMessage:     │  │
│  │   message.name  = @"XXXX"                          │  │
│  │   message.body  = payload                          │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

### 3.2 JS 端：postMessage

前端在某个特定条件下调用 OC 的 `XXXX` 函数，示例代码如下。

```html
<script type="text/javascript">
    function invokeNativeMethod(){
        // 调用 XXXX 方法，发送一条消息
        window.webkit.messageHandlers.XXXX.postMessage("示例消息");
        // 注意：括号里一定要输入参数，哪怕是 null，不然 OC 收不到消息
    }
</script>
```

**关键细节**：括号里必须传参数，哪怕传 `null`。如果不传参数（写成 `postMessage()`），原生端收不到消息，而且没有任何报错，极难排查。

```
┌──────────────────────────────────────────────────────┐
│  postMessage 参数传递                                 │
│                                                      │
│  ✅ postMessage("示例消息")  → body = "示例消息"       │
│  ✅ postMessage(null)        → body = NSNull          │
│  ✅ postMessage({a:1})       → body = @{@"a":@1}      │
│  ✅ postMessage([1,2])       → body = @[1,2]          │
│                                                      │
│  ❌ postMessage()            → 原生收不到 ❌           │
│     (无参数，WKWebView 不触发代理)                     │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：JS 传过来的 `body` 会被 WKWebView 自动转成对应的 Objective-C 对象：字符串→`NSString`，数字→`NSNumber`，对象→`NSDictionary`，数组→`NSArray`，`null`→`NSNull`。所以原生端拿到后必须先判断类型再用，直接当 `NSString` 处理字典会崩溃。

### 3.3 原生端：注册消息处理器

要让原生接收 JS 消息，需要向 `userContentController` 注册一个处理器，名字要和 JS 里的 `.XXXX` 完全一致。

```objc
// 添加代理方法，设置方法名：(XXXX)
[[self.webview configuration].userContentController addScriptMessageHandler:self name:@"XXXX"];
```

注意：这里的 `self` 必须遵循 `WKScriptMessageHandler` 协议，否则注册了也收不到回调。

```
┌──────────────────────────────────────────────────────┐
│  注册处理器流程                                       │
│                                                      │
│  addScriptMessageHandler:self name:@"XXXX"           │
│         │                                            │
│         ├── 参数1: handler 对象 (self)                │
│         │     要求遵循 WKScriptMessageHandler 协议     │
│         │                                            │
│         └── 参数2: name 字符串                        │
│               必须与 JS 中 .XXXX 完全一致 (大小写敏感) │
│                                                      │
│  注册成功后，JS 调用 messageHandlers.XXXX 才会回调      │
└──────────────────────────────────────────────────────┘
```

### 3.4 原生端：遵循协议并实现回调

在 view controller 中声明遵循 `<WKScriptMessageHandler>` 协议。

```objc
@interface ViewController : UIViewController <WKScriptMessageHandler>
@end
```

实现收到 JS 消息的代理方法：

```objc
// WKScriptMessageHandler 协议方法
- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
    NSString *messageName = message.name;
    if ([messageName isEqualToString:@"XXXX"]) {
        NSLog(@"%@", message.body);  // 此时会打印 JS 传来的消息，表示收到来自 JS 的消息
    }
}
```

**重要修正**：这里容易写成 `if (messageName=="XXXX")`，但这是错误的。`==` 比较的是指针地址，而不是字符串内容，永远不成立。必须使用 `[messageName isEqualToString:@"XXXX"]`。这是一个非常隐蔽的坑——编译通过、不报错，但回调永远不执行业务逻辑。

```
┌──────────────────────────────────────────────────────┐
│  字符串比较的正确姿势                                 │
│                                                      │
│  ❌ messageName == @"XXXX"                            │
│     比较指针地址，几乎永远 NO                         │
│                                                      │
│  ✅ [messageName isEqualToString:@"XXXX"]             │
│     比较字符串内容，正确                              │
│                                                      │
│  同理：JS 传来的任何字符串判断都要用 isEqualToString   │
└──────────────────────────────────────────────────────┘
```

### 3.5 message 对象结构

回调参数 `WKScriptMessage` 携带了两个关键信息。

```
┌──────────────────────────────────────────────────┐
│              WKScriptMessage                     │
│  ┌────────────────────────────────────────────┐  │
│  │ name  : @"XXXX"     ← 注册时的方法名        │  │
│  │ body  : 消息内容     ← JS postMessage 的参数 │  │
│  │ webView : 发起消息的 WKWebView 实例          │  │
│  │ frameInfo : 消息来源的 frame 信息            │  │
│  └────────────────────────────────────────────┘  │
│                                                  │
│  典型用法：                                       │
│  if ([message.name isEqualToString:@"XXXX"]) {   │
│      id payload = message.body;                  │
│  }                                               │
└──────────────────────────────────────────────────┘
```

### 3.6 多个消息处理器的分发

实际项目往往有多个桥方法，可以用统一回调 + 分支分发的方式管理。

```
┌──────────────────────────────────────────────────────┐
│  注册多个 name                                       │
│  ┌────────────────────────────────────────────────┐  │
│  │ addScriptMessageHandler:self name:@"refresh"   │  │
│  │ addScriptMessageHandler:self name:@"share"     │  │
│  │ addScriptMessageHandler:self name:@"pay"       │  │
│  └────────────────────┬───────────────────────────┘  │
│                       │                              │
│                       ▼                              │
│  ┌────────────────────────────────────────────────┐  │
│  │ didReceiveScriptMessage:                       │  │
│  │   if name=="refresh" → 刷新逻辑                 │  │
│  │   else if name=="share" → 分享逻辑              │  │
│  │   else if name=="pay" → 支付逻辑                │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**我的理解**：当桥方法多起来后，建议把分发逻辑抽成独立的「桥接管理器」类，而不是全堆在 view controller 里。用统一的 `name → handler block` 字典来注册，既减少 `if-else`，也方便做权限校验和日志记录。

---

## 四、OC 调用 JS

### 4.1 整体链路

原生调用 JS 的核心是 `evaluateJavaScript:completionHandler:`，它会在 WebView 的 JavaScript 上下文里执行一段字符串代码。

```
┌──────────────────────────────────────────────────────────┐
│  原生端                                                   │
│  NSString *js = @"native_refresh('param')";              │
│  [webview evaluateJavaScript:js completionHandler:...]    │
│                        │                                 │
│                        │ WKWebView 执行 JS 字符串         │
│                        ▼                                 │
│  JS 端                                                   │
│  ┌────────────────────────────────────────────────────┐  │
│  │ function native_refresh(param) {                   │  │
│  │     alert(param);                                  │  │
│  │     vm.refresh(vm);                                │  │
│  │ }                                                  │  │
│  └────────────────────┬─────────────────────────────┘  │
│                       │                                  │
│                       ▼                                  │
│  completionHandler 回调原生 (在主线程)                     │
└──────────────────────────────────────────────────────────┘
```

### 4.2 HTML 端：定义被调函数

在 html 中定义 `native_refresh` 方法，`param` 为 OC 返回给 JS 的参数。

```javascript
// param 为 OC 返回给 JS 的参数
function native_refresh (param) {
    alert(param);
    vm.refresh(vm);
}
```

这个函数做两件事：用 `alert` 显示原生传来的参数，然后调用 `vm.refresh(vm)` 刷新页面数据（这里的 `vm` 是前端框架里的视图模型）。

**我的理解**：原生调用 JS 时，最好约定「函数名 + 单一参数对象」的接口形式，例如 `native_refresh(JSON.stringify(data))`。这样参数结构清晰，且能传递复杂数据。避免拼接多个位置参数，否则 H5 和原生任何一边改了顺序都会出错。

### 4.3 KVO 监听加载状态

可以用 KVO（Key-Value Observing）监听 WKWebView 的三个属性，以便在加载完成时调用 JS。先添加观察者。

```objc
// 为 wkwebview 添加 KVO 监听
[self.webview addObserver:self
               forKeyPath:@"loading"
                  options:NSKeyValueObservingOptionNew
                  context:nil];

[self.webview addObserver:self
               forKeyPath:@"title"
                  options:NSKeyValueObservingOptionNew
                  context:nil];

[self.webview addObserver:self
               forKeyPath:@"estimatedProgress"
                  options:NSKeyValueObservingOptionNew
                  context:nil];
```

三个被观察的属性：

```
┌──────────────────────────────────────────────────────┐
│  KVO 观察的三个属性                                    │
│                                                      │
│  ┌────────────────────┬──────────────────────────┐  │
│  │ keyPath            │ 用途                      │  │
│  ├────────────────────┼──────────────────────────┤  │
│  │ loading            │ 页面是否正在加载           │  │
│  │ title              │ 页面标题，更新导航栏       │  │
│  │ estimatedProgress  │ 加载进度 0.0~1.0           │  │
│  └────────────────────┴──────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

### 4.4 实现 KVO 回调

实现 `observeValueForKeyPath:ofObject:change:context:`，根据 keyPath 分别处理。

```objc
// 实现 webview 的监听
- (void)observeValueForKeyPath:(NSString *)keyPath
                      ofObject:(id)object
                        change:(NSDictionary<NSString *,id> *)change
                       context:(void *)context {
    if ([keyPath isEqualToString:@"loading"]) {
        NSLog(@"loading");

    } else if ([keyPath isEqualToString:@"title"]) {
        self.topbar.topLabel.text = self.webview.title;

    } else if ([keyPath isEqualToString:@"estimatedProgress"]) {
        [SVProgressHUD showProgress:self.webview.estimatedProgress];  // 通过 UI 显示当前浏览器载入进度
    }

    if (!self.webview.loading) {
        // 加载完成后调用
        [SVProgressHUD dismiss];

        // 手动调用 JS 代码，每次页面完成都弹出来，测试时再打开
        // 这里调用 js 的 native_refresh 方法，并传递 param 参数
        NSString *js = @"native_refresh('param')";
        [self.webview evaluateJavaScript:js completionHandler:^(id _Nullable response, NSError * _Nullable error) {
            [SVProgressHUD showSuccessWithStatus:@"调用JS方法成功!"];
        }];
    }
}
```

逐段拆解这段逻辑。

```
┌──────────────────────────────────────────────────────┐
│  observeValueForKeyPath 分支                          │
│                                                      │
│  keyPath == "loading"                                │
│       └─▶ NSLog(@"loading")                          │
│                                                      │
│  keyPath == "title"                                  │
│       └─▶ topbar.topLabel.text = webview.title       │
│                                                      │
│  keyPath == "estimatedProgress"                      │
│       └─▶ [SVProgressHUD showProgress:...]           │
│                                                      │
│  若 webview.loading == NO (加载完成)                   │
│       ├─▶ [SVProgressHUD dismiss]                    │
│       └─▶ evaluateJavaScript:@"native_refresh(...)"  │
│              └─▶ completionHandler 显示成功提示        │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：`if (!self.webview.loading)` 这个判断放在所有分支之后，意味着 `loading`、`title`、`estimatedProgress` 任何一个属性变化都可能走进这段「加载完成」逻辑。如果页面加载完成后标题又变了，会重复调用 JS。更稳妥的做法是把这段判断收进 `loading` 分支内部，或者加一个 `isPageReady` 标志位防止重复调用。

### 4.5 加载进度展示

`estimatedProgress` 是一个 0.0~1.0 的 `double`，非常适合驱动进度条。

```
┌──────────────────────────────────────────────────────┐
│  estimatedProgress 变化曲线                           │
│                                                      │
│  1.0 ┤                                    ●────────  │
│      │                              ●                │
│  0.7 ┤                        ●                       │
│      │                  ●                             │
│  0.4 ┤            ●                                   │
│      │      ●                                         │
│  0.0 ┼──●───────────────────────────────────────────  │
│      └──────────────────────────────────────────▶ 时间  │
│                                                      │
│  每次变化 → KVO 回调 → showProgress:                  │
│  达到 1.0 → loading=NO → dismiss + 调用 JS             │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：进度条动画要平滑，可以配合 `UIViewPropertyAnimator` 或 `SVProgressHUD` 的 `showProgress:status:` 方法，避免进度值跳动时 UI 闪烁。同时注意 `estimatedProgress` 到达 1.0 并不代表页面所有资源都加载完毕，复杂的 SPA 页面可能还有异步请求。

### 4.6 加载完成时序

把 KVO 回调与 JS 调用串起来，完整时序如下。

```
   时间轴 ─────────────────────────────────────────────▶

   原生                    KVO 系统                 H5 页面
    │                        │                        │
    │ loadRequest            │                        │
    ├───────────────────────▶│ 发起请求                │
    │                        ├───────────────────────▶│
    │                        │                        │ 开始加载
    │◀───────────────────────┤ loading=YES             │
    │ NSLog(@"loading")      │                        │
    │                        │                        │
    │◀───────────────────────┤ estimatedProgress=0.4   │
    │ showProgress:0.4       │                        │
    │                        │                        │
    │◀───────────────────────┤ title 变化              │
    │ 更新导航栏标题          │                        │
    │                        │                        │
    │◀───────────────────────┤ estimatedProgress=1.0   │
    │ showProgress:1.0       │                        │
    │                        │                        │
    │◀───────────────────────┤ loading=NO              │
    │ dismiss HUD            │                        │
    │ evaluateJavaScript ────┼───────────────────────▶│
    │                        │                        │ native_refresh('param')
    │◀───────────────────────┼────────────────────────┤ completionHandler
    │ showSuccess            │                        │
```

### 4.7 注销 KVO 观察者

KVO 观察者必须手动注销，否则在 dealloc 时系统会抛异常。通常在 `dealloc` 里做注销。

```objc
// 记得要注销通知
- (void)dealloc {
    [self.webview removeObserver:self forKeyPath:@"loading"];
    [self.webview removeObserver:self forKeyPath:@"title"];
    [self.webview removeObserver:self forKeyPath:@"estimatedProgress"];
}
```

```
┌──────────────────────────────────────────────────────┐
│  KVO 生命周期                                         │
│                                                      │
│  viewDidLoad                                         │
│      │ addObserver ×3                                │
│      ▼                                               │
│  监听中 ──▶ 属性变化 ──▶ observeValueForKeyPath        │
│      │                                               │
│      ▼                                               │
│  dealloc                                             │
│      │ removeObserver ×3 (必须!)                      │
│      ▼                                               │
│  释放，无异常                                         │
│                                                      │
│  ❌ 忘记 remove → 崩溃: "was deallocated while key    │
│     value observers were still registered with it"    │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：KVO 的 `addObserver` 和 `removeObserver` 必须严格配对，且数量一致。更安全的做法是把注册放在 `viewDidLoad`、注销放在 `dealloc`，并确保两者成对。如果 `dealloc` 不被调用（比如存在循环引用），观察者就永远注销不掉，这又引出下一个话题——循环引用。

---

## 五、循环引用与内存管理

### 5.1 addScriptMessageHandler 的强引用陷阱

`addScriptMessageHandler:self` 会让 `userContentController` 强引用 `self`（view controller），而 view controller 又持有 webview，webview 持有 configuration，configuration 持有 userContentController——形成闭环。

```
┌──────────────────────────────────────────────────────┐
│              循环引用环                                │
│                                                      │
│  ViewController ──强引用──▶ WKWebView                  │
│       ▲                        │                      │
│       │                        ▼                      │
│       │                  Configuration                 │
│       │                        │                      │
│       │                        ▼                      │
│       └────强引用── UserContentController              │
│              (addScriptMessageHandler:self)            │
│                                                      │
│  结果：ViewController 永远无法释放，dealloc 不执行       │
└──────────────────────────────────────────────────────┘
```

**我的理解**：这是 WKWebView 通信最经典的坑。即使你在 `dealloc` 里写了 `removeObserver`，如果循环引用导致 `dealloc` 根本不执行，所有清理代码都是摆设。必须在 `viewWillDisappear` 或专门的清理方法里主动断开环。

### 5.2 断开循环引用

标准做法是用一个弱引用的中转对象（weak proxy）来注册 handler，或者在控制器即将消失时主动移除 handler。

```objc
- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    // 主动移除脚本消息处理器，打破循环引用
    [self.webview.configuration.userContentController removeScriptMessageHandlerForName:@"XXXX"];
    // 注销 KVO
    [self.webview removeObserver:self forKeyPath:@"loading"];
    [self.webview removeObserver:self forKeyPath:@"title"];
    [self.webview removeObserver:self forKeyPath:@"estimatedProgress"];
}
```

```
┌──────────────────────────────────────────────────────┐
│  修复后的引用关系                                      │
│                                                      │
│  ViewController ──▶ WKWebView                         │
│       ▲                │                             │
│       │ weak           ▼                             │
│  WeakProxy ◀── UserContentController                 │
│  (弱引用 self)                                        │
│                                                      │
│  或：viewWillDisappear 中 removeScriptMessageHandler   │
│     主动断开，控制器可正常释放                          │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：如果需要在 `dealloc` 里做清理，务必先确认 `dealloc` 真的会被调用。可以在 `dealloc` 里打 log 验证。很多「内存泄漏」问题查到最后都是循环引用导致 `dealloc` 从未执行。用 Instruments 的 Leaks 工具能直观看到这个环。

---

## 六、完整实战代码

把前面所有片段整合成一个完整可用的 view controller。

```objc
#import <WebKit/WebKit.h>
#import <SVProgressHUD/SVProgressHUD.h>

@interface ViewController : UIViewController <WKScriptMessageHandler>
@property (nonatomic, strong) WKWebView *webview;
@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    CGRect webFrame = CGRectMake(0, 0, kWidth, kHeigh);
    self.webview = [[WKWebView alloc] initWithFrame:webFrame];
    [self.view addSubview:self.webview];
    [self.webview loadRequest:[NSURLRequest requestWithURL:[NSURL URLWithString:@"https://example.com"]]];

    // 注册 JS→OC 消息处理器
    [[self.webview configuration].userContentController addScriptMessageHandler:self name:@"XXXX"];

    // 添加 KVO 监听
    [self.webview addObserver:self forKeyPath:@"loading" options:NSKeyValueObservingOptionNew context:nil];
    [self.webview addObserver:self forKeyPath:@"title" options:NSKeyValueObservingOptionNew context:nil];
    [self.webview addObserver:self forKeyPath:@"estimatedProgress" options:NSKeyValueObservingOptionNew context:nil];
}

#pragma mark - WKScriptMessageHandler
- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
    if ([message.name isEqualToString:@"XXXX"]) {
        NSLog(@"收到 JS 消息: %@", message.body);
    }
}

#pragma mark - KVO
- (void)observeValueForKeyPath:(NSString *)keyPath
                      ofObject:(id)object
                        change:(NSDictionary<NSString *,id> *)change
                       context:(void *)context {
    if ([keyPath isEqualToString:@"loading"]) {
        NSLog(@"loading");
    } else if ([keyPath isEqualToString:@"title"]) {
        self.topbar.topLabel.text = self.webview.title;
    } else if ([keyPath isEqualToString:@"estimatedProgress"]) {
        [SVProgressHUD showProgress:self.webview.estimatedProgress];
    }

    if (!self.webview.loading) {
        [SVProgressHUD dismiss];
        NSString *js = @"native_refresh('param')";
        [self.webview evaluateJavaScript:js completionHandler:^(id _Nullable response, NSError * _Nullable error) {
            [SVProgressHUD showSuccessWithStatus:@"调用JS方法成功!"];
        }];
    }
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [self.webview.configuration.userContentController removeScriptMessageHandlerForName:@"XXXX"];
    [self.webview removeObserver:self forKeyPath:@"loading"];
    [self.webview removeObserver:self forKeyPath:@"title"];
    [self.webview removeObserver:self forKeyPath:@"estimatedProgress"];
}

@end
```

### 6.1 完整通信时序总览

```
┌──────────────────────────────────────────────────────────┐
│                  WKWebView 双向通信全景                    │
│                                                          │
│  ┌───────────────────────┐    ┌───────────────────────┐  │
│  │ JS → OC               │    │ OC → JS               │  │
│  │                       │    │                       │  │
│  │ ① postMessage(msg)    │    │ ① evaluateJavaScript  │  │
│  │ ② 查找 handler        │    │ ② 执行 JS 字符串       │  │
│  │ ③ didReceive 回调     │    │ ③ native_refresh()    │  │
│  │ ④ 处理 body           │    │ ④ completionHandler   │  │
│  └───────────┬───────────┘    └───────────┬───────────┘  │
│              │                            │              │
│              └──────────┬─────────────────┘              │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  共享基础设施                                      │    │
│  │  • KVO 监听 loading/title/estimatedProgress       │    │
│  │  • 生命周期管理 (注册/注销)                         │    │
│  │  • 循环引用防护                                     │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

**我的理解**：把通信封装成独立的桥接层（例如 `WebViewBridge` 类），把注册、分发、校验、日志都收拢进去，控制器只负责业务逻辑。这样当 H5 侧接口变更时，改动集中在桥接层，不会污染各个页面控制器。

---

## 七、进阶话题

### 7.1 iOS 14+ 的 WKScriptMessageHandlerWithReply

iOS 14 引入了带返回值的消息处理器，JS 调用后可以直接拿到原生返回的 Promise，比传统 `postMessage` 更适合「请求-响应」模式。

```
┌──────────────────────────────────────────────────────┐
│  传统 postMessage (无返回值)                          │
│  JS ──postMessage──▶ OC                             │
│  JS ✗ 拿不到原生处理结果                              │
├──────────────────────────────────────────────────────┤
│  HandlerWithReply (iOS 14+, 有返回值)                 │
│  JS ──await──▶ OC                                    │
│  OC ──reply(result)──▶ JS Promise resolve            │
│  适合：需要原生返回数据的场景 (如读取设备信息)          │
└──────────────────────────────────────────────────────┘
```

### 7.2 自定义 scheme 拦截

除了 `messageHandlers`，还可以通过拦截自定义 URL scheme（如 `app://action`）实现通信。

```
┌──────────────────────────────────────────────────────┐
│  JS: location.href = "app://doSomething?a=1"        │
│         │                                           │
│         ▼                                           │
│  decidePolicyForNavigationAction 拦截                │
│         │                                           │
│         ├── scheme == "app" → 解析 host/query        │
│         │      执行对应原生逻辑，return NO 阻止导航    │
│         │                                           │
│         └── 其他 scheme → return YES 正常加载         │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：自定义 scheme 适合传递简单指令，但传复杂数据不如 `postMessage` 方便（需要处理 URL 编码、长度限制）。两者可以共存：简单动作用 scheme，复杂数据用 `postMessage`。

### 7.3 安全校验

一次带校验的消息处理流程应该是这样的。

```
┌──────────────────────────────────────────────────────┐
│  收到 JS 消息                                         │
│       │                                              │
│       ▼                                              │
│  ① 来源白名单校验 (securityOrigin)                     │
│       │ 不通过 → 丢弃并记录日志                        │
│       ▼                                              │
│  ② name 白名单校验 (是否注册的桥方法)                   │
│       │ 不通过 → 丢弃                                 │
│       ▼                                              │
│  ③ body 类型校验 (NSString/NSDictionary/...)           │
│       │ 不通过 → 返回错误                              │
│       ▼                                              │
│  ④ 执行业务逻辑 (敏感操作再校验登录态)                  │
│       │                                              │
│       ▼                                              │
│  ⑤ 记录审计日志                                        │
└──────────────────────────────────────────────────────┘
```

通信桥是 H5 进入原生能力的入口，必须做安全校验。

```
┌──────────────────────────────────────────────────────┐
│  安全校验清单                                         │
│                                                      │
│  ① 来源校验                                          │
│     message.frameInfo.securityOrigin 检查域名白名单    │
│                                                      │
│  ② 参数校验                                          │
│     body 类型判断，防止字典当字符串用导致崩溃           │
│                                                      │
│  ③ 权限校验                                          │
│     敏感操作 (支付/分享) 校验登录态与用户授权           │
│                                                      │
│  ④ 注入防护                                          │
│     evaluateJavaScript 拼接参数时转义，防 JS 注入      │
└──────────────────────────────────────────────────────┘
```

**我的提醒**：`evaluateJavaScript` 的字符串如果拼接了外部输入，一定要做转义。例如参数里包含单引号 `'` 会破坏 JS 字符串语法。推荐用 `JSON.stringify` 在 JS 侧序列化，或用 `NSJSONSerialization` 在原生侧生成合法 JSON 字符串，避免手工拼接。

### 7.3.1 参数转义示例

```
┌──────────────────────────────────────────────────────┐
│  手工拼接 (危险)                                      │
│  NSString *js = [NSString stringWithFormat:           │
│      @"native_refresh('%@')", userInput];             │
│  userInput = "a'); alert('注入" → 破坏语法 ❌           │
├──────────────────────────────────────────────────────┤
│  JSON 序列化 (安全)                                   │
│  NSData *data = [NSJSONSerialization dataWithJSONObject:│
│      @{@"param": userInput} options:0 error:nil];      │
│  NSString *json = [[NSString alloc] initWithData:data  │
│      encoding:NSUTF8StringEncoding];                   │
│  NSString *js = [NSString stringWithFormat:            │
│      @"native_refresh(%@)", json];                     │
│  特殊字符被正确转义 ✅                                 │
└──────────────────────────────────────────────────────┘
```

### 7.4 线程模型

JS 与 OC 的回调并不都在同一线程，理解线程模型能避免 UI 更新异常。

```
┌──────────────────────────────────────────────────────┐
│  线程分布                                             │
│                                                      │
│  JS 执行          → WebKit 的线程 (非主线程)           │
│  didReceive 回调  → 主线程 ✅ (可直接更新 UI)          │
│  KVO 回调         → 主线程 ✅                          │
│  evaluateJavaScript 的 completionHandler → 主线程 ✅   │
│                                                      │
│  结论：原生回调基本都在主线程，UI 更新安全              │
│  但若做耗时操作，要切到后台线程，再回主线程更新 UI       │
└──────────────────────────────────────────────────────┘
```

---

## 八、常见错误排查

```
┌──────────────────────────────────────────────────────────┐
│          WKWebView 通信问题排查流程                       │
│                                                          │
│  Q1: JS 调 OC 无反应？                                    │
│      ├─ postMessage 是否传了参数 (哪怕 null)？            │
│      ├─ name 是否与 addScriptMessageHandler 完全一致？     │
│      ├─ 是否用 isEqualToString 判断 name？                │
│      └─ 是否注册了 WKScriptMessageHandler 协议？           │
│                                                          │
│  Q2: OC 调 JS 无反应？                                    │
│      ├─ JS 函数是否已定义且全局可访问？                    │
│      ├─ evaluateJavaScript 的 error 是否有值？            │
│      └─ 调用时机是否过早 (页面还没就绪)？                  │
│                                                          │
│  Q3: 控制器不释放？                                       │
│      └─ 检查 addScriptMessageHandler:self 循环引用         │
│                                                          │
│  Q4: dealloc 崩溃？                                       │
│      └─ 检查 KVO add/removeObserver 是否配对               │
└──────────────────────────────────────────────────────────┘
```

### 8.1 错误对照表

| 现象 | 最可能原因 | 修复 |
|------|-----------|------|
| JS 调 OC 无反应 | `postMessage()` 没传参数 | 传 `null` 或具体值 |
| 回调里判断失效 | 用 `==` 比较字符串 | 用 `isEqualToString:` |
| 控制器不释放 | handler 强引用 self | 用 weak proxy 或主动 remove |
| dealloc 崩溃 | KVO 未注销 | add/remove 配对 |
| JS 函数找不到 | 调用时机过早 | 在 loading=NO 后调用 |
| 进度条不更新 | 未观察 estimatedProgress | 添加 KVO 并 showProgress |

**我的提醒**：排查通信问题时，第一步永远是「确认消息到底有没有到达」。在 `didReceiveScriptMessage` 和 JS 的 `postMessage` 前后都打 log，能快速定位是「没发出去」还是「发出去没接住」。不要一上来就怀疑框架 bug，绝大多数情况是自己某一步配置漏了。

---

## 九、检查清单

上线前按此清单逐项确认。

```
┌──────────────────────────────────────────────────────┐
│  WKWebView 通信上线检查清单                            │
│                                                      │
│  [✓] 使用 initWithFrame:configuration: 初始化         │
│  [✓] addScriptMessageHandler 的 name 与 JS 一致       │
│  [✓] JS postMessage 传了参数                         │
│  [✓] 遵循 WKScriptMessageHandler 协议                 │
│  [✓] name 判断使用 isEqualToString                    │
│  [✓] KVO 三个属性均已观察                             │
│  [✓] KVO add/removeObserver 成对                      │
│  [✓] 循环引用已防护 (weak proxy / 主动 remove)         │
│  [✓] evaluateJavaScript 参数已转义                    │
│  [✓] 来源与参数安全校验已加                            │
│  [✓] URL 使用正式地址替换 example.com                 │
└──────────────────────────────────────────────────────┘
```

---

## 十、总结与知识地图

把双向通信的要点整理成一张知识地图。

```
┌──────────────────────────────────────────────────────────┐
│                WKWebView 双向通信知识地图                  │
│                                                          │
│  ┌──────────────────────┐    ┌──────────────────────┐    │
│  │ JS → OC              │    │ OC → JS              │    │
│  │ • messageHandlers    │    │ • evaluateJavaScript │    │
│  │ • postMessage(参数!) │    │ • native_refresh()   │    │
│  │ • didReceive 回调    │    │ • completionHandler  │    │
│  │ • name 用 isEqual    │    │ • JSON 参数传递       │    │
│  └──────────┬───────────┘    └──────────┬───────────┘    │
│             │                           │                │
│             └────────────┬──────────────┘                │
│                          ▼                               │
│  ┌──────────────────────────────────────────────────┐    │
│  │  状态监听 (KVO)                                   │    │
│  │  • loading / title / estimatedProgress            │    │
│  │  • 加载完成时调用 JS                               │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │  工程保障                                         │    │
│  │  • 循环引用防护   • KVO 注销   • 安全校验          │    │
│  │  • 桥接层封装     • 排查清单   • 线程模型          │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

### 10.1 记住这几句话

1. **JS 调 OC 靠 `messageHandlers.XXX.postMessage`**，且必须传参数。
2. **OC 调 JS 靠 `evaluateJavaScript`**，函数要预先定义在全局。
3. **name 判断用 `isEqualToString:`**，别用 `==`。
4. **KVO 监听加载状态**，在 `loading=NO` 后调用 JS 最稳妥。
5. **KVO 必须成对注销**，否则 dealloc 崩溃。
6. **`addScriptMessageHandler:self` 会造成循环引用**，要主动防护。
7. **桥接层要独立封装**，安全校验不能省。

**我的提醒**：这套机制本身不复杂，难点全在工程细节——参数必须传、字符串比较、循环引用、KVO 配对。把这些「隐形规则」做成检查清单，每次接入新的 H5 页面时过一遍，能避免绝大多数低级错误。真正出问题时，按第八节的排查图逐层确认「消息有没有发出、有没有收到、判断有没有生效」，定位速度会快很多。
