---
title: "CompCert 和验证编译器工具链"
description: "生产级正式验证的 C 编译器、CompCertO / Owlang 系列，以及为什么它对于 JIT 验证很重要。"
tags: ["memory-safety", "verification"]
weight: 60
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 勒罗伊。 **“现实编译器的形式验证”**，CACM 2009； 全面开发 https://compcert.org ； 来源 https://github.com/AbsInt/CompCert
 - 2022 年 ACM 软件系统奖、ACM SIGPLAN 编程语言软件奖。 
- CompCertO 系列：Koenig & Shao，**“CompCertO：编译经过认证的开放 C 组件”**，PLDI 2021； 张、王、吴、Koenig、邵，**“开放模块之间直接细化的完全可组合且充分验证的编译”**，POPL 2024。 
- CompCertOC (PLDI 2025)：使用共享堆栈验证多线程程序的编译。 https://jhc.sjtu.edu.cn/~yutingwang/files/papers/pldi25-tr.pdf
 - 3D细化代数（POPL 2025）：https://jhc.sjtu.edu.cn/~yutingwang/files/papers/popl25.pdf
 - **Owlang**（2025 年 10 月 arXiv 2510.10015）：“通过验证和验证编译对程序安全进行端到端组合验证”——受 Rust 启发、在 CompCertO 之上验证所有权语言的编译。 
- VST（普林斯顿验证软件工具链）使用 CompCert：https://github.com/PrincetonUniversity/VST
 - 2025 年行业使用：康奈尔大学使用 CompCert`clightgen`验证模逆例程`libsecp256k1`对于比特币。 

## §2 索赔或机制
 CompCert 是一个 C 编译器，其整个后端（16 次传递、10 种中间语言）在 Coq 中**通过机械方式证明是正确的**：生成的程序集的行为与源 C 语义所规定的完全一样。 该定理涵盖了 C99 的大部分子集以及标准优化，并针对 PowerPC、ARM、x86 和 RISC-V。 

CompCertO 将 CompCert 从整个程序编译扩展到具有直接改进的“开放”模块，以便人们可以验证 C 模块并将其与另一种经过验证的语言的输出链接起来。 CompCertOC (PLDI 2025) 将其扩展到具有共享堆栈的并发程序。 3D 细化代数 (POPL 2025) 统一了这些细化。 

**Owlang** 是 2025 年的顶峰：一种通过 CompCertO 链编译的受 Rust 启发的小型所有权语言。 Owlang 前端执行*所有权检查*（借用检查器的片段），完整的编译链保留“开放安全”，这是一种在模块边界组成的基于模块化不变的安全定义。 至关重要的是，证明表明：在所有权检查之后，*一直到组装*，不可能出现临时内存错误。 

对于 JIT 验证，类似的工作是**FM-JIT**（Barrière 等人），它使用 CompCert 的验证后端动态生成本机代码。 JIT 在翻译后的 RTL 上调用 CompCert 的后端来生成 x86 代码，将其安装在可执行内存页面中，并且不纯的部分（内存权限、代码安装）被分解为指定的原语。 FM-JIT 是**经过验证的即时编译**最有力的存在证明。 

## §3 范围和限制
 **涵盖。** C99 (CompCert C) 的正式大型子集、大多数标准优化、三个或四个 ISA。 CompCertO 扩展到模块级组合； CompCertOC 到具有共享堆栈的线程； Owlang 到类似 Rust 的所有权前端。 FM-JIT 涵盖具有动态本机代码生成的模型 JIT。 

**未涵盖。** CompCert 不验证 C 标准库、操作系统、链接器或硬件。 CompCert“无误编译”，但针对未经验证的规范并非“无错误”。 CompCert 既不涵盖所有 C 语言，也不涵盖实际行业使用的 LLVM 工具（LLVM 仅具有新生的形式语义工作）。 部分涵盖了 C11/C++11 宽松内存模型中的并发性（Compositional CompCert、CompCertOC）。 FM-JIT是一个模型JIT，而不是一个生产引擎； 它在功能覆盖范围上还无法与 V8 或 HotSpot 相匹配。 

## §4 2026 年 5 月状态
 **安全关键的航空航天/汽车领域的生产级。** AbsInt 销售带有维护功能的商业 CompCert； 它用于航空、铁路、汽车和核领域，其中 DO-178C / IEC 61508 / EN 50128 认证很重要。 开源 CompCert 仍然是一个活跃的研究目标，具有多个博士论文规模的扩展。 

CompCertO / CompCertOC / 3D-refinement / Owlang 系列 (2021-2025) 是一个持续的研究弧，每年都会产生 1 级 PLDI / POPL 论文。 具体来说，Owlang（2025 年 10 月）是第一个经过验证的编译器，从类似 Rust 的所有权语言到汇编，具有**端到端内存安全保护，包括借用检查保证**。 

FM-JIT 和相关的已验证 JIT 系列尚未投入生产，但是最接近“验证 Mochi 的 vm3jit”的现有工作。 CakeML 小组的 PLDI 2024 主题演讲将 JIT 验证称为开放研究方向。 

## §5 成本
 CompCert 本身大约是用于验证后端的 **100 000 行 Coq**，积累了大约 20 年。 CompCertO/OC/Owlang 系列的每次延期通常为 1-3 个博士年。 这是正常发展无法承受的； 价值主张是结果“一次性付费”并重复使用。 

对于应用程序：使用 VST 在 CompCert 之上验证单个重要的 C 函数需要专家花费数周的时间。 康奈尔大学`libsecp256k1`模块化逆验证是一个多人月的工作。 

## §6 Mochi 改编说明
 CompCert 及其后代是 MEP-41 中的 **黄金标准 Mochi 不会满足，也无需假装满足**。 相关适配：

 - vm3jit 是未经验证的机器代码生成。 CompCert / FM-JIT 显示经过验证的等效项的样子； MEP-41 应该“承认”这一差距，并且“不”声称依赖于 JIT 代码正确性的内存安全保证。 MEP-41 安全故事必须触底：“JIT 是可信运行时的一部分；JIT 中的错误可能会违反内存安全；我们通过模糊测试来缓解`unsafe`- 进行审查，并通过禁用 JIT 的可选功能。”
 - Owlang 的“开放安全”框架“正是”Mochi 想要的：跨模块边界保留的可组合安全属性，包括用不同语言编写的模块。 即使 Mochi 没有经过验证的编译器，MEP-41 也应该非正式地采用 Owlang 词汇表。 Mochi 的相关不变量：跨 FFI 边界移交的每个 Cell 都保留（arena_tag，代）完整性。 
- 对于长期路线图：如果 Mochi 想要实现端到端形式验证，FM-JIT + Owlang + CompCertO 就是架构模板。 那是几个欧洲议会议员的距离。 
- *现在*：MEP-41 应明确声明 Mochi 的 TCB 包括 Go 编译器、Go 运行时（特别是 GC）、Mochi vm3 标记-清除和 vm3jit，并且验证声明是“假设运行时正确的字节码语言的类型安全”，而不是“端到端机器代码正确性”。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该明确区分“源 Mochi 的类型安全性”（在范围内）和“编译器/运行时正确性”（在范围外，被视为 TCB）？ 
2. FM-JIT 模型将不纯的 JIT 分解为指定的原语。 vm3jit 的接口是否应该被记录为一小组*指定的原语*（分配执行页面、安装代码、刷新i缓存），即使它们未经验证？ 映射到 FM-JIT 模式的廉价文档。 
3. Owlang 的所有权检查器通行证是*前端*检查，而不是后端不变式。 Mochi 的类似物是字节码验证 - MEP-41 是否应该像 Owlang 提升其检查器一样将 vm3 字节码验证器提升为“命名的、可单独讨论的组件”？ 
4. Mochi 是否应该签署在未来的 MEP 中以 FM-JIT + CompCertO 作为模板生产经过验证的 vm3 的长期计划？ 或者永久声明验证超出范围并依靠 Mochi 源层的内存安全构造是否更诚实？
