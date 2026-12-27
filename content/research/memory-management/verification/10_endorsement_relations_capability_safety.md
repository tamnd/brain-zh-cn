---
title: "能力-机器形式主义和背书关系"
description: "Cerise、CHERI-C Coq 内存模型和功能安全逻辑关系作为基于句柄的运行时背后的形式模型。"
tags: ["memory-safety", "verification"]
weight: 100
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - Cerise (logsem/cerise)：基于 Iris 的 Coq 机械化功能机。 https://github.com/logsem/cerise
 - **“Cerise：存在不可信代码的情况下对能力机器进行程序验证”**，ACM 杂志 (JACM)，2023 年。https://dl.acm.org/doi/10.1145/3623510
 - 帕克，派等人。 **“用于验证的正式 CHERI-C 语义”**，TACAS 2023； **“用于验证时间安全性的 CHERI C 内存模型”**，CPP 2025。 
- CHERI 硬件沿袭：Watson 等人，CHERI ISA 报告，硬件采用 ARM Morello 和 Microsoft CHERIoT。 
- 基于 Sail 的机械化 CHERI-MIPS / CHERI-ARM ISA 模型，具有通过翻译生成的 HOL4 / Isabelle / Coq 后端。 
- CHERI-Y86 (FMCAD 2025)：配备 CHERI 的 Y86 的 ACL2 形式化。 https://repositum.tuwien.at/bitstream/20.500.12708/219552/1/Kwan-2025-A%20Formal%20Y86%20Simulator%20with%20CHERI%20Features-vor.pdf
 - 较低层理论：Devietti / Pierce 功能逻辑（Cap-OS 系列）和 Devietti 硬件限制指针工作。 
- CHERI 的组合符号执行（OOPSLA 2025）：https://arxiv.org/pdf/2508.15576

 ## §2 索赔或机制
 能力机是一种硬件/架构模型，其中每个指针都被 **能力** 替换：一个包含（基础、绑定、权限、[身份/对象类型]）的不可伪造的元组。 硬件强制加载/存储只能触及功能授权的区域，并且功能不能从原始位合成 - 它们被标记并且必须通过*单调*操作（收缩和传递，无扩展）从现有功能派生。 

CHERI 是现实世界中占主导地位的能力架构； Morello (ARM) 和 CHERIoT (Microsoft) 是硅实现。 针对 CHERI（FreeBSD CheriBSD、Linux CHERI 端口、Morello 标记库）的软件堆栈获得*强大的空间内存安全*，并且通过撤销，可以在硬件级别免费获得*强大的时间内存安全*。 

基于 Iris 的 **Cerise** 逻辑是领先的形式模型：它在简化的 CHERI 式 ISA 之上实例化 Iris，并定义一个*一元逻辑关系*，捕获“此功能可以安全地与不受信任的代码共享”。 一个功能是安全的，当且仅当它不能用于使程序的任何逻辑不变量无效。 这种逻辑关系是正式的“能力-安全”声明，在对象能力理论的语言中通常称为“认可关系”。 

CPP 2025 CHERI-C 内存模型论文还验证了“临时”安全性——在释放时撤销的功能随后无法使用的属性。 

## §3 范围和限制
 **涵盖。** Cerise：受 CHERI 启发的小型 ISA，具有足够的功能（密封、权限单调性、局部性、不可信代码交互）来机械地证明能力安全定理。 CHERI-C：CHERI 硬件上的真实 C 语义，具有经过验证的时间安全性。 基于 Sail 的 ISA 模型：可在 HOL4 / Isabelle / Coq 上使用的生产级 ISA 规范。 

**未涵盖。** Cerise 简化了完整的 CHERI 功能集。 单一证明框架中的完整 CHERI-RISC-V 或 CHERI-ARM/Morello 机械化仍在进行中。 性能/微架构状态（缓存、推测）通常超出范围——这些是功能模型。 侧信道阻力*不是* CHERI 的保证。 

## §4 2026 年 5 月状态
 **CHERI 正在发货硬件。** Microsoft 已推出 CHERIoT 作为开源嵌入式系统架构。 ARM 的 Morello 硬件用于研究。 生产操作系统支持（CheriBSD）成熟； 生产 Linux 支持正在进行中。 机械化 CHERI-ISA 模型 (Sail) 是 CHERI 实施者和软件移植者使用的参考规范。

Cerise已达到JACM发表； CHERI-C 内存模型验证在 CPP 2025 上进行（CPP 2026 已进一步机械化）。 OOPSLA 2025 组合符号执行工作是最新的正式 CHERI 工具。 该空间足够成熟，*新的*机械化项目可以插入 Sail + Iris + CHERI-C 语义，而不是从头开始构建。 

## §5 成本
 Cerise 和 CHERI-C 都是多人年的博士研究成果。 *使用*CHERI（将现有的 C 代码库移植到 CheriBSD/Morello）的成本在 CHERI 论文中报告为，对于兼容的 C，代码更改的个位数百分比较低，而对于滥用整数指针转换的代码，则要高得多。 真实 CPU 上 CHERI 的硬件成本为个位数百分比区域（内存中的额外标记位、稍宽的寄存器文件）。 

## §6 Mochi 改编说明
 这是 MEP-41 所反对的**最重要的形式方法领域**。 Mochi 的 Cell 表示*实际上是一种软件功能*：一个不可伪造的 64 位句柄，其有效性在每次取消引用时都会受到检查。 arena-tag字段在道德上是CHERI的object-type/sealing字段； 生成字段是CHERI撤销机制； 平板索引是基础内的偏移量。 

- MEP-41 应**在 Cerise 词汇表中明确将 Mochi 定位为软件功能机器**。 这并非夸大其词——而是对设计的准确技术描述。 4 位竞技场标签是*类型印章*； 12 位生成是一个*时间安全标签*； 32位slab索引是一个*有界偏移量*； 单元的不可伪造性（没有 Mochi 源操作可以从任意位合成单元）是能力安全属性。 
- 背书关系/能力安全词汇直接映射到“Cell 有效意味着什么？”。 MEP-41 可以声明：“如果每次取消引用都会成功针对其标记（竞技场、生成）或产生已定义的错误，则 Cell 可以安全地传递到任意 Mochi 代码。” 这是 Cerise 用简单英语表示的一元逻辑关系语句。 
- CHERIoT 比较是两者中更实用的一个：CHERIoT 的目标是 64 位功能太大的嵌入式系统。 Mochi 的 64 位 Cell 处于相同的设计范围内。 MEP-41 可以声称具有“家族相似性”，但不声称具有硬件级别的强制执行。 
- Mochi 的执行是*软件*，而不是硬件。 这是一个真正的区别：足够狡猾的`unsafe`运行时的Go片段可以伪造一个Cell。 MEP-41 必须诚实地对待这一点——能力安全声明是在 Mochi 语言层，而不是在硅层。 Cerise / CHERI-C / CHERIoT都在硬件上强制执行，严格来说更强。 
- **最强大的单一举措** MEP-41 可以做出：明确引用 Cerise 作为 Mochi 在软件中所做的事情的正式模型。 即使是“此设计是能力机器系列的软件模拟；有关正式说明，请参阅 Cerise (JACM 2023)”的一段话对于 PL 社区的任何读者来说都是巨大的文献价值。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该对 Cell 使用术语“软件能力”，并明确引用 Cerise 和 CHERI？ 这是目前价值最高的廉价举措。 
2. (arena_tag、generation、slab_idx) 布局是否应该记录在*功能机器词汇表*（类型密封、撤销标签、有界偏移）中，而不是临时名称中？ 便宜的重命名，巨大的易读性胜利。 
3. 除了“内存安全语言”之外，Mochi 是否还想声明获得 CISA / NSA / OMB 分类中的“CHERI / 能力机器”软件防御类别的资格（请参阅行业文件）？ Cerise 开创了先例，即即使在软件中实现，能力故事也具有独立意义。 
4. MEP-41 是否应该承诺“if-Mochi-runs-on-CHERIoT”未来工作声明，预计 CHERI 硬件将让 Mochi 在硅中而不是在 Go 中强制执行其 Cell 不变式？ 
5. Cerise逻辑关系是“与不受信任的代码安全共享”。 Mochi 类似物“可以安全地跨 FFI 边界共享”。 MEP-41 是否应该以能力安全条款规定 FFI 细胞处理合同？
