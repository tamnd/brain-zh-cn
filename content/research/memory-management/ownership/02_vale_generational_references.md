---
title: "淡水河谷世代参考"
description: "vm3 句柄设计的直接智能祖先：每个分配生成计数器、每个引用记住的生成以及对每个取消引用的检查。 相同的想法，不同的层次。"
tags: ["memory-safety", "ownership"]
weight: 20
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **作者**：埃文·奥瓦迪亚。 
- **规范文章**：“Vale 的内存安全策略：分代引用和区域”，https://verdagon.dev/blog/ Generational-references（最初于 2021 年 8 月，于 2023 年 7 月 9 日更新）。 早期 v1 位于 https://verdagon.dev/blog/ Generational-references-v1 。 
- **项目页面**：https://vale.dev/vision/safety- Generational-references 和线性混叠模型，https://vale.dev/linear-aliasing-model 。 
- **Memory Safety Grimoire**（2024 年 4 月 24 日）：对 14 种内存安全技术的调查，https://verdagon.dev/grimoire/grimoire。 
- **2024 年后续行动**：“Vale 区域的零成本内存安全，第 1 部分：不可变区域借用”，https://verdagon.dev/blog/zero-cost-borrowing-regions-part-1-immutable-borrowing 。 
- **加州理工学院论文 (2024)**：Theodore C. Watkins，“通过静态分析减少 Vale 的内存管理开销”，https://digitalcommons.calpoly.edu/theses/2348/。 
- **播客（2024 年 4 月）**：开发者之声，“Evan Ovadia 的 Vale 高级内存管理”。 
- **2024–2025 年作者状态**：从 2024 年 7 月到 2025 年 12 月，Ovadia 致力于 Modular 的 Mojo，添加线性类型、关联别名、结构扩展和 CPU/GPU 边界类型检查。 当淡水河谷探索团体借贷和新的混合时，他自己暂停了。 

## §2 核心类型学科

 没有注释表面。 每个分配都带有一个`currentGeneration: u64`用户负载上方的字段。 每个非拥有引用都是一个胖指针`(ptr, rememberedGen: u64)`。 在空闲时，分配器递增`currentGeneration`。 每次取消引用时，编译器都会发出：```
assert(*((u64*)alloc - offsetToGen) == ref.rememberedGen);
```拥有的参考文献并不带有被记住的一代； 它们在构造上是独一无二的，并且它们的生命周期就是结构所有者的生命周期，因此不需要检查。 因此，纪律是：

 - **拥有参考**：唯一，无生成，在范围出口处运行。 
- **Generational ref（非拥有）**：任意别名，使用时的动态活性检查。 

判断形式：琐碎。 没有借用检查器。 类型系统是一个普通的 Hindley-Milner-ish 系统，具有求和类型； 安全属性是*动态*强制执行的。 

主要示例：观察者可以保留对目标的代引用。 目标自由； 观察者的下一个调用会在检查站点发生恐慌，并提供有用的堆栈跟踪，而不是触发 UB。 Rust 中的相同代码需要`Rc<Weak<RefCell<…>>>`和体操。 

## §3 内存安全不变量

 **在任何引用上都没有释放后使用，内存开销可以忽略不计。** 检查是全面的：过时的句柄总是失败。 UAF 和 double-free 都减少了相同的代错配陷阱。 

它**不**保留的内容：别名异或变异、能力隔离、数据竞争自由。 多个参与者可以通过代际参考进行变异； Vale 通过将分代引用与区域相结合来解决数据竞争（不可变区域借用会跳过检查并在借用期间静态禁止写入）。 

## §4 编译器实现成本

 微观的。 编译器在每次取消引用时都会发出检查调用，除非它可以证明检查是多余的。 运行时成本是在 BenchmarkRL 地形生成器上针对使用三种不同内存策略编译的同一程序进行测量的：

 | 模式| 时间| 开销与不安全|
 |--------------------|---------:|--------------------:|
 |`unsafe-fast`| 43.82 | — |
 |`naive-rc`| 54.90 | 54.90 +25.29% |
 |`resilient-v3`（GR）| 48.57 | 48.57 +10.84% |

 较新的文章总结为 **2–10.84% 开销**，具体取决于访问模式。 该区域原型消除了紧密循环中的每次检查并接近零开销。 

每次分配内存成本：前导生成字段 8 字节。 每个非拥有引用：8 个字节用于与指针一起记住的生成。 淡水河谷指出，健康计划中的大多数裁判都是拥有的，因此倍增压力很小。 

错误消息质量：消息中没有编译时错误 - 检查失败是一个运行时陷阱，解引用站点为 PC。 这个故事是“错误在第一次使用时立即出现，而不是作为 UB”。 

## §5 制作/语言采用状态（2026 年 5 月）

 - 淡水河谷本身：开发已暂停； Ovadia 在 Modular 工作了 18 个月，致力于 Mojo，现在又回来探索“团体借用”。 
- 世代参考作为*想法*已经传播：它们被明确引用为 vm3 中的灵感（此代码库，`runtime/vm3/cell.go`），并在 2025 年的 D-lang 列表中作为候选默认安全引用类型进行讨论。 
- 还没有广泛部署的语言在生产中使用裸代引用设计； 最接近的类似物是跟踪 JVM/.NET 中的 GC 句柄，它携带生成位用于收集器簿记，而不是出于安全考虑。 

## §6 Mochi 适配说明

 这是已经与 vm3 一致的**系统。 映射是逐行的：

 | 淡水河谷 | 虚拟机3（`runtime/vm3/cell.go`) |
 |--------------------------------------------------|------------------------------------------------|
 | 64位`currentGeneration`每个对象 | 16位`gen`每个板条目上的字段（`vmString.gen`,`vmList.gen`， … 在`arenas.go`）。 |
 | 64位`rememberedGen`根据参考| 12位`gen`装入手柄 Cell 中`genShift=32`,`genMask=0xFFF<<32`。 |
 | 佩德雷夫`assert(curr == remembered)`|`accessors.go`通过查找来解析句柄`arena[idx]`并（在调试模式下）将单元的 12 位生成与板条目的 16 位生成进行比较。 |
 | 免费凹凸生成| 第 6 阶段标记-清除收集器将发生碰撞`gen`进入时重用（每`arenas.go`文档评论）。 |
 | 拥有 ref 会跳过检查 | VM 中的单所有者静态槽（函数局部变量）可以跳过 gen 检查； 只有存储在长期容器中的句柄才需要它。 |

 MEP-41 捕获 Vale 安全属性所需的最小表面语言更改是**根本没有** - 运行时已经为此付出了代价。 MEP-41 应该在上面添加的是：

 - 可选`weak`绑定上的关键字强制运行时保持 gen 检查，即使转义分析会让编译器跳过它。 这是用户告诉编译器“我希望有一天它会悬而未决，不要忽略检查”。 
- A`gc.kill(x)`内置（门控在 MEP-15 后面）`meta`effect），它会碰撞 gen *now*，在不改变类型系统的情况下给出确定性的破坏语义。 

不兼容性：vm3 的 12 位 gen 会包装同一插槽的每 4096 个释放。 Vale 的 64 位 gen 在实践中永远不会换行。 MEP-41 必须调用回绕窗口，并要求第 6 阶段的收集器拒绝重用任何其先前持有者在字节码中仍可访问的槽（这正是 GC 的现有工作）。 

效果系统搭配（MEP-15）：生成陷阱是运行时恐慌，而不是效果。 MEP-41 应该将“may-trap-on-stale-handle”分类为“隐式”效果，纯度上下文（查询谓词、编译时常量折叠）按照当前的方式处理`io`。 这是 MEP-15 未决的概括。 

选项纪律搭配 (MEP-16)：a`try_deref(h: Handle<T>): Option<T>`操作员可以将 gen-check 故障表面为`none`而不是陷阱。 这正是 MEP-16 向下一层延伸的无强制解开规则。 

## §7 MEP-41 的开放问题

 1. 12位gen应该加宽到16位还是24位？ 如果我们将 arenas 限制为 8 个，则 Cell 布局在 arena-tag 半字节中具有空间。 
2. 我们是否将各代作为一流类型公开给用户代码（`Weak<T>`-类似），还是将它们完全保留在内部？ 
3. Vale 地区的故事购买了约 10 倍的编译时检查省略。 vm3 的 BG（基本块组）通道已经进行了形状推断； 它也可以进行世代检查省略吗？ 
4. MEP-41是否想要一个`pin`颠簸的注释`gen`仅在明确的`unpin`，模仿线性混叠模型？ 这是最轻的借用故事。 
5. 我们如何在 JIT（vm3 MEP-39 deopt 路径）中显示生成检查失败而不超出 5-7% 的开销预算？ 

来源：https://verdagon.dev/blog/ Generational-references ； https://verdagon.dev/grimoire/grimoire ； https://vale.dev/vision/safety- Generational-references ； https://vale.dev/memory-safe ； 加州理工学院论文 https://digitalcommons.calpoly.edu/theses/2348/ 。
