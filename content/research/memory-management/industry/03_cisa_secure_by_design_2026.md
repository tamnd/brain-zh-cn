---
title: "CISA 设计安全承诺和 2026 年 1 月内存安全截止日期"
description: "美国联邦自愿承诺为内存安全路线图设定了事实上的行业基线。"
tags: ["memory-safety", "industry"]
weight: 30
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - CISA 安全设计页面：https://www.cisa.gov/securebydesign
 - CISA 安全设计承诺：https://www.cisa.gov/securebydesign/pledge
 - 承诺签署者列表：https://www.cisa.gov/securebydesign/pledge/secure-design-pledge-signers
 - **“产品安全不良做法”**出版物（2024 年 10 月，更新）：https://www.ic3.gov/CSA/2024/241016-2.pdf ； CISA 页面 https://www.cisa.gov/resources-tools/resources/product-security-bad-practices
 - CISA 设计安全承诺进度报告：https://www.cisa.gov/securebydesign/pledge/progress-reports
 - 原始公告（2024 年 5 月）：**“CISA 宣布领先技术提供商的安全设计承诺”**。 https://www.cisa.gov/news-events/news/cisa-announces-secure-design-commitments-leading-technology-providers
 - 行业分析：DEVOPSdigest，**“修复它或面对后果：CISA 的内存安全集合”**。 https://www.devopsdigest.com/fix-it-or-face-the-consequences-cisas-memory-safe-muster
 - RunSafe Security，**“CISA 的 2026 年内存安全截止日期”**。 https://runsafesecurity.com/blog/cisa-memory-safety-ot-leaders/

 ## §2 机制
 CISA 设计安全承诺是软件制造商对七个安全目标的**自愿公开承诺**。 它于 2024 年 5 月推出，有 68 名初始签署者； 到 2026 年，这一数字已增至**约 300 个组织**，包括 Microsoft、Google、AWS、IBM、Cloudflare、GitHub、Fortinet、BeyondTrust、Hewlett Packard Enterprise、BitGo 和许多较小的供应商。 

这七个目标是：
 1. **多重身份验证** — 一年内可衡量的进展。 
2. **默认密码** — 减少跨产品线的默认密码。 
3. **减少各类漏洞** - 这是**内存安全目标**。 
4. **安全补丁** — 客户补丁采用率显着增加。 
5. **漏洞披露政策** — 发布明确的 VDP 和 CVE 覆盖范围。 
6. **CVE** — 为所有关键/高严重性漏洞发布准确、完整的 CVE。 
7. **入侵证据** — 为客户提供检测入侵的方法。 

根据目标 3，CISA 的 **“产品安全不良实践”** 配套指南指定软件制造商应在 2026 年 1 月 1 日之前发布 **内存安全路线图**，概述其消除内存安全漏洞的优先方法 - 特别是面向网络的代码和加密代码。 路线图应详细说明向内存安全语言或防止内存安全漏洞的硬件功能（如 CHERI）的过渡计划。 

2024 年 CISA 的框架是，**未能在 2026 年 1 月 1 日之前发布内存安全路线图是“危险的，并且会显着增加对国家安全、国家经济安全以及国家公共健康和安全的风险”**。 

## §3 范围和限制
 **范围。** 企业软件产品和服务，包括本地软件、云服务和 SaaS。 尽管公司可以自愿展示进展，但实体产品（物联网、消费电子产品）并不属于该承诺的主要范围。 

**限制。** 该承诺是*自愿的*。 CISA 不强制执行，也不验证遵守情况。 没有集中的记分卡来表明谁在 2026 年 1 月的截止日期之前实际发布了路线图； 公司按照自己的进度在 CISA 进度报告页面上发布个人进度报告。 命名的内存安全语言列表是隐式的 - CISA 的文本语言重复标准集（Rust、Go、C#、Java、Swift、Python、JavaScript），但没有正式的认证机制。

## §4 2026 年 5 月状态
 **截止日期已过； 合规性是自愿的且不一致。** 截至 2026 年 5 月：
 - 约 300 名签署者，仍在增加。 
- 几个主要签署者（Cloudflare、Fortinet、BeyondTrust）已经发布了引用内存安全路线图的进度报告。 
- CISA 没有在 2026 年 1 月内存安全路线图截止日期之前发布综合“合规记分卡”； CISA 的执法姿态是“通过采购语言进行点名羞辱”，而不是直接执法。 
- 联邦采购指南越来越多地将设计安全一致性作为采购输入，特别是在国防部/民用机构软件采购方面。 
- 2025 年推出的国防部 SWFT（软件快速通道）框架明确奖励安全设计一致性，为国防部网络上的产品提供更快的安全授权。 

重要的是，**CISA 不需要内存安全语言**。 该承诺需要一个**路线图**。 制造商可以通过可靠的迁移计划、硬件功能替代方案 (CHERI) 来满足承诺书的要求，如果有证据支持，甚至只是增强的静态分析规则。 然而，政治信号是明确的：联邦政府认为内存安全语言是首选方向。 

## §5 成本
 对于签署者来说，成本主要是对七个目标的内部承诺加上制定路线图的工程工作。 微软和谷歌已经做好了签署的准备，因为他们已经进行了大量的内存安全投资。 对于较小的供应商来说，可见的成本是制定可靠路线图的工程工作——通常需要花费数月、多团队的努力来清点 C/C++ 代码库、优先考虑面向网络的组件并承诺迁移时间表。 

隐性成本是声誉：不签署或在没有可靠路线图的情况下签署，在联邦采购中日益带来声誉风险。 

## §6 Mochi 改编说明
 CISA 承诺是 **MEP-41 反对的最重要的行业政策文件** — 因为 Mochi 可能希望公开声明内存安全类别资格，而 CISA 的框架是美国政府的主导分类标准。 

- **Mochi 语言完全属于 CISA 隐式认可的“内存安全语言”类别。** MEP-41 应明确声明这一声明，并引用 CISA 的产品安全不良实践和标准列表（Rust / Go / C# / Java / Swift / Python / JavaScript）。 Mochi 就属于这个家族。 
- **Mochi 的 vm3 运行时是在 Go 中实现的。** Go 位于 CISA 的隐式列表中。 起源链——Mochi 安全性依赖于 vm3 运行时正确性，vm3 在 Go 中，Go 是内存安全的——是证明 Java-on-JVM 或 Python-on-CPython 合理性的“同一条链”。 MEP-41 应该声称与那些广为接受的例子相同。 
- **MEP-41 无需承诺路线图。** Mochi 不是 CISA 承诺签署者（Mochi 不是供应商）。 但 MEP-41 *应该*记录 Mochi 在语言分类中的位置，以便任何下游 Mochi 用户（*是*签名者）都可以将 Mochi 的采用视为与路线图一致。 
- **正确的言辞**：指出“Mochi 旨在使 CISA 设计安全承诺的签署者能够将其用作其内存安全路线图的一部分，相当于选择任何其他命名的内存安全语言”。 这对于采用 Mochi 的组织来说是诚实的、有道理的且有用的。 
- **CHERI/硬件功能替代方案也在范围内。** CISA 框架明确允许硬件功能解决方案作为内存安全语言迁移的替代方案。 Mochi 的 Cell 设计是一个*软件*功能机器（参见验证/10）。 MEP-41 可以注意到 Mochi 与 CHERI / CHERIoT 的结构兼容性，即使它不需要 CHERI 硬件。

## §7 MEP-41 的开放问题
 1. MEP-41是否应该参考CISA / NSA / ONCD框架明确声明“内存安全语言”地位？ 这是目前价值最高的廉价声明。 
2. Mochi 是否应该维护一份面向公众的一页“内存安全声明”，适合下游组织附加到其 CISA 路线图上？ 
3. Mochi的“运行时是Go，语言是Mochi”与“运行时是C，语言是Python”或“运行时是C++，语言是V8/JavaScript”完全类似。 MEP-41 是否应该明确地进行这样的类比？ 
4. CISA 的框架更喜欢内存安全语言，但允许 CHERI 风格的硬件功能。 MEP-41 是否应该证明 Mochi 的 Cell-as-capability 设计*两者*——语言层的内存安全*和*运行时层的功能安全？ 这是比仅标准语言定位更强有力的主张。 
5. MEP-41 是否应该针对美国联邦客户使用 Mochi 的情况保留一项条款，即承诺 Mochi 将跟踪美国联邦内存安全指南的演变，特别是 2026 年 1 月之后的任何 CISA / NSA / OMB 更新？
