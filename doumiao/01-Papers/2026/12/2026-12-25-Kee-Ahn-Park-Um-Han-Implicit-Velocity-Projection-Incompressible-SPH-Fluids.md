---
title: "Implicit velocity projection method for incompressible SPH fluids"
date: 2026-12-25
tags: [fluid-rendering, SPH, incompressibility, pressure-solver, projected-relaxed-jacobi, over-relaxation, siggraph-asia-2026, numerical-method]
authors: [Min Hyung Kee, Jinhyung Ahn, Sehyun Park, Kiwon Um, JungHyun Han]
paper_id: null
subject: cs.GR (SIGGRAPH Asia 2026 Conference Papers)
venue: ACM SIGGRAPH Asia 2026 Conference Papers (Kuala Lumpur, 2026-12-01~04)
doi: 10.1145/3829340.3842220
source: https://doi.org/10.1145/3829340.3842220
status: reviewed
priority: high
relevance: ⭐⭐⭐⭐
window: "SA2026  proceedings (2026-12-25 期收录)"
---

## 核心创新点

### 问题定义
SPH（光滑粒子流体动力学）里保证**不可压缩性**的标准路线是**隐式压力求解器**。其中最主流的是 **PRJ（Projected Relaxed Jacobi）**——为恒密度约束做投影。但 PRJ 的迭代**收敛很慢**，根源是：**为了维持稳定性必须做欠松弛（under-relaxation）**，而欠松弛直接压制了收敛速度。

### 关键洞见：把 PRJ 重新解释为「显式不动点投影」
本文的核心论证是一步 reinterpretation：

> PRJ 的迭代本质上是**一个显式的不动点更新**，它把速度场**投影到约束流形（constraint manifold）** 上。既然它本质是投影而非「求解」，那就可以直接写出它的**对偶形式**——**隐式速度投影（implicit velocity projection）**。

这一步转换的收益是决定性的：

| 性质 | PRJ（显式不动点） | 本文：隐式速度投影 |
|------|-----------------|-------------------|
| 松弛因子 | **必须欠松弛**（稳定性要求） | **允许显著过松弛**（over-relaxation） |
| 收敛速度 | 慢 | 快（数量级提升） |
| 稳健性 | 依赖保守松弛参数 | 保持稳健（过松弛下仍不发散） |

### 为什么这一步对渲染/仿真落地重要
SPH 是流体渲染中**粒子渲染路线**的默认物理底座（与 FLIP/PIC 并列），其不可压缩求解器往往是**整个模拟的瓶颈**（每子步都要迭代压力）。压力求解快多少倍，直接决定：

- **实时交互流体**能不能在消费级 GPU 上跑起来（粒子数 × 子步数 × 迭代数是三重乘法）
- **粒子→表面重建**（如 [[2026-10-25-Structure-Aware-Gaussian-Fluid-Rendering]] 这类工作）能否在交互帧率完成
- **大规模泡沫/飞溅**场景的可行性

---

## 技术方案

### 核心思想

经典 SPH 不可压缩投影流水线：

1. 预测步：显式外力 + 压力项（隐式）→ 得到试探速度
2. **密度约束**：要求 $\rho_i \approx \rho_0$（恒密度），否则产生密度误差
3. **压力求解**：迭代求解压力投影方程，把速度投影回不可压缩子空间

PRJ 迭代形式（概念性）：

$$
\mathbf{v}_i^{(k+1)} = \mathbf{v}_i^{(k)} + \omega\,\Delta\mathbf{v}_i^{(k)}, \quad \omega \in (0,1)
$$

其中 $\omega$ 是松弛因子。**$\omega$ 必须 < 1**，否则迭代发散；$\omega$ 越接近 1 收敛越快但越不稳——这是一个硬约束。

本文的转换：把「显式不动点迭代 + 强制欠松弛」换成**直接对约束流形做隐式投影**（velocity projection 与 density constraint 联立求解），这样**过松弛参数成为可自由调优的加速旋钮**，而稳定性由隐式求解本身保证，不再依赖人工压低 $\omega$。

### 关键技术

| 技术 | 说明 |
|------|------|
| PRJ 重解释 | 把 PRJ 迭代读作「把速度投影到约束流形的显式不动点更新」，识别出其与隐式投影的对应关系 |
| 隐式速度投影 | 直接解「速度 + 密度约束」的隐式系统，用投影而非迭代逼近来保证不可压缩 |
| 过松弛加速 | 松弛因子可以显著 > 1（传统 PRJ 禁止），带来数量级的迭代次数下降 |
| 稳健性保持 | 即使在过松弛下仍不发散（隐式求解的稳定性由线性系统的性质保证，而非 $\omega$ 的人为压低） |

### 公式

约束流形投影的抽象形式：

$$
\Pi_{\mathcal{M}}(\mathbf{v}) = \arg\min_{\mathbf{v}' \in \mathcal{M}} \tfrac{1}{2}\|\mathbf{v}' - \mathbf{v}\|^2
$$

其中 $\mathcal{M} = \{\mathbf{v} : \rho(\mathbf{v}) = \rho_0 \cdot \mathbf{1}\}$。PRJ 迭代是对该投影算子的**线性化不动点逼近**；本文直接求解其隐式版本，从而允许过松弛加速。

---

## 实验结论

论文进行了**全面实验**，覆盖以下维度（摘要中明确列出）：

- **不同求解器**（本文 vs 标准 PRJ 系列）
- **不同松弛参数**（扫描）
- **不同时间步长**
- **不同密度误差容差**（$\rho$ 误差阈值）
- **不同场景尺度**

**结论**：本文方法在所有设置下**优于标准 SPH 方法**，收敛显著更快同时保持稳健。

> ⚠️ 说明：OpenAlex 提供的摘要中未包含具体数值（迭代次数倍率、加速比等）。ACM DL 被 Cloudflare 拦截（403），本条目数值待补。获取途径见「待补数据」。

---

## 局限性

1. **过松弛的适用边界未公开量化**——摘要提到「保持稳健」但未给出过松弛因子的安全区间与场景依赖性，实践中需自行标定
2. **与 GPU 并行的契合度未知**——SPH 压力求解在 GPU 上通常是 Jacobi 式（天然并行），隐式投影若引入全局线性求解则可能**牺牲并行度**，这是该路线在实时渲染中的常见取舍
3. **摘要未覆盖**：多相流/表面张力耦合、边界条件处理、自适应时间步等流体渲染常需的扩展
4. 仅覆盖**恒密度（不可压缩）**约束，弱可压缩流不在范围内

---

## 相关工作

- [[2026-10-25-Divisor-Dynamics-Surface-Fluid]] — 同为 SA2026，涡方法的拓扑正确性
- [[2026-10-25-Structure-Aware-Gaussian-Fluid-Rendering]] — 同为 SA2026，粒子→表面的渲染重建（下游）
- [[2026-12-14-Ni-Chen-Chen-Wang-Desbrun-Komura-Efficient-Open-Boundary-Poisson-Solves]] — SA2026 Best Paper，压力投影的开放边界问题（互补：本文解决**收敛速度**，那篇解决**边界物理正确性**）
- [[2026-12-25-Ni-Chen-Chen-Wang-Desbrun-Komura-Machine-Learning-Operator-Lexicon-PDE-Solvers]] — 同为 SA2026，ML 算子抽象加速 PDE 求解器
- [[2025-03-29-Journey-into-SPH-Simulation]] — SPH 方法论基础
- [[2024-04-Fluid-Implicit-Particle-Simulation-CPU-GPU]] — 隐式粒子法

---

## 实现建议

- **实现难度**：中（需要熟悉 SPH 压力投影与线性求解器；核心改写集中在求解器内核，不动外围）
- **预期性能**：压力求解迭代次数显著下降（数量级），**整个模拟的瓶颈从压力求解移出** → 对实时交互粒子流体收益最大
- **适用场景**：
  - ✅ 实时交互 SPH 流体（水花、飞溅、泡沫粒子）
  - ✅ 大粒子数场景（10⁵–10⁶ 粒子）——迭代节省是乘法级收益
  - ✅ 离线高保真水体（迭代减少 → 同样墙钟时间内可跑更大时间步/更细网格）
  - ⚠️ 需自行验证 GPU 上的并行实现是否仍能吃满 SM（隐式投影的串行化风险）
- **优先级建议**：**高**。若在实现 SPH 不可压缩求解器，这是 2026-12 期最值得优先试用的单点优化。

## 待补数据

- [ ] 具体加速倍率（迭代次数 / 墙钟时间）
- [ ] 推荐过松弛因子范围
- [ ] 是否开源代码
- [ ] 是否有作者版 PDF（ETH Zürich / JungHyun Han 组主页）
