---
title: "托管 JIT 中的幽灵缓解措施"
description: "推测执行攻击并没有消失。 截至 2026 年 5 月，每个交付 JIT 要么实施索引屏蔽 + 边界检查强化，要么依赖进程级站点隔离，或两者兼而有之。 共识：仅靠软件缓解措施是必要的，但还不够； 硬件（eIBRS、BHI 控件、CET-IBT）在拥有它的 CPU 上承担负载。"
tags: ["memory-safety", "runtime"]
weight: 140
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Spectre v1（边界检查绕过）**和**Spectre v2（分支目标注入）**于 2018 年 1 月披露，Kocher 等人。 
- WebKit 的回应：https://webkit.org/blog/8048/what-spectre-and-meltdown-mean-for-webkit/ (2018)，在架构上仍然准确。 
- Chrome 的响应：站点隔离（进程外 iframe）； V8 中的 Spectre 感知代码生成器。 
- 英特尔指南：https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/runtime-speculative-side-channel-mitigations.html， https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/branch-history-injection.html。 
- Linux 内核缓解措施：https://docs.kernel.org/admin-guide/hw-vuln/spectre.html。 
- 最近的攻击：PB-Inception (2025)、BHI 变体 (2024-2025)、CVE-2024-28956、CVE-2025-24495。 

## §2 机制

 Spectre 攻击会诱导 CPU 推测性地执行在架构上无法运行的指令，然后通过侧通道读取生成的缓存状态。 

### 每个变体的防御

 | 变体 | 缓解措施 |
 |---|---|
 | v1（边界检查绕过）| JIT 中的 **索引屏蔽**，`LFENCE`插入,`array_index_nospec`式障碍|
 | v2（分支目标注入）| **Retpoline**（编译器级）、**IBRS**/**eIBRS**（微码）、**IBPB** 上下文切换、**STIBP** 用于 SMT 兄弟 |
 | v4（推测存储绕过）|`SSBD`海上丝绸之路 |
 | BHI（分支历史注入，2022）| BHB 域名进入清算，`BHI_DIS_S`MSR； 未来的CPU在硬件中处理|
 | MDS/L1TF | 硬件固定在较新的 CPU 中； 通过flush-on-VMEntry进行软件回退|

 ### JIT 特定策略

 WebKit 的索引屏蔽是教科书：每个 JIT 编译的数组访问都会```asm
ldr x_len, [array, #length_off]
mask = round_up_to_pow2(x_len) - 1
masked = idx AND mask
ldr value, [array_base + masked * stride]
```现代 CPU 不会推测 AND 掩码，因此即使边界分支预测错误，掩码索引也只能指向数组的二舍五入幂子集内，而不是任意内存。 WebKit 报告 JetStream 的速度降低了 ≤ 2.5%。 

V8 在某些热路径上使用类似的基于掩码的强化，并更加依赖站点隔离（每个 Web 源位于其自己的操作系统进程中），以便成功的进程内泄漏只能读取同源数据。 

### 硬件辅助控制

 - **eIBRS**（增强型 IBRS）：CPU 进入一种模式，其中间接分支预测不会受到特权较低的代码的影响。 在现代 Intel 芯片上默认启用； 在内核级别废弃了 retpoline。 
- **IBPB**：间接分支预测器屏障； 在上下文切换时刷新预测状态。 
- **STIBP**：单线程间接分支预测器； 防止 SMT 兄弟姐妹异花授粉。 
- **AMD jmp2ret / safeRET / IBRS**：AMD 的并行集，用于缓解 BTC-IND 和 BTC-RET。 

### 最近的攻击（2024-2025）

 - **PB-Inception**（Wikner 等人，苏黎世联邦理工学院，2025 年）：通过在屏障执行之前*之前*错误训练返回预测器，绕过 AMD Zen 1+/2 上的 IBPB。 
- **CVE-2024-28956、CVE-2025-24495**：英特尔特定。 通过自我训练重新启用用户-用户、访客-访客、甚至访客-主机 Spectre-v2。 英特尔和 ARM 发布了公告。 
- The Register（2025 年 5 月）：“英特尔数据泄露的 Spectre 防御系统再次被吓跑。”

 军备竞赛仍在继续。 微码更新和`IBPB-on-entry`2025 年补丁仍在落地。 

## §3 内存安全属性

 幽灵缓解措施本身并不是内存安全。 他们防止**通过投机执行而泄露信息**。 泄漏的字节通常是不可损坏的（它是只读侧通道），但在 JIT 上下文中，泄漏 JIT 缓存布局或内部指针的后果可能会链接到完整的沙箱旁路。 

托管 JIT 必须提供的共识属性：
 - **没有从 JIT 发出的代码中进行推测性 OOB 读取**（索引屏蔽或推测障碍）。 
- **跨安全域没有推测性分支目标注入**（依赖硬件 eIBRS 或编译器 retpolines）。 
- **没有引擎秘密的计时预言**（例如随机种子、地址空间布局）。 

与进程级隔离（Chromium 中的站点隔离、Safari 中的每个选项卡 WebContent 进程）相结合，这足以将 Spectre 归入“非常昂贵、非常专业的攻击者领域”类别，但并非零风险。 

## §4 生产状况（2026 年 5 月）

 - 每个发布的 JIT（V8、JSC、SpiderMonkey、Hermes、.NET、JVM）至少在 JIT 代码上实现 Spectre v1 强化。 
- Linux 内核通过以下方式报告缓解状态`/sys/devices/system/cpu/vulnerabilities/`。 
- 自 Tiger Lake 起，eIBRS 成为英特尔标准； AMD 有并行机制（jmp2ret、safeRET）。 
- 站点隔离在 Chrome 中已默认启用多年； Safari 使用每个选项卡的 WebContent 进程。 
- WebAssembly 引擎应用相同的 JIT 强化； Wasm 并没有逃脱 Spectre 的掌控。 
- 最近（2024-2025）的攻击重新提出了“软件强化是否足够？”的问题。 答案：不，但与硬件控制相结合时，它大大提高了标准。 

## §5 成本

 - **索引掩蔽：** JetStream 上 ≤ 2.5%（WebKit 测量）。 
- **Retpoline：** 间接调用密集型内核和用户空间代码速度减慢约 5-15%； 在带有 eIBRS 的 CPU 上已过时。 
- **eIBRS：** ~1-3% 吞吐量。 
- **上下文切换上的 IPBB：** 系统调用繁重的工作负载上为 5-15%； 可以按进程禁用。 
- **站点隔离：** 每个渲染器进程约 10-13% 内存开销； 吞吐量成本可以忽略不计。 

## §6 Mochi 适配说明

 vm3jit（MEP-40 第 5 阶段）发出机器代码，因此它继承了 JIT-Spectre 义务。 *然而*，Mochi 的威胁面比浏览器的威胁面窄得多：

 - Mochi 代码*不是*用户从互联网提供的 JS。 它是开发人员编写的提前编译的 Mochi 源代码。 “攻击者提交对抗性 JS”模型并不直接适用。 
- 风险是“攻击者控制的*数据*会触发 JIT 代码中的 Spectre 小工具，从而泄露服务器进程的秘密。” 仍然是真实的，特别是对于 Mochi 作为网络处理程序而言。 

最小的管道：

 1. **vm3jit 访问器中的索引屏蔽 (MEP-40 §6.5)。** 每个 JIT 发出的`ListGet`,`StringByte`,`MapGet`必须在推测加载之前根据数组长度屏蔽索引。 该模式与 WebKit 的相同：```
   mask = nextPow2(len) - 1
   safe_idx = idx & mask
   value = base[safe_idx]
   ```每次访问大约需要 3 条额外指令，每次 JSC 测量的成本≤ 2-3%。 轻松升降。 
2. **否`eval`-style 攻击者控制的字节码。** 这是 Mochi 设计属性：字节码是从`.mochi`来源 AOT。 我们不应该添加一个`compile-string-at-runtime`API 无需单独的威胁模型审查。 
3. **eIBRS/CET 依赖。** 依靠主机操作系统 + CPU 缓解 v2 级攻击。 记录支持的平台基准：“vm3jit 假定 x86_64 上配备 eIBRS 的 CPU 和 AArch64 上配备 BTI 的 CPU。”
 4. **站点隔离类似。** 如果 Mochi 发展多租户部署（单个进程为多个用户运行代码），我们需要每租户竞技场隔离*和*操作系统级进程隔离。 这是一个 vm3jit 级别的问题，只是 JIT 缓存不得跨租户泄漏。 

没有设计冲突。 成本是真实存在的（JIT 访问器中的几个百分点），但对于生产来说是不可避免的。 

## §7 MEP-41 的开放问题

 - vm3jit 中的索引屏蔽应该是无条件的，还是基于强化标志？ 我的建议：无条件。 2-3% 的成本是 2026 年成为 JIT 的成本。 
- Mochi 是否需要记录多租户故事？ 如果是的话，幽灵就是几个问题之一； 如果不是，则站点隔离式缓解措施超出了范围。 
- BHI / BHB 清除：vm3jit 是否需要在“域转换”时发出软件 BHB 清除？ 在 Mochi 中，唯一的域转换是“Mochi 代码调用 Go 函数”。 可能我们从系统调用的内核中得到这个，但值得检查。 
- 对于明确选择退出的用户（例如，可信输入批处理作业），是否应该在运行时禁用 Spectre 强化？ 可能不会——标志本身就是一个攻击面。 

## 来源

 - [Spectre 和 Meltdown 对 WebKit 意味着什么（WebKit 博客）](https://webkit.org/blog/8048/what-spectre-and-meltdown-mean-for-webkit/)
 - [英特尔 — 托管运行时推测执行侧通道缓解措施](https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/runtime-speculative-side-channel-mitigations.html)
 - [Linux 内核 — Spectre 侧通道](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)
 - [英特尔 — 分支历史记录注入 (BHI)](https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/branch-history-injection.html)
 - [Oracle — 了解 x86 上的 Spectre v2 缓解措施](https://blogs.oracle.com/linux/understanding-spectre-v2-mitigations-on-x86)
 - [PB-Inception（Wikner 等人，2025）](https://comsec.ethz.ch/wp-content/files/ibpb_sp25.pdf)
 - [零号项目 — JSC 漏洞](https://googleprojectzero.blogspot.com/2019/08/jsc-exploits.html)
