---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, benchmark, language-model, multimodal, paper, prompt-engineering]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08120
arxiv_id: 2612.08120
published: Submitted on 28 Nov 2026
---

# Can Multimodal LLMs Predict Rapid Intensification? A Leakage-Controlled Zero-Shot Benchmark for Tropical Cyclones

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Can Multimodal LLMs Predict Rapid Intensification? A Leakage-Controlled Zero-Shot Benchmark for Tropical Cyclones |
| **作者** | Sukhada Ghewari, Harshal Tupsamudre |
| **发表** | arXiv:2612.08120 (Submitted on 28 Nov 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.08120) |
| **PDF** | [2612.08120.pdf](https://arxiv.org/pdf/2612.08120) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Machine Learning (cs.LG) |
| **备注** | 15 pages (8 main, 2 references, 5 supplementary), 3 figures. Accepted at the GeoCV Workshop, WACV 2027. Code: this https URL |

---

## 核心贡献

> Rapid intensification (RI), defined as an increase of at least 30 knots (kt) in the maximum sustained wind of a tropical cyclone between time t and time t+24 h, remains a major challenge for intensity forecasting and can leave coastal communities with little time to prepare.

1. Rapid changes in tropical cyclone (TC) intensity make it harder to forecast storm strength at landfall and the damage it may cause.
2. A storm is said to undergo rapid intensification (RI) when its maximum sustained wind rises by at least 30 kt (about 15 m s -1 ) in 24 h .
3. Although RI is relatively uncommon, it has significant implications for TC hazards.
4. For example, 83% of Atlantic major hurricanes undergo RI at some point .

---

## 技术方案

### 核心思想

Rapid intensification (RI), defined as an increase of at least 30 knots (kt) in the maximum sustained wind of a tropical cyclone between time t and time t+24 h, remains a major challenge for intensity forecasting and can leave coastal communities with little time to prepare. We investigate whether general-purpose multimodal large language models (LLMs) can predict RI without task-specific training and whether satellite imagery improves their predictions. We evaluate six commercial LLMs (GPT-5 mini, GPT-5.4 mini, GPT-5.6 Luna, GPT-6 Luna, Claude Haiku 5.5, and Claude Sonnet 5.5) on a zero-shot benchmark of 2,485 six-hourly forecast cases from 140 storms during the 2016-2025 seasons. The benchmark combines data from three sources: IBTrACS best tracks, ERA5-derived environmental predictors, and GridSat-B1 infrared satellite imagery. We compare two input configurations: a sequence of past storm observations, each represented by 16 tabular features, and the same storm history augmented with storm-centered infrared images from up to the eight most recent observations. To reduce the risk of models exploiting storm identity as a shortcut, we remove storm names, dates, latitude, and longitude. All six models achieve PR-AUCs of 0.22-0.34, approximately two to three times the chance level of 0.11. Claude Sonnet 5.5 performs best, achieving a PR-AUC of 0.344 and a Brier skill score of 0.156. Adding satellite imagery provides no clear improvement in predictive performance. However, an XGBoost model trained on storm data from 1980-2015 outperforms the best LLM, achieving a PR-AUC of 0.439 and a Brier skill score of 0.209, despite using only the 16 tabular features at the forecast time rather than the LLMs' full storm histories. These findings establish an initial benchmark for zero-s

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Here we describe how the benchmark is built from public storm data and split into training, development, and test sets. |
| 方法要点 2 | We then explain how the general-purpose multimodal LLMs are prompted and how their forecasts are scored against a trained XGBoost baseline. |

---

## 公式

```math
\cos(latitude)
2\times 4
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: GPT-5, GPT-5.4, GPT-5.6, GPT-6, Claude
- **结果**:
  - Because RI is rare (10.8% of test cases), we use two primary metrics that stay informative for rare events.
  - PR-AUC, the area under the precision–recall curve, measures how well a model ranks RI cases above the others, and a random guess scores about the RI rate (0.108).
  - The Brier skill score (BSS) measures how good the probabilities themselves are.
  - It compares the model’s Brier score, the mean squared difference between the probability and the outcome (1 for RI, 0 otherwise) , with that of a climatology forecast that always predicts the dev RI rate (13.1%).
  - Zero means no better than climatology, negative means worse, and one is perfect.
  - We also report ROC-AUC, the chance that a random RI case gets a higher probability than a random non-RI case (0.5 is chance), although it is less informative for rare events.

---

## 局限性

- Reporting where LLMs fall short is valuable , and it gives future work a clearer baseline.
- Future work should investigate whether more advanced LLMs and alternative satellite-image representations improve RI prediction.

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
- **适用场景**: benchmark
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
