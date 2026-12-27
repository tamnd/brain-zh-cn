---
title: "网络组装"
description: "Wasm 3.0 (2025) 作为稳定目标，加上 WASI Preview 2/3 和组件模型。"
tags: ["native-codegen", "targets"]
weight: 60
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - WebAssembly 核心规范 3.0：https://webassemble.github.io/spec/core/（W3C 于 2025 年 9 月发布）。 
- Wasm 3.0 发布公告：https://web assembly.org/news/2025-09-17-wasm-3.0/。 
- 功能状态跟踪器：https://web assembly.org/features/。 
- 组件模型规范：https://github.com/WebAssembly/component-model。 
- WASI 路线图：https://wasi.dev/roadmap。 
- WASI Preview 2 标准：https://github.com/WebAssembly/WASI/tree/main/wasip2。 
- Wasmtime 文档：https://docs.wasmtime.dev/。 
- WAMR（WebAssembly 微运行时）：https://github.com/bytecodealliance/wasm-micro-runtime。 

## §2 机制/规格

 Wasm 是一种基于堆栈的虚拟 ISA，具有结构化控制流（无任意跳转；块、循环、if、分支）。 二进制格式是一系列键入的部分：

 - 类型部分（函数签名）。 
- 导入部分（主机导入）。 
- 函数部分（函数索引到类型索引）。 
- 表部分（间接调用的函数参考表）。 
- 内存部分（线性内存定义）。 
- 全球部分。 
- 导出部分。 
- 开始部分（初始化程序）。 
- 元素部分（填充表格）。 
- 代码部分（函数体）。 
- 数据部分（填充内存）。 
- 数据计数部分。 
- 自定义部分（调试信息、名称等）。 

调用约定是隐式的：参数和结果由函数类型描述，运行时将它们从操作数堆栈中推送/弹出。 Wasm 没有可见的寄存器约定； 底层引擎（V8、SpiderMonkey、Wasmtime 等）处理主机的 ABI 降低。 

内存模型：默认情况下，单个线性内存由 i32 寻址（最大 4 GiB）。 Memory64 提案（在 Wasm 3.0 中）允许 i64 寻址（理论上最多 16 EiB）。 

Wasm 3.0 新增内容：

 - 垃圾收集 (WasmGC)：带有 i31ref 标记的整数的结构和数组堆类型。 运行时拥有GC； Wasm 声明布局。 
- 类型化引用：ref 类型描述精确的堆形状，通过 call_ref 实现安全的间接调用。 
- 尾部调用（return_call、return_call_indirect、return_call_ref）。 
- 多重记忆。 
- 异常处理（尝试、抛出、捕获）。 
- 128 位 SIMD（已在 2.0 中完善）。 
- 宽松的SIMD（架构相关的结果以换取速度）。 

WASI Preview 2（截至 2026 年稳定）：组件加上世界/接口模型。 主要 WASI 世界：wasi:cli（CLI 运行程序）、wasi:http（HTTP 代理）、wasi:filesystem、wasi:sockets、wasi:clocks、wasi:random、wasi:io。 

WASI Preview 3（候选版本到 2026 年）：本机异步函数 ABI、一流的 future 和流、简化的 WIT（wasi:http 从 11 种资源类型减少到 5 种）。 线程仍然没有解决。 

## §3 平台覆盖范围（2026 年 5 月）

 浏览器（全部支持 WasmGC 和尾部调用）：V8（Chrome、Edge、Node.js）、SpiderMonkey (Firefox)、JavaScriptCore（Safari，自 2024 年 12 月起支持 GC）。 

服务器/独立运行时：

 - Wasmtime：参考字节码联盟运行时； 自 Wasmtime 43（2026 年 3 月）起支持 WASIp3 快照。 
- WAMR：轻量级，专注于嵌入式； AOT 和解释器模式。 
- Wasmer：商业，注重边缘。 
- WasmEdge：CNCF 项目、云和边缘。 
- 向导引擎：专注于研究的快速就地解释器。 
- Spin (Fermyon)：WASIp2 框架，在 v3.5 中发布了 WASIp3 RC（2025 年 11 月）。 

边缘平台：Cloudflare Workers、Fastly Compute@Edge、Fermyon Cloud、Vercel Edge Functions。 全部支持 WASI 组件。 

嵌入式：ESP32、RP2040 通过 WAMR。 微控制器上的无浏览器 Wasm 已经成熟。 

WASIX：Wasmer 主导的类 POSIX 扩展层； 未标准化，在某些领域与 WASI 竞争。 

## §4 当前状态（2026 年 5 月）

- Wasm 3.0 于 2025 年 9 月标准化，具有九个功能：GC、异常处理、尾部调用、内存 64、多个内存、宽松的 SIMD、类型化函数引用、类型导入、JS-Promise 集成。 
- WasmGC 使 JVM 语言工具链（Kotlin/Wasm、Scala.js、Dart）能够在不捆绑自己的收集器的情况下发布。 
- WASI 0.3.0（预览版 3）预计到 2026 年完成； WASI 1.0 计划于 2026 年推出。 
- Wasm 3.0 使用率占 Chrome 页面加载量的 5.5%（2026 年初），高于前一年的 4.5%。 
- 生产部署：Figma 的渲染引擎、Web 上的 Adob​​e Photoshop、AutoCAD Web、Google Meet 视频处理。 
- 线程：共享内存线程已包含在浏览器规范中，但尚未包含在 WASI 中。 没有具体的发货日期。 

## §5 Mochi 的工程成本

 所有目标中工程成本最低。 Wasm 二进制格式非常简单，无需第三方库即可直接发出。 

1. 发出 Wasm 模块：编写所有标准部分的基本后端大约需要 2-3 周。 参考实现：Go 的`golang.org/x/wasm`（有限）、binaryen 库（C++；可以作为 CLI 调用）、wabt（CLI 工具）和官方规范存储库的参考解释器。 
2. 降低 Mochi 值：如果 Mochi 以 WasmGC (Wasm 3.0) 为目标，则最简单。 然后 Mochi 的类型化 Cell 映射到 anyref / struct 类型，并且主机运行时进行收集。 
3. IO 的 WASI：链接`wasi:cli`,`wasi:filesystem`,`wasi:sockets`等
 4. FFI的组件模型：第一阶段可选，对以后的互操作有价值。 

非 GC 线性内存后端也是可行的，但需要 Mochi 在模块内提供自己的收集器（运行时开销很大）。 

交叉编译很简单：Wasm 是独立于主机的。 Go编译器已经支持`GOOS=wasip1 GOARCH=wasm`。 

## §6 Mochi 适配说明

 编译器3的`backend/wasm`将使用 WasmGC 发出 Wasm 3.0。 MEP-40 8字节Cell句柄不直接映射； 相反，Mochi 会为每个 Mochi 类型声明结构类型，并让引擎处理布局。 runtime/vm3 arena 分配器被完全绕过：Wasm 引擎的 GC 接管。 

对于非 GC 线性内存后端，Mochi 会将运行时/vm3 arena 编译到 Wasm 线性内存中，并通过函数导入将 Mochi 代码调用到其中。 这是一个较重的端口（arena 句柄、Cell 编码和所有类型调度必须在 4 GiB i32 线性内存内工作），但更符合 MEP-40 设计。 

## §7 MEP-42 的开放问题

 1. 是否进行第一阶段？ 推荐是的。 Wasm 是最便宜的后端，也是最高杠杆的目标（浏览器、边缘、嵌入式）。 
2. WasmGC 与线性内存后端？ 推荐第一阶段使用 WasmGC：更少的工作，更小的输出，更快的运行时间，利用数十年的引擎 GC 投资。 提供一个`-wasm-no-gc`标记为逃生舱口。 
3. WASI Preview 2 (stable) or Preview 3 (async, RC)? Recommend Preview 2 in Phase 1, Preview 3 once WASI 1.0 ratifies.
 4. 第一阶段的组件模型？ Recommend deferring: components are valuable for FFI and composition, but the tooling is still maturing. 一个平原`wasi:cli`对于 v1 来说，世界已经足够了。 
5. 浏览器目标：使用小型 JS 加载器发送原始 .wasm，还是使用 JS-Promise 集成规范？ 推荐raw .wasm + 小装载机； JS-PI 用于互操作，而不是独立应用程序。
