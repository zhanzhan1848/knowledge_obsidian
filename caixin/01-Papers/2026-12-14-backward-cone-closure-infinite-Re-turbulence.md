# A Stochastic Backward-Cone Closure for Turbulence at Infinite Reynolds Number

**arXiv ID**: [2612.17851](https://arxiv.org/abs/2612.17851)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Bogdan Teaca
**分类**: physics.flu-dyn, math-ph, math.MP, physics.comp-ph
**标签**: #TurbulenceClosure #ReInfinity #StochasticLagrangian #HybridEulerianLagrangian #ScientificML

## 摘要
$\mathrm{Re} \to \infty$ 下的三维不可压湍流模拟用 DNS 不可行：运动黏度 $\nu \to 0$，Kolmogorov 尺度 $\eta \to 0$，速度场丧失经典可微性。传统 LES 依赖唯象涡黏，在回传 (backscatter) 与非平衡次滤波输运上表现不佳。本文引入**混合 Eulerian-Lagrangian 宏步闭合**，基于 Constantin-Iyer 随机 Lagrange 表述与自发随机性 (spontaneous stochasticity)。利用对流扫掠尺度 $\Delta t_{\mathrm{CFL}}$ 与滤波尺度涡周转时间 $\tau_\ell \sim (\ell^2/\varepsilon)^{1/3}$ 之间的尺度分离，在宏区间 $T_1 \lesssim \tau_\ell$ 上演化光滑滤波载流场 (carrier field)，并通过**沿时间反向的随机轨迹**重构次滤波输运。

## 核心创新点
1. **后向弥散锥 (Backward Dispersion Cone)**：由有限相关时间 OU 模型驱动的反向随机轨迹，采样初始速度经单模态切线性形变 Jacobian 前拉，并投影到无散、动量守恒子空间
2. **混合 Eulerian-Lagrangian 架构**：在粗网格上解耦大尺度对流与次滤波弥散
3. **能量诊断动态更新耗散参数** $\varepsilon$：载流场预测器 vs 随机重构的对比
4. **集合协方差作为次滤波应力与局部能量通量** $\Pi_\ell$ 的结构代理
5. **端到端可微、守恒约束的归纳偏置**（SciML 友好）

## 控制方程
不可压 Navier-Stokes + 次滤波应力闭合：

$$\frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = -\nabla p + \nu\nabla^2\mathbf{u} - \nabla\cdot\boldsymbol{\tau}_\ell$$

$$\boldsymbol{\tau}_\ell \approx \Pi_\ell I - \text{(backward-cone stochastic reconstruction)}$$

关键尺度分离：$\Delta t_{\mathrm{CFL}} \ll \tau_\ell \sim (\ell^2/\varepsilon)^{1/3}$

## 数值方法
- **离散化**: 粗网格上的载流场（Eulerian）+ 粒子/轨迹级次滤波重构（Lagrangian）
- **求解器**: 宏步进 (macro-stepping, $T_1 \lesssim \tau_\ell$) + 后向随机轨迹重构
- **稳定性**: 动量守恒投影至无散子空间；$\varepsilon$ 由能量诊断自适应更新，避免硬编码闭合常数

## 计算成本
- **网格需求**: 粗网格（DNS 的 $10^{-2}$–$10^{-3}$ 量级 cell 数），远低于 DNS
- **时间步长**: 宏步 $T_1 \lesssim \tau_\ell$（远大于 CFL 步长）
- **并行性**: 载流场求解可并行；轨迹集合统计（协方差、$\Pi_\ell$）需全局规约

## 实验结论
- **数据集**: DNS 参考（概念验证阶段）
- **基线**: DNS、LES（唯象涡黏）
- **结果**: 承诺比 DNS 快数个量级（orders-of-magnitude speedup）；可回传与非平衡输运处理优于涡黏假设（论述层面）

## 局限性
- 论文以**框架/架构论证**为主，完整的 Re→∞ 数值验证仍属待办
- OU 模型对惯性区相对弥散的近似为有限相关时间，与真实 Lévy 型标度不符
- 单模态切线性 Jacobian 近似在强非线性形变区失效
- 集合协方差作为应力代理的量级标定需针对具体 $\varepsilon$ 场标定

## 相关工作
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]
- [[2026-12-14-loss-budgets-axial-compressor-rows]]
- [[2026-12-14-prandtl-secondary-flows-wind-farm-hill]]

## 实现建议
- **实现难度**: ⚠️ 谨慎（理论新颖，验证不足；建议作为 SciML 归纳偏置而非生产级求解器）
- **预期性能**: 理论上比 DNS 快 O(10²)–O(10³)
- **适用场景**: 极高 Re 湍流统计（DNS 不可行区间）的探索性研究；作为可微代理模型嵌入优化/反问题流程
