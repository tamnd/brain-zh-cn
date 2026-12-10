---
title: "IMO 1977 LL FIN46"
description: "设 f 是在实数集合上定义的严格递增函数"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "FIN"
weight: 197700046
draft: false
---

# IMO 1977 LL FIN46

 **产地：** FIN

 ## 问题

 设 f 是在实数集合上定义的严格递增函数
 数字。 对于 x 实数和 t 正数，设置
 g(x, t) = f(x + t) −f(x)
 f(x)−f(x−t)。 
假设不等式
 2−1 < g(x, t) < 2
 如果 x = 0，则对于所有正 t 成立，并且对于所有 t \leq|x| 成立 否则。 
表明
 14−1 < g(x, t) < 14
 对于所有实数 x 和正 t。 

## 解决方案

 我们只需要考虑 t > |x| 的情况。 不失一般性
 假设 x > 0。 
要从下面获得估计值，请设置
 a1=f
 
 −x + t
 
 −f(−(x + t)),
 a2 = f(0) -f
 
 −x + t
 
 ,
 a3=f
 x + t
 
 -f(0),
 a4 = f(x + t) -f
 x + t
 
 。 
由于 −(x + t) < x −t 且 x < (x + t)/2，我们有 f(x) −f(x −t) \leq
 a1 + a2 + a3。 由于 2−1 < aj+1/aj < 2，因此
 g(x, t) >
 a4
 a1 + a2 + a3
 >
 a3/2
 4a3 + 2a3 + a3
 = 14−1。 
要从上面获得估计，请设置

 b1 = f(0) -f
 
 −x + t
 
 ,
 b2 = f
 x + t
 
 -f(0),
 b3=f
 2(x+t)
 
 -f
 x + t
 
 ,
 b4 = f(x + t) -f
 2(x+t)
 
 。 
如果 t < 2x，则 x −t < −(x + t)/3，因此 f(x) −f(x −t) \geqb1。 
如果 t \geq2x，则 (x + t)/3 \leqx，因此 f(x) −f(x −t) \geqb2。 自从
 2−1 < bj+1/bj < 2，我们得到
 g(x, t) < b2 + b3 + b4
 最小值{b1, b2} < b2 + 2b2 + 4b2
 b2/2
 = 14。
