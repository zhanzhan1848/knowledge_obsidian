---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 点云质量评估, 去噪, 多维指标, MLLM, 无参考评估]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.01291
---

# Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Beyond a Single Score: No-reference Multi-dimensional Geometric Quality Assessment of Denoised Point Clouds |
| **作者** | Yanke Li, Haoran Xu, Weiqing Li, Zhiyong Su |
| **发表** | arXiv cs.CV 2026-12-01（10 页 5 图） |
| **链接** | [原文](https://arxiv.org/abs/2612.01291) |
| **DOI** | arXiv:2612.01291 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> 主张去噪点云的**几何质量必须沿四个互补维度评估**，而非单一总分——从而能**定位具体几何缺陷**并指导去噪算法设计。

1. **现有方法的局限**：无论全参考（full-reference）还是无参考（no-reference），现有去噪点云几何质量评估**普遍依赖单一总体指标**，无法指出**具体是哪类几何缺陷**，对去噪算法的设计与优化指导有限。
2. **四维质量框架**：
   - **Cleanliness（洁净度）** — 噪声/离群点残留
   - **Structural Fidelity（结构保真）** — 整体形状结构保持
   - **Surface Fidelity（表面保真）** — 局部表面细节
   - **Sampling Regularity（采样规整性）** — 点分布均匀程度
3. **MDG-Set 数据集**：用**多模态大语言模型（MLLM）**构建多维几何质量评估数据集，含四维质量分、汇总总分，以及**几何缺陷的文本理由**。
4. **MDGQA-Net**：无需干净真值即可在四个维度上评估去噪点云质量的网络。
5. **MAMT（MLLM 辅助多模态教师）**：整合 3D 点云 + 2D 投影 + 文本理由，通过**特征蒸馏与分数蒸馏**引导 MDGQA-Net 学习更丰富的几何质量表征。

---

## 技术方案

### 核心思想

```
去噪点云 P
   ↓
MDGQA-Net（多维输出头，无需 clean GT）
   ├─→ cleanliness
   ├─→ structural fidelity
   ├─→ surface fidelity
   └─→ sampling regularity
   ↓
训练信号（MLLM 辅助多模态教师 MAMT）
   3D 点云 + 2D 投影 + 文本理由
   ↓ 特征蒸馏 + 分数蒸馏
```

**关键洞察**：**单一分数掩盖了失败模式**。去噪算法常常在"去噪干净"的同时"抹平了结构"——单一指标看不出来，四维指标能看出来。

### 关键技术

| 技术 | 说明 |
|------|------|
| MDG-Set | MLLM 构建的多维评估数据集（四维分 + 总分 + 文本理由） |
| MDGQA-Net | 多维输出的无参考质量评估网络 |
| MAMT | 多模态教师：点云 + 投影图 + 文本理由 |
| Feature Distillation | 蒸馏教师内部特征（表征层面） |
| Score Distillation | 蒸馏教师打分（输出层面） |
| No-Reference | 不需要干净真值 ⇒ 可用于真实管线自检 |

---

## 公式

```math
\text{(1) 四维质量向量}\quad
\mathbf{q} = \bigl(q_{\text{clean}},\; q_{\text{struct}},\; q_{\text{surf}},\; q_{\text{reg}}\bigr)

\text{(2) 汇总分}\quad
Q = \sum_{k} w_k\, q_k,\qquad \sum_k w_k = 1

\text{(3) 特征蒸馏}\quad
\mathcal{L}_{\text{feat}} = \sum_{\ell}\left\| f_\ell^{\text{student}} - \pi_\ell\!\left(f_\ell^{\text{teacher}}\right) \right\|^2

\text{(4) 分数蒸馏}\quad
\mathcal{L}_{\text{score}} = \sum_k \bigl\| q_k^{\text{student}} - q_k^{\text{teacher}} \bigr\|^2
```

---

## 实验结论

- **数据集 MDG-Set**：四维质量分 + 汇总分 + **文字缺陷理由**
- **模型 MDGQA-Net**：无参考（no-reference）四维评估，无需 clean ground truth
- **教师 MAMT**：3D 点云 + 2D 投影 + 文本理由三模态融合
- **意义**：从"单一分数"走向**可解释的细粒度几何质量评估范式**

---

## 局限性

- 依赖 MLLM 打标 ⇒ 数据集固有继承 MLLM 的偏差
- 2D 投影视角选择会影响教师信号质量
- 四维的定义与权重 $w_k$ 可能带有主观性
- 对"结构保真"和"表面保真"的区分边界在细长/薄片结构上可能模糊

---

## 相关工作

- [[点云去噪]]
- [[点云质量评估]]
- [[2026-12-04-SIGGRAPHAsia2026-Semantic-3D-Mesh-Quality-Assessment]]
- [[2026-12-05-Cone-Based-Local-Morphology-Point-Cloud]]

---

## 实现建议

- **实现难度**: 中（评估网络 + 多模态教师蒸馏；MLLM 标注需 API）
- **数值稳定性**: 🟢 良好（评估任务，无生成迭代）
- **依赖**: MLLM API（标注）；PointNet++ / DGCNN 类点云骨干
- **推荐**: ✅ **推荐采纳（低成本高收益）** — 自研点云去噪算法需要**定位失败模式**而非只看 Chamfer 距离；四维分解（洁净/结构/表面/规整）可直接作为自研去噪管线的**调试仪表盘**。尤其"结构保真 vs 表面保真"的分离，能立刻区分"过平滑"与"欠平滑"两类失败
- **开源参考**: libigl `igl::point_mesh_sq_face_dist`（Chamfer）；GUDHI（参考几何特征）
