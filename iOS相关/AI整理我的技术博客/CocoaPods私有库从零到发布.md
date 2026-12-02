# CocoaPods 私有库从零到发布

**2019-12-01**

面向读者：有一定 iOS 开发经验、希望把业务代码组件化并通过 CocoaPods 在多个工程间复用的开发者。本文假设你熟悉 Objective-C、Git 基本操作以及 Xcode 工程结构。

---

## 一、为什么需要私有库

在讲具体命令之前，先弄清楚我们要解决的问题。假设你有三个 App 工程，它们都要用到同一套网络层封装、同一组基础 UI 控件。最朴素的做法是把代码拷贝三份，但很快就会遇到麻烦：一处修了 bug，另外两处还是旧的；某个工程里加了新功能，想同步回去要手动比对。

组件化要解决的核心矛盾就是：**代码的物理位置是分散的，但逻辑上应该是同一份**。CocoaPods 通过「描述文件 + 版本标签 + 仓库索引」这套机制，让每个工程都能声明自己依赖哪个组件、哪个版本，而组件本身只维护一份。

```text
┌───────────────────────┐         ┌───────────────────────┐
│       App 工程 A       │         │       App 工程 B       │
│  Podfile: pod 'Core'   │         │  Podfile: pod 'Core'   │
└───────────┬───────────┘         └───────────┬───────────┘
            │                                 │
            │   pod install                   │   pod install
            ▼                                 ▼
     ┌──────────────────────────────────────────────┐
     │            同一个组件仓库 Core                │
     │   tag 0.1.0 ── tag 0.1.1 ── tag 0.2.0        │
     └──────────────────────────────────────────────┘
```

私有库（private pod）和公开库在技术上没有本质区别，区别只在于「spec 仓库的地址是否对外可见」。公司内部的代码不能放到公网，于是就要自己搭一个 spec 仓库来存放组件的「说明书」。

### 1.1 三个角色要分清

很多人一开始就被 spec、repo、source 这几个词绕晕。先用一张图把角色关系理清楚：

```text
┌──────────────┐   描述   ┌──────────────┐   索引   ┌──────────────┐
│  组件代码仓库  │ ──────▶ │  .podspec 文件 │ ──────▶ │  Spec 仓库    │
│ (source repo) │         │ (说明书)      │         │ (specs repo)  │
└──────────────┘         └──────────────┘         └──────┬───────┘
        ▲                                                  │
        │  pod 'Core' 时按图索骥                            │
        └──────────────────────────────────────────────────┘
```

- **组件代码仓库**：真正放 `.h`、`.m`、资源文件的地方，每个版本对应一个 Git tag。
- **`.podspec` 文件**：组件的说明书，声明名字、版本、代码从哪取、依赖谁、资源在哪。
- **Spec 仓库**：一个只存放大量 `.podspec` 文件的 Git 仓库，相当于「组件应用商店」。它本身不存代码。

我的理解：把这三个角色类比成「商品、说明书、货架」就很好记。组件代码是商品，podspec 是贴在商品上的说明书，Spec 仓库是摆满说明书的货架。`pod install` 的过程就是「先翻货架找到说明书，再按说明书上的地址去取商品」。

### 1.2 一条命令背后的完整链路

执行 `pod install` 时，CocoaPods 内部做了很多事，理解这条链路对排错非常关键：

```text
┌─────────────────────────────────────────────────┐
│ 1. 读取 Podfile 顶部 source 声明的地址             │
└───────────────────────┬─────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────┐
│ 2. 在本地 ~/.cocoapods/repos 查找对应 spec 仓库   │
└───────────────────────┬─────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────┐
│ 3. 在 spec 仓库中检索 'Core' 的所有版本            │
└───────────────────────┬─────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────┐
│ 4. 解析依赖关系，做版本仲裁，生成 Podfile.lock     │
└───────────────────────┬─────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────┐
│ 5. 按 source 地址拉取代码，集成进工程              │
└─────────────────────────────────────────────────┘
```

我的提醒：第 2 步依赖本地缓存，所以当你新加了一个私有 spec 仓库地址却没执行 `pod repo add` 时，会报「找不到该 spec」。这不是网络问题，而是本地根本没有这份索引。

---

## 二、环境准备：安装 CocoaPods

万丈高楼平地起，先把 CocoaPods 装好。这一节把安装过程拆成五步，每一步都给出命令和校验方法。

### 2.1 第一步：升级 RubyGems

CocoaPods 本身是一个 Ruby gem，所以先保证 RubyGems 是最新的：

```bash
sudo gem update --system
```

如果报错，先重复执行一次。很多情况下是网络抖动导致的。如果反复失败，换个安装路径再试：

```bash
sudo gem update -n /usr/local/bin --system
```

```text
┌──────────────────────┐
│  执行 gem update      │
└──────────┬───────────┘
           ▼
     ┌─────────────┐
     │  报错了吗？   │
     └──┬───────┬──┘
        │是     │否
        ▼       ▼
┌───────────────┐  ┌──────────────┐
│ 重复执行一次   │  │ 进入下一步     │
└───────┬───────┘  └──────────────┘
        │仍报错
        ▼
┌────────────────────────────────┐
│ gem update -n /usr/local/bin    │
│        --system                 │
└────────────────────────────────┘
```

我的理解：`-n /usr/local/bin` 是指定 gem 可执行文件的安装目录。macOS 系统自带的 Ruby 目录有权限限制，把可执行文件装到 `/usr/local/bin` 能绕开不少权限问题。这不是可选项，而应该成为你在 Mac 上装 gem 的习惯。

### 2.2 第二步：切换到国内数据源

默认的 `https://rubygems.org/` 在国内访问很慢，换成国内镜像：

```bash
# 删除原源
gem sources --remove https://rubygems.org/

# 添加国内源
gem sources -a https://gems.ruby-china.com

# 查看当前源，确认只剩一个
gem sources -l
```

```text
┌─────────────────────────────────┐
│      gem sources -l 期望输出      │
├─────────────────────────────────┤
│ *** CURRENT SOURCES ***         │
│                                 │
│ https://gems.ruby-china.com     │
└─────────────────────────────────┘
```

我的提醒：`gem sources -l` 一定要确认输出里**只有**国内源。如果旧源没删干净，安装时 RubyGems 仍可能去访问慢的源，你会误以为镜像没生效。看到两个源就要回头检查 `--remove` 是否执行成功。

### 2.3 第三步：安装 CocoaPods

```bash
sudo gem install -n /usr/local/bin cocoapods
```

这一步会安装 CocoaPods 主体以及它依赖的一堆 gem，耗时取决于网速。

### 2.4 第四步：修改 spec 仓库托管地址

安装完成后，CocoaPods 默认会去 GitHub 拉官方 spec 仓库，在国内同样很慢。可以移除默认 master 仓库，改用国内镜像：

```bash
# 移除原地址
pod repo remove master

# 添加国内镜像地址（二选一，按可用性选择）
pod repo add master https://example.com/your-specs-mirror.git

# 更新托管文件
pod repo update
```

```text
┌─────────────────────┐         ┌─────────────────────────┐
│  默认 master 仓库    │  remove │  国内镜像 spec 仓库       │
│  (GitHub，慢)        │ ───────▶│  (国内镜像仓库)           │
└─────────────────────┘         └────────────┬────────────┘
                                             │ pod repo update
                                             ▼
                               ┌─────────────────────────┐
                               │  ~/.cocoapods/repos/     │
                               │  索引更新到本地           │
                               └─────────────────────────┘
```

我的提醒：镜像地址是有生命周期的，网上流传的镜像随时可能失效。真正稳妥的做法是：先 `pod repo add` 试一下，能成功 clone 再用。`pod repo update` 会比较慢，因为它要把整个 spec 仓库的提交历史拉下来，耐心等待即可。

### 2.5 第五步：验证安装结果

```bash
pod --version
```

能输出版本号就说明安装成功。如果提示 command not found，检查 `/usr/local/bin` 是否在 `PATH` 里。

```text
┌──────────────────────────────────────────────┐
│              安装检查清单                      │
├──────────────────────────────────────────────┤
│ [ ] gem update --system 成功                  │
│ [ ] gem sources -l 只剩国内源                 │
│ [ ] gem install cocoapods 成功                │
│ [ ] pod repo remove master 成功               │
│ [ ] pod repo update 成功                      │
│ [ ] pod --version 输出版本号                  │
└──────────────────────────────────────────────┘
```

---

## 三、速度优化：让 pod install 快起来

装好之后，很多人抱怨 `pod install` 慢。慢的根源往往是访问 GitHub 和 CocoaPods CDN。这一节给出两个加速手段。

### 3.1 为代理配置本地 socks5 端口

如果你使用 ClashX 这类代理工具，默认未必开启 socks5 端口。打开 ClashX → 配置 → 打开本地配置文件，找到 `config.yaml`，加入下面这一行后重启 ClashX：

```yaml
socks-port: 7891
```

```text
┌──────────────────────────────────────┐
│            ClashX 配置目录             │
├──────────────────────────────────────┤
│  config.yaml                         │
│    ├─ port: 7890        (http 代理)   │
│    └─ socks-port: 7891  (需手动添加)   │
│                                      │
│  修改后必须重启 ClashX 才生效          │
└──────────────────────────────────────┘
```

我的提醒：改完配置一定要重启代理工具，否则新增的端口不会监听。判断端口是否已经起来，可以用 `lsof -i :7891` 看一下有没有进程占用。

### 3.2 为 GitHub 设置默认代理

让 Git 访问 GitHub 时自动走本地 socks5 代理：

```bash
git config --global http.https://github.com.proxy socks5://127.0.0.1:7891
```

```text
┌──────────────────┐   git clone/pull   ┌────────────────────┐
│  git 客户端       │ ────────────────▶ │ github.com          │
│                  │                    │  (经 socks5 代理)   │
└────────┬─────────┘                    └────────────────────┘
         │
         │ 读取 ~/.gitconfig
         ▼
┌─────────────────────────────────────────┐
│ [http "https://github.com"]             │
│     proxy = socks5://127.0.0.1:7891     │
└─────────────────────────────────────────┘
```

我的理解：这条配置只对 `https://github.com` 生效，不会影响其他域名的 Git 操作。这是好事——公司内网仓库走直连，只有 GitHub 走代理，互不干扰。如果哪天不用代理了，用 `git config --global --unset http.https://github.com.proxy` 撤销即可。

```text
┌─────────────────────────────────────────────┐
│              加速效果对比                     │
├──────────────┬──────────────┬────────────────┤
│  场景         │ 未加速        │ 加速后          │
├──────────────┼──────────────┼────────────────┤
│  gem 安装     │ 经常超时      │ 国内镜像，稳定   │
│  spec 更新    │ 拉 GitHub 慢  │ 国内镜像 + 代理  │
│  依赖下载     │ 频繁中断      │ socks5 代理     │
└──────────────┴──────────────┴────────────────┘
```

---

## 四、七步创建私有库

这是本文的核心。下面按七个步骤完整走一遍，每一步都给出目的、命令和校验方法。为了讲述清晰，用 `SQPodLibTest` 作为组件名，`SQSpecs` 作为私有 spec 仓库名。实际操作时请替换成你自己的名字。

### 4.1 整体流程图

```text
┌───────────┐
│ 步骤 1     │  创建 spec 仓库并注册到本地
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 2     │  pod lib create 生成组件模板
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 3     │  把代码和资源放进对应目录
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 4     │  编写 .podspec 描述文件
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 5     │  代码仓库推送 + 打 tag
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 6     │  pod repo push 发布 spec
└─────┬─────┘
      ▼
┌───────────┐
│ 步骤 7     │  业务工程 pod install 集成
└───────────┘
```

### 4.2 步骤 1：创建 Spec 仓库并注册到本地

先在代码托管平台创建一个**纯空白仓库**，注意这个仓库是用来存 spec 列表的，不是存代码的。创建后把它添加到本地 CocoaPods 的 repos 列表：

```bash
pod repo add SQSpecs https://example.com/your-specs-repo.git
```

其中地址就是刚刚创建的那个仓库地址。

```text
┌───────────────────────┐         ┌──────────────────────────────┐
│  远程 Specs 仓库        │  add    │  本地 ~/.cocoapods/repos/     │
│  (空白 Git 仓库)        │ ───────▶│  SQSpecs/                     │
└───────────────────────┘         └──────────────────────────────┘
```

校验方法：

```bash
pod repo list
```

能看到 `SQSpecs` 就说明注册成功。

我的提醒：仓库必须为空（至少不能有和 CocoaPods 冲突的文件结构），否则 `pod repo add` 之后 `pod repo push` 可能因为历史不干净而报错。另外，这个仓库地址要填对，它会在步骤 6 和步骤 7 反复用到。

### 4.3 步骤 2：用模板生成组件工程

```bash
cd desktop
pod lib create SQPodLibTest
```

命令会依次询问几个问题，按实际情况回答。一个典型的选择序列是：

```text
┌──────────────────────────────────────────────┐
│ pod lib create 交互问答                        │
├──────────────────────────────────────────────┤
│ What platform?                 → iOS          │
│ What language?                 → ObjC         │
│ Make a demo application?       → Yes          │
│ What testing framework?        → None         │
│ Use view-based testing?        → No           │
│ What class prefix?             → SQ           │
└──────────────────────────────────────────────┘
```

```text
┌──────────────────────────────────────────────┐
│          生成的目录结构                        │
├──────────────────────────────────────────────┤
│ SQPodLibTest/                                │
│   ├─ SQPodLibTest/                           │
│   │    ├─ Classes/        ← 放源代码          │
│   │    └─ Assets/         ← 放资源文件        │
│   ├─ Example/             ← demo 工程         │
│   └─ SQPodLibTest.podspec ← 说明书            │
└──────────────────────────────────────────────┘
```

我的理解：`pod lib create` 生成的 Example 工程非常有用，它本身就是一个依赖了当前组件的 App。在把代码推到远端之前，先在 Example 里 `pod install` 跑通，能提前暴露 podspec 配置错误。这一步千万别跳过。

### 4.4 步骤 3：放入代码与资源

把你的代码文件放进 `SQPodLibTest/SQPodLibTest/Classes` 文件夹，图片等资源放到 `SQPodLibTest/SQPodLibTest/Assets` 文件夹。

```text
┌────────────────────────────────────────────┐
│           源码与资源的归属                    │
├──────────────────────┬─────────────────────┤
│ Classes/             │ Assets/             │
│  ├─ .h 头文件         │  ├─ .png 图片        │
│  ├─ .m 实现文件       │  ├─ .bundle 资源包   │
│  └─ .swift (如有)     │  └─ .json 配置       │
└──────────────────────┴─────────────────────┘
```

我的提醒：目录位置不是随便放的，它要和后面 podspec 里 `s.source_files` 的路径严格对应。如果代码放在 Classes 下，但 podspec 写的却是别的路径，`pod install` 后会发现类找不到，编译报 undeclared identifier。

### 4.5 步骤 4：编写 .podspec 描述文件

打开 `SQPodLibTest.podspec`，这是整个流程中最需要仔细的部分。先给出一个基础模板：

```ruby
Pod::Spec.new do |s|
  s.name         = 'SQPodLibTest'
  s.version      = '0.1.0'
  s.summary      = '一句话描述这个组件是做什么的'
  s.homepage     = 'https://example.com'
  s.license      = { :type => 'MIT', :file => 'LICENSE' }
  s.author       = { 'your-name' => 'your-email@example.com' }
  s.platform     = :ios, '9.0'
  s.source       = { :git => 'https://example.com/your-repo.git', :tag => s.version.to_s }

  s.source_files = 'SQPodLibTest/Classes/**/*'
end
```

需要修改的关键字段：

```text
┌─────────────────────┬──────────────────────────────────────┐
│ 字段                 │ 作用                                  │
├─────────────────────┼──────────────────────────────────────┤
│ s.name              │ 组件名，pod 'xxx' 用的就是它            │
│ s.version           │ 版本号，必须和 Git tag 一致             │
│ s.summary           │ 一句话简介                            │
│ s.homepage          │ 主页地址                              │
│ s.source            │ 代码仓库地址和 tag                     │
│ s.source_files      │ 暴露哪些源码文件                       │
│ s.dependency        │ 依赖的其他库                          │
│ s.resource_bundles  │ 资源文件打包方式                       │
└─────────────────────┴──────────────────────────────────────┘
```

#### 4.5.1 精确控制暴露的头文件

`source_files` 支持 glob 语法，可以精确控制哪些文件对外可见：

```ruby
# 暴露在最外面的类，这里表示只在主文件显示的文件
s.source_files = 'SQUtils/Classes/SQMacroFile.h'

# 也可以指定具体扩展名
s.source_files = 'SQCameraTool/Classes/SWQRCodeViewController.{h,m}'
```

```text
┌──────────────────────────────────────────────────┐
│  source_files 匹配语法                             │
├──────────────────────────┬───────────────────────┤
│ ' Classes/**/* '         │ 递归匹配所有文件       │
│ ' Classes/*.h '          │ 只匹配一层 .h          │
│ ' Classes/X.{h,m} '      │ 匹配 X.h 和 X.m        │
│ ' Classes/SQ*.h '        │ 匹配 SQ 开头的头文件    │
└──────────────────────────┴───────────────────────┘
```

我的提醒：`**/*` 会递归匹配所有层级的文件，包括子目录。如果你只想要某几个文件对外暴露，用精确路径而不是通配符，避免把内部实现文件也暴露出去，污染使用方的命名空间。

#### 4.5.2 用 subspec 组织多个子模块

当一个组件内部有多个独立的功能模块时，可以用 `s.subspec` 分组，让使用方按需引入：

```ruby
# bases 文件夹
s.subspec 'Bases' do |ss|
  # bases 文件夹中的 baseController 文件夹
  ss.subspec 'BaseController' do |sss|
    sss.source_files = 'SQUtils/Classes/Bases/BaseController/**/*'
  end

  # bases 文件夹中的 baseModel 文件夹
  ss.subspec 'BaseModel' do |sss|
    sss.source_files = 'SQUtils/Classes/Bases/BaseModel/**/*'
  end

  # bases 文件夹中的 baseView 文件夹
  ss.subspec 'BaseView' do |sss|
    sss.source_files = 'SQUtils/Classes/Bases/BaseView/**/*'
  end
end
```

```text
┌─────────────────────────────────────────────────┐
│              subspec 层级结构                     │
├─────────────────────────────────────────────────┤
│  SQUtils (主 spec)                              │
│    └─ Bases (subspec)                           │
│         ├─ BaseController (sub-subspec)          │
│         ├─ BaseModel      (sub-subspec)          │
│         └─ BaseView       (sub-subspec)          │
└─────────────────────────────────────────────────┘
```

使用方就可以这样按需引入：

```ruby
pod 'SQUtils/Bases/BaseController'
```

我的理解：subspec 是组件化的利器。想象一个「工具箱」组件，里面有网络、图片、日志三个子模块。如果不用 subspec，使用者引入整个工具箱会把所有代码都包进来；用了 subspec 之后，他只需要 `pod 'ToolBox/Network'`，既减小包体积，又降低耦合。

#### 4.5.3 资源文件的处理

如果组件有资源文件，需要在 podspec 里声明。用 `s.resource` 指定一个 bundle：

```ruby
s.resource = 'SQCameraTool/Classes/SWQRCode.bundle'
```

读取 bundle 里图片的代码如下，注意这里用的是 `[NSBundle bundleForClass:[self class]]` 而不是 `[NSBundle mainBundle]`，因为组件代码被编译进静态库后，资源在独立的 bundle 里：

```objc
- (UIImage *)getBundleImageWithName:(NSString *)imageName {
    static NSBundle *resoureBundle = nil;
    if (resoureBundle == nil) {
        NSBundle *targetBundle = [NSBundle bundleForClass:[self class]];
        NSString *bundlePath = [targetBundle pathForResource:@"SWQRCode" ofType:@"bundle"];
        resoureBundle = [NSBundle bundleWithPath:bundlePath];
    }
    NSString *imagePath = [resoureBundle pathForResource:imageName ofType:@"png"];
    UIImage *image = [[UIImage imageWithContentsOfFile:imagePath] imageWithRenderingMode:UIImageRenderingModeAlwaysTemplate];
    return image;
}
```

获取图片时记得带上 `@2x`：

```objc
_scannerLine.image = [self getBundleImageWithName:@"ScannerLine@2x"];
```

```text
┌──────────────────────────────────────────────────┐
│           资源加载路径对比                          │
├──────────────────────┬───────────────────────────┤
│ [NSBundle mainBundle]│ 主工程资源，组件里用会找不到  │
│ [NSBundle bundleForClass:] │ 组件自身 bundle，正确 │
└──────────────────────┴───────────────────────────┘
```

我的提醒：这是组件化里最高频的坑之一。组件里的资源**永远不要**用 `mainBundle` 去取，因为静态库方式集成时资源被打进独立的 bundle，和主 App 的 bundle 不是一回事。另外，`imageNamed:` 也会去 mainBundle 找，同样不适用，要用 `imageWithContentsOfFile:`。

我的提醒二：`@2x` 后缀在 `pathForResource:ofType:` 里要显式写出来，因为这里不是通过 asset catalog 按名称自动匹配倍率的机制，而是直接按文件名找文件。

#### 4.5.4 依赖其他库

如果组件代码依赖其他库，在 podspec 里用 `s.dependency` 声明：

```ruby
s.dependency 'AFNetworking', '~> 3.0'
s.dependency 'Masonry'
```

```text
┌──────────────────────────────────────────────┐
│         dependency 版本约束                    │
├────────────────────┬─────────────────────────┤
│ '~> 3.0'           │ 3.0 到 4.0 之间（不含 4.0）│
│ '>= 2.0'           │ 2.0 及以上                │
│ 不带版本           │ 任意版本                  │
└────────────────────┴─────────────────────────┘
```

### 4.6 步骤 5：代码仓库推送与打 tag

在 README 里写清楚组件用法，然后创建一个新的纯空白仓库存放组件代码。把模板工程推送到这个仓库：

```bash
# 修改远程地址为新仓库
git remote add origin https://example.com/your-repo.git

# 添加修改
git add .

# 提交修改
git commit -m "first commit"

# 添加 tag（必须）
git tag 0.1.0

# 推送所有 tag
git push --tags

# 推送代码到 master
git push origin master
```

```text
┌──────────────────────────────────────────────────┐
│            首次发布命令顺序                        │
├──────────────────────────────────────────────────┤
│ 1. git remote add origin  → 关联远程仓库           │
│ 2. git add .              → 暂存所有改动           │
│ 3. git commit             → 生成提交               │
│ 4. git tag 0.1.0          → 打版本标签             │
│ 5. git push --tags        → 推送标签               │
│ 6. git push origin master → 推送代码               │
└──────────────────────────────────────────────────┘
```

我的理解：为什么 tag 是必须的？因为 podspec 里的 `s.source` 是根据 tag 去取代码的。没有 tag，CocoaPods 就不知道该取哪个版本的代码。tag 号要和 `s.version` 完全一致，否则会出现「spec 说 0.1.0，但仓库里找不到这个 tag」的错误。

我的提醒：`git push --tags` 和 `git push origin master` 是两件事，前者推标签，后者推代码，缺一不可。很多人只推了代码忘了推 tag，结果 spec 发布后别人 `pod install` 报找不到 tag。

### 4.7 步骤 6：发布 spec 到私有仓库

把组件的 spec 文件推送到步骤 1 创建的 Spec 仓库，同时添加到本地 repos 列表：

```bash
pod repo push SQSpecs SQPodLibTest.podspec
```

```text
┌──────────────────────────────────────────────────┐
│            pod repo push 做了什么                  │
├──────────────────────────────────────────────────┤
│ 1. 校验 podspec 合法性（lint）                     │
│ 2. 把 podspec 复制到本地 SQSpecs 仓库              │
│ 3. 提交并推送本地仓库到远程 Specs 仓库              │
└──────────────────────────────────────────────────┘
```

校验方法：

```bash
# 查看本地索引
ls ~/.cocoapods/repos/SQSpecs/

# 应该能看到 SQPodLibTest 目录和对应版本号
```

同时远程 Specs 仓库里也应该出现了这个组件，并标记了版本号（tag）。

我的提醒：`pod repo push` 内部会先做一次 lint 校验。如果 podspec 有问题（比如 `s.source` 地址拉不到代码），推送会失败。失败时先看报错信息，多数情况回到步骤 4 改 podspec 即可。加 `--allow-warnings` 可以跳过警告继续推送，但警告本身值得认真看。

### 4.8 步骤 7：在业务工程集成

在业务工程的 Podfile 顶部添加私有 spec 地址，然后声明组件：

```ruby
source 'https://example.com/your-specs-repo.git'  # 我们自己的私有 spec 仓库地址

platform :ios, '9.0'

target 'YourApp' do
  pod 'SQPodLibTest'
end
```

然后执行：

```bash
pod install
```

```text
┌──────────────────────────────────────────────────┐
│  Podfile 结构                                     │
├──────────────────────────────────────────────────┤
│ source        ← 私有 spec 仓库地址                │
│ platform      ← 最低系统版本                      │
│ target do     ← 应用目标                          │
│   pod 'X'     ← 组件声明                          │
│ end                                              │
└──────────────────────────────────────────────────┘
```

我的提醒：Podfile 里 `source` 的顺序有意义。CocoaPods 会按声明顺序去各个 spec 仓库查找组件。如果公共库和私有库有同名组件，先声明的会优先生效。通常把私有 spec 放在前面，确保私有组件能被找到。

---

## 五、版本迭代：每次改代码都要做的事

组件发布不是一锤子买卖。每次修改代码后，都要按固定流程走一遍，否则版本会错乱：

```bash
# 1. 修改 podspec 里的 s.version（+1）
# 2. 提交代码
git add .
git commit -m '0.1.1'

# 3. 打新 tag
git tag 0.1.1

# 4. 推送 tag
git push --tags

# 5. 推送代码
git push origin master

# 6. 重新发布 spec
pod repo push SQSpecs SQPodLibTest.podspec
```

```text
┌──────────────────────────────────────────────────┐
│           版本迭代闭环                             │
├──────────────────────────────────────────────────┤
│  修改代码                                         │
│     │                                             │
│     ▼                                             │
│  s.version + 1  ←→  git tag 新号（两者必须一致）    │
│     │                                             │
│     ▼                                             │
│  commit + push + push --tags                      │
│     │                                             │
│     ▼                                             │
│  pod repo push 更新 spec 索引                      │
└──────────────────────────────────────────────────┘
```

我的提醒：提交前可以先 `cd` 到 Example 目录执行 `pod install` 测试是否正确，确认 demo 工程能正常编译运行再提交代码到 Git。这是成本最低的验证手段。

### 5.1 一处容易忽略的配置：PrefixHeader.pch

如果你的组件依赖预编译头文件，需要添加 pch 文件路径：

```
$(SRCROOT)/项目名称/PrefixHeader.pch
```

如果 Build Setting 里找不到设置 Prefix Header 的地方，把左上角的筛选从 `Basic` 改成 `All`。

```text
┌──────────────────────────────────────────────┐
│  Xcode Build Settings 查找 Prefix Header      │
├──────────────────────────────────────────────┤
│  [Basic] [Customized] [All]  ← 点这里切换      │
│                                              │
│  搜索：Prefix Header                          │
│  值：$(SRCROOT)/项目名称/PrefixHeader.pch      │
└──────────────────────────────────────────────┘
```

我的理解：Xcode 的 Build Settings 默认只显示常用项（Basic），很多高级配置藏起来了。找不到某个设置项时，第一反应应该是切到 All，而不是认为这个配置不存在。

---

## 六、拓展一：小型团队如何简化流程

作为个人或小型公司，步骤 1、6、7 都是可以省略的——没有太多 spec，也不需要专门搭一个存放 spec 的仓库。有几种更轻量的集成方式。

### 6.1 本地路径集成

```ruby
pod 'SQPodLibTest', :path => '/path/to/SQPodLibTest'
```

```text
┌──────────────────────────────────────────────┐
│  :path 方式集成                                │
├──────────────────────────────────────────────┤
│  优点：改代码即时生效，无需打 tag              │
│  缺点：CocoaPods 会放在 Development Pods 下     │
│  适用：组件还在开发中                          │
└──────────────────────────────────────────────┘
```

我的提醒：`:path` 方式集成的组件会出现在 Xcode 工程的 `Development Pods` 分组下，而不是普通的 `Pods` 分组。这是正常现象，说明它直接引用了本地路径，改动会实时反映。但这种方式不适合团队共享，因为路径是每个人本地的。

### 6.2 Git 地址集成

```ruby
pod 'SQKLineChartView', :git => 'https://example.com/your-repo.git'
```

不需要 spec 仓库，CocoaPods 直接去对应地址找 podspec 然后集成。

我的提醒：这种方式要注意**标点符号和空格**，尤其是逗号后面的空格、引号要用英文半角。一个中文引号 `'` 就能让 `pod install` 报语法错误，而且报错信息往往不够直观。

```text
┌──────────────────────────────────────────────────┐
│        三种集成方式对比                            │
├────────────┬──────────────┬───────────────────────┤
│ 方式        │ 是否需要 spec 库 │ 适用场景              │
├────────────┼──────────────┼───────────────────────┤
│ 完整七步    │ 需要           │ 多组件、团队共享        │
│ :path      │ 不需要         │ 本地开发调试           │
│ :git       │ 不需要         │ 少量组件、快速集成      │
└────────────┴──────────────┴───────────────────────┘
```

---

## 七、拓展二：用 packager 打包 SDK

如果不想把源码交出去，可以用 CocoaPods 的插件 `cocoapods-packager` 把组件打包成静态库或 framework。

### 7.1 安装插件

```bash
sudo gem install cocoapods-packager
```

### 7.2 执行打包

```bash
pod package SQPodLibTest.podspec --library --force
```

```text
┌──────────────────────────────────────────────┐
│         pod package 参数说明                   │
├────────────────────┬─────────────────────────┤
│ --library          │ 打包成 .a 静态库          │
│ 不带 --library     │ 打包成 .framework         │
│ --force            │ 强制覆盖已有产物          │
└────────────────────┴─────────────────────────┘
```

打包后的目录结构：

```
SQPodLibTest.podspec
ios
 └─ libSQPodLibTest.a
```

```text
┌──────────────────────────────────────────────┐
│           打包产物结构                         │
├──────────────────────────────────────────────┤
│ SQPodLibTest.podspec                         │
│ ios/                                         │
│   └─ libSQPodLibTest.a   ← 静态库文件          │
└──────────────────────────────────────────────┘
```

我的理解：`--library` 决定产物形态。`.a` 是静态库，配合头文件使用；`.framework` 既可能是静态也可能是动态，取决于링克方式。选哪种要看使用方的需求，如果只是想隐藏实现，`.a` 加头文件是最简单的方案。

---

## 八、拓展三：私有库依赖私有库

这是进阶场景：假设要制作私有库 Lib1，但它依赖另一个私有库 Lib2，应该怎么做？

### 8.1 在 podspec 里声明依赖

Lib1 的 podspec 文件里这样写依赖：

```ruby
s.dependency 'Lib2'
```

### 8.2 让 Example 工程能跑起来

如果要运行 Lib1 的 Example 项目，需要在 Podfile 里添加 Lib2 的仓库地址：

```ruby
source 'https://github.com/CocoaPods/Specs.git'
source 'https://example.com/your-repo2.git'  # repo2 的地址
```

然后执行：

```bash
pod install
```

```text
┌──────────────────────────────────────────────┐
│  Lib1 Example 的依赖来源                       │
├──────────────────────────────────────────────┤
│ source 1 → 公共 Specs（找公共依赖）            │
│ source 2 → repo2（找 Lib2）                   │
│                                              │
│ pod install 会同时搜索这两个仓库               │
└──────────────────────────────────────────────┘
```

### 8.3 推送时指定搜索源

推送 Lib1 的 podspec 到仓库 repo1 时，关键是加上 `--sources` 参数，因为它依赖的 Lib2 在另一个仓库里：

```bash
pod repo push private_repo --sources=https://github.com/CocoaPods/Specs.git,https://example.com/your-repo1.git --allow-warnings
```

```text
┌──────────────────────────────────────────────────┐
│  pod repo push --sources 的作用                   │
├──────────────────────────────────────────────────┤
│  告诉 CocoaPods 去哪些仓库找依赖                   │
│  多个地址用逗号分隔，不能有空格                    │
│  --allow-warnings 跳过警告继续推送                 │
└──────────────────────────────────────────────────┘
```

我的提醒：`--sources` 后面跟的地址之间**不能有空格**，否则会被当成新的参数导致解析失败。另外，如果你漏了 Lib2 所在的仓库，`pod repo push` 做 lint 校验时会因为找不到 Lib2 而失败。

我的理解二：私有库依赖私有库是组件化做到一定规模后的必然形态。建议一开始就把依赖关系的层级设计好，避免出现循环依赖（Lib1 依赖 Lib2，Lib2 又依赖 Lib1），CocoaPods 对循环依赖是无解的。

---

## 九、避坑清单与命令速查

### 9.1 高频问题对照表

```text
┌──────────────────────────────┬──────────────────────────────┐
│ 现象                          │ 排查方向                       │
├──────────────────────────────┼──────────────────────────────┤
│ pod install 找不到组件         │ 检查 source 地址、pod repo add │
│ lint 报 source 拉不到代码      │ 检查 s.source 和 tag 是否对应  │
│ 编译报类找不到                 │ 检查 source_files 路径         │
│ 图片加载失败                   │ 检查是否用了 mainBundle        │
│ push 报找不到依赖              │ 检查 --sources 是否包含依赖仓库│
│ 版本对不上                     │ 检查 s.version 和 git tag      │
└──────────────────────────────┴──────────────────────────────┘
```

### 9.2 完整命令速查

```text
┌──────────────────────────────────────────────────────────┐
│                    环境与安装                              │
├──────────────────────────────────────────────────────────┤
│ sudo gem update --system                                  │
│ sudo gem update -n /usr/local/bin --system                │
│ gem sources --remove https://rubygems.org/                │
│ gem sources -a https://gems.ruby-china.com                │
│ gem sources -l                                            │
│ sudo gem install -n /usr/local/bin cocoapods              │
│ pod repo remove master                                    │
│ pod repo add master <镜像地址>                              │
│ pod repo update                                           │
│ pod --version                                             │
└──────────────────────────────────────────────────────────┘
```

```text
┌──────────────────────────────────────────────────────────┐
│                    加速配置                                │
├──────────────────────────────────────────────────────────┤
│ socks-port: 7891    (写入 config.yaml)                    │
│ git config --global http.https://github.com.proxy \       │
│   socks5://127.0.0.1:7891                                │
└──────────────────────────────────────────────────────────┘
```

```text
┌──────────────────────────────────────────────────────────┐
│                    创建与发布                              │
├──────────────────────────────────────────────────────────┤
│ pod repo add SQSpecs <specs仓库地址>                       │
│ pod lib create SQPodLibTest                               │
│ git remote add origin <组件仓库地址>                        │
│ git add .                                                 │
│ git commit -m "first commit"                              │
│ git tag 0.1.0                                             │
│ git push --tags                                           │
│ git push origin master                                    │
│ pod repo push SQSpecs SQPodLibTest.podspec               │
│ pod install                                               │
└──────────────────────────────────────────────────────────┘
```

```text
┌──────────────────────────────────────────────────────────┐
│                    打包与高阶                              │
├──────────────────────────────────────────────────────────┤
│ sudo gem install cocoapods-packager                       │
│ pod package SQPodLibTest.podspec --library --force        │
│ pod repo push --sources=<地址1>,<地址2> --allow-warnings  │
└──────────────────────────────────────────────────────────┘
```

### 9.3 我的最后提醒

组件化不是目的，代码复用和职责清晰才是。不要为了「看起来规范」而把每个小类都做成一个 pod， Too many pods 本身就是一种复杂度。判断标准很简单：**只有当这段代码被两个以上工程真正复用时，才值得做成私有库**。

另外，podspec 里的版本号管理是整个流程里最容易出错的环节。建议把「改 version、打 tag、push spec」这三件事固化成一个脚本或清单，每次迭代照着做，能避免绝大多数低级错误。

---

## 十、总结

本文从环境安装讲起，完整走了一遍 CocoaPods 私有库的七步创建流程，并延伸讨论了版本迭代、轻量集成、SDK 打包和私有库依赖私有库四个进阶话题。核心要点回顾：

```text
┌──────────────────────────────────────────────────┐
│                  核心要点                          │
├──────────────────────────────────────────────────┤
│ 1. 三个角色：代码仓库 / podspec / Spec 仓库        │
│ 2. 七步流程：建库 → 模板 → 放码 → 描述 → 推送 → 发布 → 集成 │
│ 3. 版本铁律：s.version 必须等于 git tag            │
│ 4. 资源加载：组件内用 bundleForClass，不用 mainBundle│
│ 5. 小团队可省步骤 1/6/7，用 :path 或 :git 集成     │
└──────────────────────────────────────────────────┘
```

掌握这套流程后，你可以把任意业务模块封装成可复用的组件，在多个工程间高效共享。组件化的价值会随着团队和工程数量的增长越来越明显。
