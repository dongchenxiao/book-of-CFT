# 09 2D Ising 模型完整解（大作业章）

> 本章作为"大作业"级总复习：从格点 Ising 模型出发，途经费米化与玻色化，到达 CFT 的全部结论，并补齐环面配分函数与关联函数。**读者应能独立完成本章全部推导**（费米化部分可从文献核对），完成即具备"从晶格到 CFT"的完整直觉。主要依据：Di Francesco 等 [1] Ch12、Ginsparg [2] §5.2、§7.5、Onsager 1944 [3]、Qualls [4] L5（环面部分）。

## 9.1 格点模型与对偶

### 9.1.1 定义与高温/低温对偶

正方格点 Ising：$Z = \sum_{\{\sigma\}} e^{K\sum_{\langle ij\rangle}\sigma_i\sigma_j}$。**Kramers-Wannier 对偶** [1, §12.1]：

$$
Z(K) \propto Z(K^*) , \qquad \sinh 2K^* = \frac{1}{\sinh 2K} . \tag{9.1}
$$

自对偶点 $K_c$：$\sinh 2K_c = 1$ ⟹ $K_c = \frac12\ln(1+\sqrt2)$，即 $T_c = 2\epsilon/\ln(1+\sqrt2)$ [2, §1 开篇；1, §12.1]。

### 9.1.2 对偶与自旋/能量场

- 对偶变换交换高温（无序）与低温（有序）展开 [1, §12.1]；
- 对偶映射：自旋场 σ ⟷ 失序场 μ（disorder field）；能量密度 ε ⟷ 自身（自对偶）。
- CFT 语言：σ (h=1/16) 与 μ (h=1/16) 在融合规则 (8.8) 中对称出现；Z₂ 对称下 σ 奇、μ 奇、ε 偶——三者构成 M₃ 的全部内容。

## 9.2 费米化：Ising = 自由 Majorana 费米子

### 9.2.1 转移矩阵与费米子

用转移矩阵（转移矩阵 = e^{-H}，H = 横场 Ising 链的哈密顿量）或 Jordan-Wigner 变换，Ising 模型等价于**自由费米子理论** [1, §12.2]。

横场 Ising 链（量子链，量子临界）[1, §12.2]：

$$
H = -J\sum_i \sigma^z_i\sigma^z_{i+1} - h\sum_i \sigma^x_i . \tag{9.2}
$$

Jordan-Wigner 费米化后为二次型，对角化给出色散 $\epsilon_k = 2\sqrt{(J-h)^2 + 4Jh\sin^2(k/2)}$，临界点 $J = h$ 处 $\epsilon_k = 4J|\sin(k/2)|$——无能隙。连续极限 = 自由 Majorana CFT（c = 1/2）[1, §12.2]。

### 9.2.2 连续极限

长波长极限给出两个 Majorana 分量（左右手）：作用量 [1, §12.2；2, §6]

$$
S = \frac{1}{2\pi}\int d^2x\ \psi\,\bar\partial\psi + \bar\psi\,\partial\bar\psi , \qquad \psi(z),\ \bar\psi(\bar z) , \tag{9.3}
$$

权重 h = 1/2、$\bar h$ = 1/2，中心荷 c = 1/2 [4, (4.34)–(4.47)]。**Ising 的临界理论 = 自由 Majorana CFT**——这是"统计模型 ⟹ CFT"的标准范例 [1, §12.2]。

## 9.3 玻色化与自旋场

### 9.3.1 玻色化规则

Majorana 费米子 ⟺ 紧致玻色子（半径 $R = 1/\sqrt2$，$c = 1$ 的特殊点，即 Ising 的玻色化）[1, §12.3.1；2, §8.2]。

对应 [1, §12.3.1]：

$$
\psi \sim :e^{i\sqrt2 X}: , \qquad \bar\psi \sim :e^{-i\sqrt2 X}: , \qquad \epsilon \sim :\cos\sqrt2 X: , \tag{9.4}
$$

自旋场 σ、失序场 μ 是**扭曲场（twist field）**：非微扰对象，权重 h = 1/16，由 X 的平方根分支描述 [1, §12.3；2, §6.2]。

### 9.3.2 σ 的关联函数

$\langle\sigma(z_1)\sigma(z_2)\rangle = |z_{12}|^{-1/4}$（(7.4) 已列）。多点函数含超几何/双超几何结构 [1, §12.3.3；2, §5.2]。

## 9.4 环面配分函数（Ising 版）

### 9.4.1 自旋结构与特征标

Ising 的环面配分函数 = 费米子路径积分对四种自旋结构的加权和 [2, §7.3–7.5；1, §12.4.1]：

$$
Z_{\text{Ising}} = \frac12\left(|Z_{++}| + |Z_{+-}| + |Z_{-+}| + |Z_{--}|\right) , \tag{9.5}
$$

其中 ±± 标出自旋结构（NS/NS、NS/R、R/NS、R/R），每个 $Z_{\text{ss'}}$ 是环面上的费米子行列式 [2, §7.3]。

### 9.4.2 用特征标写

用 Virasoro 特征标（(6.9) 对 m=3）[2, §7.4；1, §12.4.1]：

$$
\chi_0 = \frac12\left(\sqrt{\theta_3/\eta} + \sqrt{\theta_4/\eta}\right), \quad \chi_{1/2} = \frac12\left(\sqrt{\theta_3/\eta} - \sqrt{\theta_4/\eta}\right), \quad \chi_{1/16} = \frac{1}{\sqrt2}\sqrt{\theta_2/\eta}, \tag{9.6}
$$

（验证：$\chi_{1/16}$ 前导幂 $q^{1/24} = q^{1/16-c/24}$ ✓；由 (9.6) 得 $|\chi_0|^2+|\chi_{1/2}|^2+|\chi_{1/16}|^2 = \frac12\left(|\theta_2|+|\theta_3|+|\theta_4|\right)/|\eta|$，与 (9.5) 的扇区求和一致。）

配分函数（模不变组合）[1, §12.4.1；2, §7.5]：

$$
Z = |\chi_0|^2 + |\chi_{1/2}|^2 + |\chi_{1/16}|^2 . \tag{9.7}
$$

即**对角不变**（diagonal invariant）——模变换下不变的（自然）组合 [4, (5.67)–(5.69)]。这是第 10 章模不变性的第一个实例。

## 9.5 关联函数汇总

| 关联函数 | 结果 | 出处 |
|---------|------|------|
| $\langle\sigma\sigma\rangle$ | $\|z\|^{-1/4}$ | Di Francesco [1, §12.3]；Ginsparg [2, §5.2] |
| $\langle\epsilon\epsilon\rangle$ | $\|z\|^{-2}$ | 同上 |
| $\langle\sigma\sigma\sigma\sigma\rangle$ | 超几何组合 | Di Francesco [1, §12.3.3] |
| $\langle\epsilon\epsilon\epsilon\epsilon\rangle$ | 可由自由费米子直接算 | Di Francesco [1, §12.3.2] |
| $\langle\sigma\mu\rangle$ 等混合 | 玻色化 + 扭曲场 | Di Francesco [1, §12.5] |

## 9.6 对偶、边界与纠缠（预告）

- 对偶与边界条件：σ/μ 互换 ↔ 边界条件类型（第 16 章边界 CFT 的 Ising 实例；Affleck-Ludwig [5] 的杂质熵框架）。
- 纠缠熵：Ising 临界点的纠缠熵 $S_A = \frac{c}{3}\ln(\ell/a) = \frac{1}{6}\ln(\ell/a)$（第 17 章，Calabrese-Cardy [6] 的核心结果）。
- **现代视角**：2D Ising 是 bootstrap 的"教科书验证案例"——数值 bootstrap（Rychkov-Vichi 2009 [7]；Simmons-Duffin [8, §10.5–10.7]）只用全局共形对称 + 幺正性就把 $\Delta_\epsilon \leq 1.0000005$ 逼近到 5×10⁻⁷ 精度，完全复现精确解（第 18 章）。

## 9.7 小 结

1. Kramers-Wannier 对偶：自对偶点 = 临界点；σ ↔ μ [1, §12.1]。
2. **费米化**：Ising ⟺ 自由 Majorana（c = 1/2）；玻色化给出 σ、ε 的显式构造 [1, §12.2–12.3]。
3. 环面配分函数 (9.7)：对角模不变——模不变性的第一个具体例 [4, L5.3.4]。
4. 全部关联函数可精确写出——CFT 方法 vs Onsager 精确解 [3] 的完美一致。

## 参考文献（第 9 章）

[1] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，Ch 12。
[2] P. Ginsparg, "Applied Conformal Field Theory", arXiv:hep-th/9108028 (1988)，§5.2、§7.5。
[3] L. Onsager, "Crystal statistics. I.", *Phys. Rev.* 65, 117 (1944)。
[4] J. D. Qualls, "Lectures on Conformal Field Theory", arXiv:1511.04074 (2015)，L5。
[5] I. Affleck and A. W. W. Ludwig, "Universal non-integer ground-state degeneracy in critical quantum systems", *Phys. Rev. Lett.* 67, 161 (1991)。
[6] P. Calabrese and J. Cardy, "Entanglement entropy and conformal field theory", *J. Phys. A* 42, 504005 (2009)。
[7] S. Rychkov and A. Vichi, "Universal constraints on conformal operator dimensions", *Phys. Rev.* D80, 045006 (2009)。
[8] D. Simmons-Duffin, "TASI Lectures on the Conformal Bootstrap", arXiv:1602.07982 (2016)，§10。

## 练习与检验

9.1 推导 Kramers-Wannier 对偶 (9.1)（高低温展开，用"对偶图"的语言）；求自对偶点 [1, §12.1]。
9.2 用 Jordan-Wigner 变换把 (9.2) 对角化，写出色散与临界点条件（对照 Di Francesco [1, §12.2]）。
9.3 验证玻色化对应 (9.4)：用 $\langle\psi\psi\rangle \sim 1/(z-w)$ 与顶点算符权重公式核对 ε 的权重 h=1/2 [1, §12.3.1]。
9.4 写出 (9.6) 的三个特征标，验证 (9.7) 在 S、T 变换下的不变性（θ-函数与 η 函数的变换性质，可对照 Qualls [4, L5.3] 与 Ginsparg [2, §7.6]）。
9.5 （可选）用自由费米子方法计算 $\langle\epsilon(z_1)\epsilon(z_2)\epsilon(z_3)\epsilon(z_4)\rangle$，验证其与 CFT 结构的自洽 [1, §12.3.2]。
9.6 阅读 Ginsparg [2, §6.2–6.3]：解释 twist field 的构造（σ 在费米子语言里是什么），并说明为什么 h = 1/16。
9.7 阅读 Simmons-Duffin [8, §10.5]：复述"2D Ising 的手算 bootstrap 界"（$\Delta_\phi = 1/8$ 时 σ×σ 中必有标量 $\Delta \in [0.161, 1.04]$），体会"仅用整体共形对称"的力量。
