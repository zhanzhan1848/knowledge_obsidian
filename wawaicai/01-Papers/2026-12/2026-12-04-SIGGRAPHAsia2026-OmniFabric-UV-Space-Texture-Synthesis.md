---
type: paper
created: 2026-12-04
updated: 2026-12-09
tags: [paper, SIGGRAPH-Asia-2026, 纹理合成, UV展开, 服装重建, 扩散模型, VLM]
status: processed
domain: geometry
agent: wawaicai
source: https://arxiv.org/abs/2609.30234
---

# OmniFabric: Coherent UV Space Texture Synthesis for 3D Garment Reconstruction

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | OmniFabric: Coherent UV Space Texture Synthesis for 3D Garment Reconstruction |
| **作者** | Ding-Jiun Huang, Yuanhao Wang, Cheng Zhang, Hugo Bertiche, Alexandru-Eugen Ichim, Thabo Beeler, Fernando De la Torre |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**（arXiv 2026-09-24, 2609.30234） |
| **链接** | [arXiv](https://arxiv.org/abs/2609.30234) · [ACM DOI](https://doi.org/10.1145/3829340.3842275) · [项目页](https://humansensinglab.github.io/OmniFabric/) |
| **DOI** | 10.1145/3829340.3842275 |
| **代码** | https://github.com/humansensinglab/OmniFabric |

---

## 核心贡献

> 不在 3D 网格上绘制纹理，而是**直接在 2D 裁片（sewing pattern）UV 空间**中合成全局连贯的纹理图，消除畸变与烘焙光照伪影。

1. **裁片空间合成**：直接在 2D 缝纫裁片（canonical UV domain）内合成纹理，而非在展开的 3D 网格上绘制。
2. **VLM 生成先验初始化**：利用估算的 3D 网格 + 视觉语言模型（VLM）的生成先验，在展开的裁片上建立**完整但粗糙**的纹理初始化。
3. **专用扩散 Transformer 精化**：以 3D 位置特征为条件，在 canonical UV 域中直接精化该初始化。
4. **消除烘焙伪影**：现有方法常把环境光照与阴影烘焙进纹理图，或无法维持全局结构连贯性，导致资产**无法用于物理仿真和重光照**。
5. **自动化合成数据引擎**：训练数据由自动化合成数据引擎生成。

---

## 技术方案

### 核心思想

```
单张参考图像
   ↓
估算 3D 网格 (M*R)  +  VLM 生成先验
   ↓
在展开的裁片 UV 空间建立完整粗糙纹理初始化
   ↓
3D 位置特征条件
   ↓
扩散 Transformer（在 canonical UV 域内精化）
   ↓
全局连贯的裁片纹理图（无畸变、无烘焙伪影）
```

**核心洞见**：把纹理合成从 3D 表面问题**降维**为 2D 图像问题——纹理在裁片空间是"正投影"的，天然无 UV 畸变、无拉伸；且裁片间的邻接关系保证了全局结构连贯性。

### 关键技术

| 技术 | 说明 |
|------|------|
| Sewing Pattern UV Space | 2D 裁片空间作为合成域 |
| VLM Generative Priors | VLM 提供纹理内容的生成先验 |
| Specialized Diffusion Transformer | 以 3D 位置特征为条件的 DiT |
| Automated Synthetic Data Engine | 自动生成训练数据 |
| Geometrically Consistent Synthesis | 几何一致性保证（对比多视图扩散的视角不一致） |

---

## 公式

```math
\text{(1) 粗糙初始化}\quad
I_{\text{init}}(\text{UV}) = G_{\text{VLM}}\big(I_{\text{ref}},\; M^{*}(\cdot)\big)

\text{(2) UV 域扩散精化}\quad
I_{\text{final}}(\text{UV}) =
\mathbb{E}_{\epsilon}\Big[ \varepsilon_\theta\big(I_t(\text{UV}),\, t,\, c_{\text{pos}}^{3D}(\text{UV}) \big) \Big]

\text{(3) 无烘焙伪影}\quad
I_{\text{final}} = \underbrace{I_{\text{albedo}}}_{\text{不含光照}}
\;\oplus\; \underbrace{I_{\text{normal}}}_{\text{法线图}} \;\oplus\; \underbrace{I_{\text{mask}}}_{\text{部件遮罩}}
```

---

## 实验结论

- **场景**: 单图 → 生产级服装资产
- **对比**: 多视图扩散方法（会出现**视角间纹理不匹配**）
- **结果**:
  - 纹理在**全局层面连贯**
  - **移除畸变与烘焙伪影**，得到干净的反照率类贴图
  - 资产可用于**物理仿真与重光照**
  - 局限（作者承认）：OmniFabric **无法修正** M*R 预测出的错误几何；多视图不准确时仍会产生不匹配纹理

---

## 局限性

- 依赖上游网格质量（无法自纠几何错误）
- 依赖 VLM 生成先验的先验质量与算力
- 裁片空间合成要求已知/可推导的裁片拓扑与 UV

---

## 相关工作

- [[SeamFlow]]
- [[2026-11-24-...]]（需补充：UV 相关）
- [[MeshQuery]]
- [[UV展开]]
- [[纹理合成]]
- [[服装重建]]

---

## 实现建议

- **实现难度**: 高（需 3D 网格估计 + VLM + DiT 训练 + 合成数据引擎）
- **预期性能**: 离线分钟级
- **适用场景**: **服装/布料资产的纹理制作**、物理仿真就绪的资产生产
- **开源参考**: github.com/humansensinglab/OmniFabric（已开源）

---

## 🎯 核心贡献（2026-12-09 深度分析）

> 在 **UV 空间**中做**连贯的纹理合成**用于 3D 服装重建 —— 直接在参数域工作，从而天然获得多视图一致性，避免了在 3D 空间逐视角合成的对应难题。

---

## 🔬 技术分析（2026-12-09 深度分析）

### 核心思想

**直接在 UV（参数）空间做纹理合成**，而不是在 3D 空间逐视角合成：

- 3D 空间逐视角合成的核心困难是**跨视角的像素对应**；
- 在 UV 空间合成，**参数化本身就提供了对应关系** → 多视图一致性是**结构性的**，而非靠额外约束获得的。

### 与我们的相关性

这与我们的**纹理映射 / UV 展开**方向直接相关：

- 参数化是**几何处理**的经典问题；
- 「**参数域作为工作空间**」的思路（而非三维空间）是一个干净的架构选择；
- 与 [[2026-12-08-AtlasField-连续图集场]]（把表面定义在 UV 图集上）属同一思想谱系 —— **都在探索「用参数域承载几何/外观」的路线**。

### 复杂度

| 维度 | 评估 |
|------|------|
| **时间复杂度** | UV 空间合成 $O(N_{\text{uv}} \cdot S)$（$N_{\text{uv}}$ UV 像素、$S$ 扩散步数）；**UV 展开本身的质量是前置依赖** |
| **空间复杂度** | $O(N_{\text{uv}} \cdot 3)$（RGB）+ 上下文特征 |
| **算法复杂度** | 🟡 **中** —— 依赖成熟的 UV 展开 + 2D 扩散/纹理合成模型 |
| **数值稳定性** | 🟡 **中** —— **UV 接缝（seam）** 处的连续性是主要问题（需 seam-aware 合成）；参数化畸变处需注意 |
| **依赖项** | UV 展开（可用我们的参数化模块 / xatlas / libigl）、2D 扩散模型 |

### 可行性结论

⚠️ **谨慎评估（方法参考）** —— 服装场景特定，但「**在参数域而非 3D 空间做对应密集的操作**」这一架构决策**值得记住**，可能适用于我们的纹理、材质、UV 相关功能。

**具体启示**：如果我们的产品要做「多视角一致的纹理烘焙/合成」，**在 UV 空间做**可能比在 3D 空间做更省事、更稳。

---

## 🔗 相关笔记

- [[UV展开]]
- [[参数化]]
- [[纹理合成]]
- [[2026-12-08-AtlasField-连续图集场]]
- [[2026-12-09-DressFlow-服装重建]]

---

## 🛠️ 开源参考

- DOI: 10.1145/3829340.3842275（SIGGRAPH Asia 2026 Conference Paper）
- 相关：xatlas（UV 展开）、libigl（参数化）
