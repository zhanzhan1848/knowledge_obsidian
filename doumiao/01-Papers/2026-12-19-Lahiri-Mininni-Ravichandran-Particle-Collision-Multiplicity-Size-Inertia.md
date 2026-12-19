---
type: paper
created: 2026-12-19
updated: 2026-12-19
tags: [paper, fluid-rendering, particle-system, particle-collision, two-way-coupling, DNS, inertial-particles, arxiv, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.22061
arxiv_url: https://arxiv.org/abs/2612.22061
source: arXiv physics.flu-dyn
published: 2026-12-14
authors: [Kaustuv Lahiri, Pablo Mininni, S. Ravichandran]
---

# Beyond First Contact: The Influence of Particle Size and Inertia on Collision Multiplicity

> **粒子碰到收集器后如果会反弹，"首次接触"就不再是终点 —— 后续碰撞可占初始碰撞的 47%，且方向可能反向。对粒子渲染的多碰撞交互有直接启发。**

## 问题背景

惯性粒子与有限尺寸收集器之间的**碰撞效率**，传统上都在**首次接触时终止轨迹**来计算。但当粒子会反弹时（冰晶与 graupel 碰撞、或任何非完全黏附过程），**每一次后续接触都是新的黏附、质量交换或电荷转移机会**。

论文把**粒子惯性**（Stokes 数 St）与**粒子/收集器尺寸比**当作**独立参数**来考察。

## 方法

- **直接数值模拟（DNS）**：二维圆柱收集器绕流中的惯性粒子
- **单向耦合**（粒子跟随流场）
- **线性 Stokes 阻力**
- **子网格位置追踪**（sub-grid positions）
- 碰撞后**从收集器表面弹性反弹**，继续被流场输运

## 结果

### 首次碰撞效率

- 随**惯性**和**尺寸比**同时增大 ⇒ 与惯性碰撞（inertial impaction）和拦截（interception）一致

### 多次碰撞（关键新发现）

| 工况 | 现象 |
|------|------|
| 低惯性 St = 0.2 + 有限尺寸 | 已碰撞至少一次的粒子，可能再发生**多达 47% 的额外碰撞** |
| Re = 100 脱落尾迹中 | **反向碰撞**在高阶次碰撞中更可能：首次碰撞约 4% → **第四次碰撞约 70%** |

### 核心论断

> **粒子惯性控制着「能否接触到收集器」；而粒子惯性与有限尺寸共同决定「首次撞击是否终结这次相互作用」。**

## 对粒子渲染的意义

- **多碰撞交互**：目前多数粒子系统（SPH / PBF / 破碎模拟）假设碰撞后**停止或完全非弹性**（吸收）。本文表明 **47% 的额外碰撞**可能显著改变粒子聚集/堆积形态 —— 对沙堆、粉末堆积、泡沫聚并的视觉结果有影响
- **反向碰撞 70%**：在湍流脱落尾迹中，粒子会**反弹回上游**，这在"粒子只被流场推着走"的简单渲染模型中完全缺失
- **尺寸比与惯性需独立建模**：不能只用单一 St 数概括

## 风险 / 局限

- ⚠️ **二维 DNS**：结论向三维推广需谨慎（三维碰撞几何更复杂）
- ⚠️ **单向耦合**：粒子不影响流场 ⇒ 密集聚集区行为不可靠
- ⚠️ **线性 Stokes 阻力** + 子网格追踪：不处理粒子间相互作用、旋转、非球形
- ⚠️ 收集器是固定圆柱，未考虑运动收集器
- ⚠️ 数值模拟论文，**未涉及渲染**；且 arXiv comment 仅写 "18 pages, 7 figures"，**未标注期刊去向**

## 关联

- [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]]
- [[2026-12-19-Joshi-Koch-Inertial-Slender-Body-Particle-Translation-Rotation-Linear-Velocity-Field]]
- [[2026-12-14-Qiu-Co-DATA-Locality-Aware-Particle-Tracing-GPU]]

## 原始链接

- arXiv: https://arxiv.org/abs/2612.22061
