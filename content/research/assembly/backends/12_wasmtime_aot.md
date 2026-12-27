---
title: "Wasmtime AOT 作为 Mochi 的代码生成后端"
description: "“Mochi → Wasm → wasmtime 编译 → 本机”：跳过后端，使用 wasm 生态系统。"
tags: ["native-codegen", "backends"]
weight: 120
date: 2026-05-18T18:11:03+07:00
---

## §1 出处
 - 项目主页：https://wasmtime.dev/
 - 来源：https://github.com/bytecodealliance/wasmtime
 - AOT 文档：https://docs.wasmtime.dev/examples-pre-compiling-wasm.html
 - CLI 选项：https://docs.wasmtime.dev/cli-options.html
 - WASI Preview 2 启动（投票于 2024 年 1 月 25 日）：https://eunomia.dev/blog/2025/02/16/wasi-and-the-web assembly-component-model-current-status/
 - 字节码联盟博客：https://bytecodealliance.org/articles/
 - Wasmtime v25 版本：WASI 0.2.1、用户堆栈映射、扩展常量。 
- Wasmtime v27 发布：完成 Wasm GC、PyTorch wasi-nn 后端。 
- Wasmtime v35 版本：Winch 中的 AArch64 支持，以及组件模型和自定义页面大小（根据 https://bytecodealliance.org/articles）。 

## §2 机制
 你带了一个 Wasm 模块。`wasmtime compile`读取它，在每个函数上运行 Cranelift（或用于快速第 0 层的 Winch），然后写入`.cwasm`文件：一个 ELF 形状的容器，保存本机机器代码以及 Wasmtime 运行时所需的元数据。 在部署时，`wasmtime run --allow-precompiled foo.cwasm`mmap 是文件并跳转到预编译代码，而无需重新运行编译器。`.cwasm`**紧密结合**到：
 1. 生成它的 Wasmtime 版本。 
2. 精确的发动机`Config`（启用建议、内存模型、信号处理）。 
3. 目标三元组（例如，`aarch64-unknown-linux`）。`wasmtime explore`生成 wasm 到本机映射的 HTML 可视化工具。`wasmtime serve`运行预编译的 HTTP 组件。 

出于 Mochi 的目的，模型是： **Mochi 编译为 Wasm； Wasmtime 将 Wasm 编译为本机**。 Mochi 避免编写本机后端。 

## §3 目标覆盖范围（2026 年 5 月）
 支持的本机目标`wasmtime compile`:
 - x86_64 Linux、macOS、Windows。 
- AArch64 Linux、macOS、Windows。 
- RISC-V RV64GC Linux。 
-s390x Linux。 

这与 Cranelift 的覆盖范围完全匹配，因为 Wasmtime 使用 Cranelift 进行 AOT。 

对象容器：自定义 ELF 风格`.cwasm`格式。 里面的字节是本机机器代码，带有 Wasmtime 特定的蹦床，用于导入、陷阱、内存访问。 

WASI Preview 2（组件模型、wasi-cli、wasi-http、wasi-io、wasi-filesystem、wasi-sockets、wasi-clocks、wasi-random）正在发布。 WASI Preview 3（异步，流作为值）即将推出（https://techbytes.app/posts/wasm-components-wasi-preview-3-edge-optimization-2026/）。 

## §4 制作/语言采用状态（2026 年 5 月）
 Wasmtime AOT 是以下产品的生产代码路径：
 - **快速计算@Edge**：每个客户模块都经过预编译。 
- **Fermyon Spin**：部署时预编译是默认设置。 
- **Shopify**：函数编译管道。 
- **Microsoft Hyperlight**：无服务器 wasm 执行器。 
- **wasmCloud、wasmEdge 互操作**、各种 Kubernetes wasm 运行时。 

许多语言都以 Wasm 为目标：Rust、C/C++（通过 wasi-sdk）、Go（通过 TinyGo 或即将推出的 GOOS=wasip2）、Zig、AssemblyScript、Swift、Java（通过 TeaVM 和 CheerpJ）、.NET（.NET 10 中的 Wasm AOT，根据媒体“WebAssembly .NET 10 Runtime Revolution”）、Python（CPython wasmtime 端口）、Ruby (mruby-wasm)、JavaScript (通过 Static Hermes、Jaws)。 其中任何一个都可以预编译`wasmtime compile`。 

许可证：Apache 2.0，带有 LLVM 例外。 

性能：Wasm-via-Cranelift 比原生 C 慢大约 1.5-2.5 倍`-O2`。 明显比解释快，在 JIT 友好代码上比 JS V8 TurboFan 稍慢，比 V8 Liftoff 基线快。 

## §5 Mochi 的工程成本
 - **二进制足迹**：Mochi 船`.wasm`（小，通常是 KB 级）。 用户安装`wasmtime`单独（~70-100 MB）。 或者，Mochi 会预编译`.cwasm`每个目标，通过嵌入 Wasmtime 运行时在运行时跳过 wasmtime。 
- **构建复杂性**：Mochi 的编译器需要 Wasm 后端。 选择：
 1. 发出 Wasm 文本（`.wat`）并支付给`wasm-tools`组装。 
2. 直接使用 Go 库（如 https://github.com/tetratelabs/wabin 或 https://github.com/bytecodealliance/wasm-tools）发出 Wasm 二进制文件（Rust，需要 cgo）。 
3. 发出C并使用Emscripten或wasi-sdk的Cla​​ng。 
- **许可证**：Apache 2.0 LLVM 异常。 
- **交叉编译**：微不足道。 Wasm 是 IR； 每主机本机编译是一个部署步骤。 
- **调试**：Wasm DWARF 支持正在改进，但仍然很粗糙； 本机调试`.cwasm`很穷。 
- **运行时启动**：预编译`.cwasm`实例化是亚毫秒级的。 

## §6 Mochi 适配说明
 一个`compiler3/emit/wasm`包会降低compiler3 IR（`/Users/apple/github/mochilang/mochi/compiler3/ir`）转换为 Wasm 二进制格式。 Mochi 的 vm3 类型 Cell 布局映射到 Wasm i64（带有一些位打包）加上 Wasm GC 结构（现在在 Wasmtime v27+ 中稳定）。 三组寄存器文件成为 Wasm 本地文件。 

触及的文件：
 - 新`compiler3/emit/wasm/`包（约 2000-3000 行 Go）。 
- 新的`runtime/wasm/`用于嵌入 wasmtime 的包装器（如果我们想要进程内执行）。 
- 现有的`compiler3/opt`IR 优化保持不变； Wasm 获得了相同的 SSA 风格的 IR。 

这是**实现“每个平台上的 Mochi 二进制文件”的最务实的路径**，因为它将本机代码生成问题转移到资金充足、经过充分测试的项目。 

## §7 MEP-42 的开放问题
 - **仅 Wasm 还是 Wasm 加本机？** 如果 Mochi 首先针对 Wasm，则本机二进制故事是“wasmtime 编译您的 wasm”。 如果用户不喜欢 wasmtime 依赖项，我们无论如何都需要一个本机 AOT 路径。 
- **Wasm GC 与无 GC**：Mochi 的 vm3 已键入 arenas； 映射到 Wasm GC（现在稳定）免费为我们提供了一个托管堆，但将我们与 GC 感知的运行时联系在一起。 如果没有 GC，我们就在线性内存中手动管理内存。 
- **组件模型**：wasi-p2 组件组成。 Mochi 模块作为组件，可以让 Mochi 代码与 wasm 端的 Rust、Go、Python 进行干净的互操作。 值得考虑。 
- **`.cwasm`便携性**：a`.cwasm`是特定于主机的。 Mochi 传送每个架构的预编译二进制文件非常简单； 提供一个便携式 Wasm 并要求用户预编译也可以。 
- **工具链依赖性**：用户需要`wasmtime`在 Mochi 中安装或嵌入 wasmtime。 通过 Go 的 FFI 嵌入的 wasmtime 有一定程度的参与（没有一流的 Go 绑定，但存在 C API）。 
- **结论**：对于第一阶段，这是**单一最高杠杆后端选择**，因为它一次性为我们提供了 x86_64+arm64+riscv64+浏览器。 对于不需要 wasmtime 的用户，与 C-as-target 配对。
