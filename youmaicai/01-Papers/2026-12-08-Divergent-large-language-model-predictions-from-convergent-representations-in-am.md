---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, code-generation, language-model, paper, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2608.01816
arxiv_id: 2608.01816
published: Submitted on 3 Aug 2026 ( v1 ), last revised 5 Dec 2026 (this version, v2)
---

# Divergent large language model predictions from convergent representations in ambiguous word pairs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Divergent large language model predictions from convergent representations in ambiguous word pairs |
| **作者** | K. Jack Scott, Narun Pat, Veronica Liesaputra |
| **发表** | arXiv:2608.01816 (Submitted on 3 Aug 2026 ( v1 ), last revised 5 Dec 2026 (this version, v2)) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2608.01816) |
| **PDF** | [2608.01816.pdf](https://arxiv.org/pdf/2608.01816) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) |
| **备注** | v2: Corrected reporting errors in single-layer ablation statistics and descriptive values (Section 4.3); standardised to British English spelling. Fin |

---

## 核心贡献

> In this work we investigate how decoder-only transformers resolve lexical ambiguity through layer-by-layer analysis of three models spanning three parameter sizes (GPT-2-Small-117M, Llama-3.2-3B, Qwen2.5-32B).

1. In most deployed natural language processing (NLP) systems, “semantically similar” has an operational definition: two texts count as similar when their extracted embeddings have high cosine similarity.
2. Retrieval-augmented generation, semantic search, and clustering often rest on the assumption of the equivalence of geometric proximity and meaning ( Patil et al., 2023 ) .
3. Lexically ambiguous words offer a direct test of it, since they require a model to represent one surface form as several distinct meanings, and how well late-layer embedding geometry captures those distinctions is not fully established.
4. There are reasons to doubt late-layer embedding geometry is a clean capture.

---

## 技术方案

### 核心思想

In this work we investigate how decoder-only transformers resolve lexical ambiguity through layer-by-layer analysis of three models spanning three parameter sizes (GPT-2-Small-117M, Llama-3.2-3B, Qwen2.5-32B). For both homonyms and polysemes, we find that representations become maximally distinct in middle layers, then partially reconverge in late layers, while the KL divergence between their next-token predictions reaches its maximum in the final layers. The activation patching experiment provides causal evidence that late-layer representational differences directly determine outputs despite apparent increased similarity in embedding space. Our single-layer ablation experiment indicates that models achieve equivalent disambiguation despite qualitatively different layer-wise vulnerabilities. These findings offer a mechanism for recent observations where models' internal embedding similarities show low correlation with their behavioural outputs despite strong performance. The semantic distinctions therefore remain present but become increasingly invisible to similarity measures over the embeddings, with implications for embedding-based methods such as semantic search, retrieval, and clustering that rely on late-layer cosine similarity.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | In this work we investigate how decoder-only transformers resolve lexical ambiguity through layer-by-layer analysis of three models spanning three parameter sizes (GPT-2-Small-117M, Llama-3.2-3B, Qwen2.5-32B). |
| 方法要点 2 | For both homonyms and polysemes, we find that representations become maximally distinct in middle layers, then partially reconverge in late layers, while the KL divergence between their next-token predictions reaches its maximum in the final layers. |
| 方法要点 3 | The activation patching experiment provides causal evidence that late-layer representational differences directly determine outputs despite apparent increased similarity in embedding space. |
| 方法要点 4 | Our single-layer ablation experiment indicates that models achieve equivalent disambiguation despite qualitatively different layer-wise vulnerabilities. |
| 方法要点 5 | These findings offer a mechanism for recent observations where models' internal embedding similarities show low correlation with their behavioural outputs despite strong performance. |
| 方法要点 6 | The semantic distinctions therefore remain present but become increasingly invisible to similarity measures over the embeddings, with implications for embedding-based methods such as semantic search, retrieval, and clustering that rely on late-layer cosine similarity. |

---

## 公式

```math
D_{KL}>0.5
D_{KL}>1.0
d_{\cos}(h_{A},h_{B})=1-\frac{h_{A}\cdoth_{B}}{\|h_{A}\|\,\|h_{B}\|}
D_{KL}(P\,\|\,Q)=\sum_{i}P_{i}\log\frac{P_{i}}{Q_{i}}
\epsilon=1\times 10^{-10}
SwapEffectiveness_{A\rightarrow B}=\frac{D_{KL}(P_{A,swap}\,\|\,P_{A,original})}{D_{KL}(P_{A,swap}\,\|\,P_{B,original})}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: GPT-2-Small-117M, Llama-3.2-3B, Qwen2.5-32B
- **结果**:
  - Activation patching tests whether layer-specific representations causally influence model outputs by directly manipulating internal activations ( Heimersheim and Nanda, 2024 ) .
  - For each validated pair, we performed bidirectional interventions at each layer: extracting the activation vector from Context A and inserting it into Context B’s forward pass at the target position (and vice versa), then allowing the model to continue processing through all subsequent layers to generate final predictions.
  - We quantified intervention effects using: Token Overlap: Proportion of top- k predicted tokens ( k=10 ) matching the source context, measuring whether swapped predictions shift toward the grafted representation’s context.
  - Swap Effectiveness: Ratio comparing KL divergence between swapped and original distributions to KL divergence between the two baseline contexts, capturing how completely predictions shift toward the source: \mathrm{SwapEffectiveness}_{A\rightarrow B}=\frac{D_{\mathrm{KL}}(P_{A,\mathrm{swap}}\,\|\,P_{A,\mathrm{original}})}{D_{\mathrm{KL}}(P_{A,\mathrm{swap}}\,\|\,P_{B,\mathrm{original}})} Higher va
  - Values near zero indicate the swap had minimal effect on predictions, while large values ( \gg 1 ) indicate strong causal influence.
  - Non-finite values represent complete adoption where swapped predictions become identical to the source context.

---

## 局限性

- The disambiguating information is not lost at that point; it is increasingly carried in a form that angular distance between representations does not sufficiently register, while remaining expressed in the output.
- This may reframe what late-layer embeddings can and cannot tell us.
- The reconvergence does not seem to be a loss of information.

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
