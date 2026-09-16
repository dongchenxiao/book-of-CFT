# 21 扩展对称性：W 代数与对数 CFT

> 本章介绍两类超越"纯 Virasoro"的现代理论：**W 代数**（扩展的手征代数，Zamolodchikov 1985 起）与**对数 CFT（LCFT）**（$L_0$ 不可对角化 ⟹ 关联函数含对数，临界渗流的标准描述）。主要依据：Bouwknegt-Schoutens 综述 [1]（Phys. Rept. 223, 183 (1993)）与 Creutzig-Ridout 综述 [2]（J. Phys. A 46, 494006 (2013)）。

## 21.1 W 代数 [1]

### 21.1.1 动机：超越 Virasoro 的扩展对称性 [1, §1.1]

- 共形不变是"最小"的动力学对称；许多临界模型有**附加对称性**（弦论中的非线性格、$Z_N$ 对称晶格模型 ⟹ $W_N$）[1, §1.1]。
- 三态 Potts（第 7 章 M₅，c=4/5）具有 $W_3$ 对称——**相变模型与扩展对称性的直接联系** [1, §4.2]。

### 21.1.2 W₃ 代数：定义与 OPE [1, §3.1]

【定义】（Zamolodchikov 1985 [3]）W₃ 代数由 Virasoro 生成元 $T$（权重 2）与自旋 3 场 $W$（权重 3）生成。$W\cdot W$ OPE [1, Eq. (3.5)]

$$
W(z)W(w) = \frac{c/3}{(z-w)^6} + \frac{2T(w)}{(z-w)^4} + \frac{\partial T(w)}{(z-w)^3} + \frac{1}{(z-w)^2}\left[2\beta\Lambda(w) + \frac{3}{10}\partial^2 T(w)\right] + \frac{1}{z-w}\left[\beta\partial\Lambda(w) + \frac{1}{15}\partial^3 T(w)\right] + \cdots , \tag{21.1}
$$

其中（$T$ 的二次正常序组合，Wick 序）[1, Eq. (3.6)]

$$
\Lambda = (TT) - \frac{3}{10}\partial^2 T , \qquad \beta = \frac{16}{22 + 5c} . \tag{21.2}
$$

【要点】① OPE 中出现 **$T$ 的二次型 $\Lambda$**——W 代数是非线性代数（自旋 3 的平方给出自旋 4 的组合）；② $\beta$ 是结构常数，由结合性唯一确定；③ **W·W OPE 正则项中出现自旋 6 的准初级场 $\Phi^{(6)}$**[1, §3.1]（当 c 取特值时变为零向量，见下）。

### 21.1.3 结合性与最小模型 [1, §4.2]

模代数 $[W_m, W_n]$ 的结合性（Jacobi 恒等式）强烈约束 c：[1, §3.1]

- c = 4/5、-2、-114/7、-23 时 $\Phi^{(6)}$ 为零 ⟹ **$W_3$ 最小模型存在**；
- **c = 4/5 = 三态 Potts**：$W_3$ 对称是其额外的"隐藏对称性" [1, Eq. (4.2)]：
$$
Z = |\chi_0 + \chi_3|^2 + |\chi_{2/5} + \chi_{7/5}|^2 + 2|\chi_{1/15}|^2 + 2|\chi_{2/3}|^2 \tag{21.3}
$$
（非对角模不变——只用 Virasoro 时看似"例外"，用 $W_3$ 时自然）。

### 21.1.4 构造方法 [1, §6–7]

- **Drinfeld-Sokolov 约化**：约束 WZW 模型 ⟹ W 代数（Miura 变换、screening charges）[1, §6.3]；W₃ 最小模型中心荷 $c(p,p') = 2\left(1 - \frac{12(p-p')^2}{pp'}\right)$ [1, Eq. (6.79)]；
- **Casimir 代数**：在 WZW 模型中取 Casimir 算符（自旋 = 指数+1）构造 [1, §3.2]；
- **Coset 构造**（GKO [4] 的推广）：$T^{\hat{\mathfrak g}/\hat{\mathfrak g}'} = T^{\hat{\mathfrak g}} - T^{\hat{\mathfrak g}'}$，$G\times G/G$ coset 给 $W_c$ 代数 [1, §7]；
- $w_\infty/\mathcal W_\infty$：所有自旋的普适代数 [1, §5.2.1]。

## 21.2 对数 CFT（LCFT）[2]

### 21.2.1 定义：$L_0$ 不可对角化 [2, §1]

【定义】若 $L_0$ 出现 **Jordan 块**（不可对角化），则态空间含非对角部分：$L_0|\theta\rangle = h|\theta\rangle$，$L_0|\xi\rangle = h|\xi\rangle + |\theta\rangle$。关联函数随之出现**对数奇异** [2, Eq. (1.10)]

$$
\langle\phi(z)\phi(w)\rangle = 0 , \quad \langle\phi(z)\Phi(w)\rangle = \frac{B}{(z-w)^{2h}} , \quad \langle\Phi(z)\Phi(w)\rangle = \frac{C - 2B\log(z-w)}{(z-w)^{2h}} . \tag{21.4}
$$

**对数耦合参数 B**（= 不可分解性参数 β 的变体）是 LCFT 的关键数据 [2, §6]。

### 21.2.2 临界渗流：为什么需要 LCFT [2, §2]

**临界渗流**（percolation）在 c=0 处，但：

- c=0 的**唯一幺正** CFT 是平凡理论 $\mathcal M(2,3)$——不可能描述渗流 [2, §2.2]；
- 渗流的 Cardy 穿越公式（Cardy 1992 [5]）（完整推导见第 16 章渗流小节）[2, Eq. (2.1)]

$$
Pr = \frac{\Gamma(2/3)}{\Gamma(1/3)\Gamma(4/3)}\,\eta^{1/3}{}_2F_1\!\left(\frac13,\frac23;\frac43;\eta\right) , \quad \eta = \frac{(z_1-z_2)(z_3-z_4)}{(z_1-z_3)(z_2-z_4)} , \tag{21.5}
$$

由 $\phi_{1,2}$ 的 BPZ 二阶微分方程（第 8 章）解出——但该解的推导**要求真空模不可分解** [2, §2.2；Eq. (2.3)–(2.4)]：

$$
0 \to \mathcal L_2 \to \Omega_{1,1} \to \mathcal L_0 \to 0 , \qquad 0 \to \mathcal L_1 \to \mathcal Q_{1,2} \to \mathcal L_0 \to 0 , \tag{21.6}
$$

即渗流 = **c=0 的对数 CFT**（不可分解真空模 + 对数算符）[2, §2.2–2.4]。

### 21.2.3 标准实现：辛费米子与 triplet 代数 [2, §3]

**c = -2 辛费米子**（symplectic fermions，Kausch [6]）：作用量 [2, §3.1]

$$
S \sim \int d^2z\ \theta\bar\partial\theta + \bar\theta\partial\bar\theta , \qquad J^+(z)J^-(w) \sim \frac{1}{(z-w)^2} , \tag{21.7}
$$

- $L_0^2|\phi\rangle = 0$（Jordan 块，秩 2）[2, Eq. (3.6)]；
- 真空模不可分解：$0 \to \mathbb V_0 \to \mathbb S_0 \to \mathbb V_0 \to 0$ [2, Eq. (3.7)]；
- 融合规则：$\mathbb L_{1/2} \times \mathbb L_{1/2} = \mathbb S_0$ [2, Eq. (3.8)]；
- **triplet 代数 $\mathcal W(1,2)$**：$\mathbb V_0$ 的 simple current 扩展给出 triplet 模型（c=-2），其体模不变配分函数 [2, Eq. (3.45)]

$$
Z_{diag}^{(2)} = |\chi_{\mathcal W_{-1/8}}|^2 + |\chi_{\mathcal W_{3/8}}|^2 + 2|\chi_{\mathcal W_0} + \chi_{\mathcal W_1}|^2 . \tag{21.8}
$$

### 21.2.4 对数耦合（anomaly numbers）[2, §6]

交错模（staggered module）的**对数耦合参数** [2, Eq. (6.13)–(6.15)]

$$
\beta = \langle\chi|\theta\rangle , \qquad \beta_{1,4} = -\frac12 ,\ \beta_{1,5} = -\frac{5}{18} ,\ \beta_{3,1} = \frac{10}{27} , \tag{21.9}
$$

其数值可通过渗流/哈密顿晶格模型的数值模拟与理论预言对比检验（[2, §2.5] 即对此类数值对比的综述）。

### 21.2.5 其他重要 LCFT [2, §4–5]

- **分数级 WZW $\widehat{sl(2)}_{-1/2}$**：βγ 鬼系统（c=-1）的 $\mathbb Z_2$ 轨道化 [2, §4]；负 Verlinde 多重性悖论及其解法（字符线性相关）[2, Eq. (4.25)–(4.33)]；
- **$\widehat{gl(1|1)}$ WZW**：超群模型，c=0 但有丰富结构 [2, §5]；
- **staggered modules**：一般理论（如 $\mathcal M(p,p')$ 的渗流行列）的模结构由正合序列刻画 [2, §6]。

## 21.3 对相变研究的意义

1. **$W_N$ 与 $Z_N$ 对称模型**：三态 Potts（$W_3$）、$Z_N$ parafermion 系列（Fateev-Zamolodchikov [7]）——扩展对称性 = 相变模型的"隐藏可解性" [1, §1.1、§4.2]。
2. **渗流 = LCFT**：临界渗流（以及稀释聚合物、abelian sandpile 等）不能用幺正最小模型描述，LCFT 是正确框架 [2, §2]；对数耦合 (21.9) 是可直接数值验证的预言。
3. **LCFT 与无序**：随机键 Ising 等强无序固定点亦与 LCFT/不可分解结构相关（文献线索见 Creutzig-Ridout [2, §1] 引言所综述的早期 LCFT 文献，如 Gurarie、Rozansky-Saleur 等）。

## 21.4 小 结

1. W₃ OPE (21.1)：非线性（$T$ 二次型 $\Lambda$ 出现）、结合性固定 c 与 β [1, §3.1]。
2. **三态 Potts 的 $W_3$ 对称**：(21.3) 的非对角模不变在 $W_3$ 下自然 [1, §4.2]。
3. 构造：DS 约化 / Casimir / coset / $w_\infty$ [1, §5–7]。
4. **渗流 = c=0 LCFT**：不可分解真空模 (21.6) 强制对数算符 (21.4) [2, §2]。
5. 辛费米子/triplet（c=-2）：LCFT 的标准实验室 [2, §3]；对数耦合 (21.9) 可数值测量 [2, §6]。

## 参考文献（第 21 章）

[1] P. Bouwknegt and K. Schoutens, "W-symmetry in conformal field theory", *Phys. Rept.* 223, 183 (1993)。
[2] T. Creutzig and D. Ridout, "Logarithmic conformal field theory: beyond an introduction", *J. Phys. A* 46, 494006 (2013)。
[3] A. B. Zamolodchikov, "Infinite additional symmetries in two-dimensional conformal quantum field theory", *Theor. Math. Phys.* 65, 1205 (1985)。
[4] P. Goddard, A. Kent and D. Olive, "Unitary representations of the Virasoro and super-Virasoro algebras", *Commun. Math. Phys.* 103, 105 (1986)。
[5] J. L. Cardy, "Critical percolation in finite geometries", *J. Phys. A* 25, L201 (1992)。
[6] H. G. Kausch, "Symplectic fermions", *Nucl. Phys.* B583, 513 (2000)。
[7] V. A. Fateev and A. B. Zamolodchikov, "Parafermionic currents in the two-dimensional conformal quantum field theory and self-dual critical points in Z_N-invariant statistical systems", *Sov. Phys. JETP* 62, 215 (1985)。

## 练习与检验

21.1 验证 W₃ OPE (21.1) 中的 $\beta = 16/(22+5c)$：用 $T\cdot T$ 与 $T\cdot W$ 的 OPE 结合性（Jacobi 恒等式）推导（对照 Bouwknegt-Schoutens [1, §3.1]）。
21.2 说明为什么 W 代数是"非线性"的：找出 (21.1) 中 $\Lambda$ 的来源（Wick 序 $(TT)$），并与 Virasoro 情形的线性性对照。
21.3 验证三态 Potts 的 $W_3$ 特征标组合 (21.3)：确认 c=4/5 时 $\Phi^{(6)}$ 消失，组合是模不变的（对照 [1, Eq. (4.2)]）。
21.4 阅读 Creutzig-Ridout [2, §2.2]：复述"为什么 c=0 的渗流必须不可分解"的论证（幺正 c=0 唯一理论是平凡 M(2,3)），并解释 Cardy 公式 (21.5) 的推导如何"需要"对数结构。
21.5 验证辛费米子的 $L_0^2 = 0$：从 (21.7) 的 OPE 计算 T 与模代数，确认 Jordan 块结构（对照 [2, §3.1]）。
21.6 思考：为什么"渗流"（凝聚态中经典的无序问题）会需要"对数"这种看似奇特的结构？把 (21.4) 的对数项与第 2 章"2D 传播子 ~ ln"的对数性对照。
