---
title: "MMTk 和 LXR"
description: "一个将 GC 计划与策略完全分开的研究框架，加上 LXR 收集器，证明了 stop-the-world RC+mark-region 设计可以在尾部延迟方面击败工业并发 GC。"
tags: ["memory-safety", "runtime"]
weight: 50
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **MMTk（内存管理工具包）。** Stephen M. Blackburn 等人，澳大利亚国立大学。 最初是一个 Java 框架（Blackburn、Cheng、McKinley，2004 年），用 Rust 重写为`mmtk-core`（~2018 年至今）。 https://www.mmtk.io/，https://github.com/mmtk/mmtk-core。 
- **LXR —“低延迟、高吞吐量垃圾收集。”** Wenyu Zhu、Stephen M. Blackburn、Kathryn S. McKinley。 *PLDI 2022*，圣地亚哥，2022 年 6 月，第 76-91 页。 https://www.steveblackburn.org/pubs/papers/lxr-pldi-2022.pdf。 
- 最近的跟进：Zhao、Blackburn、McKinley，“工作包：GC 软件工程、优化和创新的新抽象”，*OOPSLA 2025*。 
- MMTk 正在生产：V8（实验性）、Ruby（CRuby 3.4 模块化 GC，2025）、Julia（实验性）和一些研究解释器。 
- LXR 构建：https://github.com/wenyuzhao/lxr-builds。 

## §2 机制

 **MMTk** 是一个*计划-政策分离*模型：
 - **策略**是具体的堆管理策略：`MarkSweepSpace`,`CopySpace`,`ImmixSpace`,`LargeObjectSpace`,`ReferenceCountSpace`等等。每个策略都拥有一块连续的地址空间，并回答诸如“这个地址是你的吗？”之类的问题。 和“追踪这个物体”。 
- **计划**将策略连接到一个完整的收集器中：例如`GenImmix`= 年轻的 CopySpace + 旧的 ImmixSpace + 大的 LOS。 添加新的收集器意味着编写数百行 Rust 来粘合现有策略，而不是从头开始重写分配器。 
- 主机 VM（“绑定”）通过固定的 C/Rust ABI 调用 MMTk，以进行分配、写屏障、mutator/GC 握手和根扫描。 这就是 Ruby VM 和 JVM 共享相同内容的方式`MarkSweepSpace`执行。 

**LXR** 就是这样一种计划： **L** 效率关键 **I**mmi**X** 具有 **R** 参考计数。 它结合了：
 - **标记区域堆** (Immix, Blackburn & McKinley 2008)：通过行粒度回收分配到 32 KB 区域； 通过基于游标的碰撞分配将复制“机会主义”地发生到回收行中。 
- **引用计数作为快速路径。** 每个对象在行元数据中携带一个 2 位 RC 字段（0 = 空闲、1、2、3+）。 大多数回收来自 RC 达到零，而不是来自跟踪。 
- **时间粗化。** LXR 不是每次指针写入一次 inc/dec，而是对每个 mutator 日志缓冲区进行批量修改，因此 1000 次写入支付 ≤ ~10 个原子操作。 
- **并发递减。** 当单链表死亡时，递归 dec 被卸载到 GC 线程，因此 mutator 永远不会看到长链。 
- **备份跟踪。** 定期的停止世界跟踪捕获循环并确认 RC 声明的死亡对象。 

PLDI 2022 论文表明，在测试的每个延迟关键基准测试中，LXR 提供**比 Shenandoah 和 ZGC** 更低的尾部延迟，同时匹配 G1 吞吐量。 Shenandoah 在 1.3× 和 2× 堆上的速度分别下降了 77% 和 37%。 反直觉的标题：**一个停止世界的收集器可以在尾部延迟上击败并发收集器**，因为并发工作会污染变异器缓存并使工作集膨胀。 

## §3 内存安全属性

 与任何现代跟踪/RC 混合体相同：托管对象上的完全可达性和精确的时间安全性。 RC 快速路径可针对常见情况提供立即回收； 周期性跟踪堵塞了 RC 循环漏洞。 

除了主机虚拟机已经强制执行的内容（边界检查）之外，LXR 没有添加新的空间安全故事。 

## §4 生产状况（2026 年 5 月）

 - **MMTk 本身。** CRuby 的生产或接近生产（Ruby 3.4 版本添加了模块化 GC 基础设施，MMTk 作为一种选择）。 积极的研究支持：OpenJDK（第三方堆）、V8、Julia、Octave 的解释器、几个大学虚拟机。 
- **LXR.** 尚未作为默认 JVM 收集器提供，但可作为夜间 OpenJDK 构建 (wenyuzhao/lxr-builds) 以及作为学术比较的基准目标。 我能找到的任何后续论文都没有推翻 PLDI 2022 的结果。 
- 该团队发布了 2024-2025 年间的增量改进（OOPSLA 2025“工作包”），以细化 GC 线程调度并降低新计划的工程成本。 

## §5 成本

 - **吞吐量。** LXR 在大多数工作负载上与 G1 相匹配或优于 G1（它具有 G1 级吞吐量，但延迟更好）。 
- **内存。** 标记区域每个字使用约 1 位元数据； RC 为每个对象添加 2 位。 谦虚的。 
- **延迟。** 暂停很短（在大多数测量中为亚毫秒）并且是可预测的，因为它们只进行根扫描+递减列表处理。 
- **并发成本。** LXR 积极利用并行性（并行标记、并行 dec 处理），但在 GC 暂停期间，变异器是单线程的。 
- **工程成本。** 在 Rust 中实现一个*新的 MMTk 计划确实很小（比较：在 HotSpot 中实现一个新的收集器需要几个月的时间）。 

## §6 Mochi 适配说明

 MMTk 的 **计划-策略分离** 是最好移植到 vm3 的教训。 今天 MEP-40 计划：
 - 每种竞技场类型一个分配器代码路径（`AllocString`,`AllocList`，...）。 
- 第 6 阶段的一项标记-清除策略，硬编码。 

例如，策略抽象可以让我们将`kArenaString`和`kArenaBytes`在复制压缩器下（不可变字节数组压缩得很漂亮），同时离开`kArenaList`和`kArenaStruct`在空闲列表重用下。 混凝土最小补丁：

 1. **介绍一个`Policy`接口在`runtime/vm3`。** 方法：`Alloc(size) HandleIndex`,`Free(idx)`,`Mark(idx)`,`Sweep()`,`Compact() (optional)`。 每个竞技场（MEP-40 §6.2）都有一个`Policy`字段而不是从单个字段继承`Arena`类型。 默认策略是现有的空闲列表策略。 这是一个重构`arenas.go`和`alloc.go`。 
2. **添加一个`kPolicyCompact`对于第 6 阶段中的不可变字节区域**。字符串、字节和 bignum 有效负载可以被压缩，因为它们的句柄不是指针，并且重定位是在支持切片内部进行的（slab 索引不会改变，只有可变大小有效负载的 in-slab 偏移量）。 
3. **LXR 的延迟递减。** 当 MEP-41 以珀修斯式着陆时`OP_DROP_HANDLE`（参见文件01），将索引附加到一个小环形缓冲区而不是运行`Free`同步地。 Goroutine 会耗尽 mutator 切片之间的缓冲区。 这可以在不更改语言模型的情况下处理“长唯一列表崩溃”暂停危险。 

这与 Mochi 的精神并不冲突。 无论如何，Go 的运行时拥有支持切片； MMTk 风格的策略插件只是内部重构。 

## §7 MEP-41 的开放问题

 - vm3 的策略接口应该是 Go 接口类型（因此虚拟调度），还是每个竞技场的编译时单态化？ PLDI 工作包论文表明，仔细的工程设计比接口成本更重要。 
- 我们能否准确地重现 LXR 的“RC + 机会主义轨迹”，或者更简单的 Perceus 风格的精确 RC 足以满足 Mochi 的堆形状？ 
- 如果我们的 RC 是精确且静态插入的，那么 LXR 式时间粗化（通过日志缓冲区批量递增/递减）会给我们带来什么吗？ 可能不会——胜利属于不精确/保守的 RC。 
- 政策抽象应该在 MEP-40 第 6 阶段的标记清除之前还是之后落地？ 最干净的是以前，但需要时间安排。 

## 来源

 - [LXR PLDI 2022 论文 PDF](https://www.steveblackburn.org/pubs/papers/lxr-pldi-2022.pdf)
 - [Stop-the-World GC 击败并发：PLDI'22 上的 LXR（悬空指针）](https://danglingpointers.substack.com/p/low-latency-high-throughput-garbage)
 - [GitHub 上的 mmtk-core](https://github.com/mmtk/mmtk-core)
 - [Ruby 3.4 模块化 GC 和 MMTk (Rails at Scale)](https://railsatscale.com/2025-01-08-new-for-ruby-3-4-modular-garbage-collectors-and-mmtk/)
 - [LXR 为 OpenJDK 构建](https://github.com/wenyuzhao/lxr-builds)
 - [使用 MMTk (Octave Larose) 将 GC 添加到基于 Rust 的解释器](https://octavelarose.github.io/2025/01/30/mmtk.html)
