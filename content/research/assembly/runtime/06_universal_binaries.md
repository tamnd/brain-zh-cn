---
title: "苹果通用二进制文件"
description: "Fat Mach-O 包装 arm64 + x86_64、lipo 工具以及 x86_64 支持的结束。"
tags: ["native-codegen", "runtime"]
weight: 60
date: 2026-05-18T18:13:12+07:00
---

## §1 出处

 - Apple 开发人员文档，“构建通用 macOS 二进制文件”：https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary
 - WWDC 2020 简介（过渡主题演讲，第 102 场会议）：https://developer.apple.com/videos/play/wwdc2020/102/
 - 通用二进制背景：https://en.wikipedia.org/wiki/Universal_binary
 -`lipo(1)`手册页：随 Xcode 命令行工具一起提供（没有规范的 Web URL；请检查`man lipo`在 Mac 上）。 
- 英特尔 Mac 的未来（Eclectic Light，2025 年 7 月）：https://ecleticlight.co/2025/07/04/whats-the-future-for-your-intel-mac/

 ## §2 机制/功能

 Mach-O“胖”或“通用”二进制文件是一个包装器，包含多个独立的 Mach-O 映像，每个架构一个，并以一个小标头为前缀，让 macOS 加载器在执行时选择正确的切片。 该格式早于 Apple Silicon（在 2006 年 PowerPC 到 Intel 过渡期间使用），并在 Apple 在 WWDC 2020 上将 arm64 添加到混合中时重新命名为“Universal 2”。 

胖头（`struct fat_header`在`<mach-o/fat.h>`) 列出：

 - 幻数（`FAT_MAGIC`= 0xCAFEBABE，或`FAT_MAGIC_64`对于 64 位偏移量）。 
- fat_arch 条目的数量。 
- 每个条目包含一个 CPU 类型、一个 CPU 子类型、FAT 二进制文件的偏移量、大小和对齐方式。 

在`execve`，内核读取 fat header，遍历条目，选择与正在运行的 CPU 匹配的条目，并仅将该片视为要加载的 Mach-O。 

这`lipo`tool 是用于构建、分割和检查 fat 二进制文件的用户空间实用程序：

 -`lipo -create x86_64/foo arm64/foo -output universal/foo`将两个瘦 Mach-O 图像连接成一个胖二进制文件。 
-`lipo -thin arm64 universal/foo -output arm64/foo`提取单一架构。 
-`lipo -info universal/foo`打印架构列表。 
-`lipo -archs universal/foo`仅打印架构名称。 
-`lipo -remove x86_64 universal/foo -output arm64/foo`删除一种架构。`lipo`适用于可执行的 Mach-O 文件和静态档案（`.a`）。 

## §3 平台覆盖范围（2026 年 5 月）

 Fat Mach-O 是 Apple 平台独有的：macOS、iOS、iPadOS、tvOS、watchOS、visionOS。 

支持的架构`fat_arch`:

 -arm64、arm64e（Apple Silicon Mac；arm64e 是 Apple 自己的二进制文件使用的指针身份验证变体）。 
-arm64_32（苹果手表）。 
- x86_64、x86_64h（Haswell 和更新的 Intel 优化）。 
- i386（Intel 32 位；实际上已经退役）。 
-armv7、armv7s、armv7k（旧版 iOS 和 Apple Watch）。 

Apple 并未正式记录在 Apple 平台之外使用的格式。 Linux 或 Windows 中没有同等产品； 最接近的模拟是 FreeBSD`crunchgen`静态多重调用模式，这是不相关的。 

## §4 当前状态（2026 年 5 月）

 人们普遍预计 macOS 26（“Tahoe”版本，2025 年秋季）将是最后一个具有一流 Intel Mac 支持的 macOS 版本。 苹果尚未正式宣布最终截止日期，但生态系统信号指向一个方向：

 - 主要第三方供应商已开始发布仅支持 arm64 的 macOS 版本（根据 https://electiclight.co/2025/07/04/whats-the-future-for-your-intel-mac/）。 
- macOS Sequoia (2024) 和 Tahoe (2025) 确实引入了一些排除旧版英特尔硬件的新功能。 
- T2 芯片固件更新预计将于 macOS 26 结束。 
- Xcode 29 可能会完全放弃 x86_64； 苹果尚未做出承诺，但路线已经明确。 

如今（2026 年 5 月），Universal 2 二进制文件 (arm64 + x86_64) 仍然是想要同时支持 Apple Silicon 和 Intel Mac 的 macOS 应用程序的推荐分发格式。 该建议将在一两年内改变，仅 arm64 成为新的默认设置。`lipo`本身并没有被弃用。 它将继续作为检查和切片 Mach-O 脂肪二进制文件的工具存在。 用例（结合 x86_64 + arm64）是一个正在衰落的用例。 

## §5 Mochi 的工程成本

 对于 Mochi 的 macOS 本机目标：

 - 第一阶段：分别构建arm64和x86_64，然后`lipo -create`将它们转换为通用二进制文件。 标准图案； 便宜的。 
- 第 2 阶段：默认仅构建 arm64。 将通用视为选择加入（`mochi build --universal`）。 
- Mochi编译器在主机上运行； 跨主机编译（针对 macOS 的 Linux 构建主机）需要`osxcross`或 Zig 捆绑的 macOS SDK。 交叉编译到arm64是很简单的情况； x86_64 交叉编译是相同的设置。 
- 代码签名必须在通用二进制文件之后进行`lipo -create`，不在每个拱形切片上。`codesign`在通用 Mach-O 上标记每个切片的`__LINKEDIT`。 
- 公证适用于通用二进制文件（参见`08_signing_notarization.md`）。 
- 许可证：无； Xcode 中的 Apple 工具是免费的。 

成本是最低的。 对于 Mochi，我们基本上需要：

 1. 为arm64-apple-darwin 和x86_64-apple-darwin 构建。 
2. 跑步`lipo -create`。 
3、签字并公证。 

## §6 Mochi 适配说明

 Mochi 的 macOS 路径：

 1.`compiler3/emit`已经为每个目标生成本机代码。 构建驱动程序运行编译器两次（每个架构一次），然后`lipo`。 
2. 一个小`tools/mac/universal.go`包裹包装`lipo`调用，类似于`tools/cosmo/cosmo.go`。 
3. Mochi构建命令`mochi build --universal`运行双架构构建并生成单个 fat 输出。 
4. 第 1 阶段默认：仅针对主机 arch 构建。 通用是选择加入的。 
5. 第 2 阶段默认（Apple 放弃 Intel 后）：仅限 arm64。 

静态链接到二进制文件中的 Mochi 标准库对两个切片的贡献相同，因此通用二进制文件的大小大约是单架构二进制文件的 2 倍。 我们记录了这一点。 

## §7 MEP-42 的开放问题

 - 我们在 macOS 上默认为通用吗？ 建议：否，默认仅主机 arch。 记录`--universal`旗帜。 
- 我们什么时候完全放弃 x86_64？ 建议：当 Apple 这样做时（可能是 Xcode 29 或 30）。 
- 我们需要arm64e 支持吗？ arm64e 使用指针身份验证，仅适用于 Apple 的第一方二进制文件（App Store 应用程序无法使用 arm64e）。 跳过。 
- 对于静态档案，我们分发（未来`.mochilib`神器？），我们是通用的还是针对每个架构的？ 每个拱门更简单。 

资料来源：
 - [Apple：构建通用 macOS 二进制文件](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary)
 - [维基百科：通用二进制文件](https://en.wikipedia.org/wiki/Universal_binary)
 - [Eclectic Light：您的 Intel Mac 的未来是什么？](https://ecleticlight.co/2025/07/04/whats-the-future-for-your-intel-mac/)
 - [独立黑客：构建通用二进制文件](https://www.indiehackers.com/product/softmeter-application-analytics/building-a-macos-universal-binary-arm64-x86-64--MMXBITKA6c7x4Efmalv)
 - [WWDC 2020：Apple 芯片转型](https://developer.apple.com/videos/play/wwdc2020/102/)
