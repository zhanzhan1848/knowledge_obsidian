# Spontaneous Stochasticity in Three-Vortex Collapse

**arXiv ID**: [2612.18314](https://arxiv.org/abs/2612.18314)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Francesco Grotto, Milo Viviani (Scuola Normale Superiore)
**分类**: physics.flu-dyn, math.PR
**标签**: #VortexMethod #PointVortex #StochasticRegularization #Singularity #SpontaneousStochasticity

## 摘要
本文证明：对三涡坍缩施加**高斯过程**的小随机扰动可阻止奇异性，并在去除随机正则化后留下坍缩后**暴涌轨迹 (bursting trajectories)** 上的非平凡概率分布。随机正则化依赖分数随机强迫的 **Hurst 参数**：非常粗糙的强迫可能无法阻止三涡坍缩，甚至**导致更早的两涡坍缩**；而至少具有布朗运动正则性的强迫能有效正则化奇异系统。

## 核心创新点
1. **自发随机性的完整解释**：在可积流体动力学系统中，首次给出坍缩后涡暴涌的**精确解析表达式**
2. **Hurst 参数正则性判据**：强迫粗糙度决定能否阻止坍缩（阈值为布朗运动正则性）
3. **反向坍缩现象**：极粗糙强迫反而诱发**两涡坍缩**（早于三涡坍缩）
4. **概率分布的重整化**：需重整化发散的角速度，机制为"在第一积分允许的自相似类中随机选择" + 由系统不稳定性传播微小强迫导致的**非均匀角向分布**
5. **异常能量水平**：某些特殊能量水平下，涡以概率 **1/2** 不暴涌

## 控制方程
点涡 (point vortex) 系统（Stokes 流的 Biot-Savart 方程，N 涡情形）：

$$\frac{d\mathbf{x}_i}{dt} = \frac{1}{2\pi}\sum_{j\neq i}\frac{\mathbf{J}(\mathbf{x}_i - \mathbf{x}_j)}{|\mathbf{x}_i - \mathbf{x}_j|^2}$$

随机正则化（分数布朗强迫，Hurst 参数 $H$）：
$$\frac{d\mathbf{x}_i}{dt} = \frac{1}{2\pi}\sum_{j\neq i}\frac{\mathbf{J}(\mathbf{x}_i-\mathbf{x}_j)}{|\mathbf{x}_i-\mathbf{x}_j|^2} + \sqrt{2\sigma}\,\mathbf{B}^{(H)}_i(t)$$

第一积分（Hamiltonian）：$H = \sum_{i<j}\Gamma_{ij}\log|\mathbf{x}_i-\mathbf{x}_j|$

## 数值方法
- **离散化**: 点涡 ODE 系统 + 分数布朗运动强迫
- **求解器**: 自相似类分析 + 解析概率分布；数值上用高精度积分器
- **稳定性**: 奇异点附近需自适应正则化步长；$H$ 与 $\sigma$ 共同决定正则化有效性

## 实验结论
- **数据集**: 解析（闭式解）
- **基线**: 确定性点涡坍缩解
- **结果**:
  - $H \ge 1/2$（至少布朗正则）：有效阻止坍缩
  - 极粗糙强迫（低 $H$）：可能**加速**坍缩，退化为两涡坍缩
  - 坍缩后暴涌参数与系统守恒量（Hamiltonian）精确关联
  - 概率分布 = 随机选择自相似类 ⊗ 非均匀角向分布
  - 特殊能量水平下不暴涌概率恰为 1/2

## 局限性
- 仅限理想点涡（无粘性涡核、无边界），远离真实 CFD
- 3 涡特例，未推广到多涡湍流
- 数值验证深度依赖解析结果（循环论证风险）
- 分数布朗强迫的物理对应（真实湍流噪声并非分数布朗）未论证

## 相关工作
- [[2026-12-14-spontaneous-stochasticity-three-vortex-collapse]]
- [[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]
- [[2026-12-14-capillary-wave-kinetics-turbulent-state]]

## 实现建议
- **实现难度**: ✅ 推荐实现（点涡 ODE + fBm 库，代码量小）
- **预期性能**: 解析级；数值验证需高精度积分器处理奇异点
- **适用场景**: 奇异性正则化理论；点涡法 (vortex method) 的数值稳定性分析；随机正则化方法的基准问题
