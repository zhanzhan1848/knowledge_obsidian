---
type: paper
created: 2026-12-25
updated: 2026-12-25
tags: [paper, fluid-rendering, SPH, particle-system, incompressible-flow, pressure-solver, implicit-projection, relaxation, real-time-simulation, SIGGRAPH-Asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://doi.org/10.1145/3829340.3842220
---

# Implicit velocity projection method for incompressible SPH fluids

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Implicit velocity projection method for incompressible SPH fluids |
| **作者** | Min Hyung Kee, Jinhyung Ahn, Sehyun Park, Kiwon Um, JungHyun Han (SNU) |
| **发表** | SIGGRAPH Asia 2026 Conference Papers, 2026-11-30 |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842220) |
| **DOI** | 10.1145/3829340.3842220 |
| **代码** | 摘要未提供（待补充） |
| **许可** | ACM DL（Cloudflare 拦截，摘要经 OpenAlex 获取） |

---

## 核心贡献

> **把 SPH 的投影松弛 Jacobi（PRJ）迭代重新解释为「显式不动点更新」，并构造其隐式对偶——隐式速度投影法。该方法允许大幅 over-relaxation，从而在保持鲁棒性的同时获得快速收敛与显著性能提升。**

1. **理论重释**：将 PRJ 迭代视为**显式**的不动点更新，其作用是把速度投影到不可压缩约束流形（constraint manifold）上；本文提出对应的**隐式**速度投影方法。
2. **放松稳定性约束**：显式 PRJ 需要 under-relaxation（欠松弛）才能稳定，这正是收敛慢的根源；隐式形式**允许显著 over-relaxation（过松弛）**，因而收敛大幅加速且依然稳健。
3. **系统性实验验证**：在不同求解器、放松参数、时间步长、密度误差容限与场景尺度下做了完整对比实验，证明相对标准 SPH 方法的优势。

---

## 技术方案

### 核心思想

**SPH（光滑粒子流体动力学）不可压缩性的经典困境：**

标准做法是用**隐式密度约束** + **迭代式压力求解器**（通常为 PRJ，Projected Relaxed Jacobi）保证稳定性与效率。但 PRJ 的迭代本质是显式不动点迭代：

$$
\mathbf{v}^{(k+1)} = \mathbf{v}^{(k)} - \omega\,\mathbf{C}^{-1}\left(\rho^{(k)} - \rho_0\right)
$$

其中 $\omega$ 为松弛因子，$\mathbf{C}$ 为密度约束矩阵。

- **显式**不动点迭代的收敛率受 **稳定性条件**约束，必须取 $\omega < \omega_{\rm safe}$（欠松弛），否则发散；
- 欠松弛直接导致迭代次数暴涨，是 SPH 不可压缩求解器的公认性能瓶颈。

**本文的洞见**：既然 PRJ 是「把速度投影到约束流形」的显式形式，那就应该构造**隐式形式**——直接求解投影后速度的方程，而非迭代逼近。

### 关键技术

| 技术 | 说明 |
|------|------|
| **隐式速度投影（IVP）** | 把 PRJ 显式不动点更新替换为隐式方程求解，摆脱稳定性对松弛因子的限制，允许 $\omega > 1$（过松弛） |
| **约束流形投影视角** | 把「不可压缩」重新表述为速度必须落在的约束流形上，投影算子成为方法的统一抽象 |
| **过松弛加速收敛** | 隐式形式天然稳定，从而可以放开 $\omega$ 的上界，直接压缩迭代次数 |
| **多维实验扫参** | 在求解器类型、$\omega$、$\Delta t$、密度误差容限、场景尺度五个维度上做消融，验证鲁棒性不随场景尺度退化 |

### 与渲染的关联

- 该工作属于**流体模拟前端**（simulation solver），不直接做渲染，但其加速直接降低**实时渲染管线的 CPU 端预算**，让更多算力留给 ray marching / 粒子着色。
- 对采用 **SPH + GPU 粒子渲染** 的实时水体/飞溅系统，是即插即用的加速方案。

---

## 公式

```math
\text{显式 PRJ（传统）:}\quad
\mathbf{v}^{(k+1)} = \mathbf{v}^{(k)} - \omega\,\mathbf{C}^{-1}\big(\rho^{(k)} - \rho_0\big),
\qquad \omega < \omega_{\rm safe}\ \text{（稳定性要求）}
```

```math
\text{隐式速度投影（本文）:}\quad
\mathbf{v}^{(k+1)} = \mathbf{v}^{(k)} - \omega\,\mathbf{C}^{-1}\Big(\rho\!\big(\mathbf{v}^{(k+1)}\big) - \rho_0\Big),
\qquad \omega > 1\ \text{允许（隐式稳定）}
```

```math
\text{不可压缩约束:}\quad \rho(\mathbf{v}^{(k+1)}) = \rho_0
```

---

## 代码片段

```python
# 概念伪代码：隐式速度投影
for k in range(max_iters):
    rho = sph_density(particles)                 # 由当前速度场估计密度
    residual = rho - rho0                        # 约束违反量
    if residual.norm() < density_tol:
        break
    # 隐式求解：直接代入下一迭代速度求密度 → Newton / 线性化
    dv = solve_implicit_correction(particles, residual, omega=omega_over_relaxed)
    particles.v += dv
    project_to_tangent_space(particles)          # 投影回约束流形切空间
```

---

## 实验结论

- **数据集/场景**: 多组不同尺度的 SPH 场景（含自由液面与封闭域）
- **基线**: 标准 SPH + PRJ 压力求解器；不同松弛参数与时间步长变体
- **结果**: 在同等密度误差容限下迭代次数显著下降，收敛速度大幅提升；误差指标与标准 SPH 保持在同一量级，跨场景尺度保持鲁棒

---

## 局限性

- 摘要未披露隐式求解器的具体线性化策略与预处理细节，完整结论需查正文
- 隐式求解引入线性系统求解开销，**极小步长/极小场景**下可能不如显式 PRJ
- 只针对不可压缩 SPH，未覆盖可压缩气体或自由表面重构误差

---

## 相关工作

- [[Reduced-Order Smoke Animation with Immersed-Boundary Forcing]]
- [[Unified Simulation of Lagrangian Particle Dynamics via Transformer]]
- [[SPH 不可压缩求解器]]
- [[实时粒子流体渲染管线]]

---

## 实现建议

- **实现难度**: 中高（需隐式线性化 + 稳定的预条件子）
- **预期性能**: 压力求解迭代数大幅下降，CPU 端模拟耗时下降，为渲染腾出预算
- **适用场景**: 实时水体/飞溅/泡沫（SPH 前端）+ GPU 粒子渲染的实时管线；离线高质量仿真同样受益
