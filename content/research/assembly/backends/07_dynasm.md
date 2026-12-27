---
title: "DynASM 作为 Mochi 的代码生成后端"
description: "Mike Pall 的预处理器驱动的汇编器，具有运行时修补功能； LuaJIT 的秘密武器。"
tags: ["native-codegen", "backends"]
weight: 70
date: 2026-05-18T18:07:50+07:00
---

## §1 出处
 - 项目主页：https://luajit.org/dynasm.html
 - 功能：https://luajit.org/dynasm_features.html
 - LuaJIT 树中的源代码：https://github.com/LuaJIT/LuaJIT/tree/v2.1/dynasm
 - ARM64模块：https://github.com/LuaJIT/LuaJIT/blob/v2.1/dynasm/dasm_arm64.lua
 - 非官方文档：https://corsix.github.io/dynasm-doc/
 - MoarVM 分支：https://github.com/MoarVM/dynasm
 - 作者：Mike Pall (LuaJIT)。 版权所有 2005-2025 Mike Pall，麻省理工学院许可。 
- 最初是为 LuaJIT 1 开发的，保留作为 LuaJIT 2 手写解释器的构建时工具。 

## §2 机制
 DynASM 是一个两阶段系统：
 1. **预处理时间**：一个Lua脚本（`dynasm.lua`）读取嵌入的 C 源文件`|`-前缀装配线。 该脚本将程序集替换为小型运行时编码器中的 C 调用，从而生成正常的`.c`文件。 
2. **运行时**：编码器（`dasm_x86.h`,`dasm_arm64.h`等）将机器字节发送到缓冲区中。 该组件可能包含“孔”（`->label`,`=>dynlabel`、文字占位符）通过运行时 API 调用填充。 

该模型从根本上来说是“嵌入 C 中的汇编程序”：您在 C 函数中编写具有完整助记符丰富性的实际汇编程序。 宏和 DSL 功能处理寄存器参数化。 这更接近于编写汇编程序而不是编写 IR。 

没有指令选择，没有寄存器分配器，没有优化过程。 程序员做出每个代码生成的决定。 运行时成本本质上是`memcpy`加上一些补丁操作。 

## §3 目标覆盖范围（2026 年 5 月）
 根据 https://luajit.org/dynasm_features.html 和 LuaJIT v2.1 树：
 - x86 和 x86_64：生产质量，原始目标。 
- ARM（32 位）：生产质量。 
- ARM64（AArch64）：量产品质，模块于2021年稳定（`Mike Pall, 2005-2025`）。 
- PowerPC（32 和 64）：生产质量。 
- MIPS（32 和 64，大端和小端）：生产质量。 
- 截至 2026 年 5 月，上游 LuaJIT 树中没有 RISC-V 模块。存在多个第三方 RV64 分支，但尚未合并。 
- 没有瓦斯姆。 

对象格式：DynASM 不生成对象文件。 输出是内存中的字节； 嵌入应用程序处理链接、可执行内存映射和 ABI。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **LuaJIT 2.x** (https://luajit.org)：解释器循环是一个巨大的 DynASM 编写的汇编文件。 跟踪 JIT 在运行时**不**使用 DynASM； 它有自己的后端。 
- **MoarVM**（Raku/Perl 6 VM）：使用 DynASM 进行 JIT。 自 2014 年左右以来，https://github.com/MoarVM/dynasm 上的分叉就没有与上游重新同步（根据版权标题），这表明最近的活动有限。 
- **OpenResty**：附带 LuaJIT，因此依赖于 DynASM 传递。 
- **各种学术项目**：DynASM 是“周末编写 JIT”教程的流行教学选择。 

维护：DynASM 上游跟踪 LuaJIT，由 Mike Pall 单独维护。 LuaJIT 的提交节奏在 2010 年代末有所放缓，但随后又恢复了。 ARM64 模块自 2021 年以来一直稳定，仅进行了少量更新。 

许可证：麻省理工学院。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：编码器标头编译为每个架构的几 KB C 语言。 总运行时重量可以忽略不计。 
- **构建复杂性**：Mochi 在构建时需要 Lua 解释器（Lua 5.1 / LuaJIT）才能运行`dynasm.lua`超过装配模板。 输出是普通的 C，然后用主机 C 编译器进行编译。 对于 Go 托管的 Mochi，这意味着我们将引入 Lua 和 cgo 作为构建先决条件，以及我们手动编写的每个架构的程序集源文件。 
- **许可证**：麻省理工学院。 
- **交叉编译**：每个目标都需要自己的汇编源文件。 没有共享 IR。 添加目标=添加新目标`.c`带有新助记符的文件。 
- **调试**：我们控制装配，因此我们控制线表。 DWARF 由我们来发射。 
- **运行时启动**：零。 函数编译是微秒。 

## §6 Mochi 适配说明
 DynASM **不是 LLVM/QBE/Cranelift 意义上的后端**； 它是一个汇编器。 对 Mochi 采用它意味着为每个目标架构的每个 vm3 操作手写降低，这正是 Mochi 现有的模型`runtime/jit/vm2jit/lower_amd64.go`已经遵循（使用 golang-asm）。 战胜 golang-asm 的优势在于**汇编语法看起来像真正的汇编**而不是 Go 方法调用，以及更丰富的宏/模板支持。 

实际适用：Mochi 本身无法使用 DynASM，因为它在构建时需要 Lua 和 C 编译工具链。 最接近的纯 Go 类似物是`runtime/jit/tmpljit/`（模板 JIT）已存在于树中。 

如果我们特别想要 DynASM，集成将取代`runtime/jit/vm2jit/lower_amd64.go`和`lower_arm64.go`和`.dasc`(DynASM) 文件编译为 C 并链接到`runtime/jit/vm2jit-native/`cgo 包。 

## §7 MEP-42 的开放问题
 - **“嵌入式汇编器”模型是否比 golang-asm 更好？** 就可读性而言可能是的，但不足以证明 Lua 构建依赖的合理性。 
- **没有 RISC-V**：存在第三方补丁，但没有官方补丁。 Mochi 需要贡献一个端口或使用 RISC-V 上的另一个后端。 
- **构建时的 Cgo 和 Lua**：严重的依赖扩展。 Mochi 今天的构建与`go build`。 DynASM 之后需要`make + lua + clang + go`。 
- **单独维护者（Mike Pall）**：与 QBE 相同的总线因素关注点。 
- **结论**：DynASM 在技术上非常出色，但与 QBE 或复制和补丁相比，Mochi 在架构上落后了一步。 作为“如何编写干净的嵌入式汇编程序”的参考，而不是作为真正的第一阶段候选者，很有用。
