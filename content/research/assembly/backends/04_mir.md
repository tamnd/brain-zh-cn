---
title: "MIR 作为 Mochi 的代码生成后端"
description: "Vladimir Makarov 的轻量级 JIT+AOT、快速编译时间、惰性基本块版本控制。"
tags: ["native-codegen", "backends"]
weight: 40
date: 2026-05-18T18:04:37+07:00
---

## §1 出处
 - 来源：https://github.com/vnmakarov/mir
 - 作者博客：https://vnmakarov.github.io/
 - 发布：https://github.com/vnmakarov/mir/releases
 - IR 规范：https://github.com/vnmakarov/mir/blob/master/MIR.md
 - C 前端 (c2m)：https://github.com/vnmakarov/mir/tree/master/c2mir
 - 生成器 API：https://github.com/vnmakarov/mir/blob/master/mir-gen.h
 - 作者：Vladimir Makarov（前 Red Hat，长期 GCC 寄存器分配器维护者和 GCC 中“IRA”的 RA 设计者）。 
- 项目最初是一个 Ruby JIT 实验（ruby-dev 列表上的“Ruby MJIT 替代”讨论线程），现在是一个通用后端。 

## §2 机制
 MIR 是一种“中等内部表示”：类型化、三地址，但表面上还不是 SSA。 MIR 生成器 (mir-gen) 使用 Braun 算法在内部转换为 SSA，运行短优化管道（全局值编号、复制传播、冗余扩展消除、死代码消除、叶函数的简单内联、简单循环不变代码运动）、分配寄存器并将机器代码发送到可执行缓冲区中。 

MIR 文本格式是人类可读的； 存在一种紧凑的二进制格式，读取速度快 10 倍，同时体积小 10 倍（根据自述文件）。 

两种执行模式：
 1. **解释器**（比 JIT 代码慢约 6-10 倍），对于单元测试 IR 很有用。 
2. **JIT** 通过`MIR_gen`调用，加上实验性的**惰性基本块版本控制**模式（最新功能），其中 BB 的机器代码在第一次执行时生成，从而启用多态内联缓存和其他动态语言技巧。 

包含的 **c2m** 是一个真正的 C11 编译器前端（约 30k 行），目标是 MIR。 它引导并运行完整的 C 编译器测试套件。 

## §3 目标覆盖范围（2026 年 5 月）
 - x86_64（SysV 和 Win64）：稳定。 
- aarch64（Linux 和 macOS）：稳定。 
- riscv64：稳定。 
- ppc64le：稳定。 （PPC64 big-endian 被删除；“最后一个 big-endian CPU power7 变得太旧了。”）
 - s390x：稳定。 
- 主线树中没有 Wasm 后端； Wasm 原型作为一个研究分支而存在。 
- 没有 32 位目标。 

目标文件：MIR 不直接发出 ELF/Mach-O/COFF。 输出是适合 JIT 的内存中机器代码。 对于 AOT，典型的方法是转储 MIR 二进制文件，发送它，并在启动时进行 JIT，类似于`.pyc`。 有一个实验`c2m -S`标记通过 c2m 前端发出程序集以供检查。 

DWARF：不发射。 源映射由嵌入应用程序处理。 

## §4 制作/语言采用状态（2026 年 5 月）
 - 最初作为 Ruby JIT 进行探索（“RTL MJIT”系列，https://developers.redhat.com/blog/2020/01/20/mir-a-lightweight-jit-compiler-project），尽管 Ruby 最终推出了 YJIT（Cranelift-adjacent）和现在的 RJIT。 
- **c2m**：用作研究工具的生产质量 C11 编译器。 
- 较小的嵌入式用途包括科学计算内核和学术 JIT 项目。 
- 该存储库显示了 2025 年和 2026 年的持续活动（Vladimir 的博客有日期为 2025 年 11 月和 2026 年 4 月的帖子），但与 LLVM/Cranelift/QBE 相比，用户群仍然很小。 

许可证：麻省理工学院。 

性能：根据 Makarov 自己的基准测试，MIR 生成的代码大约比 GCC 慢 2 倍`-O2`，其编译速度可与​​ Cranelift 相媲美，并且在任何优化级别上均明显快于 LLVM。 

## §5 Mochi 的工程成本
 - **二进制占用空间**：~500 KB 到 1 MB，具体取决于启用的目标。 
- **构建复杂性**：单个 C 库，构建时使用`make`。 对于 Go 托管的 Mochi 来说，这意味着 cgo。 没有维护的 Go 绑定； 我们会写一个薄的包装器（〜几百行）。 
- **许可证**：MIT，完全兼容。 
- **交叉编译**：单个库针对所有启用的体系结构。 
- **调试**：弱。 无 DWARF 发射； 性能/堆栈跟踪需要帮助。 
- **运行时启动**：亚毫秒级引擎创建； 每个函数的 JIT 编译时间为微秒。 

## §6 Mochi 适配说明
 MIR 是三地址类型 IR，几乎 1:1 适合编译器 3 的 IR（`/Users/apple/github/mochilang/mochi/compiler3/ir`）。 该映射甚至比 QBE 更直接，因为 MIR 具有显式类型寄存器（与 Mochi 中的三组寄存器文件匹配）`runtime/vm3/vm.go`）。 惰性基本块版本控制功能可以让 Mochi 重用 vm3 解释器来处理冷代码和仅 JIT 的热块，类似于 tieredjit (`/Users/apple/github/mochilang/mochi/runtime/jit/tieredjit/`）正在尝试手动实现。 

实用第一阶段坡道：
 1. 写一个`compiler3/emit/mir`生成 MIR 文本的包。 
2. 编写一个小型 C 线束二进制文件，该二进制文件调用`MIR_gen`并写入一个可重定位的 blob。 
3. 或者，接受 cgo 并直接从`runtime/jit/mirjit`。 

现有的`runtime/jit/vm2jit/`基础设施（缓存、页面分配器、降低）是可重用的； 降低步骤从手写组装缩小到中红外发射。 

## §7 MEP-42 的开放问题
 - **仅 JIT 还是 AOT？** MIR 是 JIT 优先。 如果 MEP-42 想要独立的本机二进制文件，我们需要添加一个对象文件发射器（请参阅`13_emitting_object_files.md`)，MIR 不提供。 
- **cgo 成本**：Pure-Go MIR 重新实现理论上是可能的（MIR 约为 15k 行 C），但将是一个重大的维护负担。 
- **Wasm 差距**：没有 Wasm 目标。 与 QBE 相同的结论：配对`wasmtime compile`对于瓦斯姆来说。 
- **总线因素**：本质上是一位作者（弗拉基米尔·马卡罗夫）。 对于第一阶段的赌注来说足够稳定，但存在长期风险。 
- **代码质量**：与 QBE 大致竞争，略落后于 Cranelift，远远落后于 LLVM`-O2`。 第一阶段可接受。 
- **我们应该等待 Wasm 后端吗？** wasm32 MIR 目标将使 MIR 成为原生 + Web 的单一解决方案。 截至 2026 年 5 月，它尚未出现在路线图上。
