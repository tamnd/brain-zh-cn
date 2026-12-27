---
title: "快速消费/借用/输入输出和不可复制类型"
description: "Swift 6.x has shipped a complete move-only/noncopyable system layered on top of ARC. 参数约定明确； the law of exclusivity (Swift's variant from 2017) supplies the static aliasing discipline."
tags: ["memory-safety", "ownership"]
weight: 80
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **供应商**：苹果。 快速进化。 
- **基本法**：SE-0176 *强制对内存进行独占访问*（Swift 5，2017-2018）。 
- **参数修饰符**：SE-0377 *借用/使用参数所有权修饰符*，https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md 。 
- **不可复制的基础**：SE-0390 *不可复制的结构和枚举*，https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md 。 
- **泛型**：SE-0427 *不可复制泛型*，https://github.com/swiftlang/swift-evolution/blob/main/proposals/0427-noncopyable-generics.md 。 
- **模式匹配**：SE-0432 *借用/使用不可复制类型的模式匹配*。 
- **标准库原语**：SE-0437。 
- **2026 年审查项目**：SE-0528 *不可复制延续*，https://github.com/swiftlang/swift-evolution/blob/main/proposals/0528-noncopyable-continuation.md 。 
- **使用 Swift 进行黑客攻击总结**：https://www.hackingwithswift.com/swift/6.0/noncopyable-upgrades。 

## §2 核心类型学科

 两轴：

 1. 类型的**可复制性**，通过遵守`Copyable`协议。 默认情况下，每个 Swift 类型都符合； 选择退出`~Copyable`。 不可复制的值具有唯一的身份并且可以携带`deinit`。 
2. **参数约定**，写成参数类型上的关键字：
 -`borrowing T`——共享阅读； 被调用者不得消费。 
-`inout T`——独家写入； 调用者的存储发生了变化。 
-`consuming T`— 调用者转移所有权； 绑定在调用后终止。 
-（默认为`Copyable`类型：按值复制。）

 判断形式：SE-0176的排他性定律规定每次内存访问都有一个持续时间； 在此期间，不允许重叠冲突访问（读+写或两次写）。 对于可复制类型，如果可能，则进行静态检查，如果不能，则回退到动态检查。 对于不可复制类型，检查是完全静态的； SE-0390 的规则与排他性法则相结合，为这些值提供了与 Rust 等效的保证。 

主要示例 - 建模为不可复制的文件句柄：```swift
struct FileHandle: ~Copyable {
    private var fd: CInt
    deinit { close(fd) }
    consuming func releaseFD() -> CInt {
        let v = fd; discard self; return v
    }
    borrowing func read(into buf: inout [UInt8]) { ... }
}
```

`consuming`方法消耗`self`;`borrowing`方法分享；`inout`方法独占写入`self`。 编译器强制每个句柄有一个所有者，双重关闭是不可能的。 

## §3 内存安全不变量

 对于不可复制的值：

 - **无双重释放**（deinit 对唯一值仅运行一次）。 
- **无释放后使用**（静态消耗使绑定无效）。 
- **值上没有数据竞争**（没有共享可变访问）。 
- **协议安全**：状态机类型的 API（关闭/打开文件等）。 

对于可复制的值：ARC 继续执行其工作； 排他性法则阻止`inout`重叠。 UAF 上课仍需`weak`/`unowned`。 

## §4 编译器实现成本

 - Swift 的借用检查器建立在现有的 SIL（Swift 中间语言）所有权 SSA 之上，该 SSA 已包含`@owned`/`@guaranteed`自 2018 年以来。SE-0377 / SE-0390 添加了现有机器的表面语言暴露，因此*编译器*成本是增量的。 
- 错误消息受益于 Swift 编译器十年的投资。 建议是具体的（“您是否打算将其标记为`consuming`？”）。
 - 巨大的成本是**库迁移**：std 库中的每个容器类型都必须增加不可复制的变体（SE-0437 起）。 迁移跨越 Swift 6.0 → 6.x。 

## §5 制作/语言采用状态（2026 年 5 月）

 - Swift 6.0（2024 年 9 月）发布 SE-0390、SE-0377、SE-0427、SE-0432。 
- SE-0437、SE-0429 部分消耗中的 Swift 6.1、6.2 倍以及其他 std-lib 不可复制原语。 
- SE-0528（不可复制的延续）将在 2026 年进行积极审查。 
- Apple SDK 采用：文件句柄、并发原语、低级 IO 类型被重写为不可复制。 
- 跨平台 Swift（Linux、Windows）附带相同的编译器。 
- 采用模式：增量——旧的可复制代码仍然有效； 新的高风险 API 声明`~Copyable`。 

## §6 Mochi 适配说明

 Swift 的设计是本次调查中**最易于采用的**模型：预先存在的语言仍然正确； 选择加入关键字添加静态保证。 这正是 Mochi 更喜欢的采用故事（MEP-15 的结构与此相同）。 

清晰映射的部分：

 - **`borrowing`/`consuming`/`inout`参数约定** — 逐字记录。 相同的三个关键字，相同的调用点隐式性，相同的规则，即约定是函数类型的一部分，但不是变量类型的一部分。 
- **`~Copyable`types** — Mochi 可以将其公开为`nocopy struct File { … }`或者`linear struct File { … }`。 该检查与 Austral 的线性宇宙相同：nocopy 类型的绑定必须通过每条路径的一次消耗使用进行线程化。 运行时继续复制句柄Cells（一个句柄是8个字节，复制是不可避免的），但是*类型检查器*阻止了用户可见的第二次使用。 
- **在 nocopy 类型上 deinit** — 已经可实现：当绑定被使用（最后一次使用）时，VM 调用用户的`dispose`在碰撞之前使用手柄进行功能`gen`。 

不兼容：

 - 整个 ARC 交互。 麻糬已被 GC 处理； 没有要公开的保留/释放。 
- 动态排他性检查后备。 Mochi 的字节码不具备 Swift 所需的 SSA 形状。 

表面语法更改 MEP-41 应采用：关键字三元组`borrowing`/`consuming`/`inout`关于参数类型，以及`nocopy`（或者`~Copyable`-style) 修饰符`struct`声明。 支票是本地的且金额较小。 诊断质量应该很好，因为我们正在镜像 Swift 公认的词汇。 

vm3搭配：a`nocopy`类型的句柄在使用时会导致 VM 发出`KILL_HANDLE`将源槽归零的操作码**和**会额外增加一次slab条目上的gen，因此Cell的任何杂散副本都会在下次使用时陷入困境。 12 位 gen 字段已经存在。 

MEP-15 搭配：a`consuming`参数对调用者的绑定有影响。 效果集可能会增长`move: P`每个消耗的参数； 对于纯度诊断有用。 

MEP-16 搭配：`consuming`在`Option<T>`脱糖至`take`并产生`T`。 一个`borrowing Option<T>`可以通过缩小范围`if let`无需复制。 

## §7 MEP-41 的开放问题

 1. Mochi的关键词应该是`nocopy`或者`~Copyable`？ 麻糬的表面往往会拼出单词，所以`nocopy struct …`是更合适的。 
2. 麻糬需要吗？`Copyable`协议是否存在，或者修饰符是否足够？ 
3. 泛型如何交互`nocopy`？ Swift 采用了两个提案（SE-0390 → SE-0427）来解决这个问题； Mochi可以从舞台表演中学习。 
4. JIT (MEP-39) 是否需要特殊处理`KILL_HANDLE`，或者可以把它当作一个普通的商店吗？ 
资料来源：SEI-0177、SE-0390、SE​​-0427、SE-0432、SE-0437、SE-0528（上面的链接）； https://www.hackingwithswift.com/swift/6.0/noncopyable-upgrades 。
