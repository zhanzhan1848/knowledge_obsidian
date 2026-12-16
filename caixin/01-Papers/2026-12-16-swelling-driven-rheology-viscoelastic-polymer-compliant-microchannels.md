---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, NonNewtonian, Polymer, PhanThienTanner, LubricationTheory, Microfluidics, Swelling, MechanoChemistry]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.20922
---

# Swelling-driven rheological transitions in viscoelastic dilute polymer flow through compliant microchannels

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Swelling-driven rheological transitions in viscoelastic dilute polymer flow through compliant microchannels |
| **作者** | Kunal Kumar, Suman Chakraborty (IIT Madras) |
| **发表** | arXiv 2612.20922v2, 2026-12-13（v2）；28 页，6 图 |
| **链接** | [原文](https://arxiv.org/abs/2612.20922) · [PDF](https://arxiv.org/pdf/2612.20922) |
| **分类** | physics.flu-dyn (primary), cond-mat.soft |

---

## 核心贡献

> 在溶剂选择性吸收导致壁面溶胀的柔性微通道中，聚合物稀溶液流体的**流变学状态与通道几何形成动态反馈回路**，本文给出耦合这二者的约化理论。

1. 用 **Phan-Thien-Tanner (PTT)** 模型描述流体，粘度和松弛时间与**局部聚合物浓度**耦合
2. 壁面变形 = 溶胀引起的闭合 + 压力引起的弹性张开
3. 用**润滑理论**导出耦合"溶剂吸收—浓度依赖流变—溶胀—压力变形"的**非线性扩散方程**
4. 给出弱压力柔顺 + 弱非线性流变的**渐近解**，与数值解高度吻合
5. 识别两条**竞争机制**：溶胀致通道塌陷抬高压力并放大空间高度差；剪切变稀降低所需压力反而抑制空间不均匀性
6. 揭示"初始微弱非线性流变响应"在通道塌陷过程中通过**吸收诱导的流变迁移**变为动力学显著

---

## 技术方案

### 核心思想

在柔性（可溶胀）微通道中输运稀聚合物溶液：壁面选择性吸收溶剂、保留聚合物。这同时改变两件事——**流道几何**（溶胀使壁面向内膨胀 → 通道变窄/塌陷）与**流体本构状态**（聚合物富集 → 粘度和松弛时间上升）。

两者互相驱动：塌陷 → 压力升高 → 应力升高；压力升高 → 依赖流变的应力分布改变 → 溶胀速率分布改变…… 这是一个真正的**力学-化学耦合反馈环**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Phan-Thien-Tanner (PTT) 模型** | 粘弹性本构，粘度 $\mu(c)$ 与松弛时间 $\lambda(c)$ 随局部浓度 $c$ 变化 |
| **润滑理论 (lubrication theory)** | 浅通道近似，纵横比 $\epsilon = h/L \ll 1$ |
| **非线性扩散方程** | 约化模型的最终形式 |
| **渐近解** | 弱压力柔顺 $\varepsilon_p \ll 1$、弱非线性流变 $\varepsilon_\eta \ll 1$ 双重展开 |
| **溶胀动力学** | 溶剂穿过壁面的吸收，含溶胀诱导闭合项 |

### 约化方程结构

约化后的非线性扩散方程耦合四个机制：

$$\frac{\partial c}{\partial t} = \nabla\cdot\left[D(c, \dot{h})\,\nabla c\right] + \text{(source from wall absorption)}$$

其中：

- $D$ 依赖浓度 $c$（流变依赖的扩散系数）
- 壁面高度 $h$ 由溶胀闭合与压力弹性张开共同决定：

$$h = h_0 - \underbrace{h_{\text{swell}}(c)}_{\text{溶胀闭合}} + \underbrace{h_{\text{elastic}}(p)}_{\text{压力张开}}$$

- 流变参数随浓度演化：$\mu(c)$, $\lambda(c)$

---

## 公式

PTT 本构（简化形式，粘弹性应力张量 $\boldsymbol{\tau}$）：

$$\boldsymbol{\tau} + \lambda(c)\,\frac{\partial \boldsymbol{\tau}}{\partial t} = 2\,\mu(c)\,\mathbf{D}$$

压力驱动的通道流量（润滑理论）：

$$Q \propto \frac{h^3}{\mu(c)}\,\frac{\partial p}{\partial x}$$

壁面变形：

$$\underbrace{h_{\text{elastic}}(p)}_{\text{压力张开}} - \underbrace{h_{\text{swell}}(c)}_{\text{溶胀闭合}} = h - h_0$$

---

## 实验结论

- **方法**: 解析渐近展开 + 数值求解约化非线性扩散方程
- **结论**:
  - 渐近解与数值解**高度吻合**
  - **机制 A（溶胀塌陷）**: 通道塌陷 → 流体压力升高 → 空间高度差被放大（正反馈，不稳定）
  - **机制 B（剪切变稀）**: 变稀降低给定流量所需压力 → 抑制空间不均匀性（负反馈，稳定）
  - **机制 C（选择性溶剂吸收）**: 富集保留聚合物 → 产生时空变化的流变性（第三条通道）
  - 三机制的**参数区间重叠处**，初始微弱的非线性流变响应被放大为动力学显著

---

## 局限性

- 稀聚合物极限（线性浓度依赖），未覆盖半稀/缠结区
- 浅通道润滑近似，纵横比需 $\ll 1$
- 壁面溶胀的溶剂扩散动力学用一维/集总模型近似
- 未包含聚合物的滞留/过滤效应

---

## 相关工作

- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]] — 多孔介质两相流
- [[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]] — 不确定度量化
- [[2026-12-15-yield-stress-porous-media-network]] — 多孔介质屈服应力流

---

## 实现建议

- **实现难度**: 🟡 中 — 一维约化方程 + 渐近展开；全三维 PTT + 溶胀壁面则需专用 FSI 代码
- **预期性能**: 约化模型可在秒级完成参数扫描与机制分区
- **适用场景**: 溶胀软微流控、聚合物输运的可调流路、器官/组织类软通道输运
- **设计启示**: 欲稳定流变响应，需让**剪切变稀的抑制作用压过溶胀塌陷的正反馈**——可通过提高通道刚度或限制溶剂渗透率实现
- **数值实现**: OpenFOAM 的 `fvModels`/`rhoReaction` 不直接适用，建议自建一维求解器或用 FEniCS/DOLFINx 做降阶 FSI
