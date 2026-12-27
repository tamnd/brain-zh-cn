---
title: "设计理念"
description: "Mochi-to-C 转译器背后的五个指导原则（规范优先、无聊的 C、无 ABI 惊喜、可移植性高于性能、可验证的输出），以及运行时形状和示例 C 输出。"
tags: ["c-target", "research", "mep-45"]
weight: 2
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 02，设计理念

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

本注释记录了 C 目标设计时应遵循的*原则*，
 在触及任何代码之前编写，以便可以实现
 后来对他们进行了审计。 这一哲学源自三个地方：
 语言表面（注01），Mochi项目自己现有的
 优先事项（`README.md`“小型、静态类型、……零依赖单一
 二进制，......为清晰度、安全性和表现力而构建”），以及现代
 背景研究人员正在收集的最新技术。 

## 1. 为什么选择 C 目标

 Mochi → C 转译器值得构建有五个具体原因
 到 2026 年，即使 Mochi 已经拥有快速字节码虚拟机和 JIT：

 1. **AOT 分布。** C 输出为 Mochi 程序提供了无阻碍的
 每个三元组上单个静态链接的本机二进制文件的路径
 用户的C编译器支持，Linux amd64/arm64，macOS arm64，Windows
 x64、FreeBSD、wasm32-wasi 和基于 Go 的 vm3 的嵌入式目标
 无法访问（微控制器、内核、虚拟机管理程序、受限
 Go 运行时不受欢迎的环境）。 
2. **较小的工件。** 链接的本机二进制文件，仅提取
 对于 hello-world，它实际使用的运行时对象可能约为 100 KB； 一个
 Go-运行时二进制文件不能。 对于 CDN 部署的脚本和
 未来的“冰箱上的麻糬”故事。 
3. **冷启动延迟。** Native C，具有静态链接的初始堆，
 在 <1 毫秒内开始。 Mochi VM 冷启动由 Go 运行时主导
 初始化。 这对于无服务器和 CLI 的使用很重要。 
4. **与本机 C 库互操作。** C 发射后端可以`#include`并调用 libcurl、libsodium、libsqlite、BLAS 等，无需
 的编组成本`import go`。 这解除了系统编程的障碍
 VM 目标无法达到的用例。 
5. **替代的可验证降低。** 威胁模型文档名称
 验证者作为策略的单点。 进行*第二次*降低
 路径（vm3 字节码和 C 源代码）是针对
 验证者盲点：两条路径中都存在的错误是真正的语义
 错误，而不是降低错误。 

这些原因不会覆盖 VM。 他们使 C 成为额外的输出
 用户在构建时选择的目标（`mochi build --target=c
 hello.mochi`)，与 Go 的构建或解释为用户的方式相同
 更喜欢。 

## 2. 非目标

 C 目标故意**不**尝试做的事情：

 - **将 VM 替换为规范运行时。** VM 保留
 热迭代、REPL、代理沙箱和验证字节码位置。 的
 C 目标用于 AOT 运输。 
- **在多兆字节程序上匹配 VM 的启动成本。** 优化的 C
 链接时间将慢于`mochi run`。 
- **将 C 级 UB 暴露给用户代码。** 编译为 C 的 Mochi 程序
 必须在源语言级别保持内存安全：每次取消引用
 是边界检查的，每个联合访问都是标签检查的，每个`int`调试版本中的溢出陷阱。 
- **成为“Mochi 作为 C 库”嵌入 API。** 这是一个不同的 MEP。 
C 目标*发出* C，它不是 C 调用者调用 Mochi 的 API
 临时的。 
- **对第一个版本中的每个语言功能进行编码。** 分阶段
 环保部的计划明确推迟`generate`, 全程代理, 全程
 数据记录和`import go|python|typescript`FFI 到后期阶段。 的
 第一艘船是 *Mochi-Core* 子集，覆盖约 80% 的 SPOJ
 语料库。 

## 3. 五项指导原则

 ### 3.1 规范优先

 每个代码生成规则在发布之前都会记录在 MEP 正文中
 已实施。 环境保护部为审查单位； 代码登陆 PR
 引用他们实施的 MEP 部分。 这就是“规范同步”规则
 已经强加在 Mochi MEP 语料库上（记忆`feedback_spec_in_sync`）
 它从零天开始适用于 MEP-45。 

### 3.2 无聊的C

 我们发出的 C 应该看起来像一个有能力的人会写的东西，
 不像字节码扁平化器的难以理解的输出。 具体来说：

 - 命名为当地人，而不是`t1`,`t2`,`t3`。 
- 指向源代码行的注释（`// from main.mochi:42`）。 
- 每个 Mochi 函数一个 C 函数，而不是一个巨大的蹦床。 
-C 控制流程（`if`,`for`,`while`）用于 Mochi 控制流程。 
- 没有转到除了`break`/`continue`到标记的封闭环，以及
 用于 setjmp/longjmp 发挥作用的异常展开。 

这是不容协商的：C 目标也是一种教学工具、一种调试工具
 援助，以及为需要读取输出的用户提供的紧急出口路线。 
尼姆的`nimcache`输出和 Vala 的 C 输出都表明这是
 可以实现的。 

### 3.3 C ABI 中没有什么意外

 运行时是一个库（`libmochi.a`/`libmochi.so`）具有稳定的
 标头（`mochi.h`）。 发出的用户代码链接到它。 标题是
 *合同； 应用语义版本控制并且 MEP 主体修复了
 v1 表面。 

### 3.4 可移植性与性能之间的冲突

 第一个版本的目标是*每个三重 zig cc 支持的正确性*。 
目标变为绿色后，性能来自第二次传递。 这个
 排序很重要，因为 CI 矩阵会捕获可移植性错误，
 稍后添加可移植性需要重写性能工作
 变得更难。 （记忆`feedback_umbrella_phase_targets`: 一把雨伞
 仅当矩阵中的每个目标均为绿色时，阶段才会落地。）

 ### 3.5 C 输出是可验证的

 每个 C 输出都应在以下条件下编译：

 -`-std=c23 -Wall -Wextra -Wpedantic -Werror`-`-fsanitize=address,undefined`-`-D_FORTIFY_SOURCE=3`-`-fstack-protector-strong`没有警告，在（gcc-15，clang-19，zig cc 0.16）的矩阵上。 任意
 警告表明代码生成中的错误，而不是用户代码的功能。 
CI 门在 BG 语料库上强制执行此操作。 

## 4.运行时的形状

 运行时分割是设计的主要杠杆。 目前的计划，之前
 背景研究成果落地，是：

 - **mochi-core**：GC、值标记、列表、地图、集合、字符串、时间、
 持续时间、错误、恐慌、基于 longjmp 的 try/catch、打印、格式。 
- **mochi-query**：数据集、分组、排序、连接、设置操作； 装载机（CSV，
 JSON、JSONL、YAML、Parquet 存根）。 
- **mochi-net**：获取（libcurl）、生成（提供者垫片）、webhook
 帮手。 
- **mochi-stream**：流/代理调度程序、光纤池、通道。 
- **mochi-logic**：事实、规则、查询引擎（半天真的评估）。 
- **mochi-ffi-go**、**mochi-ffi-python**、**mochi-ffi-ts**：可选
 sidecar 进程（每种主机语言一个二进制文件）说同样的话
 现有 Go 运行时使用的 JSON-over-pipe 协议。 
- **mochi-ffi-c**：用于直接的仅标头宏`#include`+ 外部
 声明。 

每层都是一个单独的静态存档，以便 hello-world 程序
 仅链接 mochi-core（目标：<100 KB）。 一个程序使用`generate`引入 mochi-net + LLM 提供商的 TLS/HTTP 代码 (~500 KB)。 一个
 使用流的程序引入了 mochi-stream (~80 KB)。 这个链接器
 切片很重要，因为 C 目标的分布故事取决于
 保持小箱子小。 

## 5.“编译为 C”实际含义的分类

 文献综述（参见注释 03 和 04）显示了三个不同的
 “语言 → C”转译的风格，我们必须选择：

 1. **完全类型擦除**：发出`void *`各地，通过发送
 统一的值表示。 这就是经典的Scheme-to-C
 编译器（鸡，开局）会这样做。 实施成本最低，最差
 缓存行为，最难调试。 
2. **默认装箱，分析拆箱**：每个值都是一个标记
 默认联合； 逃逸分析在安全时拆箱。 这是
 Nim / Crystal / OCaml-mlton 风格。 
3. **单态**：每个类型实例化都会产生自己的 C 类型
 及其自己的 C 函数副本。 泛型是专门的。 这是
 Rust / Cone / Roc / TigerBeetle 风格； 最接近“人类可读的
 C”。

 MEP-45 选择 **#3，并针对总和类型进行选择性拳击`any`类型化
 端口**。 具体来说：

 -`list<int>`,`list<string>`,`list<Point>`是三种不同的 C 类型。 
- 一个方法`area`在`Circle`等等`Square`变成两个独立的C
 功能。 
- 当变体携带非平凡的值时，总和类型变体有效负载将被装箱
 有效负载，空时内联。 
- 带有一个封盖`int`按价值捕获它； 携带一个`list<T>`通过句柄捕获。 

理由：单态化为我们提供了所需的小型干净 C 输出
 对于原则 3.2，消除了 BG 热循环中的间接调用
 语料库测量并与 Roc 和 TigerBeetle 构建其结构的方式保持一致
 C-相邻输出。 成本是类型参数的代码大小增长
 帮手； 缓解措施是合并+LTO，它崩溃了
 相同的实例化。 

## 6.内存管理

 原则：**默认GC，为系统用户选择加入区域。**

 默认堆：保守或精确的跟踪 GC。 默认选项
 注 04 中是 BDW-GC，因为它适用于 zig cc 支持的每个目标，
 每个发行版都有提供，与 C 和 Crystal / 集成很简单
 Nim-refc-fallback /许多方案都出于同样的原因依赖它。 

第二种选择是 **Perceus 风格，在注释 04 中认真考虑过
 Koka 传统中的引用计数**：类型检查器跟踪
 独特与共享值，RC 操作被省略，其中分析
 证明了唯一性，然后由 Bacon-Rajan 循环收集器进行清理。 这个
 生成可预测延迟的代码并为系统用户提供
 他们关心的是“确定性自由”。 

MEP 机构建议：在单一的 BDW-GC 后面发布 v1`mochi_gc.h`抽象和保留`mochi_gc_perceus`作为第三阶段的替代方案
 在链接时翻转。 相同的 C 输出，不同的运行时。 

## 7. 并发

 两层：

 - **流/代理调度**映射到轻量级任务。 计划：一个
 具有程序集堆栈切换功能的操作系统线程上的 M:N 调度程序
 光纤（minicoro 或 libco；两者均获得 BSD 许可，均可移植到
 每个三元组，包括通过 Asyncify 的 wasm）。 每个代理序列
 执行； 跨代理并行。 
- **测试重放**使用相同的调度程序`MOCHI_SCHED=det`被迫； 任务被弹出 FIFO 并一次步进一个，因此`test`块看到确定性交错。 

C11 原子 + pthreads 是调度程序的基础。 可选 io_uring /
 kqueue / IOCP / wasi-poll 在类似 libuv 的抽象下。 

## 8. 错误模型`try/catch`围绕每个光纤异常降低到 setjmp/longjmp
 缓冲区。 捕获的值带有`mochi_error`结构。 这是一样的
 Lua、OCaml 字节码、Nim 和 Crystal 的使用机制； 成本是一
 设置jmp per`try`（在 M 级硬件上通常 <10 ns）和一帧
 每个活动尝试的缓冲区开销。 

替代的完整代数效果处理程序编译在
 能力传递风格，是更优雅的降低和
 背景研究正在收集相关论文。 环境保护部机构建议
 为 v1 提供 setjmp/longjmp 并在第 2 阶段完成后重新评估
 着陆； 降低是充分局部化的，交换有效
 handlers later 是 N 阶段的改变，而不是架构上的改变。 

## 9. 构建系统

 一个命令（`mochi build --target=c -o app foo.mochi`) 是整个
 面向用户的表面。 在引擎盖下：

 1. 转译器发出一个或多个`.c`和`.h`文件到`.mochi-build/`。 
2. 捆绑式`cc`（默认：`zig cc`，后备：系统编译器）
 编译它们。 
3.运行时档案（`libmochi-core.a`,`libmochi-query.a`, ...) 是
 运送到内`mochi`二进制作为嵌入式 blob（第 2 阶段使用`#embed`来自 C23）。 
4. 生成的二进制文件是用户的工件。 

再现性：设定`SOURCE_DATE_EPOCH`，固定 Zig 版本，发出`.mochi-build-manifest.json`记录每个输入哈希值、编译器标志、
 和链接器顺序。 

## 10.“C 是什么样的？” 回答

 用于锚定设计其余部分的示例。 鉴于：```mochi
fun double(x: int): int { return x * 2 }
let xs = [1, 2, 3]
for n in xs { print(double(n)) }
```发出的 C 应该类似于：```c
// hello.mochi.c, generated by mochi 0.x.y on 2026-05-22T17:00:00Z
#include "mochi/core.h"

static mochi_int hello_double(mochi_int x) {
    return mochi_imul(x, 2);
}

int main(int argc, char **argv) {
    mochi_init(argc, argv);
    mochi_list_int xs = mochi_list_int_of3(1, 2, 3);
    mochi_for_int(n, xs, {
        mochi_print_int(hello_double(n));
        mochi_print_newline();
    });
    mochi_list_int_drop(xs);
    return mochi_shutdown();
}
```此草图中嵌入的 MEP 机构必须修复的注释：

 -`mochi_int`是`int64_t`。 总是。 
-`mochi_imul`是一个检查乘法宏，它会陷入调试，普通`*`发布中（使用`<stdckdint.h>`来自 C23（如果存在）。 
-`mochi_list_int`是单态列表类型。 这`_of3`构造函数
 是一个无可变参数的固定数量助手； 更长的文字调用`mochi_list_int_from_array(arr, n)`。 
-`mochi_for_int`是一个宏，它包装了`for`与右边循环
 光标类型； 无隐藏分配。 
-`mochi_list_int_drop`在 Perceus 变体中是 RC 感知的，在以下情况下无操作
 GC。 

该样本通过了原则 3.2（无聊的 C）、3.4（便携式，无
 扩展）和 3.5（在消毒剂下编译）。 

## 11. 结束语，一句话的哲学

 > Mochi-to-C 转译器应该生成 Mochi 流利的 C 程序员所需要的 C
 > 会手写，在 zig cc 支持的每个目标上运行，
 > 这保留了 Mochi 在源头做出的每一项安全保证
 > 水平。 

MEP-45 中的其他所有内容都是该声明的下游。
