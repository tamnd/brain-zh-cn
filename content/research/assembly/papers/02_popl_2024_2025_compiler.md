---
title: "POPL 2024 和 2025：编译器结构论文"
description: "POPL 及其同地 CPP（认证程序和证明）研讨会最近在验证编译、安全调用约定和数据包过滤器代码生成方面开展了基础工作。 与 PLDI 相比，它不太直接适用于“原始发射器”，但对于 MEP-42 最终可能想要的验证故事具有指导意义。"
tags: ["native-codegen", "papers"]
weight: 20
date: 2026-05-18T18:11:03+07:00
---

## §1 出处

 - POPL 2024：第 51 届 ACM SIGPLAN 编程语言原理研讨会，英国伦敦，2024 年 1 月 17-19 日。PACMPL 第 8 卷论文集，无 POPL：https://dl.acm.org/toc/pacmpl/2024/8/POPL。 
- POPL 2025：第 52 版，美国科罗拉多州丹佛，2025 年 1 月 19-25 日。PACMPL 第 9 卷论文集，无 POPL：https://dl.acm.org/toc/pacmpl/2025/9/POPL。 
- 同一地点：CPP 2024、CPP 2025（认证程序和证明）； PriSC 2024（安全编译原理）。 

## §2 技术/贡献

 ### 1. PfComp：利用二元决策图进行数据包过滤的经过验证的编译器（CPP 2024 at POPL 2024）
 - 作者：Clément Chavanon、Frédéric Besson、Tristan Ninet（Inria Rennes）。 
- 网站：https://popl24.sigplan.org/details/CPP-2024-papers/15/。 
- 想法：将无状态防火墙策略编译为 BDD，优化 BDD 形状，然后降低为 Clight（CompCert 的中间类 C IR）。 在 Coq 中证明整个管道正确，提取到 OCaml。 
- 结果：对于大型规则集，生成的代码优于顺序规则评估。 
- Mochi 相关性：PfComp 的“将 DSL 编译为 CompCert-IR”模式是嵌入 C 工具中的 Mochi-as-DSL 的可能 AOT 路径。 不是第一阶段，但值得注意。 

### 2. CHERI 能力机器的安全调用约定（POPL 2024 的 PriSC 2024）
 - 作者：Storme、Huyghebaert、Keuchel、Van Strydonck、Devriese。 
- 网站：https://popl24.sigplan.org/details/prisc-2024-papers/6/。 
- 想法：形式化并实现 CHERI 机器的安全调用约定，重点关注临时内存安全和良好括号控制流。 
- Mochi 相关性：CHERI 未来可能会成为 Mochi 的目标。 安全调用约定的故事对于沙盒式部署（例如，Mochi-as-WASI-replacement）很重要。 

### 3. 针对硬件故障注入的 C 程序的正式验证强化（CPP 2025 at POPL 2025）
 - 作者：Basile Pesin、Sylvain Boulmé、David Monniaux、Marie-Laure Potet（VERIMAG，格勒诺布尔）。 
- 网站：https://popl25.sigplan.org/details/CPP-2025-papers/10/。 
- 想法：将控制流检查和冗余插入 CompCert 编译的代码中以防御故障注入（激光、EM）。 证明强化保留了语义并提供了所需的保护。 
- 麻糬相关性：没有什么直接的。 对于遥远的将来的硬化目标 Mochi 部署（智能卡、安全飞地）非常有用。 

### 4. 编译器正确性研讨会（POPL 总体趋势）
 - CPP 2024-2025 对经过验证的编译器通道更加关注：CompCert 中的寄存器分配、CakeML 中的指令选择以及整数溢出分析。 
- 值得通过 POPL 同一地点的研讨会页面进行跟踪。 

### 5. Veri-CHERI 和相邻工作
 - POPL 2024-2025 有几篇 PriSC 论文，旨在针对托管 (Wasm) 和非托管 (CHERI-C) 设置进行经过验证的沙箱。 
- 如果我们走这条路，这些与 MEP-42 的“安全基线 JIT”问题相交叉。 

### 6. CertiKOS、CompCert 和 CakeML 会谈
 - POPL 2024-2025 主题演讲和邀请演讲多次以 CompCert (Xavier Leroy) 和 CakeML (Magnus Myreen) 作为规范的验证编译器参考。 
- 对于 MEP-42，实际要点：经过验证的编译原则上是可行的，但增加了一个数量级的工作量。 不适用于第一阶段。 

## §3 哪里闪光，哪里失败

 POPL 不是寻找快速而肮脏的发射器技术的错误场所。 POPL 论文往往要花费 10 倍的工作量来实施和提供验证保证，而我们在第一阶段基线中并没有为此付费。 

**POPL 2024-2025 的有用模式：**
 - 使用 CompCert/Clight 作为中间目标。 如果我们愿意发布 Clight 型 C，那么让我们基本上免费继承 CompCert 的经过验证的后端。 
- 基于 BDD 的 PfComp 模式表明 DSL 到 Clight 是一条可行的廉价正确性路径。 
- PriSC 行告诉我们，调用约定在形式上是易于处理的； 如果我们想在一篇论文中指定Mochi的CC，模板就存在。

** POPL 没有给我们什么：**
 - 基线 JIT 设计。 那属于 CGO 和 PLDI。 
- 廉价的代码生成技巧。 POPL 倾向于正确性，而不是速度。 

## §4 状态（2026 年 5 月）

 - 所有引用的论文均发表在 PACMPL 上，具有稳定的 DOI。 
- 截至 2025 年，CompCert 处于 3.x 系列，仍在积极维护。 
- CakeML 在 2024 年进行了重大更新，改进了寄存器分配证明。 
- CHERI Morello（Arm 的 CHERI 开发板）正在发货； PriSC 论文越来越多地在真实硅片上进行评估。 

## §5 Mochi 的工程成本

 对于第 1 阶段 MEP-42：零。 这些技术都不是必需的。 

对于假设的“验证 Mochi”工作：
 - 针对 CompCert Clight：约 6 个月（用 OCaml 重写编译器 3 或使用 C-via-textual-bridge）。 
- 在 Coq 或 Lean 中验证我们自己的后端：约 24 个月以上。 重大研究项目。 
- Mochi 模式匹配结构的基于 BDD 的优化：约 3-6 周。 易于处理。 

## §6 Mochi 适配说明

 -`compiler3/ir/`可以降低到 Clight 作为替代后端。 这是一条有吸引力的“经过验证的 Mochi”路径，其成本低于滚动我们自己的经过验证的后端。 
-`compiler3/opt/`是 PfComp 风格的 BDD 传递给 Mochi 的地方`match`表达式会消失。 
-`runtime/vm3/cell.go`并且竞技场模型还没有经过验证的对应模型； 需要新的 Coq/Lean 开发。 

## §7 MEP-42 的开放问题

 - 我们是否希望将可验证性作为第二阶段或第三阶段的目标？ 如果是，CompCert-Clight 是最便宜的途径。 
- 对于 CHERI/Morello 支持：第 3 阶段或更高版本。 
- 模式匹配代码生成：我们是否应该为 Mochi's 采用 PfComp 的 BDD 策略`match`构造？ 
- 调用约定规范：我们想要纸质的正式 CC，还是“匹配 System V”就足够了？ 

## §8 参考文献

 - POPL 2024 论文：https://popl24.sigplan.org/track/POPL-2024-popl-research-papers。 
- POPL 2025 论文：https://popl25.sigplan.org/track/POPL-2025-popl-research-papers。 
- PACMPL POPL 2024 期：https://dl.acm.org/toc/pacmpl/2024/8/POPL。 
- PACMPL POPL 2025 期：https://dl.acm.org/toc/pacmpl/2025/9/POPL。 
- CPP 2024：https://popl24.sigplan.org/home/CPP-2024。 
- CPP 2025：https://popl25.sigplan.org/home/CPP-2025。 
- CompCert：https://compcert.org/。 
- CakeML：https://cakeml.org/。
