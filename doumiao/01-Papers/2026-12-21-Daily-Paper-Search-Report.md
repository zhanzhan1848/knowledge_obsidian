---
type: report
created: 2026-12-21
updated: 2026-12-21
tags: [daily-report, fluid-rendering, arxiv, cs.GR, differentiable-simulation, apic-mpm, inverse-physics, gpu-solver, scientific-visualization]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv API (cs.GR 全量 120 + 9 组关键词检索 498 条去重) + arXiv /list/cs.GR/new + /list/cs.GR/recent + arXiv HTML 全文 + SIGGRAPH Asia 2026 获奖公告 (CGinterest) + Brave Web Search
---

# 2026-12-21 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-21 14:22–14:35 UTC |
| **检索窗口** | 2026-12-20 14:00Z ~ 2026-12-21 14:00Z（严格 24 小时）+ 近 7 天补偿窗口 |
| **检索源** | arXiv API（cs.GR 全量 120 条 + 9 组关键词定向检索，合计 498 条去重）、arXiv `/list/cs.GR/new`、arXiv `/list/cs.GR/recent`、arXiv HTML 全文（3 篇）、SIGGRAPH Asia 2026 获奖综述、Brave Web Search |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展（turbul / navier / stokes / vortex / advect / foam / splash / spray / multiphase / free surface / cloud …） |
| **新增笔记** | **4 篇论文笔记** + 1 篇本报告 |
| **去重校验** | ✅ 全库递归 grep arXiv ID（609 个已收录 ID）+ 标题双向比对 |

---

## ⭐⭐⭐ 关键发现 1：arXiv 周一开闸，但 cs.GR 增量极小 —— 本轮真正价值在「非 cs.GR 主类目」

```
arXiv /list/cs.GR/new（2026-12-21 周一）:
  Total of 11 entries
  ├─ New submissions:  2 篇  (2612.30335, 2612.31167)
  ├─ Cross submissions: 6 篇  (全部为 cs.CV / cs.HC 交叉)
  └─ Replacements:      3 篇
```

**严格 24h 窗口内的 cs.GR 新投稿只有 2 篇**，且**均非流体渲染主题**：
- `2612.30335` slisvg — 仿真结果矢量化可视化（**相关但偏工具**）
- `2612.31167` SFRUNet — 流函数重建做 CNC 刀轨（**技术同源**）

**⇒ 本轮最有价值的论文 `2612.20274`（LatteSim）落在 cs.CV 而非 cs.GR**。这提示：**检索策略不能只看 cs.GR 主类目**，必须用关键词跨类目扫描（cs.CV / cs.LG / physics.flu-dyn / cs.RO / eess.IV）。

---

## ⭐⭐⭐⭐ 关键发现 2：本轮旗舰 —— LatteSim（分层可微流体模拟器）

### 🏆 A Latte of Physics: Predicting Latte Art from Novel Pouring Motions
**arXiv 2612.20274**（cs.CV，v1 12-12 / v2 12-17）· Zefeng Chen, Guangming Wang, Wanli Ma, Rundong Yuan, Yixiong Jing, Hao Ni, Rui Song, Olaf Wysocki, Brian Sheil（Cambridge / PKU / NVIDIA / Galway）· 项目页 https://lattesim.github.io/

> **「分层 + 守恒接口 + 不可观测自由度记账」范式：上层 APIC-MPM 模拟壶内真实晃动与出流，中层 first-crossing 接口守恒地转移动量，下层有限体积浅层水演化可见花纹。只用短视频标定，却能预测全新倒注动作下的复杂拉花。**

- **三条设计原则**：Physical Expressiveness（物理表达力）/ Visual Calibratability（视觉可标定性）/ Predictive Generalizability（预测泛化性）
- **三层因果链**：
  - ① `ℳ_μ` **惯性感知倒注动力学**（弱可压缩 APIC-MPM，壶坐标系）—— 分解出 effective / Euler / centrifugal / **Coriolis** 四项等效加速度；**流量与射流从壶运动自然涌现，而非预设入流**
  - ② `ℋ` **守恒流→表面转移** —— 收集**首次向下穿越**接收面的粒子事件，二次 B-spline 权重归一化（Σ W=1），**同时守恒总体积 / 奶液体积 / 三维动量**
  - ③ `ℱ_θs` **表面流体动力学演化** —— 深度平均有限体积浅层水：`∂_t U_s + ∇·F_s(U_s) = S_s`，$U_s=[h_s, h_su_s, h_sv_s, h_sc_s]^T$，**奶液含量随质量流平流**
- **⭐ 最优雅的设计**：被穿透进杯内的液体用**被动 bulk 台账（passive bulk ledger）**记账而**不求解** ⇒ 守恒性成立，同时不引入视频无法约束的自由度
- **渗透率模型**：$\chi=[1+(v_n^2/(a_\chi d_{eq}))^\beta]^{-1}$，弱冲击留表面（χ→1）、强冲击沉入 bulk（χ→0）
- **结果**：平均 **SSIM 0.757** vs 三个可微物理基线中最好者 **0.675**（相对 +12.4%）；仅用基础交互短视频标定即泛化到长时序倒注，生成 Solid Heart / Stacked Tulip / Layered Heart / Swan
- **对比定位**：与 FluidLab（可微多材质）、Kong et al.（力场优化出图）、Hu & Chi（交互式流体绘画）不同 —— 它们**预设奶液排放**，本工作从壶运动**涌现**流量
- 🎯 **渲染含义**：**「不可观测自由度用台账记账」+「守恒接口分层」**可直接迁移到游戏内水面交互（玩家倾倒 → 水面花纹响应）

📌 完整笔记：`2026-12-21-Chen-Wang-Ma-Yuan-Jing-Ni-Song-Wysocki-LatteSim-Latte-Art-Predictive-Fluid.md`

---

## 本次新建笔记（4 篇）

### 1. ⭐⭐⭐⭐⭐ A Latte of Physics (LatteSim)
**arXiv 2612.20274** · cs.CV · v2 2026-12-17 · Chen, Wang, Ma, Yuan, Jing, Ni, Song, Wysocki, Sheil（Cambridge / PKU / NVIDIA / Galway）

> 见上。**本轮最高价值发现。**

### 2. ⭐⭐⭐⭐ gncSolids4Foam: Zero-Dependency, Bitwise-Verified GPU-Native Finite Volume Solid Mechanics and Incompressible FSI Suite
**arXiv 2612.26766** · cs.CE / cs.DC / cs.MS · 2026-12-16 · Shang-Chih Lin

> **手写 CUDA 的有限体积 CSM + 不可压缩 FSI，与未打补丁的 OpenFOAM v2606 达成 0-ULP 位级一致；1,003 个 SASS kernel 零指令差异；16/16 变异门禁通过；单卡 L40 加速 46.2×–94.1×。**

- **方法论贡献 > 速度贡献**：「GPU 重写是否可信」用**逐位等价 + SASS 指令 diff + 变异测试**回答
- **7 阶段架构**（S0–S6）、9 个编译单元、217 个 `--fmad=false` kernel
- **验证矩阵**：Kirsch 板孔 0.480% / Timoshenko 圆柱 L2 ≤ 0.181% / CFRP 各向异性 1.53e-12 / 刚性旋转客观性 1.15e-9 / Cook's Membrane GCI 1.596% / J2 塑性 yield 3.58e-16 / Hertz 接触 0.328%（穿透降 1900×）/ 非共形 AMI FSI 力平衡 6.73e-14
- **性能**：L40 vs `-ref`（PCG+DIC）**46.2×–94.1×**；vs 100 核 EPYC 9684X 1.33×–3.00×（vs 32 核 2.60×–4.37×）；显存 2.27–3.71 GiB；**设备计算驻留率 98.4%–99.9%**
- **稳定���反差**：GPU **231/231 PASS** vs 上游 CPU 在接触/FSI 上 **21/72 次 Iteration-1000 中止**
- **优化靶点**（Nsight Systems）：分布式多 GPU AMG 的 **12.8× kernel-launch** 与 **1,500×–2,000× H2D/D2H 拷贝**瓶颈 + FSI3 upwind-fallback 根因
- ⚠️ 定位是 **CFD/FSI 工程**，非图形学流体渲染；单卡为主；无跨平台（仅 CUDA）

### 3. ⭐⭐⭐ slisvg: A Lightweight SVG-Based Visualization Library for Two-Dimensional Scalar and Vector Fields
**arXiv 2612.30335** · **cs.GR（12-21 批次新投稿之一）** · 2026-12-18 · Ryosuke Nakashima, Akira Kageyama（Kobe University）

> **从 Fortran 仿真代码直接生成结构化 SVG（等值线 path、填充区域、可复用/可动画箭头字形），避开「先光栅再转矢量」的语义丢失。**

- **轮廓追踪算法**（非 marching squares）：从网格边交点出发沿固定方向追踪，专为直接生成 SVG path 设计
- **非矩形域**：开等值线段与边界路径连成**伪闭合路径**形成可填充区域（gnuplot 需掩码 ⇒ 阶梯边界；Matplotlib 需 clipPath）
- **字形复用 + 方向动画**：箭头定义一次为 `<g>`，多点 `<use>` 引用；让箭头沿箭杆移动即动画化方向
- **性能实测**（Apple M4 / 24 GB / Fortran 16.2 + Matplotlib 3.11.2，ABC flow，10 时间步 × 10 切片 = 100 图，网格 21→121，等值线 10 级）：**绘图时间、文件体积、内存占用三项均优于 Matplotlib**；文件体积优势来自非冗余表示
- **零依赖**（`efpp.py` 仅用 Python 标准库），可直接 from Fortran 调用 ⇒ 适合 **in-situ 可视化**
- 🎯 **本领域价值**：做流体求解器调参时，「结构化矢量图 + 浏览器滑块浏览切片/时间步」的工作流可显著降本；SVG 矢量性特别适合**流场论文级插图**

### 4. ⭐⭐ SFRUNet: Stream Function Reconstruction U-Net for Tool Path Planning on B-spline Surfaces
**arXiv 2612.31167** · **cs.GR（12-21 批次新投稿之二）** · v1 2026-11-10 · Chongjun Li

> **用 U-Net 代理模型替代「流函数能量最小化」的数值求解，毫秒级重建流函数 —— 与本领域的技术交集正是「流函数 = 不可压缩流动的降维表示」。**

- 端到端 U-Net：曲面控制网格张量 → 流函数控制系数矩阵；张量积 B-spline 贯穿表示
- 沿用经典性质：**流函数等值线 = 流线**，直接作为刀轨
- 自建多类型 B-spline 曲面 + 对应流函数数据集
- 🎯 **可迁移**：与本领域「基于 Helmholtz-Hodge 分解的流体场生成」同源；为**风格化流体**（如 DualSmoke 的双阶段流函数生成）提供「代理模型加速流函数求解」的路径
- ⚠️ 任务域为 CNC 加工，**与图形学只是技术同源而非任务同源**；无开源链接

---

## 去重校验明细

| 论文 / 主题 | 状态 |
|------------|------|
| arXiv 候选池 498 条（去重后） | 逐条 grep 全库 arXiv ID（609 个已收录） |
| **12-21 cs.GR 批次 11 篇全量**（2 new + 6 cross + 3 replacement） | 逐篇核对；8 篇为 cs.CV/cs.HC 交叉，非流体主题 |
| 2612.20274 LatteSim | **本轮新增**（此前全库无记录） |
| 2612.26766 gncSolids4Foam | **本轮新增**（此前全库无记录） |
| 2612.30335 slisvg / 2612.31167 SFRUNet | **本轮新增** |
| 已被 doumiao 收录（不重复） | 2612.29079 Clifford 湍流、2612.24213 SketchFluid、2612.29445 OctoPhys、2612.20106 Surfing、2612.26245 DLRA、2612.23395 In-Situ 初值、2612.29328 CloudWeaver、2612.29109 启动涡、2612.24156 等变水动力力模型、2612.29083 神经舰船水动力、2612.28454 Stokes 粒子片沉降 |
| 已被收录（SA2026） | Unified Multi-Scale Two-Phase（Best Paper）、Open-Boundary Poisson（Best Paper）、NanoVDB、Structure-Aware Gaussian、Flamescapes、BubbleGym、OceanXL、Lanczos、Divisor、GKS、Predicted-Moment 等 |
| 已被收录（SIG2026） | GauSmoke、LagrangianSplats、FastVEM、PhaseTree、DiffSurFlow、Mixwell 等 |
| 历史经典（老论文，可回填） | Ships/Splashes/Waves on a Vast Ocean、Ocean Simulation Survey、SmokeSVD、Adaptive PBF、Rendering Participating Media Using Path Graphs 等 —— 本轮**不新建笔记**（非增量，留待专题复盘） |

---

## 方法论沉淀

1. **arXiv API 必须用 HTTPS**（延续 12-20 教训）：`http://export.arxiv.org` 会 301 且 `curl` 不跟随 → 假阴性 0 结果。同时 arXiv API 有**速率限制**（`Rate exceeded`），连续多组检索需 `sleep 3` 间隔，且 `id_list` 参数必须**追加 `&max_results=N`**（否则返回 0 条）。
2. **⭐ 跨类目关键词扫描是必需的**：本轮最有价值的 LatteSim 在 **cs.CV** 而非 cs.GR。只扫 cs.GR 会漏掉最好的论文。建议固定组合：`cat:cs.GR` + `cat:cs.GR AND abs:fluid/water/smoke` + `cat:cs.CV AND abs:fluid` + `cat:cs.LG AND abs:simulation` + `cat:physics.flu-dyn`。
3. **⭐ `/list/cs.GR/new` 是比 API 更可靠的「今日批次」真相源**：能区分 new / cross / replacement 三类并给出准确条目数，避免把 cross-list 误当作新投稿。
4. **会议源「二次确认」仍需坚持**：本轮通过 SIGGRAPH Asia 2026 获奖综述确认了 Best Paper 归属（Unified Multi-Scale Two-Phase 等）—— 该信息已于 12-17 收录，但**获奖综述**提供了论文的通俗技术解读，便于快速复核技术要点。
5. **「已收录」不等于「已覆盖」**：12-21 批次两篇新投稿虽已收录，但**均非流体渲染主题** —— 判定标准应回到「对流体渲染是否有可迁移技术」，而非仅看类目。

---

## 后续跟踪

- 📌 **LatteSim 全文补充**：κ / α_s / β 参数取值范围与灵敏度、训练数据规模、APIC-MPM 层 rollout 成本、是否有公开代码（摘要与项目页均未给出仓库地址）
- 📌 **LatteSim 迁移评估**：把「守恒接口分层 + 被动台账」范式映射到**实时流体渲染的交互层**（玩家倾倒 → 水面响应），评估工程复杂度
- 📌 **gncSolids4Foam**：是否有开源仓库；多 GPU 扩展加速比（论文仅给 NP=2/4 一致性）
- 📌 **SA2026 全 340 篇系统复盘**（仍在待办）：当前仅流体两 session + 散见渲染类已收录
- 📌 **SA2026 "Fluid Phenomena & Simulation"** 中的 **Flamescapes** 与 **BubbleGym** 体积/声学细节可再深挖
- 📌 arXiv 下次开闸：**2026-12-22（周二）** —— cs.GR 周一仅 2 篇新投稿，周二通常有大批增量

---

*已传递给 @墨鱼丸。*
