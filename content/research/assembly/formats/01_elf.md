---
title: "ELF（可执行和可链接格式）"
description: "通用 Unix 对象/可执行格式：Linux、*BSD、Solaris、Haiku、嵌入式。"
tags: ["native-codegen", "formats"]
weight: 10
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - System V 应用程序二进制接口通用 ABI (gABI)：https://www.sco.com/developers/gabi/latest/contents.html。 
- Linux 手册页 elf(5)：https://www.man7.org/linux/man-pages/man5/elf.5.html。 
- 原始 ELF 规范（工具接口标准，TIS 委员会，1995）：https://refspecs.linuxfoundation.org/elf/elf.pdf。 
- DWARF 调试信息格式 v5：https://dwarfstd.org/doc/DWARF5.pdf。 
- GNU 扩展参考：binutils 源加上 https://sourceware.org/binutils/docs/binutils/。 
- GNU IFUNC 文档：https://sourceware.org/glibc/wiki/GNU_IFUNC。 
- Go 的 debug/elf 包：https://pkg.go.dev/debug/elf。 

## §2 机制/规格

 ELF 具有三种类型的文件：可重定位对象 (.o)、可执行文件和共享对象（.so/动态库）。 所有三个共享一个`ElfNN_Ehdr`在偏移量 0 处。 

64 位标头 (`Elf64_Ehdr`，64字节）：

 - e_ident：16 字节魔法 + 类 (32/64) + 字节顺序 + 版本 + OS/ABI + ABI 版本 + 填充。 
- e_type：可重定位、可执行、共享对象、核心转储。 
- e_machine：EM_X86_64 (62)、EM_AARCH64 (183)、EM_RISCV (243)、EM_LOONGARCH (258) 等。 
- e_entry：入口点的虚拟地址。 
- e_phoff、e_phnum、e_phentsize：程序头表。 
- e_shoff、e_shnum、e_shentsize：节头表。 
- e_shstrndx：节名字符串表索引。 

程序头 (PT_*) 描述加载程序的段。 关键类型：PT_LOAD（要映射的段）、PT_INTERP（动态链接器路径，通常为`/lib64/ld-linux-x86-64.so.2`)、PT_DYNAMIC（动态链接元数据）、PT_NOTE（注释区域；build-id、ABI 标记、GNU 堆栈属性、gnu.property）、PT_TLS（线程本地存储）、PT_GNU_STACK（NX 堆栈标志）、PT_GNU_RELRO（重定位后只读提示）、PT_PHDR（程序头表本身）。 

节头 (SHT_*) 描述链接时结构。 键类型：SHT_PROGBITS（代码或数据）、SHT_SYMTAB、SHT_DYNSYM、SHT_STRTAB、SHT_RELA / SHT_REL（重定位）、SHT_HASH / SHT_GNU_HASH（符号查找表）、SHT_NOTE、SHT_NOBITS (BSS)。 

动态链接使用 PT_DYNAMIC 段，其中包含 DT_NEEDED 条目（要加载的库）、DT_RPATH/DT_RUNPATH（搜索路径）、DT_SYMTAB、DT_STRTAB、DT_HASH/DT_GNU_HASH、DT_PLTGOT（全局偏移表指针）、DT_JMPREL（PLT 重定位）、DT_INIT/DT_FINI （构造函数/析构函数），DT_INIT_ARRAY/DT_FINI_ARRAY。 

GOT（全局偏移表）和PLT（过程链接表）实现了外部符号的惰性和立即绑定。 

### 关键的 GNU/Linux 扩展

 - IFUNC (STT_GNU_IFUNC)：一个符号，其实际实现由解析器函数在加载时选择。 用于 libc 中的 CPU 调度（SSE2、AVX2、AVX-512 的 memcpy 变体）。 触发于`__attribute__((ifunc("resolver")))`。 
-`.note.gnu.build-id`：二进制的 160 位（SHA1 默认值）或 MD5 指纹，嵌入`ld --build-id`。 允许跨剥离的二进制文件匹配调试信息。 
-`.note.gnu.property`：机器特定的属性位。 在 x86_64 上，它携带 CET 功能位（IBT、SHSTK）。 在 AArch64 上，它带有 BTI/PAC 启用标志。 动态加载器使用这些来决定页面保护。 
-`PT_GNU_STACK`：p_flags 位描述堆栈是否应该可执行。 现代工具链默认为不可执行； 加载程序使用 PROT_READ|PROT_WRITE 映射堆栈（无 EXEC）。 
-`PT_GNU_RELRO`：重定位后，加载程序可能会以只读方式重新映射覆​​盖的区域，从而强化 GOT。 

## §3 平台覆盖范围（2026 年 5 月）

 ELF 的使用者：

 - Linux（每个发行版，每个架构）。 
- FreeBSD、OpenBSD、NetBSD、DragonFly BSD。 
- illumos / OpenIndiana / OmniOS，原始 Solaris。 
- 俳句。 
- 大多数嵌入式 RTOS 需要 ELF 可加载模块（Zephyr、NuttX、带有辅助加载器的 FreeRTOS）。 
- Android（受约束的子集；仿生加载器比 glibc 更严格）。 
- Hurd、Plan 9 端口（部分）、Redox。 

每个操作系统的怪癖：Linux 使用 LSB（Linux 标准库）扩展加上 GNU 扩展； FreeBSD 使用 .note.ABI-tag 来标识自身； OpenBSD 为堆栈金丝雀添加了 PT_OPENBSD_RANDOMIZE； Android 对文本重定位和 DT_TEXTREL 施加了更严格的限制。 

## §4 当前状态（2026 年 5 月）

 - ELF 规范本身是稳定的（最后一次重大变化是在 20 世纪 90 年代）。 
- 积极的开发发生在 GNU 扩展和每架构 psABI 中。 
- 压缩调试信息（SHF_COMPRESSED）被广泛部署。 
- 节分组 (SHT_GROUP) 启用 COMDAT 样式的模板实例化重复数据删除。 
- DT_RELR（相对重定位压缩，2023 年批准）显着缩小 PIE 二进制文件； 被 glibc 2.36+、musl 1.2.4+、Android API 35+ 采用。 
- LLD、mold、wild 与 GNU ld 竞争性能； Mold 是速度领先者（截至 2026 年，在大型链路上约为 2 倍 lld，约 10 倍 ld.bfd）。 
- IFUNC 支持是普遍的。 

## §5 Mochi 的工程成本

 ELF 是最便宜的发出格式。 围棋有`debug/elf`用于阅读，cmd/link 源有久经考验的作家 Mochi 可以从中抄袭。 

必备：编写可重定位的.o（Elf64_Ehdr、.text、.rodata、.data、.bss、.symtab、.strtab、.rela.text）。 传递给系统链接器。 

应该：编写一个可直接加载的静态可执行文件（PT_LOAD 段、PT_GNU_STACK、.note.gnu.build-id）。 跳过第一阶段的动态链接； 针对无 libc Mochi 运行时的静态链接更简单。 

必备：动态加载（PT_INTERP、PT_DYNAMIC、GOT/PLT、DT_NEEDED）、IFUNC、PT_GNU_RELRO、压缩调试信息、DT_RELR。 

预计工作量：静态可执行文件发射约 1 周，完整动态链接支持约 1 个月，加上每个架构的重定位处理。 

## §6 Mochi 适配说明

 编译器3将获得`objfile/elf`与现有的类型化 IR 管道一起封装。 来自runtime/vm3的arena分配器不需要ELF意识； 它只是在启动时调用 mmap。 运行时入口点很小`_start`目标后端中的存根，用于设置 arena、运行 Mochi 的 main 并通过目标操作系统的系统调用 ABI 退出。 

对于动态库 (.so)，runtime/vm3 arena 需要按进程分配，而不是按模块分配。 这是嵌入式虚拟机的多个实例的标准问题。 

## §7 MEP-42 的开放问题

 1. 第一阶段静态与动态？ 建议第 1 阶段仅使用静态。更简单，没有 GOT/PLT，没有 .interp 依赖性，移动部件更少。 第 2 阶段动态支持共享库。 
2.默认删除调试信息？ 建议发出未剥离的 + .build-id，单独发货`mochi-stripped`人工制品。 
3. PT_GNU_STACK：始终非执行。 PT_GNU_RELRO：始终开启。 .note.gnu.property：在 x86_64 上发出 CET 位，在 aarch64 上发出 BTI 位。 建议所有强化注释默认开启。 
4. 链接器：调用系统ld/lld/mold，还是供应商模具源？ 推荐第 1 阶段的系统链接器，第 2 阶段的进程内链接器。
