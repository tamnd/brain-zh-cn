---
title: "复制和补丁编译"
description: "模板驱动的代码生成，在构建时收集预编译的操作码片段，并在运行时通过重定位补丁将它们拼接到本机代码中。 没有 IR、没有寄存器分配器、没有指令选择器。 CPython 3.13+ 技术已投入生产。"
tags: ["native-codegen", "naive"]
weight: 30
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - 作者：Haoran Xu 和 Fredrik Kjolstad（斯坦福大学）。 
- 地点：PLDI 2021，“复制和补丁编译：高级语言和字节码的快速编译算法”。 
- 规范 PDF：https://fredrikbk.com/publications/copy-and-patch.pdf。 
- ACM DOI：10.1145/3485513。 
- 生产部署：CPython 3.13 JIT（Brandt Bucher，2024 年 9 月至 10 月）。 
- PEP 744：https://peps.python.org/pep-0744/。 
- Python 3.13 发行说明：https://docs.python.org/3/whatsnew/3.13.html。 
- LWN 文章“向 CPython 添加 JIT 编译器”(https://lwn.net/Articles/977855/)。 
- 作者的主页和实验室页面：https://fredrikbk.com/、https://kjolstad.io/。 

## §2 技术/贡献

 系统分为**构建时间**（编译语言运行时）和**运行时**（JIT 运行时）。 

**构建时间：**
 1. 对于字节码中的每个操作码，编写一个实现其语义的 C 函数。 使用占位符（“洞”）来表示编译时已知的值，例如跳转目标、立即数和继续指针。 
2. 使用 Clang/LLVM 在 -O2 或 -O3 处编译每个此类函数，生成带有重定位条目的 ELF/Mach-O 目标文件。 
3. 运行一个 Python 脚本来解析目标文件，将每个函数的主体提取为原始字节（“模板”），并将重定位条目记录为这些字节中的“洞”位置。 
4. 发出一个巨大的 C 模板数组，每对（操作码、签名）一个条目。 

**运行时间：**
 1. 遍历输入字节码。 
2. 对于每个操作，查找模板，分配可执行内存，`memcpy`将模板字节放入缓冲区（“复制”步骤）。 
3. 对于模板中的每个孔，将运行时已知的值写入字节偏移量（“修补”步骤）。 补丁统一处理绝对地址、PC 相对偏移量和立即数。 
4. 标记缓冲区可执行并跳转。 

**补丁程序的伪代码：**```c
void emit(Op op, Operands ops, uint8_t **pc_out) {
    Stencil *s = stencils[op];
    uint8_t *dst = *pc_out;
    memcpy(dst, s->bytes, s->size);
    for (Hole *h = s->holes; h != NULL; h = h->next) {
        uint64_t value = resolve(h, ops, dst, pc_out);
        switch (h->kind) {
        case R_X86_64_64:      *(uint64_t*)(dst + h->offset) = value; break;
        case R_X86_64_PC32:    *(int32_t*)(dst + h->offset) = (int32_t)(value - (uint64_t)(dst + h->offset + 4)); break;
        case R_X86_64_PLT32:   /* same as PC32 for our purposes */ break;
        }
    }
    *pc_out += s->size;
}
```明显**不存在**：没有 IR、没有 SSA、没有寄存器分配器、没有指令选择器、没有窥视孔通道。 LLVM 优化器在构建时在每个模板上独立运行一次。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 编译时间比 LLVM 快大约 100 倍，因为运行时工作只是 memcpy + 一些存储。 
- 生成的代码大约比 LLVM -O2 慢 2 倍，但比 switch-dispatch 解释器快约 5 倍。 
- 修补程序很小（~100 LOC C，~1000 LOC Python 用于模板提取）。 所有的复杂性都集中在 LLVM 中，在构建时使用一次。 
- 模板可以通过重新运行 Clang 来重新生成，因此质量会随着 LLVM 的作用而变化。 随着时间的推移免费改进。 
- 易于交叉编译：只需运行 Clang 即可获得目标三元组。 

**失败：**
 - 跨模板的寄存器分配为零。 每个模板在其构建时编译时都会破坏一组固定的寄存器。 
- 无法跨操作码进行常量折叠。 
- 模板二进制文件是特定于平台的； 您为每个（操作系统、ISA、ABI）元组提供一组模板。 
- Bug 类：Clang 模板输出和 JIT 运行时之间的 ABI 不匹配是出了名的难以调试。 

编译时配置：O(n_bytecodes)，常量非常小。 CPython 的测量速度比 LLVM 快约 10 倍，比第 2 层微操作解释器快约 2-9%。 

## §4 状态（2026 年 5 月）

 - **CPython 3.13（2024 年 10 月）** 提供了一个选择加入的复制和补丁 JIT (`--enable-experimental-jit`）。 布兰特·布赫（Brandt Bucher）领导着港口。 性能：从 3.13 开始，比 Tier-2 解释器提高 2-9%，预计在 3.14 和 3.15 中会有改进。 
- Microsoft 在 2025 年初解雇了 Faster CPython 团队的大部分成员，但 Bucher 和其他几位成员仍在继续这项工作。 
- 后续学术路线包括 Bansal 等人的“黑盒子例程的轻量级和局部感知组合”（PLDI 2025，https://dl.acm.org/doi/10.1145/3729292），它将模板思想推广到库组合。 
- 研究吸收：该技术在编译器课程中教授，并催生了多个论文项目。 
- 警告：CPython JIT 仍然只有约 1000 行复杂的 Python 构建时工具加上约 100 行 C 运行时。 因此，该技术在生产中仍然非常简单。 

## §5 Mochi 的工程成本

 Mochi 复制和修补实现将包括：

 1. **构建时模板提取器**（Python 或 Go 脚本，~500-1500 LOC）：
 - 每一个 C 函数`vm3.Op`，手写或生成`runtime/vm3/op.go`。 
- 用 Clang 编译每个`-O2 -fno-asynchronous-unwind-tables -fno-jump-tables`。 
- 解析结果`.o`文件使用`debug/elf`或者`debug/macho`来自 Go stdlib，运行时没有 Clang 依赖。 
- 发出生成的 Go 文件`var stencils = [...]Stencil{...}`。 

2. **运行时修补程序**（Go，~200 LOC）：
 - 分配一个 mmap 的可执行区域（使用`golang.org/x/sys/unix`+`syscall.Mprotect`）。 
- 实施`copy()`和`patch()`首先针对 x86-64（重定位 R_X86_64_64、R_X86_64_PC32、R_X86_64_PLT32）。 
- 添加arm64（R_AARCH64_ADR_PREL_PG_HI21、R_AARCH64_ADD_ABS_LO12_NC、R_AARCH64_CALL26）作为第2阶段。 

3. **Compiler3 驱动程序**（~300 LOC）：
 - 步行`compiler3/ir/`，每个 IR 操作发出一个模板。 
- 在修补之前通过标签传递解决跳转目标。 

预计总工作量：x86-64 macOS+linux 端到端需要 6-10 周。 arm64 又增加了 2-3 周。 

值得注意的是，这完全符合“天真但正确”：我们免费获得 LLVM 质量的操作码体，其运行时本质上是`memcpy + store`。 

## §6 Mochi 适配说明

 -`runtime/vm3/op.go`枚举 100 多个 Mochi 操作码。 每个都有一个 C 模板函数。 
-`runtime/vm3/cell.go`定义 8 字节句柄 Cell。 C 模板操纵单元形状`uint64_t`价值观。 
-`runtime/vm3/arenas.go`定义了 12 个类型的区域。 模板序言从固定寄存器槽加载 arena 基指针（例如，R13 = int-arena 基，R14 = string-arena 基）。 
-`compiler3/emit/`成为运行时修补程序。 构建时模板集位于新的`compiler3/stencils/`包裹。 
- 三库寄存器文件`runtime/vm3/frame.go`映射到模板 ABI 中的固定被调用者保存寄存器。 这是承重设计决定的。 

Mochi 的关键简化：我们已经有了一个类型化的字节码。 CPython 必须将无类型值放入 LLVM。 麻糬可以有一个`stencil_add_int_int`不同于`stencil_add_int_float`，消除运行时类型测试。 

## §7 MEP-42 的开放问题

 - 我们是手写 C 模板函数，还是从 DSL 自动生成它们？ 
- 我们如何测试构建时 Clang 和运行时修补程序在 ABI 上是否一致？ 针对 vm3 解释器的差异测试是必须的。 
- 模板大小预算：代码缓存压力在什么时候占主导地位？ 
- 多操作融合：我们可以像 Erlang BEAM 传送超级指令那样为常见对（例如加载+添加）传送预融合模板吗？ 
- 跨平台模板：我们是否为每个（操作系统、ISA）元组提供一组模板，还是在第一次使用每个平台时延迟编译它们？ 
- 重定位种类：最小集合是`64`,`PC32`,`PLT32`对于 x86-64。 我们是否想要支持从模板调用共享库的 GOT 重定位？ 

## §8 参考文献

 - 徐浩然、Fredrik Kjolstad，“复制和补丁编译”，PLDI 2021。PDF：https://fredrikbk.com/publications/copy-and-patch.pdf。 
- PEP 744（CPython JIT）：https://peps.python.org/pep-0744/。 
- Python 3.13 发行说明：https://docs.python.org/3/whatsnew/3.13.html。 
- LWN，“向 CPython 添加 JIT 编译器”：https://lwn.net/Articles/977855/。 
- LWN，“Python JIT 的跟进”：https://lwn.net/Articles/1029307/。 
- Bansal 等人，“黑盒子例程的轻量级和局部感知组合”，PLDI 2025：https://dl.acm.org/doi/10.1145/3729292。
