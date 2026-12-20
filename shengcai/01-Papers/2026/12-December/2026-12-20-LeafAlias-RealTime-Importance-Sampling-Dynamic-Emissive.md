---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, real-time-rendering, importance-sampling, emissive-texture, video-based-lighting, lightspeed]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.25379
---

# LeafAlias: Real-time Importance Sampling of Dynamic Emissive Textures for Video-based Lighting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LeafAlias: real-time importance sampling of dynamic emissive textures for video-based lighting |
| **作者** | — (arXiv, cs.GR, 2026-12-15) |
| **发表** | arXiv 2026-12-15 (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.25379) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.25379 |

---

## 核心贡献

> 面向**基于视频的照明（video-based lighting, VBL）**场景中的**动态自发光纹理**，提出实时重要性采样方法 **LeafAlias**——在动态发光面光源上高效采样，解决 VBL 中发光纹理（emissive texture）采样效率低、噪点大的核心瓶颈。

1. **动态自发光纹理的采样分解**：将"随时间变化的纹理 × 空间分布"这一联合采样问题分解为可实时处理的结构。
2. **实时性**：面向 real-time 渲染的采样方案，避免为动态纹理重建昂贵的加速结构。
3. **服务 VBL 管线**：直接针对基于视频的照明（HDRI 视频 / 发光面光源）这一现代渲染常用光源形式。

---

## 技术方案

### 核心思想

VBL（用视频作为光源）在电影/游戏/实时预览中越来越常见。发光面光源的辐射亮度随**纹理**和**几何**双重变化，其中纹理逐帧变化。若把整块发光面当作均匀光源采样，会在高对比纹理（明亮窗口 vs 暗部）处产生严重噪点；若重建动态加速结构则实时性不可行。

LeafAlias 的思路是利用"叶节点式（Leaf）"的分层采样结构，把动态纹理采样做成轻量级操作。

### 关键技术

| 技术 | 说明 |
|------|------|
| 分层/叶节点采样结构 | 树状结构末端为可直接采样的"叶"，避免全量纹理驻留 |
| 动态纹理采样分解 | 分离纹理内容与几何分布的贡献，各自独立处理 |
| 实时重要性采样 | 采样开销可控，无需为每帧重建加速结构 |
| 发光面光源 (area light) 积分 | 支持带纹理的矩形/多边形发光面 |
| VBL 集成 | 直接嵌入 video-based lighting 管线 |

---

## 公式

```math
带纹理的矩形面光源采样（基于重要性采样）：
$$
p(\xi) = \frac{L_e(\mathbf{x}_{\xi})\,\cos\theta}{A \int_A L_e(\mathbf{x})\cos\theta\, dA},
\qquad \mathbf{x}_{\xi} = \mathbf{o} + \xi_1\,\mathbf{u} + \xi_2\,\mathbf{v}
$$

分层叶节点（Leaf）采样：把发光面按层次划分为叶，每个叶缓存该区域纹理的统计量
$$
\bar{L}_e^{\text{leaf}} = \frac{1}{|\text{leaf}|}\int_{\text{leaf}} L_e(\mathbf{x})\, dA
$$
动态更新时仅刷新受影响的叶，从而保持实时。
```

---

## 实验结论

- **数据集**: 动态自发光纹理的 video-based lighting 场景
- **基线**: 均匀面光源采样 / 现有 VBL 重要性采样方法
- **结果**: 显著降低采样方差与噪点；实时级性能

---

## 局限性

- 叶节点统计量在纹理高频变化区域可能失配，导致局部欠采样
- 需要假设纹理的时空局部性
- 摘要信息有限，具体加速结构与实测数据需查阅原文

---

## 相关工作

- [[2026-12-17-LeafAlias-RealTime-Importance-Sampling-Dynamic-Emissive-Textures]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-12-18-LUMEN-Geometry-Guided-Diffusion-HDR-Illumination]]
- [[2026-06-16_Real-Time-GI-Dynamic-3D-Gaussian-Scenes]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 面向实时（每帧更新叶统计量），采样方差显著低于均匀采样
- **适用场景**: 实时预览中的视频照明（虚拟拍摄、LED 墙预览）；含自发光屏幕的实时场景（UI/广告牌/电视墙）；动态 emissive texture 采样
