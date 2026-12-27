---
title: "GNU ld (bfd) 和 gold"
description: "历史上的 Linux 主力和它垂死的兄弟。"
tags: ["native-codegen", "linkers"]
weight: 40
date: 2026-05-18T18:04:37+07:00
---

## §1 出处

 - GNU binutils 主页：https://www.gnu.org/software/binutils/
 - 来源和变更日志：https://sourceware.org/git/binutils-gdb.git
 - Binutils 2.44 发布公告（2025 年 2 月）：https://lists.gnu.org/archive/html/info-gnu/2025-02/msg00001.html
 - 黄金维基百科条目：https://en.wikipedia.org/wiki/Gold_(linker)
 - 许可证：GPLv3（某些库具有二进制 GPLv2 兼容链接豁免）。 
- 维护者：Nick Clifton（红帽）领导 binutils。 gold 最初是 Ian Lance Taylor 在 Google 的项目。 

## §2 机制/功能

 GNU binutils 系列中有两个不同的链接器：`ld.bfd`是经典的 GNU 链接器。 它基于 libbfd（GNU“二进制文件描述符”库）构建，该库提供了对数十种对象格式（a.out、ECOFF、ELF 风格、PE/COFF、Mach-O reader、XCOFF，甚至一些小众嵌入式格式）的统一抽象。 bfd 的多功能性既是它的优点，也是它的缺点：间接成本周期，而且单线程设计与现代并行链接器相比还没有过时。`ld.gold`是 Google 在 2008 年编写的一个纯 ELF 链接器，旨在加快大型 C++ 链接时间。 它在 lld 之前是多线程的，并且当时比 ld.bfd 快得多。 此后，它在速度上落后于 LLD，并且远远落后于模具。 

两个链接器在概念上都执行相同的操作：读取目标文件和档案、解析符号、应用重定位、布置段、写入输出。 ld.bfd 独特地支持完整 GNU 风格的链接器脚本； 许多嵌入式和内核项目都依赖于这些脚本。 

## §3 平台覆盖范围（2026 年 5 月）`ld.bfd`涵盖了很长的体系结构：您能说出的每个 ELF 架构（x86、x86-64、AArch64、ARM、MIPS 变体、PowerPC、RISC-V、SPARC、m68k、s390、IA-64、Alpha、PA-RISC、SH、Xtensa、AVR、Blackfin、Microblaze、NDS32、ARC、OpenRISC、VAX），以及 MinGW 的 PE/COFF，以及 几种利基格式。 这是“我只是想提出一个新的架构”的链接器。`ld.gold`只支持 ELF 并支持较窄的架构集（主要是 x86、x86-64、AArch64、ARM、PowerPC）。 

操作系统：Linux是主要的。 binutils 树还针对 BSD、illumos、AIX、HP-UX 和 Windows（用于 PE/COFF 发射的 MinGW）。 

## §4 当前状态（2026 年 5 月）

 binutils 2.44（2025 年 2 月 2 日）是分水岭。 它正式弃用了黄金，并将黄金来源转移到一个单独的`binutils-with-gold-2.44.tar`压缩包。 根据 Nick Clifton 的公告 (https://lists.gnu.org/archive/html/info-gnu/2025-02/msg00001.html)：

 > “binutils-2.44.tar tarball 不包含 gold 链接器的源代码，因为 gold 链接器现已弃用，并且最终将被删除，除非志愿者挺身而出并提出继续开发和维护。”

 拆分 tarball 策略（偶数版本包括`binutils-with-gold`，奇数则不然）是一个缓慢的退休之路。 截至 2026 年 5 月，尚未出现新的维护者，预计将在接下来的两个发布周期内移除 gold。 

下游影响（编目于 Fedora 的弃用页面 https://fedoraproject.org/wiki/Changes/DeprecateGoldLinker 和 Phoronix 覆盖范围 https://www.phoronix.com/news/GNU-Gold-Linker-Deprecated）：

 - Fedora 已开始弃用`binutils-gold`。 
- Debian 仍然发布它（截至 2025 年 11 月），但是`buildd`不再喜欢它。 
- Swift 的引导脚本已更新为默认远离黄金 (https://github.com/swiftlang/swift/issues/79163)。 
- 如果没有 gold 的插件接口，Clang LTO 测试会失败，但这些测试正在被重写以使用 LLD。`ld.bfd`相比之下，它还活着，而且活得很好。 它仍然是基于 Debian 的发行版的默认设置`gcc`由于其链接器脚本支持，它是许多嵌入式和裸机项目唯一可行的链接器。 

## §5 Mochi 的工程成本

 - 许可证：GPLv3。 我们不将 binutils 作为 Mochi 的一部分提供（我们向系统付费）。 因此，GPL 边界位于进程级别，不会影响我们的编译器。 
- 速度：ld.bfd 是现代选项中最慢的。 对于 Mochi 规模的二进制文件（低个位数 MB），绝对时间仍然远低于一秒，因此这并不痛苦。 对于较大的双星来说，差距很重要。 
- 交叉编译：ld.bfd 具有所有单个链接器中最广泛的目标覆盖范围，当 Mochi 想要针对奇怪的嵌入式 ISA 时非常有用。 
- Cgo：不相关； 我们调用`ld`或者`cc -fuse-ld=bfd`作为子进程。 
- 发行版：ld.bfd 基本上预装在每个 Linux 发行版上。 我们永远不需要运送它。 

特别是对于 Mochi，ld.bfd 是“始终有效的后备”链接器。 当没有检测到更好的情况时我们会使用它。 我们在任何情况下都不使用黄金，因为它已被弃用。 

## §6 Mochi 适配说明

 在`tools/linkers`Linux 上的选择顺序：

 1.`mold`如果有的话。 
2.`ld.lld`如果有的话。 
3.`ld.bfd`（始终存在，最后的手段）。 

跳过`ld.gold`完全。 即使`gold`在 PATH 上，更喜欢`ld.bfd`因为黄金已被弃用并且正在从主要发行版中删除。 

对于 Mochi 的裸机或嵌入式目标（第 3 阶段以上的问题），`ld.bfd`是唯一现实的链接器，因为它理解映射内存区域、设置入口点以及将部分放置在闪存与 RAM 中的 GNU 链接器脚本。 如果 Mochi 曾经发展过“让我成为 STM32 二进制文件”目标，那么这就是它所在的地方。 

Mochi 构建系统永远不应该默默地沦为黄金。 如果用户通过标志明确请求 gold，则会发出引用 binutils 2.44 的弃用警告。 

## §7 MEP-42 的开放问题

 - 我们是否维持一条“兼容”的黄金路径？ 建议：否。 如果检测到，打印警告，请勿使用。 
- 我们是否在 CI 中针对 ld.bfd 进行测试？ 建议：是的，作为最低公分母的后备方案。 
- 对于嵌入式目标，我们需要 ld.bfd 加上链接器脚本； 这超出了第一阶段的范围，但不应该被设计掉。 

资料来源：
 - [GNU Binutils 2.44 发布（info-gnu 列表）](https://lists.gnu.org/archive/html/info-gnu/2025-02/msg00001.html)
 - [Phoronix：GNU Gold Linker 已弃用](https://www.phoronix.com/news/GNU-Gold-Linker-Deprecated)
 - [Fedora：DeprecateGoldLinker](https://fedoraproject.org/wiki/Changes/DeprecateGoldLinker)
 - [LLVM 讨论：binutils 2.44 已弃用 ld.gold](https://discourse.llvm.org/t/binutils-2-44-deprecated-ld-gold/84444)
 - [Swift：删除已弃用的 GNU Gold 链接器](https://github.com/swiftlang/swift/issues/79163)
 - [维基百科：黄金（链接器）](https://en.wikipedia.org/wiki/Gold_(链接器))
