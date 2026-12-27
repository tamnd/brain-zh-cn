---
title: "Zig 自托管编译器"
description: "系统语言围绕自己的本机后端重建其编译器，并将 LLVM 降级为可选路径。"
tags: ["native-codegen", "aot"]
weight: 30
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - 项目主页：https://ziglang.org/
 - 来源：https://github.com/ziglang/zig
 - Devlog（主要状态来源）：https://ziglang.org/devlog/2025/
 - Loris Cro 自托管里程碑帖子：https://kristoff.it/blog/zig-self-hosted-now-what/
 - 自托管 x86_64 默认调试公告：https://ziggit.dev/t/self-hosted-x86-backend-is-now-default-in-debug-mode/10447
 - Mitchell Hashimoto 谈 0.15.1 中实际构建时间的胜利：https://mitchellh.com/writing/zig-builds-getting-faster
 - 主要作者：Andrew Kelley，拥有大量贡献者社区（Jakub Konka 负责链接器，Matthew Lugg 负责增量等）。 通过 Zig 软件基金会进行 BDFL 治理。 

## §2 架构

 Zig 编译器管道是：

 1. 分词器和解析器生成扁平的 AST。 
2. AstGen 将 AST 降低为 ZIR（Zig 中间表示），这是一种无类型的每文件表示，是缓存的单位。 
3. Sema（语义分析）根据需要执行编译时评估、类型推断和泛型函数的单态化。 输出是 AIR（分析中间表示），一种类型化的每函数 SSA 形式。 
4. AIR被交给后端。 后端是可插入的：LLVM、C（发出可移植的 C 源代码）以及 Zig 自己的 x86_64、aarch64、arm、riscv64、wasm 和 SPIR-V 的本机后端。 
5. Zig 编译器还嵌入了自己的链接器（ELF、COFF、Mach-O、Wasm），因此大多数目标不需要 LLD。 

2024-2026 年的主要转变：Zig 正在将其默认调试管道移出 LLVM。 自 0.15.x（2025 年 8 月）起，自托管 x86_64 后端是 Linux 和 macOS 上调试模式的默认设置。 AArch64 后端正在迅速迎头赶上； Windows COFF 链接器是剩余的间隙。 ReleaseFast和ReleaseSmall仍然交给LLVM，因为LLVM的优化器目前更好。 战略动机是亚秒级增量构建和架构独立于 LLVM 回归（例如，mattnite 的“为 Zig 构建自托管后端”中引用的 AVR 损坏）。 

## §3 目标和平台（2026 年 5 月）

 支持的三元组（https://ziglang.org/download/0.15.1/release-notes.html）：linux、macos、windows、freebsd、netbsd、openbsd、dragonfly、illumos、wasi、独立的 x86_64 / aarch64 / riscv64 / arm / wasm32 / powerpc64 / mips / s390x / loongarch64。 交叉编译是头条功能：`zig build -Dtarget=aarch64-linux-musl`可在任何主机上运行，​​无需安装工具链。 Zig 将每个受支持的 libc（musl、glibc、MinGW、mingw-w64、wasi-libc）作为源提供，按需构建它们，并缓存每个目标的目标文件。`zig cc`和`zig c++`将此机制公开为 Clang 兼容的嵌入式 C/C++ 交叉编译器（请参阅 https://andrewkelley.me/post/zig-cc-powerful-drop-in-replacement-gcc-clang.html），广泛用于非 Zig 项目（Hugo、Bun、Roc、Pixi）中，用于“构建一次，随处发布”工具。 

静态链接与动态链接：musl 目标默认为静态链接，glibc 目标默认为动态链接（glibc 无法安全地静态链接）。 Windows 构建默认为动态 CRT，但是`-Dlinkage=static`开关。 

## §4 运行时

 Zig 明确是无运行时的。 没有垃圾收集器，没有托管分配器（分配器是传入的显式值），没有隐式线程运行时。 “运行时”是用户链接的任何内容（libc、wasi、独立式或什么都没有）。 FFI 是 C 直接通过`@cImport`C 头文件； 没有 FFI 垫片，没有编组。 

linux-x86_64 上的 Hello-world 二进制文件`-O ReleaseSmall -fstrip --gc-sections`：大约 6 KB 静态链接到任何内容，14 KB 链接到 musl。 调试版本大约为 1 MB，因为它包含紧急字符串和堆栈跟踪元数据。 这与 Mochi 或任何 GC 语言完全不同。 

## §5 状态（2026 年 5 月）

 0.15.1（2025 年中）是最新的标记版本； 0.16 正在开发中。 生产用户包括 Bun（JavaScript 运行时）、Ghostty（终端仿真器）、TigerBeetle（金融数据库）、Roc（函数式语言）和 Uber 的 Buck2 生态系统（zig cc 作为他们的跨 C 工具链）。 

性能：启用 LLVM 后，生成的代码与 Clang 类似的工作负载相匹配； 如果没有 LLVM，自托管 x86_64 后端目前在运行时比 -O0 LLVM 慢大约 1.5–3 倍，但编译速度快 5–20 倍。 增量编译仅具有部分功能（0.15 开发日志中声称可实现个位数毫秒重建），但默认情况下尚未对所有工作流程启用。 

已知限制：仍然是 1.0 之前的版本； 无API稳定性承诺； async/await 在 0.11 中被删除并正在重新设计； Windows 上的 COFF 链接器落后于 Mach-O/ELF； AArch64 原生后端不完整。 

## §6 Mochi 适配说明

 Zig 的管道是 Mochi 可以借鉴的“多语言后端、多个目标、一个编译器二进制”设计的最简洁示例：

 - ZIR/AIR 分割镜像 Mochi 的源 → 类型化 IR 边界。`compiler3`已经有打印的 IR； 将其提升为稳定的磁盘格式（类似于 ZIR）将解锁增量编译和工具重用。 
- 捆绑 libc 源代码进行交叉编译是 Mochi 可以间接采用的一个强大想法：在 Mochi 发行版中提供一组精选的静态 C 运行时（musl、MinGW、wasi-libc），以便`mochi build --target aarch64-linux-musl`可在 macOS 开发盒中运行，无需额外安装。 
- 双后端策略：用于调试/增量的快速内部后端，用于发布的 LLVM。 Mochi 可以原型化 x86_64 后端`compiler3/native/`用于快速迭代并保留 LLVM（或 QBE）后端以进行版本优化。 
-`zig cc`如果 Mochi 想为 Go FFI 测试自己的工具链，则这是“Mochi 作为 C/Go 跨工具链前端”的模型。 

受影响的 Mochi 文件：`compiler3/`（将获得`native/`子树），`runtime/vm3`（需要一个独立的模式，其中分配器是显式的）和构建系统（一个新的`mochi build --target`矩阵）。 

## §7 MEP-42 的开放问题

 1. Mochi 应该发布自己的链接器（Zig 的选择）还是依赖系统链接器（Go 的选择）？ 前者极大地改善了交叉编译； 后者的维护成本要低得多。 
2. 双后端策略：我们是否有内部后端和 LLVM/Go-asm 后端的工程预算？ Zig 在这方面花费了很多人年。 
3. Mochi 是否想要无运行时模式（`-gc none`加上显式分配器），Zig 默认情况下是免运行时的吗？ 
4. 我们是否捆绑 libc 源代码或需要 sysroot？ Zig 的选择具有强大的营销能力，但分发大小却增加了数百 MB。 
5. 是`mochi cc`有用的产品表面？ 它将让 Mochi 借助 Zig 的交叉编译思想，同时需要大量的 C 前端工作。
