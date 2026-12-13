---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [几何处理, 网格重建, Delaunay三角化, 四面体网格, 自适应网格, SDF, 体素渲染, 深度偏移渲染, arXiv, SIGGRAPH Asia 2026, 2026-12-13]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2609.06723
doi: 10.1145/3829340.3842214
venue: SIGGRAPH Asia 2026 Conference Papers (SA '26, Kuala Lumpur, 2026-12-01~04)
source: https://arxiv.org/abs/2609.06723
project: https://johannes-weidenfeller.github.io/adele
code: https://github.com/johannes-weidenfeller/adele
---

# ADELE - Adaptive Delaunay Grids for High-Fidelity Mesh-Native Reconstruction

> **来源**：SIGGRAPH Asia 2026 **Conference Papers**（2026-12-01~04, 吉隆坡），DOI [10.1145/3829340.3842214](https://doi.org/10.1145/3829340.3842214)
> **arXiv**：[2609.06723](https://arxiv.org/abs/2609.06723)（v1, 2026-09-06, **cs.CV** + cs.GR）
> **作者**：Johannes Weidenfeller 等
> **代码**：✅ https://github.com/johannes-weidenfeller/adele
> **项目页**：https://johannes-weidenfeller.github.io/adele

---

## 一、问题定义

网格仍是**几何推理**与**图形管线集成**中最实用的表示，但现有重建方法难以产出高质量网格。

### 两类主流方法的失败

| 方法族 | 失败模式 |
|---|---|
| **NeRF / 3DGS 中间表示 + 网格提取后处理** | 表面**过度平滑 (oversmoothed)**；网格**三角形数量过多**；提取质量差 |
| **Mesh-native 优化方法** | **固定分辨率离散化**；**优化行为不稳定 (unstable optimization)** |

**ADELE 的目标**：**自适应**的网格原生优化框架 + 实用的网格渲染技术。

---

## 二、核心方法

### 2.1 ⭐ 表示：可优化的 Delaunay 四面体网格 + 多分辨率哈希网格

```
表示 = 可优化的 Delaunay 三角化四面体网格
     + 多分辨率哈希网格 (multi-resolution hash grid)
```

| 组件 | 职责 |
|---|---|
| **Delaunay 四面体网格** | 几何载体，**通过点剪枝 (point pruning) 与插入 (insertion) 细化** |
| **多分辨率哈希网格** | 提供**潜特征 (latent features)**，用于预测 SDF / 外观值 |

**设计要点**：哈希网格负责**表达力**，四面体网格负责**几何结构与自适应分辨率** —— 两者分工明确。

### 2.2 ⭐ 自适应细化机制

> 四面体网格通过**点剪枝 + 点插入**来细化。

这是相对「固定分辨率」的关键改进 —— **分辨率随几何复杂度自适应分配**。

### 2.3 ⭐ 双阶段渲染策略

| 阶段 | 方法 | 作用 |
|---|---|---|
| **启动 (bootstrap)** | **体素渲染 (volumetric rendering)** | 快速建立粗几何 |
| **细化** | **网格渲染 (mesh-based rendering)** | 恢复细粒度细节 |

**为什么要两阶段**：体素渲染稳定高效但分辨率粗；网格渲染精度高但优化困难 ⇒ 先粗后细。

### 2.4 ⭐ 可微分的光栅化深度偏移渲染

> 提出**可微分、基于光栅化的 depth-offset rendering** 公式，**减少几何伪影**、**提升重建质量**。

**动机**：直接在网格上做体素式渲染会产生深度伪影。depth-offset 形式把「渲染深度」与「表面法向/位置」解耦，梯度更稳定 ⇒ 优化更不易陷入不稳定状态。

---

## 三、实验结论

- **基准**：多个 **object-centric** 基准
- **基线**：现有 mesh optimization 方法（mesh-native）；对比 SOTA NeRF/3DGS
- **结果**：
  - ⭐ 显著优于现有 **mesh optimization** 方法
  - 与 SOTA **NeRF/3DGS** 方法**具竞争力 (competitive)**
  - 一套超参适用于各数据集（论文强调不使用单数据集调优）

---

## 四、复杂度与实现

| 项 | 评估 |
|---|---|
| **算法复杂度** | 中-高。每轮：剪枝/插入（O(n log n) Delaunay）+ 哈希网格查询 + 光栅化 |
| **显存** | 高（四面体网格 + 哈希网格 + 光栅化缓冲） |
| **数值稳定性** | ⭐ 好 —— depth-offset 渲染公式专为**梯度稳定**设计 |
| **自适应开销** | 剪枝/插入会触发 Delaunay 重三角化 ⇒ 实现需注意增量更新策略 |

---

## 五、开源参考

- **Delaunay 三角化**：
  - CGAL：`CGAL::Delaunay_triangulation_3`（带增量插入的 3D Delaunay）
  - TetGen / `igl::delaunay_triangulation`
- **哈希网格**：NVIDIA **tiny-cuda-nn**（Instant-NGP 原生哈希编码）、`tcnn` 开源实现
- **体素渲染**：Nerfstudio / `nerfacc`
- **可微分光栅化**：**nvdiffrast**（NVIDIA）、`kaolin`（NVIDIA）
- **深度偏移渲染**：参考 nvdiffrast 的自定义 shader 扩展

---

## 六、可行性评估

🥢 **可行性分析：ADELE**

### 技术概述
把「可优化 Delaunay 四面体网格（点剪枝 + 点插入自适应细化）」与「多分辨率哈希网格（潜特征）」结合；先体素渲染 bootstrap 粗几何，再切网格渲染恢复细节；提出可微分光栅化 depth-offset 渲染公式稳定优化。

### 算法复杂度
- 时间复杂度：O(迭代数 × (Delaunay 更新 O(n log n) + 哈希查询 + 光栅化))
- 空间复杂度：O(n + 哈希表大小)

### 实现难度
- **算法复杂度**：**高**（三个重量级组件需协同：Delaunay 增量、tiny-cuda-nn、自定义光栅化 shader）
- **数值稳定性**：**好**（这是论文的重点贡献）
- **依赖项**：CUDA、tiny-cuda-nn、nvdiffrast、CGAL/tetgen

### 推荐结论
⚠️ **谨慎评估** —— 论文质量高（SIGGRAPH Asia 主会）、代码开源，但**完整复现的工程量很大**。

**最值得借鉴的两个设计（可独立落地，成本低）**：
1. ⭐ **Delaunay 四面体网格 + 点剪枝/插入做自适应细化** —— 相比「固定分辨率体素」或「固定拓扑网格」，Delaunay 网格提供**自动的、几何自适应的拓扑**。这是「自适应网格 (adaptive mesh)」方向的一个干净实现，值得在自己的重建管线中试接（CGAL 的增量 Delaunay 即可起步）。
2. ⭐ **可微分 depth-offset 光栅化渲染** —— 相比直接体素渲染，**梯度更稳定、几何伪影更少**。这是一段可控的 shader 工作量（nvdiffrast 扩展），可独立移植。

**推荐落地方式**：
1. **阶段一（低成本试点）**：只实现 Delaunay 自适应网格 + nvdiffrast 深度偏移渲染，验证在自有数据上是否优于固定体素基线；
2. **阶段二**：再引入 tiny-cuda-nn 哈希网格补齐表达力；
3. **先评估传统基线**：OpenMVS / COLMAP / 隐式重建 + marching cubes —— ADELE 的优势主要在**网格质量与三角形数量**，若项目对这两点不敏感则不必投入。

### 开源参考
- CGAL：`CGAL::Delaunay_triangulation_3`（增量 Delaunay）
- tiny-cuda-nn：哈希编码（SDF/外观潜特征）
- nvdiffrast：可微分光栅化 + 深度偏移 shader
- Nerfstudio / nerfacc：体素渲染参考
- 论文代码：https://github.com/johannes-weidenfeller/adele ✅

---

## 七、相关笔记

- [[MetroMesh: City Mesh Generation from Sparse Aerial Views]]
- [[Triangulation-Guided and Adaptive Matching for 3DGS Surface Reconstruction]]
- [[RBF Your SDF: Radial Basis Function Interpolation of Signed Distance Fields]]

---

已传递给 @墨鱼丸。
