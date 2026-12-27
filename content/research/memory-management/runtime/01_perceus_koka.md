---
title: "珀耳修斯 (Koka)"
description: "“无垃圾”精确引用计数与重用 — 无锁就地更新，在编译时静态插入。"
tags: ["memory-safety", "runtime"]
weight: 10
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - Alex Reinking、谢宁宁、Leonardo de Moura、Daan Leijen。 **“Perceus：无垃圾引用计数和重用。”** *PLDI 2021*，ACM SIGPLAN Conf。 关于编程语言设计和实现，2021 年 6 月。杰出论文。 
- 扩展 TR：微软研究院 MSR-TR-2020-42，2020 年 11 月（v4 2021-06-07）。 
- 跟进：Lorenzen、Leijen。 **“限制重用帧的引用计数”** (ICFP 2022 / TR 2021)。 
- 最近：Leijen、Lorenzen。 **“尾递归模上下文：等式方法（扩展版本）”，** *J。 函数式编程*，2025 年 10 月 24 日。 
- 网址：
 - https://www.microsoft.com/en-us/research/publication/perceus-garbage-free-reference-counting-with-reuse-2/
 - https://xnning.github.io/papers/perceus.pdf
 - https://dl.acm.org/doi/10.1145/3453483.3454032
 - Koka 仓库：https://github.com/koka-lang/koka

 ## §2 机制

 Perceus 作为源自 Koka 类型化核心的线性资源演算的编译过程运行。 擦除以显式控制 IR 后，每个变量使用都被重写为以下之一：

 -`dup(x)`— 增加引用计数`x`。 
-`drop(x)`——减少重新计数； 如果达到零，则递归删除字段，然后释放。 
-`drop_reuse(x)`— 就像掉落一样，但是如果`x`是唯一拥有的，将其原始内存地址返回到重用令牌槽中。 

然后编译器将每个`drop_reuse`具有相同大小的构造函数分配（**重用分析**）。 如果令牌在运行时不为空，则新节点将在**就地**构建`x`的旧内存，分配器调用为零，没有引用计数流量。 如果令牌为空，则分配器处理一个新块。 

因为 Koka 构造函数是不可变的并且是类型化的，所以 Perceus 是**精确的** — 恰好有一个`dup`每次共享使用并且恰好一个`drop`每个死绑定； 不需要读屏障扫描。 重用分析类似于纯函数式程序的 TCO，并且是“函数式但就地”(FBIP) 习语的基础：教科书上的函数式分析`map`,`reverse`，或红黑树重新平衡编译为与破坏性 C 循环相同的机器代码。 

多线程共享*仅*对静态类型允许它们转义线程的值使用原子引用计数操作（Koka 通过其效果/区域系统跟踪这一点）。 单线程值使用普通整数操作。 

## §3 内存安全属性

 Perceus 提供**确定性、无垃圾回收**：无法访问的对象在程序点变得无法访问时被释放，无需进行堆遍历。 结合 Koka 缺乏循环可变类型，结果是可靠的空间和时间安全性**无需**跟踪 GC 且**无需**停止世界暂停。 “就地更新”的胜利来自于编译时的唯一性； 重用永远不会错，因为只有当 refcount = 1 时令牌才为非空。 

## §4 生产状况（2026 年 5 月）

 - Koka 本身是研究级的。 稳定版本为 v3.1.3（2025 年 1 月），并发构建系统为 v3.1.0（2024 年 2 月）。 微软研究院之外的生产使用基本上为零。 
- Perceus *技术* 正在通过 **Roc** 进行生产（采用了该算法；请参阅文件 02），并启发了 **Lean 4** 的 RC 方案。 两者的用户群都比 Koka 本身大得多。 
- 微软研究院继续积极开展工作（TRMC 2025 关于尾递归模上下文、帧限制重用的论文）。 
- PLDI 论文中的公共基准测试显示，Koka/Perceus 在 BIM 功能基准测试套件（红黑树、deriv、nqueens、cfold）上匹配或击败 OCaml、Haskell GHC、Swift ARC、Java G1 和 Java Shenandoah。 通常，峰值 RSS 比跟踪收集器低 2-3 倍。 

## §5 成本

 - **吞吐量。** 与分配繁重的功能代码的分代跟踪 GC 相当； 在托儿所获胜的高分配循环上，比 Java G1 稍慢； 由于 FBIP，在由唯一所有者突变主导的阶段速度更快。 在大多数基准测试中，OCaml 大约有 0-15% 的折扣。 
- **内存。** 与 BIM 套件上的跟踪 GC 相比，优势为 30-60%，因为免费是立即的。 
- **延迟。** 最坏的情况是长单链表的递归删除，即 O(n) 并暂停变异器。 LXR/MMTk 注意到了同样的问题，并通过推迟递减来解决它； Perceus 没有这样做，因为它假设长的唯一列表在惯用的 Koka 中很少见。 
- **原子引用计数开销。** 仅适用于跨线程值。 根据经验，有几个百分点。 

## §6 Mochi 适配说明

 Perceus 非常适合 vm3，因为 Mochi 是静态类型的，并且 §6.1 句柄 Cell 已经命名了类型化的板。 最小的贴片形状：

 1. **compiler3 中的静态唯一所有者推断（MEP-40 §7.2 类型驱动降低）。** 在compiler3 的 IR 类型之上添加一个“唯一性”格：值为`unique`如果没有并发读取器持有句柄并且同一帧中不存在实时别名。 这是可以从类型驱动的降低过程中确定的，因为 Mochi 已经跟踪了关闭规划器的借用。 
2. **虚拟机3`OP_DUP_HANDLE`/`OP_DROP_HANDLE`(MEP-40 §6.5).** 目前，MEP-40 §9 计划仅在标记-清除周期后重用空闲列表。 发出显式的`OP_DROP_HANDLE`在 AST 派生的“最后使用”点——竞技场`Free(handle)`已经将支持槽置零并推送槽索引，因此这是compiler3/emit 中的单行发射更改。 
3. **`OP_REUSE_LIST`/`OP_REUSE_STRUCT`super-op.** 将已知大小的构造函数与前一个 drop 配对。 如果引用计数等效（插槽生成匹配并且没有别名存在）检查在运行时通过，则绕过`AllocList`完全覆盖插槽的支撑片。 这是 FBIP 的胜利，并且清晰地映射到 MEP-40 §6.2，因为板坯索引没有改变——只有生成颠簸。 
4. **与 Go GC (MEP-40 §6.3) 不冲突。** 支持切片保持 Go 根； 我们只是决定*何时*将slab条目归零。 Go 的 GC 仍然拥有底层字节。 

这与 Mochi 的设计精神（静态类型、Go 托管、无 cgo）一致。 唯一的设计理念决定是是否使用 Perceus *而不是*标记-清除收集器（MEP-40 第 6 阶段）或“并用”它作为优化。 后者更安全，并且符合“龙虾+退出时的循环检测”权衡。 

## §7 MEP-41 的开放问题

 - 考虑到 Mochi 的闭包密集型风格和动态性，compiler3 的唯一性格可以证明足够的案例来使重用有利可图`list[T]`切片？ 
- Perceus 如何与 vm3 计划在竞技场上进行的标记清除交互（MEP-40 §9.2，第 6 阶段）？ 如果 RC 是精确的，那么标记-清除只需要循环——它可以像 Python 的循环收集器一样很少运行（每 N 秒）吗？ 
- 我们是否需要原子重新计数？ 如今，Mochi 是每个虚拟机单线程的。 如果第 7 阶段开放了 Go 风格的 goroutine，我们现在需要知道每个竞技场的切换是什么样的。 
- FBIP 重用胜利能否在 vm3jit 中幸存（MEP-40 §6.5，第 5 阶段）？ 口译员缴纳的派遣税隐藏了 RC 操作； JIT 则不然。 

## 来源

 - [Perceus PLDI'21 论文 PDF](https://xnning.github.io/papers/perceus.pdf)
 - [微软研究项目页面](https://www.microsoft.com/en-us/research/publication/perceus-garbage-free-reference-counting-with-reuse-2/)
 - [帧有限重用的引用计数 (TR 2021)](https://www.microsoft.com/en-us/research/wp-content/uploads/2021/11/flreuse-tr.pdf)
 - [GitHub 上的 Koka](https://github.com/koka-lang/koka)
 - [微软研究院的 Koka 项目](https://www.microsoft.com/en-us/research/project/koka/)
