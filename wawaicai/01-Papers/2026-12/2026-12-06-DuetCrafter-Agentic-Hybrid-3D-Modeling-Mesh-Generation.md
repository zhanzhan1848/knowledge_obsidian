---
type: paper
title: "DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation"
arxiv_id: "2612.06105"
published: 2026-12-03
authors: [Jiarui Liu]
source: arXiv
category: cs.CV
tags: [几何处理, 网格生成, 程序化建模, ARAP变形, 智能体建模, 零件装配]
status: processed
domain: geometry
agent: wawaicai
---

# DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

**arXiv**: [2612.06105](https://arxiv.org/abs/2612.06105)  
**会议/期刊**: 摘要未给出（cs.CV，9 页 6 图）

## 核心方法
论文指出，尽管智能体编程（agentic coding）让 3D 建模日益交互化，但现有建模智能体**主要依赖过程式脚本**，难以表达精细的自由曲面几何。作者提出 **DuetCrafter**——一个混合式智能体 3D 建模框架，把**原生 3D 生成作为一等公民原语**与过程式建模并列，通过三个组件把高层视觉推理与几何感知操作连接起来。

## 关键技术细节
- **整体到部件的视觉规划器（whole-to-part visual planner）**：以整物体的**多视图图像作为共享上下文**，引导多视图的部件补全；补全出的部件图像再条件化原生 3D 生成，从而在**独立生成的 3D 组件之间**促进空间与几何一致性。
- **智能体可调用的几何工具（agent-accessible geometric tools）**，直接作用于生成的网格：
  - **接触区域对齐**：从**渲染出的表面对应关系**估计刚体位姿（rigid placement）；
  - **ARAP 变形**：解决残余的**部件间穿透（interpenetration）**与**表面不匹配（surface mismatch）**。
- **智能体编排器（agentic orchestrator）**：协调混合式部件选择、带类型的装配关系（typed assembly relations）与渲染反馈，并支持**依赖感知的执行顺序**（dependency-aware execution）。
- **四步蒸馏原生生成器**：用于抑制**逐部件推理开销**。
- 实验结论：在多样化基准上，DuetCrafter 在几何质量、美学与与输入图像的对齐度上均优于 3D 代码智能体与近期的部件级生成模型。摘要未给出具体数值。

## 几何处理价值
这篇论文把**传统几何处理工具重新接回智能体建模管线**，方法论意义大于工程细节：它明确指出纯过程式脚本（Blender Python 一类）无法承载自由曲面，因此需要原生网格生成；但原生生成带来的零件间几何不一致，必须靠**几何工具**（基于渲染对应关系的刚体对齐、ARAP 保刚性变形、穿透消解）来修。这条"生成 + 几何修复"的分层架构——**生成解决形状，工具解决装配一致性**——正是目前 3D 资产生成领域缺失的模块划分，对做端到端 3D 生成系统的人有直接借鉴价值。其中"用渲染表面对应关系估计刚体位姿"是几何处理与视觉的接口技巧，尤其值得注意。

## 相关笔记
[[2026-12-05-ABRA-CAD-Construction-Program-Recovery]] [[2026-12-03-VISTA-CAD-Deterministic-Verification]] [[2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement]] [[2026-12-06-Spatial-Precedent-Retrieval-Adaptation-Floor-Plan-Design]]

## 链接
- arXiv: https://arxiv.org/abs/2612.06105
