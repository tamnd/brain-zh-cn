---
title: "APE（实际可移植可执行文件）和 Cosmopolitan Libc"
description: "一个二进制文件，同时是有效的 ELF、Mach-O、PE 和 BSD a.out。"
tags: ["native-codegen", "formats"]
weight: 50
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - Cosmopolitan Libc 源代码和文档：https://github.com/jart/cosmopolitan。 
- APE 规范：https://github.com/jart/cosmopolitan/blob/master/ape/specification.md。 
- Cosmopolitan 项目页面：https://justine.lol/cosmopolitan/。 
- llamafile 项目：https://github.com/mozilla-ai/llamafile。 
- redbean 网络服务器：https://redbean.dev/。 
- Cosmopolitan 发行说明：https://github.com/jart/cosmopolitan/releases。 
- ape-loader 源代码（在 Linux 上运行时提取的 8 KB 加载程序）：https://github.com/jart/cosmopolitan/tree/master/ape。 
- cosmocc 工具链发布：https://cosmo.zip/pub/cosmocc/。 

## §2 机制/规格

 APE 是 Justine Tunney 发明的一种多语言二进制格式。 单个文件同时解析为：

 - Linux ELF 可执行文件。 
- macOS Mach-O 可执行文件。 
- Windows PE 可执行文件（MZ + PE 签名）。 
- FreeBSD/OpenBSD/NetBSD a.out（或者，在现代版本中，ELF）。 
- ZIP 存档（因此程序本身和标准都可以附加和读取资源`unzip`）。 
- 一个 POSIX shell 脚本，用于在尝试解释 shebang 的系统上引导二进制文件。 

窍门：文件的第一个字节是经过仔细选择的，以便多个操作系统加载程序都接受它们。 该文件开头为`MZqFpD='`，这是一个有效的 MS-DOS / PE 魔法，也是一个有效的 POSIX shell 分配。 前 8192 个字节的其余部分包含一系列`printf`shell 命令，当解释为 shell 脚本时，将嵌入的 ELF 或 Mach-O 标头（八进制）解码为临时文件（“APE 加载程序”）并执行它。 

在 Windows 上，内核在偏移量 0 处看到 MZ，随后看到标准 PE 签名，因此它会本地加载。 

在 macOS 上，内核会看到作为 printf 输出的一部分发出的有效的 Mach-O fat 标头（或单 arch 标头），并且如果内核被告知要遵循 APE，则会本地加载； 否则 shell 将解释该脚本。 

在 Linux 上，可以教导内核（通过 binfmt_misc 注册）识别 APE 魔法并调用`/usr/bin/ape`直接地。 如果没有这个，shell 会解释该脚本，将一个 8 KB APE 加载程序提取到`⟦PROTECT_0⟧{HOME:-.}}/.ape`，然后将嵌入的 ELF 段映射到内存中。 

在 BSD 上，类似的 shell 驱动的提取。 

### 多架构 APE

 一个胖 APE 构建于`apelink`（Cosmopolitan 的链接器）包装多个每个体系结构的二进制文件（AMD64 和 ARM64 是 4.x 版本支持的对）。 标头包含两个八进制编码的 ELF/Mach-O 标头； 本身理解 APE 的加载程序会检查`e_machine`每个领域选择正确的一个。 在 shell 解释脚本的系统上，多个 printf 解码的标头涵盖这两种体系结构。 

### 大都会 Libc

 Cosmopolitan 是一个静态 libc，抽象了超过六种操作系统（Linux、macOS、Windows、FreeBSD、OpenBSD、NetBSD）和两种 CPU 架构（AMD64、ARM64）。 每个系统调用都实现为多操作系统调度，在运行时根据检测到的主机选择正确的系统调用号和 ABI。 结果：一个调用的静态二进制文件`read()`并适用于任何受支持的操作系统。 

Cosmopolitan 大致实现了 libc 的 POSIX-ish 表面，加上 Windows 扩展，以及 Cosmopolitan 特定的帮助程序（调度表、IsLinux()、IsXnu()、IsWindows() 等）。 

### dlopen 支持

 静态链接自然适合“构建一次，随处运行”，但它破坏了必须特定于主机的 GPU 和 GUI 库。 Cosmopolitan 通过有限的`dlopen()`shim 手动加载特定于平台的帮助程序可执行文件，并要求特定于操作系统的 libc 的 dlopen 加载特定于操作系统的库。 这就是 llamafile 从 APE 内部使用 CUDA/Metal/Vulkan GPU 后端的方式。 

## §3 平台覆盖范围（2026 年 5 月）

 单个 APE 二进制文件运行于：

 - Linux（每个发行版、x86_64 和 aarch64）。 
- macOS（英特尔和 Apple Silicon，通过 Mach-O 切片）。 
- Windows 10/11（x86_64；通过仿真支持 ARM64）。 
- FreeBSD、OpenBSD、NetBSD（x86_64；也支持 ARM64 BSD）。 
- 具有 binfmt_misc APE 注册的 Linux：零开销，无 shell 中介。 

著名采用者：

 - llamafile (Mozilla)：将 LLM 打包在单个 APE 中，在六个操作系统中的任何一个上运行，无需依赖。 
- 耳语文件：通过耳语.cpp 实现语音到文本的相同模型。 
- redbean：带有嵌入式 Lua 解释器和 Forth 运行时的单文件 Web 服务器； 作为一个 APE 二进制文件提供。 
- pkzip 派生工具，需要可移植的可执行发行版。 
- 各种一次性科学计算（统计求解器、格式转换器）。 

## §4 当前状态（2026 年 5 月）

 - cosmocc 工具链版本 4.x（4.0.2 是 llamafile 截至 2026 年初使用的版本）。 
- Cosmopolitan 4.x 添加了原生 ARM64 支持，大大改进了 Windows-ARM64 故事，以及`apelink`脂肪二进制链接器。 
- llamafile 0.10.0+ 使用 cosmocc 4.x 并在一个文件中提供 AMD64 + ARM64。 通过运行时加载的帮助程序模块提供 GPU 支持。 
- 红豆仍然是典型的 Cosmopolitan 展示柜； 小，快，到处跑。 
- Windows 4 GiB 可执行文件大小限制仍然是一个限制； 大型数据集（LLM 权重）通常作为单独的 .gguf 文件提供。 
- Linux 发行版越来越多地预安装 ape-loader 或为 APE 注册 binfmt_misc。 

## §5 Mochi 的工程成本

 高但并非不可克服，并且具有极高的便携性。 

两条路：

 1. 从 Mochi 中发射纯 APE：重大工作。 Mochi 需要了解多语言标头布局、printf 引导程序、binfmt_misc 魔法、通过 apelink 的胖二进制编码。 Cosmopolitan 来源是唯一完整的参考资料； 在 Go 中复制它需要花费数月的努力。 

2.使用cosmocc作为工具链：便宜得多。 Mochi 发出 C（或 LLVM IR）并通过 cosmocc 进行管道传输。 生成的二进制文件会自动采用 APE 格式。 这就是 llamafile 的工作原理。 

特别是对于 Mochi，只有当 Mochi 管道中已经有 C 后端（或 LLVM IR 后端）时，路径 2 才有意义。 如果 Mochi 直接发出本机机器代码，路径 1 是唯一的选择，此时很难证明与简单地传送每个操作系统的二进制文件相比是合理的。 

中间路径：Mochi 发出每个架构的 ELF/Mach-O/PE 二进制文件（我们已经在第一阶段支付了费用）和一个单独的文件`mochi-apelink`工具（Cosmopolitan 的 apelink 上的一个薄包装）将它们捆绑到一个胖 APE 中。 这使得 APE 成为一种选择加入的分发格式，而不是主要后端。 

## §6 Mochi 适配说明

 compiler3 本身可能不会获得“APE 后端”。 相反，一个`objfile/ape`post-link 工具可以使用每个目标后端的 ELF / Mach-O / PE 输出并将它们编织成单个多语言二进制文件。 这是簿记工作（标题布局、printf 引导、shell 转义）而不是代码生成。 

runtime/vm3 不需要意识到 APE：从它的角度来看，它在任何检测到的操作系统上都作为普通的本机二进制文件运行。 

如果 Mochi 希望将 Cosmopolitan libc 用于 IO 可移植性，则需要链接它。 或者，Mochi 可以提供自己的薄系统调用抽象层并避免 cosmocc 依赖。 

## §7 MEP-42 的开放问题

 1. APE 是第 1 阶段的功能、第 2 阶段的功能还是从来都不是？ 推荐第 2 阶段或更高版本：APE 对于分发而言具有高价值，但作为第 1 阶段后端的价值较低。 大多数用户会对每个操作系统的二进制文件感到满意。 
2. 路径 1（原生 APE 发射器）与路径 2（使用 Cosmopolitan 的后链接捆绑器）？ 推荐路径 2（捆绑器）。 降低工程成本，利用现有的经过良好测试的基础设施。 
3. Cosmopolitan 依赖项：捆绑 cosmocc 工具链，还是记录外部安装？ 推荐带有 Mochi 标志的外部安装`--package-as-ape`如果缺少 cosmocc，则该信息会失败。 
4. GPU 和动态库支持：仅选择加入，需要 Cosmopolitan 的 dlopen shim。 记录限制。 
5. 许可证兼容性：Cosmopolitan 获得 ISC 许可（BSD 等效），无 GPL 污染。 安全可靠。
