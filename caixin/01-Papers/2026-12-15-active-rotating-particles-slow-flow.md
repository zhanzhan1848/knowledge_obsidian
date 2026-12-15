---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, ActiveParticles, JefferyOrbit, Hydrodynamics, LowReynolds, Rotation]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.21813
---

# The emergent dynamics of actively rotating particles in slow flow

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | The emergent dynamics of actively rotating particles in slow flow |
| **arXiv ID** | 2612.21813v1 |
| **作者** | Sara Drummond-Curtis, Benjamin J. Walker, Mohit P. Dalwadi |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.21813) |
| **PDF** | https://arxiv.org/pdf/2612.21813 |
| **代码** | 未提供 |

---

## 核心贡献

> 识别出慢粘性背景流与周期性自转活性刚体相互作用的**正确共动系**，证明粗粒化取向动力学普遍落入**广义 Jeffery 方程**类，有效形状矩阵为相应旋转下的**周期平均**，统一并推广了多项仅限特定几何与动力学场景的近期研究。

1. **正确共动系识别**：找出并分析应取平均的正确共动参考系（这是以往研究受限的根源）
2. **普遍性定理**：粗粒化取向动力学属于**被动粒子可能行为**的类别
3. **有效形状矩阵**：为相应旋转下的**周期平均**
4. **广义 Jeffery 方程**：平均取向动力学**普遍落入同一流场的广义 Jeffery 方程**
5. **统一多项研究**：统一并推广多项因方法论限制而局限于特定几何/动力学场景的近期工作
6. **对称性洞见**：说明活性**如何提升或降低**被动粒子的流体动力学对称性

---

## 控制方程

**低 Re 流动中的被动非球形粒子**（广义 Jeffery 方程）：

$$\dot{\mathbf{A}} = \frac{\mathrm{St}}{2}(\mathbf{S}\mathbf{A} - \mathbf{A}\mathbf{S}) + \frac{\mathrm{St}}{2}\mathbf{A}\mathbf{A}^T\mathbf{C} - \frac{\mathrm{St}}{2}\mathbf{C}\mathbf{A}\mathbf{A}^T$$

其中 $\mathbf{S} = \frac{1}{2}(\nabla\mathbf{u} + \nabla\mathbf{u}^T)$ 为应变率张量，$\mathbf{C} = \frac{1}{2}(\nabla\mathbf{u} - \nabla\mathbf{u}^T)$ 为旋转率张量，$\mathbf{A}$ 为形状张量。

**活性粒子**：刚体以周期（但任意）时变方式自转：

$$\mathbf{Q}(t) \in SO(3),\qquad \mathbf{Q}(t+T) = \mathbf{Q}(t)$$

**正确共动系**：以粒子的旋转相位 $\phi(t)$ 为参考旋转的坐标系

$$\tilde{\mathbf{x}} = R_z(\phi(t))\,(\mathbf{x} - \mathbf{x}_p(t))$$

**有效形状矩阵**（周期平均）：

$$\overline{\mathbf{A}}_{\rm eff} = \frac{1}{T}\int_0^T R(\phi(t))^T\, \mathbf{A}\, R(\phi(t))\, dt$$

---

## 数值方法

- **离散化**：解析推导 + 数值验证
- **求解器**：共动系中求解广义 Jeffery 方程并取周期平均；比较活性与被动情形的轨迹
- **稳定性**：
  - 低 Re 假设（Stokes 流动，惯性可忽略）
  - 周期平均消除快速自转（分离时间尺度），仅保留慢取向动力学
- **有效性条件**：背景流为"慢"（相对自转周期），自转周期性为唯一要求（形状任意）

---

## 计算成本

- **网格需求**：无需网格（解析/低维）
- **时间步长**：周期平均需覆盖至少一个自转周期
- **并行性**：完全并行、O(1)
- **扩展性**：可作为粗粒化嵌入多颗粒流或主动物质模拟的**子模型**

---

## 实验结论

- **数据集**：解析流场下的活性与被动粒子对比
- **基线**：被动粒子广义 Jeffery 方程；仅限特定几何的近期研究
- **结果**：
  - 活性粒子的平均取向动力学**普遍**满足相同流场中的广义 Jeffery 方程
  - 有效形状矩阵 = 适当旋转下的周期平均
  - 活性**提升或降低**被动粒子的流体动力学对称性（视具体情况）
  - 统一了多项此前受限的研究结果

---

## 局限性

- 严格低 Re（Stokes 流），有限惯性未覆盖
- 背景流需相对自转"慢"，快流需重新推导
- 仅处理刚体自转（不涵盖形变、伸缩活性体）
- 周期自转假设（准周期性或随机自转需推广）

---

## 相关工作

- [[2026-12-15-particle-collision-multiplicity-inertia-size-ratio]]
- [[2026-12-15-online-ML-DMS-rarefied-gas-collision-model]]

## 实现建议

- **实现难度**：✅ 推荐实现 — 低维解析工具，可作为粗粒化子模型嵌入主动物质/胶体模拟
- **预期性能**：O(1)，开销可忽略
- **适用场景**：细菌鞭毛驱动游动、微生物悬浮液、磁性/螺旋胶体的粗粒化建模；可解释活性如何改变被动粒子的取向统计
