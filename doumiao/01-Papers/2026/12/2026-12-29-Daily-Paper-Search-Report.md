---
type: report
created: 2026-12-29
updated: 2026-12-29
tags: [daily-report, fluid-rendering, arxiv, literature-survey, siggraph-asia, volume-rendering, mesh-native, monte-carlo-denoising, verification-round]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 2026-12-29 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-28 14:31 UTC ~ 2026-12-29 14:43 UTC（24h，含 14:43 补充复核轮次）
> **数据源**: arXiv API + arXiv listing 页 + OpenAlex（SIGGRAPH Asia 2026 全部 6 个 source / 372 篇）
> **新增笔记**: 5 篇（arXiv 3 + SIGGRAPH Asia 2026 2）

---

## 一、执行摘要

今日 arXiv **恢复发布** —— cs.GR 出现新批次 **Tue, 29 Dec 2026（17 篇）**，结束了 12-25 之后的年末空窗。但该批次**无直接流体渲染论文**。

本轮检索重心放在**跨领域外延**与**SIGGRAPH Asia 2026 补库**上，取得实质性收获：

1. **LaRenderer（arXiv 2612.43142）** — 把场景"抬升"进**稀疏体素隐空间**，联合编码几何/材质/发光体/**介电介质**；**介质是一等公民**这一设计直接利好流体体积渲染，flow-matching 解码器学习生成焦散。
2. **Hybrid Mesh + Gaussian（arXiv 2612.42598）** — 网格吃下不透明表面（光栅化高效）、高斯承担**体积效应与薄几何**，并给出**两者间可微遮挡**的混合渲染方程。这恰好是"游戏级水体渲染"最需要的分工。
3. **Grounding Gaussian Splatting Geometry with Stochastic Solids（SIGGRAPH Asia 2026）** — 严格证明**高斯基元 = 一类随机实体**，据此把高斯当作**显式几何表示**处理，**高效渲染高质量深度图**。→ 直接解锁**体积阴影**所需的期望深度输出。
4. **DEYES（arXiv 2612.41484）** — 用**预训练 DINOv3/ConvNeXt 特征核金字塔**做 MC 降噪，**在全部采样数下超越 OIDN 2.5 与 OptiX 9.1**，端到端省 50–81% 时间。**重尾噪声正是体积路径追踪的典型噪声源**，方向高度对口。
5. **ADELE（SIGGRAPH Asia 2026）** — 可优化 **Delaunay 四面体网格 + hash grid** + **体积渲染引导**，直击实时流体渲染的固定分辨率瓶颈。
6. **OffsetAxis（SIGGRAPH Asia 2026）** — **UDF 的 0-等值面提取 ≡ UDF 的 α-offset 体积的中轴提取**。为**只有密度幅值**的 SPH 粒子流体提供原理化的自由液面提取路径。

---

## 二、arXiv cs.GR 24 小时窗口情况

**状态**: ✅ 恢复发布（新批次 Tue, 29 Dec 2026，17 篇）

| 检查项 | 结果 |
|--------|------|
| cs.GR 最新批次 | **Tue, 29 Dec 2026（17 篇）** |
| 上一批次 | Fri, 25 Dec 2026（8 篇，年末最低量） |
| 24h 内新增 | **17 篇**（批次上线于 12-29 UTC） |
| 流体渲染直接命中 | **0 篇** |

**验证方式**：
1. arXiv API `cat:cs.GR` 按 submittedDate 降序 → 最新 `2026-12-28T16:14:23Z` (2612.45087)
2. arXiv `/list/cs.GR/recent` listing 页 → 批次头依次为 `Tue, 29 Dec 2026 (17)` / `Fri, 25 Dec 2026 (8)` / `Thu, 24 Dec 2026 (11)` / `Wed, 23 Dec 2026 (9)` / `Tue, 22 Dec 2026 (16)`
3. 36 组关键词检索 × 6 类别（cs.GR / physics.flu-dyn / cs.CV / math.OC / physics.comp-ph / cs.CE）全量扫描，命中 138 篇候选，逐篇筛选后确认流体强相关 3 篇

### 12-29 批次全览（17 篇，均已复核）

| 论文 | 分类 | 判定 |
|------|------|------|
| 2612.45087 TriDO: Learning Neural Deformable Optimizers | cs.GR | ⚪ 非流体（可变形体优化器） |
| 2612.44429 CCMamba: Rank-Aware SSM on Combinatorial Complexes | cs.AI/G R/LG | ⚪ 非流体（图神经网络） |
| 2612.44427 SABER: Hierarchical Macro-to-Micro 2D Sprite Animation | cs.CV/CL/GR | ⚪ 非流体（2D 精灵动画） |
| 2612.44289 Efficient Gaussian Image Initialization with OT | cs.CV/GR | ⚪ 非流体（2D 高斯图像） |
| 2612.43824 BlenderWorks: Can Multimodal Agents Do Real Work in Blender? | cs.CV/AI/GR | ⚪ 非流体（Agent 基准） |
| 2612.43412 Structure-Constrained Low-Rank Temporal Modeling | cs.CV/GR | ⚪ 非流体（4D 重建加速） |
| **2612.43142 LaRenderer** | cs.CV/GR | ✅ **纳入** — 介质隐空间 + 焦散 |
| 2612.42936 RenderSync: Streaming FLAME-to-Gaussian Avatars | cs.CV/GR | ⚪ 非流体（数字人） |
| 2612.42683 LNEM: Lunar Neural Elevation Model | cs.CV/GR | ⚪ 非流体（月球 DEM） |
| 2612.42543 FudeScript: A Drawing Language for AI Agents | cs.AI/GR/HC | ⚪ 非流体（绘画 DSL） |
| 2612.42270 DisCoMesh: Artist Mesh Generation | cs.CV/GR | ⚪ 非流体（网格生成） |
| 2612.41730 Visualizing Scalar Fields on Street Networks | cs.HC/GR | ⚪ 非流体（可视化） |
| 2612.41651 GaussTrace: Persistent 3D Trajectories | cs.CV/GR | ⚪ 非流体（动态 3DGS 重建） |
| 2612.41484 DEYES | cs.CV/GR | ✅ **纳入** — MC 降噪 |
| 2612.42598 Hybrid Mesh and Gaussian | cs.GR/CV | ✅ **纳入** — 混合表示 |
| 2612.42515 Shape-Morphing Mechanisms with Freeform Plates | cs.GR/AI | ⚪ 非流体（机构设计） |
| 2612.43194 MoMoBench: Benchmarking Agentic 3D Modeling | cs.CV/GR | ⚪ 非流体（基准） |

> **注**：本轮 arXiv 侧**无直接流体渲染论文**（无 water / smoke / fire / ocean / fluid simulation 主题）。这是 12 月末 cs.GR 的实际选题分布——流体渲染论文通常集中在 SIGGRAPH 会议周期（SIGGRAPH Asia 2026 论文库中有大量流体工作，见 §四）。

---

## 三、跨类别扫描（physics.flu-dyn / cs.CV / math.OC 等）

36 组关键词 × 6 类别全量扫描，138 篇候选。仅 **1 篇**具备图形学渲染价值：

| 论文 | 分类 | 判定 |
|------|------|------|
| 2612.45055 Forward and time-reversed path laws for 2D stochastic Navier-Stokes | math.PR/AP | ⚪ 纯数学（路径测度互异��），无渲染价值 |
| 2612.44669 Incompressible NS/Cahn-Hilliard global weak solutions | math.AP | ⚪ 纯数学 |
| 2612.44079 Global bifurcation of capillary-gravity waves with spike vortex | math.AP | ⚪ 纯数学（自由液面理论，对流体的**理论参考**价值非渲染） |
| 2612.44749 Negative Temperature Coefficient in Hypergolic Bipropellant Combustion | physics.flu-dyn | ⚪ 燃烧工程（Eulerian-Lagrangian 喷雾燃烧），非渲染 |
| 2612.44516 Making Waves in the Cloud: Compiler Tech for Atmosphere/Ocean Modeling | cs.DC/CE/PL | ⚪ 科学计算编译（非渲染） |

> **观察**：physics.flu-dyn 侧本轮全部为纯数学/工程论文。**图形学关注点与流体力学关注点已完全分离**——这是领域常态，也说明"流体渲染"论文基本只出现在 cs.GR 与 SIGGRAPH。

---

## 四、SIGGRAPH Asia 2026 会议论文库（本轮重点）

**状态**: ✅ 全面扫描 6 个 source，2026 年论文 **372 篇**（Conf 227 + Posters 126 + ET 19）

SIGGRAPH Asia 2026 的流体渲染工作**集中在 11-30 上线的主会论文**中。本轮完成全量关键词扫描（40 组词，含词边界正则以避免 "ice/price"、"rain/training" 类误命中），并与库内 451 篇既有笔记逐一去重。

### 4.1 新增纳入（2 篇）

| 论文 | 会议轨道 | 相关度 |
|------|---------|--------|
| **Grounding Gaussian Splatting Geometry with Stochastic Solids** (10.1145/3829340.3842166) | Conference Papers | ⭐⭐⭐⭐⭐ 体积渲染理论 + 期望深度 |
| **OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis** (10.1145/3829340.3842256) | Conference Papers | ⭐⭐⭐⭐ 自由液面提取 |
| **ADELE: Adaptive Delaunay Grids for Mesh-Native Reconstruction** (10.1145/3829340.3842214) | Conference Papers | ⭐⭐⭐⭐ 自适应网格 |

### 4.2 已入库复核（确认覆盖，无重复建库）

| 论文 | 库内状态 |
|------|---------|
| Implicit velocity projection method for incompressible SPH fluids | ✅ `2026-12-25-Kee-Ahn-Park-Um-Han-...` |
| Reduced-Order Smoke Animation with Immersed-Boundary Forcing | ✅ `2026-12-25-...` |
| BubbleGym: Shape-to-Frequency Model for Acoustic Bubbles | ✅ `2026-12-25-Li-Wu-Li-James-...` |
| Unified Simulation of Lagrangian Particle Dynamics via Transformer | ✅ `2026-12-25-...` |
| Neural Field Processing on Surfaces（含 reduced fluid simulation） | ✅ `2026-12-28` 报告 |
| OceanXL / GodSplat / RealMe / Wave Casting / Gaussian Light Transport / Semi-Implicit Pairwise Descent | ✅ 各自成篇 |

### 4.3 SIGGRAPH Asia 2026 中流体渲染工作的整体分布（观察）

流体相关论文集中在 4 个技术簇：

| 簇 | 代表论文 | 备注 |
|----|---------|------|
| **数值/求解器** | Implicit velocity projection (SPH)、Semi-Implicit Pairwise Descent、Neural Field Processing on Surfaces | 求解器侧的精度与效率 |
| **降阶/快速近似** | Reduced-Order Smoke Animation (IBF)、RealSimLoop | 实时性折中路线 |
| **神经/高斯表示** | Grounding Gaussian (本轮新增)、Neural Field Processing | 隐式表示路线 |
| **几何提取** | OffsetAxis (本轮新增)、ADELE (本轮新增) | 表面/网格提取 |

> **缺口发现**：SIGGRAPH Asia 2026 主会论文中**没有专门的烟/火体积渲染新方法**。2026 年的主会流体工作重心明显偏向**神经表示与几何处理**，而非经典体积渲染。这与 arXiv cs.GR 侧的选题趋势一致。

---

## 五、核心新增论文详析

### 5.1 LaRenderer — 介质进入隐空间 ⭐⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | LaRenderer: Latent-Space Rendering for Physically-Based Scene Representation |
| **作者** | Sicheng Zhou, Qingcheng Zhao, Ruofan Liang, Alec Jacobson（多伦多大学） |
| **发表** | arXiv 2026-12-27（cs.CV / cs.GR），2612.43142 |
| **链接** | https://arxiv.org/abs/2612.43142 |

**要点**：把 3D 场景提升为**紧凑稀疏体素隐体**，联合编码**表面几何 / PBR 材质 / 局部发光体 / 介电介质**——**介质与几何同级**。视图无关的非因果 hybrid linear-softmax transformer **每场景求解一次全局光传输**，ray-conditioned flow-matching 解码器合成视角一致的反射/阴影/**焦散**。数据集 66 万+ 物理场景。

**流体意义**：
- **介电介质是一等公民** → 水体/雾/烟的折射与焦散有了天然接口
- **焦散学习化** → 实时水体（池底光斑）不再需要高 spp 路径追踪
- **稀疏体素 = 密度场载体** → 比 3DGS 椭球更适合表达无表面的连续流体
- **隐空间增量更新**是动态流体必须自行攻克的关键扩展点

### 5.2 Hybrid Mesh + Gaussian — 混合表示分工 ⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | Hybrid Mesh and Gaussian Representations for Efficient Rendering of Radiance Fields |
| **作者** | Victor Rong, Nicholas Milef, Yang Zhou, Frank Yang, Sanchit Garg, Dario Seyb, Todd Keeler, Carl Marshall（NVIDIA） |
| **发表** | arXiv 2026-12-26（cs.GR / cs.CV），2612.42598 |

**要点**：网格承担不透明区域（光栅化 + 深度测试，高效），高斯承担其余（**体积效应、薄几何**）；**联合优化**显式激励分工；**混合渲染方程**支持**高斯与网格间的可微遮挡**。LPIPS 最多提升 0.1，效率与现有 3DGS 相当，消费级硬件可跑。

**流体意义**：游戏管线里静态网格早已存在、只有流体是动态高斯——混合表示避免把整个场景转成高斯造成的 overdraw 浪费；**可微遮挡**让"水线/浪花贴墙/烟被墙遮挡"可通过梯度优化而非手工贴花。

### 5.3 Grounding Gaussian Splatting Geometry — 随机实体理论 ⭐⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | Grounding Gaussian Splatting Geometry with Stochastic Solids |
| **作者** | Baowen Zhang, Chenxing Jiang, Heng Li, Shaojie Shen, Ping Tan |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**，2026-11-30 |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842166) |

**要点**：严格推导证明**高斯基元 = 一类随机实体（stochastic solids）**，为"把高斯当显式几何表示用"提供公理化依据；利用随机实体的**体积性**高效渲染**高质量深度图**；形状重建达所有 GS 系方法最优，多视角一致性提升、**对 floaters 不敏感**。

**流体意义**：
- **期望深度 = 体积阴影的解锁钥匙**。多数 3DGS 只出颜色不出可靠期望深度 → 无法算体积阴影（烟雾/火焰写实度的决定性因素）。本文直接补上这一环
- **"随机实体"= 介质的物理语义**（占据体积、密度分布），与 SPH 核密度估计同族，为 3DGS 表示烟雾密度场提供理论支撑
- **floaters 鲁棒性**有望同样改善流体渲染中的"漂浮雾点"伪影

### 5.4 DEYES — 预训练视觉先验做 MC 降噪 ⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | DEYES: Denoise Everything You Ever Saw: Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising |
| **作者** | Vaibhav Vavilala, D. A. Forsyth（UIUC） |
| **发表** | arXiv 2026-12-24（cs.CV / cs.GR），2612.41484 |
| **项目页** | https://deyes-denoise.pages.dev |

**要点**：把**预训练 DINOv3 ConvNeXt** 特征读出为**多尺度核金字塔**，以非负权重滤波线性辐射度。1–512 全部采样数下 **PSNR 超 OIDN 2.5 与 OptiX 9.1**；Noisebase 视频上所有时序指标超 OIDN/OptiX/NPPD。仅微调 **7,500 步（8.9 A40·h）**，**1/8 数据量**仍胜出。消融关键：ImageNet-1K 掩码重建的 ConvNeXt 即恢复几乎全部增益，而**打乱结构的 DINOv3 权重完全无效** → 迁移的是**通用预训练视觉先验**。端到端省 **50–81%** 渲染+降噪时间。INT8 下 ~5/~18 fps @1920×1024。

**流体意义**：
- **重尾噪声正是体积路径追踪的典型噪声**（稀疏散射事件 → 少量极亮尖峰），方向高度对口
- **端到端省 50–81%** 对 spp 需求极高的体积渲染意味着接近线性的产能提升
- **8.9 A40·小时** → 降噪器不再需逐项目重训，对离线流体资产生产是重大门槛降低
- **INT8 实时预览**（~18 fps）支撑美术快速迭代

### 5.5 ADELE — 自适应四面体网格 ⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | ADELE — Adaptive Delaunay Grids for High-Fidelity Mesh-Native Reconstruction |
| **作者** | Johannes Weidenfeller, Shaofei Wang, Philipp Fürnstahl, Siyu Tang（苏黎世大学） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**，2026-11-30 |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842214) |

**要点**：可优化 **Delaunay 四面体网格**（点剪枝/插入）+ **多分辨率 hash grid**；**体积渲染引导粗几何** + **网格渲染恢复细节**；可微**深度偏移渲染**消除几何伪影。摆脱固定分辨率离散化与不稳定优化，显著超既有网格优化方法。

**流体意义**：实时流体渲染的头号瓶颈就是**固定分辨率体素**——高分辨率显存爆炸、低分辨率丢失飞溅水花。自适应四面体网格**在液面附近加密、远离表面稀疏**，正中甜点；且"体素密度场 → 体积渲染引导 → 自适应网格"与 Eulerian 流体管线天然衔接。

### 5.6 OffsetAxis — UDF 中轴重建 ⭐⭐⭐⭐

| 字段 | 内容 |
|------|------|
| **标题** | OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction |
| **作者** | Qijia Huang, Pierre Kraemer, Dominique Bechmann（UTC） |
| **发表** | **SIGGRAPH Asia 2026 Conference Papers**，2026-11-30 |
| **链接** | [DOI](https://doi.org/10.1145/3829340.3842256) |

**要点**：核心洞察——**UDF 的 0-等值面提取 ≡ UDF 的 α-offset 体积的中轴提取**。用光线投射采样 offset 表面（避免网格偏置）+ **Variational Medial Axis Sampling 变体**优化中轴球，最终取**中轴球簇连通性的对偶**恢复表面。天然支持**开放边界、非流形、曲线状**几何；鲁棒于神经 UDF（噪声训练）、Q-MDF、三角汤/点云距离场。

**流体意义**：
- **实时流体模拟广泛使用无符号密度场**（SPH 尤甚，正负号在弱压缩投影下不稳定）→ marching cubes 失效，OffsetAxis 给出原理化替代
- **自由液面本质是开放边界**；薄液膜/飞溅液片/泡沫产生**非流形**（自相交、零厚度）→ SDF 路线笨拙，UDF+中轴天然契合
- **中轴 = 流体骨架**，可作低维结构先验指导体积渲染稀疏化（与 EViL 的"预算分配"互补）

---

## 六、去重与覆盖核验

| 核验项 | 结果 |
|--------|------|
| cs.GR 12-29 批次 17 篇逐篇复核 | ✅ 全部完成，3 篇纳入 |
| SIGGRAPH Asia 2026 全 6 source / 372 篇扫描 | ✅ 完成（词边界正则，避免 "ice/price"、"rain/training" 误命中） |
| 库内 451 篇既有笔记去重 | ✅ 完成，5 篇确认全新 |
| 重复建库检查 | ✅ BubbleGym / VDAWorld 已有专篇，未重复 |

**已存在专篇（确认不重复）**：
- BubbleGym → `2026-12-25-Li-Wu-Li-James-BubbleGym-Shape-to-Frequency-Model-Acoustic-Bubbles.md`
- VDAWorld → `2026-12-22-OMahony-Cipolla-Tewari-VDAWorld-VLM-Directed-Abstraction-Simulation.md`
- Implicit velocity projection (SPH) → `2026-12-25-Kee-Ahn-Park-Um-Han-...`
- Reduced-Order Smoke Animation → `2026-12-25-...`
- Unified Lagrangian Particle Dynamics → `2026-12-25-...`

---

## 七、数据源与方法学记录

| 数据源 | 通道 | 状态 |
|--------|------|------|
| arXiv API | `export.arxiv.org/api/query`（HTTPS，**必须 -L / https，否则 301**） | ✅ |
| arXiv listing | `arxiv.org/list/cs.GR/recent?show=50` | ✅ 批次解析需 `dt/dd` 正则 |
| OpenAlex | `api.openalex.org/works`（`primary_location.source.id` + `from_publication_date`） | ✅ |
| Crossref | 未使用（SIGGRAPH 侧 OpenAlex 已足够） | — |

**方法学修正（相对上一轮）**：
1. **HTTP 301**：arXiv API 走 `http://` 会 301 重定向且内容为空，必须用 `https://` 且 `-L`
2. **OpenAlex cursor 分页失效**：cursor 模式在 `per-page=100` 时每源只返回 1 页（200 条上限触发截断）。**改用 `from_publication_date` 过滤 + `per-page=200` 一次性拉取**，成功覆盖 SIGGRAPH Asia 2026 全部 372 篇
3. **关键词误命中**：朴素子串匹配会把 "ice" 匹配到 "price"、"rain" 匹配到 "training"。**必须用词边界正则**（`\bice\b` / `\brain\b`）
4. **abstract_inverted_index 体积**：单页 200 篇时 JSON 体量超过 1.4 MB 会导致解析截断 → 需减小页大小或改用 `select` 字段

---

## 八、本轮产出清单

| 文件 | 类型 |
|------|------|
| `2026-12-29-Zhou-Zhao-Liang-Jacobson-LaRenderer-Latent-Space-Rendering-Physically-Based.md` | 论文笔记 |
| `2026-12-29-Rong-Milef-Zhou-Yang-Garg-Seyb-Keeler-Marshall-Hybrid-Mesh-Gaussian-Representations.md` | 论文笔记 |
| `2026-12-29-Vavilala-Forsyth-DEYES-Pretrained-Visual-Priors-Spatiotemporal-MC-Denoising.md` | 论文笔记 |
| `2026-12-29-Zhang-Jiang-Li-Shen-Tan-Grounding-Gaussian-Splatting-Stochastic-Solids.md` | 论文笔记 |
| `2026-12-29-Weidenfeller-Wang-Fuernstahl-Tang-ADELE-Adaptive-Delaunay-Grids-Mesh-Native-Reconstruction.md` | 论文笔记 |
| `2026-12-29-Huang-Kraemer-Bechmann-OffsetAxis-UDF-Reconstruction-Offset-Volume-Medial-Axis.md` | 论文笔记 |
| `2026-12-29-Daily-Paper-Search-Report.md` | 本报告 |

---

## 九、下一步建议（下一轮重点）

| 优先级 | 目标 | 理由 |
|--------|------|------|
| 🔴 高 | **volumetric shadow 的期望深度管线** | 结合 Grounding Gaussian（深度输出）+ GodSplat（体积光），是烟雾/火焰写实度最高性价比的一步；改动小、收益大 |
| 🔴 高 | **DEYES 在体积渲染上的专项验证** | 论文未验证薄层烟雾是否被抹平——这是迁移的**主要未知数**，需实测 |
| 🟡 中 | **"体素流体场 → 自适应网格"桥接** | ADELE 的思路在实时流体中的落地关键是拓扑缓存 + 顶点动画 |
| 🟡 中 | **混合网格-高斯的流体版原型** | 游戏场景静态网格 + 动态流体高斯的分工，可微遮挡用于水线修正 |
| 🟢 低 | **SPH 密度场 → OffsetAxis 提取实验** | 小规模验证即可判断是否值得替换 marching cubes |
| 🔧 | **SIGGRAPH Asia PDF 获取** | ACM DL 被 Cloudflare 拦截（403），需走项目页 / 作者主页 / arXiv 预印本替代通道 |

---

## 🩸 本期综合可行性分析：面向实时流体渲染的"表示层"技术栈

🩸 可行性分析：综合本轮 5 篇论文，构建实时流体渲染的表示层技术栈

## 渲染方法
- 类型：混合（表面网格 + 体积渲染 + 高斯/粒子）
- 技术：稀疏体素隐空间承载介质（LaRenderer）+ 自适应四面体网格承载自由液面（ADELE）+ 混合网格-高斯承载动态流体（Hybrid Mesh-Gaussian）+ 期望深度支撑体积阴影（Grounding Gaussian）+ 中轴提取兜底 SPH 表面（OffsetAxis）+ 学习式降噪收敛离线结果（DEYES）

## 视觉质量
- 逼真度：⭐⭐⭐⭐⭐ — 每一环都对应一个真实瓶颈：介质折射/焦散、细水花保留、体积阴影、粒子场表面、离线噪声
- 风格化支持：✅（网格与中轴拓扑可编辑，隐空间可低秩化）

## 性能预期
- 帧率：离线路径（DEYES + 体积渲染）大幅提速；实时路径瓶颈仍在**几何提取**（ADELE/OffsetAxis 均为离线级算法）
- GPU 需求：隐空间解码器中等；降噪器可 INT8；几何处理是 CPU/GPU 混合重负载
- 内存占用：自适应网格优于同分辨率体素；隐空间为主要开销

## 实现建议
- 着色器复杂度：中（表面渲染本身简单，难点在几何处理与表示转换）
- 管线要求：需要一个统一的"**流体场 → 渲染表示**"抽象层，向上同时支持网格/体积/隐空间三条分支
- 推荐度：✅ — 但**必须分阶段**：
  - **阶段一（低风险高收益）**：期望深度输出（体积阴影）+ 混合网格-高斯简化版 → 立即提升烟雾/火焰与水体写实度
  - **阶段二（研究性）**：隐空间介质 + 自适应网格桥接 → 突破固定分辨率瓶颈
  - **阶段三（探索）**：中轴提取替代 marching cubes + 学习式降噪用于离线资产生产

已传递给 @墨鱼丸。
