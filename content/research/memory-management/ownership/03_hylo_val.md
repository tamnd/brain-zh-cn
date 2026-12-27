---
title: "海洛（以前的瓦尔）"
description: "可变值语义，具有基于下标的投影借用、无生命周期变量以及在调用站点强制执行的排他性法则。"
tags: ["memory-safety", "ownership"]
weight: 30
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **作者**：Dimitri Racordon、Dave Abrahams、Sean Parent 等。 最初在 WG21 论文 **P2676R0**（2022 年 10 月）中提出，https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2676r0.pdf 。 
- **项目主页**：https://hylo-lang.org/ 。 游览：https://docs.hylo-lang.org/language-tour/。 规范：https://github.com/hylo-lang/specation/blob/main/spec.md 。 
- **2024 年 1 月重命名**：Val → Hylo，以消除与其他“Val”项目的歧义。 
- **针对 Swift 设计者的对象模型文档**：https://github.com/hylo-lang/Documentation/blob/main/object-model-for-swift-designers.md 。 
- **关于 Rust 比较的讨论**：https://github.com/orgs/hylo-lang/discussions/788 。 

## §2 核心类型学科

 Hylo **仅** 值类型。 源语言中没有引用类型； 因此表面代数只是常规乘积/和类型加上*投影*。 

注释表面仅存在于 **参数** 和 **下标** 上：

 -`let x: T`- 借`x`不变的调用。 
-`inout x: T`- 借`x`可变地； 在呼叫返回之前，呼叫者无法触及同一存储空间。 
-`sink x: T`- 消耗`x`; 相当于 Rust 移动。 
-`set x: T`— 只写输出参数。 

没有生命周期变量。 函数的签名本身就决定了所有别名约束。 

下标是投影机制。 下标**产生**，而不是返回引用（Hylo 拒绝这样做）：```
subscript longer_of(_ a: String, _ b: String): String {
    if a.count > b.count { yield a } else { yield b }
}
```调用者接收仅限于单个表达式的临时读或读/写访问权限。 从机械角度来说，`subscript`是用于控制的传递闭包反转的糖。 

判断表（**排他性法则**）：针对每个投影`p`超过对象`o`在程序点`P`， 如果`p`是`inout`然后`o`*无法通过任何其他路径*到达，直到`p`结束； 如果`p`是`let`然后`o`每条路径都是只读的，直到`p`结束。 检查是程序内的和结构性的。 

主要示例：`swap(&xs[i], &xs[j])`— Rust 要求`split_at_mut`或者`unsafe`。 Hylo 只是输入`inout xs[i]`,`inout xs[j]`，看到索引表达式在调用站点不同，并接受。 

## §3 内存安全不变量

 别名异或变异，但通过“全值不相交”检查而不是借用图来证明。 没有数据竞争（单线程安全子集），没有 UAF（没有引用丢失），没有悬空指针（同样的原因）。 

深刻的主张——口号“独立是无畏并发的真正来源”——是可变值语义免费为您提供 Rust 属性，因为没有别名可供监管。 

## §4 编译器实现成本

 - Hylo 编译器采用 Swift 语言，约 50k LOC； 投影/排他性检查是对 SSA 表单的单一 MIR 级别检查。 
- 无区域推理、无约束求解器、无数据记录。 检查纯粹是结构性的：在每次调用时，投影是否命名重叠的访问路径？ 
- 诊断是本地的：错误总是命名两个冲突的访问路径和调用站点。 不需要多页错误解释。 
- 移动值的成本：memcpy。 Hylo 打赌编译器的 mem2reg + 死存储消除会删除其中的大部分。 没有`Box<T>`纪律; 类型检查器采用按值方式。 

用户付出的代价是**表达力**：图、循环和共享可变观察者很尴尬（您通过索引将它们编码到值类型表中）。 

## §5 制作/语言采用状态（2026 年 5 月）

 - Hylo 正处于研究阶段。 没有已知的生产部署。 编译器自托管有限的示例； 标准库有几千行。 
- 这些想法具有重大影响：斯威夫特`consuming`/`borrowing`(SE-0377) 在 Hylo 的规范中直接交叉引用，而 Swift 的排他性法则（SE-0176，自 Swift 5 起稳定）是操作先例。 
- SPLASH / PLDI 研讨会上活跃的研究社区； 没有主要语言全面采用预测。 

## §6 Mochi 适配说明

 Hylo 的 MVS **不**映射到 Mochi，因为 Mochi 的列表、映射、结构和闭包都是幕后的引用类型 - 它们是句柄单元。 尝试将 MVS 固定在句柄竞技场语义之上将需要深度复制传递，从而降低性能并破坏 JIT。 

**做**地图的部分：

 - **`inout`参数约定**。 便宜添加`types/check.go`。 检查是：在呼叫站点，没有两个`inout`参数解析为处理可能存在别名的单元格。 句柄 Cells 的别名正是句柄相等，这是可计算的。 这抓住了`swap(xs[i], xs[i])`静态地给 Mochi 一个真正的“被调用者可能会改变这个”注释，而不需要任何生命周期的故事。 
- **下标/投影**。 Mochi 可以运送`subscript`脱糖为回调式闭包调用的关键字。 用例：在结构体的槽上进行迭代和变异，而不复制整个结构体。 这与 vm3 的访问器配对（`runtime/vm3/accessors.go`），它已经进行了逐个句柄的访问。 
- **`sink`范围**。 与 Rust 的“by move”相同； 对于句柄类型，VM 仅更改源插槽的代号。 这是最便宜的移动语义。 

不兼容的部分：

 - “无引用类型”的核心前提。 Mochi 的列表是一个句柄； 按值传递它意味着深度克隆该板。 
- 基于投影的地图。 Hylo 的地图索引是一个下标，可以得到： 麻糬的`m[k]`已经返回`Option<V>`根据 MEP-16。 将排他性置于顶层会改变运营商的签名。 

表面语法更改 MEP-41 应逐字采用 Hylo：参数限定符`inout`,`sink`,`let`（已经隐式）。 它们很小，与类型正交，并且它们对类型检查器可以验证的调用者意图进行编码。 

MEP-15 搭配：`inout`参数是对参数存储的写入效果。 MEP-15 的效果集可以为每个效果产生一个“mut: P”效果`inout`参数并拒绝调用，其中两个互变效果针对同一句柄。 

MEP-16 搭配：a`sink`上的参数`Option<T>`是关于搬出的故事`Option`。 与 MEP-16 的无力展开相结合，这给出了`take(): T`静态地清空源而不需要运行时成本。 

## §7 MEP-41 的开放问题

 1. 是`inout`值得在 GC 语言上承受语法噪音吗？ 大多数 Mochi 突变都通过已经编码突变的容器方法。 
2.排他性检查是否应该跨程序进行？ Hylo 说不（一次一个调用帧）。 MEP-41 应该紧随其后。 
3. MEP-41 可以吗`subscript`去糖到相同的闭包传递模式，如果是这样，vm3 可以像 JIT 已经内联小闭包的方式内联它吗？ 
4. 当两个人在一起时，诊断故事是什么？`inout`参数出现别名是因为它们是相同的句柄 Cell？ 

资料来源：https://hylo-lang.org/； https://github.com/hylo-lang/Documentation/blob/main/object-model-for-swift-designers.md ； P2676R0 PDF ； https://docs.hylo-lang.org/language-tour/subscripts。
