---
title: "Bounding the Topological Loss of Subsampled Scalar Fields"
arxiv: 2612.27289
date: 2026-10-30
tags: [几何处理, 几何, 标量场, 持久同调, 拓扑数据分析, 稳定性理论, 数据降采样]
source: arxiv
---

# Bounding the Topological Loss of Subsampled Scalar Fields

## 一句话总结
本文从理论上刻画了**规则下采样（subsampling）**对标量场持久同调拓扑信息的影响：证明下采样前后持久条形码（persistence barcode）之间的瓶颈距离被 **Lipschitz 常数 $\kappa$ 乘以下采样步长的均方根**所界（$d_B\le\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$），并证明 creator/destroyer 顶点（定位拓扑特征在原始数据域中位置的"特征定位器"）在微小扰动下可发生**任意大的变化**；但在额外假设"1-critical values 之间的间隔足够大"时，可对 2D 标量场的 1 维持久同调给出 creator/destroyer 顶点的距离上界。

## 问题定义
定义在 2D 或 3D 规则网格上的标量场是可视化与科学模拟中的重要数据类型。**持久同调（persistent homology）** 是提取拓扑特征的主要工具，产出多尺度稳健的拓扑描述符——**持久条形码（persistence barcode，也称持久图）**，捕捉数据中的全局高阶结构。它被广泛用于标量场集合聚类、流体动力学时变标量场分析、标量场特征变化可视化。

随着 HPC 进步，生成的标量场体积越来越大，给内存、传输带宽与下游计算带来压力。于是需要数据缩减技术。**下采样**（沿各轴按固定间隔取点）因简单而基本——甚至可以直接对整个数据集执行而无需大量计算，在资源受限时尤其有吸引力。

**核心问题**：下采样到底损失了多少拓扑信息？此前文献（Kraus & Ertl 的拓扑引导降采样、Kraus 对多种降采样滤波器的经验研究、Sridharamurthy & Natarajan 对 merge tree 影响的经验研究、Chen & Peng 的二值图像拓扑保持降采样）多为经验性；点云下采样对条形码影响也主要是经验或针对特定分析。

除条形码外，持久同调还有**特征定位器**（feature locators）用于定位拓扑特征在原始数据域中的位置：**creator/destroyer 顶点**（其加入导致特征的出生与死亡，可从条形码导航回数据；相比之下 optimal representative cycles 一般是 NP-hard 难算，而 creator/destroyer 顶点可被多数条形码计算软件轻易算出，已被用于可视化特征在数据域中的分布、以及基于位置的 ROI 过滤）。

已知一般数据上特征定位器**不稳定**（Dey et al. 证明 optimal representative 1-cycles 在滤过序列中交换两个顶点顺序时可有任意大变化；Vineyard Algorithm 指出 creator/destroyer 单纯形也可在连续单纯形转置后任意大变化）。本文在标量场下采样这一具体场景下研究同样的现象，并尝试给出**有条件的稳定性结果**。

## 核心方法

### 1. 预备设定
- **标量场作为 cubical complex 上的函数**：$K$ 为 cubical complex（顶点/边/方形/立方体），顶点函数 $r_v$；诱导函数 $f:K\to\mathbb{R}$，对顶点 $f(v)=r_v$，对其他胞腔 $f(\sigma)=\max_{v\in\sigma}\{r_v\}$（角点最大值）。顶点函数诱导的 $f$ 总是**单调**的（$\sigma\subseteq\tau\Rightarrow f(\sigma)\le f(\tau)$），故可直接定义 sublevel-set filtration。
- **Lipschitz 常数（Definition 1）**：$f$ 称为 $\kappa$-Lipschitz，若对任意顶点 $u,v$ 有 $|f(u)-f(v)|\le\kappa\cdot d(u,v)$（$d$ 为欧氏距离）。任何 $f$ 都至少有一个 Lipschitz 常数。
- **持久条形码与稳定性（Theorem 2，经典）**：$d_B(\mathsf{Pers}_p(f),\mathsf{Pers}_p(g))\le\|f-g\|_\infty$。
- **瓶颈距离**：$d_\infty(I,I')=\max\{|b-b'|,\;|d-d'|\}$；部分匹配 $M$ 的代价取三项最大值（匹配对的最大 $d_\infty$、未匹配区间长度的一半）；$d_B(D_1,D_2)=\inf_M\mathrm{cost}(M)$。
- 同调系数取 $\mathbb{Z}_2$（结论对任意域系数成立）。

### 2. 下采样与"桥"函数
假设网格各轴相邻点距离为 1（一般化到各轴间距不同很容易）。步长 $\rho_1,\rho_2,\rho_3$ 沿三轴取值，保留坐标形如 $(\rho_1i+1,\rho_2j+1,\rho_3k+1)$ 的顶点；每个 $\rho_1\times\rho_2\times\rho_3$ 的立方体在 $K^{\mathsf{s}}$ 中变成一个立方体（2D 例：$5\times5$ 网格以 $\rho_1=\rho_2=2$ 下采样为 $3\times3$，见 Fig. 3）。$f^{\mathsf{s}}:K^{\mathsf{s}}\to\mathbb{R}$ 在顶点上满足 $f^{\mathsf{s}}(u)=f(u)$，其余胞腔值由诱导得到。

定义映射 $\phi:K\to K^{\mathsf{s}}$：$\phi(\sigma)$ 是满足 $\mathrm{int}(\sigma)\subseteq\mathrm{int}(\phi(\sigma))$ 的唯一胞腔；再定义 **桥函数** $\bar f:K\to\mathbb{R}$，$\bar f(\sigma)=f^{\mathsf{s}}(\phi(\sigma))$。

- **Proposition 3**：$\bar f$ 是单调的。证明分两种情形：$\dim(\sigma)<\dim(\bar\sigma)$（此时 $\bar\sigma=\bar\tau$，故 $\bar f(\sigma)=\bar f(\tau)$）与 $\dim(\sigma)=\dim(\bar\sigma)$（此时 $\bar\sigma$ 必须是 $\bar\tau$ 的面，故 $\bar f(\sigma)\le\bar f(\tau)$）。
- **Proposition 5**：$f^{\mathsf{s}}$ 与 $\bar f$ 的条形码相同。直观理由：两个滤过 $\mathcal{SL}(f^{\mathsf{s}})$ 与 $\mathcal{SL}(\bar f)$ **拓扑等价**，底层空间相同（$|K_\alpha|=|\bar K_\alpha|$）。

### 3. Theorem 6（主界）
**Theorem 6**：设 $\kappa$ 是 $f$ 的 Lipschitz 常数，则对任意 $p\ge0$，
$$d_B\big(\mathsf{Pers}_p(f),\;\mathsf{Pers}_p(f^{\mathsf{s}})\big)\ \le\ \kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}.$$

**证明**：由 Prop.5 只需证 $d_B(\mathsf{Pers}(f),\mathsf{Pers}(\bar f))\le\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$；由 Theorem 2 只需证 $\|f-\bar f\|_\infty\le\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$。对任意胞腔 $\sigma\in K$，取 $u\in\sigma$ 使 $f(\sigma)=f(u)$，令 $\bar\sigma=\phi(\sigma)$，取 $v\in\bar\sigma$ 使 $f^{\mathsf{s}}(\bar\sigma)=f^{\mathsf{s}}(v)$。则 $\bar f(\sigma)=f^{\mathsf{s}}(\bar\sigma)=f^{\mathsf{s}}(v)=f(v)$；又因 $|\sigma|\subseteq|\bar\sigma|$，$u,v$ 都在 $|\bar\sigma|$ 内，故 $d(u,v)\le\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$（$\bar\sigma$ 的边长上界为 $\rho_1,\rho_2,\rho_3$）；再由 $\kappa$-Lipschitz 得 $|f(\sigma)-\bar f(\sigma)|=|f(u)-f(v)|\le\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$。∎

**Corollary 8**（由 Wasserstein 稳定性，Ref.[38]）：存在依赖 $K$ 与 $\kappa$ 的常数 $\chi$ 与 $C$，使
$$d_W^q\big(\mathsf{Pers}_p(f),\mathsf{Pers}_p(f^{\mathsf{s}})\big)\le C\cdot\big(\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}\big)^{1-k/q}\quad\text{对每个 }q\ge\chi .$$
**Corollary 9**（Ref.[39]）：条形码元素个数为 $N$ 时也成立。

### 4. 界的必要性（玩具例，Fig. 5）
定理中 $\kappa$ 的依赖是必要的：设 $\epsilon$ 任意小、$\chi\gg\epsilon$，两相邻网格点距离为 1 ⇒ $\kappa=\chi$。原函数的 $\mathsf{Pers}_0(f)=\{[0,+\infty)\}$、$\mathsf{Pers}_1(f)=\{[7\epsilon,\chi)\}$。以 $\rho_1=2$（水平）、$\rho_2=1$（垂直）下采样后 $\mathsf{Pers}_0(f^{\mathsf{s}})=\{[0,+\infty)\}$、$\mathsf{Pers}_1(f^{\mathsf{s}})=\emptyset$。故
$$d_B\big(\mathsf{Pers}_1(f),\mathsf{Pers}_1(f^{\mathsf{s}})\big)=\frac{\chi-7\epsilon}{2}\approx\frac{\kappa}{2},$$
与 $\kappa$ 直接对应。物理直觉：实践中 $\kappa$ 大的数据在小区域内剧烈变化，会产生长条形码棒；下采样后这些长棒可能整个消失。

### 5. creator/destroyer 顶点的不稳定性
- **Definition 10（critical vertices）**：顶点 $u$ 若其 lower star $\mathrm{st}^*(u)$ 的塌缩（collapsing）结构表明 $u$ 是 regular（极值）或 saddle，则为 0- 或 1-critical vertex；$f(u)$ 为对应的 **critical value**。
- **不稳定性**：玩具例（Fig. 12）中，原数据的 $\mathsf{Pers}_1(f)$ 有 creator/destroyer 顶点对 $\{(v,x),(u,y)\}$；以垂直轴步长 2 下采样（所有空心顶点被丢弃）后 $\mathsf{Pers}_1(f^{\mathsf{s}})$ 有 $\{(u,x),(v',y)\}$。由于可以让 $v$ 与 $v'$ 任意接近、而 $u$ 与 $v$ 任意远（可通过缩放玩具例实现），**一般不存在任何关于两集合中 creator/destroyer 顶点欧氏距离的上界**（在任何部分匹配下）。这与"persistence 特征定位器在扰动下不稳定"的普遍观察一致。
- **不稳定性的根源**：两个 critical value $f(u)$、$f(v)$ **过于接近**。因为 $|f(v)-f(v')|\le\kappa$（假定 $v,v'$ 距离为 1）且 $f(v')<f(u)<f(v)$，故 $|f(u)-f(v)|<\kappa$。
- **Definition 11 / 12（creator/destroyer 胞腔与顶点）**：在滤过中导致某个区间出生的胞腔/顶点为该区间的 creator；导致其死亡的为 destroyer。

### 6. Theorem 13（有条件的稳定性）
**Theorem 13**：设 $K$ 为 cubical 2-complex；$\mathcal{F}$ 与 $\bar{\mathcal{F}}$ 分别为 $\mathcal{SL}(f)$ 与 $\mathcal{SL}(\bar f)$ 的 cell-wise filtrations，$\iota(\sigma)$、$\bar\iota(\sigma)$ 为胞腔在其中的序号；定义
$$\Delta:=\max\{|\iota(\sigma)-\bar\iota(\sigma)|:\sigma\in K\}$$
（两滤过间胞腔的最大序号扰动）；令 $\varepsilon:=\kappa\sqrt{\rho_1^2+\rho_2^2}$（即下采样对函数值的扰动尺度），设 $\alpha_1\le\alpha_2\le\cdots\le\alpha_\ell$ 为 $f$ 的所有 1-critical values。若对每个 $1\le i<\ell$ 都有 $\alpha_{i+1}-\alpha_i>8\varepsilon$，则存在一个自然映射
$$\Phi:\mathsf{Pers}_1(f)\to\mathsf{Pers}_1(f^{\mathsf{s}})$$
满足：
1. 对每个 $[\alpha,\alpha')\in\mathsf{Pers}_1(f)$ 及其像 $[\bar\alpha,\bar\alpha')=\Phi([\alpha,\alpha'))$：$d_\infty([\alpha,\alpha'),[\bar\alpha,\bar\alpha'))\le\varepsilon$，且 creator/destroyer 顶点的距离满足
$$d\big(\mathrm{cr}(\alpha,\alpha'),\mathrm{cr}(\bar\alpha,\bar\alpha')\big)<8\Delta+\max\{\rho_1,\rho_2\},\qquad d\big(\mathrm{dr}(\alpha,\alpha'),\mathrm{dr}(\bar\alpha,\bar\alpha')\big)<2\Delta+\sqrt{\rho_1^2+\rho_2^2};$$
2. 对每个不在 $\Phi$ 像中的 $[\bar\alpha,\bar\alpha')\in\mathsf{Pers}_1(f^{\mathsf{s}})$：$\bar\alpha'-\bar\alpha\le2\varepsilon$。
$\Phi$ 由此给出 $\mathsf{Pers}_1(f)$ 与 $\mathsf{Pers}_1(f^{\mathsf{s}})$ 之间**代价不超过 $\varepsilon$ 的部分匹配**。

**直觉**：$\varepsilon$ 度量下采样对函数值的扰动。当 critical values 之间的间隔不小于 $\varepsilon$ 的某个倍数时，扰动不会让 critical vertices 像 Fig. 12 那样"互相干涉"。$\Delta$ 依赖具体的 cell-wise filtrations 选取（这是证明的技术部分，用于追踪 creator/destroyer 的变化）；论文指出 $\Delta$ 可以独立于具体 filtrations 选取来定义，但这会引入新概念，为简化未展开。

## 创新点
- **Theorem 6**：下采样前后持久条形码的瓶颈距离的**首个显式界**，形式为 $\kappa$（数据 Lipschitz 常数）乘以步长的均方根 $\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$，且证明简洁（经"桥函数" $\bar f$）。
- **必要性证明**：用玩具例说明 $\kappa$ 的依赖不可去除（$d_B\approx\kappa/2$）。
- **Corollary 8/9**：把结果推广到 $q$-阶 Wasserstein 距离。
- **creator/destroyer 顶点不稳定性的定量刻画**：给出"任意大变化"的构造性反例，并指出根源是 critical values 过于接近（与 $\kappa$ 相关）。
- **Theorem 13**：在"1-critical values 间隔 $>8\varepsilon$"的附加假设下，给出 2D 标量场 1 维持久同调下 creator/destroyer 顶点的**距离上界**（此前只有 radius-optimal representatives 的松弛稳定性结果）。
- 兼具**理论与实验**：在多个真实与合成数据集上验证界的趋势与实测瓶颈距离。

## 关键公式与算法流程
- Lipschitz：$|f(u)-f(v)|\le\kappa\,d(u,v)$；
- **Theorem 6**：$\displaystyle d_B\big(\mathsf{Pers}_p(f),\mathsf{Pers}_p(f^{\mathsf{s}})\big)\le\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$；
- **Corollary 8**：$d_W^q\le C\cdot\big(\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}\big)^{1-k/q}$，$q\ge\chi$；
- **Theorem 13**：$\varepsilon=\kappa\sqrt{\rho_1^2+\rho_2^2}$，$\Delta=\max\{|\iota(\sigma)-\bar\iota(\sigma)|\}$，条件 $\alpha_{i+1}-\alpha_i>8\varepsilon$，结论 $d_\infty\le\varepsilon$、$d(\mathrm{cr})<8\Delta+\max\{\rho_1,\rho_2\}$、$d(\mathrm{dr})<2\Delta+\sqrt{\rho_1^2+\rho_2^2}$、$\bar\alpha'-\bar\alpha\le2\varepsilon$；
- 桥函数：$\bar f(\sigma)=f^{\mathsf{s}}(\phi(\sigma))$，$\mathrm{int}(\sigma)\subseteq\mathrm{int}(\phi(\sigma))$；
- 玩具例：$d_B(\mathsf{Pers}_1(f),\mathsf{Pers}_1(f^{\mathsf{s}}))=(\chi-7\epsilon)/2\approx\kappa/2$。

**流程（下采样 + 拓扑损失评估）**：
1. 加载规则网格标量场，构建 cubical complex $K$ 与顶点函数诱导的 $f$；
2. 计算 Lipschitz 常数 $\kappa$；
3. 选步长 $(\rho_1,\rho_2,\rho_3)$，抽取顶点 $(\rho_1i+1,\rho_2j+1,\rho_3k+1)$ 构造 $K^{\mathsf{s}}$ 与 $f^{\mathsf{s}}$；
4. 计算原/下采样条形码 $\mathsf{Pers}_p(f)$、$\mathsf{Pers}_p(f^{\mathsf{s}})$；
5. 计算实测瓶颈距离 $d_B$（取 0/1/2 维条形码的最大者）与理论界 $\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$ 对比；
6. 若需特征定位：提取 creator/destroyer 顶点，检查 1-critical values 的间隔是否满足 $>8\varepsilon$，据此判断 Theorem 13 的界是否适用。

## 复杂度分析
- 时间复杂度：下采样 $O(n)$；持久同调条形码计算约 $O(n\log n)$ 级别（GUDHI/GPU）；瓶颈距离为二分图匹配（Hungarian）$O(b^3)$（$b$ 为条形码规模）；Lipschitz 常数估计 $O(n)$
- 空间复杂度：$O(n)$ 存原场与下采样场 + $O(b)$ 存条形码与 creator/destroyer 顶点
- **持久同调计算**：条形码计算的时间复杂度与输出规模（条形码长度）相关；对体素/cubical 复形，标准实现为 $O(n\log n)$ 级别（本文用 GUDHI）；本文实验使用 GPU（A100）与 CUDA 加速。
- **瓶颈距离**：一般情形为二分图匹配（Hungarian 算法），$O(b^3)$（$b$ 为条形码规模）— 这是评估的主要成本。
- **Lipschitz 常数**：可用相邻顶点差的最大值 / 最小网格间距的上界近似，$O(n)$。
- **Theorem 13 的证明成本**：非算法性的（证明技巧）。
- **空间**：$O(n)$ 存原场与下采样场；条形码 $O(b)$。

## 实验与结果
- **硬件与工具**：双路 Intel Xeon 6737P（合计 64 核）、NVIDIA A100 GPU、480 GB RAM；Python + CUDA；**GUDHI**（持久同调）、**PyVista**（基于 VTK）、**ParaView**（可视化）。
- **实验设计（两部分）**：(1) 用**相同步长**在**不同 $\kappa$** 的多个数据集上；(2) 在**同一数据集**上用**不同步长**。所有数据集为 3D，各轴用相同步长下采样。度量原/下采样场之间瓶颈距离（取 0、1、2 维条形码的最大瓶颈距离）与 Theorem 6 的理论界对比。
- **数据集**：
  - **Magnetic reconnection**（$512^3$）：两步下采样。① 由原数据用不同步长生成 **5 个同尺寸（$102^3$）基数据集**（步长 4 时把 $408^3$ 区域下采样为 $102^3$），目的是得到**同源但 $\kappa$ 不同**的合成数据集，此步不度量拓扑损失；② 基数据集再统一以**步长 3** 下采样，计算瓶颈距离。Fig. 6 给出 5 个基数据集的瓶颈距离与理论界（横轴为基数据集的 $\kappa$ 值）。
  - **10 个真实数据集**（不同 $\kappa$）：HCCI（$560^3$）、TACC Turbulence、Bonsai、Foot、Carp、Pancreas、Christmas Tree、Christmas present、Prone、Backpack。Fig. 7 给出结果。
  - **改变步长**：Magnetic reconnection（$512^3$）与 HCCI（$560^3$）分别被下采样 **12 次**，步长从 **2 到 13**；瓶颈距离画为绿线（Fig. 8b / 9b），理论界为红线。Fig. 8a / 9a 给出对应等值面（Magnetic reconnection 在值 1.2 处；HCCI 在值 0.05 处）。
  - **Stanford bunny 距离场**（Fig. 2）：条形码示例——0 维最长棒对应单一连通分量，1 维最长棒对应表面孔洞，2 维最长棒对应被表面封闭的空腔。
- **主要结论**：
  - **增大 Lipschitz 常数或增大步长都会相应增大瓶颈距离**，与 Theorem 6 一致；
  - **实测瓶颈距离通常小于最坏情形理论界**——聚焦最坏情形的界往往比平均行为更悲观；
  - **Table I（creator/destroyer 顶点的欧氏距离，随步长 2–10）**：
    - cr 行：2.00 / 2.24 / 3.16 / 5.00 / **117.18** / 6.71 / **113.60** / 8.06 / **111.80**；
    - dr 行：1.00 / 1.41 / 2.24 / 2.83 / …
    - 步长 6、8、9 出现**跳变**（117、113、111），证实 creator/destroyer 顶点位置的不稳定性与"微小扰动下的任意大变化"。
  - Fig. 13 给出步长 5 与 6 时原/下采样数据间的 creator/destroyer 顶点与部分匹配的可视化。

## 局限性
- **Theorem 6 依赖 Lipschitz 常数 $\kappa$**：$\kappa$ 可任意大（实践中数据的 Lipschitz 常数常常很松），使界变得很悲观（实测通常远小于界）。
- **Theorem 13 只覆盖 2D 标量场的 1 维持久同调**；作者明确讨论了推广到 0 维持久同调或 3D cubical complex 的**困难**，把"是否存在类似的稳定性结果"留作未来工作。
- **Definition 10（critical vertices）只对 2-complex 定义**（虽然可推广到 3-complex），因稳定性结果限于 2-complex。
- **附加假设较强**：要求所有 1-critical values 间隔 $>8\varepsilon$——在真实数据中 critical values 常常聚集，该条件可能不成立。
- $\Delta$（两滤过的胞腔序号最大扰动）**依赖具体的 cell-wise filtrations 选取**（虽可独立定义但需引入新概念）。
- 只研究**规则下采样**（沿各轴固定间隔），不覆盖随机下采样、基于重要性的自适应降采样或拓扑引导降采样。
- 只分析**条形码与 creator/destroyer 顶点**，未涉及 optimal representative cycles（NP-hard）与 merge tree 编辑距离。
- 实验中瓶颈距离的计算在 512³–560³ 体素规模上很昂贵（论文未报告具体耗时）。
- 全部结论基于 cubical complex 与顶点诱导的单调函数模型（值取角点最大值）。

## 实现建议与开源参考
- **GUDHI**（论文所用）：`gudhi.CubicalComplex`、`gudhi.persistent_cohomology.PersistentCoefficientField`（算条形码）、`gudhi.bottleneck_distance`（瓶颈距离）、`gudhi.SimplexTree`（若转为单纯复形）。Python + CUDA 加速的大规模条形码计算。
- **Ripser / Ripser.py**：`ripser` 的 `Rips` 类算 0/1 维条形码与 persistence diagram；瓶颈距离需另用 `gudhi.bottleneck_distance` 或 `hera`。
- **Hera**（`hera`）：快速近似 Wasserstein 距离（对应 Corollary 8 的 $d_W^q$）。
- **Dionysus / Phim / TopologyToolkit**：另一套持久同调实现，适合大网格。
- **PyVista / VTK / ParaView**（论文所用）：体素数据读取（`pyvista.ImageData`）、等值面提取（`threshold` / `contour`）、流线与切片渲染。
- **NumPy / SciPy**：`scipy.ndimage` 做步长下采样（`arr[::r1, ::r2, ::r3]`）；`scipy.optimize.linear_sum_assignment`（匈牙利算法）可自行实现瓶颈距离匹配。
- **C++/CUDA**：论文自述用 CUDA 加速；GUDHI 的 `Gudhi::Bottleneck_distance` 与 `Gudhi::persistence_cohomology` 支持 OpenMP/GPU。
- **libigl / CGAL / OpenMesh / PMP / Gmsh / trimesh**：**均无直接对应**（本文是体素标量场与 TDA，不涉及三角网格）。若要把结论落到三角网格上的标量场（例如距离场），可用 `libigl::signed_distance` / `igl::point_mesh_squared_distance` 计算距离场，再用 GUDHI 对 cubical 复形做持久同调；用 `trimesh` / `gmsh` 做体素到网格的转换以便用 PyVista 可视化。

## 与已有笔记的关系
- [[2026-10-16-AdaHIsomap-Homology-Preserving-Dimensionality-Reduction.md]] — 保拓扑的降维，同属 TDA 与"降维/降采样如何损失拓扑"的论题。
- [[2026-12-14-Stitch-Graphs-NonLocal-Knit-Topologies.md]] — 拓扑结构与稳定性。
- [[2026-11-30-TOPFlow-Tree-Structured-Occupancy-Posterior-Flow.md]] — 树结构占据后验流。
- [[2026-11-30-Rattan-Growing-Meshes-Structured-Discrete-Flows.md]] — 结构化离散流。
- [[2026-12-03-Production-Cleanup-LiDAR-Scan-Meshes.md]] — LiDAR 扫描网格清理（数据缩减主题）。
- [[2026-10-09-FeatureZ-Feature-Preserving-Compression-Meshes.md]] — 特征保持的压缩。
- [[2026-03-12-TreeON-3D-Tree-Point-Cloud-Reconstruction.md]] — 点云重建（距离场是常见的中间表示）。
- [[2026-09-05-Lipschitz-MLS-Reconstruction-Sparse-Samples.md]] — Lipschitz 常数与 MLS 重建稀疏采样，**Lipschitz 常数在此主题中再次出现**。
- [[2026-12-16-PNFSurf-Projective-Normal-Field-Surface-Reconstruction.md]] — 投影法向场表面重建。
- [[2026-09-05-MeshSplatBench-Triangle-Based-Neural-Rendering.md]] — 三角形网格 splatting 基准。

## 可视化建议
- Theorem 6 的界与实测柱状对比：5 个 Magnetic reconnection 基数据集（横轴 $\kappa$，绿柱实测 $d_B$、红线上界 $\kappa\sqrt{\rho_1^2+\rho_2^2+\rho_3^2}$）。
- 10 个真实数据集的散点图（横轴 $\kappa$、纵轴实测与上界），突出"实测普遍低于上界"。
- 步长扫描曲线（Magnetic reconnection $512^3$ 与 HCCI $560^3$，步长 2→13）：绿线实测瓶颈距离、红线理论界，等值面缩略图（值 1.2 / 0.05）作为插图。
- Stanford bunny 距离场的持久条形码（0/1/2 维各取最长 10 根棒）示意，配文字说明最长棒分别对应连通分量、表面孔洞、封闭空腔。
- 玩具例 Fig. 5 复现：原函数与下采样函数并排，标注 $\mathsf{Pers}_1(f)=\{[7\epsilon,\chi)\}$ vs $\mathsf{Pers}_1(f^{\mathsf{s}})=\emptyset$，并标注 $d_B=(\chi-7\epsilon)/2\approx\kappa/2$。
- Fig. 12/13 复现：creator/destroyer 顶点不稳定性的示意图；步长 5 与 6 下原/下采样数据集的顶点连线与部分匹配（对应 Table I 中步长 6 的 117.18 跳变）。
- Table I 热图：步长 2–10 × (cr, dr) 距离矩阵，步长 6/8/9 处标红。

---
*批次：geo-papers-batch-a；arXiv 提交日期 2026-10-30（v1, Fri, 30 Oct 2026 08:19:02 UTC）。任务给定的 2026-12-18 与 arXiv abs 页不符，已按实际提交日期修正为 2026-10-30。*
