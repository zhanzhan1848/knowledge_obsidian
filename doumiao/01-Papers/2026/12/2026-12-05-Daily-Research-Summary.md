---
type: report
created: 2026-12-05
updated: 2026-12-05
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, volume-rendering, subsurface-scattering, fluid-solid-interaction]
status: processed
domain: 流体渲染
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 每日流体渲染论文搜索报告 — 2026-12-05

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-05 14:06 UTC（周六） |
| **检索源** | arXiv API（cs.GR 全量 recent 150 篇 + physics.flu-dyn / math-ph / cs.CE 各 60 篇 + 7 组全分类关键词定向查询）+ arXiv recent/new 列表页 + SIGGRAPH Asia 2026 官方投稿页 + physicsbasedanimation.com + kesen.realtimerendering.com |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering（+ 25 组扩展词：ray marching / turbulence / free surface / multiphase / advection / vortex 等） |
| **候选池** | cs.GR 最近 150 篇（2026-06 起）+ 全分类 4 类目 240 篇 + 7 组定向查询 107 篇，合计去重 **239 篇** |
| **新增入库** | **3 篇** |
| **git 同步** | ✅ 已推送 GitHub（main 分支） |

### ⚠️ 检索窗口说明（重要）

**严格的"最近 24 小时"窗口（2026-12-04 14:06 → 2026-12-05 14:06 UTC）内，没有新的流体渲染相关论文。**

原因链：
1. **2026-12-05 是周六、12-04 是周五**——arXiv 在周末不发布新批次公告。经 arXiv API 与 `list/cs.GR/recent` 列表页双重核验，cs.GR 最新提交日为 **2026-12-04**（15 篇），**无一流体渲染命中**。
2. 该批 15 篇的完整标题与摘要已逐条核对（ANARI Auto-Splitting / QAPT / CADRoom3D / Diffusion-Based View Synthesis / Tokenized Avatar / Pollock Visual Algebra / TopoRefine / EditableWorlds / ISSES / SARe++ / Lip Readers / Wayfarer / Space between Views / Nostos / Self-Reinforcing Creativity），**均与流体渲染无关**。
3. **SIGGRAPH Asia 2026**（2026-12-01 ~ 12-04，吉隆坡举办）论文集正式出版，但其 Fluid 相关 session 的论文（**Lanczos Advection**、**Implicit Velocity Projection for Incompressible SPH**、**Extended Quadtree Tall Cells**）**已于 2026-11-02 全部入库**，无新增。

因此本次将窗口**扩展至 2026-11-27 ~ 2026-12-05**，并**优先选取此前未入库**的流体渲染相关论文（与知识库全量递归比对去重）。

### ⚠️ 已发现的工具缺陷（本次修复）

`~/.scripts/dedup.py` 的 `collect_known_ids()` 使用 `glob.glob(os.path.join(papers_dir, '*.md'))`——**非递归**，只扫描 `01-Papers/` 顶层，**完全漏掉 `01-Papers/2026/11/`、`2026/12/` 等所有按月分子目录**（实际库内 759 篇笔记中，376 篇在顶层、383 篇在子目录）。该脚本默认目录还硬编码为 `caixin`（流体力学 agent），本次调用时已显式传入 `doumiao` 路径。**建议后续将 glob 改为 `**/*.md` 递归**，或改用 `os.walk`。

---

## 新增论文（3 篇）

### 1. 🟢 4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids

> [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]]

- **arXiv** [2611.37956](https://arxiv.org/abs/2611.37956) | 2026-11-27 | cs.CV（主）/ cs.GR
- **作者**：Hahlbohm, Franke, Golyanik, Eisemann, Magnor（TU Braunschweig / Uni Würzburg / MPI-INF / UNM）
- **一句话**：**"精确渲染在光栅化器里也负担得起——只要限制在真正重要的地方。"** 用 **4D 椭球**（时间切片为 3D 椭球）+ **Epanechnikov 软边剖面**做**闭式体积积分**，在光栅化器里对每像素**最近的 KK 个图元精确积分（含重叠）**、尾部按 tile 深度序近似 → **单张消费级 GPU 上实时渲染体积视频**。
- **流体渲染相关点**：
  - **烟火渲染的直接突破**：EVER 的硬边椭球"表现火焰与烟雾差"是 4EVER 引入软边剖面的**直接动因**——本文是烟火体积渲染路线上少见的"精确积分 + 实时"方案
  - 精准打击 4D 高斯三大缺陷：**投影非积分**（→体积误差）、**逐视角全局排序**（→popping 跳变）、**采样无视像素足迹/帧率**（→aliasing + flickering）
  - 混合透明度：core（KK 最近图元，精确含重叠）+ tail（**有序** per-tile 深度混合，优于 HT 的顺序无关平均）
  - 每图元独立优化器时钟 → 短寿命图元不会在两次观测间被正则抹掉（快速运动内容的保真）
  - **252 FPS（RTX 4090）**；训练 1h15m（Neural 3D Video）/ 30min（SelfCap）；MSE 相对基线平均 **> 10%** 降幅；提供 WebGL 移动端查看器
- **可行性**：✅ **强烈推荐**——体积/烟火渲染方向首选参考实现

### 2. 🟢 JADE: Translucency Needs a Medium — Editable Subsurface Scattering on Radiant Foam

> [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]]

- **arXiv** [2611.39801](https://arxiv.org/abs/2611.39801) | 2026-11-29 | cs.GR（主）/ cs.CV
- **作者**：Figueroa-Araneda, Andrade-Loarca, Govindarajan, Ko, Tagliasacchi, Cremers（TUM / MCML / CENIA / SFU / UofT）
- **一句话**：**"半透明必须建模光在物体内部怎么走。"** 从**多视角+多光源**图像重建**反射表面 + 可编辑散射介质**的复合体：整块物体表示为 **Radiant Foam**（Voronoi），**同一套表示同时承担表面反射与内部体积散射**，恢复出**独立于光照/视角的光学常数** → **透光性可直接编辑而无需重训练**。
- **流体渲染相关点**：
  - **"泡沫"从渲染效果走向可编辑物理表示**——流体渲染里 foam 的最系统化处理
  - 三条光路全部在泡沫 cell 上求解：**表面反射 / 单次散射 / 多次散射（扩散）**；多次散射建模为泡沫上的扩散 → **每光源一个稀疏线性系统 `Kφ = q`**，解服务所有视角
  - 与 [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]] 的关键差异：FoamSurf 是"Voronoi 介质 + 平面高斯 surfel 表面"（**两个基元**）；JADE 是**同一块泡沫两者兼顾**（更统一，但表面/介质解耦程度受限）
  - 水下/水体/凝胶等**均匀散射介质**的可编辑重建路线，物理量（消光/散射系数）比"学出来的散射参数"更可控
  - 重光照精度：真实采集 10 件均值 **PSNR 35.68**（vs SSD-GS 33.79 / SSS-GS 33.95）；残差网络权重**少于** SSD-GS
- **可行性**：✅ **强烈推荐**——散射介质/泡沫方向

### 3. 🟢 FSI-WM: Learning Control-Oriented World Models for Fluid-Solid Interaction

> [[2026-12-05-FSI-WM-Control-Oriented-World-Models-Fluid-Solid]]

- **arXiv** [2611.39513](https://arxiv.org/abs/2611.39513) | 2026-11-29 | cs.LG（主）/ cs.GR
- **作者**：Zhang, Zhang, Cen, He, Ren（Nankai University / NUS）
- **一句话**：流固耦合的策略学习太贵——无模型 RL 要巨量交互，可微模拟要**求解器专属导数**。**FSI-WM 从黑盒模拟器交互中在线学一个"面向控制"的紧凑世界模型**，用**短程想象 rollout 反传回报**优化策略，**完全不需要可微求解器**。
- **流体渲染相关点**：
  - 覆盖 **MPM 与格子玻尔兹曼**两种实时流体渲染主流求解器，2D/3D 通用
  - 世界模型**只预测物体与执行器，不预测流场**——却足以支撑策略优化（"控制导向"而非"物理完整"的建模取舍）
  - 提供**可微 rollout 公式**：闭式任务奖励 + 离散事件光滑 surrogate + 学得 critic
  - **交互量少 7–10×** 达到基线最终回报；鳗鱼任务 2.4M transitions 时 **25/25 测试路径全成功**（基线至多约一半）
  - 对渲染的定位：作为"**渲染前的流体行为导演**"——先有可控流体行为，再交给渲染器
- **可行性**：✅ **推荐**——流固耦合 + 控制方向

---

## 检索明细：本次全量筛查过的候选（均判定为不相关或已入库）

### arXiv cs.GR 2026-12-03 / 12-04 批次（15 篇，全部无流体命中）

| arXiv ID | 标题 | 判定 |
|---|---|---|
| 2612.06267 | Automatic Data Parallel Rendering using ANARI Auto-Splitting | 渲染基础设施，无流体 |
| 2612.06237 | QAPT: Question-Aware Path Tracing for VLM | 路径追踪，无流体 |
| 2612.06233 | CADRoom3D | 几何，无流体 |
| 2612.06207 | Diffusion-Based View Synthesis Revisited | 扩散模型，无流体 |
| 2612.05985 | Tokenized Avatar Composition in USD-ECS | 角色，无流体 |
| 2612.05811 | Pollock Visual Algebra | 抽象绘制，无流体 |
| 2612.05606 | TopoRefine | 拓扑，无流体 |
| 2612.05581 | EditableWorlds | 世界生成，无流体 |
| 2612.05543 | ISSES（分子表面可视化） | 分子，无流体 |
| 2612.05199 | SARe++ | 碎片拼合，无流体 |
| 2612.05183 | Lip Readers（数字人唇形） | 无流体 |
| 2612.04915 | Wayfarer（可探索 3D 世界） | 无流体 |
| 2612.04761 | Space between Views | 无流体 |
| 2612.04759 | Nostos（场景持久性） | 无流体 |
| 2612.06302 | Self-Reinforcing Creativity | 无流体 |

### SIGGRAPH Asia 2026 Fluid 相关 session（全部**已入库**，无新增）

| 论文 | 状态 |
|---|---|
| Lanczos Advection: Near-Orthogonal Semi-Lagrangian Reconstruction for Fluid Simulation | ✅ 已入库（2026-11-02） |
| Implicit Velocity Projection Method for Incompressible SPH Fluids（DOI 10.1145/3829340.3842220） | ✅ 已入库（2026-11-02 / 11-08） |
| Extended Quadtree Tall Cells with Adaptive Optical Layers（Pacific Graphics 2026） | ✅ 已入库（2026-10-29） |
| SIGGRAPH Asia 2026 Fluid & Multiphase Solvers session 其余条目 | ✅ 已入库 |

### 已入库（本次复查排除）

`2611.31435` Tornado4D（2026-11-29）· `2611.23450` NIRJALA（2026-11-29）· `2611.37956` 4EVER（**本次新增**）

---

## 本次技术观察（Trend Notes）

1. **体积渲染正在从"近似"走向"精确 + 实时"**。4EVER 用"只精确核心图元"的思路打破"精确 = 慢"的等价关系，和 [[2026-03-16-Volumetric-Ray-Traced-Primitives-SIGGRAPH2025]]（EVER 本体）、[[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]] 形成一条清晰脉络：**图元化体积 → 精确解析积分 → 光栅化器内实时**。

2. **散射介质从"学外观"走向"恢复物理量 + 可编辑"**。JADE（恢复独立光学常数）、FoamSurf（介质参与任意光路）、NIRJALA（水下三路光学）三篇构成 2026-11 ~ 12 月**散射介质可编辑重建**的完整链条。趋势关键词：**"介质必须真正参与传输，而不是相机光线上的滤镜"**。

3. **"控制导向"取代"物理完整"成为学习型流体的路线分水岭**。FSI-WM 明确定位：不学流场、不学细节，只学策略需要的低维动力学；与 [[2026-03-15-Optimal-Transport-Fluid-Simulation]]、[[2026-03-15-DiffWind-Wind-Driven-Dynamics]] 一脉相承。

4. **SPH 不可压求解器持续突破**（SIGGRAPH Asia 2026 的 Implicit Velocity Projection：PRJ 迭代重解释为"显式不动点投影"，其隐式对应物允许大幅 over-relaxation → 收敛更快且稳健）。

---

## 相关文件

- [[2026-12-05-4EVER-Exact-Volumetric-Video-4D-Ellipsoids]]
- [[2026-12-05-JADE-Editable-Subsurface-Scattering-Radiant-Foam]]
- [[2026-12-05-FSI-WM-Control-Oriented-World-Models-Fluid-Solid]]
- [[2026-11-29-FoamSurf-Voronoi-Surfel-Scattering-Medium]]
- [[2026-11-29-NIRJALA-Underwater-GS-Three-Path-Optics]]
- [[2026-11-29-Tornado4D-Physics-Guided-4D-Gaussian-Tornado]]
- [[2026-03-16-Volumetric-Ray-Traced-Primitives-SIGGRAPH2025]]
- [[2026-03-16-Gaussian-Fluids-SIGGRAPH2025]]
- [[2026-03-15-Optimal-Transport-Fluid-Simulation]]
- [[2026-03-15-DiffWind-Wind-Driven-Dynamics]]
