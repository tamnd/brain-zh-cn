---
title: "WebAssembly 的源映射和 DWARF"
description: "调试 Wasm 的两种相互竞争的方法，以及为什么 DWARF 在 Chrome 中获胜。"
tags: ["native-codegen", "debug"]
weight: 30
date: 2026-05-18T18:13:12+07:00
---

## §1 出处

 - Chrome DevTools Wasm DWARF 文档：https://developer.chrome.com/docs/devtools/wasm/
 - Chrome 博客 (2020)“改进的 WebAssembly 调试”：https://developer.chrome.com/blog/wasm-debugging-2020
 - Chrome 博客（2019）前身：https://developer.chrome.com/blog/wasm-debugging-2019/
 - C/C++ DevTools 支持扩展：https://chrome.google.com/webstore/detail/cc++-devtools-support-dwa/pdcpmagijalfljmkmjngeonclgbbannb
 - 源地图 v3 规范：https://sourcemaps.info/spec.html
 - Wasm 扩展中的 DWARF（最初是自定义部分`external_debug_info`并嵌入`.debug_*`部分）：在 https://github.com/WebAssembly/tool-conventions/blob/main/Debugging.md 进行跟踪
 - Node Wasm 调试跟踪器：https://github.com/nodejs/node/issues/37984

 ## §2 机制/功能

 WebAssembly 调试有两种正在运行的格式：

 源映射（较旧的方法）最初是为缩小的 JavaScript 设计的。 它们是一个 JSON 文件，列出了从生成代码（文件、行、列）元组到原始（文件、行、列）元组的映射。 映射经过 VLQ 编码以保持 JSON 较小。 Wasm 模块可以通过以下方式引用源映射`sourceMappingURL`自定义部分（名称和 URL）。 

Wasm 的源映射有硬限制：它们无法描述类型、变量布局、范围或“.wasm 中偏移量 N 处的字节来自文件 F 的第 L 行”之外的任何内容。 对于缩小的 JS 这已经足够了； 对于已编译的 C/C++/Rust/Zig 来说则不然。 

Wasm 中的 DWARF（现代方法）将标准 DWARF 调试部分嵌入 Wasm 模块中，作为名为的自定义部分`.debug_info`,`.debug_line`等。确切的字节布局是标准 DWARF 4/5 布局中描述的`debug/01_dwarf_5.md`。 Wasm 包装器除了将它们放入自定义部分之外没有添加任何内容。 

对于分离的调试信息，`external_debug_info`自定义部分（一个 URL）告诉调试器从单独的部分获取 DWARF`.wasm`文件。 Emscripten 通过以下方式支持此功能`-gseparate-dwarf=<filename>`。 

Chrome DevTools“C/C++ DevTools Support (DWARF)”扩展是一个特权 DevTools 扩展，它读取嵌入式 DWARF，使用编译为 Wasm 的 LLVM 的 DWARF 库对其进行解码，并向 DevTools 提供源代码级调试所需的源映射、范围和类型信息。 

## §3 平台覆盖范围（2026 年 5 月）

 Wasm 中的矮人：

 - 制作人：Emscripten (`emcc -g`), 铿锵 (`clang --target=wasm32 -g`), 铁锈 (`-Cdebuginfo=2`），齐格。 
- 消费者：Chrome（带有 C/C++ DevTools 支持扩展）、Firefox（2023 年 Firefox 116 中提供只读 DWARF 支持，并持续改进到 2025 年）、Safari（有限；落后于 Chrome）。 
- Node.js：长期存在的差距（2021 年的问题 37984 仍部分开放）。 源地图有效； 紧急情况下的 DWARF 堆栈帧不显示文件/行。 
- 服务器端：wasmtime 和 wasmer 可以读取 DWARF`wasmtime run --debug`。 

源图：

 - 制作人：Emscripten（与`-gsource-map`），Rust 的 wasm-pack（有限；无 DWARF 转换）。 
- 消费者：每个浏览器 DevTools，加上 Node.js 检查器。 
- 使用案例：缩小但未编译的 Wasm，或作为未安装 DWARF 工具时的后备。 

## §4 当前状态（2026 年 5 月）

 Chrome 114（2023 年 5 月）版本使 DWARF Wasm 调试成为非实验性的：“启用 DWARF 支持”设置默认处于启用状态。 2025 年和 2026 年的后续 Chrome 版本完善了用户体验，添加了容器构建的路径映射，并提高了性能。 

对于 2025 年的 Rust 开发人员来说，C/C++ DevTools Support 扩展是推荐的工具，尽管它是 C/C++ 品牌的（Rust DWARF 兼容）。 wasm-bindgen 工具链在转换 Wasm 时尚未重写 DWARF，这是一个已知的限制，但并不妨碍基本调试。 

性能警告：打开 DevTools 会导致 Wasm“分层”到未优化的版本。 这对于断点和单步执行是必要的，但会使调试时的时序测量不可靠。 

Node.js（2026 年 5 月）：仍然缺乏 Wasm DWARF 堆栈框架符号。 源映射适用于 JS，但不适用于 Wasm 恐慌中的 C++ 源代码行。 这是一个经常被引用的差距。 

## §5 Mochi 的工程成本

 如果 Mochi 有 Wasm 目标（第 2 阶段或第 3 阶段问题），则调试故事是：

 - 在 Wasm 自定义部分中使用 DWARF。 我们为本机目标构建了相同的 DWARF 发射器（请参阅`debug/01_dwarf_5.md`）输出为相同的字节格式。 
- 将生成的字节包装在 Wasm 自定义部分中。 Wasm 自定义部分是长度前缀的名称+字节； 发射微不足道。 
- 记录带有 C/C++ DevTools 支持扩展的 Chrome 是推荐的调试器。 
- 对于没有扩展名的浏览器，也可以选择发出源映射。 

如果我们已经有了 DWARF 发射器，那么成本基本上是免费的。 Wasm 特定的代码是自定义部分包装器。 

这`external_debug_info`分离 DWARF 模式保持运行时`.wasm`小，这对于浏览器下载大小很重要。 

## §6 Mochi 适配说明

 对于 Mochi-to-Wasm 目标：

 1. 重复利用`compiler3/emit/dwarf`从本机路径。 
2. 添加`compiler3/emit/wasm`产生 Wasm 模块（a`Module`节结构参见 https://web assembly.github.io/spec/core/binary/modules.html）。 
3. 将 DWARF 字节连接为 Wasm 模块末尾的自定义部分。 
4. 可选择发出`.wasm.map`基本源文件和行情况的源映射文件。 
5. 将 Chrome + C/C++ DevTools Support 扩展记录为支持的调试环境。 

麻糬已经有了`compiler/wasm`（遗留）并且可以重用一些脚手架。 MEP-42 本机路径和 Wasm 路径共享大部分 DWARF 代码。 

## §7 MEP-42 的开放问题

 - Wasm 是第一阶段目标还是第二阶段目标？ 我的阅读：第 2 阶段或更高版本，首先关注本机二进制文件。 
- 我们是否同时发出 DWARF 和源地图，还是选择其中之一？ 两者都是，因为源地图的边际成本很低。 
- 我们曾经生产过`.dwp`（DWARF 包）用于 Wasm 中的 split-DWARF？ 可能不会； Wasm 自定义部分方法更简单。 
- Node.js 差距：我们是等待 Node 修复 Wasm DWARF，还是只是记录限制？ 

资料来源：
 - [Chrome DevTools：调试 C/C++ WebAssembly](https://developer.chrome.com/docs/devtools/wasm/)
 - [Chrome 博客：使用现代工具调试 WebAssembly (2020)](https://developer.chrome.com/blog/wasm-debugging-2020)
 - [Chrome 博客：改进的 WebAssembly 调试 (2019)](https://developer.chrome.com/blog/wasm-debugging-2019/)
 - [Wasm 工具约定 Debugging.md](https://github.com/WebAssembly/tool-conventions/blob/main/Debugging.md)
 - [源地图 v3 规范](https://sourcemaps.info/spec.html)
 - [Node.js Wasm DWARF 跟踪问题 37984](https://github.com/nodejs/node/issues/37984)
 - [DevTools 的新增功能 (Chrome 114)](https://developer.chrome.com/blog/new-in-devtools-114)
