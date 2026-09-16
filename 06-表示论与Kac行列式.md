# 06 表示论：Verma 模、Kac 行列式与幺正性

> 本章回答核心问题：**哪些 (c, h) 给出合法的幺正 CFT？** 答案（Kac 行列式 + 幺正性分析）直接导向 c<1 的离散系列——即**相变普适类的分类表**。路线：Verma 模与奇异向量 → Kac 行列式 → 幺正性约束 → c<1 允许表。主要依据：Di Francesco 等 [1] Ch7、Ginsparg [2] §4、Cardy [3] §4.3、Gaberdiel [4] §4、Qualls [5] L4.4–4.5、Ribault [6] §2.1。

## 6.1 Verma 模

### 6.1.1 定义

【定义】给定中心荷 c 与最高权 h，Verma 模 $\mathcal V_{h,c}$ 是真空模的泛包络代数的"最高权表示"：由态 $|h\rangle$（$L_0|h\rangle = h|h\rangle$，$L_n|h\rangle = 0\ (n>0)$）生成，基 = 所有"降算符"乘积 [1, §7.1.1；5, (4.61)–(4.66)]

$$
L_{-k_1} L_{-k_2} \cdots L_{-k_N}|h\rangle , \qquad k_1 \geq k_2 \geq \cdots \geq k_N \geq 1 . \tag{6.1}
$$

级 (level) N 定义为 $\sum k_i = N$。第 N 级基的个数 = 分拆数 $p(N)$（生成函数 $\prod_{n\geq 1}(1-q^n)^{-1}$）[1, §7.1.1；3, §4.3]。

### 6.1.2 奇异向量（singular/null vector）

【定义】$|h\rangle$ 的 Verma 模中可能存在这样的向量 $|s\rangle$（在某个级 N）[1, §7.1.3；4, §3.5]：

$$
L_0|s\rangle = (h+N)|s\rangle , \qquad L_n|s\rangle = 0\quad(n>0) . \tag{6.2}
$$

即 $|s\rangle$ 本身是最高权向量——它是**奇异向量（null state）**。它的存在意味着 Verma 模可约：$\mathcal V \supset \mathcal V_{h+N}$（子模），物理上应商掉，得到不可约模 $\mathcal V / \mathcal V_{h+N}$ [1, §7.1.3]。

【例】(c, h) 满足 $h = h_{2,1}$ 或 $h_{1,2}$ 时，第 2 级有奇异向量 [1, §7.3.1 例；3, §4.3]：

$$
|s\rangle = \left(L_{-2} - \frac{3}{2(2h+1)} L_{-1}^2\right)|h\rangle . \tag{6.3}
$$

这是最小模型关联函数微分方程（第 8 章）的种子。

## 6.2 Kac 行列式

### 6.2.1 内积矩阵

Verma 模第 N 级上定义内积 $\langle h|L_k \cdots L_{-k'} \cdots |h\rangle$（用 $L_n^\dagger = L_{-n}$ 与 (4.7) 计算）。**Gram 矩阵** $M_N(h,c)$ 的行列式即 Kac 行列式 [1, (7.31)；2, §4.2；5, (4.77)]：

$$
\det M_N(h,c) = \alpha_N \prod_{r,s \geq 1,\ rs \leq N} \big(h - h_{r,s}(c)\big)^{p(N-rs)} , \tag{6.4}
$$

其中 $\alpha_N$ 为正常数，且 [1, (7.31)；5, (4.77)]

$$
h_{r,s}(c) = \frac{((m+1)r - ms)^2 - 1}{4m(m+1)} , \qquad c = 1 - \frac{6}{m(m+1)} , \quad m \text{ 可为任意复数} . \tag{6.5}
$$

（历史：Kac 行列式公式由 Kac [8] 提出（1978–1979），Feigin-Fuchs [7] 给出严密证明（1982–1984）；黄砖书 [1, Ch 8 末注] 明确作此归功。）

【解读】行列式为零处 ⟺ 该级出现奇异向量（可约）[2, §4.2]。$h_{r,s}$ 称为 **Kac 公式**——所有可能奇异向量的位置。若 $h = h_{r,s}$ 且 $rs = N$，第 N 级出现奇异向量（其子模继续嵌套）。

### 6.2.2 Kac 公式的物理用途

- 对给定 $(c, h)$，Kac 公式告诉我们模在哪些级"坏掉"（可约）[5, L4.5]。
- **幺正 CFT 必须没有负模态**：Gram 矩阵的所有主子式 ≥ 0。这正是 6.3 的判定工具 [2, §4]。

## 6.3 幺正性分析

### 6.3.1 基本约束复习

第 5 章 (5.11)(5.12)：幺正性 ⟹ $h \geq 0$，$c \geq 0$ [1, §7.2.1]。但这不是全部：还要 Gram 矩阵正定。

### 6.3.2 c ≥ 1 的幺正性

可以证明（Friedan-Qiu-Shenker 用 Kac 行列式）：**对 c ≥ 1，所有 $h \geq 0$ 的表示都可幺正化**（除非 c=0 特例）。结论：c ≥ 1 连续 [1, §7.2.2]。

### 6.3.3 c < 1 的离散系列（核心定理）

【定理】（Friedan–Qiu–Shenker 1984 [9]）[1, §7.2.3；2, §4.3–4.5]：

> c < 1 的幺正 CFT 必须取离散值

$$
c = 1 - \frac{6}{m(m+1)} , \qquad m = 3, 4, 5, \ldots \tag{6.6}
$$

允许的权重为 [1, §7.2.3；5, (4.80)–(4.81)]

$$
h_{r,s} = \frac{\big((m+1)r - ms\big)^2 - 1}{4m(m+1)} , \qquad 1 \leq r \leq m-1 ,\ 1 \leq s \leq m , \tag{6.7}
$$

且这些初级场个数有限：$\frac12 m(m-1)$ 个（(r,s) 与 (m-r, m+1-s) 等价）[1, §7.3.3–7.3.4]。

**证明思路**（非严格草图，详见 Ginsparg [2, §4.3]）：Kac 行列式 (6.4) 在 $h = h_{r,s}$ 处为零。幺正性要求 Gram 矩阵在各级正定；当 c 在 $[1 - 6/m(m+1), 1 - 6/(m+1)(m+2))$ 区间时，"最轻的奇异向量"恰好出现在允许的网格边界上——必须令 $h_{r,s} \geq 0$ 且奇异向量"恰好切掉"负模空间 [2, §4.3–4.4]。

## 6.4 (r,s) 网格与特征标

### 6.4.1 共形网格

把 (6.7) 的 (r,s) 画成"共形网格"（conformal grid）：$1 \leq r \leq m-1$、$1 \leq s \leq m$ 的矩形 [2, §4.5]。网格上的每个点 = 一个初级场 $[h_{r,s}]$。

【必背】权重表 m=3（Ising）、m=4（三临界 Ising）、m=5（三态 Potts）见第 7 章表 7.1。

### 6.4.2 特征标（character）

第 N 级态数 = $p(N)$；若第 N 级有奇异向量则减去其子模贡献，故（对最小模型）[1, §8.1.2；3, §5.2.1]

$$
\chi_{r,s}(q) = q^{h_{r,s} - c/24}\prod_{n=1}^\infty (1-q^n)^{-1}\big(1 - q^{rs} + \cdots\big) . \tag{6.8}
$$

更精确形式（含减去的子模链，即"交错求和"）[1, §8.1.2]：

$$
\chi_{r,s}(q) = \frac{q^{h_{r,s} - c/24}}{\prod_{n\geq 1}(1-q^n)} \sum_{k\in\mathbb Z} \left[q^{k(k m + m + 1 - 2 m r - 2 s)/2} - q^{(k m + 1)(k m + m + 1 + 2s - 2mr)/2}\right] . \tag{6.9}
$$

特征标是环面配分函数（第 10 章）的构件 [5, (4.84)–(4.88)]。

## 6.5 物理意义：幺正性 = 普适类的合法性

【结论】把"统计模型的临界普适类"与"幺正 CFT"对应起来：

1. **c < 1 离散系列 = 完整分类的普适类表**：m=3（Ising）、m=4（三临界 Ising）、m=5（三态 Potts）…… 每个 m 给出有限个初级场 ⟹ **RCFT（有理 CFT）** [1, §7.3；5, L4.5]。
2. c ≥ 1：连续谱系（如自由玻色子 c=1 的连续系列，Ginsparg [2, §8.7]）。
3. 非幺正模型（如 Yang-Lee 奇异 $c = -22/5$，对应 (p,q)=(5,2) 的推广 $c = 1 - 6(p-q)^2/pq$）也存在并有物理意义（虚耦合）[5, (4.82)–(4.83)]——但**凝聚态中真实临界点绝大多数对应幺正理论**，非幺正作为拓展（第 21 章 LCFT 将看到渗流如何破坏幺正性）。

## 6.6 小 结

1. Verma 模 = 最高权 + 全部后裔；奇异向量导致可约性 [1, §7.1]。
2. Kac 行列式 (6.4) + Kac 公式 (6.5)：奇异向量出现的精确位置 [1, §7.2]。
3. 幺正性（Gram 正定）⟹ c<1 只能取离散系列 (6.6)(6.7)——**相变普适类分类表的数学根源** [9]。
4. 特征标 (6.9) = 态计数生成函数，环面配分函数的构件 [1, §8.1]。

## 参考文献（第 6 章）

[1] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，Ch 7–8.1。
[2] P. Ginsparg, "Applied Conformal Field Theory", arXiv:hep-th/9108028 (1988)，§4。
[3] J. Cardy, "Conformal Field Theory and Statistical Mechanics", arXiv:0807.3472 (2008)，§4.3。
[4] M. R. Gaberdiel, "An introduction to conformal field theory", *Rep. Prog. Phys.* 63, 607 (2000)，§3.5、§4。
[5] J. D. Qualls, "Lectures on Conformal Field Theory", arXiv:1511.04074 (2015)，L4.4–4.6。
[6] S. Ribault, "Conformal field theory on the plane", arXiv:1406.4290 (2014)，§2.1。
[7] B. L. Feigin and D. B. Fuchs, "Verma modules over the Virasoro algebra", in *Topology (Leningrad 1982)*, Lecture Notes in Math. 1060 (Springer, 1984), p. 230。
[8] V. G. Kac, "Contravariant form for infinite-dimensional Lie algebras and superalgebras", in *Group Theoretical Methods in Physics* (Springer, 1979), p. 441。
[9] D. Friedan, Z. Qiu and S. Shenker, "Conformal invariance, unitarity, and critical exponents in two dimensions", *Phys. Rev. Lett.* **52**, 1575 (1984)；"Details of the non-unitarity proof for highest weight representations of the Virasoro algebra", *Commun. Math. Phys.* **107**, 535 (1986)。

## 练习与检验

6.1 验证 (6.3) 中 $|s\rangle$ 是奇异向量：计算 $L_1|s\rangle$、$L_2|s\rangle$ 并令其为零，解出 h 与 c 的关系 [1, §7.1.3；3, §4.3]。
6.2 对 m=3（c=1/2）用 (6.7) 列出全部 (r,s) 权重：验证 $h_{1,1}=0$、$h_{1,2}=1/16$、$h_{2,1}=1/2$（提示：注意 (r,s) 与 (m-r, m+1-s) 的等价，只有 3 个不同值）[5, L4.5]。
6.3 画出 m=4、m=5 的共形网格并填权重（对照 Di Francesco 等 [1, §7.4.3、§7.4.4] 的表）。
6.4 解释为什么 (6.4) 的指数是 $p(N-rs)$（奇异向量的子模在第 N 级后逐级"平移"出现）[1, §7.2]。
6.5 阅读 Ginsparg [2, §4.5]：用他的"共形网格 + 零后裔"语言重述 6.4.1；对比本节 (6.7) 与他文中的 (r,s) 约定。
6.6 阅读 Ribault [6, §2.1]：了解 $Q = b + 1/b$、$\Delta(P) = Q^2/4 - P^2$ 的记号（Liouville 背景），并验证它与 (6.5) 在 $b^2 = -m/(m+1)$ 时的联系。
6.7 思考题：为什么"c<1 且幺正"要求 m 为整数 ≥3？若 m 非整数会怎样（提示：$h_{r,s}$ 的对称性与网格闭合）[2, §4.3–4.4]。
