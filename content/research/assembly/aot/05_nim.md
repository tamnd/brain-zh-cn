---
title: "尼姆"
description: "静态、默认 GC 系统语言，发出 C（或 C++、JavaScript、LLVM）并继承主机工具链的优化器。"
tags: ["native-codegen", "aot"]
weight: 50
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 项目主页：https://nim-lang.org/
 - 来源：https://github.com/nim-lang/Nim
 - 内存管理参考：https://nim-lang.org/docs/mm.html
 - 2.2.0发布公告：https://nim-lang.org/blog/2024/10/02/nim-220-2010.html
 - 路线图 RFC：https://github.com/nim-lang/RFCs/issues/556
 - Nimony（下一代编译器）：https://github.com/nim-lang/nimony
 - NIFC 方言规范：https://github.com/nim-lang/nimony/blob/master/doc/nifc-spec.md
 - 作者：Andreas Rumpf（阿拉克）。 项目于2008年启动； Nim 1.0 将于 2019 年推出，Nim 2.0 将于 2023 年 8 月推出。 

## §2 架构

 经典的 Nim 管道（截至 2026 年 5 月的 2.2.x 仍然是生产管道）：

 1. 解析器 → AST。 
2. Sem pass 执行类型推断、泛型实例化、宏扩展（宏是在编译时运行的 Nim 代码）和模板扩展。 
3.中端运行转换：闭包转换、迭代器内联、析构函数注入（针对ARC/ORC）和整体降低。 
4. 后端默认发出可移植的 C 源代码，可选 C++、JavaScript 或 Objective-C。 该选择是每次编译时通过`nim c|cpp|js|objc`。 
5. Nim 调用主机 C 编译器（gcc、clang、vcc、tcc）进行编译和链接。 

Nim 本身没有附带 LLVM 前端； LLVM 只能通过 clang 间接访问。 “编译为 C，让 cc 处理其余部分”模式使 Nim 发行版保持较小（几 MB），将优化完全推迟到主机工具链，并使 Nim 能够即时访问主机 C 编译器支持的每个平台。 

新的 Nimony 编译器（正在大力开发中，目标于 2025/2026 年秋季生产）进一步拆分了管道。 它引入了 NIF（用于编译器 IR 的类似 Lisp 的文本格式）、NIFC（NIF 的类似 C 的方言）、Nifler（前端隔离工具）、Hexer（解决闭包、迭代器和内存管理的 lowerer）和 NIFC-to-C 代码生成器，以及正在开发的并行本机 NIFC 后端。 目标是增量编译、并行构建以及编译器错误数量的数量级减少。 

## §3 目标和平台（2026 年 5 月）

 任何带有 C 编译器的平台。 官方测试：linux-amd64/arm64/armv7/risc-v、windows-amd64、macos-amd64/arm64、freebsd、openbsd、netbsd、haiku、android、iOS（通过交叉编译），加上 AVR 和 ARM Cortex-M（通过嵌入式交叉）。 JavaScript 后端以浏览器和 Node.js 为目标。 

交叉编译委托给主机 C 编译器：`nim c --cpu=arm64 --os=linux --cc=clang -t:'--target=aarch64-linux-gnu' app.nim`。 和`zig cc`插入通过`--cc:gcc --gcc.exe:'zig cc' --gcc.linkerexe:'zig cc'`，Nim 成为一个完全独立的交叉编译器。 

静态与动态：musl 静态构建是常规的； glibc-linked 默认是动态的； Windows MSVC 和 MinGW 均受支持。 

## §4 运行时

 内存管理可以通过选择`--mm:`:

 -`--mm:orc`（自 2.0 起默认）：引用计数加上“尝试删除”循环收集器。 处理周期，无跟踪，确定性延迟。 
-`--mm:arc`：仅引用计数，无循环收集器。 代码更小，速度更快，但会泄漏周期。 当您控制数据形状时推荐使用。 
-`--mm:atomicArc`：线程安全的 ARC，Nimony 正在积极开发的唯一内存管理策略。 
-`--mm:none`： 手动的。 
- 旧版 GC（refc、markandsweep、boehm、go）仍然可选，但已弃用。 

Nim 运行时很小：只有几 KB 的 C 代码，用于 GC 挂钩、异常机制和字符串/序列原语。 FFI 是直接 C 调用`importc`杂注； 调用 C 本质上是免费的。 C++ 类可以通过`importcpp`杂注。 JavaScript 互操作通过`importjs`。 

linux-x86_64 上的 Hello-world 大小`nim c -d:release --opt:size --passL:-s`：大约 50-80 KB 静态链接到 musl，25 KB 动态链接到 glibc，没有 GC，`--mm:none`。 启用 ORC 并使用一些 stdlib 后，预计约为 150 KB。 与 Zig 相当，比 Crystal 小。 

## §5 状态（2026 年 5 月）

 Nim 2.2.0（2024 年 10 月）是稳定版本； 2.2.x 补丁继续。 Nim 2.4 处于测试阶段。 最大的战略举措是 Nimony，维护者将其定位为 Nim 3.0。 生产用户包括 Status.im（以太坊客户端）、Faststream、NimSkull（一个分支）和一个重要的嵌入式系统社区。 

性能：通常在优化 C 的 5% 到 15% 之内，因为主机编译器在 Nim 生成的 C 源代码上完成了繁重的工作。 ARC/ORC 在适合的工作负载方面与 Rust 的引用计数模式具有竞争力。 

已知的限制：文档不完整； 标准库质量参差不齐； C 后端生成难以阅读的 C 源代码（如果必须调试它，则会存在维护风险）； 一些特定于 ARC/ORC 的代码生成错误持续存在于 2.2 中（开放问题 #24586、#24578 等）； 繁重的通用/宏代码的编译时间可能会很慢。 

## §6 Mochi 适配说明

 Nim 是“编译为 C，小型化”的典型示例，Mochi 应该权衡 LLVM (Crystal) 和自托管后端 (Zig) 路线。 要复制的图案：

 - 编译为 C 作为 v1 后端。 Mochi 可以发射便携式 C`compiler3`并使用主机工具链。 优点：Mochi 分布小，平台覆盖即时。 缺点：更难调试，没有 C 胶水就没有 FFI 回到 Go。 
- ARC/ORC 作为 GC 选项。 MEP-42 可以在现有的 Arena 旁边提供一个确定性的引用计数分配器，反映 Nim 的`--mm:arc`适用于可预测延迟的工作负载。 
- 每个构建的内存管理开关：`mochi build --gc=arc|orc|tracing|none`。 这将 GC 决策与语言语义分离，这正是 Nim 所做的。 
- NIFC 作为 Mochi 静态 IR 格式的模型。 如果 Mochi 想要增量编译，则显式文本 IR（Nim 的 NIF/NIFC）比序列化二进制 IR 更容易调试和使用。 
- Nimony 的“前端屏蔽工具”（Nifler）+“lowerer”（Hexer）+“后端”（NIFC gen）的拆分是比当今的整体编译器更干净的架构； 如果 MEP-42 增长 MEP-43+（增量式 IDE 工具），这就是我们要走向的形状。 

受影响的 Mochi 文件：`compiler3/backend_c/`（新的），`runtime/vm3/arc.go`（新的 RC 分配器），以及文本 IR 规范文档。 

## §7 MEP-42 的开放问题

 1.“emit C”是 Mochi 可接受的 v1 后端，还是规范要求直接原生发射？ 
2. Mochi公开了哪些GC模式？ ARC、ORC、追踪、竞技场、无（选择一个子集）。 
3. 我们现在采用文本IR（NIF 式），还是推迟到稍后的MEP？ 
4. 如何与主机C编译器可移植地集成？ 配置一次，跨平台发布？ 
5. Nim 没有用于 stdlib 的托管 FFI shim； 一切都经过 importc。 Mochi 的 Go-stdlib FFI 可能需要自己的模式。
