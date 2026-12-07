---
type: paper
title: "Make-It-Poseable: Feed-forward Latent Posing Model for 3D Characters"
doi: "10.1145/3829340.3842211"
arxiv_id: "2512.16767"
published: 2026-11-30
authors: [Zhi-Yang Guo, Ori Zhang, Jax Xiang, Alan Zhao, Zhen-Xun Yuan, Weng Zhou]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 角色动画, 蒙皮, 潜空间变形]
status: processed
domain: geometry
agent: wawaicai
---

# Make-It-Poseable: Feed-forward Latent Posing Model for 3D Characters

**DOI**: [10.1145/3829340.3842211](https://doi.org/10.1145/3829340.3842211)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2512.16767](https://arxiv.org/abs/2512.16767)


## 核心方法
Make-It-Poseable 把 3D 角色的摆姿问题重述为「无蒙皮的潜空间变换」问题，从而摆脱固定网格连通性与错误蒙皮权重的束缚。框架直接在紧凑的潜表示上操作以重建目标姿态的角色，包含三部分：用于形状操作的 latent posing transformer、用于细粒度控制的稠密姿态表示，以及一个经二分匹配潜损失（bipartite-matched latent loss）优化的自适应补全模块以稳健处理拓扑变化。方法还在定性测试中展示了向四足动物等多样形态的泛化能力，并支持部件替换与精修等 3D 创作应用。

## 关键技术细节
- 动机：传统 auto-rigging 与姿态条件生成模型存在蒙皮权重不准、网格拓扑固定、姿态贴合差的问题；AI 生成资产常有结构缺陷与融合几何。
- 核心思想：解耦形状变形与固定网格连通性的约束，在潜空间完成重建。
- 三个模块：latent posing transformer（形状操作）+ dense pose representation（细粒度控制）+ adaptive completion module（用 bipartite-matched latent loss 训练，处理拓扑变化）。
- 泛化：支持四足动物等多样形态。
- 结果：摆姿质量显著优于既有基线；摘要未给出具体数值。

## 几何处理价值
把角色摆姿从「蒙皮 + 固定拓扑」迁移到「潜空间变换 + 自适应补全」，是几何深度学习中处理拓扑变化的可复用思路，对 AI 生成资产的 rigged 化与变形编辑尤其有价值。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-Rotation-Equivariant-Neural-Jacobian-Fields]] [[2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation]] [[2026-12-06-SIGGRAPHAsia2026-MegaParts-Part-Aware-Generation-300-Parts]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842211
- arXiv: https://arxiv.org/abs/2512.16767
