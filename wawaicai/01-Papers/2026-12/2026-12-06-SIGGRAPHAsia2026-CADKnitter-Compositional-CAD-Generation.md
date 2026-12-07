---
type: paper
title: "CADKnitter: Compositional CAD Generation from Text and Geometry Guidance"
doi: "10.1145/3829340.3842261"
published: 2026-11-30
authors: [Tri Le, Khang Nguyen, Baoru Huang, Tung D. Ta, Anh Nguyen]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, CAD, 组合式生成, 扩散模型]
status: processed
domain: geometry
agent: wawaicai
---

# CADKnitter: Compositional CAD Generation from Text and Geometry Guidance

**DOI**: [10.1145/3829340.3842261](https://doi.org/10.1145/3829340.3842261)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
CADKnitter 提出带几何引导的组合式 CAD 生成框架，用几何线索引导扩散采样，从而生成既满足给定 CAD 模型的几何约束、又满足设计文本提示的语义约束的互补 CAD 部件。作者同时整理了 KnitCAD 数据集，包含超过 310,000 个 CAD 模型样本，附带文本提示与装配元数据，用于提供语义与几何约束。论文强调：单部件 CAD 生成已有进展，但真实应用需要多部件在语义约束与几何兼容性下装配。

## 关键技术细节
- 问题：已有工作多聚焦单部件 CAD 生成，不适合真实场景；多部件需要在语义约束与几何兼容性下装配。
- 方法：几何引导线索 steer 扩散采样，生成互补部件。
- 数据集：KnitCAD，310,000+ CAD 模型样本，含文本提示与 assembly metadata（提供语义与几何约束）。
- 结果：显著优于其他 SOTA 基线。
- 项目页：https://cadknitter.github.io。
- 摘要未给出具体数值。

## 几何处理价值
「几何约束 + 语义约束」联合引导的组合式 CAD 生成，以及带装配元数据的 31 万级数据集，为 CAD 生成研究提供了少见的大规模监督资源，可直接用于部件级 CAD 生成模型的训练与评测。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-FlowAR-BRep-Topology-FlowMatching]] [[2026-12-06-SIGGRAPHAsia2026-PART-Part-Assembly-Retrieval-Transformers]] [[2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842261
