---
title: "libgccjit 作为 Mochi 的代码生成后端"
description: "GCC 作为共享库，由 Emacs 原生编译、GCC Rust、GDC、Cython 使用。"
tags: ["native-codegen", "backends"]
weight: 50
date: 2026-05-18T18:07:50+07:00
---

## §1 出处
 - 文档：https://gcc.gnu.org/onlinedocs/jit/
 - 来源：在 GCC 树中，https://gcc.gnu.org/git/?p=gcc.git;a=tree;f=gcc/jit
 - 作者：David Malcolm（红帽），红帽编译器团队的持续贡献。 
- 初始论文：David Malcolm，“libgccjit：GCC 支持的嵌入式代码生成库”，GCC Cauldron 2014（幻灯片位于 https://gcc.gnu.org/wiki/cauldron2014）。 
- Emacs 本机编译跟踪：https://www.gnu.org/software/emacs/manual/html_node/elisp/Native_002dCompilation-Functions.html
 - Andrea Corallo 的 gccemacs 文章：https://akrl.sdf.org/gccemacs.html

 ## §2 机制
 libgccjit 公开了一个 C API（带有 C++ 和 Python 绑定），允许调用者以编程方式构建 GCC GIMPLE 形状的 IR：类型、函数、块、RVALUE、LVALUE、调用、返回。 一旦 API 图构建完成，单个`gcc_jit_context_compile`（或者`gcc_jit_context_compile_to_file`) 调用驱动完整的 GCC 后端：GIMPLE → RTL → 寄存器分配器 → 指令选择 → ELF 发射。 “JIT”名称具有误导性； 它与 AOT 编译器即库同样有效。 

输出选项：
 - 内存中的机器代码，可调用为`void*`函数指针（JIT 模式）。 
- 目标文件（`.o`）。 
- 可执行。 
- 静态或动态库。 
- 汇编文本。 

优化级别与 GCC 匹配：`-O0`通过`-O3`,`-Ofast`,`-Os`。 在`-O3`libgccjit 生成的代码在质量上与`gcc -O3`在相同的输入上，因为它是相同的后端。 

## §3 目标覆盖范围（2026 年 5 月）
 libgccjit 继承了 GCC 15 附带的每个 GCC 后端：
 - x86_64 SysV+Win64、i386、x32。 
- AArch64 Linux、AArch64 Darwin（Apple Silicon，终于可以在 GCC 14+ 中使用）、AArch64 Windows 是部分的。 
- 具有矢量扩展的 RISC-V RV64GC 和 RV32。 
- ARM32、PowerPC（LE 和 BE）、s390x、SPARC、MIPS、m68k、SH、IA-64、RX、RL78、AVR、MSP430、Xtensa、LoongArch、Nios II。 
- GCC 中没有 Wasm 后端。 为此，请使用 emscripten 或 wasi-sdk（基于 clang）。 

对象格式：ELF 原生； MinGW 上的 COFF； Apple 目标上的 Mach-O（Apple Silicon 支持需要 GCC 14+）。 

DWARF：完整的 DWARF 5 支持，与 GCC 相同。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Emacs 本机编译**（自 Emacs 28 起，自 29 起默认）：每个本机编译`.eln`Emacs 安装中的文件是由 libgccjit 生成的。 大多数现代 Emacs 发行版（Debian、Fedora、Arch、Homebrew）默认提供原生编译。 2025-2026 年的痛点仍然主要是 macOS Homebrew 路径配置 (https://blog.roberthallam.org/2026/01/fixed-error-invoking-gcc-driver-brew-macos/)。 
- **GCC Rust** (`gccrs`)：GCC 树中的早期 Rust 前端； 使用 libgccjit 的 IR 构建器。 
- **GDC**：GCC 中的 D 前端，共享相同的后端基础设施。 
- **Cython**：可选的 libgccjit 后端，用于编译时代码发射。 
- **PostgreSQL JIT**：实际上使用 LLVM，而不是 libgccjit，但它是最接近的类似物。 

维护工作稳定（David Malcolm 加上 GCC 发布节奏：GCC 15 于 2025 年 4 月发布）。 许可证是 GPL v3，带有 GCC 运行时库例外。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：libgccjit.so 很大，约为 80-150 MB，具体取决于启用的目标以及是否链接了 LTO/Polly 等效项。 
- **构建复杂性**：GCC 必须使用`--enable-languages=jit --enable-host-shared`。 大多数发行版都附带一个`libgccjit-15-dev`包裹。 对于 Mochi，我们将通过 cgo 进行链接。 没有 Go 绑定； 我们会编写自己的薄包装器。 
- **许可证**：**GPL v3，带有运行时库例外**。 对于许多宿主语言来说，这是一个破坏性的因素。 运行时库异常明确允许在任何许可证下重新分发已编译的程序，但**编译器二进制文件本身（Mochi 工具）将受 GPL v3 约束，因为它链接 libgccjit**。 对于 Mochi（目前是宽松许可证），这意味着要么对该工具进行双重许可，在单独的进程中隔离 libgccjit，要么拒绝该后端。 
- **交叉编译**：每个主机三元组每个目标三元组一个 libgccjit。 不像 LLVM/Cranelift 那样友好。 发行版软件包通常仅提供本机软件包； cross-libgccjit 需要自定义 GCC 构建。 
- **调试**：完全 DWARF，非常好。 
- **运行时启动**：几百毫秒构建一个`gcc_jit_context`; 编译本身是 GCC 级的慢`-O2`+。 

## §6 Mochi 适配说明
 来自compiler3 IR的映射（`/Users/apple/github/mochilang/mochi/compiler3/ir`）到 libgccjit 的 API 很简单但很冗长：每个 Mochi 函数都变成一个`gcc_jit_function`，每个基本块变成`gcc_jit_block`，每个操作变成一个序列`gcc_jit_block_add_assignment`/`add_eval`/`end_with_*`来电。 代价是 C API 人体工程学：通过 cgo 中的不透明指针构建 IR 比发出文本 (QBE) 或构建 Rust 箱子 (Cranelift) 麻烦得多。 

受影响的现有 Mochi 文件：新的`compiler3/emit/gccjit`包下加一个cgo桥`runtime/jit/gccjit/`。 vm3 类型的 Cell 形状将编译为`gcc_jit_type_get_int(ctx, 8, 0)`聚合体。 

## §7 MEP-42 的开放问题
 - **GPL 蔓延**：许可答案主导着其他一切。 如果 Mochi 必须保持许可（Apache 2.0 / MIT），libgccjit 将不再作为进程内后端。 进程外调用（子进程`gcc -x ir`）是一种解决方法，但失去了 JIT 故事。 
- **仅 AOT 是可行的**：如果我们仅在构建时使用 libgccjit（Mochi 编译器调用它，发出目标文件，从不在运行时传送 libgccjit），那么传染问题要小得多（一些解释仍然标记构建工具本身）。 
- **无 Wasm**：与 MIR/QBE 相同的差距。 Wasm 需要一条单独的路径。 
- **为什么选择这个而不是 LLVM？** 只有一个原因：在少数工作负载（主要是 Fortran、AArch64 上的某些整数循环）上，GCC 生成的代码明显比 LLVM 更好。 对于像 Mochi 这样的年轻语言来说，5-10% 的增长并不值得许可和二进制大小的成本。 
- **Emacs 先例**：Emacs 在 libgccjit 方面的成功表明该路径适用于 GPL 主机。 Mochi 今天不是 GPL。
