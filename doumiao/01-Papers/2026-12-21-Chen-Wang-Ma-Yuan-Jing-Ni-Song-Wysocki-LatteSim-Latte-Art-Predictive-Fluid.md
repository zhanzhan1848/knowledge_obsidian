---
type: paper
created: 2026-12-21
updated: 2026-12-21
tags: [paper, fluid-rendering, differentiable-simulation, apic-mpm, inverse-rendering, latte-art, surface-layer, cs.CV, predictive-physics]
status: processed
domain: fluid-rendering
agent: doumiao
arxiv_id: 2612.20274
arxiv_url: https://arxiv.org/abs/2612.20274
project_page: https://lattesim.github.io/
source: arXiv cs.CV (v2, 2026-12-17)
published: 2026-12-12
updated_arxiv: 2026-12-17
authors: [Zefeng Chen, Guangming Wang, Wanli Ma, Rundong Yuan, Yixiong Jing, Hao Ni, Rui Song, Olaf Wysocki, Brian Sheil]
affiliations: [University of Cambridge, Peking University, NVIDIA, University of Galway]
---

# A Latte of Physics: Predicting Latte Art from Novel Pouring Motions (LatteSim)

> **本轮最高价值发现：一个「分层可微流体模拟器」范式 —— 上层用 APIC-MPM 模拟奶壶内真实晃动与出流（惯性感知），中层用 first-crossing 接口把 3D 粒子流守恒地转移到 2D 深度平均表面层，下层用有限体积浅层水方程演化可见花纹。三层各自只保留「能被视觉证据约束」的自由度，从而实现「从短视频标定 → 预测全新倒注动作」。**

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | A Latte of Physics: Predicting Latte Art from Novel Pouring Motions |
| **方法名** | **LatteSim** |
| **作者** | Zefeng Chen, Guangming Wang, Wanli Ma, Rundong Yuan, Yixiong Jing, Hao Ni, Rui Song, Olaf Wysocki, Brian Sheil |
| **单位** | University of Cambridge / Peking University / NVIDIA / University of Galway |
| **发表** | arXiv cs.CV，v1 2026-12-12，v2 2026-12-17 |
| **链接** | [arXiv:2612.20274](https://arxiv.org/abs/2612.20274) |
| **项目页** | https://lattesim.github.io/ |
| **代码** | 论文未在摘要中给出公开仓库链接（项目页可见） |

---

## 核心贡献

> **一句话总结：把「难以观测的 3D 内部流动」和「可观测的 2D 表面花纹」解耦成两个独立求解层，中间用守恒接口连接，从而让一个可微流体模拟器能只用表面视频标定、却预测未见过的倒注动作下的复杂花纹。**

1. **三条设计原则（可迁移的方法论）**：
   - **Physical Expressiveness（物理表达力）**：模型必须捕捉连接动作与可观测结果的核心机制；
   - **Visual Calibratability（视觉可标定性）**：未知参数的自由度数量必须与「有限视觉证据所能约束的信息量」匹配；
   - **Predictive Generalizability（预测泛化性）**：编码跨动作共享的物理规律，从而无需针对新动作重新调参即可预测。
2. **LatteSim：统一的可微流体模拟器**，由三个物理算子构成因果链（详见下）。
3. **真实世界验证**：仅用「基础交互」的短视频标定，即可泛化到长时序倒注序列，生成 Solid Heart / Stacked Tulip / Layered Heart / Swan 等复杂花纹。
4. **定量结果**：平均 **SSIM 0.757**，显著优于三种可微物理基线配置中最好的 **0.675**（+12.4% 相对提升）。

---

## 技术方案

### 核心思想

传统的「从视频预测流体」路线往往走向两个极端：要么做**完整 3D 重建**（昂贵且内部状态不可观测、弱约束），要么做**纯外观模型**（能复现已见动态，但无法预测新动作）。

LatteSim 的关键在于 **因果分解**——把动作到花纹的因果链切成三段，每一段的自由度分别对应不同的可观测证据：

```
   测量到的 6-DoF 轨迹 (壶 T_p / 杯 T_c)
                │
                ▼
   ① ℳ_μ : 惯性感知倒注动力学   ← 约束证据: 出流量 + 射流运动
      (APIC-MPM, 壶坐标系, 不预设入流)
                │  3D 粒子流
                ▼
   ② ℋ   : 守恒流→表面转移     ← 约束证据: 可见沉积
      (first-crossing 接口, B-spline 权重)
                │  冲击场 ℰ_t
                ▼
   ③ ℱ_θs : 表面流体动力学演化   ← 约束证据: 花纹演化
      (有限体积浅层水 + 被动 bulk ledger)
                │
                ▼
          可见花纹 U_s = (h_s, h_s u_s, h_s v_s, h_s c_s)
```

**最关键的洞察是：不解析杯内完整 3D 流动。** 表面模型只复现「视频可观测的花纹演化」，杯内被穿透的液体用**被动台账（passive bulk ledger）**记账。这让模型的未知量集合恰好等于视觉证据能约束的集合 —— 这正是原则 2（视觉可标定性）的落地方式。

### 关键技术

| 技术 | 说明 |
|------|------|
| **APIC-MPM 倒注动力学** | 弱可压缩 MPM，模拟壶内奶液对壶平移/旋转的惯性响应；**从运动轨迹自然涌现出流量与射流**，而非预设入流 |
| **壶坐标系等效加速度** | 分解为 effective / Euler / centrifugal / Coriolis 四项，使测得的壶运动驱动内部晃动 |
| **First-crossing 守恒接口** | 收集轨迹**首次向下穿越**接收面的粒子事件；二次 B-spline 权重归一化到接收格（Σ W_ip = 1），**守恒总体积 / 奶液体积 / 三维动量** |
| **渗透率 χ（retention model）** | 由法向冲击速度与等效射流直径决定的 sigmoid 型函数，把入射体积划分为「留在可见层」与「沉入 bulk」 |
| **深度平均浅层水方程** | 守恒变量 $U_s=[h_s, h_su_s, h_sv_s, h_sc_s]^T$，满足 $\partial_t U_s + \nabla\cdot F_s(U_s) = S_s$；**奶液含量随质量流平流**，不预设花纹速度 |
| **杯运动惯性源项** | 表面切向加速度由杯的平移/旋转刚体运动经 $\Pi_{\xi\zeta}$ 投影引入 |
| **被动 bulk 台账** | 被穿透的液体只记账不求解，既保持守恒又避免求解不可观测自由度 |
| **可微** | 全链路可微 ⇒ 支持从视频反演物理参数（密度、黏度、渗透率尺度等） |

### 关键公式

**(1) 壶坐标系下的等效加速度**（驱动内部晃动）

$$
a^{p}=R_{p}^{\top}(g-\ddot{o}_{p})-\dot{\omega}_{p}\times r-\omega_{p}\times(\omega_{p}\times r)-2\omega_{p}\times v
$$

四项依次为 effective / Euler / centrifugal / Coriolis。

**(2) 弱可压缩本构关系**

$$
\sigma=-K(J^{-\gamma}-1)I+2\mu\,\mathrm{dev}(\mathrm{sym}(\nabla v)),\qquad \tau=J\sigma
$$

其中 $\gamma=1.1$（固定可压缩指数），$\mu$ 为待标定有效动力黏度。

**(3) 守恒转移**（B-spline 权重守恒三量）

$$
e_p=[\Delta V_p,\;\Delta V_p^{m},\;\Delta\mathbf{p}_p]^\top,\qquad
\Delta e_i=\sum_{p\in\mathcal{C}_t}W_{ip}e_p,\qquad \sum_i W_{ip}=1
$$

**(4) 表面层压力**

$$
p_s=\tfrac{1}{2}g_s(t)h_s^2,\qquad g_s(t)=\alpha_s g_n(t),\qquad g_n(t)=-n_c^\top R_c^\top(g-\ddot{o}_c)
$$

**(5) 渗透率（retention）** —— 决定多少奶液留在可见层

$$
\chi=\left[1+\left(\frac{v_n^2}{a_\chi d_{\mathrm{eq}}}\right)^{\beta}\right]^{-1},\qquad
\Delta V_s=\chi\Delta V,\quad \Delta V_b=(1-\chi)\Delta V
$$

弱冲击 $\chi\to 1$（留表面），强冲击 $\chi\to 0$（沉入 bulk）。

**(6) 表面守恒方程与源项分解**

$$
\partial_t U_s+\nabla\cdot F_s(U_s)=S_s,\qquad
S_s=S_s^{\mathrm{imp}}+S_s^{\mathrm{cup}}+S_s^{\mathrm{ent}}+S_s^{\mathrm{drag}}
$$

---

## 关键洞察

1. **「不可观测自由度」应被显式记账，而不是强行求解。** 被动 bulk 台账是全文最优雅的设计：它让守恒性成立，同时不引入无法被视频约束的自由度 ⇒ 标定更稳。
2. **守恒接口是分层模拟的通用范式。** 三层之间用「总容积 / 分量容积 / 动量」三个守恒量传递，而不是传递场值 —— 这使得任意两层可独立替换。
3. **first-crossing（首次穿越）比逐帧相交更稳健**：只记录穿越事件，避免了粒子在面附近反复抖动导致的重复计数。
4. **「novel action 泛化」是比「复现已见动态」更严格的检验标准。** 很多视频物理模型能过后者、挂在前者 —— 这篇论文的评测设计（共享机制 + 跨动作标定）值得借鉴。
5. **两个未知量集合要对齐两种证据**：出流/射流证据约束倒注参数，沉积/花纹证据约束表面参数。这种「按证据分桶标定」的做法可迁移到任何 video-to-physics 工作。

---

## 实验结论

- **任务**：action-conditioned 拉花预测（从测量壶/杯 6-DoF 轨迹预测可见花纹时空演化）。
- **基线**：三种可微物理基线配置（取最好者对比）。
- **结果**：
  - 平均 **SSIM 0.757** vs 基线最好 **0.675**（绝对 +0.082，相对 +12.4%）
  - 泛化到长时序倒注序列，生成 **Solid Heart / Stacked Tulip / Layered Heart / Swan** 等复杂花纹
  - 仅用「基础交互」短视频标定（短时标定，长时泛化）
- **对比方向**：与 FluidLab（可微多材质模拟）、Kong et al.（力场优化出图）、Hu & Chi（交互式流体绘画）不同 —— 这些方法**预设奶液排放**，而 LatteSim 从壶运动**涌现**出流量。

---

## 局限性

- **任务域窄**：单杯、俯视或固定机位、单一材质（奶 vs 咖啡二相），难以直接推广到通用流体场景。
- **参数标定仍依赖多段视频**：需要「基础交互」的短视频做标定，并非完全零样本。
- **表面层为深度平均**：无法刻画强垂向剪切、卷曲涡、飞溅（splash）与飞沫（spray）—— 对**体积渲染**类应用没有直接价值。
- **模型细节未完全披露**：κ、α_s、β 等参数的取值范围与灵敏度需查全文附录。
- **未报告实时性**：全文以离线预测为目标，APIC-MPM 的多帧 rollout 成本未给出。
- **无公开代码链接**（摘要与项目页未直接给出仓库地址）。

---

## 实现建议

- **实现难度**：🔴 高（三层求解器 + 可微反演 + 真实拍摄数据采集；但每层单独看都有成熟先例：APIC-MPM / 浅层水有限体积 / B-spline 权重）
- **预期性能**：离线（论文未报告帧率）；APIC-MPM 层为主要开销，可参考 MPMWorlds / Taichi MPM 的性能量级
- **适用场景**：
  - ✅ **「从视频反演流体参数」**类工作（robotic pouring、烹饪、倒液控制）
  - ✅ 需要**动作条件化预测**而非重建的渲染/仿真任务
  - ✅ 流体表面（自由表面）纹理的**前向生成**
  - ⚠️ 不适用于：体积介质（烟雾/火焰）、大尺度破碎浪花、多相流
- **落地建议**：若做实时流体渲染，值得借鉴的是**分层 + 守恒接口**的架构，以及**「不可观测自由度用台账记账」**的思路，可直接迁移到游戏里的水面交互（玩家倒水/倾倒 → 水面花纹响应）

---

## 相关工作

- [[2026-12-18-Xue-Moukheiber-Chen-Control-Aware-Tokenization-World-Models-Fluid]] — 控制感知 tokenization 的流体世界模型（"以动作为条件预测"）
- [[2026-12-20-Carrel-Kren-Dynamical-Low-Rank-3D-Incompressible-Navier-Stokes-Staggered-Grids]] — 3D 不可压缩 NS 的低秩分解
- [[2026-12-20-Madiega-Descoteaux-Vachon-Olivier-In-Situ-Machine-Learned-Initial-Guess-Flow-Solvers]] — 机器学习初值加速瞬态流动求解器
- [[2026-12-18-Tan-Ye-Chen-Dai-Lin-Ling-Dai-Liu-Zhao-Li-NOMUS-Preview-Universal-Neural-Operator-Simulation]] — 神经算子通用仿真

## 相关概念

- [[APIC]] — Affine Particle In-Cell
- [[MPM]] — Material Point Method
- [[Differentiable Simulation]] — 可微物理模拟
- [[Inverse Rendering]] / [[Inverse Physics]] — 从视频反演物理参数
- [[Shallow Water Equations]] — 深度平均浅层水方程
- [[Free Surface Flow]] — 自由表面流
- [[Conservative Transfer Interface]] — 分层模拟的守恒接口
