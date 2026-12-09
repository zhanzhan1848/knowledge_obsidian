---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MoE, RAG, arxiv, attention, efficiency, evaluation, paper, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09817
arxiv_id: 2612.09817
published: Submitted on 6 Dec 2026
---

# CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | CMoE: Coarse-Grained Structured Sparsity in LLMs for Efficient Compute and Data Movement |
| **作者** | Ga-Chun Lin, Toshiyuki Ichiba, Sameer Deshmukh, Takumi Honda, Takahide Yoshikawa, Tarek S. Abdelrahman |
| **发表** | arXiv:2612.09817 (Submitted on 6 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.09817) |
| **PDF** | [2612.09817.pdf](https://arxiv.org/pdf/2612.09817) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) ; Hardware Architecture (cs.AR) |
| **备注** | Accepted at ACML 2026; to appear in Proceedings of Machine Learning Research, vol. 353 |

---

## 核心贡献

> We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms.

1. In this paper, we propose and evaluate a novel approach that introduces coarse-grained structured sparsity into LLMs, promoting efficient data movement on multi-accelerator platforms.
2. Our approach, referred to as Column-wise Mixture of Experts (CMoE), is unique in several aspects.
3. Thus, the contributions of this work are as follows: 1.

---

## 技术方案

### 核心思想

We propose Column-wise Mixture of Experts (CMoE) to tackle the problem of reducing compute and data movement costs of LLM inference on multi-accelerator platforms. CMoE introduces coarse-grained structured sparsity into attention and feedforward layers of an LLM, allowing for efficient utilisation of high-speed data movement mechanisms used to move data to/from accelerators' local memories. CMoE partitions each weight matrix of a feedforward layer column-wise across E experts. A router activates k out of these E experts for each input token, thereby reducing compute and weight data movement by k/E. CMoE similarly adds a router to a multi-head attention layer, treating heads as experts, to achieve similar sparsity and reductions in compute and data movement. CMoE further introduces a logit biasing technique to encourage routers to repeat expert selections across consecutive tokens, amplifying data movement savings beyond the sparsity-induced baseline. Empirical evaluation using 1B-parameter LLaMA 2 and Falcon, at 50% and 75% sparsity levels, demonstrates the effectiveness of CMoE in realising compute and data movement savings with modest impact on model perplexity. These benefits and end-to-end inference-time speedups continue to be realised as model sizes vary from 250M to 13B parameters.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | CMoE partitions each attention and feedforward layer among E experts, of which k are activated per token, reducing compute and weight data movement to a fraction \nicefrac{{k}}{{E}} without changing the parameter count. |
| 方法要点 2 | Experts are attention heads (Section 3.2 ) or contiguous column blocks of a feedforward weight matrix (Section 3.3 ); in both cases, a logit bias (Section 3.4 ) encourages expert reuse across tokens to further reduce data movement. |

---

## 公式

```math
\nicefrac{{k}}{{E}}
\nicefrac{{d_{ff}}}{{E}}
s=\nicefrac{{(E-k)}}{{E}}
s=\nicefrac{{(H-k)}}{{H}}
\nicefrac{{1}}{{E}}
E\in\{4,\ldots,64\}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - We evaluate CMoE for two LLMs representative of mainstream open-source architectures: 1B-parameter LLaMA 2 ( Touvron and others, 2023 ) and Falcon ( Almazrouei and others, 2023 ) .
  - Falcon uses parallel attention and feedforward sublayers, in contrast to the serial arrangement in LLaMA 2.
  - Although small by production standards, 1B parameters balance evaluation cost against representativeness of the trends we characterise, and we assess a subset of configurations on models from 250M to 13B parameters.
  - We apply CMoE in three variants: CMoE-N , with no logit bias, so that any overlap between consecutive expert selections is the router’s own ( natural reuse); CMoE-I , with inference-time logit bias; and CMoE-T , with training-time logit bias.
  - They are compared to Mono , the unmodified dense model, which loads all weights for every token and is the reference for both quality and data movement.
  - First, it isolates the contribution of the reuse mechanism: CMoE-I and CMoE-T differ from CMoE-N only in the logit bias, under identical architecture, data, budget, and seed.

---

## 局限性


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
- **适用场景**: RAG, efficiency
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
