---
title: "x86_64 Windows (Microsoft x64) ABI"
description: "每个 Windows-on-AMD64 二进制文件都使用 4 寄存器快速调用约定。"
tags: ["native-codegen", "targets"]
weight: 20
date: 2026-05-18T18:03:33+07:00
---

## §1 出处

 - Microsoft x64 调用约定参考：https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention。 
- x64 堆栈使用和 prolog/epilog：https://learn.microsoft.com/en-us/cpp/build/stack-usage 和 https://learn.microsoft.com/en-us/cpp/build/prolog-and-epilog。 
- x64 异常处理：https://learn.microsoft.com/en-us/cpp/build/exception-handling-x64。 
- PE/COFF 规范（对应的文件格式）：https://learn.microsoft.com/en-us/windows/win32/debug/pe-format。 
- Intel SDM 和 AMD64 程序员手册（与 SysV 相同）。 
- PDB / CodeView参考：微软的文档是部分的； 事实上的参考是 LLVM`llvm-pdbutil`和`microsoft-pdb`GitHub 存储库位于 https://github.com/microsoft/microsoft-pdb。 

## §2 机制/规格

 整数/指针参数：RCX、RDX、R8、R9（按顺序）。 浮点：XMM0 到 XMM3。 槽位是按位置排列的，而不是按类别排列的； 插槽 0 中的浮点数使用 XMM0 并且跳过 RCX，即使插槽 0 是浮点数，插槽 1 中的整数也使用 RDX。 正好有四个寄存器槽； 超出的所有内容都放在堆栈中。 

影子空间：调用者在调用被调用者之前在返回地址下方分配 32 个字节（4 * 8）。 被调用者拥有这个空间，并且可以在那里溢出 RCX、RDX、R8、R9 或将其用作暂存。 即使采用零参数的叶函数如果调用其他函数也会获得 32 个字节。 

堆栈对齐：CALL 之前 16 字节对齐； 因此，RSP 在函数入口处是 8 模 16，与 SysV 相同。 

返回值：RAX（最多 64 位的整数）、XMM0（浮点）或 RCX 中的隐藏指针（对于大型或非平凡可复制的聚合），在这种情况下，用户可见的 RCX 转换为 RDX 等。 

被调用者保存（非易失性）：RBX、RBP、RDI、RSI、RSP、R12、R13、R14、R15、XMM6 至 XMM15。 调用者保存（易失性）：RAX、RCX、RDX、R8、R9、R10、R11、XMM0 至 XMM5。 请注意，XMM6 到 XMM15 是非易失性的，这与 SysV 不同，其中每个 XMM 都是易失性的。 

Windows x64 上没有红色区域。 信号等效处理是结构化异常处理（SEH），它完全位于堆栈之外。 

x64 上的 SEH 通过 PE 进行表驱动`.pdata`部分。 每个非叶函数必须有一个`RUNTIME_FUNCTION`条目指向一个`UNWIND_INFO`堵塞。 展开代码以相反的顺序描述序言的寄存器保存和堆栈分配，其大小使得操作系统展开器实际上可以撤消任何序言偏移处的任何序言指令。 叶函数完全跳过 pdata/xdata。 

对于 JIT 发出的代码，`RtlAddFunctionTable`（渴望）或`RtlInstallFunctionTableCallback`（惰性）向操作系统注册展开表。 

## §3 平台覆盖范围（2026 年 5 月）

 x64 上的 Windows：Windows 7 到 Windows 11 24H2/25H1 客户端以及 Windows Server 2008 R2 到 Server 2025 的每个版本。内核模式驱动程序的 ABI 相同（有额外限制）。 Linux/macOS 上的 Wine 也实现了此 ABI 来托管 Windows 二进制文件。 

ReactOS 实现了 Windows 兼容的 x64 ABI，尽管大多数桌面工作仍然是 32 位。 Cygwin 和 MSYS2 对本机二进制文件使用 Microsoft x64 调用约定，但将 POSIX 语义置于顶层。 

## §4 当前状态（2026 年 5 月）

 自 Windows Server 2003 以来，Microsoft x64 ABI 本身就一直稳定。最近的新增内容围绕强化：

 - CET 影子堆栈：由 PE 可选标头中的一位标记（`/CETCOMPAT`来自 MSVC link.exe）。 通过 Intel CET 或 AMD 影子堆栈由硬件强制执行。 Windows 11 24H2 默认在支持的 CPU 上启用内核模式 CET。 严格模式是每个进程选择加入的。 
- 控制流防护：从Windows 10开始间接分支保护（CFG）。镜像有guard-CF功能表； 加载器检查每个间接调用。 
- Authenticode 签名要求：对内核驱动程序更加严格（交叉签名已停用），对用户二进制文件仍然是可选的，但对 SmartScreen 声誉的要求越来越高。 
- ARM64EC：一种允许 x64 模块在同一进程中调用 ARM64 代码的风格（与 Windows-on-ARM 相关，而不是 Windows-on-x64 后端）。 

Windows 上的 APX 支持正在进行中； 截至 2026 年 5 月，尚未有客户端操作系统发布 APX 感知的展开数据。 

## §5 Mochi 的工程成本

 高于 SysV。 重点新工作项目：

 1. 发出 PE/COFF 对象（Go 的`debug/pe`读但不写；`cmd/link/internal/loadpe`写得最少；`golang.org/x/exp/cmd/...`有一些工具）。 
2. 生成`.pdata`和`.xdata`对于每个非叶函数。 这是强制性的； 如果没有它，任何遍历堆栈的异常或线程挂起都会崩溃。 
3. 在每个调用站点使用 32 字节影子空间。 
4. 跟踪 XMM6 到 XMM15 作为被调用者保存的。 
5. 发射`_DllMainCRTStartup`以及调用 Mochi 运行时的启动存根。 
6. 通过以下方式处理 TLS`_tls_used`IMAGE_TLS_DIRECTORY结构（与POSIX不同`__thread`）。 

clang-cl + lld-link、Zig CC 或 mingw-w64 支持从 Linux/macOS 交叉编译到 x86_64-pc-windows-msvc。 Mochi 可以使用 lld-link，无需 MSVC 许可证。 第 1 阶段无需交付 PDB； COFF 对象中的 CodeView 足以通过 WinDbg 进行基本调试。 

CET 和 CFG 是必备的。 不写入 Guard-CF 表的 CFG 是无操作（链接器只是不设置 IMAGE_DLLCHARACTERISTICS_GUARD_CF 位）。 

## §6 Mochi 适配说明

 在编译器3中，`backend/native/x86_64_windows`包将与 SysV 后端共享指令选择器，但会提供不同的 ABI 降低通道和不同的对象编写器。 Mochi 运行时/vm3 无需更改； arena 分配器只调用 VirtualAlloc 而不是 mmap。 

8 字节 Cell 句柄仍然适合单个 GPR，因此大多数调用使用 RCX/RDX/R8/R9 并忽略影子空间。 pdata/xdata 生成器是一个新的代码生成器通道，它遍历每个函数的 prolog 并发出匹配的展开代码。 

## §7 MEP-42 的开放问题

 1. Windows 处于第一阶段吗？ 如果 Mochi 想要任何企业/桌面吸引力，建议“是”； 如果第 1 阶段侧重于后端/CLI 用例（Linux+macOS 就足够了），建议推迟到第 2 阶段。 
2.链接器：捆绑lld-link，取决于安装Windows SDK的用户，还是使用mingw-w64 ld？ 推荐lld-link捆绑。 
3. 调用 Windows API：通过存根导入库（MSVC 方式）还是通过运行时的 GetProcAddress（GNU 方式）？ 推荐存根导入以提高性能。 
4. CET/CFG：在第 1 阶段发布最低合规性 PE 标志，或者跳过直到 Mochi 有线程安全故事？ 建议跳过稍后启用每个二进制文件的选项。 
5. Windows 上的 ARM64EC：超出 x64 后端的范围； 单独追踪`04_aarch64_windows.md`。
