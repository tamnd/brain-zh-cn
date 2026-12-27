---
title: "CHERI（下一代）"
description: "CHERI（下一代）"
tags: ["memory-safety", "hardware"]
weight: 10
date: 2026-05-18T17:00:00+07:00
---

> 硬件功能：具有边界、权限和带外标记的 128 位胖指针，由 ISA 强制执行。 

## §1 出处

 - 沃森、奇斯纳尔、克拉克、戴维斯、菲拉多、劳里、摩尔、诺伊曼、理查森、休厄尔、维塔什奇克、伍德拉夫。 “CHERI：硬件支持的大规模 C/C++ 内存保护。” *IEEE 安全与隐私*，卷。 22号 4，2024 年 7 月/8 月，第 50-61 页。 DOI 10.1109/MSEC.2024.3396701（S&P 杂志 IEEE CS 2024 最佳论文奖）。 https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/20240419-ieeesp-cheri-memory-safety.pdf
 - 沃森等人。 “硬件增强型 RISC 指令功能：CHERI 指令集架构，版本 9。” 技术报告 UCAM-CL-TR-987，剑桥大学计算机实验室，2023 年 9 月。https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/
 - RISC-V 国际草案“CHERI 扩展的 RISC-V 规范”（源自 CHERI v9 的 RV64Y 基线编码）。 https://riscv.github.io/riscv-cheri/
 - 伍德拉夫等人。 “CHERI Concentrate：实用的压缩功能。” *IEEE Transactions on Computers*，2019（ISAv7+ 中采用的压缩方案）。 https://www.cl.cam.ac.uk/research/security/ctsrd/pdfs/2019tc-cheri-concentrate.pdf
 - Codasip X730（第一个商用 CHERI-RISC-V 内核）产品页面。 https://codasip.com/solutions/riscv-processor-safety-security/cheri/x730-risc-v-application-processor/
 - 剑桥 CHERI 研究中心。 https://cheri.cst.cam.ac.uk/

 ## §2 机制

 CHERI 将 64 位本机指针替换为扩展通用寄存器中保存的 **128 位功能**（ISAv9 中的“合并”文件；以前的版本有分割文件）。 每项能力都包含：

 - **64 位地址/光标**（程序使用的值）
 - **压缩边界**（下限、上限）使用浮点型尾数+指数方案存储在 ~28 位中（CHERI Concentrate）； 在 ISAv9 尾数宽度 MW=14 上，具有两个派生位
 - **权限**（加载、存储、执行、加载上限、存储上限、存储本地上限、密封、解封、系统注册等），通常约为 18 位，分为硬件定义和软件定义字段
 - **对象类型/otype**（~16位）用于密封功能划分
 - **标志**位和CP控制位

 **单独的 1 位标签**与每个 128 位内存颗粒一起通过边带中的缓存和 DRAM。 任何对颗粒的非能力存储都会清除其标签。 该标签对于加载/存储指令是不可见的，并且无法在软件中伪造； 这就是真实能力与任意数据的区别。 

加载/存储接受功能操作数，硬件与 TLB 转换并行解压缩边界，以及外部的任何访问`[base, top)`或违反权限会引发 CHERI 异常。 分支和间接调用需要以下功能`Execute`权限（PCC 本身就是一种能力）。 界限是**单调**：`CSetBounds`指令只能缩小，不能增长。 根据 ISAv9（受莫雷洛影响的决定），尝试非单调修改*清除标记*而不是捕获，这简化了不知道值是否是功能的通用代码。 

密封（`CSeal`/`CUnseal`）冻结功能，因此只能通过受控入口点（`CCall`/哨兵）; 这是隔室的基材。 

## §3 威胁模型 + 保证

 - **空间安全**：确定性的每指针边界； 线性和非线性 OOB 写入在 ISA 边界处停止，包括启用 CHERI 的结构上的 DMA。 
- **指针完整性/出处**：未标记的数据无法取消引用。 破坏内存中功能的攻击者会清除标签； 下一个通过电容加载陷阱。 
- **划分**：密封帽+每线程DDC/PCC支持数百万个进程内隔间，其边界交叉比进程隔离更便宜。 
- **时间安全性（部分）**：CHERI本身并不能阻止UAF； 你仍然需要一个“撤销”机制（CHERIvoke、Cornucopia Reloaded、CHERIoT 的 load-barrier+sweep）。 部署撤销后，UAF 将确定性关闭。 
- **类型混淆**：ISA 未解决； 通过 CHERI-C++ 中密封帽和精炼类型的语言级使用来解决。 
- **控制流**：密封入口点+有界PCC杀死隔间内的任意ROP/JOP，但隔间内ROP仍然是可能的。 
- **侧通道**：CHERI 标签使用正常的缓存线，因此保留缓存和计时侧通道。 针对 MTE 的 TIKTAG 式攻击**不**直接适用，但其他 Spectre 变体则适用。 
- **不受保护**：信息泄漏（标签是完整性的，而不是机密性的）、未初始化的读取（参见 Mon CHÉRI /条件上限研究）、供应链错误、逻辑缺陷。 

## §4 生产状况（2026 年 5 月）

 - **Codasip X730**（A730-CHERI 的更名）是第一个商业 CHERI-RISC-V 应用内核，**自 2025 年 4 月起获得许可**，在“Codasip Prime”FPGA 探索平台上发货； 寄存器文件扩展到 129 位以承载功能。 
- **CHERI 联盟**（成立于 2024 年中）包括 Cambridge、Arm、Codasip、Google、Microsoft、lowRISC、SCI Semiconductor、NCSC、Dstl。 
- **Arm Morello** 原型（Neoverse N1 + CHERI）在 2022-2024 年出货了数百块板； DSbD 计划于 2025 年 10 月结束，耗资 2 亿英镑，提供 405 个工作岗位，TAP 参与者给予 80% 的积极评价，并且项目层面声称 DSbD 式硬件将缓解 ~**70% 的已知内存安全 CVE**。 
- **Microsoft CHERIoT** ISA v1.0 冻结于 2024 年； **SCI Semiconductor ICENI** (CHERIoT-Ibex) 采用 22nm 工艺流片，首款商用芯片将于 2025 年下半年推出，lowRISC 的 Sonata FPGA 板将在 2025-2026 年通过 Mouser 分销。 
- 供应商承诺：NCSC、Google 和 Microsoft 公开支持 CHERI 以用于高保证的嵌入式使用； 截至 2026 年 5 月，公共路线图上尚未有完整的 CHERI 服务器 CPU。 

## §5 软件模拟成本

 纯软件 CHERI 仿真（例如 QEMU 上的 CheriABI；或在每个指针旁边存储胖指针元数据的草图）通常需要支付：

 - **2x 指针占用空间**（指针密集型工作负载上的缓存压力约为 20-30%）
 - 软件中的 **per-deref 边界 + 权限检查**：仅边界检查 5-15%，如果添加撤销则更多
 - **标签跟踪**需要阴影图（每 16 B 地址空间 1 位，约 0.8% RAM，但每个存储都必须更新它，对于简单实现，速度减慢约 30-100%）或每个分配元数据。 

MorelloBSD 在 Morello 硬件上报告的数字在大多数 SPEC** 子程序上**<5%； 软件中的相同保护（Softbound+CETS、Low-Fat Pointers、EffectiveSan）历史上会达到 1.5x-3x 运行时间和 1.5x-2x 内存。 CHERivoke 撤销在硬件上增加了约 5%，在软件上增加了约 25-50%。 

## §6 Mochi 适配说明

 vm3 的 Cell 已经是一个“软件 CHERI lite”：

| CHERI 128 位上限 | vm3 单元 (8 B) |
 |----------------------------------------------------------------|--------------------------------------------------------------------|
 | 64 位光标 | 隐式：arena+idx 编码地址 |
 | 压缩边界| 隐式：每个slab固定大小的槽，bounds=槽大小|
 | 1 位带外标签 | 带内传输的 12 位**一代**
 | 权限（~18 位）| 4 位 **arena 标记**（在 const arena 等上只读）|
 | otype（~16 位）| 不存在 |
 | 单调界限 | 确实如此：vm3 细胞永远不会重新结合 |

 MEP-40 已经为我们提供了（根据手柄布局文档）：板内的空间安全是自动的，因为板索引乘以固定槽大小无法逃脱板； 出处/完整性是世代检查。 我们在单调性上比 CHERI 强（我们不能扩大），在权限方面比 CHERI 弱（arena 标签有 16 个可能的值，CHERI 有大约 18 位）。 

MEP-41 的 **最小间隙闭合器** 是一个 **从 32 位板索引中划分出来的权限字段**（例如，取板索引高端的 4-6 位作为`perm`一旦我们将slab限制在16-26位槽位上； 我们失去了一些范围，但获得了只读/无上限存储/无执行的区别）。 这是 CHERI 权限字的软件模拟，它由 MEP-15 效果组成（效果类型句柄可以在运行时降级为无写）。 

今天没有密封类似物。 隔间（MEP-15 效果域）当前依赖于类型系统，而不是句柄元数据。 如果我们想要进程内的最低权限隔间而无需语言级合作，则竞技场标签字节内的 1 位“密封”标志 + 4 位“otype”足以满足少量隔间的需求。 

## §7 MEP-41 设计的开放问题

 1. 我们是否想要永远固定形状的 Cell，或者用于分隔代码的“宽句柄”变体 (16 B)，类似于 CHERI 在 Morello 上运行 64 位和 128 位模式的方式？ 
2. 如果我们添加权限字段，我们是否让编译器在已知安全的调用站点（例如 CHERI 的`CAndPerm`），以及我们如何保持快速的生成检查？ 
3. arena 标签是否还应该带有用于撤销扫描的*颜色*（类似于 CHERIoT 的负载屏障），或者我们是否完全依赖碰撞生成来保证时间安全？ 
4. 密封：MEP-15 效果手柄是否需要 ISA 级密封，或者每个效果区域分配是否足够？ 
5. 如果存在 CHERI 硬件（Morello / X730 / ICENI），我们如何公开？ vm3后端能否将Cell直接降低到128位能力并免费继承硬件空间安全？
