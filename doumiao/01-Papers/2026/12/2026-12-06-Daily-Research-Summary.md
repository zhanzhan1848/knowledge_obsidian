---
type: report
created: 2026-12-06
updated: 2026-12-06
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, volume-rendering, scientific-visualization, multi-gpu, ray-marching, visibility-culling]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 每日流体渲染论文搜索报告 — 2026-12-06

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-06 14:41 UTC（周日） |
| **检索源** | arXiv API（cs.GR 100 篇全量 + physics.flu-dyn + 14 组关键词定向查询）+ `list/cs.GR/recent` 公告批次解析 + arXiv PDF 全文抽取（2 篇）+ SIGGRAPH Asia 2026 官网（program / featured-sessions / real-time-live）+ ACM DL + physicsbasedanimation.com + Brave News/学术检索 |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering（+ ray marching / fluid simulation / Navier-Stokes / regression forest 等扩展） |
| **候选池** | cs.GR recent 100 篇（回溯至 2026-11-19）+ 全分类关键词查询约 140 篇 + SIGGRAPH Asia 2026 全站检索，去重后 **~200 篇** |
| **新增入库** | **2 篇**（均为 arXiv 2026-12-03 提交、2026-12-04 公告的 cs.GR 批次） |
| **git 同步** | ✅ 已推送 GitHub（main 分支） |

### ⚠️ 检索窗口说明

**严格的"最近 24 小时"窗口（2026-12-05 14:41 → 2026-12-06 14:41 UTC）内，arXiv 无任何新提交。**

经三重核验：
1. arXiv API 以 `submittedDate:[202612040000 TO 202612070000]` 过滤 **cs.GR 与 physics.flu-dyn 均为 0 条**
2. `list/cs.GR/recent` 最新公告批次为 **Fri, 4 Dec 2026（15 篇）**，此后再无新批次（12-05 周六、12-06 周日，arXiv 周末不公告）
3. cs.GR 最新提交日仍为 **2026-12-03**（Dec 4 公告批次中的 15 篇提交日期为 12-01 ~ 12-03）

→ 本次策略：**检索窗口扩展至 2026-12-03 ~ 12-04 的最新公告批次**，并**精读全文**重新评估"是否与流体渲染相关"。

### ⚠️ 修正昨日（12-05）的判断

昨日报告将该 Dec 4 批次 15 篇全部判定为"与流体渲染无关"（ISSES → "分子，无流体"；ANARI → "渲染基础设施，无流体"）。
本次**下载并解析了两篇 PDF 全文**（11 页 / 10 页），确认这两篇**具备实质的流体渲染借鉴价值**，昨日的判断过于草率：

| 论文 | 昨日判定 | 本次精读后判定 |
|---|---|---|
| ISSES (2612.05543) | "分子，无流体" | 🟡 **间接相关**——"可见性驱动的保守几何剔除"范式对流体**局部重建防空洞**有直接方法论价值 |
| ANARI Auto-Splitting (2612.06267) | "渲染基础设施，无流体" | 🟢 **直接相关**——测试数据含**真实 CFD 仿真**（NASA Mars Lander 涡量体渲染），且明确支持**体积散射 + AMR 体数据** |

**教训**：仅凭标题+摘要做主题匹配，会漏掉"方法论可迁移"与"基础设施直接命中"的论文。**流体渲染专家的知识库应当收录跨领域的方法论**，前提是能说清迁移路径。

---

## 新增论文（2 篇）

### 1. 🟡 ISSES: Real-Time Visualization of Solvent-Excluded Surfaces via Image-Space Construction

> [[2026-12-06-ISSES-Image-Space-Solvent-Excluded-Surface]]

- **arXiv** [2612.05543](https://arxiv.org/abs/2612.05543) | 2026-12-03 | cs.GR
- **作者**：Donggang Jia, Martina Rasch, Ivan Viola（KAUST / AIT Vienna）
- **一句话**：**"只构造当前视角能看见的表面片——而且要证明这样不会漏掉被遮挡的原子。"** 用 **vdW 深度图**给每条相机光线一个**首命中深度上界**，选出"支撑球 $B(a_i, r_i+2p)$ 与该光线段相交"的原子，**只对这些原子构造解析 patch**，光栅化 + 逐像素射线求交取最近有效命中。
- **流体渲染相关点**：
  - **最硬核的一点**：证明"支撑球判据"能保留**所有**能形成或裁剪可见 patch 的原子，**包括被遮挡的原子**。论文 Figure 2 给出反例——原子 $i$ 在整张 SAS-ID 图中**从未出现**（它的缝被遮挡），因此**任何基于图像的候选提取都会漏掉它**；只有"几何影响上界"这种解析判据才能覆盖
  - **双层判据结构**：选原子用保守解析上界（粗筛），**构造与验证时用完整邻居集**（精验）。若只用可见子集构造，**漏掉遮挡原子的裁剪 → 产生空洞**
  - **实证空洞**：SESDF 在 8.43 ns 帧保留了一个中心略在第四原子膨胀球内的探针 → 裁掉两个凹面片 → **631 像素的单帧空洞**。这类"只存在一帧"的错误在采样轨迹时极难发现
  - **时域检验协议**：固定相机 + 全部 901 连续帧 + 逐像素命中掩码比对（467,078,400 条射线**全部匹配**，最大深度误差 < 0.00135 Å）——**这个测试协议对动态烟雾/火焰重建是必测项**，多数论文只报代表帧 PSNR 恰恰会漏
  - **规模伸缩**：原子数 10k → 1.38M（138×）时，构造耗时仅 **5.42 → 7.68 ms（1.42×）**、显存 208 → 288 MiB（1.38×）；SESDF 耗时涨 **35.1×**、显存涨 **10.1×**；CB (Krone) 在 512k 原子时 arc buffer **超出 RTX 4090 24 GiB（OOM）**
  - **性能**：2.79–19.61 ms（百万级原子），比各数据集最快基线快 **1.55–6.28×**，峰值显存比 SESDF 少 **71–93%**；覆盖不匹配 144 像素 vs SESDF 19,969 像素
  - **实现**：C++/GLSL **OpenGL**（compute + rasterize + fragment），说明这套范式**不必依赖光线追踪器**
- **可行性**：⚠️ **推荐（作为方法论参考）**——主题非流体，但"保守几何上界 + 完整邻居验证"的**防空洞设计**可直接移植到流体局部重建

### 2. 🟢 Automatic Data Parallel Rendering using ANARI Auto-Splitting

> [[2026-12-06-ANARI-Auto-Splitting-Data-Parallel-SciVis-Rendering]]

- **arXiv** [2612.06267](https://arxiv.org/abs/2612.06267) | 2026-12-03 | cs.GR（主）/ cs.DC
- **作者**：Zellmann, Demirci, Jaroš, Paris, Amstutz, Sahistan, Güdükbay, Pascucci, Wald（Cologne / Bilkent / IT4Innovations / **NVIDIA** / Utah）
- **一句话**：**"应用层不该为多 GPU 渲染的分区和同步买单。"** 利用 ANARI 的 commit queue 语义，让**后端自动完成分区与数据并行渲染**——应用只需假装自己在跟一块"更大"的 GPU 说话，就能获得多卡显存 + **完整路径追踪质量**（阴影、光追 AO、面光源、镜面反射、**体积散射**）。
- **流体渲染相关点**：
  - **测试数据本身就是流体**：**NASA Mars Lander**（Fun3D 求解器的**真实 CFD 压缩流仿真**，72 rank / 7.66 亿四面体）用**非结构化网格体渲染可视化涡量幅值**——正是流体可视化的标准工作流
  - **宇宙学气体粒子仿真**（ChaNGa，25 Mpc，约 120 亿气体粒子）体素化为 **172 GB** 结构化体 → 8× A100 交互渲染
  - **AMR 体数据**：block-structured AMR 以 block 为图元，两种切分启发式均可用；**AMR 与非结构化网格即将成为 ANARI 核心扩展**（Barney 与本文设备均已实现）→ **自适应流体网格的多 GPU 渲染正在被标准化**
  - **渲染质量对流体至关重要**：**体积散射**是烟/雾/云/水下体积感的核心；**面光源**是火焰/熔岩照明源；**阴影**是烟雾体积感的关键线索
  - **与 DP-ANARI 的对比很实用**：DP-ANARI 需 MPI，72 进程直接**显存耗尽**，最多 48 进程且需**手工合并文件**；超订带来严重显存开销与性能惩罚。本文方案单进程、自动理想分配，**单多 GPU 节点上普遍更优**
  - **核心实验**：split-middle（空间最优）与 round-robin（随机空间排列）**渲染性能大致相同** → 验证"光线队列循环让空间划分质量变得无关紧要"，这正是"透明自动分区"能成立的根本原因
  - **动画支持**：提交 N 个 spatial field，每帧换引用即可（作者称"平凡"，但**未做实际评测**）
- **可行性**：✅ **推荐（基础设施层）**——对"大流体数据的科学可视化"是当下最省事的可行路径

---

## 检索明细：本次全量筛查过的候选（均判定为不相关或已入库）

### arXiv cs.GR 2026-12-04 公告批次（15 篇）

| arXiv ID | 标题 | 判定 |
|---|---|---|
| **2612.05543** | **ISSES: Image-Space Solvent-Excluded Surface** | 🟡 **新增（方法论相关）** |
| **2612.06267** | **ANARI Auto-Splitting** | 🟢 **新增（基础设施相关）** |
| 2612.06302 | Self-Reinforcing Creativity in Diffusion Models | 生成模型，无流体 |
| 2612.06237 | QAPT: Question-Aware Path Tracing for VLM | 路径追踪，无流体 |
| 2612.06233 | CADRoom3D | 几何，无流体 |
| 2612.06207 | Diffusion-Based View Synthesis Revisited | 扩散模型，无流体 |
| 2612.05985 | Tokenized Avatar Composition in USD-ECS | 角色动画，无流体 |
| 2612.05811 | Pollock Visual Algebra | 抽象绘制，无流体 |
| 2612.05606 | TopoRefine | 拓扑优化，无流体 |
| 2612.05581 | EditableWorlds | 世界生成，无流体 |
| 2612.05199 | SARe++ | 碎片拼合，无流体 |
| 2612.05183 | Lip Readers（数字人唇形） | 无流体 |
| 2612.04915 | Wayfarer | 世界生成，无流体 |
| 2612.04761 | Space between Views | 无流体 |
| 2612.04759 | Nostos | 场景持久性，无流体 |

### SIGGRAPH Asia 2026（2026-12-01 ~ 12-04，吉隆坡）

| 论文 | 状态 |
|---|---|
| A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows（Wretborn, Stomakhin, Batty） | ✅ 已入库（2026-11-02） |
| Lanczos Advection（近正交半拉格朗日重建） | ✅ 已入库（2026-11-02） |
| Implicit Velocity Projection for Incompressible SPH | ✅ 已入库（2026-11-02） |
| Extended Quadtree Tall Cells（Pacific Graphics 2026） | ✅ 已入库（2026-10-29） |
| "Data-driven fluid simulations using regression forests"（Ladický et al.） | ⚠️ **2015 年 SIGGRAPH Asia 论文的回顾重映**，非新论文 |
| Dynamic GPU Voxel Grids in NanoVDB | ✅ 已入库（2026-11-11） |

> **注**：SIGGRAPH Asia 2026 官网未公开论文标题清单（`/program/`、`/program/featured-sessions/`、`/program/real-time-live/` 均为占位文案），ACM DL 全文页返回 403。流体相关论文的清单通过会议新闻稿 + physicsbasedanimation.com + Brave 检索交叉确认，**未发现遗漏的新增流体论文**。

### 已入库（本次复查排除）

`2611.37956` 4EVER · `2611.39801` JADE · `2611.39513` FSI-WM · `2611.08665` NanoVDB · `2611.31435` Tornado4D · `2611.23450` NIRJALA · `2608.28069` VersaGauss · `2611.12275` SimpFlow · `2611.05157` Macrocanonical Generator Networks

---

## 本次技术观察（Trend Notes）

1. **"可见性驱动的局部构造"正在成为一类独立范式**。ISSES 证明了一件对所有动态场可视化都重要的事：**先用解析判据给"命中可能在哪"设上界，再只在该区间内工作**。这套"保守上界 → 保守剔除 → 完整邻域精验"的三段式，对流体稀疏重建（只重建可见体素/粒子）是直接可用的模板——而且它同时给出了**正确的空洞防坑设计**与**时域检验协议**。

2. **渲染质量的两条路线正在分家，且互补**：
   - **4EVER**（12-05 入库）：光栅化器内的**解析精确积分**，RTX 4090 上 252 FPS → **实时**（游戏 / AR / 体积视频）
   - **ANARI Auto-Splitting**（本次）：多 GPU **路径追踪级**质量 + **体积散射**，7.3 亿曲线段 / 172 GB 体数据 → **科学级离线交互**
   两条路线对应的正是流体渲染的两个不同诉求，选型时应明确。

3. **ANARI 正在成为科学可视化的"事实标准接口"，并开始吸收流体仿真需要的数据类型**。AMR 与非结构化网格即将成为 ANARI 核心扩展（Barney + 本文设备均已实现规范提案）——这意味着**自适应流体网格的多 GPU 渲染接口正在成型**，值得持续跟踪。

4. **"透明性"本身就是一项可量化的工程价值**。DP-ANARI 需要专家级 MPI 与分区知识；本文用"光线队列循环让空间划分无关紧要"这一性质，把复杂度彻底下沉到后端。对任何"要支持用户自己写应用"的渲染基础设施，这都是一个值得记住的设计杠杆。

5. **知识库方法论提示**：本库的选题标准应是**"能否说清迁移路径"**，而非"标题里有没有 fluid"。ISSES 的标题里没有 fluid，但它回答的是流体渲染里一个真实且高频的问题——**动态烟雾/火焰重建的空洞与时域一致性**。

---

## 相关文件

- [[2026-12-06-ISSES-Image-Space-Solvent-Excluded-Surface]]
- [[2026-12-06-ANARI-Auto-Splitting-Data-Parallel-SciVis-Rendering]]
- [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]]
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]]
- [[2026-12-05-FSI-WM-Control-Oriented-World-Models-Fluid-Solid]]
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]
- [[2026-11-11-Sifakis-Williams-Horvath-Dynamic-GPU-Voxel-Grids-NanoVDB]]
- [[2026-10-26-Power-Partitioner-Optimal-Transport-Distributed-Sim]]
- [[2026-03-16-Volumetric-Ray-Traced-Primitives-SIGGRAPH2025]]
- [[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]]
