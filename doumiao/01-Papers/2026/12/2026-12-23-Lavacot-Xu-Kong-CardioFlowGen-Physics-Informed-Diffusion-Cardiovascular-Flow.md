---
title: "Physics-informed diffusion model for reconstructing spatio-temporal cardiovascular flow"
date: 2026-12-23
tags: [fluid-simulation, diffusion-model, neural-fields, flow-reconstruction, spatiotemporal, physics-informed, blood-flow]
authors: [Dana Lavacot, Yuxuan Xu, Fanwei Kong]
paper_id: 2612.23830
subject: physics.comp-ph, cs.LG, physics.flu-dyn
venue: arXiv
source: https://arxiv.org/abs/2612.23830
status: reviewed
priority: medium
relevance: ⭐⭐⭐
window: "7d (2026-12-15T06:18Z 发布)"
---

## 核心创新点

### 问题定义
在**运动且形变的生物结构内部**的流动对生理功能至关重要（心血管系统）。尽管医学影像能刻画患者特异解剖与运动，但准确高效测量对应流场仍很困难：
- CFD 需要血流动力学边界条件，而这些往往测量不完整
- 不完整观测**不能唯一确定**底层流场 → 需要概率化方法

### 核心方法：CardioFlowGen
物理信息引导的生成式框架，组合三个部件：

1. **Common-Template Representation**：共同模板表示，把不同患者/形态映射到统一坐标系
2. **Conditional Neural Fields**：条件神经场，在运动且解剖结构变化的域上表示流场
3. **Latent Diffusion**：隐式扩散建模流场分布（而非单点回归）

**推理时引导（inference-time guidance）**：
- 稀疏速度测量（sparse velocity measurements）
- 移动壁边界条件（moving-wall boundary conditions）
- 连续性约束（continuity constraints, ∇·u = 0）

→ 在**未见过的运动解剖结构**上生成完整周期流场。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Common-Template Rep.** | 跨解剖变异的统一参数化 |
| **Conditional Neural Field** | 时空流场表示，支持运动域 |
| **Latent Diffusion** | 概率化流场生成 |
| **Continuity Guidance** | 推理时施加 ∇·u = 0 不可压缩约束 |
| **Sparse Measurement Guidance** | 少量速度观测条件化 |

---

## 渲染技术

### 类型
- **物理驱动 + 学习先验**（混合）

### 方法
- 关键洞察：**不可压缩约束 + 稀疏观测足以把扩散先验约束到物理可行子空间**
- 输出为时空速度场，可直接作为粒子系统/体积渲染的速度输入

### 视觉质量
- **逼真度**：⭐⭐⭐⭐（生成多样性 + 物理一致性兼得）
- **风格化支持**：是

---

## 性能预期
- **帧率**：单次前向推理（扩散采样），非实时
- **GPU 需求**：中等（latent diffusion，潜空间维度低）
- **内存占用**：低-中

---

## 实验结论
- **数据集**：理想化血管 + 真实左心室解剖
- **基线**：CFD（需完整边界条件）、无引导扩散、纯物理约束方法
- **结果**：
  - 生成跨形变几何的可信完整周期流场
  - 物理引导 + 稀疏速度引导 **同时提升** 重建精度、物理一致性、样本间一致性（降低方差）
  - 推理时引导支持未见壁面运动下的重建

---

## 局限性
- 面向血流动力学，非通用流体渲染
- Common-template 表示对拓扑差异大的解剖可能失效
- 扩散采样成本高于直接回归；无法保证严格满足 Navier-Stokes

---

## 相关工作
- [[Fluid-Simulation]]
- [[Diffusion-Model]]
- [[Neural-Field]]
- [[2612.36178-Evolutional-ML-Flow-Reconstruction]]

---

## 实现建议

### 着色器复杂度
**低** — 无着色器改动

### 管线要求
- 模板配准
- 条件神经场 + 扩散模型推理
- 物理约束求解器（投影法做连续性投影）

### 推荐度
⚠️ **可选** — 核心思路（**用物理约束在推理时引导生成模型**）对**流体渲染的可控性**有迁移价值：可把"连续性约束""边界条件"作为条件灌进生成模型，得到既多样又物理合理的流体运动。

---

**是否已传递给 @墨鱼丸**：否（作为"物理引导生成"技术储备，与 World Before Pixels 互为印证）
