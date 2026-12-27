---
title: "LLVM 作为 Mochi 的代码生成后端"
description: "主力 SSA 基础设施，版本 20 时代，针对 MEP-42 进行了评估。"
tags: ["native-codegen", "backends"]
weight: 10
date: 2026-05-18T18:04:37+07:00
---

## §1 出处
 - 项目主页：https://llvm.org/
 - 来源：https://github.com/llvm/llvm-project
 - 发行说明（当前主干）：https://llvm.org/docs/ReleaseNotes.html
 - LLVM 20.1.0 标记为 2025 年 3 月 10 日（Fedora 跟踪：https://fedoraproject.org/wiki/Changes/LLVM-20）
 - LLVM 20.X 里程碑跟踪器：https://github.com/llvm/llvm-project/milestone/26
 - 原始论文：Chris Lattner 和 Vikram Adve，“LLVM：终身程序分析和转换的编译框架”，CGO 2004。 
- Go 绑定（社区）：https://github.com/tinygo-org/go-llvm
 - Pure-Go IR 构建器（无 cgo）：https://github.com/llir/llvm

 ## §2 机制
 LLVM 使用类型化、SSA、三地址中间表示 (LLVM IR)，并通过长管道将其降低为机器代码：IR 级转换（mem2reg、内联、GVN、LICM、循环矢量化）、目标无关的 SelectionDAG 或 GlobalISel 指令选择器、寄存器分配器（贪婪地使用 PBQP 回退）、序言/尾声插入和特定于目标的程序集发射。 输出可以是汇编文本、目标文件（通过集成汇编器）或通过 OrcJIT/MCJIT 的内存中机器代码。 

IR 采用双重编码：人类可读`.ll`文本和紧凑`.bc`位码。 两者都是往返无损。 一个典型的嵌入式用例写道`.bc`，将其交给`opt -O2`加`llc`，并与系统链接器链接（`ld`,`lld`,`link.exe`）。 对于 JIT，OrcJIT v2 是受支持的进程内编译器。 

MLIR（单独涵盖`09_mlir.md`) 位于 LLVM IR 之上，并且可以低于它； LLVM IR 仍然是对象发射的通用语言。 

## §3 目标覆盖范围（2026 年 5 月）
 LLVM 20 具有稳定的生产后端，用于：
 - x86_64 SysV（Linux、macOS、FreeBSD、BSD）和 x86_64 Win64。 
- macOS (Apple Silicon)、Linux、ARM 上的 Windows 上的 AArch64。 
- RISC-V RV32I/RV64GC 包括矢量扩展，稳定多年。 
- WebAssembly（wasm32 和 wasm64）具有完整的 SIMD 和引用类型支持。 
- Arm32、PowerPC LE、MIPS（维护中）、SystemZ、SPARC、Hexagon、AMDGPU、NVPTX、BPF。 

对象格式：ELF、Mach-O、COFF/PE、XCOFF、Wasm。 DWARF 5 是非 Windows 目标上的默认调试格式； Windows 上的 CodeView。 

20.x 中的实验性：LoongArch 现已稳定，M68k 仍处于实验性状态，Xtensa 后端处于主线。 Intel 在 2025 年中期规范更改后重写了 AVX10 支持 (https://www.phoronix.com/linux/LLVM)。 

## §4 制作/语言采用状态（2026 年 5 月）
 LLVM IR 是新静态类型语言的事实上的目标：Rust（主要后端）、Swift、Julia、Crystal、Nim（可选与其 C 后端一起）、Pony、Odin、Mojo（通过 MLIR，然后是 LLVM）和 Zig（用于发布版本，而 Debug 现在默认为 Ziglang.org/devlog/2025/）。 它还仍然是 clang、flang 和大多数生产 C/C++ 工具链的汇编程序驱动程序。 

LLVM 每六个月削减一次主要版本。 数百家企业和学术贡献者（Apple、Google、Intel、AMD、ARM、Sony、AdaCore、Nvidia、Modular）的积极维护是健康的。 

性能：LLVM`-O2`/`-O3`是与其他所有后端进行比较的参考点。 权衡是众所周知的：非常长的编译时间和数百MB的工具链。 

## §5 Mochi 的工程成本
 - **二进制足迹**：静态`libLLVM-20.a`未剥离的大小约为 1.2 GB； 共享的`.so/.dylib`大小为 100-200 MB，具体取决于启用的目标。 最小的 AArch64+x86_64+RISC-V 构建可缩减至 60-80 MB。 Cranelift、MIR 和 QBE 的尺寸缩小了 10 倍到 100 倍。 
- **构建复杂性**：对于 Go 托管的编译器，两个现实的集成路径是：
 1. **cgo 与 go-llvm** (https://pkg.go.dev/tinygo.org/x/go-llvm)：使用 TinyGo 主动维护的 C-API 绑定。 构建标签选择 LLVM 14 到 20。需要在构建机器上安装 libLLVM 以及每个目标的交叉编译工具链。 单一维护者关注 https://discourse.llvm.org/t/go-llvm-bindings-choice-for-language-development/84592。 
2. **Pure-Go llir/llvm** (https://github.com/llir/llvm) 仅发出 LLVM IR 文本； 然后你就掏钱去`llc`或者`opt`。 没有 cgo，没有本机构建。 成本是外部的`llc`运行时的依赖关系，与 Zig 0.16 计划的形状相同（“发出位码，让用户单独运行 llc”，https://github.com/ziglang/zig/issues/16270）。 
- **许可证**：带有 LLVM 例外的 Apache 2.0，与 Mochi 的宽松许可证兼容。 
- **交叉编译**：一流。 单个 LLVM 构建可以针对每个受支持的三元组； 没有每个主机的工具链。 
- **调试**：完整的 DWARF 5 和 CodeView，在 gdb/lldb/WinDbg 中进行源代码级调试。 
- **运行时启动成本**：AOT 路径的运行时成本为零。 JIT 路径为每个 OrcJIT 引擎支付多毫秒的启动时间，加上每个编译函数约 50-500 毫秒的费用`-O0`, 秒`-O2`。 

## §6 Mochi 适配说明
 vm3 寄存器文件（三组类型化寄存器）和类型化竞技场分配器`/Users/apple/github/mochilang/mochi/runtime/vm3/arenas.go`干净地映射到 LLVM IR：每个类型化寄存器变成一个 SSA 值，每个 arena Cell 变成一个`i64`/`{i8*, i64}`聚合，以及现有的操作调度`/Users/apple/github/mochilang/mochi/runtime/vm3/op.go`成为每操作 IR 模板。 IR下的compiler3`/Users/apple/github/mochilang/mochi/compiler3/ir`已经是 SSA 风格的，所以降低通行证将位于旁边`/Users/apple/github/mochilang/mochi/compiler3/emit`。 对于第一阶段，最简单的途径是发出文本`.ll`从一个新的`compiler3/emit/llvmir`打包并脱壳到系统中`llc`; 这样可以避免 cgo 并匹配 Zig 行进方向。 

## §7 MEP-42 的开放问题
 - **Cgo 与否？** 采用`go-llvm`在每个 Mochi 构建主机上引入了 C 工具链依赖项，这与 Mochi 当前的“纯 Go，无原生依赖”立场相冲突（`/Users/apple/github/mochilang/mochi`今天外面没有cgo`runtime/tcc/Makefile`）。 发射`.ll`文本和炮击`llc`保持 Mochi 的可移植性，但将发行版二进制文件与已安装的 LLVM 联系起来。 
- **要固定哪个 LLVM 版本？** 第 1 阶段固定到 LLVM 20 LTS； 一旦 AVX10.2 流失稳定下来，请跟踪 LLVM 21/22。 
- **首先是 JIT 还是 AOT？** AOT 通过`llc`是明显的第一阶段； OrcJIT 进程内需要 cgo 并将运行时间膨胀到数百 MB，这与 vm3 极简设计相冲突。 
- **这会将 vm3 留在哪里？** 即使使用 LLVM AOT，vm3 解释器仍然作为开发/REPL 后端，镜像 Julia（用于快速迭代的解释器，用于热代码的 LLVM JIT）。 
- **MLIR 或直接 LLVM IR？** MLIR 增加了另一个主要依赖性和另一个学习曲线； 对于像 Mochi 这样的简单命令式语言，直接 IR 路线就足够了，直到 GPU 或加速器目标成为目标。
