---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, RAG, alignment, arxiv, benchmark, evaluation, interpretability, multimodal]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.09789
arxiv_id: 2612.09789
published: Submitted on 6 Dec 2026
---

# From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | From Finding to Linking: Benchmarking and Advancing Cross-Long-Video Reasoning for Multimodal LLMs |
| **作者** | Meng Luo, Zikang Zhou, Shanqing Xu, Shize Zhang, Bobo Li, Hao Fei, Mong-Li Lee, Wynne Hsu |
| **发表** | arXiv:2612.09789 (Submitted on 6 Dec 2026) |
| **主分类** | cs.CL |
| **链接** | [原文](https://arxiv.org/abs/2612.09789) |
| **PDF** | [2612.09789.pdf](https://arxiv.org/pdf/2612.09789) |
| **代码** | 未公开 |
| **学科** | Computer Vision and Pattern Recognition (cs.CV) ; Computation and Language (cs.CL) |
| **备注** | Accepted to NeurIPS 2026. 31 pages, 5 figures, 17 tables |

---

## 核心贡献

> Reasoning across multiple long-form videos requires models to find sparse evidence within each video and link related entities, events, and narratives across streams.

1. To fill this gap, we introduce CLoVR-Bench , a comprehensive benchmark for C ross- Lo ng- V ideo R easoning with 2,000 expert-annotated QA pairs grounded in 400 real long-form videos, each at least 30 minutes long.
2. To this end, we propose HOLMES ( H ypothesis-driven O bservation, L inking, and M ulti-source E vidence S ynthesis), a training-free framework for structured evidence acquisition and visual binding.
3. In summary, our main contributions are: • We introduce CLoVR-Bench , a comprehensive benchmark for Cross-Long-Video Reasoning featuring 2,000 expert-annotated QA pairs over 400 real long-form videos, each at least 30 minutes long.
4. It combines a hierarchical cognitive taxonomy with evidence-grounded annotations, including temporal evidence intervals and cross-video links. • We systematically evaluate 13 MLLMs and adapted long-video baselines, revealing substantial performance gaps as tasks progress from perception-oriented comparison to long-range retrieval and integrated cross-video reasoning. • We propose HOLMES , a training-free framework that turns cross-long-video QA from monolithic prompting into evidence-slot planning, risk-conditioned localization, typed visual binding, and hard-gated graph readout over an auditable evidence dossier.

---

## 技术方案

### 核心思想

Reasoning across multiple long-form videos requires models to find sparse evidence within each video and link related entities, events, and narratives across streams. Existing long-video benchmarks mainly evaluate single-video understanding, while multi-video benchmarks typically use short clips. We introduce CLoVR-Bench, a comprehensive benchmark for Cross-Long-Video Reasoning with 2,000 expert-annotated QA pairs over 400 long-form videos. Its three-level taxonomy covers Comparative Analysis, Tracking and Retrieval, and Integrated Reasoning, spanning 14 tasks and 36 subtasks that diagnose both intra-video localization and inter-video alignment. Our evaluation of 13 representative MLLMs shows substantial gaps across this hierarchy, with performance degrading from localized comparison to long-range retrieval and integrated cross-video reasoning. We further propose HOLMES, a training-free framework that formulates cross-long-video reasoning as evidence-slot filling over a typed binding graph. HOLMES plans option-discriminating evidence slots, localizes evidence with risk-conditioned policies, records coverage certificates for failed searches, verifies cross-video bindings visually, audits constraints, and returns answers through hard graph-readout gates. Experiments show that HOLMES improves both open-source and closed-source backbones, outperforms adapted long-video baselines, and yields the largest gains on tasks requiring long-range evidence search and cross-video binding. Together, CLoVR-Bench and HOLMES provide a diagnostic testbed and an interpretable baseline for future cross-long-video reasoning.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Reasoning across multiple long-form videos requires models to find sparse evidence within each video and link related entities, events, and narratives across streams. |
| 方法要点 2 | Existing long-video benchmarks mainly evaluate single-video understanding, while multi-video benchmarks typically use short clips. |
| 方法要点 3 | We introduce CLoVR-Bench, a comprehensive benchmark for Cross-Long-Video Reasoning with 2,000 expert-annotated QA pairs over 400 long-form videos. |
| 方法要点 4 | Its three-level taxonomy covers Comparative Analysis, Tracking and Retrieval, and Integrated Reasoning, spanning 14 tasks and 36 subtasks that diagnose both intra-video localization and inter-video alignment. |
| 方法要点 5 | Our evaluation of 13 representative MLLMs shows substantial gaps across this hierarchy, with performance degrading from localized comparison to long-range retrieval and integrated cross-video reasoning. |
| 方法要点 6 | We further propose HOLMES, a training-free framework that formulates cross-long-video reasoning as evidence-slot filling over a typed binding graph. |

---

## 公式

```math
\{s_{k}\}
\pi(\omega)\;=\;\frac{Disc(s_{k},H,D)\cdot\bigl(1+Debt(\omega)\bigr)}{Cost(\omega)},
D^{\dagger}
h=\arg\max_{k}\sigma(h_{k})
(H,\{s_{k}\})\leftarrowDetective_{M}(q,A)
\triangleright
```

---

## 实验结论

- **数据集**: CLoVR-Bench
- **基线**: GPT-4o, GPT-4.1, Gemini-2.0-Flash, Gemini-2.5-Pro, Qwen2.5-VL-7B, Qwen3-VL-8B
- **结果**:
  - Table 2 reports per-task accuracies for 13 models and two HOLMES instantiations, one on a small open backbone and one on a strong closed backbone.
  - First, accuracy drops monotonically from L1 to L3 for every base model, showing that long-range evidence search (L2) and cross-video synthesis (L3) are genuinely harder than localized perception (L1), not artifacts of weaker recognition.
  - Second, three subtasks remain hard regardless of model scale: TA in L1, where temporal reasoning is hard even when intervals are given; and PSR and MSCV in L3, which require narrative grounding and explicit cross-video binding that current MLLMs do not handle well.
  - CR and DKA are the easiest L3 subtasks because they can be solved by the LLM’s commonsense once a few visual cues are extracted, so the L3 average should be read together with MSCV, PSR, and IS when comparing methods.
  - Third, model scale helps L1 more than L3, and the weakest 7B models fall below 25 on PSR and MSCV, suggesting systematic option biases and evidence misses rather than uniformly random guessing.
  - Humans stay above 80 on every subtask.

---

## 局限性

- We discuss these limitations and the intended use of the benchmark further in Appendix E .
- CLoVR-Bench focuses on multiple-choice reasoning over publicly available long-form videos, so it does not cover every language, domain, interaction style, or open-ended generation setting.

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
- **适用场景**: MLLM, RAG, benchmark
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
