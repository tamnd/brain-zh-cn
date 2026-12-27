---
title: "类型系统降低"
description: "类型系统降低细节：泛型/单态化、记录、具有利基优化的总和类型、具有胖指针的闭包、具有SSO的字符串、列表、具有瑞士表的映射、集合、时间/持续时间、具有内置代码表的错误值。"
tags: ["c-target", "research", "mep-45"]
weight: 6
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 06，类型系统降低细节

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

注释 05 的同伴。重点关注类型系统角落以及它们如何
 成为 C 类型和 C 不变量。 本说明假设 codegen 脚手架
 在注释 05 中，一次详细阐述一件作品。 

## 1. 泛型和单态化

 Mochi 的表面泛型仅限于集合上的 **类型参数
 以及用户记录/总和类型**（文档中没有更高种类的类型，没有
 特征/类型类系统浮出水面）。 转译器执行完整的
 单态化：

 1. 型式检查后，精化员记录每一个混凝土
 在程序中观察到的实例化（`list<int>`, `对<字符串,
 列表<浮动>>`, `选项<树>`)。 
2. 对于每个实例化，一个新的 C 类型和一组新的方法/助手
 函数被发射。 
3. 重复数据删除：跨包的相同实例化为一个
 使用注释 05 §3 中的修改规则的单个 C 类型。 
4. 多态递归在类型检查时被拒绝（泛型递归）
 函数不能在严格更大的类型上调用自身），这使得
 单态化集有限。 （MEP 机构必须验证规格
 排除这种情况； 如果没有，则使用盒装的 Phase-2“多态存根”`mochi_value`是后备。）

 实例化集是对整个程序的封闭分析，
 所以它要求编译器立即查看所有包。 对于`mochi build`路径这很好； 对于单独编译（第 3 阶段）
 转译器必须延迟地发出专业化存根。 

## 2. 记录（结构类型）```mochi
type Book {
  title: string
  author: Person
  pages: int
  tags: list<string>
  metadata: map<string, string>
  published: bool
}
```降低：压缩的 C 结构。 C 结构体中的字段顺序是 *source
 订单*（所以`published: bool`生活在年底`Book`，以及
 由于缓存原因，编译器不会默默地重新排序）。 这条规则
 存在有两个原因：

 - 确定性 ABI：由该转译器生成的书必须布局
 在每个受支持的目标上都相同。 
- 往返`print(book)`：漂亮的打印机在源代码中行走
 订单。 

C 结构布局仍然具有 C 填充规则。 转译器不
 注射`__attribute__((packed))`（这会在未对准时触发 UB
 加载到arm64上）。 相反，转译器可以*在源处重新排序
 level* 当且仅当用户选择加入时`@layout(compact)`于
 类型（第 2 阶段）。 对于 v1，源顺序获胜。 

构造函数：```c
struct pkg_Book pkg_Book__new(
    mochi_str title, struct pkg_Person author, mochi_int pages,
    mochi_list__str tags, mochi_map__str_str metadata, bool published);
```现场访问`b.title`降低至`b.title`（C 编译器匹配
 字段名称）。 现场更新`b.pages = 5`**不允许**如果
 绑定控股`b`是`let`; 在下面`var`，降低是普通的C
 作业。 

结构平等是领域方面的：```c
bool pkg_Book__eq(struct pkg_Book a, struct pkg_Book b);
```当使用该类型时自动发出`==`/`!=`/`set<Book>`/`map<Book, ...>`。 

## 3. 求和类型```mochi
type Tree = Leaf | Node(left: Tree, value: int, right: Tree)
```降低：```c
typedef enum {
    PKG_TREE_TAG__Leaf,
    PKG_TREE_TAG__Node,
} pkg_Tree_tag;

struct pkg_Tree {
    pkg_Tree_tag tag;
    union {
        struct { /* empty */ } Leaf;
        struct {
            struct pkg_Tree *left;     // boxed, to break recursion
            mochi_int       value;
            struct pkg_Tree *right;
        } Node;
    } u;
};
```构造函数发出工厂函数：```c
struct pkg_Tree pkg_Tree__Leaf(void);
struct pkg_Tree pkg_Tree__Node(struct pkg_Tree *l, mochi_int v, struct pkg_Tree *r);
```递归变体有效负载使用堆分配的框； 非递归
 有效负载内联。 转译器在类型检查时证明递归，并且
 相应的框。 

相等：标记比较，然后每个变体字段比较。 自动派生；
 与记录路径共享。 

### 3.1 利基优化

 两种特殊情况：

 -`?T`（`type Option<T> = None | Some(T)`） 和`T`指针状的
 值（字符串、列表、映射、记录句柄）：`None`是`nullptr`,`Some(x)`是`x`。 没有标签词。 
- 两个变体的无效枚举（例如`type Side = Left | Right`）降低到
 一个单一的`uint8_t`。 

考虑的第三种情况：低 3 的平台上的指针标记
 指针的位未被使用。 推迟到第 2 阶段，代码生成保存
 是真实的（根据 Lobster 论文，在 BG 语料库上约为 6%），但是
 可移植性成本高（wasm32 指针，arm64 带 MTE）。 

### 3.2 GADT 和改进的模式

 不在语言表面。 没有工作要做。 

## 4. 函数类型和闭包

 Mochi 函数类型是结构化的：`fun(int, string): bool`比赛
 具有该签名的任何函数（自由或方法或箭头）。 

降低：```c
typedef struct {
    bool (*code)(void *env, mochi_int a, mochi_str b);
    void *env;
} mochi_closure__bool_i64_str;

bool mochi_closure__bool_i64_str__call(
    mochi_closure__bool_i64_str f, mochi_int a, mochi_str b) {
    return f.code(f.env, a, b);
}
```自由函数得到一个`env == NULL`适配器。 箭头函数得到一个`env`- 持有他们的捕获物的结构。 方法值得到`env == self`垫片。 

转译器尝试尽可能去虚拟化（注意 05 §14，第 5 项），
 但是闭包调用站点永远不会编译成比这“更少”的东西
 两次加载+间接调用序列。 现代 x86 上的成本约为 3-4 个周期
 和arm64，分支目标预测器可以很好地预测，只要
 调用点是单态的。 

### 4.1 闭包环境堆规则

 如果闭包逃逸了它的词法范围（向上返回，存储在
 记录，在通道上发送），env 结构是堆分配的并且
 GC 管理。 如果闭包没有逃逸（在同一个内部单独使用
 函数），env 结构是堆栈分配的。 

逃逸分析是保守的：任何传递给函数的闭包
 除非被调用者被注释，否则参数被视为转义`@no_escape`（第二阶段属性）。 对于 v1，所有闭包都进行堆分配
 当他们捕获任何东西时他们的环境。 这才是安全正确的
 默认； 绩效工作是第二阶段。 

## 5. 字符串`mochi_str`是一个不可变的 UTF-8 字节切片，带有预先计算的哈希值：```c
typedef struct {
    const uint8_t *bytes;
    size_t         len;       // byte length
    uint32_t       hash;      // FxHash or wyhash, computed at construction
    uint32_t       flags;     // interned, gc-managed, …
} mochi_str;
```索引`s[i]`以单字符形式返回第 i 个*代码点*`mochi_str`。 光标：```c
typedef struct { const uint8_t *p; const uint8_t *end; } mochi_str_iter;
mochi_str_iter mochi_str_iter_init(mochi_str s);
bool mochi_str_iter_next(mochi_str_iter *it, mochi_str *out_char);
```游标处理 BOM、代理项和无效 UTF-8（替换
 每个 Unicode TR-36 的字符）。 

级联`+`:```c
mochi_str mochi_str_cat(mochi_str a, mochi_str b);
```短字符串优化：≤ 22 字节的字符串内联存储在`mochi_str`结构体（`bytes`重新解释为缓冲区，长度为低 6
 的位`flags`）。 这是第 2 阶段优化，v1 始终进行堆分配。 

实习：源中的字符串文字在每个模块中进行重复数据删除
 代码生成时间。 运行时实习*不是*自动的； 选择加入`mochi_str_intern(s)`返回规范句柄`map<string, T>`热循环。 

## 6. 列表`mochi_list__T`是一个可增长的稠密向量：```c
typedef struct {
    T       *data;
    size_t   len;
    size_t   cap;
    uint32_t flags;     // gc, frozen, owned, ...
} mochi_list__T;
```容量政策：摊销加倍，下限为 4。附加为
 摊销 O(1)。 级联`a + b`分配一个新的长度列表`a.len + b.len`。 

“每次调用都会克隆列表文字”规则 (VM-enhance 0951 §1)：

 - a 中的编译时常量文字`let`顶层绑定：发出
 作为`static const`大批; 包装器在启动时构建一次。 
- 函数体中的常量文字：作为 `mochi_list__T_new3(1,
 2, 3)` 调用，始终分配。 
- 函数体中的变量文字：相同。`[]`always returns a
fresh empty list.

 这是根据 VM 增强规范，该规范是该语言的规范。 

## 7. Maps`mochi_map__K_V`是瑞士表（绳索式）`K`hashable. 的
 hash function is statically resolved from`K`:

 -`int`,`bool`，类似枚举标签的总和标签：身份（然后与
 乘法哈希来打破聚类）
 -`string`：预先计算的`hash`场上`mochi_str`- 记录类型：逐字段哈希，与旋转混合器相结合```c
typedef struct {
    /* opaque slot array */
    void    *slots;
    size_t   len;
    size_t   cap;
    uint32_t flags;
} mochi_map__K_V;
```应用程序编程接口：```c
V        mochi_map__K_V__get(mochi_map__K_V m, K key);     // panic on miss
bool     mochi_map__K_V__try_get(mochi_map__K_V m, K key, V *out);
void     mochi_map__K_V__set(mochi_map__K_V *m, K key, V value);
bool     mochi_map__K_V__contains(mochi_map__K_V m, K key);
size_t   mochi_map__K_V__len(mochi_map__K_V m);
```查询层需要插入顺序迭代。 第二个味道，`mochi_omap__K_V`，持有一个辅助`mochi_list__K`of insertion order
 键，是 DSL 发出的查询类型`from x in m`。 This is a
 单独的类型，因此热非查询映射不会支付成本。 

## 8. Sets

 一个`mochi_set__T`结构上是`mochi_map__T_unit`在哪里`unit`是一个
 零字节哨兵。 代码生成器省略了地图的值槽，
 节省价值侧存储。 

## 9. 时间和持续时间```c
typedef int64_t mochi_time;       // ns since Unix epoch UTC
typedef int64_t mochi_dur;        // ns
```

`std/time.now()`来电`clock_gettime(CLOCK_REALTIME, &ts)`在 POSIX 上，`GetSystemTimePreciseAsFileTime`在 Windows 上。`parse_iso`和`format_iso`是运行时函数。 算术是普通整数
 带有溢出检查的算术。 

## 10. 错误值```c
typedef struct mochi_error {
    int32_t        code;       // 0 = no-error, negative = built-in, positive = user
    mochi_str      message;
    struct mochi_error *cause; // chained, optional
} mochi_error;
```内置代码记录在`mochi/errors.h`:

 | 代码| 名称 | 来源 |
 |------|------|--------|
 | -1 |`MOCHI_ERR_FETCH`| 网络或 HTTP 非 2xx |
 | -2 |`MOCHI_ERR_PARSE`| JSON / YAML / CSV 解码 |
 | -3 |`MOCHI_ERR_TYPE`| 运行时类型不匹配（来自`mochi_value`展开） |
 | -4 |`MOCHI_ERR_INDEX`| OOB 索引/缺少键 |
 | -5 |`MOCHI_ERR_DIVZERO`| 整数除以零 |
 | -6 |`MOCHI_ERR_OVERFLOW`| 整数溢出（仅限调试版本）|
 | -7 |`MOCHI_ERR_FFI`| FFI 子进程失败 |
 | -8 |`MOCHI_ERR_LLM`| 提供者错误来自`generate`|
 | -9 |`MOCHI_ERR_ASSERT`|`expect false`|

 用户错误获取代码≥1； 运行时通过一个`mochi_panic`构造一个对应的`mochi_error`和`mochi_throw`s。 

## 11.效果标签（未来）

 目前的语言表面没有代数效应系统
 来源。 欧洲议会议员机构应记录*如果*未来的欧洲议会议员增加了一个（
 威胁模型文档提到`meta`影响于`OpUnseal`），C
 目标已准备好：每个效果功能被线程化为隐藏
 参数通过任何使用它的函数，匹配 Koka
 能力传递翻译。 

对于 v1：没有额外的参数。 

## 12. 类型检查器 → 代码生成接口

 MIR 将每种类型作为完全实例化的`MType`。 代码生成器
 访问每个`MType`通过记忆的降低功能恰好一次`lower_type(MType) -> CType`。 记忆确保两个相同`MType`共享一个 C 类型和一组助手。 

下降幅度总计：每`MType`类型检查器发出的有一个 C
 降低。 MEP 机构必须列出每个案例，并且测试门必须
 每个至少用一个固定装置覆盖所有这些。
