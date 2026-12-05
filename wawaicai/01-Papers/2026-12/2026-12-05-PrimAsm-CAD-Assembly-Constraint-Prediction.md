---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, CAD, B-Rep, 装配约束, 几何约束预测, 基准数据集]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03120
---

# PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PrimAsm: A Benchmark and Learning Framework for Primitive Geometric Constraint Prediction in CAD Assembly |
| **作者** | Zhen Xia, Shuai Zhao, Chenyang Du, Lin Luo, Zhaorui Xiang, Ziyue Zhu, Yuli Chen |
| **发表** | arXiv cs.CV / cs.AI 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.03120) |
| **DOI** | arXiv:2612.03120 |
| **代码** | 摘要未给出项目页 |

---

## 核心贡献

> 提出**原始几何约束预测**这一新任务，并构建大规模基准 **PrimAsm**（88.4 万 CAD 零件 + 180 万原生设计约束）。

1. **任务定义（核心创新）**：参数化 CAD 中，装配意图通过**原始几何约束**表达——如 B-Rep 实体之间的**重合（coincident）**、**同心（concentric）**关系。
2. **现有方法的错位**：已有学习式装配方法只预测**全局零件位姿**或**关节/mate 标签**，而**不是几何约束求解器实际消费的那类"具体 B-Rep 实体之间的原始关系"**。
3. **结构化任务定义**：输入两个处于各自局部坐标系的 B-Rep 零件（**不提供装配相对位姿**），输出一组带类型的**跨零件面-面对约束**及关联的对齐属性。
4. **GeCoNet**：拓扑感知 B-Rep 编码器 + 学习式**类型无关 Top-K 面提案** + 类型感知关系解码器。

---

## 技术方案

### 核心思想

```
两个 B-Rep 零件（各自局部坐标系，无相对位姿）
   ↓
Topology-Aware B-Rep Encoder  →  实体级特征（面/边/顶点）
   ↓
Learned Type-Agnostic Top-K Face Proposal  →  候选面-面对
   ↓
Type-Aware Relational Decoder
   ↓
{ (面_i, 面_j, 约束类型, 对齐属性) }
```

**关键洞察**：约束求解器需要的是**面-面级**的原始关系，而不是零件级标签。把这层"细化"显式做成任务，才能对接真实 CAD 内核。

### 关键技术

| 技术 | 说明 |
|------|------|
| Primitive Geometric Constraint Prediction | 新任务：局部坐标 → 跨零件面级约束集 |
| Topology-Aware B-Rep Encoder | 显式编码 B-Rep 拓扑（面-边-顶点邻接） |
| Type-Agnostic Top-K Face Proposal | **先候选后分类**：跨 7 种约束类型共享候选面提案 |
| Type-Aware Relational Decoder | 给定候选对后判别类型与对齐属性 |
| CoverAcc 指标 | 覆盖准确率（比单对准确率更贴合求解器需求） |

---

## 公式

```math
\text{(1) 约束集预测}\quad
\hat{\mathcal{C}} = \{(\hat f_i^{A}, \hat f_j^{B}, \hat t, \hat a)\}_{k=1}^{K}
\quad
\begin{cases}
\hat f^{A} \in \mathcal{F}(A),\; \hat f^{B} \in \mathcal{F}(B)\\
\hat t \in \{\text{coincident, concentric, ...}\}\\
\hat a = \text{对齐属性}
\end{cases}

\text{(2) Top-K 提案}\quad
S_{ij} = \langle z_i^{A}, z_j^{B} \rangle,\qquad
\text{Top-}K = \arg\max_{(i,j)} S_{ij}

\text{(3) 旋转鲁棒性}\quad
\text{Invariance:}\quad
\hat{\mathcal{C}}(R_A A, R_B B) = \hat{\mathcal{C}}(A,B)\quad \forall R_A,R_B\in SO(3)
```

---

## 实验结论

- **基准规模**：884K CAD 零件实例（导出为 STEP）+ **1.8M** 原生设计者撰写的跨零件约束，覆盖 **7 种原始约束类型**
- **模型**：GeCoNet + AAGNet 达到 **73.02% recall** / **54.48% CoverAcc**
- **鲁棒性**：推理时对输入零件的**独立旋转几乎不敏感**，额外随机平移下仅轻微退化，**无需重训或微调**
- **意义**：旋转不变性来自"在各自局部坐标系中推理"的任务设计，而非数据增强

---

## 局限性

- 仅覆盖 CAD **装配**场景（跨零件约束），未涵盖零件内特征约束
- 7 种约束类型是常见子集，真实 CAD 中还有配合面偏置、表达式引用等更复杂约束
- 需要 88.4 万零件规模的预训练数据，复现成本高
- recall 73% 仍不足直接喂给严格 CAD 求解器

---

## 相关工作

- [[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]]
- [[B-Rep]]
- [[CAD装配]]
- [[2026-12-05-ABRA-CAD-Construction-Program-Recovery]]
- [[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]]

---

## 实现建议

- **实现难度**: 中高（拓扑感知 B-Rep 编码器 + 两阶段提案/解码）
- **数值稳定性**: 🟢 良好（离散分类任务，无迭代优化；旋转不变性为结构性质）
- **依赖**: 需 STEP/B-Rep 解析（OCCT / pythonocc）；可参考 AAGNet 作为关系编码基线
- **推荐**: ✅ **推荐采纳（任务定义层面）** — 若自研 CAD 装配或"网格部件对齐"模块，把目标从"全局位姿"细化为**"实体对级关系 + 对齐属性"**，可直接对接真实约束求解器；同时"先类型无关提案、后类型感知解码"是高效的两阶段范式
- **开源参考**: OCCT `STEPControl_Reader` / `TopoDS_Face`；AAGNet（关系图网络）
