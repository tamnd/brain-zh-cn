---
title: "Lobster — 编译时引用计数"
description: "Wouter van Oortmerssen 的一种实用语言，通过流类型的生命周期分析在编译时消除了 95% 的引用计数操作。 由程序退出时的清理处理的循环。"
tags: ["memory-safety", "runtime"]
weight: 30
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **龙虾语言。** Wouter van Oortmerssen（与 Amiga-E、CryEngine 的 FlatBuffers 和几个早期所有权 RC 实验是同一作者）。 
- 演讲：“Lobster 中的编译时引用计数和生命周期分析”，r/ProgrammingLanguages Meetup，2020 年 11 月 22 日，https://www.youtube.com/watch?v=WUkYIdv9B8c。 
- 参考手册：https://aardappel.github.io/lobster/language_reference.html。 
- 项目网站：https://strlen.com/lobster/。 
- 作者引用的现有技术：他自己的“所有权引用计数”（2004 年 6 月）和学术论文“引用逃逸分析”（Park & Goldberg，*SIGPLAN 通知* 26-9，1991，https://dl.acm.org/doi/10.1145/115866.115883）。 

## §2 机制

 Lobster 的编译器对 AST 进行流敏感的生命周期分析。 每个重新计数的值在每个程序点都有一个已知的“所有者”。 编译器然后：

 1. **省略`inc`移动时。** 当所有权转移（分配、函数参数传递）而没有别名时，不会发出引用计数操作。 这是“移出不需要破坏”属性。 
2. **省略`dec`消耗的值。** 传递到接收器的值（例如，删除它的方法的接收者）不会单独进行解析。 
3. **删除非转义函数值的所有内容。** Lobster 的闭包是非捕获的——它们是裸代码指针； 自由变量必须仍然在调用站点的范围内。 这使它们成为零成本并消除了一整类分配。 
4. **插入物`dec`对于尚未移出的本地所有者，位于词法范围出口**。 

循环检测在程序退出时运行一次，对剩下的内容进行一次标记扫描。 循环永远不会破坏正确性； 它们只会累积到关闭为止。 作者认为这对于游戏风格的程序（Lobster 的目标域）来说很好。 

作者声称分析删除了约 95% 的重新计数操作。 其余 5%（无法静态解析的元素 — 通常是异构容器元素）在运行时作为普通 RC 运行。 

## §3 内存安全属性

 来自 RC + 边界检查的空间 + 时间安全。 没有 UAF，因为 RC 丢弃发生在已知的词汇点。 没有双重释放，因为移动被跟踪。 

编译时分析不会在 RC 提供的基础上“添加”安全性——它只是消除了运行时成本。 执行期间不会收集循环，因此真正泄漏的程序会一直泄漏直到退出； 这是一个内存压力问题，而不是安全问题。 

## §4 生产状况（2026 年 5 月）

 Lobster 是单作者，获得 MIT 许可，在 GitHub 上积极维护（`aardappel/lobster`）。 它在游戏比赛和教育环境中拥有真正的用户群，但没有从公共来源可见的工业部署。 它作为存在证明最有用：一个人可以构建一种内存管理快速、可预测且在编译时检查正确性的语言，而无需完全使用 Rust。 

没有发布主流基准测试套件。 作者分享了微基准测试，其中 Lobster 编译的 C++ 输出在脚本工作负载中接近 Lua-JIT，并在紧密循环中与朴素的 C++ 相匹配。 

## §5 成本

 - **吞吐量。** 与解释后端的 Lua 或现代 Python 相当； LLVM/C++ 后端接近朴素的 C++，因为 RC 操作消失了。 
- **内存。**低。 运行时很小（一个标头+一个小分配器）。 
- **延迟。** 可预测 — GC 不会暂停，除了退出时的一次清理之外。 
- **编译时间。** 通过生命周期分析略有增加，但 Lobster 绝对编译速度很快。 
- **隐藏成本。** 基于 AST 的分析是“限制/复杂的”——出于同样的原因，Rust 迁移到基于 CFG 的 NLL。 Lobster 的作者承认它是流类型的，但也承认其局限性。 

## §6 Mochi 适配说明

 Lobster 给 vm3 的教训是“限制”：可以静态消除多少 RC 流量。 即使计划的 vm3 的一半`OP_DUP_HANDLE`/`OP_DROP_HANDLE`ops 可以在编译时省略，MEP-40 第 1 阶段的稳态分配开销（1.4-1.7×`make()`）进一步下降。 

混凝土最小补丁：

 1. **Compiler3 所有权通行证 (MEP-40 §7.3)。** 添加`ownership.go`在类型驱动的下降之后运行的通道。 对于每个 IR 值，计算：
 -`consumed_by_call`：这个值是否按值传递到函数体中消耗它的函数中？ 
-`escapes_scope`：这个值是否流入全局/闭包捕获/寿命较长的父级？ 
-`aliased`：在同一节目点该时段是否有多个实时名称？ 
2. **发射时间省略。** 当`Last-Use(x)`节点有`consumed_by_call && !aliased`, 不发射`OP_DROP_HANDLE`; 被调用者将会掉线。 当两个相邻的用途`(Use, Move)`没有中间别名，不发出`OP_DUP_HANDLE`。 
3. **非捕获闭包。** Mochi 已经区分了带捕获的闭包和不带捕获的闭包； 前者分配一个`kArenaClosure`细胞。 采用龙虾更严格的规则：在紧密的内部循环中，更喜欢非转义函数文字（根本没有闭包单元）。 这是编译器提示，而不是语言更改。 

不存在 Go 托管冲突。 Go 的 GC 不受影响，因为我们没有改变堆上的内容，只是改变了平板的频率`Free`路径运行。 

## §7 MEP-41 的开放问题

 - Mochi 的分析应该基于 AST（如 Lobster）还是基于 CFG（如 Rust NLL）？ CFG 更准确，但对编译器3 的提升更大。 
- 是多少分数`dup`/`drop`Mochi 语料库中的操作*可以*被静态消除吗？ 在通过之前需要进行测量。 
- “循环收集器仅在退出时运行”权衡是否适用于长期运行的 Mochi 服务器进程（Web 处理程序、守护进程）？ 也许需要选择加入定期循环。 
- 龙虾非逃逸闭包是语言级别的限制。 今天麻糬关闭*做*逃逸（用于`map`,`filter`,`reduce`管道并存储在 lambda 中）。 我们可以通过静态检测非转义来赢得*常见*情况的胜利吗？ 

## 来源

 - [龙虾 — strlen.com（作者网站）](https://strlen.com/lobster/)
 - [龙虾语言参考](https://aardappel.github.io/lobster/language_reference.html)
 - [Lobster 中的编译时 RC 和生命周期分析（YouTube 演讲）](https://www.youtube.com/watch?v=WUkYIdv9B8c)
 - [参考逃逸分析 (Park & Goldberg, 1991)](https://dl.acm.org/doi/10.1145/115866.115883)
 - [语言设计概述 — Wouter van Oortmerssen](https://strlen.com/language-design-overview/)
