---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, attention, evaluation, inference, long-context, paper, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09048
arxiv_id: 2612.09048
published: Submitted on 5 Dec 2026
---

# Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Not All Tokens Deserve Equal Resolution: Score-Adaptive Indexing for Sparse Attention in Long-Context LLMs |
| **作者** | Yanlin Qi, Jingze Shi, Sijie Dong, Baotong Lu, Guang Liu, Botao Peng, Themis Palpanas |
| **发表** | arXiv:2612.09048 (Submitted on 5 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.09048) |
| **PDF** | [2612.09048.pdf](https://arxiv.org/pdf/2612.09048) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) |
| **备注** | 24 pages, 8 figures; project page: this https URL |

---

## 核心贡献

> Indexer-based sparse attention reduces the cost of the main attention operator by retrieving only a small subset of the context, but the indexing stage itself is expensive for long sequence lengths.

1. Long-context LLMs increasingly rely on sparse attention to avoid attending to the entire history at every layer.
2. Many recent sparse-attention designs first use a lightweight indexer to select a small subset of relevant context, then apply the more expensive attention operator only to the selected tokens.
3. DSA performs fine-grained token-level retrieval.
4. QSA reduces indexing cost by scoring fixed-size compressed micro-blocks.

---

## 技术方案

### 核心思想

Indexer-based sparse attention reduces the cost of the main attention operator by retrieving only a small subset of the context, but the indexing stage itself is expensive for long sequence lengths. Hierarchical indexing reduces this cost by representing contiguous regions with compact summaries and refining only selected candidates. However, fixed-size partitions assume that every region can be represented equally well by one summary. While mean pooling is reliable when nearby keys are similar, it can obscure important token-level variation when they are not. We introduce SCALE (Score-Adaptive Indexing for Long-Context LLMs), a training-free hierarchical index that improves summary fidelity under a fixed budget by adapting which tokens are grouped together. For a fixed chunk, the mean key minimizes squared reconstruction error. For the DSA scoring function used in our evaluation, we further show that key dispersion controls an upper bound on the score approximation error induced by mean pooling. SCALE therefore splits high-dispersion regions into more chunks and merges homogeneous neighbors, while retaining the original mean representation and token-level indexer for exact refinement. Using the same number of chunks, SCALE improves Top-2,048 candidate recall over fixed-block indexing by 0.32--2.37 percentage points while consistently reducing score approximation error. At a nominal average chunk length of 64 tokens, SCALE-64 improves pooled RULER accuracy from 65.6 to 83.5 and LongBench-v2 accuracy from 46.4 to 50.4 over fixed-block HISA-64. On the 128K serving workload, the same configuration matches DSA on LongBench-v2 (50.4) and reduces TTFT by 37.4% relative to flat DSA (DeepSeek Sparse Attention), from 20.963 s to 13.120 s.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Indexer-based sparse attention reduces the cost of the main attention operator by retrieving only a small subset of the context, but the indexing stage itself is expensive for long sequence lengths. |
| 方法要点 2 | Hierarchical indexing reduces this cost by representing contiguous regions with compact summaries and refining only selected candidates. |
| 方法要点 3 | However, fixed-size partitions assume that every region can be represented equally well by one summary. |
| 方法要点 4 | While mean pooling is reliable when nearby keys are similar, it can obscure important token-level variation when they are not. |
| 方法要点 5 | We introduce SCALE (Score-Adaptive Indexing for Long-Context LLMs), a training-free hierarchical index that improves summary fidelity under a fixed budget by adapting which tokens are grouped together. |
| 方法要点 6 | For a fixed chunk, the mean key minimizes squared reconstruction error. |

---

## 公式

```math
q_{i,h}\inR^{D}
k_{t}\inR^{D}
w_{i,h}\inR
I(i,t)=\sum_{h=1}^{H}w_{i,h}\,ReLU(q_{i,h}^{\top}k_{t}).
K=2{,}048
E_{K}(b)
```

---

## 实验结论

- **数据集**: LongBench
- **基线**: DeepSeek-V3.2, DeepSeek
- **结果**:
  - The expanded comparison follows the model and hardware setup in Section 4.1 , with batch size one, 131,072 input tokens, 128 output tokens, 8,192-token prefill chunks, and disabled Radix Cache.
  - The candidate/refinement budgets are C=8,192 and K=2,048 , except the explicit direct-block ablation below.
  - Accuracy uses 364 RULER prompts (182 each at 32K and 128K) and the same 401 LongBench-v2 questions.
  - Reported quality values are from the corresponding completed quality evaluations; timing runs use controlled inputs separately.
  - TTFT includes client request submission through the first streamed token.
  - TPOT is the time from the first to the final output token divided by 127.

---

## 局限性

- We introduce SCALE, a training-free adaptive-resolution hierarchical index that allocates a fixed summary budget according to query-independent key dispersion, using finer resolution for heterogeneous regions and coarser resolution for homogeneous ones.
- At matched summary and refinement budgets, SCALE improves candidate recall over fixed-block indexing by 0.32 – 2.37 percentage points.
- At the nominal N/64 operating point, SCALE- 64 raises pooled RULER accuracy from 65.6 to 83.5 over HISA-64, achieves the same LongBench-v2 point estimate as DSA ( 50.4 ), and reduces DSA TTFT from 20.963 to 13.120 seconds.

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
