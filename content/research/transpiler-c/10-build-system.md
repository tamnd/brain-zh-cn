---
title: "构建系统"
description: "构建管道：“mochi build”命令界面、输出布局、合并运行时、通过捆绑的 zig cc 进行交叉编译、通过 cosmocc 进行 APE、通过 wasi-sdk 进行 WASM、内容寻址缓存、可重复性。"
tags: ["c-target", "research", "mep-45"]
weight: 10
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 10，构建系统

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

本说明涵盖构建驱动程序。 司机是需要的东西
 Mochi 源树并将其转换为二进制文件。 转译器是一个
 驱动程序的阶段。 

## 1.命令界面```
mochi build [PATH]                              # build the current module
mochi build --target=x86_64-linux-musl PATH     # cross-compile
mochi build --target=wasm32-wasi PATH           # WASM/WASI
mochi build --apex PATH                         # Cosmopolitan portable binary
mochi build --release PATH                      # release profile
mochi build --secure PATH                       # release + CFI + safe-stack
mochi build --debug PATH                        # sanitisers on
mochi build --emit=c PATH                       # stop after C emission
mochi build --emit=mir PATH                     # stop after MIR
mochi build --emit=ast PATH                     # stop after parse
mochi build --out PATH/bin/foo PATH             # output path
mochi build -j N PATH                           # parallelism
mochi build --no-cache PATH                     # bypass cache
mochi build --reproducible PATH                 # extra reproducibility flags
```

`mochi run`构建与`--debug`默认进入缓存，然后
 执行。`mochi test`是`mochi run`反对`tests/*.mochi`。 

## 2. 输出布局```
.mochi/cache/
  ast/
    <module-hash>.bin
  mir/
    <module-hash>.bin
  c/
    <module-hash>.c
    <module-hash>.h
  obj/
    <target-triple>/
      <module-hash>.o
  bin/
    <target-triple>/
      <output-name>
```所有文件名都是（源哈希、编译器
 标志，运行时版本）。 缓存命中是“文件已经存在吗？”；
 不需要元数据数据库。`<module-hash>`是以下内容的 128 位 BLAKE3 哈希值：
 - 模块的源字节。 
- 它导入的每个模块的哈希值（递归）。 
- 转译器版本字符串。 
- 编译配置文件名称。 

这使得构建在没有 Bazel 的情况下成为“Bazel 形”。 

## 3. 管道阶段```
   source.mochi
       |
     parse    --> AST                (.mochi -> .ast.bin)
       |
   type-check --> typed AST + errors
       |
    elaborate --> MIR                (.ast.bin -> .mir.bin)
       |
   monomorphise --> MIR (specialised)
       |
      lower   --> C IR
       |
       print --> .c + .h             (.mir.bin -> .c)
       |
      cc      --> .o                 (per-target)
       |
       link   --> binary
```每个箭头都是一个可缓存的步骤。 生产中出现的故障
 阶段； 下游阶段不会重新运行。 

## 4. C编译器调用

 司机向一个`cc`每个目标选择：

 | 目标| 司机选择 | 附加标志|
 |--------|--------------|----------------|
 | 主机（当前）|`${CC}`或者`cc`|`-std=c23 -O2 -g -Wall`|
 | 原生杂交 |`zig cc -target ${triple}`| 相同|
 | 瓦西 |`zig cc -target wasm32-wasi`|`-O2 -g`|
 | 猿 |`cosmocc`|`-O2`|
 | Windows MSVC |`clang-cl --target=x86_64-pc-windows-msvc`|`/std:c17 /O2`|

 该驱动不需要用户单独安装LLVM； 的
 默认安装包`zig`（小型，麻省理工学院）用于交叉编译。 

## 5.缓存策略

 - 每个模块编译。 对一个模块的更改会重建该模块
 并重新链接； 哈希值未更改的模块将保留在缓存中。 
- 内容寻址； 没有可变索引。 
- 缓存根是`.mochi/cache/`每个项目； 全球根于`$XDG_CACHE_HOME/mochi/`当内容被跨项目共享时
 匹配。 
- 缓存驱逐：LRU`--cache-max=10GiB`预算。 

## 6. 并行性

 - AST/MIR/C 阶段跨模块并行，没有共享状态。 
-`cc`调用在目标文件之间并行。 
- 链接步骤是串行的。`-j`默认为核心数。 

## 7. 运行时库`libmochi.a`是一个合并的静态存档，包含：

 -`mochi/core`（内存、类型、错误、恐慌）
 -`mochi/sched`（M:N 调度程序、光纤、通道、流、代理）
 -`mochi/query`（瑞士表、omap、排序、arena）
 -`mochi/io`（文件、网络、时间、环境）
 -`mochi/text`（utf8proc、simdutf、正则表达式-第 2 阶段）
 -`mochi/data`（JSON 通过 yyjson、YAML 通过 libfyaml、CSV）
 -`mochi/net`（libcurl 支持的 HTTP）
 -`mochi/llm`（提供者抽象）
 -`mochi/ffi`（Python 嵌入、Go RPC、通过 QuickJS-NG 的 TS）

 每个目标构建`libmochi.a`住在`prebuilt/<triple>/libmochi.a`在安装树中。 司机选择
 正确的基于`--target`。 运行时的交叉编译
 它本身发生在安装时或首次使用时，通过 zig cc。 

## 8.APE/cosmocc

 的`--apex`模式使用`cosmocc`而不是`zig cc`。 输出是一个
 单身`.com`在 macOS、Linux、Windows、FreeBSD 上运行的文件，
 NetBSD、OpenBSD 无需修改。 运行时是根据
 此配置文件的 Cosmopolitan libc。 

限制：

 - 没有`dlopen`（因此 Python FFI 和 llama.cpp 本地 LLM 被禁用）。 
- Windows 上的 polyfill 下没有线程（因此流降级为
 单线程）。 
- 二进制大小较大（最小约 5 MB）。 

对于“运送一号二进制文件”故事来说，这是一个小众但有价值的功能。 

## 9. WASM / WASI`--target=wasm32-wasi`产生一个`.wasm`运行在以下的二进制文件`wasmtime`,`wasmer`,`wasmedge`，或在浏览器中通过`wasi-snapshot-preview2`垫片。 

限制：

 - BDWGC 已禁用； 我们使用带有影子堆栈的精确分配器。 
- 无线程（wasi-threads 在 2026 年不稳定）； 调度程序回退
 到单纤协作模式。 
- Asyncify 在链接后应用以支持协程。 
- 无子流程； Go 和 Python FFI 已禁用。 

一个单独的`--target=wasm32-emscripten`供浏览器游乐场使用
 使用 emscripten 和 Asyncify 发出； 需要，因为 wasi-libc 缺少 DOM
 绑定。 

## 10. 静态与动态

 默认：完全静态链接。 单一二进制文件，无运行时依赖性
 除了 libc 之外。 

可选动态模式（`--shared`) 构建`libmochi.so`并链接
 最终的二进制文件反对它。 对于发行版中节省内存很有用
 许多 Mochi 二进制文件。 

## 11. 调试信息

 Linux、BSD、macOS 上的 DWARF 5； Windows 上的 CodeView。 转译器
 发出`#line`指令，以便 C 编译器附加 Mochi 源代码跨度
 每一条指令。 分割调试信息（`--gsplit-dwarf`) 上由
 默认； 二进制文件仍然很小。 

为了`--release`构建时，调试信息会发送到 sidecar (`foo.dSYM`上
 苹果系统，`foo.debug`在Linux上，`foo.pdb`在 Windows 上）。 主要二进制文件
 被剥夺了。 

## 12. 符号解析

 注 05 §3 中的重整规则保证不会出现符号冲突
 包。 链接步骤通过系统链接器的正常方式解决它们
 规则； 我们不使用自定义链接器。 

对于`mochi-core`运行时，每个公共符号都带有前缀`mochi_`并通过单个标头公开`mochi/core.h`。 否
 “惊喜”出口。 

## 13. 在主机 C 程序中嵌入 mochi-core`libmochi.a`加`mochi/core.h`是一个有效的 C 库。 主机C
 程序可以调用`mochi_runtime_init`,`mochi_eval_str`，或链接
 反对转译`.o`直接地。 

用例：C++ 游戏引擎想要使用 Mochi 编写脚本。 

## 14. 源映射

 对于 WASM 目标，驱动程序会发出`.wasm.map`（V3源码图
 JSON）指向 Mochi 源。 这让浏览器开发工具
 在堆栈跟踪上显示正确的文件：行。 

## 15. 诊断后处理

 驱动程序包装 C 编译器的调用。 在非零退出时，它
 解析`gcc -fdiagnostics-format=sarif`（或者铿锵的`-fdiagnostics-print-source-range-info`）
 输出并重写 file:line refs 从生成的 C 到 Mochi 源
 使用`#line`地图。 用户看到`foo.mochi:42:1: error: ...`,
 不是生成的 C 路径。 

这是至关重要的用户体验：90% 的编译错误应该从
 类型检查器； 剩余的 10%（链接器错误、标头冲突、
 ICE）必须仍可通航。 

## 16. 分配

 Mochi CLI 发行版包括：

 -`mochi`（Go 驱动程序二进制文件，约 12 MB）
 -`zig`捆绑（小型，麻省理工学院）
 -`cosmocc`捆绑（可选，大；可以按需获取）
 -`runtime/include/mochi/*.h`（运行时标头）
 -`runtime/lib/<triple>/libmochi.a`（第 1 层的每个目标预构建）
 -`runtime/src/`（交叉编译后备的运行时源）

 安装方法：

 - 从版本下载单个二进制文件。 
-`brew install mochi`。 
-`apt install mochi`（购电协议）。 
-`winget install mochi`。 
-`cargo binstall mochi`（因为该项目跟踪 rust-toolchain
 无论如何都有功能）。 

## 17. 版本控制

 CLI 遵循 SemVer。 运行时 ABI 在主要版本中“不稳定”
 版本； 用户预计会重建。 转译器的 IR (MIR) 为
 内部且不稳定。 生成的C相当稳定； 我们发布
 每个版本的差异统计信息，以便跟踪 C 输出的用户可以看到偏差。 

## 18. 开放式问题

 1.是否发货`zig`(~80 MB) 捆绑或首次使用时获取。 
2、是否`--apex`是一级功能或实验性功能。 
3. 每个模块的 C 缓存是默认打开还是选择启用。 
4. 是否暴露`mochi build --plugin=<so>`代码生成 API
 插件（例如自定义后端）。 
5、是否`mochi build --emit=ir-pretty`值得运输（转储
 人类可读的 MIR 供用户检查）。
