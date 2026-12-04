---
type: paper
created: 2026-12-04
updated: 2026-12-04
tags: [paper, 计算几何, Delaunay三角剖分, 曲面采样, 受限Delaunay, 表面重建, 采样密度]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2612.03191
---

# Improved Sampling Bounds for Restricted Delaunay Triangulations via Sphere Sections

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Improved Sampling Bounds for Restricted Delaunay Triangulations via Sphere Sections |
| **作者** | Marc Khoury |
| **发表** | arXiv cs.CG 2026-12-02 |
| **链接** | [原文](https://arxiv.org/abs/2612.03191) |
| **DOI** | arXiv:2612.03191 |
| **代码** | 暂未公开（纯理论论文） |

---

## 核心贡献

> 将受限 Delaunay（restricted Delaunay）剖分保持曲面同胚性的采样密度界从 Shewchuk 的 **0.3245** 改进到 **0.634**，同时保持相同的假设条件。

1. **同胚性定理的改进**：设 V 是光滑闭曲面 Σ⊂R³ 的有限 ε-采样（密度由局部特征尺寸 local feature size 度量）。证明当 **ε ≤ 0.634** 且 Σ 上无环境 Voronoi 顶点时，受限 Delaunay 剖分与 Σ 同胚。
2. **关键证明技术**：通过曲面上小球的截线（curve cut out by a small sphere centered on the surface）建立方向一致性——证明内接于该曲线的每个三角形，其定向与顶点处及球心处的曲面法向一致。
3. **Voronoi 单元性质**：用独立的径向流（radial-flow）论证证明受限 Voronoi 单元是圆盘，且其切平面投影为星形（star-shaped），条件为 ε ≤ 2/3。
4. **适用范围扩展**：论证适用于 **C^{1,1} 正则性**，并允许**多边形化 Delaunay 面片**（polygonal Delaunay faces）。
5. **显式代数不等式**给出采样常数。

---

## 技术方案

### 核心思想

**受限 Delaunay 三角剖分**是曲面重建与几何建模的核心工具：给定曲面 Σ 上的采样点集 V，取 Voronoi 图与 Σ 的交集得到受限 Voronoi 图，其对偶即受限 Delaunay 三角剖分。

问题：采样多稀疏时该对偶还能正确重建曲面？经典结果（Shewchuk）给出 ε ≤ 0.3245，本文提升到 0.634（近两倍）。

**证明三步走**：
```
(1) 球截曲线定向一致性
    小球 B(p, r) 截曲面 Σ 得曲线 C
    ∀ 三角形 Δ ⊂ C: orient(Δ) 与顶点/球心处法向一致
    → 证明 restricted Voronoi 顶点唯一性 + restricted Voronoi 边连通性

(2) 径向流论证
    ε ≤ 2/3 → 受限 Voronoi 单元为圆盘，切平面投影星形

(3) 交集性质 ⇒ 同胚
    ε ≤ 0.634 时上述所有性质同时成立 ⇒ Homeo(受限Delaunay, Σ)
```

### 关键技术

| 技术 | 说明 |
|------|------|
| Local Feature Size | 局部特征尺寸度量采样密度（曲率自适应） |
| Shewchuk Bound (0.3245) | 前最优界，本文对照组 |
| New Bound (0.634) | 本文改进界，近 2 倍松弛 |
| Sphere Section Orientation | 球截曲线上的三角形定向一致性论证 |
| Radial Flow Argument | 证明受限 Voronoi 单元圆盘性 |
| C^{1,1} Regularity | 覆盖非光滑（分片 C²）曲面 |
| Polygonal Delaunay Faces | 允许退化的多边形面片 |

---

## 公式

```math
\text{(1) 采样密度条件}\quad
\epsilon \le 0.634,\qquad \Sigma \cap \mathrm{Vert}(\mathrm{Vor}(V)) = \emptyset
\;\Longrightarrow\;
\mathrm{Homeo}\big(\mathcal{D}_{\Sigma}(V),\; \Sigma\big)

\text{(2) 球截曲线定向}\quad
\forall\, \triangle \subset C = \Sigma \cap \partial B(p,r):\quad
\mathrm{orient}(\triangle) \;\|\; n_{v_i},\; n_{v_j},\; n_{v_k},\; n_p \;\text{一致}

\text{(3) 单元圆盘性}\quad
\epsilon \le \tfrac{2}{3} \;\Longrightarrow\;
\mathrm{Cell}_{\Sigma}(v) \text{ 为圆盘},\quad
\pi_{\text{tan}}(\mathrm{Cell}_{\Sigma}(v)) \text{ 为星形}
```

---

## 实验结论

- **类型**: 纯理论（无实验）
- **结果**: 采样界 0.3245 → **0.634**；受限 Voronoi 单元圆盘性界 2/3

---

## 局限性

- **理论论文，无实现**：需要读者自行实现证明中的代数不等式
- 同胚性之外**未给出重建误差界**（Hausdorff 距离意义下的逼近精度仍依赖其他结果）
- 假设"Σ 上无环境 Voronoi 顶点"是严格条件，实际数据中可能违反
- "接近退化"的采样分布（各向异性）未讨论

---

## 相关工作

- [[2026-12-04-Simple-Linear-Time-Polygon-Triangulation]]
- [[2026-12-04-Thrackle-CFK-Simplicial-Refinement]]
- [[2026-05-2605.03235-adaptive-delaunay-scaffolding]]
- [[受限Delaunay三角剖分]]
- [[泊松曲面重建]]

---

## 实现建议

- **实现难度**: 中低（理论提升，落地只需调整 ε 阈值）
- **预期性能**: 无运行时开销（仅改采样密度参数）
- **适用场景**: **点云到三角网格重建**中的采样密度放宽 → 更少采样点即可获得正确拓扑的重建网格；也适用于蓝噪声/泊松采样的密度指导
- **对墨鱼丸建议**: 若实现 Poisson 重建或 Screened Poisson，采样密度判据可从 0.3245 放宽到 0.634（需自行验证同胚性假设在目标数据上的成立性）
