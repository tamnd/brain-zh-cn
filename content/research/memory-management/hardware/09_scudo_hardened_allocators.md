---
title: "Scudo 和朋友：生产中的硬化分配器"
description: "Scudo 和朋友：生产中的硬化分配器"
tags: ["memory-safety", "hardware"]
weight: 90
date: 2026-05-18T17:00:00+07:00
---

> 每个 Android 设备和大多数 Chrome 上都附带的技巧包 malloc（保护页、大小存储桶、随机化、双重释放检测）。 

## §1 出处

 - LLVM，“Scudo 强化分配器”。 https://llvm.org/docs/ScudoHardenedAllocator.html
 - Android 开源项目“Scudo”。 https://source.android.com/docs/security/test/scudo
 - Serebryany 等人，“GWP-ASan：生产中基于采样的内存安全错误检测”。 *ASPLOS 2024*。 arXiv 2311.09394。 https://arxiv.org/html/2311.09394v2
 - Chromium 项目，“GWP-ASan：野外堆内存错误检测采样”。 https://www.chromium.org/Home/chromium-security/articles/gwp-asan/
 - Google tcmalloc GWP-ASan 文档。 https://google.github.io/tcmalloc/gwp-asan.html
 - Chromium PartitionAlloc 文档。 https://chromium.googlesource.com/chromium/src.git/+/HEAD/base/allocator/partition_allocator/PartitionAlloc.md
 - struct/HardenedPartitionAlloc 分叉。 https://github.com/struct/HardenedPartitionAlloc
 - 石墨烯操作系统`hardened_malloc`。 https://github.com/GrapheneOS/hardened_malloc
 -mimalloc（微软研究院）。 https://github.com/microsoft/mimalloc
 - Trail of Bits，“使用 GWP-ASan 检测生产环境中的漏洞”。 2025 年 12 月。https://blog.trailofbits.com/2025/12/16/use-gwp-asan-to-detect-exploits-in-product-environments/

 ## §2 机制

 “强化分配器”是一个用户空间`malloc`/`free`它会牺牲一些吞吐量和内存来进行运行时检测和堆损坏错误的缓解。 工具箱：

 - **大小桶/大小类别**：相同大小类别的块被汇集在一起。 限制大小截然不同的对象之间的类型混淆； OOB 进入邻居会碰到形状相同的邻居，因此腐败会受到更多遏制。 
- **每分区隔离**：高价值对象（例如，Chrome 中的 DOM 节点与 ArrayBuffer 存储）位于完全独立的 VA 分区中。 线性溢出不能跨越分区边界。 
- **保护页**：每个大的分配都是`mmap`与`PROT_NONE`其周围的页面； OOB 读/写陷阱。 GWP-ASan 也将此应用于所有小分配的“采样”子集。 
- **随机空闲列表排序**：不是返回最近释放的块（这正是 UAF 想要的），而是从空闲列表中选择一个随机块。 
- **页面内的随机分配偏移**：GWP-ASan 翻转硬币以在受保护的页面内向左或向右对齐分配，因此 OOB 在错误的一侧读取也会陷入困境。 
- **标头校验和**：每个块都有一个小的内联标头（大小、状态、双自由防护），由 XOR 式校验和保护，该校验和由每个进程的秘密 + 块地址作为密钥。 篡改行程检查`free`。 
- **延迟重用/隔离**：与 MarkU 类似，但有限制。 每个已释放的块在再次符合资格之前会等待 N 个其他释放。 
- **类型感知免费**：解除分配器必须匹配分配器（`free`与`delete`与`delete[]`）。 不匹配=中止。 
- **免费指针中毒**：有效负载`memset`到 0xDE，这样旧的内容就不会泄漏。 
- **标签集成（Scudo + MTE）**：在 Pixel 8/9 上，Scudo 使用 MTE（如果可用）用硬件标签标记每个块。 免费重新标记。 免费MTE=免费时间+空间检测。 
- **中止时的回溯日志记录**：交付的崩溃带有损坏的调用堆栈`free`。 

## §3 威胁模型 + 保证

 - **堆溢出（线性）**：针对保护页和分区边界停止； 只是在分区内“概率性地”检测到（大小级存储桶隐藏了较小的 OOB）。 
- **释放后使用**：隔离延迟+随机重用使得利用变得困难，但并非不可能。 MTE 集成 (Pixel) 将每次尝试的检测率提高到 1/16。 
- **双重释放**：通过块头中的状态位确定性地检测到。 
- **无无效指针**：标头校验和陷阱的可能性非常高。 
- **堆喷射**：由于随机的空闲列表和分区分离，效率较低。 
- **类型混淆**：PartitionAlloc分区帮助； Scudo 的尺码类别帮助较小。 
- **侧通道**：GWP-ASan 为受保护的分配引入了微小的时序偏差； 不可利用。 标头秘密不是加密的； 具有泄漏原语的攻击者可以击败标头检查。 
- **不受保护**：深层逻辑错误、JIT 错误、分配器不在路径上的任何内容。 

## §4 生产状况（2026 年 5 月）

 - **Scudo**：**Android 11+** 中所有非低内存设备的默认分配器。 默认为**紫红色**。 通过 Clang 可用`-fsanitize=scudo`适用于 Linux 上的任何 C/C++ 项目。 独立版本在`compiler-rt`。 检测事件浮出水面`logcat`和崩溃报告。 
- **GWP-ASan**：自 Android 11（通过 Scudo）起在 **Android** 中提供，并在所有平台上的 **Chrome** 中提供 malloc 和 PartitionAlloc。 Apple 的 **Probabilistic Guard Malloc (PGM)** 是一个兄弟：截至 2023 年 9 月，已提交 3748 个 PGM 错误报告，**99% 修复率**，只有 13 个在没有解决的情况下关闭。 Trail of Bits 2025 年 12 月帖子推广 GWP-ASan 用于任意 C/C++ 服务的生产强化。 
- **PartitionAlloc**：Chrome 的每分区分配器，约 150 个分区，涵盖 DOM、ArrayBuffer 等。MiraclePtr（基于 PartitionAlloc 构建）保护`raw_ptr<T>`来自 UAF 的字段； 现在，超过 90% 的 UAF 漏洞利用尝试都被生产遥测中的 MiraclePtr 捕获。 
- **HardenedPartitionAlloc**：第三方分叉添加金丝雀、额外的自由列表随机化、延迟自由向量。 不在主线 Chrome 中； 被一些稳定的发行版使用。 
- **GrapheneOS Hardened_malloc**：彻底重写，强调安全性高于吞吐量。 每个 GrapheneOS 安装时的默认设置（仅限 Pixel）。 
- **mimalloc-secure**：Microsoft 中的构建标志`mimalloc`启用防护、编码空闲列表、随机初始空闲列表。 用于一些 .NET 生产部署。 
- **tcmalloc**（Google 服务器端）：记录了 GWP-ASan 集成； 根据 Google 文档，默认采样率使 CPU 开销可以忽略不计，最大 RAM 在 x86_64 上约为 512 KB / 在 POWER 上为 4 MB。 
- **glibc malloc**：具有`MALLOC_CHECK_`较弱硬化系列； 完整的 Scudo 替换是每个项目的选择加入，截至 2026 年 5 月，发行版默认值没有变化。 

CVE 级证据：Chrome 的 MiraclePtr 被认为消除了渲染器 UAF 的重要部分； PGM 99% 的修复率（Apple）说明了检测质量。 根据 Google 安全博客，Pixel 上的 MTE+Scudo 捕获的错误比仅使用 HWASan 的版本多“数量级”。 

## §5 软件模拟成本

 这些*是*纯软件强化层。 没有什么比模仿更便宜的了。 它们*是*仿真。 

报告数字：

 - **Scudo 独立**：在启用安全缓解的情况下，在多线程基准测试中通常比 glibc malloc 快几个百分点（大小类设计在争用方面获胜）。 
- **Chrome 中的 GWP-ASan**：以默认采样率（~1/4096 分配）摊销接近于零的开销。 
- **PartitionAlloc**：与 jemalloc 相比，用于分区簿记的内存开销约为 5-10%； CPU可比。 
- **强化的 mimalloc-secure**：在 alloc-heavy 基准测试中比 mimalloc-release 慢约 5-15%。 
- **GrapheneOS Hardened_malloc**：比 glibc 慢约 30-50%； 以吞吐量换取安全性。 
- **PGM (Apple)**：大多数工作负载的 CPU 利用率都低于 1%。 

在后台使用强化的 C 分配器的托管运行时无需进一步工作即可获得*运行时自己的*内存（解析器表、GC 簿记等）的这些好处。 

## §6 Mochi 适配说明

 vm3 位于底层 Go 分配器的*上方*。 Go 的运行时分配器（mheap + mcentral + mcache）已经做到了：

 - 大小级别的桶（与 Scudo 的模式匹配）。 
- Spans（Go 的每线程缓存）减少争用。 
- 一个简单的守卫`mprotect`可用但默认不使用。 
- Go 运行时中没有 GWP-ASan 等效项。 

支持 vm3 Cell 的slab arenas是*从Go*分配的。 因此，vm3 凭借 Go 上的优势继承了 Scudo 的一些属性（大小类别、跨度隔离）。 

Scudo 风格的强化对于 vm3 意味着什么：

 | 斯库多技巧| vm3 / MEP-40 映射 |
 |--------------------------------|------------------------------------------------------------------|
 | 尺寸级别的铲斗 | **每种类型的板** = 每种混凝土类型一个桶 |
 | 每分区隔离 | **竞技场标签（4 位）** 选择哪个竞技场拥有插槽 |
 | 保护页面| 可以`mprotect`板之间的边界页 |
 | 随机空闲列表| 我们目前免费 LIFO； 可以随机化|
 | 标头校验和 | 12 位一代是我们的校验和等效项 |
 | 检疫| 隐式通孔生成凹凸（参见文件 08）|
 | 指针中毒| 可以`memclr`免费老虎机|
 | GWP-ASan 采样 | 可以将 1/N 个单元分配给一个受保护的分区 |
 | 类型识别免费 | 简单地说：没有错误的竞技场单元是标签不匹配 |

 vm3 已经在结构上获得了其中的大部分。 强化分配者立场将带来的最大“补充”：

 1. **`memclr`插槽有效负载的-on-free**。 每次空闲的成本为 O(slot size)； 恢复一类信息泄漏防御。 MEP-40 目前并未强制要求这样做。 
2. **GWP-ASan 式的守卫分区**，用于低速率采样。 在 CI/金丝雀部署中很有用，可以检测避免上一代冲突的陈旧单元的使用。 如果是 1/4096 的分配，那么便宜。 
3. **`mprotect`在元数据页面**，因此检测到插槽元数据的进程外/FFI 损坏（已在文件 05 中提出）。 
4. **随机生成增量**（也在文件 08 中提出）。 
5. 板之间的 **板边界保护页** 将线性 OOB 写入转换为 SIGSEGV，而不是依赖下一个时隙生成也过时。 

参考：MEP-40（arena+slab+gen）、MEP-15（自然地影响分区竞技场）、MEP-16（空安全）。 

## §7 MEP-41 设计的开放问题

 1. vm3 应该维护自己的竞技场分配器（今天的 MEP-40）还是在可用时通过 cgo 委托给 Scudo？ 后者为我们提供免费的 GWP-ASan； 前者使 vm3 可移植到非 LLVM 工具链和仅限 Go 的构建。 
2. **`memclr`关于免费**：性能成本可以接受吗？ 对于小型单元（插槽 ≤ 64 B），它是单个缓存行写入。 对于大型对象单元格来说，情况并非如此。 
3. 一小部分分配是否应该路由到受保护的子区域（vm3 的 GWP-ASan）？ 采样率是多少？陷阱是如何以 Mochi 错误的形式出现的？ 
4. 我们如何暴露相当于 Apple 的 PGM 99% 修复率——在损坏站点而不是在 deref 站点上的清晰的、可指责的回溯？ 
5. 如果我们构建一个原生 Mochi 生产运行时（不是 Go 托管），它应该使用 Scudo、mimalloc-secure、hardened_malloc 还是它自己的东西？
