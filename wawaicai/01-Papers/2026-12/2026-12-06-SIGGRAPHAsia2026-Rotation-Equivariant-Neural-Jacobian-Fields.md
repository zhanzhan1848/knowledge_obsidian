---
type: paper
title: "Rotation-Equivariant Neural Jacobian Fields for Generalizable 3D Mesh Deformations"
doi: "10.1145/3829340.3842184"
published: 2026-11-30
authors: [Lukas Uzolas, Ruben Wiersma, O. Sorkine-Hornung, P. Kellnhofer]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 网格变形, 等变性, 神经场, 姿态迁移]
status: processed
domain: geometry
agent: wawaicai
---

# Rotation-Equivariant Neural Jacobian Fields for Generalizable 3D Mesh Deformations

**DOI**: [10.1145/3829340.3842184](https://doi.org/10.1145/3829340.3842184)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
本文针对 Neural Jacobian Fields 的一个根本局限——学到的 Jacobian 对源网格的环境空间旋转不等变——提出 Re-NJF，把 Jacobian 表示在与三角形面法向对齐的局部坐标系中。作者分析指出这种旋转依赖源自公式本身，无法仅靠使用旋转不变特征来弥补。切平面坐标系在 2D 图像基础模型蒸馏得到的语义表面特征的梯度空间中端到端学习，使得框架既能跨 SO(3) 变换泛化，也能泛化到输入的非刚性变换与大幅形状变化（例如狗到人）。

## 关键技术细节
- 问题：原版及后续工作的 NJF 学到的 Jacobian 对源网格的环境空间旋转不等变，阻碍了对错位或形状迥异的输入的泛化。
- 理论分析：旋转依赖源于表述本身，仅靠旋转不变特征无法解决。
- 方法：Re-NJF 用对齐于面法向的局部切平面坐标系表示 Jacobian；切平面框架在语义表面特征的梯度空间中端到端学习。
- 语义特征来源：从 2D 图像基础模型蒸馏得到。
- 泛化能力：对 SO(3) 旋转、大幅几何变化、非刚性输入变换（如狗→人）均稳健。
- 结果：在人类与动物姿态变形数据集上，在对齐数据域保持竞争力，在需要跨旋转/跨形状泛化的任务上显著更优。
- 代码：https://graphics.tudelft.nl/Re-NJF。
- 摘要未给出具体数值。

## 几何处理价值
「用面法向对齐的切平面坐标 + 从 2D 基础模型蒸馏的语义梯度学习切向框架」是提升神经变形场泛化性的关键技术配方，对需要跨姿态/跨类别迁移的网格变形方法有普遍借鉴意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-MakeItPoseable-Latent-Posing-Characters]] [[2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation]] [[2026-12-06-SIGGRAPHAsia2026-SDF-Avatar-Animating-Generative-SDF-Grids]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842184
