---
type: paper
created: 2026-12-25
updated: 2026-12-25
tags: [paper, fluid-rendering, smoke, real-time-simulation, reduced-order-model, POD, immersed-boundary, Brinkman, SIGGRAPH-Asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3829333.3847988
---

# Reduced-Order Smoke Animation with Immersed-Boundary Forcing for Moving Rigid Bodies

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Reduced-Order Smoke Animation with Immersed-Boundary Forcing for Moving Rigid Bodies |
| **作者** | Keitatsu Hayashi, Atsushi Yamamoto, Yoshinobu Kawahara (Osaka University) |
| **发表** | SIGGRAPH Asia 2026 Posters, 2026-12-01 |
| **链接** | [DOI](https://doi.org/10.1145/3829333.3847988) |
| **DOI** | 10.1145/3829333.3847988 |
| **代码** | 摘要未提供（待补充） |
| **许可** | ACM DL（Cloudflare 拦截，摘要经 OpenAlex 获取） |

---

## 核心贡献

> **把 Brinkman 浸入边界（immersed boundary, IB）强迫项投影到 POD（proper orthogonal decomposition）降阶子空间，并在运行时在线评估依赖刚体运动的强迫项，同时近似强制 no-slip 耦合，实现 211 步/秒的实时烟雾动画，误差相对全阶模型（FOM）控制在速度 7%、烟雾 5% 以内。**

1. **降阶 + IB 的组合**：POD 用于压缩流场，IB 强迫项**在运行时在线计算**（而非离线预烘焙），因此支持**运动的**刚体。
2. **近似 no-slip 耦合**：在降阶子空间内近似满足无滑移边界条件，而非直接施加 Dirichlet 条件。
3. **实时性能**：**211 simulation steps/s（不含渲染）**，相对 FOM 的速度误差 < 7%、烟雾误差 < 5%。

---

## 技术方案

### 核心思想

**问题**：实时烟雾动画中，运动的刚体（行走的人、飞行的球、车辆）会在流场中产生复杂的尾迹（wake）。全阶求解器（full-order model, FOM）代价过高。

**标准路径的问题**：POD 降阶模型天然假设「流场演化是线性的 / 边界条件是时不变的」，一旦刚体运动，投影基与强迫项都会失配。

**本文做法**：用 **Brinkman 方程**（带正则化项的 Stokes 型方程）作为流场模型，它把浸入边界强迫项天然写进动量方程：

$$
\rho \frac{\partial \mathbf{u}}{\partial t} = -\nabla p + \mu \nabla^2 \mathbf{u} - \rho \beta\,\mathbf{u} + \mathbf{f}_{\rm IB}(\mathbf{x}, t)
$$

然后将动量方程**投影到 POD 子空间**上：

$$
\mathbf{u}(\mathbf{x}, t) \approx \sum_{i=1}^{r} a_i(t)\,\phi_i(\mathbf{x})
$$

这样流体演化变成了 $r$ 维的降阶 ODE 系统（通常 $r \ll N$，$N$ 为网格数）。

**关键难点与解法**：降阶后的 ODE 缺少随时间变化的强迫项 $\mathbf{f}_{\rm IB}(\mathbf{x}, t)$，因为**刚体在运动**。本文不预烘焙，而是在线用当前刚体位姿重新评估 IB 强迫项，并将其投影回 POD 系数空间。

### 关键技术

| 技术 | 说明 |
|------|------|
| **POD 降阶流场** | 用 proper orthogonal decomposition 将高维流场压缩到低维系数空间，显著降低每步求解成本 |
| **Brinkman 方程建模** | 采用含正则化项的 Brinkman 形式，使浸入边界强迫项以显式力项出现，便于投影 |
| **在线 IB 强迫评估** | 不做离线预计算；每步根据刚体当前位姿重新计算 $\mathbf{f}_{\rm IB}$，支撑运动边界 |
| **近似 no-slip 耦合** | 在降阶子空间内近似满足无滑移条件，牺牲少量精度换取大幅降本 |
| **FOM 误差量化** | 同时报告速度场误差与烟雾密度场误差两个维度（<7% / <5%） |

---

## 公式

```math
\text{Brinkman 方程（含 IB 强迫）:}\quad
\rho\frac{\partial \mathbf{u}}{\partial t}
= -\nabla p + \mu\nabla^2\mathbf{u} - \rho\beta\,\mathbf{u} + \mathbf{f}_{\rm IB}(\mathbf{x},t)
```

```math
\text{POD 降阶:}\quad
\mathbf{u}(\mathbf{x},t)\approx\sum_{i=1}^{r}a_i(t)\phi_i(\mathbf{x}),
\qquad
\mathbf{a}(\mathbf{x},t)\approx\sum_{i=1}^{r}a_i(t)\boldsymbol{\phi}_i
```

```math
\text{降阶 ODE（含在线 IB 投影）:}\quad
\frac{d\mathbf{a}}{dt}
= \mathbf{M}^{-1}\Big(\mathbf{B}\mathbf{a} + \mathbf{P}^{\!\top}\mathbf{f}_{\rm IB}(\mathbf{x},t)\Big)
```

```math
\text{误差度量:}\quad
\varepsilon_v = \frac{\|\mathbf{u}_{\rm ROM}-\mathbf{u}_{\rm FOM}\|}{\|\mathbf{u}_{\rm FOM}\|}<7\%,
\qquad
\varepsilon_s = \frac{\|s_{\rm ROM}-s_{\rm FOM}\|}{\|s_{\rm FOM}\|}<5\%
```

---

## 代码片段

```python
# 概念伪代码：降阶烟雾 + 在线 IB 强迫
phi, sigma = pod_basis(train_fom_trajectories)   # 预计算 POD 基与奇异值
a = project(initial_state, phi)                  # 降阶系数状态

for step in range(n_steps):
    body_pose = moving_rigid_body.pose_at(t)      # 当前刚体位姿
    f_ib = brinkman_ib_force(body_pose, grid)     # 在线评估 IB 强迫（高分辨率）
    f_ib_proj = phi.T @ f_ib                     # 投影回降阶空间
    a += dt * solve(M, B @ a + f_ib_proj)         # 降阶 ODE 步进
    field = reconstruct(a, phi)                   # 重建速度/烟雾密度场
    render(field)                                 # 渲染（不计入 211 steps/s）
```

---

## 实验结论

- **场景**: 运动刚体（典型为行人/移动障碍物）周围的烟雾流场
- **基线**: 全阶模型（FOM）求解器
- **结果**:
  - **211 simulation steps/s**（**不含渲染开销**）
  - 相对 FOM：速度场误差 **< 7%**，烟雾密度场误差 **< 5%**
- 含义：降阶后模拟开销已降到可忽略，实时管线的瓶颈转移到渲染与合成

---

## 局限性

- 摘要未披露 POD 秩 $r$ 的取值、离线训练数据量、网格分辨率
- **近似 no-slip** 意味着边界附近存在系统性偏差，近壁流场细节失真
- POD 对**训练轨迹覆盖范围**敏感：刚体运动超出离线数据分布时降阶误差可能显著上升
- 报告的 211 steps/s **不含渲染**，实际端到端帧率取决于烟雾的 ray marching 成本
- 作为 Poster，篇幅与实验广度可能有限

---

## 相关工作

- [[Implicit velocity projection method for incompressible SPH fluids]]
- [[POD 降阶模型]]
- [[浸入边界法（IB）]]
- [[体积渲染：Ray Marching 烟雾]]

---

## 实现建议

- **实现难度**: 中（需要 FOM 采样 + POD + IB 强迫在线评估的完整管线）
- **预期性能**: 模拟侧 211 steps/s → 渲染成为瓶颈；适合与低步数 ray marching 烟雾渲染搭配
- **适用场景**: 游戏/影视实时烟雾（运动障碍物尾迹）、风格化烟雾（对精度不敏感）、大规模流体预计算
- **配合建议**: 用低分辨率网格 + 有限步数即可，配合 jittered blue-noise 采样与时域累积消除 banding
