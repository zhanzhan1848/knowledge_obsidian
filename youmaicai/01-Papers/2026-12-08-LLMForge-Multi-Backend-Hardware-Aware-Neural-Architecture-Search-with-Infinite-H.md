---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, attention, code-generation, efficiency, evaluation, language-model, paper, pretraining]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2605.17653
arxiv_id: 2605.17653
published: Submitted on 17 May 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# LLMForge: Multi-Backend Hardware-Aware Neural Architecture Search with Infinite-Head Attention for Edge Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | LLMForge: Multi-Backend Hardware-Aware Neural Architecture Search with Infinite-Head Attention for Edge Language Models |
| **作者** | Xinting Jiang, Junyi Luo, Ruichen Qi, Quan Cheng, Kauna Lei, Ben Laurie, Gregory Kielian, Mehdi Saligane |
| **发表** | arXiv:2605.17653 (Submitted on 17 May 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2605.17653) |
| **PDF** | [2605.17653.pdf](https://arxiv.org/pdf/2605.17653) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Efficient language model deployment requires architectures that balance model quality with the energy and latency costs of the target hardware.

1. Transformer-based language models now power a wide range of edge workloads, from on-device translation to real-time speech recognition .
2. On-device deployment is attractive for privacy, reliability, latency, and operating cost, yet recent mobile-inference studies show that on-device LLM execution is memory-bound and energy-limited under tight thermal budgets , a regime in which autoregressive decoding repeatedly incurs expensive weight and KV-cache memory traffic.
3. Post-training compression techniques such as quantization and pruning reduce these costs incrementally but leave the underlying architectural degrees of freedom unexplored.
4. What architectural choices lead to edge efficiency under restrained parameter and resource budgets remains an open question.

---

## 技术方案

### 核心思想

Efficient language model deployment requires architectures that balance model quality with the energy and latency costs of the target hardware. We present LLMForge, a hardware-aware neural architecture search framework for pretrained language models. Its Infinite-Head Attention parameterization decouples query-head count from head dimensions and allows separate query/key and value widths. Together with variable key-value grouping and MLP widths, this defines a flexible search space for capacity allocation within and across layers. To evaluate candidates efficiently, LLMForge converts each pretrained model into an elastic supernet and jointly trains sampled subnetworks with shared weights, avoiding separate candidate training during search. Four interchangeable backends provide GPU measurements, accelerator modeling, joint model-chip optimization, and cost prediction from smartwatch measurements. Their cost evaluations guide multi-objective search alongside supernet validation loss, allowing the selected architectures to adapt to both the hardware backend and the optimization objectives. We evaluate the framework using five pretrained models spanning 135M-4B parameters. Across eight model-accelerator configurations, the search reduces modeled energy per token by a median of 8.4% relative to uniform scaling at matched supernet validation loss. Each supernet trains on at most 0.0082% of its base model's pretraining tokens, and on physical hardware the searched models lower measured energy per token by 7.6% on a Pixel Watch 5 and decode energy per token by 4.0 to 8.9% on an H100.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | LLMForge runs a multi-objective evolutionary search over IHA-parameterized Transformer architectures. |
| 方法要点 2 | Forge-Former predicts each candidate’s validation loss at a fraction of train-from-scratch cost, a pluggable hardware backend reports deployment cost, and an optional surrogate-refinement event keeps Forge-Former aligned with the evolving population. |
| 方法要点 3 | Figure 1 summarizes this pipeline. |
| 方法要点 4 | We detail each in turn: IHA in § 3.1 , Forge-Former in § 3.2 , and Forge-DSE in § 3.3 . |
| 方法要点 5 | Figure 1 : Forge-DSE pipeline. |
| 方法要点 6 | Top: the four-stage outer loop with co-evolving Forge-Former feedback. |

---

## 公式

```math
\sim\!400\times
\rho=0.75
\tau=0.58
2.5\times
d_{model}
d_{model}=n_{h}\cdot d_{h}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 6 reports the NSGA-II settings for each of the five searches presented in § 4 .
  - The four Forge-Former driven searches (ZEUS, Gemmini, Eyeriss, FLAT) share the same surrogate-with-co-evolution recipe and differ only in the hardware backend used to evaluate latency and energy.
  - The rDXE search instead trains every evaluated candidate from scratch and runs at a smaller per-evaluation budget under tighter feasibility gates that keep the population on the SmolLM2-360M scale.
  - Table 6 : Per-experiment NSGA-II configuration for the five searches in § 4 .
  - The four Forge-Former-driven runs share the surrogate, co-evolution cadence, and budget, and differ only in the HW backend (top rows).
  - The rDXE search uses training-from-scratch evaluation and tighter feasibility constraints.

---

## 局限性

- We presented LLMForge, a hardware-aware NAS framework for edge Transformer language models that composes three contributions into a single NSGA-II loop.
- Infinite-Head Attention (IHA) treats head count, KV groups, and query/key and value dimensions as independent per-layer variables, broadening the per-layer attention design space by \sim\!400\times over grouped-query attention under the ranges of Table 3 .
- Forge-Former is an encoder-based accuracy surrogate that ranks IHA candidates with notably higher rank-correlation fidelity than flat MLP and tree-based baselines.

---

## 相关工作

- [[large-language-model]]
- [[multimodal-llm]]
- [[retrieval-augmented-generation]]
- [[llm-post-training]]
- [[chain-of-thought]]

---

## 实现建议

- **实现难度**: 中
- **适用场景**: efficiency
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
