# FGM Modeling of Thermo-Diffusively Unstable Ammonia-Hydrogen Flames

**arXiv ID**: [2612.18690](https://arxiv.org/abs/2612.18690)
**提交日期**: 2026-12-11 (公告: 2026-12-14)
**作者**: Stijn N. J. Schepers, Jeroen A. van Oijen (TU Delft)
**分类**: physics.flu-dyn, physics.comp-ph
**标签**: #FGM #Combustion #ThermoDiffusiveInstability #Ammonia #ReducedChemistry

## 摘要
贫氨-氢火焰由于氢的优先扩散而热扩散不稳定 (thermo-diffusively, TD unstable)，这会局部改变元素组成与焓。本文将**火焰生成流形 (Flamelet-Generated Manifold, FGM)** 方法应用于二维平面 TD 不稳定氨-氢-空气火焰 ($\phi = 0.4$，燃料含 60 vol% H₂)，并将四种流形与详细化学 (detailed chemistry, DC) 对比。传统二维流形基于固定混合组成下的当量比变化；新流形由**非拉伸火焰 (unstretched flamelets)** 构成，其入口条件设定为复现拉伸火焰的理论燃烧侧元素质量分数与焓。

## 核心创新点
1. **3-D FGM 流形**：焓作为独立控制变量，可独立变化
2. **拉伸耦合流形**：元素质量分数变化与焓变化通过拉伸速率耦合进入流形
3. **TD 不稳定性定量评估**：传统 2-D 流形低估消耗率 **25%** → 2-D 拉伸耦合流形误差降至 **3%** → 3-D 流形 **<1%**
4. **胞元尺寸 (cell size) 复现**：仅 3-D 流形能紧密跟随 DC 色散关系并在 **5%** 内复现胞元尺寸
5. **首次**：将局部元素组成与焓同时纳入 FGM 流形以预测 TD 燃烧速率

## 控制方程
FGM 表征：$\mathbf{q}(\mathbf{z}) = \mathbf{Z}(\mathbf{z})$，控制变量 $\mathbf{z}$ 如 $\xi, \eta$（焓、总碳/氢/氮元素质量分数）

TD 不稳定判据（拉伸火焰）：Soret 扩散下 $d(\text{元素质量分数})/dT > 0$

燃烧速率误差定义：
$$\varepsilon = \frac{|\dot{m}''_{\text{FGM}} - \dot{m}''_{\text{DC}}|}{\dot{m}''_{\text{DC}}}$$

## 数值方法
- **离散化**: 有限体积 + FGM 查表插值（控制变量空间插值）
- **求解器**: 二维平面 TD 不稳定火焰（线性 + 非线性区）+ 一维拉伸平板火焰验证
- **稳定性**: 流形表外插值是精度瓶颈；非拉伸 flamelets 需足够宽的拉伸比覆盖

## 实验结论
- **算例**: 二维 TD 不稳定氨-氢-空气火焰，$\phi=0.4$，60 vol% H₂
- **基线**: 详细化学 (DC)
- **结果**:
  - 传统 2-D 流形：单位火焰长度消耗率**低估 25%**
  - 2-D 拉伸耦合流形：误差降至 **3%**
  - 3-D 流形（焓独立）：误差 **<1%**
  - 两种新流形对平板火焰的拉伸响应相同，但**仅 3-D 流形**跟随 DC 色散关系、胞元尺寸 5% 内复现
  - 残余差异由**胞元动力学**主导，而非流形构造

## 局限性
- 限于二维平面火焰；三维 TD 不稳定火焰未验证
- FGM 假设准平衡化学，非平衡区（如热态燃料）失效
- 拉伸速率与流形控制变量的耦合为经验构造，非严格推导
- 氨燃料的低温化学仍需简化机理配合

## 相关工作
- [[2026-12-14-FGM-thermodiffusive-ammonia-hydrogen-flame]]
- [[2026-12-14-thermoacoustic-early-warning-Hankel-PCA]]
- [[2026-12-14-laminarization-heated-turbulent-pipe-compressibility]]

## 实现建议
- **实现难度**: ✅ 推荐实现（FGM 表生成工具链成熟，如 Cantera flamelet + 自建流形）
- **预期性能**: 相比详细化学提速 2–3 个量级；3-D 流形表尺寸增加约 1 个维度
- **适用场景**: 氨/氢燃烧器设计、氢能燃烧不稳定预测、TD 不稳定火焰机理研究
