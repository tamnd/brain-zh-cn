---
title: "代码生成设计"
description: "Codegen 管道、为什么使用 C IR、名称修改规则、类型降低表、使用“mochi_value”装箱类型的值表示、表达式降低、语句降低、for 循环降低、通过 setjmp 进行 try/catch、Marranget 模式匹配、模块、合并。"
tags: ["c-target", "research", "mep-45"]
weight: 5
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 05，Codegen 设计

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

本注释指定了转译器发出的 C 的*形状*和 IR
 它用来到达那里。 它是 MEP-45 的技术核心，
 旨在成为一个工作蓝图。 八种子语言的降级
 注释 01 §1-10 中描述； 本说明涵盖了跨领域
 机械师。 

## 1. 管道概述```
.mochi source
     │
     │  (existing) lexer, parser, type-checker, MIR construction
     ▼
Mochi MIR  ─►  M2C lowering  ─►  C IR (in-memory)  ─►  C printer  ─►  .c / .h files
                                                                     │
                                                                     ▼
                                                                cc + ld  ─►  native binary
```前三个阶段是从现有的 Mochi 编译器（
 解析器、类型检查器、MIR）。 MEP-45 添加了最右边的三个：
 **M2C 降低**、**C IR** 和 **C 打印机**。 M2C是唯一的地方
 Mochi 特定知识与 C 特定知识的结合。 

单独的“**构建驱动程序**”阶段句柄`cc`调用、运行时
 档案选择和链接； 注释 09 对此进行了介绍。 

## 2. 为什么需要 C IR

 最简单的选择是直接从 MIR 打印 C 字符串。 我们拒绝这个
 因为：

 - C 有词法约束（前向声明、头文件/源代码分割、
 单一定义规则）字符串打印处理得很差。 
- 优化和风格化（不断折叠、死库
 消除、评论放置、重复名称删除）想要一个
 可操纵的树。 
- 测试工具需要在结构上比较 C 输出，而不是
 从文本上讲，为了跨格式更改的黄金测试稳定性。 
- C IR 也是我们的格式`--emit-c-ir`调试标志，有用
 对于想要在不阅读印刷品的情况下检查下降情况的用户
 C.

 C IR 是一个小型数据结构，松散地建模于 TinyCC 的 AST 和
 在 Cone/Roc 降低 IR 上。 它有14种节点类型：

 | 亲切 | 注意|
 |------|------|
 |`TUnit`| 翻译单位（a`.c`文件及其包含、声明、定义) |
 |`TInclude`|`#include "..."`或者`<...>`|
 |`TPragma`|`#pragma`线 |
 |`TTypedef`|`typedef T name;`|
 |`TStructDecl`| 转发/完整结构声明 |
 |`TUnionDecl`| 联合体也是如此（罕见；用于求和类型降低）|
 |`TGlobalDecl`|`extern T name;`在标题 |
 |`TGlobalDef`|`static T name = init;`在源文件中 |
 |`TFunctionDecl`| 标题中的原型 |
 |`TFunctionDef`| 源文件中的正文 |
 |`TBlock`|`{ stmts... }`|
 |`TStmt`| If、While、For、Switch、Return、Break、Continue、Expr、Goto、Label、Asm |
 |`TExpr`| Lit、Var、Call、BinOp、UnOp、Index、Member、Cast、Cond、Sizeof、Compound |
 |`TComment`| 块/内联； 保留用于源映射回溯 |

 这*不是*一个可移植的 C AST（没有 clang AST 副本，没有 GCC GENERIC
 克隆）。 它足以往返我们发出的 C 子集，并且
 没有一种节点更多。 

## 3. 名称修改

 确定性、可逆且 ABI 稳定。 规则：

 1. 包限定符：`<package>_`，包路径组件由`_`。 一个包裹在`./util/format.mochi`成为前缀`util_format_`。 
2.符号名称：1对1 ASCII标识符字符； 非 ASCII 获取`_u<hex>`（例如。`π`→`_u03c0`）。 
3.类型参数实例化：附加为`__<inst>`， 和`<inst>`通过连接类型名称来构造`_`，以及使用原始类型
 缩写`i64`/`f64`/`bool`/`str`。 所以`list<int>`变成`mochi_list__i64`，和一个用户`Pair<int, string>`变成`pkg_Pair__i64_str`。 
4. 类型上的方法：`<type>__<method>`。`Circle.area`变成`pkg_Circle__area`。 
5. 变体构造函数：`<typename>__<variantname>`。`Tree.Leaf`变成`pkg_Tree__Leaf`。 判别标签是`pkg_Tree_TAG__Leaf`。 
6. 内部助手：前缀`mochi_internal__`。 预订的; 从不碰撞
 带有用户代码，因为 Mochi 标识符不能包含`__`。 
7.与C关键字重叠的Mochi关键字：`import`不被发射（
 转译器在代码生成之前解析它）； 用户定义的`static`/`extern`/`volatile`/`register`/`restrict`/`inline`是
 重写为`_`后缀 （`extern_`,`static_`）。 

反向映射（demangler）是一个工具，`mochi-demangle <name>`，使用者
 调试输出和崩溃报告。 

## 4. 类型降低

 | 麻糬型| 降低C | 笔记|
 |------------|------------|--------|
 |`int`|`int64_t`| 始终 64 位 |
 |`float`|`double`| IEEE 754 二进制64 |
 |`bool`|`bool`| C23 关键字 |
 |`string`|`mochi_str`| { uint8_t *字节； size_t 长度； uint32_t 哈希； } |
 |`time`|`mochi_time`（自 Unix 纪元 UTC 起的 int64_t ns）| |
 |`duration`|`mochi_dur`（int64_t ns）| |
 |`list<T>`|`mochi_list__<T>`| { T *数据; size_t 长度，上限； uint32_t hdr； } |
 |`map<K,V>`|`mochi_map__<K>_<V>`| 瑞士表或链式哈希 |
 |`set<T>`|`mochi_set__<T>`| 别名为`mochi_map__<T>_unit`|
 | 记录`T { ... }`|`struct pkg_T`| 普通 C 结构 |
 | 求和型`T = A | B(...)`|`struct pkg_T { pkg_T_tag tag; union { ... } u; }`| 标签字+有效负载联合 |
 |`fun(A,B): C`|`mochi_closure_<sig>`| { 代码-ptr; 环境指针； } 两字胖指针 |
 |`error`|`mochi_error`| { 代码：int； 消息：mochi_str； 原因：opt<错误>； } |

 尺寸（在规范 LP64 目标上）：

 -`mochi_str`：指针的 16 个字节/len + 4 个哈希 = 之后的 24 个字节
 填充。 我们接受会员测试快速路径的 4 字节税。 
-`mochi_list__T`：24字节标头+有效负载缓冲区。 
-`mochi_map__K_V`：32字节头+槽缓冲区。 
- 闭包：16 字节。 
- 总和类型：标记字（4 字节）+ 有效负载（variant-max + 填充）。 

这`<hdr>`列表/映射/字符串中的 32 位字包含一个临时位、一个
 GC 管理的标志，以及 Perceus RC 后端的标签。 

## 5. 值表示：单态，有利基案例

 根据设计理念 §5，默认为单态。 三种特殊情况：

 ### 5.1`any`和未知形状的 FFI 值

 一个`fetch`无类型 JSON 或`generate text`回报`string`，但是
 一个`load X as map<string, any>`返回异构映射。 我们添加一个`mochi_value`盒装类型:```c
typedef struct {
    uint8_t  kind;     // tag
    uint32_t reserved;
    union {
        int64_t      i;
        double       f;
        bool         b;
        mochi_str    s;
        void        *p;  // list/map/record handle
    } v;
} mochi_value;
```**仅**用于 FFI 边界并用于`any`-键入的程序文本。 的
 类型检查器证明在哪里`any`实际上出现了，所以盒装类型确实出现了
 不会泄漏到纯 Mochi 循环中。 

### 5.2 跨越模块边界的闭包

 当跨包导出闭包时，其单态化
 captures 是不安全的（接收者不知道环境的形状）。 的
 codegen 发出一个已擦除的版本，其中包含`void *`env 和每次调用
 调度垫片。 类型检查器保证垫片的签名。 

### 5.3 Sum型利基优化

 一个`?T`（选项）在类似指针的类型上折叠`None`标记到
 nullptr表示，保存一个标签字。 一个`bool | None`降低至
 单个 4 位代码。 代码生成器有一个小的利基规则表； 如果一个
 type 没有利基，它会退回到显式标签+联合布局。 

## 6. 表达降低

 Mochi 表达式将一对一转换为具有三个的 C 表达式
 例外情况：

 1. **短路`&&`/`||`** 作为 C 发出`&&`/`||`和
 继承C的短路语义。 没有特别降低。 
2. **`if/then/else`表达式** 降低为 C 三元 `cond ? 然后：
 否则`. Statement-position `如果/否则` lowers to a C `如果`带有一个
 屈服值温度：```c
   T tmp; if (cond) { tmp = ...; } else { tmp = ...; }
   ```3. **`match`表达式** 低于 Marranget 决策树算法
 （见§10）。 

溢出注意事项：`int + int`是`mochi_iadd(a, b)`，一个宏
 扩展到`__builtin_add_overflow`在调试版本中检查添加
 （陷阱通过`mochi_panic`），以及简单的`+`在发布版本中。 同样适用于`isub`,`imul`,`ineg`,`idiv`（还检查零）。 

## 7. 语句降低

 | 麻糬| C |
 |--------|---|
 |`let x = e`|`T x = (e);`在范围内（也强制不通过标志重新绑定）|
 |`var x = e`|`T x = (e);`|
 |`x = e`|`x = (e);`（仅当`x`是`var`) |
 |`if c { ... } else { ... }`|`if (c) { ... } else { ... }`|
 |`while c { ... }`|`while (c) { ... }`|
 |`for x in range_or_list { ... }`| 参见§8 |
 |`break`/`continue`|`break;`/`continue;`|
 |`return e`|`return e;`|
 |`try { ... } catch e { ... }`| 参见§9 |

 缩进：4 个空格，K&R 大括号，最大行长度 100 列。 

## 8.`for`降低

 三种句法形式涵盖了该语言的所有内容：```mochi
for i in lo..hi  { body }            // range
for x in list_expr { body }          // list / set
for k in map.keys() { body }         // map (and similarly .values(), .entries())
for ch in string_expr { body }       // utf-8 code-point cursor
```范围形式的降低是普通的 C`for`环形：```c
for (mochi_int i = (lo); i < (hi); i++) { body }
```降低列表形式会将光标展开到临时位置以避免
 重新评估源表达式：```c
{
    mochi_list__T __xs = (list_expr);
    for (size_t __i = 0; __i < __xs.len; __i++) {
        T x = __xs.data[__i];
        body
    }
}
```字符串形式使用`mochi_str_iter`光标：```c
{
    mochi_str __s = (string_expr);
    mochi_str_iter __it = mochi_str_iter_init(__s);
    mochi_str ch;
    while (mochi_str_iter_next(&__it, &ch)) {
        body
    }
}
```映射迭代使用哈希表游标，它是无序的`.keys()`/`.values()`当需要稳定性时插入排序
 （查询层使用插入顺序专业化）。 

Break 并继续遍历单个封闭的 for/while，Mochi 没有
 标记为断裂，简化了下降过程。 

## 9.`try / catch`降低

 展开的单位是 try 块。 降低：```c
{
    mochi_jmp_buf __jb;
    mochi_jmp_buf *__prev = mochi_set_jb(&__jb);
    if (setjmp(__jb.buf) == 0) {
        // try body
    } else {
        mochi_error e = mochi_take_pending_error();
        mochi_set_jb(__prev);
        { /* catch body, e in scope */ }
        goto __try_end;
    }
    mochi_set_jb(__prev);
    __try_end: ;
}
```一个`throw e`（仅由内置发射；Mochi 没有表面`throw`）
 来电`mochi_throw(e)`，它将错误写入线程本地存储
 和`longjmp`到当前的`mochi_jmp_buf`。 

每个成本约为 50 ns`try`在 M 级硬件上并避免 C++
 基于表的展开（我们不能从纯 C 移植中使用它）。 
代数效应处理程序保留给第 3 阶段； 本地化的
 这种降低的结构使得交换变得容易处理。 

## 10. 模式匹配降低

 我们实施了 Marranget 2008（“编译模式匹配以做出良好的决策”）
 树”）作为规范算法。 编译器：

 1. 从手臂构建决策树，共享公共前缀。 
2. 将非详尽匹配报告为编译时错误。 
3. 将冗余臂报告为编译时警告。 
4. 发出一个嵌套的 C`if/else if`链条或`switch (tag)`当头
 鉴别器是一个标签词。 

对于具有 N 个变体的总和类型，降低为：```c
switch (val.tag) {
case PKG_TREE_TAG__Leaf:
    /* arm body for Leaf */
    break;
case PKG_TREE_TAG__Node:
    {
        T1 l = val.u.Node.left;
        T2 v = val.u.Node.value;
        T3 r = val.u.Node.right;
        /* arm body for Node */
    }
    break;
default:
    mochi_unreachable("non-exhaustive match");
}
```通配符`_`双臂塌陷至`default`案件。 嵌套模式
 递归：a`Node(Leaf, _, _)`外部图案展开为两个开关。 

## 11.模块编译

 一个 Mochi 包 → 一个 C 翻译单元（`.c`) 加一个标头
 （`.h`）。 标头导出`extern`声明`export`- 标记
 符号。 来源决定一切； 非导出符号是`static`。 

包间引用通过别名前缀映射（第 3.1 节）。 
转译器发出一个`#include "<package_path>.h"`在任何的顶部
 引用另一个包的文件。 

对于循环包导入（Mochi 不允许，但 C 输出
 不能依赖于此）：类型检查器通过以下方式打破循环
 在“共享类型”标头中向前声明不透明结构 shell。 

标题组织：```c
// util_format.h
#ifndef MOCHI_PKG_util_format_H
#define MOCHI_PKG_util_format_H
#include "mochi/core.h"
extern mochi_str util_format_debug(mochi_value x);
extern mochi_str util_format_json(mochi_value x);
#endif
```

```c
// util_format.c
#include "util_format.h"
mochi_str util_format_debug(mochi_value x) { ... }
mochi_str util_format_json(mochi_value x) { ... }
```程序的入口点生成为`main.c`:```c
#include "mochi/core.h"
#include "main.h"
int main(int argc, char **argv) {
    mochi_init(argc, argv);
    int rc = mochi_internal__main_program();
    return mochi_shutdown(rc);
}
```## 12. 整个程序合并（可选）

 环境保护部机构允许`--amalgamate`发出单个信号的标志`.c`包含所有包、运行时、sqlite 样式的文件。 有用的
 对于：

 - 用于嵌入的可重复的单文件发行版。 
- 没有 ThinLTO 机械的 LTO； C 编译器可以看到一切。 
- Cosmopolitan / wasi-libc 编译受益于
 单文件输入。 

合并只是每个包的确定性串联
 文件加上运行时源。 标识符不会发生冲突，因为
 名称修改 (§3) 以包为前缀。 

## 13.调试信息

 转译器发出`#line`将每个 C 语句映射回来的指令
 到它的 Mochi 源代码行：```c
#line 42 "main.mochi"
mochi_int n = mochi_iadd(a, b);
```这足以用于`gdb`/`lldb`至步麻糬源。 对于矮人
 表达式级调试，第 2 阶段增强功能发出每个 Mochi 表达式
 调试器可以通过 Python 漂亮打印的合成局部变量
 漂亮的打印机。 

## 14. 转译器执行的优化（不是 C 编译器）

 C 编译器处理普通优化（内联、CSE、DCE、LICM）。 
转译器对 C 编译器执行 *Mochi 特定的* 优化
 看不到：

 1. **列表文字克隆** (VM-enhance 0951 §1)：在函数体内，`[1, 2, 3]`每次调用时都会被克隆。 推断为堆栈本地数组
 当类型检查器证明无法逃脱时。 
2. **字符串驻留**：常量字符串被去重成一个
 每个模块的符号表。 
3. **求和型利基包装** (§5.3)。 
4. **`for`超过`lo..hi`** 具有恒定的边界和简单的主体
 当身体没有副作用时展开1-4倍。 
5. **闭包去虚拟化**：当闭包传递给更高阶时
 函数和调用点是单一目标，间接调用
 解析为直接调用。 
6. **查询融合**：`from x in xs where p select f`变成单身`for`循环与`if (p) result.push(f(x))`，无中间体
 物化。 
7. **尾部位置识别**（第 2 阶段，选择加入）：自我尾部调用
 用途`[[gnu::musttail]]`当受到支持时，回落到`goto`循环
 不转换时。 

每个优化都可以通过独立切换`--O-<name>=on|off`为了可测试性。 

## 15.输出稳定性

 给定输入，C 输出是确定性的：

 - 文件顺序：按包路径字典顺序。 
- 文件内的符号顺序：类型 decls → 全局 → fns，每个
 按损坏的名称按字母顺序排列。 
- 注释包括源路径（`-ffile-prefix-map`保留这些
 可重现）。 
-`#line`指令使用类型检查器看到的路径（之后`--remap-source`）。 

这种决定论是一个*门*：BG CI 运行转译器两次并且
 比较输出； 任何更改都会导致构建失败。 

## 16. 每个目标的调整

 一个小`target.json`选择每个目标的代码生成调整：

 | 目标| 调整|
 |--------|--------|
 | linux-amd64 | linux-amd64 | 默认。`-fcf-protection=full`。 |
 | linux-arm64 | linux-arm64 |`-mbranch-protection=standard`（PAC+BTI）。 |
 | macOS-arm64 |`MAP_JIT`不需要（C 目标中没有 JIT）。 相同的`-mbranch-protection`。 |
 | Windows-x64 | MSVC ABI； 结构通过隐藏指针返回（按值的小结构）。 |
 | wasm32-瓦西 | 不`setjmp/longjmp`关于异步； 将误差模型切换为`__builtin_wasm_throw`-风格的陷阱和恢复。 |
 | 自由bsd-amd64 | 就像Linux一样，`-lpthread`->`-lthr`。 |
 | 裸机 | 代替`mochi-net`/`mochi-stream`与存根。 仅静态分配器。 |

 这些都是被动覆盖； 每个用户的来源都是相同的
 目标。
