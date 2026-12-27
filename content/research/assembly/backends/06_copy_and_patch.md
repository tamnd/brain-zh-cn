---
title: "复制和修补作为 Mochi 的代码生成后端"
description: "来自 OOPSLA 2021 的基于模板的二进制拼接，现已在 CPython 3.13/3.14 中发布。"
tags: ["native-codegen", "backends"]
weight: 60
date: 2026-05-18T18:07:50+07:00
---

## §1 出处
 - 原始论文：Haoran Xu 和 Fredrik Kjolstad，“复制和修补编译：高级语言和字节码的快速编译算法”，**OOPSLA 2021**（PACMPL 第 5 卷第 136 条）。 注：任务简述为PLDI 2021； 该论文实际上是 OOPSLA 2021。 
- ACM：https://dl.acm.org/doi/10.1145/3485513
 - arXiv 预印本：https://arxiv.org/abs/2011.13127
 - 作者页面（Fredrik Kjolstad）：http://fredrikbk.com/copy-and-patch.html
 - 斯坦福演讲幻灯片：https://aha.stanford.edu/sites/g/files/sbiybj20066/files/media/file/aha_050621_xu_copy-and-patch.pdf
 - 维基百科摘要：https://en.wikipedia.org/wiki/Copy-and-patch
 - PEP 744（Python JIT）：https://peps.python.org/pep-0744/
 - LWN 后续（2025）：https://lwn.net/Articles/1029307/
 - 真正的Python文章：https://realpython.com/python313-free-threading-jit/
 - 后续研究：Deegen (OOPSLA 2026)、部分评估模板 (CGO 2026)、TPDE (CGO 2026)。 

## §2 机制
 编译器在构建时完成一次艰苦的工作：它采用一个微操作实现库（在 C 或 LLVM IR 中），使用 Clang+LLVM 将每个微操作实现编译成一个“模板”目标文件，其中重定位未填充。 在运行时，编译器会遍历输入字节码/AST，查找每个操作的模板，将机器字节复制到可写页面中，并使用具体地址、文字和跳转目标修补重定位漏洞。 结果是本机代码，而无需在运行时调用指令选择器、寄存器分配器或汇编器。 

主要特性：
 - **运行时无 IR**。 “编译器”是一个重定位表遍历器加上一个memcpy。 
- **无寄存器分配器**。 模板生成器（离线工具，在论文中被称为“MetaVar”）探索不同寄存器驻留模式的模板变体； 运行时会选择正确的变体。 
- **代码质量**在微基准测试中非常出色，因为每个模板都是由 Clang 生成的`-O2`。 跨模板优化（跨操作的持续传播等）是不可能的：这就是代价。 

论文中的数字：1666 个模板，35 KB 用于 Wasm 基线 JIT； 98,831 个模板，17.5 MB 用于高级类 C 语言编译器。 

## §3 目标覆盖范围（2026 年 5 月）
 复制和修补是一种 **技术**，而不是一个库，因此目标覆盖率等于“LLVM/Clang 可以为其生成目标文件的任何内容”。 具体发货：
 - CPython 的 JIT（Brandt Bucher 的实现，PEP 744）在 x86_64 Linux/Windows/macOS、AArch64 Linux/macOS、riscv64 Linux 上使用 Clang 构建模板。 Windows AArch64 和 Wasm 尚未在 CPython 的 JIT 中启用。 
- Wasm 基线层（本文的 WaJIT 原型）演示了 x86_64。 

模板生成步骤在构建时需要 Clang。 构建后，运行时需要零编译器依赖项（只需一个可执行内存分配器）。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **CPython 3.13**（2024 年 10 月）：实验性 JIT，在构建时选择加入`--enable-experimental-jit`。 适度的个位数百分比加速。 
- **CPython 3.14**（2025 年 10 月）：Windows 和 macOS 官方二进制文件中提供 JIT，**默认禁用**，启用`PYTHON_JIT=1`。 仍处于正式实验阶段； 不建议用于生产。 
- **CPython 3.15**（2026 年 5 月的 pre-alpha 版本）：专注于 JIT 内的堆栈展开和线程安全（根据 PEP 779，自由线程构建正逐渐成为默认版本）。 
- **微软 2025 年裁员**：微软在 PyCon US 2025 之前几天停止了对 Faster CPython 团队的资助 (https://lwn.net/Articles/1029307/)。 布赫和其他一些人继续这项工作，但势头受到了真正的打击。 
- **WaJIT 式原型**：研究社区继续探索该方法。 Deegen（Haoran Xu 的后续产品，OOPSLA 2026）是一个“支持 JIT 的动态语言 VM 生成器”。 
- JSC Baseline 和 V8 Sparkplug 的沿袭：这些是模板 JIT，但是手工编码的，而不是构建时提取的； 复制和修补是原则性的概括。 

许可：技术本身不受限制。 CPython 的实现已获得 PSF 许可； 该论文的 MetaVar 代码是斯坦福大学存储库中的 MIT。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：模板很小（约 10 KB 到几 MB）。 运行时不需要 LLVM、QBE、汇编器。 
- **构建复杂性**：Mochi 构建必须为每个受支持的（架构、操作系统）元组运行一次​​ Clang 才能生成模板。 我们需要一个小的 Python 或 Go 脚本来收集目标文件并发出模板表（`.go`文件与`[]byte`文字和重新定位元数据）。 
- **许可证**：技术免费； 构建时的 Clang 依赖项是 Apache 2.0。 
- **交叉编译**：我们为每个（架构、操作系统）目标预烘焙一个模板表并将其全部交付。 运行时交叉编译需要相关的模板表； 该技术本身与目标无关。 
- **调试**：弱。 每个模板的`.debug_line`范围很小，需要拼接； CPython 的 JIT 尚未解决这个问题。 
- **运行时启动**：零。 第一个函数的编译时间为微秒。 

## §6 Mochi 适配说明
 这**非常适合 vm3**。 Mochi 已经有一个类型化操作调度表`/Users/apple/github/mochilang/mochi/runtime/vm3/op.go`和一个类型化的单元格句柄布局`/Users/apple/github/mochilang/mochi/runtime/vm3/cell.go`。 每个 vm3 操作已经是一个相当于 C 语言的小函数。 复制和修补斜坡：
 1. 将每个 vm3 op 写为`__attribute__((preserve_none))`-ish C 函数（每个操作一个）到一个新的`runtime/vm3/stencils/`树。 
2. 在 Mochi 构建时，使用 Clang 为每个（arch、OS）目标编译每个操作，提取`.text`+ 重定位，作为 Go 字节文字嵌入到生成的源代码中。 
3. 更换`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/lower_amd64.go`和`lower_arm64.go`（目前使用 golang-asm 手写汇编）使用模板缝合器。 
4. 下的页面分配器`runtime/jit/vm2jit/page_*.go`已经就位了。 

现有的tieredjit（`runtime/jit/tieredjit`）和tracejit（`runtime/jit/tracejit`) 基础设施可以将模板发射作为其较低步骤。 这是一个比 golang-asm 质量更高的代码生成器，并且 **在运行时不需要 cgo**：Clang 仅在 Mochi 的发布版本期间运行。 

## §7 MEP-42 的开放问题
 - **跨操作优化差距**：复制和修补不能跨模板边界常量折叠。 对于 Mochi 可能的工作负载（混合动态类型代码），这与 Mochi 的 vm3 设计很好地匹配：每个操作已经是一个类型化原子。 
- **模板数量激增**：100k 模板（根据本文的高级案例）太多，无法手动管理。 对于具有约 200 个操作的 vm3 式固定操作集，我们远远低于这个数字。 
- **Clang 作为构建依赖项**：Mochi 版本需要在发布构建主机上使用 Clang。 可接受官方发布管道； 尴尬的`go get`-风格安装。 
- **Wasm 目标**：Wasm 不是复制和修补目标。 （Wasm 本身在引擎级别进行修补。）与`wasmtime compile`。 
- **热代码与冷代码**：复制和修补是基线层 JIT。 对于第 2 阶段，顶部的更高层优化器（LLVM、Cranelift）是自然的进展，完全反映了 CPython 的路线图。 
- **2025年资金冲击**：CPython的JIT失去了企业赞助商； 采用该技术的 Mochi 应该计划维护自己的模板工具，而不是依赖 PythonLabs。
