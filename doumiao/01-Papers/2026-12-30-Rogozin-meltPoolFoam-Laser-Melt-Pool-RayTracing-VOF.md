---
type: paper
created: 2026-12-30
updated: 2026-12-30
tags: [paper, fluid-rendering, volume-rendering, ray-tracing, VOF, OpenFOAM, free-surface, laser-melting, melt-pool, OpenFOAM-solver, open-source, physics.comp-ph]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.46310
---

# meltPoolFoam: An Open-Source Solver for the Simulation of Melt Pool Dynamics and Material Redistribution in Laser Melting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | meltPoolFoam: An open-source solver for the simulation of melt pool dynamics and material redistribution in laser melting |
| **作者** | Oleg Rogozin (提交者) 等 |
| **发表** | arXiv preprint (physics.comp-ph)，2026-12-29 提交 · 35 页 18 图 |
| **链接** | [arXiv](https://arxiv.org/abs/2612.46310) · [PDF](https://arxiv.org/pdf/2612.46310) · [HTML](https://arxiv.org/html/2612.46310v1) |
| **DOI** | 10.48550/arXiv.2612.46310 (arXiv-issued, pending registration) |
| **代码** | 论文声明 solver 源码公开（OpenFOAM-based），社区协作开发 |

---

## 核心贡献

> **把「光线追踪」算法与「几何体积流 (geometric VOF)」方法紧耦合，用于捕捉激光束在重建自由表面上的传播与多次反射** —— 这是本文最值得图形学侧关注的一点：它把渲染领域成熟的 ray tracing 手法直接移植进了自由表面流体求解器内部。

1. **蒸发主导区 (evaporation-dominated)**：激光焊接、粉末床熔覆 (powder bed fusion) 场景
   - 提出**新的 ray-tracing 算法**，与几何 VOF 方法**紧耦合 (tightly coupled)**；
   - 追踪光束在**重建的自由表面**上的传播与**多次反射**；
   - 通过**次表面温度重建 (sub-surface temperature reconstruction)** 精确评估界面温度。
2. **界面温度驱动的物理量**：界面温度决定**反冲压力 (recoil pressure)** 与**蒸发冷却 (evaporative cooling)** —— 温度精度直接决定熔池形态的物理保真度。
3. **热毛细主导区 (thermocapillary-dominated)**：激光抛光、重熔结构化场景
   - 温度相关密度 + 专门的**质量修正流程 (mass-correction procedure)**；
   - 先进的**曲率评估方法 (advanced curvature evaluation)**，解析**微米级表面形变**。
4. **开源 + 实验验证**：三种合金的脉冲/单道/多道激光熔覆实验数据对照，覆盖两个主导区。

---

## 技术方案

### 核心思想

激光熔化过程的三重耦合：

$$
\text{激光束} \xrightarrow{\text{ray tracing}} \text{界面热流} \xrightarrow{\text{温度场}} \text{反冲压力} + \text{蒸发冷却} \xrightarrow{\text{动量/质量}} \text{自由表面形变}
$$

传统做法把光束能量**简化为边界条件**（给定的表面热通量分布），不追踪光束本身在凹形液池内的多次反射 —— 这在深坑、飞溅遮挡时会严重失真。

本文的做法：
- 用**几何 VOF (geometric volume-of-fluid)** 表示熔池自由表面（**piecewise-constant 的几何界面，而非 level set**）；
- 在每个时间步，把**光线追踪器**与 VOF 界面几何耦合：射线追踪重建的自由表面，求解光束路径与多次反射；
- 能量沉积 → 次表面温度重建 → 界面温度 → 驱动反冲压力与蒸发冷却。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Ray-tracing ↔ Geometric VOF 紧耦合** | 光线在**重建的自由表面**上做多次反射；这是本文最可迁移到图形学的部分 |
| **几何 VOF (MACH)** | 用平面切割（plane-cut）重建界面，比 level set 更锐利，适合微米级形变 |
| **次表面温度重建** | 从界面热流反推次表面温度分布，得到界面温度 |
| **反冲压力 + 蒸发冷却** | 界面温度 → 蒸发质量流率 → 反冲压力项（Knudsen 效应） |
| **温度相关密度 + 质量修正** | 热毛细主导区下密度随温度变化，引入专门质量守恒修正 |
| **高级曲率评估** | 几何 VOF 的曲率计算对界面锯齿敏感，需专门算法 |

### 与渲染技术的关联（豆苗视角）

- **ray tracing inside a fluid solver**：本文的 ray tracing 只处理「一次能量传递 + 反射」，不是路径追踪。但方法论可迁移到**火焰/烟雾的多次散射**（在体积渲染里做多次反射的 light tracing）。
- **几何 VOF ↔ 几何式体积渲染**：MACH 的 plane-cut 重建与 **Dual Contouring / Surface Nets** 同源。若要把 VDB/烟雾网格实时渲染成带锐利界面的形态，"几何 VOF 式重建"是一种可行路线。
- **次表面温度重建** 与 [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] 中的体积光照思路可交叉参考。

---

## 公式

```math
\text{界面热通量}:\quad \mathbf{q}_{int} = \int_{\Omega} \mathbf{I}_{beam}(\mathbf{x})\, \mathbf{n}\, dA
```

```math
\text{蒸发冷却}:\quad \dot{m}_{evap} \propto P_{sat}(T_{int}) \cdot f(\mathbf{u})
```

```math
\text{反冲压力}:\quad p_{recoil} \propto P_{sat}(T_{int})^{2/3}
```

---

## 实验结论

- **数据集**：三种合金的脉冲 / 单道 / 多道激光熔融实验数据
- **基线**：实验测量值
- **结果**：
  - 覆盖**热毛细主导**与**蒸发主导**两个区制；
  - 成功解析**微米级表面形变**（热毛细区）；
  - 源码公开，可独立使用与社区协作开发。

---

## 局限性

- 强依赖 OpenFOAM 生态，移植到实时渲染管线成本高；
- 面向**工业激光加工**（尺度为 mm~µm，帧率为离线），非实时；
- 多次反射 ray tracing 在深凹液池处开销可能急剧上升；
- 几何 VOF 的界面锯齿在强曲率区（熔池底部）仍需曲率修正。

---

## 相关工作

- [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — 两相流 Best Paper，路径追踪/几何界面互补
- [[2026-12-10-Li-Cai-Liu-VolGauss-Compact-Gaussian-Volume-Visualization]] — 紧凑高斯体积可视化
- [[2026-12-11-Szu-Tu-Wu-Chang-Syu-Liu-Chao-Liu-VITRO-Gaussian-Ray-Tracing-Refractive-Containers]] — 高斯光线追踪
- [[2026-11-05-Zhang-Cai-Huang-Ren-GauSmoke-Hybrid-Physics-Optical-Gaussian-Splatting]] — 高斯烟雾

---

## 实现建议

- **实现难度**：高（需完整 CFD + 光线追踪耦合，非实时）
- **预期性能**：离线；工业级精度
- **适用场景**：
  - 工业过程仿真 / 增材制造；
  - **对图形学的可借鉴点**：「几何 VOF 界面重建 + ray tracing 能量耦合」是流体渲染中少见的组合，值得在**火焰/烟雾多次散射**中尝试；
  - 属 **caixin（流体力学）** 领域边界更多，但「ray tracing 用于自由表面耦合」这一手法具有跨域价值。
