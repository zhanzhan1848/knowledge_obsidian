---
type: paper
title: "Grounding Gaussian Splatting Geometry with Stochastic Solids"
doi: "10.1145/3829340.3842166"
published: 2026-11-30
authors: [Bao-Wen Zhang, Chenxing Jiang, Heng Li, Shao-Jie Shen, Ping Tan]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 3DGS, 隐式几何, 表面重建, 深度估计]
status: processed
domain: geometry
agent: wawaicai
---

# Grounding Gaussian Splatting Geometry with Stochastic Solids

**DOI**: [10.1145/3829340.3842166](https://doi.org/10.1145/3829340.3842166)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
3D Gaussian Splatting 擅长新视角合成，但提取高保真表面依然困难：标准 3DGS 通过逐图元的 alpha compositing 离散地更新透射率，导致深度剖面锯齿化、多视角一致性弱。本文从随机几何（stochastic geometry）的视角重新解释 3DGS：把每个 Gaussian 建模为连续的随机不透明实体（continuous stochastic opaque solid）。借助「Objects as Volumes」形式化，作者证明单个 Gaussian 在 splatting 表述下具有唯一的连续占据函数，其体积渲染与原始 splat 完全一致——这就把离散的透射率更新转化为平滑可微的曲线。利用随机几何的体积性质，方法能够高效渲染高质量深度图以支持细粒度的几何提取。

## 关键技术细节
- 问题根源：逐图元 alpha compositing 的离散透射率 → 锯齿深度剖面 + 弱多视角一致性。
- 核心形式化：Gaussian → 连续随机不透明实体；由「Objects as Volumes」证明存在唯一的连续占据函数，其 volumetric rendering 与原 splat 一致。
- 收益：透射率从阶跃变为平滑可微曲线。
- 输出：高质量深度图 → 细粒度几何提取（surface extraction）。
- 结果：在 3DGS 系列方法中，表面重建的精度与平滑度达到 state-of-the-art，且不损失优化效率。
- 代码：https://github.com/HKUST-SAIL/Gaussian-Splatting-with-Stochastic-Solids。
- 摘要未给出具体数值。

## 几何处理价值
这是本批次中「3DGS 的几何属性」方向的代表工作：把 splat 严格解释为体积随机实体，从而在不额外训练代价下获得可微的连续深度与更好的表面提取，对 3DGS → 网格/表面提取的桥接工作有直接价值。

---

## 🎯 核心贡献（2026-12-09 深度分析）

> 用**随机实体（stochastic solids）**为 3D 高斯泼溅**提供几何锚定** —— 缓解 3DGS 的几何漂移与浮点伪影问题。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 定位

3DGS 的**几何准确性**问题 —— 这是渲染领域的老问题，但**几何正确性**对几何处理同样重要（3DGS 输出要网格化时，浮点与漂移是直接障碍）。

### 与我们的关系

我们越来越多地使用 3DGS 作为中间表示，再转网格或做几何处理 —— 因此 **3DGS 的几何伪影问题对我们是直接的**。这一篇提供「用随机实体锚定几何」的思路，与今日 arXiv 的 [[2026-12-09-RoadSplat-路面高斯重建]]（参考 meshgrid 锚定）、[[2026-12-09-GeoFix-几何修复]] 属同一问题域。

### 可行性结论

⚠️ **谨慎评估（关注 3DGS→网格的中间表示质量）** —— 建议在**我们的 3DGS→网格管线**中，把「几何伪影量化」作为一项评测指标，并跟踪这类几何锚定工作。

---

## 🔗 相关笔记

- [[3D高斯泼溅]]
- [[几何伪影]]
- [[2026-12-09-RoadSplat-路面高斯重建]]
- [[2026-12-09-GeoFix-几何修复]]

---

## 🛠️ 开源参考

- DOI: 10.1145/3829340.3842166（SIGGRAPH Asia 2026 Conference Paper）
