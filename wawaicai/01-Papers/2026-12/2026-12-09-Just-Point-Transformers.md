---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 点云Transformer, 扁平架构, 轴向旋转编码, Z序序列化]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.11389
---

# Just Point Transformers

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Just Point Transformers |
| **作者** | Wang, Peng-Shuai |
| **发表** | arXiv:2612.11389v1 2026/12/07 |
| **分类** | Computer Vision and Pattern Recognition (cs.CV); Graphics (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.11389) · [PDF](https://arxiv.org/pdf/2612.11389) |
| **备注** | - |

---

## 核心贡献

> **扁平（flat）Transformer 骨干**用于点云：固定空间分辨率与通道宽度，仅用标准注意力与张量运算 —— 用**渐进 patch 投影 + 交叉注意力**做局部几何聚合，用**单一 Z 序序列化**同时服务 patch 投影与注意力，用**轴向 3D 旋转位置编码**捕获相对几何。

---

## 摘要

Point cloud Transformers achieve strong performance but often rely on specialized spatial data structures, sparse convolutions, and multiscale backbones. We present Just Point Transformers (JPT), a flat Transformer backbone with fixed spatial resolution and channel width, built from standard attention and tensor operations. We aggregate local geometry with progressive patch projections and use cross-attention to reduce the number of tokens processed by the Transformer. A single z-order serialization supports both patch projection and attention, while axial 3D rotary positional encoding captures relative geometry without sparse convolutions. We evaluate JPT on indoor and outdoor benchmarks for semantic segmentation, instance segmentation, and object detection. JPT achieves state-of-the-art segmentation performance on larger datasets with tens of thousands of training samples, including Waymo, nuScenes, and Structured3D. It remains competitive on smaller datasets with around 1k training samples, such as ScanNet and ScanNet200. These results demonstrate that a simple 3D Transformer can deliver strong performance across diverse point cloud understanding tasks. Our code and models are available at https://github.com/octree-nn/jpt.

---

## 技术分析

### 问题

点云 Transformer 表现强，但往往依赖**专门的空间数据结构**（kNN 图、稀疏卷积）、**多尺度骨干** —— 工程复杂、难以迁移。

### 方法

| 组件 | 说明 |
|------|------|
| **扁平骨干** | 固定空间分辨率 + 固定通道宽度；只用标准注意力 + 张量运算 |
| **渐进 patch 投影** | 逐步聚合局部几何 |
| **交叉注意力** | **减少送入 Transformer 的 token 数**（关键效率手段） |
| **单一 Z 序序列化** | **同时**用于 patch 投影与注意力 → 省掉 kNN 图构建 |
| **轴向 3D 旋转位置编码** | 捕获相对几何，天然旋转友好 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 注意力 $O(N_t^2 d)$；**交叉注意力大幅削减 $N_t$** 是主要收益。Z 序序列化避免 $O(N \log N)$ 的 kNN 构建与显存占用 |
| **空间复杂度** | $O(N_t d)$ 特征；**无显式邻接图** → 显存友好 |
| **算法复杂度** | 🟢 **低** —— 标准 Transformer 组件，工程门槛低 |
| **数值稳定性** | 🟡 **中** —— 旋转位置编码的三角函数连续性是已知问题；Z 序在网格边界处有**突变**（Morton 码经典缺陷） |
| **依赖项** | PyTorch / JAX；`torch-points3d`、MinkowskiEngine（可选） |

### 为什么值得关注

1. **「扁平 + 标准组件」的哲学** —— 极低迁移门槛。若骨干能在**多种点云任务**（分类/分割/检测/配准）通用，对搭建**统一点云平台**价值很大；
2. **Z 序序列化代替 kNN 图** —— 省显存、省预处理，实用工程决策；
3. **轴向 3D 旋转位置编码** —— 比绝对位置编码更适合点云。

### 批判性评估

- ⚠️ **Z 序在空间上不连续** —— 相邻 Z 值对应的点可能在空间中很远，注意力「跨空间跳跃」会削弱局部几何建模能力。这是该设计的**固有代价**；
- ⚠️ 摘要未给出具体精度数字，需查正文各任务基准；
- ⚠️ 需验证**旋转等变性的实际程度**（轴向编码只是近似，非严格等变）。

### 可行性结论

✅ **推荐实现/评测** —— 实现门槛低，作为**通用点云骨干**值得跑一遍我们内部任务的基线对比。**特别要测**：Z 序 vs kNN 在我们真实扫描数据（稀疏、强噪声）上的差距。

---

## 相关笔记

- [[点云Transformer]]
- [[轴向旋转编码]]
- [[Z序序列化]]
- [[点云骨干网络]]

---

## 开源参考

- 依赖：PyTorch；可参考 `torch-points3d`、Point Transformer v3 官方实现
