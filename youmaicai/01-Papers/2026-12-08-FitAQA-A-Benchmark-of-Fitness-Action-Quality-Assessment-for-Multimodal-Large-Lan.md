---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, alignment, arxiv, benchmark, evaluation, language-model, multimodal, paper]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2608.08736
arxiv_id: 2608.08736
published: Submitted on 9 Aug 2026 ( v1 ), last revised 7 Dec 2026 (this version, v3)
---

# FitAQA: A Benchmark of Fitness Action Quality Assessment for Multimodal Large Language Models

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | FitAQA: A Benchmark of Fitness Action Quality Assessment for Multimodal Large Language Models |
| **作者** | Kaili Zheng, Kaiwen Wang, Xun Zhu, Qingyuan Yang, Chenyi Guo, Ji Wu |
| **发表** | arXiv:2608.08736 (Submitted on 9 Aug 2026 ( v1 ), last revised 7 Dec 2026 (this version, v3)) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2608.08736) |
| **PDF** | [2608.08736.pdf](https://arxiv.org/pdf/2608.08736) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |
| **备注** | Accepted to AAAI 2027 |

---

## 核心贡献

> Fitness Action Quality Assessment (AQA) is important for intelligent sports training, yet the capabilities of Multimodal Large Language Models (MLLMs) in this setting remain underexplored.

1. To bridge this gap, we introduce FitAQA , a benchmark for systematically evaluating MLLMs in fitness AQA, as illustrated in Figure 1 .
2. In collaboration with experts in sports science, we develop a unified form error taxonomy .
3. Our contributions are summarized as follows: • We introduce FitAQA, a systematic benchmark for evaluating MLLMs in fitness AQA, comprising 2,219 videos and 5,512 QA instances across 30 bodyweight exercises. • We develop a unified form error taxonomy that defines 38 recurring errors across six quality dimensions, providing a shared label space for cross-exercise evaluation.

---

## 技术方案

### 核心思想

Fitness Action Quality Assessment (AQA) is important for intelligent sports training, yet the capabilities of Multimodal Large Language Models (MLLMs) in this setting remain underexplored. Existing benchmarks rely on action-specific annotation schemes and focus primarily on final assessment outputs, offering limited insight into how models assess exercise quality. We introduce FitAQA, a systematic benchmark for evaluating MLLMs in fitness AQA, containing 2,219 videos and 5,512 QA instances across 30 bodyweight exercises. In collaboration with experts in sports science, we develop a unified form error taxonomy that defines 38 recurring form errors within six complementary quality dimensions: alignment, symmetry, stability, coordination, tempo, and completeness. This taxonomy provides a shared assessment framework across different exercises. FitAQA further formulates three evaluation tasks: perception for recognizing relevant visual evidence, judgement for combining that evidence with domain knowledge to assess execution correctness, and temporal grounding for localizing form errors over time. Extensive evaluation shows that current MLLMs still struggle to assess exercise quality comprehensively and localize form errors precisely. Controlled experiments highlight the importance of visual perception, as judgement performance improves substantially with ground-truth perceptual evidence.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Fitness Action Quality Assessment (AQA) is important for intelligent sports training, yet the capabilities of Multimodal Large Language Models (MLLMs) in this setting remain underexplored. |
| 方法要点 2 | Existing benchmarks rely on action-specific annotation schemes and focus primarily on final assessment outputs, offering limited insight into how models assess exercise quality. |
| 方法要点 3 | We introduce FitAQA, a systematic benchmark for evaluating MLLMs in fitness AQA, containing 2,219 videos and 5,512 QA instances across 30 bodyweight exercises. |
| 方法要点 4 | In collaboration with experts in sports science, we develop a unified form error taxonomy that defines 38 recurring form errors within six complementary quality dimensions: alignment, symmetry, stability, coordination, tempo, and completeness. |
| 方法要点 5 | This taxonomy provides a shared assessment framework across different exercises. |
| 方法要点 6 | FitAQA further formulates three evaluation tasks: perception for recognizing relevant visual evidence, judgement for combining that evidence with domain knowledge to assess execution correctness, and temporal grounding for localizing form errors over time. |

---

## 公式

```math
g_{i}=\emptyset
Acc=1{N_{p}}\sum_{i=1}^{N_{p}}1[g_{i}=g_{i}].
\operatorname{Q-MAcc}=1{|Q|}\sum_{q\inQ}1{|I_{q}|}\sum_{i\inI_{q}}1[g_{i}=g_{i}].
Recall=\frac{TP}{TP+FN},\qquadPrecision=\frac{TP}{TP+FP},
F1=\frac{2TP}{2TP+FP+FN}.
11.9_{\scriptscriptstyle 1.5}
```

---

## 实验结论

- **数据集**: FitAQA
- **基线**: Phi3.5, InternVL3.5-8B, InternVL3.5-30B-A3B, Qwen3-VL-8B, Qwen3-VL-30B-A3B, Qwen3.5-9B
- **结果**:
  - Model Think Perception Judgement Temporal Grounding Accuracy Q-MAcc Recall Precision F1 R@0.3 R@0.5 R@0.7 mIoU Simple Baselines Uniform Random – 33.6 35.7 50.0 58.9 54.1 – – – – Always Correct – 41.1 43.2 0.0 0.0 0.0 – – – – Whole Video – – – – – – 25.5 4.9 0.0 23.2 Temporal Grounding Models Grounded-VideoLLM-Phi3.5 – – – – – – 11.9 4.4 0.5 13.1 VideoMind – – – – – – 33.0 14.9 4.9 22.8 TimeLens – 
  - All values are reported as percentages.
  - Figure 4: Model performance across six quality dimensions on the three tasks of FitAQA.
  - Table 1 reports results across three tasks.
  - Overall, the performance of current MLLMs on FitAQA remains limited.
  - Closed-source models generally outperform the evaluated open-source models, which achieve only modest gains over simple baselines and fall below them on some metrics.

---

## 局限性

- We present FitAQA, a systematic benchmark for evaluating MLLMs in fitness action quality assessment.
- FitAQA contains 2,219 videos and 5,512 QA instances spanning 30 bodyweight exercises.
- It defines a unified taxonomy covering 38 form errors across six quality dimensions and includes three hierarchical evaluation tasks: perception, judgement, and temporal grounding.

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
- **适用场景**: MLLM, benchmark
- **建议**: 作为核心方法参考纳入知识库，重点关注上述关键技术点
