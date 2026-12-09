---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MoE, arxiv, benchmark, evaluation, language-model, paper, pretraining, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08911
arxiv_id: 2612.08911
published: Submitted on 5 Dec 2026
---

# ET-IEU: Entropy-Tempered Intrinsic Expert Uncertainty for Routing in Mixture-of-Experts Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | ET-IEU: Entropy-Tempered Intrinsic Expert Uncertainty for Routing in Mixture-of-Experts Language Models |
| **作者** | Xinyu Zhu, Zhen Zhou, Hong Li, Yunyang Shi, Zhiyuan Liu, Li Liuzheng |
| **发表** | arXiv:2612.08911 (Submitted on 5 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.08911) |
| **PDF** | [2612.08911.pdf](https://arxiv.org/pdf/2612.08911) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |
| **备注** | 10 pages, 5 figures, submitted to AAAI 2027. This is an arXiv preprint |

---

## 核心贡献

> Mixture-of-Experts (MoE) architectures have emerged as an effective paradigm for scaling large language models (LLMs) by enabling conditional computation over a large number of specialized experts.

1. We introduce Entropy-Tempered Intrinsic Expert Uncertainty (ET-IEU), a candidate-reranking framework for sparse MoE language models.
2. Our main contributions are as follows: • We distinguish router-side ambiguity from expert-side empirical support and local response stability, providing a candidate-level view of uncertainty for sparse MoE routing. • We propose ET-IEU, which combines two expert-internal uncertainty signals with entropy-tempered selective reranking while retaining the pretrained router as the proposal mechanism. • We show on Qwen3-30B-A3B continued pretraining that ET-IEU improves the reported core downstream average while preserving most pretrained top-k assignments, and we analyze this behavior through routing diagnostics and component ablations.

---

## 技术方案

### 核心思想

Mixture-of-Experts (MoE) architectures have emerged as an effective paradigm for scaling large language models (LLMs) by enabling conditional computation over a large number of specialized experts. However, existing sparse routing mechanisms primarily determine expert selection according to router-estimated token-expert affinity, which captures relative preference among experts but does not explicitly characterize whether a selected expert provides reliable and stable responses for the current token representation. Such a limitation becomes particularly relevant during large-scale adaptation, where repeated routing decisions continuously reshape the allocation of optimization signals across experts. To address this gap, we propose Entropy-Tempered Intrinsic Expert Uncertainty (ET-IEU), an uncertainty-aware routing framework that retains the pretrained router as the proposal mechanism while selectively revisiting ambiguous assignments. ET-IEU characterizes expert-internal uncertainty through activation-space evidence deviation and evidence-guided local instability, while router entropy controls when and how strongly these signals refine candidate rankings. The method introduces no additional trainable parameters or uncertainty-prediction heads and leaves checkpoint parameterization unchanged. We evaluate ET-IEU on Qwen3-30B-A3B across knowledge, language-understanding, and commonsense benchmarks. ET-IEU improves several downstream evaluations, including knowledge and language-understanding benchmarks, while maintaining stable routing behavior under selective expert reassignment. Further analysis reveals that expert-internal uncertainty provides complementary information beyond conventional router affinity, highlighting a new perspective for developing more reliable spars

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Consider the MoE layer, where l indexes the MoE layers in the backbone. |
| 方法要点 2 | Let \mathbf{h}_{t}^{(l)} denote the hidden representation of token t , with d being the model hidden dimension. |
| 方法要点 3 | The pretrained router produces logits over E experts: z^{(l)}_{t}=W^{(l)}_{r}\mathbf{h}^{(l)}_{t}\in\mathbb{R}^{E} (1) We denote its e -th component by z_{t,e}^{(l)} . |
| 方法要点 4 | The router selects the original top- k expert set \mathcal{S}_{t}^{(l)} , and the corresponding MoE output is computed as \mathbf{y}_{t}^{(l),\text{orig}}=\sum_{e\in\mathcal{S}_{t}^{(l)}}g_{t,e}^{(l),\text{orig}}f_{e}^{(l)}\left(\mathbf{h}_{t}^{(l)}\right) (2) where g_{t,e}^{(l),\text{orig}}=\frac{\exp\left(z_{t,e}^{(l)}\right)}{\sum_{j\in\mathcal{S}_{t}^{(l)}}\exp\left(z_{t,j}^{(l)}\right)},\quad |
| 方法要点 5 | ET-IEU therefore does not replace the pretrained router; instead, it uses expert-internal uncertainty to refine ambiguous decisions within a local candidate set while preserving the router’s learned preference. |
| 方法要点 6 | When several experts receive similar router logits, the original top- k selection becomes sensitive to small score variations. |

---

## 公式

```math
h_{t}^{(l)}
z^{(l)}_{t}=W^{(l)}_{r}h^{(l)}_{t}\inR^{E}
z_{t,e}^{(l)}
S_{t}^{(l)}
y_{t}^{(l),orig}=\sum_{e\inS_{t}^{(l)}}g_{t,e}^{(l),orig}f_{e}^{(l)}\left(h_{t}^{(l)}\right)
g_{t,e}^{(l),orig}=\frac{\exp\left(z_{t,e}^{(l)}\right)}{\sum_{j\inS_{t}^{(l)}}\exp\left(z_{t,j}^{(l)}\right)},\quad e\inS_{t}^{(l)}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen3-30B-A3B
- **结果**:
  - The acceptance rule is designed as an objective-consistency safeguard rather than a separate accuracy-optimization component.
  - (24) of the main paper, a proposed set is adopted only if U^{(l)}_{t,\mathrm{prop}}<U^{(l)}_{t,\mathrm{orig}}; otherwise, the original top- k set is retained.
  - The rule therefore gives a pointwise monotonicity guarantee under the candidate-relative IEU criterion, although it does not guarantee lower language-modeling loss.
  - We disable only this final filtering test while retaining the same initialization, sample order, \rho=0.3 entropy budget, candidate set, IEU score, and JVP computation.
  - In the w/o-Acceptance variant, every entropy-eligible proposal is applied directly, whether or not it lowers the mean candidate-relative IEU score.
  - Variant C-Eval MMLU BoolQ Avg.

---

## 局限性

- Broader model scales and sparse candidate evaluation remain important directions for future work.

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
- **适用场景**: benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
