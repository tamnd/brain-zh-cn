---
title: "Wasm 基线编译器：Liftoff、RabaldrMonkey、Winch"
description: "跨三个独立实现的融合设计模式：每个操作码模板发射、具有惰性寄存器提升的虚拟操作数堆栈、无 IR、无全局优化。 “快速而简单”的 Wasm 代码生成的当前技术水平。"
tags: ["native-codegen", "naive"]
weight: 50
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - **V8 Liftoff**（Clemens Backes 等人），2018 年以上。 V8 博客：https://v8.dev/blog/liftoff。 来源：https://chromium.googlesource.com/v8/v8/+/refs/heads/master/src/wasm/baseline/liftoff-compiler.cc。 
- **SpiderMonkey RabaldrMonkey**（又名 sm-base，Lars T. Hansen 等人），2017 年以上。 来源在 mozilla-central`js/src/wasm/WasmBaselineCompile.cpp`。 
- **Wasmtime Winch**（字节码联盟，由 Shopify 的 Saul Cabrera 和 Chris Fallin 领导），2023 年以上。 RFC：https://github.com/bytecodealliance/rfcs/blob/main/accepted/wasmtime-baseline-compilation.md。 自述文件：https://github.com/bytecodealliance/wasmtime/blob/main/winch/README.md。 
- 比较研究：Ben L. Titzer，“到底是谁的基线编译器？” CGO 2024，https://dl.acm.org/doi/10.1109/CGO57630.2024.10444855，arXiv https://arxiv.org/pdf/2305.13241。 

## §2 技术/贡献

 Wasm 基线模式是：

 1. **按源顺序单次传递 Wasm 字节码**。 
2. **每个操作码模板**：每个`wasm::Op`发出固定的本机指令序列。 没有红外。 
3. **虚拟操作数堆栈**：编译器并不总是将值具体化到内存中的真实 Wasm 操作数堆栈中，而是保留一个抽象堆栈`(slot_kind, slot_value)`。 插槽类型有`Register(r)`,`Stack(off)`,`Constant(c)`,`Memory(ptr)`。 仅在使用时值才会移动到物理寄存器。 
4. **惰性溢出**：当寄存器用完时，将最近最少使用的虚拟槽溢出到固定的内存堆栈帧。 
5. **局部恒定传播**：如果操作数栈顶是`Constant(c)`， op 发射可以折叠它（`i32.add`常数变为`lea`有位移）。 

** Wasm 发出的代码的形状`i32.add`:**```
;; assume virtual stack = [..., Register(rax), Constant(0x10)]
;; native emit:
add eax, 0x10
;; virtual stack -> [..., Register(rax)]
```如果两个操作数都在寄存器中：```
add ecx, eax   ; or pick whichever is dst
```如果有一个溢出：```
mov ebx, [rbp - 16]
add eax, ebx
```Titzer 2024 认为这种“多寄存器分配”技巧（一个虚拟槽可以命名多个物理寄存器）是代码质量优于直接模板的关键。 

Wasm 基线编译器不需要类型反馈，因为 Wasm 已经是静态类型的。 他们不需要 IC 插槽，因为 Wasm MVP 中没有动态调度。 这就是为什么它们比 JS 基线小。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 编译速度：每秒数十MB机器代码。 Liftoff 在几秒钟内编译了 39.5 MB 的 Wasm，而 TurboFan 则需要 30 秒以上。 
- 代码质量：比优化层慢约 1.1 倍到 1.5 倍（Sightglass 基准测试，根据字节码联盟 RFC），编译速度快 15-20 倍。 
- 可预测：输入大小呈线性，超线性通道毫不奇怪。 
- 流友好：Liftoff 可以在解析模块的其余部分之前开始执行第一个函数。 

**失败：**
 - 没有跨功能优化，没有内联。 
- 溢出选择是本地的，因此具有许多活动变量的循环会产生混乱的代码。 
- 无 SIMD 调度，无矢量化。 
- 每个 ISA 后端仍然约为 5,000 LOC，这并非易事。 

## §4 状态（2026 年 5 月）

 - **Liftoff**：自 2018 年以来 V8 的默认 Wasm 基线。成熟，广泛部署在 Chrome/Edge/Node 中。 
- **sm-base (RabaldrMonkey)**：Firefox 的默认 Wasm 基线。 
- **Winch**：Wasmtime 的基线，在 Wasmtime 21（2024 年中）中标记为 x86-64 生产就绪，arm64 稳定到 2025 年。现在是许多 Wasm-on-server 部署的默认启动层。 
- Titzer 2024 年论文比较了 Liftoff、sm-base 和他的研究编译器“Wizard”，发现 Liftoff 的多寄存器分配策略比朴素模板减少了大约 12% 的代码大小。 
- 起重机/绞盘分离（优化与基线）在较新的发动机中激发了类似的分离。 

## §5 Mochi 的工程成本

 Mochi 的字节码不是 Wasm，但 vm3 的设计非常像 Wasm：类型化堆栈/寄存器模型，热路径中没有动态调度，静态已知操作数类型。 

Mochi-Liftoff 的费用为：

 - 1 周：虚拟堆栈抽象（Go struct + slot enum）。 
- 3 周：每个操作发出约 100 个 Mochi 操作的函数，仅限 x86-64。 
- 2 周：溢出管理和框架布局。 
- 2 周：控制流程（前向分支、循环后沿、标签解析）。 
- 2 周：按照我们的调用约定减少函数调用。 
- 每个额外 ISA 需要 4 周（接下来是 arm64；之后是 riscv64）。 

总计：x86-64 Mochi-Liftoff 约需 10 周。 

这比复制和修补需要更多工作，但会产生更好的代码（常量被折叠，寄存器跨操作跟踪）。 

## §6 Mochi 适配说明

 -`runtime/vm3/op.go`：枚举需要模板的操作码。 
-`runtime/vm3/frame.go`：三组寄存器文件（int、float、ptr）自然映射到虚拟堆栈可以提升到的三组物理寄存器。 
-`runtime/vm3/arenas.go`：arena 基指针占用固定的被调用者保存寄存器（例如 x86-64 上的 R12-R14）。 
-`compiler3/regalloc/`提供一个存根regalloc包； 虚拟堆栈方法完全取代了它（不需要实时范围分析）。 
-`compiler3/emit/`是每个操作模板函数的自然家园。 
-`compiler3/ir/`提供驱动模板选择的类型化操作。 

Mochi 可以比 Wasm 基线做得更好，因为 Mochi 具有编译时已知的**类型化的竞技场布局**。 我们可以为每个（操作、竞技场元组）组合发出一个模板，从而消除对已知类型操作数的基于竞技场的查找。 

## §7 MEP-42 的开放问题

 - 虚拟堆栈数据结构：`[]Slot`使用 O(n) pop 或固定大小的循环缓冲区？ Liftoff 使用固定缓冲区。 
- 溢出选择：LRU（Liftoff）、随机（RabaldrMonkey）或实时范围驱动（更像是优化传递）？ 
- 我们是否跟踪 Mochi IR 已经编码的每个插槽类型信息？ 常数？ 范围？ 
- 分层策略：我们如何决定何时重新编译具有优化后端的热函数？ 
- 代码缓存驱逐：当基线缓冲区填满时，我们丢弃什么？ 

## §8 参考文献

 - V8 博客，“Liftoff：V8 中 WebAssembly 的新基线编译器”(https://v8.dev/blog/liftoff)。 
- V8 文档，“WebAssembly 编译管道”(https://v8.dev/docs/wasm-compilation-pipeline)。 
- Wasmtime 绞盘自述文件 (https://github.com/bytecodealliance/wasmtime/blob/main/winch/README.md)。 
- Wasmtime 基线 RFC (https://github.com/bytecodealliance/rfcs/blob/main/accepted/wasmtime-baseline-compilation.md)。 
- Ben Titzer，“它到底是谁的基线编译器？” CGO 2024 (https://arxiv.org/pdf/2305.13241)。 
- 字节码联盟 2023 年回顾 (https://bytecodealliance.org/articles/wasmtime-and-cranelift-in-2023)。
