---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, benchmark, code-generation, efficiency, inference, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2506.20963
arxiv_id: 2506.20963
published: Submitted on 26 Jun 2025 ( v1 ), last revised 7 Dec 2026 (this version, v3)
---

# EraRAG: Efficient and Incremental Retrieval Augmented Generation for Growing Corpora

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | EraRAG: Efficient and Incremental Retrieval Augmented Generation for Growing Corpora |
| **作者** | Zhengjun Huang, Fangyuan Zhang, Yingli Zhou, Qintian Guo, Zhixun Li, Wensheng Luo, Di Jiang, Yixiang Fang, Xiaofang Zhou |
| **发表** | arXiv:2506.20963 (Submitted on 26 Jun 2025 ( v1 ), last revised 7 Dec 2026 (this version, v3)) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2506.20963) |
| **PDF** | [2506.20963.pdf](https://arxiv.org/pdf/2506.20963) |
| **代码** | 未公开 |
| **学科** | Information Retrieval (cs.IR) ; Machine Learning (cs.LG) |
| **备注** | Under review |

---

## 核心贡献

> Graph-based Retrieval-Augmented Generation (Graph-RAG) enhances large language models (LLMs) by structuring retrieval over an external corpus.

1. To address this challenge, we propose EraRAG , a novel multi-layer graph construction framework that integrates hyperplane-based Locality Sensitive Hashing (LSH) for semantic similarity grouping.
2. Our main contributions are summarized as follows: • LSH-based Graph Construction Framework.
3. We propose EraRAG , a framework that constructs a multi-layered graph through recursive LSH-based segmentation and summarization.

---

## 技术方案

### 核心思想

Graph-based Retrieval-Augmented Generation (Graph-RAG) enhances large language models (LLMs) by structuring retrieval over an external corpus. However, existing approaches typically assume a static corpus, requiring expensive full-graph reconstruction whenever new documents arrive, limiting their scalability in dynamic, evolving environments. To address these limitations, we introduce EraRAG, a novel multi-layered Graph-RAG framework that supports efficient and scalable dynamic updates. Our method leverages hyperplane-based Locality-Sensitive Hashing (LSH) to partition and organize the original corpus into hierarchical graph structures, enabling efficient and localized insertions of new data without disrupting the existing topology. The design eliminates the need for retraining or costly recomputation while preserving high retrieval accuracy and low latency. Experiments on large-scale benchmarks demonstrate that EraRag achieves up to an order of magnitude reduction in update time and token consumption compared to existing Graph-RAG systems, while providing superior accuracy performance. This work offers a practical path forward for RAG systems that must operate over continually growing corpora, bridging the gap between retrieval efficiency and adaptability. Our code and data are available at https://github.com/EverM0re/EraRAG-Official.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Graph-based Retrieval-Augmented Generation (Graph-RAG) enhances large language models (LLMs) by structuring retrieval over an external corpus. |
| 方法要点 2 | However, existing approaches typically assume a static corpus, requiring expensive full-graph reconstruction whenever new documents arrive, limiting their scalability in dynamic, evolving environments. |
| 方法要点 3 | To address these limitations, we introduce EraRAG, a novel multi-layered Graph-RAG framework that supports efficient and scalable dynamic updates. |
| 方法要点 4 | Our method leverages hyperplane-based Locality-Sensitive Hashing (LSH) to partition and organize the original corpus into hierarchical graph structures, enabling efficient and localized insertions of new data without disrupting the existing topology. |
| 方法要点 5 | The design eliminates the need for retraining or costly recomputation while preserving high retrieval accuracy and low latency. |
| 方法要点 6 | Experiments on large-scale benchmarks demonstrate that EraRag achieves up to an order of magnitude reduction in update time and token consumption compared to existing Graph-RAG systems, while providing superior accuracy performance. |

---

## 公式

```math
v_{i}\inR^{d}
h_{j}\inR^{d}
b_{i}\in\{0,1\}^{k}
B_{b_{i}}
S_{\min},S_{\max}
G_{\ell}
```

---

## 实验结论

- **数据集**: HotpotQA, PopQA
- **基线**: 见原文
- **结果**:
  - We now present the results of static QA evaluation and dynamic insertion experiments, through which we assess the update efficiency and dynamic structural robustness of EraRAG.
  - Table II summarizes the QA results of EraRAG and baselines on five benchmarks.
  - EraRAG consistently outperforms all methods in most cases, showing significant gains in Accuracy and Recall.
  - Inference-only models perform poorly on open-domain and multi-hop tasks due to lacking external retrieval, while retrieval-only methods offer moderate improvements but are limited by weak structural reasoning.
  - Graph-based RAGs achieve stronger results overall.
  - Yet, EraRAG surpasses all baselines on 8 of 10 metrics, notably improving QuALITY Accuracy by 4.8% over RAPTOR.

---

## 局限性

- TABLE III: Abstract QA results: EraRAG vs.
- Overall Mix 56% 52% 49% 51% CS 53% 58% 48% 55% Legal 33% 54% 42% 42% MultiSum 56% 42% 55% 52% Dataset Comp.
- Overall Mix 67% 62% 47% 54% CS 52% 48% 41% 46% Legal 58% 42% 61% 52% MultiSum 51% 57% 53% 53% TABLE IV: Query performance of EraRAG with different initial graph coverage.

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
- **适用场景**: RAG, benchmark, efficiency
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
