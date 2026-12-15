---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, VortexBreakdown, Swirl, Turbomachinery, HydroDynamics, RotatingInstability]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.21929
---

# Helical vortex breakdown in a hydropower draft tube: effect of the draft tube geometry and the operating point variation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Helical vortex breakdown in a hydropower draft tube : effect of the draft tube geometry and the operating point variation |
| **arXiv ID** | 2612.21929v1 |
| **作者** | Artur Gesla, Yanis Pitaval, Eunok Yim |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.21929) |
| **PDF** | https://arxiv.org/pdf/2612.21929 |
| **代码** | 未提供 |

---

## 核心贡献

> 揭示 Francis 型水轮机尾水管中螺旋型涡破裂的驱动机制：发散段的**不利轴向压力梯度**导致涡剖面破裂并激发超临界饱和的螺旋振荡；锥角增大导致完全流动分离，最不稳定构型出现在有效流通截面使不利压力梯度最大化的时刻。

1. **涡剖面破裂机制**：发散段（锥形扩散管）施加的**轴向压力梯度**导致涡剖面破裂
2. **螺旋振荡超临界饱和**：螺旋扰动在超过临界后**饱和**（非失稳发散）
3. **几何参数化研究**：系统研究**发散段开角 (cone opening angle)** 与**入口剖面旋度 (swirl degree)** 对螺旋扰动稳定性的影响
4. **开角单调效应**：开角增大导致**完全流动分离**
5. **最不利构型判据**：当**有效流通截面使不利轴向压力梯度最大化**时，得到**最不稳定的构型**

---

## 控制方程

**水轮机尾水管内的流动**：旋流射流在锥形扩散管中发展

$$\frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = -\nabla p + \nu\nabla^2\mathbf{u}$$

**不利轴向压力梯度**：扩散段中轴向压降

$$\frac{\partial p}{\partial z} < 0 \quad (\text{扩散段}) \;\Longrightarrow\; \frac{dU}{dz} > 0 \;\Longrightarrow\; \text{涡剖面拉伸}$$

**旋流射流 (swirling jet) 剖面**（入口）：切向动量通量 $G = \int \rho u_\theta u_r dA$，轴向速度剖面呈 Rankine 型。

**螺旋扰动稳定性**：轴对称涡剖面在不利压力梯度下的螺旋（螺旋对称）失稳；临界条件由 $St$（Strouhal）与 $Sw$（swirl number）刻画：

$$Sw = \frac{G}{\int \rho u_z^2 dA}, \qquad \text{失稳判据} \; f(Sw, \mathrm{Re}, \text{geometry}) = 0$$

---

## 数值方法

- **离散化**：轴对称 (axi-symmetric) 有限体积求解器 + 螺旋扰动的模态分析
- **求解器**：稳态轴对称流场（SIMPLE 类算法）+ 线性/非线性螺旋模态稳定性分析
- **稳定性**：
  - 基础流求解用压力-速度耦合（SIMPLE/PISO），收敛准则为残差下降 4–5 个数量级
  - 螺旋模态：$e^{\sigma t + i m\theta}$ 的时域/频域稳定性分析，$m$ 为周向波数
  - 模拟了超临界后的**饱和态**（需要非线性求解或 LES）
- **参数扫描**：锥角、入口旋度、运行点（转速/流量）

---

## 计算成本

- **网格需求**：轴对称网格，规模小；近尾水管壁需边界层分辨
- **时间步长**：稳态求解无需时间步；线性稳定性为无成本计算
- **并行性**：小规模问题，并行收益有限
- **成本**：**低** — 轴对称建模使原本昂贵的三维螺旋问题变得廉价

---

## 实验结论

- **数据集**：参数化尾水管几何（锥角）+ 入口旋流剖面 + 运行点
- **基线**：经典轴对称模型下的涡剖面
- **结果**：
  - 发散段的**不利轴向压力梯度**是涡剖面破裂与螺旋振荡的驱动力
  - 螺旋振荡**超临界饱和**
  - **开角增大 → 完全流动分离**
  - **最不稳定构型 = 不利轴向压力梯度最大化时**（由有效流通截面决定）

---

## 局限性

- 轴对称建模（真实螺旋流动为三维）
- 入口为解析/参数化旋流剖面，非真实转轮尾迹
- 线性稳定性分析为主，超临界饱和依赖简化非线性模型
- 未考虑叶片通过频率 (blade passing frequency) 等真实运行激励
- 未包含空化/空蚀（尾水管常见问题）

---

## 相关工作

- [[2026-12-14-light-core-vortex-breakdown-axial-shear]]
- [[2026-12-15-active-rotating-particles-slow-flow]]

## 实现建议

- **实现难度**：✅ 推荐实现 — 轴对称 CFD + 模态稳定性分析，工具链成熟且成本低
- **预期性能**：单案例计算量在笔记本电脑上可完成；适合参数扫描
- **适用场景**：水轮机/ Francis 机型尾水管设计、旋流燃烧器（swirl burner）稳定性分析、旋流分离器设计；**特别适合作为三维 CFD 前期的快速参数筛选工具**
