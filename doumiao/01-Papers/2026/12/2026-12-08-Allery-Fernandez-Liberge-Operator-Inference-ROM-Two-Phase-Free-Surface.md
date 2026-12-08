---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [paper, fluid-rendering, water, free-surface, wave, VOF, reduced-order-model, operator-inference, ROM, olaFlow]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.10711
---

# Operator Inference Reduced Order Model for Two-Phase Free-Surface Flows

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Operator inference reduced order model for two-phase free-surface flows |
| **作者** | Cyrille Allery, Carlos Núñez Fernández, Erwan Liberge (Sorbonne Université / Institut de Mathématiques de Jussieu) |
| **发表** | arXiv 2612.10711v1 · 2026-12-07 · physics.flu-dyn / math.NA |
| **链接** | [原文](https://arxiv.org/abs/2612.10711) |
| **DOI** | — |
| **代码** | 未提供（基于 olaFlow 有限体积求解器快照训练） |

---

## 核心贡献

> 为两相 Volume-of-Fluid (VOF) 水波仿真构建**非侵入式降阶模型 (ROM)**：利用方程对体积分数与速度的**至多三次多项式结构**，直接推导降阶模型的结构，再用 Operator Inference 从投影快照推断算子；**双三次项**导致未知系数远超样本数，故采用**对偶形式**求解推断问题，速度提升 **2~4 个数量级**。

1. **结构化 ROM 推导**：由于密度与粘度是体积分数的仿射函数，连续方程在体积分数与速度上是**至多三次多项式**，因此降阶模型可写成含线性/二次/三次项的**耦合**降阶方程，算子结构由原方程直接导出（而非黑盒拟合）。
2. **对偶形式的算子推断**：三次项使得未知系数数量远大于训练样本数，转而求解其**对偶问题**，问题规模只依赖快照数量而不依赖未知系数数量。
3. **覆盖插值与外推两种工况**：在参数化 2D 波动水槽与含桩的 3D 水箱上验证，支持波高的**插值**与时间的**外推**。

---

## 技术方案

### 核心思想

对于两相 VOF 水波：
- 密度 $\rho(\alpha) = \alpha\rho_1 + (1-\alpha)\rho_2$
- 粘度 $\mu(\alpha) = \alpha\mu_1 + (1-\alpha)\mu_2$

均为体积分数 $\alpha$ 的仿射函数。代入 VOF 输运方程与动量方程后，控制方程对 $(\alpha, \mathbf{u})$ 呈**至多三次多项式**依赖。由此可以写出显式的降阶模型：

$$\frac{d\boldsymbol{z}}{dt} = A\boldsymbol{z} + B(\boldsymbol{z}, \boldsymbol{z}) + C(\boldsymbol{z}, \boldsymbol{z}, \boldsymbol{z})$$

其中 $A$ 为线性算子，$B$ 为二次（双线性）算子，$C$ 为三次算子，$\boldsymbol{z}$ 是体积分数与速度的降阶坐标。

**关键工程问题**：三次项使未知系数总数 $N_c$ 远超快照数 $N_s$。常规的最小二乘 $N_c \times N_c$ 问题过定/欠定失衡且数值病态。本文转而求解其**对偶 (dual) 问题**，范数为 $N_s \times N_s$，规模只取决于快照数量。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Operator Inference (OpInf)** | 通过投影快照推断降阶算子，结构已知故为"非黑盒" |
| **对偶形式推断** | 求解规模从 $N_c$ 依赖降为 $N_s$ 依赖 |
| **正则化最小二乘** | 抑制推断病态 |
| **olaFlow 有限体积求解器** | FVM 求解器，生成训练快照；支持 wave flume / 3D wave tank with pile |
| **仿射物性耦合** | 密度/粘度对体积分数仿射 → 保证多项式结构 |
| **体积分数-速度耦合降阶** | 两个场联合降阶而非独立处理 |

### 训练 / 评估工况

- **插值工况**：参数化 2D 波动水槽（parametric 2D wave flume），在波高参数维度上插值
- **外推工况**：含桩的 3D 水箱（3D wave tank with a pile），在时间维度上外推

---

## 公式

```math
% 仿射物性
\rho(\alpha) = \alpha\rho_1 + (1-\alpha)\rho_2, \qquad
\mu(\alpha)  = \alpha\mu_1  + (1-\alpha)\mu_2

% 耦合降阶模型（结构由原始多项式方程导出）
\frac{d\boldsymbol{z}}{dt}
= A\boldsymbol{z}
+ B(\boldsymbol{z}, \boldsymbol{z})
+ C(\boldsymbol{z}, \boldsymbol{z}, \boldsymbol{z})

% 算子推断（正则化最小二乘）
\min_{\hat{A},\hat{B},\hat{C}}
\left\| \frac{d\boldsymbol{z}}{dt}
- \hat{A}\boldsymbol{z}
- \hat{B}(\boldsymbol{z},\boldsymbol{z})
- \hat{C}(\boldsymbol{z},\boldsymbol{z},\boldsymbol{z}) \right\|^2
+ \lambda R(\hat{A},\hat{B},\hat{C})
```

---

## 实验结论

- **数据集**：olaFlow 有限体积求解器生成的快照（参数化 2D 波动水槽 + 含桩 3D 水箱）
- **基线**：全阶模型（FVM）本身；推断形式为线性/二次/三次耦合算子
- **结果**：
  - 插值工况下 **相对误差很小**
  - 相比全阶模型实现 **2~4 个数量级的加速**

---

## 局限性

- 训练依赖高质量 FVM 快照，ROM 上限受快照质量与覆盖范围限制；时间外推的稳定性未给出定量细节
- 三次项需对偶化处理，损失了直接的稀疏性/可解释性优势
- 未讨论与机器学习代理模型（如 Neural Operator / FNO）的对比
- 摘要未涉及渲染环节，仅为数值降阶

---

## 相关工作

- [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] — 折射场逆向渲染
- [[2026-03-15-Optimal-Transport-Fluid-Simulation]] — 最优传输流体
- [[2026-11-08-Pore-Scale-Capillary-Imbibition-FIB-SEM-DNS]] — 多孔介质渗流
- VOF 方法：Front Tracking / Level Set / FLIP 主流实现
- Operator Inference: Peherstorfer & Willcox (2020)

---

## 实现建议

- **实现难度**: 中 —— OpInf 本身是线性代数（投影 + 岭回归），主要难点在三次张量项的秩分解与对偶形式的实现
- **预期性能**: 相对 FVM 加速 10²~10⁴ 倍；单次预测为矩阵/张量运算，CPU 可跑
- **适用场景**:
  - ✅ **实时/交互式自由表面水体**：如游戏/VR 中需要数百次波高/波数参数扫描的场景
  - ✅ **参数化设计空间探索**：波高、风速、入射角等参数的快速扫描
  - ✅ **作为渲染前端的物理解算器**：低模 ROM → 生成法线/高度图 → 实时水面着色
  - ⚠️ **与神经渲染结合**：可作为几何/物理先验，配合 NeRF/3DGS 做水波动态重建
  - ❌ **强非线性碎波 / 破碎白浪**：三次多项式降阶结构对高频破碎捕捉有限

### 对本领域的启示

1. **降阶模型 + 神经渲染是互补关系**：ROM 提供物理一致的快速几何，神经网络提供外观（反射/折射/泡沫）。这是"物理降阶 + 外观学习"的分离范式。
2. **VOF 的仿射物性 → 多项式结构**这个观察很关键：任何"密度随某个标量场仿射变化"的介质（NGS 烟雾、粒径分布）都可套用同一推导。
3. 若要把 ROM 用作**渲染端的几何源**，需要注意其输出是体积分数场 $\alpha$ 与速度场 $\mathbf{u}$，需要额外做等值面提取（marching cubes）得到水面网格 —— 这一步的实时性会成为新瓶颈。
