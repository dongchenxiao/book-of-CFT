# 附录 A 必背公式与结果速查表

> 全书核心公式汇总。建议打印/贴墙，学完第 0–22 章应能默写全部内容。编号对应正文公式，出处为各章参考文献。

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
| 结构常数（Ising） | $C_{\sigma\sigma\epsilon} = 1/2$，$C_{\epsilon\epsilon\mathbf{1}} = 1$ | §8.4 |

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
| **Verlinde 一般证明** | $N_{ij}^{\ k} = \sum_m \frac{S_{im}\,S_{jm}\,\bar S_{mk}}{S_{0m}}$（环面 monodromy + S 交换 a/b 圈） | (10.14) |
| 对角不变 | $Z = \sum_{(r,s)}\|\chi_{r,s}\|^2$ | (10.9) |
| RCFT 扩展特征标 | $C_\lambda(-1/\tau) = \sum_\mu S^{(\text{ext})}_{\lambda\mu}\,C_\mu(\tau)$，$Z_{\text{RCFT}} = \sum_\lambda \|C_\lambda\|^2$ | (10.15)–(10.16) |
| ADE 模不变 | 对角 (A)、非对角 (D, E) 由扩展手征代数分类 | §10.9 |

## A.9b 自由玻色子与 c=1 理论（第 11 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| **顶点权重** | $h_{n,w} = \frac{1}{2}\left(\frac{n}{R} + \frac{wR}{2}\right)^2$，$\bar h_{n,w} = \frac{1}{2}\left(\frac{n}{R} - \frac{wR}{2}\right)^2$ | (11.4) |
| **标度维数与自旋** | $\Delta_{n,w} = \frac{n^2}{R^2} + \frac{w^2R^2}{4}$，$s_{n,w} = nw \in \mathbb{Z}$ | (11.5) |
| **环面配分函数** | $Z(R) = \frac{1}{\|\eta(\tau)\|^2}\sum_{n,w} q^{\frac{1}{2}(\frac{n}{R}+\frac{wR}{2})^2}\bar q^{\frac{1}{2}(\frac{n}{R}-\frac{wR}{2})^2}$ | (11.9) |
| **轨形配分函数** | $Z_{\text{orb}}(R) = \frac{1}{2}\left(Z(R) + \frac{\|\theta_2\theta_3\|}{\|\eta\|^2} + \frac{\|\theta_2\theta_4\|}{\|\eta\|^2} + \frac{\|\theta_3\theta_4\|}{\|\eta\|^2}\right)$ | (11.10) |
| **Luttinger 参数** | $K = \frac{1}{R^2}$，即 $R = 1/\sqrt{K}$ | (11.12) |
| **FQH 边缘电子算符** | $\Psi_e^\dagger \sim e^{im\phi}$，$h = \frac{m}{2}$ | (11.15) |
| **K 矩阵边缘作用量** | $S_{\text{edge}} = \frac{1}{4\pi}\int dt\,dx\sum_{I,J}K_{IJ}\partial_x\phi_I(\partial_t\phi_J - v_{IJ}\partial_x\phi_J)$ | (11.16) |
| T 对偶 | $R \leftrightarrow 2/R$，$n \leftrightarrow w$ | (11.6) |

## A.9c 电流代数与 WZW 模型（第 12 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 仿射代数 OPE | $J^a(z)J^b(w) = \frac{k\,\kappa^{ab}}{(z-w)^2} + \frac{if^{abc}J^c(w)}{z-w}$ | (12.7) |
| **Sugawara 能动张量** | $T(z) = \frac{1}{2(k+h^\vee)}\sum_a :J^a J^a:(z)$ | (12.10) |
| **Sugawara 中心荷** | $c = \frac{k\,\dim g}{k + h^\vee}$ | (12.11) |
| **su(2)_k 中心荷** | $c = \frac{3k}{k+2}$（$k=1$: c=1；$k=2$: c=3/2） | (12.12) |
| **初级场权重** | $h_j = \frac{j(j+1)}{k+2}$（$\widehat{su}(2)_k$） | (12.13) |
| **KZ 方程** | $(k+h^\vee)\frac{\partial}{\partial z_i}\vec F = \sum_{l\neq i}\frac{\Omega_{il}}{z_i-z_l}\vec F$ | (12.20) |
| **自旋链权重** | $h_{\text{spinor}} = \frac{N}{16}$ | (12.23) |
| **自旋链低能展开** | $S_i^a \sim (-1)^i\,\Phi^a_{\text{staggered}} + J^a_{\text{smooth}}$（Heisenberg 链 → $\widehat{su}(2)_1$） | (12.27) |
| WZW 作用量 | $S_{\text{WZW}}[g] = \frac{k}{8\pi}\int_\Sigma d^2x\,\text{tr}(\partial_\mu g^{-1}\partial^\mu g) + k\,\Gamma_{\text{WZ}}[g]$ | (12.14) |
| Wess-Zumino 量子化 | $k\in\mathbb{Z}$（拓扑不变量取整） | (12.16) |

## A.9d WZW 融合规则与量子维数（第 13 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| **截断融合规则** | $j_1 \times j_2 = \bigoplus_{j=\|j_1-j_2\|}^{\min(j_1+j_2,\,k-j_1-j_2)} j$ | (13.2) |
| **S 矩阵** | $S_{j\lambda} = \sqrt{\frac{2}{k+2}}\,\sin\frac{(2j+1)(2\lambda+1)\pi}{k+2}$ | (13.5) |
| **Verlinde 公式** | $N_{j_1 j_2}^{\ j_3} = \sum_\lambda \frac{S_{j_1\lambda}S_{j_2\lambda}S_{j_3\lambda}}{S_{0\lambda}}$ | (13.6) |
| **量子维数求和律** | $d_\lambda\, d_\mu = \sum_\nu N_{\lambda\mu}^{\ \nu}\, d_\nu$ | (13.21) |
| **量子维数（S 矩阵）** | $d_\lambda = \frac{S_{\lambda 0}}{S_{00}}$ | (13.22) |
| **量子维数显式** | $d_j = \frac{\sin\frac{(2j+1)\pi}{k+2}}{\sin\frac{\pi}{k+2}}$ | (13.23) |
| **总维数** | $\mathcal{D}^2 = \sum_j d_j^2 = \frac{k+2}{2\sin^2\frac{\pi}{k+2}}$ | (13.29) |
| **拓扑纠缠熵** | $\gamma_{\text{topo}} = \ln\mathcal{D} = \frac{1}{2}\ln\frac{k+2}{2\sin^2\frac{\pi}{k+2}}$ | (13.30) |
| Kac-Walton 深度规则 | $(\lambda + \mu + \nu^*, \theta) \leq 2k$（平凡上界；一般含深度参数 $d'$） | (13.20) |

## A.9e 陪集构造与仿费米子（第 14 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| **GKO 中心荷** | $c_{G/H} = \frac{k\,\dim g}{k+h^\vee_G} - \frac{k'\,\dim h}{k'+h^\vee_H}$ | (14.3) |
| **coset 分解** | $T_G = T_{G/H} + T_H$，$[T_{G/H}, T_H] = 0$ | (14.2) |
| **最小模型陪集** | $c = \frac{3k}{k+2} + 1 - \frac{3(k+1)}{k+3} = 1 - \frac{6}{(k+2)(k+3)}$ | (14.11) |
| **仿费米子分解** | $J^\pm(z) = \sqrt{k}\,\psi_{\text{par}}^\pm(z)\,e^{\pm i\sqrt{2/k}\,\varphi(z)}$，$J^3 = i\sqrt{2k}\,\partial\varphi$ | (14.18) |
| **仿费米子权重** | $h_\psi = 1 - \frac{1}{k} = \frac{k-1}{k}$ | (14.19) |
| **MR 边缘** | MR 边缘 = Ising CFT × $\widehat{u}(1)_{\text{chiral}}$ | (14.23) |
| **RR 边缘** | $\text{RR}_k$ 边缘 = $\mathbb{Z}_k$ 仿费米子 CFT × $\widehat{u}(1)_{\text{chiral}}$ | (14.24) |
| parafermion 特征标 | $\chi_{\{\ell;m\}}(q) = \eta(q)\,c_m^\ell(q)$ | (14.17) |

## A.10 Coulomb gas（第 15 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 背景荷与 c | $c = 1 - \frac{3e_0^2}{2}$ | (15.2) |
| 顶点权重 | $h_\alpha = \frac{\alpha(\alpha - 2e_0)}{4}$ | (15.3) |
| 网格 → 动量 | $\alpha_{r,s} = \frac{(1-r)}{2}\alpha_- + \frac{(1-s)}{2}\alpha_+$ | (15.4) |

## A.11 有限尺寸与边界（第 16 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 圆柱能量谱 | $E_i(L) = fL - \frac{\pi c}{6L} + \frac{2\pi}{L}(h + \bar h + n + \bar n)$ | (16.1) |
| 边界条件 | $T_{zz} = T_{\bar z\bar z}$（Im z = 0）；单套 Virasoro | (16.2) |
| Cardy 条件 | $Z_{\text{annulus}} = \sum_i N_{ab}^{\ i}\chi_i$ | (16.3) |
| Kondo 配平方 | $\lambda_c = 2/3$；$\vec{\mathcal T}_n = \vec J_n + \vec S$ 同代数 | (16.7) |
| 杂质熵 | $g(s,k) = \frac{\sin[\pi(2s+1)/(2+k)]}{\sin[\pi/(2+k)]}$（过屏蔽非整数） | (16.9) |
| SLE 生成元 | $\frac{d}{dt} \sim -L_{-2} + \frac{\kappa}{4}L_{-1}^2$ | (16.14) |
| 渗流参数 | $c = 0$，$h_{1,2} = 0$（边界条件改变算符 $\phi_{1,2}$） | (16.15) |
| 渗流 BPZ 方程 | $x(1-x)F''(x) + \frac{2}{3}(1-2x)F'(x) = 0$ | (16.17) |
| **Cardy 交连概率** | $\pi_h(x) = \frac{3\,\Gamma(2/3)}{\Gamma(1/3)^2}\,x^{1/3}\,{}_2F_1\!\left(\frac13,\frac23;\frac43;x\right)$ | (16.18) |

## A.12 纠缠熵（第 17 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| **纠缠熵（平面）** | $S_A = \frac{c}{3}\ln\frac{\ell}{a}$ | (17.11) |
| 扭曲场权重 | $d_n = \frac{c}{12}(n - \frac{1}{n})$ | (17.8) |
| 有限温度 | $S_A = \frac{c}{3}\log\left(\frac{\beta}{\pi a}\sinh\frac{\pi\ell}{\beta}\right)$ | (17.12) |
| 有限尺寸 | $S_A = \frac{c}{3}\log\left(\frac{L}{\pi a}\sin\frac{\pi\ell}{L}\right)$ | (17.13) |
| 边界 | $S_A = \frac{c}{6}\log\frac{2\ell}{a}$（$\log g$ 修正） | (17.14) |
| 全局淬火 | $S_A(t) \sim \frac{\pi ct}{6\tau_0}$（$t<\ell/2$）；饱和 $\frac{\pi c\ell}{12\tau_0}$ | (17.22) |
| 局域淬火 | $S_A(t\gg\epsilon) = \frac{c}{3}\log\frac{t}{a} + k_0$ | (17.24) |
| 拓扑纠缠熵 | $S = \alpha L - \ln\mathcal D$，$\mathcal D = \sqrt{\sum_a d_a^2}$ | (22.2) |

## A.13 共形 bootstrap（第 18 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 交叉方程 | $\sum_{\mathcal O}\lambda_{\sigma\sigma\mathcal O}^2 F_{\Delta_{\mathcal O},\ell_{\mathcal O}}^{\Delta_\sigma}(z,\bar z) = 0$ | (18.2) |
| Casimir 本征值 | $C_{\Delta,\ell} = \Delta(\Delta-d) + \ell(\ell+d-2)$ | (18.4) |
| 径向坐标 | $\rho = \frac{z}{(1+\sqrt{1-z})^2}$（$r_* = 3-2\sqrt2 \approx 0.17$） | (18.8) |
| 幺正性下界 | $\Delta \geq \frac{d-2}{2}$（s=0）；$\Delta \geq \ell+d-2$（s≥1） | §5.5 |
| **3D Ising** | $\Delta_\sigma = 0.5181489(10)$，$\Delta_\epsilon = 1.412625(10)$；η≈0.03630，ν≈0.62997 | §18.5 |

## A.14 非平衡 CFT（第 19 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 稳态密度矩阵 | $\rho_{sta} = \mathfrak n(e^{-\frac12(\beta_l+\beta_r)H - \frac12(\beta_l-\beta_r)P})$（boosted Gibbs） | (19.5) |
| 能量流 | $\langle j\rangle_{sta} = \frac{c\pi}{12\hbar}k_B^2(T_l^2 - T_r^2)$ | (19.6) |
| SCGF | $F(\lambda) = \frac{c\pi}{12}\left[\frac{\lambda}{\beta_l(\beta_l-\lambda)} - \frac{\lambda}{\beta_r(\beta_r+\lambda)}\right]$ | (19.7) |
| 电荷流 | $\langle j^q\rangle_{sta} = \pi(\mu_l - \mu_r)$（BD 归一化） | (19.9) |

## A.15 全息（第 20 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| GKPW | $Z_{\rm QFT}[\{h_i\}] = Z_{\rm Grav.}[\{h_i\}] \simeq e^{iS_{\rm on-shell}}$ | (20.1) |
| 维度-质量 | $\Delta(\Delta-d-1) = (mL)^2$；源↔$\phi_{(0)}$，VEV↔$\phi_{(1)}$ | (20.3) |
| RT 公式 | $S_E = A_\Gamma/4G_N$ | (20.5) |
| 中心荷-引力 | $c = 3L/2G_N$（AdS₃/CFT₂） | (20.6) |
| Brown-Henneaux | $c = 3\ell/2G$（BTZ） | (20.15) |
| 有效中心荷 | $c_{\rm eff} = c - 24\Delta_0$（L₀ 平移不变） | (20.16) |
| BTZ 熵匹配 | $S = 2\pi\sqrt{\frac{cL^+}{6}} + 2\pi\sqrt{\frac{cL^-}{6}} = \frac{2\pi r_+}{4G}$ | (20.17) |
| dc 电导 | $\sigma \sim T^{(d-2)/z}$；η/s = 1/4π | (20.10)(20.11) |
| BF 界 | $m^2L_{\rm IR}^2 < -D_{\rm eff}^2/4$ ⟹ 不稳定性 | (20.12) |

## A.16 扩展对称性（第 21 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| W₃ 结构常数 | $\beta = 16/(22+5c)$；$\Lambda = (TT) - \frac{3}{10}\partial^2T$ | (21.1)(21.2) |
| W₃ 最小模型 | $c(p,p') = 2(1 - 12(p-p')^2/pp')$ | §21.1.4 |
| 对数关联 | $\langle\Phi\Phi\rangle = \frac{C - 2B\log(z-w)}{(z-w)^{2h}}$ | (21.4) |
| 渗流 Cardy 公式 | $Pr = \frac{\Gamma(2/3)}{\Gamma(1/3)\Gamma(4/3)}\eta^{1/3}{}_2F_1(\frac13,\frac23;\frac43;\eta)$ | (21.5) |
| 对数耦合 | $\beta_{1,4} = -1/2$，$\beta_{1,5} = -5/18$，$\beta_{3,1} = 10/27$ | (21.9) |

## A.17 拓扑序衔接（第 22 章）

| 内容 | 公式 | 编号 |
|------|------|------|
| 热霍尔电导 | $\kappa_H = \frac{\pi^2 k_B^2}{3h}\,c\,T$ | (22.1) |
| Ising 范畴 | {1, σ, ψ}：σ×σ = 1+ψ，σ×ψ = σ，ψ×ψ = 1 | §22.3.3 |
| Z₂ 范畴（toric code） | {1, e, m, f}：Z₂×Z₂ 群范畴，$\mathcal D = 2$ | §22.3.3 |

---

*本速查表与《共形场论-相变方向学习内容清单.md》§四对应；公式出处见各章正文与参考文献。*
