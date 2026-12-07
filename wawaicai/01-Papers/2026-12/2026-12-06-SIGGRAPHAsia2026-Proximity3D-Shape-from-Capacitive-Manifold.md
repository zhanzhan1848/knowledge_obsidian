---
type: paper
title: "Proximity3D: Shape from Capacitive Proximity on Sensing Manifold"
doi: "10.1145/3829340.3842340"
arxiv_id: "2608.30344"
published: 2026-11-30
authors: [Hao Chen, Chen-Ming Wu, Chun-Ping Lam, Xiang-Jia Chen, Guo-Xin Fang, Charlie C. L. Wang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 形状重建, 非平面传感, 曲面]
status: processed
domain: geometry
agent: wawaicai
---

# Proximity3D: Shape from Capacitive Proximity on Sensing Manifold

**DOI**: [10.1145/3829340.3842340](https://doi.org/10.1145/3829340.3842340)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2608.30344](https://arxiv.org/abs/2608.30344)


## 核心方法
Proximity3D 突破了形状重建方法通常假设测量定义在平面传感域（RGB 图像、深度图）的惯例：作者使用弯曲的电容织物作为形状传感器，把其表面视为非平面传感流形。每次扫描被表示为该流形上的电容近场场（capacitive proximity field），由弯曲电极布局与邻近物体几何之间的相互作用诱导而成。模型是一个多视角前馈重建网络，跨已知传感器视角聚合这些场以恢复被观测的物体形状。

## 关键技术细节
- 传感设置：曲面电容织物作为 shape sensor，测量定义在非平面流形上。
- 观测表示：capacitive proximity field，由电极布局与附近几何相互作用诱导。
- 模型：multi-view feedforward reconstruction，跨已知传感器视角聚合 proximity field。
- 验证：仿真实验与物理实验。
- 意义：为机器人近场几何感知提供一条新路径（embodied sensing）。
- 摘要未给出具体重建误差数值。

## 几何处理价值
「在曲面流形上做形状重建」在几何处理中相对少见，其把传感器几何作为流形先验的做法，是几何处理与新型传感交叉的代表性工作，对非平面传感与机器人近场感知有启发。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-Neural-Field-Processing-Surfaces]] [[2026-12-06-SIGGRAPHAsia2026-TwinRecon-Coupled-Shape-Pointmap-Diffusion]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842340
- arXiv: https://arxiv.org/abs/2608.30344
