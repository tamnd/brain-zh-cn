---
title: "Inko — 单一拥有的价值观"
description: "具有确定性销毁的单一所有权、允许多个同时借用、运行时借用计数强制执行。 没有 GC，没有编译时借用检查器，没有生命周期变量。 并发使用“uni T”（唯一值）来实现安全的进程间传输。"
tags: ["memory-safety", "ownership"]
weight: 120
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **作者**：约里克·彼得斯。 
- **项目主页**：https://inko-lang.org/。 仓库：https://github.com/inko-lang/inko（MIT 许可证）。 
- **内存管理参考**：https://docs.inko-lang.org/manual/latest/getting-started/memory-management/。 版本控制：https://docs.inko-lang.org/manual/v0.13.2/getting-started/memory-management/。 
- **比较页面**：https://docs.inko-lang.org/manual/master/getting-started/compared/。 
- **资助者**：NLnet，https://nlnet.nl/project/Inko/。 
- **发行说明**：
 - 0.10.0 (2022) 引入了所有权模型。 
- 0.18.1 (2025) 最新稳定版。 https://inko-lang.org/news/inko-0-18-1-is-released/。 
- **理论基础**：引用 Servetto 等人的《值得信赖的所有权：安全显式内存管理的混合方法》。 
- **外部文章**：Dusty Phillips，“通过数据结构理解 Inko 内存管理”(2023)。 

## §2 核心类型学科

 Inko 有四个参考类别：

 - **拥有的引用**（默认）：值的单一所有者。 在范围出口处删除运行。 
- **不可变借用**`ref T`：只读别名； 多种可能共存。 
- **可变借用**`mut T`：可写别名； 多种可能共存。 
- **独特的价值**`uni T`：不变式“仅存在一个引用，即值本身”； 可在进程之间发送。 

注释面：`T`,`ref T`,`mut T`,`uni T`在类型位置。 函数参数和返回类型决定约定。 无生命周期变量； 没有编译时借用图。 

判断形式，部分运行时：当一个值被拥有时，它有一个每个实例的**借用计数器**。 借用会增加它； 当借用超出范围时，计数器递减。 当计数器非零时，移动会被静态拒绝； 在作用域退出处丢弃，断言计数器为零（drop-with-outstanding-borrows 是运行时恐慌）。 

主要示例——移动时借用（被 Rust 拒绝，被 Inko 接受）：```inko
let xs = [1, 2, 3]
let r = ref xs           # borrow counter ++
move_to_helper(xs)       # error: cannot move xs while borrowed
                         # but multiple `ref xs` are fine concurrently
```对于并发来说，`uni T`纪律适用：仅`uni T`值（或可复制的值类型）可以在进程（Inko 的轻量级绿色线程参与者）之间发送。 

## §3 内存安全不变量

 - **无释放后使用**：丢弃在范围退出时是确定性的； 未完成的借用陷阱在删除时（运行时检查）而不是允许 UAF。 
- **无双免**：单一拥有者掉落一次。 
- **无数据竞争**：进程间屏障需要`uni T`或值类型； 跨进程的别名是不可能的。 
- **没有危险意义上的迭代器失效**：在运行时改变借用陷阱而不是破坏内存。 

与 Rust 相比，删除了什么：别名 XOR 突变**不是**静态强制执行的。 您可以持有多个`mut T`同时借钱。 代价是一些错误（共享可变结构上的逻辑竞争）是由运行时的借用计数器而不是编译器检测到的。 

## §4 编译器实现成本

 - Inko 编译器没有 Rust 意义上的借用检查器。 它执行移动分析（在静态已知借用处于活动状态时禁止移动）并发出借用计数增量/减量以进行运行时检查。 
- 基于 LLVM 的代码生成； 借用计数器是每个堆分配值的一个字。 
- 编译器相对于 Rust 来说很小； 该学科教学简单。 
- 诊断：借用计数错误是 file:line 的运行时恐慌，而不是编译时消息。 教学故事是“你会在开发中发现这些错误，而不是在生产中”——类似于 Vale 对 gen-check 失败的立场。 

每个堆对象的开销：借用计数的一个额外字。 内联（堆栈）类型跳过堆计数器并使用每个借用字段计数（请参阅 0.18 内联类型发行说明）。 

## §5 制作/语言采用状态（2026 年 5 月）

 - Inko **以生产为目标，但低于 1.0**。 持续发布（2025 年最新版本 0.18.x）。 
- 支持者：NLnet 赠款资金。 
- 平台支持：Linux、macOS、FreeBSD； LLVM 后端。 
- 没有公开的主要工业用户。 社区规模小而活跃。 
- 对相关工作的影响：在许多所有权调查中被称为“运行时检查借用计数器”替代方案。 

## §6 Mochi 适配说明

 Inko 是最符合 Mochi 运行时理念的。 两者：

 - 在用户可见层无需 GC（Inko 使用单一所有权 + 确定性掉落；Mochi 使用 arenas + 生成检查）。 
- 动态检测违规行为，而不是静态检测违规行为，因为静态检测不太方便。 
- 接受“一些安全错误是运行时恐慌”作为更简单表面的代价。 

MEP-41 应该窃取什么：

 - **四参考词汇**：拥有，`ref`（不可变借用），`mut`（可变借用），`uni`（独特的，可发送的）。 适用于参数。 调用站点的检查：
 -`owned T`参数：调用者必须传输绑定。 
-`ref T`：只读视图； 允许多个。 
-`mut T`：可变视图； 允许同时多个，如 Inko。 
-`uni T`：要求调用者传递一个非别名句柄（vm3可以静态检查`flagShared == 0`，或退回到运行时生成碰撞和检查）。 
- **线性/独特资源上的运行时借用计数器**。 vm3 已经有`flags`每个slab条目上的字节（`flagAlive`,`flagShared`- 看`arenas.go:40`）。 添加一个`borrowCount`字段是一个字节/槽或一个边表； 范围退出时运行时间减少； JIT 可以消除已证明不可转义的句柄的计数器。 
- **`uni T`对于 goroutine 边界**。 购买 Pony's 的机器相同`iso`（文件 06）购买 Inko's`uni`。 词汇更简单，舞台更少。 
- **确定性析构函数**。 一个`dispose`上的方法`linear`/`uni`type，由 VM 在作用域退出时调用，为 Mochi 提供了文件句柄在作用域退出时关闭的故事，而无需 GC 依赖。 

不兼容的部分：

 - 缺乏编译时别名异或突变。 Mochi 可以选择首先对 Inko 的运行时模型进行分层，然后添加静态检查，或者保留纯运行时模型。 运行时模型是 MEP-41 v1 的风险较低的默认模型。 
- Inko 的每进程参与者模型。 Mochi 骑在 Goroutine 上； 类似的是 goroutine-local arenas，而不是 actor。 

MEP-41 应采用表面语法更改：关键字 set`ref`/`mut`/`uni`参数上，加上一个`dispose`阻止`nocopy struct`s。 默认参数约定是值复制（现有行为）。 注释层在.

 vm3 搭配：借用计数器位于`flags`字节（1 位“借用”或完整的 8 位计数）。 在范围退出时，字节码发出`BORROW_END`减少。 JIT 可以省略经过验证的非转义句柄，就像 MEP-39 已经省略了边界检查一样。 

MEP-15 搭配：a`dispose`块是作用域出口处的结构化效果。 效果集的传播就像`dispose`按顺序运行； MEP-15 无需更改。 

MEP-16 搭配：`Option<File>`设置为时删除文件`None`。 处理是自动的； 无需强制解开。 

## §7 MEP-41 的开放问题

 1. 运行时借用计数器与静态检查：哪个先执行？ Inko 证明运行时是可交付的。 
2. Mochi 想要完全确定性销毁（RAII 式）还是仅通过选择加入`dispose`？ 
3. 借用计数器如何与 JIT 的 deopt 路径交互（MEP-39 §6.16）？ 
4. Inko 的“禁止借用时移动”——MEP-41 应该静态地拒绝（Mochi 可以；绑定的静态可达性是可判定的），还是像 Inko 那样的运行时陷阱？ 

资料来源：https://inko-lang.org/； https://docs.inko-lang.org/manual/latest/getting-started/memory-management/； https://docs.inko-lang.org/manual/master/getting-started/compared/； https://dusty.phillips.codes/2023/06/26/understanding-inko-memory-management-through-data-structs/； https://inko-lang.org/news/inko-0-18-1-is-released/； NLnet 项目页面。
