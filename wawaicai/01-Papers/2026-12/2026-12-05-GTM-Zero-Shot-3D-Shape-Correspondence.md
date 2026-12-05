---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 形状对应, 零样本, 视频生成先验, 点云, 网格对应]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05610
---

# Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation |
| **作者** | Roy Velich, Gal Yona, Noam Rotstein, Daniel Cremers, Thomas Dagès, Hila Chefer, Ron Kimmel |
| **发表** | arXiv cs.CV 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05610) |
| **DOI** | arXiv:2612.05610 |
| **代码** | 摘要未给出项目页 |

---

## 核心贡献

> **视频生成模型的时空先验可以被"挪用"为零样本 3D 形状对应**——对应关系成为时间连贯性的副产品。

1. **核心洞察**：一个**合理的视觉过渡**必须保持各部件在形变过程中的**身份**，因此**对应关系 = 时间连贯性的副产品**，而非需要单独学习的目标。
2. **零样本框架**：在**粗对齐**的两个形状的多视图渲染之间**生成过渡视频**，在视频中**跟踪**投影后的源点，再把最终像素位置**反投影**回目标几何。
3. **稠密对应聚合**：跨多视图与多生成种子聚合结果。
4. **无额外依赖**：不需要对应关系专用训练，不需要类别专用模板，支持**网格与点云**，**避免中间 3D 重建或形变拟合**。
5. **新基准**：发布 **Objaverse-Animatch**（复杂动画资产基准）。

---

## 技术方案

### 核心思想

```
源形状 A、目标形状 B（粗对齐）
   ↓
生成多视图渲染的"过渡视频" A → B（视频扩散模型）
   ↓
跟踪投影的源点（光流 / 点跟踪器）
   ↓
反投影最终像素位置到目标几何 B
   ↓
跨视图 × 跨生成种子 聚合
   ↓
稠密对应场
```

**关键洞察**：把"几何对应"转成"**视频时序追踪**"——后者是视频模型的原生强项。于是几何任务被借用了一个庞大的预训练先验。

### 关键技术

| 技术 | 说明 |
|------|------|
| Video Transition Generation | 用视频扩散模型生成形状间的合理形变过渡 |
| Point Tracking through Video | 在生成视频中跟踪投影源点 |
| Unprojection to Target Geometry | 像素 → 目标几何反投影 |
| Multi-View × Multi-Seed Aggregation | 用多视图多种子平均抑制随机性 |
| No Intermediate 3D Reconstruction | 绕过 3D 重建与形变拟合 ⇒ 无累计误差 |

---

## 公式

```math
\text{(1) 对应作为时间连贯性副产品}\quad
\text{Corresp}(A,B) = \text{Track}\bigl(\pi(A),\, T(\pi(A),\pi(B))\bigr)
\quad\text{其中 }T\text{ 为生成的过渡}

\text{(2) 反投影}\quad
\hat{v}_B = \pi_B^{-1}\bigl(\pi_B(v_{\text{final}})\bigr)
\quad\text{（像素坐标}\to\text{目标几何点）}

\text{(3) 跨视图聚合}\quad
\mathcal{C} = \frac{1}{|V|\cdot|S|}\sum_{v\in V,\, s\in S} \mathcal{C}_{v,s}
\quad (V:\text{视图}, S:\text{种子})
```

---

## 实验结论

- **基准**：TOPKIDS、DT4D (intra)、SMAL — **匹配或超过 SOTA**
- **点云对比**：FAUST、SCAPE 上**优于可比点云基线**
- **新基准 Objaverse-Animatch**：复杂动画资产上**大幅优于所有评测基线**
- **零样本**：无需对应专用训练、无需类别模板

---

## 局限性

- 依赖**粗对齐**输入，需上游提供初始对齐
- 视频生成模型对"不合理形变"的隐式假设可能与真实几何约束冲突（不保等距/保面片）
- 生成过程**慢**（多视图 × 多种子），不适实时场景
- 无法保证拓扑一致（若 A、B 拓扑不同，对应定义本身有问题）
- 对旋转/对称歧义物体（如人脸）需额外处理

---

## 相关工作

- [[形状对应]]
- [[2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation]]
- [[2026-12-05-Complete3D-Unified-Reconstruction-Completion]]
- [[2026-12-05-ARC3D-Agentic-Scene-Reconstruction]]
- [[2026-12-05-ABRA-CAD-Construction-Program-Recovery]]

---

## 实现建议

- **实现难度**: 中高（需视频生成模型 + 点跟踪器 + 反投影 + 多视图聚合）
- **数值稳定性**: 🟡 中（依赖生成质量；反投影需处理遮挡与自遮挡边界）
- **依赖**: 视频扩散模型（如 Stable Video Diffusion 系）；点跟踪器（如 CoTracker / TAPIR）
- **推荐**: ✅ **推荐做 A/B 验证（方法论价值高）** — "**把几何对应问题转成时序跟踪问题**"是极强的范式迁移思路，可复用到任何"需要跨形状/跨时间建立语义点对应"的场景（如部件追踪、材质迁移、动画绑定）；但对实时性敏感的场景不适用
- **开源参考**: CoTracker / TAPIR（点跟踪）；项目页待查
