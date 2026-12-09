---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RLHF, alignment, arxiv, fine-tuning, language-model, paper, preference-optimization, tokenization]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08568
arxiv_id: 2612.08568
published: Submitted on 5 Dec 2026
---

# Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning |
| **作者** | Dun Yuan, Di Wu, Xue Liu |
| **发表** | arXiv:2612.08568 (Submitted on 5 Dec 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.08568) |
| **PDF** | [2612.08568.pdf](https://arxiv.org/pdf/2612.08568) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) |
| **备注** | Published as a conference paper at ICLR 2026 |

---

## 核心贡献

> Reinforcement learning from human feedback (RLHF) with proximal policy optimization (PPO) is widely used but often yields less diverse outputs than supervised fine-tuning, suggesting an effect in which the policy's support contracts during on-policy optimization.

1. To overcome these limitations, we propose Contraction-Aware PPO (CaPPO) .
2. The main contributions of this work are as follows: • We verify the existence of policy contraction in PPO-based RLHF and introduce SRR as a direct, decoding-agnostic measure of support preservation. • We present CaPPO with entropy scheduling as a drop-in extension that balances reward maximization with KL control and entropy maintenance through a Pareto-motivated multi-objective update. • We empirically verify contraction and show that CaPPO mitigates it across Qwen, Llama, and Mistral backbones on HH-RLHF, Summarize-from-Feedback, and UltraFeedback, improving SRR and diversity at competitive or higher win rates.

---

## 技术方案

### 核心思想

Reinforcement learning from human feedback (RLHF) with proximal policy optimization (PPO) is widely used but often yields less diverse outputs than supervised fine-tuning, suggesting an effect in which the policy's support contracts during on-policy optimization. We formalize this "policy contraction" with the Support Retention Ratio (SRR) - the share of SFT completions that retain non-negligible probability under the RL policy - and additionally track token-entropy, Kullback-Leibler (KL) divergence to the reference, and repetition. We propose Contraction-Aware PPO (CaPPO), a minimum-norm multi-gradient update that co-optimizes reward, entropy, and KL, paired with a controller that steers exploration toward a target token entropy. On HH-RLHF, Summarize-from-Feedback, and UltraFeedback with Qwen2-7B, Qwen2.5-14B, Mistral-7B-Instruct, and Llama-3-8B-Instruct, CaPPO increases win rate by 2 to 4 points over PPO and improves diversity, gaining 0.2 to 0.3 higher SRR. The gains persist under decoding sweeps and are robust to reward scaling and critic variance. Treating reward, diversity, and stability as first-class objectives, CaPPO mitigates contraction without sacrificing alignment performance.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | We aim to mitigate policy contraction in PPO-based RLHF, where the policy’s support narrows over training, reducing entropy and diversity. |
| 方法要点 2 | We introduce two complementary components: (i) CaPPO, which treats reward, entropy, and KL as peer objectives and selects a Pareto-improving update at each step; and (ii) an entropy-scheduling controller that stabilizes exploration by steering token entropy toward a target. |
| 方法要点 3 | Throughout, \pi_{\text{ref}} denotes the SFT reference policy, \pi_{\theta} the trainable policy, and \mathcal{R}(x,y) a preference-model score. |
| 方法要点 4 | Sequence log-likelihoods are length-normalized unless otherwise stated. |

---

## 公式

```math
H\;=\;E_{x,\,y\sim\pi_{\theta}(\cdot\!\mid\!x)}\!\Big[-1{|y|}\log\pi_{\theta}(y\mid x)\Big],\qquadKL(\pi_{\theta}\,\|\,\pi_{ref}).
SRR(\tau)\;=\;E_{x}\,\Pr_{y\sim\pi_{ref}(\cdot\mid x)}\!\Big[1{|y|}\log\pi_{\theta}(y\mid x)\geq\tau\Big],
3.88\!\to\!3.42
3.90\!\to\!3.50
\approx 0.45
\pi_{ref}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen2.5-14B, Llama-3-8B, Qwen, Llama, Mistral, Qwen2-7B
- **结果**:
  - Table 3 reports preference win rates relative to SFT across the three RLHF datasets and four model backbones.
  - Several consistent observations emerge.
  - PPO provides a clear improvement over SFT in all cases, raising the win rate by 7–15 points depending on model size and dataset.
  - For example, Qwen2.5-14B on HH-RLHF climbs from 50.0 to 65.1\!\pm\!0.7 , while Llama-3-8B on UltraFeedback increases from 50.0 to 62.4\!\pm\!0.8 .
  - These gains confirm the effectiveness of on-policy RL in extracting the reward-model signal.
  - However, the pattern also shows that PPO improvements plateau at a relatively narrow margin, suggesting that further win-rate gains are difficult without additional intervention.

---

## 局限性

- We investigated policy contraction in PPO-based RLHF, an effect where the policy’s support progressively narrows during on-policy fine-tuning.
- We provided both diagnostic tools and training-time remedies.
- We combined conventional degeneration metrics with entropy and KL trajectories on the diagnostic side, and introduced SRR as a direct, decoding-agnostic measure of support overlap with the SFT reference.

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
