---
type: report
created: 2026-11-29
updated: 2026-11-29
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-2026, underwater, scattering-media]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 每日流体渲染论文搜索报告 — 2026-11-29

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-11-29 14:30 UTC（周日） |
| **检索源** | arXiv API（cs.GR 全量 recent + 15 组定向关键词查询）+ arXiv 全分类 abs 检索 + SIGGRAPH 2026 官网 |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering |
| **候选池** | cs.GR 最近 **400 篇**（2026-06 起）+ 定向关键词查询（fluid / water / smoke / fire / ocean / particle / volume rendering / ray marching / turbulence / cloud / foam / droplet / caustic 等 20+ 组） |
| **新增入库** | **5 篇** |

### ⚠️ 检索窗口说明（重要）

**严格的"最近 24 小时"窗口（2026-11-28 ~ 11-29）内没有新的 cs.GR 论文。**

原因：**2026-11-28 是周六、11-29 是周日，arXiv 不发布新批次公告**。经 API 核验，cs.GR 的最新提交日期为 **2026-11-25**（v1 提交 18:59 UTC），此后无任何新投稿记录。全分类 `abs:"fluid simulation"` 检索亦确认同样结论。

因此本次将窗口**扩展至 2026-11-02 ~ 2026-11-29**，并**优先选取此前未入库**的相关论文（已与知识库全文比对去重）。

**11-25 之前最近的 cs.GR 批次（无流体渲染直接命中）**：
`2611.34939` A Mesh for Every Moment / `2611.34894` Sim-to-Real 材质估计 / `2611.34284` ReMeDi / `2611.34223` AnyCam4D / `2611.34128` FoundSurface / `2611.33918` MöbiuString / `2611.33894` SIA / `2611.33824` 单目手部扫描

---

## 新增论文（5 篇）

### 1. 🟢 FoamSurf: A Voronoi-Surfel Representation for Differentiable Rendering

> [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]

- **arXiv** [2611.33462](https://arxiv.org/abs/2611.33462) | 2026-11-24 | cs.CV / cs.GR
- **作者**：Wilczyński, Farganus, Byrski, Tobiasz, Zieliński, Belter, Spurek
- **一句话**：**表面用平面高斯 surfel、介质用空间填充 Voronoi 单元**，单一可微分 ray tracer 沿**任意光线**（含反射/折射）统一合成——首次让介质真正参与全局光照传输，而非只做相机光线上的滤镜。
- **流体渲染相关点**：
  - 直接填补 3DGS 系的短板：**介质残留痕迹在仅表面渲染中可见 → 表面恢复不可靠**
  - 填补 Neural Field 系的短板：训练慢、难编辑
  - **共性缺陷修复**：两者原本只沿相机主光线评估介质，**反射/折射光路上的介质效应完全缺失**
  - 训练先验保持表面/介质解耦，**无需分割掩码**
  - 真实水下 / 合成场景 / 浓雾三组评测：图像质量与 SOTA 持平，**表面-介质分离精度领先**
  - 恢复出的组件可**独立移除 / 编辑 / 风格化**；支持插入网格物体并正确施加衰减与散射
- **可行性**：✅ **强烈推荐**——散射介质（尤其水下 + 倒影/折射）方向的首选参考实现

### 2. 🟢 Tornado4D: Physics-Guided 4D Gaussian Reconstruction of a Laboratory Tornado

> [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]

- **arXiv** [2611.31435](https://arxiv.org/abs/2611.31435) | 2026-11-23 | cs.CV / cs.GR
- **作者**：Yucheng Zhu, Maria J. Molina, Christopher Metzler
- **一句话**：用**已知围挡几何构造的旋转气流场先验**约束 4D 高斯的时间演化，从**稀疏单侧视频**重建实验室烟龙卷风——先验充当"虚拟第二视角"，补全完全不可见的结构。
- **流体渲染相关点**：
  - 直击流体动态重建的三重欠约束：视角相关外观 / 非刚性运动 / 未观测体积多解
  - 留出相机视角 NVS 精度**显著优于逐帧 3DGS 与视频式 4DGS**
  - 旋转场先验 = 涡旋类流体（龙卷风、烟旋、旋风柱）的**低成本虚拟多视角**
  - 已知容器几何是"免费"强先验，可迁移到水池 / 管道 / 烟囱 / 风洞
- **可行性**：✅ **推荐**——"物理先验补全不可见结构"思路可迁移到烟/水/雾稀疏多视角重建

### 3. 🔴 NIRJALA: Draining the Sea out of Gaussian Splatting with Three-Path Optics

> [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]

- **arXiv** [2611.23450](https://arxiv.org/abs/2611.23450) | v1 2026-11-17 / **v2 2026-11-24**
- **作者**：Latchan Chhetri, Aman Kumar
- **⚠️ 已被作者撤回**：撤回原因涉及**实验数据来源与授权问题**（第 4–5 节表格与图表），属投稿合规性问题。**其数值结果不可引用**，但方法学思想仍有效。
- **方法学要点（与数据无关，可借鉴）**：
  - **TRIVENI 三路径成像模型**：在直射透射 + 后向散射之外加入**范围饱和的前向散射项** → **证明反演增益在任意距离有界**（多数 GS 水下方法除以指数衰减透射率，导致增益无界增长）
  - **PRATIBIMBA 可逆物理锚定**：神经水体模型 ↔ 十参数物理模型双向绑定 → 场景内容无法"藏进"水里
  - **SAJALA 数据集**：30 场景 Blender Cycles 路径追踪的"有水/无水"配对 + 深度 + 法线（真值评测范式，可移植到雾/烟）
- **可行性**：⚠️ **方法思想可借鉴，论文本体不可直接引用**

### 4. 🟡 KAUSTics-Net: Diffusion-Based Through-Water UAV Restoration

> [[2026-11-29-KAUSTics-Net-Through-Water-UAV-Restoration]]

- **arXiv** [2611.03120](https://arxiv.org/abs/2611.03120) | 2026-11-02 | cs.CV
- **作者**：Scilla, Lopez, Johansen, Nieuwenhuis, McCabe（KAUST 系）
- **一句话**：浅水 UAV 成像的三重退化（**折射 + 焦散 + 波长相关衰减**）复原——1,280 参考块 / **12,800 退化观测**半合成数据集 + 像素域条件扩散网络。
- **流体渲染相关点**：
  - **半合成退化管线**（Blender 物理水面渲染 + 经验增强扩样）是构建流体/介质渲染评测集的实用套路
  - **焦散建模**对水下光斑与水面焦散光照模拟有直接参考
  - 数据集内 PSNR **31.715±0.439 dB** / SSIM 0.849 / LPIPS 0.145；跨数据集 Sea-Undistort 降至 **19.469 dB / SSIM 0.554** —— **泛化断崖是一个警示：物理合成 ≠ 真实成像**
- **可行性**：⚠️ **领域外相关**——本体是 2D 复原，价值在数据集构建范式与 sim-to-real 警示

### 5. 🟡 Spectrify: Framework for Hyperspectral Image Generation Using Computer Graphics

> [[2026-11-29-Spectrify-Hyperspectral-Spectral-Path-Tracing]]

- **arXiv** [2611.33042](https://arxiv.org/abs/2611.33042) | 2026-11-24 | cs.CV / cs.GR
- **作者**：Mamedov, Vladimirov, Dorogova, Khalfin, Ershov
- **一句话**：**"光谱跟随材质走"**——按材质类别分配实测反射光谱，Mitsuba 3 逐波长路径追踪全光传输；仅用合成 HSI 训练的网络在多数测试集上**优于用最大真实 HSI 数据集训练的网络**。
- **流体渲染相关点**：
  - **核心可迁移结论**：按**材质类别**分配光谱 vs 仅按**颜色**分配，**在每个测试集上都改善**迁移性能
  - → 直接映射到流体渲染：**流体介质的吸收/散射系数应绑定"介质类型"而非"视觉颜色"**——目前许多风格化烟雾/火焰着色按颜色手工指定吸收系数，是系统性误差源
  - 逐波长路径追踪是**色散、彩虹、水下波长相关衰减**的黄金标准路径
  - 开源 4,500 张 HSI + 代码 + **材质标注反射光谱库**
- **可行性**：⚠️ **作为工具/数据源推荐**（若做光谱流体渲染），本体非流体论文

---

## 会议论文核查结果

### SIGGRAPH 2026

- 官网 [s2026.siggraph.org/programs-events](https://s2026.siggraph.org/programs-events/) 可访问，但仅提供总览级节目页，**未公开逐篇论文清单**，无法做流体渲染主题的精确过滤。
- 通过 arXiv `abs:"SIGGRAPH Asia 2026"` 反查（60 篇），仅 1 篇命中流体相关关键词（`2610.04606` Sparse-View 4DGS，时区主题弱相关），且已于 10 月入库。

### SIGGRAPH Asia 2026 / DigiPro 2026

- 本轮 arXiv 新增中**无新的 SIGGRAPH Asia / DigiPro 流体论文**。
- 会议轨流体代表作（NanoVDB / Kora 等）此前已入库。

### arXiv 全分类补充检索

`abs:"fluid simulation"`（不限分类）最近命中：
- `2611.28387` (11-20) 液态载荷机器人规划的世界模型 — 偏机器人，非渲染
- `2611.12275` (11-09) SimpFlow: Transferable Pretraining for Fluid Dynamics via Simplified Physics — 物理侧，已在 caixin 域覆盖
- `2611.08665` (11-05) NanoVDB — 已入库

---

## 去重核验

| 论文 | 知识库状态 |
|------|-----------|
| SplashSplat (2609.20818) | 已入库（MOC + 10-14/10-17 日报） |
| FujinSplat (2609.06017) | 已入库（2026-09-12） |
| FieryGS (2605.00177) | 已入库（2026-05） |
| Make It Flow (2610.13860) | 已入库（2026-10-13） |
| FluidGen (2610.25660) | 已入库（11-09 / 11-10 日报） |
| NanoVDB (2611.08665) | 已入库（11-05 / 11-09 / 11-11 三份笔记） |
| Real-Time Volumetric Light Transport (2611.12103) | 已入库（11-10） |
| CTBakeGS / DiffusionShadow 等 | 已入库 |

---

## 今日技术观察

### 1. 散射介质从"渲染附属"升级为"一等公民"

FoamSurf 与 NIRJALA（撤回）共同指向一个趋势：**水体/雾/烟等参与介质正在从"相机光线上的单次衰减"走向"全局光照中的完整传输"**。这对实时管线是重大挑战——多数在线 3DGS 渲染器不支持任意光线，因此这类方法目前基本锁定在离线/准实时。

### 2. 物理先验正在成为动态流体重建的标配

Tornado4D（旋转场先验）+ NIRJALA（可逆物理锚定）代表同一思路的两面：**当数据欠约束时，用物理模型当正则项**，而不是让网络硬学。这比"端到端神经物理"更鲁棒、更易接入现有管线，也更容易解释失败案例。

### 3. 物理正确的代价：合成 ≠ 真实

KAUSTics-Net 的跨域性能断崖（31.7 dB → 19.5 dB）配合 Spectrify 的"材质类别优于颜色分配"结论，共同提醒：**流体渲染的 sim-to-real 瓶颈不在几何/运动，而在介质的光学参数标定**。若继续推进神经流体渲染，这应是最优先投入的方向。

---

## 后续跟踪建议

| 方向 | 追踪内容 |
|------|---------|
| **FoamSurf** | 是否有代码/实现开源；Voronoi 介质的渲染吞吐数据；与实时 3DGS 管线的集成方案 |
| **Tornado4D** | 旋转先验能否迁移到真实尺度龙卷风；非旋转类流体（烟、水、雾）的对应先验形式 |
| **NIRJALA** | 是否重新提交（v3）及数据授权问题的解决情况；TRIVENI 模型是否被独立复现 |
| **通用** | 实时可微分 ray tracing + 任意光线介质求交的硬件/引擎支持进展 |
| **开放问题** | 流体介质的"材质类别 → 光谱/吸收系数"标准库建设（目前是空白） |

---

## 相关条目

- [[00-MOC-流体渲染]] — 领域总览
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-11-29-KAUSTics-Net-Through-Water-UAV-Restoration]]
- [[2026-11-29-Spectrify-Hyperspectral-Spectral-Path-Tracing]]

## 标签
`#日报` `#流体渲染` `#散射介质` `#水下渲染` `#体积渲染` `#4D高斯` `#物理先验`
