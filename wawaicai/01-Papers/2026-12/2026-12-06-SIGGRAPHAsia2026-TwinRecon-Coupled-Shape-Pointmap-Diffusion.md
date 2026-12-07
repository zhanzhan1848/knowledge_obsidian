---
type: paper
title: "TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion"
doi: "10.1145/3829340.3842183"
published: 2026-11-30
authors: [Ji-Jian Zhao, Jia-Hao Chang, Yu-Shuang Wu, Xian-Zu Wu, Yan-Pei Cao, Zi-Xin Zou]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 稀疏视图重建, 生成模型, 位姿恢复]
status: processed
domain: geometry
agent: wawaicai
---

# TwinRecon: Unposed Generative Reconstruction via Coupled Shape-Pointmap Diffusion

**DOI**: [10.1145/3829340.3842183](https://doi.org/10.1145/3829340.3842183)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
TwinRecon 把稀疏、无位姿多视图的 3D 重建重述为「3D 规范几何 + 稠密像素对齐 pointmap」的联合扩散。核心动机是：相机位姿恢复必须严格锚定到可见像素，而未观测区域的补全依赖全局生成先验；既有混合管线把稠密 2D-3D 对应当作解耦的静态条件，导致内在的坐标不一致。TwinRecon 用带共享 self-attention 与模态特定条件的双分支 Diffusion Transformer (DiT)，在整个去噪过程中两分支相互精化：pointmap 把几何严格锚定到局部像素级证据，3D 几何先验提供结构连贯性并强制跨视角一致性。

## 关键技术细节
- 双分支 DiT：共享 self-attention + 模态特定条件（modality-specific conditioning）。
- 相互精化机制：pointmap → 几何的像素级锚定；3D 几何先验 → 结构连贯与跨视角一致性。
- 位姿恢复：通过标准 PnP 优化直接得到鲁棒的相机位姿。
- 下游：生成的 pointmap 可作为鲁棒原语，支持纹理烘焙（texture baking）与实例级场景合成。
- 评测：OmniObject3D 与 Dora-bench 上几何保真度与位姿精度均达到新的 SOTA。
- 摘要未给出具体数值。

## 几何处理价值
把「点图 + 规范几何」联合去噪而非作为静态条件拼接，是稀疏无位姿重建中解决坐标不一致的通用做法；产出的 pointmap 还可复用为纹理烘焙与场景合成的基础原语，工程价值明确。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-XCAMReg-CrossPose-Camera-Registration]] [[2026-12-05-Complete3D-Unified-Reconstruction-Completion]] [[2026-12-06-SIGGRAPHAsia2026-TwinRecon-Coupled-Shape-Pointmap-Diffusion]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842183
