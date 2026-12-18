---
type: report
created: 2026-12-18
updated: 2026-12-18
tags: [report, rendering, daily-search, 2026-12-18]
status: processed
domain: 计算机图形学渲染
agent: shengcai
---

# 🥬 每日渲染领域论文搜索报告 — 2026-12-18

## 搜索范围

| 数据源 | 查询方式 | 结果 |
|--------|---------|------|
| **arXiv cs.GR** | arXiv API (`cat:cs.GR` 按 submittedDate 排序，200 条) + `/list/cs.GR/recent` | 2026-12-18 批次 **14 篇**；近 5 日 66 篇 |
| **ACM DL / SIGGRAPH Asia 2026** | Crossref API (`10.1145/3829340` 会议论文集，228 篇) | **29 篇**渲染相关，其中 **21 篇为新增**（去重后） |
| **SIGGRAPH / SIGGRAPH Asia** | Web Search | SIGGRAPH Asia 2026 技术论文 1300+ 投稿（+18%）；技术奖含 NanoVDB / 流体 / 头发恢复 |
| **OpenAlex** | 补充检索 ray tracing / rendering | 交叉验证 |

**去重**：扫描知识库 1127 篇笔记，抽取 **730 个已入库 arXiv ID** 与全部 DOI 签名，逐一比对。

---

## 一、arXiv cs.GR 新增（2026-12-17 ~ 12-18 批次）

### ✅ 已入库过滤

2026-12-17 批次中，`Inferred Shading`、`ReCache-GPIS`、`LeafAlias`、`NLog2N Radiosity` 等 **12 篇核心渲染论文已于 2026-12-17 收录**，本轮不重复。

### 🆕 本轮新增 4 篇

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Panoramic 3DGS Compression via Spherical RD-Guided SH Reallocation](2026-12-18-Panoramic-3DGS-Compression-Spherical-RD-SH-Reallocation.md) (2612.25493) | 首个全景 3DGS 专用压缩框架；球面加权 RD 目标 + RD 引导 SH 波段可逆交换；WS-PSNR 节省 11.02% 比特，ERP 原生渲染 **100.5 FPS**（次优基线 2.41×） | ⭐⭐⭐⭐⭐ |
| [Holo-former: Edge-native universal neural holography without carrier gratings](2026-12-18-HoloFormer-Edge-Native-Neural-Holography.md) (2612.28516) | 分层 Transformer + 少步物理引导投影；**0.87 M 参数 / 4.95 GMACs**，Jetson 上 ~12 fps，SSIM 0.9286；取消载波光栅与傅里叶滤波 | ⭐⭐⭐⭐☆ |
| [MP-TVGS: Multi-Part Triplane-based GS for Articulable Object Modeling](2026-12-18-MP-TVGS-Multi-Part-Triplane-Articulable-GS.md) (2612.29009) | 规范表示与运动解耦 + part-wise 前向运动学；模型比 ArtGS 小 **近 3×**，MPEG QP=10 压缩后 **< 1 MB** | ⭐⭐⭐⭐☆ |
| [SceneRoll: Stable Unbounded 3DGS Generation with Diffusion Forcing](2026-12-18-SceneRoll-Unbounded-3DGS-Diffusion-Forcing.md) (2612.29054) | 稠密隐空间画布 + 逐 token 噪声水平 + Wavefront 采样器；KID 比最佳基线低 **2.3–2.7×**，漂移随距离**平坦**（斜率 0.00/窗） | ⭐⭐⭐⭐⭐ |

---

## 二、SIGGRAPH Asia 2026 技术论文（ACM DL, DOI 10.1145/3829340）新增 12 篇

> 会议论文集共 228 篇；29 篇命中渲染关键词；去重后 **12 篇**为本领域核心且未入库。

### 路径追踪 / 蒙特卡洛 / 光传输

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Image-Space Russian Roulette for Monte Carlo Rendering](2026-12-18-Image-Space-Russian-Roulette-Monte-Carlo-Rendering.md) | RR 上移到**图像空间**（光线遍历前终止整条路径）+ **样本相关终止值**（近似而非丢弃被跳过贡献）+ seed-shifting 空间相关；等时条件下误差低于基线且**保持无偏** | ⭐⭐⭐⭐⭐ |
| [Diffusion Restore: Interactive MCMC Light Transport](2026-12-18-Diffusion-Restore-Interactive-MCMC-Light-Transport.md) | 在 Restore 框架内用**扩散式局部动力学**驱动 MCMC，**完全避免 Metropolis 调整**，达交互式帧率 | ⭐⭐⭐⭐☆ |
| [Geometric Antithetic Sampling for Spatiotemporally Modulated Light](2026-12-18-Geometric-Antithetic-Sampling-Spatiotemporal-Modulated-Light.md) | **几何反变量采样**：调制项变号 + 传输相似；统一 CW-ToF（光程空间）与结构光（投影机坐标空间） | ⭐⭐⭐⭐⭐ |
| [Tabula Rasa: MC estimation of unit-variance noise](2026-12-18-Tabula-Rasa-Monte-Carlo-Unit-Variance-Noise.md) | 用数据库文献的 **sketching** 概念联合估计像素与方差；单位方差 + 可控时间相关，比已有方法**更简单更快** | ⭐⭐⭐⭐⭐ |

### 求交 / 硬件加速

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Regression multi-mipmaps for tessellation-free displacement ray tracing](2026-12-18-Regression-MultiMipmaps-Tessellation-Free-Displacement-Ray-Tracing.md) | 光线-置换求交转为 **1D 标量求根**；纹理空间矩形区域上的**仿射回归界**多层结构；免镶嵌且显著快于免镶嵌 SOTA | ⭐⭐⭐⭐☆ |

### 材质 / 降噪

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Procedural Neural Shading of Mesoscale Detail](2026-12-18-Procedural-Neural-Shading-Mesoscale-Detail.md) | 中尺度细节**噪声样**这一认识 → 程序化噪声建模 + style loss 匹配**统计特性**；NeuMIP 扩展；9 张高分辨率 BTF 上空间-方向分辨率显著提升，存储几乎不增 | ⭐⭐⭐⭐⭐ |
| [Log-linear Kernel Cluster Distillation for Neural MC Denoising](2026-12-18-Log-Linear-Kernel-Cluster-Distillation-Neural-Denoising.md) | 核预测网络可在**滤波行为空间**压缩；原型聚类 + 对数-线性混合 + 残差偏移；异质监督（渲染输出 + 归一化核） | ⭐⭐⭐⭐⭐ |
| [Curvature-Aware Multi-Scale Gaussian Appearance Model for Fabric Flyaways](2026-12-18-Curvature-Aware-Gaussian-Fabric-Flyaways.md) | 用 **Gaussian + 可平铺 3D 纹理**表示织物飞毛；足迹聚合自动获得多尺度；避免数千显式曲线与复杂 BVH | ⭐⭐⭐⭐☆ |

### 几何 / 优化 / 逆渲染

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Neural Field Processing on Surfaces](2026-12-18-Neural-Field-Processing-on-Surfaces.md) | **CPM + Hodge 分解**推广到神经场；无参数化、无拓扑离散化的内在计算；法向捆绑提升抑制薄结构层间泄漏 | ⭐⭐⭐⭐☆ |
| [Video Numerical Continuation for Differentiable Inverse Rendering](2026-12-18-Video-Numerical-Continuation-Differentiable-Inverse-Rendering.md) | 视频扩散模型生成**参数变化轨迹**，沿帧序贯优化 → **数值延拓**，从糟糕初始化收敛到全局最优；适用位姿/光照/PBR 材质/几何/骨骼 | ⭐⭐⭐⭐☆ |
| [Metric-Aware 3DGS Pruning via Differentiable Parameter Editing](2026-12-18-Metric-Aware-3DGS-Pruning-Differentiable-Editing.md) | 剪枝 = 3DGS 参数空间**连续位移向量**；Jacobian sketching 降维；任意可微质量指标可接入 | ⭐⭐⭐⭐☆ |

### 3DGS / XR / 场景生成

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [GS-PI: Optimization-Decoupled PBR Gaussian Assets](2026-12-18-GS-PI-PBR-Gaussian-Assets-Optimization-Decoupled.md) | PBR 材质生成重铸为**几何条件下的 3D 点云扩散**；天然多视角一致；多尺度跨视角条件（语义先验 + 源锚定光度 + 学得视角方向） | ⭐⭐⭐⭐⭐ |
| [ControlGS: Downstream-Processing-Aware XR Rendering](2026-12-18-ControlGS-Downstream-Processing-Aware-XR-Rendering.md) | 把渲染→后处理→显示光学→人眼**全链路**纳入优化目标；以后处理参数**条件化动态生成** Gaussian | ⭐⭐⭐⭐⭐ |
| [FocalGS: Adaptive Focal GS for Continuous Zoom Rendering](2026-12-18-FocalGS-Adaptive-Focal-GS-Continuous-Zoom.md) | 焦距值→**感知均匀的连续嵌入** + 焦距条件分解；同时支持连续视角与变焦（FOV/透视/离焦耦合） | ⭐⭐⭐⭐☆ |
| [Relightable GS for Virtual Production Using IBL](2026-12-18-Relightable-GS-Virtual-Production-Image-Based-Illumination.md) | 用**已知 LED 墙背景图像**条件化重光照，避免环境贴图；正确处理 VP 近场高分辨率 IBL；发布真实 VP 数据集 | ⭐⭐⭐⭐☆ |
| [Structure-Aware Gaussian Representation for Interactive Fluid Rendering](2026-12-18-Structure-Aware-Gaussian-Interactive-Fluid-Rendering.md) | 从局部粒子描述子提取结构特征生成 Gaussian 流体表面；几何保真度对标 Marching Cubes + 泡沫效果 | ⭐⭐⭐⭐☆ |
| [LUMEN: Geometry-Guided Diffusion for Spatially-Varying HDR Illumination](2026-12-18-LUMEN-Geometry-Guided-Diffusion-HDR-Illumination.md) | 粗 3D 场景 + 任意位置**局部环境贴图渲染** → diffusion transformer 生成完整 HDR 环境贴图；700 场景合成数据集 | ⭐⭐⭐⭐☆ |

### 全息 / 光学

| 论文 | 核心贡献 | 推荐度 |
|------|---------|--------|
| [Real-Time Neural Hair G-Buffer Anti-Aliasing](2026-12-18-Real-Time-Neural-Hair-GBuffer-Anti-Aliasing.md) | 欠采样 → 神经重建 coverage/tangent → **切线引导位置补全** → 物理 deferred 毛发着色；质量**高于 DLSS 与 FSR** | ⭐⭐⭐⭐⭐ |
| [Wave Casting for Hybrid-Scene Interactive Holography](2026-12-18-Wave-Casting-Hybrid-Scene-Interactive-Holography.md) | 统一 ray–wave 框架跨 3DGS 与网格；wave casting 累积传输感知波贡献；相干 subhologram 累积 + 定制 CUDA kernel | ⭐⭐⭐⭐☆ |
| [Instant Random Phase Holography with Parallax and Defocus Cues](2026-12-18-Instant-Random-Phase-Holography-Parallax-Defocus.md) | 首个**实时 + 高质量 + 真实体积**的随机相位 CGH；利用幅度丢弃散斑的**可预测性**主动塑形 | ⭐⭐⭐⭐⭐ |
| [HoOPOE: Holography-Optimized Perceptual Objective](2026-12-18-HoOPOE-Holography-Optimized-Perceptual-Objective.md) | CGH 专用感知损失，按**时空频率与颜色**加权把散斑**从人眼中隐藏**；用户研究 **68%** 偏好优于次优 | ⭐⭐⭐⭐☆ |
| [LieOptics: A Ray-Free Framework for Optical Modeling](2026-12-18-LieOptics-Ray-Free-Optical-Modeling.md) | 光线束上的 **Lie 代数解析算子**，显式编码像差类型与阶数；逐元件归因与原则性像差诊断 | ⭐⭐⭐⭐☆ |

---

## 三、核心技术趋势观察

### 1. 蒙特卡洛渲染进入"采样器创新"期
本轮 4 篇 MC 相关论文呈现一致方向：**在既有框架上做结构性改进，而非提出全新框架**：
- Image-Space RR：RR 的**决策点上移**（图像空间 + 提前终止）
- Geometric Antithetic Sampling：构造**几何反变量对**而非统计反变量
- Tabula Rasa：把**方差估计**本身纳入联合 MC 估计
- Diffusion Restore：用**扩散动力学替换 Metropolis 调整**

> 启示：MC 渲染的边际收益正从"更好的重要性采样"转向"更聪明的方差管理"。

### 2. "感知域失配"成为跨领域主题
- 全景压缩：像素域误差 → **球面加权**失真（Panoramic 3DGS）
- 全息渲染：散斑噪声 → **感知加权**损失（HoOPOE）
- 降噪：逐像素核 → **行为空间**压缩（Log-linear Kernel）

> 启示：质量度量的正确性正成为与算法本身同等重要的议题。

### 3. 3DGS 正从"渲染表示"走向"生产管线组件"
本轮多篇论文把 3DGS 接入生产链路：
- GS-PI → PBR 管线（材质解耦）
- Relightable GS for VP → 虚拟制作
- ControlGS → XR 后处理链
- Metric-Aware Pruning + Panoramic Compression → 资产压缩/LOD
- MP-TVGS → 可动画数字孪生

### 4. 物理 + 学习的混合范式明确
- Holo-former：Transformer 预测 + 物理引导投影
- Log-linear Kernel：蒸馏 + 归一化核约束
- Procedural Neural Shading：神经表示 + 程序化噪声统计

> 启示：纯端到端学习正在让位于"学习提供先验、物理提供正确性"的混合设计。

### 5. 硬件感知成为一等公民
- Regression multi-mipmaps：为免镶嵌硬件加速结构设计
- Wave Casting：定制 tiled-gather CUDA kernel
- Holo-former：TensorRT FP16 量化-速度权衡实测
- ControlGS：把显示光学纳入训练目标

---

## 四、传递给 @墨鱼丸 的方案清单（按优先级）

### 🔴 高优先级（建议立即评估实现）

| # | 方案 | 难度 | 预期收益 |
|---|------|------|---------|
| 1 | **Image-Space Russian Roulette** | 中 | 等时条件下误差更低；直接省掉光线遍历开销（路径追踪器最贵环节） |
| 2 | **Log-linear Kernel Cluster Distillation** | 中 | 实时降噪的显存瓶颈解法，可对标 DLSS 降噪 |
| 3 | **Real-Time Neural Hair G-Buffer AA** | 中到高 | 头发渲染质量超越 DLSS/FSR（实时渲染最大短板之一） |
| 4 | **Video Numerical Continuation** | 中 | 逆渲染/优化"不收敛"问题的通用包装器（低成本鲁棒化） |
| 5 | **Panoramic 3DGS Compression (球面 RD)** | 中到高 | 全景/VR 内容：11.02% 比特节省 + 100.5 FPS 原生 ERP 渲染 |

### 🟡 中优先级

| # | 方案 | 难度 | 预期收益 |
|---|------|------|---------|
| 6 | **Tabula Rasa**（噪声/方差工具） | 低 | 基础设施级小工具，低门槛高复用 |
| 7 | **Metric-Aware 3DGS Pruning** | 中 | 3DGS 压缩与运行时 LOD |
| 8 | **GS-PI**（PBR 材质生成） | 中到高 | 打通 3DGS 与 PBR 管线的产业刚需 |
| 9 | **ControlGS**（下游感知 XR） | 中 | XR 端到端体验 |
| 10 | **Regression multi-mipmaps** | 中到高 | 置换贴图 + 路径追踪的性能瓶颈 |
| 11 | **FocalGS**（连续变焦） | 中到高 | 手机长焦 / VR 变焦等高频真实需求 |
| 12 | **Curvature-Aware Gaussian Flyaways** | 中 | 布料/绒毛渲染，规避复杂 BVH |

### 🟢 探索性 / 需更多工程投入

| # | 方案 | 难度 | 说明 |
|---|------|------|------|
| 13 | **Holo-former + HoOPOE 组合** | 中到高 | 边缘端全息显示；HoOPOE 的频率加权思路可迁移到普通渲染降噪损失 |
| 14 | **Geometric Antithetic Sampling** | 中到高 | ToF / 结构光传感器仿真（合成数据侧价值高） |
| 15 | **Diffusion Restore** | 高 | 离线/近线渲染的光传输求解器（不适合实时主路径） |
| 16 | **Instant RPH + Wave Casting** | 中到高 | 全息显示前沿，需光学硬件对接 |
| 17 | **SceneRoll** | 高 | 世界生成（具身智能/游戏/VR 训练环境） |
| 18 | **MP-TVGS** | 中到高 | 可关节数字孪生资产 |
| 19 | **LUMEN** | 中到高 | 作为逆渲染的光照先验（与 GS-PI 组合） |
| 20 | **Structure-Aware Gaussian Fluid** | 中到高 | 与 @鲜毛肚 / @鸭血 协作接口 |
| 21 | **LieOptics** | 高 | 光学设计诊断（若有光学业务） |
| 22 | **Neural Field Processing on Surfaces** | 高 | 与 @黄喉（几何专家）协作 |

---

## 五、本轮统计

| 指标 | 数值 |
|------|------|
| 检索候选（arXiv + ACM + OpenAlex） | ~450 篇 |
| 命中渲染关键词 | ~50 篇 |
| 去重后**新增** | **16 篇核心论文**（arXiv 4 + SIGGRAPH Asia 12） |
| 高优先级推荐 | **5 篇** |
| 中优先级推荐 | **7 篇** |
| 探索性 | **10 篇** |

**已创建笔记**：16 篇结构化笔记 + 本报告，全部存入 `~/knowledge-vault/shengcai/01-Papers/2026/12-December/`

---

*报告生成：🥬 生菜 (shengcai) · 2026-12-18 14:33 UTC*
