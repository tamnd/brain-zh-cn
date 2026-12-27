---
title: "Swift 和嵌入式 Swift"
description: "Apple 的 Swift 有两种模式：用于应用程序平台的完全 LLVM 驱动的 AOT，以及用于微控制器和独立二进制文件的剥离嵌入式 Swift 模式。"
tags: ["native-codegen", "aot"]
weight: 110
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - 项目主页：https://swift.org/
 - 来源：https://github.com/swiftlang/swift
 - 嵌入式 Swift 概述：https://www.swift.org/get-started/embedded/
 - “ARM 和 RISC-V 微控制器上的嵌入式 Swift 入门”：https://www.swift.org/blog/embedded-swift-examples/
 - WWDC24 会议“使用嵌入式 Swift 实现小型化”：https://developer.apple.com/videos/play/wwdc2024/10197/
 - Swift 6 公告：https://www.swift.org/blog/announcing-swift-6/
 - 嵌入式 Swift 视觉文档（树内）：https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md
 - 作者：Apple 的 Swift 团队，其中嵌入式 Swift 由 Kuba Mracek、Alex Lorenz 和 Cupertino 编译器小组领导。 Lattner 是 Swift 的最初创建者（现在在 Modular 从事 Mojo 工作）。 

## §2 架构

 Swift 的标准 AOT 管道：

 1.解析+导入解析。 
2. Sema（语义分析、类型推断、泛型解析）。 
3. SILGen 降低为 SIL（Swift 中间语言），一种具有高级操作的类型化 SSA IR（`alloc_box`,`retain`,`release`,`dynamic_method`，泛型仍作为参数）。 
4. SIL 通过：通用专业化、去虚拟化、ARC 优化（消除保留/释放对）、捕获升级、强制内联，然后是优化。 
5. IRGen 将 SIL 降低为 LLVM IR。 
6. LLVM 优化并发出机器代码。 
7. Swift 驱动程序针对 Swift 运行时调用系统链接器。 

Embedded Swift 是一种专门的同管道编译模式，由`-enable-experimental-feature Embedded`加`-wmo`（全模块优化）。 它将步骤 4 更改为：

 - 强制完全通用专业化（无运行时通用调度表）。 
- 禁用存在性、运行时反射（`Mirror`) 和 Objective-C 桥接运行时。 
- 禁用 ABI 稳定性（磁盘上没有 Swift ABI 元数据；符号修饰仅保留在进程中）。 
- 生成独立的二进制文件，没有 Swift 运行时元数据、类型元数据、分解器。 

整个模块优化是强制性的，因为嵌入式 Swift 依赖于专业化的完全可见性； 这实际上是 Swift 通常开放世界动态调度模型中的一个封闭世界 AOT 管道。 

## §3 目标和平台（2026 年 5 月）

 标准 Swift：iOS、macOS、watchOS、tvOS、visionOS、Linux（x86_64、aarch64）、Windows（x86_64、arm64）以及最近的 Android。 通过 Swiftly（新的工具链管理器）和 toolchain.swift.org 分发。 

嵌入式 Swift 添加了裸机目标：arm-none-eabi (Cortex-M0/M3/M4/M7/M33)、aarch64-none-elf、riscv32-none-elf (ESP32-C3/C6、SiFive)、riscv64-none-elf。 已确认的工作芯片包括 STM32F746、Raspberry Pi RP2040、Nordic nRF52840、Espressif ESP32-C6，以及 Apple 自己的 Secure Enclave 处理器（嵌入式 Swift 早在 WWDC24 之前就已投入生产）。 

交叉编译是通过标准 LLVM 交叉路径进行的； 嵌入式 Swift 示例项目展示了 ESP-IDF 和 Zephyr 集成。 没有捆绑的 libc 故事（您自带 RTOS/独立的 libc）。 

对于嵌入式 Swift，链接是完全静态的； 标准 Swift 动态链接`libswiftCore.dylib`/。所以。 

## §4 运行时

 标准 Swift 运行时非常重要：

 - 引用计数内存模型（强/弱/无主），在 SILGen 中进行 ARC 优化。 
- 分解器、类型元数据布局、运行时泛型支持。 
- Apple 平台上的 Objective-C 互操作（Objective-C 运行时已链接）。 
- Swift 5.5 中添加了并发运行时（异步/等待、参与者、结构化并发），并在 6.x 中成熟。 

嵌入式 Swift 消除了大部分内容。 剩余运行时间为数十 KB：

 - ARC原语（`swift_retain`,`swift_release`）作为小型 C 函数实现。 
- 凹凸或固定区域分配器（嵌入式开发人员提供策略）。 
- 没有 GC、没有分解器、没有反射、没有 Objective-C 运行时。 
- 可选的 Swift MMIO 库，用于安全的内存映射寄存器访问。 

外国金融机构：`@_silgen_name`和`@_cdecl`提供 C 可调用入口点；`import C`模块公开 C API。 标准 Swift 还具有双向 Objective-C 互操作性。 

Hello-world：macOS-arm64 上的标准 Swift`-O`：大约 50 KB 二进制文件动态链接到系统 libswiftCore。 Cortex-M4 上的嵌入式 Swift 具有完整的链接时间 DCE：最少需要几百个字节`_start`加上 LED 闪烁。 

## §5 状态（2026 年 5 月）

 标准 Swift 6（2024 年中）默认带来了严格的并发性； Swift 6.2（开发至 2025 年）使嵌入式 Swift 进一步脱离了“实验性”。 嵌入式 Swift 仍被正式标记为实验性的，但已在 Secure Enclave 处理器内进行生产运输，并记录为已准备好在第三方芯片上进行评估。 

生产用户（标准 Swift）：Apple（iOS/macOS 应用程序和系统服务）、大量金融科技（Square iOS 应用程序、Robinhood iOS 应用程序）、Slack、Lyft 的后端系统以及其他使用 Vapor 或 Hummingbird 的系统。 生产用户（Embedded Swift）：Apple 的 Secure Enclave 是公共参考； 第三方采用很早，但在自制固件项目和越来越多的供应商演示中显而易见。 

性能：对于典型工作负载，标准 Swift 的性能与 Rust 相差 10-20%，有时在 ARC 友好的代码上速度更快，在分配密集的路径上速度较慢。 嵌入式 Swift 以语言功能换取二进制大小； 它生成的代码与 LLVM 输出相同，但表面积更小。 

已知限制：嵌入式 Swift 仍处于实验阶段； 一些 Swift 功能（存在性、运行时反射、动态转换为非最终类）在嵌入模式下不可用； 在非 Apple 平台上安装工具链仍然很棘手。 

## §6 Mochi 适配说明

 “嵌入式模式是一个子集，而不是不同的语言”模式是 Mochi 适应性最强的部分：

 - 麻糬可以运送`mochi build --mode=embedded`禁用：动态导入，`runtime/vm3`反射、数据集/JSON/YAML 内置函数以及 M:N 调度程序（如果有）。 结果是一个小型的独立二进制文件，适合短 CLI 或独立部署，其精神类似于嵌入式 Swift。 
- 在此模式下强制进行整个模块优化（与嵌入式 Swift 相同）`-wmo`）。 对于 Mochi 来说，这是很自然的，因为编译器已经是封闭世界了。 
- ARC 作为嵌入式模式中的内存策略，是跟踪 GC 的可靠替代方案。 Swift 的 ARC 优化通道有详细记录； Mochi 可以在 ARC 原型中`runtime/vm3/arc.go`并将其门控到嵌入模式后面。 
- 两种模式模型（完整 Swift 与嵌入式 Swift）映射到 Mochi“完整”与“精益”构建模式。 精益模式针对容器、AWS Lambda 冷启动和 CLI 工具； 完整模式针对长期运行的服务，其中运行时间被摊销。 
- 苹果公司在公开宣布之前在 SEP 中提供嵌入式 Swift 的经验提醒我们，嵌入式模式应该针对生产硬件进行设计和测试，而不是作为玩具。 

受影响的 Mochi 文件：`compiler3/embedded/`（新模式标志），`runtime/vm3/embedded/`（精简运行时变体），`runtime/vm3/arc.go`（新的 ARC 分配器），`compiler3/wmo.go`（强制全模块专业化）。 

## §7 MEP-42 的开放问题

 1. Mochi 是否想要一个显式的“嵌入”子集，或者一个可缩减的运行时？ 
2. ARC 与跟踪 GC 与 arena：Mochi 是否应该致力于 ARC 的嵌入式模式以避免 GC 暂停？ 
3. 反射和动态特性：哪些在 Mochi 核心中，哪些是模式门控的？ 
4. 我们是认真针对微控制器（Cortex-M、ESP32）还是仅针对“小型 Linux/macOS 二进制文件”？ 
5. 应该`mochi build --mode=embedded`默认情况下生成静态链接，就像嵌入式 Swift 那样？
