---
title: "鲁斯特·波洛尼尔斯 (2026)"
description: "Rust 的借用检查器作为 Polonius“alpha” 登陆夜间功能门后的状态，以及非所有权语言仍然可以从中窃取的内容。"
tags: ["memory-safety", "ownership"]
weight: 10
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **工作组**：Polonius WG，Rust 编译器团队。 Niko Matsakis（设计）、Jack Huey、Matthew Jasper、Amanda Stjerna（设计/博士）。 
- **基础论文**：
 - Matsakis 等人，*Non-Lexical Lifetimes RFC*（RFC 2094, 2017），默认稳定在 Rust 1.63（2022 年 8 月）中。 
- Stjerna，*Polonius Revisited*（2023 年，Inside Rust 博客）。 
- **2026 年稳定目标**：“稳定并建模 Polonius Alpha”，https://rust-lang.github.io/rust-project-goals/2026/polonius.html
 - **工作组页面**：https://rust-lang.github.io/compiler-team/working-groups/polonius/
 - **Crate**：https://github.com/rust-lang/polonius（Datafrog/Datalog 参考 impl，现已被树内 alpha 取代）。 
- **NLL 回顾**：https://blog.rust-lang.org/2022/08/05/nll-by-default/

 ## §2 核心类型学科

 Rust 的所有权代数是`(owned T) ⊕ (&'a T) ⊕ (&'a mut T)`。 一个值只有一个所有者； 参考文献是二等的，伴随一生`'a`，并服从别名异或变异：任意数量`&T`, **或** 恰好是一个`&mut T`，永远不会两者兼而有之。 将运行放在所有者范围的末尾。 

注释面：寿命参数`'a, 'b, …`在`fn`,`struct`， 和`impl`。 大多数是通过生命周期省略推断的； 其余的都写得很明确了。 借用表达式`&e`,`&mut e`, 取消引用`*r`, 重新借用`&*r`。 

判断表（NLL/Polonius，简化）：在每个 MIR 程序点`P`，对于每笔贷款`L = (place, kind)`较早发布且仍然**有效**，没有冲突的访问`place`是允许的。 Polonius 将“still live”从 NLL“live at this lexical zone”重新表述为“贷款在 CFG 上流向仍然读取它的点”，这是 Datalog 形式的*origin*关系。 

主要示例（NLL 问题案例 #3 — 被 alpha 接受，被当前稳定拒绝）：```rust
fn get_or_insert<'a>(map: &'a mut HashMap<K, V>, k: K) -> &'a V {
    if let Some(v) = map.get(&k) { return v; }   // borrow #1 should end here
    map.insert(k, V::default());                  // but stable NLL keeps it live
    map.get(&k).unwrap()
}
```## §3 内存安全不变量

 别名异或变异，静态强制。 意味着：
 - 没有释放后使用（借用检查器禁止持有`&T`经过业主的下降）。 
- 没有双重释放（移动语义仅消耗所有者一次）。 
- 内存上没有数据竞争（因为`Send`/`Sync`来自同一学科；`&mut`根据定义是不共享的）。 
- 没有迭代器失效（在迭代时改变容器）`&`是活的被拒绝）。 

系统有意**不**保留能力隔离或效果跟踪； 生活在`unsafe`边界和`Send`/`Sync`自动特征。 

## §4 编译器实现成本

 - NLL 是一个`~`5–10k LOC 分析通过 MIR，通过区域相等进行生命周期推断，需要区域推断引擎。 
- Polonius alpha 是子集+CFG 图上的“位置敏感”可达性； 2025h2 实现通过了完整的树内测试套件和弹坑运行，但比 NLL 慢 10-20%（在团队的有限成本预算内）。 
- 完整的数据记录 Polonius (datafrog) 被放弃，因为它无法扩展到玩具箱之外。 
- 错误消息是一个多年的传奇：`error[E0502]`等已经经历了三代建议引擎和快速修复机制的演变。 即使现在，他们也需要 rust-lang.org 上的解释页面。 教训：没有世界一流诊断功能的健全借用检查器是无法使用的。 

## §5 制作/语言采用状态（2026 年 5 月）

 - NLL：自 Rust 1.63 (2022) 起稳定，默认四年。 
- Polonius alpha：出货落后`-Z polonius=next`每晚； 稳定报告是 2026 年项目的目标，但稳定的出货量仍然取决于 (a) 解决不透明类型的活性健全性问题和 (b) 将 a-mir-formality 正式模型上游到 Rust 参考中。 
- Async-fn-in-traits：自 Rust 1.75（2023 年 12 月）以来稳定，`dyn`异步特征的安全性将于 2025 年通过“RTN”返回类型表示法功能关闭。 
- Rust 本身就是生产证明：内核（Linux、Windows 组件）、浏览器、AWS Firecracker、所有主要的云运行时。 

## §6 Mochi 适配说明

 Mochi 是**类型检查但 GC 和 arena 支持的**。 完整的借用检查器与句柄 Cells 不兼容：Cell 可以自由复制（它是 8 个字节，按值），并且突变由 VM 介导（`STORE_FIELD`,`LIST_SET`），而不是直接内存写入。 Rust 意义上不存在别名问题，因为在源代码级别没有原始指针。 

仍然清晰映射的内容：

 - **作为文档纪律的终身省略**：中的每个函数`types/check.go`已经知道其参数的生命周期是“至少是调用”。 一个`&borrow`参数上的注释将是纯元数据，如果主体将参数存储到寿命较长的结构中，则会产生警告。 没有借阅检查器； 只是对现有类型通行证进行可达性检查。 
- **移动资源语义**：与 MEP-15 配对`io`/`fs`/`net`影响。 一个`FileHandle`可以标记值`consumed-by`其上`close`方法。 该检查是一次性的，不是完全线性的——更接近 Mochi 的“let vs var”规则（MEP-10 A3）。 
- **`mut`参数约定**：参数上的一个新关键字，表示“我将通过此句柄进行写入”。 虚拟机不需要它（句柄已经可变），但类型检查器可以将其用作提示并通过未声明的参数拒绝静默突变`mut`。 这反映了 Swift 的`inout`而且价格便宜。 

不兼容的部分：

 - 寿命参数`<'a>`关于用户类型。 Mochi 具有参数多态性（`poly.go`）但是添加第二个生命周期变量会使推理面加倍，而当 GC 执行工作时没有安全保障。 
- 重新借用`&*r`。 句柄取消引用句柄； 操作统一。 

vm3 中的代计数器`Cell`（12 位，参见`runtime/vm3/cell.go:42`）已经为 Mochi 提供了**动态**陈旧句柄检查 - 与 Polonius 静态所做的相反。 MEP-41 应该接受这一点并指出：“Mochi 在生成检查时捕获释放后使用，而不是在类型级别。”

 ## §7 MEP-41 的开放问题

 1.是最小的借用式注释`mut`/`borrow`参数值得它产生的诊断噪音吗？ 
2. MEP-41 是否应该引入`consume`VM 通过将源槽归零而不是真正的线性类型来遵守注释？ 
3. alpha 式的位置敏感分析是否可以重复用作 MEP-15 效应传播的引擎（两者都是流敏感子集传播问题）？ 
4.我们想要一个`Cell.kill()`急切地碰撞生成的运算符，给调用者一个明确的“我已经完成了这个句柄”？ 这是运行时的类似物`drop(x)`并让 MEP-41 保持纯粹的建议性，同时仍然让用户获得确定性破坏。 

使用的来源：Rust 项目目标 2026，https://rust-lang.github.io/rust-project-goals/2026/polonius.html； NLL 稳定帖子，https://blog.rust-lang.org/2022/08/05/nll-by-default/； Polonius 状态，https://rust-lang.github.io/polonius/current_status.html 。
