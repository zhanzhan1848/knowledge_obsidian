---
type: paper
created: 2026-12-05
updated: 2026-12-05
tags: [paper, fluid-rendering, volume-rendering, smoke-rendering, fire-simulation, gaussian-splatting, 4d-gaussian, dynamic-scene, volumetric-video, rasterizer, anti-aliasing, ray-tracing]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/abs/2611.37956
---

# 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids |
| **作者** | Florian Hahlbohm, Linus Franke, Vladislav Golyanik, Martin Eisemann, Marcus Magnor |
| **单位** | TU Braunschweig / University of Würzburg / Max Planck Institute for Informatics (SIC) / University of New Mexico |
| **arXiv ID** | [2611.37956](https://arxiv.org/abs/2611.37956) (v1, 2026-11-27) |
| **分类** | cs.CV（主）/ cs.GR |
| **项目页** | https://fhahlbohm.github.io/4ever/ |
| **关键词** | 体积渲染 / 烟火渲染 / 4D 高斯 / 动态场景重建 / 精确光栅化 / 抗锯齿 |

---

## 核心贡献

> **"精确渲染在光栅化器里也是负担得起的——只要把它限制在真正重要的地方。"**
> 用 **4D 椭球**替代 4D 高斯表示动态场景，在**光栅化器**（而非光线追踪器）里对每个像素**最近的一批图元做精确积分（含图元间重叠），其余部分按 tile 深度序近似混合**，从而在**单张消费级 GPU 上实时渲染体积视频**——且这个"精确"部分恰好是烟火/烟雾这类软边、半透明图元最需要的地方。

### 针对 4D 高斯（4DGS）的三重缺陷

| 缺陷 | 来源 | 后果 | 4EVER 的解法 |
|---|---|---|---|
| **投影而非沿光线积分** | 仿射近似投影图元 | 体积积分错误 | 4D 椭球闭式体积积分 |
| **逐视角全局排序混合** | 3DGS 的 per-view 中心深度排序 | 视角间顺序不一致 → **popping（跳变）** | 核心图元精确积分（含重叠） + 尾部按 tile 深度排序 |
| **采样与像素足迹/帧率无关** | 固定采样率 | **aliasing（锯齿）+ flickering（闪烁）** | 每个图元按像素足迹与帧率自适应（含时域抗锯齿） |

### 三个技术支柱

1. **精确表示：4D 椭球 + Epanechnikov 软边**
   - 4D 椭球的**时间切片是 3D 椭球**，可沿光线做闭式积分
   - 硬边椭球**无法表现火焰与烟雾**，故采用 **Epanechnikov 密度剖面**——单图元线积分仍为闭式，图元重叠处**二阶精确**
   - 抗锯齿被**内化进表示**：每个图元按当前像素足迹与帧率自适应

2. **实时渲染：混合透明度（hybrid transparency）光栅化器**
   - 每个像素的 **KK 个最近图元构成"核心"**，做**精确积分（含椭球间重叠）**
   - 其余图元构成"尾部"，按 **per-tile 深度序**排序混合（不是排序无关的平均）
   - 近似**被限制在尾部**；配套训练正则把不透明度**集中到核心图元**上
   - 相比 HT for Gaussians：核心**解析图元重叠**，尾部**有序**——即使核心不透明度很低也保持准确

3. **快速运动：每图元独立优化器时钟**
   - 运动内容以**完整 4D 形状 + 速度**密集初始化，置信度感知致密化（densification）适配到 4D
   - 只存活几帧的图元在训练中很少被观测，正则会把它淡化掉 → 给**每个图元自己的观测时钟**（Adam），短寿命图元不会在两次观测之间消失

### 效果

- 在 Neural 3D Video 与 SelfCap 两个基准上**全帧与运动区域 PSNR 均最高**
- 相比已有方法 **MSE 平均降低 > 10%**
- **训练约 1 小时 15 分**（Neural 3D Video）/ 约 30 分钟（SelfCap），基线多需 2 小时以上
- **渲染 252 FPS**（RTX 4090）
- 提供 **WebGL 移动端查看器**
- 含与 4D 高斯的**受控对比实验**（同一管线切换图元类型 / 渲染模式），可隔离每个近似带来的误差

---

## 技术方案

### 核心思想

传统精确体积渲染（**EVER**, Exact Volumetric Ellipsoid Rendering）证明了恒密度椭球可以按体积精确渲染（含重叠），但：
- **需要光线追踪器** → 优化耗时数小时、帧率极低
- **硬边图元** → 火焰/烟雾表现差
- 精确渲染的收益此前只在**静态场景**分析过，而 popping/flickering 在**视频**里最刺眼

4EVER 的关键观察：**不透明度绝大部分可以集中在每个像素最近的那几个图元上**（作者称之为 core share）。因此把精确计算**只花在核心上**，是"精确 vs 实时"这个取舍的解法。

### 关键技术

| 技术 | 说明 |
|------|------|
| **4D 椭球** | 时间切片退化为 3D 椭球 → 可闭式体积积分，兼顾动态与精确 |
| **Epanechnikov 密度剖面** | 软边（soft edge），闭合形式保持；单图元精确、重叠区二阶精确 |
| **混合透明度光栅化器** | core（KK 最近图元，精确积分含重叠）+ tail（per-tile 深度排序混合） |
| **核心不透明度正则** | 训练时把不透明度往近处图元集中，保证近似只落在尾部 |
| **每图元观测时钟** | 独立 Adam 时钟，防止短寿命图元被正则"抹掉" |
| **像素足迹/帧率自适应** | 抗锯齿内化进表示，消除 aliasing 与 flickering |

### 渲染管线

```
4D 椭球集合 {椭球 + Epanechnikov 剖面 + 时空自适应抗锯齿}
        ↓
光栅化（per-pixel）
        ├─ Core：KK 个最近图元 → 精确体积积分（含图元重叠）
        └─ Tail：其余图元 → per-tile 深度序排序混合（近似）
        ↓
体积视频帧（帧间时域抗锯齿由 4D 椭球时间切片保证）
```

---

## 实验结论

- **数据集**：Neural 3D Video（动态场景）、SelfCap（自捕获动态）
- **基线**：3DGS 动态变体族、Ex4DGS 等；受控对比覆盖 4D 高斯与 4D 椭球 × {全局排序、混合透明度排序、4EVER 模式}
- **结果**：
  - 全帧 PSNR 两个数据集均最高
  - 运动区域 PSNR 亦最高（基线在此处糊掉或丢失内容——如跳跃小狗的头部、镊子等）
  - MSE 相对已有方法平均 **> 10%** 降幅
  - 渲染 **252 FPS**（RTX 4090）
- **消融**：core 模式对所有图元类型都取得最高 PSNR，明显优于全局排序；HT 在椭球的运动区域明显落后（其顺序无关的 tail 在核心不透明度低时失效，本文的**有序 tail** 消除了这一依赖）

---

## 局限性

- 核心 KK 个图元之外仍是**近似**（排序混合），当尾部不透明度占比高时误差回升
- 训练仍需 **1 小时量级**，不是完全即插即用
- 依赖**高质量多视角同步视频**（体积视频的前提）
- 面向**动态场景重建**，不是从零模拟流体；烟火效果来自被记录的真实动态内容

---

## 流体渲染相关性

- **火焰与烟雾**：软边 Epanechnikov 剖面直接针对 EVER 硬边图元"表现火焰烟雾差"的缺陷设计——**本文是体积烟火渲染路线上少见地把"精确积分"落到实时的方案**
- **粒子/体积视频**：动态烟雾/蒸汽/水花的高动态范围录制 → 重建 → 实时渲染链路
- **与 FoamSurf（[[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]）互补**：FoamSurf 解决"介质参与任意光路"，4EVER 解决"动态体积图元的精确积分与时域稳定性"，两者都指向**烟火/水雾/水下体积效果的高保真实时渲染**

---

## 相关工作

- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]
- [[2026-03-11-GSSR-Gaussian-Set-Surface-Reconstruction]]
- [[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]]
- [[EVER / Exact Volumetric Ellipsoid Rendering]]

---

## 实现建议

- **实现难度**：**高**（自定义光栅化器 + 4D 图元解析积分 + 时空自适应抗锯齿，需 GPU 编程深度）
- **预期性能**：RTX 4090 上 252 FPS（单帧 4ms 内）；训练 30min–1.25h/场景
- **适用场景**：
  - ✅ 实时体积视频播放（VR/AR、全景视频）
  - ✅ 录制的烟火/水花/蒸汽效果的高保真回放
  - ✅ 需要消除 4DGS popping/flickering 的动态场景重建
  - ⚠️ 若目标是**程序化流体模拟**（而非重建），本文只提供渲染层
- **落地建议**：烟/雾/火焰的**动态 Gaussian/椭球资产**渲染，优先参考其"软边剖面 + 分层混合透明"管线
- **推荐度**：✅ **强烈推荐**（体积渲染 + 烟火方向）
