---
title: "V语言"
description: "受 Go 影响的静态类型语言，默认发出 C，具有实验性本机和 LLVM 后端以及多模式内存模型。"
tags: ["native-codegen", "aot"]
weight: 70
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 项目主页：https://vlang.io/
 - 来源：https://github.com/vlang/v
 - 常见问题解答：https://github.com/vlang/v/wiki/FAQ
 - 内存管理文档：https://docs.vlang.io/memory-management.html
 - 本机后端讨论：https://github.com/vlang/v/discussions/13675
 - 架构 wiki（DeepWiki 概述）：https://deepwiki.com/vlang/v
 - 作者：亚历山大·梅德维尼科夫（Medvednikov），爱沙尼亚。 2019 年首次公开发布，MIT 许可证，2026 年 5 月测试版。作为 2025 年 TIOBE 指数的进入者而引人注目。 

## §2 架构

 V的管道：

 1. 解析器 → AST。 解析器是手写的，并将单遍单文件解析作为性能预算。 
2. Checker 进行名称解析和类型检查。 V 的类型系统故意很小（没有隐式转换，早期 V 中没有泛型，现在是部分泛型）。 
3. 然后编译器分派到几个后端之一：
 - **C 后端（默认和生产）。** 发出人类可读的 C 源代码，然后调用`tcc`,`gcc`,`clang`， 或者`msvc`。 
- **原生后端。** 直接发出机器代码，无需通过 C。目标是 2026 年 5 月的 x86_64 ELF、Mach-O 和 PE，部分为 aarch64。 DeepWiki 架构页面将“本机后端：架构支持”和“本机后端：二进制格式”描述为两层。 
- **JavaScript 后端。** 为浏览器/Node 发出 JS。 
- **Go 后端。** 发出 Go 源代码（实验性）。 
- **LLVM 后端。** 社区开发。 
4. 构建系统通过将生成的 C 拆分为许多文件来处理并行编译。 

战略态势是：用于生产的 C 后端（将优化委托给 gcc/clang），`tcc`对于亚秒级调试构建，本机后端作为未来的对冲，以完全放弃 C 依赖。 V 在编译时间上推销自己：在开发者笔记本电脑上“在一秒内完成自身编译”。 

## §3 目标和平台（2026 年 5 月）

 所选 C 编译器支持的任何内容。 官方：linux-x86_64/arm64、macos-x86_64/arm64、windows-x86_64、freebsd、openbsd、netbsd、dragonfly、solaris、android（通过 NDK）、iOS（通过 Xcode）、通过 emscripten 或直接使用 wasm。 本机后端目前覆盖较小的矩阵。 

交叉编译使用底层C交叉编译器。`v -os linux ...`如果您有 Linux，则可以使用 macOS`cc`（通常`zig cc`）。 预制V船`tcc`通过 vlang/tccbin 存储库生成二进制文件，因此默认调试版本不需要主机上的任何内容。 

链接：默认针对系统 libc 动态链接。`-prod`通过所选的 cc 实现优化；`-skip-unused`在 C 发射之前在 IR 级别执行死码消除。 

## §4 运行时

 四种内存管理模式，每个版本均可选择：

 - **GC（默认）。** Boehm-Demers-Weiser 保守 GC，与 Crystal 使用的库相同。 禁用与`-gc none`。 
- **自动自由（`-autofree`).** 编译器插入`free()`基于生命周期分析的调用； 剩余的约 5% 被后备 GC 捕获。 仍然是 WIP，不是默认的。 
- **手动的 （`-gc none`).** 调用者管理内存； 对于嵌入式很有用。 
- **竞技场（`-prealloc`).** 凹凸分配器，在进程退出时释放。 针对编译器和短期批处理工具。 

线程是通过 V 的`spawn`关键字和一个基于 pthreads/Win32 线程构建的小型运行时。 FFI到C是一流的故事：`#include "header.h"`+`fn C.foo() int`并且您正在调用 C。C、C++、JavaScript 和 Python 都存在可选的绑定生成器。 

linux-x86_64 上的 Hello-world：大约 100 KB 与 Boehm GC 动态链接（`-prod`）； 大约 20–40 KB`-gc none`和`-skip-unused`; 小于 10 KB`-prod -gc none -skip-unused`和外部剥离。 本机后端可以生成更小的工件，但 stdlib 覆盖范围有限。 

## §5 状态（2026 年 5 月）

 V 仍正式处于测试阶段。 生产用户包括 VOSCA 的云工具、ttytter 风格的 CLI 和一些游戏开发项目。 Vinix 内核是用 V 编写的。值得注意的采用：Wails（流行的 Go GUI 工具包）已经尝试了 V 绑定。 

在 C 后端运行时，性能为“C 级”`-prod`（因为它实际上是 C，由 gcc/clang 优化）。 如今，本机后端落后了 2-4 倍。 Autofree 的寿命分析仍被认为是实验性的，不建议用于生产用途。 

已知的局限性：文档和工具落后于语言的营销； 一些宣传的功能（全自动、完整的本地后端）正在开发中； 泛型支持是部分的； 该项目历来在网络讨论中因承诺多于实际交付而备受争议。 然而，人们普遍认为 C 后端可以工作并且速度很快。 

## §6 Mochi 适配说明

 V 与 Mochi 最相关的课程是关于后端选择和多模式内存的实用主义：

 - 发出 C 作为默认后端，`tcc`为了快速迭代，使用 gcc/clang 进行发布。 Mochi 可以提供相同的“双 cc 策略”：一个小型嵌入式`tcc`为了`mochi run`/iteration，交给主机 gcc/clang 进行`mochi build --release`。 这为开发提供了亚秒级的编译时间，而不会牺牲生产性能。 
- 多模式内存管理按构建公开，而不是按源文件公开。 V 的`-gc`,`-autofree`,`-prealloc`标志是一个干净的用户体验。 Mochi 可以采用相同的表面，映射到其现有的竞技场分配器和未来的跟踪/RC 选项。 
- 保持人类可读的碳排放。 V 生成的 C 是故意可读的，因此用户可以对其进行调试。 Mochi 也应该这样做； 对于 Mochi 无法安装工具链的地方，可读 C 也是一种可行的分发格式（例如，将生成的 C 作为 tarball 发送）。 
- 推迟本机后端。 V 的经验表明，原生后端是一个多年的项目； Mochi 不应阻挡 MEP-42。 首先发布 C 后端，然后再添加本机（如果有的话）。 

受影响的 Mochi 文件：`compiler3/backend_c/`（新的），`runtime/vm3/gc/`（多模式分配器），以及 CLI 中的构建标志矩阵。 

## §7 MEP-42 的开放问题

 1. 捆绑`tcc`（像 V 那样）即时编译和运行，还是完全依赖主机 cc？ 
2. 我们是否公开所有四种 V 型内存模式，还是选择较小的一组？ 
3. 生成的 C 应该是一流的输出（mochi-to-C 作为产品）还是严格意义上的中间输出？ 
4. V 的业绩记录（承诺 > 交付）是 MEP-42 路线图声明的警示故事。
