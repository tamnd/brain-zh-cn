---
title: "JavaScriptCore 基线 JIT"
description: "Apple WebKit 的原始模板式基线编译器、动态语言运行时间最长的生产基线 JIT 以及每个现代四层 VM 的设计模板。"
tags: ["native-codegen", "naive"]
weight: 20
date: 2026-05-18T18:03:33+07:00
---

## §1 出处

 - 项目：JavaScriptCore (JSC)，Apple WebKit/Safari 中的 JavaScript 引擎。 
- 记录架构师：Filip Pizlo（Apple），Gavin Barraclough、Geoffrey Garen、Saam Barati 等人的贡献。 
- 起源：~2008 年（“SquirrelFish Extreme”/“Nitro”公告），此后不断发展。 
- 权威文章：
 - Filip Pizlo，“JavaScriptCore 中的推测”(https://webkit.org/blog/10308/speculation-in-javascriptcore/)，2020 年。 
- Pizlo DLS/VMIL 2017 幻灯片，“JavaScriptCore 虚拟机”(http://www.filpizlo.com/slides/pizlo-dls2017-vmil2017-jscvm-slides.pdf)。 
- Saelo (Samuel Gross)，“JavaScriptCore 内部结构第二部分：LLInt 和基线 JIT”(https://zon8.re/posts/jsc-internals-part2-the-llint-and-baseline-jit/)。 
- WebKit 文档，“JavaScriptCore 深入研究”(https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html)。 
- 源代码：WebKit树下`Source/JavaScriptCore/jit/`。 

## §2 技术/贡献

 JSC 开创了四层策略，此后基本上每个动态语言虚拟机都效仿了这一策略：

 1. **LLInt**（Low Level Interpreter，2012，Pizlo）：用“offlineasm”编写的字节码解释器，一个可编译为 x86-64、arm64、riscv 或纯 C 的可移植程序集。每个处理程序都经过手动调整，以与下一层共享 JIT 调用约定。 
2. **基线 JIT**：在约 100 次语句执行或约 6 次函数调用后触发。 模板为每个字节码操作发出一个固定的本机序列。 无寄存器分配器。 与 LLInt 相同的调用约定，因此跨层 OSR 是免费的。 
3. **DFG JIT**（数据流图）：触发大约 60 次调用或 1000 次循环迭代。 构建 CPS 风格的 IR、运行推测、进行寄存器分配、死代码消除、稀疏条件常量属性。 推测分析类型并在错误时通过 OSR 进行修复。 
4. **FTL JIT**（Faster Than Light）：仅适用于最热门的代码（数千次调用）。 最初由 LLVM 支持（2014 年），2016 年被 **B3**（Bare Bones Backend）取代，这是一种内部编译器，运行速度比 LLVM 快约 5 倍，同时生成类似的代码。 

**基线 JIT** 是这里的重点。 它会针对每个字节码发出一个简短的本机序列：
 - 内联缓存 (IC) 插槽：小型可修补代码区域，以慢速路径调用开始，并在第一次命中时重写为快速路径。 
- 捕获观察到的类型的分析标头，写入`ValueProfile`结构。 
- 与 LLInt 共享固定寄存器约定，因此堆栈帧是层间兼容的。 

Pizlo 量化了成本比率：DFG 花费的时间约为 Baseline 的 4 倍，FTL 花费的时间约为 DFG 的 6 倍。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 消除了 LLInt 的调度开销（根据 WebKit 测量，热操作大约占 LLInt 运行时间的 75%）。 
- IC 插槽是秘密武器：它们使多态属性访问几乎与静态调度一样快。 
- 配置文件收集几乎不需要任何成本，因为它是内联写入发出的代码中的。 
- 分层成本是有限的：单个基线编译的成本大致与在 LLInt 中运行一次函数的成本相同。 

**失败：**
 - 生成大代码：每个 IC 插槽即使在未使用时也会被分配。 
- 没有寄存器生命周期跟踪，因此值不断地通过帧反弹。 
- 如果上面没有 DFG，Baseline 仅比 LLInt 快约 2 倍。 四层故事才是真正的胜利。 

## §4 状态（2026 年 5 月）

 - 仍然是 Safari 和每个 iOS/macOS JS 引擎的基础。 
- Pizlo 的博客和 WebKit 文档仍然是规范的文章； 目前还没有出现替代架构。 
- 四层模式由 V8（LLInt 等效 Ignition、Baseline = Sparkplug、中层 = Maglev、顶层 = TurboFan）批量复制，部分由 SpiderMonkey（解释器 + Baseline + WarpMonkey）复制。 
- B3（FTL 的后端）启发了 Cranelift 从优化过程中分割 vcode/MachInst。 

## §5 Mochi 的工程成本

 JSC 的基线 JIT 的工作量明显多于 Sparkplug，因为：

 - 内联缓存需要运行时修补基础设施（mprotect、指令缓存刷新、原子修补站点重写）。 
- 分析工具需要每个调用站点`ValueProfile`记录。 
- 无红外线模板发射器是最简单的部分； IC机械是最难的部分。 

JSC 风格 Mochi 基准的估计成本：
 - 4 周：汇编器 + 每个操作模板骨架（仅限 x86-64）。 
- 4 周：内联缓存框架（可修补存根、未命中处理程序、重新修补逻辑）。 
- 3 周：价值档案收集和分层触发管道。 
- 每增加一个 ISA 需要 4 周。 

这对于 MEP-42 第 1 阶段来说太昂贵了。更好的策略：首先运送 Sparkplug 式（无 IC），然后在 MEP-43 或 MEP-44 中添加 IC。 

## §6 Mochi 适配说明

 -`runtime/vm3/op.go`：Mochi 中的每操作处理程序已经对慢路径逻辑进行了编码。 我们可以将它们重新用作 IC 未命中处理程序。 
-`runtime/vm3/cell.go`：Mochi 单元已经是静态类型的（compiler3 有类型信息），所以我们不需要 JSC 使用的完整类型反馈 IC 机器。 大多数 Mochi 站点在编译时都是单态的。 
-`compiler3/ir/`：提供静态类型信息，让我们完全跳过 JSC 风格的推测。 这是一个重大的简化。 
-`runtime/vm3/memory.go`：对于可修补的代码区域，我们需要一个与类型化单元区域不同的可执行区域。 

Mochi 的一大收获：因为 Mochi 是静态类型的，所以我们“免费”获得了 JSC 推测的胜利，而无需 OSR/deopt 机制。 这意味着 Mochi 可以完全跳过 DFG 层，并在必要时直接从基线进入适当优化的层。 

## §7 MEP-42 的开放问题

 - 我们到底需要内联缓存吗？ 除了一流的函数分派之外，静态类型可能使它们变得不必要。 
- IC 粒度是多少？ 每个呼叫站点？ 每个方法查找？ 每个调度表？ 
- 代码缓存管理：当函数在更高层重新编译时，我们如何回收基线代码？ 
- Mochi 应该采用 JSC 的离线asm 风格的便携式解释器，还是留在纯 Go 的 vm3 解释器中？ 
- 分析开销：我们可以在发出的代码中投入多少资金？ 

## §8 参考文献

 - WebKit 博客，“JavaScriptCore 中的推测”(https://webkit.org/blog/10308/speculation-in-javascriptcore/)。 
- WebKit 博客，“WebKit FTL JIT 简介”(https://webkit.org/blog/3362/introducing-the-webkit-ftl-jit/)。 
- Pizlo，DLS/VMIL 2017 幻灯片 (http://www.filpizlo.com/slides/pizlo-dls2017-vamil2017-jscvm-slides.pdf)。 
- Saelo，“JSC 内部结构第二部分”(https://zon8.re/posts/jsc-internals-part2-the-llint-and-baseline-jit/)。 
- WebKit 深入研究，“JavaScriptCore”(https://docs.webkit.org/Deep%20Dive/JSC/JavaScriptCore.html)。
