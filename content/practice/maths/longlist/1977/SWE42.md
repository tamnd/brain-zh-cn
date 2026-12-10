---
title: "国际海事组织 1977 LL SWE42"
description: "序列 an,k, k = 1, 2, 3,...。 。 ., 2n, n = 0, 1, 2, . 。 ., 定义为"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1977
type: "longlist"
origin: "SWE"
weight: 197700042
draft: false
---

# IMO 1977 LL SWE42

 **产地：** 瑞典

 ## 问题

 序列 an,k, k = 1, 2, 3,...。 。 ., 2n, n = 0, 1, 2, . 。 ., 定义为
 通过以下递推公式：
 a1 = 2,
 一个，k = 2a3
 n−1,k,
 an,k+2n−1 = 1
 2a3
 n−1,k
 对于 k = 1, 2, 3, . 。 ., 2n−1, n = 0, 1, 2, . 。 。 。 
证明数字an,k 都不同。 

## 解决方案

 通过对n的归纳可以证明
 {an,k | 1 \leqk \leq2n} = {2m | m = 3n+3n−1s1+\cdot \cdot \cdot+31sn−1+sn (si = \pm1)}。 
因此，结果是以下引理的直接结果。 
引理。 每个正整数 s 可以唯一地表示为以下形式
 s = 3n + 3n−1s1 + \cdot \cdot \cdot + 31sn−1 + sn，
 其中 si \in{−1, 0, 1}。 
(1)
 证明。 
存在性和唯一性都可以用简单的表示
 归纳 s. 对于 s = 1，该语句很简单，而对于 s > 1

 存在 q \inN, r \in{−1, 0, 1} 使得 s = 3q + r，并且 q 有
 形式 (1) 的独特表示。
