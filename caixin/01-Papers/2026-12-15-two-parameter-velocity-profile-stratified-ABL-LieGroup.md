---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, StratifiedTurbulence, BoundaryLayer, MOST, LieGroupAnalysis, AtmosphericBoundaryLayer]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22963
---

# A Two-parameter Mean Velocity Profile in Stably Stratified Atmospheric Boundary Layers Based on Lie Group Analysis

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Two-parameter Mean Velocity Profile in Stably Stratified Atmospheric Boundary Layers Based on Lie Group Analysis |
| **arXiv ID** | 2612.22963v1 |
| **作者** | Xin Shao, Ning Zhang, Jianning Sun, Chaoxun Hang, Changwei Liu |
| **分类** | physics.ao-ph, physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22963) |
| **PDF** | https://arxiv.org/pdf/2612.22963 |
| **代码** | 未提供 |

---

## 核心贡献

> 通过 Lie 群分析解析推导稳定分层大气边界层的混合长度标度律（指数从中等稳定度的 4/7 变为强稳定度的 4/5），构建**仅含两个参数且无观测拟合系数**的均速剖面模型，RMSE 较 MOST 线性形式降低约一半。

1. **Lie 群分析推导标度律**：混合长度 $\propto$ Ozmidov 尺度的幂次
2. **稳定性依赖的指数**：中等稳定度时指数 **4/7**，强稳定度时 **4/5**，对应湍流涡旋**垂直耦合的丧失**
3. **两参数均速剖面模型**：参数为**稳定度参数**与**梯度 Richardson 数**，**无任何拟合到观测的系数**
4. **七个数据集验证**：跨多种地表类型
5. **精度提升**：RMSE 较 MOST 经典线性形式**降低约一半**

---

## 控制方程

**Monin-Obukhov 相似理论 (MOST)**：中性/弱稳定分层下的通量-梯度关系

$$\frac{\partial U}{\partial z} = \frac{u_*}{\kappa z}\Phi\left(\frac{z}{L}\right),\qquad \frac{u_*^2}{z} = -K_m \frac{\partial U}{\partial z}$$

**Ozmidov 尺度**（由浮力频率与耗散界定）：

$$l_O = \left(\frac{N^3}{\varepsilon}\right)^{1/4},\qquad N^2 = -\frac{\partial \bar{\theta}}{\partial z}\frac{g}{\theta_0}$$

**Lie 群分析导出的标度律**：

$$l = \alpha\, l_O^{\zeta(N)},\qquad \zeta = \begin{cases} 4/7 & \text{中等稳定度} \\ 4/5 & \text{强稳定度} \end{cases}$$

**两参数均速剖面**：

$$\bar{U}(z) = \frac{u_*}{\kappa}\left[\ln\left(\frac{z}{z_0}\right) + \psi_{R_\rho}\left(\frac{z}{L}\right)\right]$$

其中 $R_\rho$ 为梯度 Richardson 数。

---

## 数值方法

- **离散化**：解析推导（Lie 群不变分析）+ 观测数据统计
- **求解器**：闭式解析公式，无迭代
- **稳定性**：无（纯解析模型）；混合长度的 $\zeta$ 依赖关系由稳定性阈值切换
- **模型标定**：**无拟合系数** — 这是相对 MOST 线性形式的根本改进

---

## 计算成本

- **网格需求**：无网格需求（解析模型）
- **时间步长**：不适用
- **并行性**：逐点 O(1) 计算，**完全并行**
- **集成性**：可直接嵌入数值天气模式 (NWP) 与风电 CFD 的边界层参数化，作为 MOST 的即插即用替代

---

## 实验结论

- **数据集**：**七组**外场观测数据集，覆盖多种地表类型
- **基线**：MOST 的**经典线性形式**（$\Phi(z/L)$ 线性展开）
- **结果**：
  - 标度律与两参数模型均获七个数据集支持
  - **RMSE 相对 MOST 经典线性形式降低约一半**
  - 指数在强稳定度下从 4/7 增至 4/5，物理上对应湍流涡垂直耦合丧失

---

## 局限性

- 稳定分层专用（对流/中性层需 MOST 原形式）
- $4/7 \to 4/5$ 的切换阈值依赖经验判定，未给出普适理论界限
- 梯度 Richardson 数作为第二参数，在强剪切/复杂地形下适用性未验证
- 解析模型无法描述尾流不稳定、阵风等非平稳现象

---

## 相关工作

- [[2026-12-15-semi-convection-unit-ball-internal-gravity-modes]]
- [[2026-12-15-functional-renormalization-non-helical-MHD-turbulence]]

## 实现建议

- **实现难度**：✅ 推荐实现 — 纯解析公式，实现成本极低
- **预期性能**：O(1) 逐点计算，可直接替换 MOST 参数化
- **适用场景**：数值天气预报、风能资源评估、稳定大气边界层的湍流参数化；建议作为 MOST 线性形式的即插即用替代，并保留 $\zeta$ 的稳定性切换逻辑
