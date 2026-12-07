---
type: paper
title: "Voronoi Scissors: Approximate Dissection of 2D Shapes with Continuous Optimization"
doi: "10.1145/3829340.3842173"
published: 2026-11-30
authors: [An-Ran Qi, Nico Pietroni, Mikhail Bessmeltsev, Nobuyuki Umetani, A. Bousseau, T. Igarashi]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, Voronoi, 形状分解, 连续优化]
status: processed
domain: geometry
agent: wawaicai
---

# Voronoi Scissors: Approximate Dissection of 2D Shapes with Continuous Optimization

**DOI**: [10.1145/3829340.3842173](https://doi.org/10.1145/3829340.3842173)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
Voronoi Scissors 求解经典的「将平面形状剖分为一组可复用公共块」问题，自动把两个二维形状剖分成可重排以近似多个目标构型的共享块集合。方法采用混合优化流水线：先基于 Voronoi 驱动的分解做连续优化得到初始划分，再通过全局优化确定满足刚性、非重叠等结构约束的一致重排，最后精化阶段进一步逼近输入形状。作者保证所有块都存在刚性且不重叠的重排方案，且所得块比既有工作更紧凑、失真更小。

## 关键技术细节
- 问题难点：几何约束与组合复杂度相互纠缠；既有方法或只支持简单多边形的精确剖分，或只能处理少量块且在复杂形状近似剖分时引入显著失真。
- 阶段 1：连续优化 + Voronoi-driven decomposition 生成初始划分。
- 阶段 2：全局优化确定块的一致重排，强制 valid / rigid / non-overlapping 的结构约束。
- 阶段 3：精化以最小化与输入形状的差异。
- 覆盖场景：多形状重排、复杂拓扑形状、reuse-driven（固定源形状剖分以逼近目标）。
- 摘要未给出失真度的具体数值。

## 几何处理价值
Voronoi 作为剖分驱动的连续优化结合全局搜索，为「可复用块」的组合式设计提供了兼得紧凑性与低失真的方案，是计算几何中 Voronoi 图在形状分解方向的现代用法，可迁移到图案设计、模具/切割规划等场景。

## 相关笔记
[[2026-12-04-Improved-Sampling-Bounds-Restricted-Delaunay]] [[2026-12-04-MI-SOCP-2D-Tiling-Optimization]] [[2026-12-06-SIGGRAPHAsia2026-Fabricating-3D-Shapes-Shrinking-Embroidery]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842173
