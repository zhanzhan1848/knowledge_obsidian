---
type: paper
created: 2026-12-15
updated: 2026-12-15
tags: [paper, MachineLearning, PDE, JEPA, OperatorLearning, SolverAcceleration]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/abs/2612.22806
---

# Operator Language Model: a world model of PDEs with the precision of numerical solvers

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Operator Language Model: a world model of PDEs with the precision of numerical solvers |
| **arXiv ID** | 2612.22806v1 |
| **作者** | Juan Diego Toscano, Qile Jiang, George Em Karniadakis (Yale) |
| **分类** | cs.LG, cs.AI, math.NA, physics.comp-ph |
| **发表** | arXiv 2026-12-14 |
| **链接** | [原文](https://arxiv.org/abs/2612.22806) |
| **PDF** | https://arxiv.org/pdf/2612.22806 |
| **代码** | 未提供 |

---

## 核心贡献

> 提出算子语言模型 (OLM)：在联合嵌入预测架构 (JEPA) 下训练，自动从文字描述、稀疏测量或少量样例中识别控制方程并求解 30 类方程；作为"预测-校正"器，将误差从百分之几降到 $10^{-11}$，达到求解器精度。

1. **30 类方程族**：直接从文字描述、稀疏测量或少量样例获得解
2. **JEPA 训练**：算子潜空间**无标签自动**按方程特征自组织
3. **方程识别**：潜空间能识别每个问题的控制方程，即使方程**随时间变化**
4. **预测-校正机制**：OLM 给出快速预测，经典求解器通过施加识别出的方程进行校正
5. **精度跃迁**：误差从百分之几降到低至 **$10^{-11}$**
6. **贝叶斯解释**：算子潜空间是方程的**先验**，求解器给出**后验**
7. **复杂任务验证**：恢复从未观测到的耦合场，重建实验流动 — 从圆柱绕流尾迹到**活体小鼠脑内脑脊液运动**

---

## 控制方程

通用 PDE 框架。OLM 的核心是学习**算子** $\mathcal{G} = \mathcal{G}_{\text{eq}}$（PDE 的解算子），将方程类型编码到潜空间。

**预测-校正循环**：

$$\hat{\mathbf{U}}^{(0)} = \mathrm{OLM}(\text{description}, \text{measurements})$$

$$\hat{\mathbf{U}}^{(k+1)} = \hat{\mathbf{U}}^{(k)} - \mathcal{M}^{-1}\left[\mathcal{R}(\hat{\mathbf{U}}^{(k)})\right]$$

其中 $\mathcal{R}$ 为识别出的方程的残差算子，$\mathcal{M}$ 为对应的求解器。贝叶斯解读：

$$p(\mathcal{G} \mid \text{data}) \ \propto\ p(\text{data} \mid \mathcal{G})\, p(\mathcal{G}),\qquad p(\mathcal{G}) = \text{JEPA 潜空间先验}$$

---

## 数值方法

- **离散化**：不依赖具体离散化格式（潜空间级算子学习）；校正步骤使用经典求解器
- **求解器**：JEPA 预训练的 Transformer 编码器 + 经典数值求解器组合
- **稳定性**：校正循环等价于求解器的 Newton/迭代收敛机制 — 稳定性由求解器保证，OLM 仅提供良好初值
- **误差控制**：从百分之几 → $10^{-11}$，说明 OLM 提供的是高质量初值而非替代

---

## 计算成本

- **训练成本**：JEPA 在 30 类方程上的大规模训练（需大量算力）
- **推理成本**：单次前向 + 少量求解器迭代 → **远低于纯求解器**（论文称达到前沿 LLM agent 时间/成本的一小部分）
- **并行性**：GPU 推理高度并行
- **优势**：稀疏测量场景下无需重建完整初始条件（传统求解器必需）

---

## 实验结论

- **数据集**：30 类方程族；圆柱绕流尾迹；活体小鼠脑内脑脊液运动
- **基线**：前沿 LLM agent（写专用代码求解）
- **结果**：
  - 达到**求解器精度**（$10^{-11}$ 量级）
  - 方程**随时间变化**时仍能识别
  - 恢复**从未观测到的耦合场**
  - 重建实验流动（圆柱尾迹、小鼠脑脊液）
  - 成本与时间仅为前沿 LLM agent 的**一小部分**

---

## 局限性

- 30 类方程族为有限集合，超出范围需重新训练
- 需要经典求解器配合，无法真正"免求解器"（依赖求解器存在）
- 训练需大量数据与算力（未给出开源）
- 稀疏测量下的算子识别在噪声条件下表现未详述
- 活体小鼠实验验证的规模与对照细节需查阅正文

---

## 相关工作

- [[2026-12-15-relaxation-PINN-hyperbolic-conservation-laws]]
- [[2026-12-15-Hybrid-numerical-neural-two-phase-porous-media]]
- [[2026-12-15-GAN-eddy-viscosity-wall-model-periodic-hill-LES]]

## 实现建议

- **实现难度**：❌ 不推荐 — JEPA 预训练权重未开源，30 类方程族的训练成本极高
- **预期性能**：若获得权重，推理极快；但作为研究参考价值 >> 直接工程价值
- **适用场景**：研究方向参考（物理机器学习的前沿范式：AI 应"嵌入方程"而非仅描述方程）；工程上可借鉴其**预测-校正**架构思想（用学习模型给求解器提供初值）
