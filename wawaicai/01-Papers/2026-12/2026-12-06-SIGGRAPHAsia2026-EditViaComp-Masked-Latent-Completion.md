---
type: paper
title: "EditViaComp: Pair-Free 3D Editing via Masked Latent Completion"
doi: "10.1145/3829340.3842225"
published: 2026-11-30
authors: [Hui-Min Zhang, Jia-Hao Chang, Lu-Yue Shi, Xi-He Yang, Hong-Sheng Li, Zhong-Jin Luo]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 3D编辑, 结构化潜空间, flow matching]
status: processed
domain: geometry
agent: wawaicai
---

# EditViaComp: Pair-Free 3D Editing via Masked Latent Completion

**DOI**: [10.1145/3829340.3842225](https://doi.org/10.1145/3829340.3842225)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
EditViaComp 将 3D 编辑重述为结构化 3D 潜空间中的条件补全（conditional completion）：用户指定的编辑区域从源潜变量中被移除，只在编辑图像引导下补全缺失区域，未编辑部分则作为空间先验被显式保留。由于训练样本可以是任意完整 3D 资产加随机掩膜，这使得无配对训练（pair-free training）成为可能。方法建立在 TRELLIS 的两阶段结构化潜表示之上：先补全稀疏几何结构（Stage I），再在所得几何上补全外观特征（Stage II）。

## 关键技术细节
- 训练/推理共享同一「补全」接口，显著缩小 train-inference gap。
- 技术发现：masked latent flow matching 存在信息泄漏问题——均匀的 velocity-matching 损失忽略了编辑区与保持区的非对称性。
- 解决方案：changed-mask loss 按每个 cell 的保持比例对重建误差重加权；另加 mask prediction head 提供显式的边界感知监督。
- 在野外 3D 资产上评测，保持度、条件对齐与整体质量均优于既有方法。
- 摘要未给出具体指标数值。

## 几何处理价值
把「编辑」表述为「掩膜补全」一举解决了配对数据稀缺问题，是几何编辑领域训练范式上的重要简化；changed-mask loss 对掩膜区域与保持区域做非对称加权这一细节，对任何 masked diffusion 类结构化潜空间任务都通用。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-H3D-Ctrl3D-Semantic-Part-Transformation]] [[2026-12-06-SIGGRAPHAsia2026-Learning-3D-Editing-Prior-Distillation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842225
