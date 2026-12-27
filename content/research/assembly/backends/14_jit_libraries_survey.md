---
title: "Mochi 的托管 JIT/AOT 库调查"
description: "超越 LLVM/Cranelift/MIR/QBE 的“荣誉奖”。"
tags: ["native-codegen", "backends"]
weight: 140
date: 2026-05-18T18:13:12+07:00
---

## §1 出处
 - **AsmJit**：https://asmjit.com/，https://github.com/asmjit
 - **Xbyak**：https://github.com/herumi/xbyak
 - **Keystone**：https://www.keystone-engine.org/，https://github.com/keystone-engine/keystone（Capstone 的兄弟，https://www.capstone-engine.org/）
 - **Capstone**：https://www.capstone-engine.org/（反汇编程序，而不是代码生成器；与往返测试相关）
 - **distorm3**：https://github.com/gdabah/distorm
 - **Iced (Rust/.NET)**：https://github.com/icedland/iced
 - **Zydis**：https://github.com/zyantific/zydis
 - **zasm**：https://github.com/zyantific/zasm
 - **libgccjit**：单独涵盖`05_libgccjit.md`。 

## §2 机制 + §3 目标覆盖范围 + §4 采用 + §5 工程成本（每个库合并）

 ### AsmJit（C++，x86_64 / AArch64）
 具有两层的轻量级 C++ JIT 汇编器：低级`Assembler`API（您编写操作码）和高级`Compiler`具有可选寄存器分配器的 API。 编译时类型安全。 目标为 x86、x86_64、AArch64。 由 Blender 的几何节点、各种贸易公司内部 JIT、VirtualMachineGarbageCollector 实验使用。 项目标语指出“没有资金就无法维护或开发”（https://asmjit.com/），因此其长期势头尚不确定。 阿帕奇2.0。 对于 Mochi：需要 cgo 到 C++ 包装器，与 Cranelift 类似的桥接成本。 如果我们想要一个按需寄存器分配器而不需要完整的 Cranelift/LLVM 权重，那么很有用。 

### Xbyak（C++，x86 / x86_64）
 Herumi Mitsunari 的纯头文件 C++ JIT 汇编器。 支持完整的 x86_64 指令集，包括 AVX-512、AVX10.2、APX（2024-2025 年末添加）。 由 Intel oneDNN 和各种深度学习内核库使用（因为 Xbyak 的 AVX 覆盖范围是同类最佳的）。 这个名字来自日语“开辟”（“kaibyaku”，“创造”）。 最近的变化：更严格的 disp32 检查、远跳转支持、无异常模式、可选`mmap`基于分配器（https://github.com/herumi/xbyak）。 BSD-3 条款。 对于 Mochi：x86_64 本身是不可能的； 与单独的 AArch64 汇编器配对。 需要 Cgo 桥接。 

### Keystone（C/C++，所有架构均来自 LLVM）
 Capstone 作者的汇编器对应项。 将汇编助记符放入字符串中，返回机器字节。 针对 Capstone 反汇编的每个架构：x86、x86_64、ARM、AArch64、MIPS、PowerPC、SPARC、SystemZ、Hexagon。 2016年以来保持稳定； 维护速度已经放缓（最后一个主要版本是 2018 年的 0.9.2，根据 GitHub 存储库，到 2023-2024 年会有间歇性补丁）。 作为“放入字符串程序集，取出字节”工具很有用。 对于 Mochi：让我们将每个架构的降低编写为汇编字符串，而不是 golang-asm 方法调用，但我们失去了编程结构。 许可证：GPL v2（与 Mochi 的 libgccjit 具有相同的注意事项）。 

### Capstone（C，反汇编程序）
 阮英琼 (Nguyen Anh Quynh) 的《Keystone》书挡。 一切使用的参考反汇编器`gdb`与恶意软件分析工具的集成。 对于 Mochi：不是代码生成库，但对于**往返测试**必不可少。 Mochi 采用的任何后端都应该在 CI 中发出的字节上运行 Capstone，以验证我们编写的反汇编内容是否符合我们的预期。 BSD-3 条款。 

### distorm3（C，反汇编程序）
 Gil Dabah 的旧版 x86/x86_64 反汇编程序。 在新项目中很大程度上被 Capstone 和 Zydis 取代，但仍在使用。 对于 Mochi：Capstone 的替代方案，专门用于 x86 上的往返测试。 

### 冰（Rust/.NET、x86 / x86_64）
 Wegner Norkow 的高保真 x86/x86_64 汇编器和反汇编器，用 Rust 和 C# 编写。 周期精确的指令编码、完整的 AVX-512 / APX 覆盖、具有二进制标识的完美往返。 由 ILSpy（反编译器）、各种 .NET 逆向工程工具和 Rust 端口（`iced-x86`) 被一些 Rust JIT 项目使用。 2025-2026 年期间积极维护。 Apache 2.0 / MIT 双。 对于 Mochi：Rust 箱是目前最完善的 x86_64 汇编器； 如果从 Go 使用，则需要 cgo 桥接。 

### Zydis + zasm（C/C++、x86 / x86_64）
 Florian Bernd 的现代 x86 反汇编程序 (Zydis) 加上汇编程序前端 (zasm)。 Zydis v4 是当前稳定的 API 版本，具有语义版本控制； v3 在 2025 年之前接收安全更新（https://github.com/zyantific/zydis）。 zasm 提供了 AsmJit 风格的接口和惯用的 C++ 包装器。 对于 Mochi：与 Xbyak 相同的 x86 上限。 

### libgccjit
 覆盖于`05_libgccjit.md`。 为了完整起见，链接到这里。 

## §6 Mochi 适配说明（合并）
 这些库本身都不是第一阶段 Mochi 后端候选者，因为：
 - 仅限 x86 的架构（Xbyak、Iced、Zydis/zasm）仅涵盖 Mochi 的三种优先架构之一。 
- 跨架构（AsmJit）仅覆盖 x86_64 + AArch64，缺少 RISC-V。 
- Keystone 涵盖了所有内容，但属于 GPL 并且不受维护。 

**这些人的收入来源**：
 - **Capstone** 属于 Mochi 的 CI 作为往返验证器。 我们通过 Capstone 反馈我们发出的字节（来自 golang-asm 或 copy-and-patch），并断言反汇编与源 IR 匹配。 这会立即捕获编码错误。 
- 如果 Mochi 以后想要比 golang-asm 提供的更高级别的 x86_64+AArch64 JIT，而无需支付 Cranelift 的采用成本，**AsmJit** 是最佳候选者。 Cgo 到一个小的 C++ 填充程序。 
- **Iced** 是 x86_64 编码保真度的黄金标准； 在调试 golang-asm 输出差异时可用作参考实现。 

具体受影响的文件：新的`runtime/jit/validate/capstone.go`（cgo 到 libcapstone）在测试中运行； 第一阶段没有其他任何事情。 

## §7 MEP-42 的开放问题
 - **CI 中的往返测试**：每个受支持的架构上的每个 Mochi 版本是否都需要基于 Capstone 的验证？ 这可以在发布之前捕获重新定位和编码错误。 
- **AsmJit 作为第 2 阶段步骤**：如果 golang-asm 被证明是有限制的（没有寄存器分配器，没有窥视孔），那么 AsmJit 是 x86_64+AArch64 成本最低的升级，而无需全力投入 Cranelift 或 LLVM。 
- **Keystone 的许可**：GPL v2 使 Keystone 无法用作 Mochi 中的链接依赖项。 仍然可以作为子进程运行。 
- **这些目标都不是 Wasm 或 RISC-V 跨架构**：确认 Mochi 的“所有四种 MEP-42 架构”覆盖范围不能来自此类别。 它来自 LLVM、Cranelift、QBE、MIR 或 C-as-target。 
- **结论**：有用的工具，而不是后端候选者。 对它们进行编目，在 CI 中对其进行验证，不要在它们上构建第一阶段堆栈。
