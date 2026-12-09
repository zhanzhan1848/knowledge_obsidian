---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 3D高斯泼溅, 前馈重建, BEV, 路面重建, 自动驾驶]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10383
---

# RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian |
| **作者** | Huang, Dahang, Liu, Kangwei, Zheng, Bo, Chen, Jianbin, Qian, Shaohua, Chengliang, Wang, Ren, Fan, Pan, Yifeng 等 9 人 |
| **发表** | arXiv:2612.10383v1 2026/12/07 |
| **分类** | Computer Vision and Pattern Recognition (cs.CV) |
| **链接** | [原文](https://arxiv.org/abs/2612.10383) · [PDF](https://arxiv.org/pdf/2612.10383) |
| **备注** | 8 pages, 6 figures, 2 tables |

---

## 核心贡献

> 免优化的前馈 3DGS 框架：**用轨迹引导的参考 meshgrid 锚定高斯基元**，配合**高度自适应柱状采样**把多视角特征提升为结构化 BEV 表示，单次前向即可恢复真实 3D 拓扑并解码物理属性。

---

## 摘要

Accurate 3D road reconstruction is crucial for autonomous driving. Recent 3D Gaussian Splatting (3DGS) methods achieve high-fidelity rendering but rely on time-consuming per-scene optimization. Feed-forward architectures bypass this bottleneck but predict unconstrained primitives, causing severe geometric fragmentation on texture-less asphalt. To resolve this, we propose RoadSplat, an optimization-free, feed-forward 3DGS framework. RoadSplat introduces a strong geometric prior by anchoring Gaussian primitives to a trajectory-guided reference meshgrid. Furthermore, a height-adaptive pillar sampling mechanism lifts multi-view features into a structured Bird's-Eye-View (BEV) representation. This design robustly recovers the true 3D topology and decodes physical attributes in a single forward pass. Extensive experiments on large-scale datasets demonstrate that RoadSplat achieves state-of-the-art rendering fidelity and geometric consistency. By eliminating per-scene optimization, our method delivers a superior accuracy-efficiency trade-off while simultaneously outputting accurate 2D semantic maps. Our project page is at https://zackh2002.github.io/RoadSplat_HomePage/

---

## 技术分析

### 问题定义

3D 高斯泼溅（3DGS）能实现高保真渲染，但依赖**耗时的逐场景优化**。前馈架构绕开该瓶颈，却**预测无约束的基元**，在**无纹理沥青路面**上导致**严重几何碎片化**。

### 方法

| 组件 | 作用 |
|------|------|
| **轨迹引导的参考 meshgrid** | **强几何先验**：把高斯基元锚定到规则参考网格上 → 消除碎片化 |
| **高度自适应柱状采样** | 把多视角特征提升为结构化 **BEV（鸟瞰）** 表示 |
| **单次前向** | 同时输出渲染质量、几何一致性与 2D 语义图 |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 前馈：$O(\text{meshgrid 大小} \cdot d)$ 单次前向，**无逐场景优化** —— 这是相对 3DGS 优化的数量级优势 |
| **空间复杂度** | 高斯基元 $O(N_g \cdot d)$；BEV 特征 $O(H \cdot W \cdot C)$ —— **meshgrid 分辨率决定显存** |
| **算法复杂度** | 🟡 **中** —— 前馈 3DGS 流水线，组件标准化 |
| **数值稳定性** | 🟡 **中** —— 高斯的 scale/opacity 初始化与深度排序在**大尺度户外场景**（近远跨度大）中容易产生「针状伪影」（needle artifacts），这正是 3DGS 的已知问题（对比 [[2026-12-09-GS-Filter-神经滤波抗锯齿]]） |
| **依赖项** | PyTorch、CUDA、gsplat / diff-gaussian-rasterization |

### 批判性评估

**优点**：
- 「**用规则 meshgrid 约束基元位置**」是**简单但有效**的归纳偏置 —— 相当于把「先验即约束」注入前馈模型；
- **高度自适应柱状采样**解决 BEV 表示的高度分辨率分配（远近视场差异）—— 工程细节到位；
- 同时输出 2D 语义图 → 感知与重建联合。

**风险**：
- ⚠️ **meshgrid 分辨率是硬约束** —— 无法表示超出网格的高频几何（路面裂缝、路缘细节）；
- ⚠️ 仍是 3DGS 家族 —— 面临大尺度场景的针状伪影与浮点问题；
- ⚠️ 面向路面（平面性强、纹理弱），迁移到通用场景需验证。

### 可行性结论

⚠️ **谨慎评估（作为方法参考）** —— 不建议整体照搬（3DGS 路线本身在几何精度上受限），但「**规则参考网格锚定基元**」这个归纳偏置**非常值得借鉴到我们的前馈 3D 生成管线** —— 它用极低成本换取了巨大的几何稳定性。

与 [[2026-12-09-MetroMesh-城市网格生成]] 同属「用结构化网格约束生成」的思路，可一起参考。

---

## 相关笔记

- [[3D高斯泼溅]]
- [[2026-12-09-GS-Filter-神经滤波抗锯齿]]
- [[2026-12-09-MetroMesh-城市网格生成]]
- [[BEV表示]]

---

## 开源参考

- 论文注释：Project page `https://zackh2002.github.io/RoadSplat_HomePage/`
- 依赖：PyTorch、CUDA、`gsplat`（可微分高斯光栅化）或 `diff-gaussian-rasterization`
- 参考：BEVFormer、LSS、BEVFusion（BEV 特征提升）
