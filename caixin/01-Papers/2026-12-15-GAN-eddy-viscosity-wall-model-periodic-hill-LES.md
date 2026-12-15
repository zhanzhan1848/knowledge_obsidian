---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, LES, WallModel, GAN, Turbulence, MachineLearning, HighReynoldsNumber]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.21796
---

# GAN-Based Eddy-Viscosity Wall Model for Large Eddy Simulation of Periodic Hill Flow

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GAN-Based Eddy-Viscosity Wall Model for Large Eddy Simulation of Periodic Hill Flow |
| **arXiv ID** | 2612.21796v1 |
| **作者** | Takumi Endo, Thomas Indinger |
| **分类** | physics.flu-dyn |
| **发表** | arXiv 2026-12-14（13 页，7 图，5 表；AIAA SciTech 2027 预印本） |
| **链接** | [原文](https://arxiv.org/abs/2612.21796) |
| **PDF** | https://arxiv.org/pdf/2612.21796 |
| **代码** | 未提供 |

---

## 核心贡献

> 提出基于 GAN 的壁面模型，为带压力梯度的 LES 提供 eddy-viscosity 型壁面应力预测；周期山丘流分离长度误差从 ~30% 降至 9.65%，计算成本仅为壁面解析 LES 的约 2.0%。

1. **GAN 壁面模型**：用生成对抗网络预测壁面剪切应力，作为 LES 的局部边界条件
2. **针对压力梯度的改进**：现有壁面模型在**有压梯度流动**中表现不佳，本文专门处理此缺陷
3. **输入特征丰富**：patches 包含速度场、压力梯度、摩擦速度、壁面法向距离（全部无量纲化）
4. **两个周期山丘算例**：hill shape parameter $\alpha = 1$ 与 $\alpha = 0.5$
5. **成本优势**：仅需壁面解析 LES 成本的约 **2.0%**

---

## 控制方程

LES 的涡粘性模型（eddy-viscosity wall model），近壁用粘性底层模型：

$$\frac{\partial \mathbf{u}}{\partial t} + \nabla\cdot(\mathbf{u}\otimes\mathbf{u}) = -\nabla p + \nu_{eff}\nabla^2\mathbf{u}, \qquad \nu_{eff} = \nu + \nu_t$$

壁面应力边界条件由 GAN 给出（替代对数律壁面模型）：

$$\tau_w(\mathbf{x}_s) = \left[\tau_{w,s}(\mathbf{x}_s),\ \tau_{w,n}(\mathbf{x}_s)\right]$$

GAN 生成器接收无量纲化输入 patch，输出中心区域的**流向与展向**壁面剪切应力。

---

## 数值方法

- **离散化**：LES 求解器（具体格式未详述）+ 局部 patch 提取的 GAN 推理
- **求解器**：GAN（生成器 + 判别器）训练于 DNS/LES 参考数据；推理时逐 patch 前向
- **输入特征**：速度场 patch、压力梯度、摩擦速度 $u_\tau$、壁面法向距离（以参考速度/长度无量纲化）
- **稳定性**：
  - 壁面应力作为局部边界条件直接施加于 LES 求解器
  - 训练/推理数据分布一致性是关键（不同 $\alpha$ 需独立模型）
- **对比基线**：壁面欠解析 LES（无壁面模型）、基于对数律的壁面模型

---

## 计算成本

- **网格需求**：LES 网格（远低于 DNS）
- **时间步长**：由 LES CFL 决定
- **成本**：仅约 **2.0%** 的壁面解析 LES 成本（GAN 推理开销可忽略）
- **并行性**：patch 级独立推理，**完美并行**；LES 求解器本身并行良好

---

## 实验结论

- **数据集**：周期山丘流 (periodic hill flow)，$\alpha = 1$ 与 $\alpha = 0.5$；以 DNS 为参考
- **基线**：壁面欠解析 LES、对数律壁面模型
- **结果**：
  - **$\alpha = 1$**：所有流动区域精度**均优于**两个基线
    - 分离长度误差：壁面欠解析 LES **30.64%** → 对数律壁面模型 **29.16%** → GAN 壁面模型 **9.65%**
  - **$\alpha = 0.5$**：速度剖面吻合良好，但分离区的定量评估显示**仍需更多训练数据**
  - 计算成本约为壁面解析 LES 的 **2.0%**

---

## 局限性

- **几何专用**：每个流动几何（甚至每个 $\alpha$）需要独立训练，泛化性有限（$\alpha=0.5$ 分离区仍欠佳）
- 仅 eddy-viscosity 型，无法表示近壁壁面惯性 (wall inertia) 与对流记忆
- GAN 训练需大量 DNS 参考数据
- 推理需在每个时间步进行 patch 提取，存在数据搬运开销

---

## 相关工作

- [[2026-12-15-backward-cone-closure-infinite-Re-turbulence]]
- [[2026-12-15-Operator-Language-Model-PDE-world-model]]
- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]]

## 实现建议

- **实现难度**：⚠️ 谨慎 — GAN 训练流程复杂（需生成对抗训练、调参），但**推理端集成简单**（patch → 网络 → 壁面应力）
- **预期性能**：成本极低（约 2% 壁面解析 LES），精度提升显著（分离长度误差降 3 倍）
- **适用场景**：高雷诺数含压梯度流动（气动外形、汽车、飞机）、无法承担壁面解析 LES 的工程算例；建议按几何/工况分别训练，预留迁移学习接口
