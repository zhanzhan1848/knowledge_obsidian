---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, code-generation, compression, fine-tuning, language-model, paper, prompt-engineering, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09347
arxiv_id: 2612.09347
published: Submitted on 6 Dec 2026
---

# Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models |
| **作者** | Jiayi Chen, Guiling Wang |
| **发表** | arXiv:2612.09347 (Submitted on 6 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.09347) |
| **PDF** | [2612.09347.pdf](https://arxiv.org/pdf/2612.09347) |
| **代码** | [GitHub](['Rewrite the reasoning trace into a much shorter, self-contained version. Preserve every\nessential logical step, equation, key fact, and the conclusion. Do not solve a different\nproblem, add commentary, or include <think> tags. Return only the compressed reasoning, not\nthe final answer.\n\nProblem:\n{the question as prompted to the model}\n\nOriginal reasoning:\n{the reasoning of the full target, first 20,000 characters}\n\nCanonical final answer (preserve consistency): {reference answer}', 'If you took 100 photographs of the project 18 hours ago, and today 20% few photographs have\nbeen taken, then 20/100*100 = 20 fewer photographs of the project have been taken today.\nThe total number of photographs of the project that have been taken today is 100-20 =\n<<100-20=80>>80\nSo far, you’ve taken 80+100 = <<80+100=180>>180 photographs of the project.\nSince the target number of photographs is 300, the number of photographs that you need to\ntake to reach the target is 300-180 = <<300-180=120>>120', 'Eighteen hours ago, 100 photographs were taken. Today, 20% fewer are taken, which is $0.20\n\\times 100 = 20$ fewer, resulting in $100 - 20 = 80$ photographs today. The total taken so\nfar is $100 + 80 = 180$. To reach a target of 300, the remaining number needed is $300 - 180\n= 120$.\n\n\\boxed{120}', '[ARC-Challenge, key C]  Answer: (C) analogous structures.\n[SciQ, key A]           Answer: (A) pupil\n[ARC-Challenge, key C]  Answer: (C) They bring freshwater to land organisms.\n\n                        Reason: Rain and snow supply essential water for vegetation,\n                        which is crucial for most life on Earth.']) |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Does fine-tuning a small language model on shortened reasoning beat simply prompting the released model to be brief?

1. Training small language models on shortened reasoning is an active route to cheaper inference ( Xia et al., 2025 ; Sang et al., 2026 ; Griot et al., 2026 ; Lyu et al., 2026 ) .
2. The usual evaluation compares a model trained on short targets with one trained on full targets.
3. A practitioner has a third option that costs nothing: skip training and prompt the released, untouched model to be brief.
4. Whether training beats that option is the question a practitioner actually faces, and it is rarely the one measured.

---

## 技术方案

### 核心思想

Does fine-tuning a small language model on shortened reasoning beat simply prompting the released model to be brief? We fine-tuned Phi-4-mini-reasoning, Qwen3.5-2B and SmolLM3-3B on 6,000 examples with either their original reasoning or a compressed rewrite, and compared them with the untouched models on 4,462 held-out questions under a plan recorded in advance. Under that plan it did not: models trained on the rewrite used fewer tokens per correct answer than models trained on the original reasoning, but no fine-tuned model qualified to replace the untouched model prompted to be concise. The larger lesson is how easily this comparison is mismeasured. Grader bias: a rule-based grader wrongly rejected up to 25% of one untouched model's answers and almost none of the fine-tuned models' answers, which favours training. Shared decode seeds: passing one seed value with every request shifted whole result sets by more than their confidence intervals. Blocked training order: ordering the training examples by source changed the answer length of two of the three models trained on the original reasoning, and with it the size of the token saving. After correcting for all three pitfalls, every pre-specified result still pointed the same way, but the sizes of several effects changed substantially. We recommend validating the grader against human labels, drawing an independent seed for each request, and shuffling the training order.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Does fine-tuning a small language model on shortened reasoning beat simply prompting the released model to be brief? |
| 方法要点 2 | We fine-tuned Phi-4-mini-reasoning, Qwen3.5-2B and SmolLM3-3B on 6,000 examples with either their original reasoning or a compressed rewrite, and compared them with the untouched models on 4,462 held-out questions under a plan recorded in advance. |
| 方法要点 3 | Under that plan it did not: models trained on the rewrite used fewer tokens per correct answer than models trained on the original reasoning, but no fine-tuned model qualified to replace the untouched model prompted to be concise. |
| 方法要点 4 | The larger lesson is how easily this comparison is mismeasured. |
| 方法要点 5 | Grader bias: a rule-based grader wrongly rejected up to 25% of one untouched model's answers and almost none of the fine-tuned models' answers, which favours training. |
| 方法要点 6 | Shared decode seeds: passing one seed value with every request shifted whole result sets by more than their confidence intervals. |

---

## 公式

```math
R_{1}=TPC(rewritten-trained)/TPC(full-trained)
TPC(rewritten-trained)/TPC(untouched concise)
C\leq 0.8
D_{a}\geq-2
D_{s}\geq-2
2\cdot 10^{-5}
```

---

## 代码片段

```python
Rewrite the reasoning trace into a much shorter, self-contained version. Preserve every
essential logical step, equation, key fact, and the conclusion. Do not solve a different
problem, add commentary, or include <think> tags. Return only the compressed reasoning, not
the final answer.

Problem:
{the question as prompted to the model}

Original reasoning:
{the reasoning of the full target, first 20,000 characters}

Canonical final answer (preserve consistency): {reference answer}
If you took 100 photographs of the project 18 hours ago, and today 20% few photographs have
been taken, then 20/100*100 = 20 fewer photographs of the project have been taken today.
The total number of photographs of the project that have been taken today is 100-20 =
<<100-20=80>>80
So far, you’ve taken 80+100 = <<80+100=180>>180 photographs of the project.
Since the target number of photographs is 300, the number of photographs that you need to
take to reach the target is 300-180 = <<300-180=120>>120
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Phi, Qwen, Phi-4-mini-reasoning, Qwen3.5-2B
- **结果**:
  - Table 8 counts the strict grader’s errors among the 652 decided primary-rater labels, with the grader’s own status string for each misgraded response.
  - There are 66 false rejections (56 on SmolLM3’s untouched policies, 10 on Phi) and 16 false acceptances (11 on Qwen, 4 on Phi, 1 on SmolLM3).
  - All 42 false rejections on SmolLM3’s untouched concise answers are multiple-choice responses that ended normally and in which the grader found no valid option letter (25 on ARC-Challenge, 17 on SciQ); none of this policy’s 69 labeled arithmetic answers is misgraded.
  - On its untouched reasoning answers, 11 of the 14 false rejections are arithmetic responses with a numeric-parse-failure status.
  - Fourteen of the 16 false acceptances, among them all 11 on Qwen, are responses that reached the token cap; where such a response has no closing think tag, strict reads its unfinished reasoning (above).
  - Under the labeling rules (Appendix I ) such a response is incorrect if truncated before an answer and is otherwise judged on its committed answer; we have not tabulated which rule decided each of these 14 labels.

---

## 局限性

- Comparing a fine-tuned small model with its untouched counterpart is easy to mismeasure.
- In our study a rule-based grader under-credited one untouched model by up to 24.5% of its answers while grading trained models almost perfectly; a single shared decode seed moved whole result sets by more than their intervals, a shift that per-request seeds largely removed; and a source-blocked training order changed the full-trained models’ length and accuracy, so that the size of the token savin
- The three pre-specified results hold in direction at three decode seeds, under a corrected grader and under a shuffled order, but the sizes of the effects are not stable.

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
- **适用场景**: reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
