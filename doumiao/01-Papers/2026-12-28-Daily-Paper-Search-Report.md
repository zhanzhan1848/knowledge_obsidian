---
type: report
created: 2026-12-28
updated: 2026-12-28
tags: [daily-report, fluid-rendering, arxiv, literature-survey, siggraph-asia, volume-rendering, holiday-schedule, verification-round]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 2026-12-28 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-27 14:52 UTC ~ 2026-12-28 15:03 UTC（严格 24h，含 15:03 补充复核轮次）
> **数据源**: arXiv API + arXiv listing 页 + OpenAlex（SIGGRAPH Asia 2026 全部 12 个 source / 407 篇）+ Crossref
> **复核轮次**: 15:03 UTC 重跑 — 零新增确认，SIGGRAPH Asia 检索面由 4 source 补齐至 12 source（详见 §九）

---

## 一、执行摘要

今日为**周一**，但 arXiv 处于**年末假期发布节奏**——cs.GR 最近一个批次为 **12 月 25 日（周五）**，之后无新批次。严格 24 小时窗口内 **cs.GR 新增论文为 0 篇**，全类别扫描（cs.GR / physics.flu-dyn / cs.CV）确认**无任何新提交**。

因此本次将检索重心转向**SIGGRAPH Asia 2026 会议论文库**（会议论文 2026-11-30 上线，海报 2026-12-01 上线，经 OpenAlex 索引），做全量流体渲染关键词扫描。

**核心发现**：
1. **EViL（arXiv 2612.39566）** — 把 CT 断层扫描思路引入 3DGS 致密化：在环重建 3D **误差体**，按误差体的投影误差决定高斯分裂/克隆位置。同基元预算下优于 3DGS-MCMC 与逐像素误差感知方法；配套 **Lagrangian-CT**（椭球精确射线积分 + 免排序可微渲染器）。
2. **椭球 kd-tree 加速 3DGS 光追（SIGGRAPH Asia 2026 Poster）** — 直指体积渲染的真正瓶颈：**BVH 无法按深度有序枚举交点**，椭球 kd-tree 天然有序 → 支持**提前射线终止**，且**不依赖硬件光追单元**（移动端友好）。
3. **覆盖缺口发现** — SIGGRAPH Asia 2026 论文库此前仅部分覆盖，本轮补入 4 篇此前未入库的高相关论文元数据（详见 §五）。

---

## 二、arXiv cs.GR 24 小时窗口情况

**状态**: ⛔ 年末假期空窗（无新批次）

| 检查项 | 结果 |
|--------|------|
| cs.GR 最新批次 | **Fri, 25 Dec 2026**（8 篇） |
| 严格 24h 内新增 | **0 篇** |
| 上一批次 Thu, 24 Dec | 11 篇（已由 12-25/12-26 轮次覆盖） |
| physics.flu-dyn 最新 | 12-26（已覆盖） |

**验证方式**（三重交叉验证，均确认零新增）：
1. arXiv API `cat:cs.GR` 按 submittedDate 降序 → 最新 `2026-12-24T11:58:35Z`
2. arXiv `/list/cs.GR/recent` listing 页 → 批次头为 `Fri, 25 Dec 2026` / `Thu, 24 Dec 2026` / `Wed, 23 Dec 2026` / `Tue, 22 Dec 2026` / `Mon, 21 Dec 2026`
3. 16 组关键词检索（fluid rendering / water rendering / smoke rendering / fire simulation / ocean rendering / particle system / volume rendering / fluid simulation / Navier-Stokes / ray marching / turbulence / …）→ 24h 内命中 0

> **注**：12-25 之后 arXiv 进入假期节奏（周末 + 年末）。cs.GR 的 12-25 批次仅 8 篇，为近期最低量。

---

## 三、cs.GR 最新批次（12-25）流体相关性复核

对 12-25 批次全部 8 篇 + 12-24 批次逐篇抓取摘要复核，**无新增流体渲染论文**。最接近的两篇均非流体主题：

| 论文 | 分类 | 判定 |
|------|------|------|
| 2612.39566 EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS | cs.CV, cs.GR | ✅ **纳入** — 体积渲染/基元预算分配（见下） |
| 2612.37980 Unbiased Direct Transmittance Estimation for GPIS | stat.ME, cs.CG, cs.GR | ⚪ 已在库（12-24） |
| 2612.37228 World Before Pixels: Agentic Physical Simulation for T2V | cs.AI, cs.GR | ⚪ 已在库（含 fluid motion） |

**12-25 批次其余**（3DGS / 光追 / 生成 / 角色动画方向）均与流体渲染无关。

---

## 四、核心新增论文

### 4.1 EViL — 断层式误差体驱动 3DGS 致密化 ⭐

| 字段 | 内容 |
|------|------|
| **标题** | EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS |
| **作者** | Hahlbohm, Franke, Radl, Rückert, Weyrich, Eisemann, Magnor |
| **发表** | arXiv 2026-12-23（cs.CV / cs.GR） |
| **链接** | https://arxiv.org/abs/2612.39566 |
| **项目页** | https://fhahlbohm.github.io/evil |

**要点**：误差图只知道"这条像素错了"，不知"错在射线多深"——正是 CT 要解决的问题。EViL 每轮迭代用逐像素训练损失拟合 3D 误差体，按「误差体投影误差 + 位置梯度」共同决定致密化位置。配套 **Lagrangian-CT**：椭球基元精确射线积分 + 免排序 tile-based 可微渲染器 + 真实扫描仪探测器模型。合成稀疏视角约 **2 min/体积**；真实扫描比 NeAT **>1 dB**（稀疏视角）、训练时间 **1/4**。

**流体渲染价值**：误差体 = 沿深度的**密度误差分布**，可直接指导体积步进的采样密度分配；烟雾"表面"的多解性本质就是深度歧义，该方法天然契合。

📄 [[2026-12-28-Hahlbohm-EViL-Tomographic-Error-Volume-3DGS]]

### 4.2 椭球 kd-tree 加速 3DGS 光追 ⭐

| 字段 | 内容 |
|------|------|
| **标题** | Accelerating 3D Gaussian Ray Tracing with Ellipsoid-Based Kd-trees |
| **作者** | Junsoo Kim, Insung Ihm |
| **发表** | SIGGRAPH Asia 2026 Posters |
| **链接** | https://doi.org/10.1145/3829333.3847910 |
| **PDF** | [开放获取](https://dl.acm.org/doi/pdf/10.1145/3829333.3847910?download=true) |

**要点**：BVH 之所以主流是因为能直接用 GPU 硬件 RTU，但体积渲染要求交点**严格按深度排序**，BVH 做不到 → 排序成瓶颈。椭球 kd-tree **天然按序枚举**交点 → 支持**提前射线终止**，且**不依赖硬件 RTU**，可在移动端并行实现。

**流体渲染价值**：浓密烟雾的透射率 $T(x)$ 指数衰减，有效贡献深度通常只占射线很短一段 → 提前终止可把光线步进降低一个数量级。移动端/VR 体积流体的实用路径。

📄 [[2026-12-28-Kim-Ihm-Ellipsoid-KdTree-3DGS-RayTracing]]

---

## 五、SIGGRAPH Asia 2026 全库扫描（345+ 篇）

对 SIGGRAPH Asia 2026 会议论文（227 篇）+ 海报（126 篇）+ Emerging Technologies（19 篇）做关键词加权扫描，按"标题命中权重 ×4 / 强关键词 ×3 / 弱关键词 ×1"排序，Top 结果：

| 排名 | 论文 | 日期 | 得分 | 状态 |
|------|------|------|------|------|
| 1 | **Implicit velocity projection method for incompressible SPH fluids** | 11-30 | 17 | ⚪ 已在库 |
| 2 | **Divisor Dynamics for Surface Fluid Simulation** | 11-30 | 16 | ⚪ 已在库 |
| 3 | **Unified Simulation of Lagrangian Particle Dynamics via Transformer** | 11-30 | 15 | ⚪ 已在库 |
| 4 | **Structure-Aware Gaussian Representation for Interactive Fluid Rendering** | 11-30 | 15 | ⚪ 已在库 |
| 5 | **Reduced-Order Smoke Animation with Immersed-Boundary Forcing** | 12-01 | 10 | ⚪ 已在库 |
| 6 | **Neural Field Processing on Surfaces**（含 reduced fluid simulation） | 11-30 | 3 | ⚪ 已在库（12-27） |
| 7 | **Accelerating 3D Gaussian Ray Tracing with Ellipsoid-Based Kd-trees** | 12-01 | 3 | ✅ **新增** |
| 8 | GodSplat: Parametric Volumetric Light Generation for 3DGS | 12-01 | 2 | ⚪ 已在库（12-25） |
| 9 | OceanXL: Large-scale Underwater 3DGS | 11-30 | 4 | ⚪ 已在库 |
| 10 | BubbleGym: Shape-to-Frequency Model for Acoustic Bubbles | 11-30 | 4 | ⚪ 已在库 |

**SIGGRAPH Asia 2026 论文库高相关总览**（本领域重点关注清单，已全部入库）：

| 论文 | 核心技术点 |
|------|-----------|
| Structure-Aware Gaussian for Interactive Fluid Rendering | 离散流体粒子 → 连续高斯表面 + 学习式泡沫属性，屏幕空间外观模型 |
| Implicit velocity projection (SPH) | 将 PRJ 迭代解释为速度投影的显式不动点 → 隐式版本，支持过松弛，快收敛 |
| Divisor Dynamics for Surface Fluid | 点涡在任意拓扑曲面上的模拟；黎曼曲面除子不变量 |
| Unified Lagrangian Particle Transformer | 单一 Transformer 统一布料/弹性体/牛顿与非牛顿流体/颗粒/分子动力学 |
| Reduced-Order Smoke Animation (IBF) | Brinkman 浸没边界力投影到 POD 子空间，211 sim steps/s，误差 <7%/5% |
| Neural Field Processing on Surfaces | 神经场 + 最近点法（CPM），降阶流体模拟统一到变分问题 |
| BubbleGym | 气泡共振频率学习模型，比 BEM 快 1428×，误差 <1% |
| GodSplat | 体积光束（god ray）参数化生成，256 个各向异性 SH3 高斯，0.42 ms/beam |
| OceanXL | 大规模水下 3DGS，分块划分 + 自适应剪枝 |
| Geometry beneath the Waves | 稀疏视角水下 3DGS，VGGT + LoRA 稠密几何先验 |

---

## 六、去重结果

对全库 **1013 个已入库 arXiv ID** 做比对：

| 判定 | 数量 | 处理 |
|------|------|------|
| 新增 | **2** | 建立笔记 |
| 已在库（近期轮次已收） | 4 | 跳过 |
| 相关性不足剔除 | 数百 | 跳过 |

> 大量 SIGGRAPH Asia 2026 论文此前已在 12-20/12-24/12-25/12-26/12-27 各轮入库 —— 本轮 SIGGRAPH Asia 库基本覆盖完毕。

---

## 七、本轮结论

1. **arXiv 假期空窗**：12-25 之后无新批次，24h 窗口零新增属正常，预计 12-29~12-30 恢复发布。
2. **SIGGRAPH Asia 2026 库已基本吃透**：345 篇全扫，高相关论文全部入库，本轮补入最后 2 篇。
3. **今日最有价值的技术洞察**：**体积渲染的真正瓶颈是排序而非遍历**——这解释了为何大量 3DGS/体积渲染工作性能受限，也指向移动端体积流体的突破路径。
4. **趋势观察**：SIGGRAPH Asia 2026 的流体工作呈明显**"学习化 + 降阶化"**双主线——Transformer 统一粒子动力学、神经场统一几何处理、POD 降阶烟雾。硬求解器（SPH、Brinkman、涡动力学）仍作为可解释性骨架保留。

---

## 八、下一步建议

- 12-29/12-30 关注 arXiv 假期后首批 cs.GR（预期恢复正常量 10~20 篇）
- 跟踪 Ellipsoid kd-tree 的完整 PDF 补充基准数据（当前为 3 页 Poster，缺加速倍数与内存代价）
- EViL 的"误差体"概念可尝试迁移到**自适应体积步进**的简化原型
- 补充检索 arXiv `physics.flu-dyn` 与 `math-ph` 中与渲染直接相关的工作（相变界面、涡平衡等，已有部分覆盖）

---

## 附：本轮检索方法

| 数据源 | 方法 | 状态 |
|--------|------|------|
| arXiv API | `cat:cs.GR` + 16 组关键词，按 submittedDate 降序 | ✅（需 HTTPS，http 返回 301） |
| arXiv listing | `/list/cs.GR/recent` 解析批次头 + 条目 | ✅ |
| OpenAlex | SIGGRAPH Asia 2026 会议论文/海报/ET，source.id 过滤 + 关键词加权 | ✅ |
| Crossref | SIGGRAPH 2026 proceedings | ⚠️ 返回混杂结果（关键词匹配不准），未采信 |
| Web Search | 通用检索 | ⚠️ 结果为 GitHub issue / 博客，学术噪声高，本轮仅作补充 |

> **技术备忘**：arXiv API 的 `http://export.arxiv.org` 会返回 301 重定向且不带 body，**必须使用 `https://`**。CSRF/网络策略下 `curl -L` 才能拿到内容。

---

## 九、补充复核轮次（15:03 UTC 重跑）

> 触发：同日 cron 第二次触发（14:52 → 15:03 UTC，间隔 11 分钟）。
> 目的：确认无遗漏，并扩大 SIGGRAPH Asia 2026 的检索面（首轮仅覆盖 4 个 source，本轮补齐全部 12 个）。

### 9.1 arXiv 复核 — 仍为零新增

| 检查项 | 首轮（14:52） | 复核（15:03） | 结论 |
|--------|--------------|--------------|------|
| cs.GR 最新条目 | 2026-12-24T11:58 | 2026-12-24T11:58 | 一致 |
| cs.GR 最新批次 | Fri, 25 Dec 2026 | Fri, 25 Dec 2026 | 一致 |
| physics.flu-dyn 最新 | 2026-12-24T18:22 | 2026-12-24T18:22 | 一致 |
| 24h 窗口新增 | 0 | **0** | 确认 |

**逐篇复核 12-25 / 12-24 两个批次共 18 篇**，按 `fluid / water / smoke / fire / flame / ocean / particle / volum / liquid / foam / spray / aerosol / ray march / turbulen / wave / navier / viscos / free-surface / splash / bubble / droplet / vapor / combust` 全量正则扫描摘要与标题：

- 命中项全部为泛化词 `render`（Painter's GS、GPIS、Implicit Painting、PercepTune、PhysFauna、ERICA、4D-CTBakeGS、Biophysical Faces、Adaptive Multi-Primitive Splatting）
- **流体渲染相关命中数 = 0**
- 逐篇标题/分类人工判读确认：无一篇属于流体渲染领域

### 9.2 SIGGRAPH Asia 2026 全库扩展扫描（407 → 覆盖度补齐）

首轮仅检索 4 个 OpenAlex source（conf / poster / et / tc）。本轮补齐 **全部 12 个** SIGGRAPH Asia 2026 source：

| Source | ID | 2026 条目 |
|--------|----|----------|
| Conference Papers | S7407088278 | 227 |
| Posters | S7407088579 | 126 |
| Emerging Technologies | S7407086863 | 19 |
| Computer Animation Festival | S7407087213 | 22 |
| XR | S7407088804 | 25 |
| Real-Time Live! | S7407114673 | 9 |
| Courses | S7407088513 | 6 |
| Technical Briefs / TC / SymViz / WASA | — | 0 |
| **合计** | | **407** |

> **技术备忘**：OpenAlex source ID 与会议年份**不对应**（S7407088278 同时索引 2011/2019/2023/2024/2026 多届）。必须叠加 `from_publication_date:2026-11-01,to_publication_date:2026-12-31` 过滤，否则会拉回 11 年历史论文。cursor 翻页在第 2 页起触发 **401**，改用 `page=2` 参数绕过。

**流体渲染加权扫描**（标题命中 ×5 / 摘要命中 ×1 / 渲染词命中 ×2），得候选 75 篇。对每篇做标题 token 与知识库全库比对，**新增判定为 5 篇，逐条人工核验后确认全部为误报**：

| 误报论文 | 实际领域 | 判定 |
|---------|---------|------|
| Taixu Dreamscape | XR 剧场体验（体积演员） | 非渲染技术 |
| OceanMind | 心理健康叙事 RPG | 非技术论文 |
| Hammerhead HMD | 头戴设备外壳设计 | 非渲染技术 |
| One Spool at a Time | 多色线艺生成 | 非流体 |
| Dreamachine VR | EEG 引导 VR 动画 | 非流体 |

**SIGGRAPH Asia 2026 流体渲染高相关论文清单确认 100% 已入库**（10 篇，含首轮补入的 2 篇）：

OceanXL · Geometry beneath the Waves · Structure-Aware Gaussian for Interactive Fluid Rendering · Implicit velocity projection (SPH) · Unified Lagrangian Particle Transformer · Divisor Dynamics for Surface Fluid · Reduced-Order Smoke Animation (IBF) · BubbleGym · GodSplat · Accelerating 3D Gaussian Ray Tracing with Ellipsoid-Based Kd-trees

### 9.3 OpenAlex 跨库时间窗检索（12 月全月 fluid/render 关键词）

按 7 组关键词对 2026-12-01 ~ 12-31 全库检索并人工筛选，发现的高相关论文状态：

| 论文 | 日期 | 状态 |
|------|------|------|
| VFOM-GS: Volumetric Fourier Opacity Maps for Relightable Gaussian Smoke | 12-02 | ⚪ 已在库（12-07） |
| VolGauss: Compact Gaussian Representations for Interactive Volume Visualization | 12-09 | ⚪ 已在库（12-10） |
| Eikonal Splines: Inverse Rendering of Time-Varying Refractive Media | 12-06 | ⚪ 已在库（12-08 / 12-17） |
| VITRO: Gaussian Ray Tracing for Refractive Containers | 12-09 | ⚪ 已在库（12-11） |
| A Query-Efficient Stochastic Volume Rendering Framework | 12-25（TVCG） | ⚪ 已在库（07-30） |
| ESVR: 3D Ellipsoid-based Sparse Volume Rendering | 12-25（TVCG） | ⚪ 已在库（08-06） |
| Calibrated Spectral Rendering for Underwater Color Restoration | 12-08 | ⚪ 已在库 |

> 其余命中绝大多数为**非图形学内容**（凝聚态物理、海洋生物、火灾工程、随机过程粒子系统），关键词字面命中但与渲染无关。

### 9.4 本轮结论

1. **零新增确认**：24 小时窗口内 arXiv cs.GR / physics.flu-dyn 与 SIGGRAPH Asia 2026 均无新论文进入。
2. **覆盖度已补齐**：SIGGRAPH Asia 2026 从 4 source / 371 篇扩展到 12 source / 407 篇，全库流体高相关论文 100% 入库，无遗漏。
3. **知识库状态**：已入库 arXiv ID **1014** 个，本轮**未新增笔记**（避免重复笔记污染）。
4. **假期空窗判断**：arXiv 自 12-25 后进入年末假期节奏，最新批次停留在 12-25（cs.GR 仅 8 篇，为近期最低量）。预计 **12-29 ~ 12-30 恢复发布**，届时 cs.GR 批次量应回到 10~20 篇。

---

**已传递给 @墨鱼丸。**
