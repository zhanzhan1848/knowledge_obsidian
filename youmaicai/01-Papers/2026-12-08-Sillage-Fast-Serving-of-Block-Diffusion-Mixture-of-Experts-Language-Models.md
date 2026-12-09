---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MoE, arxiv, attention, inference, language-model, paper, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10463
arxiv_id: 2612.10463
published: Submitted on 7 Dec 2026
---

# Sillage: Fast Serving of Block-Diffusion Mixture-of-Experts Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Sillage: Fast Serving of Block-Diffusion Mixture-of-Experts Language Models |
| **作者** | Sungyoon Kim, Ki-Hwan Kim, Youngjun Kim, Jin Yoo, Hyojung Lee, Kihyo Moon |
| **发表** | arXiv:2612.10463 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.10463) |
| **PDF** | [2612.10463.pdf](https://arxiv.org/pdf/2612.10463) |
| **代码** | 未公开 |
| **学科** | Distributed, Parallel, and Cluster Computing (cs.DC) ; Computation and Language (cs.CL); Machine Learning (cs.LG) |
| **备注** | 13 pages, 6 figures, 7 tables |

---

## 核心贡献

> Diffusion large language models (dLLMs) have recently emerged as an alternative to autoregressive models, predicting multiple masked tokens at once and refining them over several denoising steps.

1. In this paper we present Sillage, a serving framework for diffusion MoE LLMs that addresses these costs in both the engine and the kernel.
2. This paper makes the following contributions.

---

## 技术方案

### 核心思想

Diffusion large language models (dLLMs) have recently emerged as an alternative to autoregressive models, predicting multiple masked tokens at once and refining them over several denoising steps. Models such as LLaDA~2.0 and 2.1 apply this to one block of tokens at a time and combine it with Mixture-of-Experts (MoE) backbones. Although larger batches generally improve serving throughput by raising GPU utilization, increasing the batch size from 32 to 512 yields only a 1.7$\times$ throughput gain for LLaDA~2.0-mini on SGLang. This is mainly due to four costs that every denoising step repeats: host-side batch rebuilding, full-vocabulary logit gathering in the lm-head, recomputation of committed tokens whose KV no longer changes, and a tensor-parallel all-reduce after every attention and MoE layer. We present Sillage, a serving framework for diffusion MoE models that consists of two parts. A freeze-aware asynchronous block-decoding engine keeps the whole denoising step, including the commit decision, on the device in one CUDA-graph, so that the host never rebuilds the batch. In the same graph, the lm-head returns far less information per token than full-vocabulary logits, and committed tokens whose KV has settled leave the forward pass. An expert-parallel megakernel, one persistent kernel per MoE layer that fuses dispatch, expert computation, and combine, removes the MoE all-reduce. It also recovers the time that standard expert parallelism loses to uneven expert load, by filling the waits on each GPU with the shared expert and letting lightly loaded GPUs borrow experts from the busiest one. In offline inference on 8$\times$ H100, Sillage is 2.8-4.2$\times$ faster than SGLang on the 16B LLaDA models and 1.9-2.5$\times$ on the 100B models. Furthermore, in online serving und

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Diffusion large language models (dLLMs) have recently emerged as an alternative to autoregressive models, predicting multiple masked tokens at once and refining them over several denoising steps. |
| 方法要点 2 | Models such as LLaDA~2.0 and 2.1 apply this to one block of tokens at a time and combine it with Mixture-of-Experts (MoE) backbones. |
| 方法要点 3 | Although larger batches generally improve serving throughput by raising GPU utilization, increasing the batch size from 32 to 512 yields only a 1.7$\times$ throughput gain for LLaDA~2.0-mini on SGLang. |
| 方法要点 4 | This is mainly due to four costs that every denoising step repeats: host-side batch rebuilding, full-vocabulary logit gathering in the lm-head, recomputation of committed tokens whose KV no longer changes, and a tensor-parallel all-reduce after every attention and MoE layer. |
| 方法要点 5 | We present Sillage, a serving framework for diffusion MoE models that consists of two parts. |
| 方法要点 6 | A freeze-aware asynchronous block-decoding engine keeps the whole denoising step, including the commit decision, on the device in one CUDA-graph, so that the host never rebuilds the batch. |

---

## 公式

```math
\tau=0.5
\tau=0.7
s=\max(256,R/8)
T\times V
lse=\log\sum_{r}\exp(lse_{r})
\exp(\max-lse)
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Ablation on 8 \times H100, GSM8K.
  - Change in wall time when one mechanism is turned off, relative to full Sillage (positive = the mechanism helps).
  - Entries are medians of three runs, except the full Sillage wall times of the mini profiles at batch 128 and of the 2.1-mini presets at batch 512, which are single runs.
  - The engine-only variant keeps the whole engine and replaces the megakernel by standard fused MoE plus collectives. n/a = mechanism off by policy.
  - 2.0-mini 2.1-mini Speed 2.1-mini Quality 2.0-flash 2.1-flash Speed 2.1-flash Quality Variant 128 512 128 512 128 512 64 128 64 128 64 128 Full Sillage wall time (s) 102.29 70.56 63.56 56.31 74.44 66.89 401.00 299.65 253.92 196.47 293.87 215.22 no shared-expert filler +6.0 +8.8 +4.9 n/a +5.0 n/a +4.8 +9.4 +3.7 +9.3 +6.5 +10.7 no expert borrowing n/a +11.9 +4.1 +11.6 n/a +11.4 +5.0 +8.1 +4.9 +11.0 n
  - Wall time of the engine-only variant over that of full Sillage against tokens per step (batch \times 32), GSM8K, 8 \times H100, six profiles.

---

## 局限性

- At batch 1 with short prompts, Sillage is 1.1–2.0 \times slower than SGLang and 1.9–2.6 \times slower than dInfer.
- A single block (32 tokens by default) spread over 256 experts leaves every tile padded and every task at its fixed cost, and the freeze-aware engine has almost nothing to skip.
- A deployment with mostly single, short requests should therefore use the standard fused MoE path, which the engine also supports (§ 6.5 ).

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
- **适用场景**: LLM 通用研究
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
