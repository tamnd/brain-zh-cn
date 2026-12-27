---
title: "小马参考能力"
description: "六种功能（iso、trn、ref、val、box、tag）使基于 actor 的并发在编译时免于数据竞争。 WallarooLabs 和 Microsoft 进行生产； 维罗纳地区工作的基础。"
tags: ["memory-safety", "ownership"]
weight: 60
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **作者**：Sylvan Clebsch（创始人）、Sebastian Blessing、Sophia Drossopoulou； 伦敦帝国理工学院 + 微软研究院。 
- **教程主页**：https://tutorial.ponylang.io/reference-capability/reference-capability.html。 
- **基础论文**：Clebsch、Drossopoulou、Blessing、McNeil，“拒绝安全、快速参与者的能力”，AGERE 2015。 
- **子类型**：https://tutorial.ponylang.io/reference-capability/capability-subtyping.html。 
- **恢复**：https://tutorial.ponylang.io/reference-capability/recovering-capability.html。 
- **从业者介绍**：https://zartstrom.github.io/pony/2016/08/28/reference-capability-in-pony.html； https://bluishcoder.co.nz/2017/07/31/reference_capability_consume_recover_in_pony.html。 

## §2 核心类型学科

 Pony 中的每个引用都有一个类型`T`和一个能力`cap`。 二维矩阵指定每个引用拒绝**本地别名**和拒绝**全局**（其他参与者）别名的内容。 

| 帽| 本地别名拒绝 | 全局别名拒绝 | 可发送？ |
 |--------|----------------------------------------------------|--------------------------------|------------------------|
 |`iso`| 没有其他（这是唯一的参考）| 全球范围内没有其他| 是的 |
 |`trn`| 当地其他作家 | 全球所有读者/作家 | 没有|
 |`ref`| 什么都没有| 全球所有读者/作家 | 没有|
 |`val`| 全球其他作家 | 全球其他作家 | 是的 |
 |`box`| 当地其他作家 | 全球其他作家 | 没有|
 |`tag`| 读取和写入 | 读取和写入 | 是（仅身份）|

 注释面：`String iso`,`String val`等，附在每个类型位置。 子类型化`iso <: trn <: ref <: box`和`trn <: val <: box`; 随着担保的减弱，价值观会上升。 

判断形式：标准子类型检查加上*消耗*/*恢复*规则。`consume e`疏散绑定（因此唯一别名不变量`iso`/`trn`跨动作成立）。 一个`recover`块强制执行*隔离边界*：只有可发送的值可以进入； 无论出现什么结果都可以以更高的上限重新输入。 

主要示例 - 在参与者之间发送新构建的字符串：```pony
let s: String iso = recover String("hello") end
actor.greet(consume s)   // s is iso; consume hands it off; binding now dead
```## §3 内存安全不变量

 - **无数据竞争**，设计如此。 别名矩阵保证没有两个参与者同时对同一对象进行写访问。 
- **跨参与者没有迭代器失效**：a`val`是全局不可变的。 
- **无死锁**：参与者是非阻塞的； 类型系统不需要推理锁。 
- **内存安全**：依赖于 Pony 对每个 actor 的跟踪 GC； 没有UAF。 

它**不**保留什么：对象能力意义上的能力隔离（Pony 的“能力”是引用上限，而不是权限上限）。 不存在效果跟踪。 

## §4 编译器实现成本

 - 六大写 × 子类型 × 泛型实例化 = 类型规则表中的组合增长。 Pony 编译器（ponyc，C 语言）大约 200k LOC； cap 子系统是一个不平凡的部分。 
- 错误消息非常简洁，需要用户培训。 诊断故事一直是采用的主要障碍。 
- 奖励是使用零锁且无 STW 暂停的运行时（带有 orca 循环检测器的每个参与者 GC）。 

## §5 制作/语言采用状态（2026 年 5 月）

 - **WallarooLabs** 在 Pony 中构建了一个流处理器； 该公司此后进行了转型，但运行时间仍然保持不变。 
- **微软研究院**：Pony 的上限系统是维罗纳计划的区域能力系统的直接祖先（参见文件 07）。 
- Pony 的核心团队规模仍然较小； 生态系统是利基的。 ponyc 继续发布（最新系列每季度使用 LLVM 18 / 19）。 
- FAANG 生产部署不公开。 

## §6 Mochi 适配说明

 六种能力太多了。 Mochi 应该吸取的教训是购买其所需房产的**两股或三股子集**。 

如果 Mochi 关心 actor/多 Goroutine 的安全性（目前还没有），那么最小子集将是：

 -`iso`— 独特，所有者可以变异，可跨 goroutine 发送。 
-`val`- 深度不变，可自由共享。 
-`ref`— 本地可变（现有默认值）。 

有了这三个，MEP-41 就可以让 Mochi 跨 goroutine 边界进行数据竞争自由：Go 托管的`mochi.Spawn(f)`只接受捕获环境为的回调`iso`或者`val`。 该检查是结构性的且较小（~200 LOC）。 

vm3 搭配： 一个`iso`注释允许运行时跳过对此句柄的 gen 检查，因为它知道只有一个别名。 一个`val`注释让运行时标记slab条目的`flagShared`位（已经在`arenas.go`）并在参与者之间共享而无需复制。 

效果搭配 (MEP-15)：a`time`,`io`， 或者`fs`效果与不兼容`iso`参数被传递给另一个参与者（因为被调用者可以观察到交错）。 MEP-15 的效果集已经为我们提供了成分。 

选项搭配 (MEP-16)：`Option<iso T>`允许安全转移或保留：`take(): iso T?`。 与 Pony 的语义相同`consume`，通过 Mochi 已经拥有的选项纪律来表达。 

不兼容：

 -`trn`,`box`,`tag`。 它们仅在完整的六大写矩阵中才有意义； 挑选它们会造成混乱。 
- 拒绝本地/拒绝全局轴。 Mochi 目前是单进程的。 
- 按上限子类型。 完整的格子使类型检查器的复杂性增加了三倍。 

MEP-41 应考虑表面语法更改：仅 *outer* 类型上的单个后缀，写为`T@iso`,`T@val`,`T@ref`（默认）。 没有筑巢。 没有每场上限。 检查是一个单一的功能`types/check.go`在 goroutine 生成点运行。 

## §7 MEP-41 的开放问题

 1. Mochi 在 v1 中关心跨协程安全吗？ 如果没有，Pony 的课程可以等等。 
2. 是`iso`本身就足够了，还是我们需要`val`共享不可变的配置？ 
3.运行时可以*强制*`iso`（例如双重别名陷阱）而不改变字节码形状？ 
4. 小马的诊断结果非常糟糕。 MEP-41 如何避免同样的命运？ 

来源：https://tutorial.ponylang.io/reference-capability/reference-capability.html； https://tutorial.ponylang.io/reference-capability/capability-matrix.html； https://tutorial.ponylang.io/reference-capability/capability-subtyping.html； https://tutorial.ponylang.io/reference-capability/recovering-capability.html； https://bluishcoder.co.nz/2017/07/31/reference_capability_consume_recover_in_pony.html。
