---
title: "与 Naive Mochi 后端相关的编译器教科书（2022-2026）"
description: "Mochi 工程师在实施 MEP-42 第 1 阶段时应保持开放的已发布材料。Cooper/Torczon 第 3 版用于规范理论，Nystrom 用于字节码编译器实践演练，Appel 用于对经过验证的编译器感兴趣，以及涵盖简单后端的 2024-2026 年课程材料。"
tags: ["native-codegen", "papers"]
weight: 50
date: 2026-05-18T18:13:12+07:00
---

## §1 出处

 - Cooper, Torczon，*设计编译器*，第 3 版，Morgan Kaufmann，2022 年 11 月 21 日。ISBN 978-0-12-815412-0。 荣获 2024 年 TAA 教科书优秀奖。 
- 出版商页面：https://shop.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0。 
- ScienceDirect：https://www.sciencedirect.com/book/9780128154120/engineering-a-compiler。 
- Nystrom，Robert，*Crafting Interpreters*，Genever Benning，2021。免费在线：https://craftinginterpreters.com/。 
- Appel, Andrew W.，*ML 中的现代编译器实现* (1998) / *Java* (2002) / *C* (1998)。 剑桥大学。 长期运行的规范教科书。 https://www.cs.princeton.edu/~appel/modern/。 
- Aho、Lam、Sethi、Ullman，*编译器：原理、技术和工具*，第二版（龙之书），Addison-Wesley，2006 年。 
- Wirth，Niklaus，*编译器构造*，免费 PDF：https://people.inf.ethz.ch/wirth/CompilerConstruction/。 
- Muchnick, Steven，*高级编译器设计和实现*，Morgan Kaufmann，1997 年。 
- 2024-2026 年课程材料：CMU 15-411（编译器设计）、MIT 6.035、斯坦福大学 CS143/CS343 讲义（公开）。 

## §2 技术/贡献

 ### Cooper 和 Torczon 第三版 (2022)
 根据第二版进行重组：关于语义阐述、命名和可寻址性的运行时支持以及代码形状的单独章节。 对 MEP-42 重要的章节顺序：

 - 第 7 章：代码形状（AST 模式如何转换为目标操作）。 
- 第 11 章：指令选择（基于图块的匹配、动态编程）。 
- 第 12 章：指令调度（列表调度、软件流水线）。 
- 第 13 章：寄存器分配（图形着色、线性扫描以及本地自下而上分配的新覆盖范围）。 

这本书反映了作者在莱斯大学数十年在图形着色分配、生命范围分割和重新物化方面的研究。 

### Nystrom，《Crafting Interpreters》（2021 年，免费在线）
 - 两个端到端解释器：Java 中的树形遍历解释器 (jlox) 和 C 中的字节码 VM (clox)。 
- clox 编译器是 Pratt 解析器驱动的单遍编译器，直接生成字节码。 没有 AST。 
- 普拉特解析章节被广泛引用为最清晰的已发表解释。 
- NaN 装箱、Lua 风格的上值以及简单的标记和清除 GC 都包含在内。 
- 最实际的是：clox 演示了约 3000 LOC 的单遍编译器的工程设计。 

### Appel，现代编译器实现
 - “Tiger 语言”运行示例带您从词法分析器到三个版本（ML、Java、C）的寄存器分配。 
- 寄存器分配章节是对带有迭代合并的图形着色的标准介绍。 
- 与 CompCert 自然配对（Appel 的框架支持许多经过验证的编译器工作）。 

### Wirth，编译器构建
 - Oberon-2 参考编译器位于 Oberon 源代码的约 3000 个 LOC 中。 
- 单通道设计，递归下降，直接发射。 
- 免费PDF，演示“一个人可以构建一个编译器”论文。 

### 2024-2026 课程材料
 - CMU 15-411：https://www.cs.cmu.edu/~janh/courses/411/。 项目：构建一个C0编译器。 涵盖SSA寄存器分配、线性扫描、指令选择。 
- 麻省理工学院 6.035：https://6.035.csail.mit.edu/。 项目：构建 Decaf 编译器。 
- 斯坦福 CS343/CS242：有关编译器设计的讲义，包括基线 JIT 材料。 
- UWaterloo CS444：专注于面向对象后端的编译器构建。 

## §3 每本书的闪光点和失败点

 ### 库珀/托尔松
 - **闪耀**：理论+实践的平衡。 仅寄存器分配一章就值得一读。 
- **失败**：仅关注 JIT 特定主题。 没有涵盖内联缓存或模板 JIT。 

### 尼斯特罗姆
 - **闪耀**：动手操作，免费，具有完整源代码。 clox VM 本质上是一个小型 Mochi vm3 原型。 
- **失败**：根本没有本机代码生成。 停在字节码 VM 处。

###阿佩尔
 - **亮点**：严格处理寄存器分配，通过树模式匹配进行指令选择。 
- **失败**：过时的例子（Tiger 来自 20 世纪 90 年代的教学法）。 ML版本是最干净的； Java 版本显示出它的年龄。 

### 沃斯
 - **闪耀**：证明您可以在教科书大小的代码库中构建真正的编译器。 
- **失败**：仅针对 Wirth 自己的 RISC ISA； 跨架构建议很少。 

### 现代课程材料
 - **闪耀**：免费、最新、在课堂环境中经过充分测试。 
- **失败**：通常针对比 Mochi 小的教学语言（C0、Decaf）。 

## §4 状态（2026 年 5 月）

 - Cooper/Torczon 第三版是占主导地位的研究生教科书。 屡获殊荣，最近修订。 
- Nystrom 继续在线更新*Crafting Interpreters*； 这本书实际上已成为业余语言实现者的入门指南。 
- Appel 的系列仍在印刷中，但未更新； ML 版本（1998）是最受推荐的。 
- 对于现代从业者来说，《龙书》被广泛认为已经过时； 仅对解析理论有用。 
- 沃斯的书仍然是小众但鼓舞人心的参考书。 
- CMU 15-411 和 MIT 6.035 每年更新其材料； 两者都维护包含学生入门代码的 GitHub 存储库。 

## §5 Mochi 的工程成本

 零直接集成成本。 这些都是参考资料。 

但是：围绕这些书组织一个 Mochi 学习周期将是一个力量倍增器。 MEP-42 实施团队的建议阅读清单：

 1. Nystrom Ch 14-30（第三部分，C clox 字节码 VM）：2 周。 
2. Cooper/Torczon 第 7、11、13 章：3 周。 
3. chibicc 源码遍历（每天 1 次提交）：3 周。 
4. Liftoff + Sparkplug 源码浏览以及 V8 博客文章：2 周。 

总阅读量：团队约 10 周。 通过减少设计死角来收回成本。 

## §6 Mochi 适配说明

 -`runtime/vm3/`结构上类似于 Nystrom 的 clox：具有类型化值的基于堆栈的字节码 VM。 
-`compiler3/ir/`应由 Cooper/Torczon Ch 4（中级代表）通知。 
-`compiler3/regalloc/`直接摘自 Cooper/Torczon 第 13 章和 Appel 关于着色的章节。 
-`compiler3/emit/`借鉴了 chibicc 的形状`codegen.c`。 

## §7 MEP-42 的开放问题

 - 我们是否采用标准教科书 IR 形状（例如 SSA），还是在整个管道中保留 vm3 堆栈机字节码？ 
- 我们是否应该发布麻糬风味的“Crafting Interpreters”伴侣作为文档？ 
- 我们在内部设计文档中需要多少教科书材料，而不是外部资源链接？ 

## §8 参考文献

 - Cooper/Torczon 第三版：https://shop.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0。 
- 制作翻译：https://craftinginterpreters.com/。 
- Crafting Interpreters 目录：https://craftinginterpreters.com/contents.html。 
- Appel 的现代编译器实现：https://www.cs.princeton.edu/~appel/modern/。 
- Wirth 编译器构建 PDF：https://people.inf.ethz.ch/wirth/CompilerConstruction/。 
- CMU 15-411 课程页面：https://www.cs.cmu.edu/~janh/courses/411/。 
- chibicc（上山日文书的姊妹篇）：https://github.com/rui314/chibicc。 
- Nystrom 的“Crafting Crafting Interpreters”事后分析：https://journal.stuffwithstuff.com/2020/04/05/crafting-crafting-interpreters/。
