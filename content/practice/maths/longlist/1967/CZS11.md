---
title: "国际海事组织 1967 LL CZS11"
description: "令 n 为正整数。 找出最大的非数"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1967
type: "longlist"
origin: "CZS"
weight: 196700011
draft: false
---

# IMO 1967 LL CZS11

 **产地：** CZS

 ## 问题

 令 n 为正整数。 找出最大的非数
 边长为小于或等于的整数的全等三角形
 名词

 ## 解决方案

 我们必须找到正整数三元组 (a, b, c) 的数量 pn
 满足 a \leqb \leqc \leqn 和 a + b > c。 让我们用 pn(k) 表示
 c = k, k = 1, 2, ... 的此类三元组的数量。 。 ., n. 对于 k 偶数，
 pn(k) = k + (k −2) + (k −4) + \cdot \cdot \cdot + 2 = (k2 + 2k)/4，并且对于 k 奇数，
 pn(k) = (k2 + 2k + 1)/4。 因此
 pn = pn(1)+pn(2)+\cdot \cdot \cdot+pn(n) =
 n(n + 2)(2n + 5)/24,
 2 | 2 ,
 (n + 1)(n + 3)(2n + 1)/24,
 为 2 ∤n。
