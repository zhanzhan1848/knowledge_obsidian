---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, 参数化复杂性, 线段覆盖, 凸多边形补片, 几何覆盖]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05607
---

# Covering Things with Disjoint Things: From Segments to Planar Patches

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Covering Things with Disjoint Things: From Segments to Planar Patches |
| **作者** | Madhumita Kundu, Soumi Nandi |
| **发表** | arXiv cs.CG 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05607) |
| **DOI** | arXiv:2612.05607 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 研究"用至多 k 个**两两不相交**的几何对象覆盖点集 P"的计算复杂性，给出**线段情形**的 FPT 算法，并证明**凸多边形补片**情形在 ℝ³ 中已是 W[1]-hard。

1. **问题定义**：平面补片（planar patch）定义为闭有界平面子集，且包含其任意两点间的线段（即**凸集**）。研究 P 能否被至多 k 个两两内部不相交的几何对象覆盖。
2. **离散 vs 连续设定**：离散情形中覆盖对象从给定候选族中选；连续情形中可自由选择。
3. **无不相交约束时是 FPT**：自由选择线段或平面补片的覆盖问题在任意固定维度下对 k 是固定参数可解的。
4. **线段离散情形 W[1]-hard**：候选线段作为输入一部分时，即使在平面内也对参数 k 为 W[1]-hard。
5. **线段连续情形的 FPT 算法**：对任意 d，自由选择的线段覆盖问题有 **2^{O(k log(k+2))} · |I|^{O(1)}** 时间算法（|I| 为输入二进制编码长度）。算法分三步：识别解中**必须支撑线段**的直线、对额外支撑直线做**有界搜索**、用**局部修复（local repair）** 过程保持覆盖性与两两不相交性。
6. **凸补片情形 W[1]-hard**：自由选择的紧凸平面补片在 ℝ³ 中已对 k 为 W[1]-hard；即使每个补片必须是**至多 13 顶点的凸多边形**，硬度依然保持。

---

## 技术方案

### 核心思想

**核心张力**：去掉"两两不相交"约束 → FPT；加上该约束 → 复杂性显著上升。

```
自由选择线段覆盖（任意维度 d）
   ├─ 识别解中必须被支撑的直线    (forced supporting lines)
   ├─ 对额外支撑直线做有界搜索    (bounded search over extra lines)
   └─ 局部修复：保持覆盖 + 两两不相交  (local repair)
   ↓
2^{O(k log(k+2))} · |I|^{O(1)}
```

**为什么需要"局部修复"**：删除某些线段后可能破坏不相交性，需要局部调整而不损失覆盖。

### 关键技术

| 技术 | 说明 |
|------|------|
| Planar Patch | 含任意两点线段的闭有界平面子集（= 凸集） |
| Forced Supporting Lines | 任何解都必须使用的支撑直线识别 |
| Bounded Search | 对额外支撑直线的有界搜索 |
| Local Repair | 保持覆盖性与不相交性的局部调整 |
| W[1]-hardness | 参数化复杂性下界 |
| FPT | 固定参数可解算法 |

---

## 公式

```math
\text{(1) 问题}\quad
\text{Cover-Patch}(P, k):\quad
\exists\; P_1,\dots,P_m \ (m \le k),\quad
P = \bigcup_{i=1}^{m} P_i,\qquad
\mathrm{int}(P_i) \cap \mathrm{int}(P_j) = \emptyset\ (i \ne j)

\text{(2) 线段连续情形复杂度}\quad
T(k, |I|) = 2^{\mathcal{O}(k\log(k+2))}\,|I|^{\mathcal{O}(1)}

\text{(3) 凸补片硬度}\quad
\text{Cover-Patch}_{\text{convex}} \text{ 在 } \mathbb{R}^3 \text{ 中 W[1]-hard}
\quad(\text{即使补片为 } \le 13 \text{ 顶点的凸多边形})
```

---

## 实验结论

- **类型**: 纯理论（无实验）
- **结果**: 见上；给出连续线段情形的显式 FPT 算法

---

## 局限性

- 覆盖对象限于**线段**与**平面凸补片**，不含曲面片/一般多边形区域
- W[1]-hardness 结论意味着实际问题中该设定**没有** FPT 算法（除非 FPT=W[1]）
- 凸补片的连续情形在 ℝ² 的情形文中未详述（摘要给出的是 ℝ³ 的硬度）

---

## 相关工作

- [[2026-12-04-Almost-All-Convex-Polyhedra-No-Common-Unfolding]]
- [[2026-12-04-Complexity-of-Connecting-Polygons]]
- [[2026-12-04-MI-SOCP-2D-Tiling]]
- [[计算几何参数化复杂性]]
- [[凸分解]]

---

## 实现建议

- **实现难度**: 高（理论结果，落地需自行设计）
- **预期性能**: 线段连续情形 2^{O(k log k)} 指数于 k，k 大时不可行
- **适用场景**:
  - **参数化几何中的"不相交图元覆盖"** 问题建模参考（如用不相交三角形/四边形覆盖参数域）
  - 说明"要求图元两两不相交"会**大幅提高计算难度** → 工程上应放松为"允许重叠但控制重叠度"
- **对墨鱼丸建议**: 做 UV/四边形域分解时，明确把"图元严格不相交"作为硬约束会引入 W[1]-hard 的复杂性，实际实现应采用**重叠容差 + 局部修复**的实用近似
