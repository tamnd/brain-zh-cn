---
title: "莫乔"
description: "基于 MLIR 构建的 Python 语法系统语言，具有 AOT 和 JIT 管道，有望在 2026 年上半年实现 1.0。"
tags: ["native-codegen", "aot"]
weight: 90
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - 项目主页：https://www.modular.com/mojo 和 https://mojolang.org/
 - 来源（现已公开）：https://github.com/modular/modular（Mojo 语言树）
 - 文档：https://docs.modular.com/mojo/
 - 常见问题解答：https://docs.modular.com/mojo/faq/
 - 1.0 测试版公告：https://forum.modular.com/t/modular-26-3-mojo-1-0-beta-mojolang-org-max-video-gen-and-more/3038
 -“Mojo 1.0 之路”博客文章（2025 年 12 月 5 日）：https://www.modular.com/blog/the-path-to-mojo-1-0
 - MLIR 基础论文：Lattner 等人，“MLIR：针对特定领域计算的扩展编译器基础设施”(CGO 2021)。 
- 作者：Chris Lattner（LLVM/Swift/MLIR 创建者）、Tim Davis 和 Modular Inc. 团队。 成立于 2022 年。 

## §2 架构

 Mojo 的编译器管道是 MLIR 管道，而不是传统的 Python 到本机管道：

 1. 解析器生成 AST。 
2. 编译器降低为一堆 MLIR 方言：高级 Mojo 方言（参数、特征、生命周期）、参数域方言（Mojo 的编译时参数和模板实例化引擎）以及逐渐降低的方言。 
3. 运行预精化和后精化优化过程； 模板在它们之间是专门的。 
4. MLIR 管道对于 CPU 目标降低到 LLVM IR，对于 GPU/TPU 目标降低到 GPU 方言（NVPTX、AMDGPU、自定义加速器）。 Mojo 可以同时生产`.o`（CPU 对象）和`.ptx`（GPU 内核）来自同一来源。 
5. LLVM 优化并发出机器代码。 优化和代码生成阶段并行运行 (llvm-opt/llc) 以减少构建时间。`mojo build`执行提前编译以保存可执行文件。`mojo run`JIT 编译。 Mojo 包（`.mojopkg`）在 1.0.0b1 中使用格式版本 2，并使用 zstd 压缩的 MLIR 字节码以实现更小的分发。 

MLIR 的选择是架构的基石。 与 Julia、Crystal、Swift 或 Rust（所有这些都直接位于 LLVM IR 之上）不同，Mojo 可以用专用方言表达更高级别的抽象，然后仅在最后一步将它们降低到 LLVM。 这正是 MLIR 发明的目的。 它还为 Mojo 提供了通往非 LLVM 硬件后端（TPU、定制 ASIC）的途径，而无需改造 LLVM。 

## §3 目标和平台（2026 年 5 月）

 Tier-1 CPU：linux-x86_64、linux-aarch64、macos-arm64。 GPU：NVIDIA（通过 PTX 的 CUDA）、AMD (ROCm)，具有记录的编译目标页面，涵盖主机检查和加速器交叉编译。 

从 1.0 beta 开始，Windows 还不是一流的 CPU 目标； 重点是 Modular 的 MAX 平台（服务器端 AI 推理），其中 Linux 占主导地位。 macOS-x86_64 的支持有限。 

加速器的交叉编译是主要功能：从一个 Mojo 源，编译器可以生成针对 CPU 和一个或多个 GPU 架构的胖工件。 支持 CPU 到 CPU 的交叉编译（例如，从 Linux 构建主机到不同的 Linux ISA），但不如 Zig 的产品完善。 

默认情况下，针对 libc 的链接是动态的。 静态链接在 MAX 平台集成问题上受到限制。 

## §4 运行时

 魔力捆绑包：

 - 它自己的分配器和引用功能系统（与 Rust 类似的生命周期、所有权、借用）。 Mojo 中没有垃圾收集器； 内存管理是通过所有权和显式引用类型进行的。 
- 在 AI 推理上下文中使用时的 MAX 运行时（单独链接）。 
- 一个小型的 Python 互操作运行时：Mojo 嵌入了 CPython`python.import`互操作，通过标准 CPython C API 调用 Python。 
- FFI：直接 C 调用`external_call`和 MLIR`llvm`方言; 结构化 C 绑定通过`@register_passable`。 

1.0 beta 版 linux-aarch64 上的 Hello-world AOT 二进制文件：大约删除 1-3 MB（无 Python 运行时）； 如果链接了 Python 互操作则更大。 

## §5 状态（2026 年 5 月）

 Mojo 1.0.0b1（第一个 1.0 beta）最近在 2026 年 5 月之前发布； 根据 2025 年 12 月 5 日的公告，最终 1.0 的目标是 2026 年上半年。 之前的稳定版本是旧版本方案下的 Mojo 25.4（2025 年 6 月 19 日）。 

自 2026 年 5 月起，Mojo 编译器将成为闭源代码，并具有开源标准库，但 Modular 承诺在“2026 年秋季”与 1.0 GA 一起或之后开源该编译器。 

生产用户：Modular 的 MAX 推理平台是旗舰部署。 几家 AI 基础设施公司（Lambda、Together 等）都有公开的 Mojo 基准。 HPC 科学计算有早期采用者（请参阅 2025 年 9 月的论文“Mojo：Python 生态系统 GPU 上基于 MLIR 的性能-可移植 HPC 科学内核”，arxiv 2509.21039）。 

性能：与针对 Mojo 设计的 AI 内核优化的 C/CUDA 相当； 对于相同的源，比 CPython 快几个数量级。 与用于通用 CPU 代码的 Julia 或 Swift 相比，Mojo 具有竞争力，但并不总是更好。 

已知限制：异步故事仍在开发中（从 1.0 中排除）； 1.0 之外的私有成员； Mojo 与 Python 源代码不兼容（Python 互操作是通过嵌入 CPython 实现的，而不是通过 Mojo 编译器运行 Python 源代码）； AI/HPC 之外的生态系统薄弱； 编译器仍然是闭源的。 

## §6 Mochi 适配说明

 Mojo 是与 Mochi 最相关的案例研究，因为它们在表面语法方面有共同的 Python 传统，并且都有“看起来高级，作为本机代码运行”的共同愿望。 值得研究的具体模式：

 - MLIR 作为分层红外。 麻糬的`compiler3`IR 可以重构为 MLIR 风格的方言堆栈：高级 Mochi 方言（用于集合、数据集、查询）、中级方言（降低闭包、专门化泛型）以及传递给 CPU/wasm 后端的低级方言。 这比滚动单一类型的 SSA IR 更具工程性，但如果 Mochi 以 GPU 或加速器为目标，那么它就会得到回报。 
- 来自同一编译器的两种编译模式：`mojo run`（准时生产）和`mojo build`（AOT）。 Mochi 可以在不捆绑 JIT 的情况下提供相同的 UX，方法是：`mochi run`一个快速的 AOT-then-execute 路径`mochi build`。 
- 作为一流 IR 层的编译时参数。 Mojo 的“参数域 IR”是一种明确处理通用单态化的干净方法。 Mochi 的泛型（如果存在的话）可以在 IR 层而不是在解析时进行专门化。 
- 闭源编译器是一个警示故事。 即使拥有强大的团队和大量的资金，闭源编译器也损害了 Mojo 早期生态系统的发展。 Mochi 从 MEP-0 开始开放是一个战略优势。 
- 嵌入 CPython 进行互操作是 Mochi 在 FFI 要求需要时嵌入 Go 运行时的先例。 性能权衡（每次调用的 FFI 边界）都有详细记录。 

受影响的 Mochi 文件：长期，`compiler3/ir/`可以发展 MLIR 风格的方言； 近期，AOT-then-execute UX`mochi run`可以在任何后端选择之上实现。 

## §7 MEP-42 的开放问题

 1. MLIR 对 Mochi 的依赖是否合理，还是太重？ MLIR 将 LLVM 拖了进来。 
2. 我们想要 AOT 和 JIT 的单个编译器二进制文件，还是统一前端的两种模式？ 
3. 通用单态化：显式 IR 传递（Mojo 的参数域）还是隐式类型检查？ 
4. Mojo 的生命周期/引用能力系统是除了 GC 和 arenas 之外的第三种内存模型选项； MEP-42 是否已确定位置？ 
5. 交叉编译到加速器（GPU、NPU）不是 Mochi v1 的目标，但 MLIR 架构稍后使其成为可能； MEP-42 应该让那扇门开着吗？
