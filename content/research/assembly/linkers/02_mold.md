---
title: "模具：现代连接器"
description: "最快的生产 ELF 链接器，单一作者，MIT 许可。"
tags: ["native-codegen", "linkers"]
weight: 20
date: 2026-05-18T18:03:33+07:00
---

## §1 出处

 - 项目主页和来源：https://github.com/rui314/mold
 - 作者：Rui Ueyama（也是LLD的原作者）。 
- 商用车：Blue Whale Systems PTE LTD（东京/新加坡）。 
- 许可证：MIT（自 Mold 2.0 起，2023 年 10 月）。 早期的 AGPL 加商业双许可证已停用（请参阅 https://www.phoronix.com/news/Mold-2.0-Linker）。 
- 幻灯片和设计背景：https://easybuild.io/tech-talks/006_mold_slides.pdf

 ## §2 机制/功能

 Mold 是一个仅 ELF 的链接器，其目标与`ld.bfd`,`ld.gold`， 和`ld.lld`: 拿一组`.o`文件和共享库、解析符号、应用重定位、布置段以及编写可执行文件或共享对象。 

使其快速的设计选择：

 - 一切都是线程并行的。 符号解析、段合并、重定位应用和输出写入都使用工作窃取线程池。 模具与典型构建主机上的核心数量几乎呈线性关系。 
-`mmap`基于输出。 输出文件是`ftruncate`d 预先确定其最终大小，然后通过写入`mmap`。 这样就避免了`write(2)`系统调用开销并让内核的页面缓存批量 I/O。 
- 乐观的符号解析。 Mold 使用无锁哈希表并行计算符号表（Ankerl 的`unordered_dense`）而不是旧链接器使用的历史单线程 BFS。 
- 积极使用 SIMD 进行字符串驻留、CRC 和哈希构造。 

模具是一个`ld.bfd`- 兼容插入。 大多数项目通过设置切换`LDFLAGS="-fuse-ld=mold"`或者，从 CMake 3.29 开始，`-DCMAKE_LINKER_TYPE=MOLD`。 

## §3 平台覆盖范围（2026 年 5 月）

 仅限 ELF。 支持的架构：x86-64、i386、AArch64、ARM（32 位）、RISC-V（32 和 64）、PowerPC、PowerPC64（BE 和 LE）、s390x、SPARC64、LoongArch64、M68K、SH-4。 

操作系统：Linux 是主要目标。 FreeBSD、OpenBSD、NetBSD、illumos 和 Solaris 都可以工作，但测试较少。 

没有马赫-O。 Ueyama 于 2022 年启动的“出售”Mach-O 移植版作为开源项目被放弃，但通过 Blue Whale Systems (https://bluewhale.systems/) 作为付费商业产品出售（无双关语）。 免费的公共模具目前没有 Mach-O 代码，也没有添加它的公共路线图。 

没有咖啡因。 没有瓦斯姆。 

## §4 当前状态（2026 年 5 月）

 Mold 2.41.0 于 2026 年 4 月 13 日发货（根据 Ueyama 在 https://x.com/rui314/status/2043672282695090291 上的公告）。 发布大约每两个月发布一次，包括增量性能工作以及特定于架构的错误修复。 

2.x 系列自 2023 年底以来一直稳定。mold 2.31 为支持调试信息的大型二进制文件带来了大约 10% 的加速。 

生产用户：

 - Chromium 的官方 Linux 构建文档推荐了开发人员构建的模具。 
- 许多大型 monorepos（Meta 的内部构建、Google 的 Bazel-on-Linux、多个游戏引擎）都使用模具。 
- Alpine、Arch、Debian、Ubuntu、Fedora 和 openSUSE 所有软件包模型。 
- Linux 内核构建系统可以使用模型（并且经常用于开发人员构建）。 

Mold 已有效取代 ld.gold（在 2025 年 2 月的 binutils 2.44 中已弃用）作为推荐的快速 Linux 链接器。 看`04_gnu_ld_and_gold.md`。 

Ueyama 经常引用的基准测试 (https://github.com/rui314/mold) 显示，在 Chromium 级链接上，mold 比 LLD 快约 4 倍，比 ld.gold 快 18 倍，比 ld.bfd 快 31 倍。 

## §5 Mochi 的工程成本

 - 许可证：MIT，没问题。 
- 二进制大小：大约 6 到 12 MB 静态； 比 LLD 小，因为它只处理一种格式。 
- 交叉编译：可以从非Linux主机调用mold（二进制文件在MSYS下的macOS和Windows上构建），但它只发出ELF。 因此，mold 解决了“快速 ELF 链接”问题，但对我们的 Windows 或 macOS 目标没有任何作用。 
- Cgo：不需要。 标准`os/exec`调用。 
- 积极的维护：一位主要作者（Ueyama）加上一个贡献者社区。 这是一个关键风险：如果上山停止工作，项目的速度就会急剧减慢。 总线系数类似于 musl libc（也是 Rich-Felker 驱动的）。 
- 构建成本：需要 C++20 加 CMake。 发行版发布二进制文件。 

Mochi 的霉菌特别闪耀的地方是：开发者链接时间。 如果 Mochi 编译的本机二进制文件很大（整个 VM3 静态链接加上 Mochi 标准库），则增量链接正是 Mold 发挥作用的地方。 

## §6 Mochi 适配说明

 当在构建主机上检测到时，mold 是作为 Mochi 的 Linux 目标的默认 ELF 链接器的正确选择。 具体图案：

 1.`tools/lld`（或者一个新的`tools/linkers`包）按顺序探测可用的链接器：`mold`->`ld.lld`-> 系统`ld`。 缓存每个构建会话的选择。 
2. 探测器位于现有的`tools/cosmo/cosmo.go`先例。 
3. 麻糬`compiler3/emit/obj`写入 ELF 可重定位； 模具可以解决这些问题。 
4. 我们不会在 Mochi tarball 内运送霉菌。 我们需要在 Linux 上安装系统，将其记录在`INSTALL.md`，然后优雅地回落到`ld.lld`（我们在 Linux 上捆绑 LLD 作为较小的全格式默认值）。 
5. 在针对 Linux 的非 Linux 主机上，我们使用`ld.lld`因为 Mold 的跨操作系统故事（在 macOS 上运行 Mold 二进制文件）没有得到很好的支持。 

## §7 MEP-42 的开放问题

 - 我们是否依赖模具的存在（更快的开发人员体验，更多的工具假设）或自动检测（更便携，默认速度更慢）？ 
- 总线因素缓解：项目单一维护者退出的风险是否可以接受？ LLD 有更广泛的池。 
- 第二阶段问题：当“出售”或继任者成熟时，我们是否会重新审视 Mach-O？ 可能不会，因为苹果自己的 ld 在现代硬件上已经很快了。 
- 我们经营模具吗`--icf=safe`和`--gc-sections`默认尺寸？ 

资料来源：
 - [GitHub 上的模具](https://github.com/rui314/mold)
 - [Mold 2.0 发布，从 AGPL 转移到 MIT (Phoronix)](https://www.phoronix.com/news/Mold-2.0-Linker)
 - [Mold 2.31 版本覆盖](https://www.phoronix.com/forums/forum/software/programming-compilers/1461609-mold-2-31-now-~10-faster-when-linking-very-large-debug-info-enabled-binaries)
 - [上山锐模具2.41.0公告](https://x.com/rui314/status/2043672282695090291)
 - [模具设计幻灯片](https://easybuild.io/tech-talks/006_mold_slides.pdf)
