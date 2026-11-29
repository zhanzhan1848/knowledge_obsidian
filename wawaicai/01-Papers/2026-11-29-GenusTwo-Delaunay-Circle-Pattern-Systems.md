---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, 几何处理, 计算几何, Delaunay三角化, Voronoi图, 双曲曲面, Teichmuller空间, 形式化验证, Lean4, 组合几何]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
source: https://arxiv.org/abs/2611.29848
---

# Circle-Pattern Linear Systems for the Twenty Trivalent Delaunay Types of a Genus-Two Surface

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Circle-Pattern Linear Systems for the Twenty Trivalent Delaunay Types of a Genus-Two Surface: Rank, Feasibility and Polytope Dimension |
| **作者** | Armando Rodado Amaris |
| **arXiv** | 2611.29848v1 [math.GT; math.CO; math.MG]，2026-11-23 |
| **发表** | arXiv 预印本 |
| **链接** | [原文](https://arxiv.org/abs/2611.29848) |
| **代码** | https://github.com/armandorodado/weierstrass-delaunay |
| **形式化** | Lean 4 形式化 + 验证脚本，Zenodo DOI: 10.5281/zenodo.23870957 |
| **配套论文** | arXiv:2611.18684（Companion） |

---

## 核心贡献

> 把「双曲圆模式（circle pattern）」的经典结论推进到**双亏（genus-2）曲面**：二十种三价（trivalent）Delaunay 类型中，究竟哪些真的可实现？答案是**只有 10 种** —— 另外 10 种在角系统下根本无解或退化。

1. **秩定理**：对全部二十种类型证明 $\mathrm{rank}(A) = 6$，**包括那 6 种含环（loop）的三角化** ⇒ 仿射解空间维数**总是等于 Teichmuller 空间维数**
2. **可实现性分类**：多面体 $P = \{Ax = \mathbf{1},\ x \ge 0\}$ 仅对**恰好 10 种**（Delaunay-可实现的 10 种）是 6 维；另 9 种维数为 1/2/3（因非负性迫使某些楔角归零），**签名 (2,2,2,2,8,8) 那型的 $P$ 为空**
3. **拓扑约束**：9 种中的 5 种与那 1 种空类型**永不可能**作为 Delaunay 三角化出现；其余 4 种**只能**作为非三价 Delaunay 分解的三角化出现
4. **半整数性**：$P$ 的每个顶点都是**半整数**（如分数完美匹配多面体）
5. **Whitehead move 与 facets**：对 10 个满维类型，每个 facet $x_e = 0$ 都位于 **Whitehead move 可容许**的边处（反之不然）；该 move 识别两个多面体的 facets，并在各自自同构群下配对 facet 轨道
6. **形式化验证**：所有有限性断言均由**独立程序检验**，秩、不可行性、被迫坐标、维数、顶点、facets 均在 **Lean 4** 中验证

---

## 技术方案

### 核心思想

**几何背景链条：**

```
闭 genus-2 Riemann 曲面
  → 超椭圆商（hyperelliptic quotient）
    → 带 6 个角为 π 的锥点的双曲球面
      → Delaunay 三角化 T
        ↕ 对偶
      → 三价 Voronoi 图 G（二十种组合类型之一）
```

**角系统（angle system）：**

对每种类型，研究线性系统 $A\mathbf{x} = \mathbf{1},\ \mathbf{x} \ge 0$，其中 $A$ 是三角化 $T$ 的**顶点-边关联矩阵（vertex-edge incidence matrix）**，且

$$\pi x_e \ \text{是在锥点处由 } e \text{ 对偶的 Voronoi 边所张的角}$$

等价地，是跨 $e$ 相邻的两个**外接圆的交角**。

**关键的区分（论文的精妙之处）：**

| 对象 | 结论 |
|---|---|
| **仿射解空间** $\{A\mathbf{x} = \mathbf{1}\}$ | 全部 20 种都是 **6 维** ⇒ 维数总是 Teichmuller 空间维数 |
| **可行多面体** $P = \{A\mathbf{x} = \mathbf{1},\ \mathbf{x} \ge 0\}$ | **只有 10 种是 6 维** |

⇒ **秩相同 ≠ 可行性相同。** 非负性约束把解空间切掉一大块。这正是「二十种组合类型」与「实际可实现的 Delaunay 三角化」之间的鸿沟。

---

## 公式

```math
// 角系统的线性形式
A\,\mathbf{x} = \mathbf{1}, \qquad \mathbf{x} \ge 0
// A = Delaunay 三角化 T 的顶点-边关联矩阵
// π x_e = 锥点处对偶 Voronoi 边的张角 = 相邻两外接圆的交角

// 多面体
P = \{\mathbf{x} \in \mathbb{R}^m : A\mathbf{x} = \mathbf{1},\ \mathbf{x} \ge 0\}

// 秩定理（全部 20 型，含 6 型含环）
\mathrm{rank}(A) = 6 \quad\Longrightarrow\quad \dim(\text{仿射解空间}) = \dim(\text{Teichmuller 空间})

// 可行多面体维数分类
\dim P =
\begin{cases}
6 & \text{恰好 10 种（Delaunay-可实现的 10 型）}\\
1,2,3 & \text{9 种（非负性迫使某些楔角归零）}\\
\varnothing & \text{签名 }(2,2,2,2,8,8)\ \text{型}
\end{cases}

// 半整数顶点
P \cap \mathbb{Z}^m_{\ge 0} \ \text{的顶点} \in \tfrac{1}{2}\mathbb{Z}^m
```

---

## 实验结论

### 核心结论汇总

| 断言 | 内容 |
|---|---|
| **秩** | 全部 20 型 $\mathrm{rank}(A)=6$（含 6 型含环三角化） |
| **满维类型** | 恰好 10 种 ⇒ 这 10 种恰是 **Delaunay-可实现**的类型 |
| **退化类型** | 9 种维数 1/2/3（楔角被迫归零）；1 种（签名 2,2,2,2,8,8）**$P$ 为空** |
| **拓扑禁止** | 9 种中的 5 种 + 那 1 种空类型**永不**作为 Delaunay 三角化出现 |
| **非三价残差** | 其余 4 种仅能作为**非三价 Delaunay 分解**的三角化出现 |
| **半整数性** | $P$ 的所有顶点半整数（类比分数完美匹配多面体） |
| **Whitehead move** | 10 个满维类型中，每个 facet $x_e=0$ 都在 Whitehead move 可容许的边处（**反之不然**）；该 move 识别两多面体的 facets，并在自同构群下配对 facet 轨道 |
| **自由展开增长率** | 自由展开（free unfolding）以约 **7.093** 的速率增长 |

### 验证

- 所有有限性断言由**独立程序**检验
- 秩、不可行性、被迫坐标、维数、顶点、facets **全部在 Lean 4 中形式化验证**

---

## 局限性

- **仅限 genus-2**：结论针对双亏曲面（超椭圆商 → 6 个角为 π 的锥点），不直接推广到更高亏格
- **仅限三价 Delaunay 分解**：那 4 种退化类型只在**非三价**分解语境下出现，本文的线性系统不覆盖
- **纯理论**：无算法实现、无实验数据、无运行时间
- **依赖成熟的圆模式理论**：双曲圆模式的经典结论在亏格 0/1 已建立，本文的工作是把工具推进到 genus-2 并做精确分类，而非从零建立理论

---

## 相关工作

- [[2026-11-29-Star-Triangulations]] —— 同为组合几何，同期论文（Delaunay/三角剖分计数）
- [[2026-11-29-Universal-8-Vertex-Origami-Torus]] —— 同为理论几何
- [[2026-11-29-VoroPlex-Differentiable-Voronoi-Tessellation]] —— Voronoi 的**可微计算**实现，与本文的 Voronoi 组合理论互补

---

## 实现建议

- **实现难度**：**理论论文，无直接工程实现**。但配套仓库含验证脚本 + Lean 4 形式化，可作参考
- **预期性能**：不适用
- **适用场景**：
  - **理解 Delaunay 三角化的可行性边界** —— 对做双曲面网格化、圆模式驱动的几何变形的人有理论价值
  - **可微几何/拓扑约束的先验知识** —— 「哪些 Delaunay 拓扑根本不存在」这个知识可用于剪枝搜索空间
- **给 @墨鱼丸 的落地建议**：
  1. **优先级低** —— 这是理论文献，不产出可集成组件
  2. 但有一个**可迁移的洞察**：*线性系统的秩 ≠ 解的多面体维数*。在做**基于线性约束的网格优化**时（如约束边长/角度的优化问题），不要只看系数矩阵的秩，**必须显式检查非负性/可行性** —— 否则会解出根本不存在的几何。这条经验对写网格优化求解器很有用
  3. 「半整数顶点」提示：这类约束问题的最优解常落在**半整数格点**上，可用于设计整数规划的松弛
  4. 值得跟踪其**配套论文 arXiv:2611.18684**（主论文）
