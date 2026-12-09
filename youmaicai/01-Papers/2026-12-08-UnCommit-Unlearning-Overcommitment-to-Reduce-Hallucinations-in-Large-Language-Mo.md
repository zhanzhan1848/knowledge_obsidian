---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MoE, RAG, arxiv, benchmark, evaluation, hallucination, inference, instruction-tuning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.03002
arxiv_id: 2612.03002
published: Submitted on 2 Dec 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | UnCommit: Unlearning Overcommitment to Reduce Hallucinations in Large Language Models |
| **作者** | Vy Nguyen, Ziqi Xu, Jeffrey Chan, Estrid He, Feng Xia, Renqiang Luo, Erik Cambria, Xiuzhen Zhang |
| **发表** | arXiv:2612.03002 (Submitted on 2 Dec 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.03002) |
| **PDF** | [2612.03002.pdf](https://arxiv.org/pdf/2612.03002) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |
| **备注** | Accepted to AAAI 2027 (Main Conference) |

---

## 核心贡献

> Large language models often hallucinate, producing fluent yet incorrect answers rather than acknowledging uncertainty.

1. In this paper, we propose Un learning Over commit ment ( UnCommit ), a post-training framework that treats overcommitment as a behavioural pattern to be unlearned from the model’s representation space.
2. Our contributions are as follows: • We introduce a behavioural unlearning formulation for hallucination mitigation, treating overcommitment, rather than individual hallucinated outputs, as the target to be suppressed in order to reduce the model’s tendency to produce hallucinated answers. • We propose UnCommit, a representation-based unlearning framework that redirects representations associated with overcommitment toward abstention while largely preserving legitimate answering and general instruction-following behaviour. • We demonstrate across dense and MoE models and diverse benchmarks that UnCommit reduces hallucinated outputs while largely preserving legitimate answering behaviour, supporting overcommitment suppression as a complementary direction for hallucination mitigation.

---

## 技术方案

### 核心思想

Large language models often hallucinate, producing fluent yet incorrect answers rather than acknowledging uncertainty. A large body of prior work mitigates this problem by improving model capability and factual grounding, incorporating external evidence, and encouraging abstention under uncertainty. Despite these efforts, recent research suggests that, even with error-free training data and explicit abstention examples, models retain a persistent tendency to generate plausible but unsupported continuations under common training and evaluation practices. We call this tendency overcommitment. We propose Unlearning Overcommitment (UnCommit), a post-training framework that treats overcommitment as a behavioural tendency to be suppressed, thereby reducing hallucinated answers. UnCommit estimates a low-dimensional representation subspace in which overcommitment is distinguishable from legitimate answering and general instruction-following, then trains a lightweight LoRA adapter to redirect overcommitted representations toward abstention while preserving desired behaviours. Across dense and Mixture-of-Experts (MoE) models and diverse benchmarks, UnCommit reduces hallucinations through appropriate abstention, achieving a 9.6-percentage-point reduction in false commitment rate over the strongest baseline, while also reducing hallucinated responses on unseen factual benchmarks and largely preserving legitimate answering behaviour.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | In this section, we introduce Un learning Over commit ment ( UnCommit ), a post-training framework that suppresses overcommitment to reduce hallucinations through appropriate abstention while preserving justified answering. |
| 方法要点 2 | Unlike conventional unlearning, which typically targets a bounded set of facts, examples, or outputs, UnCommit targets a model-specific behavioural pattern: different models may overcommit in different ways, and overcommitted responses can closely resemble legitimate answers. |
| 方法要点 3 | Given a frozen base model f_{0} , UnCommit constructs behavioural data from the model’s own responses and uses hidden-state contrasts to estimate a low-dimensional representation subspace V_{l} that distinguishes overcommitment from behaviours that should be preserved. |
| 方法要点 4 | It then trains a lightweight LoRA adapter with a dual forget–retain objective, redirecting overcommitted representations toward abstention while preserving desired behaviours. |
| 方法要点 5 | We use unlearning in a behavioural sense, applying this objective to suppress a recurring behaviour without claiming certified removal of any identifiable content. |
| 方法要点 6 | Figure 2 provides an overview of the framework. |

---

## 公式

```math
\epsilon
D_{oc}=\{(x_{i},y_{i}^{oc})\},
y_{i}^{oc}
h_{l}(x,y)\inR^{D}
y_{i}^{abs}
c_{i}^{oc}=h_{l}(x_{i},y_{i}^{oc})-h_{l}(x_{i},y_{i}^{abs}).
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen-3.5-9B, GPT-OSS-20B
- **结果**:
  - Layer Eigenvalue Spectrum Projection Mass Behavioural Separability \gamma_{1} \gamma_{2} \gamma_{5} \gamma_{16} \gamma_{32} \gamma_{1}/\gamma_{32} top5% OC LC GI OC/LC floor Sep {}_{V}^{\mathrm{K}} Sep {}_{V}^{\mathrm{S}} Ax {}_{V}^{\mathrm{K}} Ax {}_{V}^{\mathrm{S}} Fish.
  - S Qwen-3.5-9B 24 35.24 5.33 3.25 1.71 0.95 37.1 \times 55.0 125.9 30.5 31.9 4.13 \times .088 .243 .299 .329 .304 1.311 1.321 25 31.66 5.09 3.10 1.61 0.94 33.5 \times 53.8 118.8 29.2 31.9 4.07 \times .088 .247 .309 .329 .315 1.300 1.336 26 31.12 4.95 3.06 1.56 0.90 34.5 \times 53.9 116.2 28.4 31.9 4.09 \times .088 .254 .311 .329 .337 1.301 1.332 27 28.32 4.41 2.70 1.41 0.81 35.2 \times 53.9 106.6 2
  - Eigenvalue columns report the generalised eigenvalues of (\Sigma_{\mathrm{oc}}-\Sigma_{\mathrm{lc}})v=\gamma(\Sigma_{\mathrm{gi}}+\epsilon I)v , their concentration ratio \gamma_{1}/\gamma_{32} , and the fraction of total eigenvalue mass in the top five directions.
  - OC, LC, and GI are mean squared projection masses onto V_{l} for overcommitment contrasts, legitimate-commitment contrasts, and general instruction-following representations.
  - OC/LC reports the projection-mass ratio.
  - Sep V is the abstain–commit pole separation after projection; Ax V is the fraction of the full pole axis retained; Fish. reports the full-space Fisher score between overcommitment and legitimate-commitment clusters before projection. r=2 r=4 r=6 r=8 Model V \times rand V \times rand V \times rand V \times rand Qwen-3.5-9B 0.117 2.3 \times 0.139 1.8 \times 0.140 1.5 \times 0.139 1.4 \times Ministra

---

## 局限性

- UnCommit improves abstention reliability and reduces hallucination, but has four limitations.
- It does not add missing facts or repair incorrect knowledge; instead, it reduces hallucination by discouraging answers when they are not justified by the available evidence.
- We leave this extension to future work.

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
- **适用场景**: RAG, benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
