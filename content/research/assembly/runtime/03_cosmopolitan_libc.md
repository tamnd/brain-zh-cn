---
title: "大都会图书馆"
description: "一个二进制文件、六个操作系统、两个 ISA。 APE 格式和 cosmocc 工具链。"
tags: ["native-codegen", "runtime"]
weight: 30
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 项目主页：https://justine.lol/cosmopolitan/
 - 来源：https://github.com/jart/cosmopolitan
 - 大都会“第三版”文章（Justine Tunney）：https://justine.lol/cosmo3/
 - cosmocc 自述文件：https://github.com/jart/cosmopolitan/blob/master/tool/cosmocc/README.md
 - 预构建的应用程序：https://cosmo.zip/
 - 讨论：https://groups.google.com/g/cosmopolitan-libc
 - 许可证：ISC（许可的 1 条款 BSD 变体）。 
- 作者：Justine Tunney，Mozilla MIECO 赞助 3.x。 

## §2 机制/功能

 Cosmopolitan Libc 生成一个二进制文件，称为“实际可移植可执行文件”(APE)，同时：

 - Linux ELF（你可以`./prog`在 Linux 上并且它运行）。 
- FreeBSD / NetBSD / OpenBSD ELF。 
- macOS Mach-O。 
- Windows PE。 
- BIOS 引导加载程序。 

诀窍是多语言文件格式。 Linux 内核读取为 ELF 程序头的字节同时是有效的 PE 头（由 Windows 解释）、有效的 Mach-O fat 头（由 macOS 解释）和有效的 x86 引导代码（由 BIOS 解释）。 相同`.com`文件在每个操作系统加载器下行为正确。 

libc 层抽象了六种不同的系统调用约定：

 - Linux：`syscall`带有 Linux 数字的指令。 
- FreeBSD/NetBSD/OpenBSD：各有其自己的`syscall`ABI。 
- macOS：通过 libsystem_kernel 间接调用（不是直接系统调用；macOS 禁止这样做）。 
- Windows：NTAPI 通过 ntdll 加上自定义加载程序。 
- BIOS：int 0x10/0x13/0x15 等

 在进程启动时，代码运行一个微型检测器，该检测器找出主机操作系统并将正确的系统调用存根分派到全局表中。`cosmocc`是编译器驱动程序。 它是 GCC 14.1.0 和 Clang 19 的包装器，可预先配置编译和链接标志以发出 APE 二进制文件。 它通过单独的命令行工具支持 x86_64 和 aarch64 (`cosmocc`对于胖 x86_64+aarch64 输出，`cosmocc -m64`仅适用于 x86_64 等）。 

## §3 平台覆盖范围（2026 年 5 月）

 运行时操作系统：Linux、macOS、Windows（10 和 11）、FreeBSD、OpenBSD 7.3+、NetBSD、BIOS / 裸机。 

运行时的 ISA：x86_64 和 aarch64（自 3.x 起；旧版本仅为 x86_64）。 

构建主机：Linux 是常用主机（cosmocc 是 Linux 工具链）。 它也可以在 Windows 上的 WSL 下和 macOS 上的 Rosetta 下运行，但 Linux 是规范的。 

## §4 当前状态（2026 年 5 月）

 Cosmopolitan 4.0.2 是 2025 年初发布的版本（4.0.1 是 2025 年 1 月 4 日；随后的点版本将持续到 2025 年并持续到 2026 年）。 根据 Tunney 的发行说明，4.x 系列是“一切已经开始运行良好”的层。 

该工具链捆绑包当前附带 GCC 14.1.0、Clang 19、Cosmopolitan Libc、LLVM libcxx、LLVM 编译器-rt、LLVM OpenMP，以及来自 musl 和 BSD 的部分。 

生产用户：

 - Llamafile (https://github.com/Mozilla-Ocho/llamafile) 将 LLM 权重和推理引擎作为一个 APE 二进制文件提供。 这是最引人注目的 cosmo 部署。 
- Redbean (https://redbean.dev/) 是一个单文件 Web 服务器/Lua 应用程序堆栈。 
- Cosmo Software 的 bash、vim、emacs、git、links、wget、qjs、python (https://cosmo.zip/) 端口均可跨平台工作。 
- 越来越多的 CLI 工具希望零安装摩擦。 

Mozilla 的 MIECO 计划资助了 3.x 重写。 该项目有一名主要维护者（Tunney）。 因此，总线因子为 1，但代码是 BSD 风格的宽松代码，并且可以分叉。 

## §5 Mochi 的工程成本

 承诺：一次 Mochi 构建生成一个可以在 Linux、macOS、Windows、BSD 上运行的二进制文件。 

费用：

 - 我们必须使用 Cosmo 的 libc，而不是主机 libc。 任何依赖的东西`dlopen`-ing 系统库已退出。 Cosmo 不链接到`libc.so.6`或者`libSystem.dylib`。 
- 我们使用 cosmocc 进行编译，这意味着带有 cosmo 标志的 GCC 14 或 Clang 19。 我们无法使用系统 clang。 
- 输出二进制文件更大，因为它捆绑了每个操作系统的系统调用代码。 “hello world”APE 大约为 130 KB。 
- macOS 公证很尴尬（APE 不是标准的 Mach-O 捆绑包）。 Cosmo 二进制文件通常以“首先是 Linux，为了方便在 Mac 上运行”的方式分发，而不是“运送到 Mac App Store”。 
- Windows Defender SmartScreen 将警告未签名的 APE 二进制文件，就像警告任何未签名的一样`.exe`。 
- 许可证：ISC。 平凡兼容。 
- 交叉编译：cosmocc 是 Linux 托管的，但生成可以在所有设备上运行的二进制文件。 所以一台 Linux 构建主机就足够了。 
- 启动检测器增加了数十微秒； 微不足道。 

对于 Mochi 来说，cosmo 的吸引力正是因为它一举解决了跨操作系统的分发问题。 代价是我们押注于一个维护者项目和特定的工具链版本。 

## §6 Mochi 适配说明

 Mochi 已经为这个想法搭建了框架。 现有的`tools/cosmo/cosmo.go`和`tools/cosmo/cosmo_test.go`文件加上`runtime/cosmo/Makefile`对 cosmo 风格的分发表现出优先的兴趣。 MEP-42 路径：

 1.添加一个`mochi build --cosmo`驱动模式`cosmocc`在用户的 Linux 主机上（或通过捆绑的工具链）。 
2.在此模式下发出的 Mochi 运行时必须避免 cosmo 未实现的 POSIX 功能（大多数都很好；存在一些边缘情况）。 
3.输出为单路`.com`用户可以将其发送到任何地方的文件。 
4. 第二阶段问题：我们是否使用 cosmo 作为唯一的 Mochi 分发目标，还是作为多个目标之一？ 推荐：几个之一。 Cosmo 表示“发布给最终用户”，每个操作系统本机表示“生产服务器”。 
5.我们可以重复使用`runtime/cosmo/Makefile`将 cosmocc 作为子进程驱动的模式。 

这`runtime/vm3/op.go`和`runtime/vm3/vm.go`是纯Go，不需要改变。 生成的本机代码`compiler3/emit`是 cosmo 特定标志适用的地方。 

如果 Mochi 希望将 Mochi 编译器本身作为 APE 提供（因此用户下载一个文件），我们也可以这样做：使用以下命令构建 Go 编译器`GOOS=linux GOARCH=amd64`并使用 cosmocc 而不是 Go 链接器进行链接。 这很重要，可能是第三阶段。 

## §7 MEP-42 的开放问题

 - 我们是否将 cosmocc 工具链捆绑在 Mochi 发行版中？ 大约200MB； 不是微不足道的。 
- 我们支持cosmo作为一流目标，还是作为`--experimental-cosmo`选择加入？ 
- 我们如何处理“这个 Mochi 程序使用 fork+exec / dlopen / 网络功能 cosmo 限制”？ 记录子集。 
- 当单一的 cosmo 维护者退出时，我们的故事是什么？ 分叉或迁移。 

资料来源：
 - [Cosmopolitan Libc](https://justine.lol/cosmopolitan/)
 - [大都会第三版](https://justine.lol/cosmo3/)
 - [cosmocc 自述文件](https://github.com/jart/cosmopolitan/blob/master/tool/cosmocc/README.md)
 - [jart/cosmopolitan 版本](https://github.com/jart/cosmopolitan/releases)
 - [Cosmo Software（预构建的二进制文件）](https://cosmo.zip/)
 - [赶上 Cosmopolitan 生态系统 (Simon Willison)](https://til.simonwillison.net/cosmopolitan/ecosystem)
