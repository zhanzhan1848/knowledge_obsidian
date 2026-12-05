---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, Dowker同调, 单纯复形, 点云与网格, 配准, 稳定性定理]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03919
---

# PL Dowker: Dowker persistent homology of point clouds witnessed by simplicial complexes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PL Dowker: Dowker persistent homology of point clouds witnessed by simplicial complexes |
| **作者** | David Lanners, Adam Onus |
| **发表** | arXiv cs.CG / math.AT 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.03919) |
| **DOI** | arXiv:2612.03919 |
| **代码** | https://github.com/somepineapple98/PL-dowker |

---

## 核心贡献

> **首个支持"点云 + 几何单纯复形"配对的 Dowker 持久同调实现**，并证明新的稳定性结果。

1. **动机**：Dowker 持久同调是研究**成对点云之间交互形状**的有力工具。但现代数据常天然表示为**更高维结构**（线、网格），点云只是真实数据的**近似**。
2. **方法（PL Dowker）**：引入第一个支持"**一个点云 + 一个几何单纯复形**"的 Dowker PH 实现。
3. **计算方式**：证明该滤流可通过求解**可管理数量的二次规划（quadratic programs）与距离查询**来计算。
4. **效率**：实现比"从单纯复形下采样"的现有方法**出奇地高效**。
5. **新稳定性定理**：证明 Dowker PH 的新稳定性结果。

---

## 技术方案

### 核心思想

```
点云 A ⊂ ℝ^p        (如：源扫描)
单纯复形 K (几何网格)  (如：目标 CAD/三角网格)
   ↓
Dowker 滤流（双边关系：K 与 A 之间的双复形）
   ↓
二次规划 + 距离查询  ⇒  计算滤流
   ↓
Dowker 持久同调  →  交互形状特征
   ↓
新稳定性定理  →  误差可控
```

**关键洞察**：当一侧数据"天生是高维结构"时，强行下采样到点云会**丢失结构信息**。PL Dowker 让两种表示**原生共存**。

### 关键技术

| 技术 | 说明 |
|------|------|
| PL Dowker Filtration | 点云 × 单纯复形的双边 Dowker 滤流 |
| Quadratic Program Formulation | 滤流计算归结为可管理的 QP 数量 |
| Distance Queries | 距离查询为主操作 |
| Stability Result | 新的 Dowker PH 稳定性定理 |
| No-Downsampling | 避免从单纯复形下采样 ⇒ 保留结构 |

---

## 公式

```math
\text{(1) Dowker 双复形}\quad
D(A,K) = \{(a,\sigma) \mid a \in A,\; \sigma \in K,\; a \in \mathrm{carrier}(\sigma)\}

\text{(2) 滤流}\quad
K_{A \times K}(t) = \bigl\{\sigma \in K : \exists a \in A_t,\; a \in \mathrm{carrier}(\sigma)\bigr\}
\quad\text{按距离阈值 }t\text{ 递增}

\text{(3) 稳定性（论文新结果）}\quad
d_B\!\left(\mathcal{D}, \mathcal{D}'\right) \;\le\; \Phi\!\left(d_{A\times K}, d_{A'\times K'}\right)
\quad\text{（图距离 }d_B\text{ 意义下）}
```

---

## 实验结论

- **实现**：支持点云 + 单纯复形的 Dowker PH
- **效率**：优于需从单纯复形下采样的现有方法
- **理论**：新稳定性结果
- **配套发布**：开源代码（github.com/somepineapple98/PL-dowker）

---

## 局限性

- 依赖二次规划求解器 ⇒ 大规模问题受求解器性能限制
- 仅处理"一云一复形"的配对，不支持两个复形
- 距离查询在点到复形的距离上需专门的加速结构
- 稳定性界的紧致性与实用阈值设定需查原文

---

## 相关工作

- [[持久同调]]
- [[Dowker同调]]
- [[2026-12-05-Persistent-Homology-Full-Flood-Complexes]]
- [[2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex]]
- [[2026-12-05-Structure-Constrained-OT-Pulmonary-Vessel-Registration]]

---

## 实现建议

- **实现难度**: 🔴 高（需要点-复形距离结构 + QP 求解 + 持久同调约化）
- **数值稳定性**: 🟡 中（QP 求解容差、浮点距离在退化构型下需处理）
- **依赖**: QP 求解器（OSQP / Gurobi）；GUDHI 或自研持久同调约化
- **推荐**: ✅ **推荐采纳（几何配准场景价值明确）** — 若自研管线需要"把 CAD/网格资产对齐到扫描点云"并希望用**拓扑**而非仅距离做验证，PL Dowker 提供了原生支持（点云 vs 网格）的拓扑签名，且代码已开源；适合作为**配准结果的拓扑级验证器**
- **开源参考**: GUDHI（Cubical/Alpha 复形）；代码 https://github.com/somepineapple98/PL-dowker
