---
type: paper
title: "SeamFlow: Structure-Aware Flow Matching on Edge Probabilities for Artist-Like UV Unwrapping"
doi: "10.1145/3829340.3842329"
arxiv_id: "2609.04751"
published: 2026-11-30
authors: [Yu-Ming Zhao, Zangyueyang Xian, Qijian Zhang, Ren-Dong Liang, Jia Qin, Ying He]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, UV展开, 网格切割, flow matching]
status: processed
domain: geometry
agent: wawaicai
---

# SeamFlow: Structure-Aware Flow Matching on Edge Probabilities for Artist-Like UV Unwrapping

**DOI**: [10.1145/3829340.3842329](https://doi.org/10.1145/3829340.3842329)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2609.04751](https://arxiv.org/abs/2609.04751)


## 核心方法
SeamFlow 把「3D 表面切割与 UV 展开」这一离散问题重述为高维边概率（edge-probability）空间中的连续 flow matching。通过连续松弛，模型学习从高斯先验到目标接缝概率分布的确定性映射；一个 evolution network 耦合局部拓扑 token 与全局形状先验，通过求解常微分方程（ODE）引导概率流。相比既有自回归生成框架，SeamFlow 通过边 tokenization 提升了拓扑感知能力，同时消除了 3D 空间投影误差与人为的序列顺序偏置。

## 关键技术细节
- 问题诊断：传统几何优化方法主要关注降低参数化失真，但忽略接缝布局的视觉语义连贯性；近期自回归方法改善了语义连贯性，但因对网格拓扑感知有限常导致局部切割不准。
- 连续松弛：离散切割 → 高维边概率空间的连续 flow matching；学习高斯先验 → 目标接缝概率分布的确定性映射。
- evolution network：耦合局部拓扑 token 与全局形状先验，通过 ODE 求解引导平滑的概率流。
- 优势：拓扑感知（边 tokenization）、无 3D 空间投影误差、无人工序列顺序偏置。
- 结果：语义连贯性突出且参数化失真极低。
- 项目页：https://meshy-dev.github.io/seamflow。
- 摘要未给出具体失真数值。

## 几何处理价值
把网格切割这一本质离散的组合问题嵌入 flow matching 的连续框架，是一个方法论上有意思的做法；「局部拓扑 token + 全局形状先验」的 evolution network 设计对任何需要结构感知的离散-连续混合生成任务有参考意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-ImageUnwrap-Dense-UV-Parameterization]] [[2026-12-06-SIGGRAPHAsia2026-PolyFlow-Topology-Embedding-Flow-Matching]] [[2026-12-06-SIGGRAPHAsia2026-FlowLoops-Descriptive-Curve-Networks-Meshes]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842329
- arXiv: https://arxiv.org/abs/2609.04751
