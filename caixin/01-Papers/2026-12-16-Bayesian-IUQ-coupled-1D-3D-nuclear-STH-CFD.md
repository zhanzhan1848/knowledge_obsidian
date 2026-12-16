---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, BayesianIUQ, UncertaintyQuantification, CFD, NuclearEngineering, SurrogateModel, OpenFOAM, EnKF]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.24924
---

# Bayesian Inverse Uncertainty Quantification for Coupled 1D-3D Models of Advanced Nuclear Systems

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Bayesian Inverse Uncertainty Quantification for Coupled 1D-3D Models of Advanced Nuclear Systems |
| **作者** | Zikang Yao, Eugene Yee, Fue-Sang Lien (University of Toronto / Ontario Tech University) |
| **发表** | arXiv 2612.24924v1, 2026-12-15 |
| **链接** | [原文](https://arxiv.org/abs/2612.24924) · [PDF](https://arxiv.org/pdf/2612.24924) |
| **分类** | physics.comp-ph (primary) |
| **代码** | Flownex SE + OpenFOAM（商业工具链） |

---

## 核心贡献

> 首次构建**针对双向耦合 1D–3D STH-CFD 瞬态**的贝叶斯反演不确定度量化 (IUQ) 框架，并把"结构模型依赖性"提升为一级结论。

1. 用 Flownex SE–OpenFOAM 双向耦合模拟 NACIE-UP 回路燃料棒模拟器 (FPS) 的**保护性失流瞬态**
2. 用**可微主成分-高斯过程 (PC-GP) 代理模型**替代昂贵的耦合 CFD 计算，使 MCMC 采样从数周降到**约 1 分钟**
3. **关键发现**：把 FPS 从 1D 解析解升级到 3D CFD 解后，流量系数与热容因子的后验均值分别移动了 **6.6 和 4.7 个 1D 后验标准差**——单一模型结构下的窄后验**不能**界定另一种模型结构的影响
4. 耦合模型把质量流量误差降低 **44%**（主要在流量衰减段），留出的 FPS 出口温度误差降低 **15%**

---

## 技术方案

### 核心思想

核反应堆安全分析需要既能解析**全系统响应**、又能解析**关键部件三维行为**的模型。1D 系统热工水力 (STH) 代码便宜但空间分辨率不足；CFD 精确但把整个回路做 3D 成本极高。

贝叶斯 IUQ 的参数估计**依赖于部件如何建模**（model-form dependence）。以往只能在 STH 与 CFD **各自独立**做 IUQ。本文首次在**双向耦合**的 STH-CFD 瞬态上标定。

### 关键技术

| 技术 | 说明 |
|------|------|
| **1D-3D 双向耦合** | 系统级 STH 代码 (Flownex SE) 与局部 CFD (OpenFOAM) 在时间步上交换边界条件 |
| **贝叶斯反演 IUQ** | 对流量系数、热容因子等不确定参数做后验推断 |
| **可微 PC-GP 代理** | 主成分降维 + 高斯过程，对耦合轨迹做可微代理 |
| **Metropolis 调整的微正则 Langevin MCMC (MALA)** | 用代理模型的梯度做 Langevin 采样 + Metropolis 校正 |
| **保护性失流瞬态** | Loss-of-flow (LOF) 工况，NACIE-UP 回路 |
| **留出验证 (withheld replay)** | 5 次验证重放 |

### 计算成本对比

| 项目 | 数值 |
|------|------|
| 直接采样所需耦合瞬态 | 数周计算时间（每次数周） |
| 代理模型训练所需瞬态 | **81 次**训练瞬态 |
| 验证重放 | **5 次** |
| 相对直接采样的节省 | **近两个数量级** |
| MCMC 采样时间 | **约 1 分钟** |

### 后验移动量

$$\Delta \mu_{\text{flow coefficient}} = 6.6\,\sigma_{\text{1D posterior}}, \qquad \Delta \mu_{\text{thermal capacitance}} = 4.7\,\sigma_{\text{1D posterior}}$$

---

## 公式

代理模型形式（可微主成分-高斯过程）：

$$\mathbf{y}(\theta) \approx \boldsymbol{\mu}_{\text{PC}}(\theta) + \boldsymbol{\Phi}\,\mathbf{f}_{\text{GP}}(\theta), \qquad \mathbf{f}_{\text{GP}} \sim \mathcal{GP}(0, k)$$

MALA 采样：

$$\theta_{t+1} = \theta_t + \frac{\varepsilon^2}{2}\nabla_{\theta}\log p(\mathbf{y}_{\text{data}} \mid \mathbf{y}(\theta)) + \varepsilon\,\boldsymbol{\xi}, \qquad \boldsymbol{\xi}\sim\mathcal{N}(0, I)$$

耦合模型与代理的吻合度：**0.14 K** 以内。

---

## 实验结论

- **模型**: Flownex SE (1D STH) + OpenFOAM (3D CFD FPS)，双向耦合
- **工况**: NACIE-UP 回路燃料棒模拟器的保护性失流瞬态
- **结果**:
  - 1D 后验的设计点采样使耦合计算集中在期望后验附近
  - 耦合模型质量流量误差降低 **44%**（主要在 flow coast-down 段）
  - 留出的 FPS 出口温度误差降低 **15%**
  - 耦合重放与代理模型吻合在 **0.14 K** 内
  - 解析**亚通道温度差 37–120 K**，是 5%–95% 后验分位状态之间温差的**十倍以上**
  - 3D 解析使后验均值大幅移动（6.6σ / 4.7σ）

---

## 局限性

- 单一回路/单一瞬态类型（LOF），未覆盖其它事故工况
- 依赖商业工具链 (Flownex SE) 与 OpenFOAM 的耦合实现，可复现性受限
- 代理模型在参数空间边界处精度未验证

---

## 相关工作

- [[2026-12-16-EARSM-evaluation-transonic-flow-simulations]] — CFD 验证方法学
- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]] — 混合数值-神经加速
- [[2026-12-15-online-ML-DMS-rarefied-gas-collision-model]] — 在线学习物理模型

---

## 实现建议

- **实现难度**: 🔴 高 — 双向耦合代码 + 可微代理 + MCMC 采样
- **预期性能**: 采样成本降低近两个数量级（数周 → 1 分钟）；精度由 81 个训练瞬态支撑
- **适用场景**: 核安全分析、不确定度量化敏感的工程设计（热工水力、风电、氢能）
- **核心启示**: **模型结构误差必须与参数不确定度同等对待**——窄后验 ≠ 结论稳健
- **开源替代**: 可用 OpenFOAM + 自建 1D 系统代码替代 Flownex SE；代理可用 PyTorch/JAX 实现可微 PC-GP
