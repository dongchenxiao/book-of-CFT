# 19 非平衡 CFT 与量子淬火

> 本章把 CFT 用到**非平衡**：从量子淬火后的纠缠/关联演化（第 17.7 节）到稳态能量/电荷输运的精确结果。核心框架是 Bernard-Doyon 综述 [1]（J. Stat. Mech. 064005 (2016)）的"分割法 + 手征分解"：两个半无限系统在临界点处被连接后，手征自由度向两侧弹道传播，形成**非平衡稳态（NECFT）**——其稳态密度矩阵是 boosted Gibbs 系综。主要依据：Bernard-Doyon [1]、Calabrese-Cardy [2] §7（淬火部分）。

## 19.1 量子淬火与 CFT 动力学（回顾）

### 19.1.1 全局淬火 [2, §7.1]

系统初态为 $|\Psi_0\rangle$（哈密顿量 $H_0$ 的基态，含初始关联长度 $\xi_0 \sim 1/m_0$），在 t=0 突变为临界哈密顿量 $H$。纠缠熵的 CFT 结果（第 17.7 节）[2, Eq. (80)]

$$
S_A(t) \simeq -\frac{c}{3}\log\tau_0 + \begin{cases} \frac{\pi c t}{6\tau_0} & t < \ell/2 \\ \frac{\pi c \ell}{12\tau_0} & t > \ell/2 \end{cases} . \tag{19.1}
$$

**物理**：初始态的纠缠对（拟粒子）以 $|v| \leq 1$ 的速度弹道传播；$t^* = \ell/2$ 时对到达区间外，熵饱和 [2, §7.1.2]。

### 19.1.2 局域淬火 [2, §7.2]

切断-再连接：$S_A(t) = \frac{c}{3}\log\frac{t}{a} + k_0$（对数增长）[2, Eq. (90)]。

## 19.2 非平衡稳态：分割法（partitioning approach）[1, §3–4]

### 19.2.1 基本设定 [1, §3]

两个半无限系统：左侧（温度 $T_l$、化学势 $\mu_l$）+ 右侧（$T_r$、$\mu_r$），在原点连接（淬火协议：t<0 断开，t=0 接通）。问题：长时间极限下任意局域可观测量 $\mathcal O$ 的期待值 [1, Eq. (23)]

$$
\langle\mathcal O\rangle_{sta}^{universal} = \lim_{t\to\infty}\lim_{L,\tau_e\to\infty}\tau_e^{d_{\mathcal O}}\langle\mathcal O\rangle_t . \tag{19.2}
$$

### 19.2.2 手征分解 [1, §4.2]

临界点处涌现平移/洛伦兹/标度不变性 ⟹ 能量密度 h 与动量密度 p 满足流方程

$$
\partial_t h + \partial_x p = 0 , \qquad \partial_t p + \partial_x h = 0 \quad\Longrightarrow\quad \bar\partial T = 0,\ \partial\bar T = 0 , \tag{19.3}
$$

其中手征分量 [1, Eq. (38)]

$$
T = \frac{h+p}{2} , \qquad \bar T = \frac{h-p}{2} . \tag{19.4}
$$

**关键**：稳态的普适性质由手征 CFT（左行/右行自由度）完全决定——非平衡问题被"手征化"。

### 19.2.3 稳态密度矩阵 [1, §4.3]

长时间极限的稳态密度矩阵 = **boosted Gibbs 系综** [1, Eq. (51)]

$$
\rho_{sta} = \mathfrak n\left(e^{-\frac12(\beta_l+\beta_r)H - \frac12(\beta_l-\beta_r)P}\right) , \tag{19.5}
$$

其中 $\mathfrak n$ 是正规化（product state 展开），$H$、$P$ 为总能量/动量算符。解读：密度矩阵以速度 $\frac{\beta_l-\beta_r}{\beta_l+\beta_r}$ "boosted"，静止系温度 = $\sqrt{T_l T_r}$ [1, §4.3]。

## 19.3 临界能量输运的精确结果 [1, §4–5]

### 19.3.1 能量流与密度 [1, Eq. (20)(21)]

临界 1+1D CFT 中能量流与能量密度的稳态值：

$$
\langle j\rangle_{sta} = \frac{c\pi}{12\hbar}k_B^2(T_l^2 - T_r^2) , \qquad \langle h\rangle_{sta} = \frac{c\pi}{12\hbar}k_B^2(T_l^2 + T_r^2) . \tag{19.6}
$$

**注意**：能量流 $\propto T^2$ 而非线性——量子临界输运的非欧姆特征（对温度的非线性响应）。原始结果：Bernard-Doyon 2012 [3]；数值验证：XX 链（自由费米子链，De Luca-Viti-Doyon [4]；海森堡链的验证见 BD 综述所引文献）。线性响应理论中量子热导的 Drude 权重是理想化的 $\delta(\omega)$ 峰（Mazur 不等式 [1, Eq. (3)]）。

### 19.3.2 全计数统计与大偏差 [1, §5]

两次测量协议下能量转移的**标度累积量生成函数（SCGF）**[1, Eq. (62)]

$$
F(\lambda) = \frac{c\pi}{12}\begin{cases} \frac{\lambda}{\beta_l(\beta_l-\lambda)} - \frac{\lambda}{\beta_r(\beta_r+\lambda)} & \lambda \in [-\beta_r, \beta_l] \\ \infty & \text{otherwise} \end{cases} . \tag{19.7}
$$

大偏差函数 $I(J) = \sup_\lambda\{\lambda J - F(\lambda)\}$，$p(J_t = J) \approx e^{-tI(J)}$ [1, Eq. (65)(66)]。

**Extended fluctuation relation（EFR）**[1, Eq. (68)]

$$
F(\lambda) = \int_0^\lambda dz\,\langle j\rangle_{sta}\big|_{\beta_l - z;\ \beta_r + z} , \tag{19.8}
$$

以及纯透射条件 $S^\star(\Delta H) = -S(\Delta H)$ [1, Eq. (70)]、Cohen-Gallavotti 型涨落关系 $F(\beta_l - \beta_r - \lambda) = F(\lambda)$ [1, Eq. (72)]。

### 19.3.3 电荷输运 [1, §6]

电荷流 [1, Eq. (74)]（BD 约定 $\langle j^q_\pm\rangle_{\beta,\mu} = \pi\mu$）

$$
\langle j^q\rangle_{sta} = \pi(\mu_l - \mu_r) , \tag{19.9}
$$

——**弹道输运**（与 Landauer 形式一致）；混合能量-电荷 SCGF [1, Eq. (77)(78)]

$$
F(\lambda,\nu) = f(\lambda,\nu|\beta_l,\mu_l) + f(-\lambda,-\nu|\beta_r,\mu_r) , \tag{19.10}
$$

$$
f(\lambda,\nu|\beta,\mu) = \frac{c\pi}{12}\left(\frac{1}{\beta-\lambda}-\frac{1}{\beta}\right) + \frac{\pi}{2}\left(\frac{(\beta\mu+\nu)^2}{\beta-\lambda} - \beta\mu^2\right) . \tag{19.11}
$$

## 19.4 缺陷与界面 [1, §7]

带缺陷的动力学：缺陷由散射映射 $\Theta$（$\psi \to S\psi$ 型）刻画 [1, Eq. (80)]。能量守恒要求 Virasoro 交织条件 [1, Eq. (82)]

$$
\Theta\circ(\bar L_n^l + L_n^r) = (L_n^l + \bar L_n^r)\circ\Theta , \tag{19.12}
$$

——与边界 CFT 的 Cardy 条件（第 16 章 (16.3)）同构。例（Majorana 缺陷 $\alpha$）[1, §7.2]

$$
\langle j\rangle_{sta} = \frac{\pi\cos^2\alpha}{24}(T_l^2 - T_r^2) . \tag{19.13}
$$

## 19.5 超出 1D CFT [1, §8]

- **自由粒子**：稳态 = 按色散符号分左右热化的 GGE 型系综 [1, Eq. (90)]；Klein-Gordon 输运 $\langle j\rangle_{sta} = \frac{d\Gamma(d/2)\zeta(d+1)}{2\pi^{d/2+1}}(T_l^2 - T_r^2)$ [1, Eq. (92)]。
- **高维/非可积**：涌现流体力学（Euler 方程、rarefaction/shock、Rankine-Hugoniot 条件）[1, Eq. (102)–(112)]。
- **$T\bar T$ 微扰**：$k = \mathcal F(h) = h + \frac{g}{2}h^2$（含速度修正 $v_s(T) = 1 + \frac{gc\pi}{12}T^2$）[1, Eq. (121)–(125)]。

## 19.6 小 结

1. 量子淬火：全局（线性增长 + 饱和 (19.1)）vs 局域（对数增长）[2, §7]。
2. **NECFT 稳态 = boosted Gibbs (19.5)**：非平衡普适性由手征 CFT 决定 [1, §4]。
3. 精确结果：能量流 $\propto (T_l^2 - T_r^2)$（(19.6)）、SCGF (19.7)、EFR (19.8)、电荷流 (19.9) [1, §4–6]。
4. 缺陷 = Virasoro 交织条件（与边界 CFT 同构）[1, §7]。
5. 推广：自由粒子 GGE、流体力学、$T\bar T$ [1, §8]。

## 参考文献（第 19 章）

[1] D. Bernard and B. Doyon, "Conformal field theory out of equilibrium: a review", *J. Stat. Mech.* (2016) 064005, arXiv:1603.07765。
[2] P. Calabrese and J. Cardy, "Entanglement entropy and conformal field theory", *J. Phys. A* 42, 504005 (2009)，§7。
[3] D. Bernard and B. Doyon, "Energy flow in non-equilibrium conformal field theory", *J. Phys. A* 45, 362001 (2012)。
[4] A. De Luca, J. Viti and D. Doyon, "The energy flow in the XX chain", *J. Phys. A* 46, 075305 (2013)。
[5] P. Calabrese and J. Cardy, "Quantum quenches in extended systems", *J. Stat. Mech.* (2007) P06008。
[6] D. Bernard and B. Doyon, "Non-equilibrium steady states in conformal field theory", *Ann. Henri Poincaré* 16, 113 (2015)。

## 练习与检验

19.1 复述分割法（partitioning approach）三步骤（初始态 → 连接 → 长时极限），解释普适稳态极限 (19.2) 中三个极限的顺序 [1, §3]。
19.2 推导手征分解 (19.3)：从守恒方程出发，说明为何标度/洛伦兹不变性强制 $j = p$、$k = h$ [1, §4.2]。
19.3 验证 boosted Gibbs (19.5) 给出正确的手征温度：计算 $\langle T\rangle_{sta}$ 与 $\langle \bar T\rangle_{sta}$，恢复 (19.6) [1, §4.3]。
19.4 从 (19.7) 验证 EFR (19.8)：对 $\lambda$ 积分，检查纯透射条件 [1, §5.2]。
19.5 阅读 [1, §7.1]：写出缺陷的散射映射 Θ 与 Virasoro 交织条件 (19.12)，对照第 16 章边界 CFT 的 Cardy 条件——找出两套框架的精确对应。
19.6 思考：能量流 $\propto T^2$ 与线性响应（Drude）的本质区别；这在"量子临界输运"中意味着什么（为第 20 章全息输运做铺垫）。
