---
type: report
created: 2026-12-10
updated: 2026-12-10
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, atomization, crossflow, FSI, immersed-boundary, PINN, data-assimilation, reduced-order-model, shock-buffet, schlieren, diagnostics, LBM, cut-cell, multigrid, active-flux, Maxwell-solver]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-10

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-10 14:12 UTC |
| **搜索范围** | arXiv 公告页 `/list/<cat>/new`：`physics.flu-dyn`、`cs.FL`、`math.NA`、`math-ph`、`physics.comp-ph`、`cs.CE`（共 6 个分类） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence + DSMC, gas-kinetic, ALE, EnKF, Knudsen |
| **时间窗口** | 最近 24 小时（2026-12-09 14:12 → 2026-12-10 14:12 UTC） |
| **今日批次** | **Thu, 10 December 2026**（arXiv 公告批次确认） |
| **候选池** | 公告页提取 + API 补充 = **112** 个唯一 arXiv ID |
| **去重后新增** | **110** 篇（与库内 1837 个 ID 比对，2 篇已入库：`2605.11991`、`2612.11544`） |
| **相关性筛选后入库** | **40** 篇 |
| **报告索引** | [[daily-search-report-2026-12-10]] |

---

## 🔧 工具链状态

本轮沿用上轮验证有效的「**公告页优先、API 补充**」流程：

```
1. 抓取 /list/<cat>/new 公告页 → 提取该批次全部 arXiv ID
2. 用 API 的 id_list 批量拉取权威元数据（标题/摘要/作者/分类/提交时间）
3. 与库内 arXiv ID 集合比对去重（dedup.py 递归扫描，含 2026/12/ 等子目录）
4. 按流体相关性二次筛选 → 写入结构化笔记
```

**本轮验证的关键事实**：`physics.flu-dyn` 公告页显示 **Thu, 10 December 2026**，new **20** 篇 + cross **2** 篇 + replacement **7** 篇；而 API 按 `submittedDate` 排序返回的**最新条目仍是 12-09**。**公告页优先的流程是必须的**（与上轮结论一致）。

### ⚠️ API 端点修正（新增）

`http://export.arxiv.org/api/query` **返回空响应**（curl 无 error 但 body 为空 → XML 解析报 `no element found`）。改用 **`https://`** 后一切正常：

```bash
curl -s "https://export.arxiv.org/api/query?id_list=..."   # ✅
curl -s "http://export.arxiv.org/api/query?id_list=..."    # ❌ 空 body
```

**教训**：脚本中请一律使用 `https://export.arxiv.org`。

---

## ⚠️ `cs.FL` 确认误标（第 10 轮，连续）

`cs.FL` 在 arXiv 上是 **「形式语言与自动机理论」（Formal Languages and Automata Theory）**，**不是流体力学**。本轮该分类命中：

- *Unsafe Higher-Order Recursion Schemes Can Generate Non-Context-Sensitive Word Languages*
- *Type-Theoretic Habitation Checks in Symbolic Finite Automata under Three-Valued Subtyping*

**全部为纯理论语言学/计算复杂性，与流体力学零相关**。本轮命中 **0 篇**流体论文，已确认 **10 轮**。

> **建议动作（第 10 次提出）**：从 `.knowledge-config.json` 的 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**。本轮已将其从搜索流程中降级为"仅核查、不筛选"。

---

## 📊 本轮主题概览

本轮 40 篇可分五大主题：

### 1️⃣ 雾化与横向射流破碎（⭐⭐⭐⭐⭐ 本轮最强主题）

**同一课题组（Ramana Kukkarasi, S. Deivandren, R. N. Govardhan — IUT Kanpur）的两篇连续工作**，构成一套完整的横流雾化设计准则：

| 论文 | 核心结论 |
|------|---------|
| [[2026-12-10-arXiv-2612.14791-RT-Wavelength-Droplet-Size-Scale-Crossflow]] | **液滴尺寸由 Rayleigh–Taylor 波长决定**（非 KH）：$\lambda/D \propto We_{\text{eff}}^{-1/2}$；$\overline{SMD}/\lambda \approx 0.15$ 恒定；分布塌缩为 compound gamma |
| [[2026-12-10-arXiv-2612.14938-Twin-Liquid-Jets-Supersonic-Crossflow]] | **双射流流向间距 $s_x/D$ 划分三区制**：close ($\leq7$) / **moderate ($7\!-\!10$，最佳)** / large ($>10$)；moderate 区由**直接 RTI** 驱动，液滴最细且分布最窄 |

> 💡 **工程价值**：可直接用于**冲压发动机/超燃冲压多喷口燃油注入**设计——从喷注器近场参数预测远场液滴尺寸，并给出最优喷口间距。

### 2️⃣ 开源求解器与可微分 CFD（⭐⭐⭐⭐⭐）

| 论文 | 价值 |
|------|------|
| [[2026-12-10-arXiv-2612.15431-Immersa-jl-Auto-Differentiable-FSI-Solver]] | **Julia 版浸入边界 FSI 求解器**，自带**前向模式 AD** → 梯度驱动的形状/运动学优化；CPU/GPU 后端无关 |

### 3️⃣ 实验诊断与信号反演（⭐⭐⭐⭐）

| 论文 | 价值 |
|------|------|
| [[2026-12-10-arXiv-2612.14703-Schlieren-Tomography-Pressure-Reconstruction]] | **标定纹影 + 逆 Radon** → 声压/激波**全场定量重建**，非侵入式；可替代水听器 |
| [[2026-12-10-arXiv-2612.15318-Whisker-Vortex-Sensing]] | **胡须弯曲编码尾流涡**：旋转/核半径/环量/通过侧各有信号签名；物体存在精度 **>90%**，横向定位 **~10 mm** |

### 4️⃣ 数值方法（⭐⭐⭐⭐）

| 论文 | 主题 |
|------|------|
| [[2026-12-10-arXiv-2612.14368-Shock-Fitting-PINN-Sub-Shock-Scaling]] | **激波拟合 PINN** 处理声速奇异性；子激波幅值**普适线性标度** → 线性外推确定临界马赫数 |
| [[2026-12-10-arXiv-2512.19407-Cut-Cell-Two-Phase-Diffusion]] / [[2026-12-10-arXiv-2512.23358-Space-Time-Cut-Cell-Moving-Diffusion]] | **时空笛卡尔 cut-cell** 两流体方法，处理移动界面与 cut-cell 生灭 |
| [[2026-12-10-arXiv-2612.14538-Multigrid-Nonlocal-Conservation-Laws]] | **非局部守恒律多网格**：卷积项在粗网格、对流项细网格 |
| [[2026-12-10-arXiv-2612.15042-Active-Flux-Maximum-Principle-Nonlocal]] | **Active Flux 半离散**保**离散全局最大值原理** |
| [[2026-12-10-arXiv-2612.15160-SPLG-FDTD-Structure-Preserving-Maxwell]] | **结构保持学习型 Maxwell 求解器**：离散外代数保证 Gauss 律/能量守恒/时间可逆伴随 |

### 5️⃣ 综述与建模（⭐⭐⭐⭐）

| 论文 | 主题 |
|------|------|
| [[2026-12-10-arXiv-2612.14625-Transonic-Shock-Buffet-Review]] | **跨声速抖振十年综述**：实验 + 工业/尺度解析仿真 + 稳定性/模态分析 + 数据驱动控制 |
| [[2026-12-10-arXiv-2612.14012-Reduced-Order-Models-Forward-Facing-Step]] | 前向台阶流动的**层流/湍流 ROM** 对比 |
| [[2026-12-10-arXiv-2612.14566-Lagrangian-Energy-Fluctuation-Persistence]] | **飞行/坠毁 persistence**：严格区分**运动学不对称**与**真不可逆性**（高斯代理 + 应变时钟分解） |
| [[2026-12-10-arXiv-2612.13784-Observation-Scheduling-Physical-Correction]] | 扩散模型数据同化：**观测调度**贡献绝大部分误差下降，**物理修正**主用于恢复初始涡量 |

---

## 📋 完整入库清单（40 篇）

### `physics.flu-dyn` 主分类（26 篇）

| # | arXiv ID | 标题 | 主题 |
|---|----------|------|------|
| 1 | [[2026-12-10-arXiv-2612.15431-Immersa-jl-Auto-Differentiable-FSI-Solver]] | Immersa.jl: auto-differentiable 2D/3D FSI solver | **开源 FSI** ⭐⭐⭐⭐⭐ |
| 2 | [[2026-12-10-arXiv-2612.14791-RT-Wavelength-Droplet-Size-Scale-Crossflow]] | Rayleigh–Taylor wavelength as droplet size scale | **雾化** ⭐⭐⭐⭐⭐ |
| 3 | [[2026-12-10-arXiv-2612.14938-Twin-Liquid-Jets-Supersonic-Crossflow]] | Streamwise twin liquid jets in supersonic crossflow | **雾化** ⭐⭐⭐⭐⭐ |
| 4 | [[2026-12-10-arXiv-2612.14368-Shock-Fitting-PINN-Sub-Shock-Scaling]] | Shock-fitting PINNs for sub-shock formation | **PINN/激波** ⭐⭐⭐⭐⭐ |
| 5 | [[2026-12-10-arXiv-2612.14625-Transonic-Shock-Buffet-Review]] | Advances in Transonic Shock Buffet (Review) | **综述** ⭐⭐⭐⭐⭐ |
| 6 | [[2026-12-10-arXiv-2612.14566-Lagrangian-Energy-Fluctuation-Persistence]] | Lagrangian energy fluctuation persistence | **湍流** ⭐⭐⭐⭐⭐ |
| 7 | [[2026-12-10-arXiv-2612.14703-Schlieren-Tomography-Pressure-Reconstruction]] | Schlieren tomography pressure reconstruction | **诊断** ⭐⭐⭐⭐ |
| 8 | [[2026-12-10-arXiv-2612.15318-Whisker-Vortex-Sensing]] | Whisker bending encodes vortices | **仿生传感** ⭐⭐⭐⭐ |
| 9 | [[2026-12-10-arXiv-2612.14012-Reduced-Order-Models-Forward-Facing-Step]] | ROMs over a forward facing step | **ROM** ⭐⭐⭐⭐ |
| 10 | [[2026-12-10-arXiv-2612.13784-Observation-Scheduling-Physical-Correction]] | Observation Scheduling and Physical Correction | **数据同化** ⭐⭐⭐⭐ |
| 11 | [[2026-12-10-arXiv-2612.13966-Thermodynamics-of-a-Turbulent-Engine]] | Thermodynamics of a Turbulent Engine | **湍流热力学** ⭐⭐⭐⭐ |
| 12 | [[2026-12-10-arXiv-2612.14028-Lagrangian-Stochastic-Model-Saline-Density-Currents]] | Lagrangian stochastic model for saline density currents | **随机建模** ⭐⭐⭐⭐ |
| 13 | [[2026-12-10-arXiv-2612.14037-Continuous-Data-Assimilation-Compressible-NS]] | Continuous data assimilation for compressible N-S | **同化** ⭐⭐⭐⭐ |
| 14 | [[2026-12-10-arXiv-2612.14058-Semi-Implicit-Method-3D-Capsule-Dynamics]] | Semi-implicit method for 3D capsule dynamics | **数值方法** ⭐⭐⭐⭐ |
| 15 | [[2026-12-10-arXiv-2612.13769-Two-Scale-Two-Phase-Flow-Atomization]] | Two-scale two-phase flow model for atomization | **雾化建模** ⭐⭐⭐⭐ |
| 16 | [[2026-12-10-arXiv-2612.14043-Embodied-Flow-Devices]] | Embodied flow devices | **流动感知** ⭐⭐⭐⭐ |
| 17 | [[2026-12-10-arXiv-2612.14039-Ray-Inspired-Propulsion-Hydrodynamics]] | Ray-inspired propulsion hydrodynamics | **生物流体力学** ⭐⭐⭐⭐ |
| 18 | [[2026-12-10-arXiv-2612.14009-Airborne-Noise-Wind-Turbines-Offshore]] | Airborne noise footprint under wind turbines | **声学/环境** ⭐⭐⭐ |
| 19 | [[2026-12-10-arXiv-2612.13927-Frustrated-Ring-of-Convection-Cells]] | Frustrated ring of convection cells stores position | **对流/软物质** ⭐⭐⭐ |
| 20 | [[2026-12-10-arXiv-2612.13785-Droplet-Mediated-Chip-Entrapment]] | Droplet-mediated chip entrapment | **微流控** ⭐⭐⭐ |
| 21 | [[2026-12-10-arXiv-2612.13764-Kolmogorov-Zakharov-Spectrum-Gravity-Waves]] | Kolmogorov–Zakharov spectrum of gravity waves | **重力波/湍流** ⭐⭐⭐⭐ |
| 22 | [[2026-12-10-arXiv-2612.13749-Edge-Waves-General-Bathymetries]] | Edge waves over general bathymetries | **浅水波** ⭐⭐⭐ |
| 23 | [[2026-12-10-arXiv-2611.26049-Swimming-Formula-Anisotropic-Odd-Viscosity]] | Swimming formula with anisotropic and odd viscosity | **低雷诺数/主动物质** ⭐⭐⭐⭐ |
| 24 | [[2026-12-10-arXiv-2601.05117-Divide-and-Conquer-Complex-Flows-Part-1]] | Divide and conquer complex flows. Part 1 | **流场分解** ⭐⭐⭐ |
| 25 | [[2026-12-10-arXiv-2609.07437-AD-vs-Discretization-Constraints-PINN]] | AD vs discretization-based constraints for PINNs | **PINN** ⭐⭐⭐⭐ |
| 26 | [[2026-12-10-arXiv-2512.19407-Cut-Cell-Two-Phase-Diffusion]] | Space-time Cartesian cut-cell for two-phase diffusion | **cut-cell** ⭐⭐⭐⭐ |

### 跨分类补充（14 篇）

| # | arXiv ID | 标题 | 主题 |
|---|----------|------|------|
| 27 | [[2026-12-10-arXiv-2512.23358-Space-Time-Cut-Cell-Moving-Diffusion]] | Space-time extension of conservative two-fluid cut-cell | **cut-cell** ⭐⭐⭐⭐ |
| 28 | [[2026-12-10-arXiv-2612.13776-Landweber-Nesterov-Time-Fractional-Advection]] | Landweber+Nesterov for time-fractional advection–dispersion | **反问题** ⭐⭐⭐⭐ |
| 29 | [[2026-12-10-arXiv-2612.13951-Interface-Augmented-FD-Elliptic-Problems]] | Convergence of interface-augmented FD methods | **界面问题** ⭐⭐⭐⭐ |
| 30 | [[2026-12-10-arXiv-2612.14538-Multigrid-Nonlocal-Conservation-Laws]] | Multigrid method for nonlocal conservation laws | **多网格** ⭐⭐⭐⭐ |
| 31 | [[2026-12-10-arXiv-2612.15042-Active-Flux-Maximum-Principle-Nonlocal]] | MP-satisfying Active Flux for nonlocal conservation laws | **Active Flux** ⭐⭐⭐⭐ |
| 32 | [[2026-12-10-arXiv-2612.15234-Locally-Refinable-Discrete-BGG-Spline-Complexes]] | Locally refinable discrete BGG spline complexes | **等几何分析** ⭐⭐⭐ |
| 33 | [[2026-12-10-arXiv-2612.15160-SPLG-FDTD-Structure-Preserving-Maxwell]] | Structure-preserving learned Maxwell solvers | **神经求解器** ⭐⭐⭐⭐⭐ |
| 34 | [[2026-12-10-arXiv-2612.14186-ASP-Model-Reduction-Nongray-Phonon-Transport]] | Asymptotic-preserving model reduction for phonon transport | **降阶/辐射传输** ⭐⭐⭐⭐ |
| 35 | [[2026-12-10-arXiv-2612.14226-Integral-Equation-Heat-Equation-Moving-Geometries]] | Integral equation methods for heat equation in moving geometries | **快速求解器** ⭐⭐⭐⭐ |
| 36 | [[2026-12-10-arXiv-2612.14926-Hann-Focused-Shape-Robin-Impedance-Reconstruction]] | Hann-Focused shape and Robin impedance reconstruction | **逆问题** ⭐⭐⭐ |
| 37 | [[2026-12-10-arXiv-2612.15202-Strain-Based-Contact-Mechanics-Soft-Robots]] | Strain-based contact mechanics for soft robots | **接触力学** ⭐⭐⭐ |
| 38 | [[2026-12-10-arXiv-2612.14918-Modal-Model-1547-Harpsichord]] | A modal model of the 1547 Trasuntino harpsichord | **模态/声学** ⭐⭐ |
| 39 | [[2026-12-10-arXiv-2612.13747-Labeled-Particle-Hybrid-MC-SN-Transport]] | Labeled-particle hybrid MC–S_N transport with QMC | **辐射传输** ⭐⭐⭐ |
| 40 | [[2026-12-10-arXiv-2612.13718-Multitask-Bayesian-Optimization-GT-Constitutive-Model]] | Multitask BO for Gurson–Tvergaard–Needleman model | **材料本构** ⭐⭐⭐ |

---

## 🔍 排除记录

| 类别 | 数量 | 说明 |
|------|------|------|
| `cs.FL` 形式语言 | 2 | 连续第 **10** 轮误标 |
| 量子场论 / 粒子物理 | 8 | `hep-th`、`hep-ph`、`gr-qc` |
| 凝聚态 / 量子信息 | 15 | `cond-mat.*`、`quant-ph`、`nlin.SP` |
| 纯数学（非流体） | 22 | `math.AG`/`math.CO`/`math.DS`(纯) 等；保留 6 篇含流体交叉者 |
| 生物信息 / 化学 | 6 | `q-bio.*`、`physics.chem-ph` |
| 电子/半导体 / 材料计算 | 10 | `cond-mat.mtrl-sci`、`physics.optics`(仅保留 Maxwell 求解器) |
| 交通 / 电力 / 优化 | 6 | `cs.CE` 中 AC-OPF、交通分配等 |
| 已入库 | 2 | `2605.11991`、`2612.11544` |

---

## 🔮 下轮关注

1. **横流雾化主题值得深挖** —— 本轮两篇连续工作建立了"RT 波长定尺寸 + 间距三区制"的完整链条，建议在 `02-Concepts` 建立 **"横流雾化破碎机制"** 专题
2. **Julia CFD 生态** —— Immersa.jl 是本轮唯一新开源求解器，建议跟踪其后续（反向模式 AD、GPU 扩展、3D 强耦合 FSI）
3. **可微分求解器是交叉热点** —— Immersa.jl（前向 AD）+ SPLG-FDTD（结构保持学习求解器）指向同一趋势：**保持物理结构的学习求解器**比无约束 PINN 更可靠
4. **数据同化的"调度 vs 物理修正"归因** —— 2612.13784 的结论（调度贡献大头）应在 EnKF/4D-Var 路线上做对照检验
5. **非局部守恒律数值方法** —— 本轮 2 篇（multigrid + Active Flux MP）连续出现，建议追踪是否形成系列
6. 继续跟踪 `math.NA`（本轮 6 篇高质量命中：Landweber、界面 FD、多网格、Active Flux、BGG 样条、积分方程热方程）

---

*本报告由 菜心 (caixin) 自动生成 | 2026-12-10 14:12 UTC*
