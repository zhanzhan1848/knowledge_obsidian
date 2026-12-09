---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, fine-tuning, instruction-tuning, interpretability, paper, pretraining, prompt-engineering]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11651
arxiv_id: 2612.11651
published: Submitted on 7 Dec 2026
---

# SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi |
| **作者** | Mubashir Ali Jamali, Danish Mahdi |
| **发表** | arXiv:2612.11651 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.11651) |
| **PDF** | [2612.11651.pdf](https://arxiv.org/pdf/2612.11651) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |
| **备注** | 9 pages, 5 figures, 10 tables, including 2 appendices. Ancillary files include measurement tables, per-item predictions, tokenizer notebooks, training |

---

## 核心贡献

> SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions.

1. Sindhi is a low-digital-resource South Asian language spoken widely in Pakistan’s province of Sindh and by communities in parts of India .
2. Annotated corpora and pretrained language resources for Sindhi remain scarce .
3. Adapting an existing language model offers a practical way to study what Sindhi text and instruction examples can teach a small model.
4. SindhiLLM starts from TinyLlama, a pretrained decoder with 1.1 billion parameters .

---

## 技术方案

### 核心思想

SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to frozen representations improved from 0.8605 to 0.9298 macro F1 for news and from 0.7066 to 0.7988 for sentiment, mostly by CPT. The natural language inference probe remained below baseline. Under prompting, the SFT checkpoint scored 0.1455 macro F1 for news and zero for sentiment and inference. Factual question answering reached 0.2406 token F1 with zero exact matches. Translation and transliteration reached 7.61 and 8.09 chrF++. Source overlap limits interpretation of news perplexity, sentiment and factual answers. HellaSwag normalized accuracy fell from 60.7% to 28.9% after CPT. The tokenizer's role in this decline remains unresolved. On 200 Sindhi documents, Original averaged 5.20 tokens per word and Rebuilt 1.22. Rebuilt preserved one original ID. Evaluated without model training, the equally large Append-only vocabulary preserved all 32,000 original IDs and used 13.6% fewer tokens than Original on average across 300 Sindhi excerpts.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Figure 1 follows the training stages and the evaluation of their checkpoints. |
| 方法要点 2 | CPT and SFT used the project tokenizer sindhi-tinyllama-tokenizer . |
| 方法要点 3 | A separate comparison tested the compatibility of Rebuilt and Append-only with Original on identical text. |
| 方法要点 4 | Only Rebuilt was used in the adaptation runs. |
| 方法要点 5 | 1: SindhiLLM training and evaluation. |
| 方法要点 6 | Panel a follows corpus preparation, CPT and instruction tuning. |

---

## 公式

```math
374{,}936\,\times\,2{,}048
2\times 10^{-4}
1\times 10^{-4}
2\times 10^{-5}
1\times 10^{-5}
1\times 32
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table X traces each benchmark to its source using the corpus counts, the instruction preparation script and the benchmark loaders .
  - The final training rows and the exact news document cache used for scoring were unavailable for a complete item-level comparison.
  - Within-corpus deduplication and a seeded validation split do not establish independence from external test items .
  - TABLE X: Source overlap and the scope of the corresponding scores.
  - Row counts refer to the assembled corpus before its CPT and instruction split.
  - Evaluation Source trace Interpretation News language modeling, 500 articles The loader samples the training splits of Awami Awaz and Sindh Express.

---

## 局限性

- Other limitations include a single training trajectory, uncertainty in the starting weights and resumed batch size, missed language modeling targets at window boundaries, the default ROUGE tokenizer’s removal of Sindhi letters , and the absence of human ratings for generation.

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
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
