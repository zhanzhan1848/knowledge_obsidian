---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, feature-lines, rasterization, edge-detection, SIGGRAPH-Asia-2026]
status: processed
domain: rendering
agent: shengcai
source: https://doi.org/10.1145/3829333.3847934
---

# Feature Line Rendering from Rasterization States in 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Feature Line Rendering from Rasterization States in 3D Gaussian Splatting |
| **作者** | Weiren Hao, Tomohiko Mukai (Nara Institute of Science and Technology / Osaka Electro-Communication University) |
| **发表** | SIGGRAPH Asia 2026 Posters (2026-12-01) |
| **链接** | [原文](https://doi.org/10.1145/3829333.3847934) |
| **DOI** | 10.1145/3829333.3847934 |
| **代码** | — |

---

## 核心贡献

> 从 **3DGS 光栅化状态（rasterization states）的不连续性**中直接检测**特征线（feature lines）**，**既不对最终 RGB 图像做后处理，也不做 mesh 重建**——特征线渲染与颜色渲染在同一次光栅化中融合完成。

1. **从光栅化状态而非图像取特征**：特征来自高斯图元在 tile 内的**几何/覆盖状态不连续**，而非图像梯度——这使其在**低对比度区域**（轮廓与颜色相近）仍能检出几何特征线。
2. **无后处理**：不依赖 Sobel/DoG 等图像边缘算子，省去单独 pass。
3. **无需 mesh 重建**：避免 3DGS→mesh→特征线的间接路线及其精度损失。
4. **融合渲染**：特征线与颜色在同一管线输出，可直接合成（论文图 1 给出 3DGS RGB / 融合特征线渲染 / 合成结果三联图）。

---

## 技术方案

### 核心思想

经典特征线渲染（feature line rendering，源自 NPR / 物体轮廓线绘制）在 **3DGS 管线中没有现成解法**——因为 3DGS 没有显式网格，也没有传统意义上的法向/深度不连续。

本文的洞察：3DGS 光栅化过程本身携带了**足够的不连续信息**——图元在 tile 内的覆盖边界、深度排序变化、属性突变等。直接读取这些"光栅化状态"即可得到几何轮廓，绕开了图像域检测的局限。

### 关键技术

| 技术 | 说明 |
|------|------|
| 光栅化状态采集 | 在光栅化 kernel 中额外输出状态量（覆盖、深度序、属性） |
| 不连续性检测 | 在状态量上检测不连续 → 定位特征线 |
| 低对比鲁棒 | 因为检测的是几何状态而非图像梯度，轮廓与颜色相近时仍有效 |
| 融合输出 | 特征线与颜色在同一渲染结果中合成 |

---

## 公式

```math
光栅化状态不连续性（以 tile 内图元覆盖与深度序变化为例）：
$$
\Delta(x) = \Big|\, \sum_{g \in \mathcal{T}(x)} \alpha_g \cdot \mathbb{1}\big[\text{depth}_g < \text{depth}_{\text{prev}}\big]
- \sum_{g \in \mathcal{T}(x)} \alpha_g \Big|
$$

特征线判定（结合几何与属性状态突变）：
$$
E(x) = \mathbb{1}\Big[\Delta_{\text{coverage}}(x) > \tau_c \;\;\lor\;\; \Delta_{\text{attr}}(x) > \tau_a\Big]
$$
```

---

## 实验结论

- **数据集**: 3DGS 重建场景（论文图示为多物体场景）
- **基线**: 图像域边缘检测后处理；mesh 重建后特征线
- **结果**: 特征线可从光栅化状态直接获得；与 3DGS RGB 渲染**融合输出**；**无需后处理、无需 mesh 重建**

---

## 局限性

- Poster 篇幅，方法细节与定量指标需查原文
- 依赖光栅化 kernel 的定制，无法直接用于第三方 3DGS 实现
- 特征线语义（crease / silhouette / normal discontinuity）的区分能力未明确
- 对极稀疏视图重建的 3DGS，几何噪声可能造成假特征线

---

## 相关工作

- [[2026-12-18-Real-Time-Neural-Hair-GBuffer-Anti-Aliasing]]
- [[2026-12-20-Grounding-GS-Geometry-Stochastic-Solids-SA2026]]
- [[2026-12-20-Omega-GS-Learned-Directional-Culling]]

---

## 实现建议

- **实现难度**: 中（需改写光栅化 kernel 输出额外状态）
- **预期性能**: 开销小（复用已有光栅化数据）；免去 mesh 重建的巨额成本
- **适用场景**: 3DGS 场景的**风格化/非真实感渲染**（轮廓描边）；产品可视化（CAD 式线框叠加）；XR 中的对象轮廓提示
