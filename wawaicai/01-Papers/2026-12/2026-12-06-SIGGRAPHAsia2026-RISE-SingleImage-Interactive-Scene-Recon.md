---
type: paper
title: "RISE: Reconstructing Interactive 3D Scene from a Single Image"
doi: "10.1145/3829340.3842290"
published: 2026-11-30
authors: [Xiao-Cong Zeng, Zehuan Huang, Yi-Ran Qin, Yi-Han Jiao, Yu-Zhi Zhang, Guang-Cong Wang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 场景重建, 关节物体, 物理交互]
status: processed
domain: geometry
agent: wawaicai
---

# RISE: Reconstructing Interactive 3D Scene from a Single Image

**DOI**: [10.1145/3829340.3842290](https://doi.org/10.1145/3829340.3842290)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
RISE 提出并解决「单图 3D 可交互场景重建」这一新任务：直接从单张图像合成具备物理交互能力的 3D 场景。框架把已有的由粗到细（coarse-to-fine）3D 重建管线扩展到可交互范式——粗阶段重建大致物体几何与场景布局，细阶段精化几何与外观；介于两阶段之间的 Generative Articulation Estimation (GAE) 模块直接从粗阶段的紧凑表示中提取关节参数，从而高效恢复交互属性，并将关节推理与纠缠的几何解耦。GAE 还把关节估计重述为 4D 生成任务，借助 3D 先验保证几何与运动感知的预测。

## 关键技术细节
- 任务定义：Single-Image 3D Interactive Scene Reconstruction，目标是产出 simulation-ready 环境。
- 三个阶段：coarse（几何 + 布局）→ GAE（关节参数）→ fine（几何 + 外观精化）。
- GAE 从粗阶段紧凑表示中直接提取关节参数，避免逐对象优化。
- GAE 把关节估计视为 4D 生成任务以利用 3D 先验。
- 评测：提出三组指标分别评估场景重建与交互属性恢复。
- 结果：在整体交互场景与单个关节物体重建上均生成高质量可交互资产；重建的交互场景显著扩展了下游具身 AI 的数据规模能力。
- 摘要未给出具体数值。

## 几何处理价值
把关节估计嵌入重建流水线并用生成式 4D 建模解决，是几何驱动的场景建模中「结构先验 + 生成先验」融合的代表性思路，对具身智能场景资产的规模化构建有直接意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-REST3D-Physically-Stable-3D-Scenes]] [[2026-12-06-SIGGRAPHAsia2026-ArticO-Articulated-Recon-Latent-Geometry]] [[2026-12-06-SIGGRAPHAsia2026-PAct-Part-Decomposed-Articulated-Object]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842290
