---
type: paper
created: 2026-12-30
updated: 2026-12-30
tags: [paper, fluid-rendering, turbulence, gas-kinetic-scheme, GKS, particle-system, near-wall, wall-model, under-resolved, physics.flu-dyn, multi-scale]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.46060
---

# Wave-Particle Turbulence Simulation (WPTS): A Conservative Kinetic Paradigm for Near-Wall Turbulence on Under-Resolved Meshes

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Wave--particle turbulence simulation (WPTS): a conservative kinetic paradigm for near-wall turbulence on under-resolved meshes |
| **作者** | Gaocheng Liu (提交者) 等 |
| **发表** | arXiv preprint (physics.flu-dyn)，2026-12-29 提交 |
| **链接** | [arXiv](https://arxiv.org/abs/2612.46060) · [PDF](https://arxiv.org/pdf/2612.46060) |
| **DOI** | 10.48550/arXiv.2612.46060 (arXiv-issued, pending registration) |
| **代码** | 摘要未提供（待补充） |

---

## 核心贡献

> **用一个「波-粒子」混合表示处理近壁湍流：连续的波分量用 GKS (gas-kinetic scheme) 描述网格可分辨的运动，离散的流体粒子承载未分辨的输运** —— 在**不使用壁面模型 (wall model)** 的前提下，把壁面剪切应力误差从 iLES 的 10–39% 压到 6–11%。

1. **双表示混合框架**：
   - **连续波分量** → GKS 求解，描述**网格可分辨**的运动；
   - **离散流体粒子** → 表示**未分辨**的输运（unresolved transport）。
2. **各向异性粒子速度采样**：近壁处粒子速度从**各向异性分布**采样，该分布由**展向 (spanwise) 分辨率亏损**、**壁面距离**、**平均剪切**三者共同决定。
3. **波分量的展向阻尼**：在欠分辨近壁层，网格尺度的展向运动以**正比于平均剪切**的速率被阻尼；同时**采样速度的协方差**被调整，以补偿分辨应力和动能的损失。
4. **严格守恒**：方法**守恒质量、动量与能量**；当展向网格能分辨近壁结构时，**退化为纯 GKS**。
5. **数值验证**：通道流 $Re_\tau \approx 180$ 与平面库埃特流 $Re_w = 1500$，用**一组**模型常数；网格展向间距约为近壁条纹间距的一半。

---

## 技术方案

### 核心思想

近壁湍流的经典困境：

- **iLES (implicit LES)** 与**涡粘模型**：低估展向 (cross-stream) 动量输运；
- **网格尺度条纹 (grid-scale streaks)**：保留过多切向能量。

本文的做法 —— **「分辨率亏损显式化」**：

把「欠分辨」这件事**从数值误差转为一个显式的物理模型**：
- 用粒子采样来**显式承载**那些因为网格太粗而无法分辨的输运；
- 用波分量的阻尼 + 协方差补偿来**保持**整体守恒。

### 关键技术

| 技术 | 说明 |
|------|------|
| **GKS (gas-kinetic scheme)** | 连续波分量；直接求解输运方程的通量形式，低耗散 |
| **离散流体粒子** | 承载未分辨输运；近壁速度按各向异性分布采样 |
| **各向异性采样分布** | 采样参数由 (展向分辨率亏损, 壁面距离, 平均剪切) 决定 |
| **波分量展向阻尼** | 阻尼速率 ∝ 平均剪切；补偿分辨应力和动能损失 |
| **协方差调整** | 对采样速度协方差做修正，守恒 |
| **GKS 退化性质** | 展向网格足够细时 → 纯 GKS，无需调参 |

### 与渲染技术的关联（豆苗视角）

- **粒子承载未分辨输运** = 图形学中「**粒子作为亚格子细节载体**」的典型范式，可类比：
  - 烟雾渲染中的 **sub-grid detail particles**（Houdini Pyro / EmberGen 都用类似思路）；
  - **[[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]]** 中的高斯粒子携带细节；
  - **[[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]]** 的 LBM 视角：本文的 GKS 与 LBM 同属 kinetic 家族。
- **「显式建模分辨率亏损」**是可直接借鉴到**实时渲染**的思想：把「屏幕空间/网格上算不出来的细节」用**低成本载体**（粒子、噪声、预积分）显式建模，而不是让求解器去糊弄。
- **守恒性作为设计约束**：图形学里做粒子细节注入时，**守恒（质量/能量）**同样重要（例如火焰的放热率）。

---

## 公式

```math
\text{粒子速度采样}:\quad \mathbf{v}_p \sim \mathcal{N}\!\left(\boldsymbol{\mu}(\delta, d_w, \bar{\tau}),\ \boldsymbol{\Sigma}(\delta, d_w, \bar{\tau})\right)
```

```math
\text{展向阻尼}:\quad \frac{d u'_{\text{span}}}{dt} \;\propto\; -\,\bar{\tau}\, u'_{\text{span}}
```

---

## 实验结论

- **算例**：通道流 $Re_\tau \approx 180$；平面库埃特流 $Re_w = 1500$
- **网格**：展向间距 ≈ 近壁条纹间距的一半（欠分辨）
- **基线**：直接数值模拟 (DNS)、iLES（同求解器）、WALE 模型
- **结果**：
  - 壁面剪切应力误差 **< 2%**（DNS 基准）
  - Reynolds 应力误差 **6–11%**（iLES 为 **10–39%**）
  - WALE 模型的壁面剪切应力约 **低 20%**
  - 缓冲层中：**粒子承担了约 2/3 的壁法向方差**、**1/2 的 Reynolds 剪切应力**
  - 一组模型常数同时覆盖两种流动

---

## 局限性

- 面向**工程湍流**（DNS 精度），非图形学渲染目标；
- 近壁各向异性采样分布的**参数标定依赖具体流动**（本文用一组常数覆盖两类流动，但泛化性未验证）；
- 粒子数随网格规模增长，成本高；
- 尚未讨论时间步限制对粒子统计的影响。

---

## 相关工作

- [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]] — 量化 LBM，动理学求解器
- [[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]] — 高斯流体
- [[2026-03-17-Adaptive-GPU-Kinetic-Solver-Fluid-Granular]] — 自适应 GPU 动理学求解器
- [[2026-11-11-Zhang-Su-Li-Xu-CLUGKS-Hypersonic-Receptivity]] — CLUGKS（GKS 变体）

---

## 实现建议

- **实现难度**：高（CFD 尺度）
- **预期性能**：非实时，工程级
- **适用场景**：
  - 直接用途：**工程湍流仿真**；
  - **跨域可借鉴点（重点）**：「用粒子显式承载欠分辨输运 + 守恒补偿」这一范式，
    可用于**实时烟雾/火焰渲染中注入亚格子细节**，避免"加噪"式假细节；
  - **与 [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] 一起看**：
    SA26 Best Paper 的高效 Poisson + 本文的 kinetic 混合，构成 2026 年"低耗散 + 高效率"流体求解的技术主线。
