---
title: ".NET NativeAOT"
description: "Microsoft CoreRT 的生产后继产品：精简的 CoreCLR 加上 RyuJIT-as-AOT，提供单文件本机二进制文件。"
tags: ["native-codegen", "aot"]
weight: 20
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - 官方概述：https://learn.microsoft.com/dotnet/core/deploying/native-aot/
 - ASP.NET Core 集成：https://learn.microsoft.com/aspnet/core/fundamentals/native-aot
 - 来源：runtime/ILC 编译器位于 https://github.com/dotnet/runtime 下`src/coreclr/tools/aot/`。 
- 谱系：CoreRT（研究项目，2014-2020 年，存档于 https://github.com/dotnet/corert）被重命名并重新启动为 NativeAOT，在 .NET 7（2022 年 11 月）中发布 GA，在 .NET 8（2023 年 11 月）、.NET 9（2024 年 11 月）和 .NET 10（2025 年 11 月）中进行扩展。 
- 作者：Microsoft 的 .NET 运行时团队（Jan Kotas、Michal Strehovský 等人）。 关键设计演讲：Microsoft Learn 上的 dotnetConf 2022 和 2024 年“本机 AOT”会议。 

## §2 架构

 NativeAOT 是一个全程序 AOT 管道，它重用了大部分常规 .NET 编译器堆栈：

 1. 源 → IL：C#（或 F#、VB）编译器生成 ECMA-335 IL，与 JIT 模式完全相同。 
2. ILC（AOT 驱动程序）加载汇编图，运行 IL 修剪以删除无法访问的代码，并解析所有通用实例化。 与 JIT 模式不同，每个具体化泛型必须在链接时可见； 仅反射路径必须注释为`[DynamicallyAccessedMembers]`或被源生成器取代。 
3. ILC 在 JIT 模式下调用运行时使用的相同 RyuJIT 代码生成器，但在 AOT 模式下且具有封闭类型宇宙。 codegen 为目标生成本机目标代码。 
4. 目标代码与经过修剪的 CoreCLR 运行时（GC、类型加载器存根、异常展开器、线程池）链接到 Linux/macOS 上的单个静态可执行文件或 Windows 上的单个 PE。 

IR 管道与 JIT 使用的 RyuJIT 内部 IR 相同，这意味着 AOT 和 JIT 性能特征在指令级别几乎相同。 整个程序的工作发生在代码生成之前，在 ILC 中，并且通过构造实现封闭世界。 

## §3 目标和平台（2026 年 5 月）

 .NET 10 中的第 1 层目标：linux-x64、linux-arm64、linux-musl-x64、linux-musl-arm64、win-x64、win-arm64、osx-x64、osx-arm64。 自 .NET 9（托管静态注册器）以来，iOS、tvOS 和 Mac Catalyst 使用 NativeAOT 作为默认注册器机制。 Android 对 NativeAOT 的支持在 .NET 10 中作为预览版提供。WebAssembly 有一个单独的 AOT 路径（Wasm AOT，与 NativeAOT 不同）。 

支持交叉编译`dotnet publish -r <rid>`; 目标 RID 的 ILC 作为 NuGet 包获取，并且目标的系统链接器（lld、link.exe、ld64）必须位于 PATH 上。 没有 Zig 风格的多语言驱动程序，但 RID 矩阵很全面。 

静态链接：NativeAOT 生成单个可执行文件； 针对 musl libc 的静态链接是 linux-musl-* RID 上的标准故事。 针对 glibc 的动态链接是非 musl Linux RID 上的默认设置。 

## §4 运行时

 NativeAOT 二进制嵌入：

 - CoreCLR 垃圾收集器（服务器或工作站），与 JIT 模式中使用的同一代并发 GC。 没有选择可以省略它； 托管内存是强制性的。 
- CoreCLR 线程池、EventPipe/诊断、异常展开器和精简类型加载器（无运行时 IL 解析）。 
- 修剪过的 BCL（System.Private.CoreLib 等），由 ILink/ILC 积极修剪。 
- FFI 的 P/Invoke； LibraryImportAttribute（源生成的编组）是推荐的路径。 Windows 上的 COM 和 CCW 互操作适用于内置场景。 

2026 年 5 月 .NET 10 上的 Hello-world 大小在 Linux-x64 上大约被剥离了 1.3 MB（其中`PublishTrimmed=true, StripSymbols=true, IlcOptimizationPreference=Size`），对于 Microsoft 博客文章中提到的默认未剥离 Windows UWP 样式可执行文件，最多为 9 MB。 ASP.NET Core 最小 API 二进制文件大小接近 8-10 MB。 与依赖框架的.NET相比，这个要小得多； 与Go相比，具有可比性； 与 Rust 相比，稍大一些，因为 GC 是捆绑的。 

## §5 状态（2026 年 5 月）

 .NET 10（2025 年 11 月）使 NativeAOT 成为新的 ASP.NET Core 最小 API、gRPC 服务和 CLI 工具的推荐部署模型（请参阅 Andrew Lock 关于 .NET 10 NativeAOT 工具打包的系列文章，网址为 https://andrewlock.net/exploring-dotnet-10-preview-features-7-packaging-self-contained-and-native-aot-dotnet-tools-for-nuget/）。 生产用户包括 Azure Functions（隔离工作线程 AOT）、Bing、Microsoft Defender 的一部分以及许多第三方 CLI 工具（NuGet、gh 风格）。 

性能：稳态工作负载的峰值吞吐量在 JIT 的 5% 以内（无堆栈替换，无分层配置文件重新编译），启动速度比 JIT 快 5-20 倍，RSS 大约减半。 

已知限制：System.Linq.Expressions 运行解释型（较慢）、重度反射库（较旧的 Newtonsoft.Json 路径、经典 WCF）需要替换或源生成的替代方案，EF Core 的运行时模型构建器需要 AOT 友好的管道，并且不支持在运行时加载程序集的任何插件模型。 .NET 10`MobileAggressiveAttributeTrimming`回归 (dotnet/macios#22065) 是持续修剪警告摩擦的一个示例。 

## §6 Mochi 适配说明

 NativeAOT 是与 Mochi 最直接相关的案例研究，因为 Mochi 也是一种托管在更丰富的运行时上的类型化托管语言。 具体要复制的东西：

 - “修剪然后代码生成”分裂。 麻糬可以保留`compiler3`作为 IL 生产者，然后添加一个 ILC 式的行走修剪器`runtime/vm3`与程序的可达性`main`作为根，在本机发出之前删除无法访问的函数和 stdlib 符号。 
- 注释驱动的逃生舱口（`[DynamicallyAccessedMembers]`）。 MEP-42 将需要一种方式让 Mochi 用户说“这个名称是通过反射引用的”，而无需在各处禁用修剪； 属性或 JSON 描述符反映了 .NET 模式。 
- 源生成器替换运行时反射。 Mochi 的宏/代码生成故事 (`runtime/vm3`内置的`json`,`yaml`,`sql`) 可以转移到编译时生成，就像 System.Text.Json 从反射转移到源生成的方式一样`JsonSerializerContext`。 
- 使用内置 GC 进行单文件部署。 Mochi 的 MEP-40 已经有一个竞技场分配器`runtime/vm3`; NativeAOT 表明，将分代 GC 和语言运行时捆绑到一个 ELF 中是可行的。 

受影响的麻糬地区：`compiler3/trim.go`（新的），`runtime/vm3/image.go`（新），并且 Go 的 stdlib 的现有 FFI 垫片必须重新铸造，以便它们能够在修剪后幸存下来。 

## §7 MEP-42 的开放问题

 1. Mochi 是否会强制修剪本机构建（NativeAOT 模型）或使其选择加入？ 
2. 源生成的替代方案`json`/`yaml`/`sql`/`http`：谁拥有它们以及何时调用它们？ 
3. 我们是否需要一个分析器传递来报告“此调用使用运行时反射并且将在 AOT 下中断”，例如`IL2026`警告？ 
4. 如果 Go 本身没有嵌入，我们如何将 Mochi 的 FFI 暴露给 Go 的 stdlib？ 答案决定了 NativeAOT（单一托管运行时）还是 Mono AOT（混合嵌入）是更好的模板。
