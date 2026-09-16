# 15 Coulomb gas 与 height/loop 模型

> 本章引入最小模型的**自由场（Coulomb gas）表示**：把（看起来相互作用极强的）最小模型写成自由玻色子加背景电荷与屏蔽算符。这给出计算结构常数与关联函数的最实用工具，并连接大量格点统计模型（height 模型、loop 模型、O(n)、RSOS）。主要依据：Di Francesco 等 [1] Ch9、Cardy [2] §6、Ginsparg [3] §8（玻色化背景）、Ribault [4] §4.1（自由玻色子的现代处理）。

## 15.1 背景电荷与权重公式

### 15.1.1 基本思想

考虑自由玻色子 X（中心荷 1）加上**背景电荷项**（线性膨胀项）[1, §9.1]：

$$
S = \frac{1}{8\pi}\int d^2x\ (\partial X)^2 + i\,\frac{e_0}{4\pi}\sqrt{\frac{g}{2}}\int d^2x\ \sqrt g\,R\,X , \tag{15.1}
$$

背景电荷 $e_0$ 改变理论的中心荷 [1, §9.1；2, §6.2]：

$$
c = 1 - \frac{3e_0^2}{2} . \tag{15.2}
$$

### 15.1.2 顶点算符的权重

顶点算符 $V_\alpha = :e^{i\alpha X}:$ 的权重（在背景电荷下修正）[1, §9.1.2]：

$$
h_\alpha = \frac{\alpha(\alpha - 2e_0)}{4} . \tag{15.3}
$$

（对照无背景荷情形 (3.17)：$h = \alpha'p^2/4$ 型。现代记号（Ribault [4, §4.1]）：$T = -(JJ) - Q\partial J$，$\mathcal U_\alpha$ 的权重 $h_\alpha = \alpha(Q-\alpha)/2$ 型，约定不同但物理相同。）

### 15.1.3 最小模型 → Coulomb gas 参数

最小模型 M_m 对应 $e_0$ 由 $c = 1 - 3e_0^2/2$ 与 (6.6) 定出 [1, §9.1.1]。初级场 $\phi_{r,s}$ 对应顶点算符 $V_{\alpha_{r,s}}$，其中 [1, §9.1.2]

$$
\alpha_{r,s} = \frac{(1-r)}{2}\alpha_- + \frac{(1-s)}{2}\alpha_+ , \qquad \alpha_\pm = e_0 \pm \sqrt{e_0^2 - 2} , \tag{15.4}
$$

且权重 $h_{r,s} = h_{\alpha_{r,s}}$ 与 (6.7) 一致（这是 (6.7) 的**第二个推导**：由 Coulomb gas 自由场直接给出）。

【记号说明】$\alpha_\pm$ 的具体分支与 $\sqrt2$ 归一化的吸收位置有关；本节数值均采用黄砖书 [1] §9.2 的实电荷分支（与 (6.7) 一致），字面联立 (15.2)–(15.4) 时注意此点。

## 15.2 屏蔽算符与关联函数

### 15.2.1 背景荷守恒

球面上背景电荷 $e_0$ 要求关联函数中插入**屏蔽算符**（screening charges）[1, §9.2；2, §6.2]：

$$
V_{-2\alpha_\pm} = :e^{-2i\alpha_\pm X}: \qquad \text{（荷守恒条件）} . \tag{15.5}
$$

一般关联函数 $\langle V_{\alpha_1}\cdots V_{\alpha_N}\rangle$ 需满足 $\sum \alpha_i - 2e_0 = 0$（球面 Gauss 约束），不足时插入 n 个屏蔽算符积分 $\int d^2u\ V_{-2\alpha}(u)$（n 由荷守恒定）[1, §9.2]。

### 15.2.2 结构常数的 Dotsenko-Fateev 积分

三点函数（结构常数）化为**屏蔽积分的（超）几何积分** [1, §9.2.3；2, §6.2]：

$$
C_{(r_1,s_1),(r_2,s_2),(r_3,s_3)} \propto \int \prod d^2u_i \prod_{i<j} |u_i - u_j|^{4\alpha_+\alpha_- - 2}\,\prod_{i,a} |u_i - z_a|^{2\alpha_i\alpha_+} , \tag{15.6}
$$

可显式积出（Dotsenko-Fateev 公式 [5]），给出**所有最小模型的结构常数**——这是"CFT 数据完备计算"的经典工具 [1, §9.3]。

## 15.3 Height 模型与 Loop 模型

### 15.3.1 Height（SOS）模型

在格点上定义整数"高度"变量 hᵢ，相邻高度差受限制（如 |Δh| = 1），配分函数对高度构型求和。SOS 模型的连续极限是自由玻色子（Coulomb gas）[2, §6.1]。

### 15.3.2 Loop 模型

把 SOS 的等高线视为**环（loop）**：每个 loop 权重 n（O(n) 模型）或由高度色（RSOS 型）[2, §6.1]：

$$
Z_{\text{loop}} = \sum_{\text{环构型}} n^{\#\text{环}} \,t^{\#\text{边长}} , \tag{15.7}
$$

环的"无色/有色"结构与玻色子（或最小模型）对应 [2, §6.1；1, §7.4.6]。

### 15.3.3 与最小模型的识别

对 n = -2cos(π/3) = -1（Yang-Lee）、n = 1（Ising）、n = √2（三临界 Ising）、n = 2cos(π/5) = φ（Potts）等特定值，loop 模型的临界行为与最小模型一致——**这是 CFT 与格点模型的"字典"** [2, §6.3；1, §7.4.6]。原始文献：Nienhuis [6]（O(n) 模型与 Coulomb gas）、Pasquier [7]（RSOS ↔ 最小模型）。

## 15.4 应用：为什么凝聚态需要 Coulomb gas

1. **结构常数**：Coulomb gas 给出全部结构常数（(15.6) 显式积分）——关联函数的完全确定 [1, §9.3]。
2. **模不变分类**：可对照 A-D-E（第 10 章）从 Coulomb gas 侧再验 [1, §10]。
3. **loop 模型**：O(n) 模型（含自回避链 n→0）的临界指数可由 Coulomb gas 参数化——**软物质/高分子物理直接应用** [2, §6.1–6.3]。

## 15.5 小 结

1. 背景电荷 (15.1) 把中心荷移离 1（(15.2)）；顶点算符权重 (15.3)。
2. **最小模型 = Coulomb gas + 屏蔽**：(15.4) 把 (r,s) 网格变成动量格；权重公式给出 Kac 公式的第二推导 [1, §9.1]。
3. 结构常数 = 屏蔽积分 (15.6)（Dotsenko-Fateev [5]）[1, §9.2–9.3]。
4. Height/loop 模型与 O(n)：Coulomb gas 是格点统计模型 CFT 化的通用语言 [2, §6]。

## 参考文献（第 15 章）

[1] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997)，Ch 9。
[2] J. Cardy, "Conformal Field Theory and Statistical Mechanics", arXiv:0807.3472 (2008)，§6。
[3] P. Ginsparg, "Applied Conformal Field Theory", arXiv:hep-th/9108028 (1988)，§8。
[4] S. Ribault, "Conformal field theory on the plane", arXiv:1406.4290 (2014)，§4.1。
[5] V. S. Dotsenko and V. A. Fateev, "Conformal algebra and multipoint correlation functions in 2D statistical models", *Nucl. Phys.* **B240**, 312 (1984)。
[6] B. Nienhuis, "Critical behavior of two-dimensional spin models and charge asymmetry in the Coulomb gas", *J. Stat. Phys.* **34**, 731 (1984)。
[7] V. Pasquier, "Two-dimensional critical systems labelled by Dynkin diagrams", *Nucl. Phys.* **B285**, 162 (1987)。

## 练习与检验

15.1 验证 (15.3)：把 $V_\alpha$ 的 OPE 在背景电荷下重新计算（提示：传播子 $\langle X(z)X(w)\rangle = -2\ln|z-w|$，把 (15.1) 中的背景荷当作"与 X 的线性耦合"，修正权重公式）[1, §9.1.2]。
15.2 用 (15.2)(15.4) 验证 Ising（m=3）：$c = 1/2$；$\alpha_{1,2} = ?$，$\alpha_{2,1} = ?$；核对 $h_{1,2} = 1/16$、$h_{2,1} = 1/2$。
15.3 对 $\langle V_{\alpha_1}V_{\alpha_2}V_{\alpha_3}\rangle$ 写出荷守恒条件与屏蔽插入数；给出三点函数与 (15.6) 的关系（对照 Di Francesco [1, §9.2.3]）。
15.4 （阅读）Cardy [2, §6.2]：重现他的"筛选电荷"记号与 (15.5) 的对应；指出他与黄砖书归一化的差异。
15.5 对 O(n) 模型（n → 0 = 自回避链）：给出临界指数的 Coulomb gas 参数化表达式（对照 Cardy [2, §6.1] 末与 Nienhuis [6]）。
15.6 阅读 Ribault [4, §4.1]：对照其 $\hat{\mathfrak u}_1$ 自由玻色子处理（$J(y)J(z) = -\frac{1/2}{(y-z)^2}$，电荷守恒 $\sum_i \alpha_i = Q$），与本章的 $e_0$ 约定建立对应。
15.7 思考：为什么"环的权重 n"对应玻色子背景电荷（提示：环的拓扑类 ↔ 玻色子绕数/紧致半径）[2, §6.1]。
