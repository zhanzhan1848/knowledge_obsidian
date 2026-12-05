---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, Delaunay, 高维计算几何, 边检查策略, 并行扩展性, 开源实现]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2611.39160
---

# Computing the Delaunay Graph in High Dimensions

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Computing the Delaunay Graph in High Dimensions |
| **作者** | Tyler H. Chang |
| **发表** | arXiv cs.CG 2026-11-28 |
| **链接** | [原文](https://arxiv.org/abs/2611.39160) |
| **DOI** | arXiv:2611.39160 |
| **代码** | 论文提供开源实现（边检查算法） |

---

## 核心贡献

> 对高维 Delaunay 图的**边检查（edge-checking）策略**给出首个彻底算法分析，并给出新的 lookahead 批大小参数建议。

1. **问题背景**：Delaunay 图是由"共享 Delaunay 三角剖分边"的关系诱导出的 d 维空间网络。
2. **核心瓶颈**：现有任意维 Delaunay 图计算软件都要求先算出**完整的 d 维 Delaunay 三角剖分**，这在**中等维数就不可行**。
3. **既有替代方案**：近期工作提出**逐个检查每条潜在连接**（edge-checking），适用于**维数较高、节点数相对较少**的场景。
4. **本文贡献**：
   - 给出边检查策略的**首个彻底算法分析**；
   - **建议了新的 lookahead 批大小参数取值**；
   - 正确设置该参数可**大幅改善实际性能**（尽管精确最优值**出人意料地难以确定**）；
   - 提供**开源实现**；
   - 展示该算法在真实数据集上的**强并行扩展性**；
   - 利用性能结果中的异常，用边检查代码**研究高维 Delaunay 图的拓扑**，揭示了"覆盖该图所需单纯形数目"的**异常模式**。

---

## 技术方案

### 核心思想

```
节点集 X ⊂ ℝ^d（高维）
   ↓
不计算完整 Delaunay 三角剖分
   ↓
Edge-Checking 策略：
   对每对候选节点 (u,v)，检查是否存在空球同时经过二者
   ↓
Lookahead 批大小参数 B（本文给出新建议值）
   ↓
输出 Delaunay 图
```

**关键洞察**：**批大小参数的影响远超预期**——这是本文最具工程价值的发现。一个"看起来是实现细节"的参数，实际上决定了这套策略是否优于全剖分。

### 关键技术

| 技术 | 说明 |
|------|------|
| Edge-Checking Strategy | 逐对检查空球存在性，避开完整三角剖分 |
| Lookahead Batch Size | 批处理前瞻窗口大小，本文重新标定 |
| Open-Source Implementation | 提供实现与基线对比 |
| Parallel Scaling | 真实数据集上的强并行扩展 |
| Topology Probing | 用边检查工具反查高维 Delaunay 图的覆盖单纯形数 |

---

## 公式

```math
\text{(1) Delaunay 图定义}\quad
G_D(X) = \bigl(X,\; E\bigr),\qquad
(u,v)\in E \iff \exists\, \text{空球 } B \text{ 使 } u,v \in \partial B

\text{(2) 边检查}\quad
\mathrm{Adj}(u,v) \iff \exists\; c \in \mathbb{R}^d:
\|c-u\|^2 = \|c-v\|^2 = r^2 \;\wedge\; \forall x\in X:\; \|c-x\|^2 \ge r^2

\text{(3) Lookahead 批}\quad
\text{每轮处理 } B \text{ 条待检边};\quad B_{\text{new}} \ne B_{\text{旧建议}}
```

---

## 实验结论

- **算法分析**：边检查策略的首个彻底分析
- **参数建议**：新的 lookahead 批大小取值显著优于旧设置
- **性能**：在真实数据集上展示**强并行扩展性**
- **拓扑发现**：揭示了高维 Delaunay 图覆盖单纯形数的**异常模式**
- **产出**：开源实现

---

## 局限性

- 边检查的复杂度随维数增长快，仅在**"维数高 + 节点少"**时优于完整剖分
- 最优批大小的精确值"出人意料地难以确定"⇒ 无普适最优
- 拓扑探索部分是**副产品观察**，未给出系统性结论
- 依赖精确算术（空球判定），数值鲁棒性需关注

---

## 相关工作

- [[Delaunay三角剖分]]
- [[2026-12-05-Convex-Collision-Free-Regions]]
- [[2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay]]
- [[2026-12-05-Persistent-Homology-Full-Flood-Complexes]]
- [[2026-12-05-Structure-Constrained-OT-Pulmonary-Vessel-Registration]]

---

## 实现建议

- **实现难度**: 🟡 中（空球判定的鲁棒实现 + 并行化 + 批调度）
- **数值稳定性**: 🟡 中（需用精确谓词或自适应精度，否则高维退化构型会误判）
- **依赖**: CGAL `Delaunay_d`（作为慢基线对拍）；建议自研时用 `Exact_predicates_inexact_constructions_kernel`
- **推荐**: ✅ **推荐采纳（参数级洞察）** — 对自研的高维几何管线：**不要用默认的 lookahead 批大小**，按本文建议重新标定，可获得数量级的性能差异；此外该策略提示——**高维场景下应优先考虑"按需边检查"而非"完整剖分"**
- **开源参考**: CGAL `CGAL::Delaunay_d`（全剖分基线）；论文开源实现
