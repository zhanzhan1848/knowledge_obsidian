---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SIGGRAPH-Asia-2026, Art-Gallery, 浮雕, 层叠投影, 触觉反馈, 微型振动]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829333.3847881
---

# Surface Relief Representation via High-Speed Layered Projection Synchronized with Circular Micro-Vibration

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Surface Relief Representation via High-Speed Layered Projection Synchronized with Circular Micro-Vibration |
| **作者** | SIGGRAPH Asia 2026 Posters（作者见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Posters** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829333.3847881) |
| **DOI** | 10.1145/3829333.3847881 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 用**高速层叠投影**配合**圆形微振动**，在平面上表示**表面浮雕（surface relief）**——把几何深度转化为**触觉可感知**的视觉-触觉双模态呈现。

1. **问题**：**浮雕**（relief）是三维表面几何的二维表示——深度信息编码在高度图里。传统显示（单张带阴影的图）**无法让手指感知到几何**。
2. **方法核心**：
   - **高速层叠投影**：用投影设备以高速**分层**投射不同高度的信息，模拟**不同的视差/高度**；
   - **圆形微振动（circular micro-vibration）**：通过**表面微振动**提供**触觉线索**，让用户用手指"读"出几何轮廓；
   - 两者**同步（synchronized）**，使视觉层次与触觉反馈在时间上对齐。
3. **意义**：这是本期**少见的"以几何表示为核心、以硬件交互为出口"**的工作——浮雕本身是一个纯粹的几何对象（高度图），而微振动把几何的**高程信息**转成触觉。

---

## 技术方案

### 核心思想

```
三维表面 → 高度图 / 浮雕表示 (relief)
   ↓
分层：按高度量化为若干层
   ↓
高速投影：逐层投射，产生视差深度错觉
   ↕ 同步
圆形微振动：高频圆周振动，振幅/频率编码高度差
   ↓
用户：视觉 + 触觉双通道感知浮雕几何
```

**关键洞察**：**"高度"这一单一标量可以被同时编码进两个通道**——视觉用层投影的空间视差，触觉用振动的幅度/频率。**多模态冗余编码**提升了感知可靠性。

### 关键技术

| 技术 | 说明 |
|------|------|
| Relief / Heightmap Representation | 表面几何的二维高度表示 |
| High-Speed Layered Projection | 高速分层投影产生视差 |
| Circular Micro-Vibration | 圆形微振动提供触觉高程线索 |
| Temporal Synchronization | 视觉层与振动时序对齐 |
| Cross-Modal Height Encoding | 同一标量（高度）双通道编码 |

---

## 公式

```math
\text{(1) 浮雕表示}\quad
h : \Omega \subset \mathbb{R}^2 \to \mathbb{R},
\qquad \text{几何表面 } S = \{(x, h(x)) : x \in \Omega\}

\text{(2) 高度量化分层}\quad
\ell(x) = \Bigl\lfloor \frac{h(x) - h_{\min}}{h_{\max}-h_{\min}}\cdot (L-1) \Bigr\rceil

\text{(3) 振动调制}\quad
\text{位移}(x, t) = A\bigl(\ell(x)\bigr)\,
\begin{bmatrix}\cos(2\pi f t)\\ \sin(2\pi f t)\end{bmatrix},
\qquad A(\ell) \propto \ell
```

---

## 实验结论

- **发表**：SIGGRAPH Asia 2026 Posters（短文）
- **结果**：以层叠投影 + 同步微振动表示表面浮雕（具体感知评估数据需查原文）
- **意义**：**几何表示 → 物理触觉**的完整链路，是本期最"物理"的一篇

---

## 局限性

- **Poster 短文**，实验与用户研究规模有限
- 依赖**专用硬件**（高速投影 + 微振动表面），工程门槛高
- 分辨率与层数受硬件帧率与振动手带宽限制
- 仅适用于可浮雕化的表面（单值高度图），不适用于多值曲面

---

## 相关工作

- [[浮雕表示]]
- [[2026-12-05-SIGGRAPHAsia2026-IndusFuse-Contour-Guided-Synthesis]]
- [[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]]
- [[2026-12-04-SIGGRAPHAsia2026-Semantic-3D-Mesh-Quality-Assessment]]

---

## 实现建议

- **实现难度**: 🔴 高（专用硬件 + 高速同步 + 感知设计）
- **数值稳定性**: 🟢 良好（几何侧是标准高度图提取；难点在硬件同步）
- **依赖**: 高速投影设备（如 DLP）；压电/微型振动执行器
- **推荐**: ⚠️ **谨慎评估（领域特定）** — 硬件依赖强，与常规几何处理管线关联弱。但**几何侧的做法值得记一笔**：**把 3D 表面降维为单值高度图**（浮雕）是一种极端的表示压缩，在需要"快速预览/低带宽传输/触觉输出"的场景有独特价值
- **开源参考**: libigl `igl::signed_distance`（曲面到高度图）
