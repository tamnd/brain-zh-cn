---
title: "维罗纳项目地区"
description: "微软研究院的实验性并发所有权语言。 所有权位于**区域**（对象组）而不是单个对象。 Cowns（并发所有者）序列化访问； 行为原子地调度多个奶牛的工作。"
tags: ["memory-safety", "ownership"]
weight: 70
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **赞助商**：微软剑桥研究院、微软特别项目、伦敦帝国理工学院。 
- **核心作者**：Sylvan Clebsch（也是 Pony 创始人）、Matthew J. Parkinson、Sophia Drossopoulou、Tobias Wrigstad、Juliana Franco。 来自 Mads Torgersen (C#) 的 PM 支持。 
- **项目主页**：https://www.microsoft.com/en-us/research/project/project-verona/。 
- **出版物**：https://microsoft.github.io/verona/publications.html。 
- **Repo**：https://github.com/microsoft/verona（MIT 许可证）。 
- **关键论文**：
 - Cheeseman、Parkinson、Clebsch、Kogias、Drossopoulou、Chisnall、Wrigstad、Liétar，“当并发很重要时：面向行为的并发”，OOPSLA 2024。 
- Arvidsson、Castegren、Clebsch、Drossopoulou、Parkinson、Noble、Wrigstad，“灵活内存管理的参考功能”，OOPSLA 2024。 
- Stoldt、Bucher、Clebsch、Johnson、Parkinson、Van Rossum、Snow、Wrigstad，“并发安全的动态区域所有权”，PLDI 2025 — Guido Van Rossum 的合著者表明这项工作正在影响 Python 的无 GIL 未来。 
- “DORADD：微秒级计算时代的确定性并行执行”，PPoPP 2025。 
- Parkinson、Clebsch、Wrigstad，“使用循环引用计数深度不可变数据结构”，ISMM 2024。 
- **底层分配器**：snmalloc，https://github.com/microsoft/snmalloc，广泛使用 (snmalloc-rs)。 

## §2 核心类型学科

 三个原语：

 1. **区域**：具有单个入口点的堆分配对象组。 区域内的一切都归区域所有； 仅入口点是从外部引用的。 一个区域一次仅由一个执行线程拥有。 
2. **Cown（并发所有者）**：一个区域（或一组区域）的包装器，用于调解并发访问。 要触摸牛的内容，您必须获得它。 
3. **行为**：一个*when*-块，命名一组cowns和一个body。 调度程序以原子方式获取所有命名的cown，运行主体，释放它们。```verona
when (c1, c2) {
    // here c1 and c2's regions are mine, exclusively
}
```注释表面（轻量级）：通过区域引入`new`/`Region.create`，参考能力（`iso`,`mut`,`imm`, …) 根据 OOPSLA'24 关于柔性盖的论文，以及`when`行为的关键词。 

判断形式：所有权属于该地区。 区域内的引用不受限制（您可以在一个区域内执行您想要的所有 C 指针技巧）。 *跨*区域的引用必须是`iso`或者`imm`。 整个程序的数据竞争自由属性简化为：在任何时刻，每个区域最多由一个线程拥有。 

主要示例 - 建模为区域牛的两个帐户之间的原子传输：```verona
when (var a = src, var b = dst) {
    a.balance = a.balance - amount;
    b.balance = b.balance + amount;
}
```调度器确保`src`和`dst`以原子方式获取； 通过构造无死锁（调度程序在全球范围内订购收购）。 

## §3 内存安全不变量

 - **无数据竞争**：区域所有权是独占的，行为获取是原子的。 
- **无死锁**：调度程序强加的锁顺序。 
- **无UAF**：区域生存期是主导范围； 里面的物体一起消亡。 
- **跨区域没有别名异或突变违规**：跨区域引用是`iso`或者`imm`。 

它**不**孤立地保留什么：基于能力的对效果的权威。 Verona的研究是在记忆层。 

## §4 编译器实现成本

 - Verona 原型是用 C++ 编写的； 该语言仍在大量迭代中。 
- 区域检查比每个对象的所有权要简单得多：您可以在程序中推理大约 10 个区域而不是 10⁶ 对象。 类型规则很短。 
- 行为调度程序是一个重要的运行时，而不是编译时分析。 成本从编译器转移到运行时。 
- PLDI'25 *动态区域所有权* 论文表明区域也可以动态强制执行（运行时检查），这使得 Python 集成成为可能。 这本质上是Vale的想法应用于区域粒度而不是对象粒度。 

诊断故事：区域级错误（“您试图跨区域读取而不持有牛”）比每个对象生命周期错误更容易表述。 

## §5 制作/语言采用状态（2026 年 5 月）

 - 维罗纳仍然是一个研究项目； 没有生产二进制文件依赖于它。 
- **想法**正在传播：Van Rossum 在 PLDI'25 论文中的合著者是一个强烈的信号，Python 正在研究无 GIL 世界的区域所有权。 
- snmalloc，支持分配器，已在实际生产中使用（通过 snmalloc-rs 的 Rust 生态系统）。 
- DORADD 将于 2025 年展示微秒级确定性并行执行，这是工业相关性的里程碑。 

## §6 Mochi 适配说明

 维罗纳的*区域作为所有权单位*明显映射到 vm3 的*竞技场作为分配单位*。 该映射是概念性的，但具有启发性。 

vm3 已经按**类型**将对象分组到竞技场中（`ArenaString`,`ArenaList`,`ArenaMap`,`ArenaStruct`， … 在`runtime/vm3/cell.go:60`）。 维罗纳区域按**生命周期/所有权**对对象进行分组。 两个轴是正交的但可组合：`ArenaList`板可以分为按区域键控的子区域，并且 4 位`ArenaTag`可以增长编码（竞技场类型，区域 ID）。 

区域感知 Mochi（称为“区域扩展 vm3”）给出：

 - 散装掉落：a`region.dispose()`调用释放该区域中的每个对象，碰撞`gen`在 O(N) 中的每个上，其中 N 是平板计数。 这是 Vale 每个对象生成碰撞的廉价模拟。 
- 跨协程安全性：a`Spawn(region, f)`将区域转移到新的 goroutine； 源槽被碰撞，目标拥有该板。 
- 局部性：slab 缓存友好性得到改善，因为区域的对象是连续的。 

行为（`when`）是**不**翻译的部分。 Mochi没有演员。 如果 MEP-15 发展为添加异步/结构化并发，`when (a, b)`block 可以成为 Goroutines 之上的一流调度原语。 

奶牛（`acquire-this-region-exclusively`）但是今天可以作为`borrow region { … }`块：在块内，运行时断言独占访问（每个区域一个未完成的借用），并且类型检查器跟踪范围内的借用区域。 

MEP-41 的表面语法更改：引入在竞技场上分层的*区域*抽象，其中`region R { … }`块和`dispose R`。 每个句柄的所有权保持原样（vm3 gen 检查）； 区域是用于批量释放和跨 goroutine 传输的更高级别的作用域机制。 

效果搭配 (MEP-15)：a`when`block over cops 是一个结构化效果处理程序。 效应面可能会增大`region-write: R`和`region-read: R`标签。 

选项搭配（MEP-16）：区域指针变为`Option<&Region>`一旦该区域被处置； gen-check 故障面为`None`而不是一个陷阱。 

不兼容：

 - 完整的每个对象参考功能（OOPSLA'24 论文）。 MEP-41 v1 太复杂。 
- 行为调度程序。 这完全是一个独立的并发 MEP。 

## §7 MEP-41 的开放问题

 1. MEP-41 应该引入区域还是停留在每个句柄的粒度？ 
2. 可以`ArenaTag`被重新利用为`RegionTag`不打破现有16个竞技场的上限？ 
3. 是否`region.dispose()`运算符在没有完整线性类型系统的情况下赋予 MEP-41 确定性破坏属性？ 
4. JIT (vm3 MEP-39) 如何像 Vale“不可变区域借用”论文那样优化区域有界循环？ 

来源：https://www.microsoft.com/en-us/research/project/project-verona/； https://microsoft.github.io/verona/publications.html； https://github.com/microsoft/verona ; §1 中引用的 OOPSLA 2024、PLDI 2025、ISMM 2024 论文。
