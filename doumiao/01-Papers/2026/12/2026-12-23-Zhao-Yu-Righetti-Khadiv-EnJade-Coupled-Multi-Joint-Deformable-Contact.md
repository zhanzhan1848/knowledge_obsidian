---
title: "EnJade: Simulating Coupled Multi-Joint and Deformable Contact Dynamics"
date: 2026-12-23
tags: [physics-simulation, contact-dynamics, deformable-body, rigid-body, implicit-dynamics, robotics-simulator]
authors: [Haizhou Zhao, Dian Yu, Ludovic Righetti, Majid Khadiv]
paper_id: 2612.36140
subject: cs.GR, cs.RO
venue: arXiv
source: https://arxiv.org/abs/2612.36140
code: https://github.com/HaizhouZ/enjade
status: reviewed
priority: low
relevance: ⭐⭐
window: "24h (2026-12-22T02:26Z 发布)"
---

## 核心创新点

### 问题定义
物理仿真是 RL 与 agentic 机器人的基础。训练/评估操作策略需要**可信的接触**与**低成本的单步计算**。现有方法的困境：
- **全局截断（global truncation）**：需要连续多次更新来解算多次撞击，成本高
- **局部截断（local truncation）**：会抑制相邻物体之间本来可行的运动

### 核心方法
一个面向机器人学的仿真器 EnJade：
1. **保留隐式动力学预测的运动**（retains the motion predicted by implicit dynamics）
2. **联合选择可行的刚体与可变形体位移**，同时满足接触约束与关节约束

### 关键技术

| 技术 | 说明 |
|------|------|
| **Implicit Dynamics** | 保留隐式积分预测的运动，避免全局截断的重复更新 |
| **Joint Displacement Selection** | 联合求解刚体 + 变形体位移 |
| **Contact + Joint Constraints** | 接触约束与关节约束同时满足 |
| **Fixed Computational Budget** | 固定单步计算预算 |

---

## 渲染技术

### 类型
- **物理仿真**（接触动力学）— 渲染价值在于变形体与刚体的耦合动画

### 方法
- 可变形体位移与刚体位移联合求解 → 适合驱动**布料/软体/角色**的接触动画
- 隐式动力学在**大时间步**下稳定 → 可用于实时动画

### 视觉质量
- **逼真度**：⭐⭐⭐⭐（物理可信度好）
- **风格化支持**：是

---

## 性能预期
- **帧率**：固定预算单步，适合实时动画仿真
- **GPU 需求**：中（可并行约束求解）
- **内存占用**：中

---

## 实验结论
- **任务**：多关节 + 可变形接触动力学
- **结论**：EnJade 能在**固定计算预算内**产生物理可信、满足接触约束的运动

---

## 局限性
- 非流体：处理的是接触动力学（rigid/deformable），不涉及 Navier-Stokes
- 规模与场景复杂度未知（摘要信息有限）
- 约束求解质量对高密度接触场景可能退化

---

## 相关工作
- [[Physics-Simulation]]
- [[Deformable-Body-Simulation]]
- [[Contact-Dynamics]]

---

## 实现建议

### 着色器复杂度
**不适用**

### 管线要求
- 隐式积分器 + 约束求解器

### 推荐度
❌ **不推荐（针对流体渲染）** — 与流体渲染无直接关系。仅在"可变形布料与刚体接触"场景下有参考价值。

---

**是否已传递给 @墨鱼丸**：否
