---
type: index
created: 2027-01-02
updated: 2027-01-02
tags: [index, daily-search, arxiv, fluid, category-mismatch, cs-FL, formal-languages, exclusions]
status: processed
domain: fluid
agent: caixin
source: https://arxiv.org/list/cs.FL/new
---

# 补充索引与排除说明 - 2027-01-02 arXiv 批次（2027-01-01 列表）

> 本条目记录 2027-01-01 arXiv 批次中**未单独建完整笔记**的论文及排除理由，供检索追溯。

---

## ⚠️ `cs.FL` 误标确认（第 7 轮）

`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 包含 **`cs.FL`**，但 arXiv 的 **`cs.FL` 实际是 *Formal Languages and Automata Theory*（形式语言与自动机理论）**。

| arXiv 分类 | 实际含义 | 与本领域相关性 |
|---|---|---|
| `cs.FL` | Formal Languages and Automata Theory | ❌ 无关 |
| `physics.flu-dyn` | Fluid Dynamics | ✅ 核心 |
| `physics.comp-ph` | Computational Physics | ✅ 高 |
| `math.NA` | Numerical Analysis | ✅ 高（本轮验证：36 篇命中 4 篇高价值） |
| `math-ph` | Mathematical Physics | ✅ 中高 |
| `physics.ao-ph` | Atmospheric and Oceanic Physics | ✅ 中高 |
| `cs.CE` | Computational Engineering | ✅ 高（GeoSWE） |
| `cs.DC` | Distributed/Parallel Computing | ✅ 建议新增 |

**建议（第 7 次提出）**：从 `caixin.search.arxiv_categories` 中**移除 `cs.FL`**，并考虑加入 `cs.CE` 与 `cs.DC`。

---

## 排除清单（7 篇 · cs.FL 形式语言，与流体无关）

| arXiv ID | 标题 | 主分类 | 排除理由 |
|---|---|---|---|
| **2612.50231** | Computing with Simple Purely Catalytic P Systems with Two Catalysts | cs.FL | P 系统（形式语言 / 膜计算） |
| **2612.50285** | Causal-Switch Quantum Automata and an Exact Parity Law | quant-ph | 量子自动机（cs.FL 交叉分类） |
| **2612.50605** | Online two-tape simulation of multitape Turing machines in $\Theta(T\log T/\log\log T)$ time | cs.CC | 多带图灵机模拟的复杂度理论 |
| **2612.50703** | Undecidability of Colorability for Automatic Graphs and Its Consequences for Separability Problems | cs.FL | 自动机可判定性 |
| **2612.50829** | Assembly Theory and the Limits of Compression Measures | cs.IT | 组合理论 / 信息论 |
| **2612.50268** | A Maxwell-Like Hydrodynamic Description of Rotation-Velocity Patterns in Spiral Galaxies | astro-ph.GA | ⚠️ **已收录**（见 12-31 批次），非排除 |
| **2612.51074** | Dry or Wet? A Model Study of the Effect of a Water Film on a Skipping Stone | math.DS | ⚠️ **已收录**（见 12-31 批次），非排除 |

> 注：最后两行为交叉引用说明，非排除项 —— 本批次与 2026-12-31 运行重叠，这两篇已在 12-31 收录。

---

## 本批次其它未收录论文（去重后仍排除）

| arXiv ID | 标题 | 主分类 | 排除理由 |
|---|---|---|---|
| **2612.50891** | Hamiltonian-Informed Neural Network Reconstruction of Spectral Functions in the Impurity Hubbard Model | cond-mat.str-el | 强关联电子（Hubbard 模型），非流体 |
| **2612.50715** | No Training Required: MTS with Field-blind Universal MLIPs for AIMD of Electrified Interfaces | cond-mat.mtrl-sci | 第一性原理 MD / 电极界面，非流体动力学方法学 |
| **2612.49566** | Calphad model optimization, UQ, and experimental design from analytical Jansson derivatives | cond-mat.mtrl-sci | 相图热力学 / 材料，不是流体 |
| **2612.49862** | A New Framework for Derivative Structure Enumeration via Translation Quotient Structures | physics.comp-ph | 晶体结构枚举（材料），非流体 |
| **2612.50927** | A universal model for quasiparticle electronic structure | cond-mat.mtrl-sci | 电子结构（GW 代理），非流体 |
| **2612.49683** | Core and Virtual Natural Orbital Truncation of Dynamical Self-Energy in Self-Consistent GF2 | physics.chem-ph | 量子化学（GF2 自能截断），非流体 |
| **2612.50721** | Interlayer coupling controls angular spectral reconstruction in twisted graphene | cond-mat.mes-hall | 石墨烯能带，非流体 |
| **2612.50747** | Three-dimensional hydroelectromechanical modelling and shape optimisation of submerged piezoelectric wave energy converters | physics.comp-ph | ⚠️ **边缘案例**：含流体-结构耦合与波能转换，但主要是压电弹性体建模，流体数值方法成分很低 → 归入「软物质/结构」而非 CFD 方法学 |
| **2612.51088** | A ridge basis for inverse MHD equilibrium calculations with sharp plasma boundaries | physics.plasm-ph | 磁流体平衡反演（等离子体），非流体动力学数值方法 |
| **2612.50268** | A Maxwell-Like Hydrodynamic Description of Rotation-Velocity Patterns in Spiral Galaxies | astro-ph.GA | ⚠️ 已在 12-31 收录 |

### 其它分类的未收录论文（`math.NA` 批次 36 篇中其余）

| arXiv ID | 标题 | 排除理由 |
|---|---|---|
| 2612.49332 | ESPRIT is optimal for super-resolution | 信号处理超分辨率，非 PDE |
| 2612.49364 | Computing Geodesics on a Triaxial Ellipsoid | 黎曼几何，非流体 |
| 2612.49379 | Neural Measure Spaces for Bayesian Inverse Problems | 统计推断（相关但非流体方法学） |
| 2612.49462 | Linear-Span Toeplitz-Solving Algorithms | 线性代数（Toeplitz 求解），非流体 |
| 2612.49541 | A topological derivative approach to a 3D inverse acoustic obstacle scattering | 声散射逆问题（边缘：含 Helmholtz 但属反演问题） |
| 2612.49607 | Two-Sided Bounds on Minimal Lifted Backward Errors and Lanczos Ghost Clusters | Lanczos 后向误差（线性代数） |
| 2612.49630 | Sharp convergence estimate for successive subspace correction | 变分不等式多重网格（边缘） |
| 2612.49632 | Uniform-in-Time Weak Error Estimates of Galerkin Tamed Euler for SPDEs | 随机 SPDE |
| 2612.49643 | Turbo post-processing of continuous Galerkin solutions for ODEs | ODE 后处理 |
| 2612.49661 | Improved Sum-of-Exponentials for time-fractional integro-differential equations | 时间分数阶方程 |
| 2612.49699 | Fourier-Based PINN-FNO for Fractional Advection-Diffusion | ⚠️ **边缘：分数阶对流扩散 + PINN/FNO**，与流体相关但属 ML 代理模型 → 若关注 ML-for-CFD 可补收录 |
| 2612.49717 | Error estimate of symmetric exponential wave integrator for gKdV | KdV 方程（边缘：属流体 PDE 但偏符号分析） |
| 2612.49750 | A posteriori error estimates for FDM approximations of Stokes | ✅ **已收录** |
| 2612.49839 | Inverse monotonicity of Crouzeix–Raviart method | ✅ **已收录** |
| 2612.49842 | A Posteriori Gradient Error Control for Fourier and Neural Galerkin of fractional H-J | 分数阶 H-J |
| 2612.49859 | Optimal Auxiliary Space Preconditioners for Morley Discretizations | 四阶弹性问题（边缘：连续介质力学但非流体） |
| 2612.49967 | Generalized Finite-Element Formulation of Steady-State Power Flow | 电力系统 |
| 2612.49983 | OI-GMRES: neural networks for nonsymmetric PDEs | ✅ **已收录** |
| 2612.50038 | Overcoming Stiffness Barriers in Neural ODE Training | 神经 ODE |
| 2612.50061 | Nonlinear Davidson with Chebyshev Correction for Maxwell Eigenproblems | 光子晶体（边缘：Maxwell 方程但为频带结构） |
| 2612.50267 | Deterministic Kernel-Energy-Adapted Sampling for Wavelet Subspaces | 采样理论 |
| 2612.50503 | Locally fitted linearized implicit scheme for chemotaxis | 化学趋化模型（边缘：属反应输运 PDE） |
| 2612.50773 | A new pivoting algorithm for submatrix selection | 线性代数 |
| 2612.50886 | Mean field error estimates for RBM with singular Biot–Savart | ✅ **已收录** |
| 2612.50911 | Error bounds for kernel interpolation in delay coordinates | 动力系统 |
| 2612.51102 | Deductive Numerics: Mathematical Reasoning as a Computational Resource | 通用数值方法论（哲学性） |
| 2612.51109 | Parallel INTERNODES for non-conforming coupling | ✅ **已收录** |
| 2612.49168 | Continuum limit of Timoshenko beam networks | 随机图上的梁网络（边缘：连续介质但非流体） |
| 2612.49498 | Two-level integral-equation preconditioning for trapping obstacles | 声/电磁散射预条件（边缘：含长程多散射，方法学可迁移） |
| 2612.50158 | Divide-and-conquer for learning convolution kernels in operators | 算子学习 |

---

## 本轮收录（17 篇 · 完整笔记）

见 [[daily-search-report-2027-01-02]] 的「论文清单速查」表。

---

## 相关工作

- [[daily-search-report-2027-01-02]]
- [[2026-12-31-supplementary-index-and-exclusions-2026-12-31]] — 上一轮排除索引
- [[2026-12-31-batch2]] — 上一轮报告
