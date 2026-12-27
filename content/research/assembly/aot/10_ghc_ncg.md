---
title: "GHC NCG 和 LLVM 后端选择"
description: "Glasgow Haskell 编译器的本机代码生成器：手写、x86_64 / aarch64 / risc-v，以及 LLVM 替代方案。"
tags: ["native-codegen", "aot"]
weight: 100
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - 项目主页：https://www.haskell.org/ghc/
 - 来源：https://gitlab.haskell.org/ghc/ghc
 - 后端文档：https://downloads.haskell.org/ghc/9.12.2/docs/users_guide/codegens.html
 - 9.12.1 发布博客：https://www.haskell.org/ghc/blog/20241216-ghc-9.12.1-released.html
 - 9.12.2 发布博客：https://www.haskell.org/ghc/blog/20250314-ghc-9.12.2-released.html
 - 9.12.3-rc2 公告（2025 年 11 月）：https://www.haskell.org/ghc/blog/20251111-ghc-9.12.3-rc2-released.html
 - Well-Typed 活动报告（最一致的 NCG 状态来源）：https://www.well-typed.com/blog/
 - Tweag 的“让 GHC 更快地发出代码”：https://www.tweag.io/blog/2022-12-22-making-ghc-faster-at-emitting-code/
 - 基础论文：Marlow 等人，“Faster Laziness using Dynamic Pointer Tagging”（ICFP 2007）； Cmm/STG 分裂可追溯到 Spineless Tagless G 机（Peyton Jones 1992）。 

## §2 架构

 GHC 的管道是所有编译器中设计最精心的管道之一：

 1. 解析和重命名产生HsSyn（Haskell语法树）。 
2. 类型检查和脱糖生成 Core（小型类型 lambda 演算，本质上是 System FC）。 
3. 许多核心到核心的优化过程：内联、专业化、严格性分析、需求分析、简化。 
4. 核心降低为STG（Spineless Tagless G-machine），thunks语言IR。 
5. STG降低至Cmm（C-minus-minus），类似C的便携式装配IR。 Cmm 明确表示堆栈、堆和寄存器，是所有后端的交汇点。 
6. 然后将 Cmm 交给后端：
 - **NCG（本机代码生成器），默认，`-fasm`.** 手写的 per-ISA 后端：x86、x86_64、aarch64、ppc、riscv64（9.12.1 中的实验）。 每个 NCG 大约由 5,000-15,000 行 Haskell 组成，可将 Cmm 直接转换为装配。 最快的编译； 最好的共享库支持。 
- **LLVM 后端，`-fllvm`.** 发出 LLVM IR，让 LLVM 优化和代码生成。 编译速度较慢（LLVM IR 很冗长，LLVM 优化成本高昂），但在数字/数组密集型代码上通常具有更好的性能。 
- **C 后端，`-fviaC`（未注册）。** 用于移植到 NCG 和 LLVM 都不起作用的平台。 
- **WebAssembly 后端，自 9.6.** Cmm → wasm 通过自定义后端。 
- **JavaScript 后端，自 9.6 起。** 实验性，ECMA-262。 

尽管有 LLVM 后端，GHC 仍保留了自己的 NCG，因为 (a) 编译时间：NCG 比通过 LLVM 快得多； (b) 与运行时集成：Cmm 对 STG 堆栈和堆布局有明确的了解，但在 LLVM IR 中很难表达； (c) 平台独立性：当 LLVM 在目标上回归时，NCG 可以弥补这一不足（反之亦然）。 

## §3 目标和平台（2026 年 5 月）

 第 1 层：linux/darwin/windows/freebsd 上的 x86_64 和 aarch64。 AArch64 NCG 在 9.2（2021 年 11 月）中添加，并已成熟至 9.12。 RISC-V NCG 自 9.12.1（2024 年 12 月）起处于实验阶段。 PowerPC NCG 得到维护，但不太活跃。 其他 ISA（LoongArch、System Z、ARM 32 位）仅是 LLVM 后端。 

通过 GHC 进行交叉编译`--target=`标志加上目标感知运行时。 WebAssembly 后端使交叉编译成为常规工作流程（例如 Cabal/Hackage Wasm 构建）。 

链接：默认情况下，GHC 生成位置相关的可执行文件，在配置时将 GHC RTS 作为共享库进行动态链接； 静态链接生成完全独立的二进制文件（对于真正的 Haskell 程序，通常为 5-20 MB）。 musl-static 通过 alpine 构建得到支持。 

## §4 运行时

 GHC RTS（运行时系统）非常重要：

 - 分代复制垃圾收集器（多代、并行标记、可选并行复制、自 8.10 起最老一代的非移动收集器）。 大约 20,000 行 C.
 - M:N 线程调度程序（轻量级“绿色”线程复用到操作系统线程上）。 轻量级线程的创建时间为亚微秒。 
- STM（软件事务内存）原语。 
- 分析、RTS 统计、事件日志基础设施。 
- 外部功能接口（FFI）通过`foreign import ccall`。 

linux-x86_64 上的 Hello-world`ghc -O2 -optl-s`：动态链接约1.2 MB； 大约 12 MB 静态链接，因为 RTS 很大。 静态二进制文件的大小与 Native Image 相当，并且比 Zig 或 Nim 大得多。 

## §5 状态（2026 年 5 月）

 GHC 9.12.3 RC2 于 2025 年 11 月发布，最终版本预计在 2025 年 12 月 22 日这一周发布。GHC 9.14 正在开发中，为 x86 NCG 带来 SSE/AVX SIMD 支持（SIMD 工作从 9.12 开始并仍在继续）、主要的 Windows 工具链更新和专业化改进。 RISC-V NCG正在打磨中。 

生产用户：GitHub（大部分 GitHub Enterprise 工具）、Cardano（IOG 加密货币堆栈）、Facebook（Sigma 反滥用系统，现已大部分退休，但仍在通知 GHC 资金）、Tweag 的客户，以及 Wire、渣打银行、Mercury 以及金融科技和 DSL 用户的长尾。 

性能：对于大多数 Haskell 程序来说，NCG 和 LLVM 的差距在几个百分点以内； LLVM 在紧密的数字循环上获胜（通常快 10-30%），NCG 在编译时间上获胜（快 5-10 倍）。 两者生成的代码都可与 OCaml 竞争，并且对于典型的 Haskell 习惯用法来说，其代码的性能是等效 Rust 的 1.5-3 倍。 

已知限制：GHC 的 NCG 不能自动矢量化（SIMD 工作刚刚落地）； aarch64 NCG 在 9.10 早期存在 ABI 错误，现已修复； LLVM 后端的编译时间损失使其对于增量开发来说不切实际。 

## §6 Mochi 适配说明

 GHC 的 NCG 是最有力的存在证明，证明小型内部原生后端值得与 LLVM 一起维护。 Mochi 应该考虑的模式：

 - Cmm 式便携式装配红外。 Mochi 的 IR 可以明确地对其堆栈和堆进行建模（Cmm 对 STG 堆栈进行建模的方式），使其成为内部 NCG 或 LLVM 的干净切换点。 这将后端选择与编译器的其余部分分离。 
- 双后端策略。 二十年来，GHC 已经证明，维护 NCG（快速编译，良好的代码生成）和 LLVM 后端（慢速编译，最佳代码生成）是可持续的。 麻糬也可以采取同样的姿势。 
- 大小适中的符合 ISA NCG。 aarch64 NCG 大约有 8,000 行 Haskell； Go 中的 Mochi aarch64 NCG 将是类似的工程范围，只需四分之一的工程师即可完成。 
- Cmm 作为其他工具可以使用的记录的 IR。 如果 MEP-42 将 Mochi 的 IR 作为稳定文本格式（NIF 样式或 Cmm 样式）发布，则 IR 将成为第三方后端的合同。 
- 如果运行时间赢得了它的位置，则允许它很大。 GHC 的 RTS 是 C 的 20 KLOC，没有人抱怨，因为它提供了 M:N 线程、STM 和严重的 GC。 麻糬可以生长`runtime/vm3`同样，如果功能证明它是合理的。 

受影响的 Mochi 文件：`compiler3/ir/cmm.go`（便携式红外层），`compiler3/backend_ncg_amd64/`,`compiler3/backend_ncg_aarch64/`,`compiler3/backend_llvm/`。 这种拆分使每个后端成为一个小型的、集中的模块。 

## §7 MEP-42 的开放问题

 1. 我们是否发布一个稳定的类似 Cmm 的 IR 作为后端合约，或者将 IR 保密？ 
2. 单后端（仅限 LLVM）还是双后端（NCG + LLVM）？ 
3. Mochi 是否需要 M:N 绿色线程`runtime/vm3`à la GHC RTS，还是坚持使用操作系统线程？ 
4. 允许运行时有多大？ GHC 的 12 MB 静态 hello-world 对其用户来说是可以接受的； Mochi's 可以接受吗？ 
5. SIMD：NCG 可以做到（GHC 9.14 会），但这是一项重要的工作。 仅遵循 LLVM 后端？
