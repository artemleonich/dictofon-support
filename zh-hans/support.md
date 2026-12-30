# 支持

[Dictofon · HTML](https://artemleonich.github.io/dictofon-support/zh-hans/support.html)

详细了解如何在 iPhone 上添加 Dictofon 语音键盘、开启完全访问权限并在聊天应用中离线听写。查看导入语音消息的步骤、识别语言和存储空间要求。了解为什么部分设备不能使用本地摘要和问答，以及如何在不发送私人录音的情况下联系技术支持。

[如何在会议录音中查找关键词](https://artemleonich.github.io/dictofon-support/zh-hans/support.html#find)

[导出 SRT 或 VTT 字幕](https://artemleonich.github.io/dictofon-support/zh-hans/support.html#captions) · [iCloud 同步什么？](https://artemleonich.github.io/dictofon-support/zh-hans/privacy.html#icloud)

## 语音键盘

在“设置 → 通用 → 键盘 → 键盘”中添加 Dictofon 并允许完全访问。在 Dictofon 中启动语音会话，回到聊天应用，点地球图标切换键盘。若看不到键盘，可在备忘录中测试。安全输入框和部分应用会限制第三方键盘。用完后停止会话。

预览版 · 3.3.0 (35) 在 Dictofon 3.3.0 中允许使用麦克风和实时活动。在应用锁关闭时，将“随处听写”添加到控制中心。在聊天中选择 Dictofon 键盘，启动该控制项并关闭控制中心。等到开始聆听再说话，每句话之间稍作停顿，完成后轻点“停止”。

## 系统要求

需要 iOS 或 iPadOS 26 及以上版本。界面支持英语、俄语和简体中文。可离线识别 25 种欧洲语言。请预留数 GB 空间，可选语言包约 630 MB。生成本地摘要和问答需要至少 8 GB 运行内存，并保持应用打开。

在 Apple Watch 上打开 Dictofon，轻点录音按钮开始，再点一次停止。录音传到配对的 iPhone 后，在手机上打开笔记，核对转写文本。

要在 iPhone 上转写中文录音，请将转写语言设为中文，按提示下载 Whisper。如果设备提供中文的 Apple Speech 选项，也可以选择该选项。

## 如何在会议录音中查找关键词

1. 征得与会者同意后开始录音。提到截止日期时添加书签。停止录音，等待转写完成。如果录的是俄语，请先选择 GigaAM 4，断网试录一句话。

2. 打开笔记，轻点放大镜，输入姓名中的几个字。用箭头切换匹配项，轻点原句，核对谁答应在何时完成哪项工作。姓名识别有误时，可以搜索前后的词。

3. 更正文字后再分享 PDF 或 Markdown 文件。生成摘要或使用聊天时，请保持应用打开，设备运行内存须至少为 8 GB。将任务发送到“提醒事项”前，先听原音核对日期。

核对所有任务，包括可能的任务，然后轻点列表下方的“添加到提醒事项”。如有提示，请允许访问，并在“提醒事项”的默认列表中核对截止日期。

界面语言与语音识别语言相互独立。

![“макеты”（设计稿）共有两处匹配。第一处对应示例录音的 0:04。](https://artemleonich.github.io/dictofon-support/assets/search-ru.png)

俄语示例 · 预览版 · iPad 模拟器 · 3.3.0 (34) · RU · “макеты”（设计稿）共有两处匹配。第一处对应示例录音的 0:04。

03:06 · GigaAM 4 · RU · Mac 1.2 (5)

## 参观是 10:15 还是 10:50 开始？

我们编写了一段虚构的博物馆讲座，用合成语音生成了 3 分 6 秒的俄语录音。在 Mac 上测试了预览版的转写、搜索和字幕代码。此测试未使用 iPhone 麦克风。

讲师在 2:12 再次确认 10:15。2:04 提到的 10:50 是错误示例。搜索“Орлов”可以在 0:36 和 2:21 找到负责人。给十位访客印了十二张地图，剩余两张备用。

> 01:35 · ~~на основание~~ → **на основании** одного наблюдения

1:35 的俄语词尾识别有误。我们对照原稿更正了一个词。这个 SRT 文件为每句话分配相同的时长，时间码仅供参考。

[原稿 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/reference-ru.txt)

[原始转写 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/transcript-raw.txt)

[更正一处 · TXT](https://artemleonich.github.io/dictofon-support/assets/lesson/corrected-once.txt)

[字幕示例 · SRT](https://artemleonich.github.io/dictofon-support/assets/lesson/lecture.srt)

## 导出 SRT 或 VTT 字幕

等待转写完成。打开笔记，轻点“…”并选择导出。选择 SRT 或 VTT，确认后保存到“文件”App。

对照录音检查第一条和最后一条字幕。没有各段发言的时间戳时，Dictofon 会按句子估算时间。如有偏差，请在字幕编辑器中调整。

[参观是 10:15 还是 10:50 开始？](https://artemleonich.github.io/dictofon-support/zh-hans/support.html#lecture)

macOS 26+

## 会议与参会者

在 Mac 上打开会议列表，查找录音并核对说话人和原话。若要在本机处理，请保持外部服务关闭。

在 iPhone 上打开笔记并轻点“共享”，发往 Mac 前确认已包含音频文件。在 Mac 版 Dictofon 中选取“转写文件…”，然后选择该音频。

![会议与参会者 · Dictofon](https://artemleonich.github.io/dictofon-support/assets/meetings-zh-Hans.png)

会议与参会者 · 预览版 · macOS · 1.2 (5) · ZH-HANS

预览版 · iOS 3.3.0 (35)

## 暂停时麦克风仍然开着吗？

轻点录音界面右上角的键盘图标。若尚未设置，应用会打开设置指引。听写时可轻点键盘中间的暂停按钮。连续 45 秒没有声音时，听写会自动暂停。

在这种暂停状态下，麦克风最多可保持开启 10 分钟。新的语音不会被保存或转写。上一句话可能仍在处理中。

轻点键盘上的三角形按钮即可继续。轻点“停止”可立即关闭麦克风。从控制中心暂停也会关闭麦克风。

[听写已暂停，麦克风仍开启。继续按钮在中间，停止按钮在右上角。](https://artemleonich.github.io/dictofon-support/zh-hans/guides/offline-voice-keyboard-iphone.html#microphone)

## 常见问题

### 如何开始听写？

在“设置 → 通用 → 键盘 → 键盘”中添加 Dictofon 并允许完全访问。在 Dictofon 中启动语音会话，回到聊天应用，点地球图标切换键盘。若看不到键盘，可在备忘录中测试。安全输入框和部分应用会限制第三方键盘。用完后停止会话。 在 Dictofon 3.3.0 中允许使用麦克风和实时活动。在应用锁关闭时，将“随处听写”添加到控制中心。在聊天中选择 Dictofon 键盘，启动该控制项并关闭控制中心。等到开始聆听再说话，每句话之间稍作停顿，完成后轻点“停止”。

### 可以导入哪些文件？

打开音频、视频或从 Telegram 和 WhatsApp 保存的 Ogg/Opus 语音消息。导出音频、TXT、PDF、Markdown 或带时间轴的 SRT 和 VTT 字幕。

### 如何核对摘要？

就会议决定提问，从摘要跳到原文并回听，再将任务发送到 Apple 提醒事项。

### 联系支持时应提供什么？

请提供设备型号、系统和应用版本、操作步骤及结果。请勿发送私人录音、转写文本、密码或验证码。

## 联系支持

请提供设备型号、系统和应用版本、操作步骤及结果。请勿发送私人录音、转写文本、密码或验证码。

[hoodoos-runaway5l@icloud.com ↗](mailto:hoodoos-runaway5l@icloud.com)

开发者 · Artem Leonov · iOS 26+ · iPadOS 26+ · watchOS 26+ · macOS 26+ · App Store · iOS 3.2.1 · 2026-12-29 · 预览版 · iOS 3.3.0 (35) · Mac 1.2 (5)

[在 App Store 中查看](https://apps.apple.com/us/app/id6755906319)
