---
title: "V8 — 奥里诺科 + 油底壳"
description: "Chrome 的两个合作收集器。 Orinoco 并行运行 V8 的年轻代 JS 堆； Oilpan 是 Blink 的跟踪 C++ GC，最近作为库托管在 V8 中，学习通过保守的堆栈扫描进行分代收集。"
tags: ["memory-safety", "runtime"]
weight: 70
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Orinoco.** V8 的收集器系列 — 并发和并行标记、并行 Scavenger young-gen。 博客文章：https://v8.dev/blog/orinoco-parallel-scavenger、https://v8.dev/blog/trash-talk、https://v8.dev/blog/concurrent-marking。 
- **Oilpan.** Blink 的跟踪 C++ GC，最初位于`third_party/WebKit/Source/platform/heap/`，自 V8 v9.4 (2021) 起迁移到 V8 作为库：https://v8.dev/blog/oilpan-library。 设计文档：https://chromium.googlesource.com/chromium/src.git/+/65.0.3283.0/third_party/WebKit/Source/platform/heap/BlinkGCDesign.md。 
- 2026 年 5 月状态概述：Andy Wingo，“v8 垃圾收集器的最后几年”，https://wingolog.org/archives/2025/11/13/the-last- Couple-years-in-v8s-garbage-collector/。 

## §2 机制

 V8 管理着两个用户大多无法区分的堆：

 1. **V8 JS 堆，由 Orinoco 管理。** 分代、部分并发、部分并行：
 - **清道夫（年轻一代）。**复制半空间收集器。 并行——多个 GC 线程协同撤离。 树中的 JEP 不相关； 该设计来自V8团队的`v8.dev`博客。 
- **Mark-Compact（老一代）。** 并发标记（大部分工作在主线程外完成，写屏障跟踪变异器更新）加上 STW 暂停期间的并行压缩。 
- 来自原始 Orinoco 部署的数字：并行 Scavenger 缩短了年轻一代处理时间 **20-50%**； 空闲时 GC 将 Gmail 的已用堆减少了 **45%**； 并发标记+扫除 WebGL 暂停**高达 50%**。 
2. **Oilpan，Blink C++ 堆。** 基于跟踪，用于每个 DOM 节点、每个 CSS 规则对象、每个 Blink 运行时对象。 标记是并发的； 与渲染器进行扫描交错。 Oilpan **在堆上精确，在本机堆栈上保守** - 它知道 Member<T> 字段位于 C++ 对象中的位置，但将堆栈字视为不明确的根。 

2021-2025年的工作重点是：
 - 从 Blink 中雕刻出 Oilpan 并将其托管在 V8 中（`v8/include/cppgc/`）。 这让 Blink 与 V8 的主堆共享基础设施（工作队列、GC 线程、调度程序）。 
- 添加**世代 Oilpan**，这需要解决如何提升唯一引用是保守堆栈指针的 pin 对象。 
- 更换V8`Handle<T>`2024-2025 年使用 **DirectHandle** 的 API：原始版本`Handle<T>`是双重间接（句柄范围→指针→对象）正是因为保守扫描无法跟上原始指针。 新的直接句柄方案利用改进的 Oilpan 跟踪，在 C++ 中提供零开销句柄。 
- 准备**多线程修改器**以支持 WebAssembly 的共享内存 + GC 交互。 

## §3 内存安全属性

 Orinoco 为 JS 堆对象提供标准的跟踪 GC 保证。 Oilpan 将相同的保证扩展到 Blink 的 C++ 对象图：`Member<Node>`只要持有者可到达，它就始终处于活动状态，因此从结构上防止了 DOM 操作中 Blink UAF 的历史类。 代价是所有驻留在堆上的 C++ 对象都必须继承`GarbageCollected<T>`并使用`Member<T>`而不是原始指针。 

它“不能”防御的是 V8 沙箱通过 JS 堆上的类型混淆进行逃逸——这就是 V8 沙箱（文件 08）所解决的问题。 

## §4 生产状况（2026 年 5 月）

 - Orinoco 搭载在所有 Chrome、Edge 和 Chromium 衍生浏览器中。 每天有数亿用户。 
- 自 2014 年起，Oilpan 已在每个 Chromium 中提供，自 9.4（2021）起在 V8 中托管。 所有 Blink 管理的 C++ 对象都是 Oilpan 管理的。 
- 一代 Oilpan + DirectHandle 工作已合并，但根据 Andy Wingo 2025 年 11 月的回顾，截至 2025 年末，面向用户的推出（例如保守扫描下的促销固定）是在 Finch 实验之后为一小部分用户进行的。完全默认启用似乎是在 2026 年上半年。 
- 新的 2024-2026 年优先事项大致分为：**~20% V8 Sandbox、~40% Oilpan Odyssey、~20% 多突变准备**、休息调度程序/启发式。 

## §5 成本

 - **吞吐量。** 积极优化； 并发标记将超过 80% 的标记移出主线程。 
- **内存。**分代+压缩意味着V8的堆是密集的； Oilpan 增加了适度的每个对象标头开销。 
- **延迟。** 头条新闻级别。 Scavenger 在典型页面上的暂停时间≤ 1 毫秒。 老一代 STW 压缩在病态页面上可能会达到 10-50 毫秒，但后台并发标记可以最大限度地减少这种情况。 
- **工程成本。** 巨大。 V8 是 JS 生态系统中最大的生产 GC 代码库。 

## §6 Mochi 适配说明

 V8 的两堆设计与 vm3 的类型化 arena 类似：每个 arena (MEP-40 §6.2) 都是它自己的小堆。 但直接适用的教训范围较小：

 1. **带有写屏障的并发标记。** 第 6 阶段的标记-清除 (MEP-40 §9.2) 目前处于 STW 状态。 使其并发的最小补丁：GC goroutine 的基于 Go 通道的工作队列，加上`OP_WRITE_BARRIER`当slab字段被覆盖时，由compiler3发出。 屏障将目标索引记录到每个变异器日志中。 GC 在每次握手开始时重新标记记录的对象。 
2. **slab 级别的生成规则。** V8 的 Scavenger semispace 不会映射到 vm3（我们不移动对象），但“大多数对象在年轻时死亡”的*想法*证明了将空闲列表重用偏向于年轻的slab 是合理的。 每个 arena 的空闲列表变成两个列表：`freeYoung`和`freeOld`。 Reuse pops from`freeYoung`第一的; 标记清除的幸存者迁移到`freeOld`。 简单的簿记，在分配繁重的代码上取得了巨大的胜利。 
3. **Oilpan 式的“主机管理的 C++ 堆”。** 这是 Go 免费为我们提供的。 Mochi 用户永远不会看到原始指针； 主机（Go 运行时）拥有支持切片； 虚拟机拥有插槽活跃度。 因此，我们已经拥有 V8 的“未来”状态（主机协作 C++ GC），且工程工作量为零。 这一点在 MEP-41 的动机中值得一提。 
4. **DirectHandle。** Mochi 的 8 字节 Cell 句柄 (MEP-40 §6.1) *是* V8 的 DirectHandle：直接、固定大小、内存不稳定但名称稳定的引用。 我们赢了这一轮。 

与设计精神不冲突。 

## §7 MEP-41 的开放问题

 - 并发标记对于典型的 Mochi 语料库大小（KB-MB 堆）有什么好处吗？ 几千个slab条目的STW标记是微秒。 
- 我们是否想要在每个竞技场内分割年轻/年老的板块，还是应该等到幸存者积累的经验证据？ 
- 是否有“Oilpan multi-mutator readiness”的 Mochi 类似物？ 如今，vm3 是每个虚拟机单线程的，但如果 Mochi 增长 goroutine 式并发，则 arena 代码需要`sync.Mutex`或每个 goroutine 的子区域。 
- Andy Wingo 回顾指出，V8 的 GC 团队规模较小，而且涉及多个方向。 对于同等的 Mochi 工作，我们的人员配置情况如何？ 

## 来源

 - [Orinoco：年轻代垃圾收集（V8 博客）](https://v8.dev/blog/orinoco-parallel-scavenger)
 - [垃圾谈话：Orinoco 垃圾收集器（V8 博客）](https://v8.dev/blog/trash-talk)
 - [Oilpan 库（V8 博客）](https://v8.dev/blog/oilpan-library)
 - [Blink GC 设计文档](https://chromium.googlesource.com/chromium/src.git/+/65.0.3283.0/third_party/WebKit/Source/platform/heap/BlinkGCDesign.md)
 - [V8 垃圾收集器的最后几年 — wingolog](https://wingolog.org/archives/2025/11/13/the-last- Couple-years-in-v8s-garbage-collector)
