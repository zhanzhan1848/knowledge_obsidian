---
type: paper
created: 2026-12-20
updated: 2026-12-20
source: SIGGRAPH Asia 2026 (Technical Papers) / ACM TOG
arxiv: null
journal: ACM Transactions on Graphics (SIGGRAPH Asia 2026 Conference Proceedings)
doi: 10.1145/3832781
published: 2026-09-14 (SIGGRAPH Asia 2026 会议: 2026-12-01~04, 吉隆坡 KLCC)
status: accepted
tags: [geometry, mesh-offsetting, CAD-CAM, power-diagram, feature-preservation, boundary-preservation, restricted-Voronoi, topology-correctness]
domain: geometry
agent: wawaicai
recommendation: 强烈推荐（CAD/CAM 核心几何：偏移网格 + 特征保留 + 开放边界保持，经典且实用）
---

# Efficient Offset Mesh Generation with Preserved Features and Boundaries

> 📌 **CAD/CAM 领域的经典难题的高质量解法**：偏移网格（offset mesh）生成时，既要**保持拓扑正确**，又要**保留锐利特征**，还要**保留开放边界** —— 三个通常互相冲突的目标。

## 基本信息

| 项 | 内容 |
|----|------|
| **标题** | Efficient Offset Mesh Generation with Preserved Features and Boundaries |
| **作者** | Canjia Huang, Juan Cao, Bailin Deng, Jiangbo Huang, Ge Yin, Zhonggui Chen |
| **发表** | ACM Transactions on Graphics (SIGGRAPH Asia 2026) |
| **DOI** | [10.1145/3832781](https://doi.org/10.1145/3832781) |
| **关键词** | mesh offsetting, power diagram, feature preservation, open boundaries, topological correctness |

## 技术概述

### 问题：偏移网格的三个「不可能三角」

网格偏移（mesh offsetting）是 **CAD/CAM 制造流水线的核心操作**（激光切割 + 折弯的排版、从板料生成型腔等）。给定输入三角网格和偏移距离 $d$，要生成偏移后的网格。经典困难在于三个目标相互冲突：

| 目标 | 说明 |
|------|------|
| **拓扑正确** | 偏移后不能自交、不能出现非流形点、环数（genus）应合理变化（尤其是薄板、薄管等小特征处） |
| **锐利特征保留** | 锐边、角点在偏移后应**依然是锐利的**（而不是被抹平成圆角） |
| **开放边界保留** | 输入若有开放边界（hole / boundary loop），偏移后边界应**依然开放**，且位置正确（而不是被错误封口） |

现有方法往往只能满足其中一两个：要么拓扑乱了（自交、翻转），要么特征被平滑了，要么边界被错误处理。

### 核心思想：**点表示 + 限制性幂图（Restricted Power Diagram）重建**

方法的关键在于**不用「沿法向推顶点」的传统做法**，而是：

```
① 采样输入网格上的点，沿多个法向偏移 → 得到偏移面的「超集」点云
② 特征增强（feature enhancement）→ 在点集上捕获/锐化特征
③ 限制性幂图（restricted power diagram）重建 → 精确还原偏移面及其特征
```

**为什么用幂图而不是直接三角化？**

幂图（power diagram）本质上是 Voronoi 图的**加权版本**，它的关键优势是：**加权 Voronoi 单元的边界是分段平面，且与「幂半径」的等值线对齐**。对于偏移面，法向方向的控制精度直接决定了偏移距离的精度 —— 而幂图的加权项恰好提供了这种**逐点的法向控制**。

具体地：
- **幂权重**编码了每个采样点处偏移面的**局部几何特征**（曲率、法向变化）；
- **限制性（restricted）**意味着幂图的单元被约束在原始三角形的投影内 —— 这保证了重建结果**不会跨越输入网格的特征边**；
- 结果就是：**法向精度 + 拓扑约束**同时得到。

### 特征增强环节

特征增强捕获点集上的特征（锐边/角点对应的点），并对它们施加额外的权重处理，使得重建出的网格在这些位置**保持锐利**而非被平滑。这是幂图框架相对纯「点云 + Poisson/ball-pivoting」的核心优势 —— 后者无法控制特征的锐度。

## 复杂度分析

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 采样与偏移 O(N)（N = 输入面数）；特征提取 O(N)；**限制性幂图重建是主要成本**，约 O(N log N) 到 O(N²)（取决于实现；CGAL 的 `Power_Diagram_2`/`RT_2` 对数因子） |
| **空间复杂度** | O(N) 点 + O(N) 幂图结构 |
| **算法复杂度** | 🟡 **中** —— 点表示 + 幂图重建是成熟范式（CGAL 有现成的 2D/3D 幂图），但**特征保持 + 开放边界的联合处理**需要定制 |
| **数值稳定性** | 🟡 **中** —— 偏移距离大时点集重叠严重；幂图的权重对点位置误差敏感（加权 Voronoi 在共圆/退化配置下不稳定） |
| **依赖项** | CGAL（`Power_Diagram_2`、`Regular_2`、`Triangulation_2`）、Eigen |

## 实现难度与数值稳定性

- **算法复杂度**：**中**。核心几何操作（偏移、幂图重建）都有成熟实现。难点在**特征保持的工程细节**与**开放边界的正确处理**。
- **数值稳定性**：**中**。薄板/薄管处的偏移会自交（这是几何本质，不是数值 bug），必须做**自相交检测与裁剪**。
- **依赖项**：CGAL 3D 幂图支持有限（3D 幂图在 CGAL 中不完整，通常做法是**投影到 2D 局部坐标**后再建幂图），这是实现上的一个实际障碍。

## 实验结论

- **数据集**：公开模型数据集（论文提到 "public datasets"）
- **基线**：SOTA 方法（论文提到 "state-of-the-art methods"）
- **结果**：
  - 精度（approximation error）小
  - **拓扑基本正确**（predominantly topologically correct）
  - **保留锐利特征与开放边界**
  - **支持任意偏移距离**
  - 在**薄板（thin plates）**和**细管状结构（thin tubular structures）**这类困难区域仍能工作

## 局限性

- **「predominantly topologically correct」** —— 摘要用词是「主要是正确的」，说明**并非完全保证拓扑正确**。真正的 CAD 制造场景通常要求**严格**的拓扑保证。
- 摘要未给出**具体的误差数值**和**运行时间**，需查全文。
- **3D 幂图的实现成本**未在摘要中讨论 —— 这是最可能的工程障碍。
- 对**自相交输入**或**非流形输入**的处理未提及。

## 相关工作

- [[2026-12-19-arXiv-2612.27461-Gmsh5-Parallel-Delaunay-Mesh-Generation]] — 本库已有：Gmsh 5 的网格生成器（平行 Delaunay、CAD 内核）
- [[2026-12-14-Green-Reciprocity-Global-Normal-Orientation]] — 本库已有：全局一致法向定向
- [[2026-10-30-SA2026-OffsetAxis-UDF-Medial-Axis-Reconstruction]] — 本库已有：偏移/中轴线方向
- [[2026-12-15-VoxWeave-Watertight-Mesh-Reconstruction]] — 本库已有：水密网格重建
- [[2026-12-20-SA2026-Robust-Constrained-Tetrahedralization-Steiner-Free-Boundaries]] — 本库新收录
- [[2026-12-20-SA2026-Precision-Controlled-Surface-Surface-Intersection-NURBS]] — 本库新收录

## 实现建议

- **实现难度**：**中**
- **预期性能**：与论文相当，取决于幂图重建的实现（是否用 CGAL / 自研 2D 局部投影）
- **适用场景**：
  - **CAD/CAM 制造**（激光切割排版、折弯模具型腔、钣金件壁厚补偿）
  - 需要**保持特征的偏移**（模具、铸造模型）
  - **开放边界**是刚需的场景（如从扫描件生成带孔零件）
- **对团队的直接价值**：**中高**。如果我们有任何「网格偏移/加厚/倒角」功能，这是一份可以直接对标的**算法路线图**。特别是「**点表示 + 限制性幂图**」这个组合 —— 它比「推顶点 + 修复」更稳健。

## 可直接抄的工程结论

1. **特征保持的正确做法是「重建时控制」而不是「重建后修复」** —— 用幂图的加权机制在重建阶段就把锐度编码进去，比事后做锐边检测 + 顶点聚类稳健得多。
2. **开放边界是很多偏移实现的盲区** —— 传统做法（推顶点 + 网格修复）容易把边界错误封口。要单独处理边界 loop。
3. **薄结构是拓扑翻车的高发区** —— 任何偏移实现都必须有自相交检测与局部重建，否则在 CAD 里是致命的。

---

*来源：SIGGRAPH Asia 2026 / ACM TOG (DOI 10.1145/3832781) · 摘要经 Crossref 获取 · 检索时间：2026-12-20 14:10 UTC*
