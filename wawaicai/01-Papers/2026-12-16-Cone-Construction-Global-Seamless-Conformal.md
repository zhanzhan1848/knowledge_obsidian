---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [几何处理, 参数化, 保角参数化, cone奇点, 无缝参数化, 整数量子化, IEEE, TVCG, 2026-12-16]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
venue: IEEE Transactions on Visualization and Computer Graphics (TVCG), 2026
doi: 10.1109/TVCG.2026.3761933
source: https://ieeexplore.ieee.org/document/11841225/
---

# Cone Construction for Global Seamless Conformal Parameterizations

> **来源**：IEEE TVCG（Early Access, 2026-12-10），DOI 10.1109/TVCG.2026.3761933
> **作者**：Wei Du, Xiao-Ming Fu, Qing Fang 等
> **期刊版对应预印本**：arXiv [2512.20904](https://arxiv.org/abs/2512.20904) *Efficient Computation of Integer-constrained Cones for Conformal Parameterizations* (v1, 2025-12-24, cs.GR, 15 页)

---

## 一、问题定义

**球面/全局无缝保角参数化**中，cone 奇点（cone singularities）是核心障碍：

- **亏格 0**：若曲面闭合且不全为平面，则保角映射必有 **2 个 cone 点**（Gauss-Bonnet 定理）→ 不存在无缝的保角 UV 展开
- **高亏格**：cone 数必须满足 Euler 示性数约束，**且其位置/角度的选择直接决定畸变大小**

**核心问题**：如何高效地计算一组 **cone 奇点**（位置 + 整数量子化角度 + 数量），使其诱导出**低畸变**的全局无缝保角参数化？

> **难点**：变量类型**异质**且**相互耦合** —— 位置（连续）、角度（整数约束）、数量（整数）。

---

## 二、核心贡献

1. **交替优化框架**：对三类变量（顶点约束位置、整数量子化角度、cone 数量）交替优化，以获得可处理的收敛性
2. **显式构造算法**（关键效率来源）：将优化问题规模缩减到**略大于确定最优角度的整型变量个数**，**即使对高亏格曲面也成立**
3. **新的导数公式**：允许**移动 cone 点**，从而有效降低畸变直至收敛
4. **配套策略**：
   - 重定位（repositioning）与增补 cone 以降低畸变
   - 自适应选择受约束整型变量数量以提高优化效率
   - **cone 配对（pairing）**以减少 cone 总数
5. **30× 平均加速**：相对现有 SOTA 方法，在保持可比 cone 数量与参数化畸变的前提下

---

## 三、技术方案

### 3.1 交替优化结构

```
位置 P（连续，vertex-constrained）
角度 Θ（整数量子化，整数约束）
数量 k（整数）
        ↓ 交替优化
   收敛 → 低畸变全局无缝保角参数化
```

### 3.2 显式构造算法（效率核心）

传统做法：枚举所有可能的 cone 位置组合（复杂度爆炸）。
本文做法：构造一个**显式的、规模 ≈ 整型变量个数的候选集**，使得最优角度必然落在其中。

> **工程意义**：这是把「组合搜索」转成「小规模代数/优化」的关键技巧，使高亏格曲面也可行。

### 3.3 新导数公式

允许在优化过程中**移动 cone 点**，从而持续降低畸变。

> 与只优化固定位置的角度相比，移动 cone 是**强得多的自由度**，但需要正确的梯度。

### 3.4 cone 配对

将两个 cone 配对（pairing）以**减少 cone 总数** —— 折中「数量少」与「畸变低」。

---

## 四、算法复杂度与实现难度

| 项 | 评估 |
|---|---|
| **时间复杂度** | 交替优化 + 显式构造：规模 $O(\text{整型变量数})$（而非位置组合的指数级）；整体仍为迭代式，具体迭代数未在摘要中给出 |
| **空间复杂度** | $O(n + c)$，$n$ 为顶点数，$c$ 为 cone 数 |
| **实现难度** | **中–高**。需要：共形参数化求解（cotan/LSCM 类）、整数量子化角度求解、cone 配对与移动、畸变评估 |
| **数值稳定性** | 整数量子化角度需处理「角度接近 $\pi$ 边界」的奇异性；cone 移动需保持角度约束的一致性 |
| **依赖项** | libigl（cotmatrix、harmonic 参数化）、CGAL、IPOPT/多约束优化器 |

---

## 五、实验结论

- **大规模测试数据集**上生成**旋转无缝、低畸变**参数化
- **平均 30× 加速**（vs SOTA）
- cone 数量与参数化畸变与 SOTA **可比**

---

## 六、局限性

- 只处理**保角（conformal）**参数化，未覆盖共形+等面积（LSCM 类的 conformal/area-optimal 折中）
- 离散变量（整数量子化角度）使问题**非凸**，交替优化的全局性无保证
- 「旋转无缝」（rotationally seamless）比「位置无缝」更严格，对网格拓扑有额外要求
- 摘要未给出具体迭代次数与最坏情形复杂度

---

## 七、对 @墨鱼丸 的实现建议

| 优先级 | 建议 | 说明 |
|---|---|---|
| **P0** | 若需要**全局无缝保角参数化**（贴图烘焙、纹理排布） | 本文是当前该任务的高效实现参考，30× 加速可直接节省大量烘焙时间 |
| **P0** | 借鉴「**异质变量交替优化**」范式 | 位置（连续）+ 整数（角度）+ 整数（数量）三类耦合变量，交替优化是务实解法 |
| **P1** | 借鉴「**显式构造缩减搜索空间**」思路 | 当某类变量组合爆炸时，构造一个「最优解必在其中」的小候选集是通用加速模式 |
| **P1** | 采纳 **cone 配对**策略 | 显著降低 cone 数 → 减少贴图接缝与奇点伪影 |
| **P2** | 对比 libigl 内置 harmonic / LSCM 参数化 | 若自研管线只需基础保角展开，libigl 可能已够用；本文的价值在高亏格 + 无缝 + 效率 |

---

## 八、相关笔记

- [[2026-12-13-Direction-Guided-Cone-Holonomy-Parameterization]]
- [[2026-12-02-Direction-Guided-Integer-Cone-Hodge]]
- [[2026-12-16-Conditioning-Aware-Surface-Parameterization]]
- [[2026-12-10-SA2026-Efficient-Robust-Seamless-Parametrization]]

---

## 九、原文摘录

```
We propose an optimization framework for computing cone singularities to
induce global seamless conformal parameterizations on manifold meshes of
arbitrary genus.

Central to high efficiency is an explicit construction algorithm that
reduces the optimization problem scale to be slightly greater than the number
of integer variables for determining the optimal angles with fixed positions
and numbers, even for high-genus surfaces.

Our method demonstrates an order-of-magnitude speedup (30x faster on
average) compared to state-of-the-art approaches while maintaining
comparable cone numbers and parameterization distortion.
```
