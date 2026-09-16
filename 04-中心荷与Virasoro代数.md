# 04 中心荷与 Virasoro 代数

> 本章推导 2D CFT 的核心代数结构：从 T·T OPE 得到中心荷 c，从 Laurent 模得到 Virasoro 代数，并给出 c 的四种物理含义（Casimir、Weyl 反常、Cardy 公式、c-定理）。**读者应能独立完成"TT OPE → Virasoro 代数"的完整推导**，这是全书最重要的一个技术动作。主要依据：Tong [1] §4.4–4.5、Di Francesco 等 [2] §5.4、§6.2、Cardy [3] §4.2、Ginsparg [4] §3、Qualls [5] L3.5、L6。

## 4.1 T·T OPE 与中心荷

### 4.1.1 T 的 OPE 形式

由共形对称性（T 权重 (2,0) 的"准初级"变换性质 + 对称性要求），T·T OPE 最一般形式为 [1, §4.4 开篇；4, (3.1)]：

$$
T(z)\,T(w) = \frac{c/2}{(z-w)^4} + \frac{2\,T(w)}{(z-w)^2} + \frac{\partial T(w)}{z-w} + \text{正则} . \tag{4.1}
$$

【关键点】
1. **没有 $(z-w)^{-3}$ 项**：OPE 必须在 $z \leftrightarrow w$ 下对称（对时间有序关联函数成立），奇次幂被排除 [1, §4.4]。
2. **系数 $c$ 是中心荷**：由具体理论决定（自由标量 $c=1$，$D$ 个 $c=D$ [1, §4.3.3]；free 费米子 $c = 1/2$ [4, §3.2]；bc 鬼场 $c = -26$ [1, §5.2]）。$c$ 不必是整数，甚至可为负。
3. T 不是初级场：$(z-w)^{-4}$ 项的存在正是"非初级性"的标志（对比 (3.6)）[1, §4.2.3]。

### 4.1.2 变换律与 Schwarzian

从 (4.1) 积分（对 $\epsilon$ 的围道）得到 T 的无穷小变换律 [1, (4.30)]：

$$
\delta_\epsilon T = -\epsilon\,\partial T - 2\epsilon'\,T - \frac{c}{12}\,\epsilon''' , \tag{4.2}
$$

有限版本（$z \to \tilde z(z)$）[1, (4.31)]：

$$
\tilde T(\tilde z) = \left(\frac{\partial \tilde z}{\partial z}\right)^{-2}\left[T(z) - \frac{c}{12}\,S(\tilde z, z)\right] , \tag{4.3}
$$

其中 Schwarzian 导数 [1, (4.32)；4, (3.3)]

$$
S(\tilde z, z) = \frac{\tilde z'''}{\tilde z'} - \frac{3}{2}\left(\frac{\tilde z''}{\tilde z'}\right)^2 . \tag{4.4}
$$

**$c\neq 0$ 时 T 不是准初级场**——这就是"中心荷 = 共形反常"的体现（第 4.3.2 节 Weyl 反常即此）[2, §5.4]。

## 4.2 Virasoro 代数：完整推导

### 4.2.1 Laurent 模

T(z) 全纯 ⟹ Laurent 展开 [1, (4.48)]：

$$
T(z) = \sum_{n\in\mathbb Z} \frac{L_n}{z^{n+2}} , \qquad L_n = \oint \frac{dz}{2\pi i}\, z^{n+1}\,T(z) . \tag{4.5}
$$

$L_n$ 是变换 $\delta z = z^{n+1}$ 的守恒荷（对照 (3.3)）[1, §4.5.1]。

### 4.2.2 对易子与围道变形

关键技巧：$[L_m, L_n] = \oint_{|z|>|w|} \frac{dz}{2\pi i} \oint \frac{dw}{2\pi i} z^{m+1} w^{n+1} T(z)T(w) - (z\leftrightarrow w)$。用**径向编序**的围道差（两个围道的差 = 收缩到一个围道）[1, §4.5.2；3, §4.2]：

$$
[L_m, L_n] = \oint_0 \frac{dw}{2\pi i}\, w^{n+1}\,\oint_{w} \frac{dz}{2\pi i}\, z^{m+1}\,\text{(T·T OPE 奇异项)} . \tag{4.6}
$$

### 4.2.3 代入 OPE

把 (4.1) 的三项分别做留数：

- $z^{-4}$ 项：$\oint \frac{dz}{2\pi i} \frac{c/2\, z^{m+1}}{(z-w)^4} = \frac{c}{12}\, m(m^2-1)\, w^{m-2}$（用 $\partial_w^3 w^{m+1} = (m+1)m(m-1)w^{m-2}$）。
- $z^{-2}$ 项：$\oint \frac{dz}{2\pi i} \frac{2T(w)\, z^{m+1}}{(z-w)^2} = 2(m+1)T(w)\,w^{m}$。
- $z^{-1}$ 项：$\oint \frac{dz}{2\pi i} \frac{\partial T\, z^{m+1}}{z-w} = \partial T(w)\, w^{m+1}$。

于是

$$
[L_m, L_n] = \oint_0 \frac{dw}{2\pi i}\,w^{n+1}\left[2(m+1)w^m\,T(w) + w^{m+1}\,\partial T(w) + \frac{c}{12}m(m^2-1)\,w^{m-2}\right] .
$$

第一、二项合起来 = $\oint \frac{dw}{2\pi i}\, w^{n+m+1}\left[(2m+2)\,T + w\,\partial T\right]$。利用分部积分 $\oint dw\, w^{N}\,\partial T = -N\oint dw\, w^{N-1} T$（对第二项 $w\,\partial T$，即 $N = n+m+2$，给出因子 $-(n+m+2)$）：

$$
= \oint \frac{dw}{2\pi i} w^{n+m+1}\left[2(m+1) - (n+m+2)\right] T(w) = \oint \frac{dw}{2\pi i} (m-n)\,w^{n+m+1} T .
$$

再用 (4.5) 的逆：$\oint \frac{dw}{2\pi i} w^{n+m+1} T(w) = L_{n+m}$。中心项：$\frac{c}{12}m(m^2-1)\,\delta_{m+n,0}$（只有 $n+m-2 = -2$，即 $n+m = 0$ 时非零）。

### 4.2.4 结果

【定理】（**Virasoro 代数**）[1, (4.5.2)；2, (6.2.13)；4, (3.8a)；3, §4.2]：

$$
\boxed{\;[L_m, L_n] = (m-n)\,L_{m+n} + \frac{c}{12}\,m(m^2-1)\,\delta_{m+n,0}\;} \tag{4.7}
$$

- $c=0$：回到 Witt 代数 (2.9)。中心项 = 中心扩张，$c$ 是其唯一参数 [4, (3.8a)]。
- 直觉：$L_n$ 是"$z^{n+1}$ 型变换的荷"；量子化时对易子获得异常（中心）项，来自正常序（Casimir 效应）[1, §4.5.2]。
- 反全纯部分同理给 $\bar L_n$，$[L_m, \bar L_n] = 0$ [4, L3.3]。

## 4.3 中心荷 c 的四种物理含义

### 4.3.1 c 是 Casimir（零点能）

柱面 ↔ 平面映射 $z = e^{-iw}$（w 沿柱面轴向）。用 Schwarzian 计算 [1, §4.4.1；5, (5.4)–(5.8)]：

$$
T_{cyl}(w) = -z^2 T_{plane}(z) + \frac{c}{24} . \tag{4.8}
$$

【物理解读】柱面上的真空（Casimir）能量为 [1, (4.34)；5, (5.9)]

$$
E_0 = -\frac{2\pi\,(c + \bar c)}{24} = -\frac{\pi c}{6} , \tag{4.9}
$$

（对 $c = \bar c$）。自由标量（$c=\bar c=1$，完整非手征理论）：$E_0/2\pi = -1/12$（每个手征 sector 各贡献 $-c/24 = -1/24$；每模 $-1/2$ 零点能之和，无正则化把戏）[1, §4.4.1]。

**应用（Lüscher 项）**：宽度 L 条带中的真空能量 [5, (6.4)]

$$
E(L) = fL - \frac{\pi c}{6L} , \tag{4.10}
$$

——有限尺寸标度的核心公式（第 16 章；QCD 通量管 $c=2$）[1, §4.4.1]。

### 4.3.2 c 是 Weyl 反常

T 的无迹性在量子层面被反常破坏 [1, (4.35)；5, (6.5)]：

$$
\langle T^\alpha{}_\alpha\rangle = -\frac{c}{12}\,R , \tag{4.11}
$$

$R$ 为 Ricci 标量。推导要点：$T_{z\bar z}$ 与 $T$ 的接触项 OPE 给出对曲率的响应 [5, (6.7)–(6.19)]。推论 [1, §4.4.2]：

- 平坦背景共形不变 ✓，弯曲背景 ✗（Weyl 反常）。
- $c \neq \bar c$：左/右模数不匹配 = "引力反常"（实际物理中要求 $c = \bar c$）。
- **弦论需要 $c_{total} = 0$** 才能在动力学背景中自洽（中心荷相消：鬼场 $c=-26$ + 物质 $c=26$ ⟹ $D=26$）[1, §4.4.2、§5.3]。

### 4.3.3 c 是 Cardy（态密度）

环面配分函数 $Z(\beta) = \text{Tr}\, e^{-\beta H}$（柱面，半径 R）：模不变性（第 10 章）在高能端给出 Cardy 公式 [1, (4.44)；5, (6.20)–(6.26)]：

$$
\rho(E) \sim e^{2\pi\sqrt{\frac{c}{6}\left(ER - \frac{c}{24}\right)}} . \tag{4.12}
$$

即 **c 决定高能态密度**。原始文献：Cardy 1986 [6] 与 Blöte-Cardy-Nightingale 1986 [7]（后者首次用有限尺寸谱测量中心荷）。这是"c = 自由度数的物理量度"的严格表述，也是第 20 章 BTZ 黑洞熵计数的工具 [8, §3.2]。

### 4.3.4 c 有定理（c-定理）

Zamolodchikov c-定理 [9]：任意 2D 量子场论的 RG 流上存在单调函数 $c$，**$c_{UV} \geq c_{IR}$**，且在固定点处等于中心荷 [1, §4.4.4；5, L6.2]。推导要点：标度不变 ⟹ 能动张量可改写为无迹，$C = 2F - G - \frac38 H$ 满足 $\dot C = -\frac34 H \leq 0$（反射正性）[5, (6.45)–(6.52)]。

【物理意义】$c$ 的"单调性"使中心荷成为 RG 流的"高度计"——对凝聚态意义：沿重整化流（如从 UV 的晶格模型到 IR 的临界点）中心荷只能变小。**推论**：2D 中标度不变 ⟹ 共形不变（$\Theta = 0$ 作为算符等式）[5, (6.49)]。

## 4.4 自由场中心荷一览（必背）

| 理论 | 中心荷 c | 出处 |
|------|---------|------|
| 1 个自由标量 X | 1 | Tong [1, §4.3.3]；Qualls [5, (4.24)] |
| D 个自由标量 | D | Di Francesco 等 [2, §5.4] |
| 自由 Majorana 费米子 ψ | 1/2 | Ginsparg [4, §3.2]；Qualls [5, (4.47)] |
| bc 鬼场（b 权 2、c 权 -1） | -26 | Tong [1, §5.2]；Qualls [5, (4.60)] |
| βγ 鬼场（超弦） | +11 | Tong [1, §5.3.1] |
| 幺正最小模型 | $1 - \frac{6}{m(m+1)}$ | Di Francesco 等 [2, §7.2.3]（第 6 章详推） |

## 4.5 小 结

1. T·T OPE (4.1)：$(z-w)^{-4}$ 项系数 = 中心荷 c；无 $(z-w)^{-3}$ 项（对称性）。
2. Virasoro 代数 (4.7)：从 TT OPE 用围道变形推出——必须会推 [1, §4.5.2]。
3. c 的四种含义：Casimir 能、Weyl 反常、Cardy 态密度、c-定理单调性 [1, §4.4]。
4. T 变换律含 Schwarzian：$c \neq 0$ 时 T 非初级 [1, §4.4]。

## 参考文献（第 4 章）

[1] D. Tong, "Lectures on String Theory" (2009)，§4.4–4.5。
[2] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，§5.4、§6.2。
[3] J. Cardy, "Conformal Field Theory and Statistical Mechanics", arXiv:0807.3472 (2008)，§4.2。
[4] P. Ginsparg, "Applied Conformal Field Theory", arXiv:hep-th/9108028 (1988)，§3。
[5] J. D. Qualls, "Lectures on Conformal Field Theory", arXiv:1511.04074 (2015)，L3.5、L6。
[6] J. L. Cardy, "Operator content of two-dimensional conformally invariant theories", *Nucl. Phys.* **B270**, 186 (1986)。
[7] H. W. J. Blöte, J. L. Cardy and M. P. Nightingale, "Conformal invariance, the central charge, and universal finite-size amplitudes at criticality", *Phys. Rev. Lett.* **56**, 742 (1986)。
[8] S. Carlip, "Conformal field theory, (2+1)-dimensional gravity, and the BTZ black hole", *Class. Quant. Grav.* **22**, R85 (2005)。
[9] A. B. Zamolodchikov, "Irreversibility of the flux of the renormalization group in a 2D field theory", *JETP Lett.* **43**, 730 (1986)。

## 练习与检验

4.1 **（核心练习）**从 (4.1) 出发完整推导 (4.7)：逐项写留数、分部积分、合并，最终写出 [L_m,L_n]。做完对照 Cardy [3, §4.2] / Tong [1, §4.5.2]。
4.2 验证 (4.2)：用 (4.1) 计算 $\delta_\epsilon T = [Q_\epsilon, T]$ 的奇异部分 [1, §4.4]。
4.3 推导 (4.8)：对 $z = e^{-iw}$ 计算 Schwarzian $S(z,w)$，代入 (4.3)。注意 $-z^2T$ 前的因子与 $c/24$ 的符号 [1, §4.4.1]。
4.4 计算自由费米子的 c = 1/2（$\psi\psi \sim 1/(z-w)$，$T = \frac12:\psi\partial\psi:$，再算 TT OPE；或直接对模做零点能求和）[4, §3.2]。
4.5 用 Cardy 公式 (4.12) 论证：为什么"c 越大，高能态越多"；对自由标量（$c=1$）与 Majorana（$c=1/2$）比较熵密度系数 [1, §4.4.3]。
4.6 阅读 Qualls [5, L6.2]：复述 Zamolodchikov c-定理的证明要点（F、G、H 函数与 $\dot C \leq 0$），并解释为什么它同时证明"2D 标度 ⟹ 共形"。
4.7 阅读 Carlip [8, §3.2–3.3]：了解 $c_{\rm eff} = c - 24\Delta_0$ 的概念，理解"有效中心荷在 L₀ 平移下不变"——为第 20 章 BTZ 熵计数做准备。
