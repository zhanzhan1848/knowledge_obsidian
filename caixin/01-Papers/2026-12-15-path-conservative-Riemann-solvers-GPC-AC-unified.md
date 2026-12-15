---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, CFD, RiemannSolver, ArtificialCompressibility, PseudoCompressibility, PathConservative]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22734
---

# Path-conservative Riemann solvers for a unified artificial-compressibility method for incompressible flows based on the generalized pseudo-compressibility model

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Path-conservative Riemann solvers for a unified artificial-compressibility method for incompressible flows based on the generalized pseudo-compressibility model |
| **arXiv ID** | 2612.22734v1 |
| **作者** | Jaeyoung Jung, Marco Giometto |
| **分类** | math.NA, physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22734) |
| **PDF** | https://arxiv.org/pdf/2612.22734 |
| **代码** | 未提供 |

---

## 核心贡献

> 将广义伪可压缩性 (GPC) 与人工可压缩性 (AC) 统一为可调仿射组合，并推导出满足路径守恒的 Osher 型与 Lax-Friedrichs 型 Riemann 求解器，显式求解不可压缩流同时精确恢复定常解。

1. **统一框架**：提出扩展广义伪可压缩性模型 (extended GPC) — GPC 与 AC 格式的**可调仿射组合**，兼得显式推进与定常解精确恢复
2. **特征结构分析**：识别伪声速的**四条约束条件**，指导近似 Riemann 求解器设计
3. **路径守恒求解器**：在 path-conservative 框架内开发 Osher 型与 Lax-Friedrichs 型近似 Riemann 求解器
4. **精确一维 GPC Riemann 解**：推导以评估激波捕获性能
5. **定量缺陷分析**：遗漏非守恒界面贡献导致约 **7.7%** 中间压力偏差与网格加密下的误差停滞；两种路径守恒求解器互相吻合到**四位有效数字**

---

## 控制方程

扩展广义伪可压缩性模型（质量方程 + 动量方程）：

$$\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho \mathbf{u}) + \nabla\cdot(\eta\, \mathbf{u}) = 0$$

$$\frac{\partial (\rho \mathbf{u})}{\partial t} + \nabla\cdot(\rho \mathbf{u}\otimes\mathbf{u}) + \nabla\cdot(\eta\,\mathbf{u}) = -\nabla p + \nabla\cdot\boldsymbol{\tau}$$

伪可压缩性系数 $\eta = \beta \rho^\gamma$，$\gamma$ 为密度-压力刚度参数（可调）。当 $\gamma \to 0$ 退化为纯 AC；当 $\gamma \to \gamma_{\rm GPC}$ 退化为 GPC。

**路径守恒**意味着通量对非守恒变量（压力对流项）路径依赖，需在通量中加入路径相关的非守恒贡献。

---

## 数值方法

- **离散化**：有限差分，通量形式；特征结构分析确定通量构造约束
- **求解器**：
  - **Osher 型路径守恒 Riemann 求解器**
  - **Lax-Friedrichs 型路径守恒 Riemann 求解器**
  - 精确一维 GPC Riemann 解（作为激波捕获基准）
- **稳定性**：
  - 显式推进，稳定性由伪声速 $c_\eta = \sqrt{\partial \eta/\partial \rho}$ 与 CFL 条件约束
  - 路径守恒 + 非守恒贡献保证**定常解一致性**（GPC 极限下精确恢复不可压缩定常解）
  - GPC 定常态误差随伪 Mach 数**平方**衰减
- **关键实现细节**：非守恒界面贡献必须保留，否则出现 7.7% 中间压力偏差

---

## 计算成本

- **网格需求**：结构化网格，任意精度设定
- **时间步长**：显式，$\Delta t \le C\,\Delta x/(|u|+c_\eta)$；伪声速越大步长越小
- **并行性**：完全显式，embarrassingly parallel
- **额外成本**：路径守恒求解器每步需计算路径积分，成本略高于标准 Lax-Friedrichs

---

## 实验结论

- **测试集**：设计阶精度验证、离散 AC 定常解的收敛性、非定常不可压缩流显式模拟
- **结果**：
  - 达到设计精度阶
  - 收敛到离散 AC 定常解
  - 伪声速足够大时能精确模拟非定常不可压缩流
  - **遗漏非守恒界面贡献**：中间压力偏差约 **7.7%**，网格加密时**误差停滞**
  - 两种路径守恒求解器互相吻合至**四位有效数字**
  - GPC 定常态误差 $\propto$ (伪 Ma)$^2$；流动趋于定常时**切换到 AC 极限可完全消除**该误差
  - 保留压力对流项**显著降低坐标系依赖性 (frame dependence)**
  - 可调压力-密度刚度参数 $\gamma$ 可统一覆盖不可压缩与弱可压缩两个区间

---

## 局限性

- GPC 极限在非定常流中不精确恢复不可压缩解（仅定常精确）
- 需流场诊断以在 GPC/AC 之间切换，增加实现复杂度
- 伪声速的取值需要针对具体问题调参
- 路径守恒求解器实现复杂度高于标准迎风格式

---

## 相关工作

- [[2026-12-15-EDAC-Riemann-solvers-variable-density-incompressible]]
- [[2026-12-15-continuous-FEM-compressible-Euler-dispersion-SGS-viscosity]]
- [[2026-12-15-space-time-error-estimator-compressible-FEM]]

## 实现建议

- **实现难度**：⚠️ 谨慎 — 路径守恒通量（尤其 Osher 型）实现繁琐，需正确处理非守恒变量路径；建议先复现 Lax-Friedrichs 型
- **预期性能**：显式完全并行；相比隐式不可压缩格式有显著速度优势，但需足够大的伪声速保证精度
- **适用场景**：需要显式求解的不可压缩/弱可压缩流动（涡街、活塞、波动边界）；GPC→AC 自动切换策略可兼顾精度与稳健性
