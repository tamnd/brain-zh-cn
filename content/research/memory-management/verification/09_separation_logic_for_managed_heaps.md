---
title: "托管（GC）堆的分离逻辑"
description: "基于 Iris 的分离逻辑，具有空间积分、跟踪 GC 和 2025 IrisFit + Nextgen-Modality 系列。"
tags: ["memory-safety", "verification"]
weight: 90
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 麦克雷特等人。 **“GCSL：具有 GC 接口的低级程序的逻辑”**（基础，Iris 之前）。 https://ieeexplore.ieee.org/document/5970244/
 - 马迪奥和波蒂尔。 **“垃圾收集下堆空间的分离逻辑”**，POPL 2022 / PACMPL 6。 https://dl.acm.org/doi/10.1145/3498672 ； PDF https://cambium.inria.fr/~fpottier/publis/madiot-pottier-diamonds-2022.pdf
 - 沙盖罗、莫因、波蒂尔。 **“垃圾收集下堆空间的高级分离逻辑”**，POPL 2023 / PACMPL 7。https://dl.acm.org/doi/10.1145/3571218； PDF https://www.chargueraud.org/research/2022/space_with_gc/space_with_gc.pdf
 - Moine、Charguéraud、Pottier。 **“它适合吗？验证垃圾收集下并发程序的堆空间边界”** (IrisFit)，ACM TOPLAS 2025。https://doi.org/10.1145/3716312； PDF https://iris-project.org/pdfs/2025-toplas-willitfit.pdf
 - 温杜姆、乔治、伯克达尔、斯塔克、蒂马尼、布拉齐、塔巴罗。 **“下一代模态：分离逻辑中非帧保留更新的模态”**，CPP 2025。（Birkedal 小组。）
 - Iron (2019)：“Iron：管理高阶并发分离逻辑中的义务”——GC 语言的仿射分离逻辑。 
- Melocoton (Guéneau、Hostert、Spies、Sammler、Birkedal、Dreyer、OOPSLA 2023)：OCaml/C 边界的跨语言验证。 
- Lars Birkedal 个人笔记：他在雷诺时代的博士论文使用分离逻辑来验证复制 GC。 ETAPS 博客 https://etaps.org/blog/019-lars-birkedal/

 ## §2 索赔或机制
 在垃圾回收下推理堆*空间*（不仅仅是堆*正确性*）比在手动分配语言中推理堆空间更难，因为 GC 可以随时释放当前无法访问的对象的任何子集。 2022-2025年的“太空积分”逻辑序列通过以下中心思想解决了这个问题：

 - **空间积分**是代表*可用逻辑空间*的分离逻辑资源。 分配消耗积分； 逻辑释放产生它们。 
- **逻辑释放与物理释放分离。** 程序可以逻辑释放块（向验证者释放空间信用），而无需立即释放物理内存。 GC 最终赶上了。 
- **可达性是门。**只有当块不再从任何逻辑根可达时，才可以在逻辑上释放该块。 该逻辑通过*分配见证*来强制执行这一点——Vindum & Birkedal (2021) 介绍`ℓ ↦ □`作为一个标记，表示“这个位置在逻辑上可以被遗忘”。 

**IrisFit** (TOPLAS 2025) 将其扩展到**并发**。 技术难题：在任意线程交错下，持有陈旧根的休眠线程可以固定任意多不可恢复的内存。 IrisFit 通过引入验证程序运行时所需的语言功能来解决这个问题：**可能阻塞的内存分配**、**轮询点**和**受保护的部分**。 在这些条件下，逻辑保证在任何分配点，要么有足够的空间可用，要么程序处于 GC 可以释放足够空间的状态。 

**Nextgen Modality**（Birkedal 等人，CPP 2025）处理非帧保留更新 — 正是分代 GC 执行的操作类型（跨集合保留对象标识，但不保留前驱关系）。 这是将 Iris 式推理扩展到实际 GC 实现所需的最新技术原语。 

## §3 范围和限制
 **已涵盖。** 顺序和并发跟踪 GC。 空间边界验证（即“该程序在此 GC 下不会耗尽内存”）。 Treiber 堆栈式并发数据结构，其空间行为取决于同步。 Iris/Coq 机械化。 

**未涵盖。** 推理位于*语义*级别 - 用户根据 GC 抽象而不是现实世界的 GC 实现来证明他们的程序。 语义 GC 和实际的标记-清除/分代/并发 GC 之间的连接仍在组装中。 目前还没有端到端的“在 Iris 中验证真正的 Go 风格 GC”结果。 性能：这些是静态的“正确性”证明，而不是运行时检查； 它们不会告诉您 GC 在运行时实际执行的操作，只会告诉您程序遵循的界限。 

## §4 2026 年 5 月状态
 IrisFit + Nextgen-Modality + Melocoton 三重奏代表了 **2023-2025 年分离逻辑中 GC 验证的前沿**。 特别是 IrisFit (TOPLAS 2025) 是并发 GC 的前沿已发布工件。 这项工作在位于因里亚奥胡斯的 MPI-SWS 继续进行。 

该领域仍处于研究级阶段。 2024-2026 年的轨迹是弥合与真正 GC 实现的差距：Melocoton 处理 OCaml ↔ C 互操作，自然的下一步是 GHC-Haskell、MMTk 风格的模块化 GC 框架和 JVM 级 GC。 这些都还没有完成验证； IrisFit 配方可缩放至“模型 GC”，而不是（尚未）缩放至 G1 / Shenandoah / ZGC。 

## §5 成本
 IrisFit 和相关论文是**多人一年的博士论文工作**。 Madiot-Pottier 2022 基线约为 10 000 行 Coq； IrisFit 对于并发情况显着增加了更多功能。 对于小型并发数据结构，IrisFit 框架上的每个程序验证成本为数天到数周——与手卷 Iris 证明相比具有竞争力，但具有明确的空间核算。 

## §6 Mochi 改编说明
 该领域是**最接近 Mochi 实际问题领域的现有形式方法文献**。 Mochi 具有按类型划分的竞技场、计划的标记清除、代标记的 Cell 和 Go 实现的运行时。 IrisFit / GCSL / Iron 准确地回答了 MEP-41 *可能*提出的问题：“正式验证我们的标记-清除意味着什么？”。

- MEP-41 应**明确引用** IrisFit / 空间信用线作为最相关的理论体系，即使 MEP-41 本身没有进行机械化验证。 这是良好的“记录其位置”卫生：了解形式方法文献的读者会发现 Mochi 知道酒吧在哪里。 
- IrisFit 关于*轮询点*和*受保护部分*的见解直接适用：当添加标记-扫描时，Mochi 的 vm3 将需要类似的概念。 “Mochi 安全点”必须是这样一个点：(a) 所有活动 Cell 均已扎根并可被收集器观察到，并且 (b) 允许运行时提前生成。 即使稍后实施，MEP-41 也应为此保留语言。 
- Nextgen Modality 从概念上来说是竞技场标签和世代转换的*正确*模型：这些正是模态设计的非帧保留更新。 即使不使用正式模式，MEP-41 也可以将生成碰撞操作记录为“相对于旧单元的非帧保留”。 
- Melocoton 风格的跨语言推理是 Go ↔ Mochi FFI 的正确模板：Mochi 的 Go 管理堆和 Mochi 管理堆的交互方式非常类似于 OCaml 的 GC 堆和 C 的堆`malloc`堆。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该明确将 vm3 GC 安全点标识为 IrisFit 术语中的“轮询点”？ 这是很好的词汇并且免费。 
2. IrisFit 方法要求运行时公开语言保证的某些操作。 MEP-41 是否应该枚举 Mochi 保证字节码的运行时操作（分配、生成检查读取、生成检查写入、安全点）？ 这使得运行时/字节码契约变得明确。 
3. Nextgen-Modality 2025 的工作表明，“世代碰撞”已经得到了充分的正式研究。 是否值得一个简短的 MEP-41 附录来概述在出现代数碰撞时读取的 Cell 的操作语义？ 便宜且信息丰富。 
4. Mochi 尚未计划并发标记清除。 MEP-41 是否应该明确将并发性推迟到未来的 MEP，引用 IrisFit 作为添加并发性时*将*应用的模型？ 
5. Mochi 是否应该采用“空间积分”思想作为“运行时”规则——即，预算上限堆压力而不是任意的`OutOfMemory`恐慌？ IrisFit 显示了正式的回报； Mochi 可以借用 API。
