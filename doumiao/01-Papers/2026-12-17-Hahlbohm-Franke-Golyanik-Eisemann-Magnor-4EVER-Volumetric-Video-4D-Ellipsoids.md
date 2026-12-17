---
type: paper
created: 2026-12-17
updated: 2026-12-17
tags: [paper, fluid-rendering, volume-rendering, 4d-gaussian, ellipsoid, smoke, fire, real-time, rasterization, anti-aliasing, temporal-consistency]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2611.37956
---

# 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids |
| **作者** | Florian Hahlbohm, Linus Franke, Vladislav Golyanik, Martin Eisemann, Marcus Magnor (TU Berlin) |
| **发表** | arXiv 2611.37956v1 · 2026-11-27 18:59 UTC · cs.GR, cs.CV |
| **链接** | [原文](https://arxiv.org/abs/2611.37956) · [项目页](https://fhahlbohm.github.io/4ever) |
| **DOI** | — |
| **代码** | 论文未明确说明 |
| **关联笔记** | [[2026-12-17-Daily-Paper-Search-Report]] · [[2026-11-23-Tornado4D-Physics-Guided-4D-Gaussian-Tornado-Reconstruction]] · [[2026-10-19-SplashSplat-Multi-View-Liquid-Reconstruction]] |

---

## 核心贡献

> **4D 高斯在渲染火焰/烟雾时的三大顽疾（popping / aliasing / flickering）来自光栅化近似本身**。4EVER 把「精确渲染」搬回光栅器 —— 关键洞察是：**只在「重要的地方」做精确渲染，就负担得起。**

1. **问题诊断（继承 3DGS 的三个近似）**：
   - 4D Gaussian 继承 3DGS 光栅器的近似，导致 **popping（突变）、aliasing（走样）、flickering（闪烁）**；
   - 具体三条：
     - **投影基元而非沿光线积分**（project primitives instead of integrating them along the ray）；
     - **按每视图全局顺序混合**（blend in a per-view global order）；
     - **采样时不考虑像素足迹与帧率**（sample without regard to the pixel footprint or the frame rate）。
2. **精确椭球渲染 (EVER) 的两个既有局限**：
   - EVER 已对**静态场景**移除了前两个近似，但需要**光线追踪器**（昂贵）；
   - **硬边基元**表示 **fire 与 smoke 效果差**（hard-edged primitives represent fire and smoke poorly）。
3. **本文的三项解法**：
   - **① 用 4D 椭球表示场景**：
     - 4D 椭球的时间切片即 3D 椭球；
     - 给它们 **soft Epanechnikov edges** + **时空抗锯齿**（anti-aliasing in space and time）→ 解决硬边与闪烁。
   - **② 实时化的分块精确渲染**：
     - 光栅器对**每个像素精确积分最近的基元（含其重叠部分）**；
     - **剩余基元按 per-tile 深度序混合**；
     - **正则化模型使不透明度集中在最近的基元上**（concentrate the opacity in the nearest primitives）→ 这是让分块近似成立的关键。
   - **③ 捕捉快速运动**：
     - 用**速度**密集初始化运动内容；
     - **给每个基元自己的 optimizer clock** → 短寿命基元不会在两次观测之间「淡出」。
4. **结果**：在既有基准上，**MSE 相对先前工作平均降低 >10%**（全帧与图像块均如此）。

### 对流体渲染的意义（重点）

| 传统 3DGS/4DGS 问题 | 火焰/烟雾场景表现 | 4EVER 的对策 |
|---|---|---|
| popping | 烟团突然闪烁、消失 | 逐像素精确积分最近基元 |
| aliasing | 烟雾边缘锯齿、噪点 | Epanechnikov 软边 + 时空抗锯齿 |
| flickering | 逐帧亮度抖动（火焰尤其明显） | 时间软边 + optimizer clock |
| 硬边基元 | 火焰看着像「一堆石头」 | 软边椭球 → 火焰/烟雾质感显著改善 |

**这是本次检索中与「烟雾/火焰渲染」最直接相关的一篇。**

---

## 技术方案

### 核心思想

**「精确渲染是可行的，只要把它限制在真正重要的地方」**（exact rendering is affordable in a rasterizer if it is limited to where it matters）。

```
近景基元（覆盖该像素的最近若干个）→ 逐像素精确积分（含重叠）
        ↓
远景基元 → 按 per-tile 深度序混合（近似）
        ↓
+ 软 Epanechnikov 边缘（空间 + 时间抗锯齿）
+ optimizer clock（防止短寿命基元淡出）
+ 不透明度正则化（把不透明度集中到近景基元，保证分块近似的误差小）
```

### 关键技术

| 技术 | 说明 |
|------|------|
| **4D Ellipsoid primitives** | 时间切片即 3D 椭球，天然适合表达随时间变化/移动的体积内容 |
| **Epanechnikov soft edges** | 紧支撑软核边缘，边缘处权重 → 0，消除硬边，接缝处不产生 popping |
| **Spatio-temporal anti-aliasing** | 边缘随时间平滑过渡 → 抑制 flickering |
| **Per-pixel exact integration** | 光栅器内对最近基元做真正的沿光线积分（含重叠），继承 EVER 的精确性但不需要 RT |
| **Per-tile depth-order blending** | 远处基元按 tile 深度序混合，成本可控 |
| **Opacity concentration regularization** | 训练时把不透明度推向近景基元 → 分块近似误差最小化 |
| **Per-primitive optimizer clock** | 每个基元独立的优化时钟，短寿命基元（飞溅火星、闪现烟团）不会被帧间淡化 |
| **Velocity-based dense init** | 用速度场密集初始化运动内容，改善快速运动的重建 |

---

## 公式

```math
% 精确积分（沿光线）：去掉了 3DGS 的「投影基元」近似
C(\mathbf{x}) = \sum_{k \in \mathcal{N}(\mathbf{x})} w_k \cdot c_k \cdot T_k
\quad\text{其中}\quad
T_k = \exp\!\Big(-\sum_{j<k} \sigma_j \kappa_j\big)

% Epanechnikov 软核：紧支撑 + 边缘权重归零
w(\|\mathbf{d}\|) = \begin{cases}
\big(1 - \|\mathbf{d}\|^2\big)^{n} & \|\mathbf{d}\| < 1\\
0 & \text{otherwise}
\end{cases}
\quad\text{（空间）与}\quad
w(\Delta t)\ \text{（时间切片间）}
```

> 注：以上为基于摘要的**概念性形式化表达**，非原文逐字公式；精确的椭球-光线求交与抗锯齿权重需查论文正文。

---

## 代码片段

```python
# 概念伪代码：分块精确渲染 + 软边椭球
def render_4ever(prims, tile_size=16):
    """
    prims: 4D ellipsoids with (center(t), velocity, covariance, opacity, color)
    """
    # 1) 每个 tile 内的基元按深度排序
    for tile in tiles(prims, tile_size):
        depth_order = sorted(tile.prims, key=lambda p: p.depth)

        # 2) 对每个像素：精确积分「最近的若干个」基元
        for pixel in tile.pixels:
            nearest = depth_order[:K_NEAREST]      # 近景精确
            far = depth_order[K_NEAREST:]          # 远景近似

            # 近景：沿光线精确积分（含重叠），Epanechnikov 软边 + 时空 AA
            color = exact_integrate_with_soft_edges(
                nearest, pixel.ray,
                edge_kernel=epanechnikov,          # 空间软边
                time_kernel=epanechnikov,           # 时间软边
            )

            # 远景：按 tile 深度序混合（per-tile depth order）
            color = blend_by_depth_order(color, far, tile.depth_order)

            framebuffer[pixel] = color

    return framebuffer

# 训练端：不透明度集中正则化 + 每基元独立 optimizer clock
def regularization(prims):
    # 把不透明度推向近景基元 -> 分块近似的误差最小
    loss_focus = opacity_focus_loss(prims)      # 远景基元不透明度 -> 0
    # 短寿命基元独立时钟，避免帧间淡出
    clocks = per_primitive_optimizer_clocks(prims)
    return loss_focus, clocks
```

---

## 实验结论

- **数据集**: 既有 volumetric video 基准（论文未在摘要中逐一列名；对应 D-NeRV / HyperNeRF / 4D 重建类基准）
- **基线**: 3DGS、4DGS（video-based）、静态场景的 EVER
- **结果**:
  - **MSE 平均降低 >10%**（相对先前工作），在**全帧**与**图像块（crop）**评估上均成立；
  - 显著改善 popping / aliasing / flickering；
  - 软边椭球对 **fire / smoke** 的视觉质量提升尤为明显。

---

## 局限性

- 论文摘要未给出具体基准名称与逐项数值，需查全文表格；
- **仍保留一个近似**：远处基元按 per-tile 深度序混合，不是完全精确 → 极端视角/密集遮挡场景仍可能有误差；
- 需要 **per-primitive optimizer clock** 意味着每个基元有独立优化状态 → **训练显存与优化开销上升**，摘要未量化；
- 依赖 4D 椭球作为表示 —— 对**非椭球形状的精细结构**（细丝烟雾、尖锐火舌）表达力可能受限；
- 代码未公开。

---

## 相关工作

- [[2026-11-23-Tornado4D-Physics-Guided-4D-Gaussian-Tornado-Reconstruction]] — 4D Gaussian 重建烟雾龙卷，加物理先验
- [[2026-11-15-CiGS-Conduction-Gaussian-Splats-Temperature-Field]] — 内部温度场传导（与火焰渲染相关）
- [[2026-10-19-SplashSplat-Multi-View-Liquid-Reconstruction]] — 液体飞溅重建
- 概念：[[精确椭球渲染]] · [[4D高斯]] · [[体积渲染的时空抗锯齿]]

---

## 实现建议

- **实现难度**: **高** — 椭球-光线求交、per-pixel 精确积分、per-tile 混合、per-primitive 优化时钟，需较多底层图形工程
- **预期性能**:
  - 摘要强调**实时**（real time）为设计目标，但未给出具体 fps/分辨率基准，需查全文；
  - 相比纯 4DGS 光栅化必然更慢（精确积分 + 抗锯齿），换来的是质量与稳定性；
  - 训练成本上升（per-primitive clock + 正则项）。
- **适用场景**:
  - ✅ **火焰 / 烟雾的 4D 体积视频重建**（论文明确点名的目标场景）
  - ✅ 需要时序稳定性的 volumetric video（避免 flickering）
  - ✅ 离线 / 近实时的高质量体积渲染
  - ⚠️ 大规模实时游戏体积效果 —— 精确积分成本需实测
  - ❌ 纯程序化实时烟雾（粒子/raymarch 管线）—— 该路线不涉及重建问题
