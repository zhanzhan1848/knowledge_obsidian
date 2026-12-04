---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 网格处理, 拓扑优化, 网格细化, 原生网格生成, 3D生成]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05606
---

# TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation |
| **作者** | Dongfang Sun, Xianze Fang, Jingnan Gao, Qiyuan Feng, Jiayin Zhu, Yunuo Chen, Jiangjing Lyu, Yichao Yan |
| **发表** | arXiv cs.GR / cs.CV 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05606) |
| **DOI** | arXiv:2612.05606 |
| **代码** | 项目页 https://seven7sun.github.io/TopoRefine/ |

---

## 核心贡献

> 提出几何引导的网格细化框架：在重建连通性**之前**联合优化顶点位置与局部顶点数，纠正原生网格生成器的"局部顶点缺失/错位"缺陷。

1. **问题重构**：指出原生网格生成（explicit vertex + face）的两类典型缺陷——细节缺失与表面裂缝——根因是**局部顶点放置错误或数量不足**，单纯改连通性（topology）无法修复。
2. **联合顶点-数量细化**：先将输入顶点编码到共享的 latent shape 表征中，由该表征预测**局部顶点分配量（local vertex allocation）**，再据此重建顶点坐标，从而把"顶点数"与"顶点位置"耦合在同一几何语境下。
3. **Vertex-to-Face 连通性重建**：在已精化的顶点之上重建面片，把几何修正一致地注入最终网格。

---

## 技术方案

### 核心思想

与"先修面片拓扑、再微调顶点"的两阶段范式相反，TopoRefine 采取**顶点优先**的顺序：

```
输入网格 V (来自任意原生网格生成器)
   ↓
Shared Latent Shape Encoder  →  z ∈ R^d
   ↓                      ↘
Local Vertex Allocation   →  n_v (每局部区域顶点数)
   ↓                      ↘
Coordinate Reconstruction →  V' (精化顶点坐标)
   ↓
Vertex-to-Face Module     →  F (连通性)
   ↓
输出网格 (V', F)
```

**关键洞察**：顶点数与顶点位置必须在**同一 latent 几何语境**中联合预测。若分别预测，局部顶点数的变化会导致坐标系不一致，局部修正与整体形状脱节。

### 关键技术

| 技术 | 说明 |
|------|------|
| Shared Latent Shape Encoding | 把无序顶点集编码为共享形状表征，作为顶点分配与坐标重建的公共条件 |
| Local Vertex Allocation | 预测每个局部区域应分配的顶点数，而非固定网格模板 |
| Vertex-to-Face Module | 从精化顶点重建面片连通性（面片分配/三角化） |
| Geometry-guided Correction | 几何修正先于拓扑重建注入，避免"改拓扑但几何仍错" |

---

## 公式

```math
\text{(1) 顶点数预测}\quad
\hat{n} = f_{\text{alloc}}(z, \mathcal{N}_v),\qquad
z = E_\theta(V),\; \mathcal{N}_v = \text{局部邻域}

\text{(2) 坐标重建}\quad
\hat{V}_v = g_\phi(z, \mathcal{N}_v, \hat{n}_v)
\;\Rightarrow\;
\hat{n}_v \text{ 与 } \hat{V}_v \text{ 共享同一 } z

\text{(3) 连通性重建}\quad
\hat{F} = h_\psi(\hat{V}, \hat{n})
```

---

## 实验结论

- **数据集**: 多来源生成网格（来自领先原生网格生成器的输出）
- **基线**: 直接重网格化 / 顶点重定位 / 拓扑修复类方法
- **结果**: 几何精度（geometric accuracy）与连通性质量（connectivity quality）双双达到 SOTA

---

## 局限性

- 依赖"原生网格生成器"的输出前提，无法直接处理隐式表示（SDF/NeRF 类）
- 顶点分配数量的监督信号来源未在摘要中明示，可能需要训练时的伪标签构造
- 计算开销高于直接修改顶点坐标（多了一次 latent 编码 + 分配预测 + 面片重建）

---

## 相关工作

- [[2026-12-03-Same-Mesh-Fewer-Queries-Dual-Contouring]]
- [[2026-12-03-Learned-Localized-Mesh-Refinement]]
- [[MeshRepair-Autoregressive-Topology-Repair]]
- [[Rattan-Growing-Meshes-Structured-Discrete-Flows]]
- [[原生网格生成]]

---

## 实现建议

- **实现难度**: 中高（需训练一个 latent 编码器 + 顶点分配头 + 面片重建头）
- **预期性能**: 单网格秒级（推理），训练需 GPU
- **适用场景**: 3D 资产生成流水线中的**后处理精修**环节；可作为独立的"网格修复器"叠加在任何原生网格生成器之后
