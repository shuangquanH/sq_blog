# iOS 开发工具链与第三方库索引

**2022-10-11**

面向读者：刚入行的 iOS 开发者，以及想系统梳理本地开发环境、建立第三方库选型方法论的工程师。

---

## 一、整体认识：一条完整的 iOS 工具链

iOS 开发会接触很多工具，它们不是孤立存在的，而是构成一条从「环境准备」到「依赖管理」再到「编码效率」的链路。把这些工具按层次归类，理解起来就清晰多了。

```
┌──────────────────────────────────────────────────────────────────┐
│                    iOS 工具链四层结构                             │
├──────────────────────────────────────────────────────────────────┤
│  第四层：效率工具                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Xcode 插件（VVDocumenter / ESJsonFormat / ...）           │   │
│  └──────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│  第三层：项目依赖层                                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ CocoaPods（Podfile / pod install / 第三方库）             │   │
│  └──────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│  第二层：包管理层                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Homebrew（系统软件） / RubyGems（Ruby 组件）              │   │
│  └──────────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────────┤
│  第一层：环境基础层                                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ RVM（Ruby 版本） / git（代码版本） / Shell 环境变量        │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

**我的理解：** 这四层是有依赖顺序的。想装 CocoaPods（第三层），得先有 Ruby 环境（第一层 RVM），再通过 RubyGems（第二层）安装。很多人装 CocoaPods 装到一半报错，根源往往是最底层的 Ruby 环境没配好。按层次排查，问题一目了然。

```
┌──────────────────────────────────────────────────────────────────┐
│                    工具协作工作流                                 │
│                                                                  │
│  RVM ──→ Ruby 环境 ──→ RubyGems ──→ CocoaPods ──→ pod install    │
│   │                       │                                      │
│   │                       └─→ 安装各种 gem 包                    │
│   │                                                              │
│  Homebrew ──→ 系统软件（git / wget / ...）                        │
│   │                                                              │
│   └─→ 提供 CocoaPods 依赖的底层工具                               │
│                                                                  │
│  git ──→ 代码版本管理 ──→ 拉取第三方库源码                         │
│                                                                  │
│  Xcode 插件 ──→ 提升编码效率（注释 / JSON 转模型 / 图片提示）      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 二、RVM：Ruby 版本管理器

### 2.1 是什么、为什么需要

RVM（Ruby Version Manager）是一个用来**管理、切换多个 Ruby 版本**的工具。为什么要它？因为 CocoaPods 是用 Ruby 写的，装 CocoaPods 必须先有 Ruby 环境；而不同版本的 CocoaPods 对 Ruby 版本有不同要求。RVM 让你能在同一台机器上装多个 Ruby 版本，按需切换，互不干扰。

官方网站：`https://rvm.io`

```
┌──────────────────────────────────────────────────────────────────┐
│                  RVM 管理多 Ruby 版本                             │
│                                                                  │
│  ┌────────────────────────────────────────────┐                  │
│  │              RVM                           │                  │
│  ├────────────────────────────────────────────┤                  │
│  │  ruby-2.5.1   ← 给老项目用                  │                  │
│  │  ruby-2.6.3   ← 当前默认（装 CocoaPods）    │                  │
│  │  ruby-3.0.0   ← 尝鲜新特性                  │                  │
│  └────────────────────────────────────────────┘                  │
│                    │ rvm use 切换                                 │
│                    ▼                                             │
│  ┌────────────────────────────────────────────┐                  │
│  │  当前 shell 里的 ruby 指向所选版本           │                  │
│  └────────────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────────────┘
```

### 2.2 安装 RVM

```bash
curl -L get.rvm.io | bash -s stable
source ~/.bashrc
source ~/.bash_profile
```

`source` 命令是为了让 RVM 的环境变量在当前终端立即生效。

```
┌──────────────────────────────────────────────────────────────────┐
│                     RVM 安装步骤                                  │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ curl 下载安装脚本     │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ bash -s stable       │                                        │
│  │ 安装稳定版 RVM        │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ source ~/.bashrc     │                                        │
│  │ source ~/.bash_profile│  让环境变量生效                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

### 2.3 查看与安装 Ruby

```bash
# 查看 RVM 版本
rvm -v

# 查看可安装的 Ruby 版本列表
rvm list known

# 安装指定版本 Ruby
rvm install 2.6.3
```

**我的提醒：** 安装 Ruby 的过程中需要**两次按下 Enter 键**，第二次按下后会要求输入电脑访问密码（输入时不可见，正常输入即可）。如果电脑上没装 Xcode、Command Line Tools for Xcode 和 Homebrew，RVM 会自动下载安装这三者——建议提前手动装好，避免安装过程卡在下载上。这是新手装 RVM 时最容易懵的环节。

```
┌──────────────────────────────────────────────────────────────────┐
│              rvm install 交互流程                                 │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ rvm install 2.6.3    │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 检查依赖              │                                        │
│  │ Xcode/CLT/Homebrew   │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 第 1 次 Enter         │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 第 2 次 Enter         │                                        │
│  │ 输入电脑密码（不可见）│                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 安装 ruby 2.6.3 完成  │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

---

## 三、RubyGems（gem）：Ruby 包管理器

### 3.1 是什么、为什么需要

macOS 系统自带 RubyGems（简称 gem），但版本通常很低。RubyGems 是 Ruby 的**打包系统**：它提供分发 Ruby 程序和库的标准格式，也提供管理工具——通过 RubyGem 源来查找、安装、升级、卸载软件包。CocoaPods 本身就是一个 gem，所以装 CocoaPods 离不开 gem。

```
┌──────────────────────────────────────────────────────────────────┐
│                    gem 包管理流程                                 │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ RubyGem 源    │                                                │
│  │ (rubygems.org)│                                                │
│  └──────┬───────┘                                                │
│         │ gem sources -a 添加源                                   │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 查找软件包    │                                                │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────────────────────────────┐                        │
│  │ gem install / uninstall / update     │                        │
│  │ 安装 / 卸载 / 升级                    │                        │
│  └──────┬───────────────────────────────┘                        │
│         ▼                                                        │
│  ┌──────────────────────────────────────┐                        │
│  │ 本地 gem list 查看已装库              │                        │
│  └──────────────────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 gem 全套命令

```bash
# 更新 gem 自身版本
sudo gem update --system

# 查看当前源地址
gem sources -l

# 删除源地址
gem sources --remove https://rubygems.org

# 新增源地址（可以点进去看看有没有过期）
gem sources -a https://gems.ruby-china.com

# 查看已安装的 Ruby 库
gem list

# 安装 cocoapods 1.2.1 版本
sudo gem install cocoapods -v 1.2.1

# 卸载 cocoapods 1.2.1 版本
sudo gem uninstall cocoapods -v 1.2.1

# 卸载老版本软件，保留最新版
sudo gem cleanup

# 升级所有软件
sudo gem update
```

```
┌──────────────────────────────────────────────────────────────────┐
│                      gem 源管理                                   │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ 默认源 rubygems.org   │                                        │
│  └──────────┬───────────┘                                        │
│             │ gem sources --remove                                │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 国内源 gems.ruby-china.com │                                   │
│  │ （下载速度更快）       │                                        │
│  └──────────┬───────────┘                                        │
│             │ gem sources -l 验证                                 │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 确认只剩一个有效源     │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

**我的理解：** 换源是为了加速下载。但源地址会失效——笔记里也提醒「可以点进去看看有没有过期」。换源后用 `gem sources -l` 确认只剩一个有效源，避免多个源导致下载时快时慢。`sudo gem cleanup` 是个好习惯，能清理掉堆积的旧版本 gem，释放空间。

---

## 四、Homebrew：macOS 软件包管理器

### 4.1 是什么、为什么需要

Homebrew（简称 brew）是 macOS 平台下的**软件包管理器**，拥有安装、卸载、更新、查看、搜索等功能。一条指令就能管理软件包，不用关心依赖和文件路径。官方的说法是：「又提示缺少套件啦？别担心，Homebrew 随时守候。Homebrew —— OS X 不可或缺的套件管理器。」

```
┌──────────────────────────────────────────────────────────────────┐
│                  Homebrew 包管理模型                              │
│                                                                  │
│  ┌────────────────────────────────────────────┐                  │
│  │  Homebrew                                  │                  │
│  ├────────────────────────────────────────────┤                  │
│  │  brew install    → 安装软件                 │                  │
│  │  brew uninstall  → 卸载软件                 │                  │
│  │  brew update     → 更新 Homebrew 自身      │                  │
│  │  brew outdated   → 查看过时软件             │                  │
│  │  brew list       → 查看已安装软件           │                  │
│  │  brew info       → 查看软件详情             │                  │
│  └────────────────────────────────────────────┘                  │
│             │ 自动处理依赖关系                                    │
│             ▼                                                    │
│  ┌────────────────────────────────────────────┐                  │
│  │ 软件统一安装到独立目录，不污染系统路径       │                  │
│  └────────────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────────────┘
```

### 4.2 安装 Homebrew

官方源在国内常常装不上，可以直接用国内镜像源：

```bash
# 官方安装方式（国外源可能无法安装）
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# 国内源安装方式
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"
```

```
┌──────────────────────────────────────────────────────────────────┐
│                    Homebrew 安装选择                             │
│                                                                  │
│  ┌────────────────────────┐                                      │
│  │ 官方源安装              │                                      │
│  │ raw.githubusercontent.com│                                     │
│  │ 国内可能超时/失败        │                                      │
│  └────────────────────────┘                                      │
│                                                                  │
│  ┌────────────────────────┐                                      │
│  │ 国内镜像源安装（推荐）   │                                      │
│  │ gitee.com/.../HomebrewCN│                                      │
│  │ 脚本自动换源，速度更快   │                                      │
│  └────────────────────────┘                                      │
└──────────────────────────────────────────────────────────────────┘
```

### 4.3 Homebrew 常用命令

```bash
# 更新 Homebrew
brew update

# 查看过时的软件列表
brew outdated

# 查看已安装的软件
brew list

# 卸载 git
brew uninstall git

# 查看 git 软件详细信息
brew info git
```

**我的提醒：** `brew update` 是更新 Homebrew 自身和软件索引，`brew upgrade` 才是升级已安装的软件——这两个命令别搞混。另外 `brew info <软件>` 很实用，装之前先看一眼版本、依赖和说明，避免装错。

---

## 五、git：分布式代码管理系统

git 是**分布式代码管理系统**。它和传统的集中式版本控制（如 SVN）最大的区别是：每个开发者本地都有一份完整的代码仓库历史，不依赖中央服务器也能工作。

```
┌──────────────────────────────────────────────────────────────────┐
│              集中式 vs 分布式版本控制                             │
│                                                                  │
│  集中式（SVN）：                                                  │
│  ┌────────┐                                                      │
│  │ 中央仓库│                                                      │
│  └───┬────┘                                                      │
│      │ 所有操作都要连中央服务器                                   │
│  ┌───┼───┐                                                       │
│  ▼   ▼   ▼                                                       │
│  A   B   C  （本地只有代码快照）                                  │
│                                                                  │
│  分布式（git）：                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                        │
│  │ A 本地仓库│  │ B 本地仓库│  │ C 本地仓库│                        │
│  │ 完整历史  │  │ 完整历史  │  │ 完整历史  │                        │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                        │
│       └─────────────┼─────────────┘                              │
│                     ▼                                            │
│              互相推送/拉取，去中心化                              │
└──────────────────────────────────────────────────────────────────┘
```

```bash
# 查看 git 是否安装成功、查看帮助和所有目录
git
```

**我的理解：** git 通常随 Xcode 的 Command Line Tools 一起安装，也可以用 Homebrew 装（`brew install git`）。在工具链里，git 除了管理自己的代码，还是 CocoaPods 拉取第三方库源码的底层依赖——很多 Pod 库的源码就是通过 git 仓库获取的。

---

## 六、CocoaPods：iOS 依赖管理的事实标准

### 6.1 是什么、为什么需要

CocoaPods 是 iOS/macOS 项目**依赖管理工具**。它帮你自动下载第三方库、配置编译参数、管理依赖版本。没有它，集成一个库要手动拖文件、配 Build Settings、处理依赖关系，非常繁琐。

```
┌──────────────────────────────────────────────────────────────────┐
│                  CocoaPods 全景流程                               │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 安装 CocoaPods│  sudo gem install cocoapods                    │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ pod setup    │  下载 Specs 索引库到本地                        │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ pod init     │  在项目根目录生成 Podfile                       │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 编辑 Podfile │  声明需要的库和版本                             │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ pod install  │  解析依赖 → 下载 → 集成到 .xcworkspace          │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

### 6.2 安装 CocoaPods

```bash
# 安装 CocoaPods（指定安装目录）
sudo gem install -n /usr/local/bin cocoapods

# 安装最新版本（预发布版）
sudo gem install cocoapods --pre
```

### 6.3 本地 Specs 库管理

```bash
# 安装本地库（新版 macOS 不会自动安装本地库）
pod setup

# 移除本地库
sudo rm -fr ~/.cocoapods/repos/master

# 移除本地缓存
sudo rm -fr ~/Library/Caches/CocoaPods/

# 重新 setup（带详细日志）
pod setup --verbose
```

```
┌──────────────────────────────────────────────────────────────────┐
│              CocoaPods 本地目录结构                               │
│                                                                  │
│  ~/.cocoapods/                                                   │
│  └── repos/                                                      │
│      ├── master/      ← 老版本本地库（可移除）                    │
│      └── trunk/       ← 当前 Specs 索引库                         │
│          ├── Specs/                                              │
│          └── CocoaPods-version.yml                               │
│                                                                  │
│  ~/Library/Caches/CocoaPods/   ← 下载缓存（可移除后重新下载）      │
└──────────────────────────────────────────────────────────────────┘
```

### 6.4 手动下载 Specs 索引库

如果本地库一直下载不下来，可以去代码托管平台手动下载 Specs 库，自己拉进去。

操作方式：从镜像仓库（如代码托管平台的 CocoaPods-Specs 镜像）下载 zip 文件到本地，解压后把 `Specs` 文件夹和 `CocoaPods-version.yml` 文件放到 `~/.cocoapods/repos/trunk` 文件夹中。如果 `~/.cocoapods/repos/` 下没有 trunk 文件夹，就自己创建一个。

```
┌──────────────────────────────────────────────────────────────────┐
│              手动下载 Specs 索引库流程                            │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ 下载 Specs 镜像 zip   │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 本地解压              │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 取出 Specs 文件夹     │                                        │
│  │ + CocoaPods-version.yml│                                       │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 放到 ~/.cocoapods/    │                                        │
│  │ repos/trunk/          │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ pod search 验证       │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

完成后试一下搜索，确认索引库可用：

```bash
pod search afnetworking
```

**我的提醒：** 镜像源地址可能会过期，笔记里也提醒「如果过期了自己找一个源下载」。下载后一定要用 `pod search` 验证——能搜到库说明索引库生效了，搜不到就说明放错目录或文件不全。

### 6.5 在项目中使用 CocoaPods

第一步：创建 Podfile 文件。cd 到项目目录，执行：

```bash
pod init
```

第二步：通过文本编辑器打开 Podfile，添加依赖声明：

```ruby
platform :ios, '9.0'
inhibit_all_warnings!

target '你的项目名字' do
  pod 'FMDB'
end
```

Podfile 各字段的含义：

```
┌──────────────────────────────────────────────────────────────────┐
│                      Podfile 结构                                 │
├──────────────────────┬───────────────────────────────────────────┤
│  platform :ios,'9.0' │  指定最低支持的 iOS 版本                   │
│  inhibit_all_warnings!│ 屏蔽第三方库的警告输出                     │
│  target 'xxx' do     │  对项目 target 声明依赖                    │
│  pod 'FMDB'          │  具体依赖的库（可指定版本）                 │
│  end                 │  target 块结束                             │
└──────────────────────┴───────────────────────────────────────────┘
```

第三步：执行安装：

```bash
pod install
```

```
┌──────────────────────────────────────────────────────────────────┐
│                  pod install 内部流程                             │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 读取 Podfile  │                                                │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 解析依赖版本  │  处理库之间的依赖关系和版本冲突                 │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 生成 Podfile.lock│ 锁定本次解析的版本                          │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 下载库源码    │  从 Specs 指定的仓库地址拉取                    │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 生成 .xcworkspace│ 之后用这个文件打开项目                      │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** `pod install` 后会生成 `.xcworkspace` 文件，**以后必须打开这个文件**，不能再打开原来的 `.xcodeproj`，否则集成的库不会生效。这是 CocoaPods 最经典的新手坑。`Podfile.lock` 要提交到版本库，保证团队成员装到相同版本的库。

---

## 七、Mac 环境变量配置

### 7.1 配置流程

打开终端，进入用户主目录（用 `~` 代表，避免写死具体用户名）：

```bash
cd ~
```

检查 `.bash_profile` 是否存在：

```bash
# 尝试打开（存在则会打开）
open .bash_profile

# 若不存在则创建
touch .bash_profile
```

打开 `.bash_profile` 添加环境变量，例如 Flutter 的配置：

```bash
export PUB_HOSTED_URL=https://pub.flutter-io.cn
export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn
export PATH=$HOME/flutter/bin:$PATH
```

保存后，让配置立即生效：

```bash
source ~/.bash_profile
```

```
┌──────────────────────────────────────────────────────────────────┐
│              环境变量配置流程                                     │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ cd ~ 进入主目录       │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 检查 .bash_profile    │                                        │
│  │ open / touch          │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 添加 export 语句      │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ source ~/.bash_profile│                                        │
│  │ 立即生效              │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

### 7.2 bash 与 zsh 的坑

如果配置不起作用，检查 `.bash_profile` 所在文件夹里是否有 `.zshrc` 文件。如果存在，说明这台 Mac 用 zsh 代替了 bash——zsh 加载的是 `~/.zshrc`，而 `.zshrc` 里没有定义这些环境变量。

解决办法：打开 `.zshrc` 文件，在最后添加一行：

```bash
source ~/.bash_profile
```

```
┌──────────────────────────────────────────────────────────────────┐
│                bash 与 zsh 配置加载对比                           │
│                                                                  │
│  bash shell：                                                    │
│  ┌──────────────────────┐                                        │
│  │ 加载 ~/.bash_profile  │                                        │
│  └──────────────────────┘                                        │
│                                                                  │
│  zsh shell（macOS 默认）：                                        │
│  ┌──────────────────────┐                                        │
│  │ 加载 ~/.zshrc         │                                        │
│  └──────────┬───────────┘                                        │
│             │ 在 .zshrc 末尾加 source ~/.bash_profile             │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 间接加载 bash 配置    │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** Zsh 是一个功能强大的 shell，macOS 自带。很多 Mac 用户配置环境变量不生效，就是因为 shell 是 zsh 却只改了 `.bash_profile`。判断方法：终端执行 `echo $SHELL`，输出 `/bin/zsh` 就是 zsh。最稳妥的做法是把环境变量直接写进 `.zshrc`，两边都写也行。

---

## 八、第三方库选型：按用途分类

前面的工具是「开发工具」，这一节是「项目里用的第三方库」。单纯罗列链接没有价值——关键是**按用途分类**，理解每一类解决什么问题，才能在需要时快速选对库。

### 8.1 第三方库分类地图

```
┌──────────────────────────────────────────────────────────────────┐
│                    第三方库分类地图                               │
├──────────────────────────────────────────────────────────────────┤
│  网络与数据层：网络请求 / 图片加载 / 字典转模型 / 本地存储         │
│  UI 展示层：HUD / 弹窗 / 表格 / 刷新 / 图表 / 动画 / 引导页        │
│  交互增强层：响应式编程 / 自动布局 / 键盘 / block / JS 交互        │
│  工具支撑层：日志 / 正则 / 时间 / 网络检测 / 二维码 / 测试调试      │
│  业务功能层：分享 / IM / 评分 / 深链接                            │
└──────────────────────────────────────────────────────────────────┘
```

```
┌──────────────────────────────────────────────────────────────────┐
│                    库选型决策流程                                 │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ 我要解决什么问题？     │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 确定所属类别           │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 对比同类库的活跃度     │                                        │
│  │ star / 更新频率 / 文档 │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 确认 Swift/OC 兼容    │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 引入并写 Demo 验证    │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

**我的理解：** 选库不能只看 star 数。还要看：最近有没有更新（是否还维护）、issue 区的响应速度、是否支持你项目的语言（Swift/Objective-C）、包体积多大、有没有隐藏的私有 API（上架会被拒）。笔记里的库很多是早年整理的，有些可能已经停止维护，选用前务必查一下当前状态。

### 8.2 网络与数据层

这类库解决「数据从哪来、怎么存、怎么解析」的问题——网络请求、图片下载、模型转换、本地持久化。

| 用途 | 代表库 | 地址 | 解决什么问题 |
|------|--------|------|--------------|
| 网络请求 | AFNetworking 上层封装 YTKNetwork | `https://github.com/yuantiku/YTKNetwork` | 基于 AFNetworking 封装，支持请求队列、缓存、API 管理 |
| 网络封装（响应式） | AFNetworking-RACExtensions | `https://github.com/CodaFi/AFNetworking-RACExtensions` | 针对 ReactiveCocoa 的 AF 封装，信号化网络请求 |
| 网络请求监控 | NetworkEye | `https://github.com/coderyi/NetworkEye` | 监控 App 内的网络请求内容，方便调试 |
| 网络状态检测 | Reachability | `https://github.com/tonymillion/Reachability` | 验证网络连接状态，判断 WiFi/蜂窝/无网络 |
| 图片加载 | SDWebImage | `https://github.com/rs/SDWebImage` | 异步加载网络图片并缓存，最经典图片库 |
| 图片处理 | NYXImagesKit | `https://github.com/Nyx0uf/NYXImagesKit` | 筛选、模糊、蒙版、调整大小、旋转、保存等 |
| 字典转模型 | MJExtension | `https://github.com/CoderMJLee/MJExtension` | 字典与模型互转，省去手写解析代码 |
| 本地存储 | GVUserDefaults | `https://github.com/gangverk/GVUserDefaults` | NSUserDefaults 的封装，属性式存取 |
| LINQ 操作 | LinqToObjectiveC | `https://github.com/ColinEberhardt/LinqToObjectiveC` | 为 NSArray/NSDictionary 提供 LINQ 式操作 |

```
┌──────────────────────────────────────────────────────────────────┐
│                    网络库分层示意                                 │
│                                                                  │
│  ┌──────────────────────────────────────────┐                    │
│  │ 业务层：YTKNetwork（请求管理/缓存）        │                    │
│  └───────────────────┬──────────────────────┘                    │
│                      ▼                                           │
│  ┌──────────────────────────────────────────┐                    │
│  │ 基础层：AFNetworking（HTTP 请求）          │                    │
│  └───────────────────┬──────────────────────┘                    │
│                      ▼                                           │
│  ┌──────────────────────────────────────────┐                    │
│  │ 系统层：NSURLSession                      │                    │
│  └──────────────────────────────────────────┘                    │
│                                                                  │
│  旁支：SDWebImage（图片）/ Reachability（状态）/ NetworkEye（调试）│
└──────────────────────────────────────────────────────────────────┘
```

### 8.3 UI 展示层

这类库解决「界面元素怎么呈现」的问题——提示、弹窗、表格、刷新、图表、动画、引导页。

| 用途 | 代表库 | 地址 | 解决什么问题 |
|------|--------|------|--------------|
| HUD 提示框 | MBProgressHUD | `https://github.com/jdg/MBProgressHUD` | 加载中、成功失败等浮层提示，最常用 HUD |
| 状态栏提示 | JDStatusBarNotification | `https://github.com/jaydee3/JDStatusBarNotification` | 在状态栏显示通知条 |
| 弹出窗 | SDCAlertView | `https://github.com/sberrevoets/SDCAlertView` | 自定义样式的弹窗 |
| 提示弹窗 | JCAlertView | `https://github.com/HJaycee/JCAlertView` | 可自定义内容的弹出层视图 |
| 动效弹出 | AMPopTip | `https://github.com/andreamazz/AMPopTip` | 指定方向、显示时长的文字弹出提示 |
| 带箭头弹出 | DXPopover | `https://github.com/xiekw2010/DXPopover` | 带箭头的气泡弹出视图 |
| 导航抽屉 | BFNavigationBarDrawer | `https://github.com/DrummerB/BFNavigationBarDrawer` | NavigationBar 下方的抽屉/弹出菜单 |
| 下拉菜单 | DOPDropDownMenu | `https://github.com/dopcn/DOPDropDownMenu` | 下拉选择菜单 |
| 仿微博菜单 | HyPopMenuView | `https://github.com/wwdc14/HyPopMenuView` | 模仿新浪微博的弹出菜单 |
| 表格行高 | UITableView-FDTemplateLayoutCell | `https://github.com/forkingdog/UITableView-FDTemplateLayoutCell` | 自动计算 TableViewCell 行高 |
| 行高扩展（Masonry） | HYBMasonryAutoCellHeight | `https://github.com/632840804/HYBMasonryAutoCellHeight` | 基于 Masonry 的自动行高计算 |
| 左右滑动菜单 | MGSwipeTableCell | `https://github.com/MortimerGoro/MGSwipeTableCell` | TableViewCell 左右滑动操作菜单 |
| 空白提示 | DZNEmptyDataSet | `https://github.com/dzenbot/DZNEmptyDataSet` | 表格无数据时的占位提示 |
| 下拉刷新 | MJRefresh | `https://github.com/CoderMJLee/MJRefresh` | 下拉上拉刷新数据 |
| 炫酷下拉刷新 | CBStoreHouseRefreshControl | `https://github.com/coolbeet/CBStoreHouseRefreshControl` | 效果酷炫的下拉刷新控件 |
| 图表统计 | PNChart | `https://github.com/kevinzhow/PNChart` | 折线图、柱状图等统计图表 |
| 圆形进度 | MDRadialProgress | `https://github.com/mdinacci/MDRadialProgress` | 圆形进度条，中间可显示数值 |
| 数据加载动画 | FeSpinner | `https://github.com/NghiaTranUIT/FeSpinner` | 数据加载时的动画效果 |
| 动画启动页 | JazzHands | `https://github.com/IFTTT/JazzHands` | 动画效果的引导启动页 |
| 链式动画 | JHChainableAnimations | `https://github.com/jhurray/JHChainableAnimations` | 链式调用的动画写法 |
| 引导页 | EAIntroView | `https://github.com/ealeksandrov/EAIntroView` | 新手引导页面 |
| 新手引导 | XSportLight | `https://github.com/StrongX/XSportLight` | 快速集成遮罩式新手引导 |
| 底部 TabBar | RDVTabBarController | `https://github.com/robbdimitrov/RDVTabBarController` | 自定义底部标签栏 |
| 底部弹出选择 | ActionSheetPicker-3.0 | `https://github.com/skywinder/ActionSheetPicker-3.0` | 底部 ActionSheet 选择器 |
| 日期时间选择 | UUDatePicker | `https://github.com/CoderXL/UUDatePicker` | 日期时间选择控件 |
| 五边形展示 | SXFiveScoreShow | `https://github.com/dsxNiubility/SXFiveScoreShow` | 五项能力值五边形雷达展示 |

**我的理解：** UI 类库最容易被「好看」吸引而滥用。我的原则是：能用系统控件解决的就不用第三方库——第三方库意味着额外的包体积、维护成本和潜在的样式不一致。只有系统控件确实做不到（比如酷炫的下拉刷新、复杂图表）才引入。另外，同类型的 HUD 库（MBProgressHUD vs SVProgressHUD）选一个用到底，别在一个项目里混用多个，风格会乱。

```
┌──────────────────────────────────────────────────────────────────┐
│                 HUD / 弹窗类库对比                                │
├──────────────────┬───────────────────────────────────────────────┤
│  MBProgressHUD   │  通用 HUD，加载/进度/文字，最经典              │
│  JDStatusBarNotification │ 状态栏位置，不遮挡内容                │
│  SDCAlertView    │  自定义样式弹窗，替代系统 UIAlertView          │
│  AMPopTip        │  指向性气泡提示，适合引导                     │
│  DZNEmptyDataSet │  空数据占位，专治白屏尴尬                     │
└──────────────────┴───────────────────────────────────────────────┘
```

### 8.4 交互增强层

这类库解决「代码怎么写更优雅、交互怎么做更顺」的问题——响应式编程、自动布局、键盘适配、block 化、JS 交互。

| 用途 | 代表库 | 地址 | 解决什么问题 |
|------|--------|------|--------------|
| 响应式编程 | ReactiveCocoa | `https://github.com/ReactiveCocoa/ReactiveCocoa` | 用信号（Signal）统一处理事件与数据流 |
| 自动布局 | Masonry | `https://github.com/SnapKit/Masonry` | 链式语法写 Auto Layout，替代冗长的 NSLayoutConstraint |
| block 工具包 | BlocksKit | `https://github.com/zwaldowski/BlocksKit` | 把 delegate 方法转成 block 形式 |
| 键盘适配 | TPKeyboardAvoiding | `https://github.com/michaeltyson/TPKeyboardAvoiding` | 有输入时根据键盘弹出自动调整视图位置 |
| 表情面板 | AGEmojiKeyboard | `https://github.com/ayushgoel/AGEmojiKeyboard` | 自定义表情键盘面板 |
| JS 交互 | WebViewJavascriptBridge | `https://github.com/marcuswestin/WebViewJavascriptBridge` | Objective-C 与 JavaScript 双向通信桥接 |
| 富文本 | TLAttributedLabel | `https://github.com/zhouande/TLAttributedLabel` | 图文混排的 Label |
| 表情识别 | MLEmojiLabel | `https://github.com/molon/MLEmojiLabel` | 自动识别网址、号码、邮箱和表情的 Label |
| 视图阴影 | UIView-Shadow-Maker | `https://github.com/Seitk/UIView-Shadow-Maker` | 给 UIView 四边加可自定义阴影 |

```
┌──────────────────────────────────────────────────────────────────┐
│                 Masonry 解决的核心问题                            │
│                                                                  │
│  传统 Auto Layout：                                               │
│  ┌────────────────────────────────────────────┐                  │
│  │ [NSLayoutConstraint constraintWithItem:...  │                  │
│  │  attribute:... relatedBy:... toItem:...]    │                  │
│  │ 代码冗长，可读性差                          │                  │
│  └────────────────────────────────────────────┘                  │
│                      ▼ Masonry 封装                              │
│  Masonry 链式语法：                                               │
│  ┌────────────────────────────────────────────┐                  │
│  │ [view mas_makeConstraints:^(MASConstraintMaker *make) {       │
│  │     make.top.equalTo(superview.mas_top).offset(10);          │
│  │ }];                                                          │
│  │ 简洁直观                                    │                  │
│  └────────────────────────────────────────────┘                  │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** ReactiveCocoa 是「响应式编程思想」的代表，学习曲线陡峭。如果只是偶尔用用 block 回调，没必要上 RAC——它会被引入到整个项目的代码风格里。团队技术栈没有共识时，慎用这类「思想级」的库。

### 8.5 工具支撑层

这类库解决「开发效率和调试」的问题——日志、正则、时间、二维码、分类扩展。

| 用途 | 代表库 | 地址 | 解决什么问题 |
|------|--------|------|--------------|
| 日志记录 | CocoaLumberjack | `https://github.com/CocoaLumberjack/CocoaLumberjack` | 高性能日志框架，替代 NSLog |
| 正则表达式 | RegexKitLite | `https://github.com/wezm/RegexKitLite` | 为 NSString 增加正则匹配能力 |
| XML/HTML 解析 | hpple | `https://github.com/topfunky/hpple` | 解析 XML/HTML 文档 |
| 时间工具 | DateTools | `https://github.com/MatthewYork/DateTools` | 快速获取、比较、增减时间 |
| 二维码扫描 | JxbScanQR | `https://github.com/JxbSir/JxbScanQR` | 仿微信扫码效果，带扫描条 |
| 分类扩展大全 | IOS-Categories | `https://github.com/shaojiankui/IOS-Categories` | 常用 Category 集合 |
| 毛玻璃 | FXBlurView | `https://github.com/nicklockwood/FXBlurView` | 高斯模糊/毛玻璃效果 |

### 8.6 业务功能层

这类库解决「具体业务场景」的问题——分享、IM、评分、深链接、更多控件。

| 用途 | 代表库 | 地址 | 解决什么问题 |
|------|--------|------|--------------|
| 第三方分享 | XMShareModule | `https://github.com/xumeng/XMShareModule` | 快速集成国内三大平台分享 |
| IM 对话 | UUChatTableView | `https://github.com/ZhipingYang/UUChatTableView` | 即时聊天对话界面封装 |
| AppStore 评分 | appirater | `https://github.com/arashpayan/appirater` | 引导用户去 App Store 评分 |
| App 间跳转 | DeepLinkKit | `https://github.com/usebutton/DeepLinkKit` | 处理 Deep Link 实现 App 间跳转 |
| 按钮样式 | BButton | `https://github.com/mattlawer/BButton` | 漂亮样式的 Button |
| 搜索历史标签 | SearchHistory | `https://github.com/zhiwupei/SearchHistory` | 搜索历史标签展示 |
| 设置页面 | ZFSetting | `https://github.com/renzifeng/ZFSetting` | 设置页面的封装 |

```
┌──────────────────────────────────────────────────────────────────┐
│                  五类库的作用总结                                 │
│                                                                  │
│  网络与数据层 → 解决「数据从哪来、怎么存、怎么解析」               │
│  UI 展示层    → 解决「界面元素怎么呈现」                          │
│  交互增强层   → 解决「代码怎么写更优雅」                          │
│  工具支撑层   → 解决「开发调试效率」                              │
│  业务功能层   → 解决「具体业务场景快速落地」                      │
└──────────────────────────────────────────────────────────────────┘
```

---

## 九、源代码实例：从优秀项目里学架构

除了单个库，阅读完整的开源项目源码是提升能力的好方法。这些实例大致分三类：仿写练手类、真实产品类、项目脚手架类。

| 类别 | 项目 | 地址 | 学习价值 |
|------|------|------|----------|
| 脚手架 | MobileProject | `https://github.com/wujunyang/MobileProject` | 快速搭建项目的基础框架 |
| 仿写练手 | 高仿美团 iOS 版 | `https://github.com/lookingstars/meituan` | 仿美团 UI 与业务结构 |
| 仿写练手 | 精仿网易新闻 | `https://github.com/dsxNiubility/SXNews` | 新闻类信息流布局 |
| 仿写练手 | 支付宝高仿版 | `https://github.com/gsdios/GSD_ZHIFUBAO` | 复杂首页与九宫格 |
| 仿写练手 | 高仿百度传课 | `https://github.com/lookingstars/chuanke` | 在线教育类界面 |
| 仿写练手 | 一元云购 | `https://github.com/JxbSir/YiYuanYunGou` | 电商抢购类流程 |
| 真实产品 | WordPress iOS | `https://github.com/wordpress-mobile/WordPress-iOS` | 大型成熟项目架构 |
| 真实产品 | v2ex 客户端 | `https://github.com/singro/v2ex` | 社区论坛类应用 |
| 真实产品 | PHPHub 客户端 | `https://github.com/Aufree/phphub-ios` | 论坛客户端（iOS 8.0 以上） |
| 真实产品 | Coding.net 客户端 | `https://coding.net/u/coding/p/Coding-iOS/git` | 代码托管平台客户端 |

```
┌──────────────────────────────────────────────────────────────────┐
│                  源码学习的正确姿势                               │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 1. 先跑起来   │  克隆代码，编译运行，看整体效果                 │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 2. 看目录结构 │  理解模块划分和分层                            │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 3. 追一条主线 │  比如「登录流程」从 UI 到网络到底层            │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 4. 借鉴并改进 │  摘出优秀设计用到自己的项目                     │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** 读源码时留意笔记里的提示：「v2ex 源码如果报 SVProgressHUD 错，把 Podfile 中的 SVProgressHUD 移除」。老项目的依赖经常因为库版本变化而编译失败，遇到这类报错先别慌，多半是历史遗留依赖问题，按提示调整即可。

---

## 十、辅助软件：Xcode 插件

这类工具不是项目依赖，而是**提升编码效率**的 Xcode 插件。

| 插件 | 地址 | 解决什么问题 |
|------|------|--------------|
| VVDocumenter | `https://github.com/onevcat/VVDocumenter-Xcode` | 输入 `///` 自动生成文档注释 |
| ESJsonFormat-Xcode | `https://github.com/EnjoySR/ESJsonFormat-Xcode` | 把 JSON 格式化输出为模型属性 |
| KSImageNamed-Xcode | `https://github.com/ksuther/KSImageNamed-Xcode` | 写图片名时自动提示补全 |
| RTImageAssets | `https://github.com/rickytan/RTImageAssets` | 图片资源转换（如 2x/3x 图处理） |

```
┌──────────────────────────────────────────────────────────────────┐
│                  Xcode 插件的作用范围                             │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 编写注释      │  VVDocumenter：/// 生成规范文档注释             │
│  └──────────────┘                                                │
│  ┌──────────────┐                                                │
│  │ 写模型        │  ESJsonFormat：JSON → 模型属性                  │
│  └──────────────┘                                                │
│  ┌──────────────┐                                                │
│  │ 写图片名      │  KSImageNamed：输入时提示图片名                 │
│  └──────────────┘                                                │
│  ┌──────────────┐                                                │
│  │ 管理图片      │  RTImageAssets：图片资源转换                    │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

```
┌──────────────────────────────────────────────────────────────────┐
│                  插件安装与使用流程                               │
│                                                                  │
│  ┌──────────────┐                                                │
│  │ 下载插件源码  │                                                │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 编译插件      │  Command+B                                     │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 重启 Xcode    │                                                │
│  └──────┬───────┘                                                │
│         ▼                                                        │
│  ┌──────────────┐                                                │
│  │ 在编辑区使用  │                                                │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** Xcode 插件在 Xcode 8 之后签名机制变严，老插件可能需要重新签名或用 Xcode 的插件管理工具（如 Alcatraz）才能加载。笔记里的插件大多是老牌插件，在新版 Xcode 上能否直接用需要实测。

---

## 十一、常用网址资源

最后整理一批开发之外的实用网站，按用途分类。

| 用途 | 网站 | 地址 |
|------|------|------|
| 压缩解压 | 7-zip | `https://www.7-zip.org` |
| FTP 客户端 | NCH Classic FTP | `https://www.nchsoftware.com/classic/` |
| Xcode 真机测试支持 | iOSDeviceSupport 汇总 | `https://gitee.com/Han0/iOSDeviceSupport` |
| AI 绘画 | tusi.art | `https://tusi.art` |
| 免费听歌下载 | 音乐工具站 | `https://tools.liumingye.cn/music/#/` |
| 世界名画 | gallerix.asia | `https://gallerix.asia` |
| 在线小游戏 | poki | `https://poki.cn` |
| 在线钢琴 | autopiano | `https://www.autopiano.cn` |

```
┌──────────────────────────────────────────────────────────────────┐
│                    网址资源分类                                   │
├──────────────────────────────────────────────────────────────────┤
│  开发工具类：                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ 7-zip（压缩）/ NCH FTP（传输）/ iOSDeviceSupport（真机）   │   │
│  └──────────────────────────────────────────────────────────┘   │
│  效率娱乐类：                                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ AI 绘画 / 听歌 / 名画 / 小游戏 / 在线钢琴                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

Xcode 真机测试支持文件的用法：把对应 iOS 版本的 DeviceSupport 文件下载后，放到 Xcode 的 DeviceSupport 目录下，就能让旧版 Xcode 支持新系统版本的真机调试。

```
┌──────────────────────────────────────────────────────────────────┐
│              iOSDeviceSupport 使用流程                           │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ 下载对应版本 zip      │                                        │
│  │ （如 16.6.zip）       │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 解压得到版本文件夹     │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 放到 Xcode 的         │                                        │
│  │ DeviceSupport 目录    │                                        │
│  └──────────┬───────────┘                                        │
│             ▼                                                    │
│  ┌──────────────────────┐                                        │
│  │ 重启 Xcode，连接真机   │                                        │
│  └──────────────────────┘                                        │
└──────────────────────────────────────────────────────────────────┘
```

**我的提醒：** 这类第三方网址随时可能失效或变更，收录时记下用途即可，不要当成永久可用的资源。涉及下载的站点，注意核对文件安全性，避免下载到被篡改的安装包。

---

## 十二、知识地图与总结

```
┌──────────────────────────────────────────────────────────────────┐
│              iOS 工具链与第三方库知识地图                         │
│                                                                  │
│  【环境层】                                                      │
│  RVM（Ruby 版本）→ ruby 2.6.3                                     │
│  Shell 环境变量 → .bash_profile / .zshrc                          │
│                                                                  │
│  【包管理层】                                                    │
│  RubyGems → gem install cocoapods                                │
│  Homebrew → brew install/update/list/info                        │
│  git → 分布式版本管理                                             │
│                                                                  │
│  【依赖层】                                                      │
│  CocoaPods → pod setup / init / install                          │
│  Podfile → platform / target / pod                               │
│                                                                  │
│  【第三方库五类】                                                │
│  网络与数据 / UI 展示 / 交互增强 / 工具支撑 / 业务功能             │
│                                                                  │
│  【效率层】                                                      │
│  源码实例学习 + Xcode 插件 + 实用网址                            │
└──────────────────────────────────────────────────────────────────┘
```

**一句话总结：** iOS 工具链是一条「环境 → 包管理 → 依赖管理 → 效率工具」的完整链路——RVM 管 Ruby 版本，RubyGems 和 Homebrew 管软件包，CocoaPods 管项目依赖，git 管代码版本；第三方库按「网络数据、UI 展示、交互增强、工具支撑、业务功能」五类选型，配合优秀源码实例和 Xcode 插件提升效率。理解每一层解决什么问题，比记住具体命令更重要。
