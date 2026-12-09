---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, distillation, fine-tuning, language-model, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10638
arxiv_id: 2612.10638
published: Submitted on 7 Dec 2026
---

# Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Student-Aware Distillation for Retrieval-Augmented Generation via Joint Fine-Tuning |
| **作者** | Ruijie Du, Yanning Shen |
| **发表** | arXiv:2612.10638 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.10638) |
| **PDF** | [2612.10638.pdf](https://arxiv.org/pdf/2612.10638) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune.

1. We propose a unified objective that combines teacher-response distillation, ground-truth supervision, joint retrieval-generation distillation, and retrieval-level distillation.
2. Our contributions are summarized as follows: • We formulate the problem of student-aware RAG distillation, emphasizing the mismatch between teacher-oriented retrieval and student-oriented generation. • We propose a distillation objective that jointly considers generation distillation, ground-truth supervision, retrieval-aware generation, and retriever distillation. • We evaluate the proposed framework on multiple question-answering datasets and show that student-aware retrieval distillation improves over pure distillation.

---

## 技术方案

### 核心思想

Retrieval-Augmented Generation (RAG) improves language model generation by incorporating external documents, but most RAG systems rely on large language models (LLM) that are costly to deploy and difficult to fine-tune. Knowledge distillation provides a natural way to transfer the capability of a large teacher model to a smaller student model. However, existing distillation methods mainly focus on the generator and neglect the interaction between retrieval and generation. In RAG, a retriever optimized for the teacher may not be optimal for the student, since smaller models can have different reasoning capacity and may require different retrieved evidence. In this paper, we study student-aware retrieval distillation for RAG, where both the student language model and retriever are trainable. We propose a joint distillation objective that transfers teacher knowledge while adapting the retriever to better support the student generation process. Experiments show that the proposed method outperforms pure distillation, and that models trained on individual datasets can generalize to mixed-source QA settings. Perplexity results also show clear improvements under the proposed objective, indicating that the retriever provides context more compatible with the student generation behavior.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Algorithm 1 Pure Distillation for generation 1: Input: (Warm-started) student LM \theta_{S} , (warm-started) student retriever \phi_{S} ; teacher retriever \phi^{T} , training data \{(q_{i},a_{i},y^{T}_{i})\}_{i=1}^{N} learning rates \eta_{\theta},\eta_{\phi} ; hyperparameter \lambda ; index refresh interval R 2: Initialize corpus index with \phi_{S} 3: for iterations i=1,\ldots,N do 4: if i>0 and |

---

## 公式

```math
p_{\phi}(d|q),~d\inD
D_{K}(q;\phi)\coloneqq\{d_{1},\cdots,d_{K}\}
p_{\theta}(y|q,D_{k}),
y\sim p_{\theta}(\cdot|q,D_{k}).
(\theta,\phi)
\min_{\theta,\phi}L_{gen}(p_{\theta}(\cdot|q,D_{k}(q;\phi)),a).
```

---

## 实验结论

- **数据集**: PopQA, HotPotQA, RetrievalQA
- **基线**: 见原文
- **结果**:
  - Overall, joint optimization improves the performance of the student RAG system across datasets, showing that even a compact student model can approach or surpass the black-box teacher RAG system when trained on task-specific contexts.
  - In particular, the proposed joint optimization consistently improves over the Pure Distillation (PD) baseline on PopQA and HotPotQA, suggesting that explicitly modeling the interaction between retrieval and generation is beneficial for student-aware RAG distillation.
  - Table 1: Exact Match (EM) across datasets and training settings.
  - RetrievalQA (H) and RetrievalQA (P) report performance on RetrievalQA for models trained on HotPotQA and PopQA.
  - Teacher PD Joint-opt Base model with RAG RetrievalQA (H) 0.2952 0.3138 0.358 0.0316 RetrievalQA (P) 0.2952 0.2668 0.3566 0.0316 PopQA 0.62 0.63 0.72 0.0685 HotPotQA 0.3 0.262 0.414 0.08 Table 2: F1 score across datasets and training settings.
  - RetrievalQA (H) and RetrievalQA (P) report performance on RetrievalQA for models trained on HotPotQA and PopQA.

---

## 局限性

- Our results also show that repeatedly re-encoding the corpus and refreshing the retrieval index can result in high costs, which remains a limitation to address in future work.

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
- **适用场景**: RAG, reasoning
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
