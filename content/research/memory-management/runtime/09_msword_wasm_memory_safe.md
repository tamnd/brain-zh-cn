---
title: "MSWasm — 内存安全的 WebAssembly"
description: "一个 WebAssembly 扩展，用段和句柄取代线性内存。 句柄是不可伪造的、带有边界和出处的类型化指针——与 CHERI 功能紧密建模，但纯软件。"
tags: ["memory-safety", "runtime"]
weight: 90
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - 迈克尔、戈拉穆迪、博萨米亚、约翰逊、丹林格、迪塞尔科恩、瓦特、帕诺、帕特里尼亚尼、瓦塞纳、斯特凡。 **“MSWasm：切实执行不安全代码的内存安全执行。”** *POPL 2023*，PACMPL 第 1 卷。 7、第15条（不是OOPSLA 2023；提示有错误）。 
- 早期立场文件：Disselkoen 等人，“WebAssembly 的渐进式内存安全”，2019 年。 
- 后续：**Iris-MSWasm**，OOPSLA 2024 — Legoupil、Watt、Patrignani、Stefan 等人。 — Iris 的全机械化基础。 https://dl.acm.org/doi/10.1145/3689722。 
- 工具链：https://github.com/PLSysSec/ms-wasm（rWasm AOT 编译器、mswasm-graal JIT、mswasm-llvm C→MSWasm）。 
- 纸质 PDF：
 - https://cseweb.ucsd.edu/~dstefan/pubs/michael:2023:mswasm.pdf
 - https://arxiv.org/pdf/2208.13583

 ## §2 机制

 MSWasm 通过三件事扩展了 Wasm：

 1. **段。** 动态分配的线性内存区域，只能通过句柄访问。 每个段都有一个唯一的**段 ID**。 段内存中的字节带有一个**标记**，用于区分“原始字节”和“句柄的一部分”。 将半句柄读取为字节（反之亦然）会陷入陷阱。 
2. **句柄。** 句柄是一个4元组`(base, offset, bound, id)`。 操作上是一个胖指针，就像 CHERI 功能一样：
 -`base`和`bound`定义句柄可以寻址的段范围。 
-`offset`是跨度内的当前位置。 
-`id`唯一标识原始分配； 释放一个 id X 的句柄会杀死所有 id X 的句柄（捕获临时安全泄漏）。 
- 1.4 ABI 选择如何对句柄进行物理编码（16 字节、32 字节、打包位……）是故意留给编译器后端的。 
3. **新说明。**`τ.segload`,`τ.segstore`,`slice`（限制界限），`handle.add`（移位偏移），`segalloc`,`segfree`。 这些都不能“增加”句柄的权限——只能限制它。 

边界检查发生在每个`segload`/`segstore`。 时间安全性来自记录实时句柄 ID 的运行时分配器；`segfree(h)`停用该 ID； 稍后`segload`使用带有退役 ID 陷阱的手柄。 

该论文证明了线性资源微积分的可靠性，并使用一种新颖的“彩色内存位置”抽象来提供独立于编译器后端的内存安全性。 Iris-MSWasm 后来在 Coq 中实现了这一点。 

实施：
 - **纯软件**：每个句柄为16字节； 每次内存访问都会进行显式边界检查。 管理费用 22-198%，具体取决于强制执行的内容。 
- **硬件功能 (Arm CHERI)**：处理到 CHERI 功能的映射； 边界检查是硬件强制执行的。 开销下降至~51%。 

## §3 内存安全属性

 强大的空间安全性（没有跨段边界的 OOB 读/写）**加上**时间安全性（没有通过陈旧句柄的 UAF）**加上**出处（您不能从原始字节伪造句柄 - 字节标记强制执行此操作）。 

这是迄今为止所有 Wasm 提案中最强的内存安全特性，POPL 2023 论文正式证明了这一点。 

## §4 生产状况（2026 年 5 月）

 - MSWasm **不在**主流 Wasm 引擎中。 没有浏览器支持它。 参考实现（rWasm、mswasm-graal）是研究成果。 
- CG级WebAssembly标准轨道尚未采用MSWasm； 最接近主流的工作是 **memory64** 和 **multiple memory** 提案（参见文件 10），它们提供了较弱但更便宜的抽象。 
- 然而：MSWasm 正在“影响”标准轨道。 “分段内存”CG 讨论和提出的“wasm 指针”或“胖指针”提案很大程度上借鉴了 MSWasm。 Iris-MSWasm 赋予该提案正式可信度，值得认真对待。 
- 工业 CHERI 部署（Microsoft CHERIoT、Arm Morello）最有可能是生产中 MSWasm 式内存安全的第一个家。 

## §5 成本

 - **吞吐量。** 仅软件：PolyBenchC 上仅空间执行速度减慢 22%； 全空间+时间为 198%。 硬件辅助（CHERI）：51.7%。 
- **内存。** 句柄为 16 个字节（而 Wasm32 指针为 4 个字节），因此句柄丰富的数据结构需要 4 倍的指针开销。 
- **二进制大小。**新操作码很短； 编译器发出的边界检查序列使代码膨胀约 5-10%。 

这些数字解释了为什么主流 Wasm 还没有实现这一点：22% 对于一般用途来说太多了，198% 是不可想象的，而且 CHERI 硬件没有大规模部署。 

## §6 Mochi 适配说明

 MSWasm 的课程*准确*地映射到 vm3 的句柄 ABI (MEP-40 §6.1)：

 | MSWasm 概念 | vm3 等效 |
 |---|---|
 | 细分 | 每种类型的竞技场 (`kArenaList`,`kArenaString`等）|
 | 句柄（基数、偏移量、边界、id）|`Cell{arena_tag, generation, slab_index}`|
 | 处理`id`| 这`(arena_tag, slab_index)`一对|
 | 用于释放后使用检测的生成字段 | 12 位`generation`在细胞上|
 | 字节标记区分句柄和数据 | Mochi 在寄存器组中输入了插槽，因此这是隐式的 |
 |`segload`/`segstore`边界检查| 列表/字符串访问器方法（`StringBytes`,`ListGet`等）今天的边界检查 |

 所以 vm3 的 Cell *是*一个软件 MSWasm 句柄，仅限于固定大小的 base+id （我们不存储`bound`因为每个slab入口都有固定的结构）。 我们缺少什么：

 1. **具有有限权限的子句柄切片。** 今天是麻糬`list[T]`slice 是一个新的分配。 MS瓦斯姆的`slice`指令将手柄限制到位。 如果我们采用 Roc 风格的无缝切片（文件 02），我们应该将它们视为 MSWasm 风格的受限句柄：相同`(arena_tag, slab_index)`，加上包装`(start, len)`。 在取消引用时，该代必须与父代相匹配。 这“也”免费为我们提供了 MSWasm 在切片上的时间安全性。 
2. **针对 vm3 的显式内存安全声明。** 现在 MEP-40 §9 讨论的是回收，而不是内存安全。 MEP-41 应该用精确的声明来声明：“vm3 通过访问器层边界检查对所有句柄取消引用强制执行空间安全，并通过生成字段强制执行时间安全。” 这就是 MSWasm 属性，用我们的语言编写。 
3. **Iris-MSWasm 式机械化（长期）。** 不在 MEP-41 的范围内，但 OOPSLA 2024 后续版本表明，正式机械化这种内存安全属性是“可能”的。 未来的 MEP-50 可能会尝试对 vm3 进行相同的操作。 

与 Mochi 的设计精神“不冲突”。 我们已经完成了大部分工作； MEP-41 只需要写下不变量。 

## §7 MEP-41 的开放问题

 - 我们应该向 vm3 添加显式的“字节标签”模式吗？ 可能不会——我们从不将句柄存储在板背衬片内； 它们只存在于打字的寄存器库中。 字节标签不变量*通过构造*成立。 
- MSWasm 198％的软件开销是警告镜头。 我们如何保持 vm3 访问器层边界检查的成本低廉？ 答案：依靠编译器3的静态类型信息来消除对可证明的边界访问的检查，退回到运行时检查。 
- 对于长时间运行的 Mochi 进程的生命周期来说，生成字段 12 位是否“足够”？ 在换行前每个槽重复使用 4096 次时，热槽可以在几秒钟内换行。 需要扩大生成范围或限制时隙重用率。 
- 采用 MSWasm 型内存安全声明是否会影响 Mochi 的 FFI 故事？ 如果 C 代码可以将原始指针创建到我们的支持切片中，那么不变量就会被破坏。 欧洲议会议员需要说：没有 FFI 取消对竞技场支持的引用。 

## 来源

 - [MSWasm POPL 2023 论文（UCSD 镜像）](https://cseweb.ucsd.edu/~dstefan/pubs/michael:2023:mswasm.pdf)
 - [MSWasm arXiv 预印本](https://arxiv.org/pdf/2208.13583)
 - [Iris-MSWasm OOPSLA 2024](https://dl.acm.org/doi/10.1145/3689722)
 - [MSWasm 工具链 (PLSysSec/ms-wasm)](https://github.com/PLSysSec/ms-wasm)
 - [立场文件：WebAssembly 的渐进式内存安全](https://cseweb.ucsd.edu/~dstefan/pubs/disselkoen:2019:ms-wasm.pdf)
