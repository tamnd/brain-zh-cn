---
title: "独立式/无libc"
description: "Linux 上的直接系统调用，为什么这在 macOS 上不可能，以及 APE 替代方案。"
tags: ["native-codegen", "runtime"]
weight: 50
date: 2026-05-18T18:09:59+07:00
---

## §1 出处

 - Linux 系统调用 ABI 手册页：https://man7.org/linux/man-pages/man2/syscall.2.html
 - Linux vDSO 手册页：https://man7.org/linux/man-pages/man7/vdso.7.html
 - 关于 macOS 系统调用的 Darling 文档：https://docs.darlinghq.org/internals/basics/system-call-emulation.html
 - Cosmopolitan 源（真正的独立式实现）：https://github.com/jart/cosmopolitan
 - Zig 独立式目标文档：https://ziglang.org/learn/overview/#small-self-contained-builds
 - “UNIX 系统调用”（John Millikin）：https://john-millikin.com/unix-syscalls

 ## §2 机制/功能

 “独立”或“无 libc”二进制文件直接向内核发出自己的系统调用，无需通过任何 C 库。 每个操作系统的机制差异很大：

 Linux：稳定的系统调用 ABI。 你输入一个系统调用号`rax`，参数在`rdi`,`rsi`,`rdx`,`r10`,`r8`,`r9`，并执行`syscall`。 内核返回`rax`。 自 x86-64 Linux 诞生以来，这一点一直很稳定。 AArch64 使用`x8`对于数字和`svc #0`来调用。 Linux 还公开了 vDSO (https://man7.org/linux/man-pages/man7/vdso.7.html)，这是一个内核映射的 ELF 共享库，提供以下功能的快速路径实现`clock_gettime`,`gettimeofday`,`getcpu`等，无需特权转换成本（通常每 100 到 200 ns`syscall`）。 

macOS：不是稳定的系统调用 ABI。 Apple 明确记录了您必须经过的步骤`libsystem_kernel.dylib`（它是作为一部分加载的`libSystem.B.dylib`）。 libsystem_kernel 中的包装器可以进行内核假定已就位的簿记（TLS 更新、信号掩码状态、errno 传播）。 调用原始系统调用可能会破坏用户空间状态并破坏不相关的库代码。 这就是 Go 在 macOS 和 BSD 上放弃直接系统调用的原因（请参阅 https://news.ycombinator.com/item?id=32921086）。 

Windows：按照 Microsoft 的设计，也不是稳定的系统调用 ABI。 支持的边界是 Win32 API`kernel32.dll`,`user32.dll`等，调用 NTAPI (`ntdll.dll`），它调用内核。 NTAPI 本身在技术上记录了某些功能，但官方不支持将其作为应用程序边界。 

因此，独立式对于每个操作系统来说意味着不同的事情：

 - 在 Linux 上，“独立”可能意味着“发出原始系统调用”，结果是健壮的并且跨内核版本可移植。 
- 在 macOS 上，“独立”仍然需要链接`libSystem.dylib`对于系统调用包装器。 你可以避免`malloc`,`printf`、线程等，但你无法避免`libsystem_kernel`。 
- 在 Windows 上，“独立”意味着“链接到`ntdll.dll`最低限度”，但你仍然需要一个 DLL。

 ## §3 平台覆盖范围（2026 年 5 月）

 真正的直接系统调用独立式适用于：

 - Linux：所有架构（x86_64、AArch64、ARM、RISC-V 等）。 该模式是通用的。 
- BSD：每个都有自己的系统调用 ABI； 有些人认为它比其他人更稳定。 FreeBSD 有一个足够稳定的 ABI，Go 用来在那里发出直接系统调用（尽管为了一致性而迁移到 libc）。 

独立的直接系统调用不适用于：

 - macOS（根据 Apple 的明确政策）。 
- iOS、tvOS、watchOS、visionOS（封闭平台；仅限 Apple 工具）。 
- Windows（微软政策）。 
- 大多数其他专有操作系统。 

Zig 独立式目标（`-target x86_64-freestanding`或者`aarch64-freestanding`）根本没有操作系统抽象。 适用于裸机、内核模块、UEFI。 不是“Linux 上没有 libc”； 那是`-target x86_64-linux-none`或者只是静态链接`--no-stdlib`。 

## §4 当前状态（2026 年 5 月）

 十多年来，Linux 直接系统调用模式一直是 Go 运行时的基础。 鲁斯特的`nix`和`libc`板条箱都暴露`syscall(SYS_xxx, ...)`供有需要的来电者使用。 对于“hello world”，使用原始系统调用且不使用 libc 的静态 PIE Linux 二进制文件大约为 200 字节到 4 KB（比较 musl 的 7 KB，静态 glibc 的 800 KB）。 

macOS 的形势已经趋紧。 Apple Silicon 严格执行 W^X，要求代码签名的 dyld 闭包，并对待`libSystem.dylib`作为进入内核的唯一合法路径。 即使 Cosmopolitan 在 Linux 上使用直接系统调用，在 macOS 上也通过 dyld 中记录的入口点间接进行系统调用。 

Windows 的情况也类似。 NTAPI 技术上可以访问，但官方不支持； Win32（或现代 UWP / WinUI API）是受支持的边界。 

Cosmopolitan 的 APE 格式（请参阅`03_cosmopolitan_libc.md`）是当今最强大的无 libc 运行时故事，但即使它也必须带来自己的特定于操作系统的条目约定的实现。 

## §5 Mochi 的工程成本

 在 Linux 上独立运行 Mochi 发出的本机代码：

 - 优点：微小的二进制文件，没有 libc 版本兼容性问题，没有 NSS/dlopen 意外，完全控制程序的启动和堆。 
- 缺点：我们必须自己实施一切。`malloc`（使用`mmap`直接地），`printf`（我们自己写），线程（原始`clone`+`futex`), 文件 I/O (`openat`/`read`/`write`）。 
- Static-PIE 可与原始系统调用一起使用； 我们免费获得 ASLR。 
- 跨架构系统调用表：我们为每个受支持的架构（x86_64、aarch64、riscv64）维护一个表。 数字不同。 

在 macOS 上独立运行基本上是不可能的。 我们必须链接`libSystem.dylib`。 带有 libSystem 的最小 macOS 二进制文件约为 50 KB。 

在 Windows 上独立运行也是类似的。 我们必须链接`ntdll.dll`（或 kernel32/user32）。 如果我们最小化所有内容，最小的 Windows 二进制文件约为 5 KB。 

混合模式：Mochi只能在Linux上提供“独立模式”，并在macOS和Windows上链接平台libc。 这就是 Go 今天所做的有效工作。 

## §6 Mochi 适配说明

 相关整合：

 1. 麻糬`runtime/vm3/memory.go`（MEP-40 第 1 阶段的类型化 arena 分配器）不依赖于 Go 端的 libc malloc。 同样的想法可以转化为本机代码：arenas 支持`mmap`在Linux上，`vm_allocate`（通过 libsystem）在 macOS 上，`VirtualAlloc`在 Windows 上。 
2. 对于 Linux，`runtime/freestanding/linux`包发出系统调用存根。 每个架构（x86_64、aarch64）都有自己的汇编文件。 
3.对于macOS和Windows，我们始终链接平台的最小动态库集。 将其记录为平台现实。 
4. 的`runtime/vm3/op.go`和`runtime/vm3/vm.go`语义不会改变。 只有最底层（分配器、系统调用、信号处理程序）是每个操作系统的。 
5. 我们可以将 Cosmopolitan 的研究成果（BSD 风格的许可）重新用于系统调用存根和检测代码。 

Mochi 发行版的含义：独立的 Linux Mochi 二进制文件是尽可能小的构建，一个有意义的程序只有几百 KB。 由于平台要求，macOS 或 Windows Mochi 二进制文件较大。 

## §7 MEP-42 的开放问题

 - 我们提供`mochi build --freestanding`只在 Linux 上运行的目标？ 建议：是的，选择加入。 
- 对于 macOS，我们的最低限度是多少`libSystem.dylib`符号集？ 我们应该让它尽可能小。 
- 我们是否曾尝试在 macOS 上对非 Apple 分发的二进制文件进行直接系统调用？ 不。它违反了 Apple 的政策，并且每次 macOS 更新都会中断。 
- 我们是否想将 Cosmopolitan 的研究作为上游代码重用，或者只是将其作为设计引用？ 参考更安全； 导入代码会创建对 cosmo 更新节奏的依赖。 

资料来源：
 - [Linux syscall(2) 手册页](https://man7.org/linux/man-pages/man2/syscall.2.html)
 - [Linux vDSO(7) 手册页](https://man7.org/linux/man-pages/man7/vdso.7.html)
 - [亲爱的：系统调用仿真](https://docs.darlinghq.org/internals/basics/system-call-emulation.html)
 - [vsyscall 和 vDSO (linux-insides)](https://0xax.gitbook.io/linux-insides/summary/syscall/linux-syscall-3)
 - [UNIX 系统调用 (John Millikin)](https://john-millikin.com/unix-syscalls)
 - [HN 讨论：Go 在 BSD 上从直接系统调用切换到 libc](https://news.ycombinator.com/item?id=32921086)
