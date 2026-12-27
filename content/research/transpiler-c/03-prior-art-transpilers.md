---
title: "现有技术的转译器"
description: "对发出 C 或行为类似于 C 目标系统的转译器和 AOT 编译器的调查：Nim、Crystal、Vala、OCaml、Roc、Koka、MLton、Cosmopolitan、zig cc、Cython、ATS、Soufflé。 十二个精华课程。"
tags: ["c-target", "research", "mep-45"]
weight: 3
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 03，现有技术：语言 → C 编译 (2024–2026)

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 
方法：由委托代理人进行结构化网络研究； 逐字报告
 下面保留了少量的部分锚点编辑。 

该报告是对环境保护部机构“理由”和
 “现有技术”部分。 脚下的参考文献是权威来源
 列表。 

---

 # 调查：将高级语言编译为 C 的最新技术 (2024-2026)

 这项调查涵盖了生产转译器、研究编译器以及与 2026 年设计 Mochi-to-C 转译器相关的开创性/最新论文。它由*系统*（第 1-11 节）和*技术*（第 12-21 节）构成，最后以一组精炼的设计课程（第 22 节）作为结尾。 

## 1. Nim 及其 C 后端

 Nim 历来使用 C 和 C++ 作为其主要后端； Nim 2.x 中的 ARC/ORC 是默认内存模型（Nim 博客 2020，“ARC/ORC 简介”）。 经典管道位于`injectdestructors.nim`,`lambdalifting.nim`,`closureiters.nim`， 和`transf.nim`。 ARC注入`=destroy`,`=copy`,`=sink`通过每个范围拥有的临时表加上数据流上次读取分析进行挂钩； 当最后读取变量时，编译器将其重写为`=sink`并在作用域退出时跳过析构函数。 通过将 lambda 提升为显式，可以消除闭包`(env*, fn*)`成对； 迭代器被转换为`closureiters`进入可恢复状态机（一个 switch-on-resume-PC 关闭环境，类似于 C# 迭代器）。 可以通过三种方式降低异常情况（`setjmp`,`cpp`， 或者`--exceptions:goto`）； goto 模式产生仅 ANSI-C 的输出，其中每个可能抛出的调用都会设置一个线程本地错误标志并跳转到生成的调度标签，这是大多数交叉编译用户所选择的。 

2024-2026 架构是一个名为 **Nimony** 的干净重写，围绕 **NIF**（Nim 中间格式）及其 C 形方言 **NIFC**（nim-lang/RFCs #556，“Nim 路线图 2025”；nim-lang/nifspec）组织。 NIF 本质上是具有单独标记和标识符命名空间的 S 表达式，旨在成为磁盘上模块格式和编译器阶段之间的通用语言。 Lowering（“Gear 2”）按顺序执行十一次显式传递：解析、sem1（查找/类型）、sem2（效果推断）、迭代器内联、lambda 提升、deref 注入、dup 注入、控制流表达式降低、析构函数注入、内置映射、异常转换； 只有这样“Gear 3”才会生成 NIFC。 关键的教训是旧的整体`ccg*`生成器遇到了复杂性的障碍（问题＃21579，＃23897显示了之间痛苦的相互作用`--exceptions:goto`、ARC 和 C++ goto-past-initialiser 规则），并且团队明确决定在接触 C* 之前*将所有内容脱糖到低级 Nim 中。 

具体代码形状：每个 Nim 过程都会发出一个平面 C 函数，其局部变量都位于顶部，具有结构化的`if/while/goto`用于控制流量。 闭包环境是堆分配的`tyObject_envXX`其字段是捕获的局部变量的结构体； 引用计数类型使用隐藏头字来保存计数加上类型信息指针（`TNimType*`）。 泛型被急切地单态化，当许多类型参数满足 ARC 的每类型钩子生成时，这会导致编译时爆炸。 

## 2.水晶

 Crystal 仅支持 LLVM，没有 C 文本后端，但其代码生成 *IR 形状* 具有指导意义。 编译器发出 LLVM IR，将每个引用类型视为标记指针，并在 Crystal 的整个程序类型推断缩小联合类型后将方法分派实现为内联虚拟调用序列。 内存由作为运行时库链接的 **bdwgc** (Boehm-Demers-Weiser) 管理（`src/gc/boehm.cr`），这避免了需要`@llvm.gcroot`/堆栈映射。 分配分为`GC_malloc`（可能包含指针）和`GC_malloc_atomic`（无指针，例如`String`有效负载，`Bytes`），利用 Boehm 的原子块优化来避免扫描。 终结者路线经过`GC_register_finalizer_ignore_self`。 

一个持续的痛点是多线程：8.2.0 之前的 Boehm 版本需要上游补丁，并且 Boehm“不保证扫描线程本地存储”（问题跟踪器），因此 Crystal *也*将任何指向 TLS 的指针存储在线程的堆栈上。 自第 5271 期（2017 年）以来一直在讨论迁移到 **Immix**，但由于缺乏 LLVM 级安全点以及保守扫描必须被精确的堆栈映射（一项重大投资）取代这一事实而受阻。 *transpiler* 风格编译器的教训是，Boehm 为一个库链接提供 80% 的 GC，并且当您控制类型系统时，“原子分配与非原子分配”区别是一种廉价、高影响力的优化。 

## 3.瓦拉

 Vala 是典型的“转译为可读的 C”成功故事（`valac`手册页、Vala 常见问题解答、维基百科）。 它针对 GLib/GObject； 类成为`GTypeInstance`生成的子类型`_class_init`,`_instance_init`,`_get_type`功能； 属性变成`g_param_spec_*`加上生成的 getter/setter； 信号是`g_signal_new`调用加上生成的封送拆收器，因此 Vala`signal foo (int x)`行变成一个 C 宏注册和一个存根`foo_emit`包装纸。 内存使用GObject引用计数；`weak`注释变成原始指针，Vala插入`g_object_ref`/`g_object_unref`通过简单的作用域分析沿着所有路径（Vala 的分析确实不如 Nim 的精确，因此常见问题解答注释“Vala 在比大多数基于 GObject/C 的应用程序更多的地方使用引用计数”）。 

两个轮廓旋钮很重要：`gobject`（默认值，取决于 libgobject）和`posix`（没有 GLib，没有运行时类型，对于微控制器和最小容器很有用）。 跨语言互操作本质上是免费的，因为每个 Vala 类*都是*一个 GObject； GObject-Introspection 元数据会自动发出。 ABI 稳定性要求`--abi-stability`强制公共成员按源顺序排列。 回顾性的教训：搭载“现有”对象系统（Vala 中的 GObject）节省了多年的设计工作，但将语言锁定在 GLib 的世界观中。 不希望锁定的 Mochi-to-C 编译器必须发明自己的最小运行时，请参阅第 15 节。 

## 4. OCaml 和多核

 OCaml 的主要后端是`ocamlopt`本地化，而不是 C；`ocamlc`产生字节码。 2021-2026 年的头条工作是多核 OCaml（Sivaramakrishnan 等人，PLDI 2021，“在 OCaml 上改造效果处理程序”；arXiv：2104.00250），它对效果处理程序进行了三个硬性要求的改造：(R1) 向后兼容性、(R2) DWARF/调试器兼容性和 (R3) 数百万个实时延续。 该实现使用*分段光纤堆栈*，其中每个处理程序帧包含一个`handler_info`指向其父纤维的结构加上三个闭包（值、exn、效果情况）。 上下文块发出 DWARF 回调，因此展开器透明地缝合父纤维。 基准测试结果（非效果代码的平均开销为 1%）为“无遗憾的效果”设定了标准。 

OCaml 5.0 于 2022 年发布； 5.2（2024年5月）恢复了POWER64并添加了ThreadSanitizer； 5.3（2025 年 1 月）为深度效果处理程序添加了“专用语法”（Leo White、Tom Kelly 等人）。 2024 年 **Oxidizing OCaml with Modal Memory Management** 论文（Lorenzen、White、Dolan、Eisenberg、Lindley、ICFP 2024、PACMPL 8/ICFP/253）引入了三个轴上的“模式”：亲和性、唯一性、局部性，以及向后兼容的推理； 字段级模式、区域（函数或循环体是一个区域）以及`exclave`构造逃逸，启用堆栈分配的闭包和不可变结构的就地更新，而无需`unsafe`。 与尾部调用的交互是微妙的部分：区域必须在尾部跳转之前关闭，因此该区域中的局部变量不能作为尾部调用参数传递。 **OCaml 也是第一个针对 WASM-GC 扩展的工业级语言** (ocaml.org/releases)。 

## 5.洛克

 Roc 通过 LLVM 进行编译，但其设计说明是平台/主机分割和引用计数省略方面被引用最多的现代参考。 **平台**（Roc 应用程序嵌入其中）提供*所有* I/O 原语，`Stdout.line`生活在平台中，而不是生活在`std`。 Roc 运行时导出一个微小的 C ABI 表面（`roc__mainForHost_1_exposed_generic`， ETC。）; 平台可以用 Zig、Rust、Swift 或 C 编写，并链接 Roc 编译的应用程序对象。这正是 Mochi-to-C 转译器应考虑的“两层编译”模型：将应用程序作为`.o`使用固定的 C ABI，让主机写入`int main()`。 

Roc 使用 Perceus（参见第 13 节）进行引用计数消除以及 **Morphic** 突变分析，以发现持久数据结构的就地更新 (roc-lang.org/fast)。 闭包编译为`{void* fn; void* env}`胖指针（rwx.com/blog/how-roc-compiles-closures），但当整个程序分析可以枚举闭包值时，编译器会积极地将它们转换为“已知函数集上的标记联合”，从而消除间接调用。 去功能化是既定的长期目标（到 2025 年仍存在差距）。 2024 年乌得勒支论文“Roc 中的参考计数与重用”形式化了 Roc 的 λ1n 演算变体。 

## 6. Cone、Koka、Lean 4、Eff

 **Koka**（Daan Leijen，微软研究院）是最相关的研究单一系统。 它使用编译器引导的引用计数直接编译为可移植 C99，*无 GC，无运行时系统*（Perceus；Reinking、Xie、de Moura、Leijen、PLDI 2021，杰出论文；doi 10.1145/3453483.3454032）。 效果通过 Schuster、Brachthäuser 等人的“以能力传递风格编译效果处理程序”（ICFP 2020，doi 10.1145/3408975）和 Xie & Leijen 的“效果处理程序的通用证据传递”（ICFP 2021，doi 10.1145/3473576）中的行进行编译，其中作用域中的每个处理程序都作为 *证据向量*和`yield`-冒泡展开到匹配的处理程序框架。 C 库`libhandler`(github.com/koka-lang/libhandler) 使用与可移植 C99 库实现相同的方案`setjmp`/便携式堆栈复制。 

Koka 研究线到 2024 年堆栈：帧限制重用（Lorenzen & Leijen，PACMPL 6/ICFP 2022，doi 10.1145/3547634）具有有限额外内存健全性的广义重用分析； **FP² 完全就地函数式编程**（Lorenzen、Leijen、Swierstra、ICFP 2023、PACMPL 7/ICFP/198）介绍了`fip`关键字和带有未装箱元组、借用参数的 λfip 演算，以及当 args 唯一时 FIP 函数在常量堆栈和零分配中运行的证明。 Koka 二叉树基准测试比 C++ 快了约 20%，这主要归功于 TRMC（尾递归模缺点）以及 8 字节与 C++ 的 16 字节对齐。 

**Lean 4**（de Moura & Ullrich 2021，CADE）同时提供 C 和 LLVM 后端。 管道是精益 → LCNF（A-范式，Flanagan 1993；带有连接点插入 à la Maurer 2017）→ IR（显式`inc`/`dec`/`reuse`/`isShared`) → C 或 LLVM (`EmitC.lean`,`EmitLLVM.lean`）。 Perceus是在IR层实现的； 编译器标记参数`borrowed`消除引用计数流量并通过以下方式检测破坏性更新机会`isShared`。 线程使用符号位标记计数：正 = 不同步（线程本地），负 = 原子（共享）； 一旦一个块被共享，它就永远不会回去。 

**Eff** (Bauer & Pretnar) 和优化 Eff 编译器（Karachalias、Pretnar 等人，PACMPL 5/ICFP 2021，doi 10.1145/3485479）使用类型和效果定向重写将 Eff 编译为 OCaml，从而大大减少处理程序应用程序，然后擦除效果信息并发出“严格”OCaml。 “Eff Directly in OCaml”（Kiselyov & Sivaramakrishnan，arXiv:1812.11664）改为使用分隔延续或多核 OCaml 的本机效果*嵌入* Eff。 

**Cone**（Jonathan Goodwin；github.com/jondgoodwin/cone）以 LLVM 为目标，但它的设计、*渐进式*内存管理混合了单一所有者、引用计数、跟踪、生命周期绑定和同一程序中的竞技场策略，加上无锁/锁定共享权限，是 Mochi 可以公开的有用菜单。 Cone 是研究级的，不是生产级的，但设计说明最清楚地表达了“让每个分配选择其策略”。 

POPL/PLDI 2024-2025 效果处理程序进展：**合理处理线性**（POPL 2024）通过*控制流线性*将线性类型与多镜头处理程序结合起来； **影响** (POPL 2025) 在延续上使用仿射类型，以便编译器知道哪些优化是合理的； **处理选择 Monad** (PLDI 2025) 具有选择延续的扩展处理程序； “跟踪效果和处理程序的 JIT”（Gaißert、Bolz-Tereick、Brachthäuser、OOPSLA2 2025）是第一个以 JIT 为中心的工作。 可操作的要点：跟踪类型系统中的连续线性性在代码质量方面是值得的。 

## 7. 野兔、吉格、奥丁

 这些是 C 替代系统语言，而不是针对 C 的转译器，但它们教授可移植性课程。 **Zig** 捆绑了约 97 个 libcs​​（约 130 MiB 未压缩）的 LLVM + Clang + 标头并公开`zig cc`作为交钥匙交叉编译器（ziglang.org/learn/overview）。 其编译时评估（`comptime`）模拟目标体系结构，这与转译器在编译时折叠特定于目标的内在函数的技巧相同。 **Hare** 使用 **QBE** 作为其后端（小到足以装在软盘上），教训是，如果您接受优化命中，则不需要 LLVM； QBE 可在几天内完成审核。 **Odin**没有方法，导致C风格`parser_parse_statement(Parser *p)`前缀功能代码； 这是避免方法分派和参数 *for* 在 Mochi 中保留方法语法（甚至在 C 生成层）的成本。 

这三者的共同设计原则：没有隐藏的控制流，没有隐藏的分配，作为参数传递的显式分配器。 Zig 的“comptime 模拟目标”加上“无预处理器/无宏”是最清晰的演示，表明您无需文本黑客即可拥有丰富的元编程。 

## 8. 米尔顿

 MLton (mlton.org) 是规范的全程序 SML 编译器，也是 **defunctorize → monomorphise → defunctionize** 管道的经典参考。 解函子化在每个应用程序中复制每个函子并重命名变量以消除结构。 单态化在每次实例化时都会复制每个多态类型/函数。 去功能化（Reynolds 1972）用自由变量的标记记录以及在标签上调度的顶级应用函数来取代高阶函数。 输出IR是简单类型的一阶SSA； 本地后端和 C 后端都存在。 

报告的代码大小爆炸是有限的，根据经验，在 MLton 中最大约为 30%。 最近的工作（Lambda Set Specialization，Brandon 等人）扩展了去功能化，以解除对函数值如何使用的限制，将其重新塑造为多态函数流类型系统上的类型单态化； 评估针对 MLton、OCaml 和 Morphic。 Mochi 的含义：如果您接受整个程序编译，则整个程序去功能化是 LLVM 式多态优化的可靠的、“可由小团队实现”的替代方案。 

## 9. 大都会 libc

 Cosmopolitan (jart/cosmopolitan; ape/specation.md; justine.lol/cosmopolitan/) 重新配置 GCC/Clang 来发出 **APE**，一种 ELF、Mach-O、PE 和可启动磁盘映像的多语言，其中魔术字节在所有模式下都是有效的 x86 指令。 然后，单个二进制文件可以在 x86-64 上的 Linux、macOS、Windows、FreeBSD、OpenBSD、NetBSD 和 BIOS 上运行； 最近添加了 macOS arm64。 **这`cosmocc`包装器** (tool/cosmocc/) 本质上是`gcc`使用不同的链接描述文件和`cosmopolitan.a`。 这`apelink`该工具将多个本机二进制文件和小型 APE 加载程序编织到自解压 shell 脚本标头中，以便每个平台在首次运行时提取并重新执行正确的二进制文件。 从 v3.5.8（2024 年中）开始，hello-world 字节在所有平台上都是字节相同的，*这就是可重复性的胜利*。 

主要限制：不跨平台`dlopen`（DLL+DYLIB+SO ABI 不能多语言），在诸如`llamafile`通过手动加载特定于平台的二进制文件，然后使用操作系统自己的二进制文件`dlopen`。 对于 Mochi：如果您发出 ANSI C99 并链接`cosmocc`，您可以免费获得*单个二进制*工件，每行具有非凡的价值。 

## 10.emscripten 和 wasi-libc

 Emscripten (emscripten.org) 是带有模拟 POSIX 层的 LLVM-clang-to-WASM。 2019 年切换到上游 LLVM Wasm 后端 (Emscripten 1.39) 删除了 fastcomp。 两种输出模式：标准（`.wasm + .js`胶水，取决于 Emscripten 的 JS 运行时`longjmp`、C++ 异常、时间、控制台、WebGL）和`STANDALONE_WASM`（无 JS，使用 WASI API，可在 Wasmer/Wasmtime/WAVM 中运行）。 **wasi-libc** 是替代方案，带有 WASI 系统调用的纯 musl 派生 libc，可直接使用`clang --target=wasm32-wasi --sysroot=$WASI_SYSROOT`。 

2024-2025 年 WASI 生态系统经历了一次重大迭代：**WASI Preview 2 / 0.2**（字节码联盟，2024 年初）添加了组件模型和“世界”（`wasi-cli`,`wasi-sockets`,`wasi-clocks`,`wasi-random`）； **WASI 0.3 / Preview 3** 预计于 2025 年发布，通过组件模型提供本机异步 I/O（eunomia.dev WASI 状态，2025 年 2 月）。 Wasmtime 是第一个完全支持 WASI 0.2 的运行时。 线程仍然是实验性的（`wasi-threads`提议; 不在 Preview 2 主流中）。 对于 Mochi-to-C-to-WASM，最干净的路径是发出 ANSI C，没有外来的 libc 依赖项，并让`clang --target=wasm32-wasi`处理剩下的事情。 

## 11.虎甲虫，包子，`zig cc`在实践中`zig cc`现在作为便携式交叉编译器已成为主流。 **虎甲虫**用途`zig cc`用于 Windows 和 Linux 上的 Go 客户端库 CI (tigerbeetle/src/clients/go/ci.zig)，因为`gcc`在 Windows 上不可用。 **Bun** 很大程度上构建在 Zig + WebKit 之上。 **Uber** 使用 Zig 作为其 Go monorepo 的交叉编译器（Jakštys 博客）。 2024 年 7 月指南 (jcbhmr.com) 介绍 CMake +`zig cc`交叉编译； 一个小`zig-ar`需要包装器，因为 CMake 的`CMAKE_AR`不接受带参数的命令。 

可重复性角度：reproducible-builds.org 报告到 2024 年（3 月、9 月、10 月）记录工具链密封性的增益； 2024 年 9 月的 Android D8 错误（“DEX 输出取决于核心数量”）对 Mochi 来说是一个警示，除非强制排序，否则构建中的“任何”并行性都可能会损害可重复性。`cosmocc`和`zig cc`一起覆盖整个矩阵：`zig cc`对于跨拱门，`cosmocc`对于单二进制多操作系统，两者都是确定性的。 **2026 Mochi-to-C 转译器应瞄准`clang -std=c99 -pedantic`作为规范编译器并验证`zig cc`和`cosmocc`作为可移植性预言机。**

 ## 12. C 中的保守 GC：bdwgc 和新增功能

 bdwgc (github.com/bdwgc/bdwgc) 的发布时间为 2010 年 2 月 8 日（2025 年 10 月）。 核心算法，堆上的标记-扫描，堆栈和寄存器上的保守指针识别，十年来没有改变，但增量和分代模式（在虚拟机支持下）加上预取策略做了有意义的工作。 支持多线程有两个注意事项：完整的信号安全性需要每个系统调用两次`malloc`（通常不可接受，默认关闭），并且 **不扫描 TLS**，指针位于`pthread_getspecific`必须复制到线程堆栈上。 CMake 是跨平台构建路径（`cmake.md`）。 

实践经验（jank Clojure 方言，HN 评论 2024）：“集成起来非常简单，而且速度快得惊人……MPS、MMTk 等在开发工作中是天壤之别。” 对于 Mochi-to-C 转译器，演算如下： bdwgc 在一个链接线路中为您提供一个工作内存管理器； 与精确/分代相比，您的吞吐量约为 10-30%，并且会损失移动/压缩； 保持 ANSI-C 的可移植性。 

## 13. 精确的引用计数：Perceus 和后继者

 **Perceus** (Reinking, Xie, de Moura, Leijen, PLDI 2021) 是现代规范算法。 编译器插入`dup`/`drop`操作使得“无循环”程序“无垃圾”，对象在最后一次使用时被释放。 关键规则：延迟`dup`到叶子，生成`drop`绑定失效后立即； 线性资源演算 λ1 证明了合理性。 **重用分析**配对`drop`当运行时 refcount 为 1 时，将 size-S 的新分配大小-S 分配到单个就地更新中，这启用了**FBIP**（函数式但就地）编程风格，即命令式快速运行的纯函数式代码。 **帧限制重用**（Lorenzen & Leijen，ICFP 2022）将其概括为“丢弃引导重用”，每次调用可证明有界的额外内存； **FP²**（Lorenzen、Leijen、Swierstra、ICFP 2023）添加了静态`fip`关键字保证常量堆栈+零分配； **氧化 OCaml** (ICFP 2024) 为 OCaml 带来相同的亲和力/唯一性/局部性模式。 

配套技术：**Lobster** (Wouter van Oortmerssen) 据报道通过编译时流敏感生命周期分析 (strlen.com/lobster) 消除了 95% 的引用计数操作，比传统 RC 更接近移动语义。 **Swift ARC** 使用编译器插入的 SSA-with-ownership IR (OSSA)`retain`/`release`型式检查后； ARC 优化包括保留-释放配对、保留跨障碍运动以及“观察到的对象生命周期是紧急的”（WWDC 2021 ARC 会议）。 **Lean 4** 使用相同的 Perceus 算法，但通过`borrowed`属性和`isShared`IR 原语（lean-lang.org/doc/reference/latest/Run-Time-Code/Reference-Counting）。 

循环收集：**Bacon-Rajan**（ECOOP 2001，“引用计数系统中的并发循环收集”）是标准解决方案。 两个见解：（1）只有当减量留下非零计数时才能形成循环，因此候选根正是这些减量，并且（2）循环内所有 RC 都是内部的，因此通过局部 DFS 减去它们即可找到循环。 PHP 5.3+使用同步版本； 并发版本在 Jalapeo 中实现了 6 毫秒的最大暂停。 PHP 风格的“分代”循环集合（Python）是顶部的启发式方法。 对于 Mochi：Perceus + FBIP 式重用 + Bacon-Rajan 循环收集作为备份，提供了一个带有安全网的“常见情况下无垃圾”系统。 

## 14. 区域/竞技场推断

 **Tofte-Talpin**（TOPLAS 1997，“区域推断算法”，doi 10.1145/291891.291894；在 MLKit 中实现）是推断 ML 区域寿命的开创性类型和效果系统； 运行时堆栈将所有对象一起推送/弹出区域。 最大的实际抱怨是：小的程序更改可能会导致“对对象生命周期产生剧烈的、不直观的影响”。 

**Cyclone**（Grossman、Morrisett 等人，PLDI 2002，“Cyclone 中基于区域的内存管理”）将区域调整为低级显式区域语言。 主要贡献：区域子类型（后进先出作用域导致“生存”关系）、没有效果变量的简化效果、需要转义的数据的*动态*区域（不依赖于词法范围），以及从函数原型计算的默认效果以保留单独的编译。 **“线性区域就是您所需要的”**（Fluet、Morrisett、Ahmed、ESOP 2006）展示了 λrgnUL，这是一种子结构类型系统，可以对 Tofte-Talpin 和 Cyclone 动态区域进行编码，从而消除了 LIFO 限制。 

最近： **Spegion** (arXiv:2506.02182, 2025) 引入了隐式的、非词汇区域和大小分配； **Elsman 的“代数数据类型的双端位窃取”** (ICFP 2024)； **Koparkar 等人，“大多数序列化堆的垃圾收集”** (ISMM 2024)； **“托管运行时的乐观堆栈分配和动态堆化”**（Anand 等人，PLDI 2024），JIT 基于逃逸分析乐观堆栈分配，如果乐观失败则*动态堆化*，并使用堆栈排序分析来摊销检查。 Mochi 的教训是：区域推断作为“主要”内存策略是脆弱的，但 arena-per-request 或 arena-per-handler 是最便宜的“GC”，并且与 Roc 风格的平台/主机分割完美搭配。 

## 15. C 中的闭包

 详尽的处理是 Matt Might 的“使用平闭包转换将方案编译为 C”、Hokstad 的“如何实现闭包”以及 Roc 帖子“Roc 如何编译闭包”。 四种策略，每种策略都有具体的权衡：

 1. **胖指针** (`struct { void* fn; void* env; }`到处都经过）。 便携、简单； 成本是每个调用站点一个额外的寄存器/参数以及在调用时的显式解包。 Roc 使用它进行了优化`env`是`union`在已知的环境中，并且当闭包不逃逸时可以存在于堆栈中。 
2. **Thunk**（mmap一个小的RWX页面，编写推送环境然后跳转到主体的机器代码，返回一个简单的`void(*)()`）。 调用者看到的是常规函数指针； 成本是 W^X 不友好的、特定于体系结构的代码生成。 Apple Silicon 和许多强化的 Linux 现在禁止这样做`mprotect`舞蹈加`PT_GNU_STACK`豁免。 
3. **对象分派**（闭包是一个带有`call`方法）。 与对象系统统一； 完整的 vtable 成本。 
4. **标记联合调度**（当整个程序分析枚举闭包值时，发出`switch(tag)`直接调用正确的顶级函数）。 没有间接调用； 当去功能化成功时，Roc 的首选路径。 

对于Mochi：选择胖指针作为默认*但*实现标记联合调度，其中分析是微不足道的（例如，在范围内可见的回调），并且从不发出重击（它们破坏W^X和可重复性）。 

## 16. C 中的协程和堆栈切换

 2026 年的三种可行方法（维基百科“Coroutine”、Boost.Context、libdill 问题 #30、维基百科“Protothread”）：

 - **`ucontext`** 家庭 （`makecontext`,`swapcontext`) 在 macOS 上*已过时*（已弃用 POSIX 1.2008），但在许多嵌入式 libc 中则没有。 
- **Boost.Context / libdill / libco 风格**，每个架构（x86-64 SysV、x86-64 Win64、aarch64、riscv64）手写的 asm，交换被调用者保存的寄存器 + 堆栈指针。 libdill 基准测试约 13-16 纳秒上下文切换，约 25-44 纳秒协程创建。 注意事项：信号掩模保存成本`rt_sigprocmask`系统调用（杀死性能）和信号处理程序在当前协程的堆栈中运行。 
- **Stackless/Protothreads/Duff 的设备/compute-goto**，使用`switch`从屈服点假恢复； 局部变量不能在收益中生存（必须位于显式状态结构中）。 非常便宜（每个协程的内存字节数）； 除非使用 GCC 计算的 goto，否则不能从嵌套 switch 中产生。 这是 **C++20 协程** 选择的模型，也是 async/await 最终的样子。 

对于 Mochi：无堆栈模型是正确的默认值`async`/generators，因为它可以在沙箱（WASM、BIOS、嵌入式）中生存，并且可以稍后添加每个目标的 asm 切换作为对真实线程的优化。 

## 17. 编译为 C 的效果处理程序

 文学分为三个家族。 **直接堆栈捕获**，多核 OCaml 的作用是复制或分段本机堆栈`perform`，通过跳回已保存的上下文来恢复。 运行时的最佳性能需要 DWARF 合作和 per-arch asm。 **能力传递/证据传递**（Schuster、Brachthäuser、Ostermann、ICFP 2020、PACMPL 4/ICFP/93；Xie & Leijen、ICFP 2021、PACMPL 5/ICFP/127），将处理程序实现作为运行时值（一种能力）传递，因此对效果操作的调用是对处理程序的直接调用； 与迭代 CPS 结合以实现跨效果调用的优化。 这就是 Koka 的 C 后端使用的内容，也是 Koka 基准测试与手写 C++ 竞争的原因。 **Monadic 翻译**，Eff 通过类型和效果定向重写（Karachalias 等人 ICFP 2021）编译为 OCaml，擦除效果信息，发出紧凑的代码。 

对于 Mochi-to-C，证据传递是正确的选择：纯 C99，无汇编，可预测的性能，与重新计数的环境自然集成。 科卡`libhandler`库 (github.com/koka-lang/libhandler) 是一个字面上的蓝图。 最近的 POPL/PLDI/OOPSLA 工作（Soundly Handling Linearity，POPL 2024；Affect，POPL 2025；Tracing JIT for Effects，OOPSLA2 2025）一致表明*跟踪类型系统中的连续线性*（单次与多次）可以实现更好的代码生成，Mochi 应该揭示这一区别。 

## 18. C 中的求和类型

 ADT 的可移植 C 降低是一个受歧视的联合：`struct { tag_t tag; union { variant_A a; variant_B b; ... } u; }`。 尺寸=`sizeof(largest_variant) + sizeof(tag) + padding`。 三个优化很重要：

 - **填补利基市场**（Rust 的`Option<&T>`使用空指针作为零额外字节`None`标签; RFC 2195），检测有效负载类型中的“禁止”位模式并将其重新用作鉴别器。 通过跟踪每个类型来实施`niche`元数据：`&T`有一个利基（空），`bool`有254个，`enum Direction { N, E, S, W }`因为 u8 有 252。 
- **指针标记**，利用对齐：在 64 位上，8 字节对齐的指针具有空闲的低 3 位。 OCaml 的经典值表示使用位 0 作为 int 标记。 Lean 4 对小型构造函数使用标记指针。 
- **Repr-C 逃生舱口**，对于 FFI，发出固定布局`{int tag; union body;}`，失去利基优化，获得 ABI 稳定性。 

对于 Mochi：针对常见情况实施利基填充（`Option<&T>`,`Option<Box<T>>`，单利基枚举），它具有高影响力并且分析是本地的。 

## 19. 模式匹配编译

 标准算法是 Luc Maranget 的 **决策树** 算法（Maranget，ML Workshop 2008，“将模式匹配编译为良好的决策树”，doi 10.1145/1411304.1411311）。 编译器维护一个模式矩阵+出现+动作向量； 使用 *necessity* 启发式递归选择要拆分的列（“需要此列的行数”）； 共享生成的 DAG 以避免代码崩溃； 生成一棵树，它永远不会对同一个子项进行两次测试。 另一种方法是*回溯自动机*（Le Fessant & Marranget 2001），更紧凑，但可以重新测试。 现代决策树编译器（例如 Tobin-Hochstadt 的 Racket`match`）将两者结合起来。 

对于 Mochi：单遍 Marranget 决策树，作为一系列`switch`/`if`在鉴别器字段上，给出 C 编译器可以进一步优化的 O(1)-per-test 代码。 Crumbles.blog（2025 年 11 月，“模式匹配器之旅：决策树”）有当前的实现演练。 

## 20.其他流/数据流/数据记录目标

 **Lustre**（Halbwachs 等人，1991）是 SCADE 背后的同步数据流语言； 它的经典编译器用 C 语言综合了一个有限状态机，其中每个时钟周期调用一次“step”函数。 **Vélus**（Bourke 等人，PLDI 2017，“Lustre 的正式验证编译器”，doi 10.1145/3062341.3062358）是一个经过 CompCert 验证的编译器，从规范化 Lustre 到 Clight，处理采样、节点和延迟，数据流→命令式转换被证明是正确的。 **CoCompiler**（miniKanren 2025，arXiv：2510.00210）以 Walrus 关系语言重新编码 Vélus，因此 Lustre↔C 编译运行*双向*，这对于往返代码生成很有趣。 

**Soufflé** (souffle-lang.github.io) 通过关系代数机将 Datalog 转换为高度模板化的并行 C++（半朴素评估的 Futamura 投影）。 后面可以进行魔法设定变换`-m`; 数据结构选择（B 树与尝试）是通过 VLDB 发布的索引分析自动选择的。 对于大型工作负载，编译模式的解释速度为 10-100 倍。 

**Pony / ORCA**（Clebsch 等人，OOPSLA 2017，“Orca：GC 和 Actor 语言的类型系统协同设计”，doi 10.1145/3133896），完全并发的每 Actor GC，没有全局同步，仅要求 (i) Actor 行为是原子的，(ii) 消息是因果传递的。 每个演员都拥有自己的堆； 跨角色引用通过仅发送给所属角色的 INC/DEC 消息使用加权​​引用计数。 Actor 集合本身处理死循环检测。 这是任何 Mochi *actor* 扩展的正确参考。 

## 21. C 代码生成的转义分析

 标准教科书材料（维基百科“逃逸分析”；Park & Goldberg 1992“高阶逃逸分析”），跟踪指针流，证明指针不会比程序寿命更长，堆栈分配。 2024 年 PLDI“托管运行时的乐观堆栈分配和动态堆化”论文（CSE IIT Bombay 预印本）是最近的 SOTA：将静态逃逸分析与 JIT 时乐观堆栈分配以及“堆栈行走”运行时检查相结合，如果乐观结果是错误的，则 *堆化* 对象（将它们移动到堆并修补引用）。 Microsoft 的 2026 HotSpot JEP 提出了真正的堆栈分配，可以在控制流合并时保留对象的形状（与标量替换）； 据称，Renaissance 和 Scala DaCapo 的堆分配减少了高达 15%。 

对于 Mochi：简单的过程内逃逸分析（是否有任何引用流入全局、返回值、堆字段或闭包环境？）即可轻松获胜； 与硬案例的 FBIP / Perceus 重用路径相结合。 

## 22. 2026 年 Mochi-to-C 转译器的精华课程

 1. **分阶段降低，而不是在 C 发射器中。** Nim 的痛苦经历和 Nimony 重写一致：在接触 C 之前，做迭代器内联、lambda 提升、deref 注入、析构函数注入、异常降低，因为 *单独传递你自己的 IR*。NIF 标记和标识符命名空间的分离是一个值得借鉴的干净技巧。 

2. **选择 Perceus + FBIP 作为默认内存模型**，以 Bacon-Rajan 循环集合作为安全网，将 bdwgc 作为不关心的用户的“关闭开关”。 这与 Koka 经过验证的设计相匹配，通过证据传递与效果处理程序集成，并为您提供可预测的亚毫秒暂停行为，而无需移动 GC。 

3. **闭包作为胖指针，尽可能取消功能。**默认为`{fn*, env*}`; 当整个程序分析成功时，发出 MLton/Roc 式的去功能化； *从不*生成 thunk（W^X、代码签名、WASM 都讨厌它们）。 

4. **通过证据传递实现效果处理程序**，而不是堆栈捕获。 纯 C99 输出，没有每个架构的 asm，蓝图存在于 Koka 的 libhandler 中。 根据 POPL 2024/2025，跟踪类型系统中的连续线性（单发与多发），优化回报巨大。 

5. **总和类型：利基填充`Option<&T>`,`Option<Box<T>>`和小枚举**； 否则布置为`{tag; union}`。 通过级联发出的 Marranget 决策树进行模式匹配`switch`。 

6. **协程：默认情况下无堆栈**（Protothread / C++20 风格的计算转到状态机），堆栈切换作为真正线程的选择，保留 WASM 和嵌入式可移植性。 

7. **按照 Roc 进行两层编译。** 将程序作为`.o`具有小型、记录在案的 C ABI； 提供一个用 C 语言编写的默认“主机”平台`main()`+ 输入/输出； 让用户更换主机。 这是将 Mochi 嵌入大型系统的最简洁的模型。 

8. **目标`clang -std=c99 -pedantic`作为规范，验证`zig cc`和`cosmocc`.** 这为您提供了（a）跨架构交叉编译`zig cc -target ...`，（b）单二进制多操作系统通过`cosmocc`, (c) WASM 通过`clang --target=wasm32-wasi`，以及 (d) 如果您规范代码生成（确定性名称修改、排序迭代、输出中没有时间/PID），则可生成字节可重现的构建。 

9. **区域/竞技场分配作为程序员可见的逃生舱口**，而不是作为主要策略。 Tofte-Talpin 区域推理对于主要模型来说太脆弱了（根据 MLKit 经验）； 但按请求的竞技场 + Spegion 风格大小的区域与 Roc 风格的主机平台完美集成。 

10. **生成可读、可调试的 C。** Vala 的成功取决于其 C 输出清晰易读并使用熟悉的习惯用法（GObject、`g_signal_emit`， ETC。）。 Mochi-to-C 应该发出好奇的用户可以阅读的代码，`#line`指令返回 Mochi 源代码`gdb`和消毒剂工作。 

11. **可重复性是一流的功能。** 2024 年可重复构建报告（Android D8 核心计数错误、Bazel 密封性问题）证明任何不确定性、迭代顺序、时间、PID、并行性最终都会产生影响。 从第一天开始就烘烤密封代码生成器。 

12. **借用Lean 4的流程图**：源→A-范式→具有显式的IR`inc`/`dec`/`reuse`/`isShared`→ C/LLVM。 让 IR 能够自省（`trace.compiler.ir.result`）这样用户就可以调试引用计数的意外情况。 

## 来源

 （URL 是从源代理中保留的；上面引用了内联。）

 Nim 和 NIF：Nim 路线图 2025； Nim ARC/ORC 简介； Nim 编译管道（DeepWiki）； 尼夫规格； NIF 规范文档； 问题#23897、#21579。 

水晶：水晶维基百科； src/gc/boehm.cr； 水晶气相色谱API； Immix 问题#5271。 

Vala：瓦拉克人； 瓦拉常见问题解答； Vala 信号教程； 瓦拉维基百科。 

OCaml / 多核 / 模式：arXiv:2104.00250（将效果处理程序改装到 OCaml 上）； ACM PLDI 2021； OCaml 5.3 发布/变更日志； “使用模态内存管理氧化 OCaml”ICFP 2024（Lorenzen、White、Dolan、Eisenberg、Lindley）。 

Roc：Roc Fast/平台页面； “Roc 如何编译闭包”(rwx.com)； 乌得勒支论文“Roc 中的引用计数与重用”。 

Koka / Perceus / FBIP / FIP / 证据：Perceus PLDI 2021 PDF 和 ACM； 帧限制重用 ICFP 2022 (PACMPL 6/ICFP)； FP² ICFP 2023 (PACMPL 7/ICFP/198)； 舒斯特等人。 ICFP 2020（PACMPL 4/ICFP/93）； 谢 & Leijen ICFP 2021 (PACMPL 5/ICFP/127); 科卡 GitHub； libhandler GitHub。 

精益 4：精益 4 纸质 PDF（CADE 2021）； 精益4参考，参考计数； 精益深度维基； 精益 4.23 发行说明。 

锥：github.com/jondgoodwin/cone； PLDB 锥体入口。 

埃夫：github.com/matijpretnar/eff； “直接在 OCaml 中执行” arXiv:1812.11664； “代数效应处理程序的高效编译”ICFP 2021 (PACMPL 5/ICFP)。 

Hare / Zig / Odin：Zig 概述； colinsblog.net 系统语言 II； zig cc OSDev； jcbhmr.com zig cc + CMake 2024。 

MLton：mlton.org； “MLton 中的整个程序编译”（周）； SIGPLAN 博客“去功能化每个人都在做，但没有人谈论它。”

 大都会：github.com/jart/cosmopolitan； 猿/规范.md； justine.lol/大都会/； 宇宙自述文件； APE DeepWiki。 

Emscripten / WASI：emscripten.org/docs/compiling/WebAssembly.html； 2025 年 WASI 组件模型状态 (eunomia.dev)； 独立的 WASM 维基。 

TigerBeetle / zig cc / 再现性：tigerbeetle Go 客户端 ci.zig； papercompute.com 交叉编译 CGo； reproducible-builds.org 报告 2024 年 9 月 10 日。 

GC、RC、区域：bdwgc GitHub； 伯姆教程 PDF； Boehm GC 维基百科； MMTk 关于； 培根-拉詹 ECOOP 2001 PDF； 托夫特-塔尔平 TOPLAS 1997； “线性区域就是您所需要的”ESOP 2006； “托管运行时的乐观堆栈分配和动态堆化”PLDI 2024（CSE IIT Bombay 预印本）； Spegion arXiv：2506.02182。 

龙虾/Swift ARC：strlen.com/lobster； aardappel.github.io/龙虾参考； WWDC 2021 ARC 会议。 

闭包、协程：Matt Might“将Scheme编译为C”； 霍克斯塔关闭； 维基百科协程和原线程； Boost.Context； libdill 问题#30。 

标记的工会，利基：Rust RFC 2195； 维基百科“标记联盟”； patshaughnessy.net 上标记的工会。 

模式匹配：Marranget ML 2008 PDF + ACM doi 10.1145/1411304.1411311； crumbles.blog 2025 年 11 月。 

数据日志、数据流、参与者：Soufflé 文档和 magic-set； 维鲁斯 PLDI 2017； 威里马格光泽； 协同编译器 arXiv:2510.00210; Orca OOPSLA 2017（Clebsch 等人，doi 10.1145/3133896）； 小马GC教程。 

效果 2024-2025：妥善处理线性 POPL 2024； 影响POPL 2025； 处理 Monad PLDI 2025 选择； “简化显式子类型强制”arXiv 2024。
