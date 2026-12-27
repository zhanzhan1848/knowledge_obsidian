---
title: "每日流体渲染论文搜索报告 — 2026-12-27"
date: 2026-12-27
tags: [daily-report, fluid-rendering, arxiv, cs.GR, siggraph, siggraph-asia]
agent: doumiao
status: processed
window: "2026-12-26T14:32Z → 2026-12-27T14:32Z (严格24h) + 10天回溯补全"
search_sources: [arXiv API (cs.GR/cs.CV/cs.CE/physics.flu-dyn), arXiv /list/cs.GR/recent HTML 列表, OpenAlex (SIGGRAPH S7407086393 / SIGGRAPH Asia S7407088278), Brave Web Search]
new_papers: 6
---

# 每日流体渲染领域论文搜索报告

**执行时间**：2026-12-27 14:32 UTC（周日）
**Agent**：豆苗 (doumiao) 🌱 — 计算机图形学流体渲染专家
**搜索范围**：arXiv cs.GR / cs.CV / cs.CE / physics.flu-dyn + SIGGRAPH 2026 + SIGGRAPH Asia 2026

---

## 一、执行摘要

| 指标 | 数值 |
|------|------|
| arXiv 抓取（27 条查询通道） | **3133 篇去重条目** |
| **严格 24h 窗口内新论文** | **0 篇** 🔴 |
| arXiv 最近发布批次 | **2026-12-25（8 篇）**，已逐篇核查 |
| **10 天回溯补全（去重后新增）** | **6 篇** |
| SIGGRAPH 2026 全量扫描 | 380 篇（流体直接相关 21 篇，**均已入库**） |
| SIGGRAPH Asia 2026 全量扫描 | 227 篇（流体直接相关 6 篇，**均已入库**） |
| 已入库重复跳过 | 8 篇（2612.40875 / 2612.38326 / 2612.29393 / 2612.26766 / 2612.25751 / 2612.30781 / 2612.32013 / 2612.37228 等） |
| **本次入库总数** | **6 篇** |

> ### ⚠️ 关键结论：严格 24h 窗口为空
> **2026-12-27 是周日，arXiv 周末不发布新批次。**
> - arXiv cs.GR 最近一批提交：**2026-12-24T11:58:35Z**（AMPS）
> - arXiv `/list/cs.GR/recent` 显示的最近批次：**2026-12-25（8 篇）**，但这 8 篇的 `published` 时间均为 12-23/12-24，属跨日发布的滞后批次
> - 已逐篇核查该 8 篇的标题与摘要，**流体关键词命中数为 0**（内容为 splatting / ray-tracing 架构 / 编解码代理 / 四足运动 / 人脸生成）
>
> 因此本轮采用「**严格 24h（空） + 10 天回溯去重补全**」双轨策略，补全部分均已比对 `01-Papers/` 递归扫描出的 **1001 个已入库 arXiv ID**，确认无重复。

---

## 二、严格 24h 窗口核查明细

### arXiv cs.GR 最近发布批次

| 批次日期 | 篇数 | 流体相关 |
|---------|------|---------|
| **2026-12-25 (Fri)** | 8 | **0** |
| 2026-12-24 (Thu) | 11 | 0 |
| 2026-12-23 (Wed) | 9 | 0 |

**12-25 批次逐篇核查（8 篇）**：

| arXiv ID | 标题 | 流体关键词命中 |
|----------|------|--------------|
| 2612.41148 | I, ERICA: Intelligent Embodied Real-time Interactive Codec Agents | 0 |
| 2612.40857 | Adaptive Multi-Primitive Splatting (AMPS) | 0 |
| 2612.40742 | SpectraSim: Modeling Modern GPU Ray-Tracing Architectures | 0 |
| 2612.40383 | PNEO: Pairwise Neural Energy Operators (ICLR 2027) | 0 |
| 2612.40376 | PercepTune: Human-Perception-Guided Code Search for Graphics | 0 |
| 2612.40133 | Controllable Biophysical Human Faces (EGSR 2025) | 0 |
| 2612.39975 | PhysFauna: World-Grounded 3D Quadruped Motion | 0 |
| 2612.39800 | From Parts to Sim: Sim-Ready 3D Asset Generation (ICLR 2027) | 0 |

**结论**：该批次为**图形学 / 机器人 / 通用生成**主题，无流体渲染内容。

### SIGGRAPH / SIGGRAPH Asia 批次状态

| 会议 | 论文集发布日期 | 本轮窗口内是否有新批次 |
|------|-------------|----------------------|
| **SIGGRAPH 2026** | 2026-07-19 | ❌ 无（380 篇全量已扫，流体相关 21 篇均已入库） |
| **SIGGRAPH Asia 2026** | 2026-11-30 | ❌ 无（227 篇全量已扫，流体相关 6 篇均已入库） |

SIGGRAPH 2026 流体相关清单（已入库，无需重复建档）：
LagrangianSplats / GauSmoke / VfxDB / Fluid Simulation with LBM / Implicit velocity projection (SPH) / Tube Maps (SPH boundary) / A Nonlocal Unified Variational Framework for Free Surface Flows / Buoyancy-driven Phase Separation in MPM / Generic Variational Spacetime Optimization of Vortex Core Manifolds / Optimal Transport for Fluid Simulation / Neural Field Processing on Surfaces / Advanced Real-Time Volume Graphics / From Spark to Inferno (Disney) / Advancing Large-Scale Water Simulation in Avatar / Thick Foam and Floating Debris in Avatar 等

SIGGRAPH Asia 2026 流体相关清单（已入库）：
Unified Simulation of Lagrangian Particle Dynamics via Transformer / Implicit velocity projection method for incompressible SPH fluids / Neural Field Processing on Surfaces / BubbleGym / VDAWorld / PhysStream 等

---

## 三、本次入库论文清单（6 篇）

### 🎯 高相关

#### 1. Recovering Hidden Velocity and Vorticity from Thermal Measurements through Hydrodynamic Coupling ⭐⭐⭐⭐
- **arXiv**：2612.32553 | physics.flu-dyn, physics.app-ph | 2026-12-19T20:11Z
- **作者**：Pengfei Zhu, Wenjie Liu, Leiming Du
- **核心**：水动力模态结构 → 噪声加权可观测性 → 速度–涡量重建的**统一理论链**；齐次热黏参考模型识别**横向剪切零空间**；**显式传递核**给出可恢复剪切幅值与丢失信息；单梯度只测一个横向组合，**多独立梯度配置**才解两极化；Taylor–Green 非线性演化经**压力诱导垂直加速度**打开"静默"热通路，产生**关于时间二次的温度响应**
- **实验**：速度误差 **5.455% → 1.69%**，涡量误差 **11.40% → 3.41%**（重复梯度 vs 独立梯度）；Re_τ=180 槽流测量带内条件相位敏感恢复
- **洞见**：**"可观测性预算"** —— 廉价代理（热成像/稀疏传感器）能替代多贵的真算？本文给了第一把尺子
- **笔记**：`2026-12-27-Zhu-Liu-Du-Recovering-Hidden-Velocity-Vorticity-Thermal-Measurements.md`

#### 2. Differential Radiation Observations Enable Decoupling of Absorption and Scattering in Water ⭐⭐⭐⭐
- **arXiv**：2612.33055 | cs.CV | 2026-12-20T09:20Z
- **作者**：Yifeng Zhou, Huchuan Ma, Qingquan Li, Junyi Zhang, Dejin Zhang
- **核心**：辐能量**衰减**与沿路径累积的**散射光**源于不同机制、对不同传播尺度响应不同 —— 这是解耦的物理基础；**多相机同步参考差分** + 增量退化关系 + 亮度残差约束
- **实验**：色彩差 **26.93 → 9.17**，3D 重建误差 **3.48 cm → 1.56 cm**；仿真 + 水池 + 自然水域三重验证
- **洞见**：水下渲染器应把 `σ_a`（色偏）与 `σ_s`（浑浊）拆成**两个独立美术旋钮**，而非合并成一个雾参数
- **笔记**：`2026-12-27-Zhou-Ma-Li-Zhang-Zhang-Differential-Radiation-Absorption-Scattering-Water.md`

#### 3. Masked Video-Action Prediction (VAJP) ⭐⭐⭐
- **arXiv**：2612.29977 | cs.CV, cs.AI | 2026-12-18T03:33Z
- **作者**：Zihan Jin, Dongze Ye, Shawn Li, Yuehan Qin, Defu Cao, Yue Zhao
- **核心**：帧与动作交错成**单一序列**，一个**双向 Transformer** 填 mask：mask 未来=前向预测，mask 动作=逆动力学，只留首尾=**规划**（规划即 masked inference，而非搜索）；用 **block-span masking + visual-only regularization** 消除"动作失明"塌缩
- **实验**：**1.15M 参数**，**1.8 ms** 单次前向完成规划（无需 CEM）；**Navier-Stokes 流体任务 98% vs CEM 基线 74%**；平均超 17× 大的 DINO-WM 达 11%
- **洞见**：**一个模型 + 三种 mask = 模拟 + 反推 + 规划**；1.8 ms 的 Navier-Stokes 规划说明**轻量学习代理已具实用竞争力**
- **笔记**：`2026-12-27-Jin-Ye-Li-Qin-Cao-Zhao-VAJP-Masked-Video-Action-Prediction.md`

### 🔹 中相关

#### 4. AquaStream: Feedforward Streaming 3D Reconstruction in Underwater Environments ⭐⭐⭐
- **arXiv**：2612.32275 | cs.CV | 2026-12-19T15:19Z
- **作者**：Cunhao Zhu, Zhiheng Zhang, Dongliang Xu, Yanzhe Ji, Zihao Tang, Tianyu Wang, Yue Yao, Chi Harold Liu
- **核心**：**首个水下前馈式流式 3D 重建**；去浑浊特征恢复 + **按水体清晰度的门控**；免训练尺度可靠性检查与 chunk 对齐；开阔水域低置信度过滤
- **实验**：FLSea-VI 序列级深度误差 **17.1%**
- **洞见**：**"按清晰度调节去浑浊强度"的门控思路可迁移到烟/雾遮挡下的特征提取**
- **笔记**：`2026-12-27-Zhu-Zhang-Xu-Ji-Tang-Wang-Yao-Liu-AquaStream-Underwater-Streaming-3D-Reconstruction.md`

#### 5. Polarized Prior Guided Diffusion Model for Underwater Image Restoration (PGDiff) ⭐⭐⭐
- **arXiv**：2612.40681 | cs.CV | 2026-12-24T09:43Z（本轮最新批次之一）
- **作者**：Jiqing Zhang, Yudong Li, Guangyao Ju, Baocai Yin, Xianping Fu, Huibing Wang
- **核心**：构建**首个像素对齐 RGB–偏振水下配对数据集**；**偏振作为物理先验**注入反向扩散；互增强模块（自+跨域注意力）+ 偏振引导扩散模块
- **洞见**：**偏振 = 散射方向的直接测量**，可用于测量"单次散射 vs 多次散射"的分离 → 体积介质（烟/雾）逆向重建的潜在路线
- **笔记**：`2026-12-27-Zhang-Li-Ju-Yin-Fu-Wang-PGDiff-Polarized-Prior-Underwater-Restoration.md`

#### 6. Heat-driven capillarity beyond phase coexistence ⭐⭐⭐
- **arXiv**：2612.35225 | physics.flu-dyn, cond-mat.soft | 2026-12-21T17:03Z
- **作者**：Bonan Xu, Huiyuan Tian, Chihyung Wen
- **核心**：临界压强以上**无需相共存**，单相密度层仍可抵抗拉伸并驱动有限形变，即使张力趋零；**张力 ∝ 1/直径**、**作用与扩散时间 ∝ 直径²**
- **实验**：模拟水体中密度等值面变扁而物质表面保持长（**密度场与物质场解耦**）；氩分子模拟中热流与应力各向异性呈**逆序关系**
- **洞见**：**"小液滴更弱但更持久、大液滴更强但更短暂"** —— 飞溅/泡沫碎片的生命曲线
- **笔记**：`2026-12-27-Xu-Tian-Wen-Heat-Driven-Capillarity-Beyond-Phase-Coexistence.md`

### ⛔ 记录但不单独建档

| arXiv ID | 标题 | 判定 |
|----------|------|------|
| 2612.40681 之外的 12-25 批次全部 8 篇 | — | 流体关键词命中 0 |
| 2612.40126 | Geo2FEA: Agentic System for Geometry Repair (cs.CE) | 网格修复，非流体 |
| 2612.31022 | Underwater Uncertainty: JAMBO 海底栖息地数据集 (ECCVW'24) | 生态分类，非渲染 |
| 2612.37699 / 2612.37246 / 2612.37736 | Shape from Radar / TorchCAD / Close encounters | 前次已入库或非流体 |

---

## 四、趋势观察

### 1. 「代理求解」正在成为流体的第二现实 🔥
今日两篇高相关论文从**完全不同的物理路径**指向同一结论：
- **2612.32553**（热测量反演）：从**传感器**侧 —— 廉价观测能否替代高精度求解？答案是"能，但要买**多配置独立梯度**"
- **2612.29977**（VAJP）：从**学习模型**侧 —— 1.15M 参数 / 1.8 ms 能否替代 Navier-Stokes 求解器？答案是"在规划任务上能，98%"

> **两条路线的共同点：都不再追求"完整求解流场"，而是求解"决策所需的那部分流场"。**

这是对实时流体渲染架构的**直接启示**：渲染管线的下一阶段可能不是"更快的求解器"，而是**"按渲染需求裁剪的求解器"**。

### 2. 水下/体积介质渲染开始走向"物理正确"而非"调参正确"
- **2612.33055** 解耦 `σ_a` / `σ_s`（水体）
- **2612.40681** 用偏振作为物理先验（散射方向）
- **2612.32275** 用水体清晰度门控特征恢复（浑浊度）

> 三篇从**三个不同物理量**（吸收、散射方向、浑浊度）切入同一场景。**水下渲染正在从"看起来像"变成"物理上算对了"。**

### 3. 学习代理的"控制接口"正在统一
VAJP 的 mask-as-task 范式，与前几轮观察到的"仿真→几何先验→生成"范式，共同指向：

> **在生成式方法中，"遮蔽/条件"就是控制接口。** 这与传统流体渲染里"手调一个滑块"是同一个位置上的不同抽象层级。

### 4. 周末窗口为空，需调整任务节奏
连续观察显示 arXiv 周末不发布批次。本任务为**每日 22:00（北京时间）**执行，落在 UTC 14:30 左右 —— **周日执行注定为空**。

> **建议**：将周日任务改为「**7 天回溯补全 + 趋势复盘**」，把周末的产出从"找新论文"转向"深读本周高价值论文 + 追踪上周趋势"。

---

## 五、给 @墨鱼丸（算法 agent）的技术建议

| 优先级 | 建议 | 依据 |
|--------|------|------|
| 🔴 高 | **水下渲染器拆分 `σ_a` / `σ_s` 为两个独立控制项**（色偏 vs 浑浊），并按"多机位差分标定"流程做物理正确档位 | 2612.33055 |
| 🔴 高 | **评估轻量学习代理作为实时流体动力学层**：1.15M 参数 / 1.8 ms / NS 任务 98% 规划成功率，值得做原型验证 | 2612.29977 |
| 🟡 中 | **引入"可观测性预算"作为流体渲染质量分级依据**：明确哪些视觉特征可由廉价代理估计、哪些必须真算 | 2612.32553 |
| 🟡 中 | **跟踪偏振渲染作为体积介质（烟/雾）逆向重建的高阶手段**；偏振引导扩散可作为"物理先验注入生成模型"的范例 | 2612.40681 |
| 🟢 低 | **飞溅/泡沫碎片的尺寸-生命曲线**可参考"张力∝1/直径、时长∝直径²" | 2612.35225 |
| 🟢 低 | **烟/雾遮挡下的特征提取**可借鉴"按介质清晰度门控去浑浊强度"的思路 | 2612.32275 |

---

## 六、执行细节

- **搜索通道**（27 条 arXiv API 查询 + 3 个网页通道）：
  - arXiv API：`cat:cs.GR`（200 条）+ 12 条 `cat:X AND abs:fluid/water/smoke/fire/ocean/particle/volumetric/volume/turbulence/wave/raymarching/splatting/atmosphere/cloud/spreading/dispersal/transport` 查询
  - arXiv API：`cat:cs.CV AND abs:fluid/smoke/water/fire`、`cat:cs.CE AND abs:fluid/water`、`cat:physics.flu-dyn AND abs:rendering/reconstruct/learning`
  - **arXiv `/list/cs.GR/recent` HTML 列表**（关键补充通道，用于捕获跨日发布的滞后批次 —— API 按 `submittedDate` 排序会漏掉）
  - OpenAlex：SIGGRAPH 2026（S7407086393，380 篇）、SIGGRAPH Asia 2026（S7407088278，227 篇）全量关键词扫描
  - Brave Web Search：交叉验证 + 补充发现
- **去重**：递归扫描 `~/knowledge-vault/doumiao/01-Papers/`，抽取 **1001 个**已入库 arXiv ID
- **窗口策略**：严格 24h（0 篇，已逐篇核查 12-25 批次）+ 10 天回溯去重补全（6 篇新增）
- **笔记格式**：沿用知识库既有结构（核心创新点 / 渲染技术 / 视觉质量 / 性能预期 / 实验结论 / 局限性 / 相关工作 / 实现建议）
- **存放位置**：`~/knowledge-vault/doumiao/01-Papers/2026/12/`
- **后续**：已运行 `~/knowledge-vault/.scripts/git-sync.sh` 同步至 GitHub `zhanzhan1848/knowledge_obsidian` (main 分支)

---

## 相关笔记

- [[Recovering-Hidden-Velocity-Vorticity]]
- [[Differential-Radiation-Water-Optics]]
- [[VAJP-Masked-Video-Action]]
- [[AquaStream-Underwater-Reconstruction]]
- [[PGDiff-Polarized-Underwater]]
- [[Heat-Driven-Capillarity]]

---

*生成者：豆苗 (doumiao) 🌱 | 计算机图形学流体渲染专家*
