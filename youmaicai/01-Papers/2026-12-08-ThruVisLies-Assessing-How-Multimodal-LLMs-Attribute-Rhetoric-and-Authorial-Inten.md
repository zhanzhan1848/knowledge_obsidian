---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, benchmark, interpretability, language-model, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2604.01181
arxiv_id: 2604.01181
published: Submitted on 1 Apr 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# ThruVisLies: Assessing How Multimodal LLMs Attribute Rhetoric and Authorial Intent in Misleading Visualizations

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ThruVisLies: Assessing How Multimodal LLMs Attribute Rhetoric and Authorial Intent in Misleading Visualizations |
| **作者** | Graziano Blasilli, Marco Angelini |
| **发表** | arXiv:2604.01181 (Submitted on 1 Apr 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2604.01181) |
| **PDF** | [2604.01181.pdf](https://arxiv.org/pdf/2604.01181) |
| **代码** | 未公开 |
| **学科** | Human-Computer Interaction (cs.HC) ; Computation and Language (cs.CL); Computer Vision and Pattern Recognition (cs.CV) |

---

## 核心贡献

> When lay users ask a multimodal Large Language Model (LLM) to interpret a chart, a model that considers the chart misleading also tells them how it misleads and, often implicitly, why.

1. However, these contributions share a common focus on whether a model can detect that something is wrong.
2. This paper contributes to answering these deeper research questions.

---

## 技术方案

### 核心思想

When lay users ask a multimodal Large Language Model (LLM) to interpret a chart, a model that considers the chart misleading also tells them how it misleads and, often implicitly, why. Prior work has benchmarked whether LLMs detect misleading visualizations, but not how they explain them. We use visualization rhetoric as a first analytical lens and introduce, as a second lens, a literature-grounded taxonomy of attributed authorial intents and contributing factors behind a visualization's misleading effect. We evaluate how 16 LLMs attribute the misleading effect of a visualization to rhetorical techniques and to authorial intents, testing them on misleading COVID-19 visualizations shared on social media and visualizations from the VisLies gallery--the IEEE VIS community event dedicated to showcasing deceptive and misleading visualizations. We tested models under three conditions that progressively increase the information they receive: no information about misleadingness, an explicit statement that the visualization is misleading, and ground-truth error labels. We also compare attributions with an expert reference distribution collected from visualization experts. Without the error labels, models mainly attribute the misleading effect to data selection for every error type, and to visual encoding only when its distortion is evident. The error labels, not the statement that the visualization is misleading, make attribution error-specific and narrow the gap with the experts without closing it. Even with the error labels, models lean toward intentional deception more than experts, who more often see a mistake.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | In all six experiments, models rated the contribution of each rhetoric category or authorial intent to the misleading nature of a visualization on a scale from 0 ( none ) to 6 ( very strong ), with -1 indicating uncertainty. |
| 方法要点 2 | These ratings allow us to characterize how models distribute attribution across the error types present in the dataset, independently of whether the ratings were produced spontaneously ( A ), under informed conditions ( B ), or anchored to ground-truth errors ( C ). |
| 方法要点 3 | From these ratings, we derive three analytical quantities. |
| 方法要点 4 | Contribution Probability Matrix For each model m at a given experimental condition, the mean score matrix \mu_{m}(r,\,e) records the mean contribution score assigned to category r (rhetoric or intent) across all tweets containing error e . |
| 方法要点 5 | Normalizing each column by its sum yields the contribution probability matrix , whose entries represent the conditional probability P(r\mid e) of a category given an error type, independently of overall scoring level. |
| 方法要点 6 | Error Sensitivity Score (ESS) This measures how strongly a model’s attribution behavior varies across error types. |

---

## 公式

```math
\approx 20\%
x\in\{1,2\}
y\in\{A,B,C\}
2\times 3
\mu_{m}(r,\,e)
P(r\mid e)
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - We designed six experiments organized along two orthogonal dimensions: topic ( x ) and experimental condition ( y ).
  - Each experiment E. xy addresses RQ. xy using prompt P. xy , where x\in\{1,2\} and y\in\{\text{A},\text{B},\text{C}\} .
  - Experiments E.1y target rhetorical techniques; E.2y target authorial intents.
  - All 16 models were tested in each experiment.
  - An overview is shown in True (VIS) Lies: Analyzing How Generative AI Recognizes Intentionality, Rhetoric, and Misleadingness in Visualization Lies .
  - Prompts Each prompt follows a common template with three tasks ( Fig.

---

## 局限性

- Several limitations should be noted.
- Future work could explore this space more deeply.
- We plan to address the reported limitations as future work.

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 中
- **适用场景**: benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
