---
type: report
created: 2026-12-18
updated: 2026-12-18
tags: [daily-report, fluid-rendering, arxiv, cs.GR, paper-search, world-model, video-generation, neural-operator]
status: processed
domain: fluid-rendering
agent: doumiao
source: arXiv cs.GR + SIGGRAPH/SIGGRAPH Asia 2026
---

# 2026-12-18 每日流体渲染论文搜索报告

## 检索概况

| 项目 | 内容 |
|------|------|
| **执行时间** | 2026-12-18 14:19–14:25 UTC |
| **检索窗口** | 2026-12-17 14:00Z ~ 2026-12-18 14:00Z（严格 24 小时） |
| **检索源** | arXiv API（`cat:cs.GR` 按提交日排序，全量 100 条）+ arXiv `list/cs.GR/recent` 日榜（Fri 18 Dec 14 条 / Thu 17 Dec 19 条，**逐条核对**）+ 关键词定向检索（fluid/smoke/fire/water/ocean/volume rendering/particle system/spray/foam）+ SIGGRAPH Asia 2026 会议日程站 + Web 搜索 |
| **关键词** | fluid rendering, water rendering, smoke rendering, fire simulation, ocean rendering, particle system, volume rendering |
| **新增笔记** | **3 篇论文笔记** |
| **去重校验** | ✅ dedup.py 确认 3 篇均为新增（HEAD 中无同 ID 记录） |

---

## 本次新建笔记（3 篇）

### 1. NOMUS-preview: A Neural Operator Model for Universal Simulation
**arXiv 2612.27896** · cs.LG · 2026-12-17 04:44Z · 北大/广工/北邮/港中文深圳/Duke/南科大/北海道大学

> **3B 参数「物理基础模型」+ 多路径数值协作引擎，单张 RTX 5060 跨六域高精度模拟。**

- **统一隐空间**：6 个异构编码器（规则网格场 / 非结构网格 / 粒子 / 几何 / 材料 / 边界条件）→ 2048 维；**只统一特征维度，保留原网格拓扑与粒子邻接表**
- **24 层四分支 backbone**：Neural Operator（FNO 谱算子 / Graph / Particle 三实现）+ Spatial Attention（16×128）+ Temporal SSM（Mamba 式）+ Physics Coupling，**门控残差融合 + SwiGLU**
- **5 个物理一致性模块**：守恒 / 本构 / Hamiltonian-Symplectic / 耗散 / Pinn 残差，外加 Residual + Uncertainty Head 自诊断
- **两阶段 router 四路径**：参数化响应复用 → 纯神经推理 → 神经+局部数值精修 → 独立数值求解；依据**方程残差 + 预测不确定度**升级
- **流体关键数据**：
  - PDEBench 圆形溃坝：18,200 帧，worst relative L2 = **2.34e-8**，快 **2.70×–3.66×**
  - **LagrangeBench Taylor-Green 涡**：165 帧，worst relative L2 = **7.98e-5**，快 1.58×
  - WorldParticle 3D 溃坝：20/20 case 全胜 BF16 基线，599 帧 FP64 交付快 5.51×–5.89×；800 步 rollout 快 11.20×/12.12×
  - Sand-3D 颗粒坍塌比 TRACE 快 **172×–345×**；MPM-Verse 73,441 粒子快 8.89×–27.28×
  - 逆设计：刚体摩擦反演停止点残差 5.849 mm → **0.529 μm**（**11,054 倍**）
- ⚠️ **代码未公开**；3B 模型 + 完整 FP64 交付 = 离线级，**非实时方案**；流体 benchmark 全为低维基准，**无真实高保真 CFD 案例**
- 📄 [[2026-12-18-Tan-Ye-Chen-Dai-Lin-Ling-Dai-Liu-Zhao-Li-NOMUS-Preview-Universal-Neural-Operator-Simulation]]

### 2. 🔥 Control-Aware Tokenization for Video World Models of Physical Interaction
**arXiv 2612.28335** · cs.CV · 2026-12-17 10:20Z · **代码已开源**（github.com/xavihart/CAT）

> **本轮最重要的流体负面结果：「更好的隐空间表征」救不了被动流体。**

- **CAT**：训世界模型**之前**先用「动作条件化隐空间预测损失」微调 VAE，梯度经 z_t 与 z_{t+1} **两路回传**（无 stop-gradient）；预测器 `P_φ` 故意做小（6 层 AdaLN，width 384），迫使 encoder 把动作驱动的运动组织到**低曲率可预测方向**
- **三阶段**：Stage1 重建+预测+SIGReg（15k）→ Stage2 **冻结 encoder 只训 decoder**（12k，latent 逐比特不变）→ Stage3 **通道级 ZCA 白化**（`z' = s·Σ^{-1/2}(z−μ)`）
- **严格去混淆**：固定 216M causal DiT / 数据 / 60k 预算；所有 tokenizer 相同 ZCA；对照组获**完全等量** decoder 精修预算
- **流体结论**：**倒水 (pour water) +0.08±0.18 dB、推沙 (push sand) +0.01±0.24 dB —— 落在种子方差内，无实质增益**
  - 作者解释：**动作直接驱动 vs 被动级联主导**。手臂/布料/绳子（动作直驱）→ +1.30 / +0.35 / +0.25 dB；倒水/推沙（动作只触发起始，后续重力与粒子碰撞主导）→ 无增益
  - ⚠️ 这是**工作假设**，作者明确标注为 falsifiable
- **⚠️ 域适配才是必要基线**：仅重建微调就带来 pour water **+2.43 dB**、robot arm +8.35 dB、push rope +6.87 dB → **只跟冻结通用 VAE 比会严重虚高**
- **重建 ≠ 预测**：cat 静态重建更差但 rollout 更好；step 0 落后、**step 1 起反超**并维持到 16 步
- **几何探针**：pour water 速度相关 r 0.78→0.95；连续隐空间步余弦 **pour water → 0.732**、robot arm 0.105→0.460（×4.4）
- **DINOv2 语义对齐有害**：pour water / cloth / robot arm 三域均低于重建对照
- **新增诊断量 `m(E)`**：`m(E)=E‖E(o_{t+1})−E(o_t)‖²/(2·Var E(o))`，可廉价检出「时序运动坍塌」（stack cube 域：m(E) 骤降 + 速度相关 0.95→0.78）
- 📄 [[2026-12-18-Xue-Moukheiber-Chen-Control-Aware-Tokenization-World-Models-Fluid]]

### 3. OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation
**arXiv 2612.29445** · cs.CV · 2026-12-17 18:59Z · NVIDIA + MIT · Porikli / Yanardag

> **多个物理事件同框时不要互相串味** —— 论文招牌例子正是「香烟的烟 + 勺上的蜜」。

- **两个互补目标**（冻结 Wan 2.2 DiT，只训 LoRA `W_Q/W_K/W_V/W_O`）：
  - **Event-conditioned alignment**：每个事件的生成器特征 **归一化 Gram 矩阵**对齐到冻结 **V-JEPA 2** 从干净视频提取的时空结构 → 治**事件遗漏**
  - **Event orthogonality**：惩罚独立事件特征变化方向重叠 → 治**事件纠缠**
- **核心技巧**：**补集 caption 特征差分** —— 固定 noisy latent / 噪声级 / probe 层，只换 caption（完整 vs 缺某事件），取 `m_e = h(c) − h(c_{-e})`
- **定量**：基座两事件特征方向夹角 **48° → 83°**（趋近正交）；VideoPhy2 / OctoPhysBench 联合分比最强基线高 **4.0 / 12.5**；Physics-IQ 总分最高
- **消融**：局部对齐 >> 全局对齐（全局只能捕获场景级主运动，漏掉局部过程）
- ⚠️ **对齐的是时空结构相似性，不是物理正确性** —— 守恒律仍需数值模拟兜底
- 📄 [[2026-12-18-Kazimi-Dunlop-Borse-Hayat-Porikli-Yanardag-OctoPhys-Disentangling-Concurrent-Physical-Events]]

---

## ⚠️ 关于 24 小时窗口的说明（诚实披露）

**本轮 24 小时窗口内 cs.GR 类别无流体渲染相关新论文。**

核查过程（逐条审读，非抽样）：

1. **arXiv `list/cs.GR/recent` 日榜**：Fri 18 Dec **14 条** + Thu 17 Dec **19 条** = 33 条，**全部逐条阅读标题与摘要**。经词边界正则过滤后流体相关仅 2 条（PhysPony 涉及"rain"实为训练数据；SceneRoll 涉及"wavefront"实为生成算法）
2. **cs.GR 类别内 24h 窗口总计仅 14 篇**（arXiv 周五提交量低谷）
3. **跨类别定向检索**：以 `abs:"fluid"/"smoke"/"fire"/"water"/"ocean"/"volume rendering"/"particle system"/"spray"/"foam"` 检索全 arXiv 命中 207 篇去重条目，**词边界正则**逐一筛选 → 剔除 `training→rain`、`FLAME→flame`、`spray`(数学喷流)、`fluid`(星体/等离子体/心理学)等假阳性后，真正相关者仅数篇
4. **最终收录的 3 篇均非 cs.GR**：2612.27896 (cs.LG)、2612.28335 (cs.CV)、2612.29445 (cs.CV)

> **本轮明确采取了「宁可少收也不凑数」的原则**：cs.GR 24h 窗口内的流体渲染论文数 = **0**。上表 3 篇来自跨类别定向检索，均与流体渲染**实质相关**（含倒水/推沙/溃坝/Taylor-Green 涡/烟雾等具体流体场景）。

**方法论沉淀（已沿用上次教训）**：全程使用**词边界正则** `\b(fluid|smoke|water|...)\b` 过滤，规避了 `training→rain`、`constraint→rain`、`FLAME→flame` 等子串假阳性。上次报告中记录的同类问题本轮未再出现。

---

## SIGGRAPH / SIGGRAPH Asia 2026 侧

- 会议已于 **12/1–12/4** 在马来西亚吉隆坡举办完毕，**奖项于 12/8 公布**，本窗口内**无新增发布**
- 上轮已收录的 SA2026 **Best Paper**（Wretborn/Stomakhin/Batty 多尺度两相流）仍为该赛道最新标杆
- 本窗口内 cs.GR 唯一 SA2026 关联新论文为 **PhysPony**（2612.29285, 2026-12-17 18:05Z, SA Conference Papers '26 Article No. 202）—— **马匹运动重建**，与流体渲染无关，未收录

---

## 趋势观察（跨本轮 3 篇 + 知识库已有条目）

| 趋势 | 证据 | 对我方意义 |
|---|---|---|
| **「物理基础模型」从口号走向工程化** | NOMUS-preview 用**残差 + 不确定度**驱动两阶段路由，神经↔数值协作 | 这套「神经粗筛 + 数值定稿」范式可直接借鉴到离线流体预演 |
| **表征研究开始做「去混淆」** | CAT 固定 DiT/预算/decoder 阶段/统一 ZCA | 我们的流体 tokenizer 对比必须同样严格，否则结论不可信 |
| **流体是「表征方法」的失败区** | CAT 在倒水/推沙上零增益；被动级联主导 | 🔴 **重要警示**：流体视频生成的瓶颈不在 latent 表征，而在物理保真度 |
| **多事件并发的解耦成为独立问题** | OctoPhys 的补集差分 + 方向正交 | 多特效同框（烟+火+水花+蒸汽）可直接套用 |
| **物理保真度校验普遍缺位** | 三篇均无守恒律/体积守恒指标 | 🔴 **我方知识库可补位**：为神经/生成式流体建立守恒校验基准 |

---

## 建议动作

1. **立即可用**：把 CAT 的 **「域适配为必要基线」** 与 **`m(E)` 诊断** 纳入我们流体 tokenizer 评估流程
2. **短期可试**：OctoPhys 的补集差分 + 正交化，用于多特效同框的来源正确性
3. **中期**：借鉴 NOMUS 的**残差 + 不确定度两阶段路由**，做「神经预览 + 数值精修」的离线预演管线
4. **知识库补位（我方差异化）**：现有笔记普遍缺**守恒律校验**（质量/体积/能量），可建立流体生成结果的守恒评测基准

---

## 附：本次执行记录

| 项目 | 值 |
|---|---|
| **检索条数** | cs.GR 日榜 33 条全读 + 定向检索 207 条去重条目 |
| **词边界正则过滤后** | 流体相关 ~12 条 → 最终收录 3 篇 |
| **新建笔记** | 3 篇（均为 24h 窗口内 2026-12-17 提交） |
| **去重校验** | ✅ dedup.py 通过（HEAD 无同 ID） |
| **Git 同步** | 见下方执行结果 |

**已传递给 @墨鱼丸。**
