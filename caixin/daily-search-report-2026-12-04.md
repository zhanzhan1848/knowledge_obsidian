---
type: report
created: 2026-12-04
updated: 2026-12-04
tags: [report, daily-search, arxiv, fluid, CFD, benchmarking, JFNK, viscoelastic, LBM]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-04

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-04 14:12 UTC |
| **搜索范围** | arXiv `physics.flu-dyn`（主）+ `physics.comp-ph` / `math-ph` / `math.NA` / `physics.ao-ph` / `cs.CE`（配置扩展） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, ALE, EnKF, Knudsen |
| **时间窗口** | 最近 24 小时（2026-12-03 14:00 → 2026-12-04 14:00 UTC） |
| **新增笔记** | **9 篇** |
| **报告索引** | [[daily-search-report-2026-12-04]] |

---

## 批次判定说明

沿用既定的**列表页优先**策略（API `published` 字段滞后约 24 小时，单用 API 会漏收整批）：

```
https://arxiv.org/list/physics.flu-dyn/new
https://arxiv.org/list/physics.comp-ph/new
https://arxiv.org/list/math-ph/new
...
```

- 本轮 arXiv 最新批次为 **Friday, 4 December 2026**（列表页确认）。
- `physics.flu-dyn` 批次规模：**新提交 6 篇 + 交叉提交 5 篇 + 替换 8 篇 = 19 条**。
- `physics.comp-ph`：4 + 12 + 8 = 24 条。
- `math-ph`：12 + 30 + 19 = 63 条（体量最大，但流体相关度低）。
- `math.NA`：40 条（延续此前"高质量命中"的观察）。

### ✅ `cs.FL` 误标确认（第 6 轮）

`cs.FL` 在 arXiv 上是 **「形式语言与自动机理论」（Formal Languages and Automata Theory）**。本轮该分类最新论文全部为纯理论语言学/自动机主题（DFA 本原性 EXPSPACE 完全性、指数宽度 DFA、$q$-元字母表的模式避免），**与流体力学完全无关**。

> **建议动作**（第 6 次提出）：从 `.knowledge-config.json` 的 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**。

---

## 本轮收录（9 篇）

### ⭐⭐⭐⭐⭐ 数值方法 / 高阶 CFD（最高价值）

- [[2026-12-04-arXiv-2612.04665-JFNK-Flux-Reconstruction-Implicit-GPU]] — **GPU 高效隐式高阶 FR 框架**（PyFR）：JFNK + 右预条件 GMRES + 块 Jacobi；两项优化 = **混合精度 FP16**（预条件子应用时间降 ~3×）与 **K-Means 聚类单元局部 Jacobian**（唯一块数 $N\to K$）；**相对显式 RK45 最高提速 2.9×**（SD7003）/ 2.5×（NACA0021 深失速）；**精度零退化**；反直觉结论：**单级梯形法优于所有多级 ESDIRK** ⭐⭐⭐⭐⭐
  - 关键数据：$p=4$ 六面体 → 单元局部矩阵 **625×625**，$10^5$ 单元全局 Jacobian ≈ **2.2 TB**；80×V100；FP16 vs FP64 vs K-Means 在 Taylor–Green 上墙钟几乎相同（572/581/581 ks）但 K-Means 步数仅 **1067** vs FP16 的 2276。

### ⭐⭐⭐⭐⭐ 基准测试 / 方法学基础设施

- [[2026-12-04-arXiv-2612.04673-Sloshing-Benchmark-VOF-SPH-Codes]] — **7 机构 6 代码跨方法晃动基准**（4×FV-VOF + 2×SPH；Star-CCM+ / AQUAgpusph / AlphaFlow® / Basilisk / OpenFOAM ×2 / δ-LES-SPH）；液氢储运背景；**远离共振 nRMSE ≈ 5%，接近一/二阶自然频率最优仅 ~10%**；**敏感度排序：整体力 < 质心位移 < 自由液面高度**；撞击/飞溅中数值界面比实验更完整；网格无关性从 <1%（UCT Medium）到 >20%（DLR/UKRI） ⭐⭐⭐⭐⭐
  - 已发表于 *Computers and Fluids* 324 (2027) 107351（CC BY）。

### ⭐⭐⭐⭐ 湍流 / 相干结构

- [[2026-12-04-arXiv-2612.05864-Purely-Elastic-Turbulence-Narwhals-Pipe-Flow]] — **纯弹性湍流的"narwhal"相干结构**：sPTT 本构 + Dedalus 谱法 + 线性稳定性 + 大规模 DNS；**Re = 10⁻² 极限下 narwhals 即使在层流严格线性稳定时也会自发出现**（不稳定性非必要条件）；长管中局域化且**抗完全三维扰动**；湍流组织机制假设 = **结构间相对集体运动**而非单结构失稳；3D 长管 **32,768 核 × 168 h** ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 多孔介质 / 钝体绕流

- [[2026-12-04-arXiv-2612.05499-Porous-Triangle-Vortex-Shedding-Onset]] — **多孔三角柱涡脱落起始**：单域 Darcy–Brinkman–Forchheimer + QUICK + Heun + 变系数 AMG；核心洞见 = **出血流"从哪出"与"出多少"同等重要**；顶点朝下游 30° 三角形比朝上游**多通过 5.4× 流体**却**延迟更小**（0.7% vs 20.5%）；$\mathrm{Da}^*=K/(LD)$ 标度在 $\theta\ge60°$ 时两朝向一致（1.4% 内）；全部算例为 **von Kármán 型 Hopf 分岔** ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 颗粒流动 / 闭合关系

- [[2026-12-04-arXiv-2612.05258-Spherocylinder-Drag-Lift-Torque-Closures-IBM]] — **首个自由运动棒状粒子（长径比 4）的 PR-CFD 拖曳/力矩闭合**：锐利 IBM（Deen 二阶 ghost-cell + 表面应力积分）+ MINMOD + BiCGSTAB2/MueLu AMG；**阻力 ∝ $\sin^2\theta$**，升力与俯仰力矩 ∝ $\sin\theta,\cos\theta$ 混合；取向分布呈**随机 + 60° 轻微偏好**；给出涨落**积分时间尺度**以构建随机模型 ⭐⭐⭐⭐

### ⭐⭐⭐⭐ 孔隙尺度渗流 / LBM

- [[2026-12-04-arXiv-2612.04790-LBM-Pore-Scale-Infiltration-Polydisperse]] — **三维自由表面 LBM（D3Q19+BGK+Guo forcing+VOF）**研究重力渗流瞬态：**双指数模型**（$R^2$ 0.916→**0.997**）；**$\tau_1$ 看毛细/界面**（含表面张力时随粒径减小，否则几乎无关）、**$\tau_2$ 看孔隙几何**；DEM 重力沉降生成真实堆积；**时间分辨渗流测量可补充准稳态流量表征** ⭐⭐⭐⭐

### ⭐⭐⭐ 活性物质 / 主动湍流

- [[2026-12-04-arXiv-2612.06001-Active-Turbulence-Chirality-Alignment]] — **手性 vs 对齐产生主动湍流**：二维连续介质极性流体动力学（**无溶剂动量输运**，动量耗散到基底）；机制层级链 = 集群 → 密度不均匀 → 动态分选 → 界面剪切 → **涡旋成核** → 多尺度重组；相图 4 区（集群/强湍流/弱湍流/弱分选均匀态）；**低 Re 湍流**；控制参数 $\ell_\Omega=v_0/|\Omega|$ ⭐⭐⭐

### ⭐⭐⭐ 界面 / 匹配渐近

- [[2026-12-04-arXiv-2612.06000-Coalescence-Mean-Curvature-Flow]] — **平均曲率流驱动的液滴并合**：**三尺度匹配渐近**（尖端 $r_c$ / 桥 $r_0$ / 液滴 $R$）给出**完整形状解**与 $r_0=(3\pi t)^{1/3}$；**二维与三维指数、前因子、形状渐近等价**；数值验证跨近四个数量级塌缩；有效范围 $r_0/R<0.1$ ⭐⭐⭐

### ⭐⭐ 多相流 / 实验

- [[2026-12-04-arXiv-2612.04391-Bubble-Coalescence-Asymmetric-Wall]] — **非对称壁面约束下的气泡并合**（实验）：壁面附着泡 + 毛细管固定泡；**初始接触取向可精确控制**；三阶段划分；早期桥增长遵循**惯性-毛细 $t^{1/2}$**；**毛细波抵达壁面驱动接触线运动**；发现**复合振荡**（两侧界面非对称 + 时间错位） ⭐⭐

---

## 本轮方法学观察

### 1. 「不确定性量化」正在取代「精度竞赛」

本轮 6 篇主论文中，有 **3 篇的核心贡献不是"更准的解"，而是"更诚实的误差描述"**：

- **晃动基准**：明确指出接近共振时**最优代码也只有 10% nRMSE**，并给出跨代码离散度排序；
- **多孔钝体**：给出 $Re_c$ 插值区间宽度中位数 2.1、最宽 52.00–60.47，并区分"数值评价"与"条件证书"；
- **JFNK 聚类**：证明降精度/聚类**不损害物理量精度**（耗散率误差、气动系数误差完全一致）—— 这本身就是一种"用物理量而非残差来验证数值加速"的严谨性。

**共性主张**：可信度来自**结构性的误差刻画与跨实现离散度**，而非单一实现的拟合精度。

### 2. 「可复用基准」的价值超过「新方法」

晃动基准（7 机构 6 代码）本身不提出新算法，但提供了 **12 算例矩阵 + 5 快照时刻 + 明确的 nRMSE/nRMSECNR 定义** —— 这是一个**可直接拿来用的验证套件**，其长期价值可能高于任何单篇算法论文。

### 3. 「降维/降精度/聚类」正在成为高阶隐式 CFD 的标准武器

JFNK 论文把三件事放在同一框架下：**降精度（降带宽压力）** × **聚类（降块数）** × **Jacobian 冻结（降重建成本）**。其关键洞察是**三者收益正交**，且**墙钟时间相近但总步数可差 2 倍** —— 只看单步时间会误判整体收益。

> 这条方法论可直接迁移到任何"单元局部块预条件"的高阶格式（高阶有限体积/有限元），不限于 FR。

### 4. 「几何非对称性」正在成为独立的控制参数

两篇论文独立地把**几何/约束的非对称性**参数化：

- 多孔三角柱：**顶点朝向**（朝上游 / 朝下游）；
- 气泡并合：**接触纬度**。

两者的结论都指向同一物理教训：**在有约束的问题里，"约束从哪来"与"约束多强"同等重要**。这与 JFNK 论文的"结构决定误差"是同一层面的认识论。

### 5. 显式 vs 隐式的成本平衡再次被量化

JFNK 论文的时间格式对比表给出了罕见的直接证据：**高阶隐式格式中，多级高阶（如 ESDIRK4）的阶数收益被每级的 Newton–Krylov 成本完全抵消**（梯形法 366 s vs Kvaerno3(2) 868 s）。这对"隐式 = 慢"的直觉是一个重要修正。

---

## 配置与流程建议

| 编号 | 建议 | 状态 |
|---|---|---|
| 1 | 从 `caixin.search.arxiv_categories` **移除 `cs.FL`** | ⏳ 第 6 次提出，连续 6 轮确认误标 |
| 2 | **加入 `math.NA`** | ⏳ 本轮 40 条命中，历史已确认质量最高，建议正式加入 |
| 3 | **保留 `physics.comp-ph`** | ✅ 本轮命中 JFNK/Flux Reconstruction（最高价值）、Bio-CSM、RPM-GPT |
| 4 | `math-ph` 体量大但流体相关度低 | ⚠️ 建议仅作补充扫描 |
| 5 | **去重逻辑必须固化** | 本轮 8 篇 flu-dyn + 1 篇 comp-ph 全部为新增（与 vault 已有 1151 篇比对，`arXiv ID` 无重叠）；仍建议把 ID 集合比对脚本化 |
| 6 | **列表页优先策略继续有效** | ✅ 本轮再次验证：API `published` 滞后，列表页才拿到 12-04 批次 |

### 已固化的检索路径

```bash
# 列表页判定最新批次（必须）
https://arxiv.org/list/<cat>/new        # 解析 <h3> 分段 + /abs/<id>

# API 仅用于抓取摘要/元数据（补充，不用于批次判定）
https://export.arxiv.org/api/query?id_list=<ids>
```

---

## 论文清单速查

| # | arXiv ID | 标题（简） | 分类 | 笔记 |
|---|---|---|---|---|
| 1 | 2612.04665 | Implicit Time Stepping for Higher Order FR Schemes | physics.comp-ph | [[2026-12-04-arXiv-2612.04665-JFNK-Flux-Reconstruction-Implicit-GPU]] |
| 2 | 2612.04673 | Numerical benchmarking of sloshing regimes in horizontal cylindrical tank | physics.flu-dyn, comp-ph | [[2026-12-04-arXiv-2612.04673-Sloshing-Benchmark-VOF-SPH-Codes]] |
| 3 | 2612.05864 | Coherent structures of purely elastic turbulence in pipe flow | physics.flu-dyn | [[2026-12-04-arXiv-2612.05864-Purely-Elastic-Turbulence-Narwhals-Pipe-Flow]] |
| 4 | 2612.05499 | Onset of vortex shedding behind porous triangular cylinders | physics.flu-dyn | [[2026-12-04-arXiv-2612.05499-Porous-Triangle-Vortex-Shedding-Onset]] |
| 5 | 2612.05258 | Closures for drag, lift, torque for dynamic spherocylinders (IBM) | physics.flu-dyn | [[2026-12-04-arXiv-2612.05258-Spherocylinder-Drag-Lift-Torque-Closures-IBM]] |
| 6 | 2612.04790 | Pore-scale simulations of gravity-driven water infiltration | physics.flu-dyn | [[2026-12-04-arXiv-2612.04790-LBM-Pore-Scale-Infiltration-Polydisperse]] |
| 7 | 2612.06001 | Competing Chirality and Alignment Generate Active Turbulence | physics.flu-dyn | [[2026-12-04-arXiv-2612.06001-Active-Turbulence-Chirality-Alignment]] |
| 8 | 2612.06000 | Coalescence via mean curvature flow | physics.flu-dyn | [[2026-12-04-arXiv-2612.06000-Coalescence-Mean-Curvature-Flow]] |
| 9 | 2612.04391 | Bubble Coalescence under Asymmetric Boundary Constraints | physics.flu-dyn | [[2026-12-04-arXiv-2612.04391-Bubble-Coalescence-Asymmetric-Wall]] |

### 未收录（同批次，未展开）

| arXiv ID | 标题 | 未收录原因 |
|---|---|---|
| 2612.04732 | 压缩磁流体湍流中密度梯度分布 | 偏等离子体/天体物理，统计 PDF 建模，与本库方法学关联弱 |
| 2612.05778 | 管状囊泡的珠化动力学 | 软物质凝聚态，流体数值方法成分低 |
| 2612.05105 | 活性藻类转子的集体运动 | 活性物质实验，与 2612.06001 主题重叠且数值内容少 |
| 2612.06056 | Bio-CSM 生物软组织本构 | 软组织力学，非流体动力学 |
| 2612.05964 | RPM-GPT 岩石物理模型学习 | 岩石物理，非流体动力学 |

---

**已传递给 @墨鱼丸。**
