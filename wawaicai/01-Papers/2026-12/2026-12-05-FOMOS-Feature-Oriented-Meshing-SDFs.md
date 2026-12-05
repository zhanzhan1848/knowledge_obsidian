---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, SDF网格化, 特征导向网格, 局部特征尺寸, 中轴骨架, 等值面提取]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2611.17458
---

# FOMOS: Feature-Oriented Meshing of SDFs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FOMOS: Feature-Oriented Meshing of SDFs |
| **作者** | Stefan Ohrhallinger, Amal Dev Parakkat |
| **发表** | arXiv cs.GR 2026-11-12 |
| **链接** | [原文](https://arxiv.org/abs/2611.17458) |
| **DOI** | arXiv:2611.17458 |
| **代码** | 摘要未给出（论文称提供开源实现） |

---

## 核心贡献

> **纯几何**的特征导向 SDF 网格化：用**局部特征尺寸（LFS）**动态调整网格分辨率，秒级完成，且支持 $10k^3$ 的稀疏输入。

1. **问题**：现有 SDF 网格化方法各有缺陷：
   - **Marching Cubes**：产生**稠密、低质量**的三角化；
   - **Neural Dual Contouring**：为求稀疏而**牺牲细节**，且常需**仔细选择用户参数**。
2. **FOMOS 方案**：**纯几何**方法，**单参数**（single-parameter）即可工作，利用**特征尺寸采样（feature sized sampling）**动态调整局部网格分辨率。
3. **LFS 的计算**：通过**采样中轴骨架（medial scaffold）**高效计算**局部特征尺寸**。
4. **LFS 的关键性质**：**不仅考虑曲率**，还考虑**形状厚度（shape thickness）**，并能通过**非局部结构**捕捉**大特征** ⇒ 相比现有方法**省去大量冗余小三角形**。
5. **轻量变体**：面向 **$10k^3$ 的稀疏输入**，据作者所知**除 Marching Cubes 外无现有方法能处理**。
6. **应用价值**：用**子采样的中轴骨架**实现**即时预览（instant previews）**，并能**数量级加速**体素仿真。

---

## 技术方案

### 核心思想

```
SDF（隐式场）
   ↓
采样中轴骨架 (medial scaffold)
   ↓
计算局部特征尺寸 LFS(x)
  （含曲率 + 形状厚度 + 非局部大特征）
   ↓
特征尺寸采样（单参数）
   ↓
自适应分辨率的网格提取
   ↓
输出：特征导向、高质量网格
```

**关键洞察**：**"特征"不只是局部曲率**。真正的特征往往是**非局部的**——如一根细长杆的两端在局部曲率上毫无特别之处，但它们是形状的"端点特征"。LFS 通过中轴骨架捕捉这类非局部结构。

### 关键技术

| 技术 | 说明 |
|------|------|
| Medial Scaffold Sampling | 采样中轴骨架以计算 LFS |
| Local Feature Size (LFS) | 局部特征尺寸，含曲率 + 厚度 |
| Non-Local Feature Capture | 通过中轴捕捉大特征 |
| Feature-Sized Sampling | 依 LFS 自适应采样 |
| Single-Parameter | 单参数（低用户负担） |
| Lightweight Variant | 面向 $10k^3$ 稀疏输入 |

---

## 公式

```math
\text{(1) 局部特征尺寸}\quad
\mathrm{LFS}(x) = \min_{y \in \mathcal{M}} \bigl\| x - y \bigr\|
\quad\text{（到中轴骨架 }\mathcal{M}\text{ 的距离）}
\quad\text{⇒ 捕捉曲率 + 厚度 + 非局部结构}

\text{(2) 自适应采样步长}\quad
h(x) = \lambda \cdot \mathrm{LFS}(x),
\qquad \lambda = \text{唯一用户参数}

\text{(3) 网格质量收益}\quad
\#\text{triangles} \downarrow \quad\text{（去掉冗余小三角形）},
\qquad \text{feature fidelity} \uparrow
```

---

## 实验结论

- **对比对象**：Marching Cubes、Neural Dual Contouring
- **结果**：在**执行时间**、**重建结果精度**、**输出网格的三角形质量**三方面均展示出**各自的优势**（distinct strengths）
- **扩展性**：秒级完成 SDF 网格化
- **轻量变体**：处理 **$10k^3$ 稀疏输入**（据称仅 Marching Cubes 之外的唯一方法）
- **应用**：子采样中轴骨架 ⇒ **即时预览**；**数量级加速**体素仿真

---

## 局限性

- 依赖 **SDF 的质量**（若隐式表示本身有伪影，网格化会放大）
- 中轴骨架计算在复杂/退化的 SDF 上不稳定
- 单参数 $\lambda$ 仍是人工选择（尽管只一个）
- 论文对比为定性与局部指标，全面定量对比需查原文
- cs.GR 且非当期最新批次（11-12），属补漏条目

---

## 相关工作

- [[等值面提取]]
- [[Marching Cubes]]
- [[Dual Contouring]]
- [[中轴变换]]
- [[2026-12-05-SIGGRAPHAsia2026-Adaptive-Rasterization-Compressed-SDF]]

---

## 实现建议

- **实现难度**: 中高（中轴骨架计算 + 自适应采样 + 网格提取；实现细节需查原文）
- **数值稳定性**: 🟡 中（中轴变换对退化/自交 SDF 敏感；建议对骨架做拓扑清理与端点检测）
- **依赖**: CGAL `CGAL::Minkowski_3` / 外壳提取；libigl `igl::winding_number`（可替代精确中轴）；libigl `igl::copy_scalars_type` 等
- **推荐**: ✅ **推荐采纳（对 SDF 管线价值高）** — 若自研管线以 **SDF/隐式场**为核心表示，Marching Cubes 产出的稠密低质量网格几乎是必然的痛点。FOMOS 的**"局部特征尺寸驱动自适应分辨率"**是一个标准的改进步骤，收益明确：网格量下降而特征保真度上升，同时秒级完成。**特别推荐其轻量变体**（$10k^3$ 稀疏输入）用于大场景的交互预览
- **开源参考**: CGAL（3D 凸包/Minkowski）；libigl `igl::winding_number`（内外判定）
