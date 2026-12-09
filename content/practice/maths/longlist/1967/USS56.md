---
title: "IMO 1967 LL USS56"
description: "在一组口译员中，每个人都会说一种或几种外语"
date: "2026-05-29T11:51:44+07:00"
tags: ["imo", "longlist", "mathematics", "olympiad"]
categories: ["mathematics"]
year: 1967
type: "longlist"
origin: "USS"
weight: 196700056
draft: false
---

# IMO 1967 LL USS56

 **产地：** USS

 ## 问题

 在一组口译员中，每个人都会说一种或几种外语
 语言； 其中 24 人讲日语，24 人讲马来语，24 人讲波斯语。 证明它
 可以选择一个由 12 名口译员发言的小组
 日本人，正好 12 人说马来语，正好 12 人说波斯语。 

## 解决方案

 我们将对n进行归纳证明以下陈述：如果在某个群中
 口译员总数为 n 人，n \geq2，会说三种语言中的每一种，
 那么就可以选择一个使用每种语言的子组
 恰好是两个人。 
问题的陈述很容易由此得出：选择
 六个这样的组。 

n = 2 的情况是微不足道的。 假设 n \geq2，并令 Nj, Nm, Nf, Njm,
 Njf, Nmf, Njmf 是只说日语的翻译人员的集合，
 只有马来语，只有波斯语，只有日语和马来语，只有日语和波斯语，
 只有马来语和波斯语，以及所有三种语言，分别是nj、nm、
 nf、njm、njf、nmf、njmf 分别是这些集合的基数。 由
 问题的条件， nj+njm+njf +njmf = nm+njm+nmf+njmf =
 nf + njf + nmf + njmf = 24，因此
 nj −nmf = nm −njf = nf −njm = c。 
现在，如果 c < 0，则 njm, njf, nmf > 0，并且选择一个 inter-就足够了
 从每个集合 Njm、Njf、Nmf 中解释。 如果 c > 0，则 nj, nm, nf > 0，
 从 Nj、Nm、Nf 集合中选择一个解释器就足够了
 然后使用归纳假设。 另外，如果 c = 0，则 w.l.o.g.
 nj = nmf > 0，并且从每个解释器中选择一个就足够了
 集合 Nj, Nmf，然后使用归纳假设。 这样就完成了
 感应。
