# Nonlinear Coherent Structures in Axially Corrugated Pipe Flows

**arXiv ID**: [2612.18373](https://arxiv.org/abs/2612.18373)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Xuerao He, Kengo Deguchi, Hugh M. Blackburn (University of Melbourne)
**分类**: physics.flu-dyn
**标签**: #PipeFlow #Transition #CoherentStructures #AsymptoticPreserving #DNS #Instability

## 摘要
本文研究轴对称波纹管道中涌现的**非线性三维相干流动结构**。非轴对称线性失稳在小波纹幅值下即已存在。分析表明**中性稳定曲线存在低雷诺数转折点 (turning points)** 与**上边界**——继续增大壁面波纹幅值反而恢复线性稳定。在线性不稳定参数区间内，用三种方法计算稳态条带型 (streak-type) 有限幅值解：直接数值模拟 (DNS)、**渐近保持约化 (APR)**、以及大雷诺数渐近分析。

## 核心创新点
1. **非单调稳定边界**：波纹幅值过大反而**恢复线性稳定**（上边界），存在低 Re 转折点
2. **三方法交叉验证**：DNS / APR / 大 Re 渐近分析协同
3. **APR 中间层约化**：保留选定高阶项，在计算成本与精度间取得良好平衡
4. **解分支延拓**：从光滑管极限的行波解出发延拓分支
5. **扩展 APR 处理双波**：条带失稳波 + 壁面起伏波的耦合，将行波解变为**时间周期解**
6. **稳定性与混沌分界**：分岔点附近稳态解稳定；深入不稳定区后失稳饱和为**混沌流**

## 控制方程
不可压管流 N-S + 线性稳定性分析（Orr-Sommerfeld 型）：
$$\begin{aligned}
\sigma(\nabla^2 U - \mathbf{U}'') + i(\mathbf{U}\cdot\nabla)(\mathbf{U}'' - U\mathbf{U}') = (\nabla^2 - i\sigma A)(\nabla^2 - A)\mathbf{U}'\\
A = \frac{1}{Re}\nabla^2 + U
\end{aligned}$$

## 数值方法
- **离散化**: 谱方法（Fourier 展开 + Chebyshev 径向）+ DNS（体网格）
- **求解器**: 线性特征值求解（Floquet 准三维）→ 非线性 DNS → APR 约化 → 大 Re 渐近分析
- **稳定性**: 低 Re 转折点处中性曲线需精细的波数/幅值扫描；APR 需保持足够高阶项以捕获中性点

## 实验结论
- **算例**: 轴对称波纹管流，$Re$ 与波纹幅值参数化
- **基线**: 光滑管极限解；三种方法互为对照
- **结果**:
  - 中性稳定曲线有**低 Re 转折点**与**上边界**（过大波纹 → 线性稳定）
  - DNS：分岔点附近稳态解稳定；深入不稳定区 → 混沌
  - APR：小波纹幅值下可**快速估算稳态解流量**
  - 从光滑管行波解延拓分支成功；扩展 APR 计入两波后行波解 → **时间周期解**

## 局限性
- APR 仅在**小波纹幅值**下给出可靠流量估计
- 三维非轴对称效应处理成本高
- 非线性失稳饱和至混沌的定量刻画（Lyapunov 指数等）未详述
- 壁面波纹的几何建模（正弦 vs 方形）影响结论普适性

## 相关工作
- [[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]
- [[2026-12-14-laminarization-heated-turbulent-pipe-compressibility]]
- [[2026-12-14-spontaneous-stochasticity-three-vortex-collapse]]

## 实现建议
- **实现难度**: ⚠️ 谨慎（APR 实现需较高阶约化技巧；DNS 成本随 Re 与展向长度快速上升）
- **预期性能**: APR 较 DNS 快 1–2 个量级（维度约化）；大 Re 渐近分析最快但精度受限
- **适用场景**: 湍流转捩基础研究（相干结构谱库构建）、波纹管/粗糙管设计、层流化诱导结构分析
