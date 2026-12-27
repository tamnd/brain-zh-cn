---
title: "V8沙盒"
description: "V8 JS 堆的纯软件进程内沙箱。 禁止原始指针，替换为 1 TB 沙箱区域的偏移量和沙箱外指针表的索引。 大约 1% 的性能成本，在 Chrome 123 中默认启用。每个现代 JIT 都在朝这个方向发展。"
tags: ["memory-safety", "runtime"]
weight: 80
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **设计师：** Samuel Groß（前身为 Google 零号项目，现在领导 Google 的 V8 安全）。 
- 演讲：“V8 堆沙箱”，OffectiveCon 2024 — https://saelo.github.io/presentations/offensecon_24_the_v8_heap_sandbox.pdf。 
- 研讨会论文：Groß，“V8 沙盒”，MoreVMs 2025（编程 2025）。 
- 官方博客：https://v8.dev/blog/sandbox。 
- 自述文件：https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md。 
- 推出：在 Linux/Windows/macOS/ChromeOS/Android 上默认启用 Chrome 123（2024 年 4 月），仅限 64 位。 
- 纳入 Chrome 漏洞奖励计划 (VRP)：2025 年宣布； 沙箱不再是“实验性的”。 

## §2 机制

 威胁模型假设攻击者在 V8 堆内拥有“write-anywhere”原语（通常是 JIT 类型混淆的结果）。 目标：使该原语对于逃离 V8 堆毫无用处。 

该机制：**禁止攻击者可以破坏的数据中的每个原始指针或 64 位大小。**具体来说：

 1. **沙盒区域。** 1 TB 虚拟地址空间预留。 所有 V8 HeapObject 都位于内部。 HeapObject 之间的引用是距沙箱基础的 32 位偏移量（`Tagged_t`），通过指针压缩启用（参见文件 12）。 
2. **外部指针表 (EPT)。** 任何指向沙箱外部内存的指针（例如`ArrayBuffer`的后备存储）作为 32 位 **句柄** 存储到 EPT 中 - 64 位条目的平面数组，分配在沙箱外部。 堆对象持有句柄； 解引用手段`EPT[handle].pointer`。 
3. **受信任的堆/受信任的空间。** 某些 HeapObject 过于敏感，无法存在于沙箱中：字节码数组、JIT 编译的代码元数据以及任何损坏会导致 PC 控制的内容。 这些分配在沙箱外部的**可信空间**中，并通过**可信指针表** (TPT) 从内部引用——与 EPT 相同的间接表模式。 
4. **代码指针表 (CPT)。** 特殊化：每个条目都是`(Code object pointer, entrypoint pointer)`。`JSFunction → CPT entry → entrypoint`。 替换指向 Code 对象的直接压缩指针，恢复代码指针沙箱丢失的所有性能。 
5. **沙箱兼容的大小。** 大小存储为受沙箱最大值 (32 GB) 限制的 32 位值，防止经典的“篡改大小进行 OOB 读取”。 

最终效果：控制沙箱内任意位置写入原语的攻击者只能破坏沙箱驻留内存。 PC、函数表、JIT 代码和外部缓冲区只能通过指针表访问，指针表的条目在每次取消引用时都会进行验证（标记/类型检查；该表位于 RX 或 RW 但不可损坏的存储器中）。 

## §3 内存安全属性

 The V8 Sandbox is a **mitigation, not a guarantee**. The threat model accepts that V8 will continue to have type-confusion bugs (most are JIT logic bugs, not memory-safety bugs). The sandbox limits *blast radius*: a successful in-heap corruption no longer trivially yields process-wide R/W.

 It is *not* memory safety in the Rust/Cyclone/WUFFS sense. 仍然存在内存损坏； 它只是被包含在内。 Samuel Groß 自己的框架是：“当前的内存安全技术在很大程度上不适用于优化 JS 引擎……因此，沙箱是实现内存安全的必要步骤。”

 ## §4 生产状况（2026 年 5 月）

 - 在 64 位（Android、ChromeOS、Linux、macOS、Windows）上的 Chrome 123+ 中默认启用。 数亿安装量。 
- Included in Chrome VRP — Google now pays out for sandbox-bypass research. That signals "production hardened security boundary."
 - 16 zero-days affecting V8 between 2021-2023 informed the design.
 - 最近的 V8 漏洞（2024 年 3 月后）必须绕过沙箱才能发挥作用。 Empirically this raises the bar (more bug chains, more primitives required); 不是万能药。 
- MoreVMs 2025 论文记录了经验教训和剩余差距。 

## §5 成本

 - **吞吐量。** 车速表和 JetStream 上约为 1%。 成本来自：
 - One extra memory load per external-pointer dereference (table indirection).
 - Shift-add（通常`base + zext32(offset)`) 对于每个堆内指针加载。 
- **记忆力。** 谦虚。 EPT 和 CPT 是根据实时外部指针集调整大小的数组； 指针表是可压缩的（V8 实现 EPT 压缩）。 
- **虚拟地址空间。** 每个 V8 隔离组 1 TB（有关权衡，请参阅有关多笼模式的文件 12）。 
- **代码复杂性。** 相当大。 现在，每个 V8 代码生成路径都区分“压缩指针”、“外部指针（= EPT 句柄）”、“间接指针（= TPT 句柄）”、“代码指针（= CPT 句柄）”。 自述文件仔细记录了这一点。 

## §6 Mochi 适配说明

 这是 vm3 最值得教授的主题，因为该架构**已经顺便实现了 V8 沙箱模型的大部分**：

 | V8 沙盒概念 | vm3 等效项 (MEP-40) |
 |---|---|
 | 压缩堆指针（32 位偏移量）|`Cell.slabIndex`（32 位）进入打字领域 |
 | 外部指针表| 我们不发送任何外部指针； 支持切片是 Go-rooted |
 | 间接指针/可信指针表| 手柄→竞技场→背衬片。 句柄“本身”就是间接寻址。 |
 | 可信空间（字节码、代码元数据）|`vm.code`字节切片 + 每个函数的元数据是 Go 管理的，根本不会通过 Cell 引用 |
 | 代码指针表| 中的函数表`compiler3`红外； JIT（第 5 阶段）将需要它自己的等效工具 |
 | 沙盒兼容尺寸 | 长度存储在 Go 中`int`/ 切片标题，Mochi 代码无法触及 |

 因此，Mochi 通过成为 Go 托管的字节码虚拟机，*免费*获得了 V8 沙箱的结构性胜利。 “压缩指针”是slab索引； “间接指针表”是 arena 的支持切片； “可信空间”是 Go 拥有的任何东西。 

MEP-41 中值得明确的最小补充内容：

 1. **对每个句柄 deref 进行生成标签检查 (MEP-40 §6.1)。** 已计划。 这就是 ABA 防御：如果释放并重新发布一个槽，则 12 位生成会有所不同，并且 deref 会陷入陷阱。 这正是 V8 的 TPT slot-version 字段的作用。 
2. **保留一个“可信句柄”arena 标签。** 目前我们有 4 个 arena 标签位（16 个标签），已使用 11-12 个。 保留标签 15 为“无法从 Mochi 代码访问 Go 拥有的元数据的可信引用”。 为 JIT 发出的访问器明确设置边界。 
3. **JIT 必须通过代码表使用间接调用（MEP-40 第 5 阶段，vm3jit）。** 不要将原始代码指针发送到已编译的字节码中。 每个 Mochi 级别的可调用对象都是`(funcID, generation)`JIT 通过主机拥有的函数表来解析。 这是 V8 CPT 模式，可防止字节码损坏错误引导执行。 

没有设计冲突 - 事实上，MEP-41 应该将 V8 沙箱模型声明为 vm3 基于句柄的 ABI 的**架构验证**。 

## §7 MEP-41 的开放问题

 - 我们是否需要一个*显式的*沙箱区域边界（V8 风格：“这个 1 TB 虚拟块内的所有内容都是沙箱；外部的所有内容都不是”），或者“所有数据都是 Go 拥有的”就足够了吗？ 后者只有在没有 JIT 转义可以写入 Go 内存的情况下才有效。 
- vm3jit 发出机器代码。 该代码读取/写入 Go 切片标头（后备存储）。 如果 Mochi bug 在 *Go 内存中 * 产生任意位置写入，那么沙箱就会消失。 JIT 的边界检查规则是什么？ 
- 我们是否应该发布一个书面威胁模型——攻击者可以做什么，沙箱可以阻止什么——类似于 V8 的博客文章？ 它将澄清第 5 阶段的 JIT 设计。 
- 尽管 Go 为我们提供了免费的间接方式（只是为了审计的清晰度），但显式模拟 EPT 是否值得花费工程成本？ 

## 来源

 - [V8 堆沙箱（OffectiveCon 2024，Samuel Groß）](https://saelo.github.io/presentations/offensecon_24_the_v8_heap_sandbox.pdf)
 - [V8 沙箱（V8 博客）](https://v8.dev/blog/sandbox)
 - [V8 沙盒自述文件（Chromium 源）](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md)
 - [Google Chrome 添加 V8 沙箱（黑客新闻）](https://thehackernews.com/2024/04/google-chrome-adds-v8-sandbox-new.html)
 - [V8 沙盒 (MoreVMs 2025)](https://2025.programming-conference.org/details/MoreVMs-2025-papers/3/The-V8-Sandbox)
 - [用可信指针表打破 V8 沙盒（HITCON 文章）](https://mem2019.github.io/jekyll/update/2024/07/14/HITCON.html)
