---
title: "Apple 的新链接器 (ld_prime / ld_new)"
description: "Xcode 15 及更高版本中附带的闭源 Mach-O 链接器。"
tags: ["native-codegen", "linkers"]
weight: 30
date: 2026-05-18T18:04:37+07:00
---

## §1 出处

 - Apple 工具链（新链接器的闭源）。 年龄较大的`ld64`位于 https://github.com/apple-oss-distributions/ld64 但 Apple 尚未发布源代码`ld_prime`/`ld_new`（经 opensource.apple.com 社区调查证实，请参阅 https://developer.apple.com/forums/thread/749558）。 
- WWDC 2023 会议引入了新的链接器：“认识可合并库”（会议 10268，https://developer.apple.com/videos/play/wwdc2023/10268/）。 
- 社区评论：Wade Tregaskis 的`ld_prime`系列网址：https://wadetregaskis.com/tags/ld_prime/。 
- Yuta Saito (kateinoigakukun) 的“Xcode 15 中的新链接器”演讲：https://speakerdeck.com/kateinoigakukun/the-new-linker-in-xcode-15。 

## §2 机制/功能`ld_prime`（Apple 的内部名称；Xcode 15 版本将该标志重命名为`-ld_new`) 是一个从头开始的 Mach-O 链接器，取代了长寿命的`ld64`。 它被专门重写为：

 - 并行化符号解析和重定位应用程序。 Apple 在代表性 iOS/macOS 应用程序链接上测量了大约 2 到 5 倍的加速速度`ld64`。 
- 原生支持“可合并库”，这是一种新的 Mach-O 概念，可以让多个静态库链接在一起，就好像它们在运行时是一个动态库一样，从而获得两全其美的效果（构建时链接剔除、运行时共享）。 
- 默认情况下发出 Apple 的链式修复格式。 Chained-fixups (https://github.com/apple-oss-distributions/dyld/blob/main/doc/dyld-fixups.md) 用更紧凑的页面本地链接列表替换旧的 rebase/bind 操作码。 这使得链接时间和 dyld 启动时间更快，尤其是在冷缓存上。 
- 更好地处理具有许多的大型 Mach-O 二进制文件`__TEXT`段和许多动态库。 

苹果驱动程序`ld`通过在两个实现之间进行选择`-ld_classic`（强制使用旧的 ld64）或`-ld_new`（强制 ld_prime）。 当两者均未指定时，`ld`精选`ld_new`适用于arm64、arm64e、x86_64； 较旧的架构（armv6、armv7、armv7s、i386、armv6m、armv7k、armv7m、armv7em）仍然会失败`ld_classic`。 

## §3 平台覆盖范围（2026 年 5 月）

 仅限马赫-O。 ARM64、ARM64E、X86_64。 针对 macOS、iOS、iPadOS、tvOS、watchOS、visionOS 和新的visionOS 模拟器。 

闭源。 无法在非 Apple 主机上运行。 Apple 官方的交叉编译故事是“使用 Mac”或“使用 Xcode Cloud”。 

## §4 当前状态（2026 年 5 月）`ld_prime`在 Xcode 15 中首次亮相（2023 年 6 月，GA 2023 年 9 月）。 Xcode 16 (2024) 已弃用`-ld_classic`。 Xcode 16.4 发布`PROGRAM:ld PROJECT:ld-1167.5`（2025 年 4 月版本，请参阅 https://developer.apple.com/forums/thread/788064）。 Xcode 17 于 2025 年 5 月发布。 

Xcode 26 时间线（Apple 跳过了 Xcode 版本控制以与 2025 年保持一致）进一步修改了链接器。 几个旧的标志组合被删除。 可合并库现在是新 Swift 包产品的默认设置。 

旧的`ld64`仍在工具链中，但仅适用于第 2 节中列出的旧架构。 对于 Mochi 关心的一切（Apple Silicon Mac、现代 iOS 设备），路径是`ld_prime`。 

生产使用：使用 Xcode 15+ 构建的每个 Mac 和 iOS 应用程序都使用`ld_prime`默认情况下。 这使其成为地球上最常用的 Mach-O 链接器。 

## §5 Mochi 的工程成本

 - 我们在主机上没有选择：如果 Mochi 在 macOS 上构建本机二进制文件，则系统`ld`是`ld_prime`（或包裹它）。 苹果不让我们换入`ld64.lld`作为没有显式标志的系统链接器。 
- 无许可证费用（它随 Xcode 一起提供，免费）。 
- Cgo 不相关； 我们调用`ld`或者`clang -fuse-ld=...`作为子进程。 
- 闭源性质意味着我们无法嵌入它，无法在其行为不当时对其进行调试，也无法移植它。 对于错误修复，我们只能听任苹果摆布。 
- 我们无法使用 Linux 来交叉链接 macOS 二进制文件`ld_prime`。 对于跨主机 Mac 构建，我们必须使用`ld64.lld`（看`01_lld.md`）。 
- 代码签名配对：`ld_prime`与 Mach-O 代码签名占位符密切合作（`__LINKEDIT`LC_CODE_SIGNATURE blob 的插槽）。 当我们稍后运行时`codesign`，链接器已经留出空间。`ld64.lld`也这样做，但在新签名风格上滞后了一两个版本。 

## §6 Mochi 适配说明

 对于 macOS 本机目标，Mochi 的`tools/linkers`选择逻辑应该是：

 - 如果在达尔文上运行（`runtime.GOOS == "darwin"`），调用系统`clang`与平台的`ld`并传递我们的目标文件。 不要试图强迫`-ld_new`或者`-ld_classic`; 让`clang`挑选。 
- 如果在针对 Darwin 的 Linux 或 Windows 上运行，请使用`ld64.lld`并提供我们自己的 Mach-O 编写器或依赖 LLD。 我们不能使用`ld_prime`这里。 
- 这`runtime/cosmo/Makefile`已经处理了“shell out to the host toolchain”模式； 反映这一点。 
- 对于作为静态存档分发的 Mochi 标准库（`.a`），没什么特别的：`ld_prime`处理档案的方式与`ld64`。 

如果 Mochi 稍后想要合并库（第 2 阶段问题），该格式记录在 WWDC 2023 会议 10268 中，我们可以将其自己发送到 Mach-O 中。 

## §7 MEP-42 的开放问题

 - 我们有推荐过吗`-ld_classic`对于传统 Mochi 构建管道的用户？ 鉴于苹果的弃用，答案可能是否定的。 
- 我们是否通过 Mochi 构建标志公开选择，或者它总是隐式的每个主机？ 
- 跨主机 Mac 构建：我们发货`ld64.lld`？ 或者我们是否告诉用户“在 Mac 上构建”？ 这是第二阶段的一项重大决定。 
- 我们如何处理 Apple 大约每年一次的 Mach-O 格式调整（链式修复、可合并库、新的 __DATA_CONST 风格）？ 我们跟随`ld_prime`并记录最低 macOS 部署目标。 

资料来源：
 - [Apple 开发者：ld_prime 标签论坛](https://developer.apple.com/forums/tags/linker)
 - [韦德·特雷加斯基斯 ld_prime 帖子](https://wadetregaskis.com/tags/ld_prime/)
 - [Yuta Saito，“Xcode 15 中的新链接器”](https://speakerdeck.com/kateinoigakukun/the-new-linker-in-xcode-15)
 - [WWDC 2023 第 10268 场会议：认识可合并库](https://developer.apple.com/videos/play/wwdc2023/10268/)
 - [Xcode 15 链接器论坛主题](https://developer.apple.com/forums/thread/731089)
 - [ld_prime来源在哪里？ （苹果开发者论坛）](https://developer.apple.com/forums/thread/749558)
 - [Xcode 26 链接错误线程](https://developer.apple.com/forums/thread/788064)
