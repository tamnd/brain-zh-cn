---
title: "Cranelift 内部结构：ISLE、携带证明代码和可移植后端故事"
description: "2020 年代研究最活跃的中层编译器后端。 ISLE 用于指令选择，用于 Wasm 沙箱内存访问的证明代码，以及用于验证指令降低规则的 VeriISLE。 当前“便携式代码生成框架的设计和实现”工作线就在其中。"
tags: ["native-codegen", "papers"]
weight: 40
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - Cranelift 项目（字节码联盟，领导者 Chris Fallin）：https://cranelift.dev/。 来源：https://github.com/bytecodealliance/wasmtime/tree/main/cranelift。 
- ISLE 博客文章（Chris Fallin，2023 年 1 月 20 日）：“Cranelift 的指令选择器 DSL，ISLE：术语重写变得实用”，https://cfallin.org/blog/2023/01-20/cranelift-isle/。 
- “Cranelift 的新后端，第 1 部分：指令选择”（Chris Fallin，2020 年 9 月 18 日）：https://cfallin.org/blog/2020/09/18/cranelift-isel-1/。 
- ISLE 语言参考：https://github.com/bytecodealliance/wasmtime/blob/main/cranelift/isle/docs/language-reference.md。 
- 字节码联盟 2023 年回顾：https://bytecodealliance.org/articles/wasmtime-and-cranelift-in-2023。 
- VeriISLE（Monica Pardeshi，CMU 论文 2023）：http://reports-archive.adm.cs.cmu.edu/anon/2023/CMU-CS-23-126.pdf。 
- VeriWasm（沙箱证明的先前工作）：“VeriWasm：已验证的推测侧通道缓解”，USENIX Security 2022。 

## §2 技术/贡献

 ### 起重机架构
 - CLIF：高级IR。 SSA，机器无关。 
- Vcode + MachInst：每个目标 IR 层。 Vcode是每块机器指令列表； MachInst 是每个目标的指令定义。 
- ISLE：从 CLIF 到 MachInst 的指令降低规则。 DSL。 
- MachBuffer：实际的代码发射缓冲区，具有标签/修复跟踪和分支缩短窥视孔。 

### ISLE（指令选择降低表达式）
 - 静态类型、术语重写语言。 规则的形式为`(rule (Op args) (impl args))`。 
- ISLE 元编译器将规则编译成生成的 Rust 中的单个决策树，在重叠规则之间共享工作并尊重用户优先级。 
- 用于每个目标指令选择（4 种架构：x86-64、aarch64、s390x、riscv64）和与机器无关的重写。 
- 设计为**双重用途**：相同的规则驱动编译器并用作形式验证的规范。 

### Cranelift 中的携带证明代码 (PCC)
 - 目标：证明每个 Wasm 内存访问都保留在其沙箱内。 
- 实现（领导：Chris Fallin）：每个加载/存储都带有关于其边界的静态事实。 编译器通过优化传递传播这些事实。 在发出时，证明者检查事实是否仍然成立。 
- 权衡：编译时成本小，Wasm 作为沙箱用例的安全性大。 
- 与翻译验证（将输出与预言进行比较）不同。 PCC 通过管道传送证明。 

### VeriISLE（Pardeshi 2023，卡内基梅隆大学）
 - ISLE 规则的模块化验证器。 向 ISLE 规则添加注释，表达每个术语的语义。 
- 使用SMT求解器（Bitwuzla，Z3）来释放单个降低规则的正确性证明。 
- 演示了重现 3 个已知的 Cranelift 错误（一个 CVE-9.9），发现了 2 个新错误，并识别了一个未指定的编译器不变量。 
- 将 ISLE 建立为易于验证的 DSL。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - ISLE DSL 体积小，写入速度快，验证速度快。 Cranelift 的 4 架构支持很大程度上是声明性的。 
- PCC 以有限的编译时间开销提供有意义的安全保证。 
- 整个堆栈采用 Rust、单一语言，没有 FFI 怪癖。 
- 积极开发：Cranelift 的改进会在每个 Wasmtime 版本中进行。 

**失败：**
 - 不天真。 Cranelift 是一种优化编译器，而不是基线编译器。 Winch（Wasmtime 基线）的全部目的是“避免”Cranelift 的编译时成本。 
- 仅生锈。 从 Go 重用 Cranelift 需要 IPC 或 cgo。 
- PCC 基础设施给 IR 层增加了不小的复杂性。 
- ISLE 有自己的学习曲线（带有 Prolog 式回溯的术语重写范式）。 

## §4 状态（2026 年 5 月）

 - Cranelift 是 Wasmtime、Lucet（已弃用）和几个基于 Rust 的 VM（例如 SpiderMonkey 替换实验、GraalVM Native Image 替代方案）的生产代码生成器。 
- 截至 2023 年，ISLE 已被所有四个 Cranelift 后端采用。 
- 现在在 Wasmtime 中默认启用 PCC 以进行 Wasm 线性内存访问。 
- VeriISLE已得到论证； 与 Cranelift 的 CI 的全面集成正在进行中。 
- Cranelift 被多项开发者调查评为“2024 年最佳 Wasm 工具链”。 

## §5 Mochi 的工程成本

 直接从 Mochi 重用 Cranelift：通过子流程约 6 周（运行`cranelift-compile`通过 Mochi 发出的 CLIF 文本），或通过 cgo/FFI 绑定到 libcranelift 约 12 周。 

采用 **仅 ISLE** 作为我们的 DSL：约 3 周将 Mochi 的每操作降低编写为 ISLE 规则，然后使用 Cranelift 的 ISLE 编译器生成基于 Rust 的代码发射器。 注意：只有当我们愿意依赖 Rust 时这才有帮助。 

对于纯 Go Mochi，Cranelift 的教训是**架构**：将后端分为每个目标的降低 DSL 和与目标无关的优化器。 我们可以在没有 ISLE 的情况下用纯 Go 来做到这一点：

 - 在 Go 中定义 Mochi 降低规则类型。 
- 将每操作规则编写为 Go 文字或数据文件。 
- 一个小型 Go 模式匹配器选择规则。 

这是大约 5 周的工作，为我们提供了 Cranelift 的模块化，而无需 Rust 依赖。 

## §6 Mochi 适配说明

 -`compiler3/ir/`与 Cranelift 的 CLIF 类似。 
- 一个新的`compiler3/lower/`包将托管每操作降低 DSL。 
- 一个新的`compiler3/emit/`每个目标后端使用降低的输出。 
-`runtime/vm3/`提供减少代码调用的调用约定和 arena 挂钩。 
- PCC的想法可以贯彻下去`compiler3/opt/`如果我们想要沙盒式的保证。 

## §7 MEP-42 的开放问题

 - 我们想要编写自己的类似 ISLE 的 DSL 还是使用临时的 Go switch 语句？ 
- PCC 是 Mochi 作为沙盒用例的第二阶段添加吗？ 
- Mochi 应该从第一天起就采用 Cranelift“拆分 CLIF/MachInst”架构，还是演变为这样的架构？ 
- 对于验证：我们是否想要跟随 VeriISLE 的领导，并从一开始就将我们的 DSL 设计得对验证者友好？ 
- 多目标形状：Mochi 是否应该将 Cranelift-IR 后端作为多个发射器之一与 QBE 和 direct-asm 一起发射？ 

## §8 参考文献

 - Chris Fallin 的博客：https://cfallin.org/。 
-“Cranelift 的 ISLE：术语重写变得实用”：https://cfallin.org/blog/2023/01-20/cranelift-isle/。 
- “Cranelift 的新后端，第 1 部分：指令选择”：https://cfallin.org/blog/2020/09/18/cranelift-isel-1/。 
- ISLE 语言参考：https://github.com/bytecodealliance/wasmtime/blob/main/cranelift/isle/docs/language-reference.md。 
- 字节码联盟回顾：https://bytecodealliance.org/articles/wasmtime-and-cranelift-in-2023。 
- VeriISLE CMU 技术报告：http://reports-archive.adm.cs.cmu.edu/anon/2023/CMU-CS-23-126.pdf。 
- Wasmtime Cranelift 箱：https://crates.io/crates/cranelift。
