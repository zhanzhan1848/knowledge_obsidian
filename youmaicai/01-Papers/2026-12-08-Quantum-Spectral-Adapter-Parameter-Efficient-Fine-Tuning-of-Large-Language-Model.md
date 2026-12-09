---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, efficiency, fine-tuning, language-model, paper, pretraining]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10917
arxiv_id: 2612.10917
published: Submitted on 7 Dec 2026
---

# Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Quantum Spectral Adapter: Parameter-Efficient Fine-Tuning of Large Language Models via Spectral-Block Parameterized Quantum Circuits |
| **作者** | Zhaoqun Sun, Ningyi Xie, Jinshan Zhang, Jiaqi Liu, Wending Zhao |
| **发表** | arXiv:2612.10917 (Submitted on 7 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.10917) |
| **PDF** | [2612.10917.pdf](https://arxiv.org/pdf/2612.10917) |
| **代码** | 未公开 |
| **学科** | Quantum Physics (quant-ph) ; Machine Learning (cs.LG) |
| **备注** | 14 pages, 3 figures |

---

## 核心贡献

> Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights to guide task-specific updates, enabling more effective use of a limited trainable parameter budget.

1. In this work, we introduce a multi-block strategy to adapt a broader leading singular subspace with fewer trainable parameters.
2. Building on MBSA, we present the Quantum Spectral Adapter (QSA), which uses PQCs to construct the blockwise transformations.
3. Our main contributions are as follows: • We introduce a multi-block strategy to adapt a broader leading singular subspace.
4. Compared with Spectral Adapter R , MBSA requires fewer trainable parameters for the same spectral coverage. • We present QSA, which uses compact, fixed-depth PQCs to achieve the same spectral coverage as MBSA with substantially fewer trainable parameters. • We validate MBSA and QSA against seven PEFT baselines in our classical-simulation experiments.

---

## 技术方案

### 核心思想

Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights to guide task-specific updates, enabling more effective use of a limited trainable parameter budget. However, broader spectral coverage increases the parameter cost of joint dense transformations. We introduce a multi-block spectral adaptation framework that partitions the leading singular directions into contiguous blocks. Its classical implementation, the Multi-Block Spectral Adapter (MBSA), employs Cayley-parameterized orthogonal transformations to adapt these blocks independently. Building on MBSA, we propose the Quantum Spectral Adapter (QSA), which uses paired parameterized quantum circuits to construct compact real-valued spectral blocks through two-sided transformations of frozen singular-value matrices. A shared initialization-compensation mechanism preserves the pretrained mapping at initialization. Experiments using classical simulation show that both methods outperform three classical and four quantum-assisted PEFT baselines on CPsyCoun dialogue-generation text-overlap metrics and on CH-R1-Math strict answer matching. MBSA achieves the lowest perplexity on all three datasets. QSA uses the fewest trainable parameters among all evaluated methods, with a 92.19\% reduction relative to MBSA at matched spectral coverage, while maintaining perplexity close to the second-best method.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Spectral parameter-efficient fine-tuning exploits the spectral structure of pretrained weights to guide task-specific updates, enabling more effective use of a limited trainable parameter budget. |
| 方法要点 2 | However, broader spectral coverage increases the parameter cost of joint dense transformations. |
| 方法要点 3 | We introduce a multi-block spectral adaptation framework that partitions the leading singular directions into contiguous blocks. |
| 方法要点 4 | Its classical implementation, the Multi-Block Spectral Adapter (MBSA), employs Cayley-parameterized orthogonal transformations to adapt these blocks independently. |
| 方法要点 5 | Building on MBSA, we propose the Quantum Spectral Adapter (QSA), which uses paired parameterized quantum circuits to construct compact real-valued spectral blocks through two-sided transformations of frozen singular-value matrices. |
| 方法要点 6 | A shared initialization-compensation mechanism preserves the pretrained mapping at initialization. |

---

## 公式

```math
O(S^{2}r^{2})
O(Sr^{2})
O(S\log r)
k\times k
\{W_{q},W_{k},W_{v},W_{o},W_{gate},W_{up},W_{down}\}\subseteqW
h_{\ell},h_{\ell}^{attn},h_{\ell+1}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 2 reports results for dialogue generation on CPsyCoun and mathematical reasoning on CH-R1-Math, while Table 3 reports test PPL on all three datasets and trainable parameter counts.
  - QSA uses the fewest trainable parameters at 94,080, with reductions of 92.19% relative to MBSA under matched spectral coverage and 6.25% relative to Spectral Adapter R .
  - Through parameter generation, QPA and HPQS achieve the next two smallest parameter counts after QSA and Spectral Adapter R , with 106,560 and 141,585 trainable parameters, respectively.
  - Both nevertheless yield higher PPL than QSA on all three datasets.
  - QAA uses 1,205,232 trainable parameters, slightly more than MBSA, but records the highest PPL on all three datasets.
  - QTHA outperforms the other quantum-assisted baselines on most reported performance metrics.

---

## 局限性

- Future work will explore how QSA behaves under realistic quantum execution and how it scales toward fault-tolerant regimes.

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
