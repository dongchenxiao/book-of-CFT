# 附录 A 必背公式与结果速查表

> 全书核心公式汇总。建议打印/贴墙，学完第 1–18 章应能默写全部内容。编号对应正文公式，出处为各章参考文献。

## A.1 共形对称性（第 2 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 共形条件 | $g'_{\mu\nu}(x') = \Omega(x)g_{\mu\nu}(x)$ | (2.1) |
| 无穷小条件 | $\partial_\mu\epsilon_\nu + \partial_\nu\epsilon_\mu = \frac{2}{d}(\partial\cdot\epsilon)\eta_{\mu\nu}$ | (2.3) |
| d 维共形代数 | $\cong SO(d+1,1)$，$\frac{(d+1)(d+2)}{2}$ 个生成元 | (2.5) |
| 2D 全纯 | 共形变换 = 全纯映射 $z\to f(z)$，$\Omega = \|f'\|^2$ | (2.7) |
| Witt 代数 | $[\ell_m,\ell_n] = (m-n)\ell_{m+n}$ | (2.9) |
| 标量两点函数 | $\langle\phi_1\phi_2\rangle = C\,\|x_{12}\|^{-2\Delta}\delta_{\Delta_1,\Delta_2}$ | (2.13) |
| 标量三点函数 | $\langle\phi_1\phi_2\phi_3\rangle = \frac{C_{123}}{x_{12}^{\Delta_1+\Delta_2-\Delta_3}x_{23}^{\Delta_2+\Delta_3-\Delta_1}x_{13}^{\Delta_1+\Delta_3-\Delta_2}}$ | (2.14) |

## A.2 OPE 与 Ward（第 3 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 初级场 OPE | $T(z)\phi(w) = \frac{h\phi}{(z-w)^2} + \frac{\partial\phi}{z-w} + \cdots$ | (3.6) |
| 有限变换 | $\phi'(z') = (dz'/dz)^{-h}(d\bar z'/d\bar z)^{-\bar h}\phi(z)$ | (3.8) |
| 共形 Ward | $\delta_\epsilon\phi = h\epsilon'\phi + \epsilon\partial\phi$ | (3.12) |
| 自由标量传播子 | $\langle XX\rangle = -\frac{\alpha'}{2}\ln\|z-w\|^2$ | (3.14) |
| 顶点算符权重 | $e^{ikX}: h = \frac{\alpha'k^2}{4}$ | (3.16)–(3.17) |

## A.3 中心荷与 Virasoro（第 4 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| TT OPE | $T(z)T(w) = \frac{c/2}{(z-w)^4} + \frac{2T}{(z-w)^2} + \frac{\partial T}{z-w} + \cdots$ | (4.1) |
| Schwarzian | $S(f,z) = \frac{f'''}{f'} - \frac32\left(\frac{f''}{f'}\right)^2$ | (4.4) |
| **Virasoro** | $[L_m,L_n] = (m-n)L_{m+n} + \frac{c}{12}m(m^2-1)\delta_{m+n,0}$ | (4.7) |
| 柱面能量 | $E_0 = -\frac{\pi c}{6}$（对 c = c̄） | (4.9) |
| Lüscher 项 | $E(L) = fL - \frac{\pi c}{6L}$ | (4.10) |
| Weyl 反常 | $\langle T^\alpha{}_\alpha\rangle = -\frac{c}{12}R$ | (4.11) |
| Cardy 公式 | $\rho(E) \sim e^{2\pi\sqrt{\frac{c}{6}(ER - c/24)}}$ | (4.12) |
| c-定理 | $c_{UV} \geq c_{IR}$（Zamolodchikov） | §4.3.4 |

## A.4 态-算子对应（第 5 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 态-算子 | $\|O\rangle = O(0)\|0\rangle$ | (5.2) |
| 最高权态 | $L_0\|h\rangle = h\|h\rangle$，$L_n\|h\rangle = 0\ (n>0)$ | (5.4) |
| 幺正性基本约束 | $h \geq 0$，$c \geq 0$ | (5.11)(5.12) |
| 自由标量模 | $[\alpha_m,\alpha_n] = m\delta_{m+n,0}$ | (5.6) |
| 费米子 OPE | $\psi(z)\psi(w) \sim \frac{1}{z-w}$，$h_\psi = 1/2$，$c = 1/2$ | (5.8) |

## A.5 表示论（第 6 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| Kac 行列式 | $\det M_N = \alpha_N\prod_{rs\leq N}(h - h_{r,s})^{p(N-rs)}$ | (6.4) |
| **Kac 公式** | $h_{r,s} = \frac{((m+1)r - ms)^2 - 1}{4m(m+1)}$，$c = 1 - \frac{6}{m(m+1)}$ | (6.5) |
| **幺正离散系列** | $c = 1 - \frac{6}{m(m+1)}$，$m = 3,4,5,\ldots$；$1\leq r\leq m-1,\ 1\leq s\leq m$ | (6.6)(6.7) |

## A.6 最小模型（第 7 章）

| 模型 | m | c | 权重 (h) | 指数 |
|------|---|----|---------|------|
| Ising | 3 | 1/2 | 0, 1/16, 1/2 | η=1/4, ν=1, β=1/8, γ=7/4, δ=15 |
| 三临界 Ising | 4 | 7/10 | 0, 3/80, 1/10, 3/5, 7/16, 3/2 | — |
| 三态 Potts | 5 | 4/5 | 0, 1/15, 2/5, 2/3, … | β=1/9, ν=5/6 |
| 高斯（连续） | ∞ | 1 | 连续 | — |

## A.7 融合与 BPZ 方程（第 8 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 融合规则（M_m） | $\phi_{(r_1,s_1)}\times\phi_{(r_2,s_2)} = \sum_r \sum_s \phi_{(r,s)}$（步长 2 + 截断） | (8.7) |
| **Ising 融合** | σ×σ = 1+ε，σ×ε = σ，ε×ε = 1 | (8.8) |
| BPZ 方程（退化场 (2,1)） | $\left(\partial_x^2 + b^2\sum_j[\frac{1}{x-z_j}\partial_{z_j} + \frac{\Delta_j}{(x-z_j)^2}]\right)\langle V_{(2,1)}(x)\prod V_i\rangle = 0$ | (8.3) |
| 交叉对称性 | $\sum_k C_{12k}C_{k34}\mathcal F_k\bar{\mathcal F}_k = \sum_{k'} C_{23k'}C_{k'14}\mathcal F_{k'}\bar{\mathcal F}_{k'}(1-x)$ | (8.10) |
| 结构常数（Ising） | $C_{\sigma\sigma\epsilon} = 1/2$，$C_{\epsilon\epsilon\epsilon} = 1$ | §8.4 |

## A.8 Ising 模型（第 9 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 对偶 | $\sinh 2K^* = 1/\sinh 2K$，$T_c = 2\epsilon/\ln(1+\sqrt2)$ | (9.1) |
| 配分函数 | $Z = \|χ_0\|^2 + \|χ_{1/2}\|^2 + \|χ_{1/16}\|^2$ | (9.7) |
| σ 关联 | $\langle\sigma\sigma\rangle = \|z\|^{-1/4}$ | (7.4) |
| 玻色化 | $\psi \sim e^{i\sqrt2 X}$，$\epsilon \sim \cos\sqrt2 X$，σ = twist field | (9.4) |

## A.9 模不变性（第 10 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 配分函数 | $Z(\tau) = \text{Tr}\,q^{L_0-c/24}\bar q^{\bar L_0-\bar c/24}$ | (10.1) |
| 模群 | S: τ→−1/τ，T: τ→τ+1 | (10.2) |
| **Verlinde 公式** | $N_{ij}^{\ k} = \sum_a \frac{S_{ia}S_{ja}S^*_{ka}}{S_{1a}}$ | (10.5) |
| 对角不变 | $Z = \sum_{(r,s)}\|\chi_{r,s}\|^2$ | (10.9) |

## A.10 Coulomb gas（第 11 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 背景荷与 c | $c = 1 - \frac{3e_0^2}{2}$ | (11.2) |
| 顶点权重 | $h_\alpha = \frac{\alpha(\alpha - 2e_0)}{4}$ | (11.3) |
| 网格 → 动量 | $\alpha_{r,s} = \frac{(1-r)}{2}\alpha_- + \frac{(1-s)}{2}\alpha_+$ | (11.4) |

## A.11 有限尺寸与边界（第 12 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 圆柱能量谱 | $E_i(L) = fL - \frac{\pi c}{6L} + \frac{2\pi}{L}(h + \bar h + n + \bar n)$ | (12.1) |
| 边界条件 | $T_{zz} = T_{\bar z\bar z}$（Im z = 0）；单套 Virasoro | (12.2) |
| Cardy 条件 | $Z_{\text{annulus}} = \sum_i N_{ab}^{\ i}\chi_i$ | (12.3) |
| Kondo 配平方 | $\lambda_c = 2/3$；$\vec{\mathcal T}_n = \vec J_n + \vec S$ 同代数 | (12.7) |
| 杂质熵 | $g(s,k) = \frac{\sin[\pi(2s+1)/(2+k)]}{\sin[\pi/(2+k)]}$（过屏蔽非整数） | (12.9) |
| SLE 生成元 | $\frac{d}{dt} \sim -L_{-2} + \frac{\kappa}{4}L_{-1}^2$ | (12.14) |

## A.12 纠缠熵（第 13 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| **纠缠熵（平面）** | $S_A = \frac{c}{3}\ln\frac{\ell}{a}$ | (13.11) |
| 扭曲场权重 | $d_n = \frac{c}{12}(n - \frac{1}{n})$ | (13.8) |
| 有限温度 | $S_A = \frac{c}{3}\log\left(\frac{\beta}{\pi a}\sinh\frac{\pi\ell}{\beta}\right)$ | (13.12) |
| 有限尺寸 | $S_A = \frac{c}{3}\log\left(\frac{L}{\pi a}\sin\frac{\pi\ell}{L}\right)$ | (13.13) |
| 边界 | $S_A = \frac{c}{6}\log\frac{2\ell}{a}$（$\log g$ 修正） | (13.14) |
| 全局淬火 | $S_A(t) \sim \frac{\pi ct}{6\tau_0}$（$t<\ell/2$）；饱和 $\frac{\pi c\ell}{12\tau_0}$ | (13.22) |
| 局域淬火 | $S_A(t\gg\epsilon) = \frac{c}{3}\log\frac{t}{a} + k_0$ | (13.24) |
| 拓扑纠缠熵 | $S = \alpha L - \ln\mathcal D$，$\mathcal D = \sqrt{\sum_a d_a^2}$ | (18.2) |

## A.13 共形 bootstrap（第 14 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 交叉方程 | $\sum_{\mathcal O}\lambda_{\sigma\sigma\mathcal O}^2 F_{\Delta_{\mathcal O},\ell_{\mathcal O}}^{\Delta_\sigma}(z,\bar z) = 0$ | (14.2) |
| Casimir 本征值 | $C_{\Delta,\ell} = \Delta(\Delta-d) + \ell(\ell+d-2)$ | (14.4) |
| 径向坐标 | $\rho = \frac{z}{(1+\sqrt{1-z})^2}$（$r_* = 3-2\sqrt2 \approx 0.17$） | (14.8) |
| 幺正性下界 | $\Delta \geq \frac{d-2}{2}$（s=0）；$\Delta \geq \ell+d-2$（s≥1） | §5.5 |
| **3D Ising** | $\Delta_\sigma = 0.5181489(10)$，$\Delta_\epsilon = 1.412625(10)$；η≈0.03630，ν≈0.62997 | §14.5 |

## A.14 非平衡 CFT（第 15 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 稳态密度矩阵 | $\rho_{sta} = \mathfrak n(e^{-\frac12(\beta_l+\beta_r)H - \frac12(\beta_l-\beta_r)P})$（boosted Gibbs） | (15.5) |
| 能量流 | $\langle j\rangle_{sta} = \frac{c\pi}{12\hbar}k_B^2(T_l^2 - T_r^2)$ | (15.6) |
| SCGF | $F(\lambda) = \frac{c\pi}{12}\left[\frac{\lambda}{\beta_l(\beta_l-\lambda)} - \frac{\lambda}{\beta_r(\beta_r+\lambda)}\right]$ | (15.7) |
| 电荷流 | $\langle j^q\rangle_{sta} = \pi(\mu_l - \mu_r)$（BD 归一化） | (15.9) |

## A.15 全息（第 16 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| GKPW | $Z_{\rm QFT}[\{h_i\}] = Z_{\rm Grav.}[\{h_i\}] \simeq e^{iS_{\rm on-shell}}$ | (16.1) |
| 维度-质量 | $\Delta(\Delta-d-1) = (mL)^2$；源↔$\phi_{(0)}$，VEV↔$\phi_{(1)}$ | (16.3) |
| RT 公式 | $S_E = A_\Gamma/4G_N$ | (16.5) |
| 中心荷-引力 | $c = 3L/2G_N$（AdS₃/CFT₂） | (16.6) |
| Brown-Henneaux | $c = 3\ell/2G$（BTZ） | (16.15) |
| 有效中心荷 | $c_{\rm eff} = c - 24\Delta_0$（L₀ 平移不变） | (16.16) |
| BTZ 熵匹配 | $S = 2\pi\sqrt{\frac{cL^+}{6}} + 2\pi\sqrt{\frac{cL^-}{6}} = \frac{2\pi r_+}{4G}$ | (16.17) |
| dc 电导 | $\sigma \sim T^{(d-2)/z}$；η/s = 1/4π | (16.10)(16.11) |
| BF 界 | $m^2L_{\rm IR}^2 < -D_{\rm eff}^2/4$ ⟹ 不稳定性 | (16.12) |

## A.16 扩展对称性（第 17 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| W₃ 结构常数 | $\beta = 16/(22+5c)$；$\Lambda = (TT) - \frac{3}{10}\partial^2T$ | (17.1)(17.2) |
| W₃ 最小模型 | $c(p,p') = 2(1 - 12(p-p')^2/pp')$ | §17.1.4 |
| 对数关联 | $\langle\Phi\Phi\rangle = \frac{C - 2B\log(z-w)}{(z-w)^{2h}}$ | (17.4) |
| 渗流 Cardy 公式 | $Pr = \frac{\Gamma(2/3)}{\Gamma(1/3)\Gamma(4/3)}\eta^{1/3}{}_2F_1(\frac13,\frac23;\frac43;\eta)$ | (17.5) |
| 对数耦合 | $\beta_{1,4} = -1/2$，$\beta_{1,5} = -5/18$，$\beta_{3,1} = 10/27$ | (17.9) |

## A.17 拓扑序衔接（第 18 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 热霍尔电导 | $\kappa_H = \frac{\pi^2 k_B^2}{3h}\,c\,T$ | (18.1) |
| Ising 范畴 | {1, σ, ψ}：σ×σ = 1+ψ，σ×ψ = σ，ψ×ψ = 1 | §18.3.3 |
| Z₂ 范畴（toric code） | {1, e, m, f}：Z₂×Z₂ 群范畴，$\mathcal D = 2$ | §18.3.3 |

## A.18 必背清单速记版

> 以下 9 条为全书最核心的"必背公式/结果清单"，与上文各表互补（这里是"默写版"精炼形式）。

| # | 必背内容 |
|---|---------|
| 1 | $c = 1 - \frac{6}{m(m+1)}$（幺正最小模型，m=3,4,5 即 Ising / 三临界 Ising / 三态 Potts）|
| 2 | Ising：$h = 0, \frac12, \frac{1}{16}$；临界指数 $\eta = \frac14, \nu = 1, \beta = \frac18$ |
| 3 | TT OPE：$T(z)T(w) \sim \frac{c/2}{(z-w)^4} + \frac{2T(w)}{(z-w)^2} + \frac{\partial T(w)}{z-w}$ |
| 4 | Virasoro：$[L_m,L_n] = (m-n)L_{m+n} + \frac{c}{12}m(m^2-1)\delta_{m+n,0}$ |
| 5 | Kac 公式：$h_{r,s} = \frac{[(m+1)r - ms]^2 - 1}{4m(m+1)}$（对 $c = 1 - \frac{6}{m(m+1)}$）|
| 6 | 纠缠熵：$S_A = \frac{c}{3}\ln(\ell/a)$（一段区间，基态）|
| 7 | Cardy 公式：$\rho(E) \sim \exp\big[2\pi\sqrt{cE/6}\big]$ |
| 8 | 圆柱 Casimir：$E(L) = fL - \frac{\pi c}{6L}$ |
| 9 | 融合规则：$\phi_{(r,s)}\times\phi_{(r',s')} = \sum \phi_{(r'',s'')}$，$r''$ 以步长 2 从 $\|r-r'\|+1$ 取到 $\min(r{+}r'{-}1,\, 2m{-}r{-}r'{-}1)$（$s''$ 同理）|

*公式出处见各章正文与参考文献。*
