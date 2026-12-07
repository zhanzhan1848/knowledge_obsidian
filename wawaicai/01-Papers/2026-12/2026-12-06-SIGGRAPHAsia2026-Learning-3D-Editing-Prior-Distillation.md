---
type: paper
title: "Learning 3D Editing without Paired Supervision via Generative Prior Distillation"
doi: "10.1145/3829340.3842352"
published: 2026-11-30
authors: [Hao Wen, Weibin Yun, Hongxing Fan, Haotian Lu, Rui Chen, Zehuan Huang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 3D编辑, 可微渲染, 先验蒸馏]
status: processed
domain: geometry
agent: wawaicai
---

# Learning 3D Editing without Paired Supervision via Generative Prior Distillation

**DOI**: [10.1145/3829340.3842352](https://doi.org/10.1145/3829340.3842352)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
本文提出通过 Generative Prior Distillation 在没有配对 3D 监督的情况下前馈学习 3D 编辑。核心思想是不依赖 ground-truth 3D 配对，而是把强基础模型中的视觉、语义与几何知识直接蒸馏进 3D 编辑模型：通过可微渲染管线，用两个互补信号监督 3D 表示——主编辑视角上的图像编辑模型提供 2D 视觉先验，新颖视角上的 Vision-Language Model 提供语义先验以保证严格遵循指令并保持源身份。针对 2D 投影监督固有的几何崩塌与多视角不一致问题，引入 3D-aware Distribution Matching 正则项，在 3D 潜空间中约束编辑输出保持在预训练 image-to-3D 教师模型所定义的真实 3D 资产流形上。

## 关键技术细节
- 问题：高质量配对数据稀缺；既有绕行方案或依赖慢速测试期优化，或用复杂管线构造伪配对，导致结构漂移与几何伪影。
- 监督信号 1（2D 视觉先验）：主编辑视角的图像编辑模型输出，经可微渲染注入。
- 监督信号 2（语义先验）：新颖视角的 VLM，保证指令遵循与源身份保持。
- 3D-aware Distribution Matching：把编辑输出约束在 image-to-3D 教师模型定义的 3D 资产流形上，作为几何先验。
- 结果：指令保真度与跨视角一致性均优于 SOTA 基线。
- 项目：https://github.com/thiamine128/PriorEdit3D。
- 摘要未给出具体数值。

## 几何处理价值
3D-aware Distribution Matching 用 3D 潜空间流形先验来抑制纯 2D 投影监督的几何崩塌，是把生成式先验转化为几何一致性约束的一种可复用范式，对任何「无配对数据的 3D 编辑/生成」任务都适用。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-EditViaComp-Masked-Latent-Completion]] [[2026-12-06-SIGGRAPHAsia2026-H3D-Ctrl3D-Semantic-Part-Transformation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842352
