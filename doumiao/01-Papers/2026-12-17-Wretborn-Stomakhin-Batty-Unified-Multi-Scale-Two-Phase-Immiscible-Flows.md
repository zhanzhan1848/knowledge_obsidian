---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, fluid-rendering, two-phase-flow, level-set, multi-scale, sigma-graph-asia-2026, best-paper, vfx, surface-tension, waterfall, foam, spray]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3842566
---

# A Unified Multi-scale Method for Simulating Two-phase Immiscible Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Unified Multi-scale Method for Simulating Two-phase Immiscible Flows |
| **作者** | Joel Wretborn (Wētā FX / University of Waterloo), Alexey Stomakhin (University of Waterloo), Christopher Batty (University of Waterloo) |
| **发表** | **SIGGRAPH Asia 2026 技术论文 Best Paper Award** · 2026-12-01~04 · ACM DOI 10.1145/3842566 |
| **链接** | [ACM](https://doi.org/10.1145/3842566) · [作者 PDF](https://joel.wbn.se/files/Publication-MixtureIntegrator/a-unified-multiscale-method-for-simulating-twophase-immiscible-flows.pdf) · [项目页](https://alexey.stomakhin.com/research/unifluids.html) · [schedule](https://sa2026.conference-schedule.org/?post_type=page&p=15&id=papers_2156&sess=sess157) |
| **DOI** | 10.1145/3842566 |
| **代码** | 论文未公开（参考实现基于 Wētā FX 内部管线）；相关开源 [[2026-11-05-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]] |
| **关联笔记** | [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] · [[2026-12-14-Dirichlet-Splatting-Wave-Inverse-Problems]] · [[2026-12-14-SIGGRAPH-Asia-2026-Awards-Fluid-Rendering-Review]] |

---

## 核心贡献

> **一个求解器同时覆盖「网格可分辨的大尺度分层流」和「亚网格的分散流（泡沫/飞溅）」**——不需要切换到第二套 solver，这是 SIGGRAPH Asia 2026 Best Paper。

1. **混合两流体 (two-fluid mixture) 公式 + 共享 Eulerian 网格**：
   - 相分数 (phase fraction) 用 **Lagrangian material points** 表示（粒子携带相分数，随流场平流）；
   - 底层速度场仍是共享的 Eulerian 网格。
2. **把既有的相间力闭合模型 (closure models) 适配到该混合框架**：
   - 关键在于让**体积耦合力 (volumetric coupling forces)** 能在**分层态（stratified）**与**分散态（dispersed）**之间**平滑过渡**；
   - 传统做法是：分层用 level set / VOF，泡沫飞溅另起一个 SPH 或粒子 solver —— 两套系统之间要么来回切换、要么接缝处不稳定。本文用同一套力闭合同时覆盖两种状态。
3. **强耦合压力投影 (strongly coupled pressure projection)**：
   - 体积耦合力与压力项**联合求解**（jointly integrated in a pressure projection），而不是先算流再投影的分裂式；
   - 收益：**大时间步下仍然稳定**（stable under large time steps），且在高度动态场景（airplane waterbombing、大气泡破裂）中不炸。

### 创新点提炼（对我方知识库的价值）

| 维度 | 传统做法 | 本文做法 |
|---|---|---|
| 泡沫/飞溅 | 独立 SPH / 粒子 solver，结果与主 solver 接缝处常爆 | 同一混合框架内自然涌现 |
| 尺度处理 | 大尺度分层 + 小尺度分散，两套分辨率 | 单一 multi-scale 离散化 |
| 压力耦合 | 分裂式（算完力再投影） | 强耦合投影，力在投影内一起积分 |
| 时间步 | 需要小 dt 保稳 | 大 dt 稳定 |

---

## 技术方案

### 核心思想

两流体混合公式，本质是**把「相间交换力」写成依赖「相分数 + 速度差 + 表面张力尺度」的统一闭合式**：

- 当相分数在网格上**平滑过渡**（界面宽度 >> 网格尺寸）→ 闭合式退化为**分层（stratified）**行为；
- 当相分数在网格上**强烈混合**（界面宽度 << 网格尺寸）→ 闭合式退化为**分散（dispersed）**行为；
- 两者之间**连续插值**，无需分支判断。

```
共享 Eulerian 网格：
  u, p  (速度 / 压力)
  φ    (相分数，由 Lagrangian material points 平流携带)
       ↓
  closure model → 相间耦合力 (volumetric coupling forces)
       ↓
  强耦合压力投影：∇·(ρu) = 0  与  力项 同时求解
       ↓
  分层态 ⇄ 分散态 （同一套方程，平滑过渡）
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **Two-fluid mixture formulation** | 两相各自有速度，通过交换力耦合；密度比可极高（水/空气） |
| **Lagrangian material points** | 相分数不做欧拉平流，而是用粒子携带 → 避免亚网格相分数被数值耗散抹平，泡沫/飞溅能存活 |
| **Adapted closure models** | 把已知的相间力闭合模型（表面张力、阻力、浮力）改写以适配混合框架；这是让分层/分散共存的枢纽 |
| **Strongly coupled pressure projection** | 耦合力进入压力投影内部一起积分 → 大 dt 稳定 |
| **Multi-scale discretization** | 单一离散化覆盖从瀑布到飞溅的尺度跨度 |

---

## 公式

```math
% 状态方程：两相混合（相分数 φ 由 Lagrangian points 携带）
\frac{\partial \phi}{\partial t} + \mathbf{u}\cdot\nabla \phi = 0
\quad\text{(φ 随 material points 平流，而非欧拉式输运)}

% 相间耦合力（含闭合模型）
\mathbf{F}_{\text{coupling}}
= \underbrace{\mathbf{F}_{\text{surface}}}_{\text{表面张力/界面}}
+ \underbrace{\mathbf{F}_{\text{drag}}}_{\text{阻力：v}_{1}-\text{v}_{2}}
+ \underbrace{\mathbf{F}_{\text{buoyancy}}}_{\text{浮力：}\rho_1-\rho_2}
+ \underbrace{\mathbf{F}_{\text{dispersed}}}_{\text{亚网格分散态附加项}}

% 强耦合压力投影：耦合力与压力同时求解（联合积分）
\begin{cases}
\rho\,\mathbf{u}^{n+1} = \rho\,\mathbf{u}^{*} - \nabla p^{n+1}\,\Delta t + \mathbf{F}_{\text{coupling}}\,\Delta t\\
\nabla\cdot\mathbf{u}^{n+1} = 0
\end{cases}
```

> 注：以上为基于论文摘要的**概念性形式化表达**，非原文逐字公式；具体闭合模型系数与离散化细节需查阅 ACM 全文。

---

## 代码片段

```python
# 概念伪代码：混合求解器的相分数处理
# 关键设计：φ 不做欧拉平流，由 Lagrangian material points 携带

class HybridTwoFluidSolver:
    def __init__(self, grid, material_points, closure_model):
        self.grid = grid                 # 共享 Eulerian 网格 (u, p)
        self.points = material_points    # 携带相分数的 Lagrangian points
        self.closure = closure_model     # 适配后的相间力闭合模型

    def advect_phase_fraction(self, dt):
        # 相分数随粒子平流 -> 亚网格混合不会数值耗散
        for p in self.points:
            p.x = self.grid.sample_velocity(p.x) * dt + p.x
            p.phi = self.closure.renormalize(p.phi)   # 保持 [0,1]

    def compute_coupling_forces(self):
        # 同一个 closure 同时给出分层态与分散态的力，靠相分数梯度尺度平滑切换
        return self.closure.forces(self.grid, self.points)

    def project(self, dt):
        # 强耦合：耦合力在压力投影内部一起积分 -> 大 dt 稳定
        forces = self.compute_coupling_forces()
        self.grid.solve_pressure_projection(
            rhs_forces=forces,
            dt=dt,
            coupled=True,      # NOT split: 先算力再投影
        )
```

---

## 实验结论

- **数据集**: 自建多尺度场景集 —— 巨型瀑布、水上飞机灭火（waterbombing airplane）、水下大气泡、间歇泉（geyser）、碎裂海浪（crashing ocean waves）
- **基线**: 传统「分层 solver + 独立分散 solver」的双系统方案
- **结果**:
  - **大时间步下保持稳定**（论文明确强调这是区别于现有方法的关键特性）；
  - 在 waterfall / waterbombing 等高动态场景中无爆裂；
  - 同时覆盖 grid-resolved（大尺度分层）与 sub-grid（泡沫飞溅）两种状态，无需换 solver。

---

## 局限性

- 论文摘要未公开具体数值细节（网格分辨率、dt 范围、误差指标），需查 ACM 全文；
- **两流体混合 + Lagrangian material points** 意味着相分数需要额外追踪，内存与实现复杂度高于纯 VOF；
- 代码未开源（Wētā FX 内部管线），复现需要自行实现两流体混合框架 + 闭合模型适配；
- 论文未涉及**渲染**阶段（泡沫/飞溅的渲染、屏幕空间泡沫、粒子着色），对渲染工程师属于「模拟侧」输入。

---

## 相关工作

- [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] — 同届 Best Paper，开边界 Poisson 求解
- [[2026-12-14-SIGGRAPH-Asia-2026-Awards-Fluid-Rendering-Review]] — 同届 Best Paper 全览
- [[2026-11-05-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]] — 同届 Best Paper，GPU 动态体素网格（火焰模拟场景）
- [[2026-10-19-SplashSplat-Multi-View-Liquid-Reconstruction]] — 飞溅液体重建的**渲染侧**对照
- 概念：[[两流体混合公式]] · [[相分数的拉格朗日粒子表示]] · [[表面张力数值方法]] · [[多尺度流体离散化]]

---

## 实现建议

- **实现难度**: **高** — 两流体混合框架 + 闭合模型适配 + 强耦合压力投影，三者缺一不可；建议先读 ACM 全文再评估
- **预期性能**: 论文强调**大时间步稳定**，意味着同等精度下可减少子步（substep）数 → 实际收益可能达 2-4× 时间步加速，需以原文基准表为准
- **适用场景**:
  - ✅ **VFX 制作**：瀑布、灭火、大气泡、碎浪 —— 论文验证场景即为此类
  - ✅ 实时渲染的**大规模水体**（游戏/影视实时管线）
  - ⚠️ 实时游戏帧预算：material points + 强耦合投影开销需实测
  - ❌ 小尺度高精度液体（香水瓶、酒液）——该场景本就属于 grid-resolved 单相，不需要此方案
