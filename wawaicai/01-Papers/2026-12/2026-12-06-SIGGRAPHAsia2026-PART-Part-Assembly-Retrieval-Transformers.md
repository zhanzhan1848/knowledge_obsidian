---
type: paper
title: "PART: Learning 3D Part Assembly and Retrieval with Transformers"
doi: "10.1145/3829340.3842152"
published: 2026-11-30
authors: [Rucha Bao, Wenzheng Wu, Chucheng Xiang, Zhongyuan Liu, Yuan Liu, Jinxin Dong]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 部件装配, 集合预测, Transformer, 位姿估计]
status: processed
domain: geometry
agent: wawaicai
---

# PART: Learning 3D Part Assembly and Retrieval with Transformers

**DOI**: [10.1145/3829340.3842152](https://doi.org/10.1145/3829340.3842152)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
PART 是一个统一的 transformer 框架，同时处理 3D 零件检索与装配：给定目标形状与零件库，PART 自动挑选合适的零件并预测其 6-DoF 位姿以重建目标。相较于既有在「预定义零件集合」上装配的研究，这种更贴近实际的检索式设定此前基本未被探索。作者把检索与装配建模为集合预测问题，设计了能输出可变长结果的 transformer 框架；并利用「零件位姿估计」与「目标分割」之间的对偶性，通过联合训练和一个新提出的分割增强优化模块来提升性能。

## 关键技术细节
- 三大挑战：(i) 组合爆炸的搜索空间，随零件库规模指数增长；(ii) 可变长度输出，不同目标需要不同数量的零件；(iii) 连续的 6-DoF 位姿估计。
- 建模：检索 + 装配 = 集合预测（set prediction），Transformer 检索零件并回归其位姿，可变长度输出。
- 对偶性利用：part pose estimation ↔ target segmentation，联合训练 + segmentation-enhanced optimization 模块。
- 数据：整理了 80K+ 形状的大规模数据集。
- 结果：可泛化到场景布局、图像目标与真实扫描。
- 项目页：https://iambrc.github.io/PART-project-page/。
- 摘要未给出具体数值。

## 几何处理价值
把「检索 + 装配 + 6-DoF 位姿」统一为集合预测任务，并利用位姿估计与分割的对偶性，是几何装配方向少见的完整框架，对自动装配、零件库检索与场景布局合成有直接价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-CADKnitter-Compositional-CAD-Generation]] [[2026-12-06-SIGGRAPHAsia2026-SAM3D-Part-Interactive-Part-Generation]] [[2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction]] [[2026-12-06-SIGGRAPHAsia2026-CRAB-Cuboid-Representation-AsBuilt-BIM]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842152
