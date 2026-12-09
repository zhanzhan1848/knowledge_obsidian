---
type: paper
title: "OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction"
doi: "10.1145/3829340.3842256"
arxiv_id: "2605.15369"
published: 2026-11-30
authors: [Qi-Jia Huang, Pierre Kraemer, D. Bechmann]
source: SIGGRAPH Asia 2026
container: Proceedings of the SIGGRAPH Asia 2026 Conference Papers
tags: [几何处理, 隐式重建, medial axis, UDF]
status: processed
domain: geometry
agent: wawaicai
---

# OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction

**DOI**: [10.1145/3829340.3842256](https://doi.org/10.1145/3829340.3842256)
**会议**: SIGGRAPH Asia 2026 Conference Papers
**arXiv**: [2605.15369](https://arxiv.org/abs/2605.15369)

## 核心方法
针对无符号距离场（UDF）无法像 SDF 那样区分内外、因而难以用传统等值面提取方法重建网格的问题，本文提出 OffsetAxis 流水线。核心洞察是：UDF 的 0-水平集提取问题可以被重述为提取该 UDF 的 α-offset 体积的 medial axis。作者用 ray casting 采样 α-offset 曲面以避免基于网格的方法带来的偏差，并在 offset 体积内部用高效变体的 Variational Medial Axis Sampling 优化 medial balls。最终通过取 medial ball 簇连通性的对偶（dual）来恢复网格，从而支持开放边界、非流形连接以及类曲线几何。

## 关键技术细节
- 关键重述：0-level set extraction ≡ α-offset volume 的 medial axis extraction，使成熟的 medial-axis 机制可直接处理边界、非流形结点与曲线结构。
- α-offset 曲面通过 ray casting 采样，而非基于网格的方法，以消除网格离散化偏差。
- 在 offset 体积内部采用高效版 Variational Medial Axis Sampling 对 medial balls 做优化。
- 最终网格由 medial ball 簇连通性的对偶得到，保证结构连贯（structurally coherent）。
- 鲁棒性：可处理不完美距离场，包括在噪声输入上训练的 neural UDF、Quasi-Medial Distance Field (Q-MDF)，以及直接在 triangle soup 或点云上计算的距离。

## 几何处理价值
把 UDF 重建从「内外判定」这一困难问题转化为成熟的 medial axis 计算问题，是一条可复用性很强的技术路线。方法对开放/非流形/类曲线拓扑的天然支持，使其成为 UDF 与神经隐式表示下游网格提取的有力工具，输出网格在拓扑一致性上优于既有技术。

---

## 🎯 核心贡献（2026-12-09 深度分析）

> **重新表述 UDF 的零水平集提取问题 = 提取 UDF 的 α-偏移体的中轴（medial axis）** —— 这一形式化转换释放了成熟的中轴机制，天然支持开放边界、非流形结与曲线状几何；最终网格通过对偶化中轴球簇连通性得到。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 问题

**UDF（无符号距离场）**比 SDF 建模能力更广：可表示**开放边界、非流形结构、曲线与曲面混合**的几何。

但从 UDF 提取连贯网格**本质上更难**：经典网格等值面提取不适用，因为它**需要区分形状的内外** —— 而 UDF 恰恰没有这个信息。

### 核心洞察（⭐ 方法论价值很高）

> 「0-水平集提取问题可以被**重新表述**为「提取 UDF 的 **α-偏移体（α-offset volume）的中轴**」。」

这一转换的力量在于：**中轴机制成熟且天然支持边界、非流形结与曲线**。

### 管线

| 步骤 | 机制 |
|------|------|
| **α-偏移面采样** | 用**光线投射（ray casting）**采样 α-偏移面 → **避免网格化方法的偏差** |
| **中轴球优化** | 在偏移体内用 **Variational Medial Axis Sampling 的高效变体**优化中轴球 |
| **对偶化** | 取中轴球簇连通性的**对偶（dual）** → 最终网格 → **结构连贯的重建** |

### 鲁棒性（关键优势）

该方法可处理**不完美距离场**：

- **神经 UDF**（在噪声输入上训练）；
- **准中轴距离场（Q-MDF）**；
- 直接在**三角汤（triangle soup）** 或**点云**上计算的距离。

实验表明其重建**更忠实**且**与底层形状结构对齐更好**。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | α-偏移面 ray casting $O(R^3 \cdot \text{ray})$（体素分辨率 $R$）+ 中轴球优化（变分迭代，$O(I \cdot N_{\text{balls}} \cdot k)$）+ 对偶化 $O(N_{\text{balls}})$ |
| **空间复杂度** | $O(R^3)$ 体素 + $O(N_{\text{balls}})$ |
| **算法复杂度** | 🟡 **中高** —— 需实现中轴计算（变分中轴采样）+ 球簇对偶化 |
| **数值稳定性** | 🟡 **中** —— 中轴计算本质是**退化问题**（中轴处距离场不可微）；变分方法需 careful 处理。射线投射采样避免了网格双线性插值偏差 |
| **依赖项** | libigl / CGAL / 自研；VMLS（变分中轴采样）实现可参考 INRIA 的 `vorpalite` / `medial-axis` 相关库 |

### 为什么值得关注（⭐）

1. **UDF 是被低估的表示**：SDF 无法表达开放边界/非流形/曲线，而**这些恰恰是许多工业与科学场景的真实需求**（管道、电缆、薄片、线条）。本文给出 UDF → 网格的**结构性正确**通路；
2. **「重新表述」是优雅的方法论**：把「难的新问题」映射到「成熟的旧机制」—— 这是几何处理中最高效的解法模式；
3. **鲁棒性极好**：能处理神经 UDF、Q-MDF、点云距离 → **可作为神经隐式表示的网格化后端**（对 [[2026-12-08-Adaptive-Octree-Contouring-AOC]] 这类闭式网格化方法是补充）；
4. 与今日 arXiv 的 [[2026-12-09-Polycube-Segmentation-任意亏格网格]] 同属**拓扑正确性优先**的思路。

### 可行性结论

✅ **推荐实现/评估** —— 中轴机制是**成熟可复用**的（INRIA 有实现可参考），而 UDF→网格的缺口是真实的。建议：

1. 先做**纯 UDF → 网格**的基线实现（不含神经部分）；
2. 再接入**神经 UDF / Q-MDF** 作为网格化后端；
3. 重点验证**非流形与曲线状几何**的处理正确性。

---

## 🔗 相关笔记

- [[中轴变换]]
- [[无符号距离场]]
- [[Marching-Cubes]]
- [[Dual-Contouring]]
- [[2026-12-09-保结构参数化有限元-高阶结构保持]]

---

## 🛠️ 开源参考

- 论文注释：SIGGRAPH Asia 2026 Conference Paper（DOI 10.1145/3829340.3842256）
- 相关实现参考：INRIA 的中轴计算库（`vorpalite` / CGAL 的 `Polygon_mesh_processing` 中轴相关包）
- 相关论文：Sellán et al. 2023（切球结构，本文方法的基础之一）
