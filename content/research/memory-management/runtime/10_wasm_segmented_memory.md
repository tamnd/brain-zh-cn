---
title: "WebAssembly 分段内存（和朋友）"
description: "CG 轨道回答“除了单个 4 GB 线性内存之外还有什么？”Wasm 3.0（2025 年 9 月）中提供了多个内存。 Memory64同时发货。 MSWasm 脉络中的正式“分段记忆”提案尚未进入 CG 轨道，但正在影响设计。"
tags: ["memory-safety", "runtime"]
weight: 100
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **WebAssembly 社区组 (CG) 和工作组 (WG)。** W3C 流程。 
- **Wasm 3.0** 规范 — W3C 建议，2025 年 9 月 24 日。捆绑 9 个功能：WasmGC、异常处理、尾部调用、**内存 64**、**多个内存**、128 位 SIMD、宽松 SIMD、扩展常量、JS Promise 集成。 
- 提案回购：
 - https://github.com/WebAssembly/memory64（第 4 阶段 → 合并）
 - https://github.com/WebAssembly/multi-memory（第 4 阶段 → 合并）
 - https://github.com/WebAssembly/proposals（主提案列表和状态）
 - 关于集成的讨论：https://github.com/WebAssembly/design/issues/1036。 
- 状态概述：https://web assembly.org/features/。 

## §2 机制

 两个互补的 CG 输出现已标准化； 他们一起在没有正式安全声明的情况下实现了 MSWasm 的分段模型。 

### 多重记忆（Wasm 3.0）

 一个 Wasm 模块可以声明或导入多个`(memory ...)`对象（以前：最多一个）。 内存指令如`i32.load`,`memory.grow`,`memory.copy`采取显式记忆索引。 数据可以是`memory.copy`就在回忆之间。 这让模块：

 - 将不受信任的数据（例如解析缓冲存储器）与其主存储器隔离。 
- 在一个模块内运行多个“租户”，而一个租户的 OOB 写入不会触及另一个租户的数据。 
- 实现分段分配器模式：每个分配区域都有自己的内存。 

这就是“穷人的 MSWasm”——粗粒度但廉价。 没有新类型，没有胖指针，没有出处标签。 

### Memory64（Wasm 3.0）

 64 位内存地址。 加载/存储占用`u65`地址（u32 基址 + 偏移量，或带偏移量的 u64）。 边界检查仍然是强制性的，使用相同的保护页技巧——但现在是在 u64 地址空间上。 

实际上，浏览器的每个内存上限为 16 GB (Firefox/Chrome)。 Cloudflare 和 Fermyon 将其用于边缘的 LLM 模型权重； 视频编辑和科学模拟是其他早期采用者。 

注意：memory64 并不能让你获得更安全的指针——它只是让它们变得更大。 边界检查成本上升（因为浏览器样式的保护页面现在花费更多的虚拟地址空间）。 “wasm32 与 wasm64 二进制文件无法互操作”问题（设计讨论）通过推迟完全统一得到了部分解决。 

### 分段内存（建议，尚未标准化）

 截至 2026 年 5 月，**没有**名为“segmented-memory”的 CG 提案存储库。该短语出现在：

 - 关于多内存 + 原子 + SIMD 正交组合的旧设计讨论。 
- MSWasm 式的“胖指针”研究路线，依赖于细分市场，但尚未达到标准轨道。 
- 各种博客文章推测未来的 Wasm 扩展将提供每个段的出处。 

当前CG位置：多内存+内存64满足*容量*要求，而WasmGC（文件11）满足*类型指针*要求。 单独的 MSWasm 风格的分割提案在 CG 队列中并不活跃。 

## §3 内存安全属性

 多个内存提供**模块化隔离**——一个内存的边界检查中的错误不会到达另一个内存。 没有出处，没有胖指针，没有超出模块本身强制执行的临时安全性。 

Memory64 没有提供新的安全性； 这是一个容量特征。 

该组合明显弱于 MSWasm：内存*内*的 OOB 读取仍然读取相邻数据。 多内存可让您通过积极分区来缩小损坏半径。 

## §4 生产状况（2026 年 5 月）

 - Wasm 3.0 于 2025 年 9 月完成； 到 2026 年，完整的功能集大部分可跨浏览器使用。 
- Memory64：Chrome 和 Firefox 稳定； 截至 2026 年初，Safari 仍下落不明。 
- 多重记忆：Chrome和Firefox稳定； Safari 即将推出。 
- 独立运行时（Wasmtime、WAVM、Wasmer）在 2024 年至 2025 年期间发布了这两项提案。 
- 针对 Wasm 的语言很少使用多内存； 工具链（LLVM、Emscripten）尚未围绕它构建，因为大多数 C/C++ 代码都需要单个平面内存。 

## §5 成本

 - **多个存储器。** 每次加载成本：对存储器基址进行一次额外的寄存器查找。 JIT 编译后可以忽略不计。 
- **Memory64.** 边界检查成本小幅上升； 保护页技巧在虚拟地址空间中的成本更高（64 位内存 + 32 GB 保护 = 每个内存 32 GB VA）。 
- **没有安全开销**，因为没有提供新的安全性。 

## §6 Mochi 适配说明

 vm3 已经实现了更像多内存而不是单个线性内存的功能：每个类型的 arena (MEP-40 §6.2) 都是它自己的内存。 Cell 中的 arena 标签实际上是一个内存索引。 因此，从 Wasm-1.0 单内存到 Wasm-3.0 多内存的概念转变是 vm3 从第一天起就做出的。 

vm3可以借什么：

 1. **`memory.copy`作为原语在竞技场之间。** 今天`runtime/vm3/alloc.go`有 12 个类型分配器； 我们没有打字`Copy`跨越竞技场。 对于麻糬来说`bytes ↔ string`转换和`list[u8] ↔ bytes`（相对常见），竞技场间批量复制原语可能是一个有用的超级操作。 小补丁。 
2. **有关边界检查保护页面的 Memory64 课程。** Mochi 不使用 mmap 保护页面 — Go 拥有支持切片，并且边界检查是显式的。 保持这样； Wasm 保护页技巧增加了操作系统级别的复杂性以提高边际速度。 
3. **多内存作为安全边界。** Per-arena 隔离已经为我们提供了多内存安全属性：`ListGet`不能触摸`kArenaString`贮存。 值得在 MEP-41 中记录。 

无设计冲突； 事实上，vm3 从这个提案中获得的收益“更少”，因为我们已经取得了胜利。 

## §7 MEP-41 的开放问题

 - 竞技场边界是否应该被宣传为 vm3 的*安全*属性（即“列表内存和字符串内存不能冲突”）？ 今天是一个实现细节； 使其成为一种保证会限制未来的重构。 
- Memory64 风格的边界检查让我们可以在紧密循环中使用 Go 的切片边界检查省略。 编译器3 JIT（第5阶段）是否会依赖`bounds.Range`-风格提示？ 
- 在某些未来版本中将 vm3 建模为 *Wasm guest* 是否有价值（Mochi-on-Wasm 与`wasm_of_mochi`）？ 多重内存将为我们提供原生的竞技场模式。 
- 缺乏正式的“分段内存”CG 提案意味着 vm3 不太可能很快编译为标准化的内存安全 Wasm 目标。 MSWasm（文件 9）仍然是学术支柱。 

## 来源

 - [WebAssembly 功能状态](https://webassemble.org/features/)
 - [WebAssembly/memory64 GitHub 存储库](https://github.com/WebAssembly/memory64)
 - [WebAssembly/多内存 GitHub 存储库](https://github.com/WebAssembly/multi-memory)
 - [2026 年 WebAssembly 状况](https://devnewsletter.com/p/state-of-web assembly-2026/)
 - [WebAssembly 3.0 正式发布（x-cmd 博客）](https://www.x-cmd.com/blog/250924/)
 - [Mozilla 发布意图：memory64](https://groups.google.com/a/mozilla.org/g/dev-platform/c/I-MywEnFxKc)
 - [将多个存储器和64位地址与其他扩展集成（设计问题1036）](https://github.com/WebAssembly/design/issues/1036)
