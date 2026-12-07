---
type: paper
title: "SDF-Avatar: Animating Generative SDF Grids for One-Shot Avatar"
doi: "10.1145/3829340.3842243"
published: 2026-11-30
authors: [Zhi-Jun Wang, Yu-Dong Guo, Xu-Jing Chen, Jun-Xi Zhang, Ju-Yong Zhang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 可微变形, SDF, 神经隐式, 虚拟形象]
status: processed
domain: geometry
agent: wawaicai
---

# SDF-Avatar: Animating Generative SDF Grids for One-Shot Avatar

**DOI**: [10.1145/3829340.3842243](https://doi.org/10.1145/3829340.3842243)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
SDF-Avatar 从单张图像生成可动画的高保真 3D 化身，做法是直接把生成式结构化网格（structured grid）作为可驱动对象。它把生成骨干网络的稀疏结构化网格重用作 neural deformation cage，通过 SMPL-X 引导驱动网格坐标并冻结 latent feature，从而在保持拓扑一致性与表面细节的前提下驱动丰富的生成几何。方法试图结合两类范式的优点：大型重建模型（如 TRELLIS）几何多样但静态且身份保真不足，参数化模型（如 FLAME）语义可控但拓扑固定、难以表达高频细节。

## 关键技术细节
- 表示：以生成骨干的 sparse structured grid 作为 neural deformation cage。
- 驱动：topology-preserving animation 策略，用 SMPL-X guidance 驱动网格坐标，冻结 latent features。
- 解决的核心 trade-off：静态生成表示 vs 可动画性/身份保真；参数化语义可控 vs 固定拓扑。
- 声称几何准确、照片级真实且可控。
- 摘要未给出具体数值指标。

## 几何处理价值
「把生成式结构化网格当作变形笼」是几何深度学习中连接生成与可变形建模的实用技巧，对需要高保真且可动画的隐式/体素表示（例如数字人、虚拟形象）具有可复用的工程价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-Rotation-Equivariant-Neural-Jacobian-Fields]] [[2026-12-05-SIGGRAPHAsia2026-SymTRELLIS-Symmetry-Enforced-Voxel-Latents]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842243
