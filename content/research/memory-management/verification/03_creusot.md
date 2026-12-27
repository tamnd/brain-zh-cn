---
title: "克勒佐"
description: "安全 Rust 的演绎验证器，可编译为 Why3 并释放到现成的 SMT 求解器。"
tags: ["memory-safety", "verification"]
weight: 30
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 丹尼斯、乔丹、马尔凯。 **“Creusot：Rust 程序演绎验证的铸造厂”**，FM 2022。https://dl.acm.org/doi/10.1007/978-3-031-17244-1_6 ； 预印本 https://inria.hal.science/hal-03526634/document
 - 项目：https://creusot.rs； 仓库 https://github.com/creusot-rs/creusot ； 用户指南 https://creusot-rs.github.io/creusot/guide/tutorial.html
 - 底层平台：Why3 / Coma（新的 Creusot IR，取代 Why3 旧的 WhyML 发射路径），针对 Z3、CVC5、Alt-Ergo 2.6.0 等。 
- 值得注意的应用：CreuSAT（经过验证的 SAT 求解器）和 Sprout（经过验证的 SMT 求解器），都是 Creusot 案例研究。 
- 相关：Ayoun 等人。 **“半自动 Rust 验证的混合方法”** (PACMPL 2025) 将 Creusot 与 Gillian-Rust 集成，以扩展对不安全代码的覆盖范围。 

## §2 索赔或机制
 Creusot 根据用户提供的合约证明了安全 Rust 程序的**功能正确性**。 管道：

 1. Rust 源代码通过常规编译为 Rust MIR`rustc`工具链。 
2. Creusot 的插件将 MIR 函数翻译为 Coma（Why3 生态系统中的一种中间验证语言）。 
3. Why3从Coma程序加上合约生成验证条件。 
4、验证条件下发至SMT求解器； 如果所有 VC 均已解除，则该计划将履行其合同。 

两种截然不同的技术理念是：
 - **借用的预言性规范**：可变借用`&mut T`被翻译为逻辑对`(current, final)`— 借用生命周期结束时的当前价值和预计最终价值。 这是 RustHorn 风格的编码（Matsushita et al. 2020，RustHornBelt PLDI 2022），意味着突变是在一阶逻辑内处理的，无需分离逻辑框架。 
- **基于特征的抽象**：特征成为抽象规范类型； 这让 Creusot 以符合 Rust 实际抽象风格的方式指定和验证通用算法。 

## §3 范围和限制
 **涵盖。** Safe-Rust 数据结构和算法代码：列表、向量、哈希映射、迭代器组合器、解析器、SAT/SMT 引擎。 终止通过`variant`条款。 基于特征的抽象和通用代码。 由于预言编码，循环中的重新借用才有效。 

**未涵盖。** 不安全的 Rust — 根据设计 — 不在 Creusot 的控制范围内。 重并发就尴尬了； Creusot 目前最适合顺序数据结构/算法验证，不太适合利用并发性或与操作系统大量交互的系统代码。 与所有基于 SMT 的工具一样，可信基础是巨大的：人们必须信任 Creusot、Why3、调用的每个 SMT 求解器以及使用的任何交互式证明助手。 仅 Z3 就有大约 50 万行代码。 

Creusot 是*实验软件*； 用户应该预料到会出现功能缺失和偶尔崩溃的情况。 

## §4 2026 年 5 月状态
 Creusot 仍然是**安全 Rust 功能验证**的*先进工具，并且是 2025-2026 学术文献中的典型基线。 最近的改进包括分离`verif/`工件、每个模块一个 Coma 文件以实现更快的迭代、稳定的 Coma 标识符（因此 Rust 重构不会破坏 Why3 证明），以及 Alt-Ergo 升级到 2.6.0。 

在更广阔的 2025 年前景中，Creusot 是三个基于 SMT 的 Rust 验证器之一（另外两个是 Verus 和 Prusti）； Verus 和 Creusot 的分歧主要在于他们是否在 Rust (Verus) 内部使用线性幽灵类​​型或外部 Why3 合约 (Creusot)。 混合方法（来自 PACMPL 2025 的 Gillian-Rust + Creusot）在 Creusot 安全代码验证之上对不安全块进行层分离逻辑推理。 

## §5 成本
 每个 safe-Rust 函数都低于 Verus，因为 Why3 + SMT 进行了更多推理。 典型的已发表案例研究：CreuSAT 有数千行 Rust，经过验证的核心的验证与代码比率较低。 障碍在于 Why3 规范语法的学习曲线，而不是求解器运行时。 反复出现的问题：SMT 证明过时——用于使 Why3 证明无效的小型 Rust 重构； 2024-2025 年稳定标识符工作解决了这个问题。 

## §6 Mochi 改编说明
 如果 Mochi 的文档想要讨论“仅安全的内存安全语言的功能正确性验证是什么样的”，Creusot 是自然的参考点。 

- Creusot *仅*证明安全片段中编写的程序的正确性。 这正好反映了 MEP-41 对 Mochi 的要求：Mochi 源语言是安全的片段，任何关于正确性的推理都必须假设 Go 实现的运行时是可信的。 
- RustHorn 预言编码是一种规范技术，用于“指定”变异操作的作用，而无需拖入分离逻辑。 如果 MEP-41 想要写一份合同`vm3.Set(cell, value)`将其作为（当前的、最终的）一对提供比作为 Iris 三合一提供更便宜。 
- Creusot 不是 Mochi 可以直接采用的工具：它针对 Rust，而 Mochi 没有 Rust 前端。 MEP-41 的诚实立场是注意到 Creusot 是合同验证风格的领先半自动验证者，并承认 Mochi 没有做出类似的声明。 

## §7 MEP-41 的开放问题
 1. Mochi 规范文档是否应该对可变运行时入口点使用预言式符号（当前/最终对），即使是非正式的？ 这是一种廉价的符号升级。 
2. MEP-41是否想承诺采用“克勒索等效合同风格”以用于未来的麻糬来源验证，还是让问题悬而未决？ 
3. Hybrid Creusot + Gillian-Rust (PACMPL 2025) 是“廉价验证安全片段，通过分离逻辑验证不安全”的模型。 Mochi 是否应该采用“通过检查信任运行时不变量，验证字节码语言的健全性作为单独关注点”的类似规则？ 
4、科勒索SMT信任基础大； MEP-41 是否应该明确讨论 Mochi vm3（Go 编译器、运行时、操作系统）的可信计算基础，并声明 Mochi 无意在本 MEP 中缩小该基础？
