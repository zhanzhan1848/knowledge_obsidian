---
type: paper
title: "PAct: Part-Decomposed Single-View Articulated Object Generation"
doi: "10.1145/3829340.3842230"
arxiv_id: "2602.14965v2"
published: 2026-11-30
authors: [Qingming Liu, Xinyue Yao, Shuyuan Zhang, Yueci Deng, Guiliang Liu, Zhen Liu]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 部件级生成, 关节物体, 3D生成]
status: processed
domain: geometry
agent: wawaicai
---

# PAct: Part-Decomposed Single-View Articulated Object Generation

**DOI**: [10.1145/3829340.3842230](https://doi.org/10.1145/3829340.3842230)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2602.14965v2](https://arxiv.org/abs/2602.14965v2)


## 核心方法
针对从单张图像快速生成高保真关节物体（articulated object）资产的问题，本文提出以「部件为中心」的生成框架 PAct。它把物体建模为一组可动部件，每个部件编码为带有部件身份与关节运动线索的 latent token，从而在显式的 part-aware 条件下联合生成部件几何、组合关系与铰接运动。相比优化式重建（每个实例需数十分钟到数小时）或依赖模板/部件检索的推理期方法，PAct 无需逐实例优化即可前馈推理，并支持可控装配与驱动。

## 关键技术细节
- 表示方式：每个部件 = latent token + part identity 提示 + articulation 提示，构成显式可解释的 token 序列。
- 条件输入为单张图像，生成时同时保持 instance-level 对应与合法的部件结构与运动。
- 支持可控装配（controllable assembly）与可控 articulation，是面向具身交互的关键能力。
- 在抽屉、门等常见关节类别上评测，相比优化式与检索式基线在输入一致性、部件准确性与关节合理性上均有提升，并大幅缩短推理时间。
- 摘要未给出具体数值与网络结构细节。

## 几何处理价值
把「部件分解 + 铰接建模」统一为可学习的 token 生成问题，为部件级几何生成、资产 rigged 化以及机器人/具身数据合成提供了无需重优化的快速路径。其 part-aware latent 表示可复用于其他需要结构化部件与运动语义的 3D 生成任务。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-ArtiAtlas-Articulation-Modeling-Ecosystem]] [[2026-12-06-SIGGRAPHAsia2026-ArticO-Articulated-Recon-Latent-Geometry]] [[2026-12-04-SIGGRAPHAsia2026-FoldingAgent-Parametric-Origami]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842230
- arXiv: https://arxiv.org/abs/2602.14965v2
