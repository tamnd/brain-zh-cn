---
title: "释放后使用景观：时间与空间、kCFI 以及构造证明的故事"
description: "2024-2026 年关于临时内存安全、内核缓解和 UAF 防御融合的行业前景。"
tags: ["memory-safety", "industry"]
weight: 100
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - MITRE CWE 前 25 名。CWE-416（免费后使用）在 2022 年排名第七，2023 年排名第四，2024-2025 年仍保持在前 25 名。 
- 白宫 ONCD，**“回到构建模块”**（2024 年 2 月）- 正式区分空间与时间脆弱性。 
- IEEE 安全与隐私 2024，**“C 的完整空间和时间内存安全”**，罗格斯大学。 https://people.cs.rutgers.edu/~sn349/papers/safety-sp-2024.pdf
 - CMU SEI，**“具有指针所有权模型的人工智能驱动的内存安全”**。 https://www.sei.cmu.edu/blog/ai-powered-memory-safety-with-the-pointer-ownership-model/
 - RunSafe Security，**“内存安全漏洞的类型以及如何解决它们”**。 https://runsafesecurity.com/blog/memory-safety-vulnerability/
 - RunSafe Security，**“内存安全 KEV 正在增加”** — VulnCheck 数据显示，到 2024 年，内存安全 KEV 将达到约 200 个。 https://runsafesecurity.com/blog/memory-safety-kevs-increasing/
 - Chromium 内存安全政策：https://www.chromium.org/Home/chromium-security/memory-safety/ —“CWE-416 是 Chromium 代码库中超过三分之一的高严重性安全错误的根源”。 
- 2024-2025 年值得注意的 UAF：CVE-2024-1086（Linux nf_tables 双释放 → 权限升级）、CVE-2025-49844（Redis Lua RCE）、CVE-2025-49761（Windows 内核系统妥协）、CVE-2025-8292（Chrome Media Stream RCE）。 
- Linux 内核 CFI / kCFI：Sami Tolvanen 等人，自 2022 年起上游 Linux 中的 kCFI； kMSAN； Linux 6.x 缓解措施。 
- Android Scudo 分配器：保护页面防止利用 CVE-2025-48530（CrabbyAVIF，2025 年 8 月）。 

## §2 索赔
 内存安全 CVE 分为两个互不相交的类别：

 - **空间内存安全错误** — 越界读取、越界写入、缓冲区溢出。 CWE-787（越界写入）、CWE-125（越界读取）、CWE-119（不当限制）。 
- **临时内存安全错误** - 释放后使用、双重释放、重新分配后使用。 CWE-416（释放后使用）、CWE-415（双重释放）、CWE-672（使用过期资源）。 

**C/C++ 中的空间错误更容易防御。** 堆栈金丝雀、ASLR、强化`memcpy`、边界检查、CI 中的 AddressSanitizer ——都会降低可利用性。 2024-2025 年的记录表明，“空间”内存安全零日漏洞在现代强化软件中越来越罕见。 

**临时错误要困难得多。** C/C++ 堆分配器有关指针活跃度的信息有限。 之后悬空指针`free()`是有效的 C — 错误在于*使用*，而不是*免费*。 硬件缓解措施有所帮助（Intel MPX 失败；CHERI 功能确实有效，但需要新芯片；ARM 上的 MTE 是部分的）。 软件缓解措施包括：

 - **强化的分配器**：Scudo (Android)、GWP-ASan (Chrome)、PartitionAlloc、mimalloc-secure。 降低漏洞利用的可靠性，但不能“阻止”该错误。 
- **隔离池**：延迟重用已释放的内存，直到清除可能陈旧的指针。 
- **GC 式内存**：当指向内存的指针可能处于活动状态时，切勿重复使用内存。 这就是 JVM、V8、Go、Mochi 所做的，并且是类 C 语言中“唯一”完全有效的软件级 UAF 防御。 
- **内存标记**：ARMv8.5+ 上的 MTE，软件中的 HWASan。 概率检测； 不是预防。 
- **控制流完整性**：Linux、Intel CET、ARM BTI 中的 kCFI。 减少攻击者可以使用 UAF“做”的事情，但不会阻止 UAF 本身。 

CWE-416 在 CVE 排名中的主导地位反映了这种不对称性 — **时间错误现在是现代强化 C/C++ 代码库中占主导地位的内存安全错误类别**。 

## §3 范围和限制
 **2024-2025 年行业数据：**
 - 2024 年，VulnCheck 记录了约 200 个内存安全 KEV——创历史新高。 尽管“百分比”趋势下降，但绝对趋势是“上升”，而不是下降。 
- 2022-2025 年，CWE-416 每年都**位于或接近 CWE 前 25 强**。 
- 仅 Chromium 就将 **超过三分之一的高严重性错误**归因于 CWE-416。 
- 2024-2025 年生产 UAF CVE 包括 CVE-2024-1086（Linux netfilter，用于野外内核权限升级）、CVE-2025-49844（Redis Lua RCE）、CVE-2025-49761（Windows 内核系统）、CVE-2025-8292（Chrome Media Stream）。 
- Linux 内核部署了 kCFI、kASLR、kPGT（指针保护表 - 正在探索）、kmsan（用于 CI 的内核级 MemorySanitizer）、CONFIG_INIT_ON_FREE（空闲零内存，削弱了一些 UAF 开发）、CONFIG_INIT_ON_ALLOC、GFP_USERCOPY 强化、slab 空闲列表强化。 

**限制。** C/C++ 中的纯软件防御都不能*防止* UAF； 它们只会让利用变得更加困难。 生产中唯一“经过建设验证”的 UAF 防御系统是：
 - **跟踪GC**（JVM、V8、Go、Mochi、Erlang 等）。 
- **引用计数**（Swift、Python，有时 Rust`Rc`/`Arc`）。 
- **基于区域的内存**（Cyclone，Rust 的一部分，通过生命周期）。 
- **硬件中的 CHERI 功能撤销**。 

其中，*仅*跟踪 GC、引用计数和 Rust 的借用检查是主流。 CHERI 正在发货，但仅限于专业部署。 

## §4 2026 年 5 月状态
 **时间安全是 C/C++ 中未解决的前沿。**空间安全很大程度上是一个已解决的问题（ASan/MSan/UBSan + Spanification 式强化）； 暂时的安全仍然很困难。 2024-2025 年生产 CVE 记录证实了这一点：2024-2025 年最活跃利用的内存安全零日是*时间*的，而不是空间的。 

**“通过构造证明”的故事正在获胜。** 具有 GC 或借用检查的语言消除了 UAF *作为一个类别*。 Rust 的“安全 Rust 中没有 UAF”保证，加上 V8 / JVM / Go / Python 的 GC 语言没有 UAF 的现实，是头条新闻。 2025 NSA-CISA CSI 直接引用了这一点。 

**缓解措施是大规模部署的，但只是概率性的。** kCFI 位于上游 Linux 中； Scudo 是 Android 的默认分配器； ARM MTE 在 Pixel 8 及更高版本上发货。 生产“强化”C/C++ 的漏洞利用可靠性比 2010 时代的 C/C++ 低得多，但错误仍然存​​在。 

**硬件解决方案不断涌现。** CHERI 正在发货（Morello、CHERIoT、Microsoft CHERIoT-Ibex）。 ARM MTE 正在发货。 它们提供硬件强制的临时安全性，但仅限于特定的芯片。 

## §5 成本
 C/C++ 中临时内存安全缓解的总成本是**巨大且持续的**：每个 Linux 内核强化功能、每个分配器强化、每个浏览器沙箱、每个模糊测试活动。 全行业每年有数百名工程师年。 仅 CVE 赏金支出 — Chrome 的$41K-per-high-severity, Microsoft's $20K-$200K MSRC bounties, Apple Security Bounty up to $1M — 量化 UAF 防御的市场价值。 

**内存安全语言的采用在成本上具有竞争力。** Google 的 Android 轨迹（6 年来 76% → 20% 的内存安全错误）表明，*将新代码*重定向到内存安全语言的每个 CVE 预防成本比继续强化 C/C++ 的成本要低。 

## §6 Mochi 改编说明
 **这是与 Mochi 的 Cell 设计最相关的行业主题。**

 - **Mochi 的生成标签是一种时间安全机制。** 每个 Cell 上的 12 位生成字段正是 CHERI 在硬件中提供的撤销令牌类型 - 一种表示“此句柄已过时，因为底层对象已被回收”的方式。 MEP-41 应该“明确地”将生成标签定义为 Mochi 的 UAF 防御，并引用行业数据来说明为什么 UAF 是主要的 bug 类别。 
- **“通过构造证明”的故事是 Mochi 最有力的主张。** Mochi 源代码无法生成释放后使用，因为 (a) 每次取消引用时都会检查单元句柄，并且 (b) 计划的标记清除可确保单元在重用其生成之前变得不可访问。 MEP-41 应明确提出这一主张。 
- **CHERI 并行是正确的架构框架。** Mochi 的 Cell 是一个具有撤销标签（生成）的类似 CHERI 功能的软件。 CHERIoT 是硬件模拟； Mochi 是语言运行时的类似物。 MEP-41 应指出并行（另请参见verification/10）。 
- **12 位一代选择具有直接的行业模拟。** ARM MTE 使用 4 位标签； CHERI 使用更大的对象标识字段。 Mochi 的 12 位正好位于中间 — 足够长，足以使 ABA 风格的过时句柄重用极不可能（重用冲突率为 4096 分之一，由于标记-清除排序，实际序列要低得多）。 MEP-41 应根据此比较集证明 12 位选择的合理性。 
- **行业数据反驳“只是强化C/C++”。** Stenberg、Chrome、微软、Android都表明缓解措施是部分的。 在语言中*防止* UAF 的唯一方法是通过设计。 MEP-41 可以用它来证明 Mochi 的存在。 
- **kCFI / kMSAN / Scudo / MTE 是*纵深防御*，而不是预防。** Mochi 声称是*预防*。 MEP-41 应清楚地阐明这种区别。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该明确声明“Mochi 通过构造防止释放后使用”作为首要声明？ 这是事实，也是 Mochi 可以做出的最有说服力的主张。 
2. MEP-41 是否应该根据 ARM MTE 4 位选择和 CHERI 更大字段选择来证明 12 位生成标签的合理性？ 这样做可以使安全架构师的设计变得清晰易读。 
3. MEP-41 是否应该致力于 ABA 风格的陈旧句柄重用分析——即发布生成标签冲突和缓解措施的最坏情况（标记-清除排序）？ 
4. MEP-41 是否应该引用 2024 年 IEEE S&P“C 的完整空间和时间内存安全”论文作为 Mochi 作为一种新语言而避免的“难度基准”？ 
5. CHERI 以硬件形式发货。 MEP-41 是否应该在未来的 MEP 中致力于“Mochi-on-CHERI”探索，预计硬件功能机器可能成为像 Mochi's Cell 这样的软件功能设计的自然部署目标？
