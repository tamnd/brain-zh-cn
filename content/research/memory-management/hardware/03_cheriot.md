---
title: "创尔物联"
description: "创尔物联"
tags: ["memory-safety", "hardware"]
weight: 30
date: 2026-05-18T17:00:00+07:00
---

> 微软的微型 CHERI：32 位功能配置文件 + RTOS，可为微控制器提供完整的空间、时间和隔间安全性，现已采用商业芯片。 

## §1 出处

 - Amar、Chen、Chisnall、Domke、Filardo、Liu、Norton-Wright、Tao、Watson、Xia。 “CHERIoT：嵌入式设备的完整内存安全。” *微观 2023*。 https://dl.acm.org/doi/pdf/10.1145/3613424.3614266 — 以及匹配的 uArch 论文，IEEE Micro 2023。 https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/202310ieeemicro-cheriot-uarch.pdf
 - “CHERIoT架构规范v1.0。” https://cheriot.org/cheriot-sail/cheriot-architecture.pdf
 - 奇斯纳尔等人。 “CHERIoT RTOS：一种用于低成本嵌入式设备上的细粒度内存安全分区的操作系统。” *SOSP 2025*。 https://dl.acm.org/doi/pdf/10.1145/3731569.3764844
 - CHERIoT ISA 路线图，2024 年 10 月。https://cheriot.org/isa/roadmap/2024/10/31/isa-roadmap.html
 - lowRISC + SCI Semiconductor“ICENI”/“Sunburst Chip”流片新闻稿，2024 年 11 月。https://www.globenewswire.com/news-release/2024/11/11/2978489/0/en/lowRISC-and-SCI-Semiconductor-Partner-to-Create-First-CHERIoT-Commercial-Tapeout.html
 - Sunburst 芯片存储库发布，2025 年 4 月。https://www.globenewswire.com/news-release/2025/04/02/3054051/0/en/lowRISC-and-SCI-Semiconductor-Release-Sunburst-Chip-Repository-for-Secure-Microcontroller-Development.html
 - Sonata FPGA 平台概述。 https://www.electronicdesign.com/technologies/embedded/article/55284831/lowrisc-sonata-an-open-source-cheriot-ibex-evaluation-platform
 - 微软研究院，CHERIoT 出版门户。 https://www.microsoft.com/en-us/research/publication/cheriot-rethinking-security-for-low-cost-embedded-systems/

 ## §2 机制

 CHERIoT 是 **32 位 CHERI 配置文件**（RV32E 基础），专为以数百 KB SRAM 测量的微控制器而设计。 与 64 位 CHERI 相比：

 - **能力宽度 64 位 + 1 个标签**（CHERI-RISC-V/Morello 为 128+1）。 界限被更加积极地压缩，并且能力大小与单个负载相匹配。 
- 新颖的**负载屏障**加上背景**撤销清扫器**提供*确定性*时间安全性：通过功能的每个负载都会检查每页“纪元”颜色； 释放的对象的颜色被撤销，并且清理器随后清除所有撤销内存的能力。 
- 更丰富的**哨兵**：密封进入功能还可以编码进入时禁用中断/捕获优先状态，这对于实时隔间开关至关重要。 
- **架构上强制的隔间切换器**（一个微小的可信垫片）加上部分可信的内存分配器和调度程序。 

硅面积成本：添加负载屏障和优化的背景撤销器后，开源 Ibex 核心 (CHERIoT-Ibex) 会额外增加约 3%（仅负载滤波器为 4.5%，使用撤销器高达约 10%，所有这些都是根据 16 元件 PMP 基线测量的）。 

## §3 威胁模型 + 保证

 CHERIoT 承诺**确定性**（非概率性）：

 - **空间安全**：C 语言级别的每个指针上的每个对象边界。 
- **暂时安全**：释放后不会达到负载； 负载屏障捕获陈旧的颜色，撤销器清理。 
- **划分**：无限的相互不信任的划分，每个<100字节，共享内存通过简单的指针参数传递。 
- **实时**：确定性最坏情况中断延迟； 哨兵中断状态控制意味着隔室不能在任意能力边界处被中断。 

不受保护：

 - 隔间内的逻辑错误。 
- 侧通道 - CHERIoT 没有针对 Spectre 式瞬态泄漏的架构对策，尽管其小核微架构比典型的 OoO 超标量具有更少的推测小工具。 
- 隔间间的信息流超出了类型系统的强制要求。 
- 可信切换器/分配器/调度器的供应链（这些是 TCB、开源 RTOS 中的 ~13K LoC C++/C）。 

## §4 生产状况（2026 年 5 月）

- **CHERIoT ISA v1.0** 2024 年冻结； 作为**推荐的微控制器配置文件**被上游纳入 RISC-V CHERI 标准化轨道。 
- **CHERIoT-Ibex** 开源核心 (lowRISC) 将于 2025 年达到生产级。 
- **lowRISC Sonata** FPGA 评估板（Xilinx Artix-7 上的 CHERIoT-Ibex）自 2024 年起在 Mouser 上销售，是 DSbD TAP 队列 6 参考平台。 
- **SCI Semiconductor ICENI** 是首款商用 CHERIoT 芯片：22 nm 工艺，首款硅片将于 2025 年第三季度投产，将于 2025 年下半年提供样品，针对工业 OT/IoT（PLC、传感器网关、汽车 ECU）。 SCI 与 Microsoft 共同拥有开源 CHERIoT 存储库，谷歌、Cambridge 和 lowRISC 也做出了贡献。 
- **Sunburst项目**（UKRI / DSbD资助，lowRISC + SCI + Oxford Innovation）：第2阶段（2025年4月）在GitHub上发布了开源Sunburst芯片顶层设计（`lowRISC/sunburst-chip`），基于 OpenTitan Earl Grey IP 和 CHERIoT-Ibex 内核构建。 
- Microsoft 展示了 CHERIoT 在其自己的隔间中运行 **Microvium JavaScript** 解释器，以及 20 MHz 的 TLS 网络堆栈，FPGA 上的 CPU 负载为 17.5%。 
- 尚未发布 CVE 消除测量，但架构参数（对象粒度上限 + 确定性 UAF + 隔间）完全封闭了主导嵌入式固件 CVE 报告的类。 

## §5 软件模拟成本

 Cortex-M 级 MCU 上的纯软件 CHERIoT 等效物将是残酷的：32 位 MCU 既没有 RAM，也没有周期来运行软件边界检查器、Boehm 式清扫器以及线速隔室编组。 相关文献中的实际数字：

 - x86 服务器类别上的 SoftBound+CETS：~2 倍时间，~50% 内存。 
- 64 KB RAM MCU 上的 MarkUs 式隔离：通常是站不住脚的（单独的隔离会消耗堆）。 
- CHERIoT 中的 Microvium 与无 Microvium 的比较：完全划分时速度减慢约 10-20%，并保留确定性实时。 

这种差距（硬件与 MCU 规模的软件中不可运行的差距约为 10-20%）正是为什么 CHERIoT 对于 **运行时** 比完整的 CHERI 更重要 - 在小型设备上运行的托管运行时无法承担纯软件路径，因此硬件承担了繁重的工作，而运行时的工作是表达隔间边界和分配器语义。 

## §6 Mochi 适配说明

 CHERIoT 是与 vm3 最直接相关的硬件方案，因为：

 1. 与 vm3 一样，CHERIoT 是围绕 **参与安全故事的托管分配器**（部分受信任的堆管理器）设计的。 我们的板代方案​​与事物的形状完全相同。 
2. CHERIoT 的 **负载屏障 + 背景扫描** 是 MEP-40 的“时隙重用时的碰撞生成”的确定性时间安全模拟 - 但 CHERIoT 实际上“撤销”内存中的过时功能，而我们将它们保留在原位并依赖于 deref 时的生成检查。 权衡：我们节省了清扫器，但每次访问都要支付一个分支费用。 CHERIoT在负载滤波器上使用硅片以实现免检查； 我们没有硅，所以我们有树枝。 
3. CHERIoT 的**隔间切换器**（一个可信的约数百字节例程）几乎完全映射到 vm3 中假设的 MEP-15 效果域切换器。 
4. 至关重要的是，CHERIoT 在一个隔间内**运行一个 JavaScript 虚拟机，并拥有自己的堆，并且 CHERIoT 的保护覆盖了整个虚拟机。 教训：**vm3 永远不应该假设它是最外层的安全边界** - 如果在 CHERIoT 下运行，我们的单元位于*隔间的*堆中，并且我们的生成碰撞与 CHERIoT 撤销共存。 

vm3 与 CHERIoT 的不足之处在于：我们没有相当于 **密封哨兵中断控制** 的东西； 我们依靠 goroutine 协同调度。 如果我们将硬实时嵌入式使用作为 mochi 配置文件的目标，那么这就是一个差距。 最小的添加是在 Cell 的 arena-tag 半字节中保留的“密封句柄”位，该位将句柄标记为仅可通过效果域条目调用。 

参考文献：MEP-40（手柄 = 4+12+32）、MEP-15（效果）、MEP-16（空安全）。 

## §7 MEP-41 设计的开放问题

1. 我们想要一个完整的隔间故事，还是“效果作为类型”就足够了？ CHERIoT 表明“部署的”隔间需要运行时底层，而不仅仅是类型系统检查。 
2. 我们是否应该采用 CHERIoT 的**显式撤销扫描**作为竞技场的选项，因为竞技场回收插槽的速度对于 12 位一代来说太快而无法提供舒适的余量？ 
3. ICENI / Sunburst 商业路线图是真实的。 如果出现 Mochi-on-ICENI 目标，我们从 vm3 中削减的最小值是多少以适应 256 KB SRAM？ 
4. CHERIoT 针对 Sail 正式模型发布了 ISA。 出于同样的原因，vm3 处理语义是否应该获得 Sail 或 K 框架规范？ 
5. CHERIoT的“通过指针传递共享内存”是通过标记能力来实现的。 我们可以在 vm3 中做同样的事情，通过分发一个竞技场句柄，其生成仅对接收者来说是“新鲜”的，还是我们需要显式复制？
