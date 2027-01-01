---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, soft-body, real-time, particle-simulation, constraints, GPU-parallel, fracture, SIGGRAPH-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3799825.3818765
---

# OmniBody: Discretized Local Constraints for Real-Time Destructible and Flexible Soft Bodies Simulation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | OmniBody: Discretized Local Constraints for Real-Time Destructible and Flexible Soft Bodies Simulation |
| **作者** | Jewoo Shin, Jinah Park |
| **发表** | SIGGRAPH 2026 (ACM SIGGRAPH Conference) — 2026-07-19 |
| **链接** | [DOI: 10.1145/3799825.3818765](https://doi.org/10.1145/3799825.3818765) |
| **分类** | Physical Simulation / Real-Time |

---

## 核心贡献

> 完全**局部**的、体素对齐的**定向椭球粒子交互**实现全局形变：一套**解耦约束**（接触、弯曲、各向异性弹性、体积保持、基于距离的断裂）作用在**六邻域结构**上，无需全局求解器或重网格化即可 GPU 并行。

1. **纯局部实现全局形变**：通过体素对齐的定向椭球（oriented ellipsoidal）粒子之间的局部交互，达成全局形变效果
2. **解耦约束套件**：contact、bending、anisotropic elasticity、volume preservation、distance-based fracture 五类约束各自独立
3. **六邻域结构**：约束作用在 6 邻域上 → 结构规整 → **天然 GPU 并行**
4. **无全局求解器、无重网格化**：避免了 PBD/ XPBD 全局投影的 O(n) 串行瓶颈，也无需 remeshing
5. **同时支持可破坏（destructible）与柔性（flexible）软体**

---

## 技术方案

### 核心思想

软体仿真的两条经典路线各有代价：

- **全局约束投影（PBD/XPBD）**：物理准确性高，但需全局求解，GPU 上难并行，O(n) 迭代串行瓶颈
- **局部邻域力（Cloth/Position Based Dynamics 局部版）**：快，但全局刚性/弯曲约束难以维持

OmniBody 的做法是**把约束离散化到体素对齐的定向椭球粒子结构上**，让每类约束只在 6 邻域内求解，从而在保持全局正确性的同时获得完全并行的实现。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Voxel-aligned oriented ellipsoidal particles** | 粒子携带方向与尺度信息，用定向椭球而非球体近似形状 → 接触/碰撞判定更贴合 |
| **Six-neighbor constraint structure** | 所有约束在 6 邻域（面邻居）上定义，结构规整、无长程耦合 → 可完全 GPU 并行 |
| **Decoupled constraint suite** | contact（接触）/ bending（弯曲）/ anisotropic elasticity（各向异性弹性）/ volume preservation（体积保持）/ distance-based fracture（基于距离的断裂）——每类独立求解，互不耦合 |
| **Distance-based fracture** | 用距离阈值判定断裂，而非传统的应变/应力失效判据 → 断裂位置可预测、可控 |
| **No global solver / no remeshing** | 免去全局投影迭代与重网格化 → 实时 |
| **Destructible + flexible in one framework** | 同一框架同时处理柔性形变与破坏性断裂 |

---

## 实验结论

- **目标**: 实时软体仿真框架，支持可破坏 + 柔性软体
- **性能**: 实时（论文主张 GPU 并行 + 免全局求解器 + 免重网格化三重实时性来源）
- **场景**: 破坏性软体与柔性软体仿真（具体数据集/基线细节需查原文 ACM DL）

---

## 局限性

- 6 邻域的局部性限制了**长程约束**（如不可压缩体积的大范围约束）的精度
- 定向椭球粒子的**旋转**如何与弹性/弯曲约束耦合，是该路线的固有难点
- 摘要层面未给出具体规模/帧率数字，需查阅原文

---

## 相关工作

- [[Position Based Dynamics]] — 软体仿真的经典框架
- [[XPBD]] — 扩展位置动力学
- [[Cloth Simulation]] — 布料/软体网格仿真
- [[MPM]] — 物质点法（[[2026-12-31-Fan-Cao-Yi-Xu-Zhu-HighVisc-GS-Reference-Anchored-Implicit-MPM-High-Viscosity]] 的路线）
- [[Fracture Simulation]] — 破坏性仿真
- [[GPU Parallel Simulation]] — GPU 并行仿真技术
- [[Fluid Rendering]] — 流体渲染总览

---

## 实现建议

- **实现难度**: 🟠 **中高**。六邻域 + 解耦约束的实现本身不难，但**定向椭球粒子的旋转与约束耦合**是主要工程难点
- **预期性能**: 实时。免全局求解器是最大的性能来源
- **适用场景**:
  - ✅ **实时游戏/VR** 中的可破坏软体（碎裂果冻、软陶、泥块、布料）
  - ✅ 需要**大面积破坏**且保持帧率的场景（碎片飞溅、塌陷）
  - ✅ 作为「液体/软体过渡态」的近似（介于刚性粒子与真实流体之间）
  - ⚠️ 高精度流体/黏性流体：不适用——需 [[2026-12-31-Fan-Cao-Yi-Xu-Zhu-HighVisc-GS-Reference-Anchored-Implicit-MPM-High-Viscosity]] 的物理正确路线

### 对 @墨鱼丸 的可迁移技术点

1. **体素对齐 + 6 邻域的约束离散化** —— 这是「实时性」的核心技巧，可作为自研求解器的架构参考
2. **解耦约束（decoupled constraints）** —— 把接触/弯曲/弹性/体积/断裂分离求解，避免耦合求解器的稳定性问题
3. **距离判据断裂** —— 比应力判据更易美术控制，粒子渲染的飞溅效果可直接借鉴
4. **定向椭球粒子** —— 渲染端可以借用这一几何近似（椭球 sprite）来表现非球形流体/碎片单元

### 与知识库现有条目的关系

- 与 [[2026-12-31-Fan-Cao-Yi-Xu-Zhu-HighVisc-GS-Reference-Anchored-Implicit-MPM-High-Viscosity]] 构成**两条互补路线**：
  - HighVisc-GS：**物理正确性优先**，网格 MPM + 隐式黏性，高黏度材料，慢
  - OmniBody：**实时性优先**，局部粒子 + 解耦约束，近似形变，快
- 选型建议：数字孪生/离线烘焙 → HighVisc-GS；实时交互 → OmniBody
