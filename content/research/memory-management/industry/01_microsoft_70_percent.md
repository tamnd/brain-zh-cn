---
title: "Microsoft“70% 的 CVE 属于内存安全”统计"
description: "有关内存安全漏洞流行率的规范行业数据点以及截至 2026 年的每次后续行动。"
tags: ["memory-safety", "industry"]
weight: 10
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 米勒（MSRC）。 **“软件漏洞缓解领域的趋势、挑战和战略转变”**，BlueHat IL 2019。70% 数字的主要来源。 
- MSRC 博客：**“实现更安全代码的主动方法”**（2019 年 7 月）。 https://www.microsoft.com/en-us/msrc/blog/2019/07/a-proactive-approach-to-more-secure-code
 - MSRC 博客：**“我们需要一种更安全的系统编程语言”**（2019 年 7 月）。 https://www.microsoft.com/en-us/msrc/blog/2019/07/we-need-a-safer-systems-programming-language
 - CISA。 **“软件产品中对内存安全的迫切需求”**（2023 年 12 月）。 https://www.cisa.gov/news-events/news/urgent-need-memory-safety-software-products
 - NSA/CISA 联合网络安全信息表（2025 年 6 月）。 U/OO/172709-25 | PP-25-2574 | **“内存安全语言：减少现代软件开发中的漏洞”**。 https://media.defense.gov/2025/Jun/23/2003742198/-1/-1/0/CSI_MEMORY_SAFE_LANGUAGES_REDUCING_VULNERABILITIES_IN_MODERN_SOFTWARE_DEVELOPMENT.PDF
 - 白宫 ONCD，**“回到基础”**（2024 年 2 月）。 https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/02/Final-ONCD-Technical-Report.pdf

 ## §2 索赔
 Matt Miller 的 2019 BlueHat IL 演示报告称，从 **2006 年到 2018 年**，每年 Microsoft 分配 CVE 的漏洞中约有 **70%** 是内存安全问题 - 缓冲区溢出、释放后使用、双重释放、未初始化内存、越界读/写、类型混淆等。 从那以后，70% 的数字一直是行业的标准简写，尽管微软在 2018 年之后的几年里从未发布过官方后续文件重申这一百分比。 

该数字是*百分比*，而不是绝对计数。 它报告了 Microsoft 分配的 CVE 中被分类为内存安全的部分（因此它捕获了 Microsoft 生态系统 - Windows、Office、Edge、Azure、Visual Studio 运行时等）。 它并不直接影响其他生态系统，尽管 Google Chrome（约 70% 的严重错误）、Mozilla Firefox（一项分析中 34 个严重/高漏洞中的 32 个）和 Apple（每年多个高严重性 iOS 漏洞）也报告了类似的数字。 

## §3 范围和限制
 **范围。** 2006-2018 年 Microsoft 分配的 CVE，涵盖以 C/C++ 代码库为主的 Microsoft 产品组合。 

**限制。** (1) 百分比，而非绝对。 多年来，CVE 总数一直在“增长”，因此 70% 的持平仍然意味着每年内存安全错误的绝对值都会增加。 (2) 2018 年之后，微软并未正式重述该数字。2025 年 NSA/CISA CSI 引用了持续的数据点，但使用 Google 的“野外使用的 75% 的 CVE 涉及内存漏洞”（零号项目）作为最新佐证。 (3) 一些评论者认为，百分比数字实际情况并不乐观：从 70% 下降到 50% 可能来自“更多的非内存错误”，而不是更少的内存错误。 

## §4 2026 年 5 月状态
 **仍然是规范引用。** 2025 年 NSA/CISA 联合 CSI 继续采用源自 2019 年原始数据的“图 1：Microsoft CVE | 内存安全与非内存安全补丁”。 CISA 的 2023 年“内存安全的迫切需求”咨询倾向于 70% 的数字。 2024 年白宫 ONCD 报告引用了它。 2025 CSI 更新了这一情况，指出微软的数字“从 2016 年的约 70% 下降到最近研究中的 50%”，将下降归因于微软在缓解措施（ASLR、CFG、CET、硬件强制堆栈保护）方面的投资，但 50% 仍然占所有 CVE 的一半，这是一个很大的份额。 

70% 的数字实际上已经成为监管的口号。 从 2022 年起，每一份美国联邦网络安全文件都会引用它。 该数字也是 CISA Secure-by-Design 承诺内存安全路线图要求（截止日期为 2026 年 1 月 1 日）的事实上的理由。

## §5 成本
 这个数字本身的生产成本并不高（在一次会议上提出的 MSRC 内部分析）。 引用它的“后果”是巨大的：它支撑着每一个多年的企业 Rust 采用计划（微软自己在 Azure / Windows 组件中的 Rust 努力，谷歌的 Android Rust，AWS 的 Rust-in-Firecracker）。 从 2020 年到 2026 年，仅 Microsoft Rust 的采用成本就高达数百个工程师年。 

佐证：谷歌公布的 Android 数据（参见 Industry/02）——随着 Rust 采用的推动，内存安全错误从 2019 年的 223 个下降到 2024 年的 50 个以下——显示了内存安全语言策略可以产生的*增量*。 微软尚未公开发布类似的 Rust 采用影响数据。 

## §6 Mochi 改编说明
 70% 的数字是任何内存安全论证文档中**被引用次数最多的数字**，MEP-41 应该准确地引用它一次，并附上适当的警告。 

- **Mochi 可以声明类别资格。** CISA / NSA / ONCD 框架是“内存安全语言”作为*类别*。 Mochi 语言是内存安全的，就像 Go、Java、C#、Python、Swift、Rust、JavaScript 一样：通过构造保证可以防止 Miller 70% 覆盖的 bug 类。 MEP-41 应明确声明属于这一类别。 
- **Mochi 不应该过度宣称。** Mochi 的安全性是由 vm3 运行时强制执行的（它本身是 Go 托管的，因此继承了 Go 的安全性，而 Go 的安全性又继承自`runtime`和操作系统）。 MEP-41 应该说实话，Mochi 的安全堆栈并不比 Go 的运行时更健全。 这与 CISA 框架对待 Java（通过 JVM 实现内存安全）和 Python（通过 CPython 实现内存安全）的方式相匹配。 
- **引用一次 70% 的数字，然后继续。** 每个内存安全文档都这样做，并且该数字已成为监管样板。 MEP-41 应该效仿，而不是重新得出自己的统计数据。 
- **注意 2024-2025 年的趋势。** 据报道，微软的数字已降至 50%，Android 的数字降至 20% 以下（谷歌于 2025 年末宣布）。 MEP-41 可以将此作为“策略有效”的证据——内存安全语言的采用明显减少了 CVE 份额。 

## §7 MEP-41 的开放问题
 1. MEP-41 应该引用 70% 的数字作为“激励”数字，还是作为“类别成员资格理由”数字？ 它们是不同的修辞动作。 
2. Mochi 语言很小。 一旦用户群足够大，MEP-41 是否应该承诺发布每年的漏洞计数（类似于 Microsoft / Android）？ 廉价的远期承诺，有用的信誉。 
3. MEP-41 是否应该区分“Mochi 源 CVE”（程序员的错误，类型安全的 CVE 仍然可能）和“Mochi 运行时 CVE”（vm3 / vm3jit 错误，可能存在内存安全隐患）？ 对于任何未来的安全披露政策来说，这是正确的区别。 
4. 50% 的 Microsoft / 20% 的 Android 轨迹表明，即使使用内存安全的语言，*一些*内存安全问题仍然存在（通常在 FFI 边界，在`unsafe`块，以 JIT 形式）。 MEP-41 是否应该预见到这一点——即提前声明 Mochi 运行时内存安全错误是“可能的”，并且会有一个处理这些错误的流程？
