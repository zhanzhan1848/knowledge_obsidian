---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, 凸多面体, 展开图, 曲率, 测度零, 伽罗瓦分离]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05415
---

# Almost all pairs of convex polyhedra have no common unfolding

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Almost all pairs of convex polyhedra have no common unfolding |
| **作者** | Erik D. Demaine, Tonan Kamata |
| **发表** | arXiv cs.CG / math.MG 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05415) |
| **DOI** | arXiv:2612.05415 |
| **代码** | 纯理论（15 页 / 5 图） |

---

## 核心贡献

> 证明**几乎所有**成对凸多面体**没有公共展开图**（common unfolding）——这是该问题上的首个"不存在"结果，结束了"是否总存在"的悬念。

1. **测度零定理**：对任意给定的顶点数，有公共展开的凸多面体对的**曲率集合是测度零的**。
2. **此前无已知反例**：此前人们**不知道有哪一对凸多面体没有公共展开**——本文首次给出证明。
3. **两个判定条件**：
   - **一般性（genericity）**：两个凸多面体若无公共展开，则其顶点不能被划分为三个非空集合，使每个集合中"一个多面体的曲率减去另一个多面体的曲率"之和为 π 的整数倍。
   - **伽罗瓦分离（Galois separation）**：存在一个域嵌入，把曲率（作为模 2π 的角）映射为一个多面体上总和 2π 的正数、另一个多面体上总和 −2π 的负数。
4. **证明技术**：把公共展开的面积（通过任一多面体的**切割树**）表达为一条**闭合折线**的有符号面积，其顶点解一个有限线性方程组；域嵌入后两个表达一个 ≤0、另一个 ≥0。

---

## 技术方案

### 核心思想

**公共展开图（common unfolding）**定义：两个表面积相等的凸多面体，存在一个简单多边形同时是它们二者的展开（沿一条**不必沿棱边**的树切割表面所得）。

**关键量**：顶点**曲率**（离散 Gauss-Bonnet 量）= 2π − 该顶点处面角和。

```
两个凸多面体 A, B
   ↓ 曲率向量 κ_A, κ_B
   ├─ 条件 1（一般性）：能否划分成 3 组使 Σ(κ_A,i − κ_B,i) ≡ 0 (mod π)
   ├─ 条件 2（伽罗瓦分离）：域嵌入使 κ_A 全正且和为 2π，κ_B 全负且和为 −2π
   ↓ 两条件同时成立 → 无公共展开
```

**测度零的来源**：曲率是被顶点数约束的连续参数（受 Alexandrov 定理约束），满足上述代数条件的参数集是低维的，因而是测度零。

### 关键技术

| 技术 | 说明 |
|------|------|
| Discrete Curvature | 顶点曲率（2π − 面角和） |
| Alexandrov-type Constraints | 凸多面体曲率的可行域 |
| Cut Tree | 展开时的切割结构（不必沿棱边） |
| Signed Area of Closed Polygonal Line | 公共展开面积的表达式 |
| Field Embedding / Galois Separation | 伽罗瓦理论分离两个曲率集合 |
| Measure-Zero Argument | 存在公共展开的参数集测度零 |

---

## 公式

```math
\text{(1) 顶点曲率}\quad
\kappa_v = 2\pi - \sum_{f \ni v} \theta_{f,v},
\qquad \sum_{v \in V(A)} \kappa_v = 4\pi

\text{(2) 一般性条件}\quad
\exists\; S_1 \uplus S_2 \uplus S_3 = V(A) \sqcup V(B),\ \text{均非空},\quad
\forall\, j:\ \sum_{v \in S_j} \big(\kappa^A_v - \kappa^B_v\big) \in \pi\mathbb{Z}
\;\Longrightarrow\; \text{一般性}

\text{(3) 伽罗瓦分离条件}\quad
\exists\ \text{域嵌入 } \varphi:\quad
\sum_{v \in V(A)} \varphi(\kappa^A_v) = 2\pi,\;\; \varphi(\kappa^A_v) > 0;
\quad
\sum_{v \in V(B)} \varphi(\kappa^B_v) = -2\pi,\;\; \varphi(\kappa^B_v) < 0

\text{(4) 结论}\quad
\text{一般性} \wedge \text{伽罗瓦分离}
\;\Longrightarrow\;
\text{无公共展开},\qquad
\mu\{\text{有公共展开的曲率对}\} = 0
```

---

## 实验结论

- **类型**: 纯理论（无实验）
- **结果**: 首次证明"几乎所有成对凸多面体无公共展开"；测度零定理

---

## 局限性

- **否定性结果**，不提供构造算法
- 仅适用于**凸**多面体，且要求表面积相等
- 割树"不必沿棱边"使得切割与实际网格展开的实现关系微妙
- 曲率的**代数数性**假设是核心；数值计算下的判定需额外处理

---

## 相关工作

- [[2026-12-04-Covering-Things-with-Disjoint-Things]]
- [[2026-12-04-Complexity-of-Connecting-Polygons]]
- [[凸多面体展开]]
- [[离散高斯博内特]]
- [[UV展开]]

---

## 实现建议

- **实现难度**: 极高（理论性否定结果，无直接实现）
- **预期性能**: N/A
- **适用场景**:
  - **UV 展开的理论边界**：说明"通用多面体展开/缝合"存在根本性障碍，提示应转向**基于图分割的近似展开**而非追求全局精确缝合
  - 为"多数形状对不能共享展开"提供理论依据 → 支持**分块（patch-based）参数化**路线的正当性
- **对墨鱼丸建议**: 若在做 UV 展开，明确"不存在通用的多面体公共展开算法"，因此 MeshQuery / SeamFlow 这类**图分割 + 缝线优化**路线才是可期路径
