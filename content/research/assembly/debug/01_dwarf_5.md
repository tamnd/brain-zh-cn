---
title: "DWARF 5（以及 DWARF 6 草案）"
description: "跨平台二进制调试格式、其当前标准以及下一版本的发展方向。"
tags: ["native-codegen", "debug"]
weight: 10
date: 2026-05-18T18:11:03+07:00
---

## §1 出处

 - 标准机构：DWARF 标准委员会（自 2007 年独立），https://dwarfstd.org/
 - DWARF 5 规范 (PDF)：https://dwarfstd.org/doc/DWARF5.pdf
 - DWARF 5 新闻稿（2017 年 2 月）：https://dwarfstd.org/dwarf5-press-release.html
 - DWARF 6 工作草案（2025 年 5 月快照）：https://snapshots.sourceware.org/dwarfstd/dwarf-spec/2025-05-05_22-29_1746484141/dwarf6-20250505-2228.pdf
 - 勘误表：https://dwarfstd.org/dwarf5std.html
 - Go 阅读器：https://pkg.go.dev/debug/dwarf

 该委员会包括来自 Google、Apple、Intel、NVIDIA、AMD、ARM、Sony、IBM、Red Hat、SUSE 以及 LLVM 和 GCC 项目的代表。 

## §2 机制/功能

 DWARF 是一种二进制格式，用于向调试器描述编译后的程序：源文件、类型、变量、行号映射、调用框架布局、宏定义以及（在 DWARF 5 中）用于分割调试信息的单元哈希。 

DWARF 调试映像是部分的集合，每个部分都有一个`.debug_*`姓名：

-`.debug_info`包含 DIE（调试信息条目），即类型、范围、变量、函数的递归树。 每个DIE都有一个标签（TAG_subprogram、TAG_variable等）和属性/值对。 
-`.debug_abbrev`包含压缩每个 DIE 属性布局的缩写表。 
-`.debug_str`是DIE引用的字符串池。 
-`.debug_str_offsets`是一个间接表 (DWARF 5)。 
-`.debug_line`是一个字节码程序，执行时会发出源代码行到 PC 的映射。 
-`.debug_line_str`是行程序字符串池 (DWARF 5)。 
-`.debug_loclists`（替换`.debug_loc`） 和`.debug_rnglists`（替换`.debug_ranges`）以更紧凑、无需重定位的方式描述位置列表和地址范围列表。 
-`.debug_addr`是一个地址池（DWARF 5；支持拆分DWARF）。 
-`.debug_names`是加速查找表（DWARF 5；替换`.debug_pubnames`和`.debug_pubtypes`）。 
-`.debug_macro`（矮人 5；取代`.debug_macinfo`) 是宏定义流。 
-`.debug_frame`描述调用帧展开信息。 

调试器读取`.debug_info`，查找包含当前 PC 的函数，遍历 DIE 以查找局部变量，读取行程序以将 PC 映射到源位置，并查阅 loclists 以查找每个变量所在的位置（寄存器、堆栈偏移量、计算表达式）。 

DWARF 5 的 split-DWARF 功能允许重型 DIE 居住在单独的空间中`.dwo`文件或 DWARF 包中（`.dwp`），因此可执行文件仍然很小。 这`.gdb_index`（或矮人 5`.debug_names`) 提供 O(1) 符号查找，因此调试器不会解析整个 DIE 树。 

## §3 平台覆盖范围（2026 年 5 月）

 DWARF 是以下设备的本机调试格式：

 - Linux（在ELF中`.debug_*`可执行文件的部分，或作为单独的`.debug`文件通过`eu-strip --strip-debug --reloc-debug-sections`）。 
- FreeBSD、NetBSD、OpenBSD、illumos、Solaris。 
- macOS (Mach-O)，但有一点不同：DWARF 生活在 sidecar 中`.dSYM`捆 （`MyApp.dSYM/Contents/Resources/DWARF/MyApp`) 产生于`dsymutil`来自可重定位中的每个对象 DWARF`.o`文件。 链接器输出二进制文件通常仅包含存根。 
- WebAssembly，通过供应商扩展（Chrome 的 C/C++ DevTools 支持扩展读取嵌入在中的 DWARF`.wasm`; 看`debug/03_source_maps_wasm.md`）。 
- iOS、Android、嵌入式 Linux：与其父操作系统相同。 

DWARF 在 Windows 上不用于 MSVC 构建的二进制文件（使用 CodeView/PDB；请参阅`debug/02_codeview_pdb.md`）。 Windows 上的 Clang 可以在 PE COFF 部分中发出 DWARF，MinGW 下的 GCC 默认情况下会这样做，但除 gdb/lldb 之外的调试器通常无法读取它。 

## §4 当前状态（2026 年 5 月）

 DWARF 5 是当前发布的标准（自 2017 年 2 月起）。 它得到以下机构的全力支持：

 - GCC：自 GCC 11 (2021) 起默认。 
- Clang/LLVM：自 LLVM 16 (2023) 起默认。 
- gdb：从 gdb 10 开始完全支持读取。 
- lldb：通篇阅读支持。 
- Rust：默认发出 DWARF 5`-Cdebuginfo=2`。 
- Go：Go 运行时在内部提供了自己的 DWARF 发射器`cmd/link`并生成带有选定 DWARF 5 扩展的 DWARF 4。 

DWARF 6 是一个工作草案（2025 年 5 月快照是最新的公开 PDF）。 它是增量的：大多数 DWARF 2 及以上结构保持不变，有一些紧凑地被取代。 值得注意的添加包括分离的语言和语言版本属性（DW_AT_language_name + DW_AT_language_version，每个问题 210419.1）和编辑清理。 截至 2026 年 5 月，DWARF 6 尚无确定的发布日期。 

该委员会仍然活跃。 LLVM 的异构调试扩展 (https://llvm.org/docs/AMDGPUDwarfExtensionsForHeterogeneousDebugging.html) 为 GPU 和加速器调试信息提出了单独的路径，旨在向后兼容 DWARF 5。 

## §5 Mochi 的工程成本

 DWARF 是正确的跨平台调试格式，因为我们免费获得 gdb、lldb、perf 和大多数分析器。 费用：

 - 编码很复杂。 我们必须为缩写表、DIE 树、行程序（一个小字节码）和调用帧信息实现一个发射器。 
- Go的标准库有`debug/dwarf`（只读）。 写入端位于`cmd/link/internal/ld/dwarf.go`; 它是 BSD 许可的 Go 代码，我们可以研究或部分改编。 
- macOS 需要 dSYM 工作流程。 我们必须教导`mochi build`要么运行`dsymutil`（系统工具）或我们自己发出 dSYM。 
- DWARF 5 是正确的目标级别。 DWARF 4 较旧，但支持更多工具； DWARF 5 的分裂 DWARF 和`.debug_names`是可有可无的，我们可以推迟。 
- 行程序（PC 到源映射）是 Mochi 在第一阶段严格需要的唯一调试信息。类型信息、变量位置和展开表是第二阶段。 

发出 DWARF 的编译时成本是真实存在的（对于具有完整类型信息的未优化调试版本，占总编译时间的 10% 到 30%）。 麻糬的`--release`模式可以完全省略 DWARF。 

## §6 Mochi 适配说明

 麻吉之路：

 1. 第一阶段：发射`.debug_line`仅有的。 这提供了带有源文件名和行号的堆栈跟踪，这是大多数用户所需要的。 
2.第二阶段：添加`.debug_info`,`.debug_abbrev`,`.debug_str`带有类型和变量信息。 现在 gdb/lldb 可以显示当地人了。 
3.第三阶段：分裂DWARF（`.dwo`和`.dwp`）对于大型程序。 
4. macOS：集成`dsymutil`（子过程）生产`.dSYM`来自我们的对象级 DWARF 的捆绑包。 
5.相关Mochi文件：新增`compiler3/emit/dwarf`包裹。 IR 已经在`compiler3/ir`携带我们可以映射的源位置信息。 
6. 麻糬`diagnostic`包已经有源位置类型； 我们将它们重新用作 DWARF 行程序输入。 

我们不需要 cgo 来进行 DWARF 发射。 它是纯字节序列化。 去的`encoding/binary`和`bytes.Buffer`就足够了。 

## §7 MEP-42 的开放问题

 - 我们的目标是 DWARF 4（最大工具兼容性）还是 DWARF 5（更新、更小、兼容性稍差）？ 推荐：矮人5。 
- 我们是否在第一阶段发出 Mochi 类型的类型信息？ 还是只有行号？ 建议：仅在第一阶段建设线路。 
- 我们如何在 DWARF 中表示 Mochi 的泛型和联合类型？ 可能是 DW_TAG_typedef 链加上 DW_TAG_variant_part （DWARF 支持标记联合）。 
- macOS dSYM：我们总是发出它，还是仅在`--debug`？ 可能总是发出，因为发布版本可以完全省略 DWARF（如果他们愿意）。 

资料来源：
 - [DWARF 标准委员会主页](https://dwarfstd.org/)
 - [DWARF 5 规范 PDF](https://dwarfstd.org/doc/DWARF5.pdf)
 - [DWARF 5 新闻稿](https://dwarfstd.org/dwarf5-press-release.html)
 - [DWARF 6 工作草案（2025 年 5 月）](https://snapshots.sourceware.org/dwarfstd/dwarf-spec/2025-05-05_22-29_1746484141/dwarf6-20250505-2228.pdf)
 - [Go debug/dwarf 包](https://pkg.go.dev/debug/dwarf)
 - [LLVM DWARF 异构调试扩展](https://llvm.org/docs/AMDGPUDwarfExtensionsForHeterogeneousDebugging.html)
