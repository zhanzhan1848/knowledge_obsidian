# Loss Generation and Energy Budgets in the Embedded Rows of a Multistage Axial Compressor

**arXiv ID**: [2612.18286](https://arxiv.org/abs/2612.18286)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Gustavo Lopes, Matteo Dellacasagrande, Pawel J. Przytarski, Davide Lengani (University of Trento)
**分类**: physics.flu-dyn
**标签**: #Turbomachinery #AxialCompressor #EnergyBudget #EntropyBudget #WallResolved #LES

## 摘要
嵌入式压气机排的损失部分在叶片上生成，部分由上游尾流与湍流的掺混生成。由于缺乏上下游相邻排的分辨数据，设计方法将两者分开处理（入口用混合面，叶片用转换相关式）。本文评估**十一级轴流压气机壁面分辨模拟**中每一排的**熵与湍动能收支 (budget)**，逐区域且逐频率进行。

## 核心创新点
1. **首次获得嵌入式排的完整分辨能量收支**（十一级轴流压气机，弦长 $Re = 2.5\times10^5$）
2. **损失三分律**：边界层与尾流生成嵌入式排损失的四分之三；通道掺混生成剩余四分之一
3. **排间演化律**：尾流掺混部分**从第一级增长到第五级**后趋稳；边界层部分**各级相同**
4. **压力功机制**：被切尾流以行坐标系涨落能量进入通道，下游排的势场对其做功；一部分经**负生产**回到平均流，其余耗散
5. **无下游邻居的排没有压力功**（关键对照）
6. **傅里叶分解**：跨整个叶片通过周期，分离叶频成分、尾缘脱落谱系、宽带湍流

## 控制方程
湍动能收支（可压缩）：
$$\frac{\partial k}{\partial t} + \underbrace{(\mathbf{u}\cdot\nabla)k}_{\text{advection}} = \underbrace{-\overline{u_i'u_j'\frac{\partial \bar{u}_i}{\partial x_j}}_{\text{production}} - \underbrace{\varepsilon}_{\text{dissipation}} + \text{(viscous + pressure work terms)}$$

熵产：$\dot{S}_{gen} = \text{(viscous dissipation)} + \text{(entropy flux by turbulent transport)}$

## 数值方法
- **离散化**: 壁面分辨 LES（wall-resolved），叶尖间隙建模
- **求解器**: 不可压/低 Ma 求解器 + 逐区域、逐频率的谱分解（傅里叶叶通过分解 + POD/FFT）
- **稳定性**: 壁面分辨需极高 $y^+$ 控制与时间平均收敛（长平均）

## 实验结论
- **算例**: 十一级轴流压气机，弦长 $Re = 2.5\times10^5$，壁面分辨模拟
- **基线**: 传统设计方法（混合面 + 转换相关式）作为对比基准
- **结果**:
  - 边界层 + 尾流 = 嵌入式排损失的 **3/4**；通道掺混 = **1/4**
  - 边界层部分从第一级静子开始**各级相同**，不依赖吸力面边界层厚度
  - 吸力面边界层随级次**变厚**，因为转换在更湍动的来流下**前移**
  - 掺混部分从第一级到第五级**增长**
  - 被切尾流进入通道时携带行坐标系涨落能量，下游势场对其做功
  - 二者之一经**负生产**回到平均流，其余耗散
  - 叶频成分通过**数百个弱三元交互**把能量交给湍流，传递量由第一级被切尾流设定
  - 无下游排时**无压力功**

## 局限性
- 单一部件构型与工况
- 壁面分辨模拟成本高，仅单点运行工况
- 频谱分解的时间窗长度影响分辨率与统计收敛
- 未涉及可压缩效应（低 Ma 假设）

## 相关工作
- [[2026-12-14-loss-budgets-axial-compressor-rows]]
- [[2026-12-14-laminarization-heated-turbulent-pipe-compressibility]]
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]

## 实现建议
- **实现难度**: ⚠️ 谨慎（壁面分辨 LES + 谱分解为重资产投入）
- **预期性能**: 单点算例需千核·小时量级；预算后处理为 post-processing 成本
- **适用场景**: 压气机排级间匹配设计；混合面模型与湍流入口条件的**定量标定依据**；混流损失模型开发
