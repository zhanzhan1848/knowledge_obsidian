---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [arxiv, evaluation, hallucination, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.10491
arxiv_id: 2612.10491
published: Submitted on 3 Dec 2026
---

# Modality-Decoupled Activation Steering for Hallucination Reduction in Audio-Visual Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Modality-Decoupled Activation Steering for Hallucination Reduction in Audio-Visual Large Language Models |
| **作者** | Ziqi Zhou, Yuxin Guo, Zengrui Jin, Guangzhi Sun, Chao Zhang |
| **发表** | arXiv:2612.10491 (Submitted on 3 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.10491) |
| **PDF** | [2612.10491.pdf](https://arxiv.org/pdf/2612.10491) |
| **代码** | 未公开 |
| **学科** | Sound (cs.SD) ; Computation and Language (cs.CL) |
| **备注** | 5 pages, 3 figures. Submitted to ICASSP 2027 |

---

## 核心贡献

> Hallucination remains a critical challenge in audio-visual large language models (avLLMs).

1. To address both gaps, we propose Modality-Decoupled Activation Steering (MDAS), a parameter-free inference-time framework that learns and applies separate steering directions for visual- and audio-related hallucinations.
2. Our main contributions are threefold: (1) we formulate audio-visual hallucination mitigation as a modality-decoupled activation-steering problem and introduce separate visual and audio correction directions; (2) we develop a reference-free pseudo-pair construction procedure based on SelfCheckGPT scores, enabling modality-specific steering directions to be learned without human hallucination labels or reference captions; and (3) we introduce layer-specific, independently weighted fusion of the two directions and demonstrate its effectiveness on both question-answering and open-ended description tasks.

---

## 技术方案

### 核心思想

Hallucination remains a critical challenge in audio-visual large language models (avLLMs). Existing activation steering methods typically employ a single correction vector, which cannot distinguish between hallucinations originating from the visual modality and those originating from the auditory modality. In this paper, a Modality-Decoupled Activation Steering (MDAS) framework is proposed for hallucination reduction. MDAS computes steering vectors for audio and visual modalities separated, using a reference-free pseudo-pair construction procedure based on SelfCheckGPT. Moreover, MDAS adopts a layer-specific weighted combination at inference time to apply steering vectors of different modalities at different layers with different strengths based on the modality bias of each input sample. Experiments were performed across both question-answering and open-ended description tasks on AVHBench and DVDBench, respectively. Results showed consistent improvements with MDAS over single-vector steering baselines across all tasks and evaluation metrics. In particular, MDAS achieved a 13% relative improvement on DVDBench description tasks when checked against the reference description compared to the single-vector baseline.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | The entire MDAS framework is shown in Fig. |
| 方法要点 2 | 1 , which comprises three stages: (1) constructing positive and negative pairs for audio-visual modality separately based on SelfCheckGPT score, (2). extracting steering vectors, and, (3). layer-specific weighted additions to the avLLM activation space. |

---

## 公式

```math
f(Y_{k},s)\in[0,1]
Q(Y_{i})=1{(K-1)|Y_{i}|}\sum_{s_{i}\in Y_{i}}\sum_{k\neq i}f(Y_{k},s_{i}),
\uparrow
\downarrow
h_{l,n}^{+}
h_{l,n}^{-}
```

---

## 实验结论

- **数据集**: DVDBench, AVHBench
- **基线**: 见原文
- **结果**:
  - Table 2 shows that MDAS consistently improves performance across all five metrics.
  - Compared with the unsteered model, MDAS increases speaker accuracy from 37.97% to 40.29% (+6.11% relative), reduces insertion rate from 18.50% to 15.95%.
  - The gains also extend to description quality.
  - SSC increases from 42.86% to 45.69%, while SRC reaches 41.69%, a 13% relative improvement over the unsteered baseline and 12% relative to the stronger single-vector baseline.
  - These results indicate that the proposed steering improves both transcription-related performance and the consistency and reference support of generated descriptions.
  - The baseline comparisons further highlight the benefit of combining audio and visual steering rather than extending either modality alone.

---

## 局限性

- This paper proposes MDAS, a modality-decoupled steering framework for hallucination reduction.
- MDAS combines a reference-free pseudo-pair construction mechanism with independently calibrated visual and audio steering vectors to achieve dedicated steering for hallucinations induced by each specific modality.
- Experimental results across both question-answering and open-ended generation tasks on AVHBench and DVDBEnch showed consistent improvements using MDAS compared to the unsteered model, single vector baselines as well as prior reduction methods such as VCD and AVCD.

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
