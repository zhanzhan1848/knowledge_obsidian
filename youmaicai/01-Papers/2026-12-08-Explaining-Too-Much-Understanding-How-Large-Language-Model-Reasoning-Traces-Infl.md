---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, evaluation, language-model, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2605.25856
arxiv_id: 2605.25856
published: Submitted on 25 May 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# Explaining Too Much? Understanding How Large Language Model Reasoning Traces Influence Performance and Metacognition

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Explaining Too Much? Understanding How Large Language Model Reasoning Traces Influence Performance and Metacognition |
| **作者** | Daniela Fernandes, Daniel Buschek, Lev Tankelevitch, Thomas Kosch, Robin Welsch |
| **发表** | arXiv:2605.25856 (Submitted on 25 May 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2605.25856) |
| **PDF** | [2605.25856.pdf](https://arxiv.org/pdf/2605.25856) |
| **代码** | 未公开 |
| **学科** | Human-Computer Interaction (cs.HC) ; Artificial Intelligence (cs.AI) |
| **备注** | 29 pages, 4 figures, 12 tables |

---

## 核心贡献

> Large Language Model interfaces increasingly expose reasoning traces alongside final answers.

1. In this paper, we investigate how the shape of reasoning traces affects performance and metacognition in human-AI reasoning contexts.
2. To address these questions, we present findings from a preregistered between-subjects experiment (N = 559) in which participants solved ten LSAT-style logical reasoning problems with AI assistance under one of three interface conditions that span the practically relevant design space for exposing model reasoning: • Answer-only condition (N = 187): An answer-only baseline that reflects early LLM interfaces. • Full-trace condition (N = 183): A full reasoning trace shown before the model’s final answer, which remained hidden behind a button press.
3. Our contributions are threefold.
4. Second, we show that summaries preserve performance without improving calibration while raising trust and hedonic appeal, and that under an open-weight verbose-trace regime, full traces additionally impair performance and produce the largest overestimation gap.

---

## 技术方案

### 核心思想

Large Language Model interfaces increasingly expose reasoning traces alongside final answers. Traces are framed as transparency mechanisms, yet how people use them to solve problems remains unclear. We report a preregistered between-subjects study (N = 556) where participants solved ten LSAT-style problems in three conditions: an Answer-only baseline, a Full-trace revealed before the answer, and a Summary-trace shown alongside it. Summaries preserved performance at the no-trace baseline while significantly elevating trust and hedonic appeal, shifting subjective appraisal without improving performance. Under an open-weight model exposing verbose reasoning, full traces additionally impaired performance. Participants substantially overestimated their performance in every condition, and no format supported calibrated self-evaluation. Hedonic appeal, not trust, carries the indirect path to overestimation, consistent with a processing-fluency account. Reasoning traces are best understood as user-facing interface artifacts rather than transparent windows into model cognition, and calibration may need scaffolding by interactions that elicit users' own reasoning first.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Large Language Model interfaces increasingly expose reasoning traces alongside final answers. |
| 方法要点 2 | Traces are framed as transparency mechanisms, yet how people use them to solve problems remains unclear. |
| 方法要点 3 | We report a preregistered between-subjects study (N = 556) where participants solved ten LSAT-style problems in three conditions: an Answer-only baseline, a Full-trace revealed before the answer, and a Summary-trace shown alongside it. |
| 方法要点 4 | Summaries preserved performance at the no-trace baseline while significantly elevating trust and hedonic appeal, shifting subjective appraisal without improving performance. |
| 方法要点 5 | Under an open-weight model exposing verbose reasoning, full traces additionally impaired performance. |
| 方法要点 6 | Participants substantially overestimated their performance in every condition, and no format supported calibrated self-evaluation. |

---

## 公式

```math
F(2,556)=15.10
\eta^{2}=.052
t(368)=-5.15,p<.001,d=-0.54
t(370)=-4.64,p<.001,d=-0.48
t(374)=-0.47,p=.639,d=-0.05
t(186)=11.11
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: GPT-5
- **结果**:
  - Achieved performance differed significantly across conditions (see Table 1 and Figure 4 ), F(2,556)=15.10 , p<.001 , \eta^{2}=.052 .
  - Participants in Answer-only condition solved an average of 6.18 items ( SD=1.46 ), participants in Full-trace condition solved an average of 5.46 items ( SD=1.21 ), and participants in Summary-trace condition solved an average of 6.11 items ( SD=1.46 ).
  - Full-trace participants performed significantly worse than Answer-only ( t(368)=-5.15,p<.001,d=-0.54 ) and Summary-trace ( t(370)=-4.64,p<.001,d=-0.48 ).
  - Answer-only and Summary-trace conditions did not significantly differ ( t(374)=-0.47,p=.639,d=-0.05 ).
  - Thus, full reasoning traces impaired task accuracy relative to both Answer-only and Summary-trace conditions, while the presence of a summary of reasoning traces preserved performance at the level of no reasoning traces ( Answer-only condition).
  - As a benchmark comparison, we tested whether participants in each condition performed above the model-alone score M =5.00 (see Section 4.1.2 ).

---

## 局限性

- Our study has several limitations that bound the interpretation of its findings.

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 低-中
- **适用场景**: reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
