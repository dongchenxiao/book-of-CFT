# 03 OPE 与 Ward 恒等式

> 本章建立 CFT 的两个基本工具：**OPE（算符乘积展开）**与**共形 Ward 恒等式**。物理内容：能动张量 T(z) 是"对称性的生成器仓库"，T 与任意算符的 OPE 编码了该算符的共形变换律。学完本章，读者应能：写出初级场的 OPE、从 Ward 恒等式推出关联函数的约束。主要依据：Tong [1] §4.1–4.3、Cardy [2] §3、Di Francesco 等 [3] §5.2–5.3、Qualls [4] L3.5–3.8、Ribault [5] §2.2。

## 3.1 能动张量 T(z)

### 3.1.1 定义与无迹性

经典场论中能动张量定义为作用量对度规的变分 [1, (4.4)；4, (2.67)]：

$$
T_{\alpha\beta} = -\frac{4\pi}{\sqrt g}\frac{\delta S}{\delta g^{\alpha\beta}} \tag{3.1}
$$

（Tong 采用此归一化含 4π [1, §4.1.1]；Di Francesco 等用 Belinfante 定义 [3, §4.2.2]；Qualls 用 $T^{\mu\nu} = -2\delta S/\delta g_{\mu\nu}$ [4, (2.67)]。归一化差异不影响物理，但在数值对照时须留意。）

【关键性质】**Weyl 不变性 ⟹ 无迹** $T^\alpha{}_\alpha = 0$。证明：若 $S$ 在 $g \to \Omega^2 g$ 下不变，则 $\delta S/\delta\omega = 0$ 直接给出 $T^\alpha_\alpha = 0$ [1, §4.1.1]。

标度不变 ⇒ 无迹；反过来在多数情况下无迹 ⇒ 标度/共形不变 [4, (2.73)–(2.75)]（2D 中严格的等价性证明见第 4 章 c-定理一节 [6]）。T 是共形对称性的 Noether 流生成器 [4, L2.7]。

### 3.1.2 全纯性

2D 中：守恒律 $\partial^\alpha T_{\alpha\beta} = 0$ + 无迹性 ⇒ 在复坐标下 [1, §4.1.1；4, (3.29)–(3.33)]

$$
T_{z\bar z} = T_{\bar z z} = 0 , \qquad \partial_{\bar z} T_{zz} = 0 , \qquad \partial_z T_{\bar z\bar z} = 0 . \tag{3.2}
$$

即 $T_{zz} = T(z)$ 全纯、$T_{\bar z\bar z} = \bar T(\bar z)$ 反全纯 [3, §5.2]。

### 3.1.3 Noether 流与"T 是生成器仓库"

对任意全纯无穷小变换 $\delta z = \epsilon(z)$，Noether 流为 [1, (4.7)–(4.8)]

$$
J(z) = T(z)\,\epsilon(z) , \tag{3.3}
$$

守恒荷 $Q_\epsilon = \oint \frac{dz}{2\pi i}\, \epsilon(z)\,T(z)$。于是**所有共形变换的生成元都由 T 的围道积分给出** [1, §4.1.2]。

Laurent 模 $L_n = \oint \frac{dz}{2\pi i} z^{n+1} T(z)$ 对应 $\epsilon = z^{n+1}$（第 4 章）。

## 3.2 OPE：算符乘积展开

### 3.2.1 定义

【定义】两个算符靠近时的行为（在时序关联函数内部的意义下）[1, (4.10)；5, §1.2]：

$$
O_1(z,\bar z)\,O_2(w,\bar w) = \sum_k C_k(z-w,\bar z-\bar w)\,O_k(w,\bar w) , \tag{3.4}
$$

系数 $C_k$ 可为奇异（$(z-w)^{-p}$ 型），奇异项携带全部"接触"信息（对易关系、变换律）。CFT 中的关键事实：**OPE 是精确的、收敛的**（收敛半径 = 到最近其他插入算符的距离），不是渐近展开——这是 bootstrap 方法（第 18 章）成立的基础 [1, §4.2.1；7, §III.D；8, §8.1]。

### 3.2.2 为什么 OPE 存在

物理原因：两个局域算符在 $z \to w$ 时的关联完全由"接近它们之间"的动力学决定——在关联函数里 $O_1(z)O_2(w)$ 等价于在 w 处插入一个局域算符之和。严格地说在 CFT 中可由态-算子对应证明（第 5 章）；其收敛性定理由 Pappadopulo-Rychkov-Espin-Rattazzi [9] 给出（基于态-算子对应与谱的指数增长）。

### 3.2.3 OPE 的常规形式

对全纯算符：

$$
A(z)\,B(w) = \sum_n \frac{\{AB\}_n(w)}{(z-w)^n} , \tag{3.5}
$$

其中 $\{AB\}_n(w)$ 是 w 处的（正则）算符。只写奇异项（$n \geq 1$）+ "$\cdots$" 是常见简写——**奇异项已经包含全部信息**（对易关系、Ward 恒等式）[1, §4.2.1]。

## 3.3 初级场（primary field）

### 3.3.1 定义

【定义】初级场 $\phi$（权重 $(h,\bar h)$）与 T 的 OPE 具有如下形式 [1, (4.16)；4, (3.42)]：

$$
T(z)\,\phi(w,\bar w) = \frac{h\,\phi(w,\bar w)}{(z-w)^2} + \frac{\partial_w \phi(w,\bar w)}{z-w} + \text{正则} , \tag{3.6}
$$

$$
\bar T(\bar z)\,\phi(w,\bar w) = \frac{\bar h\,\phi(w,\bar w)}{(\bar z-\bar w)^2} + \frac{\partial_{\bar w}\phi(w,\bar w)}{\bar z-\bar w} + \text{正则} . \tag{3.7}
$$

**关键点是 (3.6) 中不允许 $(z-w)^{-3}$ 及更高阶奇异项**——那是"非初级"（如 T 自身，见 4.1）的标志 [1, §4.2.3]。

### 3.3.2 有限变换律

从 (3.6) 用 Ward 恒等式积分（下一节）可推出有限共形变换下的变换律 [1, (4.18)；4, (3.24)]：

$$
\phi'(z',\bar z') = \left(\frac{dz'}{dz}\right)^{-h}\left(\frac{d\bar z'}{d\bar z}\right)^{-\bar h}\phi(z,\bar z) . \tag{3.8}
$$

对 $\epsilon = a + bz + cz^2$（整体共形变换）这回到 2.4.2 的准初级场变换 [4, L3.4]。

### 3.3.3 权重与物理量

- 标度维数 $\Delta = h + \bar h$：关联函数在标度变换下的幂次（= 临界指数来源）[4, (3.58)]。
- 自旋 $s = h - \bar h$：局域场在旋转 $z \to e^{i\theta}z$ 下的相位 $e^{is\theta}$；整数=玻色、半整数=费米（单值性要求 $h - \bar h \in \mathbb Z/2$）[4, L3.6]。
- **2D Ising 的临界指数将完全由 $h_\sigma = 1/16$、$h_\epsilon = 1/2$ 读出**（第 7、9 章）[10, §5.1]。

## 3.4 共形 Ward 恒等式

### 3.4.1 一般 Ward 恒等式

路径积分中，对场做变换 $\phi \to \phi + \delta_\epsilon \phi$（保留积分测度不变），可得 [1, §4.2.2；2, §3.1]：

$$
\langle \delta O\rangle = \oint \frac{dz}{2\pi i}\,\epsilon(z)\,\langle T(z)\,O\rangle , \tag{3.9}
$$

其中 $O$ 是任意算符乘积，围道环绕全部插入点。

### 3.4.2 2D 化：留数定理

把围道变形到紧贴各插入点，用 OPE (3.6) [1, §4.2.2]：

$$
\langle \delta_\epsilon \phi(w,\bar w)\cdots\rangle = -\,\text{Res}_{z\to w}\left[\epsilon(z)\,\langle T(z)\phi(w)\cdots\rangle\right] . \tag{3.10}
$$

代入 (3.6) 得（单个插入点情形）：

$$
\delta_\epsilon\phi(w) = h\,\epsilon'(w)\,\phi(w) + \epsilon(w)\,\partial_w\phi(w) . \tag{3.11}
$$

【定理】（共形 Ward 恒等式——**OPE ⟺ 变换律**）[1, (4.12)；2, §3.1；3, §5.2]：

$$
\boxed{\;\delta_\epsilon \phi(w) = h\,\epsilon'(w)\,\phi(w) + \epsilon(w)\,\partial\phi(w)\;} \tag{3.12}
$$

即：**T·φ 的 OPE 的奇异项 ⟺ φ 的共形变换律**。

### 3.4.3 多点情形与关联函数约束

对任意关联函数 $\langle \phi_1(z_1)\cdots\phi_N(z_N)\rangle$，T 的插入被"分解"到各点 [1, §4.2.2；4, (3.73)]：

$$
\langle T(z)\,\phi_1(z_1)\cdots\rangle = \sum_i \left[\frac{h_i}{(z-z_i)^2} + \frac{1}{z-z_i}\frac{\partial}{\partial z_i}\right]\langle \phi_1\cdots\rangle . \tag{3.13}
$$

要求 $\epsilon(z)$ 解析部分无贡献（即整体共形变换下关联函数不变）给出对 $sl(2)$ 子代数的 Ward 恒等式——可重导出 2.4.2 的两/三点函数形式 [4, (3.64)–(3.68)]。

## 3.5 例：自由标量场（高斯模型）

作用量 $S = \frac{1}{4\pi\alpha'}\int d^2\sigma\,\partial_\alpha X\,\partial^\alpha X$（Tong 归一化 [1, §4.1.3]；Cardy 用 $\frac12\int(\partial\phi)^2$ [2, §3.0.1]）。

### 3.5.1 传播子

$$
\langle X(z,\bar z)X(w,\bar w)\rangle = -\frac{\alpha'}{2}\,\ln|z-w|^2 . \tag{3.14}
$$

[1, (4.22)]。**对数 ⟹ X 不是好的局域算符**（UV 与 IR 都病态），主角是导数场 [1, §4.3.1]：

$$
\partial X(z)\,\partial X(w) \sim -\frac{\alpha'/2}{(z-w)^2} . \tag{3.15}
$$

### 3.5.2 能动张量与中心荷

$$
T(z) = -\frac{1}{\alpha'} :\partial X\,\partial X:(z) . \tag{3.16}
$$

其自 OPE（第 4 章详细推）[1, (4.28)]：

$$
T(z)T(w) \sim \frac{c/2}{(z-w)^4} + \frac{2T(w)}{(z-w)^2} + \frac{\partial T(w)}{z-w} , \quad c = 1 . \tag{3.17}
$$

单个自由标量：**$c = 1$**（$D$ 个自由标量 $c = D$）[1, §4.3.3；4, (4.22)–(4.24)]。

### 3.5.3 初级算符

- $\partial X$：权重 $(1,0)$ 初级场 [1, §4.3.3]。
- 顶点算符 $:e^{ikX}:$：权重 $\left(\frac{\alpha'k^2}{4}, \frac{\alpha'k^2}{4}\right)$ 初级场 [1, (4.27)；4, (4.25)–(4.30)]——**动量 k ↔ 权重** 的对应是 Coulomb gas 方法（第 15 章）与弦论顶点算符的种子。
- 2D 无 Goldstone 玻色子（Coleman-Mermin-Wagner）：传播子 ~ln r 大距离发散 ⟹ 波动无限大 ⟹ 无自发破缺 [1, §4.3.2]。

## 3.6 小 结

1. T(z) 全纯、无迹；T 的围道积分 = 全部共形生成元 [1, §4.1]。
2. OPE 是精确展开；奇异项 = 全部动力学信息（收敛性见 [9]）[1, §4.2]。
3. 初级场 = 与 T 的 OPE 只有 $(z-w)^{-2}$、$(z-w)^{-1}$ 项的场；权重 $(h,\bar h)$ 定义标度维数与自旋 [1, §4.2.3]。
4. 共形 Ward 恒等式 (3.12)：OPE ⟺ 变换律 [2, §3.1]。
5. 自由标量：$c=1$，$\partial X$ 与 $e^{ikX}$ 是初级场 [1, §4.3]。

## 参考文献（第 3 章）

[1] D. Tong, "Lectures on String Theory" (2009)，§4.1–4.3。
[2] J. Cardy, "Conformal Field Theory and Statistical Mechanics", arXiv:0807.3472 (2008)，§3。
[3] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，§5.2–5.3。
[4] J. D. Qualls, "Lectures on Conformal Field Theory", arXiv:1511.04074 (2015)，L3.5–3.8。
[5] S. Ribault, "Conformal field theory on the plane", arXiv:1406.4290 (2014)，§1.2–1.4、§2.2。
[6] A. B. Zamolodchikov, "Irreversibility of the flux of the renormalization group in a 2D field theory", *JETP Lett.* **43**, 730 (1986)。
[7] D. Poland, S. Rychkov and A. Vichi, "The conformal bootstrap: theory, numerical techniques, and applications", *Rev. Mod. Phys.* **91**, 015002 (2019)，§III.D。
[8] D. Simmons-Duffin, "TASI Lectures on the Conformal Bootstrap", arXiv:1602.07982 (2016)，§8。
[9] D. Pappadopulo, S. Rychkov, J. Espin and R. Rattazzi, "OPE convergence in conformal field theory", *Phys. Rev.* **D86**, 105043 (2012)。
[10] P. Ginsparg, "Applied Conformal Field Theory", arXiv:hep-th/9108028 (1988)，§5。

## 练习与检验

3.1 从 (3.1) 的 Weyl 不变性推导 $T^\alpha_\alpha = 0$（写出变分链）[1, §4.1.1]。
3.2 用 (3.6) 代入 (3.10)，完整推出 (3.11)：注意留数的 $1/(z-w)^2$ 项给出 $\epsilon'(w)$ 因子 [1, §4.2.2]。
3.3 验证 $e^{ikX}$ 的权重：计算 $\langle T(z) e^{ikX(w)}\rangle$ 的奇异项（用 Wick 收缩）[1, §4.3.3]。
3.4 推导 T·T OPE (3.17) 对 $c=1$ 的情形（一次收缩给 4 次极点，两次收缩给 2 次极点）[1, §4.3.3]。
3.5 用 (3.13) 与整体共形不变性重导出两/三点函数 (2.13)(2.14)（对 $h$ 版本）[4, (3.64)–(3.68)]。
3.6 阅读 Cardy [2, §3.1]：写出他的 Ward 恒等式形式并与 (3.12) 对照（注意归一化差）。
3.7 阅读 Ribault [5, §2.2]：对照其"关联函数的公理化性质"（两点/三点/四点形式）与本章 (2.13)–(2.15)。
