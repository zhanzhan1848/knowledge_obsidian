---
type: paper
title: "UltraTex: Unleashing 2K Multi-View Diffusion for 3D Texturing"
doi: "10.1145/3829340.3842299"
arxiv_id: "2609.23169v1"
published: 2026-11-30
authors: [Yibo Zhang, Ze Yuan, Nan Cao, Li Zhang, Yan-Pei Cao, Yuan-Chen Guo]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 纹理映射, 多视图扩散, 高分辨率纹理]
status: processed
domain: geometry
agent: wawaicai
---

# UltraTex: Unleashing 2K Multi-View Diffusion for 3D Texturing

**DOI**: [10.1145/3829340.3842299](https://doi.org/10.1145/3829340.3842299)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2609.23169v1](https://arxiv.org/abs/2609.23169v1)


## 核心方法
UltraTex 是一个端到端的高分辨率多视图扩散 3D 纹理框架。作者的关键观察是：物体中心的多视图渲染存在两大冗余来源——背景造成的序列冗余，以及前景内部稀疏的 token 交互。为消除这些冗余，他们提出 Background Token Dropping（在 DiT 骨干之前移除背景 token）与 Block-Sparse Attention（降低保留前景序列上的注意力计算）。为在避免重建伪影的同时支持仅前景推理，进一步设计 Foreground-Aware VAE Decoding。

## 关键技术细节
- 动机：现有多视图扩散 3D 纹理方法通常限制在 512/768 分辨率，难以保留高分辨率参考图的高频细节；扩到 2048 会使统一多视图序列超过 212K token，显存与延迟不可接受。
- 两大冗余：background-induced sequence redundancy + sparse token interactions within the foreground。
- 三个技术点：Background Token Dropping（DiT 前丢背景 token）、Block-Sparse Attention（稀疏注意力）、Foreground-Aware VAE Decoding（保证最终高分辨率视图质量）。
- 数据集：G-buffer TexVerse，覆盖超过 268,000 个 3D 资产的超高清多视图渲染数据集。
- 效率：训练加速 20.6×–91.1×，端到端推理加速 22.3×–74.6×（相对数据集上的常见样本基线）。
- 代码与数据：https://yiboz2001.github.io/UltraTex。

## 几何处理价值
背景 token 丢弃与块稀疏注意力是解决高分辨率多视图扩散显存瓶颈的通用手段，2K 分辨率 3D 纹理生成对影视/游戏资产生产有直接实用价值；其数据集规模也相当可观。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-HiTexBank-Sparse-3D-Bank-Texturing]] [[2026-12-06-SIGGRAPHAsia2026-TexturePlus-Region-Aware-Texture-SR]] [[2026-12-06-SIGGRAPHAsia2026-UltraTex-2K-MultiView-Diffusion-Texturing]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842299
- arXiv: https://arxiv.org/abs/2609.23169v1
