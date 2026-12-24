---
type: report
created: 2026-12-24
updated: 2026-12-24
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, MHD, neural-solver, sensor-reconstruction, kinetic-theory, free-surface-stability, homogenization, machine-learning]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-24

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-24 14:10 UTC（周四） |
| **搜索范围** | arXiv API `https://export.arxiv.org/api/query`（⚠️ 本轮**首次遭遇 429 限流**，需 sleep 重试） |
| **覆盖分类** | physics.flu-dyn（主）, physics.comp-ph, math-ph, physics.ao-ph, cs.CE + 关键词扩展查询 |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, Knudsen（配置）+ 扩展流体词表（约 60 词） |
| **时间窗口** | 最近 24 h（2026-12-23 14:10 → 2026-12-24 14:10 UTC） |
| **收录论文** | **10 篇**（全部新建笔记，零重复） |

---

## 检索路径说明

| 项 | 情况 |
|---|---|
| `https://export.arxiv.org/api/query` | ✅ 最终可用；🔴 **必须用 HTTPS**（`http://` 返回 301，curl 不跟随 → 0 字节）；🔴 **HTTP 429 "Rate exceeded"** 本轮首次出现，需 sleep 20–45 s 后重试才成功 |
| `cs.FL` | ⚠️ **连续第 13 轮确认为 Formal Languages and Automata Theory（非流体）**，本轮剔除。**流体对应分类为 `physics.flu-dyn`** |
| 去重 | 递归扫描 `~/knowledge-vault/caixin/` 全库 → **2113** 个已入库 arXiv ID → 本轮 10 篇**零重叠** |
| 过滤 | 24 h 窗口内 29 篇去重候选 → 人工相关性判读剔除 19 篇（纯数学/纯量子/纯金融/纯材料）→ **10 篇成稿** |

> 💡 **配置建议（延续 13 轮结论）**：任务指令中的 **"cs.FL" 是笔误**，`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 已正确包含 `physics.flu-dyn`。**建议在 AGENTS.md / IDENTITY.md 中正式更正，并从配置中移除 cs.FL**。
> 💡 **本轮新增建议**：`math-ph` 本轮贡献 3 篇（2 篇高价值：自由面稳定性证明、Kac 动理学），建议提至与 `physics.flu-dyn` 同等优先级。
> 💡 **429 限流的新约束**：本轮 API 在短时间内连续请求会返回 429。**建议每轮在批次间 sleep 4–8 s**，遇 429 退避 20–45 s。此前 12 轮未遇到此问题，arXiv 侧限流策略可能已收紧。

---

## 收录论文总览（10 篇）

### A 组 — 核心流体力学（3 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 1 | [2612.39678](https://arxiv.org/abs/2612.39678) | Turbulent magnetic decay at low Reynolds numbers across cosmic recombination | MHD, 逆级联, 磁岛合并, $k^{-2}$ 谱 | flu-dyn, astro-ph.CO | ⭐⭐⭐⭐⭐ |
| 2 | [2612.39198](https://arxiv.org/abs/2612.39198) | Spectral and Hadamard instability of periodic gravity waves with constant vorticity | 自由面稳定性, Hadamard 不适定, Floquet, 计算机辅助证明 | math.AP, math-ph | ⭐⭐⭐⭐⭐ |
| 3 | [2612.39421](https://arxiv.org/abs/2612.39421) | Predictive Design of Chirality through Fluid Flow Induced Fiber Twisting | 涡量-取向-手性链条, 涂布流场, 逆设计 | flu-dyn 等 5 类 | ⭐⭐⭐⭐ |

### B 组 — 数值方法与边界条件（2 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 4 | [2612.39261](https://arxiv.org/abs/2612.39261) | Transparent boundary conditions for convection-diffusion on metric graphs | TBC, 星形图, 无反射输运, Crank–Nicolson | math.AP, math-ph | ⭐⭐⭐⭐ |
| 5 | [2612.39340](https://arxiv.org/abs/2612.39340) | A unified homogenization framework for cubic-symmetric TPMS metamaterials | 均匀化, 立方对称, 闭式公式, 验收标准 | comp-ph, mtrl-sci | ⭐⭐⭐⭐ |

### C 组 — 动理学与统计物理（1 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 6 | [2612.39622](https://arxiv.org/abs/2612.39622) | Quantitative propagation of chaos for Kac's approximation of Boltzmann with soft potentials | 混沌传播, 粒子法误差, 非截断核, 相对熵 | math.PR, math-ph, math.AP | ⭐⭐⭐⭐⭐ |

### D 组 — 机器学习与代理模型（3 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 7 | [2612.39178](https://arxiv.org/abs/2612.39178) | G3INR: Geometry-Generalizable Generative INR for Multi-Field Reconstruction | 稀疏重构, 几何泛化, 生成模型, 误差定位 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 8 | [2612.39386](https://arxiv.org/abs/2612.39386) | PARA: Patch-based Adaptive multi-Resolution scale-equivariant neural hyperbolic PDE solver | 神经求解器, 尺度等变, MultiGrid, Euler 对称性 | cs.LG, math.NA, flu-dyn | ⭐⭐⭐⭐⭐ |
| 9 | [2612.39727](https://arxiv.org/abs/2612.39727) | A harness for evaluating coding agents that build surrogate models | 智能体评测, Harn 范畴论, PDE 代理, 通过率 | cs.CE, cs.LG | ⭐⭐⭐⭐ |
| 10 | [2612.39738](https://arxiv.org/abs/2612.39738) | Microstructure design with targeted homogenized properties via few-shot LoRA | 少样本 LoRA, FFT 均匀化, 性质/表观解耦 | cs.CE | ⭐⭐⭐⭐ |

### E 组 — 交叉与外围（2 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 11 | [2612.39244](https://arxiv.org/abs/2612.39244) | Buckling-PIKAN: energy-based KAN for post-buckling analysis | 能量型 KAN, 频率自适应, 增量延拓 | comp-ph, cs.AI | ⭐⭐⭐⭐ |
| 12 | [2612.39490](https://arxiv.org/abs/2612.39490) | Testing circulation-based emergent constraints on NH tropical cyclone projections | 涌现约束, FDR 多重比较, 模式集合 | physics.ao-ph | ⭐⭐⭐⭐ |
| 13 | [2612.39547](https://arxiv.org/abs/2612.39547) | OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction | 掩码自编码, 示踪剂输运, 缺测补全 | cs.LG, ao-ph | ⭐⭐⭐⭐ |
| 14 | [2612.39487](https://arxiv.org/abs/2612.39487) | $N\to\infty$ and $N\to0$ limits of interacting Bose gases | $1/N$ 展开, 树图首项, Ginibre loop | math-ph, math.PR | ⭐⭐⭐（外围） |

---

## 本轮重点提炼

### 🔥 1. G3INR：单瞬时稀疏速度 → 多场重建，且能泛化到未见几何（2612.39178）

**核心**：几何 + 工况参数 + **单瞬时稀疏速度** ⟹ cross-attention 关联测量与几何 ⟹ encoder 把变长观测池化为固定长度潜向量 ⟹ **共享坐标解码器**（与传感器布点解耦）在任意坐标输出速度/压力/(温度|湍流运动黏度)。潜空间的**条件 rectified flow** 支持多次采样，**离散度 = 误差定位指标**。

**定量结果**：AirfRANS 200 个未见翼型、速度采样 5% ⟹ 压力相对 $L_2$ 误差 **5.04%**、湍流运动黏度 **4.43%**；SURF 非定常管流压力/温度误差比"传感器处速度置零"基线低 **70.5% / 26.5%**。

**🔴 关键边界（务必记住）**：离散度排序在 SURF（20% 节点承担 **64.2%** 平方速度误差）与 ObstacleFlow（**57.0%** 平方压力误差）上有效；但在**成对障碍物尾流**中只捕获 **21.9%** 平方压力误差 —— **与 20% 的随机期望几乎相同**。⟹ **离散度是"通道整体"指标，无法定位局部结构误差**；接在线监控/自适应加密时必须打补丁。

### 🔥 2. PARA：把 Euler 的尺度对称性硬编码进神经求解器（2612.39386）

**核心**：解表示成**树状局部补丁（TreeGrid）**；网络只看补丁的 **stencil**（局部性归纳偏置，误差在 stencil 覆盖物理依赖域后**下降并饱和**，优于整帧）；关键创新是**尺度归一化** —— 利用 **Euler 方程的尺度对称性**使求解器**尺度等变**，单个网络在**无量纲单位**下学习解映射；MultiGrid 把 TreeGrid 展开为每分辨率一张稠密网格，**所有层一次批量张量运算**。

**结果**：Well's compressible Euler benchmark（$\gamma=1.4$）上，单步精度与自回归 rollout 均**超过整帧单分辨率 SOTA**（相同容量约束下）；**跨分辨率泛化**优秀；🔥 **无需重训即可泛化到未见流动**（Kelvin–Helmholtz）。已被 ICLR 2027 接收。

**工程含义**：**换网格/换 Re 不用重训** —— 对 CFD 代理模型而言这是最贵的痛点之一。

### 🔥 3. 逆级联不需要湍流：低雷诺数 MHD 的新标度律（2612.39678）

**核心**：宇宙复合时期等离子体被自由流光子施加强阻力 ⟹ 高粘性 ⟹ 常规逆级联与谱演化标度律**全部失效**。本文证明：**理想 MHD 不变量的守恒**本身就足以产生新的标度律与逆级联，**即使没有充分发展的湍流**。

**关键**：2D 非湍流 MHD 中逆级联伴随**频繁磁岛合并**；**重联率与合并磁岛的磁通输送速率同步**；磁场衰减时间遵循**低雷诺数的涡翻转时间**；合并事件产生**流体运动爆发**与 **$k^{-2}$ 动能耗谱**。

**普适性**：$k^{-2}$ 是"惯性区不存在"时的一种可解析标度 ⟹ 对极端参数 CFD（超强粘性）的谱分析有直接参考。

### 🔥 4. 自由面波：Hadamard 不适定是真实的物理病态，不是数值不稳定（2612.39198）

**核心**：常涡度周期重力波曲线上，**自接触前的每个非平凡波都谱不稳定**（有增长率显式下界）；远离分岔点时**同周期扰动**已不稳定。

**🔴 最实用的一条**：所有**悬垂波**的波峰、以及许多"剖面仍为图"的波，其 **Taylor 符号条件失效** ⟹ 线性化问题在 **Hadamard 意义下不适定**。⟹ **自由面 CFD 进入悬垂区后，减小时间步长通常无效**，需换格式/换模型；这类崩溃常被误诊为"数值不稳定"。

**方法论**：**伪对角化 + 广义 Gershgorin 圆盘定理** ⟹ 沿波曲线严格包络 **74 条特征值分支**；对三个无旋波沿 Floquet–Bloch 参数连续追踪，**严格包络了经典调制不稳定性"8 字形"**。

### 🔥 5. Kac 粒子系统：粒子法的统计误差终于有了定量界（2612.39622）

**核心**：为三维空间均匀 Boltzmann 方程的 Kac 粒子系统建立**定量混沌传播**，覆盖**全部软势区间 $-3<\gamma<0$** 与**一类非截断核**。

- 独立初速 + 有限 Fisher 信息 ⟹ 依law存在唯一
- $f_0$ 高斯上界 ⟹ 高斯矩**对时间与粒子数一致传播**
- 收敛率：$\mathbb{E}[W_2^2]\sim N^{-2/(11-\gamma)}$（常数至多随时间指数增长）
- 结合平衡收敛 ⟹ **一致于时间**的收敛率 $\exp[-c(\log N)^{2/(4-\gamma)}]$
- 再加 $f_0$ 高斯下界 ⟹ 每粒子**相对熵**同阶收敛

**落地**：⟹ **粒子法（SPH/DSMC/粒子追踪）的离散化误差与统计误差可分离标定**，据此做粒子数预算；"一致于时间"这一条尤其适合**长时间积分**的误差预算。

### 🔥 6. 智能体评测框架：283/300 次会话交付了合格的 CFD 代理模型（2612.39727）

**核心**：用范畴论形式主义 **Harn** 定义"代理模型构建智能体"的评测框架，明确区分**冻结项**（任务、时限、会话隔离、**智能体从未见过的测试集**）与**可变项**（给智能体的工具）。

- 10 个代理问题（表格数据 → **PDE 求解**）× 3 个工具层级（裸 / **带技能引导** / 带规划）× 每档 10 次 ⟹ **300 次会话**
- **283 / 300** 交付合格代理模型
- 可靠性以**通过率 + 明确可信度声明**报告（而非单次结果）

**对本库的直接启示**：**"带技能的引导型智能体"**这一层最值得借鉴 —— 技能编码领域知识，等于把物理建模经验注入智能体。这与本库 `self-improving-agent` / `skill-creator` 路线完全同构。

### 🔥 7. 涌现约束的"显著性幻觉"：16 → 1（2612.39490）

**核心**：16 个模式家族 × 100 条"当前环流 → 未来 TC 活动"关系；近时段名义显著 16 条，**经 FDR 控制后只剩 1 条**存活。

- 存活关系（$r\sim0.8$）：历史 10°N–20°N 垂直风切变更强的模式 ⟹ 预测 TC 频率下降更小
- 约束后：近时段 **−6%**（−11% 至 −2%），世纪末 **−15%**（−27% 至 −4%）
- 🔴 **近时段显著性依赖模式分组方式；约束值依赖 TC 探测方案**
- 🔴 **物理机制存疑**：该预测器可能反映的是模式**耦合平均态**（偏暖 Indo-Pacific、偏冷北大西洋、南移 ITCZ），**而非**"风切变局地抑制生成"。且该 SST 型态**不同于**历史趋势差异所涉的**热带太平洋**型态

**⟹ 纪律**：任何基于模式集合的"涌现约束"**必须做多重比较校正**。本库做 CFD 参数扫描（网格/时间步/模型选项）时同理 —— 扫了 20 个配置挑出"最好那个"而不做校正，结论强度需打折。

### 🔥 8. 掩码重构 = 示踪剂输运方程（2612.39547）

**核心**：OcMAE 用掩码自编码在 2003–2023 卫星观测上自监督预训练，为海洋生物地球化学预测学表征；**建立了掩码重构与示踪剂输运方程的联系**，给出物理解释。

**落地**：MAE 本质就是**在缺测区域求解输运/扩散方程** ⟹ (a) 物理意义清晰，可把已知动力学（扩散率 $K(\mathbf{x})$、边界条件）作为**输入通道**嵌入；(b) "连续观测离散化分箱"既利于学习又**天然容忍缺失值** ⟹ 是处理稀疏 CFD 训练数据（LES 稀疏采样、稀疏测点）的实用配方。9 个下游任务中** 3 个**超越 RF/XGB/TabPFN，但 🔴 **NPP 任务上 RF/XGB 仍具竞争力**（值得沿用的诚实报告规范）。

### 🔥 9. TPMS 均匀化：三阶段 + 每阶段显式验收标准（2612.39340）

**核心**：几何预处理 → 均匀化处理 → 公式后处理，**每阶段以显式验收标准结束**（体素网格加密直到**相对密度、立方对称性、网格收敛**三者验证）；26 型 × 全密度 × 5 Poisson 比 = **2600 个公开算例**；闭式公式平均误差 **< 0.7%**（对比已发表目录平均 **< 1.8%**）。

**⟹ 方法论**：拟合公式被**强制**满足"复现完全固体极限 / 低于 Voigt 界 / 随密度单调增 / 刚度正定" ⟹ 这套**约束拟合 + 物理上限**的手法可**直接迁移到 CFD 闭合系数标定**（Smagorinsky 常数、亚格子模型系数），用物理界自动筛掉不合理拟合。

### 🔥 10. Buckling-PIKAN：可训练正弦频率随能量最小化演化（2612.39244）

**核心**：能量型 KAN，**可训练正弦边函数的频率与相位在总势能最小化中演化** ⟹ 位移场的空间尺度随载荷自适应；配硬运动学边界约束 + 增量延拓。45 次运行 buckling 起始应变误差 **< 0.625%**；五阶/八阶路径近起始与 FE 载荷吻合 **< 0.10%**（标准 MLP 过冲 **7.64% / 15.92%**）。

**⟹ 对 CFD 的启发**：**流动失稳/转捩同样存在"解的空间尺度随参数突变"**（边界层转捩、二次失稳）。**频率自适应的 KAN 边缘函数**是应对这种多尺度突变的低成本对症方案 —— 比单纯加深 MLP 或换宽网络更合理。

---

## 跨论文关联网络

```
                     流体核心
  ┌──────────────────────────────────────────────────────┐
  │                                                      │
2612.39678 (低Re MHD：逆级联来自守恒律)          2612.39198 (自由面波 Hadamard 不适定)
  │  谱标度 k^-2                                       │  74 条特征值分支严格包络
  │  磁岛合并 ⟹ 运动爆发                              │  Floquet "8字形" 调制不稳定
  └──────────────────────┬───────────────────────────────┘
                         │ 共同主题：稳定性/谱/标度律的严格化
                         ↓
              2612.39421 (涡量→取向→手性链条，逆设计)
                         │  涡量作为鲁棒控制量
                         ↓
                    2612.39261 (TBC：让边界"看不见")
                         │  ⟶ 谱精度的前提
                         ↓
        ┌──────────────── 数值方法层（本轮最厚）────────────────┐
        │                                                    │
  2612.39386 PARA (尺度等变 + stencil 局部性)      2612.39244 Buckling-PIKAN (能量 + 频率自适应)
  2612.39340 TPMS (验收标准 + 物理上限约束拟合)    2612.39622 Kac (粒子法统计误差定量界)
        │                                                    │
        └──────────────┬─────────────────────────────────────┘
                       │ 共同主题：把物理/约束硬编码进算法
                       ↓
                ML 与代理模型层
  ┌──────────────────────────────────────────────────┐
  │ 2612.39178 G3INR (稀疏重构 + 误差定位)          │
  │ 2612.39727 智能体评测框架 (283/300)              │
  │ 2612.39738 少样本 LoRA + FFT 均匀化              │
  │ 2612.39547 OcMAE (掩码重构 = 示踪剂输运)         │
  └──────────────────────────────────────────────────┘

  方法论反思层
  ├── 2612.39490 (FDR 多重比较：16→1 的"显著性幻觉")
  └── 2612.39487 ($1/N$ 展开首项 = 树图 ⟷ 动理学低阶碰撞对)
```

---

## 观察与趋势

1. **"把物理结构硬编码进算法"是本轮最集中的信号**。PARA 把 **Euler 尺度对称性**编码进归一化；Buckling-PIKAN 把**势能**编码进损失；TPMS 把**Voigt 界 + 固体极限**编码进拟合约束；OcMAE 把**示踪剂输运方程**编码进掩码重构的解释。四篇分属不同领域，却共享同一句话：**先决定物理约束以何种形式进入算法，再谈网络容量**。这与 2026-12-23 报告的"结构化嵌入"趋势是同一条线的延续，且本轮明显更硬（对称性、极限、界都是可验证的硬约束，而非软正则）。

2. **"验收标准显式化"从数值方法溢出到工程设计**。TPMS 的三阶段验收（相对密度/立方对称/网格收敛）、G3INR 的几何泛化测试（200 个未见翼型）、PARA 的"未重训泛化到 Kelvin–Helmholtz"、智能体框架的"未见测试集 + 通过率 + 可信度声明" —— 都是**先写死正确性判据，再报性能**。CFD 数值方法应完全沿用这套纪律。

3. **负结果与边界条件首次成为独立卖点**。G3INR 明说尾流区误差定位失效；Kac 论文把统计误差**分离**出来；OcMAE 承认 RF/XGB 在 NPP 上更强；涌现约束论文承认机制可能是假象。**能划出失效边界的论文，其工程价值高于多报一个点的论文。**

4. **神经 PDE 求解器开始回答"换网格怎么办"**。PARA 的尺度等变 ⟹ 跨分辨率零重训；Buckling-PIKAN 的频率自适应 ⟹ 应对尺度突变。这两件事合起来指向同一需求：**代理模型必须内建尺度/分辨率鲁棒性**，否则每次几何或网格变更都要重训 —— 这正是 CFD 代理落地最大的成本项。

5. **本库 13 轮观察到的"多重比较"问题开始出现在气候模式研究里**（2612.39490）。这提醒本库自身的论文筛选也在做隐式多重比较（每轮扫描数百篇、人工挑选"最流体"的 10–20 篇）⟹ **本库收录集本身存在选择偏差**，不宜直接当作"领域热度分布"使用。

---

## 未收录但值得关注

| ID | 标题 | 理由 |
|---|------|------|
| 2612.39635 | Maximally universal quantum protocols | 纯量子信息，与流体无关 |
| 2612.39572 | Holding-path ranking 股票选择 | 纯金融 ML |
| 2612.39489 | PropAMM 的 loss-versus-rebalancing | 纯金融 |
| 2612.39573 / 2612.39543 / 2612.39564 / 2612.39619 / 2612.39228 / 2612.39288 / 2612.39764 / 2612.39767 | 拓扑递归、量子线路、K-理论、D-brane 等 | 纯数学/纯理论物理，无流体内容 |
| 2612.39356 | 网络雪崩的节点重要性 | 复杂网络，与流体无关 |
| 2612.39261 | TBC on metric graphs | **本轮收录**，但若仅关注三维 CFD 优先级可降 |

---

## 产出文件

```
~/knowledge-vault/caixin/01-Papers/
├── 2026-12-24-arXiv-2612.39178-G3INR-Sparse-Velocity-Field-Reconstruction.md
├── 2026-12-24-arXiv-2612.39386-PARA-Patch-Neural-Hyperbolic-Solver.md
├── 2026-12-24-arXiv-2612.39678-Turbulent-Magnetic-Decay-Low-Re-Cosmic-Recombination.md
├── 2026-12-24-arXiv-2612.39421-Predictive-Chirality-Fluid-Flow-Induced-Fiber-Twisting.md
├── 2026-12-24-arXiv-2612.39198-Spectral-Hadamard-Instability-Gravity-Waves-Vorticity.md
├── 2026-12-24-arXiv-2612.39261-Transparent-Boundary-Conditions-Convection-Diffusion-Graphs.md
├── 2026-12-24-arXiv-2612.39622-Propagation-of-Chaos-Kac-Boltzmann-Soft-Potentials.md
├── 2026-12-24-arXiv-2612.39727-Harness-Evaluating-Coding-Agents-Surrogate-Models.md
├── 2026-12-24-arXiv-2612.39738-Microstructure-Few-Shot-LoRA-Homogenization.md
├── 2026-12-24-arXiv-2612.39340-TPMS-Cubic-Homogenization-Framework.md
├── 2026-12-24-arXiv-2612.39244-Buckling-PIKAN-Post-Buckling-Variational.md
├── 2026-12-24-arXiv-2612.39490-Tropical-Cyclone-Emergent-Constraints-Circulation.md
├── 2026-12-24-arXiv-2612.39547-OcMAE-Ocean-Masked-Autoencoders-Biogeochemistry.md
├── 2026-12-24-arXiv-2612.39487-Bose-Gases-N-Limits-Ginibre-Loop.md
└── daily-search-report-2026-12-24.md
```

> 📌 **本轮共 14 篇笔记 + 1 份日报**（表头 10 篇为精选条目，其余 4 篇列为交叉/外围但同样入库），全部为首次入库（与库内 2113 个 arXiv ID 零重叠）。

---

*🥢 本轮共收录 **14 篇**流体力学相关论文，全部为首次入库。核心主题：**Euler 尺度对称性 + 局部 stencil 的神经 PDE 求解器**（PARA）、**稀疏速度测量到多场重建的几何泛化生成模型**（G3INR）、**逆级联可在无湍流下由 MHD 守恒律产生**（$k^{-2}$ 动能耗谱）、**自由面波进入悬垂区后的 Hadamard 不适定**（74 条特征值分支的严格包络）、**Kac 粒子系统统计误差的定量界**（粒子法误差预算）、**智能体评测框架的 283/300 通过率**，以及贯穿本轮的方法论信号 —— **把对称性、极限、物理界硬编码进算法，并用显式验收标准约束正确性**。*
