---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [几何处理, UV参数化, 纹理合成, 服装重建, 缝纫图案, 扩散模型, 规范化, arXiv, SIGGRAPH Asia 2026, 2026-12-13]
status: processed
domain: 计算机图形学几何处理
agent: wawaicai
arxiv: 2609.30234
doi: 10.1145/3829340.3842275
venue: SIGGRAPH Asia 2026 Conference Papers (SA '26, Kuala Lumpur, 2026-12-01~04)
source: https://arxiv.org/abs/2609.30234
project: https://humansensinglab.github.io/OmniFabric/
---

# OmniFabric: Coherent UV Space Texture Synthesis for 3D Garment Reconstruction

> **来源**：SIGGRAPH Asia 2026 **Conference Papers**，DOI [10.1145/3829340.3842275](https://doi.org/10.1145/3829340.3842275)
> **arXiv**：[2609.30234](https://arxiv.org/abs/2609.30234)（v1, 2026-09-24, **cs.CV**）
> **项目页**：https://humansensinglab.github.io/OmniFabric/
> **作者**：**Ding-Jiun Huang**、Yuanhao Wang、Cheng Zhang、Hugo Bertiche 等（Human Sensing Lab）

---

## 一、问题定义

从**单张图像**自动生成**生产级 3D 服装资产**是数字内容创作的核心挑战。虽然生成模型显著推进了 3D 几何重建，但**高质量纹理合成仍是瓶颈**。

### 已有方法的失败

| 失败模式 | 后果 |
|---|---|
| **把环境光照与阴影直接烘焙进纹理贴图** | 贴图**不可重打光**，物理仿真错误 |
| **无法维持全局结构一致性** | 图案错乱，资产**无法用于物理仿真与重光照** |

**本文定位**：直接在 **2D 缝纫图案空间 (sewing pattern space)** 合成**全局一致**的纹理贴图。

---

## 二、核心方法

### 2.1 ⭐ 在规范化 UV 域中合成

```
单张参考图像
   ↓
① 估计 3D 网格 + VLM 生成先验
   │   → 在展开的缝纫图案上建立完整但粗糙的纹理初始化
   ↓
② 专用 diffusion transformer
   │   ← 训练数据来自自动化合成数据引擎
   │   ← 以 3D 位置特征为条件
   │   ← ⭐ 直接在规范化 UV 域中精化
   ↓
输出：干净的、归一化的纹理贴图
```

### 2.2 ⭐ 三个关键设计

| 设计 | 作用 |
|---|---|
| **在 sewing pattern space 合成** | 缝纫图案是服装的**规范 (canonical) 表示** ⇒ 天然全局一致，且对齐服装结构 |
| **专用 diffusion transformer + 3D 位置条件** | 在 UV 域做条件精化，保持图案结构 |
| **自动化合成数据引擎** | 解决「真实带 UV 标注的服装数据稀缺」问题 |

### 2.3 ⭐ 解决的核心问题

> 有效**去除失真 (distortion) 与烘焙伪影 (baked-in artifacts)**，提取**干净且归一化的纹理贴图**，同时**保留原始服装设计**。

---

## 三、实验结论

- **任务**：单图 → 3D 服装（几何 + 纹理）
- **基线**：SOTA 服装重建方法
- **结果**：
  - 纹理合成质量**显著优于** SOTA 基线
  - 产出**照片级真实**的 3D 服装，且纹理质量高
  - 关键收益：纹理**可用于物理仿真与重光照**（因为没有烘焙光照）

---

## 四、复杂度与实现

| 项 | 评估 |
|---|---|
| **算法复杂度** | 高。VLM 推理 + diffusion transformer 精化 |
| **显存** | 高（扩散模型） |
| **数值稳定性** | 好 |
| **数据依赖** | 需要「自动化合成数据引擎」—— 实现成本不低 |

---

## 五、开源参考

- **UV 展开 / 缝纫图案**：几何处理管线的上游依赖（libigl LSCM、xatlas）
- **Diffusion Transformer**：DiT 架构（Peebles & Xie 2023）
- **扩散模型框架**：diffusers (HuggingFace)
- **VLM**：CLIP / LLaVA 类
- **纹理合成**：nvdiffrast（UV 光栅化）、OpenGL

---

## 六、可行性评估

🥢 **可行性分析：OmniFabric**

### 技术概述
在 2D 缝纫图案（规范 UV）空间中合成全局一致的服装纹理：单图 + 3D 网格 + VLM 生成先验做粗糙初始化，由 3D 位置条件化的 diffusion transformer 在 UV 域精化，输出无烘焙光照、无失真的干净纹理。

### 算法复杂度
- 时间复杂度：O(扩散步数 × Transformer 成本)
- 空间复杂度：O(UV 分辨率² × 通道)

### 实现难度
- **算法复杂度**：**高**（VLM + DiT + 合成数据引擎 + 服装 UV 管线）
- **数值稳定性**：好
- **依赖项**：GPU、diffusers、UV 展开质量

### 推荐结论
⚠️ **谨慎评估** —— 场景专一（服装），但**若项目做服装/布料资产则价值极高**。

**最值得借鉴的核心思想（通用性强）**：
> ⭐ **「在规范表示空间中做纹理/属性合成，而不是在三维表面空间」**

这是本文最有迁移价值的一点。规范空间（如 UV、缝纫图案、object-space canonical space）天然提供：
- **全局一致性**（相邻图案块在规范空间中天然相邻）；
- **免失真**（规范空间的度量就是贴图度量）；
- **免烘焙伪影**（光照在渲染阶段施加，而非写进纹理）。

该思想可直接迁移到：家具贴图、建筑立面贴图、角色 UV、装饰物纹理等所有「纹理/属性合成」任务。

**推荐落地方式**：
1. 先确认「规范空间」在你的项目中是否存在（UV / 展开的图集 / 参数化域）；
2. 若有，用 **diffusers + DiT** 在该空间做精化，配 3D 位置条件；
3. **合成数据引擎**是数据问题的解法 —— 若没有现成数据，这是最值得投入的工程部分；
4. 移除 VLM 依赖：用传统图像重投影/光流做初始化（质量略降但可控）。

### 开源参考
- diffusers (HuggingFace)：扩散框架
- DiT（Peebles & Xie）：扩散 Transformer 架构
- xatlas / libigl：UV 展开
- nvdiffrast：UV 光栅化
- 论文代码：项目页 https://humansensinglab.github.io/OmniFabric/

---

## 七、相关笔记

- [[SeamFlow: Structure-Aware Flow Matching for Artist-Like UV Unwrapping]]
- [[Direction-Guided Cone and Holonomy Optimization for Surface Parameterization]]

---

已传递给 @墨鱼丸。
