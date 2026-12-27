---
title: "RustBelt 和 Iris"
description: "Rust 安全/不安全核心及其 2024-2026 RefinedRust 后继者的基础分离逻辑验证。"
tags: ["memory-safety", "verification"]
weight: 10
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 原始论文：Jung、Jourdan、Krebbers、Dreyer。 **“RustBelt：保护 Rust 编程语言的基础”**，POPL 2018 (PACMPL 2)。 https://dl.acm.org/doi/10.1145/3158154
 - 底层逻辑：Jung、Krebbers、Jourdan、Bizjak、Birkedal、Dreyer。 **“从头开始的虹膜”**，JFP 2018； 获得2025年最具影响力POPL论文奖和2023年Alonzo Church奖。 
- 项目主页：https://plv.mpi-sws.org/rustbelt/ (MPI-SWS)。 ERC RustBelt 项目于 2021 年 4 月正式结束，但线路仍在继续。 
- 主要后续工作：Gäher、Sammler、Jung、Krebbers、Dreyer。 **“RefinedRust：用于 Rust 程序高保证验证的类型系统”**，PACMPL PLDI 2024，第 192 条。https://dl.acm.org/doi/10.1145/3656422 ； PDF https://iris-project.org/pdfs/2024-pldi-refinedrust.pdf
 - 相邻 2024-2026 年论文：Matsushita & Tsukada，**“Nola：用于验证终止的稍后自由幽灵状态”** (PLDI 2025)； Timany、Krebbers、Dreyer、Birkedal，**“类型健全性的逻辑方法”**（JACM 71(6)，2024 年 11 月）； Golfouse 等人，**“Rust 中并查找和持久数组的幽灵所有权”** (CPP 2026)； Ayoun、Denis、Maksimović、Gardner，**“半自动 Rust 验证的混合方法”** (PACMPL 2025)。 

## §2 索赔或机制
 RustBelt 在 Coq + Iris 中构建了一个理想化 Rust 核心的语义模型，称为 λRust。 已证明的定理是，**每一个类型良好的 λRust 程序（包括通过仔细检查编写安全代码的程序）`unsafe`库实现）是内存安全且无数据争用的**，采用宽松的内存操作语义。 关键的技术设备是分层在 Iris 之上的“生命周期逻辑”，它提供了借用和生命周期的分离逻辑帐户。 

RustBelt 的独特之处在于它**不**简单地重新推导什么`rustc`已经了解安全代码。 它还可以让人们证明`unsafe`阻止正确的公共类型签名。 RustBelt 机械地释放了这个证明`Cell`,`RefCell`,`Rc`,`Arc`,`Mutex`,`RwLock`，线程产生，以及不安全的核心`mem::swap`和`Vec`。 RustBelt-Relaxed（Dang 等人，POPL 2020）将结果扩展到 C/C++11 宽松内存模型。 

RefinedRust (PLDI 2024) 是 2024 年的继任者。 它在生命周期逻辑之上提供“细化类型”，因此模型还可以表达功能正确性，并且通过继承自 RefinedC 的锂证明引擎以更高程度的自动化来实现这一点。 PLDI 2024 评估验证了真实数据的一个重要子集`Vec`执行。 该模型使用*借用名称*（RustHorn 风格的预言变量）并添加*固定借用*，需要 Iris 的后来学分（Spies 等人，2022 年）。 

## §3 范围和限制
 **涵盖的内容。** λRust 核心构造、生命周期、可变/共享借用、线程、最常见的智能指针抽象、RBRlx 扩展中 C11 宽松内存的 Iris 内部帐户。 RefinedRust 还涵盖了关于真实 Rust 数据结构的精化类型推理。 

**未涵盖的内容。** 特征解析和大部分表面 Rust 语言都没有建模。 从 Rust 到机器代码的编译链未经 RustBelt 本身验证； RustBelt 是源代码级类型系统的语义模型，而不是经过验证的编译器。 异步（`async`/`await`），将体操固定在真实的生态系统中，完整的标准库仍然超出范围。 与所有 Iris 模型一样，RustBelt 的“可信基础”包括 Coq 内核和建模的 λRust 操作语义； 建模语义中的错误将不会被捕获。 

## §4 2026 年 5 月状态
 积极研究但尚未大规模部署。 RefinedRust 是前沿工件，其机械化已出现在 PLDI 2024 上，并在其基础上继续发表 CPP 2026 论文。 2025-2026 年的势头集中在 (a) 混合验证器，如 Gillian-Rust 和 Ayoun 等人。 2025 PACMPL 方法将 RustBelt 风格的不安全代码推理与用于安全层的 Creusot 相结合，以及 (b) 正在构建的树借用感知程序逻辑（参见§08）。 RustBelt 本身不在 Rust 编译器内部使用，但通知官方 Rust 语义工作组。 

## §5 成本
 原始 RustBelt 2018：模型的大约 14000 行 Coq 加上不安全库证明； 多个人年的 MPI-SWS 博士工作。 RefinedRust 2024 补充材料长达数百页，需要对生命周期逻辑进行大量扩展（固定借用、稍后贷记使用）。 对于专家来说，验证不平凡的不安全抽象的每次证明工作仍然以每个数据结构的“周”为单位进行衡量； 这是混合方法取得进展的主要原因。 

## §6 Mochi 改编说明
 Mochi 不需要（也不应该）在 MEP-41 范围内为 vm3 本身证明 RustBelt 风格的健全性定理。 RustBelt 与 MEP-41 的相关性在于方法论：

 - *威胁模型* RustBelt 形式化（内存安全 = 在任何上下文下都没有 UB，包括对抗性不安全库调用者）是 Mochi 声称 vm3 Cell 句柄无法从任意用户输入伪造的正确框架。 MEP-41 应明确指出 Mochi 语言层提供了一个“功能安全”表面，通过构造，用安全 Mochi 编写的任何程序都无法合成指向不同竞技场标签或过时生成的 Cell。 
- 如果后来的 MEP 想要验证 JIT 管道，RefinedRust 中使用的借名/预言习惯用法正是指定 Mochi 的可变竞技场句柄的方式。 
- Mochi 应在 MEP-41 散文中采用 RustBelt 风格的词汇（“安全片段”、“可信运行时”、“跨区域保存的逻辑不变量”）`unsafe`Go 边界”）并记录 Go 实现的运行时之间的边界（`vm3`分配器、标记-清除、`vm3jit`）和字节码语言表面。 

## §7 MEP-41 的开放问题
 1. Mochi 是否只想声明字节码语言的“类型安全”，或者 Go 托管的运行时保留类型安全不变量的更强属性？ RustBelt 使这种区别变得清晰； MEP-41 应该选择一个。 
2. 如果未来的 MEP-N（N ≥ 42）想要机械化 4 位标签/12 位生成不变量，那么正确的工具是 Iris（非常适合并发标记-清除）还是 Go 运行时上更轻的 Verus 风格规范？ 
3.RefinedRust 的固定借用设计用于`Pin<&mut T>`-风格抽象； Mochi 计划的可变迭代器是否需要类似的机制，如果是这样，MEP-41 是否应该为“固定”保留一个生成位？ 
4. MEP-41 是否应要求任何`unsafe`vm3 运行时中的 Go 片段带有 RustBelt 风格的自由形式的“语义规范”注释，即使不是机械化的？ 这是可以购买可审计性的廉价文档。
