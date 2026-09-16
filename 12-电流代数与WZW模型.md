# 12 电流代数与 WZW 模型

> 本章把共形对称性从 Virasoro 代数扩展到包含**内部对称性**的无穷维代数——仿射 Kac-Moody 代数（电流代数）。核心成果：Sugawara 构造从流双线性给出应力-能量张量，WZW 模型提供完整的 CFT 实现，KZ 方程确定关联函数。凝聚态接口：1D 自旋链低能有效理论、Kondo 效应的电流代数方法、非阿贝尔 FQH 边缘态预告。主要依据：Ginsparg [1] §9、Di Francesco 等 [2] Ch13–15、Gaberdiel [3] §3.7、Knizhnik-Zamolodchikov [4]、Affleck [5]。

## 12.1 从自由费米子到流

### 12.1.1 复 Dirac 费米子的双线性流

考虑 $N$ 个手征复费米子 $\psi_i(z)$（$i=1,\ldots,N$），OPE 为 $\psi_i(z)\psi_j^\dagger(w)\sim \delta_{ij}/(z-w)$。构造四个双线性算符 [1, §9.2]：

$$
J(z) = \sum_{i=1}^N :\psi_i^\dagger \psi_i:(z), \qquad J^a(z) = \sum_{i,j} :\psi_i^\dagger\, t^a_{ij}\,\psi_j:(z), \tag{12.1}
$$

其中 $t^a$（$a=1,\ldots,N^2-1$）为 $su(N)$ 生成元，归一化 $\mathrm{tr}(t^a t^b)=\frac12\delta^{ab}$。直接计算 OPE 给出 [1, §9.2]：

$$
J^a(z)\,J^b(w) \sim \frac{k\,\delta^{ab}/2}{(z-w)^2} + \frac{i f^{abc}\,J^c(w)}{z-w}, \tag{12.2}
$$

其中 $f^{abc}$ 为 $su(N)$ 结构常数，$k=1$ 即**水平**。$J$ 自身满足 $J(z)J(w)\sim N/(z-w)^2$，给出 $\widehat{u}(1)$ 代数。

【解读】这给出 **$\widehat{u}(1)\times \widehat{su}(N)_1$ 电流代数**：$N$ 个复费米子等价于 1 个自由玻色子（$\widehat{u}(1)$）加上 $\widehat{su}(N)_1$ WZW 模型——此即**非阿贝尔玻色化**的起点 [1, §9.3]。

### 12.1.2 与第 9 章的衔接

第 9 章已展示 Ising 模型可通过 Majorana 费米子精确求解（参见第 9 章费米化）。单个 Majorana 费米子的双线性 $:\psi\psi:$ 给出 $\widehat{u}(1)$ 的 $c=1/2$ 子结构。本章将这一思想推广到**非阿贝尔**内部对称性，建立完整的电流代数框架 [1, §9.1]。

## 12.2 仿射李代数 $\hat{g}_k$

### 12.2.1 $\widehat{su}(2)_k$ 流 OPE 的完整推导

取 $su(2)$ 生成元 $t^a = \sigma^a/2$，$f^{abc}=\epsilon^{abc}$。设流 $J^a(z)$（$a=1,2,3$）的 OPE 形如 [1, §9.1]：

$$
J^a(z)\,J^b(w) = \frac{k\,\delta^{ab}/2}{(z-w)^2} + \frac{i\epsilon^{abc}\,J^c(w)}{z-w} + \text{reg}. \tag{12.3}
$$

【推导】**水平 $k$ 的起源**。将 (12.3) 展开为 Laurent 模 $J^a(z) = \sum_n J_n^a\, z^{-n-1}$，取围道积分：

$$
[J_m^a, J_n^b] = i\epsilon^{abc}\,J_{m+n}^c + \frac{k}{2}\,m\,\delta^{ab}\,\delta_{m+n,0}. \tag{12.4}
$$

令 $J^\pm = J^1 \pm iJ^2$，$J^3$ 为 Cartan 子代数，则 (12.4) 变为 [2, §13.2]：

$$
[J_m^3, J_n^3] = \frac{k}{2}\,m\,\delta_{m+n,0}, \quad [J_m^3, J_n^\pm] = \pm J_{m+n}^\pm, \quad [J_m^+, J_n^-] = 2J_{m+n}^3 + k\,m\,\delta_{m+n,0}. \tag{12.5}
$$

这就是 **$\widehat{su}(2)_k$ 仿射代数**。中心项 $km/2$ 不可能被重新定义消除（Jacobi 恒等式要求它正比于 $m\delta_{m+n,0}$），正整数 $k$ 称为**水平**（level）。

【解读】$k$ 在物理上是流的**归一化**（或者说 $SU(2)$ 拓扑项的系数）。$k=1$ 对应单个二重态费米子实现；$k>1$ 需要多个费米子或 WZW 场。

### 12.2.2 一般仿射代数 $\hat{g}_k$（陈述）

对任意单李代数 $g$，仿射代数定义为 [1, §9.1；3, §3.7.2]：

$$
[J_m^a, J_n^b] = if^{abc}\,J_{m+n}^c + k\,m\,\kappa^{ab}\,\delta_{m+n,0}, \tag{12.6}
$$

其中 $\kappa^{ab}$ 为 $g$ 的 Killing 型（归一化为长根长度平方 $=2$）。流 OPE：

$$
J^a(z)\,J^b(w) = \frac{k\,\kappa^{ab}}{(z-w)^2} + \frac{if^{abc}\,J^c(w)}{z-w} + \text{reg}. \tag{12.7}
$$

完整推导（含 Killing 型归一化、Dynkin 指标约定）见 [2, Ch13–14]。

### 12.2.3 可积最高权表示

$\widehat{su}(2)_k$ 的最高权表示由 $J_0^3$ 本征值 $j$ 标记。幺正性要求 [1, §14.2；3, §3.7.2]：

$$
j = 0,\;\frac12,\;1,\;\ldots,\;\frac{k}{2}. \tag{12.8}
$$

共 $k+1$ 个可积表示。$j>k/2$ 的表示含负范数态（类似 Virasoro 的 Kac 行列式截断——见第 6 章）。

【物理直觉】$k$ 截断类似于"自旋上限"：$2j\leq k$ 意味着 $k$ 个基本自旋 $1/2$ 的完全对称化已饱和——更多自旋无法加入而不违反仿射约束。融合规则的完整处理留给第 13 章。

## 12.3 Sugawara 构造

### 12.3.1 从 $T$-$J$ OPE 约束出发

要求应力-能量张量 $T(z)$ 满足：$T(z)J^a(w) \sim J^a(w)/(z-w)^2 + \partial J^a(w)/(z-w)$（即 $J^a$ 为权重 1 的初级场）。取 ansatz $T \propto \sum_a :J^a J^a:$，计算 [1, §9.1；2, §14.1]：

【推导】设 $T(z) = \gamma \sum_a :J^a J^a:(z)$。利用 (12.7) 计算 $T(z)J^b(w)$ 的 OPE。注意 $:J^a J^a:$ 与 $J^b$ 的双收缩正比于 $\sum_{a}\kappa^{ab}f^{abc}$（对称 $\times$ 反对称 $= 0$），故**不存在** $(z-w)^{-3}$ 项，中间式为

$$
T(z)\,J^b(w) = \gamma\sum_a\left[\frac{2k\,J^b(w)}{(z-w)^2} + \frac{i f^{abc}\,:\!J^a J^c\!:(w)}{z-w}\right].
$$

双极点来自单收缩 $k\,\kappa^{ab}/(z-w)^2$ 乘以 $:J^a J^a:$ 中两个 $J$ 因子各贡献一次；单极点项用生成元对易关系 $i f^{abc}:\!J^a J^c\!: = \frac{1}{2} i f^{abc}\left[\,:\!J^a J^c\!:\!-\!:\!J^c J^a\!:\,\right] + \cdots$（$f^{abc}$ 对 $a\leftrightarrow c$ 反对称，只有正常序部分的反对称分量有贡献）化为 $\frac{h^\vee J^b}{(z-w)^2} + \frac{\partial J^b}{z-w}$，其中用到关键等式 $\sum_{a,c} f^{abc}f^{acd} = h^\vee\,\kappa^{bd}$（$h^\vee$ 为**对偶 Coxeter 数**；$su(N)$：$h^\vee=N$；$su(2)$：$h^\vee=2$）。合并 $(z-w)^{-2}$ 项系数：

$$
2\gamma(k + h^\vee) = 1 \quad\Longrightarrow\quad \gamma = \frac{1}{2(k+h^\vee)}. \tag{12.9}
$$

### 12.3.2 Sugawara 应力-能量张量与中心荷

$$
\boxed{T(z) = \frac{1}{2(k+h^\vee)}\sum_a :J^a J^a:(z).} \tag{12.10}
$$

计算 $T(z)T(w)$ 的 OPE 给出中心荷 [1, §9.1；2, §14.1]：

$$
c = \frac{k\,\dim g}{k + h^\vee}. \tag{12.11}
$$

**$\widehat{su}(2)_k$**：$\dim g = 3$，$h^\vee = 2$：

$$
c = \frac{3k}{k+2}. \tag{12.12}
$$

$k=1$：$c = 1$；$k=2$：$c = 3/2$；$k\to\infty$：$c\to 3$（经典极限）。

### 12.3.3 验证 $\widehat{su}(2)_1 \cong R=\sqrt{2}$ 紧致玻色子

$k=1$ 时 $c=1$，可积表示 $j=0, 1/2$ 两个。初级场权重 [2, §14.2]：

$$
h_j = \frac{j(j+1)}{k+2} \quad\Longrightarrow\quad h_0 = 0,\quad h_{1/2} = \frac{1/4 \cdot 3/2}{3} = \frac14. \tag{12.13}
$$

这与第 11 章 $R=\sqrt{2}$ 紧致玻色子的自对偶半径处对称性增强为 $\widehat{su}(2)_1$ 完全一致（参见第 11 章紧致化与 T 对偶部分）：在 $R=\sqrt{2}$ 处，顶点算符 $V_{\pm\sqrt{2}}$ 权重 $h=1$，与 $J^\pm$ 一起组成 $\widehat{su}(2)_1$ 三重态。

【解读】Sugawara 构造把**流代数**嵌入 **Virasoro 代数**：仿射对称性蕴含共形对称性，但反过来不成立。$c=k\dim g/(k+h^\vee)$ 永远 $\geq \mathrm{rank}\, g$，故 $c<1$ 不能由单个仿射代数的 Sugawara 构造得到（这正是第 7 章最小模型的来源不同——陪集构造将在第 14 章讨论）[1, §9.3]。

## 12.4 WZW 模型

### 12.4.1 WZW 作用量

WZW 模型是非线性 $\sigma$ 模型的拓扑推广。场 $g(x)\in G$（紧致单李群），作用量 [1, §15.1；6]：

$$
S_{\text{WZW}}[g] = \frac{k}{8\pi}\int_\Sigma d^2x\;\mathrm{tr}(\partial_\mu g^{-1}\partial^\mu g) + k\,\Gamma_{\text{WZ}}[g], \tag{12.14}
$$

其中 Wess-Zumino 项为（$B$ 为以 $\Sigma$ 为边界的三维流形）：

$$
\Gamma_{\text{WZ}}[g] = \frac{1}{12\pi}\int_B d^3y\;\epsilon^{ijk}\,\mathrm{tr}(g^{-1}\partial_i g\;g^{-1}\partial_j g\;g^{-1}\partial_k g). \tag{12.15}
$$

### 12.4.2 水平 $k$ 的量子化

$\Gamma_{\text{WZ}}$ 依赖 $B$ 的选取。若用另一流形 $B'$ 填充 $\Sigma$，则 $B\cup(-B')$ 构成闭三维流形 $S^3$。$\exp(ik\Gamma_{\text{WZ}})$ 的单值性要求 [6]：

$$
k\left[\Gamma_{\text{WZ}}^{(B)} - \Gamma_{\text{WZ}}^{(B')}\right] = k \cdot 2\pi n \quad\Longrightarrow\quad k\in\mathbb{Z}. \tag{12.16}
$$

这本质上是 $\pi_3(G)=\mathbb{Z}$ 的拓扑不变量（瞬子数）。

### 12.4.3 经典运动方程与仿射对称性

运动方程为 $\bar\partial(g^{-1}\partial g) = 0$，解给出全纯流 $J(z) = -k\,\partial g\, g^{-1}$ 与反全纯流 $\bar J(\bar z) = k\,g^{-1}\bar\partial g$ [1, §15.2]。初级场 $\Phi_j(z,\bar z)$（群 $G$ 的表示 $j$ 中的矩阵元）的变换律：

$$
J^a(z)\,\Phi_j(w,\bar w) \sim \frac{-t^a_j\,\Phi_j(w,\bar w)}{z-w}, \tag{12.17}
$$

其中 $t^a_j$ 为表示 $j$ 中的生成元矩阵。这确认 $\Phi_j$ 为仿射初级场 [1, §15.2；2, §15.1]。

### 12.4.4 WZW 作为 RCFT

WZW 模型在正整数水平 $k$ 下有有限个可积表示（(12.8)），融合规则闭合，环面配分函数满足模不变性（第 10 章 RCFT 定义）。$\widehat{su}(2)_k$ 的对角模不变配分函数 [2, §15.3]：

$$
Z = \sum_{j=0}^{k/2} |\chi_j(q)|^2, \tag{12.18}
$$

其中 $\chi_j$ 为仿射特征标。一般模不变分类见第 10 章及 [2, Ch17]。

## 12.5 Knizhnik-Zamolodchikov 方程

### 12.5.1 完整推导

考虑 WZW 初级场 $\Phi_{j_i}(z_i)$ 的 $n$ 点函数。利用 Sugawara 构造 (12.10)：

$$
L_{-1}\Phi_j = \partial\Phi_j = \frac{1}{k+h^\vee}\sum_a J_{-1}^a\,(t^a_j\,\Phi_j). \tag{12.19}
$$

（这里用到 $J_0^a\,\Phi_j = -t^a_j\,\Phi_j$ 以及 $J_{-1}^a$ 将权重 $h\to h+1$。）

对 $\langle\Phi_{j_1}(z_1)\cdots\Phi_{j_n}(z_n)\rangle$，将 $L_{-1}^{(i)}$ 作用于第 $i$ 个场，用 Ward 恒等式（第 3 章）代入 $J_{-1}^a$ 的作用：

$$
\langle J_{-1}^a\,t_i^a\,\Phi_{j_i}(z_i)\prod_{l\neq i}\Phi_{j_l}(z_l)\rangle = \sum_{l\neq i}\frac{t_i^a\otimes t_l^a}{z_i - z_l}\langle\Phi_{j_1}\cdots\Phi_{j_n}\rangle.
$$

定义 $\vec F(z_1,\ldots,z_n)$ 为 $n$ 点函数在张量积空间 $V_{j_1}\otimes\cdots\otimes V_{j_n}$ 中的取值，得 **KZ 方程** [4；1, §15.3]：

$$
\boxed{(k+h^\vee)\,\frac{\partial}{\partial z_i}\,\vec F = \sum_{l\neq i}\frac{\Omega_{il}}{z_i-z_l}\,\vec F,} \tag{12.20}
$$

其中 $\Omega_{il} = \sum_a t_i^a \otimes t_l^a$ 为 Casimir 算符在第 $(i,l)$ 因子上的作用。

【解读】KZ 方程是一阶偏微分方程组（对比 Virasoro 最小模型的二阶 BPZ 方程——第 8 章）。其解空间维数等于**融合规则**给出的独立共形块数 [4]。

### 12.5.2 $\widehat{su}(2)_1$ 四点函数实例

取 $k=1$，$h^\vee=2$，四个 $j=1/2$ 初级场。张量积 $\frac12\otimes\frac12\otimes\frac12\otimes\frac12$ 中，融合规则 $j_1\times j_2 = |j_1-j_2|,\ldots,\min(j_1+j_2, k-j_1-j_2)$，在 $k=1$ 时截断为 $1/2\times 1/2 = 0$。

KZ 方程 (12.20) 化为（$k+h^\vee=3$）：

$$
3\frac{\partial\vec F}{\partial z_i} = \sum_{l\neq i}\frac{\vec\sigma_i\cdot\vec\sigma_l/4}{z_i-z_l}\,\vec F. \tag{12.21}
$$

由于 $k=1$ 时融合规则只允许 $j=0$ 通道，四点函数只有**一个共形块**。利用交叉比 $x = z_{12}z_{34}/(z_{13}z_{24})$，解为 [4；1, §15.3]：

$$
F(x) \propto [x(1-x)]^{-1/2} \cdot \left(\text{单态投影}\right). \tag{12.22}
$$

【验证】在总单态通道上，$\sum_{l\neq i}\Omega_{il} = \frac12\left[(\sum_i t_i)^2 - t_i^2 - (\sum_{l\neq i}t_l)^2\right] = \frac12\left[0 - \frac34 - 3\cdot\frac34\right] = -\frac32$，KZ 方程 (12.21) 化为 $\partial F/\partial z_i = -\frac12\sum_{l\neq i}F/(z_i - z_l)$，解为 $F \propto \prod_{i<j} z_{ij}^{-1/2}$，即约化形式 $F(x) \propto [x(1-x)]^{-1/2}$；$x\to 0$ 行为 $x^{\Delta_0 - 2h} = x^{-1/2}$ 对应单态中间态 $\Delta_0 = 0$ ✓。

这与第 11 章 $R=\sqrt{2}$ 紧致玻色子四点顶点算符关联函数一致——两者描述的是同一 CFT（参见 12.3.3 节的等价性论证）。

## 12.6 自由场表示

### 12.6.1 $\widehat{so}(N)_1$ 的费米子表示

$N$ 个 Majorana 费米子 $\psi_k$（$k=1,\ldots,N$）自然实现 $\widehat{so}(N)_1$ [1, §9.3；2, §15.5]。生成元 $g_{kl} = i\psi_k\psi_l$（$k<l$），水平 $k=1$。

**矢量场**：$V_k = \psi_k$，权重 $h=1/2$。

**旋量场**：$S_\alpha$ 由 $\psi_k$ 的 spin field 构造，权重 [1, §9.3]：

$$
h_{\text{spinor}} = \frac{N}{16}. \tag{12.23}
$$

（$N=2$：$h=1/8$ 对应 Ising $\sigma$；$N=8$：$h=1/2$ 给出 triality。）

**特征标**：用 Jacobi $\theta$ 函数表达 [2, §15.5]：

$$
\chi_{\text{vec}}(q) = \frac12\left[\left(\frac{\theta_3(q)}{\eta(q)}\right)^{N/2} - \left(\frac{\theta_4(q)}{\eta(q)}\right)^{N/2}\right], \tag{12.24}
$$

$$
\chi_{\text{spin}}(q) = \frac12\left(\frac{\theta_2(q)}{\eta(q)}\right)^{N/2}. \tag{12.25}
$$

这些特征标在环面模不变配分函数中起核心作用（对照第 10 章）。

### 12.6.2 Level-1 顶点表示

对任意单李代数 $g$，$\hat{g}_1$ 可用 $\mathrm{rank}\,g$ 个自由玻色子实现，前提是**根格为自对偶（或偶自对偶）格** [1, §9.3]。经典例子：
- $\widehat{su}(2)_1$：$R=\sqrt{2}$ 紧致玻色子（12.3.3 节）；
- $\widehat{su}(N)_1$：$N-1$ 个自由玻色子（$A_{N-1}$ 根格）；
- $\widehat{so}(2N)_1$：$N$ 个自由玻色子（$D_N$ 根格）。

$E_8$ 的根格是自对偶偶格 $\implies$ $\hat{e}_8{}_1$ 可用 8 个自由玻色子实现，$c=8$，是弦论中 $E_8\times E_8$ 异弦的基础 [1, §9.3]。

### 12.6.3 Wakimoto 表示（概览）

$\widehat{su}(2)_k$ 的 **Wakimoto 表示**用一组 $\beta\gamma$ ghost 系统（权重 1, 0）加一个自由玻色子 $\phi$ 实现 [2, §15.7]：

$$
J^+(z) = \beta(z), \quad J^3(z) = :\beta\gamma:(z) + \sqrt{\frac{k+2}{2}}\,i\partial\phi(z), \quad J^-(z) = :\beta\gamma^2:(z) + k\,\partial\gamma(z) + \sqrt{2(k+2)}\,i\gamma\partial\phi(z). \tag{12.26}
$$

此表示将 KZ 方程转化为**自由场积分**（类似第 15 章 Coulomb gas），是计算 WZW 关联函数的有力工具。完整推导见 [2, §15.7]。

## 12.7 凝聚态接口

### 12.7.1 一维自旋链的低能有效理论

**Heisenberg 反铁磁链** $H = J\sum_i \vec S_i\cdot\vec S_{i+1}$（$J>0$，$S=1/2$）：低能有效理论为 $\widehat{su}(2)_1$ WZW 模型（$c=1$）[1, §15.4；5]。自旋算符的低能展开：

$$
S_i^a \sim (-1)^i\, \Phi^a_{\text{staggered}} + J^a_{\text{smooth}}, \tag{12.27}
$$

其中交错部分 $\Phi^a$ 为 WZW 初级场（$j=1/2$，权重 $h=\bar h = 1/4$，$\Delta = 1/2$），平滑部分为流 $J^a$。

**XXZ 链** $H = \sum_i (S_i^x S_{i+1}^x + S_i^y S_{i+1}^y + \Delta\, S_i^z S_{i+1}^z)$：$|\Delta|<1$ 时低能由 $\widehat{u}(1)$ 自由玻色子（Luttinger 液体）描述（参见第 11 章 Luttinger 液体部分），其紧致半径 $R$ 由 $\Delta$ 决定。$\Delta=1$（各向同性点）时 $SU(2)$ 对称性恢复，Luttinger 液体变为 $\widehat{su}(2)_1$ WZW（对应 $R=\sqrt{2}$ 自对偶点）[5]。

### 12.7.2 Kondo 杂质的电流代数

多通道 Kondo 模型 $H = H_{\text{free}} + \lambda\,\vec S_{\text{imp}}\cdot\vec J(0)$ 中，传导电子的自旋流 $\vec J$ 满足 $\widehat{su}(2)_k$（$k$ 为通道数）。Kondo 相互作用可写为**流-自旋耦合** [5]：

$$
H_{\text{int}} = \lambda\,\vec S_{\text{imp}}\cdot\vec J(0). \tag{12.28}
$$

Affleck-Ludwig 方法的核心思想（第 16 章详述）：红外固定点对应边界 CFT 的共形不变边界条件，可由 $\widehat{su}(2)_k$ WZW 的融合规则确定——单通道 $k=1$ 精确屏蔽给出 $\pi/2$ 相移（费米液体），多通道 $k>2s$ 过屏蔽给出**非费米液体**固定点（分数基态简并度 $g = \sin(\pi(2s+1)/(k+2))/\sin(\pi/(k+2))$）[5]。

### 12.7.3 非阿贝尔 FQH 边缘态预告

分数量子霍尔态的边缘激发由手征 CFT 描述。$\widehat{su}(2)_k$ WZW 模型给出 **Read-Rezayi 系列**非阿贝尔 FQH 态的边缘理论（第 14 章详述）：$k=1$ 对应 Halperin 态，$k=2$ 对应 **Moore-Read**（Pfaffian）态，$k=3$ 对应 Fibonacci 任意子态。量子维数 $d_j = S_{0j}/S_{00}$ 直接由模 $S$ 矩阵给出（第 13 章）[5]。

## 12.8 要点总结

1. **电流代数**：流 $J^a(z)$ 的 OPE 定义仿射 Kac-Moody 代数 $\hat{g}_k$（(12.7)），$k\in\mathbb{Z}_{>0}$ 为水平。
2. **Sugawara 构造**：$T = \frac{1}{2(k+h^\vee)}\sum_a :J^a J^a:$（(12.10)），$c = k\dim g/(k+h^\vee)$（(12.11)）。
3. **$\widehat{su}(2)_1 \cong R=\sqrt{2}$ 紧致玻色子**：$c=1$，$j=0,1/2$，与第 11 章自对偶半径一致。
4. **WZW 作用量**：(12.14) 含 WZ 拓扑项，$k$ 量子化（(12.16)）。
5. **KZ 方程**：(12.20) 一阶 PDE 确定 WZW 关联函数。
6. **自由场表示**：费米子 → $\widehat{so}(N)_1$；顶点算符 → $\hat{g}_1$；Wakimoto → 任意 $k$。
7. **凝聚态**：Heisenberg 链 → $\widehat{su}(2)_1$；Kondo → 边界 $\widehat{su}(2)_k$；FQH 边缘 → Read-Rezayi。

## 参考文献（第 12 章）

[1] P. Ginsparg, "Applied Conformal Field Theory", in *Fields, Strings and Critical Phenomena* (Les Houches 1988), arXiv:hep-th/9108028.
[2] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997), Ch13–15.
[3] M. R. Gaberdiel, "An introduction to conformal field theory", *Rep. Prog. Phys.* **63**, 607 (2000), arXiv:hep-th/9910156.
[4] V. G. Knizhnik and A. B. Zamolodchikov, "Current algebra and Wess-Zumino model in two dimensions", *Nucl. Phys.* **B247**, 83 (1984).
[5] I. Affleck, "Conformal field theory approach to the Kondo effect", *Acta Phys. Polon.* **B26**, 1869 (1995), arXiv:cond-mat/9512099.
[6] E. Witten, "Non-abelian bosonization in two dimensions", *Commun. Math. Phys.* **92**, 455 (1984).
[7] H. Sugawara, "A field theory of currents", *Phys. Rev.* **170**, 1659 (1968).
[8] P. Goddard, W. Nahm and D. Olive, "Symmetric spaces, Sugawara's energy momentum tensor in two dimensions and free fermions", *Phys. Lett.* **160B**, 111 (1985).
[9] V. S. Dotsenko, "Solving the SU(2) conformal field theory using the Wakimoto free field representation", *Nucl. Phys.* **B358**, 547 (1991).
[10] P. Christe and R. Flume, "The four-point correlations of all primary operators of the $d=2$ conformally invariant SU(2) $\sigma$-model with Wess-Zumino term", *Nucl. Phys.* **B282**, 466 (1987).

## 练习与检验

12.1 **核心推导**：从费米子 OPE $\psi_i(z)\psi_j^\dagger(w)\sim\delta_{ij}/(z-w)$ 出发，完整计算 $J^a(z)J^b(w)$ 的 OPE（(12.2)），验证水平 $k=1$ 和结构常数项。提示：使用 Wick 定理，注意正常序的双收缩 [1, §9.2]。

12.2 **Sugawara 中心荷**：对 $\widehat{su}(2)_k$，用 (12.10) 计算 $T(z)T(w)$ 的 OPE，显式提取 $c/2$ 项，验证 $c = 3k/(k+2)$。提示：需计算 $\langle:J^a J^a:(z)\;:J^b J^b:(w)\rangle$ 的四点收缩 [2, §14.1]。

12.3 **KZ 方程求解**：对 $\widehat{su}(2)_1$ 四点函数（四个 $j=1/2$），利用交叉比 $x$，从 (12.21) 导出关于 $F(x)$ 的常微分方程，验证解 (12.22) [4；10]。

12.4 **对偶 Coxeter 数**：用 $\sum_{c,d}f^{acd}f^{bcd} = h^\vee\delta^{ab}$ 的定义，验证 $su(2)$：$h^\vee=2$，$su(3)$：$h^\vee=3$，$su(N)$：$h^\vee=N$ [2, §14.1]。

12.5 **特征标与模不变**：对 $\widehat{so}(8)_1$，用 (12.24)–(12.25) 写出三个特征标（矢量、两个旋量），验证 $\chi_{\text{vec}} = \chi_{\text{spinor}}$（$SO(8)$ triality），并构造模不变配分函数 [2, §15.5]。

12.6 （阅读）阅读 Affleck [5] §III–V：理解单通道 Kondo 问题中"completing the square"技巧如何将 $H_{\text{free}} + H_{\text{Kondo}}$ 重写为 $\widehat{su}(2)_1$ 流重新定义 $J^a \to \mathcal{J}^a = J^a + S_{\text{imp}}^a\,\delta(x)$，说明这如何给出 $\pi/2$ 相移。

12.7 （阅读）对照 Ginsparg [1] §9.3 的"conformal embedding"表，列出 $\widehat{su}(4)_1 \cong \widehat{so}(6)_1$ 和 $\widehat{su}(2)_2 \cong \widehat{so}(5)_1$（或 $\widehat{sp}(4)_1$）的等价性，说明它们在凝聚态（自旋-轨道耦合、多通道 Kondo）中的潜在应用。

12.8 **融合规则直觉**：用 $\widehat{su}(2)_k$ 的截断规则 $j_1\times j_2 = |j_1-j_2|,\ldots,\min(j_1+j_2,\,k-j_1-j_2)$，计算 $k=2$ 时 $1\times 1$ 和 $1\times 1/2$ 的融合结果，验证可积表示集合 $\{0, 1/2, 1\}$ 在融合下闭合。说明为什么这保证了 RCFT 的有限性（完整处理见第 13 章）。
