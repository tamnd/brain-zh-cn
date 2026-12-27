---
title: "澳大利亚"
description: "严格的线性类型作为内存和协议安全的承载原语，以及基于能力的效果控制。 规范和编译器小到足以在周末阅读。"
tags: ["memory-safety", "ownership"]
weight: 50
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **作者**：费尔南多·博雷蒂。 
- **参考网站**：https://austral-lang.org/。 规格：https://austral-lang.org/spec。 功能：https://austral-lang.org/features。 
- **介绍文章**：https://borretti.me/article/introducing-austral。 
- **实现帖子**：https://borretti.me/article/how-australs-linear-type-checker-works（线性检查器是 OCaml 的 **<600 LOC**）。 
- **长文**解释为什么这很重要：https://borretti.me/article/type-systems-memory-safety。 
- **外部比较**：https://verdagon.dev/blog/linear-types-borrowing，作者：Evan Ovadia。 
- **HN 线程**：https://news.ycombinator.com/item?id=34168452 。 
- **回购**：https://github.com/austral/austral 。 

## §2 核心类型学科

 Austral 有一个单一的概念来完成所有工作：**严格线性类型**。 纪律被简化为两条规则：

 1. **线性宇宙规则** - 每种类型都生活在两个宇宙中的一个，*免费*（普通、可掉落、可复制）或*线性*（使用一次，必须消耗）。 混合是通过显式借用实现的。 
2. **使用一次规则** — 线性值必须仅使用一次。 不是零次（没有泄漏），不是两次（没有释放后使用/双重释放/迭代器失效）。 

注释面：

 - 类型声明它们的宇宙：`type FileHandle: Linear`。 
- 在不消耗源的情况下无法分配、返回或存储线性类型的变量。 
- 借：`borrow!`和`borrow-write!`是作用域宏/形式，提供线性值作为词法块的非线性参考。 借用区域纯粹是词汇的（没有 NLL，没有 Polonius）。 

判断表：整个 AST 的流量敏感的使用计数。 每个线性绑定必须在每个控制路径上精确地达到一次消耗使用。 检查是单次递归下降。 

主要示例 - 在编译时强制执行的文件句柄协议：```
let f: FileHandle := open("a.txt");
let f': FileHandle := write(f, "hello");   -- f is consumed, f' takes its place
close(f');                                  -- f' consumed; binding becomes unusable
-- writing close(f) would be rejected: f is already consumed
```相同的机制强制执行双重自由、泄漏自由、释放后使用自由和协议不变量（`Closed -> Open -> Writing -> Closed`等），没有额外的打字规则。 

基于能力的安全性由以下组成：`RootCapability: Linear`需要铸造价值`FilesystemCapability`，需要调用`open`。 能力是线性的，因此可以细分（`split`）并消耗掉。 没有环境权限。 

## §3 内存安全不变量

 - **无释放后使用**：使用的值的绑定在以后使用时不会进行类型检查。 
- **无双免**：该值被消耗一次。 
- **无泄漏**：必须在每个路径上消耗（关闭/释放）该值。 
- **无数据竞争**：线性值只能出现在一处； 没有混叠意味着没有种族。 
- **能力隔离**：副作用需要线性能力； 能力就是证明。 

权衡：每个协议都成为类型的一部分。 图和循环很尴尬——线性类型只能直接表示**树**。 循环数据结构需要索引到单独管理的池中。 

## §4 编译器实现成本

 - 规格：短。 编译器（OCaml）：小。 
- 线性检查器：**<600 LOC** 包括借用处理。 与 Rust 的借用检查器（数万）相比。 
- 错误消息很容易，因为规则是本地的：“您使用了`f`两次; 第一个在 N 行，第二个在 M 行”。
 - 无区域推断，无约束求解器。 检查器本质上是一个使用计数器`match`在每个 AST 形状上。 
- 诊断质量非常好，因为没有推断状态需要解释。 

成本显示在*使用站点*：每个协议步骤都必须通过返回值线程化线性句柄。 博雷蒂本人称线性类型“写起来很繁琐”。 

## §5 制作/语言采用状态（2026 年 5 月）

 - Austral 处于研究阶段； 一个引导 OCaml 编译器。 作者保留了一个小型标准库和基于功能的文件系统演示。 
- 没有已知的工业部署。 
- 影响：几乎所有最近的所有权设计讨论（Vale、Inko、Hylo、Mojo）都引用 Austral 作为“严格线性、简单检查器”的参考点。 

## §6 Mochi 适配说明

 完全严格的线性与 Mochi **不兼容**：Mochi 有 GC，列表是可别名的，并且大多数用户代码通过句柄副本传递结构。 强制每个值仅被消耗一次会破坏每个现有的固定装置。 

清晰映射的部分：

 - **能力/资源的线性子宇宙**。 MEP-41 可以引入`linear`将类型标记为一次性使用的关键字。 检查器跟踪每个绑定一位：`consumed`或者`live`。 运行时没有什么不同。 成本：~200 LOC`types/check.go`，完全模仿 Austral 的检查器。 
- **基于能力的效果**。 MEP-15 已经有效果标签。 Austral 的经验教训：将效果与线性能力值联系起来会使效果*具有建设性*。 有效果的函数`io`在这个模型中，会采取`linear IoCap`范围。 效果集就是函数消耗的功能类型的集合。 
- **协议输入**。 经典之作`FileHandle`示例将在 Mochi 中进行类型检查，如果`FileHandle`是`linear`。 今天，Mochi 在运行时捕获双重关闭； 通过此更改，它会在编译时捕获。 

不兼容：

 - 当前所有容器类型都是线性的。 默认值错误。 
- 用户数据层的严格线性。 句柄Cell在vm3中可以自由复制； 使其成为线性意味着打破 JIT 的溢出/恢复。 

表面语法变化：一个关键字，`linear`。 将其应用于类型声明； 检查器将该类型的每个绑定视为一次性线性值，并且 vm3 中现有的句柄单元表示形式保持不变。 运行时安全网（生成检查）可以捕获静态检查错过的任何漏洞。 

MEP-15搭配：将效果面重写为“函数`f`有效果`e`“当且仅当”函数`f`消耗一个`linear E`这是一个比标签集版本更有原则性的故事，并且自然地允许用户定义的效果。 

MEP-16 搭配：a`linear Option<T>`是一次性结果的自然类型（连续、`Promise`）。 获取/匹配模式崩溃为单个线性消耗。 

## §7 MEP-41 的开放问题

 1. 应该`linear`是每个类型修饰符（Austral 风格）还是每个绑定修饰符（线性 Haskell 风格）？ 
2.我们如何混合`linear`Mochi 现有泛型的类型？ Austral 在原始规范中没有仿制药； Borretti 后来的工作通过受限实例化添加了它们。 
3. MEP-15 效应是否可以重新导出为线性功能，或者这对于第一阶段来说是否具有太大的破坏性？ 
4. MEP-41 是否需要*图形友好的逃生舱口*（例如`weak linear T`）对于循环数据？ 淡水河谷的教训：周期需要不同的机制。 

资料来源：https://austral-lang.org/； https://austral-lang.org/spec ； https://borretti.me/article/introducing-austral； https://borretti.me/article/how-australs-linear-type-checker-works； https://github.com/austral/austral 。
