# 共形场论教材（相变方向）— 说明文件

> 本目录是一本面向**凝聚态物理方向研究生**的 CFT 教材，以**相变（临界现象）**为主线，并大幅扩充**现代内容**（纠缠熵、数值共形 bootstrap、非平衡 CFT、全息、W 代数与对数 CFT）。全部内容依据**直接英文文献**，正文采用正式学术引用格式（作者, 标题, 期刊/arXiv），不依赖任何二手中文材料。

## 关于本教材

- 本教材由 AI 辅助生成（opencode + DeepSeek/GLM/Qwen 协作完成），内容以英文原文文献为准整理，难免存在错漏，欢迎批评指正：dcx2013@mail.ustc.edu.cn。
- 后续计划在此基础上进行人工校订与补充。
- **版权声明**：本教材仅供个人学习使用，禁止商业使用。

## 目录

| 文件 | 章 | 内容 | 主要文献依据 |
|------|----|------|-------------|
| 00-序言.md | 00 | 写作动机、引用约定、全书地图 | 全部文献索引 |
| 01-临界现象与统计力学预备.md | 01 | 配分函数、临界指数、RG、标度极限 | Cardy 0807.3472；Qualls 1511.04074 L1；Wilson-Kogut |
| 02-共形对称性.md | 02 | 共形群 d维→2D、Witt 代数、关联函数形式 | Ginsparg；Di Francesco Ch4–5；Qualls L2–3 |
| 03-OPE与Ward恒等式.md | 03 | T(z)、OPE、初级场、Ward 恒等式、自由标量 | Tong Ch4；Cardy §3；Ribault §2.2 |
| 04-中心荷与Virasoro代数.md | 04 | TT OPE、Virasoro 推导、c 的四种含义 | Tong；Di Francesco；Qualls L6；Cardy 1986 |
| 05-径向量子化与态算子对应.md | 05 | 径向量子化、态-算子、自由玻色/费米子 | Tong；Simmons-Duffin §6–7 |
| 06-表示论与Kac行列式.md | 06 | Verma 模、Kac 行列式、幺正性离散系列 | Di Francesco Ch7；FQS 1984 |
| 07-最小模型.md | 07 | Ising/三临界Ising/Potts/Yang-Lee/RSOS/O(n) | Di Francesco；Ginsparg §5；Qualls L4.5 |
| 08-微分方程与融合规则.md | 08 | BPZ 方程、融合规则、共形块、bootstrap 雏形 | Ribault §2–3；Di Francesco Ch8；BPZ 1984 |
| 09-Ising模型完整解.md | 09 | 格点 Ising→费米化→玻色化→环面（大作业） | Di Francesco Ch12；Onsager 1944 |
| 10-模不变性与环面.md | 10 | 环面、模群、θ-η 函数、对角不变、Verlinde | Di Francesco Ch10；Qualls L5；Verlinde 1988 |
| 11-自由玻色子与c1理论.md | 11 | 紧致玻色子、T 对偶、环面配分函数、轨形、Luttinger、FQH 边缘 | Di Francesco §6.3.5/§10.4/§17.B；Ginsparg hep-th/9108028 |
| 12-电流代数与WZW模型.md | 12 | 仿射 Kac-Moody 代数、Sugawara、WZW 作用量、KZ 方程、自旋链 | Ginsparg hep-th/9108028；Di Francesco Ch13–15 |
| 13-WZW融合规则与量子维数.md | 13 | 截断融合、S 矩阵、Verlinde、量子维数、拓扑纠缠熵 | Di Francesco Ch14/Ch16；Gaberdiel hep-th/9910156 §5 |
| 14-陪集构造与仿费米子.md | 14 | GKO 陪集、最小模型实现、仿费米子、Moore-Read/Read-Rezayi 边缘 | Di Francesco Ch18；Ginsparg hep-th/9108028 |
| 15-CoulombGas与loop模型.md | 15 | 背景电荷、屏蔽、Dotsenko-Fateev、height/loop | Di Francesco Ch9；Cardy §6；Nienhuis |
| 16-有限尺寸与边界CFT.md | 16 | 圆柱能谱、边界条件、Cardy 条件、**Kondo**、SLE | Affleck Kondo；Cardy §7；Cardy 1989 |
| 17-纠缠熵.md | 17 | Rényi、n叶曲面、twist 场、单/多区间、纠缠谱、淬火、测量 | **Calabrese-Cardy 0905.4013** |
| 18-共形bootstrap与3DIsing.md | 18 | 交叉对称、共形块、SDP、3D Ising、O(N) | **PRV 1805.04405**；Simmons-Duffin 1602.07982 |
| 19-非平衡CFT与量子淬火.md | 19 | 分割法、NECFT、能量/电荷输运、SCGF、缺陷 | **Bernard-Doyon 1603.07765** |
| 20-全息CFT与量子物质.md | 20 | GKPW、RT 纠缠熵、量子临界输运、BTZ/Cardy、Kerr/CFT | **HLS 1612.07324**；Harlow 1802.01040；Carlip；Compère |
| 21-扩展对称性W代数与对数CFT.md | 21 | W₃、三态 Potts 的 W 对称、渗流 LCFT、辛费米子 | **Bouwknegt-Schoutens 9210010**；**Creutzig-Ridout 1303.0847** |
| 22-与拓扑序的衔接.md | 22 | 边缘=手征CFT、热霍尔、拓扑纠缠熵、融合范畴 | Wen Zoo；Kong-Zhang |
| 附录A-必背公式速查表.md | 附录 | 全部核心公式一张表 | — |

## 使用说明

1. **顺序阅读**：按 00 → 01 → … → 22 的顺序；**11–14 章为 WZW 主线新增**（插在 10 与 15 之间读：电流代数→WZW→融合/量子维数→陪集/仿费米子），衔接 Virasoro 主线与拓扑序应用；18–21 章为现代内容，可与 17 章连读（也可按兴趣跳读）。
2. **推导优先**：每章"推导"段落为完整推演，建议先自己推再看。
3. **引用对照**：正文 [n] 引用 + 每章末"参考文献"列表给出正式出处（期刊、卷、页、年份、arXiv）；需要更细致讨论时查阅各章末参考文献所列原始文献。
4. **练习检验**：每章末尾"练习与检验"做完再进下一章；附录 A 为最终速查表。

## 文献库

配套文献库（综述 PDF 及其解析版）未随本分享版分发；全部文献见各章末参考文献。

## 公式编号说明

- 正文公式编号 (章.节.序)，如 (17.11) = 第 17 章第 11 式；附录 A 中"编号"列指向正文对应式。
- 引用原始文献时保留原文编号（如"Calabrese-Cardy Eq. (27)"、"Carlip Eq. (3.2.8)"），出处见各章参考文献。

*最后更新：2026-08（全面重写版：正式英文引用格式 + 现代内容扩充 + 11–14 章 WZW 主线新增 + 16 章渗流/Kondo 扩充）*
