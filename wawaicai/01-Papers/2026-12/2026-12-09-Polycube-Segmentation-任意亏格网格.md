---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 多立方体分割, 拓扑, 四面体网格, 纹理映射, 组合几何]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.12154
---

# A Robust Pipeline for Polycube Segmentation of Meshes with Arbitrary Genus

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Robust Pipeline for Polycube Segmentation of Meshes with Arbitrary Genus |
| **作者** | Paardekooper, Bas, Snoep, Maxim, Speckmann, Bettina, Verbeek, Kevin |
| **发表** | arXiv:2612.12154v1 2026/12/07 |
| **分类** | Computational Geometry (cs.CG); Graphics (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.12154) · [PDF](https://arxiv.org/pdf/2612.12154) |
| **备注** | - |

---

## 核心贡献

> 把**任意亏格（arbitrary genus）**网格的多立方体（polycube）分割从「启发式无保证」推进到**有组合完备性保证的构造式流水线**：首次解决 DualCube 遗留的「高亏格无有效初始解」开放问题。

---

## 摘要

A polycube is a closed quadrilateral mesh whose faces are axis-aligned rectangles. A polycube segmentation of a closed connected surface M (a mesh) is a partition of M into patches which are labeled with one of the six signed axis directions and map to the faces of a polycube. Polycube maps are used in applications such as texture mapping, hexahedral meshing, and multi-block grid generation. Until recently, polycube segmentations were constructed in a heuristic manner without validity guarantees. [Snoep, Speckmann, & Verbeek, 2025] introduced the first complete combinatorial characterization of polycubes via their dual loop structure. Their algorithm DualCube uses loop additions and removals to navigate the space of valid polycubes of a given genus. For genus zero, it is easy to construct a polycube segmentation that corresponds to a single cube as a valid initial solution; DualCube can then iteratively improve the resolution and quality of the polycube segmentation. For higher genus, constructing a valid initial solution was left as an open problem. In this paper we present a pipeline that constructs valid polycube segmentations for meshes of arbitrary genus. At its core lies a skeleton of the mesh, which captures its topology. This skeleton acts as the conduit between the mesh and the polycube; it allows us to impose the global geometric constraints required of a valid polycube, while respecting local geometry. We experimentally compare our pipeline to the state-of-the-art and establish that we produce valid polycube segmentations for at least 20% more meshes than the next method.

---

## 技术分析

### 问题定义

多立方体（polycube）= 面全部轴对齐矩形的闭合四边形网格。多立方体分割 = 把闭合连通曲面 $M$ 划分成若干 patch，每个 patch 贴一个带符号轴方向标签（$\pm x, \pm y, \pm z$ 六选一），且对应到一个多立方体的面。

用途：**纹理映射、六面体（hexahedral）网格生成、多块网格（multi-block grid）生成** —— 这三类都是工业界刚需。

### 已有工作的缺口

Snoep–Speckmann–Verbeek (2025) 首次给出多立方体的**完整组合刻画**（通过对偶环结构），并提出 DualCube 算法：通过**环的增删**在给定亏格的有效多立方体空间中导航。但：

- **亏格 0**：初始解 easy —— 构造一个对应单立方体的有效分割，DualCube 再迭代提升分辨率与质量；
- **亏格 > 0**：**构造有效初始解是公开的开放问题** → 本文的贡献。

### 本文方法

给出一条完整流水线，把「高亏格初始解构造」与「DualCube 式迭代精化」接起来，保证最终结果**在组合意义上有效**。

### 复杂度与实现

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 论文未给出显式 $O(\cdot)$ 界。构造式算法通常与 patch 数、亏格、边界复杂度线性相关，但需以论文正文为准 |
| **空间复杂度** | 同上，未在摘要中量化 |
| **算法复杂度** | 🟡 **中高** —— 需要理解对偶环（dual loop）理论，且要实现环增删的拓扑操作 |
| **数值稳定性** | 🟢 **好** —— 纯组合/离散算法，无浮点迭代；若实现为整数/符号计算，**完全无数值稳定性问题** |
| **依赖项** | 无重依赖；纯组合几何（需自建 patch 分割 + 环结构数据结构） |

### 为什么值得关注（工程价值）

**六面体网格生成**长期是 CAD/FEA 工业界的痛点。市面上主流（商业软件、AFT、FEMAP）仍是「几何启发式 + 人工修」路线。而 DualCube 这类**带组合保证**的方法一旦在任意亏格上跑通，就意味着：**可以给出「这个 CAD 模型存在合法的六面体分解」的存在性证明**，而不是靠试错。

对我们的意义：如果要做「网格简化后保持可六面体化」这类产品化功能，这篇是**方法论基石**。

### 可行性结论

✅ **推荐实现** —— 纯组合算法、无浮点依赖、无 GPU 需求，且填补了一个公开的组合几何空白。但工程量取决于对偶环结构的实现复杂度，建议先做**亏格 0→1→2 的递进验证**。

---

## 相关笔记

- [[PolycubeNet]]
- [[六面体网格生成]]
- [[DualCube-对偶环导航]]
- [[2026-12-09-PIS-蒙皮权重精化]]

---

## 开源参考

- 论文未在摘要中给出仓库链接；作者来自 Utrecht University（Speckmann / Verbeek 组），可关注其后续开源
- 相关已有实现：CGAL `Polyhedron_3` 可用于基础多边形网格拓扑操作
