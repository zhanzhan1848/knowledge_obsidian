---
title: "GPU Multigrid Preconditioning for Mixed Variational FEM with Frictional Contact"
date: 2026-12-25
tags: [paper, fluid-rendering, fem, multigrid, gpu, preconditioner, frictional-contact, plasticity, mixed-stretch, pde-solver]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2612.25334
arxiv_id: 2612.25334
published: 2026-12-15
venue: arXiv (cs.GR)
---

# GPU Multigrid Preconditioning for Mixed Variational FEM with Frictional Contact

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | GPU Multigrid Preconditioning for Mixed Variational FEM with Frictional Contact |
| **作者** | Sirui Liang, Yunuo Chen, Yin Yang, Chenfanfu Jiang |
| **arXiv ID** | [2612.25334](https://arxiv.org/abs/2612.25334) (v1, 2026-12-15) |
| **分类** | cs.GR |
| **关键词** | 有限元 / 多重网格 / GPU 预条件 / 摩擦接触 / 塑性 |

---

## 核心贡献

> **"当材料变形时，静止状态算出的插值权重会往刚体运动里注入虚假应变——解决它只需复用你已经算过的量。"**
> MixedMG 是一个面向 **Mixed-Stretch FEM + 摩擦接触**的 **GPU 多重网格预条件子**。核心工艺：**在每次牛顿迭代中局部消去 stretch 变量与 Lagrange 乘子，对结果得到的位移系统施加多重网格**。

### 关键设计：插值权重的刚体运动修正

| 问题 | 解法 |
|------|------|
| 材料变形后，**在静止构型算出的插值权重**会引入**虚假应变**到刚体运动中 | ⭐ **复用混合格式中已经可得的单元旋转（element rotations）** 来更新插值权重，**同时保持粗层顶点集固定** |
| 更新后的插值在**当前构型**下重现**无穷小刚体运动** | 该插值用于**粗化弹性项、接触项与摩擦项** |
| 异质固体（heterogeneous solids）问题 | 为预条件子**增广各个刚性区域的刚体模态（rigid modes）**，以刻画**柔性关节处的相对运动** |

> ⭐ 这是一个漂亮的"复用"设计：**旋转信息本来就在混合变分格式里，无需额外计算成本**。

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| MixedMG | GPU 多重网格预条件子 |
| Mixed-Stretch FEM | 混合拉伸有限元格式（stretch 变量 + 位移变量） |
| Local elimination | 每次牛顿迭代局部消去 stretch 变量与 Lagrange 乘子 |
| Rotation-based interpolation update | ⭐ 复用单元旋转更新插值权重，保持粗顶点固定 |
| Infinitesimal rigid motion reproduction | 更新后的插值在当前构型重现无穷小刚体运动 |
| Rigid-mode augmentation | 为刚性区域增广刚体模态，处理异质固体的柔性关节相对运动 |
| Near mesh-independent PCG | PCG 迭代次数几乎与网格无关 |

---

## 实验结论

- **PCG 迭代次数近似与网格无关（nearly mesh-independent）**
- **跨宽范围材料刚度均稳健收敛**
- **相比稀疏直接求解器（sparse direct solver）**：大网格上时间步进**大幅加速**，**且包含初始化成本时优势依然存在**
- **演示场景**：大刚度反差、摩擦自接触、局部塑性变形，**且保留完整有限元离散**

---

## 局限性

1. **面向弹性/接触，不含流体**
2. 需要混合变分格式（不是通用有限元）
3. 摘要未给出具体加速倍数
4. 刚体模态增广需要识别刚性区域——对材料分布不均的场景需额外设定

---

## 相关工作

- [[2026-12-25-Liu-Chen-Wang-Desbrun-Komura-Machine-Learning-Operator-Lexicon-PDE-Solvers]] — 同为求解器基础设施（ML 算子抽象）
- [[2026-12-25-Liao-Li-Constellations-of-Clusters-Coupling-Random-Walks-Monte-Carlo-PDE-Solvers]] — MC 路线降成本
- [[2026-12-25-Lu-He-Guo-Feng-Yuan-Huang-Wang-Jiang-Yang-Realistic-Composite-Fabrics]] — 同组后续工作
- [[2026-12-25-Paik-Su-Kusupati-Kolev-Panozzo-Zorin-Purely-Algebraic-Solver-Locally-Stiff-Linear-Systems]] — SA2026，局部刚性线性系统求解器

---

## 实现建议

- **实现难度**：高（混合变分 FEM + 多重网格 + GPU 实现）
- **预期性能**：PCG 迭代数近似网格无关；相对稀疏直接解法**大幅加速**（含初始化仍占优）
- **适用场景**：
  - ✅ 大规模弹性体/接触仿真（薄膜、软体、可变形物）
  - ✅ 摩擦接触 + 塑性
  - ⚠️ **不直接适用于流体**（流体用 FLIP/PIC/MAC 压力投影，不是 FEM）
- **⭐ 对流体渲染的迁移点**：
  - **"复用格式中已有量来修正预条件子"的思路**是通用的 —— 若自研流体压力求解器，能否复用类似"已有旋转/梯度"的信息来改进预条件？
  - **刚体模态增广**处理**异质性**的思路，对**多相流中的刚性边界/自由滑移边界**有类比
  - 更实际的：**GPU 预条件子工程能力**可迁移到流体求解器的 GPU 化
- **优先级建议**：**低**。作为数值方法基础设施收录；仅当自研 FEM/接触求解器时有参考价值。
