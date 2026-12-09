---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [RAG, alignment, arxiv, inference, language-model, paper, safety]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2611.06553
arxiv_id: 2611.06553
published: Submitted on 4 Nov 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)
---

# Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Addition by Subtraction: Toward Mitigating Fragile Safety Alignment in Large Language Models |
| **作者** | Hamid Dashtbani, Alexandra Dmitrienko |
| **发表** | arXiv:2611.06553 (Submitted on 4 Nov 2026 ( v1 ), last revised 7 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2611.06553) |
| **PDF** | [2611.06553.pdf](https://arxiv.org/pdf/2611.06553) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) ; Cryptography and Security (cs.CR) |

---

## 核心贡献

> Large language models (LLMs) undergo safety alignment to prevent harmful generations, yet they remain vulnerable to jailbreak attacks.

1. We propose Addition by Subtraction (ABS-Align), which, at a high level, uses preference optimization to finetune a large language model toward more distributed safety alignment representations by temporarily and gradually deactivating the initially identified sparse safety-critical neurons.
2. The contributions of this work can be summarized as follows: • We propose ABS-Align, as a defense that mitigates the sparsity of safety alignment in LLMs by specifically finetuning the model to distribute its safety alignment across more parts of the network, improving robustness of safety alignment. • By making safety-aligned LLMs less fragile, ABS-Align is the first to show increased robustness against not only pruning-based attacks, but also other forms of white-box attacks that conceptually rely on the sparsity of safety alignment.
3. Specifically, we show that the finetuned models are substantially more robust to sparsity-based attacks that prune safety-critical neurons using two different jailbreak methods, TwinBreak and NeuroStrike.
4. Section II provides the necessary background, and Section III describes our method.

---

## 技术方案

### 核心思想

Large language models (LLMs) undergo safety alignment to prevent harmful generations, yet they remain vulnerable to jailbreak attacks. Recent work reveals a deeper structural weakness: safety alignment can be highly sparse, such that pruning a small number of safety-critical neurons or ablating a single refusal direction can substantially undermine aligned behavior. In this work, we take the first steps toward strengthening safety alignment such that it is less dependent on sparse model components. We propose Addition by Subtraction, which gradually removes identified safety-critical neurons during finetuning and uses preference optimization to re-establish safety-aligned behavior through other parts of the model. Our results show that the resulting models are substantially more robust to pruning-based attacks. Remarkably, these benefits generalize beyond the white-box attacks motivating our design: Addition by Subtraction improves robustness against other sparsity-based interventions, including refusal-direction ablation, as well as a broad range of black-box jailbreak attacks. The finetuned models also exhibit improved truthfulness while largely preserving general capabilities. Comprehensive experiments across four models from three vendors demonstrate consistent improvements in safety robustness, reducing attack success rates by up to 90% for some attacks.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Recent studies have shown that safety alignment in LLMs is fragile and sparse, allowing attackers to achieve high jailbreak success rates with only minor modifications to model weights or intermediate activations during inference . |
| 方法要点 2 | ABS-Align mitigates this vulnerability by encouraging safety-aligned behavior to be distributed more broadly throughout the model, thereby making successful jailbreaks through such targeted modifications more difficult. |
| 方法要点 3 | ABS-Align consists of two main stages. |
| 方法要点 4 | First, it identifies the safety-critical neurons of a large language model, i.e., neurons whose pruning removes safety alignment. |
| 方法要点 5 | Recent works have proposed several methods for detecting these neurons ; however, we use TwinBreak since this method was the fastest among the considered approaches while achieving comparable performance, based on the results reported in the respective original papers. |
| 方法要点 6 | After identifying these safety-critical neurons, one can create a pruned version of the model by pruning the detected neurons, which effectively sets the weights associated with each detected neuron to zero. |

---

## 公式

```math
x_{1},x_{2},...,x_{n}
P(x_{n+1}|x_{1:n})
MLP(x)=W_{down}\left(\sigma_{1}\left(xW_{gate}\right)\odot\sigma_{2}\left(xW_{up}\right)\right)
\sigma_{1}
\sigma_{2}
(x,y_{c},y_{r})
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - This section presents a comprehensive experimental analysis of ABS-Align’s design choices and hyperparameters, examining how different configurations affect the method’s performance in terms of attack success rate and over-refusal.
  - For these experiments, we use the Gemma-2-2B-IT model and keep all other settings fixed while varying one component at a time.
  - Specifically, we use the same number of training samples, learning rate, optimizer, and scheduler across all ablation experiments.
  - TABLE VII: Ablation study on the design choices of our method using Gemma-2-2B-IT.
  - ASR is reported on TwinBreak; over-refusal on XSTest; utility on two representative tasks.
  - Setting ASR \downarrow Over-refusal \downarrow Utility Difference TwinBreak XSTest Arc Challenge WinoGrande 1 No Pruning 0.52 7.0% +0.09% -0.39% 2 Prune Random Neurons instead of Safety Neurons 0.50 6.0% +0.09% -0.24% 3 Non-gradual pruning 0.38 3.0% +0.43% -0.63% 4 Decremental pruning 0.31 3.0% +0.09% -1.50% 5 Prune Randomly Sampled Safety Neurons ( r=0.2 ) 0.41 2.0% +0.26% -0.32% ( r=0.4 ) 0.32 4

---

## 局限性

- However, given the limitations of existing safety-neuron detection methods, we do not directly quantify the absolute density of safety alignment in the resulting model.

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
- **适用场景**: RAG, safety
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
