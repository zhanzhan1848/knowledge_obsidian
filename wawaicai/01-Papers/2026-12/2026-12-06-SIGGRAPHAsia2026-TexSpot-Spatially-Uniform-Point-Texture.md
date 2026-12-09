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

---

## 🎯 核心贡献（2026-12-09 深度分析）

> 用**空间均匀的点潜表示（spatially-uniform point latent representation）**增强 3D 纹理 —— 通过保证潜表示在空间上的均匀采样，改善纹理的高频细节与一致性。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 核心思想

**空间均匀采样**是提升 3D 纹理质量的关键：非均匀采样会导致某些区域潜表示不足（细节丢失）、另一些区域过度采样（浪费且易产生伪影）。

这与今日 arXiv 的 [[2026-12-09-RoadSplat-路面高斯重建]] 的「**规则参考网格锚定基元**」是**同一类归纳偏置** —— 用**规则的结构化采样**约束表达，从而提升几何/外观稳定性。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 潜表示查询 $O(1)$（哈希）+ 扩散推理 $O(S \cdot N)$ |
| **空间复杂度** | $O(N \cdot d)$ 潜特征 |
| **算法复杂度** | 🟡 **中** |
| **数值稳定性** | 🟢 **好** |
| **依赖项** | PyTorch、Instant-NGP 式哈希编码、2D 扩散模型 |

### 可行性结论

⚠️ **谨慎评估（纹理方向，属生菜范畴）** —— 但「**空间均匀采样**」的原则可直接用于我们的纹理烘焙与细节表示设计。建议移交生菜方向，自身仅记录原则。

---

## 🔗 相关笔记

- [[3D纹理]]
- [[Instant-NGP-哈希编码]]
- [[2026-12-09-RoadSplat-路面高斯重建]]

---

## 🛠️ 开源参考

- DOI: 10.1145/3829340.3842181（SIGGRAPH Asia 2026 Conference Paper）
