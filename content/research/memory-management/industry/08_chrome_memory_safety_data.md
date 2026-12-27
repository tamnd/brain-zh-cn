---
title: "Chrome 内存安全数据和 Rust-in-Chrome 的推出"
description: "Chrome Security 发布了 2024-2026 年每季度内存安全数据、JSON / PNG / 字体 Rust 部署以及 V8 沙箱。"
tags: ["memory-safety", "industry"]
weight: 80
date: 2026-05-18T17:00:00+07:00
---

## §1 出处
 - Chrome 安全季度摘要：https://www.chromium.org/Home/chromium-security/quarterly-updates/
 - **2024 年第一季度**：https://groups.google.com/a/chromium.org/g/chromium-dev/c/K_HO5LsPDKc
 - **2024 年第 2 季度**：https://groups.google.com/a/chromium.org/g/chromium-dev/c/cMM7RIc1kZI
 - **2024 年第 3 季度**：https://groups.google.com/a/chromium.org/g/chromium-dev/c/KOmfh5BW6Mw
 - **2025 年第 3 季度**：https://groups.google.com/a/chromium.org/g/security-dev/c/s-UR_4pJvOY
 - Chromium 内存安全政策页面：https://www.chromium.org/Home/chromium-security/memory-safety/
 - V8 沙盒自述文件：https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md
 - 2025 年漏洞概况：Quttera，**“Chrome 2025 年漏洞概况内部：V8 和核心组件中揭示的 80 个 CVE”**。 https://blog.quttera.com/post/inside-chrome-80-vulnerability-since-jan-2025
 - Penligent AI，**“2025 年利用的 Chrome 零日漏洞”**（CVE-2025-14174 分析）。 https://www.penligent.ai/hackinglabs/chrome-zero-day-vulnerability-exploited-in-2025-a-compressive-analysis-of-cve-2025-14174-v8-type-confusion-and-sandbox-escapes/

 ## §2 数据
 Chrome 已发布的内存安全部署（精选亮点，2024-2025 年）：

 **已发货或正在生产中的 Rust 组件**
 - **JSON 解析器**（2024 年第 3 季度）：Rust 替换在除 Android WebView 之外的所有平台上达到 100%。 性能：p50 时解码速度提高 25-40%，p99 时解码速度提高 42-99.5%。 在进程内运行，因为内存安全代码不需要沙箱。 
- **PNG 解码器**（2024 年第 3 季度 → 2025 年）：Rust 替代品登陆 Chromium 树； Finch 实验计划于 2025 年初进行。目标：移除 C`libpng`完全图书馆。 
- **Web 字体解析器**：Rust 重写正在进行中（在 2025 年状态中引用）。 
- **内存安全的浏览器内核原型**（2024 年第 1 季度至第 4 季度 + 2025 年第 3 季度）：浏览器内核概念的 Rust 模型，包括文档、导航、会话历史记录、进程模型。 
- **LibAFL 模糊器**（2025 年第 3 季度）：基于 Rust 的可重用模糊器组件库已集成到 Chrome 中。 

**C++ 剩余部分的纵深防御**
 - **西班牙化**（2024 年第 3 季度）：`-Wunsafe-buffers-usage`警告扩展到 **850 万行 C++**。 
- **V8 沙箱**（多季度）：BytecodeArrays 和 WasmInstanceObject 的可信空间迁移，正在开发的字节码验证器，`mseal`基于可执行内存密封、基于内存保护密钥的前沿 CFI 正在研究中。 
- **Leaptiering**（2024 年第 3 季度）：已发布，为 JavaScript 调用提供细粒度的前沿 CFI。 
- **应用程序绑定的 cookie 加密**（2024 年第 3 季度）：推出，导致检测到的 Windows cookie 盗窃事件显着减少。 

**消毒剂/模糊测试基础设施**
 - AddressSanitizer、MemorySanitizer、UndefinedBehaviorSanitizer、控制流完整性、libFuzzer、AFL — 所有这些都将继续捕获预发布的大多数漏洞。 

**2024-2025 年值得注意的内存安全 CVE**
 - CVE-2024-3157（合成中的越界写入，21K 美元赏金）。 
- CVE-2024-3515（Dawn 中的 UAF，堆损坏）。 
- CVE-2024-3516（ANGLE 中堆缓冲区溢出）。 
- 2025 年 8 个被积极利用的 Chrome 零日漏洞：CVE-2025-2783（通过 Mojo 进行沙箱逃逸）、CVE-2025-4664、CVE-2025-5419、CVE-2025-6554（V8 类型混淆）、CVE-2025-6558、CVE-2025-10585（V8） 类型混淆）、CVE-2025-13223（V8 类型混淆）、CVE-2025-14174（ANGLE 越界、CISA KEV，联邦补丁截止日期为 2026 年 1 月 2 日）。 
- CVE-2025-13224：Google Big Sleep AI 代理标记的 V8 类型混淆。 
- 2025 年报告了超过 80 个 Chrome 漏洞。 

## §3 范围和限制
 **范围。** Chromium 浏览器、V8-JIT、Chrome-跨桌面和移动平台的产品。 

**限制。** Chrome 绝大多数是 C++。 Rust 的努力虽然公开且可见，但迄今为止已经取代了“小型解析器”和“浏览器内核原型”——而不是核心渲染、布局或 DOM。 V8 是 C++，并且在可预见的未来仍将如此； V8 沙箱正式“尚未成为安全边界”。 2025 年零日流显示，V8 JIT 编译器（Maglev、TurboFan、Sparkplug）仍然是高价值的攻击目标，JIT 生成的代码中的类型混淆错误是主要类别。 

## §4 2026 年 5 月状态
 **活跃、持续、公开跟踪。** Chrome Security 发布季度更新，明确列举 Rust 采用情况、消毒剂胜利、V8 沙箱进展和 CFI 工作。 2024-2025 年的模式是“在小型组件中持续不断地采用 Rust”，同时在批量代码库中进行“积极的 C++ 强化”（Spanification、V8 沙箱、Leaptiering、mseal）。 

V8 沙箱 VRP（漏洞奖励计划）于 2024 年至 2025 年推出，这是一个强烈的信号，表明即使沙箱尚未正式成为安全边界，V8 沙箱错误也将得到赔偿，这表明 Google 相信沙箱“几乎”可以作为边界交付。 

Google **Big Sleep AI 代理** 检测到的 CVE-2025-13224 是主要浏览器中第一个公开承认的 AI 发现零日漏洞，表明防御生态系统中出现了一个新向量。 

## §5 成本
 Chrome 的内存安全工作是业界最大的单一产品内存安全投资之一。 预计 2020 年至 2026 年需要数百个工程师年：仅 Spanification 工作就涉及 850 万行 C++。 V8沙箱+Leaptiering是多工程师年的事业。 Rust 组件的推出规模较小，但仍在进行中。 

性能：Rust JSON 解析器比 C++ 原始解析器“更快”，因为删除沙箱比 Rust 的安全开销成本更高。 这是一个有意义的数据点——内存安全语言的采用并不总是性能下降。 

## §6 Mochi 改编说明
 Chrome 是**最明显的大规模 Rust 采用 C++ 案例研究**，也是**关于 JIT 内存安全危害的最相关数据**。 两者对于 MEP-41 都很重要。

- **Rust-JSON 解析器性能胜利是最受引用的数据点。**“用 Rust 替换了 C++ JSON 解析器，删除了沙箱，因为内存安全，最终在 p50 上快了 25-40%，在 p99 上快了 42-99.5%。” 这是对“内存安全速度慢”反对意见的最有力的反驳。 MEP-41 在讨论 Mochi 的运行时开销时可以引用这一点。 
- **V8 零日流是对 vm3jit 的直接警告。** 2025 年将出现八个被积极利用的 Chrome 零日漏洞，主要是 **JIT 编译器中的 V8 类型混淆**。 Mochi 的 vm3jit 属于同一架构类别。 MEP-41 必须承诺：
 - 持续模糊 JIT。 
- 将 JIT 记录为 TCB 的一部分。 
- 考虑将“vm3jit 沙箱”（V8 沙箱等效项）作为未来的 MEP。 
- 允许禁用 JIT 以进行高保证部署。 
- ** Spanification（850 万行 C++`-Wunsafe-buffers-usage`) 是渐进式语言安全改进的正确模型。** Mochi 的类似物：最小化`unsafe`进入vm3运行时； 承诺定期审核； 记录表面积。 
- **Big Sleep AI 零日发现是一个值得关注的趋势。** AI 代理现在正在寻找零日。 Mochi 预计到 2026 年至 2027 年，人工智能驱动的 vm3 模糊测试将成为安全领域的正常组成部分。 
- **CISA KEV 联邦补丁截止日期（CVE-2025-14174 为 2026 年 1 月 2 日）强化了 CRA 式的义务。** 对于已知被利用的漏洞，美国联邦机构现在被视为受 CRA 监管的欧盟供应商。 使用 Mochi 的联邦客户将需要 Mochi 拥有类似的补丁管道。 

## §7 MEP-41 的开放问题
 1. MEP-41 是否应该引用 Rust-JSON 解析器性能结果作为内存安全运行时可以在实际工作负载中匹配或击败 C++ 的证据？ 
2. V8 类型混淆零日模式“完全”是 vm3jit 可能表现出的 bug 类。 MEP-41 是否应该明确列举 JIT 特定的内存安全危害（类型混淆、编译代码越界、去优化竞争）并致力于防御？ 
3. 一旦用户群支持，Mochi 是否应该承诺以 Chrome 安全风格发布季度内存安全更新？ 
4. MEP-41 是否应该为想要使用较小 TCB 执行字节码的用户提供“JIT 可以禁用”旋钮？ 
5. V8 沙箱是 JIT 最相关的纵深防御架构。 MEP-41 是否应该为未来的“vm3jit 沙箱”MEP 保留语言？
