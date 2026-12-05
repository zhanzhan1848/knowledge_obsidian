---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, 四维几何, 时间插值, 前馈重建, token空间插值, 动态场景]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03309
---

# Geometry Between Frames: Arbitrary-Time 3D Geometry via Token-Space Interpolation

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Geometry Between Frames: Arbitrary-Time 3D Geometry via Token-Space Interpolation |
| **作者** | Wenxuan Chen, Qiaowei Miao, Yawei Luo |
| **发表** | arXiv cs.CV 2026-12-02（31 页含附录） |
| **链接** | [原文](https://arxiv.org/abs/2612.03309) |
| **DOI** | arXiv:2612.03309 |
| **代码** | 摘要未给出 |

---

## 核心贡献

> **在 token 空间**（而非图像或几何空间）插值，实现**任意时刻**的 3D 几何重建，避免外观导向目标带来的几何失真。

1. **问题**：逐帧重建能恢复**已观测帧**的几何，但准确估计**未观测中间帧**的几何仍然困难。
2. **两条既有路线及其缺陷**：
   - **经由图像合成 / 高斯渲染**估计中间态 ⇒ **外观导向的目标函数不保证中间几何准确**；
   - **显式插值已重建几何** ⇒ **源覆盖有限**（视角与可见性变化下），**中间几何会留下空洞**。
3. **GBF 方法**：预测前馈几何模型的**内部几何 token**，在 **token 空间**做插值。
   - 用**几何引导**重组从已观测帧提取的内部 token；
   - **目标时刻条件化的 Transformer** 聚合重组后的 token，建模**相邻帧内部 token 之间的关系**，推断**中间几何 token**；
   - 这些 token 通过**原几何模型自身的解码管线**解码为**深度图与 3D 点云**，**不需要目标帧的 RGB 观测**。
4. **通用性**：可应用于**多个前馈几何模型**，多数据集 SOTA。

---

## 技术方案

### 核心思想

```
已观测帧 t₁, t₂, ..., tₖ 的前馈几何模型内部 token
   ↓
几何引导的 token 重组（Geometry-guided reorganization）
   ↓
Target-time-conditioned Transformer
   （建模相邻帧 token 关系 + 目标时刻条件）
   ↓
中间帧几何 token
   ↓
原几何模型解码管线（无需目标帧 RGB）
   ↓
深度图 + 3D 点云（任意时刻）
```

**关键洞察**：**token 空间是几何与外观的解耦点**。在前馈几何模型内部 token 里插值，既避免了"图像合成目标不保几何"，也避免了"几何插值在低覆盖处出空洞"——因为 token 是**稠密且带上下文**的。

### 关键技术

| 技术 | 说明 |
|------|------|
| Token-Space Interpolation | 在模型内部 token 空间插值 |
| Geometry-Guided Token Reorganization | 用几何引导重组已观测 token |
| Target-Time-Conditioned Transformer | 目标时刻条件化聚合器 |
| Neighboring-Frame Token Relation Modeling | 建模相邻帧 token 关系 |
| Original Decoder Reuse | 复用原模型解码管线 ⇒ 零额外解码器 |
| No Target-Frame RGB | 不需要目标帧观测 |

---

## 公式

```math
\text{(1) token 重组}\quad
\tilde{Z} = \mathcal{R}\bigl(Z_{t_1},\ldots,Z_{t_k};\ G\bigr)
\quad\text{（}G\text{ 为几何引导）}

\text{(2) 时刻条件化聚合}\quad
\hat{Z}_{\tau} = \mathrm{Transformer}\bigl(\tilde{Z};\ c(\tau)\bigr),
\qquad \tau \in (t_1, t_k)\ \text{ 任意}

\text{(3) 解码}\quad
(D_\tau, P_\tau) = D_{\text{orig}}(\hat{Z}_\tau)
\quad\text{（复用原几何模型解码器，无 RGB 输入）}

\text{(4) 时序一致性}\quad
\hat{Z}_{t_i} \approx Z_{t_i}\ \Rightarrow\ \mathcal{L}_{\text{anchor}}
\quad\text{（观测时刻锚定，抑制漂移）}
```

---

## 实验结论

- **方法**：前馈几何模型内部的 token 空间插值
- **结果**：**SOTA**，跨多个数据集
- **通用性**：可应用于**多个前馈几何模型**（非绑定单一 backbone）
- **输出**：任意中间时刻的深度图与点云

---

## 局限性

- 依赖底层**前馈几何模型**的存在与 token 结构；换模型需重新适配重组逻辑
- 长时间跨度插值（如 1s → 10s）时精度下降
- token 插值假设**时间上的几何变化是平滑的**，对突变（物体出现/消失）不适用
- 未验证对**动态拓扑变化**的处理

---

## 相关工作

- [[动态场景重建]]
- [[2026-12-05-Complete3D-Unified-Reconstruction-Completion]]
- [[2026-12-05-CalibGS-Calibrated-Selective-Geometric-Completion]]
- [[2026-12-05-Anchor4D-Geodesic-Aware-Attention-Mesh-Animation]]

---

## 实现建议

- **实现难度**: 中高（需前馈几何模型的 token 接入 + 重组 + 条件化 Transformer）
- **数值稳定性**: 🟡 中（token 空间的插值稳定性依赖 backbone 表征；建议加观测时刻锚定约束）
- **依赖**: PyTorch；前馈几何模型（VGGT / DUSt3R / π³ 类）
- **推荐**: ✅ **推荐采纳（若自研有动态场景重建）** — 最值得借鉴的是**"插值空间的选择"**：自研的动态重建若当前在**图像/像素空间**做时间插值，应改为在**模型内部几何表征空间**插值——这能同时解决"外观目标不保几何"与"几何插值出空洞"两个问题。这是一个明确的、可立即执行的架构改进点
- **开源参考**: PyTorch；VGGT / DUSt3R 作为可插值的 token 提供者
