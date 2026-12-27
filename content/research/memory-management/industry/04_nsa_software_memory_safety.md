---
title: "NSA《软件内存安全》指南（2022 年）和 2025 年 6 月重新发布"
description: "NSA 的正式语言级别指南、命名语言列表以及联合 CISA 重新发布。"
tags: ["memory-safety", "industry"]
weight: 40
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 美国国家安全局。 **“软件内存安全”** 网络安全信息表，2022 年 11 月。 https://www.nsa.gov/Press-Room/News-Highlights/Article/Article/3215760/nsa-releases-guidance-on-how-to-protect-against-software-memory-safety-issues/
 - NSA + CISA 联合 CSI。 **“内存安全语言：减少现代软件开发中的漏洞”**，2025 年 6 月。U/OO/172709-25 | PP-25-2574。 https://media.defense.gov/2025/Jun/23/2003742198/-1/-1/0/CSI_MEMORY_SAFE_LANGUAGES_REDUCING_VULNERABILITIES_IN_MODERN_SOFTWARE_DEVELOPMENT.PDF
 - CISA 警报（2025 年 6 月 24 日）：**“发布了减少内存相关漏洞的新指南”**。 https://www.cisa.gov/news-events/alerts/2025/06/24/new-guidance-released-reducing-内存-相关-漏洞
 - NSA 关于 2025 CSI 的新闻稿：https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4223298/
 - CISA / NSA 联合 **“内存安全路线图案例”** (2023)。 
- 报道范围：The Register，**“CISA、NSA 重复呼吁内存安全编程语言”**（2025 年 6 月）。 https://www.theregister.com/2025/06/27/cisa_nsa_call_formemory_safe_languages/
 - CPO 杂志对 2025 年再版的分析。 https://www.cpomagazine.com/cyber-security/new-cisa-nsa-joint-report-reiterates-call-for-memory-safe-languages/

 ## §2 机制
 NSA 2022 年 11 月的网络安全信息表是**第一份正式推荐内存安全语言的美国联邦政府文件**。 它将内存安全漏洞确定为“最容易利用的软件缺陷类别”，并建议软件开发人员和组织采用内存安全语言。 

2022 年的工作表将以下语言列为内存安全的语言：**C#、Go、Java、Ruby、Rust、Swift**。 值得注意的是，原始列表中没有：Python（可能是出于性能/GC 相关的原因）、JavaScript（NSA 没有明确解决它）。 

2025 年 6 月 NSA-CISA 联合重新发布**“内存安全语言：减少现代软件开发中的漏洞”**，扩展并更新了这一框架。 2025 年主要新增内容：

 - 确定采用内存安全语言的**主要障碍**：遗留代码依赖性、特定领域的工具不成熟、开发人员培训、硬实时/内核代码的性能问题。 
- 为每个人提供**实用的解决方案**：渐进的互操作策略、语言级保护、库支持、强大的工具、开发人员培训计划。 
- 引用 Microsoft 的 CVE 数据（70% 的数字，请参阅 Industry/01）和 Google 的 Android Rust 轨迹（到 2024 年为 76% → 24%）作为实证依据。 
- 参考 Google 零项目数据：**野外使用的 CVE 中 75% 涉及内存漏洞**。 
- 将 Android 阐述为语言策略驱动的安全改进的**成功故事**。 

## §3 范围和限制
 **范围。** 向“国家安全客户、关键基础设施运营商、软件制造商和更广泛的软件生态系统”提出建议。 不是监管； 指导。 

**限制。** 美国国家安全局不直接执行该指南。 它向采购官员、国防承包商和关键基础设施运营商发出“信号”，表明预计将采用内存安全语言。 2022 年工作表的命名语言列表*提供信息，但并非详尽无遗* - 未隐式排除列表中的语言（例如 Python、JavaScript、Kotlin）； 它们根本就没有被列举出来。 

2025 年重新发布承认**内存安全语言的采用并不是一个完整的解决方案**。 深度防御（消毒器、模糊器、运行时检查、硬件缓解措施）仍然是必要的。

## §4 2026 年 5 月状态
 **2025 年 6 月 NSA + CISA 联合 CSI 是当前的规范参考。** 它被引用于：
 - 国防部采购指导文件（例如 SWFT 框架）。 
- 民间机构联邦采购语言。 
- CISA Secure-by-Design 承诺的内存安全路线图指南。 
- 国际同等机构（英国 NCSC、五眼协调产出）。 

2025 年重新发行*含蓄地认可*Rust 作为系统级工作的首选方向 - 它被反复引用为主要示例 - 但没有强制要求使用特定的语言。 五眼联盟2023-2024年联合协调（“设计安全国际原则”）也呼应了同样的路线。 

截至 2026 年 5 月，美国国家安全局 (NSA) 不再计划重新发布这项研究成果； 2025 年 6 月的文档是实时文档。 

## §5 成本
 美国国家安全局制定该指南的成本可以忽略不计。 遵守规定的“行业成本”是巨大的——谷歌、微软、AWS、Meta、苹果公司耗资数十亿美元的 Rust/安全语言采用计划在一定程度上都是由像本指南这样的联邦政府信号驱动的。 

特别是对于 Mochi 来说，成本为零：Mochi 语言已经是内存安全的，就像 NSA 命名的语言一样。 

## §6 Mochi 改编说明
 NSA 指南是 **Mochi 可以引用来声明类别资格的主要联邦政府权威**。 

- **Mochi 属于 NSA 列表。** Mochi 语言与 Go（在列表中）具有相同的内存安全属性。 vm3 运行时是用 Go 实现的。 MEP-41 应该明确地进行类比：“Mochi 是内存安全的，就像 Java、Python、JavaScript、Go、Rust、C# 和 Swift 是内存安全的一样——通过构造语言级别防止缓冲区溢出、释放后使用以及 NSA 列举的其他 CWE-119 / CWE-416 / CWE-787 类。”
 - **美国国家安全局的名单是非正式的，未经认证。** 没有 Mochi-on-NSA 名单程序可供遵循。 正确的做法是 MEP-41 认领该财产并让下游用户携带该引用。 
- **2025 CSI 的“采用障碍”部分很有启发性。** 所提到的障碍——遗留代码、工具不成熟、开发人员培训、性能——正是像 Mochi 这样的小型新语言可以预先解决的问题。 MEP-41 可以将 Mochi 定位为通过设计“避免”这些障碍。 
- **明确引用2025年联合CSI。**这是当前的权威文件。 引用它可以使 MEP-41 立即获得联邦政府的可读性。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该直接请求列入任何未来的 NSA / CISA 内存安全语言枚举？ 看似合理，但为时过早。 
2. MEP-41 是否应该声明 Mochi 的构造内存安全性与 Java 的 JVM 强制安全性或 Go 的运行时强制安全性“同等”，而不是与 Rust 的编译时安全性相同？ 这是更诚实的框架——Mochi 动态地而不是静态地强制安全。 
3. MEP-41 是否应该预见下一次 NSA / CISA 更新（可能是 2026-2027 年）并承诺跟踪其语言列表？ 
4. 2025 CSI 强调“语言级保护、库支持、强大的工具、开发人员培训”作为四大支柱要求。 MEP-41 是否应该盘点 Mochi 在这四个方面的立场（语言：是，库：正在进行中，工具：正在进行中，培训：最低限度）并致力于制定计划？ 
5. Mochi 是否想要声明 NSA-CSI 类别资格，或者只是“引用”NSA-CSI 作为标准框架？ 第一个更强； 第二个更安全。
