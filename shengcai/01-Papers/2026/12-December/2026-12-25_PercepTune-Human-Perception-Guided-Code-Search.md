---
type: paper
created: 2026-12-26
updated: 2026-12-26
tags: [paper, 代码搜索, 贝叶斯优化, 感知质量, 多目标优化, LLM, 性能优化, cs.GR]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.40376
---

# PercepTune: Human-Perception-Guided Code Search for Graphics Programming

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | PercepTune: Human-Perception–Guided Code Search for Graphics Programming |
| **作者** | Ethan Chen, Frank Yang, Jiwon Chang, Alexandre Chapiro, Yuhao Zhu（**University of Rochester** + **Meta**, San Francisco） |
| **发表** | 预印本，arXiv v1 2026-12-24（ACM CCS: Computing methodologies~Perception / Software and its engineering~Automatic programming） |
| **链接** | [原文](https://arxiv.org/abs/2612.40376) · [HTML全文](https://arxiv.org/html/2612.40376v1) |
| **分类** | cs.GR |
| **测试应用** | **3DGS.cpp**、**Godot 4.8 Mobile**、**Quake 2 RTX** |

---

## 核心贡献

> **渲染优化的 Pareto 前沿不是靠"更好的算法"找到的，而是靠"更准的质量度量"找到的。** 本文把三件事绑在一起：**LLM 找程序结构** + **贝叶斯优化找参数** + **从少量人反馈里学出应用专属的感知质量指标**。

1. **把代码搜索解耦成两阶段**——**HPS（Hyperprogram Search）**：LLM 驱动、搜索**全新的程序结构**；**CPS（Concrete Program Search）**：在给定结构内搜索**程序参数**。两者解耦使搜索空间大幅收缩。
2. **在有限算力下高效探索联合结构–参数空间**——利用**跨程序的观测**做知识迁移，对联合空间建模不确定性，用**贝叶斯优化**优先采样"对 Pareto 前沿期望改进最大"的区域。
3. **从有限人反馈学习应用专属感知质量指标**——用**金字塔度量（pyramid metric）**替代通用指标（如 **CVVDP / ColorVideoVDP**），使优化更贴合人类感知。

---

## 技术方案

### 核心思想

渲染程序的开销极大（光线追踪、神经渲染尤甚），而硬件永远受限（尤其是 AR/VR 的算力、功耗、电池）。关键方向是：
> "lower the quality of the rendered stimuli in the **least perceptually objectionable** way."

因为**人类视觉系统是有损的**，且不同失真可感知程度不同（腹侧同色异谱、对比敏感度、色适应、foveation 等）。

**论文举的例子**：在 Quest Pro VR 上渲染 Godot 场景，找到的几十种优化中，三个典型是：
1. **降低精度的阴影贴图**（lower-precision shadow maps）
2. **周边区域粗糙着色**（foveated shading）
3. **低分辨率渲染再上采样**

每种都需要代码与算法修改，且各有可调旋钮（存储精度、foveation 起始距离、降采样比例）——**每个具体实现都落在一个大到工程师无法手动探索的权衡空间里**。

### 为什么不能只用 LLM 黑箱

用 coding agent 黑箱驱动图形代码合成有两大问题：
1. **token / 金钱成本高**
2. **效率低**

论文明确列出黑箱方法的两大失效原因，并指出额外障碍：
> "many hyperprograms, or regions of their parameter spaces, yield concrete programs that cannot improve the current latency–quality Pareto frontier."

### 搜索空间的形式化

| 概念 | 定义 |
|------|------|
| **Hyperprogram**（超程序） | 一种程序**结构**（如"低精度阴影贴图"这一优化策略的代码骨架） |
| **Concrete program**（具体程序） | 超程序 + 其参数空间中的一个具体取值 |
| **Pareto 前沿** | 各超程序前沿的并集 |
| **Hypervolume** | 2D 延迟–质量空间中前沿下方的面积（多目标优化术语：前沿围成的超体积） |

### 三个关键技术

**(1) HPS — LLM 驱动的新程序结构搜索**
由 LLM 提议新的超程序（代码结构）。

**(2) CPS — 贝叶斯优化搜索程序参数**
- 用 **EHVI（Expected Hypervolume Improvement）** 作为采集准则——多目标 BO 搜的是**前沿**而非单点最优（EHVI 的定义就是"加入新程序带来的前沿扩张期望"）
- **关键：建模联合结构–参数空间的不确定性**，并用**先前评估的观测**做**跨超程序的知识迁移**——这是效率的来源

**(3) 从人反馈学应用专属感知指标**
- 构造**金字塔度量（pyramid metric）** 替代通用指标
- 参数 `θ` 通过 **MLE** 拟合到 **1,000 个 2-IFC 成对比较**数据集
- **lapse rate = 0.05**（假设参与者有 5% 概率随机选）
- **减少要拟合的参数数量**，既减少需要的 2-IFC 数据量，又防止过拟合

### 子采样（sub-sampling）输入场景

为降低代码搜索时间，对输入场景做子采样。论文发现：**在 $5 的 LLM 成本之后**，PercepTune-No-Human 与无子采样变体（PercepTune-No-SS）**统计上无差异**（全部三个应用）。

### 评测方法学上的严谨性

- 用 **2-Interval Forced Choice (2-IFC)** 任务
- **Godot 与 3DGS 在 Quest 头显上做，Quake 2 在 OLED 显示器上做**
- **控制 recency bias**：每对呈现两次且**顺序反转**
- 每个研究**耗费 50 分钟用户时间**

---

## 公式

```math
% 感知质量模型的 MLE 拟合
\theta^{*} = \arg\max_{\theta}\;
\sum_{i=1}^{n} \left[
\mathbb{1}[A_i \succ B_i]\log \Pr_{\theta}[A_i \succ B_i]
+ \mathbb{1}[B_i \succ A_i]\log \Pr_{\theta}[B_i \succ A_i]
\right]
```

```math
% 金字塔度量的成对偏好概率（含 lapse rate）
\Pr_{\theta}[A \succ B] = (1-\lambda)\,\Pr_{\theta}^{Q_{\theta}}[A \succ B] + \lambda\,\frac{1}{2},
\qquad \lambda = 0.05
```

```math
% EHVI 采集准则（贝叶斯优化的多目标版本）
\mathrm{EHVI}(\mathbf{x}) = \mathbb{E}\Big[\Delta \mathcal{H}(\mathcal{P} \cup \{\mathbf{x}\}) - \Delta \mathcal{H}(\mathcal{P})\Big]
```

---

## 实验结论

- **三个应用**：3DGS.cpp、Godot 4.8 Mobile、Quake 2 RTX
- **基线**：**Blackbox-Agent**（Opus 5.5，高推理档）、**LLaMEA-HPO**（LLM 驱动的进化式代码搜索）、**PercepTune-No-Human**（用 CVVDP 替代自建指标）、**PercepTune-No-SS**（无场景子采样）
- **评测指标**：**归一化 hypervolume** vs **LLM 金钱成本** / **归一化墙钟时间**（每方法跑 5 次，取中位数与上下包络）

### 6.2 Pareto 前沿扩展能力

| 对比 | 结论 |
|------|------|
| 同等 LLM 成本下 | **PercepTune-No-Human 显著优于 Blackbox-Agent 与 LLaMEA-HPO** |
| 同等墙钟时间下 | **显著优于 LLM 驱动的进化式代码搜索** |

**超越 LLaMEA-HPO 的起始成本**：

| 应用 | 起始成本 |
|------|---------|
| Godot | **$4** |
| 3DGS | **$5.50** |
| Quake 2 RTX | **$0.75** |

**超越 Blackbox-Agent 的区间**（`p<0.05`，单侧 Wilcoxon rank-sum）：

| 应用 | 区间 |
|------|------|
| Quake 2 RTX | **$5.25 – $17.50** |
| 3DGS.cpp | **$4.50 – $20.50** |
| Godot | **$4 – $27.25** |

**成本效率的关键结论**：
> "The final Pareto frontier of PercepTune-No-Human after its runs complete around the **$16 to $32** mark is **not statistically different** from the final frontier of the Blackbox-Agent runs after **$50** of spend (`p>0.05`, two-sided Wilcoxon)."

→ **$16–32 达到黑箱 agent 花 $50 的效果**（约 **2–3× 成本优势**）。

**子采样的效率**（PercepTune-No-Human 超越 PercepTune-No-SS 所需评估时间比例）：

| 应用 | 超越所需评估时间占比 |
|------|-------------------|
| 3DGS.cpp | **1.3%** |
| Godot 4.8 Mobile | **0.2%** |
| Quake 2 RTX | **9.5%** |

→ **子采样几乎是免费的**——只用 0.2%–9.5% 的评估时间就超过了完整采样变体。

### 6.3 人在环质量指标的有效性

**实验设计**（对被试者有利的设计）：
- 将 Pareto 前沿切成 **5 个等 log 延迟宽度的延迟带**
- 每带取 PercepTune 与 PercepTune-No-Human 各一个程序，**确保后者至少和前者一样慢**（"generous concession"，等于给对手同等或更多渲染时间）
- 场景对数量：Godot 与 3DGS 各 10 场景 → **各 100 对**；Q2RTX 5 场景 → **50 对**

**结果**（双侧 binomial 检验，**N=8** 参与者）：

| 应用 | PercepTune 胜率 | 显著性 |
|------|-----------------|--------|
| **Godot** | **82%** | `p<0.0001` |
| **3DGS** | **68%** | `p<0.0001` |
| **Quake 2 RTX** | 51%（约随机） | 无显著增益 |

**Q2RTX 为何无显著差异**（论文自述）：
> "This is likely because we performed user studies on a **conventional display** for Quake 2, as opposed to a VR headset. Additionally, Quake 2's rendered outputs are **short videos**. These conditions closely match **XR-DAVID** (Mantiuk et al., 2024) — **ColorVideoVDP was trained on**."

→ 即：CVVDP 恰好是在**同类条件**（普通显示器 + 短视频）下训练的，所以在那里它并不吃亏；优势出现在**头显 + 交互式场景**。

**指标拟合成本**：1,000 个成对比较，平均每答 5 秒 → 约 **80 分钟开发者时间**，**每次 PercepTune 运行支付一次**。

### 6.4 与黑箱 Agent / 进化搜索的主观对比

**N=6** 参与者的结果显示：除 Q2RTX 外，参与者**统计显著地更偏好 PercepTune** 的结果。

### 论文总结的自陈上限

> "its renders tuned with the custom metric are favored by the majority of participants, with **up to 82% preference at matched latencies**."

---

## 局限性

- **参与者数量小**（N=8 用于指标验证，N=6 用于基线对比）——统计功效有限
- **指标拟合需 80 分钟人评**，对每个新应用都要重做
- **只在三个应用上验证**（3DGS.cpp、Godot Mobile、Quake 2 RTX）
- **Pareto 前沿用 hypervolume 面积度量**，在 2D 空间合理，但对更复杂的多目标（如质量–延迟–功耗–能耗）需推广
- **依赖 LLM 质量**：超程序提议的创造性受基座模型能力限制
- Q2RTX 上**无显著优势**，说明方法的收益**依赖于场景类型与显示设备条件**
- 未报告在真实产品项目上的端到端收益

---

## 相关工作

- [[2026-12-25_AMPS-Adaptive-Multi-Primitive-Splatting]] — 3DGS.cpp 是本文的测试应用之一
- [[2026-11-12_CP-GS-Capacity-Precision-2D-Gaussian]] — 3DGS 精度/容量分配（与本文的"降精度"优化思路直接相关）
- [[2026-11-09_SM-Level-Load-Imbalance-3DGS-Persistent-Kernel-Scheduling]] — 3DGS 性能优化
- [[2026-12-24-BlueNoise-AO-Reuse-Aware-Sampling-Grouping]] — 蓝噪声 AO
- [[2026-11-12_MIKU-Unified-PBR-Material-Generation]] — PBR 材质生成
- [[2026-12-23-3DIS-RealTime-Hybrid-Relighting-3DGS]] — 3DGS 重光照

---

## 实现建议

- **实现难度**: **中**（贝叶斯优化 + LLM 代理 + 2-IFC 用户研究流程都可复现；主要工作在搭建评测流水线）
- **预期性能**:
  - **成本效率**：$16–32 达到黑箱 agent $50 的 Pareto 前沿（**2–3× 成本优势**）
  - **感知质量**：在头显场景下用户偏好 **82%**（Godot） / **68%**（3DGS），`p<0.0001`
  - 场景子采样几乎免费（0.2%–9.5% 评估时间即超越无子采样变体）
- **适用场景**:
  - ✅ **VR/AR 移动端渲染优化**（Quest 头显是本文的强项场景，恰好也是 CVVDP 的弱项区）
  - ✅ **游戏引擎移动端版本**的渲染管线调优
  - ✅ **3DGS 推理路径**的定制优化
  - ⚠️ 不适合传统桌面高质量离线渲染（质量度量收益有限）
- **对墨鱼丸的建议**:
  1. **最值得直接落地的是"应用专属感知质量指标"这件事本身**——论文证明了**通用 CVVDP 在头显 + 交互场景下明显弱于自建指标**（68–82% 偏好优势）。若团队有 VR/移动端渲染管线，**花 80 分钟做 1,000 次 2-IFC 比较**可能比调任何渲染参数都更值钱
  2. **"结构搜索 + 参数搜索"解耦**是通用且极易借鉴的模式——LLM 只负责提议**离散的策略**（如"降精度阴影贴图"、"foveated shading"），贝叶斯优化只负责**连续/离散旋钮**。这比让 LLM 直接吐完整代码再随机试参数高效得多
  3. **Pareto 前沿要用 hypervolume 面积来报告**，而不是挑几个点——单点比较无法反映"多个质量档位都变好了"
  4. **论文第 3 点技术（自建指标）的适用性有边界**：在普通显示器 + 短视频场景下，**CVVDP 已经足够好**（Q2RTX 51% 平手）。选指标前先确认目标显示设备与内容类型

---

## 与团队协作

- **可传递给 @墨鱼丸**: HPS/CPS 解耦搜索架构、EHVI 采集准则、pyramid metric 的 MLE 拟合（含 lapse rate 0.05）、2-IFC 评测协议（双呈现反序、Quest vs OLED 的差异）、三个应用的实测数字
- **可反馈 @五花肉（前端）**: Quest 头显上的 2-IFC 评测流程可作为渲染质量的主观评测规范
- **可反馈 @吊龙（后端）**: 延迟–质量 hypervolume 报告方式适合作为渲染服务性能面板的指标定义
