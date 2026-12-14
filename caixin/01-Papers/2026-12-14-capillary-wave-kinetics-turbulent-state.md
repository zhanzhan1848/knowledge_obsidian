# Simulation of Capillary Wave Kinetics in a Turbulent State

**arXiv ID**: [2612.18493](https://arxiv.org/abs/2612.18493)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: E. A. Kochurin, A. O. Korotkevich ( Novosibirsk State University / Novosibirsk State Technical University)
**分类**: physics.flu-dyn
**标签**: #CapillaryWave #KineticEquation #WeakTurbulence #RKF45 #ZakharovFilonenkoSpectrum #NumericalMethod

## 摘要
本文数值研究湍流状态下**非线性毛细波**的动力学。尽管弱湍流理论进展显著，动理学方程的直接数值验证对多数系统仍是开放问题。原因有二：现有方法（如 Resio-Tracy 算法及其修改版使用**非均匀对数频率网格**）与直接数值模拟所用的**均匀波矢网格**不兼容；以及波数步长 $\Delta k$ 的离散性（**有限尺寸效应**）的影响。本文提出并验证了求解三维流体二维表面上传播的毛细波动力学方程的**新数值算法**，使用**任意步长 $\Delta k$ 的均匀波矢格点**。

## 核心创新点
1. **均匀波矢格点 + 任意 $\Delta k$**：解决对数频网格与均匀网格的不兼容问题
2. **碰撞积分直接在共振相互作用曲线 (resonant interaction curve) 上计算**：避免三维积分的巨额成本
3. **RKF 4/5 自适应步长 + 按物理过程分裂**（耗散与能量泵浦）
4. **支持各向异性、非定常波作用分布**
5. **高精度复现 Zakharov-Filonenko 谱**
6. **独立确认修正后的 Kolmogorov-Zakharov 常数** $C_0 = 6.97$（早期估计为 9.85，Pan & Yue 2017）——**首次独立确认**
7. **验证 $Delta k \to 0$ 时数值解收敛于精确解**（有限尺寸效应的严格检验）

## 控制方程
毛细波动力学方程（Zakharov 变量）：
$$\frac{\partial N(\mathbf{k})}{\partial t} = -\mathbf{k}\cdot\nabla_\mathbf{k} N + \text{(非线性相互作用)} - \gamma k^2 N + \text{(能量泵浦)}$$

碰撞积分（三波共振）$\text{St}(\mathbf{k})$ 在共振曲线 $\mathbf{k} = \mathbf{k}_1 + \mathbf{k}_2 - \mathbf{k}_3$ 上计算。

理论谱（Zakharov-Filonenko）：
$$N(k) \propto k^{-5/6}\exp\left(-\frac{C_0}{2}(k/k_0)^{2/3}\right),\quad C_0 \approx 6.97$$

## 数值方法
- **离散化**: 均匀二维波矢格点，任意 $\Delta k$；碰撞积分沿共振曲线求积
- **求解器**: Runge-Kutta-Fehlberg 4/5 阶 + 自适应步长 + 按物理过程分裂（耗散 / 泵浦）
- **稳定性**: RKF 自适应步长控制积分误差；分裂格式保证耗散与泵浦项各自稳定；$\Delta k$ 过小导致计算量 $O(N_k^2)$ 增长

## 计算成本
- **网格需求**: 波矢格点 $N_k \sim (k_\max/\Delta k)^2$，成本随 $1/\Delta k^2$ 增长
- **时间步长**: RKF 自适应，需满足耗散项稳定性 $\Delta t < 1/(\gamma k_\max^2)$
- **并行性**: 碰撞积分可沿共振曲线并行；整体存在角向耦合

## 实验结论
- **数据集**: 解析 Zakharov-Filonenko 谱
- **基线**: 理论谱 + Pan & Yue (2017) 的 $C_0 = 6.97$
- **结果**:
  - 高精度复现理论谱
  - **独立确认** $C_0 = 6.97$（首次独立验证）
  - 验证 $\Delta k \to 0$ 时数值解逼近精确解（有限尺寸效应可控）
  - 可计算各向异性、非定常波作用分布

## 局限性
- 仅针对毛细波（重力波、惯性波未涉及）
- 仅二维波矢空间（各向同性近似的放宽已实现但需算例）
- 未与直接数值模拟 (DNS) 做定量对照
- $C_0$ 的确认仅基于单一理论谱族

## 相关工作
- [[2026-12-14-capillary-wave-kinetics-turbulent-state]]
- [[2026-12-14-spontaneous-stochasticity-three-vortex-collapse]]
- [[2026-12-14-light-core-vortex-breakdown-axial-shear]]

## 实现建议
- **实现难度**: ✅ 推荐实现（算法结构清晰，RKF45 + 分裂格式为标准组件）
- **预期性能**: 成本 $O(N_k^2)$；中等分辨率（$N_k \sim 10^3$）在单节点数小时内可完成
- **适用场景**: 弱湍流波动力学理论验证；波浪/界面波能量谱预测；作为 DNS 波谱后处理工具
