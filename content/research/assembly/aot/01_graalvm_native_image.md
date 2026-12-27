---
title: "GraalVM 原生镜像"
description: "封闭世界 AOT 编译，将托管 JVM 应用程序转换为独立的本机可执行文件。"
tags: ["native-codegen", "aot"]
weight: 10
date: 2026-05-18T18:05:41+07:00
---

## §1 出处

 - 项目主页：https://www.graalvm.org/（原生镜像参考手册位于 https://www.graalvm.org/latest/reference-manual/native-image/）。 
- 源存储库：https://github.com/oracle/graal（本机映像/SubstrateVM 树位于 https://github.com/oracle/graal/tree/master/substratevm）。 
- 基础论文：Wuerthinger 等人，“初始化一次，快速启动：构建时的应用程序初始化”(OOPSLA 2019)。 早期的“One VM to Rule Them All”（Onward！2013）描述了 Truffle/Graal 部分评估管道，该管道成为 GraalVM 的其余部分。 
- 发布日历：https://www.graalvm.org/release-calendar/。 2026 年 5 月的当前版本是 JDK 25 支持的 25.x 分支（GA 2025 年 9 月 16 日），每月功能发布从 25.1 开始。 请参阅 https://www.graalvm.org/release-notes/JDK_25/ 和 InfoWorld 报道 https://www.infoworld.com/article/4061937/graalvm-25-arrives-backed-by-jdk-25.html。 作者：Oracle 实验室（Thomas Wuerthinger、Christian Wimmer、Codrut Stancu、Doug Simon、Lukas Stadler 等）。 

## §2 架构

 Native Image 是一个封闭世界的 AOT 管道。 构建接收一个入口点类和一个显式类路径/模块路径。 然后它：

 1. 通过 SubstrateVM 自己的类加载层加载类，并运行点分析来计算每个可访问的方法、字段、类型和资源（“宇宙”）。 
2. 在构建时初始化一组可配置的类，将它们的堆快照到映像中。 反射、JNI、资源和动态代理必须通过可达性元数据 (META-INF/native-image/...) 声明或使用跟踪代理发现。 最近的版本发布了一个新代理，该代理在本机映像本身内部运行（而不是在 HotSpot 上），因此元数据反映了实际的 SubstrateVM 行为。 
3. 通过 Graal 编译器 IR（节点海图）降低可达方法。 用于 HotSpot JIT 的相同 Graal 后端在 AOT 模式下针对此封闭图运行。 GraalVM 25 默认启用全程序稀疏条件常量传播以获得更清晰的指向，并在早期的 Graal 神经网络分析器 (-O3) 之上提供基于 XGBoost 的静态分析推理模型。 
4. 为主机三元组发出本机目标代码，将其与 SubstrateVM 运行时（GC、调度程序、监视器、堆栈遍历器、JFR 等）链接到单个 ELF/Mach-O/PE 可执行文件中，可以选择作为可从 C 使用的共享库 (--shared)。 

该管道在设计上是整个程序的封闭世界。 开放世界动态（自定义类加载器、任意反射、代理附加）故意超出范围或仅限于声明的元数据。 

## §3 目标和平台（2026 年 5 月）

 第 1 层目标：linux-amd64、linux-aarch64、darwin-amd64、darwin-arm64、windows-amd64。 Linux musl 静态构建支持 --static --libc=musl，生成不依赖 glibc 的完全静态 ELF 二进制文件。 

交叉编译受到官方限制：默认情况下，本机映像是主机目标，Oracle 建议在与目标相同的 OS/ISA 上运行构建器。 交叉构建通常是通过在匹配容器内运行构建器来完成的（例如开发人员 Mac 上的 linux/arm64 Docker）。 不存在 Zig 风格的“单二进制交叉编译器”； SubstrateVM 依赖主机 C 工具链进行链接。 

链接模式：默认针对系统libc动态链接； --static 或 --static-nolibc 表示完全静态； --shared 发出带有 C 可调用入口点 (@CEntryPoint) 的 libfoo.so/.dylib/.dll。 

## §4 运行时

 Native Image 带有内置于 SubstrateVM 中的经过修剪的 JDK 运行时。 捆绑的部分是：

- 垃圾收集器。 默认为“Serial GC”（分代停止世界复制收集器）； G1 自 23 起在 Oracle GraalVM 中可用。还有一个适用于短期工作负载的 Epsilon（无操作）GC。 
- 基于平台线程和内部调度程序构建的线程运行时； Project Loom 中的虚拟线程在 SubstrateVM 上工作。 
- 使用 --pgo、JFR 时的底层类元数据、异常表、JIT 风格的去优化元数据，以及（可选）Truffle 多语言引擎（如果链接了 Truffle 语言）。 
- FFI 通过外部函数和内存 API (FFM) 以及通过 Native Image 的 @CFunction/@CEntryPoint 以及旧版 JNI。 

2026 年 5 月，使用默认 GC 的 linux-amd64 上的 CLI 的 Hello-world 二进制大小大约为 8-12 MB，使用 --gc=epsilon 加上积极的修剪和 UPX 则为 4-6 MB。 静态 musl 构建增加了大约 1 MB。 与 JVM-on-HotSpot 部署（仅 ≥40 MB JDK）相比，这很小； 与 Go 或 Rust hello-world (1-3 MB) 相比，它仍然很大，因为 SubstrateVM 捆绑了 JDK。 

## §5 状态（2026 年 5 月）

 GraalVM 25（2025 年 9 月）是当前的 LTS 对齐线； 现在每月发布一次节奏。 生产用户包括 Spring Boot 3（一流的 Native Image 支持）、Micronaut、Quarkus、Helidon 和 Oracle 自己的云服务。 采用主要集中在需要 100 毫秒以下冷启动和约 50 MB RSS 的 JVM 微服务，而不是 JVM 的 1-2 秒冷启动。 

历史上，在长时间运行的工作负载上，峰值吞吐量落后于 C2/Graal JIT 10-25%，因为 AOT 编译器看不到运行时配置文件。 Profile-Guided Optimization (--pgo) 和新的基于 ML 的静态分析器缩小了这一差距； -O3 与 PGO 在多个基准微服务上达到了同等水平。 

已知限制：封闭世界是严格的； 在运行时合成字节码的库（Byte Buddy、经典 Hibernate）需要解决方法； 对于复杂的应用程序，代理运行是强制性的； 大型应用程序的构建时间是几分钟，而不是几秒。 Oracle 还改变了策略，逐步减少 Java SE 产品中的 GraalVM，但将其作为独立产品和社区版保持活跃（请参阅 https://adtmag.com/articles/2025/09/30/oracle-shifts-graalvm-focus-away-from-java.aspx）。 

## §6 Mochi 适配说明

 Mochi 已经是一个封闭世界的编译器（用户传递根文件，编译器遍历模块图）。 Native Image 模式是 Mochi-to-native 应该是什么样子的最接近的生产示例：

 - 麻糬可以保留`compiler3`作为 IR 制作人，但在之后引入 SubstrateVM 风格的“图像编写器”通行证`runtime/vm3`最终化将常量值堆快照到二进制文件的只读数据部分，就像 Native Image 快照构建时初始化的类一样。 这消除了启动工作。 
-可达性元数据模式（在 JSON 中声明反射/资源配置）是 Mochi 支持的一种干净方式`runtime/import`或数据集嵌入而不放弃封闭世界分析。 
- 两种模式运行时（串行 GC 与 Epsilon）是一个有用的模板：Mochi 可以提供默认的竞技场或跟踪 GC 以及选择加入`--gc=none`对于短暂的 CLI。 
- 构建时类初始化巧妙地映射到 Mochi 的编译时`let`评估; 二进制文件以同样的方式携带预评估的常量。 

受影响的麻糬地区：`runtime/vm3`其竞技场需要可序列化的图像格式，并且`compiler3`将获得一个“本地发射”阶段，为 LLVM 或系统 C 编译器提供支持。 

## §7 MEP-42 的开放问题

 1. Mochi是否想要严格的封闭世界（禁止运行时`eval`/编译模式下的动态导入）或跟踪代理逃生舱口？ 
2.默认使用Static-libc（musl），还是依赖主机glibc？ 
3. MEP-42 是否应该暴露`--shared`模式发出一个 C 可调用的 Mochi 库，镜像 Native Image 的 @CEntryPoint？ 
4. 构建时评估应该有多积极？ Native Image 的“构建时初始化”导致了众所周知的可移植性错误； Mochi 必须决定在哪里划清界限。 
5. PGO：我们想要一个`mochi run --collect-profile`喂养模式`mochi build --pgo`，镜像 Native Image 的配置文件管道？
