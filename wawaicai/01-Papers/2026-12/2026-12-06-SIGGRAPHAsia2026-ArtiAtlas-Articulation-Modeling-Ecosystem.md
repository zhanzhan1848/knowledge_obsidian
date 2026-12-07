---
type: paper
title: "ArtiAtlas: A Holistic Ecosystem for Diverse 3D Articulation Modeling"
doi: "10.1145/3829340.3842377"
published: 2026-11-30
authors: [Jun-Zhe Lu, Jing Lin, Ziang Cao, Hao-Qian Wang, Zi-Wei Liu, Jian-Feng Zhang]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 关节物体, 数据集, 运动学]
status: processed
domain: geometry
agent: wawaicai
---

# ArtiAtlas: A Holistic Ecosystem for Diverse 3D Articulation Modeling

**DOI**: [10.1145/3829340.3842377](https://doi.org/10.1145/3829340.3842377)
**会议**: SIGGRAPH Asia 2026 Conference Papers

## 核心方法
ArtiAtlas 是一套面向 3D 铰接（articulation）建模的整体生态，包含三部分互补贡献：ArtiAtlas 数据集（14,556 个跨 173 个类别的标注关节物体，通过可扩展的人机协同流程完成语义部件合并与运动学标注）；ArtiBench 统一评测套件（结合分布内划分与图像条件的野外集合，并引入与人类偏好高度一致的校准 VLM 指标）；Artisan 部件感知的铰接模型（采用集合预测查询接口、mask-aware 双向解码与几何锚定的轴向监督，从原始网格端到端直接预测可变数量的连杆集合）。

## 关键技术细节
- 数据集：14,556 个标注关节物体 / 173 类；公开子集 10,005 个物体。
- 评测：在严格的 per-joint 成功判据下，所有被测基线在 ArtiAtlas 上均低于 10%；Artisan 提升至 30%，并在野外 VLM 分数上明显领先。
- 作者明确承认：包括本文方法在内，均未接近可靠的细粒度运动学预测。
- 模型接口：set-prediction query interface，可变基数输出（无需预先指定连杆数量）。
- 训练：端到端从 raw mesh 预测 link set，监督包含 geometry-anchored axis supervision。
- 摘要未给出更细的 per-category 数值。

## 几何处理价值
关节建模方向的「数据集 + 基准 + 模型」三件套是当前几何驱动建模最缺资源的一环，其公开的 10K 级带运动学标注数据与严格评测协议可直接作为部件级运动学回归的训练/验证基准。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-PAct-Part-Decomposed-Articulated-Object]] [[2026-12-06-SIGGRAPHAsia2026-ArticO-Articulated-Recon-Latent-Geometry]] [[2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842377
