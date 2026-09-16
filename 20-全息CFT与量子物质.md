# 20 全息 CFT 与量子物质

> 本章介绍 CFT 在现代凝聚态理论中最雄心勃勃的应用：**AdS/CFT 对偶（全息原理）**。内容：全息字典（GKPW）→ 全息纠缠熵（Ryu-Takayanagi）→ 量子临界输运 → BTZ 黑洞与 Cardy 计数 → 全息量子相变。主要依据：Hartnoll-Lucas-Sachdev（HLS）[1]、Harlow TASI 讲义 [2]、Carlip BTZ 综述 [3]、Compère Kerr/CFT 综述 [4]。

## 20.1 全息字典 [1, §1.6；2, §2]

### 20.1.1 对应关系的陈述

【对偶】（Maldacena 1997 [5]）强耦合 $d+1$ 维 CFT ⟺ 渐近 AdS$_{d+2}$ 时空中的量子引力。经典表述（GKPW 公式 [6, 7]）[1, Eq. (19)]

$$
Z_{\rm QFT}[\{h_i\}] = Z_{\rm Grav.}[\{h_i\}] \simeq e^{iS_{\rm on-shell}[\phi_i \to h_i]} , \tag{20.1}
$$

即边界 CFT 的生成泛函 = 体引力以 $h_i$ 为边界条件的作用量。**算子-场对应** [1, §1.6.2]：

$$
\text{体场 } \phi_i \quad \longleftrightarrow \quad \text{边界算符 } \mathcal O_i , \tag{20.2}
$$

$$
\Delta(\Delta - d - 1) = (mL)^2 , \qquad \phi(r\to 0) = \phi_{(0)} r^{d+1-\Delta} + \phi_{(1)} r^{\Delta} , \tag{20.3}
$$

**源 ↔ $\phi_{(0)}$，VEV ↔ $\phi_{(1)}$**（(20.3) 中前导项是源、次导项给 $\langle\mathcal O\rangle$）[1, Eq. (29)(36)]。推迟 Green 函数 [1, Eq. (38)]

$$
G_{\mathcal O\mathcal O}^{\rm R}(\omega,k) \propto \frac{\phi_{(1)}}{\phi_{(0)}} . \tag{20.4}
$$

### 20.1.2 标准例子

| 体（AdS） | 边界（CFT） |
|-----------|------------|
| 度规 $g_{ab}$ | 能动张量 $T_{\mu\nu}$ |
| 规范场 $A_a$ | 守恒流 $J_\mu$ |
| 标量场 $\phi$（质量 m） | 标量算符 $\mathcal O$（维数 Δ，满足 (20.3)） |
| 黑洞（温度 T） | 热态 $\rho_{\rm thermal}$ |

[1, §1.6；2, §2.2–2.3]

## 20.2 全息纠缠熵：Ryu-Takayanagi 公式 [1, §1.8；2, §5]

【定理】（Ryu-Takayanagi 2006 [8]）边界子区域 A 的纠缠熵 = 体中以 $\partial A$ 为边界的**极值面**面积 [1, Eq. (56)]

$$
S_E = \frac{A_\Gamma}{4G_N} , \qquad \Gamma:\ \partial\Gamma = \partial A ,\ \text{Area}(\Gamma) = \text{极值} . \tag{20.5}
$$

对球区域（半径 R）[1, Eq. (59)–(62)]：面积律 $S_E \sim \frac{L^d}{G_N}\left(\frac{R}{\epsilon}\right)^{d-1}$。**对 AdS₃/CFT₂**（$c = 3L/2G_N$，Brown-Henneaux [9]）[1, Eq. (64)(65)]

$$
S = \frac{c}{3}\log\frac{R}{\epsilon} , \tag{20.6}
$$

——与第 17 章 CFT 直接计算 (17.11) **完全一致**（$c = 3L/2G_N$）。这是全息原理最有力的非平庸检验之一。时间依赖版本：HRT 公式（Hubeny-Rangamani-Takayanagi 2007 [10]）；量子修正（Faulkner-Lewkowycz-Maldacena 2013 [11]）。Harlow 讲义 [2, §5] 从**量子纠错**角度推导了 RT 公式：子区域对偶 ⟺ 量子 RT ⟺ JLMS 相对熵等式（定理 5.2）。

## 20.3 量子临界输运 [1, §3]

### 20.3.1 问题与标准方法局限

量子临界点处输运（电导、热导）是凝聚态的核心问题：准粒子方法失效（无准粒子）、QMC 有符号问题 [1, §3.2]。全息方法用**准正态模取代准粒子** [1, §3.5]。

### 20.3.2 谱函数与 infalling 边界条件 [1, §3.3]

边界 Green 函数由体波动方程 + 视界处**infalling 边界条件**决定 [1, Eq. (162)]

$$
\phi_{\rm infalling} = (r_+ - r)^{-i\omega/(4\pi T)} = e^{-i\omega(t + \frac{1}{4\pi T}\log(r_+-r))} , \tag{20.7}
$$

对应因果（推迟）Green 函数 [1, Eq. (158)]

$$
G^{\rm R}_{\mathcal O_A\mathcal O_B}(\omega,k) = (2\Delta - D_{\rm eff})\,\frac{\delta\phi_{A(1)}}{\delta\phi_{B(0)}} . \tag{20.8}
$$

谱权重的一般标度 [1, Eq. (170)]

$$
\chi''(\omega) \sim \begin{cases} \omega^{2\Delta/z} & \omega \gg T \\ T^{2\Delta/z} & \omega \ll T \end{cases} . \tag{20.9}
$$

### 20.3.3 dc 电导与 η/s [1, §3.4]

**dc 电导由视界几何给出** [1, Eq. (192)(193)]

$$
\sigma = \frac{L^{d-2}}{e^2}\,r_+^{2-d} \sim T^{(d-2)/z} , \tag{20.10}
$$

（d=2 时空维数时电导为常数 $\sigma = 1/e^2$——**量子临界电导的普适值** [1, Eq. (206)]）。粘滞系数-熵密度比（KSS 界 [12]）[1, Eq. (194)]

$$
\frac{\eta}{s} = \frac{1}{4\pi} . \tag{20.11}
$$

### 20.3.4 扩散与 Einstein 关系 [1, §3.4.3]

扩散模 $\omega = -iDk^2$，$D = \frac{r_+^{2-z}}{d-z}$（(199)）；Einstein 关系 $\sigma = \chi D$（χ 见 (201)；σ = χD 由 (192)(199)(201) 联立给出）。**量子临界动力学**：$T$ 标度 $D \sim 1/T$（d=2 时空 CFT3 情形，$\chi = \mathcal C_\chi T$）[1, Eq. (143)]。

## 20.4 全息量子相变与可压缩物质 [1, §2、§4、§6]

### 20.4.1 尺度不变几何 [1, §2.2]

- **Lifshitz 几何**（动态临界指数 $z > 1$）[1, Eq. (93)]：$ds^2 = L^2\left(-\frac{dt^2}{r^{2z}} + \frac{d\vec x_d^2 + dr^2}{r^2}\right)$——对应 $z$ 标度量子临界；
- **超尺度破坏**（hyperscaling violation θ）[1, Eq. (106)]：熵密度 $s \sim T^{(d-\theta)/z}$ [1, Eq. (122)]——与凝聚态量子临界标度（Sachdev [13]）对应；
- **AdS₂×ℝᵈ（z = ∞ 半局部临界）**[1, Eq. (267)–(272)]：掺杂量子临界、非零温熵密度、谱权重 $\rho(k) \sim T^{2\nu_k - 1}$ [1, Eq. (309)]。

### 20.4.2 全息超导与量子相变 [1, §6]

**BF 界与不稳定性**（Breitenlohner-Freedman [14]）[1, Eq. (627)]

$$
m^2 L_{\rm IR}^2 < -\frac{D_{\rm eff}^2}{4} \quad \Longrightarrow \quad \text{IR 不稳定} . \tag{20.12}
$$

带电标量的有效质量被化学势压低 [1, Eq. (629)]

$$
m_{\rm eff}^2 = m^2 - q^2|g^{tt}|A_t A_t < m^2 \quad \Longrightarrow \quad \text{超导不稳定性} , \tag{20.13}
$$

⟹ 全息超导相变（Gubser 2008 [15]；Hartnoll-Herzog-Horowitz 2008 [16]）：$T_c \sim \mu$，凝聚相出现 δ-函数电导 + FGT 求和规则 [1, Eq. (640)–(646)]

$$
\int_{0^+}^\infty d\omega\,{\rm Re}(\sigma_N - \sigma_s) = \frac{\mathcal D}{2} . \tag{20.14}
$$

### 20.4.3 无准粒子金属（strange metal）[1, §1.2、§5]

- 全息金属输运（流体力学/记忆矩阵框架）[1, §5.4–5.6]：Drude 电导 $\sigma(\omega) = \frac{\rho^2}{\mathcal M(\tau_{\rm imp}^{-1} - i\omega)}$（(512)）+ 不相干电导 $\sigma_q$（(518)）；
- **SYK 模型**（Sachdev-Ye [17]；Kitaev [18]）：全息的零维/一维实现，$G(z) = A/\sqrt z$，混沌界 $\tau_L \geq \frac{1}{2\pi}\frac{\hbar}{k_BT}$（MSS 界 [19]），扩散-混沌关系 $D_2 = \frac{v_B^2}{2\pi T}$ [1, Eq. (626)]。

## 20.5 BTZ 黑洞与 Cardy 态计数（Carlip [3]）

### 20.5.1 BTZ 黑洞与 Brown-Henneaux 中心荷 [3, §1.2、§3.1]

(2+1) 维 AdS 引力 = Chern-Simons 理论（Achúcarro-Townsend [20]、Witten [21]）[3, Eq. (1.1.1)–(1.1.5)]；BTZ 黑洞（Bañados-Teitelboim-Zanelli [22]）[3, Eq. (1.2.1)–(1.2.10)]，熵 $S = \frac{2\pi r_+}{4\hbar G}$。

【定理】（Brown-Henneaux 1986 [9]）渐近 AdS₃ 的微分同胚生成 **Virasoro 代数**，中心荷 [3, Eq. (3.1.5)(3.1.6)]

$$
c = \frac{3\ell}{2G} . \tag{20.15}
$$

### 20.5.2 Cardy 公式与黑洞熵 [3, §3.2]

【定理】（Strominger 1998 [23]）用 Cardy 态密度公式（第 4 章 (4.12)）[3, Eq. (3.2.1)–(3.2.2)]

$$
\rho(\Delta) \approx \exp\left\{2\pi\sqrt{\frac{c_{\rm eff}\Delta}{6}}\right\} \rho(\Delta_0) , \qquad c_{\rm eff} = c - 24\Delta_0 , \tag{20.16}
$$

对左右扇区求和，BTZ 熵被**精确复现** [3, Eq. (3.2.8)]

$$
S = \ln\rho(\Delta^+) + \ln\rho(\Delta^-) = 2\pi\left(\sqrt{\frac{cL^+}{6}} + \sqrt{\frac{cL^-}{6}}\right) = \frac{2\pi r_+}{4G} . \tag{20.17}
$$

**要点**：① 中心荷是经典量（Brown-Henneaux）；② **有效中心荷 $c_{\rm eff} = c - 24\Delta_0$ 在 L₀ 平移下不变**（变形代数 $c \mapsto c + 12k\alpha^2$、$\Delta_0 \mapsto \Delta_0 + \frac{k}{2}\alpha^2$）[3, Eq. (3.3.7)–(3.3.9)]——态密度是物理不变量；③ Chern-Simons → WZW → Liouville 约化链给出 CFT 的微观构造 [3, §4]，Liouville 中心荷 $c = 6k = 3\ell/2G$ 与 (20.15) 一致 [3, Eq. (4.2.8)]。

### 20.5.3 Kerr/CFT（延伸）[4]

极端 Kerr 黑洞的近视界几何有 SL(2,R)×U(1) 对称性 [4, Eq. (24)(28)]；渐近对称代数给 Virasoro，**中心荷 $c_J = 12J$** [4, Eq. (148)]；手征 Cardy 公式精确匹配熵 $S = 2\pi J$ [4, Eq. (160)]——"无 AdS 边界也能用 CFT 计数"的极限例子。近极端散射的 greybody 因子被 CFT 两点函数精确复现 [4, §5]。

## 20.6 体-边界对应与量子纠错（Harlow [2]）

- **HKLL 体重构** [2, Eq. (3.10)]：$\phi(x) = \int dX\,K(x;X)\mathcal O(X)$——边界算符"涂抹"重构体场；
- **纠缠楔与子区域对偶** [2, §5]：体区域可被边界子区域 R 重构 ⟺ 位于纠缠楔 W[R] 内；
- **量子纠错** [2, §4]：全息编码 = 张量网络（HaPPY 码 [24]）、黑洞视界 = 纠错失效；代数表述：子区域对偶 ⟺ 量子 RT ⟺ JLMS [2, 定理 5.2]。

## 20.7 小 结

1. GKPW 字典 (20.1)–(20.4)：体场 ↔ 边界算符，源 ↔ VEV [1, §1.6]。
2. RT 公式 (20.5)：全息纠缠熵与 CFT 结果 (17.11) 一致（$c = 3L/2G_N$）[8, 9]。
3. 量子临界输运：infalling 边界条件 (20.7)、dc 电导 (20.10)、η/s = 1/4π [1, §3]。
4. 全息相变：BF 界 (20.12)、全息超导 (20.13)、FGT 求和规则 (20.14) [1, §6]。
5. BTZ：Brown-Henneaux c = 3ℓ/2G (20.15) + Cardy (20.16) = 黑洞熵 (20.17) [3, §3]。
6. 量子纠错：子区域对偶 ⟺ 量子 RT ⟺ JLMS [2, §5]。

## 参考文献（第 20 章）

[1] S. A. Hartnoll, A. Lucas and S. Sachdev, "Holographic quantum matter", arXiv:1612.07324 (2016)。
[2] D. Harlow, "TASI Lectures on the Emergence of the Bulk in AdS/CFT", arXiv:1802.01040 (2018)。
[3] S. Carlip, "Conformal field theory, (2+1)-dimensional gravity, and the BTZ black hole", *Class. Quant. Grav.* 22, R85 (2005)。
[4] G. Compère, "The Kerr/CFT correspondence and its extensions", *Living Rev. Rel.* 15, 11 (2012)。
[5] J. Maldacena, "The large-N limit of superconformal field theories and supergravity", *Adv. Theor. Math. Phys.* 2, 231 (1998)。
[6] S. S. Gubser, I. R. Klebanov and A. M. Polyakov, "Gauge theory correlators from non-critical string theory", *Phys. Lett.* B428, 105 (1998)。
[7] E. Witten, "Anti-de Sitter space and holography", *Adv. Theor. Math. Phys.* 2, 253 (1998)。
[8] S. Ryu and T. Takayanagi, "Holographic derivation of entanglement entropy from AdS/CFT", *Phys. Rev. Lett.* 96, 181602 (2006)。
[9] J. D. Brown and M. Henneaux, "Central charges in the canonical realization of asymptotic symmetries", *Commun. Math. Phys.* 104, 207 (1986)。
[10] V. E. Hubeny, M. Rangamani and T. Takayanagi, "A covariant holographic entanglement entropy proposal", *JHEP* 07 (2007) 062。
[11] T. Faulkner, A. Lewkowycz and J. Maldacena, "Quantum corrections to holographic entanglement entropy", *JHEP* 11 (2013) 074。
[12] P. Kovtun, D. T. Son and A. O. Starinets, "Viscosity in strongly interacting quantum field theories from black hole physics", *Phys. Rev. Lett.* 94, 111601 (2005)。
[13] S. Sachdev, *Quantum Phase Transitions*, 2nd ed. (Cambridge Univ. Press, 2011)。
[14] P. Breitenlohner and D. Z. Freedman, "Stability in gauged extended supergravity", *Ann. Phys.* 144, 249 (1982)。
[15] S. S. Gubser, "Breaking an Abelian gauge symmetry near a black hole horizon", *Phys. Rev.* D78, 065034 (2008)。
[16] S. A. Hartnoll, C. P. Herzog and G. T. Horowitz, "Building a holographic superconductor", *Phys. Rev. Lett.* 101, 031601 (2008)。
[17] S. Sachdev and J. Ye, "Gapless spin-fluid ground state in a random quantum Heisenberg magnet", *Phys. Rev. Lett.* 70, 3339 (1993)。
[18] A. Kitaev, "A simple model of quantum holography", KITP talk (2015)。
[19] J. Maldacena, S. H. Shenker and D. Stanford, "A bound on chaos", *JHEP* 08 (2016) 106。
[20] A. Achúcarro and P. K. Townsend, "A Chern-Simons action for three-dimensional anti-de Sitter supergravity theories", *Phys. Lett.* B180, 89 (1986)。
[21] E. Witten, "(2+1)-dimensional gravity as an exactly soluble system", *Nucl. Phys.* B311, 46 (1988)。
[22] M. Bañados, C. Teitelboim and J. Zanelli, "The black hole in three-dimensional spacetime gravity", *Phys. Rev. Lett.* 69, 1849 (1992)。
[23] A. Strominger, "Black hole entropy from near-horizon microstates", *JHEP* 02 (1998) 009。
[24] F. Pastawski, B. Yoshida, D. Harlow and J. Preskill, "Holographic quantum error-correcting codes: toy models for the bulk/boundary correspondence", *JHEP* 06 (2015) 149。

## 练习与检验

20.1 验证维度-质量关系 (20.3)：在 Poincaré 坐标下解标量方程 $\nabla^2\phi = m^2\phi$，代入 $\phi \sim r^{d+1-\Delta}$ 得到 $\Delta(\Delta-d-1) = (mL)^2$（对照 HLS [1, Eq. (27)–(29)]）。
20.2 复述 RT 公式 (20.5) 对 CFT₂ 的验证：计算 AdS₃ 中球区域的极值面面积，恢复 $S = \frac{c}{3}\ln\frac{R}{\epsilon}$（$c = 3L/2G_N$）[1, Eq. (64)(65)]。
20.3 推导 infalling 边界条件 (20.7)：在视界附近解波动方程，选因果分支（对照 HLS [1, Eq. (161)–(163)]）。
20.4 复述 BTZ 熵的 Cardy 匹配：从 (20.15)(20.16) 到 (20.17)，写清每一步（对照 Carlip [3, §3.2]）。
20.5 验证"有效中心荷不变性"：对变形代数 (3.3.7)–(3.3.9) 计算 $c_{\rm eff} = c - 24\Delta_0$，证明其在 $\alpha$ 变形下不变 [3, §3.3]。
20.6 阅读 Harlow [2, §5]：复述量子 RT 公式与 JLMS 相对熵等式的等价性（定理 5.2 的三个条件）——理解"子区域对偶"的精确含义。
20.7 思考：全息纠缠熵 (20.6) 与第 17 章 CFT 纠缠熵 (17.11) 的一致性为什么重要？如果两者矛盾，对 AdS/CFT 意味着什么？
