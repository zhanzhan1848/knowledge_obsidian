---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 矩形排样, 割切, UV打包, 独立集近似, 计算几何]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.06102
---

# Guillotine Cuts for Rectangle Packings and Independent Sets

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Guillotine Cuts for Rectangle Packings and Independent Sets |
| **作者** | Rishikesh Gajjala, Rajiv Raman, Saurabh Ray |
| **发表** | arXiv cs.CG / cs.DM / cs.DS / math.CO 2026-12-03（27 页 18 图） |
| **链接** | [原文](https://arxiv.org/abs/2612.06102) |
| **DOI** | arXiv:2612.06102 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 解决"轴平行矩形打包中，最多有多少个能被水平/垂直**割切（guillotine）**分开"的问题，给出**紧界**与**最优近似算法**。

1. **问题**：给定 $n$ 个轴平行矩形的打包，最多总有多少个能通过**水平与垂直的割切**被**分离**（guillotine-separable）？
2. **紧界（核心定理）**：最坏情形下，最大可割切分离子族的大小为
   $$\Theta\!\left(\frac{n}{\log^{*} n}\right)$$
   （$\log^*$ 为迭代对数，极慢增长）
3. **近似算法**：对每个固定的 $\varepsilon>0$，给出一个**简单的多项式时间 $(2+\varepsilon)$-近似**算法用于矩形的**最大独立集**问题，**达到当前最好水平**。

---

## 技术方案

### 核心思想

```
轴平行矩形打包（无重叠）
   ↓
Guillotine Cut（水平或垂直的整条直线切割）
   ↓
可分离子族：递归地可被 guillotine cuts 完全分开的矩形集合
   ↓
问题1：最坏情形下最大可分离子族大小 → Θ(n / log* n)
问题2：最大独立集 → (2+ε)-近似（多项式时间）
```

**关键洞察**：**$\Theta(n/\log^* n)$ 是一个"几乎全部但非全部"的结果**。这意味着 guillotine-separable 打包在实践中**很常见**，但在最坏情形下有不可消除的损失。对 UV 打包而言：递归 guillotine 布局能覆盖绝大部分实用情形。

### 关键技术

| 技术 | 说明 |
|------|------|
| Guillotine-Separable Subfamily | 递归 guillotine 可分的矩形子族 |
| Θ(n/log* n) Tight Bound | 最坏情形下的紧界 |
| (2+ε)-approximation | 最大独立集的简单多项式时间近似 |
| Iterated Logarithmic Bound | $\log^*$ 的极慢增长特性 ⇒ 界"接近 n" |

---

## 公式

```math
\text{(1) 可分离子族}\quad
\mathcal{S}\text{ 可分离}
\iff
\exists\, \text{guillotine cut } c \text{ s.t. }
\mathcal{S} \text{ 在 } c \text{ 两侧各自可分离}

\text{(2) 紧界}\quad
\min_{\text{packings }P}\;
\max_{\mathcal{S}\text{ separable}} |\mathcal{S}|
\;=\;
\Theta\!\left(\frac{n}{\log^{*} n}\right)

\text{(3) 独立集近似}\quad
\alpha_{\text{MIS}}(I) \;\ge\; \frac{\mathrm{OPT}(I)}{2+\varepsilon}
\quad\text{（多项式时间）}
```

---

## 实验结论

- **理论工作**（Gajjala, Raman, Ray）
- **主要结论**：最坏情形紧界 $\Theta(n/\log^* n)$；$(2+\varepsilon)$-近似达到 SOTA 水平
- **实践含义**：guillotine 可分离性在实践中几乎是**"免费"**的性质（因为 $\log^*$ 增长极慢）

---

## 局限性

- 纯理论，无实验数据
- 仅针对**轴平行矩形**（不处理旋转矩形、不处理任意多边形图元）
- $(2+\varepsilon)$ 假定固定 $\varepsilon$；不保证达到 $(2+\varepsilon)$ 需实际求解器调优
- 未讨论与实际 UV 打包（需考虑纹理图集 padding、旋转、边界扩张）的差距

---

## 相关工作

- [[2026-12-04-MI-SOCP-2D-Tiling-Optimization]]
- [[UV展开]]
- [[图元覆盖与排样]]
- [[2026-12-05-Pareto-Sum-Output-Sensitive-Algorithms]]
- [[2026-12-04-Covering-Things-with-Disjoint-Things]]

---

## 实现建议

- **实现难度**: 🔴 极高（理论工作，无直接实现路径）
- **数值稳定性**: N/A
- **推荐**: ⚠️ **理论参考（但有明确工程含义）** — 两个可直接落地的结论：
  1. **UV atlas 打包器应优先尝试"递归 guillotine 布局"**：紧界 $\Theta(n/\log^* n)$ 说明它在最坏情形也几乎无损，且 guillotine 布局**纹理裁切开销天然为零**（无碎片化）。若自研打包器当前用一般排样，引入 guillotine 模式做快速通道是低成本高收益的优化
  2. 呼应 12-04 的 "严格不相交 = W[1]-hard" 结论：**用 guillotine 层次结构替代一般不交约束**，可绕开复杂性障碍
- **开源参考**: 自研打包器可直接实现 guillotine 递归切分；CGAL 无直接对应，理论侧参考论文
