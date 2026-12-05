---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, Pareto和, Minkowski和, 输出敏感算法, 路径规划, 多准则优化]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.04317
---

# Output-sensitive Algorithms for Pareto sum

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Output-sensitive Algorithms for Pareto sum |
| **作者** | Geri Gokaj, Luzie Marianczuk, Carina Truschel |
| **发表** | arXiv cs.CG 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.04317) |
| **DOI** | arXiv:2612.04317 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 填补 **d ≥ 3 维 Pareto 和**的空白：此前**没有任何算法**能同时避免计算与存储整个 Minkowski 和 $A+B$。

1. **问题**：两个集合 $A,B\subseteq\mathbb{R}^d$ 的 **Pareto 和**是它们 Minkowski 和 $A+B$ 的 **Pareto 前沿**。
2. **应用背景**：Pareto 和在**多准则优化算法**组合部分解时**频繁出现**，且是**路径规划（route planning）的主要瓶颈**。
3. **既有空白**：二维情形已获彻底理解；**三维及以上**，许多算法与工程方案仍未探索——特别地，**在三维就还没有已知算法能同时避免计算与存储全部 $A+B$**。
4. **三个新算法**（任意固定维 $d\ge 3$）：
   - **Sort & Skip** —— 极简，已达**输出敏感的空间**复杂度；
   - **Spatial Subdivision** —— 时间与空间**双输出敏感**；
   - **Pareto Sum via Maximal Empty Orthants** —— 时间与空间**双输出敏感**。
5. **工程验证**：在真实数据上与**多达 6 个**竞争实现做大规模对比，**输出敏感性在实践中确实重要**。

---

## 技术方案

### 核心思想

```
输入 A, B ⊂ ℝ^d
   ↓
传统做法：显式计算完整 Minkowski 和 A+B  →  O(|A|·|B|) 存储与时间（爆炸）
   ↓
目标：只计算 Pareto 前沿（输出）
   ↓
Sort & Skip（排序+跳过）        → 输出敏感空间
Spatial Subdivision（空间细分）  → 输出敏感时间+空间
Maximal Empty Orthants（极大空正交体）→ 输出敏感时间+空间
```

**关键洞察**：**输出的规模通常远小于 $A+B$ 的规模**——只要算法能"跳过"注定不在前沿上的点，就能获得巨大的复杂度优势。这是典型的**输出敏感算法**设计。

### 关键技术

| 技术 | 说明 |
|------|------|
| Pareto Front of Minkowski Sum | 计算 $A+B$ 的帕累托前沿 |
| Output-Sensitive Complexity | 复杂度依赖**输出大小**而非输入乘积 |
| Sort & Skip | 极简算法，已达输出敏感空间 |
| Spatial Subdivision | 空间细分驱动的时间+空间输出敏感 |
| Maximal Empty Orthants | 基于极大空正交体的实现 |

---

## 公式

```math
\text{(1) Pareto 和}\quad
\operatorname{PS}(A,B) = \operatorname{ParetoFront}(A+B),
\qquad A+B=\{a+b : a\in A,\, b\in B\}

\text{(2) 输出敏感}\quad
T(n, m, k) = O\bigl(f(n,m) + k\bigr),\qquad
S(n, m, k) = O\bigl(g(n,m) + k\bigr)
\quad (k = |\operatorname{PS}(A,B)|)

\text{(3) 对比}\quad
\text{朴素}: T = O(nm),\ S = O(nm)
\quad\text{vs}\quad
\text{输出敏感}: T,S \approx O(n + k)\ \text{（理想情形）}
```

---

## 实验结论

- **三个新算法**均支持任意固定维 $d\ge 3$
- **Sort & Skip 持续超越 SOTA**（合成数据与真实数据），同时**保证输出敏感的空间**
- **另两个算法**在**输出较小时**把输出敏感的时间复杂度转化为**数量级的加速**
- **工程意义**：输出敏感性在实践中**确实重要**（不是纯理论）
- **对比**：与最多 **6 个**竞争实现做大规模实验

---

## 局限性

- 复杂度仍依赖输入的排序/预处理成本 $f(n,m)$
- 未处理连续域（假设离散有限点集）
- 极大空正交体方法的维数依赖性在 $d$ 较大时可能爆炸
- 工程对比的基线选择依赖具体问题域

---

## 相关工作

- [[多准则优化]]
- [[Minkowski和]]
- [[路径规划]]
- [[2026-12-05-Guillotine-Cuts-Rectangle-Packings-Independent-Sets]]
- [[2026-12-04-MI-SOCP-2D-Tiling-Optimization]]

---

## 实现建议

- **实现难度**: 🟢 中（三个算法均为经典计算几何技巧，实现不复杂）
- **数值稳定性**: 🟢 良好（几何谓词需精确处理退化并集，可用 robust 判据）
- **依赖**: CGAL（convex hull / orthant 查询）；自研建议自写排序与空间结构
- **推荐**: ✅ **推荐采纳（工程价值明确）** — 若自研管线有**多准则优化 / 路径规划 / 机器人运动规划**模块，其中"组合两个解集得到候选集再取 Pareto 前沿"是标准范式；当前实现几乎肯定在**显式物化整个 Minkowski 和**（爆炸），换用输出敏感算法可获得**数量级**的内存与时间节省。Sort & Skip 实现最简，建议先上它
- **开源参考**: CGAL `CGAL::convex_hull_3`（凸包/正交体查询基础）
