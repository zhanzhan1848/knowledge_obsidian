---
type: report
created: 2026-12-07
updated: 2026-12-07
tags: [daily-report, fluid-rendering, arxiv, cs.GR, physics.flu-dyn, siggraph-asia-2026]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-07

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-07 14:46 UTC |
| **检索窗口** | 最近 24 小时（2026-12-06 ~ 12-07），并回溯扩展至 2026-12-01 ~ 12-04 |
| **检索源** | arXiv API（`cs.GR` / `physics.flu-dyn` / `cs.CV`）、arXiv RSS（cs.GR 最新批次）、SIGGRAPH Asia 2026 官网、Web Search |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（volumetric, turbulence, liquid, foam, spray, droplet, free surface, thin film, drag reduction, relighting） |
| **新增笔记** | 4 篇论文 + 本报告 |

---

## ⚠️ 关键发现：24 小时窗口内 cs.GR **无**流体渲染论文

严格核查结果（已交叉验证 RSS 与 API 两条路径）：

- **arXiv cs.GR 2026-12-07 最新批次**（9 篇）全部为：3DGS/哈希编码/热核纹理/人脸追踪/眼动立体显示等，**无流体渲染相关论文**
- **2026-12-05 / 12-06 批次**：无 cs.GR 相关新论文
- cs.GR 中流体渲染相关最新论文停留在 **2026-11-29**（JADE、FSI-WM）与 **11-27**（4EVER），且**均已被本知识库收录**

**因此本次检索将主要窗口扩展至：**
1. **physics.flu-dyn**（本知识库此前未系统覆盖的源）
2. **cs.CV / cross-list**（VFOM-GS 属于此类）
3. **SIGGRAPH Asia 2026**（2026-12-01 ~ 04，KLCC 吉隆坡，主题 "Weaving the Future"，19 届，6000+ 参会者）

---

## 本次收录论文（4 篇）

### 1. 🔥 VFOM-GS — 可重打光的高斯烟雾重建 ⭐ 本次最佳

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.03104](https://arxiv.org/abs/2612.03104) · 2026-12-02 · cs.CV |
| **作者** | Youchen Xie, Yuefan Shen, Kui Wu, Chen Li, Chenhui Li, Changbo Wang, Jiancong Huang（华东师大 / LIGHTSPEED / 天津理工） |
| **项目页** | https://xieyouchen.github.io/vfom-gs/ |
| **类别** | 体积渲染 + Gaussian Splatting + 4D 重建 |
| **笔记** | [[2026-12-07-Xie-Shen-Wu-VFOM-GS-Relightable-Gaussian-Smoke]] |

**要点**：现有体积高斯重建只建模 **camera-side transmittance**，把阴影烘焙进颜色 → 无法重打光。VFOM 用**傅里叶基紧凑编码**高斯沿光线的解析 ray profile 得到**光侧透射率**，配 PDN 逐光线深度归一化；light/camera 双通道全可微，让自阴影反向优化密度与几何。

**为何重要**：这是本领域目前**唯一显式解耦"衰减 vs 颜色"**的高斯体积方案，且已在 **Unreal Engine 5.8 + Lumen GI** 中落地，可直接对接引擎资产流。对做"可重打光烟雾资产"的团队是可直接跟进的路线。

---

### 2. KSA-Diff — 物理先验注入扩散噪声空间

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.01950](https://arxiv.org/abs/2612.01950) · 2026-12-01 · physics.flu-dyn / cs.LG |
| **作者** | Yixuan Tong, Dong Xu, Andrea Mazzino, Jinhan Xie, Wanxiu Teng, Hui Li, Xuerui Mao |
| **类别** | 生成模型 + 湍流数据合成 |
| **笔记** | [[2026-12-07-Tong-Xu-Mazzino-KSA-Diff-Physics-Informed-Noise-Turbulence]] |

**要点**：把 Kolmogorov 谱先验写进扩散模型的**噪声空间**（而非后训练加物理引导）。四数据集（Kolmogorov 流 / 槽道流 / 台风红外 / 海表流速）验证：MSE ↓87.52%，径向谱保真度 ↑92.59%，PDF 跟踪 ↑26.26%。

**对渲染的启示**：当前流体视频生成（[[2026-10-20_FluidGen-Physics-Aware-Fluid-Video]] 等）普遍走"预训练 + 后训练加物理"路线，KSA-Diff 展示了**把物理约束前置到噪声空间**的替代方案，可望降低成本。

---

### 3. 随机 Stuart-Landau 薄膜破裂时间

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.02122](https://arxiv.org/abs/2612.02122) · 2026-12-01 · physics.flu-dyn / cond-mat.stat-mech |
| **作者** | Toby Kay, Serafim Kalliadasis（曼彻斯特大学） |
| **类别** | 自由表面物理 + 随机过程 |
| **笔记** | [[2026-12-07-Kay-Kalliadasis-Stochastic-Stuart-Landau-Thin-Film-Rupture]] |

**要点**：多重尺度弱非线性分析把随机薄膜方程约化为支配临界模态振幅的**随机 Stuart-Landau 方程**，借首次通过时间理论给出**平均破裂时间闭式解**，全非线性模拟跨临界区验证吻合。

**对渲染的启示**：为**表面张力主导**的液体细节（液膜破裂、缩珠、涂布）提供闭式时间标度，可作为动画时间轴的解析控制律，比数值模拟轻量；"临界区破裂时间发散"也是泡沫/薄膜破碎视觉节奏的物理依据。

---

### 4. PLatent — 稀疏传感流动控制

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.02247](https://arxiv.org/abs/2612.02247) · 2026-12-01 · physics.flu-dyn / nlin.CD |
| **作者** | Junjie Zhang, Jacob Page, Georgios Rigas（帝国理工） |
| **类别** | 流动控制 + 降维/神经表示 |
| **笔记** | [[2026-12-07-Zhang-Page-Rigas-PLatent-Sparse-Sensing-Flow-Control]] |

**要点**：训练期用"特权"全状态 + 稀疏测量联合嵌入，部署期仅需 **4–16 个表面传感器**即恢复全测量（200–2,416 传感器）控制器 **98.1%** 的减阻效果。

**对渲染的启示**："训练期特权信息、部署期稀疏观测"是**交互式流体渲染**的天然范式 —— 训练用高分辨率真值，运行时只需低维控制量驱动；低维潜空间可作为流场的实时渲染驱动表示。

---

## 本次扫描到但未收录（相关性不足，仅记录）

| arXiv | 标题 | 主题 | 判断 |
|-------|------|------|------|
| 2612.07947 | Toward turbulence closure without Reynolds decomposition | 平面库埃特流涡扰动动量输运 | 纯湍流基础理论，无渲染关联 |
| 2612.06983 | Mixing-length perspective on the logarithmic law | 壁湍流对数律 | 纯湍流理论 |
| 2612.06754 | DNO: Decoupled Neural Operator | PDE 演化律学习 | 神经算子，渲染间接相关 |
| 2612.06479 | Forward/adjoint Lyapunov vector asymmetry | 壁湍流时间不可逆性 | 纯湍流诊断 |
| 2612.06452 | Moisture dynamics & inertial-particle clustering | 多相分层湍流粒子聚集 | 粒子输运，可作背景 |
| 2612.06000 | Coalescence via mean curvature flow | 液滴聚并 | 与薄膜破裂同源，可后续追踪 |
| 2612.05864 | Coherent structures in elastic turbulence | 弹性湍流相干结构 | 纯湍流 |
| 2612.05499 | Vortex shedding behind porous cylinders | 涡脱落 | 纯 CFD |
| 2612.05258 | Drag/lift/torque closures for spherocylinders | 粒子受力闭合关系 | 粒子动力学 |
| 2612.04790 | Gravity-driven water infiltration in granular media | 多孔介质渗流 | 地学应用 |
| 2612.04277 / 2612.03784 | 壁湍流足迹 / 分层湍流边界层粒子输运 | 湍流 | 纯湍流 |
| 2612.03430 | Semi-convection in rotating spherical shell | 半对流 | 天体物理 |
| 2612.02953 | NMPC cylinder wake via manifold learning | 圆柱尾流 NMPC | 控制，参见 PLatent |
| 2612.02836 | BiGraFV | 裂隙流有限体积 | 地学 |
| 2612.02536 | BiGraFV 同上 | — | — |
| 2612.02231 | Vortex-free 2D turbulence | 2D 湍流自相似性 | 纯湍流 |
| 2612.02030 | Variational Quantum CFD (VQCFD) | 量子计算流体 | 概念性 |
| 2612.01950 ✅ | KSA-Diff | 物理先验扩散 | **已收录** |
| 2612.01599 | Inertial focusing in curved square ducts | 惯性聚焦 | 基础流体力学 |
| 2612.00766 / 2612.01104 | Data-driven fluid simulations using regression forests (SIGGRAPH Asia 2026) | 回归森林驱动流体模拟 | **需补抓**（会议已开，arXiv 版待确认） |

---

## ⚠️ 待跟进事项

### 1. SIGGRAPH Asia 2026 流体论文集 —— 官方技术论文列表尚未完全公开

SIGGRAPH Asia 2026 已于 **2026-12-01 ~ 04** 在 KLCC 吉隆坡举办（首度落地马来西亚），主题 "Weaving the Future"，19 届，6000+ 参会者、300+ 演讲者、70+ 展商。

- 官网 `Technical Papers` 页面仍标注 "Stay tuned as more details of the program will be revealed soon!"，**完整论文清单尚未公开**
- ACM TOG Special Issue 与 Proceedings 将于 ACM DL 上线，**当前 arXiv 上尚无对应预印本**
- 会议新闻确认入选的流体相关论文：
  - **Data-driven fluid simulations using regression forests**（L'ubor Ladický, SoHyeon Jeong, Barbara Solenthaler, Marc Pollefeys, Markus Gross）—— ETH/MPI，回归森林驱动的流体模拟
  - **Dynamic GPU Voxel Grids and Voxel-sequential Processing in NanoVDB**（Sifakis, Williams, Horvath）—— 已于 2026-11-05 收录为 [[2026-11-05-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]]

**行动**：待 TOG Special Issue 上线后重新检索，补齐 SIGGRAPH Asia 2026 流体论文集。

### 2. 已收录 cs.GR 论文的复现状态

本知识库已覆盖 4EVER (2611.37956)、FSI-WM (2611.39513)、JADE (2611.39801)、Tornado4D (2611.31435)、NIRJALA (2611.23450)、Real-Time Volumetric Light Transport (2611.12103) 等全部近期 cs.GR 流体渲染论文，**无需重复收录**。

---

## 趋势观察

1. **"光照侧衰减"正成为体积渲染的新战场**。VFOM-GS 把阴影从"颜色 hack"拉回"物理场"，这与 2026 年上半年 [[2026-07-18-Volumetric-Inverse-Rendering-Neural-Radiative-Transfer]] 的神经辐射传输路线、[[2026-08-02-Stochastic-Volume-Rendering-Time-Varying-INR]] 的时间变化 INR 路线，构成同一方向的三种解法 —— **体积渲染正在从"相机侧"走向"双向"**。

2. **物理约束前置化**。KSA-Diff 把谱先验搬进噪声空间，挑战了"预训练 + 后训练加物理"的主流范式。若在烟雾/火焰生成上验证成功，将改变生成式流体的工作流。

3. **低维潜空间作为流场接口**。PLatent 的 4–16 传感器 → 98.1% 控制效果，与 2026 年 [[2026-06-16_WorldParticle-Lagrangian-Particle-Dynamics-Transformer]]、[[2026-10-29-FlowMesh-Velocity-Regularized-Flow-Matching]] 共同指向：**用低维表示承载高维流体动力学**正在成为共识，这正是实时流体渲染需要的形态。

4. **解析代理模型回归**。薄膜破裂的闭式解 + 2632.02953 的 Stuart-Landau 尾流模型 + PLatent 的低维嵌入，共同说明：用一个**小而准的解析/神经代理**替代完整 CFD，正在渗透到需要实时响应的场景。

---

## 明日检索建议

- 重点覆盖 **physics.flu-dyn + physics.comp-ph**（本知识库此前的结构性缺口）
- 复查 arXiv cs.GR Dec 8 批次是否出现流体渲染论文
- 检索 ACM DL 上 SIGGRAPH Asia 2026 TOG Special Issue 是否上线
- 跟进 [[2026-12-07-Kay-Kalliadasis-Stochastic-Stuart-Landau-Thin-Film-Rupture]] 相关：Coalescence via mean curvature flow (2612.06000) 同属液滴表面动力学
