---
type: paper
title: "Texture++: Elevating 3D Asset Texture Resolution with a Region-Aware Diffusion Model"
doi: "10.1145/3829340.3842285"
published: 2026-11-30
authors: [Shuaiwei Wang, Shi Li, Jieting Xu, Yuchi Huo, Qi Wang, Wenting Zheng]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 纹理超分, UV空间, 扩散模型]
status: processed
domain: geometry
agent: wawaicai
---

# Texture++: Elevating 3D Asset Texture Resolution with a Region-Aware Diffusion Model

**DOI**: [10.1145/3829340.3842285](https://doi.org/10.1145/3829340.3842285)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
Texture++ 针对当前超分模型忽略纹理图、只关注自然图像的问题，把 UV 空间的纹理超分重述为「跨多个渲染视图执行超分并合并输出」。为在视图空间获得更完整连续的纹理，作者提出自适应视图选择策略，把分散在 UV 纹理片上的纹理整合起来；同时引入基于四叉树（quadtree）的纹理区域组织方法来合并来自不同视点的超分纹理，并提供掩膜区分需要改进的区域；最后设计基于扩散的超分模型，对指定掩膜区域提升分辨率并与周围区域无缝衔接。

## 关键技术细节
- 动机：大量 3D 资产因纹理分辨率过低被弃用；现有超分模型面向自然图像，未利用纹理图的结构。
- 任务重述：UV 空间超分 → 多视图超分 + 合并。
- 三个技术组件：adaptive view selection（整合分散在 UV 片上的纹理）、quadtree-based texture region organization（合并不同视角结果 + 输出待改进区域掩膜）、diffusion-based super-resolution model（对掩膜区域提升并与周边无缝融合）。
- 结果：相比既有方法纹理细节与连贯性显著提升。
- 代码与数据：https://cynic0622.github.io/Texture-pp/。
- 摘要未给出具体数值。

## 几何处理价值
把 UV 纹理超分转化为多视图渲染空间的补全问题，并用四叉树组织待修复区域，是几何/纹理双侧协同的实用做法，对纹理资产修复与重贴图流程有明确工程价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-HiTexBank-Sparse-3D-Bank-Texturing]] [[2026-12-06-SIGGRAPHAsia2026-TexSpot-Spatially-Uniform-Point-Texture]] [[2026-12-04-SIGGRAPHAsia2026-OmniFabric-UV-Space-Texture-Synthesis]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842285
