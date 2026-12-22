# 每日论文搜索报告 - 2026-12-22

## 执行概况

| 项目 | 内容 |
|------|------|
| **Agent** | 菜心 (caixin) 🥬 |
| **执行时间** | 2026-12-22 14:10 UTC（周二） |
| **搜索范围** | arXiv API `export.arxiv.org/api/query`（**可用**，无 429） |
| **覆盖分类** | physics.flu-dyn, physics.comp-ph, math-ph, cs.CE, physics.ao-ph（+ cs.FL） |
| **关键词** | CFD, fluid simulation, navier-stokes, SPH, LBM, vortex method, turbulence, DSMC, gas-kinetic, ALE, EnKF, Knudsen 等（取自 `.knowledge-config.json`） |
| **时间窗口** | 最近 24 h（2026-12-21 14:10 → 2026-12-22 14:10 UTC），实际检索放宽至 **48 h** 以覆盖 arXiv 完整批次 |
| **收录论文** | **10 篇**（全部新建笔记，零重复） |

---

## 检索路径说明

| 项 | 情况 |
|---|---|
| `export.arxiv.org` API | ✅ **本轮完全可用**（相比 2026-12-12 的 429 问题已恢复），按 `submittedDate` 倒序拉取 240 条 |
| `arxiv.org/list/<cat>/recent` HTML | 本轮未使用（API 更结构化） |
| `cs.FL` | ⚠️ **再次确认 = Formal Languages and Automata Theory**（非流体），**连续第 11 轮确认为非流体**，本轮剔除。**流体对应的 arXiv 分类是 `physics.flu-dyn`**（Fluid Dynamics） |
| 去重 | 扫描 `01-Papers/` 全库 **1226** 个日期前缀文件 + 目录，本轮 10 篇 **零重叠** |

> 💡 **建议修正配置**：`.knowledge-config.json` 中 caixin 的 `arxiv_categories` 已含 `physics.flu-dyn`，但**任务指令里的 "cs.FL" 是笔误**（应为 `physics.flu-dyn`）。建议在 `AGENTS.md` / `IDENTITY.md` 中更正，避免每轮浪费检索。

---

## 收录论文总览（10 篇）

| # | arXiv ID | 标题 | 主题标签 | 分类 | 价值 |
|---|---------|------|---------|------|------|
| 1 | [2612.35249](https://arxiv.org/abs/2612.35249) | A unified non-equilibrium thermodynamic relative-entropy theory of instability mechanisms in continuum and rarefied flows | 相对熵, 㶲, 转捩, 稀薄气体 | physics.flu-dyn | ⭐⭐⭐⭐⭐ |
| 2 | [2612.34812](https://arxiv.org/abs/2612.34812) | A Thermodynamically Consistent Oscillation-Free Real Fluid Shock-Capturing Method for Transcritical and Phase-Change Multicomponent Viscous Flows | RFHP, 真实流体, 跨临界, 相变 | physics.comp-ph, flu-dyn | ⭐⭐⭐⭐⭐ |
| 3 | [2612.34168](https://arxiv.org/abs/2612.34168) | A unified wavelet-based boundary variation diminishing framework with characteristic-field-specific reconstruction for compressible flows | 小波 BVD, 特征场, WENO | physics.flu-dyn | ⭐⭐⭐⭐ |
| 4 | [2612.34660](https://arxiv.org/abs/2612.34660) | Kinetic modelling and multiscale simulation of non-equilibrium CO₂ flows | 降阶动理学, DSMC, GSI, 高超声速 | physics.comp-ph | ⭐⭐⭐⭐ |
| 5 | [2612.33764](https://arxiv.org/abs/2612.33764) | Design-Space Analysis of Plug-and-Play Diffusion for PDE-Constrained Inverse Problems | PnP 扩散, 逆问题, Jensen gap | cs.LG, math.NA, comp-ph | ⭐⭐⭐⭐ |
| 6 | [2612.34939](https://arxiv.org/abs/2612.34939) | Surrogate models for a graphite production furnace | 多保真代理, POD, LSTM | cs.CE | ⭐⭐⭐ |
| 7 | [2612.35414](https://arxiv.org/abs/2612.35414) | Linear and nonlinear stability of stratified laminar flows with a free surface | 分层流稳定性, 自由表面 | math.AP, flu-dyn | ⭐⭐⭐ |
| 8 | [2612.35225](https://arxiv.org/abs/2612.35225) | Heat-driven capillarity beyond phase coexistence | 毛细性, 单相, 零重力 | physics.flu-dyn | ⭐⭐⭐ |
| 9 | [2612.34522](https://arxiv.org/abs/2612.34522) | Rheological Equivalence of Extensional and Arbitrary Flows | 流变等价, 拉伸流 | cond-mat.soft, flu-dyn | ⭐⭐⭐ |
| 10 | [2612.34224](https://arxiv.org/abs/2612.34224) | Effectively one-dimensional streamers in nitrogen and air | streamer, 光电离, 等离子体 | physics.plasm-ph, flu-dyn | ⭐⭐⭐ |

**附加收录（实验/工程类，未单独建笔记但已分析）**
- [2612.35050](https://arxiv.org/abs/2612.35050) 云微物理的厘米尺度混合（风洞实验）— 已在关联讨论中引用
- [2612.35422](https://arxiv.org/abs/2612.35422) Semi-RMHD 在 PLUTO 中的实现（新 HLLC 求解器）— 已在关联讨论中引用
- [2612.34828](https://arxiv.org/abs/2612.34828) 滑翔机自然层流翼型优化
- [2612.35023](https://arxiv.org/abs/2612.35023) 事件相机流场可视化的局部饱和

---

## 本轮重点提炼

### 🔥 1. 相对熵/㶲 统一了连续介质与稀薄气体的失稳理论（2612.35249）

**核心**：Chu 能量范数历来是"凑"出来的（靠压力功抵消），本文证明它与动理学对应物**同源于 Dafermos–DiPerna 相对熵**；乘以基态温度即为扰动的**㶲**。

**可迁移结论**：
- 气体**仅通过三条渠道**为扰动供能：基态梯度、输运系数扰动、热化学非平衡（+ 放热）
- 碰撞/化学/弛豫是关于局部平衡的**耗散**
- **Tollmien–Schlichting 波**：连续与动理学描述**收支几乎一致**（剪切供能，粘性/碰撞耗散）
- **Mack 二模**：**71–88%** 能量来自**扰动热流沿基态温度梯度下泄** ← 与 TS 波本质不同
- 振动激发气体的经典阈值被证明**在每个波数上精确**

### 🔥 2. RFHP：跨临界相变流的无振荡压力恢复（2612.34812）

**核心**：额外演化内部能量–压力等熵线的**切线斜率 ξ、截距 E₀、切点 Π₀**，配合步末梯形积分。

**可迁移结论**：
- 光滑区能量守恒误差是**三阶时间误差**；不连续区由数值耗散控制
- **不需要高阶热力学导数**，精度与高分辨率 Godunov 格式一致
- **输运源项必须并入 E₀/Π₀ 方程** ← 这是很多实现漏掉的热力学一致性环节

### 🔥 3. 小波 BVD 的失效模式与修正（2612.34168）

**核心**：TBV 度量重构状态间的**跳跃**，但**不约束均值** → 光滑区可能"TBV 更小但精度更差"（有 THINC+高阶重构反例）。

**修正**：独立多分辨率准则（细节系数幅值 + 层间衰减）决定每个特征场中 BVD 比较的**起始层级**；剪切场用 BVD 结果引导**选择性中心化**。

**结果**：一维非线性简单波**四阶收敛**；滑移线卷曲比传统小波 BVD 与 WENO5-Z **更细**。

### 🔥 4. 降阶动理学 CO₂（2612.34660）

**核心**：9 个内态 → **4 个分布函数**（平动1 + 转动1 + 振动2 能群，基于受迫谐振子模型）。
- 振动能群 A = 对称伸缩 + 弯曲（弛豫率相近，可合并）；能群 B = 反对称伸缩
- **Mars Pathfinder 返回舱**：与 DSMC 一致，**优于三温度宏观模型**
- GSI 多尺度：**仅需 DSMC 10% 核时**达稳态

### 🔥 5. PnP 扩散的推理时设计空间（2612.33764，**TMLR 2026**）

**核心**：三个控制（内部迭代次数、修正起始时刻、PDE 罚项强度）+ **Jensen-gap 分析**。

**可落地结论**：
- 修正偏置 ∝ **扩散噪声水平 × 目标函数曲率**
- → 修正**越晚越有效**；**强 PDE 罚项收窄可靠修正窗口**
- **最优配置 = 选择性较晚区间内使用恒定内部迭代次数**，落在质量-成本 Pareto 前沿

### 🔥 6. 多保真代理：线性打败神经网络（2612.34939）

**核心**：石墨化炉 2D（轴对称）→ 3D 温度场。

| 方法 | MAE |
|---|---|
| 2D 直接用 | **119 °C** |
| POD+LSTM | 约 0.5 °C |
| **滞后线性最小二乘 2D→3D POD** | **0.17 °C** ⭐ |

**核心洞见**：有 2D 场时，神经网络相对简单线性映射**更差**（方差代价 > 灵活性收益）；神经网络**唯一不可替代的场景是无 2D 仿真时**。

---

## 跨论文关联网络

```
        稳定性理论
  ┌──────────────────────────┐
  │                          │
2612.35249 (相对熵/㶲) ──→ 失稳能量归因
  │                          │
  └──→ 2612.35414 (分层流 L² 稳定性定理)
                             
数值方法层
  ├── 2612.34812 (RFHP 热力学层面：相变/压力振荡)
  └── 2612.34168 (BVD 数值层面：不连续/剪切层)
        ↑ 二者互补，共同解决"可压缩多相流模拟"

逆问题与代理
  ├── 2612.33764 (PnP 扩散：数据 → 参数)
  ├── 2612.34939 (POD/线性：低保真 → 高保真)
  └── 组合管线："代理前向 + 扩散反演" = 实时反演

动理学
  └── 2612.34660 (CO₂ 降阶动理学 + GSI)
        └──→ 可与 2612.35249 的跨连续/动理学统一理论对接
```

---

## 观察与趋势

1. **能量/熵范数的统一化**成为趋势：2612.35249 把连续与动理学纳入同一㶲框架，与本库此前收录的 [[2026-12-17-entropy-stable-split-form-DGSEM-rotating-frame]]、[[2026-12-12-kruzhkov-entropy-neural-finite-volume-solver]] 属同一脉络（熵稳定方法向物理归因延伸）。
2. **"简单基线打败复杂方法"反复出现**：2612.34939（线性 > LSTM）、2612.34168（发现 TBV 失效并用独立判据修正）、2612.33764（分析预测出的简单配置即最优）。这是本轮最强的共同信号。
3. **ML-for-CFD 进入"设计空间分析"阶段**：从"提出新网络"转向"系统性扫描推理时/结构超参并给出理论解释"。
4. **相变与真实流体**：2612.34812 表明跨临界相变仍缺可靠格式（需 41 页专门处理），是当前可压缩多相流的痛点。

---

## 未收录但值得关注

| ID | 标题 | 理由 |
|---|------|------|
| 2612.35422 | Semi-RMHD in PLUTO（新 HLLC） | **重要警示**：Boris 简化在 Semi-RMHD 高 Alfvén 速度区产生显著偏差，不能照搬 MHD 的磁场推进。已在 [[2026-12-22-arXiv-2612.35422-Semi-RMHD-PLUTO-HLLC]] 关联中引用 |
| 2612.35050 | 云微物理厘米尺度混合 | **重要负结果**：增加剪切无效，必须解析小尺度熵裹 |
| 2612.34828 | 滑翔机 NLF 翼型优化 | 约束显式化 + 多目标方法论可迁移 |
| 2612.35023 | 事件相机流场可视化 | 对"合成事件相机数据"有直接指导价值 |
| 2612.34432 | 环路停车波 min-plus 代数 | 交通流宏观动力学的 min-plus 分析 |
| 2612.33379 | 粘弹性通道流 TS 不稳定性（大 W 数渐近） | 粘弹性 + 转捩，与 2612.34522 的本构工作配套 |
| 2612.33556 | 波致拉格朗日漂移的普适性 | 波浪/微游泳者/边界层流的统一框架 |
| 2612.33115 | 旋转涡的黏性临界层本征模态 | 高 Re 涡的谱结构 |
| 2612.33716 | Batchelor sleeve 问题（低→高 Re） | Prandtl–Batchelor 定理的数值验证 |

---

## 产出文件

```
~/knowledge-vault/caixin/01-Papers/
├── 2026-12-22-arXiv-2612.35249-Relative-Entropy-Exergy-Instability-Continuum-Rarefied.md
├── 2026-12-22-arXiv-2612.34812-RFHP-Real-Fluid-Shock-Capturing-Multicomponent.md
├── 2026-12-22-arXiv-2612.34168-Wavelet-BVD-Compressible-Reconstruction.md
├── 2026-12-22-arXiv-2612.34660-Kinetic-Multiscale-CO2.md
├── 2026-12-22-arXiv-2612.33764-PnP-Diffusion-PDE-Inverse-Problems.md
├── 2026-12-22-arXiv-2612.34939-Graphite-Furnace-Surrogate-POD-LSTM.md
├── 2026-12-22-arXiv-2612.35414-Stratified-Free-Surface-Stability.md
├── 2026-12-22-arXiv-2612.35225-Heat-Driven-Capillarity-Beyond-Phase-Coexistence.md
├── 2026-12-22-arXiv-2612.34522-Rheological-Equivalence-Extensional-Flows.md
├── 2026-12-22-arXiv-2612.34224-Effectively-1D-Streamers-Nitrogen-Air.md
│   （另有 4 篇附加完整笔记：2612.35422 Semi-RMHD / 2612.35050 云微物理 /
│     2612.34828 滑翔机翼型 / 2612.35023 事件相机）
└── daily-search-report-2026-12-22.md
```

> 📌 **本轮实际产出 14 篇笔记 + 1 份日报**（上表 10 篇为重点收录，其余 4 篇亦建有完整笔记并含实现建议）。

---

*🥢 本轮共收录 **10 篇**流体力学相关论文，全部为首次入库。核心主题集中在**可压缩多相流的数值方法**（RFHP 真实流体格式 + 小波 BVD 重构）、**跨连续/稀薄气体的统一稳定性理论**（相对熵/㶲）、**动理学降阶**（CO₂ + GSI）与**逆问题/代理方法的系统化设计**（PnP 扩散 + POD 线性映射）。*
