---
title: "直接为 Mochi 发出目标文件"
description: "从后端的原始字节写入有效的 ELF/Mach-O/COFF 需要什么。"
tags: ["native-codegen", "backends"]
weight: 130
date: 2026-05-18T18:13:12+07:00
---

## §1 出处
 - **gimli**（DWARF 读/写，Rust）：https://github.com/gimli-rs/gimli，https://crates.io/crates/gimli，当前版本 0.31.1。 
- **对象**（ELF/Mach-O/COFF 读/写、Rust）：https://github.com/gimli-rs/object。 
- **ddbug**（DWARF 可视化）：https://github.com/gimli-rs/ddbug。 
- **Go 的 debug/elf、debug/macho、debug/pe**：https://pkg.go.dev/debug/elf、https://pkg.go.dev/debug/macho、https://pkg.go.dev/debug/pe（在标准库中只读）。 
- **Go 的 debug/dwarf**：https://pkg.go.dev/debug/dwarf（只读）。 
- **golang-asm objabi 重定位**：https://pkg.go.dev/github.com/twitchyliquid64/golang-asm@v0.15.1/objabi
 - **llvm-objdump**、**llvm-readelf**、**llvm-objcopy**：用于往返检查的标准 LLVM 实用程序。 
- **系统 V ABI ELF 规范**：https://refspecs.linuxfoundation.org/elf/elf.pdf
 - **Mach-O 参考（苹果）**：https://github.com/aidansteele/osx-abi-macho-file-format-reference
 - **PE/COFF 规范 (Microsoft)**：https://learn.microsoft.com/en-us/windows/win32/debug/pe-format

 ## §2 机制
 本机后端（golang-asm、MIR、复制和补丁等）生成：
 1. 包含机器代码的字节缓冲区（`.text`）。 
2. 可选`.data`,`.rodata`,`.bss`字节缓冲区。 
3.**符号**列表（函数入口点、全局变量）。 
4. **重定位**列表（位于按名称引用符号并需要修补最终地址的缓冲区中）。 

将它们转换为可链接的目标文件需要：
 - 写入容器的标头（ELF Ehdr+Phdr+Shdr、Mach-O mach_header+load_commands、COFF 标头）。 
- 建立一个字符串表（`.strtab`,`.shstrtab`）。 
- 建立符号表（`.symtab`、COFF 符号表、Mach-O nlist）。 
- 以容器的特定格式对每个重定位进行编码（ELF Rela 条目、Mach-O 分散重定位、COFF 重定位表）。 
- 对节表条目进行编码，具有正确的对齐方式、文件偏移量、虚拟地址。 
- 对于调试信息，发出`.debug_info`,`.debug_abbrev`,`.debug_line`,`.debug_str`,`.debug_ranges`（矮人 5：`.debug_line_str`,`.debug_loclists`,`.debug_rnglists`）。 

这是**机械上简单但大量的代码**。 一个最小的 ELF 编写器可以容纳大约 500 行； 包含所有部分、DWARF 5 和 eBPF 的 BTF 的生产质量编写器约为 10k 行。 

## §3 目标覆盖范围（2026 年 5 月）
 我们正在选择格式，而不是架构：
 - **ELF**：Linux、FreeBSD、OpenBSD、NetBSD、illumos、Solaris。 
- **Mach-O**：macOS、iOS、tvOS、watchOS、visionOS。 
- **PE/COFF**：Windows。 
- **Wasm**：Wasmtime`.cwasm`和标准`.wasm`模块格式。 

对于每个重定位类型，您都必须支持后端发出的每种重定位类型。 对于 x86_64 SysV ELF 来说，大约有 30 个 reloc 类型； 对于 AArch64 Mach-O，约为 20； 对于 RISC-V，它约为 50（由于其指令编码，RISC-V 有许多小的重定位形式）。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **gimli + object**：事实上的 Rust 解决方案； 起重机使用`cranelift-object`crate，由 Bjorn3 的 cg_clif 提供，由 Wasmtime 提供`.cwasm`， 经过`wasm-tools`， 经过`bpf-linker`，作者：Inko，作者：Roc。 
- **Go 的 debug/* 系列**：只读。 标准库中没有一流的对象编写器。 Go 工具链有自己的内部编写者`cmd/link/internal/{ld,elf,macho,pe,wasm}`，不暴露。 
- **mholt/archiver** 和各种社区 ELF 构建器存在，但都不是生产级的。 
- **C++ LLVM API**：`llvm::MCObjectWriter`是规范的参考文献，也是最完整的作者。 
- **Zig 的 std.elf、std.macho、std.coff**：读写，由 Zig 的自托管链接器工作 (https://ziglang.org/devlog/2025/) 使用，日益成熟。 

许可情况：gimli/object 为 MIT/Apache，debug/* 为 BSD-3-Clause，LLVM MCO 为 Apache 2.0 LLVM-Exception。 

## §5 Mochi 的工程成本
 Go 托管的 Mochi 的两种集成路径：

 **路径A：用Go编写我们自己的对象编写器。**
 - 优点：纯 Go，没有 cgo，没有 Rust 工具链。 完全控制我们排放的内容。 
- 缺点：真正的工作。 带有 DWARF 行表的最小可行 Mochi ELF+Mach-O+COFF 编写器大约有 3000-5000 行 Go。 再添加约 2000 个以获得完整的 DWARF 类型信息。 按格式相乘。 最初的实现可能会大量抄袭 Go 的内部`cmd/link`（BSD 许可，公共源）。 
- 现有的 Mochi 文件将加入：一个新的`compiler3/object/`包裹; 将消耗由产生的字节`runtime/jit/vm2jit/`或一个新的`runtime/jit/copyandpatch/`。 

**路径B：shell out到系统工具。**
 - 发出汇编文本（`.s`), 调用`as`和`ld`。 
- 优点：零新代码。 通过系统工具链实现跨平台。 
- 缺点：需要`binutils`或者`cctools`或 MSVC 的`ml64.exe`安装。 我们放弃对调试信息质量和精确部分布局的控制。 

**路径 C：通过 Rust 子进程或 staticlib 使用cranelift-object。**
 - 优点：生产级输出，跨架构经过充分测试。 
- 缺点：cgo 或子流程； 与直接采用Cranelift相同的摩擦力。 

对于第一阶段，**路径 B（退出）**几乎肯定是正确的。 我们与 QBE（它已经发出汇编）或 C-as-target（它发出 C）配对。 系统工具链处理目标文件。 

## §6 Mochi 适配说明
 字节和重定位接口反映了什么`runtime/jit/vm2jit/lower_*.go`已经生成了（golang-asm 给了我们一个`[]byte`加一个`[]obj.Reloc`）。 如今，这些字节通过页面分配器直接进入 RWX 内存（`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/page_*.go`）。 对于 AOT，我们会将它们路由到一个新的`compiler3/object/`编写 ELF 或 Mach-O 的软件包。 

第 1 阶段的最小有用步骤：添加`compiler3/object/elf.go`那写着`.text + .symtab + .strtab + .rela.text`，没有调试信息。 大约 300 行，可解锁 Linux x86_64+arm64+riscv64 二进制文件。 Mach-O 和 PE 遵循相同的模板。 

对于 DWARF 来说，最便宜的途径是排放最少的`.debug_line`条目（每个 Mochi 指令一个源映射）并跳过`.debug_info`完全。`gdb`和`lldb`将为我们提供有关崩溃的 file:line 信息，而无需进行类型感知变量检查。 去吧`debug/dwarf`包可以帮助我们通过读回输出来验证输出。 

## §7 MEP-42 的开放问题
 - **纯 Go 对象编写器与系统链接器？** 系统链接器路线的代码明显更少，并且可以说更正确。 纯 Go 路线保留了 Mochi 的“单一二进制，无依赖”特性。 
- **DWARF 工作预算**：包含类型信息的完整 DWARF 5 需要数月的工作； 最小的`.debug_line`是天。 我们在哪里着陆？ 
- **静态与动态链接**：将 vm3 运行时嵌入为静态库的 Mochi 二进制文件是最简单的。 动态链接`libmochi.so`对于工具来说更好，但这是一个单独的问题。 
- **macOS 代码签名**：Apple Silicon 上的 Mach-O 要求对每个二进制文件进行代码签名（或至少进行临时签名）。 我们的对象编写器必须临时签名或移交给`codesign`。 
- **Windows PE 特性**：PE 需要正确的子系统、特征、数据基础/代码字段以及任何 DLL 导入的延迟加载导入表。 比 ELF 更不宽容。 
- **推荐排序**：第一阶段`cc`（路径B）。 如果减少依赖性值得代码投资，则第 2 阶段会考虑路径 A。
