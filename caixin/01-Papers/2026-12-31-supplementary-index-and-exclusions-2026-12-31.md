---
type: index
created: 2026-12-31
updated: 2026-12-31
tags: [index, daily-search, arxiv, fluid, category-mismatch, cs-FL, formal-languages, exclusions]
status: processed
domain: fluid
agent: caixin
source: https://export.arxiv.org/api/query
---

# 补充索引与排除说明 - 2026-12-31 arXiv 批次

> 本条目记录 2026-12-31 arXiv 批次中**未单独建完整笔记**的论文及排除理由，供检索追溯。

---

## ⚠️ 重要发现：分类歧义 —— `cs.FL` ≠ 流体力学

`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 包含 **`cs.FL`**，但 arXiv 的 **`cs.FL` 实际是 *Formal Languages and Automata Theory*（形式语言与自动机理论）**，与流体动力学毫无关系。

| arXiv 分类 | 实际含义 | 与本领域相关性 |
|---|---|---|
| `cs.FL` | Formal Languages and Automata Theory | ❌ 无关 |
| `physics.flu-dyn` | Fluid Dynamics | ✅ 核心 |
| `physics.comp-ph` | Computational Physics | ✅ 高（DSMC、CFD 等） |
| `math-ph` | Mathematical Physics | ✅ 中高 |
| `physics.ao-ph` | Atmospheric and Oceanic Physics | ✅ 中高 |
| `cs.CE` | Computational Engineering | ✅ 中高 |

**建议**：将配置中的 `cs.FL` 替换为 **`cs.CF`（Computational Fluid Dynamics）** 或 `cs.DC`，以避免每日任务持续检索到无关的形式语言论文。

本轮共检出的 20 篇中，有 **6 篇**属于 `cs.FL` 纯形式语言论文（均已排除，未建笔记）。

---

## 排除清单（6 篇 · cs.FL 形式语言，与流体无关）

| arXiv ID | 标题 | 主分类 | 排除理由 |
|---|---|---|---|
| **2612.50829** | Assembly Theory and the Limits of Compression Measures | cs.IT | 组合理论/信息论（Assembly Theory），与流体无关 |
| **2612.50703** | Undecidability of Colorability for Automatic Graphs and Its Consequences for Separability Problems | cs.FL | 自动机可判定性（形式语言理论核心） |
| **2612.50605** | Online two-tape simulation of multitape Turing machines in $\Theta(T\log T/\log\log T)$ time | cs.CC | 多带图灵机模拟的复杂度理论 |
| **2612.50285** | Causal-Switch Quantum Automata and an Exact Parity Law | quant-ph | 量子自动机（cs.FL 交叉分类） |
| **2612.50231** | Computing with Simple Purely Catalytic P Systems with Two Catalysts | cs.FL | P 系统（形式语言/膜计算） |

> 其中 2612.50605 与 2612.50285 均为 cs.FL 的**交叉分类**论文（主分类分别为 cs.CC、quant-ph），进一步说明 `cs.FL` 在本任务中属于**检索噪声来源**。

---

## 本轮收录（15 篇 · 完整笔记）

| arXiv ID | 标题 | 主题 | 笔记文件 |
|---|---|---|---|
| **2612.49712** | Memory-Efficiency Evaluation Framework for GPU-Based CFD Solvers | GPU CFD 内存效率 | `2026-12-31-arXiv-2612.49712-Memory-Efficiency-Framework-GPU-CFD-Solvers.md` |
| **2612.49807** | Discriminator-based inner-layer forcing model for wall turbulence | 壁湍流 NN 施力模型 | `2026-12-31-arXiv-2612.49807-Discriminator-Inner-Layer-Forcing-Wall-Turbulence.md` |
| **2612.50353** | Spatio-temporal energy spectra of drops in turbulence | 液滴-湍流空时谱 | `2026-12-31-arXiv-2612.50353-Spatio-temporal-energy-spectra-drops-in-turbulence.md` |
| **2612.50555** | Efficient DSMC simulation of weakly ionized hypersonic air flow | DSMC + 合成方程 | `2026-12-31-arXiv-2612.50555-Efficient-DSMC-Weakly-Ionized-Hypersonic-Air.md` |
| **2612.50752** | Stages and features of the transient rise of a single bubble in a viscoelastic liquid | 黏弹性气泡上升 | `2026-12-31-arXiv-2612.50752-Bubble-Rise-Transient-Viscoelastic-Liquid.md` |
| **2612.50081** | Scale-to-scale alignment of vorticity and strain rate in turbulence of dilute polymer solutions | 聚合物湍流涡拉伸 | `2026-12-31-arXiv-2612.50081-Scale-to-scale-alignment-vorticity-strain-polymer-turbulence.md` |
| **2612.50381** | A closed-form solution for the maximum spreading of an impacting drop | 撞击铺展闭式解 | `2026-12-31-arXiv-2612.50381-Closed-form-maximum-spreading-impacting-drop.md` |
| **2612.49637** | PINN for Temperature Estimation of Liquid Cooled Multi-Chip Packages | PINN 代理模型 | `2026-12-31-arXiv-2612.49637-PINN-Temperature-Estimation-Liquid-Cooled-MCP.md` |
| **2612.50451** | Optical locking of a sheared dielectric spheroid (SNIC threshold) | 颗粒取向 + 光学锁定 | `2026-12-31-arXiv-2612.50451-Optical-Locking-Sheared-Dielectric-Spheroid-SNIC.md` |
| **2612.49775** | Nonequilibrium Maxwell-demon NEMD formalism for transport | MD 热导率双路径 | `2026-12-31-arXiv-2612.49775-Maxwell-Demon-NEMD-Thermal-Conductivity.md` |
| **2612.50093** | Direct observation of nonlinear hydrodynamic electron flow in graphene | 电子流体非线性 | `2026-12-31-arXiv-2612.50093-Nonlinear-Hydrodynamic-Electron-Flow-Graphene.md` |
| **2612.50387** | Transitions from high to low transport and spontaneous imbalance in interchange-driven Alfvénic turbulence | MHD 湍流转变 | `2026-12-31-arXiv-2612.50387-Alfvenic-Turbulence-Transport-Transition-Imbalance.md` |
| **2612.50268** | A Maxwell-Like Hydrodynamic Description of Rotation-Velocity Patterns in Spiral Galaxies | 星系旋转曲线唯象模型 | `2026-12-31-arXiv-2612.50268-Maxwell-Hydrodynamics-Spiral-Galaxy-Rotation.md` |
| **2612.51074** | Dry or Wet? Water Film Effect on a Skipping Stone | 自由表面撞击 + 等价性检验 | `2026-12-31-arXiv-2612.51074-Dry-or-Wet-Skipping-Stone-Water-Film.md` |
| **2612.49576** | Symmetry-Respecting Hamiltonian of Kelvin Waves | Kelvin 波谱指数悖论 | `2026-12-31-arXiv-2612.49576-Symmetry-Respecting-Hamiltonian-Kelvin-Waves.md` |

本轮共收录 **15 篇完整笔记**（上表 15 行）：14 篇 physics.flu-dyn 及其交叉分类（physics.comp-ph / cond-mat.soft / eess.SY / astro-ph.GA / cond-mat.stat-mech / physics.plasm-ph）+ 1 篇主分类为 cond-mat.other 但交叉 physics.flu-dyn 的 Kelvin 波论文。

---

## 相关工作

- [[daily-search-report-2026-12-31]]
- [[2026-12-31-arXiv-2612.48784-Impact-dynamics-of-particle-suspension-droplets]]
- [[2026-12-31-arXiv-2612.48146-Making-Fluids-Odd]]
- [[2026-12-31-arXiv-2612.48785-A-unified-theory-of-modal-analysis-in-fluid-flows]]
