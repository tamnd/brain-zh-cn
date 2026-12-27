---
title: "马赫-O"
description: "Apple 对象/可执行格式：macOS、iOS、iPadOS、tvOS、watchOS、visionOS。"
tags: ["native-codegen", "formats"]
weight: 20
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - Apple 的 loader.h 标头（规范的机器可读规范）：https://github.com/apple-oss-distributions/xnu/blob/main/EXTERNAL_HEADERS/mach-o/loader.h。 
- Apple 的 Mach-O 参考文档（旧存档）：https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/MachORuntime/。 
- Apple 的 TN3127（内部代码签名：要求）：https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements。 
- Apple 的 TN3151（选择工具链）：https://developer.apple.com/documentation/technotes/。 
- Go 的 debug/macho 包：https://pkg.go.dev/debug/macho。 
- LLVM lld Mach-O 后端源：https://github.com/llvm/llvm-project/tree/main/lld/MachO。 
- Apple 的开源版本：https://opensource.apple.com/。 

## §2 机制/规格

 Mach-O 文件以`mach_header_64`（32字节）：

 - 魔法：MH_MAGIC_64 (0xFEEDFACF)。 
- cputype、cpusubtype：x86_64 (0x01000007)、arm64 (0x0100000C)、arm64e（0x0100000C，具有 ARM64E 子类型）。 
- 文件类型：MH_OBJECT、MH_EXECUTE、MH_DYLIB、MH_BUNDLE、MH_DSYM 等。 
- ncmds、sizeofcmds：加载命令计数和字节大小。 
- 标志：MH_DYLDLINK、MH_PIE、MH_TWOLEVEL、MH_NOUNDEFS 等。 

标头之后是一系列`load_command`斑点，每个键入。 关键加载命令：

 - LC_SEGMENT_64：映射到内存的区域。 公共段：__TEXT（可执行代码，只读），__DATA（读写数据），__DATA_CONST（重定位后只读），__LINKEDIT（符号表，代码签名，重定位）。 
- LC_SYMTAB：经典符号表位置。 
- LC_DYSYMTAB：动态符号表索引到 LC_SYMTAB。 
- LC_LOAD_DYLINKER：dyld 的路径（`/usr/lib/dyld`）。 
- LC_LOAD_DYLIB：必需的动态库，带有时间戳和版本。 
- LC_RPATH：以 @rpath 为前缀的依赖项的运行时搜索路径。 
- LC_MAIN：__TEXT 内的入口点偏移量（替换普通二进制文件的 LC_UNIXTHREAD）。 
- LC_BUILD_VERSION：平台（macOS、iOS 等）、minOS 版本、SDK 版本、使用的构建工具。 替换了旧的 LC_VERSION_MIN_MACOSX 系列。 
- LC_CODE_SIGNATURE：指向签名 blob 所在的 __LINKEDIT 的指针。 
- LC_UUID：二进制文件的 128 位唯一标识符（由调试器和崩溃报告器使用）。 
- LC_FUNCTION_STARTS：函数起始偏移的紧凑 ULEB128 列表。 
- LC_DATA_IN_CODE：__TEXT 内包含数据（跳转表等）的区域。 
- LC_DYLD_INFO_ONLY（传统）和 LC_DYLD_CHAINED_FIXUPS + LC_DYLD_EXPORTS_TRIE（现代）：rebase/bind/lazy-bind/export 信息。 
- LC_ENCRYPTION_INFO_64：iOS 上的 App Store 二进制文件必需。 

__TEXT 中的部分：__text（代码）、__cstring（C 字符串）、__const（只读常量）、__stubs（PLT 等效）、__stub_helper、__unwind_info（紧凑展开）、__eh_frame（DWARF 展开后备）。 

### 通用（胖）二进制文件

 “胖”Mach-O 是一个薄包装，包含多个按架构的 Mach-O 切片。 包装器开始于`fat_header`（神奇 FAT_MAGIC 0xCAFEBABE 或 FAT_MAGIC_64 0xCAFEBABF），后跟`fat_arch`条目（cputype、cpusubtype、偏移量、大小、对齐）。 切片本身是给定偏移量处的普通 Mach-O 文件。 至关重要的是，无论平台如何，胖标头都是大端字节序。 

这`lipo`工具创建、检查和修改胖二进制文件。 

### @rpath 和 dyld 搜索

 当 Mach-O 引用安装名称开头的依赖项时`@rpath/`，dyld 依次替换每个 LC_RPATH 条目，直到找到该库。 其他特殊前缀：`@executable_path`（相对于主可执行文件的目录解析）和`@loader_path`（相对于加载二进制文件的目录进行解析；对于插件有用）。 

### 代码签名

 在 Apple Silicon 上（自 macOS 11 起），每个可执行文件和 dylib 都必须带有代码签名。 临时签名就足够了（不需要 Apple 开发人员证书）并且链接器（`ld`) 默认情况下自动生成一个。 签名是 CodeDirectory blob（一个或多个哈希子目录，其中二进制文件的每一页都具有 SHA-256 哈希值）以及可选的要求、权利和 CMS 信封。 存储在 __LINKEDIT 中，由 LC_CODE_SIGNATURE 指向。 

如果没有签名，Apple Silicon 将拒绝启动二进制文件（带有 EXC_BAD_ACCESS 的 SIGKILL）。 x86_64 macOS 不强制执行此要求。`codesign -s - binary`临时重新签署；`codesign --remove-signature`条。 在 App Store 之外分发需要开发者 ID 签名和公证。 

### 紧凑的放松

 苹果的`__unwind_info`部分是一个非规范化的查找表，它将 PC 范围映射到“紧凑展开编码”，即如何恢复堆栈和寄存器的小型位封装描述。 比 DWARF .eh_frame 快得多。 不适合紧凑编码的函数会回退到 DWARF`__eh_frame`。 

## §3 平台覆盖范围（2026 年 5 月）

 Mach-O 适用于所有 Apple 操作系统：macOS（Intel 和 Apple Silicon）、iOS、iPadOS、watchOS、tvOS、visionOS。 加上历史 NeXTSTEP、OPENSTEP 和 Darwin 发行版（例如 PureDarwin）。 

工具：苹果的`ld`（系统链接器）、lld（LLVM、MH_OBJECT 和 MH_EXECUTE 生产质量）、GNU binutils（Mach-O 支持较差，大部分被忽略）、Zig 的内置 Mach-O 链接器、Go 的 cmd/link/internal/loadmacho。 

## §4 当前状态（2026 年 5 月）

 - LC_BUILD_VERSION 已替换新二进制文件的旧 LC_VERSION_MIN_* 系列。 
- macOS 12 附带了链式修复 (LC_DYLD_CHAINED_FIXUPS)，现在是标准绑定机制。 
- PAC（指针身份验证）对于arm64e二进制文件是强制性的（由Apple自己的框架使用）； 第三方应用程序可以提供可良好互操作的arm64（普通）。 
- Universal 2 二进制文件 (x86_64 + arm64) 是支持 Intel 和 Apple Silicon 的应用程序的标准分发格式。 
- 自 macOS 15.x 起，Apple 尚未弃用 x86_64 Mac，但有传言称 macOS 16（或 17）将放弃它们； 第 1 阶段仍应发出 Universal 2。 
- Gatekeeper 需要经过公证才能接受来自 App Store 之外的二进制文件； 仅签名不足以进行分发。 

## §5 Mochi 的工程成本

 高于 ELF 但低于 PE。 围棋有`debug/macho`用于阅读； 书写需要手动滚动或移植 lld 的发射器。 

最小可行后端的必备条件：

 1. mach_header_64 具有正确的 cputype/cpusubtype。 
2. __TEXT 和 __LINKEDIT 至少为 LC_SEGMENT_64（Mochi 可以仅使用这些编译静态、无数据的二进制文件）。 
3. LC_SYMTAB 和 LC_DYSYMTAB。 
4. LC_LOAD_DYLINKER 指向 /usr/lib/dyld。 
5. /usr/lib/libSystem.B.dylib 的 LC_LOAD_DYLIB （甚至 Hello World 也需要）。 
6. LC_MAIN 与条目偏移量。 
7. LC_BUILD_VERSION 与目标 macOS/iOS/etc。 版本。 
8. LC_UUID（16 个随机字节）。 
9. LC_CODE_SIGNATURE 指向临时签名（或调用`codesign -s - binary`后链接）。 
10. __unwind_info 紧凑展开部分（或调用`ld`从 DWARF 生成它）。 

应该有：LC_FUNCTION_STARTS、LC_DATA_IN_CODE、链式修复。 

锦上添花：用于调试器支持的 dSYM 发射（MH_DSYM 类型的单独 Mach-O）、权利。 

从 Linux 进行交叉编译：lld 完全以 Mach-O 为目标。 Zig CC 开箱即用地处理 macOS 目标。 唯一的障碍是代码签名； Linux 可以使用以下命令生成临时签名`sigtool`或者`rcodesign`（生锈）重新实现。 

## §6 Mochi 适配说明

 编译器3将获得`objfile/macho`包裹。 MEP-40 运行时/vm3 需要为 arena 调用 mmap（在 macOS 上的工作方式与在 Linux 上的工作方式相同）； 苹果唯一的担忧是`mmap`用于代码的区域需要 MAP_JIT 加上`com.apple.security.cs.allow-jit`强化运行时应用程序的权利。 对于 AOT 编译的 Mochi 来说这并不重要。 

对于 Apple Silicon，后端必须发出与位置无关的代码（Apple 自 macOS 12 起禁用非 PIE 二进制文件），并且必须包含 LC_BUILD_VERSION 和合理的 minOS（建议 2026 年使用 macOS 13.0 版本）。 

## §7 MEP-42 的开放问题

 1. Universal 2 (x86_64 + arm64) 作为 macOS 的默认设置，还是仅针对每个架构切片？ 默认推荐通用2； 较小的每拱标志。 
2. 构建管道中的代码签名：捆绑`rcodesign`- 等价，或支付给`codesign`？ 建议在 macOS 主机上使用 shell，在交叉编译时捆绑。 
3、公证自动化：第二阶段； 需要 Apple 开发人员凭据，并且超出了开源语言工具链第一阶段的范围。 
4. iOS/visionOS 支持：推迟到第 1 阶段之后； 需要 MH_BUNDLE 处理、Info.plist 生成和配置文件机制。 
5. dSYM：阶段 1 在 __DWARF 部分发出内联 DWARF； 第 2 阶段产生单独的 dSYM 捆绑包。
