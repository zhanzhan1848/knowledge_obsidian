---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [CoT, RAG, arxiv, efficiency, fine-tuning, language-model, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08456
arxiv_id: 2612.08456
published: Submitted on 5 Dec 2026
---

# Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models |
| **作者** | Salvador E. Blanco, Jingxiao Liu, S. Mostafa Mousavi |
| **发表** | arXiv:2612.08456 (Submitted on 5 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.08456) |
| **PDF** | [2612.08456.pdf](https://arxiv.org/pdf/2612.08456) |
| **代码** | 未公开 |
| **学科** | Machine Learning (cs.LG) ; Artificial Intelligence (cs.AI); Geophysics (physics.geo-ph) |

---

## 核心贡献

> Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck.


---

## 技术方案

### 核心思想

Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck. We extend OpenTSLM, a tokenized time-series language model, and demonstrate its use for end-to-end seismic data processing and source parameter estimation. By treating patched, three-component continuous physical waveforms as multimodal tokens, we align raw seismograms with the latent semantic space of a pre-trained LLaMa 3.2 1B parameter backbone. Under a parameter-efficient fine-tuning (PEFT) framework using Low-Rank Adaptation (LoRA) adapters, the model achieves 99.8% accuracy in event classification, alongside high-precision temporal phase picking (P-wave Mean Absolute Error of 0.067 s) and accurate earthquake magnitude estimation. Crucially, we leverage the model's inherent Chain-of-Thought (CoT) reasoning to generate natural language rationales alongside numerical predictions, reducing borderline classification errors by 52.2%. Finally, we illustrate the practical applicability of these linguistically derived picks in a preliminary proof-of-concept localization of two 2026 California earthquakes with epicentral errors within 30 km. These results establish the viability of multimodal conversational foundation models for physical time-series reasoning and interactive operational seismology.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck. |
| 方法要点 2 | We extend OpenTSLM, a tokenized time-series language model, and demonstrate its use for end-to-end seismic data processing and source parameter estimation. |
| 方法要点 3 | By treating patched, three-component continuous physical waveforms as multimodal tokens, we align raw seismograms with the latent semantic space of a pre-trained LLaMa 3.2 1B parameter backbone. |
| 方法要点 4 | Under a parameter-efficient fine-tuning (PEFT) framework using Low-Rank Adaptation (LoRA) adapters, the model achieves 99.8% accuracy in event classification, alongside high-precision temporal phase picking (P-wave Mean Absolute Error of 0.067 s) and accurate earthquake magnitude estimation. |
| 方法要点 5 | Crucially, we leverage the model's inherent Chain-of-Thought (CoT) reasoning to generate natural language rationales alongside numerical predictions, reducing borderline classification errors by 52.2%. |
| 方法要点 6 | Finally, we illustrate the practical applicability of these linguistically derived picks in a preliminary proof-of-concept localization of two 2026 California earthquakes with epicentral errors within 30 km. |

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck.
  - We extend OpenTSLM, a tokenized time-series language model, and demonstrate its use for end-to-end seismic data processing and source parameter estimation.
  - By treating patched, three-component continuous physical waveforms as multimodal tokens, we align raw seismograms with the latent semantic space of a pre-trained LLaMa 3.2 1B parameter backbone.
  - Under a parameter-efficient fine-tuning (PEFT) framework using Low-Rank Adaptation (LoRA) adapters, the model achieves 99.8% accuracy in event classification, alongside high-precision temporal phase picking (P-wave Mean Absolute Error of 0.067 s) and accurate earthquake magnitude estimation.
  - Crucially, we leverage the model's inherent Chain-of-Thought (CoT) reasoning to generate natural language rationales alongside numerical predictions, reducing borderline classification errors by 52.2%.

---

## 局限性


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
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
