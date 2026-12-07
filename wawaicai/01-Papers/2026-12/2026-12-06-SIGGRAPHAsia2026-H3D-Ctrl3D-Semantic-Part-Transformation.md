---
type: paper
title: "Feedforward 3D Editing Learns from Semantic-Part Transformation"
doi: "10.1145/3829340.3842270"
published: 2026-11-30
authors: [Jiawei Weng, Saining Zhang, Zhenxin Diao, Peishuo Li, Henghaofan Zhang, Junhao Chen]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 3D编辑, 部件级监督, 生成模型]
status: processed
domain: geometry
agent: wawaicai
---

# Feedforward 3D Editing Learns from Semantic-Part Transformation

**DOI**: [10.1145/3829340.3842270](https://doi.org/10.1145/3829340.3842270)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
本文提出一个新的视角：可扩展的前馈 3D 编辑应当从语义部件变换中学习。据此构建 H3D 数据集——超过 100K 对一致的编辑前后配对，覆盖七种编辑类型；其管线把编辑直接落到语义 3D 部件上，而不是把物体当作无结构形状。在此基础上提出 Ctrl-3D 前馈 3D 编辑网络，向预训练 3D 生成先验注入 source-aware 潜变量控制，并引入 mask-aware velocity preservation 与 render-space consistency 监督以同时提升编辑保真度与源保持，推理时不需要 3D 编辑掩膜。

## 关键技术细节
- 数据集：H3D，100K+ 一致的 before/after 编辑配对，七种编辑类型，基于语义 3D 部件构建。
- 问题诊断：现有 3D 编辑数据集依赖独立生成的资产、图像介导重建或狭窄的编辑分类，导致定位不准、保持不足、编辑边界模糊、语义一致性弱。
- 网络：Ctrl-3D 把 source-aware latent control 注入预训练 3D 生成先验。
- 损失：mask-aware velocity preservation + render-space consistency supervision，兼顾编辑保真与源保持。
- 推理无需 3D edit mask；实验在几何编辑与外观编辑基准上均达到 state-of-the-art。
- 摘要未给出具体数值。

## 几何处理价值
「用语义部件变换提供编辑监督」是几何编辑数据构造上的关键设计：相比整形状配对，部件级变换能天然保证编辑局部性与结构连贯，对几何编辑数据集的构建范式有普遍借鉴意义。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-EditViaComp-Masked-Latent-Completion]] [[2026-12-06-SIGGRAPHAsia2026-Learning-3D-Editing-Prior-Distillation]] [[2026-12-06-SIGGRAPHAsia2026-SAM3D-Part-Interactive-Part-Generation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842270
