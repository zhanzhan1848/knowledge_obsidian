---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, alignment, arxiv, benchmark, code-generation, efficiency, evaluation, language-model]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2605.22829
arxiv_id: 2605.22829
published: Submitted on 18 Apr 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# LFRAG: Layout-oriented Fine-grained Retrieval-Augmented Generation on Multimodal Document Understanding

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LFRAG: Layout-oriented Fine-grained Retrieval-Augmented Generation on Multimodal Document Understanding |
| **作者** | Yifan Zhu, Yu Mi, Yue Lu, Yanchu Guan, Zhixuan Chu |
| **发表** | arXiv:2605.22829 (Submitted on 18 Apr 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2605.22829) |
| **PDF** | [2605.22829.pdf](https://arxiv.org/pdf/2605.22829) |
| **代码** | 未公开 |
| **学科** | Information Retrieval (cs.IR) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Multimodal Retrieval-Augmented Generation (RAG) has emerged as an effective paradigm for enhancing Large Language Models (LLMs) with external knowledge.

1. To this end, we propose block-level retrieval, which treats each such block as an independent retrieval unit, enabling precise localization of query-relevant content, filtering out redundant context, and fundamentally improving retrieval accuracy and mitigating hallucination in generation.
2. To tackle these challenges, we propose Layout-oriented Fine-grained Retrieval-Augmented Generation (LFRAG), a novel multimodal RAG framework that advances the retrieval paradigm from the page-level to the block-level.
3. To mitigate the issue of excessive fragmentation, we design a semantic block aggregation strategy that merges fine-grained regions into semantically coherent blocks.
4. Second, we design a semantic-layout feature fusion encoder that jointly encodes block-level semantic features and global page layout context, incorporating block-type tags to enhance structural awareness and enable layout-oriented representation learning.
5. Our contributions are summarized as follows: • We design LFRAG, a novel multimodal RAG framework integrating layout segmentation, semantic-layout fusion encoding and block-level late interaction to enable precise retrieval and efficient generation. • We construct LFDocQA, the first multimodal document block-level retrieval and question answering benchmark, filling the gap of existing page-level evaluation and supporting rigorous fine-grained multimodal retrieval and QA assessment. • Extensive experiments demonstrate that LFRAG achieves state-of-the-art retrieval and generation performance, significantly reduces generation overhead, and exhibits strong generalization across diverse document types and evaluation settings.

---

## 技术方案

### 核心思想

Multimodal Retrieval-Augmented Generation (RAG) has emerged as an effective paradigm for enhancing Large Language Models (LLMs) with external knowledge. However, existing multimodal RAG systems predominantly rely on coarse-grained page-level retrieval, which fails to capture fine-grained semantic and layout structures in visually rich documents, thereby compromising retrieval accuracy and leading to redundant context in downstream tasks. To address these issues, we propose Layout-oriented Fine-grained Retrieval-Augmented Generation (LFRAG), a novel framework that advances multimodal RAG from page-level to block-level retrieval. We perform layout segmentation to construct semantically coherent fine-grained retrieval units and design a semantic--layout fusion encoder that integrates local semantics with global context. With block-level late interaction retrieval, LFRAG enables precise query-content alignment and reduces irrelevant content for downstream generation. To enable rigorous evaluation, we construct LFDocQA, a benchmark with block-level annotations spanning diverse document types, designed to assess both multimodal document retrieval and question answering with greater granularity than existing datasets. Extensive experiments on LFDocQA demonstrate that LFRAG achieves state-of-the-art performance on retrieval tasks, outperforms the strongest baseline by an average relative margin of 7.20% in 0-5 answer-accuracy score across the two subsets, and reduces token consumption by 73.37% on average in generation tasks, suggesting that LFRAG is an accurate and efficient framework for multimodal RAG over visually rich documents.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Multimodal Retrieval-Augmented Generation (RAG) has emerged as an effective paradigm for enhancing Large Language Models (LLMs) with external knowledge. |
| 方法要点 2 | However, existing multimodal RAG systems predominantly rely on coarse-grained page-level retrieval, which fails to capture fine-grained semantic and layout structures in visually rich documents, thereby compromising retrieval accuracy and leading to redundant context in downstream tasks. |
| 方法要点 3 | To address these issues, we propose Layout-oriented Fine-grained Retrieval-Augmented Generation (LFRAG), a novel framework that advances multimodal RAG from page-level to block-level retrieval. |
| 方法要点 4 | We perform layout segmentation to construct semantically coherent fine-grained retrieval units and design a semantic--layout fusion encoder that integrates local semantics with global context. |
| 方法要点 5 | With block-level late interaction retrieval, LFRAG enables precise query-content alignment and reduces irrelevant content for downstream generation. |
| 方法要点 6 | To enable rigorous evaluation, we construct LFDocQA, a benchmark with block-level annotations spanning diverse document types, designed to assess both multimodal document retrieval and question answering with greater granularity than existing datasets. |

---

## 公式

```math
14.68\pm 4.38
21.49\pm 27.44
2.52\pm 2.45
1.25\pm 0.52
23.32\pm 4.70
56.79\pm 17.61
```

---

## 实验结论

- **数据集**: LFDocQA
- **基线**: 见原文
- **结果**:
  - We present the complete retrieval performance results (nDCG@ k and Recall@ k for k=\{1,3,5,10\} ) of all models on the LFDocQA benchmark, supplementing the core nDCG@3 and Recall@3 results (Table 2 ) reported in the main text.
  - We report the detailed metrics for both block-level and page-level retrieval across the in-domain subset LF-Docmatix and out-of-domain subset LF-PaperTab.
  - Tables 12 and 13 show the block-level retrieval performance on LF-Docmatix and LF-PaperTab, respectively.
  - For block-level evaluation, all baselines originally designed for page-level retrieval are adapted by treating each semantically coherent document block as an independent retrieval unit, to align with the fine-grained evaluation setting of LFRAG.
  - Tables 14 and 15 report the page-level retrieval results, where the page similarity score of LFRAG is calculated as the maximum block-level similarity score of all blocks in the target page (Eq.
  - Baseline models follow their original page-level retrieval pipelines for consistent comparison.

---

## 局限性

- In future work, we plan to extend LFRAG to better handle structured data such as tables and explore adaptive retrieval strategies that dynamically adjust granularity based on document characteristics.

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
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
