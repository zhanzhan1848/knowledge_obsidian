---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 持久同调, 洪水复形, Delaunay纤维, 点云拓扑, 计算拓扑]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05455
---

# Persistent Homology of Full Flood Complexes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Persistent Homology of Full Flood Complexes |
| **作者** | Marco Campos, William Ott |
| **发表** | arXiv math.AT / cs.CG 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05455) |
| **DOI** | arXiv:2612.05455 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 系统研究 **full Flood 复形**（每个点都是地标）的持久同调，给出**高维下的失败反例**与**可分解定理**。

1. **背景**：Flood 复形被引入用于在低环境维数下**近似大规模点云的持久同调**（比 Vietoris–Rips 便宜得多）。
2. **维度失效（关键负面结果）**：给出一个 ℝ³ 中的**四点构型**，证明平面上的 "full Flood 与 Alpha 之间的同伦等价"**不能推广到更高维**。
3. **可分解定理**：full Flood 持久同调**自然分裂**为 **Alpha 持久同调 ⊕ 相对持久同调**（对应 (pair) 的），后者给出额外区间。
4. **度数限制**：利用 **Delaunay 纤维的几何**与**离散 Morse 理论**，证明这些额外区间**只能出现在度数 $1,\ldots,d-2$**。
5. **Bottleneck 界**：由 Delaunay 纤维上的滤流值导出瓶颈界，并结合几何上界；据此把 landmark Flood 的**平面近似保证推广到任意维点云**。

---

## 技术方案

### 核心思想

```
点云 X ⊂ ℝ^d（一般位置）
   ↓
full Flood 复形（每点皆地标）
   ↓
PH(Full Flood)  ≅  PH(Alpha)  ⊕  PH_rel((X, α))
                            ↑
              额外区间只出现在度数 1..d-2
   ↓
Bottleneck 界（来自 Delaunay 纤维的滤流值 + 几何上界）
```

**关键洞察**：**"landmark" 越多，持久同调越丰富，但近似保证越难证明**。Full Flood 把所有点变地标，换来的是需要在高维重新论证近似性——论文给出 ℝ³ 反例说明这个代价是实打实的。

### 关键技术

| 技术 | 说明 |
|------|------|
| Full Flood Complex | 每个点同时作为采样点与地标 |
| Alpha Complex | 精确计算基（用于对照） |
| Relative Persistence | 相对持久同调，提供额外区间 |
| Delaunay Fibers | 几何对象，承载滤流值 ⇒ 界与度数限制的来源 |
| Discrete Morse Theory | 论证额外区间只出现在中间度数 |
| Bottleneck Bound | 近似误差的定量保证 |

---

## 公式

```math
\text{(1) 分解}\quad
\mathrm{PH}(\text{Full Flood}) \;\cong\;
\mathrm{PH}(\text{Alpha}) \;\oplus\; \mathrm{PH}_{\mathrm{rel}}\bigl((X,\alpha)\bigr)

\text{(2) 度数限制}\quad
\text{额外区间仅存在于度数 } p \in \{1,\dots,d-2\}
\quad (d\ge 2)

\text{(3) 瓶颈界}\quad
\beta_2^{\mathrm{b}}(X)
\le
\min\Bigl\{
\underbrace{\max_{f\in \mathcal{D}} \mathrm{dur}(f)}_{\text{Delaunay 纤维滤流值}},
\underbrace{G(X,d)}_{\text{几何上界}}
\Bigr\}
```

---

## 实验结论

- **理论工作**（Campos & Ott，Otterbein 计算拓扑学派）
- **主要结论**：高维近似不成立（ℝ³ 四点反例）；但通过 Alpha ⊕ Relative 分解 + Delaunay 纤维界，仍可获得**任意维的近似保证**
- **实践含义**：平面上的 landmark Flood 近似经验规则**不能照搬到 3D+**

---

## 局限性

- 纯理论，无实现与实验数据
- "一般位置"假设（两两距离互异等）在真实数据上不总满足
- 瓶颈界的几何上界 $G(X,d)$ 的紧致性需查原文
- 与实际工程中的近似参数选择（Flood 的地标子采样策略）的直接对接未展开

---

## 相关工作

- [[持久同调]]
- [[Alpha复形]]
- [[Delaunay三角剖分]]
- [[2026-12-04-Boundary-vs-Coboundary-Reduction-Geometry]]
- [[2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay]]
- [[2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex]]
- [[2026-12-05-Bouquet2D-Persistence-Vineyard-Visualization]]

---

## 实现建议

- **实现难度**: 🔴 极高（理论工作，无直接实现路径）
- **数值稳定性**: N/A
- **推荐**: ⚠️ **理论参考（重要警示）** — 落地含义很直接：**若自研管线在 3D 及以上维度使用 landmark-based Flood 近似持久同调，必须验证近似误差界**，不能直接沿用平面经验；论文给出的 Alpha ⊕ Relative 分解可作为误差来源诊断工具
- **开源参考**: GUDHI（Alpha 复形）、Ripser / GUDHI（持久同调）可作对照实现；libigl `igl::point_mesh_sq_face_dist`
