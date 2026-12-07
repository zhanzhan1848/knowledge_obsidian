---
type: paper
title: "FlowLoops: Robustly Extracting Descriptive Curve Networks from Standard Triangle Meshes"
doi: "10.1145/3829340.3842235"
published: 2026-11-30
authors: [Edward Su, Nico Pietroni, Nicholas Vining, A. Sheffer]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 曲线提取, 线框, 三角网格, 重网格化]
status: processed
domain: geometry
agent: wawaicai
---

# FlowLoops: Robustly Extracting Descriptive Curve Networks from Standard Triangle Meshes

**DOI**: [10.1145/3829340.3842235](https://doi.org/10.1145/3829340.3842235)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
艺术家用稀疏的 3D 曲线网络（以闭合环为主）来简洁描述复杂自由形状，因此从标准三角网格中算法化地提取此类网络一直是个开放问题——既有工作需要「行为良好、与曲率对齐的、以四边形为主的网格」作为输入，而这类网格本身就难以可靠生成。FlowLoops 提出直接从标准网格提取描述性紧凑 3D 曲线网络的算法。作者观察到：描述性曲线应当沿各向异性表面区域跟随曲率场，并平滑地延伸进入各向同性区域；同时，曲线网络的「描述性」可以被显式评估——用它重建表面，再测量重建结果与输入之间的差异。

## 关键技术细节
- 问题形式化：在曲率对齐的、带分支的曲面覆盖（branched covering）上追踪一组紧致的、场对齐的、以闭合为主的曲线；难点在于从无限可能的曲线集合中选出最优者。
- 优化目标：最大化曲线间距（以 branched covering 度量）。
- 效率：使用高效的增量式逐 patch 重建方案，每次插入曲线只重新评估受影响的区域。
- 描述性度量：用曲线网络重建表面，再度量与输入形状的差异。
- 验证：在 127 个多样且困难的输入上提取曲线网络，其网络能准确复现输入形状；并与潜在替代方案比较了描述力。
- 摘要未给出具体数值。

## 几何处理价值
FlowLoops 免除了对四边形主导网格的依赖，使「线框提取」这一老问题在标准三角网格上变得可行；其「用重建误差显式度量描述性」的设计以及基于 branched covering 的增量优化，对线框/曲线网络生成方向有很高参考价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-CGGT-Curve-Grounded-Transformer-Curves]] [[2026-12-06-SIGGRAPHAsia2026-Neural-Field-Processing-Surfaces]] [[2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842235
