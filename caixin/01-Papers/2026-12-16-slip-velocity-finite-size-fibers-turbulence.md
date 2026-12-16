---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, Turbulence, SlenderBodyTheory, Fibers, Intermittency, Drag, BendingMoment, DNS]
status: processed
agent: caixin
source: https://arxiv.org/abs/2612.24887
---

# Slip velocity of finite-size fibers in turbulence

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Slip velocity of finite-size fibers in turbulence |
| **作者** | Stefano Brizzolara, Helena Schreder, Tristan Auregan, Michelle H. DiBenedetto (TU Wien / Institut de Physique du CNRS) |
| **发表** | arXiv 2612.24887v1, 2026-12-15 |
| **链接** | [原文](https://arxiv.org/abs/2612.24887) · [PDF](https://arxiv.org/pdf/2612.24887) |
| **分类** | physics.flu-dyn (primary) |

---

## 核心贡献

> 首次量化**有限尺寸纤维在湍流中的局部滑移速度**：虽总水动力与力矩为零，细长体的刚体运动无法复现沿轴线的非线性速度梯度，导致纤维**局部**跟不上流体。

1. 定义局部滑移速度并给出**纵向/横向滑移方差的解析表达式**（以二阶速度结构函数表示）
2. 惯性区标度：滑移方差随纤维长度的 **2/3 次幂**律增长
3. 关键推论：固定直径下增大纤维长度将**最终破坏小滑移雷诺数假设**，从而使 SBT 的局部线性阻力近似失效
4. 揭示分布式横向载荷在**刚性纤维极限下仍产生有限的内部弯矩**，并给出其均方剖面与惯性区标度
5. DNS 验证了滑移方差与均方弯矩的标度及空间剖面

---

## 技术方案

### 核心思想

细长体理论 (Slender Body Theory, SBT) 把纤维视为沿轴线分布的 Stokes 阻力线。但 SBT 的**局部线性阻力假设**要求滑移雷诺数足够小，使得 $u_{\text{slip}}$ 相对局部流速是小的修正。

本文的核心是：**即使总力与总力矩严格为零**，纤维仍无法局部跟随流体——因为流体的非线性速度变化沿中心线是非均匀的，而纤维的刚体运动只能给出均匀的速度场。这个无法匹配的部分就是"滑移"。

### 关键技术

| 技术 | 说明 |
|------|------|
| **细长体理论 (SBT)** | 描述刚性、无惯性细长纤维在湍流中的运动 |
| **局部滑移速度定义** | $\Delta \mathbf{u} = \mathbf{u}_{\text{fiber}} - \mathbf{u}_{\text{fluid}}$，在同一轴向位置逐点比较 |
| **随机取向假设 (random-alignment hypothesis)** | 湍流中纤维取向随机，用于统计平均 |
| **二阶速度结构函数** | 表征湍流脉动，是滑移方差解析式的输入量 |
| **均方内部弯矩** | 分布式横向载荷在刚性纤维内部产生的弯曲应力矩 |
| **直接数值模拟 (DNS)** | 验证标度律与空间剖面 |

### 标度律

惯性区中，滑移方差的标度：

$$\langle (\Delta u)^2 \rangle \propto L^{2/3}$$

其中 $L$ 为纤维长度。这个标度的含义是：**固定直径、增大长度**，滑移速度会相对局部流速越来越大。

---

## 实验结论

- **方法**: 解析推导（随机取向假设 + 二阶结构函数）+ 惯性区 DNS
- **验证**: DNS 确认了滑移速度方差与均方弯矩的**标度关系和空间剖面**（横向与纵向）
- **核心发现**:
  - 滑移方差 ∝ $L^{2/3}$（惯性区）
  - 小滑移雷诺数假设在**纤维足够长时失效** → SBT 局部线性阻力近似不再适用
  - 刚性纤维极限下仍存在**有限的内部弯矩**，其均方剖面有对应惯性区标度

---

## 局限性

- 依赖随机取向假设
- 限于刚性、无惯性纤维（柔性纤维的悬挂与再起振行为未涵盖）
- 惯性区标度依赖 Kolmogorov 律的局部性假设

---

## 相关工作

- [[2026-12-16-3D-stability-ASBL-porous-poroelastic-walls-Squire]] — 边界层稳定性
- [[2026-12-15-particle-collision-multiplicity-inertia-size-ratio]] — 惯性粒子碰撞多重性
- [[2026-12-15-active-rotating-particles-slow-flow]] — 慢流中活性粒子

---

## 实现建议

- **实现难度**: 🟡 中 — 解析式 + 湍流 DNS 后处理
- **预期性能**: 滑移方差的解析预测可直接嵌入 SBT 求解器作为修正项
- **适用场景**: 纤维/毛发动力学、柔性纤维输运、纤维过滤器与空气净化器、复合材料分散相模拟
- **实践提示**: 当 $Re_{\text{slip}} = |\Delta u| d/\nu$ 超过 1 时，SBT 的线性阻力模型需引入非线性阻力修正
- **与 CFD 的结合**: 在 Eulerian-Lagrangian 纤维输运模型（e.g., OPENFOAM `blendedDrag`）中可加入滑移速度的经验标度作为阻力修正
