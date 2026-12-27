---
title: "PE/COFF"
description: "Windows 可执行文件和对象格式。"
tags: ["native-codegen", "formats"]
weight: 30
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - Microsoft PE 格式参考：https://learn.microsoft.com/en-us/windows/win32/debug/pe-format。 
- .NET 运行时维护了更全面的 PE/COFF 规范：https://github.com/dotnet/runtime/blob/main/docs/design/specs/PE-COFF.md。 
- Windows x64 异常处理：https://learn.microsoft.com/en-us/cpp/build/exception-handling-x64。 
- Windows ARM64 异常处理：https://learn.microsoft.com/en-us/cpp/build/arm64-exception-handling。 
- PDB / CodeView（部分 Microsoft 文档 + 开源逆向工程）：https://github.com/microsoft/microsoft-pdb。 
- DWARF（由 mingw 使用）：https://dwarfstd.org/doc/DWARF5.pdf。 
- Authenticode 规范：https://download.microsoft.com/download/9/c/5/9c5b2167-8017-4bae-9fde-d599bac8184a/Authenticode_PE.docx。 
- Go 的 debug/pe 包：https://pkg.go.dev/debug/pe。 

## §2 机制/规格

 PE 文件以 MS-DOS 存根（“此程序无法在 DOS 模式下运行”消息）开始，其偏移量 0x3C 处是指向 PE 签名的指针（“PE\0\0”）。 签名后：

 - COFF 文件头（20 字节）：机器（IMAGE_FILE_MACHINE_AMD64 = 0x8664、IMAGE_FILE_MACHINE_ARM64 = 0xAA64、IMAGE_FILE_MACHINE_ARM64EC = 0xA641、IMAGE_FILE_MACHINE_I386 = 0x14C、IMAGE_FILE_MACHINE_RISCV64 = 0x5064)、节数、时间戳、符号表偏移量（旧版）、符号数、可选标头大小、特征标志。 
- 可选标头（PE32 = 224 字节，PE32+ = 240 字节）：魔术（PE32 = 0x10B，PE32+ = 0x20B）、链接器版本、代码大小、初始化数据大小、BSS 大小、入口点 RVA、代码基数、映像基数、节对齐、文件对齐、操作系统版本、映像版本、子系统版本、映像大小、标头大小、校验和、子系统（CUI、GUI 等）、 DLL 特性、堆栈保留/提交、堆保留/提交、数据目录数量 (16)、数据目录条目。 

数据目录是指向以下部分的 RVA+大小对：导出表、导入表、资源表、异常表 (.pdata)、证书表（代码签名）、基本重定位表、调试目录、TLS 表、加载配置表、绑定导入、IAT、延迟导入、COM 描述符。 

紧接着节表：每个条目为 40 个字节（名称、虚拟大小、虚拟地址、原始数据大小、原始数据指针、重定位指针、行号指针、重定位计数、行号计数、特征）。 

典型部分：.text（代码）、.data（初始化数据）、.rdata（只读数据）、.bss（零初始化）、.pdata（异常数据）、.xdata（展开数据）、.reloc（基址重定位）、.idata（导入目录）、.edata（导出目录）、.tls（线程本地）、.CRT（CRT 初始化数组）、 .rsrc（资源）。 

### 导入地址表

 外部函数调用通过 IAT，即 .rdata（或 .idata）中的函数指针槽表。 在加载时，加载程序遍历导入目录，打开每个命名的 DLL，查找每个命名的符号，并将解析的地址写入相应的 IAT 槽。 代码使用`call qword ptr [IAT+offset]`用于间接调用。 这在概念上等同于 ELF PLT/GOT，但没有延迟绑定（Windows 在加载时解析所有导入，除非配置了延迟加载）。 

### x64 上的异常处理（基于表的 SEH）

 .pdata 部分包含`RUNTIME_FUNCTION`结构（BeginAddress、EndAddress、UnwindInfoAddress，全部与图像相关）。 UnwindInfoAddress 指向 .xdata，其中`UNWIND_INFO`（标头 + UNWIND_CODE 数组）描述要撤消的 prolog 操作。 叶函数不需要 pdata。 

对于动态生成的代码 (JIT)，`RtlAddFunctionTable`在运行时注册一个表；`RtlInstallFunctionTableCallback`注册一个惰性查找。 

### ARM64 上的异常处理

 ARM64 .xdata 使用由操作系统展开程序解释的不同的、更紧凑的字节码（save_reg、save_fpreg、alloc_s/m/l、set_fp、save_lrpair、save_regp 等）。 记录在 Microsoft 的 ARM64 异常处理页面中。 

### 强化功能

 - 安全 SEH（仅限 x86）：操作系统在分派之前检查的有效异常处理程序 RVA 表。 通过/SAFESEH 设置。 
- 控制流防护（CFG）：加载器填充有效间接调用目标的位图； 编译器发出`_guard_check_icall`在每次间接调用之前。 通过 /guard:cf 启用。 
- CET 影子堆栈：加载配置表（和 DLL 特性）中的单个位标记模块 CET 兼容。 通过 Intel CET 或 AMD 影子堆栈由硬件强制执行。 通过 MSVC 中的 /CETCOMPAT 启用，`-z cet-report=error`LLD风格。 兼容模式（默认）是每个模块； 严格模式在任何返回地址不匹配时终止。 
- ASLR：需要基址重定位（.reloc 部分）； DLL 特性中的 /DYNAMICBASE 位。 
- DEP/NX：/NXCOMPAT 位。 

### 代码签名（Authenticode）

 证书表数据目录中的 PKCS#7 签名 blob。 签名覆盖整个 PE 文件，包括证书表本身、证书表数据目录条目以及从哈希中排除的可选标头校验和字段。 内核驱动程序所需； 推荐（并通过 SmartScreen 声誉越来越多地强制执行）用户应用程序。 

### 调试信息

 PDB：通过 CodeView IMAGE_DEBUG_TYPE_CODEVIEW 记录从调试目录引用的外部文件（现代格式以“RSDS”magic + 16 字节 GUID + 4 字节年龄 + 以 null 结尾的 PDB 路径开头）。 调试器通过 GUID 和年龄将 PDB 与 PE 进行匹配。 

CodeView：遗留的嵌入式调试信息（NB09、NB10、NB11 魔法），在某些 C/C++ 工作流程中仍然可见。 

DWARF：由 PE 内 .debug_* 部分中的 mingw-w64 工具链发出。 WinDbg 不消耗 DWARF； GDB 确实如此。 

### 丰富的标题

 DOS 存根和 PE 签名之间的 Microsoft 工具链工件。 记录每个贡献的 .obj 的工具链版本。 对于恶意软件归因很有用； 被加载器忽略。 

## §3 平台覆盖范围（2026 年 5 月）

 PE/COFF 用于：

 - Windows（自 NT 3.1 以来的每个版本）。 
-ReactOS。 
- UEFI 固件映像（PE32+ 子集）。 
- Linux/macOS/BSD 上的 Wine（使用 PE 进行 Windows 应用程序模拟）。 
- Cosmopolitan APE（参见formats/05_ape_cosmopolitan.md）：生成PE兼容的多语言二进制文件。 

## §4 当前状态（2026 年 5 月）

 - 自 20 世纪 90 年代末以来，PE 规格本身就稳定； 新位通过 DLL 特征标志和加载配置表扩展来实现。 
- CET 影子堆栈在受支持的硬件上的 Windows 11 24H2 内核模式中默认启用。 
- CFG 在 MSVC 构建的二进制文件中广泛存在。 
- ARM64EC PE格式成熟，由Office、Edge、Visual Studio使用。 
- Arm64X（包含 ARM64 和 ARM64EC 代码路径的 PE）用于系统 DLL。 
- 加强了对内核驱动程序的验证码要求：交叉签名已停用，需要 EV 证书。 
- 现代 MSVC 默认值：/guard:cf、/CETCOMPAT、/SAFESEH（仅限 x86）、/DYNAMICBASE、/NXCOMPAT、/HIGHENTROPYVA。 

## §5 Mochi 的工程成本

 主要格式的最高复杂性：

 1. 编写一个最小的 PE32+ 可执行文件：DOS 存根 + PE 签名 + COFF 标头 + 可选标头 + 节表 + .text + .rdata。 第一个工作二进制文件大约需要 2-3 周。 
2. .pdata + .xdata 发射：对于分配堆栈空间或调用其他函数的任何函数都至关重要。 如果没有它，任何调试器或异常遍历都会崩溃。 x64 约为 2-3 周； ARM64 的类似工作（不同的字节码格式）。 
3.导入目录+IAT：调用任何Win32函数所需。 〜1周。 
4. 基址重定位 (.reloc)：与 ASLR 兼容的二进制文件所需。 〜1周。 
5. TLS Directory：线程本地存储所需。 第一阶段可选。 
6. 资源 (.rsrc)：图标、清单、版本信息。 可选，但对于精美的二进制文件来说是期望的。 

去的`debug/pe`读但不写。`cmd/link/internal/loadpe`和`cmd/link/internal/pe`尽量少写。 lld-link 是最干净的跨平台 PE 编写器。 

从 Linux/macOS 交叉编译：clang-cl + lld-link 效果很好； Zig CC 也可以处理这个问题。 mingw-w64 ld 可以生成 PE/COFF 但发出 DWARF 调试信息（与 WinDbg 不兼容）。 不需要 Microsoft 工具链依赖项。 

## §6 Mochi 适配说明

 编译器3将获得`objfile/pe`包裹。 MEP-40 运行时/vm3 arena 分配器从 mmap 切换到 VirtualAlloc。 单元句柄不受影响。 Windows 可执行文件调用的启动存根`mainCRTStartup`（标准 MSVC 入口点）或 Mochi 特定的`_start`它会进行自己的初始化并调用程序。 

对于 ARM64 上的 Windows，与 x64 共享 PE 编写器，但插入 ARM64 xdata 编码器。 

## §7 MEP-42 的开放问题

 1. .pdata/.xdata 发射：必须具备还是留给用户使用 /CETCOMPAT 风格的逃生舱口进行编译？ 推荐必备； 如果没有展开数据，即使基本的堆栈跟踪也会被破坏。 
2. CFG：通过标志选择加入还是默认开启？ 建议选择加入第一阶段，一旦 Mochi 稳定就默认开启。 
3. PDB 发射：第 1 阶段在 COFF 对象中提供 CodeView（在 WinDbg 中进行基本调试），第 2 阶段提供完整的外部 PDB。 
4. Authenticode：超出第一阶段工具链的范围。 用户使用signtool.exe或osslsigncode签署自己的二进制文件。 
5. ARM64X（双 ARM64+ARM64EC）二进制文件：超出范围，直到 Mochi 拥有自己的 x64 插件 FFI 故事。
