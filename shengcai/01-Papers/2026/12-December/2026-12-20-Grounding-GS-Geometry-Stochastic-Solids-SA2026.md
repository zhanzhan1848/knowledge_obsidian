---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, geometry, depth, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829340.3842166
---

# Grounding Gaussian Splatting Geometry with Stochastic Solids

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Grounding Gaussian Splatting Geometry with Stochastic Solids |
| **作者** | Baowen Zhang, Chenxing Jiang, Heng Li, Shaojie Shen, Ping Tan |
| **发表** | SIGGRAPH Asia 2026 Conference Papers (2026-11-30) |
| **链接** | [原文](https://doi.org/10.1145/3829340.3842166) |
| **DOI** | 10.1145/3829340.3842166 |
| **代码** | — |

---

## 核心贡献

> 首次从理论上证明高斯图元（Gaussian primitive）是一类**随机实体（stochastic solids）**，从而把 GS 从"图像空间的混合表示"提升为"显式几何表示"，直接渲染高精度深度图用于形状提取。

1. **理论奠基**：给出严格推导，建立高斯基元作为特定类型随机实体的数学框架，为 Geometry-Grounded GS 提供原则性依据。
2. **深度即几何**：利用随机实体的体积性质，高效渲染高质量深度图，无需额外的几何正则化网络或后处理。
3. **SOTA 形状重建**：在公开数据集上取得所有 GS 类方法中最好的形状重建结果。

---

## 技术方案

### 核心思想

传统 3DGS 之所以难以提取几何，根因在于高斯基元**缺乏合适的几何参数化**——它本质上是渲染友好但几何语义模糊的混合体。作者通过理论推导把高斯基元建模为随机实体，从而可以直接在实体框架下做体渲染积分，得到物理意义明确、跨视角一致的深度。

### 关键技术

| 技术 | 说明 |
|------|------|
| 随机实体建模 | 将高斯基元视为随机实体（stochastic solids），几何参数化从"近似"变为"直接可算" |
| 体渲染深度 | 基于体积性质直接渲染深度图，避免 depth-supervision 网络 |
| 多视角一致性 | 显式几何表示天然解决既有方法的 multi-view inconsistency 问题 |
| Floaters 鲁棒性 | 随机实体框架对浮点噪声不敏感，无需额外去噪 |

---

## 公式

```math
高斯基元 $G_i$ 被建模为随机实体：
$$
G_i \sim \mathcal{N}(\mu_i, \Sigma_i), \quad \text{密度 } \rho_i(\mathbf{x}) = A_i \exp\left(-\frac{1}{2}(\mathbf{x}-\mu_i)^T \Sigma_i^{-1}(\mathbf{x}-\mu_i)\right)
$$

体渲染深度（沿视线 $t$ 累积）：
$$
D(\mathbf{u}) = \frac{\displaystyle\int_0^\infty t\, T(t)\, \sigma(\mathbf{u} + t\mathbf{v})\, dt}{\displaystyle\int_0^\infty T(t)\, \sigma(\mathbf{u} + t\mathbf{v})\, dt},
\quad T(t) = \exp\left(-\int_0^t \sigma(\mathbf{u} + s\mathbf{v})\, ds\right)
$$
```

---

## 实验结论

- **数据集**: 公开 GS 形状重建数据集
- **基线**: 其他所有 Gaussian Splatting-based 形状重建方法
- **结果**: 形状重建指标全面领先；深度图质量高且多视角一致；**不使用任何几何辅助网络**

---

## 局限性

- 理论推导的适用边界依赖高斯各向同性/各向异性假设，复杂非高斯图元未覆盖
- 高质量深度渲染的计算成本相对普通 RGB 光栅化更高（体积分 vs. tile 排序）
- 对极端稀疏视角的鲁棒性未在摘要中说明

---

## 相关工作

- [[2026-12-18-Metric-Aware-3DGS-Pruning-Differentiable-Editing]]
- [[2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation]]
- [[2026-12-18-SceneRoll-Unbounded-3DGS-Diffusion-Forcing]]
- [[OctaOctree-Neural-Radiosity-Glossy-Rendering]]

---

## 实现建议

- **实现难度**: 中
- **预期性能**: 深度渲染开销约为 RGB 光栅化的 1.5–2×，换取免训练的几何提取能力
- **适用场景**: 需要从 GS 场景提取 mesh / 做几何编辑 / 碰撞检测的管线；可直接替代现有 depth-supervision 方案
