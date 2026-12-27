---
title: "MEP-41 研究基质：2023 年至 2026 年 5 月内存安全进展"
description: "MEP-41 研究基质：2023 年至 2026 年 5 月内存安全进展"
tags: ["memory-safety", "overview"]
weight: 0
date: 2026-05-18T17:00:00+07:00
---

跨 12 个线程的文献/系统回顾，以及 vm3 句柄/竞技场/生成模型的具体改编说明。 每个主题包括规范名称+地点/年份、核心机制、制作状态和 Mochi 适配钩子。 

该文件是并行研究扫描产生的广泛概述。 每个系统的深入文件与它一起存在于：

 -`hardware/`— CHERI、莫雷洛、CHERIoT、MTE、MIE、PAC/BTI、CET、MarkUs、Scudo、LAM。 
-`ownership/`— Rust+Polonius、Vale、Hylo、Mojo、Austral、Pony、Verona、Swift、OxCaml、Linear Haskell、Scala 3、Inko。 
-`runtime/`— Perceus、Roc、Lobster、ZGC、MMTk LXR、JSC Riptide、V8 Oilpan、V8 Sandbox、MSWasm、Wasm 分段内存、WasmGC、V8 笼、W^X / JIT 强化、Spectre/JIT、Scudo-in-ART。 
-`verification/`— RustBelt/Iris、Verus、Creusot、Kani、Aeneas、CompCert、CakeML、Stacked/Tree Borrows、托管堆的分离逻辑、功能机逻辑。 
-`industry/`— MSRC 70%、Google/Android Rust、CISA Secure-by-Design（2026 年 1 月截止日期）、NSA、ONCD、DoD、EU CRA、Chrome CVE 数据、curl、UAF 景观。 

---

 ## §1。 硬件能力机器（CHERI / Morello / CHERIoT / Codasip）

 **Arm Morello（2022 年原型，截至 2025 年仍在研究）。** Morello 是 Arm 的 7nm Neoverse-N1 衍生原型板，实现 CHERI 128 位功能（地址 + 边界 + 权限 + 1 个带外标签位）。 Arm 公开表示，目前还没有将 Morello 纳入任何商业 Arm 产品的路线图； 该板通过 CHERI 联盟和英国数字安全设计计划进行分发。 积极的研究仍在继续：PLDI 2025 发布了“Morello-Cerise：Arm Morello 功能硬件架构的强封装证明”（Morello ISA 的全尺寸顺序模型，即使存在任意不受信任的代码，也显示出强大的封装性）。 
网址：https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/cheri-morello.html，https://pldi25.sigplan.org/details/pldi-2025-papers/80/Morello-Cerise，https://ctsrd-cheri.github.io/morello-early-performance-results/introduction/index.html

 **CHERIoT（微软研究院，现为多家公司）。** 嵌入式 RISC-V 变体提供对象粒度空间安全性、确定性释放后使用以及 <256KiB SRAM 的轻量级隔室。 **CHERIoT 1.0规范于2025年11月3日发布**； SOSP'25 论文“CHERIoT RTOS：低成本嵌入式设备上细粒度内存安全分区的操作系统”描述了一种共同设计的操作系统，其中分区和内存安全是一流的。 索纳塔 (Sonata) 登上 Mouser 的船。 
网址：https://cheriot.org/sail/specification/release/2025/11/03/cheriot-1.0.html、https://github.com/microsoft/cheriot-rtos、https://www.microsoft.com/en-us/research/publication/cheriot-rtos-an-os-for-fine-grained-memory-safe-compartments-on-low-cost-embedded-devices/

 **Codasip CHERI-RISC-V — 第一个商业芯片路径。** 2025 年 4 月：Codasip Prime + X730 64 位 RISC-V CHERI 应用 CPU 在 FPGA 上发货。 **2025 年 11 月 19 日：Codasip 将其 700 系列支持 CHERI 的 CPU 授权给 EnSilica，用于量子弹性 COTS 微控制器**，这是第一个宣布的大规模分发 CHERI-RISC-V 部件。 
网址：https://codasip.com/press-release/2025/04/29/codasip-prime-launch/，https://codasip.com/press-release/2025/11/19/codasip-ensilica-for-cheri-enabled-cpu/

 **CHERI 强制 vm3 可以模仿：** 不可伪造的引用（无整数→指针转换）、空间边界、引用附带的权限（读/写/执行/加载能力），以及通过在内存重用中幸存的标签进行撤销。 

**Mochi适配：** vm3的8字节句柄在精神上已经是CHERI风格的胖指针了。 在句柄中为“权限标志”分配备用位（读/写、冻结、FFI 密封），并将句柄完整性视为字节码验证程序强制执行的不变量。 验证者应该拒绝任何从原始字节合成 Cell 的指令。 密封（只能由指定隔间使用的 CHERIoT 式“密封功能”）直接映射到 FFI：将句柄交给 Go 库时，将其标签交换为只有匹配的解封操作码才能重新打开的密封变体。 

---

 ## §2。 Arm 内存标记扩展 (MTE) 和 Apple MIE

 **Arm MTE 基础知识 (Armv8.5)。** 每个 16 字节内存颗粒都带有 4 位硬件标签； 指针在其最高字节中携带 4 位“密钥”； 加载/存储不匹配错误。 SYNC模式精准； 异步和非对称模式以精度换取吞吐量。 每次访问标签冲突概率为 1/16。 
网址：https://developer.android.com/ndk/guides/arm-mte

**Pixel 8/9 部署（2023-2025）。** Pixel 8 是第一款在开发者选项中具有用户可切换 MTE 的手机； Android 13+ 支持该功能。 针对支持 MTE 的内核的实际利用已经得到证实（Mali GPU 上的 CVE-2023-6241，2025 年 5 月 r54p0 中修复的 CVE-2025-0072，两者都依赖于 MTE 边界之外的驱动程序端旁路）。 
网址：https://source.android.com/docs/security/test/memory-safety/arm-mte，https://github.blog/security/vulnerability-research/bypassing-mte-with-cve-2025-0072/

 **Apple 内存完整性强制 (MIE)，iPhone 17 / A19，2025 年 9 月 9 日。** 最大的单一部署里程碑。 MIE = 增强型 MTE（EMTE，2022 年由 Arm 批准）+ 安全类型分配器（iOS 15 中的 kalloc_type，iOS 17 中的 xzone malloc）+ **标签机密性执行**（针对 Spectre 式标签泄漏的明确防御）。 在内核范围内以“同步”模式运行，跨 70 多个用户级进程，始终开启，不可由用户切换。 苹果公司认为它基本上打破了最近所有的雇佣兵间谍软件利用链。 
网址：https://security.apple.com/blog/memory-integrity-enforcement/

 **Mochi 适配：** MIE 的三大支柱与 vm3 完美对应。 vm3 句柄中的 12 位生成已经是软件 MTE 的“关键”； 插槽的存储代是“标签”。 标签保密性执行是一个值得借鉴的教训：永远不要让用户代码观察原始代号（或计算它们之间的差异），因为代流失成为让攻击者竞争陈旧句柄的侧通道。 将生成值视为**不透明、攻击者无法观察到的秘密**，只有运行时才能比较它们。 将此与*类型化分配器*（每种 Mochi 类型一个竞技场，如 kalloc_type/xzone）配对，这样即使是生成冲突也无法落在类型混淆的插槽上。 

---

 ## §3。 Rust 家族的所有权和借款

 **Polonius“Alpha”（Rust 2025h2 目标，稳定目标为 2026 年）。** 从 NLL 的“作为点集的生命周期”切换到“作为贷款集的起源”。 以预算 10-20% 的编译时成本接受 NLL 的超集（结束 NLL 问题案例#3，启用借用迭代器）。 目前已通过几乎所有树内测试和火山口运行； 最后的障碍是一个已知的健全性问题和诊断。 
网址： https://rust-lang.github.io/rust-project-goals/2025h2/polonius.html 、 https://rust-lang.github.io/rust-project-goals/2026/polonius.html 、 https://github.com/rust-lang/polonius

 **Vale（与 vm3 最直接相关）。** Vale 发明了**世代引用**：每个对象都存储一个“当前世代”int，在空闲时会发生冲突； 每个引用都会记住目标代； 解除引用会插入运行时检查`ref.gen == obj.gen`。 *这在数学上与 vm3 已经做的事情是一样的。* Vale 的路线图在顶部进行了两项优化：(a) **区域借用检查**，一个类似 Rust 的检查器，证明在作用域期间无法释放对象区域，从而消除了生成检查； (b) **混合生成内存**，“范围限制”，将对象的生成固定在已知的活动范围内，并使用静态分析来消除其余部分。 Vale 还公开了 **Fearless FFI**：因为世代不是引用计数，所以传递对 C 函数的引用不会破坏您的内存模型。 
网址： https://verdagon.dev/blog/ Generational-references 、 https://vale.dev/vision/safety- Generational-references 、 https://vale.dev/roadmap 、 https://verdagon.dev/blog/zero-cost-memory-safety-regions-part-1-immutable-borrowing

 **Hylo（以前称为 Val）。**“可变值语义。” 有趣的机制是**下标**，一个可调用的*项目*（`yield`s) 对包含值的引用而不是返回它。 变种：`let`,`inout`,`sink`,`set`。 调用是括号语法 (`a[i]`）并且投影通过调用点进行可变性跟踪。 Hylo 在 ECOOP/PLSS 2025 上进行了一次重要的设计演讲“Designing Hylo”。 
网址：https://hylo-lang.org/、https://docs.hylo-lang.org/language-tour/subscripts、https://2025.ecoop.org/details/plss-2025-papers/12/Designing-Hylo-a-programming-language-for-safe-systems-programming

 **Mojo (2024–2026)。** 参数约定是`read`（不可变的引用），`mut`（可变引用），`var`（拥有、与`^`转移）。 生命周期作为编译器内部**起源**进行跟踪`ImmutOrigin`/`MutOrigin`/`MutExternalOrigin`（对于不受 Mojo 管理的 FFI 内存）/`MutAnyOrigin`（逃生舱口可禁用 ASAP 破坏）。 使用 ASAP 销毁（在每个子表达式之后）。 Mojo 1.0 之路于 2025 年 12 月 5 日发布； 目标是 2026 年北半球夏末。 
网址： https://docs.modular.com/mojo/manual/values/ownership/ 、 https://docs.modular.com/mojo/manual/values/lifetimes/

 **Austral.** 纯线性类型（不是仿射，与 Rust 不同）+ 基于能力的效果。 线性检查器是大约 600 行 OCaml。 函数采用显式的功能参数（例如，`RootCap`）并且*无法*在没有它的情况下执行效果（分配、I/O）； 功能本身是线性的，因此调用图静态地跟踪谁可以做什么。 
网址：https://austral-lang.org/、https://borretti.me/article/introducing-austral、https://borretti.me/article/how-australs-linear-type-checker-works

 **麻糬改编：** Vale 是*MEP-41*最重要的参考。 vm3 应该明确地将自己定位为“Vale 的代际参考，但作为虚拟机而不是静态编译器”。 借用两个想法：（1）**区域借用**，如果一个函数在执行过程中静态地拥有进入arena板的唯一引用路径，则验证者可以省略对该范围的生成检查； (2) **范围限制**，当句柄保存在堆栈本地槽中时，运行时可以在帧的持续时间内固定其生成，从而将每个后续 deref 变为无操作。 Polonius 的“起源为贷款集”框架是比 NLL 更清晰的思维模型，用于记录 MEP-41 的借款规则。 

---

 ## §4。 用于托管运行时的基于功能的参考系统（Pony、Verona、Inko）

 **小马参考功能。** 六个上限，每个上限都有一对本地和全局别名保证：`iso`（独特，可发送），`trn`（本地写入唯一，具有只读别名），`ref`（默认可变，演员本地），`val`（不可变，可发送），`box`（只读，本地可能有可变别名），`tag`（仅限身份，可发送）。`recover`当满足源限制时，块允许您在上限之间升级。 仅有的`iso`,`val`,`tag`可以跨参与者发送，整个数据竞争自由证明不属于这个矩阵。 
网址： https://tutorial.ponylang.io/reference-capability/reference-capability.html 、 https://tutorial.ponylang.io/reference-capability/capability-matrix.html

 **维罗纳计划（微软研究院），2024-2025 年极为活跃。** 内存分为 **区域**，每个区域都可以通过单个区域访问`iso`哨兵。 并发访问由**行为**（计划工作单元）原子获取的**cowns**（并发所有者）介导，*面向行为的并发*。 2024-2025 年关键论文：“灵活内存管理的参考功能”(OOPSLA 2024)、“当并发很重要时：面向行为的并发”(OOPSLA 2024)、“并发安全的动态区域所有权”(PLDI 2025，与 Guido van Rossum / Brandt Bucher / Eric Snow 合着，*强烈建议 CPython 在以下方面进行合作 自由线程*)。 维罗纳运行时（`verona-rt`）在 17/22 Savina 基准测试中优于基于参与者的模型。 
网址：https://microsoft.github.io/verona/publications.html、https://github.com/microsoft/verona-rt

 **Inko.** 单所有权 + 轻量级运行时引用计数，无 GC，无编译时借用检查器。 受到“值得信赖的所有权”论文的启发。 将 Swift 重新计数的人体工学感觉与移动语义相结合； 如果你使用过时的引用，你会得到确定性的运行时恐慌，而不是未定义的行为。 
网址：https://inko-lang.org/、https://inko-lang.org/papers/ownership.pdf

 **Mochi 适应：** Pony 的六功能矩阵对于单线程 VM 来说是大材小用，但*编码*（每个功能 = 本地/全局保证对）是在 MEP-41 中记录 Mochi 参考规则的正确方法。 对于 Mochi 最终的并发故事，维罗纳的 Region+cown+behaviour 模型比 actor 模型更适合，它允许您原子地传输*句柄区域*（竞技场板），而不会破坏内部的生成不变式。 Inko 的教训是最务实的：如果您的运行时可以确定性地检测过时引用的使用和恐慌，那么您*不需要*需要静态线性来声明内存安全。 

---

 ## §5。 主流语言中的仅移动和唯一性

 **斯威夫特（`borrowing`/`consuming`/`inout`,`~Copyable`).** SE-0377 添加了关键字； SE-0390制作`~Copyable`类型为 real （Swift 5.9，2023 年末）。 WWDC24 的 SE-0432 添加了对不可复制枚举的借用/消耗模式匹配，这是线性和类型切换的缺失部分。 
网址： https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md 、 https://github.com/swiftlang/swift-evolution/blob/main/proposals/0432-noncopyable-switch.md 、 https://developer.apple.com/videos/play/wwdc2024/10170/

 **OCaml 5 + OxCaml 模式（Jane Street，2025 年上市）。** Jane Street 的`OxCaml`分支（2025 年 7 月开源）发布了一个带有轴的*模态类型系统*：`locality`（本地/全球，在 JS 生产超过 1 年），`uniqueness`（最近合并到编译器中），`linearity`,`yielding`（控制被调用者是否可以执行堆栈上的效果）以及计划的`sync`轴。 唯一性模式+未来的“覆盖唯一性”优化将为 OCaml 提供就地更新，而不会出现不安全的逃生舱口。 Jane Street 的生产服务器运行 OCaml 5（在 ICFP/SPLASH 2025 上发布）。 
网址： https://oxcaml.org/documentation/modes/intro/ 、 https://blog.janestreet.com/oxydizing-ocaml-parallelism/ 、 https://blog.janestreet.com/oxidizing-ocaml-ownership/ 、 https://blog.janestreet.com/oxidizing-ocaml-locality/ 、 https://anil.recoil.org/notes/icfp25-ocaml5-js-docker

 **Scala 3 捕获检查（“Caprese”，Odersky）。** 捕获集是一流类型`T^{cap1, cap2}`。 Scala 3.8 中显着改进（Scala Days 2025 演示中使用了 RC3）； Scala 3 编译器本身现在通过了捕获检查（PR #16292）。 2026 年值得注意的应用程序：“OPAW：更安全代理的跟踪功能”使用 Scala 3 捕获检查作为 *LLM 生成的工具调用的类型级沙箱*。 
网址： https://github.com/scala/scala3/pull/16292 、 https://scaladays.org/editions/2025/talks/the-first-steps-towards-practical 、 https://scaladays.org/editions/2025/talks/hands-on-capture-checking 、 https://blog.georgassilis.com/2026/03/13/opaw-tracking-capability-for-safer-agents/

 **线性 Haskell (GHC)。** 线性附加到*箭头* (`%1 ->`）而不是类型。 多重多态性使单个库可以同时适用于线性和无限制的调用者。 GHC 9.x 中仍处于实验阶段，但 Bartosz Milewski（2024 年 2 月）和 POPL 2025 的“Affect：仿射类型和效果系统”显示出持续的势头。 
网址： https://simon.peytonjones.org/linear-haskell/ 、 https://bartoszmilewski.com/2024/02/07/linear-lenses-in-haskell/ 、 https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html

 **Mochi 适应：** OxCaml 的 *modes-as-orthogonal-axes* 是在 vm3 之上分层可选限制的最简洁方法，而无需分叉类型系统。 Mochi 可以提供“默认”模式，其中每个句柄都可以自由复制（当前世界），以及选择加入模式`unique`（单一所有者，启用就地竞技场更新）和`local`（无法转义当前调用帧，启用范围限制的生成检查省略）。 每种模式纯粹是验证者检查； 字节码没有改变。 Swift 的借用/消费/输入输出词汇对于 Mochi 用户来说是熟悉的，并且值得逐字重用。 

---

 ## §6。 静态分析/区域推理/RC-with-Reuse（Koka、Roc、Lobster）

 **Koka + Perceus + FBIP。** Perceus 是精确的（无垃圾）编译时插入的引用计数，具有**重用分析**：模式匹配解构立即重用释放的单元进行下一次分配，从而变成纯函数式`map`当输入是唯一的时进入就地突变。 最近的论文：“Perceus 中的帧限制重用”、“完全就地 (FIP) 微积分”（可证明无分配、常量堆栈）和“尾部递归模上下文：方程方法”（Leijen 和 Lorenzen，JFP 2025 年 10 月）将 TRMC 扩展到非线性控制（效果处理程序/移位重置）。 ICFP'25 杰出论文：Lorenzen 等人的“First-order Laziness”。 Koka v3.1.3 于 2025 年 7 月发布。 
网址： https://dl.acm.org/doi/10.1145/3453483.3454032 、 https://www.microsoft.com/en-us/research/publication/perceus-garbage-free-reference-counting-with-reuse/ 、 https://koka-lang.github.io/koka/doc/book.html

 **Roc.** 编译时引用计数源自 Perceus，包括“Roc 中的重用引用计数”（Folkertsma，乌得勒支大学论文）和“帧限制重用的引用计数”。 循环被*语言设计所禁止*（无直接突变）。 Roc 将于 2025 年初用 Zig 重写其编译器； 仍然是 1.0 之前的版本（alpha4，2024 年 8 月）。 
网址：https://studenttheses.uu.nl/bitstream/handle/20.500.12932/44634/Reference_Counting_with_Reuse_in_Roc.pdf，https://www.roc-lang.org/functioning

 **Mochi 适应：** vm3 是 *handle-indexed 和 mark-sweep*，但是 Perceus 重用洞察力传输：当验证者知道在该指令之后一个槽已死亡 *并且* 下一个分配具有相同的类型/大小时，发出单个 SUPER-op`freeAndAlloc`翻转生成，保留slab指针，并返回相同的句柄索引。 这是没有 RC 的重用，在 JIT 时间付费。 Lorenzen/Leijen 的“完全就地”演算是证明 Mochi 模式匹配可以安全地重用竞技场插槽的正确学术锚点。 

---

 ## §7。 用于运行时扩展的沙盒内存

 **MSWasm（POPL 2023；OOPSLA 2024 后续版本）。** 使用与线性内存不同的*段内存*扩展 Wasm，只能通过不可伪造的**句柄**值（基址、偏移量、边界、有效位、id）访问。 段内存中的标记字节存储可防止数字写入伪造句柄。 编译器：rWasm (AOT)、mswasm-graal（GraalVM 上的 JIT）、mswasm-llvm（CHERI-LLVM 分支）。 软件开销 22%（仅空间）至 198%（全部）； 硬件 MTE/CHERI 使这一点接近于零。 **Iris-MSWasm** (SPLASH/OOPSLA 2024) 给出了 MSWasm 1.0 的完整 Coq 机械化以及强大的能力安全性的分离逻辑证明。 
网址：https://cseweb.ucsd.edu/~dstefan/pubs/michael:2023:mswasm.pdf、https://github.com/PLSysSec/ms-wasm、https://dl.acm.org/doi/10.1145/3689722

 **V8 沙箱/堆沙箱。** 仅软件进程内隔离：V8 堆内的所有指针都替换为 32 位偏移量（通过指针压缩启用）或沙箱外指针表中的索引。 **可信空间**（字节码容器、JIT 元数据）位于第二个间接层后面的沙箱之外。 **代码指针沙箱** 使用代码指针表的索引替换直接代码指针。 开始滚动到 Chrome 103（沙盒指针）； 2024 年完全违约。实际开销约为 1%； 2025 漏洞利用现在需要在原始 UAF/OOB 之上添加沙箱逃逸原语，门槛要高得多。 
网址： https://v8.dev/blog/sandbox 、 https://v8.dev/blog/pointer-compression 、 https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md 、 https://saelo.github.io/presentations/offensecon_24_the_v8_heap_sandbox.pdf

 **RLBox (Firefox)。** 将 C 库编译为 Wasm，然后将 wasm2c 编译回原生 C，通过 Clang 提供。 Wasm 沙箱强制执行内存隔离； 跨界呼叫经过`invoke_sandbox_function()`; 所有返回值和回调参数都是**受污染的**（使用代码必须显式清理的编译时标记）。 在 Firefox 95+ 中提供，隔离 Graphite、Hunspell、Ogg、Expat、Woff2。 2025 年仍处于活跃使用状态； 即使隔离库中没有漏洞，Mozilla 也会为沙箱绕过支付错误赏金。 
网址：https://rlbox.dev/、https://hacks.mozilla.org/2021/12/web assembly-and-back-again-fine-grained-sandboxing-in-firefox-95/、https://www.usenix.org/system/files/sec20-narayan.pdf

 **Mochi 适配：** MSWasm 是最接近 vm3 的现有标准，这是一种具有标记防伪功能的句柄索引段内存。 MEP-41 规范应明确引用 MSWasm 并采用其句柄字段布局（`base, offset, bound, valid, id`）作为 Mochi 细胞的*规范描述*，以 Iris-MSWasm 作为指向的正式模型。 从 V8 的沙箱中，窃取 **可信空间** 的想法：vm3 元数据（函数表、类型描述符、JIT 代码）应该存在于一个“单独的”区域中，用户代码的句柄在物理上无法索引到该区域，即使是伪造的一代。 RLBox 的“污点类型”是 Go FFI 返回的正确模式：任何重新进入 Mochi 的 Go 返回值都必须带有一个静态“不受信任”标记，强制在将其存储在类型槽中之前进行清理。 

---

 ## §8。 VM 的 GC 和生命周期进步

 **ZGC（分代，Java 25 中的默认值）。** 通过彩色指针 + 加载/存储屏障实现亚毫秒级的停止世界暂停时间，自 JEP 439 (JDK 21) 以来现在是分代的。 Java 25 将世代 ZGC 作为“唯一”ZGC 风格。 Netflix 在 JDK 21 + Generational ZGC 上运行超过 50% 的关键流媒体服务； 暂停时间比 P99 上的非一代要好 20–30μs； Cassandra 上的吞吐量为 4 倍，占堆的 25%。 权衡：无压缩 oops（与 G1 相比，内存开销为 15-30%）和 5-10% 的额外 CPU。 
网址： https://openjdk.org/jeps/439 、 https://wiki.openjdk.org/spaces/zgc/pages/34668579/Main 、 https://netflixtechblog.com/bending-pause-times-to-your-will-with- Generational-zgc-256629c9386b 、 https://andrewbaker.ninja/2025/12/03/deep-dive-pauseless-garbage-collection-in-java-25/

 **MMTk + LXR。** MMTk 是一个与主机语言无关的 Rust GC 工具包； LXR 是其混合 RC+SATB 跟踪收集器，具有**时间粗化**（在多次写入时分摊 RC）、**2 位 RC 插槽**（卡住对象回退到 SATB）以及同步递增 + 异步递减暂停。 Stop-the-world LXR 在尾延迟方面击败了工业并发 GC（PLDI'22 结果，越来越多地被引用）。 2024-2025 年采用：**Ruby 3.4 集成 MMTk**（目前仅 MarkSweep；计划使用 Immix 和 LXR）； **Julia** 集成 MMTk (JuliaCon 2025)。 
URL： https://danglingpointers.substack.com/p/low-latency-high-throughput-garbage 、 https://www.mmtk.io/status 、 https://railsatscale.com/2025-01-08-new-for-ruby-3-4-modular-garbage-collectors-and-mmtk/ 、 https://railsatscale.com/2025-09-16-reworking-memory-management-in-cruby/paper.pdf

 **JavaScriptCore Riptide.** 使用时空调度程序撤退波前并发收集器，如果分配速度超过收集速度，该调度程序会限制变异器。 大部分是并发的，通过粘性标记位进行分代，非压缩，隔离存储。 2017 年的基础设计仍然是 2025 年的架构。 
网址：https://webkit.org/blog/7122/introducing-riptide-webkits-retreating-wavefront-concurrent-garbage-collector/，https://webkit.org/blog/12967/understanding-gc-in-jsc-from-scratch/

 **静态 Hermes / Hermes V1（React Native 0.82，2025）。** 两个 LLVM 后端：字节码和本机。 可选的声音类型注释编译为直接对类型类（形状感知）进行字段访问。 React Native 0.82 使 Hermes V1 实验可用； “静态”优化（类型化编译、JIT）仍在不断增加。 AArch64 JIT 于 2024 年发布（模板解释器风格）。 
网址：https://github.com/facebook/hermes、https://speakerdeck.com/tmikov2023/optimizing-with-static-hermes-chain-react-2024、https://blog.swmansion.com/welcoming-the-next- Generation-of-hermes-67ab5679e184

 **WasmGC。** **截至 2024 年末所有浏览器的基准**（Chrome 119、Firefox 120、Safari 18.2）。 Wasm 3.0 的一部分（2025 年 9 月）。 实际生产：Google Sheets 计算工作线程通过 WasmGC 运行速度比 JS 快 2 倍。 Kotlin/Wasm 和 Dart/Flutter 是早期采用者。 .NET 通过了，因为 GC 集成对其运行时来说太紧了。 工具链限制：LLVM 不针对 WasmGC。 
URL：https://developer.chrome.com/blog/wasmgc、https://web.dev/blog/wasmgc-wasm-tail-call-optimizations-baseline、https://v8.dev/blog/wasm-gc-porting

 **Java Valhalla / JEP 401（值类和对象）。** JEP 401 的早期访问版本于 2025 年 10 月发布；`value class`删除身份。 两项优化：**堆扁平化**（值对象内联到包含对象和数组中，始终以原子方式读/写）和**标量化**（JIT 代码中没有分配）。 一些 JDK 类（`Integer`,`LocalDate`) 成为预览下的值类。 空限制类型是一个单独的 JEP。 还是预览。 
网址： https://openjdk.org/projects/valhalla/value-objects 、 https://inside.java/2025/10/27/try-jep-401-value-classes/ 、 https://inside.java/2025/10/31/jvmls-jep-401/

 **Wasm 共享所有线程（提案）。** 添加释放获取内存顺序（与当前仅限 SC 相比）、共享表和 **共享 GC 结构**，以便 WasmGC + 线程可以共存。`ThreadBoundData`JS API 将共享 GC 对象安全地桥接到非共享 DOM 节点。 
网址：https://github.com/WebAssembly/shared-everything-threads/blob/main/proposals/shared-everything-threads/Overview.md

 **Mochi 适应：** 由于 vm3 搭载 Go 的 GC 来进行后备存储，因此您*不需要*需要重新发明任何这些。 但有两个想法很重要：（1）**世代 ZGC 的彩色指针方案**是记录 vm3 的元数据位（生成、类型标记、可变性）如何与单个 8 字节句柄中的板索引配合的强有力的参考，明确地引用先例。 (2) **MMTk 的模块化 GC 接口** 是黄金标准架构：即使 Mochi 将从单个标记-清除开始，MEP-41 也应该将槽生命周期 API 描述为“特征”，VM 可以实现多种方式（立即释放、隔离、标记-清除、未来 LXR 风格的混合 RC），因此该设计不会过度适合当今的收集器。 (3) Valhalla 的 **扁平值类** 正是 Mochi 小记录类型所需的模式，将它们内联到包含的 arena 插槽中，而不是分配单独的单元格。 

---

 ## §9。 内存安全的形式化验证

 **RustBelt（POPL 2018，基础）。** 基于 Iris 的 Coq 证明 λRust 的语义健全性 + 不安全 Rust 库的语料库。 下面一切的基础。 
网址：https://plv.mpi-sws.org/rustbelt/

 **RefinedRust (PLDI 2024)。** *安全和不安全* Rust 的基础半自动化功能正确性验证，具有针对基于 RustBelt 的模型经过验证的完善类型系统（在 Rocq 中）。 使用 RustHorn 风格的预言变量（“借用名称”）来推理`&mut T`。 
网址：https://iris-project.org/pdfs/2024-pldi-refinedrust.pdf

 **Aeneas.** 通过 LLBC 中间语言将安全的 Rust MIR 翻译为纯 λ 演算； F*、Coq、HOL4、**Lean** 的后端。 ICFP 2024 添加了符号借用检查器的健全性证明（`Sound Borrow-Checking for Rust via Symbolic Semantics`）。 **工业上用于 Microsoft 的 SymCrypt 移植，从 C 到经过验证的 Rust。**
 网址： https://aeneasverif.github.io/ 、 https://github.com/AeneasVerif/aeneas 、 https://lean-lang.org/use-cases/aeneas/ 、 https://arxiv.org/abs/2206.07185

 **Verus.** Rust 语法超集`forall/exists/requires/ensures`，通过Z3放电。 验证不安全代码，仅单态。 
网址：https://verus-lang.github.io/verus/guide/

 **Creusot.** 通过 Pearlite 规范语言对 Rust 安全进行演绎验证。 

**Kani.** 有界模型检查； 验证 Rust UB 和用户断言的子集。 用于 Firecracker、s2n-quic、Hifitime。 

**AWS 标准库验证工作。** 使用 Verus + Creusot + Kani 验证 Rust stdlib 的跨工具工作； 基石社区目标。 
网址：https://rust-lang.github.io/rust-project-goals/2024h2/std-verification.html

 **Iris-Wasm / Iris-MSWasm。** 完整 Wasm 1.0 和 MSWasm 的分离逻辑； 提供强大的能力安全证明（OOPSLA 2024）。 

**hax.** 对安全关键型 Rust 进行交叉验证（F*、Coq、EasyCrypt、Lean）验证（2025 年论文）。 
网址：https://eprint.iacr.org/2025/142.pdf

 **Mochi 适应：** vm3 足够小，Iris 式分离逻辑模型对于 MEP-41 *未来的工作*来说是现实的。 最容易引用的类似物是 **Iris-MSWasm**，因为 MSWasm 的句柄语义在道德上与 vm3 的相同。 明确形式正确性的故事：定义 vm3 的一个小型 λ 演算模型（称为 λvm3），在操作上描述句柄/竞技场/生成，并在 MEP-41 §7（“未来的工作”）中明确指出，这可以以 Iris-MSWasm 的风格提升到 Iris。 对于工业故事，请参阅 Aeneas + SymCrypt，这是现有的证据，证明“生产中用于内存安全关键代码的 Rust 验证”是真实的，而不是理想的。 

---

 ## §10。 VM 的 Spectre/瞬时执行缓解措施

 **V8 已发布的纯软件缓解措施的撤退。** V8 团队得出的结论是，“纯软件”Spectre 缓解措施具有无限的复杂性和持续的维护成本（例如，后来的编译器优化已经默默地撤消了早期的缓解措施）。 降低计时器分辨率+禁用 SharedArrayBuffer 是紧急措施； 他们明确指出*某些 Spectre 变体（尤其是 v4）无法在软件中缓解*。 该策略以 V8 沙箱（进程内部隔离）为中心，因此 Spectre 泄露的秘密无法到达操作系统资源。 
网址：https://v8.dev/blog/spectre

 **Switchpoline (ASIA CCS 2024)。** ARMv8 JIT 缓解措施，将间接分支重写为直接分支。 SPEC CPU 2017 平均开销为 1.8%，每个新目标的 JIT 成本为 5μs。 
网址：https://www.misc0110.net/files/switchpoline_asiaccs24.pdf

 **SpecASan (ISCA 2025)。** 使用 ARM MTE 将标记检查扩展到*推测性*执行路径，未通过 MTE 检查的推测加载将延迟到提交。 关闭一类 Spectre 漏洞，同时保留猜测性能。 
网址：https://dl.acm.org/doi/10.1145/3695053.3731119

 **“你还举起吗？” (POPL 2025).** 编译器级定理，说明哪些 Spectre 安全属性可以通过优化传递降低性能。 

**分支权限注入 (USENIX Security 2025)。** 新 Spectre v2 变体； 缓解景观现在需要每个微架构 IBPB + IBRS + retpoline + RSB Stuffing + STIBP。 

**Mochi 适配：** 这是最重要的“你不必构建什么”线程。 *vm3 托管在 Go 上，目前没有 JIT。* 只要这一点成立，Mochi 的 Spectre 暴露就是 Go 编译器发出的任何内容，这意味着 MEP-41 可以支持 Go 团队的缓解故事。 当 JIT 落地时，V8 团队的教训是唯一需要内化的教训：**不要投资于 JIT 发射的 Spectre 防御； 相反，让运行时沙箱变得更强大，以便 Spectre 泄漏被限制在用户 Mochi 堆上。** 这主张预先提交 CHERI/MSWasm 风格的句柄模型：*如果未来的 Spectre 从 Mochi 竞技场泄漏原始字节，那么如果没有可伪造的句柄来解释它们，这些字节仍然什么都不是。*

 ---

 ## §11。 行业调查和政策

**微软重申“~70%”。** 2025 年 11 月 Microsoft SFI 报告重申，微软解决的 CVE 漏洞中有 70% 是内存安全漏洞。 Surface 正在发布基于 Rust 的 UEFI 固件和 Rust Windows 驱动程序。 ICSE 2025 Microsoft 研究论文，关于 LLM 辅助内存安全注释/Rust 移植。 
网址：https://blogs.windows.com/windowsexperience/2025/11/10/advancing-security-with-windows-and-surface-microsoft-sfi-report-nov-2025/

 **Android：内存安全错误率低于 20%（2025 年 11 月）。** 从 2019 年的 76% → 预计到 2024 年底将达到 24% → 2025 年低于 20%（有史以来第一次）。 绝对数量：2019 年为 223 → 2024 年 <50。 **“Rust 代码与 C/C++ 相比，内存安全漏洞密度减少了 1000 倍”**。 Rust 更改的回滚率降低了 4 倍，代码审查时间减少了 25%。 第一个险些发生的 Rust 内存安全漏洞（CrabbyAVIF 中的线性溢出，CVE-2025-48530）被 Scudo 保护页面渲染为不可利用。 
网址：https://security.googleblog.com/2025/11/rust-in-android-move-fast-fix-things.html，https://thehackernews.com/2025/11/rust-adoption-drives-android-memory.html

 **CISA 路线图截止日期：2026 年 1 月 1 日。** 联合指南“内存安全路线图案例”（CISA + NSA + FBI + 五眼联盟）； 要求软件制造商在 **2026 年 1 月 1 日**之前发布内存安全路线图。 豁免 2030 年 1 月 1 日之前停产的产品。2025 年 6 月：CISA + NSA 关于 MSL 采用的附加联合指南。 
网址： https://www.cisa.gov/case-memory-safe-roadmaps 、 https://www.cisa.gov/news-events/alerts/2025/06/24/new-guidance-released-reducing-memory-lated-vulnerability 、 https://www.cisa.gov/news-events/news/cisa-nsa-fbi-and-international-cybersecurity-authorities-publish-guide-case-memory-safe-roadmaps

 **NSA“内存安全语言：减少现代软件开发中的漏洞”（2025 年 6 月 23 日，U/OO/172709-25）。** 支持通过构造或硬件功能实现内存安全 (CHERI)； 强调语言级保护而不是开发人员纪律。 
网址：https://media.defense.gov/2025/Jun/23/2003742198/-1/-1/0/CSI_MEMORY_SAFE_LANGUAGES_REDUCING_VULNERABILITIES_IN_MODERN_SOFTWARE_DEVELOPMENT.PDF

 **欧盟网络弹性法案 (CRA)。** 到 2027 年欧盟市场上数字产品的网络安全要求。 

**Mochi 适应：** 政策环境免费向 MEP-41 提供其动机段落。 Mochi 通过构造“已经”是内存安全的（没有`unsafe`在用户代码中）和 Go 托管； MEP-41 应该将自己定位为“让 Mochi 可信地声称遵守 CISA 2026 年 1 月路线图和 NSA 2025 年 6 月指南的神器，而无需挥手。” 借用 Google Android 的 *1000× 密度降低框架*，这就是为什么“内存安全”值得一个编号的 MEP 的修辞钩子。 

---

 ## §12。 Use-After-Free 防御（与 vm3 的生成标签最相关）

 **MarkUs（Ainsworth 和 Jones，2020 年）及其 2024 年评估。** 隔离 + GC 式的活性检查：释放的内存在没有指针到达之前无法重用。 CAMP（USENIX Security 2024）测量了约 10% 的开销，但发现 MarkU 错过了 14 个现实世界 UAF CVE 中的 6 个。 
网址：https://users.cs.northwestern.edu/~simonec/files/Research/papers/MODERN_USENIXSECURITY_2024.pdf

 **MiraclePtr / BackupRefPtr (Chrome)。** 引用计数`raw_ptr<T>`在 PartitionAlloc 上； 隔离+毒药（0xEF…EF）释放内存`raw_ptr`仍然存在。 2023 年 6 月在所有平台上全面推出。自 2024 年 7 月起，受 MiraclePtr 保护的 UAF *不再被 Chrome VRP 视为安全漏洞*。 5–6.5% 内存开销。 2024 年 5 月，绕过了 100,115 美元（29 位引用计数溢出）； 绕过需要一个单独的竞争条件原语，因此障碍是巨大的。 
网址： https://chromium.googlesource.com/chromium/src/+/main/base/memory/raw_ptr.md 、 https://security.googleblog.com/2022/09/use-after-freedom-miracleptr.html 、 https://www.securityweek.com/google-improves-chrome-protections-against-use-after-free-bug-exploitation/

 **Scudo 强化分配器（Android 自 11 起默认使用，Fuchsia）。** 堆块具有受校验和保护的标头； 小学/中学班级划分； 集成 GWP-ASan（概率保护页采样器，默认情况下为 1/5000，每个进程约 70 KiB 额外 RAM）。 MTE 感知：用途`PROT_MTE`和每个分配的随机标签。 USENIX WOOT 2024 展示了两种针对 Scudo 的利用技术； 一个已修补，另一个是大块处理的基础。 
网址： https://llvm.org/docs/ScudoHardenedAllocator.html 、 https://source.android.com/docs/security/test/scudo 、 https://llvm.org/docs/GwpAsan.html 、 https://www.usenix.org/conference/woot24/presentation/mao

 **生产中的 GWP-ASan（Trail of Bits，2025 年 12 月 16 日）。** 建议用于生产中的漏洞检测，而不仅仅是查找错误。 
网址：https://blog.trailofbits.com/2025/12/16/use-gwp-asan-to-detect-exploits-in-product-environments/

 **在野外部署的世代标记。** vm3 的 12 位世代标签在以下方面具有直接先例：Vale 的世代参考（第 3 节中介绍）、MIE 的 4 位硬件标签（第 2 节）以及 MiraclePtr 的延迟重用隔离区（每个“隔离”插槽在功能上都是具有尚未递增世代的插槽）。 

**Mochi 改编：** vm3 处于该文献的最佳位置。 MEP-41 设计应明确列举：

 1. **生成宽度预算。** 12 位 = 每次过时访问的 1/4096 冲突概率。 MIE使用4位硬件（1/16）； 软件可以提供更多。 记录权衡并考虑 16 位。 
2. **隔离空闲。** 不是在生成碰撞后立即重新发出插槽，而是可以选择将其保存在长度为 N 的每个竞技场空闲列表环形缓冲区中。这是软件中的 MiraclePtr/MarkUs，鉴于平板已经被管理，因此是免费的。 
3. **概率保护页面（GWP-ASan 模拟）。** 将每个第 N 个句柄分配到一个 *保护板* 中，其单元布局是每个插槽一个，且具有中毒的邻居； 任何越界索引都会立即出现故障。 由于 arena 是由软件管理的，所以 Go 很便宜。 
4. **类型隔离的竞技场（Apple xzone 类似）。** 每种 Mochi 类型都有一个竞技场，即使在一代冲突时也能防止类型混淆。 这*已经*由 vm3 的“类型化 Go 分配区域”暗示，MEP-41 应该明确地将其称为安全属性，而不仅仅是分配器效率属性。 
5. **作为侧通道保护秘密的生成（Apple TCE 模拟）。** 禁止用户代码观察或比较原始生成数； 只有运行时的 deref 操作码才会进行比较。 这是 MEP-41 可以做出的*最新颖的*贡献，没有其他人将标签保密性执行课程干净地应用到软件处理方案中。 
6. **CrabbyAVIF 课程（2025 年 11 月）。** 即使在“内存安全”语言中，解析器中的线性算术错误也可能会产生可写的越界索引； 深度防御（Scudo 保护页面、生成碰撞、类型隔离的区域）是保证 Android 安全的因素。 Mochi 不应假设静态类型安全会消除*运行时*深度防御。 

---

 ## 结束 MEP-41 的元观察

 三个线程主导其他一切，并且应该锚定文档：

 1. **代际参考思想（Vale、MIE、MiraclePtr）正在跨硬件、浏览器和学术语言同时融合。** vm3 独立地得出相同的答案。 MEP-41 很好地引用了这三者作为现有技术，并声称 Mochi 是第一个干净利落地做到这一点的 *VM*（相对于硬件、分配器或编译器）。 

2. **作为正交轴的模式/功能（OxCaml、Scala Caprese、Pony）是在基础 VM 之上分层可选安全性的正确设计词汇**，而无需分叉类型系统。 

3. **CISA 2026 年 1 月 1 日截止日期 + Apple MIE 发货 + Android <20% 内存错误使得 2026 年第一季度至第二季度成为发布的最佳窗口。** 政策和行业推动力异常强劲； MEP-41 应该在框架新鲜时着陆。
