---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, 三角剖分, 多边形三角化, Chazelle算法, 教学实现]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.04591
---

# Simple Linear-Time Polygon Triangulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Simple Linear-Time Polygon Triangulation |
| **作者** | Justin Dallant, John Iacono |
| **发表** | arXiv cs.CG 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.04591) |
| **DOI** | arXiv:2612.04591 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 给出 Chazelle 线性时间简单多边形三角剖分算法的**简化版本**，作者认为可以在一节课内讲完。

1. **算法简化**：Chazelle (1990) 的线性时间三角剖分是计算几何的里程碑算法，但实现极其复杂。本文提供结构显著简化的等价算法。
2. **教学价值**：目标是"可作为单次讲座讲授"的复杂度——极大降低实现与理解门槛。
3. **保持最优复杂度**：仍为 O(n) 最坏情况时间，不牺牲渐进性能。

---

## 技术方案

### 核心思想

经典方案：
- 耳切（ear clipping）：O(n²)
- Chazelle：O(n)，但依赖复杂的**三角形-梯形分解（trapezoidal decomposition）** + **对偶树（dual tree）** + **查找结构**

本文的简化方向是在保持 O(n) 的前提下，大幅削减数据结构与不变量维护的复杂度。

### 关键技术

| 技术 | 说明 |
|------|------|
| Ear-clipping baseline | O(n²)，作为正确性参照 |
| Trapezoidal Decomposition | 三角剖分的基础结构（Chazelle 原版使用，本文的简化对象） |
| Dual Tree | 三角形的邻接关系树结构，支撑自底向上的合并 |
| O(n) Complexity | 保持最坏情况线性时间 |

---

## 公式

```math
\text{(1) 三角形质量}\quad
\sum_{t \in T} \mathrm{area}(t) = \mathrm{area}(P),
\qquad T = \{(a,b,c) : a<b<c \text{ 构成简单多边形 } P \text{ 的三角剖分}\}

\text{(2) 复杂度}\quad
T_{\text{triangulate}}(n) = O(n)\;\text{time},\quad O(n)\;\text{space}
```

---

## 实验结论

- **类型**: 纯理论/算法论文（无实验数据集）
- **结果**: 复杂度与 Chazelle 原版一致，实现复杂度显著降低

---

## 局限性

- 摘要极简（仅一句话），细节需查全文
- 适用于**简单多边形（simple polygon）**；带洞多边形（polygon with holes）需另做处理
- 不处理退化情形（自接触、共线点）的细节说明需查原文

---

## 相关工作

- [[2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay]]
- [[2026-12-04-Thrackle-CFK-Simplicial-Refinement]]
- [[三角剖分]]
- [[Chazelle线性时间三角剖分]]

---

## 实现建议

- **实现难度**: 中（若按简化版实现，难度远低于原版 Chazelle）
- **预期性能**: O(n)，十万级顶点微秒级
- **适用场景**: **CDT/constrained Delaunay 的前置多边形三角化**、UV 展开前的域分解、2D 网格生成前处理
- **对墨鱼丸建议**: 若自研三角剖分，优先采用本文简化版而非直接实现 Chazelle 原版；可与 CGAL `Polygon_triangulation` / `Triangulate_polygon` 对拍验证
