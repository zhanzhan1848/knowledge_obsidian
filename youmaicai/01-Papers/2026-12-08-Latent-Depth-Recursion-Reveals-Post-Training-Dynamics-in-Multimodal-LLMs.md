---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, arxiv, evaluation, fine-tuning, instruction-tuning, language-model, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.11435
arxiv_id: 2612.11435
published: Submitted on 7 Dec 2026
---

# Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Latent Depth Recursion Reveals Post-Training Dynamics in Multimodal LLMs |
| **作者** | Sanghwan Kim, Kristiyan Sakalyan, Leo Schwinn, Quentin Bouniot, Zeynep Akata |
| **发表** | arXiv:2612.11435 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.11435) |
| **PDF** | [2612.11435.pdf](https://arxiv.org/pdf/2612.11435) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) |

---

## 核心贡献

> Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers.

1. Right: We propose recursion-aware post-training.
2. We find that post-training draws down this budget.
3. Our contributions are as follows.
4. (2) We find that this budget shrinks and becomes harder to reach across training stages, so that test-time routing helps before post-training but not after, and that the released RL stages never solve an out-of-reach instance.
5. (3) We show that post-training partly internalizes the recursive structure: on newly learned instances, its hidden-state updates align with the best recursion route more than with null routes.

---

## 技术方案

### 核心思想

Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline that adds multimodal continual pretraining, supervised fine-tuning, and reinforcement learning. We investigate whether the recursive structure that these methods rely on survives this pipeline. We measure a recursion budget, the fraction of instances that the default forward pass gets wrong but some recursion route gets right, by exhaustively evaluating every route in a small, closed recursion family. Tracking it across the training stages of several LLM and multimodal LLM (MLLM) families, we find that the budget is large in pretrained models and shrinks along the pipeline, and what remains becomes harder to reach. Test-time routing methods that improve the pretrained LLM give little or no gain after post-training. One reason is that post-training has already internalized part of the recursive structure into the default forward pass. On instances it newly solves, we find its hidden-state updates align with the best recursion route more than with null routes. Instead of recovering recursion at test time, we thus propose recursion-aware post-training, which adds a fixed per-category recursion route to the training forward pass as an inductive bias. At the same parameter count, it outperforms standard GSPO in reasoning and perception categories, though it requires one model per category and the category at inference.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Recent work has shown that frozen large language models (LLMs) can correct their own predictions by re-executing a block of their own layers. |
| 方法要点 2 | Prior methods exploit this recursive structure at inference time, either by searching for the right block to repeat or by training a router to select one. |
| 方法要点 3 | These evaluations target pretrained or instruction-tuned LLMs, whereas deployed models undergo a longer training pipeline that adds multimodal continual pretraining, supervised fine-tuning, and reinforcement learning. |
| 方法要点 4 | We investigate whether the recursive structure that these methods rely on survives this pipeline. |
| 方法要点 5 | We measure a recursion budget, the fraction of instances that the default forward pass gets wrong but some recursion route gets right, by exhaustively evaluating every route in a small, closed recursion family. |
| 方法要点 6 | Tracking it across the training stages of several LLM and multimodal LLM (MLLM) families, we find that the budget is large in pretrained models and shrinks along the pipeline, and what remains becomes harder to reach. |

---

## 公式

```math
1.23\times
M_{{\theta}}
0,\ldots,L{-}1
r_{0}=(0,\ldots,L{-}1)
0\leq s\leq e\leq L{-}1
r_{s,e}\;:=\;\bigl(0,\ldots,e,\;s,\ldots,e_{repeated block},\;e{+}1,\ldots,L{-}1\bigr)
```

---

## 实验结论

- **数据集**: InfographicVQA, OCRBench, DocVQA, CV-Bench, MMSI-Bench, SimpleVQA
- **基线**: InternVL3.5-2B
- **结果**:
  - Table 14 expands the per-category results of Table 2 to every individual benchmark and Table 15 reports an additional average-route experiment.
  - In all results, Baseline is the released InternVL3.5-2B on its default route r_{0} , Rec.
  - Baseline applies the recursion route at inference without training, GSPO is standard GSPO on identical data and schedule, and Rec.
  - GSPO is our recursion-aware GSPO.
  - Table 14 reports the full benchmark breakdown for the six independent per-category checkpoints.
  - Each checkpoint is trained on one 100 k Vero-600k category split through that category’s top-1 route and evaluated only on its own category’s held-out benchmarks.

---

## 局限性

- Recursive architectures may nonetheless keep structural advantages that post-training alone cannot recover.
- Whether a from-scratch recursive architecture avoids spending its own budget during SFT and RL is left for future work.
- Recursion-aware post-training trains one model per category, needs the category at inference, and leaves unseen categories to future work.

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
- **适用场景**: MLLM
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
