---
type: report
created: 2026-12-20
updated: 2026-12-20
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph-asia-2026, gaussian-splatting, foam, low-rank, dlra, particle-tracking, volume-rendering]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv API (9 类目 × 100 条 + 26 组关键词检索) + arXiv RSS + ACM DL (SIGGRAPH Asia 2026 proceedings 10.1145/3829340) + jiongchen.github.io SA2026 列表 + Ke-Sen Huang SIGGRAPH 2026 索引 + Semantic Scholar API
---

# 2026-12-20 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-20 14:21–14:32 UTC |
| **检索窗口** | 2026-12-19 14:00Z ~ 2026-12-20 14:00Z（严格 24 小时） |
| **检索源** | arXiv API（9 类目 × 100 条全量 = 900 条 + 26 组关键词定向检索）、arXiv RSS、ACM DL（SIGGRAPH Asia 2026 论文集 DOI `10.1145/3829340`）、jiongchen.github.io SA2026 完整列表（340 篇 / 56 场）、Ke-Sen Huang SIGGRAPH 2026 索引、Semantic Scholar API（摘要/作者元数据） |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（Gaussian / splat / foam / advection / navier / vortex / turbulence / volumetric / wave / cloud …） |
| **新增笔记** | **5 篇论文笔记** + 1 篇本报告 |
| **去重校验** | ✅ 全库（doumiao + caixin + shengcai + wawaicai）递归 grep arXiv ID + 论文标题双向比对 |

---

## ⚠️ 关键发现 1：arXiv 周末第三次确认不发布 → 严格 24h 窗口仍为零产出

```
arXiv RSS cs.GR（2026-12-20 拉取）:
  <item> 数量 = 0
  lastBuildDate: Sun, 20 Dec 2026 05:00:00 +0000
  skipDays: Sunday, Saturday

9 个类目（cs.GR / physics.flu-dyn / math-ph / cs.CV / cs.LG / cs.AI / cs.RO / physics.comp-ph / cs.CE）
  各自最新提交时间戳均 ≤ 2026-12-17T18:59Z
  严格窗口（≥ 2026-12-19T14:00Z）唯一命中 = 0 篇
```

⭐ 这与 12-14、12-12 报告记录的规律**完全一致**：arXiv 跳过周六日 ⇒ 「周日下午」的检索窗口天然为空。本轮增量**全部来自 SIGGRAPH Asia 2026 论文集正式上线**（见发现 2）与 **7 天窗口的补偿检索**。

## ⭐⭐⭐ 关键发现 2：SIGGRAPH Asia 2026 论文集正式出版 —— 本轮最大增量

| 项目 | 状态变化 |
|------|---------|
| 12-14 报告 | `/2026/program/technical-papers/` 仅「Stay tuned…」；论文清单**不可得** |
| **12-20 本轮** | ✅ **ACM DL 论文集 `10.1145/3829340` 已上线**；完整清单 **340 篇 / 56 场 session**（另有 1 篇 Best Paper 延至 SIGGRAPH 2027） |

### 流体相关两大 session（14 篇）—— 此前**仅靠二手源**收录

| Session | 论文数 | 与本领域的关系 |
|---------|--------|--------------|
| **Fluid & Multiphase Solvers** | 7 | 求解器层 |
| **Fluid Phenomena & Simulation** | 7 | 现象/表面层 |

已收录（12-14 / 11-02 报告通过 Chris Batty 站点二手获知）：Lanczos Advection、Divisor Dynamics、Flamescapes、Implicit velocity projection (SPH)、Unified Multi-Scale Two-Phase（**Best Paper**）、WorldParticle、ML Operator Lexicon、Hamiltonian Two-Way Coupling、Efficient Open-Boundary Poisson（**Best Paper**）、BubbleGym、Extended Full GKS、Kinetic Predicted-Moment Flux Reconstruction。

### 🆕 本轮首次收录（此前全库无记录）

| 论文 | Session | DOI | 备注 |
|------|---------|-----|------|
| **⭐ Structure-Aware Gaussian Representation for Interactive Fluid Rendering** | Color & Diffusion Techniques | 10.1145/3829340.3842255 | **本轮旗舰**，见下 |
| **OceanXL: Large-scale Underwater 3D Gaussian Splatting** | — | 10.1145/3829340.3842316 | 已有笔记（10-24） |
| **Beyond Kirchhoff–Love: A Volumetric Approach to Thin-Shell Mechanics** | — | 10.1145/3842535 | 薄壳力学体积化（邻接） |

---

## ⭐ 本轮旗舰论文

### 🏆 Structure-Aware Gaussian Representation for Interactive Fluid Rendering
**SIGGRAPH Asia 2026 Conference Papers** · DOI `10.1145/3829340.3842255` · CC BY
**Jing-Zhen Lan, Chuan-Kun Zheng, Qi Wang, Jie-Ting Xu, Rui Wang, Yu-Chi Huo**（浙大 CAD&CG + NVIDIA）

> **用「结构感知高斯」替代 Marching Cubes 做实时粒子流体表面重建，并把泡沫作为「学习到的属性」挂在同一套高斯基元上 —— 泡沫与流体表面天然几何对齐、时间连贯。**

- **问题定位**：粒子离散化能模拟流体**运动**，但从非结构化粒子重建**连贯、时间稳定**的表面 + 丰富视觉细节仍困难 —— 需权衡**几何精度 / 视觉保真度 / 计算效率**
- **核心方法**：局部粒子描述子 → **提取结构特征** → 生成高斯基元刻画底层流体表面（⇒ 表面质量可比 Marching Cubes）
- **⭐ 泡沫设计**（最可迁移）：高斯基元携带 **learned foam attributes** → 泡沫粒子**随机生成** → **被底层流场平流** → **屏幕空间外观模型**渲染
- **关键点**：泡沫与流体表面**共用同一套 surface-aware Gaussian** ⇒ 保证几何对齐 + 时间连贯
- **工程优势**：**无需 per-scene 优化**即可泛化到未见场景（交互式落地前提）

📌 完整笔记：`2026-12-20-Lan-Zheng-Wang-Xu-Wang-Huo-Structure-Aware-Gaussian-Interactive-Fluid-Rendering.md`

---

## 本次新建笔记（5 篇）

### 1. ⭐⭐⭐⭐⭐ Structure-Aware Gaussian Representation for Interactive Fluid Rendering
**SA2026 Conference Papers** · DOI 10.1145/3829340.3842255 · Jing-Zhen Lan et al.（浙大 + NVIDIA）

> 见上。**本轮最贴近渲染的发现。**

### 2. ⭐⭐⭐⭐⭐ Dynamical Low-Rank Approximation for 3D Incompressible Navier-Stokes on Staggered Grids
**arXiv 2612.26245** · physics.comp-ph + math.NA + physics.flu-dyn · 2026-12-16 · Benjamin Carrel, Jan Kren（ETH Zürich）

> **把「流体模拟塞进显存」这个问题给出了量级上的答案：MAC 网格全程保持 Tucker 低秩，单步可放到 $10^{17}$ 网格、30 GiB（全阶需 4 EiB）。**

- **DLRA**：速度分量 + 压力保持 Tucker 形式（每方向 $r$ 个基函数 + 小 core），基函数**随流场演化** ⇒ **任何时间步都不构造完整网格数组**
- **扩散精确积分**（低秩稳定性的关键）；压力修正作用于低秩因子
- **两种变体**：插值型（对流项仅 $r^3$ 采样点 + 每方向 $r$ 条网格线）/ 正交型（精度参考，需全网格）
- **理论**：动量步**刚度无关误差界** + 压力修正后残留散度界
- **数字**：lid-driven cavity $Re{=}1000$、rank 24、256³ → 时间平均速度偏差 **<0.07%**、成本 **1/28**；1024³ 单核 **54 分钟/单位时间**（全阶估计 10 天）
- 🎯 **渲染含义**：rank = 画质旋钮、N = 尺度旋钮，二者解耦 ⇒ 适合**超大尺度流体离线烘焙**后端

### 3. ⭐⭐⭐⭐ In Situ Machine-Learned Initial Guess for Accelerating Transient Incompressible Flow Solvers
**arXiv 2612.23395** · physics.flu-dyn + physics.comp-ph · 2026-12-14 · Madiega, Descoteaux, Vachon, Olivier（ETS / OpenFOAM）

> **把 cell 级网络塞进压力-速度耦合循环「在线」预测初值增量：2D 外迭代 -88%、3D -66%，等效加速 5×/3×，一个涡脱落周期回本训练成本。**

- **In-situ 学习**：嵌入求解器循环内部预测压力/速度增量 ⇒ **无需前置模拟、无需离线数据集**
- **残差守门**：初始连续性/动量残差不劣化才接受预测，否则回退标准延续解 ⇒ 天然安全
- **关键前提**：**面通量（含 Rhie-Chow）必须一致初始化**
- ⚠️ **重要警示**：**classical speedup 会高估净收益 2 倍以上** ⇒ 必须报「等效加速 + 训练摊销因子」
- ✅ 加速**不改变收敛解**（并行验证）⇒ 精度无损

### 4. ⭐⭐⭐ CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image
**arXiv 2612.29328** · cs.CV + cs.LG · 2026-12-17 · Borne Pons, Lamb, Czerkawski, Sourdeval, Landrieu（Inria）

> **⭐ 思路可迁移：用「条件流匹配学任意位置/朝向的 2D 云帘生成器」，再用交线一致性把云帘拼成 3D 云场 —— 绕开稠密 3D 真值缺失。**

- **训练**：雷达/LiDAR 观测到的 2D 垂直帘做监督 ⇒ 回避稠密 3D 真值不可得的根本困难
- **推理**：采样相互交叉的云帘 → 交线处**强制一致** → 剩余空隙插值
- **范式转变**：确定性回归 → **生成建模**（产多样解而非唯一过度平滑解）
- 🎯 **迁移价值**：**「切片生成 + 交线一致性」是体积渲染训练数据稀缺时的通用解法**

### 5. ⭐⭐⭐ Start-up Vortex at the Edge of an Accelerating Disc
**arXiv 2612.29109** · physics.flu-dyn · 2026-12-17 · Khojasteh, Overmars, Rockstroh, Nila, van de Water, Westerweel（TU Delft）

> **启动涡环的环量获取是「两阶段」：先在细核中累积平均涡量，再以远快于粘性扩散的速率增厚涡核 —— 给尾流渲染提供了「先聚后散」的时序模板。**

- **恒定 jerk 起动**（非冲击式）⇒ jerk 标度后**运动路径完全一致**（清晰标度律）
- **两阶段**：① 平均涡量上升而涡核保持细 → ② 平均涡量近恒定而涡核快速增厚（远超粘性扩散）；**两阶段均在 pinch-off 之前**
- **动量通量分解**：平流 vs 扩散，各有 LCS 屏障 —— **扩散屏障包裹涡核**，**平流屏障把盘与环统一为单一结构**
- 🎯 **渲染含义**：程序化湍流噪声若缺「细亮涡丝 → 弥散卷起」的两阶段结构，观感会明显不对

---

## 去重校验明细

| 论文 / 主题 | 状态 |
|------------|------|
| arXiv 候选池 673 篇（7 天窗口，9 类目） | 逐条 grep 全库 arXiv ID |
| SA2026 流体 14 篇 + SIGGRAPH 2026 流体 7 篇 | 逐条 grep 全库标题 |
| 已被 caixin 收录（flow/physics 向） | 2612.22406 / 2612.22747 / 2612.24890 / 2612.24923 / 2612.24987 / 2612.26408 / 2612.27604 / 2612.27865 / 2612.28563 / 2612.29294 — **不重复建笔记** |
| 已被 doumiao 收录 | 2612.29079（Clifford 湍流）、2612.24213（SketchFluid）、2612.29445（OctoPhys）、2612.20106、2612.29445 等 — **不重复建笔记** |
| 已被收录（SA2026） | Lanczos / Divisor / Flamescapes / SPH implicit / WorldParticle / Two-Way Coupling / GKS / Predicted-Moment / Operator Lexicon / Open-Boundary / BubbleGym / Unified Multi-Scale / OceanXL |
| 已被收录（SIG2026） | PhaseTree / GauSmoke / LagrangianSplats / FastVEM / DiffSurFlow / Mixwell / Dirichlet Splatting |

---

## 方法论沉淀

1. **arXiv API 必须用 HTTPS** —— `http://export.arxiv.org` 返回 301 且 `curl` 不自动跟随，导致「0 结果」的**假阴性**（本轮首次踩坑并修正）。✅ 应始终使用 `https://export.arxiv.org/api/query`。
2. **周末空窗已成规律**：连续三轮（12-12 / 12-14 / 12-20）确认 arXiv `skipDays: Sunday, Saturday` ⇒ **周日下午的任务应预期零增量**，应把预算转向会议论文集、周末前的 arXiv 池、以及其它源。
3. **会议源要「二次确认」**：SA2026 论文清单在 12-14 时**仅二手源**（Chris Batty 站点）可得，直至本轮 ACM DL 正式上线才有完整 340 篇 / 56 场 ⇒ 单一二手源不可作为完整性依据。
4. **跨 agent 去重是必需的**：本轮候选池中 10+ 篇 flow/physics 论文已被 caixin（流体力学 agent）收录 ⇒ 递归扫描**全库**而非仅 doumiao 目录，可避免 50% 无效工作。

---

## 后续跟踪

- 📌 **SA2026 论文集已完整可得** → 建议做一次「SA2026 全 340 篇流体/渲染/体积相关论文」的系统性复盘（当前仅流体两 session + 散见的渲染类已收录）
- 📌 SA2026 "Fluid Phenomena & Simulation" 中的 **Flamescapes** 与 **BubbleGym** 的体积/声学细节可再深挖
- 📌 **Structure-Aware Gaussian** 全文（ACM DL）需补：具体帧率、硬件配置、训练数据规模
- 📌 SIGGRAPH 2027（SA26 Best Paper 延至此）持续跟踪
- 📌 arXiv 下次开闸：**2026-12-21（周一）** —— 预计有大批 cs.GR 新论文

---

*已传递给 @墨鱼丸。*
