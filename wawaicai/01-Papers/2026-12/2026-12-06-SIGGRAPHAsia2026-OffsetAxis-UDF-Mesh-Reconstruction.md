---
type: paper
title: "OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction"
doi: "10.1145/3829340.3842256"
arxiv_id: "2605.15369"
published: 2026-11-30
authors: [Qi-Jia Huang, Pierre Kraemer, D. Bechmann]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 隐式重建, medial axis, UDF]
status: processed
domain: geometry
agent: wawaicai
---

# OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction

**DOI**: [10.1145/3829340.3842256](https://doi.org/10.1145/3829340.3842256)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2605.15369](https://arxiv.org/abs/2605.15369)

## 核心方法
针对无符号距离场（UDF）无法像 SDF 那样区分内外、因而难以用传统等值面提取方法重建网格的问题，本文提出 OffsetAxis 流水线。核心洞察是：UDF 的 0-水平集提取问题可以被重述为提取该 UDF 的 α-offset 体积的 medial axis。作者用 ray casting 采样 α-offset 曲面以避免基于网格的方法带来的偏差，并在 offset 体积内部用高效变体的 Variational Medial Axis Sampling 优化 medial balls。最终通过取 medial ball 簇连通性的对偶（dual）来恢复网格，从而支持开放边界、非流形连接以及类曲线几何。

## 关键技术细节
- 关键重述：0-level set extraction ≡ α-offset volume 的 medial axis extraction，使成熟的 medial-axis 机制可直接处理边界、非流形结点与曲线结构。
- α-offset 曲面通过 ray casting 采样，而非基于网格的方法，以消除网格离散化偏差。
- 在 offset 体积内部采用高效版 Variational Medial Axis Sampling 对 medial balls 做优化。
- 最终网格由 medial ball 簇连通性的对偶得到，保证结构连贯（structurally coherent）。
- 鲁棒性：可处理不完美距离场，包括在噪声输入上训练的 neural UDF、Quasi-Medial Distance Field (Q-MDF)，以及直接在 triangle soup 或点云上计算的距离。

## 几何处理价值
把 UDF 重建从「内外判定」这一困难问题转化为成熟的 medial axis 计算问题，是一条可复用性很强的技术路线。方法对开放/非流形/类曲线拓扑的天然支持，使其成为 UDF 与神经隐式表示下游网格提取的有力工具，输出网格在拓扑一致性上优于既有技术。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-RBF-Your-SDF-RBF-Interpolation]]
[[2026-12-05-VoxelAtlas-Parametric-Surface-Reconstruction]]
[[2026-12-04-ISSES-Real-Time-Solvent-Excluded-Surface]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842256
- arXiv: https://arxiv.org/abs/2605.15369
