# WKURLSchemeHandler 实现 WKWebView 离线资源加载：从零到一

**2019-08-19**

> 面向读者：iOS 工程师、Hybrid 架构负责人。
> 前置知识：了解 WKWebView 基本用法、Objective-C 基础语法。
> 阅读方式：第 1~2 章建立问题与方案全局观，第 3~7 章按顺序实现，第 8~10 章验证与避坑。每章末尾有「我的理解」和「落地清单」。

---

## 目录

- [第 1 章 问题：Hybrid 页面为什么还是慢](#第-1-章-问题hybrid-页面为什么还是慢)
- [第 2 章 方案全景与核心原理](#第-2-章-方案全景与核心原理)
- [第 3 章 离线包的分发与版本控制](#第-3-章-离线包的分发与版本控制)
- [第 4 章 离线包的下载与解压](#第-4-章-离线包的下载与解压)
- [第 5 章 前端配合：相对路径与小 trick](#第-5-章-前端配合相对路径与小-trick)
- [第 6 章 注册 WKURLSchemeHandler](#第-6-章-注册-wkurlschemehandler)
- [第 7 章 实现 Handler：核心四步](#第-7-章-实现-handler核心四步)
- [第 8 章 验证与调试](#第-8-章-验证与调试)
- [第 9 章 方案边界与踩坑清单](#第-9-章-方案边界与踩坑清单)
- [第 10 章 落地清单](#第-10-章-落地清单)

---

## 第 1 章 问题：Hybrid 页面为什么还是慢

### 1.1 Hybrid 为什么「香」

```
Hybrid = Native 容器 + Web 内容

  优势：
  ┌─────────────────────────────────────────────┐
  │ ① 发挥前端表现力                            │
  │    动画、排版、交互迭代速度远超 Native       │
  │                                             │
  │ ② 光明正大地热更新                          │
  │    Web 资源由服务端下发，绕开 App Store 审核 │
  │                                             │
  │ ③ 合理设计下降低跨平台成本                  │
  │    一套 H5 跑 iOS / Android                 │
  └─────────────────────────────────────────────┘
```

### 1.2 但资源加载是硬伤

```
即使接入 CDN，从网络加载一个约 500KB 的 Web App：

  用户点击
     │
     ├─ DNS + TCP + TLS ──→ ~85ms（弱网更久）
     │
     ├─ 下载 HTML ────────→ 网络耗时
     │
     ├─ 下载 JS / CSS ────→ 网络耗时
     │
     └─ 下载图片 ─────────→ 网络耗时
             │
             ▼
        用户明显感受到延迟

  关键：CDN 只能缩短距离，不能消除网络这一跳。
```

```
  有网络加载：  [点击][DNS/TCP][下载500KB][解析][渲染]────→ 看到内容
  本地加载：    [点击][  读本地文件  ][解析][渲染]────────→ 看到内容
                        └── 快出一个数量级 ──┘
```

### 1.3 现有方案的问题：NSURLProtocol 的死穴

```
常见做法：用 NSURLProtocol 拦截 WKWebView 请求并替换

  问题根因：WKWebView 是独立进程
  ┌──────────────────────────────────────────┐
  │ App 进程                WebContent 进程   │
  │  NSURLProtocol   ←✗→   网络请求          │
  │  （拦不到，跨进程）                       │
  └──────────────────────────────────────────┘

  为了拦到，只能调用私有接口：
     WKBrowsingContextController
     registerSchemeForCustomProtocol
        │
        ├─→ 兼容性风险（系统升级可能失效）
        └─→ 上架被拒风险（私有 API 扫描）
```

| 方案 | 是否合规 | 能否只拦目标页面 | 主要问题 |
|---|---|---|---|
| NSURLProtocol + 私有接口 | ❌ | ❌ 全局拦截 | 上架风险、POST body 丢失 |
| hook `handlesURLScheme` | ❌ | ❌ | 私有 API、Cookie 丢失 |
| **自定义 scheme + WKURLSchemeHandler** | ✅ | ✅ 只拦自定义协议 | 需要前端改造路径 |

> **我的理解**：选择方案时最关键的一问是——**「你要拦截的是『所有网络请求』，还是『我自己的资源请求』？」** 如果是后者，完全没必要去 hack 系统网络栈。自定义 scheme 相当于给自己的资源开了一条专用通道，WebKit 原生支持、合规、且天然只影响走这条通道的请求。这是本文方案比 NSURLProtocol 类方案更可靠的根本原因。

### 1.4 本章落地清单

- [ ] 确认目标页面资源体积与网络耗时，量化优化必要性
- [ ] 排查现有工程是否用了 NSURLProtocol / 私有 API，评估替换必要性
- [ ] 确认最低支持系统版本（本方案要求 iOS 11+）

---

## 第 2 章 方案全景与核心原理

### 2.1 整体架构

```
                    ┌──────────────────────────────────────┐
                    │  服务端：对象存储 + CDN               │
                    │   ├─ info.json（版本描述文件）        │
                    │   └─ kernel-<uuid>.zip（离线包）      │
                    └──────────────┬───────────────────────┘
                                   │ ① 启动时拉取 info.json
                                   │ ② 对比版本，下载 zip
                                   ▼
   ┌───────────────────────────────────────────────────────────┐
   │ App 进程                                                  │
   │  ┌─────────────┐   ③ 解压    ┌──────────────────────┐     │
   │  │ Library/    │ ──────────→ │ Documents/           │     │
   │  │ Caches/     │             │ hybrid-package/      │     │
   │  │ <pkg>.zip   │             │ index.html / js/css  │     │
   │  └─────────────┘             └──────────┬───────────┘     │
   │                                          │ ④ 读文件        │
   │  ┌────────────────────────────┐          │                 │
   │  │ 自定义 Handler             │◄─────────┘                 │
   │  │ hybrid-local://            │                           │
   │  └──────────────┬─────────────┘                           │
   └─────────────────┼─────────────────────────────────────────┘
                     │ ⑤ didReceiveResponse/Data
                     ▼
   ┌───────────────────────────────────────────────────────────┐
   │ WebContent 进程：WKWebView 渲染页面                       │
   └───────────────────────────────────────────────────────────┘
```

### 2.2 WKURLSchemeHandler 是什么

Apple 官方文档的定义：

> A protocol for loading resources with URL schemes that WebKit doesn't know how to handle.
>
> 用来加载 WebKit 不知道如何处理的 URL scheme 资源的协议。

翻译成人话：

```
浏览器认识 http:// https:// file:// 等协议。

如果你用了一个它不认识的前缀，比如 hybrid-local://，
WebKit 会说：「这个我不认识，你（App）自己处理吧」
然后回调你注册好的 Handler。
```

```
  WKWebView 请求 hybrid-local://static.example.com/index.html
        │
        ├─ WebKit 查表：这个 scheme 谁负责？
        │
        ├─ 找到 App 注册的 Handler
        │
        ▼
  App 的 Handler 收到 WKURLSchemeTask
        │
        ├─ 解析出文件名 index.html
        ├─ 从本地读出数据
        └─ 把数据"喂"回给 WebKit
```

### 2.3 完整时序

```
用户点击入口
   │
   ├─→ ① App 读取本地 info.json，确认已下载的版本
   │
   ├─→ ② 拼接 URL：hybrid-local://static.example.com/index.html
   │
   ├─→ ③ WKWebView.loadRequest
   │         │
   │         ├─ WebKit 识别 scheme → 回调 Handler
   │         │
   │         ├─ ④ Handler 读本地 index.html → 返回 Data
   │         │
   │         ├─ ⑤ 页面解析，遇到 <script src="//.../main.xxx.js">
   │         │      └─ 相对协议继承 hybrid-local → 再次回调 Handler
   │         │
   │         └─ ⑥ 所有资源本地加载完成 → 渲染
   │
   └─→ ⑦ 页面中的 Ajax 用绝对 URL（https://）→ 正常走网络
```

> **我的理解**：这套方案最巧妙的地方是**「用 URL 的相对性自动分流」**——静态资源写相对路径（自动继承自定义 scheme，走本地），动态请求写绝对路径（http/https，走网络）。前端几乎不用写任何判断代码，只靠路径写法就完成了分流。代价是必须约束前端的资源引用规范，一旦有人写了绝对 URL，那个资源就会走网络，离线化失效。

### 2.4 兼容性

```
iOS 11+ 才支持 WKURLSchemeHandler。
按发布时的系统占比，覆盖约 95% 用户。
剩余约 5% 的兜底方案：
   └─→ 走 CDN 在线加载（降级，不影响功能，只是慢一点）
```

> **我的提醒**：降级路径必须在设计阶段就确定，不要等上线后才发现老系统白屏。最简单的做法是在创建 WKWebView 前判断系统版本，低于 iOS 11 就用原始 https URL 加载同一个页面。

---

## 第 3 章 离线包的分发与版本控制

### 3.1 为什么需要版本控制

```
没有版本控制：
  App 每次启动都下载离线包 → 浪费流量、浪费时间
  App 永远用本地旧包       → 前端发了新版用户看不到

有版本控制：
  用一个 info.json 描述「当前最新包叫什么」
  App 启动时只拉这个很小的 json，对比后决定是否下载
```

```
  体积对比：
    info.json     ~200 B
    offline.zip   ~500 KB

  每次启动只拉 200B，而不是 500KB —— 这就是版本控制的价值。
```

### 3.2 info.json 的结构

```json
{
  "packageName": "kernel-b7e36791-2092-443b-8c49-d934c3aed6ad.zip",
  "fileList": [
    "index.html",
    "logo.a0a62428.png",
    "main.8bfaf9c9.js",
    "main.fd6a9d49.css",
    "manifest.json"
  ]
}
```

| 字段 | 作用 |
|---|---|
| `packageName` | 当前最新离线包的文件名，**包含版本信息**（如 UUID 或 hash） |
| `fileList` | 包内文件清单，可用于完整性校验或预读 |

> **我的理解**：`packageName` 里带版本号（hash / UUID）是关键设计。如果用固定文件名如 `latest.zip`，CDN 缓存会让你拿到旧内容，而且无法同时保留新旧两个版本做回滚。带版本号的文件名天然是「不可变资源」，可以放心设置超长 CDN 缓存。

### 3.3 分发流程

```
前端构建
   │
   ├─→ 产出 dist/ 目录（index.html + 带 hash 的 js/css/图片）
   │
   ├─→ 打包成 kernel-<uuid>.zip
   │
   ├─→ 上传 zip 到对象存储
   │
   └─→ 更新 info.json 中的 packageName
             │
             ▼
       CDN 加速分发
```

**App 端的版本决策流程**：

```
每次启动 App
      │
      ▼
拉取 info.json（约 200B）
      │
      ▼
读出 packageName，拼出本地 zip 路径
      │
      ├─→ 本地已存在该版本？
      │      │
      │      ├─ 是 ──→ 跳过下载，直接用现有解压目录 ✅
      │      │
      │      └─ 否 ──→ 下载 zip → 原子替换解压目录 → 使用新版本
      │
      └─→ 拉取失败？
             └─→ 用现有本地包继续运行（降级，不影响使用）
```

### 3.4 本章落地清单

- [ ] 对象存储 + CDN 作为分发渠道（任何云厂商均可）
- [ ] 制定 `info.json` 字段规范，packageName 必须含版本标识
- [ ] 前端构建流程自动打包上传并更新版本描述文件
- [ ] 保留旧版本包至少一个发布周期，便于回滚

---

## 第 4 章 离线包的下载与解压

### 4.1 目录设计：为什么 zip 和解压目录要分开

```
/Library/Caches/<packageName>.zip     ← 下载的压缩包
/Documents/hybrid-package/            ← 解压后的文件

为什么这样分？
  ┌──────────────────────────────────────────────────────┐
  │ Caches 目录：                                        │
  │   · 系统磁盘紧张时可能被清理                          │
  │   · 放 zip 正合适——清了就从网上重新下载               │
  │                                                      │
  │ Documents 目录：                                      │
  │   · 不会被系统自动清理，会随 iCloud 备份               │
  │   · 放解压后的资源——页面加载必须依赖它                │
  └──────────────────────────────────────────────────────┘
```

> **我的理解**：这个目录选择不是随意的。把解压产物放 Caches 会导致用户在磁盘紧张时突然白屏；把 zip 放 Documents 则会让 App 占用不必要的备份空间。按「丢了能否重建」来决定放哪里，是个通用原则。

### 4.2 完整实现

```objective-c
#import "SSZipArchive.h"
#import "AFNetworking.h"

// ---------- 1. 构造 zip 保存路径 ----------
NSString *savePath = [NSSearchPathForDirectoriesInDomains(
    NSCachesDirectory, NSUserDomainMask, YES) firstObject];
savePath = [savePath stringByAppendingPathComponent:packageName];

// ---------- 2. 版本去重：已存在则跳过下载 ----------
NSFileManager *fileManager = [NSFileManager defaultManager];
if ([fileManager fileExistsAtPath:savePath]) {
    // 该版本已下载，直接复用，跳过后续流程
    return;
}

// ---------- 3. 发起下载 ----------
AFHTTPSessionManager *session = [[AFHTTPSessionManager manager] init];
NSURLSessionDownloadTask *downloadTask = [session
    downloadTaskWithRequest:[NSURLRequest requestWithURL:
        [NSURL URLWithString:PACKAGE_DOWNLOAD_URL]]
    progress:^(NSProgress * _Nonnull downloadProgress) {
        // 进度回调（可上报监控）
        NSLog(@"下载进度: %f",
              downloadProgress.completedUnitCount /
              (downloadProgress.totalUnitCount / 1.0));
    }
    destination:^NSURL * _Nonnull(NSURL * _Nonnull targetPath,
                                   NSURLResponse * _Nonnull response) {
        // 关键：在 destination block 中指定保存路径
        return [NSURL fileURLWithPath:savePath];
    }
    completionHandler:^(NSURLResponse * _Nonnull response,
                        NSURL * _Nullable filePath,
                        NSError * _Nullable error) {
        if (error) {
            // 下载失败：这里必须处理，否则会静默使用旧包
            NSLog(@"离线包下载失败: %@", error);
            return;
        }

        // ---------- 4. 解压 ----------
        NSString *extraPath = [NSSearchPathForDirectoriesInDomains(
            NSDocumentDirectory, NSUserDomainMask, YES) firstObject];
        extraPath = [extraPath stringByAppendingPathComponent:@"hybrid-package"];

        // 先清理旧目录
        if ([fileManager fileExistsAtPath:extraPath]) {
            [fileManager removeItemAtPath:extraPath error:nil];
        }
        [fileManager createDirectoryAtPath:extraPath
               withIntermediateDirectories:YES
                                attributes:nil
                                     error:nil];

        // 解压
        BOOL ok = [SSZipArchive unzipFileAtPath:savePath
                                  toDestination:extraPath];
        if (!ok) {
            NSLog(@"离线包解压失败");
        }
    }];
[downloadTask resume];
```

### 4.3 四个关键点拆解

```
① 路径构造
   NSSearchPathForDirectoriesInDomains(NSCachesDirectory, ...)
   → 拿到 Caches 根目录，拼上 packageName
   → 不同版本的包文件名不同，天然共存

② 版本去重
   fileExistsAtPath:
   → 已存在就跳过，避免重复下载

③ 指定保存位置
   在 destination block 返回 savePath
   → 这是 AFNetworking 下载 API 的约定，写在别处无效

④ 解压前清理
   removeItemAtPath: → createDirectory → unzipFile
   → 保证解压目录干净，不残留旧版本文件
```

**下载解压的完整时序**：

```
App启动 ──→ 拉info.json ──→ 对比版本 ──┬─→ 版本相同 ──→ 直接加载本地包
                                        │
                                        └─→ 版本不同
                                              │
                                              ▼
                                        发起 zip 下载
                                              │
                            ┌─────────────────┴─────────────────┐
                            ▼                                   ▼
                        下载成功                            下载失败
                            │                                   │
                            ▼                                   ▼
                    存到 Caches/                          上报失败
                            │                                   │
                            ▼                                   ▼
                    解压到临时目录                      继续使用旧包
                            │
                     ┌──────┴──────┐
                     ▼             ▼
                  解压成功       解压失败
                     │             │
                     ▼             ▼
              原子替换正式目录   删除临时目录
                     │             │
                     ▼             ▼
                  使用新包      继续使用旧包
```

> **我的理解（重要改进）**：原文代码是「先删旧目录，再解压」。这有个隐患——**如果解压失败，旧包已经被删了，用户直接白屏**。更稳妥的做法是解压到一个临时目录 `hybrid-package-new/`，成功后用 `rename` 原子替换旧目录，失败则保留旧包继续用。代码改动不大，但把「可能白屏」变成了「最差只是没更新」：
>
> ```objective-c
> NSString *tmpPath = [docPath stringByAppendingPathComponent:@"hybrid-package-new"];
> NSString *finalPath = [docPath stringByAppendingPathComponent:@"hybrid-package"];
> // 解压到 tmpPath ...
> if (success) {
>     if ([fileManager fileExistsAtPath:finalPath]) {
>         [fileManager removeItemAtPath:finalPath error:nil];
>     }
>     [fileManager moveItemAtPath:tmpPath toPath:finalPath error:nil]; // 原子替换
> }
> ```
>
> 注意：这个替换窗口极小（毫秒级），如果用户恰好在替换瞬间打开页面，仍可能失败。生产环境可以加一个「当前正在使用的版本目录」引用计数，加载完成后再删除旧目录。

### 4.4 本章落地清单

- [ ] zip 存 Caches，解压产物存 Documents
- [ ] 用 `packageName` 做版本去重
- [ ] 下载失败、解压失败都要打点上报，不能静默
- [ ] 解压改为临时目录 + 原子替换，避免解压失败导致白屏
- [ ] 保留旧版本至少一个周期，支持回滚

---

## 第 5 章 前端配合：相对路径与小 trick

### 5.1 核心约定：按资源类型选路径写法

```
静态资源（走本地）→ 相对 URL
   <img src="//static.example.com/logo.a0a62428.png">
   <script src="//static.example.com/main.8bfaf9c9.js">
   <link href="//static.example.com/main.fd6a9d49.css">

动态请求（走网络）→ 绝对 URL
   fetch("https://api.example.com/data")
   <form action="https://api.example.com/submit">
```

```
  URL 解析规则：

  //static.example.com/logo.png     ← 省略协议，继承当前页面的 scheme
        │
        ├─ 当前页面是 hybrid-local:// → 解析为 hybrid-local://static.example.com/logo.png
        │                                └─→ 走本地 Handler ✅
        │
        └─ 当前页面是 https://      → 解析为 https://static.example.com/logo.png
                                       └─→ 走网络（在线降级） ✅

  同一个前端包，两种运行环境，无需改代码 —— 这就是「无创」的含义。
```

> **我的提醒**：这里有个容易踩的坑。`//host/path` 这种「协议相对 URL」在现代前端实践中已经被部分规范不推荐（尤其 HTTPS 页面引用 HTTP 资源会有混合内容问题），但在这个场景下它恰好是最优解。要在团队规范里写清楚**为什么**必须用这种写法，否则会有同学「好心」把它改成完整 `https://`，导致离线化静默失效。

### 5.2 跨域设置

```
自定义 scheme 与 https 域名不同源，动态请求会触发跨域检查
   └─→ 后端需要允许 hybrid-local://static.example.com 这个 Origin
```

```
跨域发生的完整链路：

  离线页面（Origin = hybrid-local://static.example.com）
        │
        │  fetch("https://api.example.com/data")
        │
        ▼
  浏览器检查 Origin 与目标的同源策略
        │
        ├─→ 服务端未配置 CORS → ❌ 请求被拦截，Ajax 全部失败
        │
        └─→ 服务端返回 Access-Control-Allow-Origin
              且包含该 Origin → ✅ 请求成功
```

```
  服务端 CORS 配置示意：
    Access-Control-Allow-Origin: hybrid-local://static.example.com
    或按需返回具体 Origin（不要用 *，如果带 Cookie）

  原文的做法：后端域名本身就配置了可跨域，自定义 scheme 沿用了同源策略的host 部分，
  因此能通过验证。
```

### 5.3 加载入口：一行 trick

```objective-c
NSString *baseURL = @"hybrid-local://static.example.com/";
NSString *loadUrlString = [NSString stringWithFormat:@"%@%@",
                           baseURL, @"index.html"];
[self.webView loadRequest:[NSURLRequest requestWithURL:
                           [NSURL URLWithString:loadUrlString]]];
```

```
  hybrid-local://static.example.com/index.html
       │         │              │
       │         │              └─ 路径：映射到本地文件名
       │         └─ host：保持与线上一致，满足跨域校验
       └─ scheme：触发自定义 Handler
```

### 5.4 本章落地清单

- [ ] 前端所有静态资源改为 `//host/path` 协议相对路径
- [ ] 所有动态请求保持 `https://` 绝对 URL
- [ ] 后端 CORS 允许自定义 scheme 的 Origin
- [ ] 灰度前检查构建产物，确认没有漏网的绝对静态资源 URL
- [ ] 在线降级路径：低系统版本直接用 https URL 加载同一页面

---

## 第 6 章 注册 WKURLSchemeHandler

### 6.1 注册代码

```objective-c
// 1. 创建配置
WKWebViewConfiguration *webViewConfiguration =
    [[WKWebViewConfiguration alloc] init];

// 2. 注册 Handler：告诉 WebKit 这个 scheme 由我处理
[webViewConfiguration setURLSchemeHandler:[[HBYWKURLSchemeHandler alloc] init]
                            forURLScheme:@"hybrid-local"];

// 3. 其他配置...

// 4. 用 configuration 初始化 WKWebView
WKWebView *webView = [[WKWebView alloc]
    initWithFrame:self.view.frame
    configuration:webViewConfiguration];
```

### 6.2 注册时机与作用域

```
注册时机：必须在 WKWebView 初始化「之前」
   └─→ configuration 是 init 时传入的，之后改动无效

作用域：只对「当前这个 WKWebView」生效
   ├─→ 不影响其他 WebView
   ├─→ 不影响第三方页面
   └─→ 这正是它比 NSURLProtocol 安全的地方
```

```
  ┌─────────────── App ───────────────┐
  │  WebView A (注册了 Handler)  ← hybrid-local:// 走本地
  │  WebView B (未注册)          ← https:// 正常网络
  │  第三方 SDK 的 WebView       ← 完全不受影响
  └───────────────────────────────────┘
```

> **我的提醒**：`forURLScheme:` 传的 scheme 必须全小写，且不能是系统保留的 `http` / `https` / `file` 等——传保留值会直接抛异常。另外，同一个 scheme 重复注册会覆盖前一个 handler，如果工程里有多个模块都注册，建议收口到一个地方统一管理。

---

## 第 7 章 实现 Handler：核心四步

### 7.1 协议要求

`WKURLSchemeHandler` 协议要求实现两个方法：

```objective-c
// 开始加载：必须实现
- (void)webView:(WKWebView *)webView
startURLSchemeTask:(id<WKURLSchemeTask>)urlSchemeTask;

// 停止加载：必须实现（原文未展开，这里补上）
- (void)webView:(WKWebView *)webView
stopURLSchemeTask:(id<WKURLSchemeTask>)urlSchemeTask;
```

### 7.2 头文件

```objective-c
// HBYWKURLSchemeHandler.h
#import <WebKit/WebKit.h>

@interface HBYWKURLSchemeHandler : NSObject <WKURLSchemeHandler>

/// 离线包解压后的根目录，外部传入，便于统一管理路径
@property (nonatomic, copy) NSString *packageRootPath;

@end
```

### 7.3 四步流程

```
WKURLSchemeTask 进来
   │
   ├─ ① 从 request.URL 解析出本地文件名
   │
   ├─ ② 拼接本地路径，读出 NSData，推断 MIME
   │
   ├─ ③ 构造 NSHTTPURLResponse（状态码 200 + Content-type + Content-length）
   │
   └─ ④ 回调 didReceiveResponse → didReceiveData → didFinish
                                                    └── 不调用会一直转圈
```

**数据流向图**——请求怎样一步步变成 WebKit 能用的响应：

```
  WKURLSchemeTask（WebKit 给的"工单"）
        │
        │  request.URL = hybrid-local://static.example.com/main.8bfaf9c9.js
        ▼
  ┌─────────────────────────────────────────┐
  │ ① 解析                                  │
  │    lastPathComponent → main.8bfaf9c9.js │
  └──────────────────┬──────────────────────┘
                     ▼
  ┌─────────────────────────────────────────┐
  │ ② 读文件                                │
  │    Documents/hybrid-package/            │
  │      + main.8bfaf9c9.js                 │
  │    → NSData（文件内容）                  │
  │    → MIME（application/javascript）      │
  └──────────────────┬──────────────────────┘
                     ▼
  ┌─────────────────────────────────────────┐
  │ ③ 构造 Response（只要元信息）            │
  │    statusCode: 200                      │
  │    Content-type: application/javascript │
  │    Content-length: 12345                │
  └──────────────────┬──────────────────────┘
                     ▼
  ┌─────────────────────────────────────────┐
  │ ④ 三次回调                              │
  │    didReceiveResponse → 元信息          │
  │    didReceiveData     → 文件内容        │
  │    didFinish          → 结束信号        │
  └──────────────────┬──────────────────────┘
                     ▼
              WebKit 渲染页面
```

### 7.4 完整实现

```objective-c
// HBYWKURLSchemeHandler.m
#import "HBYWKURLSchemeHandler.h"
#import <MobileCoreServices/MobileCoreServices.h>

@implementation HBYWKURLSchemeHandler

#pragma mark - WKURLSchemeHandler

- (void)webView:(WKWebView *)webView
startURLSchemeTask:(id<WKURLSchemeTask>)urlSchemeTask {
    NSURL *requestURL = urlSchemeTask.request.URL;
    NSLog(@"拦截到请求: %@", requestURL);

    // ---------- ① 确定文件名 ----------
    // 构建产物是 flatten 结构时，最后一个路径部件就是文件名
    NSString *localFileName = [requestURL lastPathComponent];

    // ---------- ② 读取本地文件 ----------
    NSString *localFilePath = [self.packageRootPath
        stringByAppendingPathComponent:localFileName];

    BOOL isDirectory = NO;
    if (![[NSFileManager defaultManager] fileExistsAtPath:localFilePath
                                             isDirectory:&isDirectory]
        || isDirectory) {
        // 文件不存在 → 返回 404，别让页面一直等
        [self respondNotFound:urlSchemeTask forURL:requestURL];
        return;
    }

    NSFileHandle *file = [NSFileHandle fileHandleForReadingAtPath:localFilePath];
    NSData *data = [file readDataToEndOfFile];
    [file closeFile];

    NSString *fileMIME = [self mimeTypeForPath:localFilePath];

    // ---------- ③ 构造 Response ----------
    // 注意：数据不在 Response 里，Response 只描述元信息
    NSDictionary *headers = @{
        @"Content-type":   fileMIME,
        @"Content-length": [@(data.length) stringValue]
    };
    NSHTTPURLResponse *response =
        [[NSHTTPURLResponse alloc] initWithURL:requestURL
                                    statusCode:200
                                   HTTPVersion:@"HTTP/1.1"
                                  headerFields:headers];

    // ---------- ④ 回调给 WebKit ----------
    [urlSchemeTask didReceiveResponse:response];
    [urlSchemeTask didReceiveData:data];
    [urlSchemeTask didFinish];   // ← 必须调用！
}

- (void)webView:(WKWebView *)webView
stopURLSchemeTask:(id<WKURLSchemeTask>)urlSchemeTask {
    // 页面取消加载（比如快速跳转）时回调。
    // 此处只需停止工作，不要再加 didFinish——task 可能已释放。
}

#pragma mark - Private

- (NSString *)mimeTypeForPath:(NSString *)path {
    if (![[NSFileManager defaultManager] fileExistsAtPath:path]) {
        return nil;
    }
    CFStringRef UTI = UTTypeCreatePreferredIdentifierForTag(
        kUTTagClassFilenameExtension,
        (__bridge CFStringRef)[path pathExtension],
        NULL);
    CFStringRef mimeType = UTTypeCopyPreferredTagWithClass(UTI, kUTTagClassMIMEType);
    CFRelease(UTI);
    if (!mimeType) {
        return @"application/octet-stream";
    }
    return (__bridge NSString *)mimeType;
}

- (void)respondNotFound:(id<WKURLSchemeTask>)task
                 forURL:(NSURL *)url {
    NSHTTPURLResponse *response =
        [[NSHTTPURLResponse alloc] initWithURL:url
                                    statusCode:404
                                   HTTPVersion:@"HTTP/1.1"
                                  headerFields:@{@"Content-type": @"text/plain"}];
    [task didReceiveResponse:response];
    [task didFinish];
}

@end
```

### 7.5 逐步解释

**第 ① 步：确定文件**

```objective-c
NSString *localFileName = [requestURL lastPathComponent];
```

原文的前端构建产物是 **flatten（扁平）结构**：

```
dist/
  ├─ index.html
  ├─ logo.a0a62428.png
  ├─ main.8bfaf9c9.js
  └─ main.fd6a9d49.css
       └─→ 取 lastPathComponent 就能直接映射到本地文件名
```

如果你的产物有目录层级（`assets/js/main.js`），需要先去掉 URL 中的 host 部分，再拼到包根目录下，并校验路径不能跳出根目录（`../` 攻击）。

**第 ② 步：MIME 推断**

用 MobileCoreServices 的 UTI 接口，根据文件扩展名查 MIME type。查不到时兜底为 `application/octet-stream`。

**第 ③ 步：Response 与 Data 分离**

```
常见误解：把数据放进 Response
  ❌ NSHTTPURLResponse 里没有 data 参数

正确做法：
  Response  = 元信息（状态码、Content-type、Content-length）
  Data      = 文件内容，通过 didReceiveData: 单独送
```

**第 ④ 步：三个回调缺一不可**

```
didReceiveResponse ──→ 告诉 WebKit「响应头在这」
        │
        ▼
didReceiveData     ──→ 告诉 WebKit「数据在这」
        │
        ▼
didFinish          ──→ 告诉 WebKit「完了」
        │
        └─→ 漏掉这个，Safari 调试器里会看到资源一直处于 loading
```

**正常 vs 漏调 didFinish 的时序对比**：

```
正常：
  WebKit请求 → Response → Data → Finish → 页面继续解析 → 渲染完成 ✅
                                    │
                              WebKit 知道可以收尾了

漏掉 Finish：
  WebKit请求 → Response → Data → (无 Finish) → ???
                                    │
                                    └─→ WebKit 一直等"结束信号"
                                        资源状态永远 loading
                                        页面卡住，但最终可能超时 ❌
```

> **我的理解（原文未覆盖的实战点）**：
>
> 1. **`stopURLSchemeTask` 必须实现**。原文只讲了 start，但协议要求两个方法都实现，否则用户快速跳转、页面取消加载时可能崩溃或资源泄漏。注意 stop 之后不要再调 `didFinish`，此时 task 可能已失效。
>
> 2. **文件不存在要返回 404**。原文代码没处理这个分支，本地缺文件时 task 会一直挂着，页面转圈。返回 404 至少能让前端走 onerror 逻辑。
>
> 3. **线程安全**。`WKWebViewConfiguration` 有 `schemeHandlerQueue` 属性，不设置时回调在主线程。如果文件 IO 较重（大图片），建议指定一个串行队列，避免阻塞主线程；但要注意同一 task 的多个回调必须在同一队列。
>
> 4. **路径穿越风险**。如果用 URL path（而非 lastPathComponent）拼本地路径，一定要做 `standardizedURL` 校验，防止 `hybrid-local://host/../../etc/passwd` 这类请求读到沙盒外的文件。

### 7.6 本章落地清单

- [ ] `.h` 遵循 `WKURLSchemeHandler`，暴露包根目录
- [ ] `.m` 实现 start / stop 两个方法
- [ ] 文件不存在返回 404，不静默挂起
- [ ] 三个回调（Response / Data / Finish）齐全
- [ ] 视资源大小决定是否指定 `schemeHandlerQueue`
- [ ] 若用完整 path 映射文件，必须校验路径穿越

---

## 第 8 章 验证与调试

### 8.1 用 Safari 远程调试

```
Mac Safari → 开发 → 选择设备 → 选择页面 → 开始检查

  在 Network 面板中：
  ┌────────────────────────────────────────────────┐
  │ 资源 URL                        来源           │
  │ hybrid-local://static.../index.html  本地      │
  │ hybrid-local://static.../main.js    本地      │
  │ https://api.example.com/data        网络      │
  └────────────────────────────────────────────────┘

  验证点：
  ① 静态资源 URL 前缀是否为 hybrid-local://
  ② 资源 Size 是否显示为本地读出的大小
  ③ 是否所有资源都成功（无红色失败项）
  ④ 动态请求是否仍走 https
```

### 8.2 验证清单

```
功能验证
  ├─ 首次启动：下载 + 解压 → 页面正常显示
  ├─ 二次启动：跳过下载 → 直接显示（检查是否真的没发下载请求）
  ├─ 前端发版：info.json 更新 → App 下载新包 → 显示新内容
  ├─ 断网状态：已下载包 → 页面仍可打开；动态请求失败但不白屏
  └─ 低系统版本：降级走 https → 页面正常显示

异常验证
  ├─ 删除本地解压目录 → 是否返回 404 而非无限 loading
  ├─ 下载中断 → 是否保留旧包继续可用
  ├─ 解压失败 → 旧包是否还在
  └─ 快速跳转页面 → stop 回调是否安全

性能指标
  ├─ 首屏时间对比（在线 vs 离线）
  └─ 磁盘占用、内存峰值
```

> **我的理解**：把「断网打开」作为必测项。离线包的终极价值不是「快一点」，而是「没网也能用」。如果断网时页面因为某个漏网的绝对 URL 资源而卡住，说明前端路径规范没落实到位。

---

## 第 9 章 方案边界与踩坑清单

### 9.1 适用场景

| 场景 | 是否适用 | 原因 |
|---|---|---|
| 活动页 / 营销页（静态为主） | ✅ 非常适合 | 资源固定，离线收益最大 |
| 内部工具 / 帮助中心 | ✅ 适合 | 更新频率低 |
| 强动态内容（信息流、IM） | ⚠️ 需拆分 | 骨架离线，数据走网络 |
| 需要实时性的页面 | ❌ 不适合 | 本地包天然滞后 |
| iOS 10 及以下用户 | ❌ 需降级 | API 不支持 |

### 9.2 五个坑

```
坑1：前端写了绝对 URL 的静态资源
   └─→ 静默走网络，离线化失效
   └─→ 解法：构建后扫描产物，禁止静态资源出现 http/https 前缀

坑2：解压失败导致白屏
   └─→ 解法：临时目录 + 原子替换（见 4.3）

坑3：忘记 didFinish
   └─→ 资源一直 loading，页面卡住
   └─→ 解法：所有分支都要走回调，404 分支也不能漏

坑4：跨域配置遗漏
   └─→ 自定义 scheme 的 Origin 不在白名单，Ajax 全部失败
   └─→ 解法：服务端 CORS 提前配置并验证

坑5：Caches 被系统清理
   └─→ zip 没了但解压产物还在，不影响使用；下次启动重新下载即可
   └─→ 但如果把解压产物也放 Caches，用户会白屏
```

**五个坑在链路上的分布**——每个环节各有一个高发问题：

```
  前端构建 ──→ 服务端分发 ──→ App下载解压 ──→ Handler实现 ──→ 运行时
     │              │              │              │            │
     ▼              ▼              ▼              ▼            ▼
   坑1:          坑4:           坑2:           坑3:        坑5:
  绝对URL       跨域遗漏       先删后解压     漏didFinish   Caches清理
     │              │              │              │            │
     ▼              ▼              ▼              ▼            ▼
  静默走网络    Ajax全失败     解压失败白屏   资源卡loading  产物丢失白屏
```

### 9.3 与其他方案的关系

```
本方案（自定义 scheme）：
  ✅ 合规、公开 API、只影响自己的 WebView
  ❌ 要求前端改造资源路径

hook handlesURLScheme 方案：
  ✅ 前端零改造，可拦截 http/https
  ❌ 私有 API、上架风险、Cookie/body 丢失

  选择建议：
    能推动前端改造 → 优先自定义 scheme
    前端完全改不动 → 才评估 hook 方案，并做动态开关兜底
```

> **我的理解**：这套方案的价值排序应该是「合规 > 可控 > 性能」。自定义 scheme 在合规和可控上都胜出，性能上也不输（本地文件读取本身就快）。只有当前端改造成本真的不可接受时，才值得用合规风险去换那点改造工作量。

---

## 第 10 章 落地清单

按依赖顺序执行：

| 顺序 | 事项 | 负责方 |
|---|---|---|
| 1 | 确定离线包内容边界，前端改造静态资源为相对路径 | 前端 |
| 2 | 搭建对象存储 + CDN，制定 info.json 规范 | 后端 / 运维 |
| 3 | 构建流程自动化：打包 → 上传 → 更新版本描述 | 前端 / CI |
| 4 | 实现版本检查 + 下载 + 解压（含原子替换） | iOS |
| 5 | 实现 WKURLSchemeHandler（含 404、stop、线程） | iOS |
| 6 | 注册 Handler，拼接入口 URL | iOS |
| 7 | 服务端 CORS 配置 | 后端 |
| 8 | Safari 远程调试验证资源来源 | iOS |
| 9 | 断网 / 降级 / 发版 / 异常四项验收 | 测试 |

**验收指标**：

```
功能：静态资源 100% 从 hybrid-local:// 加载
性能：首屏时间较在线加载显著下降
稳定性：断网可打开、解压失败不影响旧包、低版本可降级
合规：无私有 API 调用（用工具扫描确认）
```

---

## 总结

```
  一句话原理：
  自定义一个 WebKit 不认识的 scheme，把「静态资源走本地」这件事
  变成一次普通的 URL 解析，而不是一次网络拦截。

  ┌─────────────────────────────────────────────┐
  │ 版本控制 → 只拉 info.json，按需下载          │
  │ 分离存储 → Caches 放 zip，Documents 放产物   │
  │ 相对路径 → 自动分流，前端几乎无创             │
  │ 原子替换 → 更新失败也不白屏                   │
  │ 公开 API → 无上架风险                        │
  └─────────────────────────────────────────────┘
```

> **我的一句话理解**：好的技术方案不是「想办法拦住系统」，而是「给系统一个它能理解的新入口」。WKURLSchemeHandler 没有对抗 WebKit 的网络栈，只是告诉它「这种地址你别管，我来处理」——于是既拿到了本地加载的性能，又保住了合规和可控。
