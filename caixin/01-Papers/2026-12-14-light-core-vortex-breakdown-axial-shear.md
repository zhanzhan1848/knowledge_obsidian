# Breakdown of Light-Core Vortices with Axial Shear

**arXiv ID**: [2612.18382](https://arxiv.org/abs/2612.18382)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Tzu-Yao Huang, Artur K. Lidtke, Nicolas Valle, Gabriel D. Weymouth (ETH Zurich / Univ. Tokyo)
**分类**: physics.flu-dyn
**标签**: #VortexBreakdown #TwoPhaseFlow #LES #LinearStabilityAnalysis #MarineFlows #Cavitation

## 摘要
海洋流动中的噪声、冲刷与气体输运在很大程度上源于**轻芯涡 (light-core vortex)** 的破碎，例如破碎波下的通风涡与空化螺旋桨尖涡。本文研究 $Re = 10^4$、密度比 $10^{-3}\le\lambda_\rho\le1$、旋流数 $-0.4\le q\le0$ 下轻芯 $q$-涡的破碎，使用**线性稳定性分析 + LES + 轴向 Favre 平均能量收支**。

## 核心创新点
1. **离心 Richardson 数作为破碎控制参数**：$\mathit{Ri} = q^2\mathit{At}_\mathrm{m}$，$\mathit{At}_\mathrm{m} = (1-\lambda_\rho)/(\lambda_\rho+\frac{1}{2})$（含气团附加质量的 Atwood 数）
2. **两种竞争失稳模式**：小 $\mathit{Ri}$ → 界面处**"coil" 模式**；高 $\mathit{Ri}$ → 界面外**"ridge" 螺旋模式**
3. **发卡涡形成**：两模式竞争区域，波交叉处生成 hairpin 涡
4. **湍流 Froude 数作为预测量**：$\mathit{Fr} = \sqrt{E_\mathrm{shear}/\mathit{Ri}}$，跨三个数量级预测**峰值排出气体分数**
5. **低压力核心的再捕获机制**：湍流衰减后核心可再捕获排出气体，**仅取决于 $\mathit{Ri}$**
6. **强核心的保护效应**：峰值旋流为轴向射流速度 1/4 时，排出 <1%、再捕获 >90%
7. **可落地的输运模型**：$\mathit{Fr}$ 与 $\mathit{Ri}$ 只需基础流场信息

## 控制方程
两相流（含密度比）N-S + 涡动传递（vortex passage）输运模型：

$$q = \frac{\text{旋流数}}{} = -\frac{\oint(\mathbf{u}-\bar{\mathbf{u}})\times\mathbf{e}_\theta\cdot d\mathbf{x}}{\oint \mathbf{u}\times\mathbf{e}_\theta\cdot d\mathbf{x}}$$

能量收支（Favre 平均）：
$$E_\mathrm{shear} = \text{轴向流的剪切能量},\quad \mathit{Fr} = \sqrt{\frac{E_\mathrm{shear}}{\mathit{Ri}}}$$

## 数值方法
- **离散化**: LES（可压缩/两相密度比）+ 线性稳定性分析（轴向 Floquet）
- **求解器**: LES + Favre 平均能量收支后处理 + 线性特征值求解
- **稳定性**: 线性分析需轴向速度剖面冻结（frozen profile）假设，剪切强时该假设需检验

## 实验结论
- **算例**: $Re = 10^4$，$\lambda_\rho \in [10^{-3}, 1]$，$q \in [-0.4, 0]$
- **基线**: 线性稳定性预测 vs LES vs 能量收支
- **结果**:
  - 小 $\mathit{Ri}$：界面处 coil 模式失稳；高 $\mathit{Ri}$：ridge 模式主导
  - 两模式竞争区 → **发卡涡**
  - 失稳把轴向流剪切能 $E_\mathrm{shear}$ 转化为湍流，**排出气体**
  - $\mathit{Fr}$ 跨三个数量级预测峰值排出分数
  - 湍流衰减后核心**再捕获**气体，取决于 $\mathit{Ri}$
  - 强低压核心：峰值旋流 1/4 轴向射流速度时，排出 <1%，再捕获 >90%

## 局限性
- 冻结轴向速度剖面的线性分析假设在强剪切下受限
- 涡动传递 (vortex passage) 输运模型为经验参数化
- 参数空间有限（单一 $Re$，单一几何）
- 再捕获判据"仅依赖 $\mathit{Ri}$"在更宽参数域需再验证

## 相关工作
- [[2026-12-14-light-core-vortex-breakdown-axial-shear]]
- [[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]
- [[2026-12-14-capillary-wave-kinetics-turbulent-state]]

## 实现建议
- **实现难度**: ✅ 推荐实现（参数化少、量纲清晰，易于移植到 CFD 后处理）
- **预期性能**: 线性分析成本极低；LES 需中等算力
- **适用场景**: 空化螺旋桨/水轮机尖涡破碎预测；海洋结构物冲刷与气体输运建模；通风涡破裂机理
