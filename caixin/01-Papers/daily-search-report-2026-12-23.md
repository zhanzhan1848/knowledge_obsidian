---
type: report
created: 2026-12-23
updated: 2026-12-23
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, LBM, premixed-flame, phase-field, combustion-noise, kinetic-continuum, ROM, thixotropic, wall-turbulence, mesh-adaptation]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-23

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-23 14:10 UTC（周三） |
| **搜索范围** | arXiv API `https://export.arxiv.org/api/query`（✅ 本轮可用，无 429） |
| **覆盖分类** | physics.flu-dyn, physics.comp-ph, math-ph, cs.CE, physics.ao-ph |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, Knudsen（取自 `.knowledge-config.json`）+ 扩展流体词表 |
| **时间窗口** | 最近 24 h（2026-12-22 14:10 → 2026-12-23 14:10 UTC）→ 命中 39 篇；实际检索放宽至 **48 h**（2026-12-21 14:10 起）以覆盖 arXiv 完整批次 |
| **收录论文** | **23 篇**（全部新建笔记，零重复） |

---

## 检索路径说明

| 项 | 情况 |
|---|---|
| `https://export.arxiv.org/api/query` | ✅ **本轮完全可用**；**注意必须用 HTTPS**（`http://` 返回 301，curl 不自动跟随 → 0 字节空文件） |
| `arxiv.org/list/<cat>/recent` HTML | 本轮未使用（API 更结构化，且 `published` 字段本轮与列表页一致） |
| `cs.FL` | ⚠️ **再次确认 = Formal Languages and Automata Theory**（非流体），**连续第 12 轮确认为非流体**，本轮剔除。**流体对应分类为 `physics.flu-dyn`** |
| 去重 | 扫描 `01-Papers/` 全库 **819** 个已入库 arXiv ID（递归扫描子目录）→ 本轮 23 篇**零重叠** |
| 过滤 | 48 h 窗口内 573 篇去重候选 → 关键词+分类双打分初筛 79 篇 → 人工相关性判读剔除 56 篇（非流体/纯材料/纯量子）→ **23 篇成稿** |

> 💡 **配置建议（延续 12-22 结论）**：`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 已含 `physics.flu-dyn`，但**任务指令里的 "cs.FL" 是笔误**。建议在 `AGENTS.md` / `IDENTITY.md` 中更正，并**正式从配置移除 cs.FL**。
> 💡 **新增建议**：`math.NA` 连续多轮高价值命中，建议提至与 `physics.flu-dyn` 同等优先级；本轮 `physics.ao-ph` 命中 3 篇（云微物理、对流自组织、碳颗粒表征），质量尚可。

---

## 收录论文总览（23 篇）

### A 组 — 燃烧与火焰物理（3 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 1 | [2612.37495](https://arxiv.org/abs/2612.37495) | Gauge-invariant hydrodynamic theory of premixed flames beyond the Markstein approximation | 预混火焰, 规范不变性, Markstein, Sivashinsky | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 2 | [2612.37350](https://arxiv.org/abs/2612.37350) | Acoustic perturbation equations with a variable-density operator for single-source analysis of combustion noise | APE-VD, 燃烧噪声, 变密度算子 | physics.flu-dyn, comp-ph | ⭐⭐⭐⭐⭐ |
| 3 | [2612.36470](https://arxiv.org/abs/2612.36470) | Semi-Empirical Model of DBD Plasma Thrust at Sub-Atmospheric Pressures | DBD 等离子体推力, 稀薄气压 | physics.flu-dyn | ⭐⭐⭐ |

### B 组 — 湍流与壁湍流结构（2 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 4 | [2612.35970](https://arxiv.org/abs/2612.35970) | The dip and the hump of the log-law indicator function: a universal inner structure of wall turbulence | 对数律, 涡黏度调制, von Kármán 常数 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 5 | [2612.35762](https://arxiv.org/abs/2612.35762) | Spontaneous Convective Organization in a Moist Shallow Water Model | 对流自组织, 湿浅水模型, 线性理论 | physics.ao-ph | ⭐⭐⭐⭐ |

### C 组 — 界面、多相流与传质（5 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 6 | [2612.37625](https://arxiv.org/abs/2612.37625) | A Multidimensional Kinetic-Continuum Framework for Sessile-Droplet Evaporation with Interfacial Temperature Discontinuity | 动理学-连续体耦合, 界面温度跳变, 液滴蒸发 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 7 | [2612.37116](https://arxiv.org/abs/2612.37116) | A ternary phase-field model for evaporation-induced salt precipitation | 三元相场, Onsager 交换, 锐界面渐近 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 8 | [2612.37401](https://arxiv.org/abs/2612.37401) | Measurement of elastohydrodynamic adhesion in normal lubrication | 弹流润滑, EHL 附着, 胶体探针 AFM | flu-dyn, cond-mat.soft | ⭐⭐⭐⭐ |
| 9 | [2612.36558](https://arxiv.org/abs/2612.36558) | Rotating Spherical Thermal Counterflow of He II in Open Geometry | He II 超流, 涡线密度, 旋转 | physics.flu-dyn | ⭐⭐⭐ |
| 10 | [2612.37450](https://arxiv.org/abs/2612.37450) | From confined active rotors to vortex tripoles, self-rotating droplets with edge currents, and gyromers | 主动转子, 涡三元组, gyromer | physics.flu-dyn | ⭐⭐⭐ |

### D 组 — 数值方法与降阶模型（6 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 11 | [2612.37147](https://arxiv.org/abs/2612.37147) | Rotational symmetry and optimal shear dispersion in MRT regularized LBM on D3Q27 | MRT-RLB, D3Q27, 剪切色散, 稳定性 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 12 | [2612.36178](https://arxiv.org/abs/2612.36178) | Evolutional ML-based global field reconstruction of transient flows | 演化式 ML, 传感器重构, 涡击翼型 | physics.flu-dyn, cs.LG | ⭐⭐⭐⭐ |
| 13 | [2612.35860](https://arxiv.org/abs/2612.35860) | Curvature- and stabilization-informed neural mesh adaptation for FEM | 神经网格自适应, UM2N, SUPG, 圆柱绕流 | physics.flu-dyn, math.NA | ⭐⭐⭐⭐⭐ |
| 14 | [2612.36571](https://arxiv.org/abs/2612.36571) | A proof of fast convergence of the nonlinear general synthetic iterative scheme for kinetic equations | GSIS, 合成迭代, Boltzmann, Knudsen | physics.comp-ph, math.NA | ⭐⭐⭐⭐ |
| 15 | [2612.36148](https://arxiv.org/abs/2612.36148) | Conservative Time Dependent Bases for Legendre representation of Vlasov-Poisson | CTDB, 低秩 ROM, 守恒性 | math.NA, comp-ph, plas-ph | ⭐⭐⭐⭐ |
| 16 | [2612.36084](https://arxiv.org/abs/2612.36084) | Inverting Heat with a Physics-Driven Residual RNN: Bayesian Estimation via RML | 逆热传导, DR-RNN, RML 贝叶斯 | cs.CE | ⭐⭐⭐ |

### E 组 — 动理学、稀薄气体与软物质（4 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 17 | [2612.36023](https://arxiv.org/abs/2612.36023) | Reciprocity-Preserving Generalization of the Cercignani-Lampis Gas-Surface Scattering Model | CCL 散射核, 互易性, 高速流 | physics.flu-dyn | ⭐⭐⭐⭐ |
| 18 | [2612.35804](https://arxiv.org/abs/2612.35804) | Spectral filtering above active carpets: universal Stokes propagation | 主动地毯, 谱过滤, Stokes 传播 | physics.flu-dyn | ⭐⭐⭐⭐ |
| 19 | [2612.37042](https://arxiv.org/abs/2612.37042) | Hydrodynamic simulations of swimming deformable cells by localized surface activity | 变形细胞游动, 非互易变形 | flu-dyn, bio-ph | ⭐⭐⭐ |
| 20 | [2612.36138](https://arxiv.org/abs/2612.36138) | Modified-Exponential "Optimal Waveforms" (MEOWs) for steady planar extensional flow | 流变学, MEOW 波形, 黏弹性 | cond-mat.soft, flu-dyn | ⭐⭐⭐ |

### F 组 — 计算力学交叉（3 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 21 | [2612.35725](https://arxiv.org/abs/2612.35725) | A deep energy method for dynamic brittle fracture | DEM, 相场断裂, 广义-α, 动态断裂 | physics.comp-ph | ⭐⭐⭐ |
| 22 | [2612.37530](https://arxiv.org/abs/2612.37530) | CarboSAMY: deep-learning workflow for carbonaceous particles in TEM images | 气溶胶颗粒, YOLO+µSAM, TEM 分割 | physics.ao-ph | ⭐⭐⭐ |
| 23 | [2612.36430](https://arxiv.org/abs/2612.36430) | Frequency response of pulsatile thixotropic flows | 触变性, 脉动流, Womersley 数, 传递函数 | physics.flu-dyn, cond-mat.soft | ⭐⭐⭐⭐ |

---

## 本轮重点提炼

### 🔥 1. 规范不变性把预混火焰理论推进到 Markstein 近似之外（2612.37495）

**核心**：火焰面的位置是任意的（Markstein 数随之变），但**周围流场不得变**。把这条当公理，从守恒与几何导出超额质量/动量/能量各矩的**层级平衡**，给出燃烧律与跳跃条件**同步**变化的规则。

**可落地结论**：
- 一阶下流场只能分辨 **4 个系数中的 3 个组合** ⟹ **任何基于流量/压力测量的燃烧律标定必然存在一个不可辨识参数**
- 二阶下火焰**区分自身传播拉伸 vs 气体应变拉伸**，新增项描述**焓与动量沿面储运 + 涡量生成**
- 低 Lewis 数收敛性受**火焰内焓储存松弛**限制；大焓储存时各阶首项求和 → **Sivashinsky 非定常燃烧律**
- ⚠️ **焓记忆不提供短波截断**；短波稳定来自**预热区变形引起的沿面扩散** ⟹ LES 中抑制胞状不稳定应**增强焓输运**，而非人为增耗散

### 🔥 2. APE-4 的左端项在物理上是错的 → APE-VD（2612.37350）

**核心**：APE-4 跨越火焰前沿时强制**质量通量**与 **压力/平均密度比**连续；而**物理跳跃条件要求体积通量与压力连续**。后果：**单个压力源被辐射成"当地平均密度上的质量源"，而不是体积源**。APE-VD 用经典**变密度声学算子**替换左端项（跳跃条件即接触面），并推导**精确源项**使完整方程组复现反应流的压力场。

**关键数值结论**：
- 算子中的**平均流在密度前沿处导致不稳定**（声跨前沿生成涡量 → 平均流再把涡量转回声）⟹ **把平均流移出算子**即消除
- 贫氢-空气狭缝火焰：APE-VD（仅膨胀源）在**几分之一分贝**内复现 DNS 远场；**APE-4 同源项在低频过预测数分贝**

### 🔥 3. 对数律指标的"凹陷 + 隆起"：von Kármán 常数为何散乱（2612.35970）

**核心**：$\beta=y^+\,\mathrm{d}U^+/\mathrm{d}y^+$ **不单调趋近 $1/\kappa$**：缓冲层之上先降到**凹陷**（$\beta\simeq2.30$ @ $y^+\simeq70$），再升到**隆起**（$\beta\simeq2.6$ @ $y^+\simeq400$–600）。凹陷位置在管流/槽流/平面 Couette/边界层**四种流动中一致**（与平均压梯度无关），数据覆盖 $Re_\tau$ 至 $5.5\times10^4$。

**统一恒等式**：$\beta=(y^+\varepsilon^+/-\overline{u'v'}^+)(P/\varepsilon)$ ⟹ 凹陷落在**能量汇**（$P/\varepsilon\approx0.90$），隆起落在**能量盈余**（$P/\varepsilon\approx1.08$）；**涡黏度调制沿 $\varepsilon/P$ 变化**。

**对 von Kármán 常数的直接后果**：
| 处理方式 | 拟合 $\kappa$ |
|---|---|
| 忽略隆起 | 0.386 |
| 忽略凹陷 | 0.442 |
| **两者都计入** | **$0.41\pm0.015$** |

⟹ **解释了文献中 $\kappa$ 大量散落的来源**。仅用内层涡黏度函数即可在 $Y<0.1$ 内匹配所有模拟到 2%，并跨流场外推预测第四种流动到约 2%。

### 🔥 4. 液滴蒸发界面温度跳变：正负号之争的机制化解（2612.37625）

**核心**：从 Boltzmann 输运方程导出的**多维动理学-连续体框架**，耦合蒸发率与界面质量/能量输运及温度、压力、密度跳变。

**结论**：
- **正跳变与负跳变可以在同一液滴界面的不同位置共存** —— 由**液相侧与气相侧供热的竞争**决定
- 基板温度↑ ⟹ 液相侧加热增强 ⟹ **偏向负跳变**
- 远场蒸气温度↑ ⟹ 气相侧供热增强 ⟹ **偏向正跳变**
- 低压 ⟹ 蒸发与蒸发冷却强化 ⟹ **负跳变更显著**
- ⟹ **界面温度跳变不是液-气界面的固有属性**，而是界面输运 + 蒸发冷却 + 竞争供热路径的耦合产物（解释了文献中正负号并存的报告）

### 🔥 5. 三元相场：蒸发-盐析的锐界面极限被严格恢复（2612.37116）

**核心**：从锐界面质量/动量/组分/能量平衡出发，导出**液-气-矿物三相**相场模型；蒸发与析出建模为**成对相交换**，驱动力来自**同一自由能导出的化学势差**（Onsager 型）。

**关键设计**：
- 区分**盐水中的水**与**气相中的蒸气** ⟹ 蒸气扩散慢时蒸发变慢，并在**Raoult 定律 + Kelvin 效应**给出的盐含量处停止
- 处理**移动接触线**的基质与孔隙

**数值验证（无拟合参数）**：
- 离散能量平衡闭合到 **0.2%**
- 接触角从两侧弛豫到 Young 角，误差 **0.2°**
- 界面宽度与法向速度与渐近预测一致
- 蒸发在**无参数** Raoult–Kelvin 盐含量处停止，误差 **0.0015**（含界面厚度趋于零的极限）
- 物理结果：两颗粒间孔隙中，矿物从接触线生长并**堵塞颗粒旁通道**，而**喉道保持开放**

### 🔥 6. D3Q27 MRT-RLB：四阶剪切色散的旋转不变性极限（2612.37147）

**核心**：梯形积分 + 离散晶格限制把连续速度空间**旋转不变碰撞算子的 7 个弛豫率**映射为 **6 个有效率**，并刻画出对应**正连续弛豫时间**的区域。

**结论**：
- 零四阶目标下，**模型 A** 达到四阶剪切误差的**锐 minimax 界**，并最小化受约束的六阶球平均误差
- **模型 B** 中，**应力偏量张量的旋转等变提升**使四阶系数各向同性，**在低黏度下把其幅值降到零目标界以下**；但**当秩 5、6 以单位速率弛豫时，没有四阶率能把这个各向同性延伸到六阶**
- **Taylor–Green 涡**（$Re=1600$, $Ma=0.05$, $256^3$）：能量衰减率相对误差 **0.627%**（A）vs **0.751%**（B）
- 🔴 **稳定性警告**：在**较粗网格**上，**模型 B 保持稳定，而模型 A 失稳**——**即使模型 A 的四阶率满足正连续弛豫时间条件**。⟹ **"弛豫率为正"不等于"离散稳定"**，粗网格 LBM 必须实测稳定性，不能只查连续极限

### 🔥 7. 神经网格自适应：UM2N 免重训 + 圆柱绕流阻力误差 2.248% → 0.035%（2612.35860）

**核心**：用预训练 **UM2N** 重定位已有网格顶点，**不重训、不微调**，保持网格连通性与自由度数量。

**自适应指标**（按问题类型切换）：
- 输运问题：**解的曲率 + 激波捕捉活动**
- 不可压流：**稳定化加权的动量残差 + 不可压残差**

**定量结果**：
| 问题 | 改善 |
|---|---|
| 定常对流-扩散 (SUPG) | 全局 RMSE **↓62.1%** |
| 瞬态粘性 Burgers (SUPG) | 终时刻 RMSE **↓57.8%** |
| Burgers 在线自适应 | 空间-时间 RMSE **↓35.8%**（Galerkin）/ **↓30.3%**（SUPG） |
| 定常不可压流 | 速度 RMSE **↓28.1%**、压力 **↓4.3%**、连续性残差范数 **↓30.9%** |
| 圆柱绕流 | **终时刻**信息驱动：最大表面阻力系数相对误差 **2.248% → 0.035%**（约 **64×**）；在线自适应改善升力与时间连续性残差 |

**工程收益**：内存高效 GPU 推理 + 网格拓扑复用 ⟹ 相对原 CPU 实现**推理加速 24–34×**。⚠️ 收益**依赖于离散格式、自适应策略与关注量（QoI）** —— 论文明确警告这一点。

### 🔥 8. 触变性脉动流：压力-流量传递函数给出结构弛豫时间的**无侵入反演**（2612.36430）

**核心**：单个结构变量的非弹性流体在稳定剪切态附近线性化 ⟹ **单一弛豫模态**；非弹性复黏度仅依赖**弛豫时间 + 两个微分黏度**（结构平衡 / 结构冻结）。把壁面值黏度用于平面槽/圆管 ⟹ **闭式传递函数**（归一化流量幅值 / 归一化压力梯度幅值）。

**关键结论**：
- **Womersley 数**与**触变 Deborah 数**在双轴响应图上分离**非定常惯性**与**结构弛豫**
- 极限：$De_{th}=0$ ⟹ 广义牛顿（结构平衡）；$De_{th}=\infty$ ⟹ 结构冻结
- 🔴 **关键界**：**当剪切破坏结构时，传递函数幅值永不超过其零频值** ⟹ **排除共振式流量放大**，**即使截面内复黏度变化**
- 低 Womersley 数下：压力-流量**相位峰值**给出弛豫时间初估，**压力幅值平台**给出两黏度比初估；截面分辨模型可**量化并去除该偏差**

### 🔥 9. GSIS 非线性快速收敛的严格证明（2612.36571）

**核心**：证明非线性 GSIS（general synthetic iterative scheme）用于 Boltzmann 稳态解的快速收敛性：
1. 动理学步提取的**高阶应力/能量通量是当前宏观状态的 Lipschitz 连续函数**
2. 宏观合成方程**局部适定**，更新后的宏观状态对高阶项 **Lipschitz 连续**
3. 截断 Fourier 空间上的 **Banach 不动点定理** ⟹ 小 Knudsen 数 $\varepsilon$ 下的**快速局部收敛**

**收敛率**：
- 稳态流速**不等于声速**时：每次迭代误差衰减 **$O(\varepsilon^2)$**
- **声速处**：**$O(\varepsilon)$**
- 数值模拟支持两个预测。

### 🔥 10. 演化式 ML 场重构：处理"基态随时间变化"的非定常流（2612.36178）

**核心**：ML 传感器重构在训练分布内准确，但**对物理外推工况退化** —— 这在**基态随时间变化**的非定常流中尤为突出。本文提出**根据传感器测得的瞬态流动动力学，在模型内部更新基/权重分布**。

**验证**：二维与三维**极端涡击翼型**相互作用（短时内气动响应剧烈激增）。即使模型仅用涡-翼型相互作用的**早期阶段**训练，也能通过相应演化重构遭遇涡击后的**复杂瞬态流型**。⟹ **环境空间的瞬态动力学可由低维变量 + 合适的时变模态描述**。

---

## 跨论文关联网络

```
                燃烧与声学
  ┌───────────────────────────────────────┐
  │                                       │
2612.37495 (规范不变性火焰理论)        2612.37350 (APE-VD 变密度算子)
  │  燃烧律 / 跳跃条件                    │  源项分解 → 辐射噪声
  └──────┬────────────────────────────────┘
         │  火焰内的焓储运
         ↓
2612.37625 (动理学-连续体液滴蒸发) ──→ 界面输运 / 温度-密度跳变
         │  同样的"界面耦合"世界观
         ↓
2612.37116 (三元相场 Onsager 交换) ──→ 锐界面渐近 + 能量平衡闭合
         │
         └────────────────────────────────┐
                                        │
                湍流与结构识别            │
  ┌─────────────────────────────────────┼──────────────────────┐
  │                                     │                      │
2612.35970 (对数律凹陷/隆起)      2612.35762 (对流自组织)   2612.35804 (主动地毯谱过滤)
  │  κ 的散落根源                       │  最快增长波长定尺度      │  Stokes 低通滤波
  │                                     │                      │
  └──────────────┬──────────────────────┘                      │
                 │ 都需要"对流/输运的标度律"                     │
                 ↓                                              │
              2612.36558 (He II 涡线密度幂律 α=1.3) ───────────┘

                数值方法层（本轮最厚）
  ├── 2612.37147 (LBM MRT-RLB：四阶旋转不变性 vs 离散稳定性)
  ├── 2612.36178 (演化式 ML 重构：处理时变基态)
  ├── 2612.35860 (神经网格自适应：UM2N 免重训，24–34× 加速)
  ├── 2612.36571 (GSIS 非线性快速收敛证明 O(ε²))
  └── 2612.36148 (CTDB 低秩 ROM：守恒量机器精度守恒)

                动理学 ↔ 稀薄气体
  ├── 2612.36571 (GSIS，Boltzmann 稳态加速)
  └── 2612.36023 (CCL 气-面散射核，高速流互易性)
        └──→ 与 2026-12-22 的 [[2026-12-22-arXiv-2612.34660-Kinetic-Multiscale-CO2]]
             共同构成"降阶动理学"脉络

                软物质与本构
  ├── 2612.36430 (触变脉动流传递函数)
  ├── 2612.36138 (MEOW 波形：拟稳态平面拉伸)
  ├── 2612.37450 (主动转子 → 涡三元组 / gyromer)
  ├── 2612.37042 (变形细胞游动，二次标度律)
  └── 2612.37401 (弹流润滑附着，主曲线塌缩)
```

---

## 观察与趋势

1. **"规范不变性 / 坐标不变性"成为本轮最强方法论信号**：2612.37495 把火焰面的任意性当作公理来约束理论；2612.35970 则指出 von Kármán 常数的散落源于**内层结构的处理方式**（是否计入凹陷与隆起）。两者的共同教训是：**理论常数依赖于观测/定义的规范，必须先定规范再谈数值**。
2. **负结果与"量纲/定义错误"正在被系统暴露**：2612.37350 直接指出 **APE-4 的左端项在物理上错误**（质量源 vs 体积源）并给出修正；2612.37147 指出**"弛豫率为正"不等于"离散稳定"**；2612.36430 证明**非弹性体系不存在共振式流量放大**。这类"证伪型"论文对工程代码的价值往往高于又一个新格式。
3. **ML-for-CFD 进入"结构化嵌入"阶段**：不再是"提出新网络"，而是 ①**把神经网络嵌入既有离散框架**（2612.35860 把 UM2N 当网格自适应器，24–34× 加速）、②**让模型随物理演化**（2612.36178 演化基）、③**把守恒/耗散性质硬编码进网络**（2612.36084 残差层按隐式时间积分格式构造、首层用 Newton 矩阵初始化、仅需 **10 次**前向模拟训练）。
4. **界面科学向"多相 + 强耦合"升级**：2612.37625（动理学-连续体界面输运）、2612.37116（液-气-矿物三相相场）都把**界面本身**当作需要严谨建模的子系统，而非几何近似；两者都给出了**能量平衡闭合的定量验证**（0.2% / 0.0015）。
5. **低秩与降阶方法开始强调"守恒性内嵌"**：2612.36148 的 CTDB 框架把**携带密度/动量/能量的前三个 Legendre 系数从展开中拆出精确演化**，使得守恒量**与高阶模态如何近似无关** —— 这是 ROM 用于守恒系统时的正确姿势。
6. **软物质侧出现一批"可迁移的标度律"**：非弹性触变传递函数（2612.36430）、变形细胞游动的**二次**标度（2612.37042）、EHL 附着的**单一主曲线**（2612.37401）、主动地毯的 $\alpha_\infty=2m-3$（2612.35804）—— 共同特征是**把复杂响应压缩到一个无量纲参数**，这是本库最易复用的成果类型。

---

## 未收录但值得关注

| ID | 标题 | 理由 |
|---|------|------|
| 2612.35249 | 相对熵/㶲统一连续与稀薄气体失稳理论 | **已于 2026-12-22 收录**，见 [[2026-12-22-arXiv-2612.35249-Relative-Entropy-Exergy-Instability-Continuum-Rarefied]] |
| 2612.35422 | Semi-RMHD in PLUTO（新 HLLC） | **已于 2026-12-22 收录**，见 [[2026-12-22-arXiv-2612.35422-Semi-RMHD-PLUTO-HLLC]] |
| 2612.35050 | 云微物理厘米尺度混合 | **已于 2026-12-22 收录**（重要负结果：增加剪切无效，必须解析小尺度熵裹） |
| 2612.35225 | Heat-driven capillarity beyond phase coexistence | **已于 2026-12-22 收录** |
| 2612.34812 | RFHP 真实流体激波捕捉（跨临界相变） | **已于 2026-12-22 收录**（41 页专门处理跨临界相变，是当前可压缩多相流痛点） |
| 2612.35804 | 主动地毯谱过滤 | **本轮收录**，但若只做流体模拟可跳过 |
| 2612.36338 | 二维随机热方程弱噪声大偏差 | 数学味过浓，与 CFD 距离远 |
| 2612.35725 | 动态脆性断裂的深度能量法 | 属计算力学，**若本库需扩展到断裂力学可补录** |

---

## 产出文件

```
~/knowledge-vault/caixin/01-Papers/
├── 2026-12-23-arXiv-2612.37495-Gauge-Invariant-Premixed-Flame-Hydrodynamics.md
├── 2026-12-23-arXiv-2612.37350-Acoustic-Perturbation-Equations-Variable-Density.md
├── 2026-12-23-arXiv-2612.35970-Log-Law-Indicator-Dip-Hump-Wall-Turbulence.md
├── 2026-12-23-arXiv-2612.36430-Frequency-Response-Pulsatile-Thixotropic-Flows.md
├── 2026-12-23-arXiv-2612.37625-Kinetic-Continuum-Sessile-Droplet-Evaporation.md
├── 2026-12-23-arXiv-2612.37116-Ternary-Phase-Field-Salt-Precipitation.md
├── 2026-12-23-arXiv-2612.37147-MRT-RLB-D3Q27-Shear-Dispersion.md
├── 2026-12-23-arXiv-2612.36178-Evolutional-ML-Flow-Reconstruction-Sensors.md
├── 2026-12-23-arXiv-2612.35860-Neural-Mesh-Adaptation-FEM.md
├── 2026-12-23-arXiv-2612.36571-Nonlinear-GSIS-Fast-Convergence-Kinetic.md
├── 2026-12-23-arXiv-2612.36148-Conservative-Time-Dependent-Bases-Vlasov-Poisson.md
├── 2026-12-23-arXiv-2612.36023-CCL-Gas-Surface-Scattering-High-Velocity.md
├── 2026-12-23-arXiv-2612.35804-Active-Carpets-Stokes-Spectral-Filtering.md
├── 2026-12-23-arXiv-2612.37450-Confined-Active-Rotors-Vortex-Tripoles-Gyromers.md
├── 2026-12-23-arXiv-2612.37042-Localized-Surface-Activity-Deformable-Cell-Swimming.md
├── 2026-12-23-arXiv-2612.36138-MEOW-Waveforms-Planar-Extensional-Flow.md
├── 2026-12-23-arXiv-2612.37401-Elastohydrodynamic-Adhesion-Normal-Lubrication.md
├── 2026-12-23-arXiv-2612.36558-HeII-Rotating-Spherical-Thermal-Counterflow.md
├── 2026-12-23-arXiv-2612.36470-DBD-Plasma-Thrust-Sub-Atmospheric.md
├── 2026-12-23-arXiv-2612.35762-Moist-Shallow-Water-Convective-Organization.md
├── 2026-12-23-arXiv-2612.36084-Physics-Driven-Residual-RNN-Inverse-Heat.md
├── 2026-12-23-arXiv-2612.35725-Deep-Energy-Method-Dynamic-Brittle-Fracture.md
├── 2026-12-23-arXiv-2612.37530-CarboSAMY-Carbonaceous-Particle-TEM-Segmentation.md
└── daily-search-report-2026-12-23.md
```

> 📌 **本轮共 23 篇笔记 + 1 份日报**，全部为首次入库（与库内 819 个 arXiv ID 零重叠）。

---

*🥢 本轮共收录 **23 篇**流体力学相关论文，全部为首次入库。核心主题集中在**燃烧理论的规范不变性推广与声学源项修正**（预混火焰二阶燃烧律 + APE-VD 变密度算子）、**壁湍流内层结构的统一识别**（对数律凹陷/隆起解释了 von Kármán 常数的散落）、**界面输运的多相强耦合建模**（动理学-连续体液滴蒸发 + 三元相场盐析）、**数值方法的"定义错误"暴露与证明补全**（APE-4 左端项物理错误、LBM 四阶旋转不变性 vs 离散稳定性、GSIS 非线性 $O(\varepsilon^2)$ 收敛证明）以及**ML 的结构化嵌入**（UM2N 网格自适应 24–34× 加速、演化式传感器重构、守恒内嵌低秩 ROM）。*
