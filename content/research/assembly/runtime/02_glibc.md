---
title: "glibc"
description: "默认的Linux libc，以及“完全静态链接”的原因是官方不支持的。"
tags: ["native-codegen", "runtime"]
weight: 20
date: 2026-05-18T18:07:50+07:00
---

## §1 出处

 - 项目主页：https://www.gnu.org/software/libc/
 - Git：https://sourceware.org/git/glibc.git
 - 手册：https://sourceware.org/glibc/manual/
 - 许可证：LGPLv2.1+（一些标头采用更宽松的条款；一些测试文件采用 GPL）。 
- 维护者：GNU 项目下的指导委员会。 著名贡献者包括 Florian Weimer（红帽）、Adhemerval Zanella（Linaro）、Carlos O'Donell（红帽）、Siddhesh Poyarekar。 

## §2 机制/功能

 glibc 是每个非 Alpine 型主流 Linux 发行版附带的 C 库。 它实现了 ISO C、POSIX、单一 UNIX 规范、X/Open 和大量 GNU 特定扩展。 它是“Linux C 程序所期望的内容”的事实上的参考。 

与分发和静态链接相关的架构选择：

 - NSS（名称服务交换）框架通过加载可插拔后端`dlopen`在运行时。`getpwnam`,`getgrgid`,`getaddrinfo`，朋友们都咨询一下`/etc/nsswitch.conf`进而`dlopen`请求的模块（`libnss_files.so`,`libnss_systemd.so`,`libnss_ldap.so`， ETC。）。 
- 区域设置数据位于`/usr/lib/locale/locale-archive`并且是`mmap`在运行时编辑。 
- 时区数据位于`/usr/share/zoneinfo`并被读取`tzset`。 
-`iconv`模块加载自`/usr/lib/gconv/`。 
-`libc.so.6`是符号版本控制的`.symver`指令。 针对 glibc 2.40 编译的程序将无法在 glibc 2.34 的系统上运行。 这就是著名的“glibc版本倾斜”问题。 

这种设计使 glibc 在系统级别可扩展，但对可移植静态链接不利。 

## §3 平台覆盖范围（2026 年 5 月）

 Linux 是主要目标。 glibc 端口列表位于 https://sourceware.org/glibc/wiki/PortStatus，基本上包括所有正在使用的 Linux 架构：x86_64、i386、AArch64、ARM（多种风格）、MIPS、PowerPC、RISC-V、s390x、LoongArch64。 GNU/Hurd 的 Hurd 端口仍然存在。 

glibc 不能在 macOS、Windows、BSD 或任何非 Linux 内核（Hurd 除外）上运行。 对于那些你会使用平台 libc。 

## §4 当前状态（2026 年 5 月）

 当前的稳定系列是 glibc 2.41 / 2.42 系列。 glibc 大约每年发布两次（二月和八月）。 积极的开发发生在主分支上，功能工作不断落地。 

生产使用：Ubuntu、Debian、Fedora、RHEL、CentOS Stream、openSUSE、Arch、Gentoo、Manjaro、每个“标准”Linux 发行版。 实际上，每个“非 Alpine、非 musl”Linux 用户都在使用 glibc。 

2025 年值得注意的事件：

 - 2025 年 5 月的 GNU C 库安全咨询综述 (https://seclists.org/oss-sec/2025/q2/161) 列出了多个 CVE； 对于 Mochi 来说没什么重要的，只是提醒大家静态 glibc 是一种脆弱的分发模型。 
- 红帽正在进行的工作是编译 NSS 文件和 DNS 后端（没有`dlopen`对于公共路径），记录于 https://developers.redhat.com/articles/2023/08/31/how-we-ensure-statically-linked-applications-stay-way。 
- 这`--enable-static-nss`配置选项已被逐步删除； 现在它实际上是一个空操作，因为相关的后端已被编译进去。 

## §5 Mochi 的工程成本

 便携性的情况好坏参半。 

针对主机 glibc 的动态链接：简单，但生成的二进制文件需要目标上的 glibc 版本或更高版本。 在 Ubuntu 24.04 (glibc 2.39) 上构建的 Mochi 二进制文件无法在 RHEL 8 (glibc 2.28) 上运行。 这是一个真实的、常见的部署失败。 

针对 glibc 的静态链接：官方支持，但有警告。 链接器会发出警告，例如“在静态链接的应用程序中使用‘getaddrinfo’需要在运行时使用用于链接的 glibc 版本的共享库”（编目于 https://linuxvox.com/blog/why-would-it-be-impossible-to-filled-statically-link-an-application/）。 结果是一个“静态”但仍然加载的二进制文件`.so`运行时的文件通过`dlopen`，违背了目的。 

带 glibc 的静态 PIE：在 x86_64 (binutils 2.29+)、aarch64 (binutils 2.30+)、i386、x32 上受支持。 ARMv7 历史上没有。 请参阅 glibc PortStatus wiki。 

版本控制：`glibc-compat-version`ABI 问题被记录得很死。 常见缓解措施：

 - 在您支持的最古老的发行版上构建（Rust 一直使用“在 CentOS 7 上构建”模式，直到 2024 年）。 
- 使用`__GLIBC_PREREQ`宏并避免使用新的符号。 
- 使用`polyfill-glibc`或者`zig cc -target x86_64-linux-gnu.2.17`回溯所需符号版本的机制。 
- 运送 Docker 容器。 

特别是对于 Mochi，成本是“链接 glibc 的每个 Mochi 二进制文件都绑定到一个 glibc 版本”。 这是可移植性的上限。 

许可证：LGPLv2.1+。 动态链接适用于专有应用程序。 针对 glibc 的静态链接有一个子句，要求源可用性或可重新链接的目标文件； 如果我们曾经使用完全静态的 glibc，这将限制 Mochi 二进制文件的许可证配置文件。 

## §6 Mochi 适配说明

 务实的麻糬立场：

 - 默认 Linux 本机构建：动态链接到主机 glibc。 记录生成的 glibc 版本依赖性。 
- 为了`mochi build --portable`或者`mochi build --musl`，使用 musl 代替（参见`01_musl_static.md`）。 
- 我们不尝试全静态 glibc； 警告是真实的，并且二进制文件很脆弱。 
- Mochi 的运行时在虚拟机端是纯 Go 的。 当我们发出本机代码时，我们需要的 C 库表面很小：`malloc`/`free`,`read`/`write`,`mmap`,`clock_gettime`，一些系统调用。 独立式模式（参见`runtime/05_no_libc_freestanding.md`）让我们完全绕过 libc 进行系统调用。 
- 如果我们保持 cgo 风格的集成（从 Go 托管的运行时调用 Mochi），glibc 兼容性是隐式的，因为 Go 附带了自己的静态链接层。 

相关的 Mochi 文件：`runtime/vm3/memory.go`（我们的记忆模型）和`runtime/cosmo/Makefile`（“使用特定于 libc 的工具链”的先例）。 

## §7 MEP-42 的开放问题

 - 我们是否承诺默认动态 Linux 构建的最低 glibc 版本？ 我的建议：glibc 2.31（Ubuntu 20.04，RHEL 9 基线）。 任何旧的都可以选择加入。 
- 我们静态链接 glibc 吗？ 我的建议是：不。 当需要静态时使用 musl。 
- 我们使用吗`zig cc -target ...gnu.X.Y`向后修订符号要求？ 它有效并且被广泛部署（被 Bun、Uber、许多生产工具使用）。 
- LGPLv2.1+ 影响：动态链接不受约束； 我们从不静态地将 glibc 嵌入到重新分发的二进制文件中。 

资料来源：
 - [GNU glibc 主页](https://www.gnu.org/software/libc/)
 - [为什么完全静态链接是不可能的 (linuxvox)](https://linuxvox.com/blog/why-would-it-be-impossible-to-complete-statically-link-an-application/)
 - [红帽：我们如何确保静态链接应用程序保持这种状态](https://developers.redhat.com/articles/2023/08/31/how-we-ensure-statically-linked-applications-stay-way)
 - [Chris 的 wiki：Linux 静态链接与 glibc](https://utcc.utoronto.ca/~cks/space/blog/linux/LinuxStaticLinkingVsGlibc)
 - [glibc 安全公告 2025-05](https://seclists.org/oss-sec/2025/q2/161)
 - [提案：弃用静态 dlopen](https://patchwork.ozlabs.org/project/glibc/patch/a17d9928-f6a7-0b17-726d-10381478e713@redhat.com/)
