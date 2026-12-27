---
title: "阿姆·莫雷洛"
description: "阿姆·莫雷洛"
tags: ["memory-safety", "hardware"]
weight: 20
date: 2026-05-18T17:00:00+07:00
---

> 第一个工业规模的 CHERI 芯片：具有 128 位功能的 Neoverse N1，是英国 DSbD 的收尾产品。 

## §1 出处

 - Arm Morello 计划概述。 https://www.arm.com/architecture/cpu/morello
 - UKRI，“DSbD 最终影响评估报告”，2025 年 10 月发布。 https://www.ukri.org/wp-content/uploads/2025/10/IUK-131025-2025-07-04_DSbD-Final-Impact-Evaluation-Report.pdf
 - Watson 等人，“CHERI：大规模硬件支持的 C/C++ 内存保护”，IEEE S&P 杂志，2024 年 7 月/8 月。https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/20240419-ieeesp-cheri-memory-safety.pdf
 - Grisenthwaite 等人，“Arm Morello 评估平台：在高性能系统中验证基于 CHERI 的安全性。” *IEEE Micro*，2023 年。https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/202305ieeemicro-morello-platform.pdf
 - Morello 平台开源软件门户。 https://www.morello-project.org/
 - arXiv:2504.17904（2025 年 4 月）：“在国防领域采用 Arm Morello CHERI 平台：北约工业演示器的经验教训。” https://arxiv.org/pdf/2504.17904
 - Sewell 等人，“Morello 功能增强原型 Arm 架构的安全性验证。” ESOP 2022。 https://www.cl.cam.ac.uk/~pes20/morello-proofs-esop2022.pdf

 ## §2 机制

 Morello 通过添加 CHERI 功能模型作为新的架构状态来适应 **Armv8.2-A Neoverse N1** SoC。 N1 内核扩展为：

 - 能力寄存器`C0-C30`,`CSP`,`PCC`,`DDC`（用于重新定位传统非上限加载/存储的“默认数据功能”）— 129 位宽，包括标签。 
- 新说明：`LDR`/`STR`采用能力基础的变体，`SCBNDS`缩小界限，`SEAL`/`UNSEAL`,`BLR`通过密封哨兵等
 - 内存子系统中的标签存储控制器为每个 128 位 DRAM 颗粒保留一个标签位，存储在保留的物理区域中。 

功能布局是规范的 CHERI Concentrate 128 位格式：~18 位权限、~16 位 otype、~20 位压缩范围（尾数+指数）、64 位游标以及边带标签。 Morello 推动了两种 ISAv9 设计选择：(i) 非单调修改清除标签而不是捕获，(ii) DDC/PCC 默认情况下不重新定位旧内存访问。 

该 SoC 是双集群、4 核 Cortex-A 级，具有 Morello 扩展，封装在具有 16 GB DDR4 和完整外设的开发板上。 

## §3 威胁模型 + 保证

 与 §1 文件中的 CHERI ISA 相同：

 - 每个指针的空间安全，包括正确配置时通过 SMMU 跨越 DMA 的指针。 
- 通过边带标签实现指针完整性； 没有软件可读的编码。 
- 通过密封哨兵进行隔离。 
- 时间安全性仅适用于撤销运行时（Cornucopia / Cornucopia Reloaded），不适用于裸露的 Morello。 
- Spectre v1/v2/v4 缓解措施继承自 Neoverse N1； CHERI 没有新的旁路保护。 
- 2025 年 4 月的 NATO ICMCIS 文件确定了配置错误时特定于 Morello 部署的 **五种新故障模式**：状态泄漏、内存泄漏、UAF、不安全默认值和工具链不稳定。 

Morello **不能**防止：机密性泄漏（标签仅完整性）、未初始化的读取、语言级别的类型混淆或内部逻辑错误。 

## §4 生产状况（2026 年 5 月）

 Morello 始终是一个**研究原型**，而不是一个产品。 截至 2026 年 5 月：

 - Morello 板（投产日期为 2021 年，自 2022 年初开始分发）已向学术和工业合作伙伴（谷歌、微软、剑桥、爱丁堡、多家英国中小企业）运送了数百个单位。 
- 英国 DSbD 计划（Innovate UK、EPSRC、Arm，2019-2024 年公共+私人总计约 2 亿英镑）**于 2025 年 10 月结束**并发布了最终影响评估报告。 头条数据：创造 405 个新就业岗位（目标为 100 个）、预计 GVA 为 2,960 万英镑、80% 的 TAP 调查受访者会考虑在未来产品中使用 Morello 板，以及计划层面的声明“DSbD 技术可以缓解 70% 的已知内存安全漏洞”。 
- **Arm 没有后续商用 Morello 芯片**。 Arm 本身的能力 ISA 火炬已有效地传递给 (a) 嵌入式 CHERIoT 和 (b) 上游 RISC-V CHERI 标准化工作。 Arm 公开仍然是 CHERI 联盟成员，但截至 2026 年 5 月，尚未宣布搭载 Morello 风格功能的路线图芯片产品。 
- “Morello Industrial Demonstrator”项目（由 DSbD 资助的 TAP 队列）于 2023 年至 2024 年运行，并生成了大约十几个真实代码库的端口（PostgreSQL、Nginx、FreeBSD 用户空间的一部分、汽车 AUTOSAR 堆栈）。 报告的移植工作对于干净的现代 C 来说是 LoC 更改的个位数百分比，而对于具有大量指针 int 别名或 DMA 的代码来说则不断增加。 
- IEEE CS 将 2024 年最佳论文授予 CHERI / Morello 团队的 S&P 杂志论文（2025 年 8 月宣布）。 

## §5 软件模拟成本

 近似 Morello 在软件方面的保证（例如，CheriABI 到 QEMU TCG 的端口，或 SoftBound+CETS 式仪器）的成本大致为：

 - 在具有完整边界+临时检查 (CETS+SoftBound) 的指针密集型 SPEC 工作负载上 **2-3 倍减速**。 
- **~25% 内存开销**用于影子指针元数据（相比之下，使用边带标签位的 Morello 上的 <1%）。 
- 对于 QEMU 检测的功能语义，**~50-100% 减速**（这主要是解释器开销，而不是安全性本身）。 

Morello 论文报告称，仅出于空间安全性，硬件上的性能开销**典型为 0-5%**，而通过 Cornucopia 实现时间安全性则攀升至 **10-30%**。 对于任何试图近似相同保证的软件运行时来说，这个差距是典型的“硬件为你购买的东西”的数字。 

## §6 Mochi 适配说明

Morello 与 vm3 的主要相关性是作为**可能的上限**，而不是作为目标。 三个要点：

 1. Morello 的带边带标签的 128 位胖指针比 8 字节 vm3 Cell 更具表现力，但 vm3 以表现力换取**固定形状 arena/slab 索引**：边界是*隐式*（槽大小），出处是生成。 我们本质上是带有省略字段的 Morello，针对单进程管理的运行时进行了优化。 
2. Morello 的“清除非单调修改上的标记”行为直接映射到 vm3 的“槽重用时的过时生成”——我们只是碰撞而不是清除。 用户可见的效果（下一个取消引用陷阱）是相同的。 
3. vm3 低于 Morello 的地方：**每指针权限**（我们的 Cell 中没有 PE/PW/PR/Pseal）和**分区**（密封哨兵）。 如果 MEP-41 想要其中任何一个，它应该考虑从 arena-tag 半字节或板索引的未使用的高位中雕刻出许可位，而不是扩大 Cell。 

我们的目标不应该是在软件中匹配莫雷洛的车厢故事； 这就是 MEP-15 效果器的工作。 我们应该准确匹配它的空间和出处故事（我们已经这样做了），并将缺失的“句柄上的权限”记录为类型系统证明的故意遗漏。 

参考 MEP-40（手柄布局：4 位竞技场标签、12 位生成、32 位板索引）和 MEP-15（作为隔间替代的效果）。 

## §7 MEP-41 设计的开放问题

 1. 应该`mochi build`曾经以 Morello/X730 后端为目标，将 Cell 映射到真正的 128 位功能并省略软件生成检查吗？ 一致性故事是什么？ 
2. Morello 计划的“70% 的 CVE”标题数字是跨多个 TAP 队列的计划级别声明，而不是每个漏洞的测量； 我们能否设定一个更具体的 vm3 接受目标（例如，“在 CPython 的 Mochi 标准库端口中捕获 100% 的 OSV-DB 释放后使用 PoC”`_ctypes`”）？
 3. Morello 关于 DMA 和 SMMU 集成的课程：我们是否需要 vm3 中的“不受信任的内存”arena 类，例如：`mmap`与本地同行共享文件或共享内存？ 
4. Morello 移植阻止程序（状态泄漏、不安全的默认值、工具链不稳定）是否应该通知 MEP-41 的默认值？ 特别是，对于任何会清除或跳过生成检查的操作，vm3 是否应该默认“拒绝”？ 
5. 鉴于 Arm 尚未承诺推出 Morello 后续产品，我们是否将 Morello 视为历史，并将 MEP-41 转向 CHERI-RISC-V（X730/Sonata）？
