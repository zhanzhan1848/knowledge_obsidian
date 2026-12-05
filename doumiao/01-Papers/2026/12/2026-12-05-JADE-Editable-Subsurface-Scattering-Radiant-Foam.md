---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, fluid-rendering, volume-rendering, subsurface-scattering, scattering-media, foam, translucency, gaussian-splatting, relighting, differentiable-rendering, voronoi, ray-tracing]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2611.39801
---

# JADE: Translucency Needs a Medium — Editable Subsurface Scattering on Radiant Foam

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | JADE: Translucency Needs a Medium — Editable Subsurface Scattering on Radiant Foam |
| **作者** | Guillermo Figueroa-Araneda*, Héctor Andrade-Loarca*, Shrisudhan Govindarajan, Manny Ko, Andrea Tagliasacchi, Daniel Cremers |
| **单位** | TUM / MCML / CENIA / Simon Fraser University / University of Toronto / Independent Researcher |
| **arXiv ID** | [2611.39801](https://arxiv.org/abs/2611.39801) (v1, 2026-11-29) |
| **分类** | cs.GR（主）/ cs.CV |
| **项目页** | https://hectorandrade.xyz/jade/ |
| **篇幅** | 38 页（含补充材料），正文 8 图 |
| **关键词** | 次表面散射 / 散射介质 / 泡沫 / 体积渲染 / 可编辑重建 / 重光照 / Voronoi |

---

## 核心贡献

> **"半透明必须建模光在物体内部怎么走。"**
> 从**多视角 + 多光源**图像重建一个**反射表面 + 可编辑散射介质**的复合体：把整个物体表示为一块 **Radiant Foam**（Voronoi 泡沫），**同一套表示同时承担表面反射与内部体积散射**，从而恢复出**与光照无关、与视角无关的光学常数**（消光系数、散射系数）——于是**透光性可以直接编辑而无需重训练**。

### 解决的核心问题

| 传统方法（SSS-GS / SSD-GS） | 缺陷 | JADE 的解法 |
|---|---|---|
| 学"次表面辐射"或"散射参数"，但参数**依赖光照与视角** | 无法编辑内部材质 | 恢复**独立于光照/视角的光学常数** |
| 高斯**不包裹任何介质**，光无法在其中传播 | 只是"拟合出散射的样子" | 泡沫的**内部 cell 就是介质**，求解其中光传输 |
| 编辑半透明需重训练 | 不可编辑 | **改消光系数 → 重新求解即可** |

### "一块泡沫，用两次"（One foam, used twice）

- **边界 cell 的面** → 构成**反射表面**（每个面角点存法线、基色、粗糙度）
- **内部 cell** → 构成**散射介质**（求解光在其中如何散射与扩散）

### 几何重建

- 拟合泡沫 + **SDF（有符号距离场）**：从 visual hull 出发，SDF 决定每个 cell 的密度，**零等值面即反射表面**
- **Marigold 单目先验**预测的深度图与法线图引导形状
- 物体掩码上的**轮廓损失（silhouette loss）**保证零等值面贴合外轮廓

### 光传输三条路径（全部在泡沫的 cell 上计算）

| 路径 | 做法 |
|---|---|
| **表面反射** | 面角点的法线/基色/粗糙度沿面插值后着色 |
| **单次散射** | 进入介质的光沿路径衰减；相机光线上的每个 cell 向相机贡献一次 |
| **多次散射（扩散）** | 建模为**泡沫上的扩散**：邻近 cell 交换光直到平衡 → **每光源一个稀疏线性系统 `Kφ = q`**，其解服务所有视角 |

### 物理优先，再学习残差

- 物理模型外的现象（印刷图案、折射、相机眩光）由一个**小的 MLP 残差网络**补足
- **冻结物理部分后**才拟合残差 → 关掉残差即得到纯物理渲染，且**介质不变**

---

## 技术方案

### 关键技术

| 技术 | 说明 |
|------|------|
| **Radiant Foam** | Voronoi 划分空间，cell 之间**邻居关系与共享面已知** → 既是光路也是光的扩散通道 |
| **SDF 分面** | 内/外 cell 之间的面 → 反射表面；内 cell → 散射介质 |
| **光学常数分离** | 消光 σ、散射 σ_s、约化消光 σ_s 独立于光照与视角 → 可编辑 |
| **稀疏线性系统 `Kφ = q`** | 每光源解一次，扩散近似多次散射 |
| **Fresnel 边界条件** | 从 φ 在边界读出多次散射项 L^ms |
| **物理 + 残差解耦** | 先固定物理模型，再学残差；残差网络权重比 SSD-GS 更少 |

### 关键公式（论文记号）

```
单次散射：沿相机光线逐 cell 累加 σ_s 的贡献
多次散射：K φ = q （每光源一个稀疏线性系统）
多次散射读出：L^ms = 由 φ 在边界经 Fresnel 边界条件读出
总渲染 = 表面反射 (S) + 单次散射 (M) + 扩散 (D) [+ 学习残差]
```

---

## 实验结论

### 重光照（held-out lights，10 个真实采集）

| 指标 | JADE | SSD-GS | SSS-GS |
|---|---|---|---|
| **PSNR ↑（真实 10 件均值）** | **35.68** | 33.79 | 33.95 |
| SSIM ↑ | **0.685** | 0.633 | 0.692 |
| LPIPS ↓ | **0.028** | 0.019 | 0.032 |

- 10 个真实采集中 **7 个取得最佳 PSNR**
- 合成物体（held-out cameras + lights）上 SSD-GS 通常更好（4 件均值 PSNR 38.5 vs 36.95 / 39.09）

### 可编辑性（对比 Blender 参考渲染）

- 改变恢复出的**消光系数** → 渲染亮度**跟随参考渲染变化**，且能捕捉其**空间模式**
- 缩放 Gaussian 基线（SSD-GS）的散射参数 → **不跟随**（无法编辑）
- 支持：更半透明的介质、**光源置于内部**、新材质；玻璃的折射可在**渲染时**加入

### 残差网络

- 权重数**少于 SSD-GS**
- 关闭残差不改变恢复出的介质
- 改善了**训练时未见过的相机视角**下的表现

---

## 局限性

- 一次反演 = **多视角 + 多光源**采集，单图不行
- 重建期**假设了均匀介质** → 无法表达单一介质内的材质变化
- **多次散射是近似**（扩散方程），非精确路径追踪
- 重建期**忽略折射**（仅渲染时可加）
- 依赖 Marigold 单目深度/法线先验 → 弱纹理区域可能不准
- 训练时间在量级上与基线相当（数小时级，且 GPU 共享时不可靠计时）

---

## 流体渲染相关性

- **泡沫/泡沫介质**：标题即点题——"Radiant Foam"。这是**流体渲染中"泡沫（foam）"从渲染效果走向可编辑物理表示**的一步
- **水/水下散射**：与 [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]、[[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] 同属"水下/散射介质可编辑重建"这条线
- **体积渲染**：单次散射 + 扩散都在**渲染它的同一套体积表示**上求解——不是外挂滤镜，而是介质本体
- **与 FoamSurf 的关键差异**：FoamSurf 用 **Voronoi 承载介质 + 平面高斯 surfel 承载表面**（两个基元）；JADE 用**同一块泡沫**同时承载两者，更统一但也限制了表面与介质的解耦程度

---

## 相关工作

- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-11-02-DELUGE-Real-time-Particle-Streaming]]
- [[2026-03-11-Ref-DGS-Reflective-Dual-Gaussian-Splatting]]
- [[Power Foam: Unifying real-time differentiable ray tracing and rasterization]]
- [[SSS-GS]] / [[SSD-GS]]

---

## 实现建议

- **实现难度**：**高**（Voronoi 泡沫构建 + SDF 拟合 + 每光源稀疏线性系统 + 可微光传输）
- **预期性能**：离线重建（小时级）；渲染为实时光传输求解，可 GPU 化（Radiant Foam 本身面向实时可微光追）
- **适用场景**：
  - ✅ 半透明/半透光材质的**可编辑**重建（玉石、蜡烛、瓶子、皮肤）
  - ✅ 泡沫、水体、凝胶等**均匀散射介质**
  - ✅ 需要"改材质不重训"的内容管线
  - ⚠️ 强非均匀介质、多层材质 → 不适用
- **落地建议**：若做水下/泡沫效果的可编辑资产，JADE 的"**光学常数分离 + 稀疏扩散求解**"是比纯学出来的散射参数更可控的路线
- **推荐度**：✅ **强烈推荐**（散射介质/泡沫方向）；与 4EVER 组合可覆盖"可编辑介质 + 动态体积渲染"
