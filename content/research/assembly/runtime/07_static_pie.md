---
title: "静态PIE"
description: "静态链接、位置无关、ASLR 友好且无需动态加载程序。"
tags: ["native-codegen", "runtime"]
weight: 70
date: 2026-05-18T18:14:16+07:00
---

## §1 出处

 - glibc 设计讨论（H.J. Lu 的初始 GCC 补丁）：https://patchwork.ozlabs.org/project/gcc/patch/20170824200227.GA14790@gmail.com/
 - musl rcrt1 补丁（Szabolcs Nagy，2020）：https://www.openwall.com/lists/musl/2020/04/27/2
 - Eklitzke，“位置无关可执行文件的奇怪案例”：https://eklitzke.org/position-independent-executables
 - Gaultier，“在 Go 中构建 PIE 可执行文件：我被书呆子狙击了”：https://gaultier.github.io/blog/build-pie-executables-with-pie.html
 - 静态链接二进制文件的 ASLR（Leviathan Security）：https://www.leviathansecurity.com/blog/aslr-protection-for-statically-linked-executables

 ## §2 机制/功能

 传统的静态可执行文件具有 ELF 类型`ET_EXEC`并被硬加载到固定的虚拟地址（历史上`0x400000`在 Linux x86_64 上）。 它不依赖于动态加载器（`/lib/ld-linux.so.2`）。 

共享库或 PIE 可执行文件具有 ELF 类型`ET_DYN`并且仅包含与位置无关的代码。 动态加载器在运行时选择基地址（通过 ASLR 随机化），应用相对重定位，然后跳转到入口点。 

Static-PIE 结合了两者：ELF 类型`ET_DYN`，没有动态加载程序依赖性，但包含其自己的启动胶水：

 1. 通过读取发现自己的加载地址`_DYNAMIC`象征。 
2. 遍历相对重定位（无符号查找，仅`R_*_RELATIVE`）。 
3. 自行修补。 
4. 跳转至`main`。 

该启动胶水由`rcrt1.o`（穆斯林）或通过`Scrt1.o`对于静态 PIE 情况（在 glibc 中）。 当你通过时编译器驱动程序会注入它`-static-pie`。 

构建是：```
cc -fPIE -c foo.c -o foo.o
cc -static-pie foo.o -o foo
```生成的二进制文件可在任何地址加载（ASLR 有效），没有动态加载器依赖性，并且运行时无需任何`.so`目标系统上的文件。 

## §3 平台覆盖范围（2026 年 5 月）

 Static-PIE 可在具有大多数 libc 选择的 Linux 上运行：

 - musl：全面支持所有架构。 自 2020 年以来，musl rcrt1 实现一直稳定。 
- glibc：在 x86_64、i386、x32 (binutils 2.29+)、AArch64 (binutils 2.30+) 和大多数其他 64 位 Linux 架构上受支持。 ARMv7l 历史上没有。 
- 饮食libc：部分。 
- klibc：没有。 

自 2015 年以来，OpenBSD 已将所有基本二进制文件作为静态 PIE 提供（根据`clang -static -pie`默认）。 

FreeBSD 支持静态 PIE。 

macOS：Mach-O 没有完全等效的产品。 Mach-O 二进制文件在现代硬件上始终与位置无关（自 macOS 10.7 起，PIE 是默认值），但静态与动态 libc 问题没有实际意义，因为 macOS 禁止针对 libSystem 进行静态链接（请参阅`runtime/05_no_libc_freestanding.md`）。 

Windows：PE有自己的“DLL特性”`DYNAMIC_BASE`ASLR 标志。 支持针对 CRT 的静态链接，但没有直接类似的概念。 

## §4 当前状态（2026 年 5 月）

 Static-PIE 是 Rust 的默认设置`*-linux-musl`目标（`rustc`自 2020 年 Rust 1.45 左右起，在 musl 上生成静态 PIE）。 Go 可以通过以下方式发出静态 PIE`-buildmode=pie`加`CGO_ENABLED=0`和外部链接器提示。 OpenBSD 使静态 PIE 成为一切的默认设置。 

采用率正在不断增长，因为静态 PIE 具有以下优点：

 - 静态二进制文件的部署简单性（一个文件，无运行时依赖性）。 
- ASLR 的安全性（每次运行都会在随机地址加载，使 ROP/返回 libc 攻击变得更加困难）。 

glibc static-PIE 历来比 musl static-PIE 更脆弱（更多边缘情况，更多架构限制）。 musl 是推荐的路径。 

2024-2025 NixOS 线程 (https://github.com/NixOS/nixpkgs/pull/123989) 显示了正在进行的工作`--enable-static-pie`Nixpkgs glibc 的默认值，表明社区有积极的兴趣。 

## §5 Mochi 的工程成本

 对于 Mochi 生成的 Linux 本机二进制文件：

 - 如果我们使用 musl: pass`-static-pie`到编译器驱动程序。 生成的二进制文件是可移植的并且受 ASLR 保护。 
- 如果我们使用 glibc: pass`-static-pie`在支持的架构上。 做好在某些方面可能会失败的准备。 
- 编译时成本基本上为零（rcrt1 启动胶水很小）。 
- 运行时成本是自重定位步骤的一页额外代码，在启动时运行一次。 最多微秒。 
- 大小：静态 PIE musl 二进制文件的大小与非 PIE 静态 musl 二进制文件的大小大致相同，可能大 1 到 2 KB。 
- 工具：gdb、perf、strace 都可以正确处理静态 PIE。 

复杂性：静态 PIE 要求所有输入对象都用`-fPIE`。 如果 Mochi 静态链接第三方`.a`对于不使用 PIE 构建的文件，链接会失败并出现“针对 .text 重定位 R_X86_64_32”错误。 我们必须要么重建与 PIE 的依赖关系，要么拒绝链接它们。 

对于 Mochi 自己的代码（我们总是自己编译）来说，这没有问题。 

## §6 Mochi 适配说明

 麻糬的`mochi build --portable`Linux 上应默认为 static-PIE：

 1. Mochi编译器发出`-fPIE`目标文件（没有绝对地址重定位`.text`）。 
2. 链接器步骤（mold、lld 或 system ld）通过`-static-pie`。 
3. libc 是 musl（根据`runtime/01_musl_static.md`）。 
4. 结果是一个 200 KB 到 2 MB 的二进制文件，可以在任何具有 ASLR 的正确架构的 Linux 上运行。 

对于默认的 Linux 版本（host-libc，动态），PIE 仍然处于打开状态，但不是静态的。 这与 Ubuntu / Fedora 系统二进制文件的默认值相匹配。 

相关麻糬文件：`compiler3/emit/obj`发出 PIC 代码（`regalloc`包需要知道我们是 PIC 并避免绝对地址优化）。 链接驱动程序在`tools/linkers`添加了`-static-pie`处于便携式模式时的标志。 

## §7 MEP-42 的开放问题

 - 我们是否将静态 PIE 设置为所有 Linux 版本的默认设置，还是仅设置为可移植模式？ 建议：仅可移植模式，因为静态 PIE 排除动态库。 
- 我们是否尝试在 glibc 上使用 static-PIE，还是坚持使用 musl 进行静态？ 建议：坚持使用 musl 作为静态路径。 
- 对于非 Linux 目标，我们是否需要静态 PIE 等效项？ macOS PIE 为默认； Windows ASLR 是一个单独的开关（`/DYNAMICBASE`）。 记录两者。 
- ARMv7l：我们支持静态 PIE 吗？ 可能会跳过； 无论如何，ARMv7l Linux 正在萎缩。 

资料来源：
 - [GCC补丁：添加--enable-static-pie以构建静态PIE](https://patchwork.ozlabs.org/project/gcc/patch/20170824200227.GA14790@gmail.com/)
 - [musl rcrt1 补丁 (Szabolcs Nagy)](https://www.openwall.com/lists/musl/2020/04/27/2)
 - [Eklitzke：位置独立可执行文件的奇怪案例](https://eklitzke.org/position-independent-executables)
 - [Gaultier：在 Go 中构建 PIE 可执行文件](https://gaultier.github.io/blog/build-pie-executables-with-pie.html)
 - [Leviathan Security：静态链接二进制文件的 ASLR](https://www.leviathansecurity.com/blog/aslr-protection-for-statically-linked-executables)
 - [NixOS PR：glibc static-PIE 默认](https://github.com/NixOS/nixpkgs/pull/123989)
