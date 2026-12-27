---
title: "目标总结"
description: "Mochi MEP-42 可以提供的每个（目标 ISA x OS）组合的单页汇总，以及状态和工程复杂性建议。"
tags: ["native-codegen", "targets"]
weight: 0
date: 2026-05-18T18:12:07+07:00
---

## §1 状态图例

 - **必备**：第一阶段发布了此组合。 没有它的麻糬不是一个可信的产品。 
- **应该具备**：第 1 阶段或第 2 阶段早期。如果缺失，则会出现严重差距。 
- **可能**：第 2 阶段或更高版本。 对高级用户有价值，不会阻塞。 
- **超出范围**：未计划用于 MEP-42 的任何阶段（可能是 MEP-43+ 或从未计划）。 

工程复杂性大致按 1 到 5 排序：1 = 一两周，5 = 数月、多名工程师的工作。 

## §2 矩阵

 | 目标 ISA | 操作系统 | 格式| ABI 文件 | 格式化文件 | 状态 | 复杂性 | 笔记|
 |---|---|---|---|---|---|---|---|
 | x86_64 | x86_64 Linux | 精灵| 01_x86_64_sysv | 01_x86_64_sysv | 01_精灵 | 必备 | 2 | 最便宜的第一个目标。 SysV + ELF + 静态链接。 |
 | x86_64 | x86_64 macOS | 马赫-O | 01_x86_64_sysv | 01_x86_64_sysv | 02_mach_o | 02_mach_o | 应该有| 3 | 如果arm64 macOS发布，带有arm64的Universal 2将使其成为免费赠品。 |
 | x86_64 | x86_64 窗户 | PE/COFF | 02_x86_64_windows | 02_x86_64_windows 03_pe_coff | 03_pe_coff | 应该有| 4 | 不同的ABI； .pdata/.xdata 强制。 |
 | x86_64 | x86_64 自由BSD | 精灵| 01_x86_64_sysv | 01_x86_64_sysv | 01_精灵 | 本来可以| 1 | 与 Linux 模 .note.ABI-tag 相同。 |
 | x86_64 | x86_64 开放式BSD | 精灵| 01_x86_64_sysv | 01_x86_64_sysv | 01_精灵 | 本来可以| 1 | 与 FreeBSD 相同； 有能力的核心上的强制 BTI。 |
 | x86_64 | x86_64 伊鲁莫斯/Solaris | 精灵| 01_x86_64_sysv | 01_x86_64_sysv | 01_精灵 | 超出范围 | 1 | 没有理由逃避工作； 只是目前没有需求。 |
 | aarch64 | aarch64 | macOS（苹果芯片）| 马赫-O | 03_aarch64_aapcs | 02_mach_o | 02_mach_o | 必备| 3 | Apple 可变参数 delta，强制临时签名。 |
 | aarch64 | aarch64 | Linux | 精灵| 03_aarch64_aapcs | 01_精灵 | 必备| 2 | Pi、Ampere、Graviton，现在每个云都有 aarch64。 |
 | aarch64 | aarch64 | iOS / VisionOS | 马赫-O | 03_aarch64_aapcs | 02_mach_o | 02_mach_o | 超出范围 | 5 | 配置文件、MH_BUNDLE、App Store 机器。 |
 | aarch64 | aarch64 | 安卓 | 精灵| 03_aarch64_aapcs | 01_精灵 | 本来可以| 3 | 仿生装载机更严格； NDK 约定。 |
 | aarch64 | aarch64 | 自由BSD/OpenBSD | 精灵| 03_aarch64_aapcs | 01_精灵 | 本来可以| 1 | 纯AAPCS64； 与 Linux 相比微不足道的增量。 |
 | aarch64 | aarch64 | 窗户 | PE/COFF | 04_aarch64_windows | 03_pe_coff | 03_pe_coff | 本来可以| 4 | Snapdragon X / X2 Elite； ARM64 xdata 是它自己的字节码。 |
 | RISCV64 | Linux | 精灵| 05_riscv64 | 01_精灵 | 本来可以| 3 | RVA22/RVA23 硬件已存在，但用户基数较小。 |
 | RISCV64 | 自由BSD | 精灵| 05_riscv64 | 01_精灵 | 超出范围 | 2 | 利基市场。 |
 | wasm32（Wasm 3.0 + GC）| 浏览器 | .wasm | 06_wasm | 04_wasm_模块 | 必备 | 2 | 最便宜的后端； 大规模的分销范围。 |
 | wasm32（Wasm 3.0 + GC）| WASI 预览版 2 运行时 | .wasm | 06_wasm | 04_wasm_模块 | 必备 | 2 | 相同的发射器，不同的主机导入。 |
 | 瓦斯姆64 | 运行时| .wasm | 06_wasm | 04_wasm_模块 | 本来可以| 1 | 内存64； 很少需要但支持成本低廉。 |
 | ppc64le | Linux | 精灵| 07_其他_isas | 01_精灵 | 超出范围 | 4 | POWER10 结束； 用户基数非常小。 |
 | s390x | s390x | Linux | 精灵| 07_其他_isas | 01_精灵 | 超出范围 | 5 | 大尾数，仅限大型机； 没有要求。 |
 | 龙拱64 | Linux | 精灵| 07_其他_isas | 01_精灵 | 超出范围 | 4 | 仅限中国市场； ABI 规格良好，但没有全球需求。 |
 | 米普斯* | * | 精灵| 07_其他_isas | 01_精灵 | 超出范围 | 3 | 日落 ISA； MIPS Inc 将于 2021 年转向 RISC-V。 
| 苹果GPU | macOS | 金属空气| 07_其他_isas | 不适用 | 超出范围 | 5 | 独立的计算管道； 未来的欧洲议会领土。 |
 | 多语言 APE | 所有六个| 猿 | 不适用（链接后）| 05_ape_cosmopolitan | 05_ape_cosmopolitan | 本来可以| 3 | 分发功能，第 2 阶段捆绑工具。 |

 ## §3 建议的第一阶段目标

 上表中“必须具备”的五个主机目标：

1. **x86_64 Linux（ELF、SysV）**：最便宜、最大的测试面，每个 CI 运行者都有它。 
2. **aarch64 Linux（ELF、AAPCS64）**：涵盖 Pi、Ampere、AWS Graviton、每个现代云 ARM 实例。 
3. **aarch64 macOS（Mach-O、Apple ABI）**：Apple Silicon 开发人员采用所需。 
4. **x86_64 macOS（Mach-O、SysV）**：如果 Mochi 发布 Universal 2 二进制文件，则几乎免费。 
5. **wasm32 与 WasmGC**：单一后端，涵盖浏览器和每个独立的 Wasm 运行时（Wasmtime、WAMR、Wasmer、WasmEdge、Spin）。 每个工程小时的杠杆率最高。 

预计第一阶段的工作量：假设 Mochi 重用 Go 的情况下，在所有五个目标中首次运行后端大约需要 3-4 个工程师月的时间`debug/elf`,`debug/macho`，并从头开始编写自己的 Wasm 发射器。 

## §4 建议的第二阶段目标

 1. **x86_64 Windows（PE/COFF、MS ABI）**：采用桌面 Windows 所需。 由于 .pdata/.xdata 和 IAT 机器，预计需要 1-2 工程师月时间。 
2. **aarch64 Windows（PE/COFF、MS ARM64 ABI）**：Snapdragon X / X2 Elite 笔记本电脑、ARM64 开发套件。 鉴于当时 AAPCS64 + PE 后端都已存在，大约需要 1 个工程师月的时间。 
3. **APE 捆绑程序**：链接后工具，可将每个操作系统的二进制文件合并到单个多语言 APE 中进行分发。 如果 cosmocc 是依赖项，则大约需要 2 周。 
4. **riscv64 Linux（ELF、RV64GC LP64D）**：RVA22/RVA23硬件是真实的。 ~1 工程师月。 

## §5 明显超出 MEP-42 的范围

 - iOS / iPadOS / VisionOS / tvOS / watchOS：需要 Apple 开发人员凭证、配置文件、App Store 审核。 服从专门的移动 MEP。 
- ppc64le、s390x、loongarch64：真实但规模较小的用户群。 按需添加。 
- MIPS：日落。 
- GPU 计算（Metal AIR、CUDA PTX、ROCm、SPIR-V、WGSL）：用于 SIMT 代码生成的单独 MEP。 
- Apple 删除 Rosetta 后的 macOS x86_64：在发生这种情况时进行处理（可能是 2027 年以后）。 
- ARM64EC：推迟到 Mochi 有关于 Windows 上 x64 插件互操作的故事为止。 

## §6 MEP-42 必须做出的关键决定

 1. Mochi 供应商（自己编写）与调用（shell 到 lld、ld、link）哪个本机对象编写器？ 推荐供应商最小的 ELF + Mach-O + PE 编写器，调用系统链接器。 
2. 静态链接与动态链接默认？ 推荐第一阶段使用静态（更简单，运行时依赖更少）； 第二阶段的动态。 
3. 链接器选择：bundle lld，取决于系统链接器，或两者兼而有之？ 推荐使用 lld 的系统链接器作为丢失时的后备。 
4. 调试信息：Linux/Mach-O/Wasm 上的 DWARF； Windows 上的 CodeView（第 1 阶段）然后是 PDB（第 2 阶段）。 
5. 交叉编译：在第一阶段正式支持来自任何主机的五个必备目标？ 推荐是； Go 的标准交叉编译工具使这变得很便宜。
