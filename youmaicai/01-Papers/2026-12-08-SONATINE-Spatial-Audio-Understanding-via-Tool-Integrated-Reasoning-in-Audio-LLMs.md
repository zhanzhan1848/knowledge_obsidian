---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [agent, arxiv, fine-tuning, language-model, paper, preference-optimization, prompt-engineering, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10637
arxiv_id: 2612.10637
published: Submitted on 7 Dec 2026
---

# SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | SONATINE: Spatial Audio Understanding via Tool-Integrated Reasoning in Audio LLMs |
| **作者** | Donghun Kang, Che Hyun Lee, Sangkwon Park, Youngho Cho, Jiheum Yeom, Junho Kim, Heeseung Kim, Sungroh Yoon |
| **发表** | arXiv:2612.10637 (Submitted on 7 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.10637) |
| **PDF** | [2612.10637.pdf](https://arxiv.org/pdf/2612.10637) |
| **代码** | 未公开 |
| **学科** | Sound (cs.SD) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Most general-purpose Audio Large Language Models (Audio LLMs) accept only single-channel audio and therefore cannot use inter-channel spatial cues.

1. Figure 1: Overview of the SONATINE framework.
2. (a) Tool-integrated reasoning : given a query and mono audio, the Audio LLM calls spatial tools until it has sufficient evidence to answer.
3. (b) Adaptive window selection : to obtain reliable measurements, the model must select a window where the queried sound is audible and source overlap is limited.
4. (c) Spatial tools : four tools process all recording channels within the model-specified window and return spatial evidence.

---

## 技术方案

### 核心思想

Most general-purpose Audio Large Language Models (Audio LLMs) accept only single-channel audio and therefore cannot use inter-channel spatial cues. Existing approaches to spatial audio understanding internalize these cues by feeding dense features extracted from multichannel First-Order Ambisonics (FOA) recordings into the model, at a potential cost to general audio understanding. Spatial measurement can instead be externalized: signal-processing estimators compute quantities such as sound direction directly from FOA recordings and provide their outputs to an unchanged Audio LLM. To reliably measure the queried target, however, such an estimator must operate on a target-informative window in which the queried sound is clear and overlap is limited. We introduce SONATINE, a tool-integrated reasoning framework in which spatial estimators act as tools and the Audio LLM, which receives only the question and the mono channel, specifies a time window as an argument to each tool call. To teach this adaptive window selection and general spatial tool use, we construct SONATINE-15k, a dataset of 14,990 tool-use trajectories, and use it for Supervised Fine-Tuning (SFT), followed by Group Relative Policy Optimization (GRPO). On SO-Bench, our 7B model surpasses all evaluated internalized spatial baselines while using far fewer spatial QA examples, with its largest advantage under heavy source overlap. By externalizing spatial measurement, SONATINE also enables spatial audio understanding in closed-source models through prompting alone, helps retain general audio understanding, and supports transfer from FOA to a six-channel format without further training by changing only the tool implementations.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Most general-purpose Audio Large Language Models (Audio LLMs) accept only single-channel audio and therefore cannot use inter-channel spatial cues. |
| 方法要点 2 | Existing approaches to spatial audio understanding internalize these cues by feeding dense features extracted from multichannel First-Order Ambisonics (FOA) recordings into the model, at a potential cost to general audio understanding. |
| 方法要点 3 | Spatial measurement can instead be externalized: signal-processing estimators compute quantities such as sound direction directly from FOA recordings and provide their outputs to an unchanged Audio LLM. |
| 方法要点 4 | To reliably measure the queried target, however, such an estimator must operate on a target-informative window in which the queried sound is clear and overlap is limited. |
| 方法要点 5 | We introduce SONATINE, a tool-integrated reasoning framework in which spatial estimators act as tools and the Audio LLM, which receives only the question and the mono channel, specifies a time window as an argument to each tool call. |
| 方法要点 6 | To teach this adaptive window selection and general spatial tool use, we construct SONATINE-15k, a dataset of 14,990 tool-use trajectories, and use it for Supervised Fine-Tuning (SFT), followed by Group Relative Policy Optimization (GRPO). |

---

## 公式

```math
52\times
A=[W,X,Y,Z]\inR^{4\times L}
\pi_{\theta}
\tau_{i}
\eta_{i}
(r_{i},a_{i})\sim\pi_{\theta}\!\left(\cdot\mid r_{<i},a_{<i},o_{<i},q,W,T\right),\qquad a_{i}=(k_{i},\tau_{i},\eta_{i}),\quad\tau_{i}=[t_{i}^{start},t_{i}^{end}].
```

---

## 实验结论

- **数据集**: SO-Dataset, SO-Bench
- **基线**: Qwen2.5-Omni-7B, GPT-Audio, Gemini, Qwen2.5-Omni, Qwen3-Omni
- **结果**:
  - For the EasyCom evaluation, we use the final SONATINE checkpoint after 200 GRPO steps.
  - Its policy is trained only on the SO-Dataset training split; no EasyCom examples are used to update its parameters.
  - We construct the benchmark from all 12 EasyCom ( Donley et al., 2021 ) sessions.
  - Candidate clips are aligned to the provided utterance boundaries and restricted to 1.5–15 seconds.
  - Each sampled single-speaker clip produces both an azimuth question and a distance question.
  - The left–right and order-conditioned azimuth tasks use consecutive speaking turns whose first onsets are separated by at least 0.3 seconds and whose guest speakers are separated by at least 20^{\circ} .

---

## 局限性

- However, iterative tool use and reasoning increase inference latency and context length; reducing this overhead remains a direction for future work.
- Despite this limitation, our experiments demonstrate that SONATINE is both effective and data-efficient, achieving strong spatial performance with substantially fewer spatial QA examples while retaining general audio understanding.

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
- **适用场景**: agent, reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
