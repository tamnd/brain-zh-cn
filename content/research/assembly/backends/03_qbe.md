---
title: "QBE 作为 Mochi 的代码生成后端"
description: "Quentin Carbonneaux 特意设计的小型 SSA 后端，“10% 的代码中包含 70% 的 LLVM。”"
tags: ["native-codegen", "backends"]
weight: 30
date: 2026-05-18T18:04:37+07:00
---

## §1 出处
 - 项目主页：https://c9x.me/compile/
 -来源：https://c9x.me/git/qbe.git（镜像：https://github.com/8l/qbe）
 - 发布页面：https://c9x.me/compile/release/（当前稳定版：qbe-1.2.tar.xz）
 - QBE 1.0 的龙虾线程：https://lobste.rs/s/yqakzf/qbe_1_0
 - 邮件列表：~mpu/qbe@lists.sr.ht（通过sourcehut订阅）
 - 带有额外补丁的个人分支：https://git.sr.ht/~mcf/qbe
 - NLnet ARM32 资助（2025 年 10 月开始）：https://nlnet.nl/project/QBE-32-bit-ARM-support/
 - 作者：Quentin Carbonneaux（耶鲁大学助理教授，之前在耶鲁大学从事成本有限项目分析的博士工作）。 

## §1.5 自我描述（来自项目主页）
 > “QBE 的目标是用 10% 的代码提供工业优化编译器 70% 的性能。”

 C 代码库保持“业余爱好规模且易于破解”（https://c9x.me/compile/）。 

## §2 机制
 QBE 使用称为 QBE IL 的小文本 IR。 IL是SSA，有块标签，基本类型（`w`,`l`,`s`,`d`，加上聚合），以及一组涵盖算术、内存、比较和分支以及完全符合 C ABI 调用的指令。 编译器读取`.ssa`文本，运行一些遍（SSA 构造、稀疏条件常量传播、复制消除、简单 GVN、死代码消除、通过 Briggs/Cooper 风格文献中的图形着色分配器进行寄存器分配、窥视孔），然后将特定于目标的 GAS 风格程序集发送到标准输出。 用户调用`as`和`ld`（或者`cc`）来完成。 

没有 JIT API。 QBE 严格来说是一个文本前端到汇编的管道。 总源代码是官方 tarball 中的约 12k 行 C 代码。 

## §3 目标覆盖范围（2026 年 5 月）
 - Linux、macOS、OpenBSD、FreeBSD 上的 amd64：稳定。 
- Linux、macOS 上的arm64：稳定。 
- Linux 上的 riscv64 (RV64GC)：稳定，2022-2023 年添加。 
- ARM32：在 NLnet 资助下积极开发（2025 年 10 月开始，https://nlnet.nl/project/QBE-32-bit-ARM-support/），由需要 ARMv7 硬件的 Hare 生态系统驱动。 
- 没有 Wasm，没有 Windows，没有 PowerPC，没有 MIPS。 没有s390x。 

对象格式：QBE 发出文本汇编。 系统`as`在 Linux/BSD 上生成 ELF，在 macOS 上生成 Mach-O。 PE/COFF 本身不支持。 

DWARF：发出的基本行表为`.loc`GAS 处理的指令； 没有完整的 DI 树。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Hare** (https://harelang.org)：主要生产用户。 Drew DeVault 的系统语言使用 QBE 作为其唯一后端，并推动了 QBE 最近的大部分功能工作，包括即将推出的 ARM32 端口。 
- **cproc** (https://sr.ht/~mcf/cproc)：面向 QBE 的 C11 编译器； 作为一个小型、可破解的 C 前端很有用。 
- **Lacc** (https://github.com/larmel/lacc)：另一个带有 QBE 后端选项的 C 编译器。 
- **bf-q**、**scc**：各种小实验。 

维护者基本上是 Quentin Carbonneaux 加上一小群通过 sourcehut 提供补丁的贡献者。 发布并不频繁，但暴徒分支相当活跃。 

性能：根据 Carbonneaux 自己的说法（由 Hare 基准测试验证），生成的代码运行速度约为 LLVM 的 70%`-O2`整数代码的速度； QBE 通常会在紧密的 FP 循环和受益于向量化的代码上失败（QBE 没有自动向量化器）。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：qbe 二进制文件被删除了约 500 KB。 不需要运行时库。 
- **构建复杂性**：微不足道。`make && make install`。 除了 C99 编译器之外没有任何依赖项。 对于 Mochi，最简单的集成是：shell out`qbe`带有文字的`.ssa`输入、捕获组件、管道通过`as`和`ld`。 这与 Hare 本身使用的模型相同。 
- **许可证**：麻省理工学院。 
- **交叉编译**：内置via`qbe -t amd64_sysv|amd64_apple|arm64|arm64_apple|rv64`。 一个 QBE 二进制文件可以处理所有目标。 
- **调试**：最少。 足以进行堆栈跟踪； 如果没有额外的 DWARF 发射，不足以进行源代码级调试。 
- **运行时启动**：无。 QBE 仅在构建时调用。 

## §6 Mochi 适配说明
 QBE IL 是编译器 3 现有 IR 的近乎完美的目标（`/Users/apple/github/mochilang/mochi/compiler3/ir`）。 映射：
 - Mochi 类型的单元格（8 字节句柄，请参阅`/Users/apple/github/mochilang/mochi/runtime/vm3/cell.go`) 成为 QBE`l`（64 位）值。 
- 三库寄存器文件`runtime/vm3/vm.go`成为 SSA 临时人员。 
- 每个 vm3 操作`runtime/vm3/op.go`变成一个小的 QBE 片段，通常是 2-5 个 QBE 指令。 
- 一个新的`compiler3/emit/qbe`包将是 ~1000-2000 行 Go，发出文本并调用`qbe`+`as`+`ld`作为构建步骤。 

这是最干净的“第一阶段原生原生发射器”候选者：它在构建时保留了 Mochi 的纯 Go 精神（QBE 是一个子进程），它涵盖了 x86_64、arm64、riscv64（匹配 MEP-42 的三个优先目标），总集成成本是一个周末的工作量。 

## §7 MEP-42 的开放问题
 - **没有 Wasm 目标**：如果 MEP-42 希望 Wasm 作为 x86_64/arm64/riscv64 的一流对等体，仅 QBE 是不够的。 配对`wasmtime compile`（看`12_wasmtime_aot.md`）。 
- **没有 Windows 原生**：Mochi-on-Windows-x86_64 需要不同的后端，或 WSL/MinGW 解决方法。 
- **70% 性能上限**：如果 MEP-42 第 2 阶段的目标是与优化的 C/Go 输出保持一致，则 QBE 上限； 第 2 阶段 LLVM/MLIR 路径变得必要。 
- **巴士因素**：QBE 本质上是一个人。 Mochi 长期依赖它意味着接受这种风险或准备分叉。 
- **DWARF差距**：本机源代码级调试将需要额外的工作（可能会发出我们自己的`.debug_line`）。 
- **ARM32 工作能否如期落地？** NLnet 于 2025 年 10 月开始资助； 如果是的话，ARMv7 主机将解锁 Mochi-on-Raspberry-Pi-Zero。
