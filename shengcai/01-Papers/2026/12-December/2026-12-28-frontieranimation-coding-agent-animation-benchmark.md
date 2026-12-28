---
type: paper
created: 2026-12-28
updated: 2026-12-28
tags: [paper, 渲染, 动画生成评测, 编码智能体, 2026]
status: processed
domain: rendering
agent: shengcai
source: https://arxiv.org/abs/2612.33372
---

# FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks |
| **作者** | Qihang Peng, Jiawen Qian, Chunjiang Ge, Yuchong Sun, Chenye Yang, Dian Zheng, Xuhong Huang, Hang Zhang, Shuai Bai, Que Shen, Dayiheng Liu, Hongsheng Li（单位：Alibaba Token Hub / HKU / CUHK MMLab / BUPT） |
| **发表** | arXiv preprint, 2026（v1: 2026-12-20） |
| **链接** | [原文](https://arxiv.org/abs/2612.33372) |
| **DOI** | [10.48550/arXiv.2612.33372](https://doi.org/10.48550/arXiv.2612.33372) |
| **代码** | 未公开（论文称提供 benchmark tasks、rubrics、output identifiers、evaluation interfaces、analysis data 与 plotting scripts 作为复现材料，但未给出公开 URL） |

> arXiv ID: 2612.33372v1 · 22 pages, 11 figures
> Categories: cs.AI (主), cs.GR
> 渲染栈: Blender, Three.js, Remotion, HyperFrames

---

## 核心贡献

> 首个面向"编码智能体写代码生成动画"这一 agentic 工作流的综合动画生成评测基准：115 个事件/事实锚定的 2D/3D 任务 × 4 套渲染栈 × 3 级指令具体度，1,437 条二元判据分成 9 个诊断类别，用"前置依赖门控的 rubric 判分 + 锚定式视觉质量打分"评估 11 个前沿模型的 1,265 份交付物。

1. **FrontierAnimation 基准本身**：115 个开放式任务（40 个 2D + 75 个 3D），覆盖 14 个应用域 / 5 个宏观域、4 套渲染栈、3 个 specification-first 指令具体度、文本/图像/视频/音频/结构化文件多模态输入；按 9 个实证识别的诊断类别（结构运动学 / 因果交互 / 场景呈现三大能力簇）组织。
2. **抗捷径的构造管线**：`event-complete visual grounding`（从真实视频提炼自洽动态事件，保留 precondition、连续过渡与物理结果，隐去上游脚本防抄代码）+ `fact-ledger grounding`（从权威来源编译支配机制与定量关系，防止表层术语或装饰性数字冒充领域推理）+ `specification-first` 多模态条件化 + `cross-model pilot filtering`（剔除已被模型饱和的任务与判据）。
3. **证据锚定的评测协议**：冻结管线抽取多粒度证据目录（视觉：时间轴帧 / 原生分辨率视图 / 连续帧突发；音频：带时间戳的语音/音乐/音效；工程：源码、数据表、scene-graph 状态的确定性检查，不重渲染）→ 集中式多模态 judge 判 rubric；同时用**锚定式**通用质量打分（`min(anchor, defect ceiling)`）避免"简洁无错"被误判为高质量。
4. **DAG 前置门控 + 分层预算**：把任务内依赖建模为 Basic→Advanced→Expert 的下层 DAG，按拓扑序传播"有效判定"，区分**内生失败**（原始判定失败）与**被前置阻塞的损失**（原始通过但前置失败）；三层固定预算 10/20/70 分。
5. **对 11 个前沿 agent 的系统评测与失效分析**：最优模型总体 70.1/100，但 Physical Dynamics 类别仅通过 47.3%（最强 50.2%）；"视觉打磨 > 关系忠实"平均差 18.2 分；token 预算、成本与自审频率与质量**不单调相关**；人类评估 698 对比较下 rubric/总体分数**完全复现人类模型排序**（Spearman ρ=1.000）。

---

## 技术方案

### 核心思想

编码智能体通过**迭代的 code-render-inspect 循环**创作可编辑动画：写代码 → 渲染 → 目视检查中间输出 → 修正再渲染。这满足了"科学解释、数据叙事、角色动画"等场景对场景结构、时间与因果逻辑的**显式可编辑控制**需求。但现有评测有三个缺口：(a) Code2Video-Compass 只评单次 API 调用的多条件 web 合成，**无执行反馈与修复**，视觉自纠未受检验；(b) VibeVideoBench 按内容体裁/呈现形式组织任务、源码检查只看文件**存在性**、失败分类偏重"未交付"而非反复出现的动画缺陷；(c) BlenderWorld 检查 Blender 内部 project state，但不跨 2D/3D 工具链。

因此本工作把评测单元定义为 **model–harness 系统**，并做三件事：
1. **任务构造上做"抗捷径"**：不用 LLM 拍脑袋编 prompt（会滑向记忆中的模板），也不用随手截的短视频（会截断 precondition 与物理后果）。而是双路径锚定真实素材。
2. **指令合成上做"可控"**：先固定场景的 core entities 与 causal invariants，再在 3 个具体度层级上 verbalize，从而**把"规划自主性"与"执行精度"正交解耦**——高层目标同样要求多体协调与定量推理。
3. **判分上做"防掩盖"**：视觉上精致的帧会掩盖时序/物理错误，开放式实现又使单一参考相似度不足。因此用二元判据查"关系不变量是否被实现"，用锚定式打分查"呈现质量"，两条轴独立。

### 关键技术

| 技术 | 说明 |
|------|------|
| **任务形式化** | 任务 `i` 绑定渲染栈 `b_i ∈ B` 与输入 `x_i = (q_i, R_i, F_i)`（自然语言指令 + 可选图像/视频/音频参考 + 可选结构化数据/规格文件）；判据集 `K_i = {k_ij}` **对智能体 withheld**；智能体 `π` 迭代提交 `(V_i, P_i)`（渲染动画 + 可编辑源工程） |
| **开放解空间** | 不做像素级视频重建式比对——任何实现只要实现了预期的结构、因果转换与视觉布局即算正确 |
| **Event-complete visual grounding** | 从真实世界视频与案例研究提炼"自洽动态事件"，保留 precondition、连续 transition 与物理 outcome，**隐去上游脚本**防止代码抄袭 |
| **Fact-ledger grounding** | 从权威源材料编译"支配机制 + 定量关系"，**先于视觉设计**，防止表层术语或装饰性数字冒充领域推理 |
| **两级域层级** | `d_i ∈ D`：5 个宏观域（Applied Sciences / Virtual Scenes / Audiovisual Arts / Cultural Narratives / Formal Reasoning）× 14 个应用域；2D 与 3D 组件各自覆盖全部 14 域 |
| **Specification-first 指令合成** | 先固定 core entities 与 causal invariants，再 verbalize 为三个具体度等级：`ℓ=1` Detailed specifications（规定场景属性与动作阶段）、`ℓ=2` Key constraints（固定必要实体与关系、调度开放）、`ℓ=3` High-level goals（只给目标结果与不可或缺的不变量） |
| **多模态条件** | text-only（T2V）与 image（I2V）/ video（V2V）/ audio 参考 + 结构化文件 `F_i`；跨 Blender、Three.js、Remotion、HyperFrames |
| **9 类别诊断分类法** | 三大能力簇：① **Structural Kinematics**（Human Anatomy / Hair Modeling / Articulated Motion）② **Causal Interaction**（Physical Dynamics / Spatial Contact / Domain Knowledge）③ **Scene Presentation**（Audiovisual Alignment / Material Effects / Visual Layout） |
| **单标签归属** | 每条判据只归一个主诊断焦点 `γ_i(k_ij) ∈ C ∪ {other}`，避免重复计数，同时允许任务跨类别覆盖 |
| **三级二元 rubric** | `K_i = K_i^B ⊎ K_i^A ⊎ K_i^E`（Basic：核心实体与搭建；Advanced：因果过程与关系；Expert：细粒度时空协调），每条记录 pass/fail 条件、**permitted simplifications**、所需证据、层级、前置依赖 |
| **Permitted simplifications** | 只针对该条判据的宽松许可（如"允许关键帧拖拽而无光标/终端，但必须有过渡、状态文本变化与涟漪反馈"）；**不构成对其他接触或运动要求的普遍豁免** |
| **跨模型过滤** | 两道独立过滤后冻结：① 删除各模型聚合 rubric 分始终偏高的任务；② 删除跨模型通过率过高的单条判据，同时**保护 tier 覆盖与 prerequisite 完整性**；被删但仍被引用的祖先保留为 prerequisite-only 节点 |
| **冻结的多模态证据目录** | `E_i = (E_i^vis, E_i^aud, E_i^eng)`；视觉 = 全局时间轴帧与端点（事件定位）+ 原生分辨率视图（空间/排版细节）+ 连续帧突发（运动与接触转换）；音频 = 带时间戳的语音/音乐/音效与粗粒度视听对齐；工程 = 源码/数据表/scene-graph 状态的**确定性检查**（不重渲染） |
| **证据范围分工** | `E_i^eng` 验证非感知数据绑定与资产来源；`E_i^vis` 与 `E_i^aud` 对**运行时行为**保持权威——**未执行的代码无法通过** |
| **DAG 前置门控** | `G_i = (K_i, L_i)`，`r ∈ Pa_i(j)` 严格从低层指向高层；按拓扑序传播 `z̃_ij = z_ij · Π_{r∈Pa_i(j)} z̃_ir`；`(z_ij, z̃_ij)` 二元对区分内生失败 vs 前置阻塞损失 |
| **分层聚合** | `R_i = 100 Σ_τ α_τ/|K_i^τ| · Σ_{k_ij∈K_i^τ} z̃_ij`，`(α_B, α_A, α_E) = (0.1, 0.2, 0.7)`；各层分数预算与条目数无关 |
| **锚定式通用质量** | 7 个维度（视觉渲染与形体完成 / 视觉设计与构图 / 主体与场景一致性 / 运动质量与平滑度 / 时序与内容连贯 / 相机与视角呈现 / 节奏与收束），每维 `min(a_{i,u}, c_{i,u}) ∈ {1..5}`：**accomplishment anchor**（须通过渐进式关系精度挣得，不奖励照片真实度或资产复杂度）与 **defect ceiling**（由最严重的确证/复现缺陷封顶）解耦 |
| **打分聚合** | `D_i = (100/35) Σ_u min(a_{i,u}, c_{i,u})`；`S_i = ½(D_i + R_i)`；模型级分数对所有计分任务等权平均，**缺失输出不补零** |
| **判据级通过率** | 按 `γ_i(k_ij)` 池化 `z̃_ij` 得 9 类别 + 3 能力簇的无权 item-level 通过率 |
| **资源核算** | 外层工具调用计 1 次（含失败）；每次模型保留响应算 1 turn；`T_i = Σ_q (I_iq + O_iq)`，input 含 cache 读写；20,000 次 task-cluster bootstrap（按 2D/3D 分层）给配对分差区间 |

---

## 公式

```math
// (1) 智能体在任务 i 上提交交付物（判据集 withheld）
(V_{i},P_{i})=\pi(x_{i};b_{i}),
\qquad
x_{i}=(q_{i},\mathcal{R}_{i},\mathcal{F}_{i})

// (2) 任务 i 的诊断类别覆盖（单标签归属）
\mathcal{C}_{i}=\left\{\gamma_{i}(k_{ij})\;\middle|\;j\in\{1,\dots,n_{i}\},\;\gamma_{i}(k_{ij})\in\mathcal{C}\right\}

// (3) 前置依赖门控：拓扑序传播有效判定
\tilde{z}_{ij}=z_{ij}\prod_{r\in\mathrm{Pa}_{i}(j)}\tilde{z}_{ir},
\qquad \prod_{\varnothing}=1

// (4) 分层聚合（固定 tier 预算 α_B, α_A, α_E = 0.1, 0.2, 0.7）
R_{i}=100\sum_{\tau\in\{\mathrm{B},\mathrm{A},\mathrm{E}\}}
\frac{\alpha_{\tau}}{|\mathcal{K}_{i}^{\tau}|}
\sum_{k_{ij}\in\mathcal{K}_{i}^{\tau}}\tilde{z}_{ij}

// (5) 锚定式通用质量与总分
D_{i}=\frac{100}{35}\sum_{u=1}^{7}\min(a_{i,u},\,c_{i,u}),
\qquad
S_{i}=\tfrac{1}{2}(D_{i}+R_{i})

// (S1) 模型级总分（115 任务等权；缺失不补零）
\bar{S}_{m}=\frac{1}{115}\sum_{i=1}^{115}S_{mi}
=\frac{40}{115}\bar{S}_{m,\mathrm{2D}}+\frac{75}{115}\bar{S}_{m,\mathrm{3D}}

// (S2) 完整算例：Claude Opus 5.5 on Nexus Graph
R=10\frac{3}{4}+20\frac{5}{7}+70\frac{2}{4}=56.7857

// (S3) 该算例的 General
D=100\frac{4+4+4+4+4+4+4}{35}=80

// (S4) 该算例的 Overall
S=\tfrac{1}{2}(D+R)=68.3929
// （注意：不同于原始通过率 10/15）

// (S5) 轨迹累计 token 核算
T_{i}=\sum_{q}(I_{iq}+O_{iq})

// （敏感性分析）Rubrics 权重扫描
S^{(\lambda)}=\lambda R+(1-\lambda)D
// （以及分数区间对齐：General 20–100 → 重标定到 0–100）
D_{0}=100(D-20)/80
```

---

## 代码片段

论文未提供代码块，但给出了可机械执行的评测协议伪结构：

```text
# 构造管线（Sec. 3）
for domain in D (5 macro × 14 application):
    # 路径 A: event-complete visual grounding
    event = distill(real_video_or_case_study)      # 保留 precondition/transition/outcome，隐去上游脚本
    # 路径 B: fact-ledger grounding
    facts = compile(mechanism + quantitative_relations, authentic_sources)   # 先于视觉设计
    # specification-first: 先固定 core entities 与 causal invariants
    spec = fix(core_entities, causal_invariants)
    for level in {1,2,3}:                        # Detailed / Key constraints / High-level goals
        q = verbalize(spec, level)
        for stack in {Blender, Three.js, Remotion, HyperFrames}:
            for modality in {T2V, I2V, V2V, audio, file}:
                task = (q, R, F, stack)

# 跨模型过滤后冻结（Sec. 3.4 / Appendix A.3）
pilot_scores = run_pilot_models(all_tasks)
remove_tasks_with_high_aggregate_scores(tasks)                    # 保持域覆盖
for rule in candidate_rules:                                      # 2D: 860 候选 → 366 饱和 → 保留 23（tier 保护）→ 343 移除 → 517 保留
    if high_cross_model_pass_rate(rule) and not tier_or_prereq_protected(rule):
        drop(rule)
# 被移除但仍被引用的祖先 -> 保留为 prerequisite-only 节点（121 个）

# 评测（Sec. 4 / Appendix B）
E = build_evidence_catalog(V, P)        # 视觉(时间轴帧/原分辨率/连续帧) + 音频(带时间戳) + 工程(源码/数据表/scene-graph)
#   注意：证据构造与判分离线；未执行的代码无法通过（视觉/音频对运行时权威）
z = central_judge(x, K, E)              # 二元判定 + 证据引用
z_tilde = propagate_topological(z, DAG) # Eq.(3) 前置门控
R = tier_aggregate(z_tilde, alpha=(0.1,0.2,0.7))          # Eq.(4)
D = anchored_quality_grade(E.vis, 7 dimensions)          # min(anchor, ceiling)
S = 0.5*(D + R)                                           # Eq.(5)

# 成本核算（Appendix C.3）
C_t = I_{t-1}（连续段内前缀复用）; 新增输入 = I_t - C_t; 冷启动 C_1 = 0
cost = rate(uncached_input + cache_read + cache_write + output)   # 2026-11-13 标准价快照
```

---

## 实验结论

- **数据集**: **FrontierAnimation 基准自身**——115 个任务（40 个 2D + 75 个 3D），覆盖 14 个应用域 / 5 个宏观域，4 套渲染栈（Blender、Three.js、Remotion、HyperFrames）。**1,437 条二元判据**（2D 517 + 3D 920；Basic 374 / Advanced 566 / Expert 497），另有 **121 个仅作前置依赖的节点**；1,089 条被归入单一诊断类别，**348 条未分类**（只计入 Rubrics）。输入模态标注：text 96 / image 10 / video 5 / audio 2 / file 2。
- **诊断覆盖（Table S2）**:

| 类别 | 任务数 | 判据数 |
|------|-------|--------|
| Human Anatomy (HA) | 32 | 59 |
| Hair Modeling (HM) | 10 | 19 |
| Articulated Motion (AM) | 58 | 134 |
| Physical Dynamics (PD) | 79 | 203 |
| Spatial Contact (SC) | 86 | 180 |
| Domain Knowledge (DK) | 47 | 106 |
| Audiovisual Alignment (AA) | 43 | 79 |
| Material Effects (ME) | 69 | 176 |
| Visual Layout (VL) | 70 | 133 |
| 未分类计分判据 | — | 348 |
| 合计计分判据 | 115 | 1437 |
| 仅前置判据 | — | 121 |

- **基线 / 被测模型（11 个前沿 coding agent，各跑全部 115 任务 = 1,265 份交付物）**：Claude Opus 5.5、Claude Sonnet 5.5、GPT-6 Astra、GPT-6.1 Sol、Gemini 4 Argon、DeepSeek-V4.1-Flash、Kimi K3.1 Pro、HY4、GPT-5.6 Sol、Qwen3.8 Max、GLM-5.3 Flash。执行配置：官方 coding harness、high/maximum reasoning effort、~1M token 上下文、每任务至多 2,000 次工具调用、8 小时超时。**主 judge 为 Qwen3.8-Flash**。
- **结果（Table 1）**:

  **A. 总体远未饱和**：Overall 分数区间 **42.13 – 70.09**（均值 59.36）。领先者为 Claude Opus 5.5 (**70.09**)、Claude Sonnet 5.5 (**68.64**)、GPT-6 Astra (**66.88**)；最强模型仍差约 30 分到顶，且从 2D 到 3D 一致下降。

  **B. 视觉工艺跑在关系忠实前面**：所有模型的 General quality `D`（55.80–74.01，均值 68.46）都高于 Rubrics fulfillment `R`（28.45–66.17，均值 50.27），**平均差距 18.20 分**。前七名中 `D` 相差不到 6 分而 `R` 跨度 17 分；典型例子——DeepSeek-V4.1-Flash 的 `D` 超过 Gemini 4 Argon（70.36 vs 68.05）但 `R` 落后（49.45 vs 52.80）。

  **C. 运动学与因果是主要瓶颈**：模型平均 item-level 通过率 —— Scene Presentation **57.12%** > Causal Interaction **50.20%** > Structural Kinematics **48.24%**。能力簇判据数：Kinematic 212 / Causal 489 / Presentation 388。

  **D. 类别级画像**：
  - **Physical Dynamics**：均值 37.7%，**最强模型仅 50.2%**——典型"全模型共性瓶颈"。
  - **Hair Modeling**：均值更低（33.0%）但呈**两极分化**——Claude Opus 5.5 达 **78.9%**，GLM-5.3 Flash 在 10 个任务的 19 条判据上**一条未过（0.0%）**。
  - Spatial Contact 与 Human Anatomy 同样存在大幅差距。

  **E. 指令具体度的影响**：Detailed specification 组 Rubrics 43.71 vs High-level goals 组 64.06（**差 20.35 分**），而 General 只差 5.61 分——精确需求达成比呈现更难。（作者注明该对比未隔离措辞效应，因组间任务内容、渲染栈、2D/3D 比例共变。）

  **F. 资源与成本与质量脱钩**：平均 rollout 从 10.4M 到 84.6M token、57.1 到 267.1 turn，**无单调增益**。Claude Opus 5.5 用 60.1M token / 173.9 turn 得分最高，Sonnet 5.5 用 84.6M / 225.9 紧随；但 GPT-6 Astra、GPT-6.1 Sol、Gemini 4 Argon 用 **13.2M token / 91.9 turn** 即进入前五，而 GLM-5.3 Flash 花 **58.9M token / 267.1 turn** 得分最低。**API 成本/任务：$0.98 – $28.54**：DeepSeek-V4.1-Flash $0.98（63.6M token）、GPT-6.1 Sol $3.99 位于低中成本 Pareto 前沿；GPT-6 Astra $21.19、Claude Sonnet 5.5 $23.34、Claude Opus 5.5 $28.54 位于高成本端；GPT-5.6 Sol $12.26、Qwen3.8 Max $9.25 则落在成本-质量前沿之下。

  **G. 自审的效果与边界**：**GPT-6 Astra 每任务仅 4.4 次被识别的 review 调用**，而低分的 DeepSeek-V4.1-Flash 高达 50.3 次——**自审频率本身不解释最终质量**。Gemini 4 Argon 把约 21% 调用用于自审，在非 GPT/Claude 系中领先，且能诊断出前臂反向角度并调整肩/肘旋转让前景舞者手部前移（Fig. 5），但最终评测仍指出**缺失手臂-步伐耦合与肩-髋反向旋转**——修好局部姿态 ≠ 全身体协调。GLM-5.3 Flash 投入约 12% 调用自审却总分最低：初始实现缺陷多、编辑能力有限、预算耗尽时问题未解。

  **H. 任务完成度**：Claude Opus 5.5 的 Rubrics 分数达到 80/90/100 阈值的任务数分别为 **45 / 36 / 29**（共 115）——**86/115 个任务至少有一条计分要求未达成**。完成数不必与均分排名一致（GPT-6.1 Sol 完成 21 个任务，多于 Astra 的 18 个）。

  **I. 人类偏好一致性（Table 3）**：在 103 个任务、**698 对**经筛选的成对比较（两位标注者一致且三项分数差均超过阈值）上——Rubrics **83.09%**、General **86.39%**、Overall **83.67%** 的一致率（等任务加权下 Overall 为 82.71%，在 1 个百分点内）。模型级 Bradley-Terry 排序与基准排序对 Rubrics 与 Overall **完全一致（Spearman ρ=1.000）**，General 仅差一个相邻模型互换（54/55 成对序，ρ=0.991）。

  **J. 敏感性分析**：Rubrics 权重 λ 扫描时 Opus 始终第一，Sonnet 与 Astra 在 General 权重更高时互换位次；替代 tier 预算保持前四不变但把 Kimi 从第七移到第五；General 重标定到 0–100 后仍 `D₀ > R`（模型均值 60.58 vs 50.27，差 10.31 分）；2D/3D 等权与任务等权给出**相同的 11 模型排序**，Opus–Sonnet 差距从 1.45 缩到 0.33。**配对分差区间**：Opus–Sonnet 差 1.45 分，95% 区间 [−1.61, 4.54]；DeepSeek–Kimi 差 0.24，区间 [−3.32, 3.73]——相邻名次之间并无明确分离。

  **K. 资源统计**：全部保留记录含 **210,160 次外层调用**与 **43.697B 累计 token**，175,174 个保留用量单元中最大单次 input 880,763 token、最大 input+output 881,524 token。产物构成：Blender 616、Three.js 209、HyperFrames 344、Remotion 55、Python 2D 31、JavaScript/Canvas 10。

  **L. 典型失败案例**：Fox leap——身体上升而后躯滞后，在跳跃中撕开明显缝隙（违反 A010"肢体连续附着与关节化"）；Ink-painting reconstruction——130–136 s 间景观从渐宽窗口显现，未满足 E004"粒子沿引导路径回归并渐进重建构图"；Cup support——Astra 把杯底 y 坐标从 0.205 降到 0.061（frame 196 支撑间隙变小），但几何改动**不足以证明接触在运动全程连续**。

---

## 局限性

论文附录 G "Scope and Reproducibility" 明确列出：

1. **任务集反映的是试点表现与 model–harness 差异**：有限采样、有条件的人类比较、以及较小的诊断类别数量限制了结论解读；使用量关联与修订案例**不构成**基准成绩提升的因果证据。
2. **指令具体度、输出时长、渲染栈与任务内容共变**，因此它们的因果效应无法从这些分组对比中隔离。
3. **配对区间是探索性的、未做多重比较校正**；且每个 model–task 只有一次输出，故区间描述的是**任务样本敏感性**而非重复生成波动。
4. **得分区间不对齐**：General 为 20–100，Rubrics 为 0–100；即便重标定也不意味两者以可互换单位测量同一能力。
5. **判据不可逆推**：单项判定依赖原始证据与 judge 配置；**仅凭有效判定无法反推 ungated 判定**。
6. **Hair Modeling 等小类别不稳定**：19 条判据 / 10 个任务，单条判定即改变该类别通过率 5.26 个百分点。
7. **证据采样可能漏事件**：连续帧窗口之间的事件可能未被采到，音频与工程绑定需独立证据；必要证据不可读时评测记为不完整而非 0 分。

---

## 相关工作

- [[Code2Video-Compass]] — 按 motion-design 子类型与 state-dependency 复杂度组织多条件 web 合成，主要为**单次调用生成**，配运营交付指标与整体 VLM 评分，而非迭代 agentic 评测
- [[VibeVideoBench]] — 按内容体裁与呈现形式组织开放工具链视听任务，评分含交付检查、需求溯源 rubric、任务锚定 VLM 质量评级；源码检查只查文件存在性
- [[BlenderWorld]] — 检查 Blender 3D 创建的**内部 project state**，但不跨 2D/3D 工具链
- [[Code2Video]] — 协调 planning / coding / critique agent 生成教育视频
- [[BlenderAlchemy]] — 在视觉引导的编辑搜索空间中操作 3D 图形
- [[Kubrick]] — 多 agent 编排 Blender 脚本
- [[VIGA]] — 交错进行代码合成、渲染与检查
- [[MoVer]] — 验证时空运动约束
- [[LogoMotion]] — 视觉修复 logo 动画脚本
- [[VideoDirectorGPT]] / [[Mora]] / [[GenMAC]] — 基于扩散视频生成的 LLM 规划/验证管线
- [[VideoCoCo]] — 混合系统：用生成式视频编辑器精修程序化 Blender 草稿
- [[BlenderGym]] — 图形编辑的基础模型系统基准
- [[Physical Intelligence / 运动重建基准]] — 真实视频到 Blender 重建（[[Ref-Neo]] 等）、程序化 3D 建模与编辑基准、参考条件化 web 开发基准
- [[Bradley-Terry Model]] — 用于从成对比较拟合人类模型排序
- [[Bootstrap (task-cluster)]] — 20,000 次分层 bootstrap 的配对分差区间
- [[Structural Kinematics]] / [[Causal Interaction]] / [[Scene Presentation]] — 本文定义的三能力簇
- [[Prerequisite-Gated Rubric Judging]] — 本文的核心判分机制（DAG 门控 + 10/20/70 分层预算）
- [[Anchored Visual Grading]] — 本文提出的 `min(anchor, defect ceiling)` 质量打分范式

---

## 实现建议

- **实现难度**: 中高（若只需"跑基准"）/ 高（若需"复现基准并新增任务/判据"）
  - **评测侧门槛**：需要四个渲染栈的**冻结工具链**（Blender headless、Three.js、Remotion、HyperFrames），以及一个能解析各栈工程内部状态（源码、数据表、scene-graph）的确定性检查器。这是工程量最大的部分。
  - **judge 侧门槛**：多模态 judge 需具备帧序列时序推理 + 音频对齐 + 证据引用能力，并遵守"证据不支持的成就标为 *not demonstrated*，不等同于失败"这一判定纪律。
  - **判分侧门槛**：DAG 拓扑传播、分层预算聚合、锚定-上限打分都需精确实现；前置依赖网络的标注质量直接决定判分有效性。
  - **构造侧门槛**：event-complete 与 fact-ledger 两条 grounding 路径都需要人工素材审阅与 LLM 辅助 + 人工复核；跨模型 pilot filtering 需要先跑一轮多模型 pilot。

- **预期性能**: 基准本身不追求"性能"，而是提供可靠的能力排序与失效画像。已验证的结论：
  - 模型总体分 42.13–70.09（满分 100），**均值 59.36**，最强模型距饱和约 30 分。
  - 与人类排序的一致性：Rubrics/Overall 的 Spearman ρ=1.000，General ρ=0.991；成对偏好一致率 83.09% / 86.39% / 83.67%。
  - 判别力：9 个诊断类别能把"共性瓶颈"（Physical Dynamics 均值 37.7%）与"能力鸿沟"（Hair Modeling 0.0%–78.9%）区分开——这是单一总分无法做到的。
  - 计分灵敏度可控：2D/3D 等权 vs 任务等权、λ 权重扫描、替代 tier 预算均保持前四名次不变。

- **适用场景**:
  - **评测编码智能体的动画/图形创作能力**：可直接作为 model–harness 系统的选型基准。
  - **诊断 agentic 生成的具体失效模式**：九类诊断 + DAG 门控能区分"能力不足"与"前置未完成"，比单一分数信息量大得多。
  - **指导渲染与 agent 研究方向**：结论明确指向三个 open challenge——**物理感知规划**（Physical Dynamics 50.2% 封顶）、**协调运动**（手臂-步伐耦合、肩-髋反向旋转）、**多步自修复**（修好局部姿态但全身不协调）。
  - **迁移到自有管线**：DAG 门控 rubric + 锚定式质量打分 + 多模态证据目录是一套可直接复用的**通用开放式生成评测范式**，可套到其它 agentic 生成任务（3D 场景生成、网页图形、数学可视化）上。
  - **不适合**：需要像素级保真度评测的场景（本文是开放式实现范式，明确不做参考相似度比对）；也不适合需要单次生成重复性方差估计的分析（每 model–task 仅一次输出）。
