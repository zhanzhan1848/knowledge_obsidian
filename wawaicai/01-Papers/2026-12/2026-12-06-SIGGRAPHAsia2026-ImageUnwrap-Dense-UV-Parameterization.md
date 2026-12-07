---
type: paper
title: "ImageUnwrap: Single-View Dense UV Parameterization for Controllable Material Editing"
doi: "10.1145/3829340.3842254"
published: 2026-11-30
authors: [Rosalie Millner, Robin Faury, Yannick Hold-Geoffroy, Jérémy Levallois]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, UV展开, 参数化, 纹理映射]
status: processed
domain: geometry
agent: wawaicai
---

# ImageUnwrap: Single-View Dense UV Parameterization for Controllable Material Editing

**DOI**: [10.1145/3829340.3842254](https://doi.org/10.1145/3829340.3842254)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
ImageUnwrap 是首个从单张图像为任意非可展（non-developable）表面估计稠密逐像素 UV 映射的方法，不需要 3D 重建也不需要类别特定模板。它把参数化作为生成式感知任务，用改造过的 latent diffusion backbone 做结构化逐像素回归，并在合成数据（渲染图 + UV 映射 + UV island 分割）上训练。基于空间梯度的多尺度损失显式允许 UV 在边缘处存在不连续，从而避免边界模糊。

## 关键技术细节
- 任务定位：单目稠密 UV 预测，且不依赖显式 3D 重建或类别模板。
- 网络：latent diffusion backbone 适配为结构化逐像素回归；训练数据为渲染图像、UV map 与 UV island 分割图。
- 损失：基于空间梯度的多尺度损失，显式允许边界处的不连续（discontinuity at edges）。
- 评测时用最小二乘方法将预测 UV 与 GT 重新对齐后再计算指标。
- 下游：UV 图可无缝接入 intrinsic 与 PBR-aware 管线以及轻量 2D 合成，支持可控材质替换与 decal 放置。
- 摘要未给出具体 PSNR/误差数值。

## 几何处理价值
把稠密 UV 参数化从「需要 3D 重建」的传统管线中解放出来，是参数化与纹理映射方向少见的一篇以生成式方法切入的工作。其「梯度损失允许边缘不连续」的做法对后续 mesh parameterization 学习模型有直接借鉴意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-SeamFlow-FlowMatching-UV-Unwrapping]] [[2026-12-06-SIGGRAPHAsia2026-TexturePlus-Region-Aware-Texture-SR]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842254
