---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, attention, code-generation, compression, language-model, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08889
arxiv_id: 2612.08889
published: Submitted on 5 Dec 2026
---

# Register Tokens as Content-Independent References for Visual Token Compression in Multimodal LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Register Tokens as Content-Independent References for Visual Token Compression in Multimodal LLMs |
| **作者** | Nihao Niu, Jingyuan Zhang, Muyun Wu, ZhiYe Yong, Ke Xu |
| **发表** | arXiv:2612.08889 (Submitted on 5 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.08889) |
| **PDF** | [2612.08889.pdf](https://arxiv.org/pdf/2612.08889) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Machine Learning (cs.LG) |
| **备注** | Accepted at AAAI 2027. Extended version with technical appendix. 19 pages, 6 figures. Code: this https URL |

---

## 核心贡献

> Multimodal large language models encode images into hundreds to thousands of visual tokens, and inference cost forces aggressive compression.

1. Multimodal Large Language Models such as Qwen2.5-VL ( Bai et al.
2. 2025 ) and LLaVA-OneVision-1.5 ( An et al.
3. 2025 ) encode high-resolution images as dense visual token sequences ( Dosovitskiy et al.
4. Because attention scales quadratically with sequence length, this representation creates severe memory and latency bottlenecks: a single image in Qwen2.5-VL produces up to 16,384 visual tokens, and multi-image or video inputs push the count into the tens of thousands.

---

## 技术方案

### 核心思想

Multimodal large language models encode images into hundreds to thousands of visual tokens, and inference cost forces aggressive compression. Importance scorers, heuristic or learnable, rely on statistics among the visual tokens themselves, so a token is kept when it resembles the majority. We term this limitation scoring-stage context blindness and propose Register-Guided Context Scoring, which evaluates every token against an external reference frame. A small set of content-independent register tokens joins the scorer's attention, and each token reads its relevance against every register. Per-token adaptive gating turns the signals into a bounded multiplicative modulation that refines the base ranking. In a controlled anchor study, content-derived summaries such as average or attention pooling duplicate what the scorer already aggregates and, at tight budgets, do not exceed a control that keeps the gating but receives no anchor signal. Over three training seeds, the gating carries the tight-budget gain; what the registers contribute is independence from image content rather than learned content, and their embeddings remain at random initialization throughout training. On Qwen2.5-VL-7B our scorer reaches 81.4% average retention at a 5% budget and 90.6% at 10% with up to 2.23 times prefill speedup, surpassing all compared training-free and learnable methods. The gains concentrate under such aggressive compression; at a 20% budget our scorer is on par with the strongest alternative. Score concentration yields a zero-cost adaptive budget, and the gains transfer across architectures to LLaVA-OneVision-1.5-8B, with an extension to video understanding on MVBench.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Figure 2 overviews Register-Guided Context Scoring. |
| 方法要点 2 | A lightweight scorer sits between the frozen vision encoder and the frozen LLM and computes in three steps: (1) visual tokens and a small set of content-independent register tokens enter one shared attention, which yields for every token a base score \ell_{i} and M reference signals g_{i,m} ; (2) a per-token gating network turns the signals into a bounded multiplicative modulation of \ell_{i} ; (3 |
| 方法要点 3 | The scorer reads only the image by design: one selection made before the LLM serves every question about the image, and prompt-conditioned routing is complementary and can be layered on top. |

---

## 公式

```math
\ell_{i}
Z=\{z_{1},\ldots,z_{N}\}\inR^{N\times D}
k=\lfloor Nb\rfloor
R=\{r_{1},\ldots,r_{M}\}\inR^{M\times D}
X=[Z;R]\inR^{(N+M)\times D},\quad A=\frac{(XW_{q})(XW_{k})^{\top}}{d},
W_{q},W_{k}\inR^{D\times d}
```

---

## 实验结论

- **数据集**: DocVQA, SciQA, TextVQA, OCRBench
- **基线**: Qwen2.5-VL-7B, LLaVA-OneVision-1.5-8B
- **结果**:
  - Tables A6 through A10 give the full grids behind the design ablations of the main text: combination and normalization, gating, softmax temperature, register count, and constraint loss.
  - Each row is a single training run.
  - Variant POPE MME OCR DocVQA AI2D MMMU SciQA Avg Budget = 5% Additive, raw 77.85 2074.8 520 61.26 76.62 46.78 82.55 82.1% Additive, softmax 74.80 1971.2 511 57.98 76.65 44.89 81.71 79.6% Multiplicative, softmax 75.70 2067.0 535 60.14 76.46 45.67 82.65 81.3% Budget = 10% Additive, raw 83.01 2236.8 655 78.58 84.29 48.11 83.74 90.6% Additive, softmax 80.63 2209.6 635 76.72 85.17 46.78 83.74 89.2% Mult
  - The multiplicative-raw variant diverges during training.
  - The additive raw variant is strongest at the tightest budget with 82.1 but falls a full point behind the multiplicative form at 20%.
  - Raw register attention is unbounded and amplifies scores by five to seven times, which distorts the base ranking once selection extends beyond the sharpest peaks.

---

## 局限性

- Existing scorers conflate majority similarity with importance, and content summaries cannot repair this because they duplicate what the scorer already aggregates.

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
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
