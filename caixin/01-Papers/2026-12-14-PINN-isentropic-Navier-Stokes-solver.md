# A Physics-Informed Neural Network Solver for Isentropic Navier-Stokes Flows

**arXiv ID**: [2612.17511](https://arxiv.org/abs/2612.17511)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Tomás Gandara, Ramon Codina, Joan Baiges (UPC / CRM)
**分类**: physics.flu-dyn, cs.CE, cs.NA, math.NA
**标签**: #PINN #NavierStokes #Isentropic #CFD

## 摘要
等熵 Navier-Stokes 方程提供了耦合流动与声学现象的速度-压力表述。物理信息神经网络 (PINN) 在该表述下复现涡脱落与相关压力脉动的能力仍缺乏充分表征。本文开发了一个在归一化控制残差中**保留非线性压力-密度耦合**的 PINN 求解器。针对圆柱绕流（截断域），求解器结合了完美匹配层 (PML) 阻尼与**跨连续时间窗的序贯训练** (sequential training over consecutive time windows)。采用稳态与非稳态制造解 (manufactured solutions) 进行验证，并以稳定化有限元 (FEM) 解作为后向台阶与圆柱绕流的参考解。

## 核心创新点
1. **非线性压力-密度耦合保留**：在 PINN 残差中保留等熵关系 $\rho = \rho(p)$ 的非线性项，而非线性化或固定化
2. **PML + 序贯时间窗训练**：将时间域分解为连续窗口，配合完美匹配层吸收外行波，抑制截断域反射
3. **制造解双重验证**：稳态与非稳态制造解配合稳定化 FEM 参考解建立可信度链
4. **FEM 场初始化**：非稳态圆柱绕流用已收敛 FEM 流场做初值，无需拟合后续轨迹即可维持涡脱落

## 控制方程
等熵 Navier-Stokes（压力-密度形式）：

$$\begin{aligned}
\rho\left(\frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u}\right) &= -\nabla p + \nabla\cdot\left(\mu(\nabla\mathbf{u} + \nabla\mathbf{u}^T) - \frac{2}{3}\mu(\nabla\cdot\mathbf{u})\mathbf{I}\right)\\
\frac{\partial \rho}{\partial t} + \nabla\cdot(\rho\mathbf{u}) &= 0,\quad \rho = \rho(p) \ \text{(等熵闭合)}
\end{aligned}$$

非线性耦合项 $(\mathbf{u}\cdot\nabla)\mathbf{u}$ 与 $\rho(p)$ 的双向依赖构成 PINN 残差非线性来源。

## 数值方法
- **离散化**: 物理信息神经网络 (连续场 + 自动微分求导)，对照稳定化 FEM
- **求解器**: PINN 序列训练 (time-marching over windows) + PML 外边界吸收
- **稳定性**: 制造解相对 $L^2$ 误差由 $O(10^{-4})$ 降至 $O(10^{-6})$（稳态）；非稳态精度强烈依赖训练配置与时间跨度

## 实验结论
- **算例**: 圆柱绕流 (Re 基准)、后向台阶、稳态/非稳态制造解
- **基线**: 稳定化有限元法 (FEM) 解
- **结果**:
  - 稳态制造解：相对 $L^2$ 误差 $10^{-4} \to 10^{-6}$
  - 后向台阶：PINN 正确复现不可压 vs 等熵配置下主回流区变化
  - 圆柱绕流：FEM 流场初始化后无需拟合参考轨迹即维持涡脱落；主导压力峰值频率分箱与 FEM 一致
  - 横向尾流速度出现**相位偏移**；压力谱峰值幅值与弱分量存在偏差

## 局限性
- 恢复精度**强烈依赖观测量**（observable）：压力谱一致但尾流速度相移
- 非稳态精度依赖训练配置与时间跨度，不具普适保证
- 截断域依赖 PML，边界几何复杂时 PML 有效性下降
- 未涉及湍流

## 相关工作
- [[2026-12-14-PINN-isentropic-Navier-Stokes-solver]]
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]
- [[2026-12-14-controllability-modes-turbulent-channel-POD]]

## 实现建议
- **实现难度**: ⚠️ 谨慎（PINN 训练调参成本高，序贯时间窗 + PML 需仔细配置）
- **预期性能**: 稳态 $10^{-6}$ 量级精度；非稳态需长时间窗序列训练
- **适用场景**: 几何复杂、边界不规则的可压缩声学-流动耦合快速评估；作为传统 CFD 的快速前向代理
