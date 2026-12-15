---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, CFD, RiemannSolver, ArtificialCompressibility, VariableDensity, WENO]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22747
---

# Exact and approximate Riemann solvers for variable-density incompressible flows based on entropically damped artificial compressibility

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Exact and approximate Riemann solvers for variable-density incompressible flows based on entropically damped artificial compressibility |
| **arXiv ID** | 2612.22747v1 |
| **作者** | Jaeyoung Jung, Marco Giometto |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22747) |
| **PDF** | https://arxiv.org/pdf/2612.22747 |
| **代码** | 未提供 |

---

## 核心贡献

> 首次为变密度不可压缩 Navier-Stokes 方程的熵阻尼人工可压缩性 (EDAC) 格式推导出精确 Godunov 通量与 WENO 高阶近似通量，并严格证明 AC 中间态以 Ma 的整数阶收敛到精确 EDAC 中间态。

1. **EDAC 格式 + 精确 Godunov 通量**：对变密度不可压缩 NS 方程构建守恒的熵阻尼人工可压缩性 (Entropically Damped Artificial Compressibility) 格式，实现**完全显式**求解不可压缩流
2. **精确 Riemann 解**：解析求解一维 EDAC Riemann 问题，得到精确 Godunov (EG) 通量
3. **高阶近似通量**：WENO 有限差分格式 + 保正性限制器 (positivity-preserving limiter)，防止负密度
4. **整数阶收敛定理**：证明 AC 中间态随 Mach 数以**整数阶**收敛到精确 EDAC 中间态（对所有波型成立）
5. **低成本近似**：在闭式 AC 中间态处求值 EDAC 通量，可作为 EG 通量的廉价近似（Ma≲0.05 时压差 < EG 离散误差的 8%）

---

## 控制方程

变密度不可压缩 Navier-Stokes + EDAC 人工可压缩性项：

$$\rho \frac{\partial \mathbf{u}}{\partial t} + \rho(\mathbf{u}\cdot\nabla)\mathbf{u} = -\nabla p + \nabla\cdot(\mu(\nabla\mathbf{u} + \nabla\mathbf{u}^T)) + \mathbf{f}$$

$$\nabla\cdot(\rho \mathbf{u}) = 0$$

EDAC 在质量方程中引入人工可压缩性（带熵阻尼）：

$$\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho\mathbf{u}) = \underbrace{-\nabla\cdot(\beta\nabla\rho)}_{\text{人工可压缩性}} + \underbrace{\nu_\eta \nabla\cdot(\rho\nabla\rho)}_{\text{熵阻尼}}$$

其中 $\beta$ 为人工压缩系数，$\nu_\eta$ 为阻尼系数。$\beta\to\infty$ 时趋于不可压缩极限。

---

## 数值方法

- **离散化**：有限差分格式；守恒型通量形式；一维 Riemann 问题解析求解
- **求解器**：
  - **精确路径**：解析 EDAC Riemann 解 → 精确 Godunov (EG) 通量
  - **高阶路径**：WENO 有限差分（带熵感知通量） + 保正性限制器
  - **廉价近似路径**：在闭式 AC 中间态处求 EDAC 通量
- **稳定性**：
  - EDAC 的熵阻尼项提供额外耗散，抑制人工可压缩性引入的振荡
  - 保正性限制器保证 $\rho > 0$ 在所有单元成立
  - 完全显式推进，无需隐式线性求解器
  - CFL 条件由人工声速 $c = \sqrt{\beta}$ 决定：$\Delta t \le C \, \Delta x / (|u| + c)$

---

## 计算成本

- **网格需求**：一维到二维，标准结构化网格
- **时间步长**：受人工声速限制，$\Delta t \propto \sqrt{\beta}^{-1}$；$\beta$ 越大步长越小（显式代价）
- **并行性**：完全显式、无全局通信，** embarrassingly parallel**，并行效率高
- **复杂度**：EG 通量需解析 Riemann 解 → 成本高；AC 中间态近似通量成本大幅降低

---

## 实验结论

- **测试集**：光滑收敛性研究、Riemann 问题、Kovasznay 流、Rayleigh-Taylor 不稳定性、溃坝流、驻立表面波、液滴飞溅
- **评估维度**：精度、激波捕获、正定性
- **结果**：
  - Riemann 问题中密度比达 **800**；气水溃坝中密度比达 **1000**，均保持正定
  - **整数阶收敛**：AC 中间态 → EDAC 中间态在 Ma 上以整数阶收敛（对每种波型组合均成立）
  - 廉价近似：Ma ≲ 0.05 时压差低于 EG 离散误差的 **8%**；Ma = 0.1 时升至约 **21%**
  - 量化了 EDAC 保留的稳态偏差

---

## 局限性

- EDAC 稳态存在固有偏差（论文已量化），严格稳态精度不及传统不可压缩格式
- 显式推进受人工声速 CFL 限制，大 $\beta$ 下时间步长很小
- 整数阶收敛仅对所分析的一维波型组合严格成立
- 廉价近似的误差随 Ma 增长（Ma=0.1 时 21%），适用 Ma 窗口有限

---

## 相关工作

- [[2026-12-15-path-conservative-Riemann-solvers-GPC-AC-unified]]
- [[2026-12-15-continuous-FEM-compressible-Euler-dispersion-SGS-viscosity]]
- [[2026-12-15-relaxation-PINN-hyperbolic-conservation-laws]]

## 实现建议

- **实现难度**：⚠️ 谨慎 — EDAC 格式本身不复杂，但**精确 Riemann 解的解析推导**是主要工作量，需严格推导各波型（稀疏波、接触间断、激波）的中间态
- **预期性能**：显式完全并行；相比隐式不可压缩格式节省大量线性求解开销，但时间步长受 Ma 限制
- **适用场景**：变密度不可压缩流（气水界面、大密度比溃坝、层析）、需要显式求解与大规模并行的弱可压缩问题；可直接用作多相流中的一次密度-速度耦合求解器

