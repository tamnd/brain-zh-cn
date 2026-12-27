---
title: "WebAssembly 模块二进制格式"
description: ".wasm 容器，加上组件模型二进制和 WAT 文本格式。"
tags: ["native-codegen", "formats"]
weight: 40
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - WebAssembly 核心规范 3.0，二进制格式章节：https://webassemble.github.io/spec/core/binary/index.html。 
- 组件模型二进制格式：https://github.com/WebAssembly/component-model/blob/main/design/mvp/Binary.md。 
- WAT（文本格式）参考：https://webassemble.github.io/spec/core/text/index.html。 
- 自定义部分约定（名称部分、源映射）：https://github.com/WebAssembly/design/blob/main/BinaryEncoding.md#name-section。 
- WASI Preview 2 世界和接口：https://github.com/WebAssembly/WASI/tree/main/wasip2。 
- Wabt（WebAssembly 二进制工具包）：https://github.com/WebAssembly/wabt。 
- Binaryen（优化器和工具包）：https://github.com/WebAssembly/binaryen。 

## §2 机制/规格

 Wasm 模块以 8 字节前导码开头：magic 0x00 0x61 0x73 0x6D（“\0asm”），后跟版本 0x01 0x00 0x00 0x00（当前稳定版本，自 MVP 以来未更改）。 

然后是一系列节，每个节：1 字节节 ID、ULEB128 节大小、节有效负载。 

标准节 ID（按规范顺序，但仅要求二进制文件有效且不会错误交错）：

 - 0 = 自定义（任何位置的任何数字）。 用于名称部分、源映射、生产者信息、调试信息。 
- 1 = 类型。 函数类型列表（参数类型、结果类型）。 在 Wasm 3.0 GC 中，此部分还声明了结构体、数组和递归类型组。 
- 2 = 导入。 外部导入（函数、表、内存、全局变量）。 每个条目：模块名称、字段名称、种类、类型描述符。 
- 3 = 功能。 将函数索引（模块内）映射到类型索引。 
- 4 = 表。 参考表（func refs、externrefs、GC refs）。 
- 5 = 内存。 线性存储器（初始页、可选最大页、可选共享标志、可选 i64 地址类型标志）。 
- 6 = 全局。 具有初始值设定项表达式的可变/不可变全局变量。 
- 7 = 导出。 公共符号。 
- 8 = 开始。 实例化时自动调用的函数的索引。 
- 9 = 元素。 表初始值设定项。 
- 10 = 代码。 函数体（第 3 节中声明的每个函数一个）。 每个主体：局部声明（计数 + 类型对）+ 以 0x0B 结尾的表达式字节。 
- 11 = 数据。 内存初始化程序（主动或被动）。 
- 12 = 数据计数。 如果大容量内存指令引用数据段，则为必需。 
- 13 = 标签。 异常标签（Wasm 3.0 异常处理）。 

所有整数均为 LEB128（根据需要有符号或无符号）。 浮点数是小尾数 IEEE-754。 字符串为 UTF-8，带有 ULEB128 长度前缀。 

### 指令编码

 每条指令都是一个 1 字节操作码（通过用于 GC 的前缀字节 0xFB、用于非捕获转换/大容量内存的 0xFC、用于 SIMD 的 0xFD、用于线程/原子的 0xFE 进行多字节扩展）。 立即数（内存参数、本地索引、类型索引等）遵循 LEB128 或浮点数。 

控制流操作码携带块类型立即数（值类型、空结果或多值的类型索引）。 块/循环/如果打开一个结构化区域，则终止于`end`（0x0B）。 分支是相对的（目标是标签深度）。 

### 自定义感兴趣的部分

 -`name`：函数和本地名称（由堆栈跟踪和调试器使用）。 
-`producers`：语言和工具链识别（Mochi 应该在这里写自己）。 
-`target_features`：生产者使用的功能标志（可变全局变量、SIMD 等）。 
-`external_debug_info`/`build_id`：新兴的 DWARF-via-custom-section 约定。 

### 组件模型二进制文件

 组件是包裹在不同序言中的 Wasm 模块：

 - Magic 0x00 0x61 0x73 0x6D（相同），版本 0x0D 0x00 0x01 0x00（组件模型版本与核心 Wasm 不同）。 
- 然后是一系列部分：核心模块、核心实例、核心类型、组件、实例、别名、类型、规范、开始、导入、导出、值。 

组件将多个核心模块与类型化接口（在 WIT 中定义，WebAssembly 接口类型）粘合在一起。 这`canon`截面桥接核心类型和组件类型（降低和提升）。 

### WAT 文本格式

 S-表达式语法。 可通过 wabt 以二进制形式进行往返 (`wat2wasm`和`wasm2wat`）。 用于手写测试、调试和规范文档中的小示例。 

## §3 平台覆盖范围（2026 年 5 月）

 浏览器通过 JavaScript WebAssembly API 使用 Wasm 模块（`WebAssembly.compile`,`WebAssembly.instantiate`）。 独立运行时（Wasmtime、WAMR、Wasmer、WasmEdge）直接加载 .wasm 文件。 边缘平台（Cloudflare Workers、Fastly Compute@Edge、Fermyon Cloud）接受原始模块或组件。 

WASI 组件是跨运行时 Wasm 的包格式：通过 WIT 声明其主机接口要求的单个 .wasm 文件。 

## §4 当前状态（2026 年 5 月）

 - Wasm 3.0 二进制格式于 2025 年 9 月最终确定：GC 类型编码、异常标签、内存 64、尾部调用操作码、宽松的 SIMD 操作码、多内存全部标准化。 
- 组件模型规范是 MVP 后的版本，并为 WASI 1.0 里程碑稳定。 
-“名称”自定义部分通用； “生产者”越来越普遍。 
- 自定义部分中的 DWARF 是事实上的调试格式； Chrome DevTools、Wasmtime 和 wizer 都使用它。 
- 文本格式（WAT）自MVP以来没有改变； 新的指令只会获得新的关键字。 

## §5 Mochi 的工程成本

 所有格式中最低的。 整个二进制规范大约有 50 页 LEB128 + 标记部分。 Mochi 可以用几千行 Go 编写一个完整的发射器，无需任何第三方库。 

必备：类型、导入、函数、代码、导出、内存或 GC 类型，具体取决于后端选择。 第一个针对 WasmGC 的完整发射器的工作时间约为 2 周。 

应该有：用于堆栈跟踪的名称部分、用于工具识别的生产者部分、如果 Mochi 需要模块初始化代码则开始部分。 

锦上添花：组件模型包装（仅当 Mochi 想要一流的 FFI 时）。 DWARF 自定义部分（用于调试）。 源映射（用于浏览器调试）。 

验证：每个 Mochi 发出的模块都应该往返`wasm-validate`（来自wabt）在CI中。 验证器捕获类型错误、格式错误的 LEB128、损坏的控制流等。 

## §6 Mochi 适配说明

 编译器3获得了`backend/wasm`包裹。 两个代码路径：

 1. WasmGC 后端：将 Mochi 类型声明为 Wasm 结构/数组类型。 Mochi 值成为类型化引用，由引擎 GC 管理它们。 完全绕过运行时/vm3 arena。 
2. 线性内存后端：将runtime/vm3 arena编译成Wasm线性内存。 Mochi 的 Cell 处理方式与本机代码中的处理方式相同。 更重，但与 MEP-40 的设计字面意思相符。 

对于 WasmGC 的第 1 阶段，runtime/vm3 arena 未使用； Wasm 引擎成为竞技场。 Cell 句柄（8 个字节）映射到 anyref 或类型化（struct $cell）引用。 

要发出的自定义部分：

 -`name`：Mochi 函数和堆栈跟踪的本地名称。 
-`producers`：语言=mochi，版本=<版本>，处理者=<工具链>。 

## §7 MEP-42 的开放问题

 1. WasmGC（Wasm 3.0）与线性内存？ 已在目标文件 06 中讨论。建议阶段 1 采用 WasmGC。 
2. 第一阶段的组件还是核心模块？ 推荐第一阶段核心模块； WASI 1.0 发布时第 2 阶段的组件。 
3. 调试信息：自定义部分中的 DWARF（适用于 Chrome DevTools 和 Wasmtime）与源映射（仅适用于浏览器）？ 第2阶段推荐DWARF； 第一阶段没有调试信息以保持模块较小。 
4. Mochi 测试套件中的 WAT 往返？ 推荐是； 便宜并尽早发现编码错误。 
5. 验证工具：购买 wasm-validate，还是提供 Go 验证器？ 建议在第一阶段掏钱； 稍后考虑供应商。
