---
type: paper
title: "Plane-based Potential Contact Model for Robot Control on GPU"
doi: "10.1145/3829340.3842161"
published: 2026-11-30
authors: [Chun Yuan, De-Wen Guo, Xiao-Han Ye, Xi-Feng Gao, Taku Komura, Zhe-Rong Pan]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 接触模型, 凸分解, 物理仿真, GPU并行]
status: processed
domain: geometry
agent: wawaicai
---

# Plane-based Potential Contact Model for Robot Control on GPU

**DOI**: [10.1145/3829340.3842161](https://doi.org/10.1145/3829340.3842161)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
本文扩展了基于分离平面的接触模型（separating plane-based contact model），提出一种新的仿真算法，支持任意凸物体之间的基于势的碰撞处理（potential-based collision handling），显著减少所需势项数量并加速计算。方法还提出机器人位姿与分离平面的协同优化（co-optimization）策略，消除了昂贵的嵌套优化；接触模型支持连续碰撞检测，且只需求解二次方程，远优于以往需要解三次方程的方法。

## 关键技术细节
- 动机：刚体仿真是图形学与机器人的基础，但异构的计算步骤（碰撞与接触处理）限制了高效并行化。
- 贡献 1：任意凸物体之间的 potential-based 碰撞处理，势项数量大幅减少。
- 贡献 2：机器人位姿与分离平面的 co-optimization，避免嵌套优化。
- 贡献 3：连续碰撞检测仅需解二次方程（此前方法需解三次）。
- 目标：支持鲁棒的大规模并行批量仿真，服务于控制器优化（policy learning、行为克隆、MPC）等下游应用。
- 摘要未给出具体加速数值。

## 几何处理价值
分离平面/势函数接触模型是几何驱动物理仿真的经典路线，本文把「凸体 + 分离平面 + 二次方程」组合成 GPU 友好的批量化方案，对需要在 GPU 上跑大规模接触仿真的几何/机器人系统有直接可借鉴的实现价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-REST3D-Physically-Stable-3D-Scenes]] [[2026-12-06-SIGGRAPHAsia2026-Divisor-Dynamics-Surface-Fluid-Simulation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842161
