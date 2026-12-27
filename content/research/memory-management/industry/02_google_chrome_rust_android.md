---
title: "谷歌：Android Rust、Chrome Rust、V8 沙盒"
description: "Google 发布了 2022-2026 年内存安全进展数据 - Android 的 76% → <20% 轨迹、CVE-2025-48530 险些发生、V8 沙箱。"
tags: ["memory-safety", "industry"]
weight: 20
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - 谷歌在线安全博客。 **“Android 中的 Rust：快速行动并修复问题”**（2025 年 11 月）。 https://security.googleblog.com/2025/11/rust-in-android-move-fast-fix-things.html
 - 报道：The Hacker News，**“Rust 采用首次使 Android 内存安全错误率低于 20%”**（2025 年 11 月）。 https://thehackernews.com/2025/11/rust-adoption-drives-android-memory.html
 - 2024 年基线：黑客新闻，**“Google 转向 Rust 编程将 Android 内存漏洞减少了 68%”**（2024 年 9 月）。 https://thehackernews.com/2024/09/googles-shift-to-rust-programming-cuts.html
 - The Register，**“Google 的 Rust 在安全编码推送中消除了 Android 中的错误”**（2024 年 9 月）。 https://www.theregister.com/2024/09/25/google_rust_safe_code_android/
 - Android 开源项目内存安全页面。 https://source.android.com/docs/security/test/memory-safety
 - Chrome 安全季度摘要：https://www.chromium.org/Home/chromium-security/quarterly-updates/（2024 年第 1 季度至第 4 季度、2025 年第 1 季度至第 3 季度均可用）。 
- V8 沙箱自述文件：https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md
 - CVE-2025-48530（CrabbyAVIF、CVSS 8.1）：Android 中第一个险些发生的 Rust 内存安全 CVE，已于 2025 年 8 月安全更新中修补。 

## §2 索赔
 谷歌发布了有关多年内存安全语言采用计划的最详细的行业数据集：

 - **Android 2019**：所有 Android 漏洞中有 76% 涉及内存安全问题，绝对数量有 223 个内存安全 CVE。 
- **Android 2024**：下降至 24%。 绝对内存安全错误数低于 50。 
- **Android 2025**：**首次低于 20%**。 2025 年也是第一年 **Android 中添加的 Rust 行数多于 C++行数**。 
- **Rust 漏洞密度与 C/C++**：Google 报告称，与 Android 中的 C/C++ 代码相比，Rust 代码的内存安全漏洞密度*1000× 降低*。 
- **流程效率**：与 C/C++ 更改相比，Rust 更改的回滚率低 4 倍，代码审查时间减少 25% — *在 Google 的框架中，*安全的路径也是更快的路径*。 
- **第一个 Rust 险些发生**：CVE-2025-48530（2025 年 8 月）、CVSS 8.1、CrabbyAVIF 中的线性缓冲区溢出（用以下语言编写的 AVIF 解析器）`unsafe`锈）。 在公开发布之前被捕。 Scudo 分配器使其在 Pixel 上不可利用。 

对于 Chrome：
 - **Rust JSON 解析器**：在除 Android WebView 之外的所有平台上滚动到 100%。 p50 时解码速度快 25-40%，p99 解码速度快 42-99.5%。 
- **Rust PNG 解码器**：登陆 Chromium 树，有望在 2025 年初进行 Finch 实验。 
- **内存安全的浏览器内核原型**：使用 Rust，迭代到 2024-2025 年。 
- **V8 沙箱**：截至 2025 年末，官方仍“正在开发中，不是安全边界”，但 Leaptiering 为 JavaScript 调用提供了细粒度的 CFI； BytecodeArrays / WasmInstanceObject 的可信空间迁移已完成； 字节码验证器正在开发中。 

## §3 范围和限制
 **范围。** Android 用户空间组件（大多数用 Rust 或 Kotlin/Java 编写的新代码）、Chrome 浏览器解析器（PNG、JSON、Web 字体）、V8 沙箱和 CFI 强化、Android Linux 内核（6.12 发布了 Google 的第一个生产 Rust 驱动程序，以及与 Arm 和 Collabora 合作的 Rust 内核模式 GPU 驱动程序）。 

**限制。** 内存安全 CVE *份额*正在下降，但绝对计数非零且零日漏洞仍在继续（2025 年将出现 8 个 Chrome 零日漏洞：CVE-2025-2783、-4664、-5419、-6554、-6558、-10585、-13223、-14174）。 V8 零日漏洞主要是 JIT 编译器中的类型混淆错误——这正是 Mochi 的 vm3jit 将面临的类别。 V8沙箱还不是安全边界。 C/C++ 仍然是 Chrome 的主体，也是 Android 的很大一部分。 

## §4 2026 年 5 月状态
 **成熟、持续且公开跟踪。** Google 发布季度 Chrome 安全摘要，其中包含明确的内存安全进度数据。 Android Rust 现在是新代码的主要路径； Rust-in-Linux 内核工作已发布其第一个生产驱动程序（Android 6.12 内核）。 该策略不是重写遗留代码，而是确保新代码是内存安全的——以漏洞集中在新的/最近修改的代码中的经验观察为基础（“指数衰减”假设）。 

Google 公开报道了 CrabbyAVIF 险些发生的事件 (CVE-2025-48530)，以确认该策略“有效”：即使`unsafe`发生 Rust bug，Scudo 分配器的保护页面使其不可利用； Google 计划继续针对足够严重的 Scudo 可缓解错误发布 CVE，努力使 Scudo 在所有 Android 设备上强制执行。 

## §5 成本
 2020 年至 2026 年将有数百个工程师年。 Google 尚未公布精确的成本数字，但可见的可交付成果包括：Rust 工具链集成到 AOSP、Linux 内核构建中的 Rust 支持、Chromium 中数十个解析器/编解码器的 Rust 端口、V8 沙箱 + Leaptiering + 字节码验证器工作、Android Java/Kotlin 运行时强化、Scudo 分配器、LibAFL 集成。 仅 Android Rust 工作就记录在 2021 年至 2025 年的多篇 Google 在线安全博客文章中。 估计：在此期间直接劳动力成本约为 100-2 亿美元，通过 Google 自身的安全改进（CVE 计数）和降低回滚率（每次更改提高 4 倍）来偿还。 

## §6 Mochi 改编说明
 谷歌的数据是任何“我们是一种内存安全语言”主张的**最有力的单一经验依据**，MEP-41 应该使用它。 

- **Android 76%→20% 的轨迹是值得引用的标题数字。**它是该领域最引人注目的单一图表。 MEP-41 应复制或引用 2025 年 11 月的 Google 博客文章作为内存安全语言大规模提供可衡量的安全性胜利的主要证据。 
- **采用“新代码，而不是重写”框架。** Google 的明确策略是专注于新代码，引用了漏洞集中在新/最近修改的代码中的经验观察结果。 Mochi 是“全新”代码，因为它没有遗留的 C++ 需要改造。 MEP-41 可以将此视为结构性优势。 
- **CrabbyAVIF 的未遂事件是正确的警示故事。** 它表明，即使 Rust-with-`unsafe`可能会出现缓冲区溢出。 Mochi 的教训：Mochi 源语言是安全的； Go 实现的运行时并不会仅仅因为它在 Go 中就自动安全（Go 有自己的`unsafe`包裹）。 MEP-41 应将运行时调用为 TCB。 
- **V8 零日是一个警告。** Mochi 的 vm3jit 与 V8 属于“同一类别”——解释语言的 JIT，其中 JIT 本身是在`unsafe`宿主语言代码。 2025 V8 类型混淆零日漏洞（CVE-2025-6554、-10585、-13223）正是 vm3jit 可能表现出的错误类别。 MEP-41 应致力于 (a) 模糊 JIT，(b) 有选择地禁用 JIT 以进行高保证部署，(c) 记录 JIT 在 TCB 中的作用。 
- **V8 沙箱概念是 vm3jit 爆炸半径的正确模型。** Google 的 V8 沙箱旨在*包含* JIT 妥协，即使 JIT 有错误。 Mochi 可以追求类似的“vm3jit 沙箱”——将 JIT 的输出限制在指定区域——尽管这将是未来的 MEP，而不是 MEP-41。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该以 Android 76% → 20% 的数字作为主要行业数据点来领先？ 这是 Google 发布的最引人注目的最新数据。 
2. 一旦用户群支持，Mochi 是否应该承诺以 Android 风格发布年度内存安全统计数据？ 
3. Android Scudo 分配器的保护页面将 CVE-2025-48530 变成了不可利用的错误。 Mochi 的竞技场分配器是否具有类似的纵深防御？ 如果没有，MEP-41 是否应该指定在竞技场之间或板之间“添加”保护页面？ 
4. V8 风格的沙箱模型（将 JIT 内存访问限制在定义的区域）是 vm3jit 的正确架构方向。 MEP-41 是否应该将此作为未来的工作提及？ 
5.“2025 年添加的 Rust 行数比 C++ 多”里程碑是一个值得关注的指标。 Mochi 的类似物：跟踪 Mochi 源代码与`unsafe`进入运行时。 值得致力于发布。
