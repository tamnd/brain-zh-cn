---
title: "卡尼"
description: "AWS 的 Rust 位精确有界模型检查器，部署在 Firecracker 和标准库上的 CI 中。"
tags: ["memory-safety", "verification"]
weight: 40
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 项目：https://github.com/model-checking/kani ； 文档 https://model-checking.github.io/kani/getting-started.html
 - 由 AWS 所有，在 MIT/Apache-2.0 下开源。 基于 CBMC 后端 (CPROVER) 构建。 
- 生产使用案例研究：AWS 开源博客，**“使用 Kani 验证 AWS Firecracker 中的安全边界”**，2023 年，https://model-checking.github.io/kani-verifier-blog/2023/08/31/using-kani-to-validate-security-boundaries-in-aws-firecracker.html
 - Rust 标准库验证计划（AWS 赞助，由 Rust 基金会托管）：https://aws.amazon.com/blogs/opensource/verify-the-safety-of-the-rust-standard-library/
 - 通过 Goto-Transcoder 集成 ESBMC（Rust 基金会公告，2024-2025）：https://rustfoundation.org/media/expanding-the-rust-formal-verification-ecosystem-welcoming-esbmc/
 - 2025-2026 年的发布（Kani 0.61 到 0.66）在 https://github.com/model-checking/kani/releases 上跟踪

 ## §2 索赔或机制
 Kani 是一个**位精确的有界模型检查器**。 用户编写一个证明工具，类似于基于属性的测试工具，以断言或函数契约结尾。 Kani 将线束和 Rust 代码编码到 CBMC goto 程序中，将其转换为 SMT 公式，然后分派到求解器（默认为 MiniSat，通过可选的 bitwuzla/cvc5/z3）`solver`自 Kani 0.66 起的属性）。 

Kani 证明了三种性质：
 - **内存安全/未定义行为**：越界访问、释放后使用、双重释放、无效指针算术、对齐违规、类型双关 UB。 这是主要的增值`unsafe`锈。 
- **算术溢出和解包恐慌**：自动检查整数算术和`Option::unwrap`/`Result::unwrap`。 
- **用户断言和函数契约**：`kani::assert`,`requires`/`ensures`合约，以及（0.66 中的新功能）循环不变量`while-let`。 

因为它是有界的，所以 Kani 可以“证明”直到固定循环展开/结构界限的属性。 超出范围后，卡尼报告“未知”。 这在质量上比 Verus 或 Creusot 弱，但证明是全自动的 - 没有超出工具的注释。 

## §3 范围和限制
 **涵盖。** 安全和不安全的 Rust。 Kani 的许多高价值案例都是受信任的库（Rust 标准库、向量 SIMD 代码、Firecracker 的 VMM、s2n-quic）中的“不安全块”。 并发支持是有限的。 

**未涵盖。** 具有较大或无界边界的循环； 深度递归； 完全通用的并发性； 高性能代码路径，其中符号爆炸使求解变得不可行。 Kani 的保证是以界限为条件的——低于界限的属性被证明； 甚至没有人声称超过界限。 

信任基础是`rustc`、CBMC、SMT 求解器以及 Kani 自己的 MIR-to-goto 翻译。 Kani “不是”基础性的，并且不产生 Coq / HOL 工件。 

## §4 2026 年 5 月状态
 **在 AWS 内部进行生产部署。** Firecracker（支持 AWS Lambda、Fargate 和部分 AWS Analytics 的 Rust microVM 监控器）运行 **跨 CI 中 3 个验证套件的 27 个 Kani 工具**，每次代码更改时，每次 CI 运行大约需要 15 分钟即可完成。 s2n-quic QUIC 实现也在 CI 中运行 Kani。 Rust 标准库验证竞赛（由 AWS 赞助，由 Rust 基金会运营）已经为 std 生成了一系列经过验证的安全带`core`模块，并且从 2024-2025 年起，ESBMC 有界模型检查器已通过 Goto-Transcoder 添加为替代后端。 

Kani 有每月的发布节奏并跟踪 Rust 夜间工具链。 从 0.66（工具链 2025-11-21）开始，它提供`BoundedArbitrary`，循环不变量`while-let`，自动应用标准启发式的自动控制改进，并运行 CBMC 6.5.0。 

## §5 成本
 **工程师成本主要取决于编写工具，而不是求解器时间。** Firecracker 工程师报告说，27 个工具花费了数周的时间，主要是为了建立 VMM 状态的正确抽象。 求解器时间是有限的（完整的 Firecracker 套件为 15 分钟）。 与 Verus 或 Creusot 相比，Kani 不需要规范语言 - 只需断言 - 因此入门成本要低得多。 与模糊器相比，Kani 给出了其界限的真实证明，而不是概率覆盖信号。 

根据 AWS 发布的愿景，Kani 位于一个范围的“中间”：比 Creusot / Prusti 便宜，比 MIRAI 更具表现力，比模糊测试和消毒剂更严格。 

## §6 Mochi 改编说明
 Kani 是 Mochi 的“威胁模型”最直接相关的验证工具，尽管 Mochi 是 Go 托管的并且 Kani 的目标是 Rust。 为什么：

 - Kani 的“每次 CI 运行时自动进行 UB/内存安全检查”模式正是 MEP-41 应该追求的 vm3 运行时纪律，即使是使用 Go 的内置竞争检测器实现 +`go test -race -fuzz`，Mochi 自己的模糊器，以及`unsafe`-去回顾而不是CBMC。 关键是*节奏*（每次提交）和*姿势*（寻找 UB，而不仅仅是功能正确性）是可以转移的。 
- 如果 Mochi 将关键运行时片段（标记-清除、JIT）迁移到 Rust，Kani 就是正确的 CI 工具。 MEP-41 应该将此作为可恢复的选项，而不是当前的承诺。 
- Kani 最近的 CHERI/时间安全集成工作（CPP 2025 CHERI 内存模型）是一个领先指标，表明有界模型检查正在收敛于 Mochi 用于 Cells 的相同每分配生成标签不变性。 MEP-41 应注意融合：4 位标签/12 位生成单元表示在概念上是一种精简的 CHERI 功能。 
- AWS 的愿景（熟悉的测试 → MIRI/sanitizers → fuzzing/PBT → Kani/MIRAI → Creusot/Prusti）是 Mochi 成熟度阶梯的有用模板。 MEP-41 目前可以将 Mochi 置于“MIRI/消毒剂 + 模糊测试”级别，并将与 Kani 等效的 CI 作为未来 MEP 的目标。 

## §7 MEP-41 的开放问题
 1. Mochi 是否应该承诺在 Go 中等效的“运行时 Kani 式 CI”，即在每个 PR 上运行的少量 Cell 创建/释放/访问序列上的“有界”详尽模糊测试？ 
2. 如果*曾经*考虑过 Rust 托管的 vm3 重新实现（参见 CompCertO/Owlang），Kani 应该是验证基线； MEP-41 可以预先承诺这一点，而无需承诺端口本身。 
3. Firecracker 模型——27 个小工具，每个工具检查一个不变量——比“验证整个虚拟机”更容易处理。 MEP-41 应该枚举 Mochi *可以*在被要求时证明的候选不变量（单元格标签格式良好、生成单调性、跨标记清除的双重释放、JIT 权限翻转是原子的）。 
4. Mochi 是否应该加入 AWS Rust 标准库验证生态系统信号 - 即在文档中采用 Kani 的工具词汇？ 成本低廉，使得 Mochi 对于 AWS / Rust 基金会社区来说很容易理解。
