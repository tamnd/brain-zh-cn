---
title: "Intel LAM（线性地址屏蔽）和 x86 顶字节标签故事"
description: "Intel LAM（线性地址屏蔽）和 x86 顶字节标签故事"
tags: ["memory-safety", "hardware"]
weight: 100
date: 2026-05-18T17:00:00+07:00
---

> 让用户空间将元数据存储在 64 位指针未使用的高位中。 英特尔称之为 LAM； AMD 称之为 UAI； Arm 从 v8.0 开始就出现了 TBI。 SLAM (2024) 几乎扼杀了 Linux 对 LAM 的支持。 

## §1 出处

 - 英特尔 SDM，第 3 卷第 7 章，“线性地址屏蔽 (LAM)”。 https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
 - LWN，“支持英特尔的线性地址屏蔽。” 2022 年 8 月。https://lwn.net/Articles/902094/
 - LWN，“线性地址屏蔽启用。” 2022 年 10 月。https://lwn.net/Articles/911572/
 - LWN，“线性地址屏蔽 (LAM) KVM 启用”。 2023 年 5 月。https://lwn.net/Articles/931504/
 - Phoronix，“出于安全考虑，Linux 6.12-rc5 禁用英特尔的线性地址屏蔽“LAM”。” 2024 年 10 月。https://www.phoronix.com/news/Linux-Disabling-Intel-LAM
 - 巴塔查亚等人 (VUSec)，“泄漏地址屏蔽：利用未屏蔽的幽灵小工具”(SLAM)。 *IEEE S&P 2024*。 https://download.vusec.net/papers/slam_sp24.pdf
 - VUSec SLAM 项目页面。 https://www.vusec.net/projects/slam/
 - LWN，“SLAM：一种新的 Spectre 技术。” 2023 年 12 月。https://lwn.net/Articles/953880/
 - x86-64-psABI，“添加 Intel LAM 支持”邮件列表线程。 https://groups.google.com/g/x86-64-abi/c/f8-nrJ8Clbc

 ## §2 机制

 x86-64 架构上要求线性地址**规范** — 所实现的 VA 之上的位必须进行符号扩展（47 → 位 48-63 全部等于 4 级分页中的位 47；56 → 位 57-63 在 5 级分页中）。 使用时出现非规范指针错误。 

LAM 放宽了这一点：它让操作系统对每个进程进行配置（通过`arch_prctl(ARCH_ENABLE_TAGGED_ADDR)`），一些高位在翻译之前被**屏蔽掉**。 CPU 有效地执行`addr = addr & ~LAM_MASK`在页面行走之前。 

两种模式：

 - **LAM_U57**：为 VA 保留位 0-56，屏蔽位 62-57（6 位元数据可用）。 兼容5级分页。 
- **LAM_U48**：为 VA 保留位 0-47，屏蔽位 62-48（15 位元数据）。 与 5 级分页冲突。 

位 63 被排除在外，因为翻转它会切换用户/内核两半，并会产生权限问题（AMD 的 UAI 存在相关漏洞，CVE-2020-12965）。 

同等功能：
 - **AMD UAI（上地址忽略）**：相同的想法，略有不同的位布局。 在 Zen 4 / Zen 5 上发货。 
- **Arm TBI（顶部字节忽略）**：忽略位 63:56； 该系列的原始版本，自 v8.0 起支持所有 AArch64。 Linux 从 5.4 开始支持它。 MTE 通过重新利用 8 个被忽略位中的 4 个来*搭载*TBI。 

使用案例：JIT（V8、JSC）中的指针标记、用户空间清理程序（HWASan）、MTE 软件模拟、将租户 ID 隐藏在指针中的 FFI 编组。 

## §3 威胁模型 + 保证

 LAM 本身**不是安全机制**。 它为需要空闲位的软件安全机制（HWASan、MTE 仿真、V8 沙箱、功能方案）提供了“基础”。 

直接保证：无。 LAM 不会捕获标签不匹配的情况——它会默默地丢弃标签。 软件必须自行比较标签。 

威胁和限制：

 - **SLAM (S&P 2024)** 是头条新闻。 通过放松规范性检查，LAM **启用了以前不可能的 Spectre 小工具**：使用秘密作为地址的指针追踪代码路径（所谓的“未屏蔽”小工具）现在可以推测性地执行超越规范性错误的情况。 与正确的披露原语相结合，攻击者可以通过未屏蔽的 Spectre v2 小工具高速泄漏任意内核 ASCII 数据。 影响没有线性地址空间分离 (LASS) 的系统上的 Intel LAM、AMD UAI 和 Arm TBI。 
- 修复是**LASS**（英特尔线性地址空间分离）：强制用户执行仅触及位 63 = 0 的地址，并且内核执行位 63 = 1，*甚至是推测性的*。 LASS 已在 Arrow Lake / Lunar Lake（2024 年以上）的硬件中使用，但截至 2026 年 5 月内核支持尚未完成。 
- **Linux 6.12（2024 年 10 月）由于 SLAM，默认禁用了 LAM**。 具体来说：`ADDRESS_MASKING`被编译禁用，除非`SPECULATION_MITIGATIONS`也被禁用或`COMPILE_TEST`已设置。 实际影响：**尽管 Tiger Lake / Sapphire Rapids / Arrow Lake / Lunar Lake 上有硬件支持，但到 2026 年 5 月，LAM 仍无法在库存发行版内核上使用**。 
- AMD 表示“使用现有的 Spectre v2 缓解措施”而不是禁用 UAI； 人们普遍认为这是不够的。 
- Arm 发布了有关未来内核的 TBI 指南； 现有的 TBI 部署（例如，MTE 指针标签）不会直接受到影响，因为 MTE 检查发生在推测达到取消引用之前。 

因此，截至 2026 年 5 月，x86 端指针标记在上游 Linux 中基本上被禁用，直到 LASS 内核支持到来并稳定为止。 

## §4 生产状况（2026 年 5 月）

 - **硬件**：Intel Sapphire Rapids、Emerald Rapids、Granite Rapids、Sierra Forest、Tiger Lake、Alder Lake、Raptor Lake、Meteor Lake、Arrow Lake、Lunar Lake、Panther Lake — 均具有 LAM。 AMD Zen 4 / Zen 5 有 UAI。 Arm v8+普遍具有TBI； Arm v8.5+ 在 TBI 之上提供了 MTE。 
- **Linux 6.4**（2023 年 6 月）在 Linus 公开拒绝原始 6.2 补丁后合并了 LAM 上游。 
- **Linux 6.8**（2024 年 3 月）为来宾添加了 KVM LAM 虚拟化。 
- **Linux 6.12-rc5**（2024 年 10 月）**在编译时禁用 LAM**待处理的 LASS。 当前的 Linux 主线（2026 年 5 月 ≈ 6.18）仍然在 LASS 支持背后支持 LAM，这本身就是内核端正在进行的工作。 
- **glibc / libcs​​*：尚未致力于 LAM 感知 ABI 更改； 现有的 x86-64 psABI 线程已打开但未收敛。 
- **用户空间消费者**：HWASan x86 后端（编译器-rt）在内核允许的情况下支持 LAM； 地址消毒剂`--use-lam`模式存在，但处于实验阶段。 V8、JSC、.NET — 截至 2026 年 5 月，不再使用生产 LAM。 
- **Arm TBI**：在 MTE (Pixel 8/9) 和 iOS/macOS 下连续生产使用，其中 Apple 使用高指针位进行 ObjC 类编码、AOT 编译的标签位等。 

网络故事：x86 指针标记**在架构上可用，但在操作上停滞**。 Arm 等效项（MTE 下的 TBI）**广泛部署**。 

## §5 软件模拟成本

 软件中的 LAM 等效项（无硬件标记忽略）：

 - HWASan 目前在不带 LAM 的 x86-64 上屏蔽软件中的指针标签，成本 **~2 倍运行时间** 和 **~2 倍内存**（每 16 B 一个影子字节）。 启用 LAM 后，HWASan x86 的开销接近 Arm HWASan 约 30%。 
- V8 32 位偏移压缩指针（V8 沙箱）使用一种相关但不同的技术：将高 32 位烘焙到固定沙箱基础中，留下 32 位用于偏移。 成本：与原始指针相比，速度减慢约 5-15%； 恢复记忆。 
- x86 上的 ASan *无* LAM：速度减慢约 2 倍，内存影子为 8 倍； “生产可用”仅通过取样。 
- 通用顶部位标签软件模拟：每次解引用支付一条屏蔽指令，如果可以预测，速度减慢约 1-3%。 

因此，对于消毒剂级别的消费者来说，LAM 的性能值得有意义的 1-2 倍，而对于任何已经支付软件面罩费用的消费者来说，其性能要低得多。 

## §6 Mochi 适配说明

 LAM 是一种*基材*，而不是一种财产。 vm3 的 Cell 已经将其 arena+gen+idx 编码为 8 字节字； 我们不需要指针高位，因为我们不在 Cell 中存储本机指针。 因此 LAM 本身**不直接适合 x86 上的 vm3**。 

LAM 级功能变得有趣的地方：

 1. **如果 vm3 在 Cell 中驻留原始 Go 指针**（例如，对于 FFI 句柄），则高位可用于标记，并且 LAM/TBI 将允许我们使用它们，而无需在取消引用时显式屏蔽。 我们选择在 MEP-40 中不这样做，以保持 Cell 具有固定形状的索引； LAM 没有改变这个决定。 
2. **如果我们在未来的 Mochi-on-Pixel 目标中采用 MTE (Arm)**，TBI 将使 MTE 指针标签变得免费； 这已在文件 04 中涵盖。 
3. **对于 Arm 上的 vm3jit 代码**，我们可能希望使用 TBI 来进行 JIT 自己的内部簿记（例如，闭包环境反向指针标记）——与 JSC 的 PAC 相同的警告：JIT 必须在接口后面保存屏蔽原语。 
4. **SLAM 课程**：任何未来为用户代码提供高精度*定时*访问的 Mochi 功能（例如，具有 rdtsc 粒度的基准效果）都可以针对任何 Cell 标签方案启用 Spectre 风格的预言机。 当前规范仅公开毫秒计时器（MEP-15 计时器效果），这对于 SLAM 式的去随机化来说太粗糙了。 除非我们有充分的理由放松，否则我们应该保持这种状态。 

vm3 *不足之处*：与 LAM 无关。 8 字节 Cell 在专用位字段中携带自己的元数据，而不是在指针高位中，因此 LAM 争论很大程度上是正交的。 

参考文献：MEP-40（单元格作为索引，而不是指针）、MEP-15（效果，包括计时器粒度）、MEP-16（空安全）。 

## §7 MEP-41 设计的开放问题

 1. 我们是否想要一个“宽单元”，它*是*一个标记的本机指针，例如，用于零复制 FFI 到 Go 切片？ 如果是这样，我们将依靠 Arm 上的 TBI 和（最终）Intel 上的 LAM-via-LASS。 
2. SLAM CVE 类让我们对**给予 Mochi 程序细粒度的计时**持谨慎态度。 MEP-41 是否应该明确限制计时器分辨率作为安全不变量？ 
3. vm3jit 是否应该发出不同的代码`LAM=on`与`LAM=off`机器（保存显式掩码指令）？ 考虑到 LAM 的部署停滞不前，可能不值得这么复杂。 
4. 如果我们构建了 Mochi-on-bare-metal 端口，我们是否想要*使用*LAM（或 TBI）作为我们自己的平板元数据，从而释放 Cell 中的一些位？ 
5. 鉴于在 LASS 到来之前 x86 LAM 在 Linux 中被有效禁用，我们是否应该在可预见的未来将 LAM 视为非功能，并将 Arm TBI 记录为我们考虑支持的唯一指针标签底层？
