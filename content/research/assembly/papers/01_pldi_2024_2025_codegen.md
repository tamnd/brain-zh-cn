---
title: "PLDI 2024 和 2025：相关代码生成论文"
description: "旗舰 PL 会议的最新工作涉及轻量级后端、基线 JIT 设计、堆栈字节码的超级优化以及避开重量级编译的库组合。"
tags: ["native-codegen", "papers"]
weight: 10
date: 2026-05-18T18:09:59+07:00
---

## §1 出处

 - PLDI 2024：第 45 届 ACM SIGPLAN 编程语言设计和实现会议，丹麦哥本哈根，2024 年 6 月 24-28 日。PACMPL 第 8 卷论文集，无 PLDI：https://dl.acm.org/toc/pacmpl/2024/8/PLDI。 
- PLDI 2025：第 46 版，韩国首尔，2025 年 6 月 16-20 日。PACMPL 第 9 卷论文集，无 PLDI：https://dl.acm.org/toc/pacmpl/2025/9/PLDI。 
- 会议页面：https://pldi24.sigplan.org/ 和 https://pldi25.sigplan.org/。 

## §2 技术/贡献

 下面总结了 PLDI 2024-2025 中与 MEP-42 的“naive native codegen”章程最相关的六篇论文。 

### 1. Lesbre & Lemerre，“用抽象解释进行编译”（PLDI 2024）
 - 作者：Dorian Lesbre、Matthieu Lemerre（CEA LIST，法国）。 
- DOI：10.1145/3656447（PACMPL 第 8 卷，PLDI）。 
- 想法：在编译时对正在编译的字节码运行抽象解释器，捕获常量事实、值范围和寄存器可用性不变量。 使用这些事实来专门化发出的机器代码，而无需构建完整的优化 IR。 
- 结果：与直接模板转换器相比，发出的代码大小减少了 12%（几何平均值），执行速度提高了 30%，且不损害编译时开销。 
- 后续“抽象解释器基线 JIT 值得吗？” （HAL 预印本位于 https://inria.hal.science/hal-05407834v1/document）为 Pharo Smalltalk VM 实现了多个基线 JIT 变体，并确认该技术在生产风格设置中得到了回报。 
- Mochi 相关性：“朴素基线 + 微小的抽象解释器”组合可以以非常低的编译时间成本为我们提供 Mochi 质量的代码生成。 

### 2. SuperStack：Albert 等人，“通过贪婪、基于约束和 SAT 技术对堆栈字节码进行超级优化”(PLDI 2024)
 - 作者：Elvira Albert、Pablo Gordillo 等人。 （马德里康普顿斯大学）。 
- ACM DOI：10.1145/3656435（PACMPL 第 8 卷，PLDI）。 
- 想法：通过结合贪婪预求解器、基于约束的推理和 SAT 搜索来超级优化堆栈字节码（WebAssembly、EVM）。 贪婪阶段收紧了任何等效最优序列长度的界限； 约束和 SAT 阶段在该范围内搜索。 
- 结果：500,000 个样本序列的优化时间减少约 4 倍，与之前的超级优化器相比，优化增益大大增加。 
- Mochi 相关性：Mochi vm3 字节码在某些位置进行了堆栈标记。 SuperStack 的算法可以挖掘常见 Mochi 操作序列的规范替代品作为构建时的窥视孔通道。 集成成本低廉。 

### 3. Stratton 等人，“托管运行时的乐观堆栈分配和动态堆化”(PLDI 2024)
 - 作者：Aditya Anand 等人。 （印度理工学院马德拉斯）。 
- 想法：将静态逃逸分析与运行时“堆化”挂钩相结合。 对象从堆栈开始； 如果它们通过捕获闭包等功能逃逸，运行时会将它们动态移动到堆中。 
- 结果：在托管运行时上演示； 具有有限运行时间开销的非平凡加速。 
- Mochi 相关性：Mochi 的竞技场分配器可以从中受益：在可能的情况下进行堆栈提升，当逃逸是动态时回退到竞技场分配。 MEP-42 的第 2 或第 3 阶段。 

### 4. Bansal、Sharlet、Ragan-Kelley、Amarasinghe，“黑盒子例程的轻量级和局部感知组合”（PLDI 2025）
 - DOI：10.1145/3729292。 
- 预印本：https://dspace.mit.edu/bitstream/handle/1721.1/164683/3729292.pdf。 
- 系统名称：蕨类植物。 
- 想法：在没有完整的重量级优化器的情况下编写库子例程（认为：密集线性代数内核）。 用数据生产/数据消费模式注释子例程； Fern 仅使用这些注释来跨越边界融合。 
- 结果：跨多个域匹配手动融合的手动调整库（Intel OneDNN 等）。 
- Mochi 相关性：无需致力于 LLVM 或 MLIR 即可实现“快速 Mochi 数字”的路径。 注释`runtime/vm3`具有 Fern 风格元数据的数字内核； 让一个小麻糬边作曲家跨越界限融合。 

### 5. 使用语言模型生成类型约束的代码 (PLDI 2025)
 - 网站：https://pldi25.sigplan.org/details/pldi-2025-papers/25/。 
- 想法：使用LLM生成受静态类型信息约束的代码。 与 MEP-42 的“朴素发射器”章程不太相关，但值得注意，因为它改变了“朴素”的含义：在未来的世界中，代码生成可能部分由 LLM 驱动，部分由模板驱动。 
- 麻糬相关性：没有什么直接的。 可能的 MEP-50+ 方向。 

### 6.从批处理到流处理：自动生成在线算法（PLDI 2024）
 - 网站：https://pldi24.sigplan.org/details/pldi-2024-papers/42/。 
- 想法：自动将批处理式算法编译为增量/在线版本。 
- Mochi 相关性：没有直接用于 codegen 的内容； 如果 Mochi 添加反应式或流式原语，则相关。 

## §3 哪里闪光，哪里失败

 Lesbre/Lemerre 摘要解释论文是最直接适用的。 它验证了向模板发射器添加约 500 LOC 的分析可以收回 30% 的性能。 SuperStack 是最便宜的窥视孔增益附加组件。 班萨尔等人。 是最有野心的； 对于 Mochi 的数值和数组密集型工作负载很有用。 

乐观堆栈分配论文是第二阶段的附加内容，而不是第一阶段的必备内容。 

编译时配置文件：抽象解释器方法增加了线性开销，SuperStack 是离线的（构建时），Fern 是构建时注释加上链接时组合。 

## §4 状态（2026 年 5 月）

 - 所有论文均已发表； PACMPL DOI 已上线。 
- 这些特定系统尚未进行生产部署，但正在采用这些技术：
 - Pharo 和 Squeak Smalltalk VM 正在试验 Lesbre/Lemerre 抽象解释方法。 
- WebAssembly 工具链（binaryen、wasm-opt）具有 SuperStack 改进的先前窥视孔超级优化。 
- Fern 正在上游进入 TACO（Kjolstad 的编译器）和 TVM。 

## §5 Mochi 的工程成本

 - Mochi 的 Lesbre/Lemerre 摘要翻译：~3 周（“小而聪明”的传递）`compiler3/ir/`）。 
- SuperStack 窥视孔重写器：如果我们将其视为离线工具，大约需要 2 周。 
- 蕨类融合：约 6-8 周。 实质性但有限。 

对于 MEP-42 第 1 阶段，这些都不是必需的。 它们都是可盈利的第二阶段新增项目。 

## §6 Mochi 适配说明

 -`compiler3/opt/`将容纳抽象解释通行证。 
-`compiler3/ir/`是 SuperStack 式窥视孔替换的自然目标（构建时工具生成`opt/peep_table.go`）。 
-`runtime/vm3/`数字内核（arrays.go、bignum.go、lists.go）是自然的 Fern 注释目标。 

## §7 MEP-42 的开放问题

 - 第一阶段是否应该包括这些 PLDI 2024-2025 想法中的任何一个，还是首先严格交付原始模板？ 
- 对于 SuperStack，我们的等价检查预言机是什么？ vm3 解释器是自然的基本事实。 
- 对于抽象解释来说，格子是什么？ 常数？ 范围？ 与竞技场排版？ 
- 对于 Fern，我们想要向用户代码公开注释还是将它们保留在内部？ 

## §8 参考文献

 - PLDI 2024 论文轨道：https://pldi24.sigplan.org/track/pldi-2024-papers。 
- PLDI 2025 论文轨道：https://pldi25.sigplan.org/track/pldi-2025-papers。 
- PACMPL 第 8 卷 PLDI 问题：https://dl.acm.org/toc/pacmpl/2024/8/PLDI。 
- PACMPL 第 9 卷 PLDI 问题：https://dl.acm.org/toc/pacmpl/2025/9/PLDI。 
- Lesbre/Lemerre 后续文章“抽象解释器基线 JIT 值得吗？”：https://inria.hal.science/hal-05407834v1/document。 
- Fern（Bansal 等人）预印本：https://dspace.mit.edu/bitstream/handle/1721.1/164683/3729292.pdf。 
- Pavel Panchekha 的“PLDI'25 的（对我而言）杰出论文”博客：https://pavpanchekha.com/blog/pldi25.html。
