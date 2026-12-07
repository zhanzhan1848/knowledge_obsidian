---
type: paper
title: "Neural Field Processing on Surfaces"
doi: "10.1145/3829340.3842300"
published: 2026-11-30
authors: [Wei-Zhou Liu, Xing-Yu Ni, M. Desbrun, Jiong Chen]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 隐式表示, 内在计算, 神经网络场, PDE]
status: processed
domain: geometry
agent: wawaicai
---

# Neural Field Processing on Surfaces

**DOI**: [10.1145/3829340.3842300](https://doi.org/10.1145/3829340.3842300)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
本文提出统一的「曲面上神经场处理」框架，把隐式神经表示与 Closest Point Method (CPM) 结合，使内在曲面计算可以在环境笛卡尔坐标中、在曲面附近的窄带内完成——既不需要显式参数化，也不依赖拓扑相关的离散化。框架包含三项技术贡献：把 CPM 适配到神经场设定（沿曲面法向延拓场值，使内在微分算子退化为其笛卡尔对应形式，可直接由坐标网络求值）；利用 Hodge 分解把曲面向量场完全通过神经标量势编码，使单一架构即可处理标量与向量场，无需选取 frame field 或逐元素离散化；对薄结构等近退化几何，把网络输入提升到法丛（normal bundle）以抑制空间中靠得很近但沿曲面相距甚远的薄片之间的泄漏。

## 关键技术细节
- 统一化：表面 PDE 求解、Laplacian 特征函数计算、缩减流体仿真、用于四边形重网格的 cross-field 设计等任务统一为神经场优化求解的变分问题。
- CPM 适配：沿法向延拓场值 → 内在微分算子 = 笛卡尔算子 → 坐标网络直接求值。
- Hodge 分解：向量场由标量势表示，统一标量/向量场处理，无需 frame-field 选择或逐元素离散化。
- 法丛提升（normal bundle lift）：解决薄结构中相邻平行面之间的信号泄漏。
- 泛化：把边界条件或形状参数作为网络额外输入，一个网络可泛化到一族问题实例，取代昂贵的逐实例重算，改为快速前馈查询。
- 实验：精度与 FEM 相当；特征函数计算比神经竞争方法快 30×；cross-field 质量优于 NeurCross。
- 摘要未给出其他数值。

## 几何处理价值
这是本批次中几何处理理论含量最高的工作：把 CPM 的内在几何与神经场表示统一，使表面 PDE、谱分析、cross-field 重网格等经典几何处理任务都能用「单一网络 + 前馈查询」求解，其 30× 加速与免去 frame-field 选取的 cross-field 结果非常实用。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-FlowLoops-Descriptive-Curve-Networks-Meshes]] [[2026-12-05-DecompRL-Topology-Aware-CAD-Decomposition-Hex]] [[2026-12-06-SIGGRAPHAsia2026-Divisor-Dynamics-Surface-Fluid-Simulation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842300
