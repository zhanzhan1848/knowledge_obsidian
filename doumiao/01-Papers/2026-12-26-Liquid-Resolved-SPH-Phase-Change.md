---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, fluid-rendering, SPH, particle-system, phase-change, free-surface, conjugate-heat-transfer, level-set, vapor-modelling, real-time-simulation]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.40875
---

# A liquid-resolved SPH framework with lumped vapour modelling for heat-flux-driven phase change and conjugate heat transfer

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A liquid-resolved SPH framework with lumped vapour modelling for heat-flux-driven phase change and conjugate heat transfer |
| **作者** | Samuel Akatchi Ahizi, Miguel Alfonso Mendez |
| **发表** | arXiv preprint (physics.flu-dyn, physics.comp-ph), 2026-12-24 · 投稿至 *Computer Methods in Applied Mechanics and Engineering* (CMAME) |
| **链接** | [原文](https://arxiv.org/abs/2612.40875) |
| **DOI** | arXiv:2612.40875 |
| **代码** | 摘要未提供（待补充） |

---

## 核心贡献

> **提出混合式 Lagrangian 框架：液体侧用弱可压缩 SPH 解析、蒸汽侧用集总热力学模型描述，在饱和界面处做能量平衡求相变率——在保持粒子数与质量守恒（等质量粒子）的前提下，实现热流驱动的自由液面相变与共轭传热。**

1. **混合 Lagrangian 分解**：液体流动 + 壁面共轭传热由**弱可压缩 SPH** 解析；蒸汽侧不求解 Navier-Stokes，而用**集总（lumped）热力学模型**描述。
2. **界面能量平衡定相变速率**：在饱和界面上做能量平衡，得到相变率；由此产生的质量变化**均匀分配到液体粒子**，保持**固定数量的等质量粒子**（不增删粒子）。
3. **修正热源保证能量一致**：引入 corrective heat source，使显热（sensible energy）平衡闭合，避免相变过程的能量漂移。
4. **自由液面面积估计的新方法**：用**局部切向粒子密度**估计自由液面面积，把 sloshing 基准中的平均面积估计误差从 **51% 降到 0.3%**（约 170× 改善）。

---

## 技术方案

### 核心思想

**要解决的问题**：热流驱动的相变（沸腾/冷凝）在图形学中极少被完整实现——因为真正的两相流模拟代价高昂：需要同时解析液体、蒸汽、界面、以及相变潜热，而蒸汽域往往占据绝大部分空间（低效）。

**本文的解法（混合建模）**：

```
        ┌─────────────────────────────────────────────┐
        │              饱和界面（interface）            │
        │   能量平衡 → 相变率 ṁ_phase-change            │
        └────────┬──────────────────────┬───────────────┘
                 │                      │
    ┌────────────▼───────────┐  ┌───────▼───────────────┐
    │   液体侧：弱可压缩 SPH  │  │  蒸汽侧：集总热力学模型 │
    │   （解析流动 + 壁面共轭  │  │  （压力/温度/质量 lumped │
    │     传热）              │  │    状态，不解 NS 方程）   │
    │   等质量粒子，固定数量  │  │                        │
    └────────────────────────┘  └────────────────────────┘
```

**关键设计理念**：
- **等质量粒子（equal-mass particles）**：相变时液体质量会变，但**粒子数固定**、每个粒子质量恒定。这样做的好处是避免传统变质量 SPH 中粒子增删带来的邻域搜索失效、密度估计跳变、以及渲染端的粒子索引不稳定。
- **相变质量均匀再分配**：由相变率得到总质量变化 $\Delta m$，均匀分摊到所有液体粒子上 → 全体粒子同步增减质量，密度场连续。
- **集总蒸汽模型**：蒸汽侧只跟踪集总状态（总质量、总能量、压力、温度），通过自然对流关联式（如 Nusselt 型）计算界面传热系数，**不求解蒸汽侧动量方程**。

### 关键技术

| 技术 | 说明 |
|------|------|
| **弱可压缩 SPH** | 液体流动求解器；弱可压缩近似允许稳定的时间步长，兼顾精度与实时性 |
| **集总蒸汽热力学模型** | 蒸汽侧以 lumped 状态方程 + 自然对流换热关联式近似，省去蒸汽域的 N-S 求解 |
| **界面能量平衡** | 在饱和界面处由能量守恒推导相变率 $\dot{m} = \dot{Q}/\Delta h_{fg}$ 形式 |
| **等质量粒子 + 均匀质量再分配** | 相变质量变化均匀分摊，保持粒子数固定与密度场平滑 |
| **修正热源 (corrective heat source)** | 补偿再分配过程带来的显热不守恒，保证全局能量一致 |
| **切向粒子密度自由液面估计** | 用局部切向粒子密度（而非体积法/曲率法）估计自由液面面积，误差 51% → 0.3% |
| **共轭传热 (CHT)** | SPH 粒子同时承担流体与固体壁面的导热/对流换热，天然耦合 |

### 与渲染的关联

- **蒸汽渲染**：本文的集总蒸汽模型**天然对应渲染中的"雾/烟团"代理几何**——蒸汽域不需要真实网格，只要知道密度场与位置，就能用体积渲染或粒子 sprite 绘制。这是"物理解算器 → 渲染代理"的典型映射。
- **等质量粒子策略对 GPU 粒子渲染极其友好**：粒子数固定 → 渲染端可以用**静态 buffer + 索引复用**，无需处理粒子生灭，间接绘制（indirect draw）可以零重建开销。
- **自由液面面积估计**：面积估计是**泡沫/飞溅渲染遮罩**（foam mask）的关键输入——该方法 170× 的误差改善直接转化为泡沫覆盖范围的渲染精度。
- **修正热源**：能量一致性保证长时间模拟后烟雾/蒸汽的**亮度积分不漂移**，避免渲染中"越跑越亮/越跑越暗"的伪影。

---

## 公式

```math
\text{界面能量平衡 → 相变率:}\quad
\dot{m}_{\rm pc} \;=\; \frac{\dot{Q}_{\rm interface}}{h_{fg}},
\qquad h_{fg} = h_g - h_f
```

```math
\text{粒子质量均匀再分配（粒子数固定）:}\quad
\Delta m_i \;=\; \frac{\Delta m_{\rm total}}{N_p},
\qquad \forall i = 1,\dots,N_p,
\qquad m_i = m_0 + \Delta m_i
```

```math
\text{显热平衡修正:}\quad
\dot{Q}_{\rm corr}
= \dot{Q}_{\rm phase}
- \sum_{i=1}^{N_p} \frac{dm_i}{dt}\,c_p\,T_i
```

```math
\text{自由液面面积估计（局部切向粒子密度）:}\quad
A_{\rm fs} \;\approx\; \sum_{i \in \mathcal{N}_{\rm fs}}
\frac{m_i}{\rho_i^{\rm fs}}\, c_{\rm tang},
\qquad
\text{误差: } 51\% \;\to\; 0.3\%
```

---

## 代码片段

```python
# 概念伪代码：SPH 相变主循环
for step in range(n_steps):
    # --- 1. 液体侧：弱可压缩 SPH 推进 ---
    dens = sph_density(particles)                  # 核密度估计
    press = weakly_compressible_equation_of_state(dens, rho0, c_sound)
    sph_momentum_update(particles, press, gravity, dt)

    # --- 2. 壁面共轭传热：固体壁面换热 ---
    q_wall = conjugate_heat_transfer(particles, walls, thermal_props)
    for p in particles:
        p.T += q_wall[i] * dt / (p.mass * p.heat_capacity)

    # --- 3. 界面能量平衡 → 相变率 ---
    q_interface = interface_energy_balance(particles, interface_particles)
    mdot_pc = q_interface / latent_heat_of_vaporization

    # --- 4. 等质量粒子：均匀再分配（粒子数不变） ---
    dm_total = mdot_pc * dt
    dm_each = dm_total / len(particles)
    for p in particles:
        p.mass += dm_each

    # --- 5. 修正热源：保证显热平衡闭合 ---
    q_corr = correct_sensible_energy_balance(particles, dm_each, dt)
    for p in particles:
        p.T += q_corr[i] * dt / (p.mass * p.heat_capacity)

    # --- 6. 蒸汽侧：集总热力学模型（不解 NS） ---
    vapor.update_lumped_state(mdot_pc, q_interface, dt,
                              natural_convection_correlation=h_nu)

    # --- 7. 自由液面面积估计（供泡沫/飞溅渲染遮罩使用） ---
    A_fs = estimate_free_surface_area(particles, method="tangential_density")

    advance_particles(particles, dt)
```

---

## 实验结论

- **基准场景（5 个）**: 等温 sloshing、浮力驱动通道流、非等温 falling film、壁面-ullage 换热、封闭系统热力学弛豫
- **液氮罐实验验证**: 包含自加压（self-pressurisation）、主动加压（active pressurisation）、热弛豫三个阶段
- **关键结果**:
  - **Sloshing 自由液面面积估计**：平均误差 **51% → 0.3%**（约 170× 改善）
  - **Evaporating film**：预测液体质量与瞬态一维解的 RMS 偏差仅 **初始液体质量的 0.17%**
  - **液氮罐**：基线（未修正自然对流关联式）低估终压 **5.1 kPa**；同化实测压力 + 重构的平均蒸汽温度后，**RMS 误差降至 0.54 kPa 与 0.07 K**

---

## 局限性

- 蒸汽侧为集总近似，**不解析蒸汽内部的精细结构**（湍流、羽流细节），不适用于需要蒸汽形态可视化的场景
- 依赖自然对流关联式（Nusselt 型），**相变剧烈或强湍流工况下精度下降**——实验显示基线的 5.1 kPa 误差正源于此
- 弱可压缩假设使**马赫数受限**，强冲击/剧烈界面变形（爆炸性沸腾）场景不适用
- 等质量粒子 + 均匀再分配意味着**局部相变的空间分辨被抹平**，界面处局部密实化/稀疏化被牺牲
- 摘要未提供 GPU 实现与性能数据，实时性未评估

---

## 相关工作

- [[Implicit velocity projection method for incompressible SPH fluids]]
- [[Reduced-Order Smoke Animation with Immersed-Boundary Forcing]]
- [[Unified Simulation of Lagrangian Particle Dynamics via Transformer]]
- [[SPH 不可压缩求解器]]
- [[自由液面重构与泡沫生成]]
- [[GPU 粒子渲染管线]]

---

## 实现建议

- **实现难度**: 高（需实现 SPH + 相变能量平衡 + 集总蒸汽 + CHT 四层耦合）
- **预期性能**: 液体侧 SPH 可 GPU 化，粒子数固定利于间接绘制；蒸汽侧集总模型几乎零开销。论文未给出性能数据，需自行 benchmark
- **适用场景**: 实时蒸发/冷凝特效（液氮罐、化学实验可视化）、**蒸汽作为烟雾渲染代理**的物理驱动方案、节能/压力容器教学仿真
- **对渲染管线的主要价值**: 提供了一套"物理解算结果 → 体积渲染代理"的完整映射范式，且等质量粒子设计对 GPU 渲染端零负担
