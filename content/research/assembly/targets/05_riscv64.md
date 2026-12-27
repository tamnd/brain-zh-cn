---
title: "RISC-V RV64GC"
description: "通用 64 位 RISC-V 基线加上向量和最新扩展。"
tags: ["native-codegen", "targets"]
weight: 50
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - RISC-V 非特权 ISA 手册：https://github.com/riscv/riscv-isa-manual（规范第一卷）。 
- RISC-V 特权 ISA 手册：相同的存储库，第 II 卷。 
- RISC-V psABI（ELF）：https://github.com/riscv-non-isa/riscv-elf-psabi-doc。 
- RISC-V 矢量 ISA (V 1.0)：https://github.com/riscv/riscv-v-spec。 
- RISC-V 配置文件（RVA20、RVA22、RVA23）：https://github.com/riscv/riscv-profiles。 
- RISC-V 批准的扩展列表：https://riscv.atlassian.net/wiki/spaces/HOME/pages/16154732/Ratified+Extensions。 
- Linux 内核 arch/riscv 文档：https://docs.kernel.org/arch/riscv/。 

## §2 机制/规格

 RV64GC = RV64I（基本 64 位整数）+ M（乘法/除法）+ A（原子）+ F（单精度 FP）+ D（双精度 FP）+ Zicsr + Zifencei + C（压缩 16 位指令）。 This is the de facto Linux baseline.

 调用约定（LP64D ABI）：

 - Integer/pointer arguments: a0-a7 (x10-x17).
 - Floating-point arguments: fa0-fa7 (f10-f17).
 - 返回值：a0（128 位为 a1）、fa0（复数为 fa1）。 
- 间接结果指针：arg-0 (a0)，与 AArch64 不同。 
- Stack: 16-byte aligned at function entry.
 - 被调用者保存（s 寄存器）：s0-s11（x8-x9、x18-x27）、fs0-fs11。 s0 在使用时兼作帧指针。 
- 调用者保存：t0-t6（x5-x7、x28-x31）、所有参数寄存器、ft0-ft11。 
- ra (x1) 保存返回地址（调用者保存）。 
- sp (x2)、gp (x3)、tp (x4) 是特殊用途的。 

Aggregates up to 16 bytes pass in two registers; larger aggregates pass by reference. 小结构内的浮点数可以使用 FP arg 寄存器（“hardfloat”ABI 规则）。 

可变参数遵循整数约定（可变参数位置没有 FP 参数），类似于 MS ARM64。 

There is no shadow space and no red zone.

 矢量 (RVV 1.0) 调用约定：矢量参数在存在时使用 v8-v23； vtype/vl 由调用者保存。 每个调用站点的向量长度可通过 vsetvl 进行配置。 

## §3 平台覆盖范围（2026 年 5 月）

 具有一流 RV64GC 支持的 Linux 发行版：

 - Debian：自 Debian 13 (trixie) 起的官方端口。 
- Ubuntu：SpacemiT K1 系列上的 24.04 LTS； 26.04 LTS（Resolute Raccoon）计划于 2026 年 4 月在 SpacemiT K3 上使用。 
- Fedora：Fedora 41（2025 年 1 月）和 Fedora 42（2025 年 4 月）发布 RISC-V 映像。 于 2025 年初使用专用 Koji 实例扩展构建基础设施。测试硬件：StarFive VisionFive 2、SiFive HiFive Premier P550、Banana Pi BPI-F3、Milk-V Jupiter、LicheePi 4A、Milk-V Megrez（P550 内核）。 
- openSUSE Tumbleweed：滚动 RISC-V 端口。 
- Alpine、Arch (riscv64)、Gentoo：社区端口。 

硬件板（2026 年 5 月）：

 - LicheePi 4A：TH1520，具有 4 个 C910 内核，2.0 GHz、RV64GCV、高达 16 GB LPDDR4X、4 TOPS NPU。 矢量扩展是 1.0 0.7.1 之前的草案，需要特殊的工具链处理。 
- Banana Pi BPI-F3：SpacemiT K1 8 核（X60 核，1.6 GHz），高达 16 GB DDR。 K1 上的 RVV 1.0。 
- StarFive VisionFive 2 / JH7110：4 个 U74 内核，1.5 GHz，成熟的 Linux 支持。 
- SiFive HiFive Premier P550：4 个 P550 内核，1.8 GHz，服务器级。 
- Milk-V Jupiter / K1：SpacemiT K1，类似于 BPI-F3。 
- Spacemit K3 (2026)：8 个 X100 内核，频率高达 2.4 GHz，符合 RVA23 标准，60 TOPS AI 加速器。 
- Tenstorrent Ascalon-X（2025 年末 / 2026 年）：8 宽乱序，声称 IPC 与 AMD Zen 5 相当； 针对数据中心。 
- Sophgo SG2380：取消（台积电在美国制裁 Sophgo 后拒绝晶圆厂）。 Milk-V Oasis 从未发货。 

服务器级别：SG2042（64核，2023年）、SG2380取消、Ventana Veyron（高通于2025年收购了Ventana）、Rivos（Meta收购）。 

## §4 当前状态（2026 年 5 月）

- RVV 1.0 于 2021 年 11 月获得批准。 
- RVA22 配置文件于 2023 年获得批准。RVA23 配置文件于 2024 年获得批准，并强制要求使用 Vector 1.0、Hypervisor、Bitmanip； 这是结束“狂野西部”分裂的平台合约。 
- RVA23级芯片：SpacemiT X100、Tenstorrent Ascalon-X，以及一些中国设计。 
- Zfh（半精度 FP，IEEE 二进制 16）：已批准。 
- Zfbfmin / Zvfbfmin (BFloat16)：已批准。 
- B 扩展（bitmanip = Zba + Zbb + Zbs）：已批准，RVA22+ 的一部分。 
- Zicond（整数条件操作）：已批准。 
- 矩阵扩展：正在开发中，草稿已在一些中国芯片中发货。 
- RVA23 是需要广泛可移植性的通用 Linux 发行版的推荐平台目标。 
- 行业整合：Qualcomm/Ventana、Meta/Rivos。 

## §5 Mochi 的工程成本

 复杂度与 AArch64 相当，在某些方面更简单（没有 PAC/BTI/MTE 矩阵）：

 1. RV64GC 指令选择器。 压缩扩展使指令编码变得复杂，但代码大小减少了 25-30%。 
2. LP64D 的 ABI 降低。 聚合规则类似于 AAPCS，但寄存器分割不同。 
3. ELF 发射（psABI 有详细记录）。 
4. DWARF 展开用于堆栈展开（无紧凑展开变体）。 
5. 链接器存根约定：远调用的 AUIPC+JALR 对； 用于动态链接的 PLT 和 GOT。 

可选但有价值：bitmanip 感知指令选择、用于无分支条件移动的 Zicond、向量代码生成（大量工作：每次调用 vsetvl、寄存器分组 LMUL、掩码处理）。 

从任何主机交叉编译：clang/GCC riscv64-linux-gnu、Go 的`GOARCH=riscv64`。 Mochi 可以依赖系统链接器。 

测试：QEMU-system-riscv64 已经成熟，并且在 x86_64 主机上得到良好支持。 真正的硅对第一阶段有帮助，但不会阻碍。 

## §6 Mochi 适配说明

 编译器3获得了`backend/native/riscv64`包裹。 The 8-byte Cell handle fits in a single a-register. 最简单的路径是将 RVA22（RVV 可选）作为第 1 阶段的目标，然后在 Mochi 在编译器 3 中具有 SIMD 内在函数或自动矢量化后添加 RVA23（强制矢量）。 

runtime/vm3 没有架构依赖关系，这些依赖关系对于 RISC-V 来说没有超出原子原语的变化（LR/SC 与 CAS 语义与 x86 和 ARM 略有不同）。 

## §7 MEP-42 的开放问题

 1. 第一阶段还是第二阶段？ 推荐第2阶段； the ecosystem is real but not yet at the scale of x86_64 or AArch64, and Mochi's user base is unlikely to demand it on day one.
 2. Profile target: RVA22 (broader hardware) or RVA23 (vector mandated, smaller hardware)? Recommend RVA22 with optional RVA23 codegen path.
 3. Vector codegen in Phase 1? 推荐不； revisit when Mochi gains SIMD source support.
 4. LicheePi 4A specifically: the vector extension is 0.7.1 draft, not 1.0. Recommend ignoring this hardware for Phase 1; target K1/K3 and P550-class boards instead.
