---
type: paper
title: "Divisor Dynamics for Surface Fluid Simulation"
doi: "10.1145/3829340.3842224"
published: 2026-11-30
authors: [Rudresh Veerkhare, Hang Yin, Albert Chern]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 曲面流体, 代数几何, 拓扑, 涡旋粒子]
status: processed
domain: geometry
agent: wawaicai
---

# Divisor Dynamics for Surface Fluid Simulation

**DOI**: [10.1145/3829340.3842224](https://doi.org/10.1145/3829340.3842224)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
本文提出面向任意拓扑曲面的点涡旋（point vortices）仿真方法。作者证明：在非单连通曲面上引入调和分量（harmonic components）的动力学，等价于引入一个新的随时间守恒的流体不变量；该不变量可以用点涡旋的 divisor class 形式优雅地表述——即把点涡旋看作 Riemann 曲面上的除子（divisor）。为澄清这一联系，作者在流体动力学与代数几何的除子理论之间建立了一个非平凡的桥梁。利用该不变量，仿真方法成为经典 vortex particle-on-mesh 方法的简单修改，从而把其适用性扩展到任意拓扑的曲面。

## 关键技术细节
- 核心定理：在非单连通曲面上，谐波分量的动力学 ≡ 引入一个新的守恒流体不变量。
- 不变量表述：点涡旋的 divisor class（作为 Riemann 曲面上的除子）。
- 理论意义：在流体动力学与代数几何（除子理论）之间建立非平凡桥梁。
- 算法：经典 vortex particle-on-mesh 方法的简单修改，从而支持任意拓扑曲面。
- 摘要未给出复杂度与数值结果。

## 几何处理价值
这是典型的「计算几何/物理与数学理论交叉」工作：拓扑信息（divisor class）直接决定仿真可解性，对理解拓扑约束下的守恒量与设计拓扑无关的涡旋仿真方法有独特价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-Neural-Field-Processing-Surfaces]] [[2026-12-05-Persistent-Homology-Full-Flood-Complexes]] [[2026-12-04-Boundary-vs-Coboundary-Reduction-Geometry]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842224
