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

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-RBF-Your-SDF-RBF-Interpolation]] [[2026-12-05-CalibGS-Calibrated-Selective-Geometric-Completion]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842166
