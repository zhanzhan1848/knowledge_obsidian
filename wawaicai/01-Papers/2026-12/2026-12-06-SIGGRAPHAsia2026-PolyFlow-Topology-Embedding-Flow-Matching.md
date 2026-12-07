---
type: paper
title: "PolyFlow: Continuous Topology Embedding Flow Matching for Artist-style Mesh Generation"
doi: "10.1145/3829340.3842265"
published: 2026-11-30
authors: [Chunshi Wang, Haohan Weng, J P Ye, Biwen Lei, Yang Li, Z. Zhao]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 网格生成, flow matching, 拓扑嵌入, 并行解码]
status: processed
domain: geometry
agent: wawaicai
---

# PolyFlow: Continuous Topology Embedding Flow Matching for Artist-style Mesh Generation

**DOI**: [10.1145/3829340.3842265](https://doi.org/10.1145/3829340.3842265)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
自回归 Transformer 主导着高质量网格生成（能产出「艺术家级」拓扑），但其顺序解码带来巨大的计算开销，比并行生成模型慢若干个数量级；而连续扩散与 flow matching 虽能高效并行，却无法直接用于网格，因为网格连通性本质是离散的、与标准连续加噪/去噪不兼容。PolyFlow 提出一个紧凑的拓扑嵌入器（topology embedder），把离散的顶点位置与法向投影到逐顶点连续嵌入中，原始的离散邻接信息可通过时空距离阈值化忠实恢复。预训练并冻结该嵌入器后，任意原始网格都可转换为统一的逐顶点连续状态空间（位置 + 法向 + 隐式拓扑属性），在其上用 Transformer-based flow matching 框架并行去噪。

## 关键技术细节
- 核心矛盾：网格连通性离散 → 与连续噪声注入/去噪不兼容；AR 顺序解码慢。
- 拓扑嵌入器：把离散顶点位置与法向 → 逐顶点连续嵌入；离散邻接通过 spacetime distance thresholding 忠实恢复。
- 训练：先预训练并冻结嵌入器；任意原始网格转换为统一的逐顶点连续状态空间。
- 生成：基于点云特征条件的 Transformer flow matching，完全并行的顶点状态去噪；推理时通过 ODE solver 快速完成。
- 控制：可通过直接指定目标顶点数实现对输出网格分辨率的显式精确控制。
- 结果：Toys4K 基准上 Chamfer Distance 与 Hausdorff Distance 均超越 SOTA 自回归基线，推理速度最高提升 94×。
- 摘要未给出其他数值。

## 几何处理价值
「把离散拓扑嵌入为可阈值化恢复的连续属性」是让 flow matching 适用于网格生成的关键技巧，在保留并行生成速度的同时产出高质量拓扑，对网格生成模型的架构设计是重要参考。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-FlowAR-BRep-Topology-FlowMatching]] [[2026-12-06-SIGGRAPHAsia2026-SeamFlow-FlowMatching-UV-Unwrapping]] [[2026-12-04-SIGGRAPHAsia2026-A-MFO-Net-Mesh-Fourier-Operator]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842265
