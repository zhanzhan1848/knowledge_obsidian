---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, 多边形装配, 复杂性理论, ETR, Lean形式化]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05360
---

# The Complexity of Connecting Polygons

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | The Complexity of Connecting Polygons |
| **作者** | Tonan Kamata, Keigo Oka, Yushi Uno |
| **发表** | arXiv cs.CG / cs.CC 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05360) |
| **DOI** | arXiv:2612.05360 |
| **代码** | Lean 4 形式化 https://github.com/ogiekako/conn-lean |

---

## 核心贡献

> 研究 **Connected Polygon Assembly (CONN)** 的计算复杂性——多边形能否被平移/旋转成内部两两不相交、且**并集内部连通**的整体，给出 NP 与 ∃ℝ 之间的精细刻画。

1. **CONN 问题**：给定有理顶点简单多边形，能否通过平移与旋转（内部两两不相交）使其**并集的内部连通**。
2. **NP-完全归约**：CONN 与新问题 **PLL-ETR**（Planar-Length-List ETR）**多项式时间多一归约**等价。PLL-ETR 是实数存在理论（ETR）的一个限制：所有变量取自输入给出的公共有限集，该集合由平面内整数向量的有符号欧氏长度构成——其复杂性位于 **NP 与 ∃ℝ 之间**。
3. **条件等价**：CONN ∈ NP **当且仅当** PlanarSqrtSum ∈ NP（Planar Square-Root Sum：SqrtSum 限制到平面内整数向量的长度）。
4. **仅平移 → 强 NP-完全**：只允许平移（不允许旋转）时 CONN 强 NP-完全。
5. **允许旋转 → 存在性结论**：允许旋转时，**任意有限非空凸多边形族都能被装配成一个简单多边形**。
6. **Lean 4 形式化**：提供完整的 Lean 4 形式化验证（42 页 / 12 图）。

---

## 技术方案

### 核心思想

**关键区分**：多边形**装配（assembly）**中的"连接（connected）"要求。

```
CONN(P1..Pn)：
  存在 平移 ti, 旋转 Ri，使得
    (a) int(Pi) ∩ int(Pj) = ∅    ∀i≠j      ← 内部不相交
    (b) int(∪ Pi) 是连通的                       ← 连接性要求
```

**特例对比**：
- 仅平移 → 强 NP-完全（NP-hardness）
- 允许平移+旋转 → 凸多边形族总能装配成简单多边形（存在性，非判定问题）

这说明**旋转自由度是复杂性的分水岭**。

**ETR 的进入**：判定"某些长度能否通过旋转+平移使多边形首尾相接"本质上是在问"是否存在实数解满足一组方程"，这正是 ETR 的 territory。PLL-ETR 的变量被限制在"平面内整数向量的有符号长度"的有限集内，因此落在 NP 与 ∃ℝ 之间。

### 关键技术

| 技术 | 说明 |
|------|------|
| Connected Polygon Assembly (CONN) | 本文核心问题 |
| PLL-ETR | 新定义的问题：变量限于平面整数向量长度集合 |
| ∃ℝ | 实数存在理论，复杂性上界 |
| Strong NP-completeness | 仅平移情形的硬度 |
| Rotation Freedom | 复杂性的关键分水岭 |
| Lean 4 Formalization | 完整机器验证 |

---

## 公式

```math
\text{(1) CONN 判定}\quad
\exists\; (t_i, R_i):\quad
\Big(\forall i \ne j:\ \mathrm{int}(P_i) \cap \mathrm{int}(R_i P_j + t_j) = \emptyset\Big)
\;\wedge\;
\mathrm{int}\Big(\bigcup_i (R_i P_i + t_i)\Big) \text{ 连通}

\text{(2) 归约}\quad
\text{CONN} \equiv_m^p \text{PLL-ETR},
\qquad
\text{CONN} \in \mathrm{NP} \iff \text{PlanarSqrtSum} \in \mathrm{NP}

\text{(3) 仅平移}\quad
\text{CONN}_{\text{translation-only}} \text{ 强 NP-完全}

\text{(4) 允许旋转}\quad
\forall\, \text{有限非空凸多边形族} \{P_1,\dots,P_n\}:\quad
\exists\; \text{装配成简单多边形}
```

---

## 实验结论

- **类型**: 纯理论 + Lean 4 形式化
- **结果**: 见上；Lean 4 形式化已公开

---

## 局限性

- 依赖 **∃ℝ** 的未解问题（NP vs ∃ℝ 的间隙），最终分类悬而未决
- 多边形为**简单多边形**且顶点有理数
- 装配要求**并集内部连通**，比"并集连通"更强

---

## 相关工作

- [[2026-12-04-Covering-Things-with-Disjoint-Things]]
- [[2026-12-04-Almost-All-Convex-Polyhedra-No-Common-Unfolding]]
- [[2026-12-04-MI-SOCP-2D-Tiling]]
- [[2026-11-05-Topology-Aware-RL-CAD-All-Hexahedra]]
- [[多边形装配]]
- [[ETR复杂性]]

---

## 实现建议

- **实现难度**: 极高（理论）
- **预期性能**: N/A
- **适用场景**:
  - **CAD 零件自动拼装 / 板材下料优化**的理论边界
  - 理解"为什么带旋转的 2D 排样/拼板在一般情况下难以精确判定" → 实际工程应用应采用**启发式 + 数值容差**
- **开源参考**: Lean 4 形式化 github.com/ogiekako/conn-lean（可作为学习 ETR 归约构造的范本）
