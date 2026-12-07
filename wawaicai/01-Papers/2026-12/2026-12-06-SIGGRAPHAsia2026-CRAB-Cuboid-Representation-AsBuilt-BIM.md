---
type: paper
title: "CRAB: Cuboid-based Representation for As-built BIM from Point Clouds"
doi: "10.1145/3829340.3842245"
arxiv_id: "2610.29257"
published: 2026-11-30
authors: [Hao-Ran Xiong, Jing Wang, Shan-Shan Pan, Zihao Yan, Ming-Lun Gong, Hui Huang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 点云, BIM, CAD, 参数化建模]
status: processed
domain: geometry
agent: wawaicai
---

# CRAB: Cuboid-based Representation for As-built BIM from Point Clouds

**DOI**: [10.1145/3829340.3842245](https://doi.org/10.1145/3829340.3842245)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2610.29257](https://arxiv.org/abs/2610.29257)


## 核心方法
CRAB 提出一个 BIM-ready 的 cuboid 表示用于从点云重建竣工 BIM：把墙、门、窗、梁、柱编码为紧凑的建筑 cuboid，并附带 IFC 兼容的语义与参数。框架包含 ProposalNet（预测粗略构件 cuboid）与 AssemblyNet（关系感知的 Flow Matching 模型，负责细化几何、预测结构关系，并支持自动结构纠错与人工引导编辑）。针对 cuboid 级监督稀缺的问题，作者扩展了 Structured3D 的部件级 cuboid 标注并构建了 cuboid 基的程序化场景。

## 关键技术细节
- 表示目标：语义、体积化、参数化且可编辑的建筑构件，超越 2D 平面布局或平面抽象。
- 问题：既有 scan-to-BIM 管线依赖手工规则、启发式优化或人工修正；学习类方法难以恢复墙厚、开口几何与构件级 BIM 结构。
- 两阶段：ProposalNet（粗 cuboid）+ AssemblyNet（Flow Matching 细化几何 + 结构关系预测 + 自动纠错/人工引导编辑）。
- 监督：扩展 Structured3D 增加部件级 cuboid 标注，并构建 cuboid 基程序化场景。
- 结果：构件完整度、几何精度与泛化性均优于平面图与基于平面的方案；内墙厚度估计平均误差 2.80 cm，79.50% 的匹配墙体误差在 3 cm 以内。
- 项目页：https://vcc.tech/research/2026/CRAB。

## 几何处理价值
cuboid 是介于 B-Rep 与纯平面之间的中间表示：既有 IFC 语义与参数，又能被生成模型学习。CRAB 把「结构化建筑构件 + 关系推理」结合的做法，对参数化实体建模、场景理解与 CAD 生成都有参考价值。

## 相关笔记
[[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]] [[2026-12-06-SIGGRAPHAsia2026-PART-Part-Assembly-Retrieval-Transformers]] [[2026-12-06-SIGGRAPHAsia2026-CADKnitter-Compositional-CAD-Generation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842245
- arXiv: https://arxiv.org/abs/2610.29257
