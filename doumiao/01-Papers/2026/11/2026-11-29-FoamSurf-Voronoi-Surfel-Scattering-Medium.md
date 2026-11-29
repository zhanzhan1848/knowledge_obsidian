---
type: paper
created: 2026-11-29
updated: 2026-11-29
tags: [paper, fluid-rendering, volume-rendering, scattering-media, underwater, gaussian-splatting, differentiable-rendering, foam, ray-tracing]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2611.33462
---

# FoamSurf: A Voronoi-Surfel Representation for Differentiable Rendering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FoamSurf: A Voronoi-Surfel Representation for Differentiable Rendering |
| **作者** | Grzegorz Wilczyński, Julia Farganus, Krzysztof Byrski, Rafał Tobiasz, Mikołaj Zieliński, Dominik Belter, Przemysław Spurek |
| **arXiv ID** | [2611.33462](https://arxiv.org/abs/2611.33462) (v1, 2026-11-24) |
| **分类** | cs.CV（主）— 同时索引于 cs.GR 检索结果 |
| **项目页** | https://grzegorzwilczynski.com/foamsurf/ |
| **关键词** | 散射介质 / 水下渲染 / 水雾 / 泡沫 / 可微分渲染 / 3DGS / Neural Field |

---

## 核心贡献

> **把"表面"和"介质"塞进同一个 3DGS 管线，但用两套完全不同的几何基元分别承载**——表面用**平面高斯 surfel**，介质用**空间填充 Voronoi 单元**，然后用一个**可微分光线追踪器**沿任意光线（含反射/折射光线）统一合成。

这是 2026 年散射介质渲染方向**最有工程价值的一次统一**：它同时解决了 3DGS 系与 Neural Field 系的三类长期痛点。

### 解决的三个核心问题

| 传统方法的痛点 | FoamSurf 的解法 |
|---|---|
| **3DGS 在散射介质中**：介质残留痕迹在"仅表面"渲染中可见 → 表面恢复不可靠 | Voronoi 介质单元独立承载介质场 |
| **Neural Field**：表面/介质分离更准，但**训练慢、难编辑** | 高斯 surfel 保留快速训练 + 可编辑性 |
| **两者共性缺陷**：只沿**相机主光线**评估介质 → **反射/折射光线上的介质效应完全缺失** | 单一可微分光线追踪器沿**任意光线**合成（含间接路径） |

> 这是 FoamSurf 最关键的差异点：**介质不再只是"贴在相机光线上的一层滤镜"，而是真正参与全局光照传输的参与介质**。插入的网格物体在直射与反射/折射光路上都能获得正确的衰减与散射。

### 表示设计

- **表面**：planar Gaussian surfels（平面化高斯 surfel）——继承 3DGS 的速度与可编辑性
- **介质**：space-filling Voronoi cells（空间填充 Voronoi 单元）——稠密占据介质场，不依赖方向性角度表示
- **合成**：单一可微分 ray tracer 同时 composite 两层
- **训练正则**：training priors 保持表面与介质互不串扰，**无需分割掩码（segmentation masks）**

### 能力与评测

- 真实水下场景 / 合成场景 / 浓雾（dense fog）三组评测
- 图像质量与 SOTA **on par**
- **在所比较方法中，表面-介质分离精度最高**
- 恢复出的组件可**独立移除、编辑、风格化**
- 同一重建模型支持**插入网格物体**，并在直射与反射/折射光路上正确施加**衰减（attenuation）与散射（scattering）**

---

## 与本领域的关系

| 维度 | 评价 |
|------|------|
| **渲染方法** | 混合表示：Gaussian surfel（表面）+ Voronoi（介质）+ 可微分 ray tracing |
| **流体渲染定位** | 属于**介质渲染（participating medium）**分支，覆盖水下 / 雾 / 烟 / 泡沫等散射流体 |
| **视觉质量** | 图像质量与 SOTA 持平；**表面-介质分离精度领先** |
| **性能** | 论文声称训练与渲染开销低于纯 Neural Field；具体帧率待查 |
| **实现难度** | 中——需要自建可微分 ray tracer，但可微分渲染基础件（Mitsuba 生态）现成 |
| **风格化支持** | 是——介质与表面可独立风格化 |
| **推荐度** | ✅ **强烈推荐**——散射介质场景（尤其水下 + 反射折射）的首选参考实现 |

### 可直接借鉴的技术点

1. **Voronoi 作为介质基元**：相比 3DGS 各向异性高斯，Voronoi 单元对介质的"充满性"表达更自然，适合水/雾/烟这类连续充满介质；且天然适合 GPU 空间哈希（邻域查询是 O(1) 局部）。
2. **无需分割掩码的先验约束**：表面-介质解耦靠 training prior 而非人工标注，这是该问题的工程关键。
3. **沿任意光线评估介质**：为"水中倒影 / 水下看水面折射"提供了正确路径，避免主流"屏幕空间+主光线"近似。

### 潜在局限（需查阅正文确认）

- Voronoi 介质表示在**高频细节（细小气泡、泡沫纹理）**下的表达能力与内存开销
- 可微分 ray tracing 相对纯 splatting 的**渲染吞吐**代价
- 与现有实时管线的集成成本（多数在线 3DGS 渲染器不支持任意光线）

---

## 相关条目

- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]] — 同一"水下散射介质"主题，专注去水与物理锚定
- [[2026-11-29-KAUSTics-Net-Through-Water-UAV-Restoration]] — 水下/浅水图像复原（2D 像素域）
- [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]] — 涡旋流体 4D 重建
- [[00-MOC-流体渲染]] — 领域总览

## 标签
`#流体渲染` `#体积渲染` `#散射介质` `#水下渲染` `#可微分渲染` `#3D高斯泼溅`
