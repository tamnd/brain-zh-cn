---
title: "Go 运行时作为库"
description: "cgo、c-shared、c-archive：将 vm3 保留在 Go 中并从本机代码调用它。"
tags: ["native-codegen", "runtime"]
weight: 40
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - cgo 包文档：https://pkg.go.dev/cmd/cgo
 - 运行时/cgo：https://pkg.go.dev/runtime/cgo 和 https://go.dev/src/runtime/cgo/
 - 构建模式文档：https://pkg.go.dev/cmd/go#hdr-Build_modes
 - Cgo 成本分析（Cockroach Labs）：https://www.cockroachlabs.com/blog/the-cost-and-complexity-of-cgo/
 - Go 1.22 发行说明：https://go.dev/doc/go1.22
 - 许可证：BSD 3-clause（Go 本身）。 
- 由 Google 的 Go 团队和大型社区维护。 

## §2 机制/功能

 Go 支持三种相关的跨语言构建模式：`-buildmode=c-archive`生成一个静态库（`.a`在Unix上，`.lib`在 Windows 上）将 Go 定义的函数公开为 C 可调用符号。 Go 运行时（调度程序、GC、goroutines）在第一次调用时延迟初始化。 该存档可以链接到任何 C/C++ 程序。`-buildmode=c-shared`生成一个共享对象（`.so`/`.dylib`/`.dll`）具有相同的调用约定。 对于插件和`dlopen`来自其他语言（Python、Ruby 等）。`-buildmode=exe`（默认）加上`import "C"`让 Go 程序在同一二进制文件中调用 C，反之亦然。 

在每个 cgo 方向上，每次调用都会跨越“系统堆栈”边界：Go 运行时维护小型 goroutine 堆栈（通常为 2 KB 按需增长），而 C 则期望真正的操作系统线程堆栈（在 Linux 上通常为 8 MB）。 cgo 在每次转换时都会切换堆栈。`runtime/cgo`是实现开关的包：`_cgo_init`,`cgocall`,`cgocallback`,`x_cgo_getstackbound`。 在 c 存档负载上，`_cgo_init`每个进程调用一次；`runtime.rt0_go`然后运行通常的 Go 初始化序列（调度程序启动、GC 初始化、包初始化函数）。 This is the famous "Go runtime startup".

 ## §3 平台覆盖范围（2026 年 5 月）

 c-archive 和 c-shared 支持 Go 的所有 1 层端口：

 - Linux/{amd64、arm64、arm、386、ppc64le、riscv64、s390x}
 - 达尔文/{amd64，arm64}
 - windows/{amd64, arm64, 386}
 - freebsd/{amd64、arm64}
 - openbsd、netbsd

 在 android/ios 上不太完整，但可以通过 gomobile 流程工作。 

任何可以编译 Go 的主机都可以通过以下方式为任何支持的目标构建 c 存档`GOOS=... GOARCH=... go build -buildmode=c-archive`。 cgo交叉编译需要一个目标感知的C编译器（通常是`zig cc -target ...`就可以了）。 

## §4 当前状态（2026 年 5 月）

 Go 1.24（2025 年初）和 Go 1.25（2025 年 8 月）延续了让 cgo 更快、更正确的趋势，但 cgo 开销仍然是已知的成本。 Go 1.22.5（2024 年 7 月）cgo 回归 (https://github.com/golang/go/issues/68587) 显示，当 glibc 运行时，每次调用的 cgo 成本可能会激增`pthread_getattr_np`解析`/proc/self/maps`通过`sscanf`，占用了病态共享呼叫者 76% 的呼叫时间。 修复措施改善了这一点，但并未消除它。 

稳定状态下的每次调用开销，2026 年 5 月：x86_64-linux 上的每个 cgo 调用大约需要 50 到 200 ns，具体取决于方向（Go-calls-C 与 C-calls-Go）以及是否触发 goroutine 堆栈增长。 纯 Go 调用大约需要 1 到 2 ns。 因此，cgo 比原生 Go 调用大约慢 50 倍到 100 倍。 

运行时启动成本：在现代机器上，Go 运行时初始化大约需要 1 到 5 毫秒，主要由`runtime.schedinit`和 GC 启动。 对于长时间运行的服务器来说，这是无关紧要的； 对于每秒调用多次的 CLI 工具来说，这是主要成本。 

生产用户：部署了大量Go编写的共享库。 值得注意的例子包括`kubectl`插件表面，`tailscale`的嵌入式库形式，Python 和 Rust 生态系统中使用的几个 CGo 加载的 Go 模块。 

## §5 Mochi 的工程成本

 这是阻力最小的路径。 Mochi 已经在 Go 中实现了 vm3。 如果我们将 vm3 保留在 Go 中并发出通过 cgo 调用它的本机代码，我们会得到：

 - Go 的所有 GC、goroutine 调度程序、通道、网络轮询器、文件 I/O 都是免费的。 
- Mochi 标准库可以保留其现有的 Go 实现。 
- 我们只需要一个薄本机代码表面：大致“用这些参数调用这个 Mochi 函数”。 

费用：

 - 每个 Mochi 到 vm3 的调用都是一个 cgo 调用。 如果 Mochi 发出的本机代码正在执行细粒度工作并频繁回调到 vm3，则 cgo 成本将占主导地位。 
- 启动成本是不可避免的：在第一个本机指令运行之前大约 3 毫秒。 
- 输出二进制文件必须包含 Go 运行时（至少 1.5 MB）以及所有导入的 Go 包。 
- Windows 上的 cgo 历来滞后； 今天它可以工作，但有一些关于信号处理和 SEH 异常的警告。 
- 交叉编译更难。 我们需要一个用于目标的 C 交叉编译器，以及匹配的标头。 

该模式是第一阶段的垫脚石，而不是第二阶段的目标。 第 2 阶段计划的目标应该是“根本不需要 Go 运行时的本机代码”，这意味着用 Mochi 编译的 C 或独立代码重写运行时助手（请参阅`runtime/05_no_libc_freestanding.md`）。 

## §6 Mochi 适配说明

 对于 MEP-42 第 1 阶段，推荐的脚手架：

 1. 构建`runtime/vm3`作为 c 存档：`go build -buildmode=c-archive -o libmochivm3.a ./runtime/vm3/...`。 
2. Mochi 发出的本机代码调用一个小表面：`mochi_run_bytecode`,`mochi_alloc`,`mochi_free`等，导出为`//export`指令。 
3. 本机代码执行本机方便的操作（算术、热循环、寄存器分配的局部变量），并回调 vm3 来处理需要 Go 运行时的操作（GC 管理的分配、通道操作、网络 I/O）。 
4. 链接步骤使用平台的`cc`司机结合我们本土`.o`带有 Go c-archive 的文件。 
5.相关的Mochi文件是`runtime/vm3/vm.go`,`runtime/vm3/program.go`，以及一个新的`runtime/vm3/export.go`这增加了`//export`垫片。 

第 2 阶段可能会将运行时完全移出 Go。 第一阶段保留它。 

这`tools/cosmo/cosmo.go`适用“驱动外部工具链”的先例； 新的路径是“开车`go build -buildmode=c-archive`再加上平台`cc`”。

 ## §7 MEP-42 的开放问题

 - 我们是否接受第一阶段约 3 毫秒的启动成本？ 对于每秒多次构建程序的编译器来说，这是真实的，但对于最终用户程序来说，这是不可见的。 
- 我们希望从本机代码调用多少 Mochi 运行时，而不是从 vm3 调用？ CGO 成本表明“尽可能少”。 
- 我们是否将 Mochi 函数公开为 C 可调用符号，以便将 Mochi 嵌入到其他应用程序中？ （c-共享用例。）
 - 第 2 阶段：我们是否用 Mochi-or-Rust-or-C 重写 vm3 内部结构，以便完全放弃 Go 运行时依赖？ 

资料来源：
 - [运行时/cgo包](https://pkg.go.dev/runtime/cgo)
 - [Go 构建模式](https://pkg.go.dev/cmd/go#hdr-Build_modes)
 - [Cgo 的成本和复杂性（Cockroach Labs）](https://www.cockroachlabs.com/blog/the-cost-and-complexity-of-cgo/)
 - [Go 1.22 发行说明](https://go.dev/doc/go1.22)
 - [Go 问题 68587：1.22.5 中的 cgo 性能回归](https://github.com/golang/go/issues/68587)
 - [Go cmd/link c-archive 问题 54331](https://github.com/golang/go/issues/54331)
