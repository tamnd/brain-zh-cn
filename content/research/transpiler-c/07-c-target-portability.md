---
title: "C 目标和可移植性"
description: "C 目标本身：使用的 C23 功能、编译器矩阵（clang、gcc、msvc、zig cc、cosmocc、tcc）、1/2/3 层架构和操作系统、每个架构的 ABI、libc 矩阵、消毒剂、可重复性、强化、发出的 C 风格指南。"
tags: ["c-target", "research", "mep-45"]
weight: 7
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 07，C 目标和可移植性

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

本注释涵盖了转译器的*输出端*。 什么味道的
 我们发出 C，编译器必须接受它，哪些架构和操作系统
 获取二进制工件、默认情况下的强化以及什么风格
 生成的代码遵循规则，以便审阅者（或类似的工具`clang-tidy`）看到一致的输出。 

## 1.C标准

 目标：**C23 (ISO/IEC 9899:2024)**，完全回退到 C17 (ISO/IEC
 9899:2018) 当目标编译器太旧时。 硬地板是C11。 

理由：

 - C23 是第一个 ISO C`nullptr`,`constexpr`,`typeof`,`[[attributes]]`,`_BitInt(N)`， 这`<stdckdint.h>`检查算术
 标头，`<stdbit.h>`位操作标头，`#embed`，和一个
 明确的二进制补码指令。 这些地图中的每一张都指向
 转译器想要发出的东西：
 -`nullptr`-> 明显的字面意思`?T`降低。 
-`constexpr`-> 发出编译时常量`let x: int = 42`在
 文件范围无`static const`恶作剧。 
-`typeof`-> 宏`mochi_swap(a, b)`和通用助手
 没有`_Generic`选择。 
-`[[fallthrough]]`,`[[maybe_unused]]`,`[[nodiscard]]`-> 发出
 干净地没有特定于编译器的编译指示。 
-`_BitInt(N)`-> 未来的任意精度整数故事。 
-`<stdckdint.h>` `ckd_add/sub/mul`-> 整数溢出检查
 没有自行开发的内部函数的调试模式。 
-`<stdbit.h>` `stdc_count_ones`等 -> 没有编译器的位操作
 内在函数。 
-`#embed`-> 一种简单的方式来烘焙标准库`.mochi`源到二进制文件中。 
- 二进制补码保证 -> 我们可以依赖位级整数
 没有每个平台条件的语义。 

C17 后备按顺序使用： 特定于编译器的等效项
 （`__typeof__`,`__attribute__`,`__builtin_*`），然后本土化
 内在的`mochi/core/compat.h`。 转译器选择地板
 基于检测到的编译器，而不是用户（因此用户得到
 编译器可以采取的最佳输出）。 

## 2. 编译器矩阵

 | 编译器| 版本落地| C23 状态 (2026) | 笔记|
 |--------|----------------|---|---|
 | 叮当| 18.0 | 大多数C23在`-std=c23`。 缺失：满`#embed`在一些 18.x 中； 19岁以上完成 | 默认驱动程序`mochi build`; 叮当是什么`zig cc`船舶。 |
 | 海湾合作委员会 | 14.0 | 大多数C23在`-std=c23`。`#embed`从 15 开始。 到 2026 年，大多数 Linux 发行版上都会默认设置。 
| 微软 | 19.40（VS 2022 17.10）| 部分的。`nullptr`,`constexpr`，属性大多在那里。`_BitInt`不。 | 我们编译通过`clang-cl`在 Windows 上支持的配置中；`cl.exe`直接是尽力而为。 |
 | 之字抄送 | 0.16 | 0.16 无论捆绑的 clang 有什么； 0.16 代表 clang 19+。 | 我们使用的交叉编译驱动。 |
 | 宇宙CC | 4.x | 捆绑 clang 或 gcc； 无论贾斯汀运送什么。 | 用于 APE 构建。 |
 | TCCC | 暴徒| C11+扩展； 没有C23。 |`--ffast-build`后备`mochi run`风格的快速迭代。 不适合发布。 |
 | 奇比克、cproc | 各种| C11 基线 | 参考目标以保持生成的 C *不聪明*。 |

 具体来说：如果生成的 C 在 `gcc -std=c17 -Wall -Wextra 下编译
 -W迂腐的` it must also compile under `铿锵-std = c23` and `之字形CC
 -std=c23`。 CI 矩阵将这一点融入其中。 

## 3. 架构和操作系统

 ### 第 1 层（每个 PR 都有门控）

 -`x86_64-linux-gnu`（glibc），`x86_64-linux-musl`-`aarch64-linux-gnu`,`aarch64-linux-musl`-`aarch64-darwin`（Apple 芯片上的 macOS 14+）
 -`x86_64-darwin`（macOS 13+；2026 年仍然存在一段时间）
 -`x86_64-windows-msvc`(clang-cl),`x86_64-windows-gnu`（mingw 通过 Zig
 抄送）
 -`wasm32-wasi`（WASI 0.2）

 ### 第 2 级（每晚）

 -`aarch64-windows-msvc`-`riscv64-linux-gnu`-`armv7-linux-gnueabihf`-`x86_64-freebsd`,`x86_64-openbsd`,`x86_64-netbsd`-`wasm32-emscripten`（浏览器游乐场）

 ### 第 3 层（尽力而为，无门）

 -`aarch64-android`,`x86_64-android`-`aarch64-ios`,`aarch64-ios-sim`-`loongarch64-linux-gnu`-`s390x-linux-gnu`,`powerpc64le-linux-gnu`## 4. ABI 和调用约定

 转译器发出*标准系统 V*、*AAPCS64*、*Windows x64* 或
 *RISC-V LP64D* 取决于目标，通过使用系统 C
 编译器。 我们不选择自定义调用约定。 闭包指针
 遵循主机指针宽度。 

对于可变参数类型的内部助手，我们从不使用 C 可变参数（`...`）
 因为苹果芯片上的 AAPCS64 令人惊讶（可变参数继续
 堆栈中，而不是寄存器中）。 相反，我们发出显式重载或
 将 args 包装在结构中。 

### 指针宽度`mochi_int`总是`int64_t`无论主机指针宽度如何。`mochi_uint`是`uint64_t`。 我们不使用`intptr_t`语义为
 语言整数。 指针保持不透明。 

### 字节顺序

 我们假设 BG 语料库字节相等装置采用小端字节序； 上
 big-endian 的目标是 JSON 和二进制文件上的运行时字节交换
 夹具比较。 codegen 不会生成特定于字节序的代码。 

### 对齐

 记录与最大字段的自然对齐方式对齐。`mochi_list__T`数据缓冲区对齐到 16 字节（SIMD 友好，适合 cwisstable
 合同）。 

## 5.libc 矩阵

 | 库 | 属性 | 笔记|
 |------|------------|---|
 | glibc 2.38+ | 完整的 POSIX、GNU 扩展 | Linux 桌面和服务器默认。 |
 | 穆斯勒 1.2.5+ | 小型、防静电 | 高山，嵌入式； 缺少一些 GNU 位。 |
 | 仿生| 安卓 | 不同的 sigaction、dlfcn 怪癖。 |
 | 苹果libSystem | macOS | 可变 ABI 怪癖； 主要是 POSIX。 |
 | ucrt / 通用 C 运行时 | 窗户| clang-cl + ucrt 是我们的路径。 |
 | WASI 库 | 瓦西-libc | 大致呈 POSIX 形状； 没有信号，没有分叉。 |
 | 世界性的 libc | Justine 的便携式 libc | 主要兼容 POSIX。 |

 运行时的可移植性垫片`mochi/core/sys.h`平滑：

 -`clock_gettime`与`mach_absolute_time`与`QueryPerformanceCounter`。 
-`pthread_*`与 Windows 线程（通过薄包装器；我们不使用
 C11 线程，因为 MSVC ucrt 不完整）。 
-`mmap`与`VirtualAlloc`。 
-`dlopen`/`dlsym`与`LoadLibraryW`/`GetProcAddress`。 
- 文件路径处理：UTF-8 输入，运行时扩展至 UTF-16
 窗户。 

## 6. 消毒剂和动态检查

 | 消毒剂| 编译器| 使用|
 |------------|----------|---|
 | 地址消毒剂 | 铿锵、gcc、msvc | CI 矩阵中的强制 |
 | 未定义行为消毒剂 | 铿锵，海湾合作委员会| 强制的; 捕获有符号溢出、OOB、对齐|
 | 线程消毒剂 | 铿锵，海湾合作委员会| 每晚，带有调度压力装置|
 | 内存消毒剂 | 叮当| 每晚，发现 uninit 读取 |
 | 泄漏消毒剂 | 铿锵，海湾合作委员会| 强制的; 排除 BDWGC 错误保留阈值下的运行时泄漏
 | 控制流完整性 | 叮当|`--secure`仅限个人资料 |
 | 安全堆栈 | 叮当|`--secure`仅限个人资料 |
 | ShadowCallStack | 叮当| 仅限 aarch64 |

 转译器的输出是*消毒友好的*：没有指针
 跨数组边界的算术，没有`union`跨结构双关语
 边界，没有丢失精度的隐式整数转换（
 codegen 总是发出显式转换），没有`memcpy`重叠的
 范围（代码生成器使用`memmove`当可以重叠时）。 

## 7. 再现性

 -`SOURCE_DATE_EPOCH`自始至终都受到尊重：代码生成器从未嵌入`__DATE__`/`__TIME__`; 构建驱动程序通过`-D__DATE__=\"redacted\"` `-D__TIME__=\"redacted\"`。 
-`-ffile-prefix-map=⟦PROTECT_1⟧PWD=.`剥离绝对
 路径。 
- 静态链接除 libc 之外的所有内容； libc 本身是唯一的
 每个系统都有不同的部分。 
- 代码生成器通过排序的 MIR 标识符对函数和全局变量进行排序，
 不是按哈希映射迭代顺序。 
- 构建驱动程序在传递给 C 编译器之前对源文件进行排序
 保留`-flto`缓存命中稳定。 
- 样本摘要：我们发布生成的二进制文件的 SHA-256
 对于每个版本的每个 1 级目标。 

## 8. 强化默认值

 -`-fstack-protector-strong`-`-D_FORTIFY_SOURCE=3`（glibc 2.34+；回退到`2`较旧）
 -`-fPIE`对于可执行文件，`-fPIC`对于共享库
 -`-Wl,-z,relro,-z,now`在Linux上
 -`-Wl,--icf=safe`用于死代码合并（clang/gold/lld）
 -`/guard:cf`在MSVC上
 -`-Wl,-pie`,`-Wl,--dynamicbase`,`-Wl,--nxcompat`在 Windows 上
 -`-fcf-protection=full`支持 x86 CET；`-mbranch-protection=standard`在 aarch64 上（PAC + BTI）
 - 将调试信息剥离到`.dSYM`/`.debug`边车； 主要二进制文件
 体积小且稳定。 

简介：

 -`--debug`：已使用消毒剂，无 LTO，`-O0 -g3`，断言。 
-`--dev`（默认）：UBSan 开启，`-O1 -g`，断言。 
-`--release`：LTO 开启，`-O2`，断言关闭，调试信息到 sidecar。 
-`--secure`：发布+CFI+SafeStack+堆隔离
 （mimalloc-secure 或 scudo）。 
-`--small`:`-Os`，无 LTO，积极剥离（信息亭/嵌入式）。 

## 9. 发出的 C 风格指南

 生成的 C 应该是“人类可读的”。 规则：

 1. 两个空格缩进。 没有标签。 （LLVM风格，更容易区分。）
 2. 每行一个声明。`int x = 1; int y = 2;`是两条线。 
3. 时刻保持警惕`if`/`else`/`for`/`while`，包括单stmt。 
4.`goto`仅适用于清理级联模式（`goto err_close;`）。 
5. 没有宏，除了`mochi/core/*.h`运行时标头。 生成的代码
 使用内联函数。 
6. 否`static inline`在`.c`文件； 仅在标题中。 
7. 每个函数都有 Mochi 源代码的领先源代码注释
 跨度：`// mochi: foo.mochi:42:1-46:1 fn add`。 
8.`#line`每个发出的语句上的指令，以便 gdb 的`list`显示 Mochi 源。 
9. 根据注释 05 §3 进行标识符修改； 没有两个发出的标识符
 碰撞。 
10. 禁止保留标识符重用：从不`_Foo`， 绝不`__bar`,从不
 实现的命名空间中的标识符。 
11. 每个生成的第一行`.c`文件是：```c
    /* Generated by mochi {version} for target {triple}.
       Do not edit. */
    #include "mochi/core.h"
    #include "{module}.h"
    ```12.割台护罩的使用`MOCHI__{pkg}__{module}__H_`形式。 
13. 没有三字母，没有二字母，没有`<iso646.h>`-样式标识符。 
14. 无 K&R 声明。 仅 ANSI 原型。 
15. 整数文字带有正确的后缀：`42L`,`42LL`,`42U`,`42ULL`根据需要； 永远不要依赖 default-int 规则。 

## 10. 诊断

 C 编译器的诊断“几乎从来不是”用户想要的
 瞧。 设计的两半：

 - 转译器首先运行自己的类型检查器； 几乎所有错误
 那里有适当的麻糬跨度和良好的信息。 
- 对于逃逸的错误（罕见：宏扩展、仅头文件库
 冲突、链接器错误），构建驱动程序对 C 进行后处理
 编译器的输出并将 file:line refs 重写回 Mochi spans
 使用代码生成时生成的侧图。 

驱动程序还消除了包含级联噪声（“在文件中包含
 from ... In file include from ...`) 到一行中。 灵感来自
 Rust 的诊断用户体验。 

## 11. 每个目标的测试门

 对于第 1 层，每个 PR 运行：

 1.构建运行时+合并`libmochi.a`在每个编译器下。 
2. 构建下面的每个装置`tests/cross-aot/bg/<target>/`。 
3. 在主机可以运行的每个 Tier-1 目标下运行每个二进制文件
 它（`qemu-user-static`用于 Linux CI 上的跨架构）。 
4. 字节相等的标准输出与虚拟机记录的比较`expect`文件。 
5. Sanitiser 传递精选的子集（完整的语料库很重）。 
6. 将生成的 C 与之前的版本提交进行比较； 大
 对相同来源的回归标记为供审查。 

## 12. 向环境保护部机构提出的开放性问题

 1.是否需要C23或接受C17后备作为支持
 永远。 支持 C17 的成本是每个功能的兼容垫片。 
2. MSVC direct（不通过 clang-cl）是第 1 层还是第 2 层。 
3、是否`wasm32-wasi`获得与原生或更苗条相同的测试门
 一个（无 fork/exec）。 
4. 如何积极地应用硬化`--release`轮廓;
 堆栈金丝雀会消耗吞吐量。 
5. 是否`--secure`profile 是一个 CI 门（目前不是）。 

这些需要欧洲议会议员的决议。
