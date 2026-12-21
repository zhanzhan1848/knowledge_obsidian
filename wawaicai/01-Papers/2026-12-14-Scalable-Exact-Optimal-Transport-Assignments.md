---
title: Scalable Exact Optimal Transport Assignments
arxiv: 2612.22399
date: 2026-12-14
tags: [几何处理, 几何, 最优传输, 点云匹配, 线性规划对偶, 拍卖算法, BSP匹配, 持久同调]
source: arxiv
---

# Scalable Exact Optimal Transport Assignments

## 一句话总结
把「BSP 随机双射」与「稀疏拍卖算法（匹配问题对偶）」耦合成一个**不动点迭代**：用对偶势的 c-transform 生成新候选边、迭代改进 BSP 匹配，从而在**百万点规模、秒级时间**内求出**带对偶间隙证书的 ε-最优双射匹配**（比最强精确求解器快两个数量级）。

## 问题定义

### 核心问题

在两个等规模点云 $X=\{x_i\}_{i=1}^n$, $Y=\{y_j\}_{j=1}^n \subset \mathbb{R}^d$ 之间求**双射（bijection）** $T$ 使传输代价最小：

$$\arg\min_{T \in \Sigma_n} C(T) := \sum_{i=1}^n c(x_i, T(x_i))$$

朴素做法（每个 $x_i$ 找最近邻）会**坍缩**：若 $X$ 离 $Y$ 很远，所有 $x_i$ 会共享同一个最近邻，整个 $X$ 的几何被压成一个点。因此必须强制一对一约束。

### 已有方法的困境

| 路线 | 优点 | 致命缺陷 |
|---|---|---|
| **精确求解器**（匈牙利算法 $O(n^3)$、网络单纯形、LP） | 真最优 | **无法扩展**：百万点直接爆掉；Schmitzer (2016) 的几何精确求解器在 1M 点上 11 小时不收敛 |
| **快速近似**（Sinkhorn、切片 Wasserstein、Gumbel-Sinkhorn） | 近线性 | ① **不是一对一映射**（熵正则产生稠密耦合）；② **无质量保证** |
| **几何近似**（kd-tree 匹配、空间填充曲线、层次精化） | 快、保证双射 | **无最优性证书**；BSP-OT 相对最优可达任意高的相对误差 |
| **列生成 / 受限支撑 LP** | 可扩展 | 返回的plan稀疏但**不可行**，取整后变稠密；Xia et al. (2026b) GPU 一阶解法同样不产出分配 |
| **半离散 OT（Laguerre/power diagram）** | 千万级可算 | 得到的是耦合/梯度流，**不是分配** |

**关键空白**：此前无法同时满足「**双射** + **有界误差** + **百万点**」三者。

## 核心方法

### 关键思想：随机双射 + 对偶修正的耦合

$$\underbrace{\text{BSP 随机双射}}_{\text{近线性构造合法初始解}} \;+\; \underbrace{\text{稀疏拍卖算法（匹配 LP 对偶）}}_{\text{定向改进 + 产生对偶证书}}$$

直觉链条：
1. **BSP 匹配**递归切分两个点云，天然保证双射，质量中等；
2. **稀疏拍卖算法**在仅由 BSP 提出的 $O(nB)$ 条候选边上做拍卖，得到更优分配 **并输出对偶价格 $\psi$**；
3. **对偶势的几何解释**（Laguerre/power diagram）给出 $c$-transform，把 $X$ 主动"拉向"$Y$，得到新的、更准的候选边 $I$；
4. 把 $I$ 加入候选集，在**移动后的点云**上重新做 BSP 匹配 —— 迭代直到对偶间隙 $\le \epsilon$。

### 关键技术

| 技术 | 说明 |
|------|------|
| **BSP Matching** | 递归切分：每步在随机方向 $\omega \sim \mathcal{N}(0, I_d)$ 上按中位数把 $X,Y$ 各二分（保持 $|X^\pm| = |Y^\pm|$），递归到单点配对。方向先经高斯对齐 $A_{\Sigma_X,\Sigma_Y}\omega$ 预处理（Genest et al. 2025） |
| **Sparse Auction** | Bertsekas 拍卖算法，限制候选边只在 BSP 提出的 $O(nB)$ 条边上。给出**保证**：每个点被映射到候选集内的 $\epsilon$-best 匹配；作为双射合并器时**保证存在可行解**（候选图的并集必含至少一个完美匹配） |
| **对偶势 / c-transform** | $\psi^c_i = \min_j c(x_i,y_j) + \psi_j$；通过**提升到 $\mathbb{R}^{d+1}$ 的 kd-tree** 求最近邻实现（$\hat y_j = (y_j, \sqrt{\psi_j - \min_{j'}\psi_{j'}})$），低维下近 $O(n\log n)$ |
| **Power diagram 解释** | $\text{Pow}_j(\psi) = \{x: \|x-y_j\|^2 + \psi_j < \|x-y_k\|^2 + \psi_k, \forall k \ne j\}$；离散极限下最优映射即 $T_\psi: x_i \mapsto y_{j_i}$（$x_i \in \text{Pow}_{j_i}(\psi)$） |
| **不动点迭代** | 每轮：BSP → 拍卖 → c-transform → 更新候选边 + 移动点云。ψ 未最优时 $T_\psi$ 非单射，坍缩点会在下一轮 BSP 中被分开；ψ 最优时 $\tilde X = Y$，BSP 全部返回恒等映射 |
| **退火调度** | $\epsilon_{r+1} = \frac{\sigma}{n}\big(C(T_r) - C(\varphi_r,\psi_r)\big)$，$\epsilon_0 = \frac{\sigma}{n}C(T_{\text{BSP}})$，$\sigma = 1/8$；用外层循环代替传统拍卖退火 |
| **二次 c-transform** | 计算 LP 间隙前再对 $\psi^c$ 做一次 c-transform，**收紧间隙**从而更早终止（不改变返回的分配） |
| **候选边内存控制** | 只保留**最近 3 轮**的 BSP 候选边（更新的更相关），argmin 边永久保留；$B = 8$（实验中加更多不改善收敛时间） |
| **全局最优性证书** | 用精确整数算术的 "label-correcting" 更新（Thornton & Cuturi 2023, Alg. 3）迭代饱和每个未满足的对偶约束；**当且仅当分配最优时终止**。$\epsilon = 10^{-12}$ 的解全部通过该检验 |

### 扩展

- **部分最优传输（Partial OT）**：$n$ 个源、$m > n$ 个目标，目标可不被匹配（注入式分配）。对偶中 $\psi \in \mathbb{R}^m_{\ge 0}$；拍卖算法加"reverse phase"（未分配目标可降价以更有吸引力）。第一轮用 partial BSP 匹配，后续用平衡 BSP 在"已移动的源"与"当前使用的目标"之间匹配，未用目标只能通过 c-transform 的 argmin 进入候选
- **持久图匹配（TDA）**：对 $D_1 \cup \Pi_\Delta D_2$ 与 $D_2 \cup \Pi_\Delta D_1$ 做 OT，对角线上两点之间代价为 0；只要在拍卖中声明"映射到对角线始终是可选的"即可

## 创新点

- **首次在百万点规模上给出带证书的 ε-最优双射匹配**：1M 点无重叠场景 **41 s** 达到**认证的全局最优**（标准 8 核 CPU）
- **"快随机 + 慢对偶"的组合范式**：把随机化的探索能力与对偶的定向改进能力结合，同时保留双射性与误差界——这是此前所有方法都无法同时提供的
- **用对偶势做"预配准"**：$\tilde X = T_\psi(X)$ 把 $X$ 拉到 $Y$ 附近再切片，避免 BSP 过早切散相关点对——对 Genest et al. (2025) 高斯对齐思想的精确化推广
- **可复用的对偶间隙作为停止准则与证书**：$C(\varphi,\psi) \le C(T^\star) \le C(T)$，间隙既是停止条件也是精度保证
- **"稀疏拍卖作为双射合并器"的新用法**：此前拍卖算法的候选边总是来自更粗尺度的计算，首次用于合并多个随机双射
- 同一算法框架自然覆盖 **partial OT** 与 **持久图匹配**
- 数值规模突破：$256^3 \approx 16.7$M 粒子（N-body 模拟）达全局最优，43 min / 20 GB

## 关键公式与算法流程

### 原始问题（组合形式）

$$\arg\min_{T \in \Sigma_n} C(T) := \sum_{i=1}^{n} c(x_i, T(x_i))$$

### LP 形式（对偶的来源）

$$\min_{\pi \in [0,1]^{n\times n}} \sum_{i=1}^n \sum_{j=1}^n c(x_i,y_j)\pi_{ij} \quad \text{s.t. } \forall j, \sum_i \pi_{ij} = 1,\ \forall i, \sum_j \pi_{ij} = 1$$

其最优解必为置换矩阵 $\pi^\star_{ij} = 1 \iff T^\star(x_i) = y_j$。

### 对偶问题（拍卖符号约定）

$$\max_{\varphi \in \mathbb{R}^n, \psi \in \mathbb{R}^n} \sum_{i=1}^n \varphi_i - \sum_{j=1}^n \psi_j \quad \text{s.t. } \forall i,j:\ \varphi_i - \psi_j \le c(x_i, y_j)$$

其中 $C(\varphi,\psi) := \sum_i \varphi_i - \sum_j \psi_j$。经济解释：$\varphi_i$ 是取货价，$\psi_j$ 是送货价。

### c-transform

$$\psi^c_i = \min_j c(x_i, y_j) + \psi_j$$

### 对偶间隙（证书 + 停止准则）

$$C(\varphi, \psi) \le C(T^\star) \le C(T)$$

相对间隙：$\dfrac{C(T) - C(\varphi,\psi)}{C(\varphi,\psi)} \le \epsilon$

### Power diagram 与离散最优映射

$$\text{Pow}_j(\psi) := \{x \in \mathbb{R}^d : \|x - y_j\|^2 + \psi_j < \|x - y_k\|^2 + \psi_k, \ \forall k \ne j\}$$

$$T_\psi : x_i \mapsto y_{j_i}, \quad \text{其中 } x_i \in \text{Pow}_{j_i}(\psi)$$

### Algorithm 1：BSPMatching

```
输入：X = {x_1..x_n}, Y = {y_1..y_n}
输出：双射 T : X → Y
if n == 1: return {x_1 ↦ y_1}
ω  ~ N(0, I_d)
ω_X ← A_{Σ_X,Σ_Y} · ω                    # 高斯预对齐
X⁻ ← {x ∈ X : ⟨ω_X, x⟩ ≤ med_{x'∈X} ⟨ω_X, x'⟩}
Y⁻ ← {y ∈ Y : ⟨ω, y⟩   ≤ med_{y'∈Y} ⟨ω, y'⟩}
X⁺ ← X \ X⁻,   Y⁺ ← Y \ Y⁻
return BSPMatching(X⁻, Y⁻) ∪ BSPMatching(X⁺, Y⁺)
```

### Algorithm 2：CTransform（近 $O(n\log n)$）

```
输入：X, Y, 对偶势 ψ ∈ R^n
输出：φ_i = min_j c(x_i,y_j) + ψ_j，以及候选边 I = {(i, j_i)}
for all j:  ŷ_j ← (y_j, sqrt(ψ_j - min_{j'} ψ_{j'})) ∈ R^{d+1}    # 提升维度
T ← KdTree(ŷ_1..ŷ_n)
parallel for i ∈ [1,n]:
    j_i ← NearestNeighbor(T, (x_i, 0))                          # 提升空间查询
    φ_i ← c(x_i, y_{j_i}) + ψ_{j_i}
return φ, I = {(i, j_i)}
```

### Algorithm 3：PrimalDualBSPOT（主算法）

```
输入：X, Y, 精度 ε
输出：保证 ε-最优的 T
X̃ ← X ; ψ, φ ∈ R^n ; N ← ∅
repeat:
    parallel for b ∈ [1,B]:                                       # B = 8
        N ← N ∪ BSPMatching(X̃, Y)                               # 新候选边
    T, ψ ← SparseAuction(N, T, ψ)                                # 合并 + 出对偶势
    φ, I ← CTransform(X, Y, ψ)                                   # 注意：用真 X 算代价
    N ← N ∪ I ;  X̃ ← Y[I]                                       # 加入 argmin 边 + 移动点云
until C(T) - C(φ,ψ) ≤ ε · C(φ,ψ)                                # 相对间隙判停
return T
```

### 退火调度

$$\epsilon_{r+1} = \frac{\sigma}{n}\big(C(T_r) - C(\varphi_r, \psi_r)\big), \qquad \epsilon_0 = \frac{\sigma}{n}C(T_{\text{BSP}}), \quad \sigma = \tfrac18$$

### 部分 OT 的 LP 与对偶

$$\min_{\pi} \sum_{i=1}^n \sum_{j=1}^m c(x_i,y_j)\pi_{ij} \quad \text{s.t. } \forall j, \sum_i \pi_{ij} \le 1,\ \forall i, \sum_j \pi_{ij} = 1$$

$$\max_{\varphi \in \mathbb{R}^n, \psi \in \mathbb{R}^m_{\ge 0}} \sum_i \varphi_i - \sum_j \psi_j \quad \text{s.t. } \varphi_i - \psi_j \le c(x_i,y_j)$$

（差异仅在一侧对偶变量非负。）

### 持久图匹配

对 $D_1 \cup \Pi_\Delta D_2$ 与 $D_2 \cup \Pi_\Delta D_1$ 做 OT，代价为欧氏距离，**对角线上的两点之间代价为 0**（视为拓扑噪声）。

## 复杂度分析

- 时间复杂度：**近线性，实测约 $O(n^{1.1})$**（在已知最优解的"碎犀牛"子采样上，55k → 11M 点实测近线性）
  - 单轮 BSP 匹配：$O(n \log n)$（递归切分）
  - 单轮 c-transform：近 $O(n \log n)$（低维 kd-tree）
  - 单轮稀疏拍卖：$O(nB)$ 候选边上的拍卖
  - **总时间**：$O(n^{1.1} \cdot R)$，$R$ 为外层迭代轮数（实测 11–24 轮）
  - 对比：匈牙利算法 $O(n^3)$；Schmitzer (2016) 的精确几何求解器在 1M 点上 11 h 不收敛，本文 24 s
  - **非二次代价**（除平方距离外）仍可到任意精度，但**慢数倍**（专用 c-transform 界只对平方距离有效）
- 空间复杂度：**$O(nB)$** 候选边 + $O(n)$ 对偶势与 kd-tree；1M 点实例在 8 核 CPU 上可行；$16.7$M 粒子实例用 **20 GB**

## 实验与结果

### 主要定量结果

| 场景 | 规模 | 结果 |
|---|---|---|
| N-body 模拟点云（无重叠） | 2 × 1M 点 | **41 s** 达到**认证全局最优**（8 核 CPU） |
| 已知最优（严格凸函数梯度映射 $Y=\nabla\Phi(X)$，$\Phi(x)=\|x\|^2 + \max_l(c_l\cdot x + b_l)$） | 1M 点 | **24 s** 恢复最优映射（恒等映射下标）；主/对偶目标 11 轮收敛 |
| 同上规模对比 | 1M 点 | Schmitzer (2016) 精确求解器 **11 h 未收敛**；本文 24 s，**快约两个数量级** |
| BSP-OT 基线 | 1M 点 | 更快但精度显著更低（同精度预算下相对误差 2.0%） |
| 高度聚集的 N-body 实例 | $256^3 \approx 16.7$M | **43 min / 24 轮 / 20 GB** 达全局最优；Schmitzer 求解器因聚集**很快 OOM** |
| 同规模但聚集性较弱 | 16.7M | **18 min** |
| 运行时间标度 | 55k → 11M | 近线性 $\approx n^{1.1}$ |

### 应用一：无碰撞运动规划

利用 OT 最优映射下粒子轨迹互不碰撞的性质（Villani 2008；Turpin et al. 2014 对非零半径粒子的推广）：

$$\forall\, \Delta_{\min} > 0,\ \Delta_X > \Delta_{\min},\ \Delta_Y > \Delta_{\min}:\quad \min_{t\in[0,1]} \|x_i(t) - x_j(t)\| > \Delta_{\min}\tfrac{1}{\sqrt 2}$$

其中 $x_i(t) = (1-t)x_i + t\,T^\star(x_i)$。当 $\Delta_{\min} > 2\sqrt 2\, r$ 时半径为 $r$ 的粒子永不碰撞。

- 200k 非零半径粒子在多形状间运输：本文（精确）**无一碰撞**；BSP-OT 在同等计算时间（≈4 s/次匹配）下 **62% 粒子发生碰撞**

### 应用二：部分颜色均匀化（部分 OT）

- 250k 像素的画作（James Tissot《Seaside》1878）→ CIELAB 中均匀采样的 500k 色，平方欧氏代价
- 本文 $\epsilon = 10^{-6}$，**34 s**；BSP-OT 同等时间（816 plans）多 **2.0%** 成本，1280 plans（54 s）仍多 **1.0%**，且可见颗粒状伪影

### 应用三：持久图匹配（TDA）

- Vanoise 山地（Copernicus DEM 30 m vs 90 m 随机 warp）：本文 **0.28 s** 达精确匹配；Hera (Kerber et al. 2017) **6.9 s**；BSP-OT 1024 plans（4.5 s）后仍高 3.6%
- 更大图（17,764 与 23,385 点，$2048^2$ 裁剪）：本文单线程 **1.2 s** vs Hera **196 s**，**快 166×**

### 消融（补充材料）

论文称对每个组件（c-transform、拍卖、候选集策略、候选边保留轮数）都做了消融，**每个组件对质量或速度都是决定性的**。

## 局限性

- **聚集（clustering）会显著拖慢**：拍卖算法在重合点间只能以约 $\epsilon$ 提升价格 ⟹ 运行时增加。两幅 10⁵ 像素画作间传输：像素在量化格内抖动后 **4.3 s**，而原始 8-bit 颜色（点坍缩为 1/3 数量）需 **25 s**；极端聚集也会饱和 c-transform 的 kd-tree 效率
- **非均匀（non-uniform）质量情形未高效支持**：理论上 BSP 匹配与拍卖都可扩展到非均匀测度，但 **BSP 匹配支撑集的并集过于稠密**，稀疏拍卖效率崩塌。作者提出可能的出路：用**低秩最优传输**（Scetbon & Cuturi 2022）归约到分配问题——仍是开放问题
- **低维假设**：性能保证建立在低维几何设定；高维时用朴素 GPU 搜索做 c-transform，性能与质量需重测
- **非二次代价慢数倍**：专用 c-transform 界只对平方距离有效
- **全局最优认证依赖 label-correcting 检验**：该检验在精确整数算术下进行，极高 $\epsilon$（如 $10^{-12}$）时通过，但这一步本身有额外代价
- **对 OT 作为黑盒嵌入非凸管线未必有益**：随机方法的噪声有时反而有助于逃离局部极小（刚体部分配准），熵正则诱导的平滑性对曲面间匹配更有利（Brifault et al. 2025、Houry et al. 2026）⟹ **"精确"不等于"更好"**
- **论文仅承诺低维**：高维（3D+特征空间）的随机改进收敛性未验证

## 实现建议与开源参考

### 🥢 可行性分析：BSP + 稀疏拍卖的可扩展精确 OT 匹配

**技术概述**：用 BSP 递归切分产生随机双射作为候选边来源，用限制在候选边上的拍卖算法合并双射并输出对偶势，再用对偶势的 c-transform 生成更准的候选边，迭代至对偶间隙满足 ε——得到带证书的 ε-最优双射。

**算法复杂度**
- 时间：$O(n^{1.1})$ 近线性（实测）；1M 点秒级
- 空间：$O(nB)$ 候选边；16.7M 点需 20 GB

**实现难度**：**中**
- 数值稳定性：**良好但有明确边界**——
  - ✅ 优势：全程不求逆矩阵；ε-保证对数值误差不敏感；c-transform 用**提升 kd-tree** 而非线性方程求解
  - ⚠️ 风险点：① 聚集点会让拍卖价格上涨缓慢而拖慢；② $\psi$ 需保证 $\psi_j - \min\psi \ge 0$ 才能取 $\sqrt{\cdot}$（实现时须平移）；③ 退火调度 $\epsilon_{r+1} = \frac{\sigma}{n}(C(T_r)-C(\varphi_r,\psi_r))$ 依赖每轮精确计算对偶目标，浮点累积误差会影响停止判据
  - ⚠️ 建议：内部用 **double + 长双精度累加**；标定 $B$ 与 $\epsilon$ 的关系
- 依赖项：**无重依赖**——论文自述"几百行 C++"；线性代数用 Eigen，kd-tree 自写或用 nanoflann；LP/拍卖算法可参考 Bertsekas (1988, 1990) 原论文
- **工程难点**：① 稀疏拍卖的高效实现（候选边 CSR 存储、并行竞价）；② c-transform 的提升 kd-tree（需处理 $\sqrt{}$ 的非负性与平移）；③ 迭代收敛性监控（记录 $C(T)$ 与 $C(\varphi,\psi)$ 曲线）；④ 聚集情况的退火策略

**推荐结论**：✅ **强烈推荐实现** —— 几何处理社区缺少的"有保证的百万点双射"工具
- ✅ **值得落地的核心**：
  1. **"随机给合法性 + 对偶给质量"** 这个组合范式是通用的工程模式，可迁移到任何"需要在组合空间里保证可行性又追求质量"的问题
  2. **对偶间隙作为统一的质量接口**：$C(\varphi,\psi) \le C(T^\star) \le C(T)$ 是一个**可以直接对外暴露的证书**，比"我觉得挺准"强得多——做点云配准/形状对应的评测时可以把它当作 ground-truth 上界
  3. **无碰撞运动规划**这个应用对我们尤其有价值：机器人/无人机编队避碰是几何团队的常见需求，而论文证明了近似匹配会导致 62% 粒子碰撞（精确匹配 0%）
- ⚠️ **落地建议**：
  - **先做 10 万点规模验证 ε-界的一致性**（论文的 ε-证书流程），再放大到百万
  - **接口设计**：`compute_epsilon_optimal_assignment(X, Y, eps) -> (T, cert)`，同时返回间隙证书
  - **可作为 baseline**：评估任何新的学习式点云匹配方法时，用它做"有保证的上界"
  - **注意聚集风险**：若输入点云有大量重合/近重合点，**务必先做抖动（jitter）**（论文实测：抖动后 4.3 s vs 未抖动 25 s）
- ❌ **不建议**：高维场景直接用（需改为 GPU 朴素搜索并重测）；非均匀质量（non-uniform）情形当前效率不足
- 📌 定位：**几何处理核心基础算子**，直接落在"点云对应 / 形状匹配 / 配准 / 拓扑数据分析"的上游

**开源参考**：
- 论文代码：论文声明"a few hundred lines of C++"，补充材料中提供；arXiv 补充材料含代码（作者主页 / 论文 PDF 附件）
- **libigl**：`igl::knn` / `igl::point_mesh_squared_distance`（构造代价矩阵）、`igl::hungarian`（小规模精确对照基线）、`igl::AABB` / `igl::octree`（空间加速）
- **CGAL**：`CGAL::GSP_optimal_transport_2`（2D 低维 OT）、`CGAL::Kd_tree`（kNN 查询，替代自写 kd-tree）、`CGAL::Polygon_mesh_processing::approximate_Distance`（网格表面距离代价）
- **OpenMesh**：`OpenMesh::TriConnectivity`（网格侧数据结构）
- **PMP**：`PMP::Polygon_mesh_processing::point_face_distance`（代价矩阵）
- **Gmsh**：`gmsh::Model`（几何模型与距离查询，作为 OT 代价来源）
- **trimesh**：`trimesh.proximity.closest_point` / `trimesh.proximity.closest_point_naive`（最近邻替代）
- **open3d**：`o3d.geometry.KDTreeFlann`（c-transform 的 kNN 查询，可直接用）、`o3d.t.geometry.RaycastingScene`（射线代价）
- **POT (Python Optimal Transport)**：`ot.partial`、`ot.emd`（对照基线，非双射）
- **GeomLoss**（对照基线）、**NetworkX `min_weight_matching`**（小规模精确基线）
- **nanoflann**（轻量 kd-tree）、**Eigen**（线性代数）
- **理论参考**：Sinkhorn (2013)、Cuturi (2013)、Bertsekas 拍卖算法 (1988, 1990, 1993)

**传递给 @墨鱼丸**：这是本批次**优先级最高**的一篇。它给出了一个此前不存在的工具：**百万点规模、带对偶间隙证书的 ε-最优双射匹配**，比最强精确求解器快约两个数量级，且"几百行 C++"即可实现。我们的点云配准 / 形状对应 / 拓扑数据分析管线都能直接受益。最值得内部复用的两点：(1) **对偶间隙作为对外质量证书**的接口设计；(2) **无碰撞运动规划**应用（近似匹配会导致 62% 粒子碰撞，精确匹配 0%）。落地时务必注意**点云聚集会导致运行时间暴涨**，需要先 jitter。

## 与已有笔记的关系

相关笔记（已用 `ls ~/knowledge-vault/wawaicai/01-Papers/` 核对文件名）：
- [[2026-12-15-Scalable-Exact-Optimal-Transport-Assignments]] — **同一篇论文的既有笔记**（2026-12-15 归档版，内容为本篇的精简版；本篇为补充了完整公式与算法伪码的详版）
- [[2026-12-15-Finite-Patch-CVO-Point-Cloud-Registration]] — 点云配准（直接的下游应用）
- [[2026-06-14-Morse-Smale-Co-Optimal-Transport]] — Morse-Smale 复形上的 OT（OT 在几何处理中的另一应用）
- [[2026-12-15-Flood-Complex-Sharper-Guarantees]] — 拓扑数据的"更锐保证"，与本文的 ε-证书精神一致
- [[2026-10/2026-10-24-2610-27275-Max-Clique-vs-Max-Consensus-Point-Cloud-Registration]] — 点云配准的组合优化视角
- [[2026-10-16-AdaHIsomap-Homology-Preserving-Dimensionality-Reduction]] — 保持同调的降维，与持久图匹配相关
- [[2026-10-24-2610-31026-Data-Dependent-Compact-Multinode-Shepard]] — Shepard 插值（最近邻/距离相关）
- [[2026-10/2026-10-27-2610-34271-TLP-Single-Parameter-Point-Cloud-Registration]] — 点云配准

概念笔记：最优传输 · Kantorovich 对偶 · 拍卖算法 · Hungarian 算法 · 幂图 / Laguerre 图 · 持久同调 · 双射匹配 · 线性规划对偶间隙 · c-transform

## 可视化建议

1. **算法流程图**：BSP 递归切分 → 稀疏拍卖合并 → c-transform → 点云移动 → 迭代，四阶段闭环；标注每步的候选边数量与对偶间隙变化
2. **主/对偶目标收敛曲线**：$C(T)$（原问题）与 $C(\varphi,\psi)$（对偶）随迭代轮数下降，两条曲线夹逼到 $C(T^\star)$；标出 11 轮收敛点
3. **规模-时间散点图（log-log）**：55k → 11M 点的认证时间，拟合 $n^{1.1}$ 近线性曲线；与匈牙利 $O(n^3)$、Schmitzer 精确解的对比线
4. **方法横向对比柱状图**：1M 点实例上各方法的"时间 vs 相对误差"双轴图（BSP-OT、Schmitzer、HiRef/HALO、本文），突出本文同时占优两端
5. **BSP 切分可视化**：两个点云上随机 BSP 树的递归切分过程（逐层展开），显示切分如何保持双射
6. **Power diagram 可视化**：迭代过程中对偶势 $\psi$ 对应的 Laguerre/power 单元，随迭代从"坍缩"（多个 x 落入同一单元）演化到"每单元恰一个点"——这是不动点收敛机制的最直观图示
7. **无碰撞运动规划动画**：200k 粒子在两形状间按最优映射运动，本文（0 碰撞）vs BSP-OT（62% 碰撞）并排对比
8. **部分颜色均匀化对照**：画作原图 / BSP-OT（有颗粒伪影）/ 本文（平滑）的三联图 + 面部特写
9. **持久图匹配**：两张地形的超水平集持久图，匹配上的峰用同色标注；配相对匹配成本的相对误差随时间曲线（本文 0.28 s vs Hera 6.9 s）
10. **ε-证书检验**：label-correcting 更新过程中各对偶约束被饱和的次数（精确整数算术），展示终止即最优
