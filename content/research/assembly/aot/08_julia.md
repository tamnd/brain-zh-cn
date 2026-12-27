---
title: "朱莉娅"
description: "JIT 优先的科学语言通过 juliac 添加真正的 AOT 路径和基于修剪的静态二进制机制。"
tags: ["native-codegen", "aot"]
weight: 80
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 项目主页：https://julialang.org/
 - 来源：https://github.com/JuliaLang/julia
 - AOT 开发文档：https://docs.julialang.org/en/v1/devdocs/aot/
 - PackageCompiler.jl：https://github.com/JuliaLang/PackageCompiler.jl，文档位于 https://julialang.github.io/PackageCompiler.jl/dev/
 - JuliaC.jl 驱动程序：https://github.com/JuliaLang/JuliaC.jl
 - LWN 对 1.12 二进制大小工作的报道：https://lwn.net/Articles/1006117/
 - Jeff Bezanson 和 Gabriel Baraldi 的 JuliaCon 2024 演讲“编译 Julia 的新方法”（幻灯片链接自 https://juliahub.com/blog/new-ways-to-compile-julia-blog）。 
- 基础论文：Bezanson、Edelman、Karpinski、Shah，“Julia：数值计算的新方法”（SIAM Review，2017 年）。 

## §2 架构

 Julia 的传统管道是 JIT 优先的：

 1. 解析 Julia 源 → 降低 IR。 
2. 第一次使用具体参数类型调用时，运行类型推断，降低到 Julia SSA IR，然后降低到 LLVM IR。 
3. LLVM 优化并将机器代码发送到进程中。 缓存由参数类型键入的已编译方法实例。 

AOT 管道重复使用相同的机器，但提前应用它：

 1、用户调用`Base.Experimental.@compile_workload begin ... end`或提供预编译脚本。 编译器跟踪方法调度并记录调用的每个具体方法/类型对。 
2.`jl_create_native`在每个记录的方法上运行 codegen，生成 LLVM 模块。 
3.`jl_create_system_image`将类型域、方法表和本机代码序列化为“系统映像”(.so/.dylib/.dll)。 这是 PackageCompiler/sysimg 流程。 
4.新`juliac`顶部的驱动层：它接受`@main(args::Vector{String})`入口点并生成一个独立的本机可执行文件和库包，带有`--trim=safe|unsafe`积极修剪入口点无法到达的所有内容的标志。 如果不进行修剪，sysimages 会嵌入约 150 MB 的 Julia 运行时 + LLVM + stdlib； 通过修剪，hello-world 会下降到几 MB。 

AOT 模型在修剪后是整个程序的封闭世界，但基础 Julia 是开放世界的（可以在运行时扩展多个调度）。 因此修剪模式禁止`eval`、动态方法定义以及任何未注释的反射。 

## §3 目标和平台（2026 年 5 月）

 第 1 层：linux-x86_64-gnu、linux-x86_64-musl、linux-aarch64、macos-x86_64、macos-arm64、windows-x86_64、freebsd-x86_64。 通过标准 LLVM 交叉路径进行交叉编译； PackageCompiler 过去要求构建主机与目标操作系统/ISA 匹配，因为跟踪是动态的。 JuliaC 的捆绑步骤将所需的工件（libjulia、libLLVM、libopenlibm 等）复制到`build/bin`和`build/lib`，与相对 rpath 链接（`@loader_path/../lib`,`$ORIGIN/../lib`）。 

静态链接是部分的：Julia 运行时作为`libjulia-internal.so`。 修剪模式会减少但不会消除共享库占用空间。 

## §4 运行时

 嵌入到每个 Julia 二进制文件中：

 - 非移动标记和清除分代 GC（自 Julia 1.10 添加了多代设计；并行/并发收集器的持续工作）。 
- 基于 libuv 的 I/O 和任务调度程序（Julia 任务是 M:N 绿色线程）。 
- libLLVM（仍然嵌入运行时代码生成，除非 juliac 修剪明确禁用它）。 
- MethodTable 和类型系统，在运行时使用，甚至用于 AOT 代码，除非修剪模式删除它们。 

外国金融机构：`ccall((:fname, "libfoo"), Cint, (Cstring,), arg)`是主力； 一流，无需编组，零开销。 

Hello-world 二进制大小一直是 Julia 的主要抱怨，也是 2024-2025 年的主要工程目标。 预修剪 PackageCompiler：大约 150 MB。 JuliaC 1.12 与`--trim=safe`：大约 5–20 MB，具体取决于 stdlib 使用。 仍然比 Native Image 或 .NET NativeAOT 大，因为 libLLVM 和 Julia 类型系统很重。 

## §5 状态（2026 年 5 月）

 Julia 1.12（2025 年中）将 juliac 作为第一个官方支持的小型二进制路径。 Julia 1.13 正在开发中； LWN 文章指出，1.12“最终将包含生成合理大小、适合分发的静态二进制文件的能力”。 JuliaC.jl 是 CLI 前端，并得到积极维护 (https://github.com/JuliaLang/JuliaC.jl)。 

AOT 路径的生产用户仍然很小（JIT 模式在 Julia 部署中占主导地位）。 juliac 的受众是那些提供 CLI 工具并将 Julia 嵌入其他系统的人。 已知问题：PackageCompiler 2.x 尚未赶上 Julia 1.12 的 strip-metadata 语义 (https://discourse.julialang.org/t/aot-compilation-error-on-julia-1-12-due-to-strip-metadata-or-filter-stdlibs/133218)，这是 AOT 过渡期间预期的摩擦。 

性能：AOT 的 Julia 与 JIT 的 Julia 每个方法相匹配（相同的 LLVM 后端，相同的代码）。 您放弃的是新类型组合的即时专门化：在构建时未跟踪的任何内容都会回落到解释器（缓慢）或失败（在严格修剪模式下）。 

已知限制：修剪模式在 1.12 中仍被标记为实验性； 并非所有 stdlib 代码都是修剪干净的；`--trim=unsafe`生成较小的二进制文件，但可能会破坏依赖于运行时反射的库； libLLVM 仍然是二进制大小的最大单一贡献者。 

## §6 Mochi 适配说明

 朱莉娅是激励 MEP-42 设计的警示故事。 Julia 在 AOT 故事上花费了数年时间，正是因为它开始于开放世界； Mochi 已经通过构建实现了封闭世界，并且避免了 Julia 的大部分痛苦。 

即便如此，有用的模式：

 - 的`@main(args::Vector{String})`入口点约定是 AOT 驱动程序的一个干净的交汇点。 Mochi 可以采用明确的注释或规则，即编译的工件的条目是具有特定签名的函数。 
- 如果 Mochi 添加了开放世界动态调度，“跟踪然后编译”的想法（执行方法调度的构建时工作负载）是一个有趣的中间立场。 目前 Mochi 不需要它。 
- 捆绑布局（`bin/`,`lib/`、相对 rpaths）是与同级共享库一起提供的任何 AOT 二进制文件的正确答案。 Mochi 应该采用相同的约定`runtime/vm3`库需要与可执行文件一起提供。 
- 修剪安全与修剪不安全的划分是一个有用的用户体验。 麻糬可以提供`--trim=safe`（没有语义变化，可能会产生修剪警告）和`--trim=aggressive`（删除任何无法访问的内容，可能会破坏反射）。 
- 教训：如果可以避免的话，不要将 JIT 时间优化器 (libLLVM) 捆绑到运行时中。 麻糬的`runtime/vm3`不应嵌入 LLVM； codegen 在构建时发生，并且不包含在发布的二进制文件中。 

受影响的 Mochi 文件：`compiler3/trim.go`（新，后视镜 ILC 装饰），`runtime/vm3/image.go`（对于系统映像样式快照），捆绑布局`mochi build --bundle`。 

## §7 MEP-42 的开放问题

 1. 仅限封闭世界，或者我们是否像 Julia 那样允许“JIT 逃生舱”？ 
2. 修剪水平：`safe`,`aggressive`,`none`？ 
3. 捆绑包布局：单个可执行文件，或`bin/`+`lib/`像朱莉娅C？ 
4. 我们是否公开了一种“预编译工作负载”机制，即使 Mochi 并不严格需要这种机制？ 
5. Julia 来之不易的教训：不要在运行时嵌入优化器。 Mochi 应在 MEP-42 中对此做出承诺。
