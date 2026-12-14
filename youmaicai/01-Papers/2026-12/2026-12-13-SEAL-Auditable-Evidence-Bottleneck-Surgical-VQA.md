---
type: paper
created: 2026-12-13
updated: 2026-12-13
tags: [paper, llm, nlp, arxiv, surgical-vqa, multimodal-llm, evidence-grounding]
status: processed
domain: llm-nlp
agent: youmaicai
arxiv_id: 2612.17180
tier: B
source: https://arxiv.org/abs/2612.17180
---

# SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SEAL: An Auditable Evidence-Bottleneck Pipeline for Surgical Video Question Answering |
| **作者** | Naixuan Huang, Huihui Fang, Ziyuan Yang, Si Yong Yeo, Zhiqi Shen |
| **arXiv** | arXiv:2612.17180 |
| **链接** | [原文](https://arxiv.org/abs/2612.17180) · [PDF](https://arxiv.org/pdf/2612.17180v1) |
| **分类** | cs.CV |
| **发表** | Accepted at AAAI 2027. 17 pages, including appendices |
| **提交日期** | 2026-12-10T17:41:55Z |

---

## 核心贡献

> 把外科视频问答的「视频→答案」黑箱单次前向拆解为「证据结构化 → 问题感知证据审计 → 结构线索引导生成」三段可审计流水线，让被审计过的证据真正参与答案生成。

1. 提出 SEAL（Surgical Evidence Auditing pipeLine），一个显式的 **evidence-bottleneck** 流水线，将视频到答案的过程分解为三个可审计阶段，取代传统的单次黑箱前向映射。
2. 第一阶段把外科视频片段的原始视觉表示转换为**结构化语义证据**与**任务专用特征组**，使隐式视觉证据变为可检查的显式对象。
3. 第二阶段的 **question-aware evidence auditing module** 在语义层与特征层同时审计证据，评估每条证据对当前问题的相关性、可靠性与特征效用，并生成可检查的 **structure cue**。
4. 第三阶段 VLM 在视觉片段与被审计 structure cue 的**联合引导**下生成答案；该 structure cue 在答案生成之前产生，并直接参与答案生成。
5. 在 CataractVQA 与 PSI-AVA 上验证：相比最强微调基线，Overall Accuracy 最高提升 **7.74 个百分点**，Overall F1 最高提升 **11.48 个百分点**，且在不同答案模型与输入模态下均保持有效。

---

## 技术方案

### 核心思想

现有多模态大语言模型（MLLM）在外科视频问答（surgical VQA）上，通常把「视频—问题」二元组通过一次黑箱前向直接映射为答案，导致视觉证据选择、证据审计与推理过程全部隐藏在不透明的内部表示中。已有的事后解释（post-hoc explanation）虽然能在预测后给出看似合理的证据，但既不能验证正确答案是否真正基于忠实（faithful）证据，也无法让被审计过的证据反过来指导答案生成。SEAL 的核心主张是：要让答案可被审计，证据本身必须成为流水线中一个**显式、可检查的中间瓶颈**。因此方法先把视觉表示转化为结构化语义证据与任务专用特征组，再用一个问题感知的审计模块在语义层与特征层对每条证据打分（相关性、可靠性、特征效用），并把审计结论汇总成一个可检查的 structure cue；最后 VLM 同时接收视觉片段与该 structure cue 来生成答案。这样做的关键差别在于：structure cue 在答案之前产生并**直接参与**答案生成，而非仅作为事后解释的附属物。

### 关键技术

| 技术 | 说明 |
|------|------|
| Evidence Bottleneck Pipeline | 将视频→答案拆解为三阶段可审计流水线，显式暴露证据选择与推理 |
| 证据结构化 | 把原始视觉表示转换为结构化语义证据与任务专用特征组（task-specialized feature groups） |
| Question-Aware Evidence Auditing | 在语义层与特征层双重审计，评估证据的相关性、可靠性与特征效用 |
| Structure Cue | 审计模块输出的可检查结构化线索，先于答案生成并直接参与答案生成 |
| 联合引导生成 | VLM 在视觉片段 + 被审计 structure cue 的共同引导下作答 |
| 多模态鲁棒性 | 在不同 answer models 与 input modalities 下均有效，适配不同外科数据集与问题分类体系 |

---

## 关键数据

| 指标 | 数值 |
|------|------|
| Overall Accuracy 提升（vs 最强微调基线） | 最高 +7.74 个百分点 |
| Overall F1 提升（vs 最强微调基线） | 最高 +11.48 个百分点 |
| 评测数据集 | CataractVQA、PSI-AVA |
| 论文篇幅 | 17 页（含附录），AAAI 2027 录用 |

---

## 实验结论

- **数据集/基准**: CataractVQA（白内障手术视频问答）、PSI-AVA（外科场景理解相关 QA）
- **基线**: 最强的微调（fine-tuned）基线方法
- **结果**: SEAL 在两个数据集上均一致提升整体性能，Overall Accuracy 最高超出最强微调基线 7.74 个百分点，Overall F1 最高超出 11.48 个百分点；同时在不同答案模型与不同输入模态组合下依然有效，说明其可迁移至不同外科数据集与不同问题分类体系。

---

## 局限性

- 摘要未给出绝对数值（只有相对最强微调基线的百分点提升），也未披露具体使用的 answer model 与输入模态组合，无法判断增益在何种配置下达到峰值（推断）。
- 证据审计模块本身是否可靠（其 relevance / reliability 评分是否准确对应人类判断）未被量化，流水线存在「审计器也需要被审计」的递归问题（推断）。
- 仅验证于眼科/外科领域两个数据集（CataractVQA、PSI-AVA），向其他专科或通用自然场景视频 VQA 的泛化能力尚未验证（推断）。
- 引入三阶段流水线必然增加推理开销与系统复杂度，摘要未报告时延/成本（推断）。
- structure cue 依赖相机与流程等外科领域先验，在无固定解剖结构的场景中可能退化（推断）。

---

## 相关工作

- [[Surgical Video Question Answering]]
- [[Multimodal Large Language Models]]
- [[Evidence Grounding]]
- [[Post-hoc Explanation vs Faithful Explanation]]
- [[Visual Question Answering]]
- [[CataractVQA]]
- [[PSI-AVA]]
- [[Explainable AI for Medical Imaging]]

---

## 实现建议

- **实现难度**: 高
- **预期性能**: 在 CataractVQA / PSI-AVA 上相对最强微调基线，Overall Accuracy 约 +7.74 pp、Overall F1 约 +11.48 pp；需自建证据结构化与审计模块，且没有现成开源实现可参考（摘要未给出代码链接）
- **适用场景**: 外科/医学手术视频问答、需要可审计与可追溯答案的临床教学与手术机器人决策支持系统；也适用于任何要求「证据先于答案、证据可检查」的受监管领域 VQA 流水线
