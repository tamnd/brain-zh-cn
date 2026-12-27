---
title: "MEP-42 后端调查：总结和建议"
description: "Mochi 原生代码生成后端的比较表和第 1 阶段/第 2 阶段建议。"
tags: ["native-codegen", "backends"]
weight: 0
date: 2026-05-18T18:13:12+07:00
---

## §1 该目录中有什么
 该目录包含 MEP-42 的每个后端评估：

 -`01_llvm.md`LLVM 20.x
 -`02_cranelift.md`起重机（Wasmtime）
 -`03_qbe.md`QBE
 -`04_mir.md`MIR（弗拉基米尔·马卡洛夫）
 -`05_libgccjit.md`libgccjit
 -`06_copy_and_patch.md`复制和修补（CPython JIT）
 -`07_dynasm.md`DynaASM（LuaJIT）
 -`08_golang_asm.md`golang-asm（已被 Mochi vm2jit 使用）
 -`09_mlir.md`MLIR
 -`10_c_as_backend.md`C 作为后端（Nim，V 风格）
 -`11_tcc_chibicc.md`TCC、chibicc、Cuik（参考点）
 -`12_wasmtime_aot.md`Wasmtime AOT
 -`13_emitting_object_files.md`直接目标文件发射
 -`14_jit_libraries_survey.md`AsmJit、Xbyak、Keystone、Iced 等

 ## §2 比较表

 | 后端 | 编译速度| 代码质量（与 C -O2 相比）| x86_64 | x86_64 AArch64 | RISC-V64 | 瓦斯姆 | 主机语言 | 许可证| 二进制足迹| Go 的成本（cgo？）|
 |---|---|---|---|---|---|---|---|---|---|---|
 | **LLVM 20** | 慢| 100% | 是的 | 是的 | 是的 | 是的 | C++ | Apache 2.0 + LLVM 执行器 | 60-300 MB | cgo 通过tinygo go-llvm，或shell out 到llc |
 | **起重机升降机** | 快| 60-70% | 是的 | 是的 | 是的 | （来自 Wasmtime）| 铁锈| Apache 2.0 + LLVM 执行器 | 15-25 MB | cgo 到 Rust staticlib，或子进程 |
 | **QBE** | 非常快| 70% | 是的 | 是的 | 是的 | 没有| C | 麻省理工学院 | 500 KB | 子流程（文本 IR）|
 | **和平号** | 非常快| 50-60% | 是的 | 是的 | 是的 | 没有| C | 麻省理工学院 | 500 KB-1 MB | 中央政府|
 | **libgccjit** | 慢| 100%+ | 是的 | 是的 | 是的 | 没有| C | **GPL v3 + RLE** | 80-150 MB | cgo，**GPL 传染风险** |
 | **复制并修补** | 即时 | 70-80%（无交叉操作选项）| 是的 | 是的 | 是（通过 clang）| 没有| 技术 | 不受阻碍 | KB-MB 模板 | 构建时有 clang，运行时无 |
 | **DynaASM** | 即时 | 90%+（你控制一切）| 是的 | 是的 | 社区 | 没有| Lua+C | 麻省理工学院 | 知识库 | 构建时的 Lua，cgo |
 | **golang-asm** | 即时 | 50%（无Regalloc）| 是的 | 是的 | 是（未经测试）| 没有| 去 | BSD-3 条款 | 5-10 MB | **无（纯 Go）** |
 | **MLIR** | 慢| 100% | 是的 | 是的 | 是的 | 是的 | C++ | Apache 2.0 + LLVM 执行器 | 150-300 MB | CGO或出局，大坡道|
 | **C 作为目标** | 中慢| 100% | 是的 | 是的 | 是的 | 是 (Emscripten) | 技术 | 不受阻碍 | 0（用户抄送）| 无 |
 | **TCC** | 即时 | 30%（无选择）| 是的 | 是的 | 部分 | 没有| C | LGPL | 500 KB | cgo 到 libtcc |
 | **Wasmtime AOT** | 快| 70%（通过 Cranelift）| 是的 | 是的 | 是的 | 是的 | 铁锈| Apache 2.0 + LLVM 执行器 | 70-100 MB | 子流程`wasmtime compile`|
 | **目标文件发出（自己的）** | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 不适用 | 纯 Go 编写者，~3-5k LOC |
 | **AsmJit / Xbyak / Iced** | 即时 | 变化 | 是的 | 是的（AsmJit）| 没有| 没有| C++/Rust | 各种| 小| 中央政府|

 注意事项：
 - “代码质量 vs C -O2”是非正式的； 数字是作者的主张加上社区基准。 
- Wasm 列“是（通过 X）”表示后端仅通过链接另一个工具来覆盖 Wasm。 
- 除非另有说明，“RISC-V64”是指 RV64GC。 

## §3 MEP-42 实际需要什么
 四个 MEP-42 优先目标是 x86_64、AArch64、RISC-V RV64GC 和 Wasm。 没有一个后端能够涵盖所有四个并提供稳定的生产支持和 Go 友好的集成故事：
 - LLVM 和 MLIR 涵盖了所有四个，但规模巨大并且需要 cgo（或 shell）。 
- Cranelift涵盖x86_64 + AArch64 + RISC-V； Wasm 是“使用 Wasmtime”。 
- QBE和MIR覆盖三个CPU； 瓦斯姆不见了。 
- C-as-target 涵盖了所有内容（用户拥有的任何 C 编译器，加上用于 Wasm 的 Emscripten/wasi-sdk），新的 Mochi 依赖项为零。 
- Wasmtime AOT 涵盖了一切**通过使 Wasm 成为通用 IR**：Mochi 发出 Wasm 一次，`wasmtime compile`降低到原生。 

## §4 建议

 **第 1 阶段（MEP-42 1.0，目标 2026 年第三季度）：采用两个互补的后端。**

 - **主要 AOT 后端：C-as-target（根据`10_c_as_backend.md`).** Mochi 的编译器3 将 IR 降低为 C，将 shell 输出到用户的`cc`（更喜欢`zig cc`以实现无麻烦的交叉编译）。 这是唯一需要 Mochi 本身零新依赖项的后端，涵盖所有四个 MEP-42 优先级目标以及地球上的每个嵌入式工具链，并生成与用户的 C 编译器一样好的代码。 它还重用了 Mochi 现有的`runtime/tcc/`用于快速开发层编译的脚手架（libtcc 用于`mochi run`, GCC/Clang 为`mochi build`）。 
- **主要 JIT 后端：保留 golang-asm（根据`08_golang_asm.md`).** Mochi现有`runtime/jit/vm2jit`已经在 x86_64 和 arm64 上使用 twitchyliquid64/golang-asm 进行 JIT。 它是纯 Go，内置`go build`，并且对于解释器层 JIT 来说已经足够好了。 将其扩展到 RISC-V（存在重定位；不存在降低）。 对于 Wasm JIT，推迟（浏览器和 Wasmtime 处理该问题）。 

这对为 Mochi 提供了：零新的外部运行时依赖、每个 MEP-42 目标上的本机二进制文件、相同目标上的工作 JIT 以及干净的升级路径。 

**第 2 阶段（MEP-42 2.0，目标 2027）：添加 Wasmtime AOT 以及更高质量的原生 AOT。**

 - **Wasm 路径：`compiler3/emit/wasm`（每`12_wasmtime_aot.md`).** 本机 Wasm 发射器可解锁本机二进制文件的浏览器、边缘运行时和 Wasmtime AOT。 这是第一阶段之后杠杆率最高的单一功能。 
- **更高质量的本地 AOT：QBE（根据`03_qbe.md`).** 当用户需要比 C 质量更好的二进制文件时（小型启动、无 libc 依赖、更紧凑的代码），QBE 为我们提供了一个涵盖 x86_64+arm64+riscv64 的 500 KB 工具链。 QBE 比 LLVM/MLIR 更好地与 Mochi 的“小巧且易于破解”美学相结合。 

**第 3 阶段（推迟）：LLVM 作为重量级选项。** 如果 Mochi 需要矢量化、配置文件引导优化或 LTO 质量输出，请通过以下方式在 LLVM 中分层`compiler3/emit/llvmir`发射`.ll`文本和脱壳`llc`。 这避免了每个 Mochi 构建主机上的 cgo，同时保持 LLVM 选项可供安装它的用户使用。 

**第一阶段明确拒绝**：
 - libgccjit（GPL 传染）。 
- MLIR（在 Mochi 增加张量/GPU 支持之前，这是巨大的杀伤力）。 
- Cranelift 正在进行中（cgo 到 Rust 的摩擦太大；而是通过 Wasmtime AOT 间接到达 Cranelift）。 
- DynASM（Lua 构建依赖项，无 RISC-V）。 
- TCC/chibicc/Cuik 作为主要的原生后端（太不成熟或太狭窄）。 

## §5 一线外卖
 **阶段 1 = AOT 的 C-as-target + JIT 的 golang-asm。 第 2 阶段 = 添加 Wasm 发出和 QBE。** 此序列保留了 Mochi 的“纯 Go，构建时无本机 deps”身份，通过标准系统工具链为用户在每个 MEP-42 优先级平台上提供本机二进制文件，并在需要时为更高质量的后端留下干净的升级路径。
