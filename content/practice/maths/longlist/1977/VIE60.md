---
title: "国际海事组织 1977 LL VIE60"
description: "假设 x0, x1, . 。 。 , xn 是整数，并且 x0 > x1 > \cdot \cdot \cdot > xn。"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "VIE"
weight: 197700060
draft: false
---

# IMO 1977 LL VIE60

 **产地：** VIE

 ## 问题

 假设 x0, x1, . 。 。 , xn 是整数，并且 x0 > x1 > \cdot \cdot \cdot > xn。 
证明至少有一个数 |F(x0)|, |F(x1)|, |F(x2)|, 。 。 。 ,
 |F(xn)|，其中
 F(x) = xn + a1xn−1 + \cdot \cdot \cdot + an，
 ai \inR, i = 1, . 。 。 , n,
 大于n！ 
2n.

 ## 解决方案

 根据拉格朗日插值公式我们有
 F(x) =
 n
 
 j=0
 F(xj)
 $
 i̸=j(x−xj)
 $
 i̸=j(xi −xj)。 
由于 F(x) 的主导系数为 1，因此可以得出：
 1 =
 n
 
 j=0
 F(xj)
 $
 i̸=j(xi −xj) 。 
自从

 -
 i̸=j
 (xi-xj)

 =
 j−1
 -
 我=0
 |xi −xj|
 n
 -
 我=j+1
 |xi −xj| \geqj!(n −j)!,

 我们有
 1 \leq
 n
 
 j=0
 |F(xj)|
 $
 i̸=j(xi −xj)

 \leq1
 嗯！ 
n
 
 j=0
 n
 j
 
 |F(xj)| \leq2n
 嗯！ 最大|F(xj)|。 
现在，所需的不平等立即随之而来。
