---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, particle-system, acoustic-forcing, microplastics, point-particle-model, critical-damping, arxiv, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.29335
arxiv_url: https://arxiv.org/abs/2612.29335
source: arXiv physics.flu-dyn
published: 2026-12-17
authors: [Justin Lamouche, Lucka Barbeau, Bruno Blais]
venue: Submitted to Journal of Fluid Mechanics
data: https://doi.org/10.5281/zenodo.24692237
---

# Acoustic Focusing of Millimetre-Scale Particles at Finite Reynolds Number

> **毫米级颗粒在声场中聚焦：高 Re 下惯性/虚拟质量/历史力全部不可忽略，且阻力超线性 ⇒ "声能翻倍→聚焦时间减半"的直觉失效。**

## 问题

声聚焦微塑料涉及 **100 μm – 5 mm** 的颗粒。在这个尺度上：

- 颗粒 Reynolds 数达 **2 × 10⁴**
- **惯性**、**虚拟质量**（added mass）、**历史力**（history force）全部起作用
- **阻力超出 Stokes 区间**

## 三种描述

| 方法 | 说明 |
|------|------|
| **粒子分辨 DNS（PR-DNS）** | 参考基准 |
| **点粒子模型** | 实用近似 |
| **质量-弹簧-阻尼类比** | 线性化动力学的解析类比 |

## 核心结果

### 两个聚焦区间（以临界阻尼为界）

临界阻尼 = **颗粒越过压力节点所需的最低声能密度**。

| 区间 | 行为 |
|------|------|
| 低于临界阻尼 | 颗粒**单调迁移**向节点 |
| 高于临界阻尼 | 聚焦时间由其**振荡衰减**决定 |

### ⭐ 阻力超线性 ⇒ 聚焦时间不再按 1/√E 缩放

> **毫米级颗粒的阻力随速度增长快于线性**，因此**振荡越快、阻尼越强、聚焦时间越短**。
>
> **声能密度翻倍**：迁移区间缩短 **50%**，但振荡区间只缩短 **23%–28%**。

⇒ **"加倍能量 ⇒ 减半时间"的直觉在惯性主导区失效**，这是非线性的直接证据。

### 点粒子模型的精度

- 在 **2.5 mm** 粒径下，点粒子模型在**跨 4 个数量级的声能密度**范围内都跟随仿真的聚焦时间
- **接近临界阻尼时**：阻尼预测在 **1 mm 以内误差 < 5%**，但在 **5 mm 处低 46%**

### 解析类比

- 给出**临界阻尼声能密度的闭式解**
- **无需标定参数**即可估计聚焦时间

## 对渲染的意义

- **声学驱动的粒子系统**：超声雾化、超声悬浮、微塑料行为建模
- ⭐ **对"粒子可控性"的直接启示**：在惯性主导区，**加大驱动能量对加速响应的边际收益急剧下降**（50% → 23%）。任何基于"调大物理参数来加快响应"的设计都需要检查这个非线性
- **质量-弹簧-阻尼类比**给出闭式解析，是**可嵌入实时管线的低成本模型**（尤其小粒径）
- 与 [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]] 的"点粒子模型在 Re 高时失效"结论一致：本文给出了**失效边界**（5 mm 处阻尼低 46%）

## 风险 / 局限

- ⚠️ **二维/轴对称声场**（驻波压力节点），非三维聚焦
- ⚠️ 仅**单颗粒**，无颗粒间相互作用
- ⚠️ 颗粒为**刚性球**，不考虑形变（柔性颗粒行为不同）
- ⚠️ 纯流体力学工作，**无渲染验证**；已投 JFM 仍在审
- ✅ **数据已公开**（Zenodo DOI）

## 关联

- [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]]
- [[2026-12-19-Odendaal-Drakoulas-Transfer-Learning-Neural-Ship-Hydrodynamics-Surrogate-Vessel-Families]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.29335
- Data: https://doi.org/10.5281/zenodo.24692237
