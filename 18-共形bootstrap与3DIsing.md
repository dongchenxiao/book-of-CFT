# 18 共形 bootstrap 与 3D Ising

> 本章是全书的"现代核心章"：把共形对称性 + 幺正性 + OPE 结合性提升为**数值求解 3D 临界理论的第一性原理方法**。路线：CFT 数据与交叉对称性 → 共形块（Casimir 方程、Dolan-Osborn、径向展开）→ 数值方法（线性规划、半定规划 SDPB）→ **3D Ising 的 kink → island → 精确谱**。主要依据：Poland-Rychkov-Vichi 综述（RMP 2019）[1]、Simmons-Duffin TASI 讲义 [2]、Rychkov EPFL [3]，原始文献 Rattazzi-Rychkov-Tonni-Vichi 2008 [4]、El-Showk et al. 2012 [5]、Kos-Poland-Simmons-Duffin 2014 [6]、Simmons-Duffin 2017 [7]。

## 18.1 Bootstrap 思想：从 2D 到高维

### 18.1.1 历史

- **2D 成功**：BPZ 1984 [8] 用无穷维 Virasoro 对称精确解最小模型——"解析 bootstrap"（第 6–8 章全部内容）。
- **高维构想**：Polyakov 1974 [9] 与 Ferrara-Grillo-Gatto 1973 [10] 提出"无拉氏量"地自洽确定理论；因技术不足沉寂。
- **复兴**：Rattazzi-Rychkov-Tonni-Vichi 2008 [4] 首次给出非平凡的数值界；此后 El-Showk et al. [5]、Kos et al. [6] 把 3D Ising 推进到 10⁻⁷ 精度 [1, §I]。

### 18.1.2 普适性与微观输入 [1, §II.A；2, §1.2]

bootstrap 的哲学：**任何临界普适类 = RG 固定点 = 一个 CFT**。CFT 由"CFT 数据"完全确定 [1, §II、§III.B–C；2, §4.3]：

- **谱**：初级场集合 $\{\Delta_i, \ell_i\}$（标度维数 + 自旋）；
- **结构常数**：三点函数系数 $\lambda_{ijk}$。

微观输入极少：仅需全局对称群（如 Z₂、O(N)）+ 幺正性 + 少量算符信息（如"只有一个相关奇算符 σ"）[1, §II.A]。

## 18.2 交叉对称性 [1, §III.I；2, §10.2]

### 18.2.1 相同标量四点函数

对全同标量 σ（维数 $\Delta_\sigma$），四点函数按 s 道 OPE 展开 [1, Eq. (40)(43)]

$$
\langle\sigma\sigma\sigma\sigma\rangle = \frac{1}{(z\bar z)^{\Delta_\sigma}}\sum_{\mathcal O}\lambda_{\sigma\sigma\mathcal O}^2\,g_{\Delta_{\mathcal O},\ell_{\mathcal O}}(z,\bar z) , \tag{18.1}
$$

其中 $u = z\bar z$、$v = (1-z)(1-\bar z)$ 为交叉比 [1, Eq. (31)]。**交叉对称性**（t 道与 s 道一致）给出 [1, Eq. (94)(95)；2, Eq. (188)]

$$
\boxed{\;\sum_{\mathcal O}\lambda_{\sigma\sigma\mathcal O}^2\,F_{\Delta_{\mathcal O},\ell_{\mathcal O}}^{\Delta_\sigma}(z,\bar z) = 0\;} \tag{18.2}
$$

$$
F_{\Delta,\ell}^{\Delta_\sigma}(z,\bar z) \equiv \big((1-z)(1-\bar z)\big)^{\Delta_\sigma}g_{\Delta,\ell}(z,\bar z) - (z\bar z)^{\Delta_\sigma}g_{\Delta,\ell}(1-z,1-\bar z) . \tag{18.3}
$$

【解读】(18.2) 是**正系数向量和为零**：$\lambda^2 \geq 0$（实性，来自反射正性 [1, Eq. (37)]），而 $F$ 只依赖假设的谱——这是数值方法的起点 [2, §10.4]。

## 18.3 共形块 [1, §III.F；2, §9]

### 18.3.1 定义与 Casimir 方程

共形块 $g_{\Delta,\ell}$ 是单通道（中间态为 $[\Delta,\ell]$ 族）的贡献，由共形对称性完全确定（与理论无关）[1, §III.F]。

【定理】（Casimir 方程）[1, Eq. (49)–(51)；2, Eq. (159)(164)(165)]

$$
\mathcal D\,g_{\Delta,\ell} = C_{\Delta,\ell}\,g_{\Delta,\ell} , \qquad C_{\Delta,\ell} = \Delta(\Delta-d) + \ell(\ell+d-2) , \tag{18.4}
$$

其中 $\mathcal D$ 是二阶微分算子（$\mathcal D = \mathcal D_z + \mathcal D_{\bar z} + \cdots$）。$C_{\Delta,\ell}$ 是 Casimir 本征值（$SO(d+1,1)$ 的第二 Casimir）。

### 18.3.2 Dolan-Osborn 显式解 [1, Eq. (55)–(58)；2, Eq. (166)–(168)]

定义超几何函数

$$
k_\beta(x) = x^{\beta/2}\,{}_2F_1\!\left(\frac{\beta-\Delta_{12}}2,\frac{\beta+\Delta_{34}}2;\beta;x\right) , \tag{18.5}
$$

则 d=2 与 d=4 的块有闭式 [1, Eq. (57)(58)]：

$$
d{=}2:\quad g_{\Delta,\ell} = \frac{1}{(-2)^\ell(1+\delta_{\ell0})}\big[k_{\Delta+\ell}(z)k_{\Delta-\ell}(\bar z) + (z\leftrightarrow\bar z)\big] , \tag{18.6}
$$

$$
d{=}4:\quad g_{\Delta,\ell} = \frac{1}{(-2)^\ell}\frac{z\bar z}{z-\bar z}\big[k_{\Delta+\ell}(z)k_{\Delta-\ell-2}(\bar z) - (z\leftrightarrow\bar z)\big] . \tag{18.7}
$$

奇数维（如 d=3）无闭式，用递推（见下）。

### 18.3.3 径向展开与数值计算 [1, §III.F.2–5；2, §9.4]

在交叉点 $z = \bar z = 1/2$ 附近做 Taylor 展开是数值方法的关键。**径向坐标**（Hogervorst-Rychkov [11]）

$$
\rho = \frac{z}{(1+\sqrt{1-z})^2} , \quad z = \frac{4\rho}{(1+\rho)^2} , \tag{18.8}
$$

把收敛域变为 $|\rho| < 1$（去掉割线 $(1,+\infty)$），且 $z=\bar z=1/2$ 对应 $r_* = 3-2\sqrt2 \approx 0.17$ [1, §III.F.5]。块展开

$$
g_{\Delta,\ell}(u,v) = r^{\Delta}\sum_{m=0}^\infty r^m \sum_j w(m,j)\,\text{Geg}_j(\eta) , \tag{18.9}
$$

系数 $w(m,j)$ 由递推计算：**Casimir 递推** [1, Eq. (63)] 或**极点递推**（把 g 视为 Δ 的亚纯函数，极点 $\Delta = \Delta_A^*$ 处的残差是另一块的倍数）[1, Eq. (64)–(69)]。极点递推给出**有理逼近**（SDP 的关键）[1, Eq. (71)(72)]

$$
\partial_r^m\partial_\eta^n g_{\Delta,\ell}(r_*,\eta_*) = (4r_*)^{\Delta}\frac{P_N^{mn}(\Delta)}{Q_N(\Delta)} + \mathcal O(r_*^{N-m}) , \tag{18.10}
$$

且幺正理论中 $Q_N > 0$（极点在幺正界之下）[1, §III.F.5]。软件：SDPB [12]、PyCFTBoot、JuliBoots。

## 18.4 数值方法 [1, §IV；2, §10.4–10.7]

### 18.4.1 线性规划（Rattazzi-Rychkov-Tonni-Vichi [4]）

在 $z=\bar z=1/2$ 对 (18.2) 求导数，得到向量方程 [1, Eq. (98)–(101)]

$$
0 = \sum_{\mathcal O}\lambda_{\sigma\sigma\mathcal O}^2\,\vec F_{\Delta_{\mathcal O},\ell_{\mathcal O}}^{\Delta_\sigma} , \tag{18.11}
$$

【算法】（分离平面）若存在泛函 $\vec\alpha$ 使得 $\vec\alpha\cdot\vec F_{\mathcal O^*} > 0$（对假设的算子）且 $\vec\alpha\cdot\vec F_{\Delta,\ell} \geq 0$（对所有允许的算子），则假设的谱被排除 [2, §10.4；1, §IV.A]。由此得到**上界曲线** $\Delta_{\max}(\Delta_\sigma)$。

### 18.4.2 半定规划（SDP）[1, §IV.B]

混合关联子系统 $\{\langle\sigma\sigma\sigma\sigma\rangle, \langle\sigma\sigma\epsilon\epsilon\rangle, \langle\epsilon\epsilon\epsilon\epsilon\rangle\}$ [1, Eq. (103)–(105)]：OPE 系数对 $(\lambda_{\sigma\sigma\mathcal O}, \lambda_{\epsilon\epsilon\mathcal O})$ 二次型出现 ⟹ 半正定矩阵约束

$$
\vec\alpha\cdot\vec V_{\Delta,\ell} \succeq 0 \quad (2\times2 \text{ 或 } N\times N) . \tag{18.12}
$$

用 Hilbert 的 SOS 定理把有理函数化为多项式（$P(x) = a(x) + xb(x)$）[1, Eq. (106)–(113)]，交给 **SDPB** 求解器 [12]。2D 的验证：只用全局共形对称 + 幺正性，$\Lambda=28$ 时给 $\Delta_\epsilon \leq 1.0000005$（距精确值 1 仅 5×10⁻⁷）——完全没有使用 Virasoro 对称！[2, §10.7]

## 18.5 3D Ising 的结果

### 18.5.1 Kink → Island → 精确谱（三阶段叙事）

**阶段 1（kink，2012）**：单关联子 $\langle\sigma\sigma\sigma\sigma\rangle$ 的上界在 $(\Delta_\sigma, \Delta_\epsilon) \approx (0.518, 1.413)$ 出现 kink——即 3D Ising（El-Showk et al. [5]）[2, §10.8]。

**阶段 2（island，2014）**：混合关联子系统 + 假设"σ、ε 是仅有的相关标量"（$\Delta_{\sigma'}, \Delta_{\epsilon'} \geq 3$）⟹ 允许区缩成**岛**（Kos-Poland-Simmons-Duffin [6]）[1, §V.B.2]。

**阶段 3（精确谱，2016–2017）**：扫描 $\lambda_{\epsilon\epsilon\epsilon}/\lambda_{\sigma\sigma\epsilon}$ + 极值泛函谱提取 ⟹ 10⁻⁷ 精度（Kos et al. 2016 [13]；Simmons-Duffin 2017 [7]）。

定义应力张量结构常数比（归一化后度量"自由 vs 相互作用"的程度，PRV [1, Eq. (123)]）：

$$
\frac{C_T^{\rm Ising}}{C_T^{\rm free}} = 0.9465389(12) , \tag{18.13}
$$

### 18.5.2 数值结果（必背）[1, Table II；7]

| 量 | 数值 | 来源 |
|----|------|------|
| $\Delta_\sigma$ | 0.5181489(10) | Simmons-Duffin 2017 [7] |
| $\Delta_\epsilon$ | 1.412625(10) | 同上 |
| $\Delta_{\epsilon'}$ | 3.82968(23) | 同上 |
| $C_T^{\rm Ising}/C_T^{\rm free}$ | 0.9465389(12) | 同上（(18.13)） |
| f_{σσϵ} | 1.0518537(41) | 同上 |

由标度关系得到临界指数 [1, §V.A]：

$$
\eta = 2\Delta_\sigma - 1 \approx 0.03630 , \qquad \nu = \frac{1}{3-\Delta_\epsilon} \approx 0.62997 . \tag{18.14}
$$

（对比第 7 章 2D Ising：$\eta = 1/4$、$\nu = 1$——两套精确指数。）

### 18.5.3 为什么 kink？为什么 island？[1, §V.B.4]

- kink = 两条解支相撞处，伴随谱的"最小性"（extreme functional 的零点给出谱）；
- island = 加入更多约束（混合关联子 + 间隙假设）后允许区收缩；
- 与蒙特卡洛/实验（铜氧化物临界、液气临界点）的吻合是 Polyakov 1970 猜想（临界涨落共形不变）的最强非微扰证据 [1, §V.B.2；2, §10.8]。

## 18.6 O(N) 模型与更多应用 [1, §V.C–V.E]

- **O(N) 模型**：φ×φ 中 singlet s 与无迹张量 t 的上界图出现 kink（Kos-Poland-Simmons-Duffin [14]），定位 Wilson-Fisher 固定点；岛由间隙假设 $\Delta_{s'}, \Delta_{\phi'} \geq 3$ 得到（Kos et al. 2015 [15]）。
- O(2)：$\Delta_\phi = 0.51926(32)$，$\Delta_s = 1.5117(25)$ [1, Table III]——对应 ⁴He 超流/易平面磁体/超流-绝缘体量子相变；
- O(3)：$\Delta_\phi = 0.51928(62)$，$\Delta_s = 1.5957(55)$——各向同性铁磁/耦合二聚体反铁磁；
- **deconfined criticality**：SO(5) 增强被排除（需 $\Delta_\Phi > 0.76$）[1, §V.E.4；16]；
- 费米子 CFT（GNY 模型、QED₃）；应力张量 bootstrap（$\langle TTTT\rangle$ 给出 conformal collider 界）[1, §V.D–V.F]。

## 18.7 解析 bootstrap 与推广 [1, §IX]

- **大自旋解析 bootstrap**：lightcone 极限 $z \to 0$ 下共形块对角化，交叉方程可解析求解（Fitzpatrick-Kaplan-Poland-Simmons-Duffin [17]；Komargodski-Zhiboedov [18]）——证明谱的渐近性、twist 轨迹；
- **Lorentzian inversion formula**（Caron-Huot [19]）：由 OPE 数据解析延拓到自旋复平面，极大简化谱提取；
- **模块化 bootstrap**（2D）：环面配分函数的模不变性给出谱的普适上界（Hellerman [20]；Qualls [21] 的讲义第 8 讲）；
- 边界 bootstrap（Liendo-Rastelli-van Rees [22]，PRV §V.B.6）、截断法（Gliozzi [23]，PRV §IV.E，非幺正也适用）。

## 18.8 小 结

1. **交叉对称性 (18.2)** = bootstrap 核心方程：正系数向量和为零 [1, §III.I]。
2. 共形块由 Casimir 方程 (18.4) 与 Dolan-Osborn (18.6)(18.7) 计算；径向坐标 (18.8) 保证数值收敛 [1, §III.F]。
3. 数值方法：线性规划 [4] → 半定规划 SDPB [12]；2D 验证到 5×10⁻⁷ [2, §10.7]。
4. **3D Ising**：$\Delta_\sigma = 0.5181489(10)$、$\Delta_\epsilon = 1.412625(10)$、$\eta \approx 0.0363$、$\nu \approx 0.62997$——非微扰第一性原理结果 [5, 6, 7, 13]。
5. O(N) 模型、deconfined criticality、解析 bootstrap 是现代前沿 [1, §V、§IX]。

## 参考文献（第 18 章）

[1] D. Poland, S. Rychkov and A. Vichi, "The conformal bootstrap: theory, numerical techniques, and applications", *Rev. Mod. Phys.* **91**, 015002 (2019), arXiv:1805.04405。
[2] D. Simmons-Duffin, "TASI Lectures on the Conformal Bootstrap", arXiv:1602.07982 (2016)。
[3] S. Rychkov, *EPFL Lectures on CFT in D≥3*, SpringerBriefs (2017), arXiv:1601.05000。
[4] R. Rattazzi, S. Rychkov, E. Tonni and A. Vichi, "Bounding scalar operator dimensions in 4D CFT", *JHEP* 12 (2008) 031。
[5] S. El-Showk, M. F. Paulos, D. Poland, S. Rychkov, D. Simmons-Duffin and A. Vichi, "Solving the 3D Ising model with the conformal bootstrap", *Phys. Rev.* D86, 025022 (2012)。
[6] F. Kos, D. Poland and D. Simmons-Duffin, "Bootstrapping mixed correlators in the 3D Ising model", *JHEP* 11 (2014) 109。
[7] D. Simmons-Duffin, "The lightcone bootstrap and the spectrum of the 3d Ising CFT", *JHEP* 03 (2017) 086, arXiv:1612.07982。
[8] A. A. Belavin, A. M. Polyakov and A. B. Zamolodchikov, "Infinite conformal symmetry in two-dimensional quantum field theory", *Nucl. Phys.* B241, 333 (1984)。
[9] A. M. Polyakov, "Nonhamiltonian approach to conformal quantum field theory", *Zh. Eksp. Teor. Fiz.* 66, 23 (1974)。
[10] S. Ferrara, A. F. Grillo and R. Gatto, "Tensor representations of conformal algebra and conformally covariant operator product expansion", *Ann. Phys.* 76, 161 (1973)。
[11] M. Hogervorst and S. Rychkov, "Radial coordinates for conformal blocks", *Phys. Rev.* D87, 106004 (2013)。
[12] D. Simmons-Duffin, "A semidefinite program solver for the conformal bootstrap", *JHEP* 06 (2015) 174。
[13] F. Kos, D. Poland, D. Simmons-Duffin and A. Vichi, "Precision islands in the Ising and O(N) models", *JHEP* 08 (2016) 036。
[14] F. Kos, D. Poland and D. Simmons-Duffin, "Bootstrapping the O(N) vector models", *JHEP* 06 (2014) 091。
[15] F. Kos, D. Poland, D. Simmons-Duffin and A. Vichi, "Bootstrapping the O(N) archipelago", *JHEP* 11 (2015) 106。
[16] Y. Nakayama and T. Ohtsuki, "Necessary condition for emergent symmetry from the conformal bootstrap", *Phys. Rev. Lett.* 117, 131601 (2016)。
[17] A. L. Fitzpatrick, J. Kaplan, D. Poland and D. Simmons-Duffin, "The analytic bootstrap and AdS superhorizon locality", *JHEP* 12 (2013) 004, arXiv:1212.3616。
[18] Z. Komargodski and A. Zhiboedov, "Convexity and liberation at large spin", *JHEP* 11 (2013) 140。
[19] S. Caron-Huot, "Analyticity in spin in conformal theories", *JHEP* 09 (2017) 078。
[20] S. Hellerman, "A universal inequality for CFT and quantum gravity", *JHEP* 08 (2011) 130。
[21] J. D. Qualls, "Lectures on Conformal Field Theory", arXiv:1511.04074 (2015)，L7–L8。
[22] P. Liendo, L. Rastelli and B. C. van Rees, "The bootstrap program for boundary CFT_d", *JHEP* 07 (2013) 113。
[23] F. Gliozzi, "More constraining conformal bootstrap", *Phys. Rev. Lett.* 111, 161602 (2013)。

## 练习与检验

18.1 写出全同标量四点函数的交叉方程 (18.2) 的推导：从 OPE (18.1) 出发，写出 t 道展开，令两者相等（对照 Simmons-Duffin [2, §10.2]）。
18.2 验证 Casimir 本征值 (18.4)：用 $SO(d+1,1)$ 第二 Casimir 对最高权态作用（对照 [1, Eq. (49)]）。
18.3 验证 d=2 共形块 (18.6) 满足 Casimir 方程（提示：2D 中 $C_{\Delta,\ell} = \frac12[\Delta(\Delta-2) + \ell^2]$ 与 $k_\beta$ 的超几何方程）。
18.4 复述"分离平面"算法（Algorithm 1 of Simmons-Duffin [2, §10.4]）：写出几何图像（点 vs 超平面），说明为什么"找不到分离平面"意味着假设的谱被允许。
18.5 阅读 Simmons-Duffin [2, §10.5]：复述 2D 手算界（$\Delta_\phi = 1/8$ 时 σ×σ 中必有标量 $\Delta \in [0.161, 1.04]$）的计算步骤。
18.6 复述 3D Ising 的三阶段叙事（kink→island→精确谱），说明每个阶段用到的输入（单关联子/混合关联子/间隙假设）[1, §V.B]。
18.7 思考：为什么"kink 在 2D 中与精确解完全重合"是 bootstrap 可信度的重要验证？对比 2D（Virasoro 可用）与 3D（只有整体共形）的差异 [2, §10.7–10.8]。
