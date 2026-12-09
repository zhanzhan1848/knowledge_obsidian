---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, RAG, alignment, arxiv, benchmark, distillation, efficiency, hallucination]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08163
arxiv_id: 2612.08163
published: Submitted on 3 Dec 2026
---

# Learning What to Look At: Visual-Advantage On-Policy Distillation for MLLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Learning What to Look At: Visual-Advantage On-Policy Distillation for MLLMs |
| **作者** | Ningyuan Liu, Jusheng Zhang, Qinglin Zeng, Jin Jiang, Wenhao Wang, Keze Wang |
| **发表** | arXiv:2612.08163 (Submitted on 3 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.08163) |
| **PDF** | [2612.08163.pdf](https://arxiv.org/pdf/2612.08163) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Artificial Intelligence (cs.AI) |
| **备注** | Accepted at AAAI 2027. 17 pages, including supplementary material |

---

## 核心贡献

> Multimodal Large Language Models (MLLMs) still face challenges with fine-grained visual understanding.

1. To address this issue, we propose Visual-Advantage On-Policy Distillation (VA-OPD), a framework that makes visual dependence an explicit component of the distillation signal.
2. Our contributions are summarized as follows. i) We identify that the teacher target in standard multimodal on-policy distillation carries a strong language-prior bias, which limits the visual grounding of the distilled student model. ii) We propose VA-OPD, an efficient framework that leverages the token-level logit gap between an informative and a vision-corrupted teacher view to adjust the distillation target toward visually grounded tokens. iii) We demonstrate through extensive experiments on 4B and 9B models that VA-OPD improves fine-grained visual understanding and mitigates language-prior bias across multiple benchmarks, overcoming the holistic regressions associated with RL and privileged-view targets without adding inference-time overhead.

---

## 技术方案

### 核心思想

Multimodal Large Language Models (MLLMs) still face challenges with fine-grained visual understanding. Recent on-policy distillation (OPD) frameworks have emerged as an effective paradigm to improve model alignment by leveraging a stronger or privileged teacher view. However, a common issue in distilling MLLMs is that the teacher's target distribution naturally carries strong language priors inherited from the underlying language model. This can cause the distilled model to rely excessively on textual context rather than visual evidence, potentially reinforcing hallucinations. To alleviate this issue, we propose Visual-Advantage On-Policy Distillation (VA-OPD). Specifically, alongside the standard informative view, we introduce a vision-corrupted negative view to isolate the language prior. By measuring the token-level logit gap between these two views, we adjust the teacher's target distribution to amplify tokens that heavily depend on visual content, while employing a plausibility gate to maintain grammatical well-formedness. This approach allows the student model to learn explicit visual grounding during training without introducing any inference-time overhead. Experiments demonstrate that VA-OPD consistently improves fine-grained visual understanding across multiple benchmarks and effectively mitigates language-prior bias, offering an efficient and robust distillation paradigm for MLLMs.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Multimodal Large Language Models (MLLMs) still face challenges with fine-grained visual understanding. |
| 方法要点 2 | Recent on-policy distillation (OPD) frameworks have emerged as an effective paradigm to improve model alignment by leveraging a stronger or privileged teacher view. |
| 方法要点 3 | However, a common issue in distilling MLLMs is that the teacher's target distribution naturally carries strong language priors inherited from the underlying language model. |
| 方法要点 4 | This can cause the distilled model to rely excessively on textual context rather than visual evidence, potentially reinforcing hallucinations. |
| 方法要点 5 | To alleviate this issue, we propose Visual-Advantage On-Policy Distillation (VA-OPD). |
| 方法要点 6 | Specifically, alongside the standard informative view, we introduce a vision-corrupted negative view to isolate the language prior. |

---

## 公式

```math
\pi_{\theta}
\pi_{\phi}
\ell^{+}
\ell^{-}
s_{t}=(q,v,y_{<t})
\pi_{\theta}(a_{t}\mid s_{t})
```

---

## 实验结论

- **数据集**: CV-Bench, HR-Bench, ZoomBench
- **基线**: Qwen3.5-4B, Qwen3.5-9B
- **结果**:
  - Table 1: Main results at the 4B and 9B scales across eight fine-grained and holistic benchmarks.
  - Best per column within each scale in bold .
  - Method V ∗ HR-4K HR-8K Zoom MMStar CV-Bench MMVP POPE Avg.
  - 4B models Qwen3.5-4B 84.29 84.38 80.13 47.69 78.53 87.13 76.67 88.28 78.39 GRPO 83.77 82.63 78.25 55.38 70.60 87.24 79.33 86.37 77.95 DAPO 84.82 84.00 78.00 55.74 72.27 86.95 79.33 86.62 78.47 SFT 78.01 79.75 76.38 54.67 68.40 85.70 78.33 87.48 76.09 OPSD 85.34 82.25 79.38 53.85 75.07 87.27 78.68 88.83 78.83 Vision-OPD 89.53 83.00 80.62 58.82 77.93 87.00 77.67 88.93 80.44 VA-OPD 90.05 86.62 82.38 
  - At 4B, VA-OPD attains the best average accuracy at 81.57 and leads on six of the eight benchmarks, including the hardest fine-grained benchmark V ∗ at 90.05 , both HR-Bench resolutions, ZoomBench, CV-Bench, and MMStar.
  - The reinforcement-learning and off-policy baselines improve some fine-grained scores over the base model but degrade sharply on holistic understanding: MMStar falls to 68.40 for SFT, 70.60 for GRPO, and 72.27 for DAPO, well below the base model at 78.53 .

---

## 局限性

- We presented Visual-Advantage On-Policy Distillation, a method that makes visual dependence an explicit part of the distillation target for MLLMs.
- By contrasting an informative teacher view with a vision-corrupted view, VA-OPD estimates how much each token relies on the image and reshapes the teacher target to amplify visually grounded decisions, with a plausibility gate that preserves well-formedness.
- The method integrates into a standard on-policy distillation loop, adds only a bounded training-time cost, and leaves inference unchanged.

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
- **适用场景**: MLLM, RAG, benchmark, efficiency
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
