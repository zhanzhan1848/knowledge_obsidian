---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, benchmark, code-generation, language-model, multimodal, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09949
arxiv_id: 2612.09949
published: Submitted on 6 Dec 2026
---

# RECAST: Context-Aware Forecast Revision via Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | RECAST: Context-Aware Forecast Revision via Large Language Models |
| **作者** | Xiyuan Zhang, Boran Han, Zhen Han, Abdul Fatir Ansari, Andreas Auer, Rui Wang, Mononito Goswami, Alexander Zhang, Hao Wang, Michael Bohlke-Schneider, Bernie Wang |
| **发表** | arXiv:2612.09949 (Submitted on 6 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.09949) |
| **PDF** | [2612.09949.pdf](https://arxiv.org/pdf/2612.09949) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) |

---

## 核心贡献

> Multimodal time series forecasting requires jointly reasoning over numerical history and textual context.

1. Motivated by these findings, we propose RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context.
2. Our contributions are as follows. • We conduct a systematic study of LLM-TSFM collaboration for multimodal time series forecasting, comparing three integration paradigms across three benchmarks. • We establish key findings that (1) TSFM anchoring makes LLM forecasting more robust; (2) augmentation value depends on context informativeness; (3) among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance, and (4) a closed/open-source gap persists after RL. • We propose RECAST, a revision-based framework achieving state-of-the-art results on three benchmarks without task-specific training.

---

## 技术方案

### 核心思想

Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. Our analysis reveals four key findings: (1) TSFM anchoring makes LLM forecasting robust; (2) Context informativeness, not TSFM backbone choice, determines the value of LLM augmentation; (3) Among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance; and (4) Reinforcement learning improves small open-source models but does not close the frontier gap. These findings motivate RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context. Without task-specific training, RECAST achieves state-of-the-art performance on Context is Key, WhatIfTSF, and MMTS benchmarks, demonstrating that the right collaboration interface between TSFMs and LLMs enables effective multimodal forecasting without specialized architectures or training.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Multimodal time series forecasting requires jointly reasoning over numerical history and textual context. |
| 方法要点 2 | Existing time series foundation models (TSFMs) provide numerical precision but ignore text, while large language models (LLMs) understand context but struggle with numerical accuracy. |
| 方法要点 3 | We conduct a systematic analysis of how LLMs should augment TSFMs, by comparing direct LLM and TSFM forecasting against three augmentation paradigms: TSFM Selection, Code Generation, and Direct Revision. |
| 方法要点 4 | Our analysis reveals four key findings: (1) TSFM anchoring makes LLM forecasting robust; (2) Context informativeness, not TSFM backbone choice, determines the value of LLM augmentation; (3) Among the tested LLMs, newer versions generally achieve higher ELO, with Direct Revision showing the most robust performance; and (4) Reinforcement learning improves small open-source models but does not close  |
| 方法要点 5 | These findings motivate RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context. |
| 方法要点 6 | Without task-specific training, RECAST achieves state-of-the-art performance on Context is Key, WhatIfTSF, and MMTS benchmarks, demonstrating that the right collaboration interface between TSFMs and LLMs enables effective multimodal forecasting without specialized architectures or training. |

---

## 公式

```math
x_{1:T}=(x_{1},\ldots,x_{T})\inR^{T\times d}
c\inV^{*}
\hat{x}_{T+1:T+H}\inR^{H\times d}
\hat{x}_{T+1:T+H}=F(x_{1:T})
s=Stats(x_{1:T})
\hat{x}_{T+1:T+H}=LLM(x_{1:T},c,s)
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: Claude
- **结果**:
  - Table 10 ablates the four ingredients of RECAST: the revision prompt, time series statistics, the full numerical input, and the textual context.
  - All variants except the text-only variant revise the same Chronos-2 baseline, reported as the reference row.
  - RECAST uses only a minimal instruction that tells the model to treat the Chronos-2 output as a starting point and adjust it according to the context.
  - We explored an alternative prompt that provides detailed guideline for turning language into numerical edits ( + detailed instructions ), distinguishing prescriptive statements (“demand will surge”) from descriptive ones (“the market is volatile”), scaling the adjustment by intensity and certainty words, supporting multi-phase edits for context that describes changing conditions over the horizon, 
  - Table 10 shows that adding detailed instructions does not help and the two prompts perform similarly across all three benchmarks.
  - Therefore, RECAST does not depend on carefully engineered instructions and is robust to the prompt.

---

## 局限性

- We present a systematic study of how large language models should augment time series foundation models for multimodal forecasting.
- Comparing TSFM forecasting and direct LLM forecasting against three augmentation paradigms across three benchmarks, we found that (1) TSFM anchoring improves the robustness of LLM forecasting; (2) the value of augmentation depends on context informativeness rather than TSFM backbone choice; (3) among the tested LLMs, newer versions generally achieved higher ELO , with Direct Revision showing the m
- These findings motivated RECAST, a simple yet effective framework where an LLM directly revises TSFM predictions given textual context.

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
- **适用场景**: benchmark, reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
