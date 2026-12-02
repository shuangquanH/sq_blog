# iOS 系统通知名称速查与实战

**2022-10-11**

面向读者：需要快速查阅 iOS 系统通知常量、并希望把通知机制真正用在解耦设计里的中高级 iOS 开发者。

---

## 写在前面：为什么需要一份"通知名称速查表"

iOS 的 `NotificationCenter`（通知中心）是一种发布-订阅模式的通信机制。系统在很多状态变化时都会广播通知——音频被电话打断、键盘即将弹出、App 进入后台、设备方向改变、用户截屏……这些通知是系统与 App、模块与模块之间解耦的关键手段。

但通知名称（Notification Name）散落在各个框架里：音频在 AVFoundation，播放在 MediaPlayer，界面在 UIKit，基础对象在 Foundation。开发时想找一个通知名称，往往要翻一堆头文件。更麻烦的是，很多通知名称拼写相近（比如 `UIKeyboardWillShowNotification` 和 `UIKeyboardDidShowNotification`），用错了时机就完全不是一回事。

这篇文章做两件事：

1. **速查表**：按框架/功能分类，把所有常用的系统通知名称、含义、适用框架整理成表格，方便按图索骥。
2. **实战**：讲清楚通知的注册、移除、发送、线程模型，以及键盘跟随、前后台切换、内存警告、截屏监听等高频场景的正确写法和避坑点。

先建立一个核心认知：**通知名称本质上是一个字符串常量**。系统广播时用这个字符串作为"频道"，监听者订阅同一个字符串就能收到消息。理解这一点，很多看似玄学的问题（比如通知收不到、重复响应）都能回到"字符串是否一致、观察者是否注册、线程是否正确"这三个基本点上来。

我的理解： notifications 最大的价值是"解耦"，但也是最容易滥用的工具。用得好，模块之间互不依赖；用不好，满屏都是 `addObserver`，B 模块改了通知名 A 模块悄悄失效，还很难排查。我的原则是：能用 delegate / block / 闭包直接传递的，就别用全局通知；只有真正"一对多"或"跨层级"的事件（比如键盘、生命周期、系统级事件）才用通知。

---

## 一、通知中心工作机制：从发布到订阅

在查具体通知名之前，先把机制搞清楚。NotificationCenter 是一个进程内单例，负责维护"通知名 → 观察者列表"的映射。

```
┌─────────────────────────────────────────────────────────────┐
│              通知中心发布-订阅模型                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐         post                              │
│  │  发布者       │──────────────────┐                       │
│  │ (系统/模块)   │  NotificationName │                       │
│  └──────────────┘                   │                       │
│                                     ▼                       │
│                    ┌────────────────────────────────┐       │
│                    │     NotificationCenter.default │       │
│                    │  ┌──────────────────────────┐  │       │
│                    │  │ nameA → [观察者1, 观察者2]│  │       │
│                    │  │ nameB → [观察者3]         │  │       │
│                    │  └──────────────────────────┘  │       │
│                    └───────┬───────────────┬────────┘       │
│                            │               │                │
│                   selector │               │ block          │
│                            ▼               ▼                │
│                    ┌──────────────┐  ┌──────────────┐       │
│                    │  观察者 1    │  │  观察者 2    │       │
│                    │  (ViewController)             │       │
│                    └──────────────┘  └──────────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

一条通知（NSNotification）包含三个要素：

```
┌─────────────────────────────────────────────────────────────┐
│              NSNotification 三要素                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ name      : 通知名称（字符串常量，最重要的标识）     │    │
│  │ object    : 发布者对象（可筛选只看某个对象发的通知） │    │
│  │ userInfo  : 附加信息字典（键盘高度、中断原因等）     │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
│  例：UIKeyboardWillShowNotification                         │
│      object   = nil                                         │
│      userInfo = {                                           │
│        UIKeyboardFrameBeginUserInfoKey = NSValue(CGRect)    │
│        UIKeyboardAnimationDurationUserInfoKey = NSNumber    │
│      }                                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

`userInfo` 是实战中最容易被忽略但最有价值的部分。比如键盘通知会通过 `userInfo` 告诉你键盘的最终 frame、动画时长和曲线，只有取到这些值才能做出与系统同步的平滑动画。

下面对比一下通知与其他通信方式：

```
┌─────────────────────────────────────────────────────────────┐
│          通知 vs KVO vs Delegate vs Block 对比              │
├──────────┬──────────────┬──────────────┬───────────────────┤
│ 方式     │ 通信方向     │ 耦合度       │ 适用场景          │
├──────────┼──────────────┼──────────────┼───────────────────┤
│ 通知     │ 一对多广播   │ 低（无需持有）│ 系统事件/跨模块   │
│ KVO      │ 一对多观察   │ 中（依赖属性）│ 监听对象属性变化  │
│ Delegate │ 一对一回调   │ 中（需设代理）│ 组件回传结果      │
│ Block    │ 一对一回调   │ 中（需持有块）│ 一次性异步回调    │
└──────────┴──────────────┴──────────────┴───────────────────┘
```

我的理解：通知是"广播"，delegate 是"专线电话"。广播的好处是发布者不需要知道谁在听，坏处是任何监听者都能收到，且没有返回值。所以需要"返回处理结果"的场景（比如询问是否允许某操作）用 delegate，纯"通知某件事发生了"的场景用通知。

---

## 二、通知的基础 API：注册、移除、发送

### 2.1 注册监听

Objective-C 常用 `addObserver:selector:name:object:`：

```objc
// 注册监听：键盘即将显示
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(keyboardWillShow:)
                                             name:UIKeyboardWillShowNotification
                                           object:nil];
```

Swift 更常用 block 形式：

```swift
NotificationCenter.default.addObserver(
    forName: UIKeyboardWillShowNotification,
    object: nil,
    queue: .main
) { note in
    // 处理通知
}
```

```
┌─────────────────────────────────────────────────────────────┐
│              注册监听的三个关键参数                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────┐            │
│  │ observer : 谁接收（self）                   │            │
│  │ selector : 收到后调用哪个方法               │            │
│  │ name     : 订阅哪个通知（字符串常量）       │            │
│  │ object   : 只接收哪个对象发的（nil=所有）   │            │
│  └─────────────────────────────────────────────┘            │
│                                                             │
│  object 参数的作用：                                        │
│  设为 nil   → 接收所有对象发出的该通知                      │
│  设为某对象 → 只接收该对象发出的通知（精准过滤）            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 移除监听

这是最容易被忽视、也最容易导致崩溃的一环。

```objc
// 方式一：移除特定通知的监听
[[NSNotificationCenter defaultCenter] removeObserver:self
                                                name:UIKeyboardWillShowNotification
                                              object:nil];

// 方式二：移除该对象所有的通知监听（常用）
[[NSNotificationCenter defaultCenter] removeObserver:self];

// Swift 中还可以保存 token 精确移除
let observerHandle = NotificationCenter.default.addObserver(...)
NotificationCenter.default.removeObserver(observerHandle)
```

### 2.3 发送通知

```objc
// 发送一个自定义通知
[[NSNotificationCenter defaultCenter] postNotificationName:@"UserDidLogin"
                                                    object:nil
                                                  userInfo:@{@"uid": @"xxx"}];
```

```
┌─────────────────────────────────────────────────────────────┐
│              观察者生命周期与内存安全                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  注册   ┌──────────────────┐                  │
│  │ 控制器   │────────▶│ NotificationCenter│                 │
│  │ 创建     │         │ 持有观察者弱引用  │                  │
│  └──────────┘         └────────┬─────────┘                  │
│                                │                            │
│       ┌────────────────────────┼──────────────────────┐     │
│       │ 未移除监听             │ 已移除监听           │     │
│       ▼                        ▼                      │     │
│ ┌───────────────┐      ┌──────────────────┐          │     │
│ │ 控制器 dealloc│      │ 控制器 dealloc   │          │     │
│ │ 但通知仍发往  │      │ 无残留，安全释放 │          │     │
│ │ 野指针 → 崩溃 │      │                  │          │     │
│ └───────────────┘      └──────────────────┘          │     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的提醒：这是通知机制头号崩溃来源。在 Objective-C 时代，`addObserver` 不会自动移除，控制器销毁后如果通知再发过来，就会向已释放的对象发消息导致崩溃。现代 iOS（9+）对普通观察者做了弱引用优化，但 block 形式的监听依然可能因为闭包捕获 self 造成循环引用。稳妥做法：`deinit`/`dealloc` 里显式 `removeObserver`，block 里用 `[weak self]`。

---

## 三、速查表使用说明：如何按前缀找到框架

系统通知的名称前缀直接反映了它所属的框架，掌握这套映射能大幅提升查阅速度。

```
┌─────────────────────────────────────────────────────────────┐
│              通知名前缀 → 框架映射速查                      │
├──────────────┬──────────────────────┬───────────────────────┤
│ 前缀         │ 所属框架             │ 典型功能              │
├──────────────┼──────────────────────┼───────────────────────┤
│ AVAudioSession│ AVFoundation        │ 音频会话/中断/路由    │
│ AVPlayerItem │ AVFoundation         │ 视频播放状态          │
│ AVCapture    │ AVFoundation         │ 拍照录像/摄像头       │
│ MP           │ MediaPlayer          │ 媒体库/播放器         │
│ UIApplication│ UIKit                │ App 生命周期/状态栏   │
│ UIKeyboard   │ UIKit                │ 键盘显示隐藏          │
│ UIWindow     │ UIKit                │ 窗口层级              │
│ UITextField  │ UIKit                │ 输入框编辑            │
│ UITextView   │ UIKit                │ 多行文本编辑          │
│ UITableView  │ UIKit                │ 表格选中              │
│ UIDevice     │ UIKit                │ 设备方向/电池/距离    │
│ NS...        │ Foundation           │ 日期/线程/时钟/默认值 │
│ UILocal/     │ UIKit                │ 本地通知/粘贴板       │
│ UIPasteboard │ UIKit                │                       │
└──────────────┴──────────────────────┴───────────────────────┘
```

我的理解：记忆前缀比死记完整通知名高效得多。看到 `AVAudioSessionInterruptionNotification`，立刻知道"音频会话被中断"（AVAudioSession=音频会话，Interruption=中断，Notification=通知）。这种拆解能力在面试和查文档时非常实用。

---

## 四、音频类通知（AVFoundation / AVAudioSession）

### 4.1 速查表

```
┌─────────────────────────────────────────────────────────────┐
│              音频会话通知速查表                             │
├─────────────────────────────────────┬───────────────────────┤
│ 通知名称                            │ 含义                  │
├─────────────────────────────────────┼───────────────────────┤
│ AVAudioSessionInterruptionNotification │ 音频中断出现      │
│ AVAudioSessionRouteChangeNotification  │ 音频线路发生改变  │
│ AVAudioSessionMediaServicesWereLostNotification │ 媒体服务终止 │
│ AVAudioSessionMediaServicesWereResetNotification│ 媒体服务重新启动 │
└─────────────────────────────────────┴───────────────────────┘
```

对应声明：

```objc
AVF_EXPORT NSString *const AVAudioSessionInterruptionNotification;
AVF_EXPORT NSString *const AVAudioSessionRouteChangeNotification;
AVF_EXPORT NSString *const AVAudioSessionMediaServicesWereLostNotification;
AVF_EXPORT NSString *const AVAudioSessionMediaServicesWereResetNotification;
```

`AVF_EXPORT` 表示这是 AVFoundation 框架导出的符号；`NSString *const` 说明它是一个不可变的字符串常量——这正是通知名称的标准形式。

### 4.2 音频中断处理流程

音频中断（Interruption）是语音/音乐类 App 必须处理的场景：来电话、Siri 启动、其他 App 抢占音频焦点都会触发中断。

```
┌─────────────────────────────────────────────────────────────┐
│              音频中断处理时序                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐                                               │
│  │ App 播放 │                                               │
│  └────┬─────┘                                               │
│       │ 来电话/Siri                                          │
│       ▼                                                     │
│  ┌──────────────────────────────────┐                       │
│  │ 收到 InterruptionNotification    │                       │
│  │ userInfo 中读取 InterruptionType │                       │
│  └────┬─────────────────────────────┘                       │
│       ├── Begin → 暂停播放，保存进度                        │
│       ▼                                                     │
│  ┌──────────────────────────────────┐                       │
│  │ 中断结束，再次收到通知           │                       │
│  │ Type = End，读取 Options 判断    │                       │
│  │ ShouldResume                     │                       │
│  └────┬─────────────────────────────┘                       │
│       ▼                                                     │
│  ┌──────────────────────────────────┐                       │
│  │ 恢复播放（若系统建议 resume）    │                       │
│  └──────────────────────────────────┘                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

处理示例：

```objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(handleInterruption:)
                                             name:AVAudioSessionInterruptionNotification
                                           object:[AVAudioSession sharedInstance]];

- (void)handleInterruption:(NSNotification *)note {
    NSDictionary *info = note.userInfo;
    AVAudioSessionInterruptionType type =
        [info[AVAudioSessionInterruptionTypeKey] unsignedIntegerValue];
    if (type == AVAudioSessionInterruptionTypeBegan) {
        // 中断开始：暂停播放
        [self.player pause];
    } else if (type == AVAudioSessionInterruptionTypeEnded) {
        // 中断结束：根据 Options 决定是否恢复
        AVAudioSessionInterruptionOptions options =
            [info[AVAudioSessionInterruptionOptionKey] unsignedIntegerValue];
        if (options & AVAudioSessionInterruptionOptionShouldResume) {
            [self.player play];
        }
    }
}
```

### 4.3 音频路由变化

`AVAudioSessionRouteChangeNotification` 在音频输出线路变化时触发（插拔耳机、连接蓝牙音箱）。

我的理解：`AVAudioSessionMediaServicesWereLost/Reset` 这两个通知比较少见，通常只在系统媒体服务被杀掉或重启时触发（比如系统资源紧张）。收到 `WereLost` 时要做好音频会话可能失效的准备，`WereReset` 后需要重新配置音频会话。这类通知属于"兜底防御"，普通 App 可以监听也可以不监听，但专业音频 App 必须处理。

---

## 五、视频播放类通知（AVPlayerItem）

### 5.1 速查表

```
┌─────────────────────────────────────────────────────────────┐
│              AVPlayerItem 播放通知速查表                    │
├──────────────────────────────────────┬──────────────────────┤
│ 通知名称                             │ 含义                 │
├──────────────────────────────────────┼──────────────────────┤
│ AVPlayerItemTimeJumpedNotification   │ 播放时间跳跃         │
│ AVPlayerItemDidPlayToEndTimeNotification │ 播放结束         │
│ AVPlayerItemFailedToPlayToEndTimeNotification │ 未能播放到最后 │
│ AVPlayerItemPlaybackStalledNotification │ 播放抛锚（卡顿） │
│ AVPlayerItemNewAccessLogEntryNotification │ 添加新的访问日志条目 │
│ AVPlayerItemNewErrorLogEntryNotification │ 添加新的错误日志条目 │
└──────────────────────────────────────┴──────────────────────┘
```

对应声明：

```objc
AVF_EXPORT NSString *const AVPlayerItemTimeJumpedNotification;
AVF_EXPORT NSString *const AVPlayerItemDidPlayToEndTimeNotification;
AVF_EXPORT NSString *const AVPlayerItemFailedToPlayToEndTimeNotification;
AVF_EXPORT NSString *const AVPlayerItemPlaybackStalledNotification;
AVF_EXPORT NSString *const AVPlayerItemNewAccessLogEntryNotification;
AVF_EXPORT NSString *const AVPlayerItemNewErrorLogEntryNotification;
```

### 5.2 播放生命周期状态机

实战示例：监听播放结束，自动播放下一个视频。

```objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(playerItemDidReachEnd:)
                                             name:AVPlayerItemDidPlayToEndTimeNotification
                                           object:self.player.currentItem];

- (void)playerItemDidReachEnd:(NSNotification *)note {
    // 播放结束，从头播放或切换下一个
    [self.player seekToTime:kCMTimeZero];
    [self.player play];
}
```

我的提醒：`AVPlayerItemDidPlayToEndTimeNotification` 的 `object` 是具体的 `AVPlayerItem`。如果你同时有多个播放器，注册时把 `object` 设为对应 item 就能精准区分，避免所有播放器都响应同一个结束事件。这是 `object` 参数最经典的使用场景。

---

## 六、媒体库与播放器类通知（MediaPlayer）

### 6.1 AVPlayerItem 之外的 MP 系列

MediaPlayer 框架提供了一组媒体库与播放器通知，前缀为 `MP`。

### 6.2 MPMoviePlayer 完整通知速查表

```
┌───────────────────────────────────────────────────────────────┐
│              MPMoviePlayer 通知速查表                         │
├────────────────────────────────────────┬──────────────────────┤
│ 通知名称                               │ 含义                 │
├────────────────────────────────────────┼──────────────────────┤
│ MPMediaLibraryDidChangeNotification    │ 媒体库发生改变       │
│ MPMediaPlaybackIsPreparedToPlayDidChangeNotification │ 后台准备播放改变 │
│ MPMoviePlayerScalingModeDidChangeNotification │ 缩放填充模式改变 │
│ MPMoviePlayerPlaybackDidFinishNotification │ 播放完成或用户退出 │
│ MPMoviePlayerPlaybackStateDidChangeNotification │ 播放状态改变 │
│ MPMoviePlayerLoadStateDidChangeNotification │ 网络加载状态改变 │
│ MPMoviePlayerNowPlayingMovieDidChangeNotification │ 当前播放内容改变 │
│ MPMoviePlayerWillEnterFullscreenNotification │ 将进入全屏       │
│ MPMoviePlayerDidEnterFullscreenNotification │ 进入全屏后       │
│ MPMoviePlayerWillExitFullscreenNotification │ 将退出全屏       │
│ MPMoviePlayerDidExitFullscreenNotification │ 退出全屏后       │
│ MPMoviePlayerIsAirPlayVideoActiveDidChangeNotification │ AirPlay 状态改变 │
│ MPMoviePlayerReadyForDisplayDidChangeNotification │ 视频显示状态改变 │
│ MPMovieMediaTypesAvailableNotification │ 确定媒体可用类型后   │
│ MPMovieSourceTypeAvailableNotification │ 确定媒体来源后       │
│ MPMovieDurationAvailableNotification  │ 确定媒体播放时长后   │
│ MPMovieNaturalSizeAvailableNotification │ 确定媒体实际尺寸后  │
│ MPMoviePlayerThumbnailImageRequestDidFinishNotification │ 缩略图请求完成 │
│ MPMoviePlayerTimedMetadataUpdatedNotification │ 同步元数据更新   │
│ MPMoviePlayerContentPreloadDidFinishNotification │ 内容预加载完成   │
└────────────────────────────────────────┴──────────────────────┘
```

对应声明：

```objc
MP_EXTERN NSString *const MPMediaLibraryDidChangeNotification;
MP_EXTERN NSString *const MPMediaPlaybackIsPreparedToPlayDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerScalingModeDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerPlaybackDidFinishNotification;
MP_EXTERN NSString *const MPMoviePlayerPlaybackStateDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerLoadStateDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerNowPlayingMovieDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerWillEnterFullscreenNotification;
MP_EXTERN NSString *const MPMoviePlayerDidEnterFullscreenNotification;
MP_EXTERN NSString *const MPMoviePlayerWillExitFullscreenNotification;
MP_EXTERN NSString *const MPMoviePlayerDidExitFullscreenNotification;
MP_EXTERN NSString *const MPMoviePlayerIsAirPlayVideoActiveDidChangeNotification;
MP_EXTERN NSString *const MPMoviePlayerReadyForDisplayDidChangeNotification;
MP_EXTERN NSString *const MPMovieMediaTypesAvailableNotification;
MP_EXTERN NSString *const MPMovieSourceTypeAvailableNotification;
MP_EXTERN NSString *const MPMovieDurationAvailableNotification;
MP_EXTERN NSString *const MPMovieNaturalSizeAvailableNotification;
MP_EXTERN NSString *const MPMoviePlayerThumbnailImageRequestDidFinishNotification;
MP_EXTERN NSString *const MPMoviePlayerTimedMetadataUpdatedNotification;
MP_EXTERN NSString *const MPMoviePlayerContentPreloadDidFinishNotification;
```

`MP_EXTERN` 表示这是 MediaPlayer 框架导出的符号。

### 6.3 音乐播放器控制器通知

```
┌─────────────────────────────────────────────────────────────┐
│              MPMusicPlayerController 通知速查表             │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ MPMusicPlayerControllerPlaybackStateDidChangeNotification │ 播放状态改变 │
│ MPMusicPlayerControllerNowPlayingItemDidChangeNotification │ 播放内容改变 │
│ MPMusicPlayerControllerVolumeDidChangeNotification │ 音量改变 │
└────────────────────────────────────────┴────────────────────┘
```

```objc
MP_EXTERN NSString *const MPMusicPlayerControllerPlaybackStateDidChangeNotification;
MP_EXTERN NSString *const MPMusicPlayerControllerNowPlayingItemDidChangeNotification;
MP_EXTERN NSString *const MPMusicPlayerControllerVolumeDidChangeNotification;
```

```
┌─────────────────────────────────────────────────────────────┐
│              MPMusicPlayerController 状态联动               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────────┐                                 │
│  │ 用户切歌/调音量/暂停   │                                 │
│  └───────────┬────────────┘                                 │
│              ▼                                              │
│  ┌────────────────────────┬────────────────────────┐        │
│  │ NowPlayingItemDidChange│ PlaybackStateDidChange │        │
│  │ → 更新歌曲信息 UI      │ → 更新播放/暂停按钮    │        │
│  └────────────────────────┴────────────────────────┘        │
│                                                             │
│  VolumeDidChange → 同步音量滑块                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的提醒：笔记中整理的 `MPMoviePlayer*` 系列通知在 iOS 9 之后已经废弃（deprecated），苹果推荐用 `AVPlayerViewController` / `AVPlayer` 替代。但维护老项目时仍会遇到，所以这里完整保留。新项目请不要再基于 MPMoviePlayer 开发——它不仅废弃，而且对现代视频格式（如 HLS 的某些特性）支持有限。

---

## 七、拍照录像类通知（AVCapture）

### 7.1 速查表

```
┌─────────────────────────────────────────────────────────────┐
│              AVCapture 通知速查表                           │
├──────────────────────────────────────────────┬──────────────┤
│ 通知名称                                     │ 含义         │
├──────────────────────────────────────────────┼──────────────┤
│ AVCaptureDeviceWasConnectedNotification      │ 输入设备已连接 │
│ AVCaptureDeviceWasDisconnectedNotification   │ 输入设备失去连接 │
│ AVCaptureDeviceSubjectAreaDidChangeNotification │ 捕获区域改变 │
│ AVCaptureInputPortFormatDescriptionDidChangeNotification │ 端口描述改变 │
│ AVCaptureSessionRuntimeErrorNotification     │ 会话运行错误 │
│ AVCaptureSessionDidStartRunningNotification  │ 会话开始运行 │
│ AVCaptureSessionDidStopRunningNotification   │ 会话停止运行 │
│ AVCaptureSessionWasInterruptedNotification   │ 会话中断     │
│ AVCaptureSessionInterruptionEndedNotification │ 会话中断停止 │
└──────────────────────────────────────────────┴──────────────┘
```

对应声明：

```objc
AVF_EXPORT NSString *const AVCaptureDeviceWasConnectedNotification;
AVF_EXPORT NSString *const AVCaptureDeviceWasDisconnectedNotification;
AVF_EXPORT NSString *const AVCaptureDeviceSubjectAreaDidChangeNotification;
AVF_EXPORT NSString *const AVCaptureInputPortFormatDescriptionDidChangeNotification;
AVF_EXPORT NSString *const AVCaptureSessionRuntimeErrorNotification;
AVF_EXPORT NSString *const AVCaptureSessionDidStartRunningNotification;
AVF_EXPORT NSString *const AVCaptureSessionDidStopRunningNotification;
AVF_EXPORT NSString *const AVCaptureSessionWasInterruptedNotification;
AVF_EXPORT NSString *const AVCaptureSessionInterruptionEndedNotification;
```

### 7.2 拍摄会话状态机

```
┌─────────────────────────────────────────────────────────────┐
│              AVCaptureSession 状态流转                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  startRunning                                 │
│  │ 未运行   │──────────────▶┌──────────────────┐            │
│  └──────────┘               │ DidStartRunning  │            │
│                             └────────┬─────────┘            │
│                                      │                      │
│              ┌───────────────────────┼───────────────┐      │
│              ▼                       ▼               ▼      │
│   ┌──────────────────┐ ┌────────────────┐ ┌──────────────┐  │
│   │ WasInterrupted   │ │ RuntimeError   │ │ 正常预览/拍摄│  │
│   │ (来电话/切后台)  │ │ (硬件故障)     │ │              │  │
│   └────────┬─────────┘ └────────────────┘ └──────┬───────┘  │
│            ▼                                     │          │
│   ┌──────────────────┐                           │          │
│   │ InterruptionEnded│───────────────────────────┘          │
│   │ 恢复会话         │                                      │
│   └──────────────────┘                                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

实战示例：监听摄像头被占用或断开。

```objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(cameraInterrupted:)
                                             name:AVCaptureSessionWasInterruptedNotification
                                           object:self.captureSession];

- (void)cameraInterrupted:(NSNotification *)note {
    // 例如：来电话时相机被系统抢占，提示用户或暂停预览
    NSLog(@"相机会话被中断，reason=%@",
          note.userInfo[AVCaptureSessionInterruptionReasonKey]);
}
```

我的理解：相机相关通知里，`WasInterrupted/InterruptionEnded` 是最实用的——它告诉你"相机被系统临时抢走了"。与之相对，`RuntimeError` 才是真正的故障。写好这两类处理，能避免大量"打开相机黑屏"的投诉。

---

## 八、常用视图类通知（UIKit 基础控件）

### 8.1 UITextField / UITextView / UITableView

```
┌─────────────────────────────────────────────────────────────┐
│              文本输入与表格通知速查表                       │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ UITextFieldTextDidBeginEditingNotification │ TextField 开始编辑 │
│ UITextFieldTextDidChangeNotification    │ TextField 文本改变 │
│ UITextFieldTextDidEndEditingNotification │ TextField 结束编辑 │
│ UITextViewTextDidBeginEditingNotification │ TextView 开始编辑 │
│ UITextViewTextDidChangeNotification     │ TextView 文本改变  │
│ UITextViewTextDidEndEditingNotification │ TextView 结束编辑  │
│ UITableViewSelectionDidChangeNotification │ 表格选中行改变   │
└────────────────────────────────────────┴────────────────────┘
```

对应声明：

```objc
UIKIT_EXTERN NSString *const UITextFieldTextDidBeginEditingNotification;
UIKIT_EXTERN NSString *const UITextFieldTextDidChangeNotification;
UIKIT_EXTERN NSString *const UITextFieldTextDidEndEditingNotification;
UIKIT_EXTERN NSString * const UITextViewTextDidBeginEditingNotification;
UIKIT_EXTERN NSString * const UITextViewTextDidChangeNotification;
UIKIT_EXTERN NSString * const UITextViewTextDidEndEditingNotification;
UIKIT_EXTERN NSString *const UITableViewSelectionDidChangeNotification;
```

我的提醒：这里有一个常见的细节坑——`DidBeginEditing`、`DidChange`、`DidEndEditing` 三个通知的触发时机容易记混。记忆技巧：Begin = 开始编辑（刚聚焦），Change = 内容变化（每次输入），End = 结束编辑（失去焦点）。有些资料把 Change 和 End 的中文注释写反了，实际使用时以英文通知名和苹果官方文档为准。

### 8.2 UIWindow 通知

```
┌─────────────────────────────────────────────────────────────┐
│              UIWindow 通知速查表                            │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ UIWindowDidBecomeVisibleNotification   │ window 激活并展示  │
│ UIWindowDidBecomeHiddenNotification    │ window 隐藏        │
│ UIWindowDidBecomeKeyNotification       │ window 成为 keyWindow │
│ UIWindowDidResignKeyNotification       │ window 失去 key 状态 │
└────────────────────────────────────────┴────────────────────┘
```

```objc
UIKIT_EXTERN NSString *const UIWindowDidBecomeVisibleNotification;
UIKIT_EXTERN NSString *const UIWindowDidBecomeHiddenNotification;
UIKIT_EXTERN NSString *const UIWindowDidBecomeKeyNotification;
UIKIT_EXTERN NSString *const UIWindowDidResignKeyNotification;
```

我的理解：`UIWindowDidBecomeKeyNotification` 在自定义弹窗、登录浮层、第三方 SDK 弹窗场景中很有用。当你弹出一个自定义 Window 导致键盘焦点切换时，可以用这个通知来同步 UI 状态。不过 iOS 13 之后多场景（Scene）架构下 keyWindow 的获取方式变了，这类通知的使用频率在下降。

---

## 九、键盘通知与"键盘跟随输入"实战

### 9.1 键盘通知速查表

```
┌─────────────────────────────────────────────────────────────┐
│              键盘通知速查表                                 │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ UIKeyboardWillShowNotification         │ 键盘将弹出         │
│ UIKeyboardDidShowNotification          │ 键盘弹出           │
│ UIKeyboardWillHideNotification         │ 键盘将要隐藏       │
│ UIKeyboardDidHideNotification          │ 键盘隐藏           │
│ UIKeyboardWillChangeFrameNotification  │ 键盘 frame 将改变  │
│ UIKeyboardDidChangeFrameNotification   │ 键盘 frame 改变后  │
└────────────────────────────────────────┴────────────────────┘
```

```objc
UIKIT_EXTERN NSString *const UIKeyboardWillShowNotification;
UIKIT_EXTERN NSString *const UIKeyboardDidShowNotification;
UIKIT_EXTERN NSString *const UIKeyboardWillHideNotification;
UIKIT_EXTERN NSString *const UIKeyboardDidHideNotification;
UIKIT_EXTERN NSString *const UIKeyboardWillChangeFrameNotification;
UIKIT_EXTERN NSString *const UIKeyboardDidChangeFrameNotification;
```

### 9.2 键盘通知时序

```
┌─────────────────────────────────────────────────────────────┐
│              键盘弹出/收起通知时序                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  用户点击输入框                                             │
│       │                                                     │
│       ▼                                                     │
│  ┌──────────────────────────────┐                           │
│  │ WillShow（动画开始前）       │ ← 在这里取键盘高度和动画  │
│  │ userInfo 含 frame/duration  │   同步做自定义动画        │
│  └──────────┬───────────────────┘                           │
│             │ 系统执行动画                                  │
│             ▼                                               │
│  ┌──────────────────────────────┐                           │
│  │ DidShow（动画结束后）        │ ← 在这里做最终布局确认    │
│  └──────────┬───────────────────┘                           │
│             │                                              │
│       [用户点击空白处]                                      │
│             ▼                                              │
│  ┌──────────────────────────────┐                           │
│  │ WillHide → DidHide           │                           │
│  └──────────────────────────────┘                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 9.3 实战：让输入框随键盘移动

目标：键盘弹出时，把输入区域上移到键盘上方，避免被遮挡。

```
┌─────────────────────────────────────────────────────────────┐
│              键盘跟随输入布局方案                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                           │
│  │ 监听 WillShow│                                           │
│  └──────┬───────┘                                           │
│         ▼                                                   │
│  ┌──────────────────────────────┐                           │
│  │ 从 userInfo 取：             │                           │
│  │  • 键盘最终 frame (CGRect)  │                           │
│  │  • 动画时长 (duration)      │                           │
│  │  • 动画曲线 (curve)         │                           │
│  └──────┬───────────────────────┘                           │
│         ▼                                                   │
│  ┌──────────────────────────────┐                           │
│  │ 计算输入框底部与键盘顶部的  │                           │
│  │ 重叠高度，设置 container    │                           │
│  │ 的 transform 或 bottom 约束 │                           │
│  └──────┬───────────────────────┘                           │
│         ▼                                                   │
│  ┌──────────────────────────────┐                           │
│  │ 用相同 duration/curve 做动画│ → 与键盘同步平滑          │
│  └──────────────────────────────┘                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

实现代码（Objective-C）：

```objc
- (void)keyboardWillShow:(NSNotification *)note {
    NSDictionary *info = note.userInfo;
    CGRect keyboardEndFrame =
        [info[UIKeyboardFrameEndUserInfoKey] CGRectValue];
    NSTimeInterval duration =
        [info[UIKeyboardAnimationDurationUserInfoKey] doubleValue];
    UIViewAnimationCurve curve =
        [info[UIKeyboardAnimationCurveUserInfoKey] integerValue];

    // 计算需要上移的距离
    CGFloat overlap = CGRectGetMaxY(self.inputBar.frame) - CGRectGetMinY(keyboardEndFrame);
    CGFloat offset = MAX(0, overlap);

    [UIView beginAnimations:nil context:nil];
    [UIView setAnimationDuration:duration];
    [UIView setAnimationCurve:curve];
    self.inputBar.transform = CGAffineTransformMakeTranslation(0, -offset);
    [UIView commitAnimations];
}

- (void)keyboardWillHide:(NSNotification *)note {
    [UIView animateWithDuration:0.25 animations:^{
        self.inputBar.transform = CGAffineTransformIdentity;
    }];
}
```

我的提醒：现代开发中，如果只是为了"输入框不被键盘遮挡"，其实有更简单的方案——用 `UIScrollView` 的 contentInset 或第三方库（如 TPKeyboardAvoiding）能自动处理。但理解键盘通知的底层原理仍然必要，因为自定义输入工具栏、表情面板切换等复杂场景必须自己处理通知。

---

## 十、日期、时间与线程类通知（Foundation）

### 10.1 日期时间通知

```
┌─────────────────────────────────────────────────────────────┐
│              日期时间通知速查表                             │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ NSCalendarDayChangedNotification       │ 日期发生改变       │
│ NSSystemClockDidChangeNotification     │ 系统时钟发生改变   │
│ NSSystemTimeZoneDidChangeNotification  │ 系统时区发生改变   │
└────────────────────────────────────────┴────────────────────┘
```

```objc
FOUNDATION_EXPORT NSString * const NSCalendarDayChangedNotification;
FOUNDATION_EXPORT NSString * const NSSystemClockDidChangeNotification;
FOUNDATION_EXPORT NSString * const NSSystemTimeZoneDidChangeNotification;
```

`FOUNDATION_EXPORT` 表示这是 Foundation 框架导出的符号。

我的理解：`NSCalendarDayChangedNotification` 是做"每日签到""今日步数"这类功能的关键。App 在前台时如果不监听这个通知，跨过午夜后"今日"数据不会自动刷新，用户会以为功能坏了。

### 10.2 线程通知

```
┌─────────────────────────────────────────────────────────────┐
│              线程通知速查表                                 │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ NSWillBecomeMultiThreadedNotification  │ 将变成多线程       │
│ NSDidBecomeSingleThreadedNotification  │ 变成单线程         │
│ NSThreadWillExitNotification           │ 线程退出           │
└────────────────────────────────────────┴────────────────────┘
```

```objc
FOUNDATION_EXPORT NSString * const NSWillBecomeMultiThreadedNotification;
FOUNDATION_EXPORT NSString * const NSDidBecomeSingleThreadedNotification;
FOUNDATION_EXPORT NSString * const NSThreadWillExitNotification;
```

我的理解：这三个线程通知在现代 iOS 开发中用得很少——GCD 和 OperationQueue 已经把线程管理封装得很好，开发者几乎不需要关心单/多线程切换。它们更多出现在底层框架或历史代码中。了解即可，不必深究。

---

## 十一、App 生命周期通知（UIApplication）

### 11.1 完整速查表

```
┌───────────────────────────────────────────────────────────────┐
│              UIApplication 生命周期通知速查表                 │
├──────────────────────────────────────────┬────────────────────┤
│ 通知名称                                 │ 含义               │
├──────────────────────────────────────────┼────────────────────┤
│ UIApplicationDidFinishLaunchingNotification │ 程序加载完成   │
│ UIApplicationDidBecomeActiveNotification │ 变成激活状态       │
│ UIApplicationWillResignActiveNotification │ 将失去激活状态     │
│ UIApplicationDidEnterBackgroundNotification │ 进入后台         │
│ UIApplicationWillEnterForegroundNotification │ 将进入前台     │
│ UIApplicationWillTerminateNotification   │ 程序将终止         │
│ UIApplicationDidReceiveMemoryWarningNotification │ 收到内存警告 │
│ UIApplicationSignificantTimeChangeNotification │ 新的一天/时区变化 │
│ UIApplicationWillChangeStatusBarOrientationNotification │ 状态栏方向将变 │
│ UIApplicationDidChangeStatusBarOrientationNotification │ 状态栏方向已变 │
│ UIApplicationWillChangeStatusBarFrameNotification │ 状态栏frame将变 │
│ UIApplicationDidChangeStatusBarFrameNotification │ 状态栏frame已变 │
│ UIApplicationBackgroundRefreshStatusDidChangeNotification │ 后台刷新状态改变 │
│ UIApplicationUserDidTakeScreenshotNotification │ 用户截屏时触发 │
└──────────────────────────────────────────┴────────────────────┘
```

对应声明：

```objc
UIKIT_EXTERN NSString *const UIApplicationDidEnterBackgroundNotification;
UIKIT_EXTERN NSString *const UIApplicationWillEnterForegroundNotification;
UIKIT_EXTERN NSString *const UIApplicationDidFinishLaunchingNotification;
UIKIT_EXTERN NSString *const UIApplicationDidBecomeActiveNotification;
UIKIT_EXTERN NSString *const UIApplicationWillResignActiveNotification;
UIKIT_EXTERN NSString *const UIApplicationDidReceiveMemoryWarningNotification;
UIKIT_EXTERN NSString *const UIApplicationWillTerminateNotification;
UIKIT_EXTERN NSString *const UIApplicationSignificantTimeChangeNotification;
UIKIT_EXTERN NSString *const UIApplicationWillChangeStatusBarOrientationNotification;
UIKIT_EXTERN NSString *const UIApplicationDidChangeStatusBarOrientationNotification;
UIKIT_EXTERN NSString *const UIApplicationWillChangeStatusBarFrameNotification;
UIKIT_EXTERN NSString *const UIApplicationDidChangeStatusBarFrameNotification;
UIKIT_EXTERN NSString *const UIApplicationBackgroundRefreshStatusDidChangeNotification;
UIKIT_EXTERN NSString *const UIApplicationUserDidTakeScreenshotNotification;
```

### 11.2 App 生命周期状态图

```
┌─────────────────────────────────────────────────────────────┐
│              App 生命周期状态与通知映射                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  DidFinishLaunching                       │
│  │ Not Running  │──────────────────┐                        │
│  └──────────────┘                  │                        │
│                                    ▼                        │
│  ┌──────────────────────────────────────────┐               │
│  │ Inactive ←→ Active (DidBecomeActive /    │               │
│  │           WillResignActive)              │               │
│  └───────────────────┬──────────────────────┘               │
│                      │ DidEnterBackground                   │
│                      ▼                                      │
│  ┌──────────────────────────────────────────┐               │
│  │ Background ←── WillEnterForeground ──▶  │               │
│  └───────────────────┬──────────────────────┘               │
│                      │ WillTerminate                        │
│                      ▼                                      │
│  ┌──────────────┐                                           │
│  │ Suspended    │                                           │
│  └──────────────┘                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 11.3 实战：前后台切换的正确处理

```
┌─────────────────────────────────────────────────────────────┐
│              前后台切换处理时序                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  按 Home 键                                                 │
│      │                                                      │
│      ▼                                                      │
│  ┌──────────────────────────────────────┐                   │
│  │ WillResignActive → DidEnterBackground│                   │
│  │ • 暂停动画/视频                      │                   │
│  │ • 保存数据                           │                   │
│  │ • 申请后台任务时间                   │                   │
│  └──────────────┬───────────────────────┘                   │
│                 │ 返回 App                                  │
│                 ▼                                          │
│  ┌──────────────────────────────────────┐                   │
│  │ WillEnterForeground → DidBecomeActive│                   │
│  │ • 恢复动画/视频                      │                   │
│  │ • 刷新数据                           │                   │
│  └──────────────────────────────────────┘                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

注册监听：

```objc
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(appDidEnterBackground:)
                                             name:UIApplicationDidEnterBackgroundNotification
                                           object:nil];
[[NSNotificationCenter defaultCenter] addObserver:self
                                         selector:@selector(appWillEnterForeground:)
                                             name:UIApplicationWillEnterForegroundNotification
                                           object:nil];
```

我的理解：App 生命周期既可以通过 `AppDelegate` 的回调方法处理，也可以通过通知处理。通知的好处是任何对象都能监听，不必把逻辑都堆在 AppDelegate 里。实践中我常用通知来让各个模块自行响应前后台切换（比如播放器模块自己暂停，定位模块自己停止），这样比在 AppDelegate 里逐个调用清爽很多。

---

## 十二、硬件设备类通知（UIDevice）

### 12.1 速查表

```
┌─────────────────────────────────────────────────────────────┐
│              UIDevice 硬件通知速查表                        │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ UIDeviceOrientationDidChangeNotification │ 设备方向改变     │
│ UIDeviceBatteryStateDidChangeNotification │ 电池状态改变     │
│ UIDeviceBatteryLevelDidChangeNotification │ 电池电量改变     │
│ UIDeviceProximityStateDidChangeNotification │ 距离感应器状态改变 │
└────────────────────────────────────────┴────────────────────┘
```

```objc
UIKIT_EXTERN NSString *const UIDeviceOrientationDidChangeNotification;
UIKIT_EXTERN NSString *const UIDeviceBatteryStateDidChangeNotification;
UIKIT_EXTERN NSString *const UIDeviceBatteryLevelDidChangeNotification;
UIKIT_EXTERN NSString *const UIDeviceProximityStateDidChangeNotification;
```

### 12.2 硬件传感器通知场景

```
┌─────────────────────────────────────────────────────────────┐
│              UIDevice 传感器通知场景                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────┐                                     │
│  │ 方向传感器         │ → 横竖屏切换 UI                     │
│  │ Orientation        │                                     │
│  ├────────────────────┤                                     │
│  │ 电池状态/电量      │ → 低电量模式提示、省电策略         │
│  │ Battery            │                                     │
│  ├────────────────────┤                                     │
│  │ 距离感应器         │ → 通话时熄屏、防误触               │
│  │ Proximity          │                                     │
│  └────────────────────┘                                     │
│                                                             │
│  注意：电池通知需先调用                                     │
│  [[UIDevice currentDevice] setBatteryMonitoringEnabled:YES] │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的提醒：电池通知有个容易踩的坑——默认是不开启电池监测的，必须先调用 `setBatteryMonitoringEnabled:YES` 才会收到 `UIDeviceBatteryLevelDidChangeNotification`。另外系统只在电量变化超过 5% 时才发通知，不要指望它做精确的电量显示。

---

## 十三、其它通知（粘贴板 / NSUserDefaults / NSBundle）

### 13.1 速查表

```
┌─────────────────────────────────────────────────────────────┐
│              其它常用通知速查表                             │
├────────────────────────────────────────┬────────────────────┤
│ 通知名称                               │ 含义               │
├────────────────────────────────────────┼────────────────────┤
│ UILocalNotificationDefaultSoundName    │ 本地通知默认声音   │
│ UIPasteboardChangedNotification        │ 粘贴板发生改变     │
│ UIPasteboardRemovedNotification        │ 粘贴板内容移除     │
│ NSUserDefaultsDidChangeNotification    │ NSUserDefaults 改变 │
│ NSBundleDidLoadNotification            │ bundle 加载完成    │
└────────────────────────────────────────┴────────────────────┘
```

```objc
UIKIT_EXTERN NSString *const UILocalNotificationDefaultSoundName;
UIKIT_EXTERN NSString *const UIPasteboardChangedNotification;
UIKIT_EXTERN NSString *const UIPasteboardRemovedNotification;
FOUNDATION_EXPORT NSString * const NSUserDefaultsDidChangeNotification;
FOUNDATION_EXPORT NSString * const NSBundleDidLoadNotification;
```

注意：`UILocalNotificationDefaultSoundName` 严格来说是一个声音名称常量，而不是通知名称，但因为常与本地通知一起使用，这里按原清单保留。

### 13.2 粘贴板与 NSUserDefaults 通知

```
┌─────────────────────────────────────────────────────────────┐
│              粘贴板变化通知流程                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                           │
│  │ 用户在别处复制│                                          │
│  └──────┬───────┘                                           │
│         ▼                                                   │
│  ┌──────────────────────────────┐                           │
│  │ PasteboardChangedNotification│                           │
│  │ → App 检测到新内容           │                           │
│  └──────┬───────────────────────┘                           │
│         ▼                                                   │
│  ┌──────────────────────────────────────┐                   │
│  │ 使用场景：读取剪贴板链接自动填充、   │                   │
│  │ "猜你想粘贴"提示                     │                   │
│  └──────────────────────────────────────┘                   │
│                                                             │
│  NSUserDefaultsDidChangeNotification：                      │
│  设置项变化（含其他进程/扩展修改）时触发                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的理解：`UIPasteboardChangedNotification` 在实现"复制验证码后自动粘贴"这类功能时很有用。但要注意 App 进入后台时系统可能不允许读取剪贴板（iOS 16+ 会弹窗询问），而且频繁读剪贴板会触发系统提示，别滥用。

---

## 十四、通知的线程模型与派发

### 14.1 通知在哪个线程执行

这是导致 UI 更新异常的高频原因。规则很简单：**`postNotification` 在哪个线程调用，observers 的回调就在哪个线程执行**（同步派发）。

```
┌─────────────────────────────────────────────────────────────┐
│              通知派发线程模型                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────┐                                       │
│  │ 后台线程 post    │                                       │
│  └────────┬─────────┘                                       │
│           ▼                                                 │
│  ┌──────────────────────────────┐                           │
│  │ 观察者回调也在后台线程       │                           │
│  │ → 此时直接更新 UI 会出错     │                           │
│  └────────┬─────────────────────┘                           │
│           ▼                                                 │
│  ┌──────────────────────────────┐                           │
│  │ 正确做法：切回主线程         │                           │
│  │ dispatch_async(dispatch_get_main_queue(), ^{           │
│  │   // 更新 UI                                            │
│  │ });                                                     │
│  └──────────────────────────────┘                           │
│                                                             │
│  Swift 注册时可指定 queue: .main 简化处理                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的提醒：我见过太多"通知里更新 UI 偶现崩溃"的问题，根因都是 post 发生在后台线程。记住一条铁律：**只要回调里动 UI，就先切主线程**。用 Swift 的 `queue: .main` 参数或从 `OperationQueue.main` 注册，能从源头保证回调在主线程。

### 14.2 同步 vs 异步派发

我的理解：默认同步派发意味着——如果某个观察者的处理很耗时，所有观察者都被拖慢，post 线程也被阻塞。所以观察者回调里要做"轻活"，耗时任务丢到后台队列。这也是为什么通知不适合传递大量数据或做复杂计算。

---

## 十五、实战：内存警告与截屏监听

### 15.1 内存警告处理

```
┌─────────────────────────────────────────────────────────────┐
│              内存警告处理流程                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                           │
│  │ 系统内存紧张 │                                           │
│  └──────┬───────┘                                           │
│         ▼                                                   │
│  ┌──────────────────────────────────────┐                   │
│  │ DidReceiveMemoryWarningNotification  │                   │
│  └──────┬───────────────────────────────┘                   │
│         ▼                                                   │
│  ┌──────────────────────────────────────┐                   │
│  │ 释放非必要缓存：                     │                   │
│  │  • 图片缓存                          │                   │
│  │  • 预加载数据                        │                   │
│  │  • 视图不可见时释放资源              │                   │
│  └──────────────────────────────────────┘                   │
│                                                             │
│  也可在 AppDelegate 的                                      │
│  applicationDidReceiveMemoryWarning: 中统一处理            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

我的提醒：iOS 的"内存警告"在 ARC 时代优先级下降了——系统更倾向直接杀掉后台 App，而不是发警告让你清理。所以不要把 App 的内存健康完全寄托在这个通知上，日常就要控制内存峰值。

### 15.2 截屏监听

`UIApplicationUserDidTakeScreenshotNotification` 在用户截屏时触发（iOS 7+）。

```
┌─────────────────────────────────────────────────────────────┐
│              截屏监听应用场景                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐                                           │
│  │ 用户截屏     │                                           │
│  └──────┬───────┘                                           │
│         ▼                                                   │
│  ┌──────────────────────────────────────┐                   │
│  │ UserDidTakeScreenshotNotification    │                   │
│  └──────┬───────────────────────────────┘                   │
│         ▼                                                   │
│  ┌──────────────────────────────────────┐                   │
│  │ • 金融/隐私 App：提示"已截屏，注意   │                   │
│  │   分享风险"                          │                   │
│  │ • 社交 App：引导分享                 │                   │
│  │ • 教学 App：保存当前画面             │                   │
│  └──────────────────────────────────────┘                   │
│                                                             │
│  注意：此通知无法阻止截屏，只是事后告知                     │
│                                                            
└─────────────────────────────────────────────────────────────┘
```

---

## 十六、常见坑与最佳实践

### 16.1 六大常见坑

```
┌─────────────────────────────────────────────────────────────┐
│              通知使用六大坑                                 │
├────┬────────────────────────────┬────────────────────────────┤
│ 1  │ 忘记移除观察者             │ 崩溃/内存泄漏 → dealloc 中移除 │
│ 2  │ 通知名拼写错误             │ 收不到通知 → 用常量别用字面量 │
│ 3  │ 在后台线程更新 UI          │ UI 异常 → 切主线程           │
│ 4  │ block 捕获 self 循环引用   │ 内存泄漏 → [weak self]      │
│ 5  │ 观察者做耗时任务           │ 阻塞所有观察者 → 丢后台队列  │
│ 6  │ 过度使用通知解耦           │ 逻辑分散难追踪 → 能直传就直传 │
└────┴────────────────────────────┴────────────────────────────┘
```

### 16.2 崩溃场景还原

```
┌─────────────────────────────────────────────────────────────┐
│              未移除观察者导致的崩溃                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐  addObserver                                  │
│  │ 控制器A  │──────────────▶┌────────────────┐              │
│  └────┬─────┘               │ NotificationCenter│          │
│       │                     └───────┬────────┘              │
│       │ dealloc                     │                       │
│       ▼                             │ 通知仍发给已释放的 A  │
│  ┌──────────┐                       ▼                       │
│  │ 已释放   │◀───────────── 野指针消息 ─────────             │
│  └──────────┘                       → EXC_BAD_ACCESS         │
│                                                             │
│  修复：dealloc { [[NSNotificationCenter defaultCenter]      │
│                    removeObserver:self]; }                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 16.3 最佳实践清单

```
┌─────────────────────────────────────────────────────────────┐
│              通知使用最佳实践                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────┐              │
│  │ ☑ 用系统常量，不手写通知名字符串          │              │
│  │ ☑ 注册与移除成对出现（viewDidLoad/deinit）│              │
│  │ ☑ block 中用 [weak self] 避免循环引用     │              │
│  │ ☑ 回调里只做轻活，耗时任务丢后台          │              │
│  │ ☑ 涉及 UI 先切主线程                      │              │
│  │ ☑ 用 object 参数精准过滤，减少误响应      │              │
│  │ ☑ 自定义通知名加前缀，避免冲突            │              │
│  │ ☑ 能用 delegate/block 直传就别用通知      │              │
│  └───────────────────────────────────────────┘              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 十七、按前缀的完整索引

最后把所有通知按前缀整理成索引，方便按图索骥。

```
┌─────────────────────────────────────────────────────────────┐
│              通知名称完整索引（按前缀）                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  AVAudioSession*  → 音频会话中断/路由/媒体服务  （4 个）     │
│  AVPlayerItem*    → 视频播放状态/日志           （6 个）     │
│  AVCapture*       → 相机设备/会话状态           （9 个）     │
│  MP*              → 媒体库/播放器/音乐          （23 个）    │
│  UIApplication*   → App 生命周期/状态栏/截屏    （14 个）    │
│  UIKeyboard*      → 键盘显示隐藏/frame 变化     （6 个）     │
│  UIWindow*        → 窗口层级                    （4 个）     │
│  UITextField*     → 输入框编辑                  （3 个）     │
│  UITextView*      → 多行文本编辑                （3 个）     │
│  UITableView*     → 表格选中                    （1 个）     │
│  UIDevice*        → 方向/电池/距离              （4 个）     │
│  NS*(Calendar/    → 日期/时钟/时区/线程/默认值  （9 个）     │
│   System/Thread/                                            │
│   UserDefaults/                                             │
│   Bundle)                                                   │
│  UILocal/         → 本地通知声音/粘贴板         （3 个）     │
│  UIPasteboard*                                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```
┌─────────────────────────────────────────────────────────────┐
│              按场景快速定位                                 │
├────────────────────────┬────────────────────────────────────┤
│ 我要处理……             │ 看这些通知                         │
├────────────────────────┼────────────────────────────────────┤
│ 音频被电话打断         │ AVAudioSessionInterruption         │
│ 视频播放结束           │ AVPlayerItemDidPlayToEndTime       │
│ 相机被抢占             │ AVCaptureSessionWasInterrupted     │
│ 键盘遮挡输入框         │ UIKeyboardWillShow                 │
│ App 进后台保存数据     │ UIApplicationDidEnterBackground    │
│ 跨午夜刷新"今日"数据   │ NSCalendarDayChanged               │
│ 用户截图               │ UIApplicationUserDidTakeScreenshot │
│ 电池电量变化           │ UIDeviceBatteryLevelDidChange      │
│ 剪贴板有新内容         │ UIPasteboardChanged                │
│ 设置项被修改           │ NSUserDefaultsDidChange            │
└────────────────────────┴────────────────────────────────────┘
```

---

## 总结

系统通知是 iOS 开发的"基础设施"，掌握它有两层价值：

1. **查阅层面**：按前缀定位框架（AVAudioSession→音频、UIKeyboard→键盘、UIApplication→生命周期、UIDevice→硬件、NS→Foundation），配合本文速查表能快速找到需要的通知名。
2. **实战层面**：理解注册/移除、三要素、线程模型、派发方式，并能处理键盘跟随、前后台切换、音频中断、内存警告、截屏监听等高频场景。

关键心法：

```
┌─────────────────────────────────────────────────────────────┐
│                    通知机制心法                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────────────────────────────────┐          │
│  │ 1. 通知是字符串频道：名字一致才能收到          │          │
│  │ 2. 注册与移除成对：生命周期结束前务必移除      │          │
│  │ 3. post 在哪个线程，回调就在哪个线程          │          │
│  │ 4. 用常量不用字面量：避免拼写错误              │          │
│  │ 5. 能直传就别广播：通知是解耦工具不是万能胶    │          │
│  └───────────────────────────────────────────────┘          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

把这份速查表收藏起来，遇到通知相关需求时按前缀一查、按场景一定位，再结合本文的实战模板和避坑清单，就能既快又稳地把通知机制用对地方。
