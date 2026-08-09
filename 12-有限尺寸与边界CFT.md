# 12 有限尺寸标度、边界 CFT 与 Kondo 效应

> 本章把 CFT 应用到**有边界的系统与有限尺寸系统**——这是凝聚态实验与数值计算最直接面对的情境（表面临界行为、条带几何、有限尺寸标度分析、量子杂质）。内容：圆柱与 Casimir 能 → 上半平面与共形边界条件 → annulus 与边界态分类（Cardy 条件）→ **Kondo 效应（Affleck 的边界 CFT 处理）** → 边界算符与 SLE。主要依据：Di Francesco 等 [1] Ch11、Cardy [2] §7、Tong [3] §4.7、Affleck [4]（Kondo）、Calabrese-Cardy [5] §3.2（边界纠缠熵）。

## 12.1 有限尺寸标度：CFT 的 Casimir 效应

### 12.1.1 条带与圆柱

把临界系统限制在宽度 L 的条带中（周期性边界条件 = 圆柱）。圆柱 ↔ 平面映射 $z = e^{-iw}$。**CFT 对有限尺寸修正给出精确预言** [1, §11.1]：

- 真空能量（Casimir 能，第 4.3.1 节）：$E_0(L) = fL - \frac{\pi c}{6L}$。
- 激发态（对应初级场 $\phi_i$，权重 $h_i$）：能量 [1, §11.1]

$$E_i(L) = fL - \frac{\pi}{6L}\left(c - 24 h_i\right) + \frac{2\pi}{L}\left(h_i^{\text{左}} + \bar h_i^{\text{右}} + n + \bar n\right) , \tag{12.1}$$

其中 $n, \bar n$ 为后裔级别。**换句话说：圆柱能谱直接读出 c 与全部 h_i** —— 这是数值精确对角化验证 CFT 的核心工具 [8, §5.1；7, (6.4)]。原始文献：Blöte-Cardy-Nightingale [6]（中心荷测量）、Cardy 1986 [7]。

### 12.1.2 有限尺寸标度分析

临界点的热力学量（如比热）在有限 L 下呈现标度行为，CFT 给出其精确形式——这也是"用 CFT 拟合数值数据"的标准流程。

## 12.2 上半平面：边界 CFT 的基础

### 12.2.1 几何与边界条件

取上半平面 Im z ≥ 0（边界 = 实轴）。边界上必须指定**共形边界条件**——要求能量-动量张量的守恒与无迹性在边界自洽。边界条件由 [2, §7.1；3, §4.7]

$$T_{zz} = T_{\bar z\bar z} \qquad (\text{Im}\,z = 0) , \tag{12.2}$$

即**只有一套 Virasoro 代数**（"加倍技巧"：把 $T_{\bar z\bar z}$ 解析延拓到下半平面，得到单套 $T(z)$）[3, §4.7]。因此：

- 边界 CFT 的谱 = **边界算符谱**（权重 $h$ 一套，无 $\bar h$）；
- 态-算子对应：边界态 ↔ 边界算符（插在边界实轴上）。

### 12.2.2 边界条件与模不变

不同边界条件由"把环面沿一个周期切开"实现——**边界条件 ↔ 模不变性的对偶**（Cardy 条件）[2, §7.2]：

$$Z_{\text{annulus}}(q) = \sum_i n_i\,\chi_i(q) , \qquad n_i = N_{ab}^{\ i} , \tag{12.3}$$

即 annulus（环形带）配分函数展开为特征标，其系数 = 两个边界条件 a、b 的**融合系数** [4, §V (5.21)–(5.29)]。这是"边界条件分类"的核心定理：

【定理】（Cardy 边界态分类 [8]）对 RCFT，边界条件与初级场谱一一对应（对给定理论的对角模不变），annulus 配分函数的展开系数由融合规则给出 [2, §7.2]。

### 12.2.3 Ising 的边界条件（例子）

Ising 的边界条件：自由 (+)、固定 (+)、固定 (−)——分别对应"失序场 μ 边界态"、"自旋 + 边界态"等。annulus 配分函数可从融合规则 (8.8) 直接读出（练习 12.3）[2, §7.2.1]。

## 12.3 Kondo 效应：边界 CFT 的旗舰应用（Affleck [4]）

### 12.3.1 Kondo 问题与 CFT 重述

Kondo 哈密顿量 [4, (1.1)]

$$H = \sum_{\vec k\alpha}\psi^{\dagger\alpha}_{\vec k}\psi_{\vec k\alpha}\epsilon(k) + \lambda\vec S\cdot\sum_{\vec k,\vec k'}\psi^\dagger_{\vec k}\frac{\vec\sigma}{2}\psi_{\vec k'} , \tag{12.4}$$

电阻率 $\rho(T)\sim[\lambda+\nu\lambda^2\ln\frac{D}{T}+\cdots]^2$（Kondo 对数）[4, (1.2)]。s-波约化后问题变成**1+1D 无质量费米子 + 原点杂质**——恰好是边界 CFT [4, §I.C]。

关键重述 [4, §II]：自旋-电荷分离，$\widehat{su(2)}_1$ Kac-Moody 电流代数

$$[J^a_n, J^b_m] = i\epsilon^{abc}J^c_{n+m} + \frac{n}{2}\delta^{ab}\delta_{n,-m} . \tag{12.5}$$

有限尺寸谱（周期性边界，长度 l）[4, (2.14)]

$$E = \frac{\pi v_F}{l}\left(\frac12 Q^2 + \sum_m n_m m\right) . \tag{12.6}$$

### 12.3.2 配平方：强耦合不动点 = 弱耦合不动点

单通道 Kondo 的关键：在 $\lambda = 2/3$ 处，组合算符 $\vec{\mathcal T}_n = \vec J_n + \vec S$ 重新满足同一 KM 代数（"配平方"）[4, §III]：

$$H = \frac{\pi v_F}{3l}\sum_n \left[(\vec J_{-n}+\vec S)\cdot(\vec J_n+\vec S) - \frac34\right] , \quad \lambda_c = \frac{2}{3} . \tag{12.7}$$

**强耦合不动点与弱耦合不动点等价**——整塔表示与半整塔表示互换（fusion 视角）[4, (3.5)–(3.7)]。由此：

- 主导无关算符 $\vec{\mathcal T}(0)^2$ 给出低温修正；
- **Wilson 比 $R_W = 2$**（普适）[4, (3.19)]；
- $T>0$ 电阻率 $\rho(T) = \rho_u[1 - c(T/T_K)^2]$ [4, (3.26)]。

### 12.3.3 多通道 Kondo 与非费米液体

多通道（k 通道）β 函数 [4, (4.2)–(4.7)]

$$\frac{d\lambda}{d\ln D} = -\nu\lambda^2 + \frac{k}{2}\nu^2\lambda^3 + \cdots , \quad \lambda_c \approx \frac{2}{k} , \quad \left.\frac{d\beta}{d\lambda}\right|_{\lambda_c} = -\frac{2}{k} , \tag{12.8}$$

过屏蔽（$k > 2s$）时不动点处无关算符维数 $1 + 2/k$（大 k 极限；一般情形为 $1 + 2/(k+2)$，见 [4, (6.89)]）**非整数** ⟹ **非费米液体**（分数维度无关算符）[4, §IV.A、§VI.E]。

### 12.3.4 杂质熵与 g-因子

边界 CFT 的核心结果——**杂质熵（groundstate degeneracy）** [4, (6.30)；9]

$$g(s,k) = \frac{\sin[\pi(2s+1)/(2+k)]}{\sin[\pi/(2+k)]} . \tag{12.9}$$

- 恰屏蔽（k = 2s）：$g = 2s+1$（整数）——费米液体；
- **过屏蔽（如 k=2, s=1/2）：$g = \sqrt2$（非整数！）**——与 Bethe ansatz（Tsvelick 1985）完全一致 [4, §VI.B]；
- **g-定理**：$\delta g/g = -\pi^2 y^3/3b^2 < 0$——边界自由度沿 RG 流单调减少（Affleck-Ludwig [9]；类比 Zamolodchikov c-定理 [10]）[4, (6.36)]。

### 12.3.5 边界关联函数与电阻率

单粒子散射元 [4, (6.61)]

$$S^{(1)} = \frac{\cos[\pi(2s+1)/(2+k)]}{\cos[\pi/(2+k)]} , \tag{12.10}$$

过屏蔽时 $|S^{(1)}| < 1$ ⟹ 非弹性散射 ⟹ 非费米液体；$T=0$ 电阻率 $\rho(0) = \frac{3n_i}{k\pi(e\nu v_F)^2}\frac{1-S^{(1)}}{2}$ [4, (6.62)]。

## 12.4 表面临界行为与边界纠缠熵

### 12.4.1 表面临界指数

在边界附近，局域算符 $\phi$ 的关联函数呈现**表面标度行为** [1, §11.2.1]：

$$\langle \phi(x_\parallel, x_\perp) \rangle_{\text{bulk}} \sim x_\perp^{-h_\phi^{\text{bulk}}} , \qquad \langle \phi(x)\phi(y) \rangle_{\text{surface}} \sim |x-y|^{-2h_\phi^{\text{surf}}} . \tag{12.11}$$

表面权重 $h^{\text{surf}}$ 由边界条件决定（**表面普适类**：ordinary、extraordinary、special 等）[1, §11.2]。

### 12.4.2 边界纠缠熵（半平面）

Calabrese-Cardy [5, §3.2]：区间从边界延伸到 $\ell$ 的纠缠熵 [5, (36)]

$$S_A = \frac{c}{6}\log\frac{2\ell}{a} + \tilde c_1' , \tag{12.12}$$

——系数减半（c/6 而非 c/3），且非普适常数满足 [5, (38)]

$$\tilde c_1' - \frac{c_1'}{2} = \log g , \tag{12.13}$$

**$g$ 正是 Affleck-Ludwig 的杂质熵**（第 12.3.4 节）——边界自由度在纠缠熵中的普适印记。

## 12.5 边界算符与 SLE（Cardy §7.3）

### 12.5.1 从边界 CFT 到 SLE

**SLE（Schramm-Loewner Evolution）**：用随机驱动函数 $dW_t$（Brownian motion）生成的曲线（如渗流、自回避链、Ising 界线的标度极限）。CFT 与 SLE 的桥：**边界初级场 $\phi_{2,1}$ 的关联函数满足与 SLE 相同的布朗运动方程**（Cardy 方程）[2, §7.3]。

关键事实（Cardy [2, §7.3]）：把 SLE 曲线当作边界条件演化，其生成元

$$\frac{d}{dt} \sim -L_{-2} + \frac{\kappa}{4}L_{-1}^2 , \tag{12.14}$$

作用在 $\phi_{2,1}$ 上为零（零态条件）——与 CFT 中 (8.2) 的奇异向量条件一致，从而 $\kappa = 4/(2h_{2,1}+1)$ 型关系把 SLE 参数 κ 与 CFT 权重对应 [2, §7.3]。原始文献：Schramm 2000 [11]；Cardy 2005 综述 [12]。

### 12.5.2 物理意义

- SLE 给"临界格点模型的几何（曲线）普适类"以严格数学表述；
- 对凝聚态：**渗流（κ=6）、Ising 界线（κ=16/3）、自回避链（κ=8/3）**等几何普适类与 CFT 的边界结构直接对应 [2, §7.3]。

## 12.6 小 结

1. 圆柱能谱 (12.1) 直接读出 c 与 h 谱 —— 有限尺寸标度 = 数值验证 CFT 的工具 [6]。
2. 边界条件 ⟹ 单套 Virasoro；边界态 ↔ 边界算符 [3, §4.7]。
3. **Cardy 条件 (12.3)**：边界条件分类 ↔ 融合规则（模不变性对偶）[8]。
4. **Kondo 效应 = 边界 CFT 的旗舰应用**：配平方 (12.7)、杂质熵 (12.9)、g-定理 [4, 9]。
5. 边界纠缠熵 (12.12)：系数 c/6 与 log g 修正 [5, §3.2]。
6. SLE ↔ 边界 $\phi_{2,1}$ 零态：几何普适类与 CFT 汇合 [11, 12]。

## 参考文献（第 12 章）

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

## 练习与检验

12.1 推导圆柱能量公式 (12.1)：从 $z = e^{-iw}$ 的 Schwarzian 开始，给出真空能（$h=0$）与初级场态（$h_i$）的能量偏移（对照 Di Francesco [1, §11.1] 与第 4.3.1 节）。
12.2 写出"加倍技巧"的严格表述：$T_{\bar z\bar z}(\bar z)$ 在 Im z < 0 的延拓，验证 (12.2) ⟹ 单套 Virasoro 代数 [3, §4.7]。
12.3 用融合规则 (8.8) 写出 Ising annulus 配分函数（两边界均为"自由"、均为"固定"、混合情形），对照 Cardy [2, §7.2.1] 的例。
12.4 **（Kondo 核心练习）**复述 Affleck [4, §III] 的配平方论证：验证 $\vec{\mathcal T}_n = \vec J_n + \vec S$ 满足同一 KM 代数（(12.5)），并解释"整塔↔半整塔互换"如何对应 Kondo 强耦合不动点。
12.5 用 (12.9) 计算 k=2, s=1/2（过屏蔽）与 k=1, s=1/2（恰屏蔽）的杂质熵；说明 g 的非整数值如何标志非费米液体 [4, §VI.B]。
12.6 阅读 Calabrese-Cardy [5, §3.2]：重现边界纠缠熵 (12.12) 的推导（半平面均匀化映射），并理解 (12.13) 的 log g 修正。
12.7 阅读 Cardy [2, §7.3]，重现 (12.14) 的推导主线：SLE 生成元 = L_{−2} − (κ/4)L_{−1}²，与 $\phi_{2,1}$ 零态条件等价；给出 κ 与 h_{2,1} 的关系。
