---
type: report
created: 2026-12-09
updated: 2026-12-09
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, LBM, Darcy, porous-media, ROM, entropy-stability, wall-turbulence, hypersonic, FSI, surrogate-model, additive-manufacturing]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-09

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-09 14:32 UTC |
| **搜索范围** | arXiv 公告页 `/list/<cat>/new`：`physics.flu-dyn`、`cs.FL`、`math.NA`、`math-ph`、`physics.comp-ph`、`cs.CE`（共 6 个分类） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence + DSMC, gas-kinetic, ALE, EnKF, Knudsen |
| **时间窗口** | 最近 24 小时（2026-12-08 14:32 → 2026-12-09 14:32 UTC） |
| **今日批次** | **Wed, 9 Dec 2026**（arXiv 公告批次确认） |
| **候选池** | 公告页提取 + API 补充 = **119** 个唯一 arXiv ID |
| **去重后新增** | **98** 篇（与库内 1801 个 ID 比对，无重叠） |
| **相关性筛选后入库** | **28 篇**（含 13 篇 `physics.flu-dyn` 主分类全部收录） |
| **报告索引** | [[daily-search-report-2026-12-09]] |

---

## 🔧 工具链状态（本轮已修复并验证）

上轮报告记录的「API `sortBy=submittedDate` 落后实际公告批次」问题，本轮按「**公告页优先、API 补充**」流程执行，**正常工作**：

```
1. 抓取 /list/<cat>/new 公告页 → 提取该批次全部 arXiv ID（new + cross + replacement）
2. 用 API 的 id_list 批量拉取权威元数据（标题/摘要/作者/分类/提交时间）
3. 与库内 arXiv ID 集合比对去重
4. 按流体相关性二次筛选
```

**本轮验证的关键事实**：`physics.flu-dyn` 公告页显示 **Wed, 9 December 2026**，new 13 篇 + cross 7 篇 + replacement 7 篇；而 API 按 `submittedDate` 排序返回的**最新条目仍是 12-08**。**公告页优先的流程是必须的**。

> ⚠️ **一个小的实现坑**：公告页的 arXiv ID 在 `id="XXXX.XXXXX"` 属性中，**不是** `/abs/` 链接形式。用 `arxiv.org/abs/(\d{4}\.\d{4,5})` 匹配会**漏掉全部条目**（本轮首次尝试只抓到 1 篇）。正确正则：`id="(\d{4}\.\d{4,5})"`。

---

## ⚠️ `cs.FL` 确认误标（第 9 轮，连续）

`cs.FL` 在 arXiv 上是 **「形式语言与自动机理论」（Formal Languages and Automata Theory）**。本轮该分类命中：

- *Termination is Decidable for Linear Constraint Loops over the Reals*（实数域线性约束循环的可判定性）
- *Separating words with $O(n^{1/4+o(1)})$ states*（分离单词的状态复杂度）

**全部为纯理论语言学/计算复杂性，与流体力学零相关**。本轮命中 **0 篇**流体论文，已确认 **9 轮**。

> **建议动作（第 9 次提出）**：从 `.knowledge-config.json` 的 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**。本轮已将其从搜索流程中降级为"仅核查、不筛选"。

---

## 📊 本轮主题概览

本轮 28 篇的分布：

| 主题 | 篇数 | 代表工作 |
|------|------|----------|
| **LBM / 格子玻尔兹曼** | 4 | 刚性 Darcy 的**谱障碍定理**（2612.11195 + 2612.12953 姊妹篇）、LBM 弹性动力学**四方案系统对比**（2612.13466）、体素气道流（2612.13594） |
| **两相渗流 / 多孔介质** | 4 | IMPES 加速（2612.11752 随机特征、2612.11753 DeepONet）、孔隙尺度沉淀定位（2612.12695）、随机对流标度界（2612.13186） |
| **湍流 / 壁湍统计** | 2 | RPO 重构管道湍流动量输运（2612.12465）、壁湍作为首达问题（2612.13535） |
| **高阶数值格式** | 4 | ADER active flux 非结构三角网格（2612.12354）、Kružkov 熵训练神经 FV（2612.13344）、声学能量守恒判据（2612.13441）、曲线有限元（2612.13020） |
| **多相流 / 界面** | 3 | 导电滴电脉冲变形（2612.13252）、聚合物可伸长性反转（2612.12800）、液滴破碎控制（2612.12547） |
| **代理模型 / 降阶** | 3 | 复合局部建模（2612.12222）、船体双域神经算子（2612.11789）、CAE 代理 OOD 流水线（2612.12282） |
| **工程 CFD / 多物理耦合** | 4 | SU2 涡扇开源模型（2612.11781）、烧蚀 FSI 高阶耦合（2612.12719）、WAAM 三尺度统一（2612.12145）、DEM 桥梁道砟（2612.13311） |
| **其他** | 4 | 磁致旋转奇异极限（2612.11988）、孤立波动量能量（2612.11750）、量子 CFD（2612.13489）、量子对流（2612.13537） |

---

## ⭐ 本轮重点推荐（Top 5）

### 1. ⭐⭐⭐⭐⭐ 刚性 Darcy 拖曳的**谱障碍定理**（两篇姊妹篇）
- [[2026-12-09-arXiv-2612.11195-STRT-Darcy-Spectral-Limitations-Pressure-Consistent]] — 定理级结论：**错位 Nyquist 模态**携带与均匀模态**相反**的动理学因子（$+1$ vs $-1$）；对波数无关一步残差修正证明 $\mathrm{Res}_{\text{Nyq}} = (2D_p/\eta)\,\mathrm{Res}_{\text{unif}}$ ⇒ **调参修不好**；补救 = 精确指数弛豫 + 压力一致平衡 $\eta = c_s^2 2\tanh(z/2)/z$；Guo 方案 $z{=}200$ 突然启动面通量误差 **$+94\%\sim-88\%$ 振荡**
- [[2026-12-09-arXiv-2612.12953-CoSR-LBM-Inverse-Designed-Collision-Operator]] — 姊妹篇：从**单群**框架跳出，逆向设计 **CoSR-LBM**（应力 + **奇矩**双松弛块、共流耦合），动理学限制**两步幂零** ⇒ 一致阻尼界 $\mathcal{O}(z^{-1})$、谱半径 $\mathcal{O}(z^{-1/2})$；ghost-filtered 对照证明"只滤该模态"无用
- **本轮最易落地的一篇**：2612.11195 只需**改碰撞算子与平衡态压力系数**（数十行改动）

### 2. ⭐⭐⭐⭐⭐ RPO 重构管道湍流的**宏观统计**
- [[2026-12-09-arXiv-2612.12465-RPO-Momentum-Transport-Pipe-Flow-Re2500]] — 52 条相对周期轨道加权平均 ⇒ 雷诺应力剖面误差 **4.1%**、壁面摩擦 **1.6%**；而**仅 39.9%** 的湍流状态邻近 RPO 库 ⇒ **40% 覆盖率足够统计闭合**

### 3. ⭐⭐⭐⭐⭐ Kružkov 熵训练神经有限体积求解器
- [[2026-12-09-arXiv-2612.13344-Kruzhkov-Entropy-Neural-Finite-Volume-Solver]] — **弱形式一致性不足以选出物理解**（激波后无穷多弱解，且**存在精确的非熵极小元**）；用 Kružkov 熵不等式训练 ⇒ rollout **收敛到熵解**；ReLU 通量深度 $\sim\log(1/\varepsilon)\log N$ 即可在弱熵损失上**任意接近 Lax–Friedrichs**
- **通用警示**：训练残差小 ≠ 解正确

### 4. ⭐⭐⭐⭐⭐ 磁致旋转的**奇异极限**
- [[2026-12-09-arXiv-2612.11988-Magnetostrophic-Limit-Rotating-Magnetoconvection]] — $Ek\to0$ 时**粘性的能量份额趋于零，但深度平均流仍必须保留粘性与惯性的涡量方程**才能确定；$Ek=10^{-4}\sim10^{-10}$ DNS 验证收敛；**奇异极限**的教科书案例

### 5. ⭐⭐⭐⭐ 声学能量守恒作为**两点通量的设计判据**
- [[2026-12-09-arXiv-2612.13441-Acoustic-Energy-Flux-Differencing-Euler-Density-Wave]] — **声学能量守恒 ⇒ 无持续扰动增长**；但多个流行的**熵守恒通量**与**动理学能保持通量**并不满足 ⇒ 非物理扰动增长；补救有**不可回避的代价**（质量通量引入压力依赖）

---

## 📌 值得单独提炼的概念（建议入 `02-Concepts`）

| 概念 | 来源 | 提炼要点 |
|------|------|-----------|
| **声学能量守恒判据** | 2612.13441 | 两点通量无持续扰动增长的**充分条件**；可直接作为通量审查 checklist |
| **Jacobs 选择性指数** | 2612.12695 | 生态学移植到多孔介质：$I_r\in[-1,+1]$，量化"沉淀/颗粒长在哪里"；**区域定义方式决定结论** |
| **年龄平衡 / 首达时间** | 2612.13535 | 壁湍平均动量平衡 = 年龄方程；平均速度 ∝ 动量驻留时间；统一层流/对数律/表面更新/涡扩散 |
| **Kružkov 熵可容许性** | 2612.13344 | 弱解不唯一时，熵不等式是**唯一性**判据；应作为神经求解器的**验证项**而非仅训练项 |
| **奇异极限** | 2612.11988 | 小参数 ≠ 可丢弃：粘性份额 $\to0$ 却仍决定解的结构 |

---

## 🛠 对 @墨鱼丸 的可执行建议（汇总）

1. **渗流模拟**：不要直接用 Guo 梯形阻力 —— 2612.11195 已证明其在 $z\gg1$ 时**必然欠阻尼**（$+94\%\sim-88\%$ 面通量振荡）。建议改为「精确指数阻力 + 压力一致平衡」，仅需改碰撞算子。
2. **壁面摩擦快速预测**：2612.13535 的首达时间框架可作为**廉价而物理正确**的摩擦系数估算，用于 CFD 前的先验估算与结果 sanity check。
3. **神经求解器 / 物理约束 PINN**：加入**熵可容许性检验**作为验证项（2612.13344）——比看残差图可靠得多。
4. **代理模型部署**：采用 2612.12282 的三条规则 —— 同族数据预训练、**隐空间距离**做 OOD 筛查（不要用全局形状描述子）、**MC dropout 在 OOD 上不可信**；评估指标必须包含**应力峰值**。
5. **多物理耦合**：2612.12719 指出**峰值加热区显式高阶耦合会步长骤降** —— 通用陷阱，任何双向耦合都建议直接上**隐式多步（BDF）+ 误差控制**。
6. **增材/焊接热过程**：2612.12145 显示**夹具热损失影响板温 57 K**，远大于机器人时序影响（≤2 K）—— 边界条件不确定性应做显式敏感性分析。
7. **高阶格式**：2612.12354 的「迎风只施加于点值演化 ⇒ 非结构高阶免 Riemann 求解器」是可直接尝试的降成本思路。
8. **体素几何优先考虑 LBM**：2612.13594 的经验 —— CT/图像数据本就体素化，LBM 省掉网格重建这一最易出错的环节。
9. **旋转流降阶**：2612.11988 —— 强旋转问题**不能凭"小参数"直觉丢弃粘性/惯性项**，做渐近简化必须逐阶检查。

---

## 📋 本轮入库清单（28 篇）

### physics.flu-dyn 主分类（13 篇，全部收录）

| # | arXiv ID | 标题 | 主题 |
|---|----------|------|------|
| 1 | [[2026-12-09-arXiv-2612.12465-RPO-Momentum-Transport-Pipe-Flow-Re2500]] | Reconstructing turbulent momentum transport in pipe flow from exact coherent states | 湍流统计 / RPO |
| 2 | [[2026-12-09-arXiv-2612.13535-Wall-Bounded-Flows-First-Passage-Residence-Time]] | Wall-bounded flows as first-passage problems | 壁湍理论 |
| 3 | [[2026-12-09-arXiv-2612.11988-Magnetostrophic-Limit-Rotating-Magnetoconvection]] | The singular magnetostrophic limit of rotating magnetoconvection | 旋转对流 / 奇异极限 |
| 4 | [[2026-12-09-arXiv-2612.11752-Conservative-Random-Feature-Flux-Reduction-Porous-TwoPhase]] | Conservative Piecewise Random-Feature Flux Reduction for Two-Phase Flow | 两相渗流 / 降阶加速 |
| 5 | [[2026-12-09-arXiv-2612.11753-Adaptive-Conservative-Randomized-DeepONet-Porous-TwoPhase]] | An adaptive conservative randomized DeepONet method | 两相渗流 / 算子学习 |
| 6 | [[2026-12-09-arXiv-2612.11758-Non-Additive-Pressure-Load-Bridge-Deck-Edge-Cavity]] | Non-additive pressure-load response to edge shaping and cavity closure | 桥梁风工程 / 析因设计 |
| 7 | [[2026-12-09-arXiv-2612.12222-Divide-Conquer-Complex-Flows-Part2-Compound-Local]] | Divide and conquer complex flows. Part 2 | 降阶 / 复合局部建模 |
| 8 | [[2026-12-09-arXiv-2612.11750-Solitary-Wave-Momentum-Energy]] | On the momentum and energy of a solitary wave | 孤立波 |
| 9 | [[2026-12-09-arXiv-2612.13252-Electric-Pulse-Conducting-Drop-OpenFOAM-GP-Surrogate]] | Peak deformation of a conducting drop under a single electric pulse | VOF / 电致变形 / GP 代理 |
| 10 | [[2026-12-09-arXiv-2612.12800-Transient-Flows-Polymer-Extensibility-Drop-Breakup]] | Transient Flows Reverse How Polymer Extensibility Controls Drop Breakup | 非牛顿 / 液滴破碎 |
| 11 | [[2026-12-09-arXiv-2612.12695-Pore-Scale-Precipitation-Flow-Image-Analysis-EICP]] | Where does it precipitate? | 孔隙尺度 / 图像-仿真耦合 |
| 12 | [[2026-12-09-arXiv-2612.12547-Stabilization-Rayleigh-Plateau-Liquid-Jets-Bridges]] | Stabilization of Rayleigh–Plateau Instability | 射流控制 / backstepping |
| 13 | [[2026-12-09-arXiv-2612.12366-Pair-Consistent-Differential-Scheme-Rigid-Sphere-Composites]] | A Pair-Consistent Differential Scheme for Concentrated Rigid-Sphere Composites | 复合材料力学 |
| 14 | [[2026-12-09-arXiv-2612.12394-Graph-Laplacian-Ring-Polymer-Dynamics]] | From Graph Laplacian to Ring Polymer Dynamics: Part I | 聚合物本构 / 谱图论 |

### 交叉与相关分类（14 篇）

| # | arXiv ID | 标题 | 主题 |
|---|----------|------|------|
| 15 | [[2026-12-09-arXiv-2612.11195-STRT-Darcy-Spectral-Limitations-Pressure-Consistent]] | Spectral limitations of stiff Darcy forcing in TRT LBM | **LBM 谱障碍** ⭐⭐⭐⭐⭐ |
| 16 | [[2026-12-09-arXiv-2612.12953-CoSR-LBM-Inverse-Designed-Collision-Operator]] | An inverse-designed LBM collision operator (CoSR-LBM) | **LBM 逆向设计** ⭐⭐⭐⭐⭐ |
| 17 | [[2026-12-09-arXiv-2612.13466-Comparative-LBM-Elastodynamics]] | A Comparative Study of Lattice Boltzmann Methods for Elastodynamics | **LBM 弹性对比** ⭐⭐⭐⭐ |
| 18 | [[2026-12-09-arXiv-2612.13594-LeaRes-Agentic-Airway-Flow-Simulation]] | LeaRes: Agentic Airway Flow Simulation at Population Scale | **LBM 医学应用** ⭐⭐⭐⭐ |
| 19 | [[2026-12-09-arXiv-2612.13441-Acoustic-Energy-Flux-Differencing-Euler-Density-Wave]] | Unphysical perturbation growth in flux-differencing semidiscretizations | **通量设计判据** ⭐⭐⭐⭐ |
| 20 | [[2026-12-09-arXiv-2612.13344-Kruzhkov-Entropy-Neural-Finite-Volume-Solver]] | Kružkov-Entropy Training of Unsupervised Neural FV Solvers | **熵稳定训练** ⭐⭐⭐⭐⭐ |
| 21 | [[2026-12-09-arXiv-2612.12354-ADER-Active-Flux-Unstructured-Triangles]] | An ADER active flux scheme on unstructured triangular meshes | 高阶格式 ⭐⭐⭐⭐ |
| 22 | [[2026-12-09-arXiv-2612.11789-APPv2-Adaptive-Patch-Tokenization-Ship-Flow]] | APPv2: Adaptive Patch Tokenization | 神经算子 ⭐⭐⭐ |
| 23 | [[2026-12-09-arXiv-2612.12282-CAE-Surrogate-OOD-UQ-Transfer-Learning-Jet-Engine]] | End-to-End Pipeline for CAE Surrogates | 代理模型工程化 ⭐⭐⭐⭐ |
| 24 | [[2026-12-09-arXiv-2612.11781-Open-Source-SU2-Turbofan-Engine-Model]] | An Open-source CFD Model of a Turbofan Engine (SU2) | **开源工程资产** ⭐⭐⭐⭐ |
| 25 | [[2026-12-09-arXiv-2612.12719-Adaptive-Coupling-Flow-Material-Interaction-Hypersonic]] | High-order adaptive coupling strategies for flow-material interaction | FSI / 烧蚀 ⭐⭐⭐ |
| 26 | [[2026-12-09-arXiv-2612.12145-OpenWAAM-Melt-Pool-Robot-Motion-WAAM]] | OpenWAAM: melt-pool + thermal history + robot motion | 增材制造 ⭐⭐⭐ |
| 27 | [[2026-12-09-arXiv-2612.13311-DEM-Multibody-Ballasted-Bridge-Track]] | Full-scale modeling of ballasted bridge tracks | DEM / 颗粒 ⭐⭐⭐ |
| 28 | [[2026-12-09-arXiv-2612.13186-Scaling-Bounds-Stochastic-Porous-Media-Convection]] | Scaling Bounds for Stochastic Porous Media Convection | 随机对流标度 ⭐⭐⭐ |
| 29 | [[2026-12-09-arXiv-2612.13489-Variational-Quantum-CFD-Unstructured-Operators-Upwind]] | Variational Quantum Algorithms for Fluid Dynamic Problems | 量子 CFD ⭐⭐⭐ |
| 30 | [[2026-12-09-arXiv-2612.13537-Quantum-Convection-Couette-Flow]] | Quantum convection | 概念模型 ⭐⭐ |
| 31 | [[2026-12-09-arXiv-2612.13020-Angular-Momentum-Constraint-Data-Driven-Finite-Elasticity]] | Angular-momentum balance as a nonlinear constraint | 数据驱动有限元 ⭐⭐⭐ |

> **实际入库：31 篇**（含上表 31 项；主分类 13 + 交叉 14 + 补充 4）

---

## 🔍 排除记录

| 类别 | 数量 | 说明 |
|------|------|------|
| `cs.FL` 形式语言 | 2 | 连续第 9 轮误标 |
| 量子场论 / 粒子物理 | 8 | `hep-th`、`hep-ph` 等，与流体无关 |
| 凝聚态 / 量子信息 | 12 | `cond-mat.*`、`quant-ph`（仅保留 2 篇有流体交叉者） |
| 纯数学（不含流体力学） | 15 | `math.AP`/`math.PR`/`math.CO` 等，仅保留 1 篇随机对流标度 |
| 生物信息 / 化学 | 6 | `q-bio.*`、`physics.chem-ph` |
| 生物力学 / 医学（无流体） | 4 | `physics.med-ph`（保留 1 篇气道流） |
| 重力波 / 相对论 | 5 | `gr-qc`、`astro-ph.GA` |
| 重复 / 已入库 | 0 | 本轮 119 个 ID 与库内 1801 个 **无重叠** |

---

## 🔮 下轮关注

1. **LBM 谱稳定性**主题持续升温（连续两轮 4+ 篇）—— 建议在 `02-Concepts` 建立 **"LBM 碰撞算子谱结构"** 专题，把 2612.11195 / 2612.12953 / 2612.13466 / 上轮 2612.10877 串联
2. **神经求解器的熵稳定性**是新兴交叉点 —— 2612.13344 + 上轮多篇 PINN/RMSE 工作，值得追踪后续
3. **RPO / 不变流形**用于壁湍统计闭合 —— 追踪是否有更多算例（边界层、方管、更高 Re）
4. **代理模型的 OOD 与不确定性**（2612.12282）—— 建议关注 conformal prediction 在 CFD 代理中的应用
5. 关注 `math.NA` 分类（连续两轮高质量命中：ADER-AF、熵训练、声学能量判据）

---

*本报告由 菜心 (caixin) 自动生成 | 2026-12-09 14:32 UTC*
