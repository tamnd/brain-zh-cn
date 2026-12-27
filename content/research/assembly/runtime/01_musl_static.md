---
title: "穆斯勒libc"
description: "静态友好的 C 库使得“构建一次，随处发布”实际上可以在 Linux 上运行。"
tags: ["native-codegen", "runtime"]
weight: 10
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - 项目主页：https://musl.libc.org/
 - Git：https://git.musl-libc.org/cgit/musl/
 - 维基：https://wiki.musl-libc.org/
 - 发布历史记录：https://musl.libc.org/releases.html
 - 作者：Rich Felker（自 2011 年起担任单一主要维护者）。 
- 许可证：MIT（在各种 BSD 风格和公共域许可证下有一些文件；请参阅版权文件）。 

musl 于 2011 年启动，其明确目标是提供一个小型、正确、经 MIT 许可、完全可用作静态库的 libc。 它是 Alpine Linux (https://alpinelinux.org/)、Zig 的交叉编译工具链 (https://ziglang.org/learn/overview/#zig-ships-with-libcs​​) 以及大多数关心大小的嵌入式 Linux 发行版使用的 libc。 

## §2 机制/功能

 musl 实现了 ISO C、POSIX（主要是 2008 年）以及 Linux 特定和 BSD 扩展的精选子集。 这是一个图书馆； 没有NSS插件框架，没有单独的`libpthread.so`/`librt.so`/`libdl.so`（这些都是相同的库，加上匹配的空存根以实现 ABI 兼容性），没有区域设置`.so`模块，无 DNS 解析器`.so`模块。 一切都是静态链接的。 

关键设计选择：

 - 动态链接器的代码与`libc.so`（动态加载器只是`libc.so`使用不同的入口点调用）。 
- DNS 解析是编译进来的，而不是通过 NSS 加载的。 没有`nsswitch.conf`机制。 
- 线程是 Linux 上的一个薄包装器`clone(2)`和`futex(2)`。 没有用户空间线程调度程序。 
- 区域设置支持很少（默认情况下仅支持 C 和 C.UTF-8；完整的 UTF-8 吞吐量）。 
- 完全支持静态PIE。 这`rcrt1.o`启动文件仅使用相对重定位在运行时重定位二进制文​​件（请参阅 https://www.openwall.com/lists/musl/2020/04/27/2）。 

## §3 平台覆盖范围（2026 年 5 月）

 操作系统：仅限 Linux（这是基础；musl 是 Linux libc）。 

架构（musl 1.2.5 / 1.2.6）：

 - x86、x86-64、x32
 - ARM（v4 到 v8、硬浮点和软变体）
 - AArch64
 - MIPS（32 / 64，大端和小端）
 - PowerPC（32 / 64，大端和小端）
 - RISC-V（32 和 64）
 - 龙拱 (64)
 - s390x
 - m68k
 - 微火
 - OpenRISC（或1k）
 - 超级H（sh）

 1.2.5 版本（2024 年 2 月）添加了 riscv32 和 loongarch64 端口。 1.2.6（2024 年中）添加了 POSIX-2024`posix_getdents`接口和`renameat2`，并修补了 CVE-2025-26519（iconv 越界写入）。 

## §4 当前状态（2026 年 5 月）

 musl 1.2.5 是 2024 年的主要版本； 1.2.6 随后修复了错误并提供了 CVE 补丁。 节奏故意放慢：大约每年发布一个功能，频繁的微补丁。 

鲁斯特的`*-linux-musl`目标从 Rust 1.93 开始发布 musl 1.2.5（2026 年 1 月 22 日；请参阅 https://blog.rust-lang.org/2025/12/05/Updating-musl-1.2.5/）。 Alpine Linux 3.21（2024 年 12 月）和 Alpine 3.22（2025 年 5 月）均附带 musl 1.2.5； Alpine 3.23（2025 年末）发布 musl 1.2.6。 

生产用户：

 - Alpine Linux（最常用的“最小 Linux 容器”基础映像的默认 libc）。 
- Void Linux（musl 变体）。 
- 上市后操作系统。 
- 大多数适用于注重规模的项目的 Docker 基础镜像。 
- Rust 的静电`linux-musl`目标。 
- Zig 的交叉编译 Linux 工具链。 

维护者仍然是 Rich Felker 和一个小社区。 总线因子为一； 这已被公开讨论但尚未解决。 

## §5 Mochi 的工程成本

 - 许可证：麻省理工学院，微不足道。 
- 静态链接：完全支持，无 NSS 或 dlopen 陷阱。 一个`cc -static`生成一个二进制文件，您可以`scp`到任何具有相同架构的 Linux。 
- 静态 PIE：`cc -static-pie`作品。 提供 ASLR 和 no-dynamic-loader。 
- 大小：与 musl 链接的“hello world”大约为 7 到 15 KB。 即使使用 -Os，对于 glibc 也是 800 KB+。 
- DNS：工作正常（根据 https://blog.rust-lang.org/2025/12/05/Updating-musl-1.2.5/ 中引用的 1.2.4 解析器重写），与静态 glibc 不同，静态 glibc 可能会在处理大量记录时默默地失败。 
- 线程：pthreads 工作； futexes 是直接的 Linux 系统调用。 在大多数工作负载上，性能与 glibc 相当，但在竞争性互斥量大的路径上，性能可能会更差，因为 musl 故意避免了 glibc 的自适应自旋代码。 
- 交叉编译：musl.cc (https://musl.cc/) 提供即用型交叉工具链； Zig 嵌入 musl 源并根据目标进行重建。 

主要缺点：musl 很严格。 由于 glibc 扩展（或者由于 glibc 对 glibc 更加宽松）而“恰好可以工作”的代码`getline`缓冲区重用，`printf("%n")`等）有时会失败。 从长远来看，这是可移植性的胜利。 

## §6 Mochi 适配说明

 对于 Mochi 的 Linux 本机目标，当用户想要可移植的二进制文件时，推荐使用 musl libc：

 - 麻糬的`tools/linkers`选择可以包括`--libc=musl`选项。 设置后，我们调用`musl-gcc`,`musl-clang`， 或者`zig cc -target x86_64-linux-musl`。 
- 默认的 Linux 版本仍然可以使用 glibc（与主机匹配）以兼容`dlopen`-加载本机插件。 
- 麻糬的`runtime/cosmo/Makefile`已经暗示了“我们知道如何驱动替代工具链”模式。 一个`runtime/musl/Makefile`会遵循同样的想法。 
- 对于“制作便携式 Linux 二进制文件”模式，Mochi 可以提供小型嵌入式`zig cc`（或者期望安装 Zig）并使用 Zig 的捆绑 musl。 Zig 大约为 50 MB； 比交付完整的 GCC 工具链还要小。 

我们不需要 Mochi-Go 中的 cgo 来使用 musl。 我们只是生成可重定位对象并让 musl 感知的驱动程序链接。 

## §7 MEP-42 的开放问题

 - Linux 上我们默认使用 musl 还是 glibc？ 我的建议：默认使用 glibc（与主机匹配），musl on`mochi build --portable`。 
- 我们是否在 Mochi tarball 中提供 musl 工具链，或者要求用户安装一个？ 捆绑 Zig 一次性解决了这个问题和交叉编译问题。 
- 我们是否将静态 PIE 公开为构建模式？ 是的; 它是免费的。 
- 我们是否依赖 1.2.6 功能（POSIX getdents 等）？ 可能不适用于第一阶段。 

资料来源：
 - [musl libc 主页](https://musl.libc.org/)
 - [musl 发布历史](https://musl.libc.org/releases.html)
 - [musl libc 1.2.5 发布 (Phoronix)](https://www.phoronix.com/news/musl-libc-1.2.5)
 - [Rust 1.93 musl 1.2.5 更新](https://blog.rust-lang.org/2025/12/05/Updating-musl-1.2.5/)
 - [musl static-PIE rcrt1 补丁 (openwall)](https://www.openwall.com/lists/musl/2020/04/27/2)
 - [musl.cc 交叉工具链](https://musl.cc/)
