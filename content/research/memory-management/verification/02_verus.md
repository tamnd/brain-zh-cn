---
title: "维鲁斯"
description: "Microsoft Research 的 SMT 支持的 Rust 验证器是 2025-2026 年大规模验证系统软件的领先工具。"
tags: ["memory-safety", "verification"]
weight: 20
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - Lattuada、Hance、Cho、Brun、Subasinghe、Zhou、Howell、Parno、Hawblitzel。 **“Verus：使用线性 Ghost 类型验证 Rust 程序”**，OOPSLA 2023 (PACMPL 7)。 https://www.microsoft.com/en-us/research/publication/verus-verifying-rust-programs-using-linear-ghost-types/
 - 拉图阿达等人 **“Verus：系统验证的实用基础”**，SOSP 2024。https://dl.acm.org/doi/10.1145/3694715.3695952； PDF https://www.cs.utexas.edu/~hleblanc/pdfs/verus.pdf
 - AutoVerus（Wang 等人，OOPSLA October 2025），LLM 辅助证明生成。 https://www.microsoft.com/en-us/research/publication/autoverus-automated-proof- Generation-for-rust-code/
 - VeriStruct（Sun、Sun、Amrollahi、Zhang、Lahiri、Lu、Dill、Barrett、TACAS，2026 年 4 月），Verus 中数据结构模块的人工智能辅助验证。 
- Atmosphere (SOSP 2025)：使用 Verus 构建的经过验证的 Rust 内核。 
- 项目：https://github.com/verus-lang/verus； 教程 https://verus-lang.github.io/verus/guide/
 - MSR 项目页面：https://www.microsoft.com/en-us/research/project/practical-system-verification/publications/

 ## §2 索赔或机制
 Verus 是 Rust 子集的 **基于 SMT 的演绎验证器**。 程序员将规范（前置条件、后置条件、不变量、终止的减少子句）写入`spec`/`proof`/`exec`Rust 语法中嵌入的模式规则。 Verus 将这些编码为验证条件，并通过其编译`air`IR 到 Z3，并报告“已验证”或反例。 验证是完全静态的； 不添加运行时检查； 证明和规范代码在代码生成之前被删除。 SOSP 2024 的口号是“用 Rust 实现低级系统代码的完整功能正确性，并提供系统研究人员可以接受的证明开销”。 

Verus 的独特贡献是它在 Rust 中使用了**线性幽灵类​​型**（又名跟踪权限）。 一个`tracked`权限令牌代表访问一段内存或一段状态的权利，Rust 借用检查器免费传播它。 这让 Verus 无需专用的分离逻辑层即可证明有关指针、原始内存和并发数据结构的丰富属性。 

## §3 范围和限制
 **涵盖。** 顺序和并发 Rust 代码的功能正确性，包括：分布式系统（IronKV / IronSync 系列）、操作系统页表实现、NUMA 感知并发数据结构复制、崩溃安全持久存储、NR（节点复制）内存分配器、哈希图实现、IronShield / 验证的虚拟机管理程序组件。 

**未涵盖。** Verus 尚未处理完整的安全 Rust 表面（具有完整通用性的关联类型的特征受到限制；闭包的支持有限；某些生命周期模式尚未自动化）。 Verus 不提供基础的 Coq 证明； 人们必须信任 Verus 对 Z3 的编码并信任 Z3 本身。 Verus（今天）不验证 Rust 编译器，因此信任链触底于`rustc`+ LLVM + Z3 + Verus 自己的验证器。 

## §4 2026 年 5 月状态
 **工业用途。** OSDI 2024 上三篇最佳论文中的两篇是基于 Verus 构建的； SOSP 2025 的 Atmosphere 是使用 Verus 进行验证的内核。 Verus *已在 Microsoft 和 Amazon 进行工业应用*。 SymCrypt（微软在 Windows、Azure、Xbox 中使用的生产加密库）正在通过 Aeneas 的努力逐步从 C 移植到经过 Verus 验证的 Rust。 AWS 将 Verus 与 Kani 一起用作其 Nitro 和 Firecracker 安全堆栈的组件。 Verus 继续按常规节奏发布； GitHub 存储库非常活跃。 AutoVerus 和 VeriStruct 代表了 2025-2026 年使用法学硕士来降低规范/证明负担的路线。 

## §5 成本
 SOSP 2024 论文报告了一个总共 **6.1K 行 Rust 实现和 31K 行证明**的语料库——对于完全验证的系统代码来说，证明与代码的比率大约是 5 倍。 这比基于 Coq 的验证要好得多（CompCert 在发布时约为 30 倍），但成本仍然很高。 AutoVerus (OOPSLA 2025) 是明确的回应：LLM 驱动的证明生成减少了工程师履行日常功能正确性义务的工作量； 报告的成功率在简单的数据结构练习中接近人类表现，但在并发不变量方面却下降了。 

对于典型的 Mochi 规模模块（约 1000 个 LOC），专家 Verus 用户报告称，需要 **几周** 的时间来进行全面验证，一旦团队流畅，就会减少到几天的时间。 这在质量上比 Iris/RustBelt 便宜，但在质量上比`cargo test`。 

## §6 Mochi 改编说明
 如果 Mochi 稍后想要验证 vm3 运行时的部分内容，Verus 是最现实的车辆，*但 MEP-41 本身不需要承诺使用它*。 相关适配：

 - Verus 是为 Rust 编写的，而不是 Go。 Mochi 的 vm3 运行时是 Go 托管的。 直接端口不在范围内； MEP-41 不应承诺 Verus 集成。 
- 然而，Verus *词汇* (`spec`,`proof`,`exec`、跟踪权限、减少子句）清楚地映射到 MEP-41 应如何记录单元不变保留：每个运行时入口点都可以在（arena_tag、generation、slab_idx）完整性上使用前/后非正式注释，即使这些注释是注释而不是经过验证的语句。 
- 如果 Mochi 将安全关键型内核（例如，标记清除根扫描器或 JIT 权限翻转器）迁移到 Rust，Verus 是验证它的主要候选者。 MEP-41 应该通过“不”将特定于 Go 的假设烘焙到 Cell 表示不变量中来保持这扇门敞开。 
- Verus 的跟踪许可习惯用法是模拟“在这一代改变这个竞技场位置的权利”的自然方式； 从这个意义上说，MEP-41 应该将单元记录为道德上的“能力”。 

## §7 MEP-41 的开放问题
 1. 作为 MEP-41 附录附加的 vm3 单元操作的*非机械化*“Verus 风格规范”是否有价值？ 它不会被机器检查，但会迫使作者写下不变量。 
2. Mochi 是否想仅凭借字节码语言保证，或者还凭借（未经验证但可检查的）运行时不变量来声明 CISA / NSA“内存安全”类别的资格？ Verus 比较在这里很有用，因为 Verus 显示了“已验证”实际为您购买的产品。 
3. MEP-41 是否应该明确跟踪 AutoVerus / VeriStruct 2025-2026 轨迹作为未来的工作，以防 LLM 辅助验证变得足够便宜以进行改造？ 
4. Verus + SymCrypt 移植表明经过验证的 Rust 正在取代 C，而不是 Go。 MEP-41 是否应该将 Mochi 的 Go 运行时视为过渡位置而不是永久的架构承诺？
