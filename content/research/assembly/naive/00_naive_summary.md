---
title: "MEP-42 第 1 阶段：朴素后端建议"
description: "单段建议，加上推理，Mochi MEP-42 应该采用朴素发射技术作为第一次切割。"
tags: ["native-codegen", "naive"]
weight: 0
date: 2026-05-18T18:14:16+07:00
---

## §1 出处

 这是一份综合文件。 来源是深入研究的八种技术`naive/01_*.md`通过`naive/08_*.md`以及六项纸质调查`papers/01_*.md`通过`papers/06_*.md`。 项目背景：vm3 +编译器3的MEP-40规范、Cell/arena/三库寄存器文件设计以及保持纯Go-no-cgo的项目偏好。 

## §2 建议

 **Mochi MEP-42 第 1 阶段应该提供复制和修补 JIT。** 每个手写一个 C 函数`runtime/vm3/op.go`操作码，在构建时使用 Clang 编译每个代码，提取生成的机器代码并重定位到生成的 Go 文件中，并在运行时 memcpy + 将模板修补到 mmap 的可执行区域中。 为 arena 基指针和帧指针保留被调用者保存寄存器（x86-64 上的 R12-R14），与 vm3 寄存器组设计一致。 

## §3 推理

 **为什么复制和修补优于其他选择：**

 1. **工程成本（x86-64 加 arm64 约为 8 周）** 是四个重要候选者中最低的。 每个操作码模板 JIT 约为 11 周，两个 ISA 的 chibicc 风格的 AOT 约为 11 周，QBE 集成约为 5 周，但添加了运行时依赖项或 Rust 风格的 libqbe Go 端口。 
2. **Pure-Go 运行时。** Clang 是一种构建时依赖项，而不是运行时依赖项。 运输的 Mochi 二进制文件保持无 cgo。 这很重要，因为该项目明确支持纯粹的 Go-no-cgo。 
3. **代码质量继承自 LLVM。** 每个模板都是由 Clang -O2 编译的，因此即使运行时修补程序没有做任何聪明的事情，每个操作的代码体与 LLVM 生成的一样好。 预期运行时性能：比完整的 LLVM-O2 慢约 2 倍，比热循环的 vm3 解释器快约 3-5 倍。 
4. **生产验证。** CPython 3.13 于 2024 年 10 月推出了这一技术，Brandt Bucher 的移植使用了约 1000 行 Python 构建时工具以及约 100 行 C 运行时。 这种风险是众所周知的。 
5. **编译时间基本上是免费的。** Memcpy + 每个操作码有一些存储。 我们获得了数十 MB/s 的生成机器代码，这意味着 10,000 行 Mochi 程序的 JIT 只需几毫秒。 这满足了 MEP-23 的编译时预算一个数量级。 
6. **静态类型是免费的。** CPython 必须将无类型值放入 LLVM。 Mochi 已经在编译器 3 中输入了字节码，因此我们可以发送输入的模板（例如，`add_int_int`不同于`add_float_float`）并消除 CPython 必须执行的运行时类型测试。 
7. **优化路径。** 一旦复制和修补发布，自然的第 2 阶段升级是 Liftoff 式的虚拟堆栈覆盖，它执行跨操作寄存器分配。 模板保持不变； 我们只是停止在他们之间溢出。 这是一条平滑的成长之路，而不是重写。 

**为什么不选择替代方案：**

 - **Sparkplug 式每操作模板 JIT** (`06_template_jit_per_opcode.md`): requires us to hand-write all the assembly, including ABI prologues, slow paths, and per-ISA encodings. 复制和修补让 Clang 为我们生成这个。 Sparkplug is the right phase-2 choice if we want IC slots.
 - **chibicc 式单通道 AOT** (`07_chibicc_walkthrough.md`)：非常适合仅 AOT 部署，但编译时速度很慢（shells out to`cc`）并产生更糟糕的 JIT 故事。 最好保留给`mochi build`AOT 模式，位于 JIT 之上。 
- **QBE 后端** (`08_qbe_for_naive_emit.md`)：比 chibicc 更小的工程成本，但增加了运行时依赖性。 libqbe Go 端口缓解了这个问题。 强势亚军； 如果我们想要更好的长期运行服务器性能，那么正确的第 2 阶段选择。 
- **JSC 基线 JIT** (`02_jsc_baseline_jit.md`)：第一阶段的工程太多（内联缓存机制占主导地位）。 推迟到第 3 阶段。 
- **MLIR 方言** (`papers/03_mlir_dialects_2026.md`)：大约 18 个月的工作和 C++ 构建依赖项。 阶段 5+。 

## §4 分阶段计划

 - **阶段 1（MEP-42，8-10 周）：** 复制和修补 JIT、x86-64 Linux + macOS、arm64 macOS。 AOT 模式重用通过小型链接器驱动程序写入 ELF/Mach-O 的相同模板。 
- **第 2 阶段（MEP-43，6-8 周）：** 添加 Liftoff 式虚拟堆栈跨操作寄存器分配。 相同的模板套件，更智能的胶水。 
- **第 3 阶段（MEP-44，8-12 周）：** 通过 QBE 添加第 2 层优化后端（或推出我们自己的后端）。 
- **阶段 4（MEP-45 或更高版本）：** 用于一流函数调度和动态调度站点的内联缓存。 

## §5 工程成本汇总

 | 方法| 第一阶段成本| 第二阶段成本| 运行时性能与 vm3 |
 |---|---|---|---|
 | 复制并修补（推荐）| 8 周 | 不适用 | 3-5x |
 | 每操作模板 JIT | 11 周 | +6 周arm64 | 3-5x |
 | chibicc风格的AOT | 11 周 | +雷加洛克 | 3x |
 | 通过 libqbe 进行 QBE | 5 周 | 不适用 | 5x |
 | MLIR/LLVM | 78+ 周 | 不适用 | 10 倍 |

 ## §6 Mochi 适配说明

 映射到现有的 Mochi 代码：

 -`runtime/vm3/op.go`：操作码列表的来源。 每个 Op 都有一个 C 模板函数。 
-`runtime/vm3/cell.go`：8 字节的 Cell 句柄是模板所操作的。 
-`runtime/vm3/arenas.go`：arena基指针占用保留寄存器； 模板通过已知偏移加载。 
-`runtime/vm3/frame.go`：三组寄存器文件规定了模板寄存器约定。 
-`compiler3/emit/`：现有包，在此处添加修补程序。 
-`compiler3/stencils/`（新）：生成带有模板字节数组和孔表的 Go 文件。 
-`compiler3/ir/`：驱动模板选择的类型化 IR 操作的来源。 

## §7 公开风险

 1. **ABI 漂移。** Clang 的模板输出可能与我们的运行时修补程序在 Clang 版本中所期望的不匹配。 缓解措施：在 CI 中固定 Clang 版本； 对 vm3 解释器的每个更改进行差异测试。 
2. **macOS arm64 JIT 权利。** 需要具有正确权利 plist 的签名二进制文件。 我们需要记录这一点并发送签名的 Mochi 二进制文件。 
3. **代码缓存内存压力。** 模板比手写模板大。 限制可执行区域并在满时回退到 vm3 解释。 
4. **交叉编译测试。** 模板是特定于平台的。 CI 必须在每个目标上构建和测试。 

## §8 参考文献

 - 全部`naive/0*.md`和`papers/0*.md`该目录下的文件。 
- Xu/Kjolstad 复制和补丁 PDF：https://fredrikbk.com/publications/copy-and-patch.pdf。 
- PEP 744：https://peps.python.org/pep-0744/。 
- LWN 对 CPython JIT 的报道：https://lwn.net/Articles/977855/。 
- Mochi MEP-40 规范（vm3 + 编译器3）：/Users/apple/notes/Spec/MEP-40-vm3-compiler3.md（内部）。
