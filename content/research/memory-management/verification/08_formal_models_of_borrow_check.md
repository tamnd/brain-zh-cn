---
title: "Rust Borrow Checker 的正式模型"
description: "堆叠借用、2025 年树借用替代以及 NLL/两阶段形式化的轨迹。"
tags: ["memory-safety", "verification"]
weight: 80
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 荣格、当、康、德雷尔。 **“堆叠借用：Rust 的别名模型”**，POPL 2020 / PACMPL 4。Rust 的原始操作别名语义。 
- 维拉尼、霍斯特特、德雷尔、荣格。 **“树木借用”**，PLDI 2025 / PACMPL 9 第 188 条。https://dl.acm.org/doi/10.1145/3735592 ； PDF https://iris-project.org/pdfs/2025-pldi-treeborrows.pdf
 - **杰出论文奖**，PLDI 2025。 
- 发表后不久就成为有史以来下载次数最多的 PACMPL 论文。 
- 背景博客：Jung，“从堆栈到树：Rust 的新别名模型”（2023 年）。 https://www.ralfj.de/blog/2023/06/02/tree-borrows.html
 - 苏黎世联邦理工学院 PLF 实验室的 Tree Borrows 研究中心：https://plf.inf.ethz.ch/research/pldi25-tree-borrows.html
 - NLL /两阶段历史线程：https://github.com/rust-lang/rust/issues/56254
 - McCormack、Sunshine、Aldrich (2024)，**“Rust 库中跨外来函数边界的未定义行为的研究”**，arXiv：2404.11671。 
- Rust 正式方法工作组会议摘要：https://rust-formal-methods.github.io/meetings/tree-borrows/
 - Aeneas 的补充贡献：Ho、Fromherz、Protzenko，**“声音借用 - 通过符号语义检查 Rust”**，ICFP 2024（参见验证/05）。 

## §2 索赔或机制
 堆栈借用和树借用都是 Rust 中指针别名的操作语义模型：每次内存访问都会检查“权限标签”的每个位置数据结构（堆栈或树）； 如果访问与标签不一致，则程序存在未定义行为。 这些模型的目的是实现围绕不透明函数调用重新排序内存访问的优化——这种优化在不受限制的别名下是不合理的，但在别名规则下是合理的。 

**堆栈借用** 每个内存位置使用一个堆栈。 每一次新的借用都会推动； 生命终结的流行音乐。 堆栈规则是保守的：许多常见的现实世界模式（例如，从 NLL 的两阶段借用、某些原始指针模式）被拒绝为 UB。 

**树借用**用树代替堆栈。 孩子继承了父母借用的权限； 兄弟姐妹可以共存； 原始指针形成自己的分支。 该树允许更宽松的行为，同时仍然实现所需的优化。 根据经验，在下载次数最多的 30,000 个箱子中，Tree Borrows 拒绝的测试用例与 UB 相比，比 Stacked Borrows 少**54%**。 Tree Borrows 是成为 Rust 官方别名模型的主要候选者。 

两种模型均在 Rocq (Coq) 中机械化，并以 *MIRI* 模式（官方 Rust UB 检测器）运行。 NLL/两阶段借用——历史上对于堆栈借用来说是痛苦的，它必须将它们视为原始指针——在树借用中是一流的。 

## §3 范围和限制
 **涵盖。** 指针别名语义`&T`,`&mut T`,`Box<T>`, 原始指针`*const T`/`*mut T`，以及他们的相互作用`transmute`和 FFI。 NLL 和两阶段借款。 

**未涵盖。** 完整的 Rust 语言语义（这些是*别名*模型，而不是整个语言语义）。 松弛记忆效应（由 RustBelt-Relaxed 单独处理）。 Rust 的安全片段尊重别名模型的证明——这就是 *RustBelt-Tree-Borrows 集成*，这是 **2025-2026 年正在进行的工作**，尚未完成。 LLVM 级优化对应关系（LLVM 的`noalias`相似但不相同； LLVM-形式-语义融合也在进行中）。 

## §4 2026 年 5 月状态
 **Tree Borrows 是 Rust 事实上的当前别名模型**，在 2025-2026 年讨论中取代了 Stacked Borrows。 MIRI 具有两种模式； 社区推荐的是 Tree Borrows。 PLDI 2025 论文荣获杰出论文奖，并成为 PACMPL 下载次数最多的论文。 虽然原作者 (Villani) 已经离开，但 ETH (Hostert) 和 MPI-SWS（Jung 小组）的工作仍在继续，以构建：
 1. Tree Borrows 的程序逻辑，理想情况下是 RustBelt 生命周期逻辑的扩展，以便可以证明安全的 Rust 满足 Tree Borrows。 
2. 不安全代码作者检查其代码是否正确的工具`unsafe`块与 TB 兼容。 
3. 与 LLVM 的形式语义工作和`noalias`属性。 

2024 年 McCormack 等人。 关于 FFI-boundary UB 的论文是关于 Rust 别名模型如何与 C / C++ 交互的规范参考`extern "C"`边界。 

## §5 成本
 Tree Borrows 本身是 ETH/MPI-SWS 大约**两年的博士规模研究工作**，其证明在 Rocq 中机械化。 对于普通 Rust 用户来说，“采用”该模型的成本基本上为零（它是透明的），但将其与 RustBelt 和 LLVM“集成”的成本是 2025-2026 年活跃的研究前沿，预计将需要多人年。 

## §6 Mochi 改编说明
 借用支票形式化与 MEP-41 的相关性是**概念性的，而不是直接的**。 Mochi 没有借阅检查器。 相关要点：

 - *漏洞类别*树借用地址（因函数调用之间的指针别名而引起的临时内存安全错误）正是 vm3 由*生成标记*处理的类别。 两者都在做同样的工作：检测“我持有引用时间过长”的违规行为。 Tree Borrows 静态地执行此操作（编译器拒绝带有 UB 的程序）； Mochi 动态地执行此操作（当生成时，运行时会使 Cell 失效）。 
- MEP-41 应该*引用* Tree Borrows 作为时间安全的领先静态技术，并明确对比 Mochi 的运行时生成标签方法。 两者都是同一问题的有效解决方案； 他们做出不同的成本/表现力权衡。 静态：零运行时成本、语言设计成本。 动态：运行时成本（生成字段、访问检查），但没有语言设计税——Mochi 程序员永远不必考虑生命周期。 
- McCormack 2024 FFI 研究直接相关：当 Mochi 跨入 Go 原生代码时，会出现相同的边界 UB 问题。 MEP-41 应该注意，跨越 FFI 边界的 Cell 句柄必须像 Tree Borrows 术语中的原始指针一样对待——一旦它们越出 Mochi 管理的区域，生成不变量就会被挂起，FFI 调用者必须在将 Cell 传回之前恢复它。 
- Mochi 不需要证明任何混叠模型定理。 字节码语言级别的保证是“用安全 Mochi 编写的程序都不能保存陈旧的 Cell”，这是一个*运行时*属性，而不是静态属性。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该明确对比 Rust 的静态生命周期/借用方法与 Mochi 的动态生成标签方法，作为对期待借用检查的读者的“设计权衡解释”？ 
2.外国金融机构 /`extern "C"`Rust 中的边界是已知的 UB 危险； Mochi 的 Go FFI 边界是穿着不同衣服的相同危险。 MEP-41 是否应该阐明 Cells 跨入 Go-native 代码的合同？ 
3. 树借用允许两阶段借用，因为真正的代码需要它们。 是否存在类似于两阶段借用的 Mochi 模式（例如，“我想读取该向量的长度，然后写入它”），应该在 Mochi 语言级别进行设计？ 
4. MEP-41 是否应该致力于 Mochi 特定的 MIRI 等效项——一种运行时检查模式，检测“此单元访问在更严格的规则下将是 UB”？ 对于模糊测试和 CI 很有用。
