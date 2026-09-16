# 16 有限尺寸标度、边界 CFT 与 Kondo 效应

> 本章把 CFT 应用到**有边界的系统与有限尺寸系统**——这是凝聚态实验与数值计算最直接面对的情境（表面临界行为、条带几何、有限尺寸标度分析、量子杂质）。内容：圆柱与 Casimir 能 → 上半平面与共形边界条件 → annulus 与边界态分类（Cardy 条件）→ **Kondo 效应（Affleck 的边界 CFT 处理）** → 边界算符与 SLE。主要依据：Di Francesco 等 [1] Ch11、Cardy [2] §7、Tong [3] §4.7、Affleck [4]（Kondo）、Calabrese-Cardy [5] §3.2（边界纠缠熵）。

## 16.1 有限尺寸标度：CFT 的 Casimir 效应

### 16.1.1 条带与圆柱

把临界系统限制在宽度 L 的条带中（周期性边界条件 = 圆柱）。圆柱 ↔ 平面映射 $z = e^{-iw}$。**CFT 对有限尺寸修正给出精确预言** [1, §11.1]：

- 真空能量（Casimir 能，第 4.3.1 节）：$E_0(L) = fL - \frac{\pi c}{6L}$。
- 激发态（对应初级场 $\phi_i$，权重 $h_i$）：能量 [1, §11.1]

$$
E_i(L) = fL - \frac{\pi c}{6L} + \frac{2\pi}{L}\left(h_i + \bar h_i + n + \bar n\right) , \tag{16.1}
$$

其中 $n, \bar n$ 为后裔级别。**换句话说：圆柱能谱直接读出 c 与全部 h_i** —— 这是数值精确对角化验证 CFT 的核心工具 [8, §5.1；7, (6.4)]。原始文献：Blöte-Cardy-Nightingale [6]（中心荷测量）、Cardy 1986 [7]。

### 16.1.2 有限尺寸标度分析

临界点的热力学量（如比热）在有限 L 下呈现标度行为，CFT 给出其精确形式——这也是"用 CFT 拟合数值数据"的标准流程。

## 16.2 上半平面：边界 CFT 的基础

### 16.2.1 几何与边界条件

取上半平面 Im z ≥ 0（边界 = 实轴）。边界上必须指定**共形边界条件**——要求能量-动量张量的守恒与无迹性在边界自洽。边界条件由 [2, §7.1；3, §4.7]

$$
T_{zz} = T_{\bar z\bar z} \qquad (\text{Im}\,z = 0) , \tag{16.2}
$$

即**只有一套 Virasoro 代数**（"加倍技巧"：把 $T_{\bar z\bar z}$ 解析延拓到下半平面，得到单套 $T(z)$）[3, §4.7]。因此：

- 边界 CFT 的谱 = **边界算符谱**（权重 $h$ 一套，无 $\bar h$）；
- 态-算子对应：边界态 ↔ 边界算符（插在边界实轴上）。

### 16.2.2 边界条件与模不变

不同边界条件由"把环面沿一个周期切开"实现——**边界条件 ↔ 模不变性的对偶**（Cardy 条件）[2, §7.2]：

$$
Z_{\text{annulus}}(q) = \sum_i n_i\,\chi_i(q) , \qquad n_i = N_{ab}^{\ i} , \tag{16.3}
$$

即 annulus（环形带）配分函数展开为特征标，其系数 = 两个边界条件 a、b 的**融合系数** [4, §V (5.21)–(5.29)]。这是"边界条件分类"的核心定理：

【定理】（Cardy 边界态分类 [8]）对 RCFT，边界条件与初级场谱一一对应（对给定理论的对角模不变），annulus 配分函数的展开系数由融合规则给出 [2, §7.2]。

### 16.2.3 Ising 的边界条件（例子）

Ising 的边界条件：自由 (+)、固定 (+)、固定 (−)——分别对应"失序场 μ 边界态"、"自旋 + 边界态"等。annulus 配分函数可从融合规则 (8.8) 直接读出（练习 16.3）[2, §7.2.1]。

## 16.3 Kondo 效应：边界 CFT 的旗舰应用（Affleck [4]）

### 16.3.1 Kondo 问题与 CFT 重述

Kondo 哈密顿量 [4, (1.1)]

$$
H = \sum_{\vec k\alpha}\psi^{\dagger\alpha}_{\vec k}\psi_{\vec k\alpha}\epsilon(k) + \lambda\vec S\cdot\sum_{\vec k,\vec k'}\psi^\dagger_{\vec k}\frac{\vec\sigma}{2}\psi_{\vec k'} , \tag{16.4}
$$

电阻率 $\rho(T)\sim[\lambda+\nu\lambda^2\ln\frac{D}{T}+\cdots]^2$（Kondo 对数）[4, (1.2)]。s-波约化后问题变成**1+1D 无质量费米子 + 原点杂质**——恰好是边界 CFT [4, §I.C]。

关键重述 [4, §II]：自旋-电荷分离，$\widehat{su(2)}_1$ Kac-Moody 电流代数

$$
[J^a_n, J^b_m] = i\epsilon^{abc}J^c_{n+m} + \frac{n}{2}\delta^{ab}\delta_{n,-m} . \tag{16.5}
$$

有限尺寸谱（周期性边界，长度 l）[4, (2.14)]

$$
E = \frac{\pi v_F}{l}\left(\frac12 Q^2 + \sum_m n_m m\right) . \tag{16.6}
$$

### 16.3.2 配平方：强耦合不动点 = 弱耦合不动点

单通道 Kondo 的关键：在 $\lambda = 2/3$ 处，组合算符 $\vec{\mathcal T}_n = \vec J_n + \vec S$ 重新满足同一 KM 代数（"配平方"）[4, §III]：

$$
H = \frac{\pi v_F}{3l}\sum_n \left[(\vec J_{-n}+\vec S)\cdot(\vec J_n+\vec S) - \frac34\right] , \quad \lambda_c = \frac{2}{3} . \tag{16.7}
$$

**强耦合不动点与弱耦合不动点等价**——整塔表示与半整塔表示互换（fusion 视角）[4, (3.5)–(3.7)]。由此：

- 主导无关算符 $\vec{\mathcal T}(0)^2$ 给出低温修正；
- **Wilson 比 $R_W = 2$**（普适）[4, (3.19)]；
- $T>0$ 电阻率 $\rho(T) = \rho_u[1 - c(T/T_K)^2]$ [4, (3.26)]。

### 16.3.3 多通道 Kondo 与非费米液体

多通道（k 通道）β 函数 [4, (4.2)–(4.7)]

$$
\frac{d\lambda}{d\ln D} = -\nu\lambda^2 + \frac{k}{2}\nu^2\lambda^3 + \cdots , \quad \lambda_c \approx \frac{2}{k} , \quad \left.\frac{d\beta}{d\lambda}\right|_{\lambda_c} = -\frac{2}{k} , \tag{16.8}
$$

过屏蔽（$k > 2s$）时不动点处无关算符维数 $1 + 2/k$（大 k 极限；一般情形为 $1 + 2/(k+2)$，见 [4, (6.89)]）**非整数** ⟹ **非费米液体**（分数维度无关算符）[4, §IV.A、§VI.E]。

### 16.3.4 杂质熵与 g-因子

边界 CFT 的核心结果——**杂质熵（groundstate degeneracy）** [4, (6.30)；9]

$$
g(s,k) = \frac{\sin[\pi(2s+1)/(2+k)]}{\sin[\pi/(2+k)]} . \tag{16.9}
$$

- 恰屏蔽（k = 2s）：$g = 1$——费米液体（对比紫外零耦合值 $g_{\rm UV} = 2s+1$；大 $k$ 极限下红外值趋于它）；
- **过屏蔽（如 k=2, s=1/2）：$g = \sqrt2$（非整数！）**——与 Bethe ansatz（Tsvelick 1985）完全一致 [4, §VI.B]；
- **g-定理**：$\delta g/g = -\pi^2 y^3/3b^2 < 0$——边界自由度沿 RG 流单调减少（Affleck-Ludwig [9]；类比 Zamolodchikov c-定理 [10]）[4, (6.36)]。

### 16.3.5 边界关联函数与电阻率

单粒子散射元 [4, (6.61)]

$$
S^{(1)} = \frac{\cos[\pi(2s+1)/(2+k)]}{\cos[\pi/(2+k)]} , \tag{16.10}
$$

过屏蔽时 $|S^{(1)}| < 1$ ⟹ 非弹性散射 ⟹ 非费米液体；$T=0$ 电阻率 $\rho(0) = \frac{3n_i}{k\pi(e\nu v_F)^2}\frac{1-S^{(1)}}{2}$ [4, (6.62)]。

### 16.3.6 与非阿贝尔玻色化的衔接

传导电子的自旋自由度在低能下由 $\widehat{su}(2)_k$ WZW 模型描述（$k$ 为通道数），这正是第 12 章建立的电流代数框架：KM 代数 (12.5)、Sugawara 应力-能量张量 (12.10)、中心荷 $c = 3k/(k+2)$ (12.12)。Kondo 相互作用 $\lambda\,\vec S_{\text{imp}}\cdot\vec J(0)$ 在 WZW 语言中是边界上的流-自旋耦合 (12.28)；"配平方" (16.7) 等价于将杂质自旋吸收到 KM 生成元的重新定义 $\vec{\mathcal T}_n = \vec J_n + \vec S$ 中——边界条件的变化在仿射代数层次上表现为可积表示的融合（单通道：$j=0 \to j=1/2$，整塔 ↔ 半整塔互换）。

**双通道 Kondo 余熵 $\ln\sqrt{2}$ 与 $\widehat{su}(2)_2$ 的联系**：$k=2, s=1/2$ 时 $g = \sqrt{2}$（(16.9)），对应 $\widehat{su}(2)_2$ WZW 的量子维数 $d_{j=1/2} = S_{0,1/2}/S_{0,0} = \sqrt{2}$（第 13 章）。非整数基态简并度的代数根源在于 $\widehat{su}(2)_2$ 的融合范畴含 Fibonacci 型任意子结构——过屏蔽 Kondo 固定点的非费米液体行为由此获得拓扑诠释 [4, §VI；13]。

## 16.4 表面临界行为与边界纠缠熵

### 16.4.1 表面临界指数

在边界附近，局域算符 $\phi$ 的关联函数呈现**表面标度行为** [1, §11.2.1]：

$$
\langle \phi(x_\parallel, x_\perp) \rangle_{\text{bulk}} \sim x_\perp^{-h_\phi^{\text{bulk}}} , \qquad \langle \phi(x)\phi(y) \rangle_{\text{surface}} \sim |x-y|^{-2h_\phi^{\text{surf}}} . \tag{16.11}
$$

表面权重 $h^{\text{surf}}$ 由边界条件决定（**表面普适类**：ordinary、extraordinary、special 等）[1, §11.2]。

### 16.4.2 边界纠缠熵（半平面）

Calabrese-Cardy [5, §3.2]：区间从边界延伸到 $\ell$ 的纠缠熵 [5, (36)]

$$
S_A = \frac{c}{6}\log\frac{2\ell}{a} + \tilde c_1' , \tag{16.12}
$$

——系数减半（c/6 而非 c/3），且非普适常数满足 [5, (38)]

$$
\tilde c_1' - \frac{c_1'}{2} = \log g , \tag{16.13}
$$

**$g$ 正是 Affleck-Ludwig 的杂质熵**（第 16.3.4 节）——边界自由度在纠缠熵中的普适印记。

## 16.5 边界算符与 SLE（Cardy §7.3）

### 16.5.1 从边界 CFT 到 SLE

**SLE（Schramm-Loewner Evolution）**：用随机驱动函数 $dW_t$（Brownian motion）生成的曲线（如渗流、自回避链、Ising 界线的标度极限）。CFT 与 SLE 的桥：**边界初级场 $\phi_{2,1}$ 的关联函数满足与 SLE 相同的布朗运动方程**（Cardy 方程）[2, §7.3]。

关键事实（Cardy [2, §7.3]）：把 SLE 曲线当作边界条件演化，其生成元

$$
\frac{d}{dt} \sim -L_{-2} + \frac{\kappa}{4}L_{-1}^2 , \tag{16.14}
$$

作用在 $\phi_{2,1}$ 上为零（零态条件）——与 CFT 中 (8.2) 的奇异向量条件一致，从而 $\kappa = 6/(2h_{2,1}+1)$ 型关系把 SLE 参数 κ 与 CFT 权重对应 [2, §7.3]（锚点：渗流 $h_{1,2}=0$ 给 $\kappa=6$；Ising $h=1/2$ 给 $\kappa=3$；SAW $h=5/8$ 给 $\kappa=8/3$）。原始文献：Schramm 2000 [11]；Cardy 2005 综述 [12]。

### 16.5.2 物理意义

- SLE 给"临界格点模型的几何（曲线）普适类"以严格数学表述；
- 对凝聚态：**渗流（κ=6）、Ising 界线（κ=16/3）、自回避链（κ=8/3）**等几何普适类与 CFT 的边界结构直接对应 [2, §7.3]。

## 16.6 临界渗流与 Cardy 交连概率

### 16.6.1 渗流 = $Q\to 1$ Potts 极限

**临界渗流**（percolation）是统计物理中最基本的几何相变：在二维格点上以概率 $p$ 独立占据格点（或键），$p$ 超过临界值 $p_c$ 时出现跨越簇。Fortuin-Kasteleyn 表示将 $Q$-态 Potts 模型配分函数写为随机簇模型，$Q\to 1$ 极限即得渗流。在此极限下，CFT 数据为 [1, §11.4；13]：

$$
c = 0 , \qquad h_{1,2} = 0 \quad (\text{边界条件改变算符}\ \phi_{1,2}) . \tag{16.15}
$$

（$c=0$ 的幺正最小模型 $\mathcal M(2,3)$ 是平凡理论；渗流的正确框架是**对数 CFT**——第 21 章 (21.6)。）

### 16.6.2 边界算符识别与四点函数

考虑上半平面实轴四点 $x_1 < x_2 < x_3 < x_4$。在 $(x_1,x_2)$ 段施加边界条件 A，$(x_3,x_4)$ 段施加边界条件 B；边界条件改变处插入算符 $\phi_{1,2}$。**水平交连概率** $\pi_h$（$(x_1,x_2)$ 与 $(x_3,x_4)$ 由同一跨越簇连接的概率）正比于边界四点函数 [13]：

$$
\pi_h \propto \langle\phi_{1,2}(x_1)\phi_{1,2}(x_2)\phi_{1,2}(x_3)\phi_{1,2}(x_4)\rangle .
$$

严格地说，交连概率 $\pi_h$ 是**两种插入顺序的四点函数之差**（黄砖书 (11.73)–(11.75)：$\pi_h = (Z_{\alpha\alpha}-Z_{\alpha\beta})/Z_f$ 的标度极限）；正文"∝ 单个四点函数"的表述应由此理解。

### 16.6.3 BPZ 微分方程

$\phi_{1,2}$ 在级别 2 有零向量（第 8 章 (8.2)）：$(L_{-2} - \frac{3}{2(2h_{1,2}+1)}L_{-1}^2)|\phi_{1,2}\rangle = 0$。代入 $h_{1,2}=0$，将此条件作用于四点函数（Ward 恒等式，第 3 章），得到 **BPZ 二阶微分方程** [13]：

$$
\left[\frac{3}{2}\frac{\partial^2}{\partial x_1^2} + \sum_{i=2}^4 \frac{1}{x_1-x_i}\frac{\partial}{\partial x_i}\right]\langle\phi_{1,2}(x_1)\cdots\phi_{1,2}(x_4)\rangle = 0 . \tag{16.16}
$$

利用全局共形不变性固定 $x_2 = 0,\ x_3 = 1,\ x_4 \to \infty$，四点函数化为交叉比 $x = x_1$ 的函数 $F(x)$，(16.16) 约化为 [13]：

$$
x(1-x)F''(x) + \frac{2}{3}(1-2x)F'(x) = 0 . \tag{16.17}
$$

### 16.6.4 超几何函数解

【推导】令 $u = F'(x)$，(16.17) 为一阶可分离方程：

$$
\frac{u'}{u} = -\frac{2}{3}\left(\frac{1}{x} - \frac{1}{1-x}\right) \quad\Longrightarrow\quad u = C\,x^{-2/3}(1-x)^{-2/3} .
$$

积分并换元 $t = xv$：

$$
F(x) = C\int_0^x t^{-2/3}(1-t)^{-2/3}dt = C\,x^{1/3}\int_0^1 v^{-2/3}(1-xv)^{-2/3}dv .
$$

右端是 Euler 型超几何积分 $\int_0^1 v^{a-1}(1-v)^{b-1}(1-xv)^{-c}dv = \frac{\Gamma(a)\Gamma(b)}{\Gamma(a+b)}{}_2F_1(c,a;a+b;x)$，取 $a = 1/3,\ b = 1,\ c = 2/3$，并利用 $\Gamma(4/3) = \frac13\Gamma(1/3)$：

$$
F(x) = 3C\,x^{1/3}\,{}_2F_1\!\left(\frac13,\,\frac23;\,\frac43;\,x\right) + D .
$$

### 16.6.5 Cardy 交连概率公式

边界条件：$F(0) = 0$（矩形无限高，无跨越）；$F(1) = 1$（矩形无限宽，必然跨越）。由 $F(0) = 0 \implies D = 0$。利用 ${}_2F_1(a,b;c;1) = \Gamma(c)\Gamma(c-a-b)/[\Gamma(c-a)\Gamma(c-b)]$（$c > a+b$ 时收敛），代入 $c-a-b = 1/3$：

$$
{}_2F_1\!\left(\frac13,\frac23;\frac43;1\right) = \frac{\Gamma(4/3)\Gamma(1/3)}{\Gamma(1)\Gamma(2/3)} = \frac{\Gamma(1/3)^2}{3\,\Gamma(2/3)} .
$$

由 $F(1) = 1$ 定出 $C = \Gamma(2/3)/\Gamma(1/3)^2$，得 **Cardy 交连概率公式** [13]：

$$
\boxed{\pi_h(x) = \frac{3\,\Gamma(2/3)}{\Gamma(1/3)^2}\;x^{1/3}\;{}_2F_1\!\left(\frac13,\,\frac23;\,\frac43;\,x\right)} \tag{16.18}
$$

其中 $x$ 为四点的交叉比（映射到矩形时为纵横比的函数）。

【解读】① (16.18) 与第 21 章 (21.5) 完全等价（$\Gamma(4/3)=\frac13\Gamma(1/3)$）；② 推导仅依赖 $c=0$ 与 $\phi_{1,2}$ 零向量条件，但渗流 $c=0$ 理论**必须**为对数 CFT（第 21 章），否则 $h=0$ 零向量结构与幺正性矛盾；③ 公式被 Monte Carlo 模拟精确验证（R. Langlands, E. Pichet, Y. Pouliot, Y. Saint-Aubin, "Conformal invariance on the plane or percolation revisited," *J. Stat. Phys.* **67**, 553 (1992)，精确至 $10^{-4}$ 量级），是 CFT 对几何概率的最早精确预言之一。

## 16.7 小 结

1. 圆柱能谱 (16.1) 直接读出 c 与 h 谱 —— 有限尺寸标度 = 数值验证 CFT 的工具 [6]。
2. 边界条件 ⟹ 单套 Virasoro；边界态 ↔ 边界算符 [3, §4.7]。
3. **Cardy 条件 (16.3)**：边界条件分类 ↔ 融合规则（模不变性对偶）[8]。
4. **Kondo 效应 = 边界 CFT 的旗舰应用**：配平方 (16.7)、杂质熵 (16.9)、g-定理 [4, 9]。
5. 边界纠缠熵 (16.12)：系数 c/6 与 log g 修正 [5, §3.2]。
6. SLE ↔ 边界 $\phi_{2,1}$ 零态：几何普适类与 CFT 汇合 [11, 12]。
7. **临界渗流 (16.18)**：$Q\to 1$ Potts 极限 + $\phi_{1,2}$ BPZ 方程 → Cardy 交连概率公式 [13]。
8. **非阿贝尔玻色化 ↔ Kondo**：$\widehat{su}(2)_k$ WZW 描述自旋自由度（第 12 章）；$g=\sqrt{2}$ ↔ $\widehat{su}(2)_2$ 量子维数 [4, 13]。

## 参考文献（第 16 章）

[1] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，Ch 11。
[2] J. Cardy, "Conformal Field Theory and Statistical Mechanics", arXiv:0807.3472 (2008)，§7。
[3] D. Tong, "Lectures on String Theory" (2009)，§4.7。
[4] I. Affleck, "Conformal field theory approach to the Kondo effect", *Acta Phys. Polon.* B26, 1869 (1995)。
[5] P. Calabrese and J. Cardy, "Entanglement entropy and conformal field theory", *J. Phys. A* 42, 504005 (2009)，§3.2。
[6] H. W. J. Blöte, J. L. Cardy and M. P. Nightingale, "Conformal invariance, the central charge, and universal finite-size amplitudes at criticality", *Phys. Rev. Lett.* 56, 742 (1986)。
[7] J. L. Cardy, "Operator content of two-dimensional conformally invariant theories", *Nucl. Phys.* B270, 186 (1986)。
[8] J. L. Cardy, "Boundary conditions, fusion rules and the Verlinde formula", *Nucl. Phys.* **B324**, 581 (1989)。
[9] I. Affleck and A. W. W. Ludwig, "Universal non-integer ground-state degeneracy in critical quantum systems", *Phys. Rev. Lett.* 67, 161 (1991)。
[10] A. B. Zamolodchikov, "Irreversibility of the flux of the renormalization group in a 2D field theory", *JETP Lett.* 43, 730 (1986)。
[11] O. Schramm, "Scaling limits of loop-erased random walks and uniform spanning trees", *Isr. J. Math.* 118, 221 (2000)。
[12] J. Cardy, "SLE for theoretical physicists", *Ann. Phys.* 318, 81 (2005)。
[13] J. L. Cardy, "Critical percolation in finite geometries", *J. Phys. A* **25**, L201 (1992)。

## 练习与检验

16.1 推导圆柱能量公式 (16.1)：从 $z = e^{-iw}$ 的 Schwarzian 开始，给出真空能（$h=0$）与初级场态（$h_i$）的能量偏移（对照 Di Francesco [1, §11.1] 与第 4.3.1 节）。
16.2 写出"加倍技巧"的严格表述：$T_{\bar z\bar z}(\bar z)$ 在 Im z < 0 的延拓，验证 (16.2) ⟹ 单套 Virasoro 代数 [3, §4.7]。
16.3 用融合规则 (8.8) 写出 Ising annulus 配分函数（两边界均为"自由"、均为"固定"、混合情形），对照 Cardy [2, §7.2.1] 的例。
16.4 **（Kondo 核心练习）**复述 Affleck [4, §III] 的配平方论证：验证 $\vec{\mathcal T}_n = \vec J_n + \vec S$ 满足同一 KM 代数（(16.5)），并解释"整塔↔半整塔互换"如何对应 Kondo 强耦合不动点。
16.5 用 (16.9) 计算 k=2, s=1/2（过屏蔽）与 k=1, s=1/2（恰屏蔽）的杂质熵；说明 g 的非整数值如何标志非费米液体 [4, §VI.B]。
16.6 阅读 Calabrese-Cardy [5, §3.2]：重现边界纠缠熵 (16.12) 的推导（半平面均匀化映射），并理解 (16.13) 的 log g 修正。
16.7 阅读 Cardy [2, §7.3]，重现 (16.14) 的推导主线：SLE 生成元 = L_{−2} − (κ/4)L_{−1}²，与 $\phi_{2,1}$ 零态条件等价；给出 κ 与 h_{2,1} 的关系。
16.8 **（渗流核心练习）**重现 Cardy 公式 (16.18) 的推导主线：从 $\phi_{1,2}$ 的级别 2 零向量条件出发，导出 (16.17) 的 ODE，求解超几何函数，用边界条件 $F(0)=0, F(1)=1$ 固定常数（对照 Cardy [13] 与 Di Francesco [1, §11.4]）。
16.9 验证 (16.18) 的边界行为：$x\to 0$ 时 $\pi_h \sim x^{1/3}$，$x\to 1$ 时 $\pi_h \to 1$；说明 $x^{1/3}$ 指数如何与 $h_{1,2} = 0$（或 Kac 表中更一般的 $h_{1,2}$ 值）一致。
16.10 复述 16.3.6 节的论证：说明双通道 Kondo 余熵 $\ln\sqrt{2}$ 如何从 $\widehat{su}(2)_2$ 的融合规则与量子维数 $d_{1/2}=\sqrt{2}$ 导出（对照 Affleck [4, §VI]）。
