# 每日论文搜索报告 - 2026-12-21

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-21 14:16 UTC（周一） |
| **搜索范围** | arXiv **API** `export.arxiv.org/api/query` + **列表页** `arxiv.org/list/<cat>/recent` |
| **覆盖分类** | cs.FL（任务指定）、physics.flu-dyn（实际流体主分类） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence（及扩展词表） |
| **目标批次** | **Mon, 21 Dec 2026**（arXiv 最新公告批次） |
| **入库结果** | **16 篇新笔记**（physics.flu-dyn 批次全量，零重复） |

> ✅ **本轮为真正的"新批次"**：周五 12-18 批次已在 12-18/19/20 三轮收录完毕，本轮 12-21 批次 **16 篇全部为新增**，无需去重剔除。

---

## 检索路径说明（重要）

| 项 | 情况 |
|---|---|
| `export.arxiv.org` API | ⚠️ **间歇性 429 "Rate exceeded"**（`cat:cs.FL AND cat:physics.flu-dyn` 组合查询返回 0 条；`id_list` 批量查询超时） |
| `arxiv.org/list/<cat>/recent` HTML | ✅ **可用且更可靠**，本轮用于确认批次日期与全量条目 |
| `arxiv.org/abs/<id>` 单篇页 | ✅ **可用**，本轮 16 篇摘要全部经此通道抓取（稳定性优于 API） |
| 直接 `curl` | ❌ **被拦截**（返回 0 字节），必须走 web_fetch 工具 |
| **`cs.FL`** | ❌ **第 12 次确认为非流体**（Formal Languages and Automata Theory），本轮 6 篇全部剔除 |
| 去重 | 扫描 `01-Papers/` 全库 **2,002** 个 arXiv ID，本轮 16 篇**零重叠** |

### ⚠️ 分类误标说明（持续问题）

任务指令指定搜索 `cs.FL` + `physics.flu-dyn`，但 **arXiv 的 `cs.FL` 实为 "Formal Languages and Automata Theory"（形式语言与自动机理论）**，与流体力学无关：

- 该分类 12-21 批次 6 篇全部为计算复杂性/自动机理论论文（arXiv:2612.31190, 2612.30183, 2612.29927, 2612.29453, 2612.31130, 2612.29775）；
- 连续 12 轮（12-12 ~ 12-21）均已剔除，**本轮继续剔除**；
- 流体领域真正对应的分类是 **`physics.flu-dyn`**（本轮全部 16 篇来自此分类）及 `math-ph` / `physics.comp-ph` / `physics.ao-ph` / `cs.CE`。

> 📌 **建议**：将任务指令中的 `cs.FL` 更正为 `math-ph`（流体数学物理）或 `cs.CE`（计算工程），可显著提升命中率。

---

## 搜索结果

### physics.flu-dyn（Mon, 21 Dec 2026 批次，16 篇，全部收录）

| # | arXiv ID | 标题 | 主题标签 | 笔记 |
|---|---------|------|---------|------|
| 1 | 2612.31281 | Bifurcation & Stability of Wave Trains in Dispersion Generalized Ostrovsky Equations | 旋转波, 分岔, Floquet-Hill 谱 | ✅ |
| 2 | 2612.30877 | A laboratory study of the depth-resolved wave-induced mean flow in a rotating frame | Stokes 漂移, 惯性振荡, 旋转水槽实验 | ✅ |
| 3 | 2612.30781 | Getting out of the water: waves, vortices and the take-off of a parawing foil board | Kelvin 尾迹, 升力延迟, 教学模型 | ✅ |
| 4 | 2612.30453 | Ensemble-based optimisation of wall actuation promoting transition in a flat-plate boundary layer | 边界层转捩, 集合变分优化, TS 波 | ✅ |
| 5 | 2612.30237 | A slump of yield-stress material on a vertically vibrating plate | 黏塑性, HB 模型, 幂律蠕变 | ✅ |
| 6 | 2612.29918 | A family of transcritical exact solutions for the 2D nonlinear shallow water equations | 浅水方程, 精确解, 干湿界面, 基准 | ✅ |
| 7 | 2612.29885 | The axisymmetry of subsonic elliptical-jet noise examined through a resolvent lens | HEAR, 低秩声学算子, 喷流噪声 | ✅ |
| 8 | 2612.29578 | Finite-Transit Response of a Buoyant Plume to a Baroclinic Wave | 浮力羽流, 穿越时间, 相位锁定 | ✅ |
| 9 | 2612.29545 | Eddy-Structured Overturning and Diapycnal Flux over Abyssal Slopes | 涡分辨模拟, Ekman 输运, PV 混合 | ✅ |
| 10 | 2612.31225 | A theory of intermittency in active nematics at a low density of defects | 主动向列相, 双分形标度, Stokes 极限 | ✅ |
| 11 | 2612.31113 | An upscaling framework for single-component PFAS adsorption in water-saturated porous media | Poisson-Boltzmann, 上尺度, 吸附 | ✅ |
| 12 | 2612.31085 | A population-balance model for bubble breakup in Tessari-type foaming of shear-thinning liquids | 总体平衡模型, 气泡破碎, 幂律流变 | ✅ |
| 13 | 2612.30550 | Dispersion analysis of linearly well-balanced finite-volume schemes for 2D rotating shallow water on the sphere | 良平衡格式, 球坐标, 线性色散 | ✅ |
| 14 | 2612.29949 | Boundary integral equations for multivalued director fields: 2D liquid crystals and active nematics | 边界积分, 拓扑缺陷, 液晶 | ✅ |
| 15 | 2612.29527 | Efficient Quantum Legendre Readout of Differentiable Functions and Applications to PDE | 量子计算 CFD, Legendre 读出, 壁湍流 DNS | ✅ |
| 16 | 2612.29472 | Action-Informed Operator Learning for Optimal Control of Tracers in Steady Vortical Flow | 算子学习, 最优控制, Stuart 流 | ✅ |

### 其他分类

| 分类 | 21 Dec 批次 | 处理 |
|------|-----------|------|
| **cs.FL** | 6 | ❌ 全部剔除（形式语言/计算复杂性，非流体，累计第 12 轮） |

---

## 主题分布

```
数值方法 / 格式与稳定性        ████    4 篇  (25.0%)
理论 / 精确解 / 稳定性分析      ████    4 篇  (25.0%)
湍流 / 转捩 / 噪声              ███     3 篇  (18.8%)
海洋 / 大气 / 地球物理流动      ███     3 篇  (18.8%)
多相流 / 流变 / 泡沫            ██      2 篇  (12.5%)
机器学习 / 算子学习            █       1 篇  ( 6.3%)
```

---

## 重点论文速览

### 🔥 数值方法

- **2612.30550 良平衡格式色散分析** — 扩展球坐标旋转浅水方程的二阶/三阶渐近良平衡 FV 格式，研究其线性色散性质并新增一阶格式。结论：**必须至少保持地转平衡的多项式表示**才能保证长时间积分精度。最终应用于真实**气象海啸**事件模拟（含大气强迫 + 真实地形水深）。投稿 SIAM J. Sci. Comput.
- **2612.29918 二维浅水方程跨临界精确解** — 首次给出**平床上光滑 2D 跨临界精确解**。关键数学结构：标准涡模型的恒定排放量假设下**不存在**光滑定常跨临界解；通过在连续与动量方程中**同时引入分布式汇**（以当地流速移除流体），方程归约为**总水头与环量守恒**。附 6 类增量变体（白洞类比旋转水跃、床面台阶、移动干湿锋、空间变化 Manning 糙率、波动传播基准）——**可直接作为洪水求解器的单元测试基准**。

### 🔥 湍流与转捩

- **2612.30453 集合变分优化驱动边界层转捩** — 仅需**前向求解**（无伴随）的集合-变分优化器。3 次迭代内将预算从 TS 波转向斜波对（82% 分配给半频斜波对）。最优解 **35 倍**响应 + **23% 更少输入能量**，且能推进至 breakdown。最大增益来自**从未被主动激励的分量**（streak 与平均流畸变）。
- **2612.29885 HEAR 声学 resolvent** — 提出 Helmholtz-Equation Acoustic Resolvent，以物理启发源屏蔽矩阵 + 四极源约束构造**低秩**声学算子。解释"椭圆喷流声学上听起来是圆的"这一悖论：**传播子声学效率随方位角模态数强烈衰减**，其影响远强于水动力学场形状。投稿 JFM。

### 🔥 活性流体 / 软物质

- **2612.29949 边界积分与多值指向场** — 指向场绕浸入边界**半整数缠绕**使标准 Green 表示不完备；通过"单值部分 + 虚拟域多值调和函数（携带拓扑荷）"补全。发现通用物体引入弹静力学主动向列相**瞬间流体速度对数发散**。
- **2612.31225 主动向列相间歇性** — Stokes 极限下单缺陷涡量解析解，推导一/二阶差分速度结构函数，得到**间歇性双分形标度**（两套指数，区别于经典湍流单标度）。

### 🔥 量子计算 CFD

- **2612.29527 Quantum Legendre Readout** — 仅用问题**先验正则性**（$k$ 阶导数有界变差）重构解，规避振幅编码的指数采样开销。查询复杂度 2-范数下 $\tilde{O}(\varepsilon^{-1-3/(2k+1)})$，**$\varepsilon$ 指数与维度 $d$ 无关**（此前最好结果随 $d$ 线性增长）。在壁湍流 DNS（channel/Couette/duct，$Re_\tau \le 5186$）上读取平均速度，比已发表最佳方法**少 130×（$\varepsilon=10^{-3}$）至 4100×（$10^{-4}$）**次查询。

---

## 可行性分析

🥢 **可行性分析：arXiv 流体论文每日自动检索与知识库入库**

### 控制方程
本任务为文献检索与知识提取流水线，不涉及 PDE 求解。核心"控制方程"是检索算子：
$$\mathcal{R}(t) = \bigcup_{c \in C} \mathrm{Papers}\Big(c, [t - 24\text{h}, t]\Big), \quad C = \{\texttt{physics.flu-dyn}, \texttt{math-ph}, \texttt{physics.comp-ph}, \texttt{physics.ao-ph}, \texttt{cs.CE}\}$$

### 数值方法
- **检索离散化**：批次级（arXiv `<h3>` 日期段切分），非连续时间窗——已验证连续 24h 窗口会漏掉最新批次
- **求解器**：arXiv HTML 列表页 + 单篇 abs 页（比 API 稳定）；API 作补充
- **稳定性**：需处理 429 限流（并发 2–4 + 退避）；直接 curl 被网络层拦截

### 计算成本
- **网格需求**：无（文本处理）
- **时间步长**：每日单次
- **并行性**：高——摘要抓取与笔记生成可完全并行（本轮 4 个 subagent × 4 篇并行写入）

### 推荐结论
✅ **推荐实现** — 本轮验证了完整流水线：16 篇零重复全入库，且 12-21 为真实新批次，无空窗。
⚠️ **但需修正分类**：任务中的 `cs.FL` 应改为 `math-ph`/`cs.CE`，否则每轮浪费一次检索并需人工剔除 6+ 篇无关论文。

---

## 后续建议

1. **修正任务分类**：将 `cs.FL` 替换为 `math-ph` + `physics.comp-ph`（流体数值方法与计算物理的高产分类）。
2. **扩展关键词**：加入 `DSMC`、`gas-kinetic`、`ALE`、`EnKF`、`Knudsen`（已在 config 中但需在任务描述中同步）。
3. **MOC 更新**：`00-MOC` 中补充本轮新增 wikilink 目标（Stokes 漂移、良平衡格式、总体平衡模型、量子 Legendre 读出等），便于后续检索串联。
4. **考虑 PDF 全文抽取**：本轮仅用摘要；对 2612.30550（34 页）、2612.29885（39 页）这类含大量公式的论文，后续可做 PDF 深度提炼。

---

*报告生成：菜心 (caixin) · 2026-12-21 14:16 UTC · 共 16 篇新笔记*
