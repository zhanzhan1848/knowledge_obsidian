---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 持久同调变换, PHT, 葡萄园, 分岔集, 可视化工具]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03893
---

# Visualising persistence transforms and bifurcation sets: Bouquet2D and BouquetPHT

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Visualising persistence transforms and bifurcation sets: Bouquet2D and BouquetPHT |
| **作者** | Erin Chambers, Shankha Shubhra Mukherjee, Rohit Roy, Mathijs Wintraecken |
| **发表** | arXiv cs.CG 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.03893) |
| **DOI** | arXiv:2612.03893 |
| **代码** | 交互式 Web 工具（Bouquet2D / BouquetPHT） |

---

## 核心贡献

> 为 **PHT / RPT 的"葡萄园（vineyard）"**提供交互式可视化和**分岔集（bifurcation set）**的计算工具。

1. **背景**：
   - **PHT（Persistent Homology Transform）**：用每个方向上的**子水平集持久图**编码形状。
   - **RPT（Radial Persistence Transform）**：给环境中**每个点**一个由距离滤流得到的持久图。
   - 二者都是**单射的**，已在数据分析管线中作为形状描述子取得成功。
2. **葡萄园现象**：任一设置下，一参数时变函数族会生成一个**葡萄园（vineyard）**；近期一系列论文表明葡萄园中**会出现单值性（monodromy）与打结（knotting）**，**即使在低维**。
3. **本文工具**：
   - **Bouquet2D**：平面形状的 **RPT** 沿**中心点环路**的可视化；
   - **BouquetPHT**：ℝ³ 中**曲线与曲面**的 **PHT** 沿**球面方向环路**的可视化。
4. **分岔集**：**临界点退化或临界值重合**的地方构成**分岔集**，它提供了研究持久图变化的几何框架。
5. **交互能力**：两个工具**同时显示分岔集与对应的葡萄园**，并允许用户**编辑样条环路**来探索葡萄园的拓扑与单值性。
6. **理论贡献**：对平面 RPT，在 Bruce–Giblin–Gibson 关于**对称集与焦点集**的工作基础上继续推进；对 ℝ³ 中的 PHT，**显式定义分岔集**并给出**曲线与曲面的计算算法**。
7. **经典联系**：**抛物面提升（paraboloid lifting）**把曲线的平面 RPT 与其 ℝ³ 提升的 PHT 联系起来。

---

## 技术方案

### 核心思想

```
形状 X ⊂ ℝ² 或 ℝ³
   ↓
PHT: 每个方向 u 上 → 持久图 D_u
   ↓
RPT: 每个中心点 c 上 → 持久图 D_c
   ↓
沿环路（方向环 / 中心点环）参数化 → 一族持久图
   ↓
= 葡萄园 (vineyard)：曲线在 (u, 出生-死亡) 空间中的轨迹
   ↓
分岔集（临界点退化 / 临界值重合处）
   ↓
交互式可视化 + 样条环路编辑 → 探索拓扑与单值性
```

**关键洞察**：**葡萄园的单值性（monodromy）意味着"绕一圈回来，持久图可能变了"**——这是形状描述子在循环方向上的隐藏脆弱性。分岔集正是这类变化的"事件点"。

### 关键技术

| 技术 | 说明 |
|------|------|
| Bouquet2D | 平面 RPT 沿中心点环路的交互可视化 |
| BouquetPHT | ℝ³ 曲线/曲面 PHT 沿球面方向环路的交互可视化 |
| Bifurcation Set | 临界点退化 + 临界值重合的集合 |
| Vineyard Topology & Monodromy | 葡萄园的拓扑与单值性分析 |
| Spline Loop Editing | 用户可编辑样条环路做探索 |
| Paraboloid Lifting Relation | 曲线平面 RPT ↔ ℝ³ 提升 PHT |
| Focal Sets / Symmetry | 继承 Bruce–Giblin–Gibson |

---

## 公式

```math
\text{(1) PHT}\quad
\mathrm{PHT}(X) = \bigl\{ D_u(X) \bigr\}_{u \in S^{d-1}},
\qquad D_u(X) = \mathrm{PH}\bigl(X \cap \{x : \langle x,u\rangle \le t\}\bigr)_t

\text{(2) RPT}\quad
\mathrm{RPT}(X) = \bigl\{ D_c(X) \bigr\}_{c \in \mathbb{R}^d},
\qquad D_c(X) = \mathrm{PH}\bigl(X \cap \overline{B}(c,r)\bigr)_r

\text{(3) 葡萄园}\quad
\mathcal{V} = \{\, (u(t),\, b, d) \,\} \subset S^{d-1}\times\mathbb{R}^2
\quad\text{（出生-死亡对随方向变化的轨迹）}

\text{(4) 分岔集}\quad
\mathcal{B} = \bigl\{u : \exists\, t,\ \text{临界点退化} \;\vee\; \text{临界值重合}\bigr\}
```

---

## 实验结论

- **工具**：两个交互式 Web 工具，同时显示葡萄园与分岔集
- **能力**：编辑样条环路以探索拓扑与单值性
- **理论**：显式定义 ℝ³ PHT 分岔集 + 曲线/曲面的计算算法
- **继承**：平面 RPT 部分建立在对**对称集与焦点集**研究的基础上

---

## 局限性

- 工具面向**研究/教学**，非生产管线组件
- 计算 PHT/RPT 本身代价高（需对每个方向/中心重算持久同调）
- ℝ³ PHT 的分岔集计算算法只在曲线/曲面上给出，**一般网格未覆盖**
- 交互式 Web 工具对大网格的实时性受限

---

## 相关工作

- [[持久同调]]
- [[持久同调变换]]
- [[2026-12-05-Persistent-Homology-Full-Flood-Complexes]]
- [[2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex]]
- [[2026-12-04-Boundary-vs-Coboundary-Reduction-Geometry]]

---

## 实现建议

- **实现难度**: 🟡 中（工具侧中等；核心是 PHT/RPT 与分岔集计算）
- **数值稳定性**: 🟡 中（持久同调约化对退化构型敏感；临界值重合检测需容差）
- **依赖**: GUDHI / Ripser（持久同调）；Web 端可用 WebGL/Three.js
- **推荐**: ✅ **推荐作为分析工具（诊断价值高）** — 若自研管线使用 PHT/RPT 作为形状描述子或配准特征，**分岔集可视化能定位"描述子不稳定的方向"**——这是排查"为什么两个明明相似的形状得到完全不同的特征"的有力诊断工具；特别是**抛物面提升关系**说明平面与空间版本可互相推导，可显著降低实现成本
- **开源参考**: GUDHI（Rips/Alpha 复形 + 持久同调）；Ripser（高效条形码）
