---
type: paper
title: "GLOSS: Geometric Local Self-Similarity Learning for Faithful Reference-Guided Texture Fill"
doi: "10.1145/3829340.3842197"
arxiv_id: "2608.25461v1"
published: 2026-11-30
authors: [Chenyue Cai, Anita Hu, James Lucas, Szymon Rusinkiewicz, Masha Shugrina]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 纹理合成, UV空间, 局部纹理]
status: processed
domain: geometry
agent: wawaicai
---

# GLOSS: Geometric Local Self-Similarity Learning for Faithful Reference-Guided Texture Fill

**DOI**: [10.1145/3829340.3842197](https://doi.org/10.1145/3829340.3842197)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2608.25461v1](https://arxiv.org/abs/2608.25461v1)

## 核心方法
GLOSS 面向「用单张参考图指导已有 3D 形状的纹理创作」任务，提出利用自然与人工形状中普遍存在的几何自相似性与几何-纹理相关性。它训练一个形状专属（shape-specific）的局部纹理生成与补全模型：模型从既有图像模型先验与单个 3D 形状学习，并通过关注一组 geometry-aware 的参考 patch 来引导合成。通过 patchwise inpainting，任意新参考都能迁移到整个目标物体纹理上，同时支持局部几何条件化的纹理修补。

## 关键技术细节
- 采用局部、数据饥渴度较低的路线，与「在大规模 3D 数据集上训练、生成全物体纹理」的方法形成对比。
- 训练信号来自图像模型先验 + 单个 3D 形状；推理时通过注意力机制显式利用 geometry-aware reference patch。
- 通过 patchwise inpainting 把新参考传播到全物体纹理，保留局部几何细节与单视图一致性。
- 能力扩展：局部几何条件化纹理 inpainting；泛化到 PBR 材质与未见网格的纹理迁移。
- 以 Blender addon 形式与多位 3D 纹理专业人员做了可用性试点，反馈积极。
- 摘要未给出定量指标数值。

## 几何处理价值
「几何自相似性 + 局部参考传播」是纹理合成的经典几何直觉，本文把它做成可学习的显式注意力机制，对几何处理中的纹理映射/纹理迁移工具链有直接参考价值，尤其适合面向美术的交互式纹理编辑流程。

## 相关笔记
[[2026-12-04-SIGGRAPHAsia2026-OmniFabric-UV-Space-Texture-Synthesis]] [[2026-12-06-SIGGRAPHAsia2026-TexSpot-Spatially-Uniform-Point-Texture]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842197
- arXiv: https://arxiv.org/abs/2608.25461v1
