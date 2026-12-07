---
type: paper
title: "GALA: Geometry-Aware Language Model for Controllable Object Arrangement"
doi: "10.1145/3829340.3842289"
arxiv_id: "2610.28280"
published: 2026-11-30
authors: [Chu-Cheng Xiang, Run-Ze Wang, Zhi Deng, Ru-Chao Bao, Yuan-Wei Zhang, Yuxuan Xie]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 场景布局, 点云感知, 语言模型, 物体摆放]
status: processed
domain: geometry
agent: wawaicai
---

# GALA: Geometry-Aware Language Model for Controllable Object Arrangement

**DOI**: [10.1145/3829340.3842289](https://doi.org/10.1145/3829340.3842289)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2610.28280](https://arxiv.org/abs/2610.28280)


## 核心方法
GALA 面向细粒度的摆放约束推理（如支撑、包含），指出既有方法依赖 oriented bounding box (OBB) 这类简化物体表示、对具体几何是盲的。GALA 是一个具备显式点云感知的几何感知语言模型：它自回归地逐个预测目标物体的 6D 位姿，条件为场景上下文与摆放指令。训练采用两阶段策略：第一阶段通过预训练任务对齐几何与文本模态，第二阶段针对摆放任务微调。作者还整理了覆盖多样房间类型与细粒度家具布置的多源场景数据集并计划开源。

## 关键技术细节
- 核心问题：支撑（support）与包含（containment）等细粒度约束需要真实几何信息，OBB 无法表达。
- 建模：几何感知 LM + 显式点云感知；自回归地一次预测一个目标物体的 6D 位姿。
- 训练：两阶段 —— 阶段一对齐几何/文本模态（预训练任务）；阶段二微调于摆放任务。
- 数据：多源场景数据集，覆盖多样房间类型与细粒度家具布置，将开源。
- 结果：在自有基准上显著优于无显式几何推理的基线。
- 应用：开发了 plan–place–verify 的多阶段 agent 管线，用该模型做文本驱动的场景生成。
- 摘要未给出具体数值。

## 几何处理价值
「用显式点云替代 OBB 支撑语言模型的摆放推理」把几何感知注入生成式场景建模，对需要真实几何约束的场景布局、机器人场景合成与具身数据生成有实际价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-REST3D-Physically-Stable-3D-Scenes]] [[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842289
- arXiv: https://arxiv.org/abs/2610.28280
