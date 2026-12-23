---
title: "World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis"
date: 2026-12-23
tags: [fluid-rendering, fluid-simulation, physical-simulation, text-to-video, agentic-system, rigid-body, deformation, video-diffusion]
authors: [Ziyi Liu, Bingrui Gong, Yizao Tang, Xuxuan He, Jingrui Xing, Baoquan Chen, Xingyu Ni, Mengyu Chu]
paper_id: 2612.37228
subject: cs.GR, cs.AI
venue: arXiv
source: https://arxiv.org/abs/2612.37228
project: https://generative-physics.github.io/world-before-pixels/
status: reviewed
priority: high
relevance: ⭐⭐⭐⭐⭐
window: "24h (2026-12-22T14:58Z 发布)"
---

## 核心创新点

### 问题定义
生成式 text-to-video 合成已具备很高视觉真实感，但**无法保证场景几何支撑所请求的交互**，也无法保证运动遵循物理规律。仅从海量视频数据中隐式学习物理知识是困难的——需要显式的几何、材质、物理状态与因果动力学。

### 核心方法：Agentic Physical Simulation（先建世界，再画像素）
一个闭环的 agent 框架，在合成外观**之前**构建、验证并仿真一个显式的物理世界：

1. **场景构建（Construct）**：给定文本 prompt，agent 构建结构化、可执行的场景，暴露控制目标事件的变量——几何、材质、物理角色、仿真参数。
2. **仿真（Simulate）**：仿真把这些耦合选择转化为可观测后果，包括**刚体接触、形变与流体运动（fluid motion）**。
3. **视觉语言控制器审查（Validate & Revise）**：VLM controller 评估仿真结果，通过经过验证的编辑与重执行修改场景。
4. **几何先验渲染（Render priors）**：rollout 被接受后，从仿真序列渲染出**已验证的几何先验**，为预训练视频模型提供对齐的 **depth、contour、material** 控制信号。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Agentic Scene Graph** | 显式场景结构（几何+材质+物理角色+仿真参数） |
| **Executable Physics Sim** | 刚体接触 / 形变 / **流体运动** 统一求解器 |
| **VLM Controller Loop** | 闭环审查 → 验证编辑 → 重执行 |
| **Geometric Priors** | 从仿真序列渲染 depth / contour / material 控制 |
| **Pretrained Video Model** | 无需额外训练，直接接受几何条件 |

### 关键创新
- **几何先验与生成外观解耦**：物理仿真只负责产生几何一致的动态，视频模型负责外观
- **无需额外训练**：所有增益来自 agent 构建的显式世界，而非视频模型本身的改进
- **闭环自动修复**：VLM 审查 → 场景修订 → 重执行，逐步对齐物理世界与意图事件

---

## 渲染技术

### 类型
- **物理仿真 + 几何先验条件生成**（混合管线）
- 流体运动作为**条件信号**而非直接渲染目标

### 方法
- 仿真轨迹 → 几何先验缓冲（depth/contour/material）→ 视频扩散模型
- 流体运动由物理求解器保证合理性，而非由视频模型"幻觉"生成

### 视觉质量
- **逼真度**：⭐⭐⭐⭐（在"运动符合物理规律"维度上显著优于直接 T2V）
- **风格化支持**：是（外观由预训练视频模型决定）
- **物理保真度**：⭐⭐⭐⭐⭐（显式物理世界保证）

---

## 性能预期
- **帧率**：不适用于实时渲染管线；属于离线/预渲染视频生成
- **GPU 需求**：物理仿真（可含流体求解）+ VLM 审查 + 视频扩散推理，显存需求中高
- **内存占用**：受仿真域分辨率与 rollout 长度支配

---

## 实验结论
- **数据集**：diverse physical scenarios（刚体接触、形变、流体运动）
- **基线**：直接 text-to-video 生成 + 消融变体
- **结果**：物理保真度（physical fidelity）全面提升；24 张表、31 张图的完整消融

---

## 局限性
- Agent 构建的仿真场景是**近似**，真实流体（湍流、破碎浪花、多相流）难以完整建模
- VLM 审查引入推理延迟与 token 开销（VLTF 论文也指出了同类问题）
- 依赖物理求解器质量；求解器精度不足时先验会被污染
- 论文 59 页，方法复杂，工程落地成本高

---

## 相关工作
- [[Video-Diffusion-Model]]
- [[Physics-Based-Animation]]
- [[Fluid-Simulation]]
- [[Agentic-Scene-Generation]]
- [[2612.32013-VLTF]]

---

## 实现建议

### 着色器复杂度
**低** — 本文不涉及新着色器，创新在管线编排层

### 管线要求
- 物理引擎（支持流体 + 刚体 + 软体）
- VLM 推理服务（审查回路）
- 视频扩散模型推理端点

### 推荐度
✅ **强烈推荐关注** — 这是"物理先验驱动生成"范式的代表工作，对**流体渲染与视频生成的交叉**有直接启发：把流体仿真从"渲染目标"降维为"生成条件"，是一条避开实时流体渲染性能瓶颈的实用路径。

---

**是否已传递给 @墨鱼丸**：是（算法 agent 可参考其"仿真→几何先验→生成"的解耦架构）
