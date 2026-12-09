---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [alignment, arxiv, benchmark, code-generation, fine-tuning, language-model, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2507.18918
arxiv_id: 2507.18918
published: Submitted on 25 Jul 2025 ( v1 ), last revised 6 Dec 2026 (this version, v2)
---

# Uncovering Cross-Linguistic Disparities in LLMs using Sparse Autoencoders

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | Uncovering Cross-Linguistic Disparities in LLMs using Sparse Autoencoders |
| **作者** | Richmond Sin Jing Xuan, Jalil Huseynov, Yang Zhang |
| **发表** | arXiv:2507.18918 (Submitted on 25 Jul 2025 ( v1 ), last revised 6 Dec 2026 (this version, v2)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2507.18918) |
| **PDF** | [2507.18918.pdf](https://arxiv.org/pdf/2507.18918) |
| **代码** | 未公开 |
| **学科** | Computation and Language (cs.CL) ; Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Multilingual large language models (LLMs) exhibit strong cross-linguistic generalization, yet medium to low resource languages underperform on common benchmarks such as ARC-Challenge, MMLU, and HellaSwag.

1. Our key contributions are as follows: 1.
2. We demonstrate that fine-tuning with activation alignment reduces activation disparities and yields modest improvements in model performance, providing a foundation for future work in improving multilingual representations in LLMs.

---

## 技术方案

### 核心思想

Multilingual large language models (LLMs) exhibit strong cross-linguistic generalization, yet medium to low resource languages underperform on common benchmarks such as ARC-Challenge, MMLU, and HellaSwag. We analyze activation patterns in Gemma-2-2B across all 26 residual layers and 10 languages: Chinese (zh), Russian (ru), Spanish (es), Italian (it), medium to low resource languages including Indonesian (id), Catalan (ca), Marathi (mr), Malayalam (ml), and Hindi (hi), with English (en) as the reference. Using Sparse Autoencoders (SAEs), we reveal systematic disparities in activation patterns. Medium to low resource languages receive up to 26.27 percent lower activations in early layers, with a persistent gap of 19.89 percent in deeper layers. To address this, we apply activation-aware fine-tuning via Low-Rank Adaptation (LoRA), leading to substantial activation gains, such as 87.69 percent for Malayalam and 86.32 percent for Hindi, while maintaining English retention at approximately 91 percent. After fine-tuning, benchmark results show modest but consistent improvements, highlighting activation alignment as a key factor in enhancing multilingual LLM performance.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Fine-tuned models were evaluated on ARC-Challenge, HellaSwag, and MMLU using Okapi’s framework, ensuring consistency with Gemma- 2 - 2 B’s technical report evaluation settings. • ARC-Challenge (10-shot) : 2,497 samples per language • HellaSwag (10-shot) : 6,019 samples per language • MMLU (5-shot) : 12,414 samples per language Each dataset was standardized to maintain comparability across language |
| 方法要点 2 | This setup follows the Hugging Face leaderboard evaluation protocol for Gemma- 2 - 2 B. |

---

## 公式

```math
\sim 91\%
\{16i\mid i\in\{0,\dots,999\}\}
A^{L}_{l}=SAE(P,l)
\Delta A_{l}=\frac{A_{high}-A_{med-low}}{A_{high}}\times 100
A_{high}
A_{med-low}
```

---

## 实验结论

- **数据集**: 见原文
- **基线**: 见原文
- **结果**:
  - While fine-tuning significantly improved activation levels, its impact on benchmark performance was inconsistent.
  - As shown in Figure 6 , the model exhibited varying degrees of performance changes across ARC-Challenge (ARC-C), MMLU, and HellaSwag.
  - Figure 6: Benchmark performance across all tasks for Malayalam after fine-tuning.
  - Table 9 quantifies these results.
  - Notably, ARC-C showed a performance gain, increasing 1.44\% from 26.34\% to 27.77\% after fine-tuning.
  - This suggests that the model may have improved in reasoning-based tasks, potentially benefiting from better token representations at deeper layers.

---

## 局限性

- Our study has three main limitations.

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
- **适用场景**: benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
