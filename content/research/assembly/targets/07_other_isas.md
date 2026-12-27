---
title: "其他 ISA：PowerPC、MIPS、LoongArch、s390x、Apple GPU/Metal"
description: "对 MEP-42 应该了解但可能会推迟的利基或专门架构的调查。"
tags: ["native-codegen", "targets"]
weight: 70
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - Power ISA v3.1（及更高版本）规范：https://openpowerfoundation.org/specifications/isa/。 
- 64 位 ELFv2 ABI 规范 (ppc64le)：https://openpowerfoundation.org/specifications/64bitelfv2abi/。 
- MIPS 程序员架构文档：https://www.mips.com/products/architectures/（Imagination 的 MIPS 页面；规范规范 PDF）。 
- LoongArch ELF psABI：https://github.com/loongson/la-abi-specs。 
- LoongArch架构参考：https://loongson.github.io/LoongArch-Documentation/。 
- z/Architecture Principles of Operation (IBM): https://www.ibm.com/support/pages/zarchitecture-principles-operation-spreadsheet (search for SA22-7832).
 - s390x 的 ELF ABI：https://github.com/IBM/s390x-abi。 
- 金属着色语言规范（Apple）：https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf。 

## §2 PowerPC / 电源

 POWER10 launched in 2021 and IBM is winding down sales as of early 2026: most Power10 models exit marketing by July 31, 2026 globally (July 30, 2027 in China and South Korea). Power11 接管。 

有两个 ABI 很重要：ELFv2 小端字节序（ppc64le；自 RHEL 7.2 / Ubuntu 16.04 以来每个现代 Linux 发行版都使用的）和较旧的 ELFv1 大端字节序（ppc64；AIX 和一些旧版 IBM i 工作负载仍然使用）。 

ELFv2 ppc64le 调用约定：r3-r10 中的整数/指针参数、f1-f13 中的 FP 参数、v2-v13 中的向量参数。 The TOC (table of contents) pointer is in r2; 这是最独特的功能，用于与位置无关的全局访问，无需 GOT 等效项。 Stack alignment 16 bytes.

 OpenPOWER community: still active. Raptor Talos II/Blackbird 工作站仍然可用。 IBM 发布到 2026 年的 POWER10 固件计划。 

对于 Mochi：低优先级。 该市场是企业 IBM Power Systems 商店，在 ppc64le 上运行 AIX 或 RHEL/SLES。 ELFv2 规范明确，并且 clang/GCC 支持非常出色，因此可以存在后端，但新语言的用户群很小。 

## §3 MIPS

 MIPS 实际上是 2026 年的日落架构。Imagination 的 MIPS 部门于 2017 年被出售给 WaveComputing，后者破产了； MIPS Technologies 已转向 RISC-V（2021 年宣布）。 

Remaining MIPS deployments: legacy embedded networking (some Cisco, Juniper, MikroTik), legacy SOC designs, and Loongson 3A/3B/3C-series chips (which used a MIPS-derived ISA before LoongArch took over).

 ABI：o32（32 位，最旧）、n32（带有 64 位寄存器的 32 位 ABI）、n64（64 位）。 MIPS Linux uses n32 or n64; 嵌入式使用o32。 

For Mochi: ignore entirely. 任何有严重 MIPS 需求的开发人员都直接使用 LLVM。 从来没有阶段。 

## §4 LoongArch (LA664 / Loongson 3A6000)

 LoongArch是龙芯2020-2021年推出的全新ISA，取代了其MIPS衍生产品线。 LA664 微架构为 3A6000（2023 年发布）和 3C6000 服务器芯片提供支持。 LA664 是一款 6 期乱序核心，具有 4 个 ALU、4 个 AGU、4 个 SIMD/FPU 单元、SMT、64 KB L1 i/d、256 KB L2。 

ABI：lp64d数据模型（LA64指令集，双精度FPU）。 整数参数$a0-$a7，FP 参数$fa0-$fa7。 静态（被调用者保存的）寄存器$s0-$s9 和$fs0-$FS7。 没有红区。 16 字节堆栈对齐。 聚合分类主要反映 RISC-V LP64D 规则。 

LSX（128 位）和 LASX（256 位）SIMD 是 LoongArch 的 AVX 等效项。 LA664 默认启用它们`-march=la664`。 

最近的 psABI 更新（2024-2025）添加了：向量参数传递规则、代码模型章节（极端/中/正常）、R_LARCH_CALL36 重定位、TLS 描述符重定位、LoongArch 的 DWARF。 

Linux 支持：主线内核、Longnix 和 AOSC 操作系统作为主要发行版。 Fedora 和 Debian 的移植正在进行中。 

对于 Mochi：全局低优先级； 可能与中国市场的部署相关。 ABI 明确且稳定。 除非具体用户请求，否则推迟到第 3 阶段或更高版本。 

## §5 s390x（IBM Z / LinuxONE）

 s390x 是 IBM Z 大型机和 LinuxONE 使用的 64 位 z/Architecture。 调用约定：r2-r6 中的整数参数，f0/f2/f4/f6 中的 FP 参数（成对），r2/r3 和 f0 中的返回。 堆栈向下增长，但在每个帧的顶部有 160 字节（或 224 字节）的保存区域，这是 s390x 所独有的。 大尾数。 

s390x 平台仍然受到 RHEL、SLES、Ubuntu、openSUSE 的积极支持，并且 IBM 每月发布开源软件验证报告。 测试了数以万计的开源包。 

对于 Mochi：优先级非常低。 大型机商店对于语言选择持保守态度。 大端字节顺序也使跨目标开发变得复杂。 跳过直到付费客户询问。 

## §6 Apple Silicon GPU / 金属计算

 超出了 MEP-42 的主要范围（即 CPU 代码生成）但值得注意：

 Apple Silicon GPU 是 Metal 的一流计算目标。 Mochi 可以开发一个 SIMT/计算后端，该后端发出 Metal Shading Language（一种源自 C++14 的着色器语言）或 AIR（Apple Intermediate Representation，Metal 使用的基于 LLVM 的位码）。 

这与 CUDA、ROCm/HIP、SYCL 属于同一类别：位于 CPU 后端旁边的独立内核语言编译管道。 Wasm GPU（WebGPU + WGSL）是跨供应商的模拟。 

其他 GPU 计算路径：NVIDIA PTX/SASS (CUDA)、AMD GCN/RDNA (ROCm)、Intel SPIR-V（零级/OneAPI）、Vulkan/SPIR-V（跨供应商）。 

对于 Mochi：超出 MEP-42 范围。 对于专用 GPU 后端，值得标记为 MEP-43 或更高版本。 目前，runtime/vm3 没有 SIMT 代码的故事。 

## §7 MEP-42 的开放问题

 1. Power、MIPS、s390x、LoongArch：MEP-42 应该承诺“从不”还是“也许以后”？ 对Power和LoongArch推荐“稍后，而不是第一阶段”； MIPS 为“否”； s390x 的“稍后，根据要求”。 
2. 交叉编译测试基础设施：即使我们提供这些 ISA，我们是否为它们运行 CI？ 建议对任何非 Phase-1 目标进行仅 QEMU 的冒烟测试。 
3. GPU/Metal/CUDA：明确推迟到未来的 MEP。 清楚地记录边界，以便用户知道会发生什么。 
4. Big-endian 支持：s390x 和 ppc64（BE 风格）需要。 建议以字节顺序不可知论的方式设计 IR，但仅在第 1 阶段测试小尾数法目标。
