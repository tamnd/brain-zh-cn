---
title: "水晶"
description: "Ruby 语法静态类型语言，具有全局类型推断、LLVM 后端和 Boehm GC。"
tags: ["native-codegen", "aot"]
weight: 40
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - 项目主页：https://crystal-lang.org/
 - 来源：https://github.com/crystal-lang/crystal
 - 发布博客：https://crystal-lang.org/blog/（2025年1月1.15.0、2025年4月1.16.0、2025年7月1.17.0、2025年10月1.18.0）。 
- 参考手册：https://crystal-lang.org/reference/
 - 作者：Manas Technology Solutions 的 Ary Borenszweig、Juan Wajnerman、Brian Cardiff。 自 2021 年起由社区主导，84codes 赞助多线程工作。 
- 维基百科概述：https://en.wikipedia.org/wiki/Crystal_(programming_language)

 ## §2 架构

 Crystal 是一个全程序 AOT 编译器。 管道：

 1. 解析器构建 AST。 
2. 语义阶段运行宏扩展，然后使用联合类型作为基本表示的全局 Hindley-Milner 式类型推断（任何表达式都可以具有类型）`A | B | nil`）。 
3. 类型推断后，编译器会降低其自己的 MIR 样式表示形式。 
4.后端是LLVM。 Crystal 为每个光纤友好模块发出 LLVM IR，将它们链接起来，然后交给 LLVM（目前跨发行​​版支持 LLVM 13 到 20）进行优化和代码生成。 
5. 系统链接器（ld、lld、link.exe）生成最终的 ELF/Mach-O/PE。 

类型推断是全局的而不是针对每个函数的：编译器必须查看整个程序来对方法进行类型检查，因为联合类型的分派需要完整的实例化知识。 这使得 Crystal 成为有效的封闭世界：没有单独的库编译，只是每次都从源代码快速重新编译。 标准库和您的代码经过一次编译。 宏在编译时编译小型 Crystal 程序的子进程中运行。 

## §3 目标和平台（2026 年 5 月）

 第 1 层：linux-x86_64-gnu、linux-x86_64-musl、linux-aarch64-gnu、darwin-x86_64、darwin-arm64、freebsd-x86_64。 Tier-2/3（截至 1.15.0，2025 年 1 月）通过新的 MinGW-w64 / MSYS2 工具链添加了 x86_64-windows-gnu、aarch64-windows-msvc 和 aarch64-windows-gnu，从而支持从 Unix 主机交叉编译到 Windows。 Crystal 1.16.0（2025 年 4 月）将多线程执行上下文扩展到 Windows 以及跨 x86 和 ARM 的 BSD。 

交叉编译分两步进行：`crystal build --cross-compile --target=...`发出特定于目标的目标文件以及打印的`cc ...`您在目标（或系统根目录）上运行以链接的命令行。 这比 Zig 的“按一个按钮”模型更加手动，但比 .NET NativeAOT 的 RID 矩阵更灵活。 

静态与动态链接：musl 干净利落地瞄准静态链接。 默认glibc Linux 构建动态链接libc、libpcre2、libgc (Boehm)、libssl、libcrypto。 Crystal 1.16.1 修复了针对 libxml2 的 bcrypt 的 Windows 链接。 

## §4 运行时

 捆绑的运行时包括：

 - Boehm-Demers-Weiser 保守 GC (libgc)，版本 8.2.0+ 用于一流的多线程。 Crystal 已讨论切换到 Immix 式精确 GC（请参阅 https://github.com/crystal-lang/crystal/issues/5271），但 Boehm 仍在发货。 
- Crystal 的光纤调度程序。 1.16 之前的版本默认是单线程的。 1.16+ 提供了具有单线程、多线程和隔离变体的可插入“执行上下文”，完成了多年的 MT 项目。 
- 用于正则表达式的 libpcre2、用于 I/O 的 libevent、用于 TLS 的 OpenSSL。 
- FFI 是直接 C 调用`lib`关键字绑定到 C 标头，类似于 Zig`@cImport`但还是手动写的。 

linux-x86_64 上的 Hello-world`--release --no-debug`：大约 1.1 MB 动态链接，大约 2.4 MB 静态 musl 链接。 由于 Boehm GC 和 libevent，比 Native Image 小很多，比 Zig/Rust 大。 

## §5 状态（2026 年 5 月）

 Crystal 1.18.0（2025 年 10 月）是 1.x 系列中的最新版本。 2025 年的发布节奏是每年三到四个功能版本。 生产用户：Manas（维护公司）、84codes（CloudAMQP 和 Cloudkarafka，占主导地位的 Crystal 生产部署）、AppSignal、Nikola Motor 以及使用 Lucky 和 ​​Kemal 框架的长尾网络商店。 

算术性能通常在优化 C 语言的 2 倍以内，由于纤程运行时间的原因，I/O 密集型工作负载的性能通常相同。 Boehm GC 吞吐量是历史上限。 

已知限制：由于整个程序推理，编译时间与程序大小的关系很差（数千行应用程序可能需要 30 秒以上）； Boehm GC 暂停是不可预测的； Windows 支持比 Unix 移植更年轻； 类型系统有一些让用户感到惊讶的极端情况（实例变量推断）。 

## §6 Mochi 适配说明

 Crystal 是最接近 Mochi 的“托管、静态类型、LLVM 支持、GC 捆绑”语言。 具体窃取模式：

 - LLVM 作为发布模式后端。 Mochi 已经有一个键入的 IR`compiler3`; 通过现有的 Go 绑定或通过文本发射发射 LLVM IR 是低风险的第一 AOT 路径。 
- 整个程序类型推断加上联合类型非常松散地映射到 Mochi 现有的类型检查器上。 Mochi已经是封闭世界了； Crystal 演示了封闭世界加联合类型可以编译为快速本机代码，而无需牺牲推理能力。 
- 交叉编译通过`--cross-compile + cc`在 Mochi 致力于 Zig 风格的捆绑工具链之前，脚本是 MEP-42 的低工程成本 MVP。 
- Boehm GC 作为垫脚石：链接`libgc`进入`runtime/vm3`对于初始本机构建，将精确收集器的构建推迟到以后的 MEP。 克里斯托和伯姆一起生活了十年。 这些权衡都有详细记录。 
- 多阶段线程模型推出：首先发布单线程，稍后添加执行上下文。 Mochi 可以在完全并发的运行时规划相同的轨迹，而不是阻塞 MEP-42。 

受影响的 Mochi 文件：`runtime/vm3/gc.go`（最初会包裹伯姆），`compiler3/backend_llvm/`（新），以及`lib`绑定语法可能受到 Crystal 的启发`lib`块样式。 

## §7 MEP-42 的开放问题

 1. Boehm 是否可以接受作为 Mochi-native 的 v1 GC，并计划稍后更换，或者 MEP-42 是否从第一天起就需要一个精确的收集器？ 
2. Mochi是否采用Crystal的“发出对象，打印链接命令”交叉编译模型，还是投资Zig式的捆绑链接？ 
3. 亚秒级编译时间是硬性要求（排除了整个程序推理）还是可以接受以推迟到未来的 MEP？ 
4. 我们是否公开多个执行上下文（单线程、多线程、隔离），还是致力于一种模型？ 
5. Crystal 不提供本机映像式的“构建时堆快照”。 Mochi 应该做快照还是像 Crystal 一样保持简单？
