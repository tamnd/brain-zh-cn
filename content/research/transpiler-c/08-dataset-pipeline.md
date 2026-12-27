---
title: "数据集管道降低"
description: "使用 arena 分配、运算符融合和加载/保存适配器将 Mochi 查询 DSL（LINQ 样式 from/where/select/join/group by/order/limit/union/intersect/ except）降低到 C。"
tags: ["c-target", "research", "mep-45"]
weight: 8
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 08，数据集管道降低

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

Mochi 的主要功能是集合上的查询 DSL。 一样的
 语法对列表、具有插入顺序迭代的映射进行操作，并且
 从 JSON、YAML、CSV、JSONL 或`load`适配器。 本说明涵盖了降低策略。 

## 1. 语言表面回顾

 从语言文档和`examples/load_with.mochi`:```mochi
let people = load "people.json"

let adults = from p in people
             where p.age >= 18
             select p

let by_city = from p in people
              group by p.city into g
              select { city: g.key, count: count(g) }

let joined = from a in users
             join b in orders on a.id == b.user_id
             where b.total > 100
             select { user: a.name, total: b.total }
```支持的表面子句（根据语言表面注释）：

 - `from x in coll [join y in coll2 on x.k == y.k] ... [其中 pred]
 [按键分组到 g] [order by ... asc|desc] [限制 n] [偏移 n]
 选择表达式` plus `联盟`, `相交`, `两个之间除了`
 查询。 

## 2. 管道红外

 我们将每个查询降低为运算符的有向无环图（MIR
 在类型检查和代码生成之间传递）：```
PipelineOp =
  | Source(coll)
  | Where(pred)
  | Select(expr)
  | Join(other_coll, lhs_key, rhs_key, kind)         // inner, left, full
  | GroupBy(key_expr)
  | Aggregate(name, fn)                              // count, sum, ...
  | Order(key_expr, direction)
  | Distinct
  | Union(other_pipeline)
  | Intersect(other_pipeline)
  | Except(other_pipeline)
  | Limit(n)
  | Offset(n)
  | Sink                                             // terminal
```每个操作记录：
 - 它的输入记录类型和输出记录类型（单态）。 
- 是否是*阻塞*（在生成之前必须完全读取其输入
 输出）或*流式传输*。 
- 是否保留源顺序。`Where`和`Select`正在流式传输。`Join`,`GroupBy`,`Order`,`Distinct`,`Union`,`Intersect`,`Except`正在阻塞。`Limit`是
 提前退出的流式传输。`Offset`正在使用跳过计数器进行流式传输。 

## 3.算子融合

 相邻的流操作融合到单个发出的循环体中：```mochi
from p in people
where p.age >= 18
where p.city == "Hanoi"
select { name: p.name, age: p.age }
```变成一个C循环：```c
mochi_list__People in_ = people;
mochi_list__Person2 out_ = mochi_list__Person2_new();
for (size_t i_ = 0; i_ < in_.len; ++i_) {
    struct pkg_People p = in_.data[i_];
    if (!(p.age >= 18)) continue;
    if (!(p.city.len == 5 && memcmp(p.city.bytes, "Hanoi", 5) == 0))
        continue;
    struct pkg_Person2 o;
    o.name = p.name;
    o.age = p.age;
    mochi_list__Person2_push(&out_, o);
}
```同一融合边界处的谓词和投影共享一个
 迭代变量。 

## 4. 加入

 ### 4.1 内部等连接

 默认。 降低：在较小的一侧建立哈希表，扫描
 较大的：```c
mochi_omap__i64_User idx = mochi_omap__i64_User_new();
for (size_t i = 0; i < users.len; ++i)
    mochi_omap__i64_User_set(&idx, users.data[i].id, users.data[i]);

mochi_list__Out out_ = mochi_list__Out_new();
for (size_t j = 0; j < orders.len; ++j) {
    struct pkg_Order ord = orders.data[j];
    struct pkg_User u;
    if (mochi_omap__i64_User_try_get(idx, ord.user_id, &u)) {
        if (!(ord.total > 100)) continue;
        struct pkg_Out o = { .user = u.name, .total = ord.total };
        mochi_list__Out_push(&out_, o);
    }
}
```查询规划器通过读取选择较小的一侧作为构建一侧
 尺寸注释，或者默认情况下，处理右侧`join`作为探头侧。 

### 4.2 左连接

 与内部形状相同，但如果未命中，我们会在右侧发出一行
 字段为空（记录得到`?T`对于每个右侧字段，或
 语言不允许在非可选字段上进行左连接）。 

### 4.3 交叉连接`from a in xs from b in ys`是显式叉积形式。 嵌套
 循环，没有跨越边界的融合。 

## 5. 分组依据

 Lowering 使用以组键为键的插入顺序映射：```c
mochi_omap__str_Group g_ = mochi_omap__str_Group_new();
for (size_t i = 0; i < in_.len; ++i) {
    struct pkg_P p = in_.data[i];
    mochi_str k = p.city;
    struct pkg_Group cur;
    if (!mochi_omap__str_Group_try_get(g_, k, &cur)) {
        cur = (struct pkg_Group){ .key = k, .items = mochi_list__P_new() };
    }
    mochi_list__P_push(&cur.items, p);
    mochi_omap__str_Group_set(&g_, k, cur);
}
```不需要实现完整组的聚合（`count`,`sum`,`min`,`max`,`avg`) 在映射值中获取*流聚合器*状态
 而不是完整的项目列表。 规划者选择流形式时
 select 子句仅使用与流兼容的聚合。 

## 6. 排序方式

 在新物化的基础上降低到堆排序或合并排序
 缓冲区：```c
mochi_list__T sorted_ = mochi_list__T_copy(in_);
mochi_sort__T_by(&sorted_, cmp_fn);
```比较器`cmp_fn`从订单键表达式生成。 对于
 多键订单 (`order by a, b desc`) 比较器是一个 lex 链。 

稳定排序是默认排序（语言文档暗示插入顺序
 保留对插入顺序映射的查询关系）。 

## 7. 不同、并集、相交、例外

 全部使用`mochi_set__T`在引擎盖下：

 -`distinct`：将每个项目插入到集合中，在第一次出现时发出。 
-`union`：向左然后向右走，跳过已经看到的项目。 
-`intersect`：从一侧构建一组，过滤另一侧。 
-`except`：从右边建立一个集合，过滤左边。 

对于两侧操作，我们应用较小的构建优化。 

## 8. 限制和偏移

 使用计数器进行流式传输：```c
size_t skipped_ = 0, taken_ = 0;
for (...) {
    if (skipped_ < offset_) { ++skipped_; continue; }
    if (taken_ >= limit_) break;
    /* fused body */
    ++taken_;
}
```## 9.竞技场分配

 每个顶级查询表达式都在一个`mochi_arena`。 全部
 中间列表、映射和集合从 arena 分配。 竞技场
 在查询边界处被释放。 结果列表（转义的那个）
 在 arena 掉落之前被复制到 GC 管理的列表中。```c
{
    mochi_arena a_;
    mochi_arena_init(&a_);
    /* ... pipeline with allocations through &a_ ... */
    mochi_list__Out out_ = mochi_list__Out_copy_to_gc(arena_out_);
    mochi_arena_destroy(&a_);
}
```这将 GC 流量保留在热查询循环之外。 查询规划器是
 v1 中竞技场的唯一消费者。 

## 10. 加载适配器

 该语言支持`load PATH`从扩展名推断出格式，
 或`load PATH format=JSON|YAML|CSV|JSONL`。 降低：```c
mochi_list__T xs;
mochi_error err = mochi_load__T(MOCHI_FMT_JSON, "people.json", &xs);
if (err.code) mochi_throw(err);
```

`mochi_load__T`is generated per record type and dispatches to the
appropriate parser (yyjson for JSON, libfyaml for YAML, home-grown CSV).
 Field name and type mapping is generated from the record's MIR type.

 为了`load PATH with { schema: T, ... }`块，选项结构是
 从选项键生成。`save xs to PATH [format=...]`是对偶的。 

## 11. 流源

 当源是`stream<T>`（注09），规划者不能使用
 阻塞运算符而不进行缓冲。 我们发出一个缓冲包装器：```c
mochi_list__T buf_ = mochi_stream__T_drain_into_list(stream);
/* ... blocking pipeline on buf_ ... */
```对于纯粹的流式管道（`from x in s where ... select ...`）
 降低直接使用流的拉取API。 

## 12.SIMD 和并行性

 Phase 2:

 - For pipelines over`list<int>`,`list<float>`,`list<bool>`与
 简单的谓词和投影，使用发出 SIMD 向量化主体`<stdint.h>`扩大负载，或者`<immintrin.h>`/`<arm_neon.h>`内在函数或编译器自动向量化提示。 
- For pipelines where the work per element exceeds a threshold and the
 collection size is large, emit a work-stealing parallel for using
 M:N 调度程序的工作池。 

两者都在 v1 中关闭。 

## 13. 常量折叠

 A query whose source is a compile-time-constant literal collection and
 whose predicates and projections are constant-foldable is fully
 在编译时评估并作为`static const`大批。 The
 codegen 将其作为 MIR 中的折叠管道注释进行跟踪。 

## 14. Spilling

 当阻塞操作员的工作集超过可配置的
 threshold (`MOCHI_QUERY_SPILL=64MiB`默认），运行时间回退
 到外部合并排序或外部哈希连接。 磁盘格式为
 相同的电线格式`save format=binary`所以溢出文件可以是
 已调试。 

这是第三阶段。 

## 15. 评估顺序合约

 语言文档是明确的：查询会被急切地评估，除非
 结果绑定到`stream<T>`。 我们不实施懒惰
 LINQ 风格的枚举器。 结果总是物化的
 收藏。 

select 子句中的副作用（例如调用`print`) 执行于
 管道上的源顺序。 这是codegen的规范规则
 必须尊重：没有平行评估可能会产生副作用
 订单。 

## 16. 开放式问题

 1. 是否`group by ... into g`暴露`g`作为一个完全物化的
 始终列出，或仅在 select 子句需要时列出。 
2. 两侧运算（并集/相交/例外）是否保留插入
 顺序（他们应该，但文档不明确）。 
3、是否`order by`默认为升序（根据常见 LINQ 是）。 
4、是否`limit -n`（负限制）是允许的（可能的错误）。 
5. 天气`from x in m`超过一个`map<K, V>`产量`{ key, value }`成对或仅值。 文档暗示成对。
