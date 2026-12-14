# On Prandtl's Secondary Flows in a Wind Farm over a Two-Dimensional Hill

**arXiv ID**: [2612.18378](https://arxiv.org/abs/2612.18378)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Malcolm Ian D Souza, Sina Nozarian, Mahdi Abkar, Navid Zehtabiyan-Rezaie (University of Wind)
**分类**: physics.flu-dyn
**标签**: #PrandtlSecondaryFlow #LES #RANS #WindFarm #Terrain #SecondaryFlowsOfSecondKind

## 摘要
随着风电场扩展至复杂地形，其流动物理需更好理解。特别是由**雷诺应力各向异性**驱动的 Prandtl **第二类次生流**，在风能领域关注甚少。LES 能捕捉这些运动但**无法将其与共存的**地形诱导**第一类次生流**分离；而线性涡黏 RANS 模型**无法再现第二类次生流**。本文采用两步法：先用验证过的 LES 对比丘陵算例与等效平地风电场；再用**渐进数据增强 (PDA) RANS** 模型（非线性雷诺应力型式）通过**停用责任修正项**来隔离第二类次生流。

## 核心创新点
1. **第二类次生流与第一类的分离**：PDA RANS 停用雷诺应力修正项的消融 (ablation) 技巧
2. **丘陵上第一类次生流的成因**：涡拉伸 + 侧向涡量向流向的倾斜；越过丘陵顶部时这些项**符号反转**
3. **背风侧上部转子区出现反向取向的涡对**
4. **第二类次生流的作用**：**强化**地形诱导涡、下游**维持**流向涡量
5. **定量结论**：丘陵对第二类次生流本身影响**微弱**（marginal）
6. PDA RANS 合理复现流向涡量及其生成项

## 控制方程
不可压 N-S + 雷诺应力输运（RANS）+ LES 亚格子模型：

$$\frac{\partial u_i}{\partial t} + \frac{\partial (u_i u_j)}{\partial x_j} = -\frac{1}{\rho}\frac{\partial p}{\partial x_i} + \nu\frac{\partial^2 u_i}{\partial x_j^2} - \frac{\partial \overline{u_i'u_j'}}{\partial x_j}$$

地形诱导（第一类）：地形曲率 → 流向涡量产生 $S_\omega = \mathbf{S}\cdot\boldsymbol{\omega}$（拉伸 + 倾斜）

## 数值方法
- **离散化**: LES（DNS-like 亚格子模型）；PDA RANS 非线性雷诺应力
- **求解器**: LES 参照 + RANS 消融对照
- **稳定性**: PDA RANS 非线性项需充分迭代收敛；LES 需大计算域覆盖丘陵与转子区

## 实验结论
- **算例**: 六台风机风电场 + 二维高斯丘陵
- **基线**: 等效平地风电场；PDA RANS（完整 vs 停用雷诺应力修正项）
- **结果**:
  - 丘陵通过涡拉伸与侧向涡量倾斜产生**第一类**次生流
  - 越过丘陵顶部上述项**符号反转** → 背风侧上部转子区**反向涡对**
  - 雷诺应力源项在丘陵附近增强，但**被第一类运动掩盖**
  - 第一类运动下游衰减，流动渐近平地情形
  - PDA RANS 合理复现流向涡量与生成项
  - 停用雷诺应力修正 → 背风侧涡对**减弱**，下游流向涡量**几乎完全消失**
  - 结论：**第二类次生流强化地形涡并维持下游流向涡量**；丘陵对其本身影响微弱

## 局限性
- 二维高斯丘陵（理想化），真实地形多尺度各向异性未覆盖
- 单一直线排列风机配置
- LES/RANS 结果间存在一定差异，作者以"合理复现"表述
- 雷诺应力各向异性建模对 RANS 结果影响大，PDA 修正项本身有模型不确定性

## 相关工作
- [[2026-12-14-prandtl-secondary-flows-wind-farm-hill]]
- [[2026-12-14-backward-cone-closure-infinite-Re-turbulence]]
- [[2026-12-14-controllability-modes-turbulent-channel-POD]]

## 实现建议
- **实现难度**: ✅ 推荐实现（OpenFOAM 即可；LES 需中大规模算力）
- **预期性能**: LES 需 ~10⁷ 网格；PDA RANS 消融分析成本极低，可作为研究主路径
- **适用场景**: 复杂地形风电场选址与尾流评估；非线性格式 RANS（RNG k-ε、SSG/ERA 等）的各向异性预测能力标定
