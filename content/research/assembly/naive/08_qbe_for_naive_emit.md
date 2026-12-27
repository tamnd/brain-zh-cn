---
title: "QBE 作为一个简单但足够好的后端"
description: "Quentin Carbonneaux 的 14k-LOC SSA 编译器后端，针对文本 SSA IR 中的 x86-64、arm64 和 riscv64。 “用 10% 的代码实现 70% 的 LLVM”的说法。 如果编写我们自己的发射器感觉太冒险，那么自然的后退。"
tags: ["native-codegen", "naive"]
weight: 80
date: 2026-05-18T18:08:55+07:00
---

## §1 出处

 - 作者：Quentin Carbonneaux（耶鲁大学），其他合作者为 arm64 和 riscv64 做出了贡献。 
- 规范站点：https://c9x.me/compile/。 
- 源镜像：https://github.com/8l/qbe。 
- 许可证：麻省理工学院。 
- Drew DeVault (SourceHut) 介绍 FOSDEM 2022：https://archive.fosdem.org/2022/schedule/event/lg_qbe/attachments/slides/4878/。 
- Bill Mill 的注释：https://notes.billmill.org/programming/compilers/QBE.html。 
- Go 包装器（无 cgo）：`modernc.org/libqbe`(https://pkg.go.dev/modernc.org/libqbe)，QBE 到 Go 的端口。 

## §2 技术/贡献

 QBE 的价值主张：采用简单文本形式的 SSA IR，运行一小组标准优化（不断折叠、死代码消除、基本复制传播、简单的循环不变代码移动），通过小型后端生成本机代码。 

**输入 IR 形状**（来自 c9x.me 文档）：```
function w $sum(l %array, w %n) {
@start
    %s =w copy 0
    %i =w copy 0
@loop
    %cond =w csltw %i, %n
    jnz %cond, @body, @end
@body
    %offset =l extsw %i
    %ptr =l add %array, %offset
    %ld =w loadw %ptr
    %s =w add %s, %ld
    %i =w add %i, 1
    jmp @loop
@end
    ret %s
}
```前端（您的语言）只需要编写这个文本 SSA。 QBE 处理 SSA->机器。 每个端口的尺寸（根据 FOSDEM 2022）：
 - x86_64：2,118 LOC
 - aarch64：1,665 LOC
 - riscv64：1,458 LOC

 总后端 ~14k LOC。 使用 -O2 时 QBE 本身的编译时间约为 2 秒。 

**ABI：** QBE 完全实现了 C ABI，因此 QBE 编译的函数可以与 C 库进行互操作。 与 LLVM 相比，这是一个重要的功能，LLVM 的每个前端都重新实现了 ABI。 

## §3 哪里闪光，哪里失败

 **闪耀：**
 - 三种开箱即用的架构：x86-64、arm64、riscv64。 
- 文本 IR 很容易从任何前端发出（无需 API 绑定）。 
- 完全符合 C ABI，因此我们可以轻松链接到系统库。 
- 足够小，可以在长周末从头到尾地阅读。 
- 根据项目自己的基准，充分优化，输出约为 LLVM-O2 质量的 70%。 

**失败：**
 - SSA 构建由前端负责，除非您使用辅助库。 
- 无JIT模式； QBE 仅是 AOT。 你掏钱去`qbe`， 然后`as`， 然后`ld`。 
- 无 Windows COFF 后端； 仅限 Linux ELF 和 macOS Mach-O。 
- 没有 SIMD/向量代码生成器，没有 LTO，没有 PGO。 
- 编译速度比复制和修补或纯模板慢，但仍比 LLVM 快 10-20 倍。 

## §4 状态（2026 年 5 月）

 - 由 Drew DeVault 的系统语言 **Hare** 语言 (https://harelang.org/) 用于生产。 Hare 将 QBE 作为其唯一的后端。 
- 由 **cproc** (Michael Forney) 使用，一个小型 ISO C11 编译器。 
- 由 **Myrddin** (Ori Bernstein) 实验性使用。 
- 2023年RISCV64端口落地； arm64 端口在 2022-2024 年成熟。 
- 2024 年 Debian 打包讨论（Bug#1070495）确认 amd64+arm64+riscv64 架构支持是有意且稳定的。 
- Go 端口`modernc.org/libqbe`让 Go 程序在进程内链接 QBE，无需使用 cgo。 

## §5 Mochi 的工程成本

 两种实现路径：

 **路径 A：Shell 到 QBE 二进制文件。**
 - 1 周：在 CI 中安装 QBE，供应商已知良好的版本。 
- 2周：写`compiler3/emit/qbe.go`走路的`compiler3/ir/`并发出 QBE 文本 SSA。 
- 1 周：运行的驱动程序`qbe input.ssa | as | ld -o output`每个目标三倍。 
- 1 周：烟雾测试`compiler3/corpus/`。 
- 总计：一项 ISA 约 5 周，arm64 和 riscv64 各约 1 周（仅更改 QBE 目标标志）。 

**路径B：链接`modernc.org/libqbe`处理中。**
 - 1 周：将 libqbe 集成为 Go 依赖项。 
- 3 周：从编译器 3 IR 到 QBE 内存 IR 的发射器（比文本更丰富的 API）。 
- 1周：司机。 
- 总计：约 5 周，加上超出 QBE 已支持范围的每个架构的零成本。 

路径 B 是首选，因为 Mochi 可以保持纯 Go-no-cgo（libqbe 是 Go 端口，没有原生 QBE 依赖项）。 

这比编写我们自己的发射器便宜得多，并且代码质量底线明显更高（QBE 内置了标准优化）。 

## §6 Mochi 适配说明

 -`compiler3/ir/`提供类型化操作； 我们将其降低至 QBE SSA。 许多 Mochi 操作都有直接等价物（`add`,`mul`,`load`,`store`、分支机构）。 
-`runtime/vm3/cell.go`定义Cell为8字节； 我们将 Cell 表示为 QBE`l`（64 位整数）并通过 QBE 中的位域操作使用类型标签。 
-`runtime/vm3/arenas.go`成为一组 QBE 可调用的运行时函数：`mochi_alloc_int(l) -> l`,`mochi_alloc_string(l, l) -> l`， ETC。
-`compiler3/emit/`得到一个新文件`qbe_emit.go`。 
-`compiler3/regalloc/`和`compiler3/opt/`变得不必要，因为 QBE 可以处理这两件事。 

QBE 路径还免费为我们提供了**C-ABI 兼容的二进制文件。** Mochi 程序成为其他语言可以调用的动态库。 这是我们偶然获得的 MEP-42 重大胜利。 

## §7 MEP-42 的开放问题

 - libqbe 与 shelling out：我们想要 libqbe （进程内）的运行时简单性还是 shelling out 的部署简单性？ 
- Windows：QBE 没有 COFF 后端。 我们是否仅通过 WSL2 发布 Mochi-on-Windows，还是为 Windows 维护并行的 chibicc 式发射器？ 
- 单元格表示：位域标签还是影子标签数组？ QBE 不支持标记指针，因此我们在 IR 中进行编码。 
- GC 集成：QBE 没有 GC 挂钩。 Mochi 的 arena 模型大多是无 GC 的，但对于循环收集，我们需要堆栈遍历原语。 可以发出在安全点调用 vm3 GC 助手的 QBE。 
- 构建依赖关系：我们是否在以下情况下供应 QBE 源`vendor/qbe/`或拉`modernc.org/libqbe`作为 Go 模块？ 

## §8 参考文献

 - QBE 官方网站：https://c9x.me/compile/。 
- QBE GitHub 镜像：https://github.com/8l/qbe。 
- Drew DeVault 的 FOSDEM 2022 简介：https://archive.fosdem.org/2022/schedule/event/lg_qbe/。 
- Brian Callahan，“让我们亲身体验 QBE”（2021 年）：https://briancallahan.net/blog/20210829.html。 
- Modernc.org/libqbe Go 端口：https://pkg.go.dev/modernc.org/libqbe。 
- Hare 语言（生产 QBE 消费者）：https://harelang.org/。 
- cproc（QBE 上的 C 前端）：https://sr.ht/~mcf/cproc/。
