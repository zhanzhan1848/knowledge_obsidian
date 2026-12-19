---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, particle-system, slender-body-theory, fiber-dynamics, navier-stokes, transient-inertia, arxiv, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.27686
arxiv_url: https://arxiv.org/abs/2612.27686
source: arXiv physics.flu-dyn
published: 2026-12-17
authors: [Anmol Joshi, Donald L. Koch]
venue: Submitted to Journal of Fluid Mechanics
---

# Inertial Slender-Body Theory for a Particle Translating and Rotating in a Linear Velocity Field

> **细长纤维（= 渲染中的毛发/纤维/细长碎屑）在惯性下的平动与转动理论 —— 纯 Stokes 假设在 Re~1 时失效。**

## 内容

发展**有限惯性细长体理论**：自由悬浮的细长纤维在一般线性流场中平动 + 转动。

### 方法

- 扩展先前仅处理**定常**平动的理论，保留**纤维附着参考系中的瞬态效应**
- 纤维长度尺度上，扰动流满足**瞬态线性化 Navier–Stokes 方程**（含线性流场的对流 + 纤维-流体相对运动）
- 外解在 **Fourier 空间**求解，与纤维直径尺度的**准二维 Navier–Stokes 内解**匹配

### 应用一：静止流体中自由沉降纤维

- **Stokes 转动阻力在沉降 Reynolds 数达 O(1) 后不再准确**
- 加入 **Oseen 流转动阻力**的改进模型与完整瞬态计算及已有实验**吻合更好**

### 应用二：平面拉伸流中的中性浮力纤维

- 纤维位于拉伸平面内时，**流体惯性改变了纤维朝拉伸轴转动速率的角度依赖**
- 相对 Stokes 流的 **Jeffery 转动**，引入**更高阶谐波**，主效应在 `O(Re_E)` 出现在**二次谐波**
- `Re_E` = 基于应变率的 Reynolds 数

## 对渲染的意义

- **细长纤维/毛发/纤维碎屑**：流场中飘动的细长物（头发、毛絮、玻璃纤维、藻类）常用 Stokes 阻力近似；本文指出 **Re ~ 1 时需加 Oseen 修正**
- **Jeffery 转动是经典问题**：细长粒子在剪切流中的自转，Jeffery 轨道（45°）是标准的可渲染特征；本文表明**惯性会引入二次谐波修正**，即轨道不再是标准 Jeffery 椭圆
- 与 [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]] 互补：后者针对球形颗粒的体积滤波闭合，本文针对**细长体**的瞬态惯性

## 风险 / 局限

- ⚠️ **线性流场假设** —— 真实渲染场景多为非线性的局部流场，理论需局部化
- ⚠️ **仅单根纤维**，不考虑纤维间相互作用与群体效应
- ⚠️ 纯理论工作（32 页/20 图），**无渲染验证**；已投 JFM，仍在审
- ⚠️ Fourier 空间求解 + 内外解匹配 ⇒ **实现成本高**，实时渲染中难以直接使用

## 关联

- [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]]
- [[2026-12-19-Lahiri-Mininni-Ravichandran-Particle-Collision-Multiplicity-Size-Inertia]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.27686
