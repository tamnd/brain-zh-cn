---
title: "每个操作码模板 JIT 模式"
description: "Sparkplug、Liftoff、JSC Baseline 和 HotSpot 模板解释器都实例化的通用模式。 每操作本机模板、固定寄存器约定、慢速路径的存根调用、可选的内联缓存作为可修补代码区域。 这里特别考虑作为没有 cgo 的纯 Go 的工程实现。"
tags: ["native-codegen", "naive"]
weight: 60
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - HotSpot 模板解释器（Sun Microsystems，~2002+）：此模式的原始文本。 请参阅“Java HotSpot 性能引擎架构”(https://www.oracle.com/java/technologies/whitepaper.html)。 
- Erlang BEAM（Ericsson，1998+）：OTP 24+（BeamAsm，https://www.erlang.org/blog/a-first-look-at-the-jit/）中的 JIT 是模板样式，通过 asmjit 用 C++ 编写。 
- Lua/LuaJIT 2.x 解释器（Mike Pall）：解释器本身就是一个手写的汇编器，每个操作都有一个模板。 JIT 是基于跟踪的，但解释器设计是模板。 
- Sparkplug (V8, 2021)、Liftoff (V8, 2018)、JSC Baseline (Apple, ~2008)：请参阅邻居文档 01、02、05。 
- 一般文章：Anton Ertl，“高效解释器的结构和性能”JILP 5 (2003)，https://www.complang.tuwien.ac.at/papers/ertl%26gregg03jilp.pdf。 

## §2 技术/贡献

 该图案具有以下承重元素：

 1. **固定寄存器约定。** 选择 ~3-6 个被调用者保存寄存器作为“VM 寄存器”：通常是 PC、帧指针、累加器、scratch1、scratch2。 调用者保存寄存器对于模板来说是免费的，可以在单个操作中破坏。 

2. **每个操作码一个发射函数。** 每个函数都采用当前`EmitContext`和解码的操作数，并发出一个短的本机序列（通常每个操作 5-30 个字节）。 

3. **慢路径存根。** 当操作需要重量级语义（分配、类型未命中、GC 屏障）时，模板会发出单个`call slow_path_stub`到预编译函数。 存根使用相同的 VM 寄存器约定，因此它可以自由地破坏。 

4. **内联缓存槽（可选）。** 补丁站点是一些 NOP，它们在第一次执行时通过快速路径检查 + 跳转进行重写。 JSC 和 V8 大量使用它； 复制和修补和 Liftoff 则不然。 

5. **每架构后端。** 发出函数是 ISA 特定的。 代码质量工作是针对每个架构的； 框架的其余部分是共享的。 

**Pure-Go 实施概要（无 cgo）：**```go
type Emitter struct {
    buf  []byte   // mmap'd RWX region
    pos  int
    labels map[Label]int
}

func (e *Emitter) emit_load(arena_reg, dst_reg, slot int) {
    // mov dst_reg, [arena_reg + slot*8]
    e.emitREX(0, dst_reg, arena_reg)
    e.emitByte(0x8B)
    e.emitModRM(0x80, dst_reg & 7, arena_reg & 7)
    e.emitInt32(int32(slot * 8))
}
```全套 x86-64 指令编码约为纯 Go 的 3,000 LOC。 ARM64 类似（指令固定为 32 位，因此编码在某些方面更简单，而在其他方面则由于直接的怪癖而更困难）。 

对于 mmap 和 mprotect：```go
import "golang.org/x/sys/unix"

func allocExec(size int) ([]byte, error) {
    return unix.Mmap(-1, 0, size,
        unix.PROT_READ|unix.PROT_WRITE|unix.PROT_EXEC,
        unix.MAP_PRIVATE|unix.MAP_ANON)
}
```在 Apple Silicon (arm64 macOS) 上我们必须使用`MAP_JIT`加`pthread_jit_write_protect_np()`Flips 在可写和可执行之间切换。 在 Linux 上，任何理智的 W^X 规则都可以工作。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 运行时占用空间极小：发射器 + 处理程序集适合一个 ISA 的约 10K LOC。 
- 编译速度：机器代码约 10-50 MB/s。 
- 每个操作模板都可以手动调整为热路径。 
- 纯 Go 实现在运行时不需要工具链。 
- 可预测：没有 LLVM 黑盒性能悬崖。 

**失败：**
 - 交叉操作优化为零（仅限每个操作）。 
- 当 ISA 发展出新的寻址模式或指令时，手写模板就会失效。 
- IC 管理确实很难做好（原子补丁、指令缓存刷新、并发执行）。 
- 生成的代码比优化后端慢 2-5 倍。 

## §4 状态（2026 年 5 月）

 - BEAM 的 BeamAsm 是最新的生产部署（OTP 24, 2021），使用适用于 x86-64 和 arm64 的 asmjit。 这是 Erlang/Elixir 版本中的默认设置。 
- Sparkplug、JSC Baseline、Liftoff、sm-base 和 Winch 都是生产模板 JIT。 
- Pure-Go 模板 JIT 较少见。 值得注意的是：`github.com/twitchyliquid64/golang-asm`（Go 运行时内部 asm 的一个分支）和`github.com/modern-go/gls`。 两者都不是完整的 Mochi 就绪工具包。 
- Titzer 2024 (CGO) 是当前最先进的分析比较。 

## §5 Mochi 的工程成本

 Mochi 的纯 Go、无 CGO 模板 JIT：

 - 2 周：选择或分叉一个 Go x86-64 汇编器库。 Go运行时的内部`cmd/internal/obj/x86`GPL 与 Mochi 的 MIT 风格许可证不兼容； 我们可能需要一个从头开始的编码器或 golang-asm 的分支。 
- 3 周：每个操作模板发出约 100 个 Mochi 操作、x86-64 的函数。 
- 1 周：适用于 Linux、macOS、Windows 的 mmap/mprotect 管道。 
- 1 周：macOS arm64 JIT 写保护人体工程学。 
- 2 周：慢速路径存根库（通过 Go 函数指针重用 vm3 op 处理程序）。 
- 2周：烟雾测试`compiler3/corpus/`。 

总计：x86-64 模板 JIT 约 11 周。 arm64 增加了约 6 周（编码器 + 每个操作）。 

如果我们需要的话，内联缓存会再增加 4-6 周的时间。 对于 MEP-42 第 1 阶段，跳过 IC。 

## §6 Mochi 适配说明

 -`runtime/vm3/op.go`：每个Op都需要一个emit函数。 
-`runtime/vm3/cell.go`： 细胞是一个`uint64`模板加载和存储。 
-`runtime/vm3/frame.go`：三组寄存器文件规定了我们保留哪些物理寄存器。 建议的映射（x86-64 System V）：
 - R12 = 国际竞技场基地
 - R13 = 浮动竞技场底座
 - R14 = 指针竞技场底座
 - R15 = 帧指针
 - rbx = 当前 Cell 累加器
 -`runtime/vm3/arenas.go`：函数序言中的竞技场基本负载使用这些寄存器。 
-`compiler3/emit/`是发射函数的自然家园； 我们添加一个兄弟姐妹`compiler3/jit/`对于运行时。 

**Pure-Go-no-cgo 是 Mochi 的一个主要约束。** 这意味着我们不能在运行时依赖 LLVM。 模板 JIT 是天然的选择； copy-and-patch 在构建时需要 Clang，这是可以接受的。 

## §7 MEP-42 的开放问题

 - 我们是分叉 golang-asm 还是从头开始编写？ 
- 慢路径存根作为 Go 函数调用或作为预编译的本机存根？ Go ABI 可防止在没有 asm 蹦床的情况下直接调用 JIT 代码。 
- Goroutine 安全的代码生成：Mochi 运行时是 goroutine 密集型的。 代码缓存写入必须受到保护。 
- macOS arm64 JIT 权利：这需要签名二进制文件上的权利 plist。 我们是否提供预签名的二进制文件或记录解决方法？ 
- 代码缓存大小限制：我们如何限制内存增长？ 
- 分层触发：函数调用计数阈值？ 
- 每操作与超级操作模板：预熔断常见对，例如`load+add+store`？ 

## §8 参考文献

 - HotSpot 模板解释器：https://www.oracle.com/java/technologies/whitepaper.html。 
- BeamAsm（Erlang JIT）：https://www.erlang.org/blog/a-first-look-at-the-jit/。 
- LuaJIT 2.x 来源：https://github.com/LuaJIT/LuaJIT。 
- Anton Ertl，“高效口译员的结构和性能”JILP 5 (2003)：https://www.complang.tuwien.ac.at/papers/ertl%26gregg03jilp.pdf。 
- Apple，“将即时编译器移植到 Apple Silicon”(https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)。
