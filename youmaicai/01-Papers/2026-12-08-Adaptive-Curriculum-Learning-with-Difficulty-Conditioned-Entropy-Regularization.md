---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, RLHF, arxiv, efficiency, fine-tuning, inference, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08005
arxiv_id: 2612.08005
published: Submitted on 30 Aug 2026
---

# Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models |
| **作者** | Mahmoud Elgenedy |
| **发表** | arXiv:2612.08005 (Submitted on 30 Aug 2026) |
| **主分类** | cs.LG |
| **链接** | [原文](https://arxiv.org/abs/2612.08005) |
| **PDF** | [2612.08005.pdf](https://arxiv.org/pdf/2612.08005) |
| **代码** | [GitHub](['<think>\nLet me try to find a way to get to 82 using these numbers.\n\nFirst attempt:\n83 - 78 = 5\n5 + 1 = 6\n6 + 39 = 45\n\nNot helping.\n\nSecond attempt:\n78 - 83 = -5\n-5 + 39 = 34\n83 - 34 = 49\n\nNot working.\n\nThird attempt:\n83 - 78 = 5\n5 * 39 = 195\n195 - 1 = 194\n\nNot working.\n\nFourth attempt:\n78 / 39 = 2\n83 - 2 = 81\n81 + 1 = 82\n\nThis works!\n</think>\n<answer> (83 - (78 / 39)) + 1 </answer>\n<think>\nLet me verify:\n78 / 39 = 2\n83 - 2 = 81\n81 + 1 = 82\n\nYes, this reaches our target of 82.\n</think>']) |
| **学科** | Machine Learning (cs.LG) |

---

## 核心贡献

> Reinforcement learning (RL) fine-tuning has been shown to significantly improve reasoning capabilities of large language models (LLMs).

1. LLMs develop broad linguistic knowledge through pretraining on massive text data.
2. However, pretraining alone is not enough to achieve high accuracy on task-specific applications.
3. Pretraining teaches the model the statistical structure of language (predict next token), but does not teach how to reason through a problem or produce a correct answer of a question.
4. To bridge this gap, post-training phase is required to fine-tune the model to task-relevant feedback which helps direct the model behavior toward the desired capability Zhang et al.

---

## 技术方案

### 核心思想

Reinforcement learning (RL) fine-tuning has been shown to significantly improve reasoning capabilities of large language models (LLMs). However, during early training stages of hard tasks, base model rarely solves a problem and reward signal becomes very sparse, making early-stage RL optimization challenging and very inefficient. In addition, using a flat entropy regularization to encourage exploration for hard tasks is suboptimal. We propose combining adaptive curriculum RL training with difficulty based entropy regularization to enhance Reinforce Leave-One-Out (RLOO) algorithm. Specifically, adaptively increasing curriculum complexity based on training accuracy allows the model to warm up fast on easier examples to reach acceptable accuracy, then gradually transition toward more difficult reasoning tasks. In addition, difficulty-conditioned entropy regularization encourages more exploration for difficult examples while avoids unnecessary exploration noise for easier ones. For the Countdown arithmetic reasoning, our proposed combined technique achieves up to 44.7\% and 51.2\% pass@1 on medium and hard difficulty questions respectively, outperforms best settings of flat entropy baselines, while preserving performance at pass@16 knowledge ceiling. In other words, baseline flat entropy tuning can either help with reliability or knowledge ceiling, while our proposed algorithm is shown to enhance reliability while maintaining knowledge ceiling. We also observe smoother training dynamics and better generalization with curriculum learning, especially with an extended intermediate difficulty stage. Our results highlight that complementing RL fine-tuning with adaptive curriculum and difficulty-based exploration yields more robust and efficient training.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Our method enhances base RLOO algorithm with two key components: an adaptive three-stage curriculum learning and difficulty-conditioned entropy regularization. |

---

## 公式

```math
y^{(1)},\ldots,y^{(k)}\sim\pi_{\theta}(\cdot\mid x)
\nabla\log\pi_{\theta}(y^{(i)}\mid x)
L_{PG}=1{k}\sum_{i=1}^{k}w(y^{(i)},x)A_{RLOO}^{(i)}\nabla\log\pi_{\theta}(y^{(i)}\mid x),\quad y^{(1)},\ldots,y^{(k)}\overset{i.i.d.}{\sim}\pi_{\theta}(\cdot\mid x)
where\quad A_{RLOO}^{(i)}=R(y^{(i)},x)-1{k-1}\sum_{j\neq i}R(y^{(j)},x)
w(y,x)=\exp\!\left(\log\pi_{\theta}(y\mid x)-\log\mu(y\mid x)\right)
L=L_{PG}+\lambda_{KL}\,L_{KL}-\lambda_{H}\,L_{H}
```

---

## 代码片段

```python
<think>
Let me try to find a way to get to 82 using these numbers.

First attempt:
83 - 78 = 5
5 + 1 = 6
6 + 39 = 45

Not helping.

Second attempt:
78 - 83 = -5
-5 + 39 = 34
83 - 34 = 49

Not working.

Third attempt:
83 - 78 = 5
5 * 39 = 195
195 - 1 = 194

Not working.

Fourth attempt:
78 / 39 = 2
83 - 2 = 81
81 + 1 = 82

This works!
</think>
<answer> (83 - (78 / 39)) + 1 </answer>
<think>
Let me verify:
78 / 39 = 2
83 - 2 = 81
81 + 1 = 82

Yes, this reaches our target of 82.
</think>
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Table 5 shows the main results of the pass@k.
  - The key finding is that flat entropy tuning suffers a trade-off between reliability (pass@1) and knowledge ceiling (pass@16), whereas our method avoids this trade-off (achieving the highest pass@1 while fully maintaining the pass@16 ceiling), • Flat high \lambda ( 10^{-3} ): strong pass@16 ceiling (medium: 70.3\% , hard: 70.5\% ) but poor pass@1 reliability (medium: 38.2\% , hard: 46.0\% ) due to 
  - Medium Hard Method Pass@1 Pass@16 Pass@1 Pass@16 Flat High \lambda ( 10^{-3} ) 38.2% 70.3% 46.0% 70.5% Flat Low \lambda ( 2{\times}10^{-4} ) 43.6% 61.2% 47.6% 67.0% Diff-Entropy Only (equal-med-hard) 42.3% 69.1% 48.5% 68.2% Combined (Ours, \tau_{2}{=}0.4 ) 44.7% 69.9% 51.2% 70.8% Table 5: Pass@k evaluation on medium and hard difficulty subsets.
  - Our combined method achieves the best reliability (pass@1) while fully maintaining the knowledge ceiling (pass@16), resolving the trade-off present in flat-entropy baselines.

---

## 局限性

- Hence, investigating these two hypotheses is an interesting direction for future work, for instance, by evaluating a curriculum that introduces medium and hard problems simultaneously, or if there is a way to estimate the solution-space and use it for splitting instead of target value.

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
- **适用场景**: RAG, efficiency
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
