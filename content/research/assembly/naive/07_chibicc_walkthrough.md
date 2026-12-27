---
title: "chibicc：作为 Mochi 后端参考的最小 C 编译器"
description: "Rui Ueyama 的 ~10k LOC C 编译器直接从递归下降解析器发出 x86-64 GAS 程序集。 最清晰的单通道代码生成管道示例，可生成正确的代码，无需 IR、SSA、寄存器分配器。 MEP-42 的“简单 AOT”通行证的正确教育模板。"
tags: ["native-codegen", "naive"]
weight: 70
date: 2026-05-18T18:07:50+07:00
---

## §1 出处

 - 作者：Rui Ueyama（Google，8cc 的前作者和当前的 LLVM lld 链接器）。 
- 存储库：https://github.com/rui314/chibicc。 
- 配套书籍：“Compiler Book”（日语），https://www.sigbus.info/compilerbook（英文翻译待定）。 
- 许可证：麻省理工学院。 
- 状态：大多数 C11 功能完整； 截至 2025 年，约 11.6k GitHub star，约 1k 分叉。 
- 自托管：chibicc 自行编译，加上 Git、SQLite 和 libpng 等实际程序，其测试套件已通过。 

## §2 技术/贡献

 管道是最具可读性的规范实现：```
tokenize.c       -> tokens
preprocess.c     -> macro-expanded tokens
parse.c          -> typed AST (recursive descent)
codegen.c        -> x86-64 GAS assembly text
```就是这样。 AST 和汇编之间没有中间表示。 没有 SSA，没有活性，没有图形着色。 每个 AST 节点都有一个直接发出函数。 

**代码生成的形状**（转述自`codegen.c`）：```c
void gen_expr(Node *node) {
    switch (node->kind) {
    case ND_NUM:
        println("  mov $%d, %%rax", node->val);
        return;
    case ND_VAR:
        gen_addr(node);
        load(node->ty);
        return;
    case ND_ADD:
        gen_expr(node->rhs);
        push();
        gen_expr(node->lhs);
        pop("%rdi");
        println("  add %%rdi, %%rax");
        return;
    ...
    }
}
```“寄存器分配器”是**运行时堆栈**。 每个中间值都被推入内存并弹出。 这是愚蠢的，编写速度快，并且生成正确的代码。 

**关键设计选择：**
 - 一种结果寄存器约定：`%rax`保存当前表达式值，周期。 
- 函数参数进入`%rdi, %rsi, %rdx, %rcx, %r8, %r9`根据 System V ABI。 
- 所有本地变量都位于堆栈槽中，而不是跨语句的寄存器中。 
- 记忆：`calloc`对于一切，`free`从来没有打电话过。 当编译器进程退出时，内存就会消失。 
- 输出：GAS 语法汇编文本到标准输出； 用户通过管道将其发送到`gcc -xassembler -`组装和链接。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 处理重要程序的最小可信 C 编译器（~10k LOC）。 
- 提交历史记录是演练：每次提交都会添加一项功能，并带有小的、可读的差异。 
- 除了 C 编译器之外，没有构建时依赖性。 
- 跨平台凭借`gcc`用于组装和连接。 

**失败：**
 - 根据 Ueyama 的自述文件，生成的代码“可能比 GCC 的输出慢两倍或更多”。 
- 尚不存在优化通道（计划中，从未落地）。 
- 仅限 x86-64； 无法移植到arm64/riscv64。 
- 设计造成的内存泄漏（适用于短命编译器，不适用于 JIT）。 

## §4 状态（2026 年 5 月）

 - 存储库是健康的。 最后一次有意义的更新是 2023 年，但设计很稳定。 
- 众多的叉子：`stormalf/chibicc`（扩展功能），`lynn/chibicc`（重定向到 Uxn VM），`pokotsun/chibicc`（每节书本练习）。 
- 广泛用作现代编译器课程的教科书示例（CMU 15-411、MIT 6.035 实验室参考）。 
- 上山的“模具”链接器借鉴了相同的极简主义哲学。 
- 不是研究工件，没有后续论文。 这是一个存在的证明。 

## §5 Mochi 的工程成本

 Mochi 的 chibicc 风格后端意味着：

 1.添加`compiler3/emit/asm_x86_64.go`（~3000 LOC）。 
2. 添加`compiler3/emit/asm_arm64.go`（~3500 LOC；ARM 有更多指令怪癖）。 
3.步行`compiler3/ir/`逐个节点，发出汇编文本。 
4. 掏钱去`cc`（系统编译器）用于汇编和链接。 在 macOS 上，这是 Apple clang； 在 Linux 上是任意的`cc`决心； 在 Windows 上我们需要`cl.exe`或者`clang-cl`。 

预计费用：
 - 4 周：x86-64 发射器实现完整的 Mochi IR。 
- 4 周：arm64 发射器。 
- 1 周：链接器/驱动程序包装器。 
- 2周：语料库测试。 

总计：两种架构约 11 周。 

输出二进制文件将比 vm3 解释为热循环慢 3-10 倍（因为堆栈推入/弹出规则很残酷），但它有效。 稍后我们可以用真正的寄存器分配器替换堆栈规则，而无需更改发射器 API。 

## §6 Mochi 适配说明

 -`compiler3/ir/`提供映射到 chibicc 的 AST 节点的类型化节点。 
-`compiler3/emit/`是每个节点发出函数的位置。 
-`runtime/vm3/cell.go`定义值布局； 发出的代码加载并存储 8 字节 Cell 值。 
-`runtime/vm3/arenas.go`是发出的二进制文件链接的运行时。 二进制文件必须调用`vm3.AllocInt`,`vm3.AllocString`等新值。 

chibicc 对 Mochi 的关键见解：**从`cc`作为汇编器/链接器。**不要编写我们自己的。 每个可访问平台上的系统工具链已经处理 ELF/Mach-O/COFF、DWARF 调试信息、动态链接、位置无关代码。 如果我们想要一个零依赖的 Mochi 二进制文件，我们可以稍后替换它。 

这是通往“Mochi 源 -> 每个可访问平台上的本机二进制文件”的最便宜的路径，这正是 MEP-42 章程。 

## §7 MEP-42 的开放问题

 - 我们可以容忍多少系统工具链？ 总是脱壳是最简单的。 Pure-Go 汇编器更便携，但工作量更大。 
- chibicc 使用纯堆栈规则。 Mochi 的第一遍应该做同样的事情，还是跳到树遍历寄存器分配器？ 
- 调用约定：Linux/macOS 上的 System V，Windows 上的 MS x64。 两个序言模板，还是用便携式垫片包裹？ 
- DWARF 调试信息：我们是否在第一遍中发出它？ chibicc 没有。 
- chibicc从不打电话`free`。 Mochi 编译器3 应该出于同样的原因进行竞技场分配：简单性和速度。 

## §8 参考文献

 - GitHub 上的 chibicc：https://github.com/rui314/chibicc。 
- Ueyama 的“编译器书籍”（日语）：https://www.sigbus.info/compilerbook。 
- chibicc 的互联网档案镜像：https://archive.org/details/github.com-rui314-chibicc_-_2020-10-03_04-42-44。 
- Ueyama 的模具链接器（同一作者，同一极简主义哲学）：https://github.com/rui314/mold。 
- 8cc，Ueyama 早期的 C 编译器：https://github.com/rui314/8cc。
