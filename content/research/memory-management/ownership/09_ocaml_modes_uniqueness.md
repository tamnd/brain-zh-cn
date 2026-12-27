---
title: "Jane Street OCaml — 模式（唯一性、局部性、线性）"
description: "正交模式分层到 OCaml 的类型系统上。 模式是值的属性，与其类型分开，通过推理进行跟踪。 生产地点位于简街； 将于 2025 年以 OxCaml 的形式开源。"
tags: ["memory-safety", "ownership"]
weight: 90
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **供应商**：Jane Street Capital，与 Tarides 合作进行上游合并。 
- **项目**：OxCaml — OCaml 的开源分支。 2025 年 7 月宣布/更名。回购：`ocaml-flambda/ocaml-jst`。 
- **文档**：https://oxcaml.org/documentation/modes/intro/。 
- **博客系列“氧化 OCaml”**：
 - 地点：https://blog.janestreet.com/oxidizing-ocaml-locality/
 - Rust 风格的所有权：https://blog.janestreet.com/oxidizing-ocaml-ownership/
 - 数据竞争自由：https://blog.janestreet.com/oxidizing-ocaml-parallelism/
 - **树中的数据竞争自由提案**：https://github.com/ocaml-flambda/ocaml-jst/blob/main/jane/doc/proposals/data-race-freedom.md 。 
- **2025 年社区文章**：Tarides，“简街 OxCaml 分支简介！”，https://tarides.com/blog/2025-07-09-introducing-jane-street-s-oxcaml-branch/。 
- **生产里程碑**：ICFP / SPLASH 2025 REBASE 研讨会 - Yaron Minsky 宣布 Jane Street 的生产服务器在 OCaml 5 多核运行时上运行。 
- **理论说明**：KC Sivaramakrishnan，“行为类型的唯一性”，https://kcsrk.info/ocaml/modes/oxcaml/2025/05/29/uniqueness_and_behavioural_types/。 

## §2 核心类型学科

 *mode* 是与其类型正交的值的属性。 每个轴都是一个格子； 系统在推理过程中跟踪每个变量的模式及其类型。 

三个主动模式轴（以及更多正在开发中的轴）：

 - **地点**：`local | global`。 *本地*值无法逃脱其分配功能； 编译器对它进行堆栈分配。 可以返回、存储、捕获*全局*值。 
- **独特性**：`unique | aliased`。 一个“唯一”值只有一个引用； *别名*值可以在其他地方引用。 一个函数接受一个`unique`参数有效地消耗了它。 
- **线性**（正在开发中）：`once | many`。 *once* 函数最多可以调用一次； *许多* 是默认值。 与独特性相结合，可以安全地捕获闭包中的独特值。 

注释面：`(x : 'a @ unique)`,`(x : 'a @ local)`等。默认为最弱模式（`global`,`aliased`,`many`）； 需要通过签名选择加入模式。 

判断形式：标准HM型推理，扩展了模式推理。 子类型化是针对每个轴的：`unique <: aliased`,`local <: global`（堆栈值可以通过副本变成堆值；反之则被禁止），`once <: many`。 支票是本地的； 没有跨模块区域推断。 

主要示例 - 安全内存分配器 API：```
val alloc : unit -> bytes @ unique
val free  : bytes @ unique -> unit
val read  : bytes @ aliased -> int -> char
```

`alloc`返回一个唯一的缓冲区；`free`消耗它；`read`通过别名模式借用它。 双free被唯一性拒绝：之后`free b`,`b`被消耗。 

## §3 内存安全不变量

 每轴：

 - **局部性** → 没有堆栈值逃逸。 消除了堆栈可分配数据的 GC 压力； 施工安全。 
- **唯一性** → 没有释放后使用，没有对您标记的资源进行双重释放`unique`。 该检查是一个流量敏感的使用计数器`unique`绑定，与 Austral 的线性检查非常相似。 
- **线性** → 捕获唯一值是安全的； 没有意外保留。 

组合：类似 Rust 的规则作为*选择加入层*，而默认的 OCaml 故事（GC，到处别名）继续适用于现有代码。 

至关重要的是，**OCaml 5 多核的数据竞争自由**是建立在相同模式机器上的（*可移植性*和*争用*轴）。 Yaron Minsky 的策略：不是改造 Rust 所有权，而是一次添加一个轴的模式，每个模式都具有向后兼容的默认值。 

## §4 编译器实现成本

 - OCaml 5类型检查器是基于HM的； 添加模式推断通过相同的算法对每个轴进行线程化。 每个轴都有约 1–2k LOC 的添加。 
- 每轴默认设置保持现有代码有效：没有模式注释类型检查的程序保持不变。 
- 诊断：错误消息提到模式不匹配（“预期`unique`， 得到`aliased`")；Jane Street 的工具添加了建议。
 - 成本是**库 API 设计**：哪些函数需要`unique`？`local`？ 标准库迁移正在进行中。 

## §5 制作/语言采用状态（2026 年 5 月）

 - **OxCaml 已在 Jane Street 的生产中使用多年**（至少自 2023 年起就开始使用）。 2025 年里程碑：
 - OCaml 5 多核运行时上的生产服务器（在 REBASE 研讨会、ICFP/SPLASH 2025 上宣布）。 
- OxCaml 正式开源（2025 年 7 月，Tarides 帖子）。 
- 独特+一次模式合并到 OxCaml 分支中。 
- 上游 OCaml 计划在 OxCaml 的模式完成后合并它们； 截至 2026 年 5 月，尚无准确的上游日期。 
- Docker 案例研究（也在 ICFP 2025）显示了非 Jane-Street OCaml 5 生产采用。 

## §6 Mochi 适配说明

 这是 MEP-41 应该遵循的**模板**。 对于 Mochi 来说，向后兼容是没有商量余地的； OxCaml 证明，可以使用默认模式一次添加一个轴，以保持现有代码的有效性。 

每个轴要考虑：

 - **局部性/堆栈分配** - Mochi 的 vm3 已经具有用于短字符串的内联单元（`tagSStr`) 和内联整数 (`tagInt48`）。 一个`@local`模式可以指示编译器保持内联值而不是分配slab条目。 支票：a`@local`值永远不会达到`STORE`放入一个长期存在的容器中。 这是投资回报率最高的 MEP-41 新增功能之一。 
- **独特性** — Mochi 种植了`unique`句柄类型的模式。 静态检查遵循 Austral 的线性模式：每个`unique`绑定必须到达每条路径上的消耗点。 运行时间延长`flagShared`在vm3的slab条目中强制执行：a`unique`板坯入口有`flagShared = 0`; 别名会破坏字节码级别的属性。 
- **闭包上的线性（一次/多次）** - Mochi 有闭包（`ArenaClosure`）。 一个`@once`闭包最多可以调用一次； VM 通过碰撞闭包来强制执行`gen`进入时。 这可以安全捕获`unique`数据。 

模式注释位于类型旁边，不要更改类型。 这正是 Mochi 首选的扩展形状，因为`types/check.go`已经通过推理对类型信息进行了线程化； 模式信息是并行通道。 

效果搭配（MEP-15）：效果在逻辑上是功能类型的模式。 MEP-15现有`Effects EffectSet`场上`FuncType`是先例。 模式是广义模式集的特例； 如果值得的话，MEP-41 可以将两者统一起来。 

选项搭配 (MEP-16)：`unique Option<T>`是一次性结果；`take`消费独特。`local Option<T>`是堆栈分配的可能结果。 两者都与现有的期权规则完美地结合在一起。 

不兼容：

 - HM 式模式推断。 Mochi 的推理受到更多限制（算法 W 变体，在顶级签名上有显式注释）。 模式默认为最弱，就像 OCaml 一样； 检查应该是在调用站点进行本地检查，而不是完全双向的。 

MEP-41 的表面语法更改：引入`@mode`参数和返回类型的后缀，带有`@local`,`@unique`,`@once`作为初始轴。 检查是针对每个轴的、完全本地的、默认为最弱的。 

## §7 MEP-41 的开放问题

 1. 哪个轴先发货——局部性（立即 vm3 性能获胜）还是唯一性（安全性获胜）？ 
2. 模式是否应该出现在绑定上（`let x @ unique = …`）或仅在参数上？ OxCaml 两者都允许； Mochi 应该从参数开始。 
3. MEP-15 效果能否与模式（单一模式集机制）统一而不破坏现有代码？ 
4. JIT如何交互`@local`？ 内联和堆栈分配应该组合； OxCaml 的局部性故事正是 vm3 获得紧密内部循环所需的。 

来源：https://oxcaml.org/documentation/modes/intro/； https://blog.janestreet.com/氧化-ocaml-locality/； https://blog.janestreet.com/氧化-ocaml-ownership/； https://blog.janestreet.com/oxidizing-ocaml-parallelism/； https://tarides.com/blog/2025-07-09-introducing-jane-street-s-oxcaml-branch/ 。
