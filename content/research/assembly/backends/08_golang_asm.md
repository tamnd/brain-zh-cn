---
title: "golang-asm 作为 Mochi 的代码生成后端"
description: "Go 的内部汇编器导出为库，已被 Mochi 的 vm2jit 使用。"
tags: ["native-codegen", "backends"]
weight: 80
date: 2026-05-18T18:07:50+07:00
---

## §1 出处
 - 存储库：https://github.com/twitchyliquid64/golang-asm
 - 包文档：https://pkg.go.dev/github.com/twitchyliquid64/golang-asm
 - 最新标签：v0.15.1（镜像相应上游 Go 版本的 Go 的 cmd/internal/obj/* 状态）。 
- 上游代码位于官方 Go 树中：https://go.googlesource.com/go/+/master/src/cmd/internal/obj/
 - 最初由 twitchyliquid64 (Tom Hennen) 提取，以便 Wazero 和类似的 Go 托管项目可以在没有 cgo 的情况下进行 JIT Wasm。 
- 许可证：BSD-3-Clause（Go 的许可证）。 

## §2 机制
 Go 工具链有自己的汇编器（Plan 9 谱系），由`cmd/asm`并间接通过`cmd/compile`生成目标代码。 golang-asm 供应商清理过的一部分`cmd/internal/obj`和`cmd/internal/objabi`并公开一个编程 API：您构建一个链接列表`obj.Prog`（程序步骤），将它们提供给`obj.Link`为特定架构配置的上下文（`arm64.Linkarm64`,`x86.Linkamd64`），并取回编码指令和重定位的字节缓冲区。 

您在**指令**级别进行操作：每个`obj.Prog`大致是一条带有操作数的汇编指令（`obj.Addr`）。 没有 SSA、没有寄存器分配器、没有指令选择。 调用者选择每个寄存器和每个编码。 

对于您分配的可执行代码`RWX`页面（通过`mmap`/`mprotect`在 POSIX 上，`VirtualAlloc`在 Windows 上）并复制字节。对于目标文件，您需要自己将重定位转换为 ELF/Mach-O/COFF 格式（请参阅`13_emitting_object_files.md`）。 

## §3 目标覆盖范围（2026 年 5 月）
 继承Go的汇编器后端：
 - amd64（Linux、macOS、Windows、BSD）：生产，最常使用的目标。 
-arm64（Linux、macOS、Windows）：生产。 
- 386：生产。 
- 手臂：生产。 
- ppc64le、ppc64、mips64*、s390x、riscv64、loong64、wasm：全部存在于 Go 的树中，通过分叉暴露。 

对于 **RISC-V**：是的，`objabi`golang-asm 中的包带有`R_CALLRISCV`,`R_RISCV_PCREL_ITYPE`,`R_RISCV_PCREL_STYPE`重新定位（根据 https://pkg.go.dev/github.com/twitchyliquid64/golang-asm/objabi）。 riscv64 后端存在； golang-asm 消费者如何行使它还不清楚。 

对于 **Wasm**：Go 的 wasm 后端存在，但汇编器不寻常； 不是 JIT 的实用 golang-asm 目标。 

对象格式：golang-asm 本身生成原始字节加上重定位列表。 编写 ELF/Mach-O 是调用者的工作。 

## §4 制作/语言采用状态（2026 年 5 月）
 - **Wazero** (https://github.com/tetratelabs/wazero)：使用 golang-asm 进行早期 JIT 实验； 现在有自己的引擎（Compiler引擎），具有golang-asm衍生的思想。 
- **Mochi vm2jit**：根据存储库（`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/`），Mochi 现有的 JIT 路径使用这个 fork via`lower_amd64.go`和`lower_arm64.go`。 
- 少数其他 Go 托管的 JIT 和模拟器将其用于符合人体工程学的进程内组装。 

积极的维护是零星的。 仅当贡献者推送更新时（提交发生但缓慢），分叉才会跟踪上游 Go ABI 更改。 风险在于上游Go重组`cmd/internal/obj`并折断叉子。 

许可证：BSD-3-Clause（Go 的许可证）。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：~5-10 MB 静态链接到 Mochi 二进制文件； Go Vending 处理得很干净。 
- **构建复杂性**：**纯 Go，无 cgo，无外部工具**。 这是 Go 托管编译器的独特卖点。 
- **许可证**：BSD-3-Clause，与任何内容兼容。 
- **交叉编译**：Go 的`GOOS`/`GOARCH`矩阵为我们提供了 Mochi 二进制文件的自由交叉编译，但每个目标的汇编器模块必须独立导入和运行。 
- **调试**：最少。 无 DWARF 发射。 如果需要，我们可以发出自己的调试信息。 
- **运行时启动**：零。 每个函数的编译时间为微秒。 

## §6 Mochi 适配说明
 这是后端 Mochi **已经使用**。 相关文件是：
 -`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/arch.go`（目标抽象）
 -`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/arch_amd64.go`,`arch_arm64.go`,`arch_other.go`-`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/lower_amd64.go`,`lower_arm64.go`（按拱形降低，当前在非 amd64/arm64 上存根）
 -`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/page_*.go`（每个 OS+arch 的 RWX 页面分配器）
 -`/Users/apple/github/mochilang/mochi/runtime/jit/vm2jit/compile.go`,`cache.go`对于 MEP-42 来说，问题是**是否将其保留在第一阶段或替换它**。 “保留”案例：它是入围名单中唯一纯 Go 的后端，发布于`go build`，并且已经在工作了。 “替换”情况：列出的所有其他后端（QBE、MIR、Cranelift、复制和补丁）为我们提供了更好的生成代码，同时减少了每个架构的手动编码。 

现实的第一阶段计划：**保留 golang-asm 用于 JIT，在顶部分层更高质量的 AOT 后端**`mochi build`生成独立的二进制文件。 

## §7 MEP-42 的开放问题
 - **每架构手动编码扩展性很差**：Mochi 目前有针对非 amd64/arm64 主机的存根`lower_amd64_stub.go`和`arch_other.go`。 添加RISC-V意味着手动编写RISC-V降低。 该成本随着操作集线性增长。 
- **对象文件发射**：golang-asm 为我们提供字节+重定位； 将它们变成可链接的`.o`需要编写 ELF/Mach-O/COFF 编写器（请参阅`13_emitting_object_files.md`）。 大多数项目仅使用运行时 JIT 来实现快捷方式。 
- **上游 Go 脆弱性**：`cmd/internal/obj`是正式内部的。 每个 Go 版本都有破坏分叉的风险。 缓解措施：固定到每个 Mochi 版本的经过测试的 Go 版本。 
- **第 1 阶段应该是“仅 golang-asm JIT，没有本机二进制文件”吗？** 这使 Mochi 保持纯 Go 并将 AOT 故事推迟到第 2 阶段。最简单的前进路径。 
- **代码质量**：大致相当于一次性朴素发射器（没有窥视孔，没有寄存器分配器）。 对于解释器层 JIT 来说这很好； 为了`mochi build`它远低于 Cranelift、QBE 或 LLVM。
