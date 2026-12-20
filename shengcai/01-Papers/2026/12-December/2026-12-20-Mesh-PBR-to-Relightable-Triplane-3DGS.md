---
type: paper
created: 2026-12-20
updated: 2026-12-20
tags: [paper, rendering, gaussian-splatting, PBR, BRDF, triplane, asset-conversion, compression]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.27441
---

# Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Efficient Conversion of 3D PBR Meshes to a Relightable Triplane-Based 3D Gaussian Splatting Representation for Transmission |
| **作者** | Dae Yeol Lee, Anshul Rai, Birendra Kathariya, Guan-Ming Su (Arizona State University) |
| **发表** | CVPR 2026 Workshops (AIGENS), pp. 9011-9019；arXiv 2026-12-16 |
| **链接** | [原文](https://arxiv.org/abs/2612.27441) |
| **DOI** | — |
| **代码** | — |
| **arXiv ID** | 2612.27441 |

---

## 核心贡献

> 把 **PBR mesh 资产**转换为**可重光照的 triplane-based 3DGS** 表示（携带 albedo / roughness / metallicity 的 BRDF 属性），兼容既有视频传输管线；关键在于提出 **mesh-direct 监督策略**——通过**网格相交光线监督**直接优化 triplane 与 MLP，**免去**昂贵的"多视角 × 多光照渲染再重训"流程。

1. **带 BRDF 属性的可重光照 triplane-3DGS**：在神经高斯上附加 albedo、roughness、metallicity，支持**新视角 + 新环境光**下的物理渲染。
2. **mesh-direct 监督（关键创新）**：直接从**网格几何 + UV 对齐的材质贴图**经**网格相交光线**监督优化 triplane 与 MLP——**绕开**多视角多光照渲染-重训管线。
3. **高保真材质转换**：实验表明能高保真地转换 mesh 材质属性。
4. **更紧凑**：比既有的**直接 mesh→3DGS 转换**方法更紧凑。
5. **统一表示愿景**：为**合成资产**与**真实采集资产**提供共同表示，便于组合与传输。

---

## 技术方案

### 核心思想

传统 mesh→3DGS 转换需要：渲染大量视角 × 多种光照 → 重建 GS。这既昂贵又受限。ScatterFoam 式的思路是"既然有 mesh 和材质贴图，为什么不直接用它们监督？"——用网格相交光线采样作为训练信号，直接优化三平面特征。

### 关键技术

| 技术 | 说明 |
|------|------|
| Triplane 神经高斯 | 3D 属性编码为三平面特征（结构化 2D → 可压缩） |
| BRDF 属性增强 | 神经高斯上挂 albedo / roughness / metallicity |
| Mesh-intersecting ray supervision | 直接从 mesh 几何采样射线，避免渲染-重训 |
| UV 对齐材质监督 | 用原始 UV 材质贴图做监督信号 |
| 可重光照 | 新视角 + 新环境光下的物理渲染 |

---

## 公式

```math
三平面特征提取：
$$
F(\mathbf{x}) = \sum_{i \in \{xy, yz, zx\}} F_i\big(\pi_i(\mathbf{x})\big)
$$

BRDF 增强的神经高斯（可重光照）：
$$
\mathbf{c}(\mathbf{x}, \omega_o, \omega_i) = f_{BRDF}\big(\text{albedo}(\mathbf{x}),\ \text{roughness}(\mathbf{x}),\ \text{metallic}(\mathbf{x}),\ \omega_o, \omega_i\big)
$$
GGX 镜面项：
$$
f_{GGX}(\mathbf{n},\omega_o,\omega_i,\alpha) = \frac{D(\mathbf{h})\,G(\omega_o,\omega_i)}{4\,(\mathbf{n}\cdot\omega_o)(\mathbf{n}\cdot\omega_i)}
$$

网格相交光线监督（替代多视角渲染-重训）：
$$
\mathcal{L} = \sum_{(\mathbf{o},\mathbf{d}) \in \mathcal{R}_{mesh}}
\Big\| F_{\text{GS}}(\mathbf{o},\mathbf{d}) - \mathcal{T}\big(\mathbf{c}_{PBR}(\mathbf{o},\mathbf{d}),\ \text{albedo}_{uv}, \text{roughness}_{uv}\big)\Big\|^2
$$
其中 $\mathcal{R}_{mesh}$ 为与 mesh 相交的光线集合。
```

---

## 实验结论

- **数据集**: 带 PBR 材质（UV 贴图）的 mesh 资产
- **基线**: 直接 mesh→3DGS 转换方法；多视角渲染-重训流程
- **结果**: 高保真材质属性转换；表示比既有直接转换方法**更紧凑**；**免去**昂贵的多视角多光照流程；兼容视频传输管线

---

## 局限性

- 需要高质量 mesh + UV 对齐的 PBR 贴图作为输入（无法从无贴图 mesh 直接恢复 BRDF）
- 只处理静态资产
- mesh 相交光线采样对自遮挡/薄壁结构可能有采样偏差
- Workshop 篇幅，实验规模有限

---

## 相关工作

- [[2026-12-20-PuzzleGS-Editable-Texture-Atlas-3DGS]]
- [[2026-12-20-ImageUnwrap-Single-View-Dense-UV-Parameterization]]
- [[2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled]]
- [[2026-12-20-Coordinate-Reshaped-Triplane-Dynamic-GS-Compression]]

---

## 实现建议

- **实现难度**: 中高
- **预期性能**: 转换一次性离线；产物为紧凑的 triplane 视频流，可实时解码与重光照
- **适用场景**: **DCC 资产 → 神经渲染管线的统一表示**；PBR 资产用于实时 XR/流媒体；把影视级材质资产迁移到轻量神经管线
