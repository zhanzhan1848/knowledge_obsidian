---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, attention, code-generation, compression, efficiency, language-model, long-context]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08622
arxiv_id: 2612.08622
published: Submitted on 5 Dec 2026
---

# DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference |
| **作者** | Xiaolong Meng, Junping Du, Zhe Xue, Yingxia Shao, Zeli Guan, Tong Zhao, Di Wang, Ming Weng |
| **发表** | arXiv:2612.08622 (Submitted on 5 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.08622) |
| **PDF** | [2612.08622.pdf](https://arxiv.org/pdf/2612.08622) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Long-context inference with large language models (LLMs) incurs substantial latency and memory costs.

1. To solve these problems, we propose D ebiased A ttention-based P rompt C ompression ( DAPC ), a training-free compression framework with two main components.
2. First , based on the hypothesis that the dominant components of attention bias are query-agnostic, we propose Contrast-based Attention Debiasing (CAD), which constructs a task-agnostic negative query to suppress shared background attention and emphasize query-relevant signal.
3. Second , based on the observed correspondence between high-scoring tokens and phrase boundaries, we propose Anchor2Span (A2S) to address phrase fragmentation from the perspective of compression granularity.
4. In summary, our contributions are as follows: • We provide a diagnostic view of position bias and intrinsic bias in prompt compression, characterize their empirical signatures and compression effects, and formulate a practical working hypothesis for correcting them. • We propose DAPC, a training-free compression framework, which combines CAD for reducing shared attention bias and A2S for reducing phrase fragmentation. • We conduct experiments on LongBench, InfiniteBench, and DenseNeedle, demonstrating the effectiveness of DAPC.

---

## 技术方案

### 核心思想

Long-context inference with large language models (LLMs) incurs substantial latency and memory costs. Attention-based prompt compression offers a training-free solution by retaining tokens with high attention scores. However, it implicitly assumes that attention scores faithfully reflect token importance. Through controlled experiments, we identify two failure modes that violate this assumption. First, attention scores are strongly biased toward tokens favored by position or local structure. Second, tokens in the same phrase are not treated equally, which causes phrase fragmentation. Further analysis reveals substantial query-agnostic attention variation associated with position and intrinsic token properties. Based on these observations, we propose \textbf{D}ebiased \textbf{A}ttention-based \textbf{P}rompt \textbf{C}ompression (\textbf{DAPC}), a training-free framework that addresses both failure modes. The first component, Contrast-based Attention Debiasing (CAD), constructs a task-agnostic negative query to suppress shared background attention and emphasize task-relevant signal. The second component, Anchor2Span (A2S), treats high-scoring tokens as approximate phrase boundaries and expands them into candidate spans, lifting the extraction granularity from individual tokens to coherent phrases. Together, CAD and A2S mitigate attention bias and the associated phrase fragmentation. Experiments on LongBench, InfiniteBench, and DenseNeedle demonstrate consistent improvements over attention-based compression. Further analyses and ablations validate our bias diagnosis and both design choices. Our code and appendix are available at https://github.com/xiaoloongmeng/DAPC

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | To address the failure modes identified above, we propose DAPC, a two-stage prompt compression method. |
| 方法要点 2 | DAPC first applies contrast-based attention debiasing to suppress the attention bias, and then applies Anchor2Span compensation to convert token-level salience into span-level extraction, thereby reducing phrase fragmentation. |

---

## 公式

```math
C=(x_{1},\dots,x_{N})
B\!\leq\!N
C\subseteq C
\min_{C\subseteq C}D\bigl(f(\cdot\mid C),f(\cdot\midC)\bigr),\quads.t. |C|\leq B,
f(\cdot\midC)
A^{lh}(C,q)\inR^{n_{q}\times N}
```

---

## 实验结论

- **数据集**: LongBench, LRP-QA, InfiniteBench
- **基线**: Qwen2.5-7B-Instruct
- **结果**:
  - To examine whether the effectiveness of DAPC depends on input length, we further report LongBench-E results.
  - LongBench-E groups evaluation examples into three context-length ranges, 0 – 4\mathrm{K} , 4 – 8\mathrm{K} , and 8\mathrm{K}+ , allowing the effect of compression to be compared under progressively longer contexts while retaining the same 2,000-token output budget.
  - Method Single-Document QA Multi-Document QA 0–4K 4–8K 8K+ 0–4K 4–8K 8K+ Original Prompt 52.72 41.38 41.33 56.40 52.38 44.20 Zero-Shot 11.32 11.94 12.07 37.75 25.88 23.44 Attn 38.42 28.66 21.76 46.25 35.48 32.92 PPL 33.12 20.74 20.54 36.28 27.90 27.28 DAC 36.40 28.58 23.52 42.96 36.68 27.56 EHPC 35.01 21.39 21.58 40.65 27.86 26.24 KVzip-PC 37.48 22.12 26.41 44.58 29.35 26.96 LLMLingua 23.29 14.29 1
  - DAPC obtains the highest compressed-context score in every single-document and multi-document length bin.
  - As shown in Table 2 , DAPC ranks first among the evaluated compression methods in all six length–task combinations.
  - The improvement is particularly pronounced for multi-document QA in the 4 – 8\mathrm{K} and 8\mathrm{K}+ regimes, where DAPC achieves 49.80 and 42.78, respectively.

---

## 局限性

- It also explains why our method does not require a hard mechanistic claim.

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
