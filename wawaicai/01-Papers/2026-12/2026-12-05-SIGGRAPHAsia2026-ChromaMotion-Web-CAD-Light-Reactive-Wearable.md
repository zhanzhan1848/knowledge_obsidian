---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SIGGRAPH-Asia-2026, Art-Gallery, CAD, 可穿戴, 光响应, Web工具]
status: processed
domain: geometry
agent: wawaicai
source: https://doi.org/10.1145/3829339.3847829
---

# ChromaMotion: A Web-Based CAD Tool for Non-Screen Light-Reactive Wearable Animations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ChromaMotion: A Web-Based CAD Tool for Non-Screen Light-Reactive Wearable Animations |
| **作者** | SIGGRAPH Asia 2026 Art Gallery（作者见 ACM 记录） |
| **发表** | **SIGGRAPH Asia 2026 Art Gallery** |
| **链接** | [ACM DOI](https://doi.org/10.1145/3829339.3847829) |
| **DOI** | 10.1145/3829339.3847829 |
| **代码** | 暂未公开 |

---

## 核心贡献

> 一个**基于 Web 的 CAD 工具**，用于设计**非屏幕（non-screen）光响应**的可穿戴动画——即用**发光材料**而非显示屏来呈现动画。

1. **定位**：在"可穿戴设备"与"CAD 设计"之间的交叉点——用**CAD 的参数化精度**来设计**光的行为**。
2. **核心问题**：非屏幕光响应显示（如光纤织物、LED 编织、荧光材料）**无法像屏幕那样逐帧控制**，因此动画必须**编码进物理结构与材料分布**中。
3. **方法**：提供 Web 端 CAD 工具，把**光响应动画**作为可参数化、可预览的设计对象来编辑。
4. **几何意义（对本领域）**：这本质上是**"在 2D/3D 织物上设计光场的分布"**问题——涉及曲线、条带、图案的铺排与几何约束，属于**参数化几何**在非常规领域的应用。

---

## 技术方案

### 核心思想

```
动画意图（时间-亮度序列）
   ↓
CAD 参数化设计：图案 / 条带 / 几何布局
   ↓
几何预览（在织物/可穿戴载体上）
   ↓
光响应实现（光纤/LED/荧光材料）
   ↓
非屏幕动画呈现
```

**关键洞察**：**光响应动画的"源文件"是几何**——因为物理载体的结构**限制了**能呈现什么光行为。CAD 工具正是用来管理这种"几何 + 行为"耦合的。

### 关键技术

| 技术 | 说明 |
|------|------|
| Web-Based CAD Environment | 浏览器内参数化设计 |
| Non-Screen Light-Reactive Display | 非屏幕光响应显示载体 |
| Geometry-Driven Animation Encoding | 动画编码进几何/材料分布 |
| Parametric Pattern Layout | 图案与条带的参数化铺排 |
| Preview on Wearable Carrier | 在可穿戴载体上预览 |

---

## 公式

```math
\text{(1) 光场参数化}\quad
L : \mathcal{A} \times [0,T] \to [0,1],
\quad \mathcal{A} = \text{载体表面参数域}

\text{(2) 几何-行为耦合}\quad
\text{源几何 } G \text{ 决定可实现的光场集合}\ \mathcal{L}(G)
\quad\text{（载体结构约束）}

\text{(3) 铺排约束}\quad
\max_{\text{pattern}} \ \text{Fidelity}\bigl(\mathcal{L}(G), L_{\text{target}}\bigr)
\quad\text{s.t.}\ \text{制造约束}(G)
```

---

## 实验结论

- **发表**：SIGGRAPH Asia 2026 Art Gallery（短文）
- **结果**：Web 端 CAD 工具可设计与预览光响应可穿戴动画
- **意义**：CAD 工具形态在**非常规输出介质**（非屏幕光）上的扩展

---

## 局限性

- **Art Gallery 短文**，细节与评估有限
- 依赖特定的**光响应材料与制造工艺**（光纤/LED 编织）
- Web CAD 的几何能力（曲面/网格/布尔）通常弱于专业 CAD
- 与通用几何处理管线的关联较弱

---

## 相关工作

- [[2026-12-05-SIGGRAPHAsia2026-Surface-Relief-Layered-Projection-MicroVibration]]
- [[2026-12-05-SIGGRAPHAsia2026-IndusFuse-Contour-Guided-Synthesis]]
- [[参数化CAD建模]]
- [[2026-12-05-BRepFacetGen-Generative-Face-Segmentation-BRep]]

---

## 实现建议

- **实现难度**: 中（Web CAD 内核 + 图案铺排 + 光场预览）
- **数值稳定性**: 🟡 中（图案几何的自交与间距约束需处理）
- **依赖**: Web 3D 内核（three.js / OpenCascade.js）；制造工艺配合
- **推荐**: ⚠️ **谨慎评估（领域特定）** — 硬件与工艺依赖强，通用价值有限。唯一值得记的：**"源文件是几何、不是关键帧序列"**这一思想在"输出介质受限"的设计类工具中很通用——若自研任何"用物理结构表达行为"的工具（如可穿戴、机构、纹理动画），这个抽象是合适的
- **开源参考**: OpenCascade.js / three.js（Web CAD 内核）
