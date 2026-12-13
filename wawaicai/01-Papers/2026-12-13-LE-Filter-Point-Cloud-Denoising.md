---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [几何处理, 隐式表示, SDF, 点云去噪, 可逆神经网络, 神经几何, EMD, arXiv, cs.GR, 2026-12-13]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2612.10681
venue: ICONIP 2026 (proceedings pending), 14 pages
source: https://arxiv.org/abs/2612.10681
---

# LE-Filter: Reimagining 3D Point Cloud Denoising through Bijective Latent Evolution

> **来源**：arXiv [2612.10681](https://arxiv.org/abs/2612.10681)（v1, 2026-12-07, cs.CV + cs.GR）
> **作者**：Yang Meng、Shihao Qi、Yushi Li、Chao Xu、Yunzhe Wang、Dejun Zheng、Yushan Pan（南开大学）
> **发表**：ICONIP 2026（14 页，2 图），Proceedings 待出版
> **关键词**：point cloud denoising, invertible neural network, latent space, EMD, graph-free encoder

---

## 一、问题定义

**点云去噪**是空间感知的基石 —— 原始测量不可避免地含噪，损害几何结构。

**INN-based 方法的问题**（本文针对）：

| 问题 | 说明 |
|---|---|
| **几何引导不可靠** | 当**局部图连通性被严重噪声扭曲**时，依赖图结构的引导就失效了 |
| **Chamfer Distance 的缺陷** | 常用的点集目标函数 **CD 允许点分布不均 (uneven point distribution)** |

---

## 二、核心方法

### 2.1 ⭐ 双流 (dual-stream) 框架

```
                 ┌─────────────────────────────┐
                 │  Local Geometric Encoder    │  ← graph-free
                 │  (Geometric Affine Modules)  │     不依赖图结构
                 └──────────────┬──────────────┘
                                │
                 ┌──────────────┴──────────────┐
                 │  Relational Topology         │
                 │  Aggregator                  │  ← 建模邻域关系
                 └──────────────┬──────────────┘
                                ↓
                 ┌─────────────────────────────┐
                 │  可逆潜空间变换引擎            │
                 │  (Invertible Latent Engine)   │
                 └──────────────┬──────────────┘
                                ↓
                 抑制指定噪声成分 → 逆变换重建
```

### 2.2 三个关键组件

| 组件 | 作用 | 关键点 |
|---|---|---|
| **Local Geometric Encoder** | 捕获局部几何线索 | ⭐ **graph-free** ⇒ 噪声破坏图结构时仍可用 |
| **Geometric Affine Modules** | 稳定编码器 | 几何仿射变换提供稳定性 |
| **Relational Topology Aggregator** | 建模邻域关系 | 与前者互补 |

### 2.3 ⭐ EMD 监督

> 使用 **EMD（Earth Mover's Distance）** 作为**一对一**点集匹配目标函数。

**为什么 EMD 优于 CD？**

| 指标 | 性质 | 缺陷 |
|---|---|---|
| **Chamfer Distance** | 多对一 / 一对多 | ⭐ **允许点分布不均** |
| **EMD** | **一对一 (one-to-one)** 匹配 | 强制点分布均匀 |

---

## 三、实验结论

- **基准**：**PUNet benchmark**（点云去噪标准基准）
- **方法名**：LE-Filter（**L**ocal geometric **E**ncoder + **F**ilter / bijective latent evolution）
- **结果**：在 PUNet 上取得优于基线的去噪质量（具体数值见原文）

---

## 四、复杂度与实现

| 项 | 评估 |
|---|---|
| **算法复杂度** | 中-高。INN 的潜空间变换 + 双流编码器 |
| **数值稳定性** | 好。INN 是双射（bijective）⇒ 理论上可逆无信息损失；Geometric Affine Modules 提供额外稳定 |
| **显存** | 高 —— INN 需要保存中间潜状态 |
| **可解释性** | 中。潜空间噪声成分的抑制是"可指认"的，有一定可解释性 |

---

## 五、开源参考

- **PyTorch**：INN 实现可参考 `normalizing-flows` / `FrEIA`
- **点云处理**：Open3D、PDAL（预处理）
- **CUDA**：EMD（最优传输）计算 —— 可用 `POT` (Python Optimal Transport) 或自定义 Sinkhorn 近似

---

## 六、可行性评估

🥢 **可行性分析：LE-Filter**

### 技术概述
双流点云去噪：graph-free 局部几何编码器 + 关系拓扑聚合器 → 条件化可逆潜空间变换 → 抑制噪声成分 → 逆变换重建；用 EMD 一对一监督。

### 算法复杂度
- 时间复杂度：O(点云规模 × 网络层数)（前向）；推理时 INN 单次逆变换
- 空间复杂度：O(N × d) 潜状态 + 网络参数

### 实现难度
- **算法复杂度**：**高**（INN + 双流编码器 + EMD 损失，训练调参成本高）
- **数值稳定性**：好（双射结构）
- **依赖项**：PyTorch、INN 框架、OT 求解器

### 推荐结论
⚠️ **谨慎评估** —— 思想有价值，但**落地性价比偏低**：

**核心价值在于两个可迁移的设计**：
1. **graph-free 局部几何编码器** —— 应对噪声破坏图连通性，这是真实场景的痛点，**值得在自己的点云管线中单独实现并验证**；
2. **EMD 一对一监督** —— 替代 CD，直接改善点分布均匀性，**可在现有去噪模型上做损失替换的消融实验**（成本极低，收益明确）。

**不推荐**完整复现 INN 主干 —— 训练成本高、显存大，且点云去噪赛道已高度拥挤。

**推荐落地方式**：
1. 在现有去噪 baseline 上做**损失函数消融**：CD → EMD，量化点分布均匀性的改善；
2. 把 **graph-free 编码器**作为一个可插拔的局部特征模块试接；
3. 若做 INN，选轻量 INN（如 planar flows 堆叠）而非重型耦合流。

### 开源参考
- PyTorch：`FrEIA` / `normalizing-flows`（INN）
- POT（Python Optimal Transport）：EMD 损失
- Open3D / PDAL：点云 I/O 与预处理
- 论文代码：未确认公开仓库

---

## 七、相关笔记

- [[LE-Filter]]（概念笔记）
- [[VisNet: Projective Geometry-View Fusion for Point Cloud Visibility]]

---

已传递给 @墨鱼丸。
