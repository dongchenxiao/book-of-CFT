# 13 WZW 融合规则与量子维数

> 本章把第 12 章 $\widehat{su}(2)_k$ WZW 模型的"可积表示列表"提升为完整的**融合代数**：给出截断融合规则的多种推导（depth rule、Kac-Walton 公式、Verlinde 公式），引入量子维数并显式计算，最终建立与任意子（anyon）拓扑序的精确接口。主要依据：Di Francesco 等 [1] Ch14、Ch16（§14.6 S 矩阵、§16.2 Kac-Walton、§16.3 量子维数、§16.4 depth rule）、Gaberdiel [2] §5（融合规则/Verlinde/量子群）、X.-G. Wen [3]（拓扑序综述）、Knizhnik-Zamolodchikov [4]、Rowell-Stong-Wang [5]（范畴-任意子字典）。

## 13.1 $\widehat{su}(2)_k$ 融合规则

### 13.1.1 有限 $SU(2)$ 表示论回顾

$SU(2)$ 的有限维不可约表示由自旋 $j=0,1/2,1,\ldots$ 标记，张量积分解 [1, §14.3]：

$$
j_1 \otimes j_2 = \bigoplus_{j=|j_1-j_2|}^{j_1+j_2} j, \qquad j_1+j_2-j \in \mathbb{Z}. \tag{13.1}
$$

这是三角不等式，对应 Clebsch-Gordan 级数。

### 13.1.2 水平 $k$ 截断的物理直觉

仿射代数 $\widehat{su}(2)_k$ 的可积表示受 $2j \leq k$ 限制（(12.8)）。融合规则在 (13.1) 基础上增加**上界截断**：$j_1+j_2$ 不能超过 $k$，否则表示"溢出"水平限制。物理图像：$k$ 个基本自旋 $1/2$ 的完全对称张量积已饱和，更高自旋不可实现 [1, §16.1；2, §5.2]。

### 13.1.3 显式截断融合规则

$\widehat{su}(2)_k$ 的融合规则 [1, §16.1；2, (232)]：

$$
j_1 \times j_2 = \bigoplus_{j=|j_1-j_2|}^{\min(j_1+j_2,\,k-j_1-j_2)} j, \tag{13.2}
$$

其中 $j$ 的步长为 1（$j_1+j_2-j \in \mathbb{Z}$）。由 $2j_1, 2j_2 \leq k$ 可证 $|j_1-j_2| \leq \min(j_1+j_2,\, k-j_1-j_2)$ 恒成立——**每对可积表示的融合必非空**（至少含 $j = |j_1-j_2|$ 通道；$j_1 = j_2$ 时即真空通道）。

【例】$k=2$：可积表示 $j=0, 1/2, 1$。

$$
\frac12 \times \frac12 = 0 \oplus 1, \qquad \frac12 \times 1 = \frac12, \qquad 1 \times 1 = 0. \tag{13.3}
$$

注意 $1 \times 1$ 在有限 $SU(2)$ 中应给出 $0 \oplus 1 \oplus 2$，但 $j=2 > k/2 = 1$ 被截断：$j=2$ 经仿射 Weyl 反射 $j \to k+1-j = 1$ 折回并带负号，与有限分解中已有的 $j=1$ 项相消（Kac-Walton 机制，见 13.4.1），故只剩 $j=0$。

### 13.1.4 与第 8 章 Virasoro 融合规则的对照

第 8 章最小模型的融合规则 (8.7) 由两个 Kac 指标 $(r,s)$ 的截断三角不等式给出；$\widehat{su}(2)_k$ 的 (13.2) 是单指标 $j$ 的截断三角不等式。两者结构完全平行——事实上，$\widehat{su}(2)_k$ 通过陪集构造 $\frac{\widehat{su}(2)_k}{\widehat{u}(1)}$ 给出 $c<1$ 最小模型（第 14 章），其融合规则由 (13.2) 降维投影得到 [1, §18.3]。

## 13.2 特征标与模 $S$ 矩阵

### 13.2.1 仿射特征标

$\widehat{su}(2)_k$ 的特征标 [1, §14.4]：

$$
\chi_j(\tau, z) = \frac{\Theta_{2j+1,\,k+2}(\tau, z) - \Theta_{-(2j+1),\,k+2}(\tau, z)}{\eta^3(\tau)}, \tag{13.4}
$$

其中 $\Theta_{m,k}(\tau,z) = \sum_{n\in\mathbb{Z}} q^{k(n+m/(2k))^2} \zeta^{k(n+m/(2k))}$（$\zeta = e^{2\pi i z}$）为广义 theta 函数。$z=0$ 时得标量特征标 $\chi_j(\tau)$。

### 13.2.2 $S$ 矩阵显式公式

在 $\tau \to -1/\tau$（模 S 变换）下，$\chi_j(-1/\tau) = \sum_{\lambda} S_{j\lambda}\,\chi_\lambda(\tau)$。$S$ 矩阵的显式公式 [1, §14.6；§18.3.2]：

$$
S_{j\lambda} = \sqrt{\frac{2}{k+2}}\,\sin\frac{(2j+1)(2\lambda+1)\pi}{k+2}. \tag{13.5}
$$

【推导主线】（黄砖书 §14.6）：

1. 分子 $\Theta_{2j+1,k+2} - \Theta_{-(2j+1),k+2}$ 在 $\tau\to -1/\tau$ 下按 theta 函数的模变换（第 10 章 (10.8) 的推广）给出 Poisson 重求和。
2. 分母 $\eta^3(\tau)$ 的模变换给出 $(-i\tau)^{3/2}$ 因子。
3. 合并后，$\sin$ 函数的离散 Fourier 变换结构自动出现——这就是仿射 Weyl 群在水平 $k+2$ 格上的作用 [1, §14.6]。

【解读】$S$ 矩阵是**实对称酉矩阵**：$S^2 = (ST)^3 = C$（荷共轭矩阵；$\widehat{su}(2)_k$ 中 $C=\mathbb{1}$，因为所有表示自共轭）。这与第 10 章 (10.4) 的框架一致。

## 13.3 Verlinde 公式应用

第 10 章 (10.5) 已给出 Verlinde 公式 [6]：

$$
N_{j_1 j_2}^{\ j_3} = \sum_{\lambda=0}^{k/2} \frac{S_{j_1\lambda}\,S_{j_2\lambda}\,S_{j_3\lambda}}{S_{0\lambda}}. \tag{13.6}
$$

本节用 $S$ 矩阵 (13.5) 重现截断融合规则 (13.2)。

### 13.3.1 $k=1$（$c=1$，两个可积表示 $j=0, 1/2$）

$S$ 矩阵（$k+2=3$）：

$$
S = \sqrt{\frac{2}{3}}\begin{pmatrix} \sin\frac{\pi}{3} & \sin\frac{2\pi}{3} \\ \sin\frac{2\pi}{3} & \sin\frac{4\pi}{3} \end{pmatrix} = \sqrt{\frac{2}{3}}\begin{pmatrix} \frac{\sqrt{3}}{2} & \frac{\sqrt{3}}{2} \\ \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{pmatrix} = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}. \tag{13.7}
$$

Verlinde 计算 $\frac12 \times \frac12$：

$$
N_{1/2,\,1/2}^{\ 0} = \sum_{\lambda=0,1/2} \frac{S_{1/2,\lambda}^2\,S_{0,\lambda}}{S_{0,\lambda}} = \left(\frac{1}{\sqrt{2}}\right)^2 + \left(-\frac{1}{\sqrt{2}}\right)^2 = 1. \tag{13.8}
$$

$$
N_{1/2,\,1/2}^{\ 1/2} = \frac{S_{1/2,0}^2 S_{1/2,0}}{S_{0,0}} + \frac{S_{1/2,1/2}^2 S_{1/2,1/2}}{S_{0,1/2}} = \frac{(1/\sqrt{2})^2 \cdot (1/\sqrt{2})}{1/\sqrt{2}} + \frac{(1/\sqrt{2})^2 \cdot (-1/\sqrt{2})}{1/\sqrt{2}} = \frac12 - \frac12 = 0. \tag{13.9}
$$

结果：

$$
\frac12 \times \frac12 = 0. \tag{13.10}
$$

这与 (13.2) 一致：$\min(1, 1-1) = 0$，故只有 $j=0$（融合范畴 $\{0, 1/2\}$ 只有真空与一个阿贝尔任意子）。

### 13.3.2 $k=2$（$c=3/2$，三个表示 $j=0, 1/2, 1$）

$S$ 矩阵（$k+2=4$）：

$$
S_{j\lambda} = \frac{1}{\sqrt{2}}\sin\frac{(2j+1)(2\lambda+1)\pi}{4}. \tag{13.11}
$$

显式计算：

| $j \backslash \lambda$ | $0$ | $1/2$ | $1$ |
|---|---|---|---|
| $0$ | $\frac{1}{\sqrt2}\sin\frac{\pi}{4}=\frac{1}{2}$ | $\frac{1}{\sqrt2}\sin\frac{\pi}{2}=\frac{1}{\sqrt2}$ | $\frac{1}{\sqrt2}\sin\frac{3\pi}{4}=\frac{1}{2}$ |
| $1/2$ | $\frac{1}{\sqrt2}\sin\frac{\pi}{2}=\frac{1}{\sqrt2}$ | $\frac{1}{\sqrt2}\sin\frac{4\pi}{4}=0$ | $\frac{1}{\sqrt2}\sin\frac{6\pi}{4}=-\frac{1}{\sqrt2}$ |
| $1$ | $\frac{1}{\sqrt2}\sin\frac{3\pi}{4}=\frac{1}{2}$ | $\frac{1}{\sqrt2}\sin\frac{6\pi}{4}=-\frac{1}{\sqrt2}$ | $\frac{1}{\sqrt2}\sin\frac{9\pi}{4}=\frac{1}{2}$ |

完整矩阵（行列序 $j,\lambda \in \{0,1/2,1\}$）：

$$
S = \begin{pmatrix} \frac{1}{2} & \frac{1}{\sqrt{2}} & \frac{1}{2} \\ \frac{1}{\sqrt{2}} & 0 & -\frac{1}{\sqrt{2}} \\ \frac{1}{2} & -\frac{1}{\sqrt{2}} & \frac{1}{2} \end{pmatrix}. \tag{13.12}
$$

可验证 $S\,S^{\mathrm{T}} = \mathbb{1}$（行正交、酉性成立）且 $S^2 = \mathbb{1}$（所有表示自共轭，$C = SS = \mathbb{1}$）。

验证 $\frac12 \times \frac12 = 0 \oplus 1$（(13.3)），用 Verlinde 公式 $N_{ij}^{\ k} = \sum_\lambda S_{i\lambda}S_{j\lambda}\bar{S}_{k\lambda}/S_{0\lambda}$（$S$ 实，$\bar S = S$；行 $S_{1/2,\lambda} = (\frac{1}{\sqrt2}, 0, -\frac{1}{\sqrt2})$，$S_{0,\lambda} = (\frac12, \frac{1}{\sqrt2}, \frac12)$）：

$$
\begin{aligned}
N_{1/2,\,1/2}^{\ 0} &= \sum_{\lambda} \frac{S_{1/2,\lambda}^2\,S_{0,\lambda}}{S_{0,\lambda}} = \left(\tfrac{1}{\sqrt2}\right)^2 + 0 + \left(-\tfrac{1}{\sqrt2}\right)^2 = 1,\\[2pt]
N_{1/2,\,1/2}^{\ 1/2} &= \sum_{\lambda} \frac{S_{1/2,\lambda}^2\,S_{1/2,\lambda}}{S_{0,\lambda}} = \frac{\frac12\cdot\frac{1}{\sqrt2}}{\frac12} + 0 + \frac{\frac12\cdot\left(-\frac{1}{\sqrt2}\right)}{\frac12} = \frac{1}{\sqrt2} - \frac{1}{\sqrt2} = 0,\\[2pt]
N_{1/2,\,1/2}^{\ 1} &= \sum_{\lambda} \frac{S_{1/2,\lambda}^2\,S_{1,\lambda}}{S_{0,\lambda}} = \frac{\frac12\cdot\frac12}{\frac12} + 0 + \frac{\frac12\cdot\frac12}{\frac12} = 1,
\end{aligned} \tag{13.13}
$$

即 $\frac12 \times \frac12 = 0 \oplus 1$，与 (13.3) 一致。

【解读】更简洁的验证：利用 $S$ 对角化融合矩阵的性质。定义融合矩阵 $(N_{j_1})_{j_2}^{\ j_3} = N_{j_1 j_2}^{\ j_3}$，则 Verlinde 公式等价于 [1, §10.8.2]：

$$
N_j = S\,\Lambda_j\,S^{-1}, \qquad (\Lambda_j)_{\lambda\lambda} = \frac{S_{j\lambda}}{S_{0\lambda}}. \tag{13.14}
$$

对 $k=2$，$j=1/2$：$\Lambda_{1/2} = \mathrm{diag}\left(\frac{S_{1/2,0}}{S_{0,0}}, \frac{S_{1/2,1/2}}{S_{0,1/2}}, \frac{S_{1/2,1}}{S_{0,1}}\right) = \mathrm{diag}(\sqrt{2},\,0,\,-\sqrt{2})$。

$N_{1/2}$ 的特征值为 $\sqrt{2}, 0, -\sqrt{2}$，迹为 0，行列式为 0。直接计算：

$$
N_{1/2} = \begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} \quad\Longrightarrow\quad (N_{1/2})^2 = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 2 & 0 \\ 1 & 0 & 1 \end{pmatrix} = N_0 + N_1. \tag{13.15}
$$

即 $\frac12 \times \frac12 = 0 \oplus 1$——完全正确。

### 13.3.3 $k=3$（$c=9/5$，四个表示 $j=0, 1/2, 1, 3/2$）

$S$ 矩阵（$k+2=5$）：$S_{j\lambda} = \sqrt{\frac{2}{5}}\sin\frac{(2j+1)(2\lambda+1)\pi}{5}$。

$$
S = \sqrt{\frac{2}{5}}\begin{pmatrix} s_1 & s_2 & s_2 & s_1 \\ s_2 & s_1 & -s_1 & -s_2 \\ s_2 & -s_1 & -s_1 & s_2 \\ s_1 & -s_2 & s_2 & -s_1 \end{pmatrix}, \qquad s_1 = \sin\frac{\pi}{5},\;\; s_2 = \sin\frac{2\pi}{5}. \tag{13.16}
$$

化简依据：$\sin\frac{3\pi}{5} = s_2$、$\sin\frac{4\pi}{5} = s_1$、$\sin\frac{6\pi}{5} = -s_1$、$\sin\frac{8\pi}{5} = -s_2$、$\sin\frac{9\pi}{5} = -s_1$、$\sin\frac{12\pi}{5} = s_2$、$\sin\frac{16\pi}{5} = -s_1$。可验证行正交：$S\,S^{\mathrm{T}} = \mathbb{1}$。

验证 $1 \times 1$（(13.2)：$\min(2, 3-2) = 1$，故 $1\times 1 = 0 \oplus 1$）：

$\Lambda_1 = \mathrm{diag}\left(\frac{S_{1,0}}{S_{0,0}},\; \frac{S_{1,1/2}}{S_{0,1/2}},\; \frac{S_{1,1}}{S_{0,1}},\; \frac{S_{1,3/2}}{S_{0,3/2}}\right) = \mathrm{diag}\left(\frac{s_2}{s_1},\; -\frac{s_1}{s_2},\; -\frac{s_1}{s_2},\; \frac{s_2}{s_1}\right)$（逐项用 (13.16) 的行 1 除以行 0）。

注意 $2\cos\frac{\pi}{5} = \phi = \frac{1+\sqrt{5}}{2}$（黄金比），$\frac{\sin\frac{2\pi}{5}}{\sin\frac{\pi}{5}} = 2\cos\frac{\pi}{5} = \phi$，$\frac{\sin\frac{\pi}{5}}{\sin\frac{2\pi}{5}} = 1/\phi = \phi - 1$。

$$
\Lambda_1 = \mathrm{diag}(\phi,\,-1/\phi,\,-1/\phi,\,\phi). \tag{13.17}
$$

$N_1^2 = S\Lambda_1^2 S^{-1}$ 的特征值为 $\phi^2,\, 1/\phi^2,\, 1/\phi^2,\, \phi^2$。利用 $\phi^2 = \phi + 1$，可验证 $1\times 1 = 0 + 1$（$N_1^2$ 第 0 行 $= (1,0,1,0)$），与 (13.2) 一致。

## 13.4 一般方法：Kac-Walton 公式与深度规则

### 13.4.1 Kac-Walton 公式

对一般仿射代数 $\hat{g}_k$，融合规则由 **Kac-Walton 公式**给出 [1, §16.2；7, 8]：

$$
N_{\lambda\mu}^{\ \nu} = \sum_{w \in \hat{W}} \det(w)\; m_{\mu}^{\,k}\!\left(w(\lambda + \rho) - \rho - \nu\right), \tag{13.18}
$$

其中 $\hat{W}$ 为仿射 Weyl 群，$\rho$ 为 Weyl 向量，$m_\mu^k$ 为水平 $k$ 的仿射权格上的 multiplicity 函数（有限 $g$ 的权多重性在仿射格上的周期化）。

【算法】(1) 计算有限 $g$ 的张量积 $\lambda \otimes \mu$；(2) 对每个出现的权 $\nu'$，用仿射 Weyl 群反射将其折回**可积域**（alcove）；(3) 每次反射贡献 $\det(w) = \pm 1$ 的符号；(4) 若 $\nu'$ 落在 alcove 边界上则抵消为零。

对 $\widehat{su}(2)_k$：alcove 为 $j \in \{0, 1/2, \ldots, k/2\}$，仿射 Weyl 群由 $j \to k+1-j$（关于 $k/2+1/2$ 的反射）生成。反射把 (13.1) 中超出 $k/2$ 的自旋折回，并贡献负号——最终给出 (13.2)。

### 13.4.2 深度规则

**深度规则**（depth rule）是融合规则的等价表述，由三点函数的零向量条件导出 [1, §16.4；2, §5.2]：

对 $\widehat{su}(2)_k$，三点函数 $\langle \Phi_{j_1}\Phi_{j_2}\Phi_{j_3}\rangle$ 非零的充要条件 [1, (16.83)/(16.86)；su(2) 情形 (16.91)–(16.97)]：

$$
j_1 + j_2 + j_3 \leq k, \qquad j_i + j_j \geq j_k \quad (\text{三角不等式}). \tag{13.19}
$$

第一个条件即"深度约束"：$j_1+j_2+j_3$ 不能超过水平 $k$。这与 (13.2) 等价（将 $j_3 \leq k-j_1-j_2$ 重排即得上界）。

【解读】深度规则的物理起源：仿射初级场的"零向量"（null state）条件类似于第 8 章 Virasoro 退化场的奇异向量条件，但由仿射代数 $\hat{g}$ 而非 Virasoro 代数生成。

### 13.4.3 对一般 $g$ 的推广

对任意单李代数 $g$，Kac-Walton 公式的 alcove 由**水平 $k$ 的仿射 Weyl 群**定义：可积权 $\lambda$ 满足 $(\lambda, \theta) \leq k$（$\theta$ 为最高根）。融合的**平凡上界**（必要条件）为：

$$
(\lambda + \mu + \nu^*, \theta) \leq 2k, \tag{13.20}
$$

其中 $\nu^*$ 为 $\nu$ 的共轭表示（$\widehat{su}(2)_k$ 情形 $(\lambda,\theta)=2j$，回到 (13.19) 的 $j_1+j_2+j_3 \leq k$）。一般的深度规则还含**深度参数** $d'$（$0 \leq d' \leq k$），上式只是 $d' = k$ 的平凡端 [1, (16.83)]。

## 13.5 量子维数

### 13.5.1 定义

量子维数 $d_\lambda$ 是融合代数 $\mathcal{F}$ 的**Perron-Frobenius 特征值** [2, (286)–(287)；1, §16.3]：

$$
d_\lambda\, d_\mu = \sum_\nu N_{\lambda\mu}^{\ \nu}\, d_\nu, \qquad d_\lambda > 0. \tag{13.21}
$$

等价地，$d_\lambda$ 是融合矩阵 $N_\lambda$ 的最大本征值。由 Verlinde 公式 (13.6) 直接得到 [1, (16.59)；2, (287)]：

$$
\boxed{d_\lambda = \frac{S_{\lambda 0}}{S_{00}}.} \tag{13.22}
$$

【推导】将 Verlinde 公式 $\sum_\nu N_{\lambda\mu}^{\ \nu}\,S_{\nu\rho}/S_{0\rho} = (S_{\lambda\rho}/S_{0\rho})(S_{\mu\rho}/S_{0\rho})$ 取 $\rho = 0$，左端即 $\sum_\nu N_{\lambda\mu}^{\ \nu}\,d_\nu$，右端 $d_\lambda d_\mu$。

### 13.5.2 $\widehat{su}(2)_k$ 的显式量子维数

代入 $S$ 矩阵 (13.5)：

$$
\boxed{d_j = \frac{\sin\frac{(2j+1)\pi}{k+2}}{\sin\frac{\pi}{k+2}}.} \tag{13.23}
$$

【例】$k=1$：$d_0 = 1$，$d_{1/2} = \frac{\sin(\pi/1.5)}{\sin(\pi/3)} = \frac{\sin(2\pi/3)}{\sin(\pi/3)} = 1$。

$k=2$：$d_0 = 1$，$d_{1/2} = \frac{\sin(\pi/2)}{\sin(\pi/4)} = \frac{1}{1/\sqrt{2}} = \sqrt{2}$，$d_1 = \frac{\sin(3\pi/4)}{\sin(\pi/4)} = 1$。

$k=3$：$d_0 = 1$，$d_{1/2} = \frac{\sin(2\pi/5)}{\sin(\pi/5)} = 2\cos\frac{\pi}{5} = \phi = \frac{1+\sqrt{5}}{2} \approx 1.618$，$d_1 = \frac{\sin(3\pi/5)}{\sin(\pi/5)} = \frac{\sin(2\pi/5)}{\sin(\pi/5)} = \phi$，$d_{3/2} = 1$。

### 13.5.3 求和律

量子维数满足融合代数同态 [1, §16.3]：

$$
d_{j_1}\, d_{j_2} = \sum_j N_{j_1 j_2}^{\ j}\, d_j. \tag{13.24}
$$

【验证】$k=2$，$j_1 = j_2 = 1/2$：

左端：$d_{1/2}^2 = (\sqrt{2})^2 = 2$。

右端：$N_{1/2,1/2}^{\ 0}\,d_0 + N_{1/2,1/2}^{\ 1}\,d_1 = 1\cdot 1 + 1\cdot 1 = 2$。 $\checkmark$

$k=3$，$j_1=j_2=1/2$：$\phi^2 = \phi + 1$；$1/2 \times 1/2 = 0 \oplus 1$（$\min(1, 3-1) = 1$），$d_0 + d_1 = 1 + \phi = \phi^2$。 $\checkmark$

### 13.5.4 $q$-数公式（一般 $g$）

对一般仿射代数 $\hat{g}_k$，量子维数的 **$q$-dimension 公式** [1, (16.66)/(16.69)]：

$$
D_\lambda = \prod_{\alpha > 0} \frac{[(\lambda + \rho, \alpha)]_q}{[(\rho, \alpha)]_q}, \qquad q = e^{i\pi/(k+h^\vee)}, \quad [x]_q = \frac{q^x - q^{-x}}{q - q^{-1}}. \tag{13.25}
$$

对 $\widehat{su}(2)_k$：正根只有 $\alpha$（$(\alpha,\alpha)=2$），$\rho = 1/2$，$(\lambda, \alpha) = 2j$：

$$
D_j = \frac{[2j+1]_q}{[1]_q} = \frac{\sin\frac{(2j+1)\pi}{k+2}}{\sin\frac{\pi}{k+2}} = d_j. \tag{13.26}
$$

这与 (13.23) 一致。$q$-数公式本质上是 **Weyl 维数公式**的量子变形（$q \to 1$ 时回到有限 $g$ 的维数公式）[1, §16.3]。

## 13.6 任意子接口（本章高潮）

### 13.6.1 融合范畴与任意子融合

2+1 维拓扑序的准粒子激发（**任意子**）构成**融合范畴**（fusion category）$\mathcal{C}$ [3；5]：

- **对象**：任意子类型 $a, b, c, \ldots$（含真空 $1$）；
- **融合规则**：$a \times b = \sum_c N_{ab}^{\ c}\, c$（$N_{ab}^{\ c} \in \mathbb{Z}_{\geq 0}$）；
- **量子维数**：$d_a = S_{a0}/S_{00}$（由范畴的 $S$ 矩阵定义）；
- **总维数**：$\mathcal{D} = \sqrt{\sum_a d_a^2}$。

RCFT 的手征数据（可积表示 + 融合规则 + $S$ 矩阵 + $F, R$ 符号）直接定义融合范畴 [5]。

### 13.6.2 $d > 1$ 与非阿贝尔统计

- $d_a = 1$：阿贝尔任意子（交换两个任意子只产生相位 $e^{i\theta}$）；
- $d_a > 1$：**非阿贝尔任意子**（交换产生 $d_a \times d_a$ 矩阵作用于简并基态空间）[3, §III]。

量子维数 $d_a$ 度量的是任意子 $a$ 的"内部态空间维度"——多个 $a$ 的融合简并度按 $d_a^n$ 增长。

### 13.6.3 实例一：$\widehat{su}(2)_1$ / Ising 任意子

$\widehat{su}(2)_1$（$c=1$）有 2 个表示 $j=0, 1/2$。但凝聚态物理中更相关的是 **Ising 拓扑序**，其任意子类型为 $1, \psi, \sigma$，对应 Ising CFT 的三个初级场（第 9 章）：

| 任意子 | 共形权重 $h$ | 量子维数 | 融合规则 |
|---|---|---|---|
| $1$（真空） | $0$ | $1$ | 平凡 |
| $\psi$（Majorana 费米子） | $1/2$ | $1$ | $\psi \times \psi = 1$ |
| $\sigma$（旋量 / Majorana 零模） | $1/16$ | $\sqrt{2}$ | $\sigma \times \sigma = 1 + \psi$ |

量子维数 $d_\sigma = \sqrt{2}$（非整数 ⟹ **非阿贝尔**）。这对应 **Moore-Read Pfaffian 态**（$\nu = 5/2$ FQH）的任意子 [9]。

总维数：$\mathcal{D} = \sqrt{1^2 + 1^2 + (\sqrt{2})^2} = \sqrt{4} = 2$。

**拓扑纠缠熵**（第 22 章 (22.2)）[3；10]：

$$
\gamma_{\text{topo}} = \ln \mathcal{D} = \ln 2. \tag{13.27}
$$

### 13.6.4 实例二：$\widehat{su}(2)_3$ 整数自旋子范畴与 Fibonacci 任意子

Fibonacci 任意子理论 **Fib** **不是** $\widehat{su}(2)_2$ 的子范畴：$\{0, 1/2\}$ 不闭合（$\frac12\times\frac12 = 0\oplus 1$ 溢出集外），且 $d_{1/2} = \sqrt{2} \neq \phi$。正确出处是 $\widehat{su}(2)_3$（$c=9/5$，可积表示 $j = 0, 1/2, 1, 3/2$）的**整数自旋子范畴** $\{0, 1\} \cong SO(3)_3$ [5]：

| 任意子 | 对应表示 | 量子维数 | 融合规则 |
|---|---|---|---|
| $1$（真空 $\leftrightarrow j=0$） | $j=0$ | $1$ | 平凡 |
| $\tau$（Fibonacci $\leftrightarrow j=1$） | $j=1$ | $\phi = \frac{1+\sqrt{5}}{2}$（13.5.2 已算） | $\tau \times \tau = 1 + \tau$ |

闭合性：$1 \times 1 = 0 \oplus 1$（(13.2)：$\min(2,\, 3-2) = 1$），不溢出子范畴。验证：$d_\tau^2 = \phi^2 = \phi + 1 = d_{\mathbf{1}} + d_\tau$（$\mathbf{1}$ 为真空任意子，$d_{\mathbf{1}} = 1$）。 $\checkmark$

$d_\tau = \phi \approx 1.618$（非整数，非阿贝尔）。总维数 $\mathcal{D}_{\text{Fib}} = \sqrt{1 + \phi^2} = \sqrt{2+\phi} = \sqrt{\frac{5+\sqrt{5}}{2}}$。

**拓扑纠缠熵**：

$$
\gamma_{\text{topo}}^{\text{Fib}} = \ln \mathcal{D}_{\text{Fib}} = \frac{1}{2}\ln(1+\phi^2) = \frac{1}{2}\ln\frac{5+\sqrt{5}}{2} \approx 0.643. \tag{13.28}
$$

与 13.6.3 对照：Ising 任意子理论 = $\widehat{su}(2)_2$ 的**全范畴**（$j = 0, 1/2, 1 \leftrightarrow 1, \psi, \sigma$），而 Fibonacci = $\widehat{su}(2)_3$ 的整数自旋**子范畴**（$\cong SO(3)_3$）——两者水平不同、取法也不同。

Fibonacci 任意子是**通用拓扑量子计算**的最低要求：仅用 Fibonacci 任意子的编织（braiding）即可近似任意量子门 [5；11]。

### 13.6.5 $\widehat{su}(2)_3$ 与 Read-Rezayi $Z_3$ 态

$\widehat{su}(2)_3$（$c=9/5$）有 4 个表示 $j=0, 1/2, 1, 3/2$。其任意子内容对应 **Read-Rezayi $Z_3$ 态**（$\nu=12/5$ FQH 候选）[9]。量子维数 $d_{1/2} = d_1 = \phi$ 暗示非阿贝尔统计（详见第 14 章仿费米子构造）。其整数自旋子范畴 $\{0,1\}$ 正是 13.6.4 的 Fibonacci 理论——即 Fibonacci 任意子含于 $\text{RR}_3$ 的准空穴激发谱。

### 13.6.6 总维数与拓扑纠缠熵

对任意 $\widehat{su}(2)_k$，总维数 [3；10]（Wen 拓扑相综述 [3]；Kitaev-Preskill [10]）：

$$
\mathcal{D}^2 = \sum_{j=0}^{k/2} d_j^2 = \frac{1}{\sin^2\frac{\pi}{k+2}}\sum_{n=1}^{k+1}\sin^2\frac{n\pi}{k+2} = \frac{k+2}{2\sin^2\frac{\pi}{k+2}}. \tag{13.29}
$$

【推导】$j$ 以半整数步长从 $0$ 取到 $k/2$，故 $2j+1$ 遍历 $1$ 到 $k+1$ 的**全部整数**（并非只有奇数）；利用 $\sum_{n=1}^{N-1}\sin^2\frac{n\pi}{N} = \frac{N}{2}$（$N = k+2$）即得。自检：$k=1 \to \mathcal{D}^2 = 2$（$\mathcal{D} = 2$，Ising，与 13.6.3 一致）；$k=2 \to \mathcal{D}^2 = 4$；$k=3 \to \mathcal{D}^2 = 2 + 2\phi^2 \approx 7.236$。

拓扑纠缠熵（第 22 章 (22.2)）：

$$
\gamma_{\text{topo}} = \ln \mathcal{D} = \frac{1}{2}\ln\frac{k+2}{2\sin^2\frac{\pi}{k+2}}. \tag{13.30}
$$

## 13.7 预告：$Z_k$ 任意子与 Read-Rezayi 系列

第 14 章将通过**陪集构造**与**仿费米子（parafermion）**实现 $Z_k$ 广义统计。$Z_k$ 仿费米子 CFT 的中心荷 $c = \frac{2(k-1)}{k+2}$，其融合规则与 $\widehat{su}(2)_k$ 密切相关（通过 $\widehat{su}(2)_k / \widehat{u}(1)$ 陪集）。Read-Rezayi FQH 序列的边缘态正是这些 $Z_k$ CFT [9；12]。

## 13.8 要点总结

1. **$\widehat{su}(2)_k$ 融合规则** (13.2)：截断三角不等式 $\min(j_1+j_2, k-j_1-j_2)$。
2. **$S$ 矩阵** (13.5)：$\sin$ 函数的离散 Fourier 结构；$S$ 酉且对称。
3. **Verlinde 公式** (13.6)：$S$ 矩阵对角化融合矩阵，$k=1,2,3$ 三个实例完整验证。
4. **Kac-Walton 公式** (13.18)：仿射 Weyl 群反射算法；**深度规则** (13.19) 等价表述。
5. **量子维数** (13.22)–(13.23)：$d_j = S_{j0}/S_{00}$，$q$-数公式 (13.25)，求和律 (13.24)。
6. **任意子接口**：Ising = $\widehat{su}(2)_2$ 全范畴（$d_\sigma=\sqrt{2}$）、Fibonacci = $\widehat{su}(2)_3$ 整数自旋子范畴 $\cong SO(3)_3$（$d_\tau=\phi$）；总维数 (13.29)；拓扑纠缠熵 (13.30)。
7. 非阿贝尔统计 ⟺ $d>1$；通用量子计算 ⟺ Fibonacci 任意子。

## 参考文献（第 13 章）

[1] P. Di Francesco, P. Mathieu and D. Sénéchal, *Conformal Field Theory* (Springer, 1997), Ch14, Ch16.
[2] M. R. Gaberdiel, "An introduction to conformal field theory", *Rep. Prog. Phys.* **63**, 607 (2000), arXiv:hep-th/9910156, §5.
[3] X.-G. Wen, "Zoo of quantum-topological phases of matter", *Rev. Mod. Phys.* **89**, 041004 (2017), arXiv:1610.03911.
[4] V. G. Knizhnik and A. B. Zamolodchikov, "Current algebra and Wess-Zumino model in two dimensions", *Nucl. Phys.* **B247**, 83 (1984).
[5] E. Rowell, R. Stong and Z. Wang, "On classification of modular tensor categories", *Commun. Math. Phys.* **292**, 343 (2009), arXiv:0712.1377.
[6] E. Verlinde, "Fusion rules and modular transformations in 2D conformal field theory", *Nucl. Phys.* **B300**, 360 (1988).
[7] V. G. Kac, "Infinite-dimensional Lie algebras", 3rd ed. (Cambridge Univ. Press, 1990).
[8] M. A. Walton, "Fusion rules in Wess-Zumino-Witten models", *Nucl. Phys.* **B340**, 777 (1990).
[9] N. Read and E. Rezayi, "Beyond paired quantum Hall states: Parafermions and incompressible states in the first excited Landau level", *Phys. Rev.* **B59**, 8084 (1999), arXiv:cond-mat/9809384.
[10] A. Kitaev and J. Preskill, "Topological entanglement entropy", *Phys. Rev. Lett.* **96**, 110404 (2006), arXiv:hep-th/0510092.
[11] M. H. Freedman, A. Kitaev, M. J. Larsen, Z. Wang, et al., "Topological quantum computation", *Bull. Amer. Math. Soc.* **40**, 31 (2003), arXiv:quant-ph/0101025.
[12] G. Moore and N. Read, "Nonabelions in the fractional quantum Hall effect", *Nucl. Phys.* **B360**, 362 (1991).
[13] P. Furlan, A. C. Ganchev and V. B. Petkova, "Quantum groups and fusion rules multiplicities", *Nucl. Phys.* **B343**, 205 (1990).
[14] J. Fuchs and P. van Driel, "WZW fusion rules, quantum groups, and the modular matrix S", *Nucl. Phys.* **B346**, 632 (1990).

## 练习与检验

13.1 **（核心推导）** 从有限 $SU(2)$ 的 Clebsch-Gordan 规则 (13.1) 出发，加入水平 $k$ 截断，导出 (13.2)。对 $k=4$，计算 $3/2 \times 1$ 和 $3/2 \times 3/2$ 的融合结果，验证闭合性。

13.2 **$S$ 矩阵验证**：对 $k=2$，显式计算 $S$ 矩阵 (13.12)，验证 $S^2 = \mathbb{1}$（$SU(2)$ 表示自共轭）和 $S$ 的酉性。

13.3 **Verlinde 完整计算**：用 (13.6) 和 $S$ 矩阵 (13.12)，完整计算 $k=2$ 的全部融合系数 $N_{j_1 j_2}^{\ j_3}$，列出融合表，与 (13.3) 对照。

13.4 **量子维数求和律**：对 $k=3$，验证 $d_{1/2}\cdot d_1 = d_{1/2} + d_{3/2}$（即 $\phi \cdot \phi = \phi + 1$），并验证 $1/2 \times 1 = 1/2 \oplus 3/2$ 的融合规则与 (13.24) 一致。

13.5 **深度规则**：用深度规则 (13.19) 判断以下三点函数在 $\widehat{su}(2)_4$ 中是否非零：(a) $(j_1,j_2,j_3) = (1, 1, 2)$；(b) $(1, 3/2, 3/2)$；(c) $(2, 2, 2)$。

13.6 **Kac-Walton 算法**：对 $\widehat{su}(2)_2$，用 Kac-Walton 反射方法计算 $1 \times 1$：先求有限 $SU(2)$ 的 $1\otimes 1 = 0\oplus 1\oplus 2$，再把 $j=2$ 反射（$j \to k+1-j = 3-2 = 1$，符号为 $-1$），得 $0\oplus 1 - 1 = 0$，故 $1\times 1 = 0$。

13.7 **Ising 任意子**：(a) 用 Ising CFT 的 $S$ 矩阵（从第 10 章练习 10.2 取）计算 $d_1, d_\psi, d_\sigma$；(b) 验证 $\mathcal{D}=2$；(c) 计算拓扑纠缠熵 $\gamma_{\text{topo}}$。

13.8 **总维数公式**：证明 (13.29)：注意 $j$ 取半整数步长（$j = 0, 1/2, 1, \ldots, k/2$）时 $2j+1$ 遍历 $1$ 到 $k+1$ 的**全部整数**，利用恒等式 $\sum_{n=1}^{N-1} \sin^2\frac{n\pi}{N} = \frac{N}{2}$（$N = k+2$），导出 $\mathcal{D}^2 = \frac{k+2}{2\sin^2(\pi/(k+2))}$。提示：令 $\theta = \pi/(k+2)$，用 $\sin^2 x = (1-\cos 2x)/2$ 和等差余弦求和公式。
