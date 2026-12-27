---
title: "经典单遍代码生成"
description: "树形遍历到元组到本机组装。 当您在性能之前想要正确性时，来自 Dragon Book 和 Cooper/Torczon 的教科书配方仍然是正确的起点。"
tags: ["native-codegen", "naive"]
weight: 40
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - Aho, Sethi, Ullman，“编译器：原理、技术和工具”（龙书），1986 年第 1 版，第 2 版（Aho、Lam、Sethi、Ullman）2006 年。ISBN 0-321-48681-1。 
- Cooper, Torczon，“设计编译器”，第 3 版，Morgan Kaufmann，2022 年 11 月（ISBN 978-0-12-815412-0）。 荣获2024年TAA教材优秀奖。 
- 出版商页面：https://shop.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0。 
- ScienceDirect 目录：https://www.sciencedirect.com/book/9780128154120/engineering-a-compiler。 
- Muchnick，“高级编译器设计和实现”，1997 年（仍被引用）。 
- Wirth，“编译器构造”（来自 ETH 的免费 PDF）。 

## §2 技术/贡献

 这里的“单遍”是指：在 AST 或 IR 的一次遍历中，直接生成目标代码，无需单独的优化遍。 

**管道形状：**```
source --lex--> tokens --parse--> AST --typecheck--> annotated AST
       --walk--> instruction tuples --emit--> assembly text
```步行是规范的递归下降。 对于一个表达式`a + b * c`，你：
 1. 步行`+`节点。 
2. 左递归，发出`mov r1, [a]`。 
3. 递归权`*`，发射`mov r2, [b]; imul r2, [c]`。 
4. 发射`add r1, r2; mov [tmp], r1`。 

**寄存器分配选择**（Cooper/Torczon 第 13 章）：
 - **本地，下次使用**：跟踪接下来使用哪些临时文件； 泄漏临时使用的最远的未来。 每个基本块为 O(n)。 
- **Tree-walk**：在 AST 遍历期间使用简单的堆栈规则分配寄存器； 当堆栈超出物理寄存器时溢出。 
- **堆栈机发出**：完全跳过寄存器并压入/弹出。 运行时最慢，但基本正确。 

**调用约定**转至平台 ABI（适用于 Linux/macOS x86-64 的 System V AMD64 ABI；适用于 arm64 的 AAPCS64）。 编译器发出`call f`并让平台工具解决。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 尽可能小的编译器。 完整的单通道 C-ish 后端约为 2000 LOC。 
- 编译时间与源大小成线性关系，具有微小的常数。 
- 易于调试：发出打印精美的 asm 并读取它。 
- 教学清晰； 常走的路。 

**失败：**
 - 代码质量比 -O2 慢 3-10 倍。 
- 没有公共子表达式消除，没有死代码消除，没有循环提升。 
- 寄存器匮乏的 ISA 上的溢出严重（32 位模式下的 x86 是一场噩梦；具有 16 个 GPR 的 x86-64 就很好）。 
- 无法利用 SIMD 或任何超出 AST 形状建议的硬件功能。 

编译时间配置文件：O(n) 源代码行，对于手写发射器约为 100,000-1,000,000 行/秒。 

## §4 状态（2026 年 5 月）

 - 教育编译器的通用默认值（例如 chibicc、Wirth 的 Oberon-2 编译器、ML/Camlight）。 
- 由**Go 的编译器在早期**用于生产（Go 1.0-1.4 单遍遍历，在 1.7 中被 SSA 取代）。 
- Cooper/Torczon 第三版是有记录的现代教科书； 2022年9月刷新，荣获2024年TAA奖。 
- 较新的处理方法：Appel 的“现代编译器实现”系列（ML/Java/C 版本）、Crafting Interpreters（Nystrom，在 https://craftinginterpreters.com/ 免费），用于 clox 风格的单通道字节码编译器。 
- 没有“弃用”，因为它是编译器工程的基础。 

## §5 Mochi 的工程成本

 发出 x86-64 GAS 或 NASM 汇编文本的单通道 Mochi 后端：

 - 1 周：引导`EmitContext`带有标签分配器、符号的小型字符串表、溢出槽分配器。 
- 2 周：每次操作发出函数，每个操作一个`compiler3/ir/Op`。 每个函数读取操作数`Cell`s 并发出 1-10 条指令。 
- 1 周：函数序言/结尾，调用约定管道。 
- 1 周：向 GNU 支付费用`as`和`ld`（或者`cc`用于链接）。 在 macOS 上，使用系统`clang -c -o`。 
- 1周：针对语料库进行冒烟测试`compiler3/corpus/`。 

总计：生成正确（但速度较慢）二进制文件的工作 x86-64 后端大约需要 6 周。 

这是从 Mochi 到本地的最便宜的路径。 输出二进制文件将比热循环解释的 vm3 慢 5-10 倍（因为帧槽弹跳），但对于冷启动，它可以快 20 倍。 

## §6 Mochi 适配说明

 -`compiler3/ir/`已经有一个打字的IR。 一个节点一个节点地走。 
-`compiler3/regalloc/`作为存根存在。 这里有一个简单的下次使用分配器； 稍后我们可以用线性扫描或图形着色来替换，而无需接触发射器。 
-`compiler3/emit/`是每个操作发射函数的自然家园。 
-`runtime/vm3/cell.go`定义 Cell，发出的代码将其操作为`uint64_t`价值观。 
-`runtime/vm3/arenas.go`提供发出的代码取消引用的类型化区域指针。 保留一个被调用者保存寄存器（R15）作为“arena base”指针。 

单遍方法是 **AOT** 的正确起点。 对于 JIT 来说，复制和修补的优势在于简单性。 

## §7 MEP-42 的开放问题

 - 我们是否发出汇编文本并输出到`as`，或者我们直接通过 Go 汇编器库链接？ 
- 如果我们掏钱，我们能否容忍对平台工具链的依赖（`cc`在 macOS 上，`as`+`ld`在Linux上，`link.exe`在 Windows 上）？ 
- 当我们用完寄存器时，溢出策略是什么？ 堆栈槽？ 竞技场手柄？ 
- 调用约定：System V vs AAPCS64 vs Mochi-internal？ 
- 我们是否像 C 那样支持 Mochi 源代码中的内联汇编？ 如果是这样，就会影响 IR 形状。 
- 调试信息：我们是在第一遍中发出 DWARF，还是转至 MEP-44？ 

## §8 参考文献

 - Cooper, Torczon，“编译器工程”，第 3 版，2022 年 (https://shop.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0)。 
- Aho、Lam、Sethi、Ullman，“编译器：原理、技术和工具”，第 2 版，2006 年。 
- Bob Nystrom，“Crafting Interpreters”，免费，请访问 https://craftinginterpreters.com/。 
- Andrew Appel，“ML/Java/C 中的现代编译器实现”，剑桥大学。 
- Niklaus Wirth，“编译器构造”，2005 年免费 PDF，https://people.inf.ethz.ch/wirth/CompilerConstruction/。
