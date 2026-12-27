---
title: "AArch64 AAPCS64"
description: "基本 64 位 Arm 调用标准，并调用了 Apple 和 Microsoft delta。"
tags: ["native-codegen", "targets"]
weight: 30
date: 2026-05-18T18:03:33+07:00
---

## §1 出处

 - AAPCS64 规范文本：https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst（以及 https://developer.arm.com/documentation/ihi0055/latest/ 上发布的 PDF）。 
- A-profile (Arm ARM) 的 ARM 架构参考手册：https://developer.arm.com/documentation/ddi0487/latest/。 
- 适用于 Arm 64 位架构的 ELF (AA​​ELF64)：https://github.com/ARM-software/abi-aa/blob/main/aaelf64/aaelf64.rst。 
- Apple ARM64 记录的偏差：https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms。 
- Microsoft ARM64 调用约定：https://learn.microsoft.com/en-us/cpp/build/arm64-windows-abi-conventions。 
- Apple ARM64e (PAC) 概述：https://developer.apple.com/documentation/security/preparing-your-app-to-work-with-pointer-authentication。 

## §2 机制/规格

 整数/指针参数：X0 到 X7。 浮点/SIMD 参数：V0 到 V7（V 是 128 位向量视图；D 是相同寄存器的 64 位 FP 视图）。 每班八个名额。 超出范围的参数会入栈。 

返回值：X0（128 位整数为 X1），向量/FP 为 V0 到 V3，或者通过 X8 中的间接结果位置指针实现大返回。 

堆栈：在函数入口处 16 字节对齐（始终）。 帧指针 X29 应指向前一帧保存的 X29/X30 对； 链接寄存器X30保存返回地址。 链中的最后一个帧的 X29 = 0。 

被调用者保存（非易失性）：X19 至 X28，加上 V8 至 V15 (D8-D15) 的低 64 位。 其他所有内容（包括 X9 到 X15 和 V16 到 V31）均由调用者保存。 X16 (IP0) 和 X17 (IP1) 是链接器存根可用的过程内调用暂存寄存器。 X18 是平台保留的（Apple 将其用于线程状态；Linux 将其自由用于内核模块）。 

聚合：最多四个相同类型成员的同构浮点或短向量聚合 (HFA/HVA) 进入 V 寄存器，否则 INTEGER 分类填充 X 寄存器，任何大于 16 字节的内容都将间接进入。 

PSTATE：在序言之后，SP 必须始终保持 16 字节对齐； 否则某些系统调用会出错。 

### 可变散度

 标准 AAPCS64（Linux、*BSD）：可变参数使用与命名参数相同的 X0-X7/V0-V7 序列，并在堆栈上溢出。 

Apple ARM64 (Darwin)：所有可变参数都在堆栈上传递，句号。 修复了命名参数仍然使用 X0-X7/V0-V7，但是当函数被声明为可变参数时，命名参数之后的所有内容都会溢出到堆栈中。 这是硬编码在 clang 的 Darwin AArch64 ABI 降低中。 

Microsoft ARM64 (Windows)：可变参数浮点数在 X 寄存器（视为 64 位整数）中传递，而不是在 V 寄存器中传递。 SIMD/FP 寄存器根本不用于变量。 否则接近 AAPCS64。 

### PAC 和 BTI

 Apple Silicon（M1 及以上版本，带有 Apple 扩展的 ARMv8.3+）配备了用户空间 PAC。 函数返回在 prolog 处使用 PACIASP，在 epilog 处使用 AUTIASP。 间接调用通过经过身份验证的变体 (BLRAA/BLRAB)。 Apple 的变体称为 ARM64e，是系统库所必需的； 第三方应用程序可以选择加入。 

AArch64 上的 Linux：PAC 和 BTI 是可选的（使用以下命令编译`-mbranch-protection=pac-ret+bti`）。 启用后，链接器会发出 GNU_PROPERTY_AARCH64_FEATURE_1_BTI/PAC 位`.note.gnu.property`; 动态加载器使用这些来决定是否将页面映射为受保护的。 

BTI 在每个有效的间接分支目标处插入登陆垫指令。 硬件 (ARMv8.5+) 将任何间接分支捕获到非 BTI 指令中。 自 macOS 14 起，Apple Silicon 变体对于系统框架是强制性的。 

## §3 平台覆盖范围（2026 年 5 月）

 - Apple Silicon 上的 macOS（截至 2026 年的 M1 至 M5 代）：采用 ARM64e 的 Apple ABI。 
- iOS、iPadOS、tvOS、watchOS、visionOS：相同的 Apple ABI，系统框架强制使用 ARM64e。 
- AArch64 上的 Linux：AAPCS64 基础 ABI。 每个主要发行版（Debian arm64、Fedora aarch64、Ubuntu arm64、RHEL、openSUSE）。 
- ARMv8 上的 Android：带有 NDK 特定扩展的 AAPCS64； 自 Android 14 起标记指针（MTE 感知）。 
- FreeBSD/aarch64：AAPCS64。 
- OpenBSD/arm64：AAPCS64 在支持 BTI 的核心上具有强制 BTI。 
- ARM64 上的 Windows：参见`04_aarch64_windows.md`。 

## §4 当前状态（2026 年 5 月）

 - AAPCS64 自 2014 年以来一直保持稳定。2024-2026 年的修订增加了：用于 ZA 存储和流模式转换的 SME（可扩展矩阵扩展）ABI 规则； SVE2.1向量寄存器处理； 明确的规则`_Float16`论据。 
- ARMv9.4和ARMv9.5添加了新的预测控制功能； ABI 获得了 MOPS（memcpy/memset 加速）内在函数。 
- Apple M4/M5 上的 SME 已暴露，但 Apple 尚未标准化系统范围的 ABI； 使用 SME 的库将其使用与 SMSTART/SMSTOP 括起来。 
- Apple 多年前就弃用了 32 位 ARM (armv7)； 只有 AArch64 在 Apple 平台上很重要。 
- MTE（内存标记扩展）作为强化选项在 Pixel 硬件上的 Android 15+ 和某些 Linux 发行版中提供。 

## §5 Mochi 的工程成本

 比 x86_64 复杂性更低，因为调用约定更统一（基本 ABI 没有 SysV/MS 拆分；拆分本地化为变量和指针身份验证）。 重点工作：

 1. 将 Mochi 值降低到 X0-X7 / V0-V7（8 字节单元句柄适合单个 X 寄存器）。 
2. 发出 ELF (Linux/BSD) 或 Mach-O (Apple) 对象。 AAELF64 有详细记录； 去的`debug/elf`作者方面，结合`cmd/link/internal/loadelf`，是可行的。 
3. 发出展开信息：AArch64 在 Linux 上使用 DWARF CFI，在 Apple 上使用紧凑展开变体（`__unwind_info`部分中的`__TEXT`部分）。 
4. 处理 Apple 的堆栈变量分歧。 
5. 对于 Apple 目标，如果第 2 阶段需要 Apple Silicon，则选择加入 PAC：发出 PACIASP/AUTIASP，添加适当的`__LINKEDIT`注释，至少使用临时签名进行签名（`codesign -s -`）。 
6. 对于 Linux，通过设置 GNU 属性注释并发出 BTI 登陆垫来选择 BTI（`bti c`在函数入口处，`bti j`在间接分支目标）。 

Go 自己的 AArch64 后端（`cmd/internal/obj/arm64`) 是 Mochi 可以 crib 的参考实现； 它遵循 Linux 和 Darwin 约定。 

## §6 Mochi 适配说明

 编译器3的计划`backend/native/aarch64`将是 x86_64 之后的第二个后端。 MEP-40 单元句柄（8 字节）干净地映射到 X 寄存器。 竞技场分配器不需要 ABI 意识。 对于 Apple 目标，runtime/vm3 应使用以下命令构建`-mbranch-protection=pac-ret+bti`Mochi 是否分发预构建的二进制文件； Apple Silicon 上必须对最终可执行文件进行临时签名。 

对于Linux，AAPCS64加上DWARF unwind就足够了。 对于 Apple 来说，紧凑展开格式加上 Mach-O LC_BUILD_VERSION 加上临时签名是在 macOS 14+ 上启动二进制文件的最低要求。 

## §7 MEP-42 的开放问题

 1. Apple Silicon 与 Linux/aarch64 优先级：哪个先发布？ 首先推荐 Linux/aarch64（工具更简单），其次推荐 Apple。 
2. Apple 第一阶段的 ARM64e (PAC)：系统框架所需，但第三方可以提供普通 ARM64。 在第 1 阶段推荐普通 ARM64，在第 2 阶段推荐 ARM64e。 
3. Linux 上的 BTI 默认开启吗？ 推荐默认开启； 成本是每个函数条目的一条指令。 
4. Apple 上的 Compact-unwind 与 DWARF：必须为 Apple 提供紧凑-unwind（DWARF 是允许的，但不鼓励并触发慢速路径）。 
5. SVE/SME：完全推迟，直到 Mochi 在源代码中具有 SIMD 内在函数。
