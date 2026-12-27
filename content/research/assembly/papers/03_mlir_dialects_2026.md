---
title: "MLIR方言文献2023-2026"
description: "Triton 方言（OpenAI、GPU codegen）、IREE 方言（Google、ML 编译器）、Mojo 基于 MLIR 的 KGEN 编译器，以及作为 MLIR 方言的语言前端的更广泛趋势。 Mochi 的“如果我们想要雄心勃勃”的后台故事。"
tags: ["native-codegen", "papers"]
weight: 30
date: 2026-05-18T18:11:03+07:00
---

## §1 出处

 - MLIR 项目：https://mlir.llvm.org/。 最初是 Google 的 Chris Lattner (2018)，于 2019 年作为 LLVM 的一部分发布。 
- 维基百科 MLIR 页面：https://en.wikipedia.org/wiki/MLIR_（软件）。 
- Triton（OpenAI）：https://github.com/openai/triton。 最近的论文“ML-Triton：GPU 编程的多级编译和语言扩展”（2025），arXiv：https://arxiv.org/pdf/2503.14985。 
- IREE（谷歌）：https://iree.dev/、https://github.com/iree-org/iree。 
- Mojo（模块化）：https://docs.modular.com/mojo/。 愿景页面：https://docs.modular.com/mojo/vision/。 KGEN 编译器在 https://forum.modular.com/t/mlir-dialect-import-for-mojo/774 进行了讨论。 
- 很棒的列表：https://github.com/coderonion/awesome-mojo-max-mlir。 
- Ramalho 等人，“Mitigating the MLIR Learning Curve”（2024 年会议论文，确切地点正在我们验证中）。 

## §2 技术/贡献

 MLIR 是一个多级中间表示框架。 LLVM IR 是单个固定 IR，而 MLIR 是具有*方言*的元 IR：用户定义的操作、类型和属性集。 程序在生成机器代码的过程中会遍历多种方言，每次降级传递都会将一种方言的操作转换为另一种方言的操作。 

### Triton 方言（OpenAI，2021+）
 - Triton 是一个嵌入 Python 的 DSL，用于编写自定义 GPU 内核。 
- Triton-MLIR 是 Triton 编译器基于 MLIR 的重新实现（微软对此做出了重大贡献）。 
- 引入代表 Triton 的块、扭曲和内存空间的方言。 通过降低`gpu`,`nvvm`， 和`llvm`标准 MLIR 方言。 
- 现在由 vLLM、Mamba、DeepSpeed 和许多其他 ML 框架使用。 

### IREE 方言（Google，2020+）
 - 将 ML 图（TFLite、PyTorch ONNX）映射到 MLIR 上`linalg`,`affine`,`scf`,`vector`方言。 
- 在降低到 LLVM IR 或 SPIR-V 之前执行积极的融合、平铺、矢量化。 
- IREE 添加了自己的`flow`,`stream`,`hal`用于设备间调度的方言。 

### Mojo / KGEN（模块化，2023+）
 - Mojo 是一种采用 Python 语法的系统编程语言。 编译器（KGEN，“内核生成器”）构建在 MLIR Core 之上。 
- Mojo 故意“不”使用`linalg`/`affine`/`scf`机器学习方言。 它仅使用 MLIR Core。 
- Mojo 代码可以直接将 MLIR 方言操作表达为内联语法：它被描述为“MLIR 的语法糖”。 
- 支持树外自定义方言，使 Mojo 成为通用 MLIR 前端的候选者。 

### Quake（NVIDIA CUDA Quantum）、CIRCT（硬件设计）、Polygeist（C 到 MLIR）
 - Quake：用于量子电路编译的 MLIR 方言。 
- CIRCT：用于数字硬件设计的 MLIR（Chisel 于 2023 年将其后端移至此处）。 
- Polygeist：将 C/C++ 提升到`affine`多面体分析的方言。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 模块化：一个小的自定义方言加上标准的降低产生 LLVM 质量的代码生成。 
- 多目标：同一方言通过不同的降级路径降级到CPU、GPU、TPU、FPGA。 
- 社区活跃，人员充足（LLVM 基金会、Google、NVIDIA、Apple、Modular 都做出了贡献）。 
- 方言模式让语言前端保持较小的规模，同时继承了世界一流的优化。 

**失败：**
 - 陡峭的学习曲线。 拉马略等人。 (2024) 注意：构建新的方言或通行证意味着深入研究 C++ 模板和 TableGen。 
- 构建复杂性：完整的 MLIR 构建大约有 1 GB 的 LLVM 依赖项。 
- Pure-Go 集成基本上是不可能的。 MLIR 的核心是 C++。 
稳定性：`linalg`/`tensor`方言尤其变化得很快。 
- 重量级：一点也不“天真”。 这与 MEP-42 规定的第一阶段目标截然相反。 

## §4 状态（2026 年 5 月）

 - MLIR 基本上是每个新 ML 编译器的基础。 
- Triton-MLIR 是自 2023 年起生产的 Triton 编译器。 
- IREE 已推出移动和边缘部署。 
- Mojo 于 2025 年达到 1.0 稳定版； KGEN 正在积极开发，每个季度都会推出新的方言作品。 
- MLIR 治理于 2024 年底正式形成，采用区域团队结构来管理“方言动物园”。 
- ML-Triton 2025 论文 (arXiv 2503.14985) 提出了对 Triton 的多级扩展，表明方言方法仍在不断发展。 

## §5 Mochi 的工程成本

 这是**昂贵**的一端。 

Mochi-as-MLIR-方言的实现需要：

 - 3个月：定义`mochi`方言（操作、类型、属性）。 使用 TableGen 进行声明性操作。 
- 6个月：写下降低通行证：`mochi -> arith + memref + scf -> llvm`。 
- 3 个月：构建系统集成（Mochi 编译器 shell 为`mlir-opt`和`mlir-translate`）。 
- 6个月：稳定生产。 

总计：~18 个月。 加上对 LLVM/MLIR 的构建依赖（约 1 GB 的 C++ 源代码）。 

与需要大约 8 周才能运行的 JIT 进行复制和修补相比，MLIR 的成本要高 9-10 倍。 

**何时 MLIR 对 Mochi 有意义**：仅当 Mochi 增加 GPU/TPU/加速器支持时。 对于仅使用 CPU 的原生本机来说，MLIR 是大材小用。 

## §6 Mochi 适配说明

 -`compiler3/ir/`可以提升到 MLIR`mochi`方言。 
-`runtime/vm3/arenas.go`将公开降低的 LLVM IR 调用的运行时挂钩。 
-`runtime/vm3/cell.go`将映射到 MLIR 自定义类型`!mochi.cell`。 
- 构建将从纯 Go 转向 Go+C++（通过 cgo 或 shell-out 到 LLVM 工具）。 

这与保持纯粹 Go-no-cgo 的项目偏好相冲突。 **建议：当加速器支持成为优先事项时，将 MLIR 推迟到 MEP-50+。**

 ## §7 MEP-42 的开放问题

 - GPU/TPU 支持是第一阶段的目标吗？ 如果不是，请跳过 MLIR。 
- 如果是，我们是采用 Triton 的方言还是定义我们自己的方言？ 
- 我们可以付钱给`mlir-opt`来自没有 cgo 的 Go 二进制文件？ （是的，通过子进程，但依赖性很重。）
 - Mojo 互操作的故事是什么？ 如果 Mojo 成为 MLIR 前端的通用语言，Mochi 可以公开 Mojo 绑定。 

## §8 参考文献

 - MLIR 项目页面：https://mlir.llvm.org/。 
- MLIR 用户列表：https://mlir.llvm.org/users/。 
- ML-Triton 论文（2025）：https://arxiv.org/pdf/2503.14985。 
- Mojo 愿景：https://docs.modular.com/mojo/vision/。 
- IREE 项目：https://iree.dev/。 
- GitHub 上的 Triton：https://github.com/openai/triton。 
- “深度工程 #9：与 Ivo Balbaert 一起解压 MLIR 和 Mojo”：https://deepengineering.substack.com/p/deep-engineering-9-unpacking-mlir。 
- 很棒的 Mojo / MAX / MLIR：https://github.com/coderonion/awesome-mojo-max-mlir。
