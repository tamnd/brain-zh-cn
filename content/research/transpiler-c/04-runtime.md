---
title: "运行时构建块"
description: "C 运行时可以依赖的第三方和本土组件的清单：GC（BDWGC、MMTk、Perceus）、分配器（mimalloc、scudo）、协程（minicoro）、I/O（libuv、libxev）、字符串、哈希表、JSON/YAML/CSV、HTTP、LLM、FFI。"
tags: ["c-target", "research", "mep-45"]
weight: 4
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 04，运行时构建块

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

本说明列出了 C 中的第三方和本土组件
 运行时可以站立。 它没有规定哪个进入 v1（即
 是环境保护部机构）； 它捕获了 2026 年实际可用的内容，其中
 记录许可、可移植性和集成成本，以便 MEP
 可以捍卫自己的选择。 

## 1.内存管理

 ### 1.1 保守GC：BDWGC（Boehm-Demers-Weiser）

 - 回购协议：ivmai/bdwgc（2026 年活跃，由 Ivan Maidanski 维护）。 
- 许可证：BDWGC 风格（类似 MIT，许可）。 
- 使用它的语言：GNU/GCJ、Mono（旧）、D（选项）、Crystal、Vala、
 Inko（历史性的），几乎所有的Scheme-on-C 转译器。 
- 属性：精确于所告知的 C 堆根，保守
 在 C 堆栈和寄存器上。 增量模式和分代模式。 
适用于 macOS、Linux、Windows、BSD、WASI（带补丁）、Android、
 iOS。 支持的线程通过`GC_THREADS`。 
- 成本：静态库的代码大小约为 150 KB。 BG 暂停时间
 语料库：低个位数女士。 
- 限制：标记指针的错误保留； 不友好
 WASM（线性内存模型）。 对于 WASM，我们要么禁用 GC，要么依赖
 异步/区域分配，或切换到精确分配器
 影子堆栈。 

### 1.2 精确追踪GC：MMTk

 - 仓库：mmtk/mmtk-core（Rust 框架），带有 OpenJDK 的绑定，
 V8、Ruby、Julia、RPython 和实验性 C 绑定。 
- 许可证：麻省理工学院。 
- 属性：基于计划（NoGC、MarkSweep、SemiSpace、Immix、GenImmix、
 StickyImmix、GenCopy、MarkCompact）。 最先进的 Immix 收集器
 （布莱克本和麦金利，PLDI 2008）。 
- 成本：~3 MB Rust 静态库，需要精确的根访问者
 客户端。 Rust 依赖是最大的可移植性问题
 （它确实通过 Zig cc 干净地降落在我们关心的每个目标上，但是
 它拉了一个`libstd`基线）。 
- 使用：当 BG 语料库显示暂停时间胜出时，第 3 阶段候选者
 GenImmix 将偿还整合成本。 

### 1.3 引用计数：Perceus

 - 论文：Reinking、Xie、de Moura、Leijen，《Perceus：无垃圾》
 引用计数与重用”（PLDI 2021）。
 - 实施者：Koka（规范）、Lean 4（经过改编）、Roc
 （变体）。 
- 属性：编译器推断引用计数并在以下位置发出 inc/dec
 精确点。 自行车自由是一项*语言义务*（Koka 和
 Roc 都禁止静态循环）； 对于 Mochi，具有可变记录
 和可以循环的闭包，我们需要一个循环收集器。 
- 后续论文：
 - “帧限制重用”（ICFP 2022）通过重用减少 RC 流量
 就地记录插槽。 
- “FP² 完全就地函数式编程”（ICFP 2023）扩展
 进一步就地更新。 
- 成本：深度编译器集成； 不是一个临时图书馆。 
- 使用：如果我们可以证明 BG 语料库保持不变，则使用第 3+ 阶段替代方案
 无循环或者如果我们添加 Bacon-Rajan 循环收集器。 

### 1.4 Bacon-Rajan 循环集合

 - 论文：Bacon & Rajan，“参考文献中的并发循环集合”
 计数系统”（ECOOP 2001）。
 - 实现者：CPython`gc`模块，Vala 用于对象`weak`参考资料，Cone 的可插拔后端。 
- 与 RC 配对：捕获 inc/dec 错过的周期。 
- 成本：扫描候选集； 可以在分配压力时触发。 

### 1.5 分配器：mimalloc

 - 仓库：microsoft/mimalloc。 
- 许可证：麻省理工学院。 
- 属性：按大小类别分片的空闲列表、每线程堆、
 出色的小分配吞吐量，可选带防护的安全模式
 页。 
- 成本：~80 KB。 适用于 macOS、Linux、Windows、BSD、WASI。 
- 使用：默认`malloc`两个 BDWGC 下的替换（BDWGC 调用`mi_malloc`对于非 GC 分配路径）和任何未来的精确 GC。 

### 1.6 分配器：scudo

 - LLVM 的强化分配器。 由 Android、Fuchsia 使用。 
- 使用：选择加入`-Drt-alloc=scudo`用于安全敏感的构建。 

### 1.7 地区/竞技场分配

 - 内联实施`mochi_arena`（自家种植）。 用于查询
 管道（注 08），以便整个数据集查询的中间
 国家生活在管道边界释放的一个竞技场中。 
- Cyclone (PLDI 2002) 和 Tofte-Talpin (TOPLAS 1997) 是参考
 设计。 我们不做区域推断； 我们揭露`with arena { ... }`阻止查询主体的代码生成目标。 

## 2. 协程和纤程

 ### 2.1 迷你科罗

 - 回购：edubart/minicoro。 
- 许可证：麻省理工学院。 
- 属性：~600 LOC，仅标头或小型静态库，可移植
 跨 x86_64、arm64、riscv64、wasm32（使用 Asyncify shim）、
 ucontext、fcontext、Windows 纤维。 没有升压依赖性。 
- 使用：M:N 调度程序的默认光纤后端。 

### 2.2 libaco

 - 仓库：hnes/libaco。 
- 属性：在 x86_64 和 arm64 上非常快（~16 ns 上下文切换），
 但没有一流的 WASM 支持。 
- 使用：选择仅适用于本机高频开关工作负载。 

### 2.3 boost.context fcontext

 - minicoro 和许多其他包装的 Boost.Context 原语。 
- 使用：通过 minicoro 间接使用； 不是直接部门。 

### 2.4 ucontext

 - POSIX，在 macOS 上已弃用，速度慢。 
- 使用：当卡在没有更好选择的平台上时的回退（没有
 今天的实际案例； minicoro 涵盖了一切）。 

### 2.5 异步（WASM）

 - Binaryen 的转换将 C 调用/返回转换为可恢复状态
 机器。 
- 使用：任何使用协程的 WASM 构建都需要。 

## 3. 事件循环/I/O

 ### 3.1 libuv

 - 仓库：libuv/libuv。 
- 许可证：麻省理工学院。 
- 属性：跨平台异步I/O（epoll、kqueue、IOCP、io_uring
 在 Linux 5.10+ 上）、计时器、子进程、DNS、文件 I/O。 
- 使用者：Node.js、Julia、pyuv、neovim。 
- 成本：~500 KB 静态。 可移植到 macOS、Linux、Windows、BSD。 
WASI：部分。 
- 使用：默认I/O基板`mochi-net`。 

### 3.2 libxev

 - 仓库：mitchellh/libxev（带有 C API 的 Zig）。 
- 属性：Linux 上的 io_uring、macOS/BSD 上的 kqueue、Windows 上的 IOCP。 
由Ghostty作者设计； 比 libuv 轻但更新。 
- 用途：未来的候选人`mochi-net2`如果 libuv 很重
 嵌入式目标。 

### 3.3 libdill / libmill

 - C 语言的通道和 goroutine，作者：Martin Sustrik。 
- 属性：结构化并发原语、CSP 样式通道。 
- 用途：不是dep，而是通道API设计的参考。 

## 4. 渠道

 本土种植`mochi_chan`基于Go通道设计：

 - 带有发送者和接收者等待队列的缓冲环。 
-`chan T`降低至`mochi_chan*`加上一个用于打字的 per-T 蹦床
 发送/接收。 
-`select`降低到轮询循环，就绪后随机排序
 案例，匹配语言文档描述的 Go 语义。 

参考文献如下：
 - Pike 的“Go 并发模式”演讲。 
- 规划 9 个 alef 通道（历史祖先）。 
- 并发 ML 原语 (Reppy)。 

## 5.效果编译

 Mochi 规范在 v1 中没有体现代数效应。 此注
 记录菜单，以便可以延长运行时间而无需重新架构：

 ### 5.1 多核 OCaml 光纤

 - 论文/实现：Sivaramakrishnan 等人，“改造效果处理程序
 到 OCaml”（PLDI 2021），arXiv：2104.00250。
 - 属性：纤维顶部的一次性延续。 生产级
 在 OCaml 5.x 中。 
- 用途：为未来复制的模式`effect`特征。 

### 5.2 Koka 证据传递

 - 论文：Xie & Leijen，“广义证据传递效果”
 处理程序”（ICFP 2021）。
 - 属性：封闭式无 CPS 编译。 不需要纤维。 
- 使用：如果我们想要没有操作系统线程形状的效果，则可以选择
 上下文切换。 

### 5.3 能力传递效果

 - 论文：Schuster、Brachthäuser、Ostermann，“编译效果处理程序
 能力传递风格”（ICFP 2020）。
 - 使用：静态能力变体； 效果设置时轻量
 在编译时关闭。 

### 5.4 普通 CPS

 - 随时可用； 如果没有 TCO，C 语言就很昂贵。 不优选。 

## 6. 字符串

 ### 6.1 utf8proc

 - 仓库：JuliaLang/utf8proc。 
- 许可证：麻省理工学院。 
- 属性：Unicode 标准化（NFC、NFD、NFKC、NFKD）、大小写
 折叠、字素簇迭代、Unicode 15.1 表 (~400 KB)。 
用途：背部`mochi_str`正常化，`string.upper`,`string.lower`,`string.fold_case`，以及字形感知索引（如果我们推广索引）
 过去的代码点粒度。 

### 6.2 simdutf

 - 仓库：simdutf/simdutf。 
- 属性：SIMD UTF-8 验证和转码。 由 Node.js 使用，
 包子。 
- 使用：`mochi_str`从原始字节构造； 验证输入
 平行。 

### 6.3 PCRE2

 - 标准正则表达式库。 由 PHP、R 和许多其他语言使用。 
- 用途：支持任何未来`regex`模块。 Mochi v1 没有
 语言文档中的表面正则表达式，所以这是第二阶段。 

## 7. 列表和地图

 ### 7.1 瑞士表：cwisstable

 - 回购：谷歌/cwisstable。 
- 许可证：Apache-2。 
- 属性：Abseil的flat_hash_map的纯C端口，相同的SIMD
 扫描结构。 
- 用途：支持`mochi_map__K_V`（注 06 §7）。 

### 7.2 罗宾汉：emhash、ankerl::unordered_dense

 - 如果 cwisstable 在基准测试中表现缓慢，则有强大的替代方案。 
- 使用：不是 v1 部门。 

### 7.3 持久/功能映射

 - Clojure / Scala 中的 Bagwell HAMT。 
- 使用：不在语言范围内（Mochi 的地图是可变的，渴望的）。 

## 8. JSON / YAML / CSV / TOML

 ### 8.1 yyjson

 - 仓库：ibireme/yyjson。 
- 许可证：麻省理工学院。 
- 属性：截至 2026 年已知最快的 JSON 解析器，标头 + 一个 C
 文件，MIT，支持流、突变、漂亮打印和
 零拷贝“不可变文档”模式。 
- 用途：支持`std/json`。 默认。 

### 8.2 simdjson

 - C++； 我们会暴露一个薄的 C 垫片。 
- 使用：在特定语料库上测量速度更快时的替代方案。 

### 8.3 libfyaml

 - 仓库：pantoniou/libfyaml。 
- 许可证：麻省理工学院。 
- 属性：带有锚点、合并键、模式的 YAML 1.2。 
- 用途：支持`std/yaml`。 

### 8.4 libcsv / xsv / 自制

 - CSV 足够小，默认情况下可以使用 300-LOC 的国产读取器。 
- 参考：rfc4180。 

### 8.5 toml++

 - C++17。 我们更喜欢纯 C TOML 解析器； tomlc99 是可以接受的。 

## 9. HTTP 和网络

 ### 9.1 libcurl

 - 属性：HTTP/1、HTTP/2（通过 nghttp2）、HTTP/3（通过 ngtcp2 +
 nghttp3 或 quiche）、WebSockets、FTP、通过 OpenSSL / mbedTLS / 的 TLS
 沙沙声。 
- 用途：支持`std/net.fetch`和`std/net.client`。 
- 成本：~1 MB+ 静态。 修剪用`./configure --disable-...`。 

### 9.2 cpr / hyper-c / picohttpparser

 - picohttpparser 是 H2O 解析器，小而快； 适合于
 定制客户端。 
- 使用：如果 libcurl 对目标来说太重。 

### 9.3 TLS：mbedTLS、rustls（通过 FFI）、OpenSSL、BoringSSL

 - mbedTLS：便携式、小型、MIT 许可。 
- rustls：现代、安全，但需要主机上有 Rust。 
- OpenSSL / BoringSSL：工业； 大的。 
- 使用：v1 默认使用 mbedTLS； 允许`-Drt-tls=...`交换。 

### 9.4 QUIC：ngtcp2 + nghttp3、msquic、乳蛋饼

 - 所有 MIT 或类似课程； 选择基于`mochi-net`轮廓。 

## 10. 时间、日期、地点

 ### 10.1 标准库

 -`clock_gettime(CLOCK_REALTIME)`/`clock_gettime(CLOCK_MONOTONIC)`在 POSIX 上。 
-`GetSystemTimePreciseAsFileTime`,`QueryPerformanceCounter`上
 窗户。 

### 10.2 tzdb：tz / IANA

 - 通过 Howard Hinnant 的日期库 (C++) 或一个小型的自制程序捆绑
 读者。 我们为 v1 选择后者。 
用途：背部`std/time.in_tz`。 

### 10.3 重症监护病房

 - 大型、全面的 Unicode + 语言环境库。 
- 使用：不在 v1 中。 utf8proc 目前涵盖了足够的 Unicode。 

## 11. 数据记录/逻辑

 ### 11.1 舒芙蕾

 - 回购：souffle-lang/souffle。 
- 属性：数据记录编译器为 C++； 程序的生产级
 分析。 索引评估、魔法集、并行评估。 
- 用途：供我们参考`fact/rule/query`降低，而不是降低。 

### 11.2 ddlog（差异数据记录）

 - VMware 项目，已存档，但具有增量参考质量
 评价。 
- 用途：设计阅读。 

### 11.3 本土化

 对于 v1，我们为每个程序生成一个前向链接评估器，基于
 源中的规则。 索引是从规则形状（`p(X,
 Y) :- q(X, Z), r(Z, Y)` builds an index on `r` 通过第一个参数）。 的
 评估者是迭代半天真的（Bancilhon，Naughton，Ramakrishnan，
 Sagiv，“魔术集和其他奇怪的实现逻辑的方法
 程序”，PODS 1986）。 对于极端情况（否定为失败，分层
 语义）我们使用 Apt-Pugin 分层。 

## 12. AI / LLM 客户

 语言暴露`generate text { model: "openai/gpt-4o" ... }`,`generate T { ... }`,`generate embedding { ... }`。 运行时需要一个
 提供者抽象：```c
typedef struct {
    const char *name;             // "openai", "anthropic", "google", "local-llama"
    mochi_error (*text)(mochi_str prompt, struct mochi_llm_opts opts, mochi_str *out);
    mochi_error (*structured)(mochi_str prompt, mochi_type *schema, struct mochi_llm_opts opts, mochi_value *out);
    mochi_error (*embedding)(mochi_str text, struct mochi_llm_opts opts, mochi_list__f64 *out);
} mochi_llm_provider;
```后端：

 - 基于 HTTP 的提供商（OpenAI、Anthropic、Google、Mistral...）
 libcurl + yyjson； 这涵盖了大多数用户。 
- 通过 llama.cpp 的 C API 的本地提供商（`llama.h`）。 按需加载
 通过`dlopen`。 
- 这`tool { ... }`语言文档中的块低于工具路由器
 每次之前向提供商注册`generate`称呼。 

确定性：当提供者支持种子且温度为 0 时，
 运行时会通过它们。 测试门控`--llm-record-mode=replay`使用盒式磁带文件（类似于 VCR）。 

## 13. FFI 子系统

 语言文档显示`import "go/strings" as gs`和类似的
 Python 和 TypeScript。 C 目标编译每个`extern`声明
 进入一个键入的重击：

 ### 13.1 进入 FFI

 - 我们*不*嵌入 Go 运行时。 转译器发出一个小的 Go
 构建时公开导入符号的帮助程序
 通过 Unix 域 RPC（长度前缀 CBOR、MessagePack 或
 JSON）。 C 运行时生成此帮助程序并与其对话。 
- 成本：辅助进程启动约 10 毫秒； 每次调用开销 30-80us
 Unix 域流。 
- 静态链接的替代方案：将 Go 助手构建为 c 存档
 （`go build -buildmode=c-archive`）并直接链接。 我们接受这一点
 对于封闭的导入集。 

### 13.2 Python FFI

 - 我们通过 libpython3 嵌入 CPython (`-lpython3.X`）。 thunk 使用
 C API（`PyImport_ImportModule`,`PyObject_CallObject`）。 
- 每个语言文档§类型的转换表由
 转译器。 
- 替代方案：通过相同的 RPC 方案在进程外进行。 

### 13.3 TypeScript FFI

 - 我们通过 libv8 嵌入 QuickJS-NG（一个维护的 QuickJS 分支）或 v8（罕见）
 仅在 C 版本中）。 thunk 将导入的 TS 转译为 JS
 使用 esbuild 作为构建 dep 构建时间。 

### 13.4 C FFI

 - 直接打电话。 这`extern`是一个普通的 C 原型。 没有编组。 

## 14.构建、打包、交叉编译

 ### 14.1 之字 cc

 - 仓库：ziglang/zig。 
- 属性：内置 C/C++ 编译器驱动程序包装 LLVM + 捆绑
 libcs（musl、glibc 多版本、mingw-w64、msvc 兼容、wasi、
 macOS SDK）。 从任何主机交叉编译到任何目标。 麻糬
 跨 AOT 系统已经使用了这个（请参阅 git log on
 修补程序/cross-aot-zig-url）。 
- 使用：默认工具链`mochi build`。 

### 14.2 cosmocc / 大都会

 - Justine Tunney 的实际可移植的可执行系统。 一个二进制
 运行在 macOS、Linux、Windows、FreeBSD、NetBSD、OpenBSD 上，无需
 修改（使用 PE/ELF + 系统调用多路复用器技巧）。 
- 使用：可选`mochi build --apex`生成 Cosmopolitan 二进制文件。 

### 14.3 wasi-sdk

 - 属性：wasi-libc + clang + binaryen，针对 WASI 0.2 配置。 
- 使用：WASM/WASI 构建。 

### 14.4 脚本

 - 属性：WASM + JS 胶水 + JS-FS + DOM 绑定。 
- 使用：仅用于浏览器游乐场构建； CLI 更喜欢 wasi-sdk。 

### 14.5 CMake / Meson / xmake / plain make

 - 简单的 make 对于运行时来说就足够了（单个 libmochi.a 目标，
 合并）。 欧洲议会机构建议建立一个小型的`Makefile.toolchain`每个平台加上一个外部`mochi build`Go 中的驱动程序。 

## 15.可观察性

 ### 15.1 ftrace、性能、eBPF

 - 仅限Linux； 我们通过以下方式公开 USDT 探针`<sys/sdt.h>`对于热点
 （GC 暂停开始/结束、调度程序步骤、查询步骤）。 

### 15.2 dtrace

 - macOS / FreeBSD； 相同的 USDT 探针可见。 

### 15.3 Windows ETW

 - 第三阶段。 

### 15.4 内置跟踪

 -`MOCHI_TRACE=1`env var 使运行时发出 Chrome 跟踪事件
 到文件以供稍后查看`chrome://tracing`或完美。 

## 16. 测试工具

 ### 16.1 unity/cmocka/最棒

 - 我们选择`greatest`用于运行时自测试：单标头、MIT、
 对于供应商来说微不足道。 

### 16.2 假设式属性检验

 -`theft`（单头 C 库）是我们的属性测试主干。 
- 使用：缩小反例； 模式匹配器所需的和
 瑞士表的实现。 

### 16.3 针对虚拟机的差异测试

 - 对于已经存在的语料库`tests/vm/valid`，环境保护部机构要求
 来自 AOT C 二进制文件与 VM 的字节相等的标准输出。 

## 17. 安全

 ### 17.1 消毒剂

 - CI 矩阵需要 ASan、UBSan、TSan、MSan。 叮叮当当
 Linux/macOS、Windows 上的 MSVC ASan。 UBSan 尤其抓住了
 该语言认为未定义的有符号溢出错误类别
 如果`--mochi-fast-int`已开启。 

### 17.2 CFI

 - 铿锵的`-fsanitize=cfi-icall`在`mochi build中启用
 --安全`。 它捕获类型混淆的间接调用（跨
 ABI 边界）。 

### 17.3 SafeStack 和影子堆栈

 - 铿锵`-fsanitize=safe-stack`; Intel CET 关于支持的 CPU。 
- 使用：`--secure`轮廓。 

### 17.4 堆栈金丝雀、PIE、RELRO、BIND_NOW

 - 发布配置文件上的默认值。 

### 17.5 沙箱

 - 威胁模型文档提到`pledge`/`unveil`在 OpenBSD 上，`seccomp-bpf`在 Linux 上，应用程序沙箱在 macOS 上。 我们揭露`mochi_sandbox_apply(profile)`在运行时输入，配置文件名为
 在威胁模型中。 

## 18. 再现性

 -`SOURCE_DATE_EPOCH`受到 codegen 和 C 编译器的表彰。 
-`-ffile-prefix-map`,`-fdebug-prefix-map`从中剥离绝对路径
 调试信息。 
- 所有非 libc dep 的静态链接，因此二进制摘要是主机 -
 不可知论者。 
- MEP 机构引用 reproducible-builds.org/specs 作为参考。 

## 19. 向环境保护部机构提出的开放性问题

 1. 默认 GC 选择：BDWGC（无聊，随处可用，简单）与 a
 精确的 GC（更少的错误保留、更好的 WASM 故事、更多的工作）。 
2. 默认协程后端：minicoro（随处可用）vs.
 libaco（热循环速度更快）。 
3. JSON：yyjson（默认）与通过 C++ shim 的 simdjson。 
4. 是否捆绑 libcurl 还是编写一个精简的 HTTP/2 客户端
 picohttpparser + nghttp2。 
5. Python FFI：嵌入 libpython3（重）与进程外（速度慢）
 打电话）。 很可能两者都在旗帜后面。 
6. 数据记录评估器是否是始终在线运行时的一部分，或者
 仅当程序使用时才拉入`fact/rule/query`。 
7. AI 提供者抽象：搭载 OpenAI + Anthropic + local
 默认为 llama.cpp； 其他一切都是可选插件。 

所有其他选择可以通过阅读本注释以及注释 05 和
 注 06。
