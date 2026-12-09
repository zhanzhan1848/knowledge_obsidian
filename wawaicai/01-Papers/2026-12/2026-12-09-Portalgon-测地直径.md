---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 计算几何, 测地距离, 多边形曲面, 直径算法, 近似算法]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.09844
---

# Computing the geodesic diameter of portalgons

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Computing the geodesic diameter of portalgons |
| **作者** | Gao, Yihe, Kisfaludi-Bak, Sándor, Lidón, Roger |
| **发表** | arXiv:2612.09844v1 2026/12/06 |
| **分类** | Computational Geometry (cs.CG) |
| **链接** | [原文](https://arxiv.org/abs/2612.09844) · [PDF](https://arxiv.org/pdf/2612.09844) |
| **备注** | 54 pages, 13 figures |

---

## 核心贡献

> **首次证明多边形曲面（portalgon）的测地直径可在带开方运算的实 RAM 上多项式时间精确计算**，并给出 $(1-\varepsilon)$-近似与真正次二次（乃至近线性）的 FPTAS。

---

## 摘要

Diameter is one of the fundamental measures of a metric space, and its computation in continuous settings remains a challenging algorithmic problem. We give algorithms to compute the geodesic diameter of polygonal surfaces, more precisely portalgons, which are surfaces obtained by gluing triangles. We prove that the diameter of any portalgon can be computed in polynomial time on a real RAM equipped with a square root operation. The key to our algorithm is a topological argument that yields a polynomial bound on the number of edge sequences that shortest paths can traverse. This is followed by optimization of the (squared) distance function over a set defined by a multivariate expression involving addition, multiplication, and square roots of constant size. To optimize over such sets, we propose a technique to convert them into Boolean expressions of polynomial inequalities. To obtain more efficient algorithms, we study $(1-\varepsilon)$-approximations for any $\varepsilon>0$. We give an FPTAS for the diameter of portalgons with truly subquadratic (or even near-linear) dependence on the input size under three conditions, all of which can be met by some triangulation of any portalgon. In particular, for fixed $\varepsilon>0$ our algorithm achieves near-linear running time for polygons with holes as well as for surfaces of constant Euler genus that can be immersed into Euclidean space whose triangulation has constant aspect ratio.

---

## 技术分析

### 问题定义

**直径**是度量空间的基本测度，其连续情形下的计算仍是困难算法问题。

本文研究**多边形曲面的测地直径**：surface 由三角形粘合而成（portalgon = portal 曲面，经典来自 Gr能把曲面粘成球面的「粘合」构造）。

### 核心结果

| 结果 | 内容 |
|------|------|
| **精确算法** | 在配备**开方运算**的实 RAM 上，任意 portalgon 的直径可**多项式时间**精确计算 |
| **关键引理** | 一个**拓扑论证**给出：最短路可能穿越的**边序列数量有多项式上界** |
| **技术核心** | 在由「含加、乘、常数次开方的多元表达式」定义的集合上优化**（平方后的）距离函数**；将其转换为**布尔化的多项式不等式表达式** |
| **近似算法** | 对任意 $\varepsilon > 0$ 的 $(1-\varepsilon)$-近似；**FPTAS**，对 portalgon 直径具有**真正次二次（甚至近线性）**的 $t$ 依赖 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 精确算法：多项式（实 RAM 模型），具体阶数取决于「边序列数上界」与布尔化优化的代价；FPTAS：次二次 / 近线性于 $t$ |
| **空间复杂度** | 未在摘要量化 |
| **算法复杂度** | 🔴 **高（理论）** —— 涉及实 RAM 模型、多项式不等式的布尔化、非线性优化的编译 |
| **数值稳定性** | ⚠️ **需留意** —— 实 RAM 模型假设**精确开方**与精确比较；实数实现需处理 $\varepsilon$ 截断与代数数判定（可用区间算术 / 符号代数） |
| **依赖项** | 理论工作，无直接依赖；实现可参考 CGAL 的代数核或 Maple/SymPy 的 CAD（圆柱代数分解） |

### 为什么值得关注

**测地直径是网格处理的隐式基石**：

- 纹理图集分块（已知图集半径 → 决定 UV 分块数）；
- 测地网格重参数化（Fang–Lo 算法的核心量）；
- 测地距离场计算、Dijkstra 网格算法；
- 路径规划（机器人、动画角色导航）。

「**多项式时间精确可算**」是一个**理论上界**的突破 —— 此前这类问题甚至没有多项式算法。

### 可行性结论

⚠️ **理论参考，不建议直接实现** —— 实 RAM 精确算术在工程上不可行（须退化为 $\varepsilon$-近似或使用浮点 + 容差）。

但**强烈建议作为方法论参考**：特别是「**通过拓扑论证给最短路边序列数设多项式上界**」这一思路，可用于改进我们自己的测地算法剪枝策略。FPTAS 部分则给出了「近似能换到什么代价」的定量答案。

---

## 相关笔记

- [[测地距离]]
- [[Dijkstra网格算法]]
- [[纹理图集分块]]
- [[Fang-Lo测地重参数化]]

---

## 开源参考

- 理论工作，无实现
- 参考实现：CGAL `Shortest_paths_on_triangle_mesh`、libigl `geodesic`（仅三角网格实用近似）
