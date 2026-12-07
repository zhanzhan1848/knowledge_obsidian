---
type: paper
title: "CGGT: Curve-Grounded Geometry Transformer for 3D Parametric Curve Reconstruction"
doi: "10.1145/3829340.3842167"
published: 2026-11-30
authors: [Zhirui Gao, Renjiao Yi, Yunfan Ye, Ruizhen Hu, Chenyang Zhu, Wei Chen]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 曲线提取, 参数化曲线, CAD]
status: processed
domain: geometry
agent: wawaicai
---

# CGGT: Curve-Grounded Geometry Transformer for 3D Parametric Curve Reconstruction

**DOI**: [10.1145/3829340.3842167](https://doi.org/10.1145/3829340.3842167)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
CGGT 从稀疏、无位姿的多视图图像中直接恢复可编辑的 3D 参数化曲线，弥合像素级感知与基于矢量的 CAD 建模之间的鸿沟。它把 3D 一致的 2D 曲线实例「落地」（ground）在图像空间中：几何感知的 Transformer encoder 做多视图特征学习，曲线感知的 masked-attention decoder 做跨视图实例关联；单次前向推理同时预测相机参数、稠密深度图与实例级 2D 曲线掩膜，再将其提升到 3D 并通过快速的参数化优化阶段精化为紧凑、可编辑的 3D 曲线图元。作者同时构建了 100,000 个 CAD 模型的 Wireframe-100K 数据集。

## 关键技术细节
- 现有 NeRF/3DGS 类方法的局限：依赖密集标定视图、预计算的 2D 边缘图、昂贵的逐场景优化。
- 网络结构：geometry-aware transformer encoder（多视图特征）+ curve-aware masked-attention decoder（跨视图实例关联）。
- 单次前向输出：相机参数 + 稠密深度图 + 实例级 2D 曲线掩膜。
- 后处理：提升到 3D + 快速参数化优化，恢复紧凑可编辑的 3D 曲线图元。
- 数据集：Wireframe-100K，10 万 CAD 模型，含多样拓扑、真实多视图渲染与精确参数化曲线标注。
- 结果：在稀疏视角设定下重建精度与效率大幅提升，尤其能区分持久的 3D 结构边缘与由轮廓/纹理/外观变化引起的视角相关图像边缘；纯合成训练也能泛化到真实图像。
- 摘要未给出具体数值。

## 几何处理价值
从自由拍摄的图像直接恢复 CAD 级线框，是几何处理中「感知 → 参数化表示」转换链上的稀缺能力，其难点在于把视角相关的图像边缘与真实结构边缘分离，这一点对曲线提取/线框重建方向有普遍意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-FlowLoops-Descriptive-Curve-Networks-Meshes]] [[2026-12-06-SIGGRAPHAsia2026-FlowAR-BRep-Topology-FlowMatching]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842167
