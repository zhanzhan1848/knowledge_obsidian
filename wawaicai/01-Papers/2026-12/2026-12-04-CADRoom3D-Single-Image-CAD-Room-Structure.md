---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 参数化CAD, 场景重建, 位姿估计, CAD检索, 几何理解, 前馈方法]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.06233
---

# CADRoom3D: One Image, Shared Geometry, Structured Rooms

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CADRoom3D: One Image, Shared Geometry, Structured Rooms |
| **作者** | Can Gümeli, Weihang Li, Luca Collorone, Benjamin Busam |
| **发表** | arXiv cs.CV / cs.GR / cs.LG 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.06233) |
| **DOI** | arXiv:2612.06233 |
| **代码** | 项目页 https://www.cangumeli.com/CADRoom3D/ |

---

## 核心贡献

> 从单张图像**前馈**恢复 CAD 物体与房间结构，核心是**共享的全场景几何特征**同时驱动物体归一化位姿回归、CAD 检索嵌入与平面集提取。

1. **共享场景级几何特征**：一个前馈几何 Transformer 作为图像级骨干，其输出同时服务三个下游头（位姿、CAD 检索、平面）。
2. **物体归一化位姿回归（object-normalized pose regression）**：在场景上下文内回归每个物体的位姿，而非孤立估计。
3. **CAD-free + CAD-conditioned 双假设**：结合无 CAD 与有 CAD 的位姿假设，容忍 CAD 库中不完美的匹配。
4. **检索感知对齐（retrieval-aware alignment）**新 SOTA：ScanNet 上从 21.0% → **35.4%**。
5. **相机视锥平面 AP**：从 50.5% → **69.6%**。
6. **极高效率**：单图 8 个物体 **63 ms**（不含分割）。

---

## 技术方案

### 核心思想

```
单张图像
   ↓
前馈几何 Transformer（图像级骨干，共享特征）
   ↓  z_scene（场景级共享几何特征）
   ├──────────────┬─────────────────┐
   ↓              ↓                 ↓
位姿头        CAD 检索头        平面集头
(归一化位姿)   (检索嵌入)      (平面 + 视锥)
   ↓              ↓                 ↓
CAD-free 假设  CAD-conditioned 假设   平面集合
   └──────→ 融合 ──────→ 紧凑 3D 场景表示
```

**关键设计**：CAD 检索结果**不完美匹配**是常态，因此作者保留 CAD-free 位姿假设并与 CAD-conditioned 假设融合，在几乎不增加成本的前提下获得鲁棒性。

### 关键技术

| 技术 | 说明 |
|------|------|
| Feed-forward Geometry Transformer | 图像级骨干，无需逐场景优化 |
| Scene-wide Shared Geometric Features | 场景级共享特征，跨任务复用 |
| Object-normalized Pose Regression | 在场景语境中回归位姿 |
| CAD Retrieval Embedding | 直接产出 CAD 库检索嵌入 |
| Dual-hypothesis Fusion | CAD-free / CAD-conditioned 位姿融合 |
| Plane Set Extraction | 提取场景平面集合 |

---

## 公式

```math
\text{(1) 共享特征}\quad
z = T_\theta(I) \in \mathbb{R}^{d\times N}

\text{(2) 位姿回归（归一化到物体坐标系）}\quad
(R_i, t_i) = f_{\text{pose}}(z, \mathcal{S}_i),
\quad \mathcal{S}_i = \text{物体 } i \text{ 的图像证据}

\text{(3) 平面与视锥}\quad
\mathcal{P} = g_{\text{plane}}(z),\qquad
\mathrm{AP}_{\text{frustum}} = \frac{1}{|\mathcal{P}|}
\sum_{p\in\mathcal{P}} \mathbb{1}[\text{plane } p \text{ 命中相机视锥}]
```

---

## 实验结论

- **数据集**: ScanNet（+ 零样本泛化测试）
- **指标**: 检索感知对齐准确率、相机视锥平面 AP、运行时间
- **结果**:
  - 检索感知对齐: **21.0% → 35.4%** (+14.4 pts)
  - 视锥平面 AP: **50.5% → 69.6%** (+19.1 pts)
  - 速度: **63 ms** / 8 物体
  - 位姿回归头超越 SOTA 的 CAD-free 与 CAD-conditioned 位姿估计器
  - CAD 对齐泛化良好（zero-shot）

---

## 局限性

- 依赖 CAD 库覆盖度；库外物体只能靠 CAD-free 假设
- 单图深度歧义（尺度、遮挡）本质受限
- 平面集假设房间是平面结构主导的场景，不适合复杂有机场景

---

## 相关工作

- [[2026-12-04-Feature-Mesh-Semantic-Mesh-Reconstruction]]
- [[2026-12-01-VISTA-CAD-Vision-Informed-Structured-Text-to-CAD]]
- [[CADRoom3D]]
- [[参数化CAD]]
- [[场景重建]]

---

## 实现建议

- **实现难度**: 中（需 CAD 模型库 + 前馈 Transformer 训练）
- **预期性能**: 实时（63 ms）
- **适用场景**: **单图室内场景结构化重建**、程序化建模（把真实房间转成可编辑 CAD 资产）、游戏/建筑预制流程的自动建模
- **对墨鱼丸建议**: 若做"图像 → 可编辑 CAD"管线，这篇的**前馈 + 共享特征 + 双假设融合**架构比逐物体优化方案更适合生产环境（63ms 可实时交互）
