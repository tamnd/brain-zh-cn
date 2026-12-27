---
title: "AArch64 Windows（ARM64 上的 Windows）"
description: "基于 Snapdragon X / X2 Elite、Surface Pro X 系列和 ARM64EC 互操作的 Windows 11。"
tags: ["native-codegen", "targets"]
weight: 40
date: 2026-05-18T18:06:46+07:00
---

## §1 出处

 - Microsoft ARM64 调用约定：https://learn.microsoft.com/en-us/cpp/build/arm64-windows-abi-conventions。 
- ARM64EC ABI：https://learn.microsoft.com/en-us/windows/arm/arm64ec-abi。 
- ARM 上的 Windows 开发人员文档：https://learn.microsoft.com/en-us/windows/arm/。 
- PE/COFF 规范：https://learn.microsoft.com/en-us/windows/win32/debug/pe-format（IMAGE_FILE_MACHINE_ARM64 魔法值是 0xAA64；ARM64EC 是 0xA641）。 
- AAPCS64 基本规范（Microsoft 的 ARM64 是此规范的增量）：https://github.com/ARM-software/abi-aa。 
- Snapdragon X Elite 开发套件参考：https://www.qualcomm.com/products/internet-of-things/development/snapdragon-developer-kits/snapdragon-dev-kit-for-windows。 

## §2 机制/规格

 Microsoft ARM64 ABI 基于 AAPCS64，具有以下增量：

 1. 可变参数函数：可变参数位置的所有浮点数都作为 X 寄存器中的 64 位整数传递； SIMD/FP 寄存器从不用于可变参数。 这甚至适用于可变参数函数的命名参数。 
2. 堆栈对齐：每次调用时为 16 字节。 
3、帧指针X29是必需的（不只是推荐）； 操作系统展开器依赖于它。 
4. 间接结果位置：X8（与AAPCS64相同）。 
5. X18 被操作系统保留用于线程本地存储（TEB 指针）。 编译器不得使用 X18 进行一般分配。 

Windows ARM64 上的 Unwind 是表驱动的，就像 x86_64 Windows：每个非叶函数都有一个`.pdata`entry pointing to an xdata blob. xdata 格式是 ARM64 异常处理规范 (https://learn.microsoft.com/en-us/cpp/build/arm64-exception-handling) 中记录的 ARM 特定的紧凑展开编码。 与列出 prolog 操作的 x64 xdata 不同，ARM64 xdata 是展开代码（save_reg、save_fpreg、alloc_s、alloc_m、alloc_l、set_fp、save_lrpair 等）的打包字节码。 

ARM64EC 是一种单独的 ABI 风格，允许 ARM64EC 代码在同一进程中调用 x64 代码（在模拟下），反之亦然。 ARM64EC 二进制文件使用修改后的寄存器使用映射，其中一些寄存器被保留给影子 x64 寄存器； 这将启用包含纯 ARM64 和 ARM64EC 代码路径的“Arm64X”PE 文件。 这是 Office、Edge 和其他 Microsoft 应用程序背后的机制，它们在 Windows-on-ARM 上本机运行，同时仍然加载 x64 插件。 

## §3 平台覆盖范围（2026 年 5 月）

 - ARM64 上的 Windows 11：Snapdragon 8cx Gen 2/3（Surface Pro X、Pro 9）、Snapdragon X Elite/Plus（Surface Pro 11、Surface Laptop 7、Dell XPS 13、Lenovo Yoga Slim 7x、ASUS Vivobook S 15、HP OmniBook）、Snapdragon X2 Elite/Extreme（2025-2026 年一代，最多 18 个内核） 5 GHz）。 
- ARM64 上的 Windows Server：有限部署，主要用于云（Azure ARM VM 使用 Ampere Altra）。 
- 适用于 Windows 的 Snapdragon 开发套件：高通官方 ARM64 开发桌面，将于 2024 年发货（据报道有延迟）； 12 核 Oryon，主频高达 3.8 GHz，32GB RAM，500GB SSD。 
- ARM64 上的 Windows 10：主流支持结束； Windows 11 ARM64 是 2026 年工作的唯一相关目标。 

Snapdragon X Elite 上的 Linux 是一项单独的工作（Linaro 和 Tuxedo 正在上游内核支持）； 该路径使用标准 AAPCS64，而不是 Microsoft 的变体。 

## §4 当前状态（2026 年 5 月）

 - 2024 年至 2025 年，原生 ARM64 应用程序目录显着增长。 具有原生 ARM64 版本的主要应用程序：Microsoft 365、Edge、Chrome、Firefox、VLC、Zoom、Adobe Photoshop、OBS、Visual Studio、Visual Studio Code、Git、Python、Node.js。 
- Prism（微软的 x64-on-ARM 模拟器）于 2024 年添加了 AVX/AVX2 模拟； performance loss vs native typically 10 to 25%.
 - Snapdragon X2 Elite / X2 Elite Extreme 在 Snapdragon Summit 2025 上宣布，最多 18 个核心。 
- ASIO 低延迟音频驱动程序将于 2026 年公开预览。 
- ARM64 上的 WSL 在本机运行，并且在 I/O 密集型工作负载上的性能优于 x86 WSL。 
- Microsoft 将大多数内置工具和应用商店精选的应用程序迁移为需要 ARM64 版本才能获得 Copilot+ 认证。 
- ARM64EC 仍然是具有广泛 C++ 依赖项且无法一次全部重新编译的应用程序的推荐移植路径。 

## §5 Mochi 的工程成本

 将 AAPCS64 后端工作与 x86_64 Windows 后端的 PE/COFF 对象编写器工作相结合：

 1. 重用 aarch64 Linux 后端的 AAPCS64 指令选择器。 
2. 插入 Microsoft 可变参数增量（将可变参数浮点数视为整数）。 
3.生成ARM64 xdata：与x64 xdata不同的格式； 编码已记录，但从头开始编写正确的发射器需要几周的工作。 lld 和 Go 的链接器都有参考实现。 
4. 使用 IMAGE_FILE_MACHINE_ARM64 (0xAA64) 或 IMAGE_FILE_MACHINE_ARM64EC (0xA641) 发出 PE32+。 
5. Honor X18 as reserved.
 6. 生成`__C_specific_handler`/`__chkstk_arm64`大型堆栈框架需要的参考。 

交叉编译：lld-link 支持 aarch64-pc-windows-msvc 并生成完整的 xdata。 Zig 的 CC 前端涵盖了它。 Mingw-w64 有部分 ARM64 支持。 Go 自己的链接器可以生成 Windows ARM64 二进制文件（`GOOS=windows GOARCH=arm64`）从 Go 1.17 开始。 

ARM64EC 更难：需要了解双模式寄存器模型、“检查功能”存根和 Arm64X 重定位格式。 跳过阶段 1。 

## §6 Mochi 适配说明

 编译器3的`backend/native/aarch64`包将获得`os=windows`交换展开发射器和 ABI 降低的味道。 大多数指令选择器和寄存器分配器与Linux ARM64 共享。 MEP-40 的 Cell 手柄仍然适合一个 X 寄存器。 

runtime/vm3 需要对 X18 预留（不能用作内联 asm 中的暂存寄存器）、通过 TEB 的 Windows TLS（与 x86_64 Windows 上的 gs:0 或 Linux 上的 fs:0 不同）和 Windows 堆分配器（HeapAlloc/VirtualAlloc 而不是 mmap）进行细微调整。 

## §7 MEP-42 的开放问题

 1. Is Windows-on-ARM64 in Phase 1? 推荐第 2 阶段或更高版本：用户群虽小但不断增长，并且展开数据工作并非微不足道。 
2. ARM64EC：忽略第 1 阶段，如果 Mochi 想要与 Windows 上的 x64 插件互操作，请重新访问。 
3. Snapdragon 特定调优（Oryon microarch）：第 1 阶段应发出通用 ARMv8.4 代码； Snapdragon 调整的代码生成等待 LLVM 发布`-mcpu=oryon`entry (still pending as of May 2026).
 4. 测试基础设施：我们是否设置 GitHub Actions ARM64 Windows 运行程序（现已普遍可用），还是依赖仿真？ Recommend native runners.
