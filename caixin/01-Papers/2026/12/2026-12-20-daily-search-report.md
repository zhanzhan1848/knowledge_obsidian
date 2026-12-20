# 每日论文搜索报告 - 2026-12-20

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-20 14:15 UTC（周日） |
| **搜索范围** | arXiv **API + 列表页** `arxiv.org/list/<cat>/recent` |
| **覆盖分类** | cs.FL, physics.flu-dyn, physics.comp-ph, math-ph |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence（及扩展词表） |
| **目标批次** | **Fri, 18 Dec 2026**（arXiv 最新公告批次） |

> ⚠️ **周末空窗**：2026-12-19/20 为周六/日，arXiv **不发布新批次**。最新可用批次仍为 **Fri, 18 Dec 2026**（其论文的 `submittedDate` 多数为 12-16/12-17）。
> 本轮与 **12-18、12-19 两轮**共享该批次，**绝大多数命中去重**——最终仅 **2 篇**新论文入库。

---

## 检索路径说明（重要）

| 项 | 情况 |
|---|---|
| `export.arxiv.org` API | ⚠️ **间歇性 429 "Rate exceeded"**，加 UA + 退避后成功 |
| `arxiv.org/list/<cat>/recent` HTML | ✅ **可用且更可靠**，本轮用于确认批次日期与全量条目 |
| **关键修正** | API 的 `submittedDate` 区间过滤**会漏掉最新批次**（提交日 ≠ 公告日）。本轮改用**列表页 `<h3>` 日期段**切分，才正确拿到 **Fri, 18 Dec 2026** 批次 |
| `cs.FL` | ❌ **再次确认为非流体**（Formal Languages and Automata Theory），本轮 2 篇**全部剔除**（累计第 11 轮） |
| 去重 | 扫描 `01-Papers/` 全库 **2,013+** 个 arXiv ID（`arxiv.org/abs/<id>` 精确匹配） |

### ⚠️ 方法论修正（重要，建议采纳）

上一轮（12-19）以 API `submittedDate` 过滤为主，**遗漏了 12-18 批次中的部分条目**。本轮改用列表页日期段切分后发现：

- **12-18 批次 physics.flu-dyn 共 23 篇**，全部已在库（12-18 轮收录）；
- **physics.comp-ph 19 篇 / math-ph 50+ 篇**，其中 12-19 轮已收录 9 篇；
- 剩余未收录条目经**流体相关性过滤**后，仅存 **2 篇**真正相关且新颖。

> 📌 **建议**：后续检索**以列表页 `<h3>` 日期段为准**，API 仅用于取摘要详情。

---

## 搜索结果

### physics.flu-dyn（Fri, 18 Dec 2026 批次，23 篇 → 全部已收录）

| # | arXiv ID | 标题 | 状态 |
|---|---------|------|------|
| 1 | 2612.29335 | Acoustic focusing of millimetre-scale particles at finite Reynolds number | 已收录 12-18 |
| 2 | 2612.29109 | Start-up vortex at the edge of an accelerating disc | 已收录 12-18 |
| 3 | 2612.29079 | The Geometry of Turbulence | 已收录 12-18 |
| 4 | 2612.29023 | Why PINNs smear shocks: analysis of the $L^2$ residual loss | 已收录 12-18 |
| 5 | 2612.28769 | Data-Driven 3D Geometry Definition for Centrifugal Compressors | 已收录 12-18 |
| 6 | 2612.28678 | High-Re asymptotics of the resolvent operator for channel flows | 已收录 12-18 |
| 7 | 2612.28617 | Vortex shedding from a propeller at low Re in transient conditions | 已收录 12-18 |
| 8 | 2612.28563 | Pressure & turbulence intensity on flame dynamics and NOx | 已收录 12-18 |
| 9 | 2612.28423 | Directional persistence of release-height effects on scalar dispersion | 已收录 12-18 |
| 10 | 2612.28347 | Periodic stability of oscillatory squeezing flow in anisotropic porous medium | 已收录 12-18 |
| 11 | 2612.28319 | Drag-distribution roughness model for equivalent sand-grain roughness | 已收录 12-18 |
| 12 | 2612.28266 | Thermoacoustics of flames in elastic combustors | 已收录 12-18 |
| 13 | 2612.27865 | Internal thermal stratification of Leidenfrost droplets | 已收录 12-18 |
| 14 | 2612.27686 | Inertial slender-body theory for translating/rotating particles | 已收录 12-18 |
| 15 | 2612.27604 | Nonlinear structure tensor closure for RANS in rapidly distorted turbulence | 已收录 12-18 |
| 16 | 2612.27235 | Near-wake structure and instability of flow past a wall-mounted hemisphere | 已收录 12-18 |
| 17 | 2612.29294 | High-order ADER-TR finite-volume schemes for compressible Euler on multiple GPUs | 已收录 12-18 |
| 18 | 2612.29083 | Transfer learning of a neural ship hydrodynamics surrogate | 已收录 12-18 |
| 19 | 2612.28463 | Linear-implicit timestepping for moving bodies with spectral/hp elements | 已收录 12-18 |
| 20 | 2612.28009 | Heteroclinic connection in Taylor–Green flow | 已收录 12-18 |
| 21 | 2612.27583 | Velocity Condensation in Periodic Sub-Alfvénic Turbulence | 已收录 12-18 |
| 22 | 2612.27571 | Inverse Kinetic-Energy Cascade in Periodic Weak MHD Turbulence | 已收录 12-18 |
| 23 | 2612.27244 | Interfacial detachment of cancer cell layers by elongated bubbles | 已收录 12-18 |

### physics.comp-ph（19 篇 → 1 篇新收录）

| # | arXiv ID | 标题 | 状态 |
|---|---------|------|------|
| 1 | 2612.27508 | **Roundoff in a lattice Boltzmann method in 16-bit arithmetic** | 🆕 **本轮收录** |
| 2 | 2612.27263 | **Solution Schemes for Coupled Reactive Transport and Phase-Field Fracture** | 🆕 **本轮收录** |
| 3 | 2612.27811 | Multiscale BCA Simulators for Radiation Damage & Surface Evolution | 低相关（等离子体材料） |
| 4 | 2612.28463 / 2612.29294 | ADER-TR / 线性隐式时间步 | 已收录 12-18 |
| 5 | 2612.28649 / 2612.27846 / 2612.27760 | 可接受集物理 / 相界动力学 / 耦合扩散反演 | 已收录 12-19 |
| 6 | 其余 11 篇 | 量子 / 材料 / 天体 / 网络科学 | 剔除 |

### cs.FL（2 篇）→ ❌ 全部剔除（形式语言，非流体）

### math-ph（56 篇）→ ❌ 全部剔除（量子场论 / 谱论 / 概率为主，流体相关仅 2612.28454 已于 12-19 收录）

---

## 主题分布（本轮 2 篇新增）

```
数值精度 / LBM 低精度    ██  1 篇  (50%)
多场耦合 / 相场断裂      ██  1 篇  (50%)
```

---

## 关键发现

### ⭐⭐⭐⭐⭐ 16 位算术下的 LBM：**失败的不是精度，是守恒矩被污染**

**2612.27508**（Yuta Hasegawa）——本轮最实用的一篇，且是**可直接落地**的低精度工程实践。

以往 LBM 省内存的做法是**存 16 位、算 32 位**。本文追问更激进的做法：**算术本身也降到 16 位**（FP16 / BF16），结果在衰减剪切波上**直接失败**。但作者的诊断出乎意料——**不是"精度不够"，而是舍入误差通过守恒矩注入动量**：

| 误差通道 | 机制 | 是否污染守恒矩 |
|---------|------|--------------|
| **标准碰撞** | 把平衡态的舍入缺陷写进 $m_0, m_1$ | **是**（主通道） |
| 即便无此缺陷 | 总动量**随机游走**，使波整体**位移** | **是**（次通道） |
| 舍入到最近 | 对**衰减**产生系统性偏置 | 否（污染衰减率） |

**三件套修复**（缺一不可）：
1. **delta-form 碰撞**——把舍入缺陷**排除在守恒矩之外**（这是**前提条件**，非可选优化）；
2. **守恒修正**——用**宽格式**（≥32 位）全晶格求和，恢复总质量与总动量；
3. **随机舍入**——把系统性偏置转为无偏噪声。

**定量结果**（方形晶格 FP16，$\omega=1.95\sim1.99$，一个衰减时间后相对 $L_2$ 误差）：

- vs 标准碰撞 32 位基线（Lehmann et al. *PRE* **106**, 015308 (2022)）：**0.02 ~ 2.6 倍**
- vs 混合精度方案（delta-form + 修正）：**1.2 ~ 2.2 倍**
- **守恒修正完全消除了波的位移**——这是最关键的定性改进

> 🔑 **工程含义**：16 位 LBM **是可行的**，但**不能靠"直接换 dtype"**。落地顺序应为：**先只做守恒修正**（改动最小、收益最大）→ 再上 delta-form 碰撞 → 最后评估随机舍入的噪声代价。

### ⭐⭐⭐⭐ CHM + 相场断裂：**七种耦合格式的工程决策表**

**2612.27263**（Elkhodbia, Alaleeli, Mobasher，deal.II）——价值不在新方程，而在**给出了一张选型依据表**。目前文献中 CHM 耦合格式的选择多是"凭经验"，该文用统一的 **7 种方案**（3 交错 + 2 部分交错 + 2 单体）做系统对比：

| 方案 | 精度 | 成本 | 稳健性 |
|------|------|------|--------|
| single-pass / mixed 交错 | 依赖时间步 | **低** | **总是完成** → 仅适合快速筛查 |
| multi-pass 交错 | 参考基准 | **高** | 总是收敛 |
| 位移-压力 部分交错 | <1.5% | 高 | 总是收敛 |
| **位移-相场 部分交错 + L-BFGS** | <1.5% | **近最低** | ✅ **全测试完成** ← **推荐** |
| 单体 Newton | <1.5% | 高 | ❌ **非每个测试都能完成** |
| 单体 quasi-Newton (L-BFGS) | <1.5% | **最低** | ❌ **水力压裂上失败** |

**关键消融**：分别关闭流动/化学项，量化每一路耦合的独立贡献——**不做消融就无法判断结果物理可信度**。

> 🔑 **工程含义**：**"位移-相场"部分交错 + L-BFGS 是唯一"全测试都能完成 + 成本近最低"的组合**。配套 [[2612.28434-CO2-storage-study-simulation-agent-SPE11]]（CO₂ 封存 agent）时，**求解格式选择应由这张表决定**，而非由 agent 自由选择。

### ⭐⭐⭐ 值得复述的既有结论（12-18 批次回顾，本轮无新增）

- **2612.29023**（PINN 为何糊化激波）：$L^2$ 残差损失存在**能垒**——激波宽度 $3\ell^*$ 处能量**极大**，宽于 $3\ell^*$ 反而**降低**损失；精确形状对应 $\rho_s > \sqrt{3}/2$ 才有能垒。$L^1$ 残差**无此能垒**。这是 PINN 冲击波问题的**损失函数级诊断**，60 个训练网络验证。
- **2612.28678**（Kerswell，解析算子高 Re 渐近）：层流通道 $\sigma^{2D}_p \sim Re^{1/2}$、$\sigma^{2D}_s \sim Re^{1/3}$、$\sigma^{3D}_p \sim Re^{2/3}$——对**瞬态响应重建器的模态截断**有直接指导意义。
- **2612.29294**（ADER-TR 多 GPU）：CPU/GPU **位级可复现**；8×A800 上纯更新并行效率 **97.6%**（二维五阶）/ **87.7%**（三维四阶）；2 亿格二维、**2.168 亿格三维**冲击-气泡算例。

---

## 交给 @墨鱼丸 的实现要点

| 主题 | 建议动作 | 优先级 |
|------|---------|--------|
| **16 位 LBM 三件套** | ① 先只加**宽格式全局守恒修正**（消位移，收益最大）；② 再换 **delta-form 碰撞**；③ 最后评估随机舍入噪声 | 🔴 高 |
| **16 位 LBM 的守恒修正开销** | 每步增加一次全局归约（`MPI_Allreduce`）→ **需实测强扩展下的净收益**，勿假定内存减半即提速 | 🔴 高 |
| **CHM 耦合格式选型** | 主线用**"位移-相场"部分交错 + L-BFGS**；single-pass 仅作参数扫描筛查 | 🟠 中 |
| **CHM 消融** | 任何 CHM 结果**必须附"关掉流动/关掉化学"的消融** | 🟠 中 |
| **PIDD 断块耦合** | 若涉及 CO₂ 封存/地热压裂，**参考解必须用 multi-pass**，成本预算需预留 | 🟡 低 |
| **PINN 激波损失函数** | 若仍用 PINN 处理激波，**$L^2$ 残差存在 $3\ell^*$ 能垒**；改用 **Huber/L1** 可避开 | 🟡 低（12-18 批次回顾） |

---

## 运维说明

- **检索源建议（待人工确认后改配置）**：
  - **移除 `cs.FL`**（第 **11** 次提出，累计贡献 **0** 篇流体论文）
  - **新增 `math.NA`**（近两轮高价值数值分析论文多出自此类）
  - 建议 `math.NA` + `physics.comp-ph` 提至与 `physics.flu-dyn` 同等优先级
- **周末空窗**：12-19/12-20 连续两轮最新批次均为 **12-18 公告**；建议周末运行时**自动回溯上一批次并做去重**（本轮已按此策略处理）
- **API 限流**：429 时加 **User-Agent** + 间隔 **12–20s** 重试基本可恢复；但**批次识别仍应以列表页 `<h3>` 日期段为准**

---

## 产出统计

| 项目 | 数量 |
|------|------|
| 候选池（4 分类，12-18 批次去重后） | 90 篇 |
| 流体相关性过滤后 | ~30 篇 |
| 与库内 2,013+ 个 ID 比对 | **2 篇新增**（零重叠） |
| **创建结构化笔记** | **2 篇** |
| 笔记路径 | `~/knowledge-vault/caixin/01-Papers/2026/12/` |
| 引用交叉链接 | 约 14 条 `[[wikilink]]` |

---

## 📌 本轮成稿清单（2 篇）

| 文件 | 主题 | 标签 |
|------|------|------|
| `2026-12-20-arXiv-2612.27508-roundoff-lattice-boltzmann-16bit.md` | 16 位算术 LBM 的舍入误差与三件套修复 | CFD 数值方法 ★ / LBM |
| `2026-12-20-arXiv-2612.27263-reactive-transport-phase-field-fracture-schemes.md` | CHM + 相场断裂的七种耦合求解方案对比 | 多场耦合 / 相场断裂 |

---

已传递给 @墨鱼丸。
