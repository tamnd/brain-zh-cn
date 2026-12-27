---
title: "野兔"
description: "基于 QBE 构建的微型系统语言，有意限制，仅限 BSD/Linux，手动内存。"
tags: ["native-codegen", "aot"]
weight: 60
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 项目主页：https://harelang.org/
 - 来源：https://git.sr.ht/~sircmpwn/hare
 - 规范：https://harelang.org/specation
 - 公告：https://harelang.org/blog/2022-04-25-announcing-hare/
 - 后端 (QBE)：https://c9x.me/compile/（Quentin Carbonneaux 的 QBE 编译器后端）。 
- 博客（2024-2025 年活跃）：https://harelang.org/blog/
 - 作者：Drew DeVault 和贡献者（Sebastian、Pasta、spxtr 等）。 BDFL 治理。 

## §2 架构

 Hare 管道是现代语言设计中最简单的管道之一：

 1. Lexer/parser 生成 AST。 
2. 类型检查器解析带有标记联合且无泛型的静态推断类型系统。 
3. 编译器将类型化 AST 降低为 QBE 中间语言（Quentin Carbonneaux 设计的小型 SSA IR，作为有意的“小型 LLVM”）。 
4. QBE 针对目标 ISA（x86_64、aarch64、riscv64 截至 2024-2025 年）优化并发出程序集。 
5. 系统汇编器和链接器产生最终的ELF。 

QBE 是整个后端故事。 没有 LLVM 后备方案，也没有本机代码生成替代方案。 这是一个故意的限制：整个 Hare 工具链（编译器加上 QBE 加上运行时）大约有 1.4 MB 的二进制文件，团队将这一足迹视为该语言“简单、稳定、健壮”的证据。 

该语言本身没有泛型（设计封闭），没有宏，没有运算符重载，没有隐式转换，也没有异步运行时。 错误处理是通过标记的联合进行的。 手动内存管理，无需GC； 标准库将分配器公开为值，类似于 Zig。 

## §3 目标和平台（2026 年 5 月）

 支持的 ISA × OS 矩阵（在 https://harelang.org/installation/ 进行跟踪）：

 - x86_64-linux、aarch64-linux、riscv64-linux
 - x86_64-freebsd、x86_64-openbsd、x86_64-netbsd 以及 BSD 上的 aarch64。 
- 没有 Windows，没有 macOS。 Drew DeVault 表示没有计划支持非自由平台； 分叉可以尝试它，但该语言故意依赖 POSIX 语义。 

交叉编译通过设置进行工作`HARE_ARCH`和`HARE_PLATFORM`并指向目标 QBE 加上汇编器/链接器。 没有捆绑的 libc，也没有 Zig 风格的 sysroot 机制； 您带来自己的工具链。 

链接：通常是静态的，针对 Hare 标准库（它本身是用 Hare 编写的，并且尽可能避免使用 libc）。 一些平台仍然链接少量 libc 用于 Hare 尚未重新实现的系统调用。 

## §4 运行时

 Hare 提供了一个最小的运行时，用 Hare 本身编写：

 - 没有垃圾收集器。 内存是手动管理的； stdlib 提供调用者显式传递的分配器类型（堆、分配器、固定）。 
- 一个小的“rt”模块处理进程启动、系统调用、堆栈跟踪。 
- 标准库中没有线程运行时（于 2026 年 5 月提出但未标准化）。 
- FFI 是直接的：`@symbol`和`let foo: ... = bar;`声明公开 C 符号。 没有编组。 

linux-x86_64 上的 Hello-world：静态链接约 25 KB。 据报道，Hare 工具链本身总共有 1.4 MB。 这使得 Hare 与 Zig 处于同一尺寸级别，处于非常低端的位置。 

## §5 状态（2026 年 5 月）

 Hare 仍然是 1.0 之前的版本。 该博客 (https://harelang.org/blog/) 显示了 2024 年和 2025 年稳定但小规模的活动：Drew DeVault 和少数贡献者每月大约发布一到两篇帖子。 该路线图重点关注 1.0 版本的 stdlib 差距（TLS、原始 IP 套接字）和稳定性。 

生产用户主要是维护者自己的项目：Drew DeVault 的 Ares 微内核研究、Himitsu（秘密存储）以及各种 SourceHut 内部实用程序。 没有商业用户基础。 

性能：对于大多数工作负载而言，与 clang -O2 相当，因为 QBE 生成不错（不是很好）的代码。 QBE 故意比 LLVM 进行不太积极的优化，以换取编译速度和简单性，因此繁重的数字代码可能比通过 clang/LLVM 的等效 C 慢 1.5-3 倍。 

已知限制：与 QBE 相关（将目标范围限制为 QBE 支持的任何内容）、没有 Windows/macOS、没有泛型、没有语言异步故事、生态系统较小。 

## §6 Mochi 适配说明

 野兔是最具攻击性的“约束自己以赢得简单”的案例研究。 有用的模式：

 - QBE 作为 LLVM 的真正替代后端。 QBE 是 LLVM 大小的一小部分（几千行 C 代码），IR 可读，并且涵盖 x86_64/aarch64/riscv64。 如果 Mochi 想要一个小的工具链足迹并且愿意放弃峰值优化，`compiler3/backend_qbe/`是一个可靠的选择，反映了 Hare 的选择。 
- 没有 GC，分配器作为值。 Mochi 已经有一个竞技场分配器`runtime/vm3`; Hare 表明，一种有用的系统语言可以将分配器作为普通值提供，并让用户组合它们。 这是“Mochi 嵌入”模式的可行子集。 
- 故意的语言约束作为设计规则。 Hare 拒绝让仿制药保持小规模。 Mochi 不会走那么远，但其原理（每个功能都会在编译时间、二进制大小和 bug 表面上产生成本）是 MEP-42 的正确选择。 
- POSIX 优先的可移植性。 Hare 的狭窄操作系统支持是维护人员的一项功能。 Mochi 可以发布一个明确的“第一层：linux/macOS/Windows”矩阵，并停止假装支持晦涩的平台。 

受影响的 Mochi 文件：`compiler3/backend_qbe/`（新），并且可能是`runtime/vm3/nogc/`“Mochi 嵌入”的子集。 

## §7 MEP-42 的开放问题

 1. QBE 是省力、占用空间小的 Mochi AOT 路径的正确后端吗？ 与 LLVM 的权衡是有意义的。 
2. Mochi 是否应该像 Hare 默认那样为嵌入式目标公开 no-GC 模式？ 
3. Mochi 应该削减多少才能保持编译器二进制文件较小？ Hare 的 1.4 MB 是一个硬性目标，如果不做出重大牺牲，Mochi 可能无法与之匹敌。 
4. Mochi关心Windows； 野兔则不然。 这排除了 Hare 作为完整 Mochi 故事的直接架构模板的可能性，但 QBE 后端对于 Unix 层仍然具有吸引力。
