---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, multimodal-agent]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17174
tier: B
source: https://arxiv.org/abs/2612.17174
---

# MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents |
| **作者** | Siqi Wan, Jingwen Chen, Yehao Li 等 |
| **arXiv** | arXiv:2612.17174 |
| **链接** | [原文](https://arxiv.org/abs/2612.17174) · [PDF](https://arxiv.org/pdf/2612.17174v1) |
| **分类** | cs.CV, cs.MM |
| **发表** | arXiv preprint（项目页：https://github.com/HiDream-ai/MM-SkillRouter） |
| **提交日期** | 2026-12-10T17:38:29Z |

---

## 核心贡献

> 构建首个大规模多模态技能基准 MM-SkillBench，并提出首个面向多模态智能体的技能路由器 MM-SkillRouter：把每个技能结构化为"视觉技能卡 + 文本摘要 + schema"，先多模态检索候选、再细粒度重排。

1. 提出 MM-SkillBench：包含 **34,421** 条多模态技能训练样本与 **500** 条评测查询，覆盖 **13** 个不同类别。
2. 指出既有技能路由方法把每个技能编码为纯文本表示，对多模态任务而言文本化会削弱检索信号，限制智能体基于视觉上下文选择技能的能力。
3. 为每个技能配备**视觉技能卡（visual skill card）**、**文本技能摘要（textual skill summary）**与**schema**，将意图（intent）、输入、输出、约束、执行流程与视觉语义组织成便于检索的形式。
4. 识别出需要多模态查询的技能样本（如涉及截图、视觉示例或图像锚定的观察），并为这些样本合成带视觉输入的查询。
5. 提出 MM-SkillRouter：先基于多模态技能表示检索候选技能，再对候选做重排以实现细粒度的查询—技能匹配。

---

## 技术方案

### 核心思想

智能体的表现越来越取决于"理解、选择并复用外部技能"的能力。近期技能路由的做法是把技能编码成文本表示，然后针对用户请求检索最相关的技能。问题在于纯文本技能不足以承载智能体执行所需的全部信息——在多模态任务上，文本化会弱化检索信号，使智能体难以选出真正与视觉上下文契合的技能。作者首先补上基准的空白：MM-SkillBench 提供大规模多模态技能数据，其中训练样本本身携带视觉信息，评测查询覆盖 13 个类别。技能侧的表示设计是关键一环：每个技能都被赋予一张"视觉技能卡"（直观呈现该技能在视觉上做什么）、一段文本摘要和一个 schema，把意图、输入、输出、约束、执行流程、视觉语义这几类信息分别落到合适的形式里，从而形成"多模态技能表示"而非单纯文本表示。查询侧同样有讲究：作者先筛出天然需要多模态查询的技能样本——比如请求里带截图、视觉示例，或需要从图像中做观察推断——并为它们合成带视觉输入的查询，以真实反映使用形态。路由器本身是标准的两段式：先用多模态表示做粗检索取候选，再用更细粒度的查询—技能匹配对候选重排。

### 关键技术

| 技术 | 说明 |
|------|------|
| MM-SkillBench | 大规模多模态技能基准：34,421 训练样本 + 500 评测查询，13 类 |
| Visual Skill Card | 每个技能的视觉化卡片表示 |
| Textual Skill Summary & Schema | 技能的结构化文本摘要与 schema（意图/输入/输出/约束/执行流程/视觉语义） |
| Multimodal Skill Formulation | 多模态技能表示范式，比纯文本提供更强的技能表示 |
| Multimodal Query Synthesis | 为需要多模态查询的技能样本合成带视觉输入的查询 |
| Retrieve-then-Rerank | 两段式路由：多模态检索候选 + 细粒度重排 |
| MM-SkillRouter | 首个多模态智能体技能路由器 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 训练样本数 | 34,421 条多模态技能样本 |
| 评测查询数 | 500 条 |
| 覆盖类别数 | 13 个 |
| 技能表示成分 | 视觉技能卡 + 文本技能摘要 + schema |
| schema 涵盖要素 | intent、inputs、outputs、constraints、execution flow、visual semantics |

---

## 实验结论

- **数据集/基准**: MM-SkillBench（34,421 训练样本 / 500 评测查询 / 13 类）
- **基线**: 摘要未具名具体基线方法；对照对象为纯文本技能表示的技能路由方法
- **结果**: 实验表明多模态技能形式化（multimodal skill formulation）能提供更强的技能表示，并为多模态智能体实现更准确的技能路由提供了一条可行路径

---

## 局限性

- 摘要未给出具体检索指标数值（如 Recall@K、MRR、NDCG 等）与相对基线的提升幅度，结果仅为定性表述（推断：难以量化增益）。
- 未具名基线方法，无法判断结论对不同骨干模型/嵌入器的稳健性（推断）。
- 500 条评测查询规模相对 34,421 条训练样本偏小，评测方差与置信区间未报告（推断）。
- 合成视觉查询与真实用户查询之间可能存在分布差异，对真实部署的检索效果影响未评估（推断）。
- 路由只解决"选哪个技能"，技能执行质量与端到端任务成功率未纳入评测（推断）。
- 13 个类别的覆盖是否涵盖全部多模态智能体任务形态（如视频、长文档、多图）未说明（推断）。

---

## 相关工作

- [[Skill Routing]]
- [[Multimodal Agent]]
- [[Retrieval-Augmented Generation]]
- [[Multimodal Embedding]]
- [[Agent Benchmark]]
- [[Re-ranking]]
- [[Text-to-Image / Image Understanding]]
- [[Function Schema]]
- [[Query Synthesis]]

---

## 实现建议

- **实现难度**: 中（需要构建技能卡/摘要/schema 的生成管线、多模态检索与重排模型，以及 3.4 万条训练数据的整理）
- **预期性能**: 摘要未给出量化指标；定性结论为多模态技能表示优于纯文本表示，带来更准确的技能路由
- **适用场景**: 多模态智能体的技能库构建与技能选择（截图理解、视觉示例、图像锚定观察类请求）；作为技能路由模块嵌入到 agent pipeline 中
- **项目仓库**: https://github.com/HiDream-ai/MM-SkillRouter
