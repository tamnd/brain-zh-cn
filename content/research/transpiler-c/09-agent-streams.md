---
title: "流和代理"
description: "降低 Mochi `stream<T>`、流定义、`on` 处理程序、代理记录和 `intent` 方法，以及运行它们的 minicoro 光纤上的 M:N 工作窃取调度程序。"
tags: ["c-target", "research", "mep-45"]
weight: 9
date: 2026-05-22T18:00:00+07:00
---

# MEP-45 研究报告 09，流和代理

 作者：MEP-45 的研究通行证。 
日期：2026年5月22日（GMT+7）。 

麻糬有一流的`stream<T>`价值观，`stream`定义
 声明事件类型，`on`订阅事件的处理程序，以及`agent`记录与`intent`包装邮箱式 actor 的方法
 模型。 本说明涵盖了它们的降低。 

## 1. 表面回顾

 来自`examples/v0.4/stream.mochi`和`examples/v0.5/agent.mochi`和
 语言文档：```mochi
stream prices {
  symbol: string
  price: float
  at: time
}

on prices as p where p.symbol == "AAPL" {
  print("AAPL @ ", p.price)
}

agent trader {
  position: int = 0

  intent buy(symbol: string, qty: int) {
    position = position + qty
  }

  intent sell(symbol: string, qty: int) {
    position = position - qty
  }

  on prices as p {
    if p.price > 200 {
      sell(p.symbol, 1)
    }
  }
}

emit prices { symbol: "AAPL", price: 210.5, at: now() }
```## 2. 降流

 一个`stream<T>`是一个多制作者多消费者广播频道
 加上一个不可变的模式描述符。 C表示：```c
typedef struct mochi_stream__T {
    pthread_mutex_t       lock;        // or platform equivalent
    pthread_cond_t        not_empty;
    mochi_list__T         ring;        // bounded ring buffer
    size_t                head;
    size_t                cap;
    mochi_list__sub__T    subs;        // registered subscribers
    atomic_uint           flags;       // closed?
} mochi_stream__T;
```运营：```c
mochi_stream__T *mochi_stream__T_new(size_t cap);
void             mochi_stream__T_emit(mochi_stream__T *s, T v);
mochi_sub__T    *mochi_stream__T_subscribe(mochi_stream__T *s, void *env,
                                            void (*cb)(void *env, T v));
void             mochi_stream__T_unsubscribe(mochi_sub__T *sub);
void             mochi_stream__T_close(mochi_stream__T *s);
```

`emit`同步扇出到工作线程上的每个订阅者
 来自调度程序池（不是发射器的线程，因此发射是
 从调用者的角度来看是非阻塞的）。 背压：若环
 已满，emit 会阻塞调用者，直到有一个槽被释放。 

或者，可以配置流**有损**（`流价格@lossy
 {...}`); 在背压下，最旧的条目将被删除。 v1 中没有。 

## 3.`on`处理程序降低

 一个独立式`on STREAM as x where PRED { BODY }`降低至：```c
static void mochi_on__0(void *env, struct pkg_Price p) {
    if (!(/* PRED */)) return;
    /* BODY */
}

/* At module init: */
mochi_stream__Price_subscribe(prices, NULL, mochi_on__0);
```模块 init 由 codegen 生成：每个模块都会生成一个`pkg__init(void)`连接其的功能`on`处理程序、寄存器
 其代理商，并运行其顶级`let`绑定。 

顺序是：文字绑定 -> 代理注册 -> 上
 订阅。 原因：`on`处理人员可能会立即开火
 已订阅，因此它们接触的任何状态都必须首先初始化。 

## 4. 药剂降低

 安`agent`记录降低为记录类型加上每个代理邮箱：```c
struct pkg_trader {
    mochi_int position;
    mochi_mailbox *mbox;
};

/* Intents lower to typed messages: */
typedef enum {
    PKG_TRADER_MSG__buy,
    PKG_TRADER_MSG__sell,
} pkg_trader_msg_tag;

typedef struct {
    pkg_trader_msg_tag tag;
    union {
        struct { mochi_str symbol; mochi_int qty; } buy;
        struct { mochi_str symbol; mochi_int qty; } sell;
    } u;
} pkg_trader_msg;
```该代理的“运行循环”在来自
 调度程序：```c
static void pkg_trader__loop(struct pkg_trader *self) {
    for (;;) {
        pkg_trader_msg m;
        if (!mochi_mailbox_recv(self->mbox, &m, sizeof m)) break; // closed
        switch (m.tag) {
        case PKG_TRADER_MSG__buy:
            self->position = self->position + m.u.buy.qty;
            break;
        case PKG_TRADER_MSG__sell:
            self->position = self->position - m.u.sell.qty;
            break;
        }
    }
}
```调用`t.buy("AAPL", 10)`从任何线程转换为`send`在邮箱上； 代理按顺序处理它。 这匹配
 Erlang/Akka 演员模型。 意图调用立即返回（fire-
 然后忘记）； 一个`intent fn`返回值的变体是
 同步请求/回复，作为一次性回复通道实现。 

### 4.1 代理`on`处理程序

 当代理体包含`on STREAM as p { BODY }`, 的
 订阅的回调将合成消息排队到代理的
 邮箱； 代理线程处理它。 这意味着流回调
 不要与同一代理上的意图处理程序竞争。 代理循环
 是其状态的单一编写者。 

### 4.2 代理字段是私有的

 降低将代理字段视为只能从内部访问
 代理主体（意图方法和处理程序）。 代码生成器拒绝`t.position = 5`代理之外。 读`t.position`从外面
 通过生成的原子 getter 来快照下面的字段
 锁，因为代理循环可能随时写入。 

## 5. 调度程序

 架构：M:N 工作窃取调度程序。 

- M 个工作线程，M =`mochi_runtime_workers()`（默认值：数量
 硬件线程）。 
- 每个工作线程都有一个可运行纤程的本地 FIFO 双端队列。 
- 闲置工人从同事那里偷窃（Chase-Lev deque）。 
- 阻塞系统调用（文件 I/O、睡眠）在溢出池上执行
 按需创建线程，释放工作人员。 

光纤后端：minicoro（注释 04 §2.1）。 

参考：Go运行时调度器（Pike、Cox）； 东京工人池（Lerche）。 
我们在 v1 中没有实现 Go 的抢占（基于信号）； 紧环
 从来没有`await`或块可以垄断一个工人。 环境保护部机构应
 请注意此交易。 

### 5.1 纤维生命周期

 -`spawn`创建一个具有 32 KB 初始堆栈的新纤程（增长于
 页面错误（如果操作系统允许）； 否则固定为 1 MB）。 
- 纤维将其捕获的环境保存在堆上。 
- 退出时，纤程的堆栈和环境被释放到分配器。 

### 5.2 调度公平性

 我们使用每个工作线程运行队列并检查全局溢出队列
 每N步防止饥饿。 N 默认为 61（素数，
 打破周期性模式的共振）。 

## 6. 时间和刻度

 运行时间提前`mochi_time`来自操作系统单调时钟。 那里
 v1 中没有虚拟时间。 需要确定时间的测试可以
 注入一个`mochi_time_provider`通过`--test-clock=fixed:2026-05-22T00:00:00Z`。 

## 7. 发射和背压`emit stream { ... }`同步插入到流的环中。 如果
 环已满，呼叫者阻塞（这是 v1 默认值；它
 保留“无丢弃事件”属性）。 一个`@lossy`注释
 在流上将其更改为 drop-oldest。 

## 8. 来自查询的流`from p in prices ... select ...`反对一个流产生另一个流
 当结果类型为流时，而不是列表`stream<T>`。 的
 实施：```c
mochi_stream__Out *out = mochi_stream__Out_new(16);
mochi_stream__Price_subscribe(prices, out, fwd_cb);
```在哪里`fwd_cb`运行谓词和投影并发送到`out`。 这就是“撰写流”模式。`limit n`在流上完成 n 个项目后的结果流并且
 从源取消订阅。 

## 9. 频道

 语言文档通过间接表面渠道`stream`API。 运行时也公开通道：```c
mochi_chan__T *mochi_chan__T_new(size_t cap);
bool           mochi_chan__T_send(mochi_chan__T *c, T v);   // blocks if full
bool           mochi_chan__T_recv(mochi_chan__T *c, T *v);  // blocks if empty
void           mochi_chan__T_close(mochi_chan__T *c);
```与流的区别：通道是点对点的（一个消费者
 每条消息），而流向所有订阅者广播。 在内部，
 流是通道列表+扇出光纤。 

## 10. 关机

 开`main`的回报：

 1. 关闭所有流（`mochi_stream__T_close`）这样订阅者就可以看到
 流结束。 
2.加入所有代理纤维（`mochi_mailbox_close`然后等待）。 
3. 释放待处理的 I/O。 
4. 运行任意`defer`块以相反的顺序。 
5.释放GC根并退出。 

步骤顺序记录在 MEP 正文中，因此用户代码可以依赖
 它（特别是：`print`从代理关闭处理程序被刷新）。 

## 11. 开放式问题

 1. 是否`emit`与调用者同步或异步
 当环有空间时的透视。 （规范不明确；v1 将是
 同步。）
 2.是否可以从外部检查代理状态（原子快照）
 或者仅通过意图方法。 
3、是否`on STREAM`内部代理和模块顶层有
 相同的执行线程语义。 
4、流订阅是否弱（自动退订）
 订户 GC）或强（手动`unsubscribe`）。 
5. 调度程序是否应该抢占 CPU 绑定的纤程（Go 风格
 v1 中的信号抢占）。 目前的答案：不。
