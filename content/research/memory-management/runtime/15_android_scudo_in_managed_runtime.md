---
title: "ART 内的 Android Scudo + MTE"
description: "规范的“托管运行时内的安全分配器”。Scudo 是 Android 的强化本机堆，用于 ART 的非托管分配（JIT 代码、堆外缓冲区、JNI）。 与 Armv9 硬件上的 ARM MTE 配对，以进行硬件检查标记。 自 11 起 Android 上所有本机分配的默认值。"
tags: ["memory-safety", "runtime"]
weight: 150
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Scudo。** 最初是 LLVM 的强化分配器（compiler-rt 的 sanitizer 系列的子项目）。 维护者：Kostya Kortchinsky 等人。 由 Google 引入 Android。 
- AOSP 文档：https://source.android.com/docs/security/test/scudo。 
- Android 开发者博客：https://android-developers.googleblog.com/2020/06/system-hardening-in-android-11.html（Android 11 中默认使用 Scudo）。 
- **Arm MTE。** Armv8.5-A 功能，Armv9 中的主线。 AOSP：https://source.android.com/docs/security/test/memory-safety/arm-mte。 Android 开发者：https://developer.android.com/ndk/guides/arm-mte。 
- Scudo 中 MTE 的 LLVM 审查：https://reviews.llvm.org/D70762。 
- 安全分析：WOOT 2024 —“利用 Android 的强化内存分配器”（Mao 等人）； DARKNAVY 2024 — PartitionAlloc、Ptmalloc、Scudo 之间的 MTE 比较。 
- 仿生 MTE 文档：https://android.googlesource.com/platform//bionic/+/07658227385ce0f294a22e76b904470dc46d289e/docs/mte.md。 

## §2 机制

 **Scudo** 是一种尺寸级、隔离配合的分配器，具有强化功能：

 - **主分配器**：slab 块，每个slab 专用于一个大小类别。 类的分配是 16 字节对齐的（为了标签颗粒兼容性）。 
- **辅助分配器**：大量分配（≥ 1 页）。 每个大分配都是页对齐的并被保护页包围。 
- **隔离**：释放的块不会立即重用； 它们会在隔离列表中停留一段时间，以延迟 UAF 的重用。 
- **标头完整性**：每个块都有一个标头，标头带有从进程秘密派生的校验和； 免费检测到腐败。 
- **slab 内的随机分配顺序**。 

ART（Android 运行时）使用 Scudo 进行*所有本机分配*：JNI 缓冲区、本机库、JIT 编译的方法代码、内部数据结构。 Java堆由ART自己的移动GC（CC：并发复制）单独管理。 因此，“托管运行时内的 Scudo”意味着：托管（Java）端有自己的 GC 和自己的安全故事； 非托管（C/C++ 本机）方面同样可利用，并由 Scudo 进行了强化。 

**Arm MTE**（内存标记扩展）是硬件部分。 每个 16 字节内存颗粒在侧面元数据中都带有一个 4 位标签。 指向该内存的每个指针在其高位中都带有相同的标记（使用 ARM 的顶部字节忽略功能）。 在每次加载/存储时，CPU 都会将指针标记与内存标记进行比较； 不匹配 →`SIGSEGV`（取决于模式：同步或异步）。 

Scudo + MTE 集成：
 - 开`malloc`：分配一个块，生成一个随机的非零标记，用该标记标记内存颗粒和返回的指针。 
- 在`free`：生成一个*新的*随机标签，用它来标记释放的颗粒。 旧指针（现已失效）携带旧标签→标签不匹配→检测到UAF。 
- **与分配相邻的颗粒**标记为`0`（随机分配器会避免这种情况），因此线性 OOB 会触发确定性不匹配。 

两种生产操作模式：
 - **同步模式**：每次不匹配都会出现故障。 更高的开销，确定性的错误报告。 用于开发和强化应用程序。 
- **异步模式**：将故障推迟到下一个内核条目。 开销较低，报告精确度较低。 在生产中用于可承受的开销部署。 

## §3 内存安全属性

 仅斯库多：
 - **空间安全**：线性 OOB 上的概率（防护页捕获大量溢出；隔离 + 随机化捕获少量溢出）。 
- **暂时安全**：UAF 的概率（隔离延迟重用）。 
- **标头完整性**：检测天真的堆损坏。 

斯库多 + MTE：
 - **空间安全**：*确定性*线性 OOB 进入相邻颗粒（标签 0 陷阱）。 
- **暂时安全性**：UAF 检测的概率约为 93%（新标签与旧标签碰撞的可能性为 1 - 1/16）。 
- **缓冲区溢出到下一个块**：检测到，因为块具有交替标签。 

这是生产中最强大的*托管运行时+本机分配器*安全故事传送。 

## §4 生产状况（2026 年 5 月）

 - 自 11 (2020) 起，Scudo 是 Android 上本机分配的默认设置。 数亿台设备。 
- WOOT 2024 对 15 台设备的审核发现 6 台使用 Scudo，9 台仍在 jemalloc（低内存层）上。 
- MTE 首先在 Pixel 8（Tensor G3，2023 年末）中发货，此后适用于所有支持 Armv9 的 Android 设备。 *面向生产用户的应用程序*中的 MTE 是通过应用程序清单选择加入的。 
- DARKNAVY（2024 年 1 月）比较了 PartitionAlloc (Chrome)、Ptmalloc (glibc) 和 Scudo (Android) 中的 MTE 部署。 Scudo 选择“块标头的标签 0 + 相邻块的交替标签”被认为是最强的空间安全故事。 
- 2024 年 WOOT 论文表明，在给定足够的内存损坏原语的情况下，Scudo 存在旁路技术，因此假设是“提高标准”，而不是“消除类别”。 

## §5 成本

 - **不带 MTE 的 Scudo**：在典型工作负载上，与 jemalloc 相比，性能成本约为 5-10%； 隔离 + 保护页面的内存成本约为 10-20%。 
- **MTE SYNC**：内存密集型代码的额外性能成本约为 5-15%（每次加载/存储都会进行标记检查）。 高带宽内存工作负载更为常见。 
- **MTE ASYNC**：约 1-3% 的额外性能成本。 推荐用于生产。 
- **MTE 存储**：每 16 字节颗粒 4 位 = 3.125% 内存开销，位于专用内核管理标记内存中。 

## §6 Mochi 适配说明

 Scudo + MTE 模式是**与 vm3 最直接相关的纵深防御示例**，因为该架构的划分方式与 Mochi 的方式完全相同：

 - **托管端（Java / Mochi）**：类型化对象，跟踪GC或RC，结构安全。 
- **非托管端（本机 C++ / Go）**：托管堆的后备内存，以及 FFI 缓冲区和 JIT 代码。 

vm3的分割：
 - 管理侧：单元手柄索引板（MEP-40 §6.1、§6.2）。 通过构造实现空间+时间安全（处理生成标签+访问器边界检查）。 
- 非托管端：Go-分配的slab支持切片、JIT代码缓存、ffi缓冲区（如果有）。 

适应：

 1. **MTE 式“标签”重用用于空闲列表槽（MEP-40 §6.2、§9）。** vm3 Cell 的 12 位生成字段已用作临时标签 — 在每个`Free`，在每个访问器上检查它。 这是 MTE 的模式，以软件实现，具有 12 位而不是 4 位（冲突概率小得多：1/4096 与 1/16）。 
2. **检疫`kArenaList`和`kArenaStruct`.** Scudo 的想法：不要立即重用已释放的插槽。 相反，将其推送到大小为 K 的 FIFO 队列（例如，64 个条目）。 仅在队列满后重用。 捕获与下一个分配竞争的 UAF。 小补丁`runtime/vm3/alloc.go`：将空闲列表从 LIFO 堆栈更改为隔离环。 
3. **保护 JIT 代码缓存。** vm3jit（第 5 阶段）应通过分配其代码缓存`mmap`每侧都有保护页（类似于 Scudo 的辅助分配器）。 这会捕获来自 JIT bug 的 OOB 写入。 
4. **不依赖 MTE 硬件。** Mochi 无法采用 Armv9 MTE，因为：
 - 大多数用户设备还没有它（开发人员的笔记本电脑是Apple Silicon，没有MTE）。 
- Go 本身不支持 MTE 标记的指针。 
- vm3 的句柄首先不是指针。 
因此，我们从生成领域获得了 MTE 的*属性*（基于标签的 UAF 检测），在纯 Go 中，在每个平台上。 

与 Mochi 的精神（静态类型、Go 托管、无 cgo）**没有设计冲突**。 教训是：设计模式是对的； 实现可以是纯 Go，因为我们已经有了一个软件类似物。 

## §7 MEP-41 的开放问题

 - 之间是隔离层`Free`和重用值得适度的内存成本吗？ 建议首先在 Mochi 语料库上进行测量。 
- 生成字段为 12 位，因此回绕周期为每个时隙 4096 次重用。 在热槽（例如，在紧密循环中重复使用的槽）上，这可能会在几毫秒内完成。 我们是否需要 (a) 加宽至 16 位，(b) 回绕后拒绝重用，或 (c) 烧毁回绕时的槽？ 
- vm3 是否应该在支持的硬件上公开 MTE 作为*附加*层（纵深防御）？ 可能，但需要 cgo 和每个架构的路径。 对于 v1 来说不值得。 
- 对于 JIT 代码缓存：保护页保护 vs`MAP_JIT`独家——什么是正确的组合？ 有关 W^X 的讨论，请参阅文件 13。 
- Scudo 的“标头完整性校验和”模式：vm3 有值吗？ 可能不会——句柄不是指针，因此它们没有可损坏的标头。 

## 来源

 - [Android — Scudo (AOSP)](https://source.android.com/docs/security/test/scudo)
 - [Android — Arm 内存标记扩展](https://source.android.com/docs/security/test/memory-safety/arm-mte)
 - [Android NDK — Arm MTE 指南](https://developer.android.com/ndk/guides/arm-mte)
 - [仿生 — MTE 实现文档](https://android.googlesource.com/platform//bionic/+/07658227385ce0f294a22e76b904470dc46d289e/docs/mte.md)
 - [利用 Android 的强化内存分配器 (WOOT 2024)](https://nebelwelt.net/files/24WOOT.pdf)
 - [DARKNAVY — 堆分配器中的 MTE（2024 年 1 月）](https://www.darknavy.org/blog/strengthening_the_shield_mte_in_memory_allocators/)
 - [LLVM 评论 D70762 — Scudo 初始内存标记支持](https://reviews.llvm.org/D70762)
 - [Android 开发者博客 — Android 11 中的系统强化](https://android-developers.googleblog.com/2020/06/system-hardening-in-android-11.html)
 - [Arm — Android 操作系统 MTE 用户指南](https://documentation-service.arm.com/static/660d6857aec7154a17ee1c5f)
