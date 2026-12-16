---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, CFD, RANS, EARSM, Turbulence, Transonic, Roe, MUSCL, AIAA]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.24890
---

# Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Evaluation of Explicit Algebraic Reynolds Stress Models for Turbulent Flow Simulations |
| **作者** | Thamires das Chagas Silva, João Luiz F. Azevedo (ITA / IAE-ALA, 巴西) |
| **发表** | arXiv 2612.24890v1, 2026-12-15；AIAA Aviation Forum；相关 DOI [10.2514/6.2024-3993](https://doi.org/10.2514/6.2024-3993) |
| **链接** | [原文](https://arxiv.org/abs/2612.24890) · [PDF](https://arxiv.org/pdf/2612.24890) · [HTML](https://arxiv.org/html/2612.24890v1) |
| **分类** | physics.flu-dyn (primary), physics.comp-ph |

---

## 核心贡献

> 用**单元中心有限体积 + Roe 通量分裂 + MUSCL** 的 3-D RANS 求解器系统评估两个显式代数雷诺应力模型 (EARSM)，覆盖激波、激波-边界层干扰与分离流动三类工业关键工况。

1. 给出 Wallin-Johansson 本构代数模型与 Hellsten 涡粘模型 (NLBSL) / 改进版 (NLBSL-V2) 的完整耦合实现
2. 用三个基准算例（零压梯度平板、OAT15A 跨音速翼型、NACA 0012 亚音速翼型）做验证
3. 定量对比：非线性模型计算成本与线性涡粘相当，但跨音速激波位置更准

---

## 技术方案

### 核心思想

线性涡粘模型（SA、SST）在复杂几何上因**丢失雷诺应力各向异性**而难以捕捉激波-边界层干扰中的分离起始点。EARSM 通过本构代数模型引入各向异性，但保持**显式**形式（无代数方程迭代），从而保留工业界可接受的成本。

### 关键技术

| 技术 | 说明 |
|------|------|
| **离散化** | 单元中心 (cell-centered) 有限体积法，一般非结构化网格 |
| **对流通量** | Roe 通量差分裂 (FDS)，迎风耗散 |
| **空间重构** | MUSCL 线性重构，重构变量 $\mathbf{q} = \{\rho, u, v, w, e_i, \mathcal{T}_1, \mathcal{T}_2\}$（含两个湍流量 $\mathcal{T}_1, \mathcal{T}_2$） |
| **本构代数模型** | Wallin & Johansson (2000)，提供额外各向异性张量 $a^{(ex)}_{ij}$（见下式） |
| **涡粘闭合** | Hellsten (2005) NLBSL（源自 Menter 1993 的 k-ω BSL/SST 族）与可压缩修正版 NLBSL-V2 |
| **基线模型** | Spalart-Allmaras (1992) 一方程模型、Menter SST (1994) 两方程模型 |
| **边界条件** | 非反射远场 (non-reflective farfield)；绝热无滑移壁面 |

### 数值格式细节

Roe 通量的面通量：

$$\mathbf{P}_{e}{k}\cdot\mathbf{S}_{k} = \frac{1}{2}\left[\mathbf{P}_e(\mathbf{Q}_L) + \mathbf{P}_e(\mathbf{Q}_R)\right]\cdot\mathbf{S}_k - \frac{1}{2}\left|\tilde{\mathbf{A}}_k\right|(\mathbf{Q}_R - \mathbf{Q}_L)\left|\mathbf{S}_k\right|$$

MUSCL 重构：

$$(\mathbf{q}_L)_k = \mathbf{q}_i + \psi_i \nabla \mathbf{q}_i \cdot \mathbf{r}^{\to k}_i, \qquad (\mathbf{q}_R)_k = \mathbf{q}_m + \psi_m \nabla \mathbf{q}_m \cdot \mathbf{r}^{\to k}_m$$

### 本构代数模型

$$\tau^t_{ij} = 2C^{\text{eff}}_\mu \rho k \tau S_{ij} - \frac{2}{3}\rho k \delta_{ij} - \rho k a^{(ex)}_{ij}$$

$$a^{(ex)}_{ij} = \beta_1\tilde{S}_{ij} + \beta_2\left(\tilde{\mathbf{S}}^2 - \tfrac{1}{3}II_S\mathbf{I}\right)_{ij} + \beta_3\left(\tilde{\mathbf{\Omega}}^2 - \tfrac{1}{3}II_\Omega\mathbf{I}\right)_{ij} + \beta_4\left(\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}} - \tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}\right)_{ij} + \cdots$$

由 Caley-Hamilton 定理，$S_{ij}$、$\Omega_{ij}$ 的全部高阶组合可归约为**十个张量独立组**，系数 $\beta_i$ 依赖五个独立不变量：

$$II_S = \mathrm{tr}\{\tilde{\mathbf{S}}^2\},\; II_\Omega = \mathrm{tr}\{\tilde{\mathbf{\Omega}}^2\},\; II_{IS} = \mathrm{tr}\{\tilde{\mathbf{S}}^3\},\; IV = \mathrm{tr}\{\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}^2\},\; V = \mathrm{tr}\{\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}^2\}$$

---

## 实验结论

- **算例 1 — 零压梯度平板**（验证算例）：确认两个非线性模型在当前代码版本中的实现正确性
- **算例 2 — OAT15A 跨音速翼型**：
  - **NLBSL-V2 的可压缩性效应是正确捕捉激波位置的关键**
  - 结果显示出比线性模型更好的激波-边界层干扰表现
- **算例 3 — NACA 0012 亚音速翼型**：
  - 网格：非结构化六面体，**57,344 cells**，翼型表面 257 点，外部边界距翼型 **500 倍弦长**（非反射远场），翼型表面 $y^+$ 分布见图 11
  - 实验参考：Ladson (4074) 与 McCroskey (1000) 风洞数据
  - $C_D$ 参考值：Ladson 插值 $C_D \approx 0.0080651$；McCroskey 平均曲线 $C_D = 0.0082176$
  - **EARSM 与实验数据差异相对较小**（即使在粗网格下）；但 **NLBSL-V2 的 $C_D$ 更靠近 SST，NLBSL 则明显偏离** —— 这是作者明确指出的意外行为

---

## 局限性

- NACA 0012 算例中 NLBSL 与 NLBSL-V2 行为**不一致**，作者承认需进一步研究才能得出普适结论
- 网格仍较粗，作者预期加密网格后阻力误差会改善
- 高攻角工况尚未纳入
- 属"简化算例"级别，尚未覆盖工业复杂构型

---

## 相关工作

- [[2026-12-16-EARSM-nonlinear-eddy-viscosity-transonic-aerodynamics]] — 姊妹篇（ABCM Congress），含更完整的模型推导
- [[2026-12-15-EDAC-Riemann-solvers-variable-density-incompressible]] — Riemann 求解器与人工可压缩性
- [[2026-12-15-path-conservative-Riemann-solvers-GPC-AC-unified]] — 路径守恒格式

---

## 实现建议

- **实现难度**: 🔴 高 — 完整 RANS + MUSCL + Roe + 十项不变量本构模型
- **预期性能**: 计算成本与 SA/SST 同级；跨音速激波位置精度提升（NLBSL-V2）
- **适用场景**: 工业气动设计迭代、激波-边界层干扰、分离预测
- **实现建议**: 若只关心激波位置，可优先实现 NLBSL-V2；NLBSL 的可压缩性缺失在跨音速下是硬伤
- **开源对照**: OpenFOAM `linearVStressModel` 框架可直接挂载自定义 `ReynoldsStressModel`
