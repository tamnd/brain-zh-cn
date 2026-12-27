---
title: "代码视图和 PDB"
description: "Microsoft 的本机调试格式、sidecar PDB 文件以及在 Linux 上生成该文件的痛苦。"
tags: ["native-codegen", "debug"]
weight: 20
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - LLVM PDB 格式文档：https://llvm.org/docs/PDB/index.html
 - llvm-pdbutil 参考：https://llvm.org/docs/CommandGuide/llvm-pdbutil.html
 - Reid Kleckner (Google)，“CodeView，LLVM 中的 MS 调试信息格式”(2016)：https://llvm.org/devmtg/2016-11/Slides/Kleckner-CodeViewInLLVM.pdf
 - Microsoft cvinfo.h（CodeView 记录定义）：https://github.com/microsoft/microsoft-pdb（来自 Microsoft 的规范参考转储，最后发布于 2017 年，仍然具有权威性）
 - 格式归 Microsoft 所有并部分开放。 “MS-PDB”规范从未正式发布； LLVM 团队进行了足够的逆向工程，以产生一个完整的编写器。 

## §2 机制/功能

 三个不同的概念被混淆：

 MSF（多流格式）是容器，一种古老的微软文件格式，以固定大小的块存储N个独立的字节流。 PDB 文件是具有一组特定流的 MSF 文件。 

PDB（程序数据库）定义了 MSF 中的命名流：PDB 信息流（版本控制、GUID、年龄）、TPI 流（类型信息）、IPI 流（id 信息，在较新的工具链中分离）、DBI 流（每个模块信息）、公共符号流、全局符号流、节贡献流以及每个编译单元的一个模块信息流。 

CodeView 是 TPI、IPI 和每个模块流内的类型记录和符号记录的编码。 CodeView 可以追溯到 Microsoft 的 Win32 之前的调试器格式。 CodeView 记录描述类型（结构、联合、枚举、类、函数签名）、符号（局部变量、参数、公共符号、内联框架）和行表。 

当 MSVC 或 clang-cl 编译`.c`/`.cpp`文件与`/Zi`，编译器将 CodeView 记录发送到结果中`.obj`文件（在`.debug⟦PROTECT_0⟧T`部分）。 当链接器（`link.exe`或者`lld-link`）运行时，它会合并所有每个对象的 CodeView 记录，通过哈希删除重复类型，并将结果写入单独的`.pdb`文件引用自`.exe`通过 PE 调试目录条目。 

调试器（Windows 上的 WinDbg、Visual Studio、lldb）打开`.exe`或者`.dll`，沿着调试目录到达 PDB，打开 PDB，并使用其符号流将 PC 映射到源并枚举局部变量。 

## §3 平台覆盖范围（2026 年 5 月）

 生产PDB：

 - Windows 本机：MSVC`cl /Zi`+`link /DEBUG`, clang-cl + lld-link。 完全支持。 
- Linux/macOS 交叉：clang 加上 lld-link 可以从 Linux 主机生成带有 PDB 的 PE 二进制文件。 Windows 目标上的 Rust 在交叉编译时使用此路径。 
- Go：生成嵌入 DWARF 的 PE 二进制文件，而不是 PDB。 WinDbg 和 Visual Studio 无法原生调试 Go 二进制文件； 你使用德尔夫。 

消费PDB：

 - Windows：WinDbg、Visual Studio、Visual Studio Code C++ 扩展，全部本机且功能完整。 
- Linux/macOS：lldb 通过 LLVM 对 PDB 读取支持有限`PDB`图书馆。 gdb 不读取 PDB。 
- llvm-pdbutil 可在 Linux 上进行低级转储/检查，但无法执行“向我显示此 PC 上的本地文件”，因为`pretty`子命令依赖于Windows DIA SDK，不支持跨平台。 

## §4 当前状态（2026 年 5 月）

 LLVM 22（2026 年初发布）和正在开发的 LLVM 23 继续增量 PDB 工作。 根据 Reid Kleckner 的演讲，从 LLVM 7 (2018) 左右开始，LLVM PDB writer 就被认为是功能完整的。 它是 Windows 上 clang-cl、lld-link 和 Rust 的动力。 

Microsoft 自己的工具链（Visual Studio 2022 17.13 中的 MSVC 17.13，2025 年 5 月）仍然是 PDB 生产的黄金标准。 MSVC PDB 输出与 LLVM 的输出逐位不同，但对于调试器来说在语义上是等效的。 

生产用户：

 - Windows 上的每个 C/C++ 开发人员都会生成 PDB。 
- Windows 上的 Rust 生成 PDB（基于 LLVM）。 
- Chromium for Windows 生成 PDB，并上传到 Microsoft 的公共符号服务器。 
- Go 不生成 PDB（它使用嵌入在 PE 中的 DWARF，这种情况很少见但有效）。 

“Linux 上的 PDB”问题：在 Linux 上读取 PDB 的工具不完整。 llvm-pdbutil 的`dump`可以工作，但您无法使用 lldb 运行 WinDbg 的“单步执行此 Linux 构建的 Windows 二进制文件并查看本地文件”。 需要此功能的人将构建版本运送到 Windows 计算机上。 

## §5 Mochi 的工程成本

 如果 Mochi 面向 Windows，并且我们希望 Windows 用户能够在 WinDbg 或 Visual Studio 中调试 Mochi 生成的二进制文件，则我们必须生成 PDB。 费用：

 - 格式并不简单。 LLVM 的 PDB 编写器大约有 30,000 行 C++ 代码。 我们不想在 Go 中重新实现它。 
- 两个实用的选择：
 - 贝壳到`lld-link`与我们的`.o`包含 CodeView 记录的文件； lld-link 写入 PDB。 我们必须在我们的`.o`s。 
- 完全跳过 PDB 并在 PE 二进制文件中发出 DWARF，就像 Go 那样。 这适用于 gdb 和 lldb，但不适用于 WinDbg/Visual Studio。 
- 许可证：LLVM 的代码是 Apache-2 + LLVM 例外，因此我们可以分叉/移植编写器。 Microsoft 的 cvinfo.h 是根据许可证发布的，该许可证有效地允许重用以实现兼容性。 
- 跨主机：lld-link 到处运行。 所以如果 Mochi 在中发出 CodeView`.o`s 和 shell 到 lld-link，我们可以从 Linux 构建主机生成 PDB。 

对于 Mochi Phase 1，建议是“在 PE 中发出 DWARF，就像 Go 那样”。 Windows 上的大多数 Mochi 用户将使用更喜欢 DWARF 的 VS Code / Delve 风格的工具。 如果有需求，我们稍后添加 PDB。 

## §6 Mochi 适配说明

 Mochi-on-Windows 调试路径：

 1. 第 1 阶段：在我们的 PE COFF 目标文件中发出 DWARF（在`.debug_info`,`.debug_line`等部分）。 lld-link 或 gnu-ld 可以保留它们。 
2. 第一阶段：无 PDB。 记录 Windows 上的 Mochi 二进制文件可以使用 gdb 和 lldb 进行调试，但不能使用 WinDbg 进行调试。 
3. 第 2 阶段：添加 CodeView 发射器（`compiler3/emit/codeview`）写的是`.debug⟦PROTECT_1⟧T`我们的部分`.o`文件。 然后`lld-link /DEBUG`生成 PDB。 
4. 第二阶段：船舶`lld-link`作为 Mochi-Windows 工具链的一部分（或检测用户的`lld-link`安装）。 
5.相关Mochi文件：新增`compiler3/emit/pe`对于 PE 作家来说，搭配`compiler3/emit/codeview`供记录。 

Microsoft PDB GitHub 存储库 (https://github.com/microsoft/microsoft-pdb) 和 LLVM 文档是我们的主要参考。 微软的存储库很稀疏，但包含规范的结构定义。 

## §7 MEP-42 的开放问题

 - Windows 上的第 1 阶段默认设置：仅 DWARF，无 PDB？ 我的建议：是的。 
- 第 2 阶段：我们自己实现 PDB（大型工程赌注）还是通过 lld-link 子进程实现供应商 LLVM 的编写器？ 
- 我们是否支持符号服务器上传（Microsoft 公共符号服务器模式）？ 可能不在范围内。 
- 我们是否测试 CI 中的调试器兼容性？ 至少在 Windows 上使用 lldb 实现基本的行表覆盖。 

资料来源：
 - [LLVM PDB 文件格式文档](https://llvm.org/docs/PDB/index.html)
 - [llvm-pdbutil 命令指南](https://llvm.org/docs/CommandGuide/llvm-pdbutil.html)
 - [Reid Kleckner，“LLVM 中的 CodeView”（2016 年 LLVM 开发会议）](https://llvm.org/devmtg/2016-11/Slides/Kleckner-CodeViewInLLVM.pdf)
 - [Microsoft PDB GitHub 存储库](https://github.com/microsoft/microsoft-pdb)
 - [llvm-pdbutil 的 Ubuntu 手册页](https://manpages.ubuntu.com/manpages/jammy/man1/llvm-pdbutil-13.1.html)
