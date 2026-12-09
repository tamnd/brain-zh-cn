---
title: "IMO 1967 LL USS59"
description: "在以 O 为圆心、半径为 1 的圆上，点 A0 为"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1967
type: "longlist"
origin: "USS"
weight: 196700059
draft: false
---

# IMO 1967 LL USS59

 **产地：** USS

 ## 问题

 在以 O 为圆心、半径为 1 的圆上，点 A0 为
 固定，点 A1、A2、. 。 。 、A999、A1000是这样分布的
 \angleA0OAk = k（以弧度为单位）。 在点 A0、A1、. 处切割圆。 。 。 ，A1000。 
得到多少条不同长度的弧？ 

## 解决方案

 对于弧AB，我们总是指正弧AB。 我们表示为
 |AB| 弧AB的长度。 设一条基本弧为 n + 1 条弧之一
 该圆由点 A0、A1、... 划分。 。 。 , An, 其中 n \inN。 
假设ApA0和A0Aq是端点为A0的基本弧，
 xn、yn 分别是它们的长度。 我们通过归纳法表明
 n 对于每个n，基本弧的长度等于xn、yn 或xn + yn。 
对于 n = 1，该陈述是微不足道的。假设它对于 n 成立，并让
 AiAn+1、An+1Aj 为基本弧。 我们要证明这两条弧
 长度 xn、yn 或 xn+yn。 如果 i, j 都严格为正，则 |AiAn+1| =

 |Ai−1An| 和|An+1Aj| = |AnAj−1| 等于 xn、yn 或 xn +yn
 归纳假设。 
现在我们假设 i = 0，即 ApAn+1 和 An+1A0 是
 基本弧线。 然后 |ApAn+1| = |A0An+1−p| \geq|A0Aq| = yn 和 sim-
 伊拉利 |An+1Aq| \geqxn，但是 |ApAq| = xn + yn，由此得出
 那个 |ApAn+1| = |A0Aq| = yn ，因此 n + 1 = p + q。 另外，
 xn+1 = |An+1A0| = yn −xn 且 yn+1 = yn。 现在，所有基本弧都有
 长度 yn −xn、xn、yn、xn + yn。 存在基本弧长
 xn + yn 会破坏我们的归纳步骤。 然而，如果有任何基本弧 AkAl
 长度为 xn + yn，那么我们必须有 l −q = k −p 因为 2\pi 是 ir-
 有理数，因此弧 AkAl 包含点 Ak−p （如果
 k \geqp) 或点 Ak+q (如果 k < p)，这是不可能的； 因此，证明
 对于 i = 0 是完整的。j = 0 的证明是类似的。 这样就完成了
 感应。 
从上述考虑也可以看出，基本弧取
 只有两个不同的长度当且仅当 n = p + q −1。 如果我们用 nk 表示
 n 的序列，并且通过 pk、qk 的序列
 对应的p、q，我们有 p1 = q1 = 1 并且
 (pk+1, qk+1) =
 (pk + qk, qk)，如果 {pk/(2\pi)} + {qk/(2\pi)} > 1，
 (pk, pk + qk)，如果 {pk/(2\pi)} + {qk/(2\pi)} < 1。 
现在可以“轻松”计算出 p19 = p20 = 333, q19 = 377, q20 = 710,
 因此 n19 = 709 < 1000 < 1042 = n20。 由此可见，长度为
 n = 1000 的基本弧恰好采用三个不同的值。
