---
type: paper
created: 2026-12-09
updated: 2026-12-09
tags: [paper, 服装重建, 动态表面, 多视角视频, 材质对应, 时序一致性]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.10442
---

# DressFlow: Unifying Geometry and Motion for Dynamic Garment Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DressFlow: Unifying Geometry and Motion for Dynamic Garment Reconstruction |
| **作者** | Wei, Haoran, Han, Wencheng, Qiu, Zhongying, Yang, Jianfei, Shen, Jianbing |
| **发表** | arXiv:2612.10442v1 2026/12/07 |
| **分类** | Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Graphics (cs.GR) |
| **链接** | [原文](https://arxiv.org/abs/2612.10442) · [PDF](https://arxiv.org/pdf/2612.10442) |
| **备注** | Project page: this https URL |

---

## 核心贡献

> 把**几何与运动视为同一变形表面的两种描述**，在**传输一致性约束**下交替求解表面重建与运动估计；配套 **DIA-SLAT**（细节+身份增强时序表征）与**身份引导的 2D-3D 联合精化**。

---

## 摘要

Real-world garment motion data is essential for dynamics modeling, physical parameter estimation, and surface tracking evaluation, yet existing capture datasets mainly provide per-frame textures without accurate geometry and dense cross-frame motion annotations. Jointly recovering detailed geometry and temporally coherent 3D motion remains challenging, as complex deformations and changing visibility hinder surface reconstruction and obscure material correspondence. We present DressFlow, which views geometry and motion as two descriptions of the same deforming surface. It jointly recovers both from multi-view videos by alternating surface reconstruction and motion estimation under transport-consistency constraints. To support this process, our detail- and identity-augmented temporal representation, DIA-SLAT, combines latent geometry priors, observation-driven detail features, and surface material coordinates. Within this representation, historical geometry is propagated along the estimated motion and updated by current observations, while material identity is carried over to the surface re-decoded each frame to maintain a long-range identity reference. Identity-guided 2D-3D co-refinement, in turn, uses observation-based identity predictions to filter 2D correspondences and this reference to constrain 3D motion. Extensive evaluations demonstrate SOTA performance in geometry reconstruction and motion estimation. Using DressFlow, we are building a large real-world garment geometry-motion dataset with detailed surfaces and dense cross-frame motion annotations at about 3 min/frame for garment dynamics modeling. Project page: https://wei-haoran.github.io/DressFlow/

---

## 技术分析

### 问题定义

真实服装运动数据对**动力学建模、物理参数估计、表面跟踪评测**都很关键，但现有采集数据集主要提供**逐帧纹理**，缺少准确几何与**稠密的跨帧运动标注**。

联合恢复「细节几何」与「时序连贯 3D 运动」很难，因为：

- 复杂形变 + 遮挡变化 → 阻碍表面重建；
- 材质对应关系被遮挡打断。

### 方法

| 模块 | 作用 |
|------|------|
| **DIA-SLAT** | 细节-与身份-增强的时序表征 = 潜几何先验 + 观测驱动细节特征 + **表面材质坐标** |
| **传输一致性约束** | 沿估计的运动**传播历史几何**，再用当前观测更新 |
| **身份携带** | 材质身份被带到**每帧重新解码的表面**上 → 维持长程身份参考 |
| **身份引导 2D-3D 联合精化** | 用基于观测的身份预测**过滤 2D 对应**，并用身份参考**约束 3D 运动** |

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | 多视角 × 帧数 × 交替迭代次数 —— 典型重度视频管线，$O(V \cdot T \cdot I)$ 量级（$V$ 视角、$T$ 帧、$I$ 交替轮数）；**交替优化是主要成本** |
| **空间复杂度** | $O(V \cdot T \cdot N)$ 表面点 × 时序特征；**显存压力大**（可能需时序窗口化） |
| **算法复杂度** | 🟡 **中高** —— SLAT 隐式表面 + 交替优化 + 材质对应，模块多 |
| **数值稳定性** | 🟡 **中** —— 交替优化的收敛性依赖「传输一致性」与「身份一致性」两个能量的权衡；遮挡区可能出现**漂移/粘连** |
| **依赖项** | PyTorch、SLat/隐式高斯表面、multi-view stereo 初始化、材质对应模块 |

### 批判性评估

**优点**：
- 「几何 = 运动的另一种描述」这个**统一视角**很干净 —— 它把「重建」和「跟踪」从两个独立问题变成一个；
- **材质坐标作为身份载体**解决长程一致性，比纯几何对应更鲁棒（几何会因形变改变，材质不会）；
- 「过滤 2D 对应」用身份预测做**鲁棒性门控**，比 RANSAC 式几何门控更适合细长织物（布边会自遮挡）。

**风险**：
- ⚠️ 计算重（多视角 × 长序列 × 交替迭代）；
- ⚠️ 极端形变与严重遮挡下的漂移仍待验证；
- ⚠️ 「身份」在同材质不同区域混淆时（条纹布）可能出错。

### 可行性结论

⚠️ **谨慎评估** —— 核心思想（**材质/身份坐标作为跨帧对应载体**）**非常值得吸收**到我们的表面跟踪模块中；但完整管线工程量大。建议**摘取思想、单点实现**：在现有跟踪管线中引入「材质坐标传播」作为对应约束增强。

---

## 相关笔记

- [[动态表面重建]]
- [[材质对应]]
- [[2026-12-09-GarmentHiFi-细粒度服装重建]]
- [[2026-12-09-OmniFabric-UV空间纹理合成]]

---

## 开源参考

- 论文注释：Project page 已给出（作者含 Haoran Wei、Jianbing Shen）
- 依赖：PyTorch；SLat 相关实现可参考 3DGS/SL 这类隐式高斯表面开源工程
- 对应工具：Open3D 多视角配准、Soft3D（材质对应）
