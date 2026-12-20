---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, inverse-rendering, subsurface-scattering, translucency, SDF, voronoi, light-transport]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.24039
---

# ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scatter

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ScatterFoam: Relightable 3D Shape Reconstruction of Translucent Objects with Subsurface Scatter |
| **作者** | — (arXiv, cs.CV, 2026-12-15) |
| **发表** | arXiv 2026-12-15 (cs.CV) |
| **链接** | [原文](https://arxiv.org/abs/2612.24039) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.24039 |

---

## 核心贡献

> 用**物理基础**方法重建与重光照**半透明物体**：把物体表示为**自适应质心 Voronoi 剖分（CVT）上的 SDF**，其单元既定义几何、又**离散化物体内部的漫射光扩散**。几何/材质/光照**显式分离**，可在**未见过的点光与环境光**下重光照而**无需重训**。

1. **问题诊断**：半透明外观依赖材质内部的**光散射**——不透明重建会把散射光**误当作形状**（shape-散射混淆）；神经渲染方法则学到外观但**不建模光传输**、得不到准确几何。
2. **统一表示**：自适应 CVT 上的 SDF，**同一组单元**同时是：(a) 几何表面；(b) 体积扩散方程的**有限体积网格（finite-volume mesh）**。
3. **两阶段自洽**：表面成形阶段，**散射光是沿表面单元的辐照度扩散（diffusion）**，图像损失**通过该扩散反向传播**回 SDF；形状恢复后，同一组单元成为体积扩散方程的有限体积网格，**无需任何网络**即可拟合物理材质。
4. **显式分离**：几何、材质、光照分离 → 可在**未见的点光与环境贴图**下重光照，**不需重训**。
5. **精度优势**：恢复的表面精度比"可重光照 GS 融合法"高**数倍（several times more accurate）**，且对**新光照泛化更好**。

---

## 技术方案

### 核心思想

半透明重建的难点在于"外观 = 形状 × 散射"的纠缠。ScatterFoam 的关键在于**用同一套离散单元（CVT 单元）同时承载几何与扩散**——这让散射的梯度可以自然地流回几何，形成闭环。

### 关键技术

| 技术 | 说明 |
|------|------|
| 自适应 CVT + SDF | 单元密度自适应；SDF 定义表面 |
| 表面扩散阶段 | 散射光 = 沿表面单元的辐照度扩散；图像损失经扩散反传 |
| 体积扩散阶段 | 同一单元成为体积扩散方程的有限体积网格 |
| 无网络材质拟合 | 材质参数在扩散方程上**解析拟合**，不引入 MLP |
| 几何/材质/光照解耦 | 支持任意新光源下的重光照 |
| 已知点光假设 | 多视图 + 已知点光位置（简化了光照求解） |

---

## 公式

```math
SDF 在 Voronoi 单元上的定义（质心近似）：
$$
f(\mathbf{x}) \approx \|\mathbf{x} - \mathbf{c}_i\| - r_i, \qquad \mathbf{x} \in \mathcal{V}_i
$$

表面阶段：沿表面单元的辐照度扩散（图像形成模型）：
$$
\mathbf{L}_o(\mathbf{x}_i) = \sum_j K_{ij}\, E_j(\mathbf{x}_j), \qquad
\mathbf{E} = \mathbf{L}_o \quad\text{（散射光在表面上的再辐射）}
$$

体积阶段：体积漫射方程的有限体积离散
$$
\frac{\partial L}{\partial t} = \kappa\,\nabla\cdot\big(D(\kappa)\nabla L\big) - \sigma_a L
$$
在 CVT 单元上做有限体积离散后**直接拟合**材质参数 $\big(\sigma_a,\, D(\kappa)\big)$，无需网络。

损失反传（散射 → 几何）：
$$
\mathcal{L} = \sum_{p}\big\|\hat{I}(p) - I^{gt}(p)\big\|^2,
\qquad \frac{\partial \mathcal{L}}{\partial f} \;\text{经扩散算子的转置（adjoint）传播}
$$
```

---

## 代码片段

```cpp
// CVT 单元上的有限体积扩散离散 + 材质拟合（示意）
struct VoronoiCell { Vec3 centroid; float radius; int neighbors[MAX_NB]; };

// 表面阶段：辐照度沿单元扩散，图像损失反传
void surfaceDiffusion(const VoronoiCell* cells, const Vec3* E,
                      Vec3* dE, bool reverse) {
    // 稀疏邻接扩散算子；reverse=true 时应用其转置以反传梯度
    for (int i = 0; i < nCells; ++i) {
        for (int k = 0; k < cells[i].nnb; ++k) {
            int j = cells[i].neighbors[k];
            float w = kernelWeight(cells[i].centroid, cells[j].centroid);
            if (!reverse) dE[i] += w * (E[j] - E[i]);
            else        dE[j] += w * (E[i] - E[j]);   // 转置
        }
    }
}

// 体积阶段：同一单元作为有限体积网格，直接拟合材质（无网络）
Material fitMaterial(const VoronoiCell* cells, const Observations& obs) {
    // 未知量：sigma_a (各单元), D(kappa) (各单元)
    // 最小二乘 / 梯度下降拟合散射系数与扩散系数
    return solveLeastSquares(cells, obs);
}
```

---

## 实验结论

- **数据集**: 多视图图像 + **已知点光**下的半透明物体
- **基线**: 可重光照 3DGS（融合法）、不透明重建方法、神经渲染方法
- **结果**: 恢复的表面精度比"可重光照 GS 融合"高**数倍**；在**未见过的点光与环境贴图**下重光照，**无需重训**；对**新光照泛化更好**

---

## 局限性

- 依赖**已知点光源位置**（简化假设），环境光未知时难度上升
- 需要多视图采集，采集成本高
- Voronoi 剖分 + 有限体积离散对**高光/镜面分量**处理不足
- 材料模型限于**漫射散射**（单次/多次散射近似），不覆盖次表面多次散射的完整 BSDF
- 计算量随单元数增长，重建速度未在摘要中说明

---

## 相关工作

- [[2026-12-15-ShinySDF-Neural-Surface-Rendering-Anisotropic-Reflectance]]
- [[2026-06-25-Spectral-Subsurface-Scattering-Skin]]
- [[2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination]]
- [[2026-04-15-NDGI_Neural_Dynamic_Global_Illumination]]

---

## 实现建议

- **实现难度**: 高（CVT 生成 + 有限体积扩散求解 + 伴随梯度反传）
- **预期性能**: 重建为离线级（分钟~小时）；重光照实时（材质解析，无网络）
- **适用场景**: **半透明/次表面材质产品的材质与形状联合估计**（玉石、树脂、皮肤、蜡烛、塑料）；博物馆文物的数字化与展示重光照；食品/化妆品外观参数化
