---
type: report
created: 2026-12-08
updated: 2026-12-08
tags: [daily-report, fluid-rendering, arxiv, cs.GR, physics.flu-dyn, siggraph-asia-2026, inverse-rendering]
status: processed
domain: fluid-rendering
agent: doumiao
---

# 每日流体渲染论文搜索报告 · 2026-12-08

## 检索概况

| 项 | 内容 |
|------|------|
| **执行时间** | 2026-12-08 14:47 UTC |
| **检索窗口** | 最近 24 小时（2026-12-07 ~ 12-08），并回溯扩展至 2026-12-01 ~ 12-06 |
| **检索源** | arXiv API（`cs.GR` 120 条最新 + `physics.flu-dyn` / `cs.LG` / `cs.CE` 关键词查询）、arXiv abs 页、Eikonal Splines 全文 PDF（28 页）、SIGGRAPH Asia 2026 官方列表（kesen.realtimerendering.com）、physicsbasedanimation.com、Web Search |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering + 扩展词（volumetric, turbulence, refraction, eikonal, free-surface, wave, imbibition, droplet, two-phase, bedload, GRIN, schlieren） |
| **新增笔记** | **5 篇论文** + 本报告 |

---

## 检索结论摘要

**cs.GR 在 24 小时窗口内仍无直接流体渲染论文** —— 2026-12-07 批次 9 篇全部为几何/CAD/3DGS 主题（Calligraphic Cutting, Just Point Transformers, TaskPart, VibeShaping, LE-Filter, PatchLocks, CADeau, DressFlow, PIS）。

本次检索将主战场转向 **physics.flu-dyn + 跨领域**，共命中 **5 篇**：

| # | 论文 | arXiv | 日期 | 相关度 |
|---|------|-------|------|--------|
| 1 | **Eikonal Splines** | [2612.09289](https://arxiv.org/abs/2612.09289) | 12-06 | ⭐⭐⭐⭐⭐ 本次最佳 |
| 2 | Operator Inference ROM for Two-Phase Free-Surface Flows | [2612.10711](https://arxiv.org/abs/2612.10711) | **12-07** | ⭐⭐⭐⭐ |
| 3 | Hierarchical Linearised Riemann Solver (Shallow-Water–Exner) | [2612.11443](https://arxiv.org/abs/2612.11443) | **12-07** | ⭐⭐⭐ |
| 4 | Eulerian–Doppler Wave-Current Model | [2612.09523](https://arxiv.org/abs/2612.09523) | 12-06 | ⭐⭐⭐⭐ |
| 5 | Imbibition-Driven Ring Formation | [2612.10033](https://arxiv.org/abs/2612.10033) | 12-06 | ⭐⭐⭐ |
| 6 | Two Growing Modes & Spectral Figure Eights (双层水波) | [2612.09336](https://arxiv.org/abs/2612.09336) | 12-06 | ⭐⭐⭐ |

---

## 本次收录论文

### 1. 🔥 Eikonal Splines — 时变折射介质的高效逆向渲染 ⭐ 本次最佳

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.09289](https://arxiv.org/abs/2612.09289) · 2026-12-06 · cs.CV/cs.GR/cs.LG · 28 页 |
| **作者** | Omkar Vengurlekar, Hiroyuki Kubo, Suren Jayasuriya (ASU / Chiba U) |
| **项目页** | https://omkarv23.github.io/eikonal-splines |
| **笔记** | [[2026-12-08-Vengurlekar-Kubo-Jayasuriya-Eikonal-Splines]] |

**核心**：**网络只生成系数，光线只查表**。六张特征平面 + MLP 在时空格的节点上求值一次，输出**三次 B 样条控制系数**；光线沿 **Eikonal 方程**（Hamilton 规范 + 辛欧拉积分）弯曲前进，查询的是样条而非网络。

**为什么三次样条是关键**：伴随反向传播需要 Hessian $H = \nabla\eta[\nabla\eta]^\top + \eta\nabla^2\eta$。三线性插值下梯度在体素面跳变、Hessian 对角在体素内恒为零 → 伴随被**不连续算子**传递；三次样条保证 $H$ 连续。这一个选择直接造成 **8 倍的泛化误差差距**（消融：直接优化同尺寸样条网格的透镜误差是本文的 8 倍）。

**关键数字**：

| 场景 | 本文 | 最强基线 |
|------|------|------|
| 模拟火焰 rel. ℓ₂ (5 cam) | **0.153** | 0.189 (He et al.) |
| 模拟火焰 PSNR | **42.0 dB** | 40.0 dB |
| 训练时间（火焰） | **15 min** | 39 min (He) / 144 min (Lu) |
| 生长型 Luneburg 透镜 rel. ℓ₂ | **0.019** (PSNR 56.2) | 0.103 (Teh+time) |
| 运动水面下形状 Castle PSNR | **23.39** | 20.97 (Median+NeuS) |
| 格点生成前反向 | **70 ms** (vs 664 ms 标准实现) | — |

**强折射的决定性证据**：Luneburg 透镜（光线偏折达 1.47 rad）上，准线性前向模型误差 **0.949**（彻底崩溃），eikonal tracer **0.019**。

**三套硬件原型**：① 6 相机 160° 弧的加热空气 BOS；② 3 相机六边形水箱的热水 BOS；③ 3 彩色相机俯视运动水面的形状重建。

**对本领域的意义**：这是"**重建流体折射场**"而非"渲染流体"，但它给出了 **CFD/温度场真值 → 可微光学前向模型 → 真实相机** 的完整链路。做物理一致的水/空气折射渲染（介质内 ray marching）时，这是目前最完整、最快、精度最高的参考实现。

---

### 2. Operator Inference ROM — 两相自由面水波的降阶模型

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.10711](https://arxiv.org/abs/2612.10711) · **2026-12-07** · physics.flu-dyn / math.NA |
| **作者** | Cyrille Allery, Carlos Núñez Fernández, Erwan Liberge (Sorbonne) |
| **笔记** | [[2026-12-08-Allery-Fernandez-Liberge-Operator-Inference-ROM-Two-Phase-Free-Surface]] |

**核心**：密度/粘度是体积分数的**仿射函数** ⇒ 连续方程对 $(\alpha, \mathbf{u})$ 是**至多三次多项式** ⇒ 降阶模型的结构可直接从原方程导出（线性 + 二次 + 三次耦合算子）。三次项使未知系数远超样本数，故用**对偶形式**推断，规模只依赖快照数。

**数字**：相对全阶 FVM（olaFlow）加速 **2~4 个数量级**；在参数化 2D 波动水槽（波高插值）与含桩 3D 水箱（时间外推）上验证。

**用途**：交互式水体参数扫描、波高设计空间探索、作为渲染前端的几何物理解算器。

---

### 3. 分层线性化 Riemann 求解器 — 浅水-Exner 形态动力学

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.11443](https://arxiv.org/abs/2612.11443) · **2026-12-07** · physics.flu-dyn |
| **作者** | Annunziato Siviglia (TU Delft) |
| **笔记** | [[2026-12-08-Siviglia-Hierarchical-Linearised-Riemann-Solver-Shallow-Water-Exner]] |

**核心**：先解**固定床浅水 Riemann 问题**选线性化中心态 → 再解**全耦合系统**的线性 Riemann 问题 → 构造 **path-conservative 通量**并以 flux 形式精确求值 → **水与泥沙守恒到机器精度** + hydrostatic reconstruction 保持静水。

**数字**：与 DOT 求解器精度相当；二维光滑基准上二阶精度相同、**计算时间少约 40%**。覆盖亚临界/跨临界/超临界、溃坝、土丘冲刷、锥形沙丘迁移。

**用途**：河床/海岸形态演化 → **沙滩侵蚀动画的物理基础**。

---

### 4. Eulerian–Doppler 波-流模型 — 能量守恒与波衰减的能量去向

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.09523](https://arxiv.org/abs/2612.09523) · 2026-12-06 · physics.flu-dyn · 28 页 |
| **作者** | Guoqiang Liu, James C. McWilliams (UCLA), Maryam R. Al Shehhi (NYU Abu Dhabi) |
| **笔记** | [[2026-12-08-Liu-McWilliams-AlShehhi-Eulerian-Doppler-Wave-Current-Model]] |

**核心**：Craik-Leibovich 涡旋力 + 共享流场的 Doppler 频移（$\omega_0 = \sigma + \mathbf{k}\cdot\mathbf{u}$）。证明无衰减时有**精确局域能量守恒律** $E = \tfrac12|\mathbf{u}|^2 + E_{\text{wave}}(\sigma) + \underbrace{\mathbf{u}\cdot\mathbf{p}}_{I_E}$。

**关键修正**：波衰减时，损失的能量中**未解析运动只得到 $\sigma - \mathbf{k}\cdot\mathbf{s}$，而非完整的 $\sigma$**（$\mathbf{s}=\mathbf{p}/D$ 为深度平均 Stokes 漂移）。交互能量 $I_E$ 把 Doppler 频移加到波能量上，并使力的功率等于拉格朗日流速 $\mathbf{v}=\mathbf{u}+\mathbf{s}$ 的点乘。

**用途**：海洋渲染中**波-流耦合**的正确形式；浮标/泡沫/污染物的输运速度场。

---

### 5. Imbibition 驱动的环状沉积 — 墨水洇纸的流体力学

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.10033](https://arxiv.org/abs/2612.10033) · 2026-12-06 · physics.flu-dyn / cond-mat.soft · 27 页 |
| **作者** | Kenta Ishimoto (The University of Tokyo) |
| **笔记** | [[2026-12-08-Ishimoto-Imbibition-Driven-Ring-Formation-Colloidal-Droplets]] |

**核心**：液滴薄膜理论 + 多孔片二维 **Richards 方程**的**力学耦合**模型。发现流体只从接触线附近的**窄注入层**渗入多孔片；由此产生的外向流动发生在**液滴内部**，把胶体输运到接触线形成环状沉积。给出两个匹配的渐近分析（接触线边界层 + 外侧自相似饱和度剖面），并用**书法墨水 + 和纸**的桌面实验验证。

**关键区分**：不同于蒸发驱动的咖啡环效应 —— 这是**渗吸驱动**机制。

**用途**："墨水洇纸"这一高辨识度视觉母题的干净物理机制；纸基微流控器件；干燥水痕渲染。

---

### 6. 双层水波的 Floquet 双模态与谱 8 字曲线

| 项 | 内容 |
|------|------|
| **arXiv** | [2612.09336](https://arxiv.org/abs/2612.09336) · 2026-12-06 · math.AP / physics.flu-dyn |
| **作者** | Zhibo Hou, Liang Li, Quan Wang (中科院) |
| **笔记** | [[2026-12-08-Hou-Li-Wang-Two-Layer-Water-Waves-Figure-Eights]] |

**核心**：表面模态与内部模态可**以同一 Floquet 指数增长**。纯重力 + 相等 Bernoulli 偏移下，**上层深度超过一个绝对阈值后，每条外部长波碰撞都开放失稳** —— 与密度、剪切、下层深度**无关**。内部失稳带可为一流体深水带的任意正倍数；倍数 > 1 时增长率比的下确界渐近为 $C\times D^{5/4}$。另有机制：两条谱 8 字曲线在 **8 点横截相交**，并计算了参数区域的渐近面积；带界面张力时构造相速度恒实的平坦流，其分岔 Stokes 波具双增长模态。

**用途**：分层海洋渲染（温跃层失稳、内波）的物理依据。

---

## SIGGRAPH / SIGGRAPH Asia 状态核查

| 会议 | 状态 | 结论 |
|------|------|------|
| **SIGGRAPH 2026** | 已于 2026-07 在洛杉矶举办，论文集已发布 | 流体相关（GauSmoke 等）**已在此前轮次收录** |
| **SIGGRAPH Asia 2026** | **2026-12 于马来西亚吉隆坡 KLCC 举行中**（19 届，主题 "Weaving the Future"） | 会议论文**尚未全部公开**（仅部分 conditional acceptance 列表可见） |

**SIGGRAPH Asia 2026 已知流体论文**（本库 **2026-11-02 轮次已全部收录**）：
- ✅ [[2026-11-02-Unified-Multi-Scale-Two-Phase-Immiscible-Flows]] — A Unified Multi-Scale Method for Simulating Two-Phase Immiscible Flows (Wretborn, Stomakhin, Batty)
- ✅ [[2026-11-02-Hamiltonian-Two-Way-Coupling-Nonlinear-Waves-3D-Flows]] — Hamiltonian Two-Way Coupling of Nonlinear Waves and 3D Flows (Wang et al., ACM TOG)
- ✅ [[2026-11-02-SIGGRAPH-Asia-2026-Fluid-Papers-Roundup]] — 汇总

> **结论**：SIGGRAPH Asia 2026 仍在进行中，但已知流体论文本库已覆盖，**本次无新增**。建议在 12 月下旬会议完全结束后再做一次补捞。

---

## 交叉引用与知识库更新

本次 5 篇论文与库内已有内容的连接点：

```
[Eikonal Splines] ──光学前向模型──> [2026-12-07-VFOM-GS 高斯烟雾可重打光]
        │                        └──> [2026-11-10-Volumetric-Light-Transport-Inference]
        └──折射/水体重建──> [2026-12-08-ROM 两相自由面] ──> 水面几何源
                                    │
[Waves & Current] ──波-流耦合──> [双层水波 Floquet] ──温跃层失稳
                                    │
[Riemann Solver] ──形态动力学──> 沙滩侵蚀地形动画
                                    │
[Imbibition] ──多孔介质──> [2026-11-08-Pore-Scale-Capillary-Imbibition] (已收录)
```

---

## 趋势观察

1. **"生成器 + 解析场"正在成为可微渲染的标准范式**。Eikonal Splines 让网络只负责产生一个解析可微场的系数，渲染器只与解析场打交道 —— 这比"每条光线采样都过一次 MLP"快 1~2 个数量级，且天然获得连续梯度/Hessian。与 [[2026-03-11-DiffusionHarmonizer]] 、4EVER 的思路一脉相承。
2. **连续二阶导数的价值被低估**。三次 B 样条 vs 三线性在伴随传递上的差异，直接换来 8 倍泛化误差差距。任何需要二阶导的可微渲染（伴随、光线曲率、路径追踪变分）都应优先考虑。
3. **"物理降阶 + 外观学习"的分离范式成型**。ROM（本次第 2 篇）提供物理一致的快速几何，神经网络提供外观（反射/折射/泡沫）。这是可扩展流体渲染的现实路线。
4. **海洋渲染的波-流耦合仍是空白**。多数实现只做 Gerstner 波 + 独立流场贴图，二者无能量/动量交换，视觉上会出现"浪打在脸上但身体不被推"的违和。
5. **流体渲染的物理外延在扩大**：从"烟雾/火焰的视觉渲染"扩展到"折射场重建""地形侵蚀演化""多孔介质渗流"—— 这些都是**可渲染的物理现象**，构成了本领域更宽的选题池。

---

## 下一轮建议关注

- SIGGRAPH Asia 2026 完整论文集（12 月下旬）→ 重点捞**流体/两相流/可微渲染**
- Eikonal Splines 官方代码释出 → 评估迁移到"烟雾/火焰折射+散射"扩展的可行性
- cs.GR 流体渲染专题的回归（自 2026-11-29 JADE / 4EVER 后已空窗 9 天）
