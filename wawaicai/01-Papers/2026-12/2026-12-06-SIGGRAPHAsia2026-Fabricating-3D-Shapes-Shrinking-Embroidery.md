---
type: paper
title: "Fabricating 3D Shapes by Shrinking-Thread Embroidery"
doi: "10.1145/3829340.3842253"
published: 2026-11-30
authors: [Annika Oehri, Aviv Segall, A. Vaxman, O. Sorkine-Hornung]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 参数化, 形状制造, 向量场优化]
status: processed
domain: geometry
agent: wawaicai
---

# Fabricating 3D Shapes by Shrinking-Thread Embroidery

**DOI**: [10.1145/3829340.3842253](https://doi.org/10.1145/3829340.3842253)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
本文提出一种把刺绣重新用作 3D 制造工具的计算方法：给定输入网格，计算出自由形态的缝纫图样，使平面织物上的刺绣能够逼近目标三维几何。缝合使用聚酯线，加热后会永久收缩从而产生曲率。方法基于向量场优化，联合优化网格表面上的收缩场与一个允许出现接缝（seam）的平面参数化，从而能够获得仅靠收缩无法达到的更高曲率。

## 关键技术细节
- 联合优化两个变量：表面上的 shrinking field 与配套的 planar parameterization。
- 参数化允许 seam 自然出现，用于突破纯收缩所能达到的曲率上限。
- 能量项平衡：fabrication adherence（与制造一致）、field smoothness（场平滑）、stitch consistency（针脚一致性）、stretch values 的有效性（拉伸量合法）。
- 最小化通过交替算法（alternating algorithm）完成。
- 通过数字预览工具与真实物理制造双重验证了结果。
- 摘要未给出制造误差的量化数值。

## 几何处理价值
把「制造工艺约束」作为几何优化的显式能量项（缝合一致性、可拉伸区间）写入形状设计，是几何驱动的可制造性建模的典型范例；对可折叠/可收缩类参数化设计与真实制造约束下的形状优化具有参考意义。

## 相关笔记
[[2026-12-05-Programmable-Geometry-Kirigami-Auxetic]] [[2026-12-06-SIGGRAPHAsia2026-Voronoi-Scissors-Approximate-Dissection]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842253
