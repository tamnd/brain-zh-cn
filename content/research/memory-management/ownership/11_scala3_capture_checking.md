---
title: "Scala 3 捕获检查"
description: "类型系统中的能力跟踪。 每个值的类型可以携带一个捕获集，列出它可以引用的功能。 基于能力的效果、分离检查（水豚系统）和资源所有权的基础。"
tags: ["memory-safety", "ownership"]
weight: 110
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **领导**：Martin Odersky 和 EPFL LAMP 小组。 由 Oliver Bračevac 领导的捕获检查研究和水豚扩展。 
- **参考文档（实验）**：https://docs.scala-lang.org/scala3/reference/experimental/cc.html。 高级：https://docs.scala-lang.org/scala3/reference/experimental/cc-advanced.html。 每晚基础知识：https://nightly.scala-lang.org/docs/reference/experimental/capture-checking/basics.html。 
- **Scala Days 2025 演讲**：Oliver Bračevac (EPFL/LAMP)，https://bracevac.org/assets/pdf/scaladays2025_annot.pdf 和 https://scaladays.org/editions/2025/talks/capture-checking-a-new-approach 。 
- **会议论文**：
 - “盒子里有什么：通过通用数据结构进行符合人体工程学且富有表现力的捕获跟踪”，OOPSLA 2025（无帽系统）。 https://2025.splashcon.org/details/OOPSLA/133/...
 - “系统 Capybara：捕获所有权和借用的跟踪”，Scala Workshop 2025。https://2025.workshop.scala-lang.org/details/scala-2025/6/...
 - **从业者评论**：SoftwareMill，https://softwaremill.com/understand-capture-checking-in-scala/； Tanishiking 博客，https://tanishiking.github.io/posts/introduction-to-scala-3s-capture-checking-and-separation-checking/ 。 
- **状态标志**：`import scala.language.experimental.captureChecking`或者`-Ycc`。 截至 2026 年 5 月，仍处于高度实验阶段。 

## §2 核心类型学科

 **功能**是一种语法角色：方法参数、类参数、局部变量或`this`。 每个功能都有一个带有非空*捕获集*的类型。 

类型采用以下形式`T^{c1, ..., cn}`在哪里`{c1, …, cn}`是捕获集——对类型值的功能的一组引用`T`可能会捕获。 通用能力`cap`（或者`any`在某些文档中）位于网格的顶部； 每一种能力都源于`cap`。 

功能箭头分割：

 -`A -> B`— *纯*函数箭头，没有捕获任何内容。 
-`A => B`— 不纯粹（遗留），捕获任意能力。 
-`A ->{c,d} B`— 准确捕捉`c`和`d`。 简写为`(A -> B)^{c,d}`。 

注释面：postfix 中的捕获集`^{ … }`任何类型的符号。 函数、类、方法、类型别名。 空捕获集意味着“纯粹”； 缺席意味着“任何”。 

判断形式：基于约束的传播。 约束变量代表未知的捕获集； 约束流遵循变量绑定； 显式注释成为常量。 该检查在输入后作为单独的编译器阶段运行。 

**分类器（2025 年新增）** 将功能组织到具有两个根的层次结构中：`SharedCapability`（标准捕获检查根）和`ExclusiveCapability`（Capybara/分离检查根，必须不别名的功能）。 这`.only[C]`运算符过滤捕获集以仅保留所选类的功能。 

主要示例 - 不应脱离其范围的记录器功能：```scala
def withLog[T](body: Log^ => T): T = ...
val r = withLog { log =>
  () => log.info("hi")              // function captures log
}
// r : (() -> Unit)^{log}            // capture set leaks log
// but log has gone out of scope; this is rejected
```捕获检查器拒绝泄漏，因为`log`不在调用站点的范围内`r`。 

## §3 内存安全不变量

 - **能力隔离**：能力无法逃脱其词法范围。 
- **效果安全**：如果一个能力代表“我可以做IO”，捕获跟踪可以确保IO权限不泄露。 
- **（带分离检查，系统水豚）**：别名异或突变`ExclusiveCapability`-键入的值。 与 Rust 相同的属性`&mut`，通过能力浮现出来。 

它**不**保留什么（没有水豚）：普通数据的别名约束。 标准捕获检查是关于“哪些引用可见”，而不是“谁可以写入”。 

## §4 编译器实现成本

 - 输入后的单独编译阶段。 作为捕获集变量的约束求解器实现； 约束图实际上很小（每个绑定一个变量）。 
- 诊断：范围到功能消息（“函数值捕获`log`这超出了范围”）。比 Rust 的生命周期错误更好，因为功能名称是本地的且有意义的。
 - 迁移成本一直是高墙：Scala 3.8 里程碑需要捕获检查整个集合库。 OOPSLA'25“无盖系统”论文准确地涵盖了这种迁移工作以及使其符合人体工程学的“触及能力”机制。 
- 完整的 Capybara 扩展（分离检查）添加了进一步的每功能流分析； 成本适中，因为底层机器已经存在。 

## §5 制作/语言采用状态（2026 年 5 月）

 - 捕获检查仍然处于**实验性**（选择导入/`-Ycc`）。 
- Scala 3.8 (2025) 发布：
 - 捕获检查的标准库。 
- 分类器层次结构。 
- 达到能力（无盖系统）。 
- Capybara（分离检查）处于研究阶段，具有工作原型。 
- 目前还没有主要的 Scala 框架需要捕获检查； 实验采用者包括 Gears（异步库），它是 Scala 编译器本身的一部分。 

## §6 Mochi 适配说明

 捕获检查和 Mochi 的 MEP-15 效果系统**从不同角度看在概念上是相同的机制**。 MEP-15 附件`{io, fs, net, time, meta}`每个功能； 捕获检查附件`{c1, c2, …}`（每个功能参考）每个功能。 两者都是通过调用图自下而上传播的； 两者都根据签名点处声明的上限进行检查。 

映射是：

 | Scala 捕获检查 | 麻糬 (MEP-15 + MEP-41) |
 |--------------------------------|----------------------------------------------------------------|
 | 能力 （`cap`) | 的能力*值*`linear`类型（根据 MEP-41）。 |
 | 捕获集`^{c, d}`| EffectSet（当前已标记），泛化为一组功能值引用。 |
 | 纯箭`A -> B`|`fun`带有空效果（当前）。 |
 | 捕捉功能箭头`A ->{c,d} B`|`fun ! cap(c), cap(d)`（建议将 MEP-41 延伸至 MEP-15 表面）。 |

 清晰映射的部分：

 - **能力作为价值**，而不是标签。 MEP-41 将 MEP-15 的标签提升为一流值：`io: IoCap`,`fs: FsCap`等。函数采用能力参数； 那么效果推断就是“主体是否引用了签名未列出的功能？”。 
- **针对句柄可变类型的分离检查 (Capybara)**。 一个`ExclusiveCapability`- 相当于麻糬`linear`句柄给出别名异或突变。 
- **`.only[C]`过滤**。 对于限制 MEP-15 中的影响面很有用（例如“此功能可能会影响 FS，但不会影响网络”）。 

不兼容：

 - 完整的捕获集语法`^{c, d}`到处。 冗长； 更适合 Scala 的密集型表面。 Mochi 应该保留修复后的内容`!`来自 MEP-15 并使用功能引用而不是标签字符串来扩展它。 
- 达到能力（无盖系统）。 他们解决了 Mochi 尚不具备的通用数据结构问题。 

MEP-41 的表面语法更改：扩展 MEP-15`!`子句接受能力值和标签。 例如。`fun open(p: Path, fs: FsCap): File ! fs`。 这`fs`后`!`命名授权该效果的能力。 

vm3 搭配：功能值是正常的句柄单元（可能在`ArenaStruct`或一个新的`ArenaCap`板）。 运行时间成本最小； 静态检查可以完成工作。 

MEP-16 搭配：`Option<FsCap>`如果功能不存在，则可以让功能优雅地降级。 

## §7 MEP-41 的开放问题

 1. MEP-41应该将MEP-15的标签提升为能力值，还是将它们保留为标签并单独添加能力？ 
2. Capybara 分离检查扩展如何与 Mochi 的 GC 交互？ （可能：根本不是；静态检查独立于运行时。）
 3. 对于 Mochi 当前的通用表面来说，具有可触及能力的机械值得如此复杂吗？ 
4. vm3 可以在能力值和普通结构之间共享表示吗，还是我们需要一个专用的`ArenaCap`？ 

来源：https://docs.scala-lang.org/scala3/reference/experimental/cc.html； https://bracevac.org/assets/pdf/scaladays2025_annot.pdf ； OOPSLA 2025 系统无盖纸； Scala Workshop 2025 系统水豚论文； https://softwaremill.com/understanding-capture-checking-in-scala/。
