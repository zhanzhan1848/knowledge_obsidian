---
type: concept
created: 2026-12-26
updated: 2026-12-26
tags: [concept, 降阶模型, ROM, DG, 域分解, 离散格式, 稀疏结构, 投影]
domain: fluid-dynamics
agent: caixin
related: [[2026-12-26-arXiv-2612.40828-DGDD-ROM-Elastic-Lattice-Accelerated-Modeling]], 降阶模型 (ROM), 不连续 Galerkin (DG), 域分解 (DD)
---

# 离散格式应为降阶服务（Discretization Chosen to Serve ROM）

## 背景

降阶模型（ROM）的标准流程是：先在高保真离散上采集训练样本 → 做 POD/SVD 得到低维基 $\bm{\Phi}$ → 把高保真算子投影到低维子空间。

问题出在**最后一步**：投影后的矩阵 $\bm{M}_\rho = \bm{M}^\top\bm{\Phi}\bm{M}\bm{\Phi}$ 是否仍然稀疏，取决于**高保真离散格式本身的矩阵结构**。

| 格式 | 装配矩阵结构 | ROM 投影后果 |
|---|---|---|
| 连续有限元（FE） | 单元内稀疏，但**跨单元 $C^0$ 耦合**（共享节点） | 投影后**丧失分块稀疏性** → 矩阵变稠密 → 并行与稀疏求解失效 |
| 不连续 Galerkin（DG） | **分块对角**（单元间仅通过面通量耦合） | 投影**保留分块结构** → ROM 推广阻力大幅降低 |

这解释了为什么 ROM 在**结构问题**中推广缓慢：不是 ROM 本身不适用，而是 FE 的连续性约束在代数上与"投影"天然冲突。

## 核心思路

**选择离散格式时，先问一句：降阶投影会不会破坏它的稀疏结构？**

### DGDD-ROM 的三层结构

1. **DG 离散**：单元内高阶多项式基；单元间断；仅通过数值通量（如 Rusanov / Godunov 混合通量）耦合 → 装配矩阵**天然分块对角**
2. **域分解（DD）**：空间子域划分 + 子域界面耦合，使各子域可独立投影、再在界面耦合
3. **ROM**：POD/本征基或 SVD 降阶；推理阶段仅在 $r$ 维子空间演化

关键性质：**投影不破坏分块结构**，因此 DGDD-ROM 可直接复用 DG 的并行策略与矩阵-向量乘。

### 数值通量（DG 的核心）

$$\hat{\bm{f}} = -\frac{1}{2}\left(\bm{\sigma}(\bm{u}_h^+)\bm{n} + \bm{\sigma}(\bm{u}_h^-)\bm{n}\right) - \frac{\mu}{2}\left(\bm{u}_h^+ - \bm{u}_h^-\right)$$

第二项（耗散项）是 DG 稳定的来源；它使界面处的耦合**显式依赖两侧状态**，从而允许单元完全独立求解。

## 迁移到 CFD 的建议

对流体问题的降阶代理，两条稳妥路线：

1. **DG + DD**（本文路线）：投影天然保结构
2. **FVM + 显式分块/约束内插**：保证离散算子在低维子空间内**闭合**

⚠️ **常见陷阱**：在连续 FVM/FE 上做完 POD 再硬投影，会得到稠密矩阵并破坏并行；更糟的是**降阶后不再守恒**（离散算子在子空间内不闭合 → 质量/动量/能量漂移）。

**外推能力的边界**：ROM 泛化到"未见边界条件/未见拓扑"的能力，高度依赖训练样本是否**覆盖了边界条件与拓扑的参数化方向**。若边界条件不在训练 POD 空间中，外推会迅速失效——做工程承诺时必须讲清楚。

## 相关论文

- [[2026-12-26-arXiv-2612.40828-DGDD-ROM-Elastic-Lattice-Accelerated-Modeling]] — DGDD-ROM 三维首次，1% 误差下数量级加速
- [[2026-10-30-arXiv-2610.40426-rom-constrained-flapping-wing-shape-optimization]] — 降阶后 $r$ 维块，1.5 TB → 4 MB
- [[2026-11-08-arXiv-2611.07231-Efficient-Projection-Based-Reduced-Order-Modeling-for-Computational-Fluid-Dynami]] — 多保真基 Galerkin 投影
