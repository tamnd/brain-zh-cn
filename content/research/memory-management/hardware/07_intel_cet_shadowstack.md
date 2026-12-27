---
title: "英特尔 CET 影子堆栈 + IBT"
description: "英特尔 CET 影子堆栈 + IBT"
tags: ["memory-safety", "hardware"]
weight: 70
date: 2026-05-18T17:00:00+07:00
---

> 记录返回地址以及间接分支着陆点的硬件第二堆栈。 搭载在所有现代 Intel/AMD CPU 上，在 Windows 11 中默认启用，在 Linux 上选择启用。 

## §1 出处

 - 英特尔，“控制流执行技术规范”。 文档 334525，修订版 3。https://kib.kiev.ua/x86docs/Intel/CET/334525-003.pdf
 - Linux 内核“控制流执行技术 (CET) 影子堆栈”文档 (v6.14+)。 https://docs.kernel.org/next/x86/shstk.html
 - LWN，“用户空间的影子堆栈。” 2022 年 9 月。https://lwn.net/Articles/913934/
 - Phoronix，“针对最近的 Linux CET Shadow Stack 支持更新了 Glibc。” 2024 年 1 月。https://www.phoronix.com/news/Glibc-Intel-CET-Shadow-Stack
 - McGarr，“利用开发：研究 Windows 上的内核模式影子堆栈”。 https://connormcgarr.github.io/km-shadow-stacks/
 - Synacktiv，“分析 Windows 内核影子堆栈缓解措施。” SSTIC 2025。https://www.synacktiv.com/sites/default/files/2025-06/sstic_windows_kernel_shadow_stack_mitigation.pdf
 - h3xduck，“如何启用英特尔 CET。” 2025 年 6 月。https://h3xduck.github.io/cfi/2025/06/26/enabling-intel-cet.html
 - x86.lol，“针对 ROP 强化 C：让 CET 影子堆栈正常工作。” 2024 年 9 月。https://x86.lol/generic/2024/09/23/user-shadow-stacks.html

 ## §2 机制

 CET 有两个架构组件：

 1. **影子堆栈 (SHSTK)**。 CPU 在虚拟地址中维护第二个堆栈`SSP`（影子堆栈指针），使用特殊的页表属性进行映射（`PTE.shadow=1`）这样只有特殊指令（`WRSS`,`RSTORSSP`,`INCSSP`）可以写入它。 在`CALL`，CPU将返回地址压入常规堆栈和影子堆栈； 在`RET`，它弹出两者并比较 - 不匹配引发`#CP`（控制保护）异常。 
2. **间接分支跟踪 (IBT)**。 间接的每个合法目标`JMP`/`CALL`必须开始于`ENDBR64`（或者`ENDBR32`）。 一个`notrack`前缀可用于已知分派到非检测代码的跳转。 间接分支到非`ENDBR`原因`#CP`。 

影子堆栈是每个线程的； 操作系统在第一个时懒惰地分配一个`arch_prctl(ARCH_SHSTK_ENABLE)`称呼。 内核可以选择单独为自己启用影子堆栈（Windows 这样做；Linux 从 6.6 开始这样做）。 

硬件：Intel **Tiger Lake**（第 11 代，2020 年）推出 SHSTK； **Sapphire Rapids**（第四代 Xeon，2023 年）将其带到服务器。 AMD **Zen 3** (2020) 引入了影子堆栈。 同一代支持 IBT。 

## §3 威胁模型 + 保证

 - **后沿 CFI**：SHSTK 完全关闭原生堆栈缓冲区溢出 → ROP 链，*前提是*内核也有影子堆栈。 破坏常规堆栈的攻击者现在也必须破坏影子堆栈，但影子堆栈受页面保护，因此这需要特权写入原语。 
- **前沿 CFI**：IBT 消除了不以`ENDBR`。 大部分相当于 Arm 上的 BTI。 
- **不受 SHSTK 保护**：
 - 带内控制传输（面向 sigreturn 的编程、异常处理链）——Windows 内核中的最新 CVE 显示`KiSwapStack`和`_C_specific_handler`小玩意。 
- JIT 发出但不发出的代码`ENDBR`在每个入口点。 
- 纯数据攻击（针对应用程序数据而不是返回地址写入内容）。 
- **在 Windows 上不受 IBT 保护**：Windows 特别“没有”在生产中部署 IBT； 它使用CFG（控制流保护）位图代替。 所以Windows保护是SHSTK + CFG，而不是SHSTK + IBT。 
- **侧通道**：截至 2026 年 5 月，没有直接的 CET 特定泄漏，但标准 Spectre v1/v2 仍然适用于通过 IBT 的间接分支。 

## §4 生产状况（2026 年 5 月）

 - **Windows 11**：SHSTK 通过 Windows 安全 UI 中的“内核模式硬件强制堆栈保护”切换公开（自 22H2 起）。 应用程序必须通过以下方式选择加入`/CETCOMPAT`链接标志或通过`SetProcessMitigationPolicy(ProcessUserShadowStackPolicy)`在运行时。 Windows 11 23H2 和 24H2 默认在支持的硬件上启用内核 SHSTK。 Win11 **不**强制 IBT（使用 CFG）。 
- **Linux**：SHSTK 在 **6.6** 登陆主线（2023 年 10 月）； 完全可用的界面由 6.8 稳定。 **Glibc 2.39**（2024 年 2 月）添加了用户空间 SHSTK 支持； 这是**选择加入**通过`GLIBC_TUNABLES=glibc.cpu.hwcaps=SHSTK`。 截至 2026 年 5 月，没有主要发行版默认为所有二进制文件启用它； 选定的硬化发行版（Gentoo 硬化、Alpine）将其交付。 Linux **不**从 6.x 开始强制执行用户空间 IBT — 太多旧的二进制文件在没有执行的情况下失败`ENDBR`。 
- **GCC/Clang**：`-fcf-protection=full`两者都发出`ENDBR`和影子堆栈兼容的代码（即，使用标准`CALL`/`RET`，因为 SHSTK 是透明的）。 
- **Glibc 2.39** 还添加了动态加载程序的验证，以确保在启用进程之前所有依赖的共享库都与 CET 兼容； 这是它被门禁的主要原因。 
- **2025 年状态（SSTIC 论文）**：Synacktiv 展示了通过异常处理和堆栈交换路径绕过现实世界的 Windows 内核 SHSTK，激励正在进行的工作将保护扩展到这些代码路径。 缓解措施是真实的，但内核 TCB 有大量未通过的小工具`RET`。 

## §5 软件模拟成本

 软件中的 SHSTK（例如 LLVM`-fsanitize=shadow-call-stack`）：

 - AArch64 影子调用堆栈保留 x18 并在那里存储 RA； ~1-3% 的开销，不需要硬件。 
- x86-64 影子调用堆栈通过`gs:`-偏移阴影区域：也有约 1-3% 的开销。 
- LLVM SafeStack（拆分堆栈模型，单独堆栈上的敏感局部变量）：~0.1% 开销，非常轻量级，但仅提供部分保护。 
- 完整的软件 CFI（例如 LLVM`-fsanitize=cfi`)：~1% 开销，适用于无需 CET 的 x86/Arm。 

软件中的 IBT：没有等同的快速软件。 由于位图查找，CFG (Windows) 每次间接调用的成本约为 1-2%。 铿锵的`-fsanitize=cfi-icall`类层次结构感知 CFI 约为 1%，但仅适用于 C++ 虚拟调用。 

Net：在逐周期基准测试中，硬件 CET 成本实际上为零； 同等软件的成本为 1-5%。 CET 令人兴奋的原因是*开销现在是负数*（实际上是免费的）。 

## §6 Mochi 适配说明

 与 PAC/BTI 故事一样，vm3-classic（字节码解释器）在用户程序范围内不需要影子堆栈：Mochi 用户无法以任何方式将返回地址粉碎到 Mochi 运行时中。 解释器调度循环是唯一的`RET`用户字节码进行交互，Mochi 返回值不会触及 C 级堆栈。 

vm3jit 则不同。 一旦 Mochi 功能降低到本机 x86-64 / AArch64：

 - 每个 JIT 函数的序言应该是 **CET 兼容**：`ENDBR64`作为第一条指令（对于 x86-64 构建），标准`CALL`/`RET`序列（因此 SHSTK 透明地应用），没有混淆 SHSTK 的手动堆栈指针技巧。 
- vm3jit 代码缓存应通过分配`mprotect`这样影子堆栈就不会将其视为非 CET 兼容区域。 
- 解释器→JIT 蹦床和 JIT→解释器返回槽必须使用相同的调用约定，以便 SHSTK 的调用/返回簿记不会不同步。 

vm3 目前的不足之处：截至 2026 年 5 月，vm3 和 vm3jit 都没有排放`ENDBR64`在 x86-64 上的 JIT 函数条目中，并且运行时不是用`-fcf-protection=full`默认情况下（Go 工具链自 1.22 起提供部分支持）。 MEP-41 的最小间隙闭合器：

 1. 构建 Go-side mochi 二进制文件`-buildvcs=true -ldflags=-w -gcflags=-N -gcflags="-fcf-protection=full"`（或者等待 Go 默认启用）。 
2. JIT 发出`ENDBR64`(x86-64) /`BTI c`(AArch64) 作为每个 JIT 入口点的第一条指令。 
3、使用标准`CALL`/`RET`在 JIT 中（无手册`JMP`基于尾部调用解释器； 那些击败了SHSTK）。 

这根本不涉及单元布局（MEP-40）； 它纯粹是一种 JIT 代码生成规则。 参考：MEP-39（JIT）。 

## §7 MEP-41 设计的开放问题

 1. 从 1.23+ 开始，Go 的运行时与用户空间 SHSTK 配合良好吗？ Goroutine堆栈切换必须更新SSP； 如果Go的`runtime.cgocallback`路径错误处理 SSP，我们会得到虚假的`#CP`缺点。 
2. vm3jit 是否应该发出非标准返回（内联快速路径的尾调用作为跳转）？ 这些破坏了SHSTK； 我们可能需要一个`notrack`- 等同或放弃它们。 
3. 在没有 CET 的 x86-64 平台上（较旧的 AMD、Tiger-Lake 之前的 Intel），vm3jit 应该回退到软件影子调用堆栈，还是接受间隙？ 
4. Apple Silicon 没有 CET（它有 PAC - 请参阅文件 06）。 相同的 JIT 代码路径是否应该在可用的情况下使用 PAC，而在不可用的情况下则不使用 PAC，将它们视为两个不重叠的平台功能？ 
5. Synacktiv 2025 结果显示内核 SHSTK 仍然可绕过。 我们接受的 Mochi 威胁模型是否包括“主机内核可能有 SHSTK 绕过”，如果是，运行时会对此做什么（什么都不做？警报？中止？）？
