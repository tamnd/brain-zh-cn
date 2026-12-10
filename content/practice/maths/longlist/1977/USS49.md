---
title: "IMO 1977 LL USS49"
description: "找到所有整数对 (p, q)，其三元组的所有根"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "USS"
weight: 197700049
draft: false
---

# IMO 1977 LL USS49

 **产地：** USS

 ## 问题

 找到所有整数对 (p, q)，其三元组的所有根
 x2 + px + q 和 x2 + qx + p 是整数。 

## 解决方案

 如果 p、q 之一（例如 p）为零，则 -q 是完全平方数。 相反，
 (p, q) = (0, −t2) 和 (p, q) = (−t2, 0) 满足 t \inZ 的条件。 
我们现在假设 p、q 不为零。 如果三项式 x2 + px + q 有两个
 整数根x1、x2，然后|q| = |x1x2| \geq|x1| + |x2| −1 \geq|p| −1。 同样，
 如果 x2 + qx + p 有整数根，则 |p| \geq|q| −1 和 q2 −4p 是正方形。 
因此我们有两种情况需要调查：
 (一)|p| =|q|。 那么 p2 −4q = p2 \pm 4p 是一个正方形，所以 (p, q) = (4, 4)。 
(ii) |p| = |q|\pm1。 对于 t \inZ 和 (5, 6)，(p, q) 的解是 (t, −1−t)，
 (6, 5)。
