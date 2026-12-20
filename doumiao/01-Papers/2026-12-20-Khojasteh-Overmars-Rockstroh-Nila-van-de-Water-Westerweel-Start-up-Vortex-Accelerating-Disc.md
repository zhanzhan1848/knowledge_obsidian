---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, fluid-rendering, vortex, lagrangian-coherent-structures, particle-tracking, start-up-vortex, physics.flu-dyn]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.29109
arxiv_url: https://arxiv.org/abs/2612.29109
source: arXiv physics.flu-dyn
published: 2026-12-17
authors: [Ali R. Khojasteh, Edwin Overmars, Thomas Rockstroh, Alex Nila, Willem van de Water, Jerry Westerweel]
venue: arXiv preprint (2026-12-17)
---

# Start-up Vortex at the Edge of an Accelerating Disc

> **「启动涡环」的形成机制被重新解剖：不是一次性获得环量，而是分两阶段 —— 先在细核中累积平均涡量，再以远快于粘性扩散的速率增厚涡核。对做涡/尾流渲染的人，这给出了可复现的涡核生长时序。**

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Start-up vortex at the edge of an accelerating disc |
| **作者** | Ali R. Khojasteh, Edwin Overmars, Thomas Rockstroh, Alex Nila, Willem van de Water, Jerry Westerweel（TU Delft / 实验流体力学） |
| **发表** | arXiv 2026-12-17（physics.flu-dyn） |
| **链接** | [arXiv:2612.29109](https://arxiv.org/abs/2612.29109) |

---

## 问题

经典起动涡（starting vortex）研究通常假设**冲击式起动（impulsive start）**。本文研究更现实的**恒定加加速度（constant jerk）起动** —— 加速度的变化率恒定，因此起动**从不是冲击性的**。

已知的**形成数（formation number）**给出涡环达到最大环量的行进距离，但**不说明环量是如何被储存的**。

---

## 核心贡献

> **一句话总结：用三维拉格朗日粒子追踪跟踪启动涡环，揭示环量获取是「两阶段」过程，并给出动量输运的**平流 vs 扩散**分解及其拉格朗日相干结构屏障。**

1. **三维拉格朗日粒子追踪**：在时空中跟随启动涡，覆盖**五种 jerk 值**。
2. **尺度律**：**同一瞬时 Reynolds 数**下，不同 jerk 的尾随环量**不同**；但**用 jerk 标度后，运动路径完全一致** ⇒ 存在清晰的标度律。
3. **两阶段环量获取**（核心发现）：
   - **第一阶段**：涡核**平均涡量上升**，而涡核**保持细**（thin core）
   - **第二阶段**：涡核以**近似恒定的平均涡量**增厚，且**增速远快于粘性扩散所能造成的展宽**
   - **两个阶段都发生在 pinch-off（涡环脱落）之前**
4. **动量通量分解**：区分**平流动量通量**与**扩散动量通量**，并给出各自的**拉格朗日屏障**（Lagrangian coherent structures）。
   - 第一阶段后不久：**扩散通量的环/盘比达到峰值**，平流通量的环/盘比**稳定在平台**
   - **扩散屏障包裹涡核**；**平流屏障把圆盘与涡环一起包为单一结构**

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| **三维拉格朗日粒子追踪** | 非侵入式跟踪启动涡的时空调运 |
| **Jerk 标度律** | 用加加速度归一化 ⇒ 不同 jerk 的涡运动路径重合 |
| **环量 / 涡核动量分析** | 追踪环量与平均涡量的演化，划分两阶段 |
| **平流 vs 扩散动量通量分解** | 分离两种输运机制 |
| **拉格朗日相干结构（LCS）** | 计算并可视化两类屏障 |

---

## 关键洞察

1. **⭐「两阶段」模式可直接用于尾流/涡渲染的动画设计**：早期阶段表现为**涡核涡量集中**（视觉上是细而亮的涡丝），后期阶段表现为**涡核展厚**（弥散、卷起）。若直接用噪声湍流代替，用户会看到没有这种「先聚后散」结构的涡。
2. **jerk 标度律**给出了参数化工具：只需指定 jerk（而非完整时程）即可复现涡环运动路径。
3. **扩散相干屏障包裹涡核** ⇒ 涡核是一个被「隔离」的物质区域 —— 这解释了为何其平均涡量能保持近恒定（质量/涡量守恒于屏障内）。
4. **平流屏障把盘与环统一** ⇒ 盘-涡相互作用区是一个连贯的物质团，渲染时该区域不宜分离处理。

---

## 实验结论

- **实验**：五种 jerk 值的恒定 jerk 起动；三维拉格朗日粒子追踪
- **结果**：
  - 同瞬时 Re 下环量随 jerk 变化；**jerk 标度后路径一致**
  - 涡核平均涡量对所有 jerk 几乎走同一条路径
  - **两阶段环量获取**均发生在 pinch-off 之前
  - 扩散通量环/盘比在第一阶段后达峰，平流通量比值进入平台

---

## 局限性

- 场景特定（加速圆盘起动），结论对一般复杂几何的泛化性需验证。
- 实验 Re 范围有限（摘要未给出具体范围）。
- 纯实验流体力学，无渲染或数值方法贡献 ⇒ 对渲染是**物理规律参考**而非直接算法。

---

## 实现建议

- **实现难度**：🟢 低（作为**物理参考/校验基准**使用）
- **预期性能**：不适用（非算法论文）
- **适用场景**：
  - ✅ **尾流/涡渲染的参数化**：用 jerk 标度律 + 两阶段时序驱动程序化涡动画
  - ✅ 流体模拟器的**物理校验用例**（起动涡是最经典的基准流场之一）
  - ✅ 文档化「细核→厚核」视觉演化，用于指导湍流噪声模型的时序调制

---

## 相关工作

- [[2026-12-19-Teaca-Geometry-of-Turbulence-Clifford-Algebra-Scale-Explicit]] — Clifford 代数 + 5D 光锥湍流，尺度作为第 5 坐标
- [[2026-12-19-Elmestikawy-Chandran-Kandari-Hausmann-Blais-vanWachem-Equivariant-Hydrodynamic-Force-Model-Volume-Filtered-EL]] — 等变流体力学力模型（体积过滤）
- [[2026-12-19-Hickling-Sirignano-MacArt-Data-Free-SGS-Models-Online-Germano-Learning]] — 零数据在线 SGS 模型
- [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] — SA2026 Best Paper，开放边界 Poisson

## 相关概念

- [[Starting Vortex]] — 启动涡
- [[Lagrangian Coherent Structures]] — 拉格朗日相干结构
- [[Particle Tracking Velocimetry]] — 粒子追踪测速
- [[Vorticity Dynamics]] — 涡量动力学
- [[Formation Number]] — 涡环形成数
