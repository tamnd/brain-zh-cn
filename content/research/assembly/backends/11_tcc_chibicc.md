---
title: "TCC、chibicc、Cuik 作为 Mochi 的参考点"
description: "\“有用的本机后端可以有多小？\"
tags: ["native-codegen", "backends"]
weight: 110
date: 2026-05-18T18:11:03+07:00
---

## §1 出处
 - **TCC**（Tiny C 编译器）：https://bellard.org/tcc/，mob 分支位于 https://repo.or.cz/tinycc.git，镜像 https://github.com/TinyCC/tinycc。 最初由法布里斯·贝拉德 (Fabrice Bellard) (~2001) 创作； 自 2012 年起由 grischka 在社区贡献下维护，直至 2025 年 11 月。最后一次正式发布：0.9.27（2017 年 12 月）； 暴徒分支是活动线。 
- **chibicc**：https://github.com/rui314/chibicc，作者：Rui Ueyama（也是 LLVM lld 和 8cc 的作者）。 正在编写的一本书的教育参考编译器。 
- **8cc**：https://github.com/rui314/8cc，Ueyama 的旧 C 编译器，已存档。 
- **Cuik**：https://github.com/RealNeGate/Cuik，作者：Yasser Arguelles Snape（“NeGate”）。 乳齿象：https://mastodon.social/@negate。 到 2025 年积极发展； 尚未正式发布。 
- **TB**（Cuik 的后端）：https://yasserarg.com/tb（在编译器资源管理器请求中引用 https://github.com/compiler-explorer/compiler-explorer/issues/7995）。 

## §2 机制
 **TCC**：单遍 C99 编译器。 一步步完成源代码的词法分析、解析和发出机器代码。 没有值得一提的IR。 发出的代码大约是您从中获得的代码`gcc -O0`：正确，天真，没有寄存器分配超出一个小窗口。 编译速度是著名的数字：比 GCC 快大约 10 倍`-O0`在等效输入上。 TCC还实施`-run`，JIT 在进程中获取并运行它。 

**chibicc**：教学单通道 C11 编译器。 约 10k 行 C。没有优化。 发出程序集（仅限 x86_64 SysV）。 作者的既定目标是提高随附书籍的可读性； chibicc 很高兴地编译自己、Git、SQLite、libpng 和几十万行真正的 C 代码，但有一个问题是“chibicc 发出糟糕的代码，可能比 GCC 的输出慢两倍或更多。”

 **Cuik**：旨在取代 GCC/MSVC/LLVM 的现代 C11 编译器。 模块化的：`libCuik`是前端，`TB`（波浪号后端）是后端。 TB有自己的IR、指令选择、寄存器分配器； 专为快速编译而设计，如 Cranelift。 根据自述文件，Cuik“还处于早期阶段”，但到 2025 年，开发将保持稳定。 

## §3 目标覆盖范围（2026 年 5 月）
 - **TCC**（mob 分支）：x86_64、i386、ARM（32 位）、ARM64 (AArch64)、RISC-V (RV64)、Win64。 部分支持 ELF、PE、Mach-O。 
- **chibicc**：仅限 x86_64 Linux。 没有其他目标，没有计划。 
- **Cuik / TB**：主要是 x86_64； AArch64 正在进行中； Windows COFF支持良好（笔者重点）。 

对象格式：TCC 发出 ELF 和 PE/COFF； chibicc 仅发出汇编； Cuik 发出 ELF 和 COFF。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **TCC**：可重复构建项目中与生产相邻的使用（特别是可引导构建计划，其中 TCC 是来自十六进制编码种子的最小可访问 C 编译器之一）。 发行版提供了它（Debian、Fedora、Arch）。 承诺至 2025 年 10 月； 邮件列表有效期至 2025 年 11 月。 
- **chibicc**：未生产。 用作规范的“构建 C 编译器”参考。 2026 年有一个有趣的传言称，Anthropic 的“Claude's C 编译器”项目显示了 chibicc 风格的 bug (https://github.com/anthropics/claudes-c-compiler/issues/232)，这表明 chibicc 的代码可能对训练数据产生了影响。 
- **Cuik**：爱好者活跃项目。 社区兴趣不断增长； 不是生产。 

许可证：TCC是LGPL； chibicc 是 MIT（根据 repo）； 奎克是麻省理工学院的。 

## §5 Mochi 的工程成本
 这些是**参考点**，不是现实的 Mochi 后端。 要点：

 - **TCC** 证明可以用大约 80k 行 C 语言实现覆盖 x86_64+arm+arm64+riscv64 的单个二进制文件。 如果说 Mochi 从头开始​​编写自己的原生后端（拒绝 LLVM/QBE/Cranelift），那么 TCC 的源码就是“天真但有用”的天花板。 
- **chibicc** 演示了您可以拥有一个大约 10k 行、单文件、单通道、仅限 x86_64 的真正 C 编译器。 对于仅针对 macOS arm64 或 Linux x86_64 的 Mochi“周末原型”发射器，这是最接近的现有模板。 
- **Cuik/TB** 演示了一种用 C 语言编写的 LLVM 管道的现代替代方案，由一个人编写，具有与 Cranelift 类似的架构选择。 一旦 TB 稳定下来，它本身可能会成为未来的目标后端。 

对于实际集成：
 - **TCC 作为 JIT**：TCC 的`libtcc`让我们在运行时编译 C 字符串并调用它们。 这与`c_as_backend`策略：Mochi 发出 C，libtcc JIT 进行快速迭代，GCC/Clang 编译它以进行发布。 麻糬已经有了`runtime/tcc/Makefile`。 
- **chibicc 和 Cuik**：对于 Mochi 来说还太不成熟，无法依赖； 仅用作设计参考。 

## §6 Mochi 适配说明
 现有的`runtime/tcc/Makefile`（`/Users/apple/github/mochilang/mochi/runtime/tcc/Makefile`）表明 Mochi 已经将 TCC 视为快速开发层编译器。 具体来说：
 1. 麻糬释放碳（每`10_c_as_backend.md`）。 
2. 对于`mochi run`和测试：调用`libtcc`通过 cgo 到 JIT，在大约 10 毫秒内发出 C。 
3.为了`mochi build`: 调用`cc`(GCC/Clang/zig cc) 用于高质量优化。 

这种两层模式（TCC 用于快速反馈，GCC/Clang 用于发布）与 Cython、Nim 和 Julia（实质上）使用的模式相同。 

如果我们想要一个自己编写的非 C、非 LLVM 低级后端，chibicc 和 Cuik 是有用的参考读物，但不是采用的候选者。 

## §7 MEP-42 的开放问题
 - **Mochi 是否应该发布供应的 TCC？** TCC 的小尺寸（约 500 KB 二进制文件，LGPL）使供应变得可行，但 LGPL 字节码重新分发限制需要法律审查。 
- **TCC 上的总线因素**：grischka 是 Bellard 后的主要维护者。 健康的邮件列表，但社区很小。 
- **滚动我们自己的朴素发射器是否明智？** 仅当每个外部后端（LLVM、Cranelift、QBE、MIR）都被拒绝时。 仅 x86_64 的成本就需要数月，而完整的多架构奇偶校验的成本则需要数年。 chibicc 和 TCC 源计数表明了实际的下限。 
- **Cuik 观察**：如果 Cuik/TB 到 2027 年稳定并获得 AArch64 + RISC-V 后端，它将成为非 Rust 主机真正的“C 中的 Cranelift”选项。 
- **无 Wasm**：这些都不发出 Wasm。 不同的问题。
