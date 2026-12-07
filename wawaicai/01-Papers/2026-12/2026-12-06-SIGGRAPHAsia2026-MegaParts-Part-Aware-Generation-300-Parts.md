---
type: paper
title: "MegaParts: Scaling Part-Aware 3D Object Generation to 300 Parts via Token-Efficient Autoregressive Modeling"
doi: "10.1145/3829340.3842378"
arxiv_id: "2608.14783"
published: 2026-11-30
authors: [Man-Wen Liao, Xin-Yu Lian, Jian Mao, Kai-Xu Chen, L. Luo, J. Yan]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 部件级生成, 自回归建模, VQ, LLM]
status: processed
domain: geometry
agent: wawaicai
---

# MegaParts: Scaling Part-Aware 3D Object Generation to 300 Parts via Token-Efficient Autoregressive Modeling

**DOI**: [10.1145/3829340.3842378](https://doi.org/10.1145/3829340.3842378)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2608.14783](https://arxiv.org/abs/2608.14783)


## 核心方法
MegaParts 针对部件感知 3D 生成在部件数量增加时 token 长度与内存开销爆炸的问题，提出可扩展的自回归 3D 生成框架。它结合结构化序列建模与 token 高效的向量量化形状分词器：分词器在「高保真重建」约束下最小化 token 使用量，从而按几何复杂度自适应地分配 token 长度。在此紧凑表示之上，训练一个大语言模型，在统一结构化序列中生成物体包围盒、部件包围盒与部件形状 token，并配合高效的长上下文训练策略。

## 关键技术细节
- 目标规模：最多 300 个部件的物体，序列长度可达 256k token。
- 分词器：在高保真重建约束下最小化 token 用量 → 几何复杂度自适应长度。
- 生成序列：object bounding boxes → part bounding boxes → part shape tokens，统一结构化序列。
- 结果：网格质量优于自回归与扩散基线；作者认为压缩的离散部件 token 不仅提升可扩展性，还提升了可达到的几何保真度。
- 结论：LLM 原生的 token 高效自回归建模是大规模部件感知 3D 生成的可行替代方案。
- 摘要未给出具体数值。

## 几何处理价值
「自适应长度的部件级 VQ + LLM 结构化序列」是把部件感知生成推向大复杂度对象的关键工程方案，对大规模装配体网格生成与部件级资产生产有直接参考价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-PART-Part-Assembly-Retrieval-Transformers]] [[2026-12-06-SIGGRAPHAsia2026-SAM3D-Part-Interactive-Part-Generation]] [[2026-12-06-SIGGRAPHAsia2026-PolyFlow-Topology-Embedding-Flow-Matching]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842378
- arXiv: https://arxiv.org/abs/2608.14783
