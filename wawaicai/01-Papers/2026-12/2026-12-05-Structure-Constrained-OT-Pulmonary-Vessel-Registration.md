---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 医学影像, 点云配准, 最优传输, 结构约束, 肺血管]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2611.37901
---

# Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT |
| **作者** | Chou Mo, Yunzheng Zhu, Luoting Zhuang, William Hsu |
| **发表** | arXiv cs.CV 2026-11-27（SPIE Medical Imaging 2027 **口头报告**） |
| **链接** | [原文](https://arxiv.org/abs/2611.37901) |
| **DOI** | arXiv:2611.37901 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 在最优传输配准中**按解剖结构分解对应关系**，消除跨结构的解剖学无效匹配，同时更快收敛。

1. **背景**：纵向胸部 CT 的可变形配准对追踪肺结节与评估疾病进展至关重要；**肺血管**提供稠密且**生理学有意义**的对应点集，用于恢复呼吸运动。
2. **OT 框架优势**：最优传输把可变形配准表述为**分布匹配问题**，通过传输计划在两个点集间建立对应——这是**强度方法与学习方法之外的第三条路**，无需训练。
3. **方法**：免训练的**迭代 OT** 表述，通过**平滑多项式 warp** 对齐血管中心线点云，交替进行 **OT 对应步**与 **warp 拟合步**。
4. **核心问题（本文解决）**：当**不同血管结构**（如肺动脉与肺静脉）被当作**单一合并点云**配准时，OT 计划会出现**解剖学无效的跨结构对应**，从而**劣化拟合出的形变**。
5. **解法**：**结构约束的对应** —— 每次迭代中，**在每个解剖结构内单独求解一个 OT**，同时**用一个共享的形变联合拟合所有结构**。

---

## 技术方案

### 核心思想

```
肺血管中心线点云 A（动脉）、B（静脉）×2（两时相）
   ↓ 按解剖结构分组
每组内单独求解 OT（避免跨结构错配）
   ↓
一个共享的平滑多项式 warp 联合拟合所有结构
   ↓
交替迭代
   ↓
收敛的配准结果
```

**关键洞察**：**"共享形变、分离对应"** —— 肺动脉与肺静脉在解剖上**独立运动**，但在整个肺的呼吸形变下**又共享同一个整体形变场**。这个"对应解耦、形变共享"的分解是本方法的核心。

### 关键技术

| 技术 | 说明 |
|------|------|
| Iterative OT Formulation | 交替 OT 对应步 ↔ warp 拟合步（免训练） |
| Smooth Polynomial Warp | 平滑多项式形变模型（保证平滑性） |
| Per-Structure OT | 每个解剖结构内独立求解传输计划 |
| Shared Joint Warp Fitting | 共享形变统一拟合所有结构 |
| Structure-Constrained Correspondence | 结构约束对应，消除跨结构错配 |

---

## 公式

```math
\text{(1) 迭代 OT}\quad
\Pi^{(t)} = \arg\min_{\Pi \in \Pi(A,B)} \langle \Pi, C \rangle + \varepsilon\, H(\Pi),
\qquad C_{ij} = \|w^{(t-1)}(a_i) - b_j\|^2

\text{(2) 结构分解}\quad
\Pi^{(t)} = \bigcup_{s \in \mathcal{S}} \Pi_s^{(t)},
\qquad \Pi_s^{(t)}: A_s \to B_s\ \text{（结构内独立）}

\text{(3) 共享形变拟合}\quad
w^{(t)} = \arg\min_w \sum_{s\in\mathcal{S}}\ \sum_{(i,j)\in\Pi_s^{(t)}} \bigl\| w(a_i) - b_j \bigr\|^2
\quad\text{（一个 }w\text{，所有结构）}

\text{(4) 平滑性}\quad
w \in \mathcal{P}_d \quad\text{（}d\text{ 阶多项式基）}
```

---

## 实验结论

- **数据**：**207 名 NLST（国家肺癌筛查试验）受试者**，**308 对患者内**配准
- **结果**（两个点预算下均显著，$p<0.001$）：
  - 1000 点预算：结节 TRE 从 **2.73 mm → 2.49 mm（−8.8%）**
  - 肺 Dice **0.9516 → 0.9537**
  - 血管 Dice **0.7426 → 0.7497**
  - **迭代次数 42.2 → 27.9**，拟合时间 **1.46 s → 0.93 s**
- **双重收益**：**更准确**（TRE 更低）且**更快**（收敛更快、拟合更快）
- **机制解释**：把传输限制在**解剖学有效的更小子问题**上 ⇒ 求解更容易、对应更准

---

## 局限性

- 需要**预先的血管结构分割/分类**（动脉 vs 静脉）作为输入
- 多项式 warp 的阶数限制形变的自由度
- 医学影像领域特化；"解剖结构分组"这一前提在其他领域需要重新定义
- 只评估了 308 对患者内数据，跨患者/跨中心未验证

---

## 相关工作

- [[最优传输配准]]
- [[可变形配准]]
- [[2026-12-05-PL-Dowker-Point-Cloud-Simplicial-Complex]]
- [[2026-12-05-Cone-Based-Local-Morphology-Point-Cloud]]
- [[2026-12-05-Delaunay-Graph-High-Dimensions]]

---

## 实现建议

- **实现难度**: 🟡 中（OT 求解可用 POT / geomloss；多项式 warp 拟合为线性最小二乘）
- **数值稳定性**: 🟢 良好（OT 有成熟实现；多项式拟合条件良好）
- **依赖**: POT (`ot.sinkhorn`) 或 geomloss；RANSAC/聚类做结构分组
- **推荐**: ✅ **推荐采纳（范式可迁移，通用性强）** — "**共享形变 + 分离对应**"是**通用的多结构配准范式**，可直接迁移：
  1. 自研的**多部件配准**（如"外壳 + 内件"、"主体 + 附件"）应按部件**分别求解对应**、**共享形变拟合**，可消除跨部件错配；
  2. 同时得到**更快收敛**（子问题更小）——这是"限制到更小子问题"的普遍收益
  3. 注意与 12-04 的 "严格不相交 = W[1]-hard" 呼应：**分组降维**是绕开复杂性障碍的通用手段
- **开源参考**: POT `ot.empirical` / `ot.sinkhorn`；libigl `igl::point_mesh_sq_face_dist`
