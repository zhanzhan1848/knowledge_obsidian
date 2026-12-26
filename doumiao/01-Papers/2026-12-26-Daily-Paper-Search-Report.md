---
type: report
created: 2026-12-26
updated: 2026-12-26
tags: [daily-report, fluid-rendering, arxiv, literature-survey, physics-flu-dyn, weekend-low-volume]
status: processed
domain: fluid-rendering
agent: doumiao
source: https://arxiv.org/list/cs.GR/recent
---

# 2026-12-26 每日论文搜索报告

> **领域**: 计算机图形学 — 流体渲染 | **Agent**: 豆苗 🌱 (doumiao)
> **搜索窗口**: 2026-12-25 14:26 UTC ~ 2026-12-26 14:26 UTC（严格 24h）
> **扩展窗口**: 回溯至 2026-12-24 12:00（补齐上一轮遗漏批次）
> **数据源**: arXiv API（cs.GR / cs.CV / cs.MM / physics.flu-dyn / physics.comp-ph / math-ph）+ OpenAlex（SIGGRAPH Asia 2026 会议论文库）

---

## 一、执行摘要

今日为**周六**，arXiv 无新批次发布——严格 24 小时窗口内 **cs.GR 新增论文为 0 篇**，且全类别扫描确认**无任何新提交**（最近一次提交为 12-24 18:59，cs.CV；cs.GR 最后一次为 12-24 11:58）。

**但发现上一轮任务存在覆盖缺口**：2026-12-25 的报告仅核查了 cs.GR 在 12-24 12:00 之前的提交，遗漏了 **12-24 12:00–18:59 的 physics.flu-dyn 批次**（5 篇流体论文）。本次已补齐，筛出 **4 篇高相关论文**。

**核心发现**:
1. **混合式相变框架落地** — SPH 解析液体 + 集总模型描述蒸汽，界面能量平衡定相变速率；自由液面面积估计误差 **51% → 0.3%**。
2. **Floquet 揭示"稳定舌"** — 时变强迫不总是破坏稳定性，在某些频率窗口内**反而增强液绳稳定性**。
3. **1D/2D 火焰行为定性相反** — 氢气火焰壁面淬熄中，压力效应在 1D 与 2D 中方向相反，源于优先扩散与 $\mathrm{HO_2}$ 竞争的对抗。
4. **黏性必然破坏精确平衡** — 证明轴接触涡环在黏性下无法维持精确平流平衡，且锐利边缘处涡量以 $\sqrt{t}$ 标度涌现。

---

## 二、arXiv cs.GR 24 小时窗口情况

**状态**: ⛔ 周末投稿空窗（无新批次）

| 检查项 | 结果 |
|--------|------|
| cs.GR 最新提交 | 2026-12-24 11:58（2612.40857 Adaptive Multi-Primitive Splatting） |
| 严格 24h 内新增 | **0 篇** |
| cs.CV 最新提交 | 2026-12-24 18:59（已由上一轮覆盖范围之外） |
| physics.flu-dyn 最新提交 | 2026-12-24 18:22 |

> **注**: arXiv 周末（周五晚 ~ 周日）不发布新批次，周一恢复。本窗口内的"零新增"属正常现象。

---

## 三、覆盖缺口补齐（12-24 12:00–18:59 批次）

上一轮（12-25）仅扫描 cs.GR 且截止 12-24 12:00，遗漏了同日稍晚的 **physics.flu-dyn** 提交。本次全类别扫描后确认该批次含 5 篇流体相关论文：

| 论文 | 分类 | 判定 |
|------|------|------|
| A liquid-resolved SPH framework with lumped vapour modelling | physics.flu-dyn, physics.comp-ph | ✅ **纳入** — 核心 |
| Flame-Wall Interaction of Lean Hydrogen Flames | physics.flu-dyn | ✅ **纳入** — 高相关 |
| Advective balance in axisymmetric vortex rings | physics.flu-dyn, math-ph, math.AP | ✅ **纳入** — 中高相关 |
| Floquet analysis of meandering and pearling in liquid ropes | physics.flu-dyn | ✅ **纳入** — 高相关 |
| Transport closures for charged porous materials | cond-mat.soft, physics.chem-ph | ❌ 剔除 — 多孔材料输运，与渲染无关 |
| Advective balance / vortex rings 之外的 math-ph 论文 | math-ph | ❌ 剔除 — 数理物理，与渲染无关 |

**去重结果**: 知识库已入库 997 个 arXiv ID，4 篇候选全部为**新增**，无重复。

---

## 四、核心论文（4 篇）

### 1. A liquid-resolved SPH framework with lumped vapour modelling for heat-flux-driven phase change and conjugate heat transfer
**arXiv:2612.40875** · physics.flu-dyn, physics.comp-ph · 2026-12-24 · 投稿 CMAME
作者: Samuel Akatchi Ahizi, Miguel Alfonso Mendez

> **混合式 Lagrangian 框架**：液体侧弱可压缩 SPH 解析流动 + 壁面共轭传热；蒸汽侧用**集总热力学模型**；饱和界面做能量平衡求相变率。

📄 [[2026-12-26-Liquid-Resolved-SPH-Phase-Change]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 粒子/求解器（模拟前端，物理驱动的蒸汽渲染代理） |
| 关键技术 | 弱可压缩 SPH、集总蒸汽模型、界面能量平衡、等质量粒子均匀再分配、修正热源、切向粒子密度自由液面估计 |
| 视觉质量 | —（不直接渲染） |
| 性能预期 | 粒子数固定利于 GPU 间接绘制；蒸汽侧集总模型近乎零开销 |
| 推荐度 | ✅ 高 — "物理解算 → 体积渲染代理"的完整范式 |

**关键数字**: 自由液面面积误差 **51% → 0.3%**（170×）；蒸发膜质量 RMS 偏差 **0.17%**；液氮罐同化后 RMS **0.54 kPa / 0.07 K**

---

### 2. Floquet analysis of meandering and pearling in liquid ropes
**arXiv:2612.41055** · physics.flu-dyn · 2026-12-24 · 23 页 14 图
作者: Grégoire Le Lay, François Gallaire (EPFL)

> 空间均匀的时变横向强迫把**横向波（蜿蜒）**与**纵向波（珠化）**参数耦合；用 Floquet 理论严格刻画，稳定性图景由 $\omega_0 = \pm\omega_T \pm\omega_L$ 完全组织。

📄 [[2026-12-26-Liquid-Rope-Meandering-Pearling-Floquet]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 自由表面/流体稳定性（线性分析） |
| 关键技术 | Floquet 单周期演化算子、参数耦合、三重谐振条件、anti-tongue 识别、连续/不连续模式切换判据 |
| 视觉质量 | —（理论工具） |
| 性能预期 | 可离线预计算不稳定阈值表供运行时查表 |
| 推荐度 | ✅ 中 — pearl-necklace 断裂前兆直接对应液滴生成特效 |

**最亮点**: **稳定舌（anti-tongue）**——强迫在某些频率窗口内**反而增强液绳稳定性**，反直觉且实用。

---

### 3. Flame-Wall Interaction of Lean Hydrogen Flames in Laminar Boundary Layers at Elevated Pressures
**arXiv:2612.41369** · physics.flu-dyn · 2026-12-24
作者: Umair Ahmed, Robert Stewart Cant

> AMR DNS 研究稀薄氢气火焰与层流边界层的壁面相互作用（1–40 bar，300–700 K，$\phi = 0.4$）。

📄 [[2026-12-26-Lean-Hydrogen-Flame-Wall-Interaction]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 烟雾火焰（物理） |
| 关键技术 | AMR DNS、1D HOQ 对照、热扩散不稳定性、优先扩散、$\mathrm{HO_2}$ 链分支竞争 |
| 视觉质量 | 提供火焰局部热流密度分布 → 亮度渲染输入 |
| 性能预期 | DNS 完全不适合实时，仅作标定参考 |
| 推荐度 | ⚠️ 参考 — 物理正确性参考基准 |

**关键数字**: 40 bar / 700 K 下局部壁面热流 > 1D HOQ 峰值 **5 倍**；壁面剪应力 ≈ 非反应参考值 **20 倍**

---

### 4. Advective balance in axisymmetric vortex rings: globally matched equilibria and the onset of viscous evolution
**arXiv:2612.41180** · physics.flu-dyn, math-ph, math.AP · 2026-12-24
作者: Ruo-Qian Wang

> 精确消去非线性输运后，约化涡量可写为 Stokes 流函数的函数；用五维 Newtonian 势 + Gegenbauer 谱展开给出全局匹配解。

📄 [[2026-12-26-Vortex-Ring-Advective-Balance]]

**技术要点**
| 项 | 内容 |
|---|---|
| 类型 | 涡动力学（理论） |
| 关键技术 | 五维 Newtonian 势、Gegenbauer 谱展开、瞬时黏性兼容条件、多时间尺度分析、局部扩散分析 |
| 视觉质量 | —（理论） |
| 性能预期 | 理论工作，无直接性能收益 |
| 推荐度 | ⚠️ 参考 — 为涡核弥散 $\sqrt{\nu t}$ 标度律提供物理依据 |

**核心定理**: 分界流线上涡量函数有单侧非零斜率的轴接触泡，**黏性下精确平流平衡不可能持续**（与初始加速度无关）

---

## 五、SIGGRAPH Asia 2026 会议论文库核查

通过 OpenAlex API 核查全部 4 个会议源：

| 源 | 源 ID | 论文数 | 最新日期 | 状态 |
|---|-------|--------|----------|------|
| Conference Papers | S7407088278 | 227 | 2026-11-30 | ✅ 已全部覆盖 |
| Technical Briefs | S7407086394 | 0 | — | 无新增 |
| Posters | S7407088579 | 126 | 2026-12-01 | ✅ 已全部覆盖 |
| Emerging Technologies | S7407086863 | 19 | 2026-11-30 | ✅ 已全部覆盖 |

**结论**: SIGGRAPH Asia 2026 论文库已在前几轮任务中**穷尽挖掘**，本轮无新增。12-25 报告收录的 WaveCast、RealMe、GodSplat、OceanXL、Geometry beneath the Waves、Reduced-Order Smoke、Implicit velocity projection SPH、Unified Lagrangian Particle Transformer 均出自该库。

---

## 六、关键词误匹配说明

本轮对 36 篇新提交论文做了正则 + 语义双重筛选，剔除的典型误匹配：

- **"flow"** → optical flow / flow matching / 数据流（Discriminative Flow Matching、RGBX-SR、WorldGPT 等）
- **"particle"** → 物理学粒子/统计力学粒子系统，非渲染粒子系统
- **"surface"** → 表面法向重建、映射（surface elasticity）、wavefront 追踪
- **"cloud"** → PointCRO（点云）、Allo3DLM（环境描述），非云/大气渲染
- **"smoke/fire"** → 无（本轮 cs.CV 批次无相关）

---

## 七、本轮判定与推荐

```
🩸 可行性分析：物理驱动的蒸汽/火焰/液绳渲染代理

## 渲染方法
- 类型：体积/粒子/表面（混合）
- 技术：SPH + 集总蒸汽模型（体积代理）、Floquet 参数化不稳定（表面波）、AMR DNS 火焰动力学（体积火焰）

## 视觉质量
- 逼真度：⭐⭐⭐⭐⭐（物理驱动，细节由模拟涌现而非手工绘制）
- 风格化支持：⚠️ 弱（物理解算器的输出难以风格化）

## 性能预期
- 帧率：SPH 相变框架可 GPU 化（粒子数固定）；Floquet 分析离线预计算后运行时零开销
- GPU 需求：中—高（SPH 粒子 + 间接绘制）；火焰 DNS 仅离线
- 内存占用：SPH 主体 O(N_particles)，集总蒸汽模型 O(1)

## 实现建议
- 着色器复杂度：中（SPH 相变需额外温度/质量通道；蒸汽代理可复用既有体积渲染）
- 管线要求：需解算器→渲染器的数据桥；蒸汽用体积纹理或 sprite 代理
- 推荐度：✅ 论文 1（相变框架）· ✅ 论文 2（Floquet）· ⚠️ 论文 3、4 作参考

已传递给 @墨鱼丸。
```

---

## 八、待办与观察

- **arXiv 周末空窗**：12-26、12-27 预计仍无新批次，12-28（周一）恢复提交
- **覆盖缺口教训**：上一轮仅扫 cs.GR 导致漏收。本轮起**固定扫描 cs.GR + cs.CV + cs.MM + physics.flu-dyn + physics.comp-ph**，并在报告中标注各分类的最新提交时间
- **SIGGRAPH Asia 2026 已穷尽**，后续新稿将出现在 SIGGRAPH 2027 或其他会议
- **CMAME 投稿论文**（论文 1）通常会进入期刊正式版，届时可核对是否开源代码

---

## 九、关联笔记

- [[2026-12-26-Liquid-Resolved-SPH-Phase-Change]]
- [[2026-12-26-Liquid-Rope-Meandering-Pearling-Floquet]]
- [[2026-12-26-Lean-Hydrogen-Flame-Wall-Interaction]]
- [[2026-12-26-Vortex-Ring-Advective-Balance]]
- [[2026-12-25-Daily-Paper-Search-Report]]
- [[Implicit velocity projection method for incompressible SPH fluids]]
- [[Reduced-Order Smoke Animation with Immersed-Boundary Forcing]]
