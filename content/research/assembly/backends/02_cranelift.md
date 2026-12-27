---
title: "Cranelift 作为 Mochi 的代码生成后端"
description: "字节码联盟的 Rust 原生 SSA 后端，由 ISLE 驱动，编译速度比 LLVM 快约 10 倍。"
tags: ["native-codegen", "backends"]
weight: 20
date: 2026-05-18T18:04:37+07:00
---

## §1 出处
 - 项目主页：https://cranelift.dev/
 - 来源：Wasmtime monorepo，https://github.com/bytecodealliance/wasmtime/tree/main/cranelift
 - ISLE 语言参考：https://github.com/bytecodealliance/wasmtime/blob/main/cranelift/isle/docs/language-reference.md
 - 2022 年路线图 RFC（最新正式）：https://github.com/bytecodealliance/rfcs/blob/main/accepted/cranelift-roadmap-2022.md
 - ISLE RFC：https://github.com/bytecodealliance/rfcs/blob/main/accepted/cranelift-isel-isle-peepmatic.md
 - E-graph 中端 RFC：https://github.com/bytecodealliance/rfcs/blob/main/accepted/cranelift-egraph.md
 - 维基百科摘要：https://en.wikipedia.org/wiki/Cranelift
 - “2022 年 Cranelift 进展”：https://bytecodealliance.org/articles/cranelift-progress-2022
 - Bjorn3 进度报告 (cg_clif)：https://bjorn3.github.io/

 ## §2 机制
 Cranelift 使用 CLIF，这是一种独立于目标的 SSA IR，具有块参数（无 phi 节点）和显式内存操作。 管道是：合法化、基于电子图的可选中端（恒定折叠、冗余负载消除、GVN、简单窥视孔，自 2023 年起默认启用）、通过 ISLE（一种 Lisp 形状的术语重写 DSL，编译为 Rust 匹配树）进行指令选择、regalloc2 寄存器分配器（改编自 IonMonkey，https://github.com/bytecodealliance/regalloc2）、prologue/epilogue 插入，并直接发射到`MachBuffer`原始字节加上重定位。 输出是内存中的机器代码，适合 JIT 或通过以下方式包装在目标文件中：`cranelift-object`箱。 

Cranelift 的设计初衷是为了加快编译时间，而不是为了获得最好的代码。 没有内联，没有循环矢量化，除了简单的窥视孔之外没有调度。 生成的代码通常比 LLVM 慢 1.5-2 倍`-O2`但编译速度快 5-10 倍。 

## §3 目标覆盖范围（2026 年 5 月）
 - x86_64（SysV 和 Win64）：生产质量，Wasmtime 的主要目标。 
- AArch64（Linux、macOS、Windows）：生产质量。 
- RISC-V RV64GC：自 2023 年起达到生产质量。 
- IBM s390x (z/Architecture)：生产质量（IBM 资助）。 
- 32位Arm：不支持； 不在路线图上。 
- WebAssembly：不是 Cranelift 目标。 Cranelift 通过 Wasmtime 消耗 Wasm 并发出本机代码。 

对象格式：ELF 和 Mach-O via`cranelift-object`; PE/COFF 支持存在，但缺乏实战检验。 

DWARF：行表支持是； 键入信息部分。 cg_clif 发出的信号足以`gdb`进行源代码级单步执行。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Wasmtime** (https://wasmtime.dev)：主要用户，大约每月发布主要版本。 Wasmtime v35（根据 https://bytecodealliance.org/articles）为 Winch 添加了 AArch64 支持，Winch 是与 Cranelift 互补的单通道 Tier-0 基线编译器。 
- **Firefox SpiderMonkey**：在某些平台上使用 Cranelift 作为 Wasm 基线层。 
- **rustc_codegen_cranelift (cg_clif)**：替代 rustc 后端 (https://github.com/rust-lang/rustc_codegen_cranelift)。 2025 年是里程碑式的一年：异常/展开支持落地、内联 asm 变得稳定、AArch64 macOS 作为 rustup 组件发布、正式的“生产就绪的 Cranelift 后端”Rust 项目目标目标是在 Linux/macOS x86_64+aarch64 上完全准备就绪 (https://rust-lang.github.io/rust-project-goals/2025h2/production-ready-cranelift.html)。 性能：与 LLVM 相比，代码生成时间大约减少 20%，干净构建速度提高 5%，加上启用 lld 带来的额外 10-50% 的性能提升。 
- **Lucet**、**Fastly Compute@Edge**：Wasm AOT 的大量生产用户。 

积极的维护是健康的，字节码联盟资助，〜每周会议。 许可证是 Apache 2.0，带有 LLVM 例外。 

## §5 Mochi 的工程成本
 - **二进制足迹**：A`cranelift-codegen + cranelift-frontend + cranelift-jit`静态 blob 大约为 15-25 MB，比 LLVM 小一个数量级。 
- **构建复杂性**：Cranelift 是纯 Rust，没有 C 依赖项。 Go 托管的 Mochi 的难题是 cgo 桥：没有维护的 Go 绑定。 选项是 (a) 编写一个精简的 C++ 包装器`cranelift-jit`通过 cgo 使用 C API 和 FFI，(b) 在子进程中运行 Cranelift 并交换 CLIF 文本，或者 (c) 链接 Rust 共享库（`staticlib`）并通过 cgo 调用它。 这些都不是交钥匙的。 
- **许可证**：带有 LLVM 例外的 Apache 2.0。 
- **交叉编译**：优秀：单个 Cranelift 构建可以针对每个受支持的三元组。 
- **调试**：足够。 线路表工作； 复杂的变量检查是有限的。 
- **运行时启动**：亚毫秒级引擎设置； JIT 在微秒到低毫秒范围内编译函数。 

## §6 Mochi 适配说明
 Cranelift 的 CLIF 几乎与编译器 3 IR 形状直接匹配（`/Users/apple/github/mochilang/mochi/compiler3/ir`)：SSA 值、带有块参数的基本块、显式内存操作。 下的compiler3寄存器分配器`/Users/apple/github/mochilang/mochi/compiler3/regalloc`变得过时（regalloc2 比 Mochi 写的任何东西都要好）； vm3 操作表`/Users/apple/github/mochilang/mochi/runtime/vm3/op.go`成为一组 CLIF 习语。 集成问题纯粹是 Go-to-Rust 桥梁，而不是 IR 映射。 

麻糬现有`runtime/jit/vm2jit`（`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/lower.go`）使用twitchyliquid64/golang-asm手工制作amd64+arm64； Cranelift 将用更高级别的“低级然后让 Cranelift 完成”流程取代较低的步骤，但代价是 cgo。 

## §7 MEP-42 的开放问题
 - **Mochi 可以接受 cgo 吗？** 如果不可以，除非我们将其作为子进程运行，否则 Cranelift 基本上就被淘汰了。 
- **子流程与进程内？** 子流程设计（Mochi 发出`.clif`，调用`wasmtime compile --target=...`或自定义`mochi-cranelift`worker）以进程生成延迟为代价避免了 cgo。 
- **每个 Mochi 构建主机上都有 Rust 工具链？**`staticlib`需要`cargo`在构建时。 这是 Mochi 构建先决条件的一步变化。 
- **第一阶段应该通过 Wasm + Wasmtime AOT 进行吗？** Cranelift 最大的用户是 Wasmtime； Mochi-to-Wasm 路径（参见`12_wasmtime_aot.md`）免费为我们提供 Cranelift 的代码生成质量，而无需直接接触 Cranelift API。 
- **与 LLVM 的代码质量差距**：Cranelift 将比 LLVM 慢 1.5-2 倍`-O2`在紧密的循环上。 这对于第一阶段来说可以接受吗？ 几乎可以肯定是的，因为 Mochi 当前的基线是 vm3 解释器。
