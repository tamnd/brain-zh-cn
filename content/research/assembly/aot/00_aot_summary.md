---
title: "AOT 编译案例研究：MEP-42 总结"
description: "来自 12 个生产 AOT 管道的横切模式，以及 Mochi 最应该学习的建议。"
tags: ["native-codegen", "aot"]
weight: 0
date: 2026-05-18T18:13:12+07:00
---

## §1 范围

 本摘要总结了案例研究`01_*.md`通过`12_*.md`：GraalVM Native Image、.NET NativeAOT、Zig 自托管、Crystal、Nim、Hare、V、Julia/juliac、Mojo、GHC NCG、Swift / Embedded Swift 和 Static Python / Cinder / CPython 3.13 JIT。 每个文件都有自己的出处、架构、目标矩阵、运行时、状态、Mochi 适应说明和开放问题。 本文档仅关注横切模式。 

## §2 封闭世界与开放世界

 最重要的建筑轴线。 封闭世界 AOT 要求编译器在构建时查看每个可访问的函数/类型/资源； 开放世界允许程序在运行时扩展自身。 

- **构建封闭世界：** Zig、Crystal、Hare、V（C 后端）、GHC、Embedded Swift、Mochi。 这些编译器可以全局推理并积极修剪。 
- **通过改造实现封闭世界：** GraalVM Native Image、.NET NativeAOT、Julia juliac、静态 Python。 这些开始于开放世界，并添加了带有逃生舱口的封闭世界 AOT 路径（可达性元数据、源生成器、修剪安全/修剪不安全、`[DynamicallyAccessedMembers]`）。 
- **甚至在 AOT 中也是开放世界：** 标准 Swift（通过可通过动态加载扩展的 vtables/witness 表进行动态调度）、Mojo（Python 互操作）。 

Mochi已经是封闭世界了，这是更有价值的起点。 Native Image / NativeAOT / juliac 的故事大多是警告性的：不要把自己陷入动态功能强制“修剪警告”用户体验噩梦的角落。 

## §3 运行时捆绑与运行时共享

 - **运行时完全捆绑到可执行文件中：** Native Image（SubstrateVM 捆绑）、NativeAOT（CoreCLR 修剪和捆绑）、Crystal（Boehm GC 在需要时静态链接）、Zig（无需捆绑运行时）、Nim（微小运行时静态链接）、Hare（几乎没有运行时）、V（Boehm 或无）、GHC（RTS 静态链接）。 
- **运行时作为二进制文件旁边的共享库：** Julia/juliac（libjulia-internal.so + 捆绑布局）、Swift（libswiftCore.dylib）、嵌入式 Swift（无运行时共享，完全捆绑）。 
- **运行时是主机进程：** Cinder、Static Python、CPython JIT（二进制文件是`python`加上扩展模块）。 

捆绑是用户期望将单个工件放到服务器或容器上的系统的主要模式。 仅当运行时本身很重（Julia：运行时的 libLLVM）或操作系统或应用程序商店想要单独管理运行时（Apple 的 libswiftCore）时，共享才有意义。 

## §4 单后端 (LLVM) 与多语言后端

 - **仅限 LLVM：** Crystal、Swift、Mojo（MLIR 下的 LLVM）、Julia、Rust（此处未涵盖，但规范示例）、Mono AOT。 
- **多个后端：** Zig（内部 + LLVM + C）、GHC（NCG + LLVM + C + Wasm + JS）、Nim（C + C++ + JS + LLVM，通过 clang）、V（C + 本机 + JS + Go + LLVM，通过社区）。 
- **非 LLVM 单后端：** Hare（仅限 QBE）、GraalVM 本机映像（Graal 编译器）。 
- **仅限内部：** GraalVM（Graal 编译器是内部的）、GHC NCG（根据 ISA 手写）。 

LLVM 为您提供峰值代码生成和广泛的目标覆盖范围，但代价是发行版大小和编译时间。 内部后端可让您快速编译、控制平台矩阵并独立于 LLVM 回归，但代价是大量的工程设计。 双后端策略（快速内部调试，LLVM 用于发布）是 GHC 和 Zig 均采用的务实妥协。 

## §5 GC 选择

 - **保守的 Boehm-Demers-Weiser：** Crystal，V（默认）。 易于集成、可预测，具有众所周知的吞吐量上限。 
- **带有可选循环收集的引用计数 (ARC)：** Swift (ARC)、Nim (ARC/ORC)。 
- **分代复制/并行标记/非移动混合：** GHC RTS、Substrate VM 上的 Java G1/ZGC、.NET CoreCLR GC。 
- **根本没有 GC：** Zig、Hare、嵌入式 Swift（显式时）。 
- **每个构建可选择多种模式：** Nim (`--mm:`), V (`-gc`）。 

Mochi 目前有一个竞技场分配器（MEP-40）。 自然的进展是在考虑跟踪之前添加 ARC 选项（Swift/Nim 路径），因为 ARC 可以很好地处理封闭世界所有权分析，并避免停止世界暂停的情况。 

## §6 交叉编译

 - **同类最佳：** Zig (`zig build -Dtarget=...`从任何主机到任何目标，捆绑libcs​​），Nim（委托给主机C交叉编译器，通常与`zig cc`）。 
- **固体：** .NET NativeAOT（通过 NuGet 包的 RID 矩阵），Rust（rustup 目标添加）。 
- **可行但需要手动：** 水晶 (`--cross-compile`发出对象加上建议的 cc 命令），嵌入式 Swift（LLVM 交叉 + 供应商 SDK）。 
- **受限：** GraalVM Native Image（本质上是主机目标）、Julia juliac（主机目标）、Hare（BYO 工具链）。 

如果 Mochi 关心交叉编译，Zig 的模型是黄金标准，但完全复制成本高昂。 Crystal 的“发出对象加 cc 命令”是最小可行的东西。 配对`zig cc`只需很少的 Mochi 工程即可提供 Nim 级别的交叉能力。 

## §7 Hello-world 二进制大小（2026 年 5 月尽力而为，已删除）

 - 野兔：~25 KB
 - Zig（无 libc，ReleaseSmall）：~6 KB； 与 musl ~14 KB
 - Cortex-M 上的嵌入式 Swift：数百字节
 - 尼姆与`--mm:none`：~50–80 KB
 -V 与`-gc none -skip-unused`：~20–40 KB
 - 水晶（静态）：~2.4 MB
 - Rust 版本（未涵盖，仅供参考）：约 300 KB 剥离
 - .NET NativeAOT：约 1.3 MB 剥离，约 9 MB 默认值
 - Mojo 1.0 测试版：~1–3 MB
 - GHC 静态：~12 MB
 - GraalVM 本机映像：约 8–12 MB 剥离，约 4–6 MB 使用 Epsilon GC
 - Julia juliac 修剪安全：~5–20 MB

 Mochi 可能会在 1-10 MB 范围内实现 hello-world，具体取决于 MEP-42 是否选择 Boehm GC、ARC 还是 Native-Image 风格的捆绑运行时。 

## §8 麻糬推荐

 Mochi 是一个静态类型、封闭世界、Go 托管的字节码 VM，带有 arena 分配器和类型化编译器 IR。 在十二个案例研究中，最接近的建筑类比是 **Crystal**：

 - 两者都是通过整个程序类型信息构建的封闭世界。 
- 两者都提供托管运行时（Mochi 的 vm3、Crystal 的 libgc 以及纤程调度程序）。 
- 两者都有一个现有的 IR，可以一步降低到 LLVM。 
- 两者都针对相同的操作系统/ISA 层：x86_64/arm64 上的 linux/macos/windows。 
- 两者都面临着相同的 GC、竞技场、ARC 权衡。 

然而，Mochi 最应该学习的案例研究是 **.NET NativeAOT**，因为：

 - 这是最成熟的“托管语言+字节码VM+修剪运行时的AOT管道”的生产示例。 
- ILC 装饰模型，`[DynamicallyAccessedMembers]`注释模式和运行时反射的源生成器替代方案都直接适用于 Mochi 的 stdlib（json、yaml、sql、http）。 
- 跨平台 RID 矩阵和单文件部署故事正是 UX Mochi 用户所期望的。 

要导入的辅助模式：

 - 来自 **Zig**：`zig cc`作为模型`mochi cc`（优先级较低，请推迟到稍后的 MEP）以及捆绑的 libc 交叉编译体验。 
- 来自**GraalVM Native Image**：构建时堆快照（Mochi 可以将其竞技场序列化为只读数据部分）。 
- 来自**Nim/V**：a`--gc`模式标志公开 arena/ARC/tracing/none。 
- 来自 **Embedded Swift**：显式`mochi build --mode=embedded`禁用最小二进制文件的动态功能的子集。 
- 来自 **GHC**：干净的 IR（Cmm 风格）的纪律，允许多个后端而不会纠缠。 
- 来自 **Crystal**：实用的“发出对象加打印 cc 命令”交叉编译 MVP。 

这些案例研究很有趣，但**不是** Mochi 的正确模板：Julia（Mochi 不启动开放世界，因此修剪工作是不必要的）、Mojo（MLIR 对 v1 的依赖太重）、Hare（太受限，没有 Windows）、静态 Python（Mochi 不是改装动态语言）。 

## §9 阅读顺序

 对于实施 MEP-42 的人来说，建议的每个案例研究文件的阅读顺序是：

 1.`02_dotnet_nativeaot.md`（主要建筑模板）
 2.`04_crystal.md`（最接近的现有模拟）
 3.`01_graalvm_native_image.md`（堆快照模式，封闭世界严格性）
 4.`03_zig_self_hosted.md`（交叉编译金标准，双后端策略）
 5.`10_ghc_ncg.md`（IR纪律、多后端可持续性）
 6.`11_swift_embedded.md`（嵌入模式子集模式）
 7.`05_nim.md`（编译为 C 后端，ARC/ORC 模式标志）
 8.`07_v_language.md`（多模式内存标志，tcc-for-debug）
 9.`08_julia.md`（警示故事，捆绑布局）
 10.`09_mojo.md`（长视距 MLIR 选项）
 11.`12_static_python_facebook.md`（类型子集编译课程，复制和修补作为 JIT 选项）
 12.`06_hare.md`（QBE 作为替代小型后端；尺寸规则）
