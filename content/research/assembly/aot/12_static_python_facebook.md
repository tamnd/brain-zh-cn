---
title: "静态 Python、Cinder 和 CPython 的复制和修补 JIT"
description: "Meta 的类型化 Python 子集可以感知 AOT、Cinder JIT 和 CPython 3.13+ 的实验性复制和修补 JIT。"
tags: ["native-codegen", "aot"]
weight: 120
date: 2026-05-18T18:12:07+07:00
---

## §1 出处

 - Cinder：https://github.com/facebookincubator/cinder（Meta 的 CPython 分支）
 - CinderX（扩展形式）：https://github.com/facebookincubator/cinderx
 - 存储库中的静态 Python 文档：https://github.com/facebookincubator/cinder/blob/cinder/3.8/CinderDoc/static_python.rst
 - Meta 的“Python 3.12 功能”工程博客（hooks 登陆）：https://engineering.fb.com/2023/10/05/developer-tools/python-312-meta-new-features/
 - CPython JIT PEP 744：https://peps.python.org/pep-0744/
 - 复制和补丁论文：Xu 和 Kjolstad，“复制和补丁编译”（OOPSLA 2021，https://fredrikbk.com/publications/copy-and-patch.pdf）
 - 作者：Meta 的 Instagram 的 Cinder/Static Python 和 Python 基础设施团队（Carl Meyer、Itamar Ostrcher、Dino Viehland 等）； CPython 3.13 JIT 由 Brandt Bucher 和 Ken Jin 基于 Xu/Kjolstad 的研究构建。 

## §2 架构

 三个相关但不同的系统位于“元和朋友正在使 Python AOT 可用”的保护伞下：

 **Cinder** 是 Meta 的 CPython 分支。 它包含：

 - 将 Python 字节码编译为本机 x86_64 的一次方法 JIT。 
- 静态Python：更严格的类型子集，可以绕过Python 的动态调度开销。 
- 不朽对象机制（PEP 683，上游到 3.12），将引用计数与永久存在的对象解耦。 
- 并行垃圾收集器和轻量级框架实现（不与上游兼容）。 

**静态 Python** 是与 Mochi 最相关的部分。 它是一个实验性的替代字节码编译器，具有以下管道：

 1. 源包含 PEP 484/526 类型注释。 
2. 静态 Python 编译器读取这些注释，并且在它们“受信任”的地方（静态 Python 模块上的注释，或者它知道其布局的 stdlib 类型上的注释），它会发出绕过常规字节码的专用字节码。`LOAD_ATTR`机械。 
3. 对于属性访问，它在编译时计算插槽偏移量（静态 Python 自动对类进行插槽化）并发出单个索引加载而不是字典查找。 对于方法调用，它使用 C 级调度。 对于已知基元类型的算术，它会发出类型化字节码，将 1:1 映射到 JIT 中的机器操作。 
4. Cinder JIT 使用此字节码并为类型化路径生成接近本机速度的代码，对于非类型化转义则回退到常规 Python 语义。 

静态 Python 不是一种独立的语言；它是一种独立的语言。 它是编译器可以证明的常规 Python 的子集。 同一进程中的无类型Python仍然可以工作，并且可以自由调用静态Python。 

**CinderX** 与重新打包为 CPython 扩展模块的机器相同。 CinderX 1.x 支持 CPython 3.10–3.12，并对 Meta 的分支进行了补丁； 针对 CPython 3.14 的 CinderX 发布是第一个无需任何运行时分支即可运行的版本。 

**CPython 3.13 实验性 JIT** 在架构上与 Cinder 无关，但解决了一个相邻的问题。 PEP 744 引入了使用复制和修补编译的 JIT：构建时工具（在 CPython 自己的构建期间）将一组微操作编译为每个架构的机器代码模板，并在运行时 CPython 通过修补具体操作数将模板缝合在一起。 没有传统的优化器通道； JIT 本质上是一个模板实例化引擎，这就是它体积小且编译速度快的原因。 CPython 3.14（2025 年 10 月）和 3.15（开发中）与现有的专用自适应解释器一起继续完善此 JIT。 

## §3 目标和平台（2026 年 5 月）

 Cinder/CinderX：仅在生产中使用 linux-x86_64。 Meta 尚未承诺其他目标，因为 Instagram 运行在 Linux/x86_64 上。 JIT 是特定于 x86_64 的。 

CPython 3.13+ JIT：Tier-1（linux-x86_64、linux-aarch64、macos-arm64、windows-x86_64）、一些 Tier-2 平台、每个 PEP 744 一个 Tier-3 平台。复制和修补设计使添加架构比传统 JIT 更容易，因为每个架构的工作是“使用以下命令编译此 C 代码”`__attribute__((preserve_none))`”，LLVM 就是这样做的。

 静态 Python 的二进制足迹主要由 CPython 本身主导； 静态 Python 不会生成独立的可执行文件。 要获得独立的二进制文件，您可以将静态 Python 与 PyInstaller、Nuitka 或打包工具结合起来。 有趣的研究主题是静态 Python 的专用字节码是否可以为生成本机二进制文件的 AOT 编译器提供支持，但 2026 年 5 月还没有这样的工具发布。 

## §4 运行时

 Cinder 捆绑了修改后的 CPython 运行时：

 - CPython 的引用计数 GC 加上 Meta 的并行 GC（默认关闭）。 
- Cinder JIT（基于方法，仅限 x86_64）。 
- 不朽物体机械。 
- 所有 CPython 的 stdlib。 

CPython 3.13+ 与 JIT 捆绑了一个 CPython 运行时和一个小型 JIT 蹦床； JIT 本身是编译到解释器中的数百 KB 生成的机器代码模板。 

FFI：适合所有人的 CPython C API； PyO3 (Rust)、pybind11 (C++)、ctypes、cffi 用于更高级别的绑定。 

Hello-world 二进制大小对于这些系统中的任何一个都没有意义，因为它们都没有作为独立的可执行文件提供。 CPython 本身加上 stdlib 大约为 10 MB； 一个简单应用程序的 PyInstaller 捆绑包约为 10–30 MB。 

## §5 状态（2026 年 5 月）

 CinderX 正在“积极开发”，每周都会发布 PyPI。 它在 Meta 的生产中用于 Instagram Django 服务（现有最大的单个 Django 部署之一）。 它对于外部用户来说显然是实验性的。 战略方向是尽可能进行上游集成（不朽对象 PEP、观察者、向量调用入口点挂钩都在 3.12 中实现）加上其余部分的扩展模型。 

CPython 3.13 的复制和补丁 JIT 于 2024 年 10 月发布，标记为实验性； 3.14（2025 年 10 月）和 3.15（2026 年 10 月开发中）保持实验性，但缩小了与专用解释器的性能差距，同时增加了热数字循环的加速。 PEP 744 明确指出，JIT 目前与现有解释器的性能大致中立，但它是未来优化的基础。 

性能：据报道，在微基准测试中，静态 Python 属性访问比无类型 Python 快 7 倍。 端到端 Instagram 制作的胜利以个位数百分比报告，这意味着在 Meta 规模上绝对可以节省大量成本。 CPython 3.13 JIT 的胜利平均而言不大，但在架构上意义重大。 

已知限制：Cinder 仅限 x86_64-Linux； 静态 Python 需要选择加入模块级注释（`import __static__`）并且有自己微妙的语义分歧（不可变模块，自动插槽）。 如今，两者都没有生成独立的本机二进制文件。 

## §6 Mochi 适配说明

 静态 Python 是应用到动态语言的“类型化子集支持本机速度编译”的最接近的案例研究。 Mochi 已经是静态类型的，所以 Static Python 的大部分问题都是通过构造来解决的。 相关的教训更加微妙：

 - 如果 Mochi 添加动态功能（例如，`any`类型、动态调度）。 MEP-42 应设计 AOT 路径，以便非类型化逃生舱口可以与类型化核心进行互操作。 
- Mochi 的编译时槽解析（静态 Python 的“属性访问是单个索引加载”）`runtime/vm3`访问器已经通过 MEP-40 竞技场进行了操作。 胜利是真实的，应该锁定。 
- 自动插槽和不可变模块是任何静态类型语言的良好默认设置。 Mochi 已经有等效的东西（没有猴子修补类型），所以这不是问题。 
- 复制和补丁编译是完整 LLVM 后端和纯解释器之间的一个有趣的中间路径。 CPython 3.13 JIT 表明您只需很少的工程就可以从小型、快速编译的模板中获得可用的本机代码。 对于 Mochi 来说，这可能是添加 JIT 的一种方法`runtime/vm3`在未来的 MEP 中，无需将 LLVM 作为运行时依赖项。 
- Instagram 的生产获胜模式（规模化增量收益复合）强化了 MEP-42 不一定要提供 Rust 级的性能才有价值； 即使是适度的常数因子胜利对于 Mochi 的批处理和 CLI 工作负载也很重要。 

受影响的 Mochi 文件：长期`runtime/vm3/jit_cap/`可以托管复制和修补 JIT； 近期，Mochi 现有的类型化字节码 (MEP-40) 已经是 Static Python 必须设计的内容。 

## §7 MEP-42 的开放问题

 1. Mochi 是否需要为转义静态类型系统的代码提供后备执行路径？ 
2. 考虑到它避开了 LLVM 作为运行时，复制和修补对于未来的 Mochi JIT 来说是一个严肃的选择吗？ 
3. Mochi 是否应该公开“静态模式”并进行更严格的检查（不`any`，没有动态导入），可以实现更积极的 AOT 优化？ 
4. 元教训：将运行时作为扩展而不是分叉提供。 麻糬的`runtime/vm3`应该保留其他工具可以嵌入的库，而不是成为 Go 运行时的分支。
