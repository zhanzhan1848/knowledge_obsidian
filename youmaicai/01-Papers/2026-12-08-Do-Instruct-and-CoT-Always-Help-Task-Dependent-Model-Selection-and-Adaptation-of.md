---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [CoT, alignment, arxiv, evaluation, fine-tuning, instruction-tuning, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09950
arxiv_id: 2612.09950
published: Submitted on 6 Dec 2026
---

# Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs for Biomedical Tasks

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Do Instruct and CoT Always Help? Task-Dependent Model Selection and Adaptation of Open-Source LLMs for Biomedical Tasks |
| **作者** | Zhe Li, Kun Feng, Xiaoyi Guo, Hongyu Liu, Yijie Ding, Shuolin Xiao, Zhao Li |
| **发表** | arXiv:2612.09950 (Submitted on 6 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.09950) |
| **PDF** | [2612.09950.pdf](https://arxiv.org/pdf/2612.09950) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) |

---

## 核心贡献

> Large language models (LLMs) are often selected under the assumption that instruction-tuned (Instruct) models or Chain-of-Thought (CoT)-oriented configurations consistently improve task adaptation.

1. Large language models (LLMs) have demonstrated strong performance in biomedical reasoning and generation tasks .
2. Instruction tuning and Chain-of-Thought (CoT) prompting are widely used to enhance task adaptation .
3. Recent approaches, including MedPrompt, MedAgents, and MedRAG, further improve medical question answering through prompting, collaborative reasoning, and evidence grounding .
4. However, it remains unclear whether the relative advantages of Instruct and CoT-related configurations over Base models persist across heterogeneous biomedical tasks and adaptation settings.

---

## 技术方案

### 核心思想

Large language models (LLMs) are often selected under the assumption that instruction-tuned (Instruct) models or Chain-of-Thought (CoT)-oriented configurations consistently improve task adaptation. However, whether this assumption holds across heterogeneous biomedical tasks remains underexplored. In this study, we conduct 243 evaluation combinations by comparing 27 Base, Instruct, and CoT-oriented configurations derived from 9 open-weight LLMs across three biomedical tasks--medical question answering (QA), evidence-based biomedical question answering, and multi-document biomedical summarization--under zero-shot inference, few-shot prompting, and fine-tuning settings. Our results show that Base models often remain competitive and can even outperform Instruct and CoT-oriented configurations in certain settings. The best-performing configuration varies across tasks and adaptation strategies, suggesting that model selection should depend on task-adaptation alignment rather than fixed preferences for Instruct or CoT-oriented models. Specifically, CoT-oriented prompting performs better on reasoning-intensive QA in few-shot scenarios, whereas Base models show stronger post-tuning performance for evidence-based biomedical QA. For biomedical summarization, Instruct and CoT-oriented configurations show stronger adaptation after finetuning. These findings challenge the assumption of universally effective Instruct/CoT-oriented adaptation and highlight the need for task-oriented LLM selection in biomedical applications.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Large language models (LLMs) are often selected under the assumption that instruction-tuned (Instruct) models or Chain-of-Thought (CoT)-oriented configurations consistently improve task adaptation. |
| 方法要点 2 | However, whether this assumption holds across heterogeneous biomedical tasks remains underexplored. |
| 方法要点 3 | In this study, we conduct 243 evaluation combinations by comparing 27 Base, Instruct, and CoT-oriented configurations derived from 9 open-weight LLMs across three biomedical tasks--medical question answering (QA), evidence-based biomedical question answering, and multi-document biomedical summarization--under zero-shot inference, few-shot prompting, and fine-tuning settings. |
| 方法要点 4 | Our results show that Base models often remain competitive and can even outperform Instruct and CoT-oriented configurations in certain settings. |
| 方法要点 5 | The best-performing configuration varies across tasks and adaptation strategies, suggesting that model selection should depend on task-adaptation alignment rather than fixed preferences for Instruct or CoT-oriented models. |
| 方法要点 6 | Specifically, CoT-oriented prompting performs better on reasoning-intensive QA in few-shot scenarios, whereas Base models show stronger post-tuning performance for evidence-based biomedical QA. |

---

## 公式

```math
\alpha=64
1\times 10^{-4}
```

---

## 实验结论

- **数据集**: MedQA, PubmedQA, PubMedQA
- **基线**: Llama-3.2-1B, Llama-3.2-3B, Llama-3.1-8B, Qwen2.5-7B, Qwen2.5-14B, Qwen2.5-32B
- **结果**:
  - The experimental results show that the relative performance of Base, Instruct, and CoT-related configurations varies across biomedical tasks and adaptation settings.
  - 1 and 2 show task-dependent post-tuning rankings.
  - For MedQA, Base configurations achieve the highest average accuracy (58.97%) and rank first in 5/9 model groups, closely followed by Instruct configurations (58.90%), which show the largest average gain (7.91%).
  - For PubmedQA, Base configurations achieve 77.22% average accuracy, rank first in 6/9 groups, and significantly outperform Instruct configurations ( p<0.01 ).
  - For MS 2 , CoT-related configurations achieve the highest average ROUGE-L, rank first or tie for first in 6/9 groups, and significantly outperform Base configurations ( p<0.05 ).
  - These rankings suggest that instruction tuning and CoT-related configurations do not confer a consistent advantage after task-specific fine-tuning.

---

## 局限性

- This study evaluated Base, Instruct, and CoT-related configurations across three biomedical tasks under zero-shot inference, few-shot prompting, and fine-tuning.
- The results showed that Instruct and CoT-related configurations did not consistently outperform Base configurations.
- Configuration preferences varied across tasks under both fine-tuning and few-shot prompting.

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
