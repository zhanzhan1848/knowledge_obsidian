---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SIGGRAPH-Asia-2026, Conference-Papers, 工业设计, 轮廓引导, 几何融合, 创意设计]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829340.3842335
---

# IndusFuse: Contour-Guided Creative Synthesis for Industrial Design

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | IndusFuse: Contour-Guided Creative Synthesis for Industrial Design |
| **作者** | SIGGRAPH Asia 2026 Conference Papers（作者见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829340.3842335) |
| **DOI** | 10.1145/3829340.3842335 |
| **代码** | 暂未公开 |

---

## 核心贡献

> **轮廓（contour）引导**的工业设计创意合成：把"轮廓"作为跨设计变体的**核心结构不变量**，在此基础上做融合与生成。

1. **问题域**：工业设计需要在**保持产品可识别性**的前提下产出多样化的设计变体。
2. **核心概念**：**轮廓**——从正交视图（正视图/侧视图/俯视图）提取的**外边界线**——是跨设计变体的**结构不变量**：
   - 它比完整三维几何**更鲁棒**（对微小结构差异不敏感）；
   - 它比语义标签**更具体**（携带精确形状信息）；
   - 它天然**与 CAD 工作流兼容**（工程图的核心内容）。
3. **方法**：以轮廓为**引导条件**，在多个设计之间做**融合（fuse）**，并生成保持轮廓一致性的新设计。
4. **场景价值**：与 12-05 的 [[2026-12-05-ABRA-CAD-Construction-Program-Recovery]]（从工程图三视图雕刻 CAD 程序）形成互补——**轮廓既是"生成"的条件，也是"逆向"的入口**。

---

## 技术方案

### 核心思想

```
多个工业设计的正交视图
   ↓
轮廓提取（外边界线，2D 曲线/多段线）
   ↓
轮廓作为结构不变量 + 创意引导条件
   ↓
融合（fuse）多个设计的轮廓信息
   ↓
生成新设计（保持轮廓一致性）
```

**关键洞察**：**轮廓是"几何信息"与"设计意图"的交界面**——它足够具体（可逆向为 CAD），又足够鲁棒（可跨变体共享）。这条思路把"创意生成"从 3D 空间拉到了 2D 参数空间，使融合与编辑都变得可操作。

### 关键技术

| 技术 | 说明 |
|------|------|
| Contour Extraction | 从正交视图提取外边界轮廓 |
| Contour as Structural Invariant | 轮廓作为跨变体共享的不变量 |
| Contour-Guided Fusion | 多个设计的轮廓信息融合 |
| Contour-Consistent Generation | 生成保持轮廓一致性的新设计 |
| Design-Engineering Compatibility | 与工程图/CAD 工作流兼容 |

---

## 公式

```math
\text{(1) 轮廓提取}\quad
C = \bigcup_{v \in \{\text{front, side, top}\}}
\partial\bigl(\mathrm{Silhouette}(v)\bigr)
\subset \mathbb{R}^2

\text{(2) 轮廓一致性约束}\quad
\mathcal{L}_{\text{contour}} = \sum_{v}\ d_{\text{Hausdorff}}\bigl(\hat{C}_v,\, C_v\bigr)

\text{(3) 融合}\quad
C_{\text{fused}} = \mathcal{F}(C_1, C_2, \ldots, C_n)
\quad\text{（在 2D 轮廓空间，而非 3D 几何空间）}
```

---

## 实验结论

- **发表**：SIGGRAPH Asia 2026 Conference Papers
- **结果**：轮廓引导的工业设计创意合成（具体指标需查原文）
- **意义**：把"设计变体生成"从黑盒 3D 生成转为**可解释、可编辑的 2D 轮廓空间操作**

---

## 局限性

- 轮廓信息**丢失全部深度与内部结构** ⇒ 生成结果的 3D 一致性依赖后端模型
- 依赖高质量的**正交视图**输入（渲染或拍摄）
- 轮廓提取对遮挡、材质与光照敏感
- 局限于有明确"轮廓"的工业产品类（不适合有机形态）

---

## 相关工作

- [[2026-12-05-ABRA-CAD-Construction-Program-Recovery]]
- [[2026-12-05-SIGGRAPHAsia2026-IndusFuse-Contour-Guided-Synthesis]]
- [[参数化CAD建模]]
- [[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]]

---

## 实现建议

- **实现难度**: 中高（轮廓提取 + 2D 融合算法 + 3D 生成后端）
- **数值稳定性**: 🟡 中（轮廓提取对图像噪声敏感；建议做多视角投票与曲线平滑）
- **依赖**: 轮廓提取（OpenCV / 深度边缘检测）；生成后端（扩散模型 / CAD 内核）
- **推荐**: ✅ **推荐采纳（方法论启发明确）** — **"轮廓作为结构不变量"** 是一个很聪明的降维选择，对自研有两点直接价值：
  1. **在 2D 轮廓空间做融合/编辑，比在 3D 网格空间做更可控、更可解释**——这对"设计变体管理"类功能（给用户几个可微调的设计选项）是更实用的架构；
  2. **轮廓可直接对接 CAD/工程图** —— 与 ABRA-CAD 的"从三视图雕刻程序"互补，形成**正向（轮廓→设计）与逆向（设计→轮廓→程序）**的闭环
- **开源参考**: OpenCV（轮廓提取）；libigl `igl::boundary_loop`
