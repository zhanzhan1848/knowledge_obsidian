---
type: paper
title: "SAM3D-Part: Interactive Part Selection and Generation from 3D Objects"
doi: "10.1145/3829340.3842187"
published: 2026-11-30
authors: [Jiahao Chang, Dong Du, Wanhu Sun, Yujian Zheng, Chuanyu Pan, Bowen Zhao]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 部件级生成, 点云对应, 选择性生成]
status: processed
domain: geometry
agent: wawaicai
---

# SAM3D-Part: Interactive Part Selection and Generation from 3D Objects

**DOI**: [10.1145/3829340.3842187](https://doi.org/10.1145/3829340.3842187)
**会议**: SIGGRAPH Asia 2026 Conference Papers


## 核心方法
SAM3D-Part 面向「只生成用户需要的少数几个部件」这一实际工作流，提出从输入 3D 网格按提示（part prompt）选择性生成部件的框架。它先把源几何编码为紧凑的网格特征，并通过逐像素通道融合与渲染图像、选择性掩膜、点图观测对齐；融合后的表示作为前馈生成模型的条件，仅生成被查询的部件并补全为完整网格。为把生成的部件放回源坐标系，模型预测稠密的逐体素对应关系，并从分布式的空间证据（而非单一全局位姿码）估计部件变换。

## 关键技术细节
- 问题：现有 3D 生成方法无论用户意图都生成全部部件；可提示 3D 分割方法只输出局部表面而非可复用的完整网格；图像条件的部件生成器难以保留隐藏几何与准确位置。
- 条件构造：源网格几何编码 + 渲染图像 + 选择性掩膜 + 点图观测，逐像素通道融合。
- 放置：稠密逐体素对应 + 分布式空间证据估计变换（而非单一全局 pose code）。
- 多部件顺序查询：已生成部件存入 part cache，作为上下文约束复用，减少独立请求部件之间的冲突。
- 结果：源对齐、条件成本与选择性生成一致性均提升，达到 state-of-the-art。
- 摘要未给出具体数值。

## 几何处理价值
部件级生成中的两个关键工程点——用稠密对应而非全局位姿码做放置、用 part cache 复用上下文抑制部件冲突——对任何多部件几何生成/编辑系统都直接可用。

## 相关笔记
[[2026-12-06-SIGGRAPHAsia2026-MegaParts-Part-Aware-Generation-300-Parts]] [[2026-12-06-SIGGRAPHAsia2026-PART-Part-Assembly-Retrieval-Transformers]] [[2026-12-06-SIGGRAPHAsia2026-SAM3D-Part-Interactive-Part-Generation]]

## 链接
- DOI: https://doi.org/10.1145/3829340.3842187
