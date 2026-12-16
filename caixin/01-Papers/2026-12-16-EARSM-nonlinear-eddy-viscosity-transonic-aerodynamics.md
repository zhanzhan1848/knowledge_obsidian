---
type: paper
created: 2026-12-16
updated: 2026-12-16
tags: [paper, CFD, RANS, EARSM, Turbulence, Transonic, WallinJohansson, Hellsten, NLBSL, AIAA]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.24923
---

# Investigation of Nonlinear Eddy-Viscosity Models in Transonic Aerodynamics

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Investigation of Nonlinear Eddy-Viscosity Models in Transonic Aerodynamics |
| **作者** | Thamires das Chagas Silva, Murilo Luiz de Bitencourt, João Luiz F. Azevedo (ITA / IAE-ALA, 巴西) |
| **发表** | arXiv 2612.24923v1, 2026-12-15；28th ABCM International Congress of Mechanical Engineering |
| **链接** | [原文](https://arxiv.org/abs/2612.24923) · [PDF](https://arxiv.org/pdf/2612.24923) |
| **分类** | physics.flu-dyn (primary) |
| **代码** | N/A |

---

## 核心贡献

> 工业 CFD 中长期以线性涡粘模型 (SA/SST) 为标准，本工作验证**显式代数雷诺应力模型 (EARSM)** 在保持同等计算成本的前提下，可提升跨音速外流预测精度。

1. 建立两个 EARSM 与 3-D RANS 方程的耦合实现并做工业级验证
2. 在 OAT15A 翼型的跨音速流动上证明非线性模型对激波位置的刻画更准
3. 给出"成本可比于线性模型"的定量论证，回应工业界对高阶闭合模型的算力顾虑

---

## 技术方案

### 核心思想

RANS 湍流建模的根本困难是**闭合问题 (closure problem)**：$\overline{u_i'u_j'}$ 未建模。线性涡粘模型假定 $\tau^t_{ij} = \mu_t(\partial u_i/\partial x_j + \partial u_j/\partial x_i) - \frac{2}{3}\rho k \delta_{ij}$，完全丢失**各向异性**信息，无法表达激波-边界层干扰中的应力定向。

EARSM 的做法：把雷诺应力张量拆成**各向同性部分**（由涡粘模型给出）与**各向异性部分**（由本构代数模型给出），后者是应变率与涡量率张量的十项张量不变量组合。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Wallin & Johansson (2000) 本构代数模型** | 提供额外各向异性张量 $a^{(ex)}_{ij}$，由 $S_{ij}$、$\Omega_{ij}$ 的十个张量独立组构成 |
| **Hellsten (2005) NLBSL** | 基于 $k$-\omega 的涡粘模型，经 Hellsten 标定；BSL 与 Menter (1993) 的 SST 基本等价，仅涡粘系数定义不同 |
| **NLBSL-V2** | 改进版，**引入可压缩性效应**，这对跨音速激波位置的正确预测至关重要 |
| **3-D RANS 求解器** | 单元中心有限体积法 (cell-centered FVM)，一般非结构化网格 |
| **对流格式** | Roe 通量差分裂 (flux-difference splitting) + MUSCL 线性重构 |
| **边界条件** | 非反射远场 (non-reflective farfield)、绝热无滑移壁面 |

### 本构代数模型数学形式

雷诺应力分解：

$$\tau^t_{ij} = 2C^{\text{eff}}_\mu \rho k \tau S_{ij} - \frac{2}{3}\rho k\,\delta_{ij} - \rho k\, a^{(ex)}_{ij}$$

其中 $a^{(ex)}_{ij}$ 由十个张量独立组构成：

$$\mathbf{a} = \beta_1 \tilde{\mathbf{S}} + \beta_2\left(\tilde{\mathbf{S}}^2 - \tfrac{1}{3}II_S \mathbf{I}\right) + \beta_3\left(\tilde{\mathbf{\Omega}}^2 - \tfrac{1}{3}II_\Omega \mathbf{I}\right) + \beta_4\left(\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}} - \tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}\right) + \cdots$$

$$\beta_5\left(\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}} - \tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}^2\right) + \beta_6\left(\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}^2 + \tilde{\mathbf{\Omega}}^2\tilde{\mathbf{S}} - \tfrac{2}{3}IV\mathbf{I}\right) + \beta_7\left(\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}^2 + \tilde{\mathbf{\Omega}}^2\tilde{\mathbf{S}}^2 - \tfrac{2}{3}V\mathbf{I}\right) + \beta_8\left(\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}^2 - \tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}\right) + \beta_9\left(\tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}^2 - \tilde{\mathbf{\Omega}}^2\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}\right) + \beta_{10}\left(\tilde{\mathbf{\Omega}}\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}^2 - \tilde{\mathbf{\Omega}}^2\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}\right)$$

五个独立不变量（Caley-Hamilton 定理降阶）：

$$II_S = \mathrm{tr}\{\tilde{\mathbf{S}}^2\}, \quad II_\Omega = \mathrm{tr}\{\tilde{\mathbf{\Omega}}^2\}, \quad II_{IS} = \mathrm{tr}\{\tilde{\mathbf{S}}^3\}, \quad IV = \mathrm{tr}\{\tilde{\mathbf{S}}\tilde{\mathbf{\Omega}}^2\}, \quad V = \mathrm{tr}\{\tilde{\mathbf{S}}^2\tilde{\mathbf{\Omega}}^2}$$

其中 $\tilde{\mathbf{S}} = \tau S_{ij}$，$\tilde{\mathbf{\Omega}} = \tau \Omega_{ij}$，$\tau$ 为湍流特征时间。

---

## 实验结论

- **算例**: OAT15A 翼型跨音速流动
- **基线**: Spalart-Allmaras、SST (线性涡粘)，工业界当前标准
- **结果**:
  - 两个 EARSM 在保持与线性涡粘模型**可比计算成本**的前提下，有潜力提升外流气动仿真精度
  - **NLBSL-V2 中的可压缩性效应是正确捕捉激波位置的关键**
  - 2-D 跨音速算例的成本估计（~$10^4$ 元量级）支持进一步工业应用探索

---

## 局限性

- 算例几何仍较简单，属 **verification/validation** 性质，尚未覆盖复杂工业构型
- 姊妹篇 [[2026-12-16-EARSM-evaluation-transonic-flow-simulations]] 显示 NACA 0012 算例中 NLBSL-V2 的阻力系数反而更靠近 SST，而 NLBSL 偏离较大——**模型行为尚不完全一致**
- 未系统评估更高攻角下的表现

---

## 相关工作

- [[2026-12-16-EARSM-evaluation-transonic-flow-simulations]] — 同一课题组的姊妹篇（AIAA Aviation Forum）
- [[2026-12-15-GAN-eddy-viscosity-wall-model-periodic-hill-LES]] — LES 壁面建模
- [[2026-12-15-path-conservative-Riemann-solvers-GPC-AC-unified]] — 激波捕获的数值侧

---

## 实现建议

- **实现难度**: 🔴 高 — 需实现 Wallin-Johansson CAM（十项不变量降阶 + 系数 $\beta_i$ 求解）与 Hellsten 涡粘标定，含可压缩性修正
- **预期性能**: 成本与 SA/SST 相当（**显式**代数，无迭代），精度在激波-边界层干扰工况下提升
- **适用场景**: 跨音速/超音速外流、激波-边界层干扰、分离流动的工业级 RANS
- **开源实现参考**: OpenFOAM 有 `linearVStressModel` 与 `nonlinearVStressModel` 框架，Wallin-Johansson CAM 可作为 `RAS` 模型接入
