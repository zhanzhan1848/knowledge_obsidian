---
type: paper
title: "SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement"
arxiv_id: "2612.05199"
published: 2026-12-03
authors: [Hanze Jia, Chunshi Wang, Ziao Liu, Feiyuan Qu, Tan Tang, Dazhen Deng]
source: arXiv
category: cs.GR
tags: [几何处理, 碎片拼装, 形状装配, 生成模型, 强化学习]
status: processed
domain: geometry
agent: wawaicai
---

# SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

**arXiv**: [2612.05199](https://arxiv.org/abs/2612.05199)  
**会议/期刊**: 摘要未给出

## 核心方法
SARe++ 面向真实世界的 3D 碎片拼装（fragment reassembly）任务，指出既有生成方法过度依赖几何（geometry-centric），未能充分利用碎片表面的纹理线索，且局部去噪/流匹配（flow-matching）训练目标与最终装配质量之间存在错配。为解决大规模带纹理碎片数据缺失问题，作者构建了**保几何的纹理增强流水线**：在保持原始几何、位姿（poses）与结构标注不变的前提下为碎片表面添加外观信息。在此基础上提出 **SARe-Tex**——一种查询对齐（query-aligned）的几何-纹理条件机制，在相同的表面查询点位置提取并融合几何 token 与纹理 token，使外观线索可以直接条件化一个基于查询点的 rectified-flow 生成器。最后提出 **RRF（Reassembly Reinforcement Fine-Tuning）**：一种前向过程强化策略，对完整候选装配体进行打分，并用装配级奖励（assembly-level rewards）来更新基于流的拼装生成器。

## 关键技术细节
- **保几何纹理增强**：在添加表面外观的同时严格保留原始几何、位姿与结构标注，是构造训练数据的关键约束。
- **SARe-Tex 查询对齐融合**：几何 token 与纹理 token 在**同一组表面查询位置**上提取并融合，使纹理证据在查询点上与几何证据一一对应，避免了特征空间错配。
- **Query-point rectified-flow 生成器**：生成过程以表面查询点为参数化载体，天然输出与查询网格对齐的表面。
- **RRF 前向过程强化**：奖励施加在**完整候选装配体**（而非局部扩散步）上，属于输出端反馈；摘要未给出奖励函数的具体形式。
- **实验结论**：SARe-Tex 在增强数据集与原生纹理数据集上均优于纯几何基线与多模态基线；RRF 能进一步提升多个基于流的拼装骨干网络；完整模型在各拼装设定下取得最佳整体性能。摘要未给出具体数值。

## 几何处理价值
碎片拼装是几何处理中"从部件到整体"的经典问题，涉及片段的对齐、位姿求解与结构一致性检验。SARe++ 的贡献在于把**纹理/外观线索纳入几何装配的条件**，并把"装配质量"作为可优化目标直接反馈到生成模型，这为 CAD 零件复原、考古文物拼合、碎裂物体修复等场景提供了可迁移的思路。保几何增强流水线本身也是一种可直接复用的几何-外观配对数据构造手段。

## 相关笔记
[[2026-12-05-Complete3D-Unified-Reconstruction-Completion]] [[2026-11-23-BRepA-Graph-Based-BRep-Pretraining-CAD]] [[2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement]]

## 链接
- arXiv: https://arxiv.org/abs/2612.05199
