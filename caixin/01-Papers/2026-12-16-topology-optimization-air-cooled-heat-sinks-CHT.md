---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, ConjugateHeatTransfer, TopologyOptimization, HeatSink, CFD, ExperimentalValidation, AdditiveManufacturing]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.24937
---

# Topology Optimization of Air-Cooled Heat Sinks: Design Strategies, Numerical Simulation, and Experimental Validation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Topology Optimization of Air-Cooled Heat Sinks: Design Strategies, Numerical Simulation, and Experimental Validation |
| **作者** | Serouj Djabraian, Fabian Teichmann, Sebastian Müller |
| **发表** | arXiv 2612.24937v1, 2026-12-15；16 页，10 图，4 表 |
| **链接** | [原文](https://arxiv.org/abs/2612.24937) · [PDF](https://arxiv.org/pdf/2612.24937) |
| **分类** | cs.CE (primary), physics.app-ph, physics.flu-dyn |

---

## 核心贡献

> 纯**热传导**拓扑优化 (TO) 成本远低于全耦合优化，但产出的设计笨重、润湿面积小。本工作量化了这一缺陷，并证明**加入最大长度尺度约束**即可让传导型 TO 在强制对流下与常规板翅/针翅散热器竞争。

1. 从**三种 TO 公式**出发生成 6 个 2D/3D 设计：纯传导、传导+最大长度尺度约束（含 3D 各向异性约束新变体）、传导+均匀对流汇
2. 与 8 个同固相体积分数的基准散热器（板翅、针翅）用**共轭传热 (CHT)** 仿真对比
3. 8 个散热器用 **AlSi12 熔模铸造**制造，在**风洞**中实测，验证仿真与实验的排序一致性
4. 结论：3D 约束设计在几乎相同热阻下把压降降低 **39%**，材料减少 **26%**

---

## 技术方案

### 核心思想

拓扑优化若在目标函数中耦合流动（完整 CFD-in-the-loop），每代设计都要解一次流场，成本极高。纯传导 TO 回避流动，但只能优化"导热路径"，不知道表面对流换热的强弱，结果是**实心块状**设计。

本文的核心洞察：**表面对流换热正比于润湿面积**，而传导 TO 的自然解缺少表面积。通过**约束特征长度**（限制最小杆件直径）可以强制材料分配到细长结构上，从而增加润湿面积。

### 关键技术

| 技术 | 说明 |
|------|------|
| **纯传导 TO** | 仅解热传导方程，成本极低 |
| **最大长度尺度约束** | 限制最小特征尺寸，迫使材料形成细杆 → 增加润湿面积 |
| **各向异性长度尺度约束** | 本文新提出的 3D 变体，允许不同方向不同最小尺度 |
| **均匀对流汇 (uniform convective sink)** | 第三种公式，假设表面有均匀对流边界条件 |
| **共轭传热 (CHT)** | 固体传导 + 流体对流耦合，用于评估阶段 |
| **熔模铸造 (investment casting)** | AlSi12 制造工艺 |
| **风洞实验** | 8 个散热器实测热阻 |
| **Pareto 前沿分析** | 以热阻 vs 压降为双目标 |

### 关键定量结果

| 指标 | 数值 |
|------|------|
| 仿真与实测热阻平均偏差 | **6.8%**（与实验不确定度同量级） |
| 3D 约束设计 vs 无约束设计压降降低 | **39%** |
| 材料减少 | **26%** |
| 热阻变化 | 几乎相同 |

---

## 公式

传热系数依赖润湿面积的对数平均：

$$\overline{Nu} = \frac{\bar{h} L_c}{k_f}, \qquad \Delta T = Q \cdot R_{th}$$

传导 TO 的目标（纯热阻最小化）在引入长度尺度约束 $\ell_{min}$ 后：

$$\min \; R_{th}(\Omega) \quad \text{s.t.} \quad \ell_{min}(\Omega) \ge \ell_{min}, \quad |\Omega| = V_{target}$$

---

## 实验结论

- **数值**: CHT 仿真覆盖 6 个 TO 设计 + 8 个基准散热器
- **实验**: AlSi12 熔模铸造 8 个散热器，风洞测试
- **结果**:
  - **仿真-实验热阻偏差平均 6.8%**，与实验不确定度同量级
  - 实验**复现了设计的排序**（可信度检验通过）
  - **无长度尺度约束**：TO 设计被基准散热器全面超越
  - **有长度尺度约束**：2D 与 3D 设计均落在**热阻-压降 Pareto 前沿**上

---

## 局限性

- 仅空气强制对流（未涉及液冷、泵驱）
- 铸造工艺对小特征尺寸有约束，实际设计可能需放大最小尺度
- 目标函数仍为纯传导，流动只在评估阶段求解（单向耦合）

---

## 相关工作

- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]] — 混合数值-神经方法
- [[2026-12-16-Bayesian-IUQ-coupled-1D-3D-nuclear-STH-CFD]] — CFD 不确定度量化
- [[2026-12-16-EARSM-evaluation-transonic-flow-simulations]] — 工业 CFD 验证方法学

---

## 实现建议

- **实现难度**: 🟡 中 — TO 优化器 + CHT 求解器（可用 OpenFOAM `chtMultiRegionFoam`）+ 铸造/风洞
- **预期性能**: 传导型 TO 单代成本远低于全耦合；CHT 评估仅需对候选设计做一次
- **适用场景**: 电子散热、电池包冷却、紧凑换热器、轻量化散热器设计
- **实践建议**: 优化阶段务必施加最小特征尺寸约束；否则得到的是无法有效散热的实心块
- **开源工具**: OpenFOAM `chtMultiRegionFoam`、OpenMDAO/SNOPT 做优化、nTop/自研做几何处理
