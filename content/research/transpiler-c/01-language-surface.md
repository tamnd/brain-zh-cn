---
title: "语言表面"
description: "每个 Mochi 构建的 MEP-45 代码生成器都必须降低：价值核心、功能核心、集合核心、ADT 核心、查询 DSL、流/代理核心、逻辑、AI/FFI、测试、模块、错误模型、并发语义。"
tags: ["c-target", "research", "mep-45"]
weight: 1
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究笔记 01，Mochi 语言表面

 作者：MEP-45 的研究通行证（Mochi → C 转译器）。 
日期：2026年5月22日（GMT+7）。 
资料来源：`docs/features/*.md`,`docs/index.md`,`docs/common-language-errors.md`,`mcp/cheatsheet.mochi`,`ROADMAP.md`,`examples/v0.2`–`v0.7`、规范安全
 规格`docs/security/threat-model.md`和`docs/security/memory-safety.md`。 

本注释记录了 C 目标必须的用户可见的语言表面
 忠实地再现。 这是故意写的**从规范向下**
 并忽略现有的 Go 运行时、vm3 字节码和任何后端代码生成
 文件。 目标是一个转译器设计能够正确地反对
 *语言*，不反对当前的实施。 

表面分解为八个正交子语言： (1) 值
 核心，(2)函数和方法核心，(3)集合核心，(4)
 代数数据类型核心，(5) 查询 DSL，(6) 流/代理核心，
 (7) 逻辑编程核心，以及 (8) AI/FFI shell。 各部分
 下面列出了 Mochi 程序可以编写的每种形式，然后说明了 *lowering
 C 后端必须遵守的义务*。 

## 1.价值核心

 ### 1.1 绑定

 Mochi 正好有两种装订形式。 

-`let name = expr`，一成不变。 重新分配是一个**编译时**错误，
 不是运行时恐慌。 编译器必须将绑定作为`const`-ish
 C l 值： 任一`const T name = ...;`对于原始类型，或者一个标志
 禁止的符号表`=`第一个定义后降低。 
-`var name = expr`，可变的。 重新分配在期限内不受限制
 变量的词法范围。 

绑定可以携带显式类型：`let x: int = 0`。 当注释
 如果不存在，则类型是从初始值设定项推断出来的。 推论是
 单向（从左到右，表达式向下），所以`var xs: list<int> = []`是空可变列表的规范习惯用法。 （参见 VM 增强规范
 0951 §1 “函数体中的可变文字必须被克隆”规则；
 这是一个“语义”规则，而不是后端黑客，并且 C 降低必须
 尊重它。）

 Mochi 支持解构`let`:```mochi
let [a, b] = [1, 2]
let {"name": n, "age": age} = {"name": "Ana", "age": 22}
```列表模式是位置性的； 地图模式是按键驱动的。 两者都绑定
 新鲜的名字； 两者都是不可变的。 C 降低：发出源的温度
 表达式，然后将每个名称绑定到临时的字段/索引访问。 

作用域是词法的和基于块的。 内部块阴影外部绑定。 

### 1.2 原始类型

 由文档和备忘单浮现：

 | 麻糬| 宽度/语义| 降低C |
 |--------|------------------|------------|
 |`int`| 64 位有符号整数（从整数文字推断）|`int64_t`|
 |`float`| 64 位 IEEE 754 双 |`double`|
 |`bool`|`true`/`false`|`bool`（C23 关键字）|
 |`string`| UTF-8 文本，可索引为代码点，不可变 | 标记的`mochi_str`（参见运行时注释）|
 |`time`| 绝对时间戳（由流使用）|`mochi_time`（自 Unix 纪元，UTC 起的 i64 ns）|
 |`duration`| 时间间隔（`std/time`API）|`mochi_dur`（i64 纳秒）|
 |`image`（预览）| 二进制 blob (`load "cat.png"`) |`mochi_bytes`|

 **不允许**允许隐式数字转换（根据类型检查器
 MEP-4/5/6 所隐含的纪律（从威胁模型中引用）。 `int +
 浮动` is a type error; the program must `首先浮动（x）`。 这塑造了
 C 降低：不发出隐式 C 转换； C 输出密集
 类型检查器已经证明安全的显式强制转换助手。 

### 1.3 运算符

 算术`+ - * / %`; 比较`== != < <= > >=`; 布尔值`&& || !`;
 会员资格`in`; 字符串连接重载`+`。 降低：1对1至C
 运算符*用于整数类型*（在调试版本中具有溢出陷阱）；
 浮点数使用C语言`/`（IEEE 754）；`==`记录上是字段明智的
 结构性；`==`在集合上是逐元素的；`in`在地图上发送
 地图的哈希表；`in`字符串上是`strstr`- 样式子字符串。 

### 1.4 字符串作为只读字符序列```mochi
let text = "hello"
print(text[1])     // "e"
for ch in text { ... }
```索引生成一个 1 个字符的字符串（不是`char`）。 迭代产量
 1 个字符的字符串采用 **代码点** 顺序，而不是字节顺序。 这迫使
 运行时中的 UTF-8 游标（不是原始游标）`char *`）。 

### 1.5 文字

 整数文字； 浮动文字 (`3.14`）； 布尔值； C 风格的字符串
 逃脱； 三引号多行字符串 (`"""..."""`）； 列表`[...]`;
 地图`{key: val, ...}`; 放`{a, b, c}`; 记录构造函数`T { field: val }`。 

设定的字面量`{a, b, c}`与空/映射文字区分开来`{}`由于没有`:`在第一个元素之后。 语法必须保留
 这些明确； C 的降低会相应地选择正确的构造函数。 

## 2.函数和方法核心

 ### 2.1 顶层函数```mochi
fun add(a: int, b: int): int { return a + b }
```输入参数； 返回类型是必需的（甚至`void`是隐式的，当
 没有出现返回类型子句，如`fun describe() { print(...) }`从`examples/v0.3/method.mochi`）。 支持递归。 文档明确指出
 警告**没有隐式尾部调用优化**，因此 C 降低是
 可以自由（并且应该）发出普通 C 调用，而无需承担 TCO 义务。 
可选的选择加入方式`[[gnu::musttail]]`/`[[clang::musttail]]`是一个阶段
 2 增强。 

### 2.2 一等函数值```mochi
let square = fun(x: int): int => x * x
fun apply(f: fun(int): int, value: int): int { return f(value) }
```函数值是一流的。 它们有一个结构类型`fun(int): int`。 降低：闭包需要一个环境结构
 因为箭头形式可以捕获词汇变量
 （`make_adder`在`mcp/cheatsheet.mochi`结束`n`）。 自然的
 lowering 是一个 2 字胖指针`{ void (*code)(env*, args...); env* env; }`。 
有关替代单态化策略，请参阅代码生成注释。 

### 2.3 类型块上的方法```mochi
type Circle {
  radius: float
  fun area(): float { return 3.14 * radius * radius }
}
```方法接收一个隐式的`self`; 块内的字段名称是
 不合格（`radius`， 不是`self.radius`）。 降低：每种方法都变成
 一个 C 函数`Circle_area(struct Circle *self)`和现场访问脱糖`self->radius`。 

### 2.4 内置`print`可变参数，以默认格式打印并插入空格（备忘单：`print("name = ", name, ...)`）； 末尾换行。 没有格式字符串接口
 在源层。 

## 3.集合核心

 三个原始容器，全部具有结构类型：

 -`list<T>`，有序，可增长。 通过整数索引访问。 追加通过`xs.push(v)`或者`append(xs, v)`。 连接与`+`。 迭代与`for x in xs`。 
-`map<K, V>`, 键控查找`m[k]`。 对键进行迭代：`for k in
 m.keys()`. Membership: `k 单位为 m`。 
-`set<T>`，无序，唯一的成员。 会员资格：`x in s`。 通过设置操作
 查询层（`union`,`intersect`,`except`）。 
-`string`, 只读`list<char>`-ish（参见§1.4）。 

降低义务：

 -`list<T>`是主力。 运行时需要小缓冲区优化
 可增长向量：指针+len+cap，前~4-8个元素内联。 
-`map<K, V>`默认为哈希表`K: int | string`; 一个有序的
 为了保证查询稳定性，需要变体。 瑞士餐桌风格是现代风格
 默认； 请参阅运行时注释。 
-`set<T>`是一个`map<T, unit>`内部。 查询层（§5）需要
 *插入顺序*语义`union`/`except`具有确定性。 
- 所有集合都在语言级别**值语义复制**； 的
 VM 增强规范 0951 §1 明确了这一点（“每个函数调用必须
 分配任何列表/映射文字的新副本”）。 C 降低必须
 因此使用写时复制或每次调用分配； 持久数据
 结构（HAMT）是候选者。 

## 4. 代数数据类型核心

 两种类型声明形状：

 - **记录**（类似结构）：```mochi
  type Book { title: string, author: Person, pages: int }
  ```建造`Book { title: ..., author: ..., pages: ... }`。 领域
 访问`b.title`。 平等是结构性的。 
- **和类型**与有效负载携带变体：```mochi
  type Tree = Leaf | Node(left: Tree, value: int, right: Tree)
  ```降低：标记联合。 空变体如`Leaf`可以折叠
 进入标签词； 位置变体获得一个有效负载结构。 

模式匹配解构两者：```mochi
return match t {
  Leaf => 0
  Node(l, v, r) => sum(l) + v + sum(r)
}
```C 降低必须实现**详尽的**决策树编译
 （马兰吉特算法）并在编译时拒绝非详尽匹配；
 通配符`_`arm 使详尽性变得明确。 变量绑定
 在模式内（`Node(l, v, r)`）在手臂主体中是不可变的。 

类型声明可以在块内携带方法（第 2.3 节）。 方法有
 由主要类型索引，所以`Tree`不能携带依赖于的方法
 哪种变体`self`是; 需要通过内部调度的方法`match self`。 

## 5. 查询 DSL

 完整的语言 LINQ。 单个查询的语法为：```
query := 'from' x 'in' src
         ( 'from' y 'in' src2
         | 'join' alias 'in' src 'on' expr
         | 'left' 'join' alias 'in' src 'on' expr
         | 'right' 'join' alias 'in' src 'on' expr
         | 'outer' 'join' alias 'in' src 'on' expr
         )*
         ( 'where' expr )?
         ( 'group' 'by' expr 'into' g )?
         ( 'sort' 'by' expr (',' expr)* )?
         ( 'skip' expr )?
         ( 'take' expr )?
         'select' expr
```集合操作对整个查询进行操作：```mochi
(from x in a select x) union (from y in b select y)
(from x in a select x) union all ...
(from x in a select x) intersect ...
(from x in a select x) except ...
```排序方向由前导编码`-`:`sort by -p.age`。`group by`返回合成的`g`每组，有`.key`和聚合
 功能`count(g)`,`sum(g, e)`,`avg(g, e)`,`min(g, e)`,`max(g, e)`。 

外部源已加载`load PATH as T`（CSV / JSON / JSONL /
 YAML 由扩展自动检测，覆盖`with { format: "..." }`）。 
结果写成`save expr to PATH`。`extern type T { ... }`声明一个允许加载器填充的记录形状
 外部定义的模式（`load_with.mochi`例子）。 

降低：查询“不是”对库的函数调用； 这是一个
 **源代码级 DSL**，编译器将其转换为管道
 迭代器组合器。 天真的降低是一个嵌套循环； 现代的
 lowering 是一个融合流（Csharp LINQ-to-objects 风格），它尊重
 短路（`take`切断上游）。 C 目标必须支持
 两者：小查询内联为嵌套循环，大查询具体化为
 运行时的`mochi_dataset`类型。 

## 6. Stream/agent 核心

 ### 6.1 流

 一个`stream T { fields }`声明引入了全局事件通道
 由类型名称键入。 事件的发出方式为`emit T { ... }`和
 消耗于`on T as x { body }`处理程序块。 处理程序可以是
 顶层（备忘单示例）或嵌套在代理内（第 6.2 节）。 

路线图固定了调度合约：

 - 事件确定性地排队和重播。 
- 多种的`on`同一流的块全部被调用，**同时**
 根据文档（`docs/features/streams.md`）。 
- 选修的`timestamp: time`场地; 自动分配通过`now()`如果缺席。 
- 从处理程序内部发出的事件被排队（先进先出）并进行处理
 当前处理程序返回后。 

“同时”声明是真正的语义义务。 C降低
 需要一个带有每流 FIFO 和工作池的 M:N 调度程序。 测试
 运行要求调度程序*还*支持确定性单线程
 重播（备忘单的`test`块使用`emit`和`expect`并要求
 按时间戳排序）。 

### 6.2 代理

 安`agent T { ... }`块束状态、处理程序和公开的方法。 
状态是每个实例的（`var count: int = 0`）； 处理程序（`在传感器上作为 s
 { ... }`) react to streams; `Intent foo(): U { ... }` 方法是
 可外部调用。 施工是`let m = T {}`; 意图被调用为
 方法：`m.status()`。 

降低：代理是一个带有处理程序的记录。 C 输出是一个结构体
 状态字段加上一个固定大小的处理程序表，调度程序
 行走在事件交付上。 意图方法像普通方法一样编译
 （§2.3）。 代理结构体是堆分配的，并且存活时间为
 该计划（路线图：“每个代理定义单个实例”是 v0.5
 合同； 未来的版本可能允许很多）。 

## 7. 逻辑编程核心```mochi
fact parent("Alice", "Bob")
rule grandparent(x, z) :- parent(x, y), parent(y, z)
let gp = query grandparent(x, z)
```自下而上的数据记录。 事实存储在索引关系中。 规则是
 语法非递归，但引擎必须支持传递闭包
 （祖父母高于父母）。 查询返回一个`list<map<string, T>>`键控于
 头部的变量名，所以`gp[0].x`和`gp[0].z`是可以访问的。 

降低：现代的路径是发出一个半天真的评估器。 务实的
 转译器的路径是将每个规则翻译成一个嵌套循环和一个
 结果累加器，通过每个关系哈希集进行重复数据删除。 滑动式
 窗口：发出*两者*，在运行时对关系大小进行门控。 

## 8. AI 和 FFI shell

 ### 8.1 生成式人工智能`generate text { prompt: ..., temperature: ..., max_tokens: ..., stop: ..., model: ..., tools: [...] }`返回一个字符串；`generate embedding { text: ..., normalize: bool, model: ... }`回报`list<float>`;`generate T { prompt: ... }`（在哪里`T`是一条用户记录）返回一个`T`,
 模型被强制发出与记录模式匹配的 JSON（备忘单
 §6，`examples/v0.3/generate-struct.mochi`）。 

模型声明一次：```mochi
model quick { provider: "openai", name: "gpt-3.5-turbo", temperature: 0.7 }
```并按名称引用`generate`块。 工具很普通`fun`带有可选的参考文献`{ description: "..." }`元数据。 

降低：`generate`是一个**运行时调用**分派到`mochi_llm_*`C 运行时中的垫片。 shim 与提供者进行 HTTP (libcurl) 对话； 的
 记录返回表单使用与以下相同的 JSON 驱动加载器`load`。 模特现场
 在静态初始化时填充的全局符号表中。 

### 8.2 HTTP 获取`fetch "url" as T`和`with { method, headers, body }`长形式。 
错误作为异常传播；`try { ... } catch err { ... }`捕获。 
降低：libcurl + JSON 解析器。 这`try/catch`表格需要一个
 C 中类似异常的构造； setjmp/longjmp 是务实的选择（参见
 algebraic-effects-vs-setjmp 权衡的运行时注释）。 

### 8.3 外国金融机构```mochi
import go "math" as math
extern fun math.Sqrt(x: float): float
```明确命名了三种宿主语言：`go`,`python`,`typescript`。 
在 C 目标中，“import go”和“import typescript”不能表示链接
 直接针对 Go 或 Deno 对象； 唯一通用的互操作故事是
 **子进程 RPC**。 转译器必须生成存根来编组
 使用 JSON-over-pipe 协议调用每个主机的 sidecar 进程
 匹配现有的`runtime/ffi/*`形状（在文档中命名但没有
 阅读此处）。 

设计中隐含的第四个主机是“import c”，直接链接
 针对 C 库。 转译器应该明确添加这种情况：`import c "header.h" as foo`映射到 a 的声明`#include`加号
 直接调用生成，无需编组。 

## 9. 测试```mochi
test "name" { expect bool_expr ; ... }
```

`test`块是顶级的。 每个`expect`是一个布尔表达式。 开
 失败，报告的诊断携带线路和渲染
 表达式文本（因此编译器必须保留每个的源范围`expect`）。 测试参与构建通过`mochi test`。 

降低：每`test`变成 C 函数`mochi_test_<n>(test_ctx*)`;
 每一个`expect`成为记录通过/失败和源文本的宏
 扩张。 一个小驱动程序迭代测试表`main()`时间和
 以稳定的格式打印结果。 

## 10. 模块和包系统

 一个目录就是一个包。 文件共享一个命名空间。`package foo`在
 文件顶部设置包名称；`import "path"`（相对的`./...`）
 带来另一个包裹； 别名通过`as`。`export`产生一个名字
 可见； 未标记的名称是包私有的。 

降低：每个包变成一个C翻译单元（或者一个头文件+源代码）
 对）。 跨包引用通过别名作为 C 命名空间
 前缀：`import "mathutils" as mu; mu.add(...)`→`mathutils_add(...)`。 
转译器必须产生确定性的修改方案； 参见代码生成器
 注意规则。 

## 11. 错误模型

 两个不同的错误路径：

 - **编译时间**：类型错误、详尽性、重新分配`let`,
 模块周期，未声明`extern`，模式不匹配`load`等
 - **运行时**：`fetch`失败、解析失败、除以零、整数
 溢出（根据威胁模型“逻辑错误确定性陷阱”
 条款）。 

运行时错误可通过以下方式恢复`try { ... } catch err { ... }`。 的
 抓住了`err`是一个值至少`.message: string`。 没有
 文档中明确的错误类型层次结构； C 降低使用单个`mochi_error`具有字符串消息和可选值的判别值
 机器可读的代码，通过线程`try / catch`通过堆叠
 长跳转缓冲区。 

## 12.并发语义总结

 从 §6 中提取：

 - 流：每种流类型 M 个处理程序，每个事件都调用，
 根据文档同时进行，但在测试中*可确定性地重播*
 模式。 
- 代理：每个代理拥有自己的状态。 代理内部的处理程序是序列化的
 针对该代理的状态（每个代理单线程是最简单的
 阅读）； 代理间调度可以是并发的。 
- 威胁模型将“并发/多参与者 Mochi”排除在外
 vm3 内存安全声明，这意味着该语言*确实*承认
 并发，但安全故事是尽力而为。 

对于 C 目标，这解析为：每个代理邮箱，每个代理一根光纤，
 操作系统线程上的 M:N 调度程序、代理间事件的通道。 请参阅
 libdill / minicoro / boost.context 权衡的运行时注释。 

## 13.反思/内省

 语言表面上的任何内容都不需要运行时反射。`print(x)`需要一个每种类型的格式化程序，转译器可以通过以下方式静态发出
 在编译时遍历记录的字段列表（无运行时类型
 需要的描述符超出了`match`已经需要总和类型）。 
因此，降低 C 可以避免完整的 RTTI 系统，从而保持
 运行时间小。 

## 14. 降低义务总结

 MEP 机构用作事实来源的压缩清单
 代码生成设计：

 1. 保留let/var、结构记录、求和类型、方法、模式匹配。 
2. 保留 UTF-8 字符串语义以进行索引和迭代。 
3. 保留内部列表/映射/集合文字的分配时复制语义
 功能体（VM-enhance §1）。 
4. 保留 LINQ 查询语义，包括设置操作和分组依据。 
5. 保持确定性的并发多处理程序流调度
 测试重播。 
6. 保留代理封装和每个实例的状态。 
7. 保存`try/catch`与堆栈展开。 
8. 保存数据记录`fact`/`rule`/`query`通过重复数据删除进行评估。 
9. 保存`load`/`save`适用于 CSV/JSON/JSONL/YAML。 
10. 保存`fetch`具有 header/body/method 自定义和 JSON
 解码。 
11. 保存`generate text`/`generate T`/`generate embedding`与
 每个模型的默认值和工具回调。 
12. 保留测试的可发现性和漂亮的失败打印。 
13. 通过确定性修饰保留包私有符号范围。 
14. 保存`extern`与 Go / Python / TypeScript / C 互操作。 

每个义务映射到一个特定的 C 输出结构，记录在`05-codegen-design.md`。
