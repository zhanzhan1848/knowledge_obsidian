---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, arxiv, multimodal, paper, prompt-engineering]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2611.08860
arxiv_id: 2611.08860
published: Submitted on 6 Nov 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# Mind the Divergence: Divergence-Guided Reliability-Aware Fusion and Adaptive LLM Prompting for Conversational Emotion Recognition

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Mind the Divergence: Divergence-Guided Reliability-Aware Fusion and Adaptive LLM Prompting for Conversational Emotion Recognition |
| **作者** | Jingwen Wang, Jiao Li, Yuhang Qian, Yuyin Wang, Min Zhang |
| **发表** | arXiv:2611.08860 (Submitted on 6 Nov 2026 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2611.08860) |
| **PDF** | [2611.08860.pdf](https://arxiv.org/pdf/2611.08860) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) ; Sound (cs.SD) |
| **备注** | Accepted by AAAI 2027 |

---

## 核心贡献

> Multimodal emotion recognition in conversations (MERC) integrates textual, acoustic, and visual cues to identify utterance-level emotions.

1. Translating this principle into a computational framework, we propose MiD-ERC, a divergence-centric framework for MERC.
2. Our contributions are summarized as follows: • We introduce inter-modal predictive divergence as a continuous, source-agnostic control signal that requires no conflict-specific annotations. • We develop divergence-guided cross-modal gating and divergence-modulated reliability weighting to regulate information exchange and evidence aggregation. • We propose divergence-conditioned adaptive LLM prompting to adjust the use of fused and modality-specific evidence under different divergence levels. • Experiments on IEMOCAP and MELD demonstrate state-of-the-art (SOTA) performance and show larger improvements on high-divergence samples.

---

## 技术方案

### 核心思想

Multimodal emotion recognition in conversations (MERC) integrates textual, acoustic, and visual cues to identify utterance-level emotions. However, existing approaches generally do not explicitly adapt multimodal processing to the degree of inter-modal predictive disagreement. In real conversations, semantic incongruity, concealed emotion, noisy observations, and ambiguity can affect modality-specific emotional evidence differently, while the reliability of individual modalities varies across samples. Rather than identifying each source of inconsistency separately, we model their common consequence for emotion recognition as predictive disagreement among unimodal emotion distributions over the same emotion-label set. Such disagreement makes indiscriminate fusion prone to propagating unreliable or competing evidence. Inspired by the Brunswik Lens Model, we propose MiD-ERC, a divergence-centric framework that quantifies inter-modal predictive disagreement using a normalized divergence score and estimates sample-specific modality reliability. MiD-ERC uses these signals to coordinate divergence-guided cross-modal gating, divergence-modulated reliability weighting, and divergence-conditioned adaptive LLM prompting. The framework is trained end-to-end using only standard emotion annotations, without requiring additional conflict labels, auxiliary data construction, or external retrieval modules. Experiments on IEMOCAP and MELD demonstrate that MiD-ERC achieves state-of-the-art performance, with particularly pronounced improvements on high-divergence samples.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | We propose MiD-ERC, a divergence-centric framework for MERC, as illustrated in Figure 2 . |
| 方法要点 2 | MiD-ERC models heterogeneous cross-modal inconsistencies through their common consequence for emotion recognition: predictive disagreement among unimodal emotion distributions. |
| 方法要点 3 | It quantifies this disagreement using a normalized inter-modal predictive divergence score and complements it with sample-specific modality reliability estimates. |
| 方法要点 4 | Together, these signals coordinate three stages of multimodal processing: divergence-guided cross-modal gating regulates information exchange, divergence-modulated reliability weighting controls evidence aggregation, and divergence-conditioned adaptive LLM prompting adjusts how the LLM uses fused and modality-specific evidence. |
| 方法要点 5 | Rather than identifying the specific source of disagreement, MiD-ERC adapts the overall processing pipeline when unimodal predictions provide competing emotional evidence. |
| 方法要点 6 | The following subsections describe these components in detail. |

---

## 公式

```math
\{u_{1},u_{2},\dots,u_{T}\}
\{s_{1},s_{2},\dots,s_{T}\}
x_{i}^{t}
x_{i}^{a}
x_{i}^{v}
y_{i}\in\{1,2,\dots,K\}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 4 reports component ablation studies validating their effectiveness.
  - Section 4.6 will further detail the mechanisms of predictive divergence and reliability.
  - Impact of multimodal information.
  - Text-only input drops W-F1 by 2.03% and 1.45% on IEMOCAP and MELD, respectively.
  - Incorporating the acoustic modality recovers much of this gap, with the tri-modal model achieving the best overall performance.
  - These results demonstrate the complementary contributions of acoustic and visual cues, supporting the use of multimodal evidence for MERC.

---

## 局限性

- Table 2 shows that MiD-ERC achieves the best overall performance, with 73.44% Acc and 73.38% W-F1 on IEMOCAP, and 71.79% Acc and 70.60% W-F1 on MELD.
- Compared with Qwen2.5-7B-Instruct using only task-specific SFT, it improves Acc by 2.83% and 2.94%, and W-F1 by 2.63% and 3.62% on the two datasets, respectively.
- It also exceeds Causal-ERC by 1.84% and 1.71% in Acc, and by 1.92% and 1.58% in W-F1, while outperforming the strongest non-LLM baseline, CFN-ESA, by 2.34% and 3.90% in W-F1.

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
- **适用场景**: RAG
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
