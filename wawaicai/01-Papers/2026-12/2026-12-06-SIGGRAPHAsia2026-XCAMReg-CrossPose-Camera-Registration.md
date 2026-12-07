---
type: paper
title: "X-CAMReg: Cross-Pose Camera-Group Registration for Multi-Pose Object Reconstruction"
doi: "10.1145/3829340.3842371"
published: 2026-11-30
authors: [Ting-Yu Yen, Yu-Sheng Chiu, Shih-Hsuan Hung, Peter Wonka, Hung-Kuo Chu]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 相机标定, 3D重建, 位姿估计]
status: processed
domain: geometry
agent: wawaicai
---

# X-CAMReg: Cross-Pose Camera-Group Registration for Multi-Pose Object Reconstruction

**DOI**: [10.1145/3829340.3842371](https://doi.org/10.1145/3829340.3842371)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
X-CAMReg 解决多姿态物体重建中的跨姿态相机组注册（cross-pose camera registration）瓶颈：物体在多次拍摄间被重新摆放，每次拍摄内部能得到准确的相机，但各相机组处于彼此独立的坐标系。方法迭代地把每个辅助相机组注册到主姿态坐标系并同步更新 3DGS 模型，其注册管线结合了全局相机组注册、基于轮廓共识（silhouette-consensus）的相机组融合与局部精化。

## 关键技术细节
- 核心实验观察：在存在稳定背景线索时，3D 基础模型不如 Structure-from-Motion (SfM) 准确。
- 策略分区：SfM 用于每个姿态内部的相机估计；基础模型只用于跨姿态注册（此处标准 SfM 的刚性场景假设失效）。
- 注册管线三段：global camera-group registration → silhouette-consensus camera-group fusion → local refinement。
- 输出：注册后的视角支持下游多姿态 3DGS 重建。
- 结果：相机注册精度优于被测基线。
- 摘要未给出具体数值。

## 几何处理价值
「按场景假设是否成立来划分 SfM 与学习式方法的职责」是本文最值得借鉴的工程原则；轮廓共识融合则提供了无需三维对应关系的跨视角相机组对齐手段，对多姿态采集与多视角几何管线有实际价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-TwinRecon-Coupled-Shape-Pointmap-Diffusion]] [[2026-12-05-ARC3D-Agentic-Scene-Reconstruction]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842371
