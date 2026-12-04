---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 分子可视化, 溶剂排斥面, 实时渲染, 几何构造, 图像空间]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.05543
---

# ISSES: Real-Time Visualization of Solvent-Excluded Surfaces via Image-Space Construction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ISSES: Real-Time Visualization of Solvent-Excluded Surfaces via Image-Space Construction |
| **作者** | Donggang Jia, Martina Rasch, Ivan Viola |
| **发表** | arXiv cs.GR 2026-12-03 |
| **链接** | [原文](https://arxiv.org/abs/2612.05543) |
| **DOI** | arXiv:2612.05543 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 提出 **ISSES（Image-Space Solvent-Excluded Surface）**：只重建可能影响当前视角的 SES 补丁（patch），避免分子动力学回放时每帧全分子重建的巨大开销。

1. **视锥裁剪的补丁选择**：用**范德华深度（van der Waals depth）**界定每条相机光线**首次**击中 SES 的位置，据此选出支撑线段落在该范围内的原子。
2. **正确性证明**：证明该选择**保留所有能形成或裁剪可见补丁的原子**，**包括被遮挡的原子**——这是最关键的正确性保证。
3. **解析补丁构造**：从所选原子的完整三维邻域构造解析补丁（analytical patches），渲染最近的有效交点。
4. **巨大加速**：比各数据集上最快的基线快 **1.55–6.28×**。
5. **内存稳定**：隐藏原子按固定视角增量添加，峰值构造显存保持低位。

---

## 技术方案

### 核心思想

传统 SES 构造：对每个原子，用以该原子为球心、探针半径 r 为半径的球（"滚球"）扫出 SES 补丁（更严格说是**凸球冠面** union 的边界）。分子动力学回放时，每个坐标更新都要对**全分子**重建所有补丁，即使只是近景看一个口袋。

ISSES 的思路：**视角驱动**的按需重建。

```
相机光线 r(t)
   ↓
用范德华深度界定 t 的下界：光线不可能早于 vdW 深度击中 SES
   ↓
得到"可能首次命中"线段 [t_min, t_max]
   ↓
选出支撑线段与该范围重叠的原子集合 A_sel
   （证明：A_sel ⊇ 所有能形成/裁剪可见补丁的原子，含遮挡原子）
   ↓
从 A_sel 原子的完整 3D 邻域构造解析补丁
   ↓
渲染最近有效交点
```

**为什么不能简单地只保留可见原子？** 因为被遮挡的原子也参与裁剪（clip）可见补丁——这是本文证明要处理的微妙之处。

### 关键技术

| 技术 | 说明 |
|------|------|
| van der Waals Depth Bound | 用范德华深度界定首次命中区间 |
| View-driven Patch Selection | 只重建可能可见的补丁 |
| Occlusion-correct Selection | 证明保留遮挡原子（正确性关键） |
| Analytic Patch Construction | 解析补丁（球冠 union）构造 |
| Nearest Valid Intersection | 渲染最近有效交点 |
| Incrementally Bounded Memory | 固定视角下显存稳定 |

---

## 公式

```math
\text{(1) 范德华深度}\quad
d_{\text{vdW}}(o) = \min_{v \in \text{atoms}} \Big( \|o - v\| - r_v \Big),
\qquad r_v = \text{探针半径} + \text{原子半径}

\text{(2) 首次命中下界}\quad
t_{\min} = \inf\{ t : d_{\text{vdW}}\big(o + t \cdot \hat{r}\big) \le 0 \}

\text{(3) 原子选择}\quad
\mathcal{A}_{\text{sel}} = \{\, v : \mathrm{supp}(v) \cap [t_{\min}, t_{\max}] \neq \emptyset \,\}

\text{(4) 解析补丁}\quad
S_v = \partial B(v, R_v),\qquad
R_v = r_{\text{probe}} + r_v^{\text{radius}},\quad
\mathrm{SES} \approx \partial\Big( \bigcup_{v \in \mathcal{A}_{\text{sel}}} B(v, R_v) \Big)
```

---

## 实验结论

- **数据**: 3 条分子动力学轨迹 + 2 个静态结构的代表性视角
- **基线**: 各数据集上最快的 SES 构造基线
- **结果**:
  - **加速 1.55–6.28×**
  - 首次命中深度与覆盖度**紧密匹配 CPU 参考实现**
  - 峰值构造显存低（隐藏原子按固定视角增量添加）
  - 能快速可视化大装配体中变化的分子口袋与通道

---

## 局限性

- 面向**分子 SES**这一特定几何（球面 union），不适用于一般网格
- 探针球并集的解析补丁在**自相交/近接触原子**处需要额外处理
- 仅优化了"构造"阶段，渲染阶段的性能未在摘要中讨论

---

## 相关工作

- [[2026-12-04-CADRoom3D-Single-Image-CAD-Room-Structure]]
- [[2026-12-03-Plant-Reconstruction-Drone-360-Phenotyping]]
- [[Marching-Cubes]]
- [[神经隐式表示]]
- [[分子可视化]]

---

## 实现建议

- **实现难度**: 中（需要分子数据结构 + 解析球面求交）
- **预期性能**: 相对全分子重建 1.55–6.28× 加速，显存稳定
- **适用场景**: **分子动力学回放的可视化**、大分子装配体的口袋/通道分析；也可迁移到"视角驱动的按需几何构造"这一通用模式（如大场景 LOD）
- **对墨鱼丸建议**: "视角驱动的按需几何构造 + 正确性包含被遮挡部分"这一**范式**可迁移到大型 3D 场景的按需网格构造
