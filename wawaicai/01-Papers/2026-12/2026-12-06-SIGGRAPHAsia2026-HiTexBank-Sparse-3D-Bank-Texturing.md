---
type: paper
title: "HiTexBank: High-Resolution Texturing with Sparse 3D Spatial Banks"
doi: "10.1145/3829340.3842369"
published: 2026-11-30
authors: [Cong-Pei Qiu, Xi-Bin Song, Sen-Bo Wang, Yi-Fu Wang, Fei Yu, Wei Ke]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 纹理映射, 扩散模型, 多视图]
status: processed
domain: geometry
agent: wawaicai
---

# HiTexBank: High-Resolution Texturing with Sparse 3D Spatial Banks

**DOI**: [10.1145/3829340.3842369](https://doi.org/10.1145/3829340.3842369)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
HiTexBank 针对高分辨率 3D 纹理生成中「多视图与分块处于异质去噪状态」导致的表面结构/纹理不一致，提出局部-全局去噪框架配以 Sparse 3D Spatial Bank Attention。全局视图提供物体级上下文与身份，高分辨率局部块处理表面级细节；框架不使用稠密的跨视图注意力，而是把可见 token 按其 3D 表面位置索引进稀疏 key/value bank，使视图与块通过「表面索引的通信接口」共享外观信息。该设计不引入额外的可学习网络，并支持灵活的视图数量、相机布局与块分辨率。

## 关键技术细节
- 现有管线：以 mesh 几何为条件用 2D 扩散生成多视图图像再投影到纹理图；质量受生成视图的分辨率、覆盖度与对齐影响。
- 直接提高分辨率会带来视图与局部块状态异质、去噪不一致的问题。
- 机制：Sparse 3D Spatial Bank Attention —— 按 3D 表面位置索引可见 token 到稀疏 KV bank，实现表面索引通信。
- 无额外可学习网络参数；支持灵活视图数、相机布局与块分辨率。
- 规模：测试时可扩展到 64 个视图，或独立扩展到 3K 级别的分块观测。
- 摘要未给出具体质量数值。

## 几何处理价值
「按 3D 表面位置索引 KV」是在多视图/分块扩散中解决跨视图一致性的一种干净机制，可迁移到任何需要在 3D 表面上做注意力通信的生成管线，对纹理映射与几何条件生成都具有普遍价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-TexturePlus-Region-Aware-Texture-SR]] [[2026-12-06-SIGGRAPHAsia2026-UltraTex-2K-MultiView-Diffusion-Texturing]] [[2026-12-04-SIGGRAPHAsia2026-OmniFabric-UV-Space-Texture-Synthesis]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842369
