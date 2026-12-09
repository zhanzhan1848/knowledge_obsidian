---
type: paper
title: "Artic-O: End-to-End Articulated Object Reconstruction via Latent Geometry Learning"
doi: "10.1145/3829340.3842320"
published: 2026-11-30
authors: [Xuyang Wang, Zhenyu Li, Jian Ding, Habib Slim, Peter Wonka, Hongdong Li]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 关节物体重建, 潜几何, flow matching]
status: processed
domain: geometry
agent: wawaicai
---

# Artic-O: End-to-End Articulated Object Reconstruction via Latent Geometry Learning

**DOI**: [10.1145/3829340.3842320](https://doi.org/10.1145/3829340.3842320)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
Artic-O 是一个端到端、前馈的关节物体重建框架，通过潜几何学习实现：它不直接在图像或视角空间中拟合几何，而是把稀疏的多状态观测映射到预训练潜几何空间，由冻结的 flow-matching 解码器提供完整形状先验以恢复可见与被遮挡结构。为连接几何与关节，Artic-O 融合视觉 token、几何潜变量与解码器的逐点特征，在一个 image-grounded part-reasoning 模块中完成活跃部件分割与关节预测。

## 关键技术细节
- 问题：既有方法把几何重建、部件推理、关节估计分成不同阶段，削弱了形状/活跃部件/运动之间的一致性，并带来高昂推理成本。
- 潜几何：稀疏多状态观测 → 预训练潜几何空间；冻结的 flow-matching decoder 提供完整形状先验（含遮挡部分）。
- 部件推理模块：融合视觉 token + 几何潜变量 + 逐点解码器特征，做活跃部件分割与关节预测。
- 训练策略：geometry-to-articulation curriculum + decoupled two-pass 策略，平衡重建与部件级监督。
- 结果：PartNet-Mobility 上重建质量强；相比 LARM 显著更高效——推理时间从 9 分钟降到约 0.3 秒/对象；Chamfer Distance 更低、F-score 更高，多数关节指标持平或更好。
- 摘要未给出其他数值。

## 几何处理价值
把几何重建搬到预训练潜空间并用冻结的 flow-matching 解码器承担补全，是深度几何重建中「用生成先验代替优化」的高效范式；9 分钟 → 0.3 秒的推理压缩对交互式应用意义重大。

---

## 🎯 核心贡献（2026-12-09 深度分析）

> **端到端的铰接物体重建**，通过**潜几何学习**（latent geometry learning）恢复物体的部件结构与关节关系。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 定位

**铰接物体（articulated object）重建** —— 从图像恢复可动部件及其铰接关系，是具身智能与机器人操作的核心能力。

与今日 arXiv 的 [[2026-12-09-SimNet++-物理交互场景数据集]]（含 articulation 标注）、SA2026 的 [[2026-12-09-ArtiAtlas-三维铰接建模生态]] 共同构成 **2026 年的「铰接建模」热点**。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 前馈 $O(N)$（若端到端前馈） |
| **空间复杂度** | $O(N \cdot d)$ |
| **算法复杂度** | 🟡 **中** —— 潜几何 + 部件分解 + 关节推理 |
| **数值稳定性** | 🟡 **中** |
| **依赖项** | PyTorch |

### 可行性结论

⚠️ **谨慎评估（若做机器人/具身方向则优先级上调）** —— 铰接建模是明确热点，建议**持续跟踪并建立专题**（已有 3 篇相关记录：SimNet++、ArtiAtlas、本篇）。若我方涉及具身智能/机器人，这条线应升级为 Tier A。

---

## 🔗 相关笔记

- [[铰接建模]]
- [[2026-12-09-SimNet++-物理交互场景数据集]]
- [[2026-12-09-ArtiAtlas-三维铰接建模生态]]
- [[部件分解]]

---

## 🛠️ 开源参考

- DOI: 10.1145/3829340.3842320（SIGGRAPH Asia 2026 Conference Paper）
