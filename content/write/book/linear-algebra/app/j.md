---
title: "附录 J. 常用恒等式和公式"
---

# 附录 J. 常用恒等式和公式

 本附录收集了线性代数、矩阵代数、向量微积分和数值计算中常用的恒等式。 目的是参考而不是证明。 大多数公式已在本文前面证明。 

## J.1 代数恒等式

 ### 平方差$$
a^2-b^2=(a-b)(a+b).
$$### 二项式展开式$$
(x+y)^n =
\sum_{k=0}^n
\binom{n}{k}
x^{n-k}y^k.
$$### 几何系列

 对于\(x\neq 1\),$$
1+x+x^2+\cdots+x^n =
\frac{x^{n+1}-1}{x-1}.
$$如果$$
|x|<1,
$$那么无穷级数收敛：$$
\sum_{k=0}^{\infty}x^k =
\frac{1}{1-x}.
$$### 二次公式

 对于$$
ax^2+bx+c=0,
\qquad
a\neq 0,
$$解决方案是$$
x =
\frac{-b\pm\sqrt{b^2-4ac}}{2a}.
$$## J.2 复数恒等式

 对于$$
z=a+bi,
$$共轭是$$
\overline{z}=a-bi.
$$### 模数$$
|z| =
\sqrt{a^2+b^2}.
$$### 结合物产品$$
z\overline{z} =
|z|^2.
$$### 倒数

 如果\(z\neq 0\),$$
z^{-1} =
\frac{\overline{z}}{|z|^2}.
$$### 欧拉公式$$
e^{i\theta} =
\cos\theta+i\sin\theta.
$$### 极坐标乘法$$
(re^{i\theta})(se^{i\phi}) =
rs\,e^{i(\theta+\phi)}.
$$## J.3 向量恒等式

 ### 点积

 对于$$
x,y\in\mathbb{R}^n,
$$

$$
x\cdot y =
x^Ty =
\sum_{i=1}^n x_i y_i.
$$### 欧几里得范数$$
\|x\|_2 =
\sqrt{x^Tx}.
$$### 距离公式$$
d(x,y) =
\|x-y\|.
$$### 柯西-施瓦茨不等式$$
|\langle x,y\rangle|
\leq
\|x\|\,\|y\|.
$$### 三角形不等式$$
\|x+y\|
\leq
\|x\|+\|y\|.
$$### 平行四边形恒等式$$
\|x+y\|^2+\|x-y\|^2 =
2\|x\|^2+2\|y\|^2.
$$## J.4 矩阵加法和乘法

 ### 矩阵加法

 如果\(A,B\in F^{m\times n}\),$$
(A+B)_{ij} =
a_{ij}+b_{ij}.
$$### 矩阵乘法

 如果$$
A\in F^{m\times n},
\qquad
B\in F^{n\times p},
$$然后$$
(AB)_{ij} =
\sum_{k=1}^n a_{ik}b_{kj}.
$$### 关联性$$
A(BC)=(AB)C.
$$### 分布性$$
A(B+C)=AB+AC.
$$

$$
(A+B)C=AC+BC.
$$### 标量兼容性$$
(cA)B =
A(cB) =
c(AB).
$$### 非交换性

 一般来说，$$
AB\neq BA.
$$## J.5 转置恒等式

 ### 总和转置$$
(A+B)^T =
A^T+B^T.
$$### 产品转置$$
(AB)^T =
B^TA^T.
$$### 双转置$$
(A^T)^T=A.
$$### 转置的逆$$
(A^T)^{-1} =
(A^{-1})^T.
$$什么时候\(A\)是可逆的。 

## J.6 共轭转置恒等式

 ### 乘积的共轭转置$$
(AB)^* =
B^*A^*.
$$### 双共轭转置$$
(A^*)^*=A.
$$### 逆关系$$
(A^*)^{-1} =
(A^{-1})^*.
$$对于可逆的\(A\)。 

## J.7 行列式恒等式

 ### 产品的决定因素$$
\det(AB) =
\det(A)\det(B).
$$### 转置的行列式$$
\det(A^T)=\det(A).
$$### 倒数的行列式$$
\det(A^{-1}) =
\frac{1}{\det(A)}.
$$### 三角矩阵的行列式

 对于三角形\(A\),$$
\det(A) =
\prod_{i=1}^n a_{ii}.
$$### 可逆性准则$$
A \text{ invertible}
\iff
\det(A)\neq 0.
$$## J.8 跟踪身份

 ### 定义$$
\operatorname{tr}(A) =
\sum_{i=1}^n a_{ii}.
$$### 线性$$
\operatorname{tr}(A+B) =
\operatorname{tr}(A)
+
\operatorname{tr}(B).
$$### 标量乘法$$
\operatorname{tr}(cA) =
c\,\operatorname{tr}(A).
$$### 循环属性$$
\operatorname{tr}(AB) =
\operatorname{tr}(BA).
$$更一般地说，$$
\operatorname{tr}(ABC) =
\operatorname{tr}(BCA) =
\operatorname{tr}(CAB).
$$## J.9 逆恒等式

 ### 乘积的逆$$
(AB)^{-1} =
B^{-1}A^{-1}.
$$### 恒等逆$$
I^{-1}=I.
$$### 对角矩阵的逆

 如果$$
D=\operatorname{diag}(d_1,\ldots,d_n),
$$与所有\(d_i\neq 0\)， 然后$$
D^{-1} =
\operatorname{diag}
\left(
\frac{1}{d_1},
\ldots,
\frac{1}{d_n}
\right).
$$## J.10 等级身份

 ### 排名限制

 如果$$
A\in F^{m\times n},
$$然后$$
\operatorname{rank}(A)
\leq
\min(m,n).
$$### 秩无效定理

 对于线性映射$$
T:V\to W,
$$

$$
\dim(V) =
\operatorname{rank}(T)
+
\operatorname{nullity}(T).
$$### 产品排名$$
\operatorname{rank}(AB)
\leq
\min(
\operatorname{rank}(A),
\operatorname{rank}(B)
).
$$## J.11 正交恒等式

 ### 正交矩阵$$
Q^TQ=I.
$$### 酉矩阵$$
U^*U=I.
$$### 规范保存

 如果\(Q\)是正交的，$$
\|Qx\|_2 =
\|x\|_2.
$$### 正交投影

 如果\(P\)是正交投影，$$
P^2=P,
\qquad
P^T=P.
$$## J.12 特征值恒等式

 ### 特征值方程$$
Av=\lambda v.
$$### 特征多项式$$
p_A(\lambda) =
\det(\lambda I-A).
$$### 特征值之和

 特征值之和等于迹：$$
\sum_i \lambda_i =
\operatorname{tr}(A).
$$### 特征值的乘积

 特征值的乘积等于行列式：$$
\prod_i \lambda_i =
\det(A).
$$### 相似性不变性

 如果$$
B=P^{-1}AP,
$$然后\(A\)和\(B\)具有相同的特征值。 

## J.13 对角化恒等式

 如果$$
A=PDP^{-1},
$$然后$$
A^k =
PD^kP^{-1}.
$$如果$$
D=
\operatorname{diag}(\lambda_1,\ldots,\lambda_n),
$$然后$$
D^k =
\operatorname{diag}
(\lambda_1^k,\ldots,\lambda_n^k).
$$## J.14 奇异值分解

 如果$$
A=U\Sigma V^*,
$$那么：

 | 物业 | 公式|
 |---|---|
 |\(U\)统一|\(U^*U=I\)|
 |\(V\)统一|\(V^*V=I\)|
 | 奇异值 | 对角线条目\(\Sigma\)|
 | 特征值\(A^*A\)|\(\sigma_i^2\)|

 ### 奇异值的弗罗贝尼乌斯范数$$
\|A\|_F^2 =
\sum_i \sigma_i^2.
$$### 谱范数$$
\|A\|_2 =
\sigma_{\max}(A).
$$## J.15 最小二乘公式

 对于最小二乘问题$$
\min_x \|Ax-b\|_2^2,
$$正规方程是$$
A^TAx=A^Tb.
$$如果列\(A\)是线性无关的，那么$$
x =
(A^TA)^{-1}A^Tb.
$$### 投影矩阵

 到列空间的正交投影\(A\)是$$
P =
A(A^TA)^{-1}A^T.
$$## J.16 微积分恒等式

 ### 幂的导数$$
\frac{d}{dx}x^n =
nx^{n-1}.
$$### 产品规则$$
(fg)' =
f'g+fg'.
$$### 链式法则$$
(f\circ g)' =
(f'\circ g)g'.
$$### 二次形式的梯度

 如果$$
f(x)=x^TAx,
$$然后$$
\nabla f(x) =
(A+A^T)x.
$$如果\(A\)是对称的，$$
\nabla f(x)=2Ax.
$$### 二次形式的 Hessian 矩阵

 如果\(A\)是对称的，$$
\nabla^2(x^TAx)=2A.
$$## J.17 矩阵微积分恒等式

 ### 线性形式的导数$$
\nabla_x(c^Tx)=c.
$$### 范数平方的导数$$
\nabla_x \|x\|_2^2 =
2x.
$$### 最小二乘目标的导数

 如果$$
f(x)=\|Ax-b\|_2^2,
$$然后$$
\nabla f(x) =
2A^T(Ax-b).
$$## J.18 数值计算恒等式

 ### 剩余

 对于近似解\(\widehat{x}\),$$
r=b-A\widehat{x}.
$$### 相对误差$$
\frac{\|x-\widehat{x}\|}{\|x\|}.
$$### 条件号$$
\kappa(A) =
\|A\|\,\|A^{-1}\|.
$$### 浮点模型$$
\operatorname{fl}(a\circ b) =
(a\circ b)(1+\delta),
\qquad
|\delta|\leq u.
$$## J.19 概率与统计恒等式

 ### 意思是

 对于数据点\(x_1,\ldots,x_n\),$$
\mu =
\frac{1}{n}
\sum_{i=1}^n x_i.
$$### 方差$$
\operatorname{Var}(x) =
\frac{1}{n}
\sum_{i=1}^n (x_i-\mu)^2.
$$### 协方差矩阵

 对于居中向量\(x_i\),$$
C =
\frac{1}{n}
\sum_{i=1}^n x_ix_i^T.
$$协方差矩阵是对称且半正定的。 

## J.20 傅里叶和正交恒等式

 ### 傅里叶系数$$
c_k =
\langle f,\phi_k\rangle.
$$### 正交关系$$
\langle \phi_i,\phi_j\rangle =
0,
\qquad
i\neq j.
$$### 帕塞瓦尔身份$$
\|f\|^2 =
\sum_k |c_k|^2.
$$## J.21 公共矩阵分解

 | 因式分解| 表格 |
 |---|---|
 | LU 分解 |\(A=LU\)|
 | QR 分解 |\(A=QR\)|
 | Cholesky 分解 |\(A=LL^T\)|
 | 特征值分解|\(A=PDP^{-1}\)|
 | 奇异值分解|\(A=U\Sigma V^*\)|
 | 舒尔分解 |\(A=QTQ^*\)|

 ## J.22 总结

 本附录中的恒等式在线性代数、数值计算、优化、统计和应用数学中反复出现。 

几个主题反复出现：

 | 主题| 代表身份|
 |---|---|
 | 结构保存| \((AB)^T=B^TA^T\) |
 | 几何|\(\langle x,y\rangle=x^Ty\)|
 | 可逆性| \(\det(A)\neq 0\iff A^{-1}\text{ 存在}\) |
 | 正交性|\(Q^TQ=I\)|
 | 光谱结构|\(Av=\lambda v\)|
 | 优化|\(A^TAx=A^Tb\)|
 | 数值分析| \(\kappa(A)=\|A\|\|A^{-1}\|\) |

 这些公式形成了线性代数的计算和理论词汇。
