# Git 命令与工作流实战手册

**2019-12-01**

面向读者：已经用过 Git 提交代码、但对其内部模型和分支管理只知其一不知其二的开发者。本文既是一份可随时查阅的命令手册，也解释了每条命令背后的原理，帮助你在遇到冲突、误删、回退等场景时知道该用哪条命令。

---

## 一、理解 Git：从「文件快照」说起

很多人把 Git 当成一个「高级的 SVN」来用，只会 `add` 和 `commit`，一旦遇到问题就懵了。要真正用好 Git，先得理解它的模型。

### 1.1 Git 与集中式版本控制的区别

SVN 这类集中式工具，本地只有一份工作副本，历史版本全在服务器上。Git 是分布式的——你 clone 下来的仓库包含了完整的历史记录，断网也能提交、查看日志、创建分支。

```text
┌──────────────────────┐        ┌──────────────────────┐
│     集中式 (SVN)       │        │     分布式 (Git)       │
├──────────────────────┤        ├──────────────────────┤
│  服务器：全部历史       │        │  服务器：一份完整仓库   │
│  本地：只有工作副本      │        │  本地：完整仓库 + 历史  │
│  提交必须联网           │        │  提交可离线，稍后推送   │
└──────────────────────┘        └──────────────────────┘
              │                              │
              ▼                              ▼
     断网就寸步难行                  断网照样 commit / log / branch
```

我的理解：分布式带来的最大好处不是「去中心化」这种宏大叙事，而是**本地操作的速度**。创建分支、切换分支、查看日志都是纯本地操作，瞬间完成。理解了这一点，你就不会再把「建分支」当成一个需要慎重对待的重操作。

### 1.2 四个区域：工作区、暂存区、本地仓库、远程仓库

这是 Git 最核心的心智模型。文件在四个区域之间流动，绝大多数命令只是把文件从一个区域移到另一个区域。

```text
┌───────────┐   git add   ┌───────────┐  git commit  ┌───────────┐
│  工作区    │ ──────────▶ │  暂存区    │ ───────────▶ │ 本地仓库   │
│ Working   │             │  Index    │              │  .git/    │
│ Directory │ ◀────────── │           │ ◀─────────── │ HEAD      │
└───────────┘ git checkout└───────────┘   git reset  └─────┬─────┘
                                                          │
                                              git push ───┼─── git pull
                                                          ▼
                                                  ┌───────────┐
                                                  │ 远程仓库   │
                                                  │  origin   │
                                                  └───────────┘
```

我的提醒：很多诡异问题的根源，都是没搞清楚文件当前在哪个区域。比如 `git add .` 之后又改了文件，直接 `commit` 提交的是暂存区里的旧版本，而不是你刚改的新版本。记住「commit 只认暂存区」这条铁律。

### 1.3 一次提交的完整生命周期

```text
  编辑文件
     │
     ▼
┌─────────────────┐
│ 工作区修改        │  git status 看到红色
└────────┬────────┘
         │ git add
         ▼
┌─────────────────┐
│ 暂存区暂存        │  git status 看到绿色
└────────┬────────┘
         │ git commit
         ▼
┌─────────────────┐
│ HEAD 指向新提交   │  git log 看到新记录
└────────┬────────┘
         │ git push
         ▼
┌─────────────────┐
│ 远程仓库更新      │  其他人能 pull 到
└─────────────────┘
```

---

## 二、环境准备：SSH 密钥与全局配置

### 2.1 生成 SSH 密钥

使用 SSH 协议连接远程仓库免去了每次输入密码的麻烦。先进入 `.ssh` 目录：

```bash
cd ~/.ssh
```

生成密钥（`-C` 后面填你的邮箱作为注释）：

```bash
ssh-keygen -t rsa -C <your-email@example.com>
```

查看公钥内容，复制出来配置到代码托管平台：

```bash
cat ~/.ssh/id_rsa.pub
```

```text
┌──────────────────────────────────────────────┐
│           SSH 密钥生成流程                      │
├──────────────────────────────────────────────┤
│ 1. cd ~/.ssh                                 │
│ 2. ssh-keygen -t rsa -C <邮箱>                │
│       ├─ 生成 id_rsa       (私钥，绝不外泄)     │
│       └─ 生成 id_rsa.pub   (公钥，贴到服务器)   │
│ 3. cat ~/.ssh/id_rsa.pub 复制公钥              │
│ 4. 粘贴到代码托管平台的 SSH Keys 设置           │
└──────────────────────────────────────────────┘
```

我的提醒：`id_rsa` 是私钥，**任何情况下都不要发给别人或提交到仓库**。只需要把 `id_rsa.pub` 的内容贴到平台上。如果私钥泄露，立刻 `ssh-keygen` 重新生成一对并删除平台上的旧公钥。

### 2.2 全局配置

```bash
# 配置用户名
git config --global user.name "your-name"

# 配置邮箱
git config --global user.email "your-email@example.com"

# 让 status 等命令自动着色
git config --global color.ui true

# 分项控制着色
git config --global color.status auto
git config --global color.diff auto
git config --global color.branch auto
git config --global color.interactive auto
```

```text
┌──────────────────────────────────────────────┐
│         git config 的三级作用域                │
├────────────────┬─────────────────────────────┤
│ --system       │ /etc/gitconfig，所有用户      │
│ --global       │ ~/.gitconfig，当前用户所有仓库│
│ 仓库级（默认）   │ .git/config，仅当前仓库       │
└────────────────┴─────────────────────────────┘
优先级：仓库级 > global > system
```

我的理解：company 项目和个人项目往往需要用不同的提交邮箱。这时不要在 global 里写死邮箱，而是在各自的仓库里用 `git config user.email "..."`（不加 `--global`）单独设置，这样提交记录的邮箱就正确了。

### 2.3 初始化仓库

```bash
git init    # 初始化本地 Git 仓库（创建新仓库）
```

```text
┌──────────────────────────────────────────────┐
│  git init 前后对比                             │
├──────────────────────────────────────────────┤
│ 之前：普通目录                                 │
│   project/                                    │
│     ├─ main.m                                 │
│     └─ README                                 │
│                                               │
│ 之后：多了 .git 目录                           │
│   project/                                    │
│     ├─ .git/      ← 所有版本信息都在这里         │
│     ├─ main.m                                 │
│     └─ README                                 │
└──────────────────────────────────────────────┘
```

---

## 三、.gitignore：让该忽略的文件真正被忽略

### 3.1 创建忽略规则

在仓库根目录创建 `.gitignore` 文件，每行写一个要忽略的文件或文件夹。一个 Xcode 项目的典型配置：

```text
# Xcode
.DS_Store
*.xcuserstate
```

也可以写成更完整的版本：

```text
target
bin
*.db
```

```text
┌──────────────────────────────────────────────┐
│  .gitignore 匹配规则速查                       │
├────────────────────┬─────────────────────────┤
│ .DS_Store          │ 忽略所有同名文件          │
│ *.xcuserstate      │ 忽略所有匹配后缀的文件     │
│ build/             │ 忽略 build 目录           │
│ !important.txt     │ 例外：不忽略该文件         │
│ /temp.log          │ 只忽略根目录的 temp.log   │
└────────────────────┴─────────────────────────┘
```

### 3.2 关键问题：新增的忽略规则为什么不生效？

这是最高频的坑之一。原因很简单：**Git 有缓存，已经被追踪的文件不会因为加了 `.gitignore` 就自动停止追踪**。解决办法是清除缓存后重新提交：

```bash
git rm -r --cached .
git add .
git commit -m 'update .gitignore'
git push origin master
```

```text
┌──────────────────────────────────────────────┐
│   .gitignore 不生效的修复流程                   │
├──────────────────────────────────────────────┤
│ 1. git rm -r --cached .                      │
│    → 把文件从「追踪列表」移除，但保留磁盘文件    │
│                                              │
│ 2. git add .                                 │
│    → 重新添加，此时 .gitignore 规则生效         │
│                                              │
│ 3. git commit -m 'update .gitignore'          │
│    → 提交这次「取消追踪」的变更                 │
│                                              │
│ 4. git push origin master                    │
│    → 同步到远端                               │
└──────────────────────────────────────────────┘
```

我的提醒：`git rm -r --cached .` 中的 `--cached` 是关键参数，它只从索引中删除，**不会删除你磁盘上的实际文件**。如果误写成 `git rm -r .`，本地文件就真没了。执行前一定要检查参数拼写。

我的理解二：更好的习惯是**在项目一开始就建立 `.gitignore`**，而不是等文件被误提交之后再补救。Xcode 项目尤其要注意，`.xcuserstate`、断点信息、对勾文件（`xcuserdata`）都是典型的「不该进仓库」的文件。

---

## 四、日常命令清单（一）：查看状态与提交

这一节把最常用的命令按功能分组讲解。每条命令都给出原文和说明。

### 4.1 查看状态

```bash
git status                      # 查看当前版本状态（是否修改）
git log                         # 显示提交日志
git log -1                      # 显示 1 行日志，-n 为 n 行
git log -5
git log --stat                  # 显示提交日志及相关变动文件
git log -p -m
git log --pretty=format:'%h %s' --graph   # 图示提交日志
```

```text
┌──────────────────────────────────────────────────┐
│  git log 常用参数                                  │
├──────────────────────┬───────────────────────────┤
│ -1 / -5              │ 只显示最近 1 / 5 条        │
│ --stat               │ 附带显示变动的文件及行数    │
│ -p                   │ 显示每次提交的完整 diff     │
│ --graph              │ 用 ASCII 图形显示分支       │
│ --pretty=format:'%h %s' │ 自定义输出格式（短hash+标题）│
└──────────────────────┴───────────────────────────┘
```

我的理解：`git log --pretty=format:'%h %s' --graph` 是排查分支问题的利器。`%h` 是短提交号，`%s` 是提交说明，配合 `--graph` 能一眼看清提交拓扑。建议把它设成别名，比如 `git config --global alias.lg "log --pretty=format:'%h %s' --graph"`。

### 4.2 添加与提交

```bash
git add xyz                     # 添加 xyz 文件至 index
git add .                       # 增加当前子目录下所有更改过的文件至 index
git commit -m 'xxx'             # 提交
git commit --amend -m 'xxx'     # 合并上一次提交（用于反复修改）
git commit -am 'xxx'            # 将 add 和 commit 合为一步
```

```text
┌──────────────────────────────────────────────┐
│  三种提交方式对比                              │
├────────────────────┬─────────────────────────┤
│ git add .          │ 暂存所有改动（含新文件）   │
│ git commit -am     │ 跳过 add，仅限已追踪文件   │
│ git commit --amend │ 修改上一次提交，不产生新记录│
└────────────────────┴─────────────────────────┘
我的提醒：--amend 会改写历史，只适用于尚未 push 的提交
```

我的提醒：`git commit -am` 对**新创建的文件无效**，因为新文件还没被追踪（`git add` 过）。提交新文件必须先用 `git add`。此外，`--amend` 会改写上一次提交，一旦已经 push 到远端，就不要再用它，否则会造成历史分叉。

### 4.3 删除与移动

```bash
git rm xxx                      # 删除 index 中的文件
git rm -r *                     # 递归删除
git mv README README2           # 重命名文件 README 为 README2
```

```text
┌──────────────────────────────────────────────┐
│  删除文件的几种方式                            │
├────────────────────┬─────────────────────────┤
│ git rm xxx         │ 删除文件并暂存这次删除     │
│ git rm -r *        │ 递归删除所有文件          │
│ git rm --cached    │ 只取消追踪，保留本地文件   │
│ git mv old new     │ 重命名，等价于 mv + add   │
└────────────────────┴─────────────────────────┘
```

---

## 五、日常命令清单（二）：查看差异与历史

### 5.1 diff 命令族

```bash
git diff                        # 显示所有未添加至 index 的变更
git diff --cached               # 显示所有已添加 index 但还未 commit 的变更
git diff HEAD^                  # 比较与上一个版本的差异
git diff HEAD -- ./lib          # 比较与 HEAD 版本 lib 目录的差异
git diff origin/master..master  # 比较远程 master 上有本地 master 上没有的
git diff origin/master..master --stat  # 只显示差异的文件，不显示具体内容
```

```text
┌──────────────────────────────────────────────────┐
│  git diff 三种常见比较                             │
├────────────────────┬─────────────────────────────┤
│ git diff           │ 工作区 vs 暂存区（未 add 的） │
│ git diff --cached  │ 暂存区 vs HEAD（已 add 未提交）│
│ git diff HEAD      │ 工作区 vs HEAD（全部改动）    │
└────────────────────┴─────────────────────────────┘
```

我的提醒：提交前养成用 `git diff --cached` 过一遍的习惯，确认暂存区里的内容正是你想提交的。很多「提交了不该提交的东西」的事故，都是因为跳过了这一步。

### 5.2 show 命令族

```bash
git show dfb02e6e4f2f7b573337763e5c0013802e392818  # 显示某个提交的详细内容
git show dfb02                  # 可只用 commit id 的前几位
git show HEAD                   # 显示 HEAD 提交日志
git show HEAD^                  # 显示 HEAD 的父（上一个版本）的提交日志
git show HEAD~3                 # 显示往前 3 个版本的提交
git show v2.0                   # 显示 v2.0 的日志及详细内容
git show -s --pretty=raw 2be7fcb476
git show HEAD@{5}
git show master@{yesterday}     # 显示 master 分支昨天的状态
```

```text
┌──────────────────────────────────────────────┐
│  HEAD 的相对引用语法                           │
├────────────────────┬─────────────────────────┤
│ HEAD^              │ 上一个提交（第一父提交）    │
│ HEAD^^             │ 上两个提交                │
│ HEAD^5             │ 上 5 个提交               │
│ HEAD~3             │ 上 3 个提交（等价于 ^^ ^） │
│ HEAD@{5}           │ reflog 中第 5 次的位置     │
│ master@{yesterday} │ master 昨天所指的位置      │
└────────────────────┴─────────────────────────┘
```

我的理解：`^` 和 `~` 在简单线性历史上效果一样，但在合并提交（有两个父提交）时有区别：`^2` 表示第二父提交，`~2` 表示沿第一父链往上两代。日常开发中 `~` 用得更多。

### 5.3 底层查看命令

```bash
git ls-files                    # 列出 git index 包含的文件
git show-branch                 # 图示当前分支历史
git show-branch --all           # 图示所有分支历史
git whatchanged                 # 显示提交历史对应的文件修改
git ls-tree HEAD                # 内部命令：显示某个 git 对象
git rev-parse v2.0              # 内部命令：显示某个 ref 对应的 SHA1 HASH
```

```text
┌──────────────────────────────────────────────┐
│  日常命令 vs 底层命令                          │
├────────────────────┬─────────────────────────┤
│ git log / show     │ 面向人的高层命令          │
│ git ls-tree        │ 查看树对象，面向底层      │
│ git rev-parse      │ 把引用解析成 SHA1         │
│ git cat-file       │ 查看对象原始内容          │
└────────────────────┴─────────────────────────┘
我的提醒：底层命令日常很少直接用，写脚本时才会用到
```

---

## 六、远程仓库操作

### 6.1 克隆与远程定义

```bash
git clone git://github.com/jquery/jquery.git   # 检出仓库
git remote -v                   # 查看远程仓库
git remote add [name] [url]     # 添加远程仓库
git remote rm [name]            # 删除远程仓库
git remote set-url --push [name] [newUrl]      # 修改远程仓库的推送地址
```

```text
┌──────────────────────────────────────────────┐
│        远程仓库管理命令                        │
├────────────────────┬─────────────────────────┤
│ git clone <url>    │ 下载整个仓库到本地        │
│ git remote -v      │ 查看已配置的远程地址       │
│ git remote add     │ 新增一个远程别名          │
│ git remote rm      │ 删除远程别名              │
│ git remote set-url │ 修改远程地址（如换仓库）   │
└────────────────────┴─────────────────────────┘
```

我的理解：`origin` 只是 clone 时 Git 默认起的别名，没有特殊含义。你可以用 `git remote add backup <url>` 添加多个远程，比如同时推送到主仓库和备份仓库。

### 6.2 拉取与推送

```bash
git pull [remoteName] [localBranchName]   # 拉取远程仓库
git push [remoteName] [localBranchName]   # 推送远程仓库
git fetch                       # 获取所有远程分支（不更新本地分支，另需 merge）
git fetch --prune               # 获取所有原创分支并清除服务器上已删掉的分支
git pull origin master          # 获取远程 master 并 merge 到当前分支
git push origin master          # 将当前分支 push 到远程 master 分支
```

```text
┌──────────────────────────────────────────────┐
│         fetch 与 pull 的区别                   │
├────────────────────┬─────────────────────────┤
│ git fetch          │ 只下载，不合并。安全       │
│ git pull           │ fetch + merge，直接合并   │
│ git pull --rebase  │ fetch + rebase，历史更干净 │
└────────────────────┴─────────────────────────┘
```

我的提醒：`git pull` 等价于 `git fetch` + `git merge`，在多人协作时可能产生多余的合并提交。推荐先 `git fetch` 看一眼远端变化，再决定用 `merge` 还是 `rebase` 合并，这样历史更可控。

### 6.3 推送本地分支作为远程分支

```bash
git push origin test:master     # 提交本地 test 分支作为远程的 master 分支
git push origin test:test       # 提交本地 test 分支作为远程的 test 分支
```

```text
┌──────────────────────────────────────────────┐
│  git push <remote> <local>:<remote> 语法      │
├──────────────────────────────────────────────┤
│ 冒号左边：本地分支名                           │
│ 冒号右边：远程分支名                           │
│                                              │
│ git push origin test:master                  │
│   → 把本地 test 推成远程 master               │
│ git push origin :hotfixes/BJVEP933           │
│   → 左边为空，表示删除远程该分支               │
└──────────────────────────────────────────────┘
```

我的理解：冒号语法的「左边为空即删除远程分支」这个规则很巧妙，也很危险。执行 `git push origin :branch` 之前务必确认分支名没写错，因为远程分支删除后恢复起来很麻烦。

---

## 七、分支操作

### 7.1 查看与创建分支

```bash
git branch                      # 显示本地分支
git branch -r                   # 显示所有远程分支
git branch -a                   # 显示所有分支
git branch [name]               # 创建本地分支（不会自动切换）
git checkout [name]             # 切换分支
git checkout -b [name]          # 创建新分支并立即切换
git branch --contains 50089     # 显示包含提交 50089 的分支
git branch --merged             # 显示所有已合并到当前分支的分支
git branch --no-merged          # 显示所有未合并到当前分支的分支
```

```text
┌──────────────────────────────────────────────┐
│         分支查看命令速查                       │
├────────────────────┬─────────────────────────┤
│ git branch         │ 本地分支列表              │
│ git branch -r      │ 远程分支列表              │
│ git branch -a      │ 本地 + 远程全部            │
│ git branch --merged│ 已合并到当前的分支         │
│ git branch --no-merged │ 尚未合并的分支         │
└────────────────────┴─────────────────────────┘
```

我的提醒：`git branch --merged` 和 `--no-merged` 是清理分支的好帮手。已合并的分支通常可以安全删除；未合并的分支要小心，里面可能有还没合入主线的代码。

### 7.2 创建与切换的完整写法

```bash
git checkout -b master_copy                 # 从当前分支创建新分支 master_copy 并检出
git checkout -b master master_copy          # 上面的完整版
git checkout features/performance           # 检出已存在的 features/performance 分支
git checkout --track hotfixes/BJVEP933      # 检出远程分支并创建本地跟踪分支
git checkout v2.0                           # 检出版本 v2.0
git checkout -b devel origin/develop        # 从远程 develop 创建新本地分支 devel 并检出
git checkout -- README                      # 检出 HEAD 版本的 README（可用于修改错误回退）
```

```text
┌──────────────────────────────────────────────┐
│  checkout 的几种用法                          │
├────────────────────┬─────────────────────────┤
│ checkout <branch>  │ 切换分支                 │
│ checkout -b <name> │ 新建并切换               │
│ checkout -b <新> <源> │ 从指定分支新建并切换   │
│ checkout -- <file> │ 用 HEAD 版本覆盖文件      │
│ checkout <tag>     │ 切换到某个标签（游离 HEAD）│
└────────────────────┴─────────────────────────┘
```

我的提醒：`git checkout -- README` 会**丢弃**你对 README 的所有未提交修改，且无法撤销。执行前确认这个文件确实不需要了。更安全的做法是先 `git stash` 备份。

### 7.3 合并分支

```bash
git branch -m master master_copy     # 本地分支改名
git merge origin/master              # 合并远程 master 分支至当前分支
git cherry-pick ff44785404a8e        # 合并某个提交的修改
git rebase                           # 变基，把当前分支的提交移到目标分支顶端
```

```text
┌──────────────────────────────────────────────┐
│  merge vs rebase vs cherry-pick               │
├────────────────────┬─────────────────────────┤
│ merge              │ 生成一个合并提交，历史真实 │
│ rebase             │ 改写提交，线性历史更整洁  │
│ cherry-pick        │ 挑单个提交应用到当前分支  │
└────────────────────┴─────────────────────────┘
```

我的理解：merge 保留真实的历史分叉，rebase 制造干净的线性历史。团队协作用的**公共分支**上不要 rebase，因为改写历史会让其他人的本地仓库和远端对不上；个人**特性分支**在合并前 rebase 一下，能让提交历史更好读。

### 7.4 删除分支

```bash
git push origin :hotfixes/BJVEP933       # 删除远程仓库的 hotfixes/BJVEP933 分支
git branch -d hotfixes/BJVEP933          # 删除本地分支（已合并的才能删）
git branch -D hotfixes/BJVEP933          # 强制删除本地分支（未合并也能删）
```

```text
┌──────────────────────────────────────────────┐
│  删除分支的三种方式                            │
├────────────────────┬─────────────────────────┤
│ git branch -d      │ 安全删除，未合并会拒绝     │
│ git branch -D      │ 强制删除，未合并也会删     │
│ git push origin :名 │ 删除远程分支              │
└────────────────────┴─────────────────────────┘
我的提醒：-D 是不可逆操作，执行前确认分支里的代码真的不要了
```

### 7.5 创建空分支

```bash
git symbolic-ref HEAD refs/heads/[name]
rm .git/index
git clean -fdx
```

```text
┌──────────────────────────────────────────────┐
│  创建空分支（orphan branch）                   │
├──────────────────────────────────────────────┤
│ 1. git symbolic-ref HEAD refs/heads/[name]   │
│    → 把 HEAD 指向一个不存在的新分支            │
│ 2. rm .git/index                             │
│    → 清空索引                                │
│ 3. git clean -fdx                            │
│    → 删除所有未追踪文件                        │
│                                              │
│ 警告：执行前先提交当前分支的修改，否则会被清空   │
└──────────────────────────────────────────────┘
```

我的提醒：这三步会**强制删干净**工作区里未追踪的文件，且无法后悔。执行命令前一定要先 `git add` + `git commit` 保存当前分支的修改。更现代的替代方案是 `git checkout --orphan <name>`。

---

## 八、标签（Tag）操作

标签用于标记发布节点，比如 v1.0、v2.0。和分支不同，标签是不可移动的。

### 8.1 基础操作

```bash
git tag                         # 显示已存在的 tag
git tag -a v2.0 -m 'xxx'        # 增加 v2.0 的 tag（带注释）
git tag [name]                  # 创建版本
git tag -d [name]               # 删除版本
git tag -r                      # 查看远程版本
git log v2.0                    # 显示 v2.0 的日志
```

```text
┌──────────────────────────────────────────────┐
│         标签基本操作                           │
├────────────────────┬─────────────────────────┤
│ git tag            │ 列出所有标签              │
│ git tag -a <名> -m │ 创建带注释的标签（推荐）   │
│ git tag <名>       │ 创建轻量标签              │
│ git tag -d <名>    │ 删除本地标签              │
│ git show <tag>     │ 查看标签指向的提交         │
└────────────────────┴─────────────────────────┘
```

我的理解：轻量标签只是一个指向提交的指针，带注释标签（`-a`）则是一个完整的 Git 对象，包含打标签的人、时间、说明。发布版本应该用带注释标签，信息更完整。

### 8.2 远程标签

```bash
git push origin [name]          # 创建远程版本（本地版本 push 到远程）
git push origin :refs/tags/[name]   # 删除远程版本
git pull origin --tags          # 合并远程仓库的 tag 到本地
git push origin --tags          # 上传本地 tag 到远程仓库
git push --tags                 # 把所有 tag 推送到远程仓库
```

```text
┌──────────────────────────────────────────────┐
│  默认 git push 不会推送标签                    │
├────────────────────┬─────────────────────────┤
│ git push           │ 只推分支，不推标签        │
│ git push --tags    │ 推送所有本地标签          │
│ git push origin v1.0 │ 只推指定标签            │
└────────────────────┴─────────────────────────┘
```

我的提醒：`git tag -d` 只删除本地标签，**不会**删除远程标签。要删除远程标签必须显式执行 `git push origin :refs/tags/<name>`。很多人以为 `git tag -d` 就够了，结果远程标签还在。

---

## 九、撤销与回退：reset、revert、reflog、stash

这一节是「救命」章节。代码改错了怎么办？分几种情况。

### 9.1 reset：重置到某个提交

```bash
git reset --hard HEAD           # 将当前版本重置为 HEAD（通常用于 merge 失败回退）
```

```text
┌──────────────────────────────────────────────────┐
│  git reset 三种模式                               │
├──────────────┬───────────────────────────────────┤
│ --soft       │ 只移动 HEAD，改动留在暂存区         │
│ --mixed      │ 移动 HEAD + 清空暂存区（默认）      │
│ --hard       │ 连工作区一起重置，改动全部丢弃      │
└──────────────┴───────────────────────────────────┘
```

我的提醒：`--hard` 是最危险的参数，它会把工作区和暂存区的改动全部丢弃。除非你确定不要了，否则先用 `--soft` 或先 `git stash` 备份。

### 9.2 revert：撤销某个提交

```bash
git revert dfb02e6e4f2f7b573337763e5c0013802e392818
```

```text
┌──────────────────────────────────────────────┐
│  reset vs revert                              │
├────────────────────┬─────────────────────────┤
│ git reset          │ 移动指针，改写历史        │
│ git revert         │ 新建一个反向提交，历史保留 │
└────────────────────┴─────────────────────────┘
我的理解：已经 push 到远端的提交，用 revert 撤销更安全
```

我的理解：如果提交已经推送到远端被别人拉取了，用 `reset` 改写历史会造成别人的仓库和远端不一致；用 `revert` 则是在原提交之上新建一个「反向操作」的提交，历史线保持完整，所有人都能正常同步。

### 9.3 reflog：找回「丢失」的提交

```bash
git reflog                      # 显示所有提交，包括孤立节点
```

```text
┌──────────────────────────────────────────────┐
│  reflog 的作用                                 │
├──────────────────────────────────────────────┤
│ 记录 HEAD 的每一次移动                         │
│ 包括被 reset 掉的、被删分支上的提交             │
│                                              │
│ 场景：git reset --hard 之后后悔了              │
│ 用 git reflog 找到之前的 commit id             │
│ 再 git reset --hard <commit id> 恢复           │
└──────────────────────────────────────────────┘
```

我的提醒：reflog 是本地操作记录，默认只保留 90 天，而且不会随 push 同步到远端。所以它是「本地后悔药」，不是备份。重要的代码还是要靠远程仓库来保障。

### 9.4 stash：暂存当前修改

```bash
git stash                       # 暂存当前修改，将所有置为 HEAD 状态
git stash list                  # 查看所有暂存
git stash show -p stash@{0}     # 参考第一次暂存的内容
git stash apply stash@{0}       # 应用第一次暂存（不删除 stash 记录）
```

```text
┌──────────────────────────────────────────────┐
│  stash 常用操作                                │
├────────────────────┬─────────────────────────┤
│ git stash          │ 把当前改动存起来，工作区清空│
│ git stash list     │ 列出所有 stash            │
│ git stash apply    │ 恢复，但保留 stash 记录     │
│ git stash pop      │ 恢复，并删除 stash 记录     │
│ git stash drop     │ 删除 stash 记录            │
└────────────────────┴─────────────────────────┘
```

我的理解：stash 最适合这种场景——你正在改一堆代码，突然要切到别的分支修 bug。与其提交一个「WIP」的半成品提交，不如 `git stash` 存起来，修完 bug 回来 `git stash pop` 继续。注意 stash 默认不会暂存未追踪的新文件，需要加 `-u` 参数。

---

## 十、子模块（Submodule）

子模块让你把一个 Git 仓库作为另一个仓库的子目录，同时保持各自独立的历史。

### 10.1 添加与更新

```bash
git submodule add [url] [path]
git submodule add git://github.com/soberh/ui-libs.git src/main/webapp/ui-libs
git submodule init      # 只在首次检出仓库时运行一次
git submodule update    # 每次更新或切换分支后都需要运行
```

```text
┌──────────────────────────────────────────────┐
│  子模块的工作方式                              │
├──────────────────────────────────────────────┤
│ 主仓库记录：子模块的 URL 和某个 commit id      │
│ 子模块目录：一个独立的 .git 仓库               │
│                                              │
│ clone 主仓库后，子模块目录是空的               │
│   需要 submodule init + update 才会下载内容    │
└──────────────────────────────────────────────┘
```

我的提醒：很多人 clone 了带子模块的仓库，发现子模块目录是空的，以为下载失败了。这是正常现象——必须执行 `git submodule init && git submodule update` 才会拉取子模块内容。也可以用 `git clone --recursive` 一步到位。

### 10.2 删除子模块（四步）

```bash
# 1. 取消追踪
git rm --cached [path]

# 2. 编辑 .gitmodules 文件，将子模块的相关配置节点删除掉

# 3. 编辑 .git/config 文件，将子模块的相关配置节点删除掉

# 4. 手动删除子模块残留的目录
```

```text
┌──────────────────────────────────────────────┐
│        删除子模块四步走                        │
├──────────────────────────────────────────────┤
│ 1. git rm --cached [path]                    │
│ 2. 编辑 .gitmodules，删除对应配置节点          │
│ 3. 编辑 .git/config，删除对应配置节点          │
│ 4. rm -rf 子模块目录                          │
└──────────────────────────────────────────────┘
```

我的提醒：Git 没有提供一条删除子模块的命令，必须手动清理这四处。漏掉任何一处，后续都会留下诡异的残留。清理完建议提交一次，把 `.gitmodules` 的改动同步给团队。

---

## 十一、其他实用命令

```bash
git grep "delete from"                          # 在文件中搜索文本
git grep -e '#define' --and -e SORT_DIRENT      # 组合多个搜索条件
git gc                                          # 垃圾回收，清理无用对象
git fsck                                        # 检查仓库完整性
```

```text
┌──────────────────────────────────────────────┐
│  维护命令                                      │
├────────────────────┬─────────────────────────┤
│ git grep           │ 在版本库内容中搜索，比 grep 快 │
│ git gc             │ 压缩对象、清理垃圾，减小体积 │
│ git fsck           │ 检查对象库完整性，发现损坏   │
└────────────────────┴─────────────────────────┘
```

我的理解：`git grep` 和普通的 `grep -r` 不同，它只在**被 Git 追踪的文件**里搜索，默认跳过 `.git` 目录和未追踪文件，结果更干净。在大型仓库里搜索代码，它比 `grep -r` 快得多。

---

## 十二、典型工作流实战

理解了命令，再看几个完整的实战流程。

### 12.1 日常开发流程

```text
┌──────────────────────────────────────────────┐
│           日常开发标准流程                      │
├──────────────────────────────────────────────┤
│ 1. git pull              → 同步远端最新代码    │
│ 2. git checkout -b feature/xxx → 创建特性分支   │
│ 3. 写代码...                                  │
│ 4. git status / git diff → 检查改动            │
│ 5. git add .                                  │
│ 6. git commit -m '...'                        │
│ 7. git push origin feature/xxx                │
│ 8. 提 PR / MR 合并到主分支                     │
└──────────────────────────────────────────────┘
```

### 12.2 紧急修复线上 bug

```text
┌──────────────────────────────────────────────┐
│         Hotfix 流程                            │
├──────────────────────────────────────────────┤
│ 1. git stash              → 暂存手头工作       │
│ 2. git checkout master                        │
│ 3. git pull                                   │
│ 4. git checkout -b hotfix/xxx                 │
│ 5. 改代码 → commit → push                      │
│ 6. 合并回 master 和 develop                    │
│ 7. git checkout feature/xxx                   │
│ 8. git stash pop           → 恢复手头工作       │
└──────────────────────────────────────────────┘
```

### 12.3 误删文件的恢复

```text
┌──────────────────────────────────────────────┐
│  文件删错了怎么办？                            │
├──────────────────────────────────────────────┤
│ 情况一：还没 commit                            │
│   → git checkout -- <file>                    │
│                                              │
│ 情况二：已 commit，未 push                     │
│   → git reset --hard HEAD^                    │
│                                              │
│ 情况三：已 push                                │
│   → git revert <commit>                       │
└──────────────────────────────────────────────┘
```

我的提醒：恢复方案取决于改动处于哪个阶段。先判断「有没有 commit」「有没有 push」，再选对应的命令。慌乱中直接 `reset --hard` 往往会让情况更糟。

---

## 十三、命令速查表

### 13.1 初始化与配置

```text
┌──────────────────────────────────────────────────┐
│ git init                                         │
│ git config --global user.name "your-name"        │
│ git config --global user.email "your-email@e.com"│
│ git config --global color.ui true                │
│ git clone <url>                                  │
└──────────────────────────────────────────────────┘
```

### 13.2 日常操作

```text
┌──────────────────────────────────────────────────┐
│ git status / git add . / git commit -m '...'      │
│ git log --pretty=format:'%h %s' --graph          │
│ git diff / git diff --cached                     │
│ git show HEAD / git show <hash>                  │
│ git rm <file> / git mv <old> <new>               │
└──────────────────────────────────────────────────┘
```

### 13.3 分支与远程

```text
┌──────────────────────────────────────────────────┐
│ git branch / git branch -a / git branch -r       │
│ git checkout -b <name> / git checkout <name>     │
│ git merge <branch> / git rebase                  │
│ git fetch / git pull / git push                  │
│ git remote -v / git remote add <name> <url>      │
└──────────────────────────────────────────────────┘
```

### 13.4 撤销与恢复、标签与子模块

```text
┌──────────────────────────────────────────────────┐
│ git reset --hard HEAD / git revert <hash>        │
│ git reflog / git checkout -- <file>              │
│ git stash / git stash list / git stash pop       │
│ git cherry-pick <hash>                           │
├──────────────────────────────────────────────────┤
│ git tag / git tag -a v2.0 -m '...'               │
│ git push --tags / git push origin :refs/tags/<名>│
│ git submodule add <url> <path>                   │
│ git submodule init / git submodule update        │
└──────────────────────────────────────────────────┘
```

---

## 十四、避坑清单

```text
┌──────────────────────────────────────────────────┐
│              Git 高频踩坑清单                      │
├──────────────────────────────────────────────────┤
│ ✗ 新文件直接 commit -am，结果没提交              │
│ ✓ 新文件必须先 git add                           │
│                                                  │
│ ✗ 加了 .gitignore 但文件还是被追踪               │
│ ✓ git rm -r --cached . 清缓存后重新提交           │
│                                                  │
│ ✗ reset --hard 后改的代码全没了                  │
│ ✓ 用 git reflog 找回 commit id 恢复              │
│                                                  │
│ ✗ 已 push 的提交用 reset 改写历史                │
│ ✓ 用 git revert 新建反向提交                     │
│                                                  │
│ ✗ 公共分支上 rebase 导致别人代码冲突             │
│ ✓ 公共分支用 merge，个人分支才 rebase             │
│                                                  │
│ ✗ tag -d 以为删除了远程标签                      │
│ ✓ 还需 git push origin :refs/tags/<名>           │
│                                                  │
│ ✗ clone 后子模块目录是空的                       │
│ ✓ git submodule init && git submodule update     │
└──────────────────────────────────────────────────┘
```

---

## 十五、总结

Git 的命令看似繁多，但只要掌握了「工作区 → 暂存区 → 本地仓库 → 远程仓库」这条主线，绝大多数命令都能对号入座：

```text
┌──────────────────────────────────────────────┐
│              核心心智模型                      │
├──────────────────────────────────────────────┤
│ 查看状态：status / log / diff / show          │
│ 提交改动：add → commit → push                │
│ 分支管理：branch / checkout / merge / rebase  │
│ 撤销恢复：reset / revert / reflog / stash     │
│ 协作同步：fetch / pull / push                 │
│ 版本标记：tag                                 │
└──────────────────────────────────────────────┘
```

我的最后提醒：命令行熟练度来自肌肉记忆，不必死记硬背。把本文的速查表收藏起来，遇到问题随时查阅，用得多了自然就记住了。真正需要刻意练习的是**判断力**——遇到一个场景，能快速判断该用 reset 还是 revert、该 merge 还是 rebase，这才是从「会用 Git」到「用好 Git」的关键。
