---
title: "C 作为 Mochi 的代码生成后端"
description: "最低认知负载路径：发出 C，让 GCC/Clang 完成剩下的工作。"
tags: ["native-codegen", "backends"]
weight: 100
date: 2026-05-18T18:11:03+07:00
---

## §1 出处
 - Nim 的 C 后端：https://nim-lang.org/docs/backends.html
 - Nim 编译器用户指南：https://nim-lang.org/docs/nimc.html
 - Vlang（V）：https://vlang.io/； V 编译器默认生成 C。 
- Hare 使用 QBE 而不是 C，因此它**不是**这里的示例。 Hare 的 c-cproc 亲戚`cproc`是一个 C 到 QBE 的编译器。 
- Cython：https://cython.org/
 - MicroPython 与 C 发射的 mpy-cross：https://github.com/micropython/micropython
 - 经典参考：Cooper 和 Torczon，“工程编译器”(EaC)，第 7 章和第 8 章以 C 为目标。 
- 早期著名的C后端：Eiffel（SmartEiffel）、Sather、Mercury、Vala、Genie、Haskell的老`-fvia-C`模式（GHC 7.x 后已弃用，转而使用 LLVM/NCG）。 

## §2 机制
 编译器生成一个（或多个）代表程序语义的 C 源文件。 主机系统 C 编译器（GCC、Clang、MSVC、TCC）处理预处理、优化、指令选择、寄存器分配、ABI、调试信息和链接。 

典型策略：
 - **每个源函数一个 C 函数**。 直接映射； 如果需要的话可以读取输出。 
- **Trampolined控制流**：将每个基本块变成一个标记语句； 使用`goto`用于任意控制流。 这就是 Nim 和 Vala 方法。 
- **为解释器计算的 goto**：快速切换调度习惯用法（`&&label`，GCC 特定）。 
- **setjmp/longjmp 用于例外**：可移植但速度慢。 
- **本机异常通过`__builtin_setjmp`或 libunwind**：更好，但针对每个编译器。 

对于垃圾收集语言，C 后端通常携带一个运行时库（它自己的 GC、调度程序等）以及向该运行时发出的 C 调用。 

## §3 目标覆盖范围（2026 年 5 月）
 **GCC、Clang、MSVC 或 TCC 支持的每个目标。** 这就是吸引力。 具体来说，Mochi 的 MEP-42 优先级列表：
 - x86_64 Linux/macOS/Windows：所有四个 C 编译器。 
- AArch64 Linux/macOS/Windows：GCC、Clang、MSVC。 
- RISC-V RV64GC Linux：GCC、Clang。 
- Wasm：Emscripten（基于 Clang）、wasi-sdk（基于 Clang）。 两者都生成 wasm32 模块。 
- 另外：每个嵌入式目标都带有 C 编译器（AVR、MSP430、PIC、ARM Cortex-M、RP2040、ESP32 等）。 这是该列表中任何其他后端都无法比拟的。 

对象格式：主机工具链生成的任何格式。 

DWARF：完整，来自 GCC/Clang。 MSVC 上的 PDB。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Nim**：提供 C、C++、Objective-C 和 JavaScript 后端。 C 是默认值。 用于 Status（加密货币）、Galois、NimSkull、各种游戏和系统商店的生产。 
- **V (Vlang)**：仅 C 后端。 活跃的社区，有争议的设计，但真正的采用。 
- **Cython**：为 Python 发出 C 语言； 在科学 Python 中无处不在。 
- **Crystal**：早期版本采用 C 语言支持； 切换到 LLVM。 还是说明性的。 
- **GHC**：有一个 C 后端（`-fvia-C`）； 被删除是因为 LLVM 和本机代码生成器在代码质量上超越了它。 
- **Vala / Genie**（GObject 生态系统）：发出 C。 
- **Haxe**：提供 C++ 后端（`hxcpp`），道德上相似。 
- **MicroPython mpy-cross**：AOT 的可选 C 发出路径。 
- **Eiffel / SmartEiffel**：经典； “自由埃菲尔”社区延续了这一传统。 
- **TXR Lisp** 和其他小语言。 

“C 作为目标”作为一项技术的维护并不是一个单一的项目； 这是一种民间传说图案。 用户拥有的每个 C 编译器都算作生态系统的一部分。 

性能：与 GCC`-O3`或铿锵`-O3`，生成的代码本质上是本机编译器质量。 惩罚纯粹是编译时的：C 编译器必须重新解析、重新类型检查并重新优化语言前端已经理解的内容。 

许可证：无阻碍（技术）。 Mochi 发出的 C 是 Mochi 选择许可的任何内容； 主机 C 编译器的许可证不会感染发出的代码（运行时库异常）。 

## §5 Mochi 的工程成本
 - **二进制足迹**：Mochi 添加**零**新依赖项； C 编译器是用户的责任。 
- **构建复杂性**：Mochi 发出`.c`文件和 shell 到`cc`。 没有cgo。 Mochi 构建时没有可链接的外部库。 
- **许可证**：不相关； C-as-target 是一种技术。 
- **交叉编译**：通过设置进行交叉编译`CC=aarch64-linux-gnu-gcc`（或者`zig cc -target ...`用于零安装黑客）。 Mochi 可以提供推荐的工具链矩阵。 
- **调试**：通过主机编译器完整的 DWARF/PDB。 源映射回 Mochi 源需要`#line`发出的 C 中的指令（Cython、Nim、Bison 等使用的标准技术）。 
- **运行时启动**：纯AOT； 运行时什么也没有。 

对于 Go 托管的 Mochi，这是列表中每个后端的**最低工程成本**。 没有外国金融机构。 没有cgo。 没有新的依赖项。 缺点是每个目标的编译速度以及与 Mochi 一起提供 C 编译器的尴尬。 

## §6 Mochi 适配说明
 麻糬已经有了`runtime/tcc/Makefile`（`/Users/apple/github/mochilang/mochi/runtime/tcc/Makefile`），建议事先考虑 TCC 集成。 一个`compiler3/emit/c`包将：
 1. 走compiler3 IR (`/Users/apple/github/mochilang/mochi/compiler3/ir`）。 
2. 每个 Mochi 函数发出一个 C 函数。 每个 vm3 操作`/Users/apple/github/mochilang/mochi/runtime/vm3/op.go`成为一个小的内联 C 函数或宏。 
3. 发出 vm3 类型的 Cell (`/Users/apple/github/mochilang/mochi/runtime/vm3/cell.go`）作为C`uint64_t`与辅助宏聚合。 
4. 发射`#line`保留麻糬源位置的指令。 
5. 掏钱去`cc`或者`zig cc`。 

vm3解释器本身本质上是一个用Go编写的C程序； 音译为 C 很简单。 内存管理挂钩将调用一个小型 libmochi 运行时（也用 C 编写，或从 Mochi 运行时子集编译）。 

## §7 MEP-42 的开放问题
 - **编译速度**：C 编译器很慢。 一个 10k 行 Mochi 程序会发出约 50k-100k 行 C 代码； 海湾合作委员会`-O2`可能需要几秒钟。 缓解措施：船舶`-O0`用于调试版本和`-O2`以便释放。 
- **哪个 C 编译器？** TCC 速度快，但生成的代码很差； GCC/Clang 很慢但是很优秀。 建议：在安装时检测，默认为存在的，记录 Clang 和 TCC 的权衡。 
- **Zig 作为便携式抄送**：`zig cc`(https://andrewkelley.me/post/zig-cc-powerful-drop-in-replacement-gcc-clang.html) 将 Clang 与开箱即用的每个目标的完整交叉编译工具链捆绑在一起。 单个 Zig 安装即可为每个三元组提供 Mochi 交叉编译。 非常值得考虑。 
- **没有 JIT 故事**：C-as-target 仅限于 AOT。 JIT 将使用单独的后端（现在是 golang-asm，稍后是复制和修补）。 
- **运行时大小**：Mochi 的运行时（GC、调度程序、stdlib）必须作为静态 C 库或与用户代码一起发出的 C 可用。 
- **结论**：C-as-target 是 AOT 的**默认第一阶段路径**，除非我们有充分的理由偏离。 它最大限度地提高了目标覆盖范围并最大限度地降低了 Mochi 端的复杂性。
