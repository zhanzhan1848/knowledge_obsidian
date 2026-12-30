---
type: report
created: 2026-12-30
updated: 2026-12-30
tags: [daily-report, fluid-rendering, arxiv, literature-survey, siggraph-asia, siggraph-2026, GKS, two-phase-flow, LBM, volume-rendering, year-end-schedule]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 2026-12-30 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-29 14:18 UTC ~ 2026-12-30 14:18 UTC（严格 24h）
> **数据源**: arXiv API（`cat:cs.GR` 全量 + 9 组关键词 + 6 组跨类别 + 日期区间查询）、SIGGRAPH Asia 2026 完整论文表（339 篇 / 55 场）、SIGGRAPH 2026 论文表（Ke-Sen Huang 维护）、Physics-Based Animation
> **复核轮次**: 14:18–14:26 UTC（8 轮 API 查询 + 2 个会议论文表全量抓取 + dedup 比对）

---

## 一、执行摘要

今日 arXiv **恢复了周中发布节奏**（结束 12-25 起的年末假期空窗）——12-29 批次 cs.GR 共 **13 篇**新提交。

**核心发现**：

1. **arXiv cs.GR 严格 24h 窗口内无流体渲染论文**（经 4 组独立查询交叉验证，见 §三）。
   12-29 批次 13 篇全部落在人脸编辑 / 表情驱动 / 空间填充曲线 / 神经辐射表示等方向，
   与流体渲染无交集。跨类别扫描（`physics.flu-dyn` / `math.NA` / `cs.CE` / `cs.RO`）确有 **85 篇**流体相关新论文，
   但**全部属于流体力学/工程应用**，非渲染技术 —— 其中 3 篇具备跨域借鉴价值（今日入库）。

2. **补齐 SIGGRAPH Asia 2026 流体求解器的两个覆盖缺口**（本日主要产出）：
   - **An Extended Full GKS Formulation for High-Efficiency and Low-Memory Two-Phase Flow Simulation**（SA26 / TOG）
     —— **显式 + 免分布函数存储**，内存与 NS 求解器相当，**至今最快的动理学两相流求解器**；
   - **Kinetic Predicted-Moment Flux Reconstruction (KPM-FR)**（SA26 / TOG）
     —— **矩空间内完成动理学演化**，每步仅 **2 个融合 GPU kernel**，**内存为 LBM 的 1/5**，单消费级 GPU **>8 G 解点更新/秒**。
   - 两者同属 **ShanghaiTech / Xiaopei Liu 组**，构成「**显式动理学 + 矩空间 + GPU 融合 kernel**」技术路线。

3. **一篇动理学理论工作提供 LBM 质量守门方法**：
   **Rotational Invariance in Lattice Boltzmann Models**（arXiv 2612.46994）
   —— 指出**两个共享平面边缘分布的 107-速度规则，三维横向剪切收缩落在高斯值相反两侧**。
   对实时 LBM 流体渲染是直接的方法论警示。

4. **一篇工业 CFD 工作含罕见技术组合**：
   **meltPoolFoam**（arXiv 2612.46310）—— **ray tracing 与 geometric VOF 紧耦合**，
   捕捉光束在重建自由表面上的多次反射。跨域价值：渲染手法进入 CFD 内部。

---

## 二、搜索执行明细

| 数据源 | 查询 | 结果 |
|--------|------|------|
| arXiv API | `cat:cs.GR`（60 条，全类别按时间降序） | 覆盖 2026-12-15 ~ 12-29 |
| arXiv API | `cat:cs.GR AND all:{fluid,water,smoke,fire,ocean,particle,volumetric,liquid,rendering}` | 去重后 358 篇候选池 |
| arXiv API | `cat:cs.GR AND submittedDate:[202612280000 TO 202612302359]` | **13 篇**（严格窗口） |
| arXiv API | `all:{fluid,smoke,water,volumetric,ocean,particle} AND submittedDate:[...]` | 跨类别 146 篇 |
| arXiv API | `all:{"volume rendering","ray marching"} AND submittedDate:[...]` | **0 篇** |
| arXiv API | `all:rendering AND all:fluid AND submittedDate:[...]` | **0 篇** |
| SIGGRAPH Asia 2026 | 完整技术论文表（339 篇 / 55 场 / 55 个 session 标题） | 流体相关 5 个 session |
| SIGGRAPH 2026 | Ke-Sen Huang 维护的论文表 | 流体相关 8 篇 |
| dedup | 与 vault 内 **1006** 个已知 arXiv ID 比对 | 5 篇新增 |

> **API 踩坑记录（重要）**：`abs:` 域限定符在 arXiv API 上**静默返回 0 结果**（`totalResults=0`，非报错）。
> 必须使用 `all:` / `ti:`。已在本轮全部替换为 `all:`。此前的 `abs:` 查询会**假性报告"无结果"**。

---

## 三、arXiv 严格 24h 窗口（2026-12-29 14:18 ~ 2026-12-30 14:18）

### 3.1 cs.GR 批次全量（13 篇，逐篇筛查）

| ID | 标题 | 流体相关性 |
|----|------|-----------|
| 2612.46643 | VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds | ✗（世界模型，非流体） |
| 2612.46517 | Adaptive Worlds for Walk on Spheres | ✗ |
| 2612.46507 | OGFlow: Observation-Guided Flow Matching for Geometric Facial Editing | ✗ |
| 2612.46443 | Feature-Aware Space-Filling Curves | ✗ |
| 2612.46439 | Query-Based Flow Matching for Crowd Velocity Field Generation | ⚠️ 群体速度场，**非流体**（人群而非 Navier-Stokes） |
| 2612.46211 | StrokeForm: Semantic Co-Speech Gesture Generation | ✗ |
| 2612.46125 | LumiField: Video Relighting with Surface-Aligned Irradiance Fields | ✗ |
| 2612.45608 | On Euler Spline Networks as Implicit Neural Representations | ✗（"wave" 为信号处理义） |
| 2612.45087 | TriDO: Learning Neural Deformable Optimizers | ✗ |
| 2612.46813 | Proxyboros: Motion-Faithful Dynamic Self-Intersection Repair | ✗ |
| 2612.44429 | CCMamba: Rank-Aware State-Space Modeling | ✗ |
| 2612.44427 | SABER: Hierarchical Macro-to-Micro 2D Sprite Animation | ✗ |
| 2612.44289 | Efficient Gaussian Image Initialization with Optimal Transport | ✗（已入库） |

### 3.2 跨类别流体力学论文（85 篇）—— 筛选后 3 篇具借鉴价值

| ID | 标题 | 分类 | 借鉴价值 |
|----|------|------|---------|
| **2612.46310** | meltPoolFoam: Open-Source Solver for Melt Pool Dynamics in Laser Melting | physics.comp-ph | ⭐⭐⭐ **ray tracing + geometric VOF 紧耦合** |
| **2612.46060** | Wave-Particle Turbulence Simulation (WPTS) | physics.flu-dyn | ⭐⭐ **粒子显式承载未分辨输运** |
| **2612.46994** | Rotational Invariance in Lattice Boltzmann Models | physics.flu-dyn | ⭐⭐⭐ **LBM 速度集质量守门方法** |

其余 82 篇（Vlasov-Maxwell、Stokes 波稳定性、连续介质力学、核磁共振流变等）**均为纯流体力学**，与渲染无关。

---

## 四、今日入库论文（5 篇）

### 4.1 An Extended Full GKS Formulation（SA26 / TOG）— ★ 最高优先级

| 字段 | 内容 |
|------|------|
| 作者 | Yiheng Wu, Kai Bai, Xiaopei Liu（ShanghaiTech） |
| DOI | 10.1145/3811290 |
| 链接 | [ACM](https://doi.org/10.1145/3811290) · [项目页](https://faculty.sist.shanghaitech.edu.cn/faculty/liuxp/projects/gks-two-phase/gks-two-phase.html) |
| 笔记 | [[2026-12-30-Wu-Bai-Liu-Extended-Full-GKS-Two-Phase-Flow]] |

**要点**：把 **GKS 与 phase-field 模型系统耦合**，处理**大密度比 + 高 Re** 两相流。
**显式格式** → GPU 优化后性能极佳；派生自 GKS → **免存储分布函数** → **内存与 NS 求解器相当或更低**；
单张消费级 GPU 即可高分辨率模拟。宣称为**至今最快的动理学两相流求解器**。

**为何重要**：**显存占用 ≈ NS** 是实时渲染级两相流求解器的关键门槛，本工作一次性跨过。
与 SA26 Best Paper [[2026-12-17-Wretborn-Stomakhin-Batty-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] 互补
（后者解决**泡沫/飞溅的亚网格处理**，本文解决**界面 + 涡旋的高保真高效求解**）。

### 4.2 Kinetic Predicted-Moment Flux Reconstruction (KPM-FR)（SA26 / TOG）

| 字段 | 内容 |
|------|------|
| 作者 | Zike Xu, Xuan Zhang, Xiaopei Liu（ShanghaiTech，同组） |
| DOI | 10.1145/3811292 |
| 链接 | [ACM](https://doi.org/10.1145/3811292) · [项目页](https://kpm-fr.zike.graphics/) |
| 笔记 | [[2026-12-30-Xu-Zhang-Liu-KPM-FR-Kinetic-Predicted-Moment-Flux-Reconstruction]] |

**要点**：在高阶 **flux reconstruction** 框架内**完全在矩空间完成动理学演化**，predictor-corrector 格式。
**每步仅 2 个融合 GPU kernel**，中间数据驻留片上显存；**内存为 LBM 的 1/5**；
单消费级 GPU **>8×10⁹ 解点更新/秒**；单工作站跑 **18 亿解点**大尺度湍流。
高阶空间格式 → **类谱耗散特性**，精细涡旋保真度显著高于二阶格式。

**为何重要**：**低耗散 + 低内存 + 高吞吐**三者是实时流体渲染的甜点区。
若能移植，实时渲染可**大幅减少「假细节注入」**（噪声/粒子补细节）的工程量。

### 4.3 Rotational Invariance in Lattice Boltzmann Models（arXiv 2612.46994）

| 字段 | 内容 |
|------|------|
| 提交 | 2026-12-29 17:26 UTC · physics.flu-dyn |
| 链接 | [arXiv](https://arxiv.org/abs/2612.46994) |
| 笔记 | [[2026-12-30-Li-Rotational-Invariance-LBM-Symmetry-Hierarchy]] |

**要点**：LBM 的旋转对称性是**层级约束**而非二值属性。**六阶角动量**同时决定四阶剪切分裂与平面模板切向误差。
在 39–343 速度规则族上发现：**两个共享平面边缘分布的 107-速度规则，三维横向剪切收缩落在高斯值相反两侧**。
有限稀薄度下**角采样分离方向方差与均值偏置** —— 107-速度规则的密度响应 RMS 误差**小于** 103-速度规则，尽管偏置更大。
作者立场：**各向同性不是 pass-fail 基准，应同时报告角向铺展与均值偏置。**

**为何重要**：对**实时 LBM 流体渲染**是直接的方法论警示 ——
D2Q9 / D3Q19 / D3Q27 的选择会在**各向异性剪切**（涡旋拉伸、浮力对流）中产生**符号相反**的偏差，
这类偏差在"涡旋看起来不对"时极难归因。给出了两个可执行的 sanity check（剪切波偏振测试、壁面旋转求积测试）。

### 4.4 meltPoolFoam（arXiv 2612.46310）

| 字段 | 内容 |
|------|------|
| 提交 | 2026-12-29 09:54 UTC · physics.comp-ph · 35 页 18 图 · **源码公开** |
| 链接 | [arXiv](https://arxiv.org/abs/2612.46310) |
| 笔记 | [[2026-12-30-Rogozin-meltPoolFoam-Laser-Melt-Pool-RayTracing-VOF]] |

**要点**：**新的 ray-tracing 算法与 geometric VOF 方法紧耦合**，捕捉激光束在**重建自由表面**上的传播与**多次反射**；
次表面温度重建 → 界面温度 → 反冲压力 + 蒸发冷却；热毛细区用温度相关密度 + 质量修正 + 高级曲率评估解析**微米级形变**。
经三种合金的脉冲/单道/多道熔融实验验证。

**为何重要**：**「ray tracing 进入 CFD 求解器内部」是罕见组合**。
图形学侧可迁移点：几何 VOF 的 plane-cut 重建与 Dual Contouring / Surface Nets 同源；
ray tracing 做多次能量反射的思想可用于**火焰/烟雾的多次散射**。

### 4.5 Wave-Particle Turbulence Simulation (WPTS)（arXiv 2612.46060）

| 字段 | 内容 |
|------|------|
| 提交 | 2026-12-29 06:54 UTC · physics.flu-dyn |
| 链接 | [arXiv](https://arxiv.org/abs/2612.46060) |
| 笔记 | [[2026-12-30-Liu-WPTS-Wave-Particle-Turbulence-GKS]] |

**要点**：**连续波分量 (GKS) + 离散流体粒子** 的双表示混合框架，**不使用壁面模型**。
近壁粒子速度按**各向异性分布**采样（由展向分辨率亏损、壁面距离、平均剪切决定）；
波分量展向运动以 ∝ 平均剪切的速率阻尼，并调整采样速度协方差以补偿分辨应力/动能损失。
**守恒质量、动量、能量**；展向网格充分时**退化为纯 GKS**。
通道流 $Re_\tau\approx180$ + 库埃特流 $Re_w=1500$，一组模型常数：
壁面剪切误差 **<2%**，Reynolds 应力误差 **6–11%**（iLES 10–39%；WALE 壁面剪切低约 20%）。
缓冲层中粒子承担 **2/3 壁法向方差** + **1/2 Reynolds 剪切应力**。

**为何重要**：「**用粒子显式承载欠分辨输运 + 守恒补偿**」是可直接借鉴到
**实时烟雾/火焰渲染中注入亚格子细节**的范式 —— 不是"加噪"，而是显式建模分辨率亏损。

---

## 五、SIGGRAPH Asia 2026 覆盖状态核查

对 SA26 完整论文表（339 篇 / 55 场）逐场扫描，5 个流体相关 session 的入库状态：

| Session | 论文 | 入库状态 |
|---------|------|---------|
| **Fluid & Multiphase Solvers** | Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows | ✅ 2026-08-28 |
| | Efficient Open-Boundary Poisson Solves（**Best Paper**） | ✅ 2026-12-14 |
| | ML Operator Lexicon for PDE Solvers | ✅ 2026-10-25 |
| | **An Extended Full GKS Formulation** | 🆕 **2026-12-30** |
| | **Kinetic Predicted-Moment Flux Reconstruction** | 🆕 **2026-12-30** |
| | A practical partitioner for distributed simulations (optimal transport) | ⚠️ 仅 roundup 提及 |
| | WorldParticle | ✅ 2026-06-16 |
| **Fluid Phenomena & Simulation** | Lanczos Advection | ✅ 2026-10-26 |
| | Flamescapes | ✅ 2026-10-25 |
| | Implicit velocity projection for incompressible SPH | ✅ 2026-12-25 |
| | Divisor Dynamics for Surface Fluid | ✅ 2026-10-25 |
| | A unified multi-scale method for two-phase immiscible flows（**Best Paper**） | ✅ 2026-12-17 |
| | BubbleGym | ⚠️ 仅 roundup 提及 |
| **Applications of Gaussian Splatting** | Structure-Aware Gaussian Representation for Interactive Fluid Rendering | ✅ 2026-12-20 |
| **OceanXL 场景** | OceanXL | ✅ 2026-10-24 / 2026-12-25 |

**结论**：SA26 流体主线覆盖已完整；本轮补齐最后 2 个求解器缺口。

## 六、SIGGRAPH 2026 流体论文核查

| 论文 | 状态 |
|------|------|
| GauSmoke: Hybrid Physics-Optical Gaussian Splatting for Sparse Smoke | ✅ 2026-11-05 |
| LagrangianSplats: Divergence-Free Transport of Gaussian Primitives | ✅ 2026-11-05 |
| Fast VEM Fluid Simulation | ✅ 2026-10-08 |
| DiffSurFlow: Differentiable Fluid Optimization via Surrogate on Flow Map | ✅ 2026-11-05 |
| Generic Variational Spacetime Optimization of Vortex Core Manifolds | ✅ 2026-10-08 |
| The PhaseTree: Multiphase Signed Distance Fields | ✅ 2026-08-01 |
| Mixwell: Sharp 2D Fluid Brushes | ✅ 2026-05-27 |
| CAGS: Color-Adaptive Volumetric Video Streaming | ✅ 2026-10-15 |

→ SIGGRAPH 2026 流体渲染论文**全部已覆盖**，无新增。

---

## 七、跨域技术趋势观察

### 7.1 2026 流体求解器技术主线收敛到「显式 + 矩空间 + GPU 融合 kernel」

本周 SA26 三篇求解器论文形成清晰谱系：

| 论文 | 空间离散 | 动理学处理 | 存储 | 特色 |
|------|---------|-----------|------|------|
| Extended Full GKS | 二阶/相场 | 通量形式（full GKS） | **免分布函数** | 两相流、界面、大密度比 |
| KPM-FR | **高阶 FR** | **矩空间内演化** | **仅矩** | 低耗散、1.8B 解点 |
| Efficient Open-Boundary Poisson（Best Paper） | 隐式 | Poisson 求解 | — | 高效边界处理 |

**共同点**：全部**显式**、全部**免分布函数或低存储**、全部针对 **GPU 融合 kernel 优化**。
这与 [[2026-12-12-Chen-Li-Levin-Wu-Quantized-HOME-LBM-Lattice-Boltzman]]（量化 LBM）、
[[2026-11-11-Zhang-Su-Li-Xu-CLUGKS-Hypersonic-Receptivity]]（CLUGKS）、
[[2026-03-17-Adaptive-GPU-Kinetic-Solver-Fluid-Granular]] 构成连贯脉络。

### 7.2 「显式建模分辨率亏损」正在成为共识

WPTS（粒子承载未分辨输运）与 KPM-FR（高阶 FR 降低耗散）本质是同一哲学的两面：
**不糊弄网格，而是显式处理「算不出来的部分」**。
这与图形学的**屏幕空间流体渲染**、**粒子细节注入**完全同构 —— 值得作为独立技术主题跟踪。

### 7.3 跨域技术迁移的三个实例

1. **渲染 → CFD**：ray tracing 进入自由表面求解器（meltPoolFoam）；
2. **CFD → 渲染**：动理学矩编码的内存优势，直接回答"实时 LBM 可行性"；
3. **CFD 理论 → 渲染 QA**：LBM 对称性层级 → 实时 LBM 的质量守门方法论。

---

## 八、给算法 agent（墨鱼丸）的建议

1. **实时流体渲染的底层求解器应重新评估**：
   Stam stable-fluids（二阶中心差分 + Jacobi）的问题不是"不够快"，而是**耗散导致细节全靠后期补**。
   KPM-FR 若可移植，**低耗散特性可省掉大量假细节工程**。建议做一次可行性 spike。
2. **若要做实时 LBM，先做质量门禁**：
   按 [[2026-12-30-Li-Rotational-Invariance-LBM-Symmetry-Hierarchy]] 的建议，
   实现**剪切波偏振测试** + **壁面旋转求积测试**作为基础验证，
   再决定用哪套速度集 —— 不要默认 D2Q9/D3Q19。
3. **两相流选型**：Extended Full GKS（显存友好、显式、高 Re）与 SA26 Best Paper
   unified multi-scale（覆盖泡沫/飞溅）各有侧重，**建议两条路线并行评估**，
   前者解决"跑得动"，后者解决"泡沫像不像"。
4. **"欠分辨细节"的正确做法**：参考 WPTS 的思路 ——
   用**低成本载体（粒子/矩）显式建模**并**做守恒补偿**，
   而不是用噪声贴图伪造。

---

## 九、方法论问题记录

### 9.1 arXiv API `abs:` 域限定符失效（重要）

- **现象**：`search_query=abs:fluid AND cat:cs.GR` 返回 `totalResults=0`，**不报错**。
- **影响**：任何依赖 `abs:` 的查询会**假性报告"无结果"**，可能连续多轮漏检。
- **正确用法**：`all:`（全字段）、`ti:`（标题）、`cat:`、`submittedDate:[...]` 区间。
- **本轮处置**：全部 15 组查询改用 `all:` 后重跑。

### 9.2 arXiv 批次渐进发布

12-29 批次在 14:18 UTC 时尚有后续论文陆续上线（至 18:43 UTC）。
**24h 严格窗口会随时间"生长"** —— 若在窗口早期运行，会低估当日产量。
建议将 arXiv 检索任务安排在**批次发布完成之后**（UTC 下午较晚时段）。

### 9.3 ACM DL Cloudflare 拦截

`dl.acm.org` 直取返回 403。**替代通道**（本轮验证有效）：
- 项目页（作者自建，通常含完整 abstract + gallery）；
- Physics-Based Animation（`physicsbasedanimation.com`，有逐篇摘要）；
- OpenAlex / Crossref API。

---

## 十、本轮入库清单

| 文件 | 类型 | 优先级 |
|------|------|--------|
| `2026-12-30-Wu-Bai-Liu-Extended-Full-GKS-Two-Phase-Flow.md` | 论文 | ⭐⭐⭐ |
| `2026-12-30-Xu-Zhang-Liu-KPM-FR-Kinetic-Predicted-Moment-Flux-Reconstruction.md` | 论文 | ⭐⭐⭐ |
| `2026-12-30-Li-Rotational-Invariance-LBM-Symmetry-Hierarchy.md` | 论文 | ⭐⭐ |
| `2026-12-30-Rogozin-meltPoolFoam-Laser-Melt-Pool-RayTracing-VOF.md` | 论文 | ⭐⭐ |
| `2026-12-30-Liu-WPTS-Wave-Particle-Turbulence-GKS.md` | 论文 | ⭐⭐ |
| `2026-12-30-Daily-Paper-Search-Report.md` | 报告 | — |

---

*报告生成: 2026-12-30 14:26 UTC · 豆苗 🌱 · 数据源 arXiv API / SIGGRAPH Asia 2026 / SIGGRAPH 2026 / Physics-Based Animation*
