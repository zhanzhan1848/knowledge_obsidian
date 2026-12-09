---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [VLM, arxiv, attention, compression, inference, language-model, memory, multimodal]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08134
arxiv_id: 2612.08134
published: Submitted on 1 Dec 2026
---

# Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache |
| **作者** | Minseok Shin |
| **发表** | arXiv:2612.08134 (Submitted on 1 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.08134) |
| **PDF** | [2612.08134.pdf](https://arxiv.org/pdf/2612.08134) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Computation and Language (cs.CL); Machine Learning (cs.LG) |
| **备注** | 16 pages, 5 figures, 7 tables |

---

## 核心贡献

> Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers.

1. Figure 1: Qwen3.5 as a hybrid VLM and the two memories it keeps.
2. Left: the decoder stack (pre-norm layers, six groups of three Gated DeltaNet layers and one gated attention layer for 0.8B; eight for 4B and 9B); visual tokens from the vision encoder replace placeholder tokens at the input embedding (early fusion).
3. Right: the recurrent state of each GDN layer (fixed size, updated by every token) and the KV cache of each attention layer (one row per token, visual rows in orange).
4. The prompt is read in two stages; right after the last image token ( e ) one memory is altered once, by f on the visual KV rows or by g on the state (red), and the question and the answer then read the altered memory.

---

## 技术方案

### 核心思想

Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers. Visual-token pruning and multimodal KV-cache compression assume the image lives in the first. We ask where it actually lives. On Qwen3.5-0.8B (a Gated DeltaNet hybrid with early fusion) we alter one memory once, right after the last image token, and let the question and answer read the altered memory. A dataset-level ratio of task accuracy, anchored at a no-image run and an unaltered run, measures how much of the image's contribution each memory retains, with paired bootstrap intervals, on DocVQA, ChartQA, TextVQA and POPE. Removing the visual KV rows leaves at most 7% of the image's gain on the three reading tasks and 53% on POPE; removing the recurrent state leaves 66-97% while the convolution cache still passes on the last visual tokens, and 33-69% once it is cleared too. Both memories are robust to precision after reading: 4-bit KV with a 6-bit state keeps 96-101% of the gain at a 4.6-5.0x smaller simulated cache, and error feedback adds nothing measurable. At equal cost per visual token, 4-bit KV for every token keeps 98-100%, while keeping a quarter of the tokens at 16 bits keeps 31-48% on reading tasks. Clearing all three carriers returns the model to its no-image accuracy. The state also shapes the form of the answer: zeroing it changes the letter case of POPE answers, which flips the sign of a loss-based ratio while accuracy barely changes. A 100-sample check on Qwen3.5-4B agrees: without the visual KV rows at most 6% of the gain is left on reading tasks, and zeroing the state (convolution cache kept) los

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers. |
| 方法要点 2 | Visual-token pruning and multimodal KV-cache compression assume the image lives in the first. |
| 方法要点 3 | We ask where it actually lives. |
| 方法要点 4 | On Qwen3.5-0.8B (a Gated DeltaNet hybrid with early fusion) we alter one memory once, right after the last image token, and let the question and answer read the altered memory. |
| 方法要点 5 | A dataset-level ratio of task accuracy, anchored at a no-image run and an unaltered run, measures how much of the image's contribution each memory retains, with paired bootstrap intervals, on DocVQA, ChartQA, TextVQA and POPE. |
| 方法要点 6 | Removing the visual KV rows leaves at most 7% of the image's gain on the three reading tasks and 53% on POPE; removing the recurrent state leaves 66-97% while the convolution cache still passes on the last visual tokens, and 33-69% once it is cleared too. |

---

## 公式

```math
2{\times}2
S^{\ell}\inR^{16\times 128\times 128}
L_{a}=L/4
L_{g}=3L/4
L_{g}=18
m\times m
```

---

## 实验结论

- **数据集**: DocVQA, ChartQA, TextVQA
- **基线**: Qwen3.5-0.8B, Qwen3.5-4B
- **结果**:
  - Generated by analysis/make_tables.py from results/mac . † : the loss ratio mixes in the letter case of the reference (Section 4.3 ).
  - Table 6: Task scores: ANLS (DocVQA), relaxed accuracy (ChartQA), VQA accuracy (TextVQA), accuracy / F1 (POPE). condition DocVQA ChartQA TextVQA POPE unaltered 0.880 0.745 0.726 0.867 / 0.856 blind (no image) 0.053 0.100 0.062 0.463 / 0.462 KV 4 / State full 0.877 0.745 0.720 0.860 / 0.850 KV noise / State full 0.877 0.745 0.725 0.870 / 0.860 KV zero / State full 0.066 0.115 0.107 0.677 / 0.553 KV 
  - MB group: totals within 10%; the 18.9 MB state dominates every total. task tokens KV bits total MB acc retained [95% CI] loss retained [95% CI] MB group DocVQA † 100% full 34.25 1.00 [1.00, 1.00] 1.00 [1.00, 1.00] A DocVQA † 100% 4 22.72 1.00 [0.97, 1.02] 0.99 [0.99, 1.00] B DocVQA † 50% full 26.78 0.69 [0.62, 0.76] 0.80 [0.76, 0.83] C DocVQA † 50% 4 20.85 0.66 [0.59, 0.73] 0.79 [0.75, 0.83] B Doc

---

## 局限性

- (ii) Each intervention acts once, after the image; it does not model a cache that stays quantized while the answer is generated, except for the two every-write cells.
- The full set of conditions on 4B and 9B, whose memories are 8/3 times larger with the same crossover, is left to future work.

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
- **适用场景**: VLM
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
