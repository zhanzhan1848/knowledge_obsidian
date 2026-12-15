---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, Aeroelasticity, FSI, FlagInstability, CyberPhysical, WindEnergy]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22948
---

# A cyber-physical platform for aeroelastic system evaluation and its application to rigid inverted flags

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A cyber-physical platform for aeroelastic system evaluation and its application to rigid inverted flags |
| **arXiv ID** | 2612.22948v1 |
| **作者** | Winthrop Townsend, Cecilia Huertas-Cerdeira |
| **分类** | physics.flu-dyn, nlin.CD |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22948) |
| **PDF** | https://arxiv.org/pdf/2612.22948 |
| **代码** | 未提供 |

---

## 核心贡献

> 开发**信息-物理一体化 (cyber-physical)** 平台，在无需改动实验硬件的前提下快速评估大参数空间中的双向耦合流固相互作用；以刚性倒置旗帜为案例，完整验证了静态/动态气动弹性失稳、极限环振荡与混沌动力学，并用电机械负阻尼抵消硬件引入的耗散。

1. **参数化快速评估**：在宽范围的非线性参数下快速评估扭簧安装平板的**双向耦合 FSI**
2. **无需改动硬件**：避免传统方法为变参数而重新装配实验装置
3. **完整验证**：与**匹配的完全物理系统**上的新实验对比，流动激励动力学得到彻底验证
4. **负阻尼补偿**：通过**负信息-物理阻尼** (negative cyber-physical damping) 刻画并抵消引入电机械硬件的影响
5. **动力学全谱复现**：成功复现**静态与动态气动弹性失稳、极限环振荡、混沌动力学**
6. **数据集生成**：为复杂非线性结构行为生成大量流动激励动力学数据

---

## 控制方程

**气动弹性（旗帜）系统的经典建模** — 涡脱落激励的平板模型：

$$m\,\ddot{x} + c\dot{x} + kx = \frac{1}{2}\rho U^2 C_L(\alpha)\, A \sin\alpha$$

其中气动力系数 $C_L$ 依赖相对攻角 $\alpha$，且在涡脱落区呈自激特性（$C_L$ 依赖 $\dot{x}$）。

**信息-物理耦合架构**：用 CFD 计算流场气动力，通过控制回路注入到物理执行器，形成闭环：

$$\text{Physical plate} \xrightarrow{\text{aero loads}} \text{CFD model} \xrightarrow{\text{actuation}} \text{Physical plate}$$

**负阻尼设计**：人为引入负的等效阻尼 $c_{\rm neg} < 0$ 以补偿电机械硬件引入的额外阻尼：

$$c_{\rm total} = c_{\rm aero} + c_{\rm mech} + c_{\rm elec} + c_{\rm cyber} \to c_{\rm target}$$

---

## 数值方法

- **离散化**：CFD 求解器（非定常、涡脱出的高保真计算）+ 结构动力学（扭簧-质量系统）
- **求解器**：双向耦合 FSI；参数化 CFD 扫描 + 物理平台同步
- **稳定性**：
  - 负阻尼设计要求**精确补偿**：$c_{\rm cyber} = c_{\rm target} - c_{\rm aero} - c_{\rm mech} - c_{\rm elec}$，需在线辨识
  - 非定常 CFD 需足够时间分辨率解析涡脱落（Strouhal 数约束时间步）
  - 闭环延迟可能引入动力学伪影
- **物理系统匹配**：完全物理系统上的实验用于验证

---

## 计算成本

- **网格需求**：平板/旗帜的非定常 CFD 网格，需分辨涡脱落
- **时间步长**：受涡脱落时间尺度约束
- **并行性**：CFD 并行良好；参数扫描需任务级并行
- **平台价值**：**用一次 CFD 计算替代大量实验**，大幅降低数据获取成本（这是核心贡献）

---

## 实验结论

- **数据集**：平台上生成的流动激励系统动力学数据集 + 匹配的完全物理系统实验
- **基线**：低雷诺数数值模拟
- **结果**：
  - 平台能复现**静态与动态气动弹性失稳、极限环振荡、混沌动力学**
  - 实验测得的旗帜动力学与**低 Re 数值模拟呈现相同的主要动力学区域**，但存在若干差异：**不对称态与混沌态不同、振荡幅值增大**
  - 负信息-物理阻尼成功**表征并抵消**了电机械硬件的影响
  - 生成大规模数据集用于数据驱动建模与控制

---

## 局限性

- 仅单一几何（刚性倒置旗帜 + 扭簧平板）
- 实验与低 Re 数值模拟存在系统性差异（高 Re 实验更易混沌）
- 负阻尼补偿需在线系统辨识，实现复杂
- CFD 与物理平台的同步延迟影响保真度

---

## 相关工作

- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]]
- [[2026-12-15-GAN-eddy-viscosity-wall-model-periodic-hill-LES]]

## 实现建议

- **实现难度**：⚠️ 谨慎 — 需硬件（CFD 集群 + 实时接口 + 执行器）与软件协同；纯软件部分（非定常 FSI + 参数扫描）可独立实现
- **预期性能**：单次 CFD 参数评估成本高，但相比实验成本降低 1–2 个数量级
- **适用场景**：气动弹性稳定性研究（旗帜、桥面、叶片颤振）、风能采集优化、数据驱动的 FSI 控制器训练数据生成；**建议优先用于高参数空间扫描，随后用实验验证关键点**
