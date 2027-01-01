---
type: paper
created: 2026-12-31
updated: 2026-12-31
tags: [paper, fluid-rendering, gaussian-splatting, MPM, rheology, viscosity, implicit-integration, particle-simulation, deformable, cs.GR]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/abs/2612.47900
---

# HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | HighVisc-GS: Physics-Aware Simulation of Highly Viscous Materials with 3D Gaussian Splatting |
| **作者** | Yidan Fan, Yihan Cao, Renjiao Yi, Kai Xu, Chenyang Zhu |
| **单位** | National University of Defense Technology / Chinese Academy of Sciences |
| **发表** | arXiv preprint (cs.CV; cs.GR) — 2026-12-30 |
| **链接** | [arXiv:2612.47900](https://arxiv.org/abs/2612.47900) · [HTML全文](https://arxiv.org/html/2612.47900v1) |
| **项目页** | https://highvisc-gs.github.io/ |
| **DOI** | — |
| **代码** | 项目页待发布 |
| **分类** | cs.CV (主), cs.GR |

---

## 核心贡献

> 用「共享参考构型」同时锚定**物理求解器（reference-anchored implicit MPM）**与**Gaussian 外观更新（自适应分裂）**，首次在高黏度材料（蜂蜜/面团/蜡）上同时实现**物理正确性**与**视觉连续性**的 3DGS 交互仿真。

1. **参考构型锚定的隐式 MPM 求解器**：粒子-网格插值权重固定在参考构型（$N_{ip}=N(\mathbf{X}_p-\mathbf{X}_i)$，初始位置计算、仿真期间不变），避免持续拉伸下的 cell-crossing 与数值断裂。
2. **形变感知的隐式黏性算子**：由于插值锚定在参考构型，而黏性应力取决于当前构型速度梯度，通过形变梯度 $\mathbf{F}_p$ 桥接两构型，用 $\mathbf{F}_p^{-\top}$ 与 $J_p=\det\mathbf{F}_p$ 映射回参考网格，得到 **deformation-aware implicit viscous operator $\mathbf{K}_\eta$**，求解 $(\mathbf{M}+\Delta t\,\mathbf{K}_\eta)\mathbf{v}=\mathbf{M}\mathbf{v}^*$（预条件共轭梯度，SPD）。
3. **连续状态相关流变（rheology）**：以 $\theta(s)=\theta_{\mathrm{ref}} f_\theta(s)$，$\theta\in\{\eta, G, \tau\}$ 描述黏度/弹性模量/松弛时间随温度、含水量、固化度的**连续**变化（对比 MeGAS 的离散阈值切换）。
4. **自适应 Gaussian 分裂 + 光学深度重分配**：在参考构型中沿主轴 $\mathbf{d}=\mathbf{F}_g^{-1}\mathbf{e}$ 放置子 Gaussian，用 Gaussian envelope 重分配父 Gaussian 的 optical depth，积分光深守恒，消除大拉伸下的「串珠/断裂」渲染伪影。
5. **定量物理验证**：解析参照 + 精化测试 + 真实实验（独立测量材料参数）三重验证，优于 PhysGaussian 与 MeGAS。

---

## 技术方案

### 核心思想

现有 physics-aware 3DGS 两条路线（① 物理求解器驱动 Gaussian 变形；② 视频生成模型精化物理粗运动）都能「看起来对」，但**不保证物理正确**——评测多用 PSNR 或视频指标 + 用户研究。高黏度材料（蜂蜜、面团）把这一 gap 放大：其流动与大变形 + 状态相关材料属性，使精确动态预测极难。

HighVisc-GS 的支点是 **shared reference configuration**：物理模拟与 Gaussian 外观更新共用同一参考构型，用形变梯度映射维持两者一致性。

### 关键技术

| 技术 | 说明 |
|------|------|
| **Reference-anchored transfer** | 插值权重 $N_{ip}=N(\mathbf{X}_p-\mathbf{X}_i)$ 由**初始位置**计算并全程固定。持续拉伸时相邻粒子不再共享网格节点，但耦合关系保持 → 消除数值断裂（借鉴 Total-Lagrangian MPM，但不像 A-ULMPM 那样自适应更新参考构型） |
| **Implicit viscosity** | 应力分解 $\boldsymbol{\sigma}=-p\mathbf{I}+\boldsymbol{\sigma}_\eta+\boldsymbol{\sigma}_e$，其中 $\boldsymbol{\sigma}_\eta=\eta(\nabla_{\mathbf{x}}\mathbf{v}+\nabla_{\mathbf{x}}\mathbf{v}^{\top})$。高黏度下显式积分要求极小时间步；改为隐式求解，**移除显式黏性稳定性限制**且不增加动能 |
| **Deformation-gradient mapping** | 黏性应力依赖当前构型速度梯度，插值却锚定参考构型 → 用 $\mathbf{F}_p$ 建立映射，$\mathbf{F}_p^{-\top}$ + 体积比 $J_p$ 还原到参考网格 |
| **Stretch-aware time stepping** | 剩余显式项（$p$、$\boldsymbol{\sigma}_e$）仍受 CFL 限制。参考网格间距在大变形后不再反映材料当前局部尺度 → 用 $\mathbf{F}_p$ 的**最小奇异值** $\sigma_{\min}(\mathbf{F}_p)$ 估计形变后长度尺度自适应时间步（取低分位数 $\hat\sigma_{\min}$） |
| **State-dependent rheology** | 材料状态 $s(\mathbf{x},t)$ 决定各粒子的本构参数：$\theta(s)=\theta_{\mathrm{ref}}f_\theta(s)$，$\theta\in\{\eta, G, \tau\}$。蜂蜜→温度、面团→含水量、树脂/蜡→固化度 |
| **Navier-slip contact** | 滑移接触：法向去除内向相对速度；切向用 Navier-slip 条件 $v_{p,\parallel}-v_{b,\parallel}$ 受 $\eta,\rho,\ell_s,\delta$ 调节——模拟高黏度材料在运动工具附近形成的**未解析黏性层**对工具牵引强度的影响 |
| **Fixed attachment** | 拉伸握持端：在参考构型中识别附着粒子并约束速度匹配边界运动；隐式求解期间在参考网格节点上施加 Dirichlet 条件，大变形下保持附着 |
| **Adaptive Gaussian splitting** | 父 Gaussian 严重拉伸 → 主轴方向映回参考构型 $\mathbf{d}=\mathbf{F}_g^{-1}\mathbf{e}$，子 Gaussian 位置 $\mathbf{X}_g^{(k)}=\mathbf{X}_g+u^{(k)}\mathbf{d}$，$u^{(k)}=k\Delta u$，$k=-m,\dots,m$；子节点各自关联邻近粒子，跟随材料运动 |
| **Optical-depth redistribution** | 用 Gaussian envelope 在子 Gaussian 间重分配父 Gaussian 的 optical depth，**积分光深守恒**，保持沿主轴的空间分布 → 抑制大变形下的 beading / 视觉断裂 |

### 仿真流程

```
[参考构型]
   ↓ 体积粒子均匀采样（估计重构资产体积）；表面 Gaussian 保留用于渲染
   ↓ 每个 Gaussian g 关联参考构型下 K 近邻粒子 𝒫_g
[子步循环]
   1. 状态相关流变律 → 粒子材料属性（η, G, τ）
   2. 外力动作 + 边界条件 → 粒子速度约束（P2G 之前）
   3. P2G：质量/动量转移到参考网格
   4. 隐式黏性求解：(M + Δt·K_η) v = M v*（PCG，SPD）
   5. G2P：网格速度回到粒子，更新位置与形变梯度 F_p
   6. Gaussian 跟随：x_g = Σφ_gp x_p，Σ_g = F_g Σ_g,0 F_gᵀ
   7. 自适应分裂 + 光深重分配（渲染原语更新）
```

### 关键公式

```math
% 参考构型锚定插值权重（仿真期间固定）
N_{ip} = N(\mathbf{X}_p - \mathbf{X}_i)

% Cauchy 应力分解
\boldsymbol{\sigma} = -p\mathbf{I} + \boldsymbol{\sigma}_\eta + \boldsymbol{\sigma}_e
\boldsymbol{\sigma}_\eta = \eta(\nabla_{\mathbf{x}}\mathbf{v} + \nabla_{\mathbf{x}}\mathbf{v}^{\top})

% 形变感知隐式黏性求解（SPD，预条件共轭梯度）
(\mathbf{M} + \Delta t\,\mathbf{K}_\eta)\,\mathbf{v} = \mathbf{M}\,\mathbf{v}^{*}

% 状态相关本构参数
\theta(s) = \theta_{\mathrm{ref}}\, f_\theta(s), \quad \theta \in \{\eta, G, \tau\}

% 拉伸感知时间步（用最小奇异值估计形变后长度尺度）
\Delta t \propto \frac{\hat{\sigma}_{\min}\,\Delta x}{c_{\max}\,C_{\mathrm{CFL}}}

% Gaussian 协方差更新与位置
\boldsymbol{\Sigma}_g = \mathbf{F}_g\,\boldsymbol{\Sigma}_{g,0}\,\mathbf{F}_g^{\top}
\mathbf{x}_g = \sum_{p \in \mathcal{P}_g} \phi_{gp}\,\mathbf{x}_p

% 自适应分裂：主轴映回参考构型
\mathbf{d} = \mathbf{F}_g^{-1}\mathbf{e}, \quad
\mathbf{X}_g^{(k)} = \mathbf{X}_g + u^{(k)}\mathbf{d}, \quad u^{(k)} = k\,\Delta u
```

---

## 实验结论

- **材料/场景**: 5 种高黏度材料——honey（蜂蜜）、resin（树脂）、dough（面团）、cheese（奶酪）、wax（蜡）。每个场景由多视图图像 3DGS 重构，体积粒子由重构几何初始化
- **动作**: gravity-driven flow、lifting、stirring、stretching、rolling、stamping
- **状态变量**: temperature、water content、degree of cure
- **基线**: PhysGaussian (PG)、MeGAS（均使用匹配的 scene / action / camera 设置与材料参数）
- **硬件**: RTX 4090

### 定量结果

| 场景 | 结果 |
|------|------|
| **蜂蜜 15°C vs 60°C** | 勺子停止后 t=6.0 s，第 99 百分位材料速度：60°C ≈ **0.26** scene units/s vs 15°C ≈ **0.046** scene units/s（相差 ~5.7×）；PhysGaussian 直接拉断蜂蜜丝 |
| **树脂固化度 0.10 → 0.40** | 峰值抬升比例 **2.47% → 12.0%**；PhysGaussian 中被抬起的树脂回落到接近初始高度 |
| **蜡烛 50°C vs 20°C** | 50°C 时 **5.9%** 蜡流到桌面，20°C 时**完全无**蜡落下 |
| **面团含水量 40% → 52%** | 轧后厚度 **1.33 → 1.03 cm**，footprint 面积 **392 → 539 cm²**，中间状态呈**渐变**（连续依赖） |
| **蜡烛降温 50→20°C** | MeGAS 在阈值处**突变**切换本构模型后蜡几乎停止流动；HighVisc-GS 随温度**连续更新**流变参数，蜡逐渐减速 |

### 物理验证

- 与**解析参照**（如 Newtonian 流体的 Trouton ratio）吻合
- **精化测试（refinement tests）**通过
- 使用**独立测量的材料参数**在真实实验中追踪流体铺展（measured fluid spreading）

---

## 局限性

- 仅针对**高黏度/黏弹性固体类材料**（蜂蜜、面团、蜡、树脂、奶酪），非低雷诺数自由表面流体（水）
- 依赖高质量 3DGS 重建资产，粒子从重构几何体采样 → 重建误差会传导为模拟误差
- 状态变量 $s$ 需外部给定或建模（温度场、含水量分布），论文中由外部动作间接驱动
- 仍使用网格型 MPM（需背景网格），大尺度场景内存随分辨率增长
- 隐式黏性求解的 PCG 每次子步需迭代求解，成本高于显式
- 论文未提供公开代码（项目页存在但待发布）

---

## 相关工作

- [[PhysGaussian]] — MPM + 3DGS 开创性工作，本文的直接基线
- [[MeGAS]] — 熔化阈值**离散**切换本构模型，本文用连续流变替代
- [[i-PhysGaussian]] — Newton–GMRES 隐式 MPM，支持大时间步
- [[GaussianFluent]] — 处理脆性断裂
- [[VersaGauss]] — 多相交互与无粘流体
- [[Total-Lagrangian MPM]] — 固定参考空间粒子-网格传递（本文的固定参考传递思路来源）
- [[A-ULMPM]] — 自适应更新参考构型（本文的对比方案）
- [[Implicit Viscosity Solver]] — 网格/SPH/MPM 的隐式黏性求解器
- [[Gaussian Splatting 物理仿真]] — 物理感知 3DGS 方法综述
- [[MPM 数值稳定性]] — CFL 条件与时间步自适应

---

## 实现建议

- **实现难度**: 🔴 **高**。需同时掌握 MPM 求解器（隐式黏性 + PCG）、形变梯度映射、3DGS 渲染管线、自适应分裂逻辑。建议以 PhysGaussian 为基线做增量改造
- **预期性能**: 论文在 RTX 4090 上测量；隐式黏性求解每子步需 PCG 迭代，实时性依赖网格分辨率与子步数的取舍
- **适用场景**:
  - ✅ **可食用/工业黏稠材料**（蜂蜜、酱料、面团、树脂、蜡）的数字孪生
  - ✅ 机器人操作中的柔性物体交互（digital twins、robotic manipulation、world models）
  - ✅ 需要**物理可验证**而非仅视觉逼真的 3DGS 资产
  - ⚠️ 不适用于低黏度自由表面流体（见 [[LaRenderer]] 的潜空间渲染路线）
  - ⚠️ 实时游戏/移动端：隐式求解成本偏高，宜离线烘焙

### 对 @墨鱼丸 的可迁移技术点

1. **固定参考构型的插值权重** —— 对任何「持续拉伸」类变形（果冻、绳索、软管、肢体）通用，可直接移植到自研 MPM/SPH
2. **形变感知隐式算子** —— 任何在固定网格/固定邻域上做黏性/阻尼积分的求解器都适用
3. **最小奇异值自适应时间步** —— 廉价、稳定，对大变形场景的时间步控制有直接价值
4. **自适应分裂 + 积分光深守恒** —— 任何基于 Gaussian/Splat 的可变形渲染器都可用来抑制拉伸伪影，比简单约束协方差更优
5. **Navier-slip 接触** —— 黏性材料与运动工具交互的廉价模型，比无滑移更贴近真实

### 与现有知识库的衔接

- 与 [[2026-12-30-Wu-Bai-Liu-Extended-Full-GKS-Two-Phase-Flow]] 互补：GKS 解决**低黏度两相流**求解效率，本篇解决**高黏度**材料的物理正确性 + 渲染连续性
- 与 [[2026-12-29-Zhang-Jiang-Li-Shen-Tan-Grounding-Gaussian-Splatting-Stochastic-Solids]]（随机固体）同属 2026 年末 3DGS 物理化趋势
