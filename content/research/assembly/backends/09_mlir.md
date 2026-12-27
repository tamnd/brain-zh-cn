---
title: "MLIR 作为 Mochi 的代码生成后端"
description: "多级 IR、方言框架、Mojo、IREE 和 OpenXLA 的基础。"
tags: ["native-codegen", "backends"]
weight: 90
date: 2026-05-18T18:11:03+07:00
---

## §1 出处
 - 项目主页：https://mlir.llvm.org/
 - 来源：https://github.com/llvm/llvm-project/tree/main/mlir
 - 用户页面：https://mlir.llvm.org/users/
 - 原始论文：Chris Lattner 等人，“MLIR：针对特定领域计算的扩展编译器基础设施”，CGO 2021。 
- Mojo MLIR 文档：https://docs.modular.com/mojo/notebooks/BoolMLIR/
 - Mojo 愿景：https://docs.modular.com/mojo/vision/
 - Awesome-MLIR/Mojo 列表：https://github.com/coderonion/awesome-mojo-max-mlir
 - Mojo 源语言维基百科：https://en.wikipedia.org/wiki/Mojo_(programming_language)
 - Mojo HPC 论文（SC25 研讨会）：https://arxiv.org/pdf/2509.21039

 ## §2 机制
 MLIR 是一个 IR 框架，而不是单一的 IR。 它提供：
 - 通用SSA基础设施（操作、区域、块、值、类型、属性）。 
- **方言**机制：每种方言定义自己的操作、类型和属性； 许多方言可以共存于一个模块中。 
- 标准方言：`func`,`arith`,`scf`（结构化控制流），`cf`,`memref`,`tensor`,`vector`,`affine`,`linalg`,`gpu`,`llvm`（LLVM IR 方言）等等。 
- 基于模式的重写和渐进降低：前端以高级方言发出操作，然后转换通过标准方言逐步降低它们，最终到达`llvm`dialect，转换为用于后端代码生成的 LLVM IR。 

“代码生成”本身仍然通过 LLVM（或者，对于加速器，SPIR-V 或 PTX）。 MLIR 的价值在于 LLVM 看到代码之前的高级优化过程（循环融合、平铺、仿射级别的矢量化）。 

出于 Mochi 的目的，MLIR 最好理解为 **LLVM 加上额外的层**。 构建复杂性、二进制大小和目标覆盖率都是 LLVM 的，而且还有更多。 

## §3 目标覆盖范围（2026 年 5 月）
 MLIR 本身的目标是：
 - 所有 LLVM 目标通过`llvm`方言（x86_64、AArch64、RISC-V、Wasm、PowerPC 等）。 
- GPU 方言低于 NVPTX、AMDGPU 和 SPIR-V。 
- Wasm 方言：提议，自 CGO 2025 起实施（根据 https://mlir.llvm.org/users/）。 
- 定制硬件：TPU、Apple 神经引擎、AWS Trainium/Inferentia、通过特定方言后端的定制 NPU。 

对象格式：继承自 LLVM（ELF、Mach-O、COFF、Wasm）。 

截至 LLVM 20 稳定的部分：核心基础设施、标准方言、LLVM 降低。 不断变化的内容：GPU 异步方言、变换方言（引入 CGO 2025）、Wasm 方言、Clang CIR 集成（通过 MLIR 降低的新 C/C++ 前端）。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Mojo**（模块化）：最引人注目的 MLIR 消费者。 Mojo 被描述为“MLIR 的语法糖”。 Mojo 的编译器将在 2026 年 5 月之前关闭源代码； Modular 承诺于 2026 年秋季将其开源。Mojo 标准库已开放。 
- **Modular MAX**：托管 Mojo 内核的生产 AI 图形编译器。 
- **IREE** (https://iree.dev)：ML 模型的运行时，通过 MLIR 降低。 
- **OpenXLA**：TensorFlow/JAX/PyTorch 共享编译器堆栈，基于 MLIR，由 NVIDIA、AMD、Intel、Apple、AWS 支持。 
- **CIRCT**：硬件描述工具链（Verilog 生成）。 
- **Clang CIR**：一种实验性的 Clang IR 方言，通过 MLIR 降低 C/C++ 的性能。 
- **Flang**：Fortran 前端使用 MLIR（FIR 方言 → HLFIR → LLVM IR）。 
- **Polygeist**：C-to-MLIR（研究）。 
- **Polymage / Tiramisu** 多面体编译的后代。 

在 Google 和 Modular 的大力支持下，维护工作进展顺利。 发布节奏与 LLVM 的六个月训练相匹配。 

许可证：Apache 2.0，带有 LLVM 例外。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：MLIR 在 LLVM 之上添加了数十 MB。 典型的“MLIR + LLVM”二进制文件大小为 150-300 MB。 
- **构建复杂性**：与 LLVM 相同，加上另一个子项目（`-DLLVM_ENABLE_PROJECTS=mlir`）。 没有 Go 绑定。 通过 cgo 集成到 C++ 包装器，或通过发出 MLIR 文本并 shell 到`mlir-opt | mlir-translate | llc`。 
- **许可证**：带有 LLVM 例外的 Apache 2.0。 
- **交叉编译**：与 LLVM 相同（单一构建目标所有三元组）。 
- **调试**：通过 LLVM 进行完整的 DWARF； MLIR 还具有通过降低流动的位置属性。 
- **运行时启动**：构建 MLIR 上下文需要数百毫秒，类似于 LLVM。 

对于像 Mochi 这样的小型命令式语言，MLIR 是**巨大的杀伤力**。 当您有许多降低级别时（例如，张量程序 → linalg → 仿射 → scf → llvm），MLIR 的价值就会显现出来。 Mochi的compiler3 IR已经是低级的； 通过 MLIR 降低它会增加层数，但不会解锁新的优化。 

## §6 Mochi 适配说明
 Mochi 的编译器3 IR (`/Users/apple/github/mochilang/mochi/compiler3/ir`）会跳过大部分 MLIR 的标准方言，几乎直接降级到`llvm`方言。 到那时，我们就承担了 MLIR 的全部成本，却没有任何好处； 我们也可以直接发出 LLVM IR 文本（参见`01_llvm.md`）。 

MLIR 发挥作用的唯一 Mochi 场景：
 1. Mochi 为 ML 工作负载开发了一种张量/数组方言。 麻糬的现状`runtime/vector`和`runtime/llm`模块暗示了这个方向。 
2. Mochi 希望瞄准 GPU 或定制加速器。 
3. Mochi采用多面体或矢量化通道，需要`affine`和`linalg`。 

这些都不是第一阶段的问题。 

## §7 MEP-42 的开放问题
 - **第一阶段的判决**：跳过。 仅当 Mochi 以异构计算为目标时，MLIR 的成本才是合理的。 
- **长期对冲**：如果 Mochi 增加张量支持，MLIR 将成为该子系统的明显选择； 该语言的其余部分可以继续发出普通的 LLVM IR。 
- **闭源 Mojo 先例**：Modular 表明您可以构建一种严肃的系统语言作为 MLIR 前端。 缺点是双轴演化：Mochi 将跟踪 LLVM 和 MLIR 发布序列。 
- **方言维护**：Mochi 方言需要 TableGen 描述并持续与 MLIR 核心保持一致。 不是免费的。 
- **Wasm 方言计时**：如果 Wasm 方言在 LLVM 22 或 23 中稳定，MLIR 将成为“所有 Mochi 目标”（LLVM CPU 三元组 + Wasm）的单一答案。 注意这个。
