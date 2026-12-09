---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, VLM, arxiv, attention, code-generation, compression, inference, language-model]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2605.16359
arxiv_id: 2605.16359
published: Submitted on 9 May 2026 ( v1 ), last revised 5 Dec 2026 (this version, v3)
---

# How Many Visual Tokens Do Multimodal Language Models Need? Scaling Visual Token Pruning with F^3A

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | How Many Visual Tokens Do Multimodal Language Models Need? Scaling Visual Token Pruning with F^3A |
| **作者** | Yijie Huang, Yiqun Zhang, Zhuoyue Jia, Xiaocui Yang, Junzhao Huang, Zihan Wang, Shi Feng, Daling Wang, Yifei Zhang, Yongkang Liu |
| **发表** | arXiv:2605.16359 (Submitted on 9 May 2026 ( v1 ), last revised 5 Dec 2026 (this version, v3)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2605.16359) |
| **PDF** | [2605.16359.pdf](https://arxiv.org/pdf/2605.16359) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Vision-language models improve perception by feeding increasingly long visual token sequences into language backbones, but the resulting inference cost raises a basic scaling question: as multimodal models grow, how many visual tokens are actually needed, and how should they be allocated under a fixed visual token budget?

1. How many visual tokens does a multimodal language model actually need?
2. This question is becoming central as vision-language models scale.
3. Recent high-resolution and native multimodal models often improve fine-grained perception by preserving longer or more adaptive visual token sequences, enabling stronger OCR, document, chart, multi-image, and video understanding ( Li et al., 2024a ; Xu et al., 2024 ; Bai et al., 2025a ; Bai et al., 2025b ) .
4. Yet these tokens are costly: visual prefixes can be much longer than text prompts, dominate prefill computation, enlarge KV caches, and increase end-to-end latency ( Yang et al., 2024 ; Li et al., 2024b ) .

---

## 技术方案

### 核心思想

Vision-language models improve perception by feeding increasingly long visual token sequences into language backbones, but the resulting inference cost raises a basic scaling question: as multimodal models grow, how many visual tokens are actually needed, and how should they be allocated under a fixed visual token budget? Existing training-free pruning methods typically answer this with one-shot proxies such as decoder attention, visual similarity, or conditional diversity. We argue that visual token pruning is better viewed as task-conditioned evidence search, especially under aggressive compression and across model scales. We propose F^3A, a training-free router for visual token pruning that operates before the language model consumes image tokens. F^3A builds lightweight question-conditioned cues, matches them to visual-grid tokens through frozen sparse sensing heads, and allocates a fixed vision token budget via coarse evidence localization, local refinement, coverage-preserving competition, and recovery of under-covered regions. It requires no model training, no extra LLM forward pass and preserves the original multimodal prompting and decoding pipeline.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Vision-language models improve perception by feeding increasingly long visual token sequences into language backbones, but the resulting inference cost raises a basic scaling question: as multimodal models grow, how many visual tokens are actually needed, and how should they be allocated under a fixed visual token budget? |
| 方法要点 2 | Existing training-free pruning methods typically answer this with one-shot proxies such as decoder attention, visual similarity, or conditional diversity. |
| 方法要点 3 | We argue that visual token pruning is better viewed as task-conditioned evidence search, especially under aggressive compression and across model scales. |
| 方法要点 4 | We propose F^3A, a training-free router for visual token pruning that operates before the language model consumes image tokens. |
| 方法要点 5 | F^3A builds lightweight question-conditioned cues, matches them to visual-grid tokens through frozen sparse sensing heads, and allocates a fixed vision token budget via coarse evidence localization, local refinement, coverage-preserving competition, and recovery of under-covered regions. |
| 方法要点 6 | It requires no model training, no extra LLM forward pass and preserves the original multimodal prompting and decoding pipeline. |

---

## 公式

```math
p=1.9\times 10^{-9}
\Omega=\{1,\ldots,N\}
=\Phi_{coarse}(\Omega,C,K),
=\Phi_{lock}(P_{1},S_{1},C,K),
=\Phi_{jump}(\Omega,P_{2},S_{2},C,K),
a=\{a_{i}\}_{i=1}^{N}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen3-VL, Qwen3-VL-4B, Qwen2.5-VL, InternVL3.5, Qwen3-VL-8B, Qwen3-VL-30B-A3B
- **结果**:
  - We report the full per-dataset results for model scales and backbone families not shown in the main paper.
  - Tables 10 – 13 give the intermediate Qwen3-VL scales, including Qwen3-VL-4B, 8B, 30B-A3B, and 32B.
  - Together with the 2B and 235B endpoint tables in the main paper, these results cover the full Qwen3-VL range from 2B to 235B.
  - Tables 14 and 15 report additional Qwen2.5-VL results, and Tables 16 and 17 report InternVL3.5 results.
  - Across all tables, MME is reported with the official MME score, while the other benchmarks are reported as accuracies.
  - The Acc. and Rel. columns follow the main-paper definition and exclude MME from the average.

---

## 局限性

- We presented F 3 A, a training-free visual token router that treats multimodal token pruning as task-conditioned evidence search.
- Motivated by fruit-fly optimization, F 3 A uses text-derived odor cues, sparse sensing, visual lock-on, and rescue jumps to select compact visual subsets before LLM prefill, without modifying the vision encoder, language model, prompts, or decoding pipeline.
- Across Qwen3-VL models from 2B to 235B, F 3 A consistently outperforms FastV, DivPrune, CDPruner, and VisionZip while preserving compression-aware scaling.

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
- **适用场景**: RAG, VLM
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
