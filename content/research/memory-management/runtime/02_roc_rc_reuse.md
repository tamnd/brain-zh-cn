---
title: "Roc — Perceus 处于生产阶段"
description: "Perceus 引用计数的最大实际部署，采用 Morphic 别名分析和“无缝切片”分层，因此功能代码很少分配。"
tags: ["memory-safety", "runtime"]
weight: 20
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Roc 语言。** 由 Richard Feldman 等人设计，Rust 编译器，Zig 运行时。 
- 引用计数 + 重用通道是 Perceus 的直接移植（Reinking、Xie、de Moura、Leijen、PLDI 2021）。 
- 别名分析：**Morphic**，加州大学伯克利分校开发的 Rust 库（Sullivan 等人）。 论文“Roc 中的重用引用计数”（乌得勒支学生论文，https://studenttheses.uu.nl/bitstream/handle/20.500.12932/44634/Reference_Counting_with_Reuse_in_Roc.pdf）记录了 Roc 特定的调整。 
- 仓库：https://github.com/roc-lang/roc — 2026 年初的最新标签是 alpha4（2024 年 8 月）。 
- 营销页面：https://www.roc-lang.org/fast。 

## §2 机制

 Roc 对 Perceus 进行了四次传递：

 1. **LLVM-Morphic 别名分析。** 在 RC pass 运行之前，Morphic 计算哪些引用可以为哪些引用设置别名。 函数的别名签名是重复的（单态化），因此 RC 通证可以看到尽可能多的唯一性。 
2. **Perceus RC 插入。** 与 Koka 相同 — 显式`inc`/`dec`/`dec_reuse`指令插入到 IR 中。 
3. **使用连接点进行重用分析。** Roc 论文描述了将标记联合模式匹配视为连接点，以便每个分支可以重用匹配的单元。 这捕获了原始 Perceus 论文遗漏的情况（不同的构造函数形状，相同大小的类）。 
4. **无缝切片。** A`List U8`slice *不是*一个新的分配——它是一个指向父级的胖指针。 RC 规则将切片视为借用的父视图，直到它们比父视图更长久； 只有这样，切片才会提升到它自己的分配。 编译时分析决定适用哪种情况。 

Roc 的运行时是一个小的 Zig blob：它提供了分配器（`roc_alloc`,`roc_dealloc`,`roc_realloc`)、panic 和 dbg 设施。 没有GC，没有线程运行时，没有绿色线程。 主机（Rust 程序、Node 模块、Roc CLI 本身）提供分配器。 这就是“平台”模型：语言运行时保持很小，主机拥有操作系统。 

## §3 内存安全属性

 与 Perceus 相同：精确、确定性、无垃圾 RC、无 UAF、无双重释放、除循环外无泄漏。 Roc 的类型系统与 Koka（不可变归纳 ADT）一样不允许循环类型，因此循环只能通过不透明的主机指针出现——这是平台供应商负责的。 

列表和字符串的空间安全来自于边界检查访问器加上无缝切片不变量（切片永远不会超出父级的长度）。 

## §4 生产状况（2026 年 5 月）

 Roc 仍处于 1.0 之前版本。 来自 2025 年 1 月更新日志采访和官方`/plans`页面：

 - 0.1.0（第一个编号版本）是下一个里程碑 - 目标是“2026 年的某个时候”，即 Advent of Code 2025 强制重写编译器的临时可用版本。 
- Alpha 线滚动：alpha2 → alpha3 → alpha4 每个都代表一个重大更改。 最新的二进制文件是 alpha4（2024 年 8 月），但该网站警告说它正在针对新编译器进行更新。 
- Feldman：“实际上现在有人在生产中使用 Roc——一个非常非常小的群体——但我们一直在积极努力阻止这种情况的发生。”
 - 已交付的工具：LLVM 后端完整、Morphic 完整、Perceus 完整、TCO+TCMC 完整。 WASM 目标是一个延伸。 
- Roc 团队表示有兴趣改进 Morphic 本身。 

所以：Roc 是 Perceus 最雄心勃勃的生产尝试，但截至 2026 年 5 月，它尚未跨越 1.0 线。 该技术已得到验证； 该语言还不是 GA。 

## §5 成本

 - **吞吐量。** Roc 的编译输出大致在 OCaml/Swift 范围内，Perceus 论文在功能基准上显示 OCaml 的 0-30% 范围内。 
- **内存。**低且可预测。 没有阻止世界。 峰值 RSS 通常是跟踪 GC 等效值的一半。 
- **延迟。** 与 Perceus 相同的警告：递归`dec`长唯一链表的复杂度是 O(n) 并且是同步的。 Roc 尚未实现 LXR 风格的延迟递减。 
- **编译时间。** Morphic 和重用分析的成本很高——Morphic 本身被认为是 Roc 编译器的性能瓶颈。 AOT费用一次性支付。 

## §6 Mochi 适配说明

 Roc 的两个想法直接转化为 vm3：

 1. **无缝切片`list[T]`和`string`在 vm3 中（MEP-40 §6.1）。** 今天每`list.slice(i, j)`将新句柄分配到列表区域中。 通过无缝切片，切片只是一个`(parent_handle, start, len)`三重生活在打字寄存器库中——*没有竞技场分配*。 升级到真正的slab条目是在第一次突变或当父代被删除时延迟发生的。 这是一个纯粹的编译器3 + 访问器更改； 竞技场代码在`runtime/vm3/alloc.go`不需要改变。 单元格布局 (§6.1) 获得了新的 arena 标签`kArenaSlice`其 32 位“slab 索引”实际上将打包的 (start, len) 编码到单独的切片描述符表中。 
2. **唯一性签名的单态化。** Mochi 已经按类型对通用函数进行了单态化。 添加第二个轴：“this`list[T]`参数是唯一拥有的，而不是借用的。”这反映了 Morphic，没有繁重的别名图解算器。Roc 表明这对于大多数重用机会来说已经足够了。它映射到编译器 3 §7.2 的类型驱动降低通道：用以下命令标记 IR 类型`Unique | Borrowed`，单态化，然后让现有的 Perceus 风格的发射来做它的事情。 

没有设计冲突——Roc 本身与主机语言无关（它的运行时是一些 Zig 函数）。 Mochi 的 Go 托管模型比 Roc 的“你用 Rust 编写平台”模型更友好，因为 Go 的 GC 免费拥有支持切片。 

## §7 MEP-41 的开放问题

 - 鉴于 vm3 的板索引已经是 32 位，Roc 无缝切片技巧值得访问器层的复杂性吗？ 具体来说：它是否足以减轻 Mochi 语料库基准上的分配器压力以偿还新的 arena 标签？ 
- Roc 的 RC + 重用仅捕获“相同大小的类”重用。 vm3 应该按大小类别（如 jemalloc）对 arenas 进行分区以扩大重用窗口，还是保留按类型的 arenas？ 
- Roc 选择“不”运送自行车收集器。 Mochi 是否应该遵循，因为 Mochi 中的用户定义循环只能通过`&mut`可变结构中的自循环（罕见）？ 
- Morphic 的 Rust 实现是否干净地移植到 Go，或者我们是否想要为编译器 3 提供更简单的过程内唯一性传递？ 

## 来源

 - [Roc — 快速](https://www.roc-lang.org/fast)
 - [Roc — 计划变更](https://www.roc-lang.org/plans)
 - [GitHub 上的 Roc](https://github.com/roc-lang/roc)
 - [Roc 中的引用计数与重用（乌得勒支论文）](https://studenttheses.uu.nl/bitstream/handle/20.500.12932/44634/Reference_Counting_with_Reuse_in_Roc.pdf)
 - [变更日志 #645 — Richard Feldman 的 Roc 编程语言](https://changelog.com/podcast/645)
 - [Perceus PLDI'21 论文（基础）](https://xnning.github.io/papers/perceus.pdf)
