---
type: paper
created: 2026-12-08
updated: 2026-12-08
tags: [MLLM, arxiv, benchmark, evaluation, multimodal, paper, reasoning]
status: processed
domain: llm-nlp
agent: youmaicai
source: https://arxiv.org/abs/2612.08676
arxiv_id: 2612.08676
published: Submitted on 5 Dec 2026
---

# InSitu-Bench: Benchmarking MLLMs for In-Situ Scientific Process Understanding

## 元信息

| 字段 | 内容 |
|------|------|
| **标题** | InSitu-Bench: Benchmarking MLLMs for In-Situ Scientific Process Understanding |
| **作者** | Zipeng Xiao, Shuquan Ye, Jiaying Lin, Hanling Zhang, Guanqi Liu, Shaohui Lin, Ben Fei, Wanli Ouyang |
| **发表** | arXiv:2612.08676 (Submitted on 5 Dec 2026) |
| **主分类** | cs.AI |
| **链接** | [原文](https://arxiv.org/abs/2612.08676) |
| **PDF** | [2612.08676.pdf](https://arxiv.org/pdf/2612.08676) |
| **代码** | 未公开 |
| **学科** | Artificial Intelligence (cs.AI) |

---

## 核心贡献

> Scientific understanding often depends on reasoning about how physical, chemical, biological, and material processes evolve over time.

1. To address this gap, we introduce a benchmark built on real-world in-situ experimental recordings.
2. We introduce a dedicated benchmark for in-situ scientific process reasoning.
3. Our primary contributions are threefold: • We construct InSitu-Bench , a dedicated in-situ scientific process reasoning benchmark.

---

## 技术方案

### 核心思想

Scientific understanding often depends on reasoning about how physical, chemical, biological, and material processes evolve over time. However, existing benchmarks mainly evaluate general video understanding or static scientific reasoning, leaving dynamic understanding over real-world scientific processes largely underexplored. We introduce InSitu-Bench, a dedicated benchmark for in-situ scientific process reasoning. InSitu-Bench contains over 300 real-world experimental videos and 1,451 expert-verified, literature-grounded QA pairs across physics, chemistry, biology, and materials science. It covers multiple scientific dynamic categories and representation types, capturing real-world experimental evolution, with two evaluation settings, multi-frame reasoning and video-clip reasoning. Evaluating 13 state-of-the-art MLLMs, we find that even the best model, Gemini-3.1-Pro, achieves 65.7% overall accuracy on the multi-frame split and 85.3% overall accuracy on the video split, below human performance. These results suggest that in-situ scientific process reasoning remains a major challenge for current multimodal systems.

### 关键技术

| 技术 | 说明 |
|------|------|
| 方法要点 1 | Scientific understanding often depends on reasoning about how physical, chemical, biological, and material processes evolve over time. |
| 方法要点 2 | However, existing benchmarks mainly evaluate general video understanding or static scientific reasoning, leaving dynamic understanding over real-world scientific processes largely underexplored. |
| 方法要点 3 | We introduce InSitu-Bench, a dedicated benchmark for in-situ scientific process reasoning. |
| 方法要点 4 | InSitu-Bench contains over 300 real-world experimental videos and 1,451 expert-verified, literature-grounded QA pairs across physics, chemistry, biology, and materials science. |
| 方法要点 5 | It covers multiple scientific dynamic categories and representation types, capturing real-world experimental evolution, with two evaluation settings, multi-frame reasoning and video-clip reasoning. |
| 方法要点 6 | Evaluating 13 state-of-the-art MLLMs, we find that even the best model, Gemini-3.1-Pro, achieves 65.7% overall accuracy on the multi-frame split and 85.3% overall accuracy on the video split, below human performance. |

---

## 公式

```math
\Delta_{acc}
```

---

## 实验结论

- **数据集**: SciVideoBench, InSitu-Bench
- **基线**: Gemini-3.1-Pro
- **结果**:
  - Recent scientific reasoning benchmarks have substantially advanced the evaluation of multimodal models on expert-level scientific understanding and reasoning .
  - While these benchmarks primarily focus on static observations, recent efforts have begun to explore scientific understanding in dynamic video scenarios.
  - SciVid introduces a benchmark for evaluating models on diverse domain-specific scientific tasks.
  - SciEducator focuses on interpreting and explaining scientific videos, while SciVideoBench further advances scientific video reasoning by collecting research-grade experimental videos accompanied by scientific manuscripts and audio narrations.
  - It evaluates models through conceptual, hypothetical, and quantitative questions, covering experimental procedures, scientific phenomena, and spatiotemporal reasoning.
  - Complementing these efforts, InSitu-Bench focuses on in-situ scientific observations captured by experimental instruments, covering diverse characterization techniques and dynamic scientific processes.

---

## 局限性

- We introduce InSitu-Bench , the first benchmark for in situ scientific process reasoning.
- Built upon over 300 in situ experimental recordings and 1,451 expert-verified question-answer pairs, InSitu-Bench evaluates temporal reasoning over dynamic scientific processes across physics, chemistry, biology, and materials science under both multi-frame and video settings.
- Evaluation of state-of-the-art MLLMs reveals a substantial gap from human experts: while models perform well on perception-oriented tasks, they remain limited in higher-level temporal reasoning, mechanism understanding, and future process prediction.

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
- **适用场景**: MLLM, benchmark, reasoning
- **建议**: 作为技术选型参考纳入知识库，重点关注上述关键技术点
