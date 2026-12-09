---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [alignment, arxiv, code-generation, evaluation, multimodal, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11190
arxiv_id: 2612.11190
published: Submitted on 7 Dec 2026
---

# Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Tabular-Language Predictor: Empowering LLMs with Tabular In-Context Learning |
| **作者** | Vignesh Kothapalli, Vid Kocijan, Abdullah Alchihabi, Aaron Zolnai-Lucas, Rishabh Ranjan, Myunghwan Kim, Matthias Fey, Jure Leskovec |
| **发表** | arXiv:2612.11190 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.11190) |
| **PDF** | [2612.11190.pdf](https://arxiv.org/pdf/2612.11190) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Prediction on tabular data is seldom restricted to the table alone.

1. Here we introduce the Tabular-Language Predictor (TLP) 1 1 1 Code is available at https://github.com/NVIDIA/structured-data-models . , a multimodal LLM that predicts the label of a query row using both tens of thousands of labeled context rows and accompanying textual domain knowledge.
2. We demonstrate the versatility of our approach by applying it to multiple LLM and TFM backbones.

---

## 技术方案

### 核心思想

Prediction on tabular data is seldom restricted to the table alone. Often it is domain specific information, such as expert domain knowledge, table, column, and task description, that provides valuable signal and complements the tabular data. However, existing models either rely solely on identifying statistical patterns in the data or attempt to combine the external information with the table by serializing its rows into text. Here we introduce Tabular-Language Predictor (TLP), a novel multimodal model that combines the statistical understanding from native tabular data with reasoning over external textual information. TLP uses a tabular encoder to generate query row embeddings, projects them into the LLM input space, and conditions them on external textual information for making predictions. We develop a synthetic alignment recipe for end-end training of TLP by pairing synthetic tables with textual descriptions and labeling rules. In an evaluation on 31 classification tasks, TLP consistently reduces error relative to both its tabular encoder and language/decision model components, outperforming them on context sizes ranging from 2 to 8,192 rows. At binary classification with smaller context sizes (under 32 context rows) TLP offers a 10-20% relative AUROC lift compared to the LLM- or TFM-based approach, with individual tasks seeing over 50% lift. Finally, we demonstrate a collection of novel model capabilities that existing TFMs do not exhibit, such as prediction on unseen classes and utilizing query-specific textual information. Overall, this work points to an exciting path forward for tabular prediction by combining statistical patterns in structured data with semantic understanding, world knowledge, and domain-specific information.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | TLP predicts the label of a query row \mathbf{x}_{j}^{\star} by conditioning jointly on k labeled in-context examples \mathcal{D}_{t}=\{(\mathbf{x}_{i},y_{i})\}_{i=1}^{k} , the schema S with its column and class names, and the context text W (Figure 2 ). |
| 方法要点 2 | An LLM learns less than a TFM from labeled rows serialized into its prompt, and the serialized rows quickly exceed its context window. |
| 方法要点 3 | TLP therefore leverages a Tabular In-Context Encoder to map the labeled rows to a few LLM input tokens and serializes only the schema and the context text into the prompt. |
| 方法要点 4 | The encoder thus represents the statistics of the labeled rows, and the LLM interprets the meaning of the text. |
| 方法要点 5 | To represent these statistics, the encoder maps any number of labeled rows to a fixed number of tokens (step 1). |
| 方法要点 6 | We initialize it from a pretrained TFM, TabICLv2 or Kumo Tabular , and retain every layer before its classification head. |

---

## 公式

```math
TLP_{KumoL}^{Nemotron3}
TLP_{TabICLv2}^{Qwen3}
x_{j}^{\star}
D_{t}=\{(x_{i},y_{i})\}_{i=1}^{k}
h_{j}^{(v)}
b_{j}^{(v)}=g\bigl(h_{j}^{(v)}\bigr)+e_{v},\qquad v=1,\ldots,V,
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Our evaluation asks how prediction error changes with the number of labeled rows, so it needs tables large enough to supply up to 8,192 in-context examples.
  - We therefore take every classification table in TabArena, BeyondArena and STRABLE that has a context pool of more than 8,192 rows and at most eight classes and 100 feature columns.
  - This yields 31 tables, 22 binary and 9 multiclass (Appendix D ).
  - Each table receives one fixed split, stratified, grouped or temporal as its data require, so the splits differ from the official protocols of the source benchmarks.
  - Context sizes are powers of two, from 2 rows on binary tables and from the class count, rounded up to a power of two, on multiclass tables up to 8,192.
  - At each size, we draw the in-context examples with three seeds and give every method the same contexts.

---

## 局限性

- Third, joining the two models is not enough, as an untrained combination trails every trained one and tables without meaning cannot train an LLM to use text.
- It encodes one table at a time and does not model relational databases.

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
- **适用场景**: reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
