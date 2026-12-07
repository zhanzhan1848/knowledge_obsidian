---
type: paper
title: "TexSpot: 3D Texture Enhancement with Spatially-uniform Point Latent Representation"
doi: "10.1145/3829340.3842181"
published: 2026-11-30
authors: [Ziteng Lu, Yushuang Wu, Chongjie Ye, Yuda Qiu, Jing Shao, Xiaoyang Guo]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 纹理表示, 扩散模型, 点云纹理]
status: processed
domain: geometry
agent: wawaicai
---

# TexSpot: 3D Texture Enhancement with Spatially-uniform Point Latent Representation

**DOI**: [10.1145/3829340.3842181](https://doi.org/10.1145/3829340.3842181)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
TexSpot 提出一个新的 3D 纹理表示 Texlet，融合基于点的 3D 纹理的几何表达力与 UV 纹理图的紧凑性：局部纹理 patch 先由 2D 编码器编码，再由 3D 编码器聚合并引入全局形状上下文，形成 Texlet 潜向量；级联的 3D-to-2D 解码器从学到的 Texlet 空间重建高质量纹理 patch。基于该表示，作者训练一个以 Texlet 为条件的 diffusion transformer，用于精化粗糙或不完美的 3D 纹理——恢复锐利细节、抑制伪影、缓解接缝不一致。

## 关键技术细节
- 现有表示的缺陷：UV map 在展开时会有失真与不连续；基于点的方法把纹理保真度与几何密度紧耦合，限制了高效的高分辨率纹理学习。
- Texlet 表示：2D encoder 编码局部纹理 patch → 3D encoder 聚合全局形状上下文 → Texlet 潜向量。
- 解码：cascaded 3D-to-2D decoder 重建高质量纹理 patch。
- 生成：conditioned diffusion transformer 在 Texlet 空间做纹理增强（锐化细节、抑制伪影、缓解接缝不一致）。
- 结果：在纹理保真度、一致性与鲁棒性上优于既有 SOTA 3D 纹理生成/增强方法。
- 摘要未给出具体数值。

## 几何处理价值
Texlet 是一种折中表示：既有 3D 位置感（无 UV 接缝与失真）又保持紧凑性。它解决了「UV 失真 vs 点集密度耦合」这一长期权衡，对纹理表示与 3D 纹理生成/增强的架构设计有普遍参考价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-HiTexBank-Sparse-3D-Bank-Texturing]] [[2026-12-06-SIGGRAPHAsia2026-GLOSS-Self-Similarity-Texture-Fill]] [[2026-12-06-SIGGRAPHAsia2026-TexturePlus-Region-Aware-Texture-SR]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842181
