# 在 iPhone 上设置离线语音键盘

[Dictofon · HTML](https://artemleonich.github.io/dictofon-support/zh-hans/guides/offline-voice-keyboard-iphone.html)

通过 Dictofon 语音键盘，可以直接在聊天输入框里听写。应用在设备上识别语音，短暂停顿后会把文字插入光标所在位置。建议先在普通备忘录里用受支持的语言测试一句话，确认麦克风和键盘能协同工作。聊天应用仍可能同步收到的文字或草稿。发送前请先核对文字。

## 用备忘录试写一句话

### 1. 添加键盘

打开“设置”→“通用”→“键盘”→“键盘”，添加 Dictofon。轻点该键盘并开启“允许完全访问”。

### 2. 开始会话

允许 Dictofon 使用麦克风，在应用的语音键盘设置中启动会话。

### 3. 插入文字

打开备忘录，长按地球图标选择 Dictofon。放好光标，用英语等受支持的语言说一句话并稍作停顿。

### 4. 停止麦克风

核对文字。长按删除键可连续删除，结束时轻点停止。

测试时请使用虚构内容。简体中文界面不会为 Parakeet 增加中文识别能力。

[在 App Store 中查看](https://apps.apple.com/us/app/id6755906319)

## 语音键盘

预览版 · 3.3.0 (35) 在 Dictofon 3.3.0 中允许使用麦克风和实时活动。在应用锁关闭时，将“随处听写”添加到控制中心。在聊天中选择 Dictofon 键盘，启动该控制项并关闭控制中心。等到开始聆听再说话，每句话之间稍作停顿，完成后轻点“停止”。

![正在听写。暂停按钮在中间，停止按钮在右上角。 · ZH-HANS](https://artemleonich.github.io/dictofon-support/assets/keyboard-zh-Hans.webp)

预览版 · iOS 3.3.0 (35) · SwiftUI · ZH-HANS · 正在听写。暂停按钮在中间，停止按钮在右上角。

预览版 · iOS 3.3.0 (35)

## 暂停时麦克风仍然开着吗？

轻点录音界面右上角的键盘图标。若尚未设置，应用会打开设置指引。听写时可轻点键盘中间的暂停按钮。连续 45 秒没有声音时，听写会自动暂停。

在这种暂停状态下，麦克风最多可保持开启 10 分钟。新的语音不会被保存或转写。上一句话可能仍在处理中。

轻点键盘上的三角形按钮即可继续。轻点“停止”可立即关闭麦克风。从控制中心暂停也会关闭麦克风。

![听写已暂停，麦克风仍开启。继续按钮在中间，停止按钮在右上角。 · ZH-HANS](https://artemleonich.github.io/dictofon-support/assets/keyboard-paused-zh-Hans.webp)

预览版 · iOS 3.3.0 (35) · SwiftUI · ZH-HANS · 听写已暂停，麦克风仍开启。继续按钮在中间，停止按钮在右上角。

[如何在会议录音中查找关键词](https://artemleonich.github.io/dictofon-support/zh-hans/support.html#find)[会议与参会者 · Mac](https://artemleonich.github.io/dictofon-support/zh-hans/support.html#mac)

## 常见问题

### 为什么按麦克风只显示说明？

键盘本身不能启动麦克风。请先在 Dictofon 中开始会话。

### 输入密码时键盘为何消失？

安全输入框会切换到系统键盘。某些应用也会限制第三方键盘。

### 键盘为什么需要完全访问权限？

用于在设备上与主应用交换语句、音量和控制指令。键盘不会通过网络发送语音。插入的文字会交给当前聊天应用。

### 离线识别哪些语言？

安装后，Parakeet 可识别 25 种欧洲语言，俄语还可选择 GigaAM 4。其他语言需另行下载可选语言包。简体中文界面不代表支持离线识别中文。

开发者 · Artem Leonov · iOS 26+ · iPadOS 26+ · watchOS 26+ · macOS 26+ · App Store · iOS 3.2.1 · 2026-12-29 · 预览版 · iOS 3.3.0 (35) · Mac 1.2 (5)

[在 App Store 中查看](https://apps.apple.com/us/app/id6755906319)
