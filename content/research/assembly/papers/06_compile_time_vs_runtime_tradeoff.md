---
title: "编译时与运行时的权衡"
description: "一篇关于 Mochi MEP-42 应该处于从“缓慢编译，快速运行”（LLVM -O3）到“中等速度编译和运行”（Cranelift，B3）到“立即编译，运行正常”（复制和修补，Sparkplug）的概念性文章。 包括根据 MEP-17 和 MEP-23 工作台数字得出的粗略预算。"
tags: ["native-codegen", "papers"]
weight: 60
date: 2026-05-18T18:14:16+07:00
---

## §1 出处

 - 这种权衡是整个 JIT 社区的民间传说； 在许多发表的论文和博客文章中进行了量化。 关键数据点：
 - Sparkplug：编译速度比 TurboFan 快约 10 倍，代码运行时速度慢约 5-10 倍。 V8 博客 https://v8.dev/blog/sparkplug。 
- Liftoff：编译速度比 TurboFan 快约 15-20 倍，代码速度慢约 1.1-1.5 倍（Sightglass 基准测试）。 https://v8.dev/blog/liftoff。 
- 复制和修补：编译速度比 LLVM 快约 100 倍，代码运行时速度慢约 2 倍。 Xu/Kjolstad PLDI 2021，https://fredrikbk.com/publications/copy-and-patch.pdf。 
- JSC 层比率：DFG ~4 倍基线编译时间； FTL ~6x DFG 编译时间。 皮兹洛，https://webkit.org/blog/10308/speculation-in-javascriptcore/。 
- Cranelift 与 LLVM：编译速度提高约 2-3 倍，代码速度降低约 10-30%。 字节码联盟回顾。 
- QBE 与 LLVM：编译速度加快约 5-10 倍，代码速度减慢约 30%（项目自己的说法：“高级编译器的 70% 性能在 10% 的代码中实现”）。 https://c9x.me/compile/。 
- Mochi 特定的基准编号：MEP-17（vm2 微基准）和 MEP-23（编译器 1 代码生成预算），引用自 /Users/apple/notes/Spec/（此处未枚举，因为它们是内部的）。 

## §2 技术/贡献

 概念模型：```
quality of generated code (runtime perf)
  ^
  |                                          * LLVM-O3, B3, TurboFan
  |                                    * Cranelift, FTL
  |                              * QBE
  |                        * Cranelift-fast, DFG
  |                  * Liftoff, Maglev
  |             * Sparkplug, JSC Baseline
  |       * Copy-and-Patch
  |  * Interpreter (no compile)
  +-------------------------------------------------------> compile speed
```右边是“立即编译，运行正常”。 左边是“编译慢，运行快”。 MEP-42 是第一阶段的工作； 用户明确表示“天真”。 这使我们处于右侧。 

**评估的三个具体选择：**

 1. **复制和修补**（CPython 3.13 模型）：编译速度相当于源代码的约 10 MB/s； 代码比 LLVM -O2 慢约 2 倍； 对于热循环，比 vm3 解释器快约 2-3 倍。 
2. **每操作码模板 JIT**（Sparkplug，Liftoff 风格）：编译速度 ~5 MB/s； 代码比优化后慢约 1.5-2 倍； 比 vm3 解释器快约 3-5 倍。 
3. **chibicc风格的单通道AOT到GAS asm + shell out到cc**：编译速度受限于`cc`（~1-2 MB/秒）； 代码比优化后慢约 3-5 倍（但 cc 确实为我们做了一些选择）； 比 vm3 解释器快大约 3 倍。 
4. **QBE后端**（文本SSA + shell out）：编译速度~3-5 MB/s； 代码比 LLVM -O2 慢约 30%； 比 vm3 解释器快约 5 倍。 

## §3 哪里闪光，哪里失败

 权衡曲线不是一个单一的数字； 这取决于工作量：

 **短期程序（CLI 工具、脚本、构建助手）：**
 - 编译时间主导总时间。 
- 复制和修补和火花塞大放异彩。 
- chibicc风格的AOT失败是因为`cc`调用速度慢。 

**长时间运行的程序（服务器、批处理作业、数据管道）：**
 - 运行时占主导地位。 
- QBE、Cranelift 或 LLVM 表现出色。 
- 复制和修补和 Sparkplug 将性能留在桌面上。 

**混合工作负载（Mochi 的典型：交互式 REPL 加上运行生产处理程序）：**
 - 分层策略获胜：为冷代码提供基线 JIT，为热代码提供优化层。 
- 但MEP-42的第一阶段不能分层； 我们选择一个点。 

## §4 状态（2026 年 5 月）

 - 每个主要的动态语言虚拟机都是分层的（V8、JSC、SpiderMonkey、BEAM、HotSpot、OpenJ9、.NET CoreCLR、Wasmtime）。 
- 最近的研究（Lesbre/Lemerre PLDI 2024）表明，通过廉价的抽象解释，即使是基线 JIT 也可以提速 30%。 
- 对于仅具有 AOT 输出的静态语言（Go、Rust、OCaml），这种权衡是单方面的：只有运行时性能很重要，因为编译时间会分摊到多次运行中。 
- Mochi 位于这些世界之间。 vm3 解释器存在，所以我们有一个运行时层； MEP-42 要求我们添加一个编译到本机的层。 

## §5 Mochi 的工程成本

 MEP-17 和 MEP-23 的粗略预算：

 - vm3 解释器以大约 CPython 3.13 的速度执行 Mochi bench 程序（在 1.5 倍以内，基于 MEP-17 数字）。 
- CPython 的复制和修补 JIT 比解释器提高了 2-9%。 Mochi 可能会看到类似的情况（我们称之为 5-15%）。 
- 每个操作码模板 JIT（Sparkplug 样式）可能会产生 30-50% 的改进，基于 V8 在优化的 JS 解释器上测量的 5-15%，这比 vm3 好得多。 
- 通过文本 SSA 的 QBE 排放可能会使数字工作负载提高 2-5 倍。 
- 基于 LLVM/MLIR 的优化层将在热循环上产生 5-10 倍的效果。 

**编译时预算**：MEP-23 设定了一个非正式目标“在 2024 年笔记本电脑上在 1 秒内编译出 10,000 行 Mochi 程序”。 这排除了第 1 阶段的 LLVM/MLIR。它非常适合复制和修补以及模板 JIT； 它与QBE紧密契合； 它稍微超过了 chibicc 风格的 shell-to-cc（10k LOC 上的 cc 接近 2-5 秒）。 

**按工作量推荐：**
 - 对于 Mochi REPL + 交互式使用：复制和修补（最快的编译，不错的运行）。 
- 对于 Mochi 脚本：模板 JIT（每次运行编译一次，不错的代码）。 
- 对于 Mochi 长时间运行的服务：QBE（编译速度较慢，代码质量提高 5 倍）。 
- 对于 Mochi AOT 二进制文件，我们向用户发送：chibicc-style +`cc -O2`。 编译速度慢，代码速度最快，不需要 LLVM。 

## §6 Mochi 适配说明

 -`runtime/vm3/`是现有的基线（无编译成本；解释器速度）。 
- 第一阶段的初始发射器应瞄准曲线上**最快的编译时间**点。 这主张复制和修补。 
- 第二阶段优化发射器应以 QBE 等效质量为目标。 
- vm3 解释器仍然是不受支持的操作或平台的始终可用的后备。 

## §7 MEP-42 的开放问题

 - 曲线上正确的第 1 相点是什么？ 我的建议（参见`naive/00_naive_summary.md`)：复制并修补。 
- 我们是否想要同时支持多个发射器，按文件或按功能选择？ （是的，最终。）
 - 我们如何衡量“简单的代码就足够好”？ Mochi MEP-42 验收基准是什么？ 
- 我们是否应该在 Mochi 语料库上与 CPython 3.13（解释器）、带有 JIT、Go 和 Rust 的 CPython 3.13 进行比较？ 
- 分层：第一阶段是单层。 我们什么时候添加第二层？ 

## §8 参考文献

 - Sparkplug 编号：https://v8.dev/blog/sparkplug。 
- 起飞数字：https://v8.dev/blog/liftoff。 
- 复制和补丁文件：https://fredrikbk.com/publications/copy-and-patch.pdf。 
- CPython 3.13 JIT 报告（Brandt Bucher）：https://peps.python.org/pep-0744/。 
- Cranelift/Wasmtime 2023 年回顾：https://bytecodealliance.org/articles/wasmtime-and-cranelift-in-2023。 
- QBE 设计说明：https://c9x.me/compile/。 
- Pizlo 关于 JSC 的猜测：https://webkit.org/blog/10308/speculation-in-javascriptcore/。 
- Lesbre/Lemerre 基线 JIT 与 AI 评估：https://inria.hal.science/hal-05407834v1/document。 
- Titzer “到底是谁的基线编译器？” CGO 2024：https://arxiv.org/pdf/2305.13241。
