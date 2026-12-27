---
title: "MEP-42 链接器和运行时推荐"
description: "第一阶段与第二阶段各一段。"
tags: ["native-codegen", "linkers"]
weight: 0
date: 2026-05-18T18:15:20+07:00
---

## §1 第一阶段建议

 使用 LLD 作为通用链接器，并具有平台感知覆盖：`ld.lld`在Linux上，系统`ld`(ld_prime) 在 macOS 上，`lld-link`在 Windows 上。 Mochi 发行版内捆绑 LLD（Apache 2 + LLVM 例外许可证，一个二进制文件涵盖所有四种格式：ELF、Mach-O、PE、Wasm），因此可以在任何开发人员机器上进行跨主机构建工作。 对于 C 运行时，在 Linux 上使用主机 glibc（动态链接，最低记录 glibc-2.31），在 macOS 上使用系统 libSystem / Windows 上的 ntdll； 对于显式的“便携式 Linux 二进制”模式（`mochi build --portable`），切换到带有 static-PIE 的 musl 1.2.6。 为所有操作系统上的本机目标发出 DWARF 5（仅在第 1 阶段中的行表）； 现在跳过 PDB，并告诉 Windows 用户 gdb 和 lldb 可以工作，而 WinDbg 不能。 发布签名的 Mochi 版本（Apple 开发者 ID + Microsoft 可信签名），但保留用户二进制签名作为平台工具的可选包装。 网络堆栈：LLD + glibc（默认）或 musl-static-PIE（可移植）+ DWARF 5 行表。 

## §2 第二阶段建议

 继 Go 之后，转向 ELF、Mach-O 和 PE 的自托管编写器`cmd/link`“编译器直接发出最终图像”的模式。 这会将 LLD 子进程放在公共路径上，将冷启动构建时间减半，并让我们根据 Mochi 特定需求调整输出（类型化的竞技场调试信息、MEP-40 vm3 元数据部分）。 保留 LLD 作为“我需要链接到 C 库”模式的后备。 在 libc 方面，将 musl 推为新项目的默认设置（它已经是第 1 阶段便携式模式的默认设置，第 2 阶段的独立路径使 libc 选择几乎无关紧要）。 为“单一二进制文件，随处运行”发行版添加 Cosmopolitan APE 输出目标，补充而不是替换每个操作系统的本机二进制文件。 添加完整的 DWARF 5 类型和变量信息（第 1 阶段只有行表），对于需要 WinDbg 的用户，CodeView/PDB 作为可选插件。 开始在自定义部分中使用 DWARF 投资 Wasm 目标，以便通过 Chrome C/C++ DevTools 支持扩展进行浏览器调试。 第 2 阶段结束时的网络堆栈：Mochi 原生图像编写器 + musl（或 Linux 上的独立直接系统调用）+ macOS 上的 libSystem + Windows 上的 ntdll + DWARF 5 full + 可选的 Cosmo APE + 可选的 Wasm。 

## §3 单句

 第 1 阶段：LLD 加上主机 libc、DWARF 5 行、用于便携模式的 musl。 第 2 阶段：自托管作家加上 musl/独立式、DWARF 5 完整版、Cosmo APE 侧目标。
