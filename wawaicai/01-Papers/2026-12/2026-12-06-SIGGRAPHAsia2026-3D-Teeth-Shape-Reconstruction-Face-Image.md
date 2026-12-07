---
type: paper
title: "3D Teeth Shape Reconstruction from a Single Face Image"
doi: "10.1145/3829340.3842334"
published: 2026-11-30
authors: [Wei-Xi Zheng, Yuxuan Han, Feng Xu]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 表面重建, 头部模型, 前馈重建]
status: processed
domain: geometry
agent: wawaicai
---

# 3D Teeth Shape Reconstruction from a Single Face Image

**DOI**: [10.1145/3829340.3842334](https://doi.org/10.1145/3829340.3842334)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
本文提出首个从单张可见牙齿的 RGB 人脸图像前馈重建个性化 3D 牙齿形状的方法，避免了以往方法依赖口内图像、多视角拍摄、视频序列或逐主体优化的限制。方法用预训练视觉基础模型提取牙齿感知的图像特征，通过牙科部位查询（dental part queries）聚合局部证据，并分别预测上颌与下颌牙齿形状。训练时额外加入分割头提供可见牙齿与牙龈的监督信号，从而强化边界与布局线索的利用。

## 关键技术细节
- 因公开数据集缺少「自然人脸图像 + 精确个性化牙齿几何」配对，作者构建了合成数据管线，生成 RGB 人脸图像、语义掩膜与已知牙齿形状用于监督训练。
- 核心模块：pretrained vision foundation model 提取牙齿感知特征 + dental part queries 聚合局部证据。
- 输出：上牙列与下牙列两套牙齿形状。
- 辅助监督：auxiliary segmentation head 监督可见牙齿与牙龈，改善边界/布局线索的使用。
- 结果：重建质量与基于优化的拟合相当，但免去测试期形状优化。
- 摘要未给出具体误差数值。

## 几何处理价值
属于几何驱动的特定部位表面重建：把「部件级几何 + 边界/布局先验」的前馈重建范式落到牙齿这类对拓扑与边界敏感的结构上，对解剖结构建模与数字人资产制作有直接价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-Neural-Face-Manifolds-Simulation-Ready]] [[2026-12-06-SIGGRAPHAsia2026-RISE-SingleImage-Interactive-Scene-Recon]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842334
