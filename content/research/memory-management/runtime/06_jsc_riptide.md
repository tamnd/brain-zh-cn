---
title: "JavaScriptCore——激流"
description: "WebKit 的后退波前并发垃圾收集器。 在 JS 运行时标记对象，在落后时限制分配，并使用逻辑版本控制来跳过清除位图。"
tags: ["memory-safety", "runtime"]
weight: 60
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Riptide.** Filip Pizlo 和 Apple 的 JavaScriptCore 团队。 在 WebKit r209827 中引入，2017 年 1 月 30 日的博客文章：https://webkit.org/blog/7122/introducing-riptide-webkits-retreating-wavefront-concurrent-garbage-collector/。 
- 2022 年的配套博客：“从头开始了解 JavaScriptCore 中的垃圾收集”，https://webkit.org/blog/12967/understand-gc-in-jsc-from-scratch/。 
- 相关深入探讨：“并发 JavaScript：它可以工作！” https://webkit.org/blog/7846/concurrent-javascript-it-can-work/。 
- 来源：`Source/JavaScriptCore/heap/`在 https://github.com/WebKit/WebKit 中。 

## §2 机制

 Riptide 是 JSC 中 JS 对象的**并发、并行、非压缩、分代**标记-清除收集器。 

关键部分：

 1. **与变异器同时标记。** GC 线程在 JS 代码运行时遍历对象图。 为了防止变异器“超越”收集器，Riptide 使用了**后退波前写入屏障**：当 JS 代码将引用写入指向白色（未标记）对象的黑色（标记）对象时，屏障*取消标记*（后退）父对象回到灰色，迫使 GC 重新访问它。 这是更常见的 Yuasa 快照屏障的双重功能，也是 Riptide 将并发跟踪和分代跟踪与一个屏障统一起来的原因。 
2. **保守的根扫描。** C++ 堆栈、寄存器和 JIT 溢出的局部变量会被保守地扫描 — 每个字都会根据堆的对象起始位图进行检查。 这意味着 JSC、C++ 帮助程序和 JIT 代码可以在任何本地保存原始对象指针，而无需与 GC 合作。 
3. **粘性标记世代模式。** 没有移动的年轻一代。 相反，在完整 GC 之后，标记位*不会*被清除； 带有粘痕的物体是旧的。 “Eden”集合仅遍历未标记的（=新分配的）集合。 这模拟了没有复制苗圃的世代行为。 
4. **时空调度程序。** 如果变元的分配速度快于收集器标记，则调度程序会缩小变元的时间配额，直到其停止，作为退化情况回退到 STW。 如果没有这个，JSC 测得内存爆炸高达 5 倍。 
5. **逻辑版本控制。** GC 周期之间不会清除标记位图。 相反，全局“逻辑版本”计数器会递增。 位图读取与版本进行比较； 过时的位图被视为零，直到在第一次写入时物理上延迟清除。 这跳过了传统标记清除中最大的每周期成本之一。 
6. **最多 8 个线程的并行打标。**

 ## §3 内存安全属性

 JS 对象的可达性-精确的时间安全性。 UAF 不可能从 JS 表面出现。 保守的堆栈扫描意味着收集器无法移动对象（不压缩），用一些堆碎片换取与本机代码自由集成的能力。 

**Gigacage** 缓解措施（一个单独的 JSC 功能）位于底层：类型化数组后备存储和 JSValue 缓存位于专用的 32+GB 虚拟区域中，因此 JSObject 上的 UAF 不会授予完整的进程内存 R/W。 

## §4 生产状况（2026 年 5 月）

 自 2017 年以来，Riptide 一直是默认的 JSC 收集器，并自那时起在每台 Apple 设备的 Safari 中提供。 JSC 还可以在许多嵌入式环境中运行（PlayStation、历史上的 Nintendo Switch 固件、各种 IoT）。 2022 年 WebKit 深入研究仍然是规范文档； 尽管错误修复和障碍优化定期进行，但此后没有发布重大的架构改革。 

注意：并发 GC 本质上会受到微妙的竞争的影响。 Riptide 已经有几个来自收集器-变异器交错的历史 CVE（例如 RET2 / Pwn2Own 2018`Array.prototype.reverse`）。 这些是错误类问题，而不是设计缺陷。 

## §5 成本

 - **吞吐量。** JetStream 在 Riptide 的引入基础上提高了 5%（splay-latency 子测试提高了 5 倍）。 相对于完美调整的 STW 收集器，Riptide 会消耗吞吐量，但对于交互式 JS 来说，延迟的好处是巨大的。 
- **内存。** 适度的屏障元数据； 保守扫描强制非压缩设计，因此碎片可能会在长期运行的 JS 上下文中增长。 
- **延迟。** 暂停通常 ≤ 1 毫秒。 即使在分配风暴下，时空调度程序也会限制最坏情况的行为。 
- **缓存占用空间。** 专门引入了逻辑版本控制，以防止每个周期清除位图造成的缓存污染。 

## §6 Mochi 适配说明

 Riptide 是为*动态类型*、*保守堆栈扫描*、*无需 JIT 合作*设置而构建的 - 与 vm3 完全相反，vm3 是静态类型的，并且主机语言 (Go) 拥有后备内存的 GC。 一些具体的教训仍然存在：

 1. **标记位图的逻辑版本控制（MEP-40 §9.2，第 6 阶段）。** vm3 计划的标记清除需要清除周期之间的标记位。 将每周期位图清除替换为存储在每个区域中的 32 位“标记纪元”。 每个Cell的12位代已经存在； 指定其中 4 个位进行编码`(epoch & 0xF)`一个周期内。 在下一个周期，增加纪元并将不匹配的位视为“未标记”。 这是一个小变化`arenas.go`。 
2. **时空调度程序类似。** 如果 vm3 增长一个并发扫描 goroutine（一旦 Mochi 支持长时间运行的 Web 服务器就可能需要），请复制 JSC 模式：当扫描线程的队列长度超过水位线时，通过插入一个小的值来限制 mutator 的分配率`runtime.Gosched()`每 N 次分配后。 这是一项一键式政策。 
3. **后退波前屏障。** *不直接适用*，因为 vm3 不移动物体。 但是，如果 Mochi 在没有移动托儿所的情况下增加了代际差异，那么“想法”——写入一个标记为旧的对象可以将其降级为灰色——正是所需要的。 
4. **保守扫描。** **避免这种情况。** Mochi 句柄不是指针，因此我们从类型化寄存器组中获得了完全精确的根信息（MEP-40 §6.4）。 激流的保守主义是我们不缴纳的税。 

没有设计精神冲突； 我们正在挑选技术，而不是政策。 

## §7 MEP-41 的开放问题

 - 如果 vm3 的标记-清除暂停在典型堆上已经是 100 μs，那么逻辑版本控制技巧是否有明显帮助？ 也许 N 不是很小，但它可以扩展。 
- 我们是否应该逐字复制 JSC 的时空调度程序，或者 Mochi 的预测堆小得多以至于不需要背压？ 
- Riptide 从 JSC 的字节码 JIT 正确插入屏障中获得了很多好处。 vm3jit（MEP-40 Phase 5）将面临同样的问题。 我们如何“验证”屏障插入？ 
- 2022 年深度笔记 JSC 大量使用无锁编程。 Go的标准`sync/atomic`足以满足我们的需求，但值得检查一下是否没有地方`runtime/vm3`假设 Go 的竞争检测器会标记。 

## 来源

 - [Riptide 简介（WebKit 博客，2017）](https://webkit.org/blog/7122/introducing-riptide-webkits-retreating-wavefront-concurrent-garbage-collector/)
 - [从头开始理解 JavaScriptCore 中的垃圾收集（WebKit 博客，2022）](https://webkit.org/blog/12967/understanding-gc-in-jsc-from-scratch/)
 - 【并发JavaScript：可以工作！ （WebKit 博客）](https://webkit.org/blog/7846/concurrent-javascript-it-can-work/)
 - [WebKit GitHub 镜像](https://github.com/WebKit/WebKit)
 - [JavaScriptKicks Riptide 总结](https://javascriptkicks.com/stories/100160/introducing-riptide-webkits-retreating-wavefront-concurrent-garbage-collector)
