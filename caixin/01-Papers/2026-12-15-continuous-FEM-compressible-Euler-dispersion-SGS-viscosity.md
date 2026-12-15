---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, CFD, FiniteElement, CompressibleEuler, CIP, SubgridViscosity, EntropyStable]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22605
---

# Continuous finite elements for compressible Euler flow: high-order dispersion control and augmented subgrid viscosity

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Continuous finite elements for compressible Euler flow: high-order dispersion control and augmented subgrid viscosity |
| **arXiv ID** | 2612.22605v1 |
| **作者** | Erik Burman |
| **分类** | math.NA, physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22605) |
| **PDF** | https://arxiv.org/pdf/2612.22605 |
| **代码** | 与生产代码 ryujin 对比 |

---

## 核心贡献

> 提出连续有限元可压缩 Euler 格式：CIP 梯度跳罚项控制光滑区色散，低阶子网格非线性图粘性捕获激波，二者作用于**同一节点状态**；以熵变量表述给出全局半离散熵不等式。

1. **双稳定化机制同节点作用**：CIP (continuous interior penalty) 控制光滑区色散 + 低阶子网格非线性图粘性捕获激波
2. **度相关 CIP 系数**：由色散分析确定最优系数，而非经验调参
3. **熵稳定**：以熵变量 (entropy variables) 表述，惩罚项给出**全局半离散熵不等式**
4. **任意多项式阶**：$p=1$ 至 $p=4$（四边形）、三维曲边二次单元、三角形 $p=1..3$
5. **免限制器稳健性**：Runge-Kutta 步产生不可容许密度/压力时，在**局部补丁**上增广粘性并重做该步（四边形上子循环）——无需传统 limiter 或修复
6. **大规模验证**：算例规模达 $3.6\times10^7$ 未知量

---

## 控制方程

可压缩 Euler 方程组，熵变量形式 $\mathbf{v} = (\rho s, \rho u_1, \rho u_2, \rho u_3, \rho E)$：

$$\frac{\partial \mathbf{v}}{\partial t} + \nabla\cdot\mathbf{F}(\mathbf{v}) = 0$$

熵变量 $\mathbf{v} = \partial \eta/\partial \mathbf{U}$，$\eta$ 为数学熵，$\mathbf{U}$ 为守恒变量。

**CIP 惩罚项**（作用在梯度跳变上）：

$$\tau_{CIP} = \theta_p \sum_{K\cap K'\neq\emptyset} |K\cap K'|\, |[\nabla\tilde{\mathbf{U}}\cdot\mathbf{n}]|^2$$

**子网格粘性**（低阶子网格上的非线性图粘性，顶点 = 高阶节点）：

$$\nu_{sg}(\mathbf{x}) = \nu_0\,\theta\left(\frac{\alpha}{\Delta t}\right)\left(\frac{|\Delta\mathbf{U}|}{(\Delta x)^{d/2}}\right)^{q}$$

其中幂律梯度跳传感器的**压缩门 (compression gate)** 将粘性集中于尖锐特征处，并**降低**该处 CIP 惩罚。

---

## 数值方法

- **离散化**：
  - 四边形/六面体（含曲边单元）：**Gauss-Lobatto-Legendre 配点法 (GLC)**
  - 三角形：高斯求积 + 一致质量矩阵
  - 通量：**熵守恒两点通量** (entropy-conservative two-point flux)
  - 稳定化：CIP + 子网格图粘性
- **求解器**：Runge-Kutta 显式推进 + 局部补丁子循环（粘性增广后重做该步）
- **稳定性**：
  - 熵变量表述 + 熵守恒通量 → 全局半离散熵不等式（离散耗散非负）
  - 免 limiter 稳健性：RK 步检测到 $ \rho < 0$ 或 $p < 0$ 时在局部补丁增广粘性并子循环重算
  - CIP 系数 $\theta_p$ 度相关，由色散分析（数值色散误差 $\sim \Delta x^p$ 平衡）确定

---

## 计算成本

- **网格需求**：结构化/曲边四边形、六面体、三角形；高阶单元
- **时间步长**：显式，受 CFL 约束（$c$ 为声速）；粘性增广时子循环降低有效步长
- **并行性**：单元级并行良好；**局部补丁子循环**在并行下需谨慎实现（局部性良好，通信量小）
- **复杂度**：高阶连续单元的矩阵自由运算；对比对象 ryujin（连续/间断 Galerkin 选项）

---

## 实验结论

- **测试集**：色散污染隔离测试（远场间断）、标准激波管/双马赫反射等；单元族：四边形 $p=1..4$、三维曲边二次单元、三角形 $p=1..3$
- **基线**：生产代码 ryujin 的连续与间断 Galerkin 选项
- **结果**：
  - 每种单元族使用**单一固定参数集**即达到设计精度
  - 精度与计算时间均优于 ryujin 对应选项
  - 免 limiter 设计在 $3.6\times10^7$ 未知量规模下保持稳健
  - CIP 有效抑制光滑区色散污染（隔离测试证实）

---

## 局限性

- CIP 对非光滑区贡献额外耗散，需与子网格粘性协调（论文通过压缩门降低 CIP 惩罚缓解）
- Runge-Kutta + 局部补丁子循环在高强度激波下增加计算成本
- 三角形与四边形采用不同稳定化实现，代码复杂度较高
- 仅为可压缩 Euler（无粘性），黏性项与湍流模型需另行处理

---

## 相关工作

- [[2026-12-15-EDAC-Riemann-solvers-variable-density-incompressible]]
- [[2026-12-15-space-time-error-estimator-compressible-FEM]]
- [[2026-12-15-relaxation-PINN-hyperbolic-conservation-laws]]

## 实现建议

- **实现难度**：✅ 推荐实现 — CIP + 熵守恒通量 + 熵变量三要素在开源 FEM 库中有成熟实现基础；熵变量切换是主要工程量
- **预期性能**：高阶连续单元在光滑区精度优势明显；激波区依赖子网格粘性，成本可控
- **适用场景**：可压缩高雷诺数流动（内燃机、激波管、喷管）、航空 CFD 的高精度验证基准；可直接扩展至低马赫流动
