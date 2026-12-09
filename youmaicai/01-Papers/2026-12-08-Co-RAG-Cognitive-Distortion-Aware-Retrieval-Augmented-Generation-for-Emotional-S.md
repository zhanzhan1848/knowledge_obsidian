---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, evaluation, fine-tuning, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11526
arxiv_id: 2612.11526
published: Submitted on 7 Dec 2026
---

# Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support |
| **作者** | Qi Chen, Dexi Liu |
| **发表** | arXiv:2612.11526 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.11526) |
| **PDF** | [2612.11526.pdf](https://arxiv.org/pdf/2612.11526) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Retrieval-augmented generation can leverage historical support cases for emotional-support response generation.

1. We propose Co-RAG , which reorganizes complete cases into a structured cognitive case library, termed cognitive case memory .
2. Our main contributions are as follows: • We propose Co-RAG, a cognitive retrieval-augmented generation framework that identifies cognitive-distortion units, retrieves aligned support experience, and guides response generation without task-specific fine-tuning. • We construct a quality-controlled cognitive case memory, the structured cognitive case library used for retrieval, linking cognitive-distortion units through source evidence to ordered support-strategy sequences from human responses. • We conduct experiments with two generators on PsyQA, together with memory-size, input-ablation, and cross-dataset transfer analyses, showing that Co-RAG improves response quality over direct generation, Naive-RAG, and LightRAG.

---

## 技术方案

### 核心思想

Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. We propose Co-RAG for cases with identifiable cognitive distortions. Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained cognitive-distortion unit linked by source evidence to ordered support-strategy sequences from human responses. For a new post, it identifies such units, retrieves aligned entries, and uses their sequences as optional organizational guidance. On PsyQA, Co-RAG outperforms direct generation, Naive-RAG, and LightRAG in automatic evaluation and obtains the best overall-quality mean rank in blinded evaluation. Transfer experiments on English ESConv and Chinese SMILEChat show the most consistent gains when sufficient dialogue context is available, without task-specific fine-tuning of the response generator.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. |
| 方法要点 2 | Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic overlap may dominate without explicitly ensuring that the retrieved case addresses the same cognitive problem. |
| 方法要点 3 | We propose Co-RAG for cases with identifiable cognitive distortions. |
| 方法要点 4 | Rather than adding labels to complete cases, Co-RAG redefines each retrievable entry as a fine-grained cognitive-distortion unit linked by source evidence to ordered support-strategy sequences from human responses. |
| 方法要点 5 | For a new post, it identifies such units, retrieves aligned entries, and uses their sequences as optional organizational guidance. |
| 方法要点 6 | On PsyQA, Co-RAG outperforms direct generation, Naive-RAG, and LightRAG in automatic evaluation and obtains the best overall-quality mean rank in blinded evaluation. |

---

## 公式

```math
Q(x)=\{q_{i}\}_{i=1}^{m}
y=G\bigl(x,Q(x),M(x)\bigr),
p_{n,j,i}
D=\{c_{n}\}_{n=1}^{N}
c_{n}=(x_{n},Y_{n})
Y_{n}=\{y_{n,j}\}_{j=1}^{A_{n}}
```

---

## 实验结论

- **数据集**: PsyQA
- **基线**: DeepSeek-v4-flash
- **结果**:
  - Table 5 compares Co-RAG with five inference-time variants using DeepSeek-v4-flash.
  - Co-RAG-E adds source evidence to the retrieval keys; w/ one sequence keeps the first stored strategy sequence; w/o current cognition uses Q(x) for retrieval but omits it from generation; w/ strategies only removes both current and matched cognitive-distortion units; and w/ current cognition only removes memory guidance.
  - All variants use the same cognitive case memory.
  - Automatic metrics \uparrow Variant B-1 B-4 R-1 R-2 R-L Co-RAG 29.86 2.32 35.79 5.81 16.67 Co-RAG-E 30.25 2.28 35.66 5.57 16.71 w/ one sequence 29.67 2.16 35.65 5.44 16.51 w/o current cognition 30.01 2.15 35.77 5.53 16.57 w/ strategies only 29.69 2.09 35.36 5.33 16.42 w/ current cognition only 29.88 2.22 35.73 5.55 16.50 Mean rank \downarrow Variant PR UD SH SA OQ Co-RAG 3.13 3.15 3.25 3.21 3.13 Co
  - Co-RAG-E changes the retrieval key; the remaining variants modify the structured generation context.
  - B/R denotes BLEU/ROUGE; lower mean rank is better.

---

## 局限性

- Although no ethics/privacy failure was found among 100 sampled accepted pairs, this audit provides quality-control evidence rather than a privacy guarantee.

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
- **适用场景**: RAG
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
