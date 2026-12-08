---
type: report
created: 2026-12-08
updated: 2026-12-08
tags: [report, daily-search, arxiv, fluid, CFD, turbulence, LBM, DG, ROM, PINN, multiphase, combustion, NS-regularity, water-waves]
status: processed
domain: fluid
agent: caixin
---

# 每日论文搜索报告 - 2026-12-08

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-08 14:18 UTC |
| **搜索范围** | arXiv 公告页 + API：`physics.flu-dyn`、`cs.FL`、`physics.ao-ph`、`math-ph`、`physics.comp-ph`、`math.NA`、`math.AP`、`cs.CE`、`cond-mat.soft`、`stat.AP` |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence + DSMC, gas-kinetic, ALE, EnKF, Knudsen |
| **公告批次** | **Tuesday, 8 December 2026**（10 个分类的 new + cross，合计 **400** 个唯一候选 ID） |
| **入库论文** | **63 篇** |
| **相关性排除** | 337 篇（形式语言理论 `cs.FL`/`cs.CC`、代数数论、统计物理、软物质非流体、核/等离子体/天体化学等） |
| **报告索引** | [[2026-12-08-daily-search-report]] |

---

## 流程说明（沿用已固化的「公告页优先、API 补充」策略）

```
1. 抓取 /list/<cat>/new 公告页 → 提取每个分类的 new + cross 全部 arXiv ID
2. 用 API 的 id_list 批量拉取权威元数据（标题/摘要/作者/分类/提交时间/备注）
3. 流体相关性打分过滤 → 人工复核标题 → 剔除非流体项
4. 跑 dedup.py 与知识库已入库的 1736 个 ID 比对
5. 抓取 arXiv HTML 全文，抽取章节、关键公式、定量结论，生成结构化笔记
6. 运行 .scripts/git-sync.sh 同步到 GitHub
```

> 本轮 API 的 `sortBy=submittedDate` 排序结果与公告批次一致（最新条目 `2612.11553`，`2026-12-07T17:35:39Z`），未出现此前多轮记录的「API 落后于公告批次」问题。仍按公告页优先流程执行以确保不漏收。

---
## 分类分布

| 分类 | 论文数 |
|------|--------|
| `physics.flu-dyn` | 39 |
| `math.AP` | 21 |
| `math.NA` | 9 |
| `physics.comp-ph` | 6 |
| `cond-mat.soft` | 4 |
| `math.DS` | 3 |
| `math-ph` | 3 |
| `physics.app-ph` | 2 |
| `cs.LG` | 2 |
| `math.GM` | 1 |
| `math.OC` | 1 |
| `physics.ao-ph` | 1 |

**合计 63 篇**（按首要分类：`math.AP` 21、`physics.flu-dyn` 13、`math.NA` 7、`cond-mat.soft` 4、`physics.comp-ph` 3、`math-ph` 3、`math.DS` 2、`cs.LG` 2，其余各 1）

---
## 今日重点（按主题）

### LBM / 格子玻尔兹曼（3 篇）

- **Curvilinear Lattice Boltzmann Method on Uniform and Wall-Clustered Grids for Transitional Flows**  
  <sub>Maher Sawaf, Jonas Latt, Nikolaus A. Adams et al. · arXiv:2612.10877 · physics.flu-dyn</sub>  
  把精确流式（无插值）的度量高斯曲线坐标 LBM 推广到光滑壁面聚集网格，并提出两速率混合应力修正 + 冻结基底特征值分析，给出壁面聚集与体松弛时间必须联合选取的稳定性准则。  
  笔记：[[2026-12-08-arXiv-2612.10877-Curvilinear-Lattice-Boltzmann-Method-on-Uniform-and-Wall]]

- **Spectral limitations of stiff Darcy forcing in TRT lattice Boltzmann methods and a constructive pressure-consistent remedy**  
  <sub>Soufiene Bettaibi · arXiv:2612.11195 · physics.comp-ph</sub>  
  证明标准压力平衡与精确 Darcy 迁移率在同类修正下与均匀几何阻尼刚性模态互斥，并给出用精确指数弛豫 + 压力相容平衡（$\eta=c_s^2 2\tanh(z/2)/z$）的构造性补救，精确恢复 Darcy 迁移率并同时阻尼两个刚性分支。  
  笔记：[[2026-12-08-arXiv-2612.11195-Spectral-limitations-of-stiff-Darcy-forcing-in-TRT]]

- **A multispecies lattice Boltzmann framework towards plasma-like systems**  
  <sub>Shiladitya Patnaik, Alex Skillen, Alessandro De Rosis · arXiv:2612.11266 · physics.comp-ph</sub>  
  提出面向等离子体类系统的多组分格子玻尔兹曼框架，把 LBM 从单一流体推广到多组分、多速度分布的耦合描述。  
  笔记：[[2026-12-08-arXiv-2612.11266-A-multispecies-lattice-Boltzmann-framework-towards-plasma]]

### 高阶有限元与 DG（守恒结构）（5 篇）

- **A pressure-equilibrium-preserving discontinuous Galerkin method with conservative total-energy transport for transcritical real-fluid flows**  
  <sub>Bonan Xu, Chihyung Wen · arXiv:2612.09917 · physics.flu-dyn</sub>  
  扩展 Klein 有限体积定理，证明共享有限一致两点面通量且从守恒量恢复节点压力的局部守恒节点 DG 格式（任意多项式阶）无法精确保持压力平衡；并通过独立推进压力与总能量放松该约束，构造保压力平衡的 DG 谱元格式。  
  笔记：[[2026-12-08-arXiv-2612.09917-A-pressure-equilibrium-preserving-discontinuous-Galerkin]]

- **A comparison of four variants of staggered semi-implicit CG-DG schemes for incompressible and weakly compressible flows**  
  <sub>Michael Dumbser · arXiv:2612.09711 · math.NA</sub>  
  在统一代码框架下系统比较四种交错半隐式 CG-DG 格式（V1~V4，任意空间阶、非结构三角网格），证明它们都给出离散无散速度与渐近保持（AP）性质，并厘清了哪些变体的对流算子真正守恒动能。  
  笔记：[[2026-12-08-arXiv-2612.09711-A-comparison-of-four-variants-of-staggered-semi-implicit]]

- **Optimization-based invariant preservation in high-order discontinuous Galerkin discretizations for the generalized Korteweg-de Vries equation**  
  <sub>Rui Fang, Yulong Xing · arXiv:2612.09886 · math.NA</sub>  
  为隐-显式局部 DG（LDG）离散的广义 Korteweg-de Vries 方程设计基于优化的不变量修正，通过拉格朗日乘子把质量、能量与哈密顿量守恒作为约束嵌入最小化问题。  
  笔记：[[2026-12-08-arXiv-2612.09886-Optimization-based-invariant-preservation-in-high-order]]

- **A polynomial-corrected shifted boundary method for fully nonlinear wave-structure interaction simulations on non-conformal spectral elements**  
  <sub>Jens Visbech, Allan P. Engsig-Karup, Harry B. Bingham et al. · arXiv:2612.08743 · math.NA</sub>  
  提出用于全非线性势流波浪-结构相互作用模拟的高阶非贴合（unfitted）计算框架：在无重网格的笛卡尔背景网格上用多项式修正的移位边界近似处理自由面、海床与任意运动的全/部分浸没结构。  
  笔记：[[2026-12-08-arXiv-2612.08743-A-polynomial-corrected-shifted-boundary-method-for-fully]]

- **Contributions to Numerical Treatment of Thermodynamic Admissibility in Data-Driven Computational Mechanics**  
  <sub>Roberto F. Ausas, Ramon Codina, Pedro B. Bazon et al. · arXiv:2612.11538 · math.NA</sub>  
  针对数据驱动计算力学中恢复的状态可能违反基本物理约束的问题，提出用 Lagrange 乘子把可容许性条件作为逐点不等式约束施加的数值策略。  
  笔记：[[2026-12-08-arXiv-2612.11538-Contributions-to-Numerical-Treatment-of-Thermodynamic]]

### 湍流建模与机器学习（7 篇）

- **An elliptic-blending Reynolds-stress model with a regular wall-vanishing scale variable**  
  <sub>Zifei Yin · arXiv:2612.09393 · physics.flu-dyn</sub>  
  针对椭圆混合雷诺应力模型输运 $\varepsilon$ 在壁面必须非零（耦合 TKE、近壁刚度与二次缓冲层源项）的问题，提出以正则尺度变量 $\omega_0$ 取代 $\varepsilon$ 的正则化闭合 $\omega_0$-EBRSM，使所有湍流变量在固壁严格为零。  
  笔记：[[2026-12-08-arXiv-2612.09393-An-elliptic-blending-Reynolds-stress-model-with-a-regular]]

- **Improving an Explicit Algebraic Reynolds Stress Model (EARSM)Using Physics Informed Neural Network (PINN) and Neural Network (NN)**  
  <sub>Lars Davidson · arXiv:2612.09591 · physics.flu-dyn</sub>  
  把 PINN/NN 增强的 $k$-$\omega$ 模型与神经网络耦合进显式代数雷诺应力模型（EARSM），形成 EARSM-PINN-NN，在高摩擦雷诺数通道流与平板边界层上显著优于 Low-Re EARSM。  
  笔记：[[2026-12-08-arXiv-2612.09591-Improving-an-Explicit-Algebraic-Reynolds-Stress-Model]]

- **Kolmogorov-Arnold networks for RANS turbulence modeling: A posteriori training for closed-form corrections**  
  <sub>Kherlen Jigjid, Nguyen Anh Khoa Doan, Richard P. Dwight · arXiv:2612.10832 · cs.LG</sub>  
  提出把 Kolmogorov-Arnold 网络（KAN）的后验（a posteriori）伴随训练与压缩、符号提取相结合，从 RANS 模型中发现**闭式**的湍流修正项。  
  笔记：[[2026-12-08-arXiv-2612.10832-Kolmogorov-Arnold-networks-for-RANS-turbulence-modeling-A]]

- **Accelerating adjoint-based sensitivity analysis of chaotic flows through a hybrid stabilized march approach**  
  <sub>Pranshul Thakur, Siva Nadarajah · arXiv:2612.08344 · math.DS</sub>  
  把稳定化推进法（stabilized march）与非侵入最小二乘阴影法（NILSS）混合，在保证混沌流敏感度精度的同时显著降低最小二乘求解的 KKT 系统规模。  
  笔记：[[2026-12-08-arXiv-2612.08344-Accelerating-adjoint-based-sensitivity-analysis-of]]

- **Geometry-Conditioned Anchored-Branched Transformers for Multi-Field Pipe-Flow Surrogate Modeling**  
  <sub>Yi Zhang, Fuzhao Ou, Dan Xiang et al. · arXiv:2612.09377 · cs.LG</sub>  
  开发管道流适配的 Anchored-Branched Universal Physics Transformer（AB-UPT）工作流，把工业 CFD 归档（SOLIDWORKS 结果）转换为边界点云与遮罩的表面-体积标签，进行多场代理建模。  
  笔记：[[2026-12-08-arXiv-2612.09377-Geometry-Conditioned-Anchored-Branched-Transformers-for]]

- **SuspensionNet: Inferring Hidden Concentration and Stress Fields with Physics-Informed Neural Networks**  
  <sub>Z. Leonardo Liu, Michael K. Davis, Hugo A. Castillo Sánchez et al. · arXiv:2612.08616 · math-ph</sub>  
  提出物理信息神经网络框架 SuspensionNet，从稀疏的速度观测反推悬浮液流动中不可见的浓度场与本构应力场，以血液流动为应用。  
  笔记：[[2026-12-08-arXiv-2612.08616-SuspensionNet-Inferring-Hidden-Concentration-and-Stress]]

- **Quantum-inspired symbolic regression of flapping-foil thrust**  
  <sub>Khemraj Shukla, George Em Karniadakis · arXiv:2612.09171 · math-ph</sub>  
  提出「符号回归提候选 + 量子启发进化算法选项 + QUBO 定常数」的三段式框架，从 1776 个跨 11 个实验室的升力与俯仰翼推力数据中发现一个可跨实验室泛化的单常数定律。  
  笔记：[[2026-12-08-arXiv-2612.09171-Quantum-inspired-symbolic-regression-of-flapping-foil]]

### 降阶模型与代理（1 篇）

- **Operator inference reduced order model for two-phase free-surface flows**  
  <sub>Cyrille Allery, Carlos Núñez Fernández, Erwan Liberge · arXiv:2612.10711 · math.NA</sub>  
  为两相 VOF 自由面流构造基于算子推断（Operator Inference）的非侵入式降阶模型，利用密度与粘度对体积分数的仿射性使连续方程在体积分数与速度上为至多三次多项式，从而直接推导出含线性、二次与三次项的耦合降阶结构。  
  笔记：[[2026-12-08-arXiv-2612.10711-Operator-inference-reduced-order-model-for-two-phase-free]]

### NS 正则性与奇异性（14 篇）

- **Where Navier-Stokes singularities live, and a minimal relaxation-time correction that removes them**  
  <sub>Rishabh Mishra · arXiv:2612.08050 · physics.flu-dyn</sub>  
  针对近期宣布的三维 Navier-Stokes 有限时间速度奇异性，从流体的物质尺度出发定位奇异性位置：经典判据蕴含未受迫奇异性会把局部 Weissenberg 数推到无界，且在其最后一个松弛时间内流动达到声速与分子尺度；并推导以 Maxwell 松弛时间为唯一新参数的构成性修正来消除奇异性。  
  笔记：[[2026-12-08-arXiv-2612.08050-Where-Navier-Stokes-singularities-live-and-a-minimal]]

- **Recent AI Constructions of Navier--Stokes Singularities Viewed in the Light of Classical Vortex Dynamics**  
  <sub>Paul K. Newton, John D. Gibbon, Katepalli Sreenivasan · arXiv:2612.09131 · math.DS</sub>  
  在经典涡动力学的背景下解读近期 OpenAI 构造的三维 Navier-Stokes 有限时间奇异行为：从 Burgers 涡经动力学拉伸涡到奇异应变（理想化无限能量流）的演进路径，并指出在全局有限能量流中嵌入奇异动力学的根本困难。  
  笔记：[[2026-12-08-arXiv-2612.09131-Recent-AI-Constructions-of-Navier-Stokes-Singularities]]

- **The Navier-Stokes equations are chaotic**  
  <sub>Matthieu Cadiot · arXiv:2612.09214 · math.AP</sub>  
  提出在抛物型 PDE 中构造不变对象的通用计算机辅助方法（重点是横截连接轨），并据此证明二维 Navier-Stokes 在 Kolmogorov 强迫下存在双曲周期轨与横截同伦连接，从而在经典意义下具有混沌；对每个 $d\ge3$ 证明一族光滑定常强迫的混沌。  
  笔记：[[2026-12-08-arXiv-2612.09214-The-Navier-Stokes-equations-are-chaotic]]

- **Blow-up criteria in anisotropic Lebesgue spaces for the three-dimensional incompressible Navier--Stokes--Landau--Lifshitz system with Dzyaloshinskii--Moriya interaction and $V$-flow**  
  <sub>Hongyu Lu, Jihong Zhao · arXiv:2612.09662 · math.AP</sub>  
  In this paper, we establish three pressure-dependent blow-up criteria for local strong solutions to the three-dimensional incompressible Navier--Stokes--Landau--Lifshitz system with Dzyaloshinskii--Moriya inter  
  笔记：[[2026-12-08-arXiv-2612.09662-Blow-up-criteria-in-anisotropic-Lebesgue-spaces-for-the]]

- **Finite-time blow-up for axisymmetric Euler equations with swirl**  
  <sub>Feng Shao, Dongyi Wei, Zhifei Zhang · arXiv:2612.10322 · math.AP</sub>  
  We consider the (unforced) 3-D incompressible Euler equations on $\mathbb R^3$.  
  笔记：[[2026-12-08-arXiv-2612.10322-Finite-time-blow-up-for-axisymmetric-Euler-equations-with]]

- **Non-uniqueness from the rest state for the compressible Navier-Stokes equations with classical viscosity**  
  <sub>Xiangdi Huang, Huitao Zhou · arXiv:2612.10536 · math.AP</sub>  
  We prove non-uniqueness from the homogeneous rest state for the unforced barotropic compressible Navier--Stokes equations with classical viscosity on $\mathbb{T}^d$, $d\ge3$.  
  笔记：[[2026-12-08-arXiv-2612.10536-Non-uniqueness-from-the-rest-state-for-the-compressible]]

- **Nonlinear concentration and optimal affine pressure recovery for a three-dimensional hyperbolic relaxation of Navier-Stokes**  
  <sub>Leyang Wang, Wenlong Lin · arXiv:2612.08108 · math.GM</sub>  
  We study a two-parameter hyperbolic relaxation of the incompressible Navier--Stokes equations on the three-dimensional torus, with $ε/δ$ in a fixed compact positive interval.  
  笔记：[[2026-12-08-arXiv-2612.08108-Nonlinear-concentration-and-optimal-affine-pressure]]

- **On the inviscid limit for incompressible axisymmetric flow in the exterior of a cylinder**  
  <sub>Jitao Liu, Yunxiao Zhao · arXiv:2612.08532 · math.AP</sub>  
  研究圆柱外部三维不可压 Navier-Stokes 方程在轴对称带旋初值与 Navier 滑移边界条件（摩擦系数 $\alpha\ge0$）下的消失黏性极限，证明带旋解在 $\|ru_{0\theta}^\nu\|_{L^\infty}=O(\sqrt\nu)$ 条件下收敛到无旋的轴对称 Euler 弱解。  
  笔记：[[2026-12-08-arXiv-2612.08532-On-the-inviscid-limit-for-incompressible-axisymmetric]]

- **The Stability and Uniqueness of the Power-Law Vortex**  
  <sub>Tim Binz, Matei P. Coiculescu · arXiv:2612.10078 · math.AP</sub>  
  We show stability of the linearization of the two-dimensional Euler equations in self-similar and physical coordinates around the power-law vortex $\barω(x)=β(2-α)|x|^{-α}$, {$β\in\mathbb{R} \ \{0\}$} and $α\in  
  笔记：[[2026-12-08-arXiv-2612.10078-The-Stability-and-Uniqueness-of-the-Power-Law-Vortex]]

- **Exponential stability of three-dimensional compressible nematic flows in bounded domains**  
  <sub>Yao Xiao · arXiv:2612.09465 · math.AP</sub>  
  We study global strong solutions of the compressible nematic liquid crystal equations in a bounded simply connected domain $Ω\subset\mathbb R^3$, with Navier-slip conditions for the velocity $u$ and homogeneous  
  笔记：[[2026-12-08-arXiv-2612.09465-Exponential-stability-of-three-dimensional-compressible]]

- **Stability of the 3D Boussinesq equations with horizontal viscosity and one-directional thermal diffusion**  
  <sub>Tianyuan Yu, Yueyuan Zhong, Ning Zhu · arXiv:2612.10408 · math.AP</sub>  
  For the three-dimensional Boussinesq equations with horizontal viscosity in the whole space, we prove that thermal diffusion in a single horizontal direction suffices for global nonlinear stability of the hydro  
  笔记：[[2026-12-08-arXiv-2612.10408-Stability-of-the-3D-Boussinesq-equations-with-horizontal]]

- **Linear Hadamard ill-posedness of the 3D free-boundary incompressible ideal MHD at a rotating equilibrium**  
  <sub>Chengchun Hao · arXiv:2612.10248 · math.AP</sub>  
  We prove that the linearized free-boundary problem for the incompressible ideal magnetohydrodynamic (MHD) equations is Hadamard ill-posed in three dimensions at the rotating equilibrium $u_0=x^\perp$, $H_0=b x^  
  笔记：[[2026-12-08-arXiv-2612.10248-Linear-Hadamard-ill-posedness-of-the-3D-free-boundary]]

- **Viscous Asymptotic Profiles and Global Dynamics of Piston-Driven Spherical Shocks**  
  <sub>Feimin Huang, Xiaochun Wu, Qian Yuan · arXiv:2612.10397 · math.AP</sub>  
  We study spherical shocks driven by a uniformly expanding, thermally insulated piston in a viscous, heat-conducting ideal gas.  
  笔记：[[2026-12-08-arXiv-2612.10397-Viscous-Asymptotic-Profiles-and-Global-Dynamics-of-Piston]]

- **Stability of viscous shocks in planar non-isentropic radiative magnetohydrodynamics on the half-line with large initial perturbations**  
  <sub>Chenghao Guo, Xin Song · arXiv:2612.09845 · math.AP</sub>  
  We consider the initial-boundary value problem on the half-line for the one-dimensional planar non-isentropic compressible radiative magnetohydrodynamic equations with viscosity and positive temperature-depende  
  笔记：[[2026-12-08-arXiv-2612.09845-Stability-of-viscous-shocks-in-planar-non-isentropic]]

### 波动与水波（7 篇）

- **Acoustic Thresholds and Benjamin--Feir Instability of Compressible Stokes Waves in Deep Water**  
  <sub>Zhibo Hou, Liang Li, Quan Wang · arXiv:2612.08481 · math.AP</sub>  
  We prove that the acoustic cutoff transition for small irrotational Stokes waves in a barotropic fluid of infinite depth persists under short-range changes of the pressure law.  
  笔记：[[2026-12-08-arXiv-2612.08481-Acoustic-Thresholds-and-Benjamin-Feir-Instability-of]]

- **Branches of water waves with variable period on the vortical flow with critical layers**  
  <sub>Vladimir Kozlov, Oleg Motygin · arXiv:2612.09236 · math.AP</sub>  
  We consider water waves in a 2D channel with a general free surface that is allowed to be overhanging.  
  笔记：[[2026-12-08-arXiv-2612.09236-Branches-of-water-waves-with-variable-period-on-the]]

- **Two Growing Modes and Intersecting Spectral Figure Eights in Two-Layer Water Waves**  
  <sub>Zhibo Hou, Liang Li, Quan Wang · arXiv:2612.09336 · math.AP</sub>  
  We consider small periodic Euler waves in two fluid layers, each of constant density and vorticity.  
  笔记：[[2026-12-08-arXiv-2612.09336-Two-Growing-Modes-and-Intersecting-Spectral-Figure-Eights]]

- **Surface and Internal Modulational Instability in Two-Layer Gravity Waves of Infinite Lower Depth**  
  <sub>Huichao Wang, Quan Wang · arXiv:2612.09381 · math.AP</sub>  
  A double internal long-wave speed generates a second modulational instability alongside Benjamin--Feir instability in a two-layer Euler flow with finite upper depth and an affine current in the lower half-plane  
  笔记：[[2026-12-08-arXiv-2612.09381-Surface-and-Internal-Modulational-Instability-in-Two]]

- **Acoustic binding and modulational instability in two-layer Stokes waves**  
  <sub>Huichao Wang, Quan Wang · arXiv:2612.09385 · math.AP</sub>  
  We determine the low-frequency Bloch spectrum of periodic gravity waves in two compressible layers with a free surface and infinite lower depth.  
  笔记：[[2026-12-08-arXiv-2612.09385-Acoustic-binding-and-modulational-instability-in-two]]

- **Equilibrium shapes of travelling ice scallops: a periodic Riemann--Hilbert theory**  
  <sub>Ruo-Qian Wang · arXiv:2612.10278 · physics.flu-dyn</sub>  
  用周期 Riemann-Hilbert 问题把 Stefan 条件与外势流耦合，研究行进冰扇贝的平衡形态如何约束界面融化，并指出附着流模型无法复现观测到的向背风侧陡化的形态。  
  笔记：[[2026-12-08-arXiv-2612.10278-Equilibrium-shapes-of-travelling-ice-scallops-a-periodic]]

- **Energy conservation and wave-decay transfers in an Eulerian-Doppler wave-current model**  
  <sub>Guoqiang Liu, James C. McWilliams, Maryam R. Al Shehhi · arXiv:2612.09523 · physics.flu-dyn</sub>  
  为 Eulerian-Doppler 波流耦合模型建立精确的局地能量守恒律，并确定波衰减所损失的能量实际去向（并非全部本征波能量）。  
  笔记：[[2026-12-08-arXiv-2612.09523-Energy-conservation-and-wave-decay-transfers-in-an]]

### 多相流与界面（8 篇）

- **Torus bubble for three immiscible fluids**  
  <sub>Fabrice Delbary · arXiv:2612.09058 · math-ph</sub>  
  给出仅用三种互不相溶流体即可实现环面（torus）气泡的简洁构型，回应了此前文献中含高亏格气泡的泡团几何都较复杂的观察。  
  笔记：[[2026-12-08-arXiv-2612.09058-Torus-bubble-for-three-immiscible-fluids]]

- **Imbibition-driven ring formation: colloidal droplets on a permeable porous sheet**  
  <sub>Kenta Ishimoto · arXiv:2612.10033 · cond-mat.soft</sub>  
  用薄膜理论 + 二维 Richards 方程建立「胶体液滴渗入可渗透多孔薄片」的耦合模型，证明流动只从接触线附近的窄注入层渗入多孔片，由液滴内的向外流动输运胶体形成接触线附近的环状沉积图案。  
  笔记：[[2026-12-08-arXiv-2612.10033-Imbibition-driven-ring-formation-colloidal-droplets-on-a]]

- **Beyond concentration polarization in ultrafiltration: phase separation, hysteresis, and the limiting flux**  
  <sub>Yoav Tsori · arXiv:2612.11189 · cond-mat.soft</sub>  
  用 Flory-Huggins 自由能 + 平方梯度项研究超滤中的相分离，发现存在「极化态」与「凝聚态」两族稳态，其间由双值点/旋节线界定的通量窗口形成无不可逆性的迟滞环。  
  笔记：[[2026-12-08-arXiv-2612.11189-Beyond-concentration-polarization-in-ultrafiltration]]

- **Interfacial-like instabilities in plane Poiseuille flow of dilute wormlike micelle solutions with a reentrant flow curve**  
  <sub>Richard J. Hommel, Michael D. Graham · arXiv:2612.08278 · physics.flu-dyn</sub>  
  用 CFD 模拟揭示稀蠕虫状胶束溶液平面 Poiseuille 流中存在「界面式」流动不稳定性：剪切应力的空间依赖性允许解在构造曲线的稳定分支间跳变，形成伸长取向与近平衡态交替的非平衡界面。  
  笔记：[[2026-12-08-arXiv-2612.08278-Interfacial-like-instabilities-in-plane-Poiseuille-flow]]

- **Multiphase fluid flows on Riemannian manifolds with boundary**  
  <sub>Daniele Giannetto · arXiv:2612.08396 · math.AP</sub>  
  把多相流作为群胚上测地线的变分几何描述推广到带边界的黎曼流形，给出多相 Euler 方程成立所需的边界条件几何条件。  
  笔记：[[2026-12-08-arXiv-2612.08396-Multiphase-fluid-flows-on-Riemannian-manifolds-with]]

- **Bacterial retention in the small intestine: A numerical study of the interplay of fluid flow, nutrient availability, and surface geometry**  
  <sub>Bibhas Kumar, Saikat Mukherjee · arXiv:2612.09312 · physics.bio-ph</sub>  
  用耦合反应-对流-扩散模型研究小肠中细菌滞留，发现存在最优 Damköhler 数且绒毛/隐窝几何形成近壁扩散主导的生态位可进一步增强滞留。  
  笔记：[[2026-12-08-arXiv-2612.09312-Bacterial-retention-in-the-small-intestine-A-numerical]]

- **Flow-Invariant Programmable Concentration Waveforms via Microfluidic Hydrodynamic Gating for High-Order Molecular Communication**  
  <sub>Eren Akyol, Iman Mokari Bolhassan, Murat Kuscu · arXiv:2612.09918 · cs.ET</sub>  
  实验表征并物理建模基于十字交叉结水动力门控的「流不变」微流控波形发生器，可在保持体流量恒定下独立控制脉冲幅度、持续时间与间隔，实现无误码 8-ary CSK 分子通信。  
  笔记：[[2026-12-08-arXiv-2612.09918-Flow-Invariant-Programmable-Concentration-Waveforms-via]]

- **A matrix-free differentiable framework for soft elastohydrodynamic lubrication**  
  <sub>Jacopo Bilotto, Joaquin Garcia-Suarez, Jean-François Molinari · arXiv:2612.11544 · cond-mat.soft</sub>  
  把弹性学的快速傅里叶变换边界元法与润滑的有限体积实现结合，构建柔体弹性流体润滑（EHL）的矩阵无关可微框架，可在单块 NVIDIA B200 上扩展到 2.68 亿自由度并支持梯度优化与形状优化。  
  笔记：[[2026-12-08-arXiv-2612.11544-A-matrix-free-differentiable-framework-for-soft]]

### 燃烧与爆轰（4 篇）

- **Morphology of Three-Dimensional Wedge and Cone-induced Hydrogen-Air Oblique Detonation Waves**  
  <sub>Suryanarayan Ramachandran, Suo Yang · arXiv:2612.08497 · physics.comp-ph</sub>  
  用 AMReX-Combustion PeleC（自适应网格 + 9 组分 21 反应详细化学）对氢气-空气斜激 detonation wave 在楔形与锥形几何下做三维高分辨率粘性反应 N-S 模拟，建立五区形态框架并量化几何依赖差异。  
  笔记：[[2026-12-08-arXiv-2612.08497-Morphology-of-Three-Dimensional-Wedge-and-Cone-induced]]

- **Speed selection of Chapman-Jouguet and overdriven detonations in fluctuating media**  
  <sub>Prabakaran Rajamanickam, Adam D. Weiss · arXiv:2612.08830 · physics.flu-dyn</sub>  
  发展含弱涨落介质中 CJ 与弱过驱动 detonation 的理论：因 Rayleigh 线在 CJ 点与 Hugoniot 曲线相切，激波面只在二阶过驱动，而其声速点在二阶丢失；建立两个时间尺度与两个尾流区的分层描述。  
  笔记：[[2026-12-08-arXiv-2612.08830-Speed-selection-of-Chapman-Jouguet-and-overdriven]]

- **Impulse response of a laminar conical flame with fully developed inflo**  
  <sub>Akhil Aravind, Saptarshi Basu · arXiv:2612.08950 · physics.app-ph</sub>  
  测量层流预混甲烷-空气锥形火焰在单/双频声激励下的冲激响应，证明基于 Poiseuille 速度剖面的运动学模型在 $\mathrm{St}\approx1.5$ 以下有效（塞流对流模型在所有频率失效），并用带物理约束的时滞微分方程拟合双频响应。  
  笔记：[[2026-12-08-arXiv-2612.08950-Impulse-response-of-a-laminar-conical-flame-with-fully]]

- **Structure-preserving approximations of a combustion model with finite-time blow-up**  
  <sub>Mario Pezzella, Yusuf Olatunji Tijani · arXiv:2612.08714 · math.NA</sub>  
  为带有限时间爆炸的 Frank-Kamenetskii 热 ignition 模型构造两个保结构数值格式：Strang 分裂格式与紧致非标准有限差分格式。  
  笔记：[[2026-12-08-arXiv-2612.08714-Structure-preserving-approximations-of-a-combustion-model]]

### 动理学与多相输运（4 篇）

- **Decay of pressure fluctuations in the hard sphere collision integral**  
  <sub>Rafail V. Abramov · arXiv:2612.11553 · cond-mat.stat-mech</sub>  
  研究非独立同分布硬球体系中压力矩围绕共同均值涨落的衰减：发现小压力涨落以线性速率被阻尼，且该速率与涨落幅度无关，等于常规 Boltzmann 碰撞积分应力阻尼率的 5/6。  
  笔记：[[2026-12-08-arXiv-2612.11553-Decay-of-pressure-fluctuations-in-the-hard-sphere]]

- **Effects of Solid-Solid Collisions on Alumina Particle Dispersion in High-Altitude Solid Rocket Motor Exhaust Plumes**  
  <sub>Jongwoo Kim, Dohyung Lee, Eunji Jun · arXiv:2612.08057 · physics.flu-dyn</sub>  
  在高海拔固体火箭发动机尾羽流中，用 DSMC 框架量化固体-固体碰撞对氧化铝颗粒弥散的影响：相同固体颗粒入口条件下，弥散角从 $19.4^\circ$ 增至 $48.7^\circ$。  
  笔记：[[2026-12-08-arXiv-2612.08057-Effects-of-Solid-Solid-Collisions-on-Alumina-Particle]]

- **Mean-Field Error Bounds for Random Batch Particle Systems with Mollified Coulomb-Type Forces**  
  <sub>Jingyuan Hu, Yueying Yang, Li Chen et al. · arXiv:2612.09293 · math.AP</sub>  
  为随机批次粒子系统中用 Mollified Coulomb 型力耦合的布朗粒子系统，给出与平均场极限比较的最大轨迹误差的概率型误差界。  
  笔记：[[2026-12-08-arXiv-2612.09293-Mean-Field-Error-Bounds-for-Random-Batch-Particle-Systems]]

- **Vanishing viscosity rates via the nonlinear adjoint method**  
  <sub>Ortenilton Filho, Edgard A. Pimentel, Ercília Sousa · arXiv:2612.09142 · math.AP</sub>  
  把非线性伴随方法推广到由非对称稳定核（阶数 $2s\in(1,2)$）驱动的 Hamilton-Jacobi 方程的非局部消失黏性格式，并给出 Lebesgue 空间中最优收敛率。  
  笔记：[[2026-12-08-arXiv-2612.09142-Vanishing-viscosity-rates-via-the-nonlinear-adjoint]]

### 实验与其它（7 篇）

- **Intermittency of turbulent inflow persists in short-lived wind turbine load extremes**  
  <sub>J. Friedrich, J. Lengyel, A. Syed et al. · arXiv:2612.08391 · physics.ao-ph</sub>  
  证明强间歇性湍流来流会系统性抬高 10 MW 风机的载荷极值，而其事件尺寸分布可用「湍流强度高约 2 个百分点」的 IEC 高一档模型等效复现。  
  笔记：[[2026-12-08-arXiv-2612.08391-Intermittency-of-turbulent-inflow-persists-in-short-lived]]

- **On the bi-stable wake transitions of a rectangular base body**  
  <sub>Chao Xia, Guglielmo Minelli, Yajun Fan et al. · arXiv:2612.08060 · physics.flu-dyn</sub>  
  对高大于宽的方背 Ahmed body 做壁面解析 LES（$Re=2.1\times10^5$），识别出尾迹双稳态切换的触发条件：任何降低底面流动动量的因素（支撑尾迹、静止地面边界层）都促进 P 态，而移动地面的平直流线促进 N 态。  
  笔记：[[2026-12-08-arXiv-2612.08060-On-the-bi-stable-wake-transitions-of-a-rectangular-base]]

- **Explicit Corrections for Finite Viscosity and Ambient Gas to the Lamb and Rayleigh Formulas for the Oscillating-Drop Method**  
  <sub>Suguru Shiratori, Kohei Tanimoto, Yusaku Seimiya et al. · arXiv:2612.08740 · cond-mat.mtrl-sci</sub>  
  给出振荡液滴法测量表面张力与粘度的显式修正公式，纠正真空 Lamb/Rayleigh 公式中「表面粘性边界层降低阻尼」与「环境气体抬高阻尼」两个方向相反的偏差。  
  笔记：[[2026-12-08-arXiv-2612.08740-Explicit-Corrections-for-Finite-Viscosity-and-Ambient-Gas]]

- **Numerical Approximation of Quasilinear Hyperbolic Problems: A Comparison of PINNs and HHT-$α$ Finite Element Methods**  
  <sub>Ram Manohar, S. M. Mallikarjunaiah · arXiv:2612.08037 · math.NA</sub>  
  针对动力应变限制弹性中的拟线性双曲问题，系统比较 HHT-α 时间积分有限元与 PINN 两条路线，并给出各自的收敛阶与网络超参敏感性。  
  笔记：[[2026-12-08-arXiv-2612.08037-Numerical-Approximation-of-Quasilinear-Hyperbolic]]

- **On Pareto and Nash equilibria for Boussinesq fluids governed by multiplicative controls**  
  <sub>E. Fernández-Cara, J. Límaco, D. Menezes et al. · arXiv:2612.08343 · math.AP</sub>  
  把广义 Boussinesq 流体（速度-压力-温度）的最优控制问题推广到乘性控制下的多准则 Pareto 与多人博弈 Nash 拟均衡框架。  
  笔记：[[2026-12-08-arXiv-2612.08343-On-Pareto-and-Nash-equilibria-for-Boussinesq-fluids]]

- **Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems**  
  <sub>Samrendra Roy, Yoon Pyo Lee, Kazuma Kobayashi et al. · arXiv:2612.11456 · cs.AI</sub>  
  展示语言模型智能体在人类监督下修正泵送回路数字孪生的工作流（TWINE），并诚实界定其结论仅在被测试条件下有效。  
  笔记：[[2026-12-08-arXiv-2612.11456-Valid-only-where-tested-language-model-agents-revising-a]]

- **Low Mach number limit for large-data solutions of the rotating compressible Navier--Stokes equations**  
  <sub>Chenxiang Li, Min Li, Yatao Li et al. · arXiv:2612.09324 · math.AP</sub>  
  Fujii and Watanabe \cite[Remark~2.2(2)]{FW} asked whether their global large-data solutions of the three-dimensional compressible Navier--Stokes-Coriolis system converge to the incompressible rotating flow as t  
  笔记：[[2026-12-08-arXiv-2612.09324-Low-Mach-number-limit-for-large-data-solutions-of-the]]

### 其它（流体力学与计算方法）（3 篇）

- **A Subcritical Flow Instability in Planar Extension of Polymer Melts**  
  <sub>Charles T. Drucker, Oceana Alessandro, Joseph D. Peterson · arXiv:2612.08473 · cond-mat.soft</sub>  
  用 Rolie-Poly 模型预测单分散缠结聚合物熔体的平面拉伸流存在次临界不稳定性：小扰动的瞬态放大在快速强拉伸下可触发非线性失稳。  
  笔记：[[2026-12-08-arXiv-2612.08473-A-Subcritical-Flow-Instability-in-Planar-Extension-of]]

- **A New Triple Decomposition Formula for the Viscous Dissipation Rate of Fluid Motion**  
  <sub>Tao Chen, Yanxu Yao · arXiv:2612.11159 · physics.flu-dyn</sub>  
  基于所提出的运动学涡量分解与速度梯度张量的实 Schur 形式，为一般可压缩牛顿流体提出新的粘性耗散率三重分解公式，把涡量分解为刚体转动与自旋/剪切模态。  
  笔记：[[2026-12-08-arXiv-2612.11159-A-New-Triple-Decomposition-Formula-for-the-Viscous]]

- **A hierarchical linearised Riemann solver for the shallow-water-Exner equations**  
  <sub>Annunziato Siviglia · arXiv:2612.11443 · physics.flu-dyn</sub>  
  基于水动力学波速与形态动力学波速的层级关系，构造浅水-Exner 系统的分层线性化 Riemann 求解器，在保证水与泥沙机器精度守恒的同时比最快的 DOT 实现省约 40% 计算时间。  
  笔记：[[2026-12-08-arXiv-2612.11443-A-hierarchical-linearised-Riemann-solver-for-the-shallow]]

---

## 技术观察

### 1. NS 正则性议题继续发酵，但路线已从「证明」转向「物理定位 + 构造性修正」

本轮有 **4 篇**直接回应近期 AI 构造的 NS 奇异性主张：

- [[2026-12-08-daily-search-report]]（`2612.08050`）从**物质尺度**定位奇异性：用 Maxwell 松弛时间 $\tau_M$ 给出唯一新参数的构成性修正（Ladyzhenskaya 型 $\nu(1+\tau_M^2\dot\gamma^2)$），并指出动理学只在 $\mathrm{Wi}<0.47$ 给出可靠展开。
- [[2026-12-08-daily-search-report]]（`2612.09131`）从**经典涡动力学**给出解读，提出「速度与外力被同时设计」的逆问题视角，并给出识别奇异性的三个特征清单。
- [[2026-12-08-daily-search-report]]（`2612.09214`）反方向推进：证明二维 NS（Kolmogorov 强迫，$\nu=0.038$）确实存在双曲周期轨与横截同伦连接，**在经典意义下具有混沌**。
- [[2026-12-08-daily-search-report]]（`2612.09662`）与 [[2026-12-08-daily-search-report]]（`2612.10536`）分别给出各向异性 Lebesgue 空间中的爆破判据与可压 NS 的非唯一性构造。

> **落地启示**：数值实践中若看到「速度无界但动能有限（靠空间收缩维持）」，应优先怀疑数值假象 —— 这是 `2612.09131` 给出的可直接使用的诊断启发。

### 2. LBM 的两个「谱结构」问题被正面攻克

- **刚性 Darcy 拖曳**（`2612.11195`）：证明标准压力平衡 + 精确 Darcy 迁移率在同类修正下**与**均匀几何阻尼刚性模态**互斥**（定理层面），并给出 pressure-consistent 碰撞（$\eta=c_s^2\,2\tanh(z/2)/z$）精确恢复迁移率。Guo 方案在 $z=200$ 突然启动时面通量误差在 $+94\%$ 与 $-88\%$ 间振荡 —— **这不是实现 bug 而是谱结构问题**。
- **曲线坐标 + 壁面聚集**（`2612.10877`）：冻结基底特征值分析显示，壁面聚集幅度 $a$ 与体松弛时间 $\tau_b$ 必须**联合**选取（均匀网格中性点 $\tau_{b,c}=0.74670$、聚集网格 $\tau_{b,c}=0.95362$），且**降低 $\tau_b$ 反而可能更不稳定**。

> **共同启示**：本轮两篇 LBM 论文的共同方法论是「**不要用调参掩盖谱结构问题，先做线性（冻结基底）分析**」。

### 3. 湍流建模的 ML 路线分化为「黑箱」与「符号」两支

- **符号支**（`2612.10832`）：KAN 后验伴随训练 → 模型压缩 → 符号提取，最终得到**11 个系数**的闭式修正（仅用两个流动不变量作输入）。
- **黑箱支**（`2612.09591`）：EARSM-PINN-NN，两个标量输入（$\tau_{tot}$、$\nu_t$），跨 $Re_\tau$ 与几何验证。
- **代理支**（`2612.09377`）：管道流 AB-UPT 多场代理，作者**明确声明这不是 CFD 替代方案**（20 个场中仅 6 个优于组成模型）。

> **共同风险**：三者都面临**训练/推理分布不一致**问题 —— 部署前必须做跨工况扫描，不可只看训练指标。

### 4. 结构保持（守恒 + 平衡 + 无散）成为高阶格式的评价主线

`2612.09917` 把 Klein 定理扩展到节点 DG：**两状态具有平行但不同的等压线切向 ⇒ 排除任意阶局部守恒节点 DG 格式的精确压力平衡**。这是定理层面的「不可能」，必须通过放松「压力由守恒量恢复」来绕过（独立推进压力与总能量）。

`2612.09711` 则在统一代码下比较四种交错 CG-DG 变体，结论清晰：**离散无散 + AP 性质要求在全离散层面推导压力系统**；**动能守恒只有 V2（在周期网格上）真正成立**，V1/V3/V4 需 EMAC 形式才可证稳定。

`2612.09886` 则给出可操作的补救：基于优化的不变量修正，闭式投影**保持空间逼近阶**，且长时积分中能显著减缓波幅衰减。

### 5. 「能量收支审计」成为跨领域可复用的诊断工具

`2612.09523` 为 Eulerian-Doppler 波流模型给出精确局地能量守恒律，指出波衰减损失的能量按 $\sigma-\mathbf{k}\cdot\mathbf{s}$ 分配给未解析运动（而非完整本征能量 $\sigma$）—— 这是一个可直接用来检查数值模型波流能量收支是否自洽的工具，常见错误是把全部 $\sigma$ 都归给未解析运动。

### 6. 理论侧的「不可能性」结论比正面结论更实用

本轮 21 篇 `math.AP` 论文大量给出「若…则…」形式的判据（爆破、稳定性、不存在性）。这类结论的实际价值在于**排除某些数值方案设想**、以及**构造满足假设的算例来检验代码**。

---

## 值得优先跟进的落地清单

| 论文 | 方向 | 优先级 | 一句话理由 |
|------|------|--------|-----------|
| `2612.11195` | LBM / 多孔介质 | 🔴 高 | 刚性 Darcy 区的谱结构问题被彻底厘清，修正方案仅需两处改动，代码已公开 |
| `2612.10877` | LBM / 曲面转捩 | 🔴 高 | 给出 $(a,\tau_b)$ 稳定性图，避免「调 $\tau_b$ 保稳定」的错误直觉 |
| `2612.09917` | DG / 跨临界流 | 🔴 高 | 定理级结论 + 现成方法，对压力振荡问题有根治价值 |
| `2612.09711` | DG / 交错格式 | 🔴 高 | 统一代码下的四变体对比，含动能守恒性的严格结论 |
| `2612.10832` | RANS / 符号修正 | 🟡 中 | 11 系数闭式模型可审计、可嵌入生产 CFD |
| `2612.09523` | 波流耦合 | 🟡 中 | 能量收支审计工具，可移植到 FVCOM 类模型 |
| `2612.11443` | 浅水-Exner | 🟡 中 | 机器精度守恒 + 40% 算时节省，适合长时形态动力学 |
| `2612.09393` | RANS / 近壁闭合 | 🟡 中 | 消除近壁网格敏感性，$\varepsilon$ 壁面非零问题被正则化解决 |
| `2612.09886` | DG / 不变量保持 | 🟡 中 | 「每隔若干步修正一次」是成本-精度现成折衷旋钮 |
| `2612.09171` | 符号回归 | 🟢 中 | 通用定律发现的三段式架构（SR 提候选 / QIEA 选项 / QUBO 定常数）可迁移 |

---

## 收录论文全表

| # | arXiv | 标题 | 主分类 |
|---|-------|------|--------|
| 1 | [2612.08037](https://arxiv.org/abs/2612.08037) | Numerical Approximation of Quasilinear Hyperbolic Problems: A Comparison of PINNs and HHT-$α$ Finite Element Methods | `math.NA` |
| 2 | [2612.08050](https://arxiv.org/abs/2612.08050) | Where Navier-Stokes singularities live, and a minimal relaxation-time correction that removes them | `physics.flu-dyn` |
| 3 | [2612.08057](https://arxiv.org/abs/2612.08057) | Effects of Solid-Solid Collisions on Alumina Particle Dispersion in High-Altitude Solid Rocket Motor Exhaust Plumes | `physics.flu-dyn` |
| 4 | [2612.08060](https://arxiv.org/abs/2612.08060) | On the bi-stable wake transitions of a rectangular base body | `physics.flu-dyn` |
| 5 | [2612.08108](https://arxiv.org/abs/2612.08108) | Nonlinear concentration and optimal affine pressure recovery for a three-dimensional hyperbolic relaxation of Navier-Stokes | `math.GM` |
| 6 | [2612.08278](https://arxiv.org/abs/2612.08278) | Interfacial-like instabilities in plane Poiseuille flow of dilute wormlike micelle solutions with a reentrant flow curve | `physics.flu-dyn` |
| 7 | [2612.08343](https://arxiv.org/abs/2612.08343) | On Pareto and Nash equilibria for Boussinesq fluids governed by multiplicative controls | `math.AP` |
| 8 | [2612.08344](https://arxiv.org/abs/2612.08344) | Accelerating adjoint-based sensitivity analysis of chaotic flows through a hybrid stabilized march approach | `math.DS` |
| 9 | [2612.08391](https://arxiv.org/abs/2612.08391) | Intermittency of turbulent inflow persists in short-lived wind turbine load extremes | `physics.ao-ph` |
| 10 | [2612.08396](https://arxiv.org/abs/2612.08396) | Multiphase fluid flows on Riemannian manifolds with boundary | `math.AP` |
| 11 | [2612.08473](https://arxiv.org/abs/2612.08473) | A Subcritical Flow Instability in Planar Extension of Polymer Melts | `cond-mat.soft` |
| 12 | [2612.08481](https://arxiv.org/abs/2612.08481) | Acoustic Thresholds and Benjamin--Feir Instability of Compressible Stokes Waves in Deep Water | `math.AP` |
| 13 | [2612.08497](https://arxiv.org/abs/2612.08497) | Morphology of Three-Dimensional Wedge and Cone-induced Hydrogen-Air Oblique Detonation Waves | `physics.comp-ph` |
| 14 | [2612.08532](https://arxiv.org/abs/2612.08532) | On the inviscid limit for incompressible axisymmetric flow in the exterior of a cylinder | `math.AP` |
| 15 | [2612.08616](https://arxiv.org/abs/2612.08616) | SuspensionNet: Inferring Hidden Concentration and Stress Fields with Physics-Informed Neural Networks | `math-ph` |
| 16 | [2612.08714](https://arxiv.org/abs/2612.08714) | Structure-preserving approximations of a combustion model with finite-time blow-up | `math.NA` |
| 17 | [2612.08740](https://arxiv.org/abs/2612.08740) | Explicit Corrections for Finite Viscosity and Ambient Gas to the Lamb and Rayleigh Formulas for the Oscillating-Drop Method | `cond-mat.mtrl-sci` |
| 18 | [2612.08743](https://arxiv.org/abs/2612.08743) | A polynomial-corrected shifted boundary method for fully nonlinear wave-structure interaction simulations on non-conformal spectral elements | `math.NA` |
| 19 | [2612.08830](https://arxiv.org/abs/2612.08830) | Speed selection of Chapman-Jouguet and overdriven detonations in fluctuating media | `physics.flu-dyn` |
| 20 | [2612.08950](https://arxiv.org/abs/2612.08950) | Impulse response of a laminar conical flame with fully developed inflo | `physics.app-ph` |
| 21 | [2612.09058](https://arxiv.org/abs/2612.09058) | Torus bubble for three immiscible fluids | `math-ph` |
| 22 | [2612.09131](https://arxiv.org/abs/2612.09131) | Recent AI Constructions of Navier--Stokes Singularities Viewed in the Light of Classical Vortex Dynamics | `math.DS` |
| 23 | [2612.09142](https://arxiv.org/abs/2612.09142) | Vanishing viscosity rates via the nonlinear adjoint method | `math.AP` |
| 24 | [2612.09171](https://arxiv.org/abs/2612.09171) | Quantum-inspired symbolic regression of flapping-foil thrust | `math-ph` |
| 25 | [2612.09214](https://arxiv.org/abs/2612.09214) | The Navier-Stokes equations are chaotic | `math.AP` |
| 26 | [2612.09236](https://arxiv.org/abs/2612.09236) | Branches of water waves with variable period on the vortical flow with critical layers | `math.AP` |
| 27 | [2612.09293](https://arxiv.org/abs/2612.09293) | Mean-Field Error Bounds for Random Batch Particle Systems with Mollified Coulomb-Type Forces | `math.AP` |
| 28 | [2612.09312](https://arxiv.org/abs/2612.09312) | Bacterial retention in the small intestine: A numerical study of the interplay of fluid flow, nutrient availability, and surface geometry | `physics.bio-ph` |
| 29 | [2612.09324](https://arxiv.org/abs/2612.09324) | Low Mach number limit for large-data solutions of the rotating compressible Navier--Stokes equations | `math.AP` |
| 30 | [2612.09336](https://arxiv.org/abs/2612.09336) | Two Growing Modes and Intersecting Spectral Figure Eights in Two-Layer Water Waves | `math.AP` |
| 31 | [2612.09377](https://arxiv.org/abs/2612.09377) | Geometry-Conditioned Anchored-Branched Transformers for Multi-Field Pipe-Flow Surrogate Modeling | `cs.LG` |
| 32 | [2612.09381](https://arxiv.org/abs/2612.09381) | Surface and Internal Modulational Instability in Two-Layer Gravity Waves of Infinite Lower Depth | `math.AP` |
| 33 | [2612.09385](https://arxiv.org/abs/2612.09385) | Acoustic binding and modulational instability in two-layer Stokes waves | `math.AP` |
| 34 | [2612.09393](https://arxiv.org/abs/2612.09393) | An elliptic-blending Reynolds-stress model with a regular wall-vanishing scale variable | `physics.flu-dyn` |
| 35 | [2612.09465](https://arxiv.org/abs/2612.09465) | Exponential stability of three-dimensional compressible nematic flows in bounded domains | `math.AP` |
| 36 | [2612.09523](https://arxiv.org/abs/2612.09523) | Energy conservation and wave-decay transfers in an Eulerian-Doppler wave-current model | `physics.flu-dyn` |
| 37 | [2612.09591](https://arxiv.org/abs/2612.09591) | Improving an Explicit Algebraic Reynolds Stress Model (EARSM)Using Physics Informed Neural Network (PINN) and Neural Network (NN) | `physics.flu-dyn` |
| 38 | [2612.09662](https://arxiv.org/abs/2612.09662) | Blow-up criteria in anisotropic Lebesgue spaces for the three-dimensional incompressible Navier--Stokes--Landau--Lifshitz system with Dzyaloshinskii--Moriya interaction and $V$-flow | `math.AP` |
| 39 | [2612.09711](https://arxiv.org/abs/2612.09711) | A comparison of four variants of staggered semi-implicit CG-DG schemes for incompressible and weakly compressible flows | `math.NA` |
| 40 | [2612.09845](https://arxiv.org/abs/2612.09845) | Stability of viscous shocks in planar non-isentropic radiative magnetohydrodynamics on the half-line with large initial perturbations | `math.AP` |
| 41 | [2612.09886](https://arxiv.org/abs/2612.09886) | Optimization-based invariant preservation in high-order discontinuous Galerkin discretizations for the generalized Korteweg-de Vries equation | `math.NA` |
| 42 | [2612.09917](https://arxiv.org/abs/2612.09917) | A pressure-equilibrium-preserving discontinuous Galerkin method with conservative total-energy transport for transcritical real-fluid flows | `physics.flu-dyn` |
| 43 | [2612.09918](https://arxiv.org/abs/2612.09918) | Flow-Invariant Programmable Concentration Waveforms via Microfluidic Hydrodynamic Gating for High-Order Molecular Communication | `cs.ET` |
| 44 | [2612.10033](https://arxiv.org/abs/2612.10033) | Imbibition-driven ring formation: colloidal droplets on a permeable porous sheet | `cond-mat.soft` |
| 45 | [2612.10078](https://arxiv.org/abs/2612.10078) | The Stability and Uniqueness of the Power-Law Vortex | `math.AP` |
| 46 | [2612.10248](https://arxiv.org/abs/2612.10248) | Linear Hadamard ill-posedness of the 3D free-boundary incompressible ideal MHD at a rotating equilibrium | `math.AP` |
| 47 | [2612.10278](https://arxiv.org/abs/2612.10278) | Equilibrium shapes of travelling ice scallops: a periodic Riemann--Hilbert theory | `physics.flu-dyn` |
| 48 | [2612.10322](https://arxiv.org/abs/2612.10322) | Finite-time blow-up for axisymmetric Euler equations with swirl | `math.AP` |
| 49 | [2612.10397](https://arxiv.org/abs/2612.10397) | Viscous Asymptotic Profiles and Global Dynamics of Piston-Driven Spherical Shocks | `math.AP` |
| 50 | [2612.10408](https://arxiv.org/abs/2612.10408) | Stability of the 3D Boussinesq equations with horizontal viscosity and one-directional thermal diffusion | `math.AP` |
| 51 | [2612.10536](https://arxiv.org/abs/2612.10536) | Non-uniqueness from the rest state for the compressible Navier-Stokes equations with classical viscosity | `math.AP` |
| 52 | [2612.10711](https://arxiv.org/abs/2612.10711) | Operator inference reduced order model for two-phase free-surface flows | `math.NA` |
| 53 | [2612.10832](https://arxiv.org/abs/2612.10832) | Kolmogorov-Arnold networks for RANS turbulence modeling: A posteriori training for closed-form corrections | `cs.LG` |
| 54 | [2612.10877](https://arxiv.org/abs/2612.10877) | Curvilinear Lattice Boltzmann Method on Uniform and Wall-Clustered Grids for Transitional Flows | `physics.flu-dyn` |
| 55 | [2612.11159](https://arxiv.org/abs/2612.11159) | A New Triple Decomposition Formula for the Viscous Dissipation Rate of Fluid Motion | `physics.flu-dyn` |
| 56 | [2612.11189](https://arxiv.org/abs/2612.11189) | Beyond concentration polarization in ultrafiltration: phase separation, hysteresis, and the limiting flux | `cond-mat.soft` |
| 57 | [2612.11195](https://arxiv.org/abs/2612.11195) | Spectral limitations of stiff Darcy forcing in TRT lattice Boltzmann methods and a constructive pressure-consistent remedy | `physics.comp-ph` |
| 58 | [2612.11266](https://arxiv.org/abs/2612.11266) | A multispecies lattice Boltzmann framework towards plasma-like systems | `physics.comp-ph` |
| 59 | [2612.11443](https://arxiv.org/abs/2612.11443) | A hierarchical linearised Riemann solver for the shallow-water-Exner equations | `physics.flu-dyn` |
| 60 | [2612.11456](https://arxiv.org/abs/2612.11456) | Valid only where tested: language-model agents revising a pumped-loop digital twin for energy systems | `cs.AI` |
| 61 | [2612.11538](https://arxiv.org/abs/2612.11538) | Contributions to Numerical Treatment of Thermodynamic Admissibility in Data-Driven Computational Mechanics | `math.NA` |
| 62 | [2612.11544](https://arxiv.org/abs/2612.11544) | A matrix-free differentiable framework for soft elastohydrodynamic lubrication | `cond-mat.soft` |
| 63 | [2612.11553](https://arxiv.org/abs/2612.11553) | Decay of pressure fluctuations in the hard sphere collision integral | `cond-mat.stat-mech` |

---

## 执行统计

- **候选池**：400 个唯一 arXiv ID（10 个分类的 new + cross）
- **API 元数据**：400 条全部成功拉取
- **全文抓取**：63 篇全部成功（arXiv HTML，7.6 MB 原始文本）
- **相关性筛选**：371 → 63（人工复核剔除 308 篇）
- **去重**：知识库已有 1736 个 ID，本轮 0 重复
- **入库**：63 篇结构化笔记（`01-Papers/2026/12/2026-12-08-arXiv-*.md`）
- **总字数**：约 468 KB

---

*本报告由菜心 (caixin) 生成于 2026-12-08 14:18 UTC*
