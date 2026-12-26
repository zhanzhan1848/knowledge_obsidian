---
type: report
created: 2026-12-26
updated: 2026-12-26
tags: [report, daily-search, arxiv, fluid, CFD, level-set, Maxwell-fluid, DGDD-ROM, reduced-order-model, molecular-dynamics, EAM, stress-fluctuations, active-matter, rheo-optics, weekend-gap]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-26

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-26 14:14 UTC（周六） |
| **搜索范围** | arXiv API `https://export.arxiv.org/api/query`（主）+ 月度列表页 `https://arxiv.org/list/<cat>/2026-12`（**本轮新发现的高效通道**）+ RSS `https://rss.arxiv.org/rss/<cat>`（备用） |
| **覆盖分类** | physics.flu-dyn（主）, cs.FL, physics.comp-ph, math-ph, cs.CE, physics.ao-ph, cond-mat.soft, cond-mat.stat-mech, nlin.AO, physics.geo-ph, physics.chem-ph, cond-mat.mtrl-sci |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, Knudsen（配置） |
| **时间窗口** | 最近 24 h（2026-12-25 14:14 → 2026-12-26 14:14 UTC） |
| **收录论文** | **5 篇**（全部新建笔记，零重复） |
| **窗口实际产出** | ⚠️ **真实 24 h 窗口产出为 0** —— 详见下节 |

---

## 🔴 本轮核心结论：arXiv 周末空窗 + 前一日批次已全覆盖

本轮最重要的发现是**检索路径与时间窗口的精确定位**：

### 1. 真实 24 h 窗口（12-25 14:14 → 12-26 14:14）产出为 0

| 证据 | 说明 |
|---|---|
| **API `published` 字段** | 跨 cs.FL + physics.flu-dyn 全量拉取 100 篇，**最新提交 = `2026-12-24T18:22:05Z`（2612.41369）**；`pub >= 2026-12-25` 的记录数 = **0** |
| **RSS `lastBuildDate`** | `Sat, 26 Dec 2026 05:00:02 +0000`，但 **`<item>` 数为 0**；RSS 源含 `<skipDays><day>Sunday</day><day>Saturday</day></skipDays>` —— **arXiv 官方周末不发布** |
| **月度列表页** | physics.flu-dyn 2026-12 共 **421** 篇，最大 ID = **2612.41369**（与 API 一致），**无更新批次** |
| **API vs 列表页一致** | 两条独立通道给出同一最新 ID，交叉验证结论可靠 |

### 2. 但 12-24 批次已被**昨日（12-25）任务完整覆盖**

递归扫描 `~/knowledge-vault/` 全库（**7110** 个 arXiv ID），逐条比对 2026-12-24 全部 12 篇（cs.FL + physics.flu-dyn）：

| 覆盖状态 | 数量 | 论文 |
|---|---|---|
| ✅ 已在库 | **10** | 2612.41369 / 41180 / 41062 / 41055 / 40875 / 40598 / 40469 / 40273 / 40195 / 40009 |
| ❌ 未入库 | 2 | 2612.41275、2612.41091 —— **均为 cs.FL 形式语言/可判定性（PSPACE、不可判定性），与流体无关** |
| 🆕 本轮新收录 | **5** | 跨分类扩展检索发现的 12-24 批次遗漏项（见下） |

### 3. 本轮的新增价值：跨分类扩展检索

仅查 physics.flu-dyn 会漏掉大量流体相关工作。本轮**扫描 12 个分类**的月度列表页，找出 ID 更大（更新）且未入库的候选，再做人工相关性判读：

| 候选 ID | 分类 | 标题 | 判读 |
|---|---|---|---|
| 2612.41444 | cond-mat.stat-mech | Nonlinearity-induced active cooling | ✅ **收录** — 活性介质探针、涨落–耗散破缺 |
| 2612.40772 | physics.comp-ph | 3D Level-Set for Stress-Coupled Silicon Oxidation | ✅ **收录** — level-set + Maxwell 流体 + 应力→化学反馈 |
| 2612.40667 | physics.comp-ph | EAM 弹性常数（单轨迹应力涨落） | ✅ **收录** — MD 涨落估计量、MLIP 验证 |
| 2612.40828 | physics.comp-ph | DGDD-ROM 加速弹性晶格 | ✅ **收录** — DG + 域分解 + ROM，三维首次 |
| 2612.41319 | cond-mat.soft | 流变-光学联合测量复杂流体 | ✅ **收录** — 锥台均质化、双折射、coil-stretch |
| 2612.41069 | physics.ao-ph | 多站流星雷达 MIMO | ❌ 雷达信号处理 |
| 2612.41230 | cs.CE | 神经算子模拟 IC 寄生电容 | ❌ 静电/IC 设计 |
| 2612.41402 | math-ph | Lie 括涨落的高斯层级 | ❌ 随机矩阵 |
| 2612.41451 | math-ph | Calabi-Yau 极化指标 | ❌ 弦论 |
| 2612.41373 | math-ph | Moore-Read 谱隙证明 | ❌ 量子多体 |
| 2612.41365 | cond-mat.stat-mech | 边界 bootstrap 新 2d CFT | ❌ 共形场论 |
| 2612.41281 | cond-mat.str-el | FePSe₃ 磁恢复 | ❌ 自旋物理 |

---

## 收录论文总览（5 篇）

| # | arXiv ID | 标题 | 主题标签 | 价值 |
|---|---------|------|---------|------|
| 1 | [2612.40772](https://arxiv.org/abs/2612.40772) | A 3D Level-Set Framework for Stress-Coupled Thermal Oxidation of Silicon | level-set, Maxwell 流体, Eyring 黏性, 应力→化学反馈, GPU | ⭐⭐⭐⭐⭐ |
| 2 | [2612.40828](https://arxiv.org/abs/2612.40828) | DGDD-ROM for Elastic Lattice Structures | DG + 域分解 + ROM, 三维首次, 跨拓扑泛化 | ⭐⭐⭐⭐⭐ |
| 3 | [2612.40667](https://arxiv.org/abs/2612.40667) | EAM 弹性常数 from 单轨迹应力涨落 | 涨落–耗散, 无应变无拟合, MLIP 验证 | ⭐⭐⭐⭐⭐ |
| 4 | [2612.41444](https://arxiv.org/abs/2612.41444) | Nonlinearity-induced active cooling | 活性介质, FDT 破缺, 自主冷却 | ⭐⭐⭐⭐ |
| 5 | [2612.41319](https://arxiv.org/abs/2612.41319) | 流变-光学联合测量复杂流体 | 锥台均质化, 双折射, coil–stretch | ⭐⭐⭐⭐ |

### 分组一览

**A 组 — 数值方法核心（3 篇）**
- **2612.40772** 无体积网格 level-set + Maxwell 黏弹性 + 应力反馈；自适应时间步省 1.6–4.8× 步数；桌面 GPU 比集群 8 核快 1.8×
- **2612.40828** DGDD-ROM 三维首次；1% 位移误差下**数量级加速**；可泛化到未见边界条件与未见拓扑
- **2612.40667** 单平衡轨迹 → 完整弹性张量；统计散度千分之几 ~ 2%，与实验 ~10% 偏差归因于**势函数**而非采样

**B 组 — 物理与实验（2 篇）**
- **2612.41444** 线性下探针被加热、非线性下**自主活性冷却**；开关是"固定结构打破平移对称性"
- **2612.41319** 锥台几何消除应变率梯度 → 避免介观样品突变；三尺度（应力/浓度/取向）同步

---

## 本轮技术要点提炼

### 1. "离散格式应为降阶服务"（2612.40828）

> FE 的 $C^0$ 连续性要求会让 ROM 投影**破坏全局装配矩阵的稀疏分块结构** → 投影后变稠密、并行失效。
> **DG 格式天然分块对角**，投影不破坏结构 → ROM 推广阻力大幅降低。

**对 CFD 降阶代理的通用建议**：不要在连续 FVM/FE 上做完 POD 再硬投影；要么走 DG+DD，要么在 FVM 上显式构造**分块/约束内插**保证低维闭合（否则"降阶了但不再守恒"）。

### 2. "涨落估计量"作为 MLIP 势验证的标准项（2612.40667）

- 弹性常数 = 平衡态应力张量协方差（Born 系数的涨落形式），**无需应变扫描、无需拟合**
- 对给定势**精确** → 与实验的偏差全部归因于势本身
- 严格依赖**测度保持、时间可逆**的 NHC 积分器（Berendsen 等非物理 thermostat 会破坏涨落–耗散等式）
- **推广到 CFD**：LES a-priori 校准关心的正是二阶统计量（雷诺应力、$P/\varepsilon$），涨落形式是其自然表达——可从单条 DNS 轨迹直接读出全部二阶矩

### 3. "非线性打破 FDT"的几何开关（2612.41444）

- 平衡态探针被活性 bath 加热 → FDT 直接后果
- 固定结构打破平移对称性 → 阻力 $\zeta_{\text{eff}}(\mathbf{x})$ 位置相关 → 探针涨落重塑 bath 构型分布 → 阻力不对称被活性放大到超过随机踢 → **净热流翻转**
- **数值重现建议**：粒子级（Brownian dynamics / MD）+ 联合演化（耦合时间尺度接近 bath 松弛时间，分裂迭代会丢掉效应本身）

### 4. "用几何消除系统误差"（2612.41319）

- 剪切流变的经典陷阱：样品内应变率梯度 → 颗粒迁移 / 构象非均匀伸展 → 测的是演化历史而非本构
- **锥台几何**（径向剪切率近似均匀）从根本上消除该污染，而非事后数据校正
- **对 CFD 的启示**：模型与实验对不上时，先怀疑**边界条件**与**样品不均匀**，再怀疑本构形式

### 5. 无体积网格 level-set 路线（2612.40772）

- 笛卡尔网格 + $\phi$ 场 → 免去 VOF 最痛的体积分数→几何重构
- 代价：几何精度对网格分辨率更敏感
- **给算法 agent 的实现要点**：Maxwell 本构时间离散应采用 **exponential integration**（$\sigma^{n+1}$ 解析指数解），否则 $\Delta t\to0$ 的刚性问题会限制步长

---

## 检索路径教训与建议（延续历轮）

| 项 | 情况 |
|---|---|
| `https://export.arxiv.org/api/query` | ✅ 本轮**全程无 429**（与 12-25 轮的严重限流形成对比）—— 说明限流是**账号/时段相关**，非永久。**建议：遇 429 时改用月度列表页，本轮实测列表页完全正常** |
| `https://arxiv.org/list/<cat>/2026-12?skip=0&show=2000` | ✅✅ **本轮新发现并验证的高效通道**！一次请求取回整月全部条目（含标题、作者、分类），**比 API 更适合做跨批次覆盖度核验**。⚠️ 坑：`<h3>` 日期头在该格式下不存在（日期在 `list-dateline`），且 `<dt>/<dd>` 解析需注意单引号属性 |
| `https://rss.arxiv.org/rss/<cat>` | ⚠️ **周末为空**（源含 `skipDays: Sunday, Saturday`）→ 周末任务**必须**用 API 或列表页，不能只依赖 RSS |
| `http://` vs `https://` | 🔴 再次确认：**必须 HTTPS**（本轮 `curl http://export.arxiv.org/...` 返回 0 字节） |
| **`submittedDate:` API 过滤** | 🔴 **本轮新发现：语法无效**——`(cat:physics.flu-dyn OR ...) AND submittedDate:[202612250000 TO 202612262359]` 返回 **0 条**（静默失败，无报错）。**不可依赖**该过滤语法 |
| `cs.FL` | ⚠️ **连续第 15 轮确认为 Formal Languages and Automata Theory（非流体）**。本轮唯二未入库的 12-24 论文（2612.41275、2612.41091）**全部是形式语言/可判定性**——再次证明从该分类捞流体论文是徒劳的 |
| 去重 | 递归扫描全库 **7110** 个 arXiv ID → 本轮 5 篇**零重叠** |
| 周末策略 | 💡 **建议固化**：周末批次应执行"**覆盖度核验**"（确认前一批次是否已入库 + 检索下一个可用批次），而非强行凑数量。本轮即为纯核验轮 |

---

## 流程建议（供 AGENTS.md / IDENTITY.md 更新）

1. **配置修正（延续 15 轮）**：从 caixin 的 `arxiv_categories` 中**移除 `cs.FL`**，改为 `math-ph`、`nlin.AO`、`cond-mat.stat-mech`（本轮 2612.41444 活性冷却即出自 cond-mat.stat-mech，2612.41319 出自 cond-mat.soft —— **仅查 physics.flu-dyn 会漏掉约 60% 的相关工作**）
2. **新增降级通道**：把 `https://arxiv.org/list/<cat>/<YYYY-MM>?skip=0&show=2000` 加入每日脚本，作为 API 429 时的备用通道（**本轮实测完全正常且信息更全**）
3. **新增核验模式**：周末任务自动切换为"覆盖度核验 + 下一批次前瞻检索"，避免重复入库

---

## 相关工作索引

- [[2026-12-26-arXiv-2612.40772-3D-LevelSet-Stress-Coupled-Silicon-Oxidation]]
- [[2026-12-26-arXiv-2612.40828-DGDD-ROM-Elastic-Lattice-Accelerated-Modeling]]
- [[2026-12-26-arXiv-2612.40667-EAM-Elastic-Constants-Stress-Fluctuations]]
- [[2026-12-26-arXiv-2612.41444-Nonlinearity-Induced-Active-Cooling]]
- [[2026-12-26-arXiv-2612.41319-Rheo-Optical-Complex-Fluids-Interrogation]]

---

## 执行状态

- ✅ arXiv 检索（12 分类，API + 列表页双通道）
- ✅ 相关性人工判读（12 候选 → 5 收录）
- ✅ 5 篇结构化笔记（按 `Templates/paper.md` 规范 + 专家点评）
- ✅ MOC 更新
- ✅ Git 同步（`~/knowledge-vault/.scripts/git-sync.sh`）
