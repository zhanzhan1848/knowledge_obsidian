# Numerical Analysis of Laminarization in Heated Turbulent Pipe Flow with Finite Compressibility Effects

**arXiv ID**: [2612.18121](https://arxiv.org/abs/2612.18121)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Vedant Kumar, Kazuki Maeda (University of Tokyo / JAMSTEC)
**分类**: physics.flu-dyn
**标签**: #DNS #Laminarization #CompressibleFlow #TurbulentPipeFlow #WallHeatFlux #RANS

## 摘要
本文用直接数值模拟 (DNS) 研究**中等亚音速体马赫数**下空间发展气体湍流管流的热致层流化 (heat-induced laminarization)。先用 DNS 与标准 $k$-$\omega$ SST RANS 模型模拟恒定壁面热流的两种管流，对应 Shehata & McEligot (1998) 的低 Ma 实验（弱层流化 $Re_b = 6000$；强层流化 $Re_b = 4300$），长度 30 倍管径。DNS 与实测吻合良好，而 RANS **低估壁温**，验证了 DNS 的必要性与精度。

## 核心创新点
1. **DNS 验证低 Ma 层流化实验**：首次对 Shehata & McEligot 低 Ma 实验的 DNS 级验证
2. **RANS 层流化失效的定量证据**：$k$-$\omega$ SST **低估壁温**，层流化趋势刻画不足
3. **可压缩性对层流化的系统影响**：固定 $Re_b = 4300$ 提升入口 $M_b$
4. **壁面距离效应的发现**：平均流速峰值**从管中心移向管壁**（与低 Ma 层流化流场相反）
5. **流动结构粗化**：更高 $M_b$ 下涨落更弱、湍流结构更粗

## 控制方程
可压缩 N-S（理想气体，$\gamma$）+ 能量方程：

$$\begin{aligned}
\frac{\partial}{\partial t}(\rho\mathbf{u}) + \nabla\cdot(\rho\mathbf{u}\otimes\mathbf{u}) &= -\nabla p + \nabla\cdot\boldsymbol{\tau} \\
\frac{\partial}{\partial t}(\rho E) + \nabla\cdot((\rho E + p)\mathbf{u}) &= \nabla\cdot(\lambda\nabla T) - \text{(耗散项)}
\end{aligned}$$

层流化判据：管道内 $Re_\tau = u_\tau\nu/\nu_\tau$ 的衰减（$Re_\tau \propto 1/R_b$ 墙律）

## 数值方法
- **离散化**: 谱元/有限体积 + 非结构网格（DNS）
- **求解器**: DNS 为主，对照 $k$-$\omega$ SST RANS
- **稳定性**: 层流化对入口扰动高度敏感，需长展向域（30 D）与精细入口湍流度控制

## 实验结论
- **算例**: 恒壁热流管流，$Re_b = 6000$（弱）与 $4300$（强），30 D 展向
- **基线**: Shehata & McEligot (1998) 低 Ma 实验；$k$-$\omega$ SST RANS
- **结果**:
  - DNS 与实验吻合良好；RANS **低估壁温**
  - 提高入口 $M_b$（$Re_b$ 固定 4300）→ 更强的流向加速，应力衰减更快
  - 皮肤摩擦系数上升；平均流向速度峰值**向壁面径向移动**
  - 更高 $M_b$ 下涨落更弱、结构更粗

## 局限性
- 仅中等亚音速 ($M_b$ 提升幅度有限)，未涉及高 Ma 可压缩效应
- 恒壁热流，未考虑壁温随展向变化或流向加热
- 强层流化工况依赖 DNS 算力，成本高昂
- 层流化对入口条件的敏感性未做系统不确定性量化

## 相关工作
- [[2026-12-14-laminarization-heated-turbulent-pipe-compressibility]]
- [[2026-12-14-nonlinear-coherent-structures-corrugated-pipe]]
- [[2026-12-14-FGM-thermodiffusive-ammonia-hydrogen-flame]]

## 实现建议
- **实现难度**: ✅ 推荐实现（DNS 算例设置标准，OpenFOAM 可复现）
- **预期性能**: 30 D 展向 DNS 需 10⁸–10⁹ 网格量级；RANS 可秒级完成但壁温不可信
- **适用场景**: 高超声速/燃烧室热壁设计、层流化机理研究、RANS 层流化模型校准基准
