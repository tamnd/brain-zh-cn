---
title: "完全跳过链接器"
description: "从编译器发出独立的可执行文件，不需要外部链接器。"
tags: ["native-codegen", "linkers"]
weight: 50
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - Go内部链接器：https://github.com/golang/go/tree/master/src/cmd/link
 - Zig 自托管后端：https://ziglang.org/devlog/2025/
 - Zig 链接器源布局：https://github.com/ziglang/zig/tree/master/src/link
 - LLD 作为库 API：`lld::elf::link()`,`lld::macho::link()`,`lld::coff::link()`,`lld::wasm::link()`在 https://github.com/llvm/llvm-project/tree/main/lld/include/lld/Common
 - “大多数静态链接”Go 二进制机制（标准库中的 debug/elf、debug/macho、debug/pe 编写器）：https://pkg.go.dev/debug/elf

 作者是语言工具链作者：Go 团队（链接器上的 Russ Cox、Cherry Mui、Than McIntosh）、Zig 团队（Andrew Kelley、Jakub Konka）和 Wild 链接器维护者。 

## §2 机制/功能

 链接器是从“目标文件集”到“可执行映像”的函数。 如果您的编译器是唯一生成这些目标文件的东西，并且您控制调用约定和运行时，则可以将编译器加链接器折叠成一个直接发出最终映像的程序。 

基本动作：

 1. 编译为内存中的 IR（Mochi 中已经这样做了）`compiler3/ir`）。 
2. 使用固定内存映射预先布置部分并分配虚拟地址（x86-64 Linux 上 0x400000 处的文本是 ET_EXEC 的历史默认值）。 
3. 发出机器代码，并根据所选布局解析重定位。 由于编译器选择了布局，因此不存在未知的符号地址。 
4. 将 ELF（或 Mach-O、PE）头、段表和节表直接写入磁盘。 
5. 完成：可执行文件运行。 

Go 从 1.0 开始就这样做了。 它的内部链接器实际上并不是 bfd/lld 意义上的链接器，因为它消耗由`cmd/compile`，不是一般的 ELF 可重定位。 它直接写入 ELF、Mach-O、PE 或 Plan 9 a.out。 

Zig 的自托管后端也做同样的事情。 什么时候`zig build-exe -fno-llvm`用于 x86_64-linux 上，Zig 的自托管 x86 后端将机器代码直接发送到内存中的 ELF 缓冲区中并将其写出。 不涉及外部链接器。 

LLD 的库形式（`lld::elf::link()`和朋友）是一条中间道路：仍然是一个真正的链接器，但在进程内调用，因此没有`fork`/`exec`开销。 

## §3 平台覆盖范围（2026 年 5 月）

 Go的内部链接器涵盖：linux/{amd64,arm64,arm,386,mips,mips64,ppc64,riscv64,s390x,loong64},darwin/{amd64,arm64},windows/{amd64,arm64,386},freebsd,netbsd,openbsd,dragonfly, Solaris/illumos、plan9、aix、wasip1、js/wasm。 综合的。 

截至 2026 年 5 月，Zig 的自托管链接器：

 - ELF：x86_64、aarch64，主要是 riscv64。 Linux 上默认为自托管 x86 后端 (https://ziglang.org/devlog/2025/)。 
- Mach-O：x86_64 和 arm64。 由 Jakub Konka 维护。 可用。 
- COFF：正在进行中。 还不是 Windows 上的默认设置； 仍然使用LLD。 
- WebAssembly：有效。 

LLD-as-library 适用于所有四种格式。 Mochi 可以通过 cgo 链接到它，但维护成本和 C++ ABI 表面都很高。 

## §4 当前状态（2026 年 5 月）

 Go的内部链接器是成熟的并且是每个的默认链接器`go build`。 它是仅次于 Linux 上的系统 ld 的世界上第二大最常用的链接器，这仅仅是因为 Go 的部署量。 

Zig 0.14.0（2025 年初）使自托管 x86 后端成为 Linux x86_64 上调试模式的默认后端，这隐式依赖于自托管 ELF 编写器。 Zig 0.15.x 延续了这一趋势。 截至2026年中期，COFF仍是差距； Windows 构建仍然要经过 LLD。 

Wild (https://github.com/davidlattimore/wild) 是一个 2024-2025 年项目，旨在构建更快的 Rust 编写的 ELF 链接器。 MaskRay 的基准测试中提到，在某些工作负载上，它领先于 LLD。 它是“作为二进制的链接器”而不是“作为库的链接器”，因此它更接近模具的槽而不是Go的模式。 

LLD-as-library 由 clangd 和一些 Rust IDE 工具使用，但很少被其他编译器用作主要路径。 

## §5 Mochi 的工程成本

 跳过链接器的优点：

 - 零外部依赖。 Mochi 二进制文件成为一个完整的工具链。 
- 不`fork`/`exec`成本。 对于小型 Mochi 程序，这是编译时间的实际百分比。 
- 严格的错误消息。 链接器步骤永远不会产生“未定义的引用”`foo`" 样式错误不再与 Mochi 源相关。
 - 轻松交叉编译。 我们不受主机链接器的目标列表的约束。 

缺点：

 - 我们必须为每种格式（ELF、Mach-O、PE）编写和维护一个对象/可执行编写器。 每种格式大约有 5,000 到 10,000 行经过仔细测试的代码。 
- 我们无法链接任意 C 库（libc、OpenSSL）。 我们只能链接我们自己发出的代码。 
- 我们无法使用系统安装的共享库。 
- 矮人排放必须是我们的。 
- 我们的代码和 C 代码中没有 LTO。 

Go 可以做到这一点，因为 Go 程序默认情况下不链接到系统库（它们使用 Go 运行时自己的系统调用层，请参阅`runtime/05_no_libc_freestanding.md`）。 Mochi 处于相同的位置：vm3 是 Go 托管的，Mochi 运行时是 Mochi 定义的。 如果我们保持相同的边界，我们就可以保持相同的技巧。 

务实的妥协：发出可重定位的`.o`文件“我需要链接到 C”情况，但也有一种“独立”模式，可以一次性编写完整的可执行文件。 

## §6 Mochi 适配说明

 Mochi 可以分阶段做到这一点：

 1. 第一阶段：发射`.o`（ELF / Mach-O / COFF）通过`compiler3/emit/obj`，然后将其输出到真正的链接器。 这是安全的默认值。 
2.第二阶段：添加`compiler3/emit/image`，一个独立的可执行编写器`freestanding`模式。 该实现反映了 Go 的实现`cmd/link`减去输入对象解析部分：我们已经有了自己的 IR，我们只需要文件格式编码器。 
3. ELF是最容易先写的（文档齐全、宽容的工具）。 接下来是 Mach-O（链式修复、代码签名占位符）。 PE最难（PDB合作）。 
4.相关的Mochi文件是`compiler3/emit/`（我们添加`image_elf.go`,`image_macho.go`,`image_pe.go`） 和`runtime/vm3/program.go`（它定义了我们的字节码/IR 边界）。 

去的`debug/elf`,`debug/macho`， 和`debug/pe`包是只读的，但提供了我们可以为作者镜像的结构蓝图。 它们是标准库的一部分，我们已经间接依赖它们。 

## §7 MEP-42 的开放问题

 - 我们是否承诺在第二阶段编写我们自己的图像编写器，或者我们只是嵌入 LLD 的库形式？ 
- 如果我们独立，我们会放弃与反对者的联系吗？`.a`档案？ 或者我们是否提供一个最小的存档解析器？ 
- Go 有多少`cmd/link`我们可以直接在其BSD风格的许可证下进行改编吗？ （许可证兼容。）
 - Mochi 是否想要一个“一次构建，随处运行”的 Cosmopolitan 风格的二进制文件作为单独的目标？ 看`runtime/03_cosmopolitan_libc.md`。 

资料来源：
 - [Go cmd/链接源](https://github.com/golang/go/tree/master/src/cmd/link)
 - [Zig 2025 devlog：调试中默认自托管 x86](https://ziglang.org/devlog/2025/)
 - [Zig 0.12.0 发行说明](https://ziglang.org/download/0.12.0/release-notes.html)
 - [Zig：COFF 独立输出问题 3182](https://github.com/ziglang/zig/issues/3182)
 - [LLD通用库接口](https://github.com/llvm/llvm-project/tree/main/lld/include/lld/Common)
 - [Go debug/elf 包](https://pkg.go.dev/debug/elf)
