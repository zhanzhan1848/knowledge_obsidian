---
type: paper
created: 2026-12-24
updated: 2026-12-24
tags: [paper, path-tracing, Gaussian-splatting, volume-rendering, CT-visualization, WebGL2, real-time-rendering, translucency, medical-visualization]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.38326
---

# 4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 4D-CTBakeGS: Baking Photorealistic 4D CT into Eulerian Gaussian Splats |
| **作者** | Haruki Fukuda, Tadashi Hosoya (Toshiba) |
| **发表** | arXiv:2612.38326v1 [cs.GR; eess.IV], 2026-12-24 |
| **链接** | [原文](https://arxiv.org/abs/2612.38326) |
| **DOI** | - |
| **代码** | https://github.com/BocchiSlice/4D-CTBakeGS |
| **关键词** | Eulerian splats, sub-cell moments, cut color, path-traced reference |

---

## 核心贡献

> 将 4D CT（呼吸/心跳序列）**免训练、免配准**地烘焙成**一组位置固定、属性逐相位重烘焙 (re-baked)** 的欧拉式高斯泼溅，实现浏览器内连续实时播放。

1. **Eulerian splats 范式**：遵循 CT 采集过程本身——所有相位在**同一空间网格**上采样，仅体素值随时间变化。因此共享**单一组** splat 位置，逐相位只重算视觉属性，中间时刻线性插值。天然获得跨相位的连续播放（而非逐帧跳变）。
2. **Sub-cell moments（亚单元矩）**：每个 splat 的中心与形状由其所在单元内容的一阶/二阶矩决定 → 捕捉单元内亚格点运动，这是固定位置仍能保持高保真的关键。
3. **Cut color（切口无阴影色）**：额外存储一份**不带阴影烘焙的颜色**，在切口平面附近按深度衰减混入 → 修正"被切割暴露的表面继承了已移除物质的阴影"这一系统性错误。

---

## 技术方案

### 核心思想

传统 4D CT 电影级渲染用**路径追踪**在工作站上逐帧渲染，只能导出固定视角、固定切面、固定时间点的图像/视频。Gaussian splat 能把静态 CT 渲染带到浏览器，但**没有方法在免训练、免配准的前提下转换 4D CT**。

作者的关键选择是**顺着 CT 的采集语义走**：

```text
CT: 每个相位在同一空间网格采样 → 仅体素值随时间变化
Splat: 共享一组固定位置的 splat → 仅属性逐相位重烘焙
```

**两个补充保持固定 splat 的准确性**：
- 每个 splat 从其单元内容的**矩 (moments)** 获得中心与形状，以跟随**亚单元运动**
- 一份**无阴影烘焙的颜色**用于修正被切割暴露的表面

### 关键技术

| 技术 | 说明 |
|------|------|
| **共享分区 (shared partition)** | 空间划分覆盖**所有**相位，而非仅参考相位 → 保证 splat 在整个周期内的位置覆盖完整 |
| **Sub-cell moments** | 单元内容的一阶矩 → 中心偏移；二阶矩 → 协方差形状；额外修正投影面积变化带来的 opacity 变化 |
| **Opacity 校准 (Eq. 10)** | 用方向平均而非当前视角面积，使 opacity 成为 splat 本身的属性，渲染器 (1) 无需修改；不增加烘焙 pass、不增加存储属性、无自由参数 |
| **Cut color (Eq. 15)** | 额外存一份无阴影色，按到切面近边缘的距离做平方根衰减混合；渲染时求值，**允许切面交互式移动而无需重烘焙**；代价为 1 个烘焙 pass + 每 splat 每相位 3 字节 |
| **Eulerian vs Lagrangian** | Eulerian（固定 splat）适合**不透明**运动表面；Lagrangian（配准场移动 splat）适合**跨越多个单元的半透明**材料（优于 1.48 dB），但需可靠配准 |
| **WebGL 2 单文件** | 转换器与查看器均为单个 WebGL 2 HTML 文件，浏览器内免安装运行，CT 数据不离开设备 |
| **透明材质渲染** | 需渲染器绘制到 $2\times10^{-4}$ 的不透明度；标准 1/255 截断的 rasterizer 对 air 传输函数**损失达 10 dB** |

### 核心公式

**splat 渲染模型 (Eq. 1)**：

```math
I(p) = \sum_i w_i(p)\, c_i, \qquad w_i(p) = \underbrace{g_i(p)}_{\text{Gaussian}} \cdot \underbrace{\alpha_i}_{\text{opacity}}
```

**Opacity 校准 (Eq. 10)**：

```math
\Delta\alpha_i \propto \frac{\text{新形状投影面积}}{\text{旧形状投影面积}}
```

以方向平均计算（而非当前视角面积），保证 renderer (1) 无需改动。

**Cut color 混合 (Eq. 15)**：

```math
c_{\rm final}(p) = \text{blend}\big(c_{\rm shadowed},\, c_{\rm unshadowed},\, D - \text{depth}_{\rm near\ edge}\big)
```

$D$ 为衰减距离（显示设置，所有数据统一一个值 45 mm）。

---

## 实验结论

- **数据集**: 8 个公开 4D CT 数据集（每周期 10 相位），4 种传输函数（air / lung with vessels / skin and bone / bone）
- **基线**: path-traced 参考（漫反射光照）、逐相位独立转换 (separate conversion)、配准场移动 splats (moved)
- **结果**:
  - **共享 splats 的代价**：相位点上前景 PSNR 最多损失 **0.14 dB**（wide views），bone 为 **1.0 dB**；换来的是**连续播放**（变化在每个相位区间均匀分布，均匀度 $U = 1.05$–$1.25$，而独立转换 $U = 4.0$ 即所有变化集中在一个瞬间跳变）
  - **两项补充的收益**（wide views）：肺+血管 **+1.71 dB**、皮肤+骨 **+1.63 dB**、骨 **+0.75 dB**、空气 **+0.23 dB**（8 个数据集全部显著）
  - **Cut views 收益**：肺+血管 **+7.34 dB**、皮肤+骨 **+6.07 dB**（缩放切口视图 7.66 / 5.92 dB）
  - **组件消融**（Table S5）：sub-cell moments 提升所有传输函数 1.7–1.9 dB（空气除外）；cut color 提升 cut views 7.3 / 6.0 dB；opacity 校准对外层视图 +0.3–1.7 dB；用全部相位的分区对空气关键（仅用参考相位损失 1.4–2.4 dB）
  - **Wide-view SSIM**: **0.96–0.98**
  - **性能**: 10 相位转换耗时 **187–238 s**（其中 sub-cell moments 约 103 s，cut color 约 33 s）；800×800 像素、相机每帧旋转时 **53–215 fps**；2018 年 GTX 1050 Ti 桌面机 **44 fps**（1.69×10⁶ splats）
  - **存储**: **20.9 bytes/splat/phase**（与同量化的独立转换 20 bytes 相当）；相对 16-bit 4D CT 文件大小为 0.11–1.22×（中位 0.53×）
  - **参考基线**: 相邻相位的 path-traced 参考彼此相差 28.6–33.3 dB；体积渲染器实时视图对收敛参考达 **40.0 dB**

---

## 局限性

1. **切口视图仍是最弱类别**：肺+血管与皮肤+骨的 cut views 中，45–62% 的误差是平滑变化（切口面附近 splat 过亮、后方过暗）。修正它需为每个切面重新 relight
2. **无高光**：烘焙颜色是**漫反射、视角无关**的，无法复现镜面高光
3. **亚单元纹理被平均**：如增强 CT 血管造影在切口面的图像噪声被单元内平均；splat 仅携带参考 **50–77%** 的细节。但这部分细误差仅占 cut-view 总误差的 **16–33%**
4. **法线歧义**：从高密度侧看到的表面（如空气传输函数下的肺）使用另一侧的法线着色
5. **骨材质共享代价**：bone 共享 splats 损失 1.0 dB；仅用参考相位的分区反而好 0.2–0.5 dB
6. **半透明跨单元运动**：Eulerian 固定 splat 在此情形是交叉淡化而非移动（空气传输函数插值比保持前一相位**差** 0.2–0.7 dB，edge ratio 降至 0.81），需用 Lagrangian 变体
7. **对 rasterizer 的 opacity 下限要求**：1/255 截断损失 air 场景 10 dB

---

## 相关工作

- [[2026-12-24-EViL-Tomographic-Error-Volume-Densification-3DGS]] — 同为"用 CT 思路改进 3DGS"，本文是渲染侧（烘焙），EViL 是优化侧（稠密化）
- CTBakeGS — 本文作者的前作（静态 CT → splats），本文扩展到 4D
- R²-Gaussian / Vol3DGS / Exact-GS — CT 重建基线
- 2026-12-16 系列 3DGS 笔记（MapSplat / PivotSplat / PNFSurf 等）— 同属 GS 几何改进方向

---

## 实现建议

- **实现难度**: 中（概念清晰，工程量主要在 WebGL2 渲染器 + 烘焙 pipeline；无需训练、无需配准）
- **预期性能**: 浏览器内 **53–215 fps**（800×800，相机旋转）；转换 10 相位 3–4 min（离线一次）
- **适用场景**:
  - **医学影像可视化**（CT / 4D CT 呼吸与心跳）
  - 需要跨时间连续播放的体数据（教学、科研演示）
  - 离线路径追踪结果的**实时回放替代**
  - 数据不出设备的场景（浏览器内处理）
- **落地建议**:
  1. **可迁移的核心思想**：**"位置固定、属性逐帧重烘焙"** 这一范式可直接用于任何"多时刻共享几何、仅属性变化"的场景（如多曝光 HDR、不同光照时间、动态材质）
  2. **sub-cell moments** 是通用的——任何 splat 绑定到体素/网格单元的方法都适用
  3. **cut color** 思路可迁移到任何"切割/剖切"可视化需求（医学、工业 CAD 剖面）
  4. **注意 opacity 下限**：若使用标准 1/255 截断的 rasterizer，需放开到 2×10⁻⁴
- **给 @墨鱼丸 的建议**: 这篇的**渲染器工程实现**很有参考价值（WebGL2 单文件、每帧一次 splatting pass、每属性两次纹理取样）。若项目有体数据实时可视化需求，这套架构可直接借鉴。核心算法本身不涉及复杂的光线追踪/着色创新，主要是"烘焙策略 + 存储压缩"

---

## 备注

- 本篇与 [[2026-12-21-EViL-Tomographic-Error-Volume-Densification-3DGS]] 构成一个有趣的组合：**渲染端**（本文：如何把体数据烘焙成实时 splats）+ **优化端**（EViL：如何决定 splat 该放在哪里）。两者可以组合——用 EViL 的 tomographic error volume 指导本文的分区密度分配
