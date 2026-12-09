---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, RAG, arxiv, attention, benchmark, code-generation, efficiency, multimodal]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10965
arxiv_id: 2612.10965
published: Submitted on 7 Dec 2026
---

# Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Unlocking Native Fine-Grained Controllability for Token-Efficient Reasoning in LLMs and MLLMs |
| **作者** | Weiyang Huang, Xuefeng Bai, Kehai Chen, Yibin Chen, Min Zhang |
| **发表** | arXiv:2612.10965 (Submitted on 7 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.10965) |
| **PDF** | [2612.10965.pdf](https://arxiv.org/pdf/2612.10965) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) |
| **备注** | 18 pages, 11 figures, including the appendix |

---

## 核心贡献

> Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs.

1. We find that the model’s reading of reasoning-termination signals influences the extent of subsequent deliberation.
2. We systematically evaluate our approach across 13 model configurations and 8 textual and multimodal reasoning benchmarks , covering mathematical, scientific, code, and multimodal reasoning.
3. In addition, our method achieves better accuracy-efficiency trade-off compared with ASC, CREST.
4. These results demonstrate the effectiveness of our approach across models and modalities, as well as its applicability to both adaptive inference and reinforcement-learning sampling.
5. Our main contributions are summarized as follows: • We reveal fine-grained reasoning controllability as a native capability of existing models and enable explicit adjustment of reasoning effort through selective boundary-attention intervention, without parameter updates. • We develop a training-free reasoning-effort control framework that employs selective boundary-attention suppression to explicitly adjust reasoning effort, enabling step-level effort-adaptive inference and effort-diverse rollout sampling for reinforcement learning. • Extensive experiments across 13 model configurations and 8 benchmarks demonstrate up to 77.6% token savings with competitive accuracy in inference and further accuracy gains with fewer tokens in RL, covering textual and multimodal tasks and two attention architectures.

---

## 技术方案

### 核心思想

Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs. In this work, we reveal and harness native fine-grained controllability in existing models for token-efficient reasoning. Specifically, we find that a pre-inserted reasoning-termination boundary shapes subsequent reasoning behavior, and that selectively masking the model's attention to this boundary enables explicit, fine-grained adjustment of reasoning effort without parameter updates. This controllability is observed in LLMs and MLLMs across multiple model scales, including both full-attention and hybrid-attention architectures. Building on these findings, we establish an explicit reasoning-effort control interface, on which we build uncertainty-driven, step-level effort allocation at test time and structured effort-diverse rollout sampling for reinforcement learning. Experiments across 13 model configurations and 8 benchmarks show up to 77.6% fewer tokens than native thinking, with mean relative token reductions of 32.9% and 35.4% and accuracy gains of 2.3 and 0.4 percentage points in textual and multimodal reasoning, respectively. Our rollout strategy further improves AIME24/25 accuracy by 1.7 percentage points on average over existing RL baselines while generating fewer tokens. Our code is available at https://github.com/byxw13/Native-Fine-Grained-Controllability-for-Token-Efficient .

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Reasoning difficulty varies across tasks and evolves during problem solving, yet LLMs and MLLMs typically offer only coarse, preset modes, with finer-grained control often incurring additional post-training or supervision-construction costs. |
| 方法要点 2 | In this work, we reveal and harness native fine-grained controllability in existing models for token-efficient reasoning. |
| 方法要点 3 | Specifically, we find that a pre-inserted reasoning-termination boundary shapes subsequent reasoning behavior, and that selectively masking the model's attention to this boundary enables explicit, fine-grained adjustment of reasoning effort without parameter updates. |
| 方法要点 4 | This controllability is observed in LLMs and MLLMs across multiple model scales, including both full-attention and hybrid-attention architectures. |
| 方法要点 5 | Building on these findings, we establish an explicit reasoning-effort control interface, on which we build uncertainty-driven, step-level effort allocation at test time and structured effort-diverse rollout sampling for reinforcement learning. |
| 方法要点 6 | Experiments across 13 model configurations and 8 benchmarks show up to 77.6% fewer tokens than native thinking, with mean relative token reductions of 32.9% and 35.4% and accuracy gains of 2.3 and 0.4 percentage points in textual and multimodal reasoning, respectively. |

---

## 公式

```math
B=Pos\!\left(Tok\!\left(\text{{</think>\textbackslash n\textbackslash n}}\right)\right),
Tok(\cdot)
Pos(\cdot)
A_{\ell,h,t,j}^{(n)}
r_{\ell,h}^{(n,t)}=\sum_{j\inB_{n}}A_{\ell,h,t,j}^{(n)}.
s_{\ell,h}=1{N}\sum_{n=1}^{N}1{T_{n}}\sum_{t=1}^{T_{n}}r_{\ell,h}^{(n,t)},
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Qwen, Qwen3, Qwen3.5, InternVL3.5
- **结果**:
  - TABLE II: Main results on textual reasoning.
  - GSM8K/MATH500 use Avg@1; others use Avg@3. changes below are relative to Base: accuracy (pp) , tokens (%) .
  - All AES values use the corresponding native-thinking Base as reference.
  - Macro Avg averages each metric over all five benchmarks and is reported only for complete rows.
  - Bold indicates the best values within each backbone.
  - Model Method GSM8K MATH500 AIME 2024 AIME 2025 AMC 2023 Macro Avg Acc. \uparrow Tok. \downarrow AES \uparrow Acc. \uparrow Tok. \downarrow AES \uparrow Acc. \uparrow Tok. \downarrow AES \uparrow Acc. \uparrow Tok. \downarrow AES \uparrow Acc. \uparrow Tok. \downarrow AES \uparrow Acc. \uparrow Tok. \downarrow AES \uparrow DS-Qwen 1.5B Base 77.6 1193 0.00 82.2 4723 0.00 26.7 11941 0.00 23.3 11879 0

---

## 局限性

- In this work, we reveal native fine-grained reasoning controllability in existing models beyond their preset thinking / non-thinking modes.
- By identifying the pre-inserted reasoning boundary as a key signal governing reasoning continuation, we develop a training-free interface for uncertainty-guided adaptive inference and effort-diverse RL rollout sampling.
- Extensive experiments across 13 model configurations, and 8 textual and multimodal reasoning benchmarks demonstrate strong generalization across model scales, modalities, and reasoning domains.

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
