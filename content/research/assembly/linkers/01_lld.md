---
title: "LLD：LLVM 链接器"
description: "一种二进制文件，四种对象格式，可与任何主机交叉链接。"
tags: ["native-codegen", "linkers"]
weight: 10
date: 2026-05-18T18:02:28+07:00
---

## §1 出处

 - 项目主页：https://lld.llvm.org/
 - 源树：https://github.com/llvm/llvm-project/tree/main/lld
 - 发行说明 (20.1.0)：https://releases.llvm.org/20.1.0/tools/lld/docs/ReleaseNotes.html
 - 许可证：Apache 2.0，带有 LLVM 例外（SPDX`Apache-2.0 WITH LLVM-exception`）。 
- 首席维护者（ELF 端口）：Fangrui Song (MaskRay)、Igor Kudrin、Peter Smith。 COFF 移植由 Martin Storsjo 和 Reid Kleckner 领导。 Apple、Sony、ARM、Google 和更广泛的 LLVM 社区都做出了贡献。 

LLD 作为 LLVM monorepo 的一部分发布，并继承了 LLVM 的发布节奏（大约每六个月一次）。 

## §2 机制/功能

 LLD 是通用名称背后的一系列链接器。 每种格式都有自己的驱动程序二进制文件：

 -`ld.lld`适用于 ELF（Linux、BSD、illumos、裸机）。 
-`ld64.lld`适用于 Mach-O（macOS、iOS、watchOS、visionOS）。 
-`lld-link`适用于 PE/COFF（Windows、MinGW）。 
-`wasm-ld`对于 WebAssembly。 

所有四个共享 LLVM 对象库（`llvm/Object`,`llvm/Support`,`llvm/BinaryFormat`）用于读取输入。 每个驱动器都是相关驱动器的薄前端`lld/<format>/Driver.cpp`解析命令行参数，然后是一个编写器（`lld/<format>/Writer.cpp`）发出最终图像。 

LLD 执行传统的链接阶段（符号解析、节合并、未引用节的垃圾收集）`--gc-sections`、重定位、布局、输出写入），但具有高度并行化的核心。 在 LLVM 20 及更高版本中，标记实时 (GC) 变成了级别同步的并行 BFS，并且其他几个阶段被重写为`parallelFor`（参见https://maskray.me/blog/2026-04-12-recent-lld-elf-performance-improvements）。 

LLD 还通过 LLVM 原生支持 LTO`ThinLTO`和`FullLTO`插件，因此一次调用就可以完成位码到图像的转换，而无需外部插件。 

## §3 平台覆盖范围（2026 年 5 月）

 ELF：AArch64、AMDGPU、ARM（v6-M 到 v9）、Hexagon、LoongArch、MIPS 32/64（大/小）、PowerPC、PowerPC64、RISC-V (32/64)、SPARC V9、x86、x86-64。 ELF 端口功能最齐全，是 Chromium、Rust、FreeBSD 和 Android 使用的。 

Mach-O：arm64、arm64e、x86-64、x86-64h。 新的 ld64.lld 是许多发行版软件包中 Clang/macOS 的默认链接器。 Apple 的官方工具链仍然提供自己的 ld（请参阅`03_apple_ld_prime.md`），但 LLD 是唯一可行的跨主机选项（从 Linux 构建代理链接 macOS 二进制文件）。 

COFF：x86、x86-64、ARM、ARM64、ARM64EC。 LLVM 20 已完成`/machine:arm64ec`支持，Windows-on-ARM 仿真胶使用的格式。`lld-link`是默认链接器`clang-cl`并被 Rust 在 Windows 上广泛使用。 

Wasm：wasm32、wasm64（实验）。 由 Emscripten 和 clang 使用`--target=wasm32-wasi`。 

## §4 当前状态（2026 年 5 月）

 LLVM 20.1.0 于 2025 年 3 月发布（请参阅 https://releases.llvm.org/20.1.0/tools/lld/docs/ReleaseNotes.html）。 22.x 分支已被删除，22.1 后的补丁已并行化更多阶段。 根据 MaskRay 最近的基准测试 (https://maskray.me/blog/2026-04-12-recent-lld-elf-performance-improvements)，Release+Asserts clang 链接`--gc-sections`现在速度是 lld 22.1 的 1.37 倍，并且使用 Chromium 调试构建`--gdb-index`速度提高了 1.07 倍。 Mold 和 Wild 在纯吞吐量方面保持领先。 

生产用户包括：Chrome/Chromium、Rust（除 macOS 之外的大多数平台上的默认设置）、Zig（通过其`zig cc`驱动程序）、FreeBSD（自 13.x 起默认）、OpenBSD、NetBSD、Sony PS4/PS5 SDK、Sony 开源控制台工具链、官方 Android NDK 以及大多数基于 LLVM 的供应商工具链（AMD ROCm、NVIDIA HPC SDK、Intel oneAPI）。 

积极的维护很强大：每个版本有数百次提交，跨供应商公司有多个全职贡献者。 

## §5 Mochi 的工程成本

 LLD 是唯一一个通过一个代码库满足每个第一阶段可移植性目标的链接器。 权衡：

 - 二进制大小：静态链接的 LLD 约为 30 到 50 MB，具体取决于启用的格式驱动程序。 Mochi 可以通过仅配置我们发出的格式来交付精简版本。 
- 构建成本：需要 CMake 加上 C++ 工具链才能从源代码构建。 如果 Mochi 分发链接器，我们要么捆绑预构建的二进制文件（每个平台的 tarball），要么从系统包中提取。 
- 许可证：Apache 2 加 LLVM 例外是宽松的，并且与 Mochi 的 BSD 风格许可证兼容。 没有版权。 
- 交叉编译：LLD 是完全跨平台的。 从 Linux 构建主机，我们可以发出 macOS arm64 Mach-O、Windows x86-64 PE 和 Linux ELF，而无需离开进程。 没有其他工具可以为我们提供这一点。 
- 无需cgo。 LLD 有一个稳定的命令行界面，因此 Mochi 可以通过以下方式将其作为子进程调用`os/exec`。 还有`lld::elf::link()`如果我们想嵌入它，可以将其作为 C++ 入口点。 
- 并发性：LLD 是内部并行的，因此我们不应该在 Mochi 编译器级别上进行并行化`GOMAXPROCS`并行链接的价值（它只会破坏线程）。 

## §6 Mochi 适配说明

 麻糬`compiler3`通过发射类型IR`compiler3/ir`并降低通过`compiler3/emit`。 对于本机二进制文件，我们扩展了`emit`带有目标文件编写器的包（每个`linkers/05_skipping_linkers.md`我们可以自己编写），或者更务实地交给LLD。 

具体集成示意图：

 1.添加`compiler3/emit/obj`产生可重定位的`.o`文件（ELF / Mach-O / COFF）。 
2. 添加`tools/lld`（类似于现有的`tools/cosmo`) 包裹着`os/exec.Command("ld.lld", ...)`具有平台感知的默认标志。 
3. Mochi 驱动程序`cmd/mochi build`向 LLD 发起攻击`--gc-sections`,`--icf=safe`， 和`-O2`。 
4.对于Mach-O：更喜欢系统`ld`在 macOS 上（根据 Mochi 内存注释`feedback_spec_in_sync.md`，我们保持平台约定）但回退到`ld64.lld`用于交叉构建。 
5. 我们不将 LLD 作为库嵌入（对于 Go 托管的编译器来说，C++/cgo 成本太高）。 我们调用二进制文件。 

这`runtime/cosmo/Makefile`显示了使用外部工具链的先例。 

## §7 MEP-42 的开放问题

 - 我们是否在 Mochi 发行版中提供 LLD，或者假设用户安装了工具链？ 捆绑会增加 30 到 50 MB； 假设工具链打破了“单一下​​载”承诺。 
- 对于 macOS，我们更喜欢这个系统吗？`ld`（与 Xcode 签名、dSYM 更好地集成）或`ld64.lld`（更好的跨主机故事）？ 
- 我们需要 LTO 吗？ 如果是，我们将 LLD 加上匹配的`llc`对于 ThinLTO。 这使得捆绑包的大小增加了一倍。 
- 第一阶段默认：可能`ld.lld`在 Linux 系统上`ld`在 macOS 上，`lld-link`在 Windows 上。 在第二阶段重新审视。 

资料来源：
 - [LLD：LLVM 链接器](https://lld.llvm.org/)
 - [lld 20.1.0 发行说明](https://releases.llvm.org/20.1.0/tools/lld/docs/ReleaseNotes.html)
 - [最近的 lld/ELF 性能改进 (MaskRay)](https://maskray.me/blog/2026-04-12-recent-lld-elf-performance-improvements)
 - [LLVM 20.X 发布里程碑](https://github.com/llvm/llvm-project/milestone/26)
 - [Fedora LLVM 20 更改](https://fedoraproject.org/wiki/Changes/LLVM-20)
