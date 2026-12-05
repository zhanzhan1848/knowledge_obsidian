---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, B-Rep, CAD, 面片分割, 生成模型, 拓扑重建, ECCV]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03899
---

# BRepFacetGen: Reverse Engineering B-Reps By Generative Face Segmentation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | BRepFacetGen: Reverse Engineering B-Reps By Generative Face Segmentation |
| **作者** | Ka-Hei Hui, Vikas Thamizharasan, Pradeep Kumar Jayaraman, Xiang Xu |
| **发表** | arXiv cs.CV / cs.AI 2026-12-02（**ECCV**） |
| **链接** | [原文](https://arxiv.org/abs/2612.03899) |
| **DOI** | arXiv:2612.03899 |
| **代码** | 摘要未给出项目页 |

---

## 核心贡献

> 把 **CAD 结构推断从"确定性分割+拟合"改写为"潜变量生成问题"**，显式建模 CAD 面片分解的**多解性**。

1. **问题重构**：现有重建管线把 B-Rep 恢复当作对离散采样点的**确定性分割与拟合**，但 CAD 式面片分解本身存在**固有歧义**（同一几何有多种合法面片划分）⇒ 拓扑恢复不稳定。
2. **潜变量框架**：以表示连续曲面的几何为条件，把结构推断形式化为**潜变量问题**；表示 = 预训练几何 latent set + 几何条件化的 label latent space。
3. **多解建模**：label latent space 显式建模**多个合理的稠密面片分割**，天然处理**置换歧义（permutation ambiguity）**与**结构非唯一性**。
4. **联合解码**：输出 faceted mesh，每个 segment 对应一个 B-Rep face，再经**曲面拟合 + 拓扑重建**得到 B-Rep。

---

## 技术方案

### 核心思想

```
输入几何（点云 / 图像 / 隐式场）
   ↓
Pretrained Geometry Latent Set  ──────┐
   ↓                                 │ (几何条件化)
Geometry-Conditioned Label Latent Space │
   ↓                                 │
Label Latent Sampling (采样多个解) ←──┘
   ↓
Joint Decoding → Faceted Mesh
   ↓
Surface Fitting + Topology Reconstruction
   ↓
B-Rep (可编辑参数化曲面 + 精确拓扑)
```

**关键洞察**：面片分解不是"从点云里切出边界"，而是"从一组候选分解中选一个"。用 label latent 的**采样**代替**回归**，才能覆盖多解。

### 关键技术

| 技术 | 说明 |
|------|------|
| Geometry Latent Set | 预训练几何编码器输出，作为面片分割的形状条件 |
| Geometry-Conditioned Label Latent Space | 以几何为条件的标签潜空间，承载**多个**稠密分割解 |
| Permutation Ambiguity Handling | 面片标签本身无序 ⇒ 用潜空间避免标签顺序学习 |
| Joint Decoding | 几何与标签联合解码，避免两阶段误差累积 |
| Surface Fitting + Topology Reconstruction | 从 faceted mesh 恢复 B-Rep 面的参数化曲面与拓扑 |

---

## 公式

```math
\text{(1) 几何条件}\quad
Z_g = E_g(X), \qquad X \in \mathbb{R}^{n\times 3}

\text{(2) 多解面片分布}\quad
p(F \mid Z_g) = \int p(F \mid Z_g, z)\,p(z)\,dz,
\qquad z \sim p_\theta(z \mid Z_g)

\text{(3) 联合解码}\quad
(\hat{F}, \hat{V}) = D_\psi(Z_g, z),\qquad z\sim p_\theta(\cdot\mid Z_g)

\text{(4) B-Rep 恢复}\quad
\mathcal{B} = \mathrm{Fit}\bigl(\text{TopoReconstruct}(\hat{F}, \hat{V})\bigr)
```

---

## 实验结论

- **任务**：B-Rep 面片分割 + 下游 B-Rep 恢复
- **输入变体**：image-conditioned 与 point-conditioned 两种
- **结果**：面片分割质量提升；**下游 B-Rep 恢复更可靠**（拓扑稳定性是关键指标）
- **意义**：把"结构恢复不稳定"从采样/拟合问题转为**生成建模问题**

---

## 局限性

- 依赖预训练几何表征的质量，对未见 CAD 类别泛化性需查原文
- 面片拟合阶段仍依赖 CAD 内核（曲面拟合是经典 CAD 问题），未端到端
- Label latent 的采样策略与效率（需多次采样才能覆盖多解）需验证
- ECCV 论文，代码开源情况未在摘要中说明

---

## 相关工作

- [[2026-12-04-TopoRefine-Geometry-Guided-Topology-Refinement]]
- [[B-Rep]]
- [[CAD参数化建模]]
- [[2026-12-05-PrimAsm-CAD-Assembly-Constraint-Prediction]]
- [[2026-12-05-VoxelAtlas-Parametric-Surface-Reconstruction]]

---

## 实现建议

- **实现难度**: 高（需几何编码器 + 标签潜空间 + 联合解码器 + CAD 曲面拟合内核）
- **数值稳定性**: 🟡 中（采样多解本身增加方差；曲面拟合依赖 CAD 内核容差）
- **依赖**: PyTorch；CAD 内核（OpenCascade / OCCT）做曲面拟合与拓扑重建
- **推荐**: ✅ **推荐采纳（方法论）** — "拓扑恢复 = 多解生成"这一范式可直接迁移到自研的**网格分块/部件分割**模块：不要用回归硬预测边界，改用潜空间采样 + 一致性投票
- **开源参考**: OCC `BRepBuilderAPI_Sewing` / `BRepPrimAPI` 做面拟合；libigl `read_triangle_mesh` + 自研 seg 评估
