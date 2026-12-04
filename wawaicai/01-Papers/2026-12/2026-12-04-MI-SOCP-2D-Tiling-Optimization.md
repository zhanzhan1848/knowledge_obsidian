---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, 二维镶嵌, 混合整数优化, SOCP, 组合爆炸, 几何预处理]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.06175
---

# A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems |
| **作者** | Yossi Daniel, Hillel Kugler |
| **发表** | arXiv cs.AI / cs.CG / math.OC 2026-12-03（ODS 2026 会议论文扩展版） |
| **链接** | [原文](https://arxiv.org/abs/2612.06175) |
| **DOI** | arXiv:2612.06175 |
| **代码** | 暂未公开（21 页 / 9 图） |

---

## 核心贡献

> 提出 **MI-SOCP（混合整数二阶锥规划）** 框架求解有限二维多边形镶嵌问题：先把连续搜索空间映射到离散格点网格，再通过**精细调优阶段（FTO）**回到连续坐标。

1. **两阶段架构**：
   - **阶段一（格点离散化）**：把连续搜索空间映射到离散 lattice grid，产生格点受限平移的初始近似解。
   - **阶段二（Fine-Tuning Optimization, FTO）**：把离散平移**精调回连续坐标**。
2. **几何预处理流水线**：在优化前剪除**对称的与冗余的拓扑状态**，以保证大变量空间下的计算可行性。
3. **实证验证**：在**七巧板（Tangram）**基准上高效产出高质量近似解，且精调后满足严格的数值几何判据。
4. **可推广性**：方法可推广到 **3D 及其他 2D 镶嵌问题**。

---

## 技术方案

### 核心思想

**难点**：二维多边形镶嵌的合法排布数量呈**组合爆炸**，直接连续优化不可行。

```
多边形集合 + 边界
   ↓ 【几何预处理】剪除对称/冗余拓扑状态
   ↓ 减少变量空间
   ↓ 【阶段一】MI-SOCP 在离散格点上求解
   ↓ 初始近似解（格点受限平移）
   ↓ 【阶段二 FTO】连续坐标精细调优
   ↓ 满足严格数值几何判据的连续配置
```

**为什么 MI-SOCP？** 二阶锥约束天然表达**不重叠（分离）**关系：两个多边形不相交 ⟺ 存在分离方向使其投影区间不重叠 ⟺ 锥约束。而"是否重叠"是布尔决策 ⟹ 引入二元变量 ⟹ 混合整数。

### 关键技术

| 技术 | 说明 |
|------|------|
| MI-SOCP | 混合整数二阶锥规划：布尔决策 + 锥约束（分离） |
| Lattice Grid Mapping | 连续 → 离散格点，降低连续域难度 |
| Fine-Tuning Optimization (FTO) | 离散 → 连续坐标精调 |
| Geometric Preprocessing | 剪除对称/冗余拓扑状态 |
| Separability Constraint | 凸锥表达多边形分离 |
| Tangram Benchmark | 七巧板标准基准 |

---

## 公式

```math
\text{(1) MI-SOCP 主模型}\quad
\min_{x \in \mathbb{R}^n,\; z \in \{0,1\}^m}\ \sum_{i} c_i z_i
\quad \text{s.t.}\quad
A(x) \preceq_{\mathcal{C}} B(x)^T z \;\;(\text{二阶锥约束})

\text{(2) 分离约束（不重叠）}\quad
\big\| n_{ij} \big\|\, \big( \text{proj}_{n_{ij}}(P_i) - \text{proj}_{n_{ij}}(P_j) \big)
\ \ge\ h_i + h_j,
\qquad n_{ij} \text{ 为分离方向}

\text{(3) 两阶段}\quad
\text{Stage 1:}\ x^{(1)} \in \Lambda \;\;(\text{格点})
\;\longrightarrow\;
\text{Stage 2 (FTO):}\ x^{(2)} \in \mathbb{R}^n,\;\; \|x^{(2)} - x^{(1)}\|_\infty \le \epsilon

\text{(4) 几何预处理}\quad
\mathcal{S}_{\text{valid}} = \mathcal{S}/\!\sim,\qquad
\sim = \text{对称群作用（平移/旋转/翻转/重排）}
```

---

## 实验结论

- **基准**: Tangram（七巧板）谜题
- **结果**: 高质量近似解；FTO 后满足**严格数值几何判据**；相较纯连续优化显著更快（几何预处理 + 离散化大幅削减组合爆炸）
- **发表**: ODS 2026（2026-09-07~10, Galzignano Terme, Italy）扩展版

---

## 局限性

- 只在 2D（可推广但未验证 3D）；拼板件为**刚性多边形**，不支持可变形
- MI-SOCP 是 NP-hard 问题，大规模实例需依赖求解器（SCIP/CBC/Gurobi）的时间限制
- 格点离散化引入量化误差，FTO 是否能保证全局最优邻域取决于问题条件数
- 几何预处理的对称性剪枝依赖输入的重复性，通用实例收益有限

---

## 相关工作

- [[2026-12-04-Covering-Things-with-Disjoint-Things]]
- [[2026-12-04-Complexity-of-Connecting-Polygons]]
- [[2026-12-04-MI-SOCP-2D-Tiling-Optimization]]
- [[2026-04-16-STEP-Parts-CAD-BRep-Partitioning]]
- [[多边形镶嵌]]
- [[二阶锥规划]]

---

## 实现建议

- **实现难度**: 中（需要 MI-SOCP 求解器 + 几何预处理）
- **预期性能**: 中等规模（数十~数百块）分钟级
- **适用场景**:
  - **板材下料 / 包装排样优化**（2D）
  - **CAD 零件布局**、**纹理图集打包（UV atlas packing）**
  - **建筑模数布局**、DNA 自组装设计
- **开源参考**: 可用 PySCIPOpt / gurobipy / CVXPY 搭建 MI-SOCP 模型；分离约束可用对偶锥（duality cone）或 MOSEK 的 `QuadCone`
- **对墨鱼丸建议**: UV atlas packing 的核心约束就是"图元不重叠 + 边界框贴合"，可借本文的**分离锥约束 + 对称性剪枝**思路改进现有打包器
